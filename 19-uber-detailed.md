# Design Uber

> Based on the [Hello Interview Uber breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/uber) and the [video walkthrough](https://youtu.be/lsKU38RKQSo). Short version: [19-uber-recap.md](19-uber-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Hard

---

## Understanding the Problem

**What is Uber?** Uber is a ride-sharing app. A rider opens the app, picks a destination and gets matched with a nearby driver who uses their own car to take them there.

Two apps talk to one backend: the **Rider app** and the **Driver app**.

### Functional Requirements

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

### Non-Functional Requirements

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

### Back-of-the-envelope numbers *(extra)*

You don't need to be precise. The point is to find the bottleneck.

- About **10 million drivers** each send their location roughly **every 5 seconds**. That's **~2 million location writes per second**. This is by far the biggest load in the system.
- About **30 million rides a day** is only **~350 rides per second** on average. Tiny next to the location traffic.
- Storing one location per driver takes about 100–200 bytes, so the whole "where is every driver" index fits in **1–2 GB of memory**. Memory isn't the problem. Operations per second is.

So we really have two different systems: a huge stream of short-lived location updates, and a small but important ride workflow that must be correct. We'll design them separately.

---

## The Set Up

### Planning the Approach

For product-style questions like this, the plan is simple. Build the design one functional requirement at a time. Once all of them work, use the non-functional requirements to pick the deep dives. Don't optimise before the basic flow works.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

### Core Entities

We don't need every column yet. A short list is enough to keep us and the interviewer on the same page.

1. **Rider**: anyone who requests rides. Name, contact details, payment methods.
2. **Driver**: anyone registered to drive. Personal details, vehicle (make, model, year) and availability status.
3. **Fare**: an estimated price for a trip. Pickup, destination, estimated price and ETA. This could live on the Ride, but keeping it separate is cleaner. There's no right or wrong answer here.
4. **Ride**: one trip, from the moment the rider confirms the fare until drop-off. It holds the rider, driver, status, route, final price and timestamps.
5. **Location**: where a driver is right now. Latitude, longitude and the time of the last update. We need this to find nearby drivers.

#### Data model *(extra)*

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

### API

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

## High-Level Design

We'll build this up one requirement at a time.

### 1) Riders can enter a start and destination and get a fare estimate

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

### 2) Riders can request a ride based on the estimate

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

### 3) Riders get matched with a nearby, available driver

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

### 4) Drivers can accept or decline and navigate to pickup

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

## Potential Deep Dives

Now we use the non-functional requirements to harden the design. How much you lead here depends on level. At mid-level the interviewer may drive. At senior and staff, you should spot these problems yourself.

### 1) How do we handle frequent location updates and fast "nearby drivers" searches?

Our current design has two big problems:

1. **Too many writes.** 10 million drivers pinging every 5 seconds is about 2 million writes per second. PostgreSQL or DynamoDB would either fall over or cost a fortune. On DynamoDB on-demand that's **over $200k a day**.
2. **Slow queries.** Finding "drivers within 3 km" on plain lat/long columns means a full table scan, calculating the distance to every driver. Even with an index, a normal B-tree sorts by one column at a time. It can narrow down latitude, but then it still scans every driver in that latitude band around the whole planet.

#### Bad solution: write every update straight to the database

**Approach.** This is what our high-level design does. Every ping is a database write, and proximity search runs on raw lat/long.

**Challenges.** It can't keep up with the write volume, and searches are slow. Expect overload, high latency and a bad experience.

#### Good solution: batch the writes and use a geospatial database

**Approach.** Instead of writing every ping, collect updates for a few seconds and write them in one batch. For search, use a database with a spatial index such as a **quadtree**. A quadtree splits the map into four squares, and keeps splitting any square that has too many drivers in it, so finding "who's near me" only looks at a few squares. With PostgreSQL, the **PostGIS** extension gives us this without adding a new database.

**Challenges.** Batching adds delay. The database might show where a driver was several seconds ago, which leads to worse matches.

#### Great solution: an in-memory geospatial store (Redis)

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

### 2) How do we reduce location update load without losing accuracy?

Most candidates have drivers ping every 5 seconds no matter what. The follow-up is: can we send fewer pings and still be accurate?

#### Great solution: adaptive update intervals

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

### 3) How do we stop two ride requests from reaching the same driver at once?

This is our consistency requirement. A ride is offered to **one driver at a time**, a driver sees **one request at a time**, and the driver has **10 seconds** to respond before we move on.

If you've done the Ticketmaster problem, this is the same thing: hold a seat for one buyer for a few minutes at checkout.

#### Bad solution: lock in application memory

**Approach.** Each Ride Matching Service instance remembers which drivers it has "locked" and starts its own 10-second timer.

**Challenges.**

- **No coordination.** Instances don't know about each other's locks, so two of them can send requests to the same driver.
- **Stuck locks.** If an instance crashes while holding a lock, nobody else knows about it, and the driver could stay locked forever.
- **Gets worse with scale.** More instances means more chances for these races.

#### Good solution: lock in the database

**Approach.** Store the lock as a driver status. When we send a request, set the driver to `outstanding_request` inside a transaction. On accept, mark them busy. On decline, mark them available again. A timer in the service resets the status if the driver doesn't answer in 10 seconds.

**Challenges.** The timer still lives in memory. If the service crashes or restarts, the timer is gone and the driver stays locked. A cron job that sweeps up expired locks fixes this, but it adds complexity and delay.

#### Great solution: distributed lock with a TTL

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

### 4) How do we make sure no ride requests get dropped at peak times?

Two things can go wrong. A big event ends and thousands of people request rides at once. Or a Ride Matching Service instance crashes while holding requests in memory.

#### Bad solution: no queue

**Approach.** Handle requests as they arrive, first come first served. This is what the high-level design does today.

**Challenges.** A sudden spike can overwhelm the matching service faster than we can add servers, and requests get dropped. Worse, if an instance crashes, every request it was working on is lost, and those riders wait for a match that never comes.

#### Great solution: a queue with dynamic scaling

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

### 5) What happens if a driver doesn't respond in time?

Accept and decline work fine. But what if the driver's phone is face down on the seat? The ride needs to move to the next driver automatically.

> Anything with a human step and a timeout is a strong hint for the **multi-step process** pattern, also called durable execution. Fun fact: Uber wrote **Cadence**, and its creators went on to build **Temporal**, the leading tool for exactly this.

#### Good solution: a delay queue

**Approach.** When we send a request to a driver, we also put a message on a delay queue (like Amazon SQS) that shows up after 10 seconds. When it arrives, we check if the ride is still unassigned. If it is, we send the request to the next driver and schedule another delayed message.

**Challenges.** Lots of delayed messages to keep track of, and they need to be ignored if the driver already accepted. If the driver accepts just before the message fires, we must make sure we don't reassign the ride by mistake.

#### Great solution: durable execution (Temporal or AWS Step Functions)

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

### 6) How do we scale further for lower latency and more throughput?

#### Bad solution: vertical scaling

**Approach.** Buy bigger machines.

**Challenges.** It's expensive, upgrades need downtime, there's a hard limit to how big a machine can get, and one machine is a single point of failure. In an interview, it's barely worth mentioning.

#### Great solution: horizontal scaling with geo-sharding

**Approach.** Add more servers and **split everything by geography**: services, queues and databases. This works because rides are local. A rider in Mumbai never needs a driver in London. Bonus: running each region close to its users also cuts latency. Add read replicas for read-heavy data like ride history.

The only time we need to ask more than one shard is when a pickup is near a region border. Then we search the neighbouring shard too and merge the results.

**Challenges.** Keeping shards balanced is hard: New York gets far more traffic than a small town. **Consistent hashing** helps spread data and makes rebalancing easier, and replication keeps things available when a server fails.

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

### The whole flow, end to end *(extra)*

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

### Ride lifecycle *(extra)*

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

## More Follow-up Questions *(extra)*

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

## What is Expected at Each Level?

**Mid-level (E4).** Mostly breadth (about 80% breadth, 20% depth). Clear API and data model, a working high-level design, and an understanding that we need some kind of spatial index for location search (the exact one is optional). At least the "good" solution for locking drivers. It's fine if the interviewer drives the later deep dives.

**Senior (E5).** About 60% breadth, 40% depth. Move quickly through the high-level design, then go deep on **at least two** of: fast location search, driver locking, and request queueing. Use a distributed cache for locks, talk about sharding and replication, and explain your trade-offs clearly.

**Staff+ (E6+).** About 40% breadth, 60% depth. Go deep on **three or more** areas, spot problems before you're asked, and bring real-world experience. The interviewer should only need to focus the discussion, not steer it. A great sign: the interviewer learns something new.

---

## Common Mistakes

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

## Real-World Trivia *(extra)*

Nice to drop in at senior or staff level. Don't build your answer around it.

- **H3**, the hexagon-based map grid, was created and open-sourced by Uber in 2018. They use it for surge pricing and analytics.
- **Cadence** was Uber's workflow engine. Its creators later forked it into **Temporal**.
- Uber's early dispatch system reportedly used Google's **S2** cells for location indexing and **Ringpop** to spread work across servers.

<!-- QUIZ-START -->

---

## Quiz & Flashcards <a id="quiz-and-flashcards"></a>

> Also available as a separate file: [19-uber-quiz.md](19-uber-quiz.md). All topics together: [00-all-topics-quiz.md](00-all-topics-quiz.md). Click each item to reveal the answer.

### Flashcards

<details><summary><b>1.</b> What are the four core functional requirements for Uber?</summary>

Riders get a fare estimate, request a ride based on it, and get matched with a nearby available driver. Drivers can accept or decline a request and navigate to pickup and drop-off.

</details>

<details><summary><b>2.</b> Name three features that are usually kept "below the line".</summary>

Rating rides and drivers, drivers rating passengers, scheduled rides, and ride categories like X, XL or Comfort. Listing them shows product sense.

</details>

<details><summary><b>3.</b> What are the three core non-functional requirements?</summary>

Low-latency matching (under 1 minute or fail), strong consistency in matching so a driver never gets two rides at once, and high throughput during peaks like 100k requests from a stadium.

</details>

<details><summary><b>4.</b> Where do we need strong consistency, and where is stale data fine?</summary>

Only the driver assignment step needs strong consistency. Driver positions, ETAs and fare quotes can be a few seconds old in favour of availability.

</details>

<details><summary><b>5.</b> How many location writes per second do we expect, and why?</summary>

About 2 million per second: roughly 10 million drivers each sending a location every 5 seconds. This is the biggest load in the system.

</details>

<details><summary><b>6.</b> Why is the ride workflow considered a "small" system compared to locations?</summary>

30 million rides a day is only about 350 rides per second. It is small in volume but must be correct, so it is designed separately from the huge location stream.

</details>

<details><summary><b>7.</b> What are the five core entities?</summary>

Rider, Driver, Fare, Ride and Location.

</details>

<details><summary><b>8.</b> Why does `POST /rides` take only a `fareId`?</summary>

So the client can't change the price. The server looks up the stored Fare, and the user comes from the session or JWT, not the body.

</details>

<details><summary><b>9.</b> How do we stop a double tap on "Request" from creating two rides?</summary>

`rides.fare_id` is unique, so a retried `POST /rides` just returns the existing ride.

</details>

<details><summary><b>10.</b> Why is there no "match" endpoint in the API?</summary>

Matching happens inside the backend after the Ride is created. The rider only creates the ride and waits.

</details>

<details><summary><b>11.</b> What does the Ride Service do in the final design?</summary>

It handles fare estimates (using a third-party mapping API), creates rides, triggers matching via the queue, and records driver accept or decline.

</details>

<details><summary><b>12.</b> How does Redis make "drivers near me" fast?</summary>

It turns each lat/long into a geohash number and stores it in a sorted set. Nearby points get similar numbers, so a 2-D search becomes a few 1-D range lookups via `GEOSEARCH`.

</details>

<details><summary><b>13.</b> How do we remove drivers who went offline without telling us?</summary>

Keep a second sorted set with each driver's last-seen time. A background job removes anyone silent for about 30 seconds from both sets.

</details>

<details><summary><b>14.</b> Why is losing the Redis location data not a disaster?</summary>

Every active driver sends a new location within about 5 seconds, so the index rebuilds itself. Rides and fares are safe in the main database.

</details>

<details><summary><b>15.</b> What is the "adaptive update intervals" idea?</summary>

The driver app pings rarely when parked and more often when moving fast, turning or near a pickup. It cuts server load while keeping accuracy where it matters.

</details>

<details><summary><b>16.</b> What Redis command takes a driver lock, and how long does it last?</summary>

`SET lock:driver:42 ride:9001 NX PX 10000`. It only succeeds if nobody holds the lock, and it expires after 10 seconds.

</details>

<details><summary><b>17.</b> When does the matching service commit its Kafka offset?</summary>

Only after a match is found. If an instance crashes midway, the request stays in the queue and another instance picks it up.

</details>

<details><summary><b>18.</b> What pattern fits "wait for a human with a timeout"?</summary>

The multi-step process pattern, also called durable execution, using tools like Temporal or AWS Step Functions. Uber built Cadence, which became Temporal.

</details>

<details><summary><b>19.</b> Why does geo-sharding work so well for Uber?</summary>

Rides are local: a rider in Mumbai never needs a driver in London. Splitting services, queues and databases by region also puts servers close to users.

</details>

<details><summary><b>20.</b> What is expected from a senior (E5) candidate?</summary>

Move quickly through the high-level design, then go deep on at least two of location search, driver locking and request queueing, with clear trade-offs.

</details>

### Quiz

**1. Which load shapes the whole Uber design the most?**

- A) Fare estimate requests
- B) Driver location updates
- C) Ride creation requests
- D) Push notifications to drivers

