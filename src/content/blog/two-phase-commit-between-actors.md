---
title: 'Why 2PC Makes Sense on an Actor-Based Game Server'
description: '2PC is often presented as an old idea that Saga replaced. But the 2PC of the Cookie Run: Kingdom team runs between actors in the application, not between database rows. This post explains how this structure overcomes its best-known problems, like a system that freezes when the coordinator dies.'
pubDate: 2026-12-25
tags: ['2pc', 'saga', 'actor model', 'distributed transaction']
---

## Intro

Posts about distributed transactions often follow the same path. They first introduce 2PC (two-phase commit), and point out a fatal problem: if the coordinator dies, the system freezes. Then they end with the Saga pattern. After reading many of these posts, a server that uses 2PC can look like it is stuck with old technology.

The Cookie Run: Kingdom game server I worked on handles interactions between players with 2PC. I was not part of the decision to use 2PC. I joined the team later and had many chances to look into this part of the code. While doing that, I looked at this choice from many sides. As a result, I do not think 2PC and Saga are a matter of better or worse. Each has its own traits, and each fits different use cases. This post is a summary of what I found on why 2PC was a reasonable choice for the Kingdom team's server.

One point comes first. The 2PC in this post is not 2PC between sharded rows in the database layer. It is 2PC between actors, in the application layer of a stateful server. Because of this difference, I see the best-known problems of 2PC as issues that can be overcome here. The sections below explain why, one by one.

Here is the order of this post. First, I explain the stateful server and the actor model. Then I use a friend request to show why a distributed transaction was needed, and why Saga was not chosen. After that, I show how the Kingdom team's 2PC works with a diagram. Last, I explain how this structure overcomes the usual problems of 2PC.

## Background: A Stateful Server with the Actor Model

### One Actor Holds Each User's State in Memory

This server is a stateful server. Each player has one actor, and the actor keeps that player's state in memory.

An actor puts incoming messages in a queue and handles them one at a time. So requests that change one player's state are always handled in order. Two requests never change the same player's state at the same time, even without locks.

When the state changes, the actor turns the change into events. It saves the events in a journal in the database. This is event sourcing. When an actor starts again, it reads the latest snapshot and the events after it to restore its state. So the state in memory can be thrown away at any time. The source of truth is the journal in the database.

### Requests Go to the Pod That Has the Actor

