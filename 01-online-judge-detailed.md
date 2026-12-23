# Design an Online Judge (LeetCode)

> Based on the [Hello Interview LeetCode breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/leetcode) and the [video walkthrough](https://youtu.be/1xHADtekTNg). Short version: [01-online-judge-recap.md](01-online-judge-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Medium

---

## Understanding the Problem

**What is LeetCode?** LeetCode is a site where engineers practise for coding interviews. It has a large library of problems from easy to hard. You pick one, write a solution in the browser, submit it, and find out whether it passes the hidden test cases. It also runs timed coding competitions with a public leaderboard.

There's one client, a **web app with a code editor**, talking to our backend.

### Functional Requirements

Start by agreeing on what we're building. For a user-facing product like this, functional requirements are the "Users should be able to..." statements. Pick the top few and park everything else "below the line".

**Core requirements**

1. Users should be able to view a list of coding problems.
2. Users should be able to view a single problem and write a solution in one of several languages.
3. Users should be able to submit their solution and get feedback quickly.
4. Users should be able to view a live leaderboard during a competition.

**Below the line (out of scope)**

- User authentication.
- User profiles.
- Payments.
- User analytics.
- Social features.

We'll assume users are already logged in and that their user ID lives in the session or JWT. That's a safe assumption for most system design questions.

*(extra)* Good clarifying questions to ask up front:

- Is there a difference between "Run" (try a few sample tests) and "Submit" (run all hidden tests)? Assume we only design Submit. Run is the same path with fewer tests.
- How many languages? A handful of popular ones (Python, Java, JavaScript, C++), with room to add more.
- How big are competitions? Up to 100k people in one contest.

### Non-Functional Requirements

Non-functional requirements are the "The system should..." statements. They describe qualities, not features, and they drive the deep dives later.

**Core requirements**

1. The system should favour **availability over consistency**. If the leaderboard is a few seconds behind, nobody gets hurt.
2. The system should run user code with **isolation and security**. Strangers are sending us code to execute, so we treat every submission as hostile.
3. The system should return submission results **within 5 seconds**.
4. The system should **scale to competitions with 100,000 users**.

**Below the line (out of scope)**

- Fault tolerance.
- Secure transactions for purchases.
- Testing and easy deploys (CI/CD).
- Regular backups.

One thing to keep in mind the whole way through: LeetCode is **small**. A few hundred thousand users and roughly 4,000 problems. Most interview questions are about billions of anything. This one isn't, and a good answer stays simple because of that.

### Back-of-the-envelope numbers *(extra)*

The headline compute math below comes from the source's scaling deep dive. The rest is rough framing.

- **Problems:** about 4,000. Even with long descriptions, code stubs for every language and test cases, that's a few gigabytes at most. It fits in one database and would fit in a cache.
- **Peak submissions:** imagine a competition where **10,000 submissions** land at roughly the same time.
- **Test cases:** about **100 per submission**, at a conservative **100 ms each** (most finish in 10 to 50 ms). That's up to 10 seconds for one submission in the worst case.
- **Total work:** 10,000 submissions times 100 tests is **1 million test runs**, or about **100,000 CPU-seconds**. To clear that in one minute we'd need about **1,667 cores**.

So storage and API traffic are easy. The hard part is **CPU for running code**, and it arrives in bursts. That's what we'll design around.

---

## The Set Up

### Planning the Approach

For product-style questions, the plan is simple. Build the design one functional requirement at a time. Once each one works, use the non-functional requirements to choose the deep dives.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

### Core Entities

We don't need every field yet. A short list is enough to keep us and the interviewer aligned.

1. **Problem**: the problem statement, its test cases and their expected outputs.
2. **Submission**: the code a user sent and the result of running it against the test cases.
3. **Leaderboard**: the ranking of users in a competition.

You can add **User** as well. Plenty of candidates do. It's implied, though, so it's fine to leave it out.

#### Data model *(extra)*

The source gives the Problem shape in detail. The rest is a reasonable starting point if the interviewer asks for columns.

```text
problems     (id, title, question, level, tags[],
              codeStubs { python, java, javascript, ... },
              testCases [ { type, input, output } ])
submissions  (id, userId, problemId, competitionId NULL, language, code,
              status: PENDING | RUNNING | PASSED | FAILED | ERROR,
              testCaseResults, runtimeMs, error NULL, submittedAt)
competitions (id, startsAt, endsAt, problemIds[])
```

A few details that help later:

- `competitionId` is optional, since most submissions are just practice.
- `status` lets the client ask "is it done yet?" once we make submissions asynchronous (Deep Dive 3).
- The leaderboard isn't really a table. It's derived from submissions, and later lives in Redis.

### API

We go through the functional requirements one by one and make sure each has at least one endpoint.

**List problems.** A simple paginated GET. There are far more problems than we'd ever show on one page.

```text
GET /problems?page=1&limit=100 -> Partial<Problem>[]
```

`Partial` is borrowed from TypeScript. It means we only return a few fields (id, title, level, maybe tags), not the full statement or code stubs. How you write this down doesn't matter, as long as the interviewer knows what you mean.

**View one problem.** The user clicked a problem in the list, so we have its ID. We return the full statement and the code stub for the chosen language.

```text
GET /problems/:id?language={language} -> Problem
```

If `language` is missing, we default to something sensible like Python.

**Submit a solution.** The user sends their code and the language. We run it against the test cases and return the result.

```text
POST /problems/:id/submit -> Submission
Body: { code, language }
```

**View the leaderboard.** Returns the ranked users for a competition, one page at a time.

```text
GET /leaderboard/:competitionId?page=1&limit=100 -> Leaderboard
```

> **Don't trust the client.** A classic red flag is passing `userId` or a timestamp in the body or query string. Anyone can change those. The user comes from the session or JWT, and timestamps like `submittedAt` are set by the server. For a competition, that timestamp decides the tie-break, so it really matters.

---

## High-Level Design

Most designs in these breakdowns use several microservices. This one doesn't need to. The system is small enough that one codebase is easy to manage, and splitting it up would add overhead without much benefit. So we'll start with a plain **client and API server** setup and only add pieces where we need them.

### 1) Users can view a list of coding problems

We need a server that reads problems from a database, handles pagination and returns a page to the client.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    API["API Server"]
    subgraph DB["Primary DB<br/>(DynamoDB)"]
        PROB["Problem<br/>- id<br/>- Description<br/>- Code Stubs<br/>- Test Cases<br/>- Metadata"]
    end
    C -->|"GET /problems"| API
    API --> DB
```

The components we need:

1. **Client**: the web app.
2. **API Server**: takes requests from the client and returns data. It has one endpoint so far. We'll add the rest as we go.
3. **Primary DB**: stores the problems. SQL or NoSQL would both work. We'll pick a NoSQL store like **DynamoDB**, because we don't need complex queries and we want to nest the test cases inside the problem document. The table needs an index that supports pagination.

A Problem document might look like this:

```text
{
  id, title, question, level, tags[],
  codeStubs: { python, javascript, typescript, ... },
  testCases: [ { type, input, output } ]
}
```

Where do code stubs come from? An admin can write them by hand, or these days an LLM can generate them for every language from a single example.

How it works:

1. The user opens the problem list. The client calls `GET /problems?page=1&limit=100`.
2. The API Server reads one page of problems from the database, keeping only the summary fields.
3. It returns the list to the client.

### 2) Users can view a problem and write a solution

Very little changes. We add one endpoint, and the client gets a code editor.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>- Simple Monaco IDE"]
    API["API Server"]
    subgraph DB["Primary DB<br/>(DynamoDB)"]
        PROB["Problem<br/>- id<br/>- Description<br/>- Code Stubs<br/>- Test Cases<br/>- Metadata"]
    end
    C -->|"GET /problems<br/>GET /problem/:id"| API
    API --> DB
```

For the editor we'll use **Monaco**, the open-source editor that powers VS Code. It runs in the browser and gives users syntax highlighting and autocomplete for free.

How it works:

1. The user clicks a problem. The client calls `GET /problems/:id?language=python`.
2. The API Server loads the problem from the database.
3. It returns the full statement and the stub for the chosen language. The client loads the stub into the Monaco editor.

### 3) Users can submit their solution and get quick feedback

This is where it gets interesting. We now have to run code that strangers wrote, against our test cases, without letting that code crash or take over our machines. There are a few ways to run it.

#### Bad solution: run the code on the API server

**Approach.** Save the code to a file on the API server, run it, and read the output. Simple, and a terrible idea.

**Challenges.**

- **Security.** Malicious code runs with our server's permissions. It could delete data, send our data somewhere else, mine cryptocurrency or launch attacks from our network.
- **Performance.** Running code eats CPU. An infinite loop or a memory leak can bring the server to its knees.
- **Isolation.** The code runs next to our API. If it crashes, the API goes down too and nobody else's request gets served.

#### Good solution: run the code in a virtual machine

**Approach.** Run each submission inside a **virtual machine (VM)** on the server. A VM is a fully separate computer simulated in software, with its own operating system. If the user's code wrecks the VM, we throw it away and start a fresh one. Our server and other users are unaffected.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>- Simple Monaco IDE"]
    API["API Server"]
    VM["VM to Run Code"]
    subgraph DB["Primary DB<br/>(DynamoDB)"]
        PROB["Problem<br/>- id<br/>- Description<br/>- Code Stubs<br/>- Test Cases<br/>- Metadata"]
    end
    C -->|"GET /problems<br/>GET /problem/:id"| API
    API --> DB
    API --> VM
```

**Challenges.** VMs are heavy and slow to start. We have to manage a pool of them carefully so we're not wasting resources, can spin new ones up fast enough, and don't leave idle VMs running and costing money.

#### Great solution: run the code in containers

**Approach.** Run the code in a **container**, for example with Docker. Containers isolate code like VMs do, but they're much lighter and start much faster. The difference in one line each:

- **VM:** runs on a hypervisor and carries a whole operating system. Strong isolation, but big and slow to boot.
- **Container:** shares the host's operating system kernel and only packages the app and its libraries. Small and fast, but slightly weaker isolation.

We build **one container image per language** (Python, Java, JavaScript and so on) with that runtime and its dependencies installed. Instead of starting something new for every submission, we reuse these containers across many submissions, which saves resources and time.

**Challenges.** Because containers share the host kernel, a badly configured one could let code escape onto the host. We need to lock them down properly and cap their resources so one submission can't starve the others. We'll cover how in Deep Dive 1.

#### Great solution: run the code in serverless functions

**Approach.** Use **serverless functions** such as AWS Lambda, one per language. The cloud provider runs them on demand and scales them up and down automatically, which suits work that's CPU heavy and bursty. A submission triggers the function for its language, the function runs the code, and returns the result.

**Challenges.** Serverless functions have **cold starts**, a delay the first time a function runs after being idle. They also have limits on memory and run time, which can hurt slow or heavy submissions.

**Our choice.** Both "great" options are fine. We'll go with **containers**. We don't expect wild swings in submission volume, and we'd rather avoid cold-start delays eating into our 5-second budget.

> Running code against many test cases can take seconds. That's the **long-running tasks** pattern: return a job ID right away and let background workers do the slow part. We start synchronous here and switch to this pattern in Deep Dive 3.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>- Simple Monaco IDE"]
    API["API Server"]
    subgraph DB["Primary DB<br/>(DynamoDB)"]
        PROB["Problem<br/>- id<br/>- Description<br/>- Code Stubs<br/>- Test Cases<br/>- Metadata"]
        SUB["Submissions<br/>- id<br/>- submittedAt<br/>- Test Case Results<br/>- Runtime<br/>- Error?"]
    end
    subgraph DOCKER["Docker Containers"]
        JAVA["Java Runtime Service"]
        PY["Python Runtime<br/>Service"]
        JS["Javascript Runtime<br/>Service"]
        XR["X Runtime Service"]
    end
    C -->|"GET /problems<br/>GET /problem/:id<br/>POST<br/>/problems/:id/submit"| API
    API --> DB
    API -->|"run code"| DOCKER
```

How it works:

1. The client calls `POST /problems/:id/submit` with the code and language.
2. The API Server sends the code to the container for that language.
3. The container runs the code against the test cases in a sandbox. It doesn't call anything outside itself. The process that manages the container starts the run (for example through Docker's exec API), waits for it to finish, and reads the output from standard output or a mounted folder.
4. The API Server saves the results as a Submission in the database and returns them to the client.

