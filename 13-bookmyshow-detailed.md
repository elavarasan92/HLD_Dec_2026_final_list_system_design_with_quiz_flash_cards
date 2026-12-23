# Design BookMyShow (Movie Ticket Booking)

> Based on the [Hello Interview Ticketmaster breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/ticketmaster) and the [video walkthrough](https://youtu.be/fhdPyoO6aXI). Short version: [13-bookmyshow-recap.md](13-bookmyshow-recap.md).
>
> The original breakdown is about concerts and sports on Ticketmaster. Here we tell the same story for movies: **events become shows**, **venues become theatres (with screens)**, and **performers become movies**. The design itself is the same.
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Medium

---

## Understanding the Problem

**What is BookMyShow?** BookMyShow is an online platform where people find movies playing near them, pick a show (a movie at a theatre, on a screen, at a time), choose seats on a seat map and pay for tickets.

There's one main app, the **Client** (web or mobile). On the other side sit the theatres and the movie data, which we treat as already loaded.

### Functional Requirements

Start the interview by agreeing on what we're building. For a user-facing product like this, functional requirements are the "Users should be able to..." statements. Pick the top three and clearly park everything else "below the line".

**Core requirements**

1. Users should be able to view shows (movie, theatre, time and a seat map).
2. Users should be able to search for shows.
3. Users should be able to book tickets to shows.

**Below the line (out of scope)**

- Users viewing the shows they've already booked.
- Admin flows: theatres or distributors adding and editing shows.
- Dynamic pricing for popular shows.

Listing a few out-of-scope features shows product sense and gives the interviewer a chance to move something above the line. If nothing comes to mind quickly, don't dwell on it.

*(extra)* Good clarifying questions to ask up front:

- One city or the whole country? Assume many cities. That later makes city a natural search filter and shard key.
- Can a user book several seats in one go? Yes, usually up to around 10.
- Are food and beverage add-ons, offers and refunds in scope? No.

### Non-Functional Requirements

Non-functional requirements are the "The system should..." statements. They describe qualities, not features, and they're what drive the deep dives later.

**Core requirements**

1. The system should prioritize **availability for searching and viewing shows**, but **consistency for booking** (no double booking of a seat).
2. The system should be **scalable** and handle **popular shows**. Think 10 million users all trying to get into the first-day-first-show of one blockbuster.
3. The system should have **low-latency search** (under 500 ms).
4. The system is **read heavy** (around 100 reads for every write), so it must support high read throughput.

**Below the line (out of scope)**

- Protecting user data and following GDPR.
- Fault tolerance.
- Secure payment transactions.
- Good testing and easy deployment (CI/CD).
- Regular backups.

One idea is worth saying out loud early: this system has **two personalities**. Browsing and searching should never go down, and seeing slightly old data there is fine. Booking, on the other hand, must be correct. Two people must never pay for seat F12 at the 9 pm show.

### Back-of-the-envelope numbers *(extra)*

You don't need to be precise. The point is to find the bottleneck.

- A screen has roughly **200 to 400 seats**. Even with **50,000 shows a day** across the country, that's only about **10–20 million ticket rows a day**. Storage is not the problem.
- Normal booking traffic is small: a few million tickets a day is **tens to a few hundred bookings per second**.
- The real problem is the **spike**. When bookings open for a huge release, millions of people hit the **same show pages** and fight over the **same few hundred seats** within minutes.

So we really have two problems: a huge, very repetitive read load (show pages and search), and a small but very contested write path (booking seats). We'll handle them separately.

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

1. **Show**: one screening of a movie. Date, time, which theatre and screen, which movie, and a few display details. It's the central record everything else hangs off.
2. **User**: the person browsing and booking.
3. **Movie**: what's being shown. Title, description, language, cast, runtime, poster. (This takes the place of "Performer" in the Ticketmaster version.)
4. **Theatre**: the physical place. Address, city and its screens. Each screen has a **seat map** that describes rows, seat numbers, seat categories and where to draw them.
5. **Ticket**: one seat for one show. Show ID, seat (row and number), price and status (available or booked). When a show is created, we create one ticket for every seat on that screen's seat map. The client combines the seat map with ticket statuses to draw the seat picker.
6. **Booking**: one purchase. The user, the list of tickets, the total price and a status (in-progress or confirmed).

You could fold booking details into the Ticket itself. A separate Booking is handy because people usually buy several seats together, and we want one order with one total and one payment status.

#### Data model *(extra)*

If the interviewer wants columns, this is a reasonable starting point:

```text
movies    (id, title, description, language, duration_min, rating, poster_url)
theatres  (id, name, city, address, lat, lng)
screens   (id, theatre_id, name, seat_map JSON)
shows     (id, movie_id, theatre_id, screen_id, starts_at, base_price)
tickets   (id, show_id, seat_label, category, price,
           status: AVAILABLE | BOOKED, booking_id NULL, version)
bookings  (id, user_id, show_id, total_price,
           status: IN_PROGRESS | CONFIRMED | CANCELLED, created_at)
```

A few details that pay off later:

- `(show_id, seat_label)` is unique on tickets, so a seat can't exist twice for the same show.
- `version` on tickets supports **optimistic concurrency control** (OCC): an update only succeeds if the row hasn't changed since we read it.
- Temporary seat holds do **not** live in this table. They live in Redis (see Deep Dive 1).

### API

**View a show.** A simple GET that takes a show ID and returns everything needed to render the page, including the tickets so the client can colour the seat map.

```text
GET /shows/:showId -> Show & Theatre & Movie & Ticket[]
```

We don't need to list every field. The interviewer can read between the lines of the entities. Ask if they want more detail, but don't burn time on it.

**Search for shows.** One GET with the search filters, returning a page of matching shows.

```text
GET /shows/search?keyword={keyword}&start={start_date}&end={end_date}&pageSize={page_size}&page={page_number} -> Show[]
```

**Book tickets.** To start, one POST that takes the chosen tickets and payment details and returns a booking ID.

```text
POST /bookings/:showId -> bookingId
Body: { ticketIds: string[], paymentDetails }
```

It's fine to start simple and say so: "This is a starting API. We'll probably split booking into two calls once we get into the design." Later we'll replace it with one call to **reserve** seats and one to **confirm** the purchase.

```text
POST /bookings          -> bookingId      Body: { showId, ticketIds }
POST /bookings/:id/pay  -> Booking        Body: { paymentToken }
```

> **Don't trust the client.** The user comes from the session or JWT, never from the request body. Prices are looked up on the server from the tickets, not sent by the app. *(extra)* The whiteboard labels below write `reserve(ticketId, userId)`. That `userId` comes from the auth token, not from the client.

---

## High-Level Design

We'll build this up one requirement at a time.

### 1) Users can view shows

When a user opens `/show/:showId`, they should see the movie, the theatre, the time, and most importantly a seat map showing which seats are still free.

We start with the basic pieces for talking to our backend, and one service that reads show data.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    SS["Show Service"]
    subgraph DB["Database"]
        SHOW["Show<br/>- id<br/>- theatreId<br/>- movieId<br/>- tickets[]<br/>- name<br/>- description<br/>- ...."]
        THEATRE["Theatre<br/>- id<br/>- location<br/>- seatMap<br/>- ..."]
        MOVIE["Movie<br/>- id<br/>..."]
    end
    C --> GW
    GW -->|"view(showId)"| SS
    SS --> DB
```

The components we need:

1. **Client**: the website or mobile app. Every request goes to the backend through the API Gateway.
2. **API Gateway**: the single front door. It routes requests to the right service and handles cross-cutting things like authentication, rate limiting and logging.
3. **Show Service**: our first service. It reads show, theatre and movie data and returns it to the client.
4. **Database**: holds tables for shows, theatres and movies.

How it works:

1. The client sends `GET /shows/:showId`.
2. The API Gateway forwards it to the Show Service.
3. The Show Service reads the show, theatre and movie from the database and returns them.

### 2) Users can search for shows

Viewing works, but how does anyone find a show in the first place? Users expect to search by any mix of keyword, movie, location, date or type (language, format).

We'll start with the simplest thing that works: a service that takes the filters and queries the database directly. It has problems, which we'll fix in the deep dives.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    SS["Show Service"]
    SEARCH["Search"]
    subgraph DB["Database"]
        SHOW["Show<br/>- id<br/>- theatreId<br/>- movieId<br/>- tickets[]<br/>- name<br/>- description<br/>- ...."]
        THEATRE["Theatre<br/>- id<br/>- location<br/>- seatMap<br/>- ..."]
        MOVIE["Movie<br/>- id<br/>..."]
    end
    C --> GW
    GW -->|"view(showId)"| SS
    GW -->|"GET /search?term={term}&location={location}<br/>&type={type}&date={date} -> Show[] (partial)"| SEARCH
    SS --> DB
    SEARCH -->|"Query show table directly<br/>for search"| DB
```

How it works:

1. The client sends a GET with the search filters.
2. A load balancer sends it to the least busy API Gateway instance.
3. The API Gateway checks authentication and rate limits, then forwards it to the Search Service.
4. The Search Service queries the shows table with those filters and returns the matches.

### 3) Users can book tickets to shows

The big thing to avoid is two people paying for the same seat. That would be an awkward conversation in a dark cinema hall. So we need a database with **transactions**, so only one booking for a seat can win.

Anything with ACID guarantees works, from MySQL to DynamoDB. We'll go with **PostgreSQL**. We also need the right isolation level plus either row-level locking or **optimistic concurrency control** (OCC: read a version number, and only write if it hasn't changed) to fully prevent double bookings. More on this in the deep dives.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    SS["Show Service"]
    SEARCH["Search"]
    BS["Booking"]
    STRIPE["Stripe"]
    subgraph DB["Database<br/>(PostgreSQL)"]
        SHOW["Show<br/>- id<br/>- theatreId<br/>- movieId<br/>- tickets[]<br/>- name<br/>- description<br/>- ...."]
        THEATRE["Theatre<br/>- id<br/>- location<br/>- seatMap<br/>- ..."]
        MOVIE["Movie<br/>- id<br/>..."]
        TICKET["Ticket<br/>- id<br/>- showId<br/>- seat<br/>- price<br/>- status: available, booked<br/>- userId"]
        BOOKING["Booking<br/>- id<br/>- userId<br/>- tickets"]
    end
    C --> GW
    GW -->|"view(showId)"| SS
    GW -->|"GET /search?term={term}&location={location}<br/>&type={type}&date={date} -> Show[] (partial)"| SEARCH
    GW -->|"book(ticketId, userId)"| BS
    SS --> DB
    SEARCH -->|"Query show table directly<br/>for search"| DB
    BS -->|"Transaction"| DB
    BS --> STRIPE
