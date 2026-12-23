# Design a News Feed (Facebook-style)

> Based on the [Hello Interview FB News Feed breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/fb-news-feed), with extra material from [ByteByteGo's news feed chapter](https://bytebytego.com/courses/system-design-interview/design-a-news-feed-system) and [TechPrep](https://www.techprep.app/system-design/high-level-design/news-feed/solution). Video walkthroughs: [Hello Interview](https://youtu.be/NxmJPEgq8zM) and [a second walkthrough](https://www.youtube.com/watch?v=gbysuvl2TZo). Short version: [15-news-feed-recap.md](15-news-feed-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Medium

---

## Understanding the Problem

**What is a News Feed?** Facebook made the News Feed famous: a scrolling list of recent posts from the people in your social graph. Instagram's home feed and the Twitter/X timeline are the same idea.

This is the classic **fan-out** problem. One post has to show up in many feeds, and one feed is built from many people's posts. To keep things simple we'll treat relationships as one-way **follows** (like Instagram or Twitter), not two-way **friendships** (like early Facebook). A friendship is just two follows anyway.

### Functional Requirements

**Core requirements**

1. Users should be able to create posts.
2. Users should be able to follow (or friend) other people.
3. Users should be able to view a feed of posts from the people they follow, newest first (reverse chronological order).
4. Users should be able to page through their feed.

**Below the line (out of scope)**

- Liking and commenting on posts.
- Private posts or posts with restricted visibility.

We assume users are already logged in and the backend knows their user ID from the session or JWT.

*(extra)* Good clarifying questions to ask up front (most come from ByteByteGo's version of the problem):

- Mobile, web or both? Both. It doesn't change the backend much.
- Ranked feed or plain newest-first? Newest first. Ranking is a whole ML problem on its own.
- Is there a cap on friends or follows? Facebook caps friends at 5,000. Here we're told "unlimited", which is what makes the problem interesting.
- Text only, or images and video too? Media is allowed, but it lives in blob storage behind a CDN. The feed only stores references.

### Non-Functional Requirements

**Core requirements**

1. The system should be **highly available**, and we'll choose availability over consistency. A post can take **up to 1 minute** to show up in followers' feeds (eventual consistency).
2. Posting and loading the feed should be **fast: under 500 ms**.
3. The system should handle a **massive number of users: 2 billion**.
4. Users can follow an **unlimited** number of people, and be followed by an unlimited number of people.

Putting numbers on these matters. "Fast" could mean 5 ms or 2 seconds, and those lead to completely different designs. The 1-minute staleness budget is the one we'll lean on hardest: it's what lets us do work in the background.

Here's how it might look on the whiteboard:

```text
Functional Requirements          Non-Functional Requirements
1. Create Posts                  * Posts visible in < 1 minute (eventually consistent)
2. Follow people                 * Posting and viewing posts < 500ms
3. View feed                     * Massive number of users 2b
4. Page through feed             * Unlimited followers/follows
```

### Back-of-the-envelope numbers *(extra)*

These are illustrative. The goal is to see where the load is.

- Say **1 billion** of the 2 billion users are active each day, and each opens their feed about **10 times**. That's about **10 billion feed reads a day**, or **~115k reads per second** on average, and several times that at peak.
- Posting is much rarer. If one in five active users posts once a day, that's **~200 million posts a day**, or **~2,300 posts per second**.
- So reads outnumber writes by roughly **50 to 1**. This is a read-heavy system, and that's the hint to do work at write time so reads are cheap.
- If the average user has a few hundred followers, every post turns into a few hundred feed updates. That's hundreds of thousands of small feed writes per second. Fine for a fleet of workers, but not something to do inside the request that creates the post.

---

## The Set Up

### Planning the Approach

The hard part of this problem is fan-out: people who follow a huge number of accounts, and accounts with a huge number of followers. We want to get through the basic requirements quickly so we have time to go deep on that. As with most product-style questions, building one functional requirement at a time gives the interview a natural shape.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

### Core Entities

The entities here are simple. The one thing worth calling out is that we make the relationship between users its own entity.

1. **User**: anyone using the system.
2. **Follow**: a one-way link saying "user A follows user B".
3. **Post**: something a user published. Any user can post, and the post shows up in the feeds of everyone who follows them.

A short list like this is enough in the interview. Just check the interviewer agrees with it before moving on.

#### Data model *(extra)*

If the interviewer wants columns, this matches the tables we'll draw later:

```text
posts            (id PK, creatorId, content, createdAt)
  Post GSI       (creatorId PK, createdAt SK)          -- "posts by this user, newest first"
follow           (userFollowing PK, userFollowed SK, createdAt, precomputed)
  Follow GSI     (userFollowed PK, userFollowing SK)   -- "who follows this user"
precomputedFeed  (userId PK, createdAt SK, postId)     -- added in Deep Dive 1
```

### API

**Create a post.** We leave `content` as an open object so it can hold text, links, media references or anything else later.

```text
POST /posts -> { postId }
Body: { content: { ... } }
```

The auth token goes in a header. We mention that and move on unless the interviewer wants more.

**Follow someone.** The logged-in user (from the JWT) follows the user with this `id`.

```text
PUT /users/:id/follow -> 200 OK
Body: { }
```

We use `PUT` because following is a yes/no state. Calling it twice has the same effect as calling it once, so a double-click doesn't cause an error or a duplicate row. Unfollowing (out of scope) would be a `DELETE` on the same URL.

**Get the feed, one page at a time.**

```text
GET /feed?pageSize={size}&cursor={timestamp?} -> { items: Post[], nextCursor }
```

The feed is newest first, so as you scroll you're moving back in time. The **cursor** is just the timestamp of the oldest post you've seen so far. The next page is "the next `pageSize` posts older than this timestamp". The first request has no cursor.

> **Spend your time where it's interesting.** Especially at senior level, don't burn minutes on the exact shape of a Post. Saying "I'll come back to this if there's time" shows you can tell the hard parts from the easy ones.

*(extra)* Why a cursor and not `?page=3`? With page numbers, new posts arriving at the top shift everything down, so you'd see duplicates on the next page. A cursor anchored to a timestamp doesn't move.

---

## High-Level Design

We'll build this up one requirement at a time.

### 1) Users can create posts

We start as simply as possible. Posts need to be saved and readable by ID.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway"]
    PS["Post Service"]
    subgraph DB["DynamoDB"]
        POSTS["Posts<br/>- id<br/>- content<br/>- creatorId<br/>- createdAt"]
    end
    C --> GW
    GW --> PS
    PS --> POSTS
```

The components we need:

1. **Client**: the web or mobile app.
2. **API Gateway / Load Balancer**: the front door. It routes requests and spreads load across servers.
3. **Post Service**: creates posts. It holds no state of its own, it just writes to the database, so we can scale it by adding more servers behind the load balancer.
4. **DynamoDB**: any key-value store works here. DynamoDB is simple and can handle huge throughput, as long as the load is spread evenly across its partitions. Keep that "as long as" in mind, it comes back in Deep Dive 3.

How it works:

1. The user writes a post. The app calls `POST /posts`.
2. The API Gateway forwards the request to one of the Post Service servers.
3. The Post Service saves the post in the Posts table and returns the new `postId`.

### 2) Users can follow people

Following creates a link between two users. Lots of users follow lots of users, so this is a many-to-many relationship, which is a graph. You could reach for a graph database like Neo4j, but we don't need one.

Graph databases shine when you walk the graph several steps, like "friends of friends" or recommendations. We only ever ask one-step questions, so a key-value table is enough, and we avoid awkward questions like "how do you scale Neo4j?"

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway"]
    PS["Post Service"]
    FS["Follow Service"]
    subgraph DB["DynamoDB"]
        POSTS["Posts<br/>- id<br/>- content<br/>- creatorId<br/>- createdAt"]
        FOLLOW["Follow<br/>- userFollowing (PK)<br/>- userFollowed (SK)<br/>- createdAt"]
        FGSI["Follow GSI<br/>- userFollowed (PK)<br/>- userFollowing (SK)"]
    end
    C --> GW
    GW --> PS
    GW --> FS
    PS --> POSTS
    FS --> FOLLOW
    FOLLOW -.-> FGSI
```

The **Follow** table stores one row per follow. The partition key is the follower (`userFollowing`) and the sort key is the person being followed (`userFollowed`). We also add a **Global Secondary Index (GSI)** that flips them around. A GSI is DynamoDB's way of keeping a second copy of the table sorted by different keys, so we can query it from the other direction.

That gives us every query we need:

- **Does A follow B?** Look up partition `A` and sort key `B`. One direct lookup.
- **Who does A follow?** Read all rows in partition `A`. A range query.
- **Who follows B?** Read all rows in partition `B` of the GSI. Also a range query.

How it works:

1. The user taps follow. The app calls `PUT /users/:id/follow`.
2. The API Gateway forwards it to the **Follow Service**.
3. The Follow Service writes the row to the Follow table. DynamoDB keeps the GSI up to date for us.

AWS usually recommends putting everything in one DynamoDB table ("single-table design"). Separate tables are easier to explain in an interview and totally fine.

### 3) Users can view a feed of posts from people they follow

Building a feed boils down to three steps:

1. Find everyone the user follows.
2. Get the recent posts from each of them.
3. Sort all those posts by time and return them.

We add a **Feed Service** for this. It's read-heavy and its query patterns look nothing like the Post or Follow services, so it deserves its own service.

There's one gap. The Posts table is keyed by post ID, so we can't quickly ask "give me this user's posts, newest first". We fix that with a **Post GSI**: partition key `creatorId`, sort key `createdAt`.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway"]
    PS["Post Service"]
    FS["Follow Service"]
    FD["Feed Service"]
    subgraph DB["DynamoDB"]
        POSTS["Posts<br/>- id (PK)<br/>- content<br/>- creatorId<br/>- createdAt"]
        PGSI["Post GSI<br/>- creatorId (PK)<br/>- createdAt (SK)"]
        FOLLOW["Follow<br/>- userFollowing (PK)<br/>- userFollowed (SK)<br/>- createdAt"]
        FGSI["Follow GSI<br/>- userFollowed (PK)<br/>- userFollowing (SK)"]
    end
    C --> GW
    GW --> PS
    GW --> FS
    GW --> FD
    PS --> POSTS
    POSTS -.-> PGSI
    FS --> FOLLOW
    FOLLOW -.-> FGSI
    FD --> FOLLOW
    FD --> PGSI
```

How it works:

1. The app calls `GET /feed`. The API Gateway sends it to the Feed Service.
2. The Feed Service reads the Follow table to get everyone the user follows.
3. For each of them, it reads their newest posts from the Post GSI.
4. It merges all those posts, sorts them newest first, and returns the top `pageSize`.

This works, but you should be hearing alarm bells, and the interviewer expects you to say so out loud:

1. The user might follow a lot of people.
2. Each of those people might have a lot of posts.
3. So the pile of posts we have to sort could be enormous.

A good line to use: "I know this won't scale. I'll get the naive version working end to end first, then fix the scaling problems in the deep dives." A very common way to fail this interview is getting stuck on one scaling problem before the design is complete. Cover the breadth first, then go deep.

### 4) Users can page through their feed

We want infinite scroll. To serve the next page we need to know where the user stopped, and that's easy to describe: the timestamp of the oldest post they've seen. That's our cursor.

The Post GSI is already sorted by `createdAt`, so we can ask it directly for posts older than the cursor. The diagram doesn't change. Only step 2 of the feed logic does:

1. Find everyone the user follows.
2. Get their posts **that are older than the cursor timestamp**.
3. Sort them by time and return one page, plus the new cursor (the timestamp of the last post on this page).

We now have a working system, as long as nobody follows too many people, nobody has too many followers, and nobody posts too much. Time to fix that.

---

## Potential Deep Dives

### 1) How do we handle users who follow a huge number of people?

If someone follows 10,000 accounts, loading their feed means one big query on the Follow table, and then up to 10,000 queries on the Post GSI, all before we can even start sorting. One incoming request turns into thousands of database requests.

This is called **fan-out on read**: the work spreads out at the moment someone reads. Picture it like this: Alice opens the app, and only then do we go and ask each of the 10,000 people she follows "anything new?" Ten or a hundred calls per request is normal. Thousands, with a 500 ms budget, is not.

#### Bad solution: build the feed on every read

**Approach.** This is what our high-level design does. For every feed request, read the Follow table, query the Post GSI for each followed user, merge and sort.

**Challenges.** Latency grows with the number of people you follow. Heavy followers get slow feeds, and we hammer the database with thousands of queries per page view.

#### Great solution: precompute the feed (fan-out on write)

**Approach.** Flip it around. Instead of building the feed when it's read, build it when posts are written. This is **fan-out on write**. Using the same example: when Bob posts, we immediately drop his post ID into the feed of every one of his followers, including Alice. When Alice opens the app, her feed is already sitting there.

We add a **PrecomputedFeed** table, keyed by `userId`. Each entry holds the user's most recent post IDs in newest-first order, capped at a small number like **200**. We only store IDs to keep it small, and we only ever look it up by user ID, so it needs no extra indexes.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway"]
    PS["Post Service"]
    FS["Follow Service"]
    FD["Feed Service"]
    subgraph DB["DynamoDB"]
        POSTS["Posts<br/>- id (PK)<br/>- content<br/>- creatorId<br/>- createdAt"]
        PGSI["Post GSI<br/>- creatorId (PK)<br/>- createdAt (SK)"]
        FOLLOW["Follow<br/>- userFollowing (PK)<br/>- userFollowed (SK)<br/>- createdAt"]
        FGSI["Follow GSI<br/>- userFollowed (PK)<br/>- userFollowing (SK)"]
        PF["PrecomputedFeed<br/>- userId (PK)<br/>- createdAt (SK)<br/>- postId"]
    end
    C --> GW
    GW --> PS
    GW --> FS
    GW --> FD
    PS --> POSTS
    POSTS -.-> PGSI
    FS --> FOLLOW
    FOLLOW -.-> FGSI
    FD --> PF
    FD --> PGSI
```

Quick storage check. A post ID is about 10 bytes, so 200 of them is about **2 KB per user**. Times 2 billion users is about **4 TB**. That's very reasonable today. Another useful sanity check is cost per user: 2 KB costs a tiny fraction of a cent per month, while Facebook earns something like $100 a year from a US user.

What if someone scrolls past 200 posts? Almost nobody does (try going 30 pages deep on Google). If they do, we fall back to the naive approach for older posts. The 200 can be tuned up or down depending on cost.

It's also fair to ask the interviewer: "Can we change the product here?" Facebook caps friends at 5,000. Will someone following 100,000 accounts really notice if posts show up a couple of minutes late? Real systems often limit follows or give these heavy users a slightly different experience.

**Challenges.** Reads are now fast, but we've moved the work to writes. When someone with millions of followers posts, we have to update millions of feeds. That's the next deep dive.

### 2) How do we handle users with a huge number of followers?

This is the **celebrity problem**. Fan-out on write is cheap when you have 300 followers: one post means 300 small writes. But when an account with 90 million followers posts, one post means 90 million writes. The good news: our requirements give us up to 1 minute to get the post into feeds, so this doesn't have to happen inside the request.

#### Bad solution: write to every feed from the Post Service

**Approach.** When a post is created, the Post Service looks up all the followers and writes the post into each of their feeds right away.

**Challenges.** It just doesn't work for big accounts. One server can't open enough connections or finish millions of writes within the time we have. And even if it could, the load would be wildly uneven: one Post Service server grinding through millions of writes while the server next to it sits idle. That makes the fleet hard to size and scale.

#### Good solution: async feed workers behind a queue

**Approach.** Since we can tolerate some delay, we put the fan-out work on a **queue** and let a fleet of **Feed Workers** process it. Any queue with at-least-once delivery that scales well will do. Amazon SQS is a good fit.

When a post is created, the Post Service drops a message with the post ID and creator ID onto the queue. A worker picks it up, looks up all of the creator's followers (using the Follow GSI), and adds the post to the front of each follower's precomputed feed.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway"]
    PS["Post Service"]
    FS["Follow Service"]
    FD["Feed Service"]
    Q[["Queue"]]
    W1["Feed Workers"]
    W2["Feed Workers"]
    W3["Feed Workers"]
    subgraph DB["DynamoDB"]
        POSTS["Posts<br/>- id (PK)<br/>- content<br/>- creatorId<br/>- createdAt"]
        PGSI["Post GSI<br/>- creatorId (PK)<br/>- createdAt (SK)"]
        FOLLOW["Follow<br/>- userFollowing (PK)<br/>- userFollowed (SK)<br/>- createdAt"]
        FGSI["Follow GSI<br/>- userFollowed (PK)<br/>- userFollowing (SK)"]
        PF["PrecomputedFeed<br/>- userId (PK)<br/>- createdAt (SK)<br/>- postId"]
    end
    C --> GW
    GW --> PS
    GW --> FS
    GW --> FD
    PS --> POSTS
    PS -->|"Post Create"| Q
    Q --> W1
    Q --> W2
    Q --> W3
    W1 --> FGSI
    W1 --> PF
    W2 --> PF
    W3 --> PF
    FS --> FOLLOW
    FD --> PF
    FD --> PGSI
```

**Challenges.** The workers need enormous throughput. Small accounts are easy, a few hundred writes each. Mega accounts with millions of followers are a lot of work. Messages also aren't equal: "fan out to 1 million followers" is a thousand times more work than "fan out to 1,000". We may need to split big jobs into smaller chunks.

*(extra)* Splitting is easy: the first worker pages through the follower list and enqueues one message per batch of, say, 1,000 followers. Because the queue is at-least-once, a message may be processed twice, so writing a post into a feed must be safe to repeat. Using the post ID as part of the feed row's key does that for free.

#### Great solution: async workers plus a hybrid feed

**Approach.** Keep the queue and workers, but be smart about **which** accounts we fan out on write.

For accounts with a huge following (think Justin Bieber, 90+ million followers), we **don't** precompute. We add a `precomputed` flag to the Follow table, set to false for follows of these big accounts. Workers skip those follows when fanning out.

On the read side, the Feed Service loads the user's precomputed feed and then **merges in** the recent posts from the few big accounts they follow that weren't precomputed. Those are cheap to fetch: a handful of Post GSI queries, and those posts are very likely already cached (see Deep Dive 3).

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway"]
    PS["Post Service"]
    FS["Follow Service"]
    FD["Feed Service"]
    Q[["Queue"]]
    W1["Feed Workers"]
    W2["Feed Workers"]
    W3["Feed Workers"]
    subgraph DB["DynamoDB"]
        POSTS["Posts<br/>- id (PK)<br/>- content<br/>- creatorId<br/>- createdAt"]
        PGSI["Post GSI<br/>- creatorId (PK)<br/>- createdAt (SK)"]
        FOLLOW["Follow<br/>- userFollowing (PK)<br/>- userFollowed (SK)<br/>- createdAt<br/>- precomputed"]
        FGSI["Follow GSI<br/>- userFollowed (PK)<br/>- userFollowing (SK)"]
        PF["PrecomputedFeed<br/>- userId (PK)<br/>- createdAt (SK)<br/>- postId"]
    end
    C --> GW
    GW --> PS
    GW --> FS
    GW --> FD
    PS --> POSTS
    PS -->|"Post Create"| Q
    Q --> W1
    Q --> W2
    Q --> W3
    W1 --> FGSI
    W1 --> PF
    W2 --> PF
    W3 --> PF
    FS --> FOLLOW
    FD --> PF
    FD --> FOLLOW
    FD -->|"merge posts from<br/>non-precomputed follows"| PGSI
```

So we choose fan-out on write or fan-out on read **per account**, and most users get a little of both. That's a great principle to say out loud: you rarely need one answer for everything. Handle the common case one way, the extreme case another, and combine them.

**Challenges.** Merging at read time means more work in the Feed Service. We tune the follower threshold above which an account is skipped by the workers to balance write cost against read cost.

*(extra)* ByteByteGo describes the same idea in its own words: a "push model" (fan-out on write) for normal users and a "pull model" (fan-out on read) for celebrities. It also points out a second benefit of pulling: we don't waste work precomputing feeds for **inactive users** who rarely log in.

### 3) How do we handle uneven reads of posts?

So far the Feed Service reads post content straight from the Posts table. Most posts get read for a few days and then never again. But a post from a huge account can get a flood of reads in its first few hours.

Remember the catch with DynamoDB: it scales well **if the load is spread evenly** across keys. Under the hood it's still real machines. If post 1 gets 500 reads per second and posts 2 to 1,000 get none, the partition holding post 1 gets hammered. That's a **hot key**. Luckily posts are almost never edited, which makes them easy to cache.

#### Good solution: a distributed (sharded) post cache

**Approach.** Put a cache between the readers and the Posts table. Since posts rarely change, give them a long time-to-live (TTL) and let the cache evict the least recently used posts (LRU). If the cache can hold most recent posts, nearly all reads stop at the cache. With N cache hosts of M memory each, it holds N times M worth of posts.

When a post is **edited** (not created), we invalidate its cache entry.

We'll use Redis, keyed by post ID, so posts spread evenly across the cache cluster.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway"]
    PS["Post Service"]
    FS["Follow Service"]
    FD["Feed Service"]
    Q[["Queue"]]
    W1["Feed Workers"]
    W2["Feed Workers"]
    W3["Feed Workers"]
    PC[("Post Cache<br/>Redis")]
    subgraph DB["DynamoDB"]
        POSTS["Posts<br/>- id (PK)<br/>- content<br/>- creatorId<br/>- createdAt"]
        PGSI["Post GSI<br/>- creatorId (PK)<br/>- createdAt (SK)"]
        FOLLOW["Follow<br/>- userFollowing (PK)<br/>- userFollowed (SK)<br/>- createdAt"]
        FGSI["Follow GSI<br/>- userFollowed (PK)<br/>- userFollowing (SK)"]
        PF["PrecomputedFeed<br/>- userId (PK)<br/>- createdAt (SK)<br/>- postId"]
    end
    C --> GW
    GW --> PS
    GW --> FS
    GW --> FD
    PS --> POSTS
    PS -->|"Post Create"| Q
    Q --> W1
    Q --> W2
    Q --> W3
    W1 --> PF
    W2 --> PF
    W3 --> PF
    FS --> FOLLOW
    FD --> PF
    FD --> PC
    PC --> POSTS
```

**Challenges.** The cache has **the same hot key problem** as the table. In a sharded cache, each post lives on exactly one node. The unlucky node that holds one or two viral posts gets most of the traffic, while the rest sit mostly idle. That makes it hard to scale.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    S1[("Main<br/>(0-100)")]
    S2[("Main<br/>(101-200)")]
    S3[("Main<br/>(201-300)")]
    C ==>|"viral post"| S1
    C --> S2
    C --> S3
```

#### Great solution: a redundant (replicated) post cache

**Approach.** Still a cache with a long TTL and LRU eviction. The difference is **how** we spread it. Instead of sharding (each post on exactly one node), we run several **independent copies** of the cache, and any copy can serve any post. A load balancer spreads requests across them, and the copies don't need to talk to each other.

Now a viral post's reads are split across all N copies instead of landing on one shard. We get N times the throughput for any hot key, with no coordination.

The cost is a few more cache misses. For a brand-new viral post, each of the N copies misses once, so the database sees N reads instead of 1. But N reads is nothing compared to the millions we'd see without a cache.

**Challenges.** Every copy holds the same posts, so in total we can cache fewer distinct posts than with sharding. That's acceptable: the copies hold the popular posts, and DynamoDB can handle the long tail of less popular ones without trouble.

*(extra)* A common middle ground in production: shard the cache normally, but detect hot keys and replicate only those to several nodes, or keep a tiny in-process cache on each Feed Service host for the hottest few hundred posts.

---

## Final Design

After applying the "Great" solutions, the whiteboard should look roughly like this:

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway"]
    PS["Post Service"]
    FS["Follow Service"]
    FD["Feed Service"]
    Q[["Queue"]]
    W1["Feed Workers"]
    W2["Feed Workers"]
    W3["Feed Workers"]
    PC1[("Post Cache")]
    PC2[("Post Cache")]
    PC3[("Post Cache<br/>Redis")]
    subgraph DB["DynamoDB"]
        POSTS["Posts<br/>- id (PK)<br/>- content<br/>- creatorId<br/>- createdAt"]
        PGSI["Post GSI<br/>- creatorId (PK)<br/>- createdAt (SK)"]
        FOLLOW["Follow<br/>- userFollowing (PK)<br/>- userFollowed (SK)<br/>- createdAt"]
        FGSI["Follow GSI<br/>- userFollowed (PK)<br/>- userFollowing (SK)"]
        PF["PrecomputedFeed<br/>- userId (PK)<br/>- createdAt (SK)<br/>- postId"]
    end
    C --> GW
    GW --> PS
    GW --> FS
    GW --> FD
    PS --> POSTS
    PS -->|"Post Create"| Q
    Q --> W1
    Q --> W2
    Q --> W3
    W1 --> PF
    W2 --> PF
    W3 --> PF
    FS --> FOLLOW
    FD --> PF
    FD --> PGSI
    FD --> PC1
    FD --> PC2
    FD --> PC3
    PC1 --> POSTS
    PC2 --> POSTS
    PC3 --> POSTS
```

| Component | What it does |
|---|---|
| API Gateway / Load Balancer | Routing, authentication, spreading load across stateless services |
| Post Service | Saves new posts and puts a "Post Create" message on the queue |
| Follow Service | Writes follow rows. The Follow GSI answers "who follows this user?" |
| Feed Service | Reads the precomputed feed, merges in posts from big accounts, loads post content from the cache, returns one page |
| Queue (SQS) | Holds fan-out jobs so post creation stays fast. At-least-once delivery |
| Feed Workers | Look up a creator's followers and add the post to each follower's precomputed feed. Skip big accounts |
| Post Cache (Redis, replicated) | Several independent copies so viral posts are spread across all of them. Long TTL, LRU eviction |
| DynamoDB | Posts (+ Post GSI by creator and time), Follow (+ Follow GSI reversed), PrecomputedFeed (~200 post IDs per user) |

### The whole flow, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant A as Author App
    participant PS as Post Service
    participant Q as Queue
    participant W as Feed Workers
    participant DB as DynamoDB
    participant R as Reader App
    participant FD as Feed Service
    participant PC as Post Cache
    A->>PS: POST /posts (content)
    PS->>DB: save post
    PS->>Q: Post Create (postId, creatorId)
    PS-->>A: postId
    Q->>W: pick up job
    W->>DB: read followers from Follow GSI
    alt creator is a normal account
        W->>DB: add postId to each follower PrecomputedFeed
    else creator is a big account
        W->>W: skip, followers will pull at read time
    end
    R->>FD: GET /feed (cursor)
    FD->>DB: read PrecomputedFeed for this user
    FD->>DB: read recent posts of big accounts from Post GSI
    FD->>FD: merge and sort newest first, cut to pageSize
    FD->>PC: get post contents by id
    PC-->>FD: posts (misses filled from DynamoDB)
    FD-->>R: items and nextCursor
```

---

## More Follow-up Questions *(extra)*

**What happens to the precomputed feed when someone follows a new account?**
Their old posts aren't in your feed yet. The Follow Service can drop a small "backfill" job on the queue that pulls the new account's latest posts and merges them into your feed. Or skip it: new posts will show up from now on, and most products are fine with that.

**And when someone unfollows, or a post is deleted?**
Simplest answer: filter at read time. The Feed Service drops posts whose author you no longer follow, or that are marked deleted, when it builds the page. A background job can clean up the stored feed later. That's much cheaper than trying to remove a post from millions of feeds right away.

**How do you return a "full" post, with author name and photo, not just an ID?**
The feed only stores IDs. The Feed Service "hydrates" them: it fetches post content from the Post Cache and author details from a User Cache, then builds the response. ByteByteGo draws exactly this, with separate post and user caches.

**Where do images and videos go?**
In blob storage like S3, served through a CDN. The post only stores URLs. The feed never touches the media bytes.

**Should the precomputed feed live in DynamoDB or Redis?**
Both work. Hello Interview keeps it in DynamoDB. ByteByteGo keeps it in a **news feed cache** (for example a Redis list or sorted set per user, trimmed to a few hundred IDs). Redis is faster, but it's memory, so you cap it hard and rebuild from the database if it's lost.

**How do followers find out there's something new?**
A Notification Service can send push notifications for important posts, or the app can poll lightly and show a "new posts" pill at the top. We don't need real-time delivery, the requirement is under 1 minute.

**What if the interviewer wants a ranked feed instead of newest first?**
Keep the same pipeline to gather candidates (precomputed feed plus big accounts), then add a ranking step that scores maybe a few hundred candidates with a model before cutting to a page. The cursor then can't be a plain timestamp. It becomes an opaque token that remembers the ranked list.

**How do you stop spam posting?**
Rate-limit posts per user at the API Gateway. ByteByteGo calls this out as one of the web tier's main jobs.

**How do you handle likes and comment counts?** (if moved above the line)
Keep counters in a separate fast store (Redis counters) and update them asynchronously. ByteByteGo's cache layout has separate layers for the feed, content, the social graph, user actions and counters.

---

## What is Expected at Each Level?

**Mid-level (E4).** Mostly breadth (about 80% breadth, 20% depth). Clear API endpoints and data model, and a working high-level design that meets the requirements. Some of the "good" solutions are a bonus, but nobody expects every scaling edge case. It's fine if the interviewer drives the later part.

**Senior (E5).** About 60% breadth, 40% depth. Move quickly through the high-level design and spend real time on **at least two** deep dives. You should know the fan-out options cold (on read, on write, hybrid), bring up the fan-out and hot-spot problems yourself, and explain trade-offs in scalability, performance and maintainability.

**Staff+ (E6+).** About 40% breadth, 60% depth. Likely covers **all** the deep dives, and maybe some new ones. Raise problems before you're asked, talk about performance tuning, and draw on real experience with the technologies. The interviewer should only need to focus the discussion, not steer it.

---

## Common Mistakes

- Getting stuck on one scaling problem before the basic design works end to end.
- Building every feed on read and not noticing it falls over when someone follows thousands of accounts.
- Fan-out on write for everyone, with no plan for the account with 90 million followers.
- Doing the fan-out inside the post request instead of in the background, even though we have a 1-minute budget.
- Storing whole posts in each feed instead of just IDs.
- Adding a cache and calling it done, without noticing the cache has the same hot key problem.
- Reaching for a graph database when one-step follow lookups are all we need.
- Page numbers instead of a cursor for an infinite-scroll feed.
- *(extra)* Sending the `userId` in the request body instead of taking it from the JWT.

---

## Real-World Trivia *(extra)*

Nice to drop in at senior or staff level. Don't build your answer around it.

- Facebook caps personal profiles at **5,000 friends**. Bigger audiences have to use Pages or the follow feature.
- Twitter famously moved from pure fan-out on read to fan-out on write for timelines, then added the hybrid "don't fan out celebrities" approach.
- Facebook's social graph lives in **TAO**, a graph-aware caching layer on top of MySQL, rather than in a general-purpose graph database.

<!-- QUIZ-START -->

---

## Quiz & Flashcards <a id="quiz-and-flashcards"></a>

> Also available as a separate file: [15-news-feed-quiz.md](15-news-feed-quiz.md). All topics together: [00-all-topics-quiz.md](00-all-topics-quiz.md). Click each item to reveal the answer.

### Flashcards

<details><summary><b>1.</b> What are the four core functional requirements of the news feed?</summary>

Users can create posts, follow other people, view a newest-first feed of posts from people they follow, and page through that feed.

</details>

<details><summary><b>2.</b> Which features are explicitly out of scope?</summary>

Liking and commenting on posts, and private or restricted-visibility posts.

</details>

<details><summary><b>3.</b> How long can a new post take to show up in followers' feeds, and why does that matter?</summary>

Up to 1 minute (eventual consistency). That staleness budget is what lets us do the fan-out work in the background through a queue.

</details>

<details><summary><b>4.</b> What latency target do posting and loading the feed have?</summary>

Under 500 ms.

</details>

<details><summary><b>5.</b> What scale and follow limits must the system support?</summary>

2 billion users, and an unlimited number of follows and followers per user.

</details>

<details><summary><b>6.</b> What are the three core entities?</summary>

User, Follow (a one-way "A follows B" link, modeled as its own entity), and Post.

</details>

<details><summary><b>7.</b> Why is following an account a `PUT` instead of a `POST`?</summary>

Following is a yes/no state, so `PUT` is idempotent. Calling it twice (for example a double-click) has the same effect as once and creates no duplicate row.

</details>

<details><summary><b>8.</b> What is the feed cursor, and why use it instead of page numbers?</summary>

The cursor is the timestamp of the oldest post the user has seen. With page numbers, new posts at the top shift everything down and cause duplicates; a timestamp anchor does not move.

</details>

<details><summary><b>9.</b> What are the keys of the Follow table and its GSI?</summary>

Follow table: `userFollowing` as partition key, `userFollowed` as sort key. The Follow GSI flips them, so it can answer "who follows this user?"

</details>

<details><summary><b>10.</b> Why add a Post GSI, and what are its keys?</summary>

The Posts table is keyed by post ID, so it can't quickly return a user's posts newest first. The Post GSI uses `creatorId` as partition key and `createdAt` as sort key.

</details>

<details><summary><b>11.</b> Why not use a graph database like Neo4j for follows?</summary>

Graph databases shine for multi-step walks like friends-of-friends. We only ask one-step questions, so a key-value table with a GSI is enough and avoids hard questions about scaling the graph DB.

</details>

<details><summary><b>12.</b> What is fan-out on read?</summary>

Building the feed at read time: look up everyone the user follows, query each one's recent posts, then merge and sort. It turns one request into thousands of DB queries for heavy followers.

</details>

<details><summary><b>13.</b> What is fan-out on write?</summary>

When someone posts, push the post ID into each follower's precomputed feed right away, so reading the feed is a single cheap lookup.

</details>

<details><summary><b>14.</b> How big is the PrecomputedFeed table at full scale?</summary>

About 200 post IDs × ~10 bytes = ~2 KB per user, so about 4 TB for 2 billion users, which is very reasonable.

</details>

<details><summary><b>15.</b> What happens if a user scrolls past the ~200 precomputed posts?</summary>

Fall back to the naive fan-out-on-read path for older posts. Almost nobody scrolls that far, and the 200 cap can be tuned.

</details>

<details><summary><b>16.</b> What is the celebrity problem?</summary>

With fan-out on write, one post from an account with ~90 million followers means ~90 million feed writes, which one request or server cannot handle.

</details>

<details><summary><b>17.</b> How does the hybrid feed handle big accounts?</summary>

A `precomputed` flag on the Follow row is false for big accounts, so workers skip them. The Feed Service merges those accounts' recent posts in at read time from the Post GSI.

</details>

<details><summary><b>18.</b> Why must writing a post into a feed be safe to repeat?</summary>

The queue (e.g. SQS) is at-least-once, so a message may be processed twice. Using the post ID as part of the feed row's key makes the write idempotent.

</details>

<details><summary><b>19.</b> What is the downside of a replicated post cache compared to a sharded one?</summary>

Every copy holds the same posts, so fewer distinct posts fit in total. That's acceptable because copies hold popular posts and DynamoDB handles the long tail.

</details>

<details><summary><b>20.</b> How should unfollows and deleted posts be handled in precomputed feeds?</summary>

Filter them out at read time in the Feed Service, and clean up stored feeds later with a background job, instead of removing them from millions of feeds right away.

</details>

### Quiz

**1. Roughly what is the read-to-write ratio from the back-of-the-envelope numbers?**

- A) 1 to 1
- B) 50 to 1
- C) 5 to 1
- D) 1,000 to 1