### 4) Users can view a live leaderboard for competitions

First, let's pin down what a competition is:

- It lasts **90 minutes**.
- It has **10 problems**.
- Up to **100k users** take part.
- Your score is the **number of problems solved**. Ties go to whoever finished sooner, measured from the start of the competition.

The simplest thing that works: when someone asks for the leaderboard, query all submissions for that competition, group them by user, and count the distinct problems each user solved. We count distinct problems because people often submit more than one passing solution to the same problem.

In SQL that would look like this:

```sql
SELECT userId,
       COUNT(DISTINCT problemId) AS numSolvedProblems,
       MIN(submittedAt)          AS lastSolveTime
  FROM submissions
 WHERE competitionId = :competitionId AND passed = true
 GROUP BY userId
 ORDER BY numSolvedProblems DESC, lastSolveTime ASC
```

In DynamoDB we'd add a **Global Secondary Index (GSI)** keyed on `competitionId`. A GSI is a second copy of the table organised by a different key. It lets us fetch every submission in a competition without making `competitionId` the main key, which wouldn't work because it's optional and not unique. We'd then group and sort in memory.

To keep the page fresh, the client asks again about every **5 seconds**.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>- Simple Monaco IDE"]
    API["API Server"]
    subgraph DB["Primary DB<br/>(DynamoDB)"]
        PROB["Problem<br/>- id<br/>- Description<br/>- Code Stubs<br/>- Test Cases<br/>- Metadata"]
        SUB["Submissions<br/>- id<br/>- competitionId<br/>- submittedAt<br/>- Test Case Results<br/>- Runtime<br/>- Error?"]
    end
    subgraph DOCKER["Docker Containers"]
        JAVA["Java Runtime Service"]
        PY["Python Runtime<br/>Service"]
        JS["Javascript Runtime<br/>Service"]
        XR["X Runtime Service"]
    end
    C -->|"GET /problems<br/>GET /problem/:id<br/>POST /problems/:id/submit<br/>GET /leaderboard/:compId"| API
    API --> DB
    API -->|"run code"| DOCKER
