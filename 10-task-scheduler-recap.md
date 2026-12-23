# Design a Distributed Task (Job) Scheduler: Quick Recap

> A 5-minute refresher. Full walkthrough: [10-task-scheduler-detailed.md](10-task-scheduler-detailed.md). Based on [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/job-scheduler) ([video](https://youtu.be/zl8BPH74GY4)).

## The story in 30 seconds

A user schedules a **Job** (a task, a schedule and parameters). We store the definition in a **Jobs** table and each individual run in an **Executions** table keyed by **time bucket**, so "what's due soon?" is a cheap range read. Every 5 minutes a **Watcher** loads the next 5 minutes of runs into **SQS** with a **delay**, so each message appears right at its run time. Jobs due sooner go straight to SQS from the **Job Service**. **Workers** pull, run, heartbeat and retry. If a worker dies, the **visibility timeout** brings the job back. Jobs may run twice, so they must be **idempotent**.

## Requirements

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

## Numbers worth remembering

- **10k jobs per second** is about **864 million runs a day**, around **400 GB of execution history a day** *(extra)*.
- The Watcher looks **5 minutes** ahead. SQS delays go up to **15 minutes**, so the window has to stay below that.
- Visibility timeout about **30 seconds**, heartbeat every **15 seconds**.

## Entities and API

**Task**, **Job**, **Schedule**, **User**. In storage: **Jobs** (definitions) and **Executions** (individual runs).

```text
POST /jobs   { taskId, schedule, parameters }        -> { jobId }
GET  /jobs?status=&startTime=&endTime=               -> Job[]
```

The user comes from the JWT, never from the request body.

## High-level design, step by step

1. **Schedule a job.** Client to Job Service. It saves the Job and the first Execution (status *pending*) in the right time bucket. The Watcher finds due runs and puts them on a Message Queue. Workers run them and update status. For recurring jobs, the worker writes the next Execution from the CRON expression.
2. **Monitor status.** A **GSI** on Executions keyed by `user_id` and sorted by `execution_time`, so `GET /jobs` is one query instead of a scan across all time buckets.

## Final design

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

## Deep dives: bad, good, great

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

## Things worth saying out loud

- "A job is the definition. An execution is one run. They belong in different tables."
- "I'll key executions by time bucket, because 'what's due now?' is the query that runs all day."
- "Two layers: the database plans the next few minutes, the queue handles the precise timing."
- "SQS delayed delivery does the waiting for us, so we don't run our own timer loop."
- "Some failures announce themselves and some don't. Retries cover the first, visibility timeouts cover the second."
- "Exactly-once isn't realistic, so we go at-least-once and make the tasks idempotent."

## Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| Cancel a job already in SQS? | Mark it cancelled, and the worker skips it when it checks status |
| Job dependencies (DAG)? | Store dependencies, enqueue a job when all of its parents complete, or use Temporal or Step Functions |
| Watcher crashes? | Data is in the database. A standby takes over, and the *queued* status check prevents duplicates |
| Very long jobs? | Heartbeats keep them alive, checkpoints let retries resume, separate worker pool |
| Kafka instead of SQS? | No built-in delay or visibility timeout, so you'd have to rebuild both |
| Noisy user? | Per-user rate limits and caps on in-progress jobs |

## What's expected at each level

- **Mid-level:** a working design where jobs are stored, picked up and run, and a sensible way to find due jobs.
- **Senior:** deep on at least two of precision, scale and at-least-once, including visibility timeouts and idempotency.
- **Staff+:** drives all deep dives, spots hot partitions and duplicate-enqueue races early, and weighs trade-offs from experience.

## Red flags

One Jobs table with `next_run_time` and no execution history. A full scan to find due jobs. Polling the database every second. Upcoming jobs held only in one server's memory. Forgetting that workers can die silently. Promising exactly-once. Retrying with no backoff.

<!-- QUIZ-START -->

---

## Quiz & Flashcards <a id="quiz-and-flashcards"></a>

> Also available as a separate file: [10-task-scheduler-quiz.md](10-task-scheduler-quiz.md). All topics together: [00-all-topics-quiz.md](00-all-topics-quiz.md). Click each item to reveal the answer.

### Flashcards

<details><summary><b>1.</b> What is the difference between a Task and a Job?</summary>

A Task is a reusable piece of work, like "send an email", and says what to do. A Job is one concrete use of a task that bundles the task, the schedule and the parameters.

</details>

<details><summary><b>2.</b> What are the two core functional requirements?</summary>

Users can schedule jobs to run immediately, at a future date, or on a recurring schedule. Users can monitor the status of their jobs.

</details>

<details><summary><b>3.</b> What are the four core non-functional requirements?</summary>

High availability (over consistency), run jobs within 2 seconds of their scheduled time, scale to 10k jobs per second, and at-least-once execution.

</details>

<details><summary><b>4.</b> Roughly how many executions per day and how much history does 10k jobs per second produce?</summary>

About 864 million executions a day. At around 500 bytes per record, that is roughly 400 GB of execution history per day.

</details>

<details><summary><b>5.</b> Why split data into a Jobs table and an Executions table?</summary>

Jobs holds one definition per job, while Executions holds one row per run with its status and attempts. A single Jobs table with `next_run_time` can't keep a history of runs and can't answer "what's due now?" without a scan.

</details>

<details><summary><b>6.</b> How is the Executions table keyed?</summary>

Partition key is a time bucket (for example the start of the hour), and the sort key is `execution_time#job_id`. This makes "what's due between 10:00 and 10:05?" a fast range read inside one partition.

</details>

<details><summary><b>7.</b> Why add `#job_id` to the Executions sort key?</summary>

So two jobs scheduled for the same second don't overwrite each other.

</details>

<details><summary><b>8.</b> How does `GET /jobs` find a user's jobs efficiently?</summary>

A Global Secondary Index on Executions keyed by `user_id` and sorted by `execution_time`. Without it, the lookup would scan every time bucket.

</details>

<details><summary><b>9.</b> Where should the user ID for an API call come from?</summary>

From the session or JWT, never from a `userId` field in the body or query string. Otherwise anyone could read someone else's jobs.

</details>

<details><summary><b>10.</b> What does a CRON expression like `0 10 * * *` mean, and how is a one-off job scheduled?</summary>

`0 10 * * *` means every day at 10:00. A one-off job uses a timestamp instead, and "run now" is just the current timestamp.

</details>

<details><summary><b>11.</b> Who creates the next Execution for a recurring job?</summary>

The Worker. After running the job, it calculates the next run time from the CRON expression and writes the next Execution row.

</details>

<details><summary><b>12.</b> What are the slow and fast layers in two-layer scheduling?</summary>

The slow layer is the Watcher reading executions due in the next 5 minutes from the database every 5 minutes. The fast layer handles precise timing, either a Redis sorted set (good) or SQS delayed delivery (great).

</details>

<details><summary><b>13.</b> Why must the Watcher's window be shorter than 15 minutes when using SQS?</summary>

SQS delayed delivery maxes out at 15 minutes. Anything further out has to stay in the database until a later Watcher run.

</details>

<details><summary><b>14.</b> What data structures sit under a Redis sorted set?</summary>

A hash table to find a member fast, plus a skip list (a linked list with express lanes) that keeps items sorted and makes range reads cheap.

</details>

<details><summary><b>15.</b> What is the difference between visible and invisible failures?</summary>

Visible failures are errors the worker sees, like an exception or timeout, so it can retry. Invisible failures are crashes, dead machines or network drops where nobody tells us anything and the job just stops.

</details>

<details><summary><b>16.</b> How are visible failures retried?</summary>

The worker increments `attempt` and requeues the job with exponential backoff (1 s, 2 s, 4 s, 8 s...). After the maximum number of attempts, it marks the execution FAILED.

</details>

<details><summary><b>17.</b> What visibility timeout and heartbeat values does the design use?</summary>

A visibility timeout of about 30 seconds, extended by the worker roughly every 15 seconds while the job is still running.

</details>

<details><summary><b>18.</b> What is write sharding in this design?</summary>

Adding a small random suffix to the hourly time bucket (for example `#0` to `#15`) so one hour's jobs spread across partitions. The Watcher then queries all suffixes in parallel.

</details>

<details><summary><b>19.</b> What are the execution statuses in the lifecycle?</summary>

PENDING, QUEUED, IN_PROGRESS, then COMPLETED or FAILED, with RETRYING in between when a task fails but has attempts left.

</details>

<details><summary><b>20.</b> Why not just use cron on one machine?</summary>

One machine is a single point of failure, can't keep up with 10k jobs per second, and has no retry, history or status tracking.

</details>

### Quiz

**1. Which database fits the Jobs and Executions tables best in this design?**

- A) A relational database, because we need many joins
- B) A key-value store like DynamoDB
- C) A graph database
- D) An in-memory cache only