```

What we added:

1. **Two new tables.** **Bookings** stores the user, the tickets, the total and the status. **Tickets** stores the show, the seat, the price and the status, plus a `bookingId` linking it to its booking.
2. **Booking Service**: owns the booking flow. It reads and writes tickets and bookings, and talks to the payment provider. Once payment succeeds, it marks the tickets as sold.
3. **Payment Processor (Stripe)**: an outside service that handles the actual payment and tells us whether it worked.

How it works:

1. The user goes to a booking page, enters payment details and confirms.
2. The client sends `POST /bookings` with the chosen ticket IDs.
3. The Booking Service starts a transaction. It checks the tickets are still available, marks them booked and creates a booking row.
4. If the transaction succeeds, we return success. If someone else got the seat first, the transaction fails and we tell the user.

This also means that when a show is created, we create one ticket per seat on that screen. Each one stays available until it's booked.

You'll notice several services share one database. "One database per service" gets repeated a lot, but it isn't a law. Here the data is tightly connected (bookings need tickets, tickets need shows), booking needs ACID transactions across them, and splitting the database would add work for no real benefit. In the interview, weigh the trade-off and make a call rather than repeating a rule.

There's an obvious problem with this design. A user can pick seats, spend a few minutes typing in card details, and only then find out someone else got the seats. That's a terrible experience, and it's the first thing we'll fix.

---

## Potential Deep Dives

Now we use the non-functional requirements to harden the design. How much you lead here depends on level. At mid-level the interviewer may drive. At senior and staff, you should spot these problems yourself.

### 1) How do we improve the booking experience by reserving seats?

Nobody wants to fill in a payment form for five minutes and then learn their seats are gone. Most booking sites (movies, flights, hotels) solve this with a countdown timer: once you pick seats, they're **held for you** for a few minutes while you pay.

So we need three things:

- While a user is checking out, their seats are locked to them.
- If they give up, the seats are released for everyone else.
- If they pay, the seats become sold and the booking is confirmed.

#### Bad solution: long-running database locks

**Approach.** Lock the ticket row in the database for the whole checkout, using `SELECT ... FOR UPDATE` inside a transaction that stays open while the user pays. Anyone else trying to lock that row waits until the first transaction commits or rolls back. If the user pays, we commit and the seat becomes booked. If they wander off, we rely on session timeouts to roll back.

**Challenges.** Database locks are meant to last milliseconds, not minutes. Holding transactions open while a human types a card number eats database connections, increases lock contention and invites deadlocks. PostgreSQL has a `lock_timeout`, but that just shows waiting users an error instead of queueing them nicely. And if the app crashes or the network drops mid-checkout, it's unclear when the lock goes away. This doesn't hold up under load.

#### Good solution: status and expiry time, cleaned up by a cron job

**Approach.** Add a status and an expiry time to each ticket. A ticket is now **available**, **reserved** or **booked**. When a user picks a seat, we flip it from available to reserved and record the time.

- If they pay, it becomes booked.
- If they don't, a **cron job** (a task that runs on a schedule) periodically finds reserved tickets whose hold has expired and sets them back to available.

**Challenges.** The cron job runs every so often, so expired holds linger until the next run. For a blockbuster that's sold out in minutes, seats sitting "reserved" for no reason is lost revenue. And if the cron job fails or lags, seats can look unavailable for a long time.

#### Great solution: implicit status with an expiry, checked in short transactions

**Approach.** Notice that a seat is free if it's **available**, **or** if it's **reserved but the hold has expired**. We don't need a job to flip it back. We just check both conditions when someone tries to reserve. Each reservation is a short transaction:

1. Begin a transaction.
2. Check the ticket is available, or reserved with an expiry in the past.
3. Set it to reserved, with an expiry of now plus 10 minutes.
4. Commit.

```sql
UPDATE tickets
   SET status = 'RESERVED', reserved_by = :userId, expires_at = now() + interval '10 minutes'
 WHERE id = :ticketId
   AND (status = 'AVAILABLE' OR (status = 'RESERVED' AND expires_at < now()));
