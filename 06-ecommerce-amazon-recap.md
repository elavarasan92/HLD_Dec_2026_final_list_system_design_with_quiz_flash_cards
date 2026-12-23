# Design an E-commerce Platform (Amazon): Quick Recap

> A 5-minute refresher. Full walkthrough: [06-ecommerce-amazon-detailed.md](06-ecommerce-amazon-detailed.md). Based on [Interview With Bunny](https://www.interviewwithbunny.com/systemdesign/03) ([video](https://youtu.be/-wJuExkI97s)).

## The story in 30 seconds

Users search in **Elastic Search**, which is kept in sync with the **MongoDB** product catalog through **CDC**. Product pages come from MongoDB (cached in Redis), with images on **S3 + CDN**. The cart lives in **Postgres**, cached in Redis. At checkout we take a **Redis lock** per product, check stock with `SELECT ... FOR UPDATE`, and **reserve** it (`reserved_qty`) instead of deducting. The order is created as `PENDING_PAYMENT`. Payment uses the `orderId` as an **idempotency key**, and the gateway's **webhook** confirms it. Only then do we deduct stock. Everything after payment flows through **Kafka** events.

## Requirements

**Functional.** Users should be able to:

1. Search for products by title or name.
2. View product details: description, images, available quantity, reviews.
3. Pick a quantity and add items to the cart.
4. Check out and pay.
5. Check the status of their order.

And the system should:

6. Handle limited-stock items without overselling.

*Out of scope:* writing reviews, seller tools, recommendations, returns, warehouse logistics.

**Non-functional.** The system should:

1. Search in under 500 ms, with filters.
2. Be highly available for browsing and strongly consistent for ordering.
3. Never oversell stock.
4. Charge each order exactly once.
5. Handle 10M MAU, 100M+ products and 100K searches per second at peak.

*Out of scope:* security and fraud, monitoring, CI/CD.

## Numbers worth remembering

- **10 orders/s** normally, **~100/s** in sales. **100K searches/s** at peak. Reads beat writes by about **10,000 to 1**.
- Catalog **~500 GB** (100M products at ~5 KB). Search index **~300 GB**. Orders **~200 GB a year**.
- Redis lock TTL **30 s** (the whiteboard says 1 min). Unpaid reservations released after **5–15 min**.
- CDC lag to search **1–2 s**. Cache TTLs: search **10 min**, product **30 min**, inventory **5 min**, cart **7 days**.

## Entities and API

**User**, **Product**, **Cart**, **Order**, **Checkout** (plus **Inventory** and **Payment** in the design).

```text
GET   /v1/product/search?q={term}        -> List<ProductSummary> (paginated)
GET   /v1/product/{productId}            -> Product
POST  /v1/cart/add      { productId, qty }       -> cartId
GET   /v1/cart/{userId}                  -> Cart
POST  /v1/checkout      { cartId, ... }          -> orderId
POST  /v1/payment       { orderId }              -> paymentUrl
GET   /v1/status/{orderId}               -> OrderStatus
POST  /webhooks/payment (from the gateway, signed)
```

Never trust the client. Prices come from the server, not the checkout body, and the user comes from the login token.

## High-level design, step by step

1. **Search.** Client → API Gateway → Search Svc → Elastic Search. The index is a copy of the Product DB, fed by CDC.
2. **Product details.** Product Svc reads the MongoDB document. Images come from S3 through a CDN.
3. **Cart.** Cart Svc upserts items into Postgres. Adding to the cart doesn't hold stock.
4. **Checkout and pay.** Checkout locks each product in Redis, checks and reserves stock in the Inventory DB, creates the order as `PENDING_PAYMENT`, and releases the locks. Payment Svc creates the charge with the gateway. The webhook confirms it, and we deduct stock and clear the cart.
5. **Order status.** Payment and warehouse events go to Kafka. A consumer updates the Order DB and triggers notifications. Order Status Svc serves `GET /v1/status/{orderId}`.

## Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Clients<br/>(Web / iOS / Android)"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    US["User Svc"]
    SS["Search Svc"]
    PS["Product Svc"]
    CS["Cart Svc"]
    OSS["Order Status Svc"]
    CO["Checkout<br/>- Orchestrates stock check,<br/>order creation and payment"]
    IS["Inventory Svc"]
    PAY["Payment Svc"]
    PG["Payment Gateway"]
    UDB[("User DB<br/>MySQL")]
    RS[("Redis<br/>- Search cache")]
    ES[("Elastic Search")]
    S3[("S3<br/>- images")]
    PDB[("Product DB<br/>MongoDB (DocumentDB)")]
    SK[["Sync Kafka<br/>(CDC)"]]
    CDB[("Cart DB<br/>Postgres")]
    RI[("Redis<br/>- Inventory cache")]
    IDB[("Inventory DB<br/>Postgres<br/>Qty-source of truth")]
    LOCK[("Redis Lock")]
    ODB[("Order DB<br/>MySQL")]
    K[["Kafka"]]
    CON["Consumer"]
    PAYDB[("Payment DB")]
    NS["Notification System"]
    C --> GW
    GW --> US
    GW --> SS
    GW --> PS
    GW --> CS
    GW --> OSS
    GW --> CO
    US --> UDB
    SS --> RS
    SS --> ES
    PS --> PDB
    PS --> S3
    PDB -.->|"CDC"| ES
    CS --> CDB
    OSS --> ODB
    CO -->|"acquire lock on items in cart"| LOCK
    CO -->|"check the stock availability<br/>before checkout"| IS
    CO --> ODB
    CO -->|"1. Make Payment"| PAY
    PAY --> PG
    PAY -->|"update payment status"| K
    IS --> IDB
    IS --> RI
    IDB -.->|"CDC"| SK
    SK -.->|"invalidate and update qty"| RI
    SK -.-> PDB
    K -->|"update stock"| IS
    K -->|"update payment info"| PAYDB
    K --> CON
    CON --> ODB
    CON --> NS
```

## Deep dives: bad, good, great

**1. Overselling the last unit.**
- *Bad:* read stock, then write. Two buyers both see 1 and both win.
- *Good:* one transaction with `SELECT ... FOR UPDATE`, and reserve (`reserved_qty`) instead of deducting. Correct, but hot rows queue up in the database.
- *Great:* **Redis lock** (`SET ... NX EX 30`) to turn away competitors early, then the DB lock, then reserve. Deduct only after the payment webhook. Locks expire on their own, and a job releases unpaid reservations.

**2. Fast, fresh search.**
- *Bad:* `LIKE` queries on the product database. No relevance, no typos, no facets, and it crushes the DB.
- *Good:* Elastic Search with dual writes from the Product Svc. A failed second write leaves search wrong.
- *Great:* **CDC** from MongoDB (and Inventory) through Kafka into Elastic Search, 1–2 s behind. Title boosting, facets, autocomplete, synonyms. Popular queries cached in Redis for 10 min.

**3. Heavy reads on product pages and carts.**
- *Bad:* every read hits the database.
- *Good:* Redis cache-aside with TTLs. Prices can be stale until the TTL.
- *Great:* caches **invalidated by change events**, images on **S3 + CDN**. Cart in Postgres (source of truth) plus a Redis hash per user, re-checked at checkout.

**4. Charging exactly once.**
- *Bad:* retry the gateway on timeout and trust the redirect.
- *Good:* **idempotency key = orderId** at the gateway, and `UNIQUE(order_id)` on payments.
- *Great:* signed **webhook** as the source of truth, processed only if still `PENDING`, one transaction for payment, order, stock and cart, then publish events. Nightly reconciliation with the gateway.

**5. Order status without tight coupling.**
- *Bad:* Payment Svc calls every service one by one.
- *Great:* **Kafka** topics (`order.created`, `payment.success`, `order.shipped`, `inventory.updated`), one consumer group per service, dedupe by `event_id`, DLQ after 3 retries. WebSocket for live tracking, polling every 30 s as the fallback.

**6. Flash sales.**
- *Bad:* let everyone in and hope autoscaling copes.
- *Good:* warm caches, scale up early, rate-limit per user and IP, CAPTCHA.
- *Great:* **virtual waiting room**, a Redis `DECR` counter for instant "sold out", one row per unit with `FOR UPDATE SKIP LOCKED`, and a **Kafka checkout queue** drained at a steady rate. 5-minute reservations.

**7. Databases and scaling.**
- *Bad:* one big database on a bigger machine.
- *Great:* the right store per need (MySQL users and orders, MongoDB products, Postgres carts and inventory, Elastic Search, Redis, S3). Read replicas, orders partitioned by month, sharded search index, connection pooling, rate limiting.

## Things worth saying out loud

- "Browsing picks availability. Ordering picks consistency."
- "We reserve stock at checkout and deduct it only after payment, so abandoned payments don't eat inventory."
- "The Redis lock turns people away fast. The database transaction is what actually guarantees correctness."
- "Search is a copy of the catalog kept in sync by CDC, so a second or two of lag is fine."
- "The webhook, not the redirect, tells us a payment succeeded, and we handle it idempotently."
- "Each database is picked for a reason: flexible schema for products, transactions for inventory and orders."
- *(extra)* "The reservation itself can be one conditional update, so even a lost lock can't oversell."

## Quick follow-up answers

| Question | Short answer |
|---|---|
| Guest cart? | Redis keyed by session ID, 24 h TTL, merged into the user's cart on login |
| Price changed after adding to cart? | Show both prices and let the user decide. Checkout always uses the current price |
| Cancel an order? | Allowed until shipped. Refund, put stock back, publish `order.cancelled` |
| Recommendations? | Collect events on Kafka, compute offline, store top picks per user in Redis |
| Region outage? | Standby region. Orders, inventory and payments replicate synchronously, the rest asynchronously |
| Webhook arrives twice? | Update only if still `PENDING`. Zero rows changed means already handled |
| *(extra)* Several warehouses? | Inventory row per product per warehouse. Reserve from one that has it all, or split the shipment |

## What's expected at each level *(extra)*

- **Mid-level:** a working high-level design, Elastic Search for search, and at least the *good* overselling solution.
- **Senior:** a quick high-level design, then deep on at least two of overselling, CDC search sync and idempotent payments, with clear trade-offs.
- **Staff+:** deep on three or more, including flash sales and event flow, and raise problems like dual writes and webhook replays before you're asked.

## Red flags

Trusting prices from the client. Check-then-write on stock. Deducting stock before payment, or holding it in carts. Eventual consistency for inventory or payments. `LIKE` search on the main database. Dual writes to Elastic Search. Trusting the payment redirect. Locks with no expiry.

<!-- QUIZ-START -->

---

## Quiz & Flashcards <a id="quiz-and-flashcards"></a>

> Also available as a separate file: [06-ecommerce-amazon-quiz.md](06-ecommerce-amazon-quiz.md). All topics together: [00-all-topics-quiz.md](00-all-topics-quiz.md). Click each item to reveal the answer.

### Flashcards

<details><summary><b>1.</b> What are the five core functional requirements, plus the extra correctness rule?</summary>

Search products, view product details, add items to the cart, check out and pay, and check order status. On top of that, the system must handle limited-stock items without overselling.

</details>

<details><summary><b>2.</b> How does the CAP trade-off change per feature in this design?</summary>

Browsing (search and product pages) picks availability and can be a little stale. Ordering picks consistency, because selling the same last item to two people is not acceptable.

</details>

<details><summary><b>3.</b> How do peak searches compare to peak orders, and what does that tell you?</summary>

About 100K searches per second against roughly 10 orders per second normally (about 100 in sales), so reads beat orders by about 10,000 to 1. The system is read-heavy and search is the hot path.

</details>

<details><summary><b>4.</b> Roughly how big are the catalog, the search index and the yearly order data?</summary>

The catalog is about 500 GB (100M products at ~5 KB), the search index about 300 GB, and orders about 200 GB a year (100M orders at ~2 KB).

</details>

<details><summary><b>5.</b> What does `reserved_qty` mean, and how do you compute available stock?</summary>

`reserved_qty` is stock held for people who are paying right now. Available stock is `qty - reserved_qty`.

</details>

<details><summary><b>6.</b> Why does the checkout API take only a `cartId` instead of product IDs with prices?</summary>

Anyone can edit a request and change a price. With just the `cartId`, the server looks up the current price and stock itself. The user ID also comes from the login token, not the URL or body.

</details>

<details><summary><b>7.</b> Why are products stored in MongoDB?</summary>

Different products have very different attributes (a phone has RAM, a book has an author). A document database handles a free-form `specifications` object without a giant table full of empty columns.

</details>

<details><summary><b>8.</b> Why doesn't adding an item to the cart hold stock?</summary>

Most carts are abandoned (often 60–70%). Holding stock in carts would make popular items look sold out while nobody is buying them.

</details>

<details><summary><b>9.</b> What does the Redis command `SET lock:inventory:{productId} {checkoutSessionId} NX EX 30` do?</summary>

It takes a per-product lock only if no one else holds it (`NX`), and the lock expires by itself after 30 seconds (`EX 30`). This turns away competing checkouts in 1–2 ms before they reach the database.

</details>

<details><summary><b>10.</b> In the great overselling solution, which layer actually guarantees correctness?</summary>

The database transaction (`SELECT ... FOR UPDATE`, or a conditional update). The Redis lock only coordinates and turns people away early.

</details>

<details><summary><b>11.</b> What happens to an order that is never paid?</summary>

A background job finds `PENDING_PAYMENT` orders older than the payment window and releases their reservations. The source uses 15 minutes for normal checkout and 5 minutes for flash sales.

</details>

<details><summary><b>12.</b> What is CDC and how is it used for search?</summary>

Change Data Capture watches the database's change log and replays changes elsewhere. MongoDB changes (via Change Streams) go to Kafka, and an indexer updates Elastic Search within about 1–2 seconds.

</details>

<details><summary><b>13.</b> Why is the Kafka CDC topic partitioned by `productId`?</summary>

So all updates to the same product land in the same partition and are applied in order.

</details>

<details><summary><b>14.</b> What are the cache TTLs used in the design?</summary>

Search results 10 minutes, product details 30 minutes, inventory counts 5 minutes, and carts 7 days.

</details>

<details><summary><b>15.</b> What is an idempotency key, and which one is used for payments?</summary>

A unique ID sent with a request so that repeating it has no extra effect. The design uses the `orderId`, so calling the gateway twice returns the same payment.

</details>

<details><summary><b>16.</b> Why is the webhook, not the browser redirect, the proof of payment?</summary>

The redirect can be faked or never arrive if the user closes the tab. The webhook is a signed server-to-server call from the gateway, and the gateway retries it until we return 200.

</details>

<details><summary><b>17.</b> What does the nightly reconciliation job do?</summary>

It compares our Payment DB with the gateway's records and flags mismatches for a human, for example a payment that is paid at the gateway but still `PENDING_PAYMENT` with us.

</details>

<details><summary><b>18.</b> What are the main order statuses, in order?</summary>

`PENDING_PAYMENT`, `PAYMENT_CONFIRMED`, `PROCESSING`, `SHIPPED`, `OUT_FOR_DELIVERY`, `DELIVERED`. Side exits are `PAYMENT_FAILED`, `PAYMENT_TIMEOUT` and `CANCELLED`.

</details>

<details><summary><b>19.</b> How is a guest cart handled?</summary>

Keep it in Redis keyed by a session ID with a 24-hour TTL. When the user logs in, move its items into their real cart.

</details>

<details><summary><b>20.</b> What separates a Staff+ answer from a Senior answer?</summary>

Senior goes deep on at least two of overselling, CDC search sync and idempotent payments. Staff+ goes deep on three or more, including flash sales and event flow, raises issues like dual writes, webhook replays and hot rows unprompted, and covers operations like consumer lag and reconciliation.

</details>

### Quiz

**1. Two users tap "Place order" for the last unit at the same moment. Why does the "check, then write" approach oversell?**

- A) Redis locks expire too early
- B) Both requests read `qty = 1` before either writes, so both think they won
- C) The payment gateway charges both cards twice
- D) Elastic Search shows stale stock counts

<details><summary>Answer</summary>

**B.** It is a classic race condition: both reads happen before any write. Elastic Search staleness (D) affects browsing, not the checkout decision.

</details>

**2. What is the main weakness of the "good" overselling solution using `SELECT ... FOR UPDATE` alone?**

- A) It can still oversell under load
- B) It cannot reserve stock
- C) Postgres does not support row locks
- D) Every checkout for a hot product queues on the same row, so the database becomes the bottleneck

<details><summary>Answer</summary>

**D.** It is correct but hundreds of connections wait on one locked row during a spike. It does not oversell (A), which is why it counts as "good".

</details>

**3. Why does checkout reserve stock instead of deducting `qty` right away?**

- A) Payment might still fail, so stock is only deducted after the payment webhook succeeds
- B) Deducting is slower than reserving in Postgres
- C) Reservations make search results more accurate
- D) The cart already deducted the stock

<details><summary>Answer</summary>

**A.** Reserving lets abandoned or failed payments simply give stock back. The cart never holds stock (D), so that cannot be the reason.

</details>

**4. In the refined design, when is the Redis lock released?**

- A) After the payment webhook confirms success
- B) After 1 minute, always
- C) As soon as stock is reserved and the order is created as `PENDING_PAYMENT`
- D) When the user closes the payment page

<details><summary>Answer</summary>

**C.** Once `reserved_qty` protects the stock, the lock can be released so the next buyer gets through fast. Holding it until payment with a 1-minute TTL (A, B) was the original whiteboard version.

</details>

**5. Interviewer asks: "What if a lost Redis lock lets two checkouts in at once?" Best answer?**

- A) Increase the lock TTL to 5 minutes
- B) Make the reservation a single conditional update: `... WHERE qty - reserved_qty >= :n`, where 0 rows updated means out of stock
- C) Add a second Redis lock
- D) Trust Redis, it never loses locks

<details><summary>Answer</summary>

**B.** The lock coordinates but the database decides, so an atomic conditional update cannot oversell. A longer TTL (A) just leaves products stuck longer after a crash.

</details>

**6. A cart has two products, and another cart has the same two. How do you avoid deadlock while taking Redis locks?**

- A) Always lock products in the same order, for example sorted by `productId`
- B) Lock only the first product in the cart
- C) Use one global lock for all products
- D) Remove the TTL from locks

<details><summary>Answer</summary>

**A.** A consistent order means two carts can't each hold one lock and wait for the other. A global lock (C) would serialize every checkout in the system.

</details>

**7. Why is the "good" search solution (Product Svc dual-writes to MongoDB and Elastic Search) not great?**

- A) Elastic Search cannot do full-text search
- B) It makes search too consistent
- C) MongoDB cannot store product data
- D) The two writes can't share a transaction, so a failed Elastic Search write leaves search silently wrong

<details><summary>Answer</summary>

**D.** Dual writes drift without anyone noticing and tie the Product Svc to search. Elastic Search is fine for search (A); the problem is how it is fed.

</details>

**8. Which is NOT a benefit of keeping Elastic Search in sync through CDC and Kafka?**

- A) Products still save if Elastic Search is down
- B) The index can be rebuilt by replaying the topic
- C) Search becomes strongly consistent with the catalog
- D) The same change events can invalidate caches

<details><summary>Answer</summary>

**C.** CDC makes search eventually consistent, about 1–2 seconds behind. Fault tolerance, replay and reuse (A, B, D) are all listed benefits.

</details>

**9. A seller lowers a price. With the great caching approach, how does the product page get the new price quickly?**

- A) The `product.updated` CDC event removes or refreshes the cached entry, and the TTL is only a safety net
- B) Wait for the 30-minute TTL to expire
- C) Disable caching for product pages
- D) The client polls MongoDB directly

<details><summary>Answer</summary>

**A.** Event-driven invalidation keeps caches fresh, and the TTL covers lost events. Waiting for the TTL (B) is the "good" solution's weakness.

</details>

**10. Our call to the payment gateway times out. What does the "bad" solution get wrong by simply retrying?**

- A) Nothing, retries are always safe
- B) A timeout doesn't mean the charge failed, so a retry can charge the card twice
- C) The gateway blocks all retries
- D) It releases the stock reservation too early

<details><summary>Answer</summary>

**B.** Without an idempotency key, a retry may create a second charge. Retries are only safe (A) when the same key makes the repeat a no-op.

</details>

**11. The gateway sends the same "payment succeeded" webhook twice. How does the great solution avoid deducting stock twice?**

- A) The `UNIQUE` constraint on `payments.order_id` alone handles it
- B) It ignores all webhooks and trusts the redirect
- C) It sends two confirmation emails and refunds one
- D) It updates the payment only `WHERE status = 'PENDING'`; zero rows changed means already handled, so it returns 200

<details><summary>Answer</summary>

**D.** The conditional update makes the handler idempotent inside one transaction with order, stock and cart changes. The unique constraint (A) protects against two payment rows, not against reprocessing the same webhook.

</details>

**12. The service crashes after committing the payment transaction but before publishing `payment.success` to Kafka. What is the usual fix?**

- A) Publish to Kafka before the transaction
- B) Retry the whole checkout
- C) A transactional outbox: write the event to an outbox table in the same transaction and publish it from a separate process
- D) Rely on the nightly reconciliation only

<details><summary>Answer</summary>

**C.** The outbox makes the event part of the same commit, so it can't be lost. Publishing first (A) can announce a payment that then fails to commit.

</details>

**13. Why is "Payment Svc calls order, inventory, notification and warehouse services one by one" a bad design?**

- A) The slowest or broken service decides checkout speed, and every new consumer means changing the Payment Svc
- B) Synchronous calls can't carry order IDs
- C) Kafka is cheaper than HTTP
- D) Notifications must be sent before payment

<details><summary>Answer</summary>

**A.** Tight coupling makes checkout slow and fragile. Publishing events lets each service react at its own pace through its own consumer group; cost (C) is not the argument.

</details>

**14. During a flash sale, why pre-create one inventory row per unit and use `FOR UPDATE SKIP LOCKED`?**

- A) It makes the Redis counter unnecessary
- B) Buyers skip rows already locked and grab the next free unit, so nobody waits on one hot row
- C) It lets the same unit be sold twice faster
- D) It removes the need for payment

<details><summary>Answer</summary>

**B.** Spreading stock across rows removes the single hot-row bottleneck. The Redis `DECR` counter (A) is still used to answer "sold out" fast without touching the database.

</details>

**15. Interviewer asks: "Why not just autoscale for the noon flash sale?" Best answer?**

- A) Autoscaling is free, so it is always enough
- B) Autoscaling replaces the need for rate limiting
- C) Autoscaling fixes hot inventory rows
- D) Autoscaling is too slow for a spike that arrives in one second, and the payment gateway has its own rate limit, so you need a waiting room, a Redis counter and a checkout queue

<details><summary>Answer</summary>

**D.** The great solution controls flow at every step instead of hoping capacity appears. More servers don't fix one hot row (C) or the gateway's ~1,000 requests per second limit.

</details>

<!-- QUIZ-END -->