<details><summary>Answer</summary>

**B.** About 2 million location writes per second dwarfs everything else. Ride creation is only around 350 per second, so it is not the bottleneck.

</details>

**2. Why is a normal B-tree index on lat/long a poor fit for "drivers within 3 km"?**

- A) B-trees cannot store decimal numbers
- B) B-trees are too slow to write to
- C) B-trees only work in Redis
- D) It sorts by one column, so it still scans a whole latitude band around the planet

<details><summary>Answer</summary>

**D.** A B-tree narrows down latitude, then still scans every driver in that band. Storing decimals is not the issue.

</details>

**3. In the location deep dive, what is the "good" solution and its main downside?**

- A) Batch writes plus a spatial index like PostGIS; locations can be a few seconds stale
- B) Write every ping to the database; too many writes
- C) Redis geo; data can be lost on a crash
- D) Adaptive pings; hard to tune

<details><summary>Answer</summary>

**A.** Batching cuts writes and a quadtree or PostGIS index speeds search, but batching adds delay. Writing every ping is the bad option, and Redis is the great one.

</details>

**4. The interviewer asks: "Redis keeps data in memory. What if it crashes?" What is the best answer?**

- A) Move driver locations back into PostgreSQL
- B) Write every ping to both Redis and DynamoDB
- C) Use persistence and Sentinel replicas, and note drivers refill the index within about 5 seconds
- D) Stop matching until Redis is restored from backup

