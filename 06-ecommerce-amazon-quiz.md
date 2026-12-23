# Design an E-commerce Platform (Amazon): Quiz & Flashcards

> Test yourself on [06-ecommerce-amazon-detailed.md](06-ecommerce-amazon-detailed.md). Click each item to reveal the answer.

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
