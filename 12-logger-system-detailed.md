# Design a Distributed Logging System

> Based on the [Interview With Bunny breakdown (System Design 16)](https://www.interviewwithbunny.com/systemdesign/16) and the [video walkthrough](https://www.youtube.com/watch?v=cqs5t7zqzCk). Short version: [12-logger-system-recap.md](12-logger-system-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.
>
> The source walks through the design as numbered build steps. Framing each deep dive as a bad, good and great option is our own way of presenting it, but the "great" answers are the source's.

**Difficulty:** Hard *(our estimate)*

---

## Understanding the Problem

**What is a distributed logging system?** It's one place where every server, container and service in a company sends its logs. Engineers then search those logs, watch them live and get alerted when something looks wrong. Think Splunk, OpenObserve, the ELK stack, Datadog or Grafana Loki.

Logs reach us in three ways, and one group of people reads them:

- **Agents** such as FluentBit, an OpenTelemetry (OTEL) collector or our own custom agent. They run next to an app, read its log files or stdout and forward them.
- **Microservices** that call our ingestion API directly.
- **File uploads and batches** from offline or legacy systems that can't stream.
- **Users** (engineers, on-call, support) who open a dashboard to search and watch logs.

### Functional Requirements

This is an infrastructure problem, so some requirements read as "The system should..." rather than "Users should be able to...". That's fine. Keep the list short and park the rest.

**Core requirements**

1. Clients should be able to send logs from many sources: agents, direct API calls from services, and file uploads.
2. The system should support both **real-time streaming** and **batch** ingestion.
3. The system should **validate, parse and normalize** logs into one standard structure.
4. Users should be able to **search** logs in a dashboard in near real time (a log is searchable within about 5 seconds), using free text, regex, filters and a time range.

**Stretch goals (covered in the deep dives)**

The source's cheat sheet also lists two more features. They're important, but they build on top of the four above, so we'll handle them once the core works:

- **Live tail**: watch matching logs stream in as they happen.
- **Alerts**: notify someone when logs match a pattern or cross a threshold.

**Below the line (out of scope)** *(extra)*

- Metrics and full distributed tracing. We'll only keep a `trace_id` on each log so logs can be lined up across services.
- Billing and usage reports per team.
- Machine-learning anomaly detection. Simple pattern and threshold alerts are enough.
- Fine-grained permissions beyond "each client sees its own logs".

*(extra)* Good clarifying questions to ask up front:

- Who sends logs: only our own services, or customers too? Assume both, so we need onboarding and tokens.
- How fresh must search results be? Within a few seconds.
- How long do we keep logs? Fast search for a couple of weeks, cheap storage after that, and some teams want to keep them forever.

### Non-Functional Requirements

**Core requirements**

1. The system should handle **high write throughput**: 100K to 1M logs per second from thousands of sources, adding up to petabytes a year.
2. The system should be **low latency**: a log shows up in search within about **5 seconds**, and searching recent logs (the last 14 days) takes **under 200 ms**.
3. The system should be **highly available for ingestion** (99.9%). Availability matters more than consistency here, so eventual consistency is fine.
4. The system should be **durable**: once we accept a log, we don't lose it.
5. The system should keep logs **cheaply over time**: hot for 14 days, warm until 45 days, and cold (in S3) for as long as needed.

**Below the line (out of scope)** *(extra)*

- Running active-active across several regions.
- Encryption details, key management and network security.
- CI/CD and zero-downtime upgrades.
- Monitoring the logging system itself.

Why is eventual consistency fine? Logs aren't payments. Nobody is hurt if a log line shows up in the search index one second after it lands in the database. Users care that logs arrive within a few seconds, not that every copy agrees at the same instant. Saying this out loud is an easy win.

### Back-of-the-envelope numbers

The source gives these numbers:

- Ingestion of **100K to 1M logs per second** at peak, and **10K to 100K per second** on average.
- Compression with Snappy gets about **3 to 1**.
- Keeping **1 TB a day** fully on fast storage costs around **$3,000 a month**. Tiering it brings that to around **$300 a month**.

*(extra)* A quick sanity check, assuming about 500 bytes per log line:

- 100K logs per second is about **50 MB per second**, or roughly **4 TB a day** of raw logs.
- At the 1M peak, that's about **40 TB a day**.
- After 3 to 1 compression, the average day is still well over 1 TB.

So the system is really two problems. One is a firehose of writes that must never drop data. The other is finding a few lines in a huge haystack, fast. Storage cost over months is the third thing that quietly shapes the design.

---

## The Set Up

### Planning the Approach

We'll build the design one functional requirement at a time, starting with getting logs in and ending with getting them out. Then we'll use the non-functional requirements (throughput, latency, durability, cost) to choose the deep dives.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10â€“15 min |
| Deep dives | ~10â€“15 min |

### Core Entities

1. **LogEvent**: one log line. Timestamp, message, severity level and metadata such as service name, host and `trace_id`.
2. **IngestionJob**: tracks a batch or file upload so the sender can ask "is it done yet?".
3. **Source / Agent**: something that produces logs, like a server, an app or a container. Each one has a unique ID.
4. **Client / User**: a team or organisation. It owns a namespace of logs and controls who can see them.
5. **AlertRule**: a pattern or threshold that should notify someone, like "more than 100 ERRORs in 5 minutes".
6. **SearchQuery**: what a user asks for: text, filters, a time range and a page.

#### Data model

The source stores clients and alert rules in PostgreSQL. They're small, relational and change rarely.

```text
clients      (client_id UUID PK, client_name UNIQUE, token, token_ttl,
              env: production | staging | dev,
              pref JSONB,        -- retention days, sampling rate
              metadata JSONB, created_at)

alert_rules  (alert_id UUID PK, client_id FK, rule_name,
              condition JSONB,   -- e.g. level = ERROR, count 100, window 5m
              notification_channels JSONB,  -- email, slack, pagerduty
              is_active, cooldown_period, last_triggered)
```

Each log, after we clean it up, looks roughly like this:

```text
log_event    (log_id, timestamp, log_level, message, service_name,
              host, env, namespace, pod_name, trace_id, metadata)
```

The log tables themselves live in Cassandra and Elasticsearch. We'll design them in the deep dives.

### API

There are four groups of endpoints, one per way of talking to the system.

**Agent ingestion.** Agents register once, pull their config, send heartbeats and push logs.

```text
POST /agents/register              -> { clientId, token }
PUT  /agents/{agentId}             -> Agent
GET  /agents/{agentId}/config      -> AgentConfig (sampling rate, filters, buffer size)
POST /agents/{agentId}/heartbeat   -> Success/Error
POST /agents/{agentId}/logs        -> 202 Accepted
```

**API ingestion.** For services that send logs directly.

```text
POST /logs/ingest                  -> 202 Accepted
Body: { timestamp, level, message, metadata }

POST /logs/batch                   -> 202 Accepted + requestId
Body: [ up to 10K logs ]

GET  /logs/status/{requestId}      -> IngestionJob
```

**File ingestion.** For offline or legacy systems.

```text
POST /files/upload                 -> 202 Accepted + fileId
GET  /files/{fileId}/status        -> IngestionJob
```

**Search.** For the dashboard.

```text
POST /logs/search                  -> { logs[], total, page, size }
Body: { query, timeRange, filters, page, size }

GET  /logs/{logId}                 -> LogEvent
GET  /logs/tail                    -> live tail (SSE)
WS   /logs/tail/ws                 -> live tail (WebSocket)
```

The source also has `POST /alerts/create` and `GET /alerts/{alertId}` for alert rules.

A few things worth pointing out:

- Ingestion returns **202 Accepted**, not 200. It means "we've safely got it, processing comes later". We don't make the sender wait while we index.
- Search is a `POST` because the query (text, regex, filters, time range) is too rich for a clean URL.

> **Don't trust the client.** The `clientId` comes from the token in the `Authorization` header, not from the body. The server adds `ingestion_time`. The log's own `timestamp` is kept, because it says when the event happened, but we normalise it and treat it as a hint, not a fact.

---

## High-Level Design

We'll build this up one requirement at a time.

### 1) Clients can send logs from many sources

Before anyone can send logs, they need an identity. So the first piece is onboarding. The second is a service that takes logs in and stores them.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CL["Clients<br/>- Agents (FluentBit/OTEL)<br/>- Microservices<br/>- File uploads"]
    GW["LB & API Gateway<br/>- Authentication & Authorisation<br/>- Rate limiting<br/>- Routing"]
    COS["Client onBoarding Svc<br/>- Registers clients<br/>- Issues tokens"]
    CDB[("Client DB<br/>- clientId<br/>- clientName<br/>- token<br/>- tokenTTL")]
    IS["Ingestion Svc<br/>- Accepts logs"]
    LDB[("Log DB<br/>- Stores log events")]
    CL --> GW
    GW -->|"register()"| COS
    COS --> CDB
    GW -->|"ingest()"| IS
    IS --> LDB
```

The components:

1. **Clients**: anything that produces logs.
2. **LB & API Gateway**: the single front door. It load-balances, checks tokens, rate-limits and routes.
3. **Client onBoarding Svc**: registers a new client and hands back a `clientId` and a token.
4. **Client DB**: PostgreSQL table of clients, tokens and preferences.
5. **Ingestion Svc**: takes log events in and writes them to the Log DB.
6. **Log DB**: where log events are stored. For now, any database.

How it works:

1. A team calls `POST /agents/register` with its name, email and metadata.
2. The Client onBoarding Svc validates the input, creates a row in the Client DB and returns `{ clientId, token }`.
3. From then on, every log request carries `Authorization: Bearer <token>`.
4. The gateway checks the token and the rate limit, then forwards the logs to the Ingestion Svc.
5. The Ingestion Svc writes them to the Log DB.

### 2) Ingestion supports real-time streaming and batch

Agents and file uploads behave very differently. Agents send small batches every few seconds, all day long. A file upload might be one huge request once a night. So we split the Ingestion Svc into two.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    AG["Agent Forwarder<br/>(FluentBit/OTEL/<br/>our custom agent)"]
    FU["FileUpload/Batch<br/>(Offline ingest)"]
    GW["LB & API Gateway<br/>- Authentication & Authorisation<br/>- Rate limiting<br/>- Routing"]
    COS["Client onBoarding Svc"]
    CDB[("Client DB")]
    ABS["Agent Based Svc<br/>- Agent protocol<br/>- Config & heartbeat<br/>- Small, frequent batches"]
    FIS["File Ingestion Svc<br/>- Direct API calls<br/>- Large batches & files<br/>- Tracks IngestionJob"]
    LDB[("Log DB")]
    AG --> GW
    FU --> GW
    GW --> COS
    COS --> CDB
    GW -->|"agent logs"| ABS
    GW -->|"ingest / batch / upload"| FIS
    ABS --> LDB
    FIS --> LDB
```

- **Agent Based Svc** speaks the agent's language: registration, config, heartbeats and a steady stream of small batches.
- **File Ingestion Svc** handles everything else: direct `POST /logs/ingest` calls, `POST /logs/batch` (up to 10K logs) and file uploads. For big jobs it returns an ID right away and the client checks `GET /files/{fileId}/status` later.

How it works:

1. An agent sends a batch of logs to `POST /agents/{agentId}/logs`. The gateway routes it to the Agent Based Svc.
2. A legacy system uploads a file to `POST /files/upload`. The gateway routes it to the File Ingestion Svc, which creates an IngestionJob and returns a `fileId`.
3. Both services write log events to the Log DB.
4. The File Ingestion Svc marks the IngestionJob as done when the whole file is stored.

Splitting them also means a giant nightly upload can't slow down the real-time path. Each side scales on its own.

### 3) Logs are validated, parsed and normalised

Logs show up in every shape: JSON, syslog lines, custom text formats. Timestamps come in different time zones and formats. Some are missing fields. If we store them as they are, search becomes a mess.

So before anything is stored, we clean it up. In this first version, the ingestion services do it inline:

1. **Validate**: required fields like `timestamp` and `message` are present, and the payload is under 1 MB.
2. **Parse and normalise**: convert every format into one standard JSON shape, and every timestamp to ISO 8601 (UTC).
3. **Enrich**: add `ingestion_time`, `client_id`, `pod_name` and `namespace`.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    GW["LB & API Gateway"]
    ABS["Agent Based Svc<br/>- validate<br/>- parse & normalize<br/>- enrich"]
    FIS["File Ingestion Svc<br/>- validate<br/>- parse & normalize<br/>- enrich"]
    LDB[("Log DB<br/>- log_id<br/>- timestamp<br/>- log_level<br/>- service_name<br/>- message<br/>- trace_id")]
    GW --> ABS
    GW --> FIS
    ABS -->|"normalised LogEvent"| LDB
    FIS -->|"normalised LogEvent"| LDB
```

How it works:

1. A log arrives at either ingestion service.
2. The service checks required fields and size. Bad logs are rejected with a clear error.
3. It converts the log to the standard structure and normalises the timestamp.
4. It adds server-side metadata like `client_id` and `ingestion_time`.
5. It writes the clean LogEvent to the Log DB.

This works, but it's heavy work sitting right in the request path. We'll move most of it out in the deep dives.

### 4) Users can search logs in near real time

Now we need to get logs out. We add a **Search Svc** that the dashboard talks to.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CL["Clients"]
    U["Dashboard User"]
    GW["LB & API Gateway<br/>- Authentication & Authorisation<br/>- Rate limiting<br/>- Routing"]
    COS["Client onBoarding Svc"]
    CDB[("Client DB")]
    ABS["Agent Based Svc"]
    FIS["File Ingestion Svc"]
    SS["Search Svc<br/>- Builds queries<br/>- Pagination"]
    LDB[("Log DB")]
    CL --> GW
    U --> GW
    GW --> COS
    COS --> CDB
    GW --> ABS
    GW --> FIS
    GW -->|"POST /logs/search"| SS
    ABS --> LDB
    FIS --> LDB
    SS -->|"query logs"| LDB
```

How it works:

1. A user types something like `error AND service:payment`, picks a time range and filters by level.
2. The dashboard calls `POST /logs/search`. The gateway checks the user's token and routes to the Search Svc.
3. The Search Svc only searches inside the user's own client namespace.
4. It queries the Log DB and returns a page of results with a total count.

That's every core requirement, and it would work for a small company. At our scale it falls apart:

- Every log is written straight to the database while the sender waits. A traffic spike or a slow database means dropped logs.
- Heavy parsing in the request path slows ingestion.
- A normal database can't do fast full-text and regex search over billions of lines.
- Keeping everything on fast storage forever costs a fortune.

The deep dives fix each of these.

---

## Potential Deep Dives

### 1) How do we absorb traffic spikes without losing logs?

During an incident, services log far more than usual, often 10 times the normal rate. That's exactly when engineers need the logs most, so this is the worst possible moment to drop them.

#### Bad solution: write straight to the database (or the search index)

**Approach.** What we have now. The ingestion service writes each batch directly to the Log DB, or even straight into Elasticsearch, and only replies once the write is done.

**Challenges.** Ingestion is now only as fast and as available as the slowest store behind it. If the database slows down or Elasticsearch is busy merging indexes, ingestion slows down too, and requests start timing out. Logs get dropped. The source is blunt about this: never write logs directly to Elasticsearch on ingestion, and never make the sender wait for indexing.

#### Good solution: batch in the ingestion service's memory

**Approach.** The ingestion service accepts logs, holds them in memory, and flushes a large batch to the database every second or so. The sender gets a fast reply.

**Challenges.** If the service crashes, everything in memory is gone, even though we told the sender we had it. A long slowdown in the database still fills up memory. And we can only feed one destination, but we'll want the same stream to go to the database, the search index and the alerting system.

#### Great solution: put Kafka in front of everything

**Approach.** The ingestion services do quick checks and then publish each log to a Kafka topic called `raw_logs`. As soon as Kafka confirms the write, we return **202 Accepted**. Everything downstream reads from Kafka at its own pace.

To make "we've got it" actually true, the producer waits for the write to be copied:

- Replication factor 3, so every message lives on three brokers.
- `acks=all` with `min.insync.replicas=2`, so a write only counts once at least two brokers have it.

The topic is partitioned by `client_id` into about 100 partitions, so many consumers can work in parallel.

Why Kafka is worth it:

1. **Back-pressure.** If the database is slow or down, Kafka keeps piling up logs on disk. Nothing is lost.
2. **Replay.** If we ship a bug in processing, we can rewind and process the logs again.
3. **Many consumers.** The same stream feeds the Log DB, the search index and alerting, each on its own.
4. **Smoothing peaks.** The source's example: on Black Friday, Kafka takes a 1M logs per second burst while processing runs steadily at 100K per second and catches up later.

**Challenges.** Kafka is another big system to run. A managed service helps. *(extra)* Partitioning by `client_id` keeps one client's logs together, but one very large client can overload a single partition. Adding a random suffix to the key for the biggest clients spreads their load.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    GW["LB & API Gateway"]
    ABS["Agent Based Svc<br/>- quick checks"]
    FIS["File Ingestion Svc<br/>- quick checks"]
    K[["Kafka<br/>topic: raw_logs<br/>key = client_id<br/>RF=3, acks=all"]]
    GW --> ABS
    GW --> FIS
    ABS -->|"publish, then 202"| K
    FIS -->|"publish, then 202"| K
```

### 2) How do we validate, enrich and de-duplicate the stream?

Now logs sit in Kafka, raw. Someone has to turn them into clean, enriched, de-duplicated events and send them to storage. We also moved the heavy work out of the request path, so it needs a new home.

Duplicates are normal here. Agents retry when they don't hear back, so the same batch can arrive twice. Logs also arrive out of order, because some agents buffer for a while before sending.

#### Bad solution: keep the heavy work in the ingestion services

**Approach.** Parse, enrich and de-duplicate inside the ingestion services, before publishing to Kafka.

**Challenges.** It makes the request path slow again. De-duplicating needs to remember what we've seen recently across all servers, which a stateless web service can't do well.

#### Good solution: plain Kafka consumers

**Approach.** Write a worker service that joins a Kafka consumer group, reads `raw_logs`, cleans each log and writes it out.

**Challenges.** Fine for simple, one-log-at-a-time work. But de-duplication and "count errors in the last 5 minutes" need **state** and **time windows**. With plain consumers we'd build that ourselves, including saving state safely so a crash doesn't lose it, and deciding what to do with late logs. The source makes this point directly: don't just say "Kafka consumer".

#### Great solution: Apache Flink

**Approach.** Use **Apache Flink**, a stream-processing engine built for exactly this. It reads `raw_logs` with the consumer group `log_processor` and runs four steps on every log:

1. **Validate.** Check required fields. Anything malformed goes to a **dead letter queue (DLQ)**, a separate Kafka topic for broken messages that people can inspect later. One bad log never blocks the pipeline.
2. **Parse and normalise** into the standard structure.
3. **Enrich.** Add geo-location from the IP address and service tags from a service registry lookup.
4. **De-duplicate.** Build a hash from the timestamp (rounded to the minute), the service name and the first 100 characters of the message. Flink keeps the hashes it has seen in a **5-minute tumbling window** (back-to-back, non-overlapping 5-minute buckets), stored in RocksDB on local disk. If the hash is already there, drop the log. When the window closes, its state is cleared, so memory doesn't grow forever.

```python
def dedupe_key(log):
    minute = log.timestamp.replace(second=0, microsecond=0)
    return hash((minute, log.service_name, log.message[:100]))
```

Then Flink sends each clean log to several places at once: the Log DB, the search index, and an `alert_topic` if it matches an alert rule.

Three Flink features make this reliable:

- **Event time and watermarks.** Flink groups logs by when they *happened*, not when they arrived. A **watermark** is Flink's running guess of "I've probably seen everything up to time T". Using a 5-minute watermark delay lets late logs still land in the right window. Logs up to 10 minutes late are accepted. Anything later goes to the DLQ.
- **Checkpoints.** Every 60 seconds, Flink saves its state and Kafka positions to S3. After a crash, it restarts from the last checkpoint without losing or double-counting state.
- **Parallelism.** It runs as 32 parallel tasks, each owning some Kafka partitions, and scales out by adding more.

**Challenges.**

- De-duplication only works inside one 5-minute window. A retry that arrives 20 minutes later slips through. The source notes that 5 minutes catches about 99% of retry duplicates while keeping state under 1 GB per task. A 1-hour window would make state 12 times bigger and checkpoints much slower.
- The 5-minute watermark makes window-based alerts wait a bit longer. The trade-off is that 99.9% of logs land in the right window.
- Flink is powerful but has a learning curve.

End to end, delivery is **at-least-once**: a log might be processed twice, but never lost. De-duplication cleans up most of the repeats.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    K[["Kafka<br/>topic: raw_logs"]]
    FL["Apache Flink<br/>- validation<br/>- parse & normalize<br/>- enrich<br/>- deduplicate"]
    DLQ[["DLQ topic<br/>- malformed or<br/>very late logs"]]
    AT[["Kafka<br/>topic: alert_topic"]]
    LDB[("Log DB")]
    ES[("Elastic Search")]
    K -->|"consumer group log_processor"| FL
    FL -->|"bad logs"| DLQ
    FL --> LDB
    FL --> ES
    FL -->|"matches alert rule"| AT
```

### 3) How should we store logs so writes stay cheap and reads stay targeted?

The Log DB takes up to a million writes per second, almost never updates anything, and is read by time range. That's a time-series workload.

#### Bad solution: one big relational table

**Approach.** Put every log in a PostgreSQL table with indexes on time, service and level.

**Challenges.** A single relational database can't take this write rate. Every index adds work to every insert. Deleting old logs means huge, slow `DELETE`s. Sharding it yourself is painful.

#### Good solution: Cassandra with one table, partitioned by service

**Approach.** Use **Cassandra**, a database built for heavy writes. It spreads data across many nodes by a **partition key** and keeps rows sorted inside each partition by a **clustering key**. Partition by `service_name`.

**Challenges.** A busy service's partition grows forever and lands on just a few nodes. It also only answers "logs for service X". Looking up all logs for one request across services means scanning everything.

#### Great solution: Cassandra with one table per query

**Approach.** In Cassandra, you design tables around the questions you'll ask. The source uses:

```sql
-- main table: "logs for service X on day D, newest first"
CREATE TABLE logs_by_service (
    service_name text,
    log_date     date,
    timestamp    timestamp,
    log_id       uuid,
    log_level    text,
    message      text,
    host         text,
    env          text,
    namespace    text,
    pod_name     text,
    trace_id     text,
    metadata     map<text, text>,
    PRIMARY KEY ((service_name, log_date), timestamp, log_id)
) WITH CLUSTERING ORDER BY (timestamp DESC, log_id ASC)
  AND default_time_to_live = 1209600;  -- 14 days

-- "every log for one request, across all services"
--   logs_by_traceid: partition trace_id, clustering timestamp
-- "all ERRORs on day D"
--   logs_by_level:   partition (log_level, log_date)
```

Why these keys:

- `(service_name, log_date)` as the partition key caps each partition at one day of one service, and spreads load across the cluster.
- `timestamp DESC` as the clustering key means "latest logs first" is just reading the start of a partition.
- `log_id` keeps two logs with the same timestamp from overwriting each other.

How it's run:

- Flink writes in batches of 1,000.
- Replication factor 3 with `QUORUM` reads and writes, so losing one node is fine.
- Cassandra writes go to a commit log and an in-memory table first, which is why each node can take about 10K writes per second. 100 nodes gives about 1M per second.
- A TTL (time to live) deletes rows automatically. No cleanup jobs needed for routine expiry.

> **Why Cassandra?** Interviewers almost always ask. The source's answer: it's built for writes, its time-sorted model fits logs, TTL deletes old data for free, and it scales by adding nodes. The source also mentions CockroachDB as an option.

**Challenges.**

- Every query **must** include the partition key. A query without it hits every node and can take minutes or knock the cluster over.
- Writing the same log into several tables multiplies storage.
- Cassandra can't do full-text search. That's the next deep dive.

### 4) How do we make search fast?

Users type things like `error AND service:payment` with a regex and a time range, and expect results in under 200 ms. Cassandra can fetch "service X, day D", but it can't search inside messages.

#### Bad solution: scan the Log DB

**Approach.** Fetch the right partitions from Cassandra and filter messages in the Search Svc.

**Challenges.** For anything beyond one service and one day, it means reading gigabytes per query. Too slow, and it hurts ingestion running on the same cluster.

#### Good solution: index everything in Elasticsearch, forever

**Approach.** Flink also sends every log to **Elasticsearch**, a search engine built on an **inverted index**: a map from each word to the list of documents that contain it, like the index at the back of a book. Search goes there.

**Challenges.** Search is fast, but indexes grow without limit. Queries slow down, disks fill up and the bill keeps climbing. Most searches are about the last few days anyway.

#### Great solution: Elasticsearch for the last 14 days, routed by time

**Approach.** Keep only recent logs in Elasticsearch and manage the indexes over time.

- **Daily indexes.** Flink bulk-indexes batches of 5,000 logs into an index per day, `logs_<date>`.
- **Mapping.** `message` is full-text searchable. `service_name`, `log_level`, `host`, `env`, `namespace`, `pod_name` and `trace_id` are exact-match keywords, good for filters and counts. `timestamp` is a date, good for ranges.
- **Index Lifecycle Management (ILM).** Elasticsearch rolls over to a new index every day, moves older ones to cheaper nodes after about 7 days and deletes them after 14. The source calls ILM non-negotiable in production.
- **Sharding.** Each daily index has 10 primary shards and 1 replica, about 50 GB a day.

The Search Svc turns the user's request into an Elasticsearch query. Text goes into `must` (scored). Exact filters and the time range go into `filter`, which skips scoring and can be cached.

```json
{
  "query": {
    "bool": {
      "must":   [ { "match": { "message": "error" } } ],
      "filter": [
        { "term":  { "service_name": "payment" } },
        { "terms": { "log_level": ["ERROR", "FATAL"] } },
        { "range": { "timestamp": { "gte": "2025-01-19T00:00:00Z",
                                    "lt":  "2025-01-20T00:00:00Z" } } }
      ]
    }
  },
  "from": 0, "size": 100,
  "highlight": { "fields": { "message": {} } }
}
```

Repeated dashboard queries hit a query cache with a 60-second TTL. The source says this speeds up dashboard loads by about 80%.

For older logs, the Search Svc **routes by time**:

| Time range | Where we search | Typical speed |
|---|---|---|
| Last 14 days | Elasticsearch | under 200 ms |
| 14 to 45 days | Cassandra | 1â€“2 s |
| Older than 45 days | S3, via Athena or Presto | 10â€“30 s |

If a query spans tiers, like "last 30 days", it asks Elasticsearch and Cassandra in parallel and merges the results. The source quotes under 500 ms for that, compared with 2â€“3 s from a single tier.

The source also creates a dedicated index namespace per client during onboarding (`client_<id>_logs`). *(extra)* In practice you'd combine both ideas: an index per client per day for big clients, or a shared daily index filtered by `client_id` for small ones.

**Challenges.** Elasticsearch is expensive to run and needs care: shard sizing, mapping changes and memory. Search results also show up a moment after the log hits Cassandra, which is fine because we chose eventual consistency.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    U["Dashboard User"]
    GW["LB & API Gateway"]
    SS["Search Svc<br/>- Builds ES query<br/>- Routes by time range<br/>- Merges results"]
    ES[("Elastic Search<br/>- 14 days<br/>(save recent data)")]
    LDB[("Log DB<br/>- Cassandra<br/>- 14 to 45 days")]
    S3[("S3<br/>- older than 45 days<br/>- Athena/Presto")]
    U --> GW
    GW -->|"POST /logs/search"| SS
    SS -->|"recent"| ES
    SS -->|"warm"| LDB
    SS -->|"historical"| S3
```

### 5) How do we keep years of logs without going broke?

Most searches look at the last few days. But compliance and the occasional "what happened last quarter?" mean we can't just throw old logs away.

#### Bad solution: keep everything on fast storage

**Approach.** Leave all logs in Elasticsearch and Cassandra on SSDs.

**Challenges.** Cost grows every single day. The source's example: 1 TB a day costs about $3,000 a month if it's all kept hot.

#### Good solution: delete after a fixed number of days

**Approach.** Set a TTL and drop logs after, say, 30 days.

**Challenges.** Cheap, but some teams legally need logs for a year or more. Historical analysis becomes impossible.

#### Great solution: hot, warm and cold tiers

**Approach.** Move logs to cheaper storage as they age:

| Tier | Age | Where | Storage | Query speed | Cost per GB per month |
|---|---|---|---|---|---|
| Hot | 0â€“14 days | Cassandra + Elasticsearch | SSD | under 200 ms | $0.10 |
| Warm | 14â€“45 days | Cassandra only | HDD | 1â€“2 s | $0.05 |
| Cold | over 45 days | S3 (Parquet), Glacier | object storage | 10â€“30 s | $0.01 |

Here's how logs move between tiers:

- **Into cold storage.** In the source's whiteboard, Flink also writes every log to **S3**, so the cold copy is complete from day one. Its cheat sheet describes a variant where the Cron Svc exports logs older than 45 days to S3 before deleting them. Either works. Writing to S3 from Flink means the archive never depends on a nightly job.
- **Format.** **Parquet**, a column-based file format, compressed with Snappy, in folders like `s3://logs-archive/{year}/{month}/{day}/{service_name}/logs.parquet`. Query engines like **Athena** or **Presto** run SQL over these files and only read the folders that match the query.
- **Clean-up.** A **Cron Svc** runs every day at 2 AM UTC and deletes logs older than 45 days from Cassandra. ILM drops Elasticsearch indexes after 14 days.
- **Per-client retention.** Each client can set its own retention (for example `retain_days = 90`) in the Client DB. Expired logs are soft-deleted for 7 days, then removed from every tier.
- **Compliance.** GDPR deletion requests purge a user's logs across all tiers, and every deletion is written to an audit trail.

The source's numbers: 1 TB a day drops from about $3,000 a month to about $300 a month, roughly 90% cheaper. Users rarely notice that a query about last year takes 10 seconds.

**Challenges.** More moving parts, and queries that cross tiers need merging. *(extra)* Deleting one user's data from Parquet files means rewriting those files, so GDPR purges in cold storage are slow and should be batched.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    FL["Apache Flink"]
    ES[("Elastic Search<br/>- hot, 14 days<br/>- ILM rollover")]
    LDB[("Log DB<br/>- Cassandra<br/>- hot + warm, 45 days")]
    S3[("S3<br/>(Cold storage - store<br/>all data even after 45 days)<br/>- Parquet + Snappy")]
    CRON["Cron Svc<br/>- Runs daily 2 AM UTC<br/>- Deletes older than 45 days"]
    FL --> ES
    FL --> LDB
    FL --> S3
    CRON -->|"delete older days"| LDB
```

### 6) How do we support live tail?

During an incident, engineers want to watch logs for one service scroll by as they happen, like `tail -f` on a single server, but across the whole fleet.

#### Bad solution: the dashboard polls search every second

**Approach.** The browser calls `POST /logs/search` for "the last few seconds" in a loop.

**Challenges.** Hundreds of engineers doing this during an incident put heavy load on Elasticsearch right when it's busiest. Each poll only sees logs that have already been indexed, so it lags behind.

#### Good solution: push from the Search Svc, but still poll the index

**Approach.** The browser opens a **Server-Sent Events (SSE)** connection, a one-way stream from server to browser over plain HTTP. The Search Svc polls Elasticsearch and pushes new results.

**Challenges.** Better for the browser, but the index is still polled, and we still wait for indexing.

#### Great solution: WebSocket fed straight from Kafka

**Approach.**

1. The user opens a WebSocket to `WS /logs/tail/ws` with filters, for example `service=payment, level=ERROR`.
2. The Search Svc creates a Kafka consumer for that connection, in its own consumer group, so it gets its own copy of the stream.
3. It drops messages that don't match the filters and sends the rest over the WebSocket. End-to-end lag is under 1 second.
4. **Back-pressure.** If the browser is slow, the server keeps only the last 100 messages and drops the oldest.
5. **Heartbeat.** Ping and pong every 30 seconds to spot dead connections.
6. **Reconnect.** The browser remembers the timestamp of the last log it got and reconnects with `since=<timestamp>`.

Kafka can handle 10K+ consumer groups, and each connection is independent, so this scales by adding Search Svc instances. SSE also works if you only need one-way streaming. It's simpler but can't take messages back from the browser.

**Challenges.** Thousands of open tails means thousands of consumers reading the same topic. *(extra)* The source has tails read from `alert_topic`. Reading from a dedicated topic of processed logs, written by Flink, would let tails see every clean log, not just those that matched an alert rule.

### 7) How do we alert without flooding the on-call engineer?

#### Bad solution: alert on every matching log

**Approach.** Every ERROR log sends a notification.

**Challenges.** When the payment service throws 1,000 errors in a minute, someone gets 1,000 pages. People start ignoring alerts, and that's worse than having none.

#### Good solution: run saved searches on a schedule *(extra)*

**Approach.** The Alert Svc runs each rule as an Elasticsearch query every minute and fires if the count is over a threshold.

**Challenges.** Thousands of rules mean thousands of queries hammering the search cluster, and alerts are only as fresh as the last indexing run.

#### Great solution: stream-based alerts with suppression

**Approach.**

1. The **Alert Svc** reloads active rules from the **AlertPref DB** every 10 seconds.
2. **Flink** tags logs that match an active rule and publishes them to `alert_topic`.
3. The Alert Svc reads `alert_topic` and counts matches in a **sliding window**, for example "more than 100 ERRORs in 5 minutes".
4. When a rule fires, it sends a message to the **Notification Svc**, which looks up the client's contact preferences in the Client DB and delivers through xMatters, email, SMS or pager.

To avoid alert fatigue, the source stacks several protections:

- **Aggregate.** Alert on counts in a window, not on single logs.
- **Cooldown.** Don't re-fire the same rule for 10 minutes.
- **Severity.** P0 pages immediately, P1 goes to email and Slack, P2 to Slack only, P3 to a daily digest.
- **Group.** Alerts with the same fingerprint (service plus error type) become one summary.
- **Escalate.** If a P1 isn't acknowledged in 15 minutes, it becomes a P0 and pages on-call.
- **Cap.** At most 10 alerts per service per hour.

So 1,000 payment errors become one message: "Payment ERROR spike: 1,000 in 5 min", with a link to the dashboard.

**Challenges.** Tuning windows and thresholds takes real usage. The 5-minute watermark in Flink also adds some delay before window-based alerts fire.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    FL["Apache Flink<br/>- tags logs that<br/>match alert rules"]
    AT[["Kafka<br/>topic: alert_topic"]]
    AS["Alert Svc<br/>- Sliding windows<br/>- Cooldown & grouping"]
    APDB[("AlertPref DB<br/>- alert rules")]
    NS["Notification Svc"]
    CDB[("Client DB<br/>- contact prefs")]
    OUT["xmatter/email/sms/pager"]
    FL --> AT
    AT --> AS
    AS -->|"load rules every 10 s"| APDB
    AS -->|"rule fired"| NS
    NS --> CDB
    NS --> OUT
```

### 8) How do we deal with noisy clients and log storms at the source?

Most candidates draw a box called "agent" and move on. But the agent decides how much data we receive in the first place.

#### Bad solution: send every log line as its own request

**Approach.** The agent makes one HTTP call per log line and gives up if it fails.

**Challenges.** Millions of tiny requests, each with its own TLS and auth overhead. A short network blip loses logs for good.

#### Good solution: batch on the agent

**Approach.** The agent groups logs and sends them in one request: **100 logs or 10 seconds, whichever comes first**. The source says this cuts API calls by about 100 times.

**Challenges.** Batching alone doesn't help when the network or our backend is down, and it doesn't stop a buggy service from flooding us.

#### Great solution: a smart agent plus limits on the server

**Approach.** The source's agent has six parts:

1. **Log collector** (FluentBit or OTEL): reads files, syslog and stdout.
2. **Parser**: converts JSON, syslog and custom formats to the standard schema close to the source.
3. **Buffer**: up to 10 MB on local disk. If sending fails, it retries with **exponential backoff** (wait longer after each failure) for up to 24 hours.
4. **Batch aggregator**: 100 logs or 10 seconds.
5. **Authentication module**: refreshes the token and rotates API keys.
6. **Sampling**: send only some of the low-value logs, for example 10% of DEBUG and 100% of ERROR and FATAL. That cuts volume by about 60%.

The agent pulls its sampling rate, filters and buffer size from `GET /agents/{agentId}/config`, so we can change them without redeploying anything. On the server side, the gateway uses a **token bucket** rate limiter (each client gets a bucket that refills at a fixed rate, and each log spends a token) of 10K logs per minute per client, so one client can't starve the others.

During an incident spike, the source combines all of this: Kafka absorbs the burst, sampling tightens automatically (DEBUG to 1%, INFO to 10%), per-client rate limits protect everyone else, and the Alert Svc shows the top 10 error types instead of every error.

**Challenges.** Sampling throws data away on purpose, so make sure ERROR and above are never sampled. *(extra)* A 10-second batch window doesn't fit a 5-second freshness target. Busy services hit 100 logs long before 10 seconds, but for quiet ones cap the window at 1â€“2 seconds.

> **Don't neglect the client.** The cheapest log to process is the one that's batched, compressed and sampled before it ever leaves the server.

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
    AG["Agent Forwarder<br/>(FluentBit/OTEL/<br/>our custom agent)"]
    FU["FileUpload/Batch<br/>(Offline ingest)"]
    U["Dashboard User"]
    GW["LB & API Gateway<br/>- Authentication & Authorisation<br/>- Rate Limiting<br/>- Routing<br/>- Round robin"]
    COS["Client onBoarding Svc<br/>- response: clientId + token"]
    CDB[("Client DB<br/>- Postgres<br/>- clientId, clientName<br/>- token, tokenTTL<br/>- env, pref, metadata")]
    FIS["File Ingestion Svc<br/>- API & file ingest"]
    ABS["Agent Based Svc<br/>- Agent protocol"]
    K[["Kafka<br/>topics:<br/>- raw_logs<br/>- alert_topic"]]
    FL["Apache Flink<br/>- validation<br/>- parse & normalize<br/>- enrich<br/>- deduplicate"]
    ES[("Elastic Search<br/>- 14 days<br/>(save recent data)")]
    LDB[("Log DB<br/>- Cassandra<br/>- logs_by_service<br/>- logs_by_traceid<br/>- logs_by_level")]
    S3[("S3<br/>(Cold storage - store<br/>all data even after 45 days)")]
    CRON["Cron Svc<br/>- delete older days<br/>(over 45 days)"]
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

| Component | What it does |
|---|---|
| LB & API Gateway | Load balancing, authentication and authorisation, rate limiting (10K logs/min per client), payload limits, routing |
| Client onBoarding Svc | Registers clients, issues `clientId` and token, sets up their namespace |
| Client DB (PostgreSQL) | Clients, tokens, environments and preferences such as retention and sampling |
| Agent Based Svc | Agent registration, config, heartbeats and streaming log batches |
| File Ingestion Svc | Direct API ingestion, large batches and file uploads, tracks IngestionJobs |
| Kafka | Durable buffer between ingestion and everything else. `raw_logs` partitioned by `client_id`, plus `alert_topic` and a DLQ |
| Apache Flink | Validates, parses, enriches and de-duplicates, then writes to every store and tags alert matches |
| Log DB (Cassandra) | Hot and warm storage (45 days), tables per query, TTL, RF 3 |
| Elastic Search | Full-text index of the last 14 days, daily indexes managed by ILM |
| S3 | Cold archive in Parquet, queried with Athena or Presto |
| Cron Svc | Daily clean-up of logs older than 45 days and per-client retention |
| Search Svc | Builds queries, routes by time range, merges tiers, serves live tail over WebSocket |
| Alert Svc + AlertPref DB | Evaluates alert rules over sliding windows, with cooldown and grouping |
| Notification Svc | Sends alerts through xMatters, email, SMS or pager |

### The whole flow, end to end *(extra)*

The latency numbers in this diagram come from the source's example budget.

```mermaid
sequenceDiagram
    autonumber
    participant A as Agent
    participant G as API Gateway
    participant I as Agent Based Svc
    participant K as Kafka
    participant F as Flink
    participant C as Cassandra
    participant E as Elasticsearch
    participant S as Search Svc
    participant U as Dashboard User
    A->>G: POST /agents/agentId/logs (batch, Bearer token)
    G->>G: check token, rate limit, size
    G->>I: forward batch (about 50 ms so far)
    I->>I: quick schema check, add client_id
    I->>K: publish to raw_logs (acks=all)
    K-->>I: written to 2+ brokers
    I-->>A: 202 Accepted (about 100 ms)
    K->>F: consume (about 500 ms with enrichment)
    F->>F: validate, normalise, enrich, dedupe
    par write to stores
        F->>C: batch insert of 1000
    and
        F->>E: bulk index of 5000 (about 200 ms)
    end
    U->>S: POST /logs/search
    S->>E: bool query on last 14 days
    E-->>S: hits with highlights
    S-->>U: results in under 200 ms
```

The source adds these up to about **850 ms at p95** from agent to searchable, well inside the 5-second target.

---

## More Follow-up Questions

Most of these come from the source's interview Q&A. The ones marked *(extra)* are ours.

**Why not write logs straight to the database? Why Kafka?**
Kafka separates "we received it" from "we processed it". It absorbs spikes, lets us replay after a processing bug, and feeds several consumers (Cassandra, Elasticsearch, alerts) from one stream. If a store goes down, logs wait in Kafka instead of being lost.

**What happens if Elasticsearch goes down?**
Search degrades, it doesn't stop. The Search Svc falls back to Cassandra, which is slower (1â€“2 s) and can only do service and time lookups, not full text. Failed index requests go to an `es_retry` topic and replay when Elasticsearch is back. Redis caches common recent queries for 60 seconds. The UI shows a "Limited search mode" banner so users know.

**How do you handle logs that arrive out of order?**
Flink uses event time with a 5-minute watermark, so late logs still land in the right window. Logs up to 10 minutes late are accepted, and later ones go to the DLQ. Cassandra sorts by timestamp inside each partition, and Elasticsearch sorts by the `timestamp` field, so the UI shows logs in order no matter when they were processed.

**How do you guarantee no data loss?**
Layer by layer. The agent buffers to disk and retries for up to 24 hours. Kafka stores every message on 3 brokers and only confirms once 2 have it. Flink checkpoints to S3 every 60 seconds. Cassandra keeps 3 copies with QUORUM writes. S3 keeps the long-term copy. The result is at-least-once delivery: duplicates are possible and mostly removed by de-duplication, but nothing is lost.

**How do you handle log format changes over time?**
Agents send a `schema_version`. A schema registry keeps the history, and Flink has a parser for each version. Elasticsearch's dynamic mapping picks up new fields. Missing fields get defaults. When a format changes, run the old and new parsers side by side for about 7 days and compare. Deprecated fields stay for 90 days so clients have time to upgrade.

**How do you follow one request across many services?**
Every log carries a `trace_id`. The `logs_by_traceid` table in Cassandra keeps all logs for one trace together, sorted by time, so it's a single-partition read. Elasticsearch also has `trace_id` as a keyword field.

**How do you keep one client's logs away from another's?** *(extra)*
The client comes from the token, never from the request body. The Search Svc always adds a `client_id` (or namespace) filter, or searches only that client's indexes. Per-client rate limits stop one tenant from slowing everyone down.

**Exactly-once or at-least-once?** *(extra)*
Flink can be exactly-once inside its own state, thanks to checkpoints. But agents retry and sinks like Elasticsearch can see the same write twice, so end to end it's at-least-once. Using `log_id` as the document ID in Elasticsearch and as part of the primary key in Cassandra makes repeated writes overwrite instead of duplicate.

**How is this different from Grafana Loki?** *(extra)*
Loki skips the full-text index. It only indexes a few labels (service, level, pod) and stores compressed log chunks in object storage, then scans chunks at query time. It's much cheaper to run, but free-text searches over long time ranges are slower. Our design pays for Elasticsearch to get fast full-text search on recent logs.

---

## What is Expected at Each Level? *(extra)*

**Mid-level (E4).** A clear API and data model and a working pipeline: ingestion, a queue, storage, search. You should know why there's a buffer between ingestion and storage, and that full-text search needs a search engine, not a normal database. It's fine if the interviewer drives the deep dives.

**Senior (E5).** Move quickly through the high-level design, then go deep on at least two of: Kafka durability settings, stream processing (de-duplication, late data, DLQ), Cassandra key design, Elasticsearch index lifecycle, and tiered storage. Explain trade-offs clearly, like why eventual consistency is fine and what the de-duplication window costs.

**Staff+ (E6+).** Go deep on three or more areas and raise problems before you're asked: hot partitions from big tenants, cost per GB across tiers, alert fatigue, graceful degradation when Elasticsearch is down, schema evolution, and the client side (batching, sampling, disk buffers). The interviewer should only need to steer the topic, not the answers.

---

## Common Mistakes

- Writing logs straight into Elasticsearch or the database on the ingestion path.
- Making the sender wait for indexing instead of returning 202 Accepted once Kafka has the log.
- Saying "a Kafka consumer" for processing, with no plan for state, windows, late data or broken messages.
- Querying Cassandra without the partition key, or using `SELECT *` scans.
- Keeping every log in Elasticsearch forever, without ILM or tiered storage.
- Alerting on every single matching log instead of counts in a window with a cooldown.
- Trusting `clientId` from the request body instead of the token.
- *(extra)* Treating the agent as a dumb pipe: no batching, no disk buffer, no sampling.
- *(extra)* Asking for strong consistency for logs, which costs availability we really need on ingestion.

---

## Real-World Trivia *(extra)*

Nice to drop in at senior or staff level. Don't build your answer around it.

- **ELK** stands for Elasticsearch, Logstash and Kibana. Logstash is the processing step, the job Flink does in our design.
- **Splunk's Universal Forwarder** is the classic example of a log agent. FluentBit and the OpenTelemetry Collector are the common open-source choices today.
- **Grafana Loki** was built on the idea of "index labels, not log text" to make logging much cheaper.

<!-- QUIZ-START -->

---

## Quiz & Flashcards <a id="quiz-and-flashcards"></a>

> Also available as a separate file: [12-logger-system-quiz.md](12-logger-system-quiz.md). All topics together: [00-all-topics-quiz.md](00-all-topics-quiz.md). Click each item to reveal the answer.

### Flashcards

<details><summary><b>1.</b> What are the four core functional requirements of the logging system?</summary>

Accept logs from many sources (agents, API calls, file uploads), support both real-time streaming and batch ingestion, validate/parse/normalise logs into one structure, and let users search logs in near real time with text, regex, filters and a time range.

</details>

<details><summary><b>2.</b> What write throughput should the system handle?</summary>

100K to 1M logs per second at peak (10K to 100K on average) from thousands of sources, adding up to petabytes a year.

</details>

<details><summary><b>3.</b> What are the two latency targets?</summary>

A log should be searchable within about 5 seconds of being sent, and searching recent logs (last 14 days) should take under 200 ms.

</details>

<details><summary><b>4.</b> Why is eventual consistency acceptable for logs?</summary>

Logs aren't payments. Nobody is hurt if a log appears in search a second after it lands in the database, and ingestion availability matters more than every copy agreeing instantly.

</details>

<details><summary><b>5.</b> Why does ingestion return 202 Accepted instead of 200?</summary>

202 means "we've safely got it, processing comes later". The sender doesn't wait for indexing; we reply once Kafka has durably stored the log.

</details>

<details><summary><b>6.</b> Where does the server get the clientId from, and why?</summary>

From the token in the `Authorization` header, never from the request body. Trusting the body would let one client write or read as another.

</details>

<details><summary><b>7.</b> Why is ingestion split into an Agent Based Svc and a File Ingestion Svc?</summary>

Agents send small, frequent batches all day, while file uploads are big and rare. Splitting them means a huge nightly upload can't slow the real-time path, and each side scales on its own.

</details>

<details><summary><b>8.</b> What Kafka settings make "we've got it" true?</summary>

Replication factor 3, `acks=all` and `min.insync.replicas=2`, so a write only counts once at least two brokers have it.

</details>

<details><summary><b>9.</b> How is the `raw_logs` topic partitioned, and what risk does that bring?</summary>

By `client_id` into about 100 partitions. One very large client can overload a single partition, which a random key suffix for the biggest clients can spread out.

</details>

<details><summary><b>10.</b> What four steps does Flink run on each log?</summary>

Validate (bad logs to a DLQ), parse and normalise, enrich (geo from IP, service tags), and de-duplicate.

</details>

<details><summary><b>11.</b> How does Flink build the de-duplication key?</summary>

A hash of the timestamp rounded to the minute, the service name, and the first 100 characters of the message, kept in a 5-minute tumbling window stored in RocksDB.

</details>

<details><summary><b>12.</b> What is a watermark in Flink?</summary>

Flink's running guess of "I've probably seen everything up to time T". With a 5-minute watermark delay, late logs still land in the right window; logs over 10 minutes late go to the DLQ.

</details>

<details><summary><b>13.</b> How often does Flink checkpoint, and where?</summary>

Every 60 seconds, saving its state and Kafka positions to S3, so it can restart after a crash without losing or double-counting state.

</details>

<details><summary><b>14.</b> What is the primary key of `logs_by_service` in Cassandra?</summary>

`PRIMARY KEY ((service_name, log_date), timestamp, log_id)`, clustered by `timestamp DESC`, with a 14-day default TTL.

</details>

<details><summary><b>15.</b> What are the three storage tiers and their ages?</summary>

Hot 0–14 days (Cassandra + Elasticsearch, SSD), warm 14–45 days (Cassandra only, HDD), cold over 45 days (S3 Parquet / Glacier).

</details>

<details><summary><b>16.</b> How much does tiering save on 1 TB a day?</summary>

From about $3,000 a month (all hot) to about $300 a month, roughly 90% cheaper.

</details>

<details><summary><b>17.</b> What does ILM do for Elasticsearch?</summary>

Index Lifecycle Management rolls over to a new daily index, moves indexes to cheaper nodes after about 7 days and deletes them after 14. The source calls it non-negotiable in production.

</details>

<details><summary><b>18.</b> How does the agent batch logs?</summary>

It sends 100 logs or every 10 seconds, whichever comes first, cutting API calls by about 100 times.

</details>

<details><summary><b>19.</b> What rate limit does the gateway apply per client?</summary>

A token bucket of 10K logs per minute per client, so one noisy client can't starve the others.

</details>

<details><summary><b>20.</b> What is the end-to-end latency from agent to searchable?</summary>

About 850 ms at p95, well inside the 5-second target.

</details>

### Quiz

**1. Which delivery guarantee does the final design provide end to end?**

- A) Exactly-once
- B) At-least-once
- C) At-most-once
- D) Best effort