<details><summary>Answer</summary>

**B.** ~10 billion feed reads a day versus ~200 million posts a day is about 50 to 1. That read-heavy shape is why we do the work at write time; 1 to 1 would not justify precomputing.

</details>

**2. Where does the backend get the current user's ID when creating a post or following someone?**

- A) From a `userId` field in the request body
- B) From a query string parameter
- C) From the Follow table
- D) From the session or JWT in the auth header

<details><summary>Answer</summary>

**D.** Users are assumed logged in and the ID comes from the JWT. Sending `userId` in the body is listed as a common mistake because a client could impersonate someone else.

</details>

**3. In the Follow table, which query does the Follow GSI make cheap?**

- A) "Who follows user B?"
- B) "Does A follow B?"
- C) "Who does A follow?"
- D) "What are B's newest posts?"

<details><summary>Answer</summary>

**A.** The GSI flips the keys so `userFollowed` is the partition key, giving a range query for all followers. "Who does A follow?" is already served by the base table's partition key.

</details>

**4. The interviewer asks you to sketch the feed endpoint before you have fixed scaling. What is the best move?**

- A) Stop and design fan-out on write before finishing the API
- B) Skip the feed and spend the time on the Post schema
- C) Build the naive fan-out-on-read version end to end, say out loud it won't scale, and fix it in the deep dives
- D) Pick a graph database so the feed scales automatically

