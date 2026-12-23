# Design a Distributed Cache (Redis-like): Quick Recap

> A 5-minute refresher. Full walkthrough: [09-distributed-cache-detailed.md](09-distributed-cache-detailed.md). Based on [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/distributed-cache) (premium; requirements and outline only) and their [Redis deep dive](https://www.hellointerview.com/learn/system-design/deep-dives/redis).

## The story in 30 seconds

Start with one server holding a **hash table** in memory. Store an expiry time with each key and remove expired keys both **on read** and with a **background job**. Pair the hash table with a **doubly linked list** so we can evict the **least recently used** key in O(1). Then scale out: split keys across ~40 nodes using **consistent hashing** (or Redis-style **hash slots**), give each primary an **async replica** that takes over on failure, and let the **client route** straight to the right node. Finally, handle **hot keys** with copies and local caching for reads, and split keys for writes.

## Requirements

**Functional.** Users should be able to:

1. `set`, `get` and `delete` key-value pairs.
2. Configure an expiration time (TTL) per key.

And the cache should:

3. Evict data using LRU when full.

*Out of scope:* configuring the cache size.

**Non-functional.** The system should:

1. Be highly available. Eventual consistency is fine.
2. Be fast: under 10 ms for `get` and `set`.
3. Scale to 1 TB of data and 100k requests per second.

*Out of scope:* durability, strong consistency, complex queries, transactions.

## Numbers worth remembering

- **1 TB, 100k requests per second.** Given by the interviewer.
- *(extra)* ~32–50 GB usable per node means **~40 primaries**, ~80 machines with one replica each.
- *(extra)* A Redis node does ~100k ops per second, so each node only sees ~2.5k. **Memory is the bottleneck, not throughput.**
- Redis Cluster has **16,384 hash slots**.

## Entities and API

**Key**, **Value**, **TTL**.

```text
POST   /:key    { value, ttl? }
GET    /:key    -> { value }
DELETE /:key
```

In Redis terms: `SET key value EX 60`, `GET key`, `DEL key`.

## High-level design, step by step

1. **Set, get, delete.** A single cache server with an in-memory hash table. Average O(1) for everything.
2. **TTL.** Save `expiresAt = now + ttl` with each value. On `get`, an expired key is deleted and treated as a miss. A background job samples keys and removes expired ones nobody reads.
3. **LRU.** The hash table points into a doubly linked list ordered by use. Every access moves the entry to the head. When memory is full, drop entries from the tail.

## Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>- Retrieves map of keys to nodes<br/>- Consistent hashing / hash slots<br/>- Connection pool<br/>- Batching and pipelining<br/>- Local cache for hot keys"]
    M1["Main<br/>(0-100)<br/>- Hash Table<br/>- LRU Linked List<br/>- TTL cleanup"]
    M2["Main<br/>(101-200)"]
    M3["Main<br/>(201-300)"]
    S1["Secondary<br/>(0-100)"]
    S2["Secondary<br/>(101-200)"]
    S3["Secondary<br/>(201-300)"]
    C -->|"set / get / delete"| M1
    C --> M2
    C --> M3
    M1 -->|"async replication"| S1
    M2 -->|"async replication"| S2
    M3 -->|"async replication"| S3
```

## Deep dives: bad, good, great

**1. High availability and fault tolerance.**
- *Bad:* one node, no replicas. A crash means a cold cache and a flood of database reads.
- *Good:* synchronous replication. Safe, but every write waits on the slowest replica.
- *Great:* **async replication with automatic failover**. Nodes gossip, a majority agrees a primary is dead, and a replica is promoted. A few recent writes can be lost, which is fine for a cache.

**2. Scaling to 1 TB.**
- *Bad:* one giant machine.
- *Good:* shard behind a routing proxy. Simple clients, but an extra hop on every request.
- *Great:* **client-side routing**. Clients cache the key-to-node map and go straight to the owner. A `MOVED` reply tells them to refresh.

**3. Even key distribution.**
- *Bad:* `hash(key) % N`. Adding a node moves almost every key.
- *Good:* **consistent hashing**. Only ~1/N of keys move, but ranges can be lopsided.
- *Great:* consistent hashing with **virtual nodes** (or fixed **hash slots** as in Redis). Even load, and a dead node's keys spread over many nodes.

**4. Hot key, read-heavy.**
- *Bad:* do nothing or add nodes. The key still lives on one node.
- *Good:* read from replicas. Limited by the replica count, slightly stale.
- *Great:* **key copies** (`product:123:1` to `:10`, read a random one) plus a **local client cache** with a short TTL.

**5. Hot key, write-heavy.**
- *Bad:* every write hits one key.
- *Good:* **batch writes** on the client. Lags a little, and a crash loses the buffer.
- *Great:* **split the key** into sub-keys, write to a random one, sum on read. Only works for values you can combine, like counters.

**6. Performance.**
- *Good:* **connection pooling**. No new TCP connection per request.
- *Great:* pooling plus **pipelining / `MGET`**, client-side routing (no proxy hop), and small values.

## Things worth saying out loud

- "Memory is the bottleneck here, not request rate, so we shard mainly to fit the data."
- "A hash map plus a doubly linked list gives O(1) LRU."
- "Expire lazily on read so clients never see stale keys, and actively in the background so unread keys don't leak memory."
- "We said eventual consistency is fine, so async replication keeps writes fast. The cost is losing a few writes on failover."
- "Modulo hashing reshuffles everything when the cluster changes. Consistent hashing only moves a small share."
- "Replicas help hot reads, but not hot writes. Hot writes need the key split up."
- *(extra)* "This is a cache, not a system of record. The database stays the source of truth."

## Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| How do apps use it? | Cache-aside: read cache, on miss read the database and fill the cache, delete the key on update |
| Cache stampede? | One request rebuilds the value under a short lock, add jitter to TTLs, refresh hot keys early |
| Need durability? | RDB snapshots or AOF (loses up to ~1 s by default), or MemoryDB for real durability |
| LRU vs LFU? | LFU survives one-off scans that would flush an LRU cache |
| Single thread slow? | Commands take microseconds and need no locks. Run more nodes to use more cores |
| Add a node live? | Move slots one at a time, `ASK` redirects during the move, clients refresh the map |

## What's expected at each level

- **Mid-level:** a clean API, a single-node design with TTL and O(1) LRU, and knowing you need replication and sharding.
- **Senior:** quick single-node design, then deep on sharding (why modulo fails), async replication trade-offs, and at least one hot key fix.
- **Staff+:** failover and split brain, hot reads vs hot writes, client-side performance, and numbers showing memory is the real constraint.

## Red flags

Going distributed before the single node works. Modulo hashing. Expiring only on read. LRU that isn't O(1). Synchronous replication when latency matters and eventual consistency is allowed. Thinking replicas fix a write-hot key. Treating the cache as the source of truth.

<!-- QUIZ-START -->

---

## Quiz & Flashcards <a id="quiz-and-flashcards"></a>

> Also available as a separate file: [09-distributed-cache-quiz.md](09-distributed-cache-quiz.md). All topics together: [00-all-topics-quiz.md](00-all-topics-quiz.md). Click each item to reveal the answer.

### Flashcards

<details><summary><b>1.</b> What are the three core functional requirements of the distributed cache?</summary>

Users can `set`, `get` and `delete` key-value pairs, users can set a TTL per key, and the cache evicts data with an LRU policy when it is full.

</details>

<details><summary><b>2.</b> What scale numbers do we design for?</summary>

Up to 1 TB of data and a peak of 100k requests per second, with under 10 ms latency for `get` and `set`.

</details>

<details><summary><b>3.</b> Which non-functional concerns are explicitly out of scope?</summary>

Durability, strong consistency, complex queries and transactions. Eventual consistency is acceptable.

</details>

<details><summary><b>4.</b> What are the core entities?</summary>

Key (a unique string), Value (an opaque blob of bytes) and an optional expiration time (TTL).

</details>

<details><summary><b>5.</b> Roughly how many primary nodes do we need, and why?</summary>

About 40. With ~32-50 GB usable per 64 GB node, 1 TB needs ~32 nodes, plus headroom. With one replica each that is ~80 machines.

</details>

<details><summary><b>6.</b> Is the bottleneck memory or throughput?</summary>

Memory. A Redis node handles ~100k ops per second, so 100k requests per second over 40 nodes is only ~2.5k per node. We shard mainly to fit the data.

</details>

<details><summary><b>7.</b> What data structure is at the heart of a single cache node?</summary>

An in-memory hash table, which gives average O(1) lookups, inserts and deletes.

</details>

<details><summary><b>8.</b> How is a TTL stored when a `set` arrives?</summary>

It is turned into an absolute time, `expiresAt = now + ttl`, and saved next to the value.

</details>

<details><summary><b>9.</b> Why do we need both lazy and active expiry?</summary>

Lazy expiry on read makes sure a client never sees an expired value. Active background cleanup removes expired keys nobody reads again, which would otherwise sit in memory forever.

</details>

<details><summary><b>10.</b> How does Redis keep background expiry cheap?</summary>

It samples a small batch of keys with a TTL, deletes the expired ones, and repeats straight away if many in the sample were expired, instead of scanning every key.

</details>

<details><summary><b>11.</b> How do we get O(1) LRU eviction?</summary>

Pair the hash table with a doubly linked list ordered by use. The hash table points to list nodes, every access moves a node to the head, and eviction pops from the tail.

</details>

<details><summary><b>12.</b> Why is synchronous replication only the "good" option for availability?</summary>

Every write waits for the slowest replica, which hurts the 10 ms goal and stalls writes if a replica is slow. It buys strong consistency we said we didn't need.

</details>

<details><summary><b>13.</b> What is the downside of async replication?</summary>

The primary replies before replicas have the write, so a crash right after a write can lose it. For a cache that just means a later miss and a reload from the database.

</details>

<details><summary><b>14.</b> How does Redis Cluster detect a dead primary?</summary>

Nodes gossip about who is alive. When a majority of primaries agree one has stopped responding, one of its replicas is promoted.

</details>

<details><summary><b>15.</b> How many hash slots does Redis Cluster use, and how is a key mapped?</summary>

16,384 slots. A key maps with `CRC16(key) mod 16384`, and each primary owns a range of slots.

</details>

<details><summary><b>16.</b> What does a `MOVED` error tell the client?</summary>

The slot now lives on a different node (after a reshard or failover). The client follows the pointer and refreshes its cached slot map.

</details>

<details><summary><b>17.</b> What is a hash tag in Redis?</summary>

Only the part inside `{braces}` is hashed, so keys like `{user:123}:profile` and `{user:123}:cart` land in the same slot and can be used together in multi-key commands.

</details>

<details><summary><b>18.</b> Why do virtual nodes improve consistent hashing?</summary>

Each physical node gets many small, scattered ranges, so load evens out and a dead node's keys spread over many nodes instead of one neighbour.

</details>

<details><summary><b>19.</b> Why don't replicas help a write-hot key?</summary>

Every write still has to go to the single primary that owns the key. Replicas only add read capacity.

</details>

<details><summary><b>20.</b> What is a cache stampede and one way to stop it?</summary>

A popular key expires and many requests miss at once, all hitting the database. Let one request rebuild the value under a short lock (`SET key token NX EX 5`), or add jitter to TTLs.

</details>

### Quiz

**1. Out of the box, what does Redis do when memory is full?**

- A) Evicts the least recently used key
- B) Rejects new writes until eviction is turned on
- C) Evicts a random key
- D) Spills data to disk

<details><summary>Answer</summary>

**B.** By default Redis doesn't evict, it rejects writes once memory is full, so for a cache you must enable a policy like `allkeys-lru`. A is wrong because LRU only happens once you configure it.

</details>

**2. You add one node to a 40-node cluster that uses `hash(key) % N`. Roughly what share of keys move?**

- A) About 1/40
- B) About 25%
- C) About 50%
- D) About 97%

<details><summary>Answer</summary>

**D.** Changing N remaps almost every key, about 97% here, causing a near-total miss storm. A (1/N) is what consistent hashing gives, not modulo.

</details>

**3. The interviewer asks how you handle availability given eventual consistency is fine and latency must be under 10 ms. What is the best answer?**

- A) Async replication with automatic failover via gossip
- B) Synchronous replication to all replicas
- C) A single node per shard that restarts and rewarms on crash
- D) Writing every value to disk before replying

<details><summary>Answer</summary>

**A.** Async replication keeps writes fast and a replica is promoted when a majority agrees the primary is down. B is safe but makes every write wait for the slowest replica, which hurts latency.

</details>

**4. Why is a routing proxy only the "good" option for scaling?**

- A) It can't spread keys evenly
- B) It needs a doubly linked list on every client
- C) It adds an extra network hop and must itself be scaled and kept available
- D) It forces synchronous replication

<details><summary>Answer</summary>

**C.** Every request goes through the proxy, adding latency and another layer to run. A is wrong: a proxy can shard evenly; the problem is the hop, which client-side routing removes.

</details>

**5. A viral product key is read far more than anything else. What is the "great" fix?**

- A) Store copies like `product:123:1` to `:10`, read a random one, and add a short-TTL local client cache
- B) Add more nodes to the cluster
- C) Read from the shard's replicas only
- D) Switch to modulo hashing

<details><summary>Answer</summary>

**A.** Copies spread reads across many nodes and the local cache stops most reads leaving the app server. C helps but is capped by the replica count of that one shard; B does nothing because the key still lives on one node.

</details>

**6. A global view counter gets incremented on every request. What is the "great" solution?**

- A) Read the counter from replicas
- B) Split it into sub-keys like `views:video:42#1` to `#10`, write to a random one, and sum on read
- C) Add a client-side cache with a 1 second TTL
- D) Use synchronous replication

