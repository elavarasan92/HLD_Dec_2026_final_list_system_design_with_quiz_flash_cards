# System Design Interview Notes: All Topics (Recap)

> All 21 topics in one file. Each topic still has its own file in its folder. The full version of everything is in [00-all-topics-detailed.md](00-all-topics-detailed.md).

## Index <a id="index"></a>

1. [Design an Online Judge (LeetCode): Quick Recap](#topic-online-judge) ([own file](01-online-judge-recap.md))
2. [Design a Web Crawler: Quick Recap](#topic-web-crawler) ([own file](02-web-crawler-recap.md))
3. [Design an Ad Click Aggregator: Quick Recap](#topic-ad-click-aggregator) ([own file](03-ad-click-aggregator-recap.md))
4. [Design Proximity Search (Nearby Places): Quick Recap](#topic-proximity-search) ([own file](04-proximity-search-recap.md))
5. [Design Netflix (OTT Video Streaming): Quick Recap](#topic-netflix) ([own file](05-netflix-recap.md))
6. [Design an E-commerce Platform (Amazon): Quick Recap](#topic-ecommerce-amazon) ([own file](06-ecommerce-amazon-recap.md))
7. [Design Google Docs (Collaborative Editing): Quick Recap](#topic-google-docs) ([own file](07-google-docs-recap.md))
8. [Design WhatsApp: Quick Recap](#topic-whatsapp) ([own file](08-whatsapp-recap.md))
9. [Design a Distributed Cache (Redis-like): Quick Recap](#topic-distributed-cache) ([own file](09-distributed-cache-recap.md))
10. [Design a Distributed Task (Job) Scheduler: Quick Recap](#topic-task-scheduler) ([own file](10-task-scheduler-recap.md))
11. [Design Dropbox: Quick Recap](#topic-dropbox) ([own file](11-dropbox-recap.md))
12. [Design a Distributed Logging System: Quick Recap](#topic-logger-system) ([own file](12-logger-system-recap.md))
13. [Design BookMyShow (Movie Ticket Booking): Quick Recap](#topic-bookmyshow) ([own file](13-bookmyshow-recap.md))
14. [Design a Multi-Tenant SaaS Platform: Quick Recap](#topic-multi-tenant-saas) ([own file](14-multi-tenant-saas-recap.md))
15. [Design a News Feed (Facebook-style): Quick Recap](#topic-news-feed) ([own file](15-news-feed-recap.md))
16. [Design a Notification System: Quick Recap](#topic-notification-system) ([own file](16-notification-system-recap.md))
17. [Design an Order Management System: Quick Recap](#topic-order-management-system) ([own file](17-order-management-system-recap.md))
18. [Design a Distributed Rate Limiter: Quick Recap](#topic-rate-limiter) ([own file](18-rate-limiter-recap.md))
19. [Design Uber: Quick Recap](#topic-uber) ([own file](19-uber-recap.md))
20. [Design a URL Shortener (Bitly): Quick Recap](#topic-url-shortener) ([own file](20-url-shortener-recap.md))
21. [Design YouTube: Quick Recap](#topic-youtube) ([own file](21-youtube-recap.md))

---

## 1. Design an Online Judge (LeetCode): Quick Recap <a id="topic-online-judge"></a>

> A 5-minute refresher. Full walkthrough: [01-online-judge-detailed.md](01-online-judge-detailed.md). Based on [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/leetcode) ([video](https://youtu.be/1xHADtekTNg)).

### The story in 30 seconds

This is a **small** system, so we keep it simple: one **Primary Server** and **DynamoDB**, with test cases nested inside each Problem. When a user submits code, we never run it on our server. It goes on an **SQS queue**, a **worker** picks it up and runs it in a **locked-down container** for that language (no network, CPU and memory caps, timeout, seccomp). The client **polls** `GET /check/:id` every second for the result. Competition rankings live in a **Redis sorted set** that's updated on each passing submission, and clients poll it every 5 seconds. Each problem has **one set of serialised test cases**, and every language has a **harness** that turns them into real objects.

### Requirements

**Functional.** Users should be able to:

1. View a list of coding problems.
2. View a problem and write a solution in several languages.
3. Submit their solution and get feedback quickly.
4. View a live leaderboard during a competition.

*Out of scope:* auth and profiles, payments, analytics, social features.

**Non-functional.** The system should:

1. Favour availability over consistency.
2. Run user code with isolation and security.
3. Return submission results within 5 seconds.
4. Scale to competitions with 100,000 users.

*Out of scope:* fault tolerance, secure purchases, CI/CD, backups.

### Numbers worth remembering

- **A few hundred thousand users, about 4,000 problems.** Small. Don't over-engineer.
- A competition is **90 minutes, 10 problems, up to 100k users**. Rank by problems solved, then by earliest finish.
- Peak of **10k submissions x ~100 tests x up to 100 ms = ~100,000 CPU-seconds**. Clearing that in a minute needs **~1,667 cores**, which is why a bigger machine won't do.
- Leaderboard poll every **5 s**. Result poll every **1 s**. Timeout per run about **5 s**.

### Entities and API

**Problem**, **Submission**, **Leaderboard**.

```text
GET  /problems?page=1&limit=100                   -> Partial<Problem>[]
GET  /problems/:id?language={language}            -> Problem
POST /problems/:id/submit    { code, language }   -> Submission
GET  /leaderboard/:competitionId?page=1&limit=100 -> Leaderboard
GET  /check/:id                                   -> Submission or "processing"
```

The last endpoint arrives in the scaling deep dive. Never trust the client: the user comes from the session or JWT, and the server sets `submittedAt`.

### High-level design, step by step

1. **List problems.** Client, then API Server, then DynamoDB. Return one page with summary fields only.
2. **View a problem.** `GET /problems/:id` returns the statement and the stub for the chosen language. The client uses the Monaco editor.
3. **Submit.** Never run code on the API server. Options are a VM (safe but heavy), a container (light and fast) or a serverless function (auto-scales but has cold starts). We pick **containers, one image per language**. The server sends the code to the right container, saves the Submission and returns the result.
4. **Leaderboard.** Simple version: query passing submissions for the competition, group by user, count distinct problems, sort, and let the client poll every 5 s. Works, but hammers the database.

### Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>- Simple Monaco IDE"]
    PS["Primary Server"]
    REDIS[("Redis<br/>Leaderboard Sorted Set")]
    DB[("Primary DB<br/>(DynamoDB)<br/>Problem, Submissions")]
    Q[["AWS SQS"]]
    W["Worker"]
    subgraph FARGATE["AWS Fargate"]
        JAVA["Java Runtime Service"]
        PY["Python Runtime<br/>Service"]
        JS["Javascript Runtime<br/>Service"]
        XR["X Runtime Service"]
    end
    SEC["Security<br/>- Docker for isolation<br/>- Read only filesystem (writes to tmp)<br/>- CPU and memory bounds<br/>- Explicit timeout per execution<br/>- VPC for network controls<br/>- No system calls (seccomp)"]
    BOX["On the box<br/>- Configured with necessary runtime environments<br/>- Test harnesses<br/>- Existing data structures and language dependencies"]
    C -->|"GET /problems<br/>GET /problem/:id<br/>POST /problems/:id/submit<br/>GET /leaderboard/:compId<br/>GET /check/:id"| PS
    PS --> DB
    PS --> REDIS
    PS --> Q
    Q --> W
    W --> FARGATE
    W -->|"Write Submission Data"| PS
    SEC --- FARGATE
    BOX --- FARGATE
```

### Deep dives: bad, good, great

**1. Running user code safely.**
- Containers alone aren't enough. Add a **read-only filesystem** (writes go to a temp folder), **CPU and memory limits**, an **explicit timeout** (~5 s), **no network** (VPC rules) and **seccomp** to block dangerous system calls. One sentence covering these is usually enough in the interview.

**2. Efficient leaderboard.**
- *Bad:* run the group-and-sort query on every poll. 100k users every 5 s will flatten the database.
- *Good:* cache the leaderboard in Redis and rebuild it every ~30 s. Less load, but up to 30 s stale.
- *Great:* **Redis sorted set** per competition, updated on every passing submission. `ZADD` to update, `ZRANGE ... REV WITHSCORES` for the top N. Clients poll every 5 s. WebSockets would be overkill.

**3. Scaling to 100k-user contests.**
- *Bad:* a bigger machine. You'd need ~1,667 cores, and it sits idle most of the time.
- *Good:* scale each language's containers horizontally with auto-scaling (ECS). Risk: paying for too many.
- *Great:* add **SQS** in front of the containers. It soaks up spikes and allows **retries** if a container dies. Submit is now asynchronous, so the client polls `GET /check/:id` every second, which is exactly what LeetCode does. Arguably overkill at this scale, and that's worth saying.

**4. Running test cases in any language.**
- One set of test cases per problem, stored as **serialised data** (a tree as a level-order list, for example). Each language has a **test harness** that turns that data into real objects, calls the user's function and compares the output. Each container ships with its runtime, the harness and the data-structure classes.

### Things worth saying out loud

- "This system is small, so I'll start with one server and only add pieces when a requirement forces it."
- "I'd never run user code on the API server. It goes in a container with no network, resource limits and a timeout."
- "Containers share the host kernel, so we lock them down with seccomp and a read-only filesystem."
- "A Redis sorted set keeps the leaderboard sorted all the time, so reading the top 100 is instant."
- "WebSockets would work, but polling every 5 seconds is simpler and good enough here."
- "A queue is arguably overkill at this scale. I'd still add it for retries and to buffer contest spikes."
- "We write test cases once, in a language-neutral format, and give each language a harness to read them."

### Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| "Run" vs "Submit"? | Same pipeline with sample tests only, on a lower-priority queue |
| Container start-up time? | Keep a warm pool per language and reset containers between runs |
| Fair time limits across languages? | Give each language its own limit |
| Ranking in one number? | Score = solved x a big constant, minus time to finish |
| Redis lost mid-contest? | Rebuild the sorted set from submissions in the database |
| Problem with many valid answers? | A per-problem checker instead of a plain equality check |
| Cheating? | Hidden tests, server-set timestamps, rate limits, plagiarism check afterwards |

### What's expected at each level

- **Mid-level:** clear API and data model, a working design, and knowing user code must be isolated (container, VM or serverless).
- **Senior:** move fast through the basics, then go deep on safe code execution, compare container vs VM vs serverless, and explain how test cases actually run.
- **Staff+:** rarely asked. Drive the whole conversation and land a simple design with no over-engineering but a clear path to scale.

### Red flags

Running user code on the API server. A container with default settings called a sandbox. `userId` or timestamps from the client. Querying the database on every leaderboard poll. Microservices and WebSockets for a small system. "A bigger machine" as the scaling plan. Test cases written separately per language.

[Back to index](#index)

---

## 2. Design a Web Crawler: Quick Recap <a id="topic-web-crawler"></a>

> A 5-minute refresher. Full walkthrough: [02-web-crawler-detailed.md](02-web-crawler-detailed.md). Based on [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/web-crawler) ([video](https://youtu.be/1xHADtekTNg)).

### The story in 30 seconds

Seed URLs go on a **Frontier Queue (SQS)**. **Crawlers** take a URL, check **robots.txt** and a per-domain **rate limiter** in Redis, resolve DNS (cached), fetch the page and save the raw HTML to **S3**. The queue only carries a URL id, and the details live in a **Metadata DB**. A **Parsing Queue** feeds **Parsing Workers** that skip duplicate content by hash, save the text to S3 and put new links back on the frontier. Failed fetches retry with **exponential backoff** using SQS visibility timeouts, and give up into a **DLQ** after 5 tries. About **8 big machines** crawl **10B pages** in **under 5 days**.

### Requirements

**Functional.** The system should:

1. Crawl the web starting from a given set of seed URLs.
2. Extract text from each page and store it for later processing.

*Out of scope:* training the LLM, images and video, JavaScript-rendered pages, pages behind a login.

**Non-functional.** The system should be:

1. Fault tolerant: resume without losing progress.
2. Polite: follow robots.txt and don't overload sites.
3. Efficient: finish in under 5 days.
4. Scalable: handle 10B pages.

*Out of scope:* security, cost, legal compliance.

### Numbers worth remembering

- **10B pages**, **2 MB per page** (worst case, HTML alone is about 30 KB), done in **5 days**.
- One 200 Gbps machine: about **12,500 pages per second** in theory, about **3,750** at 30% use. That's **~31 days** alone, so **8 machines take ~3.9 days**.
- Politeness: **1 request per second per domain**. We still hit thousands of pages per second because we crawl millions of domains at once.
- Retry **5 times**, then DLQ. Max crawl **depth of 15 to 20** link hops.
- DNS ate up to **70%** of thread time in the Mercator crawler.

### Interface and data flow

**Input:** seed URLs. **Output:** text extracted from web pages.

1. Take a URL from the frontier and resolve its IP with DNS.
2. Fetch the HTML.
3. Extract the text.
4. Store the text.
5. Add the page's links to the frontier.
6. Repeat.

*(extra)* Entities if asked: **URL**, **Domain**, **Raw HTML**, **Text data**.

### High-level design, step by step

1. **Crawl from seeds.** Seed URLs go on the Frontier Queue. A Crawler takes a URL, resolves DNS, fetches the page and puts the links it finds back on the queue.
2. **Extract and store text.** The same Crawler extracts the text and writes it to S3. Simple, but one failure loses everything and nothing stops us hammering a site.

### Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    FQ[["Frontier Queue (SQS)"]]
    DLQ[["DLQ"]]
    CR["Crawler<br/>- fetch &store<br/>webpage"]
    RD[("Rate<br/>limiter &<br/>DNS Cache<br/>- Just use same Redis<br/>cluster")]
    DNS["DNS"]
    WP["Webpage"]
    S3[("S3 HTML<br/>Data")]
    subgraph META["URL Metadata"]
        URL["URL<br/>- id<br/>- url<br/>- s3Link<br/>- lastCrawlTime<br/>- hash (GSI)<br/>- depth"]
        DOM["Domain<br/>- domain<br/>- lastCrawlTime<br/>- robots"]
    end
    PQ[["Parsing Queue (SQS)"]]
    PW["Parsing worker<br/>- check hash first"]
    FQ --> CR
    CR -.->|"Retry on failure<br/>w/ backoff"| FQ
    FQ --> DLQ
    CR --> RD
    CR --> DNS
    CR --> WP
    CR -->|"Save raw HTML"| S3
    CR -->|"Update URL status"| META
    CR --> PQ
    PQ -->|"Fetch s3 url"| PW
    PW -->|"1. Download HTML from S3<br/>2. Save parsed text to S3"| S3
    PW --> META
    PW -->|"Put extracted Urls<br/>back on the queue"| FQ
```

### Deep dives: bad, good, great

**1. Fault tolerance.**
- First, **split the crawler into stages**: a Crawler that fetches and saves raw HTML, and a Parsing Worker that extracts text and links. A queue sits between them. Put only the URL id on the queue, never the HTML. Bonus: we can re-parse later without refetching.
- *Bad:* retry with an in-memory timer. It dies with the crawler, and a few seconds is rarely enough.
- *Good:* a Kafka retry topic where each message carries its next retry time. Works, but we build and run it ourselves.
- *Great:* **SQS visibility timeout**. On failure, `ChangeMessageVisibility` based on `ApproximateReceiveCount` gives exponential backoff. A redrive policy sends the message to a **DLQ after 5 tries**.
- Crawler crash: the message stays in the queue (uncommitted Kafka offset, or SQS visibility timeout runs out), so another crawler picks it up.

**2. Politeness.**
- Store each domain's parsed **robots.txt** in a Domain table. If a URL is disallowed, ack it and move on.
- Respect `Crawl-delay` with the domain's last crawl time. If it's too soon, push the message back with `ChangeMessageVisibility` (not `DelaySeconds`, which only works on new messages).
- Stop two crawlers hitting one domain at once with a Redis `SET NX` lock whose TTL equals the crawl delay.
- **1 request per second per domain** with a sliding-window limiter in Redis, plus **jitter** so waiting crawlers don't all retry at the same moment.

**3. Scale and efficiency.**
- **Crawlers:** I/O bound. 8 network-optimised machines at 30% of 200 Gbps finish in about 3.9 days.
- **Parsing Workers:** autoscale on Parsing Queue length (Lambda, Fargate).
- **DNS:** cache lookups and round-robin across **several DNS providers**.
- **URL dedup:** check the Metadata DB before enqueuing.
- **Content dedup.** *Good:* store the content hash with an index (GSI). Simple, and the author's actual pick. *Great:* a **Bloom filter** in RedisBloom. Fast, but can give false positives and is probably overkill.
- **Crawler traps:** store `depth` (link hops from the seed) and stop past 15 to 20.

### Things worth saying out loud

- "This is a data-processing problem, so I'll start with the system interface and the data flow, not a user API."
- "Break it into pipeline stages so a failed fetch doesn't throw away other work."
- "The queue carries a URL id. Big payloads go to S3."
- "SQS visibility timeouts give us retries with backoff and politeness delays almost for free."
- "Each domain gets at most one request a second, but we crawl millions of domains in parallel."
- "Don't forget DNS. Cache it, and use more than one provider."
- "A hash index is enough for dedup. A Bloom filter works, but it's probably overkill."
- "I'll leave scaling for last, once I can see the whole pipeline."

### Quick follow-up answers

| Question | Short answer |
|---|---|
| JavaScript-rendered pages? | Render them in a headless browser like Puppeteer |
| Monitoring? | Datadog or New Relic on crawlers and parsers, with alerts |
| Huge files? | HTTP `HEAD` first, skip if `Content-Length` is over ~10 MB |
| Continuous re-crawling? | Add a URL Scheduler that picks URLs from the Metadata DB by last crawl time and popularity |
| Priority crawling? | Several SQS queues by priority, poll the high one first. In Kafka, one topic per priority |
| *(extra)* Same page, different URLs? | Normalise URLs and honour `rel="canonical"` before deduping |
| *(extra)* Near-duplicate pages? | SimHash or MinHash fingerprints |

### What's expected at each level

- **Mid-level:** the data flow, a working simple design, and the basics of politeness and robots.txt. Some idea of scaling.
- **Senior:** a quick high-level design, then real detail on politeness and robots.txt, and on scaling to finish in 5 days, with clear trade-offs.
- **Staff+:** deep on three or more areas, raise problems before you're asked, and bring real-world experience.

### Red flags

One crawler doing everything. HTML on the queue. In-memory retry timers. Ignoring robots.txt or rate limiting per crawler instead of per domain. No jitter. Forgetting DNS. Deduping only by URL. No depth limit for crawler traps.

[Back to index](#index)

---

## 3. Design an Ad Click Aggregator: Quick Recap <a id="topic-ad-click-aggregator"></a>

> A 5-minute refresher. Full walkthrough: [03-ad-click-aggregator-detailed.md](03-ad-click-aggregator-detailed.md). Based on [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/ad-click-aggregator) ([video](https://youtu.be/Zcv_899yqhI)).

### The story in 30 seconds

The Ad Placement Service shows an ad with a **signed impression ID**. When the user clicks, the browser hits our **Click Processor**, which checks the signature, drops duplicates using a **cache**, writes the click to **Kinesis** and sends the user on with a **302 redirect**. **Flink** counts clicks per ad per minute as they flow by and writes the totals to an **OLAP database**, which advertisers query. Raw clicks are also archived to **S3**, and a **Spark** job recounts them on a schedule so a **Reconciliation Worker** can fix any mistakes. Everything is **partitioned by `AdId`**, with hot ads split further.

### Requirements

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

### Numbers worth remembering

- **10M active ads, 10k clicks per second at peak, ~1k on average, ~100M clicks a day.** It's a write-heavy problem.
- A 5-minute batch at peak is **3M events, ~300 MB**. One machine could handle it.
- A Kinesis shard takes **1 MB/s or 1,000 records/s**, so we need many shards.
- Dedup cache: **100M impression IDs x 16 bytes = ~1.6 GB**. Tiny.
- Stream retention: **7 days**. Worst-case loss if Flink dies: **about a minute** of counts, which we replay.

### Interface and data flow

**Input:** ad clicks from users. **Output:** click metrics for advertisers.

```text
GET /click?adId=...&impressionId=...   -> 302 redirect to the advertiser's URL
```

1. A user clicks an ad.
2. The click is tracked and stored.
3. The user is redirected.
4. Advertisers query aggregated metrics.

Entities that show up everywhere: **Advertisement** (AdId, RedirectUrl), **Click Event** (eventId, adId, userId, timestamp), **Aggregated Data** (AdId, Minute, Click Count).

### High-level design, step by step

1. **Redirect.** The ad links to our `/click` endpoint. The Click Processor records the click, looks up the `RedirectUrl` in the Ad DB, and returns a 302. A client-side redirect is simpler but lets users skip our tracking.
2. **Metrics.** Don't count raw rows on every query. Either batch it (Cassandra for raw events, Spark every few minutes, results into an OLAP DB) or, better, stream it (Kinesis into Flink, results into an OLAP DB). Advertisers query the pre-counted OLAP data through the Analytics Service.

### Final design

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

### Deep dives: bad, good, great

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

### Things worth saying out loud

- "This is a write-scaling problem. Reads from advertisers are tiny next to 10k clicks a second."
- "Do the expensive counting ahead of time so every dashboard query is cheap."
- "A server-side redirect means no click can bypass us."
- "Dedup has to happen before the stream, otherwise duplicates on either side of a minute boundary both get counted."
- "Write to the stream before the cache. A rare duplicate is fixable. A lost click isn't."
- "Do we really need checkpointing with 1-minute windows? We can just replay the stream."
- "Streaming for speed, batch for truth. That's a Lambda architecture."
- "OLAP over a time series database, because advertisers will want to slice by many dimensions."

### Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| Unique users? | HyperLogLog sketch per ad per minute, mergeable into hours and days |
| Very late clicks? | Side output from Flink, or let reconciliation fix them |
| Dedup cache goes down? | Replica takes over. Fail open and let reconciliation remove duplicates |
| Kafka or Kinesis? | Either. Kinesis is simpler on AWS, Kafka gives more control |
| Which OLAP DB? | Druid or ClickHouse for many concurrent dashboards, Snowflake or BigQuery for ease |
| New dimensions like country? | Add to the event, the Flink grouping key and the OLAP columns |

### What's expected at each level

- **Mid-level:** a working design, the need to pre-aggregate, and at least the batch solution. Handle questions on idempotency and database choice.
- **Senior:** a quick high-level design, then real-time versus batch, scaling and fault tolerance, with clear trade-offs. A couple of deep dives done well.
- **Staff+:** weigh batch against streaming in depth, propose a fault-tolerant design, discuss storage trade-offs, and raise problems before you're asked.

### Red flags

`GROUP BY` over raw clicks on every query. Client-side redirects. No stream buffer. Ignoring hot ads. Dedup inside Flink or on `userId` + `adId`. Unsigned impression IDs. Cache write before the stream write. Checkpointing proposed without thinking.

[Back to index](#index)

---

## 4. Design Proximity Search (Nearby Places): Quick Recap <a id="topic-proximity-search"></a>

> A 5-minute refresher. Full walkthrough: [04-proximity-search-detailed.md](04-proximity-search-detailed.md). Based on [Interview With Bunny](https://www.interviewwithbunny.com/systemdesign/07) ([video](https://youtu.be/6K6ihHNkO_0)), with framing from Hello Interview's [Yelp breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/yelp) and [proximity search deep dive](https://www.hellointerview.com/learn/system-design/deep-dives/proximity-search).

### The story in 30 seconds

A user sends their location and a radius. A normal database index can't answer "what's near me", because it only sorts by one number and location has two. So we use a **spatial index** to get a small set of **candidates**, then compute the **exact distance** (Haversine) on just those and sort. For a Yelp-style product, **PostgreSQL + PostGIS** is the source of truth, **Elasticsearch** answers searches that mix location, text and filters, and **Redis** caches hot results. Changes flow from the database to Elasticsearch through **Kafka**. If the points **move** (drivers), they go in **Redis geo** instead.

### Requirements

**Functional.** Users should be able to:

1. Search for places near a location within a radius, optionally by category or name, sorted by distance.
2. View a place's details.

And business owners should be able to:

3. Add and update their places.

*Out of scope:* reviews and ratings, map view, recommendations, moving objects (covered as a follow-up).

**Non-functional.** The system should:

1. Return searches fast: under 500 ms end to end, geo lookup well under 100 ms.
2. Be highly available. Eventual consistency is fine.
3. Scale to ~100M daily users and ~10M places.
4. Return accurate distances.

*Out of scope:* GDPR, spam, monitoring, disaster recovery.

### Numbers worth remembering

- **~6k searches per second** on average, ~20k at peak. Writes are about one per second. Very read-heavy.
- **10M places at ~1 KB = ~10 GB.** Fits on one machine.
- **1 degree of latitude is about 111 km.** A degree of longitude shrinks toward the poles.
- **Earth radius 6,371 km** for Haversine, which is off by up to ~0.5%.
- **Geohash length 5 is about 4.9 km square, length 6 about 1.2 km by 0.6 km, length 7 about 150 m.**
- Rough query times: Redis geo a few ms, Elasticsearch 10–50 ms, PostGIS 50–100 ms on 10M rows.

### Entities and API

**Place**, **User**, **Owner**, **Location**.

```text
GET   /places/search?lat&lng&radius&category&query&cursor -> { places: Partial<Place>[], nextCursor }
GET   /places/:placeId                                    -> Place
POST  /places            { name, category, lat, lng, ... } -> Place
PATCH /places/:placeId   { name?, lat?, lng?, ... }        -> Place
```

Owner comes from the JWT. The server computes the geohash and caps the radius.

### High-level design, step by step

1. **Search.** Client → API Gateway → Search Service. It asks the database for places in the area, computes exact distance, sorts and returns a page.
2. **View.** A separate Place Service reads the place by ID. Separate because search traffic is much heavier.
3. **Add/update.** The Place Service validates coordinates, computes the spatial key and writes the row.

It works, but plain lat/lng columns mean scanning millions of rows per search. The deep dives fix that.

### Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>(iOS/Android/Web)"]
    O["Owner Client<br/>(Web)"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    SS["Search Service<br/>- Handles nearby search<br/>- Exact distance post-filter"]
    PS["Place Service<br/>- Handles view/add/update<br/>- Computes geohash and areas"]
    CACHE[("Redis Cache<br/>- Hot search results<br/>- TTL ~10 min")]
    ES[("Elasticsearch<br/>- geo_point + text + filters")]
    PG[("PostgreSQL + PostGIS<br/>- Source of truth")]
    K[["Kafka<br/>- place change events"]]
    IDX["Indexer<br/>- Updates Elasticsearch<br/>- Invalidates cache"]
    C --> GW
    O --> GW
    GW -->|"searchNearby()"| SS
    GW -->|"getPlace()<br/>addPlace()<br/>updatePlace()"| PS
    SS -->|"check cache first"| CACHE
    SS -->|"on miss"| ES
    PS --> PG
    PG -->|"CDC"| K
    K --> IDX
    IDX --> ES
    IDX -.->|"invalidate"| CACHE
```

### Deep dives

**1. Why a normal index fails.**
- *Bad:* scan every row and compute Haversine. A full table scan per search.
- *Good:* a bounding box on indexed lat and lng. Fewer distance checks, but the database still pulls a whole latitude strip.
- *Great:* a real spatial index. Either a **spatial tree** (quadtree, R-tree, BKD) or an **encoded key** (geohash, S2, H3). The index gives candidates, and an exact distance check finishes the job.

**2. The five options.**
- **Quadtree:** split busy squares into four, in memory. Under 1 ms, adapts to density, but one server and rebuilt on restart.
- **Geohash:** lat/long becomes a base-32 string, nearby places share a prefix, so a plain B-tree works. Always query **your cell plus 8 neighbours**, then filter by distance.
- **PostGIS:** `GEOGRAPHY` column, GiST (R-tree style) index, `ST_DWithin` for the radius. Exact distances, handles shapes. The source of truth.
- **Elasticsearch:** `geo_point` plus `geo_distance`, combined with text and filters in one query. Scales out. Eventually consistent.
- **Redis geo:** `GEOADD` and `GEOSEARCH`, geohash scores in a sorted set. A few ms. Best for moving points and hot data.

**3. Location plus text plus filters.**
- *Bad:* SQL `LIKE '%pizza%'`. No index, no relevance.
- *Good:* Elasticsearch, with the service writing to both stores. They drift apart when one write fails.
- *Great:* write only to PostgreSQL, stream changes through **Kafka** to an **Indexer** that updates Elasticsearch.

**4. Moving points (drivers).**
- *Bad:* update PostGIS or Elasticsearch on every ping. Their indexes hate constant updates.
- *Great:* **Redis geo** for live positions, sync to PostgreSQL every ~60 s. Remove silent drivers with a "last seen" sorted set.

**5. Latency at 20k searches per second.**
- *Bad:* every search hits Elasticsearch.
- *Good:* cache results in Redis. Round the location to a geohash cell for the key, or it never hits.
- *Great:* three tiers: Redis hot cache, Elasticsearch search, PostGIS source of truth. Invalidate cache on change, `LIMIT 20`, read replicas per region.

**6. Search by neighbourhood name.**
- *Good:* polygon search at query time with `ST_Contains`. Slow for complex shapes.
- *Great:* work out which areas a place is in when it's written, store the area IDs, filter by keyword.

**7. Sharding.**
- *Good:* by region. Simple, but uneven (New York vs Montana).
- *Great:* by geohash prefix with consistent hashing, and scatter-gather to every shard the circle touches near borders.

### Things worth saying out loud

- "A B-tree sorts by one number. Location has two, so a normal index only gives me a strip of the planet."
- "The spatial index just gives me candidates. I always finish with an exact distance check."
- "With geohash I query my cell plus its 8 neighbours, or I miss the place across the street."
- "Spatial trees are great for shapes. Encoded keys are great for lots of points, especially moving ones."
- "The database is the source of truth. Elasticsearch is a copy fed by change events."
- "Are these points static or moving? That changes the whole design."
- *(extra)* "Round the location before using it as a cache key, otherwise every user gets their own entry."

### Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| Map view as the user drags? | Bounding-box query (`geo_bounding_box`), cheaper than a radius |
| No results nearby? | Widen the radius step by step, up to the server cap |
| Rank by more than distance? | Take the top ~100 by distance, re-rank by rating and popularity |
| S2 or H3 instead of geohash? | S2 has even cell sizes on a sphere, H3 uses hexagons with equal-distance neighbours |
| Haversine accurate enough? | Within ~0.5%. Use PostGIS `GEOGRAPHY` if you need better |
| `GEORADIUS`? | Deprecated since Redis 6.2. Use `GEOSEARCH` |

### What's expected at each level

- **Mid-level:** a working design, explain why a normal index fails, and propose one real spatial index with the exact-distance filter.
- **Senior:** compare several index options with trade-offs, handle the geohash boundary problem, separate source of truth from search index, cover caching and sharding.
- **Staff+:** drive it, ask "static or moving?" early, reason about hot spots, cross-shard searches and cache keys that actually hit.

### Red flags

A B-tree on lat/lng as the "spatial index". Haversine on every row. Querying one geohash cell. No exact-distance filter. One index for both drivers and restaurants. Dual writes to the database and Elasticsearch. Caching on raw coordinates. No radius cap.

[Back to index](#index)

---

## 5. Design Netflix (OTT Video Streaming): Quick Recap <a id="topic-netflix"></a>

> A 5-minute refresher. Full walkthrough: [05-netflix-detailed.md](05-netflix-detailed.md). Based on [Interview With Bunny](https://www.interviewwithbunny.com/systemdesign/04) ([video](https://youtu.be/NH-f955mvGg)). Diagram style from [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/youtube).

### The story in 30 seconds

A creator uploads a raw file. We store it in **S3** and drop an event on **Kafka**. Workers **transcode** it into several resolutions, **chunk** each one into short segments that start on a keyframe, and write a **manifest** that lists them all. When a viewer presses play, the **Play Service** checks their **subscription** and returns a signed manifest URL. From then on our servers are out of the picture: the player pulls segments from the nearest **CDN** edge and picks the resolution **segment by segment** based on its network speed. Search runs on **Elasticsearch**, kept in sync by **CDC**. Payments are the only strongly consistent part.

### Requirements

**Functional.** Users should be able to:

1. Create an account and subscribe to a plan.
2. Search for movies and shows by title or name.
3. Watch in a resolution that suits their device and network, with little or no buffering.

And content creators should be able to:

4. Upload movies and shows with their metadata.

*Out of scope:* recommendations, resume playback (a deep dive if time allows), offline downloads, live streaming.

**Non-functional.** The system should:

1. Scale to 200M users, 20M daily users and 10k titles of about an hour each.
2. Be highly available for browsing, search and metadata (eventual consistency is fine).
3. Be strongly consistent for subscriptions and payments.
4. Start video in 2 to 3 seconds and keep buffering to a minimum, even on a weak network.

*Out of scope:* DRM, monitoring, disaster recovery.

### Numbers worth remembering

- **About 40 GB per one-hour title** (original plus all versions). 10k titles is about **400 TB**.
- **2M concurrent viewers at 5 Mbps = 10 Tbps** at peak. This is the number that forces a CDN.
- Video metadata is tiny: **about 50 MB** in total.
- Bitrates: **4K about 20 Mbps, 1080p 8, 720p 5, 480p 2.5, 360p 1.**
- Segments are **2 to 10 seconds**. The player keeps **20 to 40 seconds** buffered.
- CDN: **about 95% hit rate**, **10 to 50 ms** on a hit, about 200 ms on a miss.
- Transcoding a long 4K movie: **30 to 60 minutes**, in parallel on GPU machines.

### Entities and API

**User**, **User Metadata**, **Video**, **Video Metadata & Static Image**, plus **Subscription/Plan** and **Payment**.

```text
POST /v1/users/register            { name, email, password }        -> { userId, token }
GET  /v1/subscription/plans                                          -> Plan[]
POST /v1/subscriptions             { planId, paymentDetails }        -> Subscription
POST /v1/videos                    { title, description, genre, ...} -> { videoId, uploadUrl }
GET  /v1/videos/search?q={name}&page={n}                             -> VideoSummary[]
GET  /v1/videos/{videoId}                                            -> Video
GET  /v1/videos/{videoId}/play                                       -> { manifestUrl, resumeFrom? }
POST /v1/videos/{videoId}/progress { positionSeconds, deviceId }     -> 204
```

Video segments are not an API call. The player downloads them from the CDN. Never trust the client: the user comes from the token, and the price comes from the plan.

### High-level design, step by step

1. **Subscribe.** The User Service registers users (bcrypt passwords). The Subscription Service checks the plan, the Payment Service charges through a gateway, and we save an ACTIVE subscription with an end date.
2. **Upload.** The Uploader saves the raw file to S3 and the metadata as PROCESSING. The Video Encoder transcodes, the Chunker splits into segments and writes manifests, then saves the manifest URL and marks the title COMPLETED.
3. **Search.** The Search Service looks up titles in the Video Metadata DB and returns partial records.
4. **Watch.** The Play Service checks the subscription and returns the manifest URL. The player fetches the manifest, picks a resolution and downloads segments, switching up or down as the network changes.

### Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>(Web, Mobile, TV)<br/>- Picks resolution per segment"]
    CC["Content Creator<br/>Client"]
    CDN["CDN<br/>- Manifest file<br/>- Video chunks"]
    GW["Load Balancer +<br/>API Gateway<br/>- Routing<br/>- Rate Limiting<br/>- Authorization & Authentication"]
    US["User Service"]
    SR["Search Service"]
    PL["Play Service<br/>- Checks subscription<br/>- Returns manifest URL"]
    SS["Subscription Service"]
    PS["Payment Service"]
    PG["Payment Gateway"]
    PDB[("Payment DB")]
    KS[["Kafka<br/>subscription events"]]
    CO["Consumer"]
    NS["Notification Service"]
    UP["Uploader"]
    KV[["Kafka<br/>for video processing"]]
    VE["Video Encoder"]
    CH["Chunker"]
    S3[("S3<br/>- video files<br/>- image files")]
    ES[("Elastic Search")]
    R[("Redis<br/>- search cache<br/>- watch progress")]
    WH[("Watch History<br/>(Cassandra)")]
    UDB[("User DB (MySQL)<br/>User, Plan, Subscription")]
    VDB[("Video Metadata DB<br/>(MongoDB)")]
    C -.->|"manifest + chunks"| CDN
    CDN -.->|"in case of miss"| S3
    C --> GW
    CC --> GW
    GW --> US
    GW --> SR
    GW --> PL
    GW --> SS
    GW --> UP
    US --> UDB
    SR --> R
    SR --> ES
    VDB -->|"CDC"| ES
    PL --> R
    PL --> VDB
    PL --> UDB
    R -->|"batch"| WH
    SS --> PS
    PS --> PG
    PS --> PDB
    SS --> KS
    KS --> CO
    CO --> UDB
    KS --> NS
    UP --> S3
    UP --> VDB
    UP --> KV
    KV --> VE
    VE --> CH
    CH --> S3
    CH -->|"save the manifest file"| VDB
```

### Deep dives: bad, good, great

**1. Smooth playback when the network changes.**
- *Bad:* one big file per title. One quality, hard to seek, stalls on a weak network.
- *Good:* chunk into segments at one quality. Easy seeking, but one size doesn't fit every device or network.
- *Great:* **adaptive bitrate (HLS or DASH)**. Every resolution chunked at the same boundaries, each segment starting on a **keyframe**, and a master manifest listing them. The player measures speed and buffer and picks the resolution for each next segment. HLS (`.m3u8`, `.ts`) for Apple, DASH (`.mpd`, `.m4s`) for the rest.

**2. Delivering video worldwide.**
- *Bad:* serve segments from one S3 bucket. Slow far away, and it can't push 10 Tbps.
- *Good:* a **CDN** in front, with signed URLs that expire after about 4 hours. First viewer per region pays the miss, and launches stampede the origin.
- *Great:* **multi-tier CDN**: origin shield to collapse misses, pre-warm new releases, regional S3 buckets, long cache times with LRU. About 95% of requests never reach S3.

**3. Processing uploads.**
- *Bad:* transcode inside the upload request. Times out, and a crash loses everything.
- *Good:* multipart upload to S3, then a `video.uploaded` event on a queue for a worker. One worker doing everything is slow.
- *Great:* **parallel pipeline**: one job per resolution on GPU spot instances, auto-scaled on queue depth, safe to retry, status tracked on the title.

**4. Search.**
- *Bad:* `LIKE '%...%'` on the metadata DB. Full scan, no typos, no ranking.
- *Good:* Elasticsearch, written to by the app. Dual writes drift.
- *Great:* **Elasticsearch fed by CDC through Kafka**, title boosted, sorted by popularity, popular queries cached in **Redis** for 10 minutes. Under 100 ms.

**5. Subscriptions and payments.**
- *Bad:* trust the client's "payment done".
- *Good:* charge inside the request. Breaks on 3-D Secure, crashes and retries.
- *Great:* **payment intent plus a signed webhook**, idempotency check on `paymentId`, subscription and payment saved in one transaction, then `subscription.created` on Kafka for the user record and emails. 7-day grace period on failed renewals.

**6. Resume where you left off.**
- *Bad:* write every 10-second heartbeat to PostgreSQL (about 200k writes per second at peak).
- *Good:* write straight to Cassandra. Handles it, but every heartbeat is a disk write.
- *Great:* **Redis** holds the latest position (TTL 7 days), batched into **Cassandra** every 60 seconds. Play reads Redis for `resumeFrom`.

### Things worth saying out loud

- "Our servers never send video. They hand out a manifest, and the player pulls segments from the CDN."
- "10 Tbps at peak means the CDN isn't an optimisation, it's the only way this works."
- "Adaptive streaming switches quality at segment boundaries, so every segment must start on a keyframe."
- "Transcoding is slow and heavy, so it's always asynchronous and queue-based."
- "Everything can be eventually consistent except money. Subscriptions and payments get a transaction and an idempotent webhook."
- "The metadata DB is the source of truth. Search is a copy kept in sync by CDC."
- *(extra)* "Netflix runs its own CDN, Open Connect, with cache boxes inside internet providers."

### Quick follow-up answers

| Question | Short answer |
|---|---|
| Piracy? | DRM (Widevine, FairPlay, PlayReady), license server checks the subscription, signed URLs, watermarks |
| Cut costs? | High CDN hit rate, H.265 or AV1, 4K only for popular titles, storage tiers for old titles, spot instances |
| New season launch? | Pre-warm the CDN, scale ahead, preload the next episode's first segments |
| Screen limits? | Count active sessions per user on play, compare with the plan's `max_screens` |
| Region outage? | Multi-region replicas, DNS failover, the CDN keeps serving cached segments |
| Live streaming? *(extra)* | Encode and chunk continuously, shorter segments, a manifest that keeps changing |

### What's expected at each level *(extra)*

- **Mid-level:** a working high-level design that keeps video bytes off the API servers, and knowing that videos are transcoded and chunked.
- **Senior:** quick high-level design, then deep on at least two of adaptive streaming, CDN, the transcoding pipeline and search, plus a correct payment flow.
- **Staff+:** deep on three or more areas, raise bandwidth, launch-day and consistency problems before being asked, and talk about cost.

### Red flags

Streaming video through the app servers. Transcoding synchronously. No keyframe alignment. A single resolution. Heartbeats straight into a relational database. `LIKE` for search. Trusting the client about payments or `userId`.

[Back to index](#index)

---

## 6. Design an E-commerce Platform (Amazon): Quick Recap <a id="topic-ecommerce-amazon"></a>

> A 5-minute refresher. Full walkthrough: [06-ecommerce-amazon-detailed.md](06-ecommerce-amazon-detailed.md). Based on [Interview With Bunny](https://www.interviewwithbunny.com/systemdesign/03) ([video](https://youtu.be/-wJuExkI97s)).

### The story in 30 seconds

Users search in **Elastic Search**, which is kept in sync with the **MongoDB** product catalog through **CDC**. Product pages come from MongoDB (cached in Redis), with images on **S3 + CDN**. The cart lives in **Postgres**, cached in Redis. At checkout we take a **Redis lock** per product, check stock with `SELECT ... FOR UPDATE`, and **reserve** it (`reserved_qty`) instead of deducting. The order is created as `PENDING_PAYMENT`. Payment uses the `orderId` as an **idempotency key**, and the gateway's **webhook** confirms it. Only then do we deduct stock. Everything after payment flows through **Kafka** events.

### Requirements

**Functional.** Users should be able to:

1. Search for products by title or name.
2. View product details: description, images, available quantity, reviews.
3. Pick a quantity and add items to the cart.
4. Check out and pay.
5. Check the status of their order.

And the system should:

6. Handle limited-stock items without overselling.

*Out of scope:* writing reviews, seller tools, recommendations, returns, warehouse logistics.

**Non-functional.** The system should:

1. Search in under 500 ms, with filters.
2. Be highly available for browsing and strongly consistent for ordering.
3. Never oversell stock.
4. Charge each order exactly once.
5. Handle 10M MAU, 100M+ products and 100K searches per second at peak.

*Out of scope:* security and fraud, monitoring, CI/CD.

### Numbers worth remembering

- **10 orders/s** normally, **~100/s** in sales. **100K searches/s** at peak. Reads beat writes by about **10,000 to 1**.
- Catalog **~500 GB** (100M products at ~5 KB). Search index **~300 GB**. Orders **~200 GB a year**.
- Redis lock TTL **30 s** (the whiteboard says 1 min). Unpaid reservations released after **5–15 min**.
- CDC lag to search **1–2 s**. Cache TTLs: search **10 min**, product **30 min**, inventory **5 min**, cart **7 days**.

### Entities and API

**User**, **Product**, **Cart**, **Order**, **Checkout** (plus **Inventory** and **Payment** in the design).

```text
GET   /v1/product/search?q={term}        -> List<ProductSummary> (paginated)
GET   /v1/product/{productId}            -> Product
POST  /v1/cart/add      { productId, qty }       -> cartId
GET   /v1/cart/{userId}                  -> Cart
POST  /v1/checkout      { cartId, ... }          -> orderId
POST  /v1/payment       { orderId }              -> paymentUrl
GET   /v1/status/{orderId}               -> OrderStatus
POST  /webhooks/payment (from the gateway, signed)
```

Never trust the client. Prices come from the server, not the checkout body, and the user comes from the login token.

### High-level design, step by step

1. **Search.** Client → API Gateway → Search Svc → Elastic Search. The index is a copy of the Product DB, fed by CDC.
2. **Product details.** Product Svc reads the MongoDB document. Images come from S3 through a CDN.
3. **Cart.** Cart Svc upserts items into Postgres. Adding to the cart doesn't hold stock.
4. **Checkout and pay.** Checkout locks each product in Redis, checks and reserves stock in the Inventory DB, creates the order as `PENDING_PAYMENT`, and releases the locks. Payment Svc creates the charge with the gateway. The webhook confirms it, and we deduct stock and clear the cart.
5. **Order status.** Payment and warehouse events go to Kafka. A consumer updates the Order DB and triggers notifications. Order Status Svc serves `GET /v1/status/{orderId}`.

### Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Clients<br/>(Web / iOS / Android)"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    US["User Svc"]
    SS["Search Svc"]
    PS["Product Svc"]
    CS["Cart Svc"]
    OSS["Order Status Svc"]
    CO["Checkout<br/>- Orchestrates stock check,<br/>order creation and payment"]
    IS["Inventory Svc"]
    PAY["Payment Svc"]
    PG["Payment Gateway"]
    UDB[("User DB<br/>MySQL")]
    RS[("Redis<br/>- Search cache")]
    ES[("Elastic Search")]
    S3[("S3<br/>- images")]
    PDB[("Product DB<br/>MongoDB (DocumentDB)")]
    SK[["Sync Kafka<br/>(CDC)"]]
    CDB[("Cart DB<br/>Postgres")]
    RI[("Redis<br/>- Inventory cache")]
    IDB[("Inventory DB<br/>Postgres<br/>Qty-source of truth")]
    LOCK[("Redis Lock")]
    ODB[("Order DB<br/>MySQL")]
    K[["Kafka"]]
    CON["Consumer"]
    PAYDB[("Payment DB")]
    NS["Notification System"]
    C --> GW
    GW --> US
    GW --> SS
    GW --> PS
    GW --> CS
    GW --> OSS
    GW --> CO
    US --> UDB
    SS --> RS
    SS --> ES
    PS --> PDB
    PS --> S3
    PDB -.->|"CDC"| ES
    CS --> CDB
    OSS --> ODB
    CO -->|"acquire lock on items in cart"| LOCK
    CO -->|"check the stock availability<br/>before checkout"| IS
    CO --> ODB
    CO -->|"1. Make Payment"| PAY
    PAY --> PG
    PAY -->|"update payment status"| K
    IS --> IDB
    IS --> RI
    IDB -.->|"CDC"| SK
    SK -.->|"invalidate and update qty"| RI
    SK -.-> PDB
    K -->|"update stock"| IS
    K -->|"update payment info"| PAYDB
    K --> CON
    CON --> ODB
    CON --> NS
```

### Deep dives: bad, good, great

**1. Overselling the last unit.**
- *Bad:* read stock, then write. Two buyers both see 1 and both win.
- *Good:* one transaction with `SELECT ... FOR UPDATE`, and reserve (`reserved_qty`) instead of deducting. Correct, but hot rows queue up in the database.
- *Great:* **Redis lock** (`SET ... NX EX 30`) to turn away competitors early, then the DB lock, then reserve. Deduct only after the payment webhook. Locks expire on their own, and a job releases unpaid reservations.

**2. Fast, fresh search.**
- *Bad:* `LIKE` queries on the product database. No relevance, no typos, no facets, and it crushes the DB.
- *Good:* Elastic Search with dual writes from the Product Svc. A failed second write leaves search wrong.
- *Great:* **CDC** from MongoDB (and Inventory) through Kafka into Elastic Search, 1–2 s behind. Title boosting, facets, autocomplete, synonyms. Popular queries cached in Redis for 10 min.

**3. Heavy reads on product pages and carts.**
- *Bad:* every read hits the database.
- *Good:* Redis cache-aside with TTLs. Prices can be stale until the TTL.
- *Great:* caches **invalidated by change events**, images on **S3 + CDN**. Cart in Postgres (source of truth) plus a Redis hash per user, re-checked at checkout.

**4. Charging exactly once.**
- *Bad:* retry the gateway on timeout and trust the redirect.
- *Good:* **idempotency key = orderId** at the gateway, and `UNIQUE(order_id)` on payments.
- *Great:* signed **webhook** as the source of truth, processed only if still `PENDING`, one transaction for payment, order, stock and cart, then publish events. Nightly reconciliation with the gateway.

**5. Order status without tight coupling.**
- *Bad:* Payment Svc calls every service one by one.
- *Great:* **Kafka** topics (`order.created`, `payment.success`, `order.shipped`, `inventory.updated`), one consumer group per service, dedupe by `event_id`, DLQ after 3 retries. WebSocket for live tracking, polling every 30 s as the fallback.

**6. Flash sales.**
- *Bad:* let everyone in and hope autoscaling copes.
- *Good:* warm caches, scale up early, rate-limit per user and IP, CAPTCHA.
- *Great:* **virtual waiting room**, a Redis `DECR` counter for instant "sold out", one row per unit with `FOR UPDATE SKIP LOCKED`, and a **Kafka checkout queue** drained at a steady rate. 5-minute reservations.

**7. Databases and scaling.**
- *Bad:* one big database on a bigger machine.
- *Great:* the right store per need (MySQL users and orders, MongoDB products, Postgres carts and inventory, Elastic Search, Redis, S3). Read replicas, orders partitioned by month, sharded search index, connection pooling, rate limiting.

### Things worth saying out loud

- "Browsing picks availability. Ordering picks consistency."
- "We reserve stock at checkout and deduct it only after payment, so abandoned payments don't eat inventory."
- "The Redis lock turns people away fast. The database transaction is what actually guarantees correctness."
- "Search is a copy of the catalog kept in sync by CDC, so a second or two of lag is fine."
- "The webhook, not the redirect, tells us a payment succeeded, and we handle it idempotently."
- "Each database is picked for a reason: flexible schema for products, transactions for inventory and orders."
- *(extra)* "The reservation itself can be one conditional update, so even a lost lock can't oversell."

### Quick follow-up answers

| Question | Short answer |
|---|---|
| Guest cart? | Redis keyed by session ID, 24 h TTL, merged into the user's cart on login |
| Price changed after adding to cart? | Show both prices and let the user decide. Checkout always uses the current price |
| Cancel an order? | Allowed until shipped. Refund, put stock back, publish `order.cancelled` |
| Recommendations? | Collect events on Kafka, compute offline, store top picks per user in Redis |
| Region outage? | Standby region. Orders, inventory and payments replicate synchronously, the rest asynchronously |
| Webhook arrives twice? | Update only if still `PENDING`. Zero rows changed means already handled |
| *(extra)* Several warehouses? | Inventory row per product per warehouse. Reserve from one that has it all, or split the shipment |

### What's expected at each level *(extra)*

- **Mid-level:** a working high-level design, Elastic Search for search, and at least the *good* overselling solution.
- **Senior:** a quick high-level design, then deep on at least two of overselling, CDC search sync and idempotent payments, with clear trade-offs.
- **Staff+:** deep on three or more, including flash sales and event flow, and raise problems like dual writes and webhook replays before you're asked.

### Red flags

Trusting prices from the client. Check-then-write on stock. Deducting stock before payment, or holding it in carts. Eventual consistency for inventory or payments. `LIKE` search on the main database. Dual writes to Elastic Search. Trusting the payment redirect. Locks with no expiry.

[Back to index](#index)

---

## 7. Design Google Docs (Collaborative Editing): Quick Recap <a id="topic-google-docs"></a>

> A 5-minute refresher. Full walkthrough: [07-google-docs-detailed.md](07-google-docs-detailed.md). Based on [Medium](https://medium.com/@shivamhonrao2002/system-design-of-google-docs-and-google-sheets-how-thousands-of-people-type-into-the-same-page-22c3154c97c0) ([video](https://youtu.be/-eMtcFqj8vI)), with OT and CRDTs explained along the lines of [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/google-docs) ([video](https://www.youtube.com/watch?v=EX5uZV3Tzss)).

### The story in 30 seconds

Clients never send the whole document. They send tiny **operations** like "insert 's' at 3" over a **WebSocket**. Every editor of a document is routed to the **same WebSocket server** using **consistent hashing** on the document ID. That server puts operations in order, fixes up their positions with **Operational Transformation**, appends them to **Cassandra**, and broadcasts them to everyone else. The base document lives as a blob in **object storage** behind a **CDN**. When the last editor leaves, a **queue** triggers a **compaction worker** that folds the edit log into a new blob. Cursors live only in memory.

### Requirements

**Functional.** Users should be able to:

1. Create, open, update and delete documents.
2. Edit the same document at the same time as others.
3. See each other's changes in real time.
4. See other users' cursors and presence.

*Out of scope:* rich formatting, permissions, version history.

**Non-functional.** The system should:

1. Converge: everyone ends with the same text, and no edit is lost.
2. Show edits to others within about 200 ms.
3. Scale to millions of users and documents, with up to ~100 editors per document.
4. Keep acknowledged edits safe through crashes.

*Out of scope:* security, monitoring, CI/CD.

### Numbers worth remembering

- **~100 editors per document**, **≤200 ms** to see an edit. The cap is what keeps one document on one server.
- 100 people at ~5 keystrokes a second is **~500 ops/s for one document** *(extra)*. Each op is **under 100 bytes**.
- Millions of documents is a scale problem (add servers). One busy document is a consistency problem (order its edits in one place).

### Entities and API

**Editor**, **Document**, **Edit (operation)**, **Cursor**.

```text
POST   /documents       { title }   -> Document
GET    /documents/:id               -> Document
PUT    /documents/:id   { title }   -> Document
DELETE /documents/:id               -> Success/Error

WS /documents/:id
  SEND insert { position, text } | delete { position, length } | updateCursor { position }
  RECV ops with seq, and other users' cursors
```

There is no "save whole document" call. The author comes from the JWT, and the server assigns `seq`.

### High-level design, step by step

1. **CRUD.** Client, API Gateway, stateless **Document Service**. Metadata in a DB, content as a blob in **S3**, cached by a **CDN**.
2. **Concurrent editing.** Client opens a WebSocket to the **WebSocket Service**, sends small operations. The server transforms them with OT, assigns a `seq` and appends to **Cassandra** before acknowledging.
3. **Real time.** On open: load the blob and replay pending operations. On edit: the client shows it immediately, the server saves it and broadcasts just that operation. Clients also transform incoming edits against their own unconfirmed ones.
4. **Cursors.** Sent over the same WebSocket, kept in server memory, broadcast to others, removed on disconnect.

### OT and CRDT in one example

Document reads `cat`. Alice and Bob both type at position 3 at the same moment: Alice adds "s", Bob adds "!".

- **Without help:** each copy applies its own edit first and the other's as written. Alice sees `cats!`, Bob sees `cat!s`. They've diverged.
- **OT:** the server picks an order (Alice first) and **transforms** Bob's `insert(3, "!")` into `insert(4, "!")`. Everyone gets `cats!`. Same idea for insert vs delete: an insert before your delete shifts your delete to the right.
- **CRDT:** every character has a permanent ID and a position between its neighbours. Ties are broken by user ID, the same way everywhere, so all copies agree without a central server. Deletes leave tombstones.
- **Pick OT here** because we already have one server per document. CRDTs win for peer-to-peer and offline-first.

### Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>(Browser)"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication<br/>- routes websockets by hash(documentId)"]
    DS["Document Service<br/>- stateless<br/>- CRUD for document metadata"]
    WS["WebSocket Service<br/>- stateful, consistent hashing<br/>- orders and transforms ops (OT)<br/>- broadcasts ops and cursors"]
    CDN["CDN<br/>- caches document blobs"]
    OS[("Object Storage<br/>- S3<br/>- base document blob")]
    ODB[("Document Operations DB<br/>- Cassandra<br/>- edits since last snapshot")]
    Q[["Message Queue<br/>- compaction jobs"]]
    CW["Compaction Workers<br/>- blob + ops = new blob"]
    DB[("Document Metadata DB<br/>title, owner, blobUrl")]
    C --> GW
    C -.->|"read content"| CDN
    CDN --> OS
    GW -->|"createDocument()<br/>getDocument()"| DS
    GW <-->|"websocket<br/>insert() / delete()<br/>updateCursor()"| WS
    DS --> DB
    DS --> OS
    WS -->|"append op"| ODB
    WS -->|"last editor left"| Q
    Q --> CW
    CW --> ODB
    CW --> OS
```

### Deep dives: bad, good, great

**1. Scaling WebSockets.**
- *Bad:* round robin. Editors of one doc land on different servers and order edits differently.
- *Good:* `hash(docId) % N`. Works until a server is added, then almost everyone is disconnected.
- *Great:* **consistent hashing** on the document ID, so only nearby documents move. A **lease** keeps exactly one owner per document during failover. One doc can't span servers, which is why we cap editors near 100.

**2. Storing edits.**
- *Bad:* rewrite the S3 blob on every keystroke.
- *Good:* base blob in S3 plus an **append-only log** in Cassandra. The log grows forever, so opening old docs gets slow.
- *Great:* **compaction** when a document has zero editors. A queue triggers a worker that builds a new blob from blob plus ops, writes it, and clears the applied ops.

**3. Fast opens.**
- *Good:* Document Service reads from S3 every time.
- *Great:* **CDN** in front of S3, then the WebSocket catches the client up from the blob's `seq`.

**4. Google Sheets.** Same skeleton. Ops target cells, so most edits don't conflict. Inserting rows or columns is the hard 2-D transform case. Add a formula **dependency graph** and recalculation engine, and store cells sparsely.

### Things worth saying out loud

- "Edits are operations, not snapshots. Sending the whole document loses other people's work."
- "OT needs one place to order a document's edits, so every editor of that document goes to the same server."
- "The Document Service is stateless and easy to scale. The WebSocket Service is stateful, so it needs consistent hashing and leases."
- "The current document is the base blob plus the edit log. Compaction keeps the log short."
- "We save an edit before we acknowledge it, so a crash never loses confirmed work."
- "CRDTs are the better fit if we need offline or peer-to-peer editing."

### Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| Client reconnects after a drop? | Sends its last `seq`, gets every op since, transforms its pending ops and resends |
| Duplicate op after retry? | Client-generated op ID, server ignores repeats |
| 10,000 viewers on one doc? | Limited live editors, everyone else gets a read-only delayed stream |
| Version history? | Keep old blobs and the op log for a while, replay to any `seq` |
| Doc never goes idle? | Also compact when the log passes N ops |

### What's expected at each level

- **Mid-level:** HTTP for CRUD and WebSocket for editing, a working design, and knowing whole-document saves lose edits. Awareness of OT or CRDTs.
- **Senior:** explain OT with an example and compare it to CRDTs, consistent hashing for the WebSocket tier, blob plus log storage with compaction.
- **Staff+:** leases and single ownership, crash recovery, the hot-document ceiling, safe compaction, all raised before you're asked.

### Red flags

Sending whole documents. Applying operations without transforming them. Round-robin WebSockets. `hash % N` routing. Rewriting the blob per keystroke. No compaction. Cursors in a database. Acknowledging before saving.

[Back to index](#index)

---

## 8. Design WhatsApp: Quick Recap <a id="topic-whatsapp"></a>

> A 5-minute refresher. Full walkthrough: [08-whatsapp-detailed.md](08-whatsapp-detailed.md). Based on [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/whatsapp) ([video](https://youtu.be/cr6p0n0N-VA)).

### The story in 30 seconds

Every app keeps a **WebSocket** open to a **Chat Server** behind an **L4 load balancer**. When someone sends a message, the server first **saves it** to the Message table and adds an **Inbox** row for every recipient device, then replies "success". Only after that does it try real-time delivery by publishing to each recipient's **Redis Pub/Sub** channel. Whichever server holds that user's socket pushes the message down, the device **acks**, and the Inbox row is deleted. If anything is lost along the way, the Inbox still has it, so the device gets it on its next sync. Media skips the chat path entirely and goes **straight to blob storage** with pre-signed URLs.

### Requirements

**Functional.** Users should be able to:

1. Start group chats with up to 100 participants.
2. Send and receive messages.
3. Receive messages sent while they were offline (up to 30 days).
4. Send and receive media.

*Out of scope:* audio and video calls, business chats, registration and profiles.

**Non-functional.** The system should:

1. Deliver to online users in under 500 ms.
2. Guarantee delivery.
3. Handle billions of users.
4. Not keep messages on the server longer than needed.
5. Survive the failure of individual components.

*Out of scope:* a full security treatment, spam and scraping prevention.

### Numbers worth remembering

- **200M daily users x 20 messages = 4B a day, ~40K messages per second.** With Inbox writes and groups, about **100K writes per second**. Fine for DynamoDB.
- **1B users, ~200M online at once.** At **1–2M connections per host**, that's hundreds of Chat Servers.
- A Kafka topic costs **~50 KB**, so one per user is **50 TB+**. That's why we don't.
- Heartbeat every **10 s** with a **5 s** timeout catches any dead connection within **15 s**.
- Polling every 30 s from 200M clients is **~7M queries per second**.

### Entities and API

**User**, **Chat**, **Message**, **Client** (one device).

Commands over the WebSocket:

```text
Sent by client                         Received by client
-> createChat                          <- newMessage   -> RECEIVED
-> sendMessage                         <- chatUpdate   -> RECEIVED
-> createAttachment (later: getAttachmentTarget)
-> modifyChatParticipants
```

Every received command gets an ack. That's what lets us delete it from the server and still guarantee delivery.

### High-level design, step by step

1. **Create a chat.** The Client connects through an L4 LB to the Chat Server, which writes a Chat row and one ChatParticipant row per member in DynamoDB. ChatParticipant is keyed by `chatId` and `participantId`, with a GSI the other way round to find a user's chats.
2. **Send messages.** Assume one Chat Server for now. It keeps a map from user id to socket, looks up the participants and pushes to each.
3. **Offline delivery.** Save to Message, add an Inbox row per recipient, return success, then try to deliver. On ack, delete the Inbox row. On reconnect, replay the Inbox. A TTL clears everything after 30 days.
4. **Media.** The client gets a pre-signed URL from the Chat Server, uploads straight to blob storage (30-day TTL), and sends the URL in the message. Recipients download directly.

### Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    LB["L4 LB"]
    CS["Chat Server"]
    PS[("Redis Pub/Sub")]
    BLOB[("Blob Storage")]
    subgraph DB["Database (DynamoDB)"]
        CHAT["Chat<br/>id<br/>name<br/>metadata"]
        CP["ChatParticipant<br/>chatId<br/>participantId"]
        INBOX["Inbox<br/>recipientClientId<br/>messageId"]
        MSG["Message<br/>id<br/>contents<br/>creatorId<br/>timestamp"]
        CLIENTS["Clients<br/>id<br/>userId"]
    end
    C -->|"WS Connection"| LB
    LB --> CS
    CS -->|"Chat<br/>Messages<br/>Clients"| DB
    CS -->|"Subscribe to Topics<br/>for UserId"| PS
    PS -.-> CS
    C -->|"Read/Write<br/>Media"| BLOB
```

### Deep dives: bad, good, great

**Media (part of the high-level design).**
- *Bad:* send files over the socket into the database. Databases aren't built for big files, and it wastes Chat Server bandwidth.
- *Good:* the Chat Server forwards files to blob storage. Still a pointless middle step.
- *Great:* **pre-signed URLs**. The client uploads and downloads directly. Deleting media once everyone has it is still not handled.

**1. Billions of users across many Chat Servers.**
- *Bad:* add a load balancer and more servers. Messages can't find recipients on other servers.
- *Bad:* a Kafka topic per user. Too much overhead per topic.
- *Good:* **consistent hashing** with a registry (Etcd/ZooKeeper). Every server talks to every other server, and scaling needs careful connection handoff.
- *Great:* **Redis Pub/Sub**, one channel per user, sharded across a cluster. At-most-once, which is fine because we save to the Inbox first.
- *Per user or per chat?* Per user, because most chats are 1:1. For big groups, switch to a chat channel above a size threshold.

**2. Multiple devices.**
- Add a **Clients** table, make the **Inbox per client**, deliver to every client. Pub/Sub stays per user. Cap at about 3 devices.

**3. Dead WebSocket.**
- *Bad:* wait for TCP keepalive. Takes minutes.
- *Good:* ack timeout and retry, then close. Misses quiet periods.
- *Great:* **heartbeats** every 10–30 s. Dead connections are found within seconds.

**4. Redis drops a message.**
- *Good:* the client polls for a sync every 30–60 s. Lots of load.
- *Good:* per-chat sequence numbers to spot gaps. Only works when the next message arrives.
- *Great:* **a per-user sequence number inside each heartbeat**. The client sees it's behind and syncs.

**5. Out-of-order messages.**
- Don't fight it. Clocks synced with NTP, the server stamps each message on arrival, and clients sort by that.

**6. "Last seen".**
- *Bad:* write a timestamp on every heartbeat. Millions of writes a second.
- *Great:* store only the **last disconnect** (conditional write), and ask the target's Chat Server over Pub/Sub whether they're **online** right now. The client merges both answers.

### Things worth saying out loud

- "A 1:1 chat is just a group of two, so I'll design for groups."
- "Chat is two-way and constant, so a WebSocket, behind an L4 load balancer because we need no HTTP features."
- "Save first, then deliver. The Inbox is what guarantees delivery, Pub/Sub is just the fast path."
- "Clients ack every message, so we know when it's safe to delete."
- "Let me reason about one server first, then scale."
- "Redis Pub/Sub stores nothing, so a channel per user is cheap. Kafka topics aren't."
- "Users would rather see messages fast than in perfect order."

### Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| Offline user notification? | Push via APNs/FCM to wake the app. The message still comes from the Inbox |
| Read receipts? | Another event over Pub/Sub: "read up to message X" |
| Typing indicators? | Pub/Sub only, not stored, throttled on the client |
| End-to-end encryption? | Server forwards ciphertext. Each device gets its own copy, which fits the per-client Inbox |
| Duplicate sends on retry? | Client-generated message id, so the server can ignore repeats |
| Chat Server crashes? | Clients reconnect elsewhere (with jitter) and sync from the Inbox. Nothing is lost |

### What's expected at each level

- **Mid-level:** a clear API and a working high-level design. The scaling story can be rough as long as you know its flaws.
- **Senior:** a quick high-level design, then deep on scaling and reliability. Know consistent hashing and socket behaviour, and argue per-user versus per-chat channels.
- **Staff+:** two or three levels deep on failure modes, plus topics like regionalization and cell-based architecture. Spot problems before being asked.

### Red flags

REST polling for messages. No acks. Delivering before saving. More servers with no routing plan. A Kafka topic per user. Media through the Chat Server. Relying on TCP keepalives. Chasing perfect ordering. Writing "last seen" on every heartbeat.

[Back to index](#index)

---

## 9. Design a Distributed Cache (Redis-like): Quick Recap <a id="topic-distributed-cache"></a>

> A 5-minute refresher. Full walkthrough: [09-distributed-cache-detailed.md](09-distributed-cache-detailed.md). Based on [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/distributed-cache) (premium; requirements and outline only) and their [Redis deep dive](https://www.hellointerview.com/learn/system-design/deep-dives/redis).

### The story in 30 seconds

Start with one server holding a **hash table** in memory. Store an expiry time with each key and remove expired keys both **on read** and with a **background job**. Pair the hash table with a **doubly linked list** so we can evict the **least recently used** key in O(1). Then scale out: split keys across ~40 nodes using **consistent hashing** (or Redis-style **hash slots**), give each primary an **async replica** that takes over on failure, and let the **client route** straight to the right node. Finally, handle **hot keys** with copies and local caching for reads, and split keys for writes.

### Requirements

**Functional.** Users should be able to:

1. `set`, `get` and `delete` key-value pairs.
2. Configure an expiration time (TTL) per key.

And the cache should:

3. Evict data using LRU when full.

*Out of scope:* configuring the cache size.

**Non-functional.** The system should:

1. Be highly available. Eventual consistency is fine.
2. Be fast: under 10 ms for `get` and `set`.
3. Scale to 1 TB of data and 100k requests per second.

*Out of scope:* durability, strong consistency, complex queries, transactions.

### Numbers worth remembering

- **1 TB, 100k requests per second.** Given by the interviewer.
- *(extra)* ~32–50 GB usable per node means **~40 primaries**, ~80 machines with one replica each.
- *(extra)* A Redis node does ~100k ops per second, so each node only sees ~2.5k. **Memory is the bottleneck, not throughput.**
- Redis Cluster has **16,384 hash slots**.

### Entities and API

**Key**, **Value**, **TTL**.

```text
POST   /:key    { value, ttl? }
GET    /:key    -> { value }
DELETE /:key
```

In Redis terms: `SET key value EX 60`, `GET key`, `DEL key`.

### High-level design, step by step

1. **Set, get, delete.** A single cache server with an in-memory hash table. Average O(1) for everything.
2. **TTL.** Save `expiresAt = now + ttl` with each value. On `get`, an expired key is deleted and treated as a miss. A background job samples keys and removes expired ones nobody reads.
3. **LRU.** The hash table points into a doubly linked list ordered by use. Every access moves the entry to the head. When memory is full, drop entries from the tail.

### Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>- Retrieves map of keys to nodes<br/>- Consistent hashing / hash slots<br/>- Connection pool<br/>- Batching and pipelining<br/>- Local cache for hot keys"]
    M1["Main<br/>(0-100)<br/>- Hash Table<br/>- LRU Linked List<br/>- TTL cleanup"]
    M2["Main<br/>(101-200)"]
    M3["Main<br/>(201-300)"]
    S1["Secondary<br/>(0-100)"]
    S2["Secondary<br/>(101-200)"]
    S3["Secondary<br/>(201-300)"]
    C -->|"set / get / delete"| M1
    C --> M2
    C --> M3
    M1 -->|"async replication"| S1
    M2 -->|"async replication"| S2
    M3 -->|"async replication"| S3
```

### Deep dives: bad, good, great

**1. High availability and fault tolerance.**
- *Bad:* one node, no replicas. A crash means a cold cache and a flood of database reads.
- *Good:* synchronous replication. Safe, but every write waits on the slowest replica.
- *Great:* **async replication with automatic failover**. Nodes gossip, a majority agrees a primary is dead, and a replica is promoted. A few recent writes can be lost, which is fine for a cache.

**2. Scaling to 1 TB.**
- *Bad:* one giant machine.
- *Good:* shard behind a routing proxy. Simple clients, but an extra hop on every request.
- *Great:* **client-side routing**. Clients cache the key-to-node map and go straight to the owner. A `MOVED` reply tells them to refresh.

**3. Even key distribution.**
- *Bad:* `hash(key) % N`. Adding a node moves almost every key.
- *Good:* **consistent hashing**. Only ~1/N of keys move, but ranges can be lopsided.
- *Great:* consistent hashing with **virtual nodes** (or fixed **hash slots** as in Redis). Even load, and a dead node's keys spread over many nodes.

**4. Hot key, read-heavy.**
- *Bad:* do nothing or add nodes. The key still lives on one node.
- *Good:* read from replicas. Limited by the replica count, slightly stale.
- *Great:* **key copies** (`product:123:1` to `:10`, read a random one) plus a **local client cache** with a short TTL.

**5. Hot key, write-heavy.**
- *Bad:* every write hits one key.
- *Good:* **batch writes** on the client. Lags a little, and a crash loses the buffer.
- *Great:* **split the key** into sub-keys, write to a random one, sum on read. Only works for values you can combine, like counters.

**6. Performance.**
- *Good:* **connection pooling**. No new TCP connection per request.
- *Great:* pooling plus **pipelining / `MGET`**, client-side routing (no proxy hop), and small values.

### Things worth saying out loud

- "Memory is the bottleneck here, not request rate, so we shard mainly to fit the data."
- "A hash map plus a doubly linked list gives O(1) LRU."
- "Expire lazily on read so clients never see stale keys, and actively in the background so unread keys don't leak memory."
- "We said eventual consistency is fine, so async replication keeps writes fast. The cost is losing a few writes on failover."
- "Modulo hashing reshuffles everything when the cluster changes. Consistent hashing only moves a small share."
- "Replicas help hot reads, but not hot writes. Hot writes need the key split up."
- *(extra)* "This is a cache, not a system of record. The database stays the source of truth."

### Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| How do apps use it? | Cache-aside: read cache, on miss read the database and fill the cache, delete the key on update |
| Cache stampede? | One request rebuilds the value under a short lock, add jitter to TTLs, refresh hot keys early |
| Need durability? | RDB snapshots or AOF (loses up to ~1 s by default), or MemoryDB for real durability |
| LRU vs LFU? | LFU survives one-off scans that would flush an LRU cache |
| Single thread slow? | Commands take microseconds and need no locks. Run more nodes to use more cores |
| Add a node live? | Move slots one at a time, `ASK` redirects during the move, clients refresh the map |

### What's expected at each level

- **Mid-level:** a clean API, a single-node design with TTL and O(1) LRU, and knowing you need replication and sharding.
- **Senior:** quick single-node design, then deep on sharding (why modulo fails), async replication trade-offs, and at least one hot key fix.
- **Staff+:** failover and split brain, hot reads vs hot writes, client-side performance, and numbers showing memory is the real constraint.

### Red flags

Going distributed before the single node works. Modulo hashing. Expiring only on read. LRU that isn't O(1). Synchronous replication when latency matters and eventual consistency is allowed. Thinking replicas fix a write-hot key. Treating the cache as the source of truth.

[Back to index](#index)

---

## 10. Design a Distributed Task (Job) Scheduler: Quick Recap <a id="topic-task-scheduler"></a>

> A 5-minute refresher. Full walkthrough: [10-task-scheduler-detailed.md](10-task-scheduler-detailed.md). Based on [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/job-scheduler) ([video](https://youtu.be/zl8BPH74GY4)).

### The story in 30 seconds

A user schedules a **Job** (a task, a schedule and parameters). We store the definition in a **Jobs** table and each individual run in an **Executions** table keyed by **time bucket**, so "what's due soon?" is a cheap range read. Every 5 minutes a **Watcher** loads the next 5 minutes of runs into **SQS** with a **delay**, so each message appears right at its run time. Jobs due sooner go straight to SQS from the **Job Service**. **Workers** pull, run, heartbeat and retry. If a worker dies, the **visibility timeout** brings the job back. Jobs may run twice, so they must be **idempotent**.

### Requirements

**Functional.** Users should be able to:

1. Schedule jobs to run immediately, at a future date, or on a recurring (CRON) schedule.
2. Monitor the status of their jobs.

*Out of scope:* cancelling or rescheduling jobs.

**Non-functional.** The system should:

1. Be highly available (availability over consistency).
2. Run jobs within 2 seconds of their scheduled time.
3. Scale to 10k jobs per second.
4. Guarantee at-least-once execution.

*Out of scope:* security and sandboxing, CI/CD.

### Numbers worth remembering

- **10k jobs per second** is about **864 million runs a day**, around **400 GB of execution history a day** *(extra)*.
- The Watcher looks **5 minutes** ahead. SQS delays go up to **15 minutes**, so the window has to stay below that.
- Visibility timeout about **30 seconds**, heartbeat every **15 seconds**.

### Entities and API

**Task**, **Job**, **Schedule**, **User**. In storage: **Jobs** (definitions) and **Executions** (individual runs).

```text
POST /jobs   { taskId, schedule, parameters }        -> { jobId }
GET  /jobs?status=&startTime=&endTime=               -> Job[]
```

The user comes from the JWT, never from the request body.

### High-level design, step by step

1. **Schedule a job.** Client to Job Service. It saves the Job and the first Execution (status *pending*) in the right time bucket. The Watcher finds due runs and puts them on a Message Queue. Workers run them and update status. For recurring jobs, the worker writes the next Execution from the CRON expression.
2. **Monitor status.** A **GSI** on Executions keyed by `user_id` and sorted by `execution_time`, so `GET /jobs` is one query instead of a scan across all time buckets.

### Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway<br/>- routing<br/>- authentication<br/>- rate limiting"]
    JS["Job Service<br/>- Creates jobs and executions<br/>- Enqueues jobs due within 5 min<br/>- Queries job status"]
    W["Watcher<br/>- Every 5 min, queries jobs<br/>due in the next 5 min<br/>- Enqueues with delay"]
    Q[["Message Queue<br/>- SQS<br/>- delayed delivery<br/>- visibility timeout"]]
    WK["Workers<br/>- Containers, autoscale on queue depth<br/>- Heartbeat to extend visibility<br/>- Retry with backoff<br/>- Schedule next recurring run"]
    DB[("DB (DynamoDB)<br/>Jobs, Executions,<br/>GSI on user_id")]
    C --> GW
    GW -->|"POST /jobs<br/>GET /jobs"| JS
    JS --> DB
    JS -->|"due within 5 min"| Q
    W -->|"query next 5 min"| DB
    W -->|"enqueue with delay"| Q
    Q --> WK
    WK -->|"heartbeat / retry"| Q
    WK -->|"update status<br/>create next execution"| DB
```

### Deep dives: bad, good, great

**1. Running jobs within 2 seconds.**
- *Bad:* poll the database every second. Heavy repeated range queries, and any slowdown makes jobs late.
- *Good:* two layers. Every 5 minutes, load the next 5 minutes into a **Redis sorted set** (score = run time) and poll it every ~100 ms. Fast, but Redis needs persistence and replicas, and pollers must not grab the same job.
- *Great:* two layers with **SQS delayed delivery**. The Watcher enqueues each run with "run time minus now" as the delay. New jobs due soon go straight to SQS. No polling loop, nothing extra to keep alive.

**2. Scaling to 10k jobs per second.**
- Stateless Job Service behind a load balancer. SQS scales on its own.
- *Good:* Lambda workers. Easy, but cold starts, a 15-minute limit and high cost at steady load.
- *Great:* **containers that autoscale on queue depth**, with a bit of spare capacity.
- *(extra)* Add a random suffix to the time bucket to avoid one hot partition per hour, and expire old executions with TTL.

**3. At-least-once execution.**
- Visible failures: retry with **exponential backoff**, then mark *failed* after max attempts.
- Invisible failures. *Bad:* health checks on workers. *Good:* leases in the database plus a cleanup job. *Great:* **SQS visibility timeout** (~30 s) that the worker extends with a heartbeat. A crash stops the heartbeat and the job comes back.
- Duplicates. *Bad:* ignore them. *Good:* check status before running. *Great:* **idempotent tasks**, with the execution ID as an idempotency key and conditional status updates.

### Things worth saying out loud

- "A job is the definition. An execution is one run. They belong in different tables."
- "I'll key executions by time bucket, because 'what's due now?' is the query that runs all day."
- "Two layers: the database plans the next few minutes, the queue handles the precise timing."
- "SQS delayed delivery does the waiting for us, so we don't run our own timer loop."
- "Some failures announce themselves and some don't. Retries cover the first, visibility timeouts cover the second."
- "Exactly-once isn't realistic, so we go at-least-once and make the tasks idempotent."

### Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| Cancel a job already in SQS? | Mark it cancelled, and the worker skips it when it checks status |
| Job dependencies (DAG)? | Store dependencies, enqueue a job when all of its parents complete, or use Temporal or Step Functions |
| Watcher crashes? | Data is in the database. A standby takes over, and the *queued* status check prevents duplicates |
| Very long jobs? | Heartbeats keep them alive, checkpoints let retries resume, separate worker pool |
| Kafka instead of SQS? | No built-in delay or visibility timeout, so you'd have to rebuild both |
| Noisy user? | Per-user rate limits and caps on in-progress jobs |

### What's expected at each level

- **Mid-level:** a working design where jobs are stored, picked up and run, and a sensible way to find due jobs.
- **Senior:** deep on at least two of precision, scale and at-least-once, including visibility timeouts and idempotency.
- **Staff+:** drives all deep dives, spots hot partitions and duplicate-enqueue races early, and weighs trade-offs from experience.

### Red flags

One Jobs table with `next_run_time` and no execution history. A full scan to find due jobs. Polling the database every second. Upcoming jobs held only in one server's memory. Forgetting that workers can die silently. Promising exactly-once. Retrying with no backoff.

[Back to index](#index)

---

## 11. Design Dropbox: Quick Recap <a id="topic-dropbox"></a>

> A 5-minute refresher. Full walkthrough: [11-dropbox-detailed.md](11-dropbox-detailed.md). Based on [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/dropbox) ([video](https://youtu.be/_UZ1ngy-kOI)).

### The story in 30 seconds

Our servers never touch file bytes. The **File Service** saves metadata and hands out **presigned URLs**, and the client uploads straight to **S3**. S3 tells us when the upload is done. Downloads come from a **CDN** through short-lived signed URLs. Sharing is a **SharedFiles** table keyed by user. Big files are **chunked on the client**, fingerprinted, and sent with S3 multipart upload, so uploads can show progress and resume. Sync uses a **WebSocket push** for speed and **polling** as a safety net.

### Requirements

**Functional.** Users should be able to:

1. Upload a file from any device.
2. Download a file from any device.
3. Share a file and see the files shared with them.
4. Have files sync automatically across devices.

*Out of scope:* editing files, previewing without downloading.

**Non-functional.** The system should:

1. Be highly available. Availability over consistency, since a few seconds of delay is fine.
2. Support files up to 50 GB.
3. Be secure and reliable, so lost or corrupted files can be recovered.
4. Make upload, download and sync as fast as possible.

*Out of scope:* storage quotas, versioning, virus scanning.

### Numbers worth remembering

- **50 GB at 100 Mbps takes about 4,000 seconds, over an hour.** One request can't do that.
- **Amazon API Gateway caps requests at 10 MB.** Big files can't go through our API.
- Chunks are **5–10 MB**. Signed download URLs last about **5 minutes**. Sync polling runs every **few minutes** as a backup.

### Entities and API

**File**, **FileMetadata**, **User**.

```text
POST /files/presigned-url          { FileMetadata }   -> PresignedUrl
GET  /files/{fileId}/presigned-url                     -> PresignedUrl
POST /files/{fileId}/share         { User[] }          -> Success
GET  /files/changes?since={timestamp}                  -> ChangeEvent[]
PATCH /files/{fileId}/chunks       { chunks with ETags } -> Success
```

The first sketch is `POST /files` and `GET /files/{fileId}`. Say up front that upload and download will change. The user always comes from the JWT, never the request body.

### High-level design, step by step

1. **Upload.** Bad: save to the server's disk. Good: server forwards to S3, but the file travels twice. Great: client gets a presigned URL, the metadata is saved as *uploading*, the client `PUT`s straight to S3, and an S3 notification flips it to *uploaded*.
2. **Download.** Bad: stream through the backend. Good: presigned S3 URL. Great: signed **CDN** URL, so users download from the nearest edge. Use cache headers and invalidation to control cost.
3. **Share.** Bad: a `sharelist` on each file (finding "shared with me" means scanning everything). Good: a reverse user-to-files cache, updated in the same transaction. Great: a **SharedFiles** table (`userId` PK, `fileId` SK).
4. **Sync.** A local agent watches the folder (FileSystemWatcher, FSEvents) and uploads changes, using last write wins. For remote changes, one WebSocket per device pushes events, and polling `GET /files/changes` catches anything missed.

### Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UP["Uploader<br/>- Chunk file on<br/>client & calculate<br/>fingerprints"]
    DL["Downloader"]
    GW["API Gateway & Load<br/>Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    FS["File Service<br/>- generate presignedUrl"]
    S3[("S3<br/>- Stores the actual file")]
    CDN["CDN<br/>- Cache frequently accessed files"]
    DB[("File Metadata DB<br/>FileMetata (status, chunks)<br/>SharedFiles (userId, fileId)")]
    UP --> GW
    DL --> GW
    GW --> FS
    FS --> DB
    UP -->|"Upload file chunks directly to<br/>S3 via pre-signed URL"| S3
    S3 -->|"s3 Notification on<br/>completed upload"| FS
    DL -->|"Download File"| CDN
    CDN --> S3
```

### Deep dives

**1. Large files (the main one).**
- One big `POST` fails: timeouts, size limits, network drops, no progress bar.
- **Chunk on the client** into 5–10 MB pieces. Chunking on the server is a classic mistake.
- Track chunk status on FileMetadata so uploads can resume.
- *Bad:* trust the client's `PATCH` saying a chunk is uploaded.
- *Great:* **trust but verify.** The client sends each part's **ETag**, and the backend checks it with S3 **ListParts**. S3 doesn't send notifications for individual parts.
- **Fingerprint** (SHA-256) the whole file and each chunk to find resumable uploads and duplicates. The fingerprint identifies content, while `fileId` (a UUID) identifies the record.
- Flow: CreateMultipartUpload, one presigned URL per part, upload parts, verify, CompleteMultipartUpload, mark *uploaded*.
- Downloads don't need chunks. Use HTTP Range requests for parallel or resumed downloads.

**2. Speed.**
- CDN for downloads. **Parallel chunks** and adaptive chunk sizes for uploads.
- **Delta sync:** only send chunks that changed. Fixed-size chunks break when you insert a byte, so use **content-defined chunking** with a rolling hash (Rabin).
- **Compress on the client**, only when it pays off (text yes, images and video no). Zstandard is a strong pick. **Compress before encrypting.**

**3. Security.**
- HTTPS in transit, S3 encryption at rest, SharedFiles as the access list.
- Short-lived **signed URLs** (about 5 minutes) for S3 and CloudFront. They're bearer tokens, so add IP binding or cookies for stricter cases.

### Things worth saying out loud

- "The File Service is the control plane. The bytes go straight between the client and S3 or the CDN."
- "Availability over consistency. Seeing a new file a few seconds late is fine."
- "Chunking has to happen on the client, or it doesn't help."
- "We trust the client for the progress bar, but we verify with S3 before marking anything done."
- "A fingerprint identifies content. A fileId identifies a record."
- "Fixed chunks ruin delta sync. Content-defined chunking keeps a small edit small."
- "Push for speed, poll for safety."
- *(extra)* "Last write wins is simple. A real product would keep a conflicted copy, which needs versioning."

### Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| Abandoned uploads? | S3 lifecycle rule aborts incomplete multipart uploads. A job cleans up rows stuck in *uploading* |
| Dedupe across users? | Store chunks by hash and skip ones that exist. It can leak file existence, so often done per account |
| Why not trust `since=timestamp`? | Clocks drift. A per-user cursor (sequence number) is safer |
| Deletes in sync? | Tombstone the row so devices see the delete, then clean up later |
| Scale metadata? | Partition by `userId`. Most queries start from a user |
| Notify sharers? | Look up SharedFiles and push to their devices. Use a queue for big fan-outs |

### What's expected at each level

- **Mid-level:** clear API and data model, a working design for upload, download and share. You can reach presigned URLs and chunking with hints.
- **Senior:** a quick high-level design, then a proactive deep dive on large uploads (multipart, resume, verification) with clear trade-offs.
- **Staff+:** deep on every topic, steer toward what you know best, and discuss trade-offs as a peer.

### Red flags

`userId` from the request body. Files on the server's disk. Bytes going through the backend. One giant `POST`. Chunking on the server. Trusting the client about chunk status. Identifying files by name. Polling only, or WebSocket only.

[Back to index](#index)

---

## 12. Design a Distributed Logging System: Quick Recap <a id="topic-logger-system"></a>

> A 5-minute refresher. Full walkthrough: [12-logger-system-detailed.md](12-logger-system-detailed.md). Based on [Interview With Bunny, System Design 16](https://www.interviewwithbunny.com/systemdesign/16) ([video](https://www.youtube.com/watch?v=cqs5t7zqzCk)).

### The story in 30 seconds

Clients **onboard** once and get a token. Agents, services and file uploads send logs through the **API Gateway** to two ingestion services, one for agents and one for files and batches. They do quick checks, publish to **Kafka** and return **202 Accepted** right away. **Apache Flink** reads Kafka, validates, normalises, enriches and **de-duplicates** each log, then writes it to **Cassandra** (45 days), **Elasticsearch** (14 days, for fast search) and **S3** (forever). The **Search Svc** routes each query by time range. Live tail streams from Kafka over a **WebSocket**, and the **Alert Svc** counts matches in time windows and pages people through the **Notification Svc**.

### Requirements

**Functional.** The system should:

1. Accept logs from many sources: agents, direct API calls and file uploads.
2. Support both real-time streaming and batch ingestion.
3. Validate, parse and normalise logs into one standard structure.
4. Let users search logs in a dashboard within about 5 seconds of being written, with text, regex, filters and time ranges.

*Stretch:* live tail and alerts.
*Out of scope (extra):* metrics and full tracing, billing, ML anomaly detection.

**Non-functional.** The system should:

1. Handle 100K to 1M logs per second from thousands of sources.
2. Make logs searchable within 5 seconds, and search recent logs in under 200 ms.
3. Always accept logs (99.9%). Eventual consistency is fine.
4. Never lose a log once it's accepted.
5. Keep logs cheaply: hot 14 days, warm until 45 days, cold forever.

### Numbers worth remembering

- **100K to 1M logs per second** at peak. The write firehose shapes the whole design.
- **Hot 14 days** (Elasticsearch + Cassandra, under 200 ms), **warm 14–45 days** (Cassandra, 1–2 s), **cold after 45 days** (S3, 10–30 s).
- Tiering takes **1 TB a day** from about **$3,000 a month** to about **$300 a month**.
- Kafka: **RF 3, acks=all, min.insync.replicas=2**, ~100 partitions keyed by `client_id`.
- Flink: **5-minute** de-dup window, **5-minute** watermark, checkpoints every **60 s**.
- Agents batch **100 logs or 10 s**, buffer **10 MB** on disk and retry for **24 h**. Gateway limit **10K logs/min per client**.
- Agent to searchable is about **850 ms at p95**.

### Entities and API

**LogEvent**, **IngestionJob**, **Source/Agent**, **Client/User**, **AlertRule**, **SearchQuery**.

```text
POST /agents/register              { name, email, metadata }  -> { clientId, token }
GET  /agents/{agentId}/config                                 -> AgentConfig
POST /agents/{agentId}/heartbeat                              -> Success/Error
POST /agents/{agentId}/logs        [ logs ]                   -> 202 Accepted
POST /logs/ingest                  { timestamp, level, message, metadata } -> 202
POST /logs/batch                   [ up to 10K logs ]         -> 202 + requestId
POST /files/upload                 file                       -> 202 + fileId
GET  /files/{fileId}/status                                   -> IngestionJob
POST /logs/search                  { query, timeRange, filters, page, size } -> page of logs
WS   /logs/tail/ws                 { filters }                -> live stream
```

The client comes from the token, never the body. The server adds `ingestion_time`.

### High-level design, step by step

1. **Many sources.** Clients register with the Client onBoarding Svc and get a token. Logs go through the API Gateway (auth, rate limits, routing) to an Ingestion Svc that writes to the Log DB.
2. **Streaming and batch.** Split ingestion in two. The Agent Based Svc handles agents' small, steady batches. The File Ingestion Svc handles direct API calls, big batches and file uploads, and tracks an IngestionJob.
3. **Validate and normalise.** Check required fields and size, convert every format to one JSON shape and every timestamp to ISO 8601, and add `client_id` and `ingestion_time`.
4. **Search.** The dashboard calls the Search Svc, which queries the logs within the user's own namespace.

### Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    AG["Agent Forwarder<br/>(FluentBit/OTEL/<br/>our custom agent)"]
    FU["FileUpload/Batch<br/>(Offline ingest)"]
    U["Dashboard User"]
    GW["LB & API Gateway<br/>- Authentication & Authorisation<br/>- Rate Limiting<br/>- Routing"]
    COS["Client onBoarding Svc"]
    CDB[("Client DB<br/>- Postgres")]
    FIS["File Ingestion Svc"]
    ABS["Agent Based Svc"]
    K[["Kafka<br/>topics:<br/>- raw_logs<br/>- alert_topic"]]
    FL["Apache Flink<br/>- validation<br/>- parse & normalize<br/>- enrich<br/>- deduplicate"]
    ES[("Elastic Search<br/>- 14 days")]
    LDB[("Log DB<br/>- Cassandra<br/>- 45 days")]
    S3[("S3<br/>- cold storage")]
    CRON["Cron Svc<br/>- delete over 45 days"]
    SS["Search Svc<br/>- search & live tail"]
    AS["Alert Svc"]
    APDB[("AlertPref DB")]
    NS["Notification Svc"]
    OUT["xmatter/email/sms/pager"]
    AG --> GW
    FU --> GW
    U --> GW
    GW --> COS
    COS --> CDB
    GW --> FIS
    GW --> ABS
    GW --> SS
    FIS -->|"raw_logs"| K
    ABS -->|"raw_logs"| K
    K --> FL
    FL -->|"alert_topic"| K
    FL --> ES
    FL --> LDB
    FL --> S3
    CRON --> LDB
    SS --> ES
    SS --> LDB
    SS -.->|"live tail"| K
    AS -->|"reads alert_topic"| K
    AS --> APDB
    AS --> NS
    NS --> CDB
    NS --> OUT
```

### Deep dives: bad, good, great

**1. Spikes without losing logs.**
- *Bad:* write straight to the database or Elasticsearch and make the sender wait. A slow store means dropped logs.
- *Good:* batch in the ingestion service's memory. Fast, but a crash loses what we already acknowledged.
- *Great:* **Kafka** first, with RF 3 and `acks=all`, then return **202 Accepted**. It absorbs bursts, allows replay and feeds many consumers.

**2. Validate, enrich, de-duplicate.**
- *Bad:* do it in the ingestion services. Slow request path, no shared state.
- *Good:* plain Kafka consumers. Fine until you need state and time windows.
- *Great:* **Apache Flink**. Validate (bad logs to a **DLQ**), normalise, enrich, then de-dup with a hash in a **5-minute tumbling window**. Event time and watermarks handle late logs, and checkpoints to S3 every 60 s make crashes safe.

**3. Storing logs.**
- *Bad:* one relational table. Can't take the write rate, and deletes hurt.
- *Good:* Cassandra partitioned by service. Partitions grow forever and only one kind of query works.
- *Great:* **Cassandra with a table per query**: `logs_by_service` keyed by `(service_name, log_date)` and sorted by `timestamp DESC`, plus `logs_by_traceid` and `logs_by_level`. RF 3, QUORUM, TTL. Always include the partition key.

**4. Fast search.**
- *Bad:* scan Cassandra and filter in the service.
- *Good:* index everything in Elasticsearch forever. Fast, but indexes and costs grow without limit.
- *Great:* **Elasticsearch for 14 days only**, with daily indexes and ILM. Text goes in `must` and filters in `filter`. Route older queries to Cassandra (14–45 days) or S3 via Athena (older), and merge results across tiers.

**5. Cost over time.**
- *Bad:* everything hot forever.
- *Good:* delete after N days. Breaks compliance.
- *Great:* **hot, warm, cold**. Flink writes everything to S3 as Parquet, a daily Cron Svc deletes old rows from Cassandra, and retention is set per client. About 90% cheaper.

**6. Live tail.**
- *Bad:* the dashboard polls search every second.
- *Good:* SSE push, but the server still polls the index.
- *Great:* a **WebSocket fed by a Kafka consumer** per connection, with filters, a 100-message buffer, heartbeats and reconnect with `since`.

**7. Alerts.**
- *Bad:* page on every matching log.
- *Good (extra):* run saved searches against Elasticsearch every minute. Heavy and delayed.
- *Great:* Flink tags matches into `alert_topic`, and the **Alert Svc** counts them in sliding windows with a **10-minute cooldown**, severity levels, grouping, escalation and caps.

**8. Noisy clients.**
- *Bad:* one request per log line, no retries.
- *Good:* batch on the agent (100 logs or 10 s).
- *Great:* a smart agent with a **disk buffer**, exponential backoff, **sampling** (10% of DEBUG, all ERRORs) and remote config, plus a **token bucket** limit per client at the gateway.

### Things worth saying out loud

- "Never write logs straight to Elasticsearch. Kafka goes first, and we return 202 as soon as Kafka has the log."
- "Logs aren't payments. Eventual consistency is fine, but ingestion must always be available."
- "Don't just say 'a Kafka consumer'. Flink gives us state, windows, watermarks and checkpoints."
- "In Cassandra, design a table per question, and always query with the partition key."
- "Elasticsearch is for the last 14 days. Older logs move to cheaper tiers, and the Search Svc routes by time range."
- "Alert on counts in a window with a cooldown, not on every error."
- "Don't neglect the client: batching, a disk buffer and sampling cut the load a lot."

### Quick follow-up answers

| Question | Short answer |
|---|---|
| Elasticsearch is down? | Fall back to Cassandra (slower, no full text), queue index requests in an `es_retry` topic, show "Limited search mode" |
| Out-of-order logs? | Flink event time with a 5-minute watermark. Up to 10 minutes late is accepted, later goes to the DLQ |
| No data loss? | Agent disk buffer, Kafka `acks=all`, Flink checkpoints, Cassandra RF 3, S3 archive. At-least-once, de-dup cleans up |
| Log format changes? | `schema_version` plus a schema registry, one parser per version, dynamic mapping in Elasticsearch |
| Follow one request? | `trace_id` on every log and a `logs_by_traceid` table |
| Log storm during an incident? | Kafka absorbs it, sampling tightens, per-client rate limits, alerts show the top 10 error types |

### What's expected at each level *(extra)*

- **Mid-level:** a working pipeline with a buffer before storage, and knowing that full-text search needs a search engine.
- **Senior:** a quick high-level design, then deep on at least two of Kafka durability, Flink processing, Cassandra keys, Elasticsearch lifecycle and tiering.
- **Staff+:** deep on three or more, and raise hot tenants, cost per tier, alert fatigue, degraded search and the agent before you're asked.

### Red flags

Writing straight into Elasticsearch on ingestion. Making senders wait for indexing. "Just a Kafka consumer" with no plan for state or late data. Cassandra queries without the partition key. Keeping everything hot forever. Alerting on every error. Trusting `clientId` from the body.

[Back to index](#index)

---

## 13. Design BookMyShow (Movie Ticket Booking): Quick Recap <a id="topic-bookmyshow"></a>

> A 5-minute refresher. Full walkthrough: [13-bookmyshow-detailed.md](13-bookmyshow-detailed.md). Based on [Hello Interview's Ticketmaster breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/ticketmaster) ([video](https://youtu.be/fhdPyoO6aXI)), with events renamed to **shows**, venues to **theatres** and performers to **movies**.

### The story in 30 seconds

Users browse and search **shows** (a movie at a theatre, on a screen, at a time). Show pages are served from a **cache**, and search runs on **Elasticsearch** kept in sync with **PostgreSQL** through **CDC**. When a user picks seats, the **Booking Service** holds them with a **Redis lock that expires after 10 minutes**, creates an in-progress booking, and sends the user to pay with **Stripe**. Stripe's **webhook** confirms the booking in one database transaction. For a blockbuster, a **virtual waiting queue** lets people in a few at a time.

### Requirements

**Functional.** Users should be able to:

1. View shows, including a seat map.
2. Search for shows.
3. Book tickets to shows.

*Out of scope:* viewing past bookings, admin flows for adding shows, dynamic pricing.

**Non-functional.** The system should:

1. Be highly available for viewing and searching, but consistent for booking (no double booking).
2. Handle popular shows: 10 million users on one show.
3. Return search results in under 500 ms.
4. Handle a read-heavy load (about 100 reads per write).

*Out of scope:* GDPR, fault tolerance, payment security, CI/CD, backups.

### Numbers worth remembering

- Seats are held for **10 minutes** while the user pays.
- Search must answer in **under 500 ms**.
- Reads outnumber writes about **100 to 1**.
- The hard case is **10 million people** fighting over one show's few hundred seats.

### Entities and API

**Show**, **User**, **Movie**, **Theatre** (with screens and a seat map), **Ticket** (one per seat per show), **Booking**.

```text
GET  /shows/:showId                                   -> Show & Theatre & Movie & Ticket[]
GET  /shows/search?keyword&start&end&pageSize&page    -> Show[]
POST /bookings          { showId, ticketIds }         -> bookingId   (reserve)
POST /bookings/:id/pay  { paymentToken }              -> Booking     (confirm)
```

Start with a single `POST /bookings` and split it into reserve and confirm once you add seat holds. The user comes from the JWT and prices come from the database.

### High-level design, step by step

1. **View a show.** Client, API Gateway, then the Show Service, which reads the show, theatre and movie from the database.
2. **Search.** A Search Service queries the shows table directly. It works, but it's slow, and we fix it later.
3. **Book.** The Booking Service runs one PostgreSQL transaction: check the tickets are available, mark them booked, create a booking. Stripe handles the payment. The problem: a user can type in card details and then lose the seat.

### Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    CDN["CDN"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    SS["Show Service"]
    CACHE[("Redis<br/>Show cache")]
    SEARCH["Search Service"]
    ES[("Elasticsearch<br/>- index on name, description,<br/>theatre, movie, date, etc.<br/>- node query caching enabled")]
    WQ[["virtual waiting<br/>queue"]]
    BS["Booking Service"]
    STRIPE["Stripe"]
    LOCK[("Ticket Lock<br/>(Redis)<br/>{ticketId: userId} TTL 10 min")]
    DB[("Database<br/>(PostgreSQL)<br/>Show, Theatre, Movie, Ticket, Booking")]
    C --> CDN
    CDN --> GW
    GW -->|"view(showId)"| SS
    GW -->|"GET /search?term={term}&location={location}<br/>&type={type}&date={date} -> Show[] (partial)"| SEARCH
    GW --> WQ
    WQ -->|"reserve(ticketId, userId)<br/>confirm(ticketId, userId, paymentDetails)"| BS
    SS --> CACHE
    SS --> DB
    SEARCH --> ES
    DB -->|"CDC"| ES
    BS --> DB
    BS --> LOCK
    BS --> STRIPE
```

### Deep dives: bad, good, great

**1. Holding seats during checkout.**
- *Bad:* a long-running database lock (`SELECT FOR UPDATE`) held while the user pays. Ties up connections and gets stuck if the app crashes.
- *Good:* a ticket status (available, reserved, booked) with an expiry, and a cron job that releases expired holds. Releases are late, and if the job fails, seats look taken.
- *Great:* treat "reserved but expired" as free, and reserve in a short transaction that checks both conditions.
- *Great:* a **Redis lock** per ticket (`SET NX EX 600`, value = user ID). It expires on its own. Show holds on the seat map with a **sorted set scored by expiry**, not a plain set. If Redis dies we still never double book, because the database write uses OCC. If the hold expires mid-payment, one write fails and we refund it.

**2. Scaling show pages.**
- *Great:* read-through **Redis** cache for show, movie and theatre data, invalidated by triggers and TTLs. Stateless Show Service scaled horizontally behind a load balancer.

**3. A blockbuster's booking rush.**
- *Good:* push seat changes with **SSE**. Fine for normal shows, but chaotic when the map empties in seconds.
- *Great:* a **virtual waiting queue** (Redis sorted set). Users wait before seeing the seat map, get position updates, and are let in a few at a time. The Booking Service only accepts reservations from admitted users.

**4. Fast search.**
- *Good:* indexes and query tuning. Doesn't help partial text matches.
- *Good:* full-text indexes in the database (PostgreSQL GIN). Faster, but harder to maintain.
- *Great:* **Elasticsearch** with an inverted index and fuzzy matching, kept in sync with **CDC**.

**5. Repeated searches.**
- *Good:* cache search results in Redis, with the key built from every parameter and a TTL. Invalidation is hard.
- *Great:* Elasticsearch's built-in query and request caches, plus a **CDN** for non-personalised results.

### Things worth saying out loud

- "Browsing should never go down, but booking must be correct. Those are two different consistency choices."
- "Database locks are for milliseconds, not for the five minutes someone spends typing a card number."
- "Redis gives us a hold that expires on its own, which PostgreSQL can't do per row."
- "The lock decides who gets to pay, but the database decides who gets the seat."
- "The webhook must be idempotent, because Stripe will retry."
- "For the biggest releases, the answer isn't a faster seat map. It's a waiting room."
- "Sharing one database across services is fine here, because booking needs transactions across tightly linked tables."

### Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| Booking several seats at once? | Lock in sorted order and release on failure, or use a Lua script on one node |
| Hold expires during payment? | Conditional database write fails for the loser, who gets an automatic refund |
| Webhook never arrives? | Reconciliation job checks Stripe and either confirms or refunds |
| Redis loses its locks? | Short-term bad experience, never a double booking |
| How to shard? | By city or theatre, so one booking stays on one shard |
| Can the CDN cache seat availability? | No. Only non-personalised search results |

### What's expected at each level

- **Mid-level:** clear API and data model, a working design for viewing and booking, and at least the *good* status-plus-cron solution for holds.
- **Senior:** a quick high-level design, then deep on search (Elasticsearch), seat holds (distributed lock) and popular shows, with sharding, replication and clear trade-offs.
- **Staff+:** deep on two or three areas, raise problems before you're asked, and bring real-world experience.

### Red flags

Trusting user IDs or prices from the client. Long-running database locks. Only a cron job to release holds. Showing held seats from a plain Redis set. `LIKE '%term%'` search. A non-idempotent payment webhook. "More servers" as the plan for a blockbuster.

[Back to index](#index)

---

## 14. Design a Multi-Tenant SaaS Platform: Quick Recap <a id="topic-multi-tenant-saas"></a>

> A 5-minute refresher. Full walkthrough: [14-multi-tenant-saas-detailed.md](14-multi-tenant-saas-detailed.md). There is no Hello Interview breakdown for this topic. Based on the [AWS SaaS Lens](https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/saas-lens.html), [SaaS Tenant Isolation Strategies](https://docs.aws.amazon.com/whitepapers/latest/saas-tenant-isolation-strategies/saas-tenant-isolation-strategies.html), [SaaS Architecture Fundamentals](https://docs.aws.amazon.com/whitepapers/latest/saas-architecture-fundamentals/saas-architecture-fundamentals.html), the Azure [multitenant guidance](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/overview) and [tenancy models](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/considerations/tenancy-models), the [Noisy Neighbor antipattern](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/noisy-neighbor/noisy-neighbor), [PostgreSQL row security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) and [shuffle sharding](https://aws.amazon.com/builders-library/workload-isolation-using-shuffle-sharding/).

### The story in 30 seconds

Each customer company is a **tenant**. Signup creates a row in the **tenant catalog** and an admin user whose token carries a **`tenant_id`**. Every request goes through the **gateway**, which reads the tenant from the signed **JWT** (never from the request), looks the tenant up in the catalog, applies **per-tenant rate limits**, and routes to the tenant's home. Small tenants share a **pool** (shared tables, `tenant_id` on every row, **row-level security**). Enterprise tenants can get a **silo** (their own database or stack). Usage events flow through **Kafka** into hourly totals that drive **quotas and billing**. Schema changes roll out in **waves**.

### Requirements

**Functional.**

1. A new customer can sign up and get a working tenant with an admin who can invite users.
2. Tenant users can sign in and use the product, and only see their own tenant's data.
3. Tenant admins can change settings, and we can toggle features per tenant or plan.
4. The platform measures usage per tenant and bills by plan (free, standard, enterprise).

*Out of scope:* SSO and SCIM details, plugins, white-labelling, the product features themselves.

**Non-functional.** The system should:

1. Guarantee tenant isolation: no cross-tenant access, even with a bug in our code.
2. Be fair: one noisy tenant can't slow down the others.
3. Scale cost-efficiently to ~100k tenants. A free tenant costs close to nothing.
4. Be easy to run at fleet scale: instant self-serve onboarding, zero-downtime migrations.

*Out of scope:* full compliance programme, multi-region DR, general monitoring, CI/CD.

### Numbers worth remembering

- **100k tenants**: ~95k free or tiny, ~5k standard, a few hundred enterprise. **10M users**, **~50k requests per second** at peak.
- The **top 1% of tenants can be 40%+ of traffic**. One whale might send 2,500 requests per second.
- **A database per tenant for everyone is ~$2.5M a month** (100k × ~$25), mostly idle. That's why the pool exists.
- Up to **50k usage events per second**. Total them, don't write each one to a billing table.

### Entities and API

**Tenant**, **User**, **Plan**, **TenantConfig**, **UsageRecord**, business data with `tenant_id`, plus the **tenant catalog** (plan, status, cell, shard, region).

```text
POST  /tenants             { companyName, adminEmail, plan }  -> Tenant
POST  /auth/token          { email, password }                -> { accessToken }
GET   /projects                                               -> Project[]
POST  /tenants/me/users    { email, role }                    -> User
PATCH /tenants/me/config   { key, value }                     -> TenantConfig
GET   /tenants/me/usage                                       -> UsageSummary
```

Never trust the client for the tenant. It comes from the signed token only. `me` means "the tenant in my token".

### High-level design, step by step

1. **Onboarding.** The Onboarding Service creates the tenant in the catalog as *provisioning*, creates the admin user in the identity provider with the `tenant_id`, creates a Stripe customer, then marks the tenant *active*. Every step can be retried safely.
2. **Tenant context.** The identity provider issues a JWT with a `tenant_id` claim. The gateway checks it, looks up the tenant in the catalog (cached), and passes tenant context to the App Service, which scopes every query by `tenant_id`.
3. **Config and flags.** A Tenant Config Service layers platform defaults, plan defaults and tenant overrides, cached per tenant. Code checks flags with the tenant as input.
4. **Metering and billing.** The gateway and services publish usage events to Kafka. A Metering Service totals them per tenant and hour. A Billing Service applies pricing and reports to Stripe.

### Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UC["User Client<br/>(Web/Mobile)"]
    AC["Admin Client<br/>(Web)"]
    IDP["Identity Provider<br/>- JWT with tenant_id"]
    GW["API Gateway & Tenant Router<br/>- Validates JWT<br/>- Tenant context<br/>- Per-tenant rate limits<br/>- Routes to cell or silo"]
    RL[("Rate Limit Store<br/>- Redis<br/>- Bucket per tenant")]
    CAT[("Tenant Catalog<br/>- plan, status<br/>- cell, shard, region")]
    OS["Onboarding Service<br/>- Durable workflow"]
    CFG["Tenant Config Service<br/>- Settings and flags"]
    subgraph POOL["Pool Cell (free and standard)"]
        PAPP["App Service<br/>- Shared by many tenants"]
        PDB[("Shared DB shards<br/>- tenant_id on every row<br/>- Row-level security")]
    end
    subgraph SILO["Enterprise Silo"]
        SAPP["App Service<br/>- One tenant"]
        SDB[("Dedicated DB")]
    end
    UQ[["Usage Queue<br/>(Kafka)"]]
    MS["Metering Service<br/>- Hourly totals"]
    BS["Billing Service"]
    BILL["Billing Provider<br/>(Stripe)"]
    MO["Migration Orchestrator<br/>- Waves"]
    UC -->|"sign in"| IDP
    UC --> GW
    AC --> GW
    GW --> RL
    GW -->|"cached lookup"| CAT
    GW -->|"createTenant()"| OS
    GW -->|"updateConfig()"| CFG
    GW -->|"pool tenant"| PAPP
    GW -->|"silo tenant"| SAPP
    OS --> CAT
    OS --> IDP
    PAPP --> PDB
    SAPP --> SDB
    PAPP --> CFG
    PAPP -->|"usage events"| UQ
    SAPP -->|"usage events"| UQ
    UQ --> MS
    MS --> BS
    BS --> BILL
    MO -.->|"migrate in waves"| PDB
    MO -.->|"migrate in waves"| SDB
```

### Deep dives: bad, good, great

**1. Silo, pool or bridge?**
- *Bad:* a database per tenant for everyone. Isolation is easy, but cost, connections and migrations explode at 100k tenants.
- *Good:* shared tables with `tenant_id` (pool). Cheap and instant, but isolation depends on code, and one whale affects the whole shard.
- *Great:* **tiered**. Pool for free and standard, silo for enterprise, shared platform services for all. Same code everywhere, the catalog decides where each tenant lives. Silo onboarding runs as a durable workflow.

**2. Preventing cross-tenant leaks.**
- *Bad:* trust every developer to write `WHERE tenant_id = ?`.
- *Good:* a tenant-aware data layer that adds the filter automatically, with the tenant taken only from the token.
- *Great:* **defence in depth**. PostgreSQL row-level security with `SET LOCAL app.tenant_id` per transaction, tenant-scoped credentials for object storage, the tenant in every cache key and message, and automated cross-tenant access tests.

**3. Noisy neighbours.**
- *Bad:* one global rate limit. Everyone gets throttled because of one tenant.
- *Good:* **per-tenant token buckets** in Redis, limits from the plan, plus daily quotas.
- *Great:* fairness on every shared resource: fair job scheduling, per-tenant concurrency caps, statement timeouts, moving whales to their own shard, cell or silo. *(extra)* Shuffle sharding limits how many tenants one bad actor can hurt.

**4. Routing and sharding.**
- *Bad:* `hash(tenant_id) % N`. Adding a shard moves everyone, and you can't move one tenant.
- *Good:* consistent hashing. Less movement, still no control.
- *Great:* **tenant catalog as a directory** of cell, shard and region, cached at the gateway. Keys start with `tenant_id`, so a tenant lives on one shard. Cache keys are tenant-prefixed.

**5. Migrations across many databases.**
- *Bad:* migrate on app startup, everywhere at once.
- *Good:* an orchestrator that migrates in batches and records each database's schema version.
- *Great:* **expand and contract** so code supports schema N and N-1, rolled out in **waves** (internal, canary cell, pool cells, silos) that stop automatically on errors.

**6. Metering and billing.**
- *Bad:* a database counter update on every request.
- *Good:* usage events through Kafka, totalled by a Metering Service.
- *Great:* dedupe by `eventId`, hourly totals with a grace period for late events, idempotent reports to Stripe, daily reconciliation. Quotas use fast counters, bills use closed totals.

### Things worth saying out loud

- "The tenant comes from the signed token. Never from the URL or body."
- "The token says who you are. The catalog says where you live and what you're allowed."
- "I'd pick the isolation model per tier: pool for the long tail, silo for enterprise. Same code, different deployment."
- "Row-level security means a forgotten WHERE clause doesn't become a data leak."
- "A global rate limit punishes everyone for one tenant. Limits have to be per tenant."
- "Every key starts with tenant_id, so a tenant always lives on one shard and is easy to move, export or delete."
- "Schema changes must be backwards compatible, because tenants migrate at different times."

### Quick follow-up answers

| Question | Short answer |
|---|---|
| Pool tenant upgrades to a silo? | Build the silo, copy rows by `tenant_id`, sync with change data capture, pause writes, flip the catalog |
| Tenant leaves? | Block it, offer export, delete by `tenant_id` everywhere. *(extra)* Per-tenant keys allow crypto-shredding |
| EU data in the EU? | `region` in the catalog, place the tenant in an EU cell |
| Support needs to see data? | Audited break-glass access, short-lived and scoped to one tenant |
| Restore one pooled tenant? | Restore the backup elsewhere, copy back that tenant's rows |
| User in several tenants? | One token per tenant. Switching tenant means a new token |

### What's expected at each level

- **Mid-level:** tenant from the token, shared tables with `tenant_id`, per-tenant rate limits, and knowing why a database per tenant is expensive.
- **Senior:** a quick high-level design, then deep on at least two of: tiered isolation, row-level security and defence in depth, noisy neighbours, catalog-based routing.
- **Staff+:** deep on three or more, plus migrations in waves, moving tenants between pool and silo, cells, metering correctness and offboarding, all tied back to cost and contracts.

### Red flags

Trusting a tenant id from the client. One isolation model for everyone. A database per tenant with no cost maths. No database-level safety net for isolation. Cache keys without the tenant. Only a global rate limit. Hash-mod sharding. Migrating every tenant at once.

[Back to index](#index)

---

## 15. Design a News Feed (Facebook-style): Quick Recap <a id="topic-news-feed"></a>

> A 5-minute refresher. Full walkthrough: [15-news-feed-detailed.md](15-news-feed-detailed.md). Based on [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/fb-news-feed) ([video](https://youtu.be/NxmJPEgq8zM)), with extras from [ByteByteGo](https://bytebytego.com/courses/system-design-interview/design-a-news-feed-system), [TechPrep](https://www.techprep.app/system-design/high-level-design/news-feed/solution) and [a second video](https://www.youtube.com/watch?v=gbysuvl2TZo).

### The story in 30 seconds

A user creates a post and the **Post Service** saves it in **DynamoDB**. Instead of building feeds when people read them, we build them when posts are written: the Post Service drops a message on a **queue**, and **Feed Workers** add the post ID to the **precomputed feed** of every follower. The exception is **celebrities**: we don't fan out their posts, and the **Feed Service** merges them in at read time instead. Post content is served from a **replicated Redis cache** so viral posts don't melt a single node. Pages use a **timestamp cursor**.

### Requirements

**Functional.** Users should be able to:

1. Create posts.
2. Follow other people.
3. View a feed of posts from people they follow, newest first.
4. Page through their feed.

*Out of scope:* likes, comments, private posts.

**Non-functional.** The system should:

1. Be highly available. Posts can take up to 1 minute to appear (eventual consistency).
2. Post and load the feed in under 500 ms.
3. Handle 2 billion users.
4. Allow unlimited follows and unlimited followers.

### Numbers worth remembering

- Precomputed feed of **~200 post IDs** at ~10 bytes each is **~2 KB per user**, so **~4 TB** for 2 billion users. Cheap.
- Up to **1 minute** of staleness is what lets us fan out in the background.
- *(extra)* Reads outnumber writes by roughly **50 to 1**. That's why we pay at write time.

### Entities and API

**User**, **Follow**, **Post**.

```text
POST /posts             { content }                     -> { postId }
PUT  /users/:id/follow  { }                             -> 200 OK
GET  /feed?pageSize=&cursor=                            -> { items: Post[], nextCursor }
```

`PUT` makes following idempotent, so a double-click is harmless. The cursor is the timestamp of the oldest post you've seen. The user always comes from the JWT.

### High-level design, step by step

1. **Create posts.** Client → API Gateway → Post Service → Posts table in DynamoDB. The service is stateless, so add servers to scale.
2. **Follow.** Follow Service writes to a Follow table (`userFollowing` PK, `userFollowed` SK). A reversed **Follow GSI** answers "who follows this user?"
3. **View feed.** Feed Service gets everyone you follow, reads their posts from a **Post GSI** (`creatorId` PK, `createdAt` SK), merges and sorts. Works, but won't scale. Say so.
4. **Paginate.** Same thing, but only posts older than the cursor.

### Final design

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
    W["Feed Workers"]
    PC[("Post Cache<br/>Redis<br/>(replicated)")]
    DB[("DynamoDB<br/>Posts + Post GSI<br/>Follow + Follow GSI<br/>PrecomputedFeed")]
    C --> GW
    GW --> PS
    GW --> FS
    GW --> FD
    PS --> DB
    PS -->|"Post Create"| Q
    Q --> W
    W --> DB
    FS --> DB
    FD --> DB
    FD --> PC
    PC --> DB
```

### Deep dives: bad, good, great

**1. Users who follow a huge number of people.**
- *Bad:* build the feed on every read (**fan-out on read**). Thousands of queries per request.
- *Great:* **precompute the feed** (**fan-out on write**). A PrecomputedFeed table with the latest ~200 post IDs per user. Fall back to the naive path for very old posts. Also ask: can the product cap follows?

**2. Users with a huge number of followers (the celebrity problem).**
- *Bad:* the Post Service writes to every follower's feed directly. Too many connections, too slow, and wildly uneven load.
- *Good:* a **queue (SQS) and Feed Workers** do the fan-out in the background. Big jobs need splitting into chunks.
- *Great:* **hybrid**. A `precomputed` flag on Follow. Workers skip big accounts, and the Feed Service merges their recent posts in at read time. Tune the follower threshold.

**3. Uneven reads (hot posts).**
- *Good:* a **sharded Redis post cache** with long TTL and LRU eviction. Invalidate on edit. But one viral post still lands on one node.
- *Great:* a **replicated post cache**. Independent copies behind a load balancer, any copy serves any post. N times the throughput for a hot key, at the cost of holding fewer distinct posts.

### Things worth saying out loud

- "I'll get a naive version working end to end, then fix scaling in the deep dives."
- "Reads vastly outnumber writes, so I'll do the work when posts are written."
- "We have a 1-minute budget, so fan-out can go through a queue."
- "Fan-out on write for normal accounts, fan-out on read for celebrities. Most users get a mix."
- "We don't need a graph database. All our follow queries are one step."
- "A cache keyed by post ID has the same hot key problem as the table. Replicate it instead of sharding it."
- "Most people never scroll past a few hundred posts, so 200 IDs per feed is enough."

### Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| New follow, old posts missing? | Optional backfill job on the queue, or just show new posts from now on |
| Unfollow or deleted post? | Filter at read time, clean up the stored feed later |
| How does the feed show author name and photo? | Hydrate IDs from the Post Cache and a User Cache |
| Images and video? | Blob storage + CDN. Posts only hold URLs |
| Feed in DynamoDB or Redis? | Either. Redis is faster but must be capped and rebuildable |
| Ranked feed? | Same candidate pipeline, then score a few hundred and cut. Cursor becomes an opaque token |
| Spam? | Rate-limit posting per user at the gateway |

### What's expected at each level

- **Mid-level:** clear API and data model, a working high-level design. Some *good* solutions are a bonus.
- **Senior:** fast high-level design, then deep on at least two dives. Know fan-out on read, on write and hybrid, and raise the problems yourself.
- **Staff+:** cover all the deep dives (or new ones), raise problems early, and talk about performance tuning from real experience.

### Red flags

Getting lost in one scaling problem before the design is complete. Building every feed on read. Fan-out on write for celebrities. Fan-out inside the post request. Storing full posts in every feed. A sharded cache with no answer for hot keys. Page numbers instead of a cursor.

[Back to index](#index)

---

## 16. Design a Notification System: Quick Recap <a id="topic-notification-system"></a>

> A 5-minute refresher. Full walkthrough: [16-notification-system-detailed.md](16-notification-system-detailed.md). Based on [Interview With Bunny](https://www.interviewwithbunny.com/systemdesign/15) ([video](https://youtu.be/Yv9q8d11Y7k)).

### The story in 30 seconds

A client service (say, an order service) calls us with a **template id**, a **recipient** and some **variables**. The **Notification Svc** fills in the template, checks the user's **preferences**, and saves the notification plus an **outbox** row in **one transaction**. A **CDC publisher** moves outbox rows into **Kafka**, on a topic picked by **priority and channel**, so OTPs never wait behind marketing mail. **SMS, Email and inAPP provider services** check they haven't sent it already, take a token from a shared **rate limiter**, and call Twilio, SendGrid or FCM/APNs. Temporary failures go to a **retry topic** with backoff, then a **dead letter queue**. Provider callbacks flow through a **delivery_status** topic to update status and feed **reporting**.

### Requirements

**Functional.** Clients should be able to:

1. Send a notification over email, SMS, push or in-app.
2. Create and manage templates with placeholders.
3. Send now or schedule for later.
4. Track delivery status and get reports.

And users should be able to:

5. Set preferences per channel and type, which the system must honour.

*Out of scope:* building our own delivery networks, a full campaign tool, open and click analytics, the in-app inbox UI.

**Non-functional.** The system should:

1. Handle 1M+ notifications per minute at peak.
2. Favour availability over consistency. Status can lag a little.
3. Deliver OTPs and other urgent messages within about 10 seconds.
4. Guarantee at-least-once delivery. Nothing is lost, failures are retried.

*Out of scope:* deep compliance work, monitoring, multi-region failover.

### Numbers worth remembering

- **1M per minute is about 17k per second**, and more sends than that once a request asks for several channels.
- Provider limits are the real ceiling. The source's examples: **Twilio ~100 SMS/s, SendGrid ~50 emails/s on a basic plan, FCM ~10k pushes/s**.
- OTP codes live in Redis for **5 minutes**. Retries back off **1, 5, 15 minutes**, then go to the DLQ.
- Template cache **1 hour**, preference cache **24 hours**. Notifications partitioned **monthly**, kept **6 months**.

### Entities and API

**User + Client**, **NotificationPreferences**, **NotificationContent**, **Template**, **DeliveryStatus** (plus a **Notifications_outbox** table for reliability).

```text
POST /api/v1/notifications                         { templateId, recipientId, variables,
                                                     channels?, priority?, scheduledAt? } -> notificationId
GET  /api/v1/notifications/{notificationId}/status                                         -> DeliveryStatus
POST /api/v1/templates                             { name, channel, subject?, body, variables[] } -> Template
GET  /api/v1/templates/{templateId}/{version}                                              -> Template
PUT  /api/v1/preferences                           { externalUserId, preferences }        -> Success/Error
```

The client id comes from the API key, not the body. Templates are versioned and never edited in place.

### High-level design, step by step

1. **Send.** Client to API Gateway to Notification Svc, which hands the message to the Notification Provider layer and on to SendGrid, Twilio or FCM/APNs.
2. **Templates.** The Template Svc stores versioned templates. The Notification Svc fetches the active one, checks all variables are present, and renders it.
3. **Preferences.** The User Preference Svc stores channels, types and do-not-disturb per user. The Notification Svc drops any channel or type the user turned off.
4. **Now or later.** Save every notification as PENDING or SCHEDULED, return the id right away, and send through Kafka to SMS, Email and inAPP provider services. A scheduler picks up due scheduled rows.
5. **Status and reporting.** Providers report SENT, then webhooks report DELIVERED or FAILED. These go through a delivery_status topic to the Dlvy Cons, which updates the database and writes events to BigQuery for the Reporting Svc.

### Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CL["Clients<br/>(Amazon/Uber)"]
    GW["API Gateway & Load Balancer<br/>- authentication & authorization<br/>- rate limiting<br/>- routing"]
    TS["Template Svc"]
    TDB[("Template DB")]
    NS["Notification Svc<br/>- Renders template<br/>- Checks preferences<br/>- Writes notification + outbox"]
    OB[("Notifications +<br/>Notification Outbox<br/>- Postgres")]
    CDC["CDC"]
    Q[["Notification Queue (Kafka)<br/>- critical / standard<br/>- promotional / bulk<br/>- retry / dlq"]]
    OTP["OTP Svc"]
    PRV["SMS / Email / inAPP<br/>Svc Providers<br/>- Idempotency check<br/>- Rate limit"]
    RL[("Rate Limiter<br/>- Redis")]
    EXT["Twilio/MSG91<br/>SendGrid/AmazonSES<br/>FCM/APNS"]
    DEV["End User"]
    DK[["Kafka<br/>(delivery_status)"]]
    DC["Dlvy Cons"]
    BQ[("Notification Evnt<br/>(BQ)")]
    RS["Reporting Svc"]
    UPS["User Preference Svc"]
    UK[["Kafka<br/>(user_preference)"]]
    UPC["User Pref Consumer"]
    UPDB[("UserPref DB")]
    UC[("userpref cache<br/>- Redis")]
    CL --> GW
    GW --> TS
    GW -->|"send, getStatus"| NS
    GW --> UPS
    GW --> RS
    TS --> TDB
    NS --> TS
    NS --> OB
    NS --> UC
    OTP -->|"critical"| NS
    CDC --> OB
    CDC -->|"publish"| Q
    Q --> PRV
    PRV --> RL
    PRV --> EXT
    EXT -.->|"email, SMS, push"| DEV
    PRV --> DK
    DK --> DC
    DC --> OB
    DC --> BQ
    RS --> BQ
    UPS --> UK
    UK --> UPC
    UPC --> UPDB
    UPC --> UC
```

### Deep dives: bad, good, great

**1. Never lose a notification.**
- *Bad:* save to the database, then publish to Kafka. A crash in between loses the message.
- *Good (extra):* a sweeper that republishes rows stuck in PENDING. Slow and causes duplicates.
- *Great:* **transactional outbox**. Insert the notification and an outbox row in one transaction. A CDC publisher pushes unpublished rows to Kafka and marks them published. At-least-once.

**2. Never send twice.**
- *Bad:* trust the queue.
- *Great:* **idempotent consumers**. Check delivery_status for this notification and channel before sending, and skip if it exists. At-least-once plus idempotency feels like exactly-once to the user.

**3. OTPs stuck behind campaigns.**
- *Bad:* one queue for everything.
- *Great:* **topics per priority and channel** (critical, standard, promotional, bulk) with their own consumers. A dedicated **OTP Svc** stores the code in Redis for 5 minutes and sends it as critical, skipping the normal rate limit.

**4. Provider rate limits.**
- *Bad:* send as fast as possible and eat 429s.
- *Good (extra):* a limiter in each worker. Wrong as soon as you autoscale.
- *Great:* a **shared Redis token bucket** per provider (atomic Lua script). Backpressure into Kafka, a fallback provider behind a **circuit breaker**, and **bulk APIs** for campaigns.

**5. Failed sends.**
- *Bad:* retry immediately in a loop.
- *Good (extra):* back off inside the consumer. Blocks the partition.
- *Great:* a **retry topic** with 1, 5, 15 minute backoff, then a **DLQ** and an alert. Never retry permanent failures (bounce, invalid number, APNs 410), and delete dead device tokens.

**6. Fast template and preference lookups.**
- *Bad:* read Postgres on every send.
- *Good:* Redis cache with a TTL. Templates are safe because versions are immutable. Preferences can be stale for hours.
- *Great:* preference changes go through a **user_preference** Kafka topic, and a consumer refreshes the cache right away.

**7. Scaling to 1M+ a minute.**
- *Bad:* one big database, fixed workers.
- *Great:* **partition tables by month** and archive after 6 months, **autoscale consumers on lag**, batch bulk sends and webhook updates, and pre-aggregate reports.

### Things worth saying out loud

- "We can't write to Postgres and Kafka atomically, so we write to an outbox table in the same transaction and publish from there."
- "At-least-once plus idempotent consumers is how the user sees each message once."
- "OTPs get their own topic and workers, so a marketing blast can't delay a login."
- "Providers are the bottleneck, not our API, so we rate-limit with a shared token bucket and let Kafka absorb the backlog."
- "Retry temporary failures with backoff, never permanent ones, and park the rest in a dead letter queue."
- "Templates are immutable versions, which makes caching, auditing and rollback easy."
- "Return the notification id right away. The client never waits on SendGrid."

### Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| In-app message to an online user? | Save it to the inbox, push over WebSocket if connected, otherwise send a push |
| User has three devices? | Send to every token, one delivery row per device, drop invalid tokens |
| Stop spamming users? | Per-user frequency caps in Redis and quiet hours, never for OTPs |
| Kafka or SQS? | Kafka for throughput and replay. SQS gives easy delays and DLQs. Both work |
| Client retries the same request? | Idempotency key with a unique index returns the same notificationId |
| Cancel a scheduled message? | Set it to CANCELLED, the scheduler skips it |

### What's expected at each level *(extra)*

- **Mid-level:** a working design with templates, preferences and a queue, plus some idea of retries.
- **Senior:** quick high-level design, then deep on at least two of outbox, idempotency, priority topics and rate limiting.
- **Staff+:** raise the dual write problem unprompted, and cover retries with a DLQ, provider failover, cache freshness, retention and compliance.

### Red flags

Writing to the database and Kafka separately. No idempotency check. OTPs in the same queue as marketing. Ignoring provider limits. Retrying bounces and dead tokens. Skipping or over-caching preferences. Editing templates in place. Making the client wait on the provider.

[Back to index](#index)

---

## 17. Design an Order Management System: Quick Recap <a id="topic-order-management-system"></a>

> A 5-minute refresher. Full walkthrough: [17-order-management-system-detailed.md](17-order-management-system-detailed.md). There's no Hello Interview breakdown for this exact topic. Based on industry practice and the Hello Interview [Multi-step Processes pattern](https://www.hellointerview.com/learn/system-design/patterns/multi-step-processes), the [Ticketmaster breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/ticketmaster), and microservices.io on [Saga](https://microservices.io/patterns/data/saga.html), [Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html) and [CQRS](https://microservices.io/patterns/data/cqrs.html).

### The story in 30 seconds

The customer places an order with an **idempotency key**, so retries never create a second order. We **reserve** the stock with a **conditional decrement** and a **15-minute hold**, and save the order as **payment pending**. The customer pays on the **payment provider's** page, and the provider's **webhook** tells us it worked. The **Order Service** runs the whole thing as a **saga**: confirm the order and commit the stock, or release the stock and cancel. Every change also writes an **outbox** row, which gets published to **Kafka**, which feeds fulfillment, notifications and a fast **order history** read model. Flash sales go through a **waiting room** and a **Redis** stock gate first.

### Requirements

**Functional.** Customers should be able to:

1. Place an order for the items in their cart.
2. Pay for the order.
3. See order status and history (confirmed, shipped, delivered).
4. Cancel before shipping and get a refund.

*Out of scope:* catalog, search and cart, promotions, returns (follow-up), split shipments, marketplace sellers.

**Non-functional.** The system should:

1. Never oversell.
2. Never create duplicate orders or charge twice.
3. Stay available and handle flash-sale spikes of 100x.
4. Load status and history in under 200 ms. A few seconds of delay is fine.

*Out of scope:* fraud, tax, multi-currency, monitoring, CI/CD.

### Numbers worth remembering

- **10M orders a day is only ~120 per second.** Normal load is easy for one relational database.
- The hard part is a **flash sale**: 1M people, 10,000 units, one inventory row. The hot row is the problem, not total traffic.
- Reservations hold stock for **10–15 minutes**. Idempotency records live for **~24 hours**.

### Entities and API

**Customer**, **Product (SKU)**, **Inventory**, **Reservation**, **Order**, **Payment**, **Shipment**.

```text
POST /orders                     Idempotency-Key, { items, shippingAddressId } -> Order
POST /orders/:orderId/payment    {}                                          -> { clientSecret }
POST /webhooks/payments          signed provider event                       -> 200
GET  /orders/:orderId                                                         -> Order
GET  /orders?cursor=&limit=                                                   -> Order[]
POST /orders/:orderId/cancel                                                  -> Order
```

Never trust the client. The customer comes from the JWT, and prices come from the Pricing service, not the request body.

### High-level design, step by step

1. **Place order.** The Order Service checks the idempotency key, gets prices, and asks the Inventory Service to reserve the stock for 15 minutes. It saves the order as *payment pending*.
2. **Pay.** The Payment Service creates a payment with the provider, using the order ID as the provider's idempotency key. The customer pays on the provider's form. The provider's webhook tells us it worked, and the order becomes *confirmed* and the stock is committed.
3. **Status and history.** The Fulfillment Service sends confirmed orders to the warehouse and records *shipped* and *delivered* from carrier callbacks. The Notification Service emails on each change.
4. **Cancel.** Before payment, release the stock. After payment but before shipping, stop the pick, release the stock and refund. After shipping, it's a return.

### Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CC["Customer Client<br/>(Web/iOS/Android)"]
    WR["Waiting Room<br/>- Flash sales only"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    OS["Order Service<br/>- Idempotent order creation<br/>- Saga orchestrator<br/>- Order state machine"]
    IS["Inventory Service<br/>- Conditional decrement<br/>- Reservations with TTL"]
    GATE[("Stock Gate<br/>- Redis<br/>- Hot SKU counters")]
    PS["Payment Service<br/>- Payments and refunds<br/>- Verifies webhooks"]
    PSP["3rd Party<br/>Payment Provider"]
    ODB[("Order DB<br/>PostgreSQL<br/>Order, Inventory, Reservation,<br/>Payment, Outbox")]
    REL["Outbox Relay<br/>(CDC)"]
    K[["Order Events<br/>(Kafka)"]]
    FS["Fulfillment Service<br/>- Warehouse and shipments"]
    NS["Notification Service<br/>(Email, Push)"]
    PROJ["Order History Projector"]
    RDB[("Order History<br/>- DynamoDB")]
    REC["Reconciliation Jobs"]
    CC --> WR
    WR --> GW
    CC --> GW
    CC -.->|"enter card details"| PSP
    GW -->|"placeOrder()<br/>cancelOrder()"| OS
    GW -->|"listOrders()"| RDB
    GW -->|"hot SKU check"| GATE
    OS --> IS
    OS --> PS
    OS --> ODB
    IS --> ODB
    PS --> ODB
    PS --> PSP
    PSP -.->|"webhooks"| PS
    ODB --> REL
    REL --> K
    K --> FS
    K --> NS
    K --> PROJ
    PROJ --> RDB
    FS -->|"status updates"| OS
    REC --> ODB
    REC --> PSP
```

### Deep dives: bad, good, great

**1. Overselling.**
- *Bad:* read the stock, then write it. Two buyers both see 1 and both buy.
- *Good:* `SELECT ... FOR UPDATE` row lock. Correct, but everyone queues on one row.
- *Great:* **conditional decrement** (`... WHERE on_hand - reserved >= qty`, 0 rows means sold out) plus a **reservation with a 15-minute TTL**. Commit on payment, release on cancel, and a sweeper releases expired holds. Optimistic locking with a `version` column for multi-field updates.

**2. Duplicate orders and double charges.**
- *Bad:* disable the button and hope.
- *Good:* client-generated **idempotency key** with a unique constraint.
- *Great:* an **idempotency record** (in progress or completed, plus a request hash), kept for ~24 hours. Pass the order ID as the provider's idempotency key, dedupe webhooks by event ID, and make every status change conditional on the current state.

**3. Consistency across order, inventory and payment.**
- *Bad:* two-phase commit. The payment provider won't join it, and locks get stuck.
- *Good:* **choreography saga**: services react to each other's events. Hard to follow once there are many steps.
- *Great:* **orchestrated saga** run by the Order Service (or Temporal / Step Functions), with a compensation for each step: release stock, refund, cancel. Put steps that can't be undone, like shipping, last.

**4. Losing events.**
- *Bad:* save to the database, then publish to Kafka. A crash in between loses the event.
- *Great:* **transactional outbox**. Write the event row in the same transaction, and a relay (polling or Debezium CDC) publishes it. At-least-once, so consumers must be idempotent. Key by order ID to keep order.

**5. Flash sales.**
- *Bad:* everyone hits the same database row.
- *Good:* a **virtual waiting room** that lets people in at a steady rate.
- *Great:* waiting room plus a **Redis `DECRBY` gate** per hot SKU, so only about as many people as there are units reach the database. Queue the order creation, split the hot row into buckets, and rate limit per customer. The database stays the source of truth.

**6. Fast order history.**
- *Bad:* call several services per order on every page load.
- *Good:* read replicas with a `(customer_id, created_at)` index and cursor pagination.
- *Great:* **CQRS read model**: a projector builds one document per order in DynamoDB, keyed by customer, from Kafka events. Eventually consistent, so show the just-returned response right after a write.

**7. Missing webhooks.** *(extra)*
- *Good:* poll the provider for payments stuck in pending.
- *Great:* webhooks plus a **daily reconciliation** against the provider's settlement report, and against warehouse stock counts. Mismatches go to an exceptions queue.

### Things worth saying out loud

- "We only need strong consistency for stock and for order and payment state. History and notifications can lag a few seconds."
- "Check and decrement in one statement, so the database rejects the sale if stock ran out."
- "We reserve, not sell, at checkout. The hold expires on its own if the customer walks away."
- "Every step that can be retried must be safe to retry: idempotency keys, conditional updates, deduped webhooks."
- "The provider's webhook is the source of truth for payment, not the client."
- "2PC doesn't work with an outside payment provider, so we use a saga with compensations."
- "Never write to the database and Kafka separately. Use an outbox."
- *(extra)* "Reconciliation is what catches the bugs everything else missed."

### Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| Returns? | A small saga: receive, inspect, restock, refund. Order goes to return requested, then refunded |
| Authorize or charge right away? | Authorize at checkout, capture at shipping, so a failed shipment just releases the hold |
| Price changed since the cart? | Price is fixed at `POST /orders` and copied onto the order. Ask the customer to confirm if it changed |
| Payment arrives after the hold expired? | Try to reserve again. If stock is gone, refund automatically |
| How to shard orders? | By customer ID. Inventory is keyed by SKU, and its problem is hot rows |
| Kafka exactly-once? | Doesn't cover database writes or provider calls. Use at-least-once and idempotent consumers |

### What's expected at each level

- **Mid-level:** a working design with clear statuses, atomic stock updates, and at least row locks and an idempotency key.
- **Senior:** go deep on at least two of reservations with TTL, end-to-end idempotency, sagas and the outbox, and explain why not 2PC.
- **Staff+:** deep on three or more, raise dual writes, late webhooks and Redis drift before being asked, and cover reconciliation and operations.

### Red flags

Trusting prices or totals from the client. Checking stock and decrementing it separately. Reservations that never expire. No idempotency key. Believing the client's "I paid". 2PC across services. Writing to the database and Kafka separately. Assuming exactly-once delivery. No reconciliation.

[Back to index](#index)

---

## 18. Design a Distributed Rate Limiter: Quick Recap <a id="topic-rate-limiter"></a>

> A 5-minute refresher. Full walkthrough: [18-rate-limiter-detailed.md](18-rate-limiter-detailed.md). Based on [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/distributed-rate-limiter) ([video](https://youtu.be/MIJFyUPG4Z4)).

### The story in 30 seconds

Every request hits the **API gateway** first. The gateway works out who the client is (user ID from the JWT, API key, or IP), finds the **rules** that apply, and checks each one against that client's **token bucket** in **Redis**. The check runs as one **Lua script**, so two gateways can't both spend the last token. If every rule passes, the request goes on to the server. If not, the client gets **429** with headers saying when to retry. Redis is **sharded by client key** (Redis Cluster) with **replicas** for failover, and rules are pushed to gateways by **ZooKeeper**.

### Requirements

**Functional.** The system should:

1. Identify clients by user ID, IP address or API key.
2. Limit requests based on configurable rules (for example, 100 per minute per user).
3. Reject requests over the limit with HTTP 429 and helpful headers.

*Out of scope:* analytics on rate-limit data, long-term storage of it.

**Non-functional.** The system should:

1. Add under 10 ms per check.
2. Be highly available. Eventual consistency is fine.
3. Handle 1M requests per second across 100M daily active users.

*Out of scope:* strong consistency across all nodes.

### Numbers worth remembering

- **1M checks per second**, each a read plus a write. This is a write-heavy problem.
- One Redis node does **~100k–200k ops per second**, so about **50k–100k checks**. We need **~10 shards**.
- Bucket state is two numbers per client. Buckets **expire after 1 hour** idle.
- Polling for rule changes every **30 seconds** is the simple option. Push is faster.

### Entities and interface

**Rule**, **Client**, **Request**.

```text
isRequestAllowed(clientId, ruleId) -> { passes: boolean, remaining: number, resetTime: timestamp }
```

### High-level design, step by step

1. **Identify clients.** Put the limiter in the **API gateway** (the bouncer at the door). In-process limiters only see their own traffic. A separate limiter service adds a network hop to every request. Identify by user ID (JWT), API key (`X-API-Key`) or IP (`X-Forwarded-For`). Layer rules (per user, per IP, per endpoint, global) and enforce the **strictest**.
2. **Limit with rules.** Pick an algorithm, then store its state in Redis so all gateways share it.
   - *Fixed window:* count per minute, resets on the minute. Simple, but allows 2x bursts at the boundary.
   - *Sliding window log:* store every timestamp. Exact, but memory-hungry.
   - *Sliding window counter:* weight last window's count by how far we are into this one. Cheap and close, but approximate.
   - *Token bucket:* tokens refill at a steady rate up to a max. Each request takes one. **Our pick.** Handles bursts, two values per client.

   Reading the bucket and then writing it back is a **race condition**. Do the whole read, calculate, write in one **Lua script**.
3. **Reject with 429.** Fail fast, don't queue. Send `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` and optionally `Retry-After`.

### Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["client"]
    GW["Api<br/>Gateways"]
    R[("Redis<br/>- Each shard keeps track of a<br/>different set of users 'buckets'")]
    SRV["Server"]
    ZK[("Zookeeper<br/>(or<br/>etcd...)<br/>- Maintains rules")]
    C --> GW
    GW -->|"Get bucket data"| R
    GW -->|"Success"| SRV
    GW -.->|"Reject, 429"| C
    ZK -.->|"watch<br/>rules"| GW
```

### Deep dives: bad, good, great

**1. Scaling to 1M requests per second.**
- *Bad:* one bigger Redis. Single-threaded, single point of failure.
- *Good:* shard by client key with **consistent hashing** in the gateway. All of a client's requests must hit the same shard.
- *Great:* **Redis Cluster**. 16,384 hash slots, routing handled by the client library.

**2. High availability.**
- *Good:* **fail closed** (reject when Redis is unreachable). Safe, but the API goes offline.
- *Good:* **fail open** (skip the check). Stays up, but can cascade if Redis failed because of load.
- Our pick for social media: **fail closed**, since limiter failures tend to happen during spikes.
- *Great:* prevent the outage. **Replicas per shard** with automatic failover (Redis Cluster), plus monitoring and alerts.

**3. Low latency.**
- *Good:* **connection pooling**. No handshake on every check.
- *Great:* pooling plus **gateways and Redis in each region**, with eventual consistency between regions. Local caching, pipelining and batching exist, but only mention them if asked.

**4. Hot keys.**
- *Good:* for legitimate heavy clients, **client-side limiting**, batching and premium tiers.
- *Great:* for abuse, also an **automatic blocklist** after repeated violations and **DDoS protection** (Cloudflare, AWS Shield). Give IP rules higher limits because of shared NATs.

**5. Changing rules on the fly.**
- *Good:* gateways **poll** a config store every ~30 s. Simple, but slow in an emergency.
- *Great:* **push** with ZooKeeper watches (or etcd, Redis Pub/Sub). Updates in seconds, but more moving parts.

### Things worth saying out loud

- "Limits have to be global, so the state can't live in one server's memory."
- "The gateway is the bouncer: blocked requests never reach the backend."
- "I'll use a token bucket because it allows short bursts but still caps the steady rate."
- "Read then write is a race. A Lua script makes the whole check atomic."
- "Shard by the same key we limit on, so each client's bucket lives in one place."
- "Fail open or fail closed depends on the system. Here I'd fail closed, because outages happen during spikes."
- "We fail fast with 429 instead of queuing, and tell the client when to retry."

### Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| Skip Redis on most requests? | Local counters synced every few hundred ms. Approximate, but fits eventual consistency |
| Clock differences between gateways? | Use `redis.call('TIME')` inside the Lua script |
| Global limit for the whole API? | Split the budget across gateways or across several sub-keys |
| Premium users at the gateway? | Put the tier in the JWT |
| Several rules in one script on Redis Cluster? | Use a hash tag like `{alice}` so the keys share a slot |
| Rolling out a new rule? | Shadow mode first, then a small share of traffic |

### What's expected at each level

- **Mid-level:** one algorithm explained well, limiter at the gateway, Redis for shared state, and a rough idea of sharding.
- **Senior:** compare algorithms, atomic checks, consistent hashing and Redis Cluster, fail open vs closed, and raise hot keys and latency yourself.
- **Staff+:** quick fundamentals, then multi-region, observability, rollouts and failure modes from real experience.

### Red flags

Counters in each server's memory. Separate read and write with no atomicity. Sliding window log at 1M rps with no memory plan. No `EXPIRE`. Sharding by the wrong key. Queuing rejected requests. No answer for "what if Redis is down?"

[Back to index](#index)

---

## 19. Design Uber: Quick Recap <a id="topic-uber"></a>

> A 5-minute refresher. Full walkthrough: [19-uber-detailed.md](19-uber-detailed.md). Based on [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/uber) ([video](https://youtu.be/lsKU38RKQSo)).

### The story in 30 seconds

The rider asks for a price and we save it as a **Fare**. When they book, they send only the `fareId`, so they can't change the price. We save the **Ride** and put a match request on a **queue**. The **Ride Matching Service** asks **Redis** for the closest drivers (drivers keep sending their location there), then offers the ride to **one driver at a time**. Each offer **locks** that driver for **10 seconds**. Accept and we're done. Decline or no answer, and we move to the next driver. Everything is **split by region**.

### Requirements

**Functional.** Riders should be able to:

1. Get a fare estimate from a start location to a destination.
2. Request a ride based on that estimate.
3. Get matched with a nearby, available driver.

And drivers should be able to:

4. Accept or decline a request and navigate to pickup and drop-off.

*Out of scope:* ratings, scheduled rides, ride types (X, XL, Comfort).

**Non-functional.** The system should:

1. Match quickly: under 1 minute, or fail.
2. Be strongly consistent on matching: a driver never gets two rides at once.
3. Handle big spikes, like 100k requests from one stadium.

*Out of scope:* GDPR, failover, monitoring, CI/CD.

### Numbers worth remembering

- **10M drivers pinging every 5 s = ~2M location writes per second.** This is the load that shapes the whole design. It can't go to the main database (on DynamoDB it would cost over $200k a day).
- Offers time out after **10 seconds**. Drivers silent for **~30 seconds** are treated as offline. Matching gives up after **~1 minute**.
- If Redis loses the location data, drivers refill it within **~5 seconds**.

### Entities and API

**Rider**, **Driver**, **Fare**, **Ride**, **Location**.

```text
POST  /fare               { pickupLocation, destination }  -> Fare
POST  /rides              { fareId }                       -> Ride
POST  /drivers/location   { lat, long }                    -> Success/Error
PATCH /rides/:rideId      { accept | decline }             -> Ride
```

Never trust the client. The user comes from the JWT, the server sets timestamps, and the price is looked up from the Fare.

### High-level design, step by step

1. **Fare estimate.** Rider → API Gateway → Ride Service. The Ride Service asks a mapping API for distance and time, calculates the price, saves a Fare and returns it.
2. **Request a ride.** `POST /rides` with the `fareId`. The Ride Service saves a Ride as *requested* and starts matching.
3. **Matching.** Drivers keep sending their location to the Location Service. The Ride Matching Service finds and ranks the closest available drivers.
4. **Accept.** The Notification Service pushes the offer to the top driver (APNs/FCM). The driver accepts, the Ride Service marks the ride *accepted* and returns the pickup location. If they decline, we try the next driver.

### Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    RC["Rider Client<br/>(iOS/Android)"]
    DC["Driver Client<br/>(iOS/Android)"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    RS["Ride Service<br/>- Handles fare estimation<br/>- Handles ride creation<br/>- Triggers matching workflow<br/>- Updates DB with driver accept/decline"]
    MAP["3rd Party<br/>Mapping Service"]
    Q[["Match Queue"]]
    RMS["Ride Matching Service<br/>- Matches drivers and riders"]
    LS["Location Service"]
    LDB[("Location DB<br/>- Redis<br/>- Stores drivers current<br/>locations as lat/long")]
    LOCK[("Distributed Lock<br/>- Redis<br/>- Check if a driver has an<br/>outstanding ride request")]
    NS["Notification Service<br/>(APN, FCM)"]
    DB[("DB<br/>DynamoDB or PostgreSQL<br/>Fare, Ride, Rider, Driver")]
    RC --> GW
    DC --> GW
    GW -->|"getFareEstimate()<br/>acceptOrDeclineRide()"| RS
    GW -->|"updateLocation()"| LS
    RS --> MAP
    RS --> DB
    RS --> Q
    Q --> RMS
    LS --> LDB
    RMS -->|"Fetch closest drivers"| LDB
    RMS --> LOCK
    RMS --> NS
    NS -.->|"Send driver noti to<br/>accept/decline ride"| DC
```

### Deep dives: bad, good, great

**1. Millions of location updates and "who's nearby?"**
- *Bad:* write every ping to the database and search raw lat/long. Too many writes, and searches scan everything.
- *Good:* batch the writes and use a spatial index (PostGIS, quadtree). Locations are a few seconds stale.
- *Great:* **Redis geo**. `GEOADD` on each ping, `GEOSEARCH` to find drivers within a radius. A second sorted set tracks last-seen times so we can remove offline drivers. Data in memory can be lost, but turning on persistence, adding replicas and the fact that drivers ping again within 5 s cover that.

**2. Too many pings.**
- *Great:* **adaptive intervals** in the driver app. Ping rarely when parked and often when moving fast or near a pickup. Don't neglect the client.

**3. Same driver gets two requests.**
- *Bad:* locks and timers in each server's memory. No coordination, and a crash leaves locks stuck.
- *Good:* store a status on the driver row in the database, plus a timer. The timer dies if the server crashes, so you need a cleanup job.
- *Great:* **Redis lock with a 10-second TTL**. It expires on its own if the driver doesn't answer.

**4. Requests dropped at peak or when a server crashes.**
- *Bad:* no queue.
- *Great:* **Kafka**, split by region, with more matching workers added as the queue grows. Commit the offset only after a match, so a crash just means another worker picks it up. Watch out for a slow request holding up the line.

**5. Driver doesn't respond.**
- *Good:* a **delay queue** (SQS) that checks back after 10 seconds. It gets messy when a driver accepts just as the timer fires.
- *Great:* **durable execution** (Temporal, Step Functions). One workflow per ride that offers, waits 10 seconds, and moves on, and it survives crashes.

**6. Scaling further.**
- *Bad:* bigger machines.
- *Great:* **shard everything by region**, add read replicas, and use consistent hashing to spread load. Only search across shards when a pickup is near a border.

### Things worth saying out loud

- "Driver locations change constantly and don't need to last, so they go in memory, not the main database."
- "A normal index sorts by one column, so it can't answer 'what's near me'. A geohash turns location into one number we can search by range."
- "A lock that expires on its own is safer than a timer in memory, because it still works if the server crashes."
- "Waiting on a human with a timeout is a job for a workflow engine. Uber actually built Cadence, which became Temporal."
- "Rides are local, so we split everything by region."
- "Don't forget the client: adaptive pings cut the load a lot."
- *(extra)* "The lock decides who gets the offer, but the database decides who gets the ride, with an update that only works if the ride is still *requested*."

### Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| How does the rider see the car move? | Location updates for that ride go over a WebSocket to the rider's app |
| Surge pricing? | Compare demand and free drivers per map cell, store the multiplier on the Fare, and let Fares expire |
| How to rank drivers? | Nearest 20 by straight line, then real driving time for those 20 |
| Redis goes down? | A replica takes over, and drivers refill it within ~5 s |
| Driver accepts right after the lock expired? | The database update only succeeds if the ride is still *requested* |
| Double-tap on "Request"? | `fare_id` is unique on rides, so the second tap returns the same ride |

### What's expected at each level

- **Mid-level:** a working high-level design, knowing you need a spatial index, and at least the *good* locking solution.
- **Senior:** a quick high-level design, then deep on at least two of location search, locking and queueing, with clear trade-offs.
- **Staff+:** deep on three or more areas, raise problems before you're asked, and bring real-world experience.

### Red flags

Trusting IDs, prices or timestamps from the client. Writing location pings to the main database. A normal index on lat/long. Locks or timers in memory. No queue. "Bigger servers" as the scaling plan.

[Back to index](#index)

---

## 20. Design a URL Shortener (Bitly): Quick Recap <a id="topic-url-shortener"></a>

> A 5-minute refresher. Full walkthrough: [20-url-shortener-detailed.md](20-url-shortener-detailed.md). Based on [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/bitly) ([video](https://youtu.be/iUU4O1sWtJA)).

### The story in 30 seconds

A user sends a long URL. The **Write Service** grabs the next number from a shared **Redis counter**, turns it into a short **base62** code (or uses their custom alias), and saves the mapping in the **database** with the short code as the primary key. When someone clicks the short link, the **Read Service** checks the **cache** first, then the database, and answers with a **302 redirect**. Reads outnumber writes about **1,000 to 1**, so we split reads from writes and lean hard on caching.

### Requirements

**Functional.** Users should be able to:

1. Submit a long URL and get a short one back, optionally with a custom alias and an expiration date.
2. Visit the short URL and be redirected to the original.

*Out of scope:* accounts and auth, click analytics.

**Non-functional.** The system should:

1. Guarantee unique short codes.
2. Redirect fast: under ~100 ms.
3. Be highly available (99.99%), preferring availability over consistency.
4. Scale to 1B URLs and 100M DAU.

*Out of scope:* real-time analytics consistency, spam and malicious URL filtering.

### Numbers worth remembering

- **100M DAU times 5 clicks = ~6k redirects per second**, and plan for **~600k per second** at peak.
- **~100k new URLs a day = ~1 write per second.** Writes are easy.
- **1B rows times ~500 bytes = ~500 GB.** Fits on one database.
- **1B in base62 is 6 characters** (`15ftgG`). Six characters last to ~56B URLs, seven to ~3.5T.
- Memory ~100 ns, SSD ~0.1 ms, HDD ~10 ms.

### Entities and API

**Original URL**, **Short URL**, **User**.

```text
POST /urls          { long_url, custom_alias?, expiration_date? }  -> { short_url }
GET  /{short_code}                                                 -> 302 redirect to long URL
```

Use **302**, not 301. Browsers cache a 301, so later clicks skip us and we lose control over edits, expiry and click counts.

### High-level design, step by step

1. **Shorten.** Client → Primary Server. Validate the URL, use the custom alias if it's free or generate a code, save `short code, original url, creationTime, expirationTime, createdBy`, return the short URL.
2. **Redirect.** `GET /abc123` → Primary Server looks up the code. Expired means **410 Gone**. Otherwise **302** with a `Location` header.

### Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway<br/>- route to correct<br/>microservice"]
    RS["Read Service<br/>- look up original url in DB<br/>- return with 302 redirect"]
    WS["Write Service<br/>- generate short url<br/>- save to DB"]
    GC[("Global<br/>Counter")]
    CACHE[("Cache<br/>(redis)<br/>key: short_code<br/>value: original_url")]
    DB[("Database<br/>Urls")]
    C --> GW
    GW --> RS
    GW --> WS
    WS -->|"get latest count"| GC
    WS --> DB
    RS --> CACHE
    RS --> DB
```

### Deep dives: bad, good, great

**1. Unique short codes.**
- *Bad:* first N characters of the long URL. Every URL with the same prefix collides.
- *Good:* **hash** (SHA-256), base62-encode, keep 8 characters. Collisions still grow with the data, so add a UNIQUE constraint and retry with a salt (3 to 5 tries). Salt it (HMAC) if you don't want codes to be guessable.
- *Great:* **counter + base62**. Redis `INCR` is atomic and single-threaded, so every value is unique. No collision checks. Downsides: needs one shared counter, and codes are predictable (scramble with a secret XOR if that matters).

**2. Fast redirects.**
- *Good:* make the short code the **primary key** (B-tree index, O(log n), uniqueness for free). Still disk, and ~600k reads per second is too much for one database.
- *Great:* **in-memory cache** (Redis or Memcached), cache-aside: check cache, then DB, then fill cache. LRU eviction. TTL no longer than the link's expiry.
- *Great:* **CDN and edge** (Cloudflare Workers, Lambda@Edge) so popular links redirect near the user. Costs money and makes invalidation and debugging harder.

**3. Scaling to 1B URLs and 100M DAU.**
- ~500 GB and ~1 write per second: any database works. Pick Postgres if unsure. Add **replication** and **backups** for availability.
- **Split into Read Service and Write Service** and scale each horizontally behind an API Gateway.
- Many Write Services share **one Redis counter**. Use **counter batching** (`INCRBY 1000`) to cut calls. **Sentinel or Cluster** for failover.
- **Multi-region:** give each region its own counter range. Losing a few numbers on failover is fine, because we need unique, not gap-free. The DB's UNIQUE constraint is the safety net.

### Things worth saying out loud

- "This is about 1,000 reads per write, so the design is really about reads."
- "302, not 301, so we keep control and every click comes through us."
- "A counter can't collide. A hash can. I'll take the counter and deal with coordination in Redis."
- "Six base62 characters is enough for a billion URLs."
- "Short code is the primary key, so it's indexed and unique for free."
- "The whole dataset is about 500 GB. We don't need to shard yet."
- "Hand out counter values in batches of 1,000 and give each region its own range."

### Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| Click analytics? | Fire an event to a queue from the Read Service, aggregate offline. Needs 302 |
| Stop link guessing? | Scramble the counter before encoding, rate-limit at the gateway |
| Custom alias clashes with a generated code? | Prefix generated codes with a character aliases can't use, or separate namespaces |
| Expired links? | Check expiry on every read (410), cache TTL no longer than expiry, optional cleanup job |
| Why not a UUID? | ~22 characters. Not short |
| Redis counter fails over? | A few numbers may be skipped. Fine, uniqueness still holds |

### What's expected at each level

- **Mid-level:** a working shorten-and-redirect design, one sensible uniqueness method, why 302, basic indexing, and a cache with a nudge.
- **Senior:** drive it. Hash versus counter trade-offs, detailed caching including expiry, a justified database choice, read/write split with a shared Redis counter.
- **Staff+:** multi-region counter ranges, Redis failover, guessable-code security, alias collisions, expiry cleanup and how the system evolves.

### Red flags

Using a URL prefix or a plain random number as the code. Hashing with no collision handling. A counter kept in each server's memory. 301 without a reason. No index or cache on a 1,000-to-1 read-heavy system. Forgetting expiry on the read path.

[Back to index](#index)

---

## 21. Design YouTube: Quick Recap <a id="topic-youtube"></a>

> A 5-minute refresher. Full walkthrough: [21-youtube-detailed.md](21-youtube-detailed.md). Based on [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/youtube) ([video](https://youtu.be/IUrQ5_g3XKs)).

### The story in 30 seconds

The uploader sends only the **metadata** to our Video Service, which saves it in **Cassandra** and hands back a **presigned URL**. The client uploads the video **straight to S3** in chunks (**multipart upload**), tracking each chunk so it can **resume**. When the upload completes, S3 fires an event that starts a **processing DAG**: split the video into short segments, **transcode** each one into several formats in parallel, then build **manifest files**. To watch, the player fetches the metadata, reads the manifest, and pulls segments from a **CDN**, switching quality as the network changes (**adaptive bitrate streaming**). A cache in front of the DB handles hot videos.

### Requirements

**Functional.** Users should be able to:

1. Upload videos.
2. Watch (stream) videos.

*Out of scope:* view counts, search, comments, recommendations, channels, subscriptions.

**Non-functional.** The system should:

1. Be highly available (availability over consistency).
2. Support very large videos, tens of GB.
3. Stream with low latency, even on poor connections.
4. Scale to ~1M uploads and ~100M views a day.
5. Support resumable uploads.

*Out of scope:* content moderation, bot protection, monitoring.

### Numbers worth remembering

- **1M uploads a day** is about **365M metadata rows a year**. That's why we pick a database that partitions easily.
- **100M views a day** against 1M uploads: reads win about **100 to 1**. Caching and a CDN do most of the work.
- A **10 GB** video takes **13+ minutes** to download on 100 Mbps. That's why we stream segments instead.
- Upload chunks are about **5–10 MB**. Video segments are **a few seconds** long.

### Video terms in one line

- **Codec**: how video is compressed (H.264, VP9, AV1).
- **Container**: how it's packaged in a file (MP4, WebM).
- **Bitrate**: bits per second the video needs to play.
- **Manifest**: an index file. The primary one lists the versions, each media one lists that version's segments.
- **Transcoding**: converting video from one encoding to another.

### Entities and API

**User**, **Video**, **VideoMetadata**.

```text
POST /presigned_url        { VideoMetadata }   -> presigned URL
GET  /videos/{videoId}                         -> VideoMetadata
PATCH /videos/{id}/chunks  { part, ETag }      -> chunk status
```

The first sketch was `POST /upload` with the video in the body, and `GET /videos/{id}` returning the video. Both change once we send bytes straight to and from S3.

### High-level design, step by step

1. **Upload.** Client calls `POST /presigned_url`. The Video Service saves the metadata and returns a presigned URL. The client uploads directly to S3.
   - *Bad:* store the raw file only. Many devices can't play it.
   - *Good:* S3 event triggers a Video Processing Service that converts it into several formats. But each format is one big file.
   - *Great:* split into **segments** first, then convert every segment into every format.
2. **Watch.** `GET /videos/{id}` returns metadata with the URLs.
   - *Bad:* download the whole file, then play. Slow, and a network blip loses everything.
   - *Good:* fetch segments one by one in a fixed format. Buffers when the network gets worse.
   - *Great:* **adaptive bitrate streaming**. Read the manifest, then pick the quality of each next segment based on current network speed.

### Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway<br/>& Load Balancer<br/>- Routing<br/>- Authentication<br/>- Rate Limiting"]
    VS["Video Service"]
    CACHE[("Video<br/>Metadata<br/>Cache")]
    MDB[("Video Metadata DB<br/>Cassandra<br/>VideoMetadata")]
    CDN["CDN"]
    S3[("S3<br/>Store<br/>- DAG temp files<br/>- Video segments<br/>- Manifest files")]
    UM["Upload Monitor (Lambda)"]
    VPS["Video Processing Service<br/>- Video Splitter<br/>- Transcoding<br/>- Audio Processing<br/>- Transcript Generation<br/>- Build + store manifest files<br/>- Mark video upload as done"]
    C -->|"POST /presigned_url<br/>GET /video"| GW
    GW -->|"getPresignedURL()"| VS
    VS -->|"Store Video Metadata"| MDB
    VS -->|"Get Video Metadata"| CACHE
    CACHE --> MDB
    C -->|"Upload directly via presigned URL"| S3
    C -->|"Get video manifest / segments"| CDN
    CDN -->|"Cache frequently accessed files"| S3
    S3 -->|"S3 event notification"| UM
    UM -->|"Store chunk data"| MDB
    S3 -->|"S3 event notification"| VPS
    VPS -->|"Store S3 URLs for<br/>manifest files"| MDB
```

### Deep dives

**1. Processing video for adaptive bitrate streaming.**
Output: segments in every format, plus a primary manifest and one media manifest per format, all in S3. Steps: split with ffmpeg, transcode each segment (plus audio and transcript) in parallel, build manifests, mark done. That's a **DAG**. Transcoding is the CPU-heavy part, so spread it across many workers. Run it with an orchestrator like **Temporal**. Workers pass **S3 URLs**, not files.

**2. Resumable uploads.**
Client splits the file into 5–10 MB chunks with a fingerprint each. VideoMetadata stores a `chunks` list, all *NotUploaded* at first. Each part uploaded to S3 returns an ETag. The client reports it, and the backend verifies and marks the chunk *Uploaded*. `CompleteMultipartUpload` fires one S3 event that starts processing. To resume, fetch the metadata and skip chunks already done. AWS multipart upload does most of this for you.

**3. Scaling to 1M uploads and 100M views a day.**
- Video Service is stateless, so just add instances.
- Cassandra partitioned by `videoId` scales out, but a viral video makes a **hot** node. Fix: more replicas plus an **LRU metadata cache**, also partitioned by `videoId`.
- Processing has an internal queue for bursts and scales workers on queue length.
- S3 is in one region, so far-away viewers buffer. Fix: a **CDN** caching both segments and manifests.

### Things worth saying out loud

- "Big files never go through our servers. The client uploads straight to S3 with a presigned URL."
- "We split into segments first, then transcode each one, so the player can fetch small pieces in any format."
- "The manifest is the index. It's what lets the player switch quality mid-video."
- "Once segments are split, the work has no dependencies, so it's a DAG we can run in parallel."
- "We only look up one video at a time, so partitioning by `videoId` is all we need."
- "Reads outnumber writes by about 100 to 1, so a cache and a CDN carry most of the load."
- *(extra)* "Each processing step writes to a predictable S3 key, so retries are safe."

### Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| Faster uploads? | Client splits into segments while uploading, and the backend starts processing early |
| Resume watching? | Store a playback position per user per video in a key-value store |
| View counts? | Stream view events and count in batches. Approximate if exact isn't needed |
| Worker crashes mid-transcode? | The orchestrator retries it, and idempotent S3 keys make that safe |
| Private videos? | Private bucket, signed CDN URLs or cookies that expire |
| HLS or DASH? | Both are ABR protocols. HLS uses `.m3u8`, DASH uses `.mpd` |

### What's expected at each level

- **Mid-level:** a working upload and playback design, multipart upload, direct-to-S3, segment-based streaming, and some clarity on one deep dive.
- **Senior:** a fast high-level design, then depth on video processing and resumable uploads, including how the pipeline produces segments and manifests for ABR.
- **Staff+:** depth on all of it, clear trade-offs, and possibly steering into a topic of their choice as a peer.

### Red flags

Uploading through your own API servers. Storing only the original file. One big file per format. Downloading the whole video before playing. No manifests. Transcoding in sequence on one box. No resumable upload. No CDN and no cache for hot videos.

[Back to index](#index)
