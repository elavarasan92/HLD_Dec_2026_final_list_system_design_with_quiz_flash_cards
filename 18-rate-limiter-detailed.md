# Design a Distributed Rate Limiter

> Based on the [Hello Interview Rate Limiter breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/distributed-rate-limiter) and the [video walkthrough](https://youtu.be/MIJFyUPG4Z4). Short version: [18-rate-limiter-recap.md](18-rate-limiter-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Medium

---

## Understanding the Problem

**What is a rate limiter?** A rate limiter caps how many requests a client can send in a given period of time. Think "100 requests per minute per user". Anything over the cap gets turned away with HTTP 429 "Too Many Requests". It stops abuse, protects servers from sudden bursts, and keeps usage fair between clients.

We'll design a **request-level** rate limiter for the API of a social media platform. That means we count individual HTTP calls (post a tweet, load a timeline, upload a photo), not higher-level business actions. It runs on the **server side**, because we can't trust clients to slow themselves down. Client-side limiting is still useful as a helper, and we'll come back to it later.

### Functional Requirements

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

### Non-Functional Requirements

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

### Back-of-the-envelope numbers *(extra)*

You don't need to be precise. The point is to find the bottleneck.

- **1M checks per second**, and every check is a read plus a write on a counter. So this is a **write-heavy** problem.
- One Redis node does roughly 100k–200k simple operations per second. Since each check needs more than one operation, that's maybe **50k–100k checks per node**. So we need **around 10 or more nodes**.
- A token bucket is two small numbers per client. Even if all 100M users had a bucket at once, at about 100 bytes each that's **~10 GB**. Memory isn't the problem. Operations per second is.

---

## The Set Up

### Planning the Approach

This question gets asked in very different ways. Some interviewers want low-level design, even code. Others care about the distributed system around it. We'll take the most common path: keep the entities and interface short, spend a fair amount of time choosing an algorithm, and then most of the time on scaling and failure handling. That's where the real decisions are.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| Interface | ~3 min |
| High-level design (placement, algorithm, 429) | ~15 min |
| Deep dives | ~15 min |

### Core Entities

A rate limiter looks like plumbing, but there are still a few things worth naming.

1. **Rule**: a rate-limit policy. It says how many requests are allowed in what time window, who it applies to and which endpoints it covers. For example, "logged-in users get 1000 requests per hour" or "the search API allows 10 requests per minute per IP".
2. **Client**: whoever we're limiting. A user (by user ID), an IP address, an API key, or a mix. Each client has some state that tracks how much of each rule they've used.
3. **Request**: an incoming API call. It carries the client's identity, the endpoint and a timestamp, which together decide which rules apply.

How they fit together: a **Request** comes in, we work out the **Client**, find the **Rules** that apply, compare current usage against them, and allow or reject.

#### Data model *(extra)*

If the interviewer wants a little more detail:

```text
rules        (id, client_type: USER | IP | API_KEY, endpoint_pattern,
              capacity, refill_per_second, tier)

# rate-limit state lives in Redis, not a database
bucket:{clientKey}:{ruleId}   hash { tokens, last_refill }   TTL 1 hour
```

Rules change rarely and are small, so every gateway can keep a copy in memory. Bucket state changes on every request, so it goes in Redis.

### System Interface

The rate limiter is infrastructure. Other parts of the system call it to ask "should I let this through?" So the interface is one function, not a set of REST endpoints.

```text
isRequestAllowed(clientId, ruleId) -> { passes: boolean, remaining: number, resetTime: timestamp }
```

We pass in who the client is (user ID, IP or API key) and which rule to check. We get back a yes or no, plus how many requests are left and when the limit resets. Those last two become response headers like `X-RateLimit-Remaining` and `X-RateLimit-Reset`.

*(extra)* Same "don't trust the client" rule as any design: the client ID comes from the verified JWT, the API key header or the connection's IP, never from a field the caller can fill in freely.

---

## High-Level Design

We'll build a simple version first that meets the three functional requirements. It doesn't need to scale yet. Then the deep dives make it fast and resilient.

### 1) The system should identify clients by user ID, IP address or API key

Before we can limit anyone, we need two decisions. **Where does the rate limiter live?** And **how do we tell clients apart?** They're connected: where we put it decides what information we can see about the caller.

**Where should the rate limiter go?** There are three common options.

#### Bad solution: inside each service (in-process)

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

#### Good solution: a dedicated rate-limiting service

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

#### Great solution: at the API gateway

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

### 2) The system should limit requests based on configurable rules

This is the core: the algorithm that decides allow or reject. In a system design interview (unlike a low-level design one) you usually don't need to code it. Show that you know the main options, pick one and say why.

There are four algorithms you'll see in production.

#### Fixed window counter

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

#### Sliding window log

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

#### Sliding window counter

A clever mix of the two. Keep just two counters per client: this window and the previous one. Estimate the "true" last-minute count by taking a share of the previous window based on how far we are into the current one.

*Tiny example:* limit is 100 per minute. Last minute had 80 requests, this minute has 30 so far, and we're 25% into this minute. The estimate is 75% of 80 plus 30, which is 90. Under 100, so we allow it.

Much more accurate than a fixed window and only two counters per client. The downside: it's an **approximation** that assumes traffic was spread evenly over the previous window, and the math is easy to get slightly wrong.

#### Token bucket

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

### 3) When limits are exceeded, reject with HTTP 429 and helpful headers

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

## Potential Deep Dives

So far we have one Redis instance behind several gateways. Now we make it handle 1M requests per second while staying available and fast. Try to steer toward the non-functional requirements, but expect the interviewer to jump in with their own questions.

### 1) How do we scale to 1M requests per second?

A single Redis node does about 100k–200k operations per second. Each check is at least a read and a write, so realistically one node handles 50k–100k checks per second. At 1M we need to spread the load over many nodes. The tricky part is making sure every request knows which node holds its bucket.

> **Pattern: scaling writes.** Every check is an atomic read-modify-write on a counter, millions of times a second. That's a write-scaling problem, and the answer is partitioning.

#### Bad solution: one big Redis node

**Approach.** Keep a single Redis and buy a bigger machine.

**Challenges.** Redis runs commands on one main thread, so a bigger box doesn't help much. It's also a single point of failure. We'd hit the ceiling well before 1M.

#### Good solution: shard by client key with consistent hashing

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

#### Great solution: Redis Cluster

**Approach.** Use **Redis Cluster** and let it do the sharding. It splits keys into **16,384 hash slots** and spreads the slots over the nodes. When we write `alice:bucket`, the cluster figures out which node owns that key's slot. The gateway just connects to the cluster and the client library routes each command. No custom hashing code.

**Challenges.** A Lua script can only touch keys on the same slot. *(extra)* If we want to check a user's per-endpoint buckets in one script, we wrap the shared part in a hash tag like `bucket:{alice}:search`, so all of Alice's keys land on the same slot. Global or per-IP rules for that same request live on other slots and need their own calls.

### 2) How do we make it highly available and fault tolerant?

Now each shard matters. If one goes down, every client whose buckets live there loses rate limiting. And if clients start retrying hard, things can snowball.

First, the decision you can't avoid: **what do we do when we can't reach Redis?** Both options are reasonable. It depends on the system.

#### Good solution: fail closed

**Approach.** If the limiter can't reach Redis, reject every request with 503 or 429. Nothing gets through that we can't check.

**Challenges.** It effectively takes the API offline during the outage, even if the backend is healthy. Users seeing errors may retry harder and make things worse. It does make sense where an unchecked request is worse than downtime: payment systems, or high-security environments.

#### Good solution: fail open

**Approach.** If Redis is unreachable, skip the check and let everything through. The API stays up.

**Challenges.** We lose protection for a while, and bad actors can flood the backend. Worse, **it can cause a cascade**. If Redis failed *because* we were already under heavy load, failing open sends all of that load straight to the backend and can take down everything.

**Our choice: fail closed.** It feels backwards when we said we want high availability. But for a social media platform, limiter failures tend to happen during traffic spikes, which is exactly when we need protection. In a viral moment, a flood of posts, timeline loads and notifications could crush the databases. A short period of rejected requests beats a full platform collapse.

#### Great solution: stop Redis from going down in the first place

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

### 3) How do we keep latency low?

Every check is a network round trip to Redis. Redis itself is sub-millisecond, but the network can add a few milliseconds. At 1M requests per second, that matters.

#### Good solution: connection pooling

**Approach.** Don't open a new TCP connection to Redis for every check. Each gateway keeps a **pool** of open connections and reuses them. That removes the handshake cost, which can be 20–50 ms depending on distance. Most Redis client libraries pool for you. You just need to size the pool for your traffic and Redis response times.

**Challenges.** Pools need tuning. Too small and requests wait for a free connection. Too big and Redis spends effort on idle connections.

#### Great solution: pooling plus regional deployment

**Approach.** The biggest win is **putting the rate limiter near the users**. Run gateways and Redis clusters in several regions. A user in Tokyo talking to Redis in Virginia pays a long round trip on every request. Talking to Redis in Tokyo is close to free.

**Challenges.** Keeping counts consistent across regions is hard. For rate limiting, we can usually accept eventual consistency between regions in exchange for speed. *(extra)* The simplest version: each region enforces its own limit for the users it serves, and we don't sync counts globally.

**Other tricks worth naming, but not leading with.**

- **Caching bucket state locally** in the gateway. Risky, because stale counts mean wrong decisions.
- **Pipelining or Lua scripts** to cut round trips. (We already use Lua for correctness, so we get one round trip per check for free.)
- **Batching** checks when several requests from the same user arrive together.

These add complexity and usually aren't needed once pooling and regional deployment are in place. Skip them unless asked.

### 4) How do we handle hot keys?

A **hot key** is one bucket getting so much traffic that it overloads its shard. For a rate limiter, that means a single user or IP sending tens of thousands of requests a second. Often that's abuse (DDoS, broken bots). But it can also be legitimate: analytics jobs, data pipelines or mobile apps that refresh too eagerly.

> **Pattern: scaling reads.** Even though a limiter is mostly writes, thousands of checks per second against one key put huge pressure on one shard. Same problem as a hot key in a cache.

We handle the two cases differently.

#### Good solution: help legitimate heavy clients

**Approach.**

- **Client-side rate limiting.** Encourage well-behaved clients to limit themselves and smooth their traffic. Many SDKs do this out of the box and read our response headers. That protects our shards and lowers load.
- **Batching.** Let clients bundle several operations into one request, so there are fewer checks.
- **Premium tiers.** Offer higher limits to power users who need them, maybe on dedicated infrastructure.

**Challenges.** We can't force clients to behave. This only helps the ones who cooperate.

#### Great solution: also cut off abusive traffic early

**Approach.**

- **Automatic blocking.** If a client keeps hitting the limit (say 10 times in a minute), put their IP or API key on a **blocklist** for a while. The gateway can check the blocklist first and reject without touching the bucket at all. The list can live in a Redis shard, with gateways caching it.
- **DDoS protection.** Services like Cloudflare or AWS Shield spot and drop attack traffic before it ever reaches the rate limiter.

**Challenges.** Shared IPs. An office NAT or public Wi-Fi can put many real users behind one IP. Plan for that up front: set higher limits on IP-based rules, and lean on user-based limits wherever people are logged in.

The point: client-side limiting is a useful **extra layer**. It doesn't replace server-side limiting (we can't trust clients), but it lowers load and stops good clients from accidentally creating hot shards.

