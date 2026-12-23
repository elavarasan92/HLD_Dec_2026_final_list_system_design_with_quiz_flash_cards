# Design a Web Crawler

> Based on the [Hello Interview Web Crawler breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/web-crawler) and the [video walkthrough](https://youtu.be/1xHADtekTNg). Short version: [02-web-crawler-recap.md](02-web-crawler-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Hard

---

## Understanding the Problem

**What is a web crawler?** A web crawler is a program that walks the web on its own. It downloads a page, finds the links on it, follows them to more pages, and keeps going. Search engines use crawlers to build their index. Researchers use them to collect data. Others use them to watch sites for changes.

What happens to the pages afterwards changes the design a bit. A search engine needs to index and rank pages (PageRank and friends). An AI company just wants the raw text, dumped somewhere so it can train a large language model (LLM). Either way, the interview is mostly about the crawling part: how do we crawl fast, pull out the data we need, and store it somewhere useful?

For this walkthrough we'll build a crawler that **collects text from the web to train an LLM**, the kind of thing OpenAI, Google or Meta would run before training GPT, Gemini or LLaMA.

### Functional Requirements

This isn't a user-facing product, so there are no "Users should be able to..." statements. Instead we describe what the system must do.

**Core requirements**

1. Crawl the web starting from a given set of seed URLs.
2. Extract the text from each page and store it for later processing.

**Below the line (out of scope)**

- Actually processing the text, for example training the LLM.
- Non-text content like images and videos.
- Dynamic pages that need JavaScript to render.
- Pages behind a login.

One thing worth saying early: we can't crawl the *entire* internet. Lots of small sites sit in corners nobody links to, and we'll never find them. The goal is the vast majority of the web, not every last page. It's a normal assumption for crawlers, but a quick check with the interviewer doesn't hurt.

*(extra)* Good clarifying questions to ask up front:

- Are the seed URLs given to us? Almost always yes.
- One-time crawl or continuous re-crawling? One-time, for now.
- When is the data due? Ready for training 5 days after we start.

### Non-Functional Requirements

Before writing these down, ask about **scale**. For a crawler, scale shapes the storage and the whole architecture.

We'll assume:

- **10 billion pages** on the web.
- An average of **2 MB per page**. That's the full transfer size including inline resources. The HTML alone is usually closer to 30 KB, but 2 MB is a safe worst case when planning bandwidth.
- The data must be ready **5 days** after we start crawling.

The source suggests not doing all the math up front. Do each calculation when it actually helps a decision. We'll do the big one in the scaling deep dive. Whatever you choose, tell the interviewer so you're on the same page.

**Core requirements**

1. **Fault tolerance.** Handle failures gracefully and resume crawling without losing progress.
2. **Politeness.** Follow `robots.txt` and don't overload anyone's servers.
3. **Efficiency.** Crawl everything in under 5 days.
4. **Scalability.** Handle 10 billion pages.

**Below the line (out of scope)**

- Security against malicious actors.
- Keeping cost within a budget.
- Legal compliance and privacy regulations.

On the whiteboard, the requirements might look like this:

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    F["Functional:<br/>- Crawl the full web starting from seed urls<br/>- Extract text data and store"]
    NF["Non-functional<br/>- Fault tolerance<br/>- Politeness<br/>- Scale to 10B pages<br/>- Efficient to crawl in 5 days"]
```

### Back-of-the-envelope numbers *(extra)*

The source saves its estimates for the scaling deep dive. Here they are in one place so you can find the bottleneck quickly.

- **10B pages in 5 days** is about 432,000 seconds, so we need roughly **23,000 pages per second** overall.
- **10B pages times 2 MB** is about **20 PB** of transfer. Even at the more realistic 30 KB of HTML per page, the raw HTML is around 300 TB.
- With politeness capping each domain at **1 request per second**, that throughput only works because we crawl millions of different domains at the same time.

So the crawler is **I/O bound**: network bandwidth and waiting on slow servers matter far more than CPU.

---

## The Set Up

### Planning the Approach

This isn't a product with users clicking buttons, so we won't start from a user-facing API. Instead we'll define the system's interface with the outside world (what goes in, what comes out) and then sketch the **data flow**, the steps a URL goes through. That flow becomes the scaffolding for the high-level design.

| Step | Time *(extra)* |
|---|---|
| Requirements | ~5 min |
| System interface and data flow | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

### Core Entities *(extra)*

The source skips a formal entity list and goes straight to the data flow. If you want one, these are the things we'll end up storing:

1. **URL**: a page we know about. Its address, where its HTML and text live in blob storage, when we last crawled it, plus later a content hash and a depth.
2. **Domain**: a website. Its parsed `robots.txt` rules and when we last hit it.
3. **Raw HTML**: the page exactly as we downloaded it.
4. **Text data**: the cleaned-up text we pulled out of the HTML. This is the actual output.

### System Interface

For data-processing questions, it helps to draw a clear line around the system: what does it receive, and what does it produce?

- **Input:** seed URLs to start crawling from.
- **Output:** text data extracted from web pages.

### Data Flow

Here's the simple loop every URL goes through. We'll improve it as we go, but starting simple is the point.

1. Take a seed URL from the frontier and ask DNS for its IP address.
2. Fetch the HTML from the external server using that IP.
3. Extract the text from the HTML.
4. Store the text in a database.
5. Pull out any links on the page and add them to the list of URLs to crawl.
6. Repeat steps 1 to 5 until every URL is crawled.

"Frontier" is just the crawler word for the to-do list of URLs we haven't visited yet.

---

## High-Level Design

We'll build a simple system that follows the data flow above, one functional requirement at a time. It won't scale yet. That's what the deep dives are for.

### 1) Crawl the web starting from a set of seed URLs

First we need a way to keep track of URLs to visit, and something that visits them.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    subgraph SYS["Our system"]
        FQ[["Frontier Queue"]]
        CR["Crawler<br/>- fetch webpage<br/>- extract urls"]
    end
    DNS["DNS"]
    WP["Webpage"]
    FQ --> CR
    CR --> DNS
    CR --> WP
    CR -->|"Put extracted Urls<br/>back on the queue"| FQ
```

The components we need:

1. **Frontier Queue**: the queue of URLs to crawl. It starts with the seed URLs and grows as we find new links. Kafka, Redis or SQS could all work. We'll pick one later.
2. **Crawler**: takes a URL off the queue, fetches the page and finds new URLs to add back to the queue.
3. **DNS**: turns a domain name into an IP address so the crawler can reach the server. Caching, failures and not overloading DNS are all interesting topics. We'll come back to them.
4. **Webpage**: the external server hosting the page. It's outside our system.

How it works:

1. We load the seed URLs onto the Frontier Queue.
2. A crawler takes a URL off the queue.
3. It asks DNS for the server's IP address.
4. It downloads the page from that server.
5. It finds every link on the page and puts those URLs back on the Frontier Queue.
6. Repeat.

Ask the interviewer whether the seed URLs are provided. They almost always are, but asking shows you're thinking about the whole problem. If not, start from popular search engines, news sites, social platforms and web directories.

### 2) Extract text data from each page and store it

Now we need somewhere to put the output. We teach the crawler to extract text too, and add blob storage.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    subgraph SYS["Our system"]
        FQ[["Frontier Queue"]]
        CR["Crawler<br/>- fetch webpage<br/>- extract text<br/>- extract urls"]
        S3[("S3 Text<br/>Data")]
    end
    DNS["DNS"]
    WP["Webpage"]
    FQ --> CR
    CR --> DNS
    CR --> WP
    CR --> S3
    CR -->|"Put extracted Urls<br/>back on the queue"| FQ
```

The new component:

**S3 Text Data**: blob storage for the extracted text. S3 is cheap, durable and built to hold huge amounts of data. Google Cloud Storage or Azure Blob Storage would work just as well.

How it works:

1. The crawler takes a URL from the Frontier Queue and resolves it through DNS.
2. It fetches the HTML from the web server.
3. It pulls the text out of the HTML and writes it to S3.
4. It pulls the links out of the HTML and puts them back on the Frontier Queue.

The box labelled "Our system" marks the boundary. Everything inside is ours. Everything outside, like DNS and the web pages, belongs to someone else.

This works for a handful of pages. But one crawler is doing everything, a single failure throws away all its work, and nothing stops us from hammering a website or crawling the same page twice. Time for the deep dives.

---

## Potential Deep Dives

The plan now is to walk through the non-functional requirements one by one and fix the design for each. This is why good non-functional requirements matter so much, especially for senior candidates. If you wrote them down carefully, you won't run out of things to talk about. You just keep going until the design meets all of them.

### 1) How do we stay fault tolerant and not lose progress?

Look at what the crawler does right now: DNS, fetching, text extraction and link extraction. Politeness and efficiency will add even more. If any one of those steps fails, we lose all the work for that URL.

The step most likely to fail is **fetching**. The web is messy. Servers go down, connections are slow, pages are huge.

So we split the crawler into a **pipeline** of smaller stages, each with its own queue in between. If a stage fails, we retry just that stage. We can also scale and tune each stage on its own.

1. **URL Fetcher (Crawler)**: downloads the HTML and saves the raw HTML to blob storage. If the fetch fails, we retry it without touching anything else.
2. **Text and URL Extraction (Parsing Worker)**: reads the HTML, extracts text and links, and puts the links back on the Frontier Queue. You could split text and link extraction into two stages, but both are simple and cheap, so keeping them together keeps the design simpler.

> When you see a data-processing question, your first instinct should be: **break it into pipelined stages**. Failures stay in one stage, retries are cheap, and each stage scales on its own.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    FQ[["Frontier Queue"]]
    CR["Crawler<br/>- fetch &store<br/>webpage"]
    DNS["DNS"]
    WP["Webpage"]
    S3[("S3 HTML<br/>Data")]
    subgraph META["URL Metadata"]
        URL["URL<br/>- id<br/>- url<br/>- s3Link<br/>- lastCrawlTime"]
    end
    PQ[["Parsing Queue"]]
    PW["Parsing Worker"]
    FQ --> CR
    CR --> DNS
    CR --> WP
    CR -->|"Save raw HTML"| S3
    CR -->|"Update URL status"| META
    CR --> PQ
    PQ -->|"Fetch s3 url"| PW
    PW -->|"1. Download HTML from S3<br/>2. Save parsed text to S3"| S3
    PW -->|"Put extracted Urls<br/>back on the queue"| FQ
```

To make this work we need a bit of state. We add a **Metadata DB** (DynamoDB is fine, PostgreSQL or MySQL would work too) with a **URL** table. For each URL it stores the S3 link to the raw HTML and the S3 link to the extracted text.

Why not just put the HTML on the queue? That's an anti-pattern. Queues aren't built for large messages, and it would be expensive. The queue message is only the **URL's id**. The worker looks up the rest in the Metadata DB.

There's a second win. Say the ML team changes their mind about text extraction and now wants image alt text included. Because parsing is its own stage and the raw HTML is saved, we just rerun the Parsing Workers. We don't have to refetch 10 billion pages, which is the expensive part.

**What if we fail to fetch a URL?**

Sites disappear, move, go down, or are just slow for a moment. So we need retries.

#### Bad solution: wait and retry with an in-memory timer

**Approach.** On failure, sleep a few seconds in memory and try again.

**Challenges.** Ignoring politeness for a moment, if the crawler dies the timer dies with it, and the URL is lost. And a site that's down now probably won't be back in a few seconds. We need something smarter, like **exponential backoff**, meaning each retry waits longer than the last (for example 1 s, 2 s, 4 s, 8 s).

#### Good solution: a Kafka retry topic with backoff

**Approach.** Kafka doesn't do retries for us, but we can build them. Failed URLs go to a separate retry topic. A separate service reads that topic and tries again with exponential backoff. Each message carries the time of its next attempt. If a consumer reads a message whose time is still in the future, it waits until then.

**Challenges.** It works, but it's a lot to build and maintain ourselves. Some services give us this nearly for free.

#### Great solution: SQS with visibility timeouts and a dead-letter queue

**Approach.** SQS has no "exponential backoff" switch, but it has the building blocks. The key one is the **visibility timeout**: when a consumer receives a message and doesn't delete it, SQS hides it and makes it visible again once the timeout runs out. The default is 30 seconds and it can go up to 12 hours.

SQS also tracks `ApproximateReceiveCount`, how many times a message has been received. After a failed fetch, we work out the next delay from that count, something like `min(base * 2^(receive_count - 1), max_timeout)`, and call `ChangeMessageVisibility` to hide the message for that long. When the time is up, a crawler picks it up again.

```text
# after a failed fetch (pseudo-code)
delay = min(base_seconds * 2 ** (receive_count - 1), max_timeout)
sqs.change_message_visibility(receipt_handle, visibility_timeout = delay)
```

**Challenges.** We don't want to retry forever. A **redrive policy** with `maxReceiveCount` moves a message to a **dead-letter queue (DLQ)** after too many failures. A DLQ is just a side queue for messages we've given up on. We'll call a site offline after **5 retries**.

**What if a crawler goes down?**

Easy: start a new one. The real question is how we avoid losing the URL it was halfway through. The answer is that the URL stays in the queue until the HTML is safely in blob storage. Both popular queues support this, in different ways.

- **Kafka** keeps messages in a log even after they're read. Each consumer tracks its position with an **offset**, and we only commit the offset after the URL has been fetched and stored. If a crawler dies, the next one starts from the last committed offset.
- **SQS** keeps a message until someone explicitly deletes it. While a crawler is working on it, the visibility timeout hides it from others. If the crawler dies, the timeout runs out and another crawler picks the message up. Once the HTML is in S3, the crawler deletes the message.

The same goes for Parsing Workers. A URL stays on the Parsing Queue until its text is saved.

Given the visibility timeout (which makes backoff easy), built-in DLQs and managed scaling, **we'll use SQS** for both queues.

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
    DNS["DNS"]
    WP["Webpage"]
    S3[("S3 HTML<br/>Data")]
    subgraph META["URL Metadata"]
        URL["URL<br/>- id<br/>- url<br/>- s3Link<br/>- lastCrawlTime"]
    end
    PQ[["Parsing Queue (SQS)"]]
    PW["Parsing Worker"]
    FQ --> CR
    CR -.->|"Retry on failure<br/>w/ backoff"| FQ
    FQ --> DLQ
    CR --> DNS
    CR --> WP
    CR -->|"Save raw HTML"| S3
    CR -->|"Update URL status"| META
    CR --> PQ
    PQ -->|"Fetch s3 url"| PW
    PW -->|"1. Download HTML from S3<br/>2. Save parsed text to S3"| S3
    PW -->|"Put extracted Urls<br/>back on the queue"| FQ
```

> There's rarely one right technology. It's about trade-offs and whether you can justify your pick. If you don't know how Kafka or SQS handle retries in detail, that's fine. Just don't choose this as the place to go deep.

### 2) How do we stay polite and follow robots.txt?

**Politeness** means not getting in the way of the sites we crawl: don't overload their servers, don't eat their bandwidth, and follow the rules their owners set.

**robots.txt** is a file at the root of a site that tells crawlers what they may and may not do. For example:

```text
User-agent: *
Disallow: /private/
Crawl-delay: 10
```

- `User-agent` says which crawler the rules are for. `*` means everyone.
- `Disallow` lists paths we shouldn't crawl. Here, anything under `/private/`.
- `Crawl-delay` says how many seconds to wait between requests. Here, 10.

`Crawl-delay` isn't in the official standard and some big crawlers (notably Googlebot) ignore it. We'll respect it anyway, since being nice to site owners is the whole point.

So we need two things:

1. **Respect robots.txt.** Skip disallowed pages and wait the crawl delay between requests.
2. **Rate limit per domain.** The industry norm is at most **1 request per second** to any single domain.

**Respecting robots.txt**

We download each domain's `robots.txt` once and store it. You could discuss how often to refresh it, but we'll keep it simple and treat it as a one-time download.

Before crawling a page we check two things:

1. **Are we allowed?** Check the `Disallow` rules. If the page is disallowed, ack the message (remove it from the queue) and move on.
2. **How long should we wait?** That needs more state. We add a **Domain** table to the Metadata DB with the last time we crawled each domain. If we pull a URL whose domain we hit too recently, we call `ChangeMessageVisibility` to push the message back for a while.

With many crawlers in parallel, two of them could grab URLs from the same domain at once, both read the same old "last crawl time", and both go ahead. To stop that, a crawler first takes a **per-domain lock** with an atomic operation, such as a Redis `SET` with `NX` and a TTL equal to the crawl delay. If it can't get the lock, it defers the message with `ChangeMessageVisibility`.

```text
# only succeeds if nobody crawled this domain in the last 10 s
SET crawl:example.com 1 NX EX 10
```

Small but useful detail: SQS `DelaySeconds` only applies when you *send* a new message. Our messages are already in flight, so `ChangeMessageVisibility` is the right tool. It can push a message back by up to 12 hours.

Step by step:

1. Fetch the domain's `robots.txt`.
2. Parse it and store the rules in the Metadata DB.
3. When we pull a URL off the queue, look up the rules for its domain.
4. If the URL is disallowed, ack the message and move on.
5. If it's allowed, check the `Crawl-delay`.
6. If not enough time has passed since the last crawl, extend the visibility timeout to try later.
7. Otherwise crawl the page and update the domain's last crawl time.

**Rate limiting**

We also need the 1-request-per-second limit per domain. With N crawlers, in theory all N could hit the same domain at once.

So we keep a **global, per-domain rate limiter** in a shared store like Redis. Before each request, a crawler checks how many requests that domain has had in the current second, using a **sliding window** (count requests over the last second, rolling forward continuously). If the limit is hit, the crawler waits for the next second.

There's a catch. If several crawlers are all waiting, they'll all retry the moment the window resets. Only one wins, and the rest wait again, over and over. The fix is simple: **jitter**. Add a small random delay to each retry so the crawlers spread out instead of moving in lockstep.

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
    RL[("Rate<br/>limiter")]
    DNS["DNS"]
    WP["Webpage"]
    S3[("S3 HTML<br/>Data")]
    subgraph META["URL Metadata"]
        URL["URL<br/>- id<br/>- url<br/>- s3Link<br/>- lastCrawlTime"]
        DOM["Domain<br/>- domain<br/>- lastCrawlTime<br/>- robots"]
    end
    PQ[["Parsing Queue (SQS)"]]
    PW["Parsing Worker"]
    FQ --> CR
    CR -.->|"Retry on failure<br/>w/ backoff"| FQ
    FQ --> DLQ
    CR --> RL
    CR --> DNS
    CR --> WP
    CR -->|"Save raw HTML"| S3
    CR -->|"Update URL status"| META
    CR --> PQ
    PQ -->|"Fetch s3 url"| PW
    PW -->|"1. Download HTML from S3<br/>2. Save parsed text to S3"| S3
    PW -->|"Put extracted Urls<br/>back on the queue"| FQ
```

### 3) How do we scale to 10B pages and crawl them in under 5 days?

A tip from the source: leave scaling for last. By then you've seen the whole system and know where the real bottlenecks are. If we'd scaled first, we'd have missed the Parsing Workers we added along the way.

Scale and efficiency go together, so we'll handle them together.

**How many crawler machines do we need?**

Crawling is **I/O bound**, so let's look at network bandwidth.

- A network-optimised AWS instance (like a c6in.32xlarge or c7gn.16xlarge) can do up to **200 Gbps**.
- 200 Gbps divided by 8 bits per byte, divided by 2 MB per page, is about **12,500 pages per second** per machine. That's a ceiling we won't actually reach.
- Server latency, DNS, rate limits, politeness and retries all slow us down. Let's hand-wave and say we use **30%** of the bandwidth: about **3,750 pages per second**.
- 10 billion pages divided by 3,750 per second is about 2.67 million seconds, roughly **31 days** on one machine.
- That scales linearly, so **8 machines** gets us to about **3.9 days**. Under 5 days.

"But how do we do thousands of pages per second if each domain only gets 1 request per second?" Because we crawl **millions of different domains at the same time**. Each crawler keeps thousands of connections open to different sites. Any single site sees at most one request a second, but the total is huge.

These numbers rest on a lot of assumptions. In real life you'd load test. In an interview, what matters is showing you can reason it through.

**What about the Parsing Workers?**

Their job is simpler: download HTML from S3, extract text, write it back. They just need to keep up with the crawlers. Instead of calculating how many we need, we **autoscale them on the length of the Parsing Queue**, using Lambda, ECS on Fargate or similar.

**Don't forget DNS**

DNS is an easy bottleneck to miss. Tools like `curl` resolve names for you, so it feels free. At thousands of requests per second across millions of domains, it isn't. Each new domain needs several network round trips through the DNS hierarchy. The early Mercator crawler found DNS lookups took up to **70%** of each thread's time until they built their own resolver.

If we use a third-party DNS provider, it has to handle the load. Most will raise their rate limits if you pay more, which is a fair option given the deadline. Two cheaper ideas:

1. **DNS caching.** Cache lookups in the crawlers so every URL on the same domain reuses one lookup.
2. **Multiple DNS providers.** Round-robin between several providers to spread the load and avoid hitting any one provider's limits.

The multiple-providers idea came from a staff candidate in a real interview. It's simple and practical, which is exactly what makes it a strong answer.

**Efficiency: don't crawl the same thing twice**

The first defence is **URL-level deduplication**. Before putting a URL on the queue, check the Metadata DB. If it's already in the URL table, skip it.

That isn't enough on its own. Different URLs often serve the same content, like `http://example.com` and `http://www.example.com`. Completely different domains can host identical pages too (a slightly sad fact about the internet). For that we need **content-level deduplication**: hash the page *after* fetching it and compare it to hashes we've already seen. If we've stored that exact content before, skip the parsing step.

#### Good solution: store the hash in the Metadata DB with an index

**Approach.** Store each page's content hash in the URL table. After fetching a page, hash it and look the hash up. If it exists, skip the page. To keep the lookup fast, add an **index** on the hash column (in DynamoDB, a Global Secondary Index, or GSI).

**Challenges.** You might worry the index gets huge and slows down writes. That's too pessimistic. Modern databases handle large indexes well, and the overhead is small enough to ignore here.

#### Great solution: a Bloom filter

**Approach.** A **Bloom filter** is a compact, probabilistic set. It can tell you for sure that something is **not** in the set, but only "probably yes" that it is. We put the content hash of every page we've crawled into the filter. If a new page's hash isn't in it, it's definitely new. If it is, we've probably seen it and can skip it.

Redis with the **RedisBloom** module (part of Redis Stack) gives us commands like `BF.ADD` and `BF.EXISTS`. Without RedisBloom, you can build one with Redis bit operations or keep it in application memory.

```text
BF.EXISTS seen:content <sha256>   # 0 = definitely new
BF.ADD    seen:content <sha256>
```

**Challenges.** **False positives.** The filter might say we've seen a page we actually haven't, so we'd skip it. That's an acceptable trade-off for the speed, and we can make false positives rarer with a bigger filter and more hash functions.

Honestly, the source's author thinks a Bloom filter is **overkill** here. It's fun to talk about, and candidates bring it up a lot because it shows up in the literature, but the indexed hash column is simpler and works fine. Know both, and be ready to say why you'd pick the index.

**Watch out for crawler traps**

A **crawler trap** is a set of pages that keeps a crawler busy forever, like a page that links to itself over and over, or one that links to endless other pages on the same site. Left alone, we'd keep crawling one site and never finish.

The fix is a **maximum depth**. Depth means the number of link hops from a seed, not the number of slashes in the URL. A seed is depth 0, pages it links to are depth 1, and so on. We store `depth` in the URL table, add one each time we follow a link, and stop following a branch once it passes a limit of about **15 to 20**.

*(extra)* A per-domain page budget (say, a cap on total pages per domain) catches traps that stay shallow but go wide, like an endless calendar.

---

## Final Design

Putting it all together, the whiteboard should look roughly like this:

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

| Component | What it does |
|---|---|
| Frontier Queue (SQS) | URLs waiting to be crawled. Visibility timeouts give us retries with backoff and politeness delays |
| DLQ | URLs that failed 5 times. We treat those sites as offline |
| Crawler | Checks robots.txt and the rate limit, resolves DNS, fetches the page, saves raw HTML to S3 |
| Rate limiter & DNS Cache (Redis) | Per-domain rate limit, per-domain locks and cached DNS lookups. One Redis cluster for all of it |
| DNS | Resolves domain names. Cached, and spread across several providers |
| S3 HTML Data | Raw HTML and extracted text. Cheap and durable |
| URL Metadata DB (DynamoDB) | URL table (S3 links, last crawl time, content hash with an index, depth) and Domain table (robots rules, last crawl time) |
| Parsing Queue (SQS) | Ids of fetched pages waiting to be parsed |
| Parsing worker | Checks the content hash, extracts text and links, writes text to S3, queues new URLs. Autoscales on queue length |

### One URL, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant FQ as Frontier Queue
    participant C as Crawler
    participant R as Redis
    participant M as Metadata DB
    participant W as Web Server
    participant S as S3
    participant PQ as Parsing Queue
    participant P as Parsing Worker
    FQ->>C: receive message with urlId
    C->>M: load URL and Domain rules
    alt disallowed by robots.txt
        C->>FQ: delete message
    else allowed
        C->>R: take domain lock and check rate limit
        alt domain busy
            C->>FQ: change visibility to retry later
        else free to crawl
            C->>R: look up cached DNS
            C->>W: GET page
            alt fetch fails
                C->>FQ: change visibility with backoff
            else fetch succeeds
                C->>S: save raw HTML
                C->>M: save s3Link and lastCrawlTime
                C->>PQ: send urlId
                C->>FQ: delete message
            end
        end
    end
    PQ->>P: receive urlId
    P->>M: check content hash
    alt hash already seen
        P->>PQ: delete message
    else new content
        P->>S: download HTML and save text
        P->>M: add unseen URLs with depth plus one
        P->>FQ: send new urlIds
        P->>PQ: delete message
    end
```

---

## More Follow-up Questions

The first five come from the source's list of extra deep dives. The rest are *(extra)*.

**How do you handle dynamic, JavaScript-heavy pages?**
Sites built with React or Angular often send almost empty HTML and fill it in with JavaScript. To get the text we'd render the page in a headless browser like Puppeteer and read the result. *(extra)* That's much more expensive, so you'd only do it for pages that need it.

**How do you monitor the system?**
Use a monitoring tool like Datadog or New Relic to track crawler and parser performance and alert when something goes wrong. *(extra)* Useful signals: pages per second, queue depth, DLQ growth, fetch error rate by domain, and DNS latency.

**How do you handle very large files?**
Send an HTTP `HEAD` request first and read the `Content-Length` header. Skip anything over a threshold, say 10 MB, without downloading it.

**What if we need to re-crawl regularly?**
Our design is for a one-time crawl. For monthly re-training or a search engine that must stay fresh, add a **URL Scheduler**. Parsing Workers write new URLs to the Metadata DB instead of the queue, and the scheduler decides what to enqueue next based on last crawl time, popularity and so on.

**How do you prioritise some URLs over others?**
Use several SQS queues with different priorities and have crawlers check the high-priority queue first. Kafka has no built-in priority, but separate topics per priority level get you something similar.

**How do you normalise URLs before deduplicating?** *(extra)*
Lowercase the scheme and host, drop the `#fragment`, remove default ports, sort query parameters and strip tracking parameters like `utm_*`. Also honour `<link rel="canonical">` when a page declares one. That catches a lot of duplicates before we ever fetch.

**Exact hashes miss near-duplicates. What then?** *(extra)*
Pages that differ only by an ad or a timestamp get different hashes. Techniques like SimHash or MinHash give similar pages similar fingerprints, so you can catch near-duplicates. For LLM training data this matters, since repeated text skews the model.

**Should we keep the DNS cache forever?** *(extra)*
No. Respect the record's TTL, or cap it at something like a few hours. IPs do change, and a stale entry means failed fetches.

**How do you avoid sending a domain's URLs to many crawlers at once?** *(extra)*
Instead of one shared queue, partition the frontier by domain hash, so each crawler owns a set of domains. That's the classic Mercator "back queue" design. Per-domain politeness then becomes a local timer instead of a Redis round trip. The trade-off is uneven load when a few domains are huge.

---

## What is Expected at Each Level?

**Mid-level (E4).** About 80% breadth, 20% depth. Understand the data flow and build a simple working system like our high-level design. Be able to discuss the basics of politeness and `robots.txt`, and have some idea of how to scale. Deep knowledge of queues or rate limiting isn't expected, and it's fine if the interviewer drives the later part.

**Senior (E5).** About 60% breadth, 40% depth. Move through the high-level design quickly, then go into detail on politeness and `robots.txt`, and on how to scale and crawl efficiently within 5 days. Explain trade-offs, like Kafka versus SQS, clearly.

**Staff+ (E6+).** About 40% breadth, 60% depth. Go deep on **three or more** areas, spot problems before you're asked, and draw on real experience with the technologies. The interviewer should only need to focus the conversation, not steer it. Covering all the deep dives above, even unevenly, puts you in a good spot. A great sign: the interviewer learns something new.

---

## Common Mistakes

- One big crawler that does everything, so one failure loses all progress.
- Putting raw HTML on the queue instead of a URL id.
- Retrying with in-memory timers that die with the crawler.
- Ignoring `robots.txt`, or rate limiting per crawler instead of per domain across all crawlers.
- Many crawlers retrying in lockstep with no jitter.
- Forgetting DNS as a bottleneck.
- Deduplicating only by URL and missing identical content at different addresses.
- No depth limit, so a crawler trap eats the crawl.
- Doing the scaling discussion first, before the full pipeline is clear.
- *(extra)* Jumping to a Bloom filter without explaining why a simple indexed hash isn't enough.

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
