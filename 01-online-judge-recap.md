# Design an Online Judge (LeetCode): Quick Recap

> A 5-minute refresher. Full walkthrough: [01-online-judge-detailed.md](01-online-judge-detailed.md). Based on [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/leetcode) ([video](https://youtu.be/1xHADtekTNg)).

## The story in 30 seconds

This is a **small** system, so we keep it simple: one **Primary Server** and **DynamoDB**, with test cases nested inside each Problem. When a user submits code, we never run it on our server. It goes on an **SQS queue**, a **worker** picks it up and runs it in a **locked-down container** for that language (no network, CPU and memory caps, timeout, seccomp). The client **polls** `GET /check/:id` every second for the result. Competition rankings live in a **Redis sorted set** that's updated on each passing submission, and clients poll it every 5 seconds. Each problem has **one set of serialised test cases**, and every language has a **harness** that turns them into real objects.

## Requirements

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

## Numbers worth remembering

- **A few hundred thousand users, about 4,000 problems.** Small. Don't over-engineer.
- A competition is **90 minutes, 10 problems, up to 100k users**. Rank by problems solved, then by earliest finish.
- Peak of **10k submissions x ~100 tests x up to 100 ms = ~100,000 CPU-seconds**. Clearing that in a minute needs **~1,667 cores**, which is why a bigger machine won't do.
- Leaderboard poll every **5 s**. Result poll every **1 s**. Timeout per run about **5 s**.

## Entities and API

**Problem**, **Submission**, **Leaderboard**.

```text
GET  /problems?page=1&limit=100                   -> Partial<Problem>[]
GET  /problems/:id?language={language}            -> Problem
POST /problems/:id/submit    { code, language }   -> Submission
GET  /leaderboard/:competitionId?page=1&limit=100 -> Leaderboard
GET  /check/:id                                   -> Submission or "processing"
```

The last endpoint arrives in the scaling deep dive. Never trust the client: the user comes from the session or JWT, and the server sets `submittedAt`.

## High-level design, step by step

1. **List problems.** Client, then API Server, then DynamoDB. Return one page with summary fields only.
2. **View a problem.** `GET /problems/:id` returns the statement and the stub for the chosen language. The client uses the Monaco editor.
3. **Submit.** Never run code on the API server. Options are a VM (safe but heavy), a container (light and fast) or a serverless function (auto-scales but has cold starts). We pick **containers, one image per language**. The server sends the code to the right container, saves the Submission and returns the result.
4. **Leaderboard.** Simple version: query passing submissions for the competition, group by user, count distinct problems, sort, and let the client poll every 5 s. Works, but hammers the database.

## Final design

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

## Deep dives: bad, good, great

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

## Things worth saying out loud

- "This system is small, so I'll start with one server and only add pieces when a requirement forces it."
- "I'd never run user code on the API server. It goes in a container with no network, resource limits and a timeout."
- "Containers share the host kernel, so we lock them down with seccomp and a read-only filesystem."
- "A Redis sorted set keeps the leaderboard sorted all the time, so reading the top 100 is instant."
- "WebSockets would work, but polling every 5 seconds is simpler and good enough here."
- "A queue is arguably overkill at this scale. I'd still add it for retries and to buffer contest spikes."
- "We write test cases once, in a language-neutral format, and give each language a harness to read them."

## Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| "Run" vs "Submit"? | Same pipeline with sample tests only, on a lower-priority queue |
| Container start-up time? | Keep a warm pool per language and reset containers between runs |
| Fair time limits across languages? | Give each language its own limit |
| Ranking in one number? | Score = solved x a big constant, minus time to finish |
| Redis lost mid-contest? | Rebuild the sorted set from submissions in the database |
| Problem with many valid answers? | A per-problem checker instead of a plain equality check |
| Cheating? | Hidden tests, server-set timestamps, rate limits, plagiarism check afterwards |

## What's expected at each level

- **Mid-level:** clear API and data model, a working design, and knowing user code must be isolated (container, VM or serverless).
- **Senior:** move fast through the basics, then go deep on safe code execution, compare container vs VM vs serverless, and explain how test cases actually run.
- **Staff+:** rarely asked. Drive the whole conversation and land a simple design with no over-engineering but a clear path to scale.

## Red flags

Running user code on the API server. A container with default settings called a sandbox. `userId` or timestamps from the client. Querying the database on every leaderboard poll. Microservices and WebSockets for a small system. "A bigger machine" as the scaling plan. Test cases written separately per language.

<!-- QUIZ-START -->

---

## Quiz & Flashcards <a id="quiz-and-flashcards"></a>

> Also available as a separate file: [01-online-judge-quiz.md](01-online-judge-quiz.md). All topics together: [00-all-topics-quiz.md](00-all-topics-quiz.md). Click each item to reveal the answer.

### Flashcards

<details><summary><b>1.</b> What are the four core functional requirements?</summary>

Users can view a list of problems, view one problem and write a solution in several languages, submit and get quick feedback, and view a live leaderboard during a competition.

</details>

<details><summary><b>2.</b> What are the four core non-functional requirements?</summary>

Favour availability over consistency, run user code with isolation and security, return results within 5 seconds, and scale to competitions with 100,000 users.

</details>

<details><summary><b>3.</b> Why should a good answer stay simple for this problem?</summary>

LeetCode is small: a few hundred thousand users and about 4,000 problems. One server and one database are enough, so extra microservices only add overhead.

</details>

<details><summary><b>4.</b> What are the three core entities?</summary>

Problem (statement, test cases, expected outputs), Submission (the code and its results), and Leaderboard (the ranking of users in a competition). User is implied and can be left out.

</details>

<details><summary><b>5.</b> Why should `userId` and `submittedAt` never come from the client?</summary>

Anyone can change values in the body or query string. The user comes from the session or JWT, and the server sets `submittedAt`, which decides contest tie-breaks.

</details>

<details><summary><b>6.</b> What does `Partial<Problem>` mean in `GET /problems`?</summary>

The list returns only a few summary fields (id, title, level, maybe tags), not the full statement or code stubs.

</details>

<details><summary><b>7.</b> Why was DynamoDB picked as the primary database?</summary>

We don't need complex queries, and we want to nest test cases inside the problem document. SQL would also work.

</details>

<details><summary><b>8.</b> What editor does the client use, and why?</summary>

Monaco, the open-source editor behind VS Code. It runs in the browser and gives syntax highlighting and autocomplete for free.

</details>

<details><summary><b>9.</b> What is the main difference between a VM and a container?</summary>

A VM runs on a hypervisor with its own full operating system, so it is strongly isolated but heavy and slow to boot. A container shares the host kernel, so it is small and fast but slightly less isolated.

</details>

<details><summary><b>10.</b> What are the two main downsides of serverless functions for running code?</summary>

Cold starts, a delay after being idle, and limits on memory and run time that can hurt slow or heavy submissions.

</details>

<details><summary><b>11.</b> List the five ways we lock down a runtime container.</summary>

Read-only filesystem (writes go to a temp folder), CPU and memory limits, an explicit timeout (about 5 s), no network access (VPC rules), and seccomp to block dangerous system calls.

</details>

<details><summary><b>12.</b> What does seccomp do?</summary>

It is a Linux feature that allows only a short list of system calls, which closes most ways for code to escape the container.

</details>

<details><summary><b>13.</b> How is a competition defined in this design?</summary>

90 minutes, 10 problems, up to 100k users. Score is the number of problems solved, and ties go to whoever finished sooner.

</details>

<details><summary><b>14.</b> Why do we need a GSI on `competitionId` in the simple leaderboard?</summary>

It lets us fetch every submission for a competition without making `competitionId` the main key, which wouldn't work because it is optional and not unique.

</details>

<details><summary><b>15.</b> Which Redis commands update and read the leaderboard sorted set?</summary>

`ZADD competition:leaderboard:{competitionId} {score} {userId}` to update, and `ZRANGE ... 0 N-1 REV WITHSCORES` to read the top N.

</details>

<details><summary><b>16.</b> How can one number capture both ranking rules?</summary>

`score = solvedCount * 10^7 - secondsToFinish`. More solves always wins, and among equal counts the faster finish scores higher. Only bump the score the first time a user solves each problem.

</details>

<details><summary><b>17.</b> What is the peak compute math, and what does it tell us?</summary>

10,000 submissions x 100 tests x 100 ms is about 100,000 CPU-seconds, which needs about 1,667 cores to clear in a minute. CPU for running code is the hard part, not storage or API traffic.

</details>

<details><summary><b>18.</b> What new endpoint does the queue force us to add, and how is it used?</summary>

`GET /check/:id`, which returns the submission results or "processing". The client polls it about once a second.

</details>

<details><summary><b>19.</b> How do we avoid writing test cases separately for every language?</summary>

Store one set of test cases per problem in a serialised, language-neutral format, and give each language a test harness that turns that data into real objects, calls the user's function and compares the output.

</details>

<details><summary><b>20.</b> What ships inside each runtime container in the final design?</summary>

The language runtime and its dependencies, the test harness, and the shared data-structure classes (like `TreeNode`).

</details>

### Quiz

**1. Why is running user code directly on the API server a bad solution?**

- A) It makes the problem list slower to paginate.
- B) Malicious or buggy code runs with server permissions and can crash or take over the API.
- C) It forces us to use SQL instead of DynamoDB.
- D) It breaks the Monaco editor in the browser.