### 5) How do we change rules without redeploying?

So far rules have been fixed. In real life we need to change them on the fly: raise limits for a product launch, give premium customers more, or tighten them fast during an attack.

#### Good solution: gateways poll for config

**Approach.** Store rules in a database or a config service. Each gateway checks for changes on a timer, say every 30 seconds, and caches the rules locally. It can be as simple as a table with `client_type`, `endpoint`, `requests_per_minute` and so on. This is the most common setup because it's simple and covers most needs.

**Challenges.** Delay. Between changing a rule and every gateway picking it up, up to 30 seconds can pass. That's fine most of the time, but painful if you need to clamp down on an attack right now.

#### Great solution: push changes with ZooKeeper (or etcd)

**Approach.** Push changes to gateways instead of waiting for them to ask. **ZooKeeper** was built for exactly this: it stores config and lets clients **watch** it, so every connected gateway gets notified the moment something changes. etcd, Redis Pub/Sub or a custom service with long-lived connections also work. An operator edits a rule and every gateway has it within seconds.

**Challenges.** Much more complexity. We have to handle dropped connections, make sure every gateway actually got the update, and deal with partial updates where some gateways changed and others didn't. We also need a fallback when the push system is down. *(extra)* A common answer: gateways keep the last known rules in memory and also poll slowly as a backup.

