---
title: 'Per-Path Consistency in a Kafka-Based Recommendation Pool'
description: 'A recommendation pool can be a little late, but it must not be wrong when a player actually joins. I set a different consistency level for each read path and built a recommendation system with Kafka and an in-memory index.'
pubDate: 2026-12-12
tags: ['kafka', 'cqrs', 'actor model', 'system design']
---

## Intro

A mobile game I worked on had a feature called the social raid. One player opens a raid, and other players join it to fight the boss together (I call the player who opened it the raid owner). A player can ask the server for raids worth joining. Then the player picks a raid from the recommended list and joins it.

In this post, I first explain how the game server is built. Then I show why recommendation was hard in that structure. After that, I explain the recommendation pool I built from Kafka events, and why each pod keeps it as a local cache. Last, I explain how I set a different consistency level for each read path.

The numbers in this post are example values for explanation. This includes the number of rows read first at startup, how far back Kafka is rewound, the level bands, the time range for recommendations, and the cleanup intervals.

## Social Raids and the Recommendation List

The state of a candidate raid changes all the time.

- When someone joins, the number of free slots goes down.
- When all slots are full or the boss is killed, no one can join anymore.
- Each raid has an end time.
- When the owner deletes their account, the raid must disappear from the list.

The server must build a new list every time a player asks for one. We could scan every row of the raid table on each request. But then all the read load goes straight to the database that the game logic uses. I wanted to keep this load away from the game logic.

## Background: A Stateful Server with the Actor Model

To explain the design, I first need to explain how this game server handles player state.

### One Actor Holds Each User's State in Memory

This server is a stateful server. Each player has one actor, and the actor keeps that player's state in memory. The state of a social raid also lives in the owner's actor.

An actor puts incoming messages in a mailbox and handles them one at a time. So requests that change one player's state are always handled in order. Two requests never change the same player's state at the same time, even without locks. This is called the single writer pattern.

When the state changes, the actor turns the change into events. It saves the events in a journal in the database (CockroachDB). This is event sourcing. When an actor starts again, it reads the latest snapshot and the events after it to restore its state.

### Requests Go to the Pod That Has the Actor

