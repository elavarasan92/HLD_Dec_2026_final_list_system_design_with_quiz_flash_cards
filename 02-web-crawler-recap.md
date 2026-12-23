# Design a Web Crawler: Quick Recap

> A 5-minute refresher. Full walkthrough: [02-web-crawler-detailed.md](02-web-crawler-detailed.md). Based on [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/web-crawler) ([video](https://youtu.be/1xHADtekTNg)).

## The story in 30 seconds

Seed URLs go on a **Frontier Queue (SQS)**. **Crawlers** take a URL, check **robots.txt** and a per-domain **rate limiter** in Redis, resolve DNS (cached), fetch the page and save the raw HTML to **S3**. The queue only carries a URL id, and the details live in a **Metadata DB**. A **Parsing Queue** feeds **Parsing Workers** that skip duplicate content by hash, save the text to S3 and put new links back on the frontier. Failed fetches retry with **exponential backoff** using SQS visibility timeouts, and give up into a **DLQ** after 5 tries. About **8 big machines** crawl **10B pages** in **under 5 days**.

## Requirements

**Functional.** The system should:

1. Crawl the web starting from a given set of seed URLs.
2. Extract text from each page and store it for later processing.

*Out of scope:* training the LLM, images and video, JavaScript-rendered pages, pages behind a login.

**Non-functional.** The system should be:

1. Fault tolerant: resume without losing progress.
2. Polite: follow robots.txt and don't overload sites.
3. Efficient: finish in under 5 days.
4. Scalable: handle 10B pages.

*Out of scope:* security, cost, legal compliance.

## Numbers worth remembering

- **10B pages**, **2 MB per page** (worst case, HTML alone is about 30 KB), done in **5 days**.
- One 200 Gbps machine: about **12,500 pages per second** in theory, about **3,750** at 30% use. That's **~31 days** alone, so **8 machines take ~3.9 days**.
- Politeness: **1 request per second per domain**. We still hit thousands of pages per second because we crawl millions of domains at once.
- Retry **5 times**, then DLQ. Max crawl **depth of 15 to 20** link hops.
- DNS ate up to **70%** of thread time in the Mercator crawler.

## Interface and data flow

**Input:** seed URLs. **Output:** text extracted from web pages.

1. Take a URL from the frontier and resolve its IP with DNS.
2. Fetch the HTML.
3. Extract the text.
4. Store the text.
5. Add the page's links to the frontier.
6. Repeat.

*(extra)* Entities if asked: **URL**, **Domain**, **Raw HTML**, **Text data**.

## High-level design, step by step

1. **Crawl from seeds.** Seed URLs go on the Frontier Queue. A Crawler takes a URL, resolves DNS, fetches the page and puts the links it finds back on the queue.
2. **Extract and store text.** The same Crawler extracts the text and writes it to S3. Simple, but one failure loses everything and nothing stops us hammering a site.

## Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    FQ[["Frontier Queue (SQS)"]]
    DLQ[["DLQ"]]
    CR["Crawler<br/>- fetch &store<br/>webpage"]
    RD[("Rate<br/>limiter &<br/>DNS Cache<br/>- Just use same Redis<br/>cluster")]
    DNS["DNS"]
    WP["Webpage"]
    S3[("S3 HTML<br/>Data")]
    subgraph META["URL Metadata"]
        URL["URL<br/>- id<br/>- url<br/>- s3Link<br/>- lastCrawlTime<br/>- hash (GSI)<br/>- depth"]
        DOM["Domain<br/>- domain<br/>- lastCrawlTime<br/>- robots"]
    end
    PQ[["Parsing Queue (SQS)"]]
    PW["Parsing worker<br/>- check hash first"]
    FQ --> CR
    CR -.->|"Retry on failure<br/>w/ backoff"| FQ
    FQ --> DLQ
    CR --> RD
    CR --> DNS
    CR --> WP
    CR -->|"Save raw HTML"| S3
    CR -->|"Update URL status"| META
    CR --> PQ
    PQ -->|"Fetch s3 url"| PW
    PW -->|"1. Download HTML from S3<br/>2. Save parsed text to S3"| S3
    PW --> META
    PW -->|"Put extracted Urls<br/>back on the queue"| FQ
```

## Deep dives: bad, good, great

**1. Fault tolerance.**
- First, **split the crawler into stages**: a Crawler that fetches and saves raw HTML, and a Parsing Worker that extracts text and links. A queue sits between them. Put only the URL id on the queue, never the HTML. Bonus: we can re-parse later without refetching.
- *Bad:* retry with an in-memory timer. It dies with the crawler, and a few seconds is rarely enough.
- *Good:* a Kafka retry topic where each message carries its next retry time. Works, but we build and run it ourselves.
- *Great:* **SQS visibility timeout**. On failure, `ChangeMessageVisibility` based on `ApproximateReceiveCount` gives exponential backoff. A redrive policy sends the message to a **DLQ after 5 tries**.
- Crawler crash: the message stays in the queue (uncommitted Kafka offset, or SQS visibility timeout runs out), so another crawler picks it up.

**2. Politeness.**
- Store each domain's parsed **robots.txt** in a Domain table. If a URL is disallowed, ack it and move on.
- Respect `Crawl-delay` with the domain's last crawl time. If it's too soon, push the message back with `ChangeMessageVisibility` (not `DelaySeconds`, which only works on new messages).
- Stop two crawlers hitting one domain at once with a Redis `SET NX` lock whose TTL equals the crawl delay.
- **1 request per second per domain** with a sliding-window limiter in Redis, plus **jitter** so waiting crawlers don't all retry at the same moment.

**3. Scale and efficiency.**
- **Crawlers:** I/O bound. 8 network-optimised machines at 30% of 200 Gbps finish in about 3.9 days.
- **Parsing Workers:** autoscale on Parsing Queue length (Lambda, Fargate).
- **DNS:** cache lookups and round-robin across **several DNS providers**.
- **URL dedup:** check the Metadata DB before enqueuing.
- **Content dedup.** *Good:* store the content hash with an index (GSI). Simple, and the author's actual pick. *Great:* a **Bloom filter** in RedisBloom. Fast, but can give false positives and is probably overkill.
- **Crawler traps:** store `depth` (link hops from the seed) and stop past 15 to 20.

## Things worth saying out loud

- "This is a data-processing problem, so I'll start with the system interface and the data flow, not a user API."
- "Break it into pipeline stages so a failed fetch doesn't throw away other work."
- "The queue carries a URL id. Big payloads go to S3."
- "SQS visibility timeouts give us retries with backoff and politeness delays almost for free."
- "Each domain gets at most one request a second, but we crawl millions of domains in parallel."
- "Don't forget DNS. Cache it, and use more than one provider."
- "A hash index is enough for dedup. A Bloom filter works, but it's probably overkill."
- "I'll leave scaling for last, once I can see the whole pipeline."

## Quick follow-up answers

| Question | Short answer |
|---|---|
| JavaScript-rendered pages? | Render them in a headless browser like Puppeteer |
| Monitoring? | Datadog or New Relic on crawlers and parsers, with alerts |
| Huge files? | HTTP `HEAD` first, skip if `Content-Length` is over ~10 MB |
| Continuous re-crawling? | Add a URL Scheduler that picks URLs from the Metadata DB by last crawl time and popularity |
| Priority crawling? | Several SQS queues by priority, poll the high one first. In Kafka, one topic per priority |
| *(extra)* Same page, different URLs? | Normalise URLs and honour `rel="canonical"` before deduping |
| *(extra)* Near-duplicate pages? | SimHash or MinHash fingerprints |

## What's expected at each level

- **Mid-level:** the data flow, a working simple design, and the basics of politeness and robots.txt. Some idea of scaling.
- **Senior:** a quick high-level design, then real detail on politeness and robots.txt, and on scaling to finish in 5 days, with clear trade-offs.
- **Staff+:** deep on three or more areas, raise problems before you're asked, and bring real-world experience.

## Red flags

One crawler doing everything. HTML on the queue. In-memory retry timers. Ignoring robots.txt or rate limiting per crawler instead of per domain. No jitter. Forgetting DNS. Deduping only by URL. No depth limit for crawler traps.

<!-- QUIZ-START -->

---

## Quiz & Flashcards <a id="quiz-and-flashcards"></a>

> Also available as a separate file: [02-web-crawler-quiz.md](02-web-crawler-quiz.md). All topics together: [00-all-topics-quiz.md](00-all-topics-quiz.md). Click each item to reveal the answer.

### Flashcards

<details><summary><b>1.</b> What are the two core functional requirements of the crawler?</summary>

Crawl the web starting from a given set of seed URLs, and extract the text from each page and store it for later processing.

</details>

<details><summary><b>2.</b> Name three things that are out of scope functionally.</summary>

Actually training the LLM, non-text content like images and videos, JavaScript-rendered dynamic pages, and pages behind a login.

</details>

<details><summary><b>3.</b> What are the four non-functional requirements?</summary>

Fault tolerance, politeness (follow robots.txt and don't overload servers), efficiency (finish in under 5 days), and scalability (handle 10 billion pages).

</details>

<details><summary><b>4.</b> What scale numbers does the design assume?</summary>

10 billion pages, about 2 MB per page as a worst case (HTML alone is closer to 30 KB), and the data ready in 5 days.

</details>

<details><summary><b>5.</b> Why is a crawler called I/O bound?</summary>

Network bandwidth and waiting on slow servers matter far more than CPU. So capacity planning starts from bandwidth, not compute.

</details>

<details><summary><b>6.</b> What is the "frontier"?</summary>

The crawler's to-do list of URLs it hasn't visited yet. It starts with the seed URLs and grows as new links are found.

</details>

<details><summary><b>7.</b> What is the system's input and output?</summary>

Input: seed URLs to start crawling from. Output: text data extracted from web pages.

</details>

<details><summary><b>8.</b> Why start with the system interface and data flow instead of a user API?</summary>

It's a data-processing system with no users clicking buttons. The data flow (the steps a URL goes through) becomes the scaffolding for the high-level design.

</details>

<details><summary><b>9.</b> Which two pipeline stages does the crawler get split into?</summary>

A URL Fetcher (Crawler) that downloads the page and saves raw HTML to S3, and a Parsing Worker that extracts text and links. A queue sits between them.

</details>

<details><summary><b>10.</b> Why save raw HTML to S3 instead of only the extracted text?</summary>

If the ML team changes how text should be extracted, we just rerun the Parsing Workers. We don't have to refetch 10 billion pages, which is the expensive part.

</details>

<details><summary><b>11.</b> What fields does the URL table end up with in the final design?</summary>

id, url, s3Link, lastCrawlTime, a content hash (with a GSI index), and depth.

</details>

<details><summary><b>12.</b> What does the Domain table store?</summary>

The domain name, its parsed robots.txt rules, and the last time we crawled it.

</details>

<details><summary><b>13.</b> What does an SQS visibility timeout do?</summary>

When a consumer receives a message and doesn't delete it, SQS hides it until the timeout runs out, then makes it visible again. The default is 30 seconds and it can go up to 12 hours.

</details>

<details><summary><b>14.</b> How many retries before a URL goes to the DLQ?</summary>

5 retries. After that, a redrive policy with `maxReceiveCount` moves it to the dead-letter queue and the site is treated as offline.

</details>

<details><summary><b>15.</b> What does `Crawl-delay` in robots.txt mean, and do we follow it?</summary>

It's how many seconds to wait between requests to that site. It isn't in the official standard and Googlebot ignores it, but we respect it anyway.

</details>

<details><summary><b>16.</b> What is the industry-norm rate limit per domain?</summary>

At most 1 request per second to any single domain, enforced globally across all crawlers.

</details>

<details><summary><b>17.</b> What is jitter and why is it needed?</summary>

A small random delay added to each retry. Without it, crawlers waiting on the same domain all retry the moment the window resets, and only one wins each time.

</details>

<details><summary><b>18.</b> How much time did DNS take in the Mercator crawler?</summary>

Up to 70% of each thread's time, until they built their own resolver. That's why DNS is an easy bottleneck to miss.

</details>

<details><summary><b>19.</b> What is a crawler trap and how do we stop it?</summary>

A set of pages that keeps a crawler busy forever, like endless self-links. We store a depth (link hops from the seed) and stop following a branch past about 15 to 20.

</details>

<details><summary><b>20.</b> How do we handle very large files?</summary>

Send an HTTP `HEAD` request first and read `Content-Length`. Skip anything over a threshold, say 10 MB, without downloading it.

</details>

### Quiz

**1. Why does the queue message carry only a URL id instead of the raw HTML?**

- A) SQS cannot store text in messages
- B) Queues aren't built for large messages and it would be expensive; the worker looks up details in the Metadata DB
- C) It makes the HTML easier to deduplicate
- D) The Parsing Worker can't read HTML from a queue

<details><summary>Answer</summary>

**B.** Putting big payloads on a queue is an anti-pattern; the id points to S3 and the Metadata DB. A is wrong because SQS can carry text, the issue is size and cost, not ability.

</details>

**2. Roughly how many pages per second must the system handle to crawl 10B pages in 5 days?**

- A) 2,300
- B) 3,750
- C) 12,500
- D) 23,000

<details><summary>Answer</summary>

**D.** 5 days is about 432,000 seconds, and 10B divided by that is about 23,000 pages per second. B (3,750) is the realistic rate of a single machine, not the overall target.

</details>

**3. For fault tolerance, the in-memory timer retry is the "bad" option. Why?**

- A) The timer dies with the crawler so the URL is lost, and a few seconds is rarely enough for a down site
- B) In-memory timers use too much CPU
- C) It violates robots.txt
- D) It can't be combined with Kafka

<details><summary>Answer</summary>

**A.** A crashed crawler loses its timer and the URL, and there's no exponential backoff. B is wrong because CPU cost is not the problem; durability and backoff are.

</details>

**4. Why is a Kafka retry topic only the "good" option, not "great"?**

- A) Kafka loses messages after they are read
- B) Kafka can't store a next-attempt time
- C) It works, but we have to build and maintain the retry logic ourselves
- D) Kafka has no consumer offsets

<details><summary>Answer</summary>

**C.** Kafka has no built-in retries, so a separate service, topic and timing logic must be built. A is wrong: Kafka keeps messages in its log even after they are read.

</details>

**5. In the "great" SQS approach, how is exponential backoff achieved?**

- A) Setting `DelaySeconds` on the existing message
- B) Using `ApproximateReceiveCount` to compute a delay and calling `ChangeMessageVisibility`
- C) Turning on SQS's built-in exponential backoff switch
- D) Re-sending the URL to a Kafka topic

<details><summary>Answer</summary>

**B.** The delay is something like `min(base * 2^(receive_count - 1), max_timeout)`, applied with `ChangeMessageVisibility`. C is wrong because SQS has no backoff switch, only the building blocks.

</details>

**6. A crawler crashes halfway through fetching a URL from SQS. What happens?**

- A) The visibility timeout runs out, the message reappears, and another crawler picks it up
- B) The URL is lost and must be re-seeded
- C) SQS immediately moves it to the DLQ
- D) The Parsing Worker re-fetches it

<details><summary>Answer</summary>

**A.** The message is only deleted after the HTML is safely in S3, so it comes back after the timeout. C is wrong because the DLQ is only used after too many failed receives (5).

</details>

**7. A crawler pulls a URL but its domain was crawled too recently. What is the right tool to defer it?**

- A) `DelaySeconds`
- B) Sleep in memory for the crawl delay
- C) Delete it and re-send it later
- D) `ChangeMessageVisibility`

<details><summary>Answer</summary>

**D.** The message is already in flight, so extending its visibility timeout pushes it back. A is wrong because `DelaySeconds` only applies when sending a new message.

</details>

**8. Two crawlers grab URLs from the same domain at the same time and both read an old last-crawl time. What prevents both from crawling?**

- A) A unique index on the URL table
- B) A Bloom filter on domains
- C) A per-domain lock with an atomic Redis `SET ... NX` and a TTL equal to the crawl delay
- D) Putting each domain on its own DLQ

<details><summary>Answer</summary>

**C.** Only one crawler can take the lock; the other defers its message. A is wrong because a URL index stops duplicate URLs, not concurrent hits on one domain.

</details>

**9. If each domain allows only 1 request per second, how can one machine do thousands of pages per second?**

- A) It crawls millions of different domains in parallel with thousands of open connections
- B) It ignores the limit for large domains
- C) It uses multiple IPs to look like different crawlers
- D) It caches pages instead of fetching them

<details><summary>Answer</summary>

**A.** Each site sees at most one request a second, but across millions of domains the total is huge. B and C break the politeness requirement.

</details>

**10. Using the source's math (200 Gbps, 2 MB pages, 30% use), how many crawler machines finish 10B pages in under 5 days?**

- A) 1
- B) 8
- C) 31
- D) 100

<details><summary>Answer</summary>

**B.** One machine does about 3,750 pages/s, which is ~31 days; 8 machines bring it to ~3.9 days. C confuses the 31 days for one machine with a machine count.

</details>

**11. How should the number of Parsing Workers be decided?**

- A) Calculate it exactly from bandwidth like the crawlers
- B) Use the same count as the crawlers
- C) One worker per domain
- D) Autoscale them on the Parsing Queue length (e.g. Lambda or Fargate)

<details><summary>Answer</summary>

**D.** Their job is simple and they just need to keep up, so queue length is the right signal. A is wrong because parsing isn't the bandwidth-bound part, so detailed math isn't needed.

</details>

**12. The interviewer says DNS is becoming a bottleneck. Which answer did a staff candidate give that the source praises?**

- A) Skip DNS and hardcode IPs
- B) Run a single larger DNS server
- C) Cache lookups and round-robin across multiple DNS providers
- D) Resolve DNS only once at startup for all domains

<details><summary>Answer</summary>

**C.** Caching reuses one lookup per domain and multiple providers spread load past any one provider's limits. D is wrong: domains are discovered as we go, and cached entries should respect TTL.

</details>

**13. For content-level dedup, which option did the source's author actually prefer, and why?**

- A) A content hash column with an index (GSI), because it's simple and works fine
- B) A Bloom filter, because it has no false positives
- C) URL-only dedup, because content hashes are too slow
- D) SimHash on every page, because exact hashes are useless

<details><summary>Answer</summary>

**A.** The indexed hash is simple and the index overhead is small; the Bloom filter is "great" but probably overkill. B is wrong because Bloom filters can give false positives, never false negatives.

</details>

**14. What does a Bloom filter answer with certainty?**

- A) That an item is definitely in the set
- B) The exact number of items in the set
- C) Where the item is stored
- D) That an item is definitely not in the set

<details><summary>Answer</summary>

**D.** A "no" is certain; a "yes" only means probably seen. A is the reverse of the truth, which is why false positives can make us skip a new page.

</details>

**15. Why does the source suggest leaving the scaling deep dive for last?**

- A) Scaling is the least important requirement
- B) By then you've seen the whole system and know the real bottlenecks, like the Parsing Workers added along the way
- C) Interviewers never ask about scale
- D) Scaling numbers must be calculated before requirements

<details><summary>Answer</summary>

**B.** Scaling first would miss components added in later deep dives. A is wrong because scalability is a core non-functional requirement, just best handled once the pipeline is clear.

</details>

<!-- QUIZ-END -->