This is usually only worth it when rules must change very fast, such as security incidents or high-frequency trading.

---

## Final Design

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

### The whole flow, end to end *(extra)*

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

## More Follow-up Questions *(extra)*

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

## What is Expected at Each Level?

**Mid-level (E4).** About 80% breadth, 20% depth. Build a high-level design that meets the functional requirements, even if some parts are black boxes. Explain **one algorithm clearly** (token bucket is fine), put the limiter in a sensible place (the API gateway), and choose **Redis for shared state**. When asked about scale, recognise that Redis needs sharding and roughly how. Expect the interviewer to ask why you chose Redis and how it works.

**Senior (E5).** About 60% breadth, 40% depth. Compare algorithms confidently and justify your pick, then move quickly to the distributed problems. Know consistent hashing, Redis Cluster and connection pooling without being led. Know the check must be **atomic** (transactions or Lua). Explain fail open vs fail closed, the trade-offs between placements, and bring up hot keys, Redis availability and latency on your own. Have an opinion on how rules get updated.

**Staff+ (E6+).** About 40% breadth, 60% depth. Bring real production experience. Spot edge cases, talk about observability and operational procedures without being asked. Discuss multi-region deployment and consistency across regions, gradual rollouts and canaries as routine topics. Staff candidates often don't get this exact question, but if they do, they should set up the basics quickly and spend most of the time on failure modes and operating it in production.

