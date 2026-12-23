# Design Netflix (OTT Video Streaming): Quick Recap

> A 5-minute refresher. Full walkthrough: [05-netflix-detailed.md](05-netflix-detailed.md). Based on [Interview With Bunny](https://www.interviewwithbunny.com/systemdesign/04) ([video](https://youtu.be/NH-f955mvGg)). Diagram style from [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/youtube).

## The story in 30 seconds

A creator uploads a raw file. We store it in **S3** and drop an event on **Kafka**. Workers **transcode** it into several resolutions, **chunk** each one into short segments that start on a keyframe, and write a **manifest** that lists them all. When a viewer presses play, the **Play Service** checks their **subscription** and returns a signed manifest URL. From then on our servers are out of the picture: the player pulls segments from the nearest **CDN** edge and picks the resolution **segment by segment** based on its network speed. Search runs on **Elasticsearch**, kept in sync by **CDC**. Payments are the only strongly consistent part.

## Requirements

**Functional.** Users should be able to:

1. Create an account and subscribe to a plan.
2. Search for movies and shows by title or name.
3. Watch in a resolution that suits their device and network, with little or no buffering.

And content creators should be able to:

4. Upload movies and shows with their metadata.

*Out of scope:* recommendations, resume playback (a deep dive if time allows), offline downloads, live streaming.

**Non-functional.** The system should:

1. Scale to 200M users, 20M daily users and 10k titles of about an hour each.
2. Be highly available for browsing, search and metadata (eventual consistency is fine).
3. Be strongly consistent for subscriptions and payments.
4. Start video in 2 to 3 seconds and keep buffering to a minimum, even on a weak network.

*Out of scope:* DRM, monitoring, disaster recovery.

## Numbers worth remembering

- **About 40 GB per one-hour title** (original plus all versions). 10k titles is about **400 TB**.
- **2M concurrent viewers at 5 Mbps = 10 Tbps** at peak. This is the number that forces a CDN.
- Video metadata is tiny: **about 50 MB** in total.
- Bitrates: **4K about 20 Mbps, 1080p 8, 720p 5, 480p 2.5, 360p 1.**
- Segments are **2 to 10 seconds**. The player keeps **20 to 40 seconds** buffered.
- CDN: **about 95% hit rate**, **10 to 50 ms** on a hit, about 200 ms on a miss.
- Transcoding a long 4K movie: **30 to 60 minutes**, in parallel on GPU machines.

## Entities and API

**User**, **User Metadata**, **Video**, **Video Metadata & Static Image**, plus **Subscription/Plan** and **Payment**.

```text
POST /v1/users/register            { name, email, password }        -> { userId, token }
GET  /v1/subscription/plans                                          -> Plan[]
POST /v1/subscriptions             { planId, paymentDetails }        -> Subscription
POST /v1/videos                    { title, description, genre, ...} -> { videoId, uploadUrl }
GET  /v1/videos/search?q={name}&page={n}                             -> VideoSummary[]
GET  /v1/videos/{videoId}                                            -> Video
GET  /v1/videos/{videoId}/play                                       -> { manifestUrl, resumeFrom? }
POST /v1/videos/{videoId}/progress { positionSeconds, deviceId }     -> 204
```

Video segments are not an API call. The player downloads them from the CDN. Never trust the client: the user comes from the token, and the price comes from the plan.

## High-level design, step by step

1. **Subscribe.** The User Service registers users (bcrypt passwords). The Subscription Service checks the plan, the Payment Service charges through a gateway, and we save an ACTIVE subscription with an end date.
2. **Upload.** The Uploader saves the raw file to S3 and the metadata as PROCESSING. The Video Encoder transcodes, the Chunker splits into segments and writes manifests, then saves the manifest URL and marks the title COMPLETED.
3. **Search.** The Search Service looks up titles in the Video Metadata DB and returns partial records.
4. **Watch.** The Play Service checks the subscription and returns the manifest URL. The player fetches the manifest, picks a resolution and downloads segments, switching up or down as the network changes.

## Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>(Web, Mobile, TV)<br/>- Picks resolution per segment"]
    CC["Content Creator<br/>Client"]
    CDN["CDN<br/>- Manifest file<br/>- Video chunks"]
    GW["Load Balancer +<br/>API Gateway<br/>- Routing<br/>- Rate Limiting<br/>- Authorization & Authentication"]
    US["User Service"]
    SR["Search Service"]
    PL["Play Service<br/>- Checks subscription<br/>- Returns manifest URL"]
    SS["Subscription Service"]
    PS["Payment Service"]
    PG["Payment Gateway"]
    PDB[("Payment DB")]
    KS[["Kafka<br/>subscription events"]]
    CO["Consumer"]
    NS["Notification Service"]
    UP["Uploader"]
    KV[["Kafka<br/>for video processing"]]
    VE["Video Encoder"]
    CH["Chunker"]
    S3[("S3<br/>- video files<br/>- image files")]
    ES[("Elastic Search")]
    R[("Redis<br/>- search cache<br/>- watch progress")]
    WH[("Watch History<br/>(Cassandra)")]
    UDB[("User DB (MySQL)<br/>User, Plan, Subscription")]
    VDB[("Video Metadata DB<br/>(MongoDB)")]
    C -.->|"manifest + chunks"| CDN
    CDN -.->|"in case of miss"| S3
    C --> GW
    CC --> GW
    GW --> US
    GW --> SR
    GW --> PL
    GW --> SS
    GW --> UP
    US --> UDB
    SR --> R
    SR --> ES
    VDB -->|"CDC"| ES
    PL --> R
    PL --> VDB
    PL --> UDB
    R -->|"batch"| WH
    SS --> PS
    PS --> PG
    PS --> PDB
    SS --> KS
    KS --> CO
    CO --> UDB
    KS --> NS
    UP --> S3
    UP --> VDB
    UP --> KV
    KV --> VE
    VE --> CH
    CH --> S3
    CH -->|"save the manifest file"| VDB
```

## Deep dives: bad, good, great

**1. Smooth playback when the network changes.**
- *Bad:* one big file per title. One quality, hard to seek, stalls on a weak network.
- *Good:* chunk into segments at one quality. Easy seeking, but one size doesn't fit every device or network.
- *Great:* **adaptive bitrate (HLS or DASH)**. Every resolution chunked at the same boundaries, each segment starting on a **keyframe**, and a master manifest listing them. The player measures speed and buffer and picks the resolution for each next segment. HLS (`.m3u8`, `.ts`) for Apple, DASH (`.mpd`, `.m4s`) for the rest.

**2. Delivering video worldwide.**
- *Bad:* serve segments from one S3 bucket. Slow far away, and it can't push 10 Tbps.
- *Good:* a **CDN** in front, with signed URLs that expire after about 4 hours. First viewer per region pays the miss, and launches stampede the origin.
- *Great:* **multi-tier CDN**: origin shield to collapse misses, pre-warm new releases, regional S3 buckets, long cache times with LRU. About 95% of requests never reach S3.

**3. Processing uploads.**
- *Bad:* transcode inside the upload request. Times out, and a crash loses everything.
- *Good:* multipart upload to S3, then a `video.uploaded` event on a queue for a worker. One worker doing everything is slow.
- *Great:* **parallel pipeline**: one job per resolution on GPU spot instances, auto-scaled on queue depth, safe to retry, status tracked on the title.

**4. Search.**
- *Bad:* `LIKE '%...%'` on the metadata DB. Full scan, no typos, no ranking.
- *Good:* Elasticsearch, written to by the app. Dual writes drift.
- *Great:* **Elasticsearch fed by CDC through Kafka**, title boosted, sorted by popularity, popular queries cached in **Redis** for 10 minutes. Under 100 ms.

**5. Subscriptions and payments.**
- *Bad:* trust the client's "payment done".
- *Good:* charge inside the request. Breaks on 3-D Secure, crashes and retries.
- *Great:* **payment intent plus a signed webhook**, idempotency check on `paymentId`, subscription and payment saved in one transaction, then `subscription.created` on Kafka for the user record and emails. 7-day grace period on failed renewals.

**6. Resume where you left off.**
- *Bad:* write every 10-second heartbeat to PostgreSQL (about 200k writes per second at peak).
- *Good:* write straight to Cassandra. Handles it, but every heartbeat is a disk write.
- *Great:* **Redis** holds the latest position (TTL 7 days), batched into **Cassandra** every 60 seconds. Play reads Redis for `resumeFrom`.

## Things worth saying out loud

- "Our servers never send video. They hand out a manifest, and the player pulls segments from the CDN."
- "10 Tbps at peak means the CDN isn't an optimisation, it's the only way this works."
- "Adaptive streaming switches quality at segment boundaries, so every segment must start on a keyframe."
- "Transcoding is slow and heavy, so it's always asynchronous and queue-based."
- "Everything can be eventually consistent except money. Subscriptions and payments get a transaction and an idempotent webhook."
- "The metadata DB is the source of truth. Search is a copy kept in sync by CDC."
- *(extra)* "Netflix runs its own CDN, Open Connect, with cache boxes inside internet providers."

## Quick follow-up answers

| Question | Short answer |
|---|---|
| Piracy? | DRM (Widevine, FairPlay, PlayReady), license server checks the subscription, signed URLs, watermarks |
| Cut costs? | High CDN hit rate, H.265 or AV1, 4K only for popular titles, storage tiers for old titles, spot instances |
| New season launch? | Pre-warm the CDN, scale ahead, preload the next episode's first segments |
| Screen limits? | Count active sessions per user on play, compare with the plan's `max_screens` |
| Region outage? | Multi-region replicas, DNS failover, the CDN keeps serving cached segments |
| Live streaming? *(extra)* | Encode and chunk continuously, shorter segments, a manifest that keeps changing |

## What's expected at each level *(extra)*

- **Mid-level:** a working high-level design that keeps video bytes off the API servers, and knowing that videos are transcoded and chunked.
- **Senior:** quick high-level design, then deep on at least two of adaptive streaming, CDN, the transcoding pipeline and search, plus a correct payment flow.
- **Staff+:** deep on three or more areas, raise bandwidth, launch-day and consistency problems before being asked, and talk about cost.

## Red flags

Streaming video through the app servers. Transcoding synchronously. No keyframe alignment. A single resolution. Heartbeats straight into a relational database. `LIKE` for search. Trusting the client about payments or `userId`.

<!-- QUIZ-START -->

---

## Quiz & Flashcards <a id="quiz-and-flashcards"></a>

> Also available as a separate file: [05-netflix-quiz.md](05-netflix-quiz.md). All topics together: [00-all-topics-quiz.md](00-all-topics-quiz.md). Click each item to reveal the answer.

### Flashcards

<details><summary><b>1.</b> What are the four core functional requirements?</summary>

Users can create an account and subscribe, creators can upload titles with metadata, users can search by title or name, and users can watch in a resolution that suits their device and network with little buffering.

</details>

<details><summary><b>2.</b> Which part of the system needs strong consistency, and which parts can be eventually consistent?</summary>

Subscriptions and payments need strong consistency, so a paying user gets access and nobody is charged twice. Browsing, search and video metadata can be eventually consistent.

</details>

<details><summary><b>3.</b> What peak bandwidth do the numbers give, and what does it force?</summary>

About 2M concurrent streams at 5 Mbps, which is roughly 10 Tbps. No fleet of app servers can push that, so video must come from a CDN.

</details>

<details><summary><b>4.</b> Roughly how much storage does the catalogue need?</summary>

About 40 GB per one-hour title (original plus all resolutions), so 10k titles come to about 400 TB. Plain blob storage handles that.

</details>

<details><summary><b>5.</b> Why is video metadata stored in MongoDB and users in MySQL?</summary>

Movies, episodes and documentaries carry different fields, so a flexible document schema avoids migrations. Users, plans, subscriptions and payments need transactions, so they go in a relational database.

</details>

<details><summary><b>6.</b> What does the Play Service return when the user presses play?</summary>

It checks the subscription, then returns a signed manifest URL (and an optional `resumeFrom`). It does not send any video bytes.

</details>

<details><summary><b>7.</b> What is a manifest file?</summary>

A small text file that lists every available resolution with its bitrate and, for each one, the URLs of its segments. The player reads it and downloads segments directly.

</details>

<details><summary><b>8.</b> What is the difference between transcoding, encoding and chunking?</summary>

Transcoding converts the video into other sizes (4K, 1080p, 720p...). Encoding compresses it with a codec like H.264 or H.265 at a chosen bitrate. Chunking cuts each version into 2 to 10 second segments plus a manifest.

</details>

<details><summary><b>9.</b> Why must every segment start with a keyframe?</summary>

A keyframe is a full picture that doesn't depend on earlier frames. Aligned keyframes at every segment boundary in every resolution let the player switch quality cleanly without glitches.

</details>

<details><summary><b>10.</b> How does the player decide which resolution to fetch next?</summary>

It measures throughput (segment size divided by download time) and checks its buffer, then picks a resolution that fits. If the buffer drops below about 10 seconds it steps down early.

</details>

<details><summary><b>11.</b> HLS vs DASH: what are the manifest formats and where does each play?</summary>

HLS (Apple) uses `.m3u8` and plays natively on Safari and iOS. DASH (MPEG open standard) uses `.mpd` and plays on Chrome, Firefox and Edge, but not Safari.

</details>

<details><summary><b>12.</b> What does an origin shield do?</summary>

It is a middle cache between CDN edges and S3. When many edges miss on the same segment, it turns those into a single origin request, cutting origin load by about 90%.

</details>

<details><summary><b>13.</b> Why does the Play Service hand out a signed CDN URL?</summary>

The signature proves the URL came from us and it expires after about 4 hours, so people can't share or hotlink it.

</details>

<details><summary><b>14.</b> Why are spot instances fine for transcoding?</summary>

Transcoding is a batch job and every job is safe to retry, because output paths are fixed by videoId, resolution and segment number. An interruption just means a retry that overwrites the same files.

</details>

<details><summary><b>15.</b> What is the problem with the app writing to both the metadata DB and Elasticsearch?</summary>

It is a dual write. If one write fails, the two drift apart and search quietly shows stale or missing titles.

</details>

<details><summary><b>16.</b> What does CDC give the search design?</summary>

Change data capture streams every change in the metadata DB into Kafka, and an indexer updates Elasticsearch. The DB stays the single source of truth and new titles are searchable within a second or two.

</details>

<details><summary><b>17.</b> Why is an idempotency check needed on the payment webhook?</summary>

Gateways retry webhooks. If we already processed that `paymentId`, we return 200 and stop, so the user isn't given a duplicate subscription or charged twice.

</details>

<details><summary><b>18.</b> What is a transactional outbox and why is it needed here?</summary>

Saving to the DB and then publishing to Kafka are two steps, and a crash between them loses the event. The outbox writes the event to a table in the same transaction, and a separate process publishes it.

</details>

<details><summary><b>19.</b> How many writes per second do resume heartbeats create at peak?</summary>

2M concurrent viewers sending one heartbeat every 10 seconds is about 200k writes per second, far too much for a single relational database.

</details>

<details><summary><b>20.</b> What separates a Staff+ candidate from a Senior one in this interview?</summary>

Senior goes deep on at least two areas and handles the payment flow correctly. Staff+ goes deep on three or more and raises problems like bandwidth, launch-day misses, dual writes, the outbox and cost before being asked.

</details>

### Quiz

**1. Where should video segments be downloaded from in the final design?**

- A) From the Play Service, which streams them over HTTP
- B) From the nearest CDN edge, which falls back to S3 on a miss
- C) Directly from the Video Metadata DB
- D) From the API Gateway, which caches them

<details><summary>Answer</summary>

**B.** Our servers only hand out a manifest; the player pulls segments from the CDN. Streaming through the Play Service (A) is a listed common mistake because app servers can't push 10 Tbps.

</details>

**2. A user pays, then closes the app before it reports back. In the "trust the client" design, what happens?**

- A) The webhook activates the subscription anyway
- B) The user is charged twice on next login
- C) The user paid but never gets access, and anyone could fake the "payment done" call
- D) The payment gateway automatically refunds the user

<details><summary>Answer</summary>

**C.** The server only learns about the payment from the client, so a closed app means no activation, and the call is easy to fake. A (webhook) is the great solution, not part of the bad one.

</details>

**3. Why is `WHERE title LIKE '%incep%'` a bad search approach?**

- A) A leading wildcard can't use an index, so every search scans every title, with no typo tolerance or ranking
- B) MongoDB does not support string comparison
- C) It returns results too quickly to cache
- D) It only works on numeric fields

<details><summary>Answer</summary>

**A.** The leading wildcard forces a full scan and gives no fuzzy matching or ranking. B is wrong; the issue is performance and quality, not missing support.

</details>

**4. The interviewer asks: "A big new season drops at midnight. What do you do?"**

- A) Disable the CDN so everyone gets the freshest copy from S3
- B) Transcode the episodes on demand when the first viewer presses play
- C) Switch search to strong consistency
- D) Pre-warm the CDN with the first episodes, scale API servers ahead, and preload the next episode's first segments

<details><summary>Answer</summary>

**D.** We know the launch time, so we push segments to edges early and avoid a stampede of misses on the origin. A would do the opposite and overload one S3 region.

</details>

**5. In the "good" upload solution (single worker off a queue), what is the main remaining problem?**

- A) The upload request times out after an hour
- B) One worker does all five resolutions one after another, and if it dies near the end the whole job restarts
- C) Raw files cannot be stored in S3
- D) Kafka can't hold events with a videoId

<details><summary>Answer</summary>

**B.** The queue fixes timeouts, but the work is serial and not resumable. A is the problem of the bad (inline) solution, which the queue already solves.

</details>

**6. Which plan rule does the Play Service enforce besides "is the subscription active"?**

- A) The user's preferred subtitle language
- B) Which CDN edge the user must use
- C) The plan's maximum resolution and maximum concurrent screens
- D) The codec the creator uploaded with

<details><summary>Answer</summary>

**C.** Plans define max resolution (Basic 720p, Standard 1080p, Premium 4K) and `max_screens`. B is wrong because DNS picks the nearest edge, not the plan.

</details>

**7. Why is the "great" resume design Redis plus batched writes to Cassandra, rather than Cassandra alone?**

- A) Redis absorbs the frequent heartbeats in memory, and Cassandra gets one batch every 60 seconds instead of a disk write per heartbeat
- B) Cassandra cannot handle writes at all
- C) Redis is the long-term source of watch history
- D) It makes progress strongly consistent

<details><summary>Answer</summary>

**A.** Most heartbeats are overwritten 10 seconds later, so keeping the hot position in Redis avoids wasted disk writes. B is wrong: Cassandra handles the load (that's the good solution), it's just wasteful.

</details>

**8. What is the trade-off accepted in the Redis-plus-Cassandra resume design?**

- A) Users must re-subscribe if Redis restarts
- B) Search results become stale
- C) Every resume reads from Cassandra
- D) If Redis crashes, up to a minute of positions can be lost

<details><summary>Answer</summary>

**D.** Batching every 60 seconds means a crash can lose the last minute; replicas and AOF make it rare. C is wrong because resume reads come from Redis.

</details>

**9. Why does the "good" synchronous payment solution fall short?**

- A) It never calls the payment gateway
- B) It stores payments in MongoDB
- C) 3-D Secure can't finish in one request, a crash after charging loses the subscription, and client retries can double-charge
- D) It trusts the client's price

<details><summary>Answer</summary>

**C.** Charging inside the request breaks on extra user steps, crashes and retries. D describes a separate mistake (prices always come from the plan), not this solution's weakness.

</details>

**10. In the great payment flow, what is written in one transaction?**

- A) The user's subscription status and the welcome email
- B) The ACTIVE subscription row and the payment record
- C) The Kafka event and the Elasticsearch index
- D) The payment intent and the client token

<details><summary>Answer</summary>

**B.** Subscription and payment are saved together so either both happen or neither does. A is wrong: the user record and email are updated later by a Kafka consumer and may lag a second.

</details>

**11. A user on 8 Mbps Wi-Fi drops to 3 Mbps mid-episode. What should the ABR player do?**

- A) Fetch the 480p version of the next segment and keep playing
- B) Pause and re-download the whole file at a lower bitrate
- C) Stay on 1080p and wait for the buffer to refill
- D) Ask the Play Service for a new manifest URL

<details><summary>Answer</summary>

**A.** The player switches resolution at the next segment boundary, so playback continues with a softer picture. C would drain the buffer and cause rebuffering.

</details>

**12. Why is Netflix's catalogue described as two different problems?**

- A) Search and recommendations need different databases
- B) Mobile and TV clients use different codecs
- C) Uploads and payments run in different regions
- D) A small read-heavy catalogue with a correct payment flow, versus a huge volume of video bytes that should never pass through our servers

<details><summary>Answer</summary>

**D.** Metadata is about 50 MB while video is about 400 TB and 10 Tbps at peak, so they need very different designs. A is wrong; recommendations are out of scope.

</details>

**13. How does the design enforce "2 screens at once" on the Standard plan?**

- A) Limit the number of devices that can register an account
- B) Rate-limit the API Gateway to two requests per second
- C) Track active playback sessions refreshed by heartbeats, and return 403 on play if the count already equals `max_screens`
- D) Give each signed URL a single-use token

<details><summary>Answer</summary>

**C.** Active sessions are counted on each play request and stale ones expire when heartbeats stop. A is wrong because the limit is on concurrent playback, not registered devices.

</details>

**14. Which caching rule fits video segments on the CDN?**

- A) Cache them for a long time (24 hours or more) with LRU eviction, and don't gzip them
- B) Cache them for 10 seconds because they change often
- C) Compress them with Brotli before caching
- D) Never cache them; only cache manifests

<details><summary>Answer</summary>

**A.** Segments never change once written and are already compressed, so long TTLs and no extra compression make sense. C is wrong: only manifests benefit from gzip or Brotli.

</details>

**15. The interviewer asks how to cut costs. Which answer best matches the doc?**

- A) Store only the 4K version and downscale on the client
- B) Raise the CDN hit rate, use H.265 or AV1, make 4K only for likely titles, tier old titles to cheaper storage, and use spot instances
- C) Serve all traffic from S3 to avoid CDN bills
- D) Drop adaptive streaming and keep one bitrate per title

<details><summary>Answer</summary>

**B.** Bandwidth dominates, so hit rate and better codecs are the main levers, plus storage tiers and spot capacity. C would be slower and couldn't handle 10 Tbps.

</details>

<!-- QUIZ-END -->