<details><summary>Answer</summary>

**C.** Covering breadth first and naming the scaling problem is the recommended approach. Getting stuck on one scaling problem before the design is complete is a very common way to fail.

</details>

**5. A user follows 10,000 accounts. What is the "great" solution from Deep Dive 1?**

- A) Add more Feed Service servers so each read finishes faster
- B) Precompute the feed (fan-out on write) into a PrecomputedFeed table of recent post IDs
- C) Cache the Follow table in Redis
- D) Use page numbers so fewer posts are sorted

<details><summary>Answer</summary>

**B.** Precomputing turns the read into a single lookup by user ID. More servers don't remove the thousands of DB queries each read still triggers, which is the real problem with fan-out on read.

</details>

**6. Why does the PrecomputedFeed store only post IDs, not full posts?**

- A) To keep each feed tiny (~2 KB per user) and avoid duplicating post content across millions of feeds
- B) Because DynamoDB cannot store JSON
- C) So posts can be ranked by an ML model
- D) Because post IDs are required for the cursor

<details><summary>Answer</summary>

**A.** IDs keep storage around 4 TB total, and content is hydrated from the post cache. Storing whole posts in every feed is listed as a common mistake; DynamoDB can store JSON fine.

</details>

**7. What is the "bad" solution for the celebrity problem, and why does it fail?**

