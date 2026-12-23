# Design an Order Management System: Quiz & Flashcards

> Test yourself on [17-order-management-system-detailed.md](17-order-management-system-detailed.md). Click each item to reveal the answer.

### Flashcards

<details><summary><b>1.</b> What are the four core functional requirements of the Order Management System?</summary>

Customers can place an order, pay for it, see order status and history, and cancel before shipping to get a refund.

</details>

<details><summary><b>2.</b> In which two places does the system need strong consistency?</summary>

Stock counts, and order and payment state. Everything else, like history views, notifications and analytics, can be eventually consistent.

</details>

<details><summary><b>3.</b> 10 million orders a day is roughly how many orders per second on average?</summary>

About 120 orders per second, which any decent relational database can handle. The real problem is the hot inventory row during a flash sale, not total traffic.

</details>

<details><summary><b>4.</b> What is a Reservation and why does it have an expiry time?</summary>

A temporary hold on some units for one order. It expires (about 15 minutes) so stock isn't held forever if the customer never pays.

</details>

<details><summary><b>5.</b> How do you work out how many units of a SKU are still available to sell?</summary>

`on_hand - reserved` from the inventory row.

</details>

<details><summary><b>6.</b> Why does `order_items` store `unit_price` instead of reading the catalog price later?</summary>

It's a copy of the price at checkout, so if the catalog price changes later, old orders don't change.

</details>

<details><summary><b>7.</b> What is an idempotency key and who generates it?</summary>

A random ID the client generates once per checkout attempt and reuses on every retry. It lets the server tell a retry apart from a new order.

</details>

<details><summary><b>8.</b> Which fields should never be trusted from the client's request body?</summary>

`customerId`, prices and the order total. The customer comes from the session or JWT, and prices come from the Pricing service.

</details>

<details><summary><b>9.</b> Why is cancel a `POST /orders/:orderId/cancel` instead of `PATCH { status: "CANCELLED" }`?</summary>

The client asks for an action to happen, and the server decides whether it's allowed from the current state.

</details>

<details><summary><b>10.</b> Why do we use the payment provider's webhook instead of the client saying "I paid"?</summary>

The client can lie, and the customer might close the tab right after paying. The provider's webhook is the source of truth.

</details>

<details><summary><b>11.</b> What happens when a customer cancels an order that is `CONFIRMED` but not yet shipped?</summary>

The Fulfillment Service stops the warehouse pick, stock is released, the Payment Service refunds, and the order goes to `REFUND_PENDING`, then `REFUNDED` when the refund webhook arrives.

</details>

<details><summary><b>12.</b> What three things can happen to a reservation?</summary>

Payment succeeds and it's committed (units sold), the customer cancels or payment fails and it's released, or nobody acts and the sweeper releases it after expiry.

</details>

<details><summary><b>13.</b> What is a saga?</summary>

A series of local transactions across services where each step has a matching compensation (an "undo" action) to run if a later step fails.

</details>

<details><summary><b>14.</b> What is the "pivot" step in a saga?</summary>

The step that can't be undone, like shipping a box. Put it last, after everything that might fail.

</details>

<details><summary><b>15.</b> What is the dual write problem?</summary>

Writing to the database and then publishing to Kafka as two separate steps. A crash in between leaves the two out of sync, for example a confirmed order nobody hears about.

</details>

<details><summary><b>16.</b> What are the two common ways to build the outbox relay?</summary>

Polling the outbox table every few hundred milliseconds, or change data capture (CDC) with a tool like Debezium reading the database's write-ahead log.

</details>

<details><summary><b>17.</b> Why use the order ID as the Kafka key?</summary>

All events for one order land on the same partition, so they stay in order.

</details>

<details><summary><b>18.</b> What does CQRS mean in this design?</summary>

One model for writes and a different one for reads. A projector builds one ready-to-show document per order in a read store like DynamoDB, partitioned by `customerId` and sorted by `createdAt`.

</details>

<details><summary><b>19.</b> Why not rely on Kafka's exactly-once delivery?</summary>