<details><summary>Answer</summary>

**B.** User code is hostile by default, and on the API server it can delete data, hog CPU, or crash the API for everyone. Pagination (A) has nothing to do with where code runs.

</details>

**2. Why did the design pick containers over serverless functions for running code?**

- A) Containers give stronger isolation than any VM.
- B) Serverless functions cannot run Python.
- C) Containers need no security configuration.
- D) Submission volume is fairly steady, and cold starts could eat into the 5-second budget.

<details><summary>Answer</summary>

**D.** Both are "great" options, but we don't expect wild swings and want to avoid cold-start delays. A is wrong: containers share the host kernel, so their isolation is slightly weaker than a VM's.

</details>

**3. What is the main challenge of the "good" VM solution?**

- A) VMs are heavy and slow to start, so a pool must be managed carefully to avoid waste and idle cost.
- B) VMs share the host kernel, so code can easily escape.
- C) VMs cannot run more than one language.
- D) VMs have no way to limit CPU.

<details><summary>Answer</summary>

**A.** VMs carry a full operating system, which makes them big and slow to boot. Sharing the host kernel (B) describes containers, not VMs.

</details>

**4. An interviewer says: "Is a default Docker container a real sandbox?" What is the best reply?**

- A) Yes, Docker isolates everything by default.
- B) No, so we should run code on the API server instead.
- C) No. Add a read-only filesystem, CPU and memory limits, a timeout, no network, and seccomp.
- D) No, so we must switch to bare-metal machines.