---

## Common Mistakes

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

## Real-World Trivia *(extra)*

Nice to drop in at senior or staff level. Don't build your answer around it.

- **HTTP 429** was added in RFC 6585 in 2012. Before that, APIs used a mix of 403, 503 and made-up codes.
- **Stripe** has written publicly about using token buckets in Redis for its API limits, with separate limiters for request rate and concurrent requests.
- **Envoy** and **NGINX** both ship rate limiting at the proxy layer. Envoy can call out to a global rate-limit service backed by Redis, which is close to this design.

<!-- QUIZ-START -->

---

## Quiz & Flashcards <a id="quiz-and-flashcards"></a>

> Also available as a separate file: [18-rate-limiter-quiz.md](18-rate-limiter-quiz.md). All topics together: [00-all-topics-quiz.md](00-all-topics-quiz.md). Click each item to reveal the answer.

### Flashcards

<details><summary><b>1.</b> What does a rate limiter do, and what status code does it return when a client goes over the limit?</summary>

It caps how many requests a client can send in a time period, like 100 per minute per user. Requests over the cap are rejected with HTTP 429 "Too Many Requests".

</details>

<details><summary><b>2.</b> What are the three functional requirements for this rate limiter?</summary>

Identify clients by user ID, IP address or API key. Limit requests based on configurable rules. Reject requests over the limit with HTTP 429 and useful headers.

</details>

<details><summary><b>3.</b> What are the three non-functional requirements?</summary>