- A) A queue with feed workers, because queues are too slow
- B) The hybrid feed, because merging is too expensive
- C) A replicated cache, because it holds fewer posts
- D) The Post Service writes to every follower's feed inline, because one server can't finish millions of writes and load becomes wildly uneven

<details><summary>Answer</summary>

**D.** Inline fan-out can't open enough connections or finish in time, and one server grinds while others sit idle. The queue with workers is the "good" fix, not the bad one.

</details>

**8. A fan-out message for an account with 1 million followers is 1,000× more work than one with 1,000 followers. How do you handle it?**

- A) Process it on the Post Service before returning
- B) Drop the message and let followers pull
- C) Have the first worker page through followers and enqueue one message per batch of about 1,000 followers
- D) Give that message its own dedicated database

<details><summary>Answer</summary>

**C.** Splitting big jobs into chunks spreads work evenly across the worker fleet. Doing it in the Post Service brings back the bad solution's latency and uneven load.

</details>

**9. In the hybrid ("great") design, how does a follower see a celebrity's new post?**

- A) The Feed Service reads that celebrity's recent posts from the Post GSI and merges them with the precomputed feed at read time
- B) Feed Workers write it into every follower's feed anyway, just slower
- C) A push notification delivers the full post
- D) The follower must open the celebrity's profile page

