# Design Uber: Quick Recap

> A 5-minute refresher. Full walkthrough: [19-uber-detailed.md](19-uber-detailed.md). Based on [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/uber) ([video](https://youtu.be/lsKU38RKQSo)).

## The story in 30 seconds

The rider asks for a price and we save it as a **Fare**. When they book, they send only the `fareId`, so they can't change the price. We save the **Ride** and put a match request on a **queue**. The **Ride Matching Service** asks **Redis** for the closest drivers (drivers keep sending their location there), then offers the ride to **one driver at a time**. Each offer **locks** that driver for **10 seconds**. Accept and we're done. Decline or no answer, and we move to the next driver. Everything is **split by region**.

## Requirements

**Functional.** Riders should be able to:

1. Get a fare estimate from a start location to a destination.
2. Request a ride based on that estimate.
3. Get matched with a nearby, available driver.

And drivers should be able to:

4. Accept or decline a request and navigate to pickup and drop-off.

*Out of scope:* ratings, scheduled rides, ride types (X, XL, Comfort).

**Non-functional.** The system should:

1. Match quickly: under 1 minute, or fail.
2. Be strongly consistent on matching: a driver never gets two rides at once.
3. Handle big spikes, like 100k requests from one stadium.

*Out of scope:* GDPR, failover, monitoring, CI/CD.

## Numbers worth remembering

- **10M drivers pinging every 5 s = ~2M location writes per second.** This is the load that shapes the whole design. It can't go to the main database (on DynamoDB it would cost over $200k a day).
- Offers time out after **10 seconds**. Drivers silent for **~30 seconds** are treated as offline. Matching gives up after **~1 minute**.
- If Redis loses the location data, drivers refill it within **~5 seconds**.

## Entities and API

**Rider**, **Driver**, **Fare**, **Ride**, **Location**.

```text
POST  /fare               { pickupLocation, destination }  -> Fare
POST  /rides              { fareId }                       -> Ride
POST  /drivers/location   { lat, long }                    -> Success/Error
PATCH /rides/:rideId      { accept | decline }             -> Ride
```

Never trust the client. The user comes from the JWT, the server sets timestamps, and the price is looked up from the Fare.

## High-level design, step by step

1. **Fare estimate.** Rider → API Gateway → Ride Service. The Ride Service asks a mapping API for distance and time, calculates the price, saves a Fare and returns it.
2. **Request a ride.** `POST /rides` with the `fareId`. The Ride Service saves a Ride as *requested* and starts matching.
3. **Matching.** Drivers keep sending their location to the Location Service. The Ride Matching Service finds and ranks the closest available drivers.
4. **Accept.** The Notification Service pushes the offer to the top driver (APNs/FCM). The driver accepts, the Ride Service marks the ride *accepted* and returns the pickup location. If they decline, we try the next driver.

## Final design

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
    DB[("DB<br/>DynamoDB or PostgreSQL<br/>Fare, Ride, Rider, Driver")]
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

## Deep dives: bad, good, great

**1. Millions of location updates and "who's nearby?"**
- *Bad:* write every ping to the database and search raw lat/long. Too many writes, and searches scan everything.
- *Good:* batch the writes and use a spatial index (PostGIS, quadtree). Locations are a few seconds stale.
- *Great:* **Redis geo**. `GEOADD` on each ping, `GEOSEARCH` to find drivers within a radius. A second sorted set tracks last-seen times so we can remove offline drivers. Data in memory can be lost, but turning on persistence, adding replicas and the fact that drivers ping again within 5 s cover that.

**2. Too many pings.**
- *Great:* **adaptive intervals** in the driver app. Ping rarely when parked and often when moving fast or near a pickup. Don't neglect the client.

**3. Same driver gets two requests.**
- *Bad:* locks and timers in each server's memory. No coordination, and a crash leaves locks stuck.
- *Good:* store a status on the driver row in the database, plus a timer. The timer dies if the server crashes, so you need a cleanup job.
- *Great:* **Redis lock with a 10-second TTL**. It expires on its own if the driver doesn't answer.

**4. Requests dropped at peak or when a server crashes.**
- *Bad:* no queue.
- *Great:* **Kafka**, split by region, with more matching workers added as the queue grows. Commit the offset only after a match, so a crash just means another worker picks it up. Watch out for a slow request holding up the line.

**5. Driver doesn't respond.**
- *Good:* a **delay queue** (SQS) that checks back after 10 seconds. It gets messy when a driver accepts just as the timer fires.
- *Great:* **durable execution** (Temporal, Step Functions). One workflow per ride that offers, waits 10 seconds, and moves on, and it survives crashes.

**6. Scaling further.**
- *Bad:* bigger machines.
- *Great:* **shard everything by region**, add read replicas, and use consistent hashing to spread load. Only search across shards when a pickup is near a border.

## Things worth saying out loud

- "Driver locations change constantly and don't need to last, so they go in memory, not the main database."
- "A normal index sorts by one column, so it can't answer 'what's near me'. A geohash turns location into one number we can search by range."
- "A lock that expires on its own is safer than a timer in memory, because it still works if the server crashes."
- "Waiting on a human with a timeout is a job for a workflow engine. Uber actually built Cadence, which became Temporal."
- "Rides are local, so we split everything by region."
- "Don't forget the client: adaptive pings cut the load a lot."
- *(extra)* "The lock decides who gets the offer, but the database decides who gets the ride, with an update that only works if the ride is still *requested*."

## Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| How does the rider see the car move? | Location updates for that ride go over a WebSocket to the rider's app |
| Surge pricing? | Compare demand and free drivers per map cell, store the multiplier on the Fare, and let Fares expire |
| How to rank drivers? | Nearest 20 by straight line, then real driving time for those 20 |
| Redis goes down? | A replica takes over, and drivers refill it within ~5 s |
| Driver accepts right after the lock expired? | The database update only succeeds if the ride is still *requested* |
| Double-tap on "Request"? | `fare_id` is unique on rides, so the second tap returns the same ride |

## What's expected at each level

- **Mid-level:** a working high-level design, knowing you need a spatial index, and at least the *good* locking solution.
- **Senior:** a quick high-level design, then deep on at least two of location search, locking and queueing, with clear trade-offs.
- **Staff+:** deep on three or more areas, raise problems before you're asked, and bring real-world experience.

## Red flags

Trusting IDs, prices or timestamps from the client. Writing location pings to the main database. A normal index on lat/long. Locks or timers in memory. No queue. "Bigger servers" as the scaling plan.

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