-- 0 rows updated = someone else holds or bought the seat
```

Only one user can ever win a seat, and expired holds are claimable right away.

**Challenges.** Reads get a bit slower because every "is it free?" check looks at two fields. A compound index or a materialized view helps. The table is also a bit confusing for anyone else reading it, since some "reserved" rows are really free. A periodic sweep can tidy them up, and this time a slow sweep doesn't change how the system behaves.

#### Great solution: a distributed lock with a TTL (Redis)

**Approach.** Use **Redis** as a distributed lock. A TTL (time to live) is an expiry on a key: Redis deletes it on its own when time runs out.

Why add Redis if PostgreSQL is already consistent? Because what we want is a **temporary** hold that disappears on its own. PostgreSQL has no row-level TTL, so we'd be back to cron jobs. Redis has expiry built in, and since it's in memory, taking and releasing locks is very fast even with huge concurrency.

1. When a user picks a seat, set a Redis key for that ticket with a 10-minute TTL. The key is the ticket ID, the value is the user ID.
2. If they pay, mark the ticket booked in the database and delete the key.
3. If they don't, the key simply expires and the seat is free again. Nothing else to do.

```text
# only one client can win this, the command is atomic
SET lock:ticket:9001 user:42 NX EX 600
```

The ticket table is back to just two states, **available** and **booked**. Holds live entirely in Redis, and because the value is the user ID, we can check at payment time that the person paying is the one holding the seat.

Most people book several seats at once. Take the locks one by one, and if any fails, release the ones you already took. If all the seats for one show live on the same Redis node, a small **Lua script** can take them all atomically.

**Challenges.**

- **The seat map needs to know about holds.** Holds now live in Redis, so the Show Service must show those seats as taken. A plain Redis set of locked seats is a trap: set members don't expire when the lock keys do, so every abandoned checkout leaves a ghost seat that looks taken forever. Use a **sorted set** scored by the hold's expiry time instead, and only count entries whose score is still in the future. Expired holds drop off the map by themselves, and you can trim old ones with `ZREMRANGEBYSCORE` whenever you touch the set. Another option is to also write a "reserved" status to the database and clean it up with a sweep, with Redis as the source of truth for expiry.

```text
ZADD show:{showId}:reserved <expiresAt> ticket:9001
ZRANGE show:{showId}:reserved <now> +inf BYSCORE        # seats held right now
ZREMRANGEBYSCORE show:{showId}:reserved -inf <now>      # lazy cleanup
```

- **Redis going down.** For a while the experience gets worse, but we still never double book, because the database uses OCC or row locks on the final write. The worst case is a user who fills in payment details and then loses the seat to someone faster. That's annoying, but better than every seat looking unavailable, which is what happens when the cron job in the good solution breaks.
- **The hold expiring during payment.** User A's hold ends at minute 10, but their payment finishes at minute 11. User B might have grabbed the seat in between. The final database write will fail for one of them, and we automatically refund that payment through Stripe. Make the TTL generous, and better still, extend the hold when payment starts.

We'll go with the distributed lock. Here's the updated design:

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    SS["Show Service"]
    SEARCH["Search Service"]
    BS["Booking Service"]
    STRIPE["Stripe"]
    LOCK[("Ticket Lock<br/>(Redis)<br/>{ticketId: userId} TTL 10 min")]
    subgraph DB["Database<br/>(PostgreSQL)"]
        SHOW["Show"]
        THEATRE["Theatre"]
        MOVIE["Movie"]
        TICKET["Ticket<br/>- id<br/>- showId<br/>- seat<br/>- price<br/>- status: available, booked<br/>- userId"]
        BOOKING["Booking<br/>- id<br/>- userId<br/>- tickets"]
    end
    C --> GW
    GW -->|"view(showId)"| SS
    GW -->|"GET /search?term={term}&location={location}<br/>&type={type}&date={date} -> Show[] (partial)"| SEARCH
    GW -->|"reserve(ticketId, userId)<br/>confirm(ticketId, userId, paymentDetails)"| BS
    SS --> DB
    SEARCH -->|"Query show table directly<br/>for search"| DB
    BS --> DB
    BS --> LOCK
    BS --> STRIPE
```

