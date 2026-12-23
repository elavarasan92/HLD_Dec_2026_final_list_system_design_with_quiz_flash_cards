# Design an Ad Click Aggregator: Quick Recap

> A 5-minute refresher. Full walkthrough: [03-ad-click-aggregator-detailed.md](03-ad-click-aggregator-detailed.md). Based on [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/ad-click-aggregator) ([video](https://youtu.be/Zcv_899yqhI)).

## The story in 30 seconds

The Ad Placement Service shows an ad with a **signed impression ID**. When the user clicks, the browser hits our **Click Processor**, which checks the signature, drops duplicates using a **cache**, writes the click to **Kinesis** and sends the user on with a **302 redirect**. **Flink** counts clicks per ad per minute as they flow by and writes the totals to an **OLAP database**, which advertisers query. Raw clicks are also archived to **S3**, and a **Spark** job recounts them on a schedule so a **Reconciliation Worker** can fix any mistakes. Everything is **partitioned by `AdId`**, with hot ads split further.

## Requirements

**Functional.**

1. Users click an ad and get redirected to the advertiser's website.
2. Advertisers can query click metrics over time, down to 1-minute granularity.

*Out of scope:* ad targeting and serving, cross-device tracking, offline channels.

**Non-functional.** The system should:

1. Scale to a peak of 10k clicks per second.
2. Answer analytics queries in under a second.
3. Be fault tolerant and accurate: never lose a click.
4. Be as real time as possible.
5. Be idempotent: never count the same click twice.

*Out of scope:* fraud and spam detection, demographic profiling, conversion tracking.

## Numbers worth remembering

- **10M active ads, 10k clicks per second at peak, ~1k on average, ~100M clicks a day.** It's a write-heavy problem.
- A 5-minute batch at peak is **3M events, ~300 MB**. One machine could handle it.
- A Kinesis shard takes **1 MB/s or 1,000 records/s**, so we need many shards.
- Dedup cache: **100M impression IDs x 16 bytes = ~1.6 GB**. Tiny.
- Stream retention: **7 days**. Worst-case loss if Flink dies: **about a minute** of counts, which we replay.

## Interface and data flow

**Input:** ad clicks from users. **Output:** click metrics for advertisers.

```text
GET /click?adId=...&impressionId=...   -> 302 redirect to the advertiser's URL
```

1. A user clicks an ad.
2. The click is tracked and stored.
3. The user is redirected.
4. Advertisers query aggregated metrics.

Entities that show up everywhere: **Advertisement** (AdId, RedirectUrl), **Click Event** (eventId, adId, userId, timestamp), **Aggregated Data** (AdId, Minute, Click Count).

## High-level design, step by step

1. **Redirect.** The ad links to our `/click` endpoint. The Click Processor records the click, looks up the `RedirectUrl` in the Ad DB, and returns a 302. A client-side redirect is simpler but lets users skip our tracking.
2. **Metrics.** Don't count raw rows on every query. Either batch it (Cassandra for raw events, Spark every few minutes, results into an OLAP DB) or, better, stream it (Kinesis into Flink, results into an OLAP DB). Advertisers query the pre-counted OLAP data through the Analytics Service.

## Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    BR["Browser"]
    GW["LB & API<br/>Gateway"]
    APS["Ad Placement<br/>Service"]
    ADDB[("Ad DB<br/>Advertisement:<br/>- AdId<br/>- RedirectUrl<br/>- ... metadata")]
    CP["Click Processor"]
    CACHE[("Cache<br/>- generate ad impression id as<br/>idempotency key and store in cache")]
    KIN[["Kinesis<br/>- Both Kinesis and Flink partition by AdId with<br/>celebrity solution for hot shards<br/>- 7 day retention period on Kinesis"]]
    FL["Flink"]
    OLAP[("OLAP DB<br/>Aggregated Data<br/>- AdId<br/>- AdvertiserId (PK)<br/>- Minute (SK)<br/>- Click Count")]
    S3[("Raw Click<br/>Data (s3)")]
    CRON["cron"]
    SP["Spark<br/>(Map<br/>Reduce)"]
    RW["Reconciliation<br/>Worker"]
    AS["Analytics<br/>Service"]
    AB["Analyst Browser"]
    BR --> APS
    APS --> ADDB
    BR --> GW
    GW --> CP
    CP --> ADDB
    CP --> CACHE
    CP --> KIN
    KIN --> FL
    FL --> OLAP
    KIN --> S3
    CRON --> SP
    SP --> S3
    SP --> RW
    RW -->|"potentially fix<br/>incorrect records"| OLAP
    AB --> AS
    AS --> OLAP
```

## Deep dives: bad, good, great

**HLD choice. How do we process clicks for querying?**
- *Bad:* store raw clicks and run `GROUP BY` per query. The database can't keep up and queries are slow.
- *Good:* raw clicks in **Cassandra**, a **Spark** batch every few minutes, totals in an **OLAP DB**. Works, but data is minutes old and spikes make batches overrun.
- *Great:* **Kinesis + Flink** counting in real time, with event-time windows and watermarks. Short flush intervals give near real-time numbers.

**1. Scaling to 10k clicks per second.**
- Scale the Click Processor horizontally behind a load balancer. Shard the stream by `AdId`, one Flink job per shard. Shard a self-run OLAP DB by `AdvertiserId`.
- *Hot shards:* a viral ad overloads one shard. *Great:* add a suffix (`AdId:0-N`) for hot ads, and have Flink strip it and upsert with SUM.

**2. Never losing a click.**
- *Good:* the stream is replicated, and **7-day retention** lets Flink replay after a crash.
- *Good, but question it:* Flink **checkpointing**. With 1-minute windows, replaying the stream is enough. Saying so is a seniority signal.
- *Great:* **reconciliation**. Archive raw clicks to S3 (Kafka Connect or Firehose), recount with Spark hourly or daily, and fix the OLAP DB. This is a **Lambda architecture**: Flink is the speed layer, Spark the batch layer.

**3. Duplicate clicks.**
- *Bad:* dedup on `userId` + `adId`. Needs login, and breaks retargeting.
- *Great:* a **signed impression ID** per ad shown. Dedup in the Click Processor before the stream using **Redis**. Write to the stream first, then the cache. HMAC signatures stop fake IDs.

**4. Fast queries over long ranges.**
- *Great:* **roll-up tables** (daily, weekly) built by a nightly job in the OLAP DB. Query coarse first, drill down to minutes.

## Things worth saying out loud

- "This is a write-scaling problem. Reads from advertisers are tiny next to 10k clicks a second."
- "Do the expensive counting ahead of time so every dashboard query is cheap."
- "A server-side redirect means no click can bypass us."
- "Dedup has to happen before the stream, otherwise duplicates on either side of a minute boundary both get counted."
- "Write to the stream before the cache. A rare duplicate is fixable. A lost click isn't."
- "Do we really need checkpointing with 1-minute windows? We can just replay the stream."
- "Streaming for speed, batch for truth. That's a Lambda architecture."
- "OLAP over a time series database, because advertisers will want to slice by many dimensions."

## Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| Unique users? | HyperLogLog sketch per ad per minute, mergeable into hours and days |
| Very late clicks? | Side output from Flink, or let reconciliation fix them |
| Dedup cache goes down? | Replica takes over. Fail open and let reconciliation remove duplicates |
| Kafka or Kinesis? | Either. Kinesis is simpler on AWS, Kafka gives more control |
| Which OLAP DB? | Druid or ClickHouse for many concurrent dashboards, Snowflake or BigQuery for ease |
| New dimensions like country? | Add to the event, the Flink grouping key and the OLAP columns |

## What's expected at each level

- **Mid-level:** a working design, the need to pre-aggregate, and at least the batch solution. Handle questions on idempotency and database choice.
- **Senior:** a quick high-level design, then real-time versus batch, scaling and fault tolerance, with clear trade-offs. A couple of deep dives done well.
- **Staff+:** weigh batch against streaming in depth, propose a fault-tolerant design, discuss storage trade-offs, and raise problems before you're asked.

## Red flags

`GROUP BY` over raw clicks on every query. Client-side redirects. No stream buffer. Ignoring hot ads. Dedup inside Flink or on `userId` + `adId`. Unsigned impression IDs. Cache write before the stream write. Checkpointing proposed without thinking.

<!-- QUIZ-START -->

---

## Quiz & Flashcards <a id="quiz-and-flashcards"></a>

> Also available as a separate file: [03-ad-click-aggregator-quiz.md](03-ad-click-aggregator-quiz.md). All topics together: [00-all-topics-quiz.md](00-all-topics-quiz.md). Click each item to reveal the answer.

### Flashcards

<details><summary><b>1.</b> What are the two core functional requirements?</summary>

Users can click an ad and be redirected to the advertiser's website. Advertisers can query click metrics over time, with a minimum granularity of 1 minute.

</details>

<details><summary><b>2.</b> What scale do we design for?</summary>

10M active ads and a peak of 10k clicks per second. The average is about 1k clicks per second, which is roughly 100M clicks a day.

</details>

<details><summary><b>3.</b> Is this problem read-heavy or write-heavy, and why does that matter?</summary>

Write-heavy. 10k clicks a second dwarfs advertiser reads, so the design focuses on taking in many small events without losing any and counting ahead of time so reads are cheap.

</details>

<details><summary><b>4.</b> Which two non-functional requirements pull against each other?</summary>

"As real time as possible" and "accurate, never lose a click". Fast pipelines take shortcuts, accurate ones double-check, so the design has to balance both.

</details>

<details><summary><b>5.</b> What does the click endpoint look like and what does it return?</summary>

`GET /click?adId=...&impressionId=...`. It records the click and returns a 302 redirect to the advertiser's URL.

</details>

<details><summary><b>6.</b> Why shouldn't the browser send the redirect URL or the timestamp?</summary>

Don't trust the client. The server looks up the redirect URL in the Ad DB using the `adId` and sets its own timestamp.

</details>

<details><summary><b>7.</b> Why is a server-side redirect better than a client-side redirect?</summary>

Every click has to pass through our server, so none can be missed. With a client-side redirect, users can copy the URL or use an extension and skip our tracking.

</details>

<details><summary><b>8.</b> Why is Cassandra a good fit for raw click events but bad for dashboards?</summary>

Its LSM tree (commit log, memtable, SSTables) makes writes and single-row reads fast. It is poor at range scans and aggregations, which is why we count ahead of time.

</details>

<details><summary><b>9.</b> What are the two main problems with the batch (Spark every few minutes) design?</summary>

Delay: advertisers always see data a few minutes old. Spikes: a burst makes the next batch bigger, it can overrun the interval, and later batches fall further behind.

</details>

<details><summary><b>10.</b> What are event time and watermarks in Flink?</summary>

Event time is when the click actually happened, so late clicks still land in the right minute. A watermark says "no more events older than time T are expected", which tells Flink when it is safe to close a window.

</details>

<details><summary><b>11.</b> What lever does streaming give us that batch does not?</summary>

Flink windows can shrink to a few seconds, and the flush interval can be set separately from the window. Running Spark every few seconds isn't realistic because of job startup overhead.

</details>

<details><summary><b>12.</b> How do we partition the stream and the self-run OLAP DB?</summary>

Shard the stream by `AdId` so each ad's clicks land on one shard, with one Flink job per shard. Shard a self-run OLAP DB like ClickHouse by `AdvertiserId` so "show me all my ads" hits one node.

</details>

<details><summary><b>13.</b> What is the "celebrity" fix for hot ads?</summary>

For popular ads only, the partition key becomes `AdId:0` to `AdId:N` to spread clicks across partitions. Flink strips the suffix and upserts by adding to the existing count under the original `AdId`.

</details>

<details><summary><b>14.</b> What retention period do we set on Kinesis and why?</summary>

7 days. If Flink goes down, it can come back and re-read the clicks it missed from the stream.

</details>

<details><summary><b>15.</b> What is a Lambda architecture in this design?</summary>

Flink is the speed layer giving fast, mostly-right numbers. Spark recounting raw clicks from S3 is the batch layer and source of truth, and a Reconciliation Worker fixes the OLAP DB when they differ.

</details>

<details><summary><b>16.</b> What is an impression and why use its ID as the idempotency key?</summary>

An impression is one showing of an ad on someone's screen. Using a fresh impression ID per showing allows one counted click per ad instance, which still allows retargeting.

</details>

<details><summary><b>17.</b> Why must dedup happen before the stream, not in Flink?</summary>

Flink counts per minute. Two duplicate clicks on either side of a minute boundary would land in different windows and both get counted.

</details>

<details><summary><b>18.</b> How do we stop attackers from inventing fake impression IDs?</summary>

Sign the impression ID together with the `adId` using an HMAC and a secret key. The Click Processor checks the signature, which takes microseconds.

</details>

<details><summary><b>19.</b> How big is the dedup cache and how do we keep it safe?</summary>

About 1.6 GB a day (100M impressions x 16 bytes). Use Redis Cluster with a replica and persistence (RDB or AOF), plus a TTL of a day or two per entry.

</details>

<details><summary><b>20.</b> How do roll-up tables help low-latency queries?</summary>

A year at 1-minute granularity is over half a million rows per ad. A nightly job builds daily or weekly tables, dashboards query those first and drill into minutes only when zooming in.

</details>

### Quiz

**1. Why is the "store raw clicks and run GROUP BY per query" design rejected?**

- A) The database can't store 100 bytes per click
- B) The database becomes a write bottleneck at 10k/s and every dashboard load scans millions of rows
- C) SQL can't count distinct users
- D) It can't support a 302 redirect

<details><summary>Answer</summary>

**B.** At this scale writes overload the DB and the `GROUP BY` breaks the sub-second query goal. Storage size (A) is not the issue; 10 GB a day is easy to store.

</details>

**2. An interviewer asks how many events a 5-minute batch at peak holds. What's the best answer?**

- A) About 300k events, ~30 MB
- B) About 30M events, ~3 GB
- C) About 50k events, ~5 MB
- D) About 3M events, ~300 MB, which one machine could handle

<details><summary>Answer</summary>

**D.** 10k/s x 300 s = 3M events at ~100 bytes each is ~300 MB. Spark isn't strictly needed for that volume, but gives room to grow.

</details>

**3. Why does the doc prefer an OLAP database over a time series database?**

- A) We have millions of ad IDs and advertisers will want to slice by more dimensions like device or country
- B) Time series databases can't store timestamps at minute granularity
- C) OLAP databases are row-oriented, which makes SUM faster
- D) Time series databases don't support writes

<details><summary>Answer</summary>

**A.** OLAP handles many series and dimensions better. C is wrong because OLAP stores data by column, not by row, which is what makes `COUNT` and `SUM` fast.

</details>

**4. What does the client-side redirect design get wrong?**

- A) It is too slow because it adds a server hop
- B) It needs a 302 response the browser can't follow
- C) Users can reach the advertiser's site without passing through our tracking
- D) It requires users to log in

<details><summary>Answer</summary>

**C.** Users can copy the URL or use an extension, so clicks go missing. A describes the trade-off of the server-side redirect, not the client-side one.

</details>

**5. Flink windows are 1 minute and Spark runs every minute. Which statement is most honest?**

- A) Streaming is always minutes faster than batch
- B) Delay is roughly the same; the real gain is that Flink windows and flush intervals can be made much shorter
- C) Batch is faster because Spark has no startup cost
- D) Flink can't produce per-minute counts

<details><summary>Answer</summary>

**B.** With equal intervals the delay is similar; streaming wins because it can flush partial results every few seconds. C is wrong because Spark job startup overhead is exactly why it can't run every few seconds.

</details>

**6. A Nike ad with LeBron James goes viral and overloads one Kinesis shard. What's the great fix?**

- A) Add a suffix `AdId:0..N` for hot ads to spread them, and have Flink strip it and upsert into the original `AdId`
- B) Drop clicks above the shard limit
- C) Repartition the whole stream by `userId`
- D) Switch the stream to Cassandra

<details><summary>Answer</summary>

**A.** Splitting only hot ads spreads the load while totals still combine correctly via additive upserts. C would break per-ad grouping and doesn't target the hot key.

</details>

**7. A candidate proposes Flink checkpointing to S3. What's the strongest senior response?**

- A) Always required for exactly-once, so add it
- B) Replace the stream with checkpoints only
- C) Checkpoint every second to be safe
- D) Question it: with 1-minute windows we lose at most a minute and can replay from the stream

<details><summary>Answer</summary>

**D.** Checkpointing matters for long windows like a day or week; here replaying the 7-day-retained stream is enough. Proposing it out of habit (A) is listed as a common mistake.

</details>

**8. What does stream retention NOT protect against?**

- A) Flink crashing and restarting
- B) A single broker failing
- C) Bugs, bad deploys or events counted in the wrong window
- D) Clicks missed while Flink was down

<details><summary>Answer</summary>

**C.** Retention keeps raw clicks for replay but can't catch wrong counts; that's why reconciliation exists. A and D are exactly what retention handles.

</details>

**9. How do raw clicks reach S3 for reconciliation without loading Flink?**

- A) Kafka Connect S3 Sink Connector or Kinesis Data Firehose, straight from the stream
- B) Flink writes every raw event to S3 alongside its counts
- C) The Click Processor writes to S3 synchronously before redirecting
- D) The OLAP DB exports to S3 nightly

<details><summary>Answer</summary>

**A.** Both streams support dumping to S3 out of the box. B would add load to Flink, which the design avoids.

</details>

**10. Why is deduplicating on `userId` + `adId` the bad solution?**

- A) userIds are too large to store
- B) It needs users to be logged in and allows only one click per user per ad ever, breaking retargeting
- C) It can only run inside Flink
- D) It can't be combined with a 302 redirect

<details><summary>Answer</summary>

**B.** Retargeting shows the same ad to the same person on purpose, and each is a fair click. The real goal is one click per user per ad instance, not per ad.

</details>

**11. In the Click Processor, what is the correct order for a new impression ID?**

- A) Write to the cache, then the stream
- B) Write to the cache only; Flink reads from the cache
- C) Write to the stream and cache in parallel and ignore failures
- D) Write to the stream, then add the ID to the cache

<details><summary>Answer</summary>

**D.** If the cache write fails we may count a rare duplicate, which reconciliation fixes. With A, a failed stream write after the cache write loses the click for good.

</details>

**12. Why sign the impression ID together with the `adId`?**

- A) To compress the ID for the cache
- B) To make the redirect faster
- C) So nobody can invent IDs or replay valid IDs against other ads
- D) So the browser can verify the advertiser

<details><summary>Answer</summary>

**C.** An HMAC with a secret key proves the ID is real and tied to that ad. It adds almost no latency, so B is not the reason.

</details>

**13. The dedup cache goes down and the replica is slow to take over. What should the Click Processor do?**

- A) Fail open: accept clicks without dedup for a while and let reconciliation remove duplicates
- B) Fail closed: reject all clicks until the cache is back
- C) Move dedup into Flink permanently
- D) Stop redirecting users

<details><summary>Answer</summary>

**A.** A duplicate can be fixed later, a lost click can't. Failing closed (B) would lose real clicks, which is worse.

</details>

**14. What is expected from a mid-level (E4) candidate on this problem?**

- A) A fully fault-tolerant design with reconciliation
- B) Teaching the interviewer something new about Flink internals
- C) Deep comparison of every OLAP engine
- D) A working design that sees the need to pre-aggregate and proposes at least batch processing

<details><summary>Answer</summary>

**D.** Mid-level is about 80% breadth; pre-aggregation and a batch solution are the bar. A and B are staff-level expectations.

</details>

**15. Reconciliation corrects some minute-level rows. What else must happen?**

- A) Nothing, roll-ups update automatically
- B) Rebuild the affected daily and weekly roll-ups, and only reconcile fully closed windows
- C) Restart Flink from its last checkpoint
- D) Delete the raw clicks from S3

<details><summary>Answer</summary>

**B.** Otherwise daily totals disagree with minute totals, and touching open windows would fight Flink. Roll-ups are built by a nightly job, so A is wrong.

</details>

<!-- QUIZ-END -->
