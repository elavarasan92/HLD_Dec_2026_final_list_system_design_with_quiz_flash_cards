# System Design Fundamentals: Quiz & Flashcards

> 430 flashcards and 353 multiple-choice questions in one file. Part A tests [00-system-design-fundamentals.md](00-system-design-fundamentals.md), including Senior / Staff / Principal expectations. Part B covers the core concepts chapter by chapter. Click each item to reveal the answer. Topic-specific quizzes are in [00-all-topics-quiz.md](00-all-topics-quiz.md).

## Index <a id="index"></a>

**Part A: Fundamentals across the 21 topics**

- [A1. Interview framework](#fundamentals-a1)
- [A2. Back-of-envelope numbers](#fundamentals-a2)
- [A3. Building blocks](#fundamentals-a3)
- [A4. Core patterns](#fundamentals-a4)
- [A5. Cross-cutting concerns](#fundamentals-a5)
- [A6. Topic-to-fundamentals map](#fundamentals-a6)
- [A7. Expectations by level](#fundamentals-a7)
- [A8. Red flags & anti-patterns](#fundamentals-a8)
- [A9. Cheat sheet rapid-fire](#fundamentals-a9)

**Part B: Core concepts**

- [1. Distributed System Fundamentals](#concepts-1)
- [2. Back-of-the-Envelope Estimation](#concepts-2)
- [3. Network Essentials](#concepts-3)
- [4. Real-Time Communication](#concepts-4)
- [5. DNS](#concepts-5)
- [6. Proxies](#concepts-6)
- [7. Load Balancing](#concepts-7)
- [8. API Gateway](#concepts-8)
- [9. Rate Limiting](#concepts-9)
- [10. Caching](#concepts-10)
- [11. CDN](#concepts-11)
- [12. Data Partitioning](#concepts-12)
- [13. Redundancy & Replication](#concepts-13)
- [14. CAP Theorem & beyond](#concepts-14)
- [15. Databases](#concepts-15)
- [16. Indexes](#concepts-16)
- [17. Bloom Filters](#concepts-17)
- [18. Quorum](#concepts-18)
- [19. Leader & Follower and Heartbeat](#concepts-19)
- [20. Checksums](#concepts-20)
- [21. Distributed Messaging](#concepts-21)
- [22. Distributed File Systems](#concepts-22)
- [23. Security](#concepts-23)
- [24. Architecture Trade-offs](#concepts-24)
- [25. Senior / Staff / Principal Interview Expectations](#concepts-25)

---

# Part A: Fundamentals across the 21 topics

## A1. Interview framework <a id="fundamentals-a1"></a>

> Source: [00-system-design-fundamentals.md](00-system-design-fundamentals.md)

### Flashcards

<details><summary><b>1.</b> What are the five steps of the interview framework, in order?</summary>

Requirements → core entities → API (or system interface) → high-level design → deep dives.

</details>

<details><summary><b>2.</b> How many functional requirements should you keep, and what happens to the rest?</summary>

Keep three to five. Everything else goes "below the line" as out of scope, which shows product sense and saves time.

</details>

<details><summary><b>3.</b> Why do non-functional requirements matter more than functional ones?</summary>

They decide which deep dives you do. Each non-functional requirement usually maps to one deep dive.

</details>

<details><summary><b>4.</b> How do you turn "low latency" into a strong non-functional requirement?</summary>

Make it specific, measurable and tied to the system, for example "redirect in under ~100 ms" for a URL shortener.

</details>

<details><summary><b>5.</b> What does "split definition from instance" mean for core entities?</summary>

Model the template and each run separately: Job vs Execution, Fare vs Ride, Template vs Notification.

</details>

<details><summary><b>6.</b> Give examples of "hidden entities" that make a design work.</summary>

Inbox per device (WhatsApp), Reservation (Order Management), Outbox (Notification System), Tenant catalog (Multi-Tenant SaaS), PrecomputedFeed (News Feed).

</details>

<details><summary><b>7.</b> How should you build the high-level design?</summary>

One functional requirement at a time, starting with the simplest thing that works. Say out loud where it breaks and promise to fix it in the deep dives.

</details>

<details><summary><b>8.</b> What are the two main ways to pick deep dives?</summary>

Follow the numbers (the biggest number is usually the bottleneck) and follow the hardest guarantee ("never oversell", "never lose a log").

</details>

<details><summary><b>9.</b> What is the time budget for a ~45-minute interview?</summary>

Requirements ~5 min, entities ~2, API ~5, high-level design ~10–15, deep dives ~10–15. Still drawing the basic design after 20 minutes means you are behind.

</details>

<details><summary><b>10.</b> How do data-processing and component questions change the framework?</summary>

Data-processing questions use a system interface (input/output) and a data flow instead of a user API. Component questions start with a correct single node, then distribute it.

</details>

### Quiz

**1. Which of these is a strong non-functional requirement?**

- A) "The system should be scalable"
- B) "Handle 10k clicks per second at peak"
- C) "Low latency everywhere"
- D) "Highly available"

<details><summary>Answer</summary>

**B.** It is specific and measurable. "Scalable" (A) is the weak version of the same idea, with no number to design against.

</details>

**2. A non-functional requirement says "never lose data". Which deep dive fits it best?**

- A) CDN and read replicas
- B) Per-tenant rate limits
- C) WebSockets and SSE
- D) Durable queue first, outbox, replication and reconciliation

<details><summary>Answer</summary>

**D.** Durability needs durable buffers and recovery paths. A CDN (A) is for low-latency reads, not for avoiding data loss.

</details>

**3. In Uber, which request body for creating a ride follows "never trust the client"?**

- A) `POST /rides { fareId }`
- B) `POST /rides { price }`
- C) `POST /rides { userId, price }`
- D) `POST /rides { price, timestamp }`

<details><summary>Answer</summary>

**A.** The server looks up the price from its own fare record. Sending `price` (B) lets the client pick what it pays.

</details>

**4. Why present deep dives as bad → good → great?**

- A) It makes the interview last longer
- B) Interviewers only accept the great answer
- C) It shows you understand why each option fails, not just a memorised answer
- D) It avoids having to talk about trade-offs

<details><summary>Answer</summary>

**C.** Naming the weak option and its limit shows real understanding of the trade-off. It is the opposite of avoiding trade-offs (D).

</details>

**5. You are asked to design a rate limiter (a component question). Where should you start?**

- A) Multi-region replication
- B) A single node with the right data structure and algorithm, then distribute it
- C) The public REST API and pagination
- D) The CDN layout

<details><summary>Answer</summary>

**B.** Component questions start by making one node correct. Jumping to multi-region (A) skips the core algorithm.

</details>

**6. How should an API handle slow work such as log ingestion?**

- A) Block until the work is fully processed
- B) Ask the client to retry until done
- C) Return a 500 so the client backs off
- D) Return early, for example `202 Accepted` or an ID to poll

<details><summary>Answer</summary>

**D.** Returning early with 202 or a submission ID keeps the API fast. Blocking (A) ties up connections and hurts latency.

</details>

**7. During the high-level design you notice fan-out on read won't scale. What should you do?**

- A) Say it out loud and promise to fix it in the deep dives
- B) Stop and fully solve it before continuing
- C) Ignore it and hope the interviewer misses it
- D) Switch to a different problem

<details><summary>Answer</summary>

**A.** Get a naive version working end to end, then name its flaws. Getting lost in one scaling problem early (B) is a red flag.

</details>

**8. For a data-processing question like a web crawler, what replaces the user-facing API step?**

- A) A list of UI screens
- B) A database schema only
- C) A system interface (input/output) and a data flow
- D) A pricing model

<details><summary>Answer</summary>

**C.** The data flow becomes the scaffolding of the pipeline. A schema alone (B) doesn't describe the steps a record goes through.

</details>

[Back to index](#index)

## A2. Back-of-envelope numbers <a id="fundamentals-a2"></a>

> Source: [00-system-design-fundamentals.md](00-system-design-fundamentals.md)

### Flashcards

<details><summary><b>1.</b> What is the purpose of back-of-envelope estimation?</summary>

To find the bottleneck, not to be precise. A number is only worth saying if it changes the design.

</details>

<details><summary><b>2.</b> How many seconds are in a day, rounded, and what does 1M/day become?</summary>

About 86,400 ≈ 10^5 seconds. 1M per day ≈ 12/s, 100M per day ≈ 1,200/s, 1B per day ≈ 12k/s.

</details>

<details><summary><b>3.</b> Rough latencies for memory, SSD and HDD?</summary>

Memory ~100 ns, SSD random read ~0.1 ms, HDD seek ~10 ms. Memory is ~1,000x faster than SSD, which is ~100x faster than HDD.

</details>

<details><summary><b>4.</b> How slow is a cross-continent or cross-ocean round trip?</summary>

About 50–150 ms. It's the slowest common operation, which is why servers and caches go near users.

</details>

<details><summary><b>5.</b> How many simple ops per second can one Redis node handle?</summary>

About 100k–200k simple ops/s, single-threaded, with ~32–50 GB usable memory.

</details>

<details><summary><b>6.</b> What is the input limit of one Kinesis shard?</summary>

1 MB/s or 1,000 records/s.

</details>

<details><summary><b>7.</b> What is the formula for QPS?</summary>

QPS = DAU × actions per user per day / 10^5. Then multiply by 2–10x for peak (more for flash sales).

</details>

<details><summary><b>8.</b> What is the formula for storage?</summary>

Items × size × retention, times the replication factor (×3) when it matters.

</details>

<details><summary><b>9.</b> Why "compare to one box" after estimating?</summary>

If the data or load fits in one DB, one Redis or one machine's network, you can say "we don't need to shard yet".

</details>

<details><summary><b>10.</b> What should every estimate end with?</summary>

A conclusion that drives the design: "read-heavy, so cache", "write-heavy", "memory-bound", "I/O-bound" or "fits on one box".

</details>

### Quiz

**1. 100M events per day is roughly how many per second?**

- A) 12/s
- B) 120/s
- C) 1,200/s
- D) 12,000/s

<details><summary>Answer</summary>

**C.** 100M / 10^5 ≈ 1,000, about 1,200/s. 12/s (A) is the rate for 1M per day.

</details>

**2. Uber has 10M drivers pinging every 5 s. What does that tell you?**

- A) ~2M writes/s, so locations go to Redis, not the main DB
- B) ~350 writes/s, so one Postgres is fine
- C) ~20k writes/s, so add read replicas
- D) The bottleneck is ride creation

<details><summary>Answer</summary>

**A.** 10M / 5 s = 2M writes/s, a firehose for an in-memory store. 350/s (B) is the ride creation rate, not the location rate.

</details>

**3. Netflix: 2M concurrent viewers at 5 Mbps. What is the conclusion?**

- A) One big origin server can handle it
- B) Store videos in the database
- C) Use WebSockets for video
- D) ~10 Tbps, so a CDN is the only way

<details><summary>Answer</summary>

**D.** 10 Tbps can't come from one origin. A single big server (A) is the classic "bigger machine" mistake.

</details>

**4. URL Shortener: 1B links × 500 B ≈ 500 GB. What should you say?**

- A) We must shard across 50 nodes
- B) It fits on one database; no sharding needed yet
- C) It needs a data warehouse
- D) It must live only in Redis

<details><summary>Answer</summary>

**B.** 500 GB fits comfortably on one DB, and saying so is a good signal. Sharding it (A) is over-engineering.

</details>

**5. Distributed Cache: 1 TB of data, ~25–50 GB per node, 100k rps total. What is the constraint?**

- A) Memory, not throughput (~40 primaries, only ~2.5k rps each)
- B) CPU throughput per node
- C) Network latency across oceans
- D) Disk seeks

<details><summary>Answer</summary>

**A.** Node count is driven by memory; each node gets a light 2.5k rps. Throughput (B) is far below Redis's ~100k ops/s limit.

</details>

**6. Why must a 50 GB Dropbox file be chunked?**

- A) S3 cannot store files that big
- B) CDNs reject large files
- C) Databases need small rows
- D) At 100 Mbps it takes ~4,000 s, too long for one request to survive

<details><summary>Answer</summary>

**D.** A single hour-long request will fail; chunks allow resume and parallelism. S3 (A) can store such files with multipart upload.

</details>

**7. What is the maximum SQS delivery delay?**

- A) 1 minute
- B) 15 minutes
- C) 1 hour
- D) 24 hours

<details><summary>Answer</summary>

**B.** SQS delay is capped at 15 minutes, which is why the Task Scheduler Watcher loads only the next few minutes. 24 hours (D) is far beyond the cap.

</details>

**8. Online Judge needs ~1,667 cores at peak. What is the right conclusion?**

- A) Buy one very large machine
- B) Run code on the API servers
- C) Scale out workers behind a queue
- D) Use a CDN

<details><summary>Answer</summary>

**C.** The load needs horizontal scale-out with a queue. A bigger machine (A) has a hard ceiling and is a single point of failure.

</details>

[Back to index](#index)

## A3. Building blocks <a id="fundamentals-a3"></a>

> Source: [00-system-design-fundamentals.md](00-system-design-fundamentals.md)

### Flashcards

<details><summary><b>1.</b> What is the difference between an L4 and an L7 load balancer?</summary>

L4 forwards TCP connections without reading HTTP (cheap, good for WebSockets). L7 reads paths, headers and cookies, so it can route by path, terminate TLS and hash-route.

</details>

<details><summary><b>2.</b> Why does round-robin load balancing break stateful tiers?</summary>

Requests for the same document or user land on different servers. Use consistent hashing on the routing key instead.

</details>

<details><summary><b>3.</b> What does an API gateway do?</summary>

It's the single front door: authentication, rate limiting, routing and sometimes validation and tenant resolution. It turns the JWT into user/tenant context.

</details>

<details><summary><b>4.</b> Why must big files bypass the API gateway?</summary>

Gateways have payload limits (AWS API Gateway: 10 MB). Use pre-signed URLs so clients upload straight to blob storage.

</details>

<details><summary><b>5.</b> Why is "a bigger machine" always the bad answer?</summary>

Vertical scaling has a hard ceiling, needs downtime and is a single point of failure.

</details>

<details><summary><b>6.</b> Name three tiers that are necessarily stateful.</summary>

WebSocket servers, the OT server per document, and an in-memory quadtree. Say how you route to them (consistent hashing, registry, pub/sub).

</details>

<details><summary><b>7.</b> How do you stop a launch from stampeding the CDN origin?</summary>

Use an origin shield (a middle tier that collapses misses) and pre-warm caches for known launches.

</details>

<details><summary><b>8.</b> What should never be cached on a CDN?</summary>

Personalised or fast-changing data, such as seat availability in BookMyShow.

</details>

<details><summary><b>9.</b> Which Redis command gives a lock or hold that expires by itself?</summary>

`SET key val NX EX ttl`. It only succeeds if the key is free and expires automatically.

</details>

<details><summary><b>10.</b> Which Redis structure powers leaderboards and waiting rooms?</summary>

Sorted sets (`ZADD`, `ZRANGE ... REV`), also used for seat holds scored by expiry and near-term job queues.

</details>

<details><summary><b>11.</b> How do you get O(1) LRU in a cache?</summary>

A hash table plus a doubly linked list. LFU resists one-off scans better.

</details>

<details><summary><b>12.</b> How does Redis expire keys?</summary>

Lazily on read (no one sees stale keys) and actively in the background (unread keys don't leak memory).

</details>

<details><summary><b>13.</b> How many hash slots does Redis Cluster use, and what are hash tags for?</summary>

16,384 slots. Hash tags like `{alice}` keep related keys in one slot so multi-key Lua scripts work.

</details>

<details><summary><b>14.</b> What delivery guarantee does Redis Pub/Sub give?</summary>

At-most-once, and it stores nothing. Only safe if something durable (like WhatsApp's Inbox) sits behind it.

</details>

<details><summary><b>15.</b> When is a relational DB the right default?</summary>

When unsure ("pick Postgres") and wherever correctness matters: inventory, orders, payments, bookings, tenant catalog.

</details>

<details><summary><b>16.</b> What does "zero rows changed" mean in a conditional update?</summary>

Someone else already won the race (e.g. `UPDATE ... WHERE status='PENDING'` found no matching row).

</details>

<details><summary><b>17.</b> What is the golden rule for querying Cassandra?</summary>

Design a table per query and always query with the partition key; otherwise it's a full scan.

</details>

<details><summary><b>18.</b> How do you stop a Cassandra partition growing forever?</summary>

Add a time component to the key, like `(service_name, log_date)`.

</details>

<details><summary><b>19.</b> What is a pre-signed URL and why use it?</summary>

A short-lived signed URL that lets the client PUT or GET one object directly. Our servers become the control plane and never touch file bytes.

</details>

<details><summary><b>20.</b> What goes on a queue: the payload or a reference?</summary>

Only IDs or URLs. Big payloads go to S3.

</details>

<details><summary><b>21.</b> Main differences between SQS and Kafka?</summary>

SQS: each message to one consumer, delayed delivery, visibility timeout and DLQ built in. Kafka: append-only log, replay, many consumer groups, per-partition order.

</details>

<details><summary><b>22.</b> When should Kafka consumers commit offsets?</summary>

After processing, not before, or a crash loses work. This makes delivery at-least-once, so consumers must be idempotent.

</details>

<details><summary><b>23.</b> What is a watermark in stream processing?</summary>

A claim that "I've seen everything up to time T". Later events go to a side output/DLQ or are fixed by reconciliation.

</details>

<details><summary><b>24.</b> How should Elasticsearch be kept in sync with the database?</summary>

Never dual-write. Write to the source DB and stream CDC → Kafka → Indexer → Elasticsearch (~1–2 s lag).

</details>

<details><summary><b>25.</b> What is a durable workflow engine (Temporal, Step Functions) good for?</summary>

Long multi-step processes and "wait for a human with a timeout", persisting each step so it survives crashes. Activities must still be idempotent.

</details>

### Quiz

**1. Which load balancer did WhatsApp use for WebSockets, and why?**

- A) L7, to read cookies
- B) L4, because no HTTP features are needed
- C) DNS round robin, to avoid a load balancer
- D) L7, to terminate TLS per message

<details><summary>Answer</summary>

**B.** L4 is cheap and fine for long-lived connections. L7 (A) adds HTTP parsing that WebSockets here don't need.

</details>

**2. You have 20 API gateway instances each keeping rate-limit counts in memory. What's wrong?**

- A) Nothing; in-memory is fastest
- B) Gateways can't rate limit
- C) Counts should be in the database
- D) Limits are per instance, so a client gets 20x the limit; state must be shared (Redis)

<details><summary>Answer</summary>

**D.** Per-instance counters don't add up globally. A relational DB (C) would be too slow for every request.

</details>

**3. What is the main gotcha of long-lived connections behind a load balancer?**

- A) They don't rebalance when servers are added; you need draining and reconnect-with-jitter
- B) They can't pass through L4
- C) They always need sticky cookies
- D) They break TLS

<details><summary>Answer</summary>

**A.** Existing sockets stay where they are. L4 (B) handles long-lived connections fine.

</details>

**4. Which is the best way to handle CDN invalidation?**

- A) Invalidate everything on every deploy
- B) Never set cache headers
- C) Prefer versioned or immutable URLs with sensible cache headers
- D) Disable the CDN for updated files

<details><summary>Answer</summary>

**C.** Invalidation is slow and costly; versioned URLs avoid it. Mass invalidation (A) is expensive and stampedes the origin.

</details>

**5. Which Redis feature gives atomic read-compute-write, as in a token bucket?**

- A) Pub/Sub
- B) HyperLogLog
- C) GEOADD
- D) Lua scripts

<details><summary>Answer</summary>

**D.** A Lua script runs atomically on the node. Pub/Sub (A) just broadcasts messages.

</details>

**6. "The lock decides who gets to pay, the database decides who gets the seat." What does it mean?**

- A) Redis coordinates, but the DB is the source of truth
- B) The DB lock is held while the user pays
- C) Redis is the source of truth for bookings
- D) Payments decide seat allocation

<details><summary>Answer</summary>

**A.** Redis isn't authoritative; a conditional DB write is. Making Redis the truth (C) risks double booking on failover.

</details>

**7. Why is `LIKE '%term%'` a bad search solution?**

- A) It's not valid SQL
- B) It only works in NoSQL
- C) It can't use a normal index and has no relevance, typos or facets
- D) It's too strongly consistent

<details><summary>Answer</summary>

**C.** It scans rows and gives no ranking or fuzzy matching. It is valid SQL (A), just the wrong tool.

</details>

**8. Why are long-held DB locks (minutes while a user pays) bad?**

- A) They make reads stale
- B) They tie up connections and queue others; "database locks are for milliseconds"
- C) Postgres doesn't support row locks
- D) They break replication

<details><summary>Answer</summary>

**B.** Long locks hurt throughput and connection pools; use a TTL hold instead. Postgres does support row locks (C).

</details>

**9. In DynamoDB, what is a GSI's consistency?**

- A) Eventually consistent copies that also cost writes
- B) Always strongly consistent
- C) Linearizable across regions
- D) Not persisted

<details><summary>Answer</summary>

**A.** GSIs are async copies. Assuming strong consistency (B) can cause stale reads right after a write.

</details>

**10. Why not store 2M location writes/s in DynamoDB for Uber?**

- A) DynamoDB has no partition keys
- B) It doesn't support TTL
- C) It can't store coordinates
- D) Cost scales with writes, over $200k a day

<details><summary>Answer</summary>

**D.** The firehose is too expensive there; Redis geo fits. DynamoDB does support TTL (B).

</details>

**11. What is the typical upload flow with pre-signed URLs?**

- A) Client sends file to app server, which forwards it to S3
- B) Client emails the file
- C) Client sends metadata → gets URL → uploads to S3 → S3 event marks it uploaded
- D) Server polls the client for bytes

<details><summary>Answer</summary>

**C.** The server stays in the control plane only. Routing bytes through app servers (A) is the anti-pattern.

</details>

**12. Why should each processing step write outputs to a predictable S3 key?**

- A) It's cheaper
- B) Retries overwrite instead of creating duplicates
- C) S3 requires it
- D) It speeds up CDN

<details><summary>Answer</summary>

**B.** Predictable keys make steps idempotent. It's a design choice, not an S3 requirement (C).

</details>

**13. You need delayed jobs, visibility timeouts and DLQs out of the box. Which fits?**

- A) Kafka
- B) Redis Pub/Sub
- C) Elasticsearch
- D) SQS

<details><summary>Answer</summary>

**D.** SQS has all three built in. With Kafka (A) you'd have to rebuild delays and visibility timeouts.

</details>

**14. You need high-throughput click events read by several services with replay. Which fits?**

- A) Kafka or Kinesis
- B) SQS standard queue
- C) A relational DB table
- D) ZooKeeper

<details><summary>Answer</summary>

**A.** A log supports many consumer groups and replay. SQS (B) deletes messages after ack and needs SNS to fan out.

</details>

**15. A slow message in a Kafka consumer is blocking its partition. What's the fix?**

- A) Sleep with backoff inside the consumer
- B) Move it to a retry topic
- C) Delete the partition
- D) Commit the offset before processing

<details><summary>Answer</summary>

**B.** Retry topics keep the main partition flowing. Backing off inside the consumer (A) blocks everything behind it.

</details>

**16. What Kafka settings did the Logging System use for durability?**

- A) RF 1, `acks=0`
- B) RF 2, `acks=1`
- C) RF 3, `acks=all`, `min.insync.replicas=2`
- D) RF 5, no acks

<details><summary>Answer</summary>

**C.** That combination survives a broker loss without losing acked data. `acks=1` (B) can lose writes on leader failure.

</details>

**17. In stream processing, which time should you count clicks by?**

- A) Event time, when it happened
- B) Processing time, when we saw it
- C) Ingestion time at the load balancer
- D) Database commit time

<details><summary>Answer</summary>

**A.** Event time keeps late events in the right window. Processing time (B) shifts counts when there's lag.

</details>

**18. Why use OLAP over a time-series DB for advertiser metrics?**

- A) OLAP supports transactions
- B) Time-series DBs can't store timestamps
- C) OLAP is better at point lookups
- D) Advertisers want to slice by many dimensions

<details><summary>Answer</summary>

**D.** Columnar OLAP stores shine at multi-dimensional aggregations. They are not for point lookups (C).

</details>

**19. Which use fits a coordination service like ZooKeeper/etcd?**

- A) Storing high-volume log data
- B) Serving hot-path reads per request
- C) Pushing rate-limit rules to many nodes via watches, and leader election
- D) Full-text search

<details><summary>Answer</summary>

**C.** They hold small, strongly consistent metadata. They are not for high-volume data (A).

</details>

**20. Online Judge must show a submission's result. Which transport fits best?**

- A) WebSockets with a custom protocol
- B) Polling every second, because it's simple and good enough
- C) Mobile push only
- D) Long-lived SSE per test case

<details><summary>Answer</summary>

**B.** Pick the simplest transport that meets the latency need. WebSockets (A) would work but add stateful complexity.

</details>

[Back to index](#index)

## A4. Core patterns <a id="fundamentals-a4"></a>

> Source: [00-system-design-fundamentals.md](00-system-design-fundamentals.md)

### Flashcards

<details><summary><b>1.</b> What is the first rule of data modelling here?</summary>

Design tables around the queries you must answer, then add the index that turns each query into a lookup or short range scan.

</details>

<details><summary><b>2.</b> How do you model "latest N of X"?</summary>

A composite key: partition key + sort key, e.g. `(creatorId, createdAt)` or `(customer_id, created_at)`.

</details>

<details><summary><b>3.</b> When should you shard?</summary>

Only when data size or write rate outgrows one machine. Saying 500 GB doesn't need sharding is a good signal.

</details>

<details><summary><b>4.</b> Why is `hash(key) % N` a bad shard function?</summary>

Adding or removing a shard moves almost every key.

</details>

<details><summary><b>5.</b> How much data moves when a node joins a consistent-hashing ring?</summary>

About 1/N of keys. Virtual nodes even out load and spread a dead node's keys over many survivors.

</details>

<details><summary><b>6.</b> What is the quorum rule for leaderless replication?</summary>

With N replicas, write W and read R; if R + W > N, reads see the latest write.

</details>

<details><summary><b>7.</b> What is split brain and how is it avoided?</summary>

Two nodes both think they're primary. Avoid it with failure detection and a majority vote.

</details>

<details><summary><b>8.</b> What does PACELC add to CAP?</summary>

Else (no partition), you still trade Latency against Consistency, e.g. sync vs async replication.

</details>

<details><summary><b>9.</b> What does "split consistency by feature, not by system" mean?</summary>

Make money, stock, seats and assignments strong, and browse, search and feeds eventual, inside the same system.

</details>

<details><summary><b>10.</b> How does cache-aside work?</summary>

Read cache; on miss read DB and fill cache; on update delete the key.

</details>

<details><summary><b>11.</b> What is a cache stampede and how is it fixed?</summary>

Many requests miss at once and hit the DB. Fix with request coalescing (one rebuild under a short lock), jittered TTLs, early refresh and an origin shield.

</details>

<details><summary><b>12.</b> What does an idempotency record store?</summary>

Key → status, request hash and stored response, kept ~24 h. Repeats get the same response; same key with a different body is rejected.

</details>

<details><summary><b>13.</b> What is the "exactly-once illusion"?</summary>

At-least-once delivery + idempotent consumers = effectively exactly-once.

</details>

<details><summary><b>14.</b> What is the dual-write problem?</summary>

Writing the DB and publishing an event separately; a crash between them loses the event or publishes one for a rolled-back change.

</details>

<details><summary><b>15.</b> How does the transactional outbox work?</summary>

Insert an outbox row in the same transaction as the business change; a relay or CDC publishes it to Kafka.

</details>

<details><summary><b>16.</b> What is a saga?</summary>

A sequence of local transactions, each with a compensating action (release stock, refund). Used instead of 2PC.

</details>

<details><summary><b>17.</b> Choreography vs orchestration in sagas?</summary>

Choreography: services react to each other's events (loose, hard to follow). Orchestration: one orchestrator drives steps and compensations (easier to reason about).

</details>

<details><summary><b>18.</b> What is the hybrid feed fan-out?</summary>

Push (fan-out on write) for normal accounts, pull for celebrities above a follower threshold, merged at read time.

</details>

<details><summary><b>19.</b> What is the rule that makes distributed locks safe?</summary>

The lock coordinates, the database decides: the final write is a conditional DB update.

</details>

<details><summary><b>20.</b> What is a conditional atomic update for stock?</summary>

`UPDATE inventory SET reserved = reserved + :q WHERE sku = :s AND on_hand - reserved >= :q`. Zero rows means sold out.

</details>

<details><summary><b>21.</b> Why is the token bucket popular for rate limiting?</summary>

It allows bursts, caps the steady rate and needs only two numbers per client.

</details>

<details><summary><b>22.</b> What are exponential backoff and jitter?</summary>

Wait longer after each failed try, and randomise the wait so retries don't sync up. After max attempts, park in a DLQ.

</details>

<details><summary><b>23.</b> How does a geohash proximity query work?</summary>

Query your cell plus its 8 neighbours for candidates, then compute exact distance (Haversine) on just those.

</details>

<details><summary><b>24.</b> OT vs CRDT in one line each?</summary>

OT: a central server orders and transforms ops (one place per doc). CRDT: unique IDs per character converge without a central server, at metadata cost.

</details>

<details><summary><b>25.</b> Why use cursor pagination instead of page numbers?</summary>

Offsets get slower with depth and shift when new items arrive; a cursor (last seen ID/timestamp) stays fast and stable.

</details>

### Quiz

**1. BookMyShow must keep a booking and its tickets in one transaction. How should it shard?**

- A) Randomly by booking ID
- B) By user ID
- C) By city or theatre, so things that transact together stay on one shard
- D) By hour of the day

