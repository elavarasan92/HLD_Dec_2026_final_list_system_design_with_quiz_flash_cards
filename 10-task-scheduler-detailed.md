# Design a Distributed Task (Job) Scheduler

> Based on the [Hello Interview Job Scheduler breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/job-scheduler) and the [video walkthrough](https://youtu.be/zl8BPH74GY4). Short version: [10-task-scheduler-recap.md](10-task-scheduler-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.
>
> The written breakdown's whiteboard images sit behind the Premium wall, so the diagrams here are rebuilt from the breakdown's outline and the video's architecture. Box names follow the components the breakdown uses: Job Service, Jobs and Executions tables, Watcher, Message Queue and Workers.

**Difficulty:** Medium

---

## Understanding the Problem

**What is a job scheduler?** It's a system that runs work for us automatically, either at a specific time or on a repeating schedule. Think of things like "send the weekly report every Monday at 9 AM", nightly cleanups, or batch processing. Airflow, cron and AWS Step Functions all live in this space.

Two words get mixed up a lot, so let's pin them down first:

- **Task**: a reusable piece of work, like "send an email". It says *what* to do, not *when*.
- **Job**: one concrete use of a task. It bundles the task, the schedule and the parameters. For example, "send an email to john@example.com at 10:00 AM on Friday".

The scheduler's whole job is simple to say: take a pile of jobs and run each one at the right time.

### Functional Requirements

**Core requirements**

1. Users should be able to schedule jobs to run **immediately**, at a **future date**, or on a **recurring schedule** (for example "every day at 10:00 AM").
2. Users should be able to **monitor the status** of their jobs.

**Below the line (out of scope)**

- Cancelling or rescheduling jobs.

*(extra)* Good clarifying questions to ask up front:

- What does a job actually run? Assume small, self-contained pieces of code that finish in seconds or minutes, not multi-hour pipelines.
- Do jobs depend on each other (job B runs after job A)? Assume no. DAGs are a nice follow-up, not the core.
- How precise does "on time" need to be? This leads straight into the latency requirement below.

### Non-Functional Requirements

This is a good moment to ask about scale. A typical answer from the interviewer: the system needs to run about **10k jobs per second**.

**Core requirements**

1. The system should be **highly available**. We'd rather keep scheduling and running jobs than be perfectly consistent everywhere.
2. The system should run jobs **within 2 seconds** of their scheduled time.
3. The system should **scale to 10k jobs per second**.
4. The system should guarantee **at-least-once execution**. A job may run twice in rare cases, but it must never be silently skipped.

**Below the line (out of scope)**

- Security, sandboxing of user code and access control.
- CI/CD and deploying new task code.

*(extra)* Notice the tension in requirement 4. "At least once" is much easier to build than "exactly once". It means we'll lean on the jobs themselves being safe to run twice. We'll come back to that in the deep dives.

### Back-of-the-envelope numbers *(extra)*

- **10k jobs per second** is about **864 million executions a day**.
- If each execution record is around 500 bytes, that's roughly **400 GB of execution history per day**. Storage grows fast, so we'll want old records to move somewhere cheaper.
- The read pattern that matters most is "which jobs are due in the next few seconds?". It's a time-range query over a huge table, and it runs constantly. That's the query we need to design the data model around.

---

## The Set Up

### Planning the Approach

Same plan as any product-style question. Build one functional requirement at a time, get the basic flow working, then use the non-functional requirements to choose the deep dives. Here the three deep dives line up almost one-to-one with the non-functional list: the 2-second precision, the 10k-per-second scale, and at-least-once execution.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| Data flow | ~2 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

### Core Entities

1. **Task**: the reusable unit of work, such as "send email" or "resize image". Holds the code (or a reference to it).
2. **Job**: one instance of a task. The task to run, the schedule and the parameters.
3. **Schedule**: when the job runs. Either a single point in time or a **CRON expression** for recurring jobs. A CRON expression is a short string like `0 10 * * *` that means "every day at 10:00".
4. **User**: whoever created the job. Needed so users can look up their own jobs.

### API

**Schedule a job.** The user tells us which task to run, when, and with which parameters. We use POST because we create a Job.

```text
POST /jobs -> { jobId }
Body: {
  taskId: "send_email",
  schedule: "0 10 * * *",
  parameters: { to: "john@example.com", subject: "Daily report" }
}
```

For a one-off job, `schedule` is a timestamp instead of a CRON expression. "Run now" is just a timestamp of right now.

**Check job status.** The user lists their jobs, optionally filtered by status or time window.

```text
GET /jobs?status={status}&startTime={startTime}&endTime={endTime} -> Job[]
```

> **Don't trust the client.** The user comes from the session or JWT, not from a `userId` field in the body or query string. Otherwise anyone could read someone else's jobs.

*(extra)* Add an `Idempotency-Key` header on `POST /jobs` so a retried request doesn't schedule the same job twice.

### Data Flow

Before drawing boxes, it helps to say the life of a job in plain words:

1. A user schedules a job and we store it.
2. When the job's time comes, the system picks it up and hands it to a worker.
3. The worker runs it and records the result.
4. If the job is recurring, we work out the next run time and schedule that one too.

---

## High-Level Design

### 1) Users can schedule jobs immediately, at a future date, or on a recurring schedule

The first instinct is a single **Jobs** table with a `next_run_time` column. That breaks down quickly. A recurring job runs many times, and we want a record of each run, its status and its attempts. One row per job can't hold that. And our hottest query is "what's due in the next few seconds?", which a jobs table keyed by `job_id` can't answer without scanning everything.

So we split the data into two tables:

- **Jobs** holds the definition: what to run, the schedule and the parameters. One row per job.
- **Executions** holds each individual run: when it should happen, its status and how many attempts it took. One row per run.

The trick is how we key Executions. We partition by a **time bucket**, for example the start of the hour, and sort by execution time plus job ID. Now "everything due between 10:00:00 and 10:05:00" is a fast range read inside one partition instead of a full table scan.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    JS["Job Service<br/>- Creates jobs<br/>- Creates first execution"]
    W["Watcher<br/>- Queries for jobs due<br/>in the next few seconds"]
    Q[["Message Queue"]]
    WK["Workers<br/>- Execute jobs<br/>- Update status"]
    subgraph DB["DB"]
        JOBS["Jobs<br/>- job_id (PK)<br/>- user_id<br/>- task_id<br/>- schedule<br/>- parameters"]
        EXEC["Executions<br/>- time_bucket (PK)<br/>- execution_time-job_id (SK)<br/>- job_id<br/>- user_id<br/>- status<br/>- attempt"]
    end
    C -->|"POST /jobs"| JS
    JS --> DB
    W -->|"query upcoming executions"| DB
    W -->|"enqueue due jobs"| Q
    Q --> WK
    WK -->|"update status"| DB
```

The components:

1. **Job Service**: takes `POST /jobs`, writes the Job and its first Execution.
2. **Database**: holds the Jobs and Executions tables. A key-value store like **DynamoDB** fits well, since we need fast writes and simple key and range lookups, not joins.
3. **Watcher**: a small service that keeps asking the database "what's due right now?" and pushes those jobs onto a queue.
4. **Message Queue**: a buffer between "it's time" and "a worker is free". It lets us add workers without changing anything else.
5. **Workers**: pull jobs from the queue, run them, and write the outcome back to the Executions table.

How it works:

1. The user calls `POST /jobs`. The Job Service saves the Job row.
2. It works out the first run time (now, the given date, or the next time the CRON expression fires) and writes an Execution row with status **PENDING** in the matching time bucket.
3. The Watcher polls the Executions table every few seconds for runs that are due.
4. It puts each due run on the Message Queue and marks it **QUEUED**.
5. A Worker takes the message, marks the execution **IN_PROGRESS**, runs the task, and then marks it **COMPLETED** or **FAILED**.
6. For recurring jobs, the Worker calculates the next run time from the CRON expression and writes the next Execution row. That way each run schedules the one after it.

*(extra)* A concrete key layout:

```text
Jobs        PK = job_id
Executions  PK = time_bucket            e.g. 1798000800  (start of the hour)
            SK = execution_time#job_id  e.g. 1798001130#job_123
```

The `#job_id` suffix keeps two jobs scheduled for the same second from overwriting each other.

### 2) Users can monitor the status of their jobs

Our Executions table is keyed by time, which is great for the Watcher but useless for "show me *my* jobs". Looking up by user would mean scanning every time bucket.

The fix is a **Global Secondary Index (GSI)** on Executions. A GSI is a second copy of the table, kept in sync by the database, but keyed differently. We key it by `user_id`, sorted by `execution_time`. Now `GET /jobs` is a single, cheap query.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    JS["Job Service<br/>- Creates jobs<br/>- Queries job status"]
    W["Watcher<br/>- Queries for jobs due<br/>in the next few seconds"]
    Q[["Message Queue"]]
    WK["Workers<br/>- Execute jobs<br/>- Update status"]
    subgraph DB["DB"]
        JOBS["Jobs<br/>- job_id (PK)<br/>- user_id<br/>- task_id<br/>- schedule<br/>- parameters"]
        EXEC["Executions<br/>- time_bucket (PK)<br/>- execution_time-job_id (SK)<br/>- job_id<br/>- user_id<br/>- status<br/>- attempt"]
        GSI["GSI on Executions<br/>- user_id (PK)<br/>- execution_time (SK)"]
    end
    C -->|"POST /jobs<br/>GET /jobs"| JS
    JS --> DB
    W -->|"query upcoming executions"| DB
    W -->|"enqueue due jobs"| Q
    Q --> WK
    WK -->|"update status"| DB
```

How it works:

1. The user calls `GET /jobs?status=FAILED`.
2. The Job Service takes the user ID from the auth token and queries the GSI by `user_id`, newest first.
3. It filters by status and time range and returns the matching executions, joined with the job definition from the Jobs table if needed.

*(extra)* GSIs are updated asynchronously, so a status change can take a moment to show up. That's fine here. Users checking a dashboard don't need millisecond freshness, and it matches our "availability over consistency" choice.

This design works for a demo. But polling the database every few seconds won't hit 2 seconds of precision at 10k jobs per second, and a worker that crashes mid-job just loses it. The deep dives fix that.

---

## Potential Deep Dives

### 1) How do we run jobs within 2 seconds of their scheduled time?

Our Watcher polls the database. To hit 2 seconds, it has to poll roughly every second. At 10k jobs per second, that's a heavy range query hammering the database nonstop, and the query itself takes time. Add the time to enqueue and for a worker to pick it up, and we blow past 2 seconds.

#### Bad solution: poll the database more often

**Approach.** Keep the current design and have the Watcher query the Executions table every second or so.

**Challenges.** The database spends most of its effort answering the same question over and over. Each query has to read thousands of rows, so it isn't instant, and any slowdown pushes jobs late. More Watchers to share the load just means more queries on the same partition.

#### Good solution: two-layer scheduling with an in-memory sorted set (Redis)

**Approach.** Split the work into a slow layer and a fast layer.

- **Slow layer.** Every few minutes (say every 5), the Watcher reads all executions due in the next 5 minutes from the database. That's one cheap query instead of hundreds.
- **Fast layer.** It loads them into a **Redis sorted set**, where each member is an execution ID and the score is its run time. A sorted set keeps members ordered by score, so "what's due now?" is just "give me everything with a score up to now". Redis answers that in well under a millisecond.

The video spends a good chunk of time on this structure. Under the hood, a Redis sorted set combines a hash table (find a member fast) with a **skip list** (a linked list with express lanes, which keeps items sorted and makes range reads cheap).

```text
# load a job due at 10:05:30
ZADD due_jobs 1798001130 exec:job_123

# a poller runs every ~100 ms and grabs what's due
ZRANGEBYSCORE due_jobs 0 <now> LIMIT 0 500
ZREM due_jobs exec:job_123     # only the poller that removes it gets to enqueue it
```

New jobs that are due within the current 5-minute window skip the slow layer. The Job Service writes them straight into Redis.

**Challenges.** Redis now holds the near-term schedule in memory, so we need persistence and replicas, or a crash loses the next 5 minutes of jobs. We also need a small polling loop, and several pollers must not pick the same job (the `ZREM` check, or a Lua script, handles that). It works, but we're running and coordinating our own scheduling layer.

#### Great solution: two-layer scheduling with a delayed message queue (SQS)

**Approach.** Same two layers, but let the queue do the waiting for us. **Amazon SQS** supports **delayed delivery**: you put a message on the queue with a delay (up to 15 minutes), and it stays invisible until the delay passes. Then a worker can grab it.

1. Every 5 minutes, the Watcher reads executions due in the next 5 minutes.
2. For each one, it sends a message to SQS with a delay equal to "run time minus now".
3. SQS makes each message visible right at its run time, and a worker picks it up.
4. When a user creates a job that's due within the current window, the Job Service sends it straight to SQS with the right delay, so it doesn't wait for the next Watcher run.

There's no polling loop of our own and no in-memory store to keep alive. SQS is managed, replicated and already scales far beyond 10k messages per second.

**Challenges.** Delays max out at 15 minutes, so the database still owns anything further out. That's why the Watcher's window is shorter than 15 minutes. Timing is very good but not perfect to the millisecond, which is fine for a 2-second target.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    JS["Job Service"]
    W["Watcher<br/>- Every 5 min, queries jobs<br/>due in the next 5 min"]
    DB[("DB<br/>- Jobs<br/>- Executions")]
    Q[["Message Queue<br/>- SQS<br/>- delayed delivery"]]
    WK["Workers"]
    JS -->|"store job"| DB
    JS -->|"due within 5 min:<br/>enqueue with delay"| Q
    W -->|"query next 5 min"| DB
    W -->|"enqueue with delay"| Q
    Q --> WK
```

*(extra)* Watch the edge between the two paths. If the Job Service enqueues a job directly and the Watcher's next query also finds it, it will be sent twice. Marking the execution **QUEUED** with a conditional write before enqueueing, and having the Watcher skip anything already queued, avoids most duplicates. Anything that slips through is handled by idempotency (deep dive 3).

### 2) How do we scale to 10k jobs per second?

There are three places that can bottleneck: creating jobs, the queue, and the workers.

**Job creation.** The Job Service is stateless, so we just run more instances behind a load balancer. DynamoDB scales writes by spreading them across partitions.

*(extra)* One catch: with an hourly `time_bucket` as the partition key, every job for the same hour lands on the same partition. At 10k per second that's a hot partition. Add a small random suffix to the bucket (for example `1798000800#0` to `1798000800#15`), and have the Watcher query all the suffixes in parallel. This is called **write sharding**.

**The queue.** SQS scales on its own. If you prefer Kafka, partition the topic and add consumers, but you lose delayed delivery and have to rebuild it.

**The workers.** This is where the real compute goes.

#### Good solution: serverless functions (AWS Lambda)

**Approach.** Each message triggers a Lambda function. No servers to manage, and it scales instantly with the queue.

**Challenges.** Cold starts add latency, which hurts the 2-second target. Lambdas have a maximum run time (15 minutes). And for a steady load of 10k jobs per second, paying per invocation is expensive compared with servers that stay busy all day.

#### Great solution: containers that autoscale on queue depth

**Approach.** Run workers as long-lived containers (ECS or Kubernetes). Each one pulls messages in a loop. We watch the number of messages waiting in the queue and add containers when it grows, remove them when it shrinks.

**Challenges.** We manage more infrastructure, and scaling up takes a minute or two. Keep a little spare capacity so a sudden spike doesn't make jobs late while new containers start.

**Old data.** Execution history grows by hundreds of GB a day. *(extra)* Use DynamoDB's TTL to expire old execution rows after, say, 30 days, and stream them to cheap storage (S3) first if users need long-term history.

### 3) How do we guarantee at-least-once execution?

A job can fail in two very different ways, and we handle them differently.

- **Visible failures.** The task throws an error, times out calling an API, or returns a bad result. The worker is still alive and knows it failed.
- **Invisible failures.** The worker crashes, the machine dies, or the network drops. Nobody tells us anything. The job just stops.

**Visible failures** are the easy part. The worker catches the error, increments `attempt` on the Execution, and puts the job back on the queue with a delay that grows each time: 1 second, then 2, 4, 8 and so on. This is **exponential backoff**, and it keeps us from hammering a broken downstream service. After a maximum number of attempts, mark it **FAILED** and stop.

**Invisible failures** need more thought.

#### Bad solution: health checks on workers

**Approach.** A monitor pings each worker. If a worker stops responding, we find the jobs it was running and requeue them.

**Challenges.** We need to know which worker had which job, which means more state to track. A worker can also be "healthy" but stuck on one job forever. And the monitor itself can fail.

#### Good solution: job leases

**Approach.** When a worker takes a job, it writes a **lease** in the database: "worker 7 owns this job until 10:05:30". It renews the lease while it works. A separate process looks for expired leases and requeues those jobs.

**Challenges.** Lots of writes just to say "still alive", plus a cleanup process to build and run. Clock differences between machines can make leases expire early or late.

#### Great solution: SQS visibility timeout with heartbeats

**Approach.** SQS already does leasing for us. When a worker receives a message, SQS hides it from everyone else for a **visibility timeout**. If the worker deletes the message before the timeout, it's done. If the worker crashes, the timeout passes, the message reappears, and another worker picks it up. No extra tables, no cleanup job.

The question is how long the timeout should be. Too short and long jobs get picked up twice while still running. Too long and a crashed job waits ages to be retried. So we set it short, around **30 seconds**, and the worker **extends it every 15 seconds or so** while it's still working. That's the heartbeat. A crash stops the heartbeats, and the job is back on the queue within 30 seconds.

**Challenges.** Workers need a background thread for the heartbeat. And it can still happen that a job ran fully, but the worker died before deleting the message. Then the job runs again. That's at-least-once, by design.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    Q[["Message Queue<br/>- SQS<br/>- visibility timeout 30s"]]
    WK["Workers<br/>- Extend visibility every 15s<br/>- Delete message when done"]
    DB[("DB<br/>- Executions<br/>- status, attempt")]
    Q -->|"receive (message hidden)"| WK
    WK -->|"heartbeat: extend timeout"| Q
    WK -->|"update status / attempt"| DB
    WK -->|"retry with backoff"| Q
```

#### Making duplicate runs safe: idempotency

At-least-once means some jobs will run twice. So the last piece is making that harmless.

- **Bad:** do nothing and hope duplicates are rare. One duplicate "charge the customer" job is one too many.
- **Good:** before running, the worker checks the Execution row. If it's already **COMPLETED**, skip it. This catches most duplicates, but two workers can still both read "not completed" at the same moment.
- **Great:** design the tasks themselves to be **idempotent**, meaning running them twice has the same effect as running them once. Pass the execution ID as an idempotency key to downstream services ("send email with key exec_123"), so they can ignore repeats. Combine that with a conditional status update (`set IN_PROGRESS only if status is QUEUED`) to stop most races before they start.

*(extra)* Duplicates and missed runs are the real trade-off. Exactly-once across a network isn't possible in general, so we choose "never miss" and make "twice" safe.

### 4) How do we scale the storage layer? *(extra)*

The video adds this as a fourth deep dive. The idea is the same as write sharding above, taken further.

- **Shard by time bucket plus a suffix** so writes and the Watcher's reads spread across many partitions.
- **Keep hot and cold data apart.** Pending and recent executions stay in the fast store. Completed history moves to cheaper storage.
- **Read replicas or the GSI** serve the status dashboard so user reads don't compete with the Watcher.

---

## Final Design

After applying the "Great" solutions, the whiteboard looks roughly like this:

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
    subgraph DB["DB (DynamoDB)"]
        JOBS["Jobs<br/>- job_id (PK)<br/>- user_id<br/>- task_id<br/>- schedule<br/>- parameters"]
        EXEC["Executions<br/>- time_bucket (PK)<br/>- execution_time-job_id (SK)<br/>- job_id<br/>- user_id<br/>- status<br/>- attempt"]
        GSI["GSI on Executions<br/>- user_id (PK)<br/>- execution_time (SK)"]
    end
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

| Component | What it does |
|---|---|
| API Gateway | Routing, authentication, rate limiting |
| Job Service | Creates jobs and their first execution, sends near-term jobs straight to the queue, serves status queries |
| DB (DynamoDB) | Jobs table for definitions, Executions table keyed by time bucket for "what's due", GSI by user for status |
| Watcher | Every 5 minutes, loads the next 5 minutes of executions into the queue with the right delay |
| Message Queue (SQS) | Delays each message until its run time, hides it while a worker runs it, brings it back if the worker dies |
| Workers | Run the task, heartbeat, retry with backoff, update status, create the next run for recurring jobs |

### The whole flow, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant U as Client
    participant JS as Job Service
    participant DB as DB
    participant W as Watcher
    participant Q as SQS
    participant WK as Worker
    U->>JS: POST /jobs (taskId, schedule, parameters)
    JS->>DB: save Job and first Execution as PENDING
    JS-->>U: jobId
    W->>DB: every 5 min, read executions due in next 5 min
    W->>DB: mark each one QUEUED (conditional write)
    W->>Q: send message with delay until run time
    Q->>WK: message becomes visible at run time
    WK->>DB: set IN_PROGRESS only if QUEUED
    loop while the task is running
        WK->>Q: extend visibility timeout
    end
    alt task succeeds
        WK->>DB: set COMPLETED
        WK->>Q: delete message
        WK->>DB: if recurring, create next Execution
    else task fails
        WK->>DB: increment attempt
        WK->>Q: re-enqueue with backoff delay
    end
```

### Execution lifecycle *(extra)*

```mermaid
stateDiagram-v2
    [*] --> PENDING: job created
    PENDING --> QUEUED: watcher or job service enqueues
    QUEUED --> IN_PROGRESS: worker picks it up
    IN_PROGRESS --> COMPLETED: task succeeds
    IN_PROGRESS --> RETRYING: task fails, attempts left
    IN_PROGRESS --> QUEUED: worker dies, message reappears
    RETRYING --> QUEUED: backoff delay passes
    IN_PROGRESS --> FAILED: no attempts left
    COMPLETED --> [*]
    FAILED --> [*]
```

---

## More Follow-up Questions *(extra)*

**How would you support cancel or reschedule?**
Update the Execution to **CANCELLED** or move it to a new time bucket. If it's already in SQS, we can't pull it back out, so the worker checks the status before running and skips anything cancelled.

**What if a job depends on another job (a DAG, like Airflow)?**
Store the dependencies on the Job. When a run completes, look up jobs waiting on it and enqueue the ones whose dependencies are now all done. For complex flows, a workflow engine like Temporal or Step Functions is the usual answer.

**How do you stop one user from flooding the system?**
Rate-limit job creation per user at the gateway, and cap how many of a user's jobs can be in progress at once. Separate queues per priority or per tenant stop a noisy user from delaying everyone else.

**Why not just use cron on one machine?**
One machine is a single point of failure, can't keep up with 10k jobs per second, and has no retry, history or status tracking.

**What happens if the Watcher crashes?**
Nothing is lost. The data is in the database. Run two Watchers, each owning a set of time-bucket suffixes, or use leader election so a standby takes over. Because enqueueing is guarded by the **QUEUED** status check, a Watcher that re-reads a window doesn't create duplicates.

**How do you handle jobs that run for hours?**
Heartbeats keep the visibility timeout alive, so the queue is fine. But long jobs should save checkpoints so a retry can resume rather than start over, and they may belong on a separate worker pool so they don't starve short jobs.

**Kafka instead of SQS?**
Kafka gives high throughput and replay, but has no per-message delay or visibility timeout. You'd rebuild both yourself (for example with the Redis sorted set from deep dive 1 and manual offset handling). SQS is the simpler fit here.

---

## What is Expected at Each Level?

**Mid-level (E4).** A clear API and data model, and a working high-level design where a job gets stored, picked up and run. Splitting jobs from executions is a strong signal. It's fine if the interviewer leads the deep dives, but you should be able to talk about retries and how to find due jobs efficiently.

**Senior (E5).** Move quickly through the basics, then go deep on at least two of: hitting the 2-second window, scaling to 10k jobs per second, and at-least-once execution. You should know the difference between visible and invisible failures, explain visibility timeouts or leases, and bring up idempotency without being asked.

**Staff+ (E6+).** Drive the conversation across all the deep dives. Spot problems early, like hot time-bucket partitions or the overlap between the direct enqueue and the Watcher. Weigh trade-offs from experience, such as containers versus Lambda for steady load, or SQS versus Kafka. The interviewer should mostly listen.

---

## Common Mistakes

- One Jobs table with a `next_run_time` column, and no separate record of each run.
- Keying the executions data so that "what's due now?" needs a full table scan.
- Polling the database every second and calling it done.
- Keeping the upcoming schedule only in one server's memory.
- Only handling errors the code throws, and forgetting that workers can simply die.
- Promising exactly-once execution.
- Retrying immediately in a tight loop instead of backing off.
- Trusting a `userId` sent by the client.
- *(extra)* Ignoring the hot partition when every job for the same hour shares one key.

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
