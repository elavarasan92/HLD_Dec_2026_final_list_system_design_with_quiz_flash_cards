# Design Proximity Search (Nearby Places): Quick Recap

> A 5-minute refresher. Full walkthrough: [04-proximity-search-detailed.md](04-proximity-search-detailed.md). Based on [Interview With Bunny](https://www.interviewwithbunny.com/systemdesign/07) ([video](https://youtu.be/6K6ihHNkO_0)), with framing from Hello Interview's [Yelp breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/yelp) and [proximity search deep dive](https://www.hellointerview.com/learn/system-design/deep-dives/proximity-search).

## The story in 30 seconds

A user sends their location and a radius. A normal database index can't answer "what's near me", because it only sorts by one number and location has two. So we use a **spatial index** to get a small set of **candidates**, then compute the **exact distance** (Haversine) on just those and sort. For a Yelp-style product, **PostgreSQL + PostGIS** is the source of truth, **Elasticsearch** answers searches that mix location, text and filters, and **Redis** caches hot results. Changes flow from the database to Elasticsearch through **Kafka**. If the points **move** (drivers), they go in **Redis geo** instead.

## Requirements

**Functional.** Users should be able to:

1. Search for places near a location within a radius, optionally by category or name, sorted by distance.
2. View a place's details.

And business owners should be able to:

3. Add and update their places.

*Out of scope:* reviews and ratings, map view, recommendations, moving objects (covered as a follow-up).

**Non-functional.** The system should:

1. Return searches fast: under 500 ms end to end, geo lookup well under 100 ms.
2. Be highly available. Eventual consistency is fine.
3. Scale to ~100M daily users and ~10M places.
4. Return accurate distances.

*Out of scope:* GDPR, spam, monitoring, disaster recovery.

## Numbers worth remembering

- **~6k searches per second** on average, ~20k at peak. Writes are about one per second. Very read-heavy.
- **10M places at ~1 KB = ~10 GB.** Fits on one machine.
- **1 degree of latitude is about 111 km.** A degree of longitude shrinks toward the poles.
- **Earth radius 6,371 km** for Haversine, which is off by up to ~0.5%.
- **Geohash length 5 is about 4.9 km square, length 6 about 1.2 km by 0.6 km, length 7 about 150 m.**
- Rough query times: Redis geo a few ms, Elasticsearch 10–50 ms, PostGIS 50–100 ms on 10M rows.

## Entities and API

**Place**, **User**, **Owner**, **Location**.

```text
GET   /places/search?lat&lng&radius&category&query&cursor -> { places: Partial<Place>[], nextCursor }
GET   /places/:placeId                                    -> Place
POST  /places            { name, category, lat, lng, ... } -> Place
PATCH /places/:placeId   { name?, lat?, lng?, ... }        -> Place
```

Owner comes from the JWT. The server computes the geohash and caps the radius.

## High-level design, step by step

1. **Search.** Client → API Gateway → Search Service. It asks the database for places in the area, computes exact distance, sorts and returns a page.
2. **View.** A separate Place Service reads the place by ID. Separate because search traffic is much heavier.
3. **Add/update.** The Place Service validates coordinates, computes the spatial key and writes the row.

It works, but plain lat/lng columns mean scanning millions of rows per search. The deep dives fix that.

## Final design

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
    SS["Search Service<br/>- Handles nearby search<br/>- Exact distance post-filter"]
    PS["Place Service<br/>- Handles view/add/update<br/>- Computes geohash and areas"]
    CACHE[("Redis Cache<br/>- Hot search results<br/>- TTL ~10 min")]
    ES[("Elasticsearch<br/>- geo_point + text + filters")]
    PG[("PostgreSQL + PostGIS<br/>- Source of truth")]
    K[["Kafka<br/>- place change events"]]
    IDX["Indexer<br/>- Updates Elasticsearch<br/>- Invalidates cache"]
    C --> GW
    O --> GW
    GW -->|"searchNearby()"| SS
    GW -->|"getPlace()<br/>addPlace()<br/>updatePlace()"| PS
    SS -->|"check cache first"| CACHE
    SS -->|"on miss"| ES
    PS --> PG
    PG -->|"CDC"| K
    K --> IDX
    IDX --> ES
    IDX -.->|"invalidate"| CACHE
```

## Deep dives

**1. Why a normal index fails.**
- *Bad:* scan every row and compute Haversine. A full table scan per search.
- *Good:* a bounding box on indexed lat and lng. Fewer distance checks, but the database still pulls a whole latitude strip.
- *Great:* a real spatial index. Either a **spatial tree** (quadtree, R-tree, BKD) or an **encoded key** (geohash, S2, H3). The index gives candidates, and an exact distance check finishes the job.

**2. The five options.**
- **Quadtree:** split busy squares into four, in memory. Under 1 ms, adapts to density, but one server and rebuilt on restart.
- **Geohash:** lat/long becomes a base-32 string, nearby places share a prefix, so a plain B-tree works. Always query **your cell plus 8 neighbours**, then filter by distance.
- **PostGIS:** `GEOGRAPHY` column, GiST (R-tree style) index, `ST_DWithin` for the radius. Exact distances, handles shapes. The source of truth.
- **Elasticsearch:** `geo_point` plus `geo_distance`, combined with text and filters in one query. Scales out. Eventually consistent.
- **Redis geo:** `GEOADD` and `GEOSEARCH`, geohash scores in a sorted set. A few ms. Best for moving points and hot data.

**3. Location plus text plus filters.**
- *Bad:* SQL `LIKE '%pizza%'`. No index, no relevance.
- *Good:* Elasticsearch, with the service writing to both stores. They drift apart when one write fails.
- *Great:* write only to PostgreSQL, stream changes through **Kafka** to an **Indexer** that updates Elasticsearch.

**4. Moving points (drivers).**
- *Bad:* update PostGIS or Elasticsearch on every ping. Their indexes hate constant updates.
- *Great:* **Redis geo** for live positions, sync to PostgreSQL every ~60 s. Remove silent drivers with a "last seen" sorted set.

**5. Latency at 20k searches per second.**
- *Bad:* every search hits Elasticsearch.
- *Good:* cache results in Redis. Round the location to a geohash cell for the key, or it never hits.
- *Great:* three tiers: Redis hot cache, Elasticsearch search, PostGIS source of truth. Invalidate cache on change, `LIMIT 20`, read replicas per region.

**6. Search by neighbourhood name.**
- *Good:* polygon search at query time with `ST_Contains`. Slow for complex shapes.
- *Great:* work out which areas a place is in when it's written, store the area IDs, filter by keyword.

**7. Sharding.**
- *Good:* by region. Simple, but uneven (New York vs Montana).
- *Great:* by geohash prefix with consistent hashing, and scatter-gather to every shard the circle touches near borders.

## Things worth saying out loud

- "A B-tree sorts by one number. Location has two, so a normal index only gives me a strip of the planet."
- "The spatial index just gives me candidates. I always finish with an exact distance check."
- "With geohash I query my cell plus its 8 neighbours, or I miss the place across the street."
- "Spatial trees are great for shapes. Encoded keys are great for lots of points, especially moving ones."
- "The database is the source of truth. Elasticsearch is a copy fed by change events."
- "Are these points static or moving? That changes the whole design."
- *(extra)* "Round the location before using it as a cache key, otherwise every user gets their own entry."

## Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| Map view as the user drags? | Bounding-box query (`geo_bounding_box`), cheaper than a radius |
| No results nearby? | Widen the radius step by step, up to the server cap |
| Rank by more than distance? | Take the top ~100 by distance, re-rank by rating and popularity |
| S2 or H3 instead of geohash? | S2 has even cell sizes on a sphere, H3 uses hexagons with equal-distance neighbours |
| Haversine accurate enough? | Within ~0.5%. Use PostGIS `GEOGRAPHY` if you need better |
| `GEORADIUS`? | Deprecated since Redis 6.2. Use `GEOSEARCH` |

## What's expected at each level

- **Mid-level:** a working design, explain why a normal index fails, and propose one real spatial index with the exact-distance filter.
- **Senior:** compare several index options with trade-offs, handle the geohash boundary problem, separate source of truth from search index, cover caching and sharding.
- **Staff+:** drive it, ask "static or moving?" early, reason about hot spots, cross-shard searches and cache keys that actually hit.

## Red flags

A B-tree on lat/lng as the "spatial index". Haversine on every row. Querying one geohash cell. No exact-distance filter. One index for both drivers and restaurants. Dual writes to the database and Elasticsearch. Caching on raw coordinates. No radius cap.

<!-- QUIZ-START -->

---

## Quiz & Flashcards <a id="quiz-and-flashcards"></a>

> Also available as a separate file: [04-proximity-search-quiz.md](04-proximity-search-quiz.md). All topics together: [00-all-topics-quiz.md](00-all-topics-quiz.md). Click each item to reveal the answer.

### Flashcards

<details><summary><b>1.</b> What is the one core question at the heart of proximity search?</summary>

How do you index a location so that "what's near me" is fast? Almost every deep dive comes back to that.

</details>

<details><summary><b>2.</b> What are the three core functional requirements?</summary>

Users search for places near a lat/long within a radius (with optional category or name filter, sorted by distance), users view a place's details, and business owners add and update their places.

</details>

<details><summary><b>3.</b> What is the single most important clarifying question to ask up front?</summary>

Are the points static (restaurants) or moving (drivers)? The answer decides the whole index.

</details>

<details><summary><b>4.</b> What are the latency targets in the non-functional requirements?</summary>

Under 500 ms end to end, with the location lookup itself well under 100 ms.

</details>

<details><summary><b>5.</b> Roughly how many searches per second does the system handle?</summary>

About 6,000 per second on average and around 20,000 per second at peak (100M daily users times about 5 searches each).

</details>

<details><summary><b>6.</b> How big is the place dataset, and why does that matter?</summary>

10M places at about 1 KB each is only about 10 GB, so it fits in memory on one machine. The problem is read throughput, not storage.

</details>

<details><summary><b>7.</b> Why can't a normal B-tree index on lat and lng answer "what's near me"?</summary>

A B-tree sorts by one value at a time, but location has two. Even a composite (lat, lng) index sorts by lat first, so you get a whole latitude strip around the planet.

</details>

<details><summary><b>8.</b> What does the Haversine formula do, and how accurate is it?</summary>

It gives the straight-line distance between two points on a sphere using an Earth radius of about 6,371 km. It is off by up to about 0.5%, which is fine for "1.2 km away".

</details>

<details><summary><b>9.</b> What is the "fetch roughly, then filter exactly" pattern?</summary>

The spatial index returns a small set of candidates, then you compute the exact distance on just those and drop anything outside the radius. Every index option uses this pattern.

</details>

<details><summary><b>10.</b> What are the two families of real spatial indexes?</summary>

Spatial trees (quadtree, R-tree, BKD tree), which split the map into regions in a tree, and encoded keys (geohash, S2, H3), which turn lat/long into one value so a normal B-tree can find nearby places.

</details>

<details><summary><b>11.</b> How does a quadtree decide when to split a square?</summary>

When a square holds more than a limit of places (say 100), it splits into four smaller squares. It keeps splitting until every square is under the limit, so dense cities get deep trees and empty areas stay as one big square.

</details>

<details><summary><b>12.</b> How is a geohash built?</summary>

Interleave the bits of latitude and longitude and write the result in base 32. Each extra character zooms into a smaller cell, and nearby places usually share a prefix.

</details>

<details><summary><b>13.</b> What is the geohash boundary problem and how do you fix it?</summary>

Two places 50 m apart can sit on either side of a cell edge and have different prefixes. Fix it by querying your cell plus its 8 neighbours (9 cells), then filtering by exact distance.

</details>

<details><summary><b>14.</b> What index does PostGIS use, and which function does the radius search?</summary>

A GiST index, which behaves like an R-tree. `ST_DWithin` uses the index to find candidates and checks exact distance, taking roughly 50 to 100 ms over 10M rows.

</details>

<details><summary><b>15.</b> What is the big advantage of Elasticsearch for this product?</summary>

Location, text and filters go into one query (for example `geo_distance` plus a text match plus a rating range). It also shards across nodes, answering in roughly 10 to 50 ms.

</details>

<details><summary><b>16.</b> How does Redis store geo points under the hood?</summary>

It turns lat/long into a 52-bit geohash number and stores it as the score in a sorted set. `GEOADD` stores or overwrites a point and `GEOSEARCH` finds points within a radius.

</details>

<details><summary><b>17.</b> In the final Yelp-style design, what role does each of PostGIS, Elasticsearch and Redis play?</summary>

PostgreSQL + PostGIS is the source of truth, Elasticsearch is the search layer, and Redis is the hot cache of results and popular places.

</details>

<details><summary><b>18.</b> Why must the server cap the search radius?</summary>

Without a cap (say 50 km), one request asking for everything within 20,000 km would scan the planet. Large radii also fan out to many shards.

</details>

<details><summary><b>19.</b> How do you handle a search that finds no results within 5 km?</summary>

Widen the radius step by step (5, 10, 25 km) up to the server cap, or switch to "nearest 20 wherever they are".

</details>

<details><summary><b>20.</b> What extra does a senior (E5) candidate show compared to mid-level?</summary>

They compare two or three index options with trade-offs, handle the geohash boundary problem without being asked, separate the source of truth from the search index and explain syncing, and cover caching and sharding.

</details>

### Quiz

**1. Who should set the `owner_id` and `geohash` on a `POST /places` request?**

- A) The client sends both in the request body
- B) The server: owner from the session or JWT, geohash computed from lat/lng
- C) The client sends the geohash, the server sets the owner
- D) The database sets both with default values

<details><summary>Answer</summary>

**B.** The doc says don't trust the client: the owner comes from the session or JWT and the geohash is computed by the server. Letting the client send the geohash (C) would let bad data into the index.

</details>

**2. You add a bounding box query on indexed `lat` and `lng` columns. Why is this only a "good" and not a "great" solution?**

- A) Bounding boxes are always less accurate than Haversine
- B) It needs a PostgreSQL extension to work
- C) It cannot be combined with a distance check
- D) The database still uses one index at a time, so it pulls a whole latitude strip and then filters

<details><summary>Answer</summary>

**D.** It cuts the Haversine work, but the database grabs every place at that latitude and then filters by longitude. A (the box itself being the issue) is wrong; you still run an exact distance check on the results.

</details>

**3. For a 5 km search radius, about how wide is the latitude band of the bounding box on each side?**

- A) About 0.045 degrees
- B) About 0.45 degrees
- C) About 4.5 degrees
- D) About 0.0045 degrees

<details><summary>Answer</summary>

**A.** One degree of latitude is about 111 km, so 5 km is about 0.045 degrees. B would be roughly 50 km, ten times too wide.

</details>

**4. The interviewer asks: "Your geohash query on cell `9q8yy` missed a café 50 metres away. Why, and what do you do?"**

- A) Use a longer geohash so the cell is smaller
- B) Switch to a composite B-tree index on (lat, lng)
- C) The café is across a cell edge; query your cell plus its 8 neighbours, then filter by exact distance
- D) Increase the cache TTL so the café is found later

<details><summary>Answer</summary>

**C.** This is the boundary problem: close places can have different prefixes. A longer geohash (A) makes cells smaller and makes the edge problem worse, not better.

</details>

**5. Which statement about the quadtree option is correct?**

- A) It is stored on disk and is the best choice for the source of truth
- B) It adapts to density and is a reasonable in-memory option for 10M places with a few replicas
- C) It is ideal for drivers because moving a point is free
- D) It handles full-text search natively

<details><summary>Answer</summary>

**B.** It splits dense areas into deep trees and 10M places (about 10 GB) fit in memory. C is wrong because moving a point means removing and re-inserting it, which is fine for restaurants but not drivers.

</details>

**6. The Place Service writes to PostgreSQL and then directly to Elasticsearch. What is the main risk?**

- A) If one write succeeds and the other fails, the two stores drift apart and nothing notices
- B) Elasticsearch cannot store geo points
- C) PostgreSQL becomes eventually consistent
- D) Searches become strongly consistent and slower

<details><summary>Answer</summary>

**A.** Dual writes are fragile. The great solution writes only to PostgreSQL and streams changes through Kafka (CDC) to an Indexer. B is false: Elasticsearch has a `geo_point` field.

</details>

**7. A user searches "pizza near me, rated 4+". Why is adding `name LIKE '%pizza%'` to the PostGIS query a bad solution?**

- A) PostGIS does not support the `AND` keyword
- B) It forces Elasticsearch to reindex
- C) It breaks the GiST index on location
- D) A leading `%` cannot use an index, and there is no relevance ranking or "pizzeria" matching

<details><summary>Answer</summary>

**D.** `LIKE '%...'` scans every candidate and has no typo tolerance or ranking. C is wrong; the location index still works, the text part is what's weak.

</details>

**8. The interviewer says: "Now the points are drivers sending a position every 5 seconds." What do you change?**

- A) Update the PostGIS row on every ping
- B) Reindex the driver in Elasticsearch on every ping
- C) Store live positions in Redis geo with `GEOADD`, find drivers with `GEOSEARCH`, and batch-sync to PostgreSQL about every 60 seconds
- D) Put drivers in the same Elasticsearch index as restaurants

<details><summary>Answer</summary>

**C.** Redis `GEOADD` simply overwrites the old position and runs in memory. A and B are the bad solution because R-tree and BKD indexes are expensive to update constantly.

</details>

**9. How do you remove drivers who went offline without telling the system?**

- A) Keep a second sorted set of "last seen" times and run a job that removes anyone silent for more than about 30 seconds
- B) Put a TTL on the geo key so each driver expires on their own
- C) Delete the whole Redis geo set every minute
- D) Wait for PostgreSQL to sync and delete them there

<details><summary>Answer</summary>

**A.** This is the usual fix. B is the trap: a TTL on a Redis key expires the whole set, not one member.

</details>

**10. You cache search results in Redis keyed by the user's raw coordinates, but the hit rate is near zero. Why, and what is the fix?**

- A) The TTL is too long; lower it to 1 second
- B) Users 10 m apart send different coordinates; round the location to a grid cell (like a 6-character geohash) for the key, then post-filter by exact distance
- C) Redis cannot cache lists; switch to Memcached
- D) Cache in Elasticsearch instead of Redis

<details><summary>Answer</summary>

**B.** Rounding lets everyone in the same block share an entry. Lowering the TTL (A) would make the hit rate even worse.

</details>

**11. In the tiered design, what happens on a search cache miss?**

- A) The Search Service queries PostgreSQL directly with `LIKE`
- B) The request fails and the client retries
- C) The Search Service queries Elasticsearch, caches the result with a short TTL, then filters by exact distance and returns
- D) The Indexer rebuilds the whole cache

<details><summary>Answer</summary>

**C.** Redis is tried first, then Elasticsearch on a miss, and the result is cached. A is wrong because PostgreSQL only handles writes and rare queries the other tiers can't answer.

</details>

**12. Users search "pizza in Brooklyn". What is the great solution?**

- A) Run `ST_Contains` against the Brooklyn polygon on every query
- B) Convert Brooklyn to a 5 km radius circle
- C) Scan all places and check each address string for "Brooklyn"
- D) Work out which areas a place is in when it is written, store those area IDs, and filter by keyword at search time

<details><summary>Answer</summary>

**D.** Boundaries rarely change, so precomputing on write makes search a simple keyword filter. A is the "good" option; point-in-polygon checks on complex shapes are expensive per query.

</details>

**13. Since 10M places fit on one machine, why shard at all?**

- A) Because storage on one machine is too small
- B) For read throughput, keeping data near users, and future growth
- C) Because PostGIS requires at least three shards
- D) To avoid needing a cache

<details><summary>Answer</summary>

**B.** The doc says storage isn't the reason. A is the common mistake: reaching for sharding before noticing the data fits on one machine.

</details>

**14. Why is sharding by geohash prefix with consistent hashing "great" compared to sharding by region?**

- A) Busy areas can be split across more shards and rebalancing is easier, while border searches use scatter-gather
- B) It removes the need to merge results
- C) Every search always hits exactly one shard
- D) It makes large-radius searches faster than small ones

<details><summary>Answer</summary>

**A.** Region sharding is uneven (New York vs Montana). C is wrong because searches near cell edges fan out to several shards and results are merged by distance.

</details>

**15. Which pairing of index to data type matches the doc's interview soundbite?**

- A) Encoded keys for shapes, spatial trees for moving points
- B) Elasticsearch for drivers, Redis for text search
- C) Spatial trees for shapes like delivery zones, encoded keys like geohash for lots of points, especially moving ones
- D) Quadtree for everything, since it is the fastest

<details><summary>Answer</summary>

**C.** That is the suggested line, plus "always finish with an exact distance check". A reverses the pairing.

</details>

<!-- QUIZ-END -->
