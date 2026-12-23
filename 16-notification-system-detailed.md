# Design a Notification System

> Based on the [Interview With Bunny notification system breakdown](https://www.interviewwithbunny.com/systemdesign/15) and the [video walkthrough](https://youtu.be/Yv9q8d11Y7k). Short version: [16-notification-system-recap.md](16-notification-system-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Medium

---

## Understanding the Problem

**What is a notification system?** It's a shared platform that other products call when they want to tell a user something. An order was confirmed, a parcel shipped, here's your login code, here's this week's sale. The platform picks the right channel (email, SMS, push or in-app), fills in the message, respects what the user has opted into, and makes sure it actually gets sent.

The callers are **client services**, like an Amazon order service or an Uber trip service. The people who receive the message are **end users**. Keep those two apart, because they show up separately in the API and the data model.

### Functional Requirements

Start by agreeing on what we're building. Here the "users" of the API are mostly other services, so the requirements read as "Clients should be able to..." plus one or two things end users need.

**Core requirements**

1. Clients should be able to send a notification to a user over one or more channels: **email, SMS, push and in-app**.
2. Clients should be able to create, update and manage **templates** with placeholders, so the content can change per message.
3. Users should be able to set **preferences** per channel and per type (promotional, transactional, alerts), and the system must honour them.
4. Clients should be able to send a notification **right away or schedule it** for later.
5. Clients should be able to **track the delivery status** of each notification, and the business should get **reporting** on top of that.

**Below the line (out of scope)**

- Building the email, SMS or push delivery networks ourselves. We use providers such as SendGrid, Twilio, FCM and APNs.
- A full marketing campaign tool (audience building, A/B test dashboards). We only support sending bulk messages, which we cover in a deep dive.
- Rich analytics like open and click rates beyond the basic counters. The source lists these as a later feature.
- The in-app inbox UI on the phone.

The source also lists retries with backoff and bulk sends with rate limiting as features. We treat them as deep dives, since they're really about reliability and scale.

*(extra)* Good clarifying questions to ask up front:

- Who calls us? Internal services, each identified by a client id and an API key. Not end users directly.
- Is this one company or many tenants? Assume many client apps (the source draws "Amazon/Uber"). That's why preferences are keyed by client and the client's own user id.
- Do we generate the content, or do callers send ready-made text? Callers send a template id and variables. We render.

### Non-Functional Requirements

**Core requirements**

1. The system should handle **1M+ notifications per minute** at peak, like Black Friday or a breaking news alert.
2. The system should favour **availability over consistency**. It's fine if the delivery status shown is a few seconds behind.
3. The system should deliver **high-priority notifications (like OTPs) in near real time**, within about 10 seconds. Promotional messages can wait.
4. The system should guarantee **at-least-once delivery**. No notification is ever silently lost, and failed sends are retried.

**Below the line (out of scope)**

- Legal compliance in depth (GDPR, CAN-SPAM unsubscribe links, TCPA SMS opt-in). We'll mention where it touches the design.
- Monitoring, alerting and dashboards for the ops team.
- Multi-region failover.

*(extra)* One nuance worth saying out loud: "at-least-once" means we may occasionally try to send the same message twice. The user should still see it only once. That's the job of idempotency, which we design for in the deep dives.

### Back-of-the-envelope numbers *(extra)*

You don't need to be precise. The point is to find the bottleneck.

- **1M notifications a minute is about 17k per second.** Many requests ask for two or three channels, so the number of actual sends can be 30k to 50k per second.
- If that peak rate ran all day, we'd create about 1.5 billion notification rows a day. At roughly 1 KB each, that's well over a terabyte a day. In practice the average is far lower, but it tells us the notifications table must be partitioned by time and old data moved out. The source partitions it monthly and keeps 6 months.
- The providers are the real ceiling. The source quotes example limits of about **100 SMS/s on a Twilio account, 50 emails/s on a basic SendGrid plan and 10k pushes/s on FCM**. We can accept 17k requests a second, but we can't push them all out that fast. So we need a buffer, rate limiting and bulk APIs.

So the hard parts aren't taking in requests. They are not losing anything, not sending duplicates, getting OTPs past a flood of marketing mail, and staying under provider limits.

---

## The Set Up

### Planning the Approach

We'll build the design one functional requirement at a time. Once each one works, we use the non-functional requirements (scale, latency for OTPs, no lost messages) to choose the deep dives.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

### Core Entities

A short list is enough to start. We'll add columns as we need them.

1. **User + Client**: the client is the app calling us (Amazon, Uber). The user is the person being notified. We store their email, phone number and device tokens for push (one per phone, tablet or browser).
2. **NotificationPreferences**: what the user has agreed to receive. Which channels are on, which types are on, and a do-not-disturb switch.
3. **NotificationContent**: one notification. The recipient, template, channel, variables, priority, status and an optional scheduled time.
4. **Template**: the reusable message with placeholders like `{{name}}`. It belongs to a channel, has a subject for email, and is versioned.
5. **DeliveryStatus**: what happened when we handed the message to a provider. Which provider, the provider's message id, status, timestamps, error and retry count.

#### Data model

The source goes as far as a schema. Here is a trimmed version.

```text
notifications       (notification_id PK, client_id, user_id, external_user_id,
                     template_id, channel: EMAIL | SMS | PUSH | INAPP,
                     payload jsonb, priority: high | normal | low,
                     status: PENDING | SCHEDULED | SENT | DELIVERED | FAILED | CANCELLED,
                     scheduled_at, created_at, metadata jsonb)
templates           (template_id, version, name, channel, subject, body,
                     variables jsonb, is_active, created_at)      PK (template_id, version)
user_preferences    (client_id, external_user_id, channels jsonb, types jsonb,
                     do_not_disturb, updated_at)                  PK (client_id, external_user_id)
delivery_status     (delivery_id PK, notification_id, channel, provider,
                     provider_message_id, status, sent_at, delivered_at,
                     error_message, retry_count)
```

A few details that pay off later:

- One row per channel. A request for email and push becomes two notification rows, so each channel succeeds or fails on its own.
- Templates are **never edited in place**. An update creates a new version. That gives an audit trail of exactly what was sent, easy rollback, and A/B tests between versions.
- `delivery_status` is indexed on `provider_message_id`, because provider callbacks only tell us their id, not ours.
- `external_user_id` is the client's own id for the user. Clients don't need to learn our internal ids.

### API

**Send a notification.** The client names a template, a recipient and the variables. Channels, priority and a scheduled time are optional. We return a `notificationId` straight away and do the sending in the background.

```text
POST /api/v1/notifications -> { notificationId, status }
Body: { templateId, recipientId, variables, channels?, priority?, scheduledAt? }
```

**Check delivery status.**

```text
GET /api/v1/notifications/{notificationId}/status -> DeliveryStatus
```

**Manage templates.** Normal CRUD. Reading a template asks for a specific version.

```text
POST /api/v1/templates -> Template
Body: { name, channel, subject?, body, variables[] }

GET /api/v1/templates                          -> Template[]  (paginated)
GET /api/v1/templates/{templateId}/{version}   -> Template
```

**Update user preferences.**

```text
PUT /api/v1/preferences -> Success/Error
Body: { externalUserId, preferences: { email: true, sms: false, inApp: true } }
```

> **Don't trust the caller for identity.** The `clientId` should come from the API key or JWT that the gateway checks, not from the body. Otherwise one client could read or change another client's users. *(extra)*

*(extra)* Ask clients to send an **idempotency key** with `POST /notifications` (for example `orderId + "order_confirmation"`). If their call times out and they retry, we return the existing notification instead of sending a second email.

---

## High-Level Design

We'll build this up one requirement at a time.

### 1) Clients can send a notification over one or more channels

The simplest version: a client calls us, we work out the channel and hand the message to the matching provider.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CL["Clients<br/>(Amazon/Uber)"]
    GW["API Gateway & Load Balancer<br/>- authentication & authorization<br/>- rate limiting<br/>- routing (round-robin)"]
    NS["Notification Svc<br/>- Validates the request<br/>- Picks the channels"]
    NP["Notification Provider<br/>(Email/inApp/SMS)<br/>- Talks to the 3rd party"]
    EXT["3rd Party Providers<br/>- SendGrid / AmazonSES<br/>- Twilio / MSG91<br/>- FCM / APNS"]
    DEV["End User<br/>(inbox, phone, app)"]
    CL --> GW
    GW -->|"sendNotification()"| NS
    NS --> NP
    NP --> EXT
    EXT -.->|"email, SMS, push"| DEV
```

The components we need:

1. **Clients**: the services that want to notify someone, like an order service.
2. **API Gateway & Load Balancer**: the front door. It checks the API key or token, rate-limits each client (the source marks this as important), and spreads requests across Notification Svc instances.
3. **Notification Svc**: the orchestrator. For now it validates the request and decides which channels to use.
4. **Notification Provider**: wraps the outside providers so the rest of our system doesn't care whether email goes through SendGrid or Amazon SES.
5. **3rd party providers**: SendGrid or Amazon SES for email, Twilio or MSG91 for SMS, FCM for Android and web push, APNs for iOS push.

How it works:

1. The order service calls `POST /api/v1/notifications` with the recipient, channels and message data.
2. The gateway authenticates the client, rate-limits it and forwards the request.
3. The Notification Svc checks the request and, for each channel, calls the Notification Provider.
4. The provider layer calls the third party, which delivers the email, SMS or push to the user.

This works for a demo. But the content is hard-coded, nothing is saved, and if a provider is slow the client waits. We'll fix those one by one.

### 2) Clients can create and manage templates

Product teams don't want to send raw text in every call. They want "order_confirmation" with a name and an order number dropped in. So we add a template service.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CL["Clients<br/>(Amazon/Uber)"]
    GW["API Gateway & Load Balancer<br/>- authentication & authorization<br/>- rate limiting<br/>- routing"]
    TS["Template Svc<br/>- CRUD on templates<br/>- Manages versions"]
    TDB[("Template DB<br/>- Postgres<br/>- template_id, version<br/>- channel, subject, body<br/>- variables, is_active")]
    NS["Notification Svc<br/>- Fetches template<br/>- Checks variables<br/>- Renders content"]
    NP["Notification Provider<br/>(Email/inApp/SMS)"]
    CL --> GW
    GW -->|"createTemplate()"| TS
    GW -->|"sendNotification()"| NS
    TS --> TDB
    NS -->|"read template"| TS
    NS --> NP
```

How it works:

1. A team creates a template with `POST /api/v1/templates`. For example a subject of "Order {{order_id}} confirmed" and a body of "Hi {{name}}, ...". The Template Svc saves it as version 1.
2. Updating it saves version 2. Version 1 stays as it was.
3. When a send request comes in, the Notification Svc asks the Template Svc for the active version of that template.
4. It checks that every required variable is present. If `name` is missing, it returns a 400 with a clear message rather than sending "Hi {{name}}".
5. It fills in the placeholders and passes the finished subject and body on to the provider.

### 3) Users can set preferences, and we honour them

A user who turned off SMS must never get an SMS. Someone who opted out of promotions should still get their password reset. So we need preferences per channel and per type.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CL["Clients<br/>(Amazon/Uber)"]
    GW["API Gateway & Load Balancer<br/>- authentication & authorization<br/>- rate limiting<br/>- routing"]
    TS["Template Svc<br/>- CRUD on templates"]
    TDB[("Template DB")]
    UPS["User Preference Svc<br/>- CRUD on preferences"]
    UPDB[("UserPref DB<br/>- Postgres<br/>- client_id, external_user_id<br/>- channels, types<br/>- do_not_disturb")]
    NS["Notification Svc<br/>- Renders template<br/>- Checks preferences<br/>- Drops opted-out channels"]
    NP["Notification Provider<br/>(Email/inApp/SMS)"]
    CL --> GW
    GW -->|"createTemplate()"| TS
    GW -->|"updatePreferences()"| UPS
    GW -->|"sendNotification()"| NS
    TS --> TDB
    UPS --> UPDB
    NS -->|"read template"| TS
    NS -->|"read preferences"| UPDB
    NS --> NP
```

How it works:

1. The user changes their settings in the client's app. The client calls `PUT /api/v1/preferences`, and the User Preference Svc saves them under `(client_id, external_user_id)`.
2. On every send, the Notification Svc reads the user's preferences.
3. It removes any channel the user turned off. If email is off, email is skipped.
4. It checks the type. If promotions are off and this is a promotion, the whole notification is dropped. If do-not-disturb is on, everything is held back.
5. Whatever channels are left go to the provider.

Reading the database on every single send won't last at 17k a second. We'll put a cache in front of it in the deep dives.

### 4) Clients can send now or schedule for later

So far the client waits while we call SendGrid. That's slow, and a provider outage would fail the client's request. We also have nowhere to keep scheduled messages. Time to save every notification and send it in the background.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CL["Clients<br/>(Amazon/Uber)"]
    GW["API Gateway & Load Balancer"]
    NS["Notification Svc<br/>- Renders template<br/>- Checks preferences<br/>- Saves notification"]
    NDB[("Notifications DB<br/>- Postgres<br/>- status, priority<br/>- scheduled_at")]
    SCH["Scheduler<br/>- Finds due SCHEDULED rows"]
    Q[["Notification Queue<br/>(Kafka)"]]
    SMS["SMS Svc Provider"]
    EM["Email Svc Provider"]
    IA["inAPP Svc Provider"]
    TW["Twilio/MSG91"]
    SG["SendGrid/AmazonSES"]
    FA["FCM/APNS"]
    DEV["End User"]
    CL --> GW
    GW -->|"sendNotification()"| NS
    NS -->|"write PENDING or SCHEDULED"| NDB
    NS -->|"send now"| Q
    SCH -->|"poll status, scheduled_at"| NDB
    SCH -->|"when due"| Q
    Q --> SMS
    Q --> EM
    Q --> IA
    SMS --> TW
    EM --> SG
    IA --> FA
    TW -.->|"SMS"| DEV
    SG -.->|"email"| DEV
    FA -.->|"push"| DEV
```

New pieces:

1. **Notifications DB**: one row per notification per channel, with its status. The source uses Postgres.
2. **Notification Queue (Kafka)**: a durable buffer between "we accepted it" and "we sent it". If SendGrid is down for a minute, messages wait in Kafka instead of failing.
3. **Channel provider services**: the single Notification Provider box is split into an **SMS Svc Provider**, an **Email Svc Provider** and an **inAPP Svc Provider** (push and in-app through FCM/APNs). Each one reads its channel from the queue and scales on its own.
4. **Scheduler** *(extra)*: the source stores `scheduled_at` with a `SCHEDULED` status and indexes `(status, scheduled_at)`, but doesn't name the job that wakes them up. A small job that regularly picks up rows that are now due and puts them on the queue is the simplest way.

How it works:

1. The client sends a request. The Notification Svc renders it and checks preferences as before.
2. It saves a row per channel. With no `scheduledAt` the status is **PENDING**. With a future time it's **SCHEDULED**.
3. It returns the `notificationId` to the client right away. The client no longer waits for providers.
4. Immediate notifications go onto the Notification Queue.
5. For scheduled ones, the Scheduler finds rows whose time has come and puts them on the queue.
6. The channel service for that message picks it up, calls its provider, and the user gets it.

*(extra)* A client can cancel a scheduled notification by setting its status to **CANCELLED**. The Scheduler skips cancelled rows.

There's a gap here: we write to the database and then publish to Kafka as two separate steps. If we crash in between, a notification is saved but never sent. That's deep dive 1.

### 5) Clients can track delivery status, and we report on it

A provider accepting a message isn't the same as the user getting it. SendGrid replies "202 Accepted" and only later tells us if the email landed, bounced or was marked as spam. We need to capture those updates.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CL["Clients<br/>(Amazon/Uber)"]
    GW["API Gateway & Load Balancer"]
    NS["Notification Svc<br/>- Saves notification<br/>- Serves status"]
    NDB[("Notifications DB<br/>- notifications<br/>- delivery_status")]
    Q[["Notification Queue<br/>(Kafka)"]]
    PRV["SMS / Email / inAPP<br/>Svc Providers<br/>- Send via 3rd party<br/>- Record SENT"]
    EXT["Twilio, SendGrid,<br/>FCM/APNS"]
    WH["Webhook Handler<br/>- Receives provider callbacks"]
    DK[["Kafka<br/>(delivery_status)"]]
    DC["Dlvy Cons<br/>- Updates status<br/>- Emits events"]
    BQ[("Notification Evnt<br/>(BQ)<br/>- delivery events for analytics")]
    RS["Reporting Svc<br/>- Sent, delivered,<br/>failed counts"]
    CL --> GW
    GW -->|"getStatus()"| NS
    GW -->|"getReports()"| RS
    NS --> NDB
    NS --> Q
    Q --> PRV
    PRV --> EXT
    PRV -->|"SENT + provider id"| DK
    EXT -->|"delivered, bounced"| WH
    WH --> DK
    DK --> DC
    DC -->|"update status"| NDB
    DC --> BQ
    RS -->|"read"| BQ
```

New pieces:

1. **Kafka (delivery_status)**: a topic that carries every status change.
2. **Dlvy Cons** (delivery consumer): reads that topic, updates the notification and delivery rows, and writes an event for analytics.
3. **Notification Evnt (BQ)**: an analytics store (BigQuery in the source drawing) that holds the stream of delivery events.
4. **Reporting Svc**: answers questions like "how many order emails were delivered yesterday" and "what's our SMS failure rate".
5. **Webhook Handler**: the endpoint providers call back, such as `POST /webhooks/sendgrid` or `POST /webhooks/twilio`.

How it works:

1. The Email Svc Provider sends the email. SendGrid answers "accepted" with its own message id, say `msg_abc123`.
2. The provider service publishes a **SENT** event with that id. The Dlvy Cons marks the notification SENT and inserts a `delivery_status` row holding the provider name and `msg_abc123`.
3. Later, SendGrid calls our webhook: "msg_abc123 delivered". The handler puts that on the delivery_status topic.
4. The Dlvy Cons looks up the row by `provider_message_id` and sets it to **DELIVERED**. A bounce or invalid number sets it to **FAILED** with the reason.
5. Every change is also written to Notification Evnt, which the Reporting Svc reads for dashboards.
6. A client calling `GET /notifications/{id}/status` gets the latest state from the Notifications DB.

Why a topic instead of writing straight to the database? Webhooks arrive in bursts. A big campaign can trigger millions of "delivered" callbacks in minutes. The handler replies 200 right away and the consumer works through them at its own pace, writing in batches.

---

## Potential Deep Dives

Now we use the non-functional requirements to harden the design. At mid-level the interviewer may lead here. At senior and above, you should raise these yourself. The source calls out deep dive 1 as the question interviewers almost always ask.

### 1) How do we make sure no notification is ever lost?

Our current flow writes a row to Postgres, then publishes to Kafka. These are two different systems, and we can't update both in one step. This is called the **dual write problem**.

#### Bad solution: write to the database, then publish to Kafka

**Approach.** Save the notification, then publish it. If the publish fails, log an error.

**Challenges.** If the service crashes after the database commit but before the publish, the notification sits as PENDING forever and is never sent. Flip the order (publish first, then save) and the opposite happens: Kafka has a message with no row behind it, so the status can't be tracked and the consumer may not find what it needs. Either way, some notifications quietly disappear.

#### Good solution: save first, plus a sweeper for stuck rows *(extra)*

**Approach.** Save the row as PENDING and publish. A background job regularly looks for rows that have been PENDING for too long and publishes them again.

**Challenges.** It works, but "too long" is a guess. Set it short and you republish messages that were simply slow, creating duplicates. Set it long and stuck messages wait minutes, which is useless for an OTP. And the sweeper scans the large main table.

#### Great solution: the transactional outbox pattern

**Approach.** Inside **one database transaction**, insert the notification row and also insert a row into a small `notifications_outbox` table. Both commit together or neither does. We never publish to Kafka from the request path.

A separate **CDC / Publisher** process then moves outbox rows into Kafka. (CDC, change data capture, means reading new rows as they are written.) It reads unpublished rows in batches, publishes each one, then marks it published.

```sql
BEGIN;
INSERT INTO notifications (notification_id, user_id, template_id, channel,
                           payload, status, priority, created_at)
VALUES ('NOTIF789', 'user123', 'order_confirmation', 'EMAIL',
        '{...}', 'PENDING', 'high', now());
INSERT INTO notifications_outbox (outbox_id, notification_id, event_type, payload, published)
VALUES ('OB1', 'NOTIF789', 'notification.created', '{...}', false);
COMMIT;

-- the publisher, polling every ~100 ms
SELECT * FROM notifications_outbox
 WHERE published = false
 ORDER BY created_at
 LIMIT 1000;
-- publish each to Kafka, then:
UPDATE notifications_outbox SET published = true, published_at = now() WHERE outbox_id = 'OB1';
```

If the database commit succeeded, the message is guaranteed to reach Kafka eventually. If Kafka is down, the rows stay unpublished and the next poll tries again.

**Challenges.** The publisher can crash after publishing but before marking the row. On restart, it publishes the same message again. So the outbox gives us **at-least-once**, not exactly-once. That's fine as long as consumers can handle duplicates (next deep dive). Polling also adds a little delay and load. *(extra)* Tools like Debezium read the database's change log instead of polling, which removes both.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    NS["Notification Svc"]
    subgraph PG["Postgres (one transaction)"]
        N["Notifications<br/>- status PENDING"]
        OB["Notification Outbox<br/>- published = false"]
    end
    CDC["CDC / Publisher<br/>- Polls unpublished rows<br/>- Marks them published"]
    Q[["Notification Queue<br/>(Kafka)"]]
    NS -->|"write both"| PG
    CDC -->|"read outbox"| OB
    CDC -->|"publish"| Q
```

### 2) How do we avoid sending the same message twice?

At-least-once means duplicates. The outbox can republish, and Kafka redelivers a message if a consumer crashes before committing its offset. Without protection, the user gets five copies of the same email.

#### Bad solution: trust the queue

**Approach.** Assume each message arrives once and send whatever comes in.

**Challenges.** Consumers restart all the time (deploys, scaling, crashes). Every restart can replay the last few messages. Users notice duplicate SMS and OTPs immediately.

#### Great solution: idempotent consumers

**Approach.** Before sending, the consumer checks whether this notification has already been sent on this channel:

```sql
SELECT COUNT(*) FROM delivery_status
 WHERE notification_id = 'NOTIF789' AND channel = 'EMAIL';
-- 0 = send it, otherwise skip
```

If a row exists, it skips the message and commits the offset. "At-least-once delivery plus idempotent consumers" is how we get the effect of exactly-once for the user.

**Challenges.** A check followed by a send isn't atomic. Two consumers could both see zero at the same moment. *(extra)* Close the gap by inserting a "sending" row first with a unique constraint on `(notification_id, channel)` and only sending if the insert succeeded, and by passing our `notification_id` to providers that accept an idempotency key. There is still a tiny window where we crash right after the provider accepted but before we record it. That's the one case where a rare duplicate is accepted.

### 3) How do OTPs get through when a big campaign is running?

A marketing team queues 5 million promotional emails. A minute later a user asks for a login code. If both are in the same queue, the OTP waits behind millions of promotions, and the user gives up.

#### Bad solution: one queue for everything

**Approach.** All notifications go on one topic, processed in order.

**Challenges.** First in, first out. Urgent messages wait behind bulk ones. Kafka has no way to jump the line inside a topic.

#### Good solution: a priority field on each message *(extra)*

**Approach.** Tag each message with a priority and have consumers process high-priority ones first.

**Challenges.** Consumers still read a Kafka partition in order, so they'd have to read past millions of low-priority messages to find the urgent one. Priority inside one log doesn't really work.

#### Great solution: separate topics per priority and channel

**Approach.** The CDC publisher picks a topic from the priority and the channel. Each topic has its own consumer group, so urgent topics get dedicated workers that are never busy with promotions.

| Topic | What goes there | Target |
|---|---|---|
| `notifications.critical.{channel}` | OTPs, security and fraud alerts | Immediately, under 10 s |
| `notifications.standard.{channel}` | Order confirmations, shipping updates, receipts | Within ~5 min |
| `notifications.promotional.{channel}` | Marketing email, newsletters | Within ~30 min, rate limited |
| `notifications.bulk.{channel}` | Large campaigns (100k+ recipients) | Low priority, rate limited |
| `notifications.retry` | Failed sends waiting for another try | Backoff (see deep dive 5) |
| `notifications.dlq` | Sends that failed every retry | Manual investigation |

The source suggests worker counts in the order of 20 for critical, 30 for standard, 10 for promotional and 5 for bulk. The exact numbers don't matter. What matters is that a flood in one topic can't starve another.

**OTPs get their own path.** A dedicated **OTP Svc** generates a 6-digit code and stores it in Redis with a 5-minute expiry:

```text
SET otp:user123:login "123456" EX 300
```

It then sends a notification with priority `critical`, which lands on `notifications.critical.sms`. OTPs skip the normal rate limiter (or get their own larger bucket), because a user is staring at the login screen. When the user types the code, we compare it with the Redis value. If the key has expired, we ask them to request a new one.

**Challenges.** More topics to manage, and capacity planning per topic. If the critical consumers are idle most of the time, that's wasted capacity. It's a fair price for OTPs that always arrive.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CDC["CDC / Publisher<br/>- Picks topic by<br/>priority + channel"]
    QC[["notifications.critical.*"]]
    QS[["notifications.standard.*"]]
    QP[["notifications.promotional.*"]]
    QB[["notifications.bulk.*"]]
    WC["Critical consumers<br/>- Dedicated, no waiting"]
    WS["Standard consumers"]
    WP["Promo + bulk consumers<br/>- Rate limited"]
    OTP["OTP Svc<br/>- Generates code<br/>- Redis, 5 min TTL"]
    OTP -->|"priority critical"| CDC
    CDC --> QC
    CDC --> QS
    CDC --> QP
    CDC --> QB
    QC --> WC
    QS --> WS
    QP --> WP
    QB --> WP
```

### 4) How do we stay under provider rate limits?

Providers cap how fast we can send. Go over and they return 429 (too many requests), or throttle or even suspend the account. We might have dozens of email workers, all sharing one SendGrid account.

#### Bad solution: send as fast as we can

**Approach.** Each consumer calls the provider as soon as it has a message.

**Challenges.** During a campaign we blow past the limit, get a wall of 429s, and those failures flood our retry topic. Urgent messages get rejected along with promotions.

#### Good solution: a limiter inside each worker *(extra)*

**Approach.** Each worker allows itself a share of the limit, for example 50 per second split across 10 workers is 5 each.

**Challenges.** The shares are wrong as soon as we add or remove workers, which autoscaling does constantly. Some workers sit idle while others are throttled.

#### Great solution: a shared token bucket in Redis

**Approach.** A **token bucket** is a counter that refills at a steady rate. Each send takes one token. If the bucket is empty, you wait. We keep one bucket per provider in Redis, such as `rate_limit:email:sendgrid`, with a capacity and refill rate that match the provider's limit. A small Lua script does "check and take a token" in one atomic step, so many workers can share it safely.

If the bucket is empty, the consumer slows down. That's **backpressure**: messages simply wait in Kafka, which can hold millions of them, and the lag grows until the provider has room again.

On top of that:

- **Multiple providers.** Use SendGrid as primary and Amazon SES as a fallback, or split traffic between them. Two accounts means double the capacity.
- **Circuit breaker.** If a provider's failure rate goes above a threshold (the source suggests 50%), stop calling it for a while and send everything to the fallback.
- **Bulk APIs.** SendGrid can take up to 1,000 recipients in one call. For campaigns this cuts API calls by about 1000 times.
- **Priority.** Critical messages bypass the shared bucket or get a separate one, so a campaign can't eat the OTP budget.

**Challenges.** Every send now makes a Redis call, and Redis becomes something we must keep up. If a provider is the real bottleneck, rate limiting only makes the wait orderly. It doesn't make it shorter. For that you need a higher plan or more providers.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    Q[["Notification Queue<br/>(Kafka)"]]
    EM["Email Svc Provider<br/>- Takes a token<br/>before each send"]
    RL[("Rate Limiter<br/>- Redis token bucket<br/>- rate_limit:email:sendgrid")]
    SG["SendGrid<br/>(primary)"]
    SES["AmazonSES<br/>(fallback)"]
    Q --> EM
    EM -->|"take token"| RL
    EM --> SG
    EM -->|"circuit open"| SES
```

### 5) What happens when a send fails?

Some failures are temporary: a timeout, a 429, a network error. Some are permanent: the email address doesn't exist, the phone number is invalid, or the app was uninstalled. We should retry the first kind and never the second.

#### Bad solution: retry straight away in a loop

**Approach.** If the call fails, try again immediately, a few times.

**Challenges.** If the provider is overloaded, hammering it makes things worse. And while one worker loops on a failing message, everything behind it on that partition waits.

#### Good solution: retry with backoff inside the consumer *(extra)*

**Approach.** Sleep 1 second, then 2, then 4, and so on before each retry.

**Challenges.** Better for the provider, but the worker is still blocked, so the partition stalls. A long outage would freeze the whole topic.

#### Great solution: a retry topic with exponential backoff and a dead letter queue

**Approach.** When a temporary failure happens, the consumer publishes the message to `notifications.retry` with a `retry_count` and the time it's next due, then moves on. A retry consumer resends each message when it's due, waiting longer each time: **1 minute, then 5, then 15**. That's at most 3 retries over about 30 minutes.

After the third failure, the message goes to a **dead letter queue** (`notifications.dlq`), a parking lot for messages that keep failing, and the ops team gets an alert.

Permanent failures are never retried. We mark the row **FAILED** with the reason:

- Email bounced with "550 user not found", or the phone number is invalid.
- The user unsubscribed in the meantime.
- APNs returns **410 Gone** or FCM says the token is invalid. The app was uninstalled, so we also **delete that device token** to avoid trying it again.

**Challenges.** Kafka doesn't support delayed delivery natively, so the retry consumer has to hold messages until they're due. *(extra)* A common trick is one topic per delay (`retry.1m`, `retry.5m`, `retry.15m`), where the consumer just pauses until the head message is due. Also, retrying an OTP after 15 minutes is pointless since the code has expired. Critical messages should have shorter retries, or fall back to another channel.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    PRV["SMS / Email / inAPP<br/>Svc Providers"]
    RT[["notifications.retry<br/>- 1 min, 5 min, 15 min"]]
    RC["Retry consumer<br/>- Resends when due<br/>- Counts attempts"]
    DLQ[["notifications.dlq<br/>- After 3 failures<br/>- Alerts ops"]]
    NDB[("Notifications DB<br/>- FAILED + reason")]
    PRV -->|"temporary failure"| RT
    RT --> RC
    RC -->|"retry"| PRV
    RC -->|"retry_count 3"| DLQ
    PRV -->|"permanent failure"| NDB
```

### 6) How do we keep template and preference lookups fast?

Every send needs a template and a preference check. At 17k sends a second, hitting Postgres for both is wasted work, since templates rarely change and preferences change once in a while.

#### Bad solution: read the database every time

**Approach.** Query Template DB and UserPref DB on each send.

**Challenges.** Tens of thousands of identical reads per second on small tables. It adds latency to every send, and a slow database slows the whole pipeline.

#### Good solution: cache in Redis with a TTL

**Approach.** Cache templates as `template:{templateId}:{version}` for an hour and preferences as `user_pref:{userId}` for 24 hours. On a miss, read the database and fill the cache. The source expects around a 95% hit rate for templates.

Templates are safe to cache because each version is **immutable**. A change creates a new version with a new key, so the cache can never serve old content for a version.

**Challenges.** Preferences are not immutable. If a user turns off SMS, the cached copy could say "SMS on" for up to 24 hours. Sending a message someone explicitly opted out of is a bad experience and, for SMS and email, can be a legal problem.

#### Great solution: update the cache from preference change events

**Approach.** When a preference changes, the User Preference Svc publishes an event to a Kafka topic `user_preference`. A **User Pref Consumer** reads it, writes the database and updates the **userpref cache** right away. The provider services read preferences from this cache, so a change takes effect within seconds, while the long TTL still keeps the hit rate high.

**Challenges.** The update is now asynchronous, so there's a short gap of a second or two before the cache catches up. That fits our "availability over consistency" requirement. *(extra)* Checking preferences again in the provider service right before sending also catches the case where a scheduled notification was created days before the user opted out.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    GW["API Gateway & Load Balancer"]
    UPS["User Preference Svc"]
    UK[["Kafka<br/>(topic: user_preference)"]]
    UPC["User Pref Consumer<br/>- Writes DB<br/>- Refreshes cache"]
    UPDB[("UserPref DB<br/>- Postgres")]
    UC[("userpref cache<br/>- Redis, 24h TTL")]
    PRV["SMS / Email / inAPP<br/>Svc Providers"]
    GW -->|"updatePreferences()"| UPS
    UPS --> UK
    UK --> UPC
    UPC --> UPDB
    UPC --> UC
    PRV -->|"check preferences"| UC
```

### 7) How do we scale to 1M+ notifications a minute?

#### Bad solution: one big database and a fixed number of workers

**Approach.** Bigger Postgres box, a fixed pool of consumers.

**Challenges.** The notifications table grows by up to a billion rows a day, queries slow down, and a fixed pool is either idle most of the time or overwhelmed at peak.

#### Great solution: partition, autoscale and batch

**Approach.**

- **Partition the tables by time.** Notifications by `created_at` (one partition per month, such as `notifications_2026_01`), delivery_status by `sent_at`. Move partitions older than 6 months to S3. Dropping an old partition is instant, unlike deleting billions of rows. The source drawing also marks `client_id` as a partition key, which keeps each client's data together.
- **Autoscale consumers on lag.** If a topic has more than, say, 1,000 unprocessed messages, add consumer instances. With 100 partitions, up to 100 consumers can work in parallel, so throughput grows nearly linearly.
- **Batch bulk campaigns.** Insert campaign rows 1,000 at a time and use provider bulk APIs.
- **Process webhooks asynchronously.** Reply 200 immediately and update delivery_status in batches of around 100 rows.
- **Aggregate reports instead of counting on demand.** Bump Redis counters for live numbers (sent today, delivered per template), and run an hourly job (Spark or Flink in the source) that rolls up delivery_status into the analytics store.

**Challenges.** More moving parts to watch. Autoscaling can't beat provider limits, so at the true peak the queue simply grows and drains when it can. That's expected, and it's why priority topics matter.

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
    CL["Clients<br/>(Amazon/Uber)"]
    GW["API Gateway & Load Balancer<br/>- authentication & authorization<br/>- rate limiting<br/>- routing (round-robin)"]
    TS["Template Svc<br/>- CRUD, versions"]
    TDB[("Template DB<br/>- Postgres<br/>- cached in Redis")]
    NS["Notification Svc<br/>- Fetches + renders template<br/>- Checks preferences<br/>- Writes notification + outbox"]
    OB[("Notifications +<br/>Notification Outbox<br/>- Postgres, one transaction<br/>- partitioned by month")]
    CDC["CDC<br/>- Publishes outbox rows"]
    Q[["Notification Queue (Kafka)<br/>- critical / standard<br/>- promotional / bulk<br/>- retry / dlq"]]
    OTP["OTP Svc<br/>- Code in Redis, 5 min"]
    SMS["SMS Svc Provider"]
    EM["Email Svc Provider"]
    IA["inAPP Svc Provider"]
    RL[("Rate Limiter<br/>- Redis token bucket")]
    TW["Twilio/MSG91"]
    SG["SendGrid/AmazonSES"]
    FA["FCM/APNS"]
    DEV["End User"]
    DK[["Kafka<br/>(delivery_status)"]]
    DC["Dlvy Cons<br/>- Updates status"]
    BQ[("Notification Evnt<br/>(BQ)")]
    RS["Reporting Svc"]
    UPS["User Preference Svc"]
    UK[["Kafka<br/>(user_preference)"]]
    UPC["User Pref Consumer"]
    UPDB[("UserPref DB<br/>- Postgres")]
    UC[("userpref cache<br/>- Redis")]
    CL --> GW
    GW -->|"templates CRUD"| TS
    GW -->|"send, getStatus"| NS
    GW -->|"updatePreferences()"| UPS
    GW -->|"reports"| RS
    TS --> TDB
    NS -->|"read"| TS
    NS -->|"write"| OB
    NS -->|"read"| UC
    CDC -->|"read outbox"| OB
    CDC -->|"publish"| Q
    OTP -->|"critical"| NS
    Q --> SMS
    Q --> EM
    Q --> IA
    SMS --> RL
    EM --> RL
    SMS --> TW
    EM --> SG
    IA --> FA
    TW -.->|"SMS"| DEV
    SG -.->|"email"| DEV
    FA -.->|"push"| DEV
    SMS --> DK
    EM --> DK
    IA --> DK
    DK --> DC
    DC -->|"update status"| OB
    DC --> BQ
    RS -->|"read"| BQ
    UPS --> UK
    UK --> UPC
    UPC --> UPDB
    UPC --> UC
```

| Component | What it does |
|---|---|
| API Gateway & Load Balancer | Authentication and authorization, per-client rate limiting, routing |
| Template Svc + Template DB | Template CRUD with immutable versions. Cached in Redis for an hour |
| User Preference Svc | Accepts preference changes and publishes them to Kafka |
| User Pref Consumer + UserPref DB + userpref cache | Stores preferences and keeps the Redis cache fresh |
| Notification Svc | Fetches and renders the template, checks preferences, writes the notification and the outbox row in one transaction |
| Notifications + Notification Outbox (Postgres) | Source of truth for every notification and its status. Partitioned by month |
| CDC / Publisher | Moves outbox rows into the right Kafka topic. At-least-once |
| Notification Queue (Kafka) | Separate topics per priority and channel, plus retry and dead letter topics |
| OTP Svc | Generates codes, stores them in Redis for 5 minutes, sends as critical |
| SMS / Email / inAPP Svc Providers | Idempotency check, rate limit, call the provider, handle failures and dead tokens |
| Rate Limiter (Redis) | Shared token bucket per provider |
| Twilio/MSG91, SendGrid/AmazonSES, FCM/APNS | The outside delivery networks |
| Kafka (delivery_status) + Dlvy Cons | Collects SENT, DELIVERED and FAILED events from providers and webhooks, updates status |
| Notification Evnt (BQ) + Reporting Svc | Analytics store and the service that reports on it |

### The whole flow, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant C as Order Service
    participant N as Notification Svc
    participant P as Postgres
    participant X as CDC Publisher
    participant K as Kafka
    participant E as Email Svc Provider
    participant S as SendGrid
    participant D as Dlvy Cons
    C->>N: POST /api/v1/notifications (order_confirmation, user123)
    N->>N: load template, check variables, check preferences, render
    N->>P: insert notification and outbox row in one transaction
    N-->>C: notificationId, status PENDING
    X->>P: read unpublished outbox rows
    X->>K: publish to notifications.standard.email
    X->>P: mark outbox row published
    K->>E: deliver message
    E->>E: idempotency check and take rate limit token
    alt provider accepts
        E->>S: send email
        S-->>E: 202 Accepted with msg_abc123
        E->>K: SENT event on delivery_status
        K->>D: SENT event
        D->>P: status SENT, insert delivery_status row
        S->>D: webhook delivered for msg_abc123 (via handler and Kafka)
        D->>P: status DELIVERED
    else temporary failure
        E->>K: publish to notifications.retry with retry_count 1
    end
```

### Notification lifecycle *(extra)*

The statuses come from the source. The diagram is ours.

```mermaid
stateDiagram-v2
    [*] --> PENDING: send now
    [*] --> SCHEDULED: scheduledAt in the future
    SCHEDULED --> PENDING: time reached
    SCHEDULED --> CANCELLED: client cancels
    PENDING --> SENT: provider accepted
    PENDING --> FAILED: permanent error or retries used up
    SENT --> DELIVERED: provider confirms
    SENT --> FAILED: bounce or invalid number
    DELIVERED --> [*]
    FAILED --> [*]
    CANCELLED --> [*]
```

---

## More Follow-up Questions *(extra)*

**How does an in-app notification reach a user who has the app open?**
Save it to the user's inbox table so it shows up next time they open the app. If they're online right now, also push it over an open WebSocket or SSE connection. If not, fall back to a push notification.

**A user has a phone, a tablet and a browser. What happens?**
The source sends to every device token the user has and writes one delivery_status row per device. Tokens that come back invalid are removed.

**How do you avoid spamming a user?**
Add frequency caps per user and type, for example at most 3 promotions a day, using a Redis counter that expires daily. Respect quiet hours in the user's time zone by turning promotions sent at night into scheduled ones for the morning. Never apply these to OTPs or security alerts.

**Why Kafka and not SQS or RabbitMQ?**
Kafka handles very high throughput, keeps messages for days so we can replay them, and lets several consumer groups read the same stream. SQS would also work and has built-in delay and dead letter queues, which makes retries easier. Either is a fine answer if you explain the trade-off.

**What about legal rules?**
Promotional emails need an unsubscribe link (CAN-SPAM). SMS needs prior opt-in and a "Reply STOP" line (TCPA). Users can ask for their data to be deleted (GDPR). The preference check is where most of this is enforced.

**How do you test a new template safely?**
Because versions are immutable, you can send 50% of traffic to version 1 and 50% to version 2, compare delivery and click rates, and roll back by marking the old version active again.

**What if a client sends the same request twice?**
Use the client's idempotency key. Store it with a unique index, and return the existing `notificationId` on a repeat.

**SMS is longer than 160 characters?**
It gets split into several parts, and you pay per part. Keep SMS templates short and use a link for details.

---

## What is Expected at Each Level? *(extra)*

The source doesn't break this down by level. This is a reasonable guide in the same spirit as other breakdowns.

**Mid-level (E4).** A clear API, the main entities, and a working design with templates, preferences and a queue between accepting and sending. Knowing that providers can fail and that you need retries. It's fine if the interviewer drives the deep dives.

**Senior (E5).** Move quickly through the high-level design, then go deep on at least two of: the outbox pattern for no lost messages, idempotent consumers, priority topics for OTPs, and provider rate limiting. Explain why at-least-once plus idempotency is the practical target.

**Staff+ (E6+).** Raise the dual write problem before being asked, cover retries with backoff and a dead letter queue, provider failover with circuit breakers, cache freshness for preferences, and data retention through partitioning. Talk about compliance and cost, not just mechanics.

---

## Common Mistakes

- Writing to the database and publishing to Kafka as two separate steps. This loses notifications when the service crashes in between.
- Assuming the queue delivers each message exactly once, with no idempotency check before sending.
- Putting OTPs in the same queue as marketing email, so they wait behind a campaign.
- Ignoring provider rate limits, or rate-limiting inside each worker instead of with a shared counter.
- Retrying permanent failures like bounced emails or uninstalled apps, or retrying in a tight loop.
- Skipping the preference check, or caching preferences so long that opt-outs are ignored.
- Editing templates in place, so you can't tell what content was actually sent.
- Making the client wait while we call SendGrid or Twilio.
- *(extra)* Trusting a `clientId` in the request body instead of the authenticated API key.

<!-- QUIZ-START -->

---

## Quiz & Flashcards <a id="quiz-and-flashcards"></a>

> Also available as a separate file: [16-notification-system-quiz.md](16-notification-system-quiz.md). All topics together: [00-all-topics-quiz.md](00-all-topics-quiz.md). Click each item to reveal the answer.

### Flashcards

<details><summary><b>1.</b> Who are the "client services" and who are the "end users" in this system?</summary>

Client services are the apps that call our platform, like an Amazon order service or an Uber trip service. End users are the people who receive the messages. The two are kept apart in the API and the data model.

</details>

<details><summary><b>2.</b> Which four channels must the system support?</summary>

Email, SMS, push and in-app.

</details>

<details><summary><b>3.</b> Roughly how many notifications per second is "1M+ per minute", and why can real sends be higher?</summary>

About 17k per second. Many requests ask for two or three channels, so the actual number of sends can be 30k to 50k per second.

</details>

<details><summary><b>4.</b> What example provider limits does the source quote?</summary>

About 100 SMS/s on a Twilio account, 50 emails/s on a basic SendGrid plan and 10k pushes/s on FCM. These limits, not our API, are the real ceiling.

</details>

<details><summary><b>5.</b> Why does one request for email and push become two notification rows?</summary>

The model stores one row per channel. That way each channel can succeed or fail on its own.

</details>

<details><summary><b>6.</b> Why are templates never edited in place?</summary>

An update creates a new version instead. This gives an audit trail of what was sent, easy rollback, A/B tests between versions, and safe caching.

</details>

<details><summary><b>7.</b> Why is `delivery_status` indexed on `provider_message_id`?</summary>

Provider callbacks only tell us their own message id, not ours. The index lets the delivery consumer find the right row quickly.

</details>

<details><summary><b>8.</b> Where should the `clientId` come from, and why?</summary>

From the API key or JWT that the gateway checks, not from the request body. Otherwise one client could read or change another client's users.

</details>

<details><summary><b>9.</b> What does the Notification Svc do if a required template variable like `name` is missing?</summary>

It returns a 400 with a clear message. It does not send a message that says "Hi {{name}}".

</details>

<details><summary><b>10.</b> What is the "dual write problem" here?</summary>

We write a row to Postgres and publish to Kafka as two separate steps. If the service crashes between them, the two systems disagree and a notification can be lost.

</details>

<details><summary><b>11.</b> In one sentence, what is the transactional outbox pattern?</summary>

Insert the notification row and an outbox row in one database transaction, then let a separate CDC or publisher process move unpublished outbox rows into Kafka and mark them published.

</details>

<details><summary><b>12.</b> Does the outbox give exactly-once or at-least-once delivery to Kafka?</summary>

At-least-once. The publisher can crash after publishing but before marking the row, so it publishes the same message again on restart.

</details>

<details><summary><b>13.</b> How do idempotent consumers stop duplicate sends?</summary>

Before sending, the consumer checks if a delivery_status row already exists for this notification and channel, and skips it if so. A unique constraint on `(notification_id, channel)` closes the race between two consumers.

</details>

<details><summary><b>14.</b> How is an OTP stored, and for how long?</summary>

The OTP Svc creates a 6-digit code and stores it in Redis with a 5-minute expiry, for example `SET otp:user123:login "123456" EX 300`.

</details>

<details><summary><b>15.</b> What is a token bucket?</summary>

A counter that refills at a steady rate. Each send takes one token, and if the bucket is empty you wait.

</details>

<details><summary><b>16.</b> What is backpressure in this design?</summary>

When the rate-limit bucket is empty, consumers slow down and messages wait in Kafka. The lag grows until the provider has room again.

</details>

<details><summary><b>17.</b> What is the retry schedule, and what happens after it runs out?</summary>

Retries wait 1 minute, then 5, then 15, so at most 3 retries over about 30 minutes. After that the message goes to the dead letter queue and ops get an alert.

</details>

<details><summary><b>18.</b> What should happen when APNs returns 410 Gone?</summary>

The app was uninstalled. Mark the send FAILED, do not retry, and delete that device token.

</details>

<details><summary><b>19.</b> What are the cache TTLs for templates and preferences?</summary>

Templates are cached for 1 hour and preferences for 24 hours. The source expects about a 95% hit rate for templates.

</details>

<details><summary><b>20.</b> How are the notifications tables kept manageable over time?</summary>

They are partitioned by time, one partition per month, and partitions older than 6 months are moved to S3. Dropping an old partition is instant, unlike deleting billions of rows.

</details>

### Quiz

**1. Which of these is out of scope for the notification system?**

- A) Scheduling a notification for later
- B) Building our own SMS and email delivery networks
- C) Tracking delivery status
- D) Managing templates with placeholders