Many API pods run at the same time, and actors are split across pods by shard. The Shard Manager decides which pod owns which shard (the open source library [Shardcake](https://github.com/devsisters/shardcake)). A player's actor lives on only one pod at a time. Any pod can receive a client request, and the pod that receives it forwards it to the pod that has the player's actor.

![](../../assets/blogimages/two-phase-commit-between-actors/image-1.png)

## Motivation: One Request Changes Two Actors

### Example: A Friend Request

This structure fits requests like "change my state" very well. One request goes to one actor. But in content where players interact, like friends or PvP, one request changes the state of several players together.

Take a friend request feature as an example. Each actor stores its own sent and received friend requests. When player A sends a friend request to player B, A's actor adds B to its sent requests. B's actor adds A to its received requests. One fact, "A sent a friend request to B", is split and stored in two actors.

![](../../assets/blogimages/two-phase-commit-between-actors/image-2.png)

### If Only One Side Is Saved, the Data Breaks

The two changes must be saved together or thrown away together. If the message to B fails and only A's events are saved, A thinks it sent a request, but B never received it. In other words, the Kingdom team wanted to change the state of two actors atomically. This is why a distributed transaction is needed.

## Why Not Saga

Saga splits a large transaction into a local transaction for each step. Earlier steps are saved first. If a later step fails, it runs a compensating transaction that undoes the earlier steps.

The Cookie Run: Kingdom team's [server architecture talk at NDC21](https://www.youtube.com/watch?v=FUEZibcZEkg&t=1711s) covers this question from 28:31 to 32:48. Here is a summary.

- If the message to B fails, the server can retry. It can also return success to the client first and keep retrying inside.
- But the retry may fail forever. Then the result already applied to A must be undone.
- The undo can also fail. And the client must be told that it was undone.
- Building this once or twice is fine. In fact, some features were built with Saga. But the game has a lot of social content, and building this for every feature is not productive.
- So the team built a structural way to change the state of several actors at once: 2PC. It collects the events of the actors and saves them in one DB transaction. Unlike Saga, this gives strong consistency.

In short, the problem with Saga is that it shows a middle state: a half success. In Saga, A's change is saved first, and B's change is saved after it. In between, the database really holds a state where A has a sent request but B has no received request. If a later step keeps failing, this state lasts until the compensation ends. If the compensation also fails, this state stays.

The Kingdom team wanted to tell the client clearly whether a request succeeded or failed. A middle state makes this hard. If the server reports success first, it must take that success back when a later step fails. If it waits until every step ends, it may have to report a result that is neither success nor failure when the compensation fails. Either way, the client cannot trust the result from one response.

2PC has no such middle state. The events of all the actors in a friend request are saved in the same database, so they can be put in one DB transaction. Both changes are saved, or both are thrown away. So the result reported to the client is never taken back later. This is why the Kingdom team chose 2PC over Saga.

## The Kingdom Team's 2PC

### Not 2PC Between Database Rows

When people hear 2PC, they usually think of 2PC in the database layer. The participants are sharded database nodes, or several databases joined with XA. The coordinator asks each participant to prepare, and then tells them to commit. The participants are rows in the database, and a participant that has prepared holds its locks until it hears the result.

In the Kingdom team's 2PC, the participants are actors. The pod that received the client request plays the coordinator, and there is no separate central server. The last step saves the events of all actors in one DB transaction. So it does not coordinate a commit across several databases. It coordinates collecting the in-memory changes of several actors and saving them at once.

### The Steps

![](../../assets/blogimages/two-phase-commit-between-actors/image-3.png)

1. **Lock (Begin)**: It locks the actors one at a time, in a fixed order (for example, by user ID). A locked actor handles only the messages of this transaction, and puts other requests in a stash. Every transaction locks in the same order, so two transactions never wait for each other in a deadlock.
2. **Prepare**: Each actor handles its command and computes the change in memory only. It does not write events to the database yet. If validation fails here, the whole transaction is rolled back.
3. **Commit**: The coordinator gets the events from each actor (ReadyToPersist). It inserts all the events in one DB transaction, and then sends Commit to the actors. An actor that gets Commit keeps the new state and goes on with the requests in its stash.

Each side has its own time limits. The coordinator has a limit for each phase, and one more for the whole transaction. If it goes over a limit or gets an error, it sends Rollback to the actors. The actors have two timers too. Before an actor hands over its events, it waits up to `transactionTimeout` for the next message. After it hands them over, it waits up to `persistTimeout` for Commit. Both are a few seconds long, and longer than the coordinator's phase limits. So while the coordinator is alive, it decides first. These actor timers are the key point of the next section.

## How the Usual Problems of 2PC Are Overcome

### "The System Freezes When the Coordinator Dies"

This is the most common criticism of 2PC in the database layer. A participant that has prepared cannot decide by itself whether to commit or roll back. Another participant may have failed to prepare, or the coordinator may have already decided to commit. So it holds its locks and waits until the coordinator comes back and tells it the result. Other transactions that want to write those rows also stop.

A row in a database cannot do anything by itself. It just stays locked until someone comes and releases it. An actor is different. An actor is part of the application, so it can be given logic. The Kingdom team's actors race waiting for the next message against the passing of time. If the message comes first, the actor handles it. If the time limit passes first, the actor moves to the next state by itself. The actor can act on its own. So even if the coordinator dies, the system never freezes waiting for someone to release it.

![](../../assets/blogimages/two-phase-commit-between-actors/image-4.png)

The key is that the actor does different things when each timer runs out.

- **When `transactionTimeout` passes**: The actor has not handed over its events yet. Nothing is saved in the database, and the change lives only in this actor's memory. So the actor just throws away the change in memory and goes back to its old state.
- **When `persistTimeout` passes**: The actor has handed over its events, but it does not know whether the coordinator saved them in the database. So it does not roll back by itself. Instead, it throws away its memory and shuts down. On the next request, it reads its state from the database again. If the coordinator saved the events, the actor comes back with the latest state that includes the change. If not, it comes back with the state before the change. Either way, the actor ends up with the same state as the database.

The second case is where it differs from 2PC in the database layer. In the Kingdom team's 2PC, the commit is decided by one DB transaction. Either all the events are saved together, or none of them are. And the result stays in the same database that every actor can read. So an actor that does not know the result does not need to wait for the coordinator. It only needs to read the database again. Throwing away memory and restoring from the database is something an event-sourced server does all the time.

So whenever the coordinator dies, within a few seconds the two actors are either both before the change or both after it. It only affects the players in this transaction. But if the coordinator dies after the database saves the events, the change is saved, but the client may not get a success response. Every request has this problem when its response is lost on the network, so it is not a problem only of 2PC.

### "The Coordinator Is a Single Point of Failure"

If there is one central coordinator, all transactions stop when it dies. The Kingdom team's 2PC has no central coordinator. The pod that receives a request becomes the coordinator of that request. If one pod dies, only the transactions it was coordinating are affected. Those transactions are also cleaned up in a few seconds, as shown above.

### "Locks Make It Slow and Cause Deadlocks"

2PC holds locks during several round trips to the participants. The Kingdom team's 2PC also locks actors during a transaction. But the lock covers only a small area. Only the actors in that transaction are locked, and for a friend request, that means the actors of two players. While they are locked, other requests to those players are not dropped. They wait in the stash and are handled after the transaction ends. Deadlocks are prevented by the lock order. Every transaction locks actors one at a time in the same fixed order. So two transactions never get stuck waiting for the actors the other one holds.

## Costs and Limits

- An actor in a transaction cannot handle other requests right away. If the coordinator dies, requests to those players can be delayed until the actor's timer runs out.
- This 2PC does not fit flows that involve an external system like payments, or flows that take a long time. It is built for short interactions that end in a few seconds.

## Conclusion

2PC is not older technology than Saga. They solve different problems. Saga is for participants that cannot share one transaction. It gives up atomicity and keeps the data consistent with compensation instead. In the Kingdom team's server, every participant is an actor in the same server, and every event is saved in the same database. So 2PC, which collects the changes of the actors and saves them in one DB transaction, is simpler and keeps the data more strongly consistent.

The biggest problem of 2PC in the database layer, "it freezes when the coordinator dies", is also overcome here. The participants are not rows in a database but actors in the application, so they can be given logic that races messages against time. An actor that has not handed over its events rolls back by itself. An actor that has handed them over shuts itself down and starts again from the database. The participants of this 2PC are not still data in a database but actors that can act on their own, so they can free themselves from a freeze.

When I choose a technology, I do not stop at its famous problems. I check whether those problems are real problems in the structure at hand. And I check whether they can be overcome.
