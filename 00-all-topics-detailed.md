# System Design Interview Notes: All Topics (Detailed)

> All 21 topics in one file. Each topic still has its own file in its folder. The short version of everything is in [00-all-topics-recap.md](00-all-topics-recap.md).

## Index <a id="index"></a>

1. [Design an Online Judge (LeetCode)](#topic-online-judge) ([own file](01-online-judge-detailed.md))
2. [Design a Web Crawler](#topic-web-crawler) ([own file](02-web-crawler-detailed.md))
3. [Design an Ad Click Aggregator](#topic-ad-click-aggregator) ([own file](03-ad-click-aggregator-detailed.md))
4. [Design Proximity Search (Nearby Places, Yelp-style)](#topic-proximity-search) ([own file](04-proximity-search-detailed.md))
5. [Design Netflix (OTT Video Streaming)](#topic-netflix) ([own file](05-netflix-detailed.md))
6. [Design an E-commerce Platform (Amazon)](#topic-ecommerce-amazon) ([own file](06-ecommerce-amazon-detailed.md))
7. [Design Google Docs (Collaborative Editing)](#topic-google-docs) ([own file](07-google-docs-detailed.md))
8. [Design WhatsApp](#topic-whatsapp) ([own file](08-whatsapp-detailed.md))
9. [Design a Distributed Cache (Redis-like)](#topic-distributed-cache) ([own file](09-distributed-cache-detailed.md))
10. [Design a Distributed Task (Job) Scheduler](#topic-task-scheduler) ([own file](10-task-scheduler-detailed.md))
11. [Design Dropbox](#topic-dropbox) ([own file](11-dropbox-detailed.md))
12. [Design a Distributed Logging System](#topic-logger-system) ([own file](12-logger-system-detailed.md))
13. [Design BookMyShow (Movie Ticket Booking)](#topic-bookmyshow) ([own file](13-bookmyshow-detailed.md))
14. [Design a Multi-Tenant SaaS Platform](#topic-multi-tenant-saas) ([own file](14-multi-tenant-saas-detailed.md))
15. [Design a News Feed (Facebook-style)](#topic-news-feed) ([own file](15-news-feed-detailed.md))
16. [Design a Notification System](#topic-notification-system) ([own file](16-notification-system-detailed.md))
17. [Design an Order Management System](#topic-order-management-system) ([own file](17-order-management-system-detailed.md))
18. [Design a Distributed Rate Limiter](#topic-rate-limiter) ([own file](18-rate-limiter-detailed.md))
19. [Design Uber](#topic-uber) ([own file](19-uber-detailed.md))
20. [Design a URL Shortener (Bitly)](#topic-url-shortener) ([own file](20-url-shortener-detailed.md))
21. [Design YouTube](#topic-youtube) ([own file](21-youtube-detailed.md))

---

## 1. Design an Online Judge (LeetCode) <a id="topic-online-judge"></a>

> Based on the [Hello Interview LeetCode breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/leetcode) and the [video walkthrough](https://youtu.be/1xHADtekTNg). Short version: [01-online-judge-recap.md](01-online-judge-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Medium

---

### Understanding the Problem

**What is LeetCode?** LeetCode is a site where engineers practise for coding interviews. It has a large library of problems from easy to hard. You pick one, write a solution in the browser, submit it, and find out whether it passes the hidden test cases. It also runs timed coding competitions with a public leaderboard.

There's one client, a **web app with a code editor**, talking to our backend.

#### Functional Requirements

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

#### Non-Functional Requirements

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

#### Back-of-the-envelope numbers *(extra)*

The headline compute math below comes from the source's scaling deep dive. The rest is rough framing.

- **Problems:** about 4,000. Even with long descriptions, code stubs for every language and test cases, that's a few gigabytes at most. It fits in one database and would fit in a cache.
- **Peak submissions:** imagine a competition where **10,000 submissions** land at roughly the same time.
- **Test cases:** about **100 per submission**, at a conservative **100 ms each** (most finish in 10 to 50 ms). That's up to 10 seconds for one submission in the worst case.
- **Total work:** 10,000 submissions times 100 tests is **1 million test runs**, or about **100,000 CPU-seconds**. To clear that in one minute we'd need about **1,667 cores**.

So storage and API traffic are easy. The hard part is **CPU for running code**, and it arrives in bursts. That's what we'll design around.

---

### The Set Up

#### Planning the Approach

For product-style questions, the plan is simple. Build the design one functional requirement at a time. Once each one works, use the non-functional requirements to choose the deep dives.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

#### Core Entities

We don't need every field yet. A short list is enough to keep us and the interviewer aligned.

1. **Problem**: the problem statement, its test cases and their expected outputs.
2. **Submission**: the code a user sent and the result of running it against the test cases.
3. **Leaderboard**: the ranking of users in a competition.

You can add **User** as well. Plenty of candidates do. It's implied, though, so it's fine to leave it out.

##### Data model *(extra)*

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

#### API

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

### High-Level Design

Most designs in these breakdowns use several microservices. This one doesn't need to. The system is small enough that one codebase is easy to manage, and splitting it up would add overhead without much benefit. So we'll start with a plain **client and API server** setup and only add pieces where we need them.

#### 1) Users can view a list of coding problems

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

#### 2) Users can view a problem and write a solution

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

#### 3) Users can submit their solution and get quick feedback

This is where it gets interesting. We now have to run code that strangers wrote, against our test cases, without letting that code crash or take over our machines. There are a few ways to run it.

##### Bad solution: run the code on the API server

**Approach.** Save the code to a file on the API server, run it, and read the output. Simple, and a terrible idea.

**Challenges.**

- **Security.** Malicious code runs with our server's permissions. It could delete data, send our data somewhere else, mine cryptocurrency or launch attacks from our network.
- **Performance.** Running code eats CPU. An infinite loop or a memory leak can bring the server to its knees.
- **Isolation.** The code runs next to our API. If it crashes, the API goes down too and nobody else's request gets served.

##### Good solution: run the code in a virtual machine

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

##### Great solution: run the code in containers

**Approach.** Run the code in a **container**, for example with Docker. Containers isolate code like VMs do, but they're much lighter and start much faster. The difference in one line each:

- **VM:** runs on a hypervisor and carries a whole operating system. Strong isolation, but big and slow to boot.
- **Container:** shares the host's operating system kernel and only packages the app and its libraries. Small and fast, but slightly weaker isolation.

We build **one container image per language** (Python, Java, JavaScript and so on) with that runtime and its dependencies installed. Instead of starting something new for every submission, we reuse these containers across many submissions, which saves resources and time.

**Challenges.** Because containers share the host kernel, a badly configured one could let code escape onto the host. We need to lock them down properly and cap their resources so one submission can't starve the others. We'll cover how in Deep Dive 1.

##### Great solution: run the code in serverless functions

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

#### 4) Users can view a live leaderboard for competitions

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

### Potential Deep Dives

Now we use the non-functional requirements to harden the design. How much you lead here depends on level. At mid-level the interviewer may drive. At senior and staff, you should spot these problems yourself.

#### 1) How do we keep user code isolated and secure?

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

#### 2) How do we make the leaderboard efficient?

Our current approach queries the database every time anyone looks at the leaderboard. That won't last.

##### Bad solution: query the database on every poll

**Approach.** This is what we have now. Submissions live in the main database. Every 5 seconds each client asks for the leaderboard, and each request runs the group-and-sort query.

**Challenges.** It's a huge load on the database and gets slower as more people join. Picture 100k users each triggering a query over a big pile of submissions every 5 seconds. A relational database would cope a bit better than DynamoDB here, but it still wouldn't keep up. Expect overload and a slow, frustrating page during exactly the moments people care most.

##### Good solution: cache the leaderboard and refresh it periodically

**Approach.** Put the leaderboard in a cache such as **Redis**. A background job rebuilds it from the database every 30 seconds or so. Client polls read from the cache, never from the database.

**Challenges.** The leaderboard is only as fresh as the last rebuild, so it can be up to 30 seconds stale, and clients still have to poll to see changes. If the refresh runs too rarely, users see confusing jumps. Still, it's a big step up and would be fine for smaller contests.

##### Great solution: Redis sorted set, updated on every submission, with polling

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

#### 3) How do we scale to competitions with 100,000 users?

The risk is a sudden burst, for example when a contest starts or a popular problem goes viral, that overwhelms the containers running code. Honestly, 100k users isn't many. The API server scales out easily. Running code is the CPU-heavy part, so that's where we need care.

##### Bad solution: vertical scaling

**Approach.** Run the containers on a bigger machine with more CPU and memory.

**Challenges.** Do the math. At a peak of 10,000 submissions, each running about 100 test cases at up to 100 ms each, that's 1 million test runs and about 100,000 CPU-seconds. Doing it serially would take over 27 hours. To finish in a minute we'd need around **1,667 cores**, and even the biggest cloud machines top out at a few hundred. On top of that, you can't easily resize a machine on the fly, so we'd pay for a huge box that sits idle most of the time.

##### Good solution: horizontal scaling of each language's containers

**Approach.** Run many containers for each language and spread submissions across them. Use **auto-scaling** to add or remove containers based on traffic, CPU or memory. On AWS, **ECS** (the managed container service) with ECS Auto Scaling does this for us.

**Challenges.** The main risk is over-provisioning, running more containers than we need and paying for it. Cloud providers make scaling down easy, so it's a manageable risk.

##### Great solution: horizontal scaling with a queue in front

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

#### 4) How do we actually run test cases against code in any language?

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

### Final Design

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

#### Submission flow, end to end *(extra)*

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

#### Submission lifecycle *(extra)*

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

### More Follow-up Questions *(extra)*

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

### What is Expected at Each Level?

**Mid-level (E4).** Mostly breadth (about 80% breadth, 20% depth). Clear API endpoints and data model, and a working high-level design that meets the requirements. You should understand why user code needs isolation and security, and suggest containers, VMs or serverless functions to run it. It's fine if the interviewer drives the later deep dives.

**Senior (E5).** About 60% breadth, 40% depth. Move quickly through the high-level design and spend your time on running user code safely. Compare containers, VMs and serverless functions, and justify your pick. Break out of box-drawing mode and explain how test cases actually run against code in any language.

**Staff+ (E6+).** This question is on the easier side and usually isn't asked at staff level. If it is, you should drive the whole conversation, raise problems before you're asked, and explain trade-offs clearly. Cover how test cases run and how code stays secure while still meeting the 5-second target. The ideal answer is a **simple design with no over-engineering**, plus a clear path to scale if it's ever needed.

---

### Common Mistakes

- Running user code directly on the API server.
- Treating a default container as a sandbox, with no network block, resource limits, timeout or seccomp.
- Passing `userId` or timestamps from the client.
- Rebuilding the leaderboard from the database on every poll.
- Reaching for WebSockets or a fleet of microservices when polling and one server do the job. This system is small.
- Offering "a bigger machine" as the scaling plan for code execution.
- Writing test cases separately for each language instead of one serialised set plus a harness per language.
- *(extra)* Adding a queue but forgetting the submit call is now asynchronous, so the client needs a way to fetch results.

---

### Real-World Trivia *(extra)*

Nice to drop in at senior level. Don't build your answer around it.

- **Monaco**, the editor in our client, is the same editor that powers VS Code.
- **Firecracker**, the microVM mentioned above, was built by AWS to run Lambda and Fargate workloads.
- **gVisor** was built by Google and is used to sandbox workloads in some of its cloud products.

[Back to index](#index)

---

## 2. Design a Web Crawler <a id="topic-web-crawler"></a>

> Based on the [Hello Interview Web Crawler breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/web-crawler) and the [video walkthrough](https://youtu.be/1xHADtekTNg). Short version: [02-web-crawler-recap.md](02-web-crawler-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Hard

---

### Understanding the Problem

**What is a web crawler?** A web crawler is a program that walks the web on its own. It downloads a page, finds the links on it, follows them to more pages, and keeps going. Search engines use crawlers to build their index. Researchers use them to collect data. Others use them to watch sites for changes.

What happens to the pages afterwards changes the design a bit. A search engine needs to index and rank pages (PageRank and friends). An AI company just wants the raw text, dumped somewhere so it can train a large language model (LLM). Either way, the interview is mostly about the crawling part: how do we crawl fast, pull out the data we need, and store it somewhere useful?

For this walkthrough we'll build a crawler that **collects text from the web to train an LLM**, the kind of thing OpenAI, Google or Meta would run before training GPT, Gemini or LLaMA.

#### Functional Requirements

This isn't a user-facing product, so there are no "Users should be able to..." statements. Instead we describe what the system must do.

**Core requirements**

1. Crawl the web starting from a given set of seed URLs.
2. Extract the text from each page and store it for later processing.

**Below the line (out of scope)**

- Actually processing the text, for example training the LLM.
- Non-text content like images and videos.
- Dynamic pages that need JavaScript to render.
- Pages behind a login.

One thing worth saying early: we can't crawl the *entire* internet. Lots of small sites sit in corners nobody links to, and we'll never find them. The goal is the vast majority of the web, not every last page. It's a normal assumption for crawlers, but a quick check with the interviewer doesn't hurt.

*(extra)* Good clarifying questions to ask up front:

- Are the seed URLs given to us? Almost always yes.
- One-time crawl or continuous re-crawling? One-time, for now.
- When is the data due? Ready for training 5 days after we start.

#### Non-Functional Requirements

Before writing these down, ask about **scale**. For a crawler, scale shapes the storage and the whole architecture.

We'll assume:

- **10 billion pages** on the web.
- An average of **2 MB per page**. That's the full transfer size including inline resources. The HTML alone is usually closer to 30 KB, but 2 MB is a safe worst case when planning bandwidth.
- The data must be ready **5 days** after we start crawling.

The source suggests not doing all the math up front. Do each calculation when it actually helps a decision. We'll do the big one in the scaling deep dive. Whatever you choose, tell the interviewer so you're on the same page.

**Core requirements**

1. **Fault tolerance.** Handle failures gracefully and resume crawling without losing progress.
2. **Politeness.** Follow `robots.txt` and don't overload anyone's servers.
3. **Efficiency.** Crawl everything in under 5 days.
4. **Scalability.** Handle 10 billion pages.

**Below the line (out of scope)**

- Security against malicious actors.
- Keeping cost within a budget.
- Legal compliance and privacy regulations.

On the whiteboard, the requirements might look like this:

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    F["Functional:<br/>- Crawl the full web starting from seed urls<br/>- Extract text data and store"]
    NF["Non-functional<br/>- Fault tolerance<br/>- Politeness<br/>- Scale to 10B pages<br/>- Efficient to crawl in 5 days"]
```

#### Back-of-the-envelope numbers *(extra)*

The source saves its estimates for the scaling deep dive. Here they are in one place so you can find the bottleneck quickly.

- **10B pages in 5 days** is about 432,000 seconds, so we need roughly **23,000 pages per second** overall.
- **10B pages times 2 MB** is about **20 PB** of transfer. Even at the more realistic 30 KB of HTML per page, the raw HTML is around 300 TB.
- With politeness capping each domain at **1 request per second**, that throughput only works because we crawl millions of different domains at the same time.

So the crawler is **I/O bound**: network bandwidth and waiting on slow servers matter far more than CPU.

---

### The Set Up

#### Planning the Approach

This isn't a product with users clicking buttons, so we won't start from a user-facing API. Instead we'll define the system's interface with the outside world (what goes in, what comes out) and then sketch the **data flow**, the steps a URL goes through. That flow becomes the scaffolding for the high-level design.

| Step | Time *(extra)* |
|---|---|
| Requirements | ~5 min |
| System interface and data flow | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

#### Core Entities *(extra)*

The source skips a formal entity list and goes straight to the data flow. If you want one, these are the things we'll end up storing:

1. **URL**: a page we know about. Its address, where its HTML and text live in blob storage, when we last crawled it, plus later a content hash and a depth.
2. **Domain**: a website. Its parsed `robots.txt` rules and when we last hit it.
3. **Raw HTML**: the page exactly as we downloaded it.
4. **Text data**: the cleaned-up text we pulled out of the HTML. This is the actual output.

#### System Interface

For data-processing questions, it helps to draw a clear line around the system: what does it receive, and what does it produce?

- **Input:** seed URLs to start crawling from.
- **Output:** text data extracted from web pages.

#### Data Flow

Here's the simple loop every URL goes through. We'll improve it as we go, but starting simple is the point.

1. Take a seed URL from the frontier and ask DNS for its IP address.
2. Fetch the HTML from the external server using that IP.
3. Extract the text from the HTML.
4. Store the text in a database.
5. Pull out any links on the page and add them to the list of URLs to crawl.
6. Repeat steps 1 to 5 until every URL is crawled.

"Frontier" is just the crawler word for the to-do list of URLs we haven't visited yet.

---

### High-Level Design

We'll build a simple system that follows the data flow above, one functional requirement at a time. It won't scale yet. That's what the deep dives are for.

#### 1) Crawl the web starting from a set of seed URLs

First we need a way to keep track of URLs to visit, and something that visits them.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    subgraph SYS["Our system"]
        FQ[["Frontier Queue"]]
        CR["Crawler<br/>- fetch webpage<br/>- extract urls"]
    end
    DNS["DNS"]
    WP["Webpage"]
    FQ --> CR
    CR --> DNS
    CR --> WP
    CR -->|"Put extracted Urls<br/>back on the queue"| FQ
```

The components we need:

1. **Frontier Queue**: the queue of URLs to crawl. It starts with the seed URLs and grows as we find new links. Kafka, Redis or SQS could all work. We'll pick one later.
2. **Crawler**: takes a URL off the queue, fetches the page and finds new URLs to add back to the queue.
3. **DNS**: turns a domain name into an IP address so the crawler can reach the server. Caching, failures and not overloading DNS are all interesting topics. We'll come back to them.
4. **Webpage**: the external server hosting the page. It's outside our system.

How it works:

1. We load the seed URLs onto the Frontier Queue.
2. A crawler takes a URL off the queue.
3. It asks DNS for the server's IP address.
4. It downloads the page from that server.
5. It finds every link on the page and puts those URLs back on the Frontier Queue.
6. Repeat.

Ask the interviewer whether the seed URLs are provided. They almost always are, but asking shows you're thinking about the whole problem. If not, start from popular search engines, news sites, social platforms and web directories.

#### 2) Extract text data from each page and store it

Now we need somewhere to put the output. We teach the crawler to extract text too, and add blob storage.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    subgraph SYS["Our system"]
        FQ[["Frontier Queue"]]
        CR["Crawler<br/>- fetch webpage<br/>- extract text<br/>- extract urls"]
        S3[("S3 Text<br/>Data")]
    end
    DNS["DNS"]
    WP["Webpage"]
    FQ --> CR
    CR --> DNS
    CR --> WP
    CR --> S3
    CR -->|"Put extracted Urls<br/>back on the queue"| FQ
```

The new component:

**S3 Text Data**: blob storage for the extracted text. S3 is cheap, durable and built to hold huge amounts of data. Google Cloud Storage or Azure Blob Storage would work just as well.

How it works:

1. The crawler takes a URL from the Frontier Queue and resolves it through DNS.
2. It fetches the HTML from the web server.
3. It pulls the text out of the HTML and writes it to S3.
4. It pulls the links out of the HTML and puts them back on the Frontier Queue.

The box labelled "Our system" marks the boundary. Everything inside is ours. Everything outside, like DNS and the web pages, belongs to someone else.

This works for a handful of pages. But one crawler is doing everything, a single failure throws away all its work, and nothing stops us from hammering a website or crawling the same page twice. Time for the deep dives.

---

### Potential Deep Dives

The plan now is to walk through the non-functional requirements one by one and fix the design for each. This is why good non-functional requirements matter so much, especially for senior candidates. If you wrote them down carefully, you won't run out of things to talk about. You just keep going until the design meets all of them.

#### 1) How do we stay fault tolerant and not lose progress?

Look at what the crawler does right now: DNS, fetching, text extraction and link extraction. Politeness and efficiency will add even more. If any one of those steps fails, we lose all the work for that URL.

The step most likely to fail is **fetching**. The web is messy. Servers go down, connections are slow, pages are huge.

So we split the crawler into a **pipeline** of smaller stages, each with its own queue in between. If a stage fails, we retry just that stage. We can also scale and tune each stage on its own.

1. **URL Fetcher (Crawler)**: downloads the HTML and saves the raw HTML to blob storage. If the fetch fails, we retry it without touching anything else.
2. **Text and URL Extraction (Parsing Worker)**: reads the HTML, extracts text and links, and puts the links back on the Frontier Queue. You could split text and link extraction into two stages, but both are simple and cheap, so keeping them together keeps the design simpler.

> When you see a data-processing question, your first instinct should be: **break it into pipelined stages**. Failures stay in one stage, retries are cheap, and each stage scales on its own.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    FQ[["Frontier Queue"]]
    CR["Crawler<br/>- fetch &store<br/>webpage"]
    DNS["DNS"]
    WP["Webpage"]
    S3[("S3 HTML<br/>Data")]
    subgraph META["URL Metadata"]
        URL["URL<br/>- id<br/>- url<br/>- s3Link<br/>- lastCrawlTime"]
    end
    PQ[["Parsing Queue"]]
    PW["Parsing Worker"]
    FQ --> CR
    CR --> DNS
    CR --> WP
    CR -->|"Save raw HTML"| S3
    CR -->|"Update URL status"| META
    CR --> PQ
    PQ -->|"Fetch s3 url"| PW
    PW -->|"1. Download HTML from S3<br/>2. Save parsed text to S3"| S3
    PW -->|"Put extracted Urls<br/>back on the queue"| FQ
```

To make this work we need a bit of state. We add a **Metadata DB** (DynamoDB is fine, PostgreSQL or MySQL would work too) with a **URL** table. For each URL it stores the S3 link to the raw HTML and the S3 link to the extracted text.

Why not just put the HTML on the queue? That's an anti-pattern. Queues aren't built for large messages, and it would be expensive. The queue message is only the **URL's id**. The worker looks up the rest in the Metadata DB.

There's a second win. Say the ML team changes their mind about text extraction and now wants image alt text included. Because parsing is its own stage and the raw HTML is saved, we just rerun the Parsing Workers. We don't have to refetch 10 billion pages, which is the expensive part.

**What if we fail to fetch a URL?**

Sites disappear, move, go down, or are just slow for a moment. So we need retries.

##### Bad solution: wait and retry with an in-memory timer

**Approach.** On failure, sleep a few seconds in memory and try again.

**Challenges.** Ignoring politeness for a moment, if the crawler dies the timer dies with it, and the URL is lost. And a site that's down now probably won't be back in a few seconds. We need something smarter, like **exponential backoff**, meaning each retry waits longer than the last (for example 1 s, 2 s, 4 s, 8 s).

##### Good solution: a Kafka retry topic with backoff

**Approach.** Kafka doesn't do retries for us, but we can build them. Failed URLs go to a separate retry topic. A separate service reads that topic and tries again with exponential backoff. Each message carries the time of its next attempt. If a consumer reads a message whose time is still in the future, it waits until then.

**Challenges.** It works, but it's a lot to build and maintain ourselves. Some services give us this nearly for free.

##### Great solution: SQS with visibility timeouts and a dead-letter queue

**Approach.** SQS has no "exponential backoff" switch, but it has the building blocks. The key one is the **visibility timeout**: when a consumer receives a message and doesn't delete it, SQS hides it and makes it visible again once the timeout runs out. The default is 30 seconds and it can go up to 12 hours.

SQS also tracks `ApproximateReceiveCount`, how many times a message has been received. After a failed fetch, we work out the next delay from that count, something like `min(base * 2^(receive_count - 1), max_timeout)`, and call `ChangeMessageVisibility` to hide the message for that long. When the time is up, a crawler picks it up again.

```text
# after a failed fetch (pseudo-code)
delay = min(base_seconds * 2 ** (receive_count - 1), max_timeout)
sqs.change_message_visibility(receipt_handle, visibility_timeout = delay)
```

**Challenges.** We don't want to retry forever. A **redrive policy** with `maxReceiveCount` moves a message to a **dead-letter queue (DLQ)** after too many failures. A DLQ is just a side queue for messages we've given up on. We'll call a site offline after **5 retries**.

**What if a crawler goes down?**

Easy: start a new one. The real question is how we avoid losing the URL it was halfway through. The answer is that the URL stays in the queue until the HTML is safely in blob storage. Both popular queues support this, in different ways.

- **Kafka** keeps messages in a log even after they're read. Each consumer tracks its position with an **offset**, and we only commit the offset after the URL has been fetched and stored. If a crawler dies, the next one starts from the last committed offset.
- **SQS** keeps a message until someone explicitly deletes it. While a crawler is working on it, the visibility timeout hides it from others. If the crawler dies, the timeout runs out and another crawler picks the message up. Once the HTML is in S3, the crawler deletes the message.

The same goes for Parsing Workers. A URL stays on the Parsing Queue until its text is saved.

Given the visibility timeout (which makes backoff easy), built-in DLQs and managed scaling, **we'll use SQS** for both queues.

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
    DNS["DNS"]
    WP["Webpage"]
    S3[("S3 HTML<br/>Data")]
    subgraph META["URL Metadata"]
        URL["URL<br/>- id<br/>- url<br/>- s3Link<br/>- lastCrawlTime"]
    end
    PQ[["Parsing Queue (SQS)"]]
    PW["Parsing Worker"]
    FQ --> CR
    CR -.->|"Retry on failure<br/>w/ backoff"| FQ
    FQ --> DLQ
    CR --> DNS
    CR --> WP
    CR -->|"Save raw HTML"| S3
    CR -->|"Update URL status"| META
    CR --> PQ
    PQ -->|"Fetch s3 url"| PW
    PW -->|"1. Download HTML from S3<br/>2. Save parsed text to S3"| S3
    PW -->|"Put extracted Urls<br/>back on the queue"| FQ
```

> There's rarely one right technology. It's about trade-offs and whether you can justify your pick. If you don't know how Kafka or SQS handle retries in detail, that's fine. Just don't choose this as the place to go deep.

#### 2) How do we stay polite and follow robots.txt?

**Politeness** means not getting in the way of the sites we crawl: don't overload their servers, don't eat their bandwidth, and follow the rules their owners set.

**robots.txt** is a file at the root of a site that tells crawlers what they may and may not do. For example:

```text
User-agent: *
Disallow: /private/
Crawl-delay: 10
```

- `User-agent` says which crawler the rules are for. `*` means everyone.
- `Disallow` lists paths we shouldn't crawl. Here, anything under `/private/`.
- `Crawl-delay` says how many seconds to wait between requests. Here, 10.

`Crawl-delay` isn't in the official standard and some big crawlers (notably Googlebot) ignore it. We'll respect it anyway, since being nice to site owners is the whole point.

So we need two things:

1. **Respect robots.txt.** Skip disallowed pages and wait the crawl delay between requests.
2. **Rate limit per domain.** The industry norm is at most **1 request per second** to any single domain.

**Respecting robots.txt**

We download each domain's `robots.txt` once and store it. You could discuss how often to refresh it, but we'll keep it simple and treat it as a one-time download.

Before crawling a page we check two things:

1. **Are we allowed?** Check the `Disallow` rules. If the page is disallowed, ack the message (remove it from the queue) and move on.
2. **How long should we wait?** That needs more state. We add a **Domain** table to the Metadata DB with the last time we crawled each domain. If we pull a URL whose domain we hit too recently, we call `ChangeMessageVisibility` to push the message back for a while.

With many crawlers in parallel, two of them could grab URLs from the same domain at once, both read the same old "last crawl time", and both go ahead. To stop that, a crawler first takes a **per-domain lock** with an atomic operation, such as a Redis `SET` with `NX` and a TTL equal to the crawl delay. If it can't get the lock, it defers the message with `ChangeMessageVisibility`.

```text
# only succeeds if nobody crawled this domain in the last 10 s
SET crawl:example.com 1 NX EX 10
```

Small but useful detail: SQS `DelaySeconds` only applies when you *send* a new message. Our messages are already in flight, so `ChangeMessageVisibility` is the right tool. It can push a message back by up to 12 hours.

Step by step:

1. Fetch the domain's `robots.txt`.
2. Parse it and store the rules in the Metadata DB.
3. When we pull a URL off the queue, look up the rules for its domain.
4. If the URL is disallowed, ack the message and move on.
5. If it's allowed, check the `Crawl-delay`.
6. If not enough time has passed since the last crawl, extend the visibility timeout to try later.
7. Otherwise crawl the page and update the domain's last crawl time.

**Rate limiting**

We also need the 1-request-per-second limit per domain. With N crawlers, in theory all N could hit the same domain at once.

So we keep a **global, per-domain rate limiter** in a shared store like Redis. Before each request, a crawler checks how many requests that domain has had in the current second, using a **sliding window** (count requests over the last second, rolling forward continuously). If the limit is hit, the crawler waits for the next second.

There's a catch. If several crawlers are all waiting, they'll all retry the moment the window resets. Only one wins, and the rest wait again, over and over. The fix is simple: **jitter**. Add a small random delay to each retry so the crawlers spread out instead of moving in lockstep.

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
    RL[("Rate<br/>limiter")]
    DNS["DNS"]
    WP["Webpage"]
    S3[("S3 HTML<br/>Data")]
    subgraph META["URL Metadata"]
        URL["URL<br/>- id<br/>- url<br/>- s3Link<br/>- lastCrawlTime"]
        DOM["Domain<br/>- domain<br/>- lastCrawlTime<br/>- robots"]
    end
    PQ[["Parsing Queue (SQS)"]]
    PW["Parsing Worker"]
    FQ --> CR
    CR -.->|"Retry on failure<br/>w/ backoff"| FQ
    FQ --> DLQ
    CR --> RL
    CR --> DNS
    CR --> WP
    CR -->|"Save raw HTML"| S3
    CR -->|"Update URL status"| META
    CR --> PQ
    PQ -->|"Fetch s3 url"| PW
    PW -->|"1. Download HTML from S3<br/>2. Save parsed text to S3"| S3
    PW -->|"Put extracted Urls<br/>back on the queue"| FQ
```

#### 3) How do we scale to 10B pages and crawl them in under 5 days?

A tip from the source: leave scaling for last. By then you've seen the whole system and know where the real bottlenecks are. If we'd scaled first, we'd have missed the Parsing Workers we added along the way.

Scale and efficiency go together, so we'll handle them together.

**How many crawler machines do we need?**

Crawling is **I/O bound**, so let's look at network bandwidth.

- A network-optimised AWS instance (like a c6in.32xlarge or c7gn.16xlarge) can do up to **200 Gbps**.
- 200 Gbps divided by 8 bits per byte, divided by 2 MB per page, is about **12,500 pages per second** per machine. That's a ceiling we won't actually reach.
- Server latency, DNS, rate limits, politeness and retries all slow us down. Let's hand-wave and say we use **30%** of the bandwidth: about **3,750 pages per second**.
- 10 billion pages divided by 3,750 per second is about 2.67 million seconds, roughly **31 days** on one machine.
- That scales linearly, so **8 machines** gets us to about **3.9 days**. Under 5 days.

"But how do we do thousands of pages per second if each domain only gets 1 request per second?" Because we crawl **millions of different domains at the same time**. Each crawler keeps thousands of connections open to different sites. Any single site sees at most one request a second, but the total is huge.

These numbers rest on a lot of assumptions. In real life you'd load test. In an interview, what matters is showing you can reason it through.

**What about the Parsing Workers?**

Their job is simpler: download HTML from S3, extract text, write it back. They just need to keep up with the crawlers. Instead of calculating how many we need, we **autoscale them on the length of the Parsing Queue**, using Lambda, ECS on Fargate or similar.

**Don't forget DNS**

DNS is an easy bottleneck to miss. Tools like `curl` resolve names for you, so it feels free. At thousands of requests per second across millions of domains, it isn't. Each new domain needs several network round trips through the DNS hierarchy. The early Mercator crawler found DNS lookups took up to **70%** of each thread's time until they built their own resolver.

If we use a third-party DNS provider, it has to handle the load. Most will raise their rate limits if you pay more, which is a fair option given the deadline. Two cheaper ideas:

1. **DNS caching.** Cache lookups in the crawlers so every URL on the same domain reuses one lookup.
2. **Multiple DNS providers.** Round-robin between several providers to spread the load and avoid hitting any one provider's limits.

The multiple-providers idea came from a staff candidate in a real interview. It's simple and practical, which is exactly what makes it a strong answer.

**Efficiency: don't crawl the same thing twice**

The first defence is **URL-level deduplication**. Before putting a URL on the queue, check the Metadata DB. If it's already in the URL table, skip it.

That isn't enough on its own. Different URLs often serve the same content, like `http://example.com` and `http://www.example.com`. Completely different domains can host identical pages too (a slightly sad fact about the internet). For that we need **content-level deduplication**: hash the page *after* fetching it and compare it to hashes we've already seen. If we've stored that exact content before, skip the parsing step.

##### Good solution: store the hash in the Metadata DB with an index

**Approach.** Store each page's content hash in the URL table. After fetching a page, hash it and look the hash up. If it exists, skip the page. To keep the lookup fast, add an **index** on the hash column (in DynamoDB, a Global Secondary Index, or GSI).

**Challenges.** You might worry the index gets huge and slows down writes. That's too pessimistic. Modern databases handle large indexes well, and the overhead is small enough to ignore here.

##### Great solution: a Bloom filter

**Approach.** A **Bloom filter** is a compact, probabilistic set. It can tell you for sure that something is **not** in the set, but only "probably yes" that it is. We put the content hash of every page we've crawled into the filter. If a new page's hash isn't in it, it's definitely new. If it is, we've probably seen it and can skip it.

Redis with the **RedisBloom** module (part of Redis Stack) gives us commands like `BF.ADD` and `BF.EXISTS`. Without RedisBloom, you can build one with Redis bit operations or keep it in application memory.

```text
BF.EXISTS seen:content <sha256>   # 0 = definitely new
BF.ADD    seen:content <sha256>
```

**Challenges.** **False positives.** The filter might say we've seen a page we actually haven't, so we'd skip it. That's an acceptable trade-off for the speed, and we can make false positives rarer with a bigger filter and more hash functions.

Honestly, the source's author thinks a Bloom filter is **overkill** here. It's fun to talk about, and candidates bring it up a lot because it shows up in the literature, but the indexed hash column is simpler and works fine. Know both, and be ready to say why you'd pick the index.

**Watch out for crawler traps**

A **crawler trap** is a set of pages that keeps a crawler busy forever, like a page that links to itself over and over, or one that links to endless other pages on the same site. Left alone, we'd keep crawling one site and never finish.

The fix is a **maximum depth**. Depth means the number of link hops from a seed, not the number of slashes in the URL. A seed is depth 0, pages it links to are depth 1, and so on. We store `depth` in the URL table, add one each time we follow a link, and stop following a branch once it passes a limit of about **15 to 20**.

*(extra)* A per-domain page budget (say, a cap on total pages per domain) catches traps that stay shallow but go wide, like an endless calendar.

---

### Final Design

Putting it all together, the whiteboard should look roughly like this:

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

| Component | What it does |
|---|---|
| Frontier Queue (SQS) | URLs waiting to be crawled. Visibility timeouts give us retries with backoff and politeness delays |
| DLQ | URLs that failed 5 times. We treat those sites as offline |
| Crawler | Checks robots.txt and the rate limit, resolves DNS, fetches the page, saves raw HTML to S3 |
| Rate limiter & DNS Cache (Redis) | Per-domain rate limit, per-domain locks and cached DNS lookups. One Redis cluster for all of it |
| DNS | Resolves domain names. Cached, and spread across several providers |
| S3 HTML Data | Raw HTML and extracted text. Cheap and durable |
| URL Metadata DB (DynamoDB) | URL table (S3 links, last crawl time, content hash with an index, depth) and Domain table (robots rules, last crawl time) |
| Parsing Queue (SQS) | Ids of fetched pages waiting to be parsed |
| Parsing worker | Checks the content hash, extracts text and links, writes text to S3, queues new URLs. Autoscales on queue length |

#### One URL, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant FQ as Frontier Queue
    participant C as Crawler
    participant R as Redis
    participant M as Metadata DB
    participant W as Web Server
    participant S as S3
    participant PQ as Parsing Queue
    participant P as Parsing Worker
    FQ->>C: receive message with urlId
    C->>M: load URL and Domain rules
    alt disallowed by robots.txt
        C->>FQ: delete message
    else allowed
        C->>R: take domain lock and check rate limit
        alt domain busy
            C->>FQ: change visibility to retry later
        else free to crawl
            C->>R: look up cached DNS
            C->>W: GET page
            alt fetch fails
                C->>FQ: change visibility with backoff
            else fetch succeeds
                C->>S: save raw HTML
                C->>M: save s3Link and lastCrawlTime
                C->>PQ: send urlId
                C->>FQ: delete message
            end
        end
    end
    PQ->>P: receive urlId
    P->>M: check content hash
    alt hash already seen
        P->>PQ: delete message
    else new content
        P->>S: download HTML and save text
        P->>M: add unseen URLs with depth plus one
        P->>FQ: send new urlIds
        P->>PQ: delete message
    end
```

---

### More Follow-up Questions

The first five come from the source's list of extra deep dives. The rest are *(extra)*.

**How do you handle dynamic, JavaScript-heavy pages?**
Sites built with React or Angular often send almost empty HTML and fill it in with JavaScript. To get the text we'd render the page in a headless browser like Puppeteer and read the result. *(extra)* That's much more expensive, so you'd only do it for pages that need it.

**How do you monitor the system?**
Use a monitoring tool like Datadog or New Relic to track crawler and parser performance and alert when something goes wrong. *(extra)* Useful signals: pages per second, queue depth, DLQ growth, fetch error rate by domain, and DNS latency.

**How do you handle very large files?**
Send an HTTP `HEAD` request first and read the `Content-Length` header. Skip anything over a threshold, say 10 MB, without downloading it.

**What if we need to re-crawl regularly?**
Our design is for a one-time crawl. For monthly re-training or a search engine that must stay fresh, add a **URL Scheduler**. Parsing Workers write new URLs to the Metadata DB instead of the queue, and the scheduler decides what to enqueue next based on last crawl time, popularity and so on.

**How do you prioritise some URLs over others?**
Use several SQS queues with different priorities and have crawlers check the high-priority queue first. Kafka has no built-in priority, but separate topics per priority level get you something similar.

**How do you normalise URLs before deduplicating?** *(extra)*
Lowercase the scheme and host, drop the `#fragment`, remove default ports, sort query parameters and strip tracking parameters like `utm_*`. Also honour `<link rel="canonical">` when a page declares one. That catches a lot of duplicates before we ever fetch.

**Exact hashes miss near-duplicates. What then?** *(extra)*
Pages that differ only by an ad or a timestamp get different hashes. Techniques like SimHash or MinHash give similar pages similar fingerprints, so you can catch near-duplicates. For LLM training data this matters, since repeated text skews the model.

**Should we keep the DNS cache forever?** *(extra)*
No. Respect the record's TTL, or cap it at something like a few hours. IPs do change, and a stale entry means failed fetches.

**How do you avoid sending a domain's URLs to many crawlers at once?** *(extra)*
Instead of one shared queue, partition the frontier by domain hash, so each crawler owns a set of domains. That's the classic Mercator "back queue" design. Per-domain politeness then becomes a local timer instead of a Redis round trip. The trade-off is uneven load when a few domains are huge.

---

### What is Expected at Each Level?

**Mid-level (E4).** About 80% breadth, 20% depth. Understand the data flow and build a simple working system like our high-level design. Be able to discuss the basics of politeness and `robots.txt`, and have some idea of how to scale. Deep knowledge of queues or rate limiting isn't expected, and it's fine if the interviewer drives the later part.

**Senior (E5).** About 60% breadth, 40% depth. Move through the high-level design quickly, then go into detail on politeness and `robots.txt`, and on how to scale and crawl efficiently within 5 days. Explain trade-offs, like Kafka versus SQS, clearly.

**Staff+ (E6+).** About 40% breadth, 60% depth. Go deep on **three or more** areas, spot problems before you're asked, and draw on real experience with the technologies. The interviewer should only need to focus the conversation, not steer it. Covering all the deep dives above, even unevenly, puts you in a good spot. A great sign: the interviewer learns something new.

---

### Common Mistakes

- One big crawler that does everything, so one failure loses all progress.
- Putting raw HTML on the queue instead of a URL id.
- Retrying with in-memory timers that die with the crawler.
- Ignoring `robots.txt`, or rate limiting per crawler instead of per domain across all crawlers.
- Many crawlers retrying in lockstep with no jitter.
- Forgetting DNS as a bottleneck.
- Deduplicating only by URL and missing identical content at different addresses.
- No depth limit, so a crawler trap eats the crawl.
- Doing the scaling discussion first, before the full pipeline is clear.
- *(extra)* Jumping to a Bloom filter without explaining why a simple indexed hash isn't enough.

[Back to index](#index)

---

## 3. Design an Ad Click Aggregator <a id="topic-ad-click-aggregator"></a>

> Based on the [Hello Interview Ad Click Aggregator breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/ad-click-aggregator) and the [video walkthrough](https://youtu.be/Zcv_899yqhI). Short version: [03-ad-click-aggregator-recap.md](03-ad-click-aggregator-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Hard

---

### Understanding the Problem

**What is an Ad Click Aggregator?** It's the system that records every click on an ad and rolls those clicks up into numbers advertisers can look at. Advertisers use those numbers to see how their ads are doing and to tune their campaigns. We'll assume the ads are shown on a big website or app, something like Facebook.

There are two sides to it: **users** who see and click ads, and **advertisers** who look at the results.

#### Functional Requirements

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

#### Non-Functional Requirements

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

#### Back-of-the-envelope numbers *(extra)*

You don't need to be precise. The point is to find the bottleneck.

- **10k clicks per second at peak, ~1k on average, ~100M a day.** Writes dominate. Advertisers reading dashboards is tiny by comparison.
- A raw click event is **about 100 bytes**. 100M clicks a day is **~10 GB of raw data per day**. Easy to store, but too much to scan on every dashboard load.
- Once we roll clicks up to one row per ad per minute, a dashboard query for one ad over a day touches at most **1,440 rows**, not millions of raw events.
- Storing one 16-byte impression ID per click for dedup is **~1.6 GB a day**. That fits in memory.

So this is a **write-heavy** problem. The whole design is about taking in a lot of small events without losing any, and doing the expensive counting ahead of time so reads are cheap.

---

### The Set Up

#### Planning the Approach

This isn't a typical user-facing product, so we'll use a slightly different plan. Instead of listing lots of entities and endpoints, we'll pin down the **system interface** (what comes in, what goes out) and the **data flow** (the steps in between). Then we'll build the high-level design one functional requirement at a time and use the non-functional requirements to pick the deep dives.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| System interface and data flow | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

#### Core Entities

The source doesn't make a separate entities step for this problem, but three things show up in every diagram, so it's worth naming them.

1. **Advertisement**: the ad itself. An `AdId`, the `RedirectUrl` where a click should send the user, and other metadata.
2. **Click Event**: one raw click. An `eventId`, the `adId`, the `userId` and a `timestamp`.
3. **Aggregated Data**: the rolled-up result advertisers actually read. `AdId`, `Minute`, and `Click Count`.

#### System Interface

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

#### Data Flow

The data flow is the list of steps from input to output. Agree on it with the interviewer before drawing boxes.

1. A user clicks an ad on a website.
2. The click is tracked and stored.
3. The user is redirected to the advertiser's website.
4. Advertisers query the system for aggregated click metrics.

It's deliberately simple. We'll improve it as we go.

---

### High-Level Design

We'll build this up one requirement at a time.

#### 1) Users can click on ads and be redirected to the target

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

##### Good solution: client-side redirect

**Approach.** Send the redirect URL along with every ad. When the user clicks, the browser goes straight to that URL. At the same time, it fires a POST to `/click` so we can record it. No extra server logic needed.

**Challenges.** Users can reach the advertiser's site without us knowing. Someone could copy the URL off the page and visit it directly, skipping our tracking. Someone would probably build a browser extension for it. That means missing clicks and numbers that don't match what advertisers see on their side.

##### Great solution: server-side redirect

**Approach.** The ad only points to our server. When the user clicks, the browser hits `/click`. We record the click, look up the advertiser's URL, and reply with a **302 redirect**. A 302 is just an HTTP response that tells the browser "go to this other URL instead".

Now every click passes through us, so we can't miss one. It also lets us add tracking parameters to the URL so the advertiser can see where the click came from, though that's out of scope here.

**Challenges.** It adds a hop, which could make the redirect feel slower. The Click Processor has to be fast and able to take the load.

How it works:

1. The Ad Placement Service puts an ad on the page. The link points to our `/click` endpoint.
2. The user clicks. The browser calls `/click` on the Click Processor.
3. The Click Processor records the click and looks up the `RedirectUrl` in the Ad DB.
4. It replies with a 302, and the browser lands on the advertiser's website.

#### 2) Advertisers can query ad click metrics over time at 1-minute intervals

Users are getting redirected. Now let's look after the advertisers. They want to see quickly how their ads are doing. The interesting question is what happens to a click after `/click` receives it.

##### Bad solution: store and query from the same database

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

##### Good solution: separate analytics database with batch processing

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

##### Great solution: real-time analytics with stream processing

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

### Potential Deep Dives

Now we use the non-functional requirements to harden the design. At mid-level the interviewer may lead. At senior and staff, you should find these problems yourself.

#### 1) How can we scale to support 10k clicks per second?

Walk the path of a click and look at each component in turn.

- **Click Processor.** Stateless, so we just add instances. Cloud providers can auto-scale on CPU or memory. Put a **load balancer** in front to spread the traffic.
- **Stream.** Kafka and Kinesis both scale, but need setting up. A Kinesis shard, for example, takes at most 1 MB/s or 1,000 records/s, so we need several shards. **Shard by `AdId`**. All clicks for one ad then land in the same shard, and shards can be processed in parallel without talking to each other.
- **Stream processor.** Flink also scales out. Run a separate Flink job (or task) per shard, each counting the ads in its shard.
- **OLAP database.** Managed warehouses like Snowflake or BigQuery scale on their own, and you don't control where data lives. If you run your own, like ClickHouse, **shard by `AdvertiserId`** so all of one advertiser's data sits on one node. That makes "show me all my ads" fast. Keep an eye on query times against your targets.

That handles 10k a second. There's one problem left: **hot shards**.

##### Bad solution: one partition per AdId, no matter what *(framing is extra)*

**Approach.** Keep the plain `AdId` partition key for every ad.

**Challenges.** Picture Nike launching a new ad with LeBron James. That one ad gets a flood of clicks, and they all go to the same shard. That shard gets overloaded. Latency goes up, and in the worst case we lose data.

##### Great solution: split hot ads across extra partitions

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

#### 2) How can we ensure that we don't lose any click data?

Start with what we already have. Kafka and Kinesis are distributed and replicated. Kafka copies data across brokers in a cluster. Kinesis copies it across availability zones in a region. One node going down doesn't lose anything.

##### Good solution: stream retention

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

##### Good solution: Flink checkpointing (but question whether you need it)

**Approach.** Flink can **checkpoint**: save its in-memory state to durable storage like S3 every so often. After a crash it reloads the last checkpoint and carries on. This really matters when windows are long, like a day or a week. Nobody wants to lose a week of counting.

**Challenges.** Our windows are 1 minute. If Flink dies, we lose at most a minute of counts, and we can just replay the stream from a known timestamp and recount. Candidates often suggest checkpointing here out of habit. A good interviewer will push back and ask whether it's worth it. Saying "I don't think we need it here, and here's why" is a strong senior signal. It shows you think about the actual problem instead of reciting features.

##### Great solution: periodic reconciliation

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

#### 3) How can we prevent abuse from users clicking on ads multiple times?

Real fraud detection is out of scope, but we still promised idempotency: if a user clicks the same ad more than once, it counts once.

##### Bad solution: add userId to the click event

**Approach.** Make users log in before seeing ads. Take the `userId` from the JWT or session cookie and store it with the click. Then dedup on `userId` + `adId`.

The dedup must happen **before** the click goes into the stream. Flink counts per minute, so if two duplicate clicks land on either side of a minute boundary, Flink would count both.

**Challenges.**

- Not every user is logged in. That's a product call to raise with the interviewer.
- It's also the wrong rule. It allows only one click per user per ad, ever. But with **retargeting**, we intentionally show the same ad to the same person several times over days. Each of those is a fair click. What we actually want is **one click per user per ad instance**.

##### Great solution: a unique impression ID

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

#### 4) How can we ensure that advertisers can query metrics at low latency?

Most of this is already solved. Whether we count with batch or streaming, the data lands in the OLAP database already counted, so queries are fast.

##### Great solution: roll-up tables for longer time ranges

**Approach.** Queries can still get slow over long ranges: days, weeks, years. A year at 1-minute granularity is over half a million rows per ad. So we **pre-aggregate again** inside the OLAP database. Create tables at coarser granularity, like daily or weekly, filled by a nightly cron job. Dashboards query the coarse table first and drill down into minutes only when the advertiser zooms in.

This is a lot like caching. We spend some storage to make the most common queries cheap.

**Challenges.** *(extra)* The roll-ups must be rebuilt when reconciliation corrects minute-level data, or the daily totals will disagree with the minute totals.

---

### Final Design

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

#### The whole flow, end to end *(extra)*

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

### More Follow-up Questions *(extra)*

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

### What is Expected at Each Level?

**Mid-level (E4).** Mostly breadth, about 80% breadth and 20% depth. A high-level design that meets the requirements, even if some components are abstractions you only know on the surface. Expect questions on what each box does. You should drive the early part, and it's fine if the interviewer drives the later deep dives. For this problem, you should see the need to **pre-aggregate** and propose at least the **batch processing** solution. You should also handle follow-up questions on idempotency and database choice reasonably well.

**Senior (E5).** About 60% breadth, 40% depth. Move quickly through the high-level design and spend the time on scaling, cutting click-to-query delay, and fault tolerance. Know how a MapReduce batch job works and, roughly, how Flink does real-time processing. Justify your technology choices and explain trade-offs. Ideally, you see the need for real-time processing and can compare it with batch. A fully fault-tolerant design isn't required. Picking a couple of the deep dives and doing them well is enough.

**Staff+ (E6+).** About 40% breadth, 60% depth. Breeze through the basics and spend time on what's interesting. Weigh batch against streaming clearly, propose a fault-tolerant design, and discuss the trade-offs of different databases and storage strategies. Be proactive: spot problems before you're asked. The interviewer should only need to focus the discussion, not steer it. You may choose different deep dives than these four, but you should go deep on the ones you pick and ideally teach the interviewer something new from your experience.

---

### Common Mistakes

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

[Back to index](#index)

---

## 4. Design Proximity Search (Nearby Places, Yelp-style) <a id="topic-proximity-search"></a>

> Based on the [Interview With Bunny proximity search lesson](https://www.interviewwithbunny.com/systemdesign/07) and its [video walkthrough](https://youtu.be/6K6ihHNkO_0). Diagram style and some framing borrowed from the [Hello Interview Yelp breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/yelp) and the [Hello Interview proximity search deep dive](https://www.hellointerview.com/learn/system-design/deep-dives/proximity-search). Short version: [04-proximity-search-recap.md](04-proximity-search-recap.md).
>
> Sections marked *(extra)* go beyond the original sources. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Medium

---

### Understanding the Problem

**What is proximity search?** Given where a user is standing (a latitude and longitude) and a radius, return the things that are close by, sorted by distance. "Restaurants within 5 km of me" on Yelp, "drivers near my pickup" on Uber, "hotels near this address" on Airbnb, and "coffee nearby" on Google Maps are all the same question.

The heart of this problem isn't the services or the API. It's one question: **how do you index a location so that "what's near me" is fast?** Almost every deep dive comes back to that.

#### Functional Requirements

Start by agreeing on what we're building. We'll frame it as a Yelp-style "nearby places" product, because that's the most common way this question is asked.

**Core requirements**

1. Users should be able to search for places near a location (lat/long) within a radius, optionally filtered by category or name, with results sorted by distance.
2. Users should be able to view the details of a place.
3. Business owners should be able to add and update their places (name, category, location).

**Below the line (out of scope)**

- Writing and reading reviews and ratings.
- Showing results on an interactive map.
- Personalised recommendations.
- Tracking things that move, like drivers. We'll come back to this as a follow-up, because the right answer changes a lot.

*(extra)* Good clarifying questions to ask up front:

- Are the points static (restaurants) or moving (drivers)? This is the single most important question. It decides the whole index.
- Do we need exact circles, or is "roughly within 5 km" fine? Usually we fetch roughly and then filter exactly.
- Do we need text search ("pizza") combined with location? Yes. That later pushes us toward a search engine.
- One city or the whole world? Assume global.

#### Non-Functional Requirements

**Core requirements**

1. The system should return search results with **low latency**: under 500 ms end to end, with the location lookup itself well under 100 ms.
2. The system should be **highly available**. Eventual consistency is fine: if a new restaurant shows up in search a few seconds late, nobody is hurt.
3. The system should **scale** to around 100 million daily users and 10 million places worldwide.
4. Distances should be **accurate**. A place listed as "within 5 km" should actually be within 5 km.

**Below the line (out of scope)**

- Security, privacy and GDPR.
- Spam and fake-listing detection.
- Monitoring and alerting.
- Disaster recovery across regions.

The key tension: this system is **very read-heavy**. People search all day long, but a restaurant changes its address maybe once in years. That shapes everything. We can afford slower writes if they make reads fast.

#### Back-of-the-envelope numbers *(extra)*

- **100M daily users** doing about 5 searches each is **500M searches a day**, roughly **6,000 per second** on average and maybe **20,000 per second** at peak.
- **10M places** at about 1 KB each (name, category, address, coordinates) is only **~10 GB**. The whole dataset fits in memory on one machine.
- Writes are tiny. Even if 1% of places change each day, that's **100k updates a day**, about one per second.

So the data is small and the read load is high. The problem isn't storage. It's answering "what's near me" thousands of times a second without scanning millions of rows each time.

---

### The Set Up

#### Planning the Approach

Build the design one functional requirement at a time. Get a basic version working, then use the non-functional requirements (latency, scale, accuracy) to pick the deep dives. For this question, most of the interesting time is spent in the deep dives on spatial indexing.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10 min |
| Deep dives | ~15â€“20 min |

#### Core Entities

1. **Place**: a business or point of interest. Name, category, address, latitude and longitude, and some metadata like opening hours and price range.
2. **User**: someone searching. We only need them for authentication and rate limiting.
3. **Owner**: a user allowed to create and edit a specific place.
4. **Location**: a latitude/longitude pair. Not its own table, but it's worth calling out, because how we store it is the whole problem.

##### Data model *(extra)*

```text
places  (id, owner_id, name, category, address,
         lat, lng,
         geohash,                 -- derived from lat/lng on write, see Deep Dive 2
         price_range, rating, is_open, updated_at)
owners  (id, user_id, place_id)
```

Notice that `geohash` is computed by the server from `lat` and `lng`. The client never sends it.

#### API

**Search nearby places.** The user sends where they are, how far to look, and optional filters. We return a page of short place summaries sorted by distance. It's a GET because it only reads.

```text
GET /places/search?lat=12.97&lng=77.59&radius=5000&category=pizza&query=...&cursor=...
-> { places: Partial<Place>[], nextCursor }
```

Each result includes the distance from the user, so the app can show "1.2 km away".

**View a place.** Full details for one place.

```text
GET /places/:placeId -> Place
```

**Add or update a place.** Used by business owners.

```text
POST  /places            -> Place
Body: { name, category, address, lat, lng, ... }

PATCH /places/:placeId   -> Place
Body: { name?, category?, lat?, lng?, ... }
```

> **Don't trust the client.** The owner comes from the session or JWT, not the body. Timestamps and the geohash are set by the server. And cap `radius` on the server (say 50 km), or one request asking for "everything within 20,000 km" will scan the planet.

*(extra)* Paginate with a cursor rather than an offset. For a distance-sorted list, the cursor can be the last distance and place ID we returned.

---

### High-Level Design

We'll build it one requirement at a time.

#### 1) Users can search for places near a location

The simplest version: the app sends the user's location and radius, a service asks the database for places in that area, and returns them sorted by distance.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>(iOS/Android/Web)"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    SS["Search Service<br/>- Handles nearby search<br/>- Computes distance<br/>- Sorts and paginates"]
    subgraph DB["DB"]
        PLACE["Place<br/>- id<br/>- name<br/>- category<br/>- lat<br/>- lng"]
    end
    C --> GW
    GW -->|"searchNearby(lat, lng, radius)"| SS
    SS -->|"query by lat/lng"| DB
```

The components:

1. **Client**: the mobile or web app. It reads the user's location from the phone's GPS.
2. **API Gateway**: the front door. Routing, authentication and rate limiting.
3. **Search Service**: takes the search, queries the database, computes the real distance to each candidate, sorts and returns a page.
4. **Database**: stores places with plain `lat` and `lng` columns for now.

How it works:

1. The user opens the app. It calls `GET /places/search` with their lat/long and a radius.
2. The API Gateway authenticates and rate-limits, then forwards to the Search Service.
3. The Search Service asks the database for places in the area.
4. For each candidate it computes the exact distance with the **Haversine formula** (more on this in Deep Dive 1), drops anything outside the radius, sorts by distance and returns the first page.

This works for a few thousand places. With 10 million, step 3 is the problem. A plain `lat`/`lng` column can't answer "what's near me" without scanning a huge number of rows. That's Deep Dive 1.

#### 2) Users can view a place

This one is simple. We add a **Place Service** that owns reading and writing place details. We keep it separate from search because search traffic is much heavier and has very different scaling needs.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>(iOS/Android/Web)"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    SS["Search Service<br/>- Handles nearby search"]
    PS["Place Service<br/>- Handles viewing a place"]
    subgraph DB["DB"]
        PLACE["Place<br/>- id<br/>- name<br/>- category<br/>- address<br/>- lat<br/>- lng<br/>- hours"]
    end
    C --> GW
    GW -->|"searchNearby()"| SS
    GW -->|"getPlace(placeId)"| PS
    SS --> DB
    PS -->|"get by id"| DB
```

How it works:

1. The user taps a result. The app calls `GET /places/:placeId`.
2. The API Gateway routes it to the Place Service.
3. The Place Service reads the place by its primary key and returns it. That's a single indexed lookup, so it's fast.

#### 3) Business owners can add and update places

No new services. The Place Service now also handles writes. The important bit is what it does with the location on the way in.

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
    SS["Search Service<br/>- Handles nearby search"]
    PS["Place Service<br/>- Handles viewing a place<br/>- Handles add/update place<br/>- Computes geohash on write"]
    subgraph DB["DB"]
        PLACE["Place<br/>- id<br/>- ownerId<br/>- name<br/>- category<br/>- lat<br/>- lng<br/>- geohash"]
    end
    C --> GW
    O --> GW
    GW -->|"searchNearby()"| SS
    GW -->|"getPlace()<br/>addPlace()<br/>updatePlace()"| PS
    SS --> DB
    PS -->|"insert/update"| DB
```

How it works:

1. The owner submits a new place or an edit with `POST /places` or `PATCH /places/:placeId`.
2. The API Gateway authenticates and checks the user owns that place.
3. The Place Service validates the input (lat between -90 and 90, lng between -180 and 180), computes the spatial key for the location (we'll pick which one in the deep dives) and writes the row.
4. Searches start seeing the new place on their next query.

We now have a working system. It's just slow at scale, because the search query has no good way to find nearby rows. Time to fix that.

---

### Potential Deep Dives

#### 1) Why can't a normal database index find nearby places?

This is the question to answer before anything else, because it explains why the rest of the design exists.

A normal database index is a **B-tree**: it keeps values sorted, so "everyone aged 20 to 25" is one jump to 20 and a short read forward. Location has **two** numbers, and a B-tree only sorts by one at a time. Index latitude and you get a horizontal strip around the whole planet. Index longitude and you get a vertical strip. A composite index on (lat, lng) still sorts by lat first, so you're back to the strip. The database ends up checking millions of rows and computing the distance for each.

##### Bad solution: scan everything and compute the distance

**Approach.** Compute the Haversine distance from the user to every place, keep the ones inside the radius, sort.

The **Haversine formula** gives the straight-line distance between two points on a sphere. The Earth's radius is about 6,371 km.

```python
from math import radians, sin, cos, asin, sqrt

def haversine_km(lat1, lng1, lat2, lng2):
    dlat, dlng = radians(lat2 - lat1), radians(lng2 - lng1)
    a = sin(dlat / 2) ** 2 + cos(radians(lat1)) * cos(radians(lat2)) * sin(dlng / 2) ** 2
    return 2 * 6371 * asin(sqrt(a))
```

**Challenges.** It's a full table scan. Doing this for 1 million rows takes around a second of CPU. For 10 million rows on every search, at thousands of searches per second, it's hopeless.

##### Good solution: bounding box on indexed lat and lng

**Approach.** Draw a square around the circle and only compute Haversine for rows inside the square. One degree of latitude is about 111 km, so for a 5 km radius the box is about 0.045 degrees on each side.

```sql
SELECT * FROM places
WHERE lat BETWEEN :lat - 0.045 AND :lat + 0.045
  AND lng BETWEEN :lng - :dlng AND :lng + :dlng;   -- then Haversine on the results
```

*(extra)* Longitude degrees shrink as you move away from the equator (one degree is about 111 km times the cosine of the latitude), so `dlng` has to be wider than 0.045 the further north you are.

**Challenges.** This cuts the Haversine work a lot, but the database still uses only one index at a time. It grabs the latitude strip (every place on the planet at that latitude) and then filters by longitude. Better, not good enough. We need an index that understands two dimensions.

##### Great solution: a real spatial index

**Approach.** Use an index built for location. There are two families, and every option in the next deep dive belongs to one of them:

1. **Spatial trees** (quadtree, R-tree, BKD tree) split the map into regions and store them in a tree, so a search only visits the regions that overlap your circle.
2. **Encoded keys** (geohash, S2, H3) turn a lat/long pair into a single value. Nearby places get similar values, so an ordinary B-tree can find them.

Either way, the index doesn't give you the final answer. It gives you a **small set of candidates**, and you finish with an exact distance check on just those. "Fetch roughly, then filter exactly" is the pattern behind every option.

**Challenges.** Each index has trade-offs: some live only in memory, some need a database extension, some handle moving points badly. That's the next deep dive.

#### 2) Which spatial index should we use?

The Bunny lesson walks through five ways to do this. Here they are, from the most hand-built to the most managed.

##### Option 1: quadtree

**Approach.** Start with the whole map as one square. If a square holds more than some limit of places (say 100), split it into four smaller squares (north-west, north-east, south-west, south-east). Keep splitting until every square is under the limit. Places live in the smallest squares, the leaves.

To search, start at the top and only go into squares that overlap your search circle. Skip the rest entirely. At the leaves, compute exact distances, filter and sort.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    ROOT["World<br/>- more than 100 places<br/>- split into 4"]
    NW["NW quadrant<br/>- sparse<br/>- leaf"]
    NE["NE quadrant<br/>- dense<br/>- split again"]
    SW["SW quadrant<br/>- leaf"]
    SE["SE quadrant<br/>- leaf"]
    NE1["NE / NW<br/>- leaf, 80 places"]
    NE2["NE / NE<br/>- leaf, 60 places"]
    NE3["NE / SW<br/>- leaf"]
    NE4["NE / SE<br/>- leaf"]
    ROOT --> NW
    ROOT --> NE
    ROOT --> SW
    ROOT --> SE
    NE --> NE1
    NE --> NE2
    NE --> NE3
    NE --> NE4
```

The nice part is that it adapts to density. Downtown Manhattan becomes a deep tree with tiny squares. An empty desert stays one big square.

**Challenges.**

- It's a structure you build and run yourself, usually in memory on one server. If the server restarts, you rebuild it.
- Dense areas make the tree deep, so search time depends on where you are.
- It's a tree of pointers, which is fast in RAM but slow if it ever has to live on disk.
- Moving a point means removing and re-inserting it, which is fine for restaurants but not for drivers.

Best for: an in-memory index of up to a few million points on one machine. Since our 10M places are about 10 GB, a quadtree service is actually a reasonable answer here, with a few replicas for read traffic.

##### Option 2: geohash

**Approach.** Turn every lat/long into a short string. Split the world into 32 cells and give each one a character. Split each cell into 32 again and add a second character. Keep going. Each extra character zooms in, so `9q8yy` is a ~5 km box in San Francisco and `9q8yy9mz` is a box around a single block.

Under the hood, you take the bits of latitude and longitude, interleave them (one lat bit, one lng bit, and so on), and write the result in base 32.

The useful property: **places close to each other usually share a prefix**. That means a normal B-tree on a text column can find them:

```sql
CREATE INDEX idx_places_geohash ON places (geohash);

SELECT * FROM places WHERE geohash LIKE '9q8yy%';   -- everything in that ~5 km box
```

Pick the prefix length based on the radius:

| Geohash length | Cell size (roughly) | Good for a radius of |
|---|---|---|
| 4 | 39 km Ã— 19.5 km | ~5â€“20 km |
| 5 | 4.9 km Ã— 4.9 km | ~2 km |
| 6 | 1.2 km Ã— 0.6 km | ~500 m |
| 7 | 153 m Ã— 152 m | ~100 m |

**Challenges.**

- **The boundary problem.** Two restaurants 50 m apart can sit on either side of a cell edge and have completely different prefixes. A query on just your cell misses the one next door. The fix is to always query **your cell plus its 8 neighbours** (9 cells in total), then post-filter by exact distance. Every geohash library has a "neighbours" function.
- A cell is a box, not a circle, so you always need the exact distance check afterwards.
- Cells get narrower toward the poles, so a fixed prefix length covers different areas in different places.

```sql
SELECT * FROM places
WHERE geohash LIKE '9q8yy%' OR geohash LIKE '9q8yz%' OR geohash LIKE '9q8yv%'
   -- ...and the other 6 neighbours
;  -- then Haversine to keep only points inside the circle
```

Best for: any plain database without a spatial extension. It's simple, and it's easy to shard by prefix.

##### Option 3: PostgreSQL with PostGIS

**Approach.** Let the database do it. **PostGIS** is a PostgreSQL extension that adds a location type and a **GiST** index, which behaves like an R-tree. An R-tree groups nearby points into bounding rectangles, then groups those rectangles into bigger ones, and so on up to the root. A search only opens the rectangles that overlap your circle.

```sql
CREATE EXTENSION postgis;

CREATE TABLE places (
  id        BIGSERIAL PRIMARY KEY,
  name      TEXT,
  category  TEXT,
  location  GEOGRAPHY(POINT, 4326)   -- 4326 = standard GPS coordinates
);
CREATE INDEX idx_places_location ON places USING GIST (location);

-- places within 5 km, nearest first (note: longitude comes first)
SELECT id, name,
       ST_Distance(location, ST_GeogFromText('SRID=4326;POINT(77.6000 12.9700)')) AS meters
FROM places
WHERE ST_DWithin(location, ST_GeogFromText('SRID=4326;POINT(77.6000 12.9700)'), 5000)
ORDER BY meters
LIMIT 20;
```

`ST_DWithin` uses the index to find candidates quickly, then checks the exact distance. `ST_Distance` on the `GEOGRAPHY` type returns metres on the real Earth shape, which is more accurate than Haversine. With a GiST index, this runs in roughly 50â€“100 ms over 10 million rows.

PostGIS also handles **shapes**, not just points. "Which restaurants are inside this neighbourhood polygon?" is `ST_Contains`, which we'll use in Deep Dive 6.

**Challenges.** It ties you to PostgreSQL. It's slower than an in-memory option for very hot traffic. And it doesn't do good full-text search ("pizza" matching "Pizzeria") on its own.

Best for: the **source of truth** for places. Static data, exact distances, transactions and complex shapes.

##### Option 4: Elasticsearch

**Approach.** Store each place as a document with a `geo_point` field. Elasticsearch indexes it automatically (internally with a BKD tree, a disk-friendly cousin of the quadtree) and gives you a `geo_distance` filter.

```json
GET /places/_search
{
  "query": {
    "bool": {
      "must":   [ { "match": { "name": "pizza" } } ],
      "filter": [
        { "geo_distance": { "distance": "5km", "location": { "lat": 12.97, "lon": 77.59 } } },
        { "term":  { "category": "italian" } },
        { "range": { "rating": { "gte": 4.0 } } }
      ]
    }
  },
  "sort": [ { "_geo_distance": { "location": { "lat": 12.97, "lon": 77.59 }, "order": "asc", "unit": "km" } } ],
  "size": 20
}
```

The big win is that location, text and filters go in **one query**. It also shards across many nodes, so it scales out easily. A query like this takes roughly 10â€“50 ms even over 100 million documents.

**Challenges.** It's another cluster to run, and it's memory-hungry. It's eventually consistent: a new document becomes searchable about a second after it's written. It has no transactions, so it shouldn't be the source of truth. We need a way to keep it in sync with the database (Deep Dive 3).

Best for: the **search layer** of a Yelp-style product.

##### Option 5: Redis geospatial

**Approach.** Redis has built-in geo commands. `GEOADD` stores a point, and `GEOSEARCH` finds everything within a radius. Under the hood it's a geohash: Redis turns lat/long into a 52-bit number and stores it as the score in a sorted set, so a radius search becomes a few range lookups on those scores plus an exact distance check.

```text
GEOADD   places:geo:{blr} 77.5946 12.9716 place:1     # longitude first
GEOSEARCH places:geo:{blr} FROMLONLAT 77.59 12.97 BYRADIUS 5 km ASC COUNT 20 WITHDIST
```

*(extra)* Older material uses `GEORADIUS`. It still works, but Redis has marked it deprecated in favour of `GEOSEARCH` since version 6.2.

Everything is in memory, so it answers in a few milliseconds. Updating a point is just another `GEOADD`, which overwrites the old position.

**Challenges.** Memory is expensive for very large datasets. It only knows location, not categories or text, so it can't do "pizza, rated 4+, within 5 km". And data in memory can be lost on restart unless you turn on persistence.

Best for: **points that move** (Deep Dive 4) and a **hot cache** of popular areas.

##### So which one?

| Option | When to pick it | Rough latency | Scales by |
|---|---|---|---|
| Quadtree | In-memory, one server, a few million points | under 1 ms | bigger machine, replicas |
| Geohash | Plain database, easy sharding, approximate first pass is fine | 10â€“50 ms | sharding by prefix |
| PostGIS | Source of truth, exact distances, shapes | 50â€“100 ms | sharding by region, read replicas |
| Elasticsearch | Location plus text plus filters, huge datasets | 10â€“50 ms | adding nodes |
| Redis geo | Moving points, hot data | a few ms | sharding by region |

For our Yelp-style system, the sources land on a **combination**: PostGIS as the source of truth, Elasticsearch for search, and Redis as a hot cache. The next deep dives fill in how they fit together.

> A good way to say this in an interview: "A spatial tree is the right fit when the data is shapes, like delivery zones. An encoded key like geohash is the right fit when the data is lots of points, especially moving ones. And whatever index we pick, we always finish with an exact distance check."

#### 3) How do we search by location, text and filters together, and keep the search index in sync?

Real searches are rarely "everything near me". They're "pizza near me, rated 4 or above, open now". A geohash `LIKE` query or a plain PostGIS query handles location well, but text matching is weak.

##### Bad solution: do it all with SQL `LIKE`

**Approach.** Add `name LIKE '%pizza%' AND category = 'italian' AND rating >= 4` to the PostGIS query.

**Challenges.** A `LIKE` with a leading `%` can't use an index, so it scans every candidate. There's no relevance ranking, no typo tolerance, and no "pizzeria" matching "pizza".

##### Good solution: Elasticsearch, written to directly by the Place Service

**Approach.** Put places in Elasticsearch with a `geo_point`, a `text` name, and keyword fields for category. One query does location, text and filters together. The Place Service writes to both the database and Elasticsearch on every update.

**Challenges.** Writing to two systems is fragile. If the database write succeeds and the Elasticsearch write fails, they're now out of sync, and nothing notices.

##### Great solution: database as source of truth, Elasticsearch fed by change events

**Approach.** The Place Service only writes to PostgreSQL. Each change is published as an event on **Kafka** (either from the service, or by reading the database's change log, which is called change data capture or CDC). An **Indexer** consumes those events and updates Elasticsearch. If the indexer falls behind or crashes, it picks up from where it stopped.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    PS["Place Service<br/>- Handles add/update place"]
    PG[("PostgreSQL + PostGIS<br/>- Source of truth<br/>- All places")]
    K[["Kafka<br/>- place change events"]]
    IDX["Indexer<br/>- Consumes changes<br/>- Updates search index<br/>- Invalidates cache"]
    ES[("Elasticsearch<br/>- geo_point + text<br/>- Search layer")]
    SS["Search Service<br/>- Handles nearby search"]
    PS -->|"insert/update"| PG
    PG -->|"CDC"| K
    K --> IDX
    IDX -->|"reindex place"| ES
    SS -->|"geo_distance + filters"| ES
```

**Challenges.** Search is now eventually consistent: a new restaurant appears a second or two after it's saved. That's fine, our requirements said so. We also have Kafka and an indexer to run.

*(extra)* Hello Interview's proximity deep dive notes that BKD trees, like the one Elasticsearch uses, are built in write-once blocks, so constant updates are expensive. That's not a problem for restaurants, which barely change. It's a big problem for drivers, which is why moving points go somewhere else.

#### 4) What if the points move, like drivers or delivery riders?

Restaurants stay put. Drivers send a new position every few seconds. That changes the answer.

##### Bad solution: update PostGIS or Elasticsearch on every ping

**Approach.** Each driver ping is an `UPDATE` on PostGIS or a reindex in Elasticsearch.

**Challenges.** R-tree and BKD indexes are expensive to update constantly. Thousands of pings per second will swamp the database, and Elasticsearch only makes changes visible after a refresh, so locations lag.

##### Great solution: Redis geo for live positions, database for the record

**Approach.** Each ping is a `GEOADD` in Redis, which simply overwrites the driver's old position. Finding nearby drivers is a `GEOSEARCH`. Every 60 seconds or so, a background job copies positions to PostgreSQL for history and analytics, so the database isn't hit on every ping.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    D["Driver Client<br/>(iOS/Android)"]
    LS["Location Service<br/>- Receives pings every ~5s"]
    R[("Redis Geo<br/>- Live positions<br/>- GEOADD / GEOSEARCH")]
    PG[("PostgreSQL<br/>- All drivers<br/>- Location history")]
    M["Matching / Search<br/>- Finds nearby drivers"]
    D -->|"updateLocation()"| LS
    LS -->|"GEOADD"| R
    R -.->|"batch sync every ~60s"| PG
    M -->|"GEOSEARCH"| R
```

At around 50 bytes per point, a million drivers is only about 50 MB of memory.

**Challenges.**

- Drivers who go offline without telling us stay in the set. *(extra)* The Bunny lesson suggests putting a TTL on the key, but a TTL on a Redis key expires the whole set, not one member. The usual fix is a second sorted set of "last seen" times and a small job that removes anyone silent for more than ~30 seconds.
- Memory can be lost. Turn on persistence and replicas. Even a full loss heals itself within one ping interval.

See [Design Uber](19-uber-detailed.md) for the full version of this problem.

#### 5) How do we keep search latency low at 20,000 searches per second?

##### Bad solution: hit the search index on every request

**Approach.** Every search goes to Elasticsearch.

**Challenges.** It works, but it costs a lot of cluster capacity, and the same areas get searched over and over (downtown at lunch time).

##### Good solution: cache search results

**Approach.** Cache the list of place IDs returned for a search in Redis, keyed by the location, radius and filters, with a short TTL like 5 minutes.

**Challenges.** Two users 10 metres apart send slightly different coordinates, so the cache almost never hits. *(extra)* Round the user's location to a grid cell (for example a 6-character geohash) before building the key, so everyone in the same block shares a cache entry. Then post-filter by exact distance from the real location.

##### Great solution: a tiered setup

**Approach.** The Bunny lesson describes three tiers, each doing what it's best at:

1. **Redis (hot tier).** Cached results and the most popular places per city, with a ~10-minute TTL. Serves most traffic in a few milliseconds.
2. **Elasticsearch (search tier).** Handles cache misses and anything with text or complex filters. Around 50 ms.
3. **PostgreSQL + PostGIS (source of truth).** All places with full details. Handles writes and the rare query the other tiers can't answer.

The search flow is: try Redis, on a miss query Elasticsearch, cache the result, and return. Writes go to PostgreSQL, then flow to Elasticsearch through Kafka, and the indexer **invalidates** the affected Redis entries.

A few more tricks from the lesson:

- Always `LIMIT 20`. Users only look at the first page.
- Only compute exact distances for results you're about to show.
- Put read replicas in each region and route searches to the nearest one.

**Challenges.** More moving parts, and cache invalidation needs care: if a restaurant closes, it should disappear quickly. A short TTL is the safety net if an invalidation is missed.

#### 6) How do we search by a neighbourhood or city name instead of a radius?

Users often type "pizza in Brooklyn" rather than sharing their location. Neighbourhoods aren't circles. They're irregular shapes.

##### Good solution: polygon search at query time

**Approach.** Store each neighbourhood and city as a polygon. At query time, check which places fall inside it. PostGIS does this with `ST_Contains`, and Elasticsearch has a geo-shape filter.

```sql
SELECT p.*
FROM places p JOIN areas a ON a.name = 'Brooklyn'
WHERE ST_Contains(a.boundary, p.location::geometry);
```

**Challenges.** Checking whether a point is inside a complex shape is expensive. A detailed boundary can have thousands of corners. *(extra)* It helps to first filter by the polygon's bounding box, and to simplify the polygon to a few hundred points.

##### Great solution: precompute the area on write

**Approach.** Neighbourhood boundaries hardly ever change. So when a place is created or moved, work out which areas it's in once, and store those area IDs on the place (for example `areas: ["brooklyn", "new-york-city"]`). A search for "pizza in Brooklyn" becomes a simple keyword filter on that field, which is instant.

**Challenges.** If a boundary changes, we must recompute it for every place inside. That's rare and can run as a batch job.

#### 7) How do we scale out with sharding?

10M places fit on one machine, so storage isn't why we shard. We shard for read throughput, for keeping data near users, and in case the dataset grows (for example billions of points of interest).

##### Good solution: shard by region

**Approach.** Split by geography: US-West, US-East, Europe, Asia and so on. Route each search to its region based on the user's location. Searches are local, so almost every query hits exactly one shard.

**Challenges.** Load is uneven. New York has far more places and searches than Montana. And a search near a region border needs results from both sides.

##### Great solution: shard by geohash prefix, with scatter-gather at the edges

**Approach.** Use the first few characters of the geohash as the shard key, and map prefixes to shards with **consistent hashing**, so busy areas can be split across more shards and rebalancing is easier. You can combine both ideas: shard by region first, then by geohash prefix inside a region.

For a search, compute which cells the circle covers, send the query to every shard that owns one of those cells, and merge the results by distance. This is called **scatter-gather**. A small radius (under ~10 km) usually touches 1 or 2 shards. A large one may touch several.

**Challenges.** Big radius searches fan out to many shards, which is slower. Cap the radius, or switch to a coarser index for very wide searches.

*(extra)* Elasticsearch shards by document ID by default. You can pass a custom routing key, like a geohash prefix, so documents for one area land on the same shard.

---

### Final Design

After applying the "great" solutions, the whiteboard looks roughly like this:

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
    SS["Search Service<br/>- Handles nearby search<br/>- Rounds location for cache key<br/>- Exact distance post-filter"]
    PS["Place Service<br/>- Handles viewing a place<br/>- Handles add/update place<br/>- Computes geohash and areas"]
    CACHE[("Redis Cache<br/>- Hot search results<br/>- Popular places per city<br/>- TTL ~10 min")]
    ES[("Elasticsearch<br/>- geo_point + text + filters<br/>- Sharded by geohash/region")]
    PG[("PostgreSQL + PostGIS<br/>- Source of truth<br/>- GiST spatial index<br/>- Area polygons")]
    K[["Kafka<br/>- place change events"]]
    IDX["Indexer<br/>- Updates Elasticsearch<br/>- Invalidates cache"]
    C --> GW
    O --> GW
    GW -->|"searchNearby()"| SS
    GW -->|"getPlace()<br/>addPlace()<br/>updatePlace()"| PS
    SS -->|"check cache first"| CACHE
    SS -->|"on miss: geo + text query"| ES
    PS --> PG
    PG -->|"CDC"| K
    K --> IDX
    IDX --> ES
    IDX -.->|"invalidate"| CACHE
```

| Component | What it does |
|---|---|
| API Gateway & Load Balancer | Routing, authentication, rate limiting |
| Search Service | Nearby search. Checks the cache, queries Elasticsearch on a miss, post-filters by exact distance, sorts and paginates |
| Place Service | Place details and owner edits. Validates coordinates, computes geohash and area IDs |
| Redis Cache | Recent search results and popular places, short TTL |
| Elasticsearch | The search layer. Location, text and filters in one query |
| PostgreSQL + PostGIS | Source of truth for places and area polygons. Exact distances and shapes |
| Kafka + Indexer | Carries place changes from the database to Elasticsearch, and clears stale cache entries |

If the interviewer adds moving points (drivers), bolt on a **Location Service** writing to **Redis Geo** as in Deep Dive 4.

#### A search, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant U as Client
    participant G as API Gateway
    participant S as Search Service
    participant R as Redis Cache
    participant E as Elasticsearch
    U->>G: GET /places/search (lat, lng, radius, query)
    G->>S: forward after auth and rate limit
    S->>S: round location to a geohash cell for the cache key
    S->>R: get cached result for cell, radius, filters
    alt cache hit
        R-->>S: candidate place IDs
    else cache miss
        S->>E: geo_distance plus text and filters, sorted by distance
        E-->>S: top candidates
        S->>R: store result with a short TTL
    end
    S->>S: exact distance from the real location, filter, sort, take 20
    S-->>U: places with distances and nextCursor
```

---

### More Follow-up Questions *(extra)*

**How does geohash work, in one breath?**
Interleave the bits of latitude and longitude, write them in base 32, and you get a string where a shared prefix usually means "close together". Query your cell and its 8 neighbours, then filter by exact distance.

**Why not just use the bounding box with two indexes?**
The database typically uses one index per table scan, so it still pulls a whole latitude strip. Some databases can combine two indexes, but it's still far more rows than a spatial index returns.

**Haversine or something more exact?**
Haversine treats the Earth as a perfect sphere and is off by up to about 0.5%. That's fine for "1.2 km away". PostGIS `GEOGRAPHY` uses a more exact model of the Earth's shape if you need it.

**How do you pick the geohash length?**
Choose a cell roughly the size of your radius, then query it plus its 8 neighbours. Too short and you fetch far too many candidates. Too long and you'd need many more cells to cover the circle.

**What about S2 and H3?**
Both are encoded-key systems like geohash. Google's S2 projects the Earth onto a cube, so cells are roughly equal size everywhere, which geohash isn't near the poles. Uber's H3 uses hexagons, where all six neighbours are the same distance away, which makes "rings around me" queries cleaner. You rarely need to pick one in an interview. Explaining why a plain index fails matters more.

**Showing results on a map as the user drags it?**
That's a bounding-box query, not a radius. Elasticsearch has a `geo_bounding_box` filter, and it's cheaper than a distance query because there's no distance to compute.

**What if there are no results in 5 km?**
Widen the radius step by step (5, 10, 25 km) up to the server cap, or switch to "nearest 20 wherever they are".

**Ranking by more than distance?**
Fetch the top 100 or so by distance, then re-rank by a score that mixes distance, rating and popularity. Elasticsearch can do this with a function score that decays with distance.

---

### What is Expected at Each Level?

**Mid-level (E4).** A clear API and a working high-level design. Explain why a normal index on lat/long doesn't work for "nearby", and propose at least one real option, like geohash or PostGIS, including the "fetch candidates, then filter by exact distance" step. It's fine if the interviewer leads the deep dives.

**Senior (E5).** Move quickly through the basics, then go deep on indexing: compare at least two or three options (quadtree, geohash, PostGIS, Elasticsearch, Redis) with trade-offs, and handle the geohash boundary problem without being asked. Separate the source of truth from the search index and explain how they stay in sync. Talk about caching and sharding.

**Staff+ (E6+).** Drive the discussion. Ask early whether points are static or moving, and show how that changes the design. Reason about the read-heavy shape of the system, hot spots in dense cities, cross-shard searches near borders, and cache keys that actually hit. Bring real-world experience about what breaks in production.

---

### Common Mistakes

- Putting a B-tree on lat and lng and calling it a spatial index.
- Computing Haversine for every row in the table.
- Querying only one geohash cell and missing places just across the border.
- Forgetting the final exact-distance filter, so "within 5 km" returns places 6 km away.
- Using a single index for both moving drivers and static restaurants.
- Writing to the database and Elasticsearch separately from the service, so they drift apart.
- Caching on raw coordinates, so the cache never hits.
- No cap on the search radius.
- Reaching for sharding before noticing that 10M places fit on one machine.

[Back to index](#index)

---

## 5. Design Netflix (OTT Video Streaming) <a id="topic-netflix"></a>

> Based on the [Interview With Bunny OTT platform breakdown](https://www.interviewwithbunny.com/systemdesign/04) and the [video walkthrough](https://youtu.be/NH-f955mvGg). Diagram style follows the [Hello Interview YouTube breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/youtube). Short version: [05-netflix-recap.md](05-netflix-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Medium *(extra)*

---

### Understanding the Problem

**What is Netflix?** Netflix is an OTT ("over the top") platform. It streams movies and TV shows straight to people over the internet, with no cable or satellite company in between. Amazon Prime Video and Hotstar are the same kind of product. Users pay a monthly subscription, find something to watch, and press play on their phone, laptop or TV.

The system has two sides: **viewers** who sign up, search and watch, and **content creators** (the studio or content team) who upload titles.

#### Functional Requirements

Start by agreeing on what we're building. For a product like this, functional requirements are the "Users should be able to..." statements. Pick the few that matter and clearly park everything else "below the line".

**Core requirements**

1. Users should be able to create an account and subscribe to a plan.
2. Content creators should be able to upload movies and shows, along with metadata like title, description, genre and cast.
3. Users should be able to search for movies and shows by title or name.
4. Users should be able to watch a video in a resolution that suits their device and network (4K, 1080p, 720p, 480p and so on), with little or no buffering.

The source lists "watch without buffering" as its own feature. We fold it into requirement 4 here, because it's really about *how well* playback works, and we'll pick it up again as a non-functional requirement.

**Below the line (out of scope)**

- Personalised recommendations and home page rows.
- Resuming a video where you left off. We'll come back to this as a deep dive if there's time.
- Offline downloads on mobile.
- Live streaming, such as sports. *(extra)*
- Ratings, reviews and multiple profiles per account. *(extra)*

Naming a few out-of-scope features shows product sense and lets the interviewer pull one back in if they care about it.

*(extra)* Good clarifying questions to ask up front:

- Is this a fixed studio catalogue (Netflix) or user uploads (YouTube)? Fixed catalogue. That means uploads are rare and reads dominate.
- Global audience? Yes. That later justifies a CDN and regional storage.
- Live content? No, video on demand only.

#### Non-Functional Requirements

Non-functional requirements are the "The system should..." statements. They describe qualities, not features, and they're what drive the deep dives later.

**Core requirements**

1. The system should **scale** to about 200M registered users, 20M daily active users, and a catalogue of about 10k titles, each roughly an hour long.
2. The system should be **highly available** rather than strongly consistent for browsing, search and video metadata. If a new title shows up in search a few seconds late, nobody minds.
3. The system should be **strongly consistent for subscriptions and payments**. Someone who paid must get access, and nobody should be charged twice.
4. The system should offer **low-latency streaming with minimal buffering**: video starts within 2 to 3 seconds and keeps playing smoothly, even on a poor network.

**Below the line (out of scope)**

- Piracy protection (DRM). We'll touch on it in the follow-ups.
- Monitoring, analytics and alerting.
- Disaster recovery across regions.
- Easy deploys without downtime (CI/CD). *(extra)*

The split in requirements 2 and 3 is worth saying out loud. Almost everything in this system can be eventually consistent. Money is the exception.

#### Back-of-the-envelope numbers

You don't need to be precise. The point is to find what shapes the design.

- **Storage.** One hour of video, kept as the original plus every resolution we transcode it into, comes to roughly **40 GB**. 10k titles times 40 GB is about **400 TB**. Big, but plain blob storage handles that easily.
- **Bandwidth.** 20M daily users watching about 2 hours a day at an average of 5 Mbps is about 4.5 GB per user per day, or roughly **90 PB a day** in total. (The source rounds the per-user figure differently and gets a larger total. The order of magnitude is what matters.)
- **Peak.** If 10% of daily users watch at the same time in the evening, that's **2M concurrent streams**. At 5 Mbps each, that's **10 Tbps**. No fleet of application servers can push that. It has to come from a CDN.
- **Metadata.** 10k titles at about 5 KB each is **50 MB**. That fits in memory on one machine. User records, at about 1 KB each, add up to around 200 GB.
- **Uploads.** Maybe **100 new titles a day**. Transcoding one long 4K movie takes **30 to 60 minutes** even on parallel GPU machines.

So we really have two different problems. One is a small, read-heavy catalogue with a payment flow that must be correct. The other is a huge amount of video bytes that must reach people quickly, and those bytes should never pass through our own servers.

---

### The Set Up

#### Planning the Approach

Build the design one functional requirement at a time. Once each one works, use the non-functional requirements to pick the deep dives. Don't optimise before the basic flow works.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

#### Core Entities

A short list is enough to keep us and the interviewer on the same page. The source names the first four. The last two come from its database schema and diagram.

1. **User**: a customer. Name, email, hashed password, subscription status and when it expires.
2. **User Metadata**: extra details that change often or vary in shape, like devices, viewing patterns and preferences.
3. **Video**: one title. Title, description, genre, duration, content rating, release date.
4. **Video Metadata & Static Image**: everything around the title. Thumbnails and posters, cast and director, subtitle and audio tracks, and, importantly, where the playable files live: the manifest URL, the available resolutions and the processing status.
5. **Subscription & Plan**: which plan a user is on, when it started and ends. Plans define the price, the maximum resolution and how many screens can watch at once.
6. **Payment**: one charge, with its status and the id the payment gateway gave it.

##### Data model

If the interviewer wants columns, this is close to what the source proposes:

```text
users          (user_id, name, email UNIQUE, password_hash,
                subscription_status: ACTIVE | INACTIVE | CANCELLED,
                subscription_id, expire_date, metadata JSON)
plans          (plan_id, name, price, currency, max_resolution,
                max_screens, billing_period)
subscriptions  (subscription_id, user_id, plan_id,
                status: ACTIVE | CANCELLED | EXPIRED | PAYMENT_FAILED,
                start_date, end_date, payment_id, auto_renew)
payments       (payment_id, user_id, subscription_id, status)
video_metadata (video_id, title, description, genre[], actors[], director,
                duration, release_date, content_rating, language[],
                subtitle_tracks, audio_tracks, thumbnail_url, poster_url,
                manifest_url, resolutions[],
                processing_status: UPLOADING | PROCESSING | COMPLETED | FAILED)
```

A few details that pay off later:

- Users, plans, subscriptions and payments go in a relational database (MySQL or PostgreSQL), because subscriptions need transactions.
- Video metadata goes in a document store like MongoDB. A movie, a series episode and a documentary all carry slightly different fields, and a flexible schema handles that without migrations.
- The video files themselves never go in a database. They live in blob storage (S3).

#### API

**Register and log in.** The user signs up and gets back a token. Login and logout work the same way.

```text
POST /v1/users/register -> { userId, token }
Body: { name, email, password }
```

**List plans and subscribe.** The user sees the plans, picks one and pays.

```text
GET  /v1/subscription/plans -> Plan[]

POST /v1/subscriptions -> Subscription
Body: { planId, paymentDetails }
```

The source also puts `userId` in the subscribe body. We take it from the token instead (see the warning below).

**Upload a title.** The content creator sends the metadata and gets back an id and a place to upload the file. *(extra: the exact request shape is ours. The source only describes the Uploader's behaviour.)*

```text
POST /v1/videos -> { videoId, uploadUrl }
Body: { title, description, genre, actors, director, language, ... }
```

**Search.** Returns a page of partial video records: just enough to draw the result tiles.

```text
GET /v1/videos/search?q={name}&page={n} -> VideoSummary[]
```

**Video details.** Full metadata, thumbnails and available resolutions for one title.

```text
GET /v1/videos/{videoId} -> Video
```

**Start playback.** We check the subscription and return the URL of the video's manifest file. The player takes it from there.

```text
GET /v1/videos/{videoId}/play -> { manifestUrl, resumeFrom? }
```

The source also lists `GET /v1/videos/{videoId}/stream/{resolution}` for the video chunks. In practice those chunk requests are plain file downloads that go to the CDN, not to our API servers. That distinction matters a lot once we look at bandwidth.

**Report progress.** While playing, the client sends a small heartbeat so we know where the user stopped.

```text
POST /v1/videos/{videoId}/progress -> 204
Body: { positionSeconds, deviceId }
```

> **Don't trust the client.** Never take `userId`, prices or timestamps from the request body. The user comes from the session token, the server sets timestamps, and the price is looked up from the plan using `planId`.

---

### High-Level Design

We'll build this up one requirement at a time.

#### 1) Users can create an account and subscribe

The user signs up, picks a plan and pays. We need a front door, two services and a database.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>(Web, Mobile, TV)"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication & authorization<br/>- rate limiting"]
    US["User Service<br/>- Handles register, login, logout"]
    SS["Subscription Service<br/>- Lists plans<br/>- Creates subscriptions"]
    PS["Payment Service<br/>- Talks to the payment gateway"]
    PG["3rd Party<br/>Payment Gateway<br/>(Stripe, Razorpay)"]
    PDB[("Payment DB<br/>- paymentId<br/>- userId<br/>- status<br/>- subscriptionId")]
    subgraph UDB["User DB (MySQL)"]
        USER["User<br/>- id<br/>- name<br/>- email<br/>- password<br/>- subscription status<br/>- expire date"]
        PLAN["Plan<br/>- planId<br/>- price<br/>- maxResolution<br/>- maxScreens"]
        SUB["Subscription<br/>- id<br/>- userId<br/>- planId<br/>- status<br/>- endDate"]
    end
    C --> GW
    GW -->|"register()"| US
    GW -->|"getPlans()<br/>subscribe()"| SS
    US --> UDB
    SS --> UDB
    SS --> PS
    PS --> PG
    PS --> PDB
```

The components we need:

1. **Client**: the web, mobile or TV app.
2. **API Gateway & Load Balancer**: the single front door. It routes requests, checks who you are, and rate-limits.
3. **User Service**: registration, login and logout. Passwords are stored as a bcrypt hash, never in plain text.
4. **Subscription Service**: lists the plans and creates subscriptions.
5. **Payment Service**: wraps the third-party **Payment Gateway** (Stripe, Razorpay) and records each charge in the **Payment DB**.
6. **User DB**: users, plans and subscriptions.

How it works:

1. The user signs up with `POST /v1/users/register`. The User Service hashes the password, saves the user and returns a token.
2. The app calls `GET /v1/subscription/plans` to show Basic, Standard and Premium.
3. The user picks one and calls `POST /v1/subscriptions`. The Subscription Service checks the plan exists and asks the Payment Service to charge the user.
4. The Payment Service calls the gateway and records the payment.
5. On success, the Subscription Service saves an **ACTIVE** subscription with an end date, and updates the user's subscription status and expiry.

#### 2) Content creators can upload videos

A raw upload is one huge file, maybe a 50 GB 4K master. We can't stream that as is. Three ideas, each in one line:

- **Transcoding**: converting the video into other formats and sizes, for example 4K, 1080p, 720p, 480p and 360p.
- **Encoding**: compressing it with a codec like H.264 or H.265 at a chosen bitrate. A lower bitrate means a smaller file and lower quality.
- **Chunking**: cutting each version into small segments, 2 to 10 seconds long, plus a **manifest file** that lists them.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CC["Content Creator<br/>Client"]
    GW["API Gateway & Load Balancer"]
    UP["Uploader<br/>- Creates videoId<br/>- Stores raw file and metadata"]
    VE["Video Encoder<br/>- Transcodes to 4K, 1080p,<br/>720p, 480p, 360p<br/>- H.264 / H.265"]
    CH["Chunker<br/>- Splits encoded video into<br/>2-10 s segments<br/>- Generates manifest file<br/>(.m3u8 for HLS, .mpd for DASH)"]
    S3[("Blob Storage (S3)<br/>- raw video files<br/>- processed segments<br/>- image files")]
    subgraph VDB["Video Metadata DB (MongoDB)"]
        VM["Video<br/>- videoId<br/>- title<br/>- description<br/>- genre, actors<br/>- manifestUrl<br/>- resolutions<br/>- processingStatus"]
    end
    CC --> GW
    GW -->|"uploadVideo()"| UP
    UP -->|"raw file, images"| S3
    UP -->|"metadata, status PROCESSING"| VDB
    UP -->|"start processing"| VE
    VE -->|"read raw file"| S3
    VE --> CH
    CH -->|"segments + manifests"| S3
    CH -->|"save the manifest URL"| VDB
```

New components:

1. **Uploader**: creates a `videoId`, stores the raw file (plus thumbnail and poster images) in S3, and saves the metadata with status **PROCESSING**.
2. **Blob Storage (S3)**: holds raw files, processed segments, manifests and images.
3. **Video Metadata DB**: one document per title.
4. **Video Encoder**: transcodes the raw file into each resolution and bitrate.
5. **Chunker**: splits each encoded version into segments and writes the manifest files.

How it works:

1. The creator calls `POST /v1/videos` with the metadata and uploads the file.
2. The Uploader stores the raw file at `videos-raw/{videoId}/original.mp4` and images at `video-images/{videoId}/`. It saves the metadata with status **PROCESSING**.
3. The Video Encoder reads the raw file and produces one version per resolution.
4. The Chunker cuts each version into segments, writes them to `videos-processed/{videoId}/{resolution}/`, and generates the manifest files.
5. The Chunker saves the manifest URL and the list of resolutions in the Video Metadata DB and marks the title **COMPLETED**.

Running a 30 to 60 minute job inline like this is fragile. Deep Dive 3 makes it asynchronous and parallel.

#### 3) Users can search for movies and shows

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>(Web, Mobile, TV)"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication & authorization<br/>- rate limiting"]
    US["User Service"]
    SR["Search Service<br/>- Handles search by title or name"]
    UDB[("User DB")]
    subgraph VDB["Video Metadata DB (MongoDB)"]
        VM["Video<br/>- videoId<br/>- title<br/>- description<br/>- genre, actors<br/>- thumbnailUrl"]
    end
    C --> GW
    GW --> US
    GW -->|"search(q)"| SR
    US --> UDB
    SR -->|"find by title"| VDB
```

New component: **Search Service**, which takes a query and returns matching titles.

How it works:

1. The user types "Inception" and the app calls `GET /v1/videos/search?q=Inception`.
2. The API Gateway authenticates and forwards to the Search Service.
3. The Search Service queries the Video Metadata DB for titles that match.
4. It returns a page of partial records (id, title, thumbnail, duration, genre). Thumbnails load from S3 as the user scrolls.

This works for exact titles. It won't handle typos, searching by actor, or ranking well. Deep Dive 4 fixes that.

#### 4) Users can watch in the right resolution

Here's the key idea. Our servers don't send video. They only hand out a **manifest file**: a small text file that lists every available resolution and, for each one, the URLs of its segments. The video player on the device reads the manifest and downloads segments directly from storage, one after another.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>(Web, Mobile, TV)<br/>- Video player"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication & authorization<br/>- rate limiting"]
    US["User Service"]
    SR["Search Service"]
    PL["Play Service<br/>- Checks subscription<br/>- Sends the manifest file<br/>URL in the response"]
    UDB[("User DB<br/>- subscription status<br/>- expire date")]
    VDB[("Video Metadata DB<br/>- manifestUrl<br/>- resolutions")]
    S3[("Blob Storage (S3)<br/>- manifest files<br/>- video segments")]
    C --> GW
    GW --> US
    GW --> SR
    GW -->|"play(videoId)"| PL
    PL -->|"active subscription?"| UDB
    PL -->|"get manifest URL"| VDB
    C -.->|"fetch manifest,<br/>then video segments"| S3
```

New component: **Play Service**, which decides whether you may watch and tells your player where the video is.

How it works:

1. The user presses play. The app calls `GET /v1/videos/{videoId}/play`.
2. The Play Service checks the user has an active subscription that hasn't expired. If not, it returns **403** with an upgrade prompt.
3. It reads the manifest URL and available resolutions from the Video Metadata DB and returns the URL.
4. The player downloads the master manifest and sees, for example, 1080p at 8 Mbps, 720p at 5 Mbps and 480p at 2.5 Mbps.
5. It picks a resolution based on the device and the current network speed, and starts downloading segments.
6. Every few segments it measures the speed again. If the network gets worse, it switches to a lower resolution for the next segment.

This works, but it won't hold up. Every segment comes from one storage region, so a viewer far away waits. 10 Tbps at peak would melt any origin. Search is weak, uploads are fragile and payments have gaps. That's what the deep dives fix.

---

### Potential Deep Dives

Now we use the non-functional requirements to harden the design. At mid-level the interviewer may lead. At senior and staff, you should spot these problems yourself.

#### 1) How do we keep playback smooth when the network changes?

This is the question interviewers almost always ask: "How does adaptive bitrate streaming work?"

##### Bad solution: one big file per title

**Approach.** Store one MP4 per title and let the player download it from the start, playing as it goes.

**Challenges.** There's only one quality. If the file is 1080p and the user is on a weak mobile connection, the video stalls. Jumping to minute 80 means asking for byte ranges deep inside a huge file. And there's no way to adapt when the network changes halfway through.

##### Good solution: chunk the video at a single quality

**Approach.** Split the video into small segments, say 10 seconds each, and list them in a playlist. The player downloads segments in order and keeps a few ahead in its buffer. Seeking is easy: jump to the right segment.

**Challenges.** One quality still doesn't fit everyone. 4K on a phone on 3G stalls constantly. 480p on a big TV looks awful. And conditions change during a single viewing.

##### Great solution: adaptive bitrate streaming (HLS or DASH)

**Approach.** Transcode every title into several resolutions, and chunk every resolution at the **same time boundaries**. Write a **master manifest** that lists each resolution with its bitrate, and a playlist per resolution that lists its segments. The player then chooses the resolution **segment by segment**.

A master manifest in HLS looks like this:

```text
#EXTM3U
#EXT-X-STREAM-INF:BANDWIDTH=8000000,RESOLUTION=1920x1080
1080p/playlist.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=5000000,RESOLUTION=1280x720
720p/playlist.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=2500000,RESOLUTION=854x480
480p/playlist.m3u8
```

The player's logic is simple:

1. Measure throughput: segment size divided by how long it took to download.
2. Pick a resolution that fits. Roughly: above 8 Mbps use 1080p, 5 to 8 Mbps use 720p, 2.5 to 5 Mbps use 480p, below that 360p.
3. Keep 20 to 40 seconds of video buffered (3 to 5 segments ahead). If the buffer drops below about 10 seconds, step down a level before it runs dry.
4. If several segments fail in a row, drop two levels at once instead of one.

Example: a user starts on Wi-Fi at 8 Mbps and gets 1080p. They walk to another room and the connection drops to 3 Mbps. The player notices the next segment downloaded slowly and asks for the 480p version of the following segment. Playback never stops. The picture just gets a little softer.

**The keyframe detail.** A switch can only happen cleanly at a **keyframe**: a full picture that doesn't depend on earlier frames. So the encoder must place a keyframe at the start of every segment, in every resolution. Then at each segment boundary, the player can either continue at the same resolution or jump to another one, and the picture lines up. Without this, switching causes visible glitches.

The player also tracks three numbers that tell us how good playback is: **time to first frame** (target under 2 seconds), **rebuffering** (how often playback stalls) and **bitrate switches** (too many is annoying to watch).

**Challenges.** We store and transcode five or so versions of every title, which costs storage and compute. Keyframes must be aligned across all versions. And a player that switches too eagerly gives a flickery experience, so it needs some damping.

**HLS or DASH?** Both are "adaptive streaming over HTTP". Most platforms serve both.

| | HLS (HTTP Live Streaming) | DASH (Dynamic Adaptive Streaming over HTTP) |
|---|---|---|
| Who made it | Apple | MPEG (open standard) |
| Manifest | `.m3u8` playlist | `.mpd` XML file |
| Segments | `.ts` (or `.m4s`) | `.m4s` (fragmented MP4) |
| Codecs | Mostly H.264, can do H.265 | Any: H.264, H.265, VP9, AV1 |
| Where it plays | Native on Safari and iOS, most TVs. Chrome and Firefox via hls.js | Chrome, Firefox, Edge via dash.js. Not Safari |

So in practice: HLS for Apple devices, DASH for everything else.

#### 2) How do we deliver video fast to millions of viewers worldwide?

We need 10 Tbps at peak, to viewers on every continent, with segments arriving in tens of milliseconds.

##### Bad solution: serve every segment from S3

**Approach.** This is our high-level design. The player downloads segments straight from one S3 bucket in one region.

**Challenges.** A viewer in Mumbai fetching from a US bucket waits 200 ms or more per request. And one storage region can't serve 10 Tbps. It's slow, expensive and a single point of failure.

##### Good solution: put a CDN in front of storage

**Approach.** A **CDN** (content delivery network) is a large set of cache servers, called edge locations or PoPs, spread around the world. DNS sends each viewer to the nearest one. The edge checks its cache. On a hit, it serves the segment in 10 to 50 ms. On a miss, it fetches from S3 (the "origin"), keeps a copy for next time, and serves it.

The Play Service now returns a **signed CDN URL** for the manifest, valid for about 4 hours. The signature proves the URL came from us, so people can't share or hotlink it.

**Challenges.** The first viewer of each segment in each region pays the slow miss. When a big new season drops, thousands of edges miss at the same moment and all hit the origin together. And rarely watched titles ("the long tail") have low hit rates.

##### Great solution: a multi-tier CDN with pre-warming

**Approach.** Add layers and get ahead of demand:

1. **Origin shield.** A middle cache between the edges and S3. When 100 edges miss on the same segment, the shield turns that into a single request to the origin. That cuts origin load by about 90%.
2. **Pre-warm popular releases.** We know when a new season launches, so we push its segments to the edges before launch. The first viewer gets a cache hit.
3. **Regional storage.** Keep copies of the files in S3 buckets in several regions (US, EU, Asia) so a miss travels a short distance.
4. **Sensible caching rules.** Segments never change once written, so cache them for a long time (24 hours or more) and evict with LRU (least recently used). Compress manifest files with gzip or Brotli. Don't bother compressing segments, they're already compressed.

With this, about **95% of requests** are served from an edge in **under 50 ms**, and only about 5% ever reach S3.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>- Video player"]
    PL["Play Service<br/>- Returns signed<br/>manifest URL"]
    CDN["CDN Edge<br/>- Manifest file<br/>- Video chunks<br/>- Nearest PoP to the user"]
    SH["Origin Shield<br/>- Collapses repeated misses"]
    S3[("S3 (regional buckets)<br/>- video files<br/>- image files")]
    C -->|"play(videoId)"| PL
    C -.->|"GET manifest and segments"| CDN
    CDN -->|"in case of miss"| SH
    SH -->|"in case of miss,<br/>fetch from S3"| S3
```

**Challenges.** CDN bandwidth is by far the biggest bill in the whole system, tens of millions of dollars a month at list price. The levers are a high cache hit rate, better compression (below) and volume deals with the CDN provider.

*(extra)* Netflix goes one step further with **Open Connect**: its own cache servers placed inside internet providers' networks. Because the catalogue is known in advance, it fills those boxes overnight with what each region is likely to watch the next day.

#### 3) How do we process uploads reliably and quickly?

A 2-hour 4K movie takes 30 to 60 minutes to transcode even with good hardware. Uploads are rare, but each one is heavy.

##### Bad solution: transcode inside the upload request

**Approach.** The Uploader receives the file and transcodes it right there before replying.

**Challenges.** The request runs for an hour and times out. If the server restarts, all the work is lost and nobody knows the title is stuck. One big upload ties up a server that should be handling other requests.

##### Good solution: an asynchronous queue

**Approach.** The Uploader stores the raw file in S3 using a **multipart upload** (the file goes up in parallel pieces, and a failed piece can be retried on its own). When the upload completes, it publishes a `video.uploaded` event with `{videoId, s3Path}` to a queue such as Kafka or SQS, and replies right away. A worker picks up the event, transcodes, chunks, writes the results and updates the title's status.

**Challenges.** A single worker does all five resolutions one after another, so it's slow. If the worker dies near the end, the whole job starts over.

##### Great solution: a parallel, auto-scaling pipeline

**Approach.**

1. Split the work. Each resolution is a separate job on its own GPU machine, so all five run at the same time. That's how a long 4K movie finishes in about 30 minutes.
2. Scale the workers based on queue depth, for example between 10 and 100 machines.
3. Use **spot instances** (spare cloud capacity sold cheaply that can be taken back at short notice). Transcoding is a batch job, so an interruption just means a retry.
4. Make every job safe to retry. Output paths are fixed by `videoId`, resolution and segment number, so a retry simply overwrites the same files.
5. Track progress in the title's `processing_status` (UPLOADING, PROCESSING, COMPLETED, FAILED). When everything is done, the Chunker saves the manifest URL and publishes `video.transcoded`, which lets search pick up the new title.

The storage layout ends up like this:

```text
videos-raw/{videoId}/original.mp4
videos-processed/{videoId}/master.m3u8
videos-processed/{videoId}/{resolution}/playlist.m3u8
videos-processed/{videoId}/{resolution}/segment_001.ts, segment_002.ts, ...
video-images/{videoId}/thumbnail.jpg, poster.jpg
subtitles/{videoId}/{language}.vtt
```

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UP["Uploader<br/>- Multipart upload to S3<br/>- Publishes video.uploaded"]
    K[["Kafka<br/>(for video processing)"]]
    VE["Video Encoder workers<br/>- One job per resolution<br/>- GPU spot instances<br/>- Scale on queue depth"]
    CH["Chunker<br/>- Splits into segments<br/>- Generates manifest file"]
    S3[("S3<br/>- video files<br/>- image files")]
    VDB[("Video Metadata DB")]
    UP -->|"raw file"| S3
    UP -->|"status PROCESSING"| VDB
    UP -->|"video.uploaded"| K
    K --> VE
    VE -->|"read raw file"| S3
    VE --> CH
    CH -->|"segments + manifests"| S3
    CH -->|"save the manifest file URL,<br/>status COMPLETED"| VDB
```

**Challenges.** More moving parts: a queue, a worker fleet, and logic to know when all five jobs for a title are done. Spot interruptions add retries. For a handful of uploads a day that's still clearly worth it, because a stuck title means a missed launch.

*(extra)* Netflix also splits the source file itself into time-based chunks and transcodes those chunks in parallel, then stitches the results. That turns an hour-long job into minutes.

#### 4) How do we make search fast and forgiving?

Users misspell titles, search by actor, and expect the popular result first.

##### Bad solution: a LIKE query on the metadata database

**Approach.** `WHERE title LIKE '%incep%'` on the Video Metadata DB.

**Challenges.** A leading wildcard can't use an index, so every search scans every title. No typo tolerance, no searching across actors and description at once, and no sensible ranking.

##### Good solution: Elasticsearch, written to by the app

**Approach.** Use **Elasticsearch**, a search engine built on an **inverted index** (a map from each word to the titles that contain it), so full-text lookups are fast. Whenever a title is created or changed, the service writes to both the metadata DB and Elasticsearch. *(extra: the source goes straight to the CDC version below.)*

**Challenges.** Writing to two systems from the app is a "dual write". If one write fails, the two drift apart, and the search index quietly shows stale or missing titles.

##### Great solution: Elasticsearch fed by CDC, with a Redis cache

**Approach.**

1. **CDC** (change data capture) streams every change in the Video Metadata DB into Kafka. An indexer reads those events and updates Elasticsearch. The database stays the single source of truth, and new titles become searchable within a second or two.
2. Index the fields that people search: `title`, `description`, `actors`, `director` as text, and `genre`, `language` as exact-match keywords for filters.
3. Boost title matches (for example three times more weight than description) and sort by a `popularity_score` built offline from view counts, rating and recency.
4. Cache popular queries in **Redis** for about 10 minutes, keyed by a hash of the query plus filters. Popular searches like a just-released show then skip Elasticsearch entirely.

Searches come back in **under 100 ms**.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    SR["Search Service<br/>- Builds the query<br/>- Applies filters"]
    R[("Redis<br/>- Popular search results<br/>- TTL 10 min")]
    ES[("Elastic Search<br/>- title, actors, director<br/>- genre, language filters<br/>- popularity score")]
    VDB[("Video Metadata DB<br/>(MongoDB)")]
    K[["Kafka"]]
    SR -->|"check cache"| R
    SR -->|"on miss"| ES
    VDB -->|"CDC"| K
    K -->|"index changes"| ES
```

*(extra)* For type-ahead suggestions, add a separate index using edge n-grams (indexing "inc", "ince", "incep" and so on) and debounce keystrokes on the client by about 300 ms.

**Challenges.** Search is now eventually consistent: a new title can take a second or two to appear. That's fine under our requirements. It's one more cluster to run and monitor.

#### 5) How do we keep subscriptions and payments consistent?

This is the one place we need strong consistency. A user who paid must get access. A user must never be charged twice.

##### Bad solution: trust the client

**Approach.** The app opens the payment page, and when the user comes back, the app tells our server "payment done" and we mark them active.

**Challenges.** Anyone can fake that call and watch for free. And if the user closes the app right after paying, we never hear about it, so they paid but have no access.

##### Good solution: charge synchronously in the request

**Approach.** The Subscription Service calls the payment gateway inside the `POST /v1/subscriptions` request, waits for the result, and writes the subscription.

**Challenges.** Many payments need an extra step from the user, such as 3-D Secure, so they can't finish inside one request. If our service crashes after the charge but before saving, the user paid and got nothing. If the client retries, we might charge twice.

##### Great solution: payment intent, webhook and events

**Approach.**

1. The Subscription Service checks the plan and asks the Payment Service to create a **payment intent** with the gateway, carrying `userId` and `planId` as metadata. It returns that to the client, which completes payment directly with the gateway.
2. When the payment succeeds, the gateway calls our **webhook** (`POST /webhooks/payment`). We verify its signature so nobody can fake it.
3. **Idempotency check.** If we've already processed this `paymentId`, we return 200 and stop. Gateways retry webhooks, so this matters.
4. In **one transaction**, we insert the subscription as ACTIVE (start now, end in 30 days) and record the payment. Either both happen or neither does.
5. We publish `subscription.created` to Kafka. A **consumer** updates the user's subscription status and expiry in the User DB, and the **Notification Service** sends a welcome email.

The strong consistency lives where the money is: the subscription and payment rows. The copy on the user record may lag by a second.

**Renewal and cancellation.** A daily job finds subscriptions ending in the next 3 days and triggers renewal (or the gateway charges automatically). If payment fails, we notify the user and give a **7-day grace period** before downgrading. Cancelling marks the subscription CANCELLED but keeps access until `end_date`.

**Checking access on play.** Every play request needs "does this user have an active plan, and does it allow this?" We cache `user:{userId}:subscription` in Redis for about an hour and delete it whenever the subscription changes. The plan also tells us the **maximum resolution** (Basic 720p, Standard 1080p, Premium 4K) and the **number of screens** allowed at once.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    SS["Subscription Service<br/>- Validates plan<br/>- Handles payment webhook<br/>- Writes subscription in a transaction"]
    PS["Payment Service<br/>- Creates payment intent"]
    PG["3rd Party<br/>Payment Gateway"]
    PDB[("Payment DB (MySQL)<br/>- paymentId<br/>- userId<br/>- status<br/>- subscriptionId")]
    K[["Kafka<br/>subscription.created"]]
    CO["Consumer<br/>- Will update the User DB"]
    NS["Notification Service<br/>- Welcome and payment<br/>failure emails"]
    UDB[("User DB")]
    SS --> PS
    PS --> PG
    PS --> PDB
    PG -.->|"payment webhook"| SS
    SS --> K
    K --> CO
    CO --> UDB
    K --> NS
```

*(extra)* Saving to the database and then publishing to Kafka are two steps, and a crash between them loses the event. The usual fix is a **transactional outbox**: write the event to an outbox table in the same transaction, and have a separate process publish it.

**Challenges.** More pieces: webhooks, an event pipeline and a renewal job. But this is money, so correctness wins.

#### 6) How do we let users resume where they left off?

This was below the line, but the source covers it and it's a common follow-up. The client sends a heartbeat every 10 seconds with its current position.

How much traffic is that? With 2M people watching at peak, one heartbeat every 10 seconds each is about **200k writes per second**. (The source quotes 2M per second by counting all 20M daily users at once. Either way, it's far too much for a single relational database.)

##### Bad solution: write every heartbeat to PostgreSQL

**Approach.** Update a `watch_progress` row on every heartbeat.

**Challenges.** Hundreds of thousands of row updates per second on a relational database means lock contention and a database that can't keep up. And nearly every write gets overwritten 10 seconds later anyway.

##### Good solution: write straight to Cassandra

**Approach.** Use **Cassandra** (or DynamoDB), which is built for heavy write traffic. Partition by `user_id` and sort by `watched_at`, newest first, so "what did this user watch recently" is one fast read.

**Challenges.** It handles the writes, but we're still doing a disk write for every heartbeat, and every resume reads from the database.

##### Great solution: Redis for the hot position, batched into Cassandra

**Approach.**

1. Each heartbeat updates a Redis hash `watch_progress:{userId}:{videoId}` with the current time and a timestamp. It expires after 7 days.
2. Every 60 seconds, a background job writes the latest positions to Cassandra in a batch. Cassandra keeps the long-term watch history.
3. When the user presses play, the Play Service reads Redis and returns `resumeFrom`. The player seeks to that spot.
4. Each progress update also goes out as a `video.watched` event on Kafka, which feeds analytics and recommendations.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>- Heartbeat every 10 s"]
    GW["API Gateway & Load Balancer"]
    PL["Play Service<br/>- Saves progress<br/>- Returns resumeFrom"]
    R[("Redis<br/>- watch_progress per user + video<br/>- TTL 7 days")]
    WH[("Watch History<br/>(Cassandra)<br/>- partition: userId<br/>- sort: watchedAt desc")]
    K[["Kafka<br/>video.watched"]]
    AN["Analytics & Recommendation<br/>consumers"]
    C --> GW
    GW -->|"progress()"| PL
    PL --> R
    R -->|"batch write every 60 s"| WH
    PL --> K
    K --> AN
```

**Challenges.** If Redis crashes, we can lose up to a minute of positions. The worst case is a user rewatching the last minute of an episode. Replicas and Redis persistence (AOF) make even that rare.

---

### Final Design

After applying the "Great" solutions, the whiteboard should look roughly like this:

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>(Web, Mobile, TV)<br/>- Picks resolution based on<br/>bandwidth and plan<br/>- Requests next segment<br/>at each keyframe"]
    CC["Content Creator<br/>Client"]
    CDN["CDN<br/>- Manifest file<br/>- Video chunks<br/>- In case of miss, fetch from S3"]
    GW["Load Balancer +<br/>API Gateway<br/>- Routing<br/>- Rate Limiting<br/>- Authorization & Authentication"]
    US["User Service"]
    SR["Search Service"]
    PL["Play Service<br/>- Checks subscription<br/>- Sends the manifest<br/>file URL in the response"]
    SS["Subscription Service"]
    PS["Payment Service"]
    PG["Payment Gateway"]
    PDB[("Payment DB<br/>(MySQL)")]
    NS["Notification Service"]
    CO["Consumer<br/>- Updates User DB"]
    KS[["Kafka<br/>subscription events"]]
    UP["Uploader"]
    KV[["Kafka<br/>for video processing"]]
    VE["Video Encoder<br/>- H.264, H.265<br/>- 480p, 720p, 1080p, 4K"]
    CH["Chunker<br/>- 2-10 s segments<br/>- .m3u8 for HLS, .mpd for DASH"]
    S3[("S3<br/>- video files<br/>- image files")]
    ES[("Elastic Search")]
    R[("Redis<br/>- search cache<br/>- watch progress<br/>- subscription cache")]
    WH[("Watch History<br/>(Cassandra)")]
    subgraph UDB["User DB (MySQL)"]
        USER["User<br/>- name<br/>- email<br/>- password<br/>- subscription status<br/>- expire date"]
        SUB["Subscription<br/>- planId<br/>- status<br/>- endDate"]
    end
    subgraph VDB["Video Metadata DB (MongoDB)"]
        VM["Video<br/>- title<br/>- description<br/>- structure varies by<br/>content type<br/>- manifestUrl"]
    end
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

| Component | What it does |
|---|---|
| Load Balancer + API Gateway | Routing, authentication, authorization, rate limiting |
| User Service | Register, login, logout |
| User DB (MySQL) | Users, plans, subscriptions |
| Search Service | Full-text search with filters |
| Elastic Search | Search index, kept in sync from the metadata DB through CDC |
| Redis | Popular search results, watch progress, cached subscription status |
| Play Service | Checks the subscription and plan, returns the signed manifest URL and resume point, records progress |
| CDN (with origin shield) | Serves manifests and video segments from the edge, about 95% hit rate |
| S3 | Raw uploads, processed segments, manifests, images, subtitles |
| Uploader | Creates the title, multipart upload to S3, publishes `video.uploaded` |
| Kafka (video processing) | Queues transcoding work so it survives crashes and spikes |
| Video Encoder | Transcodes into each resolution and bitrate, one job per resolution |
| Chunker | Splits into segments, writes HLS and DASH manifests, saves the manifest URL |
| Video Metadata DB (MongoDB) | One flexible document per title |
| Subscription Service | Plans, payment webhook, subscription transaction, renewals |
| Payment Service, Payment DB, Payment Gateway | Charges and payment records |
| Kafka (subscription events), Consumer, Notification Service | Updates the user record and sends emails after subscription changes |
| Watch History (Cassandra) | Long-term watch history, partitioned by user |

#### Pressing play, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant U as Client Player
    participant GW as API Gateway
    participant P as Play Service
    participant R as Redis
    participant V as Video Metadata DB
    participant CDN as CDN Edge
    participant S3 as S3 Origin
    U->>GW: GET /v1/videos/videoId/play
    GW->>P: forward with userId from token
    P->>R: get cached subscription and resume position
    R-->>P: ACTIVE, plan Standard, resume at 1245 s
    P->>V: get manifest URL and resolutions
    V-->>P: master manifest URL
    P-->>U: signed manifest URL and resumeFrom
    U->>CDN: GET master manifest
    CDN-->>U: list of resolutions
    loop every segment
        U->>CDN: GET next segment at chosen resolution
        alt cache hit
            CDN-->>U: segment in 10 to 50 ms
        else cache miss
            CDN->>S3: fetch segment
            S3-->>CDN: segment
            CDN-->>U: segment
        end
        U->>U: measure speed and buffer, pick resolution for next segment
    end
```

#### Video processing lifecycle *(extra)*

```mermaid
stateDiagram-v2
    [*] --> UPLOADING: creator starts upload
    UPLOADING --> PROCESSING: raw file in S3
    UPLOADING --> FAILED: upload aborted
    PROCESSING --> COMPLETED: all resolutions and manifests written
    PROCESSING --> FAILED: transcoding keeps failing
    FAILED --> PROCESSING: retry
    COMPLETED --> [*]
```

Only titles in COMPLETED show up in search and can be played.

---

### More Follow-up Questions

Most of these come from the source's interview Q&A. Ones marked *(extra)* don't.

**How do you stop people pirating the content?**
Use **DRM** (digital rights management). Segments are encrypted during packaging. To play, the player asks a **license server** for the decryption key, and the server only gives it if the user's subscription is active and the device is allowed. There are three DRM systems to support: Widevine (Chrome, Android), FairPlay (Apple) and PlayReady (Microsoft). Add signed URLs that expire, limits on concurrent streams, and invisible watermarks that identify the account if a copy leaks.

**How do you keep storage and bandwidth costs down?**
Bandwidth dominates, so a high CDN hit rate is the first lever. Then better codecs: H.265 compresses about 40 to 50% better than H.264, and AV1 better still, at the cost of slower encoding and less device support. Only make 4K versions for titles likely to be watched in 4K. Move old, rarely watched titles to cheaper storage tiers (S3 Infrequent Access, then Glacier) with lifecycle rules. Run transcoding on spot instances.

**A new season drops at midnight. What happens?**
Pre-warm the CDN with the first episodes before launch, scale up the API servers ahead of time, and have the player preload the first 2 or 3 segments of the next episode while the current one finishes, so binge-watchers start instantly.

**How do you enforce "2 screens at once" on the Standard plan?**
Keep a record of active playback sessions per user, refreshed by the heartbeat. On each play request, count the user's active sessions. If it's already at the plan's `max_screens`, return 403 with a "too many devices" message. Sessions that stop sending heartbeats expire on their own.

**How do recommendations work?**
The `video.watched` events feed a recommendation pipeline. It combines "people who watched X also watched Y" (collaborative filtering) with "similar genre and cast" (content-based) and a trained model. A nightly batch job computes the top picks per user and stores them in Redis for 24 hours.

**What if a whole region goes down?**
Run in several regions. S3 replicates video across regions, the relational database streams to a standby in another region, and Cassandra replicates across data centres. DNS health checks move traffic to the healthy region within minutes. The CDN keeps serving whatever it already has cached, which is most of the traffic, so many viewers won't notice.

**How do you track how well playback is going?**
The player sends events (started, paused, finished, buffering, quality switch, error) to Kafka. A stream processor like Flink aggregates them into dashboards: concurrent viewers, buffering ratio, CDN hit rate, top titles by region. Raw events land in an S3 data lake for later analysis.

**How do offline downloads work?**
The mobile app downloads the encrypted segments plus a license that expires, for example after 30 days or when the subscription ends. Without a valid license, the files on the phone won't play.

**How do thumbnails stay fast?**
Generate a few sizes per image, serve WebP (about 30% smaller than JPEG) through the CDN, and load them lazily as the user scrolls.

**How would live streaming change this design?** *(extra)*
You can't transcode ahead of time. The encoder and chunker run continuously on the incoming feed, segments are shorter (a few seconds or less), the manifest keeps changing, and the CDN must cache very fresh content. Latency targets change from "starts in 2 seconds" to "a few seconds behind real life".

**Is the same bitrate ladder right for every title?** *(extra)*
No. A cartoon with flat colours looks perfect at a much lower bitrate than an action movie. Netflix's "per-title encoding" analyses each title and picks its own set of bitrates, which saves a lot of bandwidth.

---

### What is Expected at Each Level? *(extra)*

**Mid-level (E4).** Mostly breadth. Clear requirements, API and entities, and a working high-level design that separates the API servers from video delivery: blob storage for the files, a manifest from the Play Service, the player fetching segments. Knowing that videos are transcoded into several resolutions and chunked. It's fine if the interviewer drives the deep dives.

**Senior (E5).** Move quickly through the high-level design, then go deep on **at least two** of: adaptive bitrate streaming (including the keyframe detail), CDN design, the transcoding pipeline, and search with CDC. Explain why money needs strong consistency and everything else doesn't, and handle the payment webhook and idempotency properly.

**Staff+ (E6+).** Go deep on **three or more** areas and spot problems before being asked: the bandwidth numbers that force a CDN, launch-day cache misses, dual writes drifting, the outbox problem, cost levers like codecs and storage tiers. Bring real-world experience. The interviewer should only need to steer, not lead.

---

### Common Mistakes

- Streaming video bytes through the application servers instead of from a CDN.
- Transcoding inside the upload request instead of in an asynchronous, queue-based pipeline.
- Forgetting that adaptive switching needs a keyframe at the start of every segment.
- Storing one resolution only, or one big file per title.
- Writing every progress heartbeat straight to a relational database.
- Searching with `LIKE '%...%'` on the main database.
- Marking a subscription active on the client's word, or without an idempotency check on the payment webhook.
- Taking `userId` or the price from the request body.
- *(extra)* Treating the whole system as strongly consistent. Only payments and subscriptions need it.
- *(extra)* Spending time on recommendations before playback works.

---

### Real-World Trivia *(extra)*

Nice to drop in at senior or staff level. Don't build your answer around it.

- **Open Connect** is Netflix's own CDN. Its cache appliances sit inside internet providers' networks and are filled during quiet hours with what's likely to be watched next.
- Netflix popularised **per-title encoding** in 2015, choosing a separate bitrate ladder for each title instead of one fixed ladder for everything.
- Netflix built **Chaos Monkey**, which randomly shuts down production servers to prove the system survives failures.
- Netflix is one of the largest users of **Cassandra**, and runs its own caching layer, **EVCache**, built on memcached.

[Back to index](#index)

---

## 6. Design an E-commerce Platform (Amazon) <a id="topic-ecommerce-amazon"></a>

> Based on the [Interview With Bunny e-commerce breakdown](https://www.interviewwithbunny.com/systemdesign/03) and the [video walkthrough](https://youtu.be/-wJuExkI97s). Short version: [06-ecommerce-amazon-recap.md](06-ecommerce-amazon-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Medium

---

### Understanding the Problem

**What is Amazon?** Amazon (or Flipkart) is an online store. People search for things like phones, laptops, books, watches or shoes, look at the details, add them to a cart, pay, and then track the order until it arrives.

Everything goes through one backend that serves the **web** and **mobile apps**.

#### Functional Requirements

Start by agreeing on what we're building. These are the "Users should be able to..." statements. Keep the list short and park everything else "below the line".

**Core requirements**

1. Users should be able to search for products by title or name.
2. Users should be able to view a product's details: description, images, available quantity and reviews.
3. Users should be able to pick a quantity and add the item to their cart.
4. Users should be able to check out and pay.
5. Users should be able to check the status of their order.
6. The system should handle purchases of items with **limited stock**, so we never sell more than we have.

The last one reads like a feature, but it's really a correctness rule on top of checkout. We'll build it into the checkout flow and then spend a whole deep dive on it.

**Below the line (out of scope)**

- Writing reviews and ratings (we only show them).
- Sellers listing products and managing their catalog.
- Recommendations and personalisation.
- Returns and refunds.
- Warehouse picking and delivery routing.

*(extra)* Good clarifying questions to ask up front:

- Do we sell our own stock, or is it a marketplace with many sellers? Assume our own stock for now.
- Do we need guest checkout? Assume users are logged in, and treat guest carts as a follow-up.
- Are flash sales in scope? Not in the first pass, but be ready to discuss them.

#### Non-Functional Requirements

These are the "The system should..." statements. They're what drive the deep dives later.

**Core requirements**

1. The system should give **low-latency search**: under 500 ms, including filters.
2. The system should be **highly available for browsing** (search and product pages) and **strongly consistent for placing orders**. Seeing a price that's a second old is fine. Selling the same last item to two people is not.
3. The system should never **oversell** limited stock. Inventory updates need strong consistency.
4. The system should charge each order **exactly once**, even when requests are retried.
5. The system should handle **10M monthly active users**, **100M+ products** and **100K searches per second** at peak sales events.

**Below the line (out of scope)**

- Security, fraud detection and GDPR.
- Monitoring, logging and alerting.
- CI/CD and zero-downtime deploys.

A good line to say out loud: "This is a CAP trade-off that changes per feature. Browsing picks availability. Ordering picks consistency."

#### Back-of-the-envelope numbers

You don't need to be exact. The point is to see where the pressure is.

- **10 orders per second** on a normal day, around **100 per second** during sales. That's small.
- **100K searches per second** at peak. That's about **10,000 times** more reads than orders. This is a read-heavy system, and search is the hot path.
- **100M products at ~5 KB each is ~500 GB** of catalog data. The search index is around **300 GB**.
- **100M orders a year at ~2 KB is ~200 GB a year**, which is why we'll partition orders by month later.
- About **50K–100K users online** at a normal time, and up to **1M** during a big sale.

So we have two very different problems. A huge amount of browsing that has to be fast and can be a little stale, and a small amount of checkout and payment that has to be exactly right.

---

### The Set Up

#### Planning the Approach

We'll build the design one functional requirement at a time. Once the basic flow works, we'll use the non-functional requirements to pick the deep dives.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

#### Core Entities

A short list is enough to start.

1. **User**: a customer. Name, email, password hash, a list of addresses and saved payment methods.
2. **Product**: something we sell. Title, category, price, currency, description, images and quantity. Different kinds of products have very different attributes (a phone has RAM, a book has an author).
3. **Cart**: what a user plans to buy. It belongs to a user and holds items, each with a product, quantity, price and currency.
4. **Order**: a confirmed purchase. The user, the items, the total and a status.
5. **Checkout**: the flow that turns a cart into a paid order. It tracks stock checks and payment along the way.

Two more show up once we design the flow: **Inventory** (how much stock we really have) and **Payment** (the record of a charge).

##### Data model

If the interviewer wants columns, this is a reasonable starting point. Notice that each service gets the database that suits it. We'll explain why in Deep Dive 7.

```text
users      (MySQL)      user_id, name, email UNIQUE, password_hash, addresses JSON
products   (MongoDB)    product_id, title, category, price, qty, currency,
                        description, images[], specifications{ ... }
carts      (Postgres)   cart_id, user_id
cart_items (Postgres)   cart_id, product_id, qty, price, currency
                        PRIMARY KEY (cart_id, product_id)
inventory  (Postgres)   product_id PK, qty, reserved_qty, warehouse_id, last_updated
orders     (MySQL)      order_id, user_id, items JSON, total, status,
                        payment_id, shipping_address JSON, created_at INDEXED
payments                payment_id PK (from gateway), order_id UNIQUE,
                        amount, status, timestamp
```

A few details that pay off later:

- `inventory.reserved_qty` holds stock for people who are in the middle of paying. Available stock is `qty - reserved_qty`.
- `payments.order_id` is unique, so one order can never have two successful payments.
- `products.specifications` is a free-form object. That's the reason we use a document database for products.

#### API

**Search products.** Returns a page of lightweight product results, not full details.

```text
GET /v1/product/search?q={searchTerm}&category=&priceMax=&sortBy=&page= -> List<ProductSummary>
```

**View a product.** Returns the full product, including images, available quantity and a review summary.

```text
GET /v1/product/{productId} -> Product
```

**Manage the cart.** Add an item, read the cart, change a quantity or remove an item.

```text
POST   /v1/cart/add                          -> cartId
Body: { productId, qty }
GET    /v1/cart/{userId}                     -> Cart
PATCH  /v1/cart/{cartId}/items/{productId}   -> Cart
Body: { qty }
DELETE /v1/cart/{cartId}/items/{productId}   -> Cart
```

**Check out.** Turns the cart into an order. Stock is checked and held here.

```text
POST /v1/checkout -> orderId
Body: { cartId, shippingAddressId, paymentMethodId }
```

**Pay.** Starts payment for an order.

```text
POST /v1/payment -> paymentUrl
Body: { orderId }
```

**Order status.**

```text
GET /v1/status/{orderId} -> OrderStatus
```

The payment provider also calls us back when a payment finishes. That's a server-to-server webhook, not something the app calls.

```text
POST /webhooks/payment
Body: { orderId, paymentId, status, amount }   (signed by the gateway)
```

> **Don't trust the client.** The original whiteboard sends "all product ids with qty and price" to checkout. Be careful with that. Anyone can edit a request and change a price. The safer version sends just the `cartId`, and the server looks up the current price and stock itself. The same goes for `userId`: it should come from the login token, not the URL or body.

*(extra)* With that rule, `GET /v1/cart/{userId}` can simply become `GET /v1/cart`, with the user taken from the token.

---

### High-Level Design

We'll build this up one requirement at a time.

#### 1) Users can search for products

The user types "laptop" and expects useful results in well under a second, with filters for category and price. A normal database is bad at this kind of fuzzy, ranked text search, so we'll use a search engine from day one.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Clients<br/>(Web / iOS / Android)"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    SS["Search Svc<br/>- Handles product search<br/>- Filters, sorting, pagination"]
    ES[("Elastic Search<br/>- Product index<br/>- full-text + filters")]
    subgraph PDB["Product DB - MongoDB (DocumentDB)"]
        PRODUCT["Product<br/>- productId<br/>- title<br/>- category<br/>- price<br/>- qty<br/>- currency"]
    end
    C --> GW
    GW -->|"searchProducts()"| SS
    SS -->|"query"| ES
    PDB -.->|"CDC (Change Data Capture)"| ES
```

The components we need:

1. **Clients**: the website and mobile apps.
2. **API Gateway**: the single front door. It handles authentication, rate limiting and routes each request to the right service.
3. **Search Svc**: turns the user's text and filters into a search query and returns one page of results.
4. **Elastic Search**: a search engine built for full-text search. It understands relevance, typos, synonyms and filters.
5. **Product DB**: the real home of product data. Elastic Search is a copy that's kept in sync using **CDC** (Change Data Capture), which means "watch the database for changes and replay them somewhere else". We'll cover how in Deep Dive 2.

How it works:

1. The user searches. The client calls `GET /v1/product/search?q=laptop`.
2. The API Gateway authenticates, rate-limits and forwards to the Search Svc.
3. The Search Svc builds a query: text match on title and description, plus filters like category and price.
4. Elastic Search returns the best matches. We send back about 20 lightweight results per page.

#### 2) Users can view a product's details

When the user taps a result, we need the full product: description, all images, how many are in stock and the review summary.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Clients<br/>(Web / iOS / Android)"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    SS["Search Svc"]
    ES[("Elastic Search")]
    PS["Product Svc<br/>- Handles product details<br/>- CRUD on products"]
    S3[("S3<br/>- Product images")]
    CDN["CDN<br/>- Serves images close to users"]
    subgraph PDB["Product DB - MongoDB (DocumentDB)"]
        PRODUCT["Product<br/>- productId<br/>- title<br/>- category<br/>- price<br/>- qty<br/>- currency<br/>- description<br/>- images[]<br/>- specifications"]
    end
    C --> GW
    GW -->|"searchProducts()"| SS
    GW -->|"getProduct()"| PS
    SS --> ES
    PS -->|"findOne(productId)"| PDB
    PDB -.->|"CDC"| ES
    S3 --> CDN
    C -.->|"load images"| CDN
```

New pieces:

1. **Product Svc**: reads and writes product documents.
2. **Product DB (MongoDB)**: a document database. A phone, a book and a T-shirt can each have their own fields without us designing a giant table full of empty columns.
3. **S3**: object storage for product images. The product document only stores the image URLs.
4. **CDN**: caches images at edge servers near users, so pictures load fast anywhere.

How it works:

1. The client calls `GET /v1/product/{productId}`.
2. The gateway forwards to the Product Svc.
3. The Product Svc loads the product document from MongoDB. It includes the description, specs, image URLs, quantity and a review summary (average rating and count).
4. The client shows the page and loads the images straight from the CDN.

Full reviews live in a separate Reviews DB and are fetched only when the user scrolls to them.

#### 3) Users can add items to their cart

The cart has to survive closing the app and show up on every device the user owns. So it lives in a database, tied to the user.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Clients<br/>(Web / iOS / Android)"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    SS["Search Svc"]
    PS["Product Svc"]
    CS["Cart Svc<br/>- Add / update / remove items<br/>- Get cart"]
    ES[("Elastic Search")]
    PDB[("Product DB<br/>MongoDB")]
    subgraph CDB["Cart DB - Postgres"]
        CART["Cart<br/>- cartId<br/>- userId<br/>- Items (productId, qty,<br/>price, currency)"]
    end
    C --> GW
    GW --> SS
    GW --> PS
    GW -->|"addToCart()<br/>getCart()"| CS
    SS --> ES
    PS --> PDB
    CS -->|"upsert item"| CDB
```

New pieces:

1. **Cart Svc**: owns the cart. Add, update, remove and read.
2. **Cart DB (Postgres)**: a relational database. A user has one cart, a cart has many items. Postgres gives us transactions and simple joins for that.

How it works:

1. The user picks a quantity and taps "Add to cart". The client calls `POST /v1/cart/add`.
2. The Cart Svc checks that the product exists and has enough stock. (It asks the Inventory Svc, which we add in the next step.)
3. It upserts the line item. If the product is already in the cart, the quantity goes up instead of creating a second row.

```sql
INSERT INTO cart_items (cart_id, product_id, qty, price, currency)
VALUES (:cartId, :productId, 2, 899, 'USD')
ON CONFLICT (cart_id, product_id) DO UPDATE SET qty = cart_items.qty + 2;
```

4. `GET /v1/cart` reads the user's items back.

Adding to the cart does **not** hold stock. Lots of carts are abandoned (often 60–70%), so holding stock here would lock up products nobody buys.

#### 4) Users can check out and pay, without overselling

This is the critical step. It also covers our limited-stock requirement. We need four things to happen in order: check stock, hold it, create the order, and take payment.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Clients<br/>(Web / iOS / Android)"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    US["User Svc<br/>- Profiles, addresses"]
    CS["Cart Svc"]
    CO["Checkout<br/>- Orchestrates stock check,<br/>order creation and payment"]
    LOCK[("Redis Lock<br/>- acquire lock on<br/>items in cart")]
    IS["Inventory Svc<br/>- Check and reserve stock"]
    PAY["Payment Svc<br/>- Creates payments<br/>- Handles webhooks"]
    PG["Payment Gateway<br/>(Stripe / Razorpay)"]
    UDB[("User DB<br/>MySQL")]
    CDB[("Cart DB<br/>Postgres")]
    subgraph IDB["Inventory DB - Postgres (qty source of truth)"]
        INV["Inventory<br/>- productId (indexed)<br/>- qty<br/>- reservedQty<br/>- warehouseId"]
    end
    subgraph ODB["Order DB - MySQL"]
        ORDER["Order<br/>- orderId<br/>- userId<br/>- Items (productId, qty,<br/>price, currency)<br/>- total<br/>- status"]
    end
    subgraph PAYDB["Payment DB"]
        PAYMENT["Payment<br/>- paymentId<br/>- orderId<br/>- timestamp<br/>- status<br/>- amount"]
    end
    C --> GW
    GW --> US
    GW --> CS
    GW -->|"checkout()<br/>pay()"| CO
    US --> UDB
    CS --> CDB
    CO -->|"read cart"| CS
    CO -->|"acquire lock on items"| LOCK
    CO -->|"check the stock availability<br/>before checkout"| IS
    IS --> IDB
    CO -->|"create order<br/>PENDING_PAYMENT"| ODB
    CO -->|"1. Make Payment"| PAY
    PAY --> PG
    PG -.->|"webhook: payment result"| PAY
    PAY --> PAYDB
```

New pieces:

1. **User Svc / User DB (MySQL)**: user profiles and addresses. Checkout reads the shipping address from here.
2. **Checkout**: the orchestrator. It doesn't own much data. It calls the other services in the right order.
3. **Redis Lock**: a short-lived lock per product, so two people can't grab the last unit at the same moment.
4. **Inventory Svc / Inventory DB (Postgres)**: the **source of truth for quantity**. It tracks `qty` and `reserved_qty` per product, indexed on `productId`.
5. **Order DB (MySQL)**: orders and their status.
6. **Payment Svc / Payment DB**: talks to the payment provider and records every payment.
7. **Payment Gateway**: a third party like Stripe or Razorpay that actually charges the card.

How it works:

1. The user taps "Place order". The client calls `POST /v1/checkout` with the `cartId`.
2. Checkout reads the cart items and the current prices. It doesn't trust prices from the client.
3. For each product, it takes a Redis lock, then asks the Inventory Svc whether `qty - reserved_qty` covers what the user wants.
4. If everything is in stock, the Inventory Svc **reserves** it by adding to `reserved_qty`. Nothing is subtracted from `qty` yet, because payment might still fail.
5. Checkout creates the order with status `PENDING_PAYMENT`, releases the locks, and returns the `orderId`.
6. The client calls `POST /v1/payment`. The Payment Svc creates a payment with the gateway and returns a payment page URL.
7. The user pays on the gateway's page. The gateway then calls our webhook with the result.
8. On success, the Payment Svc records the payment, marks the order `PAYMENT_CONFIRMED`, and the stock is actually deducted (`qty` and `reserved_qty` both go down). The cart is cleared.
9. On failure or timeout, the reservation is released and the order is marked failed.

That reserve-then-deduct pattern is the heart of the design. We'll dig into the locking in Deep Dive 1 and the payment side in Deep Dive 4.

#### 5) Users can check their order status

After payment, a lot happens that the user cares about: the warehouse packs the order, it ships, it's out for delivery, it arrives. Each of those changes the order status, and the user wants to see it and get notified.

We could have the Payment Svc call the order, inventory and notification services one by one. That gets slow and fragile. Instead we publish **events** to Kafka and let each service react on its own. This diagram shows only the parts that change.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Clients<br/>(Web / iOS / Android)"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    OSS["Order Status Svc<br/>- Returns order status<br/>and history"]
    PAY["Payment Svc"]
    WH["Warehouse / Delivery partner<br/>- ships and delivers orders"]
    K[["Kafka<br/>- payment.success<br/>- order.shipped<br/>- order.delivered"]]
    IS["Inventory Svc"]
    CON["Consumer<br/>- Updates order status"]
    NS["Notification System<br/>- email / SMS / push"]
    PAYDB[("Payment DB")]
    IDB[("Inventory DB<br/>Postgres")]
    subgraph ODB["Order DB - MySQL"]
        ORDER["Order<br/>- orderId<br/>- userId<br/>- items<br/>- total<br/>- status"]
    end
    C --> GW
    GW -->|"getOrderStatus()"| OSS
    OSS --> ODB
    PAY -->|"update payment status"| K
    WH -->|"order.shipped"| K
    K -->|"update payment info"| PAYDB
    K -->|"update stock"| IS
    IS --> IDB
    K --> CON
    CON -->|"update status"| ODB
    CON --> NS
```

New pieces:

1. **Kafka**: an event log. Services publish facts like "payment succeeded" and anyone interested reads them.
2. **Consumer**: reads order events and updates the order status in the Order DB.
3. **Order Status Svc**: answers "where is my order?".
4. **Notification System**: sends emails, SMS and push notifications for each status change.

How it works:

1. Payment succeeds. The Payment Svc publishes `payment.success` to Kafka.
2. The Inventory Svc reads it and deducts the reserved stock. The Payment DB record is updated. The Consumer marks the order `PAYMENT_CONFIRMED` and triggers an "Order confirmed" notification.
3. Later, the warehouse ships the order and publishes `order.shipped`. The delivery partner publishes `order.out_for_delivery` and `order.delivered`.
4. Each event moves the order forward and sends a notification.
5. When the user opens the order page, the client calls `GET /v1/status/{orderId}`. The Order Status Svc reads the current status, tracking ID, estimated delivery and history from the Order DB.

This design covers every functional requirement. It works, but it has weak spots at scale: hot items at checkout, keeping search in sync, read load on product pages, double charges, and sales spikes. That's what the deep dives fix.

---

### Potential Deep Dives

#### 1) How do we prevent overselling when many people buy the last item?

This is the question interviewers almost always ask. Picture a product with **one** unit left. Users A and B both tap "Place order" at the same moment.

##### Bad solution: check, then write

**Approach.** Read the stock. If there's enough, create the order and subtract the quantity.

```text
qty = SELECT qty FROM inventory WHERE product_id = :id   -- both A and B read 1
if qty >= 1: create order, set qty = qty - 1              -- both succeed
```

**Challenges.** Both requests read `qty = 1` before either one writes. Both think they won. We sell two units we don't have. This is a classic race condition, and it gets more likely exactly when it hurts most: popular items during sales.

##### Good solution: lock the row in the database

**Approach.** Do the check and the update inside one transaction, and lock the inventory row while we do it. `SELECT ... FOR UPDATE` makes the second request wait until the first one finishes.

```sql
BEGIN;
SELECT qty, reserved_qty FROM inventory WHERE product_id = :id FOR UPDATE;
-- if qty - reserved_qty >= :wanted
UPDATE inventory SET reserved_qty = reserved_qty + :wanted WHERE product_id = :id;
COMMIT;
```

We also **reserve** instead of subtracting. `reserved_qty` means "these units are held for people who are paying right now". Available stock is `qty - reserved_qty`. For example, `qty = 10, reserved_qty = 3` means 10 in the warehouse, 3 in someone's checkout, and 7 we can still sell. The real subtraction only happens after payment succeeds.

**Challenges.** Correct, but every checkout for a hot product queues up on the same database row. Under a spike, hundreds of connections sit waiting on that lock, and the database becomes the bottleneck.

##### Great solution: Redis lock in front, database lock behind, and reserve until paid

**Approach.** Combine three layers. Each one does a different job.

1. **Redis lock first.** Before touching the database, Checkout takes a lock per product with a TTL (time to live, after which it expires by itself):

   ```text
   SET lock:inventory:{productId} {checkoutSessionId} NX EX 30
   ```

   `NX` means "only if no one else holds it". This takes 1–2 ms and turns away competing requests early, so they never pile up inside the database. If any product in the cart is already locked, we release the locks we got and either retry shortly or tell the user someone else is checking out that item.

2. **Database lock second.** With the Redis lock held, we run the `SELECT ... FOR UPDATE` check from the good solution. Redis is fast, but the database transaction is what actually guarantees correctness.

3. **Reserve, don't deduct.** We bump `reserved_qty`, create the order as `PENDING_PAYMENT`, and release the Redis locks. When the payment webhook says "success", we do the real deduction. If payment fails, we just give the reservation back.

   ```sql
   -- payment succeeded
   UPDATE inventory SET qty = qty - :n, reserved_qty = reserved_qty - :n WHERE product_id = :id;
   -- payment failed or timed out
   UPDATE inventory SET reserved_qty = reserved_qty - :n WHERE product_id = :id;
   ```

Back to A and B. A gets the Redis lock. B's lock attempt fails and B waits. A reserves the unit (`reserved_qty = 1`) and releases the lock. B now gets the lock, sees `qty - reserved_qty = 0`, and is told "Out of stock". No overselling.

What if a server crashes while holding a lock? The Redis lock simply expires after 30 seconds, so nothing stays stuck. What if the user never pays? A background job finds `PENDING_PAYMENT` orders older than the payment window and releases their reservations. (The source uses 15 minutes for normal checkout and 5 minutes for flash sales.)

A note on the whiteboard: there, the lock is held until payment succeeds, with a TTL of 1 minute. The refined version releases the lock as soon as stock is reserved, because `reserved_qty` now protects the stock. That keeps the lock short and lets the next buyer through quickly.

**Challenges.** Two moving parts (Redis and the database) instead of one, and a cleanup job for expired reservations. A single very hot product still handles its checkouts one at a time. That's fine on a normal day, but for flash sales we need something more (Deep Dive 6).

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CO["Checkout<br/>- Orchestrates the order"]
    LOCK[("Redis Lock<br/>- lock:inventory:productId<br/>- TTL 30s")]
    IS["Inventory Svc<br/>- SELECT ... FOR UPDATE<br/>- reserve stock"]
    JOB["Reservation expiry job<br/>- releases unpaid holds"]
    subgraph IDB["Inventory DB - Postgres"]
        INV["Inventory<br/>- productId<br/>- qty<br/>- reservedQty"]
    end
    CO -->|"1. acquire lock on items"| LOCK
    CO -->|"2. check and reserve"| IS
    IS --> IDB
    CO -->|"3. release lock"| LOCK
    JOB -->|"release expired reservations"| IDB
```

*(extra)* **The lock coordinates, but the database decides.** You can make the reservation itself atomic, so even a lost Redis lock can't cause overselling:

```sql
UPDATE inventory
   SET reserved_qty = reserved_qty + :n
 WHERE product_id = :id AND qty - reserved_qty >= :n;   -- 0 rows updated = out of stock
```

*(extra)* When a cart has several items, always lock products in the same order (for example, sorted by `productId`). Otherwise two carts with the same two items can each hold one lock and wait forever for the other.

#### 2) How do we make search fast and keep it in sync with the catalog?

Search has to answer in under 500 ms at 100K queries per second, and it has to understand things like "laptop under 1000 in electronics, best rated first".

##### Bad solution: query the product database directly

**Approach.** Run a `LIKE '%laptop%'` query, or a basic text index, on the Product DB.

**Challenges.** Databases are bad at ranked text search. There's no relevance scoring, no typo tolerance, no synonyms ("notebook" should find laptops) and no filter counts for the sidebar. And 100K queries per second against the same database that holds the catalog would crush it.

##### Good solution: Elastic Search, written to by the Product Svc

**Approach.** Add Elastic Search, which is built for this. Whenever the Product Svc saves a product to MongoDB, it also writes it to Elastic Search. This is called a **dual write**.

**Challenges.** Two writes that can't share one transaction. If the MongoDB write works and the Elastic Search write fails, search shows the wrong price or misses the product, and nobody notices. The Product Svc also has to know how search works, which ties together two things that should be separate.

##### Great solution: Elastic Search kept in sync with CDC, plus a cache for hot queries

**Approach.** The Product Svc only writes to MongoDB. A **CDC pipeline** watches MongoDB's change log (its oplog, through Change Streams) and publishes each change to Kafka. An indexer consumer reads those events and updates Elastic Search. Changes show up in search within about **1–2 seconds**.

Why this is better:

- **Decoupled.** The Product Svc doesn't know Elastic Search exists.
- **Fault tolerant.** If Elastic Search is down, products still save. The indexer catches up later from Kafka.
- **Replayable.** We can rebuild the whole index by replaying the topic.
- **Reusable.** The same change events also invalidate caches and feed analytics.

A few details that make it work:

- Partition the Kafka topic by `productId`, so updates to the same product are applied in order.
- Index in bulk (for example, every ~2 seconds) instead of one document at a time.
- Failed events go to a dead letter queue (a side queue for messages we couldn't process) and get retried.
- For the very first load, bulk-copy every product into Elastic Search, then turn CDC on.

Stock matters for search too, because we don't want to show sold-out items. The whiteboard has a second CDC stream for that: changes in the Inventory DB flow through **Sync Kafka** to the product data, which then flows on to Elastic Search.

On the query side, Elastic Search gives us everything the bad solution lacked:

```json
{
  "query": {
    "bool": {
      "must":   [ { "multi_match": { "query": "laptop", "fields": ["title^3", "description", "brand"] } } ],
      "filter": [ { "term": { "category": "electronics" } },
                  { "range": { "price": { "lte": 1000 } } },
                  { "range": { "qty": { "gt": 0 } } } ]
    }
  },
  "sort": [ { "rating": "desc" } ],
  "from": 0, "size": 20
}
```

- `title^3` means a match in the title counts three times as much as one in the description.
- **Facets** (aggregations) return counts like "Electronics (5,000)" for the filter sidebar.
- **Autocomplete** uses an edge n-gram index (it stores the beginnings of words, like "lap" and "lapt") and is called as the user types, debounced to ~300 ms.
- **Synonyms** map "laptop", "notebook" and "portable computer" together.

Finally, many people run the same searches. We cache popular results in Redis with a key built from `hash(query + filters + sort)` and a **10-minute TTL**. The source estimates 60–70% of searches can be served from this cache. The cluster itself is sized at around 10 nodes, with 5 primary shards and 1 replica each.

**Challenges.** Search is now **eventually consistent**: a price change can take a second or two to appear. For browsing that's fine, which is exactly what our non-functional requirements said. Checkout always reads the real price and stock, so nobody is charged the wrong amount. We do need to watch consumer lag and alert if the indexer falls behind.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    PS["Product Svc<br/>- Writes products"]
    PDB[("Product DB<br/>MongoDB")]
    IDB[("Inventory DB<br/>Postgres")]
    SK[["Sync Kafka<br/>- product.updated<br/>- inventory.updated"]]
    IDX["ES Indexer<br/>- bulk index every ~2s"]
    ES[("Elastic Search<br/>- Product index")]
    SS["Search Svc"]
    RC[("Redis<br/>- Hot search results<br/>- TTL 10 min")]
    PS --> PDB
    PDB -.->|"CDC"| SK
    IDB -.->|"CDC"| SK
    SK --> IDX
    IDX --> ES
    SS -->|"1. check cache"| RC
    SS -->|"2. on miss, query"| ES
```

#### 3) How do we keep product pages and carts fast under heavy reads?

Product pages and carts are read far more than they're written. Someone views a product many times before buying, and opens their cart over and over.

##### Bad solution: every read goes to the database

**Approach.** Each page view queries MongoDB, each cart view queries Postgres, and images are served from our own servers.

**Challenges.** The databases spend all their time on repeated reads of the same popular products. Images are large and slow to send from one region to the whole world.

##### Good solution: cache with a TTL

**Approach.** Put a Redis cache in front of each database. On a read, check Redis first. On a miss, read the database and store the result with an expiry time.

- Product details: `product:{productId}`, TTL 30 minutes.
- Cart: a Redis hash `cart:{userId}`, TTL 7 days.
- Stock counts: `inventory:{productId}`, TTL 5 minutes.

**Challenges.** Without anything else, a cached price can be wrong for up to 30 minutes after a seller changes it.

##### Great solution: cache, invalidate on change, and push images to a CDN

**Approach.** Keep the caches, but don't just wait for the TTL. When a product changes, the `product.updated` event (from the same CDC stream as Deep Dive 2) removes or refreshes the cached entry. On the whiteboard, inventory changes flow through CDC to update the stock numbers in Redis too. The TTL becomes a safety net, not the main way data gets fresh.

Images live in **S3** and are served by a **CDN** (like CloudFront). Edge servers keep them for about 24 hours. The source expects a 95% hit rate and under 50 ms load time anywhere in the world.

For the **cart**, Postgres is the source of truth and Redis is a speed layer:

- **Add or update**: write to Postgres, then update the Redis hash.
- **Read**: `HGETALL cart:{userId}`. On a miss, load from Postgres and cache it.
- **Across devices**: the cart is keyed by user, not by browser session, so the phone and laptop see the same cart.
- **Price changed since you added it**: show both ("added at $899, now $799") and let the user decide.
- **At checkout**: always re-check price and stock. The cart is a wish list, not a promise.

**Challenges.** Cache invalidation must be reliable. If an invalidation event is lost, the TTL is our backstop. *(extra)* When a very popular product expires from the cache, thousands of requests can hit the database at once. Letting only one request refill the cache while the rest wait (or briefly serving the old value) avoids this.

#### 4) How do we make sure a payment is charged exactly once?

Payments go wrong in boring ways. The user double-taps "Pay". Our call to the gateway times out and we retry. The gateway sends the same webhook twice. Any of these can charge someone twice or ship an order that was never paid.

##### Bad solution: call the gateway and trust the result

**Approach.** Checkout calls the gateway, waits for the answer, and retries if it times out. We treat the browser's redirect back to our site as proof of payment.

**Challenges.** A timeout doesn't mean the charge failed. Retrying can charge the card twice. The redirect can be faked, or never arrive if the user closes the tab.

##### Good solution: an idempotency key per order

**Approach.** An **idempotency key** is a unique ID we send with a request so that repeating it has no extra effect. We use the `orderId`. If we call the gateway twice with the same key, it returns the same payment instead of creating a new one. On our side, the `UNIQUE` constraint on `payments.order_id` stops two payment rows for one order.

**Challenges.** That protects the charge, but not our own processing. If the webhook arrives twice, we might deduct stock twice or send two "Order confirmed" emails.

##### Great solution: idempotent webhook handling, one transaction, then events

**Approach.** Treat the **webhook** as the source of truth, not the redirect, and make our handler safe to run any number of times.

1. **Verify the signature.** The gateway signs each webhook. We check it, so nobody can fake a "payment succeeded" call.
2. **Process it once.** Update the payment only if it's still pending. If zero rows change, this webhook was already handled, so we just return 200.
3. **Do the money and stock changes together.** In one transaction: mark the payment successful, mark the order `PAYMENT_CONFIRMED`, deduct the reserved stock and clear the cart. Either all of it happens or none of it does.
4. **Then publish events** (`payment.success`, `order.confirmed`) for notifications, fulfillment and caches.
5. **Return 200** so the gateway stops retrying.

```sql
BEGIN;
UPDATE payments SET status = 'SUCCESS' WHERE payment_id = :pid AND status = 'PENDING';
-- 0 rows updated: already processed, ROLLBACK and return 200
UPDATE orders SET status = 'PAYMENT_CONFIRMED', payment_id = :pid WHERE order_id = :oid;
UPDATE inventory SET qty = qty - :n, reserved_qty = reserved_qty - :n WHERE product_id = :id;
DELETE FROM cart_items WHERE cart_id = :cartId;
COMMIT;
```

If the payment fails, the `payment.failed` webhook releases the reservation and marks the order `PAYMENT_FAILED`.

A **nightly reconciliation job** compares our Payment DB with the gateway's records. Anything that doesn't match (for example, paid at the gateway but still `PENDING_PAYMENT` here) gets flagged for a human to look at.

**Challenges.** Webhooks can be late or lost, which is why the gateway retries and we reconcile. *(extra)* Publishing to Kafka after the commit can still fail if the service crashes in between. The usual fix is a **transactional outbox**: write the event to an "outbox" table in the same transaction, and have a separate process publish it.

*(extra)* In a real system, the orders, inventory and payments tables may live in different databases, so the single transaction above becomes a short saga (a series of steps, each with an "undo"). The idempotency rules stay the same.

#### 5) How do we track order status without tying every service together?

After payment, many teams need to know: inventory, notifications, the warehouse, analytics. Each order also moves through several states over days.

##### Bad solution: call everyone synchronously

**Approach.** When payment succeeds, the Payment Svc calls the order service, then the Inventory Svc, then the Notification System, then the warehouse.

**Challenges.** The slowest service decides how fast checkout feels. If the email service is down, does the payment fail? Every new consumer means changing the Payment Svc.

##### Great solution: event-driven with Kafka

**Approach.** Services publish events and anyone who cares subscribes. The source uses topics like:

| Topic | Who reads it |
|---|---|
| `product.updated` | Search indexer, cache invalidator |
| `order.created` | Inventory Svc, Notification System |
| `payment.success` | Order status consumer, Inventory Svc, Notification System |
| `order.shipped` | Order Status Svc, Notification System, tracking |
| `inventory.updated` | Product Svc, search indexer, Redis cache updater |

Each service has its own **consumer group**, so it reads at its own pace and scales on its own. Every event has an `event_id`, and consumers remember which ones they've handled, so a replayed event isn't processed twice. Events that fail 3 times go to a **dead letter queue** for someone to inspect and replay.

The order moves through `PENDING_PAYMENT`, `PAYMENT_CONFIRMED`, `PROCESSING`, `SHIPPED`, `OUT_FOR_DELIVERY` and `DELIVERED`. Each change is also saved in an `order_status_history` table, so the status page can show a timeline.

**Showing status to the user.** Two options:

- **Polling**: the app calls `GET /v1/status/{orderId}` every 30 seconds. Simple and works everywhere.
- **WebSocket**: when the tracking page is open, the app keeps a connection open. Each status change is published to a Redis Pub/Sub channel for that order, and the server holding the WebSocket forwards it. Updates appear right away.

Use WebSocket when available and polling as the fallback. Push notifications cover the case where the app is closed.

**Challenges.** Events arrive asynchronously, so the order page may lag reality by a moment. Kafka is another system to operate. Consumers must be idempotent, because Kafka can deliver the same event more than once.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    PAY["Payment Svc"]
    WH["Warehouse / Delivery partner"]
    K[["Kafka<br/>- one consumer group per service<br/>- DLQ after 3 retries"]]
    CON["Consumer<br/>- Updates order status"]
    IS["Inventory Svc<br/>- Deducts stock"]
    NS["Notification System<br/>- email / SMS / push"]
    OSS["Order Status Svc"]
    PUB[("Redis Pub/Sub<br/>- order updates channel")]
    ODB[("Order DB<br/>MySQL")]
    C["Clients<br/>(tracking page)"]
    PAY -->|"payment.success"| K
    WH -->|"order.shipped<br/>order.delivered"| K
    K --> CON
    K --> IS
    K --> NS
    CON --> ODB
    CON -->|"publish change"| PUB
    PUB --> OSS
    OSS -.->|"WebSocket or polling"| C
```

#### 6) How do we survive a flash sale (100K orders in a minute)?

A sale starts at noon. A million people are waiting. There are 1,000 units. Without care, everyone hits checkout at once, the inventory row is locked solid, the database runs out of connections, the payment gateway starts rejecting us, and users see errors.

##### Bad solution: let everyone in

**Approach.** Treat it like any other day and hope autoscaling keeps up.

**Challenges.** Autoscaling is too slow for a spike that arrives in one second. One hot inventory row forces every checkout to wait its turn. The payment gateway has its own rate limit, often around 1,000 requests per second.

##### Good solution: prepare and limit

**Approach.**

- **Warm up.** An hour before, load the product into Redis and the CDN. Scale checkout out (for example, 5x) ten minutes before the start.
- **Rate-limit.** One checkout attempt per user every 10 seconds (a Redis key with an expiry), about 10 requests per second per IP at the gateway, and a CAPTCHA before checkout to slow down bots.

**Challenges.** Fewer junk requests, but real buyers still arrive all at once and still fight over one inventory row.

##### Great solution: waiting room, fast sold-out check, and a checkout queue

**Approach.** Control the flow at every step.

1. **Virtual waiting room.** Before the start, users wait on a countdown page. At the start, they're let in in batches (say 1,000 per second), each with a token. The backend only accepts checkout requests that carry a valid token.
2. **Fast sold-out answer.** A Redis counter holds the remaining units. Each attempt runs `DECR flash_sale:{productId}:remaining`. If the result is below zero, we reply "Sold out" right away without touching the database. A job resyncs the counter from the database every few seconds to fix any drift.
3. **One row per unit.** Instead of one inventory row everybody fights over, pre-create 1,000 rows, one per unit. Each buyer grabs the next free one using `FOR UPDATE SKIP LOCKED`, which tells Postgres "if that row is locked, skip it and take the next". Nobody waits on anybody else.

   ```sql
   SELECT id FROM flash_sale_inventory
    WHERE product_id = :id AND status = 'available'
    ORDER BY queue_position LIMIT 1
    FOR UPDATE SKIP LOCKED;
   -- found: set status = 'reserved', user_id = :uid, reserved_at = now()
   -- not found: sold out
   ```

4. **Queue the checkouts.** Put checkout requests on a Kafka topic, partitioned by product. A fixed pool of workers processes them at a steady rate the database and payment gateway can handle. The user sees "You're in line, position 523" with live updates.
5. **Short reservations.** Unpaid reservations go back to the pool after 5 minutes, so the next person in line gets a chance.

**Challenges.** A lot of moving parts for a few hours of traffic. The waiting room and queue add delay, and users need clear messages so they don't keep refreshing. All of it needs to be load-tested before the real day.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Clients"]
    WR["Virtual Waiting Room<br/>- releases ~1K users/sec<br/>- issues tokens"]
    GW["API Gateway<br/>- token check<br/>- rate limiting"]
    CNT[("Redis<br/>- remaining counter<br/>- DECR for fast sold-out")]
    Q[["Checkout Queue<br/>(Kafka, by product)"]]
    W["Checkout Workers<br/>- steady rate"]
    FSI[("Flash Sale Inventory<br/>Postgres<br/>- one row per unit<br/>- SKIP LOCKED")]
    PAY["Payment Svc"]
    C --> WR
    WR -->|"token"| GW
    GW -->|"1. decrement"| CNT
    GW -->|"2. enqueue if not sold out"| Q
    Q --> W
    W -->|"claim a unit"| FSI
    W --> PAY
```

#### 7) Why different databases, and how does the data layer scale?

The whiteboard uses several different stores. An interviewer will ask why, and you should have one reason for each.

| Store | Holds | Why this one |
|---|---|---|
| MySQL | Users | Transactions for accounts, links from user to addresses and orders |
| MongoDB (DocumentDB) | Products | Flexible schema: phones, books and clothes have different fields |
| Postgres | Carts | Transactions, a simple cart-to-items relation, joins with product data |
| Postgres | Inventory | Source of truth for stock. Needs strong consistency and `SELECT ... FOR UPDATE` |
| MySQL | Orders | Transactions for orders, links to items and payments, reporting queries |
| Elastic Search | Search index | Full-text search with relevance, filters and facets |
| Redis | Caches and locks | Sub-millisecond reads, keys that expire by themselves |
| S3 + CDN | Images | Cheap storage for large files, served from the edge |

##### Bad solution: one big database and a bigger machine

**Approach.** Put everything in one database and upgrade the server when it gets slow.

**Challenges.** Product search, cart writes and inventory locks all fight for the same resources. There's a hard limit to how big one machine can get, and it's a single point of failure.

##### Great solution: one store per need, scaled on its own

**Approach.**

- **Read replicas** for read-heavy data like product views and order history. Writes go to the primary.
- **Partition orders by month** so recent orders are fast to query and old ones can be archived.
- **Shard the search index** by category or by a hash of `productId`, so queries run in parallel.
- **Connection pooling** in each service (the source suggests around 200 connections per pool), so a spike doesn't exhaust database connections.
- **Rate limiting** at the gateway (around 1,000 requests per minute per user) to protect against abuse.
- **Pagination** everywhere (20 results per page), so no response is huge.

Then match the consistency level to the data. Inventory, orders and payments need strong consistency and synchronous replication, even though that makes writes a bit slower. Product data, search and caches can replicate asynchronously and be a few seconds behind.

**Challenges.** More systems to run and more data moving between them. CDC and Kafka are what keep the copies in sync, so they need monitoring.

---

### Final Design

After applying the "Great" solutions, the whiteboard should look roughly like this:

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Clients<br/>(Web / iOS / Android)"]
    CDN["CDN<br/>- Product images"]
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
    C -.-> CDN
    S3 --> CDN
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

| Component | What it does |
|---|---|
| API Gateway | Authentication, rate limiting, routing |
| User Svc + User DB (MySQL) | Profiles, addresses, saved payment methods |
| Search Svc | Builds search queries, serves hot results from Redis |
| Elastic Search | Full-text product search with filters and facets |
| Product Svc + Product DB (MongoDB) | Product catalog with a flexible schema |
| S3 + CDN | Stores and serves product images |
| Cart Svc + Cart DB (Postgres) | One cart per user, cached in Redis |
| Checkout | Locks items, reserves stock, creates the order, starts payment |
| Redis Lock | Short per-product lock during checkout (30 s TTL) |
| Inventory Svc + Inventory DB (Postgres) | Source of truth for stock, with `qty` and `reserved_qty` |
| Order DB (MySQL) | Orders and their status, partitioned by month |
| Payment Svc + Payment DB | Talks to the gateway, handles webhooks idempotently |
| Payment Gateway | Third party that charges the card |
| Kafka / Sync Kafka | Order and payment events, and CDC streams to search and caches |
| Consumer + Order Status Svc | Keep order status current and serve it to users |
| Notification System | Email, SMS and push for each order event |

#### The checkout flow, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant U as Client
    participant CO as Checkout
    participant L as Redis Lock
    participant I as Inventory Svc
    participant O as Order DB
    participant P as Payment Svc
    participant G as Payment Gateway
    participant K as Kafka
    U->>CO: POST /v1/checkout (cartId)
    CO->>CO: read cart and current prices
    CO->>L: lock each product (TTL 30s)
    CO->>I: check qty minus reserved_qty
    alt enough stock
        I->>I: add wanted units to reserved_qty
        CO->>O: create order PENDING_PAYMENT
        CO->>L: release locks
        CO-->>U: orderId
    else not enough stock
        CO->>L: release locks
        CO-->>U: out of stock
    end
    U->>CO: POST /v1/payment (orderId)
    CO->>P: make payment
    P->>G: create payment, idempotency key is orderId
    G-->>U: payment page
    U->>G: enter card details
    G->>P: signed webhook, payment succeeded
    P->>P: one transaction - payment SUCCESS, order PAYMENT_CONFIRMED, deduct stock, clear cart
    P->>K: payment.success
    P-->>G: 200 OK
```

#### Order lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING_PAYMENT: checkout reserves stock
    PENDING_PAYMENT --> PAYMENT_CONFIRMED: payment webhook succeeds
    PENDING_PAYMENT --> PAYMENT_FAILED: card declined
    PENDING_PAYMENT --> PAYMENT_TIMEOUT: not paid in time
    PAYMENT_CONFIRMED --> PROCESSING: warehouse picks items
    PAYMENT_CONFIRMED --> CANCELLED: user cancels
    PROCESSING --> SHIPPED: handed to carrier
    PROCESSING --> CANCELLED: user cancels
    SHIPPED --> OUT_FOR_DELIVERY: last mile
    OUT_FOR_DELIVERY --> DELIVERED: delivered
    DELIVERED --> [*]
    CANCELLED --> [*]
    PAYMENT_FAILED --> [*]
    PAYMENT_TIMEOUT --> [*]
```

Failed and timed-out payments release their reserved stock. Cancelling before shipping refunds the payment and puts the stock back. Once an order has shipped, it can't be cancelled.

---

### More Follow-up Questions *(extra)*

The first five of these come from the source's interview Q&A. The ones marked *(extra)* go further.

**How do you handle a cart for a user who isn't logged in?**
Keep a guest cart in Redis keyed by a session ID, with a 24-hour TTL. When the user logs in, move its items into their real cart. A background job deletes carts that haven't been touched for 30 days.

**How does cancellation work?**
Allow it while the order is `PENDING_PAYMENT`, `PAYMENT_CONFIRMED` or `PROCESSING`. Refuse once it's `SHIPPED`. On cancel, refund through the gateway if the card was charged, put the stock back, and publish `order.cancelled` so the user is notified.

**How would you add recommendations?**
Collect events (viewed, added to cart, purchased, searched) on Kafka. Offline, compute "people who bought X also bought Y" and per-user suggestions, and store the top results per user in Redis. Blend them with trending products at request time. New users with no history just see what's trending.

**How do you stay up if a whole region goes down?**
Run a standby region. Orders, inventory and payments replicate synchronously, so almost nothing is lost. Products, search and caches replicate asynchronously and can be a few seconds behind. Health checks move traffic to the standby when the primary stops answering. Practise the failover regularly.

**How do you know when to restock?**
A background job watches for products whose `qty` drops below a threshold (say 10 units) and alerts the warehouse.

**How do you show "Only 3 left in stock" without hammering the Inventory DB?** *(extra)*
Read it from the Redis inventory cache that CDC keeps updated. A slightly stale number is fine on the product page. Checkout still checks the real number.

**What if stock is spread across several warehouses?** *(extra)*
Keep one inventory row per product per warehouse. At checkout, pick a warehouse that has enough stock (usually the one closest to the shipping address) and reserve there. If no single warehouse has it all, split the order into shipments.

**Why not hold the stock as soon as it's added to the cart?** *(extra)*
Most carts are never checked out. Holding stock in carts would make popular items look sold out while nobody is actually buying them.

---

### What is Expected at Each Level? *(extra)*

**Mid-level (E4).** A clear API and data model, and a working high-level design covering search, product pages, cart, checkout and order status. You should know that search needs a search engine and that two buyers racing for the last item is a problem. At least the "good" solution for overselling (a transaction with `SELECT ... FOR UPDATE`). It's fine if the interviewer drives the deep dives.

**Senior (E5).** Move quickly through the high-level design, then go deep on **at least two** of: overselling with reservations, keeping search in sync with CDC, and idempotent payments. Explain why each database was chosen and where you accept eventual consistency.

**Staff+ (E6+).** Go deep on **three or more** areas, including flash sales and how events flow between services. Spot problems before you're asked, such as the dual-write problem, webhook replays and hot rows. Talk about running it in production: consumer lag, reconciliation and load-testing a sale.

---

### Common Mistakes

- Trusting prices or user IDs sent by the client.
- Checking stock and then writing in two separate steps, with no lock, so two buyers get the last unit.
- Deducting stock at checkout instead of reserving it, so abandoned payments lock up stock.
- Holding stock when an item is added to the cart.
- Using eventual consistency for inventory or payments. Those need transactions.
- Searching with `LIKE` on the main product database instead of a search engine.
- Writing to both the database and Elastic Search from the Product Svc (dual writes) instead of using CDC.
- Treating the browser redirect as proof of payment, or handling webhooks without an idempotency check.
- Calling every downstream service synchronously after payment instead of publishing events.
- Locks with no expiry, so a crashed server leaves products locked forever.

[Back to index](#index)

---

## 7. Design Google Docs (Collaborative Editing) <a id="topic-google-docs"></a>

> Based on [System Design of Google Docs and Google Sheets (Medium)](https://medium.com/@shivamhonrao2002/system-design-of-google-docs-and-google-sheets-how-thousands-of-people-type-into-the-same-page-22c3154c97c0) ([video](https://youtu.be/-eMtcFqj8vI)), with Operational Transformation and CRDTs explained along the lines of the [Hello Interview Google Docs breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/google-docs) ([video](https://www.youtube.com/watch?v=EX5uZV3Tzss)). Short version: [07-google-docs-recap.md](07-google-docs-recap.md).
>
> Sections marked *(extra)* go beyond the original sources. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.
>
> Note: the body of the Hello Interview article sits behind a paywall, so its whiteboard images couldn't be pulled. Diagram labels below follow the Medium architecture and the public Hello Interview outline.

**Difficulty:** Hard

---

### Understanding the Problem

**What is Google Docs?** Google Docs is a text editor that runs in the browser. Many people can open the same document and type into it at the same time, and everyone sees everyone else's changes almost instantly.

Storing a document is easy. It's just a blob of text. The hard part is **convergence**: no matter who typed what, and in which order the server heard about it, every screen must end up showing exactly the same text, and nobody's keystroke can quietly disappear.

#### Functional Requirements

For a user-facing product, functional requirements are the "Users should be able to..." statements. Pick the top few and clearly park everything else "below the line".

**Core requirements**

1. Users should be able to create, open, update and delete documents.
2. Multiple users should be able to edit the same document at the same time.
3. Users should see each other's changes in real time.
4. Users should see the cursor position and presence of other users.

**Below the line (out of scope)**

- Rich document structure. We'll assume a plain text editor.
- Permissions and sharing levels (who can view or edit).
- Document history and versioning.

Listing these shows product sense and gives the interviewer a chance to pull one back in. Don't spend long on it.

*(extra)* Good clarifying questions to ask up front:

- How many people edit one document at once? Assume up to about 100. That number shapes the whole design.
- Do we need offline editing? Assume no. That matters when we pick OT over CRDTs.
- Is it only Docs, or Sheets too? Start with Docs and talk about Sheets at the end.

#### Non-Functional Requirements

Non-functional requirements are the "The system should..." statements. They drive the deep dives later.

**Core requirements**

1. The system should **converge**: every editor ends up with the identical document, and no edit is ever silently dropped. This is the one property we never trade away.
2. The system should have **low latency**: an edit shows up on other screens within about **200 ms**.
3. The system should **scale** to millions of users and documents, with up to about **100 concurrent editors per document**.
4. The system should be **durable**: once an edit is acknowledged, it survives server crashes and restarts.

**Below the line (out of scope)**

- Security and privacy of user data.
- Monitoring, logging and alerting.
- CI/CD and zero-downtime deploys.

It's worth saying the "100 per document" cap out loud. Millions of documents is a **scale** problem, and we know how to solve those: add servers. Many people hammering **one** shared document is a **consistency** problem, and that's the genuinely hard part. Capping editors per document keeps it manageable.

#### Back-of-the-envelope numbers *(extra)*

You don't need to be precise. The point is to see where the load is.

- A fast typist produces maybe **5 keystrokes per second**. With 100 people typing in one document, that's **~500 operations per second** for that single document. Small, but they all have to go through one place in a strict order.
- One operation is tiny, something like "insert 'H' at 240". Call it **under 100 bytes**. Sending the whole document on every keystroke would be thousands of times more.
- Most documents have **zero or one** person in them at any moment. Busy, many-editor documents are rare. So the system is mostly lots of small, independent rooms.

The takeaway: total traffic is large but spreads easily across machines. The tricky part is ordering edits **inside** one document.

---

### The Set Up

#### Planning the Approach

Build the design one functional requirement at a time. Once the basic flow works, use the non-functional requirements to pick the deep dives.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

#### Core Entities

A short list is enough to keep us and the interviewer on the same page.

1. **Editor**: a user who has a document open. Name and some way to identify them.
2. **Document**: the thing being edited. Metadata like title and owner, plus the actual text content.
3. **Edit (operation)**: one small change to a document, such as "insert this text at this position" or "delete this many characters from here". This is the most important entity in the design.
4. **Cursor**: where an editor's cursor or selection is right now, plus whether they're still connected.

##### Data model *(extra)*

If the interviewer wants columns, this is a reasonable starting point:

```text
documents   (id, title, owner_id, blob_url, created_at, updated_at)
operations  (document_id, seq, author_id, type: INSERT | DELETE,
             position, text_or_length, created_at)
             -- partition key: document_id, clustering key: seq
cursors     -- not stored. Lives in memory on the WebSocket server.
```

A few details that pay off later:

- `seq` is a number the server hands out per document. It gives every operation a single agreed order.
- Partitioning operations by `document_id` means "give me all edits for this doc since seq N" is one fast read.
- Cursors change constantly and are worthless a minute later, so they never touch a database.

#### API

The requirements split the API into two very different kinds of traffic.

**Document management** is slow, occasional, ask-and-answer work. Plain HTTP is fine.

```text
POST   /documents        -> Document      Body: { title }
GET    /documents/:id    -> Document      (loads the current text)
PUT    /documents/:id    -> Document      Body: { title }   (metadata only)
DELETE /documents/:id    -> Success/Error
```

**Live editing** needs the server to **push** other people's edits to us the moment they happen, without us asking. Request and response can't do that well, so we open a **WebSocket**, which is a two-way connection that stays open.

```text
WS /documents/:id

SEND { type: "insert", position, text }
SEND { type: "delete", position, length }
SEND { type: "updateCursor", position }

RECV { type: "insert" | "delete", ..., seq }
RECV { type: "cursor", userId, position }
```

Notice what's missing: there's **no "save the whole document" call**. Any whole-document write would wipe out edits other people made at the same time. Clients can only submit small operations.

> **Don't trust the client.** The author of an edit comes from the session or JWT, not from the message body. The server assigns `seq` and timestamps.

---

### High-Level Design

We'll build this up one requirement at a time.

#### 1) Users can create, open, update and delete documents

This part is ordinary request and response work. Nothing about it is real-time.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>(Browser)"]
    GW["API Gateway<br/>- routing<br/>- authentication"]
    DS["Document Service<br/>- CRUD for document metadata<br/>- serves stored content"]
    OS[("Object Storage<br/>- S3<br/>- document content blobs")]
    CDN["CDN<br/>- caches documents near users"]
    subgraph DB["Document Metadata DB"]
        DOC["Document<br/>- id<br/>- title<br/>- ownerId<br/>- blobUrl"]
    end
    C --> GW
    GW -->|"createDocument()<br/>getDocument()"| DS
    DS --> DB
    DS --> OS
    C -.->|"read content"| CDN
    CDN --> OS
```

The components we need:

1. **Client**: the browser app with the editor in it.
2. **API Gateway**: the single front door. It authenticates requests and routes them to the right service.
3. **Document Service**: handles create, read, update and delete for document metadata (title, owner) and hands back the stored content when you open a doc. It keeps nothing in memory between requests.
4. **Object Storage (S3)**: where the document's actual text lives, as one blob per document. It's cheap, very durable and good at big files.
5. **CDN**: caches document content close to users, so opening a doc is fast anywhere in the world.

How it works:

1. The user clicks "New document". The client calls `POST /documents`.
2. The API Gateway authenticates the request and forwards it to the Document Service.
3. The Document Service writes a metadata row and an empty blob in object storage, then returns the new document.
4. When someone opens a doc later, the content comes from object storage, usually through the CDN.

#### 2) Multiple users can edit the same document at the same time

This is the heart of the problem. Before drawing boxes, we need to decide **what** a client sends when the user types.

Here's the starting state for every example below. Alice and Bob both have a document open that reads `cat`.

##### Bad solution: send the whole document on every change

**Approach.** Each time the user types, the client sends the full document text to the server, which saves it. Whoever saves last wins.

**Challenges.** Two problems, and one is fatal. First, it's wildly wasteful: resending a 50-page document because someone typed one letter. Second, it **loses work**. Alice changes `cat` to `cats` and saves. Bob, who never saw her change, changes `cat` to `cat!` and saves. Bob's copy doesn't contain Alice's "s", so his save overwrites it. This is the classic **lost update** problem, except the thing being fought over is the entire document.

##### Good solution: send small operations

**Approach.** Instead of "here is the new document", the client describes **what changed**: `insert(3, "s")` or `delete(1, 1)`. These are a few bytes each. The server stores each operation and forwards it to everyone else, who applies it to their own copy.

**Challenges.** Positions drift. Say the doc is `cat`. At the same moment, Alice does `insert(0, "A ")` to get `A cat`, and Bob does `delete(2, 1)` to remove the "t" and get `ca`. The server applies Alice's insert first, so the doc becomes `A cat`. Then it applies Bob's `delete(2, 1)` exactly as written. But position 2 in `A cat` is now "c", not "t". We end up with `A at`. Bob deleted a letter he never touched, and his screen (which applied his own edit first) shows something different from Alice's. The copies have **diverged**.

##### Great solution: Operational Transformation (OT)

**Approach.** Before the server applies an incoming operation, it **transforms** it to account for anything that landed first that the sender hadn't seen yet.

In the example above, Alice's insert put 2 characters at position 0, which is before Bob's target. So everything Bob was pointing at has moved 2 places to the right. OT rewrites Bob's `delete(2, 1)` into `delete(4, 1)`. Apply that to `A cat` and we remove the "t", giving `A ca`. Both intentions survive and both screens match.

Now the case the interviewer will push on: **two users typing at the same spot**. The doc is `cat`. Alice does `insert(3, "s")` and Bob does `insert(3, "!")`. Both want position 3. The server needs a rule that every copy applies the same way, for example "if two inserts hit the same position, the one the server ordered first stays left". If Alice's arrived first, the doc becomes `cats`, Bob's insert gets transformed to `insert(4, "!")`, and everyone ends up with `cats!`. The exact rule doesn't matter much. What matters is that it's **the same everywhere**.

In general OT is a small set of transform functions, one for each pair of operation types (insert against insert, insert against delete, delete against delete). Each one answers: "given that this other edit already happened, what should my edit become so it still means what I meant?"

OT needs **one place** that decides the order of operations for a document. That's fine for us, since we're going to route every editor of a document to the same server anyway.

**Challenges.** The transform functions are fiddly to get exactly right, especially once you add rich text. And OT depends on a central server to order things, so it doesn't fit peer-to-peer or long offline editing well.

##### The alternative: CRDTs

A **CRDT** (Conflict-free Replicated Data Type) avoids transforming positions at all. Instead of saying "the 3rd character", every character gets a **permanent unique ID** and a position that sits **between** its neighbours, like a fraction.

Same example. In `cat`, say the characters sit at positions 0.2, 0.4 and 0.6. Alice wants to add "s" after "t", so she gives it position 0.8. Bob also wants to add "!" after "t", and also picks 0.8. To break the tie, each character's ID also includes who created it, and everyone sorts the same way (say, by position and then by user ID). Every copy ends up with `cats!` or `cat!s`, but they all end up with the **same** one, with no server needed to decide. Deletes don't remove the character. They mark it as deleted (a "tombstone"), so a late-arriving insert that references it still knows where to go.

**Why we still pick OT here.** CRDTs shine when there's no central server, such as peer-to-peer apps or offline-first editing. The cost is extra metadata on every character and tombstones that pile up. We already have one server per document, so OT is the natural fit and keeps each operation tiny. It's worth knowing both and saying why you chose one.

*(extra)* Real-world anchor: Google Docs uses OT. Libraries like Yjs and Automerge are popular CRDTs.

With the "what to send" question settled, here's the design:

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>(Browser)"]
    GW["API Gateway<br/>- routing<br/>- authentication"]
    DS["Document Service<br/>- CRUD for document metadata<br/>- serves stored content"]
    WS["WebSocket Service<br/>- holds editor connections<br/>- orders and transforms ops (OT)<br/>- broadcasts ops"]
    OS[("Object Storage<br/>- S3<br/>- document content blobs")]
    ODB[("Document Operations DB<br/>- Cassandra<br/>- append-only edit log")]
    subgraph DB["Document Metadata DB"]
        DOC["Document<br/>- id<br/>- title<br/>- ownerId<br/>- blobUrl"]
    end
    C --> GW
    GW -->|"createDocument()<br/>getDocument()"| DS
    GW <-->|"websocket<br/>insert() / delete()"| WS
    DS --> DB
    DS --> OS
    WS -->|"append op"| ODB
```

New pieces:

1. **WebSocket Service**: keeps an open connection to every active editor. It receives operations, puts them in order, transforms them with OT, saves them and sends them out.
2. **Document Operations DB (Cassandra)**: the log of every edit. This is a firehose of tiny writes and almost no complex queries, which is exactly what a write-optimised store like Cassandra is good at.

How it works:

1. The user opens a doc. The client opens a WebSocket to `/documents/:id`.
2. The user types. The client sends a small operation like `insert(240, "H")`.
3. The WebSocket Service transforms it against anything that arrived first, gives it the next `seq` number and appends it to the operations DB.
4. Once it's saved, the edit is acknowledged. Saving before acknowledging is what makes it durable.

#### 3) Users see each other's changes in real time

No new boxes. We need two flows: what happens when a document is opened, and what happens when someone types.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CA["Client A<br/>(Browser)"]
    CB["Client B<br/>(Browser)"]
    GW["API Gateway"]
    WS["WebSocket Service<br/>- holds editor connections<br/>- orders and transforms ops (OT)<br/>- broadcasts ops"]
    OS[("Object Storage<br/>- S3<br/>- base document blob")]
    ODB[("Document Operations DB<br/>- Cassandra<br/>- edits since last snapshot")]
    CA <-->|"websocket"| GW
    CB <-->|"websocket"| GW
    GW <--> WS
    WS -->|"1. load base blob"| OS
    WS -->|"2. replay pending ops"| ODB
    WS -.->|"broadcast op"| CB
```

**When a document is loaded:**

1. The client connects over the WebSocket.
2. The server needs the current text. The true current state is the **base blob in object storage plus every edit in the operations DB since that blob was written**.
3. It loads the blob, replays the pending operations on top, and sends the result to the client along with the latest `seq`.

**When updates happen:**

1. Alice types a letter. Her client shows it **immediately** on her own screen, without waiting for the server, and sends the operation.
2. The WebSocket Service transforms it, stamps the next `seq`, and saves it.
3. It then **broadcasts only that operation**, a few bytes, to every other client on the same document.
4. Bob's client applies it, and the letter appears on his screen a few milliseconds later.

Because Alice's client shows her change before the server confirms it, her client may get Bob's edits that were ordered **before** hers. So the client runs OT too: it transforms incoming operations against its own not-yet-confirmed ones. That way her screen ends up matching the server's order.

#### 4) Users see other users' cursors and presence

Cursors are a different kind of data. They change constantly, nobody needs them a minute later, and losing one is harmless.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CA["Client A<br/>(Browser)"]
    CB["Client B<br/>(Browser)"]
    GW["API Gateway"]
    WS["WebSocket Service<br/>- holds editor connections<br/>- orders and transforms ops (OT)<br/>- broadcasts ops<br/>- cursor and presence in memory"]
    ODB[("Document Operations DB<br/>- Cassandra")]
    CA <-->|"updateCursor()"| GW
    CB <-->|"websocket"| GW
    GW <--> WS
    WS --> ODB
    WS -.->|"broadcast cursor"| CB
```

How it works:

1. When the cursor moves, the client sends `updateCursor` over the same WebSocket.
2. The WebSocket Service keeps each user's cursor **in memory** for that document. It's never written to a database.
3. It broadcasts the new position to the other editors, who draw a coloured cursor with the person's name.
4. When a new editor joins, the server sends them the current list of cursors.
5. When a connection closes, the server removes that cursor and tells everyone else the user left.

This works, but it has gaps. Every editor of one document has to land on the **same** WebSocket server, or OT breaks. The operations log grows forever, so opening an old document gets slower and slower. That's what the deep dives fix.

---

### Potential Deep Dives

How much you lead here depends on level. At mid-level the interviewer may drive. At senior and staff, you should spot these problems yourself.

#### 1) How do we scale the WebSocket Service to millions of connections?

The Document Service is easy to scale. It's **stateless**: any instance can handle any request, so we put a load balancer in front, use round robin, and add servers as traffic grows. If one crashes, the load balancer routes around it.

The WebSocket Service is the opposite. It's **stateful**. Each connection lives on one specific machine. And for OT to work, all edits to one document must go through **one** place that orders them. If two servers each ordered edits for the same document, they'd produce different results.

So the hard rule is: **every editor of a document must connect to the same WebSocket server.**

##### Bad solution: round-robin load balancing

**Approach.** Treat the WebSocket Service like the Document Service and spread connections evenly.

**Challenges.** Alice and Bob end up on different servers. Each server orders the edits it sees on its own, and the document diverges. You could have the servers forward every operation to each other, but then nobody owns the order.

##### Good solution: hash the document ID, modulo the server count

**Approach.** Compute `hash(documentId) % N` to pick a server. Everyone opening the same document lands on the same machine, and different documents spread across the fleet.

**Challenges.** Servers come and go. When `N` changes from 10 to 11, almost every document maps to a new server, so nearly every user gets disconnected at once.

##### Great solution: consistent hashing on the document ID

**Approach.** Place servers on a **hash ring**. Hash the document ID onto the same ring and walk clockwise to the first server. That server owns the document. When a server is added or removed, only the documents next to it on the ring move. Everyone else keeps editing without noticing.

*(extra)* Something has to know the current ring, so new connections go to the right server. A coordination service like ZooKeeper can hold the ring, and the gateway (or the server a client first hits) looks it up and redirects if needed.

A few consequences of this design:

- **Exactly one owner at a time.** During crashes or rebalancing, two servers might briefly both think they own a document. To prevent that, a server holds a **lease** on each document: an ownership claim that expires unless the server keeps renewing it. If the owner dies, the lease runs out and another server can safely take over.
- **Crash recovery is contained.** Edits are saved before they're acknowledged, so a crash loses nothing that was confirmed. The new owner reloads the blob plus the saved operations, and the affected users reconnect. Only that document's editors notice a short blip.
- **The hot-document ceiling.** One document means one server, so a single document can't be spread across machines. That's why we capped editors at about 100. For a viral document with thousands of people in it, the options are to batch rapid keystrokes into fewer broadcasts, and to give most visitors a **read-only, slightly delayed** view while only a limited number get live editing.

**Challenges.** Moving documents between servers during scale-up or failure has to be done carefully, and the lease adds a short delay before a new owner can take over.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>(Browser)"]
    GW["API Gateway<br/>- routes by hash(documentId)"]
    ZK[("Coordination Service<br/>- ZooKeeper<br/>- hash ring and leases")]
    WS1["WebSocket Server 1<br/>- owns docs A, D"]
    WS2["WebSocket Server 2<br/>- owns docs B, E"]
    WS3["WebSocket Server 3<br/>- owns docs C, F"]
    C <-->|"websocket"| GW
    GW -->|"look up owner"| ZK
    GW <--> WS1
    GW <--> WS2
    GW <--> WS3
    WS1 -.->|"renew lease"| ZK
```

#### 2) Where do edits get stored, and how do we keep storage under control?

The base document lives as a blob in object storage. Should we rewrite that blob on every keystroke? No. Object storage is built for big, occasional writes, not for 100 people typing several characters a second. That would be the "whole document write" mistake again, in a different costume.

##### Bad solution: rewrite the blob on every edit

**Approach.** Apply each operation and write the full updated document back to object storage.

**Challenges.** Slow and expensive. Every keystroke becomes a multi-kilobyte upload, and two servers doing this could still overwrite each other.

##### Good solution: hybrid storage with an append-only edit log

**Approach.** Keep the **base document as a blob** in object storage, and append each **individual operation** to Cassandra. The current document is the blob with all logged operations replayed on top. The blob is the checkpoint. The log is everything since.

**Challenges.** If the log is never trimmed, it grows forever. Opening a document that's been edited for months means replaying millions of operations, so loading gets slower and slower.

##### Great solution: compaction when a document goes idle

**Approach.** Periodically fold the logged operations back into the blob. This is called **compaction**. The trigger is simple: **when a document has zero active editors**, nobody is touching it, so it's a safe moment for heavy work. The WebSocket Service drops a message on a **message queue**, and a background **Compaction Worker** picks it up and:

1. Reads the base blob from object storage.
2. Applies every pending operation, in `seq` order, to build the full current document.
3. Writes the new blob to object storage.
4. Deletes the operations that were folded in.

After that the blob is fully up to date and the log is empty, ready for the next session.

Why a queue and workers instead of doing it inline? Compaction is slow and no user is waiting on it. That's the textbook case for background work. The queue also absorbs bursts, for example when thousands of documents close at 6 p.m. at once.

*(extra)* To make the swap safe, write the new blob under a **new key**, then point the document's metadata row at it, then delete the old operations. If the worker crashes halfway, the old blob and the log are still intact and the job can simply be retried. Also only delete operations up to the `seq` that was compacted, in case someone reopened the document mid-compaction.

**Challenges.** A document that never goes idle (always someone in it) never compacts. *(extra)* A fallback trigger like "compact when the log passes N operations" covers that, with the owning server writing a snapshot itself since it already holds the current text.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    WS["WebSocket Service"]
    ODB[("Document Operations DB<br/>- Cassandra<br/>- edits since last snapshot")]
    Q[["Message Queue<br/>- compaction jobs"]]
    CW["Compaction Workers<br/>- blob + ops = new blob<br/>- clear applied ops"]
    OS[("Object Storage<br/>- S3<br/>- base document blob")]
    WS -->|"append op"| ODB
    WS -->|"last editor left"| Q
    Q --> CW
    CW -->|"read pending ops"| ODB
    CW -->|"read old / write new blob"| OS
```

#### 3) How do we make opening documents fast?

Most of the time people read documents rather than edit them.

##### Good solution: serve everything from the Document Service

**Approach.** The Document Service reads the blob from object storage and returns it.

**Challenges.** It works, but every open goes all the way to the origin, which is slow for users far away.

##### Great solution: put a CDN in front of object storage

**Approach.** The **CDN** caches document blobs at edge locations close to users. Opening a document fetches the bulk of the text from a nearby edge, then the WebSocket catches the client up on any operations since that blob. The stateless Document Service only handles the small metadata calls, so it scales by simply adding instances behind the load balancer.

**Challenges.** The cached blob can be stale. That's fine as long as the client then replays operations from the blob's last `seq`, which the WebSocket server provides.

#### 4) What about Google Sheets?

Sheets uses the same skeleton: WebSockets, operations instead of snapshots, one owner per sheet, OT-style conflict handling and compaction. But the shape of the data changes a few things.

- **The unit is a cell, not a character.** An operation looks like `setCell(row, col, value)`.
- **Most concurrency gets easier.** Alice editing B2 and Bob editing F17 don't conflict at all. Only edits to the **same** cell clash, which is rare.
- **Structural edits get harder.** If Alice inserts a row above row 5 while Bob edits A5, Bob's edit has to move to A6. It's the same "insert shifts everything after it" problem as text, but in two dimensions and for whole ranges at once.
- **Formulas need a calculation engine.** A cell like `=SUM(B2:B10)` depends on other cells. The system keeps a **dependency graph**, recomputes every affected cell in the right order when one changes, catches circular references, and broadcasts the new values.
- **Grids are huge but sparse.** Store only filled cells, keyed by `(sheetId, row, col)`, and load only the part of the sheet that's on screen.

In one line: Sheets is Docs' collaboration engine, plus a cell model, plus a formula engine.

---

### Final Design

After applying the "Great" solutions, the whiteboard should look roughly like this:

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
    WS["WebSocket Service<br/>- stateful, consistent hashing<br/>- orders and transforms ops (OT)<br/>- broadcasts ops and cursors<br/>- cursor and presence in memory"]
    ZK[("Coordination Service<br/>- ZooKeeper<br/>- hash ring and leases")]
    CDN["CDN<br/>- caches document blobs"]
    OS[("Object Storage<br/>- S3<br/>- base document blob")]
    ODB[("Document Operations DB<br/>- Cassandra<br/>- edits since last snapshot")]
    Q[["Message Queue<br/>- compaction jobs"]]
    CW["Compaction Workers<br/>- blob + ops = new blob"]
    subgraph DB["Document Metadata DB"]
        DOC["Document<br/>- id<br/>- title<br/>- ownerId<br/>- blobUrl"]
    end
    C --> GW
    C -.->|"read content"| CDN
    CDN --> OS
    GW -->|"createDocument()<br/>getDocument()"| DS
    GW <-->|"websocket<br/>insert() / delete()<br/>updateCursor()"| WS
    GW -->|"look up owner"| ZK
    DS --> DB
    DS --> OS
    WS -->|"append op"| ODB
    WS -->|"load blob"| OS
    WS -->|"last editor left"| Q
    Q --> CW
    CW --> ODB
    CW --> OS
    CW -->|"point to new blob"| DB
```

| Component | What it does |
|---|---|
| API Gateway & Load Balancer | Single entry point. Authenticates, sends CRUD calls to the Document Service and WebSockets to the owning server |
| Document Service | Stateless CRUD for document metadata. Scales by adding instances |
| Document Metadata DB | Title, owner and a pointer to the current blob |
| CDN | Caches document blobs near users for fast opens |
| Object Storage (S3) | The base copy of every document, as one blob each |
| WebSocket Service | Holds live connections, orders and transforms edits with OT, broadcasts edits and cursors. One owner per document |
| Coordination Service (ZooKeeper) *(extra)* | Holds the hash ring and ownership leases |
| Document Operations DB (Cassandra) | Append-only log of edits since the last snapshot, partitioned by document |
| Message Queue | Holds compaction jobs when a document goes idle |
| Compaction Workers | Fold the edit log into a new blob and clear the log |

#### The whole flow, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice Client
    participant B as Bob Client
    participant W as WebSocket Server
    participant O as Operations DB
    participant S as Object Storage
    participant Q as Message Queue
    A->>W: open websocket for doc 42
    W->>S: load base blob
    W->>O: read ops since blob
    W-->>A: current text and latest seq
    B->>W: open websocket for doc 42
    W-->>B: current text, latest seq, cursors
    A->>W: insert at 3 the letter s (based on seq 10)
    B->>W: insert at 3 the mark ! (based on seq 10)
    W->>W: order Alice first, transform Bob to insert at 4
    W->>O: append op seq 11 and seq 12
    W-->>A: ack seq 11, Bob op as seq 12
    W-->>B: Alice op as seq 11, ack seq 12
    Note over A,B: both screens now read cats!
    A->>W: close connection
    B->>W: close connection
    W->>Q: doc 42 has no editors, compact it
```

---

### More Follow-up Questions *(extra)*

**How does the client know an edit was saved?**
Each operation carries the last `seq` the client had seen. The server replies with an ack and the new `seq`. Until the ack arrives, the client keeps the operation in a "pending" list and resends it after a reconnect. The server ignores duplicates by checking a client-generated operation ID.

**What happens when a user's connection drops for a minute?**
On reconnect, the client says "my last seq was 120". The server sends every operation after 120, the client transforms its pending edits against them and resends. If the gap is huge, the client just reloads the whole document.

**Why not use a relational database for the edit log?**
You could at small scale. But the workload is a constant stream of tiny appends read back in order by document. Cassandra partitioned by `documentId` with `seq` as the clustering key fits that exactly and scales writes by adding nodes.

**How would you add version history?**
Keep old blobs instead of deleting them after compaction, and keep the operation log for a while. Any point in time is "nearest blob plus operations up to that seq".

**How would you support a document with 10,000 viewers?**
Separate readers from editors. A limited number connect as live editors. Everyone else gets a read-only stream fed from a pub/sub fan-out tier, a second or so behind.

**How would you handle permissions?**
Check them at the gateway when the WebSocket opens, and again in the WebSocket Service before accepting each operation, since access can be revoked while someone is connected.

**OT or CRDT if offline editing becomes a requirement?**
That's the main reason to look at CRDTs. A client can edit for hours offline and merge later without a server deciding the order. The cost is more metadata per character and tombstones to clean up.

---

### What is Expected at Each Level?

**Mid-level (E4).** Mostly breadth. A clear API that splits HTTP management calls from a WebSocket for editing, a working high-level design, and an understanding that sending whole documents loses edits. You should know OT or CRDTs exist and roughly what problem they solve, even if you can't walk through the transforms. It's fine if the interviewer drives the deep dives.

**Senior (E5).** Move quickly through the high-level design, then explain OT with a concrete example and compare it to CRDTs. Explain why the WebSocket Service is stateful and how consistent hashing pins a document to one server. Talk about the hybrid blob plus edit log storage and when to compact, with clear trade-offs.

**Staff+ (E6+).** Go deep on several areas and raise problems before you're asked: single ownership during failover (leases), crash recovery without losing acknowledged edits, the hot-document ceiling, and safe compaction. The interviewer should only need to focus the discussion, not steer it.

---

### Common Mistakes

- Sending the whole document on every change, and letting the last save win.
- Sending operations but applying them as written, so positions drift and copies diverge.
- Load-balancing WebSocket connections round robin, so editors of one document land on different servers.
- Using `hash % N` and disconnecting nearly everyone when a server is added.
- Rewriting the blob in object storage on every keystroke.
- Letting the edit log grow forever with no compaction.
- Storing cursor positions in a database.
- Acknowledging an edit before it's saved.
- *(extra)* Choosing CRDTs without being able to say why, when a central server already exists.

---

### Real-World Trivia *(extra)*

Nice to drop in at senior or staff level. Don't build your answer around it.

- OT dates back to a 1989 research system called GROVE. Google Wave, and later Google Docs, used OT.
- Figma uses a server-ordered approach inspired by CRDTs rather than classic OT.
- Yjs and Automerge are widely used open-source CRDT libraries for collaborative apps.

[Back to index](#index)

---

## 8. Design WhatsApp <a id="topic-whatsapp"></a>

> Based on the [Hello Interview WhatsApp breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/whatsapp) and the [video walkthrough](https://youtu.be/cr6p0n0N-VA). Short version: [08-whatsapp-recap.md](08-whatsapp-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Medium

---

### Understanding the Problem

**What is WhatsApp?** WhatsApp is a messaging app. People use it on their phones and computers to send each other encrypted messages, photos and videos, either one-to-one or in groups. It's famous for being built on Erlang and for serving a huge number of users with a tiny team and not much hardware.

Everything in this design hangs off one idea: each app keeps a long-lived connection open to our servers, and messages flow both ways over it.

#### Functional Requirements

Chat apps have endless features. The interviewer doesn't want all of them. Grab the obvious ones, confirm them, and move on quickly so there's time left for the interesting parts.

**Core requirements**

1. Users should be able to start group chats with multiple participants (up to 100).
2. Users should be able to send and receive messages.
3. Users should be able to receive messages that were sent while they were offline (up to 30 days).
4. Users should be able to send and receive media in their messages.

The third one isn't obvious to everyone, but it's where a lot of the interesting design lives. If you don't bring it up, a good interviewer will probably nudge you towards it.

**Below the line (out of scope)**

- Audio and video calls.
- Interactions with businesses.
- Registration and profile management.

*(extra)* Good clarifying questions to ask up front:

- Mostly 1:1 chats, or big groups? Mostly 1:1. That drives the pub/sub decision later.
- How many messages does a typical user send? About 20 a day.
- Do we need to keep message history on the server forever? No. Once a message is delivered, the device holds the history.

#### Non-Functional Requirements

If you don't use WhatsApp much, ask how people actually use it before writing these down. Are chats mostly between two people? How often do they send messages? These aren't requirements as such, but the answers shape a lot of decisions later.

**Core requirements**

1. The system should deliver messages to online users with **low latency**, under 500 ms.
2. The system should **guarantee delivery**. Messages must eventually reach the people they were sent to.
3. The system should handle **billions of users** with high throughput.
4. The system should **not keep messages** on central servers longer than it needs to.
5. The system should be **fault tolerant**, so the failure of one component doesn't break things.

**Below the line (out of scope)**

- A thorough treatment of security.
- Spam and scraping prevention.

Out-of-scope items are a nice-to-have. They show product sense and give the interviewer a chance to reprioritise. If none come to mind quickly, skip them.

#### Back-of-the-envelope numbers

The source suggests doing math "just in time", when you need it to spot a bottleneck, rather than all up front. These are the numbers that come up along the way:

- **200 million daily active users** sending about **20 messages each** is **4 billion messages a day**, or roughly **40K messages per second**.
- Each 1:1 message means one write to the Message table and one to the recipient's Inbox. With group chats on top, that's around **100K writes per second**. DynamoDB handles that fine when partitioned by user.
- With **1 billion users**, expect about **200 million connected at once**. WhatsApp famously ran **1–2 million connections per host**, so we need **hundreds of chat servers**.

*(extra)* Storage is small because we delete messages once they're delivered. Even if 4 billion messages a day at ~1 KB each sat around for the full 30 days, that's about 120 TB. Most are delivered within seconds, so the real number is much lower.

---

### The Set Up

#### Planning the Approach

Two observations before we draw anything:

1. A 1:1 chat is just a group chat with two people. So we'll design for groups and get 1:1 for free.
2. The problem splits into two halves. One half is **durably** getting messages to users, even if they're offline. The other half is doing it in **real time** when they're online.

The plan is the usual one. Walk through each functional requirement and solve it as simply as we can, even if that means a single server that clearly won't scale. Then use the deep dives to fix scale and failure handling.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

#### Core Entities

Entities are just the nouns we'll keep using. The interviewer isn't grading the list, but getting it wrong means building on a shaky base, so take a moment.

1. **User**: a person with an account.
2. **Chat**: a conversation between 2 and 100 users.
3. **Message**: one message in a chat, with text and optional attachments.
4. **Client**: one device belonging to a user. A user can have several (phone, laptop, tablet).

#### API

Most products get a REST API. A chat app is different. Messages are flying in both directions all the time, and the server needs to push to the client without being asked. That's a perfect fit for a **WebSocket**: a connection that stays open so either side can send at any time.

We'll use WebSockets over TLS. A custom protocol over a raw TLS connection would also work. When the app opens, it connects, and from then on our "API" is just a set of commands sent over that socket.

**Commands the client sends**

Create a chat:

```text
-> createChat
{ participants: [], name } -> { chatId }
```

Send a message:

```text
-> sendMessage
{ chatId, message, attachments: [] } -> { status: SUCCESS | FAILURE, messageId }
```

Create an attachment (we'll change this one later when we design media):

```text
-> createAttachment
{ body, hash } -> { attachmentId }
```

Add or remove someone from a chat:

```text
-> modifyChatParticipants
{ chatId, userId, operation: ADD | REMOVE } -> SUCCESS | FAILURE
```

**Commands the client receives**

Each of those has a matching command the server pushes to other clients. When a client gets one, it replies with an **ack** ("got it, don't send again").

```text
<- chatUpdate
{ chatId, participants: [] } -> RECEIVED

<- newMessage
{ chatId, userId, message, attachments: [] } -> RECEIVED
```

> **The ack matters.** It's easy to skip, but it's how we know for sure a message actually reached the device. Without it we can't safely delete anything from the server, and we can't guarantee delivery.

In a real interview you don't need to write out every payload. Listing the command names is often enough, and saying "I'll come back to this as I learn more" is fine.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    SENT["Commands Sent<br/>* createChat<br/>* sendMessage<br/>* createAttachment<br/>* modifyParticipants"]
    RECV["Commands Received<br/>* newMessage<br/>* chatUpdate"]
```

*(extra)* Same rule as any API: don't trust the client for identity. The sender's `userId` comes from the authenticated connection, not from the payload, and the server sets the timestamp.

---

### High-Level Design

We'll build this up one requirement at a time.

#### 1) Users can start group chats with up to 100 participants

We start with a single **Chat Server** behind a load balancer. It writes chat details to a database. We'll use **DynamoDB** because it gives fast key-value lookups and scales easily, but plenty of other databases would work.

Why an **L4 load balancer**? An L4 balancer just forwards TCP connections. An L7 balancer understands HTTP, so it can route by path or header, or spread separate HTTP requests over many servers. Many L7 balancers support WebSockets, but we don't need any of those HTTP features here. A long-lived socket only needs to land on one server and stay there, and L4 does that with less overhead.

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
    subgraph DB["Database (DynamoDB)"]
        CHAT["Chat<br/>id<br/>name<br/>metadata"]
        CP["ChatParticipant<br/>chatId<br/>participantId"]
    end
    C -->|"WS Connection"| LB
    LB --> CS
    CS --> DB
```

How it works:

1. The user connects and sends `createChat`.
2. The Chat Server writes a **Chat** row, plus one **ChatParticipant** row for each member. Small chats fit in a single DynamoDB transaction (up to 100 items). For chats near the 100 limit we may need to split the writes into batches.
3. The server returns the `chatId`.

How we key the tables:

- **Chat**: we only ever look it up by id, so a simple primary key on `id` is enough.
- **ChatParticipant**: we need two lookups. "Who's in this chat?" and "Which chats is this user in?"
  - The table's key is `chatId` (partition key) plus `participantId` (sort key). Querying by `chatId` gives every member of a chat.
  - A **Global Secondary Index** (GSI) flips it: `participantId` as partition key, `chatId` as sort key. A GSI is a second copy of the table with a different key, and DynamoDB keeps it in sync for us. Querying it gives every chat a user belongs to.

#### 2) Users can send and receive messages

Now we use the WebSocket. To keep things simple, we'll pretend there's **only one Chat Server**. That obviously won't scale, and it's worth saying so out loud so the interviewer doesn't worry. But it lets us get the mechanics right first.

> For infrastructure-style problems, reason about one machine first. The path to scale is usually clear from there. If you jump straight to scale without knowing how the basic flow works, it's easy to paint yourself into a corner.

The Chat Server keeps an **in-memory map from user id to WebSocket connection**. That tells it who is online and how to reach them. The whiteboard doesn't change from step 1.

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
    subgraph DB["Database (DynamoDB)"]
        CHAT["Chat<br/>id<br/>name<br/>metadata"]
        CP["ChatParticipant<br/>chatId<br/>participantId"]
    end
    C -->|"WS Connection"| LB
    LB --> CS
    CS --> DB
```

How it works:

1. The sender sends `sendMessage` to the Chat Server.
2. The server looks up everyone in the chat from the ChatParticipant table.
3. For each participant, it finds their connection in its map and sends the message.

We're making big assumptions: everyone is online, everyone is on this one server, and every connection is healthy. Under those conditions it works. We'll remove the assumptions one at a time.

#### 3) Users can receive messages sent while they were offline (up to 30 days)

To deliver to people who are offline, we have to **store messages**. While we're at it, this also makes delivery more reliable.

We give every user an **Inbox**: a list of messages that haven't been delivered to them yet. Every message goes into each recipient's inbox. If they're online, we try to deliver right away. If not, it waits there until they come back.

Is the extra writing a problem? About 40K messages per second, each written once to Message and once per recipient to Inbox, comes to roughly 100K writes per second including groups. That's comfortable for DynamoDB with `userId` as the partition key.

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
    subgraph DB["Database (DynamoDB)"]
        CHAT["Chat<br/>id<br/>name<br/>metadata"]
        CP["ChatParticipant<br/>chatId<br/>participantId"]
        INBOX["Inbox<br/>recipientId<br/>messageId"]
        MSG["Message<br/>id<br/>chatId<br/>contents<br/>creatorId<br/>timestamp"]
    end
    C -->|"WS Connection"| LB
    LB --> CS
    CS -->|"Chat<br/>Messages"| DB
```

Sending a message:

1. The sender sends `sendMessage` to the Chat Server.
2. The server looks up the chat's participants.
3. It writes the message to the **Message** table and adds an **Inbox** entry for each recipient.
4. It returns SUCCESS or FAILURE to the sender, with the final message id.
5. It looks up each recipient's connection and tries to deliver with `newMessage`.
6. Each connected client acks. The server then deletes that client's Inbox entry.

When an offline user comes back:

1. The server reads their Inbox to find undelivered message ids.
2. It loads each message from the Message table.
3. It sends them down the connection as `newMessage`.
4. The client acks each one.
5. The server deletes the matching Inbox entries.

Finally, we don't want to keep anything forever. A **TTL** (time to live) on Inbox and Message items lets DynamoDB delete them automatically after 30 days.

The order matters here: **save first, then deliver**. Because the message is durable before we even try to push it, a failed push just means it waits in the Inbox. That's what gives us guaranteed delivery.

#### 4) Users can send and receive media

Media is heavy. It eats bandwidth and storage, and our Chat Servers and DynamoDB aren't built for it. It's better to use tools made for the job. This is also how WhatsApp really works: attachments go through a separate HTTP service, not the chat connection.

##### Bad solution: send media through the Chat Server into the database

**Approach.** The client sends the file over the WebSocket. The Chat Server stores it in the database, and we add another command so recipients can fetch it.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    CS["Chat Server"]
    DB[("Database")]
    C --> CS
    CS --> DB
```

**Challenges.** Most databases, DynamoDB included, aren't designed to hold large binary files. And our Chat Servers waste their bandwidth shuffling bytes around instead of delivering messages.

##### Good solution: Chat Server forwards media to blob storage

**Approach.** The Chat Server still receives the file, but saves it to **blob storage** (like S3) with a 30-day TTL, since we don't keep things forever. Recipients download directly from blob storage using a **pre-signed URL**: a link that grants temporary access to one file. A CDN in front won't help much, because with at most 100 people in a chat, the same file isn't downloaded many times.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    CS["Chat Server"]
    DB[("Database")]
    BLOB[("Blob Storage")]
    C --> CS
    CS --> DB
    CS -->|"Write Media"| BLOB
    C -->|"Read Media"| BLOB
```

**Challenges.** The Chat Server is still a pointless middle step for uploads. We also don't delete media once everyone has downloaded it, and encryption needs extra work.

##### Great solution: upload directly to blob storage with pre-signed URLs

**Approach.** The client asks the Chat Server for an upload target (for example a `getAttachmentTarget` command) and gets back a pre-signed upload URL. It uploads straight to blob storage. Then it sends the resulting URL in its message as an opaque string. Downloads work the same as in the good solution: recipients fetch directly from blob storage with a pre-signed URL.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    CS["Chat Server"]
    DB[("Database")]
    BLOB[("Blob Storage")]
    C -->|"Retrieve Upload<br/>Target"| CS
    CS --> DB
    C -->|"Read/Write<br/>Media"| BLOB
```

**Challenges.** We still don't delete media as soon as every recipient has it, and encryption and security need extra steps.

*(extra)* This replaces the earlier `createAttachment` command. The `hash` field from that command is still useful: if the same file was uploaded recently, we can skip the upload.

At this point we have real-time delivery, offline delivery and media. It just doesn't scale yet.

---

### Potential Deep Dives

Now we use the non-functional requirements to harden the design. At every level you should be quick to say that one Chat Server won't scale. Beyond that, at mid-level the interviewer may drive. At senior and staff, you should spot the problems yourself.

#### 1) How do we handle billions of simultaneous users?

One server can't hold billions of users, and it would make deploys and failures a nightmare. So we need many Chat Servers. With 1 billion users and about 200 million online at once, at 1–2 million connections per host, that's hundreds of servers.

But more servers creates a new problem. The sender and the recipients might be connected to **different servers**.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    A["User A"]
    B["User B"]
    C["User C"]
    CS1["Chat Server 1"]
    CS2["Chat Server 2"]
    A -->|"1. User A tries to send<br/>a message to B and C"| CS1
    CS1 -->|"2. Message is delivered to B"| B
    CS1 -.->|"3. Message can't be delivered to C<br/>because not connected to Server 1"| C
    C --- CS2
```

So this is a **routing** problem: how does Server 1 get a message to the server that holds User C's connection?

##### Bad solution: just add a load balancer and more servers

**Approach.** Put a load balancer in front and add hosts.

**Challenges.** It doesn't work. The server that receives a message has no idea where the recipients are connected, so it can't deliver. Don't propose this in an interview.

##### Bad solution: a Kafka topic per user

**Approach.** A lot of candidates reach for a queue. The idea: make one Kafka topic per user, acting as their inbox. When a user connects, their Chat Server subscribes to their topic. To send to someone, publish to their topic, and whichever server is subscribed passes it to their socket.

**Challenges.** Kafka isn't built for billions of topics. Each topic costs roughly 50 KB of overhead, so 1 billion users means 50 TB or more just in topic overhead. You could group users into "super topics" per server, but you'd end up reinventing the better options below.

##### Good solution: consistent hashing of users to Chat Servers

**Approach.** Always assign each user to a specific Chat Server based on their user id. Then we always know which server owns which user. **Consistent hashing** is a way to split ids across servers so that adding or removing a server only moves a small share of users.

A central registry, such as **Etcd** or **ZooKeeper**, keeps track of the servers, their addresses and which part of the hash space each one owns. When a user connects, we send them to their assigned server. When a message needs to go to someone, the sending server looks up the owner and calls it directly, and that server pushes it down the socket if the user is online.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    CS1["Chat Server"]
    CS2["Chat Server"]
    CS3["Chat Server"]
    REG[("Etcd<br/>Chat Server Registry")]
    DB[("Database<br/>(DynamoDB)")]
    C -->|"WS Connection"| CS1
    CS1 -->|"Look Up<br/>Chat Server Address"| REG
    CS1 --> CS2
    CS1 --> CS3
    CS1 --> DB
```

**Challenges.**

- Every Chat Server needs a connection to every other Chat Server. That pushes us towards a small number of very large servers.
- Adding servers is delicate. We have to drop connections in a controlled way so users move to their new server without all reconnecting at once (a **thundering herd**). During the move, we have to send events to both the old and new server so nothing is lost.

All solvable, but the interviewer will expect you to explain how. That's why this is "good" rather than "great".

##### Great solution: Redis Pub/Sub

**Approach.** Use a system built for passing messages between servers. **Redis Pub/Sub** lets a server subscribe to a named channel and receive anything published to it. Internally it's a light map from channel names to subscriber connections.

On connect:

1. The user's Chat Server subscribes to the channel for that user id.
2. Anything published there gets forwarded to the user's WebSocket.

On send:

1. Publish the message to the channel of each recipient's user id.
2. Whichever Chat Server is subscribed receives it.
3. That server forwards it down the user's WebSocket.

Why not Kafka again? Kafka stores messages on disk and tracks consumer offsets, so every topic carries real overhead. Redis Pub/Sub stores nothing. A channel is basically an in-memory pointer to its subscribers. We still wouldn't run it all on one Redis node. We'd shard channels across a Redis cluster by user id.

Pub/Sub is **at-most-once**: if nobody is listening or Redis hiccups, the message is dropped. That's fine, because of the order we already chose:

1. Write to the Message table and create Inbox entries (durable).
2. Return success to the sender.
3. Publish to Pub/Sub for real-time delivery (best effort).

If step 3 fails, the message is still safe. The recipient gets it when they reconnect and sync their Inbox, or through a catch-up mechanism for connected clients (see Deep Dive 4).

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    CS1["Chat Server"]
    CS2["Chat Server"]
    PS[("Redis Pub/Sub")]
    DB[("Database<br/>(DynamoDB)")]
    C -->|"WS Connection"| CS1
    CS1 -->|"Subscribe to Topics<br/>for UserId"| PS
    CS2 -->|"Subscribe to Topics<br/>for UserId"| PS
    CS1 --> DB
    CS2 --> DB
```

Worried Redis can't keep up? Canva published a benchmark where one Redis host handled 100,000 mouse-position updates per second at 27% CPU. Pub/Sub just passes messages along, so it's very efficient.

**Challenges.** Going through Redis adds a few milliseconds of latency. Each Chat Server also needs a connection to each Redis node, but there aren't many of those, so it's manageable.

##### Should channels be per user or per chat?

A natural follow-up: why one channel per **user** instead of one per **chat**? It depends on how many chats each user has and how big they are. Two scenarios make it clear.

**Scenario 1: lots of 1:1 chats** (say each user has 250 of them).

- *Per chat:* each Chat Server has to subscribe to 250 channels for every connected user. Sending publishes to 1 channel.
- *Per user:* 1 subscription per connected user. Sending publishes to 1 channel (the recipient's).

Per user wins easily: 1 subscription instead of 250.

**Scenario 2: one big chat with 100 people.**

- *Per chat:* 1 subscription per user, and a send publishes to 1 channel.
- *Per user:* 1 subscription per user, but a send has to publish to 99 channels.

Here per chat saves a lot of publishing.

WhatsApp is mostly 1:1 chats, and we've capped groups at 100. So **per user** is the right default.

For senior and staff candidates, this is a small version of the **celebrity problem**: a rare case (big groups) causing a lot of the load. A fix is to switch strategy by chat size. When a user connects, also subscribe them to the channels of any chats above a threshold, say 25 people. Messages in those big chats go to the chat channel. Messages in small chats go to user channels. The tricky part is when a chat crosses the threshold: servers need time to subscribe, so for a short while we publish to both.

#### 2) How do we handle multiple devices for one user?

So far each user has one device. In reality people have a phone, a laptop, maybe a tablet. If my phone got a message but my laptop was off, the laptop still needs that message when it wakes up. A per-user Inbox can't track that.

Multiple devices means we need to:

- Find all the active clients for a user.
- Retire clients that no longer exist, so we don't keep storing messages for them.
- Deliver each message to every client.

We can do this with small changes:

- Add a **Clients** table that maps each user to their client ids.
- When looking up a chat's participants, also look up each participant's clients.
- Make the **Inbox per client** instead of per user.
- When sending, write an Inbox entry and deliver to every client of each recipient.
- **Pub/Sub doesn't change.** Chat Servers still subscribe by user id.

To keep storage and throughput under control, cap it, for example at 3 clients per account.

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
    CS --> PS
```

#### 3) What if the WebSocket connection silently dies?

People are often on bad networks. The socket can look open while nothing actually gets through, and we only find out when a send times out. TCP's own keepalive can take minutes to notice, which is far too slow for chat.

##### Bad solution: do nothing

**Approach.** Wait for TCP to time out and close the socket. The client reconnects and syncs from its Inbox.

**Challenges.** That can take minutes. The user stares at an app that looks connected but isn't, missing messages the whole time.

##### Good solution: ack timeouts on delivery

**Approach.** When the server sends a message, it waits for the client's ack. If no ack arrives within a short timeout (500 ms to 2 s), it retries. After a few failed tries it assumes the socket is dead and closes it, which forces the client to reconnect and sync from the Inbox. This reuses the ack we already have for clearing the Inbox.

**Challenges.** It only catches failures while we're sending. If the connection dies during a quiet period, we won't know until the next message.

##### Great solution: heartbeats

**Approach.** The server sends a small ping every 10 to 30 seconds. The client must reply with a pong within a few seconds (say 5). No pong, and the server closes the connection. The client reconnects and syncs from the Inbox. Dead connections are found in seconds, not minutes.

**Challenges.** It adds traffic. With 200 million connected users and a 10-second interval, that's 20 million ping/pong pairs per second. They're tiny, so in practice it's fine. The bonus is a clear upper limit on detection time: a 10 s interval plus a 5 s timeout means any dead connection is caught within 15 seconds.

#### 4) What if Redis drops a message?

Pub/Sub is at-most-once. Because we write to the Inbox first, **every message is eventually delivered**. The question is how a client that's still connected finds out quickly that it missed one.

##### Good solution: periodic polling

**Approach.** Every 30 to 60 seconds, the client sends a "sync" request. The server checks its Inbox and sends anything still undelivered.

**Challenges.** Load grows with connected users. 200 million clients polling every 30 seconds is about 7 million queries per second just for syncing. Longer intervals help, but cost latency. Still, it's a tunable knob and "good enough" for a lot of cases.

##### Good solution: sequence numbers per chat

**Approach.** Give every message in a chat an increasing **sequence number**. Clients remember the last one they saw. If they get #5 but last saw #3, they know #4 is missing and ask for a re-sync. A separate Redis instance can hand out the numbers with `INCR`, which is an atomic increment.

**Challenges.** You only notice a gap when the next message arrives. If the chat goes quiet right after the missed message, nobody notices. You still need polling as a backstop.

##### Great solution: heartbeats plus a per-user sequence number

**Approach.** Combine the heartbeat from Deep Dive 3 with sequence numbers:

1. Keep **one counter per user**. Every message to that user increments it.
2. Put the user's current counter in every heartbeat ping.
3. If the client's own counter is behind, it requests a sync right away.

Missed messages are found within one heartbeat interval, and it costs almost nothing extra because we're already sending heartbeats.

**Challenges.** The per-user counter needs an atomic increment, which means another dependency like Redis `INCR`. The upside is that one counter catches missed messages across all of that user's chats.

In practice, real systems layer all of this: heartbeats catch dead connections, sequence numbers catch missed messages, and polling is the last safety net.

#### 5) How do we handle out-of-order messages?

The short answer: **we mostly don't**.

Guaranteeing exact order in a distributed system is a lot of work. You'd have to hold messages back for a while in case an earlier one is late, then re-order them. Flink does this with watermarks. But chat users would rather see new messages immediately than wait for perfect order.

So we keep it simple:

1. All Chat Servers sync their clocks with **NTP** (Network Time Protocol). It isn't perfect, but it's close.
2. When a message reaches a Chat Server, the server stamps it with the time it was received.
3. Clients sort messages by that server timestamp.

Every client then shows the same order, even if messages arrive in a different order. Now and then a message will appear "above" one that was actually sent later. Users are fine with that.

#### 6) How do we add "last seen"?

The interviewer asks: "How would you show when someone was last online?" We want it to be cheap and to scale.

##### Bad solution: write a timestamp on every action

**Approach.** Update a `lastSeen` field in the database every time the user does anything: sends, receives, or answers a heartbeat.

**Challenges.** Huge write volume. With 200 million connected users and heartbeats every 10 to 30 seconds, that's millions of writes per second for a feature that doesn't matter much. And the value is stale the moment it's written, so we're paying for consistency we don't need.

##### Great solution: store the last disconnect, and ask live servers for "online"

**Approach.** Two insights:

- We already know when a user **disconnects**, because their socket closes (or we close it after missed heartbeats).
- If a user is **online**, their Chat Server can just tell us.

So we keep a **LastSeen** table in DynamoDB with one row per user: the time of their last disconnect. We only write it when someone disconnects. A **conditional write** ("only update if the new time is later than the stored one") stops two servers from overwriting a newer value with an older one.

Two new commands:

```text
-> getLastSeen
{ targetUserId, requestingUserId }

<- updateLastSeen
{ targetUserId, reporter: DATABASE | SERVER, lastSeen: ONLINE | <date> }
```

How a lookup works:

1. The client sends `getLastSeen` for the person it wants to check.
2. The Chat Server does two things in parallel:
   - Reads the LastSeen table and publishes an `updateLastSeen` with that date to the requester's Pub/Sub channel.
   - Publishes a `getLastSeen` to the **target user's** Pub/Sub channel.
3. If the target is connected, their Chat Server receives that and publishes an `updateLastSeen` saying **ONLINE** to the requester's channel.
4. The client merges the two answers. If it got ONLINE, show the green dot. If not, show the last disconnect time.

This needs one row per user and one write per disconnect. Very cheap.

**Challenges.** For an online user, the two answers can arrive at slightly different times. The client should either wait a moment before showing anything or update the display smoothly. And we rely on Chat Servers to record disconnects, so if a server crashes it may not write them. Users still connected will reconnect to another server shortly anyway. To be safer, we can also write to the LastSeen table on connect.

---

### Final Design

After the deep dives, the whiteboard looks roughly like this:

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

The source's final whiteboard is the "adding clients" picture. Blob Storage comes from the media step, so it's drawn here too.

| Component | What it does |
|---|---|
| Client | Phone or computer app. Keeps one WebSocket open, acks every message, uploads and downloads media directly |
| L4 LB | Forwards long-lived TCP/WebSocket connections to a Chat Server |
| Chat Server | Holds user connections, writes messages and Inbox entries, publishes and subscribes on Pub/Sub, sends heartbeats |
| Redis Pub/Sub | Passes messages between Chat Servers. One channel per user, sharded by user id. At-most-once, stores nothing |
| Database (DynamoDB) | Chat, ChatParticipant (with a GSI by participant), Message, Inbox (per client), Clients. TTL clears old data after 30 days |
| Blob Storage | Holds media with a 30-day TTL. Accessed with pre-signed URLs |

#### Sending a message, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant A as Sender Client
    participant S1 as Chat Server 1
    participant DB as DynamoDB
    participant PS as Redis Pub/Sub
    participant S2 as Chat Server 2
    participant B as Recipient Client
    A->>S1: sendMessage (chatId, message)
    S1->>DB: get participants and their clients
    S1->>DB: write Message and one Inbox row per client
    S1-->>A: SUCCESS with messageId
    S1->>PS: publish to recipient user channel
    PS->>S2: deliver (S2 is subscribed for that user)
    S2->>B: newMessage
    B-->>S2: ack RECEIVED
    S2->>DB: delete Inbox row for that client
    Note over B,S2: If Pub/Sub drops it, the Inbox row stays and the client syncs later
```

#### Reconnect and sync *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant B as Client
    participant S as Chat Server
    participant PS as Redis Pub/Sub
    participant DB as DynamoDB
    B->>S: open WebSocket
    S->>PS: subscribe to user channel
    S->>DB: read Inbox rows for this client
    S->>DB: load those messages
    S->>B: newMessage for each one
    B-->>S: ack each one
    S->>DB: delete acked Inbox rows
```

---

### More Follow-up Questions *(extra)*

**How do offline users find out they have a message?**
If the recipient has no live connection, the Chat Server (or a small notification worker) sends a push notification through APNs or FCM. The push just wakes the app. The message itself still comes from the Inbox when the app connects.

**How do read receipts and "delivered" ticks work?**
They're just more messages. When a client acks, the server can tell the sender "delivered". When the user opens the chat, the client sends a "read up to message X" event, which travels through the same Pub/Sub path. In groups, only show "read" when everyone has read it.

**What about typing indicators?**
Send them over Pub/Sub only. Don't store them, and it's fine if some get lost. Throttle them on the client to one every few seconds.

**How does end-to-end encryption change things?**
The server can't read messages. Clients encrypt for each recipient device (that's the Signal protocol), so the server stores and forwards ciphertext. Our design barely changes, but it's another reason the Inbox is per client: each device gets its own encrypted copy. Media is encrypted before upload, and the key travels inside the message.

**How do we stop duplicate messages when the client retries?**
Have the client generate a message id (or an idempotency key) before sending. If the server sees the same id twice, it returns the original result instead of writing again. Clients also ignore a `newMessage` they've already shown.

**What if a Chat Server crashes?**
All its users lose their sockets, reconnect through the L4 LB to other servers, resubscribe, and sync from their Inbox. Nothing is lost, since everything was saved before delivery. Add random jitter to reconnects to avoid a thundering herd.

**How would you go multi-region?**
Keep users' connections in the nearest region. Pub/Sub stays regional, and cross-region messages go through a replicated store or a regional relay. The source mentions regionalization and cell-based architecture as good staff-level topics.

**What if groups had to be much bigger, like 1,000+?**
Fan-out per user gets expensive. Lean on the per-chat channel idea from Deep Dive 1, and consider storing one copy of the message with a per-member "read up to" pointer instead of one Inbox row per member.

---

### What is Expected at Each Level?

**Mid-level (E4).** Mostly breadth (about 80% breadth, 20% depth). Define the API clearly and get to a working high-level design that meets the requirements. Expect to be asked what a WebSocket is and how it works. The scaling story can have rough edges, as long as you know where they are. It's fine if the interviewer drives the later part.

**Senior (E5).** About 60% breadth, 40% depth. Move quickly through the high-level design so there's time for scaling and reliability. Knowing consistent hashing and how long-lived sockets behave is expected. Be able to argue trade-offs, for example per-user versus per-chat channels, in terms of scale, performance and maintainability.

**Staff+ (E6+).** About 40% breadth, 60% depth. Go two or three levels deep on failure modes and bottlenecks, and spot problems before being asked. Good topics include fault tolerance, database tuning, regionalization and cell-based architecture. The interviewer should only need to focus the conversation, not steer it.

---

### Common Mistakes

- Using REST and polling for the main message flow instead of a WebSocket.
- Skipping the client ack, so there's no way to know a message really arrived.
- Pushing to the recipient before saving the message, so a dropped push means a lost message.
- Adding more Chat Servers behind a load balancer without solving routing between them.
- One Kafka topic per user.
- Sending media through the Chat Server or storing it in the database.
- Relying on TCP keepalives to notice dead connections.
- Trying to guarantee perfect message ordering instead of sorting by server time.
- Writing "last seen" on every heartbeat.
- *(extra)* Trusting a `userId` sent by the client instead of the authenticated connection.
- *(extra)* Keeping messages forever, which breaks the "don't store longer than needed" requirement.

---

### Real-World Trivia *(extra)*

Nice to drop in at senior or staff level. Don't build your answer around it.

- WhatsApp ran on **Erlang** and FreeBSD. In 2012 they reported over 2 million concurrent connections on a single server.
- When Facebook bought WhatsApp in 2014, it had about 450 million users and roughly 50 engineers.
- WhatsApp's end-to-end encryption is built on the **Signal protocol**, rolled out to all users in 2016.
- Its wire protocol started as a trimmed-down version of **XMPP**, sometimes called FunXMPP.

[Back to index](#index)

---

## 9. Design a Distributed Cache (Redis-like) <a id="topic-distributed-cache"></a>

> Based on the [Hello Interview Distributed Cache breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/distributed-cache) and their [Redis deep dive](https://www.hellointerview.com/learn/system-design/deep-dives/redis). Short version: [09-distributed-cache-recap.md](09-distributed-cache-recap.md).
>
> The full breakdown is behind a paywall. The requirements, scale numbers and the list of deep dives come straight from its public part. The explanations under each heading are rebuilt from the Redis deep dive and standard practice, and the diagram labels reuse the Redis deep dive whiteboards where they fit.
>
> Sections marked *(extra)* go beyond the original material. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Medium

---

### Understanding the Problem

**What is a distributed cache?** It's a key-value store that keeps data in memory, spread across many machines. One machine only has so much RAM and CPU. A distributed cache gets around that by splitting the data across a cluster of nodes and copying it, so the cache keeps working when a single node dies.

Think Redis or Memcached. Application servers put hot data in it so they don't have to hit a slower database on every request.

#### Functional Requirements

This is an infrastructure question, so the "users" are other services calling our cache. Keep the list short and close to what Redis does at its core.

**Core requirements**

1. Users should be able to `set`, `get` and `delete` key-value pairs.
2. Users should be able to configure an expiration time (TTL) for a key-value pair.
3. Data should be evicted using a **Least Recently Used (LRU)** policy when the cache is full.

**Below the line (out of scope)**

- Users configuring the cache size.

We picked LRU, but check with your interviewer if they didn't say. Other eviction policies exist: LFU (least frequently used), FIFO, or something custom.

*(extra)* Good clarifying questions to ask up front:

- Plain strings only, or rich types like lists and sorted sets? Assume plain values.
- Is this a cache in front of a database, or the only copy of the data? A cache. Losing data is annoying, not fatal.
- Roughly how big are values? Assume small, a few KB at most.

#### Non-Functional Requirements

Ask about scale here, because it shapes everything after. The answer we'll work with: up to **1 TB of data** and a peak of **100k requests per second**.

**Core requirements**

1. The system should be **highly available**. Eventual consistency is acceptable.
2. The system should support **low latency**: under 10 ms for `get` and `set`.
3. The system should **scale** to 1 TB of data and 100k requests per second.

**Below the line (out of scope)**

- Durability, meaning data surviving restarts.
- Strong consistency guarantees.
- Complex queries.
- Transactions.

We're making some strong assumptions here, so say them out loud. You've almost certainly used a cache before and know the trade-offs. Some interviewers will care about durability, for example. Just ask.

#### Back-of-the-envelope numbers *(extra)*

You don't need to be precise. The point is to find the bottleneck.

- **Memory.** A commodity cache node might have 64 GB of RAM. We can't fill all of it with data (overhead for pointers, fragmentation, the OS), so plan on about 32â€“50 GB usable. 1 TB divided by ~32 GB is about **32 primary nodes**. Add some headroom and call it around 40.
- **Throughput.** A single Redis node handles something like 100k simple operations per second. Spread 100k requests per second over 40 nodes and each node sees ~2.5k. Easy.
- **Replicas.** One replica per primary doubles the node count, to around 80 machines.

So the bottleneck here is **memory, not throughput**. That tells us the main reason to shard is to fit the data, and we've got plenty of CPU headroom for spikes and hot keys.

---

### The Set Up

#### Planning the Approach

The plan is the same as any product question. Build a working design one functional requirement at a time, starting with a single node. Then use the non-functional requirements (availability, latency, scale) to drive the deep dives, which is where we spread it across many machines.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10â€“15 min |
| Deep dives | ~10â€“15 min |

#### Core Entities

There isn't much here, which is normal for an infrastructure question.

1. **Key**: a unique string that identifies a value.
2. **Value**: the data we store. We treat it as an opaque blob of bytes.
3. **Expiration time (TTL)**: optional. When the key should stop being returned.

*(extra)* Inside a node, each entry also carries a couple of fields we'll need later: the absolute time it expires, and pointers into the LRU list.

```text
Entry {
  key        string
  value      bytes
  expiresAt  timestamp or null
  prev, next pointers into the LRU list
}
```

#### API

Three operations, one per verb. We can write them as REST endpoints to keep things readable, even though a real cache would use a lean binary or text protocol over long-lived TCP connections (Redis uses one called RESP).

**Set a value.** The TTL is optional. Without it, the key lives until it's evicted or deleted.

```text
POST /:key
Body: { value, ttl? }
```

**Get a value.**

```text
GET /:key -> { value }
```

**Delete a value.**

```text
DELETE /:key
```

*(extra)* In Redis these map to `SET key value EX 60`, `GET key` and `DEL key`. Mentioning that shows you know where the design is heading, but don't get lost in Redis commands.

---

### High-Level Design

We'll start with a single cache server and make it do everything the functional requirements ask. Scaling it out comes in the deep dives.

#### 1) Users can set, get and delete key-value pairs

At its heart, a cache is just a hash table in memory. A hash table gives us average O(1) lookups, inserts and deletes, which is exactly what we want.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    CS["Cache Server<br/>- Hash Table<br/>- key: value"]
    C -->|"set(key, value)<br/>get(key)<br/>delete(key)"| CS
```

The components we need:

1. **Client**: any application server that wants to cache data.
2. **Cache Server**: one process holding a hash table in memory.

How it works:

1. `set`: the server hashes the key and stores the value in the table, overwriting any old value.
2. `get`: the server looks up the key and returns the value, or "not found".
3. `delete`: the server removes the key from the table.

*(extra)* Redis runs every command on a single thread, one at a time. That sounds slow, but each command takes microseconds, and it means the hash table never needs locks. Two clients writing the same key can't corrupt anything. One simply wins.

#### 2) Users can configure an expiration time for key-value pairs

Next, keys need to disappear after their TTL. We store an expiry time with each entry and need a way to honour it.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    CS["Cache Server<br/>- Hash Table<br/>- key: (value, expiresAt)<br/>- Expiry check on read<br/>- Background cleanup job"]
    C -->|"set(key, value, ttl)<br/>get(key)<br/>delete(key)"| CS
```

When a `set` comes in with a TTL, we turn it into an absolute time (`now + ttl`) and save it next to the value.

There are two ways to remove expired keys, and we want both:

1. **On read (lazy expiry).** When a `get` finds a key whose time has passed, we delete it and return "not found". This guarantees a client never sees an expired value.
2. **In the background (active expiry).** Lazy expiry alone isn't enough. A key nobody reads again would sit in memory forever. So a background job regularly looks for expired keys and removes them.

How it works:

1. The client calls `set(key, value, ttl)`. The server stores the value with `expiresAt = now + ttl`.
2. On every `get`, the server checks `expiresAt`. If it's in the past, it deletes the entry and returns a miss.
3. Every so often, the cleanup job removes expired entries nobody has asked for.

*(extra)* Scanning every key would be expensive with a big table. Redis instead samples a small batch of keys that have a TTL, deletes the expired ones, and repeats straight away if a lot of the sample was expired. That keeps the cost of cleanup small and roughly in line with how many keys are actually expiring.

#### 3) Data is evicted using an LRU policy

Expiry handles stale data, not a full cache. When memory runs out, we need to pick something to throw away. With LRU, we drop the key that was used least recently.

To do that in O(1), we pair the hash table with a **doubly linked list**. The list keeps entries in order of use. The most recently used entry sits at the head and the least recently used at the tail. The hash table points straight at each list node, so we can find and move any entry without searching.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    subgraph CS["Cache Server"]
        HT["Hash Table<br/>- key: list node"]
        LL["Doubly Linked List<br/>- head = most recently used<br/>- tail = least recently used"]
        HT --> LL
    end
    C -->|"set(key, value, ttl)<br/>get(key)<br/>delete(key)"| CS
```

How it works:

1. `get`: find the entry through the hash table. If found, move its node to the head of the list, then return the value.
2. `set` for a new key: add a node at the head and point the hash table at it.
3. `set` for an existing key: update the value and move the node to the head.
4. If memory is over the limit after a `set`, remove the node at the tail and delete its key from the hash table. Repeat until we're under the limit.
5. `delete`: unlink the node from the list and remove it from the hash table.

All of these are O(1). Here's the idea in a few lines:

```python
def get(key):
    node = table.get(key)
    if node is None or node.expired():
        return None
    lru.move_to_head(node)
    return node.value

def set(key, value, ttl=None):
    node = table.get(key) or lru.add_head(Node(key))
    node.value, node.expires_at = value, expiry(ttl)
    lru.move_to_head(node)
    table[key] = node
    while memory_used() > limit:
        old = lru.pop_tail()
        del table[old.key]
```

*(extra)* Real Redis cheats a little. Keeping two extra pointers per key costs memory, so with the `allkeys-lru` policy it samples a handful of keys and evicts the oldest of those. That's close enough to true LRU for a cache. Also note that out of the box Redis doesn't evict at all; it rejects writes once memory is full. For a cache you have to turn eviction on.

We now have a single-node cache that does everything we asked. But one machine can't hold 1 TB, and if it dies the whole cache is gone. That's what the deep dives fix.

---

### Potential Deep Dives

Now we use the non-functional requirements to harden the design. At mid-level the interviewer may lead here. At senior and staff, you should raise most of these yourself.

#### 1) How do we ensure our cache is highly available and fault tolerant?

Right now, if the one server crashes, every client gets misses and all that load lands on the database behind us. We need copies of the data on other machines, and a way to switch over when a node dies.

##### Bad solution: a single node with no replicas

**Approach.** Run one server per shard and hope it stays up. If it crashes, restart it and let the cache warm up again from the database.

**Challenges.** Every restart means a cold cache. All reads fall through to the database at once, which can knock it over. That breaks our availability requirement.

##### Good solution: synchronous replication

**Approach.** Give each primary one or more replicas. On every write, the primary sends the change to its replicas and waits for them to confirm before replying to the client. If the primary dies, a replica already has everything and can take over.

**Challenges.** Every write now waits for the slowest replica. That hurts our 10 ms latency goal, and if a replica is slow or unreachable, writes stall. We're paying for strong consistency we said we didn't need.

##### Great solution: asynchronous replication with automatic failover

**Approach.** The primary applies the write, replies to the client right away, and streams the change to its replicas in the background. This is what Redis does. Writes stay fast, and replicas usually trail the primary by a few milliseconds.

To fail over, something needs to notice the primary is gone. In Redis Cluster, nodes **gossip** with each other: they regularly exchange small messages about who's alive. When a majority of primaries agree that one has stopped responding, one of its replicas is promoted. Clients learn about the new primary and carry on. *(extra)* Outside cluster mode, **Redis Sentinel** plays the same watchdog role.

Replicas also help on the read side. We can send some reads to replicas if we're fine with data that may be a few milliseconds old, which fits our eventual consistency requirement.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    M["Main<br/>- Accepts reads and writes"]
    S1["Secondary<br/>- Copy of Main<br/>- Can serve reads"]
    S2["Secondary<br/>- Copy of Main<br/>- Can serve reads"]
    C -->|"set / get / delete"| M
    C -.->|"get (may be slightly stale)"| S1
    M -->|"async replication"| S1
    M -->|"async replication"| S2
```

**Challenges.** Because the primary replies before the replicas have the write, a crash right after a write can lose it. The promoted replica never saw it. For a cache that's acceptable: the next read is a miss and the client reloads from the database. It's also why nobody should use this cache as the only copy of important data.

*(extra)* Watch out for **split brain**. If the network splits and the old primary is still alive on the minority side, it can keep accepting writes that are later thrown away. Redis limits the damage by having a primary stop accepting writes when it can't reach the majority for a while.

#### 2) How do we ensure our cache is scalable?

1 TB doesn't fit in one machine, and even if it did, one machine would be a bottleneck and a single point of failure. We need to split the data across many nodes. This is called **sharding**: each node owns part of the keyspace.

##### Bad solution: vertical scaling

**Approach.** Buy one huge machine with a terabyte of RAM.

**Challenges.** It's expensive, there's a hard limit on how big a machine gets, and a restart means losing (and refilling) all 1 TB at once. It's also still one point of failure.

##### Good solution: shard behind a routing proxy

**Approach.** Run many cache nodes, each holding a slice of the keys. Clients talk to a **proxy** layer. The proxy works out which node owns a key and forwards the request. Clients don't need to know anything about the cluster. Twemproxy and Envoy's Redis proxy work this way.

**Challenges.** Every request takes an extra network hop through the proxy, which adds latency. The proxy itself now has to be scaled and kept available.

##### Great solution: client-side routing with a cached map

**Approach.** Let the client work out the owner itself. The client library keeps a map from keys to nodes, computes the owner for each key, and connects straight to it. No extra hop.

This is how Redis Cluster works. Every key hashes to one of **16,384 hash slots**, and each primary owns a range of slots. Clients fetch the slot map once and cache it. If a slot has moved, because a node was added or a failover happened, the node replies with a `MOVED` error pointing to the right place, and the client refreshes its map. Nodes never forward requests for you.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>- Retrieves map of<br/>keys to nodes"]
    M1["Main<br/>(0-100)"]
    M2["Main<br/>(101-200)"]
    M3["Main<br/>(201-300)"]
    S1["Secondary<br/>(0-100)"]
    S2["Secondary<br/>(101-200)"]
    S3["Secondary<br/>(201-300)"]
    C --> M1
    C --> M2
    C --> M3
    M1 --> S1
    M2 --> S2
    M3 --> S3
```

With our numbers, that's around 40 primaries, each with a replica.

**Challenges.** Clients are a bit more complex, since they must handle the map and redirects. And because there's no router, a command that touches several keys only works if all of them live on the same node. *(extra)* Redis lets you force keys together with **hash tags**: only the part inside `{braces}` is hashed, so `{user:123}:profile` and `{user:123}:cart` always share a slot.

#### 3) How can we ensure an even distribution of keys across our nodes?

Sharding only helps if each node gets a fair share. It also has to cope with nodes coming and going without reshuffling the whole cache.

##### Bad solution: modulo hashing

**Approach.** Pick the node with `hash(key) % N`, where N is the number of nodes.

**Challenges.** It spreads keys evenly, but change N and almost every key maps to a different node. Add one node to a 40-node cluster and roughly 97% of keys move. For a cache that means a near-total miss storm right when we're trying to add capacity.

##### Good solution: consistent hashing

**Approach.** Put both nodes and keys on a ring of hash values. Each key belongs to the first node you hit going clockwise from the key's position. When a node joins, it only takes keys from its neighbour. When one leaves, only its keys move to the next node. On average just 1/N of the keys move.

**Challenges.** With only a few points on the ring, nodes end up owning ranges of very different sizes. One node might get twice the keys of another. And when a node dies, all its load lands on a single neighbour.

##### Great solution: consistent hashing with virtual nodes

**Approach.** Give each physical node many positions on the ring, say 100â€“200 **virtual nodes**. Each physical node now owns lots of small, scattered ranges, so the load evens out. When a node dies, its many little ranges are picked up by many different nodes instead of one. We can even give a bigger machine more virtual nodes so it takes more data.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    K["key<br/>- hash(key) = position on ring"]
    subgraph RING["Hash Ring"]
        A1["Node A (v1)"]
        B1["Node B (v1)"]
        C1["Node C (v1)"]
        A2["Node A (v2)"]
        B2["Node B (v2)"]
        C2["Node C (v2)"]
        A1 --> B1 --> C1 --> A2 --> B2 --> C2 --> A1
    end
    K -->|"walk clockwise to<br/>first virtual node"| B1
```

*(extra)* Redis's fixed 16,384 hash slots get to the same place a different way. Keys hash to slots with `CRC16(key) mod 16384`, and slots, not keys, are assigned to nodes. Since the slot count never changes, adding a node just means moving some whole slots to it. Either answer is fine in an interview. Just be able to explain why plain modulo over the node count is a problem.

**Challenges.** More bookkeeping: every client needs the same ring or slot map, and changes to it must reach all clients. We also still need to move data when the ring changes. For a cache it's fine to let moved keys simply miss and refill from the database.

#### 4) What happens if you have a hot key that is being read from a lot?

Even with a perfect spread of keys, traffic isn't spread evenly. Picture an online shop with 100 cache nodes. One product goes viral and gets as many reads as all the other products combined. Every one of those reads goes to the single node that owns that key. That node melts while the other 99 sit idle.

##### Bad solution: do nothing, or add more nodes

**Approach.** Hope the node can take it, or add nodes to the cluster.

**Challenges.** More nodes don't help. The hot key still lives on exactly one node.

##### Good solution: read from replicas

**Approach.** Let clients read the hot key from the primary and all of its replicas. Three copies means three times the read capacity for that key.

**Challenges.** Gains are limited to the number of replicas for that one shard. Clients have to be configured for replica reads (Redis Cluster clients read from the primary by default). Reads can be a little stale.

##### Great solution: key copies plus a small client-side cache

**Approach.** Two ideas that work well together:

1. **Copy the key.** Store the hot value under several keys, such as `product:123:1` to `product:123:10`. Each suffix hashes to a different node. Readers pick a suffix at random, so the load spreads across ten nodes. Writers update all the copies.
2. **Cache it on the client.** Each application server keeps a tiny in-memory cache of the hottest keys with a short TTL, maybe a second or two. Most reads never leave the app server.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>- Local cache for hot keys<br/>(short TTL)"]
    N1["Cache Node 1<br/>- product:123:1"]
    N2["Cache Node 2<br/>- product:123:2"]
    N3["Cache Node 3<br/>- product:123:3"]
    C -->|"get product:123:random suffix"| N1
    C --> N2
    C --> N3
```

**Challenges.** Clients need to know which keys are hot. Either decide up front or detect it at runtime (count requests per key on each node and share the list). Every write to a hot key now fans out to all its copies. The local cache can serve data that's stale by up to its TTL.

#### 5) What happens if you have a hot key that is being written to a lot?

Hot writes are harder than hot reads. Replicas don't help at all, because every write still goes to the one primary that owns the key. A classic example is a global counter, like views on a viral video, incremented on every request.

##### Bad solution: write every update to the one key

**Approach.** Every request runs `INCR views:video:42` against the same node.

**Challenges.** That node becomes the bottleneck for the whole feature.

##### Good solution: batch writes on the client

**Approach.** Each app server adds up updates in memory and sends one combined write every few hundred milliseconds. A thousand `+1`s become one `+1000`.

**Challenges.** The value in the cache lags behind by the batch window, and if an app server crashes we lose whatever it had buffered. For a view counter that's usually fine. For anything stricter, it isn't.

##### Great solution: split the key into shards

**Approach.** Spread the writes over several keys, such as `views:video:42#1` to `views:video:42#10`. Each writer picks a random sub-key, so writes land on up to ten nodes. To read the total, fetch all ten and add them up. Combine this with client batching if you need even more.

**Challenges.** Reads get more expensive, since one logical read is now ten. This only works for values you can combine, like counters or sets. It doesn't work for a plain value where the last write should win. You also need to know which keys deserve this treatment.

*(extra)* For a "last write wins" value that's written constantly, ask whether it really needs to be in a shared cache at all, or whether each writer can own its own key.

#### 6) How do we ensure our cache is performant?

The operations themselves are microseconds. What eats into our 10 ms budget is everything around them: network round trips, opening connections, and extra hops. So most of the wins are on the client side.

##### Good solution: connection pooling

**Approach.** Opening a new TCP connection for every request costs at least one extra round trip, more with TLS. Instead, each client keeps a pool of open connections to each node and reuses them.

**Challenges.** Pools need sizing. Too small and requests queue up. Too large and nodes waste memory on idle connections. With many app servers and many nodes, the total connection count can add up.

##### Great solution: pooling plus batching and smart routing

**Approach.** On top of pooling:

1. **Batch requests.** Send many commands without waiting for each reply (pipelining) or use multi-key commands like `MGET`. A page that needs 100 keys pays for one round trip instead of 100. Redis is fast enough that even firing off a request per item is survivable, but batching is far better.
2. **Route on the client.** Use the cached key-to-node map from deep dive 2, so every request goes straight to the right node with no proxy hop.
3. **Keep values small.** Large values take longer to send and block the single thread while they're copied. Compress big values, or split them up.

*(extra)* Run the cache in the same data centre (ideally the same availability zone) as the app servers. A cross-region hop alone can blow the 10 ms budget.

**Challenges.** Batching only helps when the caller has several keys to fetch at once. And it makes error handling a bit trickier, since some commands in a batch can succeed while others fail.

---

### Final Design

After applying the "Great" solutions, the whiteboard should look roughly like this:

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>- Retrieves map of keys to nodes<br/>- Consistent hashing / hash slots<br/>- Connection pool<br/>- Batching and pipelining<br/>- Local cache for hot keys"]
    subgraph CLUSTER["Cache Cluster (~40 primaries)"]
        M1["Main<br/>(0-100)<br/>- Hash Table<br/>- LRU Linked List<br/>- TTL cleanup"]
        M2["Main<br/>(101-200)<br/>- Hash Table<br/>- LRU Linked List<br/>- TTL cleanup"]
        M3["Main<br/>(201-300)<br/>- Hash Table<br/>- LRU Linked List<br/>- TTL cleanup"]
        S1["Secondary<br/>(0-100)"]
        S2["Secondary<br/>(101-200)"]
        S3["Secondary<br/>(201-300)"]
    end
    C -->|"set / get / delete"| M1
    C --> M2
    C --> M3
    C -.->|"reads for hot keys"| S1
    M1 -->|"async replication"| S1
    M2 -->|"async replication"| S2
    M3 -->|"async replication"| S3
    M1 -.-|"gossip / failure detection"| M2
    M2 -.-|"gossip / failure detection"| M3
```

| Component | What it does |
|---|---|
| Client library | Keeps the key-to-node map, routes each request straight to the owner, pools connections, batches requests, caches very hot keys locally |
| Main (primary) nodes | Each owns a range of hash slots. Holds a hash table plus an LRU list in memory, expires keys on read and in the background |
| Secondary (replica) nodes | Async copies of a primary. Take over on failure and can serve reads that tolerate slight staleness |
| Gossip between nodes | Nodes share cluster state and agree when a primary is down, then promote one of its replicas |
| Hash slots / consistent hashing | Spreads keys evenly and moves only a small share of them when nodes are added or removed |
| Hot key handling | Key copies and local caching for hot reads, split keys and batching for hot writes |

#### Failover, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant M as Main (0-100)
    participant S as Secondary (0-100)
    participant O as Other Mains
    C->>M: SET key value
    M-->>C: OK
    M->>S: replicate (async)
    Note over M: Main crashes
    O->>O: gossip says Main is unreachable
    O->>S: majority agrees, promote Secondary
    S->>S: becomes Main for slots 0-100
    C->>S: GET key (after refreshing map)
    S-->>C: value, or a miss if the last write was lost
```

---

### More Follow-up Questions *(extra)*

**How does an application actually use the cache?**
Most commonly with **cache-aside**: the app reads from the cache, and on a miss it reads the database and writes the result into the cache with a TTL. On an update, it writes to the database and deletes the cache key. Other options are write-through (write to cache and database together) and write-behind (write to the cache and flush to the database later), which is faster but can lose data.

**What's a cache stampede and how do you stop it?**
A popular key expires and thousands of requests miss at the same moment, all hitting the database together. Fixes: let only one request rebuild the value (a short lock with `SET key token NX EX 5`) while others wait or get the old value. Add a bit of random jitter to TTLs so lots of keys don't expire at once. Or refresh hot keys a little before they expire.

**What if the interviewer asks for durability after all?**
Redis has two options. **RDB** takes periodic snapshots, so a crash loses everything since the last one. **AOF** logs every write and by default flushes to disk once a second, so a crash loses up to about a second. You can flush on every write, but you give up much of the speed. If you truly need durability, AWS MemoryDB trades a bit of latency for real on-disk durability.

**Why not just use the database's own cache?**
The database's buffer pool lives on the database machines, so it doesn't take load off them. A separate cache tier scales on its own and keeps reads away from the database entirely.

**LRU vs LFU?**
LRU throws away what hasn't been used lately. LFU throws away what's used least often. LFU copes better with a one-off scan that touches lots of keys once, which would flush a pure LRU cache. Redis supports both (`allkeys-lru`, `allkeys-lfu`).

**Why is Redis single-threaded, and isn't that slow?**
Commands are simple and run in microseconds, so one core rarely limits throughput. Network I/O is usually the real cost. A single thread means no locks and no race conditions inside a node. Newer versions use extra threads for network I/O. To use more cores, run more nodes per machine.

**How do you add a node without downtime?**
Add it to the cluster, then move some slots to it one at a time. While a slot is moving, Redis answers requests for keys that have already moved with an `ASK` redirect, so clients can find them. When it's done, clients refresh their map.

**Can this cache be used as a distributed lock?**
Yes, with `SET lock:x token NX EX 30` and a check-and-delete on release. But because replication is async, a failover can lose a lock. Treat it as an efficiency tool, and put the real guarantee where the data lives (for example a conditional update in the database).

---

### What is Expected at Each Level?

**Mid-level (E4).** Mostly breadth. A clear API, a single-node design with a hash table, TTL handling and an LRU built from a hash map plus a doubly linked list. An understanding that we need replication and sharding, even if the details are thin. It's fine if the interviewer drives the deep dives.

**Senior (E5).** Move quickly through the single-node design, then go deep on scaling. Explain why modulo hashing breaks and how consistent hashing or hash slots fix it. Pick async replication and explain the trade-off against our consistency requirement. Spot hot keys on your own and offer at least one fix.

**Staff+ (E6+).** Go deep on several areas without being steered: failover and split brain, hot reads versus hot writes and why they need different fixes, client-side performance (pooling, pipelining, routing), and back-of-the-envelope numbers that show memory, not throughput, is the constraint. Bring real-world experience with Redis or Memcached in production.

---

### Common Mistakes

- Jumping to a cluster before having a working single-node design.
- Using plain `hash(key) % N`, so adding a node moves nearly every key.
- Only removing expired keys on read, so keys nobody reads again never leave memory.
- Building LRU with something that isn't O(1), such as sorting by last access time on every eviction.
- Choosing synchronous replication when the requirements say eventual consistency is fine and latency matters.
- Thinking more nodes or more replicas fix a write-hot key. They don't.
- Putting a proxy in front of every request without mentioning the extra hop.
- *(extra)* Treating the cache as the system of record. Async replication means acknowledged writes can be lost.

[Back to index](#index)

---

## 10. Design a Distributed Task (Job) Scheduler <a id="topic-task-scheduler"></a>

> Based on the [Hello Interview Job Scheduler breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/job-scheduler) and the [video walkthrough](https://youtu.be/zl8BPH74GY4). Short version: [10-task-scheduler-recap.md](10-task-scheduler-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.
>
> The written breakdown's whiteboard images sit behind the Premium wall, so the diagrams here are rebuilt from the breakdown's outline and the video's architecture. Box names follow the components the breakdown uses: Job Service, Jobs and Executions tables, Watcher, Message Queue and Workers.

**Difficulty:** Medium

---

### Understanding the Problem

**What is a job scheduler?** It's a system that runs work for us automatically, either at a specific time or on a repeating schedule. Think of things like "send the weekly report every Monday at 9 AM", nightly cleanups, or batch processing. Airflow, cron and AWS Step Functions all live in this space.

Two words get mixed up a lot, so let's pin them down first:

- **Task**: a reusable piece of work, like "send an email". It says *what* to do, not *when*.
- **Job**: one concrete use of a task. It bundles the task, the schedule and the parameters. For example, "send an email to john@example.com at 10:00 AM on Friday".

The scheduler's whole job is simple to say: take a pile of jobs and run each one at the right time.

#### Functional Requirements

**Core requirements**

1. Users should be able to schedule jobs to run **immediately**, at a **future date**, or on a **recurring schedule** (for example "every day at 10:00 AM").
2. Users should be able to **monitor the status** of their jobs.

**Below the line (out of scope)**

- Cancelling or rescheduling jobs.

*(extra)* Good clarifying questions to ask up front:

- What does a job actually run? Assume small, self-contained pieces of code that finish in seconds or minutes, not multi-hour pipelines.
- Do jobs depend on each other (job B runs after job A)? Assume no. DAGs are a nice follow-up, not the core.
- How precise does "on time" need to be? This leads straight into the latency requirement below.

#### Non-Functional Requirements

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

#### Back-of-the-envelope numbers *(extra)*

- **10k jobs per second** is about **864 million executions a day**.
- If each execution record is around 500 bytes, that's roughly **400 GB of execution history per day**. Storage grows fast, so we'll want old records to move somewhere cheaper.
- The read pattern that matters most is "which jobs are due in the next few seconds?". It's a time-range query over a huge table, and it runs constantly. That's the query we need to design the data model around.

---

### The Set Up

#### Planning the Approach

Same plan as any product-style question. Build one functional requirement at a time, get the basic flow working, then use the non-functional requirements to choose the deep dives. Here the three deep dives line up almost one-to-one with the non-functional list: the 2-second precision, the 10k-per-second scale, and at-least-once execution.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| Data flow | ~2 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

#### Core Entities

1. **Task**: the reusable unit of work, such as "send email" or "resize image". Holds the code (or a reference to it).
2. **Job**: one instance of a task. The task to run, the schedule and the parameters.
3. **Schedule**: when the job runs. Either a single point in time or a **CRON expression** for recurring jobs. A CRON expression is a short string like `0 10 * * *` that means "every day at 10:00".
4. **User**: whoever created the job. Needed so users can look up their own jobs.

#### API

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

#### Data Flow

Before drawing boxes, it helps to say the life of a job in plain words:

1. A user schedules a job and we store it.
2. When the job's time comes, the system picks it up and hands it to a worker.
3. The worker runs it and records the result.
4. If the job is recurring, we work out the next run time and schedule that one too.

---

### High-Level Design

#### 1) Users can schedule jobs immediately, at a future date, or on a recurring schedule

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

#### 2) Users can monitor the status of their jobs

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

### Potential Deep Dives

#### 1) How do we run jobs within 2 seconds of their scheduled time?

Our Watcher polls the database. To hit 2 seconds, it has to poll roughly every second. At 10k jobs per second, that's a heavy range query hammering the database nonstop, and the query itself takes time. Add the time to enqueue and for a worker to pick it up, and we blow past 2 seconds.

##### Bad solution: poll the database more often

**Approach.** Keep the current design and have the Watcher query the Executions table every second or so.

**Challenges.** The database spends most of its effort answering the same question over and over. Each query has to read thousands of rows, so it isn't instant, and any slowdown pushes jobs late. More Watchers to share the load just means more queries on the same partition.

##### Good solution: two-layer scheduling with an in-memory sorted set (Redis)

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

##### Great solution: two-layer scheduling with a delayed message queue (SQS)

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

#### 2) How do we scale to 10k jobs per second?

There are three places that can bottleneck: creating jobs, the queue, and the workers.

**Job creation.** The Job Service is stateless, so we just run more instances behind a load balancer. DynamoDB scales writes by spreading them across partitions.

*(extra)* One catch: with an hourly `time_bucket` as the partition key, every job for the same hour lands on the same partition. At 10k per second that's a hot partition. Add a small random suffix to the bucket (for example `1798000800#0` to `1798000800#15`), and have the Watcher query all the suffixes in parallel. This is called **write sharding**.

**The queue.** SQS scales on its own. If you prefer Kafka, partition the topic and add consumers, but you lose delayed delivery and have to rebuild it.

**The workers.** This is where the real compute goes.

##### Good solution: serverless functions (AWS Lambda)

**Approach.** Each message triggers a Lambda function. No servers to manage, and it scales instantly with the queue.

**Challenges.** Cold starts add latency, which hurts the 2-second target. Lambdas have a maximum run time (15 minutes). And for a steady load of 10k jobs per second, paying per invocation is expensive compared with servers that stay busy all day.

##### Great solution: containers that autoscale on queue depth

**Approach.** Run workers as long-lived containers (ECS or Kubernetes). Each one pulls messages in a loop. We watch the number of messages waiting in the queue and add containers when it grows, remove them when it shrinks.

**Challenges.** We manage more infrastructure, and scaling up takes a minute or two. Keep a little spare capacity so a sudden spike doesn't make jobs late while new containers start.

**Old data.** Execution history grows by hundreds of GB a day. *(extra)* Use DynamoDB's TTL to expire old execution rows after, say, 30 days, and stream them to cheap storage (S3) first if users need long-term history.

#### 3) How do we guarantee at-least-once execution?

A job can fail in two very different ways, and we handle them differently.

- **Visible failures.** The task throws an error, times out calling an API, or returns a bad result. The worker is still alive and knows it failed.
- **Invisible failures.** The worker crashes, the machine dies, or the network drops. Nobody tells us anything. The job just stops.

**Visible failures** are the easy part. The worker catches the error, increments `attempt` on the Execution, and puts the job back on the queue with a delay that grows each time: 1 second, then 2, 4, 8 and so on. This is **exponential backoff**, and it keeps us from hammering a broken downstream service. After a maximum number of attempts, mark it **FAILED** and stop.

**Invisible failures** need more thought.

##### Bad solution: health checks on workers

**Approach.** A monitor pings each worker. If a worker stops responding, we find the jobs it was running and requeue them.

**Challenges.** We need to know which worker had which job, which means more state to track. A worker can also be "healthy" but stuck on one job forever. And the monitor itself can fail.

##### Good solution: job leases

**Approach.** When a worker takes a job, it writes a **lease** in the database: "worker 7 owns this job until 10:05:30". It renews the lease while it works. A separate process looks for expired leases and requeues those jobs.

**Challenges.** Lots of writes just to say "still alive", plus a cleanup process to build and run. Clock differences between machines can make leases expire early or late.

##### Great solution: SQS visibility timeout with heartbeats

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

##### Making duplicate runs safe: idempotency

At-least-once means some jobs will run twice. So the last piece is making that harmless.

- **Bad:** do nothing and hope duplicates are rare. One duplicate "charge the customer" job is one too many.
- **Good:** before running, the worker checks the Execution row. If it's already **COMPLETED**, skip it. This catches most duplicates, but two workers can still both read "not completed" at the same moment.
- **Great:** design the tasks themselves to be **idempotent**, meaning running them twice has the same effect as running them once. Pass the execution ID as an idempotency key to downstream services ("send email with key exec_123"), so they can ignore repeats. Combine that with a conditional status update (`set IN_PROGRESS only if status is QUEUED`) to stop most races before they start.

*(extra)* Duplicates and missed runs are the real trade-off. Exactly-once across a network isn't possible in general, so we choose "never miss" and make "twice" safe.

#### 4) How do we scale the storage layer? *(extra)*

The video adds this as a fourth deep dive. The idea is the same as write sharding above, taken further.

- **Shard by time bucket plus a suffix** so writes and the Watcher's reads spread across many partitions.
- **Keep hot and cold data apart.** Pending and recent executions stay in the fast store. Completed history moves to cheaper storage.
- **Read replicas or the GSI** serve the status dashboard so user reads don't compete with the Watcher.

---

### Final Design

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

#### The whole flow, end to end *(extra)*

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

#### Execution lifecycle *(extra)*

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

### More Follow-up Questions *(extra)*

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

### What is Expected at Each Level?

**Mid-level (E4).** A clear API and data model, and a working high-level design where a job gets stored, picked up and run. Splitting jobs from executions is a strong signal. It's fine if the interviewer leads the deep dives, but you should be able to talk about retries and how to find due jobs efficiently.

**Senior (E5).** Move quickly through the basics, then go deep on at least two of: hitting the 2-second window, scaling to 10k jobs per second, and at-least-once execution. You should know the difference between visible and invisible failures, explain visibility timeouts or leases, and bring up idempotency without being asked.

**Staff+ (E6+).** Drive the conversation across all the deep dives. Spot problems early, like hot time-bucket partitions or the overlap between the direct enqueue and the Watcher. Weigh trade-offs from experience, such as containers versus Lambda for steady load, or SQS versus Kafka. The interviewer should mostly listen.

---

### Common Mistakes

- One Jobs table with a `next_run_time` column, and no separate record of each run.
- Keying the executions data so that "what's due now?" needs a full table scan.
- Polling the database every second and calling it done.
- Keeping the upcoming schedule only in one server's memory.
- Only handling errors the code throws, and forgetting that workers can simply die.
- Promising exactly-once execution.
- Retrying immediately in a tight loop instead of backing off.
- Trusting a `userId` sent by the client.
- *(extra)* Ignoring the hot partition when every job for the same hour shares one key.

[Back to index](#index)

---

## 11. Design Dropbox <a id="topic-dropbox"></a>

> Based on the [Hello Interview Dropbox breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/dropbox) and the [video walkthrough](https://youtu.be/_UZ1ngy-kOI). Short version: [11-dropbox-recap.md](11-dropbox-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Easy

---

### Understanding the Problem

**What is Dropbox?** Dropbox is a cloud file storage service. You put files in it, and you can get them back from any device, share them with other people, and have them stay in sync everywhere.

There's one backend and many kinds of clients: a web browser, a mobile app, and a desktop app that watches a local folder.

#### Functional Requirements

Start the interview by agreeing on what we're building. For a product like this, functional requirements are the "Users should be able to..." statements. Pick the core few and park the rest "below the line".

**Core requirements**

1. Users should be able to upload a file from any device.
2. Users should be able to download a file from any device.
3. Users should be able to share a file with other users and see the files shared with them.
4. Users' files should sync automatically across their devices.

**Below the line (out of scope)**

- Editing files inside the product.
- Previewing files without downloading them.

Designing blob storage itself (how S3 works under the hood) is a separate interview question. Here we just use it.

*(extra)* Good clarifying questions to ask up front:

- Is there a maximum file size? Yes, 50 GB. That single number drives the biggest deep dive.
- Do we need version history? No, but we shouldn't design ourselves into a corner.
- Does sharing mean "with specific people" or "public link"? Specific people, by email, like Google Drive.

#### Non-Functional Requirements

Non-functional requirements are the "The system should..." statements. They describe qualities, not features, and they drive the deep dives later.

**Core requirements**

1. The system should be **highly available**, choosing availability over consistency.
2. The system should support **files up to 50 GB**.
3. The system should be **secure and reliable**. If a file gets lost or corrupted, we should be able to recover it.
4. Upload, download and sync should be **as fast as possible** (low latency).

**Below the line (out of scope)**

- A storage quota per user.
- File versioning.
- Virus and malware scanning.

A lot of candidates get the CAP choice wrong here. You only pick consistency when a stale read would actually break something, like two people buying the last share of a stock. For Dropbox, if someone in Germany uploads a file and a colleague in the US doesn't see it for a few seconds, nothing bad happens. So we pick availability.

#### Back-of-the-envelope numbers *(extra)*

You don't need to be precise. The point is to see where the pain is.

- The source does one useful bit of math: a **50 GB file over a 100 Mbps connection takes about 4,000 seconds, a bit over an hour**. No single HTTP request should live that long. This is why chunking matters.
- Many gateways cap the request body far below that. Amazon API Gateway, for example, stops at **10 MB**. So big files physically can't go through our API layer.
- Metadata is tiny (a few hundred bytes per file) next to the file bytes. That tells us to split the system into a small **control plane** (metadata, permissions, URLs) and a huge **data plane** (the bytes themselves), and keep our servers out of the data plane.

---

### The Set Up

#### Planning the Approach

For product-style questions like this, the plan is simple. Build the design one functional requirement at a time. Once they all work, use the non-functional requirements to pick the deep dives.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

#### Core Entities

This one is short. We don't need columns yet, just enough to agree with the interviewer on the nouns.

1. **File**: the raw bytes users upload, download and share.
2. **FileMetadata**: information about a file, such as its name, size, MIME type and who uploaded it.
3. **User**: someone using the system.

##### Data model *(extra)*

If the interviewer wants columns, this is where we'll end up after the deep dives:

```text
file_metadata (fileId PK, name, size, mimeType, uploadedBy, status: uploading | uploaded,
               s3Url, fingerprint, chunks: [{ id, partNumber, etag, status }], updatedAt)
shared_files  (userId PK, fileId SK)
users         (id, email, name)
```

A few details that pay off later:

- `fileId` is a UUID, while `fingerprint` is a hash of the content. They're different things (see Deep Dive 1).
- `status` lets us tell half-finished uploads apart from real files.
- `updatedAt` is what the sync endpoint filters on.

#### API

We need roughly one endpoint per functional requirement. It's worth telling the interviewer up front: "I'll sketch simple APIs now and come back to change them." Upload and download in particular will change a lot.

**Upload a file.** The first, naive version sends the file and its metadata together.

```text
POST /files
Body: { File, FileMetadata }
```

**Download a file.**

```text
GET /files/{fileId} -> File & FileMetadata
```

**Share a file.** We pass the people we want to share with.

```text
POST /files/{fileId}/share
Body: { User[] }
```

**Get remote changes.** For sync, a device needs to ask "what changed since I last looked?"

```text
GET /files/changes?since={timestamp} -> ChangeEvent[]
```

Each `ChangeEvent` holds the `fileId`, what kind of change it was (created, updated or deleted) and the new metadata. Passing `since` means the device only gets what's new.

> **Don't trust the client.** Never take the `userId` from the request body or a custom header, since anyone can fake those. Get the user from the session token or JWT, and check that user is allowed to touch the file they're asking about.

---

### High-Level Design

We'll build this one requirement at a time.

#### 1) Users can upload a file from any device

Storing a file means answering two questions: where do the **bytes** go, and where does the **metadata** go?

**Metadata** goes in a database. The source picks **DynamoDB**, a managed NoSQL store from AWS. Our metadata has few relationships and the main query is "give me this user's files", so it fits well. PostgreSQL would be just as fine. Don't spend long on this choice.

```text
{ "id": "123", "name": "file.txt", "size": 1000, "mimeType": "text/plain", "uploadedBy": "user1" }
```

For the **bytes**, there are three options.

##### Bad solution: store files on the File Service's local disk

**Approach.** The client sends the file and metadata to `POST /files`. Our backend, the **File Service**, writes the file to its own file system and saves the metadata in the database.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UP["Uploader"]
    GW["API Gateway &<br/>Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    FS["File Service<br/>Store File in Local File<br/>System"]
    subgraph DB["File Metadata DB"]
        FM["FileMetata<br/>- fileId<br/>- name<br/>- size<br/>- mimeType<br/>- uploadedBy"]
    end
    UP --> GW
    GW --> FS
    FS --> DB
```

**Challenges.** As files pile up, we keep buying disks or adding servers and have to figure out which server holds which file. Worse, if that server dies, every file on it is gone or unreachable. Luckily this problem is already solved: blob storage.

##### Good solution: the File Service forwards files to blob storage

**Approach.** The client still uploads to our backend, but the backend now pushes the bytes into **blob storage** like Amazon S3 or Google Cloud Storage, and saves the metadata with a link to the object. Blob storage scales for us, keeps copies, and survives our servers going down. We also get bonus features like lifecycle rules and versioning, if we ever need them.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UP["Uploader"]
    GW["API Gateway &<br/>Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    FS["File Service"]
    S3[("S3<br/>- Stores the actual file")]
    subgraph DB["File Metadata DB"]
        FM["FileMetata<br/>- fileId<br/>- name<br/>- size<br/>- mimeType<br/>- uploadedBy<br/>- s3Url (link to file in s3)"]
    end
    UP --> GW
    GW --> FS
    FS -->|"1"| S3
    FS -->|"2"| DB
```

**Challenges.** Two problems. First, the file and the metadata are written in two places, so one can succeed while the other fails. We need to make sure we only keep metadata for files that really made it into storage, and the other way round. Second, every file travels twice: once into our server and once out to S3. That's wasted time and bandwidth.

##### Great solution: upload straight to blob storage with a presigned URL

**Approach.** Let the client send the bytes directly to S3. Our backend hands out a **presigned URL**: a link that carries a signature giving permission to write one specific object for a short time. The File Service creates it locally with its AWS credentials. It doesn't even need to call S3 to do that.

Upload is now three steps instead of one:

1. The client asks for an upload URL. The File Service saves the metadata with status **uploading** and returns the presigned URL.

   ```text
   POST /files/presigned-url -> PresignedUrl
   Body: { FileMetadata }
   ```

2. The client sends a `PUT` with the file as the body directly to that URL.
3. When the object is stored, **S3 Event Notifications** tell our backend, and the File Service flips the status to **uploaded**.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UP["Uploader"]
    GW["API Gateway &<br/>Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    FS["File Service<br/>- generate presignedUrl"]
    S3[("S3<br/>- Stores the actual file")]
    subgraph DB["File Metadata DB"]
        FM["FileMetata<br/>- fileId<br/>- name<br/>- size<br/>- mimeType<br/>- uploadedBy<br/>- status<br/>- s3Url (link to file in s3)"]
    end
    UP --> GW
    GW --> FS
    FS --> DB
    UP -->|"Upload file directly to<br/>S3 via pre-signed URL"| S3
    S3 -->|"s3 Notification on<br/>completed upload"| FS
```

How it works:

1. The user picks a file. The client calls `POST /files/presigned-url` with the metadata.
2. The API Gateway authenticates and rate-limits the request, then forwards it to the File Service.
3. The File Service saves the metadata with status **uploading**, signs a URL and returns it.
4. The client uploads the bytes straight to S3 using that URL. Our servers never see them.
5. S3 sends a notification when the upload finishes, and the File Service marks the file **uploaded**.

This is the general **handling large blobs** pattern: keep application servers out of the byte path, use signed URLs for permission, and (as we'll see) chunk for reliability.

#### 2) Users can download a file from any device

Same idea in reverse. Again, three options.

##### Bad solution: download through the backend

**Approach.** The File Service pulls the file from S3 and then streams it to the client. This is what most candidates suggest first.

**Challenges.** The file moves twice again, which is slow and costs bandwidth.

##### Good solution: download straight from blob storage with a presigned URL

**Approach.** The client asks for a short-lived presigned **download** URL, then fetches the file from S3 directly.

```text
GET /files/{fileId}/presigned-url -> PresignedUrl
```

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UP["Uploader"]
    DL["Downloader"]
    GW["API Gateway &<br/>Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    FS["File Service<br/>- generate presignedUrl"]
    S3[("S3<br/>- Stores the actual file")]
    subgraph DB["File Metadata DB"]
        FM["FileMetata<br/>- fileId<br/>- name<br/>- size<br/>- mimeType<br/>- uploadedBy<br/>- status<br/>- s3Url (link to file in s3)"]
    end
    UP --> GW
    DL --> GW
    GW --> FS
    FS --> DB
    UP -->|"Upload file directly to<br/>S3 via pre-signed URL"| S3
    S3 -->|"s3 Notification on<br/>completed upload"| FS
    DL -->|"Download via presigned Url<br/>directly from S3"| S3
```

**Challenges.** This is almost optimal. The catch is distance. The bucket lives in one region, so users on the other side of the world get slow downloads.

##### Great solution: serve downloads from a CDN

**Approach.** Put a **CDN** (content delivery network) like CloudFront in front of S3. A CDN is a set of servers around the world that keep copies of popular files and serve each user from the closest one. The File Service now hands out a **CDN signed URL** instead of an S3 one. On the first request the CDN fetches the file from S3 (a cache miss). After that, nearby users get it from the edge (a cache hit).

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UP["Uploader"]
    DL["Downloader"]
    GW["API Gateway &<br/>Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    FS["File Service<br/>- generate presignedUrl"]
    S3[("S3<br/>- Stores the actual file")]
    CDN["CDN<br/>- Cache frequently accessed files"]
    subgraph DB["File Metadata DB"]
        FM["FileMetata<br/>- fileId<br/>- name<br/>- size<br/>- mimeType<br/>- uploadedBy<br/>- status<br/>- s3Url (link to file in s3)"]
    end
    UP --> GW
    DL --> GW
    GW --> FS
    FS --> DB
    UP -->|"Upload file directly to<br/>S3 via pre-signed URL"| S3
    S3 -->|"s3 Notification on<br/>completed upload"| FS
    DL -->|"Download File"| CDN
    CDN --> S3
```

How it works:

1. The client calls `GET /files/{fileId}/presigned-url`.
2. The File Service checks the user can read the file, then returns a short-lived signed CDN URL.
3. The client downloads from the nearest CDN edge. If the edge doesn't have it, it pulls it from S3 once and keeps it.

**Challenges.** CDNs aren't cheap. So be choosy: set `Cache-Control` headers to decide how long files stay cached, and invalidate the cache when a file is updated or deleted. That way we pay to cache popular files, not the ones nobody opens.

#### 3) Users can share a file with other users

We'll share by email, like Google Drive, and assume users are already logged in. The interesting part is making "show me everything shared with me" fast.

##### Bad solution: a share list on the file's metadata

**Approach.** Add a `sharelist` array of user IDs to each file's metadata. On share, add the user. On download, check they're in the list.

```text
{ "id": "123", "name": "file.txt", ..., "uploadedBy": "user1", "sharelist": ["user2", "user3"] }
```

**Challenges.** "My files" is easy with an index on `uploadedBy`. But "files shared with me" means scanning every file's share list to see if I'm in it. That gets very slow.

##### Good solution: also keep a reverse mapping in a cache

**Approach.** Keep the `sharelist`, and add a reverse lookup from user to the files shared with them, such as `user1: ["fileId1", "fileId2"]`. Opening the app becomes a single key lookup.

**Challenges.** Now two copies of the same fact must agree. The easy fix is to store the reverse mapping in the same database and update both in one transaction.

##### Great solution: a separate SharedFiles table

**Approach.** Normalize it. Drop `sharelist` and create a **SharedFiles** table with one row per (user, file) pair. In DynamoDB, `userId` is the partition key and `fileId` the sort key. In SQL it's a composite primary key on both. "Files shared with me" is a simple query on `userId`, and there's only one copy of the truth to keep correct.

```text
| userId (PK) | fileId (SK) |
|-------------|-------------|
| user1       | fileId1     |
| user1       | fileId2     |
| user2       | fileId3     |
```

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UP["Uploader"]
    DL["Downloader"]
    GW["API Gateway & Load<br/>Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    FS["File Service"]
    S3[("S3<br/>- Stores the actual file")]
    CDN["CDN<br/>- Cache frequently accessed files"]
    subgraph DB["File Metadata DB"]
        FM["FileMetata<br/>- fileId<br/>- name<br/>- size<br/>- mimeType<br/>- uploadedBy<br/>- status<br/>- s3Url (link to file in s3)"]
        SF["SharedFiles<br/>- userId (PK)<br/>- fileId"]
    end
    UP --> GW
    DL --> GW
    GW --> FS
    FS --> DB
    UP -->|"Upload file directly to<br/>S3 via pre-signed URL"| S3
    S3 -->|"s3 Notification on<br/>completed upload"| FS
    DL -->|"Download File"| CDN
    CDN --> S3
```

How it works:

1. The owner calls `POST /files/{fileId}/share` with the people to share with.
2. The File Service checks the caller owns the file, looks up each user by email, and writes one SharedFiles row per user.
3. When a user opens the app, the File Service lists their own files (by `uploadedBy`) and the files shared with them (by `userId` in SharedFiles).
4. On download, the same table is our permission check before we hand out a URL.

**Challenges.** Querying through an index is a touch slower than a single key lookup. That's a fair price for not having to keep two lists in sync.

#### 4) Users' files sync automatically across devices

Each device keeps a local copy of the files, and the cloud keeps the master copy. So sync runs in two directions: **local to remote** and **remote to local**.

**Local to remote.** The remote copy is the source of truth, so local edits should get there fast. A sync agent on the device:

1. Watches the local Dropbox folder using the operating system's file events (FileSystemWatcher on Windows, FSEvents on macOS).
2. Puts any changed file on a local upload queue.
3. Uploads it with our normal upload API, along with updated metadata.
4. Resolves conflicts with **last write wins**: if two people edit the same file, the newest edit is kept.

Versioning is out of scope, but in a real system you wouldn't overwrite the only copy. You'd write the new file (or just its new chunks) and move a version pointer in the metadata.

**Remote to local.** Devices need to find out when something changed in the cloud. Two options:

1. **Polling.** Every so often the device asks "anything new since my last sync?" The server looks for files this user can see whose `updatedAt` is newer. Simple, but slow to notice changes and wasteful when nothing changed.
2. **WebSocket or SSE.** The server keeps a connection open and pushes a message when something changes. Real-time, but more moving parts.

We'll use **both**. Each device keeps **one** WebSocket (or SSE) connection, not one per file. The server pushes change events for any file the user can access, so sync feels instant. Connections drop, though, and messages get lost. So the device also polls `GET /files/changes?since=...` every few minutes as a safety net. Push gives speed and polling makes sure nothing is missed.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UP["Uploader<br/>- Watch for changes and<br/>upload to remote"]
    DL["Downloader<br/>- poll for changes in<br/>remote and sync"]
    GW["API Gateway & Load<br/>Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    FS["File Service"]
    S3[("S3<br/>- Stores the actual file")]
    CDN["CDN<br/>- Cache frequently accessed files"]
    subgraph DB["File Metadata DB"]
        FM["FileMetata<br/>- fileId<br/>- name<br/>- size<br/>- mimeType<br/>- uploadedBy<br/>- status<br/>- s3Url (link to file in s3)"]
        SF["SharedFiles<br/>- userId (PK)<br/>- fileId"]
    end
    UP --> GW
    DL --> GW
    GW -->|"getPresignedUrl()"| FS
    FS --> DB
    UP -->|"Upload file directly to<br/>S3 via pre-signed URL"| S3
    S3 -->|"s3 Notification on<br/>completed upload"| FS
    DL -->|"Download File"| CDN
    CDN --> S3
```

How it works:

1. The user saves a file on their laptop. The sync agent notices and queues it.
2. The agent uploads it through the presigned URL flow from step 1. S3 notifies the File Service, which updates the metadata and `updatedAt`.
3. The File Service pushes a change event over the WebSocket to the user's other devices (and anyone the file is shared with).
4. Each of those devices downloads the new version through the CDN.
5. If a device missed the push, its next `GET /files/changes?since=...` poll catches it.

#### Tying it all together

At this point every functional requirement works. The pieces:

- **Uploader**: any client that sends files (web, mobile, desktop). It also spots local changes and pushes them up.
- **Downloader**: any client that fetches files. It can be the same app as the uploader. It also notices remote changes and pulls them down.
- **API Gateway & Load Balancer**: routes requests, terminates SSL, rate-limits and validates requests.
- **File Service**: the control plane. Reads and writes metadata and signs URLs. It never touches file bytes.
- **File Metadata DB**: file metadata plus the SharedFiles table, which doubles as our permission check.
- **S3**: where the bytes live.
- **CDN**: caches files near users and serves downloads through signed URLs.

---

### Potential Deep Dives

Now we use the non-functional requirements to harden the design. At mid-level the interviewer may drive. At senior and staff, you should bring these up yourself.

#### 1) How do we support large files (up to 50 GB)?

This is the heart of the problem, and where most of the interview time usually goes. Start from the user's point of view. Two things matter:

1. **Progress.** The user wants to see how far along the upload is and how long is left.
2. **Resume.** If the Wi-Fi drops or they close the laptop at 49 GB, they should continue from there, not start over.

Why a single big `POST` can't work:

- **Timeouts.** At 100 Mbps a 50 GB upload takes over an hour. Servers and clients will time out long before.
- **Size limits.** Browsers, servers and gateways cap request size. Amazon API Gateway, which we use, allows only 10 MB, and you can't raise it.
- **Network drops.** One blip and the whole upload starts again.
- **No feedback.** The user stares at a spinner for an hour.

The fix is **chunking**: split the file into pieces of about **5–10 MB** and upload them one by one or several at a time. The splitting has to happen **on the client**. A common mistake is chunking on the server, but by then the whole file has already been uploaded in one go, so it doesn't help.

Progress is now easy: count finished chunks. For resume, we need to remember which chunks are done. We'll store that on the FileMetadata record:

```text
{
  "id": "123", "name": "file.txt", "size": 1000, "mimeType": "text/plain",
  "uploadedBy": "user1", "status": "uploading",
  "chunks": [
    { "id": "chunk1", "status": "uploaded" },
    { "id": "chunk2", "status": "uploading" },
    { "id": "chunk3", "status": "not-uploaded" }
  ]
}
```

On resume, the client reads this list and only sends the chunks that aren't done. The real question is: **how do we keep `chunks` accurate?**

##### Bad solution: let the client report chunk status

**Approach.** The client uploads each chunk to S3. When S3 says OK, the client tells our backend.

```text
PATCH /files/{fileId}/chunks
Body: { "chunks": [ { "id": "chunk1", "status": "uploaded" } ] }
```

**Challenges.** We're trusting the client. A buggy or malicious client could mark every chunk as uploaded without sending anything. They'd only break their own file, but we'd end up with inconsistent data that's painful to debug.

##### Great solution: trust but verify with ETags

**Approach.** S3 doesn't send event notifications for individual parts of a multipart upload, only when the whole object is finished. So we use S3's multipart API directly. Each uploaded part comes back with an **ETag** (a hash S3 returns as a receipt for that part). The client includes the ETag in its `PATCH`. That gives the user instant progress updates. Before we mark anything as truly uploaded, the backend checks with S3's **ListParts** API, which returns every uploaded part and its ETag in one call. We accept what the client says for the progress bar, but we confirm with S3 before we rely on it.

**Challenges.** A few more calls between our backend and S3, and a bit more state to manage. Worth it for a correct `chunks` list.

##### Identifying files and chunks: fingerprints

When resuming, we first need to answer: have I tried to upload this file before, and if so, which chunks made it? The file name can't answer that, since lots of files share names. We need an ID based on the **content**: a **fingerprint**, which is a hash of the bytes (for example SHA-256). Same bytes give the same fingerprint, no matter the name or who uploads it.

Keep the two IDs separate. The fingerprint identifies the **content**. The `fileId` (a UUID) identifies the **record**. Two users uploading the same file get the same fingerprint but different records. We store the fingerprint as its own field and use it for dedup and resume checks. For resume we also fingerprint **each chunk**, so we know exactly which pieces are already there.

##### Putting the upload flow together

1. The client splits the file into 5–10 MB chunks and fingerprints each chunk and the whole file.
2. It asks the backend whether this user already has a file with that fingerprint. If it exists with status **uploading**, the client fetches the chunk statuses and resumes.
3. If not, it asks to start a multipart upload. The backend calls S3 **CreateMultipartUpload** to get an `uploadId`, signs one presigned URL per part (each URL includes the `uploadId` and part number), saves the metadata as **uploading**, and returns the `uploadId` and URLs.
4. The client uploads each chunk to its URL. After each one it sends a `PATCH` with the chunk status and ETag. The backend checks with **ListParts** before marking that chunk uploaded.
5. When every chunk is uploaded, the backend calls S3 **CompleteMultipartUpload** with the part numbers and ETags. S3 stitches the parts into one object. Only after S3 confirms does the backend mark the file **uploaded**.

Throughout, the client updates the progress bar.

None of this is new. It's exactly what **S3 Multipart Upload** does, and the AWS JavaScript SDK will do the chunking for you. In practice you'd use it. In the interview, though, "I'd use multipart upload" isn't enough on its own. You should be able to explain how it works and how you'd build it yourself. Mentioning it still helps, because it shows hands-on experience.

**Do we need chunked downloads too?** Not really. After CompleteMultipartUpload, S3 holds one normal object, so download is a single signed URL. For huge files, HTTP **Range requests** let the client fetch byte ranges in parallel or pick up a broken download where it stopped. The client doesn't need to know where the original chunks started and ended.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UP["Uploader<br/>- Chunk file on<br/>client & calculate<br/>fingerprints"]
    FS["File Service<br/>- generate presignedUrl"]
    S3[("S3<br/>- Stores the actual file")]
    subgraph DB["File Metadata DB"]
        FM["FileMetata<br/>- fileId (PK)<br/>- status<br/>- s3Url (link to file in s3)<br/>- chunks: Chunk[]"]
    end
    UP --> FS
    FS --> DB
    UP -->|"Upload file chunks directly to<br/>S3 via pre-signed URL"| S3
    S3 -->|"s3 Notification on<br/>completed upload"| FS
```

#### 2) How do we make upload, download and sync as fast as possible?

We already have two speed wins. Downloads come from a **CDN** near the user. Uploads are **chunked**, which also helps speed. Bandwidth is fixed, but sending **several chunks in parallel**, and picking chunk sizes based on network conditions, uses that bandwidth fully.

**Only sync what changed.** Chunks also make sync cheaper. When a file changes, we only send the chunks whose fingerprints changed, not the whole file. This is called **delta sync**.

**Fixed-size chunks break delta sync.** Here's the catch. If chunks are cut every 5 MB, inserting one byte near the start shifts every boundary after it, so every later chunk gets a new fingerprint and we re-upload almost everything. The fix is **content-defined chunking (CDC)**. Instead of cutting at fixed offsets, we slide a **rolling hash** (such as Rabin fingerprinting) over the bytes and cut wherever the hash hits a certain pattern. Because boundaries depend on the content, a small edit only changes the chunks right around it. This is how Dropbox really does delta sync.

**Compression.** Fewer bytes means faster transfers. Because uploads go straight to S3, compression is done entirely on the client: compress before upload, store as-is, decompress after download. Our backend stays out of the byte path.

Only compress when it pays off. Images and videos are already compressed, so a PNG barely shrinks and you just waste CPU. Text compresses very well: a 5 GB text file could drop to 1 GB or less. So the client should decide per file, based on type, size and network speed.

Common algorithms:

- **Gzip**: the oldest and supported everywhere.
- **Brotli**: better ratios than Gzip, especially for text, and every modern browser supports it.
- **Zstandard (zstd)**: much faster than Gzip at similar ratios, and tunable from "fast" to "small". A strong default for client-side compression in a product like this.

One rule: **compress first, then encrypt**. Encrypted data looks random, and random data doesn't compress.

#### 3) How do we keep files secure?

Three layers:

1. **Encryption in transit.** HTTPS everywhere. Everyone says this, and that's fine.
2. **Encryption at rest.** Turn on S3 server-side encryption. S3 encrypts each object with a key stored separately, so stolen bytes are useless without the key.
3. **Access control.** The SharedFiles table is our access list. We only hand out download links to users who are on it.

**What if an allowed user posts the link publicly?** This is where signed URLs earn their keep. Download URLs are only valid for a few minutes, say **5 minutes**. Keep in mind a signed URL works like a **bearer token**: whoever holds it, while it's valid, can use it. The short expiry limits the damage but doesn't fully prevent sharing. For stricter cases, tie the URL to an IP address or require an auth cookie alongside it.

Signed URLs work with S3 and with CDNs like CloudFront:

1. **Generate.** Our server builds a signature over the path, an expiry time and any extra rules (like an IP). For CloudFront this uses our private key.
2. **Hand out.** We give the URL to the allowed user, who uses it to fetch the file from the CDN.
3. **Check.** The CDN verifies the signature with the public key we registered, checks expiry and the other rules, and either serves the file or refuses.

---

### Final Design

After applying the "Great" solutions, the whiteboard should look roughly like this:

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
    subgraph DB["File Metadata DB"]
        FM["FileMetata<br/>- fileId (PK)<br/>- name<br/>- size<br/>- mimeType<br/>- uploadedBy<br/>- status<br/>- s3Url (link to file in s3)<br/>- chunks: Chunk[]"]
        SF["SharedFiles<br/>- userId (PK)<br/>- fileId"]
    end
    UP --> GW
    DL --> GW
    GW --> FS
    FS --> DB
    UP -->|"Upload file chunks directly to<br/>S3 via pre-signed URL"| S3
    S3 -->|"s3 Notification on<br/>completed upload"| FS
    DL -->|"Download File"| CDN
    CDN --> S3
```

| Component | What it does |
|---|---|
| Uploader | Chunks files and fingerprints them on the client, watches the local folder, uploads chunks straight to S3 |
| Downloader | Listens for change pushes, polls as a backup, downloads from the CDN |
| API Gateway & Load Balancer | Routing, authentication, rate limiting, SSL termination |
| File Service | Control plane: metadata, permissions, multipart setup, signed S3 and CDN URLs. Never handles bytes |
| File Metadata DB (DynamoDB) | FileMetadata with status and chunk list, plus the SharedFiles table |
| S3 | Stores the file bytes, encrypted at rest. Notifies the File Service when an upload completes |
| CDN (CloudFront) | Serves downloads from the nearest edge through short-lived signed URLs |

#### Large file upload, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant C as Uploader
    participant FS as File Service
    participant DB as File Metadata DB
    participant S3 as S3
    C->>C: split into chunks and fingerprint each chunk and the file
    C->>FS: does a file with this fingerprint exist for me
    FS->>DB: look up by fingerprint and user
    alt found with status uploading
        FS-->>C: chunk statuses, upload only the missing ones
    else not found
        FS->>S3: CreateMultipartUpload
        S3-->>FS: uploadId
        FS->>DB: save metadata with status uploading
        FS-->>C: uploadId and one presigned URL per part
    end
    loop for each remaining chunk, several in parallel
        C->>S3: PUT chunk to its presigned URL
        S3-->>C: ETag
        C->>FS: PATCH chunk status with ETag
        FS->>S3: ListParts to verify
        FS->>DB: mark chunk uploaded
    end
    FS->>S3: CompleteMultipartUpload with part numbers and ETags
    S3-->>FS: object assembled
    FS->>DB: mark file uploaded
    FS-->>C: push change event to the user's other devices
```

---

### More Follow-up Questions *(extra)*

**Last write wins loses data. Can we do better?**
Yes. Send the version the client started from along with each upload. If the server's version has moved on, don't overwrite. Keep both and save the loser as a "conflicted copy", which is what Dropbox actually does. It needs versioning, which is why it's below the line here.

**How do we dedupe across users?**
Store chunks by their fingerprint. If a chunk with that hash already exists, skip the upload and just point the new file at it. It saves a lot of storage for common files. The downside is that "does this hash exist?" can leak whether someone else has a file, so many systems only dedupe within one account.

**What happens to uploads that never finish?**
They leave orphan parts in S3 and **uploading** rows in the database. An S3 lifecycle rule can abort incomplete multipart uploads after a few days, and a cleanup job can delete metadata stuck in **uploading** past the same deadline.

**Why `since=timestamp` and not something else?**
Clocks on different servers drift, so a timestamp can skip or repeat events. A per-user, always-increasing **cursor** (a sequence number from the metadata store or a change log) is safer. The device stores the last cursor it saw and sends it back.

**How do we notify everyone a file is shared with?**
When a file changes, look up who can see it in SharedFiles and push to each of their connected devices. For a file shared with thousands of people, put the change on a queue and fan out in the background rather than in the request.

**How do we scale the metadata database?**
Partition by `userId` (or `fileId`). DynamoDB does this for us. Most queries are "my files" or "shared with me", which both start from a user, so they stay on one partition.

**How do we support deletes in sync?**
Don't remove the row right away. Mark it deleted (a "tombstone") so the change shows up in `GET /files/changes`. Other devices delete their local copy, and a background job cleans up later.

**What about the reliability requirement?**
S3 copies every object across several availability zones. For extra safety, turn on cross-region replication and S3 versioning, so a bad overwrite or a lost region can still be recovered.

---

### What is Expected at Each Level?

**Mid-level (E4).** Mostly breadth (about 80% breadth, 20% depth). Clear API endpoints and data model, and a working high-level design for upload, download and sharing. You're not expected to know presigned URLs, direct S3 uploads or chunking right away. But when the interviewer asks "you're uploading the file twice, how do we avoid that?" or "how would you show progress and allow resuming?", you should be able to reason your way to an answer with some back and forth.

**Senior (E5).** About 60% breadth, 40% depth. Move quickly through the high-level design so there's time to go deep on **large file uploads**. Be proactive: weigh several options and land on a sensible one. Explain trade-offs clearly. Many candidates will have built file uploads before and can talk about real APIs like multipart upload.

**Staff+ (E6+).** About 40% breadth, 60% depth. Go deep on every topic above, and maybe steer toward an area you know really well. Breeze through the basics, spot problems before you're asked, and discuss trade-offs with the interviewer as a peer. The interviewer should only need to focus the conversation, not steer it.

---

### Common Mistakes

- Taking the `userId` from the request body or headers instead of the auth token.
- Choosing consistency over availability for a file store.
- Storing files on the application server's disk.
- Sending file bytes through the backend on upload or download.
- Trying to upload 50 GB in one request.
- Chunking on the server instead of the client.
- Trusting the client's word that chunks are uploaded, without checking with S3.
- Identifying files by name instead of a content fingerprint.
- *(extra)* Using fixed-size chunks and then promising efficient delta sync.
- Compressing after encrypting, or compressing images and videos that won't shrink.
- Relying only on WebSockets for sync, with no polling fallback.
- Treating signed URLs as private. They're bearer tokens, so keep them short-lived.

---

### Real-World Trivia *(extra)*

Nice to drop in at senior or staff level. Don't build your answer around it.

- Dropbox originally stored file blocks in S3, then moved most of them into its own storage system, **Magic Pocket**, around 2016.
- Dropbox's desktop sync engine was rewritten in Rust as **Nucleus**, released around 2020.
- Dropbox splits files into blocks of up to **4 MB** and identifies each one by its SHA-256 hash.

[Back to index](#index)

---

## 12. Design a Distributed Logging System <a id="topic-logger-system"></a>

> Based on the [Interview With Bunny breakdown (System Design 16)](https://www.interviewwithbunny.com/systemdesign/16) and the [video walkthrough](https://www.youtube.com/watch?v=cqs5t7zqzCk). Short version: [12-logger-system-recap.md](12-logger-system-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.
>
> The source walks through the design as numbered build steps. Framing each deep dive as a bad, good and great option is our own way of presenting it, but the "great" answers are the source's.

**Difficulty:** Hard *(our estimate)*

---

### Understanding the Problem

**What is a distributed logging system?** It's one place where every server, container and service in a company sends its logs. Engineers then search those logs, watch them live and get alerted when something looks wrong. Think Splunk, OpenObserve, the ELK stack, Datadog or Grafana Loki.

Logs reach us in three ways, and one group of people reads them:

- **Agents** such as FluentBit, an OpenTelemetry (OTEL) collector or our own custom agent. They run next to an app, read its log files or stdout and forward them.
- **Microservices** that call our ingestion API directly.
- **File uploads and batches** from offline or legacy systems that can't stream.
- **Users** (engineers, on-call, support) who open a dashboard to search and watch logs.

#### Functional Requirements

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

#### Non-Functional Requirements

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

#### Back-of-the-envelope numbers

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

### The Set Up

#### Planning the Approach

We'll build the design one functional requirement at a time, starting with getting logs in and ending with getting them out. Then we'll use the non-functional requirements (throughput, latency, durability, cost) to choose the deep dives.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10â€“15 min |
| Deep dives | ~10â€“15 min |

#### Core Entities

1. **LogEvent**: one log line. Timestamp, message, severity level and metadata such as service name, host and `trace_id`.
2. **IngestionJob**: tracks a batch or file upload so the sender can ask "is it done yet?".
3. **Source / Agent**: something that produces logs, like a server, an app or a container. Each one has a unique ID.
4. **Client / User**: a team or organisation. It owns a namespace of logs and controls who can see them.
5. **AlertRule**: a pattern or threshold that should notify someone, like "more than 100 ERRORs in 5 minutes".
6. **SearchQuery**: what a user asks for: text, filters, a time range and a page.

##### Data model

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

#### API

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

### High-Level Design

We'll build this up one requirement at a time.

#### 1) Clients can send logs from many sources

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

#### 2) Ingestion supports real-time streaming and batch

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

#### 3) Logs are validated, parsed and normalised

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

#### 4) Users can search logs in near real time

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

### Potential Deep Dives

#### 1) How do we absorb traffic spikes without losing logs?

During an incident, services log far more than usual, often 10 times the normal rate. That's exactly when engineers need the logs most, so this is the worst possible moment to drop them.

##### Bad solution: write straight to the database (or the search index)

**Approach.** What we have now. The ingestion service writes each batch directly to the Log DB, or even straight into Elasticsearch, and only replies once the write is done.

**Challenges.** Ingestion is now only as fast and as available as the slowest store behind it. If the database slows down or Elasticsearch is busy merging indexes, ingestion slows down too, and requests start timing out. Logs get dropped. The source is blunt about this: never write logs directly to Elasticsearch on ingestion, and never make the sender wait for indexing.

##### Good solution: batch in the ingestion service's memory

**Approach.** The ingestion service accepts logs, holds them in memory, and flushes a large batch to the database every second or so. The sender gets a fast reply.

**Challenges.** If the service crashes, everything in memory is gone, even though we told the sender we had it. A long slowdown in the database still fills up memory. And we can only feed one destination, but we'll want the same stream to go to the database, the search index and the alerting system.

##### Great solution: put Kafka in front of everything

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

#### 2) How do we validate, enrich and de-duplicate the stream?

Now logs sit in Kafka, raw. Someone has to turn them into clean, enriched, de-duplicated events and send them to storage. We also moved the heavy work out of the request path, so it needs a new home.

Duplicates are normal here. Agents retry when they don't hear back, so the same batch can arrive twice. Logs also arrive out of order, because some agents buffer for a while before sending.

##### Bad solution: keep the heavy work in the ingestion services

**Approach.** Parse, enrich and de-duplicate inside the ingestion services, before publishing to Kafka.

**Challenges.** It makes the request path slow again. De-duplicating needs to remember what we've seen recently across all servers, which a stateless web service can't do well.

##### Good solution: plain Kafka consumers

**Approach.** Write a worker service that joins a Kafka consumer group, reads `raw_logs`, cleans each log and writes it out.

**Challenges.** Fine for simple, one-log-at-a-time work. But de-duplication and "count errors in the last 5 minutes" need **state** and **time windows**. With plain consumers we'd build that ourselves, including saving state safely so a crash doesn't lose it, and deciding what to do with late logs. The source makes this point directly: don't just say "Kafka consumer".

##### Great solution: Apache Flink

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

#### 3) How should we store logs so writes stay cheap and reads stay targeted?

The Log DB takes up to a million writes per second, almost never updates anything, and is read by time range. That's a time-series workload.

##### Bad solution: one big relational table

**Approach.** Put every log in a PostgreSQL table with indexes on time, service and level.

**Challenges.** A single relational database can't take this write rate. Every index adds work to every insert. Deleting old logs means huge, slow `DELETE`s. Sharding it yourself is painful.

##### Good solution: Cassandra with one table, partitioned by service

**Approach.** Use **Cassandra**, a database built for heavy writes. It spreads data across many nodes by a **partition key** and keeps rows sorted inside each partition by a **clustering key**. Partition by `service_name`.

**Challenges.** A busy service's partition grows forever and lands on just a few nodes. It also only answers "logs for service X". Looking up all logs for one request across services means scanning everything.

##### Great solution: Cassandra with one table per query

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

#### 4) How do we make search fast?

Users type things like `error AND service:payment` with a regex and a time range, and expect results in under 200 ms. Cassandra can fetch "service X, day D", but it can't search inside messages.

##### Bad solution: scan the Log DB

**Approach.** Fetch the right partitions from Cassandra and filter messages in the Search Svc.

**Challenges.** For anything beyond one service and one day, it means reading gigabytes per query. Too slow, and it hurts ingestion running on the same cluster.

##### Good solution: index everything in Elasticsearch, forever

**Approach.** Flink also sends every log to **Elasticsearch**, a search engine built on an **inverted index**: a map from each word to the list of documents that contain it, like the index at the back of a book. Search goes there.

**Challenges.** Search is fast, but indexes grow without limit. Queries slow down, disks fill up and the bill keeps climbing. Most searches are about the last few days anyway.

##### Great solution: Elasticsearch for the last 14 days, routed by time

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

#### 5) How do we keep years of logs without going broke?

Most searches look at the last few days. But compliance and the occasional "what happened last quarter?" mean we can't just throw old logs away.

##### Bad solution: keep everything on fast storage

**Approach.** Leave all logs in Elasticsearch and Cassandra on SSDs.

**Challenges.** Cost grows every single day. The source's example: 1 TB a day costs about $3,000 a month if it's all kept hot.

##### Good solution: delete after a fixed number of days

**Approach.** Set a TTL and drop logs after, say, 30 days.

**Challenges.** Cheap, but some teams legally need logs for a year or more. Historical analysis becomes impossible.

##### Great solution: hot, warm and cold tiers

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

#### 6) How do we support live tail?

During an incident, engineers want to watch logs for one service scroll by as they happen, like `tail -f` on a single server, but across the whole fleet.

##### Bad solution: the dashboard polls search every second

**Approach.** The browser calls `POST /logs/search` for "the last few seconds" in a loop.

**Challenges.** Hundreds of engineers doing this during an incident put heavy load on Elasticsearch right when it's busiest. Each poll only sees logs that have already been indexed, so it lags behind.

##### Good solution: push from the Search Svc, but still poll the index

**Approach.** The browser opens a **Server-Sent Events (SSE)** connection, a one-way stream from server to browser over plain HTTP. The Search Svc polls Elasticsearch and pushes new results.

**Challenges.** Better for the browser, but the index is still polled, and we still wait for indexing.

##### Great solution: WebSocket fed straight from Kafka

**Approach.**

1. The user opens a WebSocket to `WS /logs/tail/ws` with filters, for example `service=payment, level=ERROR`.
2. The Search Svc creates a Kafka consumer for that connection, in its own consumer group, so it gets its own copy of the stream.
3. It drops messages that don't match the filters and sends the rest over the WebSocket. End-to-end lag is under 1 second.
4. **Back-pressure.** If the browser is slow, the server keeps only the last 100 messages and drops the oldest.
5. **Heartbeat.** Ping and pong every 30 seconds to spot dead connections.
6. **Reconnect.** The browser remembers the timestamp of the last log it got and reconnects with `since=<timestamp>`.

Kafka can handle 10K+ consumer groups, and each connection is independent, so this scales by adding Search Svc instances. SSE also works if you only need one-way streaming. It's simpler but can't take messages back from the browser.

**Challenges.** Thousands of open tails means thousands of consumers reading the same topic. *(extra)* The source has tails read from `alert_topic`. Reading from a dedicated topic of processed logs, written by Flink, would let tails see every clean log, not just those that matched an alert rule.

#### 7) How do we alert without flooding the on-call engineer?

##### Bad solution: alert on every matching log

**Approach.** Every ERROR log sends a notification.

**Challenges.** When the payment service throws 1,000 errors in a minute, someone gets 1,000 pages. People start ignoring alerts, and that's worse than having none.

##### Good solution: run saved searches on a schedule *(extra)*

**Approach.** The Alert Svc runs each rule as an Elasticsearch query every minute and fires if the count is over a threshold.

**Challenges.** Thousands of rules mean thousands of queries hammering the search cluster, and alerts are only as fresh as the last indexing run.

##### Great solution: stream-based alerts with suppression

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

#### 8) How do we deal with noisy clients and log storms at the source?

Most candidates draw a box called "agent" and move on. But the agent decides how much data we receive in the first place.

##### Bad solution: send every log line as its own request

**Approach.** The agent makes one HTTP call per log line and gives up if it fails.

**Challenges.** Millions of tiny requests, each with its own TLS and auth overhead. A short network blip loses logs for good.

##### Good solution: batch on the agent

**Approach.** The agent groups logs and sends them in one request: **100 logs or 10 seconds, whichever comes first**. The source says this cuts API calls by about 100 times.

**Challenges.** Batching alone doesn't help when the network or our backend is down, and it doesn't stop a buggy service from flooding us.

##### Great solution: a smart agent plus limits on the server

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

### Final Design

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

#### The whole flow, end to end *(extra)*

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

### More Follow-up Questions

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

### What is Expected at Each Level? *(extra)*

**Mid-level (E4).** A clear API and data model and a working pipeline: ingestion, a queue, storage, search. You should know why there's a buffer between ingestion and storage, and that full-text search needs a search engine, not a normal database. It's fine if the interviewer drives the deep dives.

**Senior (E5).** Move quickly through the high-level design, then go deep on at least two of: Kafka durability settings, stream processing (de-duplication, late data, DLQ), Cassandra key design, Elasticsearch index lifecycle, and tiered storage. Explain trade-offs clearly, like why eventual consistency is fine and what the de-duplication window costs.

**Staff+ (E6+).** Go deep on three or more areas and raise problems before you're asked: hot partitions from big tenants, cost per GB across tiers, alert fatigue, graceful degradation when Elasticsearch is down, schema evolution, and the client side (batching, sampling, disk buffers). The interviewer should only need to steer the topic, not the answers.

---

### Common Mistakes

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

### Real-World Trivia *(extra)*

Nice to drop in at senior or staff level. Don't build your answer around it.

- **ELK** stands for Elasticsearch, Logstash and Kibana. Logstash is the processing step, the job Flink does in our design.
- **Splunk's Universal Forwarder** is the classic example of a log agent. FluentBit and the OpenTelemetry Collector are the common open-source choices today.
- **Grafana Loki** was built on the idea of "index labels, not log text" to make logging much cheaper.

[Back to index](#index)

---

## 13. Design BookMyShow (Movie Ticket Booking) <a id="topic-bookmyshow"></a>

> Based on the [Hello Interview Ticketmaster breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/ticketmaster) and the [video walkthrough](https://youtu.be/fhdPyoO6aXI). Short version: [13-bookmyshow-recap.md](13-bookmyshow-recap.md).
>
> The original breakdown is about concerts and sports on Ticketmaster. Here we tell the same story for movies: **events become shows**, **venues become theatres (with screens)**, and **performers become movies**. The design itself is the same.
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Medium

---

### Understanding the Problem

**What is BookMyShow?** BookMyShow is an online platform where people find movies playing near them, pick a show (a movie at a theatre, on a screen, at a time), choose seats on a seat map and pay for tickets.

There's one main app, the **Client** (web or mobile). On the other side sit the theatres and the movie data, which we treat as already loaded.

#### Functional Requirements

Start the interview by agreeing on what we're building. For a user-facing product like this, functional requirements are the "Users should be able to..." statements. Pick the top three and clearly park everything else "below the line".

**Core requirements**

1. Users should be able to view shows (movie, theatre, time and a seat map).
2. Users should be able to search for shows.
3. Users should be able to book tickets to shows.

**Below the line (out of scope)**

- Users viewing the shows they've already booked.
- Admin flows: theatres or distributors adding and editing shows.
- Dynamic pricing for popular shows.

Listing a few out-of-scope features shows product sense and gives the interviewer a chance to move something above the line. If nothing comes to mind quickly, don't dwell on it.

*(extra)* Good clarifying questions to ask up front:

- One city or the whole country? Assume many cities. That later makes city a natural search filter and shard key.
- Can a user book several seats in one go? Yes, usually up to around 10.
- Are food and beverage add-ons, offers and refunds in scope? No.

#### Non-Functional Requirements

Non-functional requirements are the "The system should..." statements. They describe qualities, not features, and they're what drive the deep dives later.

**Core requirements**

1. The system should prioritize **availability for searching and viewing shows**, but **consistency for booking** (no double booking of a seat).
2. The system should be **scalable** and handle **popular shows**. Think 10 million users all trying to get into the first-day-first-show of one blockbuster.
3. The system should have **low-latency search** (under 500 ms).
4. The system is **read heavy** (around 100 reads for every write), so it must support high read throughput.

**Below the line (out of scope)**

- Protecting user data and following GDPR.
- Fault tolerance.
- Secure payment transactions.
- Good testing and easy deployment (CI/CD).
- Regular backups.

One idea is worth saying out loud early: this system has **two personalities**. Browsing and searching should never go down, and seeing slightly old data there is fine. Booking, on the other hand, must be correct. Two people must never pay for seat F12 at the 9 pm show.

#### Back-of-the-envelope numbers *(extra)*

You don't need to be precise. The point is to find the bottleneck.

- A screen has roughly **200 to 400 seats**. Even with **50,000 shows a day** across the country, that's only about **10–20 million ticket rows a day**. Storage is not the problem.
- Normal booking traffic is small: a few million tickets a day is **tens to a few hundred bookings per second**.
- The real problem is the **spike**. When bookings open for a huge release, millions of people hit the **same show pages** and fight over the **same few hundred seats** within minutes.

So we really have two problems: a huge, very repetitive read load (show pages and search), and a small but very contested write path (booking seats). We'll handle them separately.

---

### The Set Up

#### Planning the Approach

For product-style questions like this, the plan is simple. Build the design one functional requirement at a time. Once all of them work, use the non-functional requirements to pick the deep dives. Don't optimise before the basic flow works.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

#### Core Entities

We don't need every column yet. A short list is enough to keep us and the interviewer on the same page.

1. **Show**: one screening of a movie. Date, time, which theatre and screen, which movie, and a few display details. It's the central record everything else hangs off.
2. **User**: the person browsing and booking.
3. **Movie**: what's being shown. Title, description, language, cast, runtime, poster. (This takes the place of "Performer" in the Ticketmaster version.)
4. **Theatre**: the physical place. Address, city and its screens. Each screen has a **seat map** that describes rows, seat numbers, seat categories and where to draw them.
5. **Ticket**: one seat for one show. Show ID, seat (row and number), price and status (available or booked). When a show is created, we create one ticket for every seat on that screen's seat map. The client combines the seat map with ticket statuses to draw the seat picker.
6. **Booking**: one purchase. The user, the list of tickets, the total price and a status (in-progress or confirmed).

You could fold booking details into the Ticket itself. A separate Booking is handy because people usually buy several seats together, and we want one order with one total and one payment status.

##### Data model *(extra)*

If the interviewer wants columns, this is a reasonable starting point:

```text
movies    (id, title, description, language, duration_min, rating, poster_url)
theatres  (id, name, city, address, lat, lng)
screens   (id, theatre_id, name, seat_map JSON)
shows     (id, movie_id, theatre_id, screen_id, starts_at, base_price)
tickets   (id, show_id, seat_label, category, price,
           status: AVAILABLE | BOOKED, booking_id NULL, version)
bookings  (id, user_id, show_id, total_price,
           status: IN_PROGRESS | CONFIRMED | CANCELLED, created_at)
```

A few details that pay off later:

- `(show_id, seat_label)` is unique on tickets, so a seat can't exist twice for the same show.
- `version` on tickets supports **optimistic concurrency control** (OCC): an update only succeeds if the row hasn't changed since we read it.
- Temporary seat holds do **not** live in this table. They live in Redis (see Deep Dive 1).

#### API

**View a show.** A simple GET that takes a show ID and returns everything needed to render the page, including the tickets so the client can colour the seat map.

```text
GET /shows/:showId -> Show & Theatre & Movie & Ticket[]
```

We don't need to list every field. The interviewer can read between the lines of the entities. Ask if they want more detail, but don't burn time on it.

**Search for shows.** One GET with the search filters, returning a page of matching shows.

```text
GET /shows/search?keyword={keyword}&start={start_date}&end={end_date}&pageSize={page_size}&page={page_number} -> Show[]
```

**Book tickets.** To start, one POST that takes the chosen tickets and payment details and returns a booking ID.

```text
POST /bookings/:showId -> bookingId
Body: { ticketIds: string[], paymentDetails }
```

It's fine to start simple and say so: "This is a starting API. We'll probably split booking into two calls once we get into the design." Later we'll replace it with one call to **reserve** seats and one to **confirm** the purchase.

```text
POST /bookings          -> bookingId      Body: { showId, ticketIds }
POST /bookings/:id/pay  -> Booking        Body: { paymentToken }
```

> **Don't trust the client.** The user comes from the session or JWT, never from the request body. Prices are looked up on the server from the tickets, not sent by the app. *(extra)* The whiteboard labels below write `reserve(ticketId, userId)`. That `userId` comes from the auth token, not from the client.

---

### High-Level Design

We'll build this up one requirement at a time.

#### 1) Users can view shows

When a user opens `/show/:showId`, they should see the movie, the theatre, the time, and most importantly a seat map showing which seats are still free.

We start with the basic pieces for talking to our backend, and one service that reads show data.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    SS["Show Service"]
    subgraph DB["Database"]
        SHOW["Show<br/>- id<br/>- theatreId<br/>- movieId<br/>- tickets[]<br/>- name<br/>- description<br/>- ...."]
        THEATRE["Theatre<br/>- id<br/>- location<br/>- seatMap<br/>- ..."]
        MOVIE["Movie<br/>- id<br/>..."]
    end
    C --> GW
    GW -->|"view(showId)"| SS
    SS --> DB
```

The components we need:

1. **Client**: the website or mobile app. Every request goes to the backend through the API Gateway.
2. **API Gateway**: the single front door. It routes requests to the right service and handles cross-cutting things like authentication, rate limiting and logging.
3. **Show Service**: our first service. It reads show, theatre and movie data and returns it to the client.
4. **Database**: holds tables for shows, theatres and movies.

How it works:

1. The client sends `GET /shows/:showId`.
2. The API Gateway forwards it to the Show Service.
3. The Show Service reads the show, theatre and movie from the database and returns them.

#### 2) Users can search for shows

Viewing works, but how does anyone find a show in the first place? Users expect to search by any mix of keyword, movie, location, date or type (language, format).

We'll start with the simplest thing that works: a service that takes the filters and queries the database directly. It has problems, which we'll fix in the deep dives.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    SS["Show Service"]
    SEARCH["Search"]
    subgraph DB["Database"]
        SHOW["Show<br/>- id<br/>- theatreId<br/>- movieId<br/>- tickets[]<br/>- name<br/>- description<br/>- ...."]
        THEATRE["Theatre<br/>- id<br/>- location<br/>- seatMap<br/>- ..."]
        MOVIE["Movie<br/>- id<br/>..."]
    end
    C --> GW
    GW -->|"view(showId)"| SS
    GW -->|"GET /search?term={term}&location={location}<br/>&type={type}&date={date} -> Show[] (partial)"| SEARCH
    SS --> DB
    SEARCH -->|"Query show table directly<br/>for search"| DB
```

How it works:

1. The client sends a GET with the search filters.
2. A load balancer sends it to the least busy API Gateway instance.
3. The API Gateway checks authentication and rate limits, then forwards it to the Search Service.
4. The Search Service queries the shows table with those filters and returns the matches.

#### 3) Users can book tickets to shows

The big thing to avoid is two people paying for the same seat. That would be an awkward conversation in a dark cinema hall. So we need a database with **transactions**, so only one booking for a seat can win.

Anything with ACID guarantees works, from MySQL to DynamoDB. We'll go with **PostgreSQL**. We also need the right isolation level plus either row-level locking or **optimistic concurrency control** (OCC: read a version number, and only write if it hasn't changed) to fully prevent double bookings. More on this in the deep dives.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    SS["Show Service"]
    SEARCH["Search"]
    BS["Booking"]
    STRIPE["Stripe"]
    subgraph DB["Database<br/>(PostgreSQL)"]
        SHOW["Show<br/>- id<br/>- theatreId<br/>- movieId<br/>- tickets[]<br/>- name<br/>- description<br/>- ...."]
        THEATRE["Theatre<br/>- id<br/>- location<br/>- seatMap<br/>- ..."]
        MOVIE["Movie<br/>- id<br/>..."]
        TICKET["Ticket<br/>- id<br/>- showId<br/>- seat<br/>- price<br/>- status: available, booked<br/>- userId"]
        BOOKING["Booking<br/>- id<br/>- userId<br/>- tickets"]
    end
    C --> GW
    GW -->|"view(showId)"| SS
    GW -->|"GET /search?term={term}&location={location}<br/>&type={type}&date={date} -> Show[] (partial)"| SEARCH
    GW -->|"book(ticketId, userId)"| BS
    SS --> DB
    SEARCH -->|"Query show table directly<br/>for search"| DB
    BS -->|"Transaction"| DB
    BS --> STRIPE
```

What we added:

1. **Two new tables.** **Bookings** stores the user, the tickets, the total and the status. **Tickets** stores the show, the seat, the price and the status, plus a `bookingId` linking it to its booking.
2. **Booking Service**: owns the booking flow. It reads and writes tickets and bookings, and talks to the payment provider. Once payment succeeds, it marks the tickets as sold.
3. **Payment Processor (Stripe)**: an outside service that handles the actual payment and tells us whether it worked.

How it works:

1. The user goes to a booking page, enters payment details and confirms.
2. The client sends `POST /bookings` with the chosen ticket IDs.
3. The Booking Service starts a transaction. It checks the tickets are still available, marks them booked and creates a booking row.
4. If the transaction succeeds, we return success. If someone else got the seat first, the transaction fails and we tell the user.

This also means that when a show is created, we create one ticket per seat on that screen. Each one stays available until it's booked.

You'll notice several services share one database. "One database per service" gets repeated a lot, but it isn't a law. Here the data is tightly connected (bookings need tickets, tickets need shows), booking needs ACID transactions across them, and splitting the database would add work for no real benefit. In the interview, weigh the trade-off and make a call rather than repeating a rule.

There's an obvious problem with this design. A user can pick seats, spend a few minutes typing in card details, and only then find out someone else got the seats. That's a terrible experience, and it's the first thing we'll fix.

---

### Potential Deep Dives

Now we use the non-functional requirements to harden the design. How much you lead here depends on level. At mid-level the interviewer may drive. At senior and staff, you should spot these problems yourself.

#### 1) How do we improve the booking experience by reserving seats?

Nobody wants to fill in a payment form for five minutes and then learn their seats are gone. Most booking sites (movies, flights, hotels) solve this with a countdown timer: once you pick seats, they're **held for you** for a few minutes while you pay.

So we need three things:

- While a user is checking out, their seats are locked to them.
- If they give up, the seats are released for everyone else.
- If they pay, the seats become sold and the booking is confirmed.

##### Bad solution: long-running database locks

**Approach.** Lock the ticket row in the database for the whole checkout, using `SELECT ... FOR UPDATE` inside a transaction that stays open while the user pays. Anyone else trying to lock that row waits until the first transaction commits or rolls back. If the user pays, we commit and the seat becomes booked. If they wander off, we rely on session timeouts to roll back.

**Challenges.** Database locks are meant to last milliseconds, not minutes. Holding transactions open while a human types a card number eats database connections, increases lock contention and invites deadlocks. PostgreSQL has a `lock_timeout`, but that just shows waiting users an error instead of queueing them nicely. And if the app crashes or the network drops mid-checkout, it's unclear when the lock goes away. This doesn't hold up under load.

##### Good solution: status and expiry time, cleaned up by a cron job

**Approach.** Add a status and an expiry time to each ticket. A ticket is now **available**, **reserved** or **booked**. When a user picks a seat, we flip it from available to reserved and record the time.

- If they pay, it becomes booked.
- If they don't, a **cron job** (a task that runs on a schedule) periodically finds reserved tickets whose hold has expired and sets them back to available.

**Challenges.** The cron job runs every so often, so expired holds linger until the next run. For a blockbuster that's sold out in minutes, seats sitting "reserved" for no reason is lost revenue. And if the cron job fails or lags, seats can look unavailable for a long time.

##### Great solution: implicit status with an expiry, checked in short transactions

**Approach.** Notice that a seat is free if it's **available**, **or** if it's **reserved but the hold has expired**. We don't need a job to flip it back. We just check both conditions when someone tries to reserve. Each reservation is a short transaction:

1. Begin a transaction.
2. Check the ticket is available, or reserved with an expiry in the past.
3. Set it to reserved, with an expiry of now plus 10 minutes.
4. Commit.

```sql
UPDATE tickets
   SET status = 'RESERVED', reserved_by = :userId, expires_at = now() + interval '10 minutes'
 WHERE id = :ticketId
   AND (status = 'AVAILABLE' OR (status = 'RESERVED' AND expires_at < now()));
-- 0 rows updated = someone else holds or bought the seat
```

Only one user can ever win a seat, and expired holds are claimable right away.

**Challenges.** Reads get a bit slower because every "is it free?" check looks at two fields. A compound index or a materialized view helps. The table is also a bit confusing for anyone else reading it, since some "reserved" rows are really free. A periodic sweep can tidy them up, and this time a slow sweep doesn't change how the system behaves.

##### Great solution: a distributed lock with a TTL (Redis)

**Approach.** Use **Redis** as a distributed lock. A TTL (time to live) is an expiry on a key: Redis deletes it on its own when time runs out.

Why add Redis if PostgreSQL is already consistent? Because what we want is a **temporary** hold that disappears on its own. PostgreSQL has no row-level TTL, so we'd be back to cron jobs. Redis has expiry built in, and since it's in memory, taking and releasing locks is very fast even with huge concurrency.

1. When a user picks a seat, set a Redis key for that ticket with a 10-minute TTL. The key is the ticket ID, the value is the user ID.
2. If they pay, mark the ticket booked in the database and delete the key.
3. If they don't, the key simply expires and the seat is free again. Nothing else to do.

```text
# only one client can win this, the command is atomic
SET lock:ticket:9001 user:42 NX EX 600
```

The ticket table is back to just two states, **available** and **booked**. Holds live entirely in Redis, and because the value is the user ID, we can check at payment time that the person paying is the one holding the seat.

Most people book several seats at once. Take the locks one by one, and if any fails, release the ones you already took. If all the seats for one show live on the same Redis node, a small **Lua script** can take them all atomically.

**Challenges.**

- **The seat map needs to know about holds.** Holds now live in Redis, so the Show Service must show those seats as taken. A plain Redis set of locked seats is a trap: set members don't expire when the lock keys do, so every abandoned checkout leaves a ghost seat that looks taken forever. Use a **sorted set** scored by the hold's expiry time instead, and only count entries whose score is still in the future. Expired holds drop off the map by themselves, and you can trim old ones with `ZREMRANGEBYSCORE` whenever you touch the set. Another option is to also write a "reserved" status to the database and clean it up with a sweep, with Redis as the source of truth for expiry.

```text
ZADD show:{showId}:reserved <expiresAt> ticket:9001
ZRANGE show:{showId}:reserved <now> +inf BYSCORE        # seats held right now
ZREMRANGEBYSCORE show:{showId}:reserved -inf <now>      # lazy cleanup
```

- **Redis going down.** For a while the experience gets worse, but we still never double book, because the database uses OCC or row locks on the final write. The worst case is a user who fills in payment details and then loses the seat to someone faster. That's annoying, but better than every seat looking unavailable, which is what happens when the cron job in the good solution breaks.
- **The hold expiring during payment.** User A's hold ends at minute 10, but their payment finishes at minute 11. User B might have grabbed the seat in between. The final database write will fail for one of them, and we automatically refund that payment through Stripe. Make the TTL generous, and better still, extend the hold when payment starts.

We'll go with the distributed lock. Here's the updated design:

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    SS["Show Service"]
    SEARCH["Search Service"]
    BS["Booking Service"]
    STRIPE["Stripe"]
    LOCK[("Ticket Lock<br/>(Redis)<br/>{ticketId: userId} TTL 10 min")]
    subgraph DB["Database<br/>(PostgreSQL)"]
        SHOW["Show"]
        THEATRE["Theatre"]
        MOVIE["Movie"]
        TICKET["Ticket<br/>- id<br/>- showId<br/>- seat<br/>- price<br/>- status: available, booked<br/>- userId"]
        BOOKING["Booking<br/>- id<br/>- userId<br/>- tickets"]
    end
    C --> GW
    GW -->|"view(showId)"| SS
    GW -->|"GET /search?term={term}&location={location}<br/>&type={type}&date={date} -> Show[] (partial)"| SEARCH
    GW -->|"reserve(ticketId, userId)<br/>confirm(ticketId, userId, paymentDetails)"| BS
    SS --> DB
    SEARCH -->|"Query show table directly<br/>for search"| DB
    BS --> DB
    BS --> LOCK
    BS --> STRIPE
```

How booking works now:

1. The user taps a seat on the seat map. The client sends `POST /bookings` with that ticket's ID.
2. The API Gateway forwards it to the Booking Service.
3. The Booking Service locks the ticket in Redis with a 10-minute TTL. That's how long we hold the seat.
4. It also writes a booking row with status **in-progress**.
5. It returns the booking ID and the client moves to the payment page. If the user stops here, the lock expires after 10 minutes and the seat is free again.
6. The user enters card details. The client uses **Stripe.js** to turn the card into a token, so our servers never see the raw card number (that's the standard way to stay PCI compliant). The client sends the token and booking ID to us, we create a Stripe **PaymentIntent**, and Stripe later calls our **webhook** to say the payment worked.
7. The webhook reads the booking ID from the Stripe metadata and runs one transaction: tickets become **sold** and the booking becomes **confirmed**. Stripe can retry webhooks, so this handler must be **idempotent** (running it twice changes nothing). We use the booking ID as the idempotency key and check the booking's current status before updating.
8. The seats are booked.

*(extra)* The final write should also be conditional, so a stale hold can't overwrite someone else's sale:

```sql
UPDATE tickets
   SET status = 'BOOKED', booking_id = :bookingId, version = version + 1
 WHERE id = ANY(:ticketIds) AND status = 'AVAILABLE';
-- fewer rows than tickets = someone beat us, roll back and refund
```

#### 2) How does the view API scale to tens of millions of requests for a popular show?

We said browsing must stay up, even at peak. When bookings open for a big release, crowds keep refreshing the same few show pages. We need **caching**, **load balancing** and **horizontal scaling**.

##### Great solution: caching, load balancing and horizontal scaling

**Approach.**

**Caching.**

- Cache data that's read a lot and changes rarely: show details (movie, time, theatre), movie descriptions and cast, and static theatre details like address and screen layout. This takes most of the load off the database.
- Store simple key-value pairs like `showId` to show object in **Redis** or **Memcached**.
- Use a **read-through** cache: on a miss, read from the database and fill the cache.
- Keep it fresh. Database triggers can tell the cache when something changes (a show's time moves, a screen changes) so we invalidate that entry. Also set TTLs: long ones for static theatre data, short ones for things like seat availability.

**Load balancing.** Spread traffic across instances with round robin or least connections. You don't usually need to draw this, but mention it.

**Horizontal scaling.** The Show Service is stateless, so we can just add more instances behind the load balancer.

**Challenges.**

- Keeping cache and database in sync is the main headache, especially when data changes often. Show details don't change much, so this is manageable.
- Running many instances makes deployments and rollbacks more work.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    SS["Show Service"]
    CACHE[("Redis<br/>Show cache")]
    DB[("Database<br/>(PostgreSQL)")]
    C --> GW
    GW -->|"view(showId)"| SS
    SS --> CACHE
    SS --> DB
```

#### 3) How do we keep the experience good when millions try to book the same show?

For a hit show, the seat map goes stale almost as soon as it loads. Users click seat after seat, only to hear "already taken". We want the seat map to be current, and we want to avoid a stampede.

This is a good example of how the best answer isn't always the most technical one. The step from the good to the great solution here is often the difference between a senior and a staff answer.

##### Good solution: push seat updates with Server-Sent Events

**Approach.** Use **Server-Sent Events** (SSE), a one-way channel where the server pushes messages to the browser without the browser asking. Whenever a seat is held or booked, we push the change and the seat map updates without a refresh.

**Challenges.** This works for moderately popular shows. For the true blockbuster, the map fills up instantly and users watch seats vanish in front of them. It's confusing and stressful, and it doesn't reduce load.

##### Great solution: a virtual waiting queue

**Approach.** For extremely popular shows, an admin can switch on a **virtual waiting room**. Users wait in a queue **before** they even see the seat map. The queue sits in front of the Booking Service and lets people through at a pace the system (and the seats) can handle.

1. When a user opens the booking page, we put them in the queue and keep a connection open (SSE or WebSocket) to send them updates. The queue can be a Redis **sorted set** scored by join time. SSE is enough because we only push from server to client.
2. Every so often, or as seats get booked, we let people in from the front of the queue and tell them over their connection that they can pick seats.
3. We also mark them as **admitted** in Redis, for example by adding their session to `admitted:{showId}` with a TTL. The Booking Service checks this before accepting any reservation, so nobody can skip the line by calling the API directly.

**Challenges.** Long waits frustrate people, especially if the estimate is wrong or the line moves slowly. Pushing live updates on queue position and expected wait time helps a lot.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    WQ[["virtual waiting<br/>queue"]]
    BS["Booking Service"]
    LOCK[("Ticket Lock<br/>(Redis)<br/>{ticketId: userId} TTL 10 min")]
    DB[("Database<br/>(PostgreSQL)")]
    STRIPE["Stripe"]
    C --> GW
    GW --> WQ
    WQ -->|"reserve(ticketId, userId)<br/>confirm(ticketId, userId, paymentDetails)"| BS
    BS --> LOCK
    BS --> DB
    BS --> STRIPE
```

*(extra)* BookMyShow-style touches that help here: release seats for a blockbuster at a published time so the spike is predictable, cap seats per user per show, and pre-warm the caches for those show pages before bookings open.

#### 4) How do we make search fast enough?

Our current search won't cut it. Searching by keyword with a leading wildcard means a full table scan, which gets slower as the catalogue grows.

```sql
-- slow query
SELECT *
FROM shows
WHERE name LIKE '%Avengers%'
   OR description LIKE '%Avengers%';
```

##### Good solution: indexes and query tuning

**Approach.** Add indexes on the columns people filter by most: movie title, show date, theatre location, language. Indexes let the database jump to matching rows instead of scanning everything. Then tune the queries: check plans with `EXPLAIN`, avoid `SELECT *`, use `LIMIT`, and use `UNION` instead of `OR` where it helps.

**Challenges.**

- Normal indexes don't help with partial text matches like "Aveng" inside "Avengers: Endgame".
- Every index costs storage and slows down writes a little.
- Finding the right set of indexes for many different search patterns is hard.

##### Good solution: full-text indexes in the database

**Approach.** Use the database's own full-text search if it has one. PostgreSQL has `tsvector` with **GIN** indexes, and MySQL has its own full-text indexes. Neither uses Lucene (the engine behind Elasticsearch), but they make searches for words like "Avengers" much faster than `LIKE`.

**Challenges.**

- Full-text indexes take extra space and can be slower to query than normal indexes.
- They're harder to maintain and need special query syntax.

##### Great solution: a search engine like Elasticsearch

**Approach.** Add **Elasticsearch**, a search engine built for full-text search, complex queries and high traffic. It uses an **inverted index**: a map from every word to the documents that contain it, so finding "every show whose movie mentions Avengers" is a lookup, not a scan.

- Keep Elasticsearch in sync with PostgreSQL using **change data capture** (CDC): we stream inserts, updates and deletes from the database's change log into the search index in near real time.
- Turn on **fuzzy search** so typos like "Avengrs" still find the right movie. That's very hard to do in plain SQL.

**Challenges.**

- Keeping the index in sync with the database takes a reliable pipeline.
- An Elasticsearch cluster is more infrastructure to run and pay for.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    SEARCH["Search Service"]
    ES[("Elasticsearch<br/>- index on name, description,<br/>theatre, movie, date, etc.")]
    DB[("Database<br/>(PostgreSQL)")]
    C --> GW
    GW -->|"GET /search?term={term}&location={location}<br/>&type={type}&date={date} -> Show[] (partial)"| SEARCH
    SEARCH --> ES
    DB -->|"CDC"| ES
```

#### 5) How do we speed up repeated searches and reduce load on search?

Lots of people search for the same thing ("new releases in Mumbai this weekend"). We shouldn't run that query from scratch every time.

##### Good solution: cache search results in Redis

**Approach.** Store the results of common searches in **Redis** or **Memcached** and serve repeats from there.

- Build the cache key from every search parameter that can change the result.
- Set a TTL so results don't get too stale.

```text
{
  "key": "search:keyword=Avengers&start=2026-12-25&end=2026-12-31",
  "value": [show1, show2, show3],
  "ttl": 86400
}
```

**Challenges.**

- Invalidation is tricky. Stale results mean users see wrong data, and fuzzy searches make it harder because many different queries map to the same results. TTLs plus invalidation based on **cache tags** (labels like "movie:123" attached to entries, so you can drop all of them at once) help.
- If lots of queries miss the cache, the search cluster still gets hammered at peak.

##### Great solution: Elasticsearch caching plus a CDN

**Approach.** Elasticsearch has caching built in. Each shard caches filter results, and a separate shard-level **request cache** stores whole search responses, which is especially useful for heavy aggregations. Over time the most common queries end up cached.

We can also put a **CDN** (a network of servers around the world that cache responses close to users) such as AWS CloudFront in front of search. This only works if results aren't personalised, so the same query gives the same answer to everyone.

**Challenges.**

- Keeping cached results in line with real data needs careful invalidation, for example when a new show is added. Since a search query doesn't map neatly to the data behind it, that's hard.
- It's more infrastructure: CDN integration and cache tuning.

*(extra)* A natural split: cache the "which shows exist" search results hard (they change rarely), but never cache seat availability in the CDN. Availability comes from the Show Service, the Redis holds and the database.

---

### Final Design

After applying the "Great" solutions, the whiteboard should look roughly like this:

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
    subgraph DB["Database (PostgreSQL)"]
        SHOW["Show<br/>- id<br/>- theatreId<br/>- movieId<br/>- tickets[]<br/>- name<br/>- description<br/>- ...."]
        THEATRE["Theatre<br/>- id<br/>- location<br/>- seatMap<br/>- ..."]
        MOVIE["Movie<br/>- id<br/>..."]
        TICKET["Ticket<br/>- id<br/>- showId<br/>- seat<br/>- price<br/>- status: available, booked<br/>- userId"]
        BOOKING["Booking<br/>- id<br/>- userId<br/>- tickets"]
    end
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

| Component | What it does |
|---|---|
| Client | Website or app. Browses, searches, picks seats, pays |
| CDN | Caches non-personalised search responses close to users |
| API Gateway | Authentication, rate limiting, routing |
| Show Service | Returns show, movie and theatre details plus the seat map |
| Redis (Show cache) | Read-through cache for show, movie and theatre data |
| Search Service | Answers search queries using Elasticsearch |
| Elasticsearch | Full-text and fuzzy search over shows, with query caching. Fed by CDC |
| Virtual waiting queue | Admits users to booking in order for very popular shows |
| Booking Service | Reserves seats, creates bookings, confirms them after payment |
| Ticket Lock (Redis) | Holds a seat for one user for 10 minutes using a TTL |
| Stripe | Takes payment and notifies us through a webhook |
| Database (PostgreSQL) | Shows, theatres, movies, tickets and bookings, with transactions |

#### The booking flow, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant U as Client
    participant Q as Waiting Queue
    participant B as Booking Service
    participant L as Ticket Lock
    participant D as Database
    participant S as Stripe
    U->>Q: open booking page for a hot show
    Q-->>U: queue position updates over SSE
    Q-->>U: admitted, you can pick seats
    U->>B: POST /bookings (showId, ticketIds)
    B->>L: SET lock per seat, NX, TTL 10 min
    alt all locks acquired
        B->>D: insert booking as IN_PROGRESS
        B-->>U: bookingId, go to payment
    else a seat is already held
        B->>L: release the locks we took
        B-->>U: seat no longer available
    end
    U->>S: card details via Stripe.js, get token
    U->>B: POST /bookings/bookingId/pay (token)
    B->>S: create PaymentIntent with bookingId in metadata
    S->>B: webhook, payment succeeded
    B->>D: one transaction, tickets SOLD and booking CONFIRMED
    B->>L: delete the locks
    B-->>U: booking confirmed
```

#### Seat lifecycle *(extra)*

```mermaid
stateDiagram-v2
    [*] --> AVAILABLE: show created
    AVAILABLE --> HELD: user picks seat, Redis lock with TTL
    HELD --> AVAILABLE: TTL expires or user leaves
    HELD --> BOOKED: payment confirmed by webhook
    BOOKED --> AVAILABLE: booking cancelled and refunded
    BOOKED --> [*]
```

In the database a ticket only has **available** and **booked**. The **held** state exists only in Redis.

---

### More Follow-up Questions *(extra)*

**How do you book several seats together?**
Lock the seats one at a time and roll back the ones you took if any fails. Sort the ticket IDs first so two users grabbing overlapping seats always lock in the same order. If all of a show's seats hash to the same Redis node (use a hash tag like `{showId}` in the key), a Lua script can take them all at once.

**How do you stop users leaving a single empty seat between groups?**
That's a business rule in the Booking Service: before taking locks, check that the chosen seats don't leave an isolated empty seat in the row. Reject and ask the user to pick again.

**Payment succeeded but the webhook never arrived. Now what?**
Keep the booking in-progress and run a reconciliation job that asks Stripe for the status of old PaymentIntents. Either confirm the booking or refund the payment. Never leave money taken with no booking.

**How is BookMyShow search different from Ticketmaster?**
People usually start with a city and a movie, not a free-text keyword. So most searches are "shows for movie X in city Y on date Z", which a normal index or Elasticsearch filter handles easily. Free-text search is mostly for finding the movie.

**How do you shard this?**
Shows, tickets and bookings for one theatre are tightly linked, so shard by city or theatre. A booking then always stays on one shard, and transactions stay local.

**What if Redis loses all its locks?**
Users holding seats might lose them to someone else for a short while. We still never double book, because the final database write only succeeds if the ticket is still available. The loser gets an automatic refund.

**How does the theatre's own box office stay in sync?**
Theatres often sell at the counter through their own system. Treat it as another client of the same Booking Service, or sync through an integration that holds seats in the same Redis lock, so both channels compete fairly for the same seat.

---

### What is Expected at Each Level?

**Mid-level (E4).** Mostly breadth (about 80% breadth, 20% depth). Clear API endpoints and data model, and a working high-level design for at least viewing and booking shows. Solve double booking with at least the "good" solution: a status field, a timeout and a cron job. It's fine if the interviewer drives the later deep dives.

**Senior (E5).** About 60% breadth, 40% depth. Move quickly through the high-level design, then go deep on improving search (for example Elasticsearch), preventing double booking (ending at a distributed lock or similar), and handling popular shows. Talk about scaling, sharding and replication, and explain your trade-offs clearly. Some hints from the interviewer are fine.

**Staff+ (E6+).** About 40% breadth, 60% depth. Go deep on two or three key areas, spot problems before you're asked, and bring real-world experience. The interviewer should only need to focus the discussion, not steer it. A great sign: the interviewer learns something new.

---

### Common Mistakes

- Taking the user ID or prices from the request body instead of the auth token and the database.
- Holding a database transaction open while the user types their card details.
- Relying only on a cron job to release held seats.
- Using a plain Redis set to show held seats on the map, so abandoned checkouts leave seats looking taken forever.
- Trusting the Redis lock alone, without a conditional write on the final booking.
- Searching with `LIKE '%term%'` on the main database.
- Making the Stripe webhook non-idempotent, so a retry confirms or charges twice.
- No plan for the blockbuster spike: no caching, no waiting room, just "add more servers".
- Spending time on dynamic pricing or admin tools before the core booking flow works.

[Back to index](#index)

---

## 14. Design a Multi-Tenant SaaS Platform <a id="topic-multi-tenant-saas"></a>

> There is no Hello Interview breakdown for this topic. This walkthrough is put together from well-known industry material: the [AWS SaaS Lens](https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/saas-lens.html), the AWS whitepapers [SaaS Tenant Isolation Strategies](https://docs.aws.amazon.com/whitepapers/latest/saas-tenant-isolation-strategies/saas-tenant-isolation-strategies.html) and [SaaS Architecture Fundamentals](https://docs.aws.amazon.com/whitepapers/latest/saas-architecture-fundamentals/saas-architecture-fundamentals.html), the Azure Architecture Center [multitenant guidance](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/overview) and [tenancy models](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/considerations/tenancy-models), the Azure [Noisy Neighbor antipattern](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/noisy-neighbor/noisy-neighbor), the PostgreSQL [Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) docs and the AWS Builders' Library article on [shuffle sharding](https://aws.amazon.com/builders-library/workload-isolation-using-shuffle-sharding/). Short version: [14-multi-tenant-saas-recap.md](14-multi-tenant-saas-recap.md).
>
> Sections marked *(extra)* are advanced or staff-level bonus material.

**Difficulty:** Hard

---

### Understanding the Problem

**What is a multi-tenant SaaS platform?** It's one product, run by us, that many customer companies use at the same time. Think Slack, Jira, Salesforce or Shopify. Each customer company is a **tenant**. A tenant has its own users, its own data and its own settings, and it should feel like it has the product to itself. Behind the scenes, we share as much infrastructure as we safely can, because that's what makes SaaS cheap to run.

To keep it concrete, we'll pretend the product is a project-tracking tool. The product itself doesn't matter much. The interview is about the platform around it: how tenants get created, how every request knows which tenant it belongs to, how we keep their data apart, and how we stop one big customer from hurting everyone else.

Three kinds of people use the system: **tenant users** (people doing their work), **tenant admins** (people managing their company's account) and **our own operators** (the SaaS provider).

#### Functional Requirements

**Core requirements**

1. A new customer should be able to sign up and get a working tenant (onboarding), with an admin user who can invite others.
2. Tenant users should be able to sign in and use the product, and only ever see their own tenant's data.
3. Tenant admins should be able to change settings for their tenant, and we should be able to turn features on or off per tenant or per plan (feature flags).
4. The platform should measure what each tenant uses and bill them for it, based on their plan (free, standard, enterprise).

**Below the line (out of scope)**

- Single sign-on (SAML/OIDC) and user provisioning from the customer's directory (SCIM). We'll assume an identity provider handles this.
- A marketplace or plugin system where tenants run their own code.
- White-labelling and custom domains per tenant.
- The actual product features (boards, tickets, comments).

Good clarifying questions to ask up front:

- Is a tenant a company (B2B) or a single person (B2C)? Assume B2B. Users belong to exactly one tenant at a time.
- How many tenants, and how uneven are they? Assume lots of tiny ones and a few huge ones. That shape drives almost every decision.
- Do some customers need their own dedicated infrastructure for compliance? Yes, enterprise customers will ask for it.
- Do we need data residency (EU data stays in the EU)? Nice to have. We'll touch on it in follow-ups.

#### Non-Functional Requirements

**Core requirements**

1. The system should guarantee **tenant isolation**. One tenant must never be able to read or change another tenant's data, even if there's a bug in our code.
2. The system should give **fair performance**. One busy tenant (a "noisy neighbour") must not slow everyone else down.
3. The system should **scale cost-efficiently** to around 100k tenants. A free tenant that logs in once a month should cost us close to nothing.
4. The system should be **easy to operate at fleet scale**. Onboarding takes under a minute for self-serve tenants, and we can roll out a schema change to every tenant without downtime.

**Below the line (out of scope)**

- Full GDPR and compliance programme (we'll touch on deletion and residency only).
- Disaster recovery across regions.
- General monitoring and alerting (beyond per-tenant metrics).
- CI/CD for the product code.

One nuance worth saying out loud: isolation is the one requirement we never trade away. We'll happily accept slightly stale config or usage numbers that are a minute behind. We will not accept one customer seeing another customer's data, ever. A single leak can end a SaaS business.

#### Back-of-the-envelope numbers

We don't need precision. We need to find what shapes the design.

- **100k tenants**. Roughly 95k are free or tiny, about 5k are paying standard customers, and a couple of hundred are enterprise.
- **10 million users** in total, with about **50k requests per second** at peak.
- Load is very uneven. The top 1% of tenants can create 40% or more of the traffic. A single big tenant might send **2,500 requests per second** by itself.
- If every tenant got its own small managed database at about $25 a month, 100k databases would cost around **$2.5M a month**, and almost all of them would sit idle. That alone rules out "a database per tenant" for everyone.
- If every API call is something we meter, that's up to **50k usage events per second**. We can't write each one straight into a billing table.

So we have two very different populations: a long tail of small tenants where cost matters most, and a few whales where isolation and performance matter most. A good design treats them differently.

---

### The Set Up

#### Planning the Approach

We'll build the design one functional requirement at a time: onboarding, then the request path with tenant context, then config and flags, then metering and billing. Once the basic flow works, we'll use the non-functional requirements (isolation, fairness, cost, operability) to choose the deep dives.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

#### Core Entities

1. **Tenant**: one customer company. Name, plan (tier), status, and where its data lives.
2. **User**: a person who belongs to a tenant. Email, roles, and the tenant they belong to.
3. **Plan**: a tier such as free, standard or enterprise. It sets limits (requests per second, seats, storage) and which features are included.
4. **TenantConfig**: settings and feature flags for one tenant, layered on top of the plan's defaults.
5. **UsageRecord**: how much of something a tenant used in a time window, for example "acme used 1.2M API calls on 23 Dec between 14:00 and 15:00".
6. **Business data** (Project, Task, and so on): every row carries a `tenant_id`.

We also need one platform-level record that's easy to forget: the **tenant catalog**. It's the single source of truth that says, for each tenant, which plan they're on, whether they're active, and which database or deployment holds their data. Almost every component reads it.

##### Data model

```text
tenants        (id, name, plan, status: PROVISIONING | ACTIVE | SUSPENDED | DELETED,
                deployment: POOL | SILO, cell_id, db_shard, region, created_at)
users          (id, tenant_id, email, roles, status)
plans          (id, name, rps_limit, seat_limit, storage_gb, features)
tenant_config  (tenant_id, key, value, updated_at)
usage_hourly   (tenant_id, metric, hour, quantity)          -- PK (tenant_id, metric, hour)
projects       (tenant_id, id, name, ...)                   -- PK (tenant_id, id)
tasks          (tenant_id, id, project_id, title, ...)      -- PK (tenant_id, id)
```

A few details that pay off later:

- Every business table starts its primary key with `tenant_id`. Queries for one tenant stay on one index range, and we can later shard by `tenant_id` without redesigning anything.
- `tenants.deployment` and `cell_id` tell the router where to send each request (see Deep Dives 1 and 4).
- `usage_hourly` stores totals per hour, not one row per event.

#### API

**Sign up a new tenant.** This is public, so it's rate-limited hard and protected against bots.

```text
POST /tenants -> Tenant
Body: { companyName, adminEmail, plan }
```

**Sign in.** The identity provider returns a token. We'll look at what's inside it in a moment.

```text
POST /auth/token -> { accessToken }
Body: { email, password }   (or an SSO redirect)
```

**Use the product.** Notice that there is no tenant id in the URL or body.

```text
GET  /projects            -> Project[]
POST /projects            -> Project
Body: { name }
```

**Manage the tenant.** Admin-only. `me` means "the tenant in my token".

```text
POST  /tenants/me/users    -> User          Body: { email, role }
PATCH /tenants/me/config   -> TenantConfig  Body: { key, value }
GET   /tenants/me/usage    -> UsageSummary
```

> **Never take the tenant id from the client.** The biggest red flag in this problem is an API like `GET /tenants/{tenantId}/projects` where the server trusts the path. Anyone can change the number. The tenant comes from the signed token, and only from there. If you do put the tenant in the URL for readability, the server must check it matches the token and reject it if not.

---

### High-Level Design

#### 1) A new customer can sign up and get a working tenant

Onboarding is the front door of every SaaS business. For a self-serve free or standard customer, it should take seconds and need zero humans.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    AC["Admin Client<br/>(Web)"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    OS["Onboarding Service<br/>- Creates tenants<br/>- Runs provisioning steps"]
    IDP["Identity Provider<br/>(Cognito, Auth0, Entra ID)<br/>- Users and passwords<br/>- Issues tokens"]
    BILL["Billing Provider<br/>(Stripe)"]
    CAT[("Tenant Catalog<br/>- id<br/>- name<br/>- plan<br/>- status<br/>- deployment")]
    AC --> GW
    GW -->|"createTenant()"| OS
    OS -->|"insert tenant"| CAT
    OS -->|"create admin user<br/>with tenant_id"| IDP
    OS -->|"create customer"| BILL
```

The components we need:

1. **Admin Client**: the web app where a customer signs up.
2. **API Gateway**: the front door. Routing, authentication and rate limiting.
3. **Onboarding Service**: owns the steps to create a tenant.
4. **Tenant Catalog**: a small, important database of every tenant, its plan, its status and where its data lives.
5. **Identity Provider**: a managed service like Amazon Cognito, Auth0 or Microsoft Entra ID. It stores users and issues tokens. Building our own login system is rarely worth it.
6. **Billing Provider**: something like Stripe, which handles invoices and card payments.

How it works:

1. The customer fills in the signup form. The client calls `POST /tenants`.
2. The gateway rate-limits by IP and checks a captcha, then forwards to the Onboarding Service.
3. The Onboarding Service creates a tenant row in the catalog with status **PROVISIONING** and a new `tenant_id`.
4. It creates the admin user in the identity provider and stores the `tenant_id` on that user.
5. It creates a customer record in the billing provider.
6. For a free or standard tenant, data goes into the shared pool, so there's nothing else to build. It marks the tenant **ACTIVE** and emails the admin.

Each step must be safe to retry. If the billing call fails, we retry it without creating a second tenant or a second admin user. We'll make this a proper workflow when we look at enterprise tenants, whose onboarding means creating real infrastructure.

#### 2) Users sign in and use the product, seeing only their own data

This is the heart of the problem. Every request needs to carry **tenant context**: who the tenant is, what plan they're on, and where their data lives.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UC["User Client<br/>(Web/Mobile)"]
    IDP["Identity Provider<br/>- Issues JWT with<br/>tenant_id claim"]
    GW["API Gateway & Load Balancer<br/>- Validates JWT<br/>- Extracts tenant_id<br/>- Adds tenant context"]
    CAT[("Tenant Catalog<br/>- plan<br/>- status<br/>- deployment")]
    APP["App Service<br/>- Handles product features<br/>- Scopes every query<br/>by tenant_id"]
    subgraph DB["Shared App DB (PostgreSQL)"]
        PROJ["Project<br/>- tenant_id<br/>- id<br/>- name"]
        TASK["Task<br/>- tenant_id<br/>- id<br/>- title"]
    end
    UC -->|"sign in"| IDP
    IDP -.->|"JWT"| UC
    UC -->|"request + JWT"| GW
    GW -->|"lookup tenant (cached)"| CAT
    GW -->|"getProjects()"| APP
    APP --> DB
```

A **JWT** (JSON Web Token) is a small signed piece of JSON. The identity provider signs it, so nobody can change what's inside without breaking the signature. We add the tenant as a custom claim:

```json
{
  "sub": "user_8812",
  "tenant_id": "t_acme",
  "roles": ["member"],
  "iss": "https://auth.example.com",
  "exp": 1798000000
}
```

How it works:

1. The user signs in with the identity provider and gets a JWT containing their `tenant_id`.
2. The client sends every request with the JWT in the `Authorization` header.
3. The gateway checks the signature and expiry, then reads `tenant_id` from the token.
4. It looks up the tenant in the catalog (cached for a few seconds) to check it's **ACTIVE** and to find its plan and where its data lives.
5. It forwards the request to the App Service with the tenant context attached, for example as a trusted internal header that outside callers can't set.
6. The App Service puts the tenant context in request scope (a request-local variable) and every database query filters on that `tenant_id`.
7. The shared database stores all tenants' rows side by side, separated by the `tenant_id` column.

We keep the plan out of the token on purpose. If a tenant upgrades, we want it to take effect in seconds, not when the token expires. The token says *who* you are. The catalog says *what you're allowed*.

#### 3) Tenant admins can change settings, and we can toggle features per tenant

Tenants want different things: a custom logo, a different session timeout, a beta feature. We also want to roll out new features to a few tenants first, and keep some features for paid plans only.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    AC["Admin Client<br/>(Web)"]
    UC["User Client<br/>(Web/Mobile)"]
    GW["API Gateway & Load Balancer<br/>- Validates JWT<br/>- Adds tenant context"]
    APP["App Service<br/>- Handles product features<br/>- Checks flags before<br/>using a feature"]
    CFG["Tenant Config Service<br/>- Settings per tenant<br/>- Feature flags<br/>- Plan defaults"]
    CC[("Config Cache<br/>- Redis<br/>- Key per tenant")]
    CDB[("Config DB<br/>- tenant_id<br/>- key<br/>- value")]
    AC --> GW
    UC --> GW
    GW -->|"updateConfig()"| CFG
    GW -->|"getProjects()"| APP
    APP -->|"getConfig(tenant)"| CFG
    CFG --> CC
    CFG --> CDB
```

The value a tenant actually sees is built in layers, where later layers win:

1. **Platform defaults** (what everyone gets).
2. **Plan defaults** (what free, standard or enterprise get).
3. **Tenant overrides** (what this admin changed, or what we turned on for them).

How it works:

1. The tenant admin calls `PATCH /tenants/me/config`. The gateway checks they have the admin role.
2. The Tenant Config Service validates the key and value (an admin can't switch on an enterprise-only feature themselves) and saves it.
3. It deletes the cached config for that tenant so the next read picks up the change.
4. When the App Service handles a request, it asks for the tenant's resolved config. Most reads come from the cache, and app instances also keep a local copy for a few seconds.
5. Before using a gated feature, the code checks the flag: `if flags.enabled("new-board-view", tenant)`.

Feature flag tools like LaunchDarkly or AWS AppConfig do exactly this, and buying one is a reasonable answer. The key point for the interview is that flags are evaluated **with the tenant as input**, so we can target by tenant, plan or region.

#### 4) The platform measures usage per tenant and bills for it

Free tenants have hard limits. Paid tenants pay per seat plus per usage (API calls, storage, automation runs). We need to count those accurately and turn them into invoices.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    GW["API Gateway & Load Balancer<br/>- Emits request counts"]
    APP["App Service<br/>- Emits usage events"]
    UQ[["Usage Queue<br/>(Kafka, keyed by tenant_id)"]]
    MS["Metering Service<br/>- Removes duplicates<br/>- Totals usage per hour"]
    UDB[("Usage DB<br/>- tenant_id<br/>- metric<br/>- hour<br/>- quantity")]
    BS["Billing Service<br/>- Applies plan pricing<br/>- Sends usage to Stripe"]
    BILL["Billing Provider<br/>(Stripe)"]
    GW -->|"usage events"| UQ
    APP -->|"usage events"| UQ
    UQ --> MS
    MS --> UDB
    BS -->|"read totals"| UDB
    BS -->|"report usage"| BILL
```

How it works:

1. Whenever something billable happens, the gateway or the App Service publishes a small usage event: `{ eventId, tenantId, metric, quantity, timestamp }`. Publishing is asynchronous, so it doesn't slow the request down.
2. Events go onto a queue (Kafka), keyed by `tenant_id`.
3. The Metering Service reads the events, drops duplicates using `eventId`, and adds them up into hourly totals per tenant and metric.
4. Totals are written to the Usage DB.
5. Once a day (and at the end of the billing period) the Billing Service reads the totals, applies the plan's pricing and reports usage to Stripe, which creates the invoice.
6. Tenant admins see their usage through `GET /tenants/me/usage`, which reads the same totals.

This basic design works for a few hundred tenants. At 100k tenants with uneven load, it has real problems: everyone shares one database and one set of servers, isolation depends on every developer remembering a `WHERE` clause, one big tenant can starve the rest, and schema changes hit everyone at once. The deep dives fix that.

---

### Potential Deep Dives

#### 1) How should we store tenant data: silo, pool or bridge?

This is the question every multitenant interview gets to. The AWS whitepaper names three models, and it's worth using these words:

- **Silo**: each tenant gets its own resources (its own database, sometimes its own whole stack).
- **Pool**: tenants share the same resources, and data is separated by a `tenant_id` column.
- **Bridge**: a mix. Some layers are shared and some are per tenant, or some tenants are pooled and some are siloed.

There's also a halfway house for the database: **schema per tenant**, where tenants share one database server but each gets its own set of tables (a PostgreSQL schema).

##### Bad solution: a separate database for every tenant

**Approach.** Every tenant gets its own database, created at signup. Isolation is easy to explain: there's simply no other tenant's data in your database. Backups, restores and deletion per tenant are trivial.

**Challenges.** It doesn't fit our numbers. 100k databases is about $2.5M a month, mostly for databases that sit idle. Each database needs its own connection pool, so app servers run out of connections. Every schema change has to be run 100k times. Onboarding means creating infrastructure, which is slow. And capacity is wasted, because you can't share spare room between tenants. Schema per tenant is cheaper, but it hits the same walls a bit later: PostgreSQL gets slow with hundreds of thousands of tables, and migrations still run once per tenant.

##### Good solution: shared tables with a tenant_id column (pool)

**Approach.** All tenants live in the same tables. Every row has a `tenant_id`, every primary key and index starts with it, and every query filters on it. When one database gets too big, we split tenants across several database shards (Deep Dive 4). Onboarding is a single insert. Cost per tenant is close to zero, and spare capacity is shared.

**Challenges.**

- **Isolation depends on code.** One missing `WHERE tenant_id = ?` and we have a leak (Deep Dive 2 fixes this).
- **Noisy neighbours.** A huge tenant shares CPU, memory and I/O with everyone in its shard.
- **Blast radius.** A bad migration or an outage hits every tenant in the pool at once.
- **Enterprise customers say no.** Many large customers or regulated industries require their data on dedicated infrastructure, sometimes with their own encryption key.
- Per-tenant backup and restore is harder, because one tenant's rows are mixed with everyone else's.

##### Great solution: tiered model (pool for most, silo for enterprise), chosen per tenant

**Approach.** Don't pick one model for everyone. Pick per tier, and record the choice in the tenant catalog.

- **Free and standard** tenants go in the **pool**: shared services and shared database shards with `tenant_id` and row-level security. Cheap, instant onboarding.
- **Enterprise** tenants who need it get a **silo**: their own database, and optionally their own copy of the app services, in their own account or region. They pay for it, so the cost is covered.
- Shared platform pieces (gateway, identity, onboarding, metering, billing) stay shared for everyone. That's the bridge part.

The application code is the **same** in both cases. The only difference is where the router sends the request and which connection string the app uses. That's the important design rule: one codebase, many deployment shapes, decided by the tenant catalog.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    GW["API Gateway & Tenant Router<br/>- Reads deployment from catalog<br/>- Routes to pool or silo"]
    CAT[("Tenant Catalog<br/>- deployment: POOL or SILO<br/>- cell_id<br/>- db_shard")]
    subgraph POOL["Pool (free and standard tenants)"]
        PAPP["App Service<br/>- Shared by many tenants"]
        PDB[("Shared DB shards<br/>- tenant_id on every row<br/>- Row-level security")]
    end
    subgraph SILO["Silo (one enterprise tenant)"]
        SAPP["App Service<br/>- Dedicated to one tenant"]
        SDB[("Dedicated DB<br/>- Own encryption key")]
    end
    GW --> CAT
    GW -->|"tenant in pool"| PAPP
    GW -->|"tenant in silo"| SAPP
    PAPP --> PDB
    SAPP --> SDB
```

Enterprise onboarding now creates infrastructure (a database, maybe a whole stack), which can take 10–30 minutes and can fail halfway. So the Onboarding Service runs it as a **durable workflow** (AWS Step Functions or Temporal) that calls infrastructure-as-code templates (Terraform, CloudFormation). Each step is retried on its own, and the tenant stays **PROVISIONING** until every step is done.

**Challenges.** Two deployment shapes means more to operate and test. Every release must work in both. Moving a tenant from pool to silo when they upgrade needs a careful data migration (see the follow-up questions). It's still the standard answer, because it matches cost to what each customer actually pays.

#### 2) How do we make sure one tenant can never see another tenant's data?

In the pool, all tenants' rows sit in the same tables. One forgotten filter, one bad cache key or one wrong S3 path, and tenant A sees tenant B's data. We want isolation that holds even when a developer makes a mistake.

##### Bad solution: trust each developer to add the filter

**Approach.** Tell everyone to always add `WHERE tenant_id = ?` and catch mistakes in code review.

**Challenges.** Across hundreds of engineers and thousands of queries, someone will forget. Reports, admin tools, background jobs and hand-written SQL are the usual culprits. And the failure is silent: nothing breaks, the wrong customer just sees the wrong data.

##### Good solution: a tenant-aware data access layer

**Approach.** Put the tenant context in one place and apply it automatically.

- The gateway sets the tenant context from the JWT. Services never read a tenant id from the request body.
- The data access layer or ORM adds the tenant filter to every query on its own, using a global query filter (Hibernate filters, EF Core global query filters, a Django manager, and so on).
- Inserts get `tenant_id` filled in from the context, not from the caller.

**Challenges.** It's still application code. Raw SQL, a new background job that forgets to set the context, or a library that bypasses the ORM can all skip the filter. It's a big improvement, but there's no safety net underneath.

##### Great solution: defence in depth, with the database enforcing the rule

**Approach.** Make every layer check the tenant, so a single mistake isn't enough to leak data.

**1. Row-level security (RLS) in the database.** PostgreSQL can attach a policy to a table that hides rows from other tenants, no matter what query is run. The app sets the tenant at the start of each transaction, and the database does the filtering.

```sql
ALTER TABLE projects ENABLE ROW LEVEL SECURITY;
ALTER TABLE projects FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON projects
  USING      (tenant_id = current_setting('app.tenant_id')::text)
  WITH CHECK (tenant_id = current_setting('app.tenant_id')::text);

-- at the start of every request's transaction
BEGIN;
SET LOCAL app.tenant_id = 't_acme';
SELECT * FROM projects;   -- only acme's rows, even without a WHERE clause
COMMIT;
```

`SET LOCAL` only lasts for that transaction, so a pooled connection can't carry one tenant's setting into the next request. The app must connect as a normal role, not a superuser or one with `BYPASSRLS`, or the policy is skipped.

**2. Tenant-scoped credentials for other storage.** For files in S3 (or similar), store objects under a tenant prefix like `s3://bucket/t_acme/...`. Then give each request short-lived credentials that can only touch that prefix. On AWS, a service assumes an IAM role with the tenant as a session tag, and the policy only allows `bucket/${aws:PrincipalTag/tenant_id}/*`. Even a bug that builds the wrong path gets "access denied".

**3. Tenant in every key.** Cache keys, queue messages, search index documents and log lines all carry the tenant id. A cache key like `project:42` is a leak waiting to happen. `t_acme:project:42` is not.

**4. Test it.** Add automated tests that sign in as tenant A and try to read, update and list tenant B's resources by id. Run them on every build. Alert on any RLS policy violation in production.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UC["User Client"]
    GW["API Gateway<br/>- Tenant from JWT only<br/>- Ignores tenant in body"]
    APP["App Service<br/>- Tenant context per request<br/>- ORM adds tenant filter"]
    DB[("Shared DB<br/>- Row-level security<br/>- SET LOCAL app.tenant_id")]
    CACHE[("Cache<br/>- Keys prefixed with tenant")]
    S3[("Object Storage<br/>- Prefix per tenant<br/>- Tenant-scoped credentials")]
    UC -->|"JWT"| GW
    GW -->|"tenant context"| APP
    APP --> DB
    APP --> CACHE
    APP --> S3
```

**Challenges.** RLS adds a little overhead and some surprises (policies apply to every query, including reporting). Tenant-scoped credentials need an extra token call per request, so cache them for a few minutes. All of this is worth it. Isolation is the requirement we never give up.

#### 3) How do we stop a noisy neighbour from hurting everyone else?

A **noisy neighbour** is a tenant that uses so much of a shared resource that other tenants get slow. In our numbers, one big tenant can send 2,500 requests per second, run a huge export, or kick off a million automations at once.

##### Bad solution: one global rate limit

**Approach.** Limit the whole platform to, say, 50k requests per second, and reject anything above that.

**Challenges.** It protects our servers, but not our tenants. When one tenant floods us, the global limit kicks in and rejects requests from **everyone**, including small tenants who did nothing wrong. That's the exact problem we were trying to fix.

##### Good solution: per-tenant rate limits and quotas based on plan

**Approach.** Rate-limit by `tenant_id` at the gateway, with limits taken from the tenant's plan. Use a **token bucket**: each tenant has a bucket that refills at a steady rate (its allowed requests per second) and can hold a few seconds of burst. Each request takes a token. No token means `429 Too Many Requests` with a `Retry-After` header.

The buckets live in Redis so all gateway instances share them.

```text
# key per tenant, limit from the plan (free 20 rps, standard 200 rps, enterprise 2,000 rps)
rl:{t_acme}:api   -> tokens left, last refill time
```

On top of rate limits, we add **quotas**: longer-term caps like "free plan: 10k API calls a day, 5 GB storage, 10 seats". The metering pipeline (Deep Dive 6) feeds the counters, and the gateway or app checks them.

**Challenges.** Rate limits only protect the request path. A tenant can still hurt others through slow, heavy queries, big background jobs or bulk imports that are within their request limit. And a single huge tenant on a shared database shard can still use most of its I/O.

##### Great solution: limit every shared resource, and isolate the whales

**Approach.** Keep per-tenant rate limits, and add fairness everywhere work is shared.

- **Background work.** Don't put all tenants' jobs in one first-in-first-out queue, where one tenant's million jobs block everyone. Use **fair scheduling**: workers take jobs from tenants in turn, or each tenant gets a cap on how many jobs run at once. This is sometimes called per-tenant concurrency limits.
- **Database.** Set a statement timeout, limit concurrent queries per tenant, and send heavy reads (exports, reports) to a read replica.
- **Placement.** Watch per-tenant usage. When a tenant grows into a whale, move it to a less busy shard or its own cell, or offer it a silo. Placement is just a change in the tenant catalog.
- **Cells.** Split the pool into several independent **cells**, each a full copy of the stack with its own databases serving a subset of tenants. A bad tenant (or a bad deploy) can only affect its own cell.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UC["User Client"]
    GW["API Gateway<br/>- Per-tenant token bucket<br/>- Limits from plan"]
    RL[("Rate Limit Store<br/>- Redis<br/>- Bucket per tenant")]
    APP["App Service<br/>- Per-tenant concurrency caps"]
    JQ[["Job Queue<br/>- Fair scheduling<br/>across tenants"]]
    WK["Workers<br/>- Take jobs tenant by tenant"]
    DB[("DB Shard<br/>- Statement timeouts")]
    UC --> GW
    GW -->|"check and take token"| RL
    GW --> APP
    APP --> DB
    APP -->|"enqueue job"| JQ
    JQ --> WK
    WK --> DB
```

*(extra)* **Shuffle sharding.** Instead of assigning each tenant to one cell, assign it to a small, random-looking combination of servers, for example 2 out of 8. Two tenants are very unlikely to share the same full combination, so a tenant that crashes its servers only fully takes down the few tenants that share both. AWS uses this heavily (Route 53 is the classic example).

**Challenges.** More moving parts: fair schedulers, per-tenant metrics, and tooling to move tenants between cells. You need good per-tenant dashboards to even notice who is noisy. It's still the right shape, because "fair" is a promise we make to every paying customer.

#### 4) How do we route requests and scale to 100k tenants?

The basic design has one database. We need to spread tenants across many database shards and cells, and every request needs to find its tenant's home quickly.

##### Bad solution: hash the tenant id to pick a shard

**Approach.** `shard = hash(tenant_id) % N`. No lookups needed.

**Challenges.** Adding a shard changes N, which moves almost every tenant to a different shard. And you can't choose where a tenant lives. You can't move one noisy tenant, put a tenant in the EU, or give an enterprise tenant its own shard.

##### Good solution: consistent hashing

**Approach.** Put shards on a hash ring. Adding a shard only moves the tenants next to it on the ring.

**Challenges.** Better for growth, but still no control over individual tenants. A whale lands wherever the hash puts it, and you can't move it on its own.

##### Great solution: a tenant directory (the catalog) plus cells

**Approach.** Store each tenant's location explicitly in the tenant catalog: `cell_id`, `db_shard`, `region`. New tenants are placed on the least full shard in their region. The gateway (or a thin router in front of the cells) looks up the tenant on each request.

- The catalog is small (100k rows) and read constantly, so the gateway caches it in memory with a short TTL and refreshes on change events.
- Moving a tenant is a controlled operation: copy its rows to the new shard, briefly pause writes, flip the catalog entry, resume.
- Because every primary key starts with `tenant_id`, one tenant's data is always on one shard. No cross-shard queries in the normal request path.

**Tenant-aware caching.** Cache keys are always prefixed with the tenant (`t_acme:...`). For shared Redis clusters, using the tenant as the hash tag (`{t_acme}:project:42`) keeps one tenant's keys on the same node. Give each tenant a memory budget, or at least monitor per-tenant key counts, so one tenant can't evict everyone else's cache.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UC["User Client"]
    GW["API Gateway & Tenant Router<br/>- Validates JWT<br/>- Looks up tenant home<br/>- Routes to cell"]
    CAT[("Tenant Catalog<br/>- cell_id<br/>- db_shard<br/>- region")]
    subgraph CELL1["Cell 1 (EU)"]
        A1["App Service"]
        D1[("DB shards 1 to 4")]
    end
    subgraph CELL2["Cell 2 (US)"]
        A2["App Service"]
        D2[("DB shards 5 to 8")]
    end
    UC --> GW
    GW -->|"cached lookup"| CAT
    GW --> A1
    GW --> A2
    A1 --> D1
    A2 --> D2
```

**Challenges.** The catalog becomes critical. If it's down, nobody can be routed. Replicate it, cache it everywhere it's read, and let the gateway keep serving from its cache if the catalog is briefly unavailable. Tenant moves need tooling and testing, but they're rare.

#### 5) How do we roll out schema changes to every tenant database?

With a pool, a schema change hits every tenant in that shard at once. With silos, we might have hundreds of separate databases to update. Either way, a bad migration can take everyone down.

##### Bad solution: run migrations when the app starts, everywhere at once

**Approach.** Each app instance runs pending migrations on startup, or one script loops over every database in a single run.

**Challenges.** A migration that locks a big table freezes every tenant. If it fails on database 312 of 800, we're left half-done with no record of who's on which version. And the new code might deploy before the migration finishes, or the other way round.

##### Good solution: a migration orchestrator with per-tenant versions

**Approach.** A separate job runs migrations database by database in batches. It records each database's schema version (in the catalog or a migration table), so it can stop, resume and retry. It limits how many run at once so we don't overload anything.

**Challenges.** We still need the app to work while some databases are on the old schema and some on the new. And there's no early warning if a migration is going to hurt.

##### Great solution: backwards-compatible changes rolled out in waves

**Approach.** Two ideas together.

**Expand and contract.** Never make a change the running code can't handle. To rename a column, for example:

1. **Expand**: add the new column. The old code ignores it.
2. Deploy code that writes to both and reads the new one, falling back to the old.
3. Backfill old rows in small batches.
4. **Contract**: once every database is migrated and all code uses the new column, drop the old one in a later release.

This way the app always supports version N and N-1 of the schema, so the order of migrations and deploys stops mattering.

**Waves.** Roll out in rings: internal test tenants first, then a canary cell, then the rest of the pool cells one by one, then the enterprise silos (often in their own maintenance windows). Watch error rates and latency after each wave and stop automatically if they get worse. The orchestrator runs as a durable workflow so it survives restarts and keeps per-tenant status.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    MO["Migration Orchestrator<br/>- Durable workflow<br/>- Runs in waves<br/>- Stops on errors"]
    CAT[("Tenant Catalog<br/>- schema_version<br/>per database")]
    W1[("Wave 1<br/>Internal tenants")]
    W2[("Wave 2<br/>Canary cell")]
    W3[("Wave 3<br/>All pool cells")]
    W4[("Wave 4<br/>Enterprise silos")]
    MO -->|"read and update versions"| CAT
    MO --> W1
    W1 -.->|"healthy"| W2
    W2 -.->|"healthy"| W3
    W3 -.->|"healthy"| W4
```

**Challenges.** Expand and contract takes discipline and more releases for one change. Long backfills on big tenants need throttling. But it turns "the migration took everyone down" into "the canary cell saw an error and the rollout stopped".

#### 6) How do we meter usage accurately and turn it into bills?

Billing mistakes are expensive in both directions. Overcharge, and customers lose trust. Undercharge, and we lose money. We also feed quotas from the same numbers.

##### Bad solution: update a counter in the database on every request

**Approach.** `UPDATE usage SET count = count + 1 WHERE tenant_id = ?` on each API call.

**Challenges.** At 50k requests per second, those updates pile up on a few hot rows (a big tenant's counter row gets hammered), and they slow down the request itself. If the update fails, the usage is lost. If the request is retried, it's counted twice.

##### Good solution: usage events through a queue, totalled by a separate service

**Approach.** This is the high-level design. Publish an event per billable action to Kafka, keyed by `tenant_id`. A Metering Service adds them up into hourly totals. The request path only does a fast, asynchronous publish.

**Challenges.** Kafka delivers at least once, so the same event can arrive twice. Events can also arrive late. If we bill straight from raw counts, we can double-charge.

##### Great solution: idempotent events, time-windowed totals and reconciliation

**Approach.**

- Every event has a unique `eventId`. The Metering Service keeps recently seen ids (for example in Redis with a 24-hour TTL) and ignores duplicates.
- Totals are kept per tenant, metric and hour. Late events update their hour's total. Each hour is "closed" after a grace period, for example 2 hours.
- For metrics that are a level rather than a count (storage used, number of seats), take a snapshot on a schedule instead of counting events.
- The Billing Service reports closed totals to Stripe with an idempotency key per tenant, metric and hour, so a retried report never double-bills.
- A daily reconciliation job compares our totals with what the billing provider recorded and flags gaps.
- Quotas read near-real-time counters (Redis), while bills read the closed, deduplicated totals. Being a minute behind for quotas is fine. Being wrong on an invoice isn't.

**Challenges.** It's more pieces, and "closing" an hour means very late events have to be handled as an adjustment on the next invoice. That's how most metered billing systems work anyway.

---

### Final Design

After applying the "Great" solutions, the whiteboard should look roughly like this:

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UC["User Client<br/>(Web/Mobile)"]
    AC["Admin Client<br/>(Web)"]
    IDP["Identity Provider<br/>- Users per tenant<br/>- JWT with tenant_id"]
    GW["API Gateway & Tenant Router<br/>- Validates JWT<br/>- Tenant context<br/>- Per-tenant rate limits<br/>- Routes to cell or silo"]
    RL[("Rate Limit Store<br/>- Redis<br/>- Bucket per tenant")]
    CAT[("Tenant Catalog<br/>- plan, status<br/>- cell, shard, region<br/>- schema version")]
    OS["Onboarding Service<br/>- Durable workflow<br/>- Pool insert or silo stack"]
    CFG["Tenant Config Service<br/>- Settings and flags<br/>- Plan defaults"]
    CC[("Config Cache<br/>- Redis")]
    subgraph POOL["Pool Cell (free and standard)"]
        PAPP["App Service<br/>- Shared by many tenants"]
        PC[("Cache<br/>- Keys prefixed by tenant")]
        PDB[("Shared DB shards<br/>- tenant_id on every row<br/>- Row-level security")]
        JQ[["Job Queue<br/>- Fair per tenant"]]
    end
    subgraph SILO["Enterprise Silo"]
        SAPP["App Service<br/>- One tenant"]
        SDB[("Dedicated DB<br/>- Own key")]
    end
    S3[("Object Storage<br/>- Prefix per tenant<br/>- Scoped credentials")]
    UQ[["Usage Queue<br/>(Kafka)"]]
    MS["Metering Service<br/>- Dedupe by eventId<br/>- Hourly totals"]
    UDB[("Usage DB")]
    BS["Billing Service"]
    BILL["Billing Provider<br/>(Stripe)"]
    MO["Migration Orchestrator<br/>- Waves<br/>- Expand and contract"]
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
    OS --> BILL
    CFG --> CC
    PAPP --> PC
    PAPP --> PDB
    PAPP --> JQ
    PAPP --> S3
    PAPP -->|"getConfig(tenant)"| CFG
    SAPP --> SDB
    SAPP --> S3
    GW -->|"usage events"| UQ
    PAPP -->|"usage events"| UQ
    SAPP -->|"usage events"| UQ
    UQ --> MS
    MS --> UDB
    BS --> UDB
    BS --> BILL
    MO --> CAT
    MO -.->|"migrate in waves"| PDB
    MO -.->|"migrate in waves"| SDB
```

| Component | What it does |
|---|---|
| Identity Provider | Stores users, signs JWTs that carry `tenant_id` |
| API Gateway & Tenant Router | Validates the token, builds tenant context, applies per-tenant rate limits, routes to the right cell or silo |
| Rate Limit Store (Redis) | Token bucket per tenant, limits from the plan |
| Tenant Catalog | Every tenant's plan, status, home (cell, shard, region) and schema version. Cached heavily |
| Onboarding Service | Creates tenants. A single insert for pool tenants, a durable workflow that builds infrastructure for silo tenants |
| Tenant Config Service + Cache | Settings and feature flags, layered platform, plan and tenant |
| Pool Cell | Shared app services and database shards for many small tenants. Row-level security, tenant-prefixed cache keys, fair job queue |
| Enterprise Silo | Dedicated app and database for one tenant who needs it |
| Object Storage | Files stored under a tenant prefix, accessed with tenant-scoped credentials |
| Usage Queue (Kafka) | Carries usage events, keyed by tenant |
| Metering Service + Usage DB | Removes duplicate events and keeps hourly totals per tenant |
| Billing Service + Stripe | Applies pricing, reports usage, creates invoices |
| Migration Orchestrator | Rolls schema changes across every database in waves, tracking versions per tenant |

#### The whole flow, end to end

```mermaid
sequenceDiagram
    autonumber
    participant U as User App
    participant I as Identity Provider
    participant G as API Gateway
    participant C as Tenant Catalog
    participant R as Rate Limiter
    participant A as App Service
    participant D as Shared DB
    participant Q as Usage Queue
    U->>I: sign in
    I-->>U: JWT with tenant_id
    U->>G: GET /projects with JWT
    G->>G: check signature, read tenant_id
    G->>C: lookup tenant (cached)
    C-->>G: ACTIVE, standard plan, cell 2, shard 6
    G->>R: take a token for this tenant
    alt bucket empty
        G-->>U: 429 Too Many Requests
    else token available
        G->>A: forward with tenant context
        A->>D: BEGIN, SET LOCAL app.tenant_id, SELECT
        D-->>A: only this tenant's rows
        A-->>G: projects
        G-->>U: projects
        A--)Q: usage event (async)
    end
```

#### Tenant lifecycle

```mermaid
stateDiagram-v2
    [*] --> PROVISIONING: signup
    PROVISIONING --> ACTIVE: all steps done
    PROVISIONING --> FAILED: a step keeps failing
    ACTIVE --> SUSPENDED: unpaid or abuse
    SUSPENDED --> ACTIVE: paid or resolved
    ACTIVE --> OFFBOARDING: customer leaves
    SUSPENDED --> OFFBOARDING: grace period over
    OFFBOARDING --> DELETED: data exported and erased
    DELETED --> [*]
    FAILED --> [*]
```

The gateway rejects requests for any tenant that isn't **ACTIVE**, so suspending a tenant takes effect as soon as the catalog cache refreshes.

---

### More Follow-up Questions

**A pooled tenant upgrades to enterprise and wants a silo. How do you move them?**
Create the silo stack with the onboarding workflow. Copy the tenant's rows from the shared shard (easy, because they all start with its `tenant_id`), then keep it in sync with change data capture (reading the database's change log). At cut-over, briefly block writes for that tenant, let the copy catch up, flip `deployment` and `cell_id` in the catalog, and unblock. Delete the old rows after a safe period.

**How do you delete a tenant's data when they leave?**
Mark the tenant **OFFBOARDING** so the gateway blocks it. Offer an export. Then delete by `tenant_id` from every store (databases, caches, search, object storage prefix, queues). For a silo, delete the whole stack. *(extra)* Encrypting each tenant's data with its own key makes this stronger: destroy the key and any copies left in backups can't be read ("crypto-shredding").

**What about data residency, like EU data staying in the EU?**
Store `region` in the catalog and place the tenant in a cell in that region. The catalog itself only holds routing data, so it can be global. The tenant's business data never leaves its regional cell.

**Can our support engineers see a tenant's data?**
Only through an audited "break-glass" flow: the engineer requests access to one tenant, someone approves it, they get short-lived credentials scoped to that tenant, and everything is logged. Some enterprise customers will ask to approve this themselves.

**How do you restore one pooled tenant from a backup without rolling back everyone?**
Restore the backup to a separate database, then copy just that tenant's rows back. Since every key starts with `tenant_id`, that's a clean selection. It's slower than restoring a silo, which is one reason enterprises pay for silos.

**How do we analyse usage across all tenants?**
Stream changes into a separate analytics warehouse. Keep `tenant_id` on every row there too, and restrict who can query it. Never let product features read across tenants.

**How do per-tenant encryption keys work?** *(extra)*
Each tenant gets its own data key from a key management service (AWS KMS, Azure Key Vault). Enterprise tenants can bring their own key, which they can revoke. Data is encrypted with the tenant's key, so even a leak of raw storage doesn't expose other tenants. Cache decrypted keys briefly to avoid a KMS call per request.

**Should one user be able to belong to several tenants?**
Often yes (consultants, agencies). The user signs in once, picks a tenant, and gets a token for that tenant only. Switching tenant means getting a new token, so a single token never spans two tenants.

---

### What is Expected at Each Level?

**Mid-level (E4).** Mostly breadth. A clear idea of what a tenant is, the tenant id coming from the token (not the request), shared tables with a `tenant_id` column, and per-tenant rate limiting. Knowing that a database per tenant exists and why it's expensive. It's fine if the interviewer drives the deep dives.

**Senior (E5).** Move quickly through the high-level design, then go deep on **at least two** of: the silo, pool and bridge trade-off with a tiered answer, defence-in-depth isolation (row-level security, scoped credentials, tenant-prefixed keys), noisy neighbour controls beyond the gateway, and routing through a tenant catalog. Explain the trade-offs in cost terms.

**Staff+ (E6+).** Go deep on **three or more** areas and raise operational problems before being asked: migrations across many databases with expand and contract and waves, moving tenants between pool and silo, cells and shuffle sharding to limit blast radius, metering correctness, and offboarding. Connect technical choices to the business: tiers exist because silos cost money, and isolation guarantees are part of the sales contract.

---

### Common Mistakes

- Taking the tenant id from the URL or request body and trusting it.
- Picking one isolation model for everyone instead of choosing per tier.
- Proposing a database per tenant for 100k mostly-free tenants without doing the cost maths.
- Relying only on developers remembering `WHERE tenant_id = ?`, with no database-level safety net.
- Cache keys, file paths or search indexes without the tenant in them.
- Only a global rate limit, so one tenant's flood gets everyone throttled.
- Ignoring background jobs and heavy queries when talking about noisy neighbours.
- Hashing tenants straight to shards, so you can't move a single big tenant.
- Running schema migrations on every tenant at once with no versions, waves or rollback plan.
- Counting usage with a synchronous database update per request.

---

### Real-World Trivia *(extra)*

Nice to drop in at senior or staff level. Don't build your answer around it.

- **Salesforce** runs a famously pooled model: huge shared databases where every row carries an `OrgID`, and each customer's custom objects and fields are stored as metadata rather than real tables.
- **AWS** describes the silo, pool and bridge models in its SaaS whitepapers, and uses shuffle sharding in services like Route 53 to limit how many customers one bad actor can affect.
- PostgreSQL added **row-level security** in version 9.5 (2016). The Citus extension distributes PostgreSQL tables by `tenant_id`, which is a common way to scale the pool model.

[Back to index](#index)

---

## 15. Design a News Feed (Facebook-style) <a id="topic-news-feed"></a>

> Based on the [Hello Interview FB News Feed breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/fb-news-feed), with extra material from [ByteByteGo's news feed chapter](https://bytebytego.com/courses/system-design-interview/design-a-news-feed-system) and [TechPrep](https://www.techprep.app/system-design/high-level-design/news-feed/solution). Video walkthroughs: [Hello Interview](https://youtu.be/NxmJPEgq8zM) and [a second walkthrough](https://www.youtube.com/watch?v=gbysuvl2TZo). Short version: [15-news-feed-recap.md](15-news-feed-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Medium

---

### Understanding the Problem

**What is a News Feed?** Facebook made the News Feed famous: a scrolling list of recent posts from the people in your social graph. Instagram's home feed and the Twitter/X timeline are the same idea.

This is the classic **fan-out** problem. One post has to show up in many feeds, and one feed is built from many people's posts. To keep things simple we'll treat relationships as one-way **follows** (like Instagram or Twitter), not two-way **friendships** (like early Facebook). A friendship is just two follows anyway.

#### Functional Requirements

**Core requirements**

1. Users should be able to create posts.
2. Users should be able to follow (or friend) other people.
3. Users should be able to view a feed of posts from the people they follow, newest first (reverse chronological order).
4. Users should be able to page through their feed.

**Below the line (out of scope)**

- Liking and commenting on posts.
- Private posts or posts with restricted visibility.

We assume users are already logged in and the backend knows their user ID from the session or JWT.

*(extra)* Good clarifying questions to ask up front (most come from ByteByteGo's version of the problem):

- Mobile, web or both? Both. It doesn't change the backend much.
- Ranked feed or plain newest-first? Newest first. Ranking is a whole ML problem on its own.
- Is there a cap on friends or follows? Facebook caps friends at 5,000. Here we're told "unlimited", which is what makes the problem interesting.
- Text only, or images and video too? Media is allowed, but it lives in blob storage behind a CDN. The feed only stores references.

#### Non-Functional Requirements

**Core requirements**

1. The system should be **highly available**, and we'll choose availability over consistency. A post can take **up to 1 minute** to show up in followers' feeds (eventual consistency).
2. Posting and loading the feed should be **fast: under 500 ms**.
3. The system should handle a **massive number of users: 2 billion**.
4. Users can follow an **unlimited** number of people, and be followed by an unlimited number of people.

Putting numbers on these matters. "Fast" could mean 5 ms or 2 seconds, and those lead to completely different designs. The 1-minute staleness budget is the one we'll lean on hardest: it's what lets us do work in the background.

Here's how it might look on the whiteboard:

```text
Functional Requirements          Non-Functional Requirements
1. Create Posts                  * Posts visible in < 1 minute (eventually consistent)
2. Follow people                 * Posting and viewing posts < 500ms
3. View feed                     * Massive number of users 2b
4. Page through feed             * Unlimited followers/follows
```

#### Back-of-the-envelope numbers *(extra)*

These are illustrative. The goal is to see where the load is.

- Say **1 billion** of the 2 billion users are active each day, and each opens their feed about **10 times**. That's about **10 billion feed reads a day**, or **~115k reads per second** on average, and several times that at peak.
- Posting is much rarer. If one in five active users posts once a day, that's **~200 million posts a day**, or **~2,300 posts per second**.
- So reads outnumber writes by roughly **50 to 1**. This is a read-heavy system, and that's the hint to do work at write time so reads are cheap.
- If the average user has a few hundred followers, every post turns into a few hundred feed updates. That's hundreds of thousands of small feed writes per second. Fine for a fleet of workers, but not something to do inside the request that creates the post.

---

### The Set Up

#### Planning the Approach

The hard part of this problem is fan-out: people who follow a huge number of accounts, and accounts with a huge number of followers. We want to get through the basic requirements quickly so we have time to go deep on that. As with most product-style questions, building one functional requirement at a time gives the interview a natural shape.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

#### Core Entities

The entities here are simple. The one thing worth calling out is that we make the relationship between users its own entity.

1. **User**: anyone using the system.
2. **Follow**: a one-way link saying "user A follows user B".
3. **Post**: something a user published. Any user can post, and the post shows up in the feeds of everyone who follows them.

A short list like this is enough in the interview. Just check the interviewer agrees with it before moving on.

##### Data model *(extra)*

If the interviewer wants columns, this matches the tables we'll draw later:

```text
posts            (id PK, creatorId, content, createdAt)
  Post GSI       (creatorId PK, createdAt SK)          -- "posts by this user, newest first"
follow           (userFollowing PK, userFollowed SK, createdAt, precomputed)
  Follow GSI     (userFollowed PK, userFollowing SK)   -- "who follows this user"
precomputedFeed  (userId PK, createdAt SK, postId)     -- added in Deep Dive 1
```

#### API

**Create a post.** We leave `content` as an open object so it can hold text, links, media references or anything else later.

```text
POST /posts -> { postId }
Body: { content: { ... } }
```

The auth token goes in a header. We mention that and move on unless the interviewer wants more.

**Follow someone.** The logged-in user (from the JWT) follows the user with this `id`.

```text
PUT /users/:id/follow -> 200 OK
Body: { }
```

We use `PUT` because following is a yes/no state. Calling it twice has the same effect as calling it once, so a double-click doesn't cause an error or a duplicate row. Unfollowing (out of scope) would be a `DELETE` on the same URL.

**Get the feed, one page at a time.**

```text
GET /feed?pageSize={size}&cursor={timestamp?} -> { items: Post[], nextCursor }
```

The feed is newest first, so as you scroll you're moving back in time. The **cursor** is just the timestamp of the oldest post you've seen so far. The next page is "the next `pageSize` posts older than this timestamp". The first request has no cursor.

> **Spend your time where it's interesting.** Especially at senior level, don't burn minutes on the exact shape of a Post. Saying "I'll come back to this if there's time" shows you can tell the hard parts from the easy ones.

*(extra)* Why a cursor and not `?page=3`? With page numbers, new posts arriving at the top shift everything down, so you'd see duplicates on the next page. A cursor anchored to a timestamp doesn't move.

---

### High-Level Design

We'll build this up one requirement at a time.

#### 1) Users can create posts

We start as simply as possible. Posts need to be saved and readable by ID.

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
    subgraph DB["DynamoDB"]
        POSTS["Posts<br/>- id<br/>- content<br/>- creatorId<br/>- createdAt"]
    end
    C --> GW
    GW --> PS
    PS --> POSTS
```

The components we need:

1. **Client**: the web or mobile app.
2. **API Gateway / Load Balancer**: the front door. It routes requests and spreads load across servers.
3. **Post Service**: creates posts. It holds no state of its own, it just writes to the database, so we can scale it by adding more servers behind the load balancer.
4. **DynamoDB**: any key-value store works here. DynamoDB is simple and can handle huge throughput, as long as the load is spread evenly across its partitions. Keep that "as long as" in mind, it comes back in Deep Dive 3.

How it works:

1. The user writes a post. The app calls `POST /posts`.
2. The API Gateway forwards the request to one of the Post Service servers.
3. The Post Service saves the post in the Posts table and returns the new `postId`.

#### 2) Users can follow people

Following creates a link between two users. Lots of users follow lots of users, so this is a many-to-many relationship, which is a graph. You could reach for a graph database like Neo4j, but we don't need one.

Graph databases shine when you walk the graph several steps, like "friends of friends" or recommendations. We only ever ask one-step questions, so a key-value table is enough, and we avoid awkward questions like "how do you scale Neo4j?"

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
    subgraph DB["DynamoDB"]
        POSTS["Posts<br/>- id<br/>- content<br/>- creatorId<br/>- createdAt"]
        FOLLOW["Follow<br/>- userFollowing (PK)<br/>- userFollowed (SK)<br/>- createdAt"]
        FGSI["Follow GSI<br/>- userFollowed (PK)<br/>- userFollowing (SK)"]
    end
    C --> GW
    GW --> PS
    GW --> FS
    PS --> POSTS
    FS --> FOLLOW
    FOLLOW -.-> FGSI
```

The **Follow** table stores one row per follow. The partition key is the follower (`userFollowing`) and the sort key is the person being followed (`userFollowed`). We also add a **Global Secondary Index (GSI)** that flips them around. A GSI is DynamoDB's way of keeping a second copy of the table sorted by different keys, so we can query it from the other direction.

That gives us every query we need:

- **Does A follow B?** Look up partition `A` and sort key `B`. One direct lookup.
- **Who does A follow?** Read all rows in partition `A`. A range query.
- **Who follows B?** Read all rows in partition `B` of the GSI. Also a range query.

How it works:

1. The user taps follow. The app calls `PUT /users/:id/follow`.
2. The API Gateway forwards it to the **Follow Service**.
3. The Follow Service writes the row to the Follow table. DynamoDB keeps the GSI up to date for us.

AWS usually recommends putting everything in one DynamoDB table ("single-table design"). Separate tables are easier to explain in an interview and totally fine.

#### 3) Users can view a feed of posts from people they follow

Building a feed boils down to three steps:

1. Find everyone the user follows.
2. Get the recent posts from each of them.
3. Sort all those posts by time and return them.

We add a **Feed Service** for this. It's read-heavy and its query patterns look nothing like the Post or Follow services, so it deserves its own service.

There's one gap. The Posts table is keyed by post ID, so we can't quickly ask "give me this user's posts, newest first". We fix that with a **Post GSI**: partition key `creatorId`, sort key `createdAt`.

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
    subgraph DB["DynamoDB"]
        POSTS["Posts<br/>- id (PK)<br/>- content<br/>- creatorId<br/>- createdAt"]
        PGSI["Post GSI<br/>- creatorId (PK)<br/>- createdAt (SK)"]
        FOLLOW["Follow<br/>- userFollowing (PK)<br/>- userFollowed (SK)<br/>- createdAt"]
        FGSI["Follow GSI<br/>- userFollowed (PK)<br/>- userFollowing (SK)"]
    end
    C --> GW
    GW --> PS
    GW --> FS
    GW --> FD
    PS --> POSTS
    POSTS -.-> PGSI
    FS --> FOLLOW
    FOLLOW -.-> FGSI
    FD --> FOLLOW
    FD --> PGSI
```

How it works:

1. The app calls `GET /feed`. The API Gateway sends it to the Feed Service.
2. The Feed Service reads the Follow table to get everyone the user follows.
3. For each of them, it reads their newest posts from the Post GSI.
4. It merges all those posts, sorts them newest first, and returns the top `pageSize`.

This works, but you should be hearing alarm bells, and the interviewer expects you to say so out loud:

1. The user might follow a lot of people.
2. Each of those people might have a lot of posts.
3. So the pile of posts we have to sort could be enormous.

A good line to use: "I know this won't scale. I'll get the naive version working end to end first, then fix the scaling problems in the deep dives." A very common way to fail this interview is getting stuck on one scaling problem before the design is complete. Cover the breadth first, then go deep.

#### 4) Users can page through their feed

We want infinite scroll. To serve the next page we need to know where the user stopped, and that's easy to describe: the timestamp of the oldest post they've seen. That's our cursor.

The Post GSI is already sorted by `createdAt`, so we can ask it directly for posts older than the cursor. The diagram doesn't change. Only step 2 of the feed logic does:

1. Find everyone the user follows.
2. Get their posts **that are older than the cursor timestamp**.
3. Sort them by time and return one page, plus the new cursor (the timestamp of the last post on this page).

We now have a working system, as long as nobody follows too many people, nobody has too many followers, and nobody posts too much. Time to fix that.

---

### Potential Deep Dives

#### 1) How do we handle users who follow a huge number of people?

If someone follows 10,000 accounts, loading their feed means one big query on the Follow table, and then up to 10,000 queries on the Post GSI, all before we can even start sorting. One incoming request turns into thousands of database requests.

This is called **fan-out on read**: the work spreads out at the moment someone reads. Picture it like this: Alice opens the app, and only then do we go and ask each of the 10,000 people she follows "anything new?" Ten or a hundred calls per request is normal. Thousands, with a 500 ms budget, is not.

##### Bad solution: build the feed on every read

**Approach.** This is what our high-level design does. For every feed request, read the Follow table, query the Post GSI for each followed user, merge and sort.

**Challenges.** Latency grows with the number of people you follow. Heavy followers get slow feeds, and we hammer the database with thousands of queries per page view.

##### Great solution: precompute the feed (fan-out on write)

**Approach.** Flip it around. Instead of building the feed when it's read, build it when posts are written. This is **fan-out on write**. Using the same example: when Bob posts, we immediately drop his post ID into the feed of every one of his followers, including Alice. When Alice opens the app, her feed is already sitting there.

We add a **PrecomputedFeed** table, keyed by `userId`. Each entry holds the user's most recent post IDs in newest-first order, capped at a small number like **200**. We only store IDs to keep it small, and we only ever look it up by user ID, so it needs no extra indexes.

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
    subgraph DB["DynamoDB"]
        POSTS["Posts<br/>- id (PK)<br/>- content<br/>- creatorId<br/>- createdAt"]
        PGSI["Post GSI<br/>- creatorId (PK)<br/>- createdAt (SK)"]
        FOLLOW["Follow<br/>- userFollowing (PK)<br/>- userFollowed (SK)<br/>- createdAt"]
        FGSI["Follow GSI<br/>- userFollowed (PK)<br/>- userFollowing (SK)"]
        PF["PrecomputedFeed<br/>- userId (PK)<br/>- createdAt (SK)<br/>- postId"]
    end
    C --> GW
    GW --> PS
    GW --> FS
    GW --> FD
    PS --> POSTS
    POSTS -.-> PGSI
    FS --> FOLLOW
    FOLLOW -.-> FGSI
    FD --> PF
    FD --> PGSI
```

Quick storage check. A post ID is about 10 bytes, so 200 of them is about **2 KB per user**. Times 2 billion users is about **4 TB**. That's very reasonable today. Another useful sanity check is cost per user: 2 KB costs a tiny fraction of a cent per month, while Facebook earns something like $100 a year from a US user.

What if someone scrolls past 200 posts? Almost nobody does (try going 30 pages deep on Google). If they do, we fall back to the naive approach for older posts. The 200 can be tuned up or down depending on cost.

It's also fair to ask the interviewer: "Can we change the product here?" Facebook caps friends at 5,000. Will someone following 100,000 accounts really notice if posts show up a couple of minutes late? Real systems often limit follows or give these heavy users a slightly different experience.

**Challenges.** Reads are now fast, but we've moved the work to writes. When someone with millions of followers posts, we have to update millions of feeds. That's the next deep dive.

#### 2) How do we handle users with a huge number of followers?

This is the **celebrity problem**. Fan-out on write is cheap when you have 300 followers: one post means 300 small writes. But when an account with 90 million followers posts, one post means 90 million writes. The good news: our requirements give us up to 1 minute to get the post into feeds, so this doesn't have to happen inside the request.

##### Bad solution: write to every feed from the Post Service

**Approach.** When a post is created, the Post Service looks up all the followers and writes the post into each of their feeds right away.

**Challenges.** It just doesn't work for big accounts. One server can't open enough connections or finish millions of writes within the time we have. And even if it could, the load would be wildly uneven: one Post Service server grinding through millions of writes while the server next to it sits idle. That makes the fleet hard to size and scale.

##### Good solution: async feed workers behind a queue

**Approach.** Since we can tolerate some delay, we put the fan-out work on a **queue** and let a fleet of **Feed Workers** process it. Any queue with at-least-once delivery that scales well will do. Amazon SQS is a good fit.

When a post is created, the Post Service drops a message with the post ID and creator ID onto the queue. A worker picks it up, looks up all of the creator's followers (using the Follow GSI), and adds the post to the front of each follower's precomputed feed.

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
    W1["Feed Workers"]
    W2["Feed Workers"]
    W3["Feed Workers"]
    subgraph DB["DynamoDB"]
        POSTS["Posts<br/>- id (PK)<br/>- content<br/>- creatorId<br/>- createdAt"]
        PGSI["Post GSI<br/>- creatorId (PK)<br/>- createdAt (SK)"]
        FOLLOW["Follow<br/>- userFollowing (PK)<br/>- userFollowed (SK)<br/>- createdAt"]
        FGSI["Follow GSI<br/>- userFollowed (PK)<br/>- userFollowing (SK)"]
        PF["PrecomputedFeed<br/>- userId (PK)<br/>- createdAt (SK)<br/>- postId"]
    end
    C --> GW
    GW --> PS
    GW --> FS
    GW --> FD
    PS --> POSTS
    PS -->|"Post Create"| Q
    Q --> W1
    Q --> W2
    Q --> W3
    W1 --> FGSI
    W1 --> PF
    W2 --> PF
    W3 --> PF
    FS --> FOLLOW
    FD --> PF
    FD --> PGSI
```

**Challenges.** The workers need enormous throughput. Small accounts are easy, a few hundred writes each. Mega accounts with millions of followers are a lot of work. Messages also aren't equal: "fan out to 1 million followers" is a thousand times more work than "fan out to 1,000". We may need to split big jobs into smaller chunks.

*(extra)* Splitting is easy: the first worker pages through the follower list and enqueues one message per batch of, say, 1,000 followers. Because the queue is at-least-once, a message may be processed twice, so writing a post into a feed must be safe to repeat. Using the post ID as part of the feed row's key does that for free.

##### Great solution: async workers plus a hybrid feed

**Approach.** Keep the queue and workers, but be smart about **which** accounts we fan out on write.

For accounts with a huge following (think Justin Bieber, 90+ million followers), we **don't** precompute. We add a `precomputed` flag to the Follow table, set to false for follows of these big accounts. Workers skip those follows when fanning out.

On the read side, the Feed Service loads the user's precomputed feed and then **merges in** the recent posts from the few big accounts they follow that weren't precomputed. Those are cheap to fetch: a handful of Post GSI queries, and those posts are very likely already cached (see Deep Dive 3).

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
    W1["Feed Workers"]
    W2["Feed Workers"]
    W3["Feed Workers"]
    subgraph DB["DynamoDB"]
        POSTS["Posts<br/>- id (PK)<br/>- content<br/>- creatorId<br/>- createdAt"]
        PGSI["Post GSI<br/>- creatorId (PK)<br/>- createdAt (SK)"]
        FOLLOW["Follow<br/>- userFollowing (PK)<br/>- userFollowed (SK)<br/>- createdAt<br/>- precomputed"]
        FGSI["Follow GSI<br/>- userFollowed (PK)<br/>- userFollowing (SK)"]
        PF["PrecomputedFeed<br/>- userId (PK)<br/>- createdAt (SK)<br/>- postId"]
    end
    C --> GW
    GW --> PS
    GW --> FS
    GW --> FD
    PS --> POSTS
    PS -->|"Post Create"| Q
    Q --> W1
    Q --> W2
    Q --> W3
    W1 --> FGSI
    W1 --> PF
    W2 --> PF
    W3 --> PF
    FS --> FOLLOW
    FD --> PF
    FD --> FOLLOW
    FD -->|"merge posts from<br/>non-precomputed follows"| PGSI
```

So we choose fan-out on write or fan-out on read **per account**, and most users get a little of both. That's a great principle to say out loud: you rarely need one answer for everything. Handle the common case one way, the extreme case another, and combine them.

**Challenges.** Merging at read time means more work in the Feed Service. We tune the follower threshold above which an account is skipped by the workers to balance write cost against read cost.

*(extra)* ByteByteGo describes the same idea in its own words: a "push model" (fan-out on write) for normal users and a "pull model" (fan-out on read) for celebrities. It also points out a second benefit of pulling: we don't waste work precomputing feeds for **inactive users** who rarely log in.

#### 3) How do we handle uneven reads of posts?

So far the Feed Service reads post content straight from the Posts table. Most posts get read for a few days and then never again. But a post from a huge account can get a flood of reads in its first few hours.

Remember the catch with DynamoDB: it scales well **if the load is spread evenly** across keys. Under the hood it's still real machines. If post 1 gets 500 reads per second and posts 2 to 1,000 get none, the partition holding post 1 gets hammered. That's a **hot key**. Luckily posts are almost never edited, which makes them easy to cache.

##### Good solution: a distributed (sharded) post cache

**Approach.** Put a cache between the readers and the Posts table. Since posts rarely change, give them a long time-to-live (TTL) and let the cache evict the least recently used posts (LRU). If the cache can hold most recent posts, nearly all reads stop at the cache. With N cache hosts of M memory each, it holds N times M worth of posts.

When a post is **edited** (not created), we invalidate its cache entry.

We'll use Redis, keyed by post ID, so posts spread evenly across the cache cluster.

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
    W1["Feed Workers"]
    W2["Feed Workers"]
    W3["Feed Workers"]
    PC[("Post Cache<br/>Redis")]
    subgraph DB["DynamoDB"]
        POSTS["Posts<br/>- id (PK)<br/>- content<br/>- creatorId<br/>- createdAt"]
        PGSI["Post GSI<br/>- creatorId (PK)<br/>- createdAt (SK)"]
        FOLLOW["Follow<br/>- userFollowing (PK)<br/>- userFollowed (SK)<br/>- createdAt"]
        FGSI["Follow GSI<br/>- userFollowed (PK)<br/>- userFollowing (SK)"]
        PF["PrecomputedFeed<br/>- userId (PK)<br/>- createdAt (SK)<br/>- postId"]
    end
    C --> GW
    GW --> PS
    GW --> FS
    GW --> FD
    PS --> POSTS
    PS -->|"Post Create"| Q
    Q --> W1
    Q --> W2
    Q --> W3
    W1 --> PF
    W2 --> PF
    W3 --> PF
    FS --> FOLLOW
    FD --> PF
    FD --> PC
    PC --> POSTS
```

**Challenges.** The cache has **the same hot key problem** as the table. In a sharded cache, each post lives on exactly one node. The unlucky node that holds one or two viral posts gets most of the traffic, while the rest sit mostly idle. That makes it hard to scale.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    S1[("Main<br/>(0-100)")]
    S2[("Main<br/>(101-200)")]
    S3[("Main<br/>(201-300)")]
    C ==>|"viral post"| S1
    C --> S2
    C --> S3
```

##### Great solution: a redundant (replicated) post cache

**Approach.** Still a cache with a long TTL and LRU eviction. The difference is **how** we spread it. Instead of sharding (each post on exactly one node), we run several **independent copies** of the cache, and any copy can serve any post. A load balancer spreads requests across them, and the copies don't need to talk to each other.

Now a viral post's reads are split across all N copies instead of landing on one shard. We get N times the throughput for any hot key, with no coordination.

The cost is a few more cache misses. For a brand-new viral post, each of the N copies misses once, so the database sees N reads instead of 1. But N reads is nothing compared to the millions we'd see without a cache.

**Challenges.** Every copy holds the same posts, so in total we can cache fewer distinct posts than with sharding. That's acceptable: the copies hold the popular posts, and DynamoDB can handle the long tail of less popular ones without trouble.

*(extra)* A common middle ground in production: shard the cache normally, but detect hot keys and replicate only those to several nodes, or keep a tiny in-process cache on each Feed Service host for the hottest few hundred posts.

---

### Final Design

After applying the "Great" solutions, the whiteboard should look roughly like this:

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
    W1["Feed Workers"]
    W2["Feed Workers"]
    W3["Feed Workers"]
    PC1[("Post Cache")]
    PC2[("Post Cache")]
    PC3[("Post Cache<br/>Redis")]
    subgraph DB["DynamoDB"]
        POSTS["Posts<br/>- id (PK)<br/>- content<br/>- creatorId<br/>- createdAt"]
        PGSI["Post GSI<br/>- creatorId (PK)<br/>- createdAt (SK)"]
        FOLLOW["Follow<br/>- userFollowing (PK)<br/>- userFollowed (SK)<br/>- createdAt"]
        FGSI["Follow GSI<br/>- userFollowed (PK)<br/>- userFollowing (SK)"]
        PF["PrecomputedFeed<br/>- userId (PK)<br/>- createdAt (SK)<br/>- postId"]
    end
    C --> GW
    GW --> PS
    GW --> FS
    GW --> FD
    PS --> POSTS
    PS -->|"Post Create"| Q
    Q --> W1
    Q --> W2
    Q --> W3
    W1 --> PF
    W2 --> PF
    W3 --> PF
    FS --> FOLLOW
    FD --> PF
    FD --> PGSI
    FD --> PC1
    FD --> PC2
    FD --> PC3
    PC1 --> POSTS
    PC2 --> POSTS
    PC3 --> POSTS
```

| Component | What it does |
|---|---|
| API Gateway / Load Balancer | Routing, authentication, spreading load across stateless services |
| Post Service | Saves new posts and puts a "Post Create" message on the queue |
| Follow Service | Writes follow rows. The Follow GSI answers "who follows this user?" |
| Feed Service | Reads the precomputed feed, merges in posts from big accounts, loads post content from the cache, returns one page |
| Queue (SQS) | Holds fan-out jobs so post creation stays fast. At-least-once delivery |
| Feed Workers | Look up a creator's followers and add the post to each follower's precomputed feed. Skip big accounts |
| Post Cache (Redis, replicated) | Several independent copies so viral posts are spread across all of them. Long TTL, LRU eviction |
| DynamoDB | Posts (+ Post GSI by creator and time), Follow (+ Follow GSI reversed), PrecomputedFeed (~200 post IDs per user) |

#### The whole flow, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant A as Author App
    participant PS as Post Service
    participant Q as Queue
    participant W as Feed Workers
    participant DB as DynamoDB
    participant R as Reader App
    participant FD as Feed Service
    participant PC as Post Cache
    A->>PS: POST /posts (content)
    PS->>DB: save post
    PS->>Q: Post Create (postId, creatorId)
    PS-->>A: postId
    Q->>W: pick up job
    W->>DB: read followers from Follow GSI
    alt creator is a normal account
        W->>DB: add postId to each follower PrecomputedFeed
    else creator is a big account
        W->>W: skip, followers will pull at read time
    end
    R->>FD: GET /feed (cursor)
    FD->>DB: read PrecomputedFeed for this user
    FD->>DB: read recent posts of big accounts from Post GSI
    FD->>FD: merge and sort newest first, cut to pageSize
    FD->>PC: get post contents by id
    PC-->>FD: posts (misses filled from DynamoDB)
    FD-->>R: items and nextCursor
```

---

### More Follow-up Questions *(extra)*

**What happens to the precomputed feed when someone follows a new account?**
Their old posts aren't in your feed yet. The Follow Service can drop a small "backfill" job on the queue that pulls the new account's latest posts and merges them into your feed. Or skip it: new posts will show up from now on, and most products are fine with that.

**And when someone unfollows, or a post is deleted?**
Simplest answer: filter at read time. The Feed Service drops posts whose author you no longer follow, or that are marked deleted, when it builds the page. A background job can clean up the stored feed later. That's much cheaper than trying to remove a post from millions of feeds right away.

**How do you return a "full" post, with author name and photo, not just an ID?**
The feed only stores IDs. The Feed Service "hydrates" them: it fetches post content from the Post Cache and author details from a User Cache, then builds the response. ByteByteGo draws exactly this, with separate post and user caches.

**Where do images and videos go?**
In blob storage like S3, served through a CDN. The post only stores URLs. The feed never touches the media bytes.

**Should the precomputed feed live in DynamoDB or Redis?**
Both work. Hello Interview keeps it in DynamoDB. ByteByteGo keeps it in a **news feed cache** (for example a Redis list or sorted set per user, trimmed to a few hundred IDs). Redis is faster, but it's memory, so you cap it hard and rebuild from the database if it's lost.

**How do followers find out there's something new?**
A Notification Service can send push notifications for important posts, or the app can poll lightly and show a "new posts" pill at the top. We don't need real-time delivery, the requirement is under 1 minute.

**What if the interviewer wants a ranked feed instead of newest first?**
Keep the same pipeline to gather candidates (precomputed feed plus big accounts), then add a ranking step that scores maybe a few hundred candidates with a model before cutting to a page. The cursor then can't be a plain timestamp. It becomes an opaque token that remembers the ranked list.

**How do you stop spam posting?**
Rate-limit posts per user at the API Gateway. ByteByteGo calls this out as one of the web tier's main jobs.

**How do you handle likes and comment counts?** (if moved above the line)
Keep counters in a separate fast store (Redis counters) and update them asynchronously. ByteByteGo's cache layout has separate layers for the feed, content, the social graph, user actions and counters.

---

### What is Expected at Each Level?

**Mid-level (E4).** Mostly breadth (about 80% breadth, 20% depth). Clear API endpoints and data model, and a working high-level design that meets the requirements. Some of the "good" solutions are a bonus, but nobody expects every scaling edge case. It's fine if the interviewer drives the later part.

**Senior (E5).** About 60% breadth, 40% depth. Move quickly through the high-level design and spend real time on **at least two** deep dives. You should know the fan-out options cold (on read, on write, hybrid), bring up the fan-out and hot-spot problems yourself, and explain trade-offs in scalability, performance and maintainability.

**Staff+ (E6+).** About 40% breadth, 60% depth. Likely covers **all** the deep dives, and maybe some new ones. Raise problems before you're asked, talk about performance tuning, and draw on real experience with the technologies. The interviewer should only need to focus the discussion, not steer it.

---

### Common Mistakes

- Getting stuck on one scaling problem before the basic design works end to end.
- Building every feed on read and not noticing it falls over when someone follows thousands of accounts.
- Fan-out on write for everyone, with no plan for the account with 90 million followers.
- Doing the fan-out inside the post request instead of in the background, even though we have a 1-minute budget.
- Storing whole posts in each feed instead of just IDs.
- Adding a cache and calling it done, without noticing the cache has the same hot key problem.
- Reaching for a graph database when one-step follow lookups are all we need.
- Page numbers instead of a cursor for an infinite-scroll feed.
- *(extra)* Sending the `userId` in the request body instead of taking it from the JWT.

---

### Real-World Trivia *(extra)*

Nice to drop in at senior or staff level. Don't build your answer around it.

- Facebook caps personal profiles at **5,000 friends**. Bigger audiences have to use Pages or the follow feature.
- Twitter famously moved from pure fan-out on read to fan-out on write for timelines, then added the hybrid "don't fan out celebrities" approach.
- Facebook's social graph lives in **TAO**, a graph-aware caching layer on top of MySQL, rather than in a general-purpose graph database.

[Back to index](#index)

---

## 16. Design a Notification System <a id="topic-notification-system"></a>

> Based on the [Interview With Bunny notification system breakdown](https://www.interviewwithbunny.com/systemdesign/15) and the [video walkthrough](https://youtu.be/Yv9q8d11Y7k). Short version: [16-notification-system-recap.md](16-notification-system-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Medium

---

### Understanding the Problem

**What is a notification system?** It's a shared platform that other products call when they want to tell a user something. An order was confirmed, a parcel shipped, here's your login code, here's this week's sale. The platform picks the right channel (email, SMS, push or in-app), fills in the message, respects what the user has opted into, and makes sure it actually gets sent.

The callers are **client services**, like an Amazon order service or an Uber trip service. The people who receive the message are **end users**. Keep those two apart, because they show up separately in the API and the data model.

#### Functional Requirements

Start by agreeing on what we're building. Here the "users" of the API are mostly other services, so the requirements read as "Clients should be able to..." plus one or two things end users need.

**Core requirements**

1. Clients should be able to send a notification to a user over one or more channels: **email, SMS, push and in-app**.
2. Clients should be able to create, update and manage **templates** with placeholders, so the content can change per message.
3. Users should be able to set **preferences** per channel and per type (promotional, transactional, alerts), and the system must honour them.
4. Clients should be able to send a notification **right away or schedule it** for later.
5. Clients should be able to **track the delivery status** of each notification, and the business should get **reporting** on top of that.

**Below the line (out of scope)**

- Building the email, SMS or push delivery networks ourselves. We use providers such as SendGrid, Twilio, FCM and APNs.
- A full marketing campaign tool (audience building, A/B test dashboards). We only support sending bulk messages, which we cover in a deep dive.
- Rich analytics like open and click rates beyond the basic counters. The source lists these as a later feature.
- The in-app inbox UI on the phone.

The source also lists retries with backoff and bulk sends with rate limiting as features. We treat them as deep dives, since they're really about reliability and scale.

*(extra)* Good clarifying questions to ask up front:

- Who calls us? Internal services, each identified by a client id and an API key. Not end users directly.
- Is this one company or many tenants? Assume many client apps (the source draws "Amazon/Uber"). That's why preferences are keyed by client and the client's own user id.
- Do we generate the content, or do callers send ready-made text? Callers send a template id and variables. We render.

#### Non-Functional Requirements

**Core requirements**

1. The system should handle **1M+ notifications per minute** at peak, like Black Friday or a breaking news alert.
2. The system should favour **availability over consistency**. It's fine if the delivery status shown is a few seconds behind.
3. The system should deliver **high-priority notifications (like OTPs) in near real time**, within about 10 seconds. Promotional messages can wait.
4. The system should guarantee **at-least-once delivery**. No notification is ever silently lost, and failed sends are retried.

**Below the line (out of scope)**

- Legal compliance in depth (GDPR, CAN-SPAM unsubscribe links, TCPA SMS opt-in). We'll mention where it touches the design.
- Monitoring, alerting and dashboards for the ops team.
- Multi-region failover.

*(extra)* One nuance worth saying out loud: "at-least-once" means we may occasionally try to send the same message twice. The user should still see it only once. That's the job of idempotency, which we design for in the deep dives.

#### Back-of-the-envelope numbers *(extra)*

You don't need to be precise. The point is to find the bottleneck.

- **1M notifications a minute is about 17k per second.** Many requests ask for two or three channels, so the number of actual sends can be 30k to 50k per second.
- If that peak rate ran all day, we'd create about 1.5 billion notification rows a day. At roughly 1 KB each, that's well over a terabyte a day. In practice the average is far lower, but it tells us the notifications table must be partitioned by time and old data moved out. The source partitions it monthly and keeps 6 months.
- The providers are the real ceiling. The source quotes example limits of about **100 SMS/s on a Twilio account, 50 emails/s on a basic SendGrid plan and 10k pushes/s on FCM**. We can accept 17k requests a second, but we can't push them all out that fast. So we need a buffer, rate limiting and bulk APIs.

So the hard parts aren't taking in requests. They are not losing anything, not sending duplicates, getting OTPs past a flood of marketing mail, and staying under provider limits.

---

### The Set Up

#### Planning the Approach

We'll build the design one functional requirement at a time. Once each one works, we use the non-functional requirements (scale, latency for OTPs, no lost messages) to choose the deep dives.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

#### Core Entities

A short list is enough to start. We'll add columns as we need them.

1. **User + Client**: the client is the app calling us (Amazon, Uber). The user is the person being notified. We store their email, phone number and device tokens for push (one per phone, tablet or browser).
2. **NotificationPreferences**: what the user has agreed to receive. Which channels are on, which types are on, and a do-not-disturb switch.
3. **NotificationContent**: one notification. The recipient, template, channel, variables, priority, status and an optional scheduled time.
4. **Template**: the reusable message with placeholders like `{{name}}`. It belongs to a channel, has a subject for email, and is versioned.
5. **DeliveryStatus**: what happened when we handed the message to a provider. Which provider, the provider's message id, status, timestamps, error and retry count.

##### Data model

The source goes as far as a schema. Here is a trimmed version.

```text
notifications       (notification_id PK, client_id, user_id, external_user_id,
                     template_id, channel: EMAIL | SMS | PUSH | INAPP,
                     payload jsonb, priority: high | normal | low,
                     status: PENDING | SCHEDULED | SENT | DELIVERED | FAILED | CANCELLED,
                     scheduled_at, created_at, metadata jsonb)
templates           (template_id, version, name, channel, subject, body,
                     variables jsonb, is_active, created_at)      PK (template_id, version)
user_preferences    (client_id, external_user_id, channels jsonb, types jsonb,
                     do_not_disturb, updated_at)                  PK (client_id, external_user_id)
delivery_status     (delivery_id PK, notification_id, channel, provider,
                     provider_message_id, status, sent_at, delivered_at,
                     error_message, retry_count)
```

A few details that pay off later:

- One row per channel. A request for email and push becomes two notification rows, so each channel succeeds or fails on its own.
- Templates are **never edited in place**. An update creates a new version. That gives an audit trail of exactly what was sent, easy rollback, and A/B tests between versions.
- `delivery_status` is indexed on `provider_message_id`, because provider callbacks only tell us their id, not ours.
- `external_user_id` is the client's own id for the user. Clients don't need to learn our internal ids.

#### API

**Send a notification.** The client names a template, a recipient and the variables. Channels, priority and a scheduled time are optional. We return a `notificationId` straight away and do the sending in the background.

```text
POST /api/v1/notifications -> { notificationId, status }
Body: { templateId, recipientId, variables, channels?, priority?, scheduledAt? }
```

**Check delivery status.**

```text
GET /api/v1/notifications/{notificationId}/status -> DeliveryStatus
```

**Manage templates.** Normal CRUD. Reading a template asks for a specific version.

```text
POST /api/v1/templates -> Template
Body: { name, channel, subject?, body, variables[] }

GET /api/v1/templates                          -> Template[]  (paginated)
GET /api/v1/templates/{templateId}/{version}   -> Template
```

**Update user preferences.**

```text
PUT /api/v1/preferences -> Success/Error
Body: { externalUserId, preferences: { email: true, sms: false, inApp: true } }
```

> **Don't trust the caller for identity.** The `clientId` should come from the API key or JWT that the gateway checks, not from the body. Otherwise one client could read or change another client's users. *(extra)*

*(extra)* Ask clients to send an **idempotency key** with `POST /notifications` (for example `orderId + "order_confirmation"`). If their call times out and they retry, we return the existing notification instead of sending a second email.

---

### High-Level Design

We'll build this up one requirement at a time.

#### 1) Clients can send a notification over one or more channels

The simplest version: a client calls us, we work out the channel and hand the message to the matching provider.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CL["Clients<br/>(Amazon/Uber)"]
    GW["API Gateway & Load Balancer<br/>- authentication & authorization<br/>- rate limiting<br/>- routing (round-robin)"]
    NS["Notification Svc<br/>- Validates the request<br/>- Picks the channels"]
    NP["Notification Provider<br/>(Email/inApp/SMS)<br/>- Talks to the 3rd party"]
    EXT["3rd Party Providers<br/>- SendGrid / AmazonSES<br/>- Twilio / MSG91<br/>- FCM / APNS"]
    DEV["End User<br/>(inbox, phone, app)"]
    CL --> GW
    GW -->|"sendNotification()"| NS
    NS --> NP
    NP --> EXT
    EXT -.->|"email, SMS, push"| DEV
```

The components we need:

1. **Clients**: the services that want to notify someone, like an order service.
2. **API Gateway & Load Balancer**: the front door. It checks the API key or token, rate-limits each client (the source marks this as important), and spreads requests across Notification Svc instances.
3. **Notification Svc**: the orchestrator. For now it validates the request and decides which channels to use.
4. **Notification Provider**: wraps the outside providers so the rest of our system doesn't care whether email goes through SendGrid or Amazon SES.
5. **3rd party providers**: SendGrid or Amazon SES for email, Twilio or MSG91 for SMS, FCM for Android and web push, APNs for iOS push.

How it works:

1. The order service calls `POST /api/v1/notifications` with the recipient, channels and message data.
2. The gateway authenticates the client, rate-limits it and forwards the request.
3. The Notification Svc checks the request and, for each channel, calls the Notification Provider.
4. The provider layer calls the third party, which delivers the email, SMS or push to the user.

This works for a demo. But the content is hard-coded, nothing is saved, and if a provider is slow the client waits. We'll fix those one by one.

#### 2) Clients can create and manage templates

Product teams don't want to send raw text in every call. They want "order_confirmation" with a name and an order number dropped in. So we add a template service.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CL["Clients<br/>(Amazon/Uber)"]
    GW["API Gateway & Load Balancer<br/>- authentication & authorization<br/>- rate limiting<br/>- routing"]
    TS["Template Svc<br/>- CRUD on templates<br/>- Manages versions"]
    TDB[("Template DB<br/>- Postgres<br/>- template_id, version<br/>- channel, subject, body<br/>- variables, is_active")]
    NS["Notification Svc<br/>- Fetches template<br/>- Checks variables<br/>- Renders content"]
    NP["Notification Provider<br/>(Email/inApp/SMS)"]
    CL --> GW
    GW -->|"createTemplate()"| TS
    GW -->|"sendNotification()"| NS
    TS --> TDB
    NS -->|"read template"| TS
    NS --> NP
```

How it works:

1. A team creates a template with `POST /api/v1/templates`. For example a subject of "Order {{order_id}} confirmed" and a body of "Hi {{name}}, ...". The Template Svc saves it as version 1.
2. Updating it saves version 2. Version 1 stays as it was.
3. When a send request comes in, the Notification Svc asks the Template Svc for the active version of that template.
4. It checks that every required variable is present. If `name` is missing, it returns a 400 with a clear message rather than sending "Hi {{name}}".
5. It fills in the placeholders and passes the finished subject and body on to the provider.

#### 3) Users can set preferences, and we honour them

A user who turned off SMS must never get an SMS. Someone who opted out of promotions should still get their password reset. So we need preferences per channel and per type.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CL["Clients<br/>(Amazon/Uber)"]
    GW["API Gateway & Load Balancer<br/>- authentication & authorization<br/>- rate limiting<br/>- routing"]
    TS["Template Svc<br/>- CRUD on templates"]
    TDB[("Template DB")]
    UPS["User Preference Svc<br/>- CRUD on preferences"]
    UPDB[("UserPref DB<br/>- Postgres<br/>- client_id, external_user_id<br/>- channels, types<br/>- do_not_disturb")]
    NS["Notification Svc<br/>- Renders template<br/>- Checks preferences<br/>- Drops opted-out channels"]
    NP["Notification Provider<br/>(Email/inApp/SMS)"]
    CL --> GW
    GW -->|"createTemplate()"| TS
    GW -->|"updatePreferences()"| UPS
    GW -->|"sendNotification()"| NS
    TS --> TDB
    UPS --> UPDB
    NS -->|"read template"| TS
    NS -->|"read preferences"| UPDB
    NS --> NP
```

How it works:

1. The user changes their settings in the client's app. The client calls `PUT /api/v1/preferences`, and the User Preference Svc saves them under `(client_id, external_user_id)`.
2. On every send, the Notification Svc reads the user's preferences.
3. It removes any channel the user turned off. If email is off, email is skipped.
4. It checks the type. If promotions are off and this is a promotion, the whole notification is dropped. If do-not-disturb is on, everything is held back.
5. Whatever channels are left go to the provider.

Reading the database on every single send won't last at 17k a second. We'll put a cache in front of it in the deep dives.

#### 4) Clients can send now or schedule for later

So far the client waits while we call SendGrid. That's slow, and a provider outage would fail the client's request. We also have nowhere to keep scheduled messages. Time to save every notification and send it in the background.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CL["Clients<br/>(Amazon/Uber)"]
    GW["API Gateway & Load Balancer"]
    NS["Notification Svc<br/>- Renders template<br/>- Checks preferences<br/>- Saves notification"]
    NDB[("Notifications DB<br/>- Postgres<br/>- status, priority<br/>- scheduled_at")]
    SCH["Scheduler<br/>- Finds due SCHEDULED rows"]
    Q[["Notification Queue<br/>(Kafka)"]]
    SMS["SMS Svc Provider"]
    EM["Email Svc Provider"]
    IA["inAPP Svc Provider"]
    TW["Twilio/MSG91"]
    SG["SendGrid/AmazonSES"]
    FA["FCM/APNS"]
    DEV["End User"]
    CL --> GW
    GW -->|"sendNotification()"| NS
    NS -->|"write PENDING or SCHEDULED"| NDB
    NS -->|"send now"| Q
    SCH -->|"poll status, scheduled_at"| NDB
    SCH -->|"when due"| Q
    Q --> SMS
    Q --> EM
    Q --> IA
    SMS --> TW
    EM --> SG
    IA --> FA
    TW -.->|"SMS"| DEV
    SG -.->|"email"| DEV
    FA -.->|"push"| DEV
```

New pieces:

1. **Notifications DB**: one row per notification per channel, with its status. The source uses Postgres.
2. **Notification Queue (Kafka)**: a durable buffer between "we accepted it" and "we sent it". If SendGrid is down for a minute, messages wait in Kafka instead of failing.
3. **Channel provider services**: the single Notification Provider box is split into an **SMS Svc Provider**, an **Email Svc Provider** and an **inAPP Svc Provider** (push and in-app through FCM/APNs). Each one reads its channel from the queue and scales on its own.
4. **Scheduler** *(extra)*: the source stores `scheduled_at` with a `SCHEDULED` status and indexes `(status, scheduled_at)`, but doesn't name the job that wakes them up. A small job that regularly picks up rows that are now due and puts them on the queue is the simplest way.

How it works:

1. The client sends a request. The Notification Svc renders it and checks preferences as before.
2. It saves a row per channel. With no `scheduledAt` the status is **PENDING**. With a future time it's **SCHEDULED**.
3. It returns the `notificationId` to the client right away. The client no longer waits for providers.
4. Immediate notifications go onto the Notification Queue.
5. For scheduled ones, the Scheduler finds rows whose time has come and puts them on the queue.
6. The channel service for that message picks it up, calls its provider, and the user gets it.

*(extra)* A client can cancel a scheduled notification by setting its status to **CANCELLED**. The Scheduler skips cancelled rows.

There's a gap here: we write to the database and then publish to Kafka as two separate steps. If we crash in between, a notification is saved but never sent. That's deep dive 1.

#### 5) Clients can track delivery status, and we report on it

A provider accepting a message isn't the same as the user getting it. SendGrid replies "202 Accepted" and only later tells us if the email landed, bounced or was marked as spam. We need to capture those updates.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CL["Clients<br/>(Amazon/Uber)"]
    GW["API Gateway & Load Balancer"]
    NS["Notification Svc<br/>- Saves notification<br/>- Serves status"]
    NDB[("Notifications DB<br/>- notifications<br/>- delivery_status")]
    Q[["Notification Queue<br/>(Kafka)"]]
    PRV["SMS / Email / inAPP<br/>Svc Providers<br/>- Send via 3rd party<br/>- Record SENT"]
    EXT["Twilio, SendGrid,<br/>FCM/APNS"]
    WH["Webhook Handler<br/>- Receives provider callbacks"]
    DK[["Kafka<br/>(delivery_status)"]]
    DC["Dlvy Cons<br/>- Updates status<br/>- Emits events"]
    BQ[("Notification Evnt<br/>(BQ)<br/>- delivery events for analytics")]
    RS["Reporting Svc<br/>- Sent, delivered,<br/>failed counts"]
    CL --> GW
    GW -->|"getStatus()"| NS
    GW -->|"getReports()"| RS
    NS --> NDB
    NS --> Q
    Q --> PRV
    PRV --> EXT
    PRV -->|"SENT + provider id"| DK
    EXT -->|"delivered, bounced"| WH
    WH --> DK
    DK --> DC
    DC -->|"update status"| NDB
    DC --> BQ
    RS -->|"read"| BQ
```

New pieces:

1. **Kafka (delivery_status)**: a topic that carries every status change.
2. **Dlvy Cons** (delivery consumer): reads that topic, updates the notification and delivery rows, and writes an event for analytics.
3. **Notification Evnt (BQ)**: an analytics store (BigQuery in the source drawing) that holds the stream of delivery events.
4. **Reporting Svc**: answers questions like "how many order emails were delivered yesterday" and "what's our SMS failure rate".
5. **Webhook Handler**: the endpoint providers call back, such as `POST /webhooks/sendgrid` or `POST /webhooks/twilio`.

How it works:

1. The Email Svc Provider sends the email. SendGrid answers "accepted" with its own message id, say `msg_abc123`.
2. The provider service publishes a **SENT** event with that id. The Dlvy Cons marks the notification SENT and inserts a `delivery_status` row holding the provider name and `msg_abc123`.
3. Later, SendGrid calls our webhook: "msg_abc123 delivered". The handler puts that on the delivery_status topic.
4. The Dlvy Cons looks up the row by `provider_message_id` and sets it to **DELIVERED**. A bounce or invalid number sets it to **FAILED** with the reason.
5. Every change is also written to Notification Evnt, which the Reporting Svc reads for dashboards.
6. A client calling `GET /notifications/{id}/status` gets the latest state from the Notifications DB.

Why a topic instead of writing straight to the database? Webhooks arrive in bursts. A big campaign can trigger millions of "delivered" callbacks in minutes. The handler replies 200 right away and the consumer works through them at its own pace, writing in batches.

---

### Potential Deep Dives

Now we use the non-functional requirements to harden the design. At mid-level the interviewer may lead here. At senior and above, you should raise these yourself. The source calls out deep dive 1 as the question interviewers almost always ask.

#### 1) How do we make sure no notification is ever lost?

Our current flow writes a row to Postgres, then publishes to Kafka. These are two different systems, and we can't update both in one step. This is called the **dual write problem**.

##### Bad solution: write to the database, then publish to Kafka

**Approach.** Save the notification, then publish it. If the publish fails, log an error.

**Challenges.** If the service crashes after the database commit but before the publish, the notification sits as PENDING forever and is never sent. Flip the order (publish first, then save) and the opposite happens: Kafka has a message with no row behind it, so the status can't be tracked and the consumer may not find what it needs. Either way, some notifications quietly disappear.

##### Good solution: save first, plus a sweeper for stuck rows *(extra)*

**Approach.** Save the row as PENDING and publish. A background job regularly looks for rows that have been PENDING for too long and publishes them again.

**Challenges.** It works, but "too long" is a guess. Set it short and you republish messages that were simply slow, creating duplicates. Set it long and stuck messages wait minutes, which is useless for an OTP. And the sweeper scans the large main table.

##### Great solution: the transactional outbox pattern

**Approach.** Inside **one database transaction**, insert the notification row and also insert a row into a small `notifications_outbox` table. Both commit together or neither does. We never publish to Kafka from the request path.

A separate **CDC / Publisher** process then moves outbox rows into Kafka. (CDC, change data capture, means reading new rows as they are written.) It reads unpublished rows in batches, publishes each one, then marks it published.

```sql
BEGIN;
INSERT INTO notifications (notification_id, user_id, template_id, channel,
                           payload, status, priority, created_at)
VALUES ('NOTIF789', 'user123', 'order_confirmation', 'EMAIL',
        '{...}', 'PENDING', 'high', now());
INSERT INTO notifications_outbox (outbox_id, notification_id, event_type, payload, published)
VALUES ('OB1', 'NOTIF789', 'notification.created', '{...}', false);
COMMIT;

-- the publisher, polling every ~100 ms
SELECT * FROM notifications_outbox
 WHERE published = false
 ORDER BY created_at
 LIMIT 1000;
-- publish each to Kafka, then:
UPDATE notifications_outbox SET published = true, published_at = now() WHERE outbox_id = 'OB1';
```

If the database commit succeeded, the message is guaranteed to reach Kafka eventually. If Kafka is down, the rows stay unpublished and the next poll tries again.

**Challenges.** The publisher can crash after publishing but before marking the row. On restart, it publishes the same message again. So the outbox gives us **at-least-once**, not exactly-once. That's fine as long as consumers can handle duplicates (next deep dive). Polling also adds a little delay and load. *(extra)* Tools like Debezium read the database's change log instead of polling, which removes both.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    NS["Notification Svc"]
    subgraph PG["Postgres (one transaction)"]
        N["Notifications<br/>- status PENDING"]
        OB["Notification Outbox<br/>- published = false"]
    end
    CDC["CDC / Publisher<br/>- Polls unpublished rows<br/>- Marks them published"]
    Q[["Notification Queue<br/>(Kafka)"]]
    NS -->|"write both"| PG
    CDC -->|"read outbox"| OB
    CDC -->|"publish"| Q
```

#### 2) How do we avoid sending the same message twice?

At-least-once means duplicates. The outbox can republish, and Kafka redelivers a message if a consumer crashes before committing its offset. Without protection, the user gets five copies of the same email.

##### Bad solution: trust the queue

**Approach.** Assume each message arrives once and send whatever comes in.

**Challenges.** Consumers restart all the time (deploys, scaling, crashes). Every restart can replay the last few messages. Users notice duplicate SMS and OTPs immediately.

##### Great solution: idempotent consumers

**Approach.** Before sending, the consumer checks whether this notification has already been sent on this channel:

```sql
SELECT COUNT(*) FROM delivery_status
 WHERE notification_id = 'NOTIF789' AND channel = 'EMAIL';
-- 0 = send it, otherwise skip
```

If a row exists, it skips the message and commits the offset. "At-least-once delivery plus idempotent consumers" is how we get the effect of exactly-once for the user.

**Challenges.** A check followed by a send isn't atomic. Two consumers could both see zero at the same moment. *(extra)* Close the gap by inserting a "sending" row first with a unique constraint on `(notification_id, channel)` and only sending if the insert succeeded, and by passing our `notification_id` to providers that accept an idempotency key. There is still a tiny window where we crash right after the provider accepted but before we record it. That's the one case where a rare duplicate is accepted.

#### 3) How do OTPs get through when a big campaign is running?

A marketing team queues 5 million promotional emails. A minute later a user asks for a login code. If both are in the same queue, the OTP waits behind millions of promotions, and the user gives up.

##### Bad solution: one queue for everything

**Approach.** All notifications go on one topic, processed in order.

**Challenges.** First in, first out. Urgent messages wait behind bulk ones. Kafka has no way to jump the line inside a topic.

##### Good solution: a priority field on each message *(extra)*

**Approach.** Tag each message with a priority and have consumers process high-priority ones first.

**Challenges.** Consumers still read a Kafka partition in order, so they'd have to read past millions of low-priority messages to find the urgent one. Priority inside one log doesn't really work.

##### Great solution: separate topics per priority and channel

**Approach.** The CDC publisher picks a topic from the priority and the channel. Each topic has its own consumer group, so urgent topics get dedicated workers that are never busy with promotions.

| Topic | What goes there | Target |
|---|---|---|
| `notifications.critical.{channel}` | OTPs, security and fraud alerts | Immediately, under 10 s |
| `notifications.standard.{channel}` | Order confirmations, shipping updates, receipts | Within ~5 min |
| `notifications.promotional.{channel}` | Marketing email, newsletters | Within ~30 min, rate limited |
| `notifications.bulk.{channel}` | Large campaigns (100k+ recipients) | Low priority, rate limited |
| `notifications.retry` | Failed sends waiting for another try | Backoff (see deep dive 5) |
| `notifications.dlq` | Sends that failed every retry | Manual investigation |

The source suggests worker counts in the order of 20 for critical, 30 for standard, 10 for promotional and 5 for bulk. The exact numbers don't matter. What matters is that a flood in one topic can't starve another.

**OTPs get their own path.** A dedicated **OTP Svc** generates a 6-digit code and stores it in Redis with a 5-minute expiry:

```text
SET otp:user123:login "123456" EX 300
```

It then sends a notification with priority `critical`, which lands on `notifications.critical.sms`. OTPs skip the normal rate limiter (or get their own larger bucket), because a user is staring at the login screen. When the user types the code, we compare it with the Redis value. If the key has expired, we ask them to request a new one.

**Challenges.** More topics to manage, and capacity planning per topic. If the critical consumers are idle most of the time, that's wasted capacity. It's a fair price for OTPs that always arrive.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CDC["CDC / Publisher<br/>- Picks topic by<br/>priority + channel"]
    QC[["notifications.critical.*"]]
    QS[["notifications.standard.*"]]
    QP[["notifications.promotional.*"]]
    QB[["notifications.bulk.*"]]
    WC["Critical consumers<br/>- Dedicated, no waiting"]
    WS["Standard consumers"]
    WP["Promo + bulk consumers<br/>- Rate limited"]
    OTP["OTP Svc<br/>- Generates code<br/>- Redis, 5 min TTL"]
    OTP -->|"priority critical"| CDC
    CDC --> QC
    CDC --> QS
    CDC --> QP
    CDC --> QB
    QC --> WC
    QS --> WS
    QP --> WP
    QB --> WP
```

#### 4) How do we stay under provider rate limits?

Providers cap how fast we can send. Go over and they return 429 (too many requests), or throttle or even suspend the account. We might have dozens of email workers, all sharing one SendGrid account.

##### Bad solution: send as fast as we can

**Approach.** Each consumer calls the provider as soon as it has a message.

**Challenges.** During a campaign we blow past the limit, get a wall of 429s, and those failures flood our retry topic. Urgent messages get rejected along with promotions.

##### Good solution: a limiter inside each worker *(extra)*

**Approach.** Each worker allows itself a share of the limit, for example 50 per second split across 10 workers is 5 each.

**Challenges.** The shares are wrong as soon as we add or remove workers, which autoscaling does constantly. Some workers sit idle while others are throttled.

##### Great solution: a shared token bucket in Redis

**Approach.** A **token bucket** is a counter that refills at a steady rate. Each send takes one token. If the bucket is empty, you wait. We keep one bucket per provider in Redis, such as `rate_limit:email:sendgrid`, with a capacity and refill rate that match the provider's limit. A small Lua script does "check and take a token" in one atomic step, so many workers can share it safely.

If the bucket is empty, the consumer slows down. That's **backpressure**: messages simply wait in Kafka, which can hold millions of them, and the lag grows until the provider has room again.

On top of that:

- **Multiple providers.** Use SendGrid as primary and Amazon SES as a fallback, or split traffic between them. Two accounts means double the capacity.
- **Circuit breaker.** If a provider's failure rate goes above a threshold (the source suggests 50%), stop calling it for a while and send everything to the fallback.
- **Bulk APIs.** SendGrid can take up to 1,000 recipients in one call. For campaigns this cuts API calls by about 1000 times.
- **Priority.** Critical messages bypass the shared bucket or get a separate one, so a campaign can't eat the OTP budget.

**Challenges.** Every send now makes a Redis call, and Redis becomes something we must keep up. If a provider is the real bottleneck, rate limiting only makes the wait orderly. It doesn't make it shorter. For that you need a higher plan or more providers.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    Q[["Notification Queue<br/>(Kafka)"]]
    EM["Email Svc Provider<br/>- Takes a token<br/>before each send"]
    RL[("Rate Limiter<br/>- Redis token bucket<br/>- rate_limit:email:sendgrid")]
    SG["SendGrid<br/>(primary)"]
    SES["AmazonSES<br/>(fallback)"]
    Q --> EM
    EM -->|"take token"| RL
    EM --> SG
    EM -->|"circuit open"| SES
```

#### 5) What happens when a send fails?

Some failures are temporary: a timeout, a 429, a network error. Some are permanent: the email address doesn't exist, the phone number is invalid, or the app was uninstalled. We should retry the first kind and never the second.

##### Bad solution: retry straight away in a loop

**Approach.** If the call fails, try again immediately, a few times.

**Challenges.** If the provider is overloaded, hammering it makes things worse. And while one worker loops on a failing message, everything behind it on that partition waits.

##### Good solution: retry with backoff inside the consumer *(extra)*

**Approach.** Sleep 1 second, then 2, then 4, and so on before each retry.

**Challenges.** Better for the provider, but the worker is still blocked, so the partition stalls. A long outage would freeze the whole topic.

##### Great solution: a retry topic with exponential backoff and a dead letter queue

**Approach.** When a temporary failure happens, the consumer publishes the message to `notifications.retry` with a `retry_count` and the time it's next due, then moves on. A retry consumer resends each message when it's due, waiting longer each time: **1 minute, then 5, then 15**. That's at most 3 retries over about 30 minutes.

After the third failure, the message goes to a **dead letter queue** (`notifications.dlq`), a parking lot for messages that keep failing, and the ops team gets an alert.

Permanent failures are never retried. We mark the row **FAILED** with the reason:

- Email bounced with "550 user not found", or the phone number is invalid.
- The user unsubscribed in the meantime.
- APNs returns **410 Gone** or FCM says the token is invalid. The app was uninstalled, so we also **delete that device token** to avoid trying it again.

**Challenges.** Kafka doesn't support delayed delivery natively, so the retry consumer has to hold messages until they're due. *(extra)* A common trick is one topic per delay (`retry.1m`, `retry.5m`, `retry.15m`), where the consumer just pauses until the head message is due. Also, retrying an OTP after 15 minutes is pointless since the code has expired. Critical messages should have shorter retries, or fall back to another channel.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    PRV["SMS / Email / inAPP<br/>Svc Providers"]
    RT[["notifications.retry<br/>- 1 min, 5 min, 15 min"]]
    RC["Retry consumer<br/>- Resends when due<br/>- Counts attempts"]
    DLQ[["notifications.dlq<br/>- After 3 failures<br/>- Alerts ops"]]
    NDB[("Notifications DB<br/>- FAILED + reason")]
    PRV -->|"temporary failure"| RT
    RT --> RC
    RC -->|"retry"| PRV
    RC -->|"retry_count 3"| DLQ
    PRV -->|"permanent failure"| NDB
```

#### 6) How do we keep template and preference lookups fast?

Every send needs a template and a preference check. At 17k sends a second, hitting Postgres for both is wasted work, since templates rarely change and preferences change once in a while.

##### Bad solution: read the database every time

**Approach.** Query Template DB and UserPref DB on each send.

**Challenges.** Tens of thousands of identical reads per second on small tables. It adds latency to every send, and a slow database slows the whole pipeline.

##### Good solution: cache in Redis with a TTL

**Approach.** Cache templates as `template:{templateId}:{version}` for an hour and preferences as `user_pref:{userId}` for 24 hours. On a miss, read the database and fill the cache. The source expects around a 95% hit rate for templates.

Templates are safe to cache because each version is **immutable**. A change creates a new version with a new key, so the cache can never serve old content for a version.

**Challenges.** Preferences are not immutable. If a user turns off SMS, the cached copy could say "SMS on" for up to 24 hours. Sending a message someone explicitly opted out of is a bad experience and, for SMS and email, can be a legal problem.

##### Great solution: update the cache from preference change events

**Approach.** When a preference changes, the User Preference Svc publishes an event to a Kafka topic `user_preference`. A **User Pref Consumer** reads it, writes the database and updates the **userpref cache** right away. The provider services read preferences from this cache, so a change takes effect within seconds, while the long TTL still keeps the hit rate high.

**Challenges.** The update is now asynchronous, so there's a short gap of a second or two before the cache catches up. That fits our "availability over consistency" requirement. *(extra)* Checking preferences again in the provider service right before sending also catches the case where a scheduled notification was created days before the user opted out.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    GW["API Gateway & Load Balancer"]
    UPS["User Preference Svc"]
    UK[["Kafka<br/>(topic: user_preference)"]]
    UPC["User Pref Consumer<br/>- Writes DB<br/>- Refreshes cache"]
    UPDB[("UserPref DB<br/>- Postgres")]
    UC[("userpref cache<br/>- Redis, 24h TTL")]
    PRV["SMS / Email / inAPP<br/>Svc Providers"]
    GW -->|"updatePreferences()"| UPS
    UPS --> UK
    UK --> UPC
    UPC --> UPDB
    UPC --> UC
    PRV -->|"check preferences"| UC
```

#### 7) How do we scale to 1M+ notifications a minute?

##### Bad solution: one big database and a fixed number of workers

**Approach.** Bigger Postgres box, a fixed pool of consumers.

**Challenges.** The notifications table grows by up to a billion rows a day, queries slow down, and a fixed pool is either idle most of the time or overwhelmed at peak.

##### Great solution: partition, autoscale and batch

**Approach.**

- **Partition the tables by time.** Notifications by `created_at` (one partition per month, such as `notifications_2026_01`), delivery_status by `sent_at`. Move partitions older than 6 months to S3. Dropping an old partition is instant, unlike deleting billions of rows. The source drawing also marks `client_id` as a partition key, which keeps each client's data together.
- **Autoscale consumers on lag.** If a topic has more than, say, 1,000 unprocessed messages, add consumer instances. With 100 partitions, up to 100 consumers can work in parallel, so throughput grows nearly linearly.
- **Batch bulk campaigns.** Insert campaign rows 1,000 at a time and use provider bulk APIs.
- **Process webhooks asynchronously.** Reply 200 immediately and update delivery_status in batches of around 100 rows.
- **Aggregate reports instead of counting on demand.** Bump Redis counters for live numbers (sent today, delivered per template), and run an hourly job (Spark or Flink in the source) that rolls up delivery_status into the analytics store.

**Challenges.** More moving parts to watch. Autoscaling can't beat provider limits, so at the true peak the queue simply grows and drains when it can. That's expected, and it's why priority topics matter.

---

### Final Design

After applying the "Great" solutions, the whiteboard should look roughly like this:

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CL["Clients<br/>(Amazon/Uber)"]
    GW["API Gateway & Load Balancer<br/>- authentication & authorization<br/>- rate limiting<br/>- routing (round-robin)"]
    TS["Template Svc<br/>- CRUD, versions"]
    TDB[("Template DB<br/>- Postgres<br/>- cached in Redis")]
    NS["Notification Svc<br/>- Fetches + renders template<br/>- Checks preferences<br/>- Writes notification + outbox"]
    OB[("Notifications +<br/>Notification Outbox<br/>- Postgres, one transaction<br/>- partitioned by month")]
    CDC["CDC<br/>- Publishes outbox rows"]
    Q[["Notification Queue (Kafka)<br/>- critical / standard<br/>- promotional / bulk<br/>- retry / dlq"]]
    OTP["OTP Svc<br/>- Code in Redis, 5 min"]
    SMS["SMS Svc Provider"]
    EM["Email Svc Provider"]
    IA["inAPP Svc Provider"]
    RL[("Rate Limiter<br/>- Redis token bucket")]
    TW["Twilio/MSG91"]
    SG["SendGrid/AmazonSES"]
    FA["FCM/APNS"]
    DEV["End User"]
    DK[["Kafka<br/>(delivery_status)"]]
    DC["Dlvy Cons<br/>- Updates status"]
    BQ[("Notification Evnt<br/>(BQ)")]
    RS["Reporting Svc"]
    UPS["User Preference Svc"]
    UK[["Kafka<br/>(user_preference)"]]
    UPC["User Pref Consumer"]
    UPDB[("UserPref DB<br/>- Postgres")]
    UC[("userpref cache<br/>- Redis")]
    CL --> GW
    GW -->|"templates CRUD"| TS
    GW -->|"send, getStatus"| NS
    GW -->|"updatePreferences()"| UPS
    GW -->|"reports"| RS
    TS --> TDB
    NS -->|"read"| TS
    NS -->|"write"| OB
    NS -->|"read"| UC
    CDC -->|"read outbox"| OB
    CDC -->|"publish"| Q
    OTP -->|"critical"| NS
    Q --> SMS
    Q --> EM
    Q --> IA
    SMS --> RL
    EM --> RL
    SMS --> TW
    EM --> SG
    IA --> FA
    TW -.->|"SMS"| DEV
    SG -.->|"email"| DEV
    FA -.->|"push"| DEV
    SMS --> DK
    EM --> DK
    IA --> DK
    DK --> DC
    DC -->|"update status"| OB
    DC --> BQ
    RS -->|"read"| BQ
    UPS --> UK
    UK --> UPC
    UPC --> UPDB
    UPC --> UC
```

| Component | What it does |
|---|---|
| API Gateway & Load Balancer | Authentication and authorization, per-client rate limiting, routing |
| Template Svc + Template DB | Template CRUD with immutable versions. Cached in Redis for an hour |
| User Preference Svc | Accepts preference changes and publishes them to Kafka |
| User Pref Consumer + UserPref DB + userpref cache | Stores preferences and keeps the Redis cache fresh |
| Notification Svc | Fetches and renders the template, checks preferences, writes the notification and the outbox row in one transaction |
| Notifications + Notification Outbox (Postgres) | Source of truth for every notification and its status. Partitioned by month |
| CDC / Publisher | Moves outbox rows into the right Kafka topic. At-least-once |
| Notification Queue (Kafka) | Separate topics per priority and channel, plus retry and dead letter topics |
| OTP Svc | Generates codes, stores them in Redis for 5 minutes, sends as critical |
| SMS / Email / inAPP Svc Providers | Idempotency check, rate limit, call the provider, handle failures and dead tokens |
| Rate Limiter (Redis) | Shared token bucket per provider |
| Twilio/MSG91, SendGrid/AmazonSES, FCM/APNS | The outside delivery networks |
| Kafka (delivery_status) + Dlvy Cons | Collects SENT, DELIVERED and FAILED events from providers and webhooks, updates status |
| Notification Evnt (BQ) + Reporting Svc | Analytics store and the service that reports on it |

#### The whole flow, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant C as Order Service
    participant N as Notification Svc
    participant P as Postgres
    participant X as CDC Publisher
    participant K as Kafka
    participant E as Email Svc Provider
    participant S as SendGrid
    participant D as Dlvy Cons
    C->>N: POST /api/v1/notifications (order_confirmation, user123)
    N->>N: load template, check variables, check preferences, render
    N->>P: insert notification and outbox row in one transaction
    N-->>C: notificationId, status PENDING
    X->>P: read unpublished outbox rows
    X->>K: publish to notifications.standard.email
    X->>P: mark outbox row published
    K->>E: deliver message
    E->>E: idempotency check and take rate limit token
    alt provider accepts
        E->>S: send email
        S-->>E: 202 Accepted with msg_abc123
        E->>K: SENT event on delivery_status
        K->>D: SENT event
        D->>P: status SENT, insert delivery_status row
        S->>D: webhook delivered for msg_abc123 (via handler and Kafka)
        D->>P: status DELIVERED
    else temporary failure
        E->>K: publish to notifications.retry with retry_count 1
    end
```

#### Notification lifecycle *(extra)*

The statuses come from the source. The diagram is ours.

```mermaid
stateDiagram-v2
    [*] --> PENDING: send now
    [*] --> SCHEDULED: scheduledAt in the future
    SCHEDULED --> PENDING: time reached
    SCHEDULED --> CANCELLED: client cancels
    PENDING --> SENT: provider accepted
    PENDING --> FAILED: permanent error or retries used up
    SENT --> DELIVERED: provider confirms
    SENT --> FAILED: bounce or invalid number
    DELIVERED --> [*]
    FAILED --> [*]
    CANCELLED --> [*]
```

---

### More Follow-up Questions *(extra)*

**How does an in-app notification reach a user who has the app open?**
Save it to the user's inbox table so it shows up next time they open the app. If they're online right now, also push it over an open WebSocket or SSE connection. If not, fall back to a push notification.

**A user has a phone, a tablet and a browser. What happens?**
The source sends to every device token the user has and writes one delivery_status row per device. Tokens that come back invalid are removed.

**How do you avoid spamming a user?**
Add frequency caps per user and type, for example at most 3 promotions a day, using a Redis counter that expires daily. Respect quiet hours in the user's time zone by turning promotions sent at night into scheduled ones for the morning. Never apply these to OTPs or security alerts.

**Why Kafka and not SQS or RabbitMQ?**
Kafka handles very high throughput, keeps messages for days so we can replay them, and lets several consumer groups read the same stream. SQS would also work and has built-in delay and dead letter queues, which makes retries easier. Either is a fine answer if you explain the trade-off.

**What about legal rules?**
Promotional emails need an unsubscribe link (CAN-SPAM). SMS needs prior opt-in and a "Reply STOP" line (TCPA). Users can ask for their data to be deleted (GDPR). The preference check is where most of this is enforced.

**How do you test a new template safely?**
Because versions are immutable, you can send 50% of traffic to version 1 and 50% to version 2, compare delivery and click rates, and roll back by marking the old version active again.

**What if a client sends the same request twice?**
Use the client's idempotency key. Store it with a unique index, and return the existing `notificationId` on a repeat.

**SMS is longer than 160 characters?**
It gets split into several parts, and you pay per part. Keep SMS templates short and use a link for details.

---

### What is Expected at Each Level? *(extra)*

The source doesn't break this down by level. This is a reasonable guide in the same spirit as other breakdowns.

**Mid-level (E4).** A clear API, the main entities, and a working design with templates, preferences and a queue between accepting and sending. Knowing that providers can fail and that you need retries. It's fine if the interviewer drives the deep dives.

**Senior (E5).** Move quickly through the high-level design, then go deep on at least two of: the outbox pattern for no lost messages, idempotent consumers, priority topics for OTPs, and provider rate limiting. Explain why at-least-once plus idempotency is the practical target.

**Staff+ (E6+).** Raise the dual write problem before being asked, cover retries with backoff and a dead letter queue, provider failover with circuit breakers, cache freshness for preferences, and data retention through partitioning. Talk about compliance and cost, not just mechanics.

---

### Common Mistakes

- Writing to the database and publishing to Kafka as two separate steps. This loses notifications when the service crashes in between.
- Assuming the queue delivers each message exactly once, with no idempotency check before sending.
- Putting OTPs in the same queue as marketing email, so they wait behind a campaign.
- Ignoring provider rate limits, or rate-limiting inside each worker instead of with a shared counter.
- Retrying permanent failures like bounced emails or uninstalled apps, or retrying in a tight loop.
- Skipping the preference check, or caching preferences so long that opt-outs are ignored.
- Editing templates in place, so you can't tell what content was actually sent.
- Making the client wait while we call SendGrid or Twilio.
- *(extra)* Trusting a `clientId` in the request body instead of the authenticated API key.

[Back to index](#index)

---

## 17. Design an Order Management System <a id="topic-order-management-system"></a>

> There is no Hello Interview breakdown for this exact topic. This walkthrough is put together from well-known industry practice and these references: the Hello Interview [Multi-step Processes pattern](https://www.hellointerview.com/learn/system-design/patterns/multi-step-processes), the Hello Interview [Ticketmaster breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/ticketmaster) (for reservations with a timeout), microservices.io on the [Saga pattern](https://microservices.io/patterns/data/saga.html), the [Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html) and [CQRS](https://microservices.io/patterns/data/cqrs.html), and Stripe's docs on [idempotent requests](https://docs.stripe.com/api/idempotent_requests) and [webhooks](https://docs.stripe.com/webhooks). Short version: [17-order-management-system-recap.md](17-order-management-system-recap.md).
>
> Sections marked *(extra)* are advanced or staff-level bonus material. They cover follow-up questions interviewers like to ask and a few production details.

**Difficulty:** Medium to Hard

---

### Understanding the Problem

**What is an Order Management System?** It's the part of an online store that takes over the moment you hit "Place order". It turns a cart into an order, holds the stock for you, takes your money, hands the order to the warehouse, and tells you where your package is. If something goes wrong, it cancels the order and gives your money back.

Think Amazon, Flipkart or any Shopify store. One client talks to our backend: the **Customer app** (web or mobile). Behind us sit a few systems we don't own: a **payment provider** like Stripe or Adyen, and the **warehouse and carrier** systems that actually ship the box.

#### Functional Requirements

Start by agreeing on what we're building. For a product like this, functional requirements are the "Users should be able to..." statements. Pick the top three or four and clearly park everything else "below the line".

**Core requirements**

1. Customers should be able to place an order for the items in their cart.
2. Customers should be able to pay for the order.
3. Customers should be able to see the status of an order and their order history, as it moves from confirmed to shipped to delivered.
4. Customers should be able to cancel an order before it ships and get a refund.

**Below the line (out of scope)**

- Browsing the catalog, search and the shopping cart itself.
- Pricing rules, coupons and promotions. We assume a Pricing service gives us the final price.
- Returns after delivery. We'll cover them as a follow-up.
- Split shipments from several warehouses.
- Seller-side tooling, like a marketplace where sellers manage their own stock.

Listing a few out-of-scope features shows product sense and gives the interviewer a chance to move something above the line. If nothing comes to mind quickly, don't dwell on it.

*(extra)* Good clarifying questions to ask up front:

- Single seller or a marketplace? Assume a single retailer with a few warehouses.
- Do we take payment at order time, or authorize now and capture at shipping? Assume we authorize and capture at order time to keep it simple, and mention the other option later.
- Are there flash sales or limited drops? Yes. That shapes the inventory deep dive.

#### Non-Functional Requirements

Non-functional requirements are the "The system should..." statements. They describe qualities, not features, and they're what drive the deep dives later.

**Core requirements**

1. The system should **never oversell**. If we have 10 units, at most 10 orders for that item get confirmed. This needs strong consistency on inventory.
2. The system should **never create duplicate orders or charge a customer twice**, even when the client retries, the network times out or a service crashes halfway.
3. The system should be **highly available for placing orders** and handle **flash-sale spikes** of 100x normal traffic on a handful of products.
4. Order status and history should load fast (under 200 ms). It's fine if a status change takes a few seconds to show up there.

**Below the line (out of scope)**

- Fraud detection.
- Tax calculation and invoicing.
- Multi-currency and cross-border rules.
- Monitoring, alerting and CI/CD.

*(extra)* One nuance worth saying out loud: we need strong consistency in exactly two places, **stock counts** and **order and payment state**. Everything else, like order history views, notifications and analytics, can be eventually consistent. Saying this early lets you pick the right tool for each part.

#### Back-of-the-envelope numbers *(extra)*

You don't need to be precise. The point is to find the bottleneck.

- About **10 million orders a day** is only **~120 orders per second** on average, and maybe **1–2k per second** at a normal daily peak. Any decent relational database handles this.
- Order history reads are roughly **10x** the writes. Still small, but it's a different shape of query ("all my orders, newest first").
- A flash sale is the real problem: **1 million people** trying to buy **10,000 units** of one product in the first minute. That's tens of thousands of requests per second hitting **a single inventory row**. The total traffic isn't scary. The hot row is.
- Storage: about 2 KB per order with its items, so 10M a day is **~7 TB a year**. We'll want to archive old orders eventually.

So the design has two halves: a fairly normal, correctness-first order workflow, and a hot-spot problem when everyone wants the same item at once.

---

### The Set Up

#### Planning the Approach

For product-style questions like this, build the design one functional requirement at a time. Once all of them work, use the non-functional requirements to pick the deep dives. Don't optimise before the basic flow works.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

#### Core Entities

A short list is enough to keep us and the interviewer on the same page.

1. **Customer**: the person buying. Name, addresses, contact details.
2. **Product (SKU)**: something we sell. A SKU (stock keeping unit) is one specific sellable variant, like "blue T-shirt, size M".
3. **Inventory**: how many units of a SKU we have, and how many are already held for orders.
4. **Reservation**: a temporary hold on some units for one order. It has an expiry time, so stock isn't held forever if the customer never pays.
5. **Order**: one purchase. It holds the customer, the line items with their prices at the time of purchase, the total, the shipping address and the status.
6. **Payment**: one attempt to charge the customer through the payment provider. Amount, status and the provider's reference.
7. **Shipment**: the package handed to a carrier. Carrier, tracking number and delivery status.

##### Data model *(extra)*

If the interviewer wants columns, this is a reasonable starting point:

```text
orders        (id, customer_id, idempotency_key, status, total_amount, currency,
               shipping_address, version, created_at, updated_at)
               UNIQUE (customer_id, idempotency_key)
order_items   (order_id, sku_id, quantity, unit_price)
inventory     (sku_id, warehouse_id, on_hand, reserved, version)
reservations  (id, order_id, sku_id, quantity, status: HELD | COMMITTED | RELEASED,
               expires_at)
payments      (id, order_id, provider_payment_id UNIQUE, amount, status, created_at)
shipments     (id, order_id, carrier, tracking_number, status)
outbox        (id, aggregate_id, event_type, payload, created_at, published_at NULL)
```

A few details that pay off later:

- `UNIQUE (customer_id, idempotency_key)` stops a double-click from creating two orders.
- `order_items.unit_price` is a copy of the price at checkout. If the catalog price changes tomorrow, old orders don't change.
- `inventory.on_hand - inventory.reserved` is what's still available to sell.
- `version` columns let us do optimistic locking (more in Deep Dive 1).
- The `outbox` table lives in the same database as orders. It's how we publish events safely (Deep Dive 4).

#### API

**Place an order.** The client sends what's in the cart and where to ship it. We get back an Order in `PAYMENT_PENDING` with stock held for it. The client also sends an **idempotency key**: a random ID it generates once per checkout attempt and reuses on every retry, so the server can tell a retry from a new order.

```text
POST /orders -> Order
Headers: Idempotency-Key: <uuid>
Body: { items: [{ skuId, quantity }], shippingAddressId }
```

**Start payment.** Creates a payment with the provider and returns what the client needs to finish paying on the provider's page or widget. Card details never touch our servers.

```text
POST /orders/:orderId/payment -> { paymentId, clientSecret }
```

**Payment webhook.** Not called by our client. The payment provider calls this when a payment succeeds or fails.

```text
POST /webhooks/payments -> 200 OK
Body: provider event (signed)
```

**View one order, and order history.**

```text
GET /orders/:orderId -> Order
GET /orders?cursor={cursor}&limit=20 -> Order[]
```

**Cancel an order.**

```text
POST /orders/:orderId/cancel -> Order
```

> **Don't trust the client.** A common red flag is sending `customerId`, prices or the order total in the request body. Anyone can change those. The customer comes from the session or JWT, and prices come from our Pricing service at checkout. The client only says *which* items and *how many*.

*(extra)* Cancel is a POST to an action rather than a `PATCH { status: "CANCELLED" }`. That's on purpose. The client asks for something to happen, and the server decides if it's allowed from the current state.

---

### High-Level Design

We'll build this up one requirement at a time.

#### 1) Customers can place an order

When the customer hits "Place order", we need to create an order and make sure the items are actually in stock.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CC["Customer Client<br/>(Web/iOS/Android)"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    OS["Order Service<br/>- Handles order creation"]
    PR["Pricing Service<br/>- Final price per item"]
    IS["Inventory Service<br/>- Reserves stock"]
    subgraph DB["DB (PostgreSQL)"]
        ORD["Order<br/>- id<br/>- customerId<br/>- items<br/>- total<br/>- status"]
        INV["Inventory<br/>- skuId<br/>- onHand<br/>- reserved"]
        RES["Reservation<br/>- orderId<br/>- skuId<br/>- qty<br/>- expiresAt"]
    end
    CC --> GW
    GW -->|"placeOrder()"| OS
    OS -->|"get prices"| PR
    OS -->|"reserve(items)"| IS
    OS --> ORD
    IS --> INV
    IS --> RES
```

The components we need:

1. **Customer Client**: the web or mobile app.
2. **API Gateway**: the single front door. It routes requests and handles authentication and rate limiting.
3. **Order Service**: owns orders and their status. It's the main brain of the system.
4. **Pricing Service**: tells us the final price for each item. We treat it as a black box.
5. **Inventory Service**: owns stock counts and reservations.
6. **Database**: a relational database like PostgreSQL. We want transactions and constraints here, because this is money and stock.

How it works:

1. The customer hits "Place order". The app calls `POST /orders` with the items and an idempotency key.
2. The API Gateway authenticates and rate-limits the request, then forwards it to the Order Service.
3. The Order Service checks whether it has already seen this idempotency key. If yes, it returns the existing order.
4. It asks the Pricing Service for current prices and works out the total.
5. It asks the Inventory Service to **reserve** the items. The Inventory Service moves units from "available" to "reserved" and creates a Reservation that expires in about 15 minutes.
6. If the reservation works, the Order Service saves the Order with status `PAYMENT_PENDING` and returns it. If any item is out of stock, nothing is saved and the customer sees "out of stock".

Why reserve instead of just decrementing stock? Because the customer hasn't paid yet. If they walk away, we want those units back on the shelf automatically. It's the same idea as Ticketmaster holding a seat for you for 10 minutes at checkout.

#### 2) Customers can pay for the order

We never handle card numbers ourselves. That's what a payment provider is for, and it keeps us out of most PCI (card security standard) scope.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CC["Customer Client<br/>(Web/iOS/Android)"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    OS["Order Service<br/>- Handles order creation<br/>- Confirms paid orders"]
    IS["Inventory Service<br/>- Reserves stock<br/>- Commits stock on payment"]
    PS["Payment Service<br/>- Creates payments<br/>- Receives webhooks"]
    PSP["3rd Party<br/>Payment Provider<br/>(Stripe, Adyen)"]
    subgraph DB["DB (PostgreSQL)"]
        ORD["Order"]
        INV["Inventory"]
        RES["Reservation"]
        PAY["Payment<br/>- id<br/>- orderId<br/>- providerPaymentId<br/>- amount<br/>- status"]
    end
    CC --> GW
    CC -.->|"enter card details"| PSP
    GW -->|"placeOrder()<br/>startPayment()"| OS
    OS --> PS
    PS -->|"create payment"| PSP
    PSP -.->|"webhook: payment succeeded"| PS
    PS -->|"payment result"| OS
    OS -->|"commit reservation"| IS
    OS --> ORD
    PS --> PAY
    IS --> INV
    IS --> RES
```

One new service and one external system:

1. **Payment Service**: talks to the payment provider, stores Payment records and receives webhooks.
2. **Payment Provider**: Stripe, Adyen or similar. It collects card details and moves the money.

How it works:

1. The app calls `POST /orders/:orderId/payment`.
2. The Order Service checks the order is still `PAYMENT_PENDING` and asks the Payment Service to start a payment for the order total.
3. The Payment Service creates a payment with the provider, passing the order ID as the provider's idempotency key, and saves a Payment row as `PENDING`. It returns a `clientSecret` to the app.
4. The app shows the provider's payment form. The customer enters their card directly with the provider, which may also run a 3-D Secure check (the "confirm in your bank app" step).
5. When the payment goes through, the provider calls our **webhook**. A webhook is just the provider calling an HTTP endpoint on our side to tell us something happened.
6. The Payment Service checks the webhook signature, marks the Payment `SUCCEEDED` and tells the Order Service.
7. The Order Service moves the order to `CONFIRMED` and asks the Inventory Service to **commit** the reservation. Committing turns "reserved" into "sold".

Why a webhook and not just the client saying "I paid"? Because the client can lie, and because the customer might close the tab right after paying. The provider's webhook is the source of truth.

#### 3) Customers can see order status and history

Once an order is confirmed, someone has to ship it. We add a Fulfillment Service that hands the order to the warehouse and listens for shipping updates. We also add notifications so customers don't have to keep refreshing.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CC["Customer Client<br/>(Web/iOS/Android)"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    OS["Order Service<br/>- Handles order creation<br/>- Confirms paid orders<br/>- Updates order status<br/>- Serves order history"]
    FS["Fulfillment Service<br/>- Sends orders to warehouse<br/>- Tracks shipments"]
    WMS["3rd Party<br/>Warehouse & Carrier<br/>Systems"]
    NS["Notification Service<br/>(Email, Push)"]
    subgraph DB["DB (PostgreSQL)"]
        ORD["Order<br/>- id<br/>- customerId<br/>- status"]
        SHP["Shipment<br/>- orderId<br/>- carrier<br/>- trackingNumber<br/>- status"]
    end
    CC --> GW
    GW -->|"getOrder()<br/>listOrders()"| OS
    OS -->|"order confirmed"| FS
    FS -->|"create pick and pack"| WMS
    WMS -.->|"shipped / delivered"| FS
    FS -->|"status update"| OS
    FS --> SHP
    OS --> ORD
    OS --> NS
    NS -.->|"Your order shipped"| CC
```

How it works:

1. When an order becomes `CONFIRMED`, the Order Service tells the Fulfillment Service.
2. The Fulfillment Service sends the order to the warehouse system, which picks and packs it.
3. When the carrier picks up the box, the warehouse or carrier calls back with a tracking number. The Fulfillment Service saves a Shipment and tells the Order Service, which moves the order to `SHIPPED`.
4. Later the carrier reports delivery, and the order moves to `DELIVERED`.
5. On every status change the Order Service asks the Notification Service to send an email or push.
6. The app calls `GET /orders/:orderId` or `GET /orders?cursor=...` to show status and history. For now this reads straight from the orders table, using an index on `(customer_id, created_at)`.

#### 4) Customers can cancel an order and get a refund

No new services. This is mostly about the order's state.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CC["Customer Client<br/>(Web/iOS/Android)"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    OS["Order Service<br/>- Checks if cancel is allowed<br/>- Updates order status"]
    IS["Inventory Service<br/>- Releases stock"]
    PS["Payment Service<br/>- Issues refunds"]
    PSP["3rd Party<br/>Payment Provider"]
    FS["Fulfillment Service<br/>- Stops warehouse pick"]
    DB[("DB<br/>Order, Inventory,<br/>Reservation, Payment")]
    CC --> GW
    GW -->|"cancelOrder()"| OS
    OS -->|"stop if not shipped"| FS
    OS -->|"release stock"| IS
    OS -->|"refund"| PS
    PS -->|"create refund"| PSP
    PSP -.->|"webhook: refund succeeded"| PS
    OS --> DB
    IS --> DB
    PS --> DB
```

How it works:

1. The customer taps cancel. The app calls `POST /orders/:orderId/cancel`.
2. The Order Service looks at the current status:
   - `PAYMENT_PENDING`: nothing was charged. Release the reservation and mark the order `CANCELLED`.
   - `CONFIRMED`: ask the Fulfillment Service to stop the warehouse pick. If it's not too late, release the stock, ask the Payment Service to refund, and mark the order `REFUND_PENDING`.
   - `SHIPPED` or later: too late to cancel. The customer has to use a return instead.
3. When the provider's refund webhook arrives, the order moves to `REFUNDED`.

This design works for a quiet store. But look at what we've glossed over. Two customers can grab the last unit at the same moment. A retry can create a second order. Order, inventory and payment are separate steps across separate services, and any of them can fail halfway. A flash sale would melt the inventory row. That's what the deep dives fix.

---

### Potential Deep Dives

Now we use the non-functional requirements to harden the design. How much you lead here depends on level. At mid-level the interviewer may drive. At senior and staff, you should spot these problems yourself.

#### 1) How do we make sure we never oversell?

We have 1 unit left and two customers hit "Place order" in the same millisecond. Only one of them should get it.

##### Bad solution: read the stock, then write it

**Approach.** The Inventory Service reads `available`, checks it's at least the quantity, and then writes the new value.

```text
available = SELECT on_hand - reserved FROM inventory WHERE sku_id = 'X'   -- both read 1
if available >= 1:
    UPDATE inventory SET reserved = reserved + 1 WHERE sku_id = 'X'       -- both write
```

**Challenges.** This is a classic race. Both requests read 1, both pass the check and both reserve. We just sold 2 units we don't have. Any "check then act" across two separate statements has this problem.

##### Good solution: lock the row

**Approach.** Wrap the read and the write in a transaction and lock the row with `SELECT ... FOR UPDATE`. The second request waits until the first one commits, then reads the updated value and correctly sees 0.

**Challenges.** It's correct, but it's slow under contention. Every buyer of the same SKU queues up behind one row lock. That's fine for normal traffic, and painful in a flash sale. If an order has several items, you also have to lock rows in a consistent order (say, by `sku_id`) to avoid deadlocks.

##### Great solution: conditional decrement plus a reservation with a TTL

**Approach.** Do the check and the write in **one atomic statement**. The database only applies the update if there's still enough stock:

```sql
UPDATE inventory
   SET reserved = reserved + :qty
 WHERE sku_id = :sku AND warehouse_id = :wh
   AND on_hand - reserved >= :qty;      -- 0 rows updated = out of stock
```

If it updates 1 row, we got the stock. If it updates 0 rows, we didn't. No separate read, no race, and the row is only held for the instant of the update.

In the same transaction we insert a **Reservation** with `expires_at = now() + 15 minutes`. Three things can happen to it:

- **Payment succeeds:** commit it. `on_hand` and `reserved` both go down by the quantity. The units are sold.
- **Customer cancels or payment fails:** release it. `reserved` goes down, and the units are available again.
- **Nobody does anything:** a small sweeper job finds expired `HELD` reservations, releases them and cancels the order.

If an update touches several fields that need to be read first (say, moving stock between warehouses), use **optimistic locking** instead: read the row with its `version`, and write `... WHERE version = :readVersion`. If 0 rows change, someone else got there first, so re-read and retry. It's the same idea: let the database reject a stale write instead of holding a lock.

**Challenges.** The sweeper must be safe to run twice and must not race with a payment that arrives one second after expiry. We handle that by making every reservation change conditional too (`... WHERE status = 'HELD'`). And if a payment arrives for an order whose reservation was already released, we try to reserve again. If the stock is gone, we refund automatically. Rare, but it has to be handled.

*(extra)* How long should the hold be? Long enough for 3-D Secure and a slow customer (10–15 minutes is common), short enough that abandoned carts don't lock up stock during a sale. Many stores use a shorter hold during flash sales.

#### 2) How do we avoid duplicate orders and double charges?

A customer double-clicks "Place order". Or the request succeeds but the response is lost on a flaky mobile network, so the app retries. Without care, we create two orders and charge twice.

##### Bad solution: hope the client doesn't retry

**Approach.** Just create an order for every `POST /orders`. Maybe disable the button in the UI after one click.

**Challenges.** Disabling the button helps with double-clicks but does nothing for network retries, load balancer retries or a customer who refreshes the page. Every retry is a new order and maybe a new charge.

##### Good solution: client-generated idempotency key with a unique constraint

**Approach.** The client generates a random **idempotency key** once per checkout attempt and sends it with every retry. We store it on the order with `UNIQUE (customer_id, idempotency_key)`. If the insert fails on that constraint, we load the existing order and return it. The retry gets the same answer as the first call.

**Challenges.** What if the first request is still running when the retry arrives? The retry can't find a finished order yet. And if the first request already reserved stock but crashed before saving the order, the retry might reserve stock again.

##### Great solution: an idempotency record, and idempotency all the way down

**Approach.** Make idempotency a first-class step:

1. At the start of the request, insert an idempotency record `(key, customer_id, request_hash, status = IN_PROGRESS)`. If it already exists:
   - `COMPLETED`: return the saved response.
   - `IN_PROGRESS`: return `409 Conflict` ("still working, try again shortly").
   - Same key but a different `request_hash`: return `422`. Someone reused a key for a different cart, which is a client bug.
2. Do the work. Reservations are tied to the order ID, so redoing them is safe.
3. Save the response on the record and mark it `COMPLETED`, in the same transaction as the order.
4. Expire records after about 24 hours. That's also what Stripe does with its own idempotency keys.

Then carry the idea to every step downstream:

- The Payment Service passes the **order ID** as the idempotency key to the payment provider, so retrying "create payment" never creates a second charge.
- Webhooks are delivered **at least once**, so the same event can arrive twice. We store the provider's event ID with a unique constraint and skip ones we've seen.
- Every status change is conditional on the current state (`UPDATE orders SET status = 'CONFIRMED' WHERE id = :id AND status = 'PAYMENT_PENDING'`). A duplicate event just updates 0 rows.

**Challenges.** It's more code and one more table. But this is money. Every step that can be retried needs to be safe to retry, and that's the whole job.

#### 3) How do we keep order, inventory and payment consistent across services?

Placing an order touches three services, each with its own data: reserve stock, take payment, confirm the order. What if the payment fails after we reserved stock? What if the Order Service crashes after the payment succeeded?

> Anything with several steps across services, waiting on outside systems and needing to undo earlier steps is a strong hint for the **multi-step process** pattern. In microservices this is called a **saga**: a series of local transactions where each step has a matching **compensation** (an "undo" action) to run if a later step fails.

##### Bad solution: one distributed transaction (two-phase commit)

**Approach.** Use two-phase commit (2PC) so that the order, inventory and payment updates all commit together or not at all.

**Challenges.** The payment provider isn't going to join our transaction. 2PC also holds locks across services while waiting on the slowest one, and if the coordinator dies at the wrong moment, those locks stay stuck. Most modern databases and message brokers don't even support it well. It doesn't fit here.

##### Good solution: choreography (services react to each other's events)

**Approach.** No one is in charge. Each service does its step and publishes an event, and the next service reacts:

1. Order Service saves the order and publishes `OrderCreated`.
2. Inventory Service reserves stock and publishes `StockReserved` (or `StockRejected`).
3. Payment Service charges and publishes `PaymentSucceeded` (or `PaymentFailed`).
4. Order Service hears `PaymentSucceeded` and confirms the order. If it hears `PaymentFailed`, it cancels, and the Inventory Service hears `OrderCancelled` and releases the stock.

**Challenges.** It's simple with three steps, and confusing with eight. The flow is spread across services, so nobody can answer "where is order 123 stuck?" without reading every service's logs. Adding a step means changing several services. Cyclic event dependencies creep in.

##### Great solution: orchestration (one place runs the saga)

**Approach.** Put the **Order Service in charge** as the saga orchestrator. It keeps the order's state, tells each service what to do, and decides what happens next. Each step and its compensation:

| Step | Who | Compensation if a later step fails |
|---|---|---|
| Create order (`PAYMENT_PENDING`) | Order Service | Mark order `CANCELLED` |
| Reserve stock | Inventory Service | Release reservation |
| Take payment | Payment Service | Refund |
| Confirm order and commit stock | Order Service, Inventory Service | Cancel and refund (only before shipping) |
| Send to warehouse | Fulfillment Service | Cancel the pick, if not shipped yet |

The orchestrator's state is just the order's status in the database, so if it crashes, another instance picks up where it left off. A timer step, like "cancel if not paid in 15 minutes", is the reservation sweeper from Deep Dive 1.

For bigger flows, a **durable execution** engine like **Temporal** or **AWS Step Functions** does this for you. You write the saga as normal code, and the engine saves progress after every step and replays it after a crash, including timers.

```python
def place_order_saga(order_id):
    reserve_stock(order_id)                       # compensation: release_stock
    try:
        payment = wait_for_payment(order_id, timeout_minutes=15)
        if payment != "SUCCEEDED":
            raise PaymentFailed()
        confirm_order(order_id)
        commit_stock(order_id)
        send_to_warehouse(order_id)
    except (PaymentFailed, Timeout):
        release_stock(order_id)
        cancel_order(order_id)
```

**Challenges.** Two things catch people out:

- **No isolation.** A saga isn't one transaction, so other requests can see the middle states. That's why we have explicit statuses like `PAYMENT_PENDING` and `REFUND_PENDING` instead of pretending it's all or nothing.
- **Compensations must be safe to retry and must eventually succeed.** "Refund" can fail too. We retry it, and if it keeps failing, it goes to a queue for a human to look at.

*(extra)* Not every step can be undone. Once a box is on a truck, you can't "un-ship" it. Put the steps that can't be undone last, after everything that might fail. Saga folks call that the **pivot** step.

#### 4) How do we publish events without losing them?

The Order Service needs to save a status change **and** tell other services about it (Fulfillment, Notifications, the read model). Usually through **Kafka**, a durable log that many consumers can read from.

##### Bad solution: write to the database, then publish to Kafka

**Approach.** Commit the order update, then call `kafka.send(OrderConfirmed)`.

**Challenges.** This is the **dual write** problem. If the service crashes between the two, the order is confirmed but nobody hears about it, so the warehouse never ships it. Flip the order (publish first) and a crash leaves an event for an order that was never saved. There's no way to make two separate systems commit together.

##### Great solution: transactional outbox

**Approach.** Don't publish directly. In the **same database transaction** that changes the order, insert a row into an `outbox` table describing the event. Either both are saved or neither is.

```sql
BEGIN;
UPDATE orders SET status = 'CONFIRMED', version = version + 1
 WHERE id = :id AND status = 'PAYMENT_PENDING';
INSERT INTO outbox (id, aggregate_id, event_type, payload)
VALUES (:eventId, :id, 'OrderConfirmed', :json);
COMMIT;
```

A separate **relay** reads new outbox rows and publishes them to Kafka. Two common ways to build it:

- **Polling:** a small job selects unpublished rows every few hundred milliseconds, sends them and marks them published. Easy to build.
- **Change data capture (CDC):** a tool like **Debezium** reads the database's write-ahead log (its internal change journal) and streams new outbox rows to Kafka. Lower latency and no polling load.

Use the **order ID as the Kafka key**, so all events for one order land on the same partition and stay in order.

**Challenges.** The relay can crash after publishing but before marking the row as sent, so it will publish it again. That means delivery is **at least once**, and every consumer has to handle duplicates, usually by remembering the event IDs it has processed. This is the same idempotency idea from Deep Dive 2. The outbox table also needs regular cleanup.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    OS["Order Service<br/>- Updates order + outbox<br/>in one transaction"]
    ODB[("Order DB<br/>- orders<br/>- outbox")]
    REL["Outbox Relay<br/>- Polling or CDC (Debezium)"]
    K[["Order Events<br/>(Kafka, keyed by orderId)"]]
    FS["Fulfillment Service"]
    NS["Notification Service"]
    RM["Order History Projector"]
    OS --> ODB
    ODB -->|"new outbox rows"| REL
    REL -->|"publish"| K
    K --> FS
    K --> NS
    K --> RM
```

#### 5) How do we survive a flash sale?

1 million people want 10,000 units of a new console at 10:00 sharp. Most of them will be told "sold out". The goal is to tell them quickly and cheaply, while keeping the 10,000 sales correct.

##### Bad solution: let everyone hit the database

**Approach.** Every "Buy" click runs the conditional decrement on the same inventory row.

**Challenges.** That row becomes the bottleneck. Tens of thousands of updates per second fight over one row, latencies shoot up, connections pile up, and the whole order database slows down, which hurts every other product too.

##### Good solution: a virtual waiting room

**Approach.** Put a queue in front of checkout. When the sale opens, users get a place in line and the page says "You're in line, about 3 minutes". We let people through at a rate the backend can handle, say 2,000 per second. Ticketmaster does exactly this for big concerts.

**Challenges.** It protects the backend, but we still let in far more people than we have stock. Most of them reach checkout and then see "sold out", which is a bad experience after waiting.

##### Great solution: a fast in-memory gate, then the real reservation

**Approach.** Combine a few tricks:

1. **Pre-load a counter in Redis** for the hot SKU with the stock we're selling (10,000). Each buy attempt runs one atomic `DECRBY`. Redis does this in memory and handles well over 100k operations per second on a single key. If the result drops below 0, add it back and return "sold out" immediately. The database never sees those requests.
2. Only requests that got a token from Redis go on to the normal checkout, which still runs the **conditional decrement in the database**. The database stays the source of truth. Redis just turns 1 million attempts into about 10,000.
3. **Queue the order creation.** Winners get "you got it, finishing your order" right away. The actual order and reservation are created by workers reading from a queue at a steady rate.
4. **Split the hot row.** If the database row is still too hot, divide the stock into, say, 10 buckets (`sku X, bucket 0..9` with 1,000 units each) and pick a random bucket. That's 10 rows sharing the load instead of one.
5. **Rate limit** per customer at the gateway to stop bots from grabbing everything.

```text
# returns the remaining count, or a negative number if we're sold out
DECRBY stock:sku:PS6 1
# if result < 0:  INCRBY stock:sku:PS6 1  and return "sold out"
```

**Challenges.** Redis and the database can drift. If a winner's order fails later (payment declined, reservation expired), we must put that unit back in Redis too, or we'll undersell. A small job that compares Redis with the database during the sale handles this. Redis can also lose data on a failover. That's acceptable because the database check is still there. The worst case is a few extra customers getting to checkout and seeing "sold out" there.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CC["Customer Client"]
    WR["Waiting Room<br/>- Admits users at a<br/>fixed rate"]
    GW["API Gateway<br/>- per-user rate limit"]
    GATE[("Stock Gate<br/>- Redis<br/>- Atomic DECRBY per hot SKU")]
    Q[["Order Requests<br/>(Kafka / SQS)"]]
    OS["Order Service workers<br/>- Create order<br/>- Reserve stock"]
    DB[("Inventory DB<br/>- Conditional decrement<br/>- Source of truth")]
    CC --> WR
    WR --> GW
    GW -->|"try to take a unit"| GATE
    GW -->|"winners only"| Q
    Q --> OS
    OS --> DB
```

#### 6) How do we serve order history fast?

"My orders" is the page customers open most, and it shows things from several services: items and totals from orders, tracking from shipments, and refund status from payments. Joining all that on every page load is slow, and it puts read traffic on the same database that's taking orders.

##### Bad solution: join across services on every request

**Approach.** For each order on the page, call the Order, Fulfillment and Payment services and stitch the results together.

**Challenges.** It's slow (several calls per order, per page) and fragile (if Fulfillment is down, the whole page fails). It also adds load to the write path exactly when we need it free.

##### Good solution: read replicas

**Approach.** Point reads at replicas of the order database with an index on `(customer_id, created_at DESC)`. Use cursor-based pagination ("orders older than this one") instead of page numbers, so deep pages stay fast.

**Challenges.** It takes load off the primary, but it doesn't fix the cross-service joins. And replicas lag a little, so a customer who just paid might briefly see the old status.

##### Great solution: a separate read model (CQRS)

**Approach.** **CQRS** (Command Query Responsibility Segregation) just means we use one model for writes and a different one for reads. An **Order History Projector** reads order, payment and shipment events from Kafka and builds one ready-to-show document per order in a store built for reads, like **DynamoDB** or **Cassandra**. It's partitioned by `customerId` and sorted by `createdAt`. A page load becomes one query on one partition.

```text
Partition key: customerId
Sort key:      createdAt#orderId
Document:      { orderId, status, items[], total, trackingNumber, refundStatus, updatedAt }
```

If we want search ("orders with 'headphones' from last year"), the same events can also feed **Elasticsearch**.

**Challenges.** The read model is **eventually consistent**, usually a second or two behind. Two fixes for the "I just paid and it still says pending" moment:

- Right after a write, the app shows the response it just got back (a read-your-own-writes trick on the client).
- `GET /orders/:id` for the order detail page can read from the Order Service directly. Only the list page uses the read model.

The projector must also apply events in order and handle duplicates. Keying Kafka by order ID gives us per-order ordering, and keeping a `version` on each document lets the projector ignore anything older than what it already has.

#### 7) What if a payment webhook never arrives? *(extra)*

Webhooks are usually reliable, but "usually" isn't good enough for money. Our endpoint might be down, a deploy might drop a request, or the provider might have an outage. Then we have a customer who paid and an order stuck in `PAYMENT_PENDING`, which the sweeper will soon cancel.

##### Good solution: poll the provider for stuck payments

**Approach.** A job looks for payments that have been `PENDING` for more than a few minutes and asks the provider for their real status. If the provider says it succeeded, we process it exactly as if the webhook had arrived. Before the sweeper cancels an order, it also checks with the provider once.

**Challenges.** It catches stuck payments but not every kind of drift, like a refund issued from the provider's dashboard by a support agent.

##### Great solution: webhooks plus a daily reconciliation job

**Approach.** Keep the webhooks and the polling for speed, and add a **reconciliation** job. Every day, download the provider's settlement report (every charge and refund they processed) and compare it, line by line, with our Payment and Order tables. Anything that doesn't match goes into an exceptions queue:

- Charged, but our order is cancelled: refund, or restore the order if stock allows.
- Our order is confirmed, but there's no charge: hold shipment and investigate.
- Amounts don't match: flag for finance.

Do the same for inventory: compare our `on_hand` with the warehouse's physical counts, because boxes get lost, damaged or miscounted.

**Challenges.** Reports arrive late and in provider-specific formats, and a payment can sit across a day boundary. Treat a mismatch as "check again tomorrow" before raising an alarm. Finance teams care a lot about this job. It's also what auditors ask about.

---

### Final Design

After applying the "Great" solutions, the whiteboard should look roughly like this:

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
    PR["Pricing Service"]
    IS["Inventory Service<br/>- Conditional decrement<br/>- Reservations with TTL"]
    GATE[("Stock Gate<br/>- Redis<br/>- Hot SKU counters")]
    PS["Payment Service<br/>- Creates payments and refunds<br/>- Verifies webhooks"]
    PSP["3rd Party<br/>Payment Provider"]
    FS["Fulfillment Service<br/>- Sends orders to warehouse<br/>- Tracks shipments"]
    WMS["3rd Party<br/>Warehouse & Carrier"]
    subgraph ODB["Order DB (PostgreSQL)"]
        ORD["Order<br/>- id<br/>- customerId<br/>- idempotencyKey<br/>- status<br/>- version"]
        INV["Inventory<br/>- skuId<br/>- onHand<br/>- reserved"]
        RES["Reservation<br/>- orderId<br/>- expiresAt"]
        PAY["Payment<br/>- orderId<br/>- providerPaymentId<br/>- status"]
        OBX["Outbox<br/>- eventType<br/>- payload"]
    end
    REL["Outbox Relay<br/>(CDC)"]
    K[["Order Events<br/>(Kafka, keyed by orderId)"]]
    PROJ["Order History Projector"]
    RDB[("Order History<br/>- DynamoDB<br/>- by customerId, createdAt")]
    NS["Notification Service<br/>(Email, Push)"]
    REC["Reconciliation Jobs<br/>- Reservation sweeper<br/>- Payment reconciliation"]
    CC --> WR
    WR --> GW
    CC --> GW
    CC -.->|"enter card details"| PSP
    GW -->|"placeOrder()<br/>cancelOrder()<br/>getOrder()"| OS
    GW -->|"listOrders()"| RDB
    GW -->|"hot SKU check"| GATE
    OS --> PR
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
    FS --> WMS
    WMS -.->|"shipped / delivered"| FS
    FS -->|"status updates"| OS
    REC --> ODB
    REC --> PSP
```

| Component | What it does |
|---|---|
| API Gateway & Load Balancer | Routing, authentication, per-customer rate limiting |
| Waiting Room | Admits users at a steady rate during flash sales |
| Stock Gate (Redis) | Atomic counter per hot SKU that turns away most "sold out" requests before they reach the database |
| Order Service | Idempotent order creation, owns the order state machine, runs the saga |
| Pricing Service | Final prices at checkout. Treated as a black box |
| Inventory Service | Reserves stock with a conditional decrement and a 15-minute hold, commits or releases it |
| Payment Service | Creates payments and refunds with the provider, verifies and dedupes webhooks |
| Payment Provider | Collects card details and moves money (Stripe, Adyen) |
| Order DB (PostgreSQL) | Orders, inventory, reservations, payments and the outbox. Sharded by customer or order ID when it grows |
| Outbox Relay | Publishes outbox rows to Kafka (polling or CDC) |
| Order Events (Kafka) | The durable stream of order events, keyed by order ID |
| Fulfillment Service | Hands confirmed orders to the warehouse and tracks shipments |
| Order History Projector and DB | Builds the read model for "My orders" from events |
| Notification Service | Emails and pushes on every status change |
| Reconciliation Jobs | Releases expired reservations, checks payments and stock against outside systems |

*(extra)* In a real company, Inventory and Payment would each have their own database. We draw one database to keep the whiteboard readable. The design doesn't change: each service still writes its own tables in its own transactions, and talks to the others only through calls and events.

#### The whole flow, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant C as Customer App
    participant O as Order Service
    participant I as Inventory Service
    participant P as Payment Service
    participant X as Payment Provider
    participant K as Kafka (via Outbox)
    participant F as Fulfillment Service
    C->>O: POST /orders (items, Idempotency-Key)
    O->>O: check idempotency record
    O->>I: reserve items for 15 min
    I-->>O: reserved (conditional decrement worked)
    O->>O: save order PAYMENT_PENDING and outbox row
    O-->>C: Order (payment pending)
    C->>O: POST /orders/orderId/payment
    O->>P: start payment for order total
    P->>X: create payment (idempotency key = orderId)
    X-->>P: clientSecret
    P-->>C: clientSecret
    C->>X: enter card details and confirm
    alt payment succeeds
        X->>P: webhook payment succeeded
        P->>P: verify signature and skip if seen
        P->>O: payment succeeded
        O->>O: set CONFIRMED only if PAYMENT_PENDING
        O->>I: commit reservation
        O->>K: OrderConfirmed
        K->>F: send to warehouse
    else payment fails or 15 min pass
        O->>I: release reservation
        O->>O: set CANCELLED
        O->>K: OrderCancelled
    end
```

#### Order lifecycle *(extra)*

```mermaid
stateDiagram-v2
    [*] --> CREATED: customer places order
    CREATED --> PAYMENT_PENDING: stock reserved
    CREATED --> CANCELLED: out of stock
    PAYMENT_PENDING --> CONFIRMED: payment succeeded
    PAYMENT_PENDING --> CANCELLED: payment failed or hold expired or customer cancels
    CONFIRMED --> SHIPPED: carrier picks up
    CONFIRMED --> REFUND_PENDING: customer cancels before shipping
    SHIPPED --> DELIVERED: carrier delivers
    DELIVERED --> RETURN_REQUESTED: customer starts a return
    RETURN_REQUESTED --> REFUND_PENDING: item received and checked
    REFUND_PENDING --> REFUNDED: refund webhook
    REFUNDED --> [*]
    CANCELLED --> [*]
    DELIVERED --> [*]
```

Each transition only happens if the order is in the expected state (`... WHERE status = 'PAYMENT_PENDING'`). A late webhook, a duplicate event or a sweeper running at the same moment simply updates 0 rows and does nothing. In practice `CREATED` lasts only for the instant before the reservation, and many designs skip straight to `PAYMENT_PENDING`.

---

### More Follow-up Questions *(extra)*

**How do returns work?**
The customer starts a return on a delivered order, within the return window. We create a Return record with a shipping label and move the order to `RETURN_REQUESTED`. When the warehouse receives and checks the item, it sends an event. We refund (full or partial) and, if the item is sellable, add it back to `on_hand`. It's another short saga: receive, inspect, restock, refund.

**Authorize now and capture later?**
Many retailers **authorize** the card at checkout (the bank holds the money) and only **capture** it when the item ships. That way, if we can't ship, we just release the hold instead of refunding. Authorizations expire after about 7 days, so long-delayed orders need a fresh one.

**What if the price changes between cart and checkout?**
The price is decided once, at `POST /orders`, and copied onto the order items. If it differs from what the cart showed, return an error and let the customer confirm the new price. Never accept a price from the client.

**What if an order has items from two warehouses?**
Reserve each line in the warehouse that has it, and create one shipment per warehouse. The order is `SHIPPED` when all shipments have shipped, or you add a `PARTIALLY_SHIPPED` status. Partial cancellation needs line-level statuses too.

**How do you shard the order database?**
Shard by `customer_id`. Almost every query is "this customer's orders", and order IDs can embed the shard so `GET /orders/:id` goes straight to the right one. Inventory is separate and keyed by SKU. Its scaling problem is hot rows, not size (see Deep Dive 5).

**What about old orders?**
After a year or two, move them out of the main database into cheaper storage (S3 with a query engine like Athena). Keep them in the history read model so "My orders" still works.

**Why not use Kafka exactly-once?**
Kafka's exactly-once only covers reading and writing inside Kafka. Our side effects (database writes, provider calls, emails) are outside it. So we accept at-least-once delivery and make consumers idempotent, which works everywhere.

**How does the customer see status changes live?**
Usually they don't need to: an email or push on each change is enough. If the order page is open, polling every 10–30 seconds or a server-sent events connection fed by the same Kafka events works fine.

**What if the payment provider is down?**
Keep the order in `PAYMENT_PENDING` and tell the customer to try again shortly. Big stores route to a second provider. Don't extend the reservation forever, though. Stock held for unpaid orders is stock nobody else can buy.

**How do you stop bots in a flash sale?**
Require a logged-in account, rate limit per account and per card, limit quantity per customer, and put a CAPTCHA or a lottery in front of the waiting room.

---

### What is Expected at Each Level?

**Mid-level (E4).** Mostly breadth (about 80% breadth, 20% depth). Clear API and data model, a working high-level design with a clear order status, and an understanding that inventory updates need to be atomic. At least the "good" solution for overselling (row locks) and for duplicates (an idempotency key). It's fine if the interviewer drives the later deep dives.

**Senior (E5).** About 60% breadth, 40% depth. Move quickly through the high-level design, then go deep on **at least two** of: overselling with reservations and TTLs, idempotency end to end, sagas with compensations, and the outbox. Explain why 2PC doesn't fit and why webhooks are the source of truth for payments.

**Staff+ (E6+).** About 40% breadth, 60% depth. Go deep on **three or more** areas, spot problems before you're asked (dual writes, late webhooks after expiry, Redis and database drift during a sale), and talk about operations: reconciliation, the exceptions queue, archiving and how finance uses the data. The interviewer should only need to focus the discussion, not steer it.

---

### Common Mistakes

- Trusting `customerId`, prices or totals sent by the client.
- Checking stock and decrementing it in two separate steps.
- Decrementing stock only after payment, so customers pay for items we've already run out of.
- Holding stock forever with no expiry on reservations.
- No idempotency key on order creation, or not passing one to the payment provider.
- Treating the client's "I paid" as proof of payment instead of the provider's webhook.
- Reaching for a distributed transaction (2PC) across services and an external payment provider.
- Writing to the database and then publishing to Kafka, and losing events when the service crashes in between.
- Assuming events and webhooks arrive exactly once and in order.
- Letting a flash sale hammer one database row with no gate in front.
- *(extra)* No reconciliation job, so money and stock quietly drift away from reality.

---

### Real-World Trivia *(extra)*

Nice to drop in at senior or staff level. Don't build your answer around it.

- The **saga** pattern comes from a 1987 database paper by Hector Garcia-Molina and Kenneth Salem, long before microservices. It was meant for long-running transactions inside one database.
- **Stripe** popularized idempotency keys in public APIs. Its keys are kept for at least 24 hours, which is why "keep idempotency records for about a day" is a common rule.
- **Debezium**, the open-source CDC tool, is a popular way to build the outbox relay. It ships with an outbox event router for exactly this pattern.
- **Temporal** grew out of Uber's **Cadence** workflow engine, and order processing is one of its most common uses.

[Back to index](#index)

---

## 18. Design a Distributed Rate Limiter <a id="topic-rate-limiter"></a>

> Based on the [Hello Interview Rate Limiter breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/distributed-rate-limiter) and the [video walkthrough](https://youtu.be/MIJFyUPG4Z4). Short version: [18-rate-limiter-recap.md](18-rate-limiter-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Medium

---

### Understanding the Problem

**What is a rate limiter?** A rate limiter caps how many requests a client can send in a given period of time. Think "100 requests per minute per user". Anything over the cap gets turned away with HTTP 429 "Too Many Requests". It stops abuse, protects servers from sudden bursts, and keeps usage fair between clients.

We'll design a **request-level** rate limiter for the API of a social media platform. That means we count individual HTTP calls (post a tweet, load a timeline, upload a photo), not higher-level business actions. It runs on the **server side**, because we can't trust clients to slow themselves down. Client-side limiting is still useful as a helper, and we'll come back to it later.

#### Functional Requirements

This isn't a user-facing product, so the requirements read as "The system should..." even for features. Keep the list short.

**Core requirements**

1. The system should identify clients by user ID, IP address or API key, so it can apply the right limits.
2. The system should limit HTTP requests based on configurable rules (for example, 100 API requests per minute per user).
3. When a client goes over the limit, the system should reject the request with HTTP 429 and include useful headers (how many requests are left, when the limit resets).

**Below the line (out of scope)**

- Complex queries or analytics on rate-limit data.
- Keeping rate-limit data around long term.

*(extra)* Good clarifying questions to ask up front:

- Are all callers logged in, or do we also serve anonymous traffic? Both. That's why we need IP-based limits as well as user limits.
- Is this a public developer API with API keys? Partly, so we support keys too.
- One region or global? Assume multiple regions. That comes up in the latency deep dive.

#### Non-Functional Requirements

This is where scale matters most. Ask the interviewer: is this a small startup API with a few thousand requests a day, or a large platform with millions per second? The answer changes the whole design.

We'll assume a big but realistic load: **1 million requests per second** from **100 million daily active users**.

**Core requirements**

1. The system should add very little latency: **under 10 ms** per rate-limit check.
2. The system should be **highly available**. Eventual consistency is fine. If one node finds out about a request a moment later than another, that's acceptable.
3. The system should handle **1M requests per second** across 100M daily active users.

**Below the line (out of scope)**

- Strong consistency across all nodes.

The trade-off worth saying out loud: we'd rather let a handful of extra requests slip through than make every request wait for perfect agreement between servers.

Here's how the requirements might look on the whiteboard:

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    FR["Functional Requirements<br/>- identify users by id, ip, or api key<br/>- limit requests based on configurable rules<br/>- return proper error headers and status codes"]
    NFR["Non-functional Requirements<br/>- low latency check (under 10ms)<br/>- availability over consistency<br/>- scale to 1M rps"]
```

#### Back-of-the-envelope numbers *(extra)*

You don't need to be precise. The point is to find the bottleneck.

- **1M checks per second**, and every check is a read plus a write on a counter. So this is a **write-heavy** problem.
- One Redis node does roughly 100k–200k simple operations per second. Since each check needs more than one operation, that's maybe **50k–100k checks per node**. So we need **around 10 or more nodes**.
- A token bucket is two small numbers per client. Even if all 100M users had a bucket at once, at about 100 bytes each that's **~10 GB**. Memory isn't the problem. Operations per second is.

---

### The Set Up

#### Planning the Approach

This question gets asked in very different ways. Some interviewers want low-level design, even code. Others care about the distributed system around it. We'll take the most common path: keep the entities and interface short, spend a fair amount of time choosing an algorithm, and then most of the time on scaling and failure handling. That's where the real decisions are.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| Interface | ~3 min |
| High-level design (placement, algorithm, 429) | ~15 min |
| Deep dives | ~15 min |

#### Core Entities

A rate limiter looks like plumbing, but there are still a few things worth naming.

1. **Rule**: a rate-limit policy. It says how many requests are allowed in what time window, who it applies to and which endpoints it covers. For example, "logged-in users get 1000 requests per hour" or "the search API allows 10 requests per minute per IP".
2. **Client**: whoever we're limiting. A user (by user ID), an IP address, an API key, or a mix. Each client has some state that tracks how much of each rule they've used.
3. **Request**: an incoming API call. It carries the client's identity, the endpoint and a timestamp, which together decide which rules apply.

How they fit together: a **Request** comes in, we work out the **Client**, find the **Rules** that apply, compare current usage against them, and allow or reject.

##### Data model *(extra)*

If the interviewer wants a little more detail:

```text
rules        (id, client_type: USER | IP | API_KEY, endpoint_pattern,
              capacity, refill_per_second, tier)

# rate-limit state lives in Redis, not a database
bucket:{clientKey}:{ruleId}   hash { tokens, last_refill }   TTL 1 hour
```

Rules change rarely and are small, so every gateway can keep a copy in memory. Bucket state changes on every request, so it goes in Redis.

#### System Interface

The rate limiter is infrastructure. Other parts of the system call it to ask "should I let this through?" So the interface is one function, not a set of REST endpoints.

```text
isRequestAllowed(clientId, ruleId) -> { passes: boolean, remaining: number, resetTime: timestamp }
```

We pass in who the client is (user ID, IP or API key) and which rule to check. We get back a yes or no, plus how many requests are left and when the limit resets. Those last two become response headers like `X-RateLimit-Remaining` and `X-RateLimit-Reset`.

*(extra)* Same "don't trust the client" rule as any design: the client ID comes from the verified JWT, the API key header or the connection's IP, never from a field the caller can fill in freely.

---

### High-Level Design

We'll build a simple version first that meets the three functional requirements. It doesn't need to scale yet. Then the deep dives make it fast and resilient.

#### 1) The system should identify clients by user ID, IP address or API key

Before we can limit anyone, we need two decisions. **Where does the rate limiter live?** And **how do we tell clients apart?** They're connected: where we put it decides what information we can see about the caller.

**Where should the rate limiter go?** There are three common options.

##### Bad solution: inside each service (in-process)

**Approach.** Every application server or microservice has rate-limiting code built in. When a request comes in, the server checks and updates counters in its own memory and decides. No network call, no extra dependency, so it's very fast.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["Gateway"]
    subgraph S1["Microservice 1"]
        RL1["RL"]
    end
    subgraph S2["Microservice 2"]
        RL2["RL"]
    end
    subgraph S3["Microservice 3"]
        RL3["RL"]
    end
    C --> GW
    GW --> S1
    GW --> S2
    GW --> S3
```

**Challenges.** Each server only sees its own slice of traffic. Say the limit is 100 per minute and we have 5 servers behind a load balancer. Each server might see 20 requests from a user and think everything is fine, while the user is really sending 100. If the load balancer shifts traffic around, it gets worse: a user could get 100 through one server and another 100 through a second. This only works with a single server, or if you're happy with limits that can be off by a factor of your server count.

##### Good solution: a dedicated rate-limiting service

**Approach.** The rate limiter becomes its own microservice. Before handling a request, an application server asks it: "Should I let user 12345 through?" The service checks shared counters and answers allow or reject.

This is flexible. The calling service can pass rich context: the user's subscription tier, account status, which endpoint it is, or business rules like "allow extra traffic on Black Friday". And because the state is global, the limits are exact no matter how many app servers you run.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["Gateway"]
    S1["Microservice 1"]
    S2["Microservice 2"]
    S3["Microservice 3"]
    RL["Global<br/>Rate<br/>limiter"]
    C --> GW
    GW --> S1
    GW --> S2
    GW --> S3
    S1 -->|"check"| RL
    S2 -->|"check"| RL
    S3 -->|"check"| RL
```

**Challenges.**

- **Latency.** Every request now pays for an extra network round trip. Even 10 ms on every single call adds up.
- **Another point of failure.** If the service is down, do you let everything through (**fail open**) or block everything (**fail closed**)? Neither is great.
- **Operations.** One more service to deploy, monitor, scale and make highly available.
- **Network trouble.** If the limiter is slow, do you wait or time out and guess? What about network partitions?

##### Great solution: at the API gateway

**Approach.** Put the rate limiter at the edge, inside the API gateway or load balancer. Every request hits it first. It looks at the IP, auth headers and API key, applies the limits, and either forwards the request or returns 429 right away.

This is the most popular choice in production. It's simple and it protects everything behind it: blocked requests never reach the application servers. Think of a bouncer at a club. Trouble gets stopped at the door, not after it's already inside.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    subgraph GW["Gateway"]
        RL["RL"]
    end
    S1["Microservice 1"]
    S2["Microservice 2"]
    S3["Microservice 3"]
    C --> GW
    GW --> S1
    GW --> S2
    GW --> S3
```

**Challenges.**

- **Less context.** The gateway only sees what's in the HTTP request: headers, URL, IP and the auth token. It can't see deeper business data. A rule like "premium users get 10x the limit" only works if the tier is inside the JWT or similar.
- **Where does the state live?** The gateway needs fast shared counters, which usually means Redis. That's a new dependency, and we need a plan for when it's slow or down. The deep dives cover this.

We'll go with the **API gateway**. It's the common pattern and gives central control without an extra hop.

**How do we identify clients?**

Because we're at the gateway, we only use what's in the request: URL and path, headers (Authorization, User-Agent, X-API-Key), query parameters and the client's IP. We could call a database or another service, but that adds latency we want to avoid.

The key we count against decides how the limit behaves:

- **User ID.** Best for logged-in APIs. Each user gets their own allowance. It usually comes from the JWT in the Authorization header.
- **IP address.** Good for public APIs or anonymous traffic. Be careful: many people behind one office network or NAT share an IP. It usually comes from the `X-Forwarded-For` header.
- **API key.** Common for developer APIs. Each key gets its own limits. Usually sent in the `X-API-Key` header.

This is a good moment to ask the interviewer questions. Are all users logged in? Is it a developer API with keys?

Real systems usually **layer several rules** at once:

- **Per user:** "Alice can make 1000 requests an hour."
- **Per IP:** "This IP can make 100 requests a minute."
- **Global:** "The whole API can take 50,000 requests a second."
- **Per endpoint:** "Search allows 10 a minute, profile updates allow 100 a minute."

The rate limiter checks every rule that applies and enforces the **strictest** one. If Alice has used only 50 of her 1000 but her IP has hit 100, she's blocked.

How it works:

1. A request arrives at the API gateway.
2. The gateway reads the user ID from the JWT, the API key from its header, and the IP.
3. It looks up every rule that matches this client and endpoint.
4. It checks each one (next section). If all pass, the request goes on to the microservice.

#### 2) The system should limit requests based on configurable rules

This is the core: the algorithm that decides allow or reject. In a system design interview (unlike a low-level design one) you usually don't need to code it. Show that you know the main options, pick one and say why.

There are four algorithms you'll see in production.

##### Fixed window counter

Split time into fixed buckets, say one per minute, and count requests in the current bucket. When the minute rolls over, the count goes back to zero. Over the limit, reject until the next window.

*Tiny example:* limit is 100 per minute. Windows are 12:00:00–12:00:59, 12:01:00–12:01:59 and so on. Alice can send 100 in each window, then waits for the next.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    W0["00:00<br/>Requests<br/>- Succeeded<br/>- Rejected"]
    W1["00:01<br/>Requests<br/>- Succeeded<br/>- Rejected"]
    W2["00:02<br/>Requests<br/>- Succeeded<br/>- Rejected"]
    W3["00:03"]
    W0 -->|"Time"| W1
    W1 --> W2
    W2 --> W3
```

It's very simple: a map from "client plus window start" to a count.

```text
{
  "alice:12:00:00": 100,
  "alice:12:01:00": 5,
  "bob:12:00:00": 20,
  "dave:12:00:00": 54
}
```

The catch is the **boundary**. Alice can send 100 requests at 12:00:59 and another 100 at 12:01:00. That's 200 in two seconds, double the intended rate. And if she uses her 100 in the first few seconds, she's locked out for the rest of the minute.

##### Sliding window log

Keep a list of timestamps for each client's requests. When a new request comes in, throw away timestamps older than the window (older than one minute ago), then count what's left.

*Tiny example:* limit is 8 per rolling minute. A new request arrives and there are already 8 timestamps in the last 60 seconds. That would make 9, so we reject it.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    T0["00:00"]
    T1["00:01"]
    T2["00:02"]
    NOTE["Limit is 8 requests per rolling minute<br/>9 requests in rolling<br/>minute. Reject latest."]
    T0 --> T1
    T1 --> T2
    T2 -.- NOTE
```

It's **perfectly accurate**. We always look at exactly the last minute, so there's no boundary trick. The cost is **memory**. A client sending 1000 a minute means storing 1000 timestamps, and that times millions of users gets big fast. Scanning the list on each request also costs CPU.

##### Sliding window counter

A clever mix of the two. Keep just two counters per client: this window and the previous one. Estimate the "true" last-minute count by taking a share of the previous window based on how far we are into the current one.

*Tiny example:* limit is 100 per minute. Last minute had 80 requests, this minute has 30 so far, and we're 25% into this minute. The estimate is 75% of 80 plus 30, which is 90. Under 100, so we allow it.

Much more accurate than a fixed window and only two counters per client. The downside: it's an **approximation** that assumes traffic was spread evenly over the previous window, and the math is easy to get slightly wrong.

##### Token bucket

Picture a bucket of tokens for each client. The bucket holds up to some maximum (the **burst size**). Tokens drip back in at a steady rate (the **refill rate**). Every request takes one token. No token, no entry.

*Tiny example:* the bucket holds 100 tokens and refills at 10 per minute. A client can fire 100 requests right away, then gets about 10 a minute after that.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    REFILL["Tokens refilled at a<br/>rate / second"]
    BUCKET["Bucket size = throttle"]
    REQ["Remove 1 ticket each request"]
    REJ["If no tokens in bucket, reject!"]
    REFILL --> BUCKET
    BUCKET --> REQ
    REQ -.-> REJ
```

It handles both a steady rate (the refill) and short bursts (the bucket size). We only store two values per client: `tokens` and `last_refill`. The hard part is choosing good numbers for size and refill rate. And a client who's been idle starts with a full bucket, which allows a sudden burst ("cold start").

*(extra)* A quick side-by-side:

| Algorithm | State per client | Accuracy | Allows bursts? |
|---|---|---|---|
| Fixed window counter | 1 counter | Rough, double bursts at the edge | Yes, at window edges |
| Sliding window log | Every timestamp | Exact | No |
| Sliding window counter | 2 counters | Close, assumes even traffic | A little |
| Token bucket | Tokens and last refill time | Good | Yes, up to bucket size |

**We'll use the token bucket.** It's simple, cheap on memory and fits how real API traffic behaves, which is bursty. Stripe is a well-known example of a company using it.

**Where does the bucket live?**

Each bucket is two numbers, and every gateway needs to see the same ones. If each gateway kept its own buckets in memory, we'd be back to the in-process problem. Alice sends 50 requests through Gateway A and 50 through Gateway B. Each gateway sees only 50 and lets them all through, but she's really sent 100.

So we put the buckets in **Redis**, a fast in-memory store that every gateway can reach. It becomes the single source of truth for bucket state.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["client"]
    GW["Api<br/>Gateways"]
    R[("Redis<br/>- token buckets<br/>- tokens, last_refill")]
    SRV["Server"]
    C --> GW
    GW -->|"Get bucket data"| R
    GW -->|"Success"| SRV
```

How it works:

1. A request from Alice (user ID `alice`) arrives at Gateway A.
2. The gateway reads her bucket: `HMGET alice:bucket tokens last_refill`. That fetches two fields from a Redis hash in one call.
3. It works out how many tokens to add since the last refill. If it's been 30 seconds and she refills at 1 token per second, she gets 30 more, capped at the bucket size.
4. It writes the new state back inside a transaction, so the writes happen together:

    ```text
    MULTI
    HSET alice:bucket tokens <new_token_count>
    HSET alice:bucket last_refill <current_timestamp>
    EXPIRE alice:bucket 3600
    EXEC
    ```

    `MULTI` and `EXEC` group the commands so they run as one unit. `EXPIRE` deletes the bucket after an hour of no activity, so idle users don't take up memory forever.
5. If she has at least one token, the request is allowed and we take one token. If not, it's rejected.

**There's a race condition.** `MULTI`/`EXEC` makes the writes atomic, but the read in step 2 happens outside the transaction. Two requests for Alice can arrive at the same moment on two gateways. Both read "1 token left", both decide yes, and both write. We let two through when only one was allowed.

The fix is to make the **whole read, calculate, write** sequence one atomic step. In Redis we do that with a **Lua script**. Redis runs a script from start to finish without running anything else in between, so no other request can sneak in.

> **Pattern: dealing with contention.** Counters shared by many servers are a classic contention problem. Even when each single command is atomic, a read followed by a write can lose updates. The fix is to widen the atomic boundary so it covers the full read-modify-write.

*(extra)* A minimal version of the script:

```lua
-- KEYS[1] = bucket key, ARGV = capacity, refill_per_sec, now_ms
local b = redis.call('HMGET', KEYS[1], 'tokens', 'last_refill')
local capacity = tonumber(ARGV[1])
local rate = tonumber(ARGV[2])
local now = tonumber(ARGV[3])
local tokens = tonumber(b[1]) or capacity
local last = tonumber(b[2]) or now
tokens = math.min(capacity, tokens + (now - last) / 1000 * rate)
local allowed = 0
if tokens >= 1 then
  tokens = tokens - 1
  allowed = 1
end
redis.call('HSET', KEYS[1], 'tokens', tokens, 'last_refill', now)
redis.call('EXPIRE', KEYS[1], 3600)
return {allowed, math.floor(tokens)}
```

Why Redis fits well here:

- **Speed.** Well under a millisecond for simple commands.
- **Automatic cleanup.** `EXPIRE` removes buckets for users who've gone quiet.
- **Availability.** It can be replicated.
- **Atomic operations.** Transactions and Lua scripts keep gateways from stepping on each other.

The result: whichever gateway Alice's 100th request hits, they all see the same bucket and enforce the same limit.

#### 3) When limits are exceeded, reject with HTTP 429 and helpful headers

Now, what happens when a client runs out of tokens?

**Drop or queue?**

We could hold extra requests in a queue and process them once the limit resets. It sounds friendly, but it causes more trouble than it solves. Queued requests eat memory. Clients assume the request failed and retry, adding even more load. And response times become unpredictable.

So we **fail fast**: reject right away with 429. Queuing only makes sense in niche cases like batch jobs that can afford to wait. For interactive APIs, fast rejection is almost always right.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["client"]
    GW["Api<br/>Gateways"]
    R[("Redis<br/>- token buckets")]
    SRV["Server"]
    C --> GW
    GW -->|"Get bucket data"| R
    GW -->|"Success"| SRV
    GW -.->|"Reject, 429"| C
```

**Make the rejection useful.** 429 is the standard status code for "Too Many Requests". Along with it, we send headers that tell the client what happened and when to try again:

- `X-RateLimit-Limit`: the ceiling for this request, for example `100`.
- `X-RateLimit-Remaining`: how many requests are left in the current window, for example `0`.
- `X-RateLimit-Reset`: when the limit resets, as a Unix timestamp.
- `Retry-After` (some systems): how many seconds to wait.

```text
HTTP/1.1 429 Too Many Requests
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1640995200
Retry-After: 60
Content-Type: application/json

{ "error": "Rate limit exceeded", "message": "Limit is 100 requests per minute. Try again in 60 seconds." }
```

Well-behaved clients use these to back off properly instead of hammering us with retries.

How it works:

1. The gateway runs the token-bucket script in Redis.
2. If a token was available, it forwards the request to the server. *(extra)* It can also attach the `X-RateLimit-*` headers to successful responses so clients see how close they are.
3. If not, it returns 429 straight away with the headers above. The backend never sees the request.

In the interview, a sentence is enough here: "We return 429 with the limit, remaining and reset headers."

*(extra)* For a token bucket, "reset" means "when will one token be back". That's roughly `(1 - tokens) / refill_rate` seconds from now, which is what goes in `Retry-After`.

---

### Potential Deep Dives

So far we have one Redis instance behind several gateways. Now we make it handle 1M requests per second while staying available and fast. Try to steer toward the non-functional requirements, but expect the interviewer to jump in with their own questions.

#### 1) How do we scale to 1M requests per second?

A single Redis node does about 100k–200k operations per second. Each check is at least a read and a write, so realistically one node handles 50k–100k checks per second. At 1M we need to spread the load over many nodes. The tricky part is making sure every request knows which node holds its bucket.

> **Pattern: scaling writes.** Every check is an atomic read-modify-write on a counter, millions of times a second. That's a write-scaling problem, and the answer is partitioning.

##### Bad solution: one big Redis node

**Approach.** Keep a single Redis and buy a bigger machine.

**Challenges.** Redis runs commands on one main thread, so a bigger box doesn't help much. It's also a single point of failure. We'd hit the ceiling well before 1M.

##### Good solution: shard by client key with consistent hashing

**Approach.** Run several Redis nodes and split clients across them. The rule: **all of a client's requests must always land on the same shard**. If Alice's bucket lived on shard 1 for one request and shard 2 for the next, her state would be split in half and useless.

We use **consistent hashing**: hash the client key to pick a shard. Hash the user ID for logged-in users, the IP for anonymous traffic, and the API key for developer calls. Each client's state lives on exactly one shard, and load spreads evenly. Consistent hashing places shards on a ring, so adding or removing one only moves a small share of keys.

The gateway does the routing. It pulls out the identifier, hashes it and sends the check to the right Redis. The token-bucket logic doesn't change at all. With about 10 shards at ~100k operations each, we reach our target.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["client"]
    GW["Api<br/>Gateways"]
    subgraph R["Redis - Each shard keeps track of a<br/>different set of users 'buckets'"]
        R1[("Redis 1")]
        R2[("Redis 2")]
        R3[("Redis 3")]
    end
    SRV["Server"]
    C --> GW
    GW -->|"Get bucket data"| R
    GW -->|"Success"| SRV
    GW -.->|"Reject, 429"| C
```

**Challenges.** We have to build and maintain the hashing and routing logic in every gateway, and handle adding or removing shards ourselves.

##### Great solution: Redis Cluster

**Approach.** Use **Redis Cluster** and let it do the sharding. It splits keys into **16,384 hash slots** and spreads the slots over the nodes. When we write `alice:bucket`, the cluster figures out which node owns that key's slot. The gateway just connects to the cluster and the client library routes each command. No custom hashing code.

**Challenges.** A Lua script can only touch keys on the same slot. *(extra)* If we want to check a user's per-endpoint buckets in one script, we wrap the shared part in a hash tag like `bucket:{alice}:search`, so all of Alice's keys land on the same slot. Global or per-IP rules for that same request live on other slots and need their own calls.

#### 2) How do we make it highly available and fault tolerant?

Now each shard matters. If one goes down, every client whose buckets live there loses rate limiting. And if clients start retrying hard, things can snowball.

First, the decision you can't avoid: **what do we do when we can't reach Redis?** Both options are reasonable. It depends on the system.

##### Good solution: fail closed

**Approach.** If the limiter can't reach Redis, reject every request with 503 or 429. Nothing gets through that we can't check.

**Challenges.** It effectively takes the API offline during the outage, even if the backend is healthy. Users seeing errors may retry harder and make things worse. It does make sense where an unchecked request is worse than downtime: payment systems, or high-security environments.

##### Good solution: fail open

**Approach.** If Redis is unreachable, skip the check and let everything through. The API stays up.

**Challenges.** We lose protection for a while, and bad actors can flood the backend. Worse, **it can cause a cascade**. If Redis failed *because* we were already under heavy load, failing open sends all of that load straight to the backend and can take down everything.

**Our choice: fail closed.** It feels backwards when we said we want high availability. But for a social media platform, limiter failures tend to happen during traffic spikes, which is exactly when we need protection. In a viral moment, a flood of posts, timeline loads and notifications could crush the databases. A short period of rejected requests beats a full platform collapse.

##### Great solution: stop Redis from going down in the first place

**Approach.** Picking a failure mode is only damage control. The real fix is making Redis highly available. Give each shard one or more **replicas** that copy the primary. If the primary dies, a replica is promoted to take its place. Redis Cluster does this detection and promotion automatically.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    GW["API Gateway<br/>- consistent hashing (or similar)<br/>to determine the right node"]
    R1[("Redis 1")]
    R1R[("Redis 1 Read<br/>Replica")]
    R2[("Redis 2")]
    R2R[("Redis 2 Read<br/>Replica")]
    R3[("Redis 3")]
    R3R[("Redis 3 Read<br/>Replica")]
    GW --> R1
    GW --> R2
    GW --> R3
    R1 -->|"Async replication"| R1R
    R2 -->|"Async replication"| R2R
    R3 -->|"Async replication"| R3R
```

**Challenges.** More machines, more cost. Replication is asynchronous, so a replica can be a little behind. When it takes over, a few recent token updates may be lost. For rate limiting, letting a few extra requests through for a moment is fine. That's the "availability over consistency" choice we made at the start.

**Monitoring matters too.** Track Redis CPU, memory and connectivity on every shard. At the application level, watch allow and reject rates, check latency, and alert the moment we enter a failure mode. The goal is to catch problems before users feel them.

#### 3) How do we keep latency low?

Every check is a network round trip to Redis. Redis itself is sub-millisecond, but the network can add a few milliseconds. At 1M requests per second, that matters.

##### Good solution: connection pooling

**Approach.** Don't open a new TCP connection to Redis for every check. Each gateway keeps a **pool** of open connections and reuses them. That removes the handshake cost, which can be 20–50 ms depending on distance. Most Redis client libraries pool for you. You just need to size the pool for your traffic and Redis response times.

**Challenges.** Pools need tuning. Too small and requests wait for a free connection. Too big and Redis spends effort on idle connections.

##### Great solution: pooling plus regional deployment

**Approach.** The biggest win is **putting the rate limiter near the users**. Run gateways and Redis clusters in several regions. A user in Tokyo talking to Redis in Virginia pays a long round trip on every request. Talking to Redis in Tokyo is close to free.

**Challenges.** Keeping counts consistent across regions is hard. For rate limiting, we can usually accept eventual consistency between regions in exchange for speed. *(extra)* The simplest version: each region enforces its own limit for the users it serves, and we don't sync counts globally.

**Other tricks worth naming, but not leading with.**

- **Caching bucket state locally** in the gateway. Risky, because stale counts mean wrong decisions.
- **Pipelining or Lua scripts** to cut round trips. (We already use Lua for correctness, so we get one round trip per check for free.)
- **Batching** checks when several requests from the same user arrive together.

These add complexity and usually aren't needed once pooling and regional deployment are in place. Skip them unless asked.

#### 4) How do we handle hot keys?

A **hot key** is one bucket getting so much traffic that it overloads its shard. For a rate limiter, that means a single user or IP sending tens of thousands of requests a second. Often that's abuse (DDoS, broken bots). But it can also be legitimate: analytics jobs, data pipelines or mobile apps that refresh too eagerly.

> **Pattern: scaling reads.** Even though a limiter is mostly writes, thousands of checks per second against one key put huge pressure on one shard. Same problem as a hot key in a cache.

We handle the two cases differently.

##### Good solution: help legitimate heavy clients

**Approach.**

- **Client-side rate limiting.** Encourage well-behaved clients to limit themselves and smooth their traffic. Many SDKs do this out of the box and read our response headers. That protects our shards and lowers load.
- **Batching.** Let clients bundle several operations into one request, so there are fewer checks.
- **Premium tiers.** Offer higher limits to power users who need them, maybe on dedicated infrastructure.

**Challenges.** We can't force clients to behave. This only helps the ones who cooperate.

##### Great solution: also cut off abusive traffic early

**Approach.**

- **Automatic blocking.** If a client keeps hitting the limit (say 10 times in a minute), put their IP or API key on a **blocklist** for a while. The gateway can check the blocklist first and reject without touching the bucket at all. The list can live in a Redis shard, with gateways caching it.
- **DDoS protection.** Services like Cloudflare or AWS Shield spot and drop attack traffic before it ever reaches the rate limiter.

**Challenges.** Shared IPs. An office NAT or public Wi-Fi can put many real users behind one IP. Plan for that up front: set higher limits on IP-based rules, and lean on user-based limits wherever people are logged in.

The point: client-side limiting is a useful **extra layer**. It doesn't replace server-side limiting (we can't trust clients), but it lowers load and stops good clients from accidentally creating hot shards.

#### 5) How do we change rules without redeploying?

So far rules have been fixed. In real life we need to change them on the fly: raise limits for a product launch, give premium customers more, or tighten them fast during an attack.

##### Good solution: gateways poll for config

**Approach.** Store rules in a database or a config service. Each gateway checks for changes on a timer, say every 30 seconds, and caches the rules locally. It can be as simple as a table with `client_type`, `endpoint`, `requests_per_minute` and so on. This is the most common setup because it's simple and covers most needs.

**Challenges.** Delay. Between changing a rule and every gateway picking it up, up to 30 seconds can pass. That's fine most of the time, but painful if you need to clamp down on an attack right now.

##### Great solution: push changes with ZooKeeper (or etcd)

**Approach.** Push changes to gateways instead of waiting for them to ask. **ZooKeeper** was built for exactly this: it stores config and lets clients **watch** it, so every connected gateway gets notified the moment something changes. etcd, Redis Pub/Sub or a custom service with long-lived connections also work. An operator edits a rule and every gateway has it within seconds.

**Challenges.** Much more complexity. We have to handle dropped connections, make sure every gateway actually got the update, and deal with partial updates where some gateways changed and others didn't. We also need a fallback when the push system is down. *(extra)* A common answer: gateways keep the last known rules in memory and also poll slowly as a backup.

This is usually only worth it when rules must change very fast, such as security incidents or high-frequency trading.

---

### Final Design

Putting it all together:

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["client"]
    GW["Api<br/>Gateways"]
    subgraph R["Redis - Each shard keeps track of a<br/>different set of users 'buckets'"]
        R1[("Redis 1")]
        R2[("Redis 2")]
        R3[("Redis 3")]
    end
    SRV["Server"]
    ZK[("Zookeeper<br/>(or<br/>etcd...)<br/>- Maintains rules")]
    C --> GW
    GW -->|"Get bucket data"| R
    GW -->|"Success"| SRV
    GW -.->|"Reject, 429"| C
    ZK -.->|"watch<br/>rules"| GW
```

| Component | What it does |
|---|---|
| Client | Sends API requests. Ideally reads our headers and backs off on 429 |
| API Gateways | Identify the client (user ID, IP, API key), find matching rules, run the token-bucket check, forward or return 429 with headers |
| Redis (sharded, Redis Cluster) | Holds each client's token bucket (`tokens`, `last_refill`). A Lua script makes each check atomic. Each shard has a replica for failover |
| ZooKeeper (or etcd) | Stores rate-limit rules and pushes changes to gateways through watches |
| Server | The backend services. Only see requests that passed the limiter |

#### The whole flow, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant G as API Gateway
    participant Z as ZooKeeper
    participant R as Redis shard
    participant S as Server
    Z-->>G: push rules on change (watch)
    C->>G: HTTP request
    G->>G: read user ID, API key and IP
    G->>G: find matching rules in local cache
    G->>R: run token bucket script for each rule
    R-->>G: allowed or not, tokens left
    alt every rule passes
        G->>S: forward request
        S-->>G: response
        G-->>C: response with X-RateLimit headers
    else any rule fails
        G-->>C: 429 with limit, remaining, reset, Retry-After
    end
```

---

### More Follow-up Questions *(extra)*

**Can we do it without Redis on every request?**
Yes, with a trade-off. Each gateway can keep local counters and sync them to Redis every few hundred milliseconds, or take a "lease" of tokens in batches. That cuts Redis traffic a lot, but limits become approximate. It fits our "eventual consistency is fine" requirement, so it's a valid option at very high scale.

**Whose clock do we use for `last_refill`?**
If gateways use their own clocks, small clock differences make refills a bit uneven. Inside the Lua script we can call `redis.call('TIME')` so the shard's clock is the only one that counts.

**How do you enforce a global limit, like 50,000 requests per second for the whole API?**
One key for the whole API is the ultimate hot key. Split it: give each gateway a fair share of the global budget and enforce it locally, or split the counter into several sub-keys and add them up.

**What about the leaky bucket?**
It's a close cousin of the token bucket. Requests drip out of a queue at a fixed rate, so the output is perfectly smooth but bursts are delayed or dropped. Good for protecting a fragile downstream, worse for bursty interactive APIs.

**How do premium users get higher limits at the gateway?**
Put the tier in the JWT claims. The gateway reads it without a database call and picks the matching rule.

**How do you roll out a new rule safely?**
Run it in "shadow mode" first: evaluate it and log what it *would* reject, but don't enforce it. Then turn it on for a small share of traffic before going to 100%.

**Should rejected requests use up tokens?**
Usually no, they just get a 429. But persistent rejections are a good signal for the blocklist.

---

### What is Expected at Each Level?

**Mid-level (E4).** About 80% breadth, 20% depth. Build a high-level design that meets the functional requirements, even if some parts are black boxes. Explain **one algorithm clearly** (token bucket is fine), put the limiter in a sensible place (the API gateway), and choose **Redis for shared state**. When asked about scale, recognise that Redis needs sharding and roughly how. Expect the interviewer to ask why you chose Redis and how it works.

**Senior (E5).** About 60% breadth, 40% depth. Compare algorithms confidently and justify your pick, then move quickly to the distributed problems. Know consistent hashing, Redis Cluster and connection pooling without being led. Know the check must be **atomic** (transactions or Lua). Explain fail open vs fail closed, the trade-offs between placements, and bring up hot keys, Redis availability and latency on your own. Have an opinion on how rules get updated.

**Staff+ (E6+).** About 40% breadth, 60% depth. Bring real production experience. Spot edge cases, talk about observability and operational procedures without being asked. Discuss multi-region deployment and consistency across regions, gradual rollouts and canaries as routine topics. Staff candidates often don't get this exact question, but if they do, they should set up the basics quickly and spend most of the time on failure modes and operating it in production.

---

### Common Mistakes

- Keeping counters in each server's memory, so limits are off by a factor of the server count.
- Reading the bucket, then writing it in a separate step, without making the whole thing atomic. Two gateways can both spend the last token.
- Picking the sliding window log at 1M requests per second without thinking about memory.
- Forgetting `EXPIRE`, so buckets for long-gone users fill up Redis.
- Sharding by something other than the client key, so one client's state ends up split across shards.
- Queuing rejected requests instead of failing fast with 429.
- Not saying what happens when Redis is down (fail open or fail closed, and why).
- Trusting a client ID the caller can set freely in the request.
- *(extra)* Relying on IP-only limits and blocking whole offices behind a NAT.

---

### Real-World Trivia *(extra)*

Nice to drop in at senior or staff level. Don't build your answer around it.

- **HTTP 429** was added in RFC 6585 in 2012. Before that, APIs used a mix of 403, 503 and made-up codes.
- **Stripe** has written publicly about using token buckets in Redis for its API limits, with separate limiters for request rate and concurrent requests.
- **Envoy** and **NGINX** both ship rate limiting at the proxy layer. Envoy can call out to a global rate-limit service backed by Redis, which is close to this design.

[Back to index](#index)

---

## 19. Design Uber <a id="topic-uber"></a>

> Based on the [Hello Interview Uber breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/uber) and the [video walkthrough](https://youtu.be/lsKU38RKQSo). Short version: [19-uber-recap.md](19-uber-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Hard

---

### Understanding the Problem

**What is Uber?** Uber is a ride-sharing app. A rider opens the app, picks a destination and gets matched with a nearby driver who uses their own car to take them there.

Two apps talk to one backend: the **Rider app** and the **Driver app**.

#### Functional Requirements

Start the interview by agreeing on what we're building. For a user-facing product like this, functional requirements are the "Users should be able to..." statements. Pick the top three or four and clearly park everything else "below the line".

**Core requirements**

1. Riders should be able to enter a start location and a destination and get a fare estimate.
2. Riders should be able to request a ride based on that estimate.
3. Once they request, riders should be matched with a driver who is nearby and available.
4. Drivers should be able to accept or decline a request and navigate to pickup and drop-off.

**Below the line (out of scope)**

- Riders rating their ride and driver after the trip.
- Drivers rating passengers.
- Scheduling rides in advance.
- Ride categories like X, XL or Comfort.

Listing a few out-of-scope features shows product sense and gives the interviewer a chance to move something above the line. If nothing comes to mind quickly, don't dwell on it.

*(extra)* Good clarifying questions to ask up front:

- One city or global? Assume global. That later justifies sharding by geography.
- How fresh do driver locations need to be? A few seconds old is fine.
- Are payments, pooling and scheduled rides in scope? No.

#### Non-Functional Requirements

Non-functional requirements are the "The system should..." statements. They describe qualities, not features, and they're what drive the deep dives later.

**Core requirements**

1. The system should prioritize **low-latency matching**: under 1 minute to find a driver, or fail.
2. The system should ensure **strong consistency in matching**, so no driver is ever assigned more than one ride at the same time.
3. The system should handle **high throughput**, especially at peak times or big events (think 100k requests from the same stadium).

**Below the line (out of scope)**

- Security and privacy of user data, including GDPR.
- Resilience to failures through redundancy and failover.
- Monitoring, logging and alerting.
- Easy updates without downtime (CI/CD).

*(extra)* One nuance worth saying out loud: we only need strong consistency on the **assignment** step. Everywhere else, such as driver positions, ETAs and fare quotes, we'd rather stay available and accept data that's a few seconds old.

#### Back-of-the-envelope numbers *(extra)*

You don't need to be precise. The point is to find the bottleneck.

- About **10 million drivers** each send their location roughly **every 5 seconds**. That's **~2 million location writes per second**. This is by far the biggest load in the system.
- About **30 million rides a day** is only **~350 rides per second** on average. Tiny next to the location traffic.
- Storing one location per driver takes about 100–200 bytes, so the whole "where is every driver" index fits in **1–2 GB of memory**. Memory isn't the problem. Operations per second is.

So we really have two different systems: a huge stream of short-lived location updates, and a small but important ride workflow that must be correct. We'll design them separately.

---

### The Set Up

#### Planning the Approach

For product-style questions like this, the plan is simple. Build the design one functional requirement at a time. Once all of them work, use the non-functional requirements to pick the deep dives. Don't optimise before the basic flow works.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

#### Core Entities

We don't need every column yet. A short list is enough to keep us and the interviewer on the same page.

1. **Rider**: anyone who requests rides. Name, contact details, payment methods.
2. **Driver**: anyone registered to drive. Personal details, vehicle (make, model, year) and availability status.
3. **Fare**: an estimated price for a trip. Pickup, destination, estimated price and ETA. This could live on the Ride, but keeping it separate is cleaner. There's no right or wrong answer here.
4. **Ride**: one trip, from the moment the rider confirms the fare until drop-off. It holds the rider, driver, status, route, final price and timestamps.
5. **Location**: where a driver is right now. Latitude, longitude and the time of the last update. We need this to find nearby drivers.

##### Data model *(extra)*

If the interviewer wants columns, this is a reasonable starting point:

```text
riders   (id, name, phone, email, default_payment_method_id)
drivers  (id, name, vehicle_make, vehicle_model, plate, rating,
          status: OFFLINE | AVAILABLE | ON_TRIP)
fares    (id, rider_id, pickup_lat, pickup_lng, dest_lat, dest_lng,
          price, eta_seconds, surge_multiplier, expires_at, created_at)
rides    (id, fare_id UNIQUE, rider_id, driver_id NULL, status,
          final_price, requested_at, accepted_at, picked_up_at, dropped_off_at)
```

A few details that pay off later:

- `fares.rider_id` and `expires_at` stop someone from using another rider's quote or an old, cheaper one.
- `rides.fare_id` is unique, so tapping "Request" twice can't create two rides.
- Driver locations do **not** go in this database. They live in Redis (see Deep Dive 1).

#### API

**Get a fare estimate.** The rider sends where they are and where they want to go. We get back a Fare with the price and ETA. We use POST because we create a Fare record.

```text
POST /fare -> Fare
Body: { pickupLocation, destination }
```

**Request a ride.** After seeing the price, the rider confirms. This creates a Ride and starts matching in the background.

```text
POST /rides -> Ride
Body: { fareId }
```

There's no "match" endpoint. Matching happens inside the backend after the ride is created.

**Update driver location.** Before we can match anyone, we need to know where drivers are. The driver app calls this every few seconds.

```text
POST /drivers/location -> Success/Error
Body: { lat, long }
```

**Accept or decline a ride.** The driver responds to a ride request. On accept, the response contains the pickup location.

```text
PATCH /rides/:rideId -> Ride
Body: { accept | decline }
```

> **Don't trust the client.** A common red flag is putting `userId`, timestamps or the fare price in the request body. Anyone can change those. The user comes from the session or JWT, timestamps come from the server, and the price is looked up from the stored Fare using `fareId`.

*(extra)* Since `fare_id` is unique on rides, a retried `POST /rides` just returns the existing ride. We should also check the fare belongs to this rider, hasn't expired, and the rider doesn't already have an active ride.

---

### High-Level Design

We'll build this up one requirement at a time.

#### 1) Riders can enter a start and destination and get a fare estimate

When the rider types a destination, the app asks our backend for a price. They can then book it or walk away.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    RC["Rider Client<br/>(iOS/Android)"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    RS["Ride Service<br/>- Handles fare estimation"]
    MAP["3rd Party<br/>Mapping Service"]
    subgraph DB["DB"]
        FARE["Fare<br/>- id<br/>- userId<br/>- source<br/>- destination<br/>- price<br/>- eta"]
    end
    RC --> GW
    GW -->|"getFareEstimate()"| RS
    RS --> MAP
    RS --> DB
```

The components we need:

1. **Rider Client**: the iOS or Android app.
2. **API Gateway**: the single front door. It routes requests to the right service and handles authentication and rate limiting.
3. **Ride Service**: manages ride state. For now it just calculates fares. It calls a mapping API for distance and travel time, then applies our pricing model. We can treat the pricing logic as a black box.
4. **Third-party Mapping API**: something like Google Maps, used to get distance and travel time.
5. **Database**: for now it only stores Fares.

How it works:

1. The rider enters pickup and destination. The app calls `POST /fare`.
2. The API Gateway authenticates and rate-limits the request, then forwards it to the Ride Service.
3. The Ride Service asks the mapping API for distance and travel time and calculates a price.
4. It saves a new Fare in the database.
5. The Fare goes back to the rider, who decides whether to book.

#### 2) Riders can request a ride based on the estimate

Good news: no new services. We only add a Ride table.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    RC["Rider Client<br/>(iOS/Android)"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    RS["Ride Service<br/>- Handles fare estimation<br/>- Handles ride creation"]
    MAP["3rd Party<br/>Mapping Service"]
    subgraph DB["DB"]
        FARE["Fare<br/>- id<br/>- userId<br/>- source<br/>- destination<br/>- price<br/>- eta"]
        RIDE["Ride<br/>- rideId<br/>- riderId<br/>- driverId?<br/>- fareId<br/>- source<br/>- destination<br/>- status"]
    end
    RC --> GW
    GW -->|"getFareEstimate()<br/>requestRide()"| RS
    RS --> MAP
    RS --> DB
```

How it works:

1. The rider confirms. The app calls `POST /rides` with the `fareId`.
2. The API Gateway authenticates, rate-limits and forwards to the Ride Service.
3. The Ride Service creates a Ride linked to that Fare, with status **requested**.
4. It then kicks off matching so we can find a driver (next step).

#### 3) Riders get matched with a nearby, available driver

Now we need a few new pieces:

1. **Driver Client**: the driver's app. It receives ride requests and sends location updates.
2. **Location Service**: receives driver location updates, stores the latest position, and serves it to matching.
3. **Ride Matching Service**: takes a ride request and finds the best available drivers based on distance, availability, rating and so on. The ranking algorithm itself we can abstract away.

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
    RS["Ride Service<br/>- Handles fare estimation<br/>- Handles ride creation<br/>- Triggers matching workflow"]
    MAP["3rd Party<br/>Mapping Service"]
    RMS["Ride Matching Service<br/>- Matches drivers and riders"]
    LS["Location Service"]
    subgraph DB["DB"]
        FARE["Fare"]
        RIDE["Ride"]
        RIDER["Rider"]
        DRIVER["Driver<br/>- id<br/>- vehicle<br/>- name<br/>- location"]
    end
    RC --> GW
    DC --> GW
    GW -->|"getFareEstimate()"| RS
    GW -->|"updateLocation()"| LS
    RS --> MAP
    RS --> DB
    RS -->|"trigger matching"| RMS
    LS -->|"update driver locations"| DB
    RMS -->|"Get nearby drivers"| DB
```

How it works:

1. The rider confirms the ride with `POST /rides`.
2. The API Gateway authenticates and forwards to the Ride Service.
3. The Ride Service creates the Ride and calls the Ride Matching Service directly. We'll make this more reliable later.
4. Meanwhile, every driver keeps sending their location to the Location Service, which writes the latest lat/long to the database.
5. The Ride Matching Service queries for the closest available drivers and builds a ranked list.

#### 4) Drivers can accept or decline and navigate to pickup

One more service and we're done with the basics.

**Notification Service**: pushes ride requests to drivers in real time, using **APNs** for iOS and **FCM** for Android.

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
    RMS["Ride Matching Service<br/>- Matches drivers and riders"]
    LS["Location Service"]
    NS["Notification Service<br/>(APN, FCM)"]
    subgraph DB["DB"]
        FARE["Fare"]
        RIDE["Ride"]
        RIDER["Rider"]
        DRIVER["Driver<br/>- location"]
    end
    RC --> GW
    DC --> GW
    GW -->|"getFareEstimate()<br/>acceptOrDeclineRide()"| RS
    GW -->|"updateLocation()"| LS
    RS --> MAP
    RS --> DB
    RS -->|"trigger matching"| RMS
    LS -->|"update driver locations"| DB
    RMS -->|"Get nearby drivers"| DB
    RMS --> NS
    NS -.->|"Send driver noti to<br/>accept/decline ride"| DC
```

How it works:

1. The Ride Matching Service has its ranked list. It sends a notification to the top driver through APNs or FCM.
2. The driver opens the app and taps accept, which calls `PATCH /rides/:rideId`. If they decline, we notify the next driver on the list.
3. The API Gateway routes the request to the Ride Service.
4. The Ride Service sets the ride to **accepted**, records the driver, and returns the pickup location.
5. The driver navigates to the pickup using the phone's GPS.

This design works, but it falls over at scale. Two million location writes per second into the main database, direct calls between services, and timers kept in memory are all problems. That's what the deep dives fix.

---

### Potential Deep Dives

Now we use the non-functional requirements to harden the design. How much you lead here depends on level. At mid-level the interviewer may drive. At senior and staff, you should spot these problems yourself.

#### 1) How do we handle frequent location updates and fast "nearby drivers" searches?

Our current design has two big problems:

1. **Too many writes.** 10 million drivers pinging every 5 seconds is about 2 million writes per second. PostgreSQL or DynamoDB would either fall over or cost a fortune. On DynamoDB on-demand that's **over $200k a day**.
2. **Slow queries.** Finding "drivers within 3 km" on plain lat/long columns means a full table scan, calculating the distance to every driver. Even with an index, a normal B-tree sorts by one column at a time. It can narrow down latitude, but then it still scans every driver in that latitude band around the whole planet.

##### Bad solution: write every update straight to the database

**Approach.** This is what our high-level design does. Every ping is a database write, and proximity search runs on raw lat/long.

**Challenges.** It can't keep up with the write volume, and searches are slow. Expect overload, high latency and a bad experience.

##### Good solution: batch the writes and use a geospatial database

**Approach.** Instead of writing every ping, collect updates for a few seconds and write them in one batch. For search, use a database with a spatial index such as a **quadtree**. A quadtree splits the map into four squares, and keeps splitting any square that has too many drivers in it, so finding "who's near me" only looks at a few squares. With PostgreSQL, the **PostGIS** extension gives us this without adding a new database.

**Challenges.** Batching adds delay. The database might show where a driver was several seconds ago, which leads to worse matches.

##### Great solution: an in-memory geospatial store (Redis)

**Approach.** Use **Redis**, which has built-in geo commands. Each ping becomes a cheap `GEOADD`, and `GEOSEARCH` returns drivers within a radius.

Under the hood, Redis turns each latitude/longitude pair into a single number called a **geohash** and stores it in a sorted set (member = `driverId`, score = geohash). Nearby places usually get similar numbers, so "find everyone near this point" becomes "look at a few small ranges of numbers". That turns a hard 2-D search into a simple 1-D lookup.

We don't need batching anymore. Redis handles this volume easily (shard by region to reach 2M per second), and every `GEOADD` overwrites the driver's previous position, so we always have the latest one.

```text
# driver ping (careful: longitude comes first)
GEOADD drivers:geo:{sf} -122.4194 37.7749 driver:42
ZADD   drivers:lastseen:{sf} 1798000000 driver:42

# 20 nearest drivers within 3 km of the pickup
GEOSEARCH drivers:geo:{sf} FROMLONLAT -122.4194 37.7749 BYRADIUS 3 km ASC COUNT 20 WITHDIST
```

What about drivers who go offline without telling us? Entries in a sorted set can't expire on their own. So we keep a second sorted set with each driver's last update time, and a small background job removes anyone we haven't heard from in about 30 seconds from both sets.

*(extra)* The geo index tells us *where* drivers are, not *whether they're free*. Either take drivers out of the geo set while they're on a trip, or filter the search results by driver status.

**Challenges.** Durability. Redis keeps data in memory, so a crash can lose it. We can soften that by:

1. Turning on Redis persistence (RDB snapshots or AOF) to save data to disk.
2. Running replicas with **Redis Sentinel**, which promotes a replica if the main node dies.

Honestly, even a total loss isn't a disaster. Every active driver sends their location again within about 5 seconds, so the index rebuilds itself almost immediately. The data that really matters (rides and fares) is safe in the database.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    DC["Driver Client<br/>(iOS/Android)"]
    GW["API Gateway & Load Balancer"]
    LS["Location Service"]
    RMS["Ride Matching Service<br/>- Matches drivers and riders"]
    LDB[("Location DB<br/>- Redis<br/>- Stores drivers current<br/>locations as lat/long")]
    DC --> GW
    GW -->|"updateLocation()"| LS
    LS -->|"GEOADD"| LDB
    RMS -->|"Fetch closest drivers"| LDB
```

*(extra)* If the interviewer pushes on spatial indexes, know the main options:

| Index | The idea in one line | Good at | Watch out for | Used by |
|---|---|---|---|---|
| Geohash | Turn lat/long into one sortable number | Works on any sorted index; simple | Points near a cell edge: also check the 8 neighbouring cells | Redis, Elasticsearch |
| Quadtree | Keep splitting busy squares into four | Adapts to density (small cells downtown, big ones in the countryside) | Usually a custom in-memory structure | Custom location services |
| R-tree | A tree of bounding boxes | Any shape, nearest-neighbour queries | Expensive when points move constantly | PostGIS |
| S2 / H3 | Cells drawn on a sphere (squares or hexagons) | Even cell sizes; hexagon neighbours are all the same distance away | Another library to learn | Google (S2), Uber (H3) |

#### 2) How do we reduce location update load without losing accuracy?

Most candidates have drivers ping every 5 seconds no matter what. The follow-up is: can we send fewer pings and still be accurate?

##### Great solution: adaptive update intervals

**Approach.** Let the driver app decide how often to send its location, based on what the driver is doing. If they're parked, send rarely. If they're moving fast, turning a lot, or about to pick someone up, send more often.

For example *(numbers are illustrative)*:

| Driver is... | Send location every |
|---|---|
| Offline | never |
| Online, parked | 15–30 s |
| Driving, available | ~5 s |
| Moving fast, turning, near a pickup or on a trip | 2–4 s |

*(extra)* Other tricks: only send after moving more than a few metres, and keep one long-lived connection (WebSocket or gRPC stream) open instead of making a new HTTPS request each time.

**Challenges.** Getting the algorithm right is hard. You're balancing accuracy, battery and server load, and it needs real testing.

> **Don't neglect the client.** Many candidates draw a tiny "client" box and move on. Often the client is where the scaling win is: adaptive pings here, chunking and compression in a file-upload system like Dropbox.

#### 3) How do we stop two ride requests from reaching the same driver at once?

This is our consistency requirement. A ride is offered to **one driver at a time**, a driver sees **one request at a time**, and the driver has **10 seconds** to respond before we move on.

If you've done the Ticketmaster problem, this is the same thing: hold a seat for one buyer for a few minutes at checkout.

##### Bad solution: lock in application memory

**Approach.** Each Ride Matching Service instance remembers which drivers it has "locked" and starts its own 10-second timer.

**Challenges.**

- **No coordination.** Instances don't know about each other's locks, so two of them can send requests to the same driver.
- **Stuck locks.** If an instance crashes while holding a lock, nobody else knows about it, and the driver could stay locked forever.
- **Gets worse with scale.** More instances means more chances for these races.

##### Good solution: lock in the database

**Approach.** Store the lock as a driver status. When we send a request, set the driver to `outstanding_request` inside a transaction. On accept, mark them busy. On decline, mark them available again. A timer in the service resets the status if the driver doesn't answer in 10 seconds.

**Challenges.** The timer still lives in memory. If the service crashes or restarts, the timer is gone and the driver stays locked. A cron job that sweeps up expired locks fixes this, but it adds complexity and delay.

##### Great solution: distributed lock with a TTL

**Approach.** Use Redis as a shared lock. Before sending a request to a driver, the Ride Matching Service tries to create a lock for that driver that **expires after 10 seconds** (the TTL). If it gets the lock, no other instance can send that driver a request until the lock is released or expires.

- Driver accepts in time: update the ride to accepted in the database and release the lock.
- Driver declines: release the lock.
- Driver doesn't respond: the lock simply expires. No timer to lose.

```text
# only succeeds if no one else holds this driver
SET lock:driver:42 ride:9001 NX PX 10000
```

**Challenges.** We now depend on Redis being up and fast. That needs monitoring and failover. But since locks only last 10 seconds, losing them isn't a big deal. This is a reasonable trade-off.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    RMS["Ride Matching Service<br/>- Matches drivers and riders"]
    LDB[("Location DB<br/>- Redis")]
    LOCK[("Distributed Lock<br/>- Redis<br/>- Check if a driver has an<br/>outstanding ride request")]
    NS["Notification Service<br/>(APN, FCM)"]
    DC["Driver Client<br/>(iOS/Android)"]
    RMS -->|"Fetch closest drivers"| LDB
    RMS -->|"lock driver, TTL 10s"| LOCK
    RMS --> NS
    NS -.->|"Send driver noti to<br/>accept/decline ride"| DC
```

*(extra)* **The lock coordinates, but the database decides.** Picture this: the lock expires at 10.0 seconds, we offer the ride to the next driver, and the first driver taps accept at 10.1 seconds. To make sure only one of them wins, the final assignment is a conditional update:

```sql
UPDATE rides
   SET driver_id = :driverId, status = 'ACCEPTED'
 WHERE id = :rideId AND status = 'REQUESTED';   -- 0 rows updated = someone else already won
```

Redis replication is asynchronous, so a failover can occasionally lose a lock. That's fine, because this database check still prevents a double booking.

#### 4) How do we make sure no ride requests get dropped at peak times?

Two things can go wrong. A big event ends and thousands of people request rides at once. Or a Ride Matching Service instance crashes while holding requests in memory.

##### Bad solution: no queue

**Approach.** Handle requests as they arrive, first come first served. This is what the high-level design does today.

**Challenges.** A sudden spike can overwhelm the matching service faster than we can add servers, and requests get dropped. Worse, if an instance crashes, every request it was working on is lost, and those riders wait for a match that never comes.

##### Great solution: a queue with dynamic scaling

**Approach.** Put every ride request on a queue such as **Kafka**. The Ride Matching Service reads from it. When the queue gets long, we add more matching instances. We also split the queue by region so each area is handled in parallel.

The key detail: we only **commit the Kafka offset after we've found a match**. If an instance dies halfway through, the request is still in the queue and another instance picks it up. Nothing gets lost.

*(extra)* That means a request may be processed twice, so matching should first check that the ride is still `REQUESTED` before acting on it.

**Challenges.**

- Running a queue is real work. Use a managed service like Amazon SQS, Amazon MSK or Confluent Cloud.
- In a first-in-first-out queue, one slow request can hold up everyone behind it. A priority queue, or more and smaller partitions, helps.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    RS["Ride Service<br/>- Triggers matching workflow"]
    Q[["Match Queue<br/>(Kafka, partitioned by region)"]]
    RMS["Ride Matching Service<br/>(scales on queue length)"]
    RS -->|"ride request"| Q
    Q --> RMS
```

*(extra)* For the "100k requests from one stadium" case, you can add: rate-limit each rider at the gateway, let the queue absorb the spike while riders see "Finding your driver...", split the busy area into smaller cells, and use **surge pricing** to calm demand and attract drivers.

#### 5) What happens if a driver doesn't respond in time?

Accept and decline work fine. But what if the driver's phone is face down on the seat? The ride needs to move to the next driver automatically.

> Anything with a human step and a timeout is a strong hint for the **multi-step process** pattern, also called durable execution. Fun fact: Uber wrote **Cadence**, and its creators went on to build **Temporal**, the leading tool for exactly this.

##### Good solution: a delay queue

**Approach.** When we send a request to a driver, we also put a message on a delay queue (like Amazon SQS) that shows up after 10 seconds. When it arrives, we check if the ride is still unassigned. If it is, we send the request to the next driver and schedule another delayed message.

**Challenges.** Lots of delayed messages to keep track of, and they need to be ignored if the driver already accepted. If the driver accepts just before the message fires, we must make sure we don't reassign the ride by mistake.

##### Great solution: durable execution (Temporal or AWS Step Functions)

**Approach.** Model matching for each ride as a **workflow**. The workflow engine saves its progress and timers, so if a server crashes, the workflow picks up where it left off on another one.

The workflow does this:

1. Send the request to the first driver.
2. Wait up to 10 seconds.
3. If the driver accepts, we're done.
4. If they decline or don't answer, move to the next driver.
5. Keep going until someone accepts or we run out of drivers (or hit the 1-minute limit).

```python
def match_ride(ride_id):
    for driver in nearby_ranked_drivers(ride_id):
        if not lock_driver(driver, ride_id, ttl_seconds=10):
            continue                          # driver already has an offer
        send_offer(driver, ride_id)
        reply = wait_for_reply(timeout_seconds=10)
        if reply == "ACCEPT" and assign_driver(ride_id, driver):
            return "MATCHED"
        unlock_driver(driver, ride_id)
    mark_no_driver_found(ride_id)
```

*(extra)* Between rounds, search again with a slightly bigger radius, since drivers move and new ones come online.

**Challenges.** It's another system for the team to learn, run and monitor. For something as important as ride matching, where every dropped request is lost revenue, it's usually worth it.

#### 6) How do we scale further for lower latency and more throughput?

##### Bad solution: vertical scaling

**Approach.** Buy bigger machines.

**Challenges.** It's expensive, upgrades need downtime, there's a hard limit to how big a machine can get, and one machine is a single point of failure. In an interview, it's barely worth mentioning.

##### Great solution: horizontal scaling with geo-sharding

**Approach.** Add more servers and **split everything by geography**: services, queues and databases. This works because rides are local. A rider in Mumbai never needs a driver in London. Bonus: running each region close to its users also cuts latency. Add read replicas for read-heavy data like ride history.

The only time we need to ask more than one shard is when a pickup is near a region border. Then we search the neighbouring shard too and merge the results.

**Challenges.** Keeping shards balanced is hard: New York gets far more traffic than a small town. **Consistent hashing** helps spread data and makes rebalancing easier, and replication keeps things available when a server fails.

---

### Final Design

After applying the "Great" solutions, the whiteboard should look roughly like this:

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
    subgraph DB["DB (DynamoDB or PostgreSQL) - Stores Fare & Ride objects"]
        FARE["Fare<br/>- id<br/>- userId<br/>- source<br/>- destination<br/>- price<br/>- eta"]
        RIDE["Ride<br/>- rideId<br/>- riderId<br/>- driverId?<br/>- fareId<br/>- source<br/>- destination<br/>- status"]
        RIDER["Rider<br/>- id"]
        DRIVER["Driver<br/>- id<br/>- vehicle<br/>- name"]
    end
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

| Component | What it does |
|---|---|
| API Gateway & Load Balancer | Routing, authentication, rate limiting |
| Ride Service | Fare estimates, creating rides, recording accept/decline |
| 3rd Party Mapping Service | Distance, travel time, routes |
| DB (DynamoDB or PostgreSQL) | Riders, drivers, fares, rides. Sharded by region |
| Location Service | Takes in driver pings and writes them to Redis |
| Location DB (Redis) | Latest position of every driver |
| Match Queue (Kafka) | Holds ride requests so none get lost. Partitioned by region |
| Ride Matching Service | Finds nearby drivers, locks one, sends the offer, waits, moves on. Runs as a durable workflow |
| Distributed Lock (Redis) | Makes sure a driver only has one offer at a time (10 s TTL) |
| Notification Service | Pushes offers to drivers through APNs / FCM |

#### The whole flow, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant R as Rider App
    participant RS as Ride Service
    participant Q as Match Queue
    participant M as Ride Matching
    participant G as Location DB
    participant L as Distributed Lock
    participant D as Driver App
    R->>RS: POST /fare (pickup, destination)
    RS-->>R: Fare (price, ETA)
    R->>RS: POST /rides (fareId)
    RS->>RS: save Ride as REQUESTED
    RS->>Q: add ride request
    RS-->>R: Ride (finding your driver)
    Q->>M: pick up request
    M->>G: find closest drivers
    loop until a driver accepts or about 1 minute passes
        M->>L: lock next driver for 10 s
        M->>D: send offer (via Notification Service)
        alt driver accepts within 10 s
            D->>RS: PATCH /rides/rideId accept
            RS->>RS: set ACCEPTED only if still REQUESTED
            RS-->>D: pickup location
            RS->>M: ride accepted, stop matching
        else driver declines or doesn't answer
            M->>L: release lock (or let it expire)
        end
    end
```

#### Ride lifecycle *(extra)*

```mermaid
stateDiagram-v2
    [*] --> REQUESTED: rider requests
    REQUESTED --> ACCEPTED: driver accepts
    REQUESTED --> NO_DRIVER_FOUND: 1 minute passes
    REQUESTED --> CANCELLED: rider cancels
    ACCEPTED --> ARRIVED: driver at pickup
    ACCEPTED --> CANCELLED: someone cancels
    ARRIVED --> IN_PROGRESS: rider gets in
    IN_PROGRESS --> COMPLETED: drop-off
    COMPLETED --> [*]
    CANCELLED --> [*]
    NO_DRIVER_FOUND --> [*]
```

Each step only happens if the ride is in the expected state (`... WHERE status = 'ACCEPTED'`), so two people can't push it in different directions at once.

---

### More Follow-up Questions *(extra)*

**How does the rider see the driver moving on the map?**
For drivers on an active ride, the Location Service also publishes each position to a channel for that ride (Redis Pub/Sub, for example). The rider's app keeps a WebSocket or SSE connection open and receives those updates. The app smooths the movement between points. It's cheap because each driver only has one rider watching.

**How would you add surge pricing?**
Split the map into cells (Uber uses H3 hexagons). Count demand (ride requests) and supply (free drivers) in each cell over the last few minutes, and turn the ratio into a price multiplier. Save the multiplier on the Fare, and make Fares expire after a few minutes so nobody can hang on to an old, cheaper quote.

**`GEOSEARCH` gives straight-line distance. How do you rank drivers?**
Use it as a quick first filter to get the nearest 20 or so. Then ask a routing engine for the actual driving time for those few (rivers and one-way streets matter) and rank by that, plus things like rating.

**Which database for rides and fares?**
Ride traffic is small but needs transactions or conditional updates. PostgreSQL sharded by region and DynamoDB with conditional writes both work. What matters is that location pings don't go there.

**What if the Redis location store goes down?**
A replica takes over. Even if everything is lost, drivers refill it within about 5 seconds. Matching is degraded briefly, but no rides are lost.

**What if the driver's app crashes mid-trip?**
The ride lives on the server, so the app reloads it on reconnect. The phone keeps recording GPS points while offline and uploads them later, so we can still work out the route and fare.

**Push notifications or WebSockets for ride offers?**
Push (APNs/FCM) reaches an app in the background but can be slow and isn't guaranteed. Drivers usually keep the app open, so a WebSocket is faster and lets the phone confirm it received the offer. Use push as a backup. Ideally the 10-second timer starts when the phone confirms receipt.

**Match each request right away, or batch them?**
Matching immediately is simple and fast. In busy areas, waiting a couple of seconds and matching a batch of riders to a batch of drivers together gives a better overall result (less total pickup time), at the cost of a little delay.

**How do you pick the search radius?**
Start small, around 2–3 km. If there aren't enough free drivers, widen it step by step until the 1-minute limit.

---

### What is Expected at Each Level?

**Mid-level (E4).** Mostly breadth (about 80% breadth, 20% depth). Clear API and data model, a working high-level design, and an understanding that we need some kind of spatial index for location search (the exact one is optional). At least the "good" solution for locking drivers. It's fine if the interviewer drives the later deep dives.

**Senior (E5).** About 60% breadth, 40% depth. Move quickly through the high-level design, then go deep on **at least two** of: fast location search, driver locking, and request queueing. Use a distributed cache for locks, talk about sharding and replication, and explain your trade-offs clearly.

**Staff+ (E6+).** About 40% breadth, 60% depth. Go deep on **three or more** areas, spot problems before you're asked, and bring real-world experience. The interviewer should only need to focus the discussion, not steer it. A great sign: the interviewer learns something new.

---

### Common Mistakes

- Sending `userId`, timestamps or the price from the client.
- Writing every location ping into the main database and indexing lat/long with a normal B-tree.
- Forgetting to clean up drivers who went offline.
- Keeping locks or timers in a single server's memory.
- No queue, so requests are lost during spikes or crashes.
- *(extra)* Relying only on the Redis lock, without a conditional update when the driver accepts.
- Ignoring the client (sending a ping every 5 seconds no matter what).
- Spending time on payments or ratings before the core flow works.
- Offering "bigger servers" as the scaling plan.

---

### Real-World Trivia *(extra)*

Nice to drop in at senior or staff level. Don't build your answer around it.

- **H3**, the hexagon-based map grid, was created and open-sourced by Uber in 2018. They use it for surge pricing and analytics.
- **Cadence** was Uber's workflow engine. Its creators later forked it into **Temporal**.
- Uber's early dispatch system reportedly used Google's **S2** cells for location indexing and **Ringpop** to spread work across servers.

[Back to index](#index)

---

## 20. Design a URL Shortener (Bitly) <a id="topic-url-shortener"></a>

> Based on the [Hello Interview Bitly breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/bitly) and the [video walkthrough](https://youtu.be/iUU4O1sWtJA). Short version: [20-url-shortener-recap.md](20-url-shortener-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Easy

---

### Understanding the Problem

**What is Bitly?** Bitly takes a long, ugly URL and gives you back a short one, like `short.ly/abc123`. Anyone who clicks the short link lands on the original page. The real product also shows click analytics.

This is the classic "first" system design question. It's small enough that we can slow down and explain the basics (hashing, indexes, caching, counters) that bigger problems take for granted.

#### Functional Requirements

Start by agreeing on what we're building. For a product like this, functional requirements are the "Users should be able to..." statements. Keep it to the top few and park the rest.

**Core requirements**

1. Users should be able to submit a long URL and get back a short one.
   - Optionally, they can pick a custom alias (for example `short.ly/my-custom-alias`).
   - Optionally, they can set an expiration date.
2. Users should be able to visit the short URL and be sent to the original one.

**Below the line (out of scope)**

- User authentication and account management.
- Analytics on clicks (counts, countries and so on).

These are out because they add complexity without being part of the core job: shorten, then redirect. In a real interview, mention them so the interviewer can pull one back in if they want.

*(extra)* Good clarifying questions to ask up front:

- Do short links ever change destination after creation? Assume no. That makes caching easy.
- Is it fine for the same long URL to get several different short codes? Assume yes.
- Do we care if someone can guess other people's short codes? Worth asking. It changes how we generate codes.

#### Non-Functional Requirements

Non-functional requirements are the "The system should..." statements. They're the qualities that drive the deep dives later.

**Core requirements**

1. The system should guarantee **unique short codes**. One short code points to exactly one long URL.
2. Redirects should be **fast**: under about 100 ms.
3. The system should be **highly available**, around 99.99%. We prefer availability over consistency.
4. The system should **scale to 1 billion short URLs and 100 million daily active users**.

**Below the line (out of scope)**

- Consistency of real-time analytics.
- Security features like spam detection and blocking malicious URLs.

The one thing to say out loud here: this system is **heavily read-skewed**. People click links far more often than they create them. A ratio like 1,000 clicks for every new link is a fair guess. That single fact shapes caching, the database choice and how we split services later.

#### Back-of-the-envelope numbers

The source works these out during the deep dives. They're collected here so you have them in one place.

- **Reads.** 100M DAU times about 5 redirects each is 500M redirects a day, or **~6k per second** on average. Traffic isn't flat, so plan for peaks around 100x that: **~600k reads per second**.
- **Writes.** Maybe **100k new URLs a day**. That's roughly **1 write per second**. Tiny.
- **Storage.** A row is about 200 bytes (short code, long URL, timestamps, alias). Round up to 500 bytes for extra metadata. 1B rows times 500 bytes is **~500 GB**. That fits comfortably on one modern database server.
- **Code length.** 1B in base62 is only 6 characters. Six characters cover about 56 billion codes, and seven cover about 3.5 trillion.

So reads are the hard part, writes are easy, and data size is not a problem.

---

### The Set Up

#### Planning the Approach

Same plan as any product question. Build the design one functional requirement at a time, then use the non-functional requirements to choose the deep dives. Get something working before you optimise it.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10 min |

#### Core Entities

A short list is enough at this stage. We'll fill in columns during the high-level design. Tell the interviewer that's your plan.

1. **Original URL**: the long URL the user wants to shorten.
2. **Short URL**: the short link we hand back and the user shares.
3. **User**: whoever created the short URL.

#### API

Go through the functional requirements one by one and define the endpoint for each. Most of the time you'll use REST, and the main decision is picking the right HTTP verb: POST to create, GET to read, PUT to update, DELETE to remove.

**Shorten a URL.** We're creating a new mapping in the database, so this is a POST. It takes the long URL plus the two optional fields and returns the short URL.

```text
POST /urls -> { short_url }
Body: {
  long_url,
  custom_alias?,     // optional
  expiration_date?   // optional
}
```

**Follow a short URL.** We're reading an existing mapping, so this is a GET. Instead of returning JSON, the server answers with a redirect to the long URL.

```text
GET /{short_code} -> HTTP 302 redirect to the original long URL
```

We'll explain why 302 and not 301 in the high-level design.

*(extra)* Even though auth is out of scope, the creator of a link should come from the session or token, not from a `userId` field in the body. Anyone can edit a request body.

---

### High-Level Design

We'll build this up one requirement at a time.

#### 1) Users can submit a long URL and get a short one back

Users hand us a long URL and expect something short in return. For now we'll treat "make a short code" as a magic function and come back to it in the deep dives.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    PS["Primary Server<br/>Write: 1) generate short url<br/>2) save to DB"]
    subgraph DB["Database"]
        URLS["Urls<br/>- short url code (or custom alias)<br/>- original url<br/>- creationTime<br/>- expirationTime?<br/>- createdBy"]
    end
    C -->|"POST /urls"| PS
    PS --> DB
```

The components we need:

1. **Client**: the web or mobile app the user interacts with.
2. **Primary Server**: receives requests and runs all the business logic, like validating URLs and creating short codes.
3. **Database**: stores the mapping from short code to long URL, along with custom aliases and expiration dates.

How it works:

1. The client sends `POST /urls` with the long URL and the optional alias and expiration date.
2. The Primary Server checks that the long URL is well formed. A small library like `is-url` or a simple check is enough.
3. If the user gave a custom alias, we use it as the short code, but only after checking nobody already has it. Otherwise we generate a short code (the magic function for now).
4. We insert a row with the short code (or alias), the long URL, the creation time and the expiration date.
5. We return the short URL to the client.

A couple of details worth mentioning:

- **Deduplication is optional.** We could check whether this long URL was already shortened and return the old code. Most shorteners don't, because different users want their own expiry, their own alias or their own analytics. It's a trade of storage for features.
- **Keep aliases and generated codes apart.** A custom alias could clash with a code we generate later. One easy fix is to give generated codes a prefix character that aliases aren't allowed to use. Another is to keep them in separate namespaces.

#### 2) Users can visit the short URL and land on the original

The short URL lives on a domain we own, say `short.ly`. So every request to `short.ly/abc123` comes to our Primary Server.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    PS["Primary Server<br/>Write: 1) generate short url<br/>2) save to DB<br/>Read: 1) look up original url in DB<br/>2) return with 302 redirect"]
    subgraph DB["Database"]
        URLS["Urls<br/>- short url code (or custom alias)<br/>- original url<br/>- creationTime<br/>- expirationTime?<br/>- createdBy"]
    end
    C -->|"POST /urls<br/>GET /{short_code}"| PS
    PS --> DB
```

How it works:

1. The browser sends `GET /abc123` to our server.
2. The Primary Server looks up `abc123` in the database.
3. If we find it and it hasn't expired (compare now with the stored expiration time), we grab the long URL. If it has expired, we answer **410 Gone**.
4. We send back an HTTP redirect pointing at the long URL. The browser follows it automatically, so the user barely notices.

For expired links, a background job can delete old rows every so often, or we can just leave them with their expiration date. The more important part is that any cache entry should expire no later than the link itself, so we never redirect to something that's already dead.

**301 or 302?** There are two redirect codes we could use:

- **301 Moved Permanently.** Tells the browser the move is permanent. Browsers cache it, so the next click may skip our server entirely.
- **302 Found.** Tells the browser the move is temporary. Browsers don't cache it, so every click comes back through us.

Either way the response is just a status line plus a `Location` header:

```text
HTTP/1.1 302 Found
Location: https://www.original-long-url.com
```

We'll pick **302**, for three reasons:

1. We keep control. We can change, expire or delete a link and it takes effect immediately.
2. Browsers won't hold on to a stale redirect after we change or remove a link.
3. Every click hits us, so we could count clicks later (analytics is out of scope, but it keeps the door open).

*(extra)* The cost of 302 is more traffic to our servers. That's exactly why the next deep dive on fast redirects matters.

---

### Potential Deep Dives

We now have a basic system that works. Let's look back at the non-functional requirements and fix what's still weak: uniqueness, latency and scale.

#### 1) How do we make sure short URLs are unique?

We skipped over code generation earlier. Now it's the main event. We want three things:

1. Codes must be **unique**.
2. Codes should be **as short as possible**. It's a URL shortener, after all.
3. Codes should be **cheap to generate**.

##### Bad solution: use a prefix of the long URL

**Approach.** Take the first N characters of the long URL and use them as the code. With N = 8, `www.linkedin.com/in/someone` becomes `short.ly/www.link`.

**Challenges.** This fails uniqueness right away. Every URL that starts with the same 8 characters maps to the same short code. When someone visits `short.ly/www.link`, we have no idea which LinkedIn profile they meant.

##### Good solution: random number or hash function

**Approach.** We need some randomness, also called entropy, so codes spread out and rarely clash.

A **random number generator** is the first idea: pick a random number for each new URL. On its own, though, it doesn't give enough entropy to trust it for uniqueness.

A better option is a **hash function** like SHA-256. A hash turns any input into a fixed-size output that looks random. It's also **deterministic**: the same long URL always gives the same hash. That's nice if you want deduplication for free. It's bad if you want several codes per URL or don't want codes to be guessable. In that case, mix a secret salt into the hash (an HMAC).

We then encode the hash in **base62** and keep the first N characters. Base62 uses `a-z`, `A-Z` and `0-9`. We skip base64's `+` and `/` because `/` is a path separator and `+` can turn into a space in query strings. With N = 8 we get 62^8, about 218 trillion possible codes.

Here's the idea in pseudo code:

```python
def make_code(long_url):
    url = canonicalize(long_url)     # lowercase host, drop default port, tidy trailing slash
    digest = sha256(url)
    return base62(digest)[:8]        # keep 8 characters
```

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    PS["Primary Server<br/>Write: 1) generate short url<br/>2) save to DB<br/>Read: 1) look up original url in DB<br/>2) return with 302 redirect"]
    HF["Hash Function"]
    subgraph DB["Database"]
        URLS["Urls<br/>- short url code (or custom alias)<br/>- original url<br/>- creationTime<br/>- expirationTime?<br/>- createdBy"]
    end
    C -->|"POST /urls<br/>GET /{short_code}"| PS
    PS --> HF
    PS --> DB
```

**Challenges.** Collisions still happen, and they get more likely as we fill up. If there are |S| possible codes and n are already taken, the next random code collides with probability n / |S|. At a billion URLs that stops being negligible.

Making codes longer lowers the odds, but then they aren't short anymore. Checking for collisions adds a database round trip on every insert. So we're stuck balancing unique, short and fast, and we can't max out all three.

The practical fix is to put a **UNIQUE constraint** on the short code column. If the insert fails because the code exists, add a random salt and try again. Cap it at 3 to 5 retries, then fall back to another strategy or return an error.

##### Great solution: a unique counter with base62 encoding

**Approach.** The simplest way to never collide is to never reuse a number. Keep a counter, add one for every new URL, and base62-encode the result.

**Redis** is a great home for this counter. It runs commands one at a time on a single thread, so there are no race conditions. Its `INCR` command adds one and returns the new value in a single atomic step. If two requests arrive at the same moment, one gets 1000 and the other gets 1001. Never the same number.

```text
INCR url_counter        # returns 1000000000
# base62(1000000000) = "15ftgG"
```

Every value is unique, so there are no collision checks. Incrementing and encoding are both cheap. And we can decode a code back to its number if that's ever useful.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    PS["Primary Server<br/>Write: 1) generate short url<br/>2) save to DB<br/>Read: 1) look up original url in DB<br/>2) return with 302 redirect"]
    CNT["Counter"]
    subgraph DB["Database"]
        URLS["Urls<br/>- short url code (or custom alias)<br/>- original url<br/>- creationTime<br/>- expirationTime?<br/>- createdBy"]
    end
    C -->|"POST /urls<br/>GET /{short_code}"| PS
    PS --> CNT
    PS --> DB
```

**Challenges.**

- **One global counter is a coordination problem.** Once we run many servers, they all need to agree on the next value. We'll solve this in the scaling deep dive.
- **Codes are predictable.** If yours is `abc123`, the next one is probably `abc124`. An attacker could walk through every code and discover every link. If that matters, scramble the number with a reversible step (for example XOR with a secret key) before encoding. Or accept it, since short links are usually meant to be public anyway.
- **Codes grow over time.** Is that a problem? Not really. One billion in base62 is `15ftgG`, just 6 characters. Six characters last until about 56 billion URLs. After that we move to 7, which covers about 3.5 trillion.

#### 2) How do we make redirects fast?

With a billion rows, the naive lookup compares the short code against every row. That's a **full table scan**, and it's far too slow.

##### Good solution: add an index

**Approach.** An index is like the table of contents in a book. The database keeps a separate, sorted list of short codes, each pointing to its row. So it can jump straight to the right one instead of reading everything.

1. **B-tree index.** Most relational databases use these by default. An index on the short code column gives O(log n) lookups, which stays fast even with billions of rows.
2. **Primary key.** Even better, make the short code the primary key. That gives us the index automatically and also enforces uniqueness, which we wanted anyway.

**Challenges.** Lookups are now fast, but every redirect still goes to disk. SSDs are quick (about 100k IOPS, meaning input/output operations per second), so speed per query isn't really the issue. Volume is.

Remember the numbers: about 6k redirects per second on average, and ~600k per second at peak. A single database instance will struggle with that, and heavy read load would also slow down writes.

##### Great solution: an in-memory cache

**Approach.** Put a cache like **Redis** or **Memcached** between the server and the database. The key is the short code and the value is the long URL.

When a redirect comes in:

1. Check the cache. If it's there (a **cache hit**), redirect right away.
2. If not (a **cache miss**), read from the database, put the result in the cache, then redirect.

This pattern is called **cache-aside**. It works so well here because memory is so much faster than disk:

| Storage | Time per read | Reads per second |
|---|---|---|
| Memory | ~100 ns | millions |
| SSD | ~0.1 ms | ~100k |
| HDD | ~10 ms | ~100–200 |

So memory is about 1,000 times faster than an SSD and about 100,000 times faster than a spinning disk.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    PS["Primary Server<br/>Write: 1) generate short url<br/>2) save to DB<br/>Read: 1) look up original url in DB<br/>2) return with 302 redirect"]
    RNG["Random num generator"]
    CACHE[("Cache<br/>(redis)<br/>key: short_code<br/>value: original_url")]
    subgraph DB["Database"]
        URLS["Urls<br/>- short url code (or custom alias)<br/>- original url<br/>- creationTime<br/>- expirationTime?<br/>- createdBy"]
    end
    C -->|"POST /urls<br/>GET /{short_code}"| PS
    PS --> RNG
    PS -->|"1. check cache"| CACHE
    PS -->|"2. check DB"| DB
```

**Challenges.**

- **Invalidation.** Keeping the cache in sync with updates and deletes can be tricky. Here it's mostly a non-issue because links rarely change. Just make sure cache entries expire no later than the link does.
- **Warm-up.** A fresh cache is empty, so early requests still hit the database.
- **Memory limits.** We can't cache everything forever. We need to choose a size and an eviction policy, such as **LRU** (least recently used: throw out what nobody has asked for lately).
- **More moving parts.** Be ready to talk through these trade-offs with the interviewer.

*(extra)* Popularity is very uneven. A small share of links gets most of the clicks, so even a modest cache gets a high hit rate. You can also cache "this code doesn't exist" for a short time, so bots hammering random codes don't all fall through to the database.

##### Great solution: CDN and edge computing

**Approach.** Serve the short domain through a **CDN** (content delivery network), which has servers called points of presence (PoPs) all over the world. The CDN caches short-code-to-URL mappings close to users. We can go one step further and run the redirect logic itself at the edge, with something like **Cloudflare Workers** or **AWS Lambda@Edge**.

For popular links, the redirect happens near the user and never reaches our servers. That cuts latency a lot.

**Challenges.**

- Keeping every edge node's cache correct, especially when a link expires or is deleted, is hard.
- Edge functions take extra setup and have limits on run time, memory and available libraries.
- CDNs and edge compute can get expensive at high traffic.
- Debugging and monitoring is harder when the logic runs in hundreds of places.

This is a trade of cost and complexity for speed. Whether it's worth it depends on how price-sensitive the company is and how much the extra milliseconds matter.

*(extra)* Edge caching only really works with redirects the edge is allowed to cache. With a pure 302 and no cache headers, you'd set a short cache lifetime at the CDN yourself. It's the same control-versus-speed trade-off as 301 versus 302.

#### 3) How do we scale to 1B URLs and 100M DAU?

The cache already handles most of the read load. Let's look at the database, the servers and the counter.

**The database.** As we worked out, 1B rows at about 500 bytes each is **~500 GB**. That fits on a modern SSD with room to spare. The number of URLs on the internet sets a rough ceiling, so it will grow, but slowly. If we ever outgrow one machine we can shard, but a single Postgres instance is fine for now.

**Which database?** Honestly, almost any. Reads go to the cache, and writes are about 1 per second (100k a day). Postgres, MySQL and DynamoDB all work. Pick what you know best. If you don't have a favourite, say Postgres.

**What if the database goes down?** Always worth raising. Two options:

1. **Replication.** Keep identical copies on other servers. If the main one dies, switch to a replica. The catch is making sure the app can talk to whichever copy is live, which adds operational work.
2. **Backups.** Take regular snapshots and store them somewhere else, so we can restore after a disaster. Same catch: restoring and switching over has to be planned and tested.

**Split reads from writes.** Reads vastly outnumber writes, so we break the Primary Server into two services:

- A **Read Service** that handles redirects.
- A **Write Service** that creates short URLs.

Now we can scale each one on its own. We **scale horizontally**, meaning we add more instances of a service and spread requests across them, instead of buying a bigger machine. An **API Gateway** sits in front and sends each request to the right service.

**But what about the counter?** Here's the catch. With many Write Service instances, they all need to agree on the next number, or two of them will hand out the same code. So the counter needs one shared source of truth.

We keep it in a **single central Redis**. Each Write Service instance asks Redis for the next value, turns it into a short code, and saves the row. Redis is single-threaded and its increment is atomic, so this is safe.

Is an extra network call on every write a problem? Not really. Network calls inside a data center are fast and small compared to everything else we do. But if we want to cut them anyway, we can use **counter batching**:

1. Each Write Service instance asks Redis for a block of values, say 1,000 at a time.
2. Redis atomically bumps the counter by 1,000 and returns the start of the block.
3. The instance hands out those 1,000 values locally, with no further calls.
4. When the block runs out, it asks for another.

```text
INCRBY url_counter 1000     # returns 42000 -> this instance owns 41001..42000
```

Uniqueness still holds across all instances, and Redis sees a thousand times fewer calls.

A few more details:

- **Counter availability.** Run Redis with **Sentinel** or **Redis Cluster** so it fails over automatically. One Redis instance handles over 100k operations per second, which is far more than we need, especially with batching.
- **Multiple regions.** Give each region its own non-overlapping range of numbers (region A gets 0 to 1B, region B gets 1B to 2B). Each region writes using its own local Redis, so there's no cross-region coordination. Reads can be served everywhere through distributed caches.
- **Losing a few numbers is fine.** If Redis fails over before the latest value was copied, we might skip some numbers. We need uniqueness, not a gap-free sequence. The database's UNIQUE constraint on the short code is the last line of defence if something ever goes wrong.

*(extra)* With batching, an instance that crashes simply loses the rest of its block. That's a few hundred unused codes out of trillions. Not worth worrying about.

---

### Final Design

Putting it all together:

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
    subgraph DB["Database"]
        URLS["Urls<br/>- short url code (or custom alias)<br/>- original url<br/>- creationTime<br/>- expirationTime?<br/>- createdBy"]
    end
    C --> GW
    GW --> RS
    GW --> WS
    WS -->|"get latest count"| GC
    WS --> DB
    RS --> CACHE
    RS --> DB
```

| Component | What it does |
|---|---|
| Client | Web or mobile app. Creates links and follows them |
| API Gateway | Routes each request to the right microservice (reads to Read Service, writes to Write Service) |
| Read Service | Looks up the long URL (cache first, then database) and returns a 302 redirect, or 410 if expired. Scaled horizontally |
| Write Service | Validates the URL, gets the next counter value, base62-encodes it (or uses the custom alias) and saves the row. Scaled horizontally |
| Global Counter (Redis) | One shared, atomic counter so every short code is unique. Handed out in batches. Sentinel or Cluster for failover |
| Cache (Redis) | `short_code` to `original_url`. Absorbs the huge read load. LRU eviction, TTL no longer than the link's expiry |
| Database (e.g. Postgres) | The source of truth for `Urls`. Short code is the primary key. Replicated and backed up. About 500 GB at 1B rows |

*(extra)* A CDN or edge layer in front of the API Gateway is the optional next step if redirect latency still isn't good enough.

#### The whole flow, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant U as Client
    participant G as API Gateway
    participant W as Write Service
    participant K as Global Counter
    participant R as Read Service
    participant C as Cache
    participant D as Database
    U->>G: POST /urls (long_url, alias?, expiry?)
    G->>W: forward
    alt custom alias given
        W->>D: insert row with alias (fails if taken)
    else no alias
        W->>K: next value (or use local batch)
        K-->>W: counter value
        W->>W: base62 encode to short code
        W->>D: insert row
    end
    W-->>U: short_url
    U->>G: GET /abc123
    G->>R: forward
    R->>C: get abc123
    alt cache hit
        C-->>R: long URL
    else cache miss
        R->>D: select by short code
        D-->>R: long URL and expiry
        R->>C: set abc123 with TTL
    end
    alt expired
        R-->>U: 410 Gone
    else valid
        R-->>U: 302 with Location header
    end
```

---

### More Follow-up Questions *(extra)*

**How would you add click analytics?**
Don't slow down the redirect to count clicks. The Read Service fires a small event (code, time, country, referrer) onto a queue like Kafka and returns the redirect right away. A separate consumer aggregates the events into counts. This is also why 302 matters: with 301, browsers skip us and we never see the click.

**How do you stop people from guessing links?**
Sequential codes are easy to walk through. Scramble the counter value with a reversible step (XOR with a secret, or a small block cipher) before encoding, so codes look random but stay unique. Add rate limiting at the gateway so nobody can scan millions of codes.

**What about abuse, like phishing links?**
Out of scope in the source, but a good answer is: check new URLs against a blocklist or a safe-browsing service at write time, rate-limit creation per user or IP, and have a way to disable a code (delete it and evict it from the cache).

**What if someone shortens the same URL a million times?**
Without dedup, that's a million rows. Rate limiting per user stops the abuse. If storage really matters, add a lookup by a hash of the long URL and return the existing code for the same user.

**Can a user edit where a short link points?**
If we allow it, update the database and then delete the cache key (don't just overwrite it, to avoid races). The 302 choice is what makes edits take effect immediately.

**How do you clean up expired links?**
Check the expiry on every read so an expired link never redirects. Deleting rows is optional housekeeping: a nightly job, or a TTL feature in the database (DynamoDB has one). Keep cache TTLs no longer than the link's expiry.

**Why not use a UUID?**
A UUID is unique without coordination, but it's 128 bits, which is about 22 base62 characters. That defeats the point of a short link.

**Hash or counter, which would you pick?**
Counter, for this problem. It never collides and the codes stay short. The cost is one shared counter, and batching makes that cheap. Hashing avoids coordination but needs collision checks and retries.

---

### What is Expected at Each Level?

**Mid-level (E4).** A working high-level design that shortens and redirects. You should see that codes must be unique and propose at least one sensible method (hash or counter). You should understand why a 302 is used, even if you didn't remember the exact code, and know basic indexing. With a nudge, you should suggest a cache because the system is read-heavy.

**Senior (E5).** Drive the conversation and spot the main problems yourself: unique codes at scale, fast redirects and horizontal scaling. Explain the trade-off between hashing (collisions and retries) and counters (coordination) without being asked. Discuss caching in detail, including what happens to cached entries when links expire. Choose and justify a database. When scaling, split reads from writes because of the lopsided traffic, and explain how many Write Service instances share one counter through Redis.

**Staff+ (E6+).** Look past the textbook answer and talk like someone who runs this in production. Notice the read-heavy shape from the start and design around it. Bring up multi-region deployment, per-region counter ranges and what happens when Redis fails over, without being prompted. Know the security risk of guessable codes and how to fix it. Show product thinking: custom alias collisions, how expired links get cleaned up, and how the design would change as requirements grow.

---

### Common Mistakes

- Using a 301 without thinking about it. Browsers cache it, so you lose control and can't count clicks.
- Taking a prefix of the long URL, or trusting a plain random number to be unique.
- Hashing without a UNIQUE constraint and a retry plan for collisions.
- Using a counter but keeping it in each server's memory, so two servers hand out the same code.
- Making codes long "to be safe". Six or seven base62 characters is plenty.
- No index on the short code, or not making it the primary key.
- No cache, even though reads outnumber writes by about 1,000 to 1.
- Forgetting the expiry check on the read path, or caching entries longer than the link lives.
- Letting custom aliases clash with generated codes.
- *(extra)* Spending time on sharding the database when the whole dataset is about 500 GB.
- *(extra)* Putting `userId` in the request body instead of taking it from the session.

[Back to index](#index)

---

## 21. Design YouTube <a id="topic-youtube"></a>

> Based on the [Hello Interview YouTube breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/youtube) and the [video walkthrough](https://youtu.be/IUrQ5_g3XKs). Short version: [21-youtube-recap.md](21-youtube-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Medium

---

### Understanding the Problem

**What is YouTube?** YouTube is a video-sharing site. People upload videos, and other people watch them. It's one of the most visited websites in the world.

If you've done the Dropbox problem, a lot of this will feel familiar. Uploading a huge video is just uploading a huge file. The new part is what happens after the upload, and how we stream it back out.

#### Functional Requirements

YouTube has a lot of features, so it's worth a quick back-and-forth with the interviewer to agree on which part they care about. Usually it's the video part: getting videos in and getting them out.

**Core requirements**

1. Users should be able to upload videos.
2. Users should be able to watch (stream) videos.

**Below the line (out of scope)**

- Seeing information about a video, like view counts.
- Searching for videos.
- Commenting on videos.
- Recommended videos.
- Creating and managing a channel.
- Subscribing to channels.

#### Non-Functional Requirements

With only two functional requirements, the non-functional ones carry most of the weight. "Upload" and "watch" sound simple. These requirements are what make them hard, so spend a minute getting them right.

**Core requirements**

1. The system should be **highly available**. We prefer availability over consistency. If a new video shows up a few seconds late for some viewers, nobody minds.
2. The system should support uploading and streaming **large videos**, up to tens of gigabytes.
3. The system should provide **low-latency streaming**, even on slow or unstable connections.
4. The system should **scale** to about **1M uploads a day** and **100M views a day**.
5. The system should support **resumable uploads**. If the connection drops at 80%, we shouldn't start again from zero.

**Below the line (out of scope)**

- Blocking harmful or illegal content.
- Stopping bots and fake accounts from uploading or watching.
- Monitoring and alerting.

*(extra)* Good clarifying questions to ask up front:

- Do we need live streaming? Assume no, only pre-recorded videos.
- How fast should a video be watchable after upload? A few minutes of processing is fine.
- Which devices? All of them: phones, browsers, smart TVs. That's what forces us to store several formats.

#### Back-of-the-envelope numbers *(extra)*

You don't need to be precise. The point is to see where the pressure is.

- **1M uploads a day** is only about **12 uploads per second**. But each one could be gigabytes, so it's a bandwidth and processing problem, not a request-count problem.
- **100M views a day** is about **1,200 views per second** on average, with much higher peaks. Reads outnumber writes about 100 to 1.
- **1M new metadata rows a day** is about **365M rows a year**. That's too many for one comfortable database node, so we want something that partitions easily.
- If the average upload is around 500 MB and we keep several formats, we're adding **petabytes of storage a year**. Only a blob store like S3 makes sense for that.

So the shape is clear: a modest number of very heavy uploads that need expensive processing, and a huge number of reads that need to be fast and close to the viewer.

---

### The Set Up

#### Video basics you should know

You don't need to be a video expert, but four terms come up again and again. Know them in one line each.

- **Codec**: the algorithm that compresses and decompresses video (H.264, H.265, VP9, AV1). Codecs trade off speed, device support, file size and quality.
- **Container**: the file format that wraps the video, audio and metadata together (MP4, WebM). The codec decides *how* it's compressed. The container decides *how it's packaged*. Not every device supports every container.
- **Bitrate**: how many bits per second the video needs, usually in kbps or Mbps. Higher resolution and frame rate means a higher bitrate, which means more data to send.
- **Manifest file**: a small text file that lists the pieces of a video. There are two kinds. The **primary manifest** lists every available version (for example 1080p, 720p, 480p). Each version has a **media manifest** that lists the URLs of its short segments, a few seconds each. The player uses these as an index.

In this doc, a **video format** just means one codec plus container combination.

#### Planning the Approach

Same plan as any product question. Build the design one functional requirement at a time. Once both work, use the non-functional requirements to pick the deep dives.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

#### Core Entities

A short list is enough for now. We'll add fields as the design needs them.

1. **User**: anyone using the system, either uploading or watching.
2. **Video**: the actual video data that gets uploaded and watched.
3. **VideoMetadata**: everything we know about a video: who uploaded it, its name and description, and links to where the video files live. We'll fill in the details during the design.

##### Data model *(extra)*

If the interviewer wants columns, this is a reasonable starting point. It's where the design ends up after the deep dives:

```text
video_metadata (
  video_id        PARTITION KEY,
  uploader_id,
  name,
  description,
  status          UPLOADING | PROCESSING | READY | FAILED,
  chunks          list of { fingerprint, status: NOT_UPLOADED | UPLOADED },
  manifest_url    S3 / CDN URL of the primary manifest,
  created_at
)
```

A few details that pay off later:

- `video_id` is the partition key because we only ever look up one video at a time.
- `chunks` is what makes resumable uploads work (Deep Dive 2).
- `status` lets the watch page show "processing" until the pipeline finishes.

#### API

We'll start simple and change it as the design evolves. It's worth telling the interviewer that up front: "I'll sketch simple APIs now and may come back to them."

**Upload a video.** The obvious first version sends the video and its metadata together.

```text
POST /upload
Body: { Video, VideoMetadata }
```

**Watch a video.** The obvious first version returns the video and its metadata.

```text
GET /videos/{videoId} -> Video & VideoMetadata
```

Both of these change quite a bit in the high-level design. Pushing gigabytes through our own API servers is a bad idea, and so is returning a whole video in one response.

*(extra)* As always, the uploader's id comes from the session or JWT, not from the request body.

---

### High-Level Design

#### 1) Users can upload videos

When a video comes in, we have three questions to answer:

1. Where does the **metadata** go (name, description and so on)?
2. Where does the **video data** go (frames and audio)?
3. **What** video data do we actually store?

**Metadata.** At about 1M uploads a day we'll have roughly 365M rows a year. We want a database that partitions horizontally without fuss, like **Cassandra**. It's highly available and lets us choose the partition key. We'll partition by `videoId`, because we only ever fetch one video at a time. We never need "all videos by X" in this design.

Not every system needs careful partitioning. Ticketmaster, for example, needs ACID transactions per event, so it shards a relational database by event id. Here we only do point lookups by `videoId`, so almost any key-value style store works.

**Video data.** This is the Dropbox pattern. Big files should never go through our own servers. Instead, the client uploads **directly to S3** using a **presigned URL**. A presigned URL is a temporary, signed link that lets the client write one specific object to S3 without having AWS credentials. For big files we use **multipart upload**: the file is sent as many separate parts that S3 stitches back together at the end.

That changes our API. Instead of uploading the video to us, the client asks us for a presigned URL and only sends the metadata:

```text
POST /presigned_url -> presigned URL
Body: { VideoMetadata }
```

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
    S3[("S3")]
    subgraph MDB["Video Metadata DB"]
        VM["VideoMetadata<br/>- videoId<br/>- uploaderId<br/>- name<br/>- description<br/>- S3 URLs<br/>..."]
    end
    C -->|"POST /presigned_url"| GW
    GW -->|"getPresignedURL()"| VS
    VS -->|"Store Video Metadata"| MDB
    C -->|"Upload directly via presigned URL"| S3
```

How it works:

1. The client calls `POST /presigned_url` with the video's metadata.
2. The API Gateway authenticates and rate-limits the request, then sends it to the Video Service.
3. The Video Service saves a VideoMetadata row in the database.
4. It creates a presigned URL for S3 and returns it.
5. The client uploads the file straight to S3 using that URL.

Now the third question: **what do we store?** This is where it gets interesting.

##### Bad solution: store the raw video as uploaded

**Approach.** Keep exactly the file the user gave us. No processing at all.

**Challenges.** This doesn't work in practice. Different devices need different formats to play a video. A file recorded on one phone may not play on a smart TV or in a particular browser. We have to convert it.

##### Good solution: convert the video into several formats

**Approach.** After the upload finishes, S3 sends an **event notification** to a new **Video Processing Service**. That service converts the original into several formats so every device has something it can play. It writes each format back to S3 as its own file and saves those URLs on the VideoMetadata row.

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
    S3[("S3")]
    VPS["Video Processing Service"]
    subgraph MDB["Video Metadata DB"]
        VM["VideoMetadata<br/>- videoId<br/>- uploaderId<br/>- name<br/>- description<br/>- S3 URLs<br/>..."]
    end
    C -->|"POST /presigned_url"| GW
    GW -->|"getPresignedURL()"| VS
    VS -->|"Store Video Metadata"| MDB
    C -->|"Upload directly via presigned URL"| S3
    S3 -->|"S3 event notification"| VPS
    VPS -->|"Store different video formats"| S3
    VPS -->|"Store S3 URLs for each format"| MDB
```

**Challenges.** Each format is still one big file. The player has no clean way to fetch just a *part* of the video, and as we'll see in the next section, fetching small parts is exactly what good streaming needs.

##### Great solution: split into segments, then convert each segment

**Approach.** First split the video into short **segments**, each a few seconds long and playable on its own. Then convert every segment into every format. This is strictly better than the previous option, because the player can now fetch small pieces in whichever format suits it at that moment.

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
    S3[("S3")]
    VPS["Video Processing Service<br/>Pipeline that:<br/>1. Splits up a video<br/>2. Converts each segment<br/>into various formats"]
    subgraph MDB["Video Metadata DB"]
        VM["VideoMetadata<br/>- videoId<br/>- uploaderId<br/>- name<br/>- description<br/>- S3 URLs<br/>..."]
    end
    C -->|"POST /presigned_url"| GW
    GW -->|"getPresignedURL()"| VS
    VS -->|"Store Video Metadata"| MDB
    C -->|"Upload directly via presigned URL"| S3
    S3 -->|"S3 event notification"| VPS
    VPS -->|"Store different video<br/>formatted segments"| S3
    VPS -->|"Store S3 URLs for each<br/>formatted segment"| MDB
```

**Challenges.** The processing service becomes a **pipeline**: split first, then convert each piece. We also need a sensible way to keep track of thousands of segment files so the player can find them later. That's a deep dive of its own.

#### 2) Users can watch videos

When someone opens a video, the client first fetches its VideoMetadata. Since the actual video lives in S3, `GET /videos/{videoId}` now only returns the **metadata**, which contains the URLs the player needs.

```text
GET /videos/{videoId} -> VideoMetadata
```

How should the player get the video itself?

##### Bad solution: download the whole file, then play

**Approach.** The client downloads the full video from S3 and plays it once it's done. Strictly speaking this isn't streaming, it's download and play.

**Challenges.** Two big problems:

1. **The wait.** A 10 GB video takes over 13 minutes to download on a 100 Mbps connection. Nobody will wait that long.
2. **Fragility.** It's one long HTTP request. If the network blips near the end, we lose all that progress and start over.

This doesn't work for a video service.

##### Good solution: download segments one at a time

**Approach.** Since we stored the video as segments, the client can fetch them one by one. It picks a format based on the device, bandwidth and user settings (say, 1080p if the user asked for HD). It downloads the first segment, starts playing within seconds, and keeps fetching the next segments in the background.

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
    S3[("S3")]
    VPS["Video Processing Service<br/>Pipeline that:<br/>1. Splits up a video<br/>2. Converts each segment<br/>into various formats"]
    subgraph MDB["Video Metadata DB"]
        VM["VideoMetadata<br/>- videoId<br/>- uploaderId<br/>- name<br/>- description<br/>- S3 URLs<br/>..."]
    end
    C -->|"POST /presigned_url<br/>GET /video"| GW
    GW -->|"getPresignedURL()"| VS
    VS -->|"Store Video Metadata"| MDB
    VS -->|"Get Video Metadata"| MDB
    C -->|"Upload directly via presigned URL"| S3
    S3 -->|"Download segments"| C
    S3 -->|"S3 event notification"| VPS
    VPS -->|"Store different video<br/>formatted segments"| S3
    VPS -->|"Store S3 URLs for each<br/>formatted segment"| MDB
```

**Challenges.** The format is fixed for the whole video. If the user starts on 1080p and then walks into a lift, 1080p segments arrive too slowly and the video buffers.

> **Why not just download the file in 5 MB chunks?** Some formats happen to be playable from any byte range, but many aren't. Splitting into real, playable segments makes it obvious to the interviewer that each piece can be played on its own, and it gets us most of the way to the great solution.

##### Great solution: adaptive bitrate streaming

**Approach.** **Adaptive bitrate streaming** (ABR) means the player switches quality segment by segment, depending on how fast the network is right now. For that it needs two things we've already set up: segments stored in several formats, and a **manifest** that lists them all. The processing pipeline writes the manifests to S3 during upload.

The player does this:

1. Fetch the VideoMetadata. It holds the URL of the primary manifest in S3.
2. Download the primary manifest.
3. Pick a format based on network speed and user settings. Look up the first segment's URL in that format's media manifest and download it.
4. Play that segment while downloading the next ones.
5. Keep measuring. If the network slows down, switch to smaller, lower-resolution segments so playback doesn't stall. If it speeds up, switch back up.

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
    S3[("S3")]
    VPS["Video Processing Service<br/>Pipeline that:<br/>1. Splits up a video<br/>2. Converts each segment<br/>into various formats"]
    subgraph MDB["Video Metadata DB"]
        VM["VideoMetadata<br/>- videoId<br/>- uploaderId<br/>- name<br/>- description<br/>- S3 URLs<br/>..."]
    end
    C -->|"POST /presigned_url<br/>GET /video"| GW
    GW -->|"getPresignedURL()"| VS
    VS -->|"Store Video Metadata"| MDB
    VS -->|"Get Video Metadata"| MDB
    C -->|"Upload directly via presigned URL"| S3
    S3 -->|"Download segments<br/>(adaptive bitrate streaming)"| C
    S3 -->|"S3 event notification"| VPS
    VPS -->|"Store different video<br/>formatted segments"| S3
    VPS -->|"Store S3 URLs for each<br/>formatted segment"| MDB
```

**Challenges.** It's the most complex option, and the client does real work. That's not a bad thing, but it depends on all the earlier choices: splitting into segments, storing several formats, and building manifests.

*(extra)* The two common ABR protocols are **HLS** (Apple, `.m3u8` manifests) and **MPEG-DASH** (`.mpd` manifests). A tiny HLS primary manifest looks like this:

```text
#EXTM3U
#EXT-X-STREAM-INF:BANDWIDTH=5000000,RESOLUTION=1920x1080
1080p/index.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=2500000,RESOLUTION=1280x720
720p/index.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=800000,RESOLUTION=640x360
360p/index.m3u8
```

At this point both requirements work. But we haven't said how the pipeline actually runs, how uploads resume, or how we serve 100M views a day. That's what the deep dives are for.

---

### Potential Deep Dives

#### 1) How do we process a video to support adaptive bitrate streaming?

Smooth playback depends on this. The pipeline takes the original upload and produces two outputs, both in S3:

1. **Segment files** in every format (codec and container combination).
2. **Manifest files**: one primary manifest plus one media manifest per format, each pointing at its segment files.

The steps, in order:

1. **Split** the original into segments with a tool like **ffmpeg**.
2. **Transcode** each segment, meaning convert it from one encoding to another, once per output format. Alongside that, handle the audio and generate a transcript.
3. **Build the manifests** that reference all those segments.
4. **Mark the upload as done** so the video becomes watchable.

Look at the dependencies. Splitting has to happen first. After that, every segment is independent, so all the transcoding, audio processing and transcript work can run in parallel on different machines. Then everything comes back together to build the manifests. Work that fans out and fans back in, with no loops, is a **DAG** (directed acyclic graph).

Transcoding is by far the most expensive step. It's CPU-heavy, so we want as many machines and cores working on it at once as we can get.

To run the DAG, use an existing **orchestrator** like **Temporal**. It builds the graph of tasks, hands work to workers at the right time, and retries anything that fails. Temporal has explicit support for media-processing workflows like this.

Workers shouldn't pass big files to each other directly. Every intermediate file (segments, audio tracks and so on) goes to S3, and workers pass around **URLs** instead.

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
    S3[("S3<br/>Store<br/>- DAG temp files<br/>- Video segments<br/>- Manifest files")]
    subgraph VPS["Video Processing Service"]
        SPLIT["Video Splitter"]
        T1["Transcoding"]
        T2["Transcoding"]
        T3["Transcoding"]
        AUD["Audio<br/>Processing"]
        TR["Transcript<br/>Generation"]
        MORE["... and more"]
        MAN["Build + store<br/>manifest files"]
        DONE["Mark video<br/>upload as<br/>done"]
        SPLIT --> T1
        SPLIT --> T2
        SPLIT --> T3
        SPLIT --> AUD
        SPLIT --> TR
        SPLIT --> MORE
        T1 --> MAN
        T2 --> MAN
        T3 --> MAN
        AUD --> MAN
        TR --> MAN
        MORE --> MAN
        MAN --> DONE
    end
    subgraph MDB["Video Metadata DB"]
        VM["VideoMetadata<br/>- videoId<br/>- uploaderId<br/>- name<br/>- description<br/>- S3 URLs<br/>..."]
    end
    C -->|"POST /presigned_url<br/>GET /video"| GW
    GW -->|"getPresignedURL()"| VS
    VS -->|"Store Video Metadata"| MDB
    VS -->|"Get Video Metadata"| MDB
    C -->|"Upload directly via presigned URL"| S3
    S3 -->|"Download segments<br/>(adaptive bitrate streaming)"| C
    S3 -->|"S3 event notification"| SPLIT
    MAN -->|"Store S3 URLs for<br/>manifest files"| MDB
```

You don't need to draw every step or know exact ffmpeg flags. What matters is that you can say what goes in, what comes out, and why the work runs in parallel.

This design waits for the full upload before processing starts. Some services start earlier: the client splits the video into segments while uploading, and the backend starts processing the first pieces before the last ones arrive. That's faster but more complex, so we keep it as an optimisation (see follow-ups).

*(extra)* Two details interviewers like:

- **Idempotent steps.** Orchestrators retry failed tasks, so each step should write to a predictable S3 key (for example `videoId/720p/seg_0042.ts`). Running it twice just overwrites the same file.
- **Segment boundaries.** Segments must start on a keyframe so each one plays on its own. ffmpeg handles this when you split for HLS or DASH.

#### 2) How do we support resumable uploads?

A 20 GB upload over home Wi-Fi will get interrupted sometimes. We need to remember how far it got. Note this is about the *original* upload, not the processed segments.

This overlaps heavily with the Dropbox large-file deep dive. In short:

1. The client splits the file into **chunks** of about 5–10 MB and computes a **fingerprint** (a hash) for each one.
2. VideoMetadata gets a new `chunks` field: a list of entries, each with a fingerprint and a status.
3. Before uploading, the client sends the chunk list to the backend, with every chunk marked **NotUploaded**.
4. The client uploads each chunk to S3 as one part of a multipart upload.
5. For each part, S3 returns the part number and an **ETag** (S3's checksum for that part). The client passes this to the backend, for example `PATCH /videos/{id}/chunks`. The backend checks it against S3 and marks that chunk **Uploaded**.
6. When every part is in, the client calls **CompleteMultipartUpload**. S3 then fires one object-level event (`ObjectCreated:CompleteMultipartUpload`), which kicks off processing.
7. If the upload stops, the client fetches the VideoMetadata, sees which chunks are already uploaded, and only sends the rest.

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
    S3[("S3<br/>Store<br/>- DAG temp files<br/>- Video segments<br/>- Manifest files")]
    UM["Upload Monitor (Lambda)"]
    VPS["Video Processing Service<br/>Video Splitter, Transcoding,<br/>Audio Processing, Transcript Generation,<br/>Build + store manifest files,<br/>Mark video upload as done"]
    subgraph MDB["Video Metadata DB"]
        VM["VideoMetadata<br/>- videoId<br/>- uploaderId<br/>- name<br/>- description<br/>- chunks<br/>- S3 URLs<br/>..."]
    end
    C -->|"POST /presigned_url<br/>GET /video"| GW
    GW -->|"getPresignedURL()"| VS
    VS -->|"Store Video Metadata"| MDB
    VS -->|"Get Video Metadata"| MDB
    C -->|"Upload directly via presigned URL"| S3
    S3 -->|"Download segments<br/>(adaptive bitrate streaming)"| C
    S3 -->|"S3 event notification"| UM
    UM -->|"Store chunk data"| MDB
    S3 -->|"S3 event notification"| VPS
    VPS -->|"Store S3 URLs for<br/>manifest files"| MDB
```

The whiteboard shows an **Upload Monitor** (a small Lambda function) that listens to S3 events and writes chunk progress to the metadata DB. One subtlety: S3 doesn't send an event for each individual part of a multipart upload, only one when the whole object is complete. So per-chunk progress really comes from the client reporting each ETag to the backend, as in step 5. The S3 event is what starts processing.

In practice, **AWS multipart upload** does most of this for you. Still, walking through the steps shows the interviewer you understand how big uploads really work.

*(extra)* S3 itself can tell you which parts it already has (`ListParts` for a given upload id). That makes a decent backup if our own chunk records ever drift. Also set a lifecycle rule to clean up multipart uploads that were abandoned, or you pay to store half-uploaded videos forever.

#### 3) How do we scale to 1M uploads and 100M views a day?

Go through each component and ask how it scales and where it hurts.

- **Video Service.** Stateless. It hands out presigned URLs and looks up metadata by id. Put it behind a load balancer and add instances.
- **Video Metadata DB (Cassandra).** Scales out well thanks to leaderless replication and consistent hashing. Partitioning by `videoId` spreads videos evenly. **Problem:** one viral video always lands on the same nodes, which can become **hot**.
- **Video Processing Service.** Can grow to handle lots of uploads and spreads DAG tasks across workers. It almost certainly has an internal queue (not drawn) to absorb bursts of uploads. Queue length is a good signal for auto-scaling workers.
- **S3.** Handles huge traffic and file counts. A bucket lives in one region, copied across availability zones there. **Problem:** viewers far from that region get a slower start and more buffering.

Two fixes come out of this.

**Hot videos.** Raise Cassandra's replication so several nodes can serve the same popular row. More importantly, put a **cache** in front of the database for video metadata. A distributed cache, using LRU eviction (drop the least recently used entries first) and also partitioned by `videoId`, serves popular videos from memory and shields the database.

**Distant viewers.** Put a **CDN** in front of S3. A CDN is a network of servers spread around the world that keep copies of popular files near viewers. It should cache both segments *and* manifests. If everything a player needs is in the CDN, playback never touches our backend after the first metadata call.

This is the classic **scaling reads** pattern. A popular video is uploaded once and watched millions of times, so caching does most of the work.

*(extra)* Not every video belongs in the CDN. Most views go to a small share of videos. Let the CDN pull on demand for the long tail, and push the first few segments of trending or brand-new videos from big creators ahead of time.

---

### Final Design

After applying all the deep dives, the whiteboard looks roughly like this:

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
    CDN["CDN"]
    S3[("S3<br/>Store<br/>- DAG temp files<br/>- Video segments<br/>- Manifest files")]
    UM["Upload Monitor (Lambda)"]
    subgraph VPS["Video Processing Service"]
        SPLIT["Video Splitter"]
        T1["Transcoding"]
        T2["Transcoding"]
        T3["Transcoding"]
        AUD["Audio<br/>Processing"]
        TR["Transcript<br/>Generation"]
        MORE["... and more"]
        MAN["Build + store<br/>manifest files"]
        DONE["Mark video<br/>upload as<br/>done"]
        SPLIT --> T1
        SPLIT --> T2
        SPLIT --> T3
        SPLIT --> AUD
        SPLIT --> TR
        SPLIT --> MORE
        T1 --> MAN
        T2 --> MAN
        T3 --> MAN
        AUD --> MAN
        TR --> MAN
        MORE --> MAN
        MAN --> DONE
    end
    subgraph MDB["Video Metadata DB"]
        VM["VideoMetadata<br/>- videoId<br/>- uploaderId<br/>- name<br/>- description<br/>- chunks<br/>- S3 URLs<br/>..."]
    end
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
    S3 -->|"S3 event notification"| SPLIT
    MAN -->|"Store S3 URLs for<br/>manifest files"| MDB
```

| Component | What it does |
|---|---|
| API Gateway & Load Balancer | Routing, authentication, rate limiting |
| Video Service | Saves metadata, hands out presigned URLs, serves video metadata. Stateless |
| Video Metadata DB (Cassandra) | One row per video, partitioned by `videoId`. Holds chunk progress and manifest URLs |
| Video Metadata Cache | LRU cache in front of the DB, partitioned by `videoId`. Absorbs hot videos |
| S3 | Original uploads, temporary pipeline files, finished segments and manifests |
| Upload Monitor (Lambda) | Reacts to S3 events and records upload progress |
| Video Processing Service | Runs the DAG: split, transcode in parallel, audio, transcript, build manifests, mark done |
| CDN | Serves manifests and segments from servers close to the viewer |

#### The whole flow, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant U as Uploader
    participant VS as Video Service
    participant DB as Metadata DB
    participant S3 as S3
    participant P as Video Processing
    participant CDN as CDN
    participant V as Viewer
    U->>VS: POST /presigned_url (metadata, chunk list)
    VS->>DB: save VideoMetadata, chunks NotUploaded
    VS-->>U: presigned URLs
    loop for each chunk
        U->>S3: upload part
        S3-->>U: part number and ETag
        U->>VS: PATCH /videos/id/chunks (ETag)
        VS->>DB: mark chunk Uploaded
    end
    U->>S3: CompleteMultipartUpload
    S3->>P: object created event
    P->>P: split, transcode in parallel, audio, transcript
    P->>S3: store segments and manifests
    P->>DB: save manifest URL, status READY
    V->>VS: GET /videos/videoId
    VS-->>V: VideoMetadata with manifest URL
    V->>CDN: get primary manifest
    CDN-->>V: list of formats
    loop while playing
        V->>CDN: get next segment at current quality
        CDN-->>V: segment
    end
```

---

### More Follow-up Questions *(extra)*

The first three come from the source's list of extra deep dives. The rest are common interviewer follow-ups.

**How can we make uploads faster?**
Pipeline the upload and the processing. The client splits the video into segments itself and uploads them one by one. The backend starts transcoding each segment as soon as it lands, instead of waiting for the whole file. The cost: the client now does part of the processing, and an abandoned upload leaves useless segments behind that need cleaning up. On average it's a noticeably better experience.

**How do we let users resume watching where they left off?**
Store a playback position per user per video. The player sends its position every so often (say every 10–30 seconds, and on pause). A key-value store keyed by `userId + videoId` is enough. It's write-heavy but tiny, and losing a few seconds of position is fine.

**How do we count views?**
This can be a whole deep dive. Writing a counter on every view creates a hot row for popular videos. Instead, send view events to a stream like Kafka, count them in batches, and update the stored total every few seconds. If an estimate is acceptable, approximate counters are cheaper still. Exact counts need deduplication (so refreshing doesn't count twice), which costs more.

**How does the player choose a quality?**
It watches how fast the last few segments downloaded and how many seconds of video are buffered. If downloads are slower than the bitrate or the buffer is shrinking, it steps down. If there's plenty of headroom, it steps up. Starting low and ramping up gets the first frame on screen faster.

**What if a transcoding worker crashes halfway?**
The orchestrator notices the task didn't finish and retries it on another worker. Since steps write to predictable S3 keys, a retry just overwrites any partial output. The video stays in PROCESSING until the DAG finishes.

**Why Cassandra and not PostgreSQL?**
We only need point lookups by id, and we want availability over consistency, plus easy horizontal growth. Cassandra fits that well. PostgreSQL sharded by `videoId` would also work. What matters is explaining that the access pattern is single-key reads.

**How do we keep people from reading private videos straight from S3 or the CDN?**
Keep the bucket private. Serve video through the CDN with **signed URLs or signed cookies** that expire, issued by the Video Service after it checks the viewer is allowed to watch.

**Do we need a new format for every device?**
No. A handful of renditions (for example 1080p, 720p, 480p, 360p) in one or two codecs covers almost everything. Newer codecs like AV1 save bandwidth but cost far more CPU to encode, so they're often only produced for popular videos.

---

### What is Expected at Each Level?

**Mid-level (E4).** Mostly breadth (about 80% breadth, 20% depth). Clear API endpoints and data model, and a high-level design where upload and playback both work. You don't need to be a video expert, but you should arrive at multipart upload, uploading straight to something like S3, and segment-based streaming. You should help bring clarity to at least one deep dive. It's fine if the interviewer drives the later part.

**Senior (E5).** About 60% breadth, 40% depth. Move quickly through the high-level design so there's time for the hard parts: how video gets processed and how uploads work in detail. Know multipart upload and how it gives you resumable uploads. Explain how the processing pipeline efficiently produces the segments and manifests needed for adaptive bitrate streaming.

**Staff+ (E6+).** About 40% breadth, 60% depth. Go deep on all of the topics above, and possibly steer towards one you find especially interesting. Understand the trade-offs between options and explain them clearly, talking to the interviewer as a peer. The interviewer should only need to focus the discussion, not steer it.

---

### Common Mistakes

- Sending gigabyte uploads through your own API servers instead of straight to S3 with a presigned URL.
- Storing only the original file, with no conversion for different devices.
- Converting into formats but keeping each as one big file, so the player can't fetch small pieces.
- "Streaming" by downloading the whole video first.
- Forgetting manifests, so the player has no way to find segments or switch quality.
- Running the whole pipeline on one machine in sequence, when the transcoding can run in parallel.
- Passing large files between workers instead of passing S3 URLs.
- No way to resume an upload, so a dropped connection means starting over.
- Serving every viewer from one S3 region with no CDN, and no cache for hot video metadata.
- *(extra)* Trusting the uploader id from the request body instead of the session.

---

### Real-World Trivia *(extra)*

Nice to drop in at senior or staff level. Don't build your answer around it.

- YouTube designed its own video transcoding chip, called **Argos**, because software transcoding at its scale was too expensive.
- **HLS** was created by Apple. **MPEG-DASH** is the open standard. Most big players support both.
- Google co-founded the **Alliance for Open Media**, which produced the royalty-free **AV1** codec. YouTube was one of its early large users.

[Back to index](#index)