<details><summary>Answer</summary>

**B.** We need fast writes and simple key and range lookups, not joins, so DynamoDB fits well. A relational database is not required because the access patterns don't depend on joins.

</details>

**2. What is the main problem with the "bad" solution of polling the database every second?**

- A) It can't handle recurring jobs
- B) It breaks the GSI
- C) It needs Redis to work
- D) The database answers the same heavy range query nonstop, and any slowdown makes jobs late

<details><summary>Answer</summary>

**D.** Each query reads thousands of rows and isn't instant, so the 2-second target is missed. Adding more Watchers just adds more queries on the same partition, so it doesn't solve the problem.

</details>

**3. Why is SQS delayed delivery rated "great" compared with a Redis sorted set?**

- A) There's no polling loop of our own and no in-memory store to keep alive; SQS is managed and replicated
- B) SQS supports delays of up to 24 hours
- C) Redis can't sort by score
- D) SQS guarantees exactly-once delivery

<details><summary>Answer</summary>

**A.** SQS does the waiting for us and scales beyond 10k messages per second. Redis works but needs persistence, replicas and coordination between pollers; and SQS delays only go up to 15 minutes, not 24 hours.

</details>

**4. In the Redis sorted set solution, how do we stop two pollers from enqueueing the same job?**

- A) Use a GSI on the sorted set
- B) Run only one Redis replica
- C) Only the poller whose `ZREM` actually removes the member gets to enqueue it (or use a Lua script)
- D) Poll every 5 minutes instead of every 100 ms