<details><summary>Answer</summary>

**C.** Co-locating data that transacts together avoids cross-shard transactions. Random IDs (A) would split a show's seats across shards.

</details>

**2. Why use a directory/catalog (tenant → shard) in multi-tenant systems?**

- A) It lets you move one big tenant without moving everyone
- B) It removes the need for any hashing
- C) It's required by row-level security
- D) It makes queries strongly consistent

<details><summary>Answer</summary>

**A.** A catalog makes placement movable. Pure `hash % N` can't move a single tenant.

</details>

**3. What does consistent hashing NOT fix?**

- A) Mass key movement when nodes change
- B) Uneven load across ranges (with virtual nodes)
- C) Spreading a dead node's keys
- D) A single hot key

<details><summary>Answer</summary>

**D.** One hot key still lands on one node. Mass movement (A) is exactly what it does fix.

</details>

**4. A user updates their order and immediately reloads from a read replica, seeing old data. Best fix?**

- A) Make all replicas synchronous everywhere
- B) Read your own writes from the leader or show the just-returned response
- C) Remove replicas entirely
- D) Add a longer cache TTL

<details><summary>Answer</summary>

**B.** Read-your-writes solves it cheaply. Sync replication everywhere (A) slows every write.

</details>

**5. Which statement matches "Everything can be eventually consistent except money"?**

- A) Payments may be eventually consistent if fast
- B) Search results must be strongly consistent
- C) Strong consistency everywhere is safest
- D) Use strong consistency for payments and stock, eventual for browse and search

<details><summary>Answer</summary>

**D.** Split consistency by feature. Strong everywhere (C) is a red flag that costs latency and availability.

</details>

**6. Which caching write strategy risks data loss but gives fast writes?**

- A) Cache-aside
- B) Read-through
- C) Write-behind (write-back)
- D) Write-through

<details><summary>Answer</summary>

**C.** It writes to cache and flushes later (e.g. Netflix watch progress every 60 s). Write-through (D) is fresher but slower, not lossy.

</details>

**7. Why do Proximity Search cache keys round coordinates to a geohash cell?**

- A) To normalise keys so nearby queries hit the same cache entry
- B) To save disk space in Postgres
- C) Because Redis can't store floats
- D) To encrypt user location

<details><summary>Answer</summary>

**A.** Raw coordinates are almost never identical, so they'd never hit. It's not a Redis float limitation (C).

</details>

**8. In Ad Click Aggregator, where should deduplication happen?**

- A) Only in the OLAP store
- B) Before the stream, using a signed impression ID
- C) Nowhere; duplicates are fine
- D) In the browser

<details><summary>Answer</summary>

**B.** Otherwise duplicates on either side of a minute boundary both get counted. Trusting the browser (D) breaks "never trust the client".

</details>

**9. What does Kafka's exactly-once guarantee cover?**

- A) Every DB write and provider call
- B) End-to-end across third parties
- C) Webhooks from Stripe
- D) Kafka-to-Kafka processing only

<details><summary>Answer</summary>

**D.** It doesn't cover your DB writes or external calls. Claiming end-to-end exactly-once (B) is a red flag.

</details>

**10. What's the "great" answer to keeping Elasticsearch in sync with the DB?**

- A) CDC from the DB → Kafka → indexer
- B) App writes to DB then to Elasticsearch
- C) A nightly full reindex only
- D) Write only to Elasticsearch

<details><summary>Answer</summary>

**A.** CDC avoids dual-write drift. Dual writes (B) drift when one of the two fails.

</details>

**11. In a saga, where should steps that can't be undone (like shipping) go?**

- A) First
- B) Last
- C) In parallel with payment
- D) Inside a 2PC

<details><summary>Answer</summary>

**B.** Irreversible steps go last so earlier steps can still be compensated. 2PC (D) won't work with external providers.

</details>

**12. In CQRS, what is the trade-off of the read model?**

- A) It must use the same schema as writes
- B) It blocks writes
- C) It's eventually consistent
- D) It can't be stored in NoSQL

<details><summary>Answer</summary>

**C.** It's built from events and lags. Order Management stores it in DynamoDB, so (D) is wrong.

</details>

**13. Why is fan-out on write a disaster for celebrities?**

- A) One post must be pushed to millions of feeds
- B) Reads become too slow
- C) Celebrities' posts can't be cached
- D) It breaks cursor pagination

<details><summary>Answer</summary>

**A.** Write cost explodes with follower count. Slow reads (B) is the problem with fan-out on read.

</details>

**14. How should a "seat held" view be shown to other users?**

- A) A plain Redis set of held seats
- B) A DB lock per seat
- C) A sorted set scored by expiry
- D) A WebSocket per seat

<details><summary>Answer</summary>

**C.** Scoring by expiry lets you ignore expired holds. A plain set (A) can show stale holds forever.

</details>

**15. Which is the "great" answer to overselling?**

- A) Read stock, then write if > 0
- B) Disable the buy button
- C) Long `FOR UPDATE` lock during payment
- D) Conditional decrement + TTL reservation, Redis gate for hot SKUs, deduct after payment

<details><summary>Answer</summary>

**D.** It's atomic and keeps the DB as truth. Read-then-write (A) lets two buyers both see 1.

</details>

**16. A paused old leader wakes up and tries to write. What protects you?**

- A) A bigger lease TTL
- B) Fencing tokens or conditional status updates
- C) More replicas
- D) TCP keepalive

<details><summary>Answer</summary>

**B.** Storage rejects writes with a stale token or status. A longer TTL (A) only delays the problem.

</details>

**17. Which rate-limiting algorithm allows a 2x burst at window edges?**

- A) Token bucket
- B) Sliding window log
- C) Fixed window counter
- D) Leaky bucket

<details><summary>Answer</summary>

**C.** Requests at the end of one window and start of the next both count fully. Sliding window log (B) is exact but memory-hungry.

</details>

**18. Which failures should never be retried?**

- A) Network timeouts
- B) Permanent ones: bounces, invalid numbers, APNs 410
- C) 503 from a provider
- D) Throttling with `Retry-After`

<details><summary>Answer</summary>

**B.** Permanent errors will fail again; delete dead tokens instead. Timeouts (A) are transient and safe to retry with idempotency.

</details>

**19. For moving points like Uber drivers, which geo index fits best?**

- A) Redis geo with a "last seen" set
- B) PostGIS GiST index as the hot path
- C) A B-tree on latitude
- D) Elasticsearch `geo_point` updated per ping

<details><summary>Answer</summary>

**A.** Redis handles constant updates in a few ms. PostGIS (B) is great for static places but suffers index churn from pings.

</details>

**20. Why use content-defined chunking (rolling hash) for delta sync?**

- A) It encrypts chunks
- B) It makes chunks exactly 5 MB
- C) It's required by S3 multipart
- D) Fixed-size chunks all shift when a byte is inserted

<details><summary>Answer</summary>

**D.** Content-defined boundaries keep unchanged chunks identical. Fixed size (B) is the approach that breaks on inserts.

</details>

[Back to index](#index)

## A5. Cross-cutting concerns <a id="fundamentals-a5"></a>

> Source: [00-system-design-fundamentals.md](00-system-design-fundamentals.md)

### Flashcards

<details><summary><b>1.</b> What question should you ask of every box for reliability?</summary>

"What if this box dies?" Then give the answer: redelivery, failover, rebuild, degrade, replay or reconcile.

</details>

<details><summary><b>2.</b> List the core reliability principles.</summary>

No single points of failure, durable before acknowledged, retries + idempotency, timeouts everywhere, bulkheads, blast-radius limits, graceful degradation.

</details>

<details><summary><b>3.</b> What are the three pillars of observability?</summary>

Metrics (rates, errors, latency, saturation, lag), structured logs with `trace_id`, and traces that follow a request across services.

</details>

<details><summary><b>4.</b> What are SLIs, SLOs and error budgets?</summary>

SLI is the indicator (p99 latency), SLO the objective (99.9%), and the error budget is what's left to spend on releases; freeze risky changes when it's gone.

</details>

<details><summary><b>5.</b> How should untrusted code be sandboxed?</summary>

Container per language, read-only FS, CPU/memory caps, timeout, no network, seccomp; VMs or microVMs for stronger isolation.

</details>

<details><summary><b>6.</b> What are RPO and RTO?</summary>

RPO is how much data you can lose; RTO is how long you can be down. Together they drive the DR design.

</details>

<details><summary><b>7.</b> What is a cell-based architecture?</summary>

Independent copies of the stack, each serving a subset of users or tenants, which limits blast radius.

</details>

<details><summary><b>8.</b> Name three cost levers from the doc.</summary>

Tiered storage (~90% cheaper logs), pool vs silo tenancy, and keeping firehoses out of expensive stores (also CDN hit rate, spot instances, autoscale on queue depth).

</details>

<details><summary><b>9.</b> Why partition data by time?</summary>

Deleting old data becomes dropping a partition, which is cheap.

</details>

<details><summary><b>10.</b> What is expand and contract?</summary>

Add new fields, deploy code that handles both old and new, backfill, then remove the old.

</details>

### Quiz

**1. A worker crashes mid-job. What makes the job run again?**

- A) The load balancer
- B) A CDN retry
- C) The user resubmits
- D) Visibility timeout or uncommitted offset causes redelivery; work is idempotent

<details><summary>Answer</summary>

**D.** The message reappears automatically. Relying on the user (C) loses work silently.

</details>

**2. The rate-limit Redis store goes down. What's the right approach?**

- A) Always crash the gateway
- B) Choose fail open vs fail closed deliberately
- C) Switch to in-memory counters per instance
- D) Ignore it

<details><summary>Answer</summary>

**B.** It's a conscious product/risk decision. Per-instance counters (C) silently multiply limits.

</details>

**3. How should alerts be designed?**

- A) One page per error
- B) Alert only on CPU
- C) On symptoms, with windows, cooldowns, grouping and escalation
- D) No alerts; check dashboards

<details><summary>Answer</summary>

**C.** This avoids alert fatigue. Paging per error (A) is a listed red flag.

</details>

**4. Where should authentication and authorization happen?**

- A) AuthN at the gateway, AuthZ in services
- B) Both in the client
- C) AuthZ at the CDN only
- D) AuthN in each database

<details><summary>Answer</summary>

**A.** The gateway verifies identity, services check ownership and roles. The client (B) can't be trusted.

</details>

**5. E-commerce runs active-passive. Which data is replicated synchronously?**

- A) Everything
- B) Orders, inventory and payments
- C) Product images
- D) Search indexes

<details><summary>Answer</summary>

**B.** Only data that must not be lost pays the sync cost. Sync for everything (A) slows every write.

</details>

**6. Why is Lambda not always cheaper than containers?**

- A) It can't scale
- B) It doesn't support Python
- C) It needs a database
- D) It's expensive at steady load, has cold starts and a 15-minute cap

<details><summary>Answer</summary>

**D.** Serverless suits spiky load. It does scale (A); the issue is cost and limits.

</details>

**7. How should a new event schema be rolled out?**

- A) `schema_version` + schema registry, one parser per version
- B) Rename fields in place
- C) Stop all producers, then deploy
- D) Drop old events

<details><summary>Answer</summary>

**A.** Versioning keeps old and new readable. Renaming fields (B) breaks existing consumers.

</details>

**8. How does Multi-Tenant SaaS roll out risky changes?**

- A) To all tenants at once
- B) Only to enterprise silos first
- C) In waves: internal → canary cell → pool cells → silos
- D) Without feature flags

<details><summary>Answer</summary>

**C.** Waves limit blast radius. Migrating everyone at once (A) is a listed red flag.

</details>

[Back to index](#index)

## A6. Topic-to-fundamentals map <a id="fundamentals-a6"></a>

> Source: [00-system-design-fundamentals.md](00-system-design-fundamentals.md)

### Flashcards

<details><summary><b>1.</b> What is the key challenge in Online Judge, and its main fundamentals?</summary>

Run untrusted code safely and fast with a live leaderboard: sandboxed containers, SQS + workers, polling, Redis sorted set, keep it simple.

</details>

<details><summary><b>2.</b> Which topic relies on signed impression IDs, Flink windows and a Lambda architecture?</summary>

Ad Click Aggregator (10k clicks/s, accurate, no duplicates).

</details>

<details><summary><b>3.</b> Which fundamentals solve Google Docs' concurrent edits?</summary>

OT vs CRDT, WebSockets, consistent hashing + leases, op log + snapshot + compaction, ack after save.

</details>

<details><summary><b>4.</b> How does WhatsApp guarantee delivery?</summary>

Save-then-deliver Inbox, client acks, Redis Pub/Sub routing, heartbeats + sequence numbers, WebSockets behind an L4 LB.

</details>

<details><summary><b>5.</b> Which topic uses the transactional outbox, priority topics and a shared token bucket per provider?</summary>

Notification System.

</details>

<details><summary><b>6.</b> Which fundamentals make Task Scheduler run 10k jobs/s within 2 s?</summary>

Jobs vs executions, time-bucketed keys, Watcher + SQS delays, visibility timeout + heartbeat, idempotent tasks, backoff.

</details>

<details><summary><b>7.</b> What does URL Shortener use for unique codes and fast redirects?</summary>

Counter + base62 (batched, per region), 302 vs 301, PK index, cache-aside, CDN/edge, read/write split.

</details>

<details><summary><b>8.</b> Which topic combines idempotency records, orchestrated saga, CQRS read model and a Redis stock gate?</summary>

Order Management.

</details>

<details><summary><b>9.</b> Which patterns recur in the most topics?</summary>

"Never trust the client" (21), Redis in some form (19), queues/logs (17), CDN/blob storage (12), idempotency/dedup (12).

</details>

<details><summary><b>10.</b> Which topics use geospatial indexing?</summary>

Only two: Proximity Search and Uber.

</details>

### Quiz

**1. Which topic's key challenge is "No double booking under a 10M-user rush"?**

- A) BookMyShow
- B) Uber
- C) E-commerce
- D) News Feed

<details><summary>Answer</summary>

**A.** BookMyShow uses Redis TTL holds + OCC, a sorted set by expiry and a waiting queue. E-commerce (C) focuses on overselling stock, not seats.

</details>

**2. Which fundamental solves Dropbox's 50 GB uploads?**

- A) Fan-out on write
- B) OT
- C) Pre-signed URLs, client chunking + multipart, ETag verification
- D) Token bucket

<details><summary>Answer</summary>

**C.** Big files go directly to S3 in parts. OT (B) is for collaborative text editing.

</details>

**3. Which topic relies on Cassandra table-per-query, ES with ILM and hot/warm/cold tiers?**

- A) Netflix
- B) Logging System
- C) YouTube
- D) Rate Limiter

<details><summary>Answer</summary>

**B.** Logging needs cheap, searchable, never-lost logs. YouTube (C) uses Cassandra by videoId, not tiered logs.

</details>

**4. In Rate Limiter, which fundamentals deliver 1M checks/s globally correct?**

- A) Fan-out on read and cursors
- B) CRDT and op logs
- C) Transcoding DAG
- D) Token bucket, gateway placement, Redis Cluster + Lua, ZooKeeper rule push

<details><summary>Answer</summary>

**D.** Atomic Lua checks in sharded Redis at the gateway. CRDTs (B) belong to collaborative editing.

</details>

**5. Which topic uses silo/pool/bridge tiers, RLS and a tenant catalog?**

- A) Notification System
- B) Distributed Cache
- C) Web Crawler
- D) Multi-Tenant SaaS

<details><summary>Answer</summary>

**D.** Those fix isolation, fairness and cost for 100k tenants. Notification System (A) uses per-client API keys, not tiers.

</details>

**6. Web Crawler's politeness is solved with which fundamental?**

- A) WebSockets
- B) Per-domain rate limit + lock
- C) Fan-out on write
- D) ABR

<details><summary>Answer</summary>

**B.** One crawler per domain with a crawl delay. WebSockets (A) have nothing to do with fetching pages.

</details>

**7. Which topic uses fan-out on write/read/hybrid and a replicated post cache?**

- A) WhatsApp
- B) Netflix
- C) News Feed
- D) Online Judge

<details><summary>Answer</summary>

**C.** Feeds for 2B users with celebrities. WhatsApp (A) uses per-recipient inboxes, a related but different idea.

</details>

**8. Distributed Cache relies on which set of fundamentals?**

- A) Hash map + DLL LRU, lazy + active TTL, hash slots, async replication + failover
- B) Sagas and outbox
- C) Geohash and quadtrees
- D) Manifests and ABR

<details><summary>Answer</summary>

**A.** These give 1 TB, 100k rps, < 10 ms and HA. Sagas (B) are for multi-service business transactions.

</details>

[Back to index](#index)

## A7. Expectations by level <a id="fundamentals-a7"></a>

> Source: [00-system-design-fundamentals.md](00-system-design-fundamentals.md)

### Flashcards

<details><summary><b>1.</b> What is the breadth/depth split by level?</summary>

Mid ≈ 80/20, Senior ≈ 60/40, Staff+ ≈ 40/60 (breadth/depth).

</details>

<details><summary><b>2.</b> What is the single biggest shift across levels?</summary>

Who drives. Mid-level can be led, Seniors drive and raise main problems, Staff+ run the conversation so the interviewer only focuses it.

</details>

<details><summary><b>3.</b> What is a great sign in a Staff+ interview?</summary>

The interviewer learns something new.

</details>

<details><summary><b>4.</b> How fast should a Senior get through requirements, API and high-level design?</summary>

About 15–20 minutes, leaving time for depth.

</details>

<details><summary><b>5.</b> How many deep dives does a Senior need?</summary>

At least two, picked from the non-functional requirements and done well.

</details>

<details><summary><b>6.</b> Which problems should a Senior raise without being asked?</summary>

The obvious ones: hot keys, dual writes, Redis availability, celebrity fan-out.

</details>

<details><summary><b>7.</b> What standard toolkit should a Senior know without being led?</summary>

Consistent hashing, Redis Cluster, connection pooling, atomic checks (Lua/transactions), sharding, replication, CDC.

</details>

<details><summary><b>8.</b> What does "break out of box-drawing" mean for a Senior?</summary>

Explain how something actually works, e.g. how the player switches bitrate or the exact Lua check.

</details>

<details><summary><b>9.</b> Name three Senior red flags.</summary>

Getting lost in one scaling problem early, needing the interviewer to point out hot keys or dual writes, and vague "add a cache" with no keys, TTLs or invalidation.

</details>

<details><summary><b>10.</b> How many deep dives does Staff need, and how deep?</summary>

Three or more, often two or three levels deep into failure modes.

</details>

<details><summary><b>11.</b> Which subtle problems should Staff spot before being asked?</summary>

Dual writes, late webhooks after expiry, Redis/DB drift, duplicate-enqueue races, hot partitions, launch-day cache misses, alert fatigue, split brain.

</details>

<details><summary><b>12.</b> Which operational topics should Staff treat as routine?</summary>

Observability, reconciliation, exceptions queues, migrations in waves, canaries, rollouts, runbooks, multi-region, graceful degradation.

</details>

<details><summary><b>13.</b> What does "simplicity as a skill" mean at Staff?</summary>

Land a simple design with a clear path to scale and resist over-engineering.

</details>

<details><summary><b>14.</b> What does "thinking in evolution" mean for Staff?</summary>

v1 for today's scale, what changes at 10x, and which decisions are one-way doors.

</details>

<details><summary><b>15.</b> Name three Staff red flags.</summary>

Needs steering, no cost reasoning, picks fashionable tech without a reason (also: blind to operations, can't explain failure or rollout).

</details>

<details><summary><b>16.</b> How does Principal scope differ from Staff?</summary>

Principal reasons across a whole product area or platform as a portfolio of systems and decides boundaries and shared platforms.

</details>

<details><summary><b>17.</b> Where should a Principal spend most time?</summary>

On irreversible decisions: data models, partition keys, tenancy model, public API contracts.

</details>

<details><summary><b>18.</b> What org topics does a Principal cover?</summary>

Ownership, team independence, Conway's law, platform vs product split, and org-wide standards like idempotency, outbox and observability.

</details>

<details><summary><b>19.</b> What does "judgement under ambiguity" look like at Principal?</summary>

Saying "it depends" and then deciding, with explicit criteria and fallbacks.

</details>

<details><summary><b>20.</b> Name three Principal red flags.</summary>

Staying at component level, architecture astronautics (abstract platforms with no first step), and ignoring cost or org impact (also dismissing simpler options).

</details>

### Quiz

**1. Which level is described as ~60% breadth / 40% depth?**

- A) Mid-level
- B) Senior
- C) Staff
- D) Principal

<details><summary>Answer</summary>

**B.** Senior is 60/40. Staff (C) flips it to 40/60.

</details>

**2. A candidate needs the interviewer to point out the dual-write problem. Which level does this hurt most?**

- A) Not a concern at any level
- B) Only Mid-level
- C) Senior and above; Seniors should raise it themselves
- D) Only Principal

<details><summary>Answer</summary>

**C.** Raising obvious problems unprompted is a Senior expectation. Saying it only matters at Principal (D) sets the bar too high.

</details>

**3. Which describes "who drives" at Staff?**

- A) Interviewer leads every step
- B) Candidate drives; interviewer often steers
- C) Interviewer chooses all deep dives
- D) Candidate drives; interviewer only focuses

<details><summary>Answer</summary>

**D.** At Staff the interviewer focuses, not steers. "May steer" (B) describes Senior.

</details>

**4. How many deep dives and how deep are expected at Staff?**

- A) ≥ 3, two or three levels into failure modes
- B) 1, very deep
- C) ≥ 2, at component level
- D) None; breadth only

<details><summary>Answer</summary>

**A.** Staff goes broad in depth and into failure modes. ≥ 2 done well (C) is the Senior bar.

</details>

**5. Which is a typical Senior signal around estimation?**

- A) Estimation used to make a decision ("fits on one DB")
- B) Precise numbers to three decimals
- C) Skipping estimation entirely
- D) Estimating only cost

<details><summary>Answer</summary>

**A.** Numbers must change the design. Precision (B) is noise.

</details>

**6. A Staff candidate proposes Kafka "because it's modern" with no reason. What is it?**

- A) A strong signal of tech awareness
- B) A Principal-level signal
- C) Neutral
- D) A Staff red flag: fashionable tech without a reason

<details><summary>Answer</summary>

**D.** Every choice needs a justification. Calling it tech awareness (A) misses the missing trade-off.

</details>

**7. How does cost reasoning differ by level?**

- A) Senior quantifies TCO, Staff is aware
- B) Senior aware; Staff quantifies main levers; Principal does unit economics, TCO, build vs buy
- C) Only Principal mentions cost
- D) Cost is never discussed

<details><summary>Answer</summary>

**B.** The bar rises from awareness to quantification to economics. (A) reverses Senior and Staff.

</details>

**8. Which question is an example of Staff-level reframing under ambiguity?**

- A) "What colour is the button?"
- B) "Should we use Java or Go?"
- C) "Are the points static or moving?"
- D) "How many engineers do we have?"

<details><summary>Answer</summary>

**C.** That question changes the whole geo design. Language choice (B) rarely changes the architecture.

</details>

**9. What does "one-way door" refer to in Staff evolution thinking?**

- A) A single-direction API
- B) A one-way replication link
- C) A decision that is hard or impossible to reverse
- D) A write-only database

<details><summary>Answer</summary>

**C.** One-way doors deserve the most care. It's about decisions, not replication (B).

</details>

**10. Which is a Principal-level red flag?**

- A) Architecture astronautics: abstract platforms with no concrete first step
- B) Deciding with explicit criteria
- C) Discussing migration paths
- D) Talking about team ownership

<details><summary>Answer</summary>

**A.** Principals must ground strategy in concrete steps. Discussing migrations (C) is expected, not a flag.

</details>

**11. Comparing levels, how is "influence" described?**

- A) Senior: org-wide standards
- B) All levels: own design only
- C) Staff: own design only
- D) Senior: own design; Staff: cross-team contracts and patterns; Principal: org-wide standards and platform boundaries

<details><summary>Answer</summary>

**D.** Influence widens with level. (A) gives the Principal bar to Senior.

</details>

**12. In the level table, what does Staff do for operability?**

- A) Mentions monitoring and retries only
- B) Observability, rollouts, reconciliation and DR as routine
- C) Defines SLO policy across all teams
- D) Ignores it

<details><summary>Answer</summary>

**B.** Staff treats operations as routine. SLO policy across teams (C) is the Principal bar.

</details>

**13. A Principal candidate treats Uber as one service. What's missing?**

- A) Nothing; one service is simplest
- B) A faster database
- C) More WebSockets
- D) System-of-systems scope: location, dispatch, pricing, payments and shared platforms

<details><summary>Answer</summary>

**D.** Principals reason about a portfolio of systems and their boundaries. A faster DB (B) is a component-level fix.

</details>

**14. Which is a strong "simplicity" signal at Senior and Staff?**

- A) "A queue is arguably overkill at this scale"
- B) Adding microservices to every design
- C) Sharding a 500 GB dataset to be safe
- D) Using WebSockets everywhere

<details><summary>Answer</summary>

**A.** Knowing when to stop is a seniority signal. Sharding 500 GB (C) is a listed over-engineering red flag.

</details>

**15. What is the "teaching signal" at Principal?**

- A) Lecturing the interviewer on theory
- B) Avoiding trade-offs to stay clear
- C) Explaining trade-offs so clearly the interviewer could reuse the reasoning, and challenging requirements constructively
- D) Memorising final answers

<details><summary>Answer</summary>