<details><summary>Answer</summary>

**C.** Persistence and replicas soften the risk, and the data rebuilds itself from fresh pings. Moving locations back to the main database brings back the write-overload problem.

</details>

**5. Why must we filter search results by driver status or remove busy drivers from the geo set?**

- A) `GEOSEARCH` only returns offline drivers
- B) The geo index knows where drivers are, not whether they are free
- C) Redis can't store more than one driver per cell
- D) Status filtering is needed to compute fares

<details><summary>Answer</summary>

**B.** The geo set only tracks position, so on-trip drivers would still show up. `GEOSEARCH` returns any driver in range, not just offline ones.

</details>

**6. What is the main problem with keeping driver locks in each matching instance's memory?**

- A) Instances don't share locks, and a crash can leave a driver locked forever
- B) Memory is too small to hold locks
- C) It makes fare estimates wrong
- D) It needs a Kafka queue to work

<details><summary>Answer</summary>

**A.** There is no coordination between instances and no way to clear a crashed instance's locks. Memory size is not the issue, since locks are tiny.

</details>

**7. Why is a Redis lock with a TTL better than a database status plus an in-memory timer?**

- A) Redis locks never fail
- B) The database cannot store driver status
- C) TTL locks make the lock last forever
- D) The lock expires on its own, so a server crash can't leave it stuck