```

How it works:

1. The client calls `GET /leaderboard/:competitionId`.
2. The API Server queries the submissions for that competition, keeping only passing ones.
3. Either in the query or in memory, it ranks users by distinct problems solved, with ties going to the earliest finish.
4. It returns the leaderboard.
5. Five seconds later the client asks again.

It works, but you've probably spotted the problem. Every user in a 100k-person contest triggers a heavy query every 5 seconds. That's a lot of load on the database. We'll fix it in a deep dive.

---

## Potential Deep Dives

Now we use the non-functional requirements to harden the design. How much you lead here depends on level. At mid-level the interviewer may drive. At senior and staff, you should spot these problems yourself.

### 1) How do we keep user code isolated and secure?

Running each submission in a container is already a big step. But a container with default settings isn't a real sandbox. We tighten it in a few ways:

1. **Read-only filesystem.** Mount the code folder as read-only. Any output goes to a temporary folder that we delete shortly after the run.
2. **CPU and memory limits.** Cap what each container can use. If the code goes over, the container is killed. One greedy submission can't starve the machine.
3. **An explicit timeout.** Wrap the run in a timer, say 5 seconds, and kill it when time is up. That stops infinite loops and also protects our 5-second response target.
4. **No network access.** Turn off networking in the container so the code can't call out. On AWS, we'd use **VPC** security groups and network ACLs (firewall rules) to block all traffic in and out except what we explicitly need.
5. **No dangerous system calls.** System calls are how a program asks the operating system to do things, like open files or start processes. **seccomp** is a Linux feature that lets us allow only a short list of them, which closes most escape routes.

In the interview you don't need to explain how each of these is configured. A sentence like "Docker containers with no network, CPU and memory limits, and a timeout on every run" is usually enough. If the interviewer wants more on one point, they'll ask.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    API["API Server"]
    subgraph DOCKER["Docker Containers"]
        JAVA["Java Runtime Service"]
        PY["Python Runtime<br/>Service"]
        JS["Javascript Runtime<br/>Service"]
        XR["X Runtime Service"]
    end
    SEC["Security<br/>- Docker for isolation<br/>- Read only filesystem (writes to tmp)<br/>- CPU and memory bounds<br/>- Explicit timeout per execution<br/>- VPC for network controls<br/>- No system calls (seccomp)"]
    API -->|"run code"| DOCKER
    SEC --- DOCKER
```