<details><summary>Answer</summary>

**B.** Splitting the key spreads writes over up to ten nodes, and reads add them up. A doesn't help because replicas only add read capacity and every write still hits the one primary.

</details>

**7. When does splitting a hot key into sub-keys NOT work?**

- A) For counters
- B) For sets
- C) When writes come from many app servers
- D) For a plain value where the last write should win

<details><summary>Answer</summary>

**D.** Sub-keys only work for values you can combine, like counters or sets. A and B are exactly the cases it works for.

</details>

**8. What is the main risk of batching writes on the client for a hot key?**

- A) It needs more replicas
- B) It breaks consistent hashing
- C) The cached value lags by the batch window and a crashed app server loses its buffer
- D) It makes each read ten times more expensive

<details><summary>Answer</summary>

**C.** Batching turns many `+1`s into one `+1000`, but the value lags and buffered updates can be lost. D describes the cost of splitting keys, not batching.

</details>

**9. A design only deletes expired keys when they are read. What goes wrong?**

- A) Keys nobody reads again stay in memory forever
- B) Clients may see expired values
- C) LRU stops being O(1)
- D) Writes become synchronous

<details><summary>Answer</summary>

**A.** Without background cleanup, unread expired keys leak memory. B is wrong because lazy expiry on read is exactly what stops clients seeing expired values.

