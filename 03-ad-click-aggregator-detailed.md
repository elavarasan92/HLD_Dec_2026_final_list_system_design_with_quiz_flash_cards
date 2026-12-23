# Design an Ad Click Aggregator

> Based on the [Hello Interview Ad Click Aggregator breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/ad-click-aggregator) and the [video walkthrough](https://youtu.be/Zcv_899yqhI). Short version: [03-ad-click-aggregator-recap.md](03-ad-click-aggregator-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Hard

---

## Understanding the Problem

**What is an Ad Click Aggregator?** It's the system that records every click on an ad and rolls those clicks up into numbers advertisers can look at. Advertisers use those numbers to see how their ads are doing and to tune their campaigns. We'll assume the ads are shown on a big website or app, something like Facebook.

There are two sides to it: **users** who see and click ads, and **advertisers** who look at the results.

### Functional Requirements

Start by agreeing on what we're building. This one is less of a product and more of a data pipeline, so the list is short.

**Core requirements**

1. Users should be able to click an ad and be redirected to the advertiser's website.
2. Advertisers should be able to query click metrics over time, with a minimum granularity of 1 minute.

**Below the line (out of scope)**

- Ad targeting.
- Ad serving (deciding which ad to show).
- Cross-device tracking.
- Integration with offline marketing channels.

*(extra)* Good clarifying questions to ask up front:

- Which metrics? Assume click counts per ad per minute. Unique users and other dimensions can come later.
- How fresh does the data need to be? As close to real time as we can get.
- Do we care about fraud? Only basic duplicate clicks. Real fraud detection is out of scope.

### Non-Functional Requirements

Before listing these, ask about scale. For this problem the scale shapes the database choice and the whole pipeline, so it's worth getting a number.

We'll design for **10M active ads** and a **peak of 10k clicks per second**. 10k is the peak, not the normal rate. A common rule of thumb is that peak is about 10 times the average, so the average is around 1k clicks per second. That works out to roughly **100M clicks a day**.

**Core requirements**

1. The system should **scale** to a peak of 10k clicks per second.
2. Analytics queries should be **low latency**, under a second.
3. Click collection should be **fault tolerant and accurate**. We should not lose any clicks.
4. Data should be **as real time as possible**. Advertisers should see a click soon after it happens.
5. Click tracking should be **idempotent**. The same click should never be counted twice.

**Below the line (out of scope)**

- Fraud or spam detection.
- Demographic and geo profiling of users.
- Conversion tracking.

*(extra)* Notice the tension here. "As real time as possible" and "accurate, never lose a click" pull in different directions. Fast pipelines take shortcuts. Accurate ones double-check. A big part of the final design is how we get both.

### Back-of-the-envelope numbers *(extra)*

You don't need to be precise. The point is to find the bottleneck.

- **10k clicks per second at peak, ~1k on average, ~100M a day.** Writes dominate. Advertisers reading dashboards is tiny by comparison.
- A raw click event is **about 100 bytes**. 100M clicks a day is **~10 GB of raw data per day**. Easy to store, but too much to scan on every dashboard load.
- Once we roll clicks up to one row per ad per minute, a dashboard query for one ad over a day touches at most **1,440 rows**, not millions of raw events.
- Storing one 16-byte impression ID per click for dedup is **~1.6 GB a day**. That fits in memory.

So this is a **write-heavy** problem. The whole design is about taking in a lot of small events without losing any, and doing the expensive counting ahead of time so reads are cheap.

---

## The Set Up

### Planning the Approach

This isn't a typical user-facing product, so we'll use a slightly different plan. Instead of listing lots of entities and endpoints, we'll pin down the **system interface** (what comes in, what goes out) and the **data flow** (the steps in between). Then we'll build the high-level design one functional requirement at a time and use the non-functional requirements to pick the deep dives.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| System interface and data flow | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

### Core Entities

The source doesn't make a separate entities step for this problem, but three things show up in every diagram, so it's worth naming them.

1. **Advertisement**: the ad itself. An `AdId`, the `RedirectUrl` where a click should send the user, and other metadata.
2. **Click Event**: one raw click. An `eventId`, the `adId`, the `userId` and a `timestamp`.
3. **Aggregated Data**: the rolled-up result advertisers actually read. `AdId`, `Minute`, and `Click Count`.

### System Interface

For data-processing questions, start with the boundary of the system. The inputs and outputs here are simple, but getting them right sets up everything else.

- **Input:** ad click data from users.
- **Output:** ad click metrics for advertisers.

The one endpoint the source names is the click endpoint. The browser calls it when the user clicks an ad, and it ends with a redirect.

```text
GET /click?adId=...&impressionId=... -> 302 Redirect to the advertiser's URL
```

*(extra)* The source leaves the advertiser-side query unnamed. Something like this works:

```text
GET /ads/:adId/metrics?from=...&to=...&granularity=minute -> [{ minute, clickCount }]
```

> **Don't trust the client.** The browser shouldn't send the redirect URL or the timestamp. The server looks up the URL from the Ad DB using the `adId`, and sets its own timestamp. Later we'll also sign the impression ID so it can't be faked.

### Data Flow

The data flow is the list of steps from input to output. Agree on it with the interviewer before drawing boxes.

1. A user clicks an ad on a website.
2. The click is tracked and stored.
3. The user is redirected to the advertiser's website.
4. Advertisers query the system for aggregated click metrics.

It's deliberately simple. We'll improve it as we go.

---

## High-Level Design

We'll build this up one requirement at a time.

### 1) Users can click on ads and be redirected to the target

Let's start with the easy part. When a user clicks an ad, they need to land on the advertiser's site.

We'll add an **Ad Placement Service**. This is the service that decides which ad to show and hands the browser the ad creative (image, text) plus metadata like the redirect URL. Ad targeting and serving are out of scope, so we treat it as a black box. We just need to know it exists and that the ads come from it.

When the user clicks an ad, the browser calls our `/click` endpoint on the **Click Processor**, which records the click and sends the user on their way.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    BR["Browser"]
    APS["Ad Placement<br/>Service"]
    CP["Click Processor"]
    subgraph ADDB["Ad DB"]
        AD["Advertisement:<br/>- AdId<br/>- RedirectUrl<br/>- ... metadata"]
    end
    BR --> APS
    APS --> ADDB
    BR --> CP
    CP --> ADDB
```

The components we need:

1. **Browser**: where the user sees and clicks the ad.
2. **Ad Placement Service**: places ads on the page and ties each one to its redirect URL.
3. **Ad DB**: stores each Advertisement with its `AdId`, `RedirectUrl` and metadata.
4. **Click Processor**: receives clicks, records them, and handles the redirect.

There are two ways to do the redirect itself.

#### Good solution: client-side redirect

**Approach.** Send the redirect URL along with every ad. When the user clicks, the browser goes straight to that URL. At the same time, it fires a POST to `/click` so we can record it. No extra server logic needed.

**Challenges.** Users can reach the advertiser's site without us knowing. Someone could copy the URL off the page and visit it directly, skipping our tracking. Someone would probably build a browser extension for it. That means missing clicks and numbers that don't match what advertisers see on their side.

#### Great solution: server-side redirect

**Approach.** The ad only points to our server. When the user clicks, the browser hits `/click`. We record the click, look up the advertiser's URL, and reply with a **302 redirect**. A 302 is just an HTTP response that tells the browser "go to this other URL instead".

Now every click passes through us, so we can't miss one. It also lets us add tracking parameters to the URL so the advertiser can see where the click came from, though that's out of scope here.

**Challenges.** It adds a hop, which could make the redirect feel slower. The Click Processor has to be fast and able to take the load.

How it works:

1. The Ad Placement Service puts an ad on the page. The link points to our `/click` endpoint.
2. The user clicks. The browser calls `/click` on the Click Processor.
3. The Click Processor records the click and looks up the `RedirectUrl` in the Ad DB.
4. It replies with a 302, and the browser lands on the advertiser's website.

### 2) Advertisers can query ad click metrics over time at 1-minute intervals

Users are getting redirected. Now let's look after the advertisers. They want to see quickly how their ads are doing. The interesting question is what happens to a click after `/click` receives it.

#### Bad solution: store and query from the same database

**Approach.** Write each click as a row in a database, and run a `GROUP BY` query when an advertiser asks for numbers.

| EventId | AdId | UserId | Timestamp |
|---|---|---|---|
| 1 | 123 | 456 | 1640000000 |

```sql
SELECT COUNT(*)               AS total_clicks,
       COUNT(DISTINCT UserId) AS unique_users
FROM   ClickEvents
WHERE  AdId = 123
  AND  Timestamp BETWEEN 1640000000 AND 1640000001
```

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    BR["Browser"]
    APS["Ad Placement<br/>Service"]
    CP["Click Processor"]
    AS["Analytics Service"]
    AB["Analyst Browser"]
    subgraph ADDB["Ad DB"]
        AD["Advertisement:<br/>- AdId<br/>- RedirectUrl<br/>- ... metadata"]
    end
    subgraph ANDB["Analytics DB"]
        ACE["Ad Click Event<br/>- eventId<br/>- AdId<br/>- UserId<br/>- Timestamp"]
    end
    BR --> APS
    APS --> ADDB
    BR -->|"/click"| CP
    CP --> ADDB
    CP --> ANDB
    AB --> AS
    AS --> ANDB
```

**Challenges.** At our scale this falls apart. The database becomes a bottleneck at 10k writes a second, and every dashboard load runs a slow `GROUP BY` over millions of rows. That breaks our sub-second query requirement.

#### Good solution: separate analytics database with batch processing

**Approach.** Split writing from reading. Raw clicks go into an **event store** built for writes. Every few minutes a batch job counts them up and writes the totals into a separate **analytics database** built for reads. Advertisers only ever query the totals.

The analytics table is small and pre-counted:

| AdId | Minute Timestamp | Clicks |
|---|---|---|
| 123 | 1640000000 | 100 |

The pieces:

- **Cassandra for raw events.** Cassandra is very good at writes. It appends each write to a commit log on disk (for durability), then to an in-memory sorted table called a memtable. Memtables get flushed to disk as files called SSTables. This structure is known as an **LSM tree**. It's great for writing and for reading a specific row, but not for range scans or aggregations. That's exactly why we count ahead of time.
- **Spark for the batch job.** Spark is a distributed engine for crunching big datasets. Using **MapReduce**, it reads the raw events in parallel chunks (map), groups them by ad and minute, and adds them up (reduce).
- **An OLAP database for results.** OLAP stands for Online Analytical Processing. Examples are Redshift, Snowflake, BigQuery or Druid. They store data by column instead of by row, which makes `COUNT` and `SUM` over millions of rows very fast.

How big is each batch? At 10k clicks per second, a 5-minute batch is 3M events. At about 100 bytes each, that's around 300 MB. Honestly, one machine could do that. We don't strictly need Spark for this volume. But it gives us room to grow, and MapReduce is easy to explain in an interview.

> **Why not a time series database?** TSDBs like InfluxDB or TimescaleDB shine when you ask "give me metric X over time range Y" and there aren't many distinct series. We have millions of ad IDs, and advertisers will soon want to slice by device, country or campaign too. OLAP handles that many dimensions much better. If the interviewer only wants simple time-range queries on one metric, a TSDB is a fine choice. Just be ready to explain the trade-off.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    BR["Browser"]
    APS["Ad Placement<br/>Service"]
    CP["Click Processor"]
    CASS[("Cassandra<br/>(Raw Events)")]
    CRON["cron Scheduler"]
    SP["Spark"]
    OLAP[("OLAP DB<br/>- Druid<br/>- RedShift<br/>- Snowflake")]
    AS["Analytics<br/>Service"]
    AB["Analyst Browser"]
    CE["Click Event<br/>- eventId<br/>- adId<br/>- userId<br/>- timestamp"]
    subgraph ADDB["Ad DB"]
        AD["Advertisement:<br/>- AdId<br/>- RedirectUrl<br/>- ... metadata"]
    end
    BR --> APS
    APS --> ADDB
    BR --> CP
    CP --> ADDB
    CP --> CASS
    CASS --- CE
    CRON -->|"Run every minute"| SP
    SP --> CASS
    SP --> OLAP
    AB --> AS
    AS --> OLAP
```

How it works:

1. The click arrives at the Click Processor.
2. The Click Processor writes the raw event to Cassandra.
3. Every N minutes, a cron job starts a Spark job that reads the new events and counts them.
4. Spark writes the totals into the OLAP database.
5. Advertisers query the OLAP database through the Analytics Service.

**Challenges.** It works, and works well, but two things keep it from being great.

- **Delay.** Advertisers always see data that's at least a few minutes old.
- **Spikes.** A burst of clicks puts write pressure on Cassandra. Worse, the next batch has much more to chew through and can take longer than the batch interval itself. Then the next batch starts late, and the one after that. Advertisers fall further behind exactly when they care most, like during a big launch.

Putting a queue in front of the event store would soak up write spikes, but it wouldn't fix the delay. To fix both, we switch to streaming.

#### Great solution: real-time analytics with stream processing

**Approach.** Instead of saving clicks and counting them later, count them as they arrive.

The Click Processor writes each click to a **stream** such as Kafka or Kinesis. A stream is a durable, ordered log that many readers can consume. A **stream processor** such as Flink or Spark Streaming reads from it and keeps a running count per ad per minute in memory. When a minute window closes, it writes the totals to the OLAP database.

Why Flink and not just a few Kafka consumers that count in memory and flush every minute? You could, and for a mid-level interview that's a reasonable answer. But Flink gives us a lot we'd otherwise build by hand:

- **Windows based on event time.** Event time is when the click actually happened. Processing time is when Flink saw it. Using event time means a late click still lands in the right minute.
- **Watermarks.** A watermark is Flink's way of saying "I'm fairly sure no more events older than time T are coming". It tells Flink when it's safe to close a window.
- **Exactly-once processing** and **built-in recovery of state** after a crash.

Building all of that yourself on raw consumers is doable but easy to get wrong.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    BR["Browser"]
    APS["Ad Placement<br/>Service"]
    CP["Click Processor"]
    KIN[["Kinesis"]]
    FL["Flink"]
    OLAP[("OLAP DB")]
    AGG["Aggregated Data<br/>- AdId<br/>- Minute<br/>- Click Count"]
    AS["Analytics<br/>Service"]
    AB["Analyst Browser"]
    subgraph ADDB["Ad DB"]
        AD["Advertisement:<br/>- AdId<br/>- RedirectUrl<br/>- ... metadata"]
    end
    BR --> APS
    APS --> ADDB
    BR --> CP
    CP --> ADDB
    CP --> KIN
    KIN --> FL
    FL --> OLAP
    OLAP --- AGG
    AB --> AS
    AS --> OLAP
```

How it works:

1. The Click Processor writes the click to Kinesis (or Kafka).
2. Flink reads from the stream and keeps counts per ad per minute.
3. Flink writes the totals to the OLAP database.
4. Advertisers query the OLAP database and see near real-time numbers.

**Challenges.** Be honest about this one. If Flink windows are 1 minute and Spark also runs every minute, the delay is roughly the same in both designs. Batch is only slightly slower because the Spark job itself takes time to run.

The difference is in the levers we have. Shrinking a Flink window to a few seconds is easy. Running Spark every few seconds isn't realistic because each job has startup overhead. Even better, Flink lets us set a **flush interval** separately from the window. We can count on minute boundaries but push partial results every few seconds. The current minute just looks incomplete until it ends, which is what anyone would expect.

> **Pattern: scaling writes.** This is a textbook write-scaling problem. 10k clicks a second dwarfs the read load from advertisers. Buffering in a stream, counting ahead of time in Flink and partitioning by `AdId` all come from that one need: take in a lot of writes without losing any.

---

## Potential Deep Dives

Now we use the non-functional requirements to harden the design. At mid-level the interviewer may lead. At senior and staff, you should find these problems yourself.

### 1) How can we scale to support 10k clicks per second?

Walk the path of a click and look at each component in turn.

- **Click Processor.** Stateless, so we just add instances. Cloud providers can auto-scale on CPU or memory. Put a **load balancer** in front to spread the traffic.
- **Stream.** Kafka and Kinesis both scale, but need setting up. A Kinesis shard, for example, takes at most 1 MB/s or 1,000 records/s, so we need several shards. **Shard by `AdId`**. All clicks for one ad then land in the same shard, and shards can be processed in parallel without talking to each other.
- **Stream processor.** Flink also scales out. Run a separate Flink job (or task) per shard, each counting the ads in its shard.
- **OLAP database.** Managed warehouses like Snowflake or BigQuery scale on their own, and you don't control where data lives. If you run your own, like ClickHouse, **shard by `AdvertiserId`** so all of one advertiser's data sits on one node. That makes "show me all my ads" fast. Keep an eye on query times against your targets.

That handles 10k a second. There's one problem left: **hot shards**.

#### Bad solution: one partition per AdId, no matter what *(framing is extra)*

**Approach.** Keep the plain `AdId` partition key for every ad.

**Challenges.** Picture Nike launching a new ad with LeBron James. That one ad gets a flood of clicks, and they all go to the same shard. That shard gets overloaded. Latency goes up, and in the worst case we lose data.

#### Great solution: split hot ads across extra partitions

**Approach.** For popular ads only, add a random number to the key. The partition key becomes `AdId:0` to `AdId:N`, so the clicks for that ad spread across N+1 partitions. We can pick which ads get this based on ad spend or past click volume. This is sometimes called the "celebrity" fix.

When Flink writes to the OLAP database, it drops the suffix and writes under the original `AdId`. Since the writes are upserts that add to the existing count, totals from different partitions combine correctly. You could also keep the sub-keys and add them up at query time, but stripping the suffix before writing keeps queries simpler and faster.

**Challenges.** *(extra)* You need to know which ads are hot. Picking ahead of time from ad spend works for planned launches. For ads that suddenly go viral, you'd want to watch per-key traffic and turn on splitting automatically.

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
    CP["Click Processor"]
    KIN[["Kinesis<br/>- Both Kinesis and Flink partition by AdId with<br/>celebrity solution for hot shards"]]
    FL["Flink"]
    OLAP[("OLAP DB")]
    AGG["Aggregated Data<br/>- AdId<br/>- AdvertiserId (PK)<br/>- Minute (SK)<br/>- Click Count"]
    AS["Analytics<br/>Service"]
    AB["Analyst Browser"]
    subgraph ADDB["Ad DB"]
        AD["Advertisement:<br/>- AdId<br/>- RedirectUrl<br/>- ... metadata"]
    end
    BR --> APS
    APS --> ADDB
    BR --> GW
    GW --> CP
    CP --> ADDB
    CP --> KIN
    KIN --> FL
    FL --> OLAP
    OLAP --- AGG
    AB --> AS
    AS --> OLAP
```

### 2) How can we ensure that we don't lose any click data?

Start with what we already have. Kafka and Kinesis are distributed and replicated. Kafka copies data across brokers in a cluster. Kinesis copies it across availability zones in a region. One node going down doesn't lose anything.

#### Good solution: stream retention

**Approach.** Streams keep data around even after it's been read. Set a **retention period of 7 days** on Kinesis. If Flink goes down, it comes back up and re-reads what it missed from the stream.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    BR["Browser"]
    GW["LB & API<br/>Gateway"]
    CP["Click Processor"]
    KIN[["Kinesis<br/>- Both Kinesis and Flink partition by AdId with<br/>celebrity solution for hot shards<br/>- 7 day retention period on Kinesis"]]
    FL["Flink"]
    OLAP[("OLAP DB")]
    AS["Analytics<br/>Service"]
    AB["Analyst Browser"]
    BR --> GW
    GW --> CP
    CP --> KIN
    KIN --> FL
    FL --> OLAP
    AB --> AS
    AS --> OLAP
```

**Challenges.** Retention protects the raw clicks. It doesn't catch bugs, bad deploys or events that got counted in the wrong window.

#### Good solution: Flink checkpointing (but question whether you need it)

**Approach.** Flink can **checkpoint**: save its in-memory state to durable storage like S3 every so often. After a crash it reloads the last checkpoint and carries on. This really matters when windows are long, like a day or a week. Nobody wants to lose a week of counting.

**Challenges.** Our windows are 1 minute. If Flink dies, we lose at most a minute of counts, and we can just replay the stream from a known timestamp and recount. Candidates often suggest checkpointing here out of habit. A good interviewer will push back and ask whether it's worth it. Saying "I don't think we need it here, and here's why" is a strong senior signal. It shows you think about the actual problem instead of reciting features.

#### Great solution: periodic reconciliation

**Approach.** Clicks are money. Lose clicks, lose revenue. But perfect accuracy and low latency fight each other. We balance them by checking our work later.

Even with replication and retention, things go wrong: transient errors in Flink, a bad code push, out-of-order events. Any of these can leave the numbers slightly off. So:

1. Alongside Flink, we also dump every raw click into a **data lake on S3**. Both streams support this out of the box. Kafka has the Kafka Connect S3 Sink Connector. Kinesis has Kinesis Data Firehose. No extra load on Flink.
2. On a schedule (hourly or daily), a **Spark** job reads the raw clicks from S3 and recounts everything.
3. A **Reconciliation Worker** compares Spark's numbers with what Flink wrote. If they differ, it fixes the records in the OLAP database, and we go find the root cause.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    BR["Browser"]
    GW["LB & API<br/>Gateway"]
    CP["Click Processor"]
    KIN[["Kinesis<br/>- 7 day retention period on Kinesis"]]
    FL["Flink"]
    OLAP[("OLAP DB")]
    S3[("Raw Click<br/>Data (s3)")]
    CRON["cron"]
    SP["Spark"]
    RW["Reconciliation<br/>Worker"]
    AS["Analytics<br/>Service"]
    AB["Analyst Browser"]
    BR --> GW
    GW --> CP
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

This is really our "good" and "great" answers working together: streaming for speed, batch for correctness. It's known as a **Lambda architecture**. The **speed layer** (Flink) gives fast, mostly-right numbers. The **batch layer** (Spark) is the source of truth and corrects the speed layer from time to time.

**Challenges.** *(extra)* Two pipelines means two code paths that must count the same way. If they disagree on something like time zones or late events, reconciliation will "fix" correct data. Share the counting logic where you can.

### 3) How can we prevent abuse from users clicking on ads multiple times?

Real fraud detection is out of scope, but we still promised idempotency: if a user clicks the same ad more than once, it counts once.

#### Bad solution: add userId to the click event

**Approach.** Make users log in before seeing ads. Take the `userId` from the JWT or session cookie and store it with the click. Then dedup on `userId` + `adId`.

The dedup must happen **before** the click goes into the stream. Flink counts per minute, so if two duplicate clicks land on either side of a minute boundary, Flink would count both.

**Challenges.**

- Not every user is logged in. That's a product call to raise with the interviewer.
- It's also the wrong rule. It allows only one click per user per ad, ever. But with **retargeting**, we intentionally show the same ad to the same person several times over days. Each of those is a fair click. What we actually want is **one click per user per ad instance**.

#### Great solution: a unique impression ID

**Approach.** An **impression** is one showing of an ad on someone's screen. Show the same user the same ad in two places, and that's two impressions.

The Ad Placement Service creates a **fresh impression ID** every time it renders an ad. If 1,000 people see the Nike ad, that's 1,000 different impression IDs. The ID goes to the browser with the ad. When the user clicks, the browser sends the impression ID with the click, and we use it as the **idempotency key**. An idempotency key is just an ID that lets us recognise a repeat of the same request.

**How do we dedup?** Not in Flink, for the same minute-boundary reason as above. We do it in the Click Processor, before the stream, using a **cache**:

- If the impression ID is already in the cache, it's a duplicate. Ignore it.
- If it isn't, write the click to the stream, then add the ID to the cache.

The order matters. **Stream first, then cache.** If the cache write fails, we might occasionally count a duplicate, and reconciliation will catch it. If we did it the other way and the stream write failed, we'd lose the click for good.

**Stopping fake IDs.** Now an attacker could just invent new impression IDs, and since they're all unique, we'd count every one. So we **sign** the impression ID together with the `adId` using an **HMAC** and a secret key before sending it to the browser. An HMAC is a hash mixed with a secret, so only we can produce a valid one. When a click comes in, we check the signature. That proves the impression ID is real and belongs to that ad, so nobody can collect valid IDs and replay them against other ads. HMAC checks take microseconds, so this adds almost no latency.

To recap the flow:

1. The Ad Placement Service creates a unique impression ID for each ad it shows.
2. It signs the ID with a secret key and sends it to the browser with the ad.
3. On click, the browser sends the impression ID with the click.
4. The Click Processor checks the signature.
5. The Click Processor checks the cache. Duplicate, ignore. New, write to the stream, then add to the cache.

**Challenges.** More moving parts, and the cache could become a bottleneck. But it's small. 100M impressions a day at 16 bytes each is about **1.6 GB**. To play it safe, use **Redis Cluster**, add a replica that can take over, and turn on Redis persistence (RDB snapshots or AOF) so the IDs survive a restart.

*(extra)* Give each cache entry a TTL, say a day or two. Old impressions are unlikely to be clicked, and this keeps memory flat.

```text
# returns OK only the first time this impression is seen
SET imp:7f3a9c... 1 NX EX 172800
```

### 4) How can we ensure that advertisers can query metrics at low latency?

Most of this is already solved. Whether we count with batch or streaming, the data lands in the OLAP database already counted, so queries are fast.

#### Great solution: roll-up tables for longer time ranges

**Approach.** Queries can still get slow over long ranges: days, weeks, years. A year at 1-minute granularity is over half a million rows per ad. So we **pre-aggregate again** inside the OLAP database. Create tables at coarser granularity, like daily or weekly, filled by a nightly cron job. Dashboards query the coarse table first and drill down into minutes only when the advertiser zooms in.

This is a lot like caching. We spend some storage to make the most common queries cheap.

**Challenges.** *(extra)* The roll-ups must be rebuilt when reconciliation corrects minute-level data, or the daily totals will disagree with the minute totals.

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
    BR["Browser"]
    GW["LB & API<br/>Gateway"]
    APS["Ad Placement<br/>Service"]
    CP["Click Processor"]
    CACHE[("Cache<br/>- generate ad impression id as<br/>idempotency key and store in cache")]
    KIN[["Kinesis<br/>- Both Kinesis and Flink partition by AdId with<br/>celebrity solution for hot shards<br/>- 7 day retention period on Kinesis"]]
    FL["Flink"]
    OLAP[("OLAP DB")]
    AGG["Aggregated Data<br/>- AdId<br/>- AdvertiserId (PK)<br/>- Minute (SK)<br/>- Click Count"]
    S3[("Raw Click<br/>Data (s3)")]
    CRON["cron"]
    SP["Spark<br/>(Map<br/>Reduce)"]
    RW["Reconciliation<br/>Worker"]
    AS["Analytics<br/>Service"]
    AB["Analyst Browser"]
    subgraph ADDB["Ad DB"]
        AD["Advertisement:<br/>- AdId<br/>- RedirectUrl<br/>- ... metadata"]
    end
    BR --> APS
    APS --> ADDB
    BR --> GW
    GW --> CP
    CP --> ADDB
    CP --> CACHE
    CP --> KIN
    KIN --> FL
    FL --> OLAP
    OLAP --- AGG
    KIN --> S3
    CRON --> SP
    SP --> S3
    SP --> RW
    RW -->|"potentially fix<br/>incorrect records"| OLAP
    AB --> AS
    AS --> OLAP
```

| Component | What it does |
|---|---|
| Ad Placement Service | Picks ads to show, creates and signs an impression ID for each one |
| Ad DB | Stores each ad with its redirect URL and metadata |
| LB & API Gateway | Spreads click traffic across Click Processor instances |
| Click Processor | Checks the signature, dedups on impression ID, writes to the stream, returns a 302 redirect |
| Cache (Redis Cluster) | Impression IDs already seen, for dedup |
| Kinesis (or Kafka) | Durable buffer for every click. Partitioned by `AdId`, hot ads split further. 7-day retention |
| Flink | Counts clicks per ad per minute in real time and writes to the OLAP DB |
| OLAP DB | Pre-counted click data, plus daily and weekly roll-ups. Fast dashboard queries |
| Raw Click Data (S3) | Archive of every raw click, fed straight from the stream |
| Spark + cron | Recounts the raw clicks on a schedule |
| Reconciliation Worker | Compares batch and stream counts and fixes the OLAP DB when they differ |
| Analytics Service | Serves advertiser queries from the OLAP DB |

### The whole flow, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant AP as Ad Placement Service
    participant CP as Click Processor
    participant C as Cache
    participant K as Kinesis
    participant F as Flink
    participant O as OLAP DB
    participant A as Analytics Service
    B->>AP: load page
    AP-->>B: ad with signed impression ID
    B->>CP: GET /click with adId and impression ID
    CP->>CP: verify HMAC signature
    CP->>C: impression ID seen before?
    alt new impression
        CP->>K: write click event
        CP->>C: store impression ID with TTL
    else duplicate
        CP->>CP: ignore the click
    end
    CP-->>B: 302 redirect to advertiser site
    K->>F: stream click events
    F->>F: count per ad per minute
    F->>O: upsert minute totals
    A->>O: query metrics for an advertiser
    O-->>A: pre-counted rows
```

---

## More Follow-up Questions *(extra)*

**How would you count unique users, not just clicks?**
Exact distinct counts don't add up across minutes or partitions. Use a **HyperLogLog** sketch per ad per minute. It's a tiny data structure that estimates distinct counts within about 1% and can be merged, so minute sketches roll up into hourly and daily ones.

**What happens to clicks that arrive very late?**
Flink's watermark closes the window after an allowed delay. Anything later can go to a side output and be applied as a correction, or simply be left for the reconciliation job to fix.

**Kafka or Kinesis?**
Either works. Kinesis is fully managed and simple on AWS but has per-shard limits. Kafka gives more control and higher per-partition throughput but needs more running (or a managed service like MSK or Confluent Cloud).

**Which OLAP database?**
Druid and ClickHouse are built for fast, high-concurrency dashboards on fresh data. Snowflake, BigQuery and Redshift are easier to run but tuned more for analysts than for many advertisers hitting dashboards at once.

**What if the Click Processor is slow and the redirect lags?**
The only work on the user's path is a signature check, a cache lookup and a stream write. All are a few milliseconds. If the stream is briefly unavailable, buffer locally or return the redirect anyway and retry the write, depending on how much loss you can tolerate.

**What if the dedup cache goes down?**
A replica takes over. In the worst case we fail open: accept clicks without dedup for a short time, and let reconciliation remove duplicates later. Failing closed would lose real clicks, which is worse.

**How does reconciliation fix the OLAP DB without fighting Flink?**
Only reconcile windows that are fully closed, for example anything older than an hour. Write corrections as overwrites of the minute rows, then rebuild the affected roll-ups.

**How would you add more dimensions like country or device?**
Add them to the click event, include them in the Flink grouping key, and add them as columns in the OLAP table. This is exactly why we chose OLAP over a time series database.

---

## What is Expected at Each Level?

**Mid-level (E4).** Mostly breadth, about 80% breadth and 20% depth. A high-level design that meets the requirements, even if some components are abstractions you only know on the surface. Expect questions on what each box does. You should drive the early part, and it's fine if the interviewer drives the later deep dives. For this problem, you should see the need to **pre-aggregate** and propose at least the **batch processing** solution. You should also handle follow-up questions on idempotency and database choice reasonably well.

**Senior (E5).** About 60% breadth, 40% depth. Move quickly through the high-level design and spend the time on scaling, cutting click-to-query delay, and fault tolerance. Know how a MapReduce batch job works and, roughly, how Flink does real-time processing. Justify your technology choices and explain trade-offs. Ideally, you see the need for real-time processing and can compare it with batch. A fully fault-tolerant design isn't required. Picking a couple of the deep dives and doing them well is enough.

**Staff+ (E6+).** About 40% breadth, 60% depth. Breeze through the basics and spend time on what's interesting. Weigh batch against streaming clearly, propose a fault-tolerant design, and discuss the trade-offs of different databases and storage strategies. Be proactive: spot problems before you're asked. The interviewer should only need to focus the discussion, not steer it. You may choose different deep dives than these four, but you should go deep on the ones you pick and ideally teach the interviewer something new from your experience.

---

## Common Mistakes

- Storing raw clicks and running `GROUP BY` on every dashboard query.
- Redirecting on the client, so clicks can bypass tracking.
- No buffer between the Click Processor and storage, so spikes cause lost clicks.
- Partitioning by `AdId` and forgetting about hot ads.
- Deduplicating inside Flink, where duplicates across a minute boundary slip through.
- Deduplicating on `userId` + `adId`, which breaks retargeting.
- Trusting impression IDs without signing them.
- Writing to the dedup cache before the stream, which can drop real clicks.
- Proposing Flink checkpointing out of habit without asking if a 1-minute window needs it.
- *(extra)* Treating streaming as automatically correct, with no reconciliation against the raw data.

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