<details><summary>Answer</summary>

**D.** With the database approach, the timer dies with the server and you need a cleanup cron job. Redis locks can still fail, but they only last 10 seconds, so losing one is minor.

</details>

**8. The lock expires at 10.0 s, the ride is offered to the next driver, and the first driver taps accept at 10.1 s. What prevents a double booking?**

- A) The Redis lock alone
- B) The Notification Service cancels the first offer
- C) A conditional update that sets the driver only if the ride is still `REQUESTED`
- D) The driver app checks the timer locally

<details><summary>Answer</summary>

**C.** The lock coordinates, but the database decides: only one update can match `status = 'REQUESTED'`. The lock alone is not enough because it has already expired and Redis failover can lose locks.

</details>

**9. What happens without a queue when a big event ends and thousands request rides at once?**

- A) Requests can be dropped, and a crashed instance loses everything it was handling
- B) Requests are automatically retried by the API Gateway
- C) Riders get matched faster
- D) The Location Service slows down instead

<details><summary>Answer</summary>

**A.** Without a queue, spikes overwhelm the matching service and in-memory requests are lost on a crash. The gateway does not retry them for us.

</details>

**10. Since the Kafka offset is committed only after a match, what must the matching service do?**

- A) Commit the offset before reading the message
- B) Check the ride is still `REQUESTED` before acting, since a request may be processed twice
- C) Disable partitions to avoid duplicates
- D) Store driver locations in Kafka

