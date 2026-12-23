# Design a URL Shortener (Bitly)

> Based on the [Hello Interview Bitly breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/bitly) and the [video walkthrough](https://youtu.be/iUU4O1sWtJA). Short version: [20-url-shortener-recap.md](20-url-shortener-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Easy

---

## Understanding the Problem

**What is Bitly?** Bitly takes a long, ugly URL and gives you back a short one, like `short.ly/abc123`. Anyone who clicks the short link lands on the original page. The real product also shows click analytics.

This is the classic "first" system design question. It's small enough that we can slow down and explain the basics (hashing, indexes, caching, counters) that bigger problems take for granted.

### Functional Requirements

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

### Non-Functional Requirements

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

### Back-of-the-envelope numbers

The source works these out during the deep dives. They're collected here so you have them in one place.

- **Reads.** 100M DAU times about 5 redirects each is 500M redirects a day, or **~6k per second** on average. Traffic isn't flat, so plan for peaks around 100x that: **~600k reads per second**.
- **Writes.** Maybe **100k new URLs a day**. That's roughly **1 write per second**. Tiny.
- **Storage.** A row is about 200 bytes (short code, long URL, timestamps, alias). Round up to 500 bytes for extra metadata. 1B rows times 500 bytes is **~500 GB**. That fits comfortably on one modern database server.
- **Code length.** 1B in base62 is only 6 characters. Six characters cover about 56 billion codes, and seven cover about 3.5 trillion.

So reads are the hard part, writes are easy, and data size is not a problem.

---

## The Set Up

### Planning the Approach

Same plan as any product question. Build the design one functional requirement at a time, then use the non-functional requirements to choose the deep dives. Get something working before you optimise it.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10 min |

### Core Entities

A short list is enough at this stage. We'll fill in columns during the high-level design. Tell the interviewer that's your plan.

1. **Original URL**: the long URL the user wants to shorten.
2. **Short URL**: the short link we hand back and the user shares.
3. **User**: whoever created the short URL.

### API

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

## High-Level Design

We'll build this up one requirement at a time.

### 1) Users can submit a long URL and get a short one back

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

### 2) Users can visit the short URL and land on the original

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

## Potential Deep Dives

We now have a basic system that works. Let's look back at the non-functional requirements and fix what's still weak: uniqueness, latency and scale.

### 1) How do we make sure short URLs are unique?

We skipped over code generation earlier. Now it's the main event. We want three things:

1. Codes must be **unique**.
2. Codes should be **as short as possible**. It's a URL shortener, after all.
3. Codes should be **cheap to generate**.

#### Bad solution: use a prefix of the long URL

**Approach.** Take the first N characters of the long URL and use them as the code. With N = 8, `www.linkedin.com/in/someone` becomes `short.ly/www.link`.

**Challenges.** This fails uniqueness right away. Every URL that starts with the same 8 characters maps to the same short code. When someone visits `short.ly/www.link`, we have no idea which LinkedIn profile they meant.

#### Good solution: random number or hash function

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

#### Great solution: a unique counter with base62 encoding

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

### 2) How do we make redirects fast?

With a billion rows, the naive lookup compares the short code against every row. That's a **full table scan**, and it's far too slow.

#### Good solution: add an index

**Approach.** An index is like the table of contents in a book. The database keeps a separate, sorted list of short codes, each pointing to its row. So it can jump straight to the right one instead of reading everything.

1. **B-tree index.** Most relational databases use these by default. An index on the short code column gives O(log n) lookups, which stays fast even with billions of rows.
2. **Primary key.** Even better, make the short code the primary key. That gives us the index automatically and also enforces uniqueness, which we wanted anyway.

**Challenges.** Lookups are now fast, but every redirect still goes to disk. SSDs are quick (about 100k IOPS, meaning input/output operations per second), so speed per query isn't really the issue. Volume is.

Remember the numbers: about 6k redirects per second on average, and ~600k per second at peak. A single database instance will struggle with that, and heavy read load would also slow down writes.

#### Great solution: an in-memory cache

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

#### Great solution: CDN and edge computing

**Approach.** Serve the short domain through a **CDN** (content delivery network), which has servers called points of presence (PoPs) all over the world. The CDN caches short-code-to-URL mappings close to users. We can go one step further and run the redirect logic itself at the edge, with something like **Cloudflare Workers** or **AWS Lambda@Edge**.

For popular links, the redirect happens near the user and never reaches our servers. That cuts latency a lot.

**Challenges.**

- Keeping every edge node's cache correct, especially when a link expires or is deleted, is hard.
- Edge functions take extra setup and have limits on run time, memory and available libraries.
- CDNs and edge compute can get expensive at high traffic.
- Debugging and monitoring is harder when the logic runs in hundreds of places.

This is a trade of cost and complexity for speed. Whether it's worth it depends on how price-sensitive the company is and how much the extra milliseconds matter.

*(extra)* Edge caching only really works with redirects the edge is allowed to cache. With a pure 302 and no cache headers, you'd set a short cache lifetime at the CDN yourself. It's the same control-versus-speed trade-off as 301 versus 302.

### 3) How do we scale to 1B URLs and 100M DAU?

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

## Final Design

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

### The whole flow, end to end *(extra)*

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

## More Follow-up Questions *(extra)*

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

## What is Expected at Each Level?

**Mid-level (E4).** A working high-level design that shortens and redirects. You should see that codes must be unique and propose at least one sensible method (hash or counter). You should understand why a 302 is used, even if you didn't remember the exact code, and know basic indexing. With a nudge, you should suggest a cache because the system is read-heavy.

**Senior (E5).** Drive the conversation and spot the main problems yourself: unique codes at scale, fast redirects and horizontal scaling. Explain the trade-off between hashing (collisions and retries) and counters (coordination) without being asked. Discuss caching in detail, including what happens to cached entries when links expire. Choose and justify a database. When scaling, split reads from writes because of the lopsided traffic, and explain how many Write Service instances share one counter through Redis.

**Staff+ (E6+).** Look past the textbook answer and talk like someone who runs this in production. Notice the read-heavy shape from the start and design around it. Bring up multi-region deployment, per-region counter ranges and what happens when Redis fails over, without being prompted. Know the security risk of guessable codes and how to fix it. Show product thinking: custom alias collisions, how expired links get cleaned up, and how the design would change as requirements grow.

---

## Common Mistakes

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

<!-- QUIZ-START -->

---

## Quiz & Flashcards <a id="quiz-and-flashcards"></a>

> Also available as a separate file: [20-url-shortener-quiz.md](20-url-shortener-quiz.md). All topics together: [00-all-topics-quiz.md](00-all-topics-quiz.md). Click each item to reveal the answer.

### Flashcards

<details><summary><b>1.</b> What are the two core functional requirements of a URL shortener?</summary>

Users can submit a long URL and get a short one back (optionally with a custom alias and an expiration date). Users can visit the short URL and get redirected to the original.

</details>

<details><summary><b>2.</b> Which features are kept out of scope, and why?</summary>

User auth and account management, and click analytics. They add complexity without being part of the core job of shortening and redirecting.

</details>

<details><summary><b>3.</b> What are the four core non-functional requirements?</summary>

Unique short codes, redirects under about 100 ms, high availability (around 99.99%, availability over consistency), and scale to 1B short URLs and 100M daily active users.

</details>

<details><summary><b>4.</b> What is the most important shape of the traffic, and what does it drive?</summary>

It is heavily read-skewed, about 1,000 clicks for every new link. That drives caching, the database choice and splitting reads from writes.

</details>

<details><summary><b>5.</b> How many redirects per second should you plan for on average and at peak?</summary>

About 6k per second on average (100M DAU times 5 clicks a day), and about 600k per second at peak (around 100x).

</details>

<details><summary><b>6.</b> How big is the dataset at 1B URLs?</summary>

About 500 GB (1B rows at roughly 500 bytes each). That fits on one modern database server.

</details>

<details><summary><b>7.</b> What are the two API endpoints?</summary>

`POST /urls` with `long_url`, optional `custom_alias` and optional `expiration_date`, returning `{ short_url }`. And `GET /{short_code}`, which answers with a 302 redirect to the long URL.

</details>

<details><summary><b>8.</b> Why use a 302 redirect instead of a 301?</summary>

Browsers cache a 301 and may skip our server on later clicks. A 302 keeps us in control so edits, expiry and deletes take effect immediately, and every click comes through us for future analytics.

</details>

<details><summary><b>9.</b> What does the redirect service return for an expired link?</summary>

410 Gone. It compares the current time with the stored expiration time before redirecting.

</details>

<details><summary><b>10.</b> Why is "first N characters of the long URL" a bad short code?</summary>

It breaks uniqueness. Every URL that starts with the same N characters maps to the same code, so we cannot tell which one the user meant.

</details>

<details><summary><b>11.</b> Why use base62 instead of base64 for short codes?</summary>

Base62 uses only `a-z`, `A-Z` and `0-9`. Base64 adds `/`, which is a path separator, and `+`, which can turn into a space in query strings.

</details>

<details><summary><b>12.</b> How do you handle collisions when generating codes with a hash?</summary>

Put a UNIQUE constraint on the short code column. If the insert fails, add a random salt and retry, capped at 3 to 5 tries, then fall back or return an error.

</details>

<details><summary><b>13.</b> Why is Redis a good home for the global counter?</summary>

It runs commands one at a time on a single thread, and `INCR` adds one and returns the new value atomically. Two requests at the same moment always get different numbers.

</details>

<details><summary><b>14.</b> How long will 6 base62 characters last?</summary>

About 56 billion codes. One billion in base62 is just `15ftgG`, and 7 characters cover about 3.5 trillion.

</details>

<details><summary><b>15.</b> What is the downside of sequential counter codes, and how do you fix it?</summary>

They are predictable, so an attacker can walk through every link. Scramble the number with a reversible step like XOR with a secret key before encoding, and rate-limit at the gateway.

</details>

<details><summary><b>16.</b> Why make the short code the primary key?</summary>

It gives a B-tree index for O(log n) lookups automatically and also enforces uniqueness, which we wanted anyway.

</details>

<details><summary><b>17.</b> What is the cache-aside pattern for redirects?</summary>

Check the cache first. On a hit, redirect right away. On a miss, read from the database, put the result in the cache, then redirect.

</details>

<details><summary><b>18.</b> What is counter batching?</summary>

Each Write Service instance asks Redis for a block of values (for example `INCRBY url_counter 1000`) and hands them out locally. Uniqueness still holds and Redis sees a thousand times fewer calls.

</details>

<details><summary><b>19.</b> How do you run counters across multiple regions?</summary>

Give each region its own non-overlapping range of numbers, each served by a local Redis. No cross-region coordination is needed for writes.

</details>

<details><summary><b>20.</b> Why not just use a UUID as the short code?</summary>

A UUID is 128 bits, about 22 base62 characters. That defeats the point of a short link.

</details>

### Quiz

**1. Roughly how many writes per second does the system need to handle?**

- A) About 600k
- B) About 1
- C) About 6k
- D) About 100k