Under 10 ms per check, high availability with eventual consistency being fine, and handling 1M requests per second across 100M daily active users.

</details>

<details><summary><b>4.</b> Why is the rate limiter on the server side and not trusted to the client?</summary>

We can't trust clients to slow themselves down. Client-side limiting is a useful helper layer, but it can't replace server-side limiting.

</details>

<details><summary><b>5.</b> What are the three core entities?</summary>

Rule (the policy: how many requests, what window, who and which endpoints), Client (user, IP or API key being limited) and Request (an incoming call with identity, endpoint and timestamp).

</details>

<details><summary><b>6.</b> What does the rate limiter's interface look like?</summary>

One function, not REST endpoints: `isRequestAllowed(clientId, ruleId)` returning `passes`, `remaining` and `resetTime`. The last two become response headers.

</details>

<details><summary><b>7.</b> Why is this a write-heavy problem?</summary>

Every one of the 1M checks per second reads and then updates a counter. So every check is a write, not just a read.

</details>

<details><summary><b>8.</b> Roughly how many Redis nodes do we need for 1M checks per second, and why?</summary>

About 10 or more. One node does about 100k–200k simple operations per second, and each check needs more than one operation, so one node handles roughly 50k–100k checks.

</details>

<details><summary><b>9.</b> Is memory the bottleneck for storing token buckets? Why or why not?</summary>

No. A bucket is two small numbers, so even 100M buckets at about 100 bytes each is around 10 GB. Operations per second is the real limit.

</details>

<details><summary><b>10.</b> Why did we pick the API gateway as the place for the rate limiter?</summary>

Every request hits it first, so blocked requests never reach the backend, like a bouncer at the door. It gives central control without the extra network hop of a separate limiter service.

</details>

<details><summary><b>11.</b> Where does the gateway get the user ID, the API key and the IP?</summary>

User ID from the JWT in the Authorization header, API key from the `X-API-Key` header, and IP usually from `X-Forwarded-For`.

</details>

<details><summary><b>12.</b> When several rules apply to one request, which one wins?</summary>

The strictest one. If Alice has plenty of user allowance left but her IP has hit its limit, she is blocked.

</details>

<details><summary><b>13.</b> How does a token bucket work?</summary>

Each client has a bucket holding up to a max number of tokens (burst size) that refills at a steady rate. Each request takes one token, and with no token the request is rejected.

</details>

<details><summary><b>14.</b> What two values does Redis store per token bucket, and why set `EXPIRE`?</summary>

`tokens` and `last_refill`. `EXPIRE` (1 hour) deletes buckets of idle users so they don't fill up Redis forever.

</details>

<details><summary><b>15.</b> Why isn't `MULTI`/`EXEC` alone enough to make the token bucket check safe?</summary>

It makes the writes atomic, but the read happens outside the transaction. Two gateways can both read "1 token left" and both let a request through. A Lua script makes the whole read-calculate-write one atomic step.

</details>

<details><summary><b>16.</b> Why do we fail fast with 429 instead of queuing extra requests?</summary>

Queues eat memory, clients assume failure and retry (adding load), and response times become unpredictable. Queuing only fits niche cases like batch jobs.

</details>

<details><summary><b>17.</b> Which headers do we send with a 429?</summary>

`X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` (Unix timestamp), and in some systems `Retry-After` (seconds to wait).

</details>

<details><summary><b>18.</b> How does Redis Cluster shard keys, and what limit does it put on Lua scripts?</summary>

It splits keys into 16,384 hash slots spread over nodes, and the client library routes each command. A Lua script can only touch keys on the same slot, so use a hash tag like `bucket:{alice}:search` to group a user's keys.

</details>

<details><summary><b>19.</b> What is the "great" answer for keeping latency low?</summary>

Connection pooling plus regional deployment: run gateways and Redis in several regions close to users, accepting eventual consistency between regions.

</details>

<details><summary><b>20.</b> What separates a senior (E5) answer from a mid-level (E4) answer?</summary>

