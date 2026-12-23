# Design Proximity Search (Nearby Places, Yelp-style): Quiz & Flashcards

> Test yourself on [04-proximity-search-detailed.md](04-proximity-search-detailed.md). Click each item to reveal the answer.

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