**C.** Clarity plus constructive challenge ("can the product cap follows?"). Avoiding trade-offs (B) is the opposite of the signal.

</details>

[Back to index](#index)

## A8. Red flags & anti-patterns <a id="fundamentals-a8"></a>

> Source: [00-system-design-fundamentals.md](00-system-design-fundamentals.md)

### Flashcards

<details><summary><b>1.</b> Name two process red flags.</summary>

Drawing boxes before requirements, and getting lost in one scaling problem before the basic design works.

</details>

<details><summary><b>2.</b> Which client-supplied values must never be trusted?</summary>

`userId`, `tenantId`, prices, totals, timestamps, payment redirects and "chunk uploaded" claims.

</details>

<details><summary><b>3.</b> Why is a default container not a sandbox?</summary>

Untrusted code needs extra limits: read-only FS, CPU/memory caps, timeouts, no network, seccomp (or VMs).

</details>

<details><summary><b>4.</b> What is wrong with writing a firehose into the main DB?</summary>

Location pings, heartbeats or per-request counters overwhelm the primary and churn indexes. Use an in-memory store or buffer.

</details>

<details><summary><b>5.</b> What's wrong with relying on the Redis lock alone?</summary>

Locks can be lost on failover or expire mid-operation; without a conditional DB write you can double book.

</details>

<details><summary><b>6.</b> Why is 2PC an anti-pattern across services?</summary>

It locks everything until all agree, and third parties won't join it. Use sagas.

</details>

<details><summary><b>7.</b> What's wrong with one queue for OTPs and marketing?</summary>

OTPs wait behind bulk marketing. Use separate queues/topics per priority.

</details>

<details><summary><b>8.</b> Why is a Kafka topic per user a red flag?</summary>

Each topic costs ~50 KB of overhead; millions of them don't scale.

</details>

<details><summary><b>9.</b> Why is "replicas fix hot keys" wrong?</summary>

Replicas help hot reads, not hot writes. Split the key or add suffixes for write-hot keys.

</details>

<details><summary><b>10.</b> Name two operations red flags.</summary>

No plan for "what if Redis/ES/the provider is down?", and migrating every tenant at once with no rollback (also: no reconciliation, alerting on every error).

</details>

### Quiz

**1. Which is a "data and storage" anti-pattern?**

- A) Partitioning Cassandra by `(service, date)`
- B) Using S3 for big files
- C) Querying Cassandra without the partition key
- D) Using TTLs on temporary data

<details><summary>Answer</summary>

**C.** Without the key it's a full scan. Time-bucketed partitions (A) are the fix, not the flaw.

</details>

**2. Which is a "consistency and concurrency" red flag?**

- A) Check-then-write on stock or seats
- B) Conditional updates as source of truth
- C) Strong consistency for money only
- D) TTL holds while paying

<details><summary>Answer</summary>

**A.** Two buyers can both see the last unit. TTL holds (D) are the recommended fix.

</details>

**3. Which "messaging and reliability" pattern is a red flag?**

- A) Outbox + CDC
- B) Acking before saving
- C) Retry with jitter and DLQ
- D) Idempotent consumers

<details><summary>Answer</summary>

**B.** A crash after ack loses the message. The others are all recommended practices.

</details>

**4. Which is a "scaling" red flag?**

- A) Consistent hashing with virtual nodes
- B) Cursor pagination
- C) Per-region counter ranges
- D) Round-robin for stateful connections

<details><summary>Answer</summary>

**D.** Stateful clients must reach the right server. Consistent hashing (A) is the fix.

</details>

**5. "Strong consistency everywhere, to be safe." Why is this a red flag?**

- A) It costs latency and availability where eventual is fine
- B) Strong consistency is impossible
- C) It's required by CAP
- D) It's only bad for money

<details><summary>Answer</summary>

**A.** Split consistency by feature. Strong consistency is possible (B), just costly.

</details>

**6. Which is a "trust and security" red flag in multi-tenancy?**

- A) Row-level security
- B) Tenant from the signed token
- C) Tenant-prefixed cache keys
- D) Relying only on developer discipline for `WHERE tenant_id`

<details><summary>Answer</summary>

**D.** One missed clause leaks data; use defence in depth. RLS (A) is part of the fix.

</details>

**7. Which retry behaviour is a red flag?**

- A) Exponential backoff
- B) Using a DLQ
- C) Retrying immediately in a loop with no jitter
- D) Skipping permanent failures

<details><summary>Answer</summary>

**C.** Tight retry loops amplify outages and sync up clients. Backoff (A) is correct.

</details>

**8. Which sync approach is a red flag?**

- A) Push for speed, poll for safety
- B) Polling-only or push-only sync, or relying on TCP keepalive
- C) Heartbeats every 10–30 s
- D) Reconnect with last sequence number

<details><summary>Answer</summary>

**B.** One channel alone misses updates and TCP keepalive takes minutes. (A) is the recommended combination.

</details>

[Back to index](#index)

## A9. Cheat sheet rapid-fire <a id="fundamentals-a9"></a>

> Source: [00-system-design-fundamentals.md](00-system-design-fundamentals.md)

### Flashcards

<details><summary><b>1.</b> Default DB if unsure?</summary>

Postgres.

</details>

<details><summary><b>2.</b> Default for jobs vs event streams?</summary>

SQS for jobs; Kafka for event streams.

</details>

<details><summary><b>3.</b> Default for multi-step waits and timeouts?</summary>

Temporal (durable workflows).

</details>

<details><summary><b>4.</b> Reads toolkit in one line?</summary>

Cache-aside + TTL + event invalidation, CDN, read replicas, precompute, normalised cache keys, hot-key plan.

</details>

<details><summary><b>5.</b> Writes toolkit in one line?</summary>

Buffer in a durable queue and return 202, batch, shard by access key, keep firehoses out of the main DB, split hot write keys.

</details>

<details><summary><b>6.</b> Reserve, deduct, truth: the correctness rule?</summary>

Reserve with a TTL, deduct after payment, the webhook is the truth, reconcile daily.

</details>

<details><summary><b>7.</b> Real-time transport rule of thumb?</summary>

Polling if good enough, SSE for one-way, WebSocket for two-way; heartbeats; reconnect with last `seq`; save before ack.

</details>

<details><summary><b>8.</b> Scale-out routing rule?</summary>

Consistent hashing / hash slots, not `% N`; virtual nodes; client-side routing; catalog for geo or tenant sharding.

</details>

<details><summary><b>9.</b> Flash-sale recipe?</summary>

Waiting room + Redis stock gate + DB as truth.

</details>

<details><summary><b>10.</b> Big media recipe?</summary>

Pre-signed URLs, client chunking + multipart + ETag checks, then segment → transcode DAG → manifests → ABR via CDN.

</details>

### Quiz

**1. What should you use instead of dual writes?**

- A) Two-phase commit
- B) Write twice and hope
- C) A cron that compares stores
- D) Outbox + CDC

<details><summary>Answer</summary>

**D.** One transaction, then CDC publishes. 2PC (A) is the anti-pattern for multi-service work.

</details>

**2. What makes delivery "effectively once"?**

- A) Kafka exactly-once
- B) At-least-once + idempotency
- C) At-most-once + retries
- D) Larger timeouts

<details><summary>Answer</summary>

**B.** Duplicates are harmless when consumers are idempotent. Kafka exactly-once (A) doesn't cover your DB or providers.

</details>

**3. Default rate limiter in one line?**

- A) Token bucket in Redis via Lua at the gateway, 429 + headers
- B) Fixed window in each server's memory
- C) Sliding log in Postgres
- D) Leaky bucket in the client

<details><summary>Answer</summary>

**A.** Atomic, shared, rejected early. Per-server memory (B) breaks with many instances.

</details>

**4. Which store is the default for dashboards over many dimensions?**

- A) Redis
- B) SQS
- C) OLAP
- D) ZooKeeper

<details><summary>Answer</summary>

**C.** Columnar OLAP is built for aggregations. Redis (A) is for hot key-value data.

</details>

**5. Feeds rule?**

- A) Fan-out on read for everyone
- B) Fan-out on write, pull for celebrities
- C) Fan-out on write for everyone
- D) Graph DB traversal per read

<details><summary>Answer</summary>

**B.** Hybrid avoids the celebrity write storm. Push for everyone (C) explodes for millions of followers.

</details>

**6. Scheduling recipe?**

- A) Poll the DB every second
- B) In-memory timers
- C) Time buckets + delayed queue + idempotent workers
- D) One cron per job on one server

<details><summary>Answer</summary>

**C.** Durable plan plus precise trigger. In-memory timers (B) die with the process.

</details>

**7. Reliability recipe for retries?**

- A) Retry everything immediately
- B) Never retry
- C) Retry permanent errors forever
- D) Exponential backoff + jitter + DLQ; never retry permanent errors

<details><summary>Answer</summary>

**D.** Bounded, spread-out retries with a parking lot. Retrying permanent errors (C) wastes work.

</details>

**8. Geo search recipe?**

- A) Spatial index for candidates, then exact distance; geohash cell + 8 neighbours
- B) Haversine on every row
- C) B-tree on latitude only
- D) Full-text search on city names

<details><summary>Answer</summary>

**A.** Narrow first, then compute precisely. Haversine on every row (B) is a listed red flag.

</details>

[Back to index](#index)

---

# Part B: Core concepts

## 1. Distributed System Fundamentals <a id="concepts-1"></a>

### Flashcards

<details><summary><b>1.</b> What does system design actually decide?</summary>

It decides the components of a system (servers, databases, caches, queues), how they talk to each other, and how they behave under load and failure. The goal is to meet functional needs plus non-functional needs like scale, latency, and availability.

</details>

<details><summary><b>2.</b> Why is one server usually not enough?</summary>

A single server has hard limits on CPU, memory, disk, and network, and it is a single point of failure. If it crashes or is overloaded, the whole service is down or slow.

</details>

<details><summary><b>3.</b> What is the difference between vertical and horizontal scaling?</summary>

Vertical scaling means making one machine bigger (more CPU/RAM). Horizontal scaling means adding more machines and spreading the load; it has no hard ceiling but needs load balancing and stateless design.

</details>

<details><summary><b>4.</b> Why should application servers be stateless?</summary>

If no user session data lives on a specific server, any server can handle any request. This makes it easy to add or remove servers and to survive a server crash; state goes to a shared store like a database or cache.

</details>

<details><summary><b>5.</b> What is the difference between replication and sharding?</summary>

Replication copies the same data to several nodes for read scale and availability. Sharding splits data into parts so each node holds only a subset, which scales writes and storage.

</details>

<details><summary><b>6.</b> How much downtime per year does 99.9% vs 99.99% availability allow?</summary>

99.9% ("three nines") allows about 8.8 hours per year. 99.99% ("four nines") allows about 53 minutes per year.

</details>

<details><summary><b>7.</b> What are SLI, SLO, and SLA?</summary>

An SLI is a measured metric (e.g. success rate). An SLO is the internal target for that metric (e.g. 99.9% success). An SLA is a contract with customers that has penalties if the promise is broken.

</details>

<details><summary><b>8.</b> What do MTBF and MTTR mean, and how do they relate to availability?</summary>

MTBF is mean time between failures; MTTR is mean time to repair. Availability ≈ MTBF / (MTBF + MTTR), so you can improve it by failing less often or recovering faster.

</details>

<details><summary><b>9.</b> Why look at p99 latency instead of the average?</summary>

The average hides slow outliers. p99 shows the experience of the slowest 1% of requests, which often hits your most active users and gets amplified when one page calls many services.

</details>

<details><summary><b>10.</b> What is optimistic concurrency control?</summary>

Instead of locking, each record has a version number. An update succeeds only if the version has not changed since it was read; otherwise the client retries. It works well when conflicts are rare.

</details>

<details><summary><b>11.</b> Why add jitter to retries with exponential backoff?</summary>

Without jitter, many clients retry at exactly the same moments and hammer a recovering service in waves. Random jitter spreads retries out and avoids this "thundering herd".

</details>

<details><summary><b>12.</b> What is the difference between fault tolerance and high availability?</summary>

Fault tolerance means the system keeps working with no interruption when a component fails (often via full redundancy). High availability means downtime is kept very small, but a short blip during failover is acceptable.

</details>

### Quiz

**1. Your web tier stores user sessions in server memory. What problem does this cause when you scale horizontally?**

- A) Requests become slower because memory is slower than disk
- B) A user must keep hitting the same server, and loses the session if it dies
- C) The database can no longer be replicated
- D) DNS can no longer resolve the servers

<details><summary>Answer</summary>

**B.** In-memory sessions tie a user to one server (sticky sessions) and are lost on crash. A is wrong: memory is much faster than disk; the issue is state placement, not speed.

</details>

**2. A system has two independent components in series, each 99.9% available. What is the approximate overall availability?**

- A) 99.99%
- B) 99.95%
- C) 99.8%
- D) 99.9%

<details><summary>Answer</summary>

**C.** In series, availabilities multiply: 0.999 × 0.999 ≈ 0.998. D is wrong because both parts must be up, so the total is lower than either one.

</details>

**3. Which pattern stops calls to a failing dependency for a while so it can recover?**

- A) Circuit breaker
- B) Bulkhead
- C) Sharding
- D) Read replica

<details><summary>Answer</summary>

**A.** A circuit breaker "opens" after repeated failures and fails fast until a test call succeeds. B is wrong: a bulkhead isolates resource pools so one failure doesn't drain all threads, but it doesn't stop the calls.

</details>

**4. Two users buy the last concert ticket at the same moment and both succeed. What is this?**

- A) Cache miss
- B) Cascading failure
- C) Replication lag
- D) Race condition

<details><summary>Answer</summary>

**D.** Two operations read and write shared state concurrently without coordination. C is wrong: replication lag is about stale replicas, while this happens even on a single database without locking or version checks.

</details>

**5. Which of these is the best example of a single point of failure?**

- A) Three app servers behind a load balancer
- B) One load balancer in front of all app servers
- C) A database with a hot standby
- D) Two data centers in active-active mode

<details><summary>Answer</summary>

**B.** If the only load balancer dies, nothing reaches the app servers. A is wrong because losing one of three servers still leaves capacity.

</details>

**6. During an outage, a product page still loads but hides "recommended items". What is this called?**

- A) Failover
- B) Sharding
- C) Graceful degradation
- D) Vertical scaling

<details><summary>Answer</summary>

**C.** The system drops a non-critical feature to keep the core working. A is wrong: failover switches to a backup component rather than reducing functionality.

</details>

**7. Which observability tool best shows where time is spent as one request passes through ten microservices?**

- A) Distributed tracing
- B) CPU metrics dashboard
- C) Log rotation
- D) Uptime ping check

<details><summary>Answer</summary>

**A.** A trace follows one request across services with timed spans. B is wrong: metrics show aggregates per service but can't connect the hops of one request.

</details>

**8. Which consistency model guarantees that a read always returns the latest successful write?**

- A) Eventual consistency
- B) Strong (linearizable) consistency
- C) Read-your-writes only
- D) Causal consistency

<details><summary>Answer</summary>

**B.** Strong consistency makes the system behave like one copy of the data. A is wrong: eventual consistency allows stale reads for a while before replicas converge.

</details>

**9. A service has no timeout on calls to a slow database. Under load, all its threads hang and its callers start failing too. What is the main lesson?**

- A) Add more read replicas only
- B) Switch to UDP
- C) Use vertical scaling
- D) Always set timeouts to prevent cascading failures

<details><summary>Answer</summary>

**D.** Without timeouts, slowness spreads upstream and exhausts resources everywhere. A is wrong: more replicas may help capacity, but threads can still hang forever without timeouts.

</details>

**10. What is the main advantage of data locality for performance?**

- A) It removes the need for backups
- B) It guarantees strong consistency
- C) It cuts network round trips by keeping data close to where it is used
- D) It doubles disk capacity

<details><summary>Answer</summary>

**C.** Keeping data near the compute or user (same node, region, or CDN edge) reduces latency. B is wrong: locality is about distance, not about consistency guarantees.

</details>

[Back to index](#index)

## 2. Back-of-the-Envelope Estimation <a id="concepts-2"></a>

### Flashcards

<details><summary><b>1.</b> What is the purpose of back-of-the-envelope estimation?</summary>

It gives a rough size of load, storage, and bandwidth so you can choose a sensible design. The goal is the right order of magnitude, not exact numbers.

</details>

<details><summary><b>2.</b> What are good rules for estimating in an interview?</summary>

Round numbers aggressively, write down your assumptions, label units, and say them out loud. Check the result for sanity before using it.

</details>

<details><summary><b>3.</b> About how many seconds are in a day, and what rounding is handy?</summary>

86,400 seconds; round to about 100,000 (10^5) for quick math. A month is about 2.5 million seconds.

</details>

<details><summary><b>4.</b> How do you go from daily active users to average QPS?</summary>

QPS ≈ (DAU × requests per user per day) / 86,400. For example, 10M users × 10 requests ≈ 100M/day ≈ about 1,200 QPS.

</details>

<details><summary><b>5.</b> How do you estimate peak QPS?</summary>

Multiply average QPS by a peak factor, commonly 2× to 10× depending on how spiky traffic is. Design capacity for the peak, not the average.

</details>

<details><summary><b>6.</b> What are the common data size powers?</summary>

KB ≈ 10^3, MB ≈ 10^6, GB ≈ 10^9, TB ≈ 10^12, PB ≈ 10^15 bytes. Using powers of 10 makes mental math easier.

</details>

<details><summary><b>7.</b> Roughly how fast is memory vs SSD vs a cross-continent network round trip?</summary>

Main memory access is about 100 ns, an SSD random read is about 100 µs, and a cross-continent round trip is about 100-150 ms. Each step is roughly 1,000× slower than the last.

</details>

<details><summary><b>8.</b> How do you estimate storage for a service?</summary>

Storage ≈ new items per day × average item size × retention days, then add replication (often ×3). Separate small metadata from large media files.

</details>

<details><summary><b>9.</b> How do you estimate bandwidth?</summary>

Bandwidth ≈ QPS × average response (or upload) size. Compute ingress (writes) and egress (reads) separately, since reads often dominate.

</details>

<details><summary><b>10.</b> What is the 80/20 rule for cache sizing?</summary>

About 20% of the data gets about 80% of the traffic. So caching around 20% of a day's read data often gives a high hit rate.

</details>

<details><summary><b>11.</b> Why is the read:write ratio important in estimation?</summary>

It tells you whether to optimize for reads (caches, replicas, CDNs) or writes (sharding, queues, write-optimized storage). Many social apps are read-heavy, like 100:1.

</details>

<details><summary><b>12.</b> In a photo-sharing app, why estimate metadata and photos separately?</summary>

Metadata is small (hundreds of bytes) and goes in a database, while photos are large (hundreds of KB to MB) and go in object storage. Their sizes differ by about 1,000×, so they drive very different designs.

</details>

### Quiz

**1. An app has 50M DAU, each making 20 requests per day. What is the approximate average QPS?**

- A) About 1,000
- B) About 100,000
- C) About 12,000
- D) About 1,000,000

<details><summary>Answer</summary>

**C.** 50M × 20 = 1B requests/day; 1B / ~86,400 ≈ 11,600 QPS. B is wrong because it ignores dividing by roughly 10^5 seconds properly.

</details>

**2. Which is the slowest operation?**

- A) Reading from L1 cache
- B) Reading 1 MB sequentially from memory
- C) An SSD random read
- D) A network round trip between continents

<details><summary>Answer</summary>

**D.** A cross-continent round trip takes around 100+ ms. C is wrong: an SSD random read is around 0.1 ms, about 1,000× faster.

</details>

**3. Users upload 2M photos per day at 500 KB each. About how much new photo storage is needed per day (before replication)?**

- A) 1 TB
- B) 100 GB
- C) 10 TB
- D) 1 GB

<details><summary>Answer</summary>

**A.** 2 × 10^6 × 500 × 10^3 bytes = 10^12 bytes = 1 TB. B is wrong by a factor of 10, a common slip when counting zeros.

</details>

**4. What is the main goal of a back-of-the-envelope estimate?**

- A) Exact cost to the cent
- B) The right order of magnitude to guide design choices
- C) A final capacity plan for procurement
- D) Proof that the system has no bottlenecks

<details><summary>Answer</summary>

**B.** You want to know if you need 1 server or 1,000, not exact counts. A is wrong: precise numbers waste interview time and rely on unknown assumptions.

</details>

**5. A service handles 10,000 read QPS with 100 KB responses. What egress bandwidth is needed?**

- A) About 10 MB/s
- B) About 100 MB/s
- C) About 10 GB/s
- D) About 1 GB/s

<details><summary>Answer</summary>

**D.** 10^4 × 10^5 bytes = 10^9 bytes/s ≈ 1 GB/s. B is wrong by a factor of 10.

</details>

**6. Daily reads touch 100 GB of unique data. Using the 80/20 rule, roughly how much cache memory should you plan?**

- A) 20 GB
- B) 80 GB
- C) 100 GB
- D) 2 GB

<details><summary>Answer</summary>

**A.** Cache the hot 20%: 0.2 × 100 GB = 20 GB. B is wrong: 80% describes the share of traffic, not the share of data to cache.

</details>

**7. Average QPS is 3,000 and traffic is very spiky in the evening. What should you size for?**

- A) 3,000 QPS exactly
- B) 1,500 QPS since nights are quiet
- C) A peak like 10,000-30,000 QPS
- D) 300 QPS after caching

<details><summary>Answer</summary>

**C.** Capacity must cover peaks, often several times the average. A is wrong because sizing for the average means overload during every spike.

</details>

**8. You store 1 TB/day for 5 years with 3× replication. Roughly how much storage is that?**

- A) About 500 TB
- B) About 50 PB
- C) About 50 TB
- D) About 5.5 PB

<details><summary>Answer</summary>

**D.** 1 TB × 365 × 5 ≈ 1.8 PB, × 3 ≈ 5.5 PB. A is wrong because it misses either the replication factor or a full year count.

</details>

**9. Why is 86,400 often rounded to 100,000 in estimates?**

- A) Because servers only count in powers of 10
- B) It makes division easy and the error (~15%) doesn't change the order of magnitude
- C) It accounts for leap seconds
- D) Because peak traffic is always 15% higher

<details><summary>Answer</summary>

**B.** Rounding keeps mental math fast while staying close enough. D is wrong: peak factors are a separate, explicit step.

</details>

**10. In a photo-sharing estimate, which item usually dominates total storage?**

- A) The photo files themselves
- B) User profile rows
- C) Like counters
- D) Database indexes on user IDs

<details><summary>Answer</summary>

**A.** Photos are hundreds of KB each, versus hundreds of bytes for metadata. B is wrong: profile rows are tiny and few compared to billions of images.

</details>

[Back to index](#index)

## 3. Network Essentials <a id="concepts-3"></a>

### Flashcards

<details><summary><b>1.</b> What does HTTPS add on top of HTTP?</summary>

HTTPS runs HTTP over TLS, which encrypts traffic, protects it from tampering, and lets the client verify the server's identity. Plain HTTP sends everything in clear text.

</details>

<details><summary><b>2.</b> What role does a TLS certificate play?</summary>

It binds a domain name to a public key and is signed by a trusted certificate authority. The browser checks the signature chain so it knows it's talking to the real site.

</details>

<details><summary><b>3.</b> What is a man-in-the-middle attack and how does TLS prevent it?</summary>

An attacker secretly sits between client and server to read or change messages. TLS stops this because the attacker can't present a valid certificate for the domain, and encrypted data can't be read or altered unnoticed.

</details>

<details><summary><b>4.</b> What is the TCP three-way handshake?</summary>

The client sends SYN, the server replies SYN-ACK, and the client sends ACK. It sets up a reliable connection and agrees on starting sequence numbers.

</details>

<details><summary><b>5.</b> When is UDP a better choice than TCP?</summary>

When low latency matters more than perfect delivery, such as live video, voice calls, games, and DNS queries. UDP has no handshake, retransmission, or ordering.

</details>

<details><summary><b>6.</b> What does TCP congestion control do?</summary>

It adjusts how fast a sender transmits based on signs of network congestion like packet loss. This stops senders from overloading the network.

</details>

<details><summary><b>7.</b> What is head-of-line blocking?</summary>

When one lost or slow item blocks everything queued behind it. In TCP, one lost packet stalls all streams on that connection until it is resent.

</details>

<details><summary><b>8.</b> What did HTTP/1.1 improve over HTTP/1.0?</summary>

HTTP/1.1 made persistent (keep-alive) connections the default, so many requests reuse one TCP connection. It also added the Host header, enabling many sites on one IP.

</details>

<details><summary><b>9.</b> What is the key feature of HTTP/2?</summary>

Multiplexing: many requests and responses share one TCP connection in parallel as binary frames. It also adds header compression.

</details>

<details><summary><b>10.</b> Why does HTTP/3 use QUIC over UDP?</summary>

QUIC gives each stream independent delivery, so a lost packet blocks only its own stream, removing TCP's head-of-line blocking. It also combines transport and TLS handshakes for faster setup.

</details>

<details><summary><b>11.</b> What is the difference between URI, URL, and URN?</summary>

A URI is any identifier for a resource. A URL is a URI that says where to find it (e.g. https://site.com/page). A URN names a resource without a location (e.g. urn:isbn:...).

</details>

<details><summary><b>12.</b> What happens at a high level when you type a URL in a browser?</summary>

The browser resolves the domain via DNS, opens a TCP (or QUIC) connection, does a TLS handshake, sends the HTTP request, then receives and renders the response, fetching extra resources as needed.

</details>

### Quiz

**1. Which protocol is the best fit for a real-time multiplayer game sending position updates many times per second?**

- A) TCP, because it guarantees order
- B) UDP, because late updates are useless and retransmits add delay
- C) SMTP
- D) HTTP/1.0

<details><summary>Answer</summary>

**B.** A newer position replaces a lost one, so low latency beats reliability. A is wrong: TCP's retransmission and ordering add lag for data that is already stale.

</details>

**2. What does a browser verify when checking a server's certificate?**

- A) That the server uses HTTP/2
- B) That the server's IP is in the same country
- C) That the certificate is signed by a trusted CA, valid, and matches the domain
- D) That the page has no JavaScript

<details><summary>Answer</summary>

**C.** Trust comes from a valid CA chain, expiry dates, and a name match. B is wrong: geography is irrelevant to certificate trust.

</details>

**3. Which HTTP version first introduced multiplexing many streams on one connection?**

- A) HTTP/2
- B) HTTP/1.0
- C) HTTP/1.1
- D) HTTP/0.9

<details><summary>Answer</summary>

**A.** HTTP/2 added binary framing and multiplexing. C is wrong: HTTP/1.1 reused connections but still handled responses one at a time per connection.

</details>

**4. HTTP/2 still suffers from head-of-line blocking. Where does it come from?**

- A) DNS caching
- B) The HTTP header format
- C) TLS certificates
- D) TCP, which delivers bytes strictly in order

<details><summary>Answer</summary>

**D.** HTTP/2 fixed application-level blocking, but a single lost TCP packet still stalls all streams. B is wrong: header format isn't the cause; HTTP/3 fixes it by changing transport.

</details>

**5. How many messages are in the TCP connection handshake?**

- A) 1
- B) 2
- C) 3
- D) 4

<details><summary>Answer</summary>

**C.** SYN, SYN-ACK, ACK. D is wrong: four steps (FIN/ACK pairs) describe connection teardown, not setup.

</details>

**6. Which of these is a URN rather than a URL?**

- A) urn:isbn:0451450523
- B) https://example.com/books/1
- C) ftp://files.example.com/a.txt
- D) mailto:user@example.com

<details><summary>Answer</summary>

