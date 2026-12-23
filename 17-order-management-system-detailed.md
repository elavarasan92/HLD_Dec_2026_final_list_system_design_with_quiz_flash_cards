# Design an Order Management System

> There is no Hello Interview breakdown for this exact topic. This walkthrough is put together from well-known industry practice and these references: the Hello Interview [Multi-step Processes pattern](https://www.hellointerview.com/learn/system-design/patterns/multi-step-processes), the Hello Interview [Ticketmaster breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/ticketmaster) (for reservations with a timeout), microservices.io on the [Saga pattern](https://microservices.io/patterns/data/saga.html), the [Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html) and [CQRS](https://microservices.io/patterns/data/cqrs.html), and Stripe's docs on [idempotent requests](https://docs.stripe.com/api/idempotent_requests) and [webhooks](https://docs.stripe.com/webhooks). Short version: [17-order-management-system-recap.md](17-order-management-system-recap.md).
>
> Sections marked *(extra)* are advanced or staff-level bonus material. They cover follow-up questions interviewers like to ask and a few production details.

**Difficulty:** Medium to Hard

---

## Understanding the Problem

**What is an Order Management System?** It's the part of an online store that takes over the moment you hit "Place order". It turns a cart into an order, holds the stock for you, takes your money, hands the order to the warehouse, and tells you where your package is. If something goes wrong, it cancels the order and gives your money back.

Think Amazon, Flipkart or any Shopify store. One client talks to our backend: the **Customer app** (web or mobile). Behind us sit a few systems we don't own: a **payment provider** like Stripe or Adyen, and the **warehouse and carrier** systems that actually ship the box.

### Functional Requirements

Start by agreeing on what we're building. For a product like this, functional requirements are the "Users should be able to..." statements. Pick the top three or four and clearly park everything else "below the line".

**Core requirements**

1. Customers should be able to place an order for the items in their cart.
2. Customers should be able to pay for the order.
3. Customers should be able to see the status of an order and their order history, as it moves from confirmed to shipped to delivered.
4. Customers should be able to cancel an order before it ships and get a refund.

**Below the line (out of scope)**

- Browsing the catalog, search and the shopping cart itself.
- Pricing rules, coupons and promotions. We assume a Pricing service gives us the final price.
- Returns after delivery. We'll cover them as a follow-up.
- Split shipments from several warehouses.
- Seller-side tooling, like a marketplace where sellers manage their own stock.

Listing a few out-of-scope features shows product sense and gives the interviewer a chance to move something above the line. If nothing comes to mind quickly, don't dwell on it.

*(extra)* Good clarifying questions to ask up front:

- Single seller or a marketplace? Assume a single retailer with a few warehouses.
- Do we take payment at order time, or authorize now and capture at shipping? Assume we authorize and capture at order time to keep it simple, and mention the other option later.
- Are there flash sales or limited drops? Yes. That shapes the inventory deep dive.

### Non-Functional Requirements

Non-functional requirements are the "The system should..." statements. They describe qualities, not features, and they're what drive the deep dives later.

**Core requirements**

1. The system should **never oversell**. If we have 10 units, at most 10 orders for that item get confirmed. This needs strong consistency on inventory.
2. The system should **never create duplicate orders or charge a customer twice**, even when the client retries, the network times out or a service crashes halfway.
3. The system should be **highly available for placing orders** and handle **flash-sale spikes** of 100x normal traffic on a handful of products.
4. Order status and history should load fast (under 200 ms). It's fine if a status change takes a few seconds to show up there.

**Below the line (out of scope)**

- Fraud detection.
- Tax calculation and invoicing.
- Multi-currency and cross-border rules.
- Monitoring, alerting and CI/CD.

*(extra)* One nuance worth saying out loud: we need strong consistency in exactly two places, **stock counts** and **order and payment state**. Everything else, like order history views, notifications and analytics, can be eventually consistent. Saying this early lets you pick the right tool for each part.

### Back-of-the-envelope numbers *(extra)*

You don't need to be precise. The point is to find the bottleneck.

- About **10 million orders a day** is only **~120 orders per second** on average, and maybe **1–2k per second** at a normal daily peak. Any decent relational database handles this.
- Order history reads are roughly **10x** the writes. Still small, but it's a different shape of query ("all my orders, newest first").
- A flash sale is the real problem: **1 million people** trying to buy **10,000 units** of one product in the first minute. That's tens of thousands of requests per second hitting **a single inventory row**. The total traffic isn't scary. The hot row is.
- Storage: about 2 KB per order with its items, so 10M a day is **~7 TB a year**. We'll want to archive old orders eventually.

So the design has two halves: a fairly normal, correctness-first order workflow, and a hot-spot problem when everyone wants the same item at once.

---

## The Set Up

### Planning the Approach

For product-style questions like this, build the design one functional requirement at a time. Once all of them work, use the non-functional requirements to pick the deep dives. Don't optimise before the basic flow works.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

### Core Entities

A short list is enough to keep us and the interviewer on the same page.

1. **Customer**: the person buying. Name, addresses, contact details.
2. **Product (SKU)**: something we sell. A SKU (stock keeping unit) is one specific sellable variant, like "blue T-shirt, size M".
3. **Inventory**: how many units of a SKU we have, and how many are already held for orders.
4. **Reservation**: a temporary hold on some units for one order. It has an expiry time, so stock isn't held forever if the customer never pays.
5. **Order**: one purchase. It holds the customer, the line items with their prices at the time of purchase, the total, the shipping address and the status.
6. **Payment**: one attempt to charge the customer through the payment provider. Amount, status and the provider's reference.
7. **Shipment**: the package handed to a carrier. Carrier, tracking number and delivery status.

#### Data model *(extra)*

If the interviewer wants columns, this is a reasonable starting point:

```text
orders        (id, customer_id, idempotency_key, status, total_amount, currency,
               shipping_address, version, created_at, updated_at)
               UNIQUE (customer_id, idempotency_key)
order_items   (order_id, sku_id, quantity, unit_price)
inventory     (sku_id, warehouse_id, on_hand, reserved, version)
reservations  (id, order_id, sku_id, quantity, status: HELD | COMMITTED | RELEASED,
               expires_at)
payments      (id, order_id, provider_payment_id UNIQUE, amount, status, created_at)
shipments     (id, order_id, carrier, tracking_number, status)
outbox        (id, aggregate_id, event_type, payload, created_at, published_at NULL)
```

A few details that pay off later:

- `UNIQUE (customer_id, idempotency_key)` stops a double-click from creating two orders.
- `order_items.unit_price` is a copy of the price at checkout. If the catalog price changes tomorrow, old orders don't change.
- `inventory.on_hand - inventory.reserved` is what's still available to sell.
- `version` columns let us do optimistic locking (more in Deep Dive 1).
- The `outbox` table lives in the same database as orders. It's how we publish events safely (Deep Dive 4).

### API

**Place an order.** The client sends what's in the cart and where to ship it. We get back an Order in `PAYMENT_PENDING` with stock held for it. The client also sends an **idempotency key**: a random ID it generates once per checkout attempt and reuses on every retry, so the server can tell a retry from a new order.

```text
POST /orders -> Order
Headers: Idempotency-Key: <uuid>
Body: { items: [{ skuId, quantity }], shippingAddressId }
```

**Start payment.** Creates a payment with the provider and returns what the client needs to finish paying on the provider's page or widget. Card details never touch our servers.

```text
POST /orders/:orderId/payment -> { paymentId, clientSecret }
```

**Payment webhook.** Not called by our client. The payment provider calls this when a payment succeeds or fails.

```text
POST /webhooks/payments -> 200 OK
Body: provider event (signed)
```

**View one order, and order history.**

```text
GET /orders/:orderId -> Order
GET /orders?cursor={cursor}&limit=20 -> Order[]
```

**Cancel an order.**

```text
POST /orders/:orderId/cancel -> Order
```

> **Don't trust the client.** A common red flag is sending `customerId`, prices or the order total in the request body. Anyone can change those. The customer comes from the session or JWT, and prices come from our Pricing service at checkout. The client only says *which* items and *how many*.

*(extra)* Cancel is a POST to an action rather than a `PATCH { status: "CANCELLED" }`. That's on purpose. The client asks for something to happen, and the server decides if it's allowed from the current state.

---

## High-Level Design

We'll build this up one requirement at a time.

### 1) Customers can place an order

When the customer hits "Place order", we need to create an order and make sure the items are actually in stock.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CC["Customer Client<br/>(Web/iOS/Android)"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    OS["Order Service<br/>- Handles order creation"]
    PR["Pricing Service<br/>- Final price per item"]
    IS["Inventory Service<br/>- Reserves stock"]
    subgraph DB["DB (PostgreSQL)"]
        ORD["Order<br/>- id<br/>- customerId<br/>- items<br/>- total<br/>- status"]
        INV["Inventory<br/>- skuId<br/>- onHand<br/>- reserved"]
        RES["Reservation<br/>- orderId<br/>- skuId<br/>- qty<br/>- expiresAt"]
    end
    CC --> GW
    GW -->|"placeOrder()"| OS
    OS -->|"get prices"| PR
    OS -->|"reserve(items)"| IS
    OS --> ORD
    IS --> INV
    IS --> RES
```

The components we need:

1. **Customer Client**: the web or mobile app.
2. **API Gateway**: the single front door. It routes requests and handles authentication and rate limiting.
3. **Order Service**: owns orders and their status. It's the main brain of the system.
4. **Pricing Service**: tells us the final price for each item. We treat it as a black box.
5. **Inventory Service**: owns stock counts and reservations.
6. **Database**: a relational database like PostgreSQL. We want transactions and constraints here, because this is money and stock.

How it works:

1. The customer hits "Place order". The app calls `POST /orders` with the items and an idempotency key.
2. The API Gateway authenticates and rate-limits the request, then forwards it to the Order Service.
3. The Order Service checks whether it has already seen this idempotency key. If yes, it returns the existing order.
4. It asks the Pricing Service for current prices and works out the total.
5. It asks the Inventory Service to **reserve** the items. The Inventory Service moves units from "available" to "reserved" and creates a Reservation that expires in about 15 minutes.
6. If the reservation works, the Order Service saves the Order with status `PAYMENT_PENDING` and returns it. If any item is out of stock, nothing is saved and the customer sees "out of stock".

Why reserve instead of just decrementing stock? Because the customer hasn't paid yet. If they walk away, we want those units back on the shelf automatically. It's the same idea as Ticketmaster holding a seat for you for 10 minutes at checkout.

### 2) Customers can pay for the order

We never handle card numbers ourselves. That's what a payment provider is for, and it keeps us out of most PCI (card security standard) scope.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CC["Customer Client<br/>(Web/iOS/Android)"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    OS["Order Service<br/>- Handles order creation<br/>- Confirms paid orders"]
    IS["Inventory Service<br/>- Reserves stock<br/>- Commits stock on payment"]
    PS["Payment Service<br/>- Creates payments<br/>- Receives webhooks"]
    PSP["3rd Party<br/>Payment Provider<br/>(Stripe, Adyen)"]
    subgraph DB["DB (PostgreSQL)"]
        ORD["Order"]
        INV["Inventory"]
        RES["Reservation"]
        PAY["Payment<br/>- id<br/>- orderId<br/>- providerPaymentId<br/>- amount<br/>- status"]
    end
    CC --> GW
    CC -.->|"enter card details"| PSP
    GW -->|"placeOrder()<br/>startPayment()"| OS
    OS --> PS
    PS -->|"create payment"| PSP
    PSP -.->|"webhook: payment succeeded"| PS
    PS -->|"payment result"| OS
    OS -->|"commit reservation"| IS
    OS --> ORD
    PS --> PAY
    IS --> INV
    IS --> RES
```

One new service and one external system:

1. **Payment Service**: talks to the payment provider, stores Payment records and receives webhooks.
2. **Payment Provider**: Stripe, Adyen or similar. It collects card details and moves the money.

How it works:

1. The app calls `POST /orders/:orderId/payment`.
2. The Order Service checks the order is still `PAYMENT_PENDING` and asks the Payment Service to start a payment for the order total.
3. The Payment Service creates a payment with the provider, passing the order ID as the provider's idempotency key, and saves a Payment row as `PENDING`. It returns a `clientSecret` to the app.
4. The app shows the provider's payment form. The customer enters their card directly with the provider, which may also run a 3-D Secure check (the "confirm in your bank app" step).
5. When the payment goes through, the provider calls our **webhook**. A webhook is just the provider calling an HTTP endpoint on our side to tell us something happened.
6. The Payment Service checks the webhook signature, marks the Payment `SUCCEEDED` and tells the Order Service.
7. The Order Service moves the order to `CONFIRMED` and asks the Inventory Service to **commit** the reservation. Committing turns "reserved" into "sold".

Why a webhook and not just the client saying "I paid"? Because the client can lie, and because the customer might close the tab right after paying. The provider's webhook is the source of truth.

### 3) Customers can see order status and history

Once an order is confirmed, someone has to ship it. We add a Fulfillment Service that hands the order to the warehouse and listens for shipping updates. We also add notifications so customers don't have to keep refreshing.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CC["Customer Client<br/>(Web/iOS/Android)"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    OS["Order Service<br/>- Handles order creation<br/>- Confirms paid orders<br/>- Updates order status<br/>- Serves order history"]
    FS["Fulfillment Service<br/>- Sends orders to warehouse<br/>- Tracks shipments"]
    WMS["3rd Party<br/>Warehouse & Carrier<br/>Systems"]
    NS["Notification Service<br/>(Email, Push)"]
    subgraph DB["DB (PostgreSQL)"]
        ORD["Order<br/>- id<br/>- customerId<br/>- status"]
        SHP["Shipment<br/>- orderId<br/>- carrier<br/>- trackingNumber<br/>- status"]
    end
    CC --> GW
    GW -->|"getOrder()<br/>listOrders()"| OS
    OS -->|"order confirmed"| FS
    FS -->|"create pick and pack"| WMS
    WMS -.->|"shipped / delivered"| FS
    FS -->|"status update"| OS
    FS --> SHP
    OS --> ORD
    OS --> NS
    NS -.->|"Your order shipped"| CC
```

How it works:

1. When an order becomes `CONFIRMED`, the Order Service tells the Fulfillment Service.
2. The Fulfillment Service sends the order to the warehouse system, which picks and packs it.
3. When the carrier picks up the box, the warehouse or carrier calls back with a tracking number. The Fulfillment Service saves a Shipment and tells the Order Service, which moves the order to `SHIPPED`.
4. Later the carrier reports delivery, and the order moves to `DELIVERED`.
5. On every status change the Order Service asks the Notification Service to send an email or push.
6. The app calls `GET /orders/:orderId` or `GET /orders?cursor=...` to show status and history. For now this reads straight from the orders table, using an index on `(customer_id, created_at)`.

### 4) Customers can cancel an order and get a refund

No new services. This is mostly about the order's state.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CC["Customer Client<br/>(Web/iOS/Android)"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    OS["Order Service<br/>- Checks if cancel is allowed<br/>- Updates order status"]
    IS["Inventory Service<br/>- Releases stock"]
    PS["Payment Service<br/>- Issues refunds"]
    PSP["3rd Party<br/>Payment Provider"]
    FS["Fulfillment Service<br/>- Stops warehouse pick"]
    DB[("DB<br/>Order, Inventory,<br/>Reservation, Payment")]
    CC --> GW
    GW -->|"cancelOrder()"| OS
    OS -->|"stop if not shipped"| FS
    OS -->|"release stock"| IS
    OS -->|"refund"| PS
    PS -->|"create refund"| PSP
    PSP -.->|"webhook: refund succeeded"| PS
    OS --> DB
    IS --> DB
    PS --> DB
```

How it works:

1. The customer taps cancel. The app calls `POST /orders/:orderId/cancel`.
2. The Order Service looks at the current status:
   - `PAYMENT_PENDING`: nothing was charged. Release the reservation and mark the order `CANCELLED`.
   - `CONFIRMED`: ask the Fulfillment Service to stop the warehouse pick. If it's not too late, release the stock, ask the Payment Service to refund, and mark the order `REFUND_PENDING`.
   - `SHIPPED` or later: too late to cancel. The customer has to use a return instead.
3. When the provider's refund webhook arrives, the order moves to `REFUNDED`.

This design works for a quiet store. But look at what we've glossed over. Two customers can grab the last unit at the same moment. A retry can create a second order. Order, inventory and payment are separate steps across separate services, and any of them can fail halfway. A flash sale would melt the inventory row. That's what the deep dives fix.

---

## Potential Deep Dives

Now we use the non-functional requirements to harden the design. How much you lead here depends on level. At mid-level the interviewer may drive. At senior and staff, you should spot these problems yourself.

### 1) How do we make sure we never oversell?

We have 1 unit left and two customers hit "Place order" in the same millisecond. Only one of them should get it.

#### Bad solution: read the stock, then write it

**Approach.** The Inventory Service reads `available`, checks it's at least the quantity, and then writes the new value.

```text
available = SELECT on_hand - reserved FROM inventory WHERE sku_id = 'X'   -- both read 1
if available >= 1:
    UPDATE inventory SET reserved = reserved + 1 WHERE sku_id = 'X'       -- both write
```

**Challenges.** This is a classic race. Both requests read 1, both pass the check and both reserve. We just sold 2 units we don't have. Any "check then act" across two separate statements has this problem.

#### Good solution: lock the row

**Approach.** Wrap the read and the write in a transaction and lock the row with `SELECT ... FOR UPDATE`. The second request waits until the first one commits, then reads the updated value and correctly sees 0.

**Challenges.** It's correct, but it's slow under contention. Every buyer of the same SKU queues up behind one row lock. That's fine for normal traffic, and painful in a flash sale. If an order has several items, you also have to lock rows in a consistent order (say, by `sku_id`) to avoid deadlocks.

#### Great solution: conditional decrement plus a reservation with a TTL

**Approach.** Do the check and the write in **one atomic statement**. The database only applies the update if there's still enough stock:

```sql
UPDATE inventory
   SET reserved = reserved + :qty
 WHERE sku_id = :sku AND warehouse_id = :wh
   AND on_hand - reserved >= :qty;      -- 0 rows updated = out of stock
```

If it updates 1 row, we got the stock. If it updates 0 rows, we didn't. No separate read, no race, and the row is only held for the instant of the update.

In the same transaction we insert a **Reservation** with `expires_at = now() + 15 minutes`. Three things can happen to it:

- **Payment succeeds:** commit it. `on_hand` and `reserved` both go down by the quantity. The units are sold.
- **Customer cancels or payment fails:** release it. `reserved` goes down, and the units are available again.
- **Nobody does anything:** a small sweeper job finds expired `HELD` reservations, releases them and cancels the order.

If an update touches several fields that need to be read first (say, moving stock between warehouses), use **optimistic locking** instead: read the row with its `version`, and write `... WHERE version = :readVersion`. If 0 rows change, someone else got there first, so re-read and retry. It's the same idea: let the database reject a stale write instead of holding a lock.

**Challenges.** The sweeper must be safe to run twice and must not race with a payment that arrives one second after expiry. We handle that by making every reservation change conditional too (`... WHERE status = 'HELD'`). And if a payment arrives for an order whose reservation was already released, we try to reserve again. If the stock is gone, we refund automatically. Rare, but it has to be handled.

*(extra)* How long should the hold be? Long enough for 3-D Secure and a slow customer (10–15 minutes is common), short enough that abandoned carts don't lock up stock during a sale. Many stores use a shorter hold during flash sales.

### 2) How do we avoid duplicate orders and double charges?

A customer double-clicks "Place order". Or the request succeeds but the response is lost on a flaky mobile network, so the app retries. Without care, we create two orders and charge twice.

#### Bad solution: hope the client doesn't retry

**Approach.** Just create an order for every `POST /orders`. Maybe disable the button in the UI after one click.

**Challenges.** Disabling the button helps with double-clicks but does nothing for network retries, load balancer retries or a customer who refreshes the page. Every retry is a new order and maybe a new charge.

#### Good solution: client-generated idempotency key with a unique constraint

**Approach.** The client generates a random **idempotency key** once per checkout attempt and sends it with every retry. We store it on the order with `UNIQUE (customer_id, idempotency_key)`. If the insert fails on that constraint, we load the existing order and return it. The retry gets the same answer as the first call.

**Challenges.** What if the first request is still running when the retry arrives? The retry can't find a finished order yet. And if the first request already reserved stock but crashed before saving the order, the retry might reserve stock again.

#### Great solution: an idempotency record, and idempotency all the way down

**Approach.** Make idempotency a first-class step:

1. At the start of the request, insert an idempotency record `(key, customer_id, request_hash, status = IN_PROGRESS)`. If it already exists:
   - `COMPLETED`: return the saved response.
   - `IN_PROGRESS`: return `409 Conflict` ("still working, try again shortly").
   - Same key but a different `request_hash`: return `422`. Someone reused a key for a different cart, which is a client bug.
2. Do the work. Reservations are tied to the order ID, so redoing them is safe.
3. Save the response on the record and mark it `COMPLETED`, in the same transaction as the order.
4. Expire records after about 24 hours. That's also what Stripe does with its own idempotency keys.

Then carry the idea to every step downstream:

- The Payment Service passes the **order ID** as the idempotency key to the payment provider, so retrying "create payment" never creates a second charge.
- Webhooks are delivered **at least once**, so the same event can arrive twice. We store the provider's event ID with a unique constraint and skip ones we've seen.
- Every status change is conditional on the current state (`UPDATE orders SET status = 'CONFIRMED' WHERE id = :id AND status = 'PAYMENT_PENDING'`). A duplicate event just updates 0 rows.

**Challenges.** It's more code and one more table. But this is money. Every step that can be retried needs to be safe to retry, and that's the whole job.

### 3) How do we keep order, inventory and payment consistent across services?

Placing an order touches three services, each with its own data: reserve stock, take payment, confirm the order. What if the payment fails after we reserved stock? What if the Order Service crashes after the payment succeeded?

> Anything with several steps across services, waiting on outside systems and needing to undo earlier steps is a strong hint for the **multi-step process** pattern. In microservices this is called a **saga**: a series of local transactions where each step has a matching **compensation** (an "undo" action) to run if a later step fails.

#### Bad solution: one distributed transaction (two-phase commit)

**Approach.** Use two-phase commit (2PC) so that the order, inventory and payment updates all commit together or not at all.

**Challenges.** The payment provider isn't going to join our transaction. 2PC also holds locks across services while waiting on the slowest one, and if the coordinator dies at the wrong moment, those locks stay stuck. Most modern databases and message brokers don't even support it well. It doesn't fit here.

#### Good solution: choreography (services react to each other's events)

**Approach.** No one is in charge. Each service does its step and publishes an event, and the next service reacts:

1. Order Service saves the order and publishes `OrderCreated`.
2. Inventory Service reserves stock and publishes `StockReserved` (or `StockRejected`).
3. Payment Service charges and publishes `PaymentSucceeded` (or `PaymentFailed`).
4. Order Service hears `PaymentSucceeded` and confirms the order. If it hears `PaymentFailed`, it cancels, and the Inventory Service hears `OrderCancelled` and releases the stock.

**Challenges.** It's simple with three steps, and confusing with eight. The flow is spread across services, so nobody can answer "where is order 123 stuck?" without reading every service's logs. Adding a step means changing several services. Cyclic event dependencies creep in.

#### Great solution: orchestration (one place runs the saga)

**Approach.** Put the **Order Service in charge** as the saga orchestrator. It keeps the order's state, tells each service what to do, and decides what happens next. Each step and its compensation:

| Step | Who | Compensation if a later step fails |
|---|---|---|
| Create order (`PAYMENT_PENDING`) | Order Service | Mark order `CANCELLED` |
| Reserve stock | Inventory Service | Release reservation |
| Take payment | Payment Service | Refund |
| Confirm order and commit stock | Order Service, Inventory Service | Cancel and refund (only before shipping) |
| Send to warehouse | Fulfillment Service | Cancel the pick, if not shipped yet |

The orchestrator's state is just the order's status in the database, so if it crashes, another instance picks up where it left off. A timer step, like "cancel if not paid in 15 minutes", is the reservation sweeper from Deep Dive 1.

For bigger flows, a **durable execution** engine like **Temporal** or **AWS Step Functions** does this for you. You write the saga as normal code, and the engine saves progress after every step and replays it after a crash, including timers.

```python
def place_order_saga(order_id):
    reserve_stock(order_id)                       # compensation: release_stock
    try:
        payment = wait_for_payment(order_id, timeout_minutes=15)
        if payment != "SUCCEEDED":
            raise PaymentFailed()
        confirm_order(order_id)
        commit_stock(order_id)
        send_to_warehouse(order_id)
    except (PaymentFailed, Timeout):
        release_stock(order_id)
        cancel_order(order_id)
```

**Challenges.** Two things catch people out:

- **No isolation.** A saga isn't one transaction, so other requests can see the middle states. That's why we have explicit statuses like `PAYMENT_PENDING` and `REFUND_PENDING` instead of pretending it's all or nothing.
- **Compensations must be safe to retry and must eventually succeed.** "Refund" can fail too. We retry it, and if it keeps failing, it goes to a queue for a human to look at.

*(extra)* Not every step can be undone. Once a box is on a truck, you can't "un-ship" it. Put the steps that can't be undone last, after everything that might fail. Saga folks call that the **pivot** step.

### 4) How do we publish events without losing them?

The Order Service needs to save a status change **and** tell other services about it (Fulfillment, Notifications, the read model). Usually through **Kafka**, a durable log that many consumers can read from.

#### Bad solution: write to the database, then publish to Kafka

**Approach.** Commit the order update, then call `kafka.send(OrderConfirmed)`.

**Challenges.** This is the **dual write** problem. If the service crashes between the two, the order is confirmed but nobody hears about it, so the warehouse never ships it. Flip the order (publish first) and a crash leaves an event for an order that was never saved. There's no way to make two separate systems commit together.

#### Great solution: transactional outbox

**Approach.** Don't publish directly. In the **same database transaction** that changes the order, insert a row into an `outbox` table describing the event. Either both are saved or neither is.

```sql
BEGIN;
UPDATE orders SET status = 'CONFIRMED', version = version + 1
 WHERE id = :id AND status = 'PAYMENT_PENDING';
INSERT INTO outbox (id, aggregate_id, event_type, payload)
VALUES (:eventId, :id, 'OrderConfirmed', :json);
COMMIT;
```

A separate **relay** reads new outbox rows and publishes them to Kafka. Two common ways to build it:

- **Polling:** a small job selects unpublished rows every few hundred milliseconds, sends them and marks them published. Easy to build.
- **Change data capture (CDC):** a tool like **Debezium** reads the database's write-ahead log (its internal change journal) and streams new outbox rows to Kafka. Lower latency and no polling load.

Use the **order ID as the Kafka key**, so all events for one order land on the same partition and stay in order.

**Challenges.** The relay can crash after publishing but before marking the row as sent, so it will publish it again. That means delivery is **at least once**, and every consumer has to handle duplicates, usually by remembering the event IDs it has processed. This is the same idempotency idea from Deep Dive 2. The outbox table also needs regular cleanup.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    OS["Order Service<br/>- Updates order + outbox<br/>in one transaction"]
    ODB[("Order DB<br/>- orders<br/>- outbox")]
    REL["Outbox Relay<br/>- Polling or CDC (Debezium)"]
    K[["Order Events<br/>(Kafka, keyed by orderId)"]]
    FS["Fulfillment Service"]
    NS["Notification Service"]
    RM["Order History Projector"]
    OS --> ODB
    ODB -->|"new outbox rows"| REL
    REL -->|"publish"| K
    K --> FS
    K --> NS
    K --> RM
```

### 5) How do we survive a flash sale?

1 million people want 10,000 units of a new console at 10:00 sharp. Most of them will be told "sold out". The goal is to tell them quickly and cheaply, while keeping the 10,000 sales correct.

#### Bad solution: let everyone hit the database

**Approach.** Every "Buy" click runs the conditional decrement on the same inventory row.

**Challenges.** That row becomes the bottleneck. Tens of thousands of updates per second fight over one row, latencies shoot up, connections pile up, and the whole order database slows down, which hurts every other product too.

#### Good solution: a virtual waiting room

**Approach.** Put a queue in front of checkout. When the sale opens, users get a place in line and the page says "You're in line, about 3 minutes". We let people through at a rate the backend can handle, say 2,000 per second. Ticketmaster does exactly this for big concerts.

**Challenges.** It protects the backend, but we still let in far more people than we have stock. Most of them reach checkout and then see "sold out", which is a bad experience after waiting.

#### Great solution: a fast in-memory gate, then the real reservation

**Approach.** Combine a few tricks:

1. **Pre-load a counter in Redis** for the hot SKU with the stock we're selling (10,000). Each buy attempt runs one atomic `DECRBY`. Redis does this in memory and handles well over 100k operations per second on a single key. If the result drops below 0, add it back and return "sold out" immediately. The database never sees those requests.
2. Only requests that got a token from Redis go on to the normal checkout, which still runs the **conditional decrement in the database**. The database stays the source of truth. Redis just turns 1 million attempts into about 10,000.
3. **Queue the order creation.** Winners get "you got it, finishing your order" right away. The actual order and reservation are created by workers reading from a queue at a steady rate.
4. **Split the hot row.** If the database row is still too hot, divide the stock into, say, 10 buckets (`sku X, bucket 0..9` with 1,000 units each) and pick a random bucket. That's 10 rows sharing the load instead of one.
5. **Rate limit** per customer at the gateway to stop bots from grabbing everything.

```text
# returns the remaining count, or a negative number if we're sold out
DECRBY stock:sku:PS6 1
# if result < 0:  INCRBY stock:sku:PS6 1  and return "sold out"
```

**Challenges.** Redis and the database can drift. If a winner's order fails later (payment declined, reservation expired), we must put that unit back in Redis too, or we'll undersell. A small job that compares Redis with the database during the sale handles this. Redis can also lose data on a failover. That's acceptable because the database check is still there. The worst case is a few extra customers getting to checkout and seeing "sold out" there.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CC["Customer Client"]
    WR["Waiting Room<br/>- Admits users at a<br/>fixed rate"]
    GW["API Gateway<br/>- per-user rate limit"]
    GATE[("Stock Gate<br/>- Redis<br/>- Atomic DECRBY per hot SKU")]
    Q[["Order Requests<br/>(Kafka / SQS)"]]
    OS["Order Service workers<br/>- Create order<br/>- Reserve stock"]
    DB[("Inventory DB<br/>- Conditional decrement<br/>- Source of truth")]
    CC --> WR
    WR --> GW
    GW -->|"try to take a unit"| GATE
    GW -->|"winners only"| Q
    Q --> OS
    OS --> DB
```

### 6) How do we serve order history fast?

"My orders" is the page customers open most, and it shows things from several services: items and totals from orders, tracking from shipments, and refund status from payments. Joining all that on every page load is slow, and it puts read traffic on the same database that's taking orders.

#### Bad solution: join across services on every request

**Approach.** For each order on the page, call the Order, Fulfillment and Payment services and stitch the results together.

**Challenges.** It's slow (several calls per order, per page) and fragile (if Fulfillment is down, the whole page fails). It also adds load to the write path exactly when we need it free.

#### Good solution: read replicas

**Approach.** Point reads at replicas of the order database with an index on `(customer_id, created_at DESC)`. Use cursor-based pagination ("orders older than this one") instead of page numbers, so deep pages stay fast.

**Challenges.** It takes load off the primary, but it doesn't fix the cross-service joins. And replicas lag a little, so a customer who just paid might briefly see the old status.

#### Great solution: a separate read model (CQRS)

**Approach.** **CQRS** (Command Query Responsibility Segregation) just means we use one model for writes and a different one for reads. An **Order History Projector** reads order, payment and shipment events from Kafka and builds one ready-to-show document per order in a store built for reads, like **DynamoDB** or **Cassandra**. It's partitioned by `customerId` and sorted by `createdAt`. A page load becomes one query on one partition.

```text
Partition key: customerId
Sort key:      createdAt#orderId
Document:      { orderId, status, items[], total, trackingNumber, refundStatus, updatedAt }
```

If we want search ("orders with 'headphones' from last year"), the same events can also feed **Elasticsearch**.

**Challenges.** The read model is **eventually consistent**, usually a second or two behind. Two fixes for the "I just paid and it still says pending" moment:

- Right after a write, the app shows the response it just got back (a read-your-own-writes trick on the client).
- `GET /orders/:id` for the order detail page can read from the Order Service directly. Only the list page uses the read model.

The projector must also apply events in order and handle duplicates. Keying Kafka by order ID gives us per-order ordering, and keeping a `version` on each document lets the projector ignore anything older than what it already has.

### 7) What if a payment webhook never arrives? *(extra)*

Webhooks are usually reliable, but "usually" isn't good enough for money. Our endpoint might be down, a deploy might drop a request, or the provider might have an outage. Then we have a customer who paid and an order stuck in `PAYMENT_PENDING`, which the sweeper will soon cancel.

#### Good solution: poll the provider for stuck payments

**Approach.** A job looks for payments that have been `PENDING` for more than a few minutes and asks the provider for their real status. If the provider says it succeeded, we process it exactly as if the webhook had arrived. Before the sweeper cancels an order, it also checks with the provider once.

**Challenges.** It catches stuck payments but not every kind of drift, like a refund issued from the provider's dashboard by a support agent.

#### Great solution: webhooks plus a daily reconciliation job

**Approach.** Keep the webhooks and the polling for speed, and add a **reconciliation** job. Every day, download the provider's settlement report (every charge and refund they processed) and compare it, line by line, with our Payment and Order tables. Anything that doesn't match goes into an exceptions queue:

- Charged, but our order is cancelled: refund, or restore the order if stock allows.
- Our order is confirmed, but there's no charge: hold shipment and investigate.
- Amounts don't match: flag for finance.

Do the same for inventory: compare our `on_hand` with the warehouse's physical counts, because boxes get lost, damaged or miscounted.

**Challenges.** Reports arrive late and in provider-specific formats, and a payment can sit across a day boundary. Treat a mismatch as "check again tomorrow" before raising an alarm. Finance teams care a lot about this job. It's also what auditors ask about.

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
    CC["Customer Client<br/>(Web/iOS/Android)"]
    WR["Waiting Room<br/>- Flash sales only"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    OS["Order Service<br/>- Idempotent order creation<br/>- Saga orchestrator<br/>- Order state machine"]
    PR["Pricing Service"]
    IS["Inventory Service<br/>- Conditional decrement<br/>- Reservations with TTL"]
    GATE[("Stock Gate<br/>- Redis<br/>- Hot SKU counters")]
    PS["Payment Service<br/>- Creates payments and refunds<br/>- Verifies webhooks"]
    PSP["3rd Party<br/>Payment Provider"]
    FS["Fulfillment Service<br/>- Sends orders to warehouse<br/>- Tracks shipments"]
    WMS["3rd Party<br/>Warehouse & Carrier"]
    subgraph ODB["Order DB (PostgreSQL)"]
        ORD["Order<br/>- id<br/>- customerId<br/>- idempotencyKey<br/>- status<br/>- version"]
        INV["Inventory<br/>- skuId<br/>- onHand<br/>- reserved"]
        RES["Reservation<br/>- orderId<br/>- expiresAt"]
        PAY["Payment<br/>- orderId<br/>- providerPaymentId<br/>- status"]
        OBX["Outbox<br/>- eventType<br/>- payload"]
    end
    REL["Outbox Relay<br/>(CDC)"]
    K[["Order Events<br/>(Kafka, keyed by orderId)"]]
    PROJ["Order History Projector"]
    RDB[("Order History<br/>- DynamoDB<br/>- by customerId, createdAt")]
    NS["Notification Service<br/>(Email, Push)"]
    REC["Reconciliation Jobs<br/>- Reservation sweeper<br/>- Payment reconciliation"]
    CC --> WR
    WR --> GW
    CC --> GW
    CC -.->|"enter card details"| PSP
    GW -->|"placeOrder()<br/>cancelOrder()<br/>getOrder()"| OS
    GW -->|"listOrders()"| RDB
    GW -->|"hot SKU check"| GATE
    OS --> PR
    OS --> IS
    OS --> PS
    OS --> ODB
    IS --> ODB
    PS --> ODB
    PS --> PSP
    PSP -.->|"webhooks"| PS
    ODB --> REL
    REL --> K
    K --> FS
    K --> NS
    K --> PROJ
    PROJ --> RDB
    FS --> WMS
    WMS -.->|"shipped / delivered"| FS
    FS -->|"status updates"| OS
    REC --> ODB
    REC --> PSP
```

| Component | What it does |
|---|---|
| API Gateway & Load Balancer | Routing, authentication, per-customer rate limiting |
| Waiting Room | Admits users at a steady rate during flash sales |
| Stock Gate (Redis) | Atomic counter per hot SKU that turns away most "sold out" requests before they reach the database |
| Order Service | Idempotent order creation, owns the order state machine, runs the saga |
| Pricing Service | Final prices at checkout. Treated as a black box |
| Inventory Service | Reserves stock with a conditional decrement and a 15-minute hold, commits or releases it |
| Payment Service | Creates payments and refunds with the provider, verifies and dedupes webhooks |
| Payment Provider | Collects card details and moves money (Stripe, Adyen) |
| Order DB (PostgreSQL) | Orders, inventory, reservations, payments and the outbox. Sharded by customer or order ID when it grows |
| Outbox Relay | Publishes outbox rows to Kafka (polling or CDC) |
| Order Events (Kafka) | The durable stream of order events, keyed by order ID |
| Fulfillment Service | Hands confirmed orders to the warehouse and tracks shipments |
| Order History Projector and DB | Builds the read model for "My orders" from events |
| Notification Service | Emails and pushes on every status change |
| Reconciliation Jobs | Releases expired reservations, checks payments and stock against outside systems |

*(extra)* In a real company, Inventory and Payment would each have their own database. We draw one database to keep the whiteboard readable. The design doesn't change: each service still writes its own tables in its own transactions, and talks to the others only through calls and events.

### The whole flow, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant C as Customer App
    participant O as Order Service
    participant I as Inventory Service
    participant P as Payment Service
    participant X as Payment Provider
    participant K as Kafka (via Outbox)
    participant F as Fulfillment Service
    C->>O: POST /orders (items, Idempotency-Key)
    O->>O: check idempotency record
    O->>I: reserve items for 15 min
    I-->>O: reserved (conditional decrement worked)
    O->>O: save order PAYMENT_PENDING and outbox row
    O-->>C: Order (payment pending)
    C->>O: POST /orders/orderId/payment
    O->>P: start payment for order total
    P->>X: create payment (idempotency key = orderId)
    X-->>P: clientSecret
    P-->>C: clientSecret
    C->>X: enter card details and confirm
    alt payment succeeds
        X->>P: webhook payment succeeded
        P->>P: verify signature and skip if seen
        P->>O: payment succeeded
        O->>O: set CONFIRMED only if PAYMENT_PENDING
        O->>I: commit reservation
        O->>K: OrderConfirmed
        K->>F: send to warehouse
    else payment fails or 15 min pass
        O->>I: release reservation
        O->>O: set CANCELLED
        O->>K: OrderCancelled
    end
```

### Order lifecycle *(extra)*

```mermaid
stateDiagram-v2
    [*] --> CREATED: customer places order
    CREATED --> PAYMENT_PENDING: stock reserved
    CREATED --> CANCELLED: out of stock
    PAYMENT_PENDING --> CONFIRMED: payment succeeded
    PAYMENT_PENDING --> CANCELLED: payment failed or hold expired or customer cancels
    CONFIRMED --> SHIPPED: carrier picks up
    CONFIRMED --> REFUND_PENDING: customer cancels before shipping
    SHIPPED --> DELIVERED: carrier delivers
    DELIVERED --> RETURN_REQUESTED: customer starts a return
    RETURN_REQUESTED --> REFUND_PENDING: item received and checked
    REFUND_PENDING --> REFUNDED: refund webhook
    REFUNDED --> [*]
    CANCELLED --> [*]
    DELIVERED --> [*]
```

Each transition only happens if the order is in the expected state (`... WHERE status = 'PAYMENT_PENDING'`). A late webhook, a duplicate event or a sweeper running at the same moment simply updates 0 rows and does nothing. In practice `CREATED` lasts only for the instant before the reservation, and many designs skip straight to `PAYMENT_PENDING`.

---

## More Follow-up Questions *(extra)*

**How do returns work?**
The customer starts a return on a delivered order, within the return window. We create a Return record with a shipping label and move the order to `RETURN_REQUESTED`. When the warehouse receives and checks the item, it sends an event. We refund (full or partial) and, if the item is sellable, add it back to `on_hand`. It's another short saga: receive, inspect, restock, refund.

**Authorize now and capture later?**
Many retailers **authorize** the card at checkout (the bank holds the money) and only **capture** it when the item ships. That way, if we can't ship, we just release the hold instead of refunding. Authorizations expire after about 7 days, so long-delayed orders need a fresh one.

**What if the price changes between cart and checkout?**
The price is decided once, at `POST /orders`, and copied onto the order items. If it differs from what the cart showed, return an error and let the customer confirm the new price. Never accept a price from the client.

**What if an order has items from two warehouses?**
Reserve each line in the warehouse that has it, and create one shipment per warehouse. The order is `SHIPPED` when all shipments have shipped, or you add a `PARTIALLY_SHIPPED` status. Partial cancellation needs line-level statuses too.

**How do you shard the order database?**
Shard by `customer_id`. Almost every query is "this customer's orders", and order IDs can embed the shard so `GET /orders/:id` goes straight to the right one. Inventory is separate and keyed by SKU. Its scaling problem is hot rows, not size (see Deep Dive 5).

**What about old orders?**
After a year or two, move them out of the main database into cheaper storage (S3 with a query engine like Athena). Keep them in the history read model so "My orders" still works.

**Why not use Kafka exactly-once?**
Kafka's exactly-once only covers reading and writing inside Kafka. Our side effects (database writes, provider calls, emails) are outside it. So we accept at-least-once delivery and make consumers idempotent, which works everywhere.

**How does the customer see status changes live?**
Usually they don't need to: an email or push on each change is enough. If the order page is open, polling every 10–30 seconds or a server-sent events connection fed by the same Kafka events works fine.

**What if the payment provider is down?**
Keep the order in `PAYMENT_PENDING` and tell the customer to try again shortly. Big stores route to a second provider. Don't extend the reservation forever, though. Stock held for unpaid orders is stock nobody else can buy.

**How do you stop bots in a flash sale?**
Require a logged-in account, rate limit per account and per card, limit quantity per customer, and put a CAPTCHA or a lottery in front of the waiting room.

---

## What is Expected at Each Level?

**Mid-level (E4).** Mostly breadth (about 80% breadth, 20% depth). Clear API and data model, a working high-level design with a clear order status, and an understanding that inventory updates need to be atomic. At least the "good" solution for overselling (row locks) and for duplicates (an idempotency key). It's fine if the interviewer drives the later deep dives.

**Senior (E5).** About 60% breadth, 40% depth. Move quickly through the high-level design, then go deep on **at least two** of: overselling with reservations and TTLs, idempotency end to end, sagas with compensations, and the outbox. Explain why 2PC doesn't fit and why webhooks are the source of truth for payments.

**Staff+ (E6+).** About 40% breadth, 60% depth. Go deep on **three or more** areas, spot problems before you're asked (dual writes, late webhooks after expiry, Redis and database drift during a sale), and talk about operations: reconciliation, the exceptions queue, archiving and how finance uses the data. The interviewer should only need to focus the discussion, not steer it.

---

## Common Mistakes

- Trusting `customerId`, prices or totals sent by the client.
- Checking stock and decrementing it in two separate steps.
- Decrementing stock only after payment, so customers pay for items we've already run out of.
- Holding stock forever with no expiry on reservations.
- No idempotency key on order creation, or not passing one to the payment provider.
- Treating the client's "I paid" as proof of payment instead of the provider's webhook.
- Reaching for a distributed transaction (2PC) across services and an external payment provider.
- Writing to the database and then publishing to Kafka, and losing events when the service crashes in between.
- Assuming events and webhooks arrive exactly once and in order.
- Letting a flash sale hammer one database row with no gate in front.
- *(extra)* No reconciliation job, so money and stock quietly drift away from reality.

---

## Real-World Trivia *(extra)*

Nice to drop in at senior or staff level. Don't build your answer around it.

- The **saga** pattern comes from a 1987 database paper by Hector Garcia-Molina and Kenneth Salem, long before microservices. It was meant for long-running transactions inside one database.
- **Stripe** popularized idempotency keys in public APIs. Its keys are kept for at least 24 hours, which is why "keep idempotency records for about a day" is a common rule.
- **Debezium**, the open-source CDC tool, is a popular way to build the outbox relay. It ships with an outbox event router for exactly this pattern.
- **Temporal** grew out of Uber's **Cadence** workflow engine, and order processing is one of its most common uses.

<!-- QUIZ-START -->

---

## Quiz & Flashcards <a id="quiz-and-flashcards"></a>

> Also available as a separate file: [17-order-management-system-quiz.md](17-order-management-system-quiz.md). All topics together: [00-all-topics-quiz.md](00-all-topics-quiz.md). Click each item to reveal the answer.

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

<!-- QUIZ-END -->