</details>

**10. What is the main weakness of plain consistent hashing without virtual nodes?**

- A) Adding a node moves almost every key
- B) It needs a proxy
- C) Ranges can be lopsided and a dead node's load lands on one neighbour
- D) It can't support TTLs

<details><summary>Answer</summary>

**C.** With few points on the ring, nodes own very different range sizes and failure dumps load on a single neighbour. A describes modulo hashing; consistent hashing only moves about 1/N of keys.

</details>

**11. Why does Redis run each command on a single thread?**

- A) Multi-threading isn't possible with hash tables
- B) Commands take microseconds, and one thread means no locks or races in the hash table
- C) To make replication synchronous
- D) To save memory on LRU pointers

<details><summary>Answer</summary>

**B.** Commands are fast, network I/O is the real cost, and a single thread avoids locking. To use more cores you run more nodes per machine. A is false; it is a design choice, not a limitation.

</details>

**12. A page needs 100 keys from the cache. What helps latency the most?**

- A) Opening a new TCP connection per key
- B) Routing all requests through a proxy
- C) Increasing every key's TTL
- D) Pipelining or `MGET` over pooled connections

<details><summary>Answer</summary>

**D.** Batching pays for one round trip instead of 100, and pooling avoids connection setup. A is the opposite: each new connection adds at least one extra round trip.