**A.** A URN names a resource without saying where it lives. B is wrong: it includes a scheme and location, which makes it a URL.

</details>

**7. What is the main benefit of HTTP/1.1 keep-alive connections?**

- A) Encryption of all traffic
- B) Avoiding a new TCP handshake for every request
- C) Server push of resources
- D) Use of UDP

<details><summary>Answer</summary>

**B.** Reusing one connection saves round trips per request. A is wrong: encryption comes from TLS, not keep-alive.

</details>

**8. When you type a URL, which step happens first?**

- A) TLS handshake
- B) Sending the HTTP GET request
- C) Rendering the HTML
- D) DNS resolution of the domain name

<details><summary>Answer</summary>

**D.** The browser needs an IP address before it can connect. A is wrong: TLS needs an open connection, which needs the IP first.

</details>

**9. What is a key speed advantage of QUIC connection setup?**

- A) It skips encryption entirely
- B) It uses larger packets
- C) It combines transport and TLS handshakes and can resume with 0-RTT
- D) It relies on DNS to carry data

<details><summary>Answer</summary>

**C.** Fewer round trips before data flows means faster page loads. A is wrong: QUIC always encrypts.

</details>

**10. On public Wi-Fi, an attacker modifies pages a user loads. What is the strongest fix?**

- A) Use HTTPS everywhere, ideally with HSTS
- B) Use HTTP/1.1 keep-alive
- C) Shorten DNS TTLs
- D) Switch to UDP

<details><summary>Answer</summary>

**A.** TLS encrypts and integrity-protects traffic, and HSTS stops downgrade to HTTP. C is wrong: DNS TTL affects caching, not content tampering.

</details>

[Back to index](#index)

## 4. Real-Time Communication <a id="concepts-4"></a>

### Flashcards

<details><summary><b>1.</b> Why can't classic HTTP push data to a client?</summary>

HTTP is request-response: the server only answers when the client asks. It has no built-in way for the server to start sending a message on its own.

</details>

<details><summary><b>2.</b> What is short polling?</summary>

The client asks the server for updates on a fixed timer, like every 5 seconds. It is simple but wastes requests when nothing changed and adds delay up to the interval.

</details>

<details><summary><b>3.</b> What is long polling?</summary>

The client sends a request and the server holds it open until there is new data or a timeout. Then the client immediately sends a new request.

</details>

<details><summary><b>4.</b> What is a downside of long polling?</summary>

Each message still needs a new HTTP request with headers, and servers must hold many open requests. Ordering and missed messages between requests also need care.

</details>

<details><summary><b>5.</b> What is a WebSocket?</summary>

A persistent, full-duplex connection that starts as an HTTP upgrade. Both client and server can send messages at any time with low overhead.

</details>

<details><summary><b>6.</b> What are Server-Sent Events (SSE)?</summary>

A one-way stream from server to client over a normal HTTP connection, using the text/event-stream format. The browser's EventSource handles automatic reconnects.

</details>

<details><summary><b>7.</b> When is SSE a better choice than WebSockets?</summary>

When only the server needs to push, such as live scores, notifications, or stock tickers. SSE is simpler, uses plain HTTP, and reconnects automatically.

</details>

<details><summary><b>8.</b> When are WebSockets the best choice?</summary>

When both sides send frequent, low-latency messages, like chat, multiplayer games, or collaborative editing.

</details>

<details><summary><b>9.</b> What makes scaling WebSockets harder than stateless HTTP?</summary>

Connections are long-lived and stateful, so each server holds many open sockets. You need connection-aware load balancing and a pub/sub layer to send messages to users on other servers.

</details>

<details><summary><b>10.</b> How does a WebSocket connection start?</summary>

The client sends an HTTP request with an `Upgrade: websocket` header. The server replies with 101 Switching Protocols, and the same TCP connection is then used for WebSocket frames.

</details>

<details><summary><b>11.</b> When is short polling still acceptable?</summary>

When updates are rare and some delay is fine, like checking a report status every 30 seconds. It is easy to build and works with any infrastructure.

</details>

<details><summary><b>12.</b> How should clients handle dropped real-time connections?</summary>

Reconnect with exponential backoff and jitter, and resume from the last received event ID or sequence number so no messages are lost.

</details>

### Quiz

**1. A chat app needs both users to send and receive messages instantly. What fits best?**

- A) Short polling every 10 seconds
- B) Server-Sent Events
- C) WebSockets
- D) Daily batch email

<details><summary>Answer</summary>

**C.** WebSockets give low-latency, two-way messaging. B is wrong: SSE is server-to-client only, so sending would need separate HTTP requests.

</details>

**2. A sports site pushes live scores to millions of readers who never send data back. What is the simplest good choice?**

- A) Server-Sent Events
- B) WebSockets
- C) Short polling every second
- D) Raw UDP sockets from the browser

<details><summary>Answer</summary>

**A.** SSE is a simple one-way push over HTTP with auto reconnect. B is wrong: WebSockets work but add two-way complexity that isn't needed.

</details>

**3. What is the main waste of short polling?**

- A) It needs a special protocol
- B) It can't work through proxies
- C) It only works on mobile
- D) Many requests return "no new data"

<details><summary>Answer</summary>

**D.** Most polls find nothing, wasting bandwidth and server work. B is wrong: polling is plain HTTP and works through proxies easily.

</details>

**4. In long polling, what does the server do when no new data exists?**

- A) Closes the TCP connection at once
- B) Holds the request open until data arrives or a timeout
- C) Returns an error code 500
- D) Upgrades to a WebSocket

<details><summary>Answer</summary>

**B.** Holding the request lets the server answer as soon as data appears. A is wrong: answering immediately with nothing is short polling.

</details>

**5. What HTTP status code confirms a successful WebSocket upgrade?**

- A) 200 OK
- B) 204 No Content
- C) 301 Moved Permanently
- D) 101 Switching Protocols

<details><summary>Answer</summary>

**D.** The server answers 101 to switch the connection to the WebSocket protocol. A is wrong: 200 is a normal HTTP response and keeps HTTP semantics.

</details>

**6. User A is connected to WebSocket server 1 and user B to server 2. How does A's message reach B?**

- A) Server 1 broadcasts via a shared pub/sub system that server 2 listens to
- B) The browser sends it to both servers
- C) DNS routes it to server 2
- D) It cannot be done with WebSockets

<details><summary>Answer</summary>

**A.** A pub/sub layer (e.g. Redis or a message broker) fans messages out across servers. C is wrong: DNS resolves names, it doesn't route application messages.

</details>

**7. Which feature does SSE give you built in that raw WebSockets do not?**

- A) Binary frames
- B) Client-to-server messages
- C) Automatic reconnection with last event ID
- D) UDP transport

<details><summary>Answer</summary>

**C.** EventSource reconnects and sends Last-Event-ID automatically. A is wrong: SSE is text-only, while WebSockets support binary.

</details>

**8. A job dashboard checks a long-running export that finishes in about 10 minutes. Which is reasonable and simplest?**

- A) Dedicated WebSocket cluster
- B) Short polling every 15-30 seconds
- C) Long-lived UDP stream
- D) Multicast

<details><summary>Answer</summary>

**B.** Rare updates and tolerance for delay make polling cheap and simple. A is wrong: it's heavy infrastructure for one status change.

</details>

**9. Why does long polling still have more overhead per message than WebSockets?**

- A) It uses UDP
- B) It needs a TLS handshake for every byte
- C) It cannot use compression
- D) Every message needs a new full HTTP request and response with headers

<details><summary>Answer</summary>

**D.** Each cycle repeats HTTP headers and request setup. B is wrong: connections can be reused, so TLS is not redone per message.

</details>

**10. What is a key operational concern for servers holding millions of WebSocket connections?**

- A) DNS record limits
- B) Memory and file-descriptor limits per server, plus sticky routing
- C) Certificate size
- D) Lack of HTTP caching headers

<details><summary>Answer</summary>

**B.** Each open socket uses memory and a file descriptor, and clients stay pinned to a server. D is wrong: caching isn't relevant to live socket traffic.

</details>

[Back to index](#index)

## 5. DNS <a id="concepts-5"></a>

### Flashcards

<details><summary><b>1.</b> What is DNS?</summary>

The Domain Name System translates human-friendly names like example.com into IP addresses. It is a distributed, hierarchical, heavily cached database.

</details>

<details><summary><b>2.</b> What are the levels of the DNS hierarchy?</summary>

Root servers point to TLD servers (like .com), which point to the authoritative servers for a domain. The authoritative server holds the actual records.

</details>

<details><summary><b>3.</b> What is the difference between A and AAAA records?</summary>

An A record maps a name to an IPv4 address. An AAAA record maps a name to an IPv6 address.

</details>

<details><summary><b>4.</b> What is a CNAME record?</summary>

An alias that points one name to another name, e.g. www.example.com → example.cdn.net. A CNAME can't be used at the zone apex alongside other records.

</details>

<details><summary><b>5.</b> What are MX, NS, and TXT records for?</summary>

MX names the mail servers for a domain. NS names the authoritative name servers. TXT holds free text, often used for domain verification and email security like SPF.

</details>

<details><summary><b>6.</b> What does a recursive resolver do?</summary>

It takes a client's query and does all the work of asking root, TLD, and authoritative servers, then returns the final answer and caches it. ISPs and public services like 8.8.8.8 run them.

</details>

<details><summary><b>7.</b> What is the difference between recursive and iterative queries?</summary>

In a recursive query, the server must return the final answer. In an iterative query, each server returns the best referral it has ("ask this server next") and the asker follows it.

</details>

<details><summary><b>8.</b> What does TTL mean in DNS?</summary>

Time to live: how many seconds resolvers may cache a record. A high TTL cuts lookups and latency; a low TTL lets changes spread faster.

</details>

<details><summary><b>9.</b> How do you change a server's IP address safely?</summary>

Lower the TTL well before the change (at least one old TTL ahead), keep the old server running, switch the record, wait for caches to expire, then retire the old IP and raise the TTL again.

</details>

<details><summary><b>10.</b> What is DNS round-robin load balancing and its weakness?</summary>

DNS returns several IPs and rotates their order so clients spread out. Its weakness is that it doesn't know server health or load, and caching makes changes slow.

</details>

<details><summary><b>11.</b> What is geo DNS?</summary>

The DNS server returns different IPs based on the user's location, sending them to the nearest region. It lowers latency and helps with data residency.

</details>

<details><summary><b>12.</b> What is anycast?</summary>

The same IP address is announced from many locations, and network routing sends each user to the nearest one. It's used by DNS root servers and CDNs for speed and DDoS resilience.

</details>

### Quiz

**1. Which record type would you use to point www.shop.com to shop.cdnprovider.net?**

- A) A
- B) MX
- C) CNAME
- D) TXT

<details><summary>Answer</summary>

**C.** CNAME makes one name an alias of another name. A is wrong: an A record must point to an IP address, not a name.

</details>

**2. Which server holds the actual records for example.com?**

- A) The root server
- B) The .com TLD server
- C) The browser cache
- D) The authoritative name server for example.com

<details><summary>Answer</summary>

**D.** The authoritative server is the source of truth for the zone. B is wrong: the TLD server only refers you to example.com's name servers.

</details>

**3. A record has a TTL of 86,400 seconds. You change the IP now. How long might some users still get the old IP?**

- A) Up to about 1 day
- B) Up to about 1 minute
- C) Zero; changes are instant
- D) Up to about 1 year

<details><summary>Answer</summary>

**A.** Resolvers can cache the old answer for up to the TTL, which is 24 hours. C is wrong: DNS changes are only seen after cached copies expire.

</details>

**4. You must migrate a site to a new IP with minimal disruption. What do you do first?**

- A) Delete the old A record
- B) Lower the TTL days before the migration
- C) Raise the TTL to one week
- D) Shut down the old server

<details><summary>Answer</summary>

**B.** A low TTL ahead of time means caches refresh quickly once you switch. D is wrong: the old server must keep serving until cached records expire.

</details>

**5. Which record tells the world where to deliver email for a domain?**

- A) NS
- B) AAAA
- C) MX
- D) CNAME

<details><summary>Answer</summary>

**C.** MX records list mail servers with priorities. A is wrong: NS records list the domain's name servers, not mail servers.

</details>

**6. What is the main weakness of plain DNS round-robin load balancing?**

- A) It only supports IPv6
- B) It requires a hardware appliance
- C) It encrypts every query
- D) It keeps handing out IPs of dead servers because it doesn't check health

<details><summary>Answer</summary>

**D.** Plain round-robin has no health awareness, and caches keep bad answers. B is wrong: it is just multiple records in DNS, no special hardware.

</details>

**7. You run data centers in the US and Europe and want users routed to the nearest one. Which DNS feature fits?**

- A) Geo-based DNS routing
- B) TXT records
- C) A longer TTL
- D) Iterative queries

<details><summary>Answer</summary>

**A.** Geo DNS answers with the IP for the user's region. C is wrong: TTL controls caching time, not routing by location.

</details>

**8. You want to send 10% of traffic to a new release cluster using DNS. What should you use?**

- A) MX priorities
- B) Weighted DNS records
- C) Anycast
- D) A CNAME chain

<details><summary>Answer</summary>

**B.** Weighted routing returns each IP in proportion to its weight. C is wrong: anycast routes by network proximity and can't split traffic by percent.

</details>

**9. In a typical lookup, who usually sends iterative queries to root, TLD, and authoritative servers?**

- A) The website's web server
- B) The root server
- C) The recursive resolver
- D) The TLD server

<details><summary>Answer</summary>

**C.** The client asks the resolver recursively, and the resolver walks the hierarchy iteratively. B is wrong: root servers only answer with referrals; they don't query others for you.

</details>

**10. Why do DNS root servers use anycast?**

- A) To store more records
- B) To avoid needing TTLs
- C) To support MX records
- D) So many sites share one IP, giving low latency and resilience to attacks

<details><summary>Answer</summary>

**D.** Anycast spreads one address across many locations, so queries go to the nearest healthy site and DDoS load is spread out. A is wrong: anycast is about routing, not storage capacity.

</details>

[Back to index](#index)

## 6. Proxies <a id="concepts-6"></a>

### Flashcards

<details><summary><b>1.</b> What is a proxy server?</summary>

A middleman server that receives requests from one side and passes them to the other side. It can inspect, change, cache, or block traffic along the way.

</details>

<details><summary><b>2.</b> What is a forward proxy?</summary>

A proxy that sits in front of clients and sends their requests out to the internet for them. Servers see the proxy, not the real client.

</details>

<details><summary><b>3.</b> What is a reverse proxy?</summary>

A proxy that sits in front of servers and receives requests from the internet for them. Clients see the proxy, not the real backend servers.

</details>

<details><summary><b>4.</b> What does each proxy type hide?</summary>

A forward proxy hides the client's identity from servers. A reverse proxy hides the server's identity and internal layout from clients.

</details>

<details><summary><b>5.</b> Name common uses of a forward proxy.</summary>

Client anonymity, content filtering (e.g. blocking sites at work or school), bypassing geo-blocks, and caching popular content for a group of users.

</details>

<details><summary><b>6.</b> Name common uses of a reverse proxy.</summary>

Load distribution, TLS termination, caching, compression, shielding backends from direct attack, and serving as a single entry point for many services.

</details>

<details><summary><b>7.</b> What is collapsed forwarding?</summary>

When many clients ask for the same missing resource at once, the proxy sends only one request to the backend and shares the answer with all of them. This protects the origin from duplicate load.

</details>

<details><summary><b>8.</b> What is TLS termination at a proxy?</summary>

The proxy decrypts HTTPS traffic and forwards plain (or re-encrypted) traffic to backends. This offloads CPU-heavy crypto work and centralises certificate management.

</details>

<details><summary><b>9.</b> How does a proxy help with compression?</summary>

It can compress responses (e.g. gzip or brotli) before sending them to clients. This saves bandwidth without changing backend code.

</details>

<details><summary><b>10.</b> How is a VPN different from a proxy?</summary>

A VPN encrypts and tunnels all of a device's network traffic at the OS/network level. A proxy usually handles only certain apps or protocols and may not encrypt anything.

</details>

<details><summary><b>11.</b> Is a load balancer a kind of proxy?</summary>

Yes, a load balancer is usually a reverse proxy whose main job is spreading traffic across several servers.

</details>

<details><summary><b>12.</b> What is a downside of adding a proxy?</summary>

It adds an extra network hop (some latency) and can become a single point of failure or bottleneck if not made redundant.

</details>

### Quiz

**1. Which proxy hides the client's IP address from the destination server?**

- A) Reverse proxy
- B) Forward proxy
- C) Load balancer
- D) CDN edge node

<details><summary>Answer</summary>

**B.** A forward proxy makes requests on behalf of clients, so servers see the proxy's IP. A reverse proxy hides servers, not clients.

</details>

**2. A company wants all employees' web traffic checked against a blocklist. What fits best?**

- A) Reverse proxy in front of the company website
- B) DNS round robin
- C) Forward proxy on the corporate network
- D) Database read replica

<details><summary>Answer</summary>

**C.** A forward proxy sits on the client side and can filter outgoing requests. A reverse proxy protects servers, not outbound users.

</details>

**3. What is the main benefit of collapsed forwarding?**

- A) It merges identical concurrent requests into one backend call
- B) It encrypts traffic between proxy and backend
- C) It compresses HTML pages
- D) It hides client IPs

<details><summary>Answer</summary>

**A.** Collapsed forwarding sends one request for many identical waiting ones. It is about reducing duplicate load, not encryption.

</details>

**4. Why terminate TLS at a reverse proxy?**

- A) To make traffic invisible to the proxy
- B) To let clients skip certificate checks
- C) To remove the need for any certificates
- D) To offload decryption work and manage certificates in one place

<details><summary>Answer</summary>

**D.** The proxy handles the costly handshake and holds the certificates. Certificates are still needed; they just live in one place.

</details>

**5. Which statement about a VPN versus a proxy is true?**

- A) A proxy always encrypts all device traffic
- B) A VPN usually tunnels and encrypts all device traffic
- C) A VPN only works for web browsers
- D) They are exactly the same thing

<details><summary>Answer</summary>

**B.** A VPN works at the network level for the whole device. A proxy is often per-app and may not encrypt at all.

</details>

**6. Clients only ever see `api.example.com`, while 20 backend servers stay private. What is in front?**

- A) A forward proxy
- B) A VPN
- C) A reverse proxy
- D) A client-side cache

<details><summary>Answer</summary>

**C.** A reverse proxy is the public face that hides backend servers. A forward proxy would hide clients instead.

</details>

**7. Which is NOT a typical reverse proxy job?**

- A) Caching static responses
- B) Spreading load across servers
- C) Compressing responses
- D) Hiding an employee's browsing from websites

<details><summary>Answer</summary>

**D.** Hiding a user's browsing is a forward proxy job. The others are classic reverse proxy duties.

</details>

**8. What is the main risk of a single reverse proxy instance?**

- A) It becomes a single point of failure
- B) It cannot cache anything
- C) It exposes backend IPs
- D) It forces clients to use a VPN

<details><summary>Answer</summary>

**A.** If the only proxy fails, nothing gets through. It actually hides backend IPs rather than exposing them.

</details>

**9. A user in one country wants to reach content limited to another country. Which tool helps most simply?**

- A) A reverse proxy at the content provider
- B) A forward proxy or VPN located in the allowed country
- C) A load balancer
- D) A write-through cache

<details><summary>Answer</summary>

**B.** Going through a forward proxy or VPN in the allowed region makes the request appear local. A reverse proxy is controlled by the provider, not the user.

</details>

**10. A proxy caches responses for a popular product page. What is the main win?**

- A) Stronger encryption
- B) Fewer DNS lookups
- C) Less load on the origin and faster replies
- D) Guaranteed fresh data at all times

<details><summary>Answer</summary>

**C.** Cached copies are served without hitting the origin. Caching can actually serve slightly stale data, so freshness is not guaranteed.

</details>

[Back to index](#index)

## 7. Load Balancing <a id="concepts-7"></a>

### Flashcards

<details><summary><b>1.</b> What does a load balancer do?</summary>

It spreads incoming requests across several servers so no single server is overloaded. It also routes around unhealthy servers.

</details>

<details><summary><b>2.</b> What are health checks?</summary>

Regular probes (e.g. a ping or a `/health` call) that the load balancer sends to each server. Servers that fail are removed from the pool until they recover.

</details>

<details><summary><b>3.</b> What are sticky sessions?</summary>

Session persistence: the load balancer sends all requests from one client to the same server, often by cookie or IP. It helps when servers keep session state in memory but hurts even load spread.

</details>

<details><summary><b>4.</b> Where can load balancers be placed?</summary>

Between clients and web servers, between web/app servers and internal services, and between app servers and databases or caches.

</details>

<details><summary><b>5.</b> How do round robin and weighted round robin differ?</summary>

Round robin sends requests to servers in a fixed rotating order. Weighted round robin gives stronger servers a bigger share of the rotation.

</details>

<details><summary><b>6.</b> When is least connections better than round robin?</summary>

When requests vary a lot in how long they take. It sends new work to the server with the fewest active connections, so slow requests do not pile up on one box.

</details>

<details><summary><b>7.</b> What does IP hash do?</summary>

It hashes the client IP to choose a server, so the same client usually reaches the same server. This gives simple stickiness without cookies.

</details>

<details><summary><b>8.</b> Why use consistent hashing for load balancing?</summary>

When servers are added or removed, only a small share of keys move to new servers. This keeps cache hit rates and session affinity mostly intact.

</details>

<details><summary><b>9.</b> What is the difference between L4 and L7 load balancing?</summary>

L4 routes using IP and port only, which is fast and simple. L7 reads HTTP data like paths, headers, and cookies, so it can route smarter but costs more CPU.

</details>

<details><summary><b>10.</b> What is GSLB?</summary>

Global Server Load Balancing spreads traffic across data centers or regions, usually by DNS, based on location, health, or load.

</details>

<details><summary><b>11.</b> How do you stop the load balancer being a single point of failure?</summary>

Run at least two: active-passive (standby takes over a shared virtual IP on failure) or active-active (both serve traffic). Heartbeats detect failure and move the VIP.

</details>

<details><summary><b>12.</b> How does a load balancer enable zero-downtime deploys?</summary>

You drain and remove servers from the pool a few at a time, update them, health-check them, and add them back. Users keep being served by the rest.

</details>

### Quiz

**1. Requests range from 5 ms to 30 s. Which algorithm spreads load best?**

- A) Round robin
- B) Random
- C) Least connections
- D) Static IP list

<details><summary>Answer</summary>

**C.** Least connections tracks active work, so long requests do not stack on one server. Round robin ignores how busy each server is.

</details>

**2. One server has 4x the CPU of the others. Which algorithm fits a simple setup?**

- A) Weighted round robin
- B) Plain round robin
- C) IP hash
- D) Random

<details><summary>Answer</summary>

**A.** Weights let the big server get a larger share. Plain round robin treats all servers as equal.

</details>

**3. What is the main downside of sticky sessions?**

- A) They require L4 balancing
- B) They make TLS impossible
- C) They remove the need for health checks
- D) They can cause uneven load and lose sessions if a server dies

<details><summary>Answer</summary>

**D.** Pinning users can overload some servers and loses in-memory state on failure. Sticky sessions work fine with TLS and L7.

</details>

**4. You need to route `/images/*` to one pool and `/api/*` to another. Which LB type?**

- A) L4 load balancer
- B) L7 load balancer
- C) DNS round robin
- D) Hardware NIC bonding

<details><summary>Answer</summary>

**B.** Path-based routing needs to read HTTP data, which is Layer 7. L4 only sees IPs and ports.

</details>

**5. In an active-passive LB pair, what happens when the active fails?**

- A) The passive takes over the shared virtual IP
- B) All clients must change DNS manually
- C) Traffic stops until the active is repaired
- D) Backends start load balancing themselves

<details><summary>Answer</summary>

**A.** Heartbeat failure triggers the standby to claim the VIP. No manual DNS change is needed.

</details>

**6. Why is a "stateless" load balancer easier to scale?**

- A) It stores every session in memory
- B) It needs sticky sessions
- C) It keeps no per-client state, so any LB node can handle any request
- D) It only works with one backend

<details><summary>Answer</summary>

**C.** With no shared state, you can add LB nodes freely. A stateful LB must sync session tables between nodes.

</details>

**7. What is a weakness of DNS-based load balancing?**

- A) It cannot spread traffic at all
- B) It only works inside one server
- C) It requires L7 parsing
- D) Clients and resolvers cache records, so failover can be slow

<details><summary>Answer</summary>

**D.** TTL caching means clients may keep using a dead IP for a while. DNS does spread traffic, just coarsely.

</details>

**8. A cache cluster grows from 10 to 11 nodes. Which algorithm moves the fewest keys?**

- A) Modulo hashing (`hash % N`)
- B) Consistent hashing
- C) Round robin
- D) Least response time

<details><summary>Answer</summary>

**B.** Consistent hashing remaps only about 1/N of keys. Modulo hashing remaps almost all keys when N changes.

</details>

**9. How does a load balancer help against a traffic flood attack?**

- A) It spreads load, can rate-limit or drop bad traffic, and hides backend IPs
- B) It encrypts the database
- C) It turns off health checks
- D) It forces clients to retry faster

<details><summary>Answer</summary>

**A.** Absorbing and filtering traffic at the edge protects backends. Faster client retries would make the flood worse.

</details>

**10. Which is a common load balancing challenge?**

- A) Servers can never be added
- B) HTTP cannot be balanced
- C) Health checks that are too shallow mark broken servers as healthy
- D) Load balancers cannot use TLS

<details><summary>Answer</summary>

**C.** A check that only pings the port may miss a broken database link. The other options are simply false.

</details>

[Back to index](#index)

## 8. API Gateway <a id="concepts-8"></a>

### Flashcards

<details><summary><b>1.</b> What is an API gateway?</summary>

A single entry point in front of many backend services. It handles shared concerns like routing, auth, and rate limiting so each service does not have to.

</details>

<details><summary><b>2.</b> How does an API gateway differ from a load balancer?</summary>

A load balancer spreads traffic across copies of the same service. A gateway understands APIs and routes to different services, adding auth, limits, and transformations.

</details>

<details><summary><b>3.</b> Describe a typical request flow through a gateway.</summary>

Client sends request, gateway checks auth and rate limits, picks the target service by route, optionally transforms the request, forwards it, then shapes and returns the response.

</details>

<details><summary><b>4.</b> What is request aggregation?</summary>

The gateway calls several services for one client request and merges the results into one response. This cuts round trips for mobile or slow clients.

</details>

<details><summary><b>5.</b> What is request/response transformation?</summary>

Changing formats, headers, or fields on the way in or out, e.g. XML to JSON or removing internal fields. It lets clients and services evolve separately.

</details>

<details><summary><b>6.</b> How can a gateway handle API versioning?</summary>

It routes by version in the path or header (e.g. `/v1` vs `/v2`) to the right service build. Old clients keep working while new versions roll out.

</details>

<details><summary><b>7.</b> What is API monetisation at a gateway?</summary>

Tracking usage per API key and applying plans, quotas, and billing. The gateway already sees every call, so metering there is natural.

</details>

<details><summary><b>8.</b> Name key benefits of an API gateway.</summary>

One place for security and policies, simpler clients, hidden internal layout, and central monitoring and logging.

</details>

<details><summary><b>9.</b> Name key drawbacks of an API gateway.</summary>

An extra hop adds latency, it can be a bottleneck or single point of failure, and it adds another component to run and configure.

</details>

<details><summary><b>10.</b> When is a gateway worth it?</summary>

When you have many services and many client types that need common auth, limits, and routing. For a single small service, it is often overkill.

</details>

<details><summary><b>11.</b> What is the Backend for Frontend (BFF) pattern?</summary>

A separate gateway layer per client type (e.g. web, mobile) that shapes APIs to that client's needs. It avoids one bloated gateway serving everyone.

</details>

<details><summary><b>12.</b> Why can a gateway cache responses?</summary>

To serve repeated read requests without hitting backends. This lowers latency and backend load for data that does not change often.

</details>

### Quiz

**1. Which job belongs to an API gateway but not to a basic L4 load balancer?**

- A) Spreading TCP connections
- B) Checking JWT tokens and routing by API path
- C) Forwarding packets by port
- D) Using a virtual IP