<details><summary>Answer</summary>

**C.** Containers share the host kernel, so they need to be locked down. A is a listed common mistake: treating a default container as a sandbox.

</details>

**5. Which favoured trade-off allows the leaderboard to be a few seconds behind?**

- A) Consistency over availability.
- B) Latency over throughput.
- C) Durability over performance.
- D) Availability over consistency.

<details><summary>Answer</summary>

**D.** The system favours availability over consistency because a slightly stale leaderboard hurts nobody. Choosing consistency (A) would add cost with no real benefit here.

</details>

**6. In the leaderboard deep dive, what is the "bad" solution and its main problem?**

- A) A Redis sorted set; it cannot sort by time.
- B) Running the group-and-sort query on every poll; 100k users every 5 seconds overload the database.
- C) Caching in Redis; it is always too fresh.
- D) Using WebSockets; they cannot carry rankings.

<details><summary>Answer</summary>

**B.** Each client poll triggers a heavy query over many submissions, which overloads the database exactly when people care most. The Redis sorted set (A) is the "great" option, not the bad one.

</details>

**7. What is the main drawback of the "good" leaderboard option (cache rebuilt every ~30 seconds)?**

- A) It sends every poll to the database.
- B) It requires WebSockets.
- C) The leaderboard can be up to 30 seconds stale, causing confusing jumps.
- D) Redis cannot store more than 100 users.

<details><summary>Answer</summary>

**C.** It cuts database load a lot, but data is only as fresh as the last rebuild. A is wrong because polls read from the cache, never the database.

