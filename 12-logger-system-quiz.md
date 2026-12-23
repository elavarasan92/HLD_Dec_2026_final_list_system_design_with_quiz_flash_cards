# Design a Distributed Logging System: Quiz & Flashcards

> Test yourself on [12-logger-system-detailed.md](12-logger-system-detailed.md). Click each item to reveal the answer.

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