<details><summary>Answer</summary>

**B.** Auth and path routing need API awareness. An L4 load balancer only sees IPs and ports.

</details>

**2. A mobile home screen needs data from 5 services. What reduces client round trips?**

- A) Gateway response aggregation
- B) DNS round robin
- C) Sticky sessions
- D) Write-back caching

<details><summary>Answer</summary>

**A.** The gateway fans out and merges, so the phone makes one call. Sticky sessions do not reduce the number of calls.

</details>

**3. What is the main performance cost of an API gateway?**

- A) It doubles database size
- B) It disables caching
- C) It adds an extra network hop and processing time
- D) It requires clients to use UDP

<details><summary>Answer</summary>

**C.** Every request passes through one more component. Gateways often add caching rather than disable it.

</details>

**4. A team has one monolith and one web client. Should they add a gateway?**

- A) Yes, gateways are always required
- B) Yes, to enable HTTPS
- C) Yes, because load balancers cannot route HTTP
- D) Probably not yet; a reverse proxy or LB may be enough

<details><summary>Answer</summary>

**D.** A gateway pays off with many services and clients. HTTPS works fine without a gateway.

</details>

**5. Web and mobile clients need very different payloads. Which pattern fits?**

- A) Backend for Frontend
- B) Single shared database
- C) Active-passive failover
- D) Leaky bucket

<details><summary>Answer</summary>

**A.** BFF gives each client type its own tailored API layer. Leaky bucket is a rate-limiting algorithm.

</details>

**6. How do you avoid the gateway becoming a single point of failure?**

- A) Put all business logic in it
- B) Run several stateless gateway instances behind a load balancer
- C) Use only one large instance
- D) Turn off health checks

<details><summary>Answer</summary>

**B.** Multiple stateless copies give redundancy and scale. One big instance is still a single point of failure.

</details>

**7. What should generally NOT live in an API gateway?**

- A) Authentication checks
- B) Rate limiting
- C) Core business rules like order pricing
- D) Request logging

<details><summary>Answer</summary>

**C.** Business logic belongs in services; a gateway full of logic becomes a hard-to-change monolith. Auth and limits are classic gateway jobs.

</details>

**8. Old clients call `/v1/orders` while new clients call `/v2/orders`. Which gateway feature helps?**

- A) Compression
- B) Collapsed forwarding
- C) IP hashing
- D) Versioned routing

<details><summary>Answer</summary>

**D.** The gateway maps each version to the right backend. Compression does not affect routing.

</details>

**9. A public API sells paid tiers with monthly call quotas. Which gateway job supports this?**

- A) Monetisation with usage metering per API key
- B) TLS termination
- C) Response aggregation
- D) Health checks

<details><summary>Answer</summary>

**A.** The gateway counts calls per key and enforces plan limits. TLS termination is about encryption, not billing.

</details>

**10. Why is a gateway good for monitoring?**

- A) It stores all database rows
- B) It replaces application logs
- C) Every external call passes through it, so metrics and traces are collected in one place
- D) It hides errors from operators

<details><summary>Answer</summary>

**C.** A single entry point gives a full view of traffic, latency, and errors. It adds to service logs, it does not replace them.

</details>

[Back to index](#index)

## 9. Rate Limiting <a id="concepts-9"></a>

### Flashcards

<details><summary><b>1.</b> What does rate limiting do?</summary>

It caps how many requests a client can make in a time period. Extra requests are rejected or delayed to protect the system and keep usage fair.

</details>

<details><summary><b>2.</b> How can a rate limiter identify a client?</summary>

By user ID, API key, or IP address. User or key is more precise; IP can wrongly group many users behind one NAT.

</details>

<details><summary><b>3.</b> How is throttling different from hard rejection?</summary>

Throttling slows or queues extra requests instead of failing them right away. Hard rejection returns an error (usually HTTP 429) at once.

</details>

<details><summary><b>4.</b> How does the token bucket work?</summary>

Tokens drip into a bucket at a fixed rate up to a max size. Each request takes a token; if none are left, it is rejected. It allows short bursts up to the bucket size.

</details>

<details><summary><b>5.</b> How does the leaky bucket work?</summary>

Requests enter a queue and leave at a constant rate. It smooths bursts into a steady flow; if the queue is full, new requests are dropped.

</details>

<details><summary><b>6.</b> What is the weakness of a fixed window counter?</summary>

Traffic can burst at window edges. A client can send the full limit at the end of one window and again at the start of the next, nearly doubling the rate briefly.

</details>

<details><summary><b>7.</b> How does a sliding window log work?</summary>

It stores a timestamp for every request and counts those within the last window. It is very accurate but uses a lot of memory.

</details>

<details><summary><b>8.</b> How does a sliding window counter work?</summary>

It blends the current and previous fixed-window counts, weighted by how far into the current window we are. It is cheap and smooths edge bursts well enough.

</details>

<details><summary><b>9.</b> Why is distributed rate limiting hard?</summary>

Many servers must share one count. Separate read-then-write steps can race, letting extra requests through.

</details>

<details><summary><b>10.</b> How do you avoid race conditions with a Redis counter?</summary>

Use atomic commands like `INCR` with expiry, or a Lua script that checks and updates in one step. Redis runs each script atomically.

</details>

<details><summary><b>11.</b> What should a 429 response include?</summary>

A `Retry-After` header saying when to try again, and ideally rate-limit headers showing the limit, remaining calls, and reset time.

</details>

<details><summary><b>12.</b> How should clients react to being rate limited?</summary>

Wait as told by `Retry-After`, then retry with exponential backoff plus random jitter. This avoids all clients retrying at the same moment.

</details>

### Quiz

**1. Which algorithm allows short bursts while keeping a long-term average rate?**

- A) Leaky bucket
- B) Token bucket
- C) Fixed window
- D) Sliding window log

<details><summary>Answer</summary>

**B.** Saved-up tokens allow bursts up to bucket size. Leaky bucket forces a steady output rate.

</details>

**2. You must send requests to a fragile downstream at a perfectly steady rate. Which algorithm?**

- A) Token bucket
- B) Fixed window
- C) Random drop
- D) Leaky bucket

<details><summary>Answer</summary>

**D.** Leaky bucket drains at a constant rate, smoothing bursts. Token bucket lets bursts through.

</details>

**3. Limit is 100/minute with fixed windows. What can happen around 12:00:59–12:01:01?**

- A) Up to ~200 requests can pass in two seconds
- B) Exactly 100 requests pass, no more
- C) All requests are blocked
- D) Only 50 requests pass

<details><summary>Answer</summary>

**A.** 100 at the end of one window plus 100 at the start of the next. This edge burst is the main flaw of fixed windows.

</details>

**4. Which algorithm is most accurate but uses the most memory?**

- A) Fixed window counter
- B) Token bucket
- C) Sliding window log
- D) Sliding window counter

<details><summary>Answer</summary>

**C.** It stores every request timestamp. The sliding window counter trades a little accuracy for far less memory.

</details>

**5. Ten API servers each keep their own counter with limit 100. What goes wrong?**

- A) Clients are blocked after 10 requests
- B) A client may get up to ~1000 requests through
- C) Redis crashes
- D) Nothing; it is exact

<details><summary>Answer</summary>

**B.** Each server allows 100, so the real limit is multiplied. A shared store or split limits fixes this.

</details>

**6. Two servers both read count=99, both allow, both write 100. How do you fix this?**

- A) Add more servers
- B) Use a longer window
- C) Switch to IP-based limits
- D) Use an atomic increment or a Lua script in Redis

<details><summary>Answer</summary>

**D.** Atomic operations remove the read-then-write race. Longer windows do not fix the race itself.

</details>

**7. Which HTTP status code means "too many requests"?**

- A) 503
- B) 403
- C) 429
- D) 401

<details><summary>Answer</summary>

**C.** 429 is the standard rate-limit code. 503 means the service is unavailable, which is a different problem.

</details>

**8. Why add random jitter to client retry backoff?**

- A) To spread retries out so clients do not all hit the server at once
- B) To make retries faster
- C) To skip the Retry-After header
- D) To bypass the limit

<details><summary>Answer</summary>

**A.** Jitter breaks up synchronised retry waves. It does not make retries faster or bypass limits.

</details>

**9. Many office users share one public IP and get blocked together. What is a better key?**

- A) Time of day
- B) Server hostname
- C) Request size
- D) User ID or API key

<details><summary>Answer</summary>

**D.** Per-user or per-key limits treat each person fairly. IP-based limits lump everyone behind NAT together.

</details>

**10. Where is rate limiting often placed in a microservice system?**

- A) Only inside the database
- B) At the API gateway or edge, before requests reach services
- C) Only in the browser
- D) In the DNS server

<details><summary>Answer</summary>

**B.** Limiting at the edge stops bad traffic early and in one place. Browser-only limits are easy to bypass.

</details>

[Back to index](#index)

## 10. Caching <a id="concepts-10"></a>

### Flashcards

<details><summary><b>1.</b> What are a cache hit and a cache miss?</summary>

A hit means the data was found in the cache and returned fast. A miss means it was not there, so the system fetched it from the slower source.

</details>

<details><summary><b>2.</b> What is eviction?</summary>

Removing items from a full cache to make room for new ones, based on a replacement policy such as LRU.

</details>

<details><summary><b>3.</b> What is stale data in a cache?</summary>

A cached copy that no longer matches the source because the source changed. Staleness is the main price paid for caching.

</details>

<details><summary><b>4.</b> Name common cache locations.</summary>

Client/browser, CDN, DNS, reverse proxy, application memory, a shared cache like Redis, disk, and the database's own buffer cache.

</details>

<details><summary><b>5.</b> How do LRU and LFU differ?</summary>

LRU evicts the item not used for the longest time. LFU evicts the item used the fewest times, which keeps long-term popular items.

</details>

<details><summary><b>6.</b> What is write-through caching?</summary>

Every write goes to the cache and the database at the same time. Reads stay fresh, but writes are slower.

</details>

<details><summary><b>7.</b> What is write-around caching?</summary>

Writes go straight to the database and skip the cache. It avoids filling the cache with data that may never be read, but the next read is a miss.

</details>

<details><summary><b>8.</b> What is write-back (write-behind) caching?</summary>

Writes go to the cache first and are saved to the database later in batches. Writes are very fast, but data can be lost if the cache fails before flushing.

</details>

<details><summary><b>9.</b> How do cache-aside and read-through differ?</summary>

In cache-aside, the app checks the cache and loads from the DB itself on a miss. In read-through, the cache library loads from the DB on a miss for the app.

</details>

<details><summary><b>10.</b> What are purge, ban, and TTL?</summary>

Purge removes one cached item now. Ban removes all items matching a pattern. TTL lets items expire on their own after a set time.

</details>

<details><summary><b>11.</b> What is a cache stampede (thundering herd)?</summary>

When a hot key expires, many requests miss at once and all hit the database. Fix with a lock so one request refills, early refresh, or random TTL jitter.

</details>

<details><summary><b>12.</b> What is cache penetration and how do you stop it?</summary>

Requests for keys that do not exist always miss and hit the DB. Cache the "not found" result briefly or use a Bloom filter to reject unknown keys.

</details>

### Quiz

**1. Which write strategy risks losing data if the cache node crashes?**

- A) Write-through
- B) Write-around
- C) Write-back
- D) Cache-aside reads

<details><summary>Answer</summary>

**C.** Write-back delays saving to the DB, so unflushed writes can vanish. Write-through saves to both right away.

</details>

**2. Logs are written often but almost never read back soon. Which write strategy fits?**

- A) Write-around
- B) Write-through
- C) Write-back
- D) Read-through

<details><summary>Answer</summary>

**A.** Write-around keeps rarely-read data out of the cache. Write-through would fill the cache with useless entries.

</details>

**3. A popular key expires and 5,000 requests hit the DB at once. What is this?**

- A) Cache penetration
- B) Cache pollution
- C) Big key
- D) Cache stampede

<details><summary>Answer</summary>

**D.** Many concurrent misses on one expired hot key is a stampede. Penetration is about keys that do not exist.

</details>

**4. Attackers request random product IDs that do not exist, hammering the DB. Best fix?**

- A) Increase TTL on existing keys
- B) Cache empty results briefly or use a Bloom filter
- C) Switch to LFU
- D) Use write-back

<details><summary>Answer</summary>

**B.** Negative caching or a Bloom filter stops repeated misses for missing keys. Longer TTL only helps keys that exist.

</details>

**5. Which eviction policy keeps items that are used often over a long time, even if not used recently?**

- A) LRU
- B) FIFO
- C) LFU
- D) Random

<details><summary>Answer</summary>

**C.** LFU counts usage frequency. LRU only looks at recency, so a popular item idle for a moment may be evicted.

</details>

**6. In cache-aside, who loads data from the DB on a miss?**

- A) The application code
- B) The cache itself
- C) The CDN
- D) The database pushes it automatically

<details><summary>Answer</summary>

**A.** The app reads the DB and fills the cache. In read-through, the cache does this instead.

</details>

**7. One key holds a 50 MB list, causing slow reads and network spikes. What is the problem?**

- A) Hot key
- B) Big key
- C) Cache drift
- D) Thundering herd

<details><summary>Answer</summary>

**B.** An oversized value is a big key; fix by splitting or compressing it. A hot key is about request volume, not size.

</details>

**8. One celebrity profile key gets so many reads that its single cache node overloads. A good fix?**

- A) Delete the key
- B) Disable caching
- C) Use write-around
- D) Replicate the hot key across nodes or add a local in-process cache

<details><summary>Answer</summary>

**D.** Spreading copies of a hot key shares the load. Disabling the cache would push all that load onto the DB.

</details>

**9. Which metric best tells you if a cache is useful?**

- A) Hit rate
- B) Number of servers
- C) Disk brand
- D) Key name length

<details><summary>Answer</summary>

**A.** A high hit rate means most reads avoid the slow source. Miss rate, latency, and size help too, but hit rate is the headline number.

</details>

**10. You need a quick way to remove all cached pages under `/products/*` after a big price update. What do you use?**

- A) Purge each URL one by one
- B) Wait for TTL
- C) Ban by pattern
- D) LRU eviction

<details><summary>Answer</summary>

**C.** A ban invalidates everything matching a pattern at once. Waiting for TTL leaves stale prices showing for a while.

</details>

[Back to index](#index)

## 11. CDN <a id="concepts-11"></a>

### Flashcards

<details><summary><b>1.</b> What is a CDN?</summary>

A Content Delivery Network is a set of servers spread around the world that keep copies of content close to users. It cuts latency and takes load off the main (origin) servers.

</details>

<details><summary><b>2.</b> What is a point of presence (PoP)?</summary>

A PoP is a physical site where the CDN runs a group of edge servers. PoPs are usually placed near ISPs and internet exchange points so users reach them in few network hops.

</details>

<details><summary><b>3.</b> What is the difference between an edge server and an origin server?</summary>

The origin holds the source-of-truth content. Edge servers keep cached copies and serve nearby users; on a cache miss they fetch from the origin (or a mid-tier cache).

</details>

<details><summary><b>4.</b> What content belongs on a CDN?</summary>

Static, widely shared files: images, video, JS/CSS, fonts, downloads, and cacheable API responses. Personal or fast-changing data (carts, balances) is usually not cached, though the CDN can still speed up its delivery path.

</details>

<details><summary><b>5.</b> How does anycast routing work for a CDN?</summary>

Many PoPs announce the same IP address. Internet routing (BGP) then sends each user to the PoP that is closest in network terms, and failover happens automatically if a PoP stops announcing.

</details>

<details><summary><b>6.</b> How does DNS-based request routing work?</summary>

The CDN's DNS server answers each lookup with the IP of a suitable edge, based on resolver location, PoP load, and health. Weak spots: the resolver may be far from the user, and cached DNS answers slow down failover.

</details>

<details><summary><b>7.</b> What is GeoIP routing?</summary>

It maps a client IP to an approximate location to pick a PoP or apply regional rules (for example, licensing). It is imprecise for VPN users or mobile carriers.

</details>

<details><summary><b>8.</b> What does TTL control in a CDN?</summary>

TTL is how long an edge may serve a cached copy before checking with the origin. A long TTL gives a higher hit ratio but staler content; a short TTL gives fresher content but more origin traffic.

</details>

<details><summary><b>9.</b> What is a purge (invalidation)?</summary>

An explicit request to remove content from edge caches before its TTL ends. It is useful for urgent fixes but takes time to spread to all PoPs and is often rate-limited.

</details>

<details><summary><b>10.</b> Why use versioned URLs for static assets?</summary>

Putting a version or content hash in the file name (like `app.3f9a.js`) makes every release a new URL. You can then cache files for a very long time and never need to purge them.

</details>

<details><summary><b>11.</b> What is the difference between a push CDN and a pull CDN?</summary>

In a push CDN you upload content to the CDN ahead of time; it suits large files that rarely change. In a pull CDN edges fetch from the origin on the first request; it is easy to run and suits busy sites with many files.

</details>

<details><summary><b>12.</b> What are common CDN topologies?</summary>

Flat: every edge talks straight to the origin. Tiered (hierarchical): edges go to a regional mid-tier or "origin shield" first, which merges misses so the origin sees far fewer requests.

</details>

### Quiz

**1. What is the main reason to put a CDN in front of a website?**

- A) To give strong consistency for all data
- B) To lower latency by serving content from servers near users
- C) To replace the application database
- D) To remove the need for an origin server

<details><summary>Answer</summary>

**B.** A CDN serves cached copies close to users, which cuts latency and origin load. It does not remove the origin (D); misses and uncached content still go there.

</details>

**2. What does the header `Cache-Control: no-store` tell caches?**

- A) Cache the response for one day
- B) Cache only in the browser, not in shared caches
- C) Do not store the response in any cache
- D) Store it, but check with the origin before each use

<details><summary>Answer</summary>

**C.** `no-store` forbids caching anywhere. Option D describes `no-cache`, which allows storing but requires revalidation, a common mix-up.

</details>

**3. Which item is the best fit for CDN caching?**

- A) Product images on an online store
- B) A user's current bank balance
- C) A user's shopping cart contents
- D) A page showing a one-time login code

<details><summary>Answer</summary>

**A.** Product images are static and shared by many users. The cart (C) is personal and changes often, so caching it at the edge risks showing wrong data.

</details>

**4. After a deploy, users see old CSS for hours. What is the best long-term fix?**

- A) Set TTL to zero for all files
- B) Purge the whole CDN on every request
- C) Turn off the CDN for CSS
- D) Use versioned file names and long TTLs

<details><summary>Answer</summary>

**D.** A new file name per release means browsers and edges fetch the new file right away, while old files can stay cached safely. TTL zero (A) works but throws away most CDN benefit.

</details>

**5. What does anycast-based CDN routing rely on?**

- A) The same IP prefix announced from many locations via BGP
- B) HTTP 302 redirects to the nearest edge
- C) Very short DNS TTLs
- D) Client-side JavaScript that measures latency

<details><summary>Answer</summary>

**A.** With anycast, network routing picks the nearest PoP for a shared IP. DNS TTLs (C) matter for DNS-based routing, not anycast.

</details>

**6. What is a known weakness of DNS-based CDN routing?**

- A) It cannot route by geography at all
- B) Users using a distant public DNS resolver may be sent to a far-away edge
- C) It needs every PoP to share one IP address
- D) It breaks HTTPS certificates

<details><summary>Answer</summary>

**B.** The DNS server sees the resolver's location, not the user's, so routing can be off. Sharing one IP (C) is how anycast works, not DNS routing.

</details>

**7. When is a push CDN the better choice?**

- A) A busy site whose popular files change unpredictably
- B) A site full of user-uploaded content appearing every second
- C) A small set of large files that rarely change, like installers
- D) Personalized API responses

<details><summary>Answer</summary>

**C.** Push works well when you know exactly what to publish and it rarely changes. For a constant stream of new content (B), a pull CDN avoids managing uploads.

</details>

**8. What is the main job of an origin shield?**

- A) Encrypting traffic between users and edges
- B) Blocking all bot traffic
- C) Compressing images
- D) Acting as a mid-tier cache so many edge misses become one origin request

<details><summary>Answer</summary>

**D.** The shield collapses misses from many PoPs, protecting the origin. Encryption (A) is done by TLS at the edge, not by the shield.

</details>

**9. Your cache hit ratio is low because long-tail content is rarely requested at any single PoP. What helps most?**

- A) Shorter TTLs
- B) Tiered caching so PoPs share a regional cache
- C) Adding disks to the origin servers
- D) Turning off compression

<details><summary>Answer</summary>

**B.** A shared regional tier sees enough combined demand to keep long-tail files warm. Shorter TTLs (A) would lower the hit ratio even more.

</details>

**10. How does a purge differ from TTL expiry?**

- A) Purge only works for images
- B) TTL expiry is triggered by the operator, purge is automatic
- C) Purge removes content on demand; TTL expiry happens on its own after a set time
- D) They are the same thing

<details><summary>Answer</summary>

**C.** Purge is an active, immediate action; TTL expiry is passive. Option B has the roles reversed.

</details>

[Back to index](#index)

## 12. Data Partitioning <a id="concepts-12"></a>

### Flashcards

<details><summary><b>1.</b> What do partitioning, sharding, and partition key mean?</summary>

Partitioning splits a dataset into smaller pieces. Sharding usually means horizontal partitioning across different machines. The partition (shard) key is the field that decides where a record lives.

</details>

<details><summary><b>2.</b> What is horizontal partitioning?</summary>

Splitting a table by rows: every partition has the same columns but holds different rows, for example users A–M on one server and N–Z on another.

</details>

<details><summary><b>3.</b> What is vertical partitioning?</summary>

Splitting by columns or by feature: for example, moving large blob columns to a separate table, or putting the orders tables on a different database from the user tables.

</details>

<details><summary><b>4.</b> What is hybrid partitioning?</summary>

Using both kinds together, such as first splitting by feature (vertical) and then sharding the biggest tables by rows (horizontal).

</details>

<details><summary><b>5.</b> How does range-based sharding work, and what is its risk?</summary>

Each shard owns a continuous key range. Range scans are efficient, but keys like timestamps send all new writes to the newest shard, creating a hotspot.

</details>

<details><summary><b>6.</b> How does hash-based sharding work, and what is its downside?</summary>

A hash of the key picks the shard (for example `hash(key) mod N`). Data spreads evenly, but range queries must hit every shard, and changing N moves most keys unless you use consistent hashing.

</details>

<details><summary><b>7.</b> What is directory-based (lookup) sharding?</summary>

A lookup table maps each key or key group to a shard. It is very flexible for moving data, but the directory is an extra hop and can become a bottleneck or single point of failure unless replicated and cached.

</details>

<details><summary><b>8.</b> What is geographic sharding good for?</summary>

Placing data in the user's region gives lower latency and helps meet data residency laws. Load can be uneven because regions differ in size.

</details>

<details><summary><b>9.</b> What is a hot partition (data skew)?</summary>

One shard receives far more data or traffic than others, such as a celebrity account. Fixes include a better key, adding a random suffix ("salting") to the hot key, or splitting that shard.

</details>

<details><summary><b>10.</b> Why are cross-partition queries and joins hard?</summary>

They need scatter-gather across shards and merging in the app, which is slow and loses single-node transactions. Teams avoid them by co-locating related data under the same key or by denormalizing.

</details>

<details><summary><b>11.</b> What is consistent hashing?</summary>

Nodes and keys are placed on a hash ring, and each key belongs to the next node clockwise. Adding or removing a node moves only about 1/N of the keys instead of nearly all of them.

</details>

<details><summary><b>12.</b> Why use virtual nodes with consistent hashing?</summary>

Each physical server takes many points on the ring, which evens out load, lets stronger machines own more points, and spreads a failed node's keys over many servers instead of one neighbor.

</details>

### Quiz

**1. Which is an example of horizontal partitioning?**

- A) Moving a large `photo` column into its own table
- B) Splitting the orders table by `customer_id` across four servers
- C) Putting billing tables in a separate database
- D) Adding an index on `email`

<details><summary>Answer</summary>

**B.** Rows are split across servers while the schema stays the same. Option A splits columns, which is vertical partitioning.

</details>

**2. What is the main problem with `hash(key) mod N` when you add a server?**

- A) Range queries become faster
- B) It creates hotspots on the newest shard
- C) Most keys map to a new shard, causing huge data movement
- D) It requires a lookup directory

<details><summary>Answer</summary>

**C.** Changing N changes almost every key's result, so most data must move. Hotspots on the newest shard (B) are a range-sharding problem with time-based keys.

</details>

**3. A write-heavy logging system shards by `created_at` ranges. What will happen?**

- A) Nearly all new writes hit the shard holding the latest range
- B) Writes spread evenly over all shards
- C) Range queries by time become impossible
- D) Each shard needs a full copy of the data

<details><summary>Answer</summary>

**A.** New records always have the newest timestamps, so one shard gets all writes. Even spread (B) would need hashing or a compound key.

</details>

**4. In a multi-tenant SaaS app, almost every query is scoped to one tenant. What is the best shard key?**

- A) `created_at`
- B) A random UUID per row
- C) The user's country
- D) `tenant_id`

<details><summary>Answer</summary>

**D.** Keeping each tenant on one shard lets most queries hit a single shard. A random UUID (B) spreads load well but forces every tenant query to scatter across all shards.

</details>

**5. With consistent hashing, about how many keys move when one node is added to N nodes?**

- A) All keys
- B) About 1/N of the keys, taken from neighbors
- C) None
- D) About half of the keys

<details><summary>Answer</summary>

**B.** Only keys in the new node's ring segment move. "All keys" (A) is what happens with plain mod-N hashing.

</details>

**6. What problem do virtual nodes mainly solve?**

- A) Encrypting data at rest
- B) Cross-shard joins
- C) Uneven load on the ring and dumping a failed node's load on one neighbor
- D) Replication lag

<details><summary>Answer</summary>

**C.** Many small ring segments per server smooth out the distribution. They do nothing for cross-shard joins (B), which are a query-design issue.

</details>

**7. What is the biggest risk of directory-based sharding?**

- A) It cannot move keys between shards
- B) It only supports range queries
- C) It always causes data skew
- D) The lookup service can become a bottleneck or single point of failure

<details><summary>Answer</summary>

**D.** Every request depends on the directory, so it must be replicated and cached. Moving keys (A) is actually its main strength.

</details>

**8. Interview: a celebrity's posts overload one shard. What is a good fix?**

- A) Split the hot key into sub-keys (salting) and merge results on read
- B) Add the same number of replicas to every shard
- C) Switch all shards to range partitioning
- D) Move the whole database to a bigger server

<details><summary>Answer</summary>

**A.** Salting spreads one hot key across several partitions. Adding replicas everywhere (B) wastes money and does not help write load on the hot shard.

</details>

**9. Which is NOT a typical benefit of partitioning?**

- A) Scaling writes across machines
- B) Smaller indexes per node
- C) A failure affects only part of the data
- D) Simpler transactions that span many entities

<details><summary>Answer</summary>

