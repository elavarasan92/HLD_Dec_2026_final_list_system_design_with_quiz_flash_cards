# Design a Notification System: Quiz & Flashcards

> Test yourself on [16-notification-system-detailed.md](16-notification-system-detailed.md). Click each item to reveal the answer.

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
