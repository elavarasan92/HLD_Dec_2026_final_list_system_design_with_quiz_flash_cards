# Design BookMyShow (Movie Ticket Booking): Quiz & Flashcards

> Test yourself on [13-bookmyshow-detailed.md](13-bookmyshow-detailed.md). Click each item to reveal the answer.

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