<details><summary>Answer</summary>

**B.** About 100k new URLs a day is roughly 1 write per second. 6k and 600k are the average and peak read numbers, not writes.

</details>

**2. You use a hash function like SHA-256 to make codes. What is the main remaining problem?**

- A) Hashes are too slow to compute
- B) Hashes always produce the same code for different URLs
- C) Hashes cannot be base62-encoded
- D) Collisions still happen and get more likely as the table fills up

<details><summary>Answer</summary>

**D.** With n codes taken out of |S| possible, the next code collides with probability n / |S|, so you need a UNIQUE constraint and retries. Hashes are cheap to compute, so speed is not the issue.

</details>

**3. Why does the "great" counter approach not need collision checks?**

- A) Every counter value is used only once, so every encoded code is unique
- B) Redis checks the database for duplicates on every call
- C) The codes are long enough that collisions are statistically impossible
- D) The counter is reset each day

<details><summary>Answer</summary>

**A.** A counter never reuses a number, so base62 of it is always new. It is not about length or probability like hashing; uniqueness is guaranteed by construction.

</details>

**4. You run 20 Write Service instances, each with its own in-memory counter starting at 1. What goes wrong?**

- A) Writes become too slow
- B) Codes become too long
- C) Two instances hand out the same number, so codes clash
- D) Nothing, since the database will sort it out