</details>

**13. In a network split, the old primary on the minority side keeps taking writes. What is this called and how does Redis limit it?**

- A) Split brain; the primary stops accepting writes when it can't reach the majority for a while
- B) Cache stampede; add jitter to TTLs
- C) Hot key; copy the key across nodes
- D) Cold cache; rewarm from the database

<details><summary>Answer</summary>

**A.** Split brain means writes on the minority side are later thrown away, so Redis has a cut-off primary stop accepting writes. B is a different problem about many keys expiring at once.

</details>

**14. Why does Redis's real LRU sample keys instead of keeping a full linked list?**

- A) Linked lists can't be O(1)
- B) Sampling gives exact LRU
- C) Two extra pointers per key cost memory, and sampling is close enough for a cache
- D) Sampling is needed for async replication

<details><summary>Answer</summary>

**C.** Redis samples a handful of keys and evicts the oldest to save per-key memory, which approximates LRU well. B is wrong; it is approximate, not exact.

</details>

**15. What is expected from a senior (E5) candidate that a mid-level candidate may skip?**

- A) A clean API only
- B) Explaining why modulo hashing breaks, choosing async replication with its trade-off, and spotting hot keys unprompted
- C) Letting the interviewer drive every deep dive
- D) Building LRU by sorting on last access time

<details><summary>Answer</summary>

**B.** Seniors move fast through the single node and go deep on sharding, replication and hot keys themselves. C fits mid-level, and D is listed as a common mistake because it isn't O(1).

</details>

<!-- QUIZ-END -->