<details><summary>Answer</summary>

**B.** Agents retry and sinks can see writes twice, so a log may be processed twice but never lost; de-duplication cleans up most repeats. Exactly-once only holds inside Flink's own state, not end to end.

</details>

**2. In the spike deep dive, why is "batch in the ingestion service's memory" only a good solution, not great?**

- A) It makes the sender wait for every database write
- B) It cannot batch more than 100 logs
- C) It requires Elasticsearch to be online
- D) A crash loses logs already acknowledged, and it feeds only one destination

<details><summary>Answer</summary>

**D.** In-memory buffers vanish on a crash even after we told the sender we had the log, and they can't fan out to DB, search and alerts. Making the sender wait is the bad solution's problem, not this one.

</details>

**3. An interviewer asks: "Why not just use plain Kafka consumers for processing?" What is the best answer?**

- A) De-dup and windowed counts need state, time windows, late-data handling and safe checkpoints, which Flink provides
- B) Kafka consumers can't read from partitioned topics
- C) Kafka consumers are always slower than Flink for stateless work
- D) Plain consumers can't write to Cassandra

<details><summary>Answer</summary>

**A.** Plain consumers are fine for one-log-at-a-time work, but you'd have to build state, windows and crash safety yourself. They are not inherently slower for stateless work, so C misses the real reason.

