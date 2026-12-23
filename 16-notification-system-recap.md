# Design a Notification System: Quick Recap

> A 5-minute refresher. Full walkthrough: [16-notification-system-detailed.md](16-notification-system-detailed.md). Based on [Interview With Bunny](https://www.interviewwithbunny.com/systemdesign/15) ([video](https://youtu.be/Yv9q8d11Y7k)).

## The story in 30 seconds

A client service (say, an order service) calls us with a **template id**, a **recipient** and some **variables**. The **Notification Svc** fills in the template, checks the user's **preferences**, and saves the notification plus an **outbox** row in **one transaction**. A **CDC publisher** moves outbox rows into **Kafka**, on a topic picked by **priority and channel**, so OTPs never wait behind marketing mail. **SMS, Email and inAPP provider services** check they haven't sent it already, take a token from a shared **rate limiter**, and call Twilio, SendGrid or FCM/APNs. Temporary failures go to a **retry topic** with backoff, then a **dead letter queue**. Provider callbacks flow through a **delivery_status** topic to update status and feed **reporting**.

## Requirements

**Functional.** Clients should be able to:

1. Send a notification over email, SMS, push or in-app.
2. Create and manage templates with placeholders.
3. Send now or schedule for later.
4. Track delivery status and get reports.

And users should be able to:

5. Set preferences per channel and type, which the system must honour.

*Out of scope:* building our own delivery networks, a full campaign tool, open and click analytics, the in-app inbox UI.

**Non-functional.** The system should:

1. Handle 1M+ notifications per minute at peak.
2. Favour availability over consistency. Status can lag a little.
3. Deliver OTPs and other urgent messages within about 10 seconds.
4. Guarantee at-least-once delivery. Nothing is lost, failures are retried.

*Out of scope:* deep compliance work, monitoring, multi-region failover.

## Numbers worth remembering

- **1M per minute is about 17k per second**, and more sends than that once a request asks for several channels.
- Provider limits are the real ceiling. The source's examples: **Twilio ~100 SMS/s, SendGrid ~50 emails/s on a basic plan, FCM ~10k pushes/s**.
- OTP codes live in Redis for **5 minutes**. Retries back off **1, 5, 15 minutes**, then go to the DLQ.
- Template cache **1 hour**, preference cache **24 hours**. Notifications partitioned **monthly**, kept **6 months**.

## Entities and API

**User + Client**, **NotificationPreferences**, **NotificationContent**, **Template**, **DeliveryStatus** (plus a **Notifications_outbox** table for reliability).

```text
POST /api/v1/notifications                         { templateId, recipientId, variables,
                                                     channels?, priority?, scheduledAt? } -> notificationId
GET  /api/v1/notifications/{notificationId}/status                                         -> DeliveryStatus
POST /api/v1/templates                             { name, channel, subject?, body, variables[] } -> Template
GET  /api/v1/templates/{templateId}/{version}                                              -> Template
PUT  /api/v1/preferences                           { externalUserId, preferences }        -> Success/Error
```

The client id comes from the API key, not the body. Templates are versioned and never edited in place.

## High-level design, step by step

1. **Send.** Client to API Gateway to Notification Svc, which hands the message to the Notification Provider layer and on to SendGrid, Twilio or FCM/APNs.
2. **Templates.** The Template Svc stores versioned templates. The Notification Svc fetches the active one, checks all variables are present, and renders it.
3. **Preferences.** The User Preference Svc stores channels, types and do-not-disturb per user. The Notification Svc drops any channel or type the user turned off.
4. **Now or later.** Save every notification as PENDING or SCHEDULED, return the id right away, and send through Kafka to SMS, Email and inAPP provider services. A scheduler picks up due scheduled rows.
5. **Status and reporting.** Providers report SENT, then webhooks report DELIVERED or FAILED. These go through a delivery_status topic to the Dlvy Cons, which updates the database and writes events to BigQuery for the Reporting Svc.

## Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CL["Clients<br/>(Amazon/Uber)"]
    GW["API Gateway & Load Balancer<br/>- authentication & authorization<br/>- rate limiting<br/>- routing"]
    TS["Template Svc"]
    TDB[("Template DB")]
    NS["Notification Svc<br/>- Renders template<br/>- Checks preferences<br/>- Writes notification + outbox"]
    OB[("Notifications +<br/>Notification Outbox<br/>- Postgres")]
    CDC["CDC"]
    Q[["Notification Queue (Kafka)<br/>- critical / standard<br/>- promotional / bulk<br/>- retry / dlq"]]
    OTP["OTP Svc"]
    PRV["SMS / Email / inAPP<br/>Svc Providers<br/>- Idempotency check<br/>- Rate limit"]
    RL[("Rate Limiter<br/>- Redis")]
    EXT["Twilio/MSG91<br/>SendGrid/AmazonSES<br/>FCM/APNS"]
    DEV["End User"]
    DK[["Kafka<br/>(delivery_status)"]]
    DC["Dlvy Cons"]
    BQ[("Notification Evnt<br/>(BQ)")]
    RS["Reporting Svc"]
    UPS["User Preference Svc"]
    UK[["Kafka<br/>(user_preference)"]]
    UPC["User Pref Consumer"]
    UPDB[("UserPref DB")]
    UC[("userpref cache<br/>- Redis")]
    CL --> GW
    GW --> TS
    GW -->|"send, getStatus"| NS
    GW --> UPS
    GW --> RS
    TS --> TDB
    NS --> TS
    NS --> OB
    NS --> UC
    OTP -->|"critical"| NS
    CDC --> OB
    CDC -->|"publish"| Q
    Q --> PRV
    PRV --> RL
    PRV --> EXT
    EXT -.->|"email, SMS, push"| DEV
    PRV --> DK
    DK --> DC
    DC --> OB
    DC --> BQ
    RS --> BQ
    UPS --> UK
    UK --> UPC
    UPC --> UPDB
    UPC --> UC
```

## Deep dives: bad, good, great

**1. Never lose a notification.**
- *Bad:* save to the database, then publish to Kafka. A crash in between loses the message.
- *Good (extra):* a sweeper that republishes rows stuck in PENDING. Slow and causes duplicates.
- *Great:* **transactional outbox**. Insert the notification and an outbox row in one transaction. A CDC publisher pushes unpublished rows to Kafka and marks them published. At-least-once.

**2. Never send twice.**
- *Bad:* trust the queue.
- *Great:* **idempotent consumers**. Check delivery_status for this notification and channel before sending, and skip if it exists. At-least-once plus idempotency feels like exactly-once to the user.

**3. OTPs stuck behind campaigns.**
- *Bad:* one queue for everything.
- *Great:* **topics per priority and channel** (critical, standard, promotional, bulk) with their own consumers. A dedicated **OTP Svc** stores the code in Redis for 5 minutes and sends it as critical, skipping the normal rate limit.

**4. Provider rate limits.**
- *Bad:* send as fast as possible and eat 429s.
- *Good (extra):* a limiter in each worker. Wrong as soon as you autoscale.
- *Great:* a **shared Redis token bucket** per provider (atomic Lua script). Backpressure into Kafka, a fallback provider behind a **circuit breaker**, and **bulk APIs** for campaigns.

**5. Failed sends.**
- *Bad:* retry immediately in a loop.
- *Good (extra):* back off inside the consumer. Blocks the partition.
- *Great:* a **retry topic** with 1, 5, 15 minute backoff, then a **DLQ** and an alert. Never retry permanent failures (bounce, invalid number, APNs 410), and delete dead device tokens.

**6. Fast template and preference lookups.**
- *Bad:* read Postgres on every send.
- *Good:* Redis cache with a TTL. Templates are safe because versions are immutable. Preferences can be stale for hours.
- *Great:* preference changes go through a **user_preference** Kafka topic, and a consumer refreshes the cache right away.

**7. Scaling to 1M+ a minute.**
- *Bad:* one big database, fixed workers.
- *Great:* **partition tables by month** and archive after 6 months, **autoscale consumers on lag**, batch bulk sends and webhook updates, and pre-aggregate reports.

## Things worth saying out loud

- "We can't write to Postgres and Kafka atomically, so we write to an outbox table in the same transaction and publish from there."
- "At-least-once plus idempotent consumers is how the user sees each message once."
- "OTPs get their own topic and workers, so a marketing blast can't delay a login."
- "Providers are the bottleneck, not our API, so we rate-limit with a shared token bucket and let Kafka absorb the backlog."
- "Retry temporary failures with backoff, never permanent ones, and park the rest in a dead letter queue."
- "Templates are immutable versions, which makes caching, auditing and rollback easy."
- "Return the notification id right away. The client never waits on SendGrid."

## Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| In-app message to an online user? | Save it to the inbox, push over WebSocket if connected, otherwise send a push |
| User has three devices? | Send to every token, one delivery row per device, drop invalid tokens |
| Stop spamming users? | Per-user frequency caps in Redis and quiet hours, never for OTPs |
| Kafka or SQS? | Kafka for throughput and replay. SQS gives easy delays and DLQs. Both work |
| Client retries the same request? | Idempotency key with a unique index returns the same notificationId |
| Cancel a scheduled message? | Set it to CANCELLED, the scheduler skips it |

## What's expected at each level *(extra)*

- **Mid-level:** a working design with templates, preferences and a queue, plus some idea of retries.
- **Senior:** quick high-level design, then deep on at least two of outbox, idempotency, priority topics and rate limiting.
- **Staff+:** raise the dual write problem unprompted, and cover retries with a DLQ, provider failover, cache freshness, retention and compliance.

## Red flags

Writing to the database and Kafka separately. No idempotency check. OTPs in the same queue as marketing. Ignoring provider limits. Retrying bounces and dead tokens. Skipping or over-caching preferences. Editing templates in place. Making the client wait on the provider.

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
