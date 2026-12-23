# Design a Distributed Rate Limiter: Quick Recap

> A 5-minute refresher. Full walkthrough: [18-rate-limiter-detailed.md](18-rate-limiter-detailed.md). Based on [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/distributed-rate-limiter) ([video](https://youtu.be/MIJFyUPG4Z4)).

## The story in 30 seconds

Every request hits the **API gateway** first. The gateway works out who the client is (user ID from the JWT, API key, or IP), finds the **rules** that apply, and checks each one against that client's **token bucket** in **Redis**. The check runs as one **Lua script**, so two gateways can't both spend the last token. If every rule passes, the request goes on to the server. If not, the client gets **429** with headers saying when to retry. Redis is **sharded by client key** (Redis Cluster) with **replicas** for failover, and rules are pushed to gateways by **ZooKeeper**.

## Requirements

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

## Numbers worth remembering

- **1M checks per second**, each a read plus a write. This is a write-heavy problem.
- One Redis node does **~100k–200k ops per second**, so about **50k–100k checks**. We need **~10 shards**.
- Bucket state is two numbers per client. Buckets **expire after 1 hour** idle.
- Polling for rule changes every **30 seconds** is the simple option. Push is faster.

## Entities and interface

**Rule**, **Client**, **Request**.

```text
isRequestAllowed(clientId, ruleId) -> { passes: boolean, remaining: number, resetTime: timestamp }
```

## High-level design, step by step

1. **Identify clients.** Put the limiter in the **API gateway** (the bouncer at the door). In-process limiters only see their own traffic. A separate limiter service adds a network hop to every request. Identify by user ID (JWT), API key (`X-API-Key`) or IP (`X-Forwarded-For`). Layer rules (per user, per IP, per endpoint, global) and enforce the **strictest**.
2. **Limit with rules.** Pick an algorithm, then store its state in Redis so all gateways share it.
   - *Fixed window:* count per minute, resets on the minute. Simple, but allows 2x bursts at the boundary.
   - *Sliding window log:* store every timestamp. Exact, but memory-hungry.
   - *Sliding window counter:* weight last window's count by how far we are into this one. Cheap and close, but approximate.
   - *Token bucket:* tokens refill at a steady rate up to a max. Each request takes one. **Our pick.** Handles bursts, two values per client.

   Reading the bucket and then writing it back is a **race condition**. Do the whole read, calculate, write in one **Lua script**.
3. **Reject with 429.** Fail fast, don't queue. Send `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` and optionally `Retry-After`.

## Final design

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

## Deep dives: bad, good, great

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

## Things worth saying out loud

- "Limits have to be global, so the state can't live in one server's memory."
- "The gateway is the bouncer: blocked requests never reach the backend."
- "I'll use a token bucket because it allows short bursts but still caps the steady rate."
- "Read then write is a race. A Lua script makes the whole check atomic."
- "Shard by the same key we limit on, so each client's bucket lives in one place."
- "Fail open or fail closed depends on the system. Here I'd fail closed, because outages happen during spikes."
- "We fail fast with 429 instead of queuing, and tell the client when to retry."

## Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| Skip Redis on most requests? | Local counters synced every few hundred ms. Approximate, but fits eventual consistency |
| Clock differences between gateways? | Use `redis.call('TIME')` inside the Lua script |
| Global limit for the whole API? | Split the budget across gateways or across several sub-keys |
| Premium users at the gateway? | Put the tier in the JWT |
| Several rules in one script on Redis Cluster? | Use a hash tag like `{alice}` so the keys share a slot |
| Rolling out a new rule? | Shadow mode first, then a small share of traffic |

## What's expected at each level

- **Mid-level:** one algorithm explained well, limiter at the gateway, Redis for shared state, and a rough idea of sharding.
- **Senior:** compare algorithms, atomic checks, consistent hashing and Redis Cluster, fail open vs closed, and raise hot keys and latency yourself.
- **Staff+:** quick fundamentals, then multi-region, observability, rollouts and failure modes from real experience.

## Red flags

Counters in each server's memory. Separate read and write with no atomicity. Sliding window log at 1M rps with no memory plan. No `EXPIRE`. Sharding by the wrong key. Queuing rejected requests. No answer for "what if Redis is down?"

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