It only covers reads and writes inside Kafka. Database writes, provider calls and emails are outside it, so we use at-least-once delivery with idempotent consumers.

</details>

<details><summary><b>20.</b> What does the daily reconciliation job compare?</summary>

The provider's settlement report against our Payment and Order tables, and our `on_hand` against the warehouse's physical counts. Mismatches go to an exceptions queue.

</details>

### Quiz

**1. Two customers try to buy the last unit at the same moment. Which approach is the "great" solution for preventing overselling?**

- A) Read the available stock, check it, then write the new value
- B) One atomic conditional update: `... WHERE on_hand - reserved >= :qty`, plus a reservation with a TTL
- C) Lock the row with `SELECT ... FOR UPDATE` for every buyer
- D) Decrement stock only after payment succeeds

<details><summary>Answer</summary>

**B.** The check and the write happen in one statement, so there's no race and the row is held only for an instant. Row locks (C) are correct but make every buyer queue behind one lock, which hurts in a flash sale.

</details>

**2. What is the main weakness of the "good" solution of locking the inventory row with `SELECT ... FOR UPDATE`?**

- A) It can still oversell when two requests arrive together
- B) It doesn't work in PostgreSQL
- C) It's slow under contention because every buyer of the same SKU waits on one lock
- D) It requires two-phase commit

<details><summary>Answer</summary>

**C.** The lock is correct but serializes all buyers of a hot SKU, and multi-item orders need consistent lock order to avoid deadlocks. It does not oversell (A); the second request waits and sees the updated value.

</details>

**3. A retry of `POST /orders` arrives while the first request with the same idempotency key is still running. In the "great" design, what should the server return?**

- A) `409 Conflict`, meaning "still working, try again shortly"
- B) A brand new order
- C) `422`, because the key was reused
- D) `200 OK` with an empty body

<details><summary>Answer</summary>

**A.** The idempotency record is `IN_PROGRESS`, so the server tells the client to retry shortly. `422` (C) is for the same key sent with a different request hash, which is a client bug.

</details>

**4. Why does the "good" idempotency solution (just a unique constraint on the order) fall short?**

- A) Unique constraints are too slow for 120 orders per second
- B) It can't stop double-clicks
- C) It stores the key for too long
- D) A retry during an in-flight request can't find the finished order yet, and a crash after reserving stock might lead to reserving again

<details><summary>Answer</summary>

**D.** The constraint only helps once the order is saved, so in-flight and half-finished requests aren't covered. The "great" solution adds an idempotency record with `IN_PROGRESS`/`COMPLETED` status. Double-clicks (B) are actually handled by the constraint.

</details>

**5. How does the Payment Service avoid creating a second charge when it retries "create payment" with the provider?**

- A) It disables the pay button on the client
- B) It passes the order ID as the provider's idempotency key
- C) It waits 24 hours before retrying
- D) It uses two-phase commit with the provider

<details><summary>Answer</summary>

**B.** With the order ID as the idempotency key, the provider returns the same payment on retry. 2PC (D) isn't an option because the provider won't join our transaction.

</details>

**6. The interviewer asks: "Why not just use two-phase commit across Order, Inventory and Payment?" What's the best answer?**

- A) The payment provider won't join our transaction, and 2PC holds locks across services that can get stuck if the coordinator dies
- B) 2PC is too new and untested
- C) 2PC can't be used with relational databases
- D) 2PC only works when there are exactly two services

<details><summary>Answer</summary>

**A.** An external provider can't take part, and 2PC holds locks while waiting on the slowest participant. The "two" in two-phase (D) refers to the prepare and commit phases, not the number of services.

</details>

**7. Why is an orchestrated saga preferred over choreography for the order flow?**

- A) Choreography needs a distributed transaction
- B) Orchestration removes the need for compensations
- C) With choreography the flow is spread across services, so it's hard to see where an order is stuck and adding steps touches many services
- D) Orchestration gives full isolation between saga steps

<details><summary>Answer</summary>

**C.** One orchestrator (the Order Service) keeps state in one place and decides the next step. Orchestration still has no isolation (D), which is why explicit statuses like `PAYMENT_PENDING` exist.

