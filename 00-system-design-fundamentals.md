# System Design Fundamentals: Everything Across All 21 Topics

> One cumulative reference for every building block, pattern and habit used across the 21 topic write-ups in this folder, plus what interviewers expect at Senior, Staff and Principal level. Each idea is explained once, in plain words, with "Used in:" links back to the topics where it shows up. For the per-topic story, see [00-all-topics-recap.md](00-all-topics-recap.md). Material that goes beyond what the topic docs say is marked *(extra)*.

How to use this file:

- **Before an interview:** read [section 1](#s1-framework), skim [section 9](#s9-cheat-sheet), then the [topic map](#s6-topic-map) for the question you expect.
- **When a deep dive goes somewhere unfamiliar:** jump to the pattern in [section 4](#s4-core-patterns). Each one has the idea, when to use it, the trade-offs and the bad/good/great ladder.
- **When preparing for a level:** read [section 7](#s7-levels) and the red flags in [section 8](#s8-red-flags).

## Index <a id="index"></a>

1. [The interview framework](#s1-framework)
   - [Requirements](#s1-requirements) · [Core entities](#s1-entities) · [API](#s1-api) · [High-level design](#s1-hld) · [Deep dives](#s1-deep-dives) · [Time budget](#s1-time) · [Product vs data-processing questions](#s1-question-types)
2. [Back-of-envelope numbers](#s2-numbers)
   - [Latency numbers](#s2-latency) · [Throughput rules of thumb](#s2-throughput) · [Estimation method](#s2-method) · [Worked mini examples](#s2-examples)
3. [Building blocks](#s3-building-blocks)
   - [Load balancer (L4/L7)](#bb-load-balancer) · [API gateway](#bb-api-gateway) · [Stateless app servers](#bb-app-servers) · [CDN](#bb-cdn) · [Cache (Redis)](#bb-cache) · [Relational database](#bb-relational) · [NoSQL (DynamoDB, Cassandra, MongoDB)](#bb-nosql) · [Blob storage and pre-signed URLs](#bb-blob) · [Message queues vs logs](#bb-queues) · [Stream processing (Flink)](#bb-stream) · [Search index (Elasticsearch)](#bb-search) · [Time-series and OLAP](#bb-olap) · [Coordination (ZooKeeper, etcd)](#bb-coordination) · [Workflow engines (Temporal)](#bb-workflow) · [Real-time transport](#bb-realtime) · [Third-party providers](#bb-providers)
4. [Core patterns](#s4-core-patterns)
   - [Data modelling and indexing](#p-data-modelling) · [Sharding and the partition key](#p-sharding) · [Consistent hashing](#p-consistent-hashing) · [Replication](#p-replication) · [Consistency models, CAP and PACELC](#p-consistency) · [Caching strategies](#p-caching) · [Idempotency keys and dedup](#p-idempotency) · [Delivery semantics](#p-delivery) · [Transactional outbox and CDC](#p-outbox) · [Sagas and distributed transactions](#p-sagas) · [CQRS and event sourcing](#p-cqrs) · [Fan-out on write vs read](#p-fanout) · [Distributed locks, leases and TTL holds](#p-locks) · [Optimistic vs pessimistic concurrency](#p-concurrency) · [Leader election and single ownership](#p-leader) · [Rate-limiting algorithms](#p-rate-limiting) · [Backpressure and load shedding](#p-backpressure) · [Retries, backoff and DLQ](#p-retries) · [Geospatial indexing](#p-geo) · [Chunking, resumable uploads and dedup](#p-chunking) · [Video transcoding and adaptive bitrate](#p-video) · [Collaborative editing (OT vs CRDT)](#p-collab) · [Scheduling and delayed work](#p-scheduling) · [Multi-tenancy isolation](#p-multitenancy) · [Search and ranking basics](#p-search) · [Hot keys and hot partitions](#p-hot-keys) · [Pre-aggregation, windows and reconciliation](#p-aggregation) · [Waiting rooms and flash sales](#p-waiting-room) · [Pagination with cursors](#p-pagination) · [Probabilistic structures](#p-probabilistic) · [Never trust the client](#p-trust) · [Heartbeats and failure detection](#p-heartbeats) · [ID generation](#p-ids)
5. [Cross-cutting concerns](#s5-cross-cutting)
   - [Reliability and failure modes](#c-reliability) · [Observability](#c-observability) · [Security](#c-security) · [Multi-region and DR](#c-multi-region) · [Cost](#c-cost) · [Data lifecycle and retention](#c-lifecycle) · [Schema and API evolution](#c-evolution) · [Testing and rollout](#c-rollout)
6. [Topic-to-fundamentals map](#s6-topic-map)
7. [Expectations by level](#s7-levels)
   - [Senior](#s7-senior) · [Staff](#s7-staff) · [Principal](#s7-principal) · [Comparison table](#s7-table)
8. [Common red flags & anti-patterns](#s8-red-flags)
9. [One-page cheat sheet](#s9-cheat-sheet)

Topic short links used throughout:
[Online Judge](01-online-judge-detailed.md) ·
[Web Crawler](02-web-crawler-detailed.md) ·
[Ad Click Aggregator](03-ad-click-aggregator-detailed.md) ·
[Proximity Search](04-proximity-search-detailed.md) ·
[Netflix](05-netflix-detailed.md) ·
[E-commerce](06-ecommerce-amazon-detailed.md) ·
[Google Docs](07-google-docs-detailed.md) ·
[WhatsApp](08-whatsapp-detailed.md) ·
[Distributed Cache](09-distributed-cache-detailed.md) ·
[Task Scheduler](10-task-scheduler-detailed.md) ·
[Dropbox](11-dropbox-detailed.md) ·
[Logging System](12-logger-system-detailed.md) ·
[BookMyShow](13-bookmyshow-detailed.md) ·
[Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md) ·
[News Feed](15-news-feed-detailed.md) ·
[Notification System](16-notification-system-detailed.md) ·
[Order Management](17-order-management-system-detailed.md) ·
[Rate Limiter](18-rate-limiter-detailed.md) ·
[Uber](19-uber-detailed.md) ·
[URL Shortener](20-url-shortener-detailed.md) ·
[YouTube](21-youtube-detailed.md)

---

## 1. The interview framework <a id="s1-framework"></a>

Every one of the 21 topics follows the same shape. We use a fixed framework because it stops us from drawing boxes before we know what the boxes are for, and because it leaves time for the deep dives, which is where the level is decided.

```mermaid
flowchart LR
    R["Requirements<br/>(functional + non-functional)"] --> E["Core entities"]
    E --> A["API or<br/>system interface"]
    A --> H["High-level design<br/>(one requirement at a time)"]
    H --> D["Deep dives<br/>(driven by non-functional reqs)"]
```

### 1.1 Requirements <a id="s1-requirements"></a>

**Functional requirements** are what users can do. Write them as "Users should be able to..." and keep the list to **three to five**. Everything else goes "below the line" (out of scope). Saying what you're leaving out shows product sense and protects your time.

- Good: "Users can request a ride based on a fare estimate" ([Uber](19-uber-detailed.md)).
- Good: "Clients can send a notification over email, SMS, push or in-app" ([Notification System](16-notification-system-detailed.md)).
- Out of scope examples: ratings and scheduled rides in Uber, likes and comments in [News Feed](15-news-feed-detailed.md), recommendations in [Netflix](05-netflix-detailed.md).

**Non-functional requirements** are the qualities the system must have. They matter more than the functional list, because they decide the deep dives. Make each one **specific and measurable** and tie it to this system:

| Weak | Strong (from the topics) |
|---|---|
| "Low latency" | "Redirect in under ~100 ms" ([URL Shortener](20-url-shortener-detailed.md)) |
| "Scalable" | "10k clicks per second at peak" ([Ad Click Aggregator](03-ad-click-aggregator-detailed.md)) |
| "Consistent" | "A driver never gets two rides at once" ([Uber](19-uber-detailed.md)) |
| "Available" | "Always accept logs (99.9%)" ([Logging System](12-logger-system-detailed.md)) |
| "Reliable" | "At-least-once execution" ([Task Scheduler](10-task-scheduler-detailed.md)) |
| "Secure" | "No cross-tenant access, even with a bug in our code" ([Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md)) |

The checklist we run through every time:

1. **Consistency vs availability.** Which parts must be strongly consistent (money, stock, seat, driver assignment) and which can be eventually consistent (feeds, search, metadata)? Most systems are *both*, split by feature.
2. **Latency targets** per operation (search under 500 ms, edit visible in 200 ms, job within 2 s).
3. **Scale**: users, reads and writes per second, data size, peak vs average.
4. **Durability / delivery guarantee**: "never lose a click", "at-least-once", "no edit lost after ack".
5. **Read/write ratio**: 1,000:1 for URL Shortener, 100:1 for BookMyShow and YouTube, write-heavy for Uber locations, ad clicks and logs.
6. **Special constraints**: security and isolation ([Online Judge](01-online-judge-detailed.md) sandboxing, [Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md)), politeness ([Web Crawler](02-web-crawler-detailed.md)), privacy ([WhatsApp](08-whatsapp-detailed.md) "don't keep messages longer than needed"), cost.

### 1.2 Core entities <a id="s1-entities"></a>

List the main nouns, usually **three to seven**: Rider, Driver, Fare, Ride, Location in Uber. Don't list columns yet. We add columns during the high-level design, when we know which ones the design needs. Two habits that pay off later:

- **Split definition from instance.** A Job is the definition, an Execution is one run ([Task Scheduler](10-task-scheduler-detailed.md)). A Fare is the quote, a Ride is the trip ([Uber](19-uber-detailed.md)). A Template is versioned, a Notification is one send ([Notification System](16-notification-system-detailed.md)).
- **Spot the hidden entities** that make the design work: Inbox per device ([WhatsApp](08-whatsapp-detailed.md)), Reservation ([Order Management](17-order-management-system-detailed.md)), Outbox ([Notification System](16-notification-system-detailed.md)), Tenant catalog ([Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md)), PrecomputedFeed ([News Feed](15-news-feed-detailed.md)).

### 1.3 API (or system interface) <a id="s1-api"></a>

Walk the functional requirements one by one and write one endpoint per requirement. REST is the default; the main decision is the verb (POST creates, GET reads, PUT/PATCH updates, DELETE removes). Rules that show up in every topic:

- **Never trust the client.** The user or tenant comes from the JWT/session, timestamps from the server, prices from the server. `POST /rides { fareId }` instead of `{ price }` ([Uber](19-uber-detailed.md)).
- **Make retries safe**: `Idempotency-Key` headers, `PUT` for follow ([News Feed](15-news-feed-detailed.md)), `fare_id UNIQUE` on rides.
- **Return early for slow work**: `202 Accepted` for logs, a `submissionId` to poll in [Online Judge](01-online-judge-detailed.md), a `notificationId` right away.
- **Pick the right status code**: 302 vs 301 ([URL Shortener](20-url-shortener-detailed.md)), 410 for expired links, 429 with `Retry-After` ([Rate Limiter](18-rate-limiter-detailed.md)).
- **Paginate with a cursor**, not page numbers ([News Feed](15-news-feed-detailed.md), [Order Management](17-order-management-system-detailed.md)).
- **Choose the transport** per interaction: REST for CRUD, WebSocket for two-way streams ([Google Docs](07-google-docs-detailed.md), [WhatsApp](08-whatsapp-detailed.md)), signed URLs for bytes ([Dropbox](11-dropbox-detailed.md), [YouTube](21-youtube-detailed.md)).
- **Say up front if an endpoint will change.** "Upload will become a pre-signed URL in the deep dive" is a strong signal.

### 1.4 High-level design <a id="s1-hld"></a>

Build the design **one functional requirement at a time**, starting from the simplest thing that works. Draw the client, the gateway, a service, a database. Then add only what a requirement forces. The habit that appears in nearly every topic:

- Get a naive version working end to end, **say out loud where it breaks**, and promise to fix it in the deep dives ([News Feed](15-news-feed-detailed.md): "this fan-out on read won't scale, I'll come back to it").
- Talk about data as you go: which table, which key, which index.
- Don't optimise before the basic flow works. Getting lost in one scaling problem before the design is complete is a red flag.

### 1.5 Deep dives <a id="s1-deep-dives"></a>

Deep dives are where we meet the non-functional requirements. Each non-functional requirement usually maps to one deep dive:

| Non-functional requirement | Typical deep dive |
|---|---|
| Low latency reads | Caching, CDN, read replicas, precomputation |
| High write throughput | Queue/log buffer, sharding, batching, in-memory stores |
| Strong consistency for X | Locks, conditional writes, transactions, single owner |
| Never lose data | Durable queue first, outbox, replication, reconciliation |
| No duplicates | Idempotency keys, dedup, conditional updates |
| Big files | Pre-signed URLs, chunking, multipart, CDN |
| Real time | WebSocket/SSE, pub/sub, stream processing |
| Fairness / isolation | Rate limits, per-tenant quotas, sandboxing |

How to pick deep dives:

1. **Follow the numbers.** The biggest number is usually the bottleneck: 2M location writes/s in Uber, 10 Tbps in Netflix, 600k redirects/s in URL Shortener.
2. **Follow the hardest guarantee.** "Never oversell", "never double book", "never lose a log" each deserve a deep dive.
3. **Use the bad → good → great ladder.** Every topic presents its deep dives this way. Naming the bad option and why it fails, then the good one and its limit, then the great one, shows you understand the trade-off rather than memorising an answer.
4. **Raise problems before you're asked.** At Senior+ this is expected. At Staff+ it is the main signal.
5. **Know when to stop.** Saying "a queue is arguably overkill at this scale" ([Online Judge](01-online-judge-detailed.md)) or "do we really need checkpointing with 1-minute windows?" ([Ad Click Aggregator](03-ad-click-aggregator-detailed.md)) is a seniority signal.

### 1.6 Time budget <a id="s1-time"></a>

The topic docs use the same budget for a ~45-minute interview:

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API / system interface | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

If you're past 20 minutes and still drawing the basic design, you're behind. Seniors move faster through the first three steps; Staff+ often finish the high-level design in about 15 minutes and spend the rest on depth.

### 1.7 Product questions vs data-processing questions <a id="s1-question-types"></a>

Not every question has a user-facing API.

- **Product questions** (Uber, BookMyShow, WhatsApp, URL Shortener): requirements → entities → API → design per requirement.
- **Data-processing / infrastructure questions** ([Web Crawler](02-web-crawler-detailed.md), [Ad Click Aggregator](03-ad-click-aggregator-detailed.md), [Logging System](12-logger-system-detailed.md)): requirements → **system interface** (input and output) → **data flow** (the steps a record goes through) → design. The data flow becomes the scaffolding for the pipeline.
- **Component questions** ([Distributed Cache](09-distributed-cache-detailed.md), [Rate Limiter](18-rate-limiter-detailed.md)): start with a single node (data structures, algorithm), make it correct, then distribute it.

---

## 2. Back-of-envelope numbers <a id="s2-numbers"></a>

We estimate to **find the bottleneck**, not to be precise. A number that changes the design is worth saying; a number that doesn't is noise. The docs stress this: "You don't need to be precise. The point is to find the bottleneck" ([Uber](19-uber-detailed.md)).

### 2.1 Latency numbers <a id="s2-latency"></a>

Rounded numbers worth knowing *(extra, apart from the three in [URL Shortener](20-url-shortener-detailed.md))*:

| Operation | Rough time |
|---|---|
| L1 cache / main memory reference | ~1 ns / **~100 ns** |
| Redis `GET` over the network (same DC) | ~0.2–1 ms |
| SSD random read | **~0.1 ms** |
| HDD seek | **~10 ms** |
| Round trip inside one data centre | ~0.5 ms |
| Round trip across a continent / ocean | ~50–150 ms |
| Read 1 MB sequentially from memory / SSD / 1 Gbps network | ~0.25 ms / ~1 ms / ~10 ms |
| Indexed lookup in a relational DB | ~1–10 ms |
| Elasticsearch query | 10–50 ms ([Proximity Search](04-proximity-search-detailed.md)) |
| PostGIS radius query on 10M rows | 50–100 ms ([Proximity Search](04-proximity-search-detailed.md)) |
| CDN hit vs miss | 10–50 ms vs ~200 ms ([Netflix](05-netflix-detailed.md)) |
| Agent to searchable log | ~850 ms p95 ([Logging System](12-logger-system-detailed.md)) |

Take-aways: memory is about 1,000x faster than SSD, which is about 100x faster than spinning disk. Cross-region round trips are the slowest common thing, which is why we put servers and caches near users.

### 2.2 Throughput rules of thumb <a id="s2-throughput"></a>

| Component | Rough capacity | Source |
|---|---|---|
| Redis node | ~100k–200k simple ops/s, single-threaded | [Rate Limiter](18-rate-limiter-detailed.md), [Distributed Cache](09-distributed-cache-detailed.md) |
| Redis usable memory per node | ~32–50 GB | [Distributed Cache](09-distributed-cache-detailed.md) *(extra there)* |
| Kinesis shard | 1 MB/s or 1,000 records/s in | [Ad Click Aggregator](03-ad-click-aggregator-detailed.md) |
| WebSocket connections per host | ~1–2M (tuned) | [WhatsApp](08-whatsapp-detailed.md) |
| Kafka topic overhead | ~50 KB per topic (so not one per user) | [WhatsApp](08-whatsapp-detailed.md) |
| SQS delay | max 15 minutes | [Task Scheduler](10-task-scheduler-detailed.md) |
| API Gateway (AWS) request size | 10 MB cap | [Dropbox](11-dropbox-detailed.md) |
| Providers | Twilio ~100 SMS/s, SendGrid ~50 emails/s basic, FCM ~10k pushes/s | [Notification System](16-notification-system-detailed.md) |
| Single relational DB | low thousands to ~10k+ simple writes/s, more reads | *(extra)* |
| Kafka partition | ~10s of MB/s; a cluster does millions of msgs/s | *(extra)* |
| Stateless app server | ~1k–10k simple requests/s | *(extra)* |

### 2.3 The estimation method <a id="s2-method"></a>

1. **Seconds in a day ≈ 86,400 ≈ 10^5.** So 1M per day ≈ 12/s, 100M per day ≈ 1,200/s, 1B per day ≈ 12k/s.
2. **Average → peak.** Multiply by 2–10x for normal peaks; the URL Shortener doc plans for 100x on redirects. Flash sales and contests are 100x spikes ([Order Management](17-order-management-system-detailed.md)).
3. **QPS = DAU × actions per user per day / 10^5.**
4. **Storage = items × size × retention.** Add replication factor (×3) when it matters.
5. **Bandwidth = concurrent users × bitrate** (for media), or QPS × payload size.
6. **Compare to one box.** Does it fit in one database (hundreds of GB to a few TB), one Redis (tens of GB), one machine's network (tens of Gbps)? If yes, say "we don't need to shard yet".
7. **State the conclusion**: "write-heavy", "memory-bound", "I/O-bound", "read-heavy, so cache". That sentence is the reason for estimating.

### 2.4 Worked mini examples from the topics <a id="s2-examples"></a>

| Topic | Calculation | What it tells us |
|---|---|---|
| [Uber](19-uber-detailed.md) | 10M drivers ÷ 5 s ping = **~2M writes/s**; 30M rides/day ≈ 350/s | Locations go to Redis, not the main DB. Two systems: a firehose and a small, correct workflow |
| [URL Shortener](20-url-shortener-detailed.md) | 100M DAU × 5 = 500M/day ≈ **6k/s**, ~600k/s peak; 100k writes/day ≈ 1/s; 1B × 500 B = **500 GB** | Read-heavy, cache everything, no sharding needed. 6 base62 chars cover 56B codes |
| [WhatsApp](08-whatsapp-detailed.md) | 200M DAU × 20 = 4B/day ≈ **40k msg/s**, ~100k writes/s with inbox; 200M online ÷ 1–2M per host | Hundreds of chat servers; routing between them is the real problem |
| [Netflix](05-netflix-detailed.md) | 2M viewers × 5 Mbps = **10 Tbps**; 10k titles × 40 GB = 400 TB | A CDN isn't optional, it's the only way |
| [Online Judge](01-online-judge-detailed.md) | 10k submissions × 100 tests × 100 ms = 100k CPU-s; in 60 s = **~1,667 cores** | Scale out workers behind a queue; a bigger machine won't do |
| [Web Crawler](02-web-crawler-detailed.md) | 10B pages ÷ 432k s ≈ **23k pages/s**; one 200 Gbps box at 30% ≈ 3,750 pages/s ⇒ **8 machines ≈ 3.9 days** | I/O-bound; politeness works only because we crawl millions of domains in parallel |
| [Ad Click Aggregator](03-ad-click-aggregator-detailed.md) | 100M impression IDs × 16 B = **1.6 GB** dedup cache; 10k clicks/s ÷ 1,000 per Kinesis shard | Dedup cache is tiny; need many shards; hot ads need splitting |
| [News Feed](15-news-feed-detailed.md) | 200 IDs × 10 B = 2 KB per user × 2B users = **~4 TB** | Precomputing every feed is affordable |
| [Distributed Cache](09-distributed-cache-detailed.md) | 1 TB ÷ ~25–50 GB per node ≈ **40 primaries**; 100k rps ÷ 40 = 2.5k per node | Memory, not throughput, is the constraint |
| [Rate Limiter](18-rate-limiter-detailed.md) | 1M checks/s ÷ ~100k per Redis node | **~10 shards** |
| [Logging System](12-logger-system-detailed.md) | 1 TB/day hot ≈ $3,000/month vs tiered ≈ $300/month | Tiered storage is the cost answer |
| [Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md) | 100k tenants × ~$25 DB = **$2.5M/month** | Pool small tenants, silo only enterprise |
| [Task Scheduler](10-task-scheduler-detailed.md) | 10k jobs/s × 86,400 ≈ **864M runs/day** | Time-bucketed keys, TTL old executions |
| [Order Management](17-order-management-system-detailed.md) | 10M orders/day ≈ **120/s** | Normal load is trivial; the hot inventory row during a flash sale is the problem |
| [Dropbox](11-dropbox-detailed.md) | 50 GB at 100 Mbps ≈ **4,000 s** | One request can't upload it; chunk and resume |
| [YouTube](21-youtube-detailed.md) | 1M uploads/day ≈ **365M rows/year**; 100M views vs 1M uploads | Pick a DB that partitions easily; reads dominate, so cache and CDN |
| [Proximity Search](04-proximity-search-detailed.md) | 10M places × 1 KB = **10 GB**; ~6k searches/s, ~20k peak, writes ~1/s | Fits on one machine; it's an indexing problem, not a size problem |

---

## 3. Building blocks <a id="s3-building-blocks"></a>

These are the boxes we draw. For each: what it is, when we use it, the trade-offs and gotchas, and where it appears.

### 3.1 Load balancer (L4 / L7) <a id="bb-load-balancer"></a>

**What.** Spreads incoming connections or requests across a pool of servers and removes unhealthy ones.

- **L4** works at TCP level. It forwards connections without reading HTTP. Cheap, fast, and fine for long-lived connections. We use it for WebSockets in [WhatsApp](08-whatsapp-detailed.md) "because we need no HTTP features".
- **L7** reads HTTP: path, headers, cookies. It can route `/search` and `/upload` to different services, terminate TLS and do sticky sessions or hash routing (for example, route WebSockets by `hash(documentId)` in [Google Docs](07-google-docs-detailed.md)).

**When.** Always, in front of any horizontally scaled tier.

**Trade-offs and gotchas.**
- Round robin breaks **stateful** tiers. Editors of one document landing on different servers is a red flag in Google Docs. Use consistent hashing on the routing key instead.
- Long-lived connections don't rebalance when you add servers. You need connection draining and reconnect-with-jitter.
- The LB itself must be redundant (managed LBs handle this).

Used in: practically every topic; notably [WhatsApp](08-whatsapp-detailed.md), [Google Docs](07-google-docs-detailed.md), [Ad Click Aggregator](03-ad-click-aggregator-detailed.md), [BookMyShow](13-bookmyshow-detailed.md).

### 3.2 API gateway <a id="bb-api-gateway"></a>

**What.** The single front door for client requests. It does **authentication**, **rate limiting**, **routing** to services and sometimes request validation and tenant resolution.

**When.** Whenever there are several services behind one public API. It's in almost every final design.

**Why it matters.** It's the "bouncer at the door": rejected requests never reach the backend ([Rate Limiter](18-rate-limiter-detailed.md)). It's where we turn the JWT into a user or tenant context, so services never take identity from the request body ([Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md)).

**Gotchas.**
- Gateways have **payload limits** (AWS API Gateway: 10 MB). Big files must bypass it with pre-signed URLs ([Dropbox](11-dropbox-detailed.md)).
- Don't make it a "smart" monolith; keep business logic in services.
- A per-instance in-memory rate limit is wrong once you have many gateways; state must be shared (Redis).

Used in: [Rate Limiter](18-rate-limiter-detailed.md), [Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md), [Uber](19-uber-detailed.md), [E-commerce](06-ecommerce-amazon-detailed.md), [Logging System](12-logger-system-detailed.md), [Netflix](05-netflix-detailed.md), [Task Scheduler](10-task-scheduler-detailed.md), [YouTube](21-youtube-detailed.md) and more.

### 3.3 Stateless app servers and horizontal scaling <a id="bb-app-servers"></a>

**What.** Services that keep no per-user state in memory between requests. Any instance can serve any request, so we scale by adding instances behind a load balancer.

**When.** Default for every API service: Post Service, Document Service, Job Service, Video Service, Read/Write Service.

**Trade-offs.**
- State has to live somewhere else (DB, cache, queue). That's the point.
- Some tiers are **necessarily stateful**: WebSocket servers (they hold sockets), the OT server per document, an in-memory quadtree. Name them as stateful and explain how you route to them (consistent hashing, a registry, pub/sub).
- **Split read and write services** when traffic is lopsided, so each scales on its own ([URL Shortener](20-url-shortener-detailed.md), [Proximity Search](04-proximity-search-detailed.md) Search vs Place service).
- **Vertical scaling ("a bigger machine")** is always the *bad* answer in the docs: it has a hard ceiling, needs downtime and is a single point of failure.

Used in: all topics. The "bigger machine is bad" lesson: [Online Judge](01-online-judge-detailed.md), [Uber](19-uber-detailed.md), [Distributed Cache](09-distributed-cache-detailed.md), [E-commerce](06-ecommerce-amazon-detailed.md), [Rate Limiter](18-rate-limiter-detailed.md).

### 3.4 CDN <a id="bb-cdn"></a>

**What.** A network of edge caches close to users. Serves static or cacheable content without touching our origin.

**When.**
- Large static bytes: video segments and manifests ([Netflix](05-netflix-detailed.md), [YouTube](21-youtube-detailed.md)), files ([Dropbox](11-dropbox-detailed.md)), images ([E-commerce](06-ecommerce-amazon-detailed.md)), document blobs ([Google Docs](07-google-docs-detailed.md)).
- Non-personalised responses: show pages and public search results ([BookMyShow](13-bookmyshow-detailed.md)), redirects at the edge ([URL Shortener](20-url-shortener-detailed.md), with Cloudflare Workers or Lambda@Edge).

**Trade-offs and gotchas.**
- First viewer per region pays the miss; a launch can **stampede the origin**. Fix with an **origin shield** (a middle tier that collapses misses) and **pre-warming** for known launches (Netflix).
- **Invalidation** is slow and costs money; prefer versioned or immutable URLs and sensible cache headers.
- Private content needs **signed URLs or cookies** with short expiry (5 minutes for Dropbox downloads, ~4 hours for Netflix segments).
- Never cache personalised or fast-changing data like seat availability (BookMyShow).
- Netflix runs its own CDN (Open Connect) with boxes inside ISPs *(trivia)*.

Used in: [Netflix](05-netflix-detailed.md), [YouTube](21-youtube-detailed.md), [Dropbox](11-dropbox-detailed.md), [Google Docs](07-google-docs-detailed.md), [E-commerce](06-ecommerce-amazon-detailed.md), [BookMyShow](13-bookmyshow-detailed.md), [URL Shortener](20-url-shortener-detailed.md), [News Feed](15-news-feed-detailed.md).

### 3.5 Cache (Redis) <a id="bb-cache"></a>

**What.** An in-memory key-value store. Redis is the Swiss army knife of these 21 designs: it's a cache, a lock service, a counter, a leaderboard, a geo index, a pub/sub bus and a rate-limit store.

**Data structures and what we use them for:**

| Redis feature | Use | Topic |
|---|---|---|
| Strings + `GET`/`SET` + `EX` | Cache-aside for hot reads | [URL Shortener](20-url-shortener-detailed.md), [E-commerce](06-ecommerce-amazon-detailed.md), [BookMyShow](13-bookmyshow-detailed.md) |
| `INCR` / `INCRBY` / `DECRBY` | Global counter for short codes (with batches of 1,000), stock gate for hot SKUs | [URL Shortener](20-url-shortener-detailed.md), [Order Management](17-order-management-system-detailed.md), [E-commerce](06-ecommerce-amazon-detailed.md) |
| `SET key val NX EX ttl` | Distributed lock / hold that expires on its own | [Uber](19-uber-detailed.md) (10 s), [BookMyShow](13-bookmyshow-detailed.md) (10 min), [E-commerce](06-ecommerce-amazon-detailed.md) (30 s), [Web Crawler](02-web-crawler-detailed.md) (crawl delay) |
| Sorted sets (`ZADD`, `ZRANGE ... REV`) | Leaderboards, seat holds scored by expiry, waiting rooms, "last seen" sets, near-term job queue | [Online Judge](01-online-judge-detailed.md), [BookMyShow](13-bookmyshow-detailed.md), [Uber](19-uber-detailed.md), [Task Scheduler](10-task-scheduler-detailed.md) |
| Geo (`GEOADD`, `GEOSEARCH`) | Moving points within a radius | [Uber](19-uber-detailed.md), [Proximity Search](04-proximity-search-detailed.md) |
| Hashes | Cart per user, bucket state | [E-commerce](06-ecommerce-amazon-detailed.md), [Rate Limiter](18-rate-limiter-detailed.md) |
| Pub/Sub | Route a message to whichever server holds the socket | [WhatsApp](08-whatsapp-detailed.md) |
| Lua scripts | Atomic read-compute-write (token bucket) | [Rate Limiter](18-rate-limiter-detailed.md), [Notification System](16-notification-system-detailed.md) |
| TTL on keys | Expiring holds, OTPs (5 min), watch progress (7 days), idle buckets (1 h) | many |
| HyperLogLog, RedisBloom | Approximate unique counts, "seen before?" | [Ad Click Aggregator](03-ad-click-aggregator-detailed.md), [Web Crawler](02-web-crawler-detailed.md) |

**Internals worth knowing** (from [Distributed Cache](09-distributed-cache-detailed.md)):
- A hash table plus a **doubly linked list** gives O(1) **LRU**. LFU survives one-off scans better.
- Expire **lazily on read** (so no one sees stale keys) and **actively in the background** (so unread keys don't leak memory).
- Single-threaded: commands take microseconds and need no locks; use more nodes for more cores.
- **Redis Cluster** splits keys into **16,384 hash slots**; clients route directly and follow `MOVED`/`ASK` redirects. Use **hash tags** like `{alice}` to keep related keys on one slot for multi-key Lua scripts.
- Durability: RDB snapshots or AOF (loses up to ~1 s by default). MemoryDB if you need real durability.

**Gotchas.**
- **It's not the source of truth** (with rare exceptions like short-lived Uber locations that rebuild themselves within ~5 s). The database stays authoritative: "the lock decides who gets to pay, the database decides who gets the seat".
- **Read-then-write is a race.** Use atomic commands or Lua.
- **Always set a TTL** on holds and per-client state, or memory leaks.
- One hot key lives on one node; see [hot keys](#p-hot-keys).
- Pub/Sub is **at-most-once** and stores nothing. Fine only if something durable sits behind it (WhatsApp's Inbox).

Used in: 19 of 21 topics.

### 3.6 Relational database (PostgreSQL / MySQL) <a id="bb-relational"></a>

**What.** Tables, SQL, joins, **ACID transactions**, secondary indexes, constraints.

**When.** Default choice when you're unsure ("pick Postgres if unsure", [URL Shortener](20-url-shortener-detailed.md)). Essential where correctness matters: inventory, orders, payments, bookings, subscriptions, tenant catalog.

**Features the topics lean on:**
- **Transactions** across tightly linked tables (booking + tickets in [BookMyShow](13-bookmyshow-detailed.md); order + outbox in [Order Management](17-order-management-system-detailed.md)).
- **UNIQUE constraints** as the final safety net for idempotency (`UNIQUE(order_id)` on payments, `fare_id UNIQUE` on rides, short code as primary key).
- **Conditional updates** (`UPDATE ... WHERE status='PENDING'`, `WHERE on_hand - reserved >= qty`): zero rows changed means someone else won.
- **`SELECT ... FOR UPDATE`** and **`SKIP LOCKED`** for row locks and work queues ([E-commerce](06-ecommerce-amazon-detailed.md)).
- **Row-level security** for tenant isolation ([Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md)).
- **PostGIS** (`GEOGRAPHY`, GiST index, `ST_DWithin`) for spatial queries ([Proximity Search](04-proximity-search-detailed.md)).
- **Partitioning by month** for big append-mostly tables ([Notification System](16-notification-system-detailed.md), [E-commerce](06-ecommerce-amazon-detailed.md) orders).
- **Read replicas** for read scale; **connection pooling** to protect it.

**Trade-offs.**
- One primary takes all writes; it doesn't love 100k+ writes/s or constant index churn (location pings).
- `LIKE '%term%'` is not search. Use a search engine.
- Long-held locks (minutes while a user pays) tie up connections. "Database locks are for milliseconds."
- Sharding a relational DB is manual work (Citus, Vitess *(extra)*), so delay it until numbers force it.

Used in: [E-commerce](06-ecommerce-amazon-detailed.md), [Order Management](17-order-management-system-detailed.md), [BookMyShow](13-bookmyshow-detailed.md), [Netflix](05-netflix-detailed.md), [Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md), [Notification System](16-notification-system-detailed.md), [Proximity Search](04-proximity-search-detailed.md), [URL Shortener](20-url-shortener-detailed.md), [Uber](19-uber-detailed.md), [Logging System](12-logger-system-detailed.md) (client DB).

### 3.7 NoSQL (DynamoDB, Cassandra, MongoDB) <a id="bb-nosql"></a>

**What.** Databases that drop joins and (mostly) multi-row transactions in exchange for easy horizontal scaling.

- **DynamoDB**: managed key-value/wide-column. **Partition key + sort key**, **GSIs** for other access patterns, conditional writes, TTL. Used for chat ([WhatsApp](08-whatsapp-detailed.md)), feeds ([News Feed](15-news-feed-detailed.md)), jobs ([Task Scheduler](10-task-scheduler-detailed.md)), problems ([Online Judge](01-online-judge-detailed.md)), order history read model ([Order Management](17-order-management-system-detailed.md)).
- **Cassandra**: wide-column, leaderless, very high write throughput, tunable consistency (`QUORUM`), TTL. **Design a table per query** and always query with the partition key. Used for logs ([Logging System](12-logger-system-detailed.md)), edit logs ([Google Docs](07-google-docs-detailed.md)), watch history ([Netflix](05-netflix-detailed.md)), video metadata ([YouTube](21-youtube-detailed.md)).
- **MongoDB / DocumentDB**: documents with flexible schema. Used for product catalogs with varied attributes ([E-commerce](06-ecommerce-amazon-detailed.md)) and video metadata ([Netflix](05-netflix-detailed.md)).

**When.** Massive write rates, simple access patterns known up front, data that partitions naturally (by user, video, chat, time bucket), or flexible schemas.

**Trade-offs and gotchas.**
- You must know your queries first. A query without the partition key is a full scan.
- **Hot partitions**: a viral video or a "now" time bucket. Fix with replicas + cache or a random suffix on the key ([Task Scheduler](10-task-scheduler-detailed.md)).
- Cassandra partitions that grow forever (partition by service only) hurt; add a time component like `(service_name, log_date)`.
- GSIs are eventually consistent copies, and they cost writes.
- Cost scales with writes. Putting 2M location writes/s on DynamoDB would cost over $200k a day ([Uber](19-uber-detailed.md)).

### 3.8 Blob storage and pre-signed URLs <a id="bb-blob"></a>

**What.** Object storage (S3, GCS, Azure Blob) for big, immutable bytes: videos, files, images, raw HTML, document snapshots, archived logs. Cheap, durable (eleven nines *(extra)*), effectively infinite.

**Pre-signed URLs.** The server signs a short-lived URL that lets the client `PUT` or `GET` one object directly. **Our servers become the control plane and never touch file bytes.** The great answer in [Dropbox](11-dropbox-detailed.md), [YouTube](21-youtube-detailed.md), [WhatsApp](08-whatsapp-detailed.md) media and [Netflix](05-netflix-detailed.md) uploads.

Typical flow:

1. Client sends metadata; server saves it as *uploading* and returns a pre-signed URL (or one per part for multipart).
2. Client uploads directly to S3.
3. **S3 event notification** tells us the upload finished; we mark it *uploaded* and maybe start processing.

**Gotchas.**
- Signed URLs are **bearer tokens**: keep them short (≈5 min) and add IP binding or cookies for stricter cases.
- Put **only IDs or URLs on queues, never the payload** ([Web Crawler](02-web-crawler-detailed.md): "the queue carries a URL id, big payloads go to S3").
- Use **lifecycle rules**: abort incomplete multipart uploads, expire media after 30 days (WhatsApp), move to colder tiers.
- Write each processing step to a **predictable key** so retries overwrite instead of duplicating ([YouTube](21-youtube-detailed.md)).
- S3 doesn't notify per multipart part; verify parts with `ListParts` ([Dropbox](11-dropbox-detailed.md)).

Used in: [Dropbox](11-dropbox-detailed.md), [YouTube](21-youtube-detailed.md), [Netflix](05-netflix-detailed.md), [WhatsApp](08-whatsapp-detailed.md), [Web Crawler](02-web-crawler-detailed.md), [Google Docs](07-google-docs-detailed.md), [Ad Click Aggregator](03-ad-click-aggregator-detailed.md), [Logging System](12-logger-system-detailed.md), [E-commerce](06-ecommerce-amazon-detailed.md), [News Feed](15-news-feed-detailed.md).

### 3.9 Message queues (SQS) vs logs (Kafka, Kinesis) <a id="bb-queues"></a>

Both decouple producers from consumers, absorb spikes and allow retries. They differ in how messages are consumed and kept.

| | Queue (SQS, RabbitMQ) | Log (Kafka, Kinesis) |
|---|---|---|
| Model | Each message is handed to one consumer and deleted on ack | Append-only, ordered per partition; consumers track offsets |
| Replay | No | Yes, within retention (7 days in [Ad Click Aggregator](03-ad-click-aggregator-detailed.md)) |
| Many consumers of the same event | Needs fan-out (SNS) | Built in: one consumer group per service |
| Ordering | Best effort (FIFO queues are limited) | Per partition, by key |
| Built-in delays | **Delayed delivery** (≤15 min) | No |
| Built-in retry | **Visibility timeout**, `ApproximateReceiveCount`, redrive to **DLQ** | Must build retry topics |
| Scaling | Automatic | Partitions chosen up front; consumers ≤ partitions |
| Good for | Work queues: jobs, submissions, crawl frontier | Event streams: clicks, logs, order events, CDC |

**When we pick SQS:** jobs that need delays, visibility timeouts and DLQs for free: [Task Scheduler](10-task-scheduler-detailed.md), [Web Crawler](02-web-crawler-detailed.md), [Online Judge](01-online-judge-detailed.md), [News Feed](15-news-feed-detailed.md) fan-out workers. "Kafka instead of SQS? No built-in delay or visibility timeout, so you'd have to rebuild both."

**When we pick Kafka/Kinesis:** high-throughput event streams with several consumers and replay: [Ad Click Aggregator](03-ad-click-aggregator-detailed.md), [Logging System](12-logger-system-detailed.md), [Notification System](16-notification-system-detailed.md), [Order Management](17-order-management-system-detailed.md), [E-commerce](06-ecommerce-amazon-detailed.md), [Netflix](05-netflix-detailed.md), [Uber](19-uber-detailed.md) (match queue split by region), [Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md) usage events, and CDC pipelines.

**Kafka durability settings** ([Logging System](12-logger-system-detailed.md)): replication factor 3, `acks=all`, `min.insync.replicas=2`. Key by the entity (`client_id`, `order_id`, `AdId`) to keep per-entity order and to partition work.

**Gotchas.**
- **Commit offsets after processing**, not before, or a crash loses work ([Uber](19-uber-detailed.md): commit only after a match). That makes delivery at-least-once, so consumers must be idempotent.
- A slow message blocks its partition. Don't back off inside the consumer; use a retry topic ([Notification System](16-notification-system-detailed.md)).
- Don't create a topic per user (≈50 KB each) ([WhatsApp](08-whatsapp-detailed.md)).
- Separate queues or topics **per priority** so OTPs don't wait behind marketing.
- Autoscale consumers on **queue depth / lag**.

### 3.10 Stream processing (Flink) <a id="bb-stream"></a>

**What.** A framework that runs continuous computations over an event stream with **state**, **time windows**, **event time with watermarks** and **checkpoints**.

**When.** Counting, aggregating, deduplicating or enriching events as they arrive, where a plain consumer would have to reinvent state and windowing.

- [Ad Click Aggregator](03-ad-click-aggregator-detailed.md): count clicks per ad per minute, write to OLAP.
- [Logging System](12-logger-system-detailed.md): validate, normalise, enrich, dedup in a 5-minute tumbling window, tag alerts, fan out to three stores; checkpoints to S3 every 60 s.

**Key ideas.**
- **Event time vs processing time**: count by when the event happened, not when we saw it.
- **Watermark**: "I believe I've seen everything up to time T". Events later than the watermark go to a **side output / DLQ** or get fixed by reconciliation.
- **Windows**: tumbling (fixed, non-overlapping), sliding (overlapping), session.
- **Checkpoints** snapshot state for crash recovery. But ask whether you need them: with 1-minute windows and 7-day stream retention, replaying is enough ([Ad Click Aggregator](03-ad-click-aggregator-detailed.md)).

**Trade-offs.** Real-time numbers and less load on stores, at the cost of operational complexity. Streaming for speed, batch for truth: see [pre-aggregation and reconciliation](#p-aggregation).

### 3.11 Search index (Elasticsearch) <a id="bb-search"></a>

**What.** A distributed search engine built on an **inverted index** (word → list of documents). Gives full-text search, relevance scoring, fuzzy matching (typos), facets, autocomplete and geo queries (`geo_point`, `geo_distance`).

**When.** Any time someone types words into a search box, or mixes text with filters and location. `LIKE '%term%'` on the main database is the *bad* answer in every topic that has search.

**How we keep it in sync.** Never dual-write from the app (one write fails and they drift). Write only to the source-of-truth DB and stream changes through **CDC → Kafka → Indexer → Elasticsearch**, typically 1–2 s behind ([E-commerce](06-ecommerce-amazon-detailed.md), [Netflix](05-netflix-detailed.md), [BookMyShow](13-bookmyshow-detailed.md), [Proximity Search](04-proximity-search-detailed.md)).

**Gotchas.**
- It's eventually consistent and **not a source of truth**.
- Indexes grow without limit; use **daily indexes + Index Lifecycle Management** and keep only the hot window (14 days for logs).
- Put free text in `must` (scored) and exact filters in `filter` (cached, unscored).
- Have a degraded mode if it's down: fall back to the primary store with fewer features ("Limited search mode", [Logging System](12-logger-system-detailed.md)).
- Cache popular queries (Redis, 10 min) and use Elasticsearch's own query/request caches.

Used in: [E-commerce](06-ecommerce-amazon-detailed.md), [Netflix](05-netflix-detailed.md), [BookMyShow](13-bookmyshow-detailed.md), [Proximity Search](04-proximity-search-detailed.md), [Logging System](12-logger-system-detailed.md).

### 3.12 Time-series and OLAP stores <a id="bb-olap"></a>

**What.** OLAP databases (Druid, ClickHouse, Pinot, Snowflake, BigQuery) store data in **columns** and are built for scans and aggregations over many rows with many dimensions. Time-series databases (InfluxDB, Prometheus, Timestream) are optimised for metrics keyed by time.

**When.** Dashboards and analytics over pre-aggregated data: advertiser click metrics ([Ad Click Aggregator](03-ad-click-aggregator-detailed.md)), reports in [Notification System](16-notification-system-detailed.md), cold log queries via Parquet + Athena ([Logging System](12-logger-system-detailed.md)).

**Trade-offs.**
- "OLAP over a time-series database, because advertisers will want to slice by many dimensions."
- Druid/ClickHouse for many concurrent dashboards; Snowflake/BigQuery for ease.
- **Roll-up tables** (minute → hour → day) make long-range queries cheap. Query coarse first, drill down.
- Not for transactional writes or point lookups by ID.

### 3.13 Coordination services (ZooKeeper, etcd) <a id="bb-coordination"></a>

**What.** Small, strongly consistent (consensus-based: ZAB in ZooKeeper, Raft in etcd) stores for **cluster metadata**: configuration, membership, leader election, locks with fencing, watches that push changes.

**When.**
- **Pushing config** to many nodes in seconds via watches: rate-limit rules in [Rate Limiter](18-rate-limiter-detailed.md) (vs polling every 30 s).
- **Service registry / membership**: which chat server owns which users in the consistent-hashing option of [WhatsApp](08-whatsapp-detailed.md); document ownership with leases in [Google Docs](07-google-docs-detailed.md).
- **Leader election** for singletons like a scheduler Watcher ([Task Scheduler](10-task-scheduler-detailed.md)).

**Gotchas.** Not for high-volume data or hot paths. Small writes only. Adds an operationally sensitive component; managed alternatives (DynamoDB conditional writes, Redis with care) are often enough.

### 3.14 Workflow engines / durable execution (Temporal, Step Functions) <a id="bb-workflow"></a>

**What.** Engines that run a multi-step process as code, persisting each step and timer so the workflow survives crashes and resumes where it left off.

**When.** "Wait for a human with a timeout" and long multi-step processes with compensations:
- Offer a ride, wait 10 s, move to next driver ([Uber](19-uber-detailed.md); Uber built Cadence, which became Temporal).
- Orchestrated sagas ([Order Management](17-order-management-system-detailed.md)).
- Video-processing DAGs ([YouTube](21-youtube-detailed.md)).
- Tenant/silo onboarding ([Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md)).
- Job dependency DAGs ([Task Scheduler](10-task-scheduler-detailed.md) follow-up).

**Trade-offs.** Removes a lot of hand-built timer, retry and state-machine code, at the cost of a new platform to run (or a managed one to pay for). Activities still need to be idempotent.

### 3.15 Real-time transport: polling, long polling, SSE, WebSockets <a id="bb-realtime"></a>

| Option | How it works | Good for | Costs |
|---|---|---|---|
| **Short polling** | Client asks every N seconds | Simple status checks: submission result every 1 s, leaderboard every 5 s ([Online Judge](01-online-judge-detailed.md)), sync safety net ([Dropbox](11-dropbox-detailed.md)) | Wasted requests; 200M clients polling every 30 s ≈ 7M QPS ([WhatsApp](08-whatsapp-detailed.md)) |
| **Long polling** *(extra)* | Server holds the request open until there's data or a timeout | Infrequent server → client updates where SSE/WS aren't available | Each wait holds a connection; reconnect after every message |
| **SSE** (Server-Sent Events) | One long HTTP response streaming events server → client | One-way pushes: seat map changes ([BookMyShow](13-bookmyshow-detailed.md)), notifications | One-way only; per-connection state on the server |
| **WebSocket** | Full-duplex connection over one TCP socket | Two-way, constant traffic: chat ([WhatsApp](08-whatsapp-detailed.md)), collaborative editing ([Google Docs](07-google-docs-detailed.md)), live log tail ([Logging System](12-logger-system-detailed.md)), live tracking ([Uber](19-uber-detailed.md), [E-commerce](06-ecommerce-amazon-detailed.md)) | Stateful servers; need routing (consistent hashing or pub/sub), heartbeats and reconnect logic |
| **Mobile push** (APNs/FCM) | OS-level push to a device | Waking an offline app, driver offers ([Uber](19-uber-detailed.md)), notifications ([Notification System](16-notification-system-detailed.md)) | Best effort, provider limits, dead tokens |

**Rules of thumb from the topics.**
- Pick the **simplest that meets the latency need**. "WebSockets would work, but polling every 5 seconds is simpler and good enough here" ([Online Judge](01-online-judge-detailed.md)).
- **Push for speed, poll for safety** ([Dropbox](11-dropbox-detailed.md)): combine a push channel with a periodic catch-up.
- WebSockets need **heartbeats** (10–30 s) to detect dead connections; TCP keepalive takes minutes.
- On reconnect, send the **last sequence number** you saw and replay from there ([Google Docs](07-google-docs-detailed.md), [Logging System](12-logger-system-detailed.md) `since`).

### 3.16 Third-party providers (payments, messaging, maps) <a id="bb-providers"></a>

Many designs depend on systems we don't control: Stripe or another payment gateway ([E-commerce](06-ecommerce-amazon-detailed.md), [BookMyShow](13-bookmyshow-detailed.md), [Order Management](17-order-management-system-detailed.md), [Netflix](05-netflix-detailed.md), [Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md)), Twilio/SendGrid/FCM ([Notification System](16-notification-system-detailed.md)), mapping APIs ([Uber](19-uber-detailed.md)), DNS providers ([Web Crawler](02-web-crawler-detailed.md)).

Rules we use every time:
- **The provider's signed webhook is the source of truth**, not the client's redirect or "I paid".
- Pass our own ID (orderId) as the **provider's idempotency key**, and dedupe webhooks by event ID.
- They won't join a distributed transaction, so **2PC is impossible**; use a saga.
- Respect their **rate limits** with a shared token bucket; add a **fallback provider behind a circuit breaker**.
- **Reconcile** daily against their reports; webhooks get lost.

---

## 4. Core patterns <a id="s4-core-patterns"></a>

Patterns are the reusable moves. Each entry has the idea, when to use it, trade-offs, the bad/good/great ladder where the topics show one, and where it's used.

### 4.1 Data modelling and indexing <a id="p-data-modelling"></a>

**Idea.** Design tables around the **queries you must answer**, then add the index that makes each query a lookup or a short range scan instead of a full scan.

- **Primary key = the hot lookup.** Short code as PK ([URL Shortener](20-url-shortener-detailed.md)) gives an index and uniqueness for free.
- **Composite keys for "latest N of X"**: partition key + sort key, e.g. Post GSI `(creatorId, createdAt)` ([News Feed](15-news-feed-detailed.md)), `(customer_id, created_at)` ([Order Management](17-order-management-system-detailed.md)), Executions by `(time_bucket, execution_time)` ([Task Scheduler](10-task-scheduler-detailed.md)).
- **Reverse index for the other direction**: Follow table + reversed GSI ([News Feed](15-news-feed-detailed.md)); ChatParticipant `(chatId, participantId)` + GSI the other way ([WhatsApp](08-whatsapp-detailed.md)); SharedFiles `(userId, fileId)` instead of a share list on each file ([Dropbox](11-dropbox-detailed.md)).
- **Table per query** in Cassandra: `logs_by_service`, `logs_by_traceid`, `logs_by_level` ([Logging System](12-logger-system-detailed.md)).
- **Pick the store per need** (polyglot persistence): MySQL for users and orders, MongoDB for products, Postgres for carts and inventory, Elasticsearch for search, Redis for hot data, S3 for bytes ([E-commerce](06-ecommerce-amazon-detailed.md)). But don't add a store without a reason; "sharing one database across services is fine here, because booking needs transactions across tightly linked tables" ([BookMyShow](13-bookmyshow-detailed.md)).
- **Normalise the source of truth, denormalise read models.** Feeds store post IDs, not full posts, and hydrate from a cache ([News Feed](15-news-feed-detailed.md)).
- **Status columns and state machines.** PROCESSING → COMPLETED, uploading → uploaded, PENDING_PAYMENT → CONFIRMED. Make every transition a conditional update.
- **Don't reach for a graph DB** for one-hop relationships ([News Feed](15-news-feed-detailed.md)).

### 4.2 Sharding / partitioning and choosing a key <a id="p-sharding"></a>

**Idea.** Split data across machines so each holds part of it. The **partition key** decides which machine.

**When.** Only when data size or write rate outgrows one machine. URL Shortener's 500 GB and Proximity Search's 10 GB **don't need sharding**, and saying so is a good signal.

**How to choose the key.**
1. **Shard by the main access key** so most requests hit one shard: `userId` in [Dropbox](11-dropbox-detailed.md), `videoId` in [YouTube](21-youtube-detailed.md), `tenant_id` in [Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md), `AdId` in [Ad Click Aggregator](03-ad-click-aggregator-detailed.md), the client key in [Rate Limiter](18-rate-limiter-detailed.md), customer ID for orders.
2. **Keep things that transact together on one shard**: shard bookings by city or theatre ([BookMyShow](13-bookmyshow-detailed.md)).
3. **Shard by geography when the problem is local**: rides by region ([Uber](19-uber-detailed.md)), places by geohash prefix ([Proximity Search](04-proximity-search-detailed.md)). Search neighbouring shards only near borders (**scatter-gather**).
4. **Avoid keys that concentrate load**: a "now" time bucket, a celebrity, a viral ad. Add a suffix ([hot keys](#p-hot-keys)).
5. **Make it movable**: a **directory/catalog** (tenant → shard/cell) lets you move one big tenant; pure `hash % N` doesn't ([Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md)).

**Ladder** ([Proximity Search](04-proximity-search-detailed.md), [Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md)): *Bad:* `hash(key) % N` (adding a shard moves everyone). *Good:* consistent hashing or by-region. *Great:* consistent hashing / hash slots with a catalog for exceptions; geohash-prefix sharding with scatter-gather near borders.

**Trade-offs.** Cross-shard queries and transactions become expensive; rebalancing is work; hot shards still happen.

### 4.3 Consistent hashing <a id="p-consistent-hashing"></a>

**Idea.** Place nodes and keys on a ring; a key belongs to the next node clockwise. Adding or removing a node moves only about **1/N** of keys, instead of nearly all of them with modulo hashing. **Virtual nodes** (many points per physical node) even out the load and spread a dead node's keys over many survivors. Redis Cluster's **fixed hash slots** (16,384) are a close cousin: keys map to slots, slots map to nodes, and you move slots.

**When.** Routing keys to cache nodes ([Distributed Cache](09-distributed-cache-detailed.md)), rate-limit buckets to Redis shards ([Rate Limiter](18-rate-limiter-detailed.md)), documents to WebSocket servers ([Google Docs](07-google-docs-detailed.md)), users to chat servers ([WhatsApp](08-whatsapp-detailed.md)), geo shards ([Proximity Search](04-proximity-search-detailed.md), [Uber](19-uber-detailed.md)).

**Ladder** ([Distributed Cache](09-distributed-cache-detailed.md), [Google Docs](07-google-docs-detailed.md)): *Bad:* round robin or `hash % N`. *Good:* consistent hashing (ranges can be lopsided). *Great:* consistent hashing with virtual nodes or hash slots, plus client-side routing and leases for single ownership.

**Gotcha.** It moves *fewer* keys, not zero; moved stateful connections still reconnect. It doesn't fix a single hot key.

### 4.4 Replication (leader/follower, quorum) <a id="p-replication"></a>

**Idea.** Keep copies of data on several machines for availability, durability and read scale.

- **Leader/follower (primary/replica).** Writes go to the leader, replicate to followers. **Synchronous** replication is safe but every write waits on the slowest replica. **Asynchronous** is fast but loses recent writes on failover. For a cache, async plus automatic failover is the great answer ([Distributed Cache](09-distributed-cache-detailed.md)).
- **Read replicas** scale reads but serve slightly stale data; read your own writes from the leader or show the just-returned response ([Order Management](17-order-management-system-detailed.md)).
- **Leaderless / quorum** (Cassandra, Dynamo-style). With N replicas, write to W and read from R; if **R + W > N** reads see the latest write. RF 3 + `QUORUM` ([Logging System](12-logger-system-detailed.md)).
- **Replicas for hot reads**: a replicated post cache where any copy serves any post ([News Feed](15-news-feed-detailed.md)). Replicas don't help hot *writes*.
- **Failover** needs failure detection (gossip, heartbeats) and a **majority vote** to avoid **split brain**, where two nodes both think they're primary ([Distributed Cache](09-distributed-cache-detailed.md)).

**Where synchronous matters:** orders, inventory and payments in a standby region; everything else async ([E-commerce](06-ecommerce-amazon-detailed.md) follow-up).

### 4.5 Consistency models, CAP and PACELC <a id="p-consistency"></a>

**Idea.** During a network **partition**, a distributed system must choose between **Consistency** (everyone sees the latest write or gets an error) and **Availability** (everyone gets an answer, maybe stale). That's CAP. **PACELC** *(extra; the docs don't name it)* adds: **E**lse, when there's no partition, you trade **L**atency against **C**onsistency, which is the choice you make every day (sync vs async replication).

**Spectrum we actually use:**
- **Strong / linearizable**: one place decides (a DB row with a conditional update, a single leader, a lock with fencing).
- **Read-your-writes**: the user sees their own change immediately, others later.
- **Eventual**: copies converge (search indexes via CDC, feeds within a minute, caches with TTL, replicas).

**The key habit: split by feature, not by system.**

| Topic | Strong | Eventual |
|---|---|---|
| [E-commerce](06-ecommerce-amazon-detailed.md) | Inventory, orders, payment | Browse, search, cart display |
| [BookMyShow](13-bookmyshow-detailed.md) | Booking a seat | Viewing and searching shows |
| [Uber](19-uber-detailed.md) | Driver assignment | Driver positions, ETAs |
| [Netflix](05-netflix-detailed.md) | Subscriptions, payments | Catalog, search, watch progress |
| [Order Management](17-order-management-system-detailed.md) | Stock, order and payment state | History, notifications |
| [News Feed](15-news-feed-detailed.md), [Dropbox](11-dropbox-detailed.md), [Logging System](12-logger-system-detailed.md), [Distributed Cache](09-distributed-cache-detailed.md), [Rate Limiter](18-rate-limiter-detailed.md) | — | Almost everything |

"Browsing picks availability. Ordering picks consistency." "Everything can be eventually consistent except money."

**Convergence without consensus:** [Google Docs](07-google-docs-detailed.md) needs every replica to end with the same text. OT gets it via a single ordering server; CRDTs get it mathematically.

### 4.6 Caching strategies <a id="p-caching"></a>

**Idea.** Keep hot data in memory close to the reader to cut latency and protect the database.

**Where to cache** (outside → in): browser, **CDN/edge**, gateway, **local in-process cache** (short TTL, for hot keys), **distributed cache** (Redis), DB buffer pool.

**Write strategies:**
- **Cache-aside (lazy loading)**: read cache → on miss read DB → fill cache; on update, **delete** the key. The default in the topics ([URL Shortener](20-url-shortener-detailed.md), [E-commerce](06-ecommerce-amazon-detailed.md), [Distributed Cache](09-distributed-cache-detailed.md) follow-up).
- **Read-through**: the cache loads from the DB itself ([BookMyShow](13-bookmyshow-detailed.md) show pages).
- **Write-through**: write cache and DB together; fresher, slower writes.
- **Write-behind (write-back)**: write cache, flush to DB in batches; fast, risks loss. Watch progress in Redis batched to Cassandra every 60 s ([Netflix](05-netflix-detailed.md)).

**Invalidation.**
- TTLs are the safety net. Never cache longer than the data lives (cache TTL ≤ link expiry in [URL Shortener](20-url-shortener-detailed.md)).
- **Event-driven invalidation** beats TTL-only: CDC or a Kafka topic refreshes the cache on change ([E-commerce](06-ecommerce-amazon-detailed.md), [Notification System](16-notification-system-detailed.md) preferences, [Proximity Search](04-proximity-search-detailed.md) indexer).
- **Immutable versions** make caching trivial: templates are versioned, never edited ([Notification System](16-notification-system-detailed.md)).

**Cache keys.** Normalise them or they never hit: round coordinates to a geohash cell ([Proximity Search](04-proximity-search-detailed.md)); include every search parameter ([BookMyShow](13-bookmyshow-detailed.md)); **prefix with tenant** ([Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md)).

**Stampede (thundering herd).** Many requests miss at once and all hit the DB. Fixes: let one request rebuild under a short lock (request coalescing), **jitter TTLs**, refresh hot keys early, CDN origin shield ([Distributed Cache](09-distributed-cache-detailed.md), [Netflix](05-netflix-detailed.md)).

**Eviction.** LRU by default; LFU resists one-off scans.

**Ladder** (typical): *Bad:* every read hits the DB. *Good:* cache-aside with TTLs (stale until expiry). *Great:* multi-tier (CDN + Redis + DB), invalidated by change events, with a plan for hot keys.

### 4.7 Idempotency keys and deduplication <a id="p-idempotency"></a>

**Idea.** Make repeating an operation have the same effect as doing it once. Networks time out, clients retry, queues redeliver, webhooks arrive twice. Idempotency is what makes retries safe.

**Tools, from simple to thorough:**
1. **Natural idempotency**: `PUT /follow` ([News Feed](15-news-feed-detailed.md)), "set status to X".
2. **Unique constraints**: `fare_id UNIQUE` on rides ([Uber](19-uber-detailed.md)), `UNIQUE(order_id)` on payments.
3. **Client-generated IDs**: message ID ([WhatsApp](08-whatsapp-detailed.md)), op ID ([Google Docs](07-google-docs-detailed.md)), `Idempotency-Key` header ([Order Management](17-order-management-system-detailed.md), [Notification System](16-notification-system-detailed.md)).
4. **Idempotency record**: key → status (in progress / completed) + request hash + stored response, kept ~24 h. A repeat returns the same response; a different body with the same key is rejected.
5. **Conditional state transitions**: update only if still `PENDING`; zero rows changed means already handled ([E-commerce](06-ecommerce-amazon-detailed.md) webhooks).
6. **Consumer-side dedup**: check `delivery_status` before sending ([Notification System](16-notification-system-detailed.md)), dedupe by `event_id` ([E-commerce](06-ecommerce-amazon-detailed.md), [Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md) metering).
7. **Pass the key downstream**: our orderId becomes the payment provider's idempotency key.

**Content dedup** is a cousin: hash the content to skip duplicates ([Web Crawler](02-web-crawler-detailed.md) content hash, [Dropbox](11-dropbox-detailed.md) chunk fingerprints, [Logging System](12-logger-system-detailed.md) 5-minute window).

**Dedup location matters.** In [Ad Click Aggregator](03-ad-click-aggregator-detailed.md), dedup **before** the stream with a **signed impression ID**, otherwise duplicates on either side of a minute boundary both get counted. Write to the stream **before** the dedup cache: "a rare duplicate is fixable, a lost click isn't."

**Ladder** ([Order Management](17-order-management-system-detailed.md)): *Bad:* disable the button and hope. *Good:* idempotency key + unique constraint. *Great:* idempotency record with request hash, provider idempotency keys, webhook dedup, and conditional state changes end to end.

### 4.8 Delivery semantics <a id="p-delivery"></a>

- **At-most-once**: send and forget. May lose. Redis Pub/Sub ([WhatsApp](08-whatsapp-detailed.md)). OK only as a fast path in front of something durable.
- **At-least-once**: retry until acked. May duplicate. The default in every reliable pipeline here: SQS, Kafka with commit-after-processing, outbox relays, webhooks.
- **Exactly-once**: not realistic end to end across DBs and third parties. Kafka's exactly-once covers Kafka-to-Kafka, not your DB writes or provider calls ([Order Management](17-order-management-system-detailed.md)).

**The formula:** **at-least-once delivery + idempotent consumers = effectively exactly-once** (the "exactly-once illusion"). Say "exactly-once isn't realistic, so we go at-least-once and make the tasks idempotent" ([Task Scheduler](10-task-scheduler-detailed.md)).

**Ack after durable save.** Save first, then ack, then deliver: [WhatsApp](08-whatsapp-detailed.md) saves to Message + Inbox before replying "success"; [Google Docs](07-google-docs-detailed.md) appends to Cassandra before acknowledging; [Logging System](12-logger-system-detailed.md) returns 202 only once Kafka has it. Client acks let the server safely delete (WhatsApp Inbox).

### 4.9 Transactional outbox and CDC <a id="p-outbox"></a>

**Problem: the dual write.** We need to update the database *and* publish an event. Doing them separately means a crash in between loses the event (or publishes an event for a rolled-back change). Writing to the DB and Elasticsearch separately makes them drift.

**Idea.** In the **same transaction** as the business change, insert an **outbox row**. A relay (polling publisher or **CDC** such as Debezium reading the DB log) publishes outbox rows to Kafka and marks them sent.

```mermaid
flowchart LR
    S["Service"] -->|"one transaction"| DB[("DB: business row<br/>+ outbox row")]
    DB -->|"CDC / relay"| K[["Kafka"]]
    K --> C1["Consumer A<br/>(idempotent)"]
    K --> C2["Consumer B<br/>(idempotent)"]
```

**CDC alone** (no outbox table) is how we keep search and caches in sync: stream the DB's change log into Kafka and let an indexer update Elasticsearch or invalidate Redis.

**Trade-offs.** At-least-once (the relay can publish twice), so consumers dedupe. Adds lag (1–2 s). Key events by entity ID to keep per-entity order.

**Ladder** ([Notification System](16-notification-system-detailed.md)): *Bad:* save then publish. *Good:* a sweeper republishing rows stuck in PENDING (slow, duplicates). *Great:* transactional outbox + CDC publisher.

Used in: [Notification System](16-notification-system-detailed.md), [Order Management](17-order-management-system-detailed.md), [E-commerce](06-ecommerce-amazon-detailed.md), [Netflix](05-netflix-detailed.md); CDC to search in [Proximity Search](04-proximity-search-detailed.md), [BookMyShow](13-bookmyshow-detailed.md), [E-commerce](06-ecommerce-amazon-detailed.md), [Netflix](05-netflix-detailed.md); CDC for tenant moves in [Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md).

### 4.10 Sagas and distributed transactions <a id="p-sagas"></a>

**Problem.** A business action spans several services or a third party (reserve stock, charge card, confirm order). **Two-phase commit (2PC)** would lock everything until all agree, and external providers won't join it.

**Idea.** A **saga** is a sequence of local transactions, each with a **compensating action** that undoes it: release stock, refund, cancel.

- **Choreography**: each service reacts to others' events. Loose, but hard to follow with many steps.
- **Orchestration**: one orchestrator (Order Service, Temporal, Step Functions) drives the steps and compensations. Easier to reason about and observe.

**Rules.** Put steps that can't be undone (shipping) **last**. Every step and compensation must be idempotent. Model the order as a **state machine** with conditional transitions. Expect late events (payment arrives after the hold expired → try to re-reserve, else refund automatically).

**Ladder** ([Order Management](17-order-management-system-detailed.md)): *Bad:* 2PC. *Good:* choreography saga. *Great:* orchestrated saga with compensations, outbox events and reconciliation.

Used in: [Order Management](17-order-management-system-detailed.md), [E-commerce](06-ecommerce-amazon-detailed.md), [Netflix](05-netflix-detailed.md) (subscription + payment), [BookMyShow](13-bookmyshow-detailed.md) (hold → pay → confirm/refund), [Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md) (retryable onboarding steps).

### 4.11 CQRS and event sourcing <a id="p-cqrs"></a>

**CQRS** (Command Query Responsibility Segregation): use one model for writes (normalised, transactional) and a separate **read model** shaped for the queries, kept up to date from events. In [Order Management](17-order-management-system-detailed.md), a projector builds one DynamoDB document per order, keyed by customer, from Kafka events. Search indexes fed by CDC and precomputed feeds are CQRS in spirit too.

- **When:** reads need a very different shape or scale than writes; joining many services per page load is slow.
- **Trade-off:** the read model is eventually consistent. Show the just-returned response right after a write.

**Event sourcing** *(extra as a named pattern)*: store the **sequence of events** as the source of truth and derive state by replaying them. The topics use close relatives: [Google Docs](07-google-docs-detailed.md) stores a base snapshot plus an **append-only op log** and **compacts** it; [Ad Click Aggregator](03-ad-click-aggregator-detailed.md) keeps raw clicks to recompute totals. Gains: full history, replay, audit. Costs: snapshots/compaction, schema evolution of old events, harder queries.

### 4.12 Fan-out on write vs fan-out on read <a id="p-fanout"></a>

**Fan-out on read (pull):** build the result when someone reads it (query everyone you follow and merge). Cheap writes, expensive reads.

**Fan-out on write (push):** when something is written, push it to every reader's precomputed inbox/feed. Cheap reads, expensive writes, and a disaster for accounts with millions of followers.

**Hybrid:** push for normal accounts, pull for celebrities above a follower threshold, merge at read time.

**Ladder** ([News Feed](15-news-feed-detailed.md)): *Bad:* build every feed on read, or fan out inside the post request. *Good:* queue + Feed Workers for background fan-out. *Great:* hybrid with a `precomputed` flag on Follow; store only post IDs (~200 per user); hydrate from a replicated post cache.

**Same idea elsewhere:** per-recipient Inbox rows ([WhatsApp](08-whatsapp-detailed.md)); per-user pub/sub channels with a switch to per-chat channels for big groups; notifying all sharers via a queue for big fan-outs ([Dropbox](11-dropbox-detailed.md)); one notification request → many channels and devices ([Notification System](16-notification-system-detailed.md)).

### 4.13 Distributed locks, leases and TTL holds <a id="p-locks"></a>

**Idea.** Let exactly one actor own something for a while, across many servers. A **lease** is a lock with an expiry: if the holder dies, it frees itself.

**Redis lock:** `SET lock:driver:42 ride:9001 NX PX 10000`. Only succeeds if free, expires after 10 s. Value = owner, so only the owner releases it (check-and-delete in Lua).

| Use | TTL | Topic |
|---|---|---|
| Driver has one outstanding offer | 10 s | [Uber](19-uber-detailed.md) |
| Seat held while paying | 10 min | [BookMyShow](13-bookmyshow-detailed.md) |
| Turn away competing checkouts early | 30 s | [E-commerce](06-ecommerce-amazon-detailed.md) |
| One crawler per domain at a time | = crawl delay | [Web Crawler](02-web-crawler-detailed.md) |
| One owner per document during failover | lease | [Google Docs](07-google-docs-detailed.md) |
| Stock reservation | 10–15 min | [Order Management](17-order-management-system-detailed.md) |

**The rule that makes locks safe:** **the lock coordinates, the database decides.** Redis can lose locks on failover and locks can expire mid-operation, so the final write must be a conditional DB update (`WHERE status='REQUESTED'`, OCC on the ticket row). "If Redis dies we still never double book."

**Gotchas.**
- Locks without expiry get stuck forever. Timers in a server's memory die with it.
- Holding a DB lock for minutes is the bad answer; use a TTL hold instead.
- Lock multiple resources **in sorted order** to avoid deadlock ([BookMyShow](13-bookmyshow-detailed.md)).
- For strict mutual exclusion use **fencing tokens** (monotonic numbers checked by the storage) *(extra)*; Redlock is debated *(extra)*.
- Show holds to others correctly: a sorted set **scored by expiry**, not a plain set.

**Ladder** ([Uber](19-uber-detailed.md), [BookMyShow](13-bookmyshow-detailed.md)): *Bad:* in-memory locks or long DB locks. *Good:* status column + expiry + cleanup cron. *Great:* Redis TTL lock (or "expired reservation = free" in one short transaction) plus a conditional DB write as the source of truth.

### 4.14 Optimistic vs pessimistic concurrency <a id="p-concurrency"></a>

- **Pessimistic:** lock first, then act. `SELECT ... FOR UPDATE`. Correct and simple, but contention queues everyone on a hot row, and long holds tie up connections.
- **Optimistic (OCC):** read a `version`, write `WHERE version = ?`; on conflict, retry or fail. Great when conflicts are rare.
- **Conditional atomic update:** check and change in one statement: `UPDATE inventory SET reserved = reserved + :q WHERE sku = :s AND on_hand - reserved >= :q`. Zero rows = sold out. The *great* answer for overselling ([Order Management](17-order-management-system-detailed.md)); "even a lost lock can't oversell" ([E-commerce](06-ecommerce-amazon-detailed.md)).
- **Atomic commands in Redis:** `INCR`, `DECRBY`, Lua scripts for read-compute-write ([Rate Limiter](18-rate-limiter-detailed.md)).
- **`SKIP LOCKED`:** one row per unit, workers grab different rows without waiting ([E-commerce](06-ecommerce-amazon-detailed.md) flash sale).

**Overselling ladder** ([E-commerce](06-ecommerce-amazon-detailed.md), [Order Management](17-order-management-system-detailed.md)): *Bad:* read then write (two buyers both see 1). *Good:* `FOR UPDATE` + reserve. *Great:* conditional decrement + reservation with TTL; Redis gate in front for hot SKUs; deduct only after payment.

### 4.15 Leader election and single ownership <a id="p-leader"></a>

**Idea.** Some work must happen in exactly one place: ordering a document's edits, running the scheduler Watcher, owning a shard's writes.

**How.** A consensus store (ZooKeeper/etcd) or a lease in a DB/Redis picks the leader; the leader renews the lease; if it stops renewing, another node takes over. Majority voting avoids split brain ([Distributed Cache](09-distributed-cache-detailed.md) failover).

**Used in:** [Google Docs](07-google-docs-detailed.md) (one OT server per document, lease during failover, which is why one document is capped at ~100 editors), [Task Scheduler](10-task-scheduler-detailed.md) (standby Watcher; the *queued* status check prevents duplicates after takeover), [Distributed Cache](09-distributed-cache-detailed.md) (replica promotion), [WhatsApp](08-whatsapp-detailed.md) (server registry).

**Gotcha.** A paused old leader can wake up and act; protect writes with fencing tokens or conditional status updates.

### 4.16 Rate-limiting algorithms <a id="p-rate-limiting"></a>

| Algorithm | How | Pros | Cons |
|---|---|---|---|
| Fixed window counter | Count per minute, reset on the minute | Simplest | 2x burst at window edges |
| Sliding window log | Store every timestamp | Exact | Memory-hungry at 1M rps |
| Sliding window counter | Weight last window's count by overlap | Cheap, close | Approximate |
| **Token bucket** | Tokens refill at a steady rate up to a cap; each request takes one | Allows bursts, caps steady rate, two numbers per client | Two parameters to tune |
| Leaky bucket *(extra)* | Queue drains at a fixed rate | Smooth output | Adds latency; queues |

**Distributed design** ([Rate Limiter](18-rate-limiter-detailed.md)): limiter at the **API gateway**; state in **Redis sharded by the client key**; the check is one **Lua script** (read-compute-write atomically; use `redis.call('TIME')` to avoid clock skew); `EXPIRE` idle buckets; layered rules (user, IP, endpoint, global), enforce the strictest; reject fast with **429** + `X-RateLimit-*` and `Retry-After`; rules pushed via ZooKeeper; **fail open vs fail closed** is a deliberate choice.

**Other uses:** per-domain politeness (1 req/s, sliding window + jitter, [Web Crawler](02-web-crawler-detailed.md)); **per-provider** shared token bucket ([Notification System](16-notification-system-detailed.md)); **per-tenant** buckets with plan limits ([Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md)); per-client ingestion limits ([Logging System](12-logger-system-detailed.md)); per-user limits in flash sales and posting.

### 4.17 Backpressure and load shedding <a id="p-backpressure"></a>

**Idea.** When downstream is slower than upstream, don't let the gap crash anything. **Backpressure** slows or buffers producers; **load shedding** deliberately rejects some work to protect the rest.

**Tools in the topics.**
- **A durable buffer** absorbs bursts: Kafka in front of providers ([Notification System](16-notification-system-detailed.md)), in front of storage ([Logging System](12-logger-system-detailed.md)), SQS in front of runners ([Online Judge](01-online-judge-detailed.md)), match queue ([Uber](19-uber-detailed.md)).
- **Drain at a steady rate**: Kafka checkout queue ([E-commerce](06-ecommerce-amazon-detailed.md)), virtual waiting room.
- **Fail fast** with 429 instead of queuing rejected requests ([Rate Limiter](18-rate-limiter-detailed.md)).
- **Priority separation** so low-priority floods don't starve critical work (OTP vs marketing topics).
- **Client-side relief**: agent batching, disk buffers, sampling (10% of DEBUG, all ERRORs) ([Logging System](12-logger-system-detailed.md)); adaptive ping intervals ([Uber](19-uber-detailed.md)).
- **Circuit breaker** around a failing provider, with a fallback ([Notification System](16-notification-system-detailed.md)).
- **Load shedding / degraded modes** *(extra framing)*: drop non-critical features (recommendations, live counts) under load, "limited search mode", serve stale cache.

### 4.18 Retries with backoff, jitter and DLQ <a id="p-retries"></a>

**Idea.** Retry **transient** failures, with **exponential backoff** (wait longer each time) and **jitter** (randomise so retries don't sync up), up to a **max attempts**; then park the message in a **dead letter queue (DLQ)** and alert.

**Implementations.**
- **SQS visibility timeout:** on failure, `ChangeMessageVisibility` based on `ApproximateReceiveCount`; redrive to DLQ after 5 ([Web Crawler](02-web-crawler-detailed.md)).
- **Kafka retry topics** with delays (1, 5, 15 min) then DLQ ([Notification System](16-notification-system-detailed.md)); DLQ after 3 in [E-commerce](06-ecommerce-amazon-detailed.md).
- **Agent retry** with disk buffer for 24 h ([Logging System](12-logger-system-detailed.md)).
- **Heartbeat-extended visibility** for long jobs ([Task Scheduler](10-task-scheduler-detailed.md)).

**Rules.** Never retry **permanent** failures (bounce, invalid number, APNs 410; delete dead tokens). Never back off inside a consumer that blocks a partition. In-memory retry timers die with the process. Reconnects need jitter too ([WhatsApp](08-whatsapp-detailed.md)). Retries require idempotency.

**Ladder** ([Web Crawler](02-web-crawler-detailed.md)): *Bad:* in-memory timer. *Good:* Kafka retry topic with next-retry time. *Great:* SQS visibility timeout + DLQ.

### 4.19 Geospatial indexing <a id="p-geo"></a>

**Problem.** A B-tree sorts by one number; location has two. An index on lat/lng only narrows to a strip around the planet.

**Approach.** Use a **spatial index to get candidates**, then compute **exact distance** (Haversine, Earth radius 6,371 km, ~0.5% error) on just those, sort, limit.

| Option | How | Best for |
|---|---|---|
| **Geohash** | Interleave lat/lng bits into a base-32 string; nearby places share a prefix; a plain B-tree works. Length 5 ≈ 4.9 km, 6 ≈ 1.2×0.6 km, 7 ≈ 150 m. **Query your cell + 8 neighbours** | Lots of points, simple stores, cache keys |
| **Quadtree** | Recursively split busy squares into four, in memory | Uneven density, < 1 ms, but rebuild on restart |
| **R-tree / GiST** (PostGIS) | Tree of bounding boxes; `ST_DWithin` | Source of truth, shapes and polygons |
| **S2 / H3** | Hierarchical cells on a sphere (S2 squares, H3 hexagons with equal-distance neighbours) | Even cell sizes, surge pricing and analytics (Uber made H3) |
| **Elasticsearch** `geo_point` | BKD tree + text + filters in one query | Search mixing location and text |
| **Redis geo** | Geohash scores in a sorted set; `GEOADD`/`GEOSEARCH` | **Moving points**, hot data, a few ms |

**Key questions.** "Are the points static or moving?" changes everything: static places → PostGIS + Elasticsearch; moving drivers → Redis geo with a "last seen" set to remove silent drivers. Precompute containing areas (neighbourhoods) at write time instead of polygon search at query time. Cap the radius. Widen it step by step when nothing is found. Shard by geohash prefix or region, scatter-gather near borders.

Used in: [Proximity Search](04-proximity-search-detailed.md), [Uber](19-uber-detailed.md).

### 4.20 Chunking, resumable uploads and dedup <a id="p-chunking"></a>

**Idea.** Split large files **on the client** into 5–10 MB chunks so uploads can run in parallel, show progress, survive network drops and resume.

**Flow** ([Dropbox](11-dropbox-detailed.md), [YouTube](21-youtube-detailed.md)): `CreateMultipartUpload` → one pre-signed URL per part → upload parts directly to S3 → client reports each part's **ETag** → backend **verifies with `ListParts`** ("trust but verify") → `CompleteMultipartUpload` → S3 event → mark *uploaded* (and start processing). Chunk status lives on the metadata row, so a resumed upload skips finished chunks.

**Fingerprints.** SHA-256 of the file and each chunk identifies content (for resume and dedup); a UUID `fileId` identifies the record. Cross-user dedup can leak "this file exists", so often do it per account.

**Delta sync.** Upload only changed chunks. Fixed-size chunks break when a byte is inserted, so use **content-defined chunking** with a rolling hash (Rabin). **Compress before encrypting**, and only when it pays (text yes, video no).

**Downloads** don't need chunks: HTTP **Range** requests give parallel and resumable downloads.

**Gotchas.** Chunking on the server is a classic mistake (the big request already happened). Clean up abandoned multipart uploads with lifecycle rules.

### 4.21 Video transcoding and adaptive bitrate <a id="p-video"></a>

**Idea.** Convert one uploaded file into many renditions (resolutions/bitrates/codecs), cut each into short **segments** (2–10 s) that start on a **keyframe** at the same boundaries, and publish **manifests** listing them. The player picks the rendition **per segment** based on measured bandwidth and buffer (**adaptive bitrate**, ABR).

- **HLS** (`.m3u8` + `.ts`/fMP4) for Apple; **DASH** (`.mpd` + `.m4s`) elsewhere.
- **Pipeline as a DAG**: split → transcode each segment × format in parallel (plus audio, transcripts) → build manifests → mark done. Run on many (GPU/spot) workers, autoscaled on queue depth, orchestrated by Temporal or similar. Workers pass **S3 URLs**, not files; outputs go to predictable keys so retries are safe.
- **Delivery** is via **CDN**; our servers hand out a (signed) manifest URL and are then out of the picture.
- Bitrates to remember: 4K ~20 Mbps, 1080p 8, 720p 5, 480p 2.5, 360p 1. Player buffers 20–40 s.
- **Cost levers:** better codecs (H.265, AV1), 4K only for popular titles, storage tiers, spot instances, high CDN hit rate.

**Ladder** ([Netflix](05-netflix-detailed.md), [YouTube](21-youtube-detailed.md)): *Bad:* one big file, or transcoding inside the upload request. *Good:* chunked single quality; one worker doing everything. *Great:* ABR with keyframe-aligned segments and manifests, parallel DAG pipeline, multi-tier CDN.

### 4.22 Collaborative editing: OT vs CRDT <a id="p-collab"></a>

**Problem.** Two people edit the same text at the same time. Applying each other's edits as written makes copies diverge (`cats!` vs `cat!s`).

- **Operational Transformation (OT):** a central server orders operations and **transforms** each against concurrent ones (Bob's `insert(3,"!")` becomes `insert(4,"!")` after Alice's insert). Needs **one place per document** to order edits, so route all editors of a doc to one server (consistent hashing + lease).
- **CRDT:** each character gets a permanent unique ID and position; ties break deterministically (e.g. by user ID); deletes leave tombstones. Converges **without a central server**: better for offline-first and peer-to-peer, at the cost of metadata overhead.

**Supporting pieces** ([Google Docs](07-google-docs-detailed.md)): send **operations, not documents**; server assigns `seq`; save to an append-only op log **before** ack; base snapshot in S3 + **compaction** when the last editor leaves (or after N ops); clients transform incoming ops against their unconfirmed ones; on reconnect send last `seq`; cursors and presence live only in memory. Sheets: ops target cells (few conflicts), plus a formula dependency graph.

### 4.23 Scheduling and delayed work <a id="p-scheduling"></a>

**Idea.** Run work at a future time, precisely and reliably, at scale.

**Two-layer design** ([Task Scheduler](10-task-scheduler-detailed.md)):
1. **Durable plan**: Executions stored by **time bucket** so "what's due soon?" is a cheap range read (add a random suffix to avoid a hot bucket).
2. **Precise trigger**: every 5 minutes a Watcher loads the next 5 minutes into **SQS with a per-message delay** (≤15 min), and jobs due very soon go straight to SQS. Alternative: a Redis sorted set scored by run time, polled every ~100 ms.

**Ladder:** *Bad:* poll the DB every second or scan everything. *Good:* Redis sorted set as a near-term buffer. *Great:* SQS delayed delivery + visibility timeout + idempotent tasks.

**Other delayed-work patterns in the topics:** recurring jobs write their next execution from the CRON expression; delay queue to check a driver's response after 10 s, or a durable workflow timer ([Uber](19-uber-detailed.md)); sweeper jobs to release expired reservations ([Order Management](17-order-management-system-detailed.md)); scheduled notifications picked up by a scheduler ([Notification System](16-notification-system-detailed.md)); URL re-crawl scheduler by last crawl time and popularity ([Web Crawler](02-web-crawler-detailed.md)); cron-driven compaction, roll-ups and retention.

### 4.24 Multi-tenancy isolation models <a id="p-multitenancy"></a>

| Model | What | Pros | Cons |
|---|---|---|---|
| **Silo** | Own DB or stack per tenant | Strong isolation, per-tenant tuning, easy compliance | Expensive (100k × $25 = $2.5M/month), migrations × N |
| **Pool** | Shared tables, `tenant_id` on every row | Cheap, instant onboarding | Isolation depends on code; noisy neighbours |
| **Bridge** | Mix: e.g. shared app, separate schemas/DBs | Middle ground | Complexity |

**Great answer** ([Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md)): **tiered**. Pool for free/standard, silo for enterprise, same code everywhere; a **tenant catalog** says where each tenant lives (cell, shard, region).

**Defence in depth:** tenant only from the signed token; tenant-aware data layer; **row-level security** with `SET LOCAL app.tenant_id`; tenant-scoped storage credentials; tenant in every cache key, file path, message and index; automated cross-tenant tests.

**Fairness:** per-tenant token buckets and quotas, fair job scheduling, per-tenant concurrency caps, statement timeouts, moving whales to their own shard/cell/silo, **cells** and **shuffle sharding** to limit blast radius.

**Operations:** migrations in **waves** with expand-and-contract; moving a tenant pool → silo by copying rows by `tenant_id` + CDC + flip the catalog; offboarding by deleting by `tenant_id` (per-tenant keys allow crypto-shredding); metering via events → hourly totals → billing.

Also relevant: per-client namespaces in [Logging System](12-logger-system-detailed.md), per-client API keys in [Notification System](16-notification-system-detailed.md).

### 4.25 Search and ranking basics <a id="p-search"></a>

- **Inverted index** for text; **analyzers** (tokenise, lowercase, stem), **fuzzy matching** for typos, **synonyms**, **autocomplete**, **facets** ([E-commerce](06-ecommerce-amazon-detailed.md)).
- **Relevance**: BM25-style text scoring *(extra)*, **boost** important fields (title), blend with business signals (popularity, rating) ([Netflix](05-netflix-detailed.md)).
- **Two-stage ranking**: cheap candidate generation, then re-rank a few hundred with a richer score: top ~100 by distance then re-rank by rating ([Proximity Search](04-proximity-search-detailed.md)); nearest 20 drivers by straight line then real driving time ([Uber](19-uber-detailed.md)); ranked feeds score a few hundred candidates ([News Feed](15-news-feed-detailed.md)).
- **Filters vs scoring**: exact filters don't affect score and are cached.
- **Pagination** with cursors or `search_after` *(extra)*; cap deep pages.
- **Freshness** via CDC; **cache** popular queries.

### 4.26 Hot keys and hot partitions <a id="p-hot-keys"></a>

**Problem.** Sharding spreads *keys*, not *load*. One viral post, celebrity, ad, SKU, video or tenant can overload one node.

**Hot reads:** replicas; **key copies** (`product:123:1..10`, read a random one); **local in-process cache** with a short TTL; a **replicated** (not sharded) cache ([News Feed](15-news-feed-detailed.md)); CDN.

**Hot writes:** replicas don't help. **Split the key** into sub-keys and sum on read (counters only) ([Distributed Cache](09-distributed-cache-detailed.md)); **suffix the partition key** (`AdId:0-N`, Flink strips the suffix and sums, [Ad Click Aggregator](03-ad-click-aggregator-detailed.md)); **batch writes** client-side; split a hot inventory row into buckets ([Order Management](17-order-management-system-detailed.md)); random suffix on time buckets ([Task Scheduler](10-task-scheduler-detailed.md)).

**Hot tenants/clients:** move to their own shard/cell/silo; per-client limits; premium tiers; blocklists for abuse ([Rate Limiter](18-rate-limiter-detailed.md), [Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md)).

**Celebrity fan-out:** see [fan-out](#p-fanout).

### 4.27 Pre-aggregation, windows and reconciliation <a id="p-aggregation"></a>

**Idea.** Do the expensive counting **ahead of time** so each query is cheap, and keep raw data so you can **recompute the truth** later.

- **Pre-aggregate** per key per time bucket (clicks per ad per minute); never `GROUP BY` raw rows on every query.
- **Roll-ups** (minute → hour → day) for long ranges.
- **Lambda architecture**: stream for speed (Flink), batch for truth (Spark over S3), a **reconciliation** job fixes the fast numbers ([Ad Click Aggregator](03-ad-click-aggregator-detailed.md)).
- **Reconciliation beyond analytics**: daily against the payment provider's settlement report and warehouse counts ([Order Management](17-order-management-system-detailed.md), [E-commerce](06-ecommerce-amazon-detailed.md)); webhook-never-arrived checks ([BookMyShow](13-bookmyshow-detailed.md)); metering totals vs billing ([Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md)). "Reconciliation is what catches the bugs everything else missed."
- **Metering**: quotas use fast approximate counters, bills use closed hourly totals with a grace period for late events.
- **Alerting on windows**: count matches in sliding windows with cooldowns, not per event ([Logging System](12-logger-system-detailed.md)).

### 4.28 Waiting rooms and flash sales <a id="p-waiting-room"></a>

**Problem.** 1M–10M people fight for a few hundred seats or 10,000 units. Total traffic isn't the issue; **one hot row** is.

**Ladder** ([BookMyShow](13-bookmyshow-detailed.md), [E-commerce](06-ecommerce-amazon-detailed.md), [Order Management](17-order-management-system-detailed.md)): *Bad:* let everyone in and hope autoscaling copes. *Good:* warm caches, scale early, per-user/IP limits, CAPTCHA; SSE seat-map updates. *Great:* a **virtual waiting room** (Redis sorted set by arrival) that admits users at a steady rate, plus a **Redis `DECRBY` stock gate** for instant "sold out", one row per unit with `SKIP LOCKED` or split buckets, a queue drained at a steady rate, short reservations, and the DB as the source of truth. Only admitted users can reserve.

### 4.29 Pagination with cursors <a id="p-pagination"></a>

Use a **cursor** (last seen timestamp/ID, or an opaque token) instead of page numbers. Offsets get slower with depth and shift when new items arrive. Feeds use the timestamp of the oldest post seen; ranked feeds use an opaque token ([News Feed](15-news-feed-detailed.md)); order history uses `(customer_id, created_at)` with a cursor ([Order Management](17-order-management-system-detailed.md)); search returns `nextCursor` ([Proximity Search](04-proximity-search-detailed.md)). For sync, prefer a **per-user sequence number** over `since=timestamp` because clocks drift ([Dropbox](11-dropbox-detailed.md)).

### 4.30 Probabilistic data structures <a id="p-probabilistic"></a>

- **Bloom filter**: "definitely not seen" or "maybe seen"; tiny memory, false positives. URL/content dedup ([Web Crawler](02-web-crawler-detailed.md)), though a hash index was enough there.
- **HyperLogLog**: approximate unique counts, mergeable across time buckets ([Ad Click Aggregator](03-ad-click-aggregator-detailed.md)).
- **SimHash/MinHash**: near-duplicate detection ([Web Crawler](02-web-crawler-detailed.md)).
- **Count-min sketch** *(extra)*: approximate heavy hitters (top-K hot keys).

Use them when exact answers are too costly and small errors are acceptable; say why.

### 4.31 Never trust the client <a id="p-trust"></a>

Appears in every topic and is one of the most common red flags. **Identity** (user, tenant, client) comes from the verified token or API key; **timestamps** from the server; **prices and totals** from the server's own data (`fareId`, Pricing service); **payment success** from the provider's signed webhook; **upload completion** from S3 (verify ETags with `ListParts`); **impression IDs** are HMAC-signed ([Ad Click Aggregator](03-ad-click-aggregator-detailed.md)); **user code** runs in a sandbox ([Online Judge](01-online-judge-detailed.md)). Server-side redirects so no click bypasses tracking. "We trust the client for the progress bar, but verify before marking anything done."

### 4.32 Heartbeats and failure detection <a id="p-heartbeats"></a>

Detect dead things quickly and let work move elsewhere.

- **Connection heartbeats** every 10–30 s (WhatsApp: 10 s + 5 s timeout → dead within 15 s). Piggyback a **per-user sequence number** so clients notice missed messages and resync ([WhatsApp](08-whatsapp-detailed.md)).
- **Worker heartbeats** extend SQS visibility; a crash stops them and the job reappears ([Task Scheduler](10-task-scheduler-detailed.md)).
- **Liveness by last-seen**: drivers silent ~30 s are removed ([Uber](19-uber-detailed.md)); agents heartbeat to the logging platform ([Logging System](12-logger-system-detailed.md)).
- **Gossip + majority vote** for node failure ([Distributed Cache](09-distributed-cache-detailed.md)).
- Store only state changes, not every heartbeat ("last seen" = last disconnect, with a conditional write).

### 4.33 ID generation <a id="p-ids"></a>

- **Counter + base62** (Redis `INCR`, batches via `INCRBY 1000`, per-region ranges): unique, short, no collisions, but predictable (scramble with a secret XOR) ([URL Shortener](20-url-shortener-detailed.md)).
- **Hash + truncate** (SHA-256 → base62 → 8 chars): needs UNIQUE + retry with salt; HMAC to avoid guessability.
- **UUIDs**: no coordination, but long (~22 chars base62) and not sortable (UUIDv7 is time-ordered *(extra)*).
- **Snowflake-style** (timestamp + machine + sequence) *(extra)*: sortable, no central counter.
- **Client-generated IDs** for idempotency (message ID, op ID).
- **Server-assigned sequence numbers** for ordering (`seq` per document, per-user sequence in WhatsApp). Don't chase global ordering; sort by server time where users don't care ([WhatsApp](08-whatsapp-detailed.md)).

---

## 5. Cross-cutting concerns <a id="s5-cross-cutting"></a>

These apply to every design. Most topic docs put them "out of scope" for time, but Staff+ candidates are expected to raise them briefly and unprompted.

### 5.1 Reliability and failure modes <a id="c-reliability"></a>

Ask "what if this box dies?" for every box. The common answers:

| Failure | Answer in the topics |
|---|---|
| App server crashes | Stateless + LB; in-flight work lives in a queue, not memory |
| Worker crashes mid-job | Visibility timeout / uncommitted offset → redelivery; idempotent work |
| Cache node dies | Replica promoted; DB is still the truth; rebuild (leaderboard from submissions, driver locations refill in ~5 s) |
| Redis lock lost | Conditional DB write prevents double booking |
| WebSocket server dies | Clients reconnect with jitter and sync from the durable inbox/log |
| Search index down | Degrade to the primary store; queue index updates for later |
| Stream processor dies | Replay from Kafka/Kinesis retention or checkpoints |
| Provider down or slow | Circuit breaker, fallback provider, retry topic, backlog in Kafka |
| Webhook lost | Reconciliation / polling for stuck payments |
| Rate-limit store down | Choose **fail open** vs **fail closed** deliberately |
| Region down | See [multi-region](#c-multi-region) |

Principles: **no single points of failure**; **durable before acknowledged**; **retries + idempotency**; **timeouts everywhere**; **bulkheads** (separate pools/topics per priority or tenant); **blast-radius limits** (cells, shuffle sharding); **graceful degradation**.

### 5.2 Observability <a id="c-observability"></a>

- **Metrics** (rates, errors, latency percentiles, saturation; queue lag, cache hit rate, DLQ depth), **logs** (structured, with `trace_id`) and **traces** (follow one request across services; `logs_by_traceid` in [Logging System](12-logger-system-detailed.md)).
- **SLIs/SLOs/error budgets** *(extra)*: define the indicator (p99 redirect latency, % of jobs started within 2 s), the objective (99.9%), and spend the remaining budget on releases; freeze risky changes when it's gone.
- **Alerts on symptoms**, with windows, cooldowns, grouping and escalation, not one page per error ([Logging System](12-logger-system-detailed.md)).
- **Business-level monitors**: reconciliation mismatches, oversell count, duplicate charges, cross-tenant access tests.
- Tools named: Datadog, New Relic ([Web Crawler](02-web-crawler-detailed.md)); OpenTelemetry/FluentBit agents ([Logging System](12-logger-system-detailed.md)).

### 5.3 Security <a id="c-security"></a>

- **AuthN** at the gateway (JWT, API keys, OAuth/OIDC, SSO); **AuthZ** in services (ownership checks, roles, SharedFiles as the access list).
- **Never trust the client** ([4.31](#p-trust)).
- **Tenant isolation** with defence in depth ([4.24](#p-multitenancy)); audited break-glass access for support.
- **Sandboxing untrusted code**: container per language, read-only FS, CPU/memory caps, timeout, no network (VPC), seccomp; VMs (or microVMs like Firecracker *(extra)*) for stronger isolation ([Online Judge](01-online-judge-detailed.md)).
- **Encryption**: TLS in transit, at rest in S3/DBs, per-tenant keys for crypto-shredding; end-to-end encryption where the server only forwards ciphertext ([WhatsApp](08-whatsapp-detailed.md)).
- **Signed URLs/cookies** with short expiry; HMAC-signed tokens and webhooks; signature verification on every webhook.
- **Abuse controls**: rate limits, CAPTCHA, blocklists, DDoS protection (Cloudflare, AWS Shield), non-guessable IDs, passwords hashed with bcrypt ([Netflix](05-netflix-detailed.md)), DRM for premium video.

### 5.4 Multi-region and disaster recovery <a id="c-multi-region"></a>

- **RPO** (how much data can we lose) and **RTO** (how long can we be down) drive the design *(definitions extra)*.
- **Active-passive**: a standby region with async replication (RPO > 0) except data that must not be lost (orders, inventory, payments replicated synchronously in [E-commerce](06-ecommerce-amazon-detailed.md)); DNS failover ([Netflix](05-netflix-detailed.md)).
- **Active-active**: users served by the nearest region; needs conflict handling or partitioning by home region (tenant `region` in the catalog, [Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md); rides by region, [Uber](19-uber-detailed.md)).
- **Per-region coordination tricks**: per-region counter ranges ([URL Shortener](20-url-shortener-detailed.md)); per-region rate-limit stores with eventual cross-region sync ([Rate Limiter](18-rate-limiter-detailed.md)).
- **Cells / cell-based architecture**: independent copies of the stack each serving a subset of users or tenants, limiting blast radius ([WhatsApp](08-whatsapp-detailed.md), [Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md)).
- **Data residency**: EU tenants in EU cells. CDNs keep serving cached content during origin outages.
- **Backups and restores**, including restoring one tenant from a pooled backup.

### 5.5 Cost <a id="c-cost"></a>

Cost is a Staff+ signal in several docs. The levers that appear:

- **Right-size the architecture**: don't build microservices and WebSockets for a small system ([Online Judge](01-online-judge-detailed.md)); don't shard 500 GB.
- **Tiered storage**: hot/warm/cold cuts log cost ~90% ([Logging System](12-logger-system-detailed.md)); S3 storage classes for old titles ([Netflix](05-netflix-detailed.md)).
- **Pool vs silo** maths ($2.5M/month for silo-everyone, [Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md)).
- **Don't put firehoses in expensive stores** (Uber locations in DynamoDB > $200k/day).
- **CDN hit rate**, better codecs, 4K only for popular titles, **spot instances** for transcoding.
- **Serverless vs containers**: Lambda is easy for spiky load but expensive at steady load and has cold starts and a 15-minute cap ([Task Scheduler](10-task-scheduler-detailed.md)).
- **Client-side reduction**: batching, sampling, adaptive pings, compression.
- **Autoscale on queue depth** instead of provisioning for peak.

### 5.6 Data lifecycle and retention <a id="c-lifecycle"></a>

- **TTL everything temporary**: holds, OTPs, idempotency records (~24 h), buckets, inbox rows (30 days), media (30 days), executions.
- **Partition by time** so deleting old data is dropping a partition (monthly notifications kept 6 months; orders by month).
- **Hot/warm/cold tiers** with a router that sends each query to the right tier ([Logging System](12-logger-system-detailed.md)).
- **Compaction** of logs into snapshots ([Google Docs](07-google-docs-detailed.md)).
- **Tombstones** so deletes sync to devices, then clean up ([Dropbox](11-dropbox-detailed.md)).
- **Privacy**: don't keep data longer than needed ([WhatsApp](08-whatsapp-detailed.md)); per-tenant retention and deletion; compliance needs (retention vs "delete after N days" breaking compliance in logs).
- **Archival** to S3 in columnar formats (Parquet) for cheap later analysis.

### 5.7 Schema and API evolution <a id="c-evolution"></a>

- **Expand and contract**: add new columns/fields, deploy code that handles both N and N-1, backfill, then remove the old ([Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md)).
- **Versioned events and payloads**: `schema_version` + a schema registry, one parser per version ([Logging System](12-logger-system-detailed.md)).
- **Immutable versioned artefacts**: templates ([Notification System](16-notification-system-detailed.md)).
- **API versioning** (`/v1/...`) and backwards-compatible changes; add fields, don't rename *(extra)*.
- **New dimensions** flow end to end (event → stream grouping key → OLAP column) ([Ad Click Aggregator](03-ad-click-aggregator-detailed.md)).
- **Migrations in waves** across many databases, with automatic stop on errors.

### 5.8 Testing and rollout <a id="c-rollout"></a>

- **Canary / waves**: internal → canary cell → pool cells → silos ([Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md)).
- **Shadow mode** for new rules, then a small share of traffic ([Rate Limiter](18-rate-limiter-detailed.md)).
- **Feature flags** per tenant or plan, layered (platform defaults → plan → tenant overrides) ([Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md)).
- **Remote config** for clients (agent sampling, [Logging System](12-logger-system-detailed.md)).
- **Automated isolation tests** (cross-tenant access), load tests before launches, **pre-warming** caches and CDNs ([Netflix](05-netflix-detailed.md), [E-commerce](06-ecommerce-amazon-detailed.md)).
- **Chaos/game days** and runbooks *(extra)*.

---

## 6. Topic-to-fundamentals map <a id="s6-topic-map"></a>

| # | Topic | Key challenge | Main fundamentals used | Link |
|---|---|---|---|---|
| 1 | Online Judge | Run untrusted code safely and fast; live leaderboard | Sandboxed containers, SQS + workers, polling, Redis sorted set, language harness, keep it simple | [online-judge](01-online-judge-detailed.md) |
| 2 | Web Crawler | 10B pages in 5 days, politely, without losing progress | Pipeline stages, SQS visibility timeout + DLQ, per-domain rate limit + lock, DNS cache, content hash/Bloom, depth limit, S3 for payloads | [web-crawler](02-web-crawler-detailed.md) |
| 3 | Ad Click Aggregator | 10k clicks/s, accurate, no duplicates, sub-second queries | Signed impression IDs, dedup cache, Kinesis + Flink windows, OLAP + roll-ups, hot-shard suffix, Lambda architecture + reconciliation | [ad-click-aggregator](03-ad-click-aggregator-detailed.md) |
| 4 | Proximity Search | "Near me" with text and filters at 20k QPS | Geohash/quadtree/PostGIS/ES/Redis geo, candidates + exact distance, CDC to ES, cache keys by cell, geo sharding | [proximity-search](04-proximity-search-detailed.md) |
| 5 | Netflix | 10 Tbps delivery, smooth playback, correct payments | Transcoding pipeline, ABR (HLS/DASH), multi-tier CDN, CDC search, payment webhook + idempotency, write-behind progress | [netflix](05-netflix-detailed.md) |
| 6 | E-commerce (Amazon) | Never oversell, charge once, 100k searches/s | Reserve then deduct, Redis lock + `FOR UPDATE`, CDC search, idempotent webhook, Kafka events, flash-sale waiting room, polyglot persistence | [ecommerce-amazon](06-ecommerce-amazon-detailed.md) |
| 7 | Google Docs | Concurrent edits converge in < 200 ms | OT vs CRDT, WebSockets, consistent hashing + leases, op log + snapshot + compaction, ack after save | [google-docs](07-google-docs-detailed.md) |
| 8 | WhatsApp | Guaranteed delivery to billions, real time | WebSockets + L4 LB, save-then-deliver inbox, client acks, Redis Pub/Sub routing, heartbeats + sequence numbers, pre-signed media | [whatsapp](08-whatsapp-detailed.md) |
| 9 | Distributed Cache | 1 TB, 100k rps, < 10 ms, HA | Hash map + DLL LRU, lazy + active TTL, consistent hashing/hash slots, async replication + failover, client routing, hot keys | [distributed-cache](09-distributed-cache-detailed.md) |
| 10 | Task Scheduler | Run 10k jobs/s within 2 s, at least once | Jobs vs executions, time-bucketed keys, Watcher + SQS delays, visibility timeout + heartbeat, idempotent tasks, backoff | [task-scheduler](10-task-scheduler-detailed.md) |
| 11 | Dropbox | 50 GB files, sync across devices | Pre-signed URLs, client chunking + multipart, ETag verification, fingerprints, delta sync (CDC chunking), CDN downloads, push + poll sync | [dropbox](11-dropbox-detailed.md) |
| 12 | Logging System | 1M logs/s, never lose, searchable in 5 s, cheap | Kafka first + 202, Flink (dedup, watermarks, DLQ), Cassandra table-per-query, ES with ILM, hot/warm/cold tiers, live tail, windowed alerts, smart agents | [logger-system](12-logger-system-detailed.md) |
| 13 | BookMyShow | No double booking under a 10M-user rush | Redis TTL holds + OCC in DB, sorted set by expiry, idempotent webhook, CDC search, caching, virtual waiting queue | [bookmyshow](13-bookmyshow-detailed.md) |
| 14 | Multi-Tenant SaaS | Isolation, fairness and cost for 100k tenants | Silo/pool/bridge tiers, tenant from JWT, RLS, tenant catalog routing, per-tenant limits, cells/shuffle sharding, waves, metering | [multi-tenant-saas](14-multi-tenant-saas-detailed.md) |
| 15 | News Feed | Feeds for 2B users, celebrities | Fan-out on write/read/hybrid, queue + workers, precomputed feed of IDs, replicated post cache, cursor pagination | [news-feed](15-news-feed-detailed.md) |
| 16 | Notification System | 1M+/min, at least once, OTPs fast, provider limits | Transactional outbox + CDC, priority topics, idempotent consumers, shared token bucket, circuit breaker, retry topics + DLQ, preference cache via events | [notification-system](16-notification-system-detailed.md) |
| 17 | Order Management | No oversell, no double charge, flash sales | Idempotency records, conditional decrement + TTL reservations, orchestrated saga, outbox, CQRS read model, Redis stock gate, reconciliation | [order-management-system](17-order-management-system-detailed.md) |
| 18 | Rate Limiter | 1M checks/s, < 10 ms, globally correct | Token bucket and other algorithms, gateway placement, Redis Cluster + Lua, fail open/closed, ZooKeeper rule push, hot keys | [rate-limiter](18-rate-limiter-detailed.md) |
| 19 | Uber | 2M location writes/s, one ride per driver | Redis geo + last-seen set, adaptive pings, Redis TTL lock + conditional update, Kafka by region, durable workflows, geo sharding | [uber](19-uber-detailed.md) |
| 20 | URL Shortener | 600k redirects/s, unique short codes | Counter + base62 (batched, per region), 302 vs 301, PK index, cache-aside, CDN/edge, read/write split | [url-shortener](20-url-shortener-detailed.md) |
| 21 | YouTube | Huge uploads, smooth streaming worldwide | Pre-signed multipart upload + resume, segment-then-transcode DAG, manifests + ABR, CDN, Cassandra by videoId + cache | [youtube](21-youtube-detailed.md) |

**Patterns that recur most** (rough count of topics): Redis in some form (19), "never trust the client" (21), queues/logs (17), CDN/blob storage (12), idempotency/dedup (12), CDC/outbox (8), distributed locks with TTL (6), consistent hashing (6), Elasticsearch (5), geospatial (2), OT/CRDT (1).

---

## 7. Expectations by level <a id="s7-levels"></a>

The topic docs describe **Mid-level (E4)**, **Senior (E5)** and **Staff+ (E6+)**. They give a consistent breadth/depth rule: **Mid ≈ 80% breadth / 20% depth, Senior ≈ 60/40, Staff+ ≈ 40/60**. Principal (E7+/E8) isn't covered in the docs; that section is mostly *(extra)*, drawn from common industry expectations.

The single biggest shift across levels: **who drives**. Mid-level candidates can be led through the deep dives. Seniors drive and raise the main problems themselves. Staff+ candidates run the conversation so the interviewer "only needs to focus the discussion, not steer it", and a great sign is "the interviewer learns something new".

### 7.1 Senior (E5) <a id="s7-senior"></a>

**What the docs expect.**
- **Move quickly** through requirements, API and high-level design (≈ 15–20 min) to leave time for depth.
- Go deep on **at least two** deep dives, picked from the non-functional requirements. Examples: location search + driver locking ([Uber](19-uber-detailed.md)); OT with an example vs CRDT + consistent hashing ([Google Docs](07-google-docs-detailed.md)); outbox + idempotency + priority topics ([Notification System](16-notification-system-detailed.md)); reservations + sagas + why not 2PC ([Order Management](17-order-management-system-detailed.md)).
- **Raise the obvious problems yourself**: hot keys, dual writes, Redis availability, celebrity fan-out.
- Know the standard toolkit **without being led**: consistent hashing, Redis Cluster, connection pooling, atomic checks (Lua/transactions), sharding, replication, CDC.
- **Articulate trade-offs** in terms of scale, latency, consistency, cost and maintainability, and justify choices (hash vs counter, per-user vs per-chat channels, container vs VM vs serverless, async vs sync replication).
- **Break out of box-drawing**: explain how something actually works (how test cases run in any language; how the player switches bitrate; the exact Lua check).

**Signals of a strong Senior.**
- Requirements are specific and quantified; the API is clean and safe (identity from token, idempotency).
- Estimation is used to make a decision ("memory is the bottleneck", "fits on one DB").
- Bad → good → great reasoning, not a memorised final answer.
- Knows when something is overkill and says so.

**Senior red flags.** Getting lost in one scaling problem before the design works; needing the interviewer to point out hot keys or dual writes; textbook answers with no trade-offs; over-engineering a small system; vague "add a cache" without keys, TTLs or invalidation.

### 7.2 Staff (E6) <a id="s7-staff"></a>

**What the docs expect.**
- Deep on **three or more** areas, often **two or three levels deep on failure modes**.
- **Spot problems before being asked**: dual writes, late webhooks after expiry, Redis/DB drift, duplicate-enqueue races, hot partitions, launch-day cache misses, alert fatigue, split brain.
- **Operations as routine topics**: observability, reconciliation, exceptions queues, migrations in waves, canaries, rollouts, runbooks, multi-region, graceful degradation ([Rate Limiter](18-rate-limiter-detailed.md), [Logging System](12-logger-system-detailed.md), [Order Management](17-order-management-system-detailed.md)).
- **Cost and business** links: "tiers exist because silos cost money, and isolation guarantees are part of the sales contract" ([Multi-Tenant SaaS](14-multi-tenant-saas-detailed.md)); cost per tier; codec and CDN levers.
- **Simplicity as a skill**: land a simple design with a clear path to scale; resist over-engineering ([Online Judge](01-online-judge-detailed.md)).
- **Real-world experience**: bring war stories and production detail (Redis/Memcached in production, Temporal for timeouts, cells).
- Can **steer into a topic of their choice** and discuss as a peer ([YouTube](21-youtube-detailed.md), [Dropbox](11-dropbox-detailed.md)).

**Industry expectations** *(extra)*.
- Handles **ambiguity**: reframes the problem, asks the question that changes the design ("static or moving points?", "is this a cache or a system of record?").
- Thinks in **evolution**: v1 for today's scale, what changes at 10x, which decisions are one-way doors.
- **Build vs buy**: managed Kafka/Kinesis, SQS, Temporal, Stripe, Elasticsearch service; when to own a CDN (Netflix Open Connect) and when not.
- **Multi-team boundaries**: where service and data ownership lines go, which APIs/contracts between teams, platform vs product responsibilities.

**Staff red flags.** Needs steering; deep on one area but blind to operations; no cost reasoning; picks fashionable tech without a reason; can't say how it fails or how to roll it out safely; misses the business constraint behind a requirement.

### 7.3 Principal (E7+) <a id="s7-principal"></a> *(extra)*

The topic docs stop at Staff+. Principal-level system design interviews (where they happen) usually keep the same format but raise the bar on **scope, judgement and influence**:

- **Scope**: reason across a whole product area or platform, not just one service. Treat the question as a portfolio of systems (e.g. Uber's location platform + dispatch + pricing + payments) and decide where the boundaries and shared platforms should be.
- **Strategy and long-term evolution**: a multi-year roadmap with migration paths, from today's architecture to the target, without big-bang rewrites. Identify irreversible decisions (data models, partition keys, tenancy model, public API contracts) and spend time there.
- **Org and multi-team influence**: who owns what; how many teams can work independently; Conway's law; platform vs product split; standards (idempotency, outbox, observability) that every team should adopt.
- **Risk and economics**: cost models per unit (per order, per GB, per tenant), capacity planning, vendor risk and lock-in, build vs buy with total cost of ownership, compliance and data-residency strategy.
- **Reliability at fleet scale**: cell architecture, blast-radius design, regional isolation, SLO policy across services, incident learning.
- **Judgement under ambiguity**: comfortable saying "it depends" and then *deciding*, with explicit criteria and fallbacks.
- **Teaching signal**: explains trade-offs so clearly the interviewer could reuse the reasoning; challenges requirements constructively ("can the product cap follows?").

**Principal red flags.** Staying at component level; no view of migration or ownership; ignoring cost and organisational impact; architecture astronautics (abstract platforms with no concrete first step); dismissing simpler options.

### 7.4 Comparison across levels <a id="s7-table"></a>

| Dimension | Senior (E5) | Staff (E6) | Principal (E7+) *(extra)* |
|---|---|---|---|
| Breadth / depth | ~60 / 40 | ~40 / 60 | Depth where it matters + system-of-systems breadth |
| Deep dives | ≥ 2, done well | ≥ 3, 2–3 levels into failure modes | Picks the few decisions that define the system for years |
| Who drives | Candidate drives; interviewer may steer | Candidate drives; interviewer only focuses | Candidate frames the problem and the agenda |
| Problem spotting | Raises the main ones | Raises subtle ones before asked (races, drift, late events) | Raises organisational, economic and evolution risks too |
| Trade-offs | Clear, per component | Tied to cost, operations and business | Tied to strategy, org design and multi-year cost |
| Operability | Mentions monitoring and retries | Observability, rollouts, reconciliation, DR as routine | SLO policy, cell strategy, incident learning across teams |
| Cost | Aware | Quantifies the main levers | Unit economics, TCO, build vs buy |
| Ambiguity | Clarifies requirements | Reframes and asks design-changing questions | Shapes requirements and challenges the product |
| Evolution | Path to scale | v1 → 10x plan, one-way doors | Multi-year roadmap and migrations |
| Build vs buy | Uses managed services sensibly | Justifies each with trade-offs | Vendor strategy and lock-in risk |
| Influence | Own design | Cross-team contracts and patterns | Org-wide standards and platform boundaries |

---

## 8. Common red flags & anti-patterns <a id="s8-red-flags"></a>

Collected from the red-flag lists of all 21 topics, grouped.

**Process**
- Drawing boxes before requirements; vague non-functional requirements ("scalable").
- Getting lost in one scaling problem before the basic design works.
- Over-engineering a small system (microservices + WebSockets for an online judge); sharding a 500 GB dataset.
- "Bigger machine" as the scaling plan.
- Final answers with no trade-offs or alternatives.

**Trust and security**
- `userId`, `tenantId`, prices, totals or timestamps from the request body.
- Trusting the payment redirect or the client's "chunk uploaded".
- Running user code on the API server; default containers called a sandbox.
- Cache keys, paths or indexes without the tenant; only developer discipline for `WHERE tenant_id`.

**Data and storage**
- `LIKE '%term%'` as search; a B-tree on lat/lng as a "spatial index"; Haversine on every row.
- Cassandra queries without the partition key; partitions that grow forever.
- Writing a firehose (location pings, heartbeats, "last seen", per-request usage counters) straight into the main DB.
- Storing big files in the DB or passing them through app servers; payloads on queues.
- Rewriting a whole blob/document per change; sending whole documents.
- Keeping everything hot forever; no TTLs.

**Consistency and concurrency**
- Check-then-write on stock or seats; long-held DB locks while a user pays.
- Locks or timers in one server's memory; locks with no expiry; relying on the Redis lock alone without a conditional DB write.
- Eventual consistency for money or inventory; strong consistency everywhere "to be safe".
- 2PC across services and third parties.
- Read-then-write in Redis without atomicity.

**Messaging and reliability**
- Dual writes (DB then Kafka, DB then Elasticsearch).
- No idempotency; promising exactly-once.
- Delivering or acking before saving.
- Retrying immediately in a loop, retrying permanent failures, no DLQ, no jitter.
- One queue for OTPs and marketing; a Kafka topic per user.
- No buffer between a spike and a slow store.

**Scaling**
- `hash % N` routing; round-robin for stateful connections.
- No answer for hot keys; thinking replicas fix write-hot keys; fan-out on write for celebrities.
- Counters in each server's memory (rate limits, ID counters).
- Page numbers instead of cursors at scale.
- Polling-only or push-only sync; relying on TCP keepalive.

**Operations**
- No plan for "what if Redis/ES/the provider is down?".
- Migrating every tenant at once; no rollout or rollback plan.
- Alerting on every error; no reconciliation.

---

## 9. One-page cheat sheet <a id="s9-cheat-sheet"></a>

**Framework**
- Requirements (3–5 functional, measurable non-functional) → entities → API → high-level design per requirement → deep dives from the non-functional list. ~5 / 2 / 5 / 10–15 / 10–15 min.
- Data-processing questions: interface + data flow instead of a user API.
- Build naive first, name its flaws, fix them in deep dives with bad → good → great.

**Numbers**
- 1 day ≈ 10^5 s; 1M/day ≈ 12/s. Memory ~100 ns, SSD ~0.1 ms, HDD ~10 ms, cross-ocean ~100+ ms.
- Redis ~100k ops/s/node; Kinesis shard 1 MB/s or 1k rec/s; 1–2M WebSockets/host; SQS delay ≤ 15 min; API Gateway 10 MB.
- Always end an estimate with the conclusion (read-heavy, write-heavy, memory-bound, I/O-bound, fits on one box).

**Defaults**
- Postgres if unsure; DynamoDB/Cassandra for huge writes with known keys; S3 for bytes; Redis for hot data, locks, counters, leaderboards, geo; Elasticsearch for text; OLAP for dashboards; SQS for jobs; Kafka for event streams; Flink for stateful streaming; Temporal for multi-step waits; ZooKeeper/etcd for config and leadership.
- Stateless services behind an LB and API gateway; identity from the token.

**Reads**
- Cache-aside + TTL + event invalidation; CDN for static and big bytes; read replicas; precompute (feeds, aggregates, read models); normalise cache keys; plan for hot keys (copies, local cache, replicated cache).

**Writes**
- Buffer with a durable queue/log and return early (202); batch; shard by the access key; keep firehoses out of the main DB; split hot write keys.

**Correctness**
- Strong consistency only where needed (money, stock, seats, assignments); eventual elsewhere.
- Conditional updates / OCC as the source of truth; Redis TTL locks only coordinate.
- Reserve with a TTL, deduct after payment; webhook is the truth; reconcile daily.
- At-least-once + idempotency = effectively once. Idempotency keys, unique constraints, dedupe by event ID.
- Outbox + CDC instead of dual writes. Sagas with compensations instead of 2PC.

**Real time**
- Polling if good enough; SSE for one-way; WebSocket for two-way; heartbeats; reconnect with last `seq`; save before ack; push for speed, poll for safety.

**Scale-out**
- Consistent hashing / hash slots, not `% N`; virtual nodes; client-side routing; geo or tenant sharding with a catalog; scatter-gather near borders; cells for blast radius.

**Reliability**
- Retries with exponential backoff + jitter + DLQ; never retry permanent errors; visibility timeouts and heartbeats for silent failures; circuit breakers and fallbacks; fail open vs closed on purpose; graceful degradation.

**Big files and media**
- Pre-signed URLs; client-side chunking + multipart + ETag verification; fingerprints; content-defined chunking for delta sync; segment → transcode DAG → manifests → ABR via CDN.

**Special patterns**
- Geo: spatial index for candidates + exact distance; geohash cell + 8 neighbours; Redis geo for moving points.
- Feeds: fan-out on write, pull for celebrities.
- Editing: OT with one server per doc, or CRDT for offline/P2P; op log + compaction.
- Scheduling: time buckets + delayed queue + idempotent workers.
- Rate limiting: token bucket in Redis via Lua at the gateway, 429 + headers.
- Multi-tenancy: pool + silo by tier, RLS, tenant catalog, per-tenant limits, waves.
- Flash sales: waiting room + Redis stock gate + DB truth.

**Level signals**
- Senior: fast HLD, ≥ 2 deep dives, raises main issues, clear trade-offs.
- Staff: ≥ 3 deep dives, failure modes 2–3 levels deep, operations, cost, drives everything, simple designs.
- Principal *(extra)*: system-of-systems scope, multi-year evolution, org boundaries, unit economics, build vs buy strategy.

[Back to index](#index)

