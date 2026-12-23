# Design a URL Shortener (Bitly): Quick Recap

> A 5-minute refresher. Full walkthrough: [20-url-shortener-detailed.md](20-url-shortener-detailed.md). Based on [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/bitly) ([video](https://youtu.be/iUU4O1sWtJA)).

## The story in 30 seconds

A user sends a long URL. The **Write Service** grabs the next number from a shared **Redis counter**, turns it into a short **base62** code (or uses their custom alias), and saves the mapping in the **database** with the short code as the primary key. When someone clicks the short link, the **Read Service** checks the **cache** first, then the database, and answers with a **302 redirect**. Reads outnumber writes about **1,000 to 1**, so we split reads from writes and lean hard on caching.

## Requirements

**Functional.** Users should be able to:

1. Submit a long URL and get a short one back, optionally with a custom alias and an expiration date.
2. Visit the short URL and be redirected to the original.

*Out of scope:* accounts and auth, click analytics.

**Non-functional.** The system should:

1. Guarantee unique short codes.
2. Redirect fast: under ~100 ms.
3. Be highly available (99.99%), preferring availability over consistency.
4. Scale to 1B URLs and 100M DAU.

*Out of scope:* real-time analytics consistency, spam and malicious URL filtering.

## Numbers worth remembering

- **100M DAU times 5 clicks = ~6k redirects per second**, and plan for **~600k per second** at peak.
- **~100k new URLs a day = ~1 write per second.** Writes are easy.
- **1B rows times ~500 bytes = ~500 GB.** Fits on one database.
- **1B in base62 is 6 characters** (`15ftgG`). Six characters last to ~56B URLs, seven to ~3.5T.
- Memory ~100 ns, SSD ~0.1 ms, HDD ~10 ms.

## Entities and API

**Original URL**, **Short URL**, **User**.

```text
POST /urls          { long_url, custom_alias?, expiration_date? }  -> { short_url }
GET  /{short_code}                                                 -> 302 redirect to long URL
```

Use **302**, not 301. Browsers cache a 301, so later clicks skip us and we lose control over edits, expiry and click counts.

## High-level design, step by step

1. **Shorten.** Client → Primary Server. Validate the URL, use the custom alias if it's free or generate a code, save `short code, original url, creationTime, expirationTime, createdBy`, return the short URL.
2. **Redirect.** `GET /abc123` → Primary Server looks up the code. Expired means **410 Gone**. Otherwise **302** with a `Location` header.

## Final design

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
    DB[("Database<br/>Urls")]
    C --> GW
    GW --> RS
    GW --> WS
    WS -->|"get latest count"| GC
    WS --> DB
    RS --> CACHE
    RS --> DB
```

## Deep dives: bad, good, great

**1. Unique short codes.**
- *Bad:* first N characters of the long URL. Every URL with the same prefix collides.
- *Good:* **hash** (SHA-256), base62-encode, keep 8 characters. Collisions still grow with the data, so add a UNIQUE constraint and retry with a salt (3 to 5 tries). Salt it (HMAC) if you don't want codes to be guessable.
- *Great:* **counter + base62**. Redis `INCR` is atomic and single-threaded, so every value is unique. No collision checks. Downsides: needs one shared counter, and codes are predictable (scramble with a secret XOR if that matters).

**2. Fast redirects.**
- *Good:* make the short code the **primary key** (B-tree index, O(log n), uniqueness for free). Still disk, and ~600k reads per second is too much for one database.
- *Great:* **in-memory cache** (Redis or Memcached), cache-aside: check cache, then DB, then fill cache. LRU eviction. TTL no longer than the link's expiry.
- *Great:* **CDN and edge** (Cloudflare Workers, Lambda@Edge) so popular links redirect near the user. Costs money and makes invalidation and debugging harder.

**3. Scaling to 1B URLs and 100M DAU.**
- ~500 GB and ~1 write per second: any database works. Pick Postgres if unsure. Add **replication** and **backups** for availability.
- **Split into Read Service and Write Service** and scale each horizontally behind an API Gateway.
- Many Write Services share **one Redis counter**. Use **counter batching** (`INCRBY 1000`) to cut calls. **Sentinel or Cluster** for failover.
- **Multi-region:** give each region its own counter range. Losing a few numbers on failover is fine, because we need unique, not gap-free. The DB's UNIQUE constraint is the safety net.

## Things worth saying out loud

- "This is about 1,000 reads per write, so the design is really about reads."
- "302, not 301, so we keep control and every click comes through us."
- "A counter can't collide. A hash can. I'll take the counter and deal with coordination in Redis."
- "Six base62 characters is enough for a billion URLs."
- "Short code is the primary key, so it's indexed and unique for free."
- "The whole dataset is about 500 GB. We don't need to shard yet."
- "Hand out counter values in batches of 1,000 and give each region its own range."

## Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| Click analytics? | Fire an event to a queue from the Read Service, aggregate offline. Needs 302 |
| Stop link guessing? | Scramble the counter before encoding, rate-limit at the gateway |
| Custom alias clashes with a generated code? | Prefix generated codes with a character aliases can't use, or separate namespaces |
| Expired links? | Check expiry on every read (410), cache TTL no longer than expiry, optional cleanup job |
| Why not a UUID? | ~22 characters. Not short |
| Redis counter fails over? | A few numbers may be skipped. Fine, uniqueness still holds |

## What's expected at each level

- **Mid-level:** a working shorten-and-redirect design, one sensible uniqueness method, why 302, basic indexing, and a cache with a nudge.
- **Senior:** drive it. Hash versus counter trade-offs, detailed caching including expiry, a justified database choice, read/write split with a shared Redis counter.
- **Staff+:** multi-region counter ranges, Redis failover, guessable-code security, alias collisions, expiry cleanup and how the system evolves.

## Red flags

Using a URL prefix or a plain random number as the code. Hashing with no collision handling. A counter kept in each server's memory. 301 without a reason. No index or cache on a 1,000-to-1 read-heavy system. Forgetting expiry on the read path.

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