</details>

**8. In the "great" saga design, where is the orchestrator's state kept so another instance can continue after a crash?**

- A) In the client app's local storage
- B) In Redis only
- C) In the Kafka consumer offsets
- D) In the order's status in the database

<details><summary>Answer</summary>

**D.** The orchestrator's state is just the order status, so any instance can pick up. Durable engines like Temporal or Step Functions can do this for bigger flows. Redis (B) can lose data on failover, so it isn't the source of truth.

</details>

**9. The Order Service commits the order update and then calls `kafka.send(OrderConfirmed)`. It crashes in between. What's the fix?**

- A) Publish to Kafka first, then commit the database
- B) Write an outbox row in the same database transaction, and have a relay publish it to Kafka
- C) Use Kafka exactly-once mode
- D) Retry the database write until Kafka acknowledges

<details><summary>Answer</summary>

**B.** The transactional outbox saves the change and the event together, and the relay publishes it. Publishing first (A) just flips the problem: a crash leaves an event for an order that was never saved.

</details>

**10. The outbox relay crashes after publishing an event but before marking the row as sent. What must the design accept?**

- A) The event is lost forever
- B) The order goes back to `PAYMENT_PENDING`
- C) The event may be published twice, so delivery is at least once and consumers must dedupe
- D) Kafka will reject the duplicate automatically

<details><summary>Answer</summary>

**C.** The relay republishes the row, so consumers remember processed event IDs. The event isn't lost (A); it's the opposite problem, a duplicate.

</details>

**11. In a flash sale, 1 million people want 10,000 units. What does the Redis stock gate do?**

- A) Runs an atomic `DECRBY` per hot SKU and turns away most "sold out" requests before they reach the database, which stays the source of truth
- B) Replaces the database as the only record of stock
- C) Stores the full order and payment details
- D) Admits users into checkout at a fixed rate

<details><summary>Answer</summary>

**A.** Redis turns about 1 million attempts into about 10,000, and winners still run the conditional decrement in the database. Admitting users at a fixed rate (D) is the waiting room's job.

</details>

**12. Why is a virtual waiting room alone only the "good" flash-sale solution?**

- A) It lets bots skip the line
- B) It requires two-phase commit
- C) It removes the need for a database
- D) It still lets far more people through than there is stock, so most wait and then see "sold out" at checkout

<details><summary>Answer</summary>

**D.** The waiting room protects the backend but doesn't filter by stock. Combining it with the Redis gate tells most people "sold out" quickly and cheaply.

</details>

**13. During a flash sale, a winner's payment is declined after taking a Redis token. What must happen?**

- A) Nothing, Redis will fix itself
- B) Cancel the whole flash sale
- C) Put the unit back in Redis too, or the store will undersell
- D) Decrement Redis again

<details><summary>Answer</summary>

**C.** Redis and the database can drift, so failed orders must return their unit to Redis, and a small job compares the two during the sale. Doing nothing (A) means units stay unsold.

</details>

**14. A customer just paid, but "My orders" still shows `PAYMENT_PENDING`. The list comes from a CQRS read model. What's the recommended fix?**

- A) Make the read model strongly consistent with 2PC
- B) Show the response the app just got back, and let the order detail page read from the Order Service directly
- C) Remove the read model and join across services on every request
- D) Poll the payment provider from the client

<details><summary>Answer</summary>

**B.** The read model lags a second or two, so the client uses read-your-own-writes and the detail page reads the source directly. Joining across services (C) is the "bad" solution: slow and fragile.

</details>

**15. The interviewer asks: "What if the payment webhook never arrives?" What is the "great" answer?**

- A) Keep webhooks, poll the provider for stuck pending payments, and run a daily reconciliation against the provider's settlement report
- B) Trust the client's "I paid" message as a backup
- C) Extend the reservation forever until the webhook arrives
- D) Only poll the provider for stuck payments

<details><summary>Answer</summary>

**A.** Reconciliation catches drift that polling misses, like a refund issued from the provider's dashboard. Polling alone (D) is the "good" solution, and trusting the client (B) is a red flag.

</details>