<details><summary>Answer</summary>

**A.** Follows of big accounts have `precomputed = false`, so workers skip them and the Feed Service pulls them in at read time. Writing to all followers anyway is exactly the celebrity problem we wanted to avoid.

</details>

**10. What knob do you tune in the hybrid design to balance write cost against read cost?**

- A) The cache TTL
- B) The follower threshold above which an account is not fanned out
- C) The page size
- D) The number of DynamoDB tables

<details><summary>Answer</summary>

**B.** A higher threshold means more write work; a lower one means more merging at read time. The cache TTL affects post caching, not the fan-out trade-off.

</details>

**11. Besides cutting write cost, what extra benefit of pulling (fan-out on read) for celebrities does ByteByteGo mention?**

- A) It makes ranking easier
- B) It removes the need for a cursor
- C) It avoids wasting work precomputing feeds for inactive users
- D) It guarantees strong consistency

<details><summary>Answer</summary>

**C.** Pulling means inactive users who rarely log in don't get feeds built for nothing. It does not give strong consistency; the system is eventually consistent by design.

</details>

**12. Why is a sharded Redis post cache only the "good" solution for hot posts?**

- A) Redis cannot store posts with a long TTL
- B) It needs invalidation on every new post
- C) It holds fewer distinct posts than a replicated cache
- D) Each post lives on exactly one node, so a viral post still hammers one node