<details><summary>Answer</summary>

**B.** We use providers like SendGrid, Twilio, FCM and APNs instead of building delivery networks. Scheduling (A) is a core requirement, not out of scope.

</details>

**2. Which trade-off does the system choose in its non-functional requirements?**

- A) Consistency over availability, so status is always exact
- B) Exactly-once delivery with no duplicates ever
- C) Low latency for all messages, including promotions
- D) Availability over consistency, so status can be a few seconds behind

<details><summary>Answer</summary>

**D.** The system favours availability, and it's fine if the delivery status lags a little. Option B is wrong because the target is at-least-once delivery, made to feel like exactly-once through idempotency.

</details>

**3. Why does the high-level design add Kafka between the Notification Svc and the providers?**

- A) So the client gets an id back right away and messages wait safely if a provider is down
- B) So providers can call our webhooks faster
- C) So we no longer need a database
- D) So templates can be rendered inside Kafka

<details><summary>Answer</summary>

**A.** Kafka is a durable buffer between "accepted" and "sent". The client no longer waits on SendGrid, and an outage doesn't fail the request. Option C is wrong because the Notifications DB is still the source of truth.

</details>

**4. The interviewer asks: "Your service saved the notification, then crashed before publishing to Kafka. What happens and how do you fix it?" What is the best answer?**