</details>

**4. Why does Flink use a 5-minute de-dup window instead of 1 hour?**

- A) Kafka only retains data for 5 minutes
- B) Cassandra TTL is set to 5 minutes
- C) 5 minutes catches about 99% of retry duplicates while keeping state under 1 GB per task; 1 hour would make state 12x bigger and checkpoints slower
- D) Elasticsearch rejects duplicates older than 5 minutes

<details><summary>Answer</summary>

**C.** It's a state-size versus coverage trade-off. The other options invent constraints that don't exist; Cassandra TTL is 14 days, not 5 minutes.

</details>

**5. What happens to a malformed log in Flink?**

- A) It is sent to a dead letter queue topic for later inspection
- B) The whole pipeline pauses until it's fixed
- C) It is written to Cassandra with a null message
- D) Flink retries it forever

<details><summary>Answer</summary>

**A.** The DLQ keeps one bad log from blocking the pipeline. Pausing the pipeline (B) is exactly what the DLQ avoids.

</details>

**6. Why is the Cassandra partition key `(service_name, log_date)` rather than just `service_name`?**

- A) Cassandra doesn't allow text partition keys
- B) It caps each partition at one day of one service and spreads load across nodes
- C) It enables full-text search on messages
- D) It removes the need for a TTL

<details><summary>Answer</summary>