<details><summary>Answer</summary>

**C.** Separate counters overlap, which is a listed common mistake. The fix is one shared counter in Redis; relying on the database alone just turns every clash into a failed insert.

</details>

**5. Why is adding an index on the short code only a "good" solution, not "great", for fast redirects?**

- A) B-tree lookups are O(n)
- B) Every redirect still hits disk, and ~600k reads per second is too much for one database
- C) Indexes cannot be built on text columns
- D) Indexes break the UNIQUE constraint

<details><summary>Answer</summary>

**B.** Lookups become O(log n) and fast per query, but the problem is volume. B-tree lookups are O(log n), not O(n), so A is wrong.

</details>

**6. The interviewer asks: "A link expires tomorrow. How should its cache entry be set?"**

- A) Give the cache entry a TTL no longer than the link's expiry
- B) Never cache links that have an expiry date
- C) Cache it forever and rely on LRU eviction
- D) Cache it for 30 days to maximise hit rate

<details><summary>Answer</summary>

**A.** The cache entry must expire no later than the link, so we never redirect to a dead link. Relying on LRU alone could keep serving an expired link.

</details>

**7. Roughly how much faster is a memory read than an SSD read?**

- A) About 10 times
- B) About 100,000 times
- C) About the same
- D) About 1,000 times

