# Design Proximity Search (Nearby Places, Yelp-style)

> Based on the [Interview With Bunny proximity search lesson](https://www.interviewwithbunny.com/systemdesign/07) and its [video walkthrough](https://youtu.be/6K6ihHNkO_0). Diagram style and some framing borrowed from the [Hello Interview Yelp breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/yelp) and the [Hello Interview proximity search deep dive](https://www.hellointerview.com/learn/system-design/deep-dives/proximity-search). Short version: [04-proximity-search-recap.md](04-proximity-search-recap.md).
>
> Sections marked *(extra)* go beyond the original sources. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Medium

---

## Understanding the Problem

**What is proximity search?** Given where a user is standing (a latitude and longitude) and a radius, return the things that are close by, sorted by distance. "Restaurants within 5 km of me" on Yelp, "drivers near my pickup" on Uber, "hotels near this address" on Airbnb, and "coffee nearby" on Google Maps are all the same question.

The heart of this problem isn't the services or the API. It's one question: **how do you index a location so that "what's near me" is fast?** Almost every deep dive comes back to that.

### Functional Requirements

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

### Non-Functional Requirements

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

### Back-of-the-envelope numbers *(extra)*

- **100M daily users** doing about 5 searches each is **500M searches a day**, roughly **6,000 per second** on average and maybe **20,000 per second** at peak.
- **10M places** at about 1 KB each (name, category, address, coordinates) is only **~10 GB**. The whole dataset fits in memory on one machine.
- Writes are tiny. Even if 1% of places change each day, that's **100k updates a day**, about one per second.

So the data is small and the read load is high. The problem isn't storage. It's answering "what's near me" thousands of times a second without scanning millions of rows each time.

---

## The Set Up

### Planning the Approach

Build the design one functional requirement at a time. Get a basic version working, then use the non-functional requirements (latency, scale, accuracy) to pick the deep dives. For this question, most of the interesting time is spent in the deep dives on spatial indexing.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10 min |
| Deep dives | ~15â€“20 min |

### Core Entities

1. **Place**: a business or point of interest. Name, category, address, latitude and longitude, and some metadata like opening hours and price range.
2. **User**: someone searching. We only need them for authentication and rate limiting.
3. **Owner**: a user allowed to create and edit a specific place.
4. **Location**: a latitude/longitude pair. Not its own table, but it's worth calling out, because how we store it is the whole problem.

#### Data model *(extra)*

```text
places  (id, owner_id, name, category, address,
         lat, lng,
         geohash,                 -- derived from lat/lng on write, see Deep Dive 2
         price_range, rating, is_open, updated_at)
owners  (id, user_id, place_id)
```

Notice that `geohash` is computed by the server from `lat` and `lng`. The client never sends it.

### API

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

## High-Level Design

We'll build it one requirement at a time.

### 1) Users can search for places near a location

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

### 2) Users can view a place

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

### 3) Business owners can add and update places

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

## Potential Deep Dives

### 1) Why can't a normal database index find nearby places?

This is the question to answer before anything else, because it explains why the rest of the design exists.

A normal database index is a **B-tree**: it keeps values sorted, so "everyone aged 20 to 25" is one jump to 20 and a short read forward. Location has **two** numbers, and a B-tree only sorts by one at a time. Index latitude and you get a horizontal strip around the whole planet. Index longitude and you get a vertical strip. A composite index on (lat, lng) still sorts by lat first, so you're back to the strip. The database ends up checking millions of rows and computing the distance for each.

#### Bad solution: scan everything and compute the distance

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

#### Good solution: bounding box on indexed lat and lng

**Approach.** Draw a square around the circle and only compute Haversine for rows inside the square. One degree of latitude is about 111 km, so for a 5 km radius the box is about 0.045 degrees on each side.

```sql
SELECT * FROM places
WHERE lat BETWEEN :lat - 0.045 AND :lat + 0.045
  AND lng BETWEEN :lng - :dlng AND :lng + :dlng;   -- then Haversine on the results
```

*(extra)* Longitude degrees shrink as you move away from the equator (one degree is about 111 km times the cosine of the latitude), so `dlng` has to be wider than 0.045 the further north you are.

**Challenges.** This cuts the Haversine work a lot, but the database still uses only one index at a time. It grabs the latitude strip (every place on the planet at that latitude) and then filters by longitude. Better, not good enough. We need an index that understands two dimensions.

#### Great solution: a real spatial index

**Approach.** Use an index built for location. There are two families, and every option in the next deep dive belongs to one of them:

1. **Spatial trees** (quadtree, R-tree, BKD tree) split the map into regions and store them in a tree, so a search only visits the regions that overlap your circle.
2. **Encoded keys** (geohash, S2, H3) turn a lat/long pair into a single value. Nearby places get similar values, so an ordinary B-tree can find them.

Either way, the index doesn't give you the final answer. It gives you a **small set of candidates**, and you finish with an exact distance check on just those. "Fetch roughly, then filter exactly" is the pattern behind every option.

**Challenges.** Each index has trade-offs: some live only in memory, some need a database extension, some handle moving points badly. That's the next deep dive.

### 2) Which spatial index should we use?

The Bunny lesson walks through five ways to do this. Here they are, from the most hand-built to the most managed.

#### Option 1: quadtree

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

#### Option 2: geohash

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

#### Option 3: PostgreSQL with PostGIS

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

#### Option 4: Elasticsearch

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

#### Option 5: Redis geospatial

**Approach.** Redis has built-in geo commands. `GEOADD` stores a point, and `GEOSEARCH` finds everything within a radius. Under the hood it's a geohash: Redis turns lat/long into a 52-bit number and stores it as the score in a sorted set, so a radius search becomes a few range lookups on those scores plus an exact distance check.

```text
GEOADD   places:geo:{blr} 77.5946 12.9716 place:1     # longitude first
GEOSEARCH places:geo:{blr} FROMLONLAT 77.59 12.97 BYRADIUS 5 km ASC COUNT 20 WITHDIST
```

*(extra)* Older material uses `GEORADIUS`. It still works, but Redis has marked it deprecated in favour of `GEOSEARCH` since version 6.2.

Everything is in memory, so it answers in a few milliseconds. Updating a point is just another `GEOADD`, which overwrites the old position.

**Challenges.** Memory is expensive for very large datasets. It only knows location, not categories or text, so it can't do "pizza, rated 4+, within 5 km". And data in memory can be lost on restart unless you turn on persistence.

Best for: **points that move** (Deep Dive 4) and a **hot cache** of popular areas.

#### So which one?

| Option | When to pick it | Rough latency | Scales by |
|---|---|---|---|
| Quadtree | In-memory, one server, a few million points | under 1 ms | bigger machine, replicas |
| Geohash | Plain database, easy sharding, approximate first pass is fine | 10â€“50 ms | sharding by prefix |
| PostGIS | Source of truth, exact distances, shapes | 50â€“100 ms | sharding by region, read replicas |
| Elasticsearch | Location plus text plus filters, huge datasets | 10â€“50 ms | adding nodes |
| Redis geo | Moving points, hot data | a few ms | sharding by region |

For our Yelp-style system, the sources land on a **combination**: PostGIS as the source of truth, Elasticsearch for search, and Redis as a hot cache. The next deep dives fill in how they fit together.

> A good way to say this in an interview: "A spatial tree is the right fit when the data is shapes, like delivery zones. An encoded key like geohash is the right fit when the data is lots of points, especially moving ones. And whatever index we pick, we always finish with an exact distance check."

### 3) How do we search by location, text and filters together, and keep the search index in sync?

Real searches are rarely "everything near me". They're "pizza near me, rated 4 or above, open now". A geohash `LIKE` query or a plain PostGIS query handles location well, but text matching is weak.

#### Bad solution: do it all with SQL `LIKE`

**Approach.** Add `name LIKE '%pizza%' AND category = 'italian' AND rating >= 4` to the PostGIS query.

**Challenges.** A `LIKE` with a leading `%` can't use an index, so it scans every candidate. There's no relevance ranking, no typo tolerance, and no "pizzeria" matching "pizza".

#### Good solution: Elasticsearch, written to directly by the Place Service

**Approach.** Put places in Elasticsearch with a `geo_point`, a `text` name, and keyword fields for category. One query does location, text and filters together. The Place Service writes to both the database and Elasticsearch on every update.

**Challenges.** Writing to two systems is fragile. If the database write succeeds and the Elasticsearch write fails, they're now out of sync, and nothing notices.

#### Great solution: database as source of truth, Elasticsearch fed by change events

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

### 4) What if the points move, like drivers or delivery riders?

Restaurants stay put. Drivers send a new position every few seconds. That changes the answer.

#### Bad solution: update PostGIS or Elasticsearch on every ping

**Approach.** Each driver ping is an `UPDATE` on PostGIS or a reindex in Elasticsearch.

**Challenges.** R-tree and BKD indexes are expensive to update constantly. Thousands of pings per second will swamp the database, and Elasticsearch only makes changes visible after a refresh, so locations lag.

#### Great solution: Redis geo for live positions, database for the record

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

### 5) How do we keep search latency low at 20,000 searches per second?

#### Bad solution: hit the search index on every request

**Approach.** Every search goes to Elasticsearch.

**Challenges.** It works, but it costs a lot of cluster capacity, and the same areas get searched over and over (downtown at lunch time).

#### Good solution: cache search results

**Approach.** Cache the list of place IDs returned for a search in Redis, keyed by the location, radius and filters, with a short TTL like 5 minutes.

**Challenges.** Two users 10 metres apart send slightly different coordinates, so the cache almost never hits. *(extra)* Round the user's location to a grid cell (for example a 6-character geohash) before building the key, so everyone in the same block shares a cache entry. Then post-filter by exact distance from the real location.

#### Great solution: a tiered setup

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

### 6) How do we search by a neighbourhood or city name instead of a radius?

Users often type "pizza in Brooklyn" rather than sharing their location. Neighbourhoods aren't circles. They're irregular shapes.

#### Good solution: polygon search at query time

**Approach.** Store each neighbourhood and city as a polygon. At query time, check which places fall inside it. PostGIS does this with `ST_Contains`, and Elasticsearch has a geo-shape filter.

```sql
SELECT p.*
FROM places p JOIN areas a ON a.name = 'Brooklyn'
WHERE ST_Contains(a.boundary, p.location::geometry);
```

**Challenges.** Checking whether a point is inside a complex shape is expensive. A detailed boundary can have thousands of corners. *(extra)* It helps to first filter by the polygon's bounding box, and to simplify the polygon to a few hundred points.

#### Great solution: precompute the area on write

**Approach.** Neighbourhood boundaries hardly ever change. So when a place is created or moved, work out which areas it's in once, and store those area IDs on the place (for example `areas: ["brooklyn", "new-york-city"]`). A search for "pizza in Brooklyn" becomes a simple keyword filter on that field, which is instant.

**Challenges.** If a boundary changes, we must recompute it for every place inside. That's rare and can run as a batch job.

### 7) How do we scale out with sharding?

10M places fit on one machine, so storage isn't why we shard. We shard for read throughput, for keeping data near users, and in case the dataset grows (for example billions of points of interest).

#### Good solution: shard by region

**Approach.** Split by geography: US-West, US-East, Europe, Asia and so on. Route each search to its region based on the user's location. Searches are local, so almost every query hits exactly one shard.

**Challenges.** Load is uneven. New York has far more places and searches than Montana. And a search near a region border needs results from both sides.

#### Great solution: shard by geohash prefix, with scatter-gather at the edges

**Approach.** Use the first few characters of the geohash as the shard key, and map prefixes to shards with **consistent hashing**, so busy areas can be split across more shards and rebalancing is easier. You can combine both ideas: shard by region first, then by geohash prefix inside a region.

For a search, compute which cells the circle covers, send the query to every shard that owns one of those cells, and merge the results by distance. This is called **scatter-gather**. A small radius (under ~10 km) usually touches 1 or 2 shards. A large one may touch several.

**Challenges.** Big radius searches fan out to many shards, which is slower. Cap the radius, or switch to a coarser index for very wide searches.

*(extra)* Elasticsearch shards by document ID by default. You can pass a custom routing key, like a geohash prefix, so documents for one area land on the same shard.

---

## Final Design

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

### A search, end to end *(extra)*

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

## More Follow-up Questions *(extra)*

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

## What is Expected at Each Level?

**Mid-level (E4).** A clear API and a working high-level design. Explain why a normal index on lat/long doesn't work for "nearby", and propose at least one real option, like geohash or PostGIS, including the "fetch candidates, then filter by exact distance" step. It's fine if the interviewer leads the deep dives.

**Senior (E5).** Move quickly through the basics, then go deep on indexing: compare at least two or three options (quadtree, geohash, PostGIS, Elasticsearch, Redis) with trade-offs, and handle the geohash boundary problem without being asked. Separate the source of truth from the search index and explain how they stay in sync. Talk about caching and sharding.

**Staff+ (E6+).** Drive the discussion. Ask early whether points are static or moving, and show how that changes the design. Reason about the read-heavy shape of the system, hot spots in dense cities, cross-shard searches near borders, and cache keys that actually hit. Bring real-world experience about what breaks in production.

---

## Common Mistakes

- Putting a B-tree on lat and lng and calling it a spatial index.
- Computing Haversine for every row in the table.
- Querying only one geohash cell and missing places just across the border.
- Forgetting the final exact-distance filter, so "within 5 km" returns places 6 km away.
- Using a single index for both moving drivers and static restaurants.
- Writing to the database and Elasticsearch separately from the service, so they drift apart.
- Caching on raw coordinates, so the cache never hits.
- No cap on the search radius.
- Reaching for sharding before noticing that 10M places fit on one machine.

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