- A) Nothing is lost, because Kafka retries the publish by itself
- B) Publish to Kafka first, then save the row
- C) The row stays PENDING forever; use a transactional outbox so both rows commit together and a publisher moves them to Kafka
- D) Add a longer timeout to the Kafka client

<details><summary>Answer</summary>

**C.** This is the dual write problem, and the outbox is the great solution. Option B just flips the problem: Kafka then has a message with no row behind it.

</details>

**5. What is the main weakness of the "good" sweeper solution that republishes rows stuck in PENDING?**

- A) It cannot run on Postgres
- B) "Too long" is a guess: short causes duplicates, long makes OTPs wait, and it scans the big main table
- C) It needs exactly-once Kafka
- D) It only works for scheduled notifications

<details><summary>Answer</summary>

**B.** The sweeper works but its threshold is a guess, and it scans the large table. Option C is wrong because the sweeper doesn't depend on exactly-once at all.

</details>

**6. Why is "trust the queue" a bad answer for avoiding duplicate sends?**

- A) Consumers restart often (deploys, scaling, crashes) and Kafka replays messages not yet committed
- B) Kafka deletes messages after one read
- C) Kafka can only have one consumer group
- D) The outbox already guarantees exactly-once

<details><summary>Answer</summary>

**A.** Every restart can replay the last few messages, so users get duplicate SMS and OTPs. Option D is wrong because the outbox is at-least-once and can republish.