Mid-level explains one algorithm well, puts the limiter at the gateway and uses Redis with a rough idea of sharding. Senior compares algorithms, knows checks must be atomic, knows consistent hashing, Redis Cluster and pooling, explains fail open vs closed, and raises hot keys and latency on their own.

</details>

### Quiz

**1. Which item is explicitly out of scope for this design?**

- A) Identifying clients by API key
- B) Strong consistency across all nodes
- C) Returning helpful headers with a 429
- D) Handling 1M requests per second

<details><summary>Answer</summary>

**B.** The design chooses availability with eventual consistency and puts strong consistency below the line. Handling 1M requests per second (D) is a core non-functional requirement, not out of scope.

</details>

**2. Why is putting the rate limiter inside each service (in-process) the bad option?**

- A) It adds a network round trip to every request
- B) It needs a ZooKeeper cluster to work
- C) It can't return HTTP 429
- D) Each server only sees its own slice of traffic, so limits can be off by a factor of the server count

<details><summary>Answer</summary>

**D.** With 5 servers and a limit of 100, each might see only 20 requests and think all is fine. The extra network hop (A) is the problem with a separate limiter service, not with in-process limiting.

</details>

**3. What is the main downside of a dedicated rate-limiting service compared with the gateway option?**

- A) An extra network hop on every request and another service that can fail
- B) It can't see any business context like the user's tier
- C) Its limits are only correct with one app server
- D) It can't use Redis for state

<details><summary>Answer</summary>

**A.** Every request pays for an extra round trip, and you must decide what happens when the service is down. Lack of business context (B) is actually the gateway's weakness; the dedicated service can receive rich context.

</details>

**4. With a fixed window counter of 100 per minute, what problem can happen?**

- A) It needs to store every request timestamp
- B) It never resets the count
- C) A client can send 100 at 12:00:59 and 100 at 12:01:00, getting 200 in two seconds
- D) It assumes traffic was spread evenly over the previous window

<details><summary>Answer</summary>

**C.** The boundary problem lets a client double the intended rate around the window edge. Assuming even traffic (D) is the weakness of the sliding window counter, not the fixed window.

</details>

**5. Sliding window counter, limit 100 per minute. Last minute had 80 requests, this minute has 30 so far, and we're 25% into this minute. What happens?**

- A) Rejected, estimate is 110
- B) Allowed, estimate is 90
- C) Allowed, estimate is 50
- D) Rejected, estimate is 100

<details><summary>Answer</summary>

**B.** The estimate is 75% of 80 (60) plus 30, which is 90, under the limit. Adding the full 80 plus 30 (A) ignores the weighting the algorithm relies on.

</details>

**6. Why is the sliding window log a poor fit at 1M requests per second?**

- A) It stores a timestamp for every request, so memory and CPU grow quickly
- B) It is inaccurate at window boundaries
- C) It cannot reject requests
- D) It only works with a single Redis node

<details><summary>Answer</summary>

**A.** It's perfectly accurate, but a client sending 1000 a minute means 1000 stored timestamps, times millions of users. Boundary inaccuracy (B) belongs to the fixed window, not the log.

</details>

**7. Why was the token bucket chosen?**

- A) It is the only algorithm with exact accuracy
- B) It needs no shared state across gateways
- C) It never allows bursts
- D) It's simple, uses two values per client and handles both a steady rate and short bursts

<details><summary>Answer</summary>

**D.** It fits bursty real API traffic cheaply, and Stripe uses it. Exact accuracy (A) is the sliding window log's strength, and the token bucket does allow bursts up to the bucket size.

</details>

**8. Two requests for Alice arrive at the same moment on two gateways. Both read "1 token left" and both are allowed. What's the fix?**

- A) Wrap only the writes in `MULTI`/`EXEC`
- B) Keep buckets in each gateway's memory
- C) Run the whole read, calculate and write as one Lua script in Redis
- D) Increase the bucket size by one

<details><summary>Answer</summary>