*(extra)* If the interviewer pushes on "what if someone escapes the container anyway?", there are stronger sandboxes that sit between a container and a VM:

| Option | The idea in one line | Trade-off |
|---|---|---|
| Plain container + seccomp | Shared kernel, with dangerous calls blocked | Fastest, weakest wall |
| gVisor | A fake kernel in user space catches the code's system calls | Stronger wall, some slowdown |
| Firecracker microVM | A tiny VM that boots in a fraction of a second | Near-VM isolation, a bit more setup |

Also run code as a non-root user, cap the number of processes (to stop "fork bombs" that spawn processes until the machine dies), and limit output size.

### 2) How do we make the leaderboard efficient?

Our current approach queries the database every time anyone looks at the leaderboard. That won't last.

#### Bad solution: query the database on every poll

**Approach.** This is what we have now. Submissions live in the main database. Every 5 seconds each client asks for the leaderboard, and each request runs the group-and-sort query.

**Challenges.** It's a huge load on the database and gets slower as more people join. Picture 100k users each triggering a query over a big pile of submissions every 5 seconds. A relational database would cope a bit better than DynamoDB here, but it still wouldn't keep up. Expect overload and a slow, frustrating page during exactly the moments people care most.

#### Good solution: cache the leaderboard and refresh it periodically