<details><summary>Answer</summary>

**B.** Late commits give at-least-once delivery, so duplicates are possible and must be ignored. Committing early would lose requests when an instance crashes.

</details>

**11. For "driver doesn't respond in time", what is the weakness of the delay queue (SQS) solution?**

- A) It cannot delay messages by 10 seconds
- B) It needs Redis to store messages
- C) It loses requests if Redis goes down
- D) Many delayed messages to track, and a race if the driver accepts just as the message fires

<details><summary>Answer</summary>

**D.** Stale delayed messages must be ignored and the accept-vs-timeout race handled. SQS can delay messages, so that is not the problem.

</details>

**12. The interviewer asks how to make matching survive server crashes mid-wait. What is the "great" answer?**

- A) Keep timers in memory and restart quickly
- B) Use vertical scaling for the matching service
- C) Model each ride's matching as a durable workflow in Temporal or Step Functions
- D) Ask the rider to request again

<details><summary>Answer</summary>

**C.** The workflow engine saves progress and timers, so another server resumes it after a crash. In-memory timers are exactly what gets lost.

</details>

**13. Why is "buy bigger machines" considered a bad scaling plan?**

- A) Bigger machines can't run Redis
- B) It is costly, needs downtime, has a hard limit and is a single point of failure
- C) It breaks geo-sharding
- D) It makes location data stale

<details><summary>Answer</summary>

**B.** Vertical scaling hits limits and has no redundancy. Horizontal scaling with geo-sharding is the great option, not something vertical scaling breaks.

</details>

**14. When does a request need to query more than one geo shard?**

- A) When the pickup is near a region border
- B) For every ride request
- C) Only when Redis is down
- D) When the rider uses a different app version

<details><summary>Answer</summary>

**A.** Near a border, nearby drivers may live in the neighbouring shard, so we search both and merge. Querying every shard on every request would defeat sharding.

</details>

**15. Which is a red flag in an Uber interview?**

- A) Using the `fareId` to look up the price on the server
- B) Committing the Kafka offset after a match
- C) Sending `userId`, timestamps or the price in the request body
- D) Removing drivers silent for about 30 seconds

<details><summary>Answer</summary>

**C.** Clients can tamper with those values; the user comes from the JWT, timestamps from the server and price from the stored Fare. Looking up the price via `fareId` is the correct pattern, not a red flag.

</details>

<!-- QUIZ-END -->