<details><summary>Answer</summary>

**C.** `ZREM` acts as the claim check, so only one poller wins. Running a single replica doesn't stop multiple pollers from reading the same member.

</details>

**5. A user creates a job due in 2 minutes. The Watcher just ran and won't run again for 5 minutes. What happens in the great design?**

- A) The job waits for the next Watcher run and is late
- B) The Job Service sends it straight to SQS with the right delay
- C) The worker polls the Jobs table for it
- D) The job is rejected

<details><summary>Answer</summary>

**B.** Jobs due within the current window skip the slow layer and go straight to the queue. Waiting for the next Watcher run would break the 2-second requirement.

</details>

**6. Interviewer asks: "The Job Service enqueued a job directly, and the Watcher's next query also found it. How do you avoid sending it twice?"**

- A) Mark the execution QUEUED with a conditional write before enqueueing, and have the Watcher skip anything already queued
- B) Shorten the Watcher window to 1 second
- C) Switch from SQS to Kafka
- D) Delete the Execution row once it is enqueued

<details><summary>Answer</summary>

**A.** The conditional QUEUED write blocks most duplicates, and idempotency handles anything that slips through. Deleting the row would lose status tracking and history.

</details>

**7. Why are Lambda workers only "good" and not "great" for this system?**

- A) Lambda can't read from SQS
- B) Lambda doesn't scale with the queue
- C) Lambda can't update DynamoDB
- D) Cold starts add latency, there's a 15-minute run limit, and per-invocation cost is high at a steady 10k jobs per second