**Approach.** Put the leaderboard in a cache such as **Redis**. A background job rebuilds it from the database every 30 seconds or so. Client polls read from the cache, never from the database.

**Challenges.** The leaderboard is only as fresh as the last rebuild, so it can be up to 30 seconds stale, and clients still have to poll to see changes. If the refresh runs too rarely, users see confusing jumps. Still, it's a big step up and would be fine for smaller contests.

#### Great solution: Redis sorted set, updated on every submission, with polling

**Approach.** Keep a live leaderboard in a **Redis sorted set**. A sorted set is a list where each member has a score, and Redis keeps it in score order at all times. So reading the top 100 is instant and needs no sorting at request time.

When a submission finishes, we write the result to the database **and** update the sorted set. The key is per competition, the member is the `userId`, and the score reflects problems solved and solve time.

```text
# after a passing submission
ZADD competition:leaderboard:{competitionId} {score} {userId}

# top N users, highest score first
ZRANGE competition:leaderboard:{competitionId} 0 N-1 REV WITHSCORES
```

(`ZREVRANGE` used to be the way to do this. Since Redis 6.2 it's deprecated in favour of `ZRANGE ... REV`.)

The endpoint can look like `GET /competitions/:competitionId/leaderboard?top=100`. When a user opens the leaderboard we send the first few pages (say the top 1,000), then fetch more as they scroll. The client keeps polling every 5 seconds.

*(extra)* One way to fit both ranking rules into one number: `score = solvedCount * 10^7 - secondsToFinish`. Solving more problems always wins, and among equal counts, the faster finish gets the higher score. Only bump the score the first time a user solves each problem.

**Why this is the right call.** It's much simpler than WebSockets and still feels close to real time. A 5-second delay is fine for a leaderboard. It takes almost all the load off the database and comfortably handles our scale.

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
    subgraph DB["Primary DB<br/>(DynamoDB)"]
        PROB["Problem<br/>- id<br/>- Description<br/>- Code Stubs<br/>- Test Cases<br/>- Metadata"]
        SUB["Submissions<br/>- id<br/>- submittedAt<br/>- Test Case Results<br/>- Runtime<br/>- Error?"]
    end
    subgraph DOCKER["Docker Containers"]
        JAVA["Java Runtime Service"]
        PY["Python Runtime<br/>Service"]
        JS["Javascript Runtime<br/>Service"]
        XR["X Runtime Service"]
    end
    SEC["Security<br/>- Docker for isolation<br/>- Read only filesystem (writes to tmp)<br/>- CPU and memory bounds<br/>- Explicit timeout per execution<br/>- VPC for network controls<br/>- No system calls (seccomp)"]
    C -->|"GET /problems<br/>GET /problem/:id<br/>POST /problems/:id/submit<br/>GET /leaderboard/:compId"| PS
    PS --> DB
    PS --> REDIS
    PS -->|"run code"| DOCKER
    SEC --- DOCKER
```

> **About WebSockets.** Many candidates reach for WebSockets to push leaderboard updates. It isn't wrong, but it's overkill here. The user base is modest and a 5-second delay is fine. Saying "I know the more complex option, and here's why we don't need it" is exactly the kind of judgement staff candidates show.

If 5 seconds turns out to be too often, we can change it. We could even poll **progressively**: every 2 seconds in the last few minutes of a contest when rankings move a lot, and every 10 seconds the rest of the time.

### 3) How do we scale to competitions with 100,000 users?

The risk is a sudden burst, for example when a contest starts or a popular problem goes viral, that overwhelms the containers running code. Honestly, 100k users isn't many. The API server scales out easily. Running code is the CPU-heavy part, so that's where we need care.

#### Bad solution: vertical scaling

**Approach.** Run the containers on a bigger machine with more CPU and memory.

**Challenges.** Do the math. At a peak of 10,000 submissions, each running about 100 test cases at up to 100 ms each, that's 1 million test runs and about 100,000 CPU-seconds. Doing it serially would take over 27 hours. To finish in a minute we'd need around **1,667 cores**, and even the biggest cloud machines top out at a few hundred. On top of that, you can't easily resize a machine on the fly, so we'd pay for a huge box that sits idle most of the time.

#### Good solution: horizontal scaling of each language's containers

**Approach.** Run many containers for each language and spread submissions across them. Use **auto-scaling** to add or remove containers based on traffic, CPU or memory. On AWS, **ECS** (the managed container service) with ECS Auto Scaling does this for us.

**Challenges.** The main risk is over-provisioning, running more containers than we need and paying for it. Cloud providers make scaling down easy, so it's a manageable risk.

#### Great solution: horizontal scaling with a queue in front

**Approach.** Same as above, plus a **queue** (for example **Amazon SQS**) between the API server and the containers. When a user submits, the server puts the submission on the queue and returns right away. Containers pull work off the queue when they're free. The queue soaks up bursts, so containers aren't flooded and no submission is lost.

When a worker has the results, it tells the server, which updates **both** the database and the Redis leaderboard.

The catch: the system is now **asynchronous**. The submit call can't return results directly anymore. So we add a new endpoint:

```text
GET /check/:id -> Submission (or "processing")
```

The client calls it about **once a second**. It looks up the submission and returns the results if they're ready, or "processing" if not.

Fun fact: this is exactly what LeetCode does. Hit submit with your browser's network tab open and you'll see the client polling until the result arrives.

Some candidates suggest WebSockets to avoid polling. That works, but it's more moving parts than we need when the poll is only once a second.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>- Simple Monaco IDE"]
    PS["Primary Server"]
    Q[["AWS SQS"]]
    W["Worker"]
    subgraph FARGATE["AWS Fargate"]
        JAVA["Java Runtime Service"]
        PY["Python Runtime<br/>Service"]
        JS["Javascript Runtime<br/>Service"]
        XR["X Runtime Service"]
    end
    REDIS[("Redis<br/>Leaderboard Sorted Set")]
    subgraph DB["Primary DB<br/>(DynamoDB)"]
        PROB["Problem"]
        SUB["Submissions"]
    end
    C -->|"POST /problems/:id/submit<br/>GET /check/:id"| PS
    PS --> Q
    Q --> W
    W --> FARGATE
    W -->|"Write Submission Data"| PS
    PS --> DB
    PS --> REDIS
```

**Challenges.** You could fairly argue this is over-engineering. At our scale we might manage without a queue, and if users must register for contests, we know when the spike is coming and can scale up ahead of time.

So why keep it? Mostly for **retries**. If a container crashes mid-run, the submission goes back on the queue and another worker picks it up. And the buffer means we won't drop submissions during a spike, even if we don't really expect one. There's no single right answer. Weighing the trade-offs out loud is what the interviewer wants.

*(extra)* Two practical details. First, a retried message means a submission can run twice, so the worker should only write results if the submission is still pending. Second, since contest load is predictable, scale the containers up a few minutes before a contest starts instead of waiting for auto-scaling to react.

### 4) How do we actually run test cases against code in any language?

This question pulls candidates out of "drawing boxes" mode and into how the thing really works.

We definitely don't want to write test cases separately for every language. That would be a maintenance nightmare. Instead, each problem has **one set of test cases** that works for every language. To make that possible we need two things:

1. **A standard way to serialise inputs and outputs** (turn them into plain data like JSON), so test cases are language-neutral.
2. **A test harness for each language.** The harness is a small program that reads the serialised input, converts it into that language's real objects, calls the user's function, and compares the result to the expected output.

Take "maximum depth of a binary tree". In Python, the user's function receives a `TreeNode`:

```python
class Solution(object):
    def maxDepth(self, root):  # root is a TreeNode
        ...
```

To run this, the container needs a `TreeNode` class sitting next to the user's code. The test cases store the tree as a list in level order (breadth-first, top to bottom, left to right, with `null` for missing children):

```text
testCases: [
  { type: "tree", input: [3,9,20,null,null,15,7], output: 3 },
  { type: "tree", input: [1,null,2],              output: 2 }
]
```

The Python harness turns `[3,9,20,null,null,15,7]` into a real `TreeNode`, calls `maxDepth`, and checks the answer is `3`. The Java harness does the same with its own `TreeNode` class. We define a serialisation format for every data structure we support (trees, linked lists, graphs and so on), and every language's harness knows how to read it.

That's why, in the final design, each runtime container comes pre-loaded with its language runtime, the test harness, and the shared data-structure classes.

*(extra)* Not every problem has a single right answer. "Return any valid ordering" or floating-point results need a small **checker** function per problem instead of a plain equality check.

---

## Final Design

After applying the deep dives, the whiteboard should look roughly like this:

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
    subgraph DB["Primary DB<br/>(DynamoDB)"]
        PROB["Problem<br/>- id<br/>- Description<br/>- Code Stubs<br/>- Test Cases<br/>- Metadata"]
        SUB["Submissions<br/>- id<br/>- submittedAt<br/>- Test Case Results<br/>- Runtime<br/>- Error?"]
    end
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

| Component | What it does |
|---|---|
| Client (Monaco editor) | Lists and shows problems, lets users write code, polls for results and the leaderboard |
| Primary Server | One simple server: problems, submissions, result checks, leaderboard reads |
| Primary DB (DynamoDB) | Problems (with test cases nested inside) and submissions. GSI on `competitionId` |
| Redis | Live leaderboard per competition as a sorted set |
| AWS SQS | Buffers submissions during spikes and allows retries if a run fails |
| Worker | Pulls submissions from the queue, runs them in the right container, reports results back |
| AWS Fargate runtime containers | One image per language with the runtime, test harness and data-structure classes. Scales out |
| Security | Read-only filesystem, CPU and memory limits, timeout, no network, seccomp |

### Submission flow, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant U as Client
    participant S as Primary Server
    participant DB as Primary DB
    participant Q as SQS
    participant W as Worker
    participant R as Runtime Container
    participant L as Redis
    U->>S: POST /problems/id/submit with code and language
    S->>DB: save Submission as PENDING
    S->>Q: enqueue submissionId
    S-->>U: submissionId
    Q->>W: deliver submission
    W->>R: run code against test cases with timeout
    R-->>W: results from stdout
    W->>S: Write Submission Data
    S->>DB: update Submission with results
    S->>L: ZADD if a new problem was solved in a competition
    loop every second until done
        U->>S: GET /check/id
        S->>DB: read Submission
        S-->>U: processing or final result
    end
```

### Submission lifecycle *(extra)*

```mermaid
stateDiagram-v2
    [*] --> PENDING: user submits
    PENDING --> RUNNING: worker picks it up
    RUNNING --> PASSED: all tests pass
    RUNNING --> FAILED: wrong answer
    RUNNING --> ERROR: compile error, crash or timeout
    RUNNING --> PENDING: container dies, message retried
    PASSED --> [*]
    FAILED --> [*]
    ERROR --> [*]
```

---

## More Follow-up Questions *(extra)*

**How is "Run" different from "Submit"?**
Same pipeline, fewer tests. "Run" uses the visible sample tests (or the user's own input) and doesn't count towards the leaderboard. It can go on a separate, lower-priority queue so it never slows down real submissions during a contest.

**How do you avoid container start-up time eating the 5-second budget?**
Keep a warm pool of idle containers per language and hand each submission to one that's already running. Recycle or reset the container after each run so nothing leaks between users.

**Compiled languages like Java and C++ take time to compile. Does that count?**
Compile once per submission, then run all test cases in the same process. Don't count compile time against the user's time limit, but do cap it so nobody submits code designed to compile forever.

**Different languages run at different speeds. Is a 2-second limit fair?**
Give each language its own time limit, for example a multiplier over the C++ limit. That's what most judges do.

**How do you stop people cheating in a contest?**
Hide test cases, rate-limit submissions per user, and run a plagiarism check after the contest that compares solutions for near-duplicates. Set `submittedAt` on the server, never from the client.

**Should the problem list be cached?**
It almost never changes, so yes. Put it behind a CDN or in a cache with a long expiry. With only about 4,000 problems this is easy, though the database can handle it too.

**What happens when the contest ends?**
Stop accepting submissions at the deadline (based on server time), let the queue drain, then freeze the leaderboard and copy the final ranking from Redis into the database for history.

**What if Redis goes down mid-contest?**
The submissions are safe in the database, so we can rebuild the sorted set from them. That's the same query we used in the simple version, run once instead of on every poll.

---

## What is Expected at Each Level?

**Mid-level (E4).** Mostly breadth (about 80% breadth, 20% depth). Clear API endpoints and data model, and a working high-level design that meets the requirements. You should understand why user code needs isolation and security, and suggest containers, VMs or serverless functions to run it. It's fine if the interviewer drives the later deep dives.

**Senior (E5).** About 60% breadth, 40% depth. Move quickly through the high-level design and spend your time on running user code safely. Compare containers, VMs and serverless functions, and justify your pick. Break out of box-drawing mode and explain how test cases actually run against code in any language.

**Staff+ (E6+).** This question is on the easier side and usually isn't asked at staff level. If it is, you should drive the whole conversation, raise problems before you're asked, and explain trade-offs clearly. Cover how test cases run and how code stays secure while still meeting the 5-second target. The ideal answer is a **simple design with no over-engineering**, plus a clear path to scale if it's ever needed.

---

## Common Mistakes

- Running user code directly on the API server.
- Treating a default container as a sandbox, with no network block, resource limits, timeout or seccomp.
- Passing `userId` or timestamps from the client.
- Rebuilding the leaderboard from the database on every poll.
- Reaching for WebSockets or a fleet of microservices when polling and one server do the job. This system is small.
- Offering "a bigger machine" as the scaling plan for code execution.
- Writing test cases separately for each language instead of one serialised set plus a harness per language.
- *(extra)* Adding a queue but forgetting the submit call is now asynchronous, so the client needs a way to fetch results.

---

## Real-World Trivia *(extra)*

Nice to drop in at senior level. Don't build your answer around it.

- **Monaco**, the editor in our client, is the same editor that powers VS Code.
- **Firecracker**, the microVM mentioned above, was built by AWS to run Lambda and Fargate workloads.
- **gVisor** was built by Google and is used to sandbox workloads in some of its cloud products.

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