**B.** Partitioning by service alone lets a busy service's partition grow forever on a few nodes. It does nothing for full-text search, which still needs Elasticsearch.

</details>

**7. A user searches logs from 30 days ago. Where does the Search Svc look, and how fast is it?**

- A) Elasticsearch, under 200 ms
- B) S3 via Athena, 10–30 s
- C) Redis cache only, under 10 ms
- D) Cassandra, about 1–2 s

<details><summary>Answer</summary>

**D.** 14 to 45 days is the warm tier in Cassandra. Elasticsearch only holds the last 14 days, so A is wrong.

</details>

**8. In the Elasticsearch bool query, where do exact filters and the time range go?**

- A) In `must`, so they are scored
- B) In `should`, so they are optional
- C) In `filter`, which skips scoring and can be cached
- D) In `highlight`

<details><summary>Answer</summary>

**C.** Text goes in `must` (scored); exact filters and ranges go in `filter` for speed and caching. Putting filters in `must` wastes effort on scoring.

</details>

**9. Which is the "great" live tail design?**

- A) A WebSocket fed by a dedicated Kafka consumer per connection, with filters, a 100-message buffer, heartbeats and reconnect with `since`
- B) The browser polls `POST /logs/search` every second
- C) SSE push from the Search Svc, which polls Elasticsearch
- D) Email digests of new logs every minute