<details><summary>Answer</summary>

**D.** Those three issues make long-lived containers that autoscale on queue depth the better fit. Lambda actually scales instantly with the queue, so scaling isn't its weakness.

</details>

**8. What is the main trade-off of containers that autoscale on queue depth?**

- A) They can't run recurring jobs
- B) They only work with Kafka
- C) More infrastructure to manage and scaling up takes a minute or two, so keep spare capacity
- D) They have a 15-minute maximum run time

<details><summary>Answer</summary>

**C.** Spare capacity covers sudden spikes while new containers start. The 15-minute limit belongs to Lambda, not containers.

</details>

**9. With an hourly time bucket as the partition key at 10k jobs per second, what problem appears?**

- A) The GSI stops updating
- B) A hot partition, since every job for the same hour lands on one key
- C) SQS rejects the messages
- D) CRON expressions stop parsing

<details><summary>Answer</summary>

**B.** All writes for an hour hit one partition; write sharding with a random suffix fixes it. The GSI is unrelated to this hot-partition issue.

</details>

**10. Which approach is rated "great" for handling invisible worker failures?**

- A) SQS visibility timeout with worker heartbeats
- B) Health checks that ping each worker
- C) Job leases in the database with a cleanup process
- D) Retrying immediately in a tight loop

<details><summary>Answer</summary>

**A.** SQS already does leasing: a crashed worker stops heartbeating and the message reappears. Leases (good) work but need many "still alive" writes, a cleanup process, and suffer from clock differences.

</details>

**11. Why not just set a very long visibility timeout instead of using heartbeats?**

- A) SQS doesn't allow long timeouts
- B) Long timeouts cause duplicate runs of long jobs
- C) A crashed job would wait a long time before it's retried
- D) It would break the GSI

<details><summary>Answer</summary>

**C.** Too long delays retries after a crash; too short makes long jobs run twice. A short ~30 s timeout extended every ~15 s gets both quick recovery and no early re-delivery.

</details>

**12. Which is the "great" way to make duplicate runs safe?**

- A) Ignore duplicates because they're rare
- B) Check the Execution row and skip it if COMPLETED
- C) Promise exactly-once delivery
- D) Make tasks idempotent, pass the execution ID as an idempotency key downstream, and use a conditional status update

<details><summary>Answer</summary>

**D.** Idempotent tasks make a second run harmless. Checking status first (good) still lets two workers both read "not completed" at the same moment.

</details>

**13. Why does the design choose at-least-once over exactly-once execution?**

- A) Exactly-once is cheaper but slower
- B) Exactly-once across a network isn't possible in general, so we choose "never miss" and make "twice" safe
- C) At-least-once removes the need for retries
- D) SQS only supports at-most-once

<details><summary>Answer</summary>

**B.** Missing a job is worse than running it twice, and idempotency makes duplicates safe. At-least-once still relies on retries, so it doesn't remove them.

</details>

**14. A user wants to cancel a job whose message is already in SQS. What do you do?**

- A) Pull the message back out of SQS
- B) Delete the queue
- C) Mark the Execution CANCELLED, and the worker checks status before running and skips it
- D) Restart all workers

<details><summary>Answer</summary>

**C.** We can't pull a message back out of SQS, so the worker's status check does the work. Option A isn't possible with SQS.

</details>

**15. What separates a Staff+ (E6+) answer from a Senior (E5) answer?**

- A) Driving all deep dives and spotting issues early, like hot time-bucket partitions or the direct-enqueue/Watcher overlap
- B) Just drawing a clear API and data model
- C) Going deep on exactly two deep dives with the interviewer leading
- D) Promising exactly-once execution

<details><summary>Answer</summary>

**A.** Staff+ candidates drive the conversation and weigh trade-offs from experience. A clear API and data model is the mid-level bar, and Senior goes deep on at least two deep dives.

</details>

<!-- QUIZ-END -->