</details>

**8. Why is a Redis sorted set the "great" leaderboard choice?**

- A) Redis keeps members in score order at all times, so reading the top N is instant, and it is updated on every passing submission.
- B) It removes the need to store submissions in the database.
- C) It pushes updates to clients over WebSockets automatically.
- D) It replaces the need for a GSI by sorting DynamoDB directly.

<details><summary>Answer</summary>

**A.** No sorting is needed at request time and the database load disappears. B is wrong: submissions are still written to the database, which also lets us rebuild Redis if it fails.

</details>

**9. A candidate wants WebSockets to push leaderboard updates. What is the best judgement?**

- A) WebSockets are required for any live leaderboard.
- B) WebSockets are wrong and will not work.
- C) Use WebSockets and also poll every second.
- D) It works but is overkill; polling every 5 seconds is simpler and good enough for this modest user base.

<details><summary>Answer</summary>

**D.** Knowing the more complex option and explaining why you don't need it shows good judgement. B is wrong: WebSockets would work, they are just unnecessary.

</details>

**10. Why is vertical scaling the "bad" plan for running code at contest peaks?**

- A) It needs a queue that bigger machines cannot use.
- B) About 1,667 cores are needed to clear the peak in a minute, beyond the biggest machines, and a big box sits idle most of the time.
- C) Bigger machines cannot run Docker.
- D) It makes the leaderboard stale.

<details><summary>Answer</summary>

**B.** The math (about 100,000 CPU-seconds) exceeds what one machine can provide, and resizing on the fly is hard. C is false; the problem is capacity and cost, not compatibility.

</details>

**11. What is the main risk of the "good" horizontal scaling with auto-scaling (ECS)?**

- A) Over-provisioning, paying for more containers than needed.
- B) Losing all submissions when a container dies.
- C) Containers can no longer be per language.
- D) The API server cannot scale out.

<details><summary>Answer</summary>

**A.** The source names over-provisioning as the main risk, and it's manageable since scaling down is easy. B is closer to the reason for adding a queue, which gives retries.

</details>

**12. After adding SQS in front of the containers, what must change on the client side?**

- A) Nothing; submit still returns results directly.
- B) The client must open a WebSocket to SQS.
- C) Submit returns right away, so the client polls `GET /check/:id` about once a second for results.
- D) The client must run the tests locally.

<details><summary>Answer</summary>

**C.** The flow is now asynchronous, so results come from a separate check endpoint. A is a listed mistake: adding a queue but forgetting the submit call no longer returns results.

</details>

**13. An interviewer says the queue is over-engineering at this scale. What is the strongest reason to keep it?**

- A) SQS makes containers start faster.
- B) Retries if a container crashes mid-run, and a buffer so no submissions are dropped during spikes.
- C) SQS stores the leaderboard.
- D) It removes the need for container security.

<details><summary>Answer</summary>

**B.** The main value is retries plus buffering. It is fair to admit it may be overkill, especially if contest spikes are known in advance, and weigh that out loud. C is wrong: the leaderboard lives in Redis.

</details>

**14. In the max-depth-of-a-binary-tree example, how is the tree stored in the test cases?**

- A) As a level-order list with `null` for missing children, e.g. `[3,9,20,null,null,15,7]`.
- B) As a separate Python `TreeNode` object for each language.
- C) As a pre-compiled Java binary.
- D) As a depth-first string of node names.

<details><summary>Answer</summary>

**A.** The tree is serialised in level order, and each language's harness turns it into a real `TreeNode`. B is the maintenance nightmare we avoid by keeping one language-neutral set of test cases.

</details>

**15. What best describes what a senior (E5) candidate is expected to show?**

- A) Mostly breadth, with the interviewer driving all deep dives.
- B) Drive the whole conversation; this question is rarely asked at their level.
- C) Only a correct API and data model.
- D) Move fast through the high-level design, compare containers, VMs and serverless, and explain how test cases actually run in any language.

<details><summary>Answer</summary>

**D.** Seniors spend their time on safe code execution and how tests really run. A describes mid-level, and B describes staff+.

</details>

<!-- QUIZ-END -->