</details>

**7. A marketing team queues 5 million promotional emails, and then a user asks for a login OTP. What is the great solution?**

- A) Put a priority field on each message in the same topic
- B) Process the topic faster with one big consumer
- C) Pause the campaign by hand
- D) Use separate topics per priority and channel, each with its own consumer group

<details><summary>Answer</summary>

**D.** Topics like `notifications.critical.sms` have dedicated workers that never wait behind promotions. Option A fails because consumers still read a Kafka partition in order and must read past millions of messages.

</details>

**8. Why is a rate limiter inside each worker only a "good" solution?**

- A) Workers cannot use Redis
- B) It sends too slowly even with one worker
- C) The per-worker share is wrong as soon as autoscaling adds or removes workers
- D) Providers don't allow client-side limits

<details><summary>Answer</summary>

**C.** Splitting 50/s across 10 workers gives 5 each, but the split breaks when the worker count changes, leaving some idle and others throttled. A shared Redis token bucket fixes this; option A is wrong because the great solution actually uses Redis.

</details>

**9. Why does the shared token bucket use a small Lua script in Redis?**

- A) To make "check and take a token" one atomic step so many workers can share it safely
- B) To store OTP codes
- C) To render templates
- D) To publish outbox rows to Kafka

<details><summary>Answer</summary>

