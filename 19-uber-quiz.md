# Design Uber: Quiz & Flashcards

> Test yourself on [19-uber-detailed.md](19-uber-detailed.md). Click each item to reveal the answer.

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