<details><summary>Answer</summary>

**D.** Sharding by post ID has the same hot key problem as the table. Holding fewer distinct posts is actually the downside of the replicated cache, not the sharded one.

</details>

**13. With N independent replicated cache copies, what happens for a brand-new viral post?**

- A) Each copy misses once, so the database sees N reads, then reads are spread across all N copies
- B) Only one copy ever caches it, so the database sees 1 read
- C) The copies sync with each other, so there are no misses
- D) The post bypasses the cache entirely

<details><summary>Answer</summary>

**A.** N misses is tiny compared to millions of uncached reads, and you get N× throughput for the hot key. The copies don't talk to each other, so there is no syncing.

</details>

**14. When should a post's cache entry be invalidated?**

- A) When it is created
- B) When it is edited
- C) Every minute
- D) When a new follower is added

<details><summary>Answer</summary>

**B.** Posts rarely change, so they get a long TTL with LRU eviction and are only invalidated on edit. Invalidating on create makes no sense because a new post isn't cached yet.

</details>

**15. What does a senior (E5) candidate need to show that a mid-level (E4) candidate does not?**

- A) Only clear API endpoints and a data model
- B) Coverage of every deep dive plus new ones, with no steering
- C) A fast high-level design, real depth on at least two deep dives, and raising fan-out and hot-spot problems themselves
- D) Exact column types for every table

<details><summary>Answer</summary>

**C.** Senior is about 60% breadth / 40% depth with fan-out on read, write and hybrid known cold. Covering all deep dives without steering is the Staff+ bar, not senior.

</details>

<!-- QUIZ-END -->