**D.** Partitioning makes cross-entity transactions harder, not simpler. Fault isolation (C) is a real benefit since one shard failing does not take down all data.

</details>

**10. Why would a company choose geographic sharding?**

- A) To make cross-region joins faster
- B) To guarantee perfectly even load
- C) For lower latency and to keep data inside required legal regions
- D) To avoid needing a partition key

<details><summary>Answer</summary>

**C.** Local data means faster access and easier compliance. Load is often uneven (B) because regions have different numbers of users.

</details>

[Back to index](#index)

## 13. Redundancy & Replication <a id="concepts-13"></a>

### Flashcards

<details><summary><b>1.</b> What is a single point of failure (SPOF)?</summary>

A part whose failure brings down the whole system, like one database server or one load balancer. You remove it with redundancy plus automatic failover.

</details>

<details><summary><b>2.</b> How do redundancy and replication differ?</summary>

Redundancy means having extra copies of components (servers, power, network links) so one can take over. Replication means keeping copies of data in sync across nodes; it is one way to make data redundant.

</details>

<details><summary><b>3.</b> What is synchronous replication?</summary>

The leader waits for replicas to confirm before telling the client the write succeeded. No confirmed data is lost on failover, but writes are slower and can stall if a replica is down.

</details>

<details><summary><b>4.</b> What is asynchronous replication?</summary>

The leader confirms the write right away and replicas catch up later. It is fast, but recent writes can be lost if the leader dies, and replicas may serve stale data.

</details>

<details><summary><b>5.</b> What is semi-synchronous replication?</summary>

The leader waits for at least one replica to confirm, while the others update asynchronously. It balances durability and latency.

</details>

<details><summary><b>6.</b> What is replication lag and how do you handle it?</summary>

It is the delay before a write on the leader shows up on a replica. It breaks read-your-writes; fixes include reading your own recent writes from the leader or keeping a user pinned to an up-to-date replica.

</details>

<details><summary><b>7.</b> What is single-leader replication?</summary>

All writes go to one leader that streams changes to followers. It is simple and has no write conflicts, but the leader limits write throughput and needs failover.

</details>

<details><summary><b>8.</b> What is multi-leader replication?</summary>

Several nodes accept writes (often one per data center) and sync with each other. It gives local write speed and survives a data center loss, but conflicting writes must be resolved (last-write-wins, merge logic, CRDTs).

</details>

<details><summary><b>9.</b> How does leaderless quorum replication work?</summary>

Clients write to W and read from R out of N replicas; if W + R > N, every read overlaps the latest write. Systems like Cassandra use read repair and hinted handoff to fix stale copies.

</details>

<details><summary><b>10.</b> What is chain replication?</summary>

Replicas form a chain: writes enter at the head and pass down, and the tail confirms writes and serves reads. It gives strong consistency with good throughput, but one slow node slows the whole chain.

</details>

<details><summary><b>11.</b> Why is replication not a backup, and how does backup differ from disaster recovery?</summary>

Replicas copy mistakes too: deletes, corruption, and bad migrations spread within seconds. A backup is a point-in-time copy you can restore; disaster recovery is the full plan (other region, runbooks, failover) to bring service back.

</details>

<details><summary><b>12.</b> What are RPO and RTO?</summary>

RPO (Recovery Point Objective) is the most data loss you accept, measured in time. RTO (Recovery Time Objective) is the most downtime you accept before service is back.

</details>

### Quiz

**1. Your app runs on one database server. What best removes this SPOF?**

- A) Upgrading to a larger CPU
- B) Adding a standby replica with automatic failover
- C) Adding more application servers
- D) Taking nightly backups

<details><summary>Answer</summary>

**B.** A standby that takes over removes the single point of failure. Nightly backups (D) protect data but leave you down until a restore finishes.

</details>

**2. What is the main risk of asynchronous replication?**

- A) Every write becomes much slower
- B) You cannot add read replicas
- C) Writes already confirmed to clients can be lost if the leader dies
- D) It requires a quorum on every write

<details><summary>Answer</summary>

**C.** Replicas may not yet have the newest writes when the leader fails. Slow writes (A) are the cost of synchronous replication, not async.

</details>

**3. With N = 3 replicas, which setting guarantees reads see the latest write?**

- A) W = 2, R = 2
- B) W = 1, R = 1
- C) W = 1, R = 2
- D) W = 2, R = 1

<details><summary>Answer</summary>

**A.** 2 + 2 > 3, so read and write sets always overlap. W = 2, R = 1 (D) sums to 3, which is not greater than N.

</details>

**4. A user edits their profile, refreshes, and sees the old value. What is the likely cause?**

- A) The leader rejected the write
- B) A network partition split the cluster
- C) The CDN is down
- D) The read went to an async replica that has not caught up yet

<details><summary>Answer</summary>

**D.** This is classic replication lag breaking read-your-writes. A rejected write (A) would have shown an error to the user.

</details>

**5. What is the hardest problem with multi-leader replication?**

- A) Reads are always slow
- B) Resolving conflicting writes made on different leaders
- C) It cannot span data centers
- D) It needs chain ordering

<details><summary>Answer</summary>

**B.** Two leaders can change the same record at once, so you need a conflict strategy. Spanning data centers (C) is actually its main use case.

</details>

**6. What do read replicas mainly help with?**

- A) Increasing write throughput
- B) Avoiding write conflicts
- C) Scaling read traffic and offloading reports from the primary
- D) Reducing total storage cost

<details><summary>Answer</summary>

**C.** Replicas share read load; all writes still go to the primary. So they do not raise write throughput (A), and they add storage cost (D).

</details>

**7. An engineer accidentally runs `DROP TABLE` on the primary. What about the replicas?**

- A) They are untouched, so just promote one
- B) They keep the table until the next restart
- C) They block the command automatically
- D) They drop the table too, so you must restore from a backup

<details><summary>Answer</summary>

**D.** Replicas faithfully copy the drop. Believing a replica is safe (A) is exactly the "replication is a backup" mistake.

</details>

**8. A system has an RPO of 5 minutes. What does that mean?**

- A) At most 5 minutes of data may be lost
- B) Service must be back within 5 minutes
- C) Backups are kept for 5 minutes
- D) Replication lag is always 5 minutes

<details><summary>Answer</summary>

**A.** RPO limits data loss in time. Getting service back within a time limit (B) is RTO.

</details>

**9. What is snapshot replication?**

- A) Streaming every change in real time
- B) Copying the full data state at set times, so replicas are stale between snapshots
- C) Passing writes along a chain of nodes
- D) Writing to a quorum of nodes

<details><summary>Answer</summary>

**B.** Snapshots copy the whole dataset periodically, which suits data that changes rarely. Real-time streaming (A) describes log-based replication.

</details>

**10. A database replicates synchronously to a standby in the same region and asynchronously to another region. What is this?**

- A) Leaderless quorum replication
- B) Chain replication
- C) A hybrid approach: no local data loss plus cheap cross-region disaster recovery
- D) Multi-leader replication

<details><summary>Answer</summary>

**C.** It mixes sync and async to balance safety and latency. It is not multi-leader (D) because only the primary accepts writes.

</details>

[Back to index](#index)

## 14. CAP Theorem & beyond <a id="concepts-14"></a>

### Flashcards

<details><summary><b>1.</b> What does C (Consistency) mean in CAP?</summary>

Linearizability: every read returns the most recent completed write, as if there were only one copy of the data.

</details>

<details><summary><b>2.</b> What does A (Availability) mean in CAP?</summary>

Every request to a working (non-failed) node gets a non-error reply, even if that reply might be stale.

</details>

<details><summary><b>3.</b> What does P (Partition tolerance) mean in CAP?</summary>

The system keeps operating even when messages between nodes are lost or delayed, splitting the cluster into groups that cannot talk.

</details>

<details><summary><b>4.</b> How is the C in CAP different from the C in ACID?</summary>

ACID consistency means a transaction keeps the database's rules (constraints, invariants) valid. CAP consistency means all replicas agree on the latest value. They are unrelated ideas that share a letter.

</details>

<details><summary><b>5.</b> Why are network partitions not optional?</summary>

Switches fail, cables get cut, and long pauses make nodes look dead. You cannot opt out of partitions, so the real choice is what to give up when one happens: consistency or availability.

</details>

<details><summary><b>6.</b> How does a CP system behave during a partition?</summary>

It rejects or blocks some requests (usually on the minority side) rather than return stale or conflicting data. Examples: ZooKeeper, etcd, HBase.

</details>

<details><summary><b>7.</b> How does an AP system behave during a partition?</summary>

All sides keep answering, possibly with stale data, and replicas reconcile after the partition heals. Examples: Cassandra, DynamoDB with default reads, Riak.

</details>

<details><summary><b>8.</b> Why is "CA" not a real option for distributed systems?</summary>

CA only works on a single node or by assuming the network never fails. In a real cluster a partition will happen, and then a "CA" system must either stop answering or return wrong data.

</details>

<details><summary><b>9.</b> What is PACELC?</summary>

If there is a Partition, choose Availability or Consistency; Else (normal times), choose Latency or Consistency. Cassandra is PA/EL; Spanner-style systems are PC/EC.

</details>

<details><summary><b>10.</b> What is a CRDT?</summary>

A Conflict-free Replicated Data Type, such as a counter or set, whose merge rule always gives the same result in any order. Replicas can update independently and still converge without coordination.

</details>

<details><summary><b>11.</b> What are per-operation consistency choices?</summary>

Many databases let each request pick its level: Cassandra ONE/QUORUM/ALL, DynamoDB's strongly consistent read flag, MongoDB read and write concerns. Use strong for money, weaker for likes or view counts.

</details>

<details><summary><b>12.</b> How should you discuss consistency trade-offs in an interview?</summary>

Split the data by need: say which parts must be strongly consistent and which can be eventual, explain what each does during a partition, and name the cost (latency) and tools (quorums, read-your-writes) you would use.

</details>

### Quiz

**1. What does Consistency mean in the CAP theorem?**

- A) Database constraints are never violated
- B) Every read sees the latest completed write (linearizability)
- C) All nodes have the same hardware
- D) Data is eventually the same on all nodes

<details><summary>Answer</summary>

**B.** CAP's C is linearizability. Option A is ACID's consistency, a different concept.

</details>

**2. During a partition, what does a ZooKeeper node on the minority side do?**

- A) Keeps accepting writes and merges later
- B) Becomes the new leader
- C) Stops serving writes to stay consistent
- D) Deletes its data

<details><summary>Answer</summary>

**C.** ZooKeeper needs a majority quorum, so the minority side refuses writes (CP). Accepting writes and merging later (A) is AP behavior.

</details>

**3. Which database is designed as AP by default?**

- A) Cassandra
- B) ZooKeeper
- C) etcd
- D) HBase

<details><summary>Answer</summary>

**A.** Cassandra stays available and reconciles later, with tunable consistency. ZooKeeper (B) is a classic CP system.

</details>

**4. Why is calling a distributed database "CA" misleading?**

- A) CA systems are always slower
- B) CA is only for NoSQL databases
- C) CA means no replication at all
- D) Partitions will happen, and then the system must give up C or A anyway

<details><summary>Answer</summary>

**D.** You cannot skip partitions, so "CA" just hides what happens when one occurs. Option C is wrong because the claim is about behavior during failure, not replication.

</details>

**5. In PACELC, what does "EL" mean?**

- A) When partitioned, prefer low latency
- B) In normal operation, prefer low latency over strong consistency
- C) Every lock is exclusive
- D) Eventually, leaders are elected

<details><summary>Answer</summary>

**B.** The "E" (else) branch covers normal times with no partition. Option A mixes it up with the partition branch.

</details>

**6. A shopping cart must never lose an "add item," even during a partition. What fits best?**

- A) CP: reject adds when quorum is lost
- B) Single node with no replicas
- C) AP: accept adds everywhere and merge carts later (for example, a set CRDT)
- D) Disable the cart during network issues

<details><summary>Answer</summary>

**C.** Availability matters more here, and merging is safe for adds. CP (A) would reject adds and lose sales.

</details>

**7. A bank transfer must never show a wrong balance. What should the system do during a partition?**

- A) Serve the last cached balance
- B) Accept writes on both sides and merge later
- C) Use last-write-wins
- D) Use strong consistency and reject the operation if a quorum is not reachable

<details><summary>Answer</summary>

**D.** Correctness beats availability for money, so CP behavior is right. Last-write-wins (C) can silently lose a debit or credit.

</details>

**8. How does a grow-only counter (G-Counter) CRDT merge two replicas?**

- A) For each node, take the max of its count, then sum all nodes
- B) Add the two total values together
- C) Keep the value with the latest timestamp
- D) Take the minimum value

<details><summary>Answer</summary>

**A.** Per-node max is safe to apply in any order and never double counts. Adding totals (B) double counts increments both replicas already share.

</details>

**9. How does a MongoDB replica set behave by default during a partition?**

- A) Both sides accept writes and merge later
- B) Every node becomes a primary
- C) Writes go to whichever node is fastest
- D) The majority side elects a primary; the minority side cannot accept writes

<details><summary>Answer</summary>

**D.** MongoDB needs a majority to keep a primary, which makes it lean CP. Writing on both sides (A) would be AP, which it does not do by default.

</details>

**10. What is true about DynamoDB reads?**

- A) Reads are eventually consistent by default, and you can ask for a strongly consistent read per request
- B) Reads are always strongly consistent
- C) Consistency can only be set once per table
- D) It offers no consistency options

<details><summary>Answer</summary>

**A.** DynamoDB lets you choose per read, a good example of per-operation consistency. "Always strong" (B) is wrong; the default is eventual.

</details>

[Back to index](#index)

## 15. Databases <a id="concepts-15"></a>

### Flashcards

<details><summary><b>1.</b> What is the difference between a database and a DBMS?</summary>

A database is the organized data itself. A DBMS is the software that stores, queries, secures, and manages it, such as PostgreSQL, MySQL, or MongoDB.

</details>

<details><summary><b>2.</b> What are the basics of the relational model?</summary>

Data lives in tables of rows and columns. A primary key identifies each row, a foreign key points to a row in another table, and SQL is used to query and join tables.

</details>

<details><summary><b>3.</b> What is a storage engine?</summary>

The part of a DBMS that decides how data is stored, indexed, and locked on disk, for example InnoDB in MySQL, or B-tree versus LSM-tree designs.

</details>

<details><summary><b>4.</b> Where does the relational model start to strain?</summary>

Very high write scale across many nodes, schema changes on huge tables, deeply nested or highly varied data, and queries with many relationship hops.

</details>

<details><summary><b>5.</b> What is a key-value store?</summary>

A store that reads and writes values by key only. It is extremely fast and simple but supports little querying. Examples: Redis, DynamoDB.

</details>

<details><summary><b>6.</b> What is a document database?</summary>

It stores JSON-like documents with flexible schemas and lets you query by fields. It is good for data read as a whole unit. Examples: MongoDB, Couchbase.

</details>

<details><summary><b>7.</b> What is a wide-column store?</summary>

Rows are partitioned by key and can have many dynamic columns grouped into families. It handles huge write volumes. Examples: Cassandra, HBase, Bigtable.

</details>

<details><summary><b>8.</b> What is a graph database?</summary>

It stores nodes and edges with properties and is fast at multi-hop traversals, such as social networks, fraud rings, and recommendations. Example: Neo4j.

</details>

<details><summary><b>9.</b> What are time-series and search databases for?</summary>

Time-series databases (InfluxDB, TimescaleDB) handle append-heavy timestamped data with retention and downsampling. Search engines (Elasticsearch, OpenSearch) use inverted indexes for full-text search and relevance ranking.

</details>

<details><summary><b>10.</b> What is ACID versus BASE?</summary>

ACID gives Atomic, Consistent, Isolated, Durable transactions. BASE (Basically Available, Soft state, Eventually consistent) trades strict guarantees for availability and scale.

</details>

<details><summary><b>11.</b> What is normalization versus denormalization?</summary>

Normalization removes duplicate data, avoiding update anomalies but needing more joins. Denormalization copies data to make reads fast, at the cost of harder writes and risk of copies getting out of sync.

</details>

<details><summary><b>12.</b> What is database federation?</summary>

Splitting databases by function, such as separate users, orders, and products databases on different servers. Each carries less load, but joins and transactions across them move into the application.

</details>

### Quiz

**1. What is a foreign key?**

- A) A unique ID for each row in its own table
- B) A column that refers to the primary key of another table
- C) An encryption key for the database
- D) A key used only by external systems

<details><summary>Answer</summary>

**B.** Foreign keys link tables together. Option A describes a primary key.

</details>

**2. A payments service must move money between accounts with strict guarantees. What should you choose?**

- A) A key-value cache
- B) A search engine
- C) A relational database with ACID transactions
- D) An eventually consistent wide-column store

<details><summary>Answer</summary>

**C.** Atomic multi-row transactions prevent half-done transfers. An eventually consistent store (D) can show wrong balances for a while.

</details>

**3. A product catalog has different attributes per category and is usually read as one object. What fits best?**

- A) A document database
- B) A graph database
- C) A time-series database
- D) A key-value store with no field queries

<details><summary>Answer</summary>

**A.** Flexible documents match varied attributes and whole-object reads. A pure key-value store (D) cannot filter by fields like price or brand.

</details>

**4. Which database best answers "friends of friends who like hiking"?**

- A) A time-series database
- B) A wide-column store
- C) A key-value store
- D) A graph database

<details><summary>Answer</summary>

**D.** Graph databases are built for multi-hop relationship queries. A wide-column store (B) would need many lookups or heavy denormalization.

</details>

**5. What is the main trade-off of an in-memory database versus an on-disk one?**

- A) It is slower but cheaper
- B) It is much faster, but RAM is costly and durability needs snapshots, logs, or replicas
- C) It cannot use indexes
- D) It only supports SQL

<details><summary>Answer</summary>

**B.** RAM gives very low latency but costs more and loses data on crash unless persisted. Option A has the trade-off backwards.

</details>

**6. How does mirroring usually differ from replication?**

- A) Mirroring copies only some tables to many readable nodes
- B) They are always identical terms with no difference
- C) Mirroring keeps a full exact copy on a standby mainly for failover; replication copies data to one or more nodes, often readable and often async
- D) Replication is only used for backups

<details><summary>Answer</summary>

**C.** Mirroring is about a hot standby copy; replication is broader and often used to scale reads. Option A describes replication, not mirroring.

</details>

**7. When does denormalization make sense?**

- A) When writes are frequent and must be simple
- B) When storage is the main constraint
- C) When data must never be duplicated
- D) When the workload is read-heavy and joins are too slow

<details><summary>Answer</summary>

**D.** Copying data speeds up reads at the cost of extra write work. Write-heavy workloads (A) suffer more because every copy must be updated.

</details>

**8. In BASE, what does "soft state" mean?**

- A) Data may change over time without new input, as replicas converge
- B) Data is stored only in memory
- C) The schema can change freely
- D) Locks are optional

<details><summary>Answer</summary>

**A.** Replicas keep syncing in the background, so values can shift until they agree. Memory-only storage (B) is unrelated to BASE.

</details>

**9. You need full-text product search with typo tolerance and relevance ranking. What do you add?**

- A) A graph database
- B) More read replicas of your SQL database
- C) A time-series database
- D) A search engine such as Elasticsearch

<details><summary>Answer</summary>

**D.** Inverted indexes and scoring make search engines ideal for this. SQL replicas (B) scale reads but do not give good fuzzy search or ranking.

</details>

**10. You collect billions of sensor readings per day, queried by time window. What fits best?**

- A) A graph database
- B) A time-series database
- C) A document database with one document per sensor
- D) A normalized relational schema with many joins

<details><summary>Answer</summary>

**B.** Time-series databases are optimized for append-heavy timestamped data with retention and rollups. One growing document per sensor (C) hits size limits and slow updates.

</details>

[Back to index](#index)

## 16. Indexes <a id="concepts-16"></a>

### Flashcards

<details><summary><b>1.</b> What does a database index actually store?</summary>

A sorted copy of one or more column values, each paired with a pointer (or the primary key) to the full row. It is a separate structure that the database keeps in sync with the table.

</details>

<details><summary><b>2.</b> What is a full table scan and when is it chosen over an index?</summary>

Reading every row of the table to find matches. The optimizer picks it when no useful index exists or when the query would return a large share of rows anyway.

</details>

<details><summary><b>3.</b> What is index selectivity?</summary>

The ratio of distinct values to total rows. High selectivity (like an email column) makes an index very useful; low selectivity (like a boolean flag) often makes it nearly useless.

</details>

<details><summary><b>4.</b> Why do indexes slow down writes?</summary>

Every insert, update, or delete must also update each affected index. More indexes mean more disk I/O, more locking, and more storage per write.

</details>

<details><summary><b>5.</b> Why is a B-tree usually only 3-4 levels deep even for huge tables?</summary>

Each node is a disk page holding hundreds of keys, so the fan-out is very high. A few levels can therefore address billions of rows, keeping lookups to a handful of page reads.

</details>

<details><summary><b>6.</b> What is a page split in a B-tree?</summary>

When a full page must accept a new key, it is divided into two half-full pages and the parent gets a new pointer. Splits cost extra writes and can cause fragmentation, especially with random keys like UUIDs.

</details>

<details><summary><b>7.</b> What is the difference between a clustered and a non-clustered index?</summary>

A clustered index defines the physical order of the rows, so the table data lives in the index leaves; there can be only one. A non-clustered index is a separate structure pointing back to the rows.

</details>

<details><summary><b>8.</b> What is the leftmost prefix rule for composite indexes?</summary>

An index on (a, b, c) can serve queries filtering on a, or a+b, or a+b+c, but not on b or c alone. The columns are sorted left to right, so you must start from the left.

</details>

<details><summary><b>9.</b> What is a covering index?</summary>

An index that contains every column a query needs, so the database answers from the index alone without visiting the table. This saves a lookup per row.

</details>

<details><summary><b>10.</b> What are partial, bitmap, and full-text indexes good for?</summary>

Partial indexes cover only rows matching a condition (e.g., active orders), saving space. Bitmap indexes suit low-cardinality columns in analytics; full-text (inverted) indexes map words to documents for text search.

</details>

<details><summary><b>11.</b> How does an LSM tree handle writes?</summary>

Writes go to an in-memory memtable (plus a write-ahead log), which is flushed to disk as immutable sorted SSTables. Background compaction merges SSTables and drops old or deleted values.

</details>

<details><summary><b>12.</b> What is the difference between a local and a global secondary index in a sharded database?</summary>

A local index lives on each shard and covers only that shard's data, so queries by that field must scatter-gather across all shards. A global index is partitioned by the indexed value itself, making reads targeted but writes more complex and often asynchronous.

</details>

### Quiz

**1. A query filters on `status = 'active'`, and 95% of rows are active. Why might the optimizer ignore an index on `status`?**

- A) Indexes cannot be used with string columns
- B) Low selectivity means a full scan is cheaper than many random index lookups
- C) The index is always stale for frequent values
- D) Indexes only work on primary keys

<details><summary>Answer</summary>

**B.** When most rows match, jumping between index and table costs more than reading the table sequentially. String columns can be indexed fine, so A is wrong.

</details>

**2. You have an index on (country, city, zip). Which query can use it efficiently?**

- A) `WHERE city = 'Paris'`
- B) `WHERE zip = '75001'`
- C) `WHERE city = 'Paris' AND zip = '75001'`
- D) `WHERE country = 'FR' AND city = 'Paris'`

<details><summary>Answer</summary>

**D.** It starts from the leftmost column, matching the leftmost prefix rule. Option C skips `country`, so the index order does not help.

</details>

**3. Which index type is best for finding all documents containing the word "kafka"?**

- A) Inverted (full-text) index
- B) Hash index
- C) Bitmap index
- D) Clustered B-tree index on document ID

<details><summary>Answer</summary>

**A.** An inverted index maps each word to the documents containing it. A hash index only supports exact whole-value matches, not words inside text.

</details>

**4. Why can a hash index not serve `WHERE price BETWEEN 10 AND 20`?**

- A) Hash indexes do not support numbers
- B) Hash indexes are always stored in memory only
- C) Hashing destroys key order, so ranges cannot be walked
- D) Hash indexes only allow one row per key

<details><summary>Answer</summary>

**C.** Neighbouring values hash to unrelated buckets, so there is no ordered path for a range. Hash indexes handle numbers fine, so A is wrong.

</details>

**5. A write-heavy logging system must ingest millions of events per second. Which storage engine fits best?**

- A) B-tree with many secondary indexes
- B) LSM tree
- C) Bitmap-indexed column store with in-place updates
- D) Heap table with no write-ahead log

<details><summary>Answer</summary>

**B.** LSM trees turn writes into sequential appends and batch flushes, giving high write throughput. B-trees do random in-place page updates, which is slower for heavy writes.

</details>

**6. What does "read amplification" mean for an LSM tree?**

- A) A single read may need to check the memtable and several SSTables
- B) Each read is copied to all replicas
- C) Reads cause pages to split
- D) Reads trigger compaction immediately

<details><summary>Answer</summary>

**A.** A key may live in any level, so a lookup can touch many files (Bloom filters help reduce this). Page splits are a B-tree write concept, not a read cost.

</details>

**7. A query `SELECT email FROM users WHERE user_id = ?` runs on an index on (user_id, email). What makes it fast?**

- A) It is a partial index
- B) It is a bitmap index
- C) It forces a full table scan
- D) It is a covering index, so no table lookup is needed

<details><summary>Answer</summary>

**D.** All needed columns are in the index, so the table is never touched. A partial index is about filtering which rows are indexed, not about covered columns.

</details>

**8. Why do random UUID primary keys often hurt B-tree insert performance?**

- A) UUIDs cannot be compared
- B) UUIDs are too short to be unique
- C) Inserts land in random pages, causing many page splits and poor cache use
- D) UUIDs force the use of hash indexes

<details><summary>Answer</summary>

**C.** Random keys scatter inserts across the tree, splitting pages everywhere. Sequential keys append to the rightmost page instead. UUIDs are comparable, so A is wrong.

</details>

**9. In a sharded user database partitioned by `user_id`, you query by `email` using a local secondary index. What happens?**

- A) The query is sent to every shard and results are merged (scatter-gather)
- B) The query hits exactly one shard
- C) The query fails because local indexes cannot be used
- D) The router hashes the email to find the shard

<details><summary>Answer</summary>

**A.** Each shard only indexes its own rows, so all shards must be asked. Hashing the email (D) would only work with a global index partitioned by email.

</details>

**10. Which index type is best suited for "find restaurants within 2 km of me"?**

- A) Unique index
- B) Hash index
- C) Full-text index
- D) Geospatial index (e.g., R-tree, geohash)

<details><summary>Answer</summary>

**D.** Geospatial indexes group nearby points so proximity queries are efficient. A hash index has no notion of distance or ordering.

</details>

