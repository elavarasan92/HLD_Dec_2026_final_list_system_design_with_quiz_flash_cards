# Design a Distributed Cache (Redis-like)

> Based on the [Hello Interview Distributed Cache breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/distributed-cache) and their [Redis deep dive](https://www.hellointerview.com/learn/system-design/deep-dives/redis). Short version: [09-distributed-cache-recap.md](09-distributed-cache-recap.md).
>
> The full breakdown is behind a paywall. The requirements, scale numbers and the list of deep dives come straight from its public part. The explanations under each heading are rebuilt from the Redis deep dive and standard practice, and the diagram labels reuse the Redis deep dive whiteboards where they fit.
>
> Sections marked *(extra)* go beyond the original material. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Medium

---

## Understanding the Problem

**What is a distributed cache?** It's a key-value store that keeps data in memory, spread across many machines. One machine only has so much RAM and CPU. A distributed cache gets around that by splitting the data across a cluster of nodes and copying it, so the cache keeps working when a single node dies.

Think Redis or Memcached. Application servers put hot data in it so they don't have to hit a slower database on every request.

### Functional Requirements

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

### Non-Functional Requirements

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

### Back-of-the-envelope numbers *(extra)*

You don't need to be precise. The point is to find the bottleneck.

- **Memory.** A commodity cache node might have 64 GB of RAM. We can't fill all of it with data (overhead for pointers, fragmentation, the OS), so plan on about 32â€“50 GB usable. 1 TB divided by ~32 GB is about **32 primary nodes**. Add some headroom and call it around 40.
- **Throughput.** A single Redis node handles something like 100k simple operations per second. Spread 100k requests per second over 40 nodes and each node sees ~2.5k. Easy.
- **Replicas.** One replica per primary doubles the node count, to around 80 machines.

So the bottleneck here is **memory, not throughput**. That tells us the main reason to shard is to fit the data, and we've got plenty of CPU headroom for spikes and hot keys.

---

## The Set Up

### Planning the Approach

The plan is the same as any product question. Build a working design one functional requirement at a time, starting with a single node. Then use the non-functional requirements (availability, latency, scale) to drive the deep dives, which is where we spread it across many machines.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10â€“15 min |
| Deep dives | ~10â€“15 min |

### Core Entities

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

### API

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

## High-Level Design

We'll start with a single cache server and make it do everything the functional requirements ask. Scaling it out comes in the deep dives.

### 1) Users can set, get and delete key-value pairs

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

### 2) Users can configure an expiration time for key-value pairs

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

### 3) Data is evicted using an LRU policy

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

## Potential Deep Dives

Now we use the non-functional requirements to harden the design. At mid-level the interviewer may lead here. At senior and staff, you should raise most of these yourself.

### 1) How do we ensure our cache is highly available and fault tolerant?

Right now, if the one server crashes, every client gets misses and all that load lands on the database behind us. We need copies of the data on other machines, and a way to switch over when a node dies.

#### Bad solution: a single node with no replicas

**Approach.** Run one server per shard and hope it stays up. If it crashes, restart it and let the cache warm up again from the database.

**Challenges.** Every restart means a cold cache. All reads fall through to the database at once, which can knock it over. That breaks our availability requirement.

#### Good solution: synchronous replication

**Approach.** Give each primary one or more replicas. On every write, the primary sends the change to its replicas and waits for them to confirm before replying to the client. If the primary dies, a replica already has everything and can take over.

**Challenges.** Every write now waits for the slowest replica. That hurts our 10 ms latency goal, and if a replica is slow or unreachable, writes stall. We're paying for strong consistency we said we didn't need.

#### Great solution: asynchronous replication with automatic failover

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

### 2) How do we ensure our cache is scalable?

1 TB doesn't fit in one machine, and even if it did, one machine would be a bottleneck and a single point of failure. We need to split the data across many nodes. This is called **sharding**: each node owns part of the keyspace.

#### Bad solution: vertical scaling

**Approach.** Buy one huge machine with a terabyte of RAM.

**Challenges.** It's expensive, there's a hard limit on how big a machine gets, and a restart means losing (and refilling) all 1 TB at once. It's also still one point of failure.

#### Good solution: shard behind a routing proxy

**Approach.** Run many cache nodes, each holding a slice of the keys. Clients talk to a **proxy** layer. The proxy works out which node owns a key and forwards the request. Clients don't need to know anything about the cluster. Twemproxy and Envoy's Redis proxy work this way.

**Challenges.** Every request takes an extra network hop through the proxy, which adds latency. The proxy itself now has to be scaled and kept available.

#### Great solution: client-side routing with a cached map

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

### 3) How can we ensure an even distribution of keys across our nodes?

Sharding only helps if each node gets a fair share. It also has to cope with nodes coming and going without reshuffling the whole cache.

#### Bad solution: modulo hashing

**Approach.** Pick the node with `hash(key) % N`, where N is the number of nodes.

**Challenges.** It spreads keys evenly, but change N and almost every key maps to a different node. Add one node to a 40-node cluster and roughly 97% of keys move. For a cache that means a near-total miss storm right when we're trying to add capacity.

#### Good solution: consistent hashing

**Approach.** Put both nodes and keys on a ring of hash values. Each key belongs to the first node you hit going clockwise from the key's position. When a node joins, it only takes keys from its neighbour. When one leaves, only its keys move to the next node. On average just 1/N of the keys move.

**Challenges.** With only a few points on the ring, nodes end up owning ranges of very different sizes. One node might get twice the keys of another. And when a node dies, all its load lands on a single neighbour.

#### Great solution: consistent hashing with virtual nodes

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

### 4) What happens if you have a hot key that is being read from a lot?

Even with a perfect spread of keys, traffic isn't spread evenly. Picture an online shop with 100 cache nodes. One product goes viral and gets as many reads as all the other products combined. Every one of those reads goes to the single node that owns that key. That node melts while the other 99 sit idle.

#### Bad solution: do nothing, or add more nodes

**Approach.** Hope the node can take it, or add nodes to the cluster.

**Challenges.** More nodes don't help. The hot key still lives on exactly one node.

#### Good solution: read from replicas

**Approach.** Let clients read the hot key from the primary and all of its replicas. Three copies means three times the read capacity for that key.

**Challenges.** Gains are limited to the number of replicas for that one shard. Clients have to be configured for replica reads (Redis Cluster clients read from the primary by default). Reads can be a little stale.

#### Great solution: key copies plus a small client-side cache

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

### 5) What happens if you have a hot key that is being written to a lot?

Hot writes are harder than hot reads. Replicas don't help at all, because every write still goes to the one primary that owns the key. A classic example is a global counter, like views on a viral video, incremented on every request.

#### Bad solution: write every update to the one key

**Approach.** Every request runs `INCR views:video:42` against the same node.

**Challenges.** That node becomes the bottleneck for the whole feature.

#### Good solution: batch writes on the client

**Approach.** Each app server adds up updates in memory and sends one combined write every few hundred milliseconds. A thousand `+1`s become one `+1000`.

**Challenges.** The value in the cache lags behind by the batch window, and if an app server crashes we lose whatever it had buffered. For a view counter that's usually fine. For anything stricter, it isn't.

#### Great solution: split the key into shards

**Approach.** Spread the writes over several keys, such as `views:video:42#1` to `views:video:42#10`. Each writer picks a random sub-key, so writes land on up to ten nodes. To read the total, fetch all ten and add them up. Combine this with client batching if you need even more.

**Challenges.** Reads get more expensive, since one logical read is now ten. This only works for values you can combine, like counters or sets. It doesn't work for a plain value where the last write should win. You also need to know which keys deserve this treatment.

*(extra)* For a "last write wins" value that's written constantly, ask whether it really needs to be in a shared cache at all, or whether each writer can own its own key.

### 6) How do we ensure our cache is performant?

The operations themselves are microseconds. What eats into our 10 ms budget is everything around them: network round trips, opening connections, and extra hops. So most of the wins are on the client side.

#### Good solution: connection pooling

**Approach.** Opening a new TCP connection for every request costs at least one extra round trip, more with TLS. Instead, each client keeps a pool of open connections to each node and reuses them.

**Challenges.** Pools need sizing. Too small and requests queue up. Too large and nodes waste memory on idle connections. With many app servers and many nodes, the total connection count can add up.

#### Great solution: pooling plus batching and smart routing

**Approach.** On top of pooling:

1. **Batch requests.** Send many commands without waiting for each reply (pipelining) or use multi-key commands like `MGET`. A page that needs 100 keys pays for one round trip instead of 100. Redis is fast enough that even firing off a request per item is survivable, but batching is far better.
2. **Route on the client.** Use the cached key-to-node map from deep dive 2, so every request goes straight to the right node with no proxy hop.
3. **Keep values small.** Large values take longer to send and block the single thread while they're copied. Compress big values, or split them up.

*(extra)* Run the cache in the same data centre (ideally the same availability zone) as the app servers. A cross-region hop alone can blow the 10 ms budget.

**Challenges.** Batching only helps when the caller has several keys to fetch at once. And it makes error handling a bit trickier, since some commands in a batch can succeed while others fail.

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

### Failover, end to end *(extra)*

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

## More Follow-up Questions *(extra)*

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

## What is Expected at Each Level?

**Mid-level (E4).** Mostly breadth. A clear API, a single-node design with a hash table, TTL handling and an LRU built from a hash map plus a doubly linked list. An understanding that we need replication and sharding, even if the details are thin. It's fine if the interviewer drives the deep dives.

**Senior (E5).** Move quickly through the single-node design, then go deep on scaling. Explain why modulo hashing breaks and how consistent hashing or hash slots fix it. Pick async replication and explain the trade-off against our consistency requirement. Spot hot keys on your own and offer at least one fix.

**Staff+ (E6+).** Go deep on several areas without being steered: failover and split brain, hot reads versus hot writes and why they need different fixes, client-side performance (pooling, pipelining, routing), and back-of-the-envelope numbers that show memory, not throughput, is the constraint. Bring real-world experience with Redis or Memcached in production.

---

## Common Mistakes

- Jumping to a cluster before having a working single-node design.
- Using plain `hash(key) % N`, so adding a node moves nearly every key.
- Only removing expired keys on read, so keys nobody reads again never leave memory.
- Building LRU with something that isn't O(1), such as sorting by last access time on every eviction.
- Choosing synchronous replication when the requirements say eventual consistency is fine and latency matters.
- Thinking more nodes or more replicas fix a write-hot key. They don't.
- Putting a proxy in front of every request without mentioning the extra hop.
- *(extra)* Treating the cache as the system of record. Async replication means acknowledged writes can be lost.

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