Many API pods run at the same time. Actors are split across pods by shard. The Shard Manager decides which pod owns which shard (we use the open source library [Shardcake](https://github.com/devsisters/shardcake)). A player's actor lives on only one pod at a time.

Any pod can receive a client request. The pod that receives it forwards it to the pod that has the player's actor.

![](../../assets/blogimages/social-raid-recommendation-design/image-1.png)

### Why Recommendation Is Hard in This Structure

This structure fits requests like "change my state" very well. One request goes to one actor.

Recommendation is the opposite. To pick raids worth joining now, we must look at raid states spread across many owners' actors at once. If we ask many actors on every request, messages fly between them. Other requests sent to those actors also get slower. Scanning the database puts load on the database that the game logic uses, as I said above.

So I kept writes in the actors, as before. Reads for recommendation come from a separate model. This is CQRS, which splits commands from queries. I used Kafka to deliver the events.

## Design: Build a Recommendation Pool from Events

### The Whole Flow

The owner's actor publishes a "recommendable raid" event to Kafka in two cases. One is when the raid is opened for recommendation. The other is when someone finishes joining. It publishes after it saves its state. The event has the raid ID, the owner ID, the number of free slots, the end time, the stage and its level, and the update time. If all slots are full or the boss is killed, the event says zero free slots.

The event key is the raid ID. Kafka puts the same key in the same partition. So the events of one raid are consumed in the order they were published.

Two components receive these events: the Aggregator and the Recommender. The Aggregator works as if there is only one of it. The Recommender has a separate copy inside every API pod.

![](../../assets/blogimages/social-raid-recommendation-design/image-2.png)

### The Aggregator and the `recommendable_social_raids` Table

The Aggregator writes the events into the `recommendable_social_raids` table. It is deployed as a separate server role. All Aggregator instances belong to one consumer group, so only one instance handles each event.

| Column | Content |
| --- | --- |
| `raid_id` | Raid ID, primary key |
| `raid_ends_at` | When the raid ends |
| `data` | All raid info from the event, serialized |

The rules are simple. If the raid has free slots, the Aggregator upserts the row by raid ID. If it has zero free slots, it deletes the row. The result is the same even if the same event comes twice.

The Aggregator also subscribes to account deletion events. It finds the raids owned by the deleted player and removes them from the table. Then it publishes a "raids deleted" event. The Recommender receives this event and removes the raids from memory too.

This table is not used for recommendation requests. It is only used to fill memory when a Recommender starts. So there is only one query: "all raids that end after now". For that, the end time column and the `data` column were enough.

### The Recommender: A Separate In-Memory Index in Each Pod

Every API pod has its own Recommender. The pod that receives a recommendation request handles it from its own memory.

Unlike the Aggregator, each Recommender uses its own consumer group. So every pod receives every event. If they shared one group, Kafka would split the events between pods, and each pod would know only some of the raids.

When a pod starts, it fills memory like this.

1. It reads all raids that have not ended from `recommendable_social_raids` and builds the index. To keep startup fast, it starts serving recommendations after a set number of rows (for example, 500,000) and keeps reading the rest.
2. After it reads everything, it starts consuming Kafka events. It starts a little before the moment it begins to read (for example, 10 minutes earlier).

Starting earlier gives a margin, so it does not miss events that arrived while it was reading the table. The cost is that it may receive events it already applied. This is fine because event handling is idempotent. I explain this again below.

### The In-Memory Index Structure

Memory holds three structures.

![](../../assets/blogimages/social-raid-recommendation-design/image-3.png)

- **Info by raid ID**: For a raid ID, it gives the owner, free slots, end time, update time, stage, and level. It also stores the raid's position inside the two indexes.
- **Index A, recently active raids**: Stage levels are split into a few bands (for example, 1 and up, 10 and up, 20 and up). In each band, raid IDs are kept in order of their latest update time, newest first.
- **Index B, raids by end time**: For each end time (in minutes), raid IDs are kept in order of free slots, most first.

Deletes happen often. Every time someone joins, the number of free slots changes, and the raid must move inside the index. So I stored each raid's position in the index. To delete, I move the last element into that position (swap-with-last). This makes a delete O(1).

To save memory, times are stored as integer minutes, and free slots and levels are stored as small integer types.

### How 30 Raids Are Picked

Which raids to show and how many is a game design decision. I describe it here only as an example of how the two indexes are used.

- 20 from index A: In each level band, it picks recently updated raids and shuffles them. Then it takes one from each band in turn. This keeps the list from leaning toward one level band.
- 10 from index B: It picks raids that end within a set window (for example, between 10 and 30 minutes from now), with more free slots first. These raids end soon and need help.
- If one side is short, the other side fills the gap. Raids the player already joined or owns are left out. Raids past their end time are also left out here.

Before, we had to scan the whole table on each request. Now we pick 30 raids from memory and check only those 30 in the database.

## Design: Why the Recommender Is a Local Cache

The Recommender is a cache of the raid table. Each pod keeps its own copy in memory. In this section, I explain why it had to be a cache. Then I explain why each pod has its own copy instead of sharing one cache.

### One Recommendation Query Is Too Expensive

Without a cache, each request would run the pick logic above in the database. That is not one simple query.

- **It needs two different orders.** Index A orders raids by update time in each level band. Index B orders raids by free slots for each end time. To serve both from the database, the table needs two secondary indexes. Then each request needs one scan per level band, and one more for the end time window.
- **It reads far more rows than it returns.** The pick takes recent raids from each band and shuffles them. It also drops raids the player already joined or owns. So each scan reads many more than 30 rows, and most of them are thrown away.
- **The indexed values change on every join.** Free slots and update time change each time someone joins. So every join would also rewrite index entries in the database that the game logic uses. The update time index is worse. New values always go to the end of the index, so these writes all land on the same range. In CockroachDB, a key like this makes a hot range.
- **The result cannot be cached.** Each player has joined different raids, and the result is shuffled. So each player gets a different list. We cannot save one result and give it to the next player.

Players open this list often. Running this many scans for every request on the game logic's database costs too much. So I kept the candidates in memory and updated them with events. A request reads only memory, and then checks 30 rows by key.

### Why Not a Shared Cache like Redis

The next question was where to keep the cache. A shared cache like Redis, read by all pods, was one option. I chose a local cache in each pod instead.

The pick logic is more than one lookup. It scans recent raids in each level band, mixes them with raids that end soon, and drops raids the player already joined. In memory, all of this ends in one function call, with no network. In Redis, there are two choices. One is to make several round trips per request: one per band, one for the end time window, and more to fill a short side. The other is to move the whole logic into a Lua script, so it runs in one call. Redis would also add one more dependency on the request path.

Lua has another problem. The game design team can ask for many kinds of changes to the pool. They may want to change the level bands or the ratio between the two indexes, or add a new rule. In Scala, these rules live in the same code base as the rest of the server. They are easy to write, test, and review there. In a Lua script inside Redis, it is much harder to respond to these requests quickly.

### Duplicated Data in Every Pod Is Small Enough

A local cache means every pod holds the same data. This duplication can look like a problem. So I estimated the size with generous numbers. Assume 1,000,000 raids are open for recommendation at once. Also assume each row of `recommendable_social_raids` is 500 bytes. Then each pod needs about 500MB. Each server had at least 128GB of memory, so this is less than 1% of it.

### Pods May Recommend Slightly Different Raids

Each pod updates its own copy from events. So at the same moment, two pods can be a little different. Two players with the same conditions can get different lists. This is not a problem here. The recommendation never promised the same list for the same conditions, and the list is shuffled anyway. What must be correct is the join. As I explain in the next section, the owner's actor checks the join.

## Consistency: Different for Each Path

At first, I tried to set one accuracy level for the whole system. Keeping the in-memory index always exact costs a lot. Keeping it light means some wrong recommendations go out.

In the end, I did not need one level. Before a player joins a raid, the data is read on three paths, and each path can accept a different amount of error.

![](../../assets/blogimages/social-raid-recommendation-design/image-4.png)

| Path | Where It Reads | What It Checks | Accuracy |
| --- | --- | --- | --- |
| Picking candidates | Memory index in each pod | End time | May be late or miss updates |
| Right before showing | Player info and the `social_raids` table in the DB | Does the owner exist? Is the boss alive? | Almost up to date |
| At the moment of joining | The owner's actor | Free slots, boss status | Exact |

### Candidates May Be Wrong

The in-memory index is updated by events, so it can be a little late. A raid that is already full, or whose owner just left, can become a candidate. So it picks plenty of candidates. The goal of this path is to pick 30 reasonable raids quickly.

### Check Once Before Showing

It checks only the 30 picked raids in the database again. It checks that the owner's account still exists. It also checks in the `social_raids` table that the boss is not killed. The owner's actor updates `social_raids` in the same transaction that saves its state, so this table is almost up to date. It reads only 30 rows by key, so the cost is small.

### Check the Source at the Moment of Joining

A raid can still change right after it is shown. Another player may take the last slot, or the boss may be killed. So when a player picks a raid and joins, the owner's actor checks free slots and boss status again. This check and the join record happen in one transaction that covers the owner's actor and the joining player's actor. If the conditions fail, the join is rejected.

In short, an invalid raid may show up in the list for a moment. But a player never enters an invalid raid.

## When the Recommendation Pool Can Be Wrong

I listed the cases where the in-memory index can be wrong ahead of time.

- **An event comes twice**: Kafka consumption is at-least-once, so the same event can come again. In memory, if the update time and free slots are the same, the event is ignored. If they changed, the raid is removed and added again. The table uses upsert. An event with zero free slots becomes a delete, and deleting a raid that is already gone does nothing. So this is idempotent too.
- **An event is lost**: The actor publishes events separately, after it saves its state. If a server shuts down while Kafka is unavailable, events from that time can be lost. Then memory keeps old data. But the check before showing and the check at joining filter it out.
- **Ended raids stay in memory**: The end time never changes, so the pick step compares it again and skips ended raids. Memory also removes ended raids regularly (for example, every 30 minutes), and does a full sweep on a longer interval (for example, every 2 hours).
- **A pod restarts**: It reads the table again and receives events again from a little earlier. Thanks to the idempotent handling above, repeated events do not break the state.

## Costs and What I Would Improve

This structure has costs too. Every pod holds the same index in memory, and every pod consumes every event. When the number of pods grows, the consuming cost grows with it.

What I would improve: I did not track the size of the in-memory index as a metric, and I did not set an upper limit. The amount in memory never exceeds the number of ongoing raids, and ended raids are removed regularly. But I had no way to see in numbers what happens when more raids open than expected. If I built it again, I would export the index size as a metric and set a limit.

## Conclusion

The most important decision in this design was not to set one consistency level for the whole system. Instead, I set a different level for each read path. The candidate path runs fast on an in-memory index built from Kafka events, and it is allowed to be a little late or wrong. Right before showing the list, the server checks only 30 raids in the database. At the moment of joining, it checks the source of truth, the owner's actor.

As a result, recommendation requests put almost no load on the database and actors used by the game logic. At the same time, players never enter an invalid raid. The publishing actor only had to send one more event, and no existing component had to change.