[Back to index](#index)

## 17. Bloom Filters <a id="concepts-17"></a>

### Flashcards

<details><summary><b>1.</b> What is a Bloom filter?</summary>

A compact probabilistic structure that answers "is this item in the set?" with either "definitely not" or "probably yes." It uses a bit array and several hash functions.

</details>

<details><summary><b>2.</b> How do you add an item to a Bloom filter?</summary>

Run the item through k hash functions to get k positions in the bit array and set all those bits to 1.

</details>

<details><summary><b>3.</b> How do you check membership?</summary>

Hash the item with the same k functions and look at those bits. If any bit is 0, the item is definitely absent; if all are 1, it is probably present.

</details>

<details><summary><b>4.</b> Why can a Bloom filter never give a false negative?</summary>

Adding an item always sets its bits to 1 and bits are never cleared. So a real member will always find all its bits set.

</details>

<details><summary><b>5.</b> What causes a false positive?</summary>

Other items may have set all the bits that a new, absent item maps to. The filter then wrongly says "probably present."

</details>

<details><summary><b>6.</b> What do m, n, and k mean when sizing a Bloom filter?</summary>

m is the number of bits, n is the expected number of items, and k is the number of hash functions. The optimal k is about (m/n) × ln 2.

</details>

<details><summary><b>7.</b> How does the false positive rate change as you add more items?</summary>

It rises, because more bits become 1. Past the planned n, the filter fills up and the error rate grows quickly.

</details>

<details><summary><b>8.</b> Why can't a standard Bloom filter delete items?</summary>

A bit may be shared by several items; clearing it could make other members look absent, creating false negatives.

</details>

<details><summary><b>9.</b> What is a counting Bloom filter?</summary>

A variant that stores small counters instead of single bits. Adds increment and deletes decrement, enabling removal at the cost of more memory.

</details>

<details><summary><b>10.</b> What is a scalable Bloom filter?</summary>

A chain of Bloom filters where a new, larger filter is added when the current one fills. It keeps the false positive rate bounded without knowing n in advance.

</details>

<details><summary><b>11.</b> What is a cuckoo filter and why use it?</summary>

A filter that stores short fingerprints in a cuckoo hash table. It supports deletion and often uses less space than a Bloom filter at low error rates.

</details>

<details><summary><b>12.</b> How do LSM-based databases use Bloom filters?</summary>

Each SSTable has a Bloom filter for its keys. Before reading the file from disk, the engine checks the filter and skips files that definitely don't contain the key.

</details>

### Quiz

**1. A Bloom filter returns "probably present" for a key. What is the correct next step?**

- A) Treat the key as present and skip any lookup
- B) Treat the key as absent
- C) Confirm with the real data store, since it may be a false positive
- D) Rebuild the filter

<details><summary>Answer</summary>

**C.** "Probably present" can be wrong, so a real lookup confirms it. Skipping the lookup (A) would accept false positives as truth.

</details>

**2. Which statement about Bloom filters is true?**

- A) They can have false positives but never false negatives
- B) They can have false negatives but never false positives
- C) They have neither false positives nor false negatives
- D) They can have both, depending on the hash functions

<details><summary>Answer</summary>

**A.** Bits are only ever set, so members are never missed. Option B reverses the guarantee.

</details>

**3. You need to remove items regularly from a set-membership filter. Which choice fits?**

- A) Standard Bloom filter
- B) Compressed Bloom filter
- C) A bigger standard Bloom filter
- D) Counting Bloom filter or cuckoo filter

<details><summary>Answer</summary>

**D.** Both support deletion. A bigger standard filter (C) lowers false positives but still cannot remove items safely.

</details>

**4. Adding more hash functions (k) always reduces false positives. True?**

- A) True, more hashes always help
- B) False; beyond the optimum, extra hashes fill the array faster and raise the error rate
- C) True, as long as m is fixed
- D) False; k has no effect on false positives

<details><summary>Answer</summary>

**B.** There is an optimal k for given m and n; too many hashes set too many bits. Option D is wrong because k clearly affects the error rate.

</details>

**5. A web crawler must avoid revisiting billions of URLs with limited memory. Why use a Bloom filter?**

- A) It stores URL-seen state compactly; an occasional false positive just skips one page
- B) It stores the full page content
- C) It guarantees no URL is ever skipped
- D) It sorts URLs for crawling order

<details><summary>Answer</summary>

**A.** It saves huge memory, and missing a rare page is acceptable. Option C is wrong because false positives can cause a new URL to be skipped.

</details>

**6. In an LSM store, what does a Bloom filter per SSTable mainly reduce?**

- A) Write amplification
- B) Compaction frequency
- C) Disk reads for keys that are not in that SSTable
- D) Memtable size

<details><summary>Answer</summary>

**C.** A "definitely not" answer avoids reading the file. It does not change how often compaction happens (B).

</details>

**7. A browser checks URLs against a list of known malicious sites. How is a Bloom filter typically used?**

- A) It blocks every URL the filter says "probably present" without further checks
- B) It quickly clears most safe URLs locally; only "probably present" ones are verified with a server
- C) It replaces the server list entirely
- D) It encrypts the URL before sending

<details><summary>Answer</summary>

**B.** Most URLs get a fast local "definitely not," and only matches need a server check. Blocking directly (A) would wrongly block false positives.

</details>

**8. Your Bloom filter was sized for 1 million items but now holds 10 million. What happens?**

- A) It starts returning false negatives
- B) It automatically resizes
- C) Its memory use grows tenfold
- D) The false positive rate rises sharply, possibly near 100%

<details><summary>Answer</summary>

**D.** Most bits become 1, so nearly everything looks present. False negatives (A) still cannot happen.

</details>

**9. A CDN wants to cache an object only after it is requested a second time ("one-hit wonders" filtering). How can a Bloom filter help?**

- A) Record first requests in the filter; cache only when a request is already "probably present"
- B) Store the object bytes in the filter
- C) Use the filter to evict the least recently used item
- D) Use the filter to compute object checksums

<details><summary>Answer</summary>

**A.** The filter cheaply remembers which objects have been seen once. A Bloom filter cannot hold data or track recency, so B and C are wrong.

</details>

**10. What is the main reason to choose a Bloom filter over a hash set?**

- A) It supports exact answers
- B) It can list all stored items
- C) It uses far less memory for large sets
- D) It supports range queries

<details><summary>Answer</summary>

**C.** It stores only bits, not the items. It cannot give exact answers (A) or list members (B).

</details>

[Back to index](#index)

## 18. Quorum <a id="concepts-18"></a>

### Flashcards

<details><summary><b>1.</b> Why can replicas of the same data disagree?</summary>

Writes reach replicas at different times, and some replicas may be down, slow, or partitioned. Until replication catches up, they hold different versions.

</details>

<details><summary><b>2.</b> What is a quorum?</summary>

The minimum number of nodes that must respond to an operation for it to count as successful. It ensures enough nodes agree before moving on.

</details>

<details><summary><b>3.</b> What is a majority quorum?</summary>

More than half the nodes: floor(N/2) + 1. Any two majorities always share at least one node.

</details>

<details><summary><b>4.</b> Why do clusters usually use an odd number of nodes?</summary>

Adding a node to make an even count raises the quorum size without improving fault tolerance. For example, 3 and 4 nodes both tolerate only one failure.

</details>

<details><summary><b>5.</b> What do N, R, and W mean?</summary>

N is the number of replicas, W is how many must acknowledge a write, and R is how many must answer a read.

</details>

<details><summary><b>6.</b> Why does R + W > N give strong-ish read consistency?</summary>

The read set and write set must overlap in at least one node, so every read sees at least one copy of the latest write.

</details>

<details><summary><b>7.</b> How would you tune R and W for a read-heavy workload?</summary>

Use a small R (e.g., 1) and a large W (e.g., N), keeping R + W > N. Reads are fast and cheap; writes do the extra work.

</details>

<details><summary><b>8.</b> How would you tune R and W for a write-heavy workload?</summary>

Use a small W and a larger R (e.g., W=1, R=N). Writes are fast, and reads pay the cost of checking more replicas.

</details>

<details><summary><b>9.</b> What happens if R + W ≤ N?</summary>

Reads may miss the latest write, giving stale data. It improves latency and availability but only offers eventual consistency.

</details>

<details><summary><b>10.</b> What is a sloppy quorum?</summary>

When some home replicas are unreachable, writes are accepted by other healthy nodes so the system stays available. The quorum is met, but not necessarily on the intended nodes.

</details>

<details><summary><b>11.</b> What is hinted handoff?</summary>

A stand-in node stores a write with a "hint" naming its real owner and forwards it when that owner comes back. It works with sloppy quorums.

</details>

<details><summary><b>12.</b> Does a quorum alone guarantee linearizability?</summary>

No. Concurrent writes, sloppy quorums, and partial failures can still cause anomalies; extra mechanisms like read repair, versioning, or consensus are needed.

</details>

### Quiz

**1. With N = 5 replicas, what is the majority quorum size?**

- A) 2
- B) 4
- C) 5
- D) 3

<details><summary>Answer</summary>

**D.** floor(5/2) + 1 = 3. Requiring 4 (B) works but is more than a majority and tolerates fewer failures.

</details>

**2. N = 3. Which setting guarantees reads overlap the latest write?**

- A) R = 1, W = 1
- B) R = 2, W = 2
- C) R = 1, W = 2
- D) R = 0, W = 3

<details><summary>Answer</summary>

**B.** 2 + 2 = 4 > 3, so read and write sets overlap. Option C gives 3, which is not greater than N.

</details>

**3. Why is going from 3 to 4 nodes often a poor choice?**

- A) Quorum rises from 2 to 3, but the cluster still tolerates only one failure
- B) Four nodes cannot form any quorum
- C) Even clusters cannot replicate data
- D) It halves write throughput

<details><summary>Answer</summary>

**A.** You pay for an extra node without more fault tolerance. Four nodes can form a quorum of 3, so B is wrong.

</details>

**4. A product catalog is read millions of times but updated rarely. N = 3. Best choice?**

- A) R = 3, W = 1
- B) R = 1, W = 1
- C) R = 1, W = 3
- D) R = 2, W = 1

<details><summary>Answer</summary>

**C.** Reads hit one replica quickly while writes touch all three, keeping R + W > N. Option A favors writes, the opposite of what's needed.

</details>

**5. A metrics ingestion service needs very fast writes and can tolerate slower reads. N = 3. Best choice?**

- A) R = 1, W = 3
- B) R = 1, W = 1
- C) R = 2, W = 3
- D) R = 3, W = 1

<details><summary>Answer</summary>

**D.** W = 1 makes writes fast, and R = 3 keeps reads overlapping writes. Option B is fast both ways but can return stale data.

</details>

**6. During a network partition, a Dynamo-style store writes to a substitute node and later forwards the data. What is this?**

- A) Sloppy quorum with hinted handoff
- B) Two-phase commit
- C) Leader election
- D) Read repair

<details><summary>Answer</summary>

**A.** The substitute holds a hint and hands off the write when the owner recovers. Read repair (D) fixes stale replicas during reads, not during writes.

</details>

**7. What is the main risk of a sloppy quorum?**

- A) Writes are always rejected during failures
- B) A strict-quorum read may not see writes held on substitute nodes
- C) It requires an odd number of nodes
- D) It disables replication

<details><summary>Answer</summary>

**B.** Writes sit outside the home replicas, so R + W > N overlap no longer holds. Sloppy quorums actually accept writes during failures, so A is wrong.

</details>

**8. With N = 5, W = 3, how many node failures can writes tolerate?**

- A) 0
- B) 1
- C) 2
- D) 3

<details><summary>Answer</summary>

**C.** With 2 nodes down, 3 remain to acknowledge. With 3 down (D), only 2 nodes are left, which is below W.

</details>

**9. Interviewer: "Why not just set W = N for maximum safety?"**

- A) W = N makes reads impossible
- B) W = N breaks R + W > N
- C) W = N removes the need for replication
- D) Any single slow or failed node blocks all writes, hurting availability and latency

<details><summary>Answer</summary>

**D.** Every replica must respond, so one bad node stalls writes. It doesn't break the overlap rule (B); it actually satisfies it easily.

</details>

**10. Two clients read with R = 2 from N = 3 and get different versions. How does the system choose?**

- A) It picks a random value
- B) It uses version numbers or timestamps to pick the newest, and may repair stale replicas
- C) It always returns the value from the first node
- D) It returns an error every time

<details><summary>Answer</summary>

**B.** Versioning resolves which copy is newest, and read repair updates lagging nodes. Picking the first response (C) could return stale data.

</details>

[Back to index](#index)

## 19. Leader & Follower and Heartbeat <a id="concepts-19"></a>

### Flashcards

<details><summary><b>1.</b> What is the leader's job in leader-follower replication?</summary>

It accepts all writes, decides their order, and sends the changes to followers. This gives a single source of truth for write ordering.

</details>

<details><summary><b>2.</b> How do followers stay up to date?</summary>

They receive the leader's replication log (or change stream) and apply entries in the same order. They may also serve reads, possibly slightly stale.

</details>

<details><summary><b>3.</b> What is the difference between synchronous and asynchronous replication to followers?</summary>

Synchronous waits for followers to confirm before acknowledging the client, which is safer but slower. Asynchronous acknowledges right away, which is faster but can lose recent writes if the leader dies.

</details>

<details><summary><b>4.</b> What is failover?</summary>

Detecting that the leader is dead, promoting a follower to be the new leader, and redirecting clients and other followers to it.

</details>

<details><summary><b>5.</b> How is a new leader usually elected?</summary>

Nodes vote, often using a consensus protocol like Raft, and a candidate needs a majority. The most up-to-date follower is usually preferred.

</details>

<details><summary><b>6.</b> What is split-brain?</summary>

Two nodes both believe they are the leader and accept writes, causing conflicting data. It usually happens after a network partition or a false failure detection.

</details>

<details><summary><b>7.</b> What is a fencing token (or epoch)?</summary>

A number that increases with each new leader term. Storage and followers reject requests carrying an older number, so a stale leader cannot do damage.

</details>

<details><summary><b>8.</b> What are the main strengths and limits of a single leader?</summary>

Strengths: simple write ordering and easy consistency. Limits: write throughput is capped by one node, and failover adds complexity and brief downtime.

</details>

<details><summary><b>9.</b> What is a heartbeat?</summary>

A small periodic "I'm alive" message between nodes. If heartbeats stop arriving for long enough, the sender is suspected to have failed.

</details>

<details><summary><b>10.</b> How do you choose heartbeat interval and timeout?</summary>

Short values detect failures quickly but cause more false alarms and traffic; long values are stable but slow to react. The timeout is usually several intervals long.

</details>

<details><summary><b>11.</b> Why is one missed heartbeat not proof of failure?</summary>

The message may be delayed by network congestion, a GC pause, or a busy CPU. The node may be perfectly healthy, so waiting for several misses avoids false suspicion.

</details>

<details><summary><b>12.</b> What is a phi-accrual failure detector?</summary>

Instead of a yes/no timeout, it computes a suspicion level from the history of heartbeat arrival times. The application picks a threshold, adapting to normal network jitter.

</details>

### Quiz

**1. Which problem does a fencing token prevent?**

- A) A stale leader that wakes up after a pause and writes old data
- B) Slow follower replication
- C) Network packet loss
- D) Disk corruption

<details><summary>Answer</summary>

**A.** Its lower token is rejected, so it cannot overwrite newer data. Slow replication (B) is a lag issue, not a stale-leader issue.

</details>

**2. A leader uses asynchronous replication and crashes. What can happen after failover?**

- A) Nothing; async replication never loses data
- B) Followers refuse to become leader
- C) Writes acknowledged by the old leader but not yet replicated may be lost
- D) All followers must be rebuilt from scratch

<details><summary>Answer</summary>

**C.** The new leader may not have the latest writes. Option A is wrong; that durability gap is the trade-off of async replication.

</details>

**3. Why do elections typically require a majority vote?**

- A) To make elections faster
- B) Two majorities always overlap, so only one leader can win per term
- C) Because followers cannot vote
- D) To avoid using heartbeats

<details><summary>Answer</summary>

**B.** Overlap stops two candidates from both winning, preventing split-brain. Majority voting is about safety, not speed (A).

</details>

**4. A cluster of 5 is partitioned into groups of 3 and 2. With majority elections, what happens?**

- A) Both sides elect a leader
- B) Neither side can elect a leader
- C) Only the 2-node side elects a leader
- D) Only the 3-node side can elect a leader and accept writes

<details><summary>Answer</summary>

**D.** Only 3 out of 5 is a majority. Allowing both sides (A) is exactly the split-brain majority voting prevents.

</details>

**5. A node has a 2-second GC pause and misses one heartbeat. A good failure detector should:**

- A) Wait for more evidence before declaring it dead
- B) Immediately trigger failover
- C) Permanently remove it from the cluster
- D) Restart the whole cluster

<details><summary>Answer</summary>

**A.** A single miss is weak evidence; quick failover would cause needless churn. Immediate failover (B) risks false suspicion and split-brain.

</details>

**6. Your heartbeat timeout is very short (e.g., 100 ms) on a busy network. What is the likely effect?**

- A) Slower failure detection
- B) Frequent false failure detections and unnecessary failovers
- C) Lower network traffic
- D) Guaranteed zero split-brain

<details><summary>Answer</summary>

**B.** Normal delays look like failures. Short timeouts actually speed up detection, so A is wrong.

</details>

**7. How does gossip-based failure detection work?**

- A) A central server pings every node
- B) Only the leader sends heartbeats
- C) Nodes write heartbeats to a shared disk
- D) Nodes periodically exchange membership and heartbeat info with random peers, spreading it through the cluster

<details><summary>Answer</summary>

**D.** Information spreads like a rumor, avoiding a single point of failure. A central pinger (A) is the opposite design.

</details>

**8. A team wants to scale write throughput beyond one machine. Leader-follower's main limitation here is:**

- A) Followers cannot serve reads
- B) It does not support replication
- C) All writes go through a single leader, capping write capacity
- D) It needs an even number of nodes

<details><summary>Answer</summary>

**C.** One leader handles every write. Followers usually can serve reads (A), which is how read scaling works.

</details>

**9. After failover, the old leader comes back still thinking it is leader. What should happen?**

- A) It sees a higher epoch/term, steps down, and becomes a follower
- B) It keeps accepting writes alongside the new leader
- C) It deletes the new leader's data
- D) The cluster shuts down

<details><summary>Answer</summary>

**A.** Seeing a newer term tells it that it has been replaced. Continuing to write (B) is split-brain.

</details>

**10. Why does a phi-accrual detector work better than a fixed timeout on variable networks?**

- A) It never produces false suspicion
- B) It removes the need for heartbeats
- C) It adapts its suspicion to the observed heartbeat timing history
- D) It uses checksums to verify heartbeats

<details><summary>Answer</summary>

**C.** It learns what "normal" delay looks like and adjusts. It still relies on heartbeats (B) and can still be wrong (A), just less often.

</details>

[Back to index](#index)

## 20. Checksums <a id="concepts-20"></a>

### Flashcards

<details><summary><b>1.</b> What is a checksum?</summary>

A small value computed from a block of data. If the data changes, the checksum almost certainly changes too, revealing corruption.

</details>

<details><summary><b>2.</b> How is a checksum used to verify data?</summary>

The sender or writer computes it and stores or sends it with the data. The receiver or reader recomputes it and compares; a mismatch means the data is corrupted.

</details>

<details><summary><b>3.</b> What is a bit flip?</summary>

A single bit changing from 0 to 1 or vice versa, caused by things like faulty memory, cosmic rays, or bad disks. Checksums detect such silent changes.

</details>

<details><summary><b>4.</b> How are checksums used in network transfer?</summary>

Protocols like TCP and Ethernet attach checksums to packets. Corrupted packets are dropped and retransmitted.

</details>

<details><summary><b>5.</b> How do storage systems use checksums?</summary>

They store a checksum per block and verify it on read. On mismatch, they read a good copy from another replica and repair the bad one.

</details>

<details><summary><b>6.</b> What is a Merkle tree?</summary>

A tree where each leaf is a hash of a data block and each parent is a hash of its children. Comparing root hashes shows whether two datasets match.

</details>

<details><summary><b>7.</b> How do Merkle trees help replicas sync?</summary>

Replicas compare hashes top-down and only descend into branches that differ. This finds mismatched data without sending the whole dataset.

</details>

<details><summary><b>8.</b> Why do download sites publish a SHA-256 hash?</summary>

So users can hash the downloaded file and confirm it matches. It detects corruption or a swapped file, if the hash comes from a trusted source.

</details>

<details><summary><b>9.</b> What is CRC good for?</summary>

CRC (cyclic redundancy check) is very fast and great at catching accidental errors like burst bit flips. It is not secure against deliberate tampering.

</details>

<details><summary><b>10.</b> Why is a simple checksum not tamper-proof?</summary>

An attacker who changes the data can simply recompute the checksum. Simple checksums protect against accidents, not attackers.

</details>

<details><summary><b>11.</b> What is a MAC and how is it different from a hash?</summary>

A message authentication code (e.g., HMAC) mixes a secret key into the hash. Without the key, an attacker cannot produce a valid code for altered data.

</details>

<details><summary><b>12.</b> Can a checksum fix corrupted data?</summary>

No, it only detects corruption. Fixing needs a good copy (replica, retransmission) or error-correcting codes.

</details>

### Quiz

**1. What does a checksum mismatch tell you?**

- A) Exactly which bit flipped
- B) The data has changed or been corrupted
- C) The data is encrypted
- D) The data was sent by the right sender

<details><summary>Answer</summary>

**B.** It signals that something changed, not where. Locating bits (A) requires error-correcting codes.

</details>

**2. You need very fast detection of accidental disk block corruption. Best choice?**

- A) RSA signature
- B) HMAC with a rotating key
- C) bcrypt
- D) CRC32

<details><summary>Answer</summary>

**D.** CRC is cheap and catches common accidental errors well. HMAC (B) adds key management for a threat (attackers) that isn't the concern here.

</details>

**3. An attacker alters a file and replaces its published CRC with a new one. Why does verification still pass?**

- A) CRC cannot detect any changes
- B) The file was encrypted
- C) CRC has no secret, so anyone can compute a matching value
- D) CRC is only for network packets

<details><summary>Answer</summary>

**C.** Without a secret or trusted reference, the checksum proves nothing about intent. CRC does detect accidental changes, so A is wrong.

</details>

**4. Two replicas each hold 1 TB. How can they find differing data cheaply?**

- A) Compare Merkle tree hashes and drill into mismatched branches
- B) Send the full 1 TB both ways
- C) Compare file sizes only
- D) Compare last-modified timestamps only

<details><summary>Answer</summary>

**A.** Only differing subtrees are explored, minimizing transfer. File sizes (C) can match even when content differs.

</details>

**5. A storage node reads a block whose checksum fails. What should a distributed store do?**

- A) Return the data anyway
- B) Fetch the block from a healthy replica, return it, and repair the bad copy
- C) Delete the whole file
- D) Recompute and overwrite the stored checksum

<details><summary>Answer</summary>

**B.** Replicas provide a good copy for both the client and the repair. Overwriting the checksum (D) would hide the corruption.

</details>

**6. Which is the best way to verify a downloaded installer was not maliciously replaced?**

- A) Compare file size
- B) Check a CRC32 on the same mirror
- C) Check a hash printed in the file name
- D) Verify a digital signature or a SHA-256 hash obtained from a trusted source

<details><summary>Answer</summary>

**D.** Trust comes from the source of the hash or signature. A CRC on the same mirror (B) can be swapped by the same attacker.

</details>

**7. Why does TCP's checksum not remove the need for application-level checksums in storage systems?**

- A) TCP only protects data in transit; corruption can still happen in memory or on disk
- B) TCP has no checksum
- C) TCP checksums are cryptographic
- D) TCP checksums fix errors automatically

<details><summary>Answer</summary>

**A.** End-to-end checks cover the whole path, including disks and RAM. TCP's checksum is weak and non-cryptographic, so C is wrong.

</details>

**8. In a Merkle tree, what does a matching root hash between two replicas mean?**

- A) Only the first block matches
- B) The replicas use the same disk
- C) The data is almost certainly identical
- D) The data is encrypted the same way

<details><summary>Answer</summary>

**C.** The root covers all blocks, so equal roots mean equal data with very high probability. It covers everything, not just one block (A).

</details>

**9. What is the main benefit of using HMAC instead of a plain SHA-256 hash for messages between services?**

- A) HMAC is faster than any CRC
- B) Only holders of the secret key can create a valid tag, so tampering is detected
- C) HMAC compresses the message
- D) HMAC can repair corrupted messages

<details><summary>Answer</summary>

**B.** The secret key prevents attackers from recomputing a valid tag. A plain hash can be recomputed by anyone; HMAC does not repair data (D).

</details>

**10. Interviewer: "Checksums detect corruption. How would you also recover from it?"**

- A) Use a longer checksum
- B) Recompute the checksum until it matches
- C) Switch from CRC to SHA-256
- D) Keep replicas or use error-correcting codes so a good copy can be rebuilt

<details><summary>Answer</summary>

**D.** Detection needs a recovery source such as replicas or erasure/ECC codes. A stronger checksum (C) detects better but still cannot restore data.

</details>

[Back to index](#index)

## 21. Distributed Messaging <a id="concepts-21"></a>

### Flashcards

<details><summary><b>1.</b> Why put a message broker between two services?</summary>

It decouples them in time and load: the producer can keep sending even if the consumer is slow or down, and each side can scale on its own. The broker stores messages until they are handled.

</details>

<details><summary><b>2.</b> What is the difference between a queue and pub-sub?</summary>

In a queue, each message goes to exactly one of the competing consumers. In pub-sub, every subscriber gets its own copy of each message.

</details>

<details><summary><b>3.</b> What are a Kafka topic and a partition?</summary>

A topic is a named stream of records. It is split into partitions, which are ordered, append-only logs that can live on different brokers so the topic scales out.

</details>

<details><summary><b>4.</b> What is an offset in Kafka?</summary>

An offset is the position number of a record inside a partition. Consumers commit offsets to remember how far they have read, so they can resume after a restart.

</details>

<details><summary><b>5.</b> How do consumer groups work in Kafka?</summary>

Each partition is read by only one consumer in a group, so the group shares the work. Different groups each read the full topic independently.

</details>

<details><summary><b>6.</b> What does Kafka guarantee about ordering?</summary>

Order is guaranteed only within a single partition, not across the whole topic. Use the same key (e.g., orderId) to send related messages to the same partition.

</details>

<details><summary><b>7.</b> What is the ISR in Kafka replication?</summary>

The In-Sync Replicas are the followers that are fully caught up with the partition leader. With acks=all, a write is confirmed only when all ISR members have it, so a new leader can be chosen from the ISR without data loss.

</details>

<details><summary><b>8.</b> How does Kafka retention differ from a classic queue?</summary>

Kafka keeps records for a set time or size even after they are read, so consumers can replay. A classic queue usually deletes a message once it is acknowledged.

</details>

<details><summary><b>9.</b> What is KRaft?</summary>

KRaft is Kafka's built-in Raft-based controller for cluster metadata. It replaces the external ZooKeeper dependency, which makes running Kafka simpler.

</details>

<details><summary><b>10.</b> What is a dead letter queue?</summary>

A separate queue where messages go after they fail processing too many times. It stops one bad message from blocking the main flow and lets people inspect it later.

</details>

<details><summary><b>11.</b> What are at-most-once, at-least-once, and exactly-once delivery?</summary>

At-most-once may lose messages but never repeats them. At-least-once never loses but may repeat. Exactly-once means each message has an effect once, usually built from at-least-once plus deduplication or transactions.

</details>

<details><summary><b>12.</b> What makes a consumer idempotent?</summary>

Handling the same message twice gives the same result as handling it once. A common way is to store processed message IDs or use upserts keyed by a business ID.

</details>

### Quiz

**1. An order service must notify email, analytics, and billing about each new order. Which pattern fits best?**

- A) Point-to-point queue
- B) Pub-sub / fan-out
- C) Request-reply
- D) Polling a shared database

<details><summary>Answer</summary>

**B.** Pub-sub gives every interested service its own copy. A point-to-point queue would deliver each order to only one of them.

</details>

**2. A Kafka topic has 6 partitions. A consumer group has 8 consumers. What happens?**

- A) All 8 consumers share each partition
- B) Kafka creates 2 extra partitions automatically
- C) 6 consumers get one partition each and 2 sit idle
- D) The group fails to start