How booking works now:

1. The user taps a seat on the seat map. The client sends `POST /bookings` with that ticket's ID.
2. The API Gateway forwards it to the Booking Service.
3. The Booking Service locks the ticket in Redis with a 10-minute TTL. That's how long we hold the seat.
4. It also writes a booking row with status **in-progress**.
5. It returns the booking ID and the client moves to the payment page. If the user stops here, the lock expires after 10 minutes and the seat is free again.
6. The user enters card details. The client uses **Stripe.js** to turn the card into a token, so our servers never see the raw card number (that's the standard way to stay PCI compliant). The client sends the token and booking ID to us, we create a Stripe **PaymentIntent**, and Stripe later calls our **webhook** to say the payment worked.
7. The webhook reads the booking ID from the Stripe metadata and runs one transaction: tickets become **sold** and the booking becomes **confirmed**. Stripe can retry webhooks, so this handler must be **idempotent** (running it twice changes nothing). We use the booking ID as the idempotency key and check the booking's current status before updating.
8. The seats are booked.

*(extra)* The final write should also be conditional, so a stale hold can't overwrite someone else's sale:

```sql
UPDATE tickets
   SET status = 'BOOKED', booking_id = :bookingId, version = version + 1
 WHERE id = ANY(:ticketIds) AND status = 'AVAILABLE';
-- fewer rows than tickets = someone beat us, roll back and refund
```

### 2) How does the view API scale to tens of millions of requests for a popular show?

We said browsing must stay up, even at peak. When bookings open for a big release, crowds keep refreshing the same few show pages. We need **caching**, **load balancing** and **horizontal scaling**.

#### Great solution: caching, load balancing and horizontal scaling

**Approach.**

**Caching.**

- Cache data that's read a lot and changes rarely: show details (movie, time, theatre), movie descriptions and cast, and static theatre details like address and screen layout. This takes most of the load off the database.
- Store simple key-value pairs like `showId` to show object in **Redis** or **Memcached**.
- Use a **read-through** cache: on a miss, read from the database and fill the cache.
- Keep it fresh. Database triggers can tell the cache when something changes (a show's time moves, a screen changes) so we invalidate that entry. Also set TTLs: long ones for static theatre data, short ones for things like seat availability.

**Load balancing.** Spread traffic across instances with round robin or least connections. You don't usually need to draw this, but mention it.

**Horizontal scaling.** The Show Service is stateless, so we can just add more instances behind the load balancer.

**Challenges.**

- Keeping cache and database in sync is the main headache, especially when data changes often. Show details don't change much, so this is manageable.
- Running many instances makes deployments and rollbacks more work.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    SS["Show Service"]
    CACHE[("Redis<br/>Show cache")]
    DB[("Database<br/>(PostgreSQL)")]
    C --> GW
    GW -->|"view(showId)"| SS
    SS --> CACHE
    SS --> DB
```

### 3) How do we keep the experience good when millions try to book the same show?

For a hit show, the seat map goes stale almost as soon as it loads. Users click seat after seat, only to hear "already taken". We want the seat map to be current, and we want to avoid a stampede.

This is a good example of how the best answer isn't always the most technical one. The step from the good to the great solution here is often the difference between a senior and a staff answer.

#### Good solution: push seat updates with Server-Sent Events

**Approach.** Use **Server-Sent Events** (SSE), a one-way channel where the server pushes messages to the browser without the browser asking. Whenever a seat is held or booked, we push the change and the seat map updates without a refresh.

**Challenges.** This works for moderately popular shows. For the true blockbuster, the map fills up instantly and users watch seats vanish in front of them. It's confusing and stressful, and it doesn't reduce load.

#### Great solution: a virtual waiting queue

**Approach.** For extremely popular shows, an admin can switch on a **virtual waiting room**. Users wait in a queue **before** they even see the seat map. The queue sits in front of the Booking Service and lets people through at a pace the system (and the seats) can handle.

1. When a user opens the booking page, we put them in the queue and keep a connection open (SSE or WebSocket) to send them updates. The queue can be a Redis **sorted set** scored by join time. SSE is enough because we only push from server to client.
2. Every so often, or as seats get booked, we let people in from the front of the queue and tell them over their connection that they can pick seats.
3. We also mark them as **admitted** in Redis, for example by adding their session to `admitted:{showId}` with a TTL. The Booking Service checks this before accepting any reservation, so nobody can skip the line by calling the API directly.

**Challenges.** Long waits frustrate people, especially if the estimate is wrong or the line moves slowly. Pushing live updates on queue position and expected wait time helps a lot.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    WQ[["virtual waiting<br/>queue"]]
    BS["Booking Service"]
    LOCK[("Ticket Lock<br/>(Redis)<br/>{ticketId: userId} TTL 10 min")]
    DB[("Database<br/>(PostgreSQL)")]
    STRIPE["Stripe"]
    C --> GW
    GW --> WQ
    WQ -->|"reserve(ticketId, userId)<br/>confirm(ticketId, userId, paymentDetails)"| BS
    BS --> LOCK
    BS --> DB
    BS --> STRIPE
```

*(extra)* BookMyShow-style touches that help here: release seats for a blockbuster at a published time so the spike is predictable, cap seats per user per show, and pre-warm the caches for those show pages before bookings open.

### 4) How do we make search fast enough?

Our current search won't cut it. Searching by keyword with a leading wildcard means a full table scan, which gets slower as the catalogue grows.

```sql
-- slow query
SELECT *
FROM shows
WHERE name LIKE '%Avengers%'
   OR description LIKE '%Avengers%';
```

#### Good solution: indexes and query tuning

**Approach.** Add indexes on the columns people filter by most: movie title, show date, theatre location, language. Indexes let the database jump to matching rows instead of scanning everything. Then tune the queries: check plans with `EXPLAIN`, avoid `SELECT *`, use `LIMIT`, and use `UNION` instead of `OR` where it helps.

**Challenges.**

- Normal indexes don't help with partial text matches like "Aveng" inside "Avengers: Endgame".
- Every index costs storage and slows down writes a little.
- Finding the right set of indexes for many different search patterns is hard.

#### Good solution: full-text indexes in the database

**Approach.** Use the database's own full-text search if it has one. PostgreSQL has `tsvector` with **GIN** indexes, and MySQL has its own full-text indexes. Neither uses Lucene (the engine behind Elasticsearch), but they make searches for words like "Avengers" much faster than `LIKE`.

**Challenges.**

- Full-text indexes take extra space and can be slower to query than normal indexes.
- They're harder to maintain and need special query syntax.

#### Great solution: a search engine like Elasticsearch

**Approach.** Add **Elasticsearch**, a search engine built for full-text search, complex queries and high traffic. It uses an **inverted index**: a map from every word to the documents that contain it, so finding "every show whose movie mentions Avengers" is a lookup, not a scan.

- Keep Elasticsearch in sync with PostgreSQL using **change data capture** (CDC): we stream inserts, updates and deletes from the database's change log into the search index in near real time.
- Turn on **fuzzy search** so typos like "Avengrs" still find the right movie. That's very hard to do in plain SQL.

**Challenges.**

- Keeping the index in sync with the database takes a reliable pipeline.
- An Elasticsearch cluster is more infrastructure to run and pay for.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    SEARCH["Search Service"]
    ES[("Elasticsearch<br/>- index on name, description,<br/>theatre, movie, date, etc.")]
    DB[("Database<br/>(PostgreSQL)")]
    C --> GW
    GW -->|"GET /search?term={term}&location={location}<br/>&type={type}&date={date} -> Show[] (partial)"| SEARCH
    SEARCH --> ES
    DB -->|"CDC"| ES
```

### 5) How do we speed up repeated searches and reduce load on search?

Lots of people search for the same thing ("new releases in Mumbai this weekend"). We shouldn't run that query from scratch every time.

#### Good solution: cache search results in Redis

**Approach.** Store the results of common searches in **Redis** or **Memcached** and serve repeats from there.

- Build the cache key from every search parameter that can change the result.
- Set a TTL so results don't get too stale.

```text
{
  "key": "search:keyword=Avengers&start=2026-12-25&end=2026-12-31",
  "value": [show1, show2, show3],
  "ttl": 86400
}
```

**Challenges.**

- Invalidation is tricky. Stale results mean users see wrong data, and fuzzy searches make it harder because many different queries map to the same results. TTLs plus invalidation based on **cache tags** (labels like "movie:123" attached to entries, so you can drop all of them at once) help.
- If lots of queries miss the cache, the search cluster still gets hammered at peak.

#### Great solution: Elasticsearch caching plus a CDN

**Approach.** Elasticsearch has caching built in. Each shard caches filter results, and a separate shard-level **request cache** stores whole search responses, which is especially useful for heavy aggregations. Over time the most common queries end up cached.

We can also put a **CDN** (a network of servers around the world that cache responses close to users) such as AWS CloudFront in front of search. This only works if results aren't personalised, so the same query gives the same answer to everyone.

**Challenges.**

- Keeping cached results in line with real data needs careful invalidation, for example when a new show is added. Since a search query doesn't map neatly to the data behind it, that's hard.
- It's more infrastructure: CDN integration and cache tuning.

*(extra)* A natural split: cache the "which shows exist" search results hard (they change rarely), but never cache seat availability in the CDN. Availability comes from the Show Service, the Redis holds and the database.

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
    C["Client"]
    CDN["CDN"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    SS["Show Service"]
    CACHE[("Redis<br/>Show cache")]
    SEARCH["Search Service"]
    ES[("Elasticsearch<br/>- index on name, description,<br/>theatre, movie, date, etc.<br/>- node query caching enabled")]
    WQ[["virtual waiting<br/>queue"]]
    BS["Booking Service"]
    STRIPE["Stripe"]
    LOCK[("Ticket Lock<br/>(Redis)<br/>{ticketId: userId} TTL 10 min")]
    subgraph DB["Database (PostgreSQL)"]
        SHOW["Show<br/>- id<br/>- theatreId<br/>- movieId<br/>- tickets[]<br/>- name<br/>- description<br/>- ...."]
        THEATRE["Theatre<br/>- id<br/>- location<br/>- seatMap<br/>- ..."]
        MOVIE["Movie<br/>- id<br/>..."]
        TICKET["Ticket<br/>- id<br/>- showId<br/>- seat<br/>- price<br/>- status: available, booked<br/>- userId"]
        BOOKING["Booking<br/>- id<br/>- userId<br/>- tickets"]
    end
    C --> CDN
    CDN --> GW
    GW -->|"view(showId)"| SS
    GW -->|"GET /search?term={term}&location={location}<br/>&type={type}&date={date} -> Show[] (partial)"| SEARCH
    GW --> WQ
    WQ -->|"reserve(ticketId, userId)<br/>confirm(ticketId, userId, paymentDetails)"| BS
    SS --> CACHE
    SS --> DB
    SEARCH --> ES
    DB -->|"CDC"| ES
    BS --> DB
    BS --> LOCK
    BS --> STRIPE
```

| Component | What it does |
|---|---|
| Client | Website or app. Browses, searches, picks seats, pays |
| CDN | Caches non-personalised search responses close to users |
| API Gateway | Authentication, rate limiting, routing |
| Show Service | Returns show, movie and theatre details plus the seat map |
| Redis (Show cache) | Read-through cache for show, movie and theatre data |
| Search Service | Answers search queries using Elasticsearch |
| Elasticsearch | Full-text and fuzzy search over shows, with query caching. Fed by CDC |
| Virtual waiting queue | Admits users to booking in order for very popular shows |
| Booking Service | Reserves seats, creates bookings, confirms them after payment |
| Ticket Lock (Redis) | Holds a seat for one user for 10 minutes using a TTL |
| Stripe | Takes payment and notifies us through a webhook |
| Database (PostgreSQL) | Shows, theatres, movies, tickets and bookings, with transactions |

### The booking flow, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant U as Client
    participant Q as Waiting Queue
    participant B as Booking Service
    participant L as Ticket Lock
    participant D as Database
    participant S as Stripe
    U->>Q: open booking page for a hot show
    Q-->>U: queue position updates over SSE
    Q-->>U: admitted, you can pick seats
    U->>B: POST /bookings (showId, ticketIds)
    B->>L: SET lock per seat, NX, TTL 10 min
    alt all locks acquired
        B->>D: insert booking as IN_PROGRESS
        B-->>U: bookingId, go to payment
    else a seat is already held
        B->>L: release the locks we took
        B-->>U: seat no longer available
    end
    U->>S: card details via Stripe.js, get token
    U->>B: POST /bookings/bookingId/pay (token)
    B->>S: create PaymentIntent with bookingId in metadata
    S->>B: webhook, payment succeeded
    B->>D: one transaction, tickets SOLD and booking CONFIRMED
    B->>L: delete the locks
    B-->>U: booking confirmed
```

### Seat lifecycle *(extra)*

```mermaid
stateDiagram-v2
    [*] --> AVAILABLE: show created
    AVAILABLE --> HELD: user picks seat, Redis lock with TTL
    HELD --> AVAILABLE: TTL expires or user leaves
    HELD --> BOOKED: payment confirmed by webhook
    BOOKED --> AVAILABLE: booking cancelled and refunded
    BOOKED --> [*]
```

In the database a ticket only has **available** and **booked**. The **held** state exists only in Redis.

---

## More Follow-up Questions *(extra)*

**How do you book several seats together?**
Lock the seats one at a time and roll back the ones you took if any fails. Sort the ticket IDs first so two users grabbing overlapping seats always lock in the same order. If all of a show's seats hash to the same Redis node (use a hash tag like `{showId}` in the key), a Lua script can take them all at once.

**How do you stop users leaving a single empty seat between groups?**
That's a business rule in the Booking Service: before taking locks, check that the chosen seats don't leave an isolated empty seat in the row. Reject and ask the user to pick again.

**Payment succeeded but the webhook never arrived. Now what?**
Keep the booking in-progress and run a reconciliation job that asks Stripe for the status of old PaymentIntents. Either confirm the booking or refund the payment. Never leave money taken with no booking.

**How is BookMyShow search different from Ticketmaster?**
People usually start with a city and a movie, not a free-text keyword. So most searches are "shows for movie X in city Y on date Z", which a normal index or Elasticsearch filter handles easily. Free-text search is mostly for finding the movie.

**How do you shard this?**
Shows, tickets and bookings for one theatre are tightly linked, so shard by city or theatre. A booking then always stays on one shard, and transactions stay local.

**What if Redis loses all its locks?**
Users holding seats might lose them to someone else for a short while. We still never double book, because the final database write only succeeds if the ticket is still available. The loser gets an automatic refund.

**How does the theatre's own box office stay in sync?**
Theatres often sell at the counter through their own system. Treat it as another client of the same Booking Service, or sync through an integration that holds seats in the same Redis lock, so both channels compete fairly for the same seat.

---

## What is Expected at Each Level?

**Mid-level (E4).** Mostly breadth (about 80% breadth, 20% depth). Clear API endpoints and data model, and a working high-level design for at least viewing and booking shows. Solve double booking with at least the "good" solution: a status field, a timeout and a cron job. It's fine if the interviewer drives the later deep dives.

**Senior (E5).** About 60% breadth, 40% depth. Move quickly through the high-level design, then go deep on improving search (for example Elasticsearch), preventing double booking (ending at a distributed lock or similar), and handling popular shows. Talk about scaling, sharding and replication, and explain your trade-offs clearly. Some hints from the interviewer are fine.

**Staff+ (E6+).** About 40% breadth, 60% depth. Go deep on two or three key areas, spot problems before you're asked, and bring real-world experience. The interviewer should only need to focus the discussion, not steer it. A great sign: the interviewer learns something new.

---

## Common Mistakes

- Taking the user ID or prices from the request body instead of the auth token and the database.
- Holding a database transaction open while the user types their card details.
- Relying only on a cron job to release held seats.
- Using a plain Redis set to show held seats on the map, so abandoned checkouts leave seats looking taken forever.
- Trusting the Redis lock alone, without a conditional write on the final booking.
- Searching with `LIKE '%term%'` on the main database.
- Making the Stripe webhook non-idempotent, so a retry confirms or charges twice.
- No plan for the blockbuster spike: no caching, no waiting room, just "add more servers".
- Spending time on dynamic pricing or admin tools before the core booking flow works.

<!-- QUIZ-START -->

---

## Quiz & Flashcards <a id="quiz-and-flashcards"></a>

> Also available as a separate file: [13-bookmyshow-quiz.md](13-bookmyshow-quiz.md). All topics together: [00-all-topics-quiz.md](00-all-topics-quiz.md). Click each item to reveal the answer.

### Flashcards

<details><summary><b>1.</b> What are the three core functional requirements?</summary>

Users should be able to view shows (with a seat map), search for shows, and book tickets to shows.

</details>

<details><summary><b>2.</b> What are the "two personalities" of this system?</summary>

Browsing and searching must be highly available and can show slightly old data. Booking must be consistent, so a seat is never sold twice.

</details>

<details><summary><b>3.</b> What is the search latency target and the read-to-write ratio?</summary>

Search should answer in under 500 ms. Reads outnumber writes about 100 to 1.

</details>

<details><summary><b>4.</b> Why is storage not the bottleneck?</summary>

Even 50,000 shows a day with 200 to 400 seats each is only about 10 to 20 million ticket rows a day. The real problem is the spike when millions fight over the same few hundred seats.

</details>

<details><summary><b>5.</b> What is a Ticket in this design?</summary>

One seat for one show, with show ID, seat, price and status. When a show is created, one ticket is created for every seat on that screen's seat map.

</details>

<details><summary><b>6.</b> Why keep Booking separate from Ticket?</summary>

People usually buy several seats together. A Booking gives one order with one total and one payment status.

</details>

<details><summary><b>7.</b> Why is `(show_id, seat_label)` unique on the tickets table?</summary>

So the same seat can never exist twice for the same show.

</details>

<details><summary><b>8.</b> How does the booking API change once seat holds are added?</summary>

The single `POST /bookings` is split into two calls: one to reserve seats (`POST /bookings`) and one to confirm and pay (`POST /bookings/:id/pay`).

</details>

<details><summary><b>9.</b> Where should the user ID and ticket prices come from?</summary>

The user comes from the session or JWT, and prices are looked up on the server. Never trust them from the request body.

</details>

<details><summary><b>10.</b> Why is it fine for several services to share one PostgreSQL database here?</summary>

The data is tightly linked (bookings need tickets, tickets need shows), and booking needs ACID transactions across those tables. Splitting the database would add work for no real benefit.

</details>

<details><summary><b>11.</b> Why is a long-running `SELECT ... FOR UPDATE` lock the bad solution for seat holds?</summary>

Database locks are meant for milliseconds, not minutes. Holding them while a user types card details eats connections, adds contention and deadlocks, and it is unclear when the lock goes away if the app crashes.

</details>

<details><summary><b>12.</b> What is the weakness of the status-plus-cron-job solution?</summary>

Expired holds linger until the next cron run, which loses sales for hot shows. If the job fails or lags, seats look taken for a long time.

</details>

<details><summary><b>13.</b> In the "implicit status" great solution, when is a seat free?</summary>

When it is available, or when it is reserved but its hold has already expired. A short transaction checks both conditions, so no job is needed to flip it back.

</details>

<details><summary><b>14.</b> Why add Redis for seat holds if PostgreSQL is already consistent?</summary>

We want a temporary hold that disappears on its own. Redis has a built-in TTL on keys and is fast in memory, while PostgreSQL has no row-level TTL.

</details>

<details><summary><b>15.</b> What Redis command takes a seat hold, and why does it work?</summary>

`SET lock:ticket:<id> <userId> NX EX 600`. NX makes it atomic so only one client wins, and EX 600 makes it expire after 10 minutes.

</details>

<details><summary><b>16.</b> Why must the Stripe webhook handler be idempotent?</summary>

Stripe can retry webhooks. Using the booking ID as the idempotency key and checking the booking status first means a retry changes nothing and never confirms twice.

</details>

<details><summary><b>17.</b> How does the client keep raw card numbers away from our servers?</summary>

It uses Stripe.js to turn the card into a token and sends only that token. This is the standard way to stay PCI compliant.

</details>

<details><summary><b>18.</b> What makes Elasticsearch fast for keyword search?</summary>

An inverted index, which maps each word to the documents that contain it, so a search is a lookup instead of a scan. It also supports fuzzy search for typos.

</details>

<details><summary><b>19.</b> How is Elasticsearch kept in sync with PostgreSQL?</summary>

Change data capture (CDC) streams inserts, updates and deletes from the database's change log into the search index in near real time.

</details>

<details><summary><b>20.</b> What is a good shard key for shows, tickets and bookings?</summary>

City or theatre. Their data is tightly linked, so a booking stays on one shard and its transaction stays local.

</details>

### Quiz

**1. Which non-functional requirement best describes the consistency choice in this design?**

- A) Strong consistency everywhere, including search
- B) High availability for viewing and searching, but consistency for booking
- C) Eventual consistency everywhere, including booking
- D) High availability for booking, but consistency for search

<details><summary>Answer</summary>

**B.** Browsing can tolerate slightly stale data but must stay up, while booking must never double sell a seat. Option A wastes availability on search, where stale data is fine.

</details>

**2. Which of these is explicitly "below the line" (out of scope) for functional requirements?**

- A) Searching for shows
- B) Viewing a seat map
- C) Dynamic pricing for popular shows
- D) Booking tickets

<details><summary>Answer</summary>

**C.** Dynamic pricing, admin flows and viewing past bookings are parked below the line. The other three options are the core requirements.

</details>

**3. Where do temporary seat holds live in the final design?**

- A) In Redis, as keys with a TTL
- B) In the tickets table, as a RESERVED status
- C) In the bookings table, as an IN_PROGRESS status
- D) In the CDN

<details><summary>Answer</summary>

**A.** The ticket table only keeps available and booked; holds live in Redis so they expire on their own. Option B is the "implicit status" alternative, not the chosen design.

</details>

**4. The interviewer asks: "If the Redis lock decides who holds a seat, why also make the final database write conditional?" What is the best answer?**

- A) The conditional write makes Redis faster
- B) It is only needed for analytics
- C) It lets us skip the Stripe webhook
- D) The lock decides who gets to pay, but the database decides who gets the seat, so a lost or expired hold can never cause a double booking

<details><summary>Answer</summary>

**D.** If Redis loses locks or a hold expires mid-payment, the `WHERE status = 'AVAILABLE'` write still lets only one buyer win. Trusting the Redis lock alone is listed as a common mistake.

</details>

**5. Why is a plain Redis set of locked seats a trap for drawing the seat map?**

- A) Redis sets cannot store ticket IDs
- B) Set members do not expire with the lock keys, so abandoned checkouts leave ghost seats that look taken forever
- C) Sets are slower than PostgreSQL
- D) Sets cannot be read by the Show Service

<details><summary>Answer</summary>

**B.** The fix is a sorted set scored by expiry time, counting only entries with a future score. Option C is wrong; speed is not the issue, stale membership is.

</details>

**6. A user's 10-minute hold expires at minute 10, but their payment finishes at minute 11 after another user grabbed the seat. What happens?**

- A) The final conditional database write fails for one of them, and that payment is automatically refunded through Stripe
- B) Both users get the seat
- C) The system blocks the second user until the first payment finishes
- D) The cron job resolves the conflict on its next run

<details><summary>Answer</summary>

**A.** Only one conditional write succeeds and the loser is refunded; a generous TTL or extending the hold at payment start makes this rare. Option B is exactly the double booking the design forbids.

</details>

**7. Which deep-dive solution for seat holds is the minimum a mid-level (E4) candidate should reach?**

- A) A long-running database lock
- B) A Redis distributed lock with a Lua script
- C) A status field with an expiry time, cleaned up by a cron job
- D) A virtual waiting queue

<details><summary>Answer</summary>

**C.** Mid-level should solve double booking with at least the "good" status-plus-cron solution. Option B is what a senior candidate is expected to reach.

</details>

**8. Why can't the database simply hold seats with a TTL like Redis does?**

- A) PostgreSQL does not support transactions
- B) PostgreSQL cannot store timestamps
- C) PostgreSQL is too slow for any reads
- D) PostgreSQL has no row-level TTL, so we would be back to cron jobs to clean up holds

<details><summary>Answer</summary>

**D.** Redis deletes expired keys by itself, which is exactly the "hold that disappears" behaviour we want. Option A is false; ACID transactions are why PostgreSQL was chosen.

</details>

**9. A user books four seats at once. How should the locks be taken?**

- A) Sort the ticket IDs, lock one at a time, and release the ones already taken if any fails; or use a Lua script if all seats are on one Redis node
- B) Lock only the first seat and assume the rest are free
- C) Hold a database transaction open across all four seats during payment
- D) Lock them in random order for fairness

<details><summary>Answer</summary>

**A.** Sorting gives a consistent lock order between overlapping users, and a `{showId}` hash tag lets a Lua script take them all atomically. Option C is the bad long-running lock approach.

</details>

**10. For a blockbuster where millions open the booking page at once, why is a virtual waiting queue better than pushing seat updates with SSE?**

- A) SSE cannot send messages from server to client
- B) The waiting queue removes the need for Redis locks
- C) SSE alone lets users watch seats vanish instantly and does not reduce load, while a queue admits users at a pace the system and seats can handle
- D) The queue makes the seat map load faster for everyone at the same time

<details><summary>Answer</summary>

**C.** The queue controls the stampede before users see the seat map. Option A is wrong; SSE is one-way server-to-client, which is why it is also used to push queue position.

</details>

**11. How do we stop users from skipping the waiting queue by calling the booking API directly?**

- A) Hide the booking URL in the client
- B) Mark admitted users in Redis (for example `admitted:{showId}` with a TTL) and have the Booking Service check it before any reservation
- C) Rate limit by IP address only
- D) Cache the booking API in the CDN

<details><summary>Answer</summary>

**B.** The server-side admitted check enforces the queue. Option A is security by obscurity and anyone can still call the API.

</details>

**12. Why is `WHERE name LIKE '%Avengers%'` a problem for search?**

- A) It returns too few results
- B) It only works in MySQL
- C) It breaks the CDN cache
- D) The leading wildcard forces a full table scan, which gets slower as the catalogue grows

<details><summary>Answer</summary>

**D.** Normal indexes cannot help a leading-wildcard match. Option A is wrong; the issue is speed, not result count.

</details>

**13. What is the main advantage of Elasticsearch over PostgreSQL full-text (GIN) indexes in this design?**

- A) A search engine built for full-text and high traffic, with an inverted index and fuzzy search for typos like "Avengrs"
- B) It removes the need for any data sync pipeline
- C) It replaces PostgreSQL as the booking database
- D) It is cheaper to run than any database index

<details><summary>Answer</summary>

**A.** Fuzzy matching and high-traffic full-text search are hard in plain SQL. Option B is wrong; Elasticsearch needs a reliable CDC pipeline, which is one of its costs.

</details>

**14. The interviewer asks: "Can we put seat availability behind the CDN too?" What do you say?**

- A) Yes, with a 24-hour TTL
- B) Yes, because seat data is not personalised
- C) No. Cache non-personalised "which shows exist" search results in the CDN, but availability must come from the Show Service, Redis holds and the database
- D) No, because CDNs cannot cache any API responses

<details><summary>Answer</summary>

**C.** Availability changes by the second, so CDN caching would show wrong seats. Option D is wrong; the CDN is used for search responses.

</details>

**15. A payment succeeded at Stripe, but our webhook never arrived. What is the right move?**

- A) Mark the booking confirmed immediately without checking
- B) Keep the booking in-progress and run a reconciliation job that asks Stripe for old PaymentIntent statuses, then confirm or refund
- C) Delete the booking and keep the money
- D) Wait for the Redis lock TTL and do nothing else

<details><summary>Answer</summary>

**B.** Reconciliation ensures money is never taken without a booking. Option D silently loses the seat while the user has already paid.

</details>

<!-- QUIZ-END -->