**A.** Atomic check-and-take stops two workers from taking the same last token. Option B mixes it up with the OTP Svc, which also uses Redis but for a different reason.

</details>

**10. SendGrid's failure rate goes above 50%. What does the design do?**

- A) Retry every message immediately in a loop
- B) Open a circuit breaker and send traffic to the fallback provider, like Amazon SES
- C) Drop all email until SendGrid recovers
- D) Raise the token bucket refill rate

<details><summary>Answer</summary>

**B.** The circuit breaker stops calling a failing provider for a while and routes to the fallback. Option A makes an overloaded provider worse.

</details>

**11. Which failure should be retried?**

- A) Email bounced with "550 user not found"
- B) Invalid phone number
- C) User unsubscribed in the meantime
- D) A 429 or a network timeout

<details><summary>Answer</summary>

**D.** Timeouts and 429s are temporary, so they go to the retry topic. Options A to C are permanent failures that are marked FAILED and never retried.

</details>

**12. Why is "retry with backoff inside the consumer" not the great solution?**

- A) Backoff is not allowed by providers
- B) It retries too few times
- C) The worker sleeps, so the whole partition stalls behind the failing message
- D) It sends messages to the DLQ too early

<details><summary>Answer</summary>

**C.** A sleeping worker blocks everything behind it, and a long outage freezes the topic. The great solution publishes to a retry topic and moves on; option A is wrong because backoff is exactly what providers want.