<details><summary>Answer</summary>

**C.** Within a group, one partition goes to at most one consumer, so extra consumers stay idle. Kafka does not add partitions on its own.

</details>

**3. You need all events for one customer processed in order. What do you do in Kafka?**

- A) Use the customer ID as the message key
- B) Use a single consumer group per customer
- C) Turn on compression
- D) Set a long retention time

<details><summary>Answer</summary>

**A.** The same key always maps to the same partition, and order is kept within a partition. Extra consumer groups do not change ordering.

</details>

**4. Which system is best known for replayable, high-throughput event logs?**

- A) RabbitMQ
- B) Amazon SQS
- C) ActiveMQ
- D) Apache Kafka

<details><summary>Answer</summary>

**D.** Kafka keeps a durable log that consumers can re-read by offset. RabbitMQ is a strong broker for routing but usually removes messages after acknowledgement.

</details>

**5. Your consumer sometimes gets the same payment message twice. What is the best fix?**

- A) Switch to at-most-once delivery
- B) Add more partitions
- C) Make the consumer idempotent using a payment ID
- D) Remove the dead letter queue

<details><summary>Answer</summary>

**C.** Duplicates are normal under at-least-once, so deduplicate by a unique ID. At-most-once would stop duplicates but could lose payments.

</details>

**6. What is the main job of a dead letter queue?**

- A) Hold messages that repeatedly fail processing
- B) Speed up delivery of urgent messages
- C) Store consumer offsets
- D) Replicate data across regions

<details><summary>Answer</summary>

**A.** It parks poison messages so the main queue keeps moving. It is not a priority lane.

</details>

**7. Which choice best increases Kafka producer throughput?**

- A) Send each record in its own request
- B) Disable replication
- C) Use one partition only
- D) Batch records and enable compression

<details><summary>Answer</summary>

**D.** Batching and compression cut network calls and bytes. Disabling replication may look faster but risks data loss and does not fix the per-request overhead.

</details>

**8. A team wants a fully managed, simple queue on AWS with no servers to run. Which fits?**

- A) Self-hosted Kafka
- B) Amazon SQS
- C) ActiveMQ on EC2
- D) ZooKeeper

<details><summary>Answer</summary>

**B.** SQS is a managed queue with little to operate. Self-hosted Kafka is powerful but needs cluster operations.

</details>

**9. A Kafka producer uses acks=all. When is the write confirmed?**

- A) When all in-sync replicas have stored it
- B) As soon as the leader receives it
- C) When a consumer reads it
- D) When retention expires

<details><summary>Answer</summary>

**A.** acks=all waits for the full ISR, giving the strongest durability. acks=1 is the leader-only option.

</details>

**10. In an interview, why might you choose RabbitMQ over Kafka?**

- A) You need to replay months of history
- B) You need millions of events per second in a log
- C) You need flexible routing rules and per-message acknowledgement for task queues
- D) You need ordering across the entire topic

<details><summary>Answer</summary>

**C.** RabbitMQ shines at exchange-based routing and work queues. Long replay and huge log throughput point to Kafka instead.

</details>

[Back to index](#index)

## 22. Distributed File Systems <a id="concepts-22"></a>

### Flashcards

<details><summary><b>1.</b> What is a distributed file system?</summary>

A file system that spreads files across many machines but shows users one shared namespace, like a single big disk.

</details>

<details><summary><b>2.</b> What are common uses of a distributed file system?</summary>

Big data processing (for example, Hadoop jobs), storing logs and backups, media storage, and sharing data between many compute nodes.

</details>

<details><summary><b>3.</b> What are the main challenges of a distributed file system?</summary>

Handling machine and disk failures, keeping metadata consistent, balancing data across nodes, and keeping reads and writes fast over the network.

</details>

<details><summary><b>4.</b> Why separate the metadata server from data nodes?</summary>

Metadata (names, folders, block locations) is small and needs strong consistency, while file data is huge and needs raw throughput. Splitting them lets each part scale and be tuned for its job.

</details>

<details><summary><b>5.</b> What does the HDFS NameNode do?</summary>

It holds the namespace and the map of which blocks make up each file and where they live. It does not carry the file data itself.

</details>

<details><summary><b>6.</b> What does an HDFS DataNode do?</summary>

It stores the actual blocks on local disk, serves reads and writes, and sends heartbeats and block reports to the NameNode.

</details>

<details><summary><b>7.</b> Describe the read path in HDFS.</summary>

The client asks the NameNode for block locations, then reads the blocks directly from the nearest DataNodes. Data does not flow through the NameNode.

</details>

<details><summary><b>8.</b> Describe the write path in HDFS.</summary>

The client gets target DataNodes from the NameNode and streams the block through a pipeline of replicas. Each node forwards data to the next and acknowledgements flow back.

</details>

<details><summary><b>9.</b> Why are files split into large blocks (e.g., 128 MB)?</summary>

Large blocks reduce the amount of metadata and the number of seeks, and they let a file be spread over many machines for parallel processing.

</details>

<details><summary><b>10.</b> Why replicate blocks (often 3 copies)?</summary>

Copies on different machines and racks keep data safe and readable when a disk, node, or rack fails. They also give more places to read from.

</details>

<details><summary><b>11.</b> What is the "small files problem"?</summary>

Each file uses metadata memory on the metadata server, so millions of tiny files can overload it even if total data is small.

</details>

<details><summary><b>12.</b> What consistency model does HDFS use?</summary>

It uses a write-once, read-many model with a single writer per file. This avoids complex concurrent-write conflicts.

</details>

### Quiz

**1. In HDFS, where does file data flow during a read?**

- A) Through the NameNode to the client
- B) Directly from DataNodes to the client
- C) Through a load balancer only
- D) From the secondary NameNode

<details><summary>Answer</summary>

**B.** The NameNode only gives block locations; the client then reads straight from DataNodes. Routing data through the NameNode would make it a bottleneck.

</details>

**2. What is the main risk of a single metadata server?**

- A) It stores too much file data
- B) It makes replication impossible
- C) It is a single point of failure and a scaling limit
- D) It slows down network switches

<details><summary>Answer</summary>

**C.** If it fails, the namespace is unreachable, and its memory caps the number of files. That is why HA standby NameNodes and federation exist.

</details>

**3. A DataNode stops sending heartbeats. What does the system do?**

- A) Marks it dead and re-replicates its blocks elsewhere
- B) Deletes all files that had blocks on it
- C) Waits forever for it to return
- D) Promotes it to NameNode

<details><summary>Answer</summary>

**A.** The metadata server notices the missing heartbeats and restores the replication factor using other copies. No data is deleted.

</details>

**4. Why does a distributed file system prefer large block sizes?**

- A) To make small files faster
- B) To avoid replication
- C) To encrypt data more easily
- D) To keep metadata small and favor large sequential reads

<details><summary>Answer</summary>

**D.** Fewer, larger blocks mean less metadata and better throughput. They do not help small files, which are a known weak spot.

</details>

**5. Rack-aware replica placement mainly protects against what?**

- A) Slow clients
- B) Loss of a whole rack, such as a switch or power failure
- C) Bad SQL queries
- D) Too many small files

<details><summary>Answer</summary>

**B.** Spreading copies across racks keeps data available if one rack goes down. It does nothing about the small-files problem.

</details>

**6. A team stores 500 million 2 KB files in HDFS and the NameNode runs out of memory. Best fix?**

- A) Add more DataNodes
- B) Lower the replication factor to 1
- C) Pack small files into larger container files
- D) Increase the block size to 1 GB

<details><summary>Answer</summary>

**C.** Combining files cuts metadata entries. More DataNodes add disk, not NameNode memory.

</details>

**7. Which statement about HDFS writes is true?**

- A) Many clients can write to the same file at once
- B) Files are typically written once and then only read or appended
- C) Writes go only to the NameNode disk
- D) Each write is copied to every DataNode

<details><summary>Answer</summary>

**B.** HDFS uses a single-writer, write-once model to keep consistency simple. It does not support random concurrent writers.

</details>

**8. How is a block written to its replicas in HDFS?**

- A) The client sends it separately to each replica in parallel
- B) The NameNode copies it after the write
- C) Through a pipeline where each DataNode forwards to the next
- D) It is written to one node and replicated nightly

<details><summary>Answer</summary>

**C.** The pipeline spreads network load and confirms once replicas have it. Nightly copying would leave data at risk.

</details>

**9. What does "one namespace" mean in a distributed file system?**

- A) Clients see a single directory tree no matter which machine holds the data
- B) Only one user can log in at a time
- C) All files must have unique sizes
- D) Each node has its own separate folder tree

<details><summary>Answer</summary>

**A.** The system hides physical placement behind one tree. Separate per-node trees is exactly what it avoids.

</details>

**10. In an interview, how would you scale metadata beyond one NameNode?**

- A) Store metadata on clients
- B) Remove metadata entirely
- C) Use bigger blocks only
- D) Partition the namespace across several metadata servers (federation)

<details><summary>Answer</summary>

**D.** Federation splits the namespace so each server handles part of it. Bigger blocks help a little but do not remove the single-server limit.

</details>

[Back to index](#index)

## 23. Security <a id="concepts-23"></a>

### Flashcards

<details><summary><b>1.</b> What is the difference between security and privacy?</summary>

Security protects systems and data from unauthorized access or damage. Privacy is about how personal data is collected, used, and shared, and whether users have control over it.

</details>

<details><summary><b>2.</b> What are the three authentication factor types?</summary>

Something you know (password), something you have (phone, hardware key), and something you are (fingerprint, face).

</details>

<details><summary><b>3.</b> What happens in a typical login flow?</summary>

The user sends credentials over TLS, the server checks them against a stored salted hash, and on success issues a session ID or token used for later requests.

</details>

<details><summary><b>4.</b> What is SSO?</summary>

Single Sign-On lets a user log in once with an identity provider and then access many apps without logging in again. It uses protocols like SAML or OpenID Connect.

</details>

<details><summary><b>5.</b> What is the difference between authentication and authorization?</summary>

Authentication proves who you are. Authorization decides what you are allowed to do. AuthN comes first, then authZ.

</details>

<details><summary><b>6.</b> What is RBAC?</summary>

Role-Based Access Control gives permissions to roles (like admin or editor) and assigns roles to users. It is simple to manage when access follows job roles.

</details>

<details><summary><b>7.</b> What is ABAC?</summary>

Attribute-Based Access Control decides using attributes of the user, resource, action, and context (like department, owner, time). It is more flexible but harder to reason about than RBAC.

</details>

<details><summary><b>8.</b> How is OAuth 2.0 different from JWT?</summary>

OAuth 2.0 is a protocol for delegated authorization (how to get an access token). JWT is a token format. OAuth can use JWTs as its tokens, but they are not the same thing.

</details>

<details><summary><b>9.</b> Why is revoking a JWT hard?</summary>

A JWT is self-contained and checked by signature, so servers accept it until it expires. Fixes include short expiry with refresh tokens, or a deny-list checked on each request.

</details>

<details><summary><b>10.</b> What is symmetric vs asymmetric encryption?</summary>

Symmetric uses one shared key and is fast (e.g., AES). Asymmetric uses a public/private key pair and is slower, so it is used for key exchange and signatures (e.g., RSA, ECC).

</details>

<details><summary><b>11.</b> What is encryption at rest vs in transit?</summary>

At rest protects stored data on disks and backups. In transit protects data moving over the network, usually with TLS.

</details>

<details><summary><b>12.</b> What are the three main types of DDoS attack?</summary>

Volumetric (flood bandwidth), protocol (exhaust server or network state, like SYN floods), and application-layer (many costly requests like HTTP floods).

</details>

### Quiz

**1. A user logs in with a password and then enters a code from a phone app. What is this?**

- A) Single Sign-On
- B) RBAC
- C) Multi-factor authentication
- D) Certificate pinning

<details><summary>Answer</summary>

**C.** It combines something you know with something you have. SSO is about logging in once for many apps, not about multiple factors.

</details>

**2. A "Delete invoice" button should work only for users who own the invoice and are in the finance department. Which model fits best?**

- A) ABAC
- B) RBAC only
- C) Basic authentication
- D) Symmetric encryption

<details><summary>Answer</summary>

**A.** The rule depends on attributes like owner and department. Pure RBAC would need many special roles to express this.

</details>

**3. Which statement about OAuth 2.0 and JWT is correct?**

- A) They are two names for the same thing
- B) JWT is a protocol and OAuth is a token format
- C) OAuth replaces the need for HTTPS
- D) OAuth is a protocol; JWT is a token format it may use

<details><summary>Answer</summary>

**D.** OAuth defines flows to obtain tokens; JWT defines how a token is structured and signed. Option B swaps them.

</details>

**4. An employee is fired, but their JWT is valid for 24 more hours. What is the best design fix?**

- A) Make tokens never expire
- B) Use short-lived access tokens plus revocable refresh tokens
- C) Store the password in the token
- D) Remove the signature to make tokens smaller

<details><summary>Answer</summary>

**B.** Short expiry limits the damage and refresh tokens can be revoked centrally. Longer lifetimes make the problem worse.

</details>

**5. Why do systems use asymmetric encryption to exchange a symmetric key?**

- A) Asymmetric encryption is faster for bulk data
- B) Symmetric keys cannot encrypt data
- C) Asymmetric solves safe key sharing; symmetric is fast for bulk data
- D) It removes the need for certificates

<details><summary>Answer</summary>

**C.** This hybrid approach (used by TLS) gets the best of both. Asymmetric is slower, so option A is wrong.

</details>

**6. What does a JWT signature guarantee?**

- A) The token contents were not changed and came from the key holder
- B) The token contents are secret
- C) The token can be revoked at any time
- D) The user used MFA

<details><summary>Answer</summary>

**A.** A signature gives integrity and authenticity. A standard signed JWT is only encoded, not encrypted, so anyone can read its payload.

</details>

**7. A site is hit by a flood of expensive search requests that look like normal users. What type of DDoS is this?**

- A) Volumetric
- B) Protocol
- C) Physical
- D) Application-layer

<details><summary>Answer</summary>

**D.** It targets app logic with valid-looking HTTP requests. Volumetric attacks just fill bandwidth with raw traffic.

</details>

**8. Which is a good way to manage encryption keys?**

- A) Hard-code them in source code
- B) Store them in a KMS or HSM with rotation and access control
- C) Email them to the team
- D) Put them in the same database as the encrypted data

<details><summary>Answer</summary>

**B.** A key management service controls, audits, and rotates keys. Keeping keys next to the data defeats the point of encryption.

</details>

**9. Which mix best mitigates a large DDoS attack?**

- A) CDN/anycast absorption, rate limiting, and a WAF
- B) A bigger single server
- C) Turning off TLS
- D) Removing authentication

<details><summary>Answer</summary>

**A.** Spreading traffic and filtering bad requests at the edge is the standard defense. One bigger server is still easy to overwhelm.

</details>

**10. A request reaches an API with a valid token, but the user tries to read another user's data. Which check should stop it?**

- A) Authentication
- B) TLS handshake
- C) Authorization
- D) Password hashing

<details><summary>Answer</summary>

**C.** The user is already known; the question is whether they may access this resource. Authentication alone only proves identity.

</details>

[Back to index](#index)

## 24. Architecture Trade-offs <a id="concepts-24"></a>

### Flashcards

<details><summary><b>1.</b> What is batch vs stream processing?</summary>

Batch processes a large, bounded set of data at intervals (e.g., nightly). Stream processes events continuously as they arrive, giving low latency.

</details>

<details><summary><b>2.</b> When is batch processing the better choice?</summary>

When results can wait, data is large, and cost or simplicity matters more than speed, such as daily reports or billing runs.

</details>

<details><summary><b>3.</b> How do XML and JSON compare?</summary>

JSON is lighter, easier to read, and native to JavaScript, so it dominates web APIs. XML is more verbose but supports namespaces, attributes, and strong schema validation, so it remains in enterprise and legacy systems.

</details>

<details><summary><b>4.</b> What is synchronous vs asynchronous communication?</summary>

Synchronous: the caller waits for the response (e.g., REST call). Asynchronous: the caller sends a message and continues; the result comes later or not at all.

</details>

<details><summary><b>5.</b> What is the main downside of long synchronous call chains?</summary>

Latency adds up and one slow or failed service can make the whole chain fail. This tight coupling reduces availability.

</details>

<details><summary><b>6.</b> What is push vs pull for notifications?</summary>

Push: the server sends updates as they happen (WebSockets, push notifications). Pull: the client asks the server on a schedule. Push is faster; pull is simpler.

</details>

<details><summary><b>7.</b> What is microservices vs serverless?</summary>

Microservices are small, long-running services you deploy and scale yourself. Serverless runs functions on demand, scales to zero, and is billed per use, but has cold starts and run-time limits.

</details>

<details><summary><b>8.</b> When is serverless a good fit?</summary>

For spiky or low, unpredictable traffic and short event-driven tasks, like image resizing on upload. It is less suited to steady high load or long-running jobs.

</details>

<details><summary><b>9.</b> What is a message queue vs a service bus?</summary>

A message queue moves messages between producers and consumers. A service bus adds more features on top, like routing, transformation, topics, transactions, and protocol bridging for enterprise integration.

</details>

<details><summary><b>10.</b> What is stateful vs stateless architecture?</summary>

A stateless service keeps no client data between requests, so any instance can serve any request. A stateful service keeps session data in memory, which needs sticky sessions or state replication.

</details>

<details><summary><b>11.</b> Why are stateless services easier to scale?</summary>

You can add or remove instances freely behind a load balancer, since state lives in a shared store like a database or cache.

</details>

<details><summary><b>12.</b> What is event-driven vs polling?</summary>

Event-driven reacts when something happens and a notification is sent. Polling checks repeatedly for changes, which wastes work when nothing changes and adds delay.

</details>

### Quiz

**1. A fraud system must flag suspicious card payments within a second. Which approach fits?**

- A) Nightly batch job
- B) Stream processing
- C) Weekly report
- D) Manual review

<details><summary>Answer</summary>

**B.** Stream processing handles each event as it arrives. Batch would only find fraud hours later.

</details>

**2. Why do most new public web APIs use JSON instead of XML?**

- A) JSON supports namespaces better
- B) XML cannot be sent over HTTP
- C) JSON has stronger schema validation built in
- D) JSON is smaller and simpler to parse in web clients

<details><summary>Answer</summary>

**D.** JSON is compact and maps directly to common data structures. XML, not JSON, is the one with richer built-in schema and namespace support.

</details>

**3. A checkout service calls five services in a row synchronously. What is the biggest risk?**

- A) Too little latency
- B) Messages arrive out of order
- C) One slow or down service fails the whole checkout
- D) Data is stored twice

<details><summary>Answer</summary>

**C.** Sync chains couple availability and add latency. Making non-critical steps async removes them from the critical path.

</details>

**4. A chat app needs new messages to appear instantly. Which is best?**

- A) Push over WebSockets
- B) Client polling every 5 minutes
- C) Daily email digest
- D) Batch export

<details><summary>Answer</summary>

**A.** Push delivers messages as they happen. Slow polling adds delay and wasted requests.

</details>

**5. An image-thumbnail job runs a few hundred times a day at random times. Which is most cost-effective?**

- A) A dedicated always-on microservice cluster
- B) A mainframe batch job
- C) A stateful server with sticky sessions
- D) A serverless function triggered on upload

<details><summary>Answer</summary>

**D.** Serverless scales to zero and charges per run, perfect for low, spiky load. An always-on cluster pays for idle time.

</details>

**6. You need routing rules, message transformation, and transactions across many enterprise apps. What fits best?**

- A) A simple message queue
- B) A service bus
- C) Client polling
- D) A shared file

<details><summary>Answer</summary>

**B.** A service bus offers these integration features. A plain queue just moves messages.

</details>

**7. Why move user session data from server memory into Redis?**

- A) To make the web servers stateless and easy to scale
- B) To make sessions permanent forever
- C) To avoid using a load balancer
- D) To encrypt passwords

<details><summary>Answer</summary>

**A.** With state in a shared store, any instance can serve any request. It does not remove the need for a load balancer.

</details>

**8. A service checks a database every second for new orders, but orders arrive only a few times per hour. What is better?**

- A) Poll every 100 ms
- B) Poll once per day
- C) Publish an event when an order is created
- D) Add more database replicas

<details><summary>Answer</summary>

**C.** Event-driven removes wasted checks and delivers updates right away. Faster polling just wastes more resources.

</details>

**9. What is a main downside of serverless compared to microservices?**

- A) It cannot scale
- B) Cold starts and execution time limits
- C) You must manage servers yourself
- D) It only supports XML

<details><summary>Answer</summary>

**B.** Functions may start slowly after idle periods and have max run times. Managing servers is the microservices burden, not serverless.

</details>

**10. In an interview, what is the best answer to "batch or stream?"**

- A) Always stream, because it is modern
- B) Always batch, because it is cheaper
- C) Pick whichever the team used last
- D) It depends on latency needs, data volume, cost, and complexity

<details><summary>Answer</summary>

**D.** Good answers tie the choice to requirements and may even combine both. Saying "always stream" ignores cost and complexity.

</details>

[Back to index](#index)

## 25. Senior / Staff / Principal Interview Expectations <a id="concepts-25"></a>

### Flashcards

<details><summary><b>1.</b> How does scope differ between senior, staff, and principal levels?</summary>

Senior designs a solid system or service. Staff designs across many services and teams. Principal shapes company-wide platforms and long-term technical direction.

</details>

<details><summary><b>2.</b> Who should drive the conversation at each level?</summary>

A senior can lean on some interviewer hints. Staff and principal candidates are expected to drive the whole session, set the agenda, and manage time themselves.

</details>

<details><summary><b>3.</b> Depth vs breadth: what changes with level?</summary>

Seniors show depth in core components. Staff and principal show both: wide coverage of the system and the judgment to pick the one or two areas worth deep dives.

</details>

<details><summary><b>4.</b> What does "proactively raising trade-offs" mean?</summary>

Naming the options, the costs of each, and why you chose one, before the interviewer asks. Higher levels are expected to do this by default.

</details>

<details><summary><b>5.</b> Why discuss failure modes?</summary>

Real systems fail. Explaining what breaks, how you detect it, and how you recover (retries, failover, degradation) shows production experience.

</details>

<details><summary><b>6.</b> What is operability and observability in a design?</summary>

How easy the system is to run: metrics, logs, traces, alerts, dashboards, safe deploys, and runbooks. Staff+ candidates should bring these up on their own.

</details>

<details><summary><b>7.</b> How should cost show up in a senior+ design?</summary>

Estimate main cost drivers (compute, storage, egress) and show trade-offs, like caching or tiered storage to save money. Principal level ties cost to business value.

</details>

<details><summary><b>8.</b> When should you bring up multi-region design?</summary>

When availability, latency for global users, or data residency rules require it. You should explain replication, failover, and consistency costs rather than add it by default.

</details>

<details><summary><b>9.</b> What does "evolution over years" mean in an interview?</summary>

Showing how the design starts simple and grows: what you would build in v1, what changes at 10x or 100x, and how to migrate without big rewrites.

</details>

<details><summary><b>10.</b> How should staff+ candidates handle build vs buy?</summary>

Weigh team skills, time to market, total cost, lock-in, and whether it is a core differentiator. Build what makes you unique; buy commodity pieces.

</details>

<details><summary><b>11.</b> How should a candidate handle an ambiguous prompt?</summary>

Ask focused questions about users, scale, and goals, state clear assumptions, and move forward. Higher levels are expected to reduce ambiguity themselves, not wait for full specs.

</details>

<details><summary><b>12.</b> What are common red flags at senior+ levels?</summary>

Jumping to tech without requirements, no trade-offs, ignoring failures, over-engineering, needing constant hints, and not considering team or org impact at staff+ level.

</details>

### Quiz

**1. A staff candidate waits for the interviewer to say what to design next at each step. How is this seen?**

- A) As a strong signal of humility
- B) As a red flag, since staff should drive the session
- C) As neutral at every level
- D) As expected for principal level

<details><summary>Answer</summary>

**B.** Staff+ candidates must lead the discussion. Some guidance is fine for juniors but is a negative signal here.

</details>

**2. Which behavior best signals principal-level thinking?**

- A) Writing perfect code for one function
- B) Listing every database ever made
- C) Linking the design to multi-year direction, org impact, and business goals
- D) Avoiding all trade-off discussions

<details><summary>Answer</summary>

**C.** Principals connect technical choices to long-term strategy across teams. Listing technologies without judgment is breadth with no value.

</details>

**3. The prompt is "Design a notification system." What should a senior+ candidate do first?**

- A) Clarify users, channels, scale, and latency needs, then state assumptions
- B) Start drawing Kafka clusters right away
- C) Ask the interviewer to write the requirements
- D) Pick a database vendor

<details><summary>Answer</summary>

**A.** Framing the problem comes before choosing technology. Jumping straight to Kafka is a classic red flag.

</details>

**4. Which is a strong staff-level signal around operations?**

- A) Saying "ops will handle it"
- B) Ignoring monitoring until asked
- C) Only discussing the happy path
- D) Proposing SLOs, key metrics, alerts, and safe rollout plans unprompted

<details><summary>Answer</summary>

**D.** Bringing up operability without prompting shows real ownership. Leaving it to "ops" signals a lack of end-to-end thinking.

</details>

**5. A candidate adds multi-region active-active to a small internal tool with 50 users. What does this show?**

- A) Excellent foresight
- B) Over-engineering without tying choices to requirements
- C) Strong cost awareness
- D) Good build vs buy judgment

<details><summary>Answer</summary>

**B.** Complexity should match needs. Multi-region adds cost and consistency issues that 50 users do not justify.

</details>

**6. How should a staff candidate decide between building a search engine and using a managed one?**

- A) Always build, to show skill
- B) Always buy, to save time
- C) Compare cost, time, team skills, lock-in, and whether search is a core differentiator
- D) Let the interviewer decide

<details><summary>Answer</summary>

**C.** Build vs buy is a weighed trade-off. Fixed rules like "always build" show weak judgment.

</details>

**7. With limited time, how should a staff candidate choose deep dives?**

- A) Pick the riskiest or most interesting parts for the problem and explain why
- B) Go deep on every component equally
- C) Skip deep dives entirely
- D) Deep dive only on the UI

<details><summary>Answer</summary>

**A.** Picking where depth matters shows prioritization. Trying to go deep everywhere runs out of time and shows no focus.

</details>

**8. Which answer best shows "evolution over years"?**

- A) "We will build the final design on day one."
- B) "We will rewrite everything every year."
- C) "Scale will never change."
- D) "Start with a simple design, then add sharding and caching at 10x, with a migration plan."

<details><summary>Answer</summary>

**D.** It shows a staged path that grows with needs. Building the final design on day one wastes effort and ignores learning.

</details>

**9. What separates a senior from a staff answer on a failure scenario?**

- A) Seniors ignore failures; staff mention them
- B) Seniors handle failures in their service; staff also consider cross-service blast radius and team ownership
- C) Staff only talk about hardware
- D) There is no difference

<details><summary>Answer</summary>

**B.** Staff think beyond one service to system-wide impact and who owns the response. Seniors are still expected to cover failures, so A is wrong.

</details>

**10. A principal candidate is asked about security late in the interview and says "not my area." How is that seen?**

- A) Fine, since security belongs to another team
- B) A strong signal of focus
- C) Expected at principal level
- D) A red flag, since principals should cover cross-cutting concerns like security

<details><summary>Answer</summary>

**D.** Principals must address security, privacy, and compliance at a high level. Handing it off fully shows a gap in breadth.

</details>

[Back to index](#index)