<details><summary>Answer</summary>

**A.** Reading from Kafka gives under 1 s lag without loading Elasticsearch. C is the good option: nicer for the browser, but it still polls the index and waits for indexing.

</details>

**10. The payment service throws 1,000 errors in one minute. What should the on-call engineer receive?**

- A) 1,000 pages, one per error
- B) Nothing until the daily digest
- C) One aggregated alert like "Payment ERROR spike: 1,000 in 5 min", then a 10-minute cooldown
- D) A page only after Elasticsearch re-indexes

<details><summary>Answer</summary>

**C.** Aggregating counts in a window with cooldown and grouping prevents alert fatigue. A is the bad solution that trains people to ignore alerts.

</details>

**11. Elasticsearch goes down. What is the best behaviour?**

- A) Stop accepting logs until it returns
- B) Fall back to Cassandra, queue failed index writes in `es_retry`, and show a "Limited search mode" banner
- C) Search S3 for all queries
- D) Return empty results silently

<details><summary>Answer</summary>

**B.** Search degrades rather than stops, and ingestion keeps going because Kafka decouples it. Stopping ingestion (A) breaks the 99.9% availability goal.

</details>

**12. Which sampling setup does the source's agent use?**

- A) 10% of every level, including ERROR
- B) 100% of DEBUG and 10% of ERROR
- C) No sampling, only batching
- D) 10% of DEBUG and 100% of ERROR and FATAL, cutting volume about 60%

