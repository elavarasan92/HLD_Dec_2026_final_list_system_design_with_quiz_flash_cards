# Design an E-commerce Platform (Amazon)

> Based on the [Interview With Bunny e-commerce breakdown](https://www.interviewwithbunny.com/systemdesign/03) and the [video walkthrough](https://youtu.be/-wJuExkI97s). Short version: [06-ecommerce-amazon-recap.md](06-ecommerce-amazon-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Medium

---

## Understanding the Problem

**What is Amazon?** Amazon (or Flipkart) is an online store. People search for things like phones, laptops, books, watches or shoes, look at the details, add them to a cart, pay, and then track the order until it arrives.

Everything goes through one backend that serves the **web** and **mobile apps**.

### Functional Requirements

Start by agreeing on what we're building. These are the "Users should be able to..." statements. Keep the list short and park everything else "below the line".

**Core requirements**

1. Users should be able to search for products by title or name.
2. Users should be able to view a product's details: description, images, available quantity and reviews.
3. Users should be able to pick a quantity and add the item to their cart.
4. Users should be able to check out and pay.
5. Users should be able to check the status of their order.
6. The system should handle purchases of items with **limited stock**, so we never sell more than we have.

The last one reads like a feature, but it's really a correctness rule on top of checkout. We'll build it into the checkout flow and then spend a whole deep dive on it.

**Below the line (out of scope)**

- Writing reviews and ratings (we only show them).
- Sellers listing products and managing their catalog.
- Recommendations and personalisation.
- Returns and refunds.
- Warehouse picking and delivery routing.

*(extra)* Good clarifying questions to ask up front:

- Do we sell our own stock, or is it a marketplace with many sellers? Assume our own stock for now.
- Do we need guest checkout? Assume users are logged in, and treat guest carts as a follow-up.
- Are flash sales in scope? Not in the first pass, but be ready to discuss them.

### Non-Functional Requirements

These are the "The system should..." statements. They're what drive the deep dives later.

**Core requirements**

1. The system should give **low-latency search**: under 500 ms, including filters.
2. The system should be **highly available for browsing** (search and product pages) and **strongly consistent for placing orders**. Seeing a price that's a second old is fine. Selling the same last item to two people is not.
3. The system should never **oversell** limited stock. Inventory updates need strong consistency.
4. The system should charge each order **exactly once**, even when requests are retried.
5. The system should handle **10M monthly active users**, **100M+ products** and **100K searches per second** at peak sales events.

**Below the line (out of scope)**

- Security, fraud detection and GDPR.
- Monitoring, logging and alerting.
- CI/CD and zero-downtime deploys.

A good line to say out loud: "This is a CAP trade-off that changes per feature. Browsing picks availability. Ordering picks consistency."

### Back-of-the-envelope numbers

You don't need to be exact. The point is to see where the pressure is.

- **10 orders per second** on a normal day, around **100 per second** during sales. That's small.
- **100K searches per second** at peak. That's about **10,000 times** more reads than orders. This is a read-heavy system, and search is the hot path.
- **100M products at ~5 KB each is ~500 GB** of catalog data. The search index is around **300 GB**.
- **100M orders a year at ~2 KB is ~200 GB a year**, which is why we'll partition orders by month later.
- About **50K–100K users online** at a normal time, and up to **1M** during a big sale.

So we have two very different problems. A huge amount of browsing that has to be fast and can be a little stale, and a small amount of checkout and payment that has to be exactly right.

---

## The Set Up

### Planning the Approach

We'll build the design one functional requirement at a time. Once the basic flow works, we'll use the non-functional requirements to pick the deep dives.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

### Core Entities

A short list is enough to start.

1. **User**: a customer. Name, email, password hash, a list of addresses and saved payment methods.
2. **Product**: something we sell. Title, category, price, currency, description, images and quantity. Different kinds of products have very different attributes (a phone has RAM, a book has an author).
3. **Cart**: what a user plans to buy. It belongs to a user and holds items, each with a product, quantity, price and currency.
4. **Order**: a confirmed purchase. The user, the items, the total and a status.
5. **Checkout**: the flow that turns a cart into a paid order. It tracks stock checks and payment along the way.

Two more show up once we design the flow: **Inventory** (how much stock we really have) and **Payment** (the record of a charge).

#### Data model

If the interviewer wants columns, this is a reasonable starting point. Notice that each service gets the database that suits it. We'll explain why in Deep Dive 7.

```text
users      (MySQL)      user_id, name, email UNIQUE, password_hash, addresses JSON
products   (MongoDB)    product_id, title, category, price, qty, currency,
                        description, images[], specifications{ ... }
carts      (Postgres)   cart_id, user_id
cart_items (Postgres)   cart_id, product_id, qty, price, currency
                        PRIMARY KEY (cart_id, product_id)
inventory  (Postgres)   product_id PK, qty, reserved_qty, warehouse_id, last_updated
orders     (MySQL)      order_id, user_id, items JSON, total, status,
                        payment_id, shipping_address JSON, created_at INDEXED
payments                payment_id PK (from gateway), order_id UNIQUE,
                        amount, status, timestamp
```

A few details that pay off later:

- `inventory.reserved_qty` holds stock for people who are in the middle of paying. Available stock is `qty - reserved_qty`.
- `payments.order_id` is unique, so one order can never have two successful payments.
- `products.specifications` is a free-form object. That's the reason we use a document database for products.

### API

**Search products.** Returns a page of lightweight product results, not full details.

```text
GET /v1/product/search?q={searchTerm}&category=&priceMax=&sortBy=&page= -> List<ProductSummary>
```

**View a product.** Returns the full product, including images, available quantity and a review summary.

```text
GET /v1/product/{productId} -> Product
```

**Manage the cart.** Add an item, read the cart, change a quantity or remove an item.

```text
POST   /v1/cart/add                          -> cartId
Body: { productId, qty }
GET    /v1/cart/{userId}                     -> Cart
PATCH  /v1/cart/{cartId}/items/{productId}   -> Cart
Body: { qty }
DELETE /v1/cart/{cartId}/items/{productId}   -> Cart
```

**Check out.** Turns the cart into an order. Stock is checked and held here.

```text
POST /v1/checkout -> orderId
Body: { cartId, shippingAddressId, paymentMethodId }
```

**Pay.** Starts payment for an order.

```text
POST /v1/payment -> paymentUrl
Body: { orderId }
```

**Order status.**

```text
GET /v1/status/{orderId} -> OrderStatus
```

The payment provider also calls us back when a payment finishes. That's a server-to-server webhook, not something the app calls.

```text
POST /webhooks/payment
Body: { orderId, paymentId, status, amount }   (signed by the gateway)
```

> **Don't trust the client.** The original whiteboard sends "all product ids with qty and price" to checkout. Be careful with that. Anyone can edit a request and change a price. The safer version sends just the `cartId`, and the server looks up the current price and stock itself. The same goes for `userId`: it should come from the login token, not the URL or body.

*(extra)* With that rule, `GET /v1/cart/{userId}` can simply become `GET /v1/cart`, with the user taken from the token.

---

## High-Level Design

We'll build this up one requirement at a time.

### 1) Users can search for products

The user types "laptop" and expects useful results in well under a second, with filters for category and price. A normal database is bad at this kind of fuzzy, ranked text search, so we'll use a search engine from day one.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Clients<br/>(Web / iOS / Android)"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    SS["Search Svc<br/>- Handles product search<br/>- Filters, sorting, pagination"]
    ES[("Elastic Search<br/>- Product index<br/>- full-text + filters")]
    subgraph PDB["Product DB - MongoDB (DocumentDB)"]
        PRODUCT["Product<br/>- productId<br/>- title<br/>- category<br/>- price<br/>- qty<br/>- currency"]
    end
    C --> GW
    GW -->|"searchProducts()"| SS
    SS -->|"query"| ES
    PDB -.->|"CDC (Change Data Capture)"| ES
```

The components we need:

1. **Clients**: the website and mobile apps.
2. **API Gateway**: the single front door. It handles authentication, rate limiting and routes each request to the right service.
3. **Search Svc**: turns the user's text and filters into a search query and returns one page of results.
4. **Elastic Search**: a search engine built for full-text search. It understands relevance, typos, synonyms and filters.
5. **Product DB**: the real home of product data. Elastic Search is a copy that's kept in sync using **CDC** (Change Data Capture), which means "watch the database for changes and replay them somewhere else". We'll cover how in Deep Dive 2.

How it works:

1. The user searches. The client calls `GET /v1/product/search?q=laptop`.
2. The API Gateway authenticates, rate-limits and forwards to the Search Svc.
3. The Search Svc builds a query: text match on title and description, plus filters like category and price.
4. Elastic Search returns the best matches. We send back about 20 lightweight results per page.

### 2) Users can view a product's details

When the user taps a result, we need the full product: description, all images, how many are in stock and the review summary.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Clients<br/>(Web / iOS / Android)"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    SS["Search Svc"]
    ES[("Elastic Search")]
    PS["Product Svc<br/>- Handles product details<br/>- CRUD on products"]
    S3[("S3<br/>- Product images")]
    CDN["CDN<br/>- Serves images close to users"]
    subgraph PDB["Product DB - MongoDB (DocumentDB)"]
        PRODUCT["Product<br/>- productId<br/>- title<br/>- category<br/>- price<br/>- qty<br/>- currency<br/>- description<br/>- images[]<br/>- specifications"]
    end
    C --> GW
    GW -->|"searchProducts()"| SS
    GW -->|"getProduct()"| PS
    SS --> ES
    PS -->|"findOne(productId)"| PDB
    PDB -.->|"CDC"| ES
    S3 --> CDN
    C -.->|"load images"| CDN
```

New pieces:

1. **Product Svc**: reads and writes product documents.
2. **Product DB (MongoDB)**: a document database. A phone, a book and a T-shirt can each have their own fields without us designing a giant table full of empty columns.
3. **S3**: object storage for product images. The product document only stores the image URLs.
4. **CDN**: caches images at edge servers near users, so pictures load fast anywhere.

How it works:

1. The client calls `GET /v1/product/{productId}`.
2. The gateway forwards to the Product Svc.
3. The Product Svc loads the product document from MongoDB. It includes the description, specs, image URLs, quantity and a review summary (average rating and count).
4. The client shows the page and loads the images straight from the CDN.

Full reviews live in a separate Reviews DB and are fetched only when the user scrolls to them.

### 3) Users can add items to their cart

The cart has to survive closing the app and show up on every device the user owns. So it lives in a database, tied to the user.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Clients<br/>(Web / iOS / Android)"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    SS["Search Svc"]
    PS["Product Svc"]
    CS["Cart Svc<br/>- Add / update / remove items<br/>- Get cart"]
    ES[("Elastic Search")]
    PDB[("Product DB<br/>MongoDB")]
    subgraph CDB["Cart DB - Postgres"]
        CART["Cart<br/>- cartId<br/>- userId<br/>- Items (productId, qty,<br/>price, currency)"]
    end
    C --> GW
    GW --> SS
    GW --> PS
    GW -->|"addToCart()<br/>getCart()"| CS
    SS --> ES
    PS --> PDB
    CS -->|"upsert item"| CDB
```

New pieces:

1. **Cart Svc**: owns the cart. Add, update, remove and read.
2. **Cart DB (Postgres)**: a relational database. A user has one cart, a cart has many items. Postgres gives us transactions and simple joins for that.

How it works:

1. The user picks a quantity and taps "Add to cart". The client calls `POST /v1/cart/add`.
2. The Cart Svc checks that the product exists and has enough stock. (It asks the Inventory Svc, which we add in the next step.)
3. It upserts the line item. If the product is already in the cart, the quantity goes up instead of creating a second row.

```sql
INSERT INTO cart_items (cart_id, product_id, qty, price, currency)
VALUES (:cartId, :productId, 2, 899, 'USD')
ON CONFLICT (cart_id, product_id) DO UPDATE SET qty = cart_items.qty + 2;
```

4. `GET /v1/cart` reads the user's items back.

Adding to the cart does **not** hold stock. Lots of carts are abandoned (often 60–70%), so holding stock here would lock up products nobody buys.

### 4) Users can check out and pay, without overselling

This is the critical step. It also covers our limited-stock requirement. We need four things to happen in order: check stock, hold it, create the order, and take payment.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Clients<br/>(Web / iOS / Android)"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    US["User Svc<br/>- Profiles, addresses"]
    CS["Cart Svc"]
    CO["Checkout<br/>- Orchestrates stock check,<br/>order creation and payment"]
    LOCK[("Redis Lock<br/>- acquire lock on<br/>items in cart")]
    IS["Inventory Svc<br/>- Check and reserve stock"]
    PAY["Payment Svc<br/>- Creates payments<br/>- Handles webhooks"]
    PG["Payment Gateway<br/>(Stripe / Razorpay)"]
    UDB[("User DB<br/>MySQL")]
    CDB[("Cart DB<br/>Postgres")]
    subgraph IDB["Inventory DB - Postgres (qty source of truth)"]
        INV["Inventory<br/>- productId (indexed)<br/>- qty<br/>- reservedQty<br/>- warehouseId"]
    end
    subgraph ODB["Order DB - MySQL"]
        ORDER["Order<br/>- orderId<br/>- userId<br/>- Items (productId, qty,<br/>price, currency)<br/>- total<br/>- status"]
    end
    subgraph PAYDB["Payment DB"]
        PAYMENT["Payment<br/>- paymentId<br/>- orderId<br/>- timestamp<br/>- status<br/>- amount"]
    end
    C --> GW
    GW --> US
    GW --> CS
    GW -->|"checkout()<br/>pay()"| CO
    US --> UDB
    CS --> CDB
    CO -->|"read cart"| CS
    CO -->|"acquire lock on items"| LOCK
    CO -->|"check the stock availability<br/>before checkout"| IS
    IS --> IDB
    CO -->|"create order<br/>PENDING_PAYMENT"| ODB
    CO -->|"1. Make Payment"| PAY
    PAY --> PG
    PG -.->|"webhook: payment result"| PAY
    PAY --> PAYDB
```

New pieces:

1. **User Svc / User DB (MySQL)**: user profiles and addresses. Checkout reads the shipping address from here.
2. **Checkout**: the orchestrator. It doesn't own much data. It calls the other services in the right order.
3. **Redis Lock**: a short-lived lock per product, so two people can't grab the last unit at the same moment.
4. **Inventory Svc / Inventory DB (Postgres)**: the **source of truth for quantity**. It tracks `qty` and `reserved_qty` per product, indexed on `productId`.
5. **Order DB (MySQL)**: orders and their status.
6. **Payment Svc / Payment DB**: talks to the payment provider and records every payment.
7. **Payment Gateway**: a third party like Stripe or Razorpay that actually charges the card.

How it works:

1. The user taps "Place order". The client calls `POST /v1/checkout` with the `cartId`.
2. Checkout reads the cart items and the current prices. It doesn't trust prices from the client.
3. For each product, it takes a Redis lock, then asks the Inventory Svc whether `qty - reserved_qty` covers what the user wants.
4. If everything is in stock, the Inventory Svc **reserves** it by adding to `reserved_qty`. Nothing is subtracted from `qty` yet, because payment might still fail.
5. Checkout creates the order with status `PENDING_PAYMENT`, releases the locks, and returns the `orderId`.
6. The client calls `POST /v1/payment`. The Payment Svc creates a payment with the gateway and returns a payment page URL.
7. The user pays on the gateway's page. The gateway then calls our webhook with the result.
8. On success, the Payment Svc records the payment, marks the order `PAYMENT_CONFIRMED`, and the stock is actually deducted (`qty` and `reserved_qty` both go down). The cart is cleared.
9. On failure or timeout, the reservation is released and the order is marked failed.

That reserve-then-deduct pattern is the heart of the design. We'll dig into the locking in Deep Dive 1 and the payment side in Deep Dive 4.

### 5) Users can check their order status

After payment, a lot happens that the user cares about: the warehouse packs the order, it ships, it's out for delivery, it arrives. Each of those changes the order status, and the user wants to see it and get notified.

We could have the Payment Svc call the order, inventory and notification services one by one. That gets slow and fragile. Instead we publish **events** to Kafka and let each service react on its own. This diagram shows only the parts that change.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Clients<br/>(Web / iOS / Android)"]
    GW["API Gateway<br/>- authentication<br/>- rate limiting<br/>- routing"]
    OSS["Order Status Svc<br/>- Returns order status<br/>and history"]
    PAY["Payment Svc"]
    WH["Warehouse / Delivery partner<br/>- ships and delivers orders"]
    K[["Kafka<br/>- payment.success<br/>- order.shipped<br/>- order.delivered"]]
    IS["Inventory Svc"]
    CON["Consumer<br/>- Updates order status"]
    NS["Notification System<br/>- email / SMS / push"]
    PAYDB[("Payment DB")]
    IDB[("Inventory DB<br/>Postgres")]
    subgraph ODB["Order DB - MySQL"]
        ORDER["Order<br/>- orderId<br/>- userId<br/>- items<br/>- total<br/>- status"]
    end
    C --> GW
    GW -->|"getOrderStatus()"| OSS
    OSS --> ODB
    PAY -->|"update payment status"| K
    WH -->|"order.shipped"| K
    K -->|"update payment info"| PAYDB
    K -->|"update stock"| IS
    IS --> IDB
    K --> CON
    CON -->|"update status"| ODB
    CON --> NS
```

New pieces:

1. **Kafka**: an event log. Services publish facts like "payment succeeded" and anyone interested reads them.
2. **Consumer**: reads order events and updates the order status in the Order DB.
3. **Order Status Svc**: answers "where is my order?".
4. **Notification System**: sends emails, SMS and push notifications for each status change.

How it works:

1. Payment succeeds. The Payment Svc publishes `payment.success` to Kafka.
2. The Inventory Svc reads it and deducts the reserved stock. The Payment DB record is updated. The Consumer marks the order `PAYMENT_CONFIRMED` and triggers an "Order confirmed" notification.
3. Later, the warehouse ships the order and publishes `order.shipped`. The delivery partner publishes `order.out_for_delivery` and `order.delivered`.
4. Each event moves the order forward and sends a notification.
5. When the user opens the order page, the client calls `GET /v1/status/{orderId}`. The Order Status Svc reads the current status, tracking ID, estimated delivery and history from the Order DB.

This design covers every functional requirement. It works, but it has weak spots at scale: hot items at checkout, keeping search in sync, read load on product pages, double charges, and sales spikes. That's what the deep dives fix.

---

## Potential Deep Dives

### 1) How do we prevent overselling when many people buy the last item?

This is the question interviewers almost always ask. Picture a product with **one** unit left. Users A and B both tap "Place order" at the same moment.

#### Bad solution: check, then write

**Approach.** Read the stock. If there's enough, create the order and subtract the quantity.

```text
qty = SELECT qty FROM inventory WHERE product_id = :id   -- both A and B read 1
if qty >= 1: create order, set qty = qty - 1              -- both succeed
```

**Challenges.** Both requests read `qty = 1` before either one writes. Both think they won. We sell two units we don't have. This is a classic race condition, and it gets more likely exactly when it hurts most: popular items during sales.

#### Good solution: lock the row in the database

**Approach.** Do the check and the update inside one transaction, and lock the inventory row while we do it. `SELECT ... FOR UPDATE` makes the second request wait until the first one finishes.

```sql
BEGIN;
SELECT qty, reserved_qty FROM inventory WHERE product_id = :id FOR UPDATE;
-- if qty - reserved_qty >= :wanted
UPDATE inventory SET reserved_qty = reserved_qty + :wanted WHERE product_id = :id;
COMMIT;
```

We also **reserve** instead of subtracting. `reserved_qty` means "these units are held for people who are paying right now". Available stock is `qty - reserved_qty`. For example, `qty = 10, reserved_qty = 3` means 10 in the warehouse, 3 in someone's checkout, and 7 we can still sell. The real subtraction only happens after payment succeeds.

**Challenges.** Correct, but every checkout for a hot product queues up on the same database row. Under a spike, hundreds of connections sit waiting on that lock, and the database becomes the bottleneck.

#### Great solution: Redis lock in front, database lock behind, and reserve until paid

**Approach.** Combine three layers. Each one does a different job.

1. **Redis lock first.** Before touching the database, Checkout takes a lock per product with a TTL (time to live, after which it expires by itself):

   ```text
   SET lock:inventory:{productId} {checkoutSessionId} NX EX 30
   ```

   `NX` means "only if no one else holds it". This takes 1–2 ms and turns away competing requests early, so they never pile up inside the database. If any product in the cart is already locked, we release the locks we got and either retry shortly or tell the user someone else is checking out that item.

2. **Database lock second.** With the Redis lock held, we run the `SELECT ... FOR UPDATE` check from the good solution. Redis is fast, but the database transaction is what actually guarantees correctness.

3. **Reserve, don't deduct.** We bump `reserved_qty`, create the order as `PENDING_PAYMENT`, and release the Redis locks. When the payment webhook says "success", we do the real deduction. If payment fails, we just give the reservation back.

   ```sql
   -- payment succeeded
   UPDATE inventory SET qty = qty - :n, reserved_qty = reserved_qty - :n WHERE product_id = :id;
   -- payment failed or timed out
   UPDATE inventory SET reserved_qty = reserved_qty - :n WHERE product_id = :id;
   ```

Back to A and B. A gets the Redis lock. B's lock attempt fails and B waits. A reserves the unit (`reserved_qty = 1`) and releases the lock. B now gets the lock, sees `qty - reserved_qty = 0`, and is told "Out of stock". No overselling.

What if a server crashes while holding a lock? The Redis lock simply expires after 30 seconds, so nothing stays stuck. What if the user never pays? A background job finds `PENDING_PAYMENT` orders older than the payment window and releases their reservations. (The source uses 15 minutes for normal checkout and 5 minutes for flash sales.)

A note on the whiteboard: there, the lock is held until payment succeeds, with a TTL of 1 minute. The refined version releases the lock as soon as stock is reserved, because `reserved_qty` now protects the stock. That keeps the lock short and lets the next buyer through quickly.

**Challenges.** Two moving parts (Redis and the database) instead of one, and a cleanup job for expired reservations. A single very hot product still handles its checkouts one at a time. That's fine on a normal day, but for flash sales we need something more (Deep Dive 6).

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CO["Checkout<br/>- Orchestrates the order"]
    LOCK[("Redis Lock<br/>- lock:inventory:productId<br/>- TTL 30s")]
    IS["Inventory Svc<br/>- SELECT ... FOR UPDATE<br/>- reserve stock"]
    JOB["Reservation expiry job<br/>- releases unpaid holds"]
    subgraph IDB["Inventory DB - Postgres"]
        INV["Inventory<br/>- productId<br/>- qty<br/>- reservedQty"]
    end
    CO -->|"1. acquire lock on items"| LOCK
    CO -->|"2. check and reserve"| IS
    IS --> IDB
    CO -->|"3. release lock"| LOCK
    JOB -->|"release expired reservations"| IDB
```

*(extra)* **The lock coordinates, but the database decides.** You can make the reservation itself atomic, so even a lost Redis lock can't cause overselling:

```sql
UPDATE inventory
   SET reserved_qty = reserved_qty + :n
 WHERE product_id = :id AND qty - reserved_qty >= :n;   -- 0 rows updated = out of stock
```

*(extra)* When a cart has several items, always lock products in the same order (for example, sorted by `productId`). Otherwise two carts with the same two items can each hold one lock and wait forever for the other.

### 2) How do we make search fast and keep it in sync with the catalog?

Search has to answer in under 500 ms at 100K queries per second, and it has to understand things like "laptop under 1000 in electronics, best rated first".

#### Bad solution: query the product database directly

**Approach.** Run a `LIKE '%laptop%'` query, or a basic text index, on the Product DB.

**Challenges.** Databases are bad at ranked text search. There's no relevance scoring, no typo tolerance, no synonyms ("notebook" should find laptops) and no filter counts for the sidebar. And 100K queries per second against the same database that holds the catalog would crush it.

#### Good solution: Elastic Search, written to by the Product Svc

**Approach.** Add Elastic Search, which is built for this. Whenever the Product Svc saves a product to MongoDB, it also writes it to Elastic Search. This is called a **dual write**.

**Challenges.** Two writes that can't share one transaction. If the MongoDB write works and the Elastic Search write fails, search shows the wrong price or misses the product, and nobody notices. The Product Svc also has to know how search works, which ties together two things that should be separate.

#### Great solution: Elastic Search kept in sync with CDC, plus a cache for hot queries

**Approach.** The Product Svc only writes to MongoDB. A **CDC pipeline** watches MongoDB's change log (its oplog, through Change Streams) and publishes each change to Kafka. An indexer consumer reads those events and updates Elastic Search. Changes show up in search within about **1–2 seconds**.

Why this is better:

- **Decoupled.** The Product Svc doesn't know Elastic Search exists.
- **Fault tolerant.** If Elastic Search is down, products still save. The indexer catches up later from Kafka.
- **Replayable.** We can rebuild the whole index by replaying the topic.
- **Reusable.** The same change events also invalidate caches and feed analytics.

A few details that make it work:

- Partition the Kafka topic by `productId`, so updates to the same product are applied in order.
- Index in bulk (for example, every ~2 seconds) instead of one document at a time.
- Failed events go to a dead letter queue (a side queue for messages we couldn't process) and get retried.
- For the very first load, bulk-copy every product into Elastic Search, then turn CDC on.

Stock matters for search too, because we don't want to show sold-out items. The whiteboard has a second CDC stream for that: changes in the Inventory DB flow through **Sync Kafka** to the product data, which then flows on to Elastic Search.

On the query side, Elastic Search gives us everything the bad solution lacked:

```json
{
  "query": {
    "bool": {
      "must":   [ { "multi_match": { "query": "laptop", "fields": ["title^3", "description", "brand"] } } ],
      "filter": [ { "term": { "category": "electronics" } },
                  { "range": { "price": { "lte": 1000 } } },
                  { "range": { "qty": { "gt": 0 } } } ]
    }
  },
  "sort": [ { "rating": "desc" } ],
  "from": 0, "size": 20
}
```

- `title^3` means a match in the title counts three times as much as one in the description.
- **Facets** (aggregations) return counts like "Electronics (5,000)" for the filter sidebar.
- **Autocomplete** uses an edge n-gram index (it stores the beginnings of words, like "lap" and "lapt") and is called as the user types, debounced to ~300 ms.
- **Synonyms** map "laptop", "notebook" and "portable computer" together.

Finally, many people run the same searches. We cache popular results in Redis with a key built from `hash(query + filters + sort)` and a **10-minute TTL**. The source estimates 60–70% of searches can be served from this cache. The cluster itself is sized at around 10 nodes, with 5 primary shards and 1 replica each.

**Challenges.** Search is now **eventually consistent**: a price change can take a second or two to appear. For browsing that's fine, which is exactly what our non-functional requirements said. Checkout always reads the real price and stock, so nobody is charged the wrong amount. We do need to watch consumer lag and alert if the indexer falls behind.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    PS["Product Svc<br/>- Writes products"]
    PDB[("Product DB<br/>MongoDB")]
    IDB[("Inventory DB<br/>Postgres")]
    SK[["Sync Kafka<br/>- product.updated<br/>- inventory.updated"]]
    IDX["ES Indexer<br/>- bulk index every ~2s"]
    ES[("Elastic Search<br/>- Product index")]
    SS["Search Svc"]
    RC[("Redis<br/>- Hot search results<br/>- TTL 10 min")]
    PS --> PDB
    PDB -.->|"CDC"| SK
    IDB -.->|"CDC"| SK
    SK --> IDX
    IDX --> ES
    SS -->|"1. check cache"| RC
    SS -->|"2. on miss, query"| ES
```

### 3) How do we keep product pages and carts fast under heavy reads?

Product pages and carts are read far more than they're written. Someone views a product many times before buying, and opens their cart over and over.

#### Bad solution: every read goes to the database

**Approach.** Each page view queries MongoDB, each cart view queries Postgres, and images are served from our own servers.

**Challenges.** The databases spend all their time on repeated reads of the same popular products. Images are large and slow to send from one region to the whole world.

#### Good solution: cache with a TTL

**Approach.** Put a Redis cache in front of each database. On a read, check Redis first. On a miss, read the database and store the result with an expiry time.

- Product details: `product:{productId}`, TTL 30 minutes.
- Cart: a Redis hash `cart:{userId}`, TTL 7 days.
- Stock counts: `inventory:{productId}`, TTL 5 minutes.

**Challenges.** Without anything else, a cached price can be wrong for up to 30 minutes after a seller changes it.

#### Great solution: cache, invalidate on change, and push images to a CDN

**Approach.** Keep the caches, but don't just wait for the TTL. When a product changes, the `product.updated` event (from the same CDC stream as Deep Dive 2) removes or refreshes the cached entry. On the whiteboard, inventory changes flow through CDC to update the stock numbers in Redis too. The TTL becomes a safety net, not the main way data gets fresh.

Images live in **S3** and are served by a **CDN** (like CloudFront). Edge servers keep them for about 24 hours. The source expects a 95% hit rate and under 50 ms load time anywhere in the world.

For the **cart**, Postgres is the source of truth and Redis is a speed layer:

- **Add or update**: write to Postgres, then update the Redis hash.
- **Read**: `HGETALL cart:{userId}`. On a miss, load from Postgres and cache it.
- **Across devices**: the cart is keyed by user, not by browser session, so the phone and laptop see the same cart.
- **Price changed since you added it**: show both ("added at $899, now $799") and let the user decide.
- **At checkout**: always re-check price and stock. The cart is a wish list, not a promise.

**Challenges.** Cache invalidation must be reliable. If an invalidation event is lost, the TTL is our backstop. *(extra)* When a very popular product expires from the cache, thousands of requests can hit the database at once. Letting only one request refill the cache while the rest wait (or briefly serving the old value) avoids this.

### 4) How do we make sure a payment is charged exactly once?

Payments go wrong in boring ways. The user double-taps "Pay". Our call to the gateway times out and we retry. The gateway sends the same webhook twice. Any of these can charge someone twice or ship an order that was never paid.

#### Bad solution: call the gateway and trust the result

**Approach.** Checkout calls the gateway, waits for the answer, and retries if it times out. We treat the browser's redirect back to our site as proof of payment.

**Challenges.** A timeout doesn't mean the charge failed. Retrying can charge the card twice. The redirect can be faked, or never arrive if the user closes the tab.

#### Good solution: an idempotency key per order

**Approach.** An **idempotency key** is a unique ID we send with a request so that repeating it has no extra effect. We use the `orderId`. If we call the gateway twice with the same key, it returns the same payment instead of creating a new one. On our side, the `UNIQUE` constraint on `payments.order_id` stops two payment rows for one order.

**Challenges.** That protects the charge, but not our own processing. If the webhook arrives twice, we might deduct stock twice or send two "Order confirmed" emails.

#### Great solution: idempotent webhook handling, one transaction, then events

**Approach.** Treat the **webhook** as the source of truth, not the redirect, and make our handler safe to run any number of times.

1. **Verify the signature.** The gateway signs each webhook. We check it, so nobody can fake a "payment succeeded" call.
2. **Process it once.** Update the payment only if it's still pending. If zero rows change, this webhook was already handled, so we just return 200.
3. **Do the money and stock changes together.** In one transaction: mark the payment successful, mark the order `PAYMENT_CONFIRMED`, deduct the reserved stock and clear the cart. Either all of it happens or none of it does.
4. **Then publish events** (`payment.success`, `order.confirmed`) for notifications, fulfillment and caches.
5. **Return 200** so the gateway stops retrying.

```sql
BEGIN;
UPDATE payments SET status = 'SUCCESS' WHERE payment_id = :pid AND status = 'PENDING';
-- 0 rows updated: already processed, ROLLBACK and return 200
UPDATE orders SET status = 'PAYMENT_CONFIRMED', payment_id = :pid WHERE order_id = :oid;
UPDATE inventory SET qty = qty - :n, reserved_qty = reserved_qty - :n WHERE product_id = :id;
DELETE FROM cart_items WHERE cart_id = :cartId;
COMMIT;
```

If the payment fails, the `payment.failed` webhook releases the reservation and marks the order `PAYMENT_FAILED`.

A **nightly reconciliation job** compares our Payment DB with the gateway's records. Anything that doesn't match (for example, paid at the gateway but still `PENDING_PAYMENT` here) gets flagged for a human to look at.

**Challenges.** Webhooks can be late or lost, which is why the gateway retries and we reconcile. *(extra)* Publishing to Kafka after the commit can still fail if the service crashes in between. The usual fix is a **transactional outbox**: write the event to an "outbox" table in the same transaction, and have a separate process publish it.

*(extra)* In a real system, the orders, inventory and payments tables may live in different databases, so the single transaction above becomes a short saga (a series of steps, each with an "undo"). The idempotency rules stay the same.

### 5) How do we track order status without tying every service together?

After payment, many teams need to know: inventory, notifications, the warehouse, analytics. Each order also moves through several states over days.

#### Bad solution: call everyone synchronously

**Approach.** When payment succeeds, the Payment Svc calls the order service, then the Inventory Svc, then the Notification System, then the warehouse.

**Challenges.** The slowest service decides how fast checkout feels. If the email service is down, does the payment fail? Every new consumer means changing the Payment Svc.

#### Great solution: event-driven with Kafka

**Approach.** Services publish events and anyone who cares subscribes. The source uses topics like:

| Topic | Who reads it |
|---|---|
| `product.updated` | Search indexer, cache invalidator |
| `order.created` | Inventory Svc, Notification System |
| `payment.success` | Order status consumer, Inventory Svc, Notification System |
| `order.shipped` | Order Status Svc, Notification System, tracking |
| `inventory.updated` | Product Svc, search indexer, Redis cache updater |

Each service has its own **consumer group**, so it reads at its own pace and scales on its own. Every event has an `event_id`, and consumers remember which ones they've handled, so a replayed event isn't processed twice. Events that fail 3 times go to a **dead letter queue** for someone to inspect and replay.

The order moves through `PENDING_PAYMENT`, `PAYMENT_CONFIRMED`, `PROCESSING`, `SHIPPED`, `OUT_FOR_DELIVERY` and `DELIVERED`. Each change is also saved in an `order_status_history` table, so the status page can show a timeline.

**Showing status to the user.** Two options:

- **Polling**: the app calls `GET /v1/status/{orderId}` every 30 seconds. Simple and works everywhere.
- **WebSocket**: when the tracking page is open, the app keeps a connection open. Each status change is published to a Redis Pub/Sub channel for that order, and the server holding the WebSocket forwards it. Updates appear right away.

Use WebSocket when available and polling as the fallback. Push notifications cover the case where the app is closed.

**Challenges.** Events arrive asynchronously, so the order page may lag reality by a moment. Kafka is another system to operate. Consumers must be idempotent, because Kafka can deliver the same event more than once.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    PAY["Payment Svc"]
    WH["Warehouse / Delivery partner"]
    K[["Kafka<br/>- one consumer group per service<br/>- DLQ after 3 retries"]]
    CON["Consumer<br/>- Updates order status"]
    IS["Inventory Svc<br/>- Deducts stock"]
    NS["Notification System<br/>- email / SMS / push"]
    OSS["Order Status Svc"]
    PUB[("Redis Pub/Sub<br/>- order updates channel")]
    ODB[("Order DB<br/>MySQL")]
    C["Clients<br/>(tracking page)"]
    PAY -->|"payment.success"| K
    WH -->|"order.shipped<br/>order.delivered"| K
    K --> CON
    K --> IS
    K --> NS
    CON --> ODB
    CON -->|"publish change"| PUB
    PUB --> OSS
    OSS -.->|"WebSocket or polling"| C
```

### 6) How do we survive a flash sale (100K orders in a minute)?

A sale starts at noon. A million people are waiting. There are 1,000 units. Without care, everyone hits checkout at once, the inventory row is locked solid, the database runs out of connections, the payment gateway starts rejecting us, and users see errors.

#### Bad solution: let everyone in

**Approach.** Treat it like any other day and hope autoscaling keeps up.

**Challenges.** Autoscaling is too slow for a spike that arrives in one second. One hot inventory row forces every checkout to wait its turn. The payment gateway has its own rate limit, often around 1,000 requests per second.

#### Good solution: prepare and limit

**Approach.**

- **Warm up.** An hour before, load the product into Redis and the CDN. Scale checkout out (for example, 5x) ten minutes before the start.
- **Rate-limit.** One checkout attempt per user every 10 seconds (a Redis key with an expiry), about 10 requests per second per IP at the gateway, and a CAPTCHA before checkout to slow down bots.

**Challenges.** Fewer junk requests, but real buyers still arrive all at once and still fight over one inventory row.

#### Great solution: waiting room, fast sold-out check, and a checkout queue

**Approach.** Control the flow at every step.

1. **Virtual waiting room.** Before the start, users wait on a countdown page. At the start, they're let in in batches (say 1,000 per second), each with a token. The backend only accepts checkout requests that carry a valid token.
2. **Fast sold-out answer.** A Redis counter holds the remaining units. Each attempt runs `DECR flash_sale:{productId}:remaining`. If the result is below zero, we reply "Sold out" right away without touching the database. A job resyncs the counter from the database every few seconds to fix any drift.
3. **One row per unit.** Instead of one inventory row everybody fights over, pre-create 1,000 rows, one per unit. Each buyer grabs the next free one using `FOR UPDATE SKIP LOCKED`, which tells Postgres "if that row is locked, skip it and take the next". Nobody waits on anybody else.

   ```sql
   SELECT id FROM flash_sale_inventory
    WHERE product_id = :id AND status = 'available'
    ORDER BY queue_position LIMIT 1
    FOR UPDATE SKIP LOCKED;
   -- found: set status = 'reserved', user_id = :uid, reserved_at = now()
   -- not found: sold out
   ```

4. **Queue the checkouts.** Put checkout requests on a Kafka topic, partitioned by product. A fixed pool of workers processes them at a steady rate the database and payment gateway can handle. The user sees "You're in line, position 523" with live updates.
5. **Short reservations.** Unpaid reservations go back to the pool after 5 minutes, so the next person in line gets a chance.

**Challenges.** A lot of moving parts for a few hours of traffic. The waiting room and queue add delay, and users need clear messages so they don't keep refreshing. All of it needs to be load-tested before the real day.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Clients"]
    WR["Virtual Waiting Room<br/>- releases ~1K users/sec<br/>- issues tokens"]
    GW["API Gateway<br/>- token check<br/>- rate limiting"]
    CNT[("Redis<br/>- remaining counter<br/>- DECR for fast sold-out")]
    Q[["Checkout Queue<br/>(Kafka, by product)"]]
    W["Checkout Workers<br/>- steady rate"]
    FSI[("Flash Sale Inventory<br/>Postgres<br/>- one row per unit<br/>- SKIP LOCKED")]
    PAY["Payment Svc"]
    C --> WR
    WR -->|"token"| GW
    GW -->|"1. decrement"| CNT
    GW -->|"2. enqueue if not sold out"| Q
    Q --> W
    W -->|"claim a unit"| FSI
    W --> PAY
```

### 7) Why different databases, and how does the data layer scale?

The whiteboard uses several different stores. An interviewer will ask why, and you should have one reason for each.

| Store | Holds | Why this one |
|---|---|---|
| MySQL | Users | Transactions for accounts, links from user to addresses and orders |
| MongoDB (DocumentDB) | Products | Flexible schema: phones, books and clothes have different fields |
| Postgres | Carts | Transactions, a simple cart-to-items relation, joins with product data |
| Postgres | Inventory | Source of truth for stock. Needs strong consistency and `SELECT ... FOR UPDATE` |
| MySQL | Orders | Transactions for orders, links to items and payments, reporting queries |
| Elastic Search | Search index | Full-text search with relevance, filters and facets |
| Redis | Caches and locks | Sub-millisecond reads, keys that expire by themselves |
| S3 + CDN | Images | Cheap storage for large files, served from the edge |

#### Bad solution: one big database and a bigger machine

**Approach.** Put everything in one database and upgrade the server when it gets slow.

**Challenges.** Product search, cart writes and inventory locks all fight for the same resources. There's a hard limit to how big one machine can get, and it's a single point of failure.

#### Great solution: one store per need, scaled on its own

**Approach.**

- **Read replicas** for read-heavy data like product views and order history. Writes go to the primary.
- **Partition orders by month** so recent orders are fast to query and old ones can be archived.
- **Shard the search index** by category or by a hash of `productId`, so queries run in parallel.
- **Connection pooling** in each service (the source suggests around 200 connections per pool), so a spike doesn't exhaust database connections.
- **Rate limiting** at the gateway (around 1,000 requests per minute per user) to protect against abuse.
- **Pagination** everywhere (20 results per page), so no response is huge.

Then match the consistency level to the data. Inventory, orders and payments need strong consistency and synchronous replication, even though that makes writes a bit slower. Product data, search and caches can replicate asynchronously and be a few seconds behind.

**Challenges.** More systems to run and more data moving between them. CDC and Kafka are what keep the copies in sync, so they need monitoring.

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
    C["Clients<br/>(Web / iOS / Android)"]
    CDN["CDN<br/>- Product images"]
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
    C -.-> CDN
    S3 --> CDN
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

| Component | What it does |
|---|---|
| API Gateway | Authentication, rate limiting, routing |
| User Svc + User DB (MySQL) | Profiles, addresses, saved payment methods |
| Search Svc | Builds search queries, serves hot results from Redis |
| Elastic Search | Full-text product search with filters and facets |
| Product Svc + Product DB (MongoDB) | Product catalog with a flexible schema |
| S3 + CDN | Stores and serves product images |
| Cart Svc + Cart DB (Postgres) | One cart per user, cached in Redis |
| Checkout | Locks items, reserves stock, creates the order, starts payment |
| Redis Lock | Short per-product lock during checkout (30 s TTL) |
| Inventory Svc + Inventory DB (Postgres) | Source of truth for stock, with `qty` and `reserved_qty` |
| Order DB (MySQL) | Orders and their status, partitioned by month |
| Payment Svc + Payment DB | Talks to the gateway, handles webhooks idempotently |
| Payment Gateway | Third party that charges the card |
| Kafka / Sync Kafka | Order and payment events, and CDC streams to search and caches |
| Consumer + Order Status Svc | Keep order status current and serve it to users |
| Notification System | Email, SMS and push for each order event |

### The checkout flow, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant U as Client
    participant CO as Checkout
    participant L as Redis Lock
    participant I as Inventory Svc
    participant O as Order DB
    participant P as Payment Svc
    participant G as Payment Gateway
    participant K as Kafka
    U->>CO: POST /v1/checkout (cartId)
    CO->>CO: read cart and current prices
    CO->>L: lock each product (TTL 30s)
    CO->>I: check qty minus reserved_qty
    alt enough stock
        I->>I: add wanted units to reserved_qty
        CO->>O: create order PENDING_PAYMENT
        CO->>L: release locks
        CO-->>U: orderId
    else not enough stock
        CO->>L: release locks
        CO-->>U: out of stock
    end
    U->>CO: POST /v1/payment (orderId)
    CO->>P: make payment
    P->>G: create payment, idempotency key is orderId
    G-->>U: payment page
    U->>G: enter card details
    G->>P: signed webhook, payment succeeded
    P->>P: one transaction - payment SUCCESS, order PAYMENT_CONFIRMED, deduct stock, clear cart
    P->>K: payment.success
    P-->>G: 200 OK
```

### Order lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING_PAYMENT: checkout reserves stock
    PENDING_PAYMENT --> PAYMENT_CONFIRMED: payment webhook succeeds
    PENDING_PAYMENT --> PAYMENT_FAILED: card declined
    PENDING_PAYMENT --> PAYMENT_TIMEOUT: not paid in time
    PAYMENT_CONFIRMED --> PROCESSING: warehouse picks items
    PAYMENT_CONFIRMED --> CANCELLED: user cancels
    PROCESSING --> SHIPPED: handed to carrier
    PROCESSING --> CANCELLED: user cancels
    SHIPPED --> OUT_FOR_DELIVERY: last mile
    OUT_FOR_DELIVERY --> DELIVERED: delivered
    DELIVERED --> [*]
    CANCELLED --> [*]
    PAYMENT_FAILED --> [*]
    PAYMENT_TIMEOUT --> [*]
```

Failed and timed-out payments release their reserved stock. Cancelling before shipping refunds the payment and puts the stock back. Once an order has shipped, it can't be cancelled.

---

## More Follow-up Questions *(extra)*

The first five of these come from the source's interview Q&A. The ones marked *(extra)* go further.

**How do you handle a cart for a user who isn't logged in?**
Keep a guest cart in Redis keyed by a session ID, with a 24-hour TTL. When the user logs in, move its items into their real cart. A background job deletes carts that haven't been touched for 30 days.

**How does cancellation work?**
Allow it while the order is `PENDING_PAYMENT`, `PAYMENT_CONFIRMED` or `PROCESSING`. Refuse once it's `SHIPPED`. On cancel, refund through the gateway if the card was charged, put the stock back, and publish `order.cancelled` so the user is notified.

**How would you add recommendations?**
Collect events (viewed, added to cart, purchased, searched) on Kafka. Offline, compute "people who bought X also bought Y" and per-user suggestions, and store the top results per user in Redis. Blend them with trending products at request time. New users with no history just see what's trending.

**How do you stay up if a whole region goes down?**
Run a standby region. Orders, inventory and payments replicate synchronously, so almost nothing is lost. Products, search and caches replicate asynchronously and can be a few seconds behind. Health checks move traffic to the standby when the primary stops answering. Practise the failover regularly.

**How do you know when to restock?**
A background job watches for products whose `qty` drops below a threshold (say 10 units) and alerts the warehouse.

**How do you show "Only 3 left in stock" without hammering the Inventory DB?** *(extra)*
Read it from the Redis inventory cache that CDC keeps updated. A slightly stale number is fine on the product page. Checkout still checks the real number.

**What if stock is spread across several warehouses?** *(extra)*
Keep one inventory row per product per warehouse. At checkout, pick a warehouse that has enough stock (usually the one closest to the shipping address) and reserve there. If no single warehouse has it all, split the order into shipments.

**Why not hold the stock as soon as it's added to the cart?** *(extra)*
Most carts are never checked out. Holding stock in carts would make popular items look sold out while nobody is actually buying them.

---

## What is Expected at Each Level? *(extra)*

**Mid-level (E4).** A clear API and data model, and a working high-level design covering search, product pages, cart, checkout and order status. You should know that search needs a search engine and that two buyers racing for the last item is a problem. At least the "good" solution for overselling (a transaction with `SELECT ... FOR UPDATE`). It's fine if the interviewer drives the deep dives.

**Senior (E5).** Move quickly through the high-level design, then go deep on **at least two** of: overselling with reservations, keeping search in sync with CDC, and idempotent payments. Explain why each database was chosen and where you accept eventual consistency.

**Staff+ (E6+).** Go deep on **three or more** areas, including flash sales and how events flow between services. Spot problems before you're asked, such as the dual-write problem, webhook replays and hot rows. Talk about running it in production: consumer lag, reconciliation and load-testing a sale.

---

## Common Mistakes

- Trusting prices or user IDs sent by the client.
- Checking stock and then writing in two separate steps, with no lock, so two buyers get the last unit.
- Deducting stock at checkout instead of reserving it, so abandoned payments lock up stock.
- Holding stock when an item is added to the cart.
- Using eventual consistency for inventory or payments. Those need transactions.
- Searching with `LIKE` on the main product database instead of a search engine.
- Writing to both the database and Elastic Search from the Product Svc (dual writes) instead of using CDC.
- Treating the browser redirect as proof of payment, or handling webhooks without an idempotency check.
- Calling every downstream service synchronously after payment instead of publishing events.
- Locks with no expiry, so a crashed server leaves products locked forever.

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
