# Design a News Feed (Facebook-style): Quiz & Flashcards

> Test yourself on [15-news-feed-detailed.md](15-news-feed-detailed.md). Click each item to reveal the answer.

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