**C.** Redis runs a Lua script start to finish with nothing in between, so the read-modify-write becomes atomic. `MULTI`/`EXEC` (A) makes the writes atomic but leaves the read outside, which is exactly the race.

</details>

**9. To scale Redis to 1M checks per second, what is the key rule when sharding?**

- A) All of a client's requests must land on the same shard, so shard by the client key
- B) Spread each client's requests evenly across all shards
- C) Shard by endpoint so each shard handles one API
- D) Shard by timestamp so each shard owns a time window

<details><summary>Answer</summary>

**A.** If Alice's bucket lived on different shards for different requests, her state would be split and useless. Spreading one client across shards (B) is the "sharding by the wrong key" mistake.

</details>

**10. Interviewer asks: "Why not just use Redis Cluster instead of writing consistent hashing in the gateway?" What's the best reply?**

- A) Redis Cluster can't shard data
- B) Agree: Redis Cluster is the great option, using 16,384 hash slots and client-library routing, so no custom hashing code
- C) Redis Cluster requires a single big node
- D) Consistent hashing in the gateway is always better because it supports Lua

<details><summary>Answer</summary>

**B.** Redis Cluster does the sharding and routing for you, removing custom routing logic. Option D is wrong because Redis Cluster supports Lua too; it just limits a script to keys on one slot.

</details>

**11. For the social media platform, what does the design choose when Redis can't be reached, and why?**

- A) Fail open, because availability is a core requirement
- B) Queue requests until Redis comes back
- C) Fail closed, because limiter failures tend to happen during traffic spikes, when protection matters most
- D) Switch every gateway to in-process counters forever

<details><summary>Answer</summary>

**C.** A short period of rejected requests beats a full platform collapse during a viral spike. Fail open (A) sounds like it fits availability, but it can cascade by sending the full spike straight to the backend.

</details>

**12. What is the "great" solution for Redis high availability, and what is its trade-off?**

- A) A single bigger Redis machine; costs more money
- B) Fail open; loses protection briefly
- C) Local caching in gateways; stale counts
- D) Replicas per shard with automatic failover; async replication may lose a few recent token updates

<details><summary>Answer</summary>

**D.** Replicas prevent the outage instead of just choosing a failure mode, and losing a few updates fits "availability over consistency". Fail open (B) is only damage control, not prevention.

</details>

**13. One API key is sending tens of thousands of requests per second and keeps hitting the limit. Its shard is overloaded. What's the "great" move?**

- A) Queue its extra requests
- B) Auto-blocklist the key after repeated violations, checked before touching the bucket, plus DDoS protection
- C) Give it a bigger token bucket
- D) Move the key to every shard at once

<details><summary>Answer</summary>

**B.** A blocklist rejects abusive traffic without touching the hot bucket, and services like Cloudflare or AWS Shield drop attacks earlier. Bigger limits (C) are for legitimate heavy users via premium tiers, not abusers.

</details>

**14. An attack starts and you must tighten a rule right now. Gateways poll config every 30 seconds. What does the doc suggest?**

- A) Push changes with ZooKeeper (or etcd) watches so gateways get updates within seconds
- B) Redeploy every gateway with new code
- C) Poll every 30 minutes instead
- D) Store rules only in Redis buckets

<details><summary>Answer</summary>

**A.** ZooKeeper watches notify gateways immediately, at the cost of more complexity and needing a fallback. Polling (C) only makes the delay worse, and redeploying (B) is what we're trying to avoid.

</details>

**15. Why should IP-based rules have higher limits than user-based rules?**

- A) IPs are easier to fake than JWTs
- B) IP lookups are slower in Redis
- C) Many real users can share one IP behind an office NAT or public Wi-Fi
- D) IP rules are only used for the global limit

<details><summary>Answer</summary>

**C.** A tight IP limit can block a whole office; lean on user-based limits wherever people are logged in. Option A is not the reason the doc gives; the concern is shared IPs, not spoofing.

</details>

<!-- QUIZ-END -->