</details>

**13. Why is caching templates safe, while caching preferences for 24 hours is risky?**

- A) Template versions are immutable, but a cached preference can ignore a recent opt-out
- B) Templates are smaller than preferences
- C) Preferences are never read on the send path
- D) Redis cannot store preferences

<details><summary>Answer</summary>

**A.** A changed template gets a new version and a new cache key, so old content is never served for a version. A user who turns off SMS could still get SMS for hours, which is bad and can be a legal problem; option C is wrong because preferences are checked on every send.

</details>

**14. How does the great solution keep the preference cache fresh?**

- A) Lower the TTL to one second
- B) Read Postgres on every send
- C) Clear the whole cache every hour
- D) The User Preference Svc publishes changes to a `user_preference` topic, and a consumer writes the DB and updates the cache right away

<details><summary>Answer</summary>

**D.** Changes take effect within seconds while the long TTL keeps the hit rate high. Option B is the bad solution: tens of thousands of identical reads per second.

</details>

**15. What separates a Staff+ (E6+) answer from a Senior (E5) answer?**

- A) Staff+ only needs a clear API and core entities
- B) Staff+ raises the dual write problem unprompted and covers DLQ retries, provider failover, preference cache freshness, retention and compliance
- C) Staff+ skips deep dives and focuses on the API
- D) Staff+ lets the interviewer drive the deep dives

<details><summary>Answer</summary>

**B.** Staff+ drives the hard topics without being asked and talks about compliance and cost. Option D describes a mid-level candidate, where it's fine for the interviewer to lead.

</details>

<!-- QUIZ-END -->