<details><summary>Answer</summary>

**D.** Memory is ~100 ns and SSD is ~0.1 ms, so about 1,000x. 100,000x is the gap between memory and a spinning HDD.

</details>

**8. Which database should you pick, according to the design?**

- A) Only a distributed NoSQL store can handle 1B rows
- B) A sharded cluster from day one
- C) Almost any (Postgres, MySQL, DynamoDB); pick what you know, Postgres if unsure
- D) An in-memory database only

<details><summary>Answer</summary>

**C.** Reads go to the cache, writes are ~1 per second and data is ~500 GB, so the choice barely matters. Sharding early is called out as wasted effort.

</details>

**9. Why split the Primary Server into a Read Service and a Write Service?**

- A) Reads vastly outnumber writes, so each can be scaled horizontally on its own
- B) Writes need a different programming language
- C) The API Gateway requires exactly two services
- D) It removes the need for a cache

<details><summary>Answer</summary>

**A.** The lopsided traffic means you want many more read instances than write instances. The split does not replace the cache; the Read Service still uses it.

</details>

**10. Redis fails over before the latest counter value was copied, and some numbers get skipped. What do you do?**

- A) Stop all writes until the gap is filled
- B) Nothing; we need unique codes, not a gap-free sequence
- C) Scan the database to reuse the missing numbers
- D) Switch to hashing permanently

<details><summary>Answer</summary>

**B.** Gaps are harmless, and the database UNIQUE constraint is the last line of defence. Reusing numbers (C) adds work and risk for no benefit.

</details>

**11. What is the main trade-off of serving redirects from a CDN or edge functions?**

- A) It makes redirects slower for popular links
- B) It removes the need for a database
- C) It forces you to use 301 redirects
- D) Lower latency in exchange for more cost, harder invalidation and harder debugging

<details><summary>Answer</summary>

**D.** Popular links redirect near the user, but keeping edges correct, paying for traffic and debugging hundreds of locations is harder. It does not force 301; you can set a short cache lifetime at the CDN.

</details>

**12. A custom alias could clash with a code generated later. What is a clean fix?**

- A) Ban custom aliases entirely
- B) Make generated codes longer than 20 characters
- C) Give generated codes a prefix character aliases cannot use, or use separate namespaces
- D) Let the latest write overwrite the earlier one

<details><summary>Answer</summary>

**C.** Keeping the two apart guarantees they never overlap. Overwriting (D) would silently break an existing link.

</details>

**13. The interviewer asks you to add click analytics. What is the best approach?**

- A) Write a counter row to the database before every redirect
- B) Have the Read Service push a small event to a queue like Kafka and aggregate it separately
- C) Switch to 301 so the browser tracks clicks
- D) Count clicks in the cache only

<details><summary>Answer</summary>

**B.** Firing an event keeps the redirect fast while a consumer builds counts. A 301 is the opposite of what you want, because browsers skip our server and we never see the click.

</details>

**14. Which behaviour best signals a Staff+ (E6+) candidate rather than Senior?**

- A) Raising multi-region counter ranges, Redis failover and guessable-code security without being prompted
- B) Proposing one sensible uniqueness method
- C) Suggesting a cache after a nudge
- D) Knowing that 302 is used for redirects

<details><summary>Answer</summary>

**A.** Staff+ looks past the textbook answer to production concerns unprompted. B, C and D are mid-level expectations.

</details>

**15. With a hash approach, why might you mix a secret salt into the hash (an HMAC)?**

- A) To make the hash compute faster
- B) To make codes shorter
- C) To allow several codes per URL and stop codes from being guessable
- D) To remove the need for a UNIQUE constraint

<details><summary>Answer</summary>

**C.** A plain hash is deterministic, so the same URL always gives the same code and anyone can compute it. Salting does not remove collisions, so you still need the UNIQUE constraint and retries.

</details>

<!-- QUIZ-END -->