<details><summary>Answer</summary>

**D.** Low-value logs are sampled, but ERROR and above must never be dropped. A would throw away the logs engineers need most.

</details>

**13. Why is writing logs straight into Elasticsearch on ingestion a mistake?**

- A) Ingestion becomes only as fast and available as Elasticsearch, so slowdowns or merges cause timeouts and dropped logs
- B) Elasticsearch can't store JSON
- C) Elasticsearch doesn't support time ranges
- D) It forces the use of PostgreSQL

<details><summary>Answer</summary>

**A.** Coupling the sender to indexing means a busy store drops logs exactly during incidents. Elasticsearch handles JSON and time ranges fine, so B and C are false.

</details>

**14. At senior (E5) level, what is the interviewer mainly looking for?**

- A) Only a clear API and data model, with the interviewer driving all deep dives
- B) Real-world trivia about ELK and Splunk
- C) A quick high-level design, then depth on at least two areas like Kafka durability, Flink, Cassandra keys, ILM or tiering, with clear trade-offs
- D) Raising every problem across three or more areas before being asked

<details><summary>Answer</summary>

**C.** That matches the senior bar. D describes Staff+, and A describes mid-level.

</details>

**15. A 10-second agent batch window conflicts with which requirement, and what's the fix?**

- A) Durability; remove the disk buffer
- B) The 5-second freshness target; cap the window at 1–2 seconds for quiet services
- C) The 200 ms search target; send each log alone
- D) Cost; increase the window to 60 seconds

<details><summary>Answer</summary>

**B.** Busy services hit 100 logs quickly, but quiet ones could wait 10 s, breaking freshness. Sending each log alone (C) is the bad solution with huge request overhead.

</details>

<!-- QUIZ-END -->
