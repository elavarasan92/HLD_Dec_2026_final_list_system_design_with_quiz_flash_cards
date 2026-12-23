# System Design Interview Notes: All Topics (Quiz & Flashcards)

> Flashcards and multiple-choice quizzes for all 21 topics. Each topic also has its own `<topic>-quiz.md` file, and the same section is at the end of every `<topic>-detailed.md` and `<topic>-recap.md`. Click each item to reveal the answer.

## Index <a id="index"></a>

1. [Design an Online Judge (LeetCode)](#quiz-online-judge) (20 flashcards, 15 questions; [own file](online-judge/online-judge-quiz.md), [notes](online-judge/online-judge-detailed.md))
2. [Design a Web Crawler](#quiz-web-crawler) (20 flashcards, 15 questions; [own file](web-crawler/web-crawler-quiz.md), [notes](web-crawler/web-crawler-detailed.md))
3. [Design an Ad Click Aggregator](#quiz-ad-click-aggregator) (20 flashcards, 15 questions; [own file](ad-click-aggregator/ad-click-aggregator-quiz.md), [notes](ad-click-aggregator/ad-click-aggregator-detailed.md))
4. [Design Proximity Search (Nearby Places, Yelp-style)](#quiz-proximity-search) (20 flashcards, 15 questions; [own file](proximity-search/proximity-search-quiz.md), [notes](proximity-search/proximity-search-detailed.md))
5. [Design Netflix (OTT Video Streaming)](#quiz-netflix) (20 flashcards, 15 questions; [own file](netflix/netflix-quiz.md), [notes](netflix/netflix-detailed.md))
6. [Design an E-commerce Platform (Amazon)](#quiz-ecommerce-amazon) (20 flashcards, 15 questions; [own file](ecommerce-amazon/ecommerce-amazon-quiz.md), [notes](ecommerce-amazon/ecommerce-amazon-detailed.md))
7. [Design Google Docs (Collaborative Editing)](#quiz-google-docs) (20 flashcards, 15 questions; [own file](google-docs/google-docs-quiz.md), [notes](google-docs/google-docs-detailed.md))
8. [Design WhatsApp](#quiz-whatsapp) (20 flashcards, 15 questions; [own file](whatsapp/whatsapp-quiz.md), [notes](whatsapp/whatsapp-detailed.md))
9. [Design a Distributed Cache (Redis-like)](#quiz-distributed-cache) (20 flashcards, 15 questions; [own file](distributed-cache/distributed-cache-quiz.md), [notes](distributed-cache/distributed-cache-detailed.md))
10. [Design a Distributed Task (Job) Scheduler](#quiz-task-scheduler) (20 flashcards, 15 questions; [own file](task-scheduler/task-scheduler-quiz.md), [notes](task-scheduler/task-scheduler-detailed.md))
11. [Design Dropbox](#quiz-dropbox) (20 flashcards, 15 questions; [own file](dropbox/dropbox-quiz.md), [notes](dropbox/dropbox-detailed.md))
12. [Design a Distributed Logging System](#quiz-logger-system) (20 flashcards, 15 questions; [own file](logger-system/logger-system-quiz.md), [notes](logger-system/logger-system-detailed.md))
13. [Design BookMyShow (Movie Ticket Booking)](#quiz-bookmyshow) (20 flashcards, 15 questions; [own file](bookmyshow/bookmyshow-quiz.md), [notes](bookmyshow/bookmyshow-detailed.md))
14. [Design a Multi-Tenant SaaS Platform](#quiz-multi-tenant-saas) (20 flashcards, 15 questions; [own file](multi-tenant-saas/multi-tenant-saas-quiz.md), [notes](multi-tenant-saas/multi-tenant-saas-detailed.md))
15. [Design a News Feed (Facebook-style)](#quiz-news-feed) (20 flashcards, 15 questions; [own file](news-feed/news-feed-quiz.md), [notes](news-feed/news-feed-detailed.md))
16. [Design a Notification System](#quiz-notification-system) (20 flashcards, 15 questions; [own file](notification-system/notification-system-quiz.md), [notes](notification-system/notification-system-detailed.md))
17. [Design an Order Management System](#quiz-order-management-system) (20 flashcards, 15 questions; [own file](order-management-system/order-management-system-quiz.md), [notes](order-management-system/order-management-system-detailed.md))
18. [Design a Distributed Rate Limiter](#quiz-rate-limiter) (20 flashcards, 15 questions; [own file](rate-limiter/rate-limiter-quiz.md), [notes](rate-limiter/rate-limiter-detailed.md))
19. [Design Uber](#quiz-uber) (20 flashcards, 15 questions; [own file](uber/uber-quiz.md), [notes](uber/uber-detailed.md))
20. [Design a URL Shortener (Bitly)](#quiz-url-shortener) (20 flashcards, 15 questions; [own file](url-shortener/url-shortener-quiz.md), [notes](url-shortener/url-shortener-detailed.md))
21. [Design YouTube](#quiz-youtube) (20 flashcards, 15 questions; [own file](youtube/youtube-quiz.md), [notes](youtube/youtube-detailed.md))

---

## 1. Design an Online Judge (LeetCode) <a id="quiz-online-judge"></a>

> Notes: [online-judge-detailed.md](online-judge/online-judge-detailed.md) | [online-judge-recap.md](online-judge/online-judge-recap.md) | [Back to index](#index)

### Flashcards

<details><summary><b>1.</b> What are the four core functional requirements?</summary>

Users can view a list of problems, view one problem and write a solution in several languages, submit and get quick feedback, and view a live leaderboard during a competition.

</details>

<details><summary><b>2.</b> What are the four core non-functional requirements?</summary>

Favour availability over consistency, run user code with isolation and security, return results within 5 seconds, and scale to competitions with 100,000 users.

</details>

<details><summary><b>3.</b> Why should a good answer stay simple for this problem?</summary>

LeetCode is small: a few hundred thousand users and about 4,000 problems. One server and one database are enough, so extra microservices only add overhead.

</details>

<details><summary><b>4.</b> What are the three core entities?</summary>

Problem (statement, test cases, expected outputs), Submission (the code and its results), and Leaderboard (the ranking of users in a competition). User is implied and can be left out.

</details>

<details><summary><b>5.</b> Why should `userId` and `submittedAt` never come from the client?</summary>

Anyone can change values in the body or query string. The user comes from the session or JWT, and the server sets `submittedAt`, which decides contest tie-breaks.

</details>

<details><summary><b>6.</b> What does `Partial<Problem>` mean in `GET /problems`?</summary>

The list returns only a few summary fields (id, title, level, maybe tags), not the full statement or code stubs.

</details>

<details><summary><b>7.</b> Why was DynamoDB picked as the primary database?</summary>

We don't need complex queries, and we want to nest test cases inside the problem document. SQL would also work.

</details>

<details><summary><b>8.</b> What editor does the client use, and why?</summary>

Monaco, the open-source editor behind VS Code. It runs in the browser and gives syntax highlighting and autocomplete for free.

</details>

<details><summary><b>9.</b> What is the main difference between a VM and a container?</summary>

A VM runs on a hypervisor with its own full operating system, so it is strongly isolated but heavy and slow to boot. A container shares the host kernel, so it is small and fast but slightly less isolated.

</details>

<details><summary><b>10.</b> What are the two main downsides of serverless functions for running code?</summary>

Cold starts, a delay after being idle, and limits on memory and run time that can hurt slow or heavy submissions.

</details>

<details><summary><b>11.</b> List the five ways we lock down a runtime container.</summary>

Read-only filesystem (writes go to a temp folder), CPU and memory limits, an explicit timeout (about 5 s), no network access (VPC rules), and seccomp to block dangerous system calls.

</details>

<details><summary><b>12.</b> What does seccomp do?</summary>

It is a Linux feature that allows only a short list of system calls, which closes most ways for code to escape the container.

</details>

<details><summary><b>13.</b> How is a competition defined in this design?</summary>

90 minutes, 10 problems, up to 100k users. Score is the number of problems solved, and ties go to whoever finished sooner.

</details>

<details><summary><b>14.</b> Why do we need a GSI on `competitionId` in the simple leaderboard?</summary>

It lets us fetch every submission for a competition without making `competitionId` the main key, which wouldn't work because it is optional and not unique.

</details>

<details><summary><b>15.</b> Which Redis commands update and read the leaderboard sorted set?</summary>

`ZADD competition:leaderboard:{competitionId} {score} {userId}` to update, and `ZRANGE ... 0 N-1 REV WITHSCORES` to read the top N.

</details>

<details><summary><b>16.</b> How can one number capture both ranking rules?</summary>

`score = solvedCount * 10^7 - secondsToFinish`. More solves always wins, and among equal counts the faster finish scores higher. Only bump the score the first time a user solves each problem.

</details>

<details><summary><b>17.</b> What is the peak compute math, and what does it tell us?</summary>

10,000 submissions x 100 tests x 100 ms is about 100,000 CPU-seconds, which needs about 1,667 cores to clear in a minute. CPU for running code is the hard part, not storage or API traffic.

</details>

<details><summary><b>18.</b> What new endpoint does the queue force us to add, and how is it used?</summary>

`GET /check/:id`, which returns the submission results or "processing". The client polls it about once a second.

</details>

<details><summary><b>19.</b> How do we avoid writing test cases separately for every language?</summary>

Store one set of test cases per problem in a serialised, language-neutral format, and give each language a test harness that turns that data into real objects, calls the user's function and compares the output.

</details>

<details><summary><b>20.</b> What ships inside each runtime container in the final design?</summary>

The language runtime and its dependencies, the test harness, and the shared data-structure classes (like `TreeNode`).

</details>

### Quiz

**1. Why is running user code directly on the API server a bad solution?**

- A) It makes the problem list slower to paginate.
- B) Malicious or buggy code runs with server permissions and can crash or take over the API.
- C) It forces us to use SQL instead of DynamoDB.
- D) It breaks the Monaco editor in the browser.

<details><summary>Answer</summary>

**B.** User code is hostile by default, and on the API server it can delete data, hog CPU, or crash the API for everyone. Pagination (A) has nothing to do with where code runs.

</details>

**2. Why did the design pick containers over serverless functions for running code?**

- A) Containers give stronger isolation than any VM.
- B) Serverless functions cannot run Python.
- C) Containers need no security configuration.
- D) Submission volume is fairly steady, and cold starts could eat into the 5-second budget.

<details><summary>Answer</summary>

**D.** Both are "great" options, but we don't expect wild swings and want to avoid cold-start delays. A is wrong: containers share the host kernel, so their isolation is slightly weaker than a VM's.

</details>

**3. What is the main challenge of the "good" VM solution?**

- A) VMs are heavy and slow to start, so a pool must be managed carefully to avoid waste and idle cost.
- B) VMs share the host kernel, so code can easily escape.
- C) VMs cannot run more than one language.
- D) VMs have no way to limit CPU.

<details><summary>Answer</summary>

**A.** VMs carry a full operating system, which makes them big and slow to boot. Sharing the host kernel (B) describes containers, not VMs.

</details>

**4. An interviewer says: "Is a default Docker container a real sandbox?" What is the best reply?**

- A) Yes, Docker isolates everything by default.
- B) No, so we should run code on the API server instead.
- C) No. Add a read-only filesystem, CPU and memory limits, a timeout, no network, and seccomp.
- D) No, so we must switch to bare-metal machines.

<details><summary>Answer</summary>

**C.** Containers share the host kernel, so they need to be locked down. A is a listed common mistake: treating a default container as a sandbox.

</details>

**5. Which favoured trade-off allows the leaderboard to be a few seconds behind?**

- A) Consistency over availability.
- B) Latency over throughput.
- C) Durability over performance.
- D) Availability over consistency.

<details><summary>Answer</summary>

**D.** The system favours availability over consistency because a slightly stale leaderboard hurts nobody. Choosing consistency (A) would add cost with no real benefit here.

</details>

**6. In the leaderboard deep dive, what is the "bad" solution and its main problem?**

- A) A Redis sorted set; it cannot sort by time.
- B) Running the group-and-sort query on every poll; 100k users every 5 seconds overload the database.
- C) Caching in Redis; it is always too fresh.
- D) Using WebSockets; they cannot carry rankings.

<details><summary>Answer</summary>

**B.** Each client poll triggers a heavy query over many submissions, which overloads the database exactly when people care most. The Redis sorted set (A) is the "great" option, not the bad one.

</details>

**7. What is the main drawback of the "good" leaderboard option (cache rebuilt every ~30 seconds)?**

- A) It sends every poll to the database.
- B) It requires WebSockets.
- C) The leaderboard can be up to 30 seconds stale, causing confusing jumps.
- D) Redis cannot store more than 100 users.

<details><summary>Answer</summary>

**C.** It cuts database load a lot, but data is only as fresh as the last rebuild. A is wrong because polls read from the cache, never the database.

</details>

**8. Why is a Redis sorted set the "great" leaderboard choice?**

- A) Redis keeps members in score order at all times, so reading the top N is instant, and it is updated on every passing submission.
- B) It removes the need to store submissions in the database.
- C) It pushes updates to clients over WebSockets automatically.
- D) It replaces the need for a GSI by sorting DynamoDB directly.

<details><summary>Answer</summary>

**A.** No sorting is needed at request time and the database load disappears. B is wrong: submissions are still written to the database, which also lets us rebuild Redis if it fails.

</details>

**9. A candidate wants WebSockets to push leaderboard updates. What is the best judgement?**

- A) WebSockets are required for any live leaderboard.
- B) WebSockets are wrong and will not work.
- C) Use WebSockets and also poll every second.
- D) It works but is overkill; polling every 5 seconds is simpler and good enough for this modest user base.

<details><summary>Answer</summary>

**D.** Knowing the more complex option and explaining why you don't need it shows good judgement. B is wrong: WebSockets would work, they are just unnecessary.

</details>

**10. Why is vertical scaling the "bad" plan for running code at contest peaks?**

- A) It needs a queue that bigger machines cannot use.
- B) About 1,667 cores are needed to clear the peak in a minute, beyond the biggest machines, and a big box sits idle most of the time.
- C) Bigger machines cannot run Docker.
- D) It makes the leaderboard stale.

<details><summary>Answer</summary>

**B.** The math (about 100,000 CPU-seconds) exceeds what one machine can provide, and resizing on the fly is hard. C is false; the problem is capacity and cost, not compatibility.

</details>

**11. What is the main risk of the "good" horizontal scaling with auto-scaling (ECS)?**

- A) Over-provisioning, paying for more containers than needed.
- B) Losing all submissions when a container dies.
- C) Containers can no longer be per language.
- D) The API server cannot scale out.

<details><summary>Answer</summary>

**A.** The source names over-provisioning as the main risk, and it's manageable since scaling down is easy. B is closer to the reason for adding a queue, which gives retries.

</details>

**12. After adding SQS in front of the containers, what must change on the client side?**

- A) Nothing; submit still returns results directly.
- B) The client must open a WebSocket to SQS.
- C) Submit returns right away, so the client polls `GET /check/:id` about once a second for results.
- D) The client must run the tests locally.

<details><summary>Answer</summary>

**C.** The flow is now asynchronous, so results come from a separate check endpoint. A is a listed mistake: adding a queue but forgetting the submit call no longer returns results.

</details>

**13. An interviewer says the queue is over-engineering at this scale. What is the strongest reason to keep it?**

- A) SQS makes containers start faster.
- B) Retries if a container crashes mid-run, and a buffer so no submissions are dropped during spikes.
- C) SQS stores the leaderboard.
- D) It removes the need for container security.

<details><summary>Answer</summary>

**B.** The main value is retries plus buffering. It is fair to admit it may be overkill, especially if contest spikes are known in advance, and weigh that out loud. C is wrong: the leaderboard lives in Redis.

</details>

**14. In the max-depth-of-a-binary-tree example, how is the tree stored in the test cases?**

- A) As a level-order list with `null` for missing children, e.g. `[3,9,20,null,null,15,7]`.
- B) As a separate Python `TreeNode` object for each language.
- C) As a pre-compiled Java binary.
- D) As a depth-first string of node names.

<details><summary>Answer</summary>

**A.** The tree is serialised in level order, and each language's harness turns it into a real `TreeNode`. B is the maintenance nightmare we avoid by keeping one language-neutral set of test cases.

</details>

**15. What best describes what a senior (E5) candidate is expected to show?**

- A) Mostly breadth, with the interviewer driving all deep dives.
- B) Drive the whole conversation; this question is rarely asked at their level.
- C) Only a correct API and data model.
- D) Move fast through the high-level design, compare containers, VMs and serverless, and explain how test cases actually run in any language.

<details><summary>Answer</summary>

**D.** Seniors spend their time on safe code execution and how tests really run. A describes mid-level, and B describes staff+.

</details>

---

## 2. Design a Web Crawler <a id="quiz-web-crawler"></a>

> Notes: [web-crawler-detailed.md](web-crawler/web-crawler-detailed.md) | [web-crawler-recap.md](web-crawler/web-crawler-recap.md) | [Back to index](#index)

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

---

## 3. Design an Ad Click Aggregator <a id="quiz-ad-click-aggregator"></a>

> Notes: [ad-click-aggregator-detailed.md](ad-click-aggregator/ad-click-aggregator-detailed.md) | [ad-click-aggregator-recap.md](ad-click-aggregator/ad-click-aggregator-recap.md) | [Back to index](#index)

### Flashcards

<details><summary><b>1.</b> What are the two core functional requirements?</summary>

Users can click an ad and be redirected to the advertiser's website. Advertisers can query click metrics over time, with a minimum granularity of 1 minute.

</details>

<details><summary><b>2.</b> What scale do we design for?</summary>

10M active ads and a peak of 10k clicks per second. The average is about 1k clicks per second, which is roughly 100M clicks a day.

</details>

<details><summary><b>3.</b> Is this problem read-heavy or write-heavy, and why does that matter?</summary>

Write-heavy. 10k clicks a second dwarfs advertiser reads, so the design focuses on taking in many small events without losing any and counting ahead of time so reads are cheap.

</details>

<details><summary><b>4.</b> Which two non-functional requirements pull against each other?</summary>

"As real time as possible" and "accurate, never lose a click". Fast pipelines take shortcuts, accurate ones double-check, so the design has to balance both.

</details>

<details><summary><b>5.</b> What does the click endpoint look like and what does it return?</summary>

`GET /click?adId=...&impressionId=...`. It records the click and returns a 302 redirect to the advertiser's URL.

</details>

<details><summary><b>6.</b> Why shouldn't the browser send the redirect URL or the timestamp?</summary>

Don't trust the client. The server looks up the redirect URL in the Ad DB using the `adId` and sets its own timestamp.

</details>

<details><summary><b>7.</b> Why is a server-side redirect better than a client-side redirect?</summary>

Every click has to pass through our server, so none can be missed. With a client-side redirect, users can copy the URL or use an extension and skip our tracking.

</details>

<details><summary><b>8.</b> Why is Cassandra a good fit for raw click events but bad for dashboards?</summary>

Its LSM tree (commit log, memtable, SSTables) makes writes and single-row reads fast. It is poor at range scans and aggregations, which is why we count ahead of time.

</details>

<details><summary><b>9.</b> What are the two main problems with the batch (Spark every few minutes) design?</summary>

Delay: advertisers always see data a few minutes old. Spikes: a burst makes the next batch bigger, it can overrun the interval, and later batches fall further behind.

</details>

<details><summary><b>10.</b> What are event time and watermarks in Flink?</summary>

Event time is when the click actually happened, so late clicks still land in the right minute. A watermark says "no more events older than time T are expected", which tells Flink when it is safe to close a window.

</details>

<details><summary><b>11.</b> What lever does streaming give us that batch does not?</summary>

Flink windows can shrink to a few seconds, and the flush interval can be set separately from the window. Running Spark every few seconds isn't realistic because of job startup overhead.

</details>

<details><summary><b>12.</b> How do we partition the stream and the self-run OLAP DB?</summary>

Shard the stream by `AdId` so each ad's clicks land on one shard, with one Flink job per shard. Shard a self-run OLAP DB like ClickHouse by `AdvertiserId` so "show me all my ads" hits one node.

</details>

<details><summary><b>13.</b> What is the "celebrity" fix for hot ads?</summary>

For popular ads only, the partition key becomes `AdId:0` to `AdId:N` to spread clicks across partitions. Flink strips the suffix and upserts by adding to the existing count under the original `AdId`.

</details>

<details><summary><b>14.</b> What retention period do we set on Kinesis and why?</summary>

7 days. If Flink goes down, it can come back and re-read the clicks it missed from the stream.

</details>

<details><summary><b>15.</b> What is a Lambda architecture in this design?</summary>

Flink is the speed layer giving fast, mostly-right numbers. Spark recounting raw clicks from S3 is the batch layer and source of truth, and a Reconciliation Worker fixes the OLAP DB when they differ.

</details>

<details><summary><b>16.</b> What is an impression and why use its ID as the idempotency key?</summary>

An impression is one showing of an ad on someone's screen. Using a fresh impression ID per showing allows one counted click per ad instance, which still allows retargeting.

</details>

<details><summary><b>17.</b> Why must dedup happen before the stream, not in Flink?</summary>

Flink counts per minute. Two duplicate clicks on either side of a minute boundary would land in different windows and both get counted.

</details>

<details><summary><b>18.</b> How do we stop attackers from inventing fake impression IDs?</summary>

Sign the impression ID together with the `adId` using an HMAC and a secret key. The Click Processor checks the signature, which takes microseconds.

</details>

<details><summary><b>19.</b> How big is the dedup cache and how do we keep it safe?</summary>

About 1.6 GB a day (100M impressions x 16 bytes). Use Redis Cluster with a replica and persistence (RDB or AOF), plus a TTL of a day or two per entry.

</details>

<details><summary><b>20.</b> How do roll-up tables help low-latency queries?</summary>

A year at 1-minute granularity is over half a million rows per ad. A nightly job builds daily or weekly tables, dashboards query those first and drill into minutes only when zooming in.

</details>

### Quiz

**1. Why is the "store raw clicks and run GROUP BY per query" design rejected?**

- A) The database can't store 100 bytes per click
- B) The database becomes a write bottleneck at 10k/s and every dashboard load scans millions of rows
- C) SQL can't count distinct users
- D) It can't support a 302 redirect

<details><summary>Answer</summary>

**B.** At this scale writes overload the DB and the `GROUP BY` breaks the sub-second query goal. Storage size (A) is not the issue; 10 GB a day is easy to store.

</details>

**2. An interviewer asks how many events a 5-minute batch at peak holds. What's the best answer?**

- A) About 300k events, ~30 MB
- B) About 30M events, ~3 GB
- C) About 50k events, ~5 MB
- D) About 3M events, ~300 MB, which one machine could handle

<details><summary>Answer</summary>

**D.** 10k/s x 300 s = 3M events at ~100 bytes each is ~300 MB. Spark isn't strictly needed for that volume, but gives room to grow.

</details>

**3. Why does the doc prefer an OLAP database over a time series database?**

- A) We have millions of ad IDs and advertisers will want to slice by more dimensions like device or country
- B) Time series databases can't store timestamps at minute granularity
- C) OLAP databases are row-oriented, which makes SUM faster
- D) Time series databases don't support writes

<details><summary>Answer</summary>

**A.** OLAP handles many series and dimensions better. C is wrong because OLAP stores data by column, not by row, which is what makes `COUNT` and `SUM` fast.

</details>

**4. What does the client-side redirect design get wrong?**

- A) It is too slow because it adds a server hop
- B) It needs a 302 response the browser can't follow
- C) Users can reach the advertiser's site without passing through our tracking
- D) It requires users to log in

<details><summary>Answer</summary>

**C.** Users can copy the URL or use an extension, so clicks go missing. A describes the trade-off of the server-side redirect, not the client-side one.

</details>

**5. Flink windows are 1 minute and Spark runs every minute. Which statement is most honest?**

- A) Streaming is always minutes faster than batch
- B) Delay is roughly the same; the real gain is that Flink windows and flush intervals can be made much shorter
- C) Batch is faster because Spark has no startup cost
- D) Flink can't produce per-minute counts

<details><summary>Answer</summary>

**B.** With equal intervals the delay is similar; streaming wins because it can flush partial results every few seconds. C is wrong because Spark job startup overhead is exactly why it can't run every few seconds.

</details>

**6. A Nike ad with LeBron James goes viral and overloads one Kinesis shard. What's the great fix?**

- A) Add a suffix `AdId:0..N` for hot ads to spread them, and have Flink strip it and upsert into the original `AdId`
- B) Drop clicks above the shard limit
- C) Repartition the whole stream by `userId`
- D) Switch the stream to Cassandra

<details><summary>Answer</summary>

**A.** Splitting only hot ads spreads the load while totals still combine correctly via additive upserts. C would break per-ad grouping and doesn't target the hot key.

</details>

**7. A candidate proposes Flink checkpointing to S3. What's the strongest senior response?**

- A) Always required for exactly-once, so add it
- B) Replace the stream with checkpoints only
- C) Checkpoint every second to be safe
- D) Question it: with 1-minute windows we lose at most a minute and can replay from the stream

<details><summary>Answer</summary>

**D.** Checkpointing matters for long windows like a day or week; here replaying the 7-day-retained stream is enough. Proposing it out of habit (A) is listed as a common mistake.

</details>

**8. What does stream retention NOT protect against?**

- A) Flink crashing and restarting
- B) A single broker failing
- C) Bugs, bad deploys or events counted in the wrong window
- D) Clicks missed while Flink was down

<details><summary>Answer</summary>

**C.** Retention keeps raw clicks for replay but can't catch wrong counts; that's why reconciliation exists. A and D are exactly what retention handles.

</details>

**9. How do raw clicks reach S3 for reconciliation without loading Flink?**

- A) Kafka Connect S3 Sink Connector or Kinesis Data Firehose, straight from the stream
- B) Flink writes every raw event to S3 alongside its counts
- C) The Click Processor writes to S3 synchronously before redirecting
- D) The OLAP DB exports to S3 nightly

<details><summary>Answer</summary>

**A.** Both streams support dumping to S3 out of the box. B would add load to Flink, which the design avoids.

</details>

**10. Why is deduplicating on `userId` + `adId` the bad solution?**

- A) userIds are too large to store
- B) It needs users to be logged in and allows only one click per user per ad ever, breaking retargeting
- C) It can only run inside Flink
- D) It can't be combined with a 302 redirect

<details><summary>Answer</summary>

**B.** Retargeting shows the same ad to the same person on purpose, and each is a fair click. The real goal is one click per user per ad instance, not per ad.

</details>

**11. In the Click Processor, what is the correct order for a new impression ID?**

- A) Write to the cache, then the stream
- B) Write to the cache only; Flink reads from the cache
- C) Write to the stream and cache in parallel and ignore failures
- D) Write to the stream, then add the ID to the cache

<details><summary>Answer</summary>

**D.** If the cache write fails we may count a rare duplicate, which reconciliation fixes. With A, a failed stream write after the cache write loses the click for good.

</details>

**12. Why sign the impression ID together with the `adId`?**

- A) To compress the ID for the cache
- B) To make the redirect faster
- C) So nobody can invent IDs or replay valid IDs against other ads
- D) So the browser can verify the advertiser

<details><summary>Answer</summary>

**C.** An HMAC with a secret key proves the ID is real and tied to that ad. It adds almost no latency, so B is not the reason.

</details>

**13. The dedup cache goes down and the replica is slow to take over. What should the Click Processor do?**

- A) Fail open: accept clicks without dedup for a while and let reconciliation remove duplicates
- B) Fail closed: reject all clicks until the cache is back
- C) Move dedup into Flink permanently
- D) Stop redirecting users

<details><summary>Answer</summary>

**A.** A duplicate can be fixed later, a lost click can't. Failing closed (B) would lose real clicks, which is worse.

</details>

**14. What is expected from a mid-level (E4) candidate on this problem?**

- A) A fully fault-tolerant design with reconciliation
- B) Teaching the interviewer something new about Flink internals
- C) Deep comparison of every OLAP engine
- D) A working design that sees the need to pre-aggregate and proposes at least batch processing

<details><summary>Answer</summary>

**D.** Mid-level is about 80% breadth; pre-aggregation and a batch solution are the bar. A and B are staff-level expectations.

</details>

**15. Reconciliation corrects some minute-level rows. What else must happen?**

- A) Nothing, roll-ups update automatically
- B) Rebuild the affected daily and weekly roll-ups, and only reconcile fully closed windows
- C) Restart Flink from its last checkpoint
- D) Delete the raw clicks from S3

<details><summary>Answer</summary>

**B.** Otherwise daily totals disagree with minute totals, and touching open windows would fight Flink. Roll-ups are built by a nightly job, so A is wrong.

</details>

---

## 4. Design Proximity Search (Nearby Places, Yelp-style) <a id="quiz-proximity-search"></a>

> Notes: [proximity-search-detailed.md](proximity-search/proximity-search-detailed.md) | [proximity-search-recap.md](proximity-search/proximity-search-recap.md) | [Back to index](#index)

### Flashcards

<details><summary><b>1.</b> What is the one core question at the heart of proximity search?</summary>

How do you index a location so that "what's near me" is fast? Almost every deep dive comes back to that.

</details>

<details><summary><b>2.</b> What are the three core functional requirements?</summary>

Users search for places near a lat/long within a radius (with optional category or name filter, sorted by distance), users view a place's details, and business owners add and update their places.

</details>

<details><summary><b>3.</b> What is the single most important clarifying question to ask up front?</summary>

Are the points static (restaurants) or moving (drivers)? The answer decides the whole index.

</details>

<details><summary><b>4.</b> What are the latency targets in the non-functional requirements?</summary>

Under 500 ms end to end, with the location lookup itself well under 100 ms.

</details>

<details><summary><b>5.</b> Roughly how many searches per second does the system handle?</summary>

About 6,000 per second on average and around 20,000 per second at peak (100M daily users times about 5 searches each).

</details>

<details><summary><b>6.</b> How big is the place dataset, and why does that matter?</summary>

10M places at about 1 KB each is only about 10 GB, so it fits in memory on one machine. The problem is read throughput, not storage.

</details>

<details><summary><b>7.</b> Why can't a normal B-tree index on lat and lng answer "what's near me"?</summary>

A B-tree sorts by one value at a time, but location has two. Even a composite (lat, lng) index sorts by lat first, so you get a whole latitude strip around the planet.

</details>

<details><summary><b>8.</b> What does the Haversine formula do, and how accurate is it?</summary>

It gives the straight-line distance between two points on a sphere using an Earth radius of about 6,371 km. It is off by up to about 0.5%, which is fine for "1.2 km away".

</details>

<details><summary><b>9.</b> What is the "fetch roughly, then filter exactly" pattern?</summary>

The spatial index returns a small set of candidates, then you compute the exact distance on just those and drop anything outside the radius. Every index option uses this pattern.

</details>

<details><summary><b>10.</b> What are the two families of real spatial indexes?</summary>

Spatial trees (quadtree, R-tree, BKD tree), which split the map into regions in a tree, and encoded keys (geohash, S2, H3), which turn lat/long into one value so a normal B-tree can find nearby places.

</details>

<details><summary><b>11.</b> How does a quadtree decide when to split a square?</summary>

When a square holds more than a limit of places (say 100), it splits into four smaller squares. It keeps splitting until every square is under the limit, so dense cities get deep trees and empty areas stay as one big square.

</details>

<details><summary><b>12.</b> How is a geohash built?</summary>

Interleave the bits of latitude and longitude and write the result in base 32. Each extra character zooms into a smaller cell, and nearby places usually share a prefix.

</details>

<details><summary><b>13.</b> What is the geohash boundary problem and how do you fix it?</summary>

Two places 50 m apart can sit on either side of a cell edge and have different prefixes. Fix it by querying your cell plus its 8 neighbours (9 cells), then filtering by exact distance.

</details>

<details><summary><b>14.</b> What index does PostGIS use, and which function does the radius search?</summary>

A GiST index, which behaves like an R-tree. `ST_DWithin` uses the index to find candidates and checks exact distance, taking roughly 50 to 100 ms over 10M rows.

</details>

<details><summary><b>15.</b> What is the big advantage of Elasticsearch for this product?</summary>

Location, text and filters go into one query (for example `geo_distance` plus a text match plus a rating range). It also shards across nodes, answering in roughly 10 to 50 ms.

</details>

<details><summary><b>16.</b> How does Redis store geo points under the hood?</summary>

It turns lat/long into a 52-bit geohash number and stores it as the score in a sorted set. `GEOADD` stores or overwrites a point and `GEOSEARCH` finds points within a radius.

</details>

<details><summary><b>17.</b> In the final Yelp-style design, what role does each of PostGIS, Elasticsearch and Redis play?</summary>

PostgreSQL + PostGIS is the source of truth, Elasticsearch is the search layer, and Redis is the hot cache of results and popular places.

</details>

<details><summary><b>18.</b> Why must the server cap the search radius?</summary>

Without a cap (say 50 km), one request asking for everything within 20,000 km would scan the planet. Large radii also fan out to many shards.

</details>

<details><summary><b>19.</b> How do you handle a search that finds no results within 5 km?</summary>

Widen the radius step by step (5, 10, 25 km) up to the server cap, or switch to "nearest 20 wherever they are".

</details>

<details><summary><b>20.</b> What extra does a senior (E5) candidate show compared to mid-level?</summary>

They compare two or three index options with trade-offs, handle the geohash boundary problem without being asked, separate the source of truth from the search index and explain syncing, and cover caching and sharding.

</details>

### Quiz

**1. Who should set the `owner_id` and `geohash` on a `POST /places` request?**

- A) The client sends both in the request body
- B) The server: owner from the session or JWT, geohash computed from lat/lng
- C) The client sends the geohash, the server sets the owner
- D) The database sets both with default values

<details><summary>Answer</summary>

**B.** The doc says don't trust the client: the owner comes from the session or JWT and the geohash is computed by the server. Letting the client send the geohash (C) would let bad data into the index.

</details>

**2. You add a bounding box query on indexed `lat` and `lng` columns. Why is this only a "good" and not a "great" solution?**

- A) Bounding boxes are always less accurate than Haversine
- B) It needs a PostgreSQL extension to work
- C) It cannot be combined with a distance check
- D) The database still uses one index at a time, so it pulls a whole latitude strip and then filters

<details><summary>Answer</summary>

**D.** It cuts the Haversine work, but the database grabs every place at that latitude and then filters by longitude. A (the box itself being the issue) is wrong; you still run an exact distance check on the results.

</details>

**3. For a 5 km search radius, about how wide is the latitude band of the bounding box on each side?**

- A) About 0.045 degrees
- B) About 0.45 degrees
- C) About 4.5 degrees
- D) About 0.0045 degrees

<details><summary>Answer</summary>

**A.** One degree of latitude is about 111 km, so 5 km is about 0.045 degrees. B would be roughly 50 km, ten times too wide.

</details>

**4. The interviewer asks: "Your geohash query on cell `9q8yy` missed a café 50 metres away. Why, and what do you do?"**

- A) Use a longer geohash so the cell is smaller
- B) Switch to a composite B-tree index on (lat, lng)
- C) The café is across a cell edge; query your cell plus its 8 neighbours, then filter by exact distance
- D) Increase the cache TTL so the café is found later

<details><summary>Answer</summary>

**C.** This is the boundary problem: close places can have different prefixes. A longer geohash (A) makes cells smaller and makes the edge problem worse, not better.

</details>

**5. Which statement about the quadtree option is correct?**

- A) It is stored on disk and is the best choice for the source of truth
- B) It adapts to density and is a reasonable in-memory option for 10M places with a few replicas
- C) It is ideal for drivers because moving a point is free
- D) It handles full-text search natively

<details><summary>Answer</summary>

**B.** It splits dense areas into deep trees and 10M places (about 10 GB) fit in memory. C is wrong because moving a point means removing and re-inserting it, which is fine for restaurants but not drivers.

</details>

**6. The Place Service writes to PostgreSQL and then directly to Elasticsearch. What is the main risk?**

- A) If one write succeeds and the other fails, the two stores drift apart and nothing notices
- B) Elasticsearch cannot store geo points
- C) PostgreSQL becomes eventually consistent
- D) Searches become strongly consistent and slower

<details><summary>Answer</summary>

**A.** Dual writes are fragile. The great solution writes only to PostgreSQL and streams changes through Kafka (CDC) to an Indexer. B is false: Elasticsearch has a `geo_point` field.

</details>

**7. A user searches "pizza near me, rated 4+". Why is adding `name LIKE '%pizza%'` to the PostGIS query a bad solution?**

- A) PostGIS does not support the `AND` keyword
- B) It forces Elasticsearch to reindex
- C) It breaks the GiST index on location
- D) A leading `%` cannot use an index, and there is no relevance ranking or "pizzeria" matching

<details><summary>Answer</summary>

**D.** `LIKE '%...'` scans every candidate and has no typo tolerance or ranking. C is wrong; the location index still works, the text part is what's weak.

</details>

**8. The interviewer says: "Now the points are drivers sending a position every 5 seconds." What do you change?**

- A) Update the PostGIS row on every ping
- B) Reindex the driver in Elasticsearch on every ping
- C) Store live positions in Redis geo with `GEOADD`, find drivers with `GEOSEARCH`, and batch-sync to PostgreSQL about every 60 seconds
- D) Put drivers in the same Elasticsearch index as restaurants

<details><summary>Answer</summary>

**C.** Redis `GEOADD` simply overwrites the old position and runs in memory. A and B are the bad solution because R-tree and BKD indexes are expensive to update constantly.

</details>

**9. How do you remove drivers who went offline without telling the system?**

- A) Keep a second sorted set of "last seen" times and run a job that removes anyone silent for more than about 30 seconds
- B) Put a TTL on the geo key so each driver expires on their own
- C) Delete the whole Redis geo set every minute
- D) Wait for PostgreSQL to sync and delete them there

<details><summary>Answer</summary>

**A.** This is the usual fix. B is the trap: a TTL on a Redis key expires the whole set, not one member.

</details>

**10. You cache search results in Redis keyed by the user's raw coordinates, but the hit rate is near zero. Why, and what is the fix?**

- A) The TTL is too long; lower it to 1 second
- B) Users 10 m apart send different coordinates; round the location to a grid cell (like a 6-character geohash) for the key, then post-filter by exact distance
- C) Redis cannot cache lists; switch to Memcached
- D) Cache in Elasticsearch instead of Redis

<details><summary>Answer</summary>

**B.** Rounding lets everyone in the same block share an entry. Lowering the TTL (A) would make the hit rate even worse.

</details>

**11. In the tiered design, what happens on a search cache miss?**

- A) The Search Service queries PostgreSQL directly with `LIKE`
- B) The request fails and the client retries
- C) The Search Service queries Elasticsearch, caches the result with a short TTL, then filters by exact distance and returns
- D) The Indexer rebuilds the whole cache

<details><summary>Answer</summary>

**C.** Redis is tried first, then Elasticsearch on a miss, and the result is cached. A is wrong because PostgreSQL only handles writes and rare queries the other tiers can't answer.

</details>

**12. Users search "pizza in Brooklyn". What is the great solution?**

- A) Run `ST_Contains` against the Brooklyn polygon on every query
- B) Convert Brooklyn to a 5 km radius circle
- C) Scan all places and check each address string for "Brooklyn"
- D) Work out which areas a place is in when it is written, store those area IDs, and filter by keyword at search time

<details><summary>Answer</summary>

**D.** Boundaries rarely change, so precomputing on write makes search a simple keyword filter. A is the "good" option; point-in-polygon checks on complex shapes are expensive per query.

</details>

**13. Since 10M places fit on one machine, why shard at all?**

- A) Because storage on one machine is too small
- B) For read throughput, keeping data near users, and future growth
- C) Because PostGIS requires at least three shards
- D) To avoid needing a cache

<details><summary>Answer</summary>

**B.** The doc says storage isn't the reason. A is the common mistake: reaching for sharding before noticing the data fits on one machine.

</details>

**14. Why is sharding by geohash prefix with consistent hashing "great" compared to sharding by region?**

- A) Busy areas can be split across more shards and rebalancing is easier, while border searches use scatter-gather
- B) It removes the need to merge results
- C) Every search always hits exactly one shard
- D) It makes large-radius searches faster than small ones

<details><summary>Answer</summary>

**A.** Region sharding is uneven (New York vs Montana). C is wrong because searches near cell edges fan out to several shards and results are merged by distance.

</details>

**15. Which pairing of index to data type matches the doc's interview soundbite?**

- A) Encoded keys for shapes, spatial trees for moving points
- B) Elasticsearch for drivers, Redis for text search
- C) Spatial trees for shapes like delivery zones, encoded keys like geohash for lots of points, especially moving ones
- D) Quadtree for everything, since it is the fastest

<details><summary>Answer</summary>

**C.** That is the suggested line, plus "always finish with an exact distance check". A reverses the pairing.

</details>

---

## 5. Design Netflix (OTT Video Streaming) <a id="quiz-netflix"></a>

> Notes: [netflix-detailed.md](netflix/netflix-detailed.md) | [netflix-recap.md](netflix/netflix-recap.md) | [Back to index](#index)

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

---

## 6. Design an E-commerce Platform (Amazon) <a id="quiz-ecommerce-amazon"></a>

> Notes: [ecommerce-amazon-detailed.md](ecommerce-amazon/ecommerce-amazon-detailed.md) | [ecommerce-amazon-recap.md](ecommerce-amazon/ecommerce-amazon-recap.md) | [Back to index](#index)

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

---

## 7. Design Google Docs (Collaborative Editing) <a id="quiz-google-docs"></a>

> Notes: [google-docs-detailed.md](google-docs/google-docs-detailed.md) | [google-docs-recap.md](google-docs/google-docs-recap.md) | [Back to index](#index)

### Flashcards

<details><summary><b>1.</b> What is the hardest part of designing Google Docs?</summary>

Convergence. Every screen must end up with exactly the same text no matter who typed what or in which order the server heard it, and no keystroke may silently disappear.

</details>

<details><summary><b>2.</b> What are the four core functional requirements?</summary>

Create, open, update and delete documents; let many users edit the same document at once; show each other's changes in real time; and show other users' cursors and presence.

</details>

<details><summary><b>3.</b> What is left "below the line" for functional requirements?</summary>

Rich document structure (we assume plain text), permissions and sharing levels, and document history or versioning.

</details>

<details><summary><b>4.</b> What latency target do we set for edits to appear on other screens?</summary>

About 200 ms.

</details>

<details><summary><b>5.</b> Why do we cap a document at about 100 concurrent editors?</summary>

All edits to one document go through one server, so one document can't be spread across machines. The cap keeps that single-owner consistency problem manageable.

</details>

<details><summary><b>6.</b> Roughly how many operations per second does one busy document produce?</summary>

About 500 ops/s: 100 editors at roughly 5 keystrokes per second. Each op is under 100 bytes.

</details>

<details><summary><b>7.</b> What are the four core entities?</summary>

Editor, Document, Edit (operation) and Cursor. The Edit is the most important one.

</details>

<details><summary><b>8.</b> Why is the API split between HTTP and a WebSocket?</summary>

Document management (CRUD) is occasional request and response work, so HTTP fits. Live editing needs the server to push others' edits instantly, which needs a two-way connection that stays open.

</details>

<details><summary><b>9.</b> Why is there no "save the whole document" API call?</summary>

Any whole-document write would wipe out edits other people made at the same time. Clients can only send small operations.

</details>

<details><summary><b>10.</b> What is `seq` and who assigns it?</summary>

A per-document number the server gives each operation so every operation has one agreed order. The server assigns it, never the client.

</details>

<details><summary><b>11.</b> What does Operational Transformation (OT) do?</summary>

Before applying an incoming operation, the server rewrites it to account for operations that landed first that the sender hadn't seen, so the edit still means what the user intended.

</details>

<details><summary><b>12.</b> How does a CRDT avoid transforming positions?</summary>

Every character gets a permanent unique ID and a position that sits between its neighbours, like a fraction. Ties are broken the same way everywhere (for example by user ID), so all copies agree without a central server.

</details>

<details><summary><b>13.</b> What is a tombstone in a CRDT?</summary>

A deleted character is only marked as deleted, not removed, so a late-arriving insert that refers to it still knows where to go. Tombstones pile up over time.

</details>

<details><summary><b>14.</b> Why are cursors never stored in a database?</summary>

They change constantly, are worthless a minute later, and losing one is harmless. They live in memory on the WebSocket server.

</details>

<details><summary><b>15.</b> How is the current text of a document built when it is opened?</summary>

Load the base blob from object storage, then replay every operation in the operations DB written since that blob.

</details>

<details><summary><b>16.</b> Why does the client also run OT?</summary>

The client shows its own edits immediately before the server confirms them, so it must transform incoming operations against its own unconfirmed ones to end up matching the server's order.

</details>

<details><summary><b>17.</b> What is a lease and why do we need one?</summary>

An ownership claim on a document that expires unless the server keeps renewing it. It ensures exactly one server owns a document, even during crashes or rebalancing.

</details>

<details><summary><b>18.</b> What triggers compaction, and what is the fallback trigger?</summary>

Compaction runs when a document has zero active editors. The fallback is compacting once the log passes N operations, for documents that never go idle.

</details>

<details><summary><b>19.</b> Why is Cassandra a good fit for the operations log?</summary>

The workload is a firehose of tiny appends read back in order per document. Partitioning by `document_id` with `seq` as the clustering key makes "all edits since seq N" one fast read and scales writes by adding nodes.

</details>

<details><summary><b>20.</b> In one line, how does Google Sheets differ from Docs?</summary>

Sheets is Docs' collaboration engine plus a cell model plus a formula engine with a dependency graph.

</details>

### Quiz

**1. Alice changes `cat` to `cats` and Bob, who never saw her change, changes `cat` to `cat!`. Both clients send the whole document and the last save wins. What happens?**

- A) Both edits are merged into `cats!`
- B) Alice's "s" is lost because Bob's save overwrites it
- C) The server rejects Bob's save as a conflict
- D) The copies diverge but no data is lost

<details><summary>Answer</summary>

**B.** This is the classic lost update problem: Bob's copy doesn't contain Alice's "s", so his full save overwrites it. Nothing in a last-write-wins design merges the two edits, so A is wrong.

</details>

**2. The doc is `cat`. Alice sends `insert(0, "A ")` and Bob sends `delete(2, 1)` at the same time. The server applies Alice's first and then Bob's as written. What is the result?**

- A) `A ca`
- B) `ca`
- C) `A cat`
- D) `A at`

<details><summary>Answer</summary>

**D.** Position 2 in `A cat` is now "c", so applying Bob's delete as written removes the wrong letter. `A ca` (A) is what you get only after OT shifts Bob's delete to `delete(4, 1)`.

</details>

**3. In the same scenario, what does OT turn Bob's `delete(2, 1)` into?**

- A) `delete(4, 1)`
- B) `delete(0, 1)`
- C) `delete(2, 3)`
- D) It drops Bob's operation

<details><summary>Answer</summary>

**A.** Alice inserted 2 characters before Bob's target, so everything Bob pointed at moved 2 places right. Dropping the operation (D) would break the "no edit is silently lost" rule.

</details>

**4. Alice and Bob both insert at position 3 of `cat`. What matters most about the tie-break rule OT uses?**

- A) It always favours the document owner
- B) It must put the shorter insert first
- C) It must be applied the same way on every copy
- D) It must use client timestamps

<details><summary>Answer</summary>

**C.** The exact rule (for example "server-ordered first stays left") doesn't matter much; what matters is that it is the same everywhere so copies converge. Client timestamps (D) can't be trusted, and the server owns ordering.

</details>

**5. The interviewer asks: "Why pick OT over CRDTs for this design?" What is the best answer?**

- A) CRDTs can't guarantee convergence
- B) We already route every editor of a document to one server, so OT fits and keeps each operation tiny
- C) OT supports long offline editing better
- D) OT needs no transform functions

<details><summary>Answer</summary>

**B.** OT needs a central place to order edits, which we already have, while CRDTs add per-character metadata and tombstones. C is backwards: offline and peer-to-peer editing are where CRDTs shine.

</details>

**6. A new requirement arrives: users must edit for hours offline and merge later. Which change makes the most sense?**

- A) Look at CRDTs, since they merge without a server deciding the order
- B) Keep OT and make clients send whole documents on reconnect
- C) Switch WebSocket routing to round robin
- D) Store cursors in Cassandra

<details><summary>Answer</summary>

**A.** Offline editing is the main reason to consider CRDTs, at the cost of extra metadata and tombstones. Sending whole documents (B) brings back the lost update problem.

</details>

**7. Why does load-balancing WebSocket connections round robin break the design?**

- A) Round robin can't handle long-lived connections
- B) It overloads the API Gateway
- C) It makes cursors disappear
- D) Editors of one document land on different servers that each order edits on their own, so the document diverges

<details><summary>Answer</summary>

**D.** OT needs one place that owns the order per document. Round robin is fine for the stateless Document Service, so A misses the real issue: state and ordering, not connection length.

</details>

**8. What is the problem with routing WebSockets by `hash(documentId) % N`?**

- A) Different documents all land on the same server
- B) Editors of one document land on different servers
- C) When N changes, almost every document maps to a new server and nearly every user is disconnected
- D) It needs a coordination service on every request

<details><summary>Answer</summary>

**C.** Modulo hashing does keep one document on one server (so B is wrong), but adding or removing a server reshuffles nearly everything. Consistent hashing fixes this by moving only documents next to the changed server on the ring.

</details>

**9. During a server crash, two WebSocket servers briefly both think they own document 42. What prevents this?**

- A) A lease on each document that expires unless the owner keeps renewing it
- B) Round-robin failover in the load balancer
- C) Having clients pick the owner
- D) Rewriting the blob after each edit

<details><summary>Answer</summary>

**A.** The lease guarantees exactly one owner; if the owner dies the lease runs out and another server safely takes over. Letting clients choose (C) would recreate split ordering.

</details>

**10. When should the server acknowledge an edit to the client?**

- A) As soon as it arrives, before transforming it
- B) After it is transformed, given a `seq` and saved to the operations DB
- C) After it is broadcast to other clients
- D) After the next compaction

<details><summary>Answer</summary>

**B.** Saving before acknowledging makes the edit durable, so a crash never loses confirmed work. Acking on arrival (A) is a listed common mistake.

</details>

**11. Which storage approach is the "good" (not great) option for edits?**

- A) Rewrite the S3 blob on every keystroke
- B) Store the whole document in Cassandra on every change
- C) Base blob in object storage plus an append-only operation log in Cassandra, never trimmed
- D) Keep everything only in WebSocket server memory

<details><summary>Answer</summary>

**C.** Blob plus log works, but the log grows forever and loading old documents gets slow; compaction makes it great. Rewriting the blob per keystroke (A) is the bad option: slow, costly, and prone to overwrites.

</details>

**12. Why is compaction run through a message queue and background workers rather than inline?**

- A) The queue is needed to assign `seq` numbers
- B) Workers are needed to broadcast edits
- C) Compaction must finish before the user can close the document
- D) Compaction is slow, no user is waiting on it, and the queue absorbs bursts like many documents closing at 6 p.m.

<details><summary>Answer</summary>

**D.** It's textbook background work. C is wrong because compaction is triggered after the last editor leaves, so nobody waits on it.

</details>

**13. How should a compaction worker swap in the new blob safely?**

- A) Write the new blob under a new key, point the metadata row at it, then delete only ops up to the compacted `seq`
- B) Delete the operations first, then overwrite the old blob
- C) Overwrite the old blob in place and delete all ops
- D) Ask clients to upload their copy

<details><summary>Answer</summary>

**A.** If the worker crashes halfway, the old blob and log are still intact and the job can be retried, and edits from someone who reopened mid-compaction are kept. Deleting ops first (B) risks losing data on a crash.

</details>

**14. A user opens a doc and gets a slightly stale blob from the CDN. Is that a problem?**

- A) Yes, the CDN must be disabled for documents
- B) Yes, the user must wait for compaction
- C) No, the WebSocket catches the client up by sending operations after the blob's last `seq`
- D) No, because stale text is acceptable in Docs

<details><summary>Answer</summary>

**C.** The CDN serves the bulk of the text fast and the WebSocket replays the rest. D is wrong: convergence is never traded away; staleness is only fine because it gets fixed.

</details>

**15. At which level is the candidate expected to raise leases, crash recovery, the hot-document ceiling and safe compaction before being asked?**

- A) Mid-level (E4)
- B) Staff+ (E6+)
- C) Senior (E5)
- D) Any level, but only if the interviewer asks

<details><summary>Answer</summary>

**B.** Staff+ should go deep on several areas unprompted. Senior (C) is expected to explain OT vs CRDTs, consistent hashing and blob plus log with compaction, but not necessarily all these failure details unprompted.

</details>

---

## 8. Design WhatsApp <a id="quiz-whatsapp"></a>

> Notes: [whatsapp-detailed.md](whatsapp/whatsapp-detailed.md) | [whatsapp-recap.md](whatsapp/whatsapp-recap.md) | [Back to index](#index)

### Flashcards

<details><summary><b>1.</b> What are the four core functional requirements?</summary>

Users can start group chats with up to 100 people, send and receive messages, get messages sent while they were offline (up to 30 days), and send and receive media.

</details>

<details><summary><b>2.</b> What are the five core non-functional requirements?</summary>

Delivery to online users in under 500 ms, guaranteed delivery, scale to billions of users, don't keep messages on servers longer than needed, and fault tolerance.

</details>

<details><summary><b>3.</b> Why can we design only for group chats?</summary>

A 1:1 chat is just a group chat with two people. If groups work, 1:1 works for free.

</details>

<details><summary><b>4.</b> What are the four core entities?</summary>

User, Chat (2 to 100 users), Message (text plus optional attachments) and Client (one device of a user).

</details>

<details><summary><b>5.</b> Why use a WebSocket instead of a REST API?</summary>

Messages flow both ways all the time and the server must push to clients without being asked. A WebSocket stays open so either side can send at any time.

</details>

<details><summary><b>6.</b> Why an L4 load balancer instead of L7?</summary>

A long-lived socket only needs to land on one server and stay there. We need none of the HTTP routing features of L7, so L4 does the job with less overhead.

</details>

<details><summary><b>7.</b> Why does the client ack every message it receives?</summary>

The ack proves the message reached the device. Only then can the server safely delete its Inbox entry, which is what makes guaranteed delivery possible.

</details>

<details><summary><b>8.</b> How is the ChatParticipant table keyed, and why is there a GSI?</summary>

Partition key `chatId`, sort key `participantId`, to find all members of a chat. A GSI flips it (`participantId` then `chatId`) to find all chats a user belongs to.

</details>

<details><summary><b>9.</b> What is the Inbox?</summary>

A list of messages not yet delivered to a recipient. Every message gets an Inbox row per recipient, and the row is deleted once the client acks.

</details>

<details><summary><b>10.</b> What is the key ordering rule for sending a message?</summary>

Save first, then deliver. Write the Message and Inbox rows, return success, and only then try real-time delivery. A failed push just means the message waits in the Inbox.

</details>

<details><summary><b>11.</b> How do we meet "don't keep messages longer than needed"?</summary>

Delete Inbox rows on ack, and put a 30-day TTL on Inbox, Message and blob storage items so they are cleaned up automatically.

</details>

<details><summary><b>12.</b> Roughly how many messages per second and writes per second?</summary>

200M daily users x 20 messages is 4B a day, about 40K messages per second. With Inbox writes and groups, about 100K writes per second, which DynamoDB handles when partitioned by user.

</details>

<details><summary><b>13.</b> Why do we need hundreds of Chat Servers?</summary>

With 1B users about 200M are online at once, and one host holds about 1–2M connections. 200M divided by 1–2M is hundreds of servers.

</details>

<details><summary><b>14.</b> Why is a Kafka topic per user a bad idea?</summary>

Kafka isn't built for billions of topics. Each topic costs about 50 KB, so 1B users means 50 TB or more of overhead alone.

</details>

<details><summary><b>15.</b> What delivery guarantee does Redis Pub/Sub give, and why is that OK?</summary>

At-most-once: if nobody listens or Redis hiccups, the message is dropped. That's fine because the message was already saved to the Inbox, so the client gets it on sync.

</details>

<details><summary><b>16.</b> What changes to support multiple devices per user?</summary>

Add a Clients table, make the Inbox per client instead of per user, and deliver to every client. Pub/Sub still subscribes by user id. Cap at about 3 clients per account.

</details>

<details><summary><b>17.</b> What is the heartbeat setup and its worst-case detection time?</summary>

The server pings every 10–30 s and expects a pong within about 5 s. With a 10 s interval and 5 s timeout, any dead connection is caught within 15 seconds.

</details>

<details><summary><b>18.</b> How do we handle out-of-order messages?</summary>

We mostly don't. Servers sync clocks with NTP, stamp each message on arrival, and clients sort by that server timestamp. Users prefer speed over perfect order.

</details>

<details><summary><b>19.</b> How does the great "last seen" design work?</summary>

Store only the last disconnect time (with a conditional write), and ask the target's Chat Server over Pub/Sub whether they are online now. The client merges both answers.

</details>

<details><summary><b>20.</b> What is the breadth vs depth split expected at each level?</summary>

Mid-level about 80/20, senior about 60/40, staff+ about 40/60 breadth to depth.

</details>

### Quiz

**1. Why is Redis Pub/Sub a better fit than Kafka for routing messages between Chat Servers?**

- A) Redis guarantees exactly-once delivery while Kafka does not
- B) Redis Pub/Sub stores nothing, so a channel is just a cheap in-memory pointer to subscribers
- C) Kafka cannot be sharded across many nodes
- D) Redis keeps messages on disk for 30 days

<details><summary>Answer</summary>

**B.** Pub/Sub channels are almost free because nothing is stored, while each Kafka topic carries disk and offset overhead (~50 KB). A is wrong: Redis Pub/Sub is at-most-once, not exactly-once.

</details>

**2. The interviewer asks: "A message is published to Redis but the recipient's server misses it. Is the message lost?" What do you say?**

- A) Yes, Pub/Sub is at-most-once, so the message is gone
- B) No, Redis retries until the recipient acks
- C) No, it was already saved to the Message table and Inbox before publishing, so the client gets it on sync
- D) No, the sender's client resends it automatically after 30 seconds

<details><summary>Answer</summary>

**C.** Save first, then deliver: the Inbox row stays until the client acks. A is the trap; Pub/Sub can drop it, but the durable Inbox means it is never lost.

</details>

**3. Which media design is rated "great"?**

- A) The client gets a pre-signed URL and uploads straight to blob storage, then sends the URL in the message
- B) The Chat Server receives the file and forwards it to blob storage
- C) The file is sent over the WebSocket and stored in DynamoDB
- D) The file is pushed through a CDN to all recipients

<details><summary>Answer</summary>

**A.** Direct upload with pre-signed URLs keeps heavy bytes off the Chat Server entirely. B is only "good" because the Chat Server is still a pointless middle step.

</details>

**4. Why does the design say a CDN in front of blob storage won't help much?**

- A) CDNs cannot serve encrypted files
- B) Pre-signed URLs don't work with CDNs
- C) Media is deleted too quickly for caching
- D) A chat has at most 100 people, so the same file isn't downloaded many times

<details><summary>Answer</summary>

**D.** CDNs pay off when one file is read many times, which small chats don't do. C sounds plausible but the TTL is 30 days, so that isn't the reason given.

</details>

**5. What is the main weakness of consistent hashing users to Chat Servers?**

- A) Users can never be found once assigned
- B) Every server must talk to every other server, and adding servers needs careful handoff to avoid a thundering herd
- C) It needs one Kafka topic per server
- D) It cannot work with an L4 load balancer

<details><summary>Answer</summary>

**B.** All-to-all connections push you to few large servers, and rebalancing must move users gradually and dual-send during the move. A is wrong: the registry (Etcd/ZooKeeper) always knows the owner.

</details>

**6. Why is "just add a load balancer and more servers" rated bad?**

- A) The server that receives a message doesn't know where recipients are connected, so it can't deliver
- B) Load balancers cannot handle WebSockets
- C) It costs too much hardware
- D) DynamoDB can't handle the extra servers

<details><summary>Answer</summary>

**A.** It ignores the routing problem between servers. B is wrong: the design already uses an L4 load balancer for WebSockets.

</details>

**7. Most chats are 1:1 and each user has about 250 of them. Which Pub/Sub channel scheme fits best?**

- A) One channel per chat, because sends publish to one channel
- B) One channel per message
- C) One channel per user, because each connected user needs only one subscription
- D) One global channel for all users

<details><summary>Answer</summary>

**C.** Per user means 1 subscription instead of 250 per connected user. A saves publishing only for big groups, which are rare here.

</details>

**8. A senior candidate is asked how to handle a few large groups under the per-user channel scheme. Best answer?**

- A) Ban groups over 25 people
- B) Switch everything to per-chat channels
- C) Write big-group messages to Kafka instead
- D) Use per-chat channels only for chats above a size threshold (say 25), publishing to both while a chat crosses it

<details><summary>Answer</summary>

**D.** A hybrid handles this small "celebrity problem" without hurting the common 1:1 case. B is wrong because it brings back hundreds of subscriptions per user for 1:1 chats.

</details>

**9. How is a silently dead WebSocket best detected?**

- A) Wait for TCP keepalive to time out
- B) Server heartbeats every 10–30 s with a short pong timeout
- C) Ack timeouts on message delivery only
- D) Ask the client to reconnect every minute

<details><summary>Answer</summary>

**B.** Heartbeats find dead connections within seconds, even during quiet periods. C is only "good" because it only notices failures while a message is being sent.

</details>

**10. Which is the "great" way for a connected client to notice it missed a message?**

- A) Put a per-user sequence number in each heartbeat; if the client is behind, it syncs
- B) Poll the Inbox every 30 seconds
- C) Use per-chat sequence numbers only
- D) Rely on TCP retransmission

<details><summary>Answer</summary>

**A.** It reuses heartbeats, catches gaps across all chats within one interval, and costs almost nothing. C only notices a gap when the next message in that chat arrives.

</details>

**11. Why is polling every 30 seconds only "good"?**

- A) It can't find missed messages at all
- B) It needs a Kafka topic per user
- C) 200M clients polling every 30 s is about 7M queries per second just for syncing
- D) It breaks the 30-day TTL

<details><summary>Answer</summary>

**C.** It works and is tunable, but the load grows with connected users. A is wrong: polling does find missed messages, just slowly and expensively.

</details>

**12. Why make the Inbox per client instead of per user?**

- A) To reduce the number of DynamoDB tables
- B) So Pub/Sub can subscribe by device
- C) Because users can't log in on more than one device
- D) So a laptop that was off still gets a message the phone already acked

<details><summary>Answer</summary>

**D.** Each device must track its own undelivered messages. B is wrong: Pub/Sub still subscribes by user id; only the Inbox changes.

</details>

**13. Why is writing `lastSeen` on every heartbeat a bad design?**

- A) It creates millions of writes per second for a low-value feature that is stale the moment it's written
- B) DynamoDB can't store timestamps
- C) Heartbeats don't carry the user id
- D) It shows users as online when they are offline

<details><summary>Answer</summary>

**A.** The great design writes only on disconnect and asks live servers for "online". D is not the issue; the problem is cost, not correctness.

</details>

**14. In the "last seen" design, why use a conditional write on the LastSeen table?**

- A) To enforce the 30-day TTL
- B) So an older disconnect time from one server can't overwrite a newer one from another
- C) To make the write exactly-once in Redis
- D) To block users from seeing each other's status

<details><summary>Answer</summary>

**B.** "Only update if the new time is later" stops out-of-date overwrites. C is wrong: the LastSeen table lives in DynamoDB, not Redis.

</details>

**15. The interviewer says: "Messages sometimes arrive out of order. Should we buffer and reorder them?" What do you say?**

- A) Yes, use Flink-style watermarks on every Chat Server
- B) Yes, route all messages through one global sequencer
- C) No, stamp messages with NTP-synced server time and let clients sort by it; users prefer speed over perfect order
- D) No, let each client sort by its own local clock

<details><summary>Answer</summary>

**C.** Server timestamps give every client the same order without delaying delivery. D is wrong because different client clocks would show different orders.

</details>

---

## 9. Design a Distributed Cache (Redis-like) <a id="quiz-distributed-cache"></a>

> Notes: [distributed-cache-detailed.md](distributed-cache/distributed-cache-detailed.md) | [distributed-cache-recap.md](distributed-cache/distributed-cache-recap.md) | [Back to index](#index)

### Flashcards

<details><summary><b>1.</b> What are the three core functional requirements of the distributed cache?</summary>

Users can `set`, `get` and `delete` key-value pairs, users can set a TTL per key, and the cache evicts data with an LRU policy when it is full.

</details>

<details><summary><b>2.</b> What scale numbers do we design for?</summary>

Up to 1 TB of data and a peak of 100k requests per second, with under 10 ms latency for `get` and `set`.

</details>

<details><summary><b>3.</b> Which non-functional concerns are explicitly out of scope?</summary>

Durability, strong consistency, complex queries and transactions. Eventual consistency is acceptable.

</details>

<details><summary><b>4.</b> What are the core entities?</summary>

Key (a unique string), Value (an opaque blob of bytes) and an optional expiration time (TTL).

</details>

<details><summary><b>5.</b> Roughly how many primary nodes do we need, and why?</summary>

About 40. With ~32-50 GB usable per 64 GB node, 1 TB needs ~32 nodes, plus headroom. With one replica each that is ~80 machines.

</details>

<details><summary><b>6.</b> Is the bottleneck memory or throughput?</summary>

Memory. A Redis node handles ~100k ops per second, so 100k requests per second over 40 nodes is only ~2.5k per node. We shard mainly to fit the data.

</details>

<details><summary><b>7.</b> What data structure is at the heart of a single cache node?</summary>

An in-memory hash table, which gives average O(1) lookups, inserts and deletes.

</details>

<details><summary><b>8.</b> How is a TTL stored when a `set` arrives?</summary>

It is turned into an absolute time, `expiresAt = now + ttl`, and saved next to the value.

</details>

<details><summary><b>9.</b> Why do we need both lazy and active expiry?</summary>

Lazy expiry on read makes sure a client never sees an expired value. Active background cleanup removes expired keys nobody reads again, which would otherwise sit in memory forever.

</details>

<details><summary><b>10.</b> How does Redis keep background expiry cheap?</summary>

It samples a small batch of keys with a TTL, deletes the expired ones, and repeats straight away if many in the sample were expired, instead of scanning every key.

</details>

<details><summary><b>11.</b> How do we get O(1) LRU eviction?</summary>

Pair the hash table with a doubly linked list ordered by use. The hash table points to list nodes, every access moves a node to the head, and eviction pops from the tail.

</details>

<details><summary><b>12.</b> Why is synchronous replication only the "good" option for availability?</summary>

Every write waits for the slowest replica, which hurts the 10 ms goal and stalls writes if a replica is slow. It buys strong consistency we said we didn't need.

</details>

<details><summary><b>13.</b> What is the downside of async replication?</summary>

The primary replies before replicas have the write, so a crash right after a write can lose it. For a cache that just means a later miss and a reload from the database.

</details>

<details><summary><b>14.</b> How does Redis Cluster detect a dead primary?</summary>

Nodes gossip about who is alive. When a majority of primaries agree one has stopped responding, one of its replicas is promoted.

</details>

<details><summary><b>15.</b> How many hash slots does Redis Cluster use, and how is a key mapped?</summary>

16,384 slots. A key maps with `CRC16(key) mod 16384`, and each primary owns a range of slots.

</details>

<details><summary><b>16.</b> What does a `MOVED` error tell the client?</summary>

The slot now lives on a different node (after a reshard or failover). The client follows the pointer and refreshes its cached slot map.

</details>

<details><summary><b>17.</b> What is a hash tag in Redis?</summary>

Only the part inside `{braces}` is hashed, so keys like `{user:123}:profile` and `{user:123}:cart` land in the same slot and can be used together in multi-key commands.

</details>

<details><summary><b>18.</b> Why do virtual nodes improve consistent hashing?</summary>

Each physical node gets many small, scattered ranges, so load evens out and a dead node's keys spread over many nodes instead of one neighbour.

</details>

<details><summary><b>19.</b> Why don't replicas help a write-hot key?</summary>

Every write still has to go to the single primary that owns the key. Replicas only add read capacity.

</details>

<details><summary><b>20.</b> What is a cache stampede and one way to stop it?</summary>

A popular key expires and many requests miss at once, all hitting the database. Let one request rebuild the value under a short lock (`SET key token NX EX 5`), or add jitter to TTLs.

</details>

### Quiz

**1. Out of the box, what does Redis do when memory is full?**

- A) Evicts the least recently used key
- B) Rejects new writes until eviction is turned on
- C) Evicts a random key
- D) Spills data to disk

<details><summary>Answer</summary>

**B.** By default Redis doesn't evict, it rejects writes once memory is full, so for a cache you must enable a policy like `allkeys-lru`. A is wrong because LRU only happens once you configure it.

</details>

**2. You add one node to a 40-node cluster that uses `hash(key) % N`. Roughly what share of keys move?**

- A) About 1/40
- B) About 25%
- C) About 50%
- D) About 97%

<details><summary>Answer</summary>

**D.** Changing N remaps almost every key, about 97% here, causing a near-total miss storm. A (1/N) is what consistent hashing gives, not modulo.

</details>

**3. The interviewer asks how you handle availability given eventual consistency is fine and latency must be under 10 ms. What is the best answer?**

- A) Async replication with automatic failover via gossip
- B) Synchronous replication to all replicas
- C) A single node per shard that restarts and rewarms on crash
- D) Writing every value to disk before replying

<details><summary>Answer</summary>

**A.** Async replication keeps writes fast and a replica is promoted when a majority agrees the primary is down. B is safe but makes every write wait for the slowest replica, which hurts latency.

</details>

**4. Why is a routing proxy only the "good" option for scaling?**

- A) It can't spread keys evenly
- B) It needs a doubly linked list on every client
- C) It adds an extra network hop and must itself be scaled and kept available
- D) It forces synchronous replication

<details><summary>Answer</summary>

**C.** Every request goes through the proxy, adding latency and another layer to run. A is wrong: a proxy can shard evenly; the problem is the hop, which client-side routing removes.

</details>

**5. A viral product key is read far more than anything else. What is the "great" fix?**

- A) Store copies like `product:123:1` to `:10`, read a random one, and add a short-TTL local client cache
- B) Add more nodes to the cluster
- C) Read from the shard's replicas only
- D) Switch to modulo hashing

<details><summary>Answer</summary>

**A.** Copies spread reads across many nodes and the local cache stops most reads leaving the app server. C helps but is capped by the replica count of that one shard; B does nothing because the key still lives on one node.

</details>

**6. A global view counter gets incremented on every request. What is the "great" solution?**

- A) Read the counter from replicas
- B) Split it into sub-keys like `views:video:42#1` to `#10`, write to a random one, and sum on read
- C) Add a client-side cache with a 1 second TTL
- D) Use synchronous replication

<details><summary>Answer</summary>

**B.** Splitting the key spreads writes over up to ten nodes, and reads add them up. A doesn't help because replicas only add read capacity and every write still hits the one primary.

</details>

**7. When does splitting a hot key into sub-keys NOT work?**

- A) For counters
- B) For sets
- C) When writes come from many app servers
- D) For a plain value where the last write should win

<details><summary>Answer</summary>

**D.** Sub-keys only work for values you can combine, like counters or sets. A and B are exactly the cases it works for.

</details>

**8. What is the main risk of batching writes on the client for a hot key?**

- A) It needs more replicas
- B) It breaks consistent hashing
- C) The cached value lags by the batch window and a crashed app server loses its buffer
- D) It makes each read ten times more expensive

<details><summary>Answer</summary>

**C.** Batching turns many `+1`s into one `+1000`, but the value lags and buffered updates can be lost. D describes the cost of splitting keys, not batching.

</details>

**9. A design only deletes expired keys when they are read. What goes wrong?**

- A) Keys nobody reads again stay in memory forever
- B) Clients may see expired values
- C) LRU stops being O(1)
- D) Writes become synchronous

<details><summary>Answer</summary>

**A.** Without background cleanup, unread expired keys leak memory. B is wrong because lazy expiry on read is exactly what stops clients seeing expired values.

</details>

**10. What is the main weakness of plain consistent hashing without virtual nodes?**

- A) Adding a node moves almost every key
- B) It needs a proxy
- C) Ranges can be lopsided and a dead node's load lands on one neighbour
- D) It can't support TTLs

<details><summary>Answer</summary>

**C.** With few points on the ring, nodes own very different range sizes and failure dumps load on a single neighbour. A describes modulo hashing; consistent hashing only moves about 1/N of keys.

</details>

**11. Why does Redis run each command on a single thread?**

- A) Multi-threading isn't possible with hash tables
- B) Commands take microseconds, and one thread means no locks or races in the hash table
- C) To make replication synchronous
- D) To save memory on LRU pointers

<details><summary>Answer</summary>

**B.** Commands are fast, network I/O is the real cost, and a single thread avoids locking. To use more cores you run more nodes per machine. A is false; it is a design choice, not a limitation.

</details>

**12. A page needs 100 keys from the cache. What helps latency the most?**

- A) Opening a new TCP connection per key
- B) Routing all requests through a proxy
- C) Increasing every key's TTL
- D) Pipelining or `MGET` over pooled connections

<details><summary>Answer</summary>

**D.** Batching pays for one round trip instead of 100, and pooling avoids connection setup. A is the opposite: each new connection adds at least one extra round trip.

</details>

**13. In a network split, the old primary on the minority side keeps taking writes. What is this called and how does Redis limit it?**

- A) Split brain; the primary stops accepting writes when it can't reach the majority for a while
- B) Cache stampede; add jitter to TTLs
- C) Hot key; copy the key across nodes
- D) Cold cache; rewarm from the database

<details><summary>Answer</summary>

**A.** Split brain means writes on the minority side are later thrown away, so Redis has a cut-off primary stop accepting writes. B is a different problem about many keys expiring at once.

</details>

**14. Why does Redis's real LRU sample keys instead of keeping a full linked list?**

- A) Linked lists can't be O(1)
- B) Sampling gives exact LRU
- C) Two extra pointers per key cost memory, and sampling is close enough for a cache
- D) Sampling is needed for async replication

<details><summary>Answer</summary>

**C.** Redis samples a handful of keys and evicts the oldest to save per-key memory, which approximates LRU well. B is wrong; it is approximate, not exact.

</details>

**15. What is expected from a senior (E5) candidate that a mid-level candidate may skip?**

- A) A clean API only
- B) Explaining why modulo hashing breaks, choosing async replication with its trade-off, and spotting hot keys unprompted
- C) Letting the interviewer drive every deep dive
- D) Building LRU by sorting on last access time

<details><summary>Answer</summary>

**B.** Seniors move fast through the single node and go deep on sharding, replication and hot keys themselves. C fits mid-level, and D is listed as a common mistake because it isn't O(1).

</details>

---

## 10. Design a Distributed Task (Job) Scheduler <a id="quiz-task-scheduler"></a>

> Notes: [task-scheduler-detailed.md](task-scheduler/task-scheduler-detailed.md) | [task-scheduler-recap.md](task-scheduler/task-scheduler-recap.md) | [Back to index](#index)

### Flashcards

<details><summary><b>1.</b> What is the difference between a Task and a Job?</summary>

A Task is a reusable piece of work, like "send an email", and says what to do. A Job is one concrete use of a task that bundles the task, the schedule and the parameters.

</details>

<details><summary><b>2.</b> What are the two core functional requirements?</summary>

Users can schedule jobs to run immediately, at a future date, or on a recurring schedule. Users can monitor the status of their jobs.

</details>

<details><summary><b>3.</b> What are the four core non-functional requirements?</summary>

High availability (over consistency), run jobs within 2 seconds of their scheduled time, scale to 10k jobs per second, and at-least-once execution.

</details>

<details><summary><b>4.</b> Roughly how many executions per day and how much history does 10k jobs per second produce?</summary>

About 864 million executions a day. At around 500 bytes per record, that is roughly 400 GB of execution history per day.

</details>

<details><summary><b>5.</b> Why split data into a Jobs table and an Executions table?</summary>

Jobs holds one definition per job, while Executions holds one row per run with its status and attempts. A single Jobs table with `next_run_time` can't keep a history of runs and can't answer "what's due now?" without a scan.

</details>

<details><summary><b>6.</b> How is the Executions table keyed?</summary>

Partition key is a time bucket (for example the start of the hour), and the sort key is `execution_time#job_id`. This makes "what's due between 10:00 and 10:05?" a fast range read inside one partition.

</details>

<details><summary><b>7.</b> Why add `#job_id` to the Executions sort key?</summary>

So two jobs scheduled for the same second don't overwrite each other.

</details>

<details><summary><b>8.</b> How does `GET /jobs` find a user's jobs efficiently?</summary>

A Global Secondary Index on Executions keyed by `user_id` and sorted by `execution_time`. Without it, the lookup would scan every time bucket.

</details>

<details><summary><b>9.</b> Where should the user ID for an API call come from?</summary>

From the session or JWT, never from a `userId` field in the body or query string. Otherwise anyone could read someone else's jobs.

</details>

<details><summary><b>10.</b> What does a CRON expression like `0 10 * * *` mean, and how is a one-off job scheduled?</summary>

`0 10 * * *` means every day at 10:00. A one-off job uses a timestamp instead, and "run now" is just the current timestamp.

</details>

<details><summary><b>11.</b> Who creates the next Execution for a recurring job?</summary>

The Worker. After running the job, it calculates the next run time from the CRON expression and writes the next Execution row.

</details>

<details><summary><b>12.</b> What are the slow and fast layers in two-layer scheduling?</summary>

The slow layer is the Watcher reading executions due in the next 5 minutes from the database every 5 minutes. The fast layer handles precise timing, either a Redis sorted set (good) or SQS delayed delivery (great).

</details>

<details><summary><b>13.</b> Why must the Watcher's window be shorter than 15 minutes when using SQS?</summary>

SQS delayed delivery maxes out at 15 minutes. Anything further out has to stay in the database until a later Watcher run.

</details>

<details><summary><b>14.</b> What data structures sit under a Redis sorted set?</summary>

A hash table to find a member fast, plus a skip list (a linked list with express lanes) that keeps items sorted and makes range reads cheap.

</details>

<details><summary><b>15.</b> What is the difference between visible and invisible failures?</summary>

Visible failures are errors the worker sees, like an exception or timeout, so it can retry. Invisible failures are crashes, dead machines or network drops where nobody tells us anything and the job just stops.

</details>

<details><summary><b>16.</b> How are visible failures retried?</summary>

The worker increments `attempt` and requeues the job with exponential backoff (1 s, 2 s, 4 s, 8 s...). After the maximum number of attempts, it marks the execution FAILED.

</details>

<details><summary><b>17.</b> What visibility timeout and heartbeat values does the design use?</summary>

A visibility timeout of about 30 seconds, extended by the worker roughly every 15 seconds while the job is still running.

</details>

<details><summary><b>18.</b> What is write sharding in this design?</summary>

Adding a small random suffix to the hourly time bucket (for example `#0` to `#15`) so one hour's jobs spread across partitions. The Watcher then queries all suffixes in parallel.

</details>

<details><summary><b>19.</b> What are the execution statuses in the lifecycle?</summary>

PENDING, QUEUED, IN_PROGRESS, then COMPLETED or FAILED, with RETRYING in between when a task fails but has attempts left.

</details>

<details><summary><b>20.</b> Why not just use cron on one machine?</summary>

One machine is a single point of failure, can't keep up with 10k jobs per second, and has no retry, history or status tracking.

</details>

### Quiz

**1. Which database fits the Jobs and Executions tables best in this design?**

- A) A relational database, because we need many joins
- B) A key-value store like DynamoDB
- C) A graph database
- D) An in-memory cache only

<details><summary>Answer</summary>

**B.** We need fast writes and simple key and range lookups, not joins, so DynamoDB fits well. A relational database is not required because the access patterns don't depend on joins.

</details>

**2. What is the main problem with the "bad" solution of polling the database every second?**

- A) It can't handle recurring jobs
- B) It breaks the GSI
- C) It needs Redis to work
- D) The database answers the same heavy range query nonstop, and any slowdown makes jobs late

<details><summary>Answer</summary>

**D.** Each query reads thousands of rows and isn't instant, so the 2-second target is missed. Adding more Watchers just adds more queries on the same partition, so it doesn't solve the problem.

</details>

**3. Why is SQS delayed delivery rated "great" compared with a Redis sorted set?**

- A) There's no polling loop of our own and no in-memory store to keep alive; SQS is managed and replicated
- B) SQS supports delays of up to 24 hours
- C) Redis can't sort by score
- D) SQS guarantees exactly-once delivery

<details><summary>Answer</summary>

**A.** SQS does the waiting for us and scales beyond 10k messages per second. Redis works but needs persistence, replicas and coordination between pollers; and SQS delays only go up to 15 minutes, not 24 hours.

</details>

**4. In the Redis sorted set solution, how do we stop two pollers from enqueueing the same job?**

- A) Use a GSI on the sorted set
- B) Run only one Redis replica
- C) Only the poller whose `ZREM` actually removes the member gets to enqueue it (or use a Lua script)
- D) Poll every 5 minutes instead of every 100 ms

<details><summary>Answer</summary>

**C.** `ZREM` acts as the claim check, so only one poller wins. Running a single replica doesn't stop multiple pollers from reading the same member.

</details>

**5. A user creates a job due in 2 minutes. The Watcher just ran and won't run again for 5 minutes. What happens in the great design?**

- A) The job waits for the next Watcher run and is late
- B) The Job Service sends it straight to SQS with the right delay
- C) The worker polls the Jobs table for it
- D) The job is rejected

<details><summary>Answer</summary>

**B.** Jobs due within the current window skip the slow layer and go straight to the queue. Waiting for the next Watcher run would break the 2-second requirement.

</details>

**6. Interviewer asks: "The Job Service enqueued a job directly, and the Watcher's next query also found it. How do you avoid sending it twice?"**

- A) Mark the execution QUEUED with a conditional write before enqueueing, and have the Watcher skip anything already queued
- B) Shorten the Watcher window to 1 second
- C) Switch from SQS to Kafka
- D) Delete the Execution row once it is enqueued

<details><summary>Answer</summary>

**A.** The conditional QUEUED write blocks most duplicates, and idempotency handles anything that slips through. Deleting the row would lose status tracking and history.

</details>

**7. Why are Lambda workers only "good" and not "great" for this system?**

- A) Lambda can't read from SQS
- B) Lambda doesn't scale with the queue
- C) Lambda can't update DynamoDB
- D) Cold starts add latency, there's a 15-minute run limit, and per-invocation cost is high at a steady 10k jobs per second

<details><summary>Answer</summary>

**D.** Those three issues make long-lived containers that autoscale on queue depth the better fit. Lambda actually scales instantly with the queue, so scaling isn't its weakness.

</details>

**8. What is the main trade-off of containers that autoscale on queue depth?**

- A) They can't run recurring jobs
- B) They only work with Kafka
- C) More infrastructure to manage and scaling up takes a minute or two, so keep spare capacity
- D) They have a 15-minute maximum run time

<details><summary>Answer</summary>

**C.** Spare capacity covers sudden spikes while new containers start. The 15-minute limit belongs to Lambda, not containers.

</details>

**9. With an hourly time bucket as the partition key at 10k jobs per second, what problem appears?**

- A) The GSI stops updating
- B) A hot partition, since every job for the same hour lands on one key
- C) SQS rejects the messages
- D) CRON expressions stop parsing

<details><summary>Answer</summary>

**B.** All writes for an hour hit one partition; write sharding with a random suffix fixes it. The GSI is unrelated to this hot-partition issue.

</details>

**10. Which approach is rated "great" for handling invisible worker failures?**

- A) SQS visibility timeout with worker heartbeats
- B) Health checks that ping each worker
- C) Job leases in the database with a cleanup process
- D) Retrying immediately in a tight loop

<details><summary>Answer</summary>

**A.** SQS already does leasing: a crashed worker stops heartbeating and the message reappears. Leases (good) work but need many "still alive" writes, a cleanup process, and suffer from clock differences.

</details>

**11. Why not just set a very long visibility timeout instead of using heartbeats?**

- A) SQS doesn't allow long timeouts
- B) Long timeouts cause duplicate runs of long jobs
- C) A crashed job would wait a long time before it's retried
- D) It would break the GSI

<details><summary>Answer</summary>

**C.** Too long delays retries after a crash; too short makes long jobs run twice. A short ~30 s timeout extended every ~15 s gets both quick recovery and no early re-delivery.

</details>

**12. Which is the "great" way to make duplicate runs safe?**

- A) Ignore duplicates because they're rare
- B) Check the Execution row and skip it if COMPLETED
- C) Promise exactly-once delivery
- D) Make tasks idempotent, pass the execution ID as an idempotency key downstream, and use a conditional status update

<details><summary>Answer</summary>

**D.** Idempotent tasks make a second run harmless. Checking status first (good) still lets two workers both read "not completed" at the same moment.

</details>

**13. Why does the design choose at-least-once over exactly-once execution?**

- A) Exactly-once is cheaper but slower
- B) Exactly-once across a network isn't possible in general, so we choose "never miss" and make "twice" safe
- C) At-least-once removes the need for retries
- D) SQS only supports at-most-once

<details><summary>Answer</summary>

**B.** Missing a job is worse than running it twice, and idempotency makes duplicates safe. At-least-once still relies on retries, so it doesn't remove them.

</details>

**14. A user wants to cancel a job whose message is already in SQS. What do you do?**

- A) Pull the message back out of SQS
- B) Delete the queue
- C) Mark the Execution CANCELLED, and the worker checks status before running and skips it
- D) Restart all workers

<details><summary>Answer</summary>

**C.** We can't pull a message back out of SQS, so the worker's status check does the work. Option A isn't possible with SQS.

</details>

**15. What separates a Staff+ (E6+) answer from a Senior (E5) answer?**

- A) Driving all deep dives and spotting issues early, like hot time-bucket partitions or the direct-enqueue/Watcher overlap
- B) Just drawing a clear API and data model
- C) Going deep on exactly two deep dives with the interviewer leading
- D) Promising exactly-once execution

<details><summary>Answer</summary>

**A.** Staff+ candidates drive the conversation and weigh trade-offs from experience. A clear API and data model is the mid-level bar, and Senior goes deep on at least two deep dives.

</details>

---

## 11. Design Dropbox <a id="quiz-dropbox"></a>

> Notes: [dropbox-detailed.md](dropbox/dropbox-detailed.md) | [dropbox-recap.md](dropbox/dropbox-recap.md) | [Back to index](#index)

### Flashcards

<details><summary><b>1.</b> What are the four core functional requirements for Dropbox?</summary>

Users can upload a file from any device, download a file from any device, share a file and see files shared with them, and have files sync automatically across devices.

</details>

<details><summary><b>2.</b> Why does Dropbox pick availability over consistency?</summary>

A stale read does no real harm here. If a colleague sees a new file a few seconds late, nothing breaks, so we keep the system available instead.

</details>

<details><summary><b>3.</b> How long does a 50 GB upload take over a 100 Mbps connection, and why does it matter?</summary>

About 4,000 seconds, a bit over an hour. No single HTTP request should live that long, which is why we need chunking.

</details>

<details><summary><b>4.</b> What request body size limit does Amazon API Gateway have?</summary>

10 MB, and it can't be raised. So big files physically cannot go through our API layer.

</details>

<details><summary><b>5.</b> What is the difference between the control plane and the data plane in this design?</summary>

The control plane is the small part: metadata, permissions and signed URLs, handled by the File Service. The data plane is the file bytes, which move directly between the client and S3 or the CDN.

</details>

<details><summary><b>6.</b> What are the three core entities?</summary>

File (the raw bytes), FileMetadata (name, size, MIME type, uploader, etc.) and User.

</details>

<details><summary><b>7.</b> Where should the server get the userId from?</summary>

From the session token or JWT. Never from the request body or a custom header, because those can be faked.

</details>

<details><summary><b>8.</b> What is a presigned URL?</summary>

A link with a signature that gives permission to read or write one specific object for a short time. The File Service creates it locally with its credentials, without calling S3.

</details>

<details><summary><b>9.</b> In the great upload flow, how does the file status move from "uploading" to "uploaded"?</summary>

The File Service saves metadata as uploading when it hands out the presigned URL. When the object lands in S3, an S3 Event Notification tells the backend, which flips the status to uploaded.

</details>

<details><summary><b>10.</b> What is the main downside of the "good" download solution (presigned S3 URL), and what fixes it?</summary>

The bucket lives in one region, so far-away users get slow downloads. Putting a CDN like CloudFront in front of S3 serves files from the nearest edge.

</details>

<details><summary><b>11.</b> How do you keep CDN costs under control?</summary>

Set Cache-Control headers to decide how long files stay cached, and invalidate the cache when a file is updated or deleted. That way you pay to cache popular files, not ones nobody opens.

</details>

<details><summary><b>12.</b> What does the SharedFiles table look like in DynamoDB?</summary>

One row per (user, file) pair, with userId as the partition key and fileId as the sort key. "Files shared with me" becomes a simple query on userId.

</details>

<details><summary><b>13.</b> What chunk size does the design use, and where must chunking happen?</summary>

About 5 to 10 MB per chunk, and chunking must happen on the client. Chunking on the server doesn't help because the whole file was already uploaded in one go.

</details>

<details><summary><b>14.</b> What is an ETag in S3 multipart upload?</summary>

A hash S3 returns as a receipt for each uploaded part. The client sends it to the backend, and the backend uses it to verify the part and later to complete the upload.

</details>

<details><summary><b>15.</b> What is the difference between a fingerprint and a fileId?</summary>

A fingerprint is a hash of the content (e.g. SHA-256) and identifies the bytes. A fileId is a UUID that identifies the metadata record, so two users uploading the same file share a fingerprint but have different fileIds.

</details>

<details><summary><b>16.</b> Do downloads also need chunking?</summary>

Not really. After CompleteMultipartUpload, S3 holds one normal object, so one signed URL works. For huge files, HTTP Range requests allow parallel or resumed downloads.

</details>

<details><summary><b>17.</b> Why does fixed-size chunking break delta sync, and what is the fix?</summary>

Inserting one byte near the start shifts every later boundary, so almost every chunk gets a new fingerprint. Content-defined chunking with a rolling hash (like Rabin) cuts based on content, so a small edit only changes nearby chunks.

</details>

<details><summary><b>18.</b> Why must you compress before you encrypt?</summary>

Encrypted data looks random, and random data does not compress. So compression has to come first.

</details>

<details><summary><b>19.</b> Why are signed URLs not fully private, and how long should download URLs live?</summary>

A signed URL is a bearer token: anyone holding it can use it while it's valid. Keep it short, around 5 minutes, and bind it to an IP or an auth cookie for stricter cases.

</details>

<details><summary><b>20.</b> What do you do about multipart uploads that never finish?</summary>

An S3 lifecycle rule aborts incomplete multipart uploads after a few days, and a cleanup job deletes metadata rows stuck in "uploading" past the same deadline.

</details>

### Quiz

**1. Which of these is listed as out of scope for the Dropbox design?**

- A) Sharing files with other users
- B) Previewing files without downloading them
- C) Syncing files across devices
- D) Supporting files up to 50 GB

<details><summary>Answer</summary>

**B.** Editing and previewing files are below the line. Supporting 50 GB files (D) is a core non-functional requirement and actually drives the biggest deep dive.

</details>

**2. What is the "great" solution for storing uploaded file bytes?**

- A) Write files to the File Service's local disk
- B) Have the File Service receive the file and forward it to S3
- C) Store the file bytes inside the metadata database
- D) Have the client upload directly to S3 using a presigned URL

<details><summary>Answer</summary>

**D.** The client sends bytes straight to S3, so our servers stay out of the byte path. Forwarding through the File Service (B) is only "good" because each file travels twice and the two writes can get out of sync.

</details>

**3. Why is storing files on the File Service's local disk the "bad" upload option?**

- A) Storage doesn't scale easily, you must track which server holds which file, and a dead server loses its files
- B) Local disks cannot store files larger than 10 MB
- C) It makes generating presigned URLs impossible
- D) It forces us to choose consistency over availability

<details><summary>Answer</summary>

**A.** You keep buying disks, have to map files to servers, and lose files when a server dies. The 10 MB limit (B) belongs to API Gateway, not local disks.

</details>

**4. An interviewer says: "Finding files shared with me is slow." Your design has a `sharelist` array on each file. What is the best fix?**

- A) Add more replicas of the metadata database
- B) Cache each file's sharelist in Redis
- C) Create a SharedFiles table with userId as partition key and fileId as sort key
- D) Scan all files in parallel across many workers

<details><summary>Answer</summary>

**C.** A normalized SharedFiles table makes "shared with me" a simple query by userId with one copy of the truth. Caching the per-file list (B) still needs a scan; the "good" option is a reverse user-to-files mapping, which then has to be kept in sync.

</details>

**5. Why does the design use both a WebSocket and polling for remote-to-local sync?**

- A) WebSockets can only carry metadata, so polling is needed for file bytes
- B) Push makes sync feel instant, while polling catches changes missed when connections drop
- C) Polling is faster than WebSockets for small files
- D) Each file needs its own WebSocket, so polling reduces connection count

<details><summary>Answer</summary>

**B.** "Push for speed, poll for safety." Option D is wrong because each device keeps just one WebSocket, not one per file.

</details>

**6. Which of these is NOT a reason a single 50 GB POST fails?**

- A) S3 cannot store objects larger than 10 MB
- B) Servers and clients time out before an hour-long request finishes
- C) A single network drop forces the whole upload to restart
- D) The user gets no progress feedback

<details><summary>Answer</summary>

**A.** The 10 MB cap is on Amazon API Gateway request bodies, not on S3 objects. B, C and D are all real reasons listed in the deep dive.

</details>

**7. Why is it a mistake to chunk large files on the server?**

- A) Servers can't compute SHA-256 hashes
- B) S3 rejects chunks created by servers
- C) Server chunks are always too big for S3 multipart upload
- D) By the time the server has the file, it was already uploaded in one go, so chunking doesn't help

<details><summary>Answer</summary>

**D.** The whole point of chunking is to avoid one huge upload request, so it must happen on the client. A, B and C are made up and not real limitations.

</details>

**8. How should the backend keep the `chunks` status list accurate?**

- A) Trust the client's PATCH, since a bad client only breaks its own file
- B) Wait for S3 Event Notifications for each individual part
- C) Accept the client's PATCH with ETags for progress, then verify with S3 ListParts before marking chunks uploaded
- D) Re-download every chunk from S3 and hash it on the server

<details><summary>Answer</summary>

**C.** "Trust but verify" gives instant progress and correct data. B doesn't work because S3 doesn't send notifications for individual parts, only for the finished object.

</details>

**9. When resuming an upload, how does the client know it has tried this file before?**

- A) It looks up the file by its name
- B) It looks up the file by its content fingerprint for that user
- C) It looks up the file by the fileId UUID it generates fresh each time
- D) It asks S3 to list all objects in the bucket

<details><summary>Answer</summary>

**B.** The fingerprint is a hash of the bytes, so the same content gives the same ID. Names (A) are a common mistake because many files share names.

</details>

**10. Which S3 call stitches uploaded parts into one object at the end of a multipart upload?**

- A) CompleteMultipartUpload
- B) CreateMultipartUpload
- C) ListParts
- D) PutObject

<details><summary>Answer</summary>

**A.** The backend calls CompleteMultipartUpload with part numbers and ETags, then marks the file uploaded. CreateMultipartUpload (B) starts the upload and returns the uploadId.

</details>

**11. A user inserts one byte at the start of a large file. With fixed 5 MB chunks, what happens on sync?**

- A) Only the first chunk is re-uploaded
- B) Nothing is re-uploaded because the fingerprint of the whole file is unchanged
- C) Almost every chunk gets a new fingerprint and is re-uploaded
- D) The upload fails because chunk sizes no longer match

<details><summary>Answer</summary>

**C.** Every boundary after the insert shifts, so most chunks change. Option A is what content-defined chunking achieves, not fixed-size chunking.

</details>

**12. A user uploads a large folder of PNG and MP4 files. What should the client do about compression?**

- A) Always compress with Gzip because every browser supports it
- B) Compress on the server after upload to save client CPU
- C) Encrypt first, then compress with Zstandard
- D) Skip compression, since images and videos are already compressed

<details><summary>Answer</summary>

**D.** Already-compressed media barely shrinks, so compressing just wastes CPU; the client decides per file. Option C is wrong because you must compress before encrypting.

</details>

**13. An interviewer asks: "An allowed user posts the download link publicly. What limits the damage?"**

- A) The SharedFiles table blocks anyone not on it from using the URL
- B) Short-lived signed URLs (about 5 minutes), optionally tied to an IP or auth cookie
- C) S3 server-side encryption makes the bytes unreadable to outsiders
- D) HTTPS prevents others from opening the link

<details><summary>Answer</summary>

**B.** Signed URLs are bearer tokens, so short expiry plus IP or cookie binding limits sharing. SharedFiles (A) is only checked before the URL is issued, not when the URL is used.

</details>

**14. Why is `since=timestamp` risky for the changes endpoint, and what is safer?**

- A) Server clocks drift, so events can be skipped or repeated; a per-user increasing cursor is safer
- B) Timestamps are too large to send in a query string; use the fileId instead
- C) Timestamps leak user location; use a random token instead
- D) Timestamps force strong consistency; use polling only instead

<details><summary>Answer</summary>

**A.** A sequence-number cursor from the metadata store or change log doesn't depend on clocks. B, C and D aren't the problem described.

</details>

**15. At senior level (E5), what does the interviewer mainly expect?**

- A) Mostly breadth, reaching presigned URLs only with heavy hints
- B) Deep knowledge of Magic Pocket and the Nucleus sync engine
- C) A quick high-level design, then a proactive deep dive on large file uploads with clear trade-offs
- D) Going deep on every topic and steering the interview as a peer

<details><summary>Answer</summary>

**C.** Seniors move fast through the basics and go deep on multipart, resume and verification. A describes mid-level and D describes staff+; Magic Pocket (B) is just trivia.

</details>

---

## 12. Design a Distributed Logging System <a id="quiz-logger-system"></a>

> Notes: [logger-system-detailed.md](logger-system/logger-system-detailed.md) | [logger-system-recap.md](logger-system/logger-system-recap.md) | [Back to index](#index)

### Flashcards

<details><summary><b>1.</b> What are the four core functional requirements of the logging system?</summary>

Accept logs from many sources (agents, API calls, file uploads), support both real-time streaming and batch ingestion, validate/parse/normalise logs into one structure, and let users search logs in near real time with text, regex, filters and a time range.

</details>

<details><summary><b>2.</b> What write throughput should the system handle?</summary>

100K to 1M logs per second at peak (10K to 100K on average) from thousands of sources, adding up to petabytes a year.

</details>

<details><summary><b>3.</b> What are the two latency targets?</summary>

A log should be searchable within about 5 seconds of being sent, and searching recent logs (last 14 days) should take under 200 ms.

</details>

<details><summary><b>4.</b> Why is eventual consistency acceptable for logs?</summary>

Logs aren't payments. Nobody is hurt if a log appears in search a second after it lands in the database, and ingestion availability matters more than every copy agreeing instantly.

</details>

<details><summary><b>5.</b> Why does ingestion return 202 Accepted instead of 200?</summary>

202 means "we've safely got it, processing comes later". The sender doesn't wait for indexing; we reply once Kafka has durably stored the log.

</details>

<details><summary><b>6.</b> Where does the server get the clientId from, and why?</summary>

From the token in the `Authorization` header, never from the request body. Trusting the body would let one client write or read as another.

</details>

<details><summary><b>7.</b> Why is ingestion split into an Agent Based Svc and a File Ingestion Svc?</summary>

Agents send small, frequent batches all day, while file uploads are big and rare. Splitting them means a huge nightly upload can't slow the real-time path, and each side scales on its own.

</details>

<details><summary><b>8.</b> What Kafka settings make "we've got it" true?</summary>

Replication factor 3, `acks=all` and `min.insync.replicas=2`, so a write only counts once at least two brokers have it.

</details>

<details><summary><b>9.</b> How is the `raw_logs` topic partitioned, and what risk does that bring?</summary>

By `client_id` into about 100 partitions. One very large client can overload a single partition, which a random key suffix for the biggest clients can spread out.

</details>

<details><summary><b>10.</b> What four steps does Flink run on each log?</summary>

Validate (bad logs to a DLQ), parse and normalise, enrich (geo from IP, service tags), and de-duplicate.

</details>

<details><summary><b>11.</b> How does Flink build the de-duplication key?</summary>

A hash of the timestamp rounded to the minute, the service name, and the first 100 characters of the message, kept in a 5-minute tumbling window stored in RocksDB.

</details>

<details><summary><b>12.</b> What is a watermark in Flink?</summary>

Flink's running guess of "I've probably seen everything up to time T". With a 5-minute watermark delay, late logs still land in the right window; logs over 10 minutes late go to the DLQ.

</details>

<details><summary><b>13.</b> How often does Flink checkpoint, and where?</summary>

Every 60 seconds, saving its state and Kafka positions to S3, so it can restart after a crash without losing or double-counting state.

</details>

<details><summary><b>14.</b> What is the primary key of `logs_by_service` in Cassandra?</summary>

`PRIMARY KEY ((service_name, log_date), timestamp, log_id)`, clustered by `timestamp DESC`, with a 14-day default TTL.

</details>

<details><summary><b>15.</b> What are the three storage tiers and their ages?</summary>

Hot 0–14 days (Cassandra + Elasticsearch, SSD), warm 14–45 days (Cassandra only, HDD), cold over 45 days (S3 Parquet / Glacier).

</details>

<details><summary><b>16.</b> How much does tiering save on 1 TB a day?</summary>

From about $3,000 a month (all hot) to about $300 a month, roughly 90% cheaper.

</details>

<details><summary><b>17.</b> What does ILM do for Elasticsearch?</summary>

Index Lifecycle Management rolls over to a new daily index, moves indexes to cheaper nodes after about 7 days and deletes them after 14. The source calls it non-negotiable in production.

</details>

<details><summary><b>18.</b> How does the agent batch logs?</summary>

It sends 100 logs or every 10 seconds, whichever comes first, cutting API calls by about 100 times.

</details>

<details><summary><b>19.</b> What rate limit does the gateway apply per client?</summary>

A token bucket of 10K logs per minute per client, so one noisy client can't starve the others.

</details>

<details><summary><b>20.</b> What is the end-to-end latency from agent to searchable?</summary>

About 850 ms at p95, well inside the 5-second target.

</details>

### Quiz

**1. Which delivery guarantee does the final design provide end to end?**

- A) Exactly-once
- B) At-least-once
- C) At-most-once
- D) Best effort

<details><summary>Answer</summary>

**B.** Agents retry and sinks can see writes twice, so a log may be processed twice but never lost; de-duplication cleans up most repeats. Exactly-once only holds inside Flink's own state, not end to end.

</details>

**2. In the spike deep dive, why is "batch in the ingestion service's memory" only a good solution, not great?**

- A) It makes the sender wait for every database write
- B) It cannot batch more than 100 logs
- C) It requires Elasticsearch to be online
- D) A crash loses logs already acknowledged, and it feeds only one destination

<details><summary>Answer</summary>

**D.** In-memory buffers vanish on a crash even after we told the sender we had the log, and they can't fan out to DB, search and alerts. Making the sender wait is the bad solution's problem, not this one.

</details>

**3. An interviewer asks: "Why not just use plain Kafka consumers for processing?" What is the best answer?**

- A) De-dup and windowed counts need state, time windows, late-data handling and safe checkpoints, which Flink provides
- B) Kafka consumers can't read from partitioned topics
- C) Kafka consumers are always slower than Flink for stateless work
- D) Plain consumers can't write to Cassandra

<details><summary>Answer</summary>

**A.** Plain consumers are fine for one-log-at-a-time work, but you'd have to build state, windows and crash safety yourself. They are not inherently slower for stateless work, so C misses the real reason.

</details>

**4. Why does Flink use a 5-minute de-dup window instead of 1 hour?**

- A) Kafka only retains data for 5 minutes
- B) Cassandra TTL is set to 5 minutes
- C) 5 minutes catches about 99% of retry duplicates while keeping state under 1 GB per task; 1 hour would make state 12x bigger and checkpoints slower
- D) Elasticsearch rejects duplicates older than 5 minutes

<details><summary>Answer</summary>

**C.** It's a state-size versus coverage trade-off. The other options invent constraints that don't exist; Cassandra TTL is 14 days, not 5 minutes.

</details>

**5. What happens to a malformed log in Flink?**

- A) It is sent to a dead letter queue topic for later inspection
- B) The whole pipeline pauses until it's fixed
- C) It is written to Cassandra with a null message
- D) Flink retries it forever

<details><summary>Answer</summary>

**A.** The DLQ keeps one bad log from blocking the pipeline. Pausing the pipeline (B) is exactly what the DLQ avoids.

</details>

**6. Why is the Cassandra partition key `(service_name, log_date)` rather than just `service_name`?**

- A) Cassandra doesn't allow text partition keys
- B) It caps each partition at one day of one service and spreads load across nodes
- C) It enables full-text search on messages
- D) It removes the need for a TTL

<details><summary>Answer</summary>

**B.** Partitioning by service alone lets a busy service's partition grow forever on a few nodes. It does nothing for full-text search, which still needs Elasticsearch.

</details>

**7. A user searches logs from 30 days ago. Where does the Search Svc look, and how fast is it?**

- A) Elasticsearch, under 200 ms
- B) S3 via Athena, 10–30 s
- C) Redis cache only, under 10 ms
- D) Cassandra, about 1–2 s

<details><summary>Answer</summary>

**D.** 14 to 45 days is the warm tier in Cassandra. Elasticsearch only holds the last 14 days, so A is wrong.

</details>

**8. In the Elasticsearch bool query, where do exact filters and the time range go?**

- A) In `must`, so they are scored
- B) In `should`, so they are optional
- C) In `filter`, which skips scoring and can be cached
- D) In `highlight`

<details><summary>Answer</summary>

**C.** Text goes in `must` (scored); exact filters and ranges go in `filter` for speed and caching. Putting filters in `must` wastes effort on scoring.

</details>

**9. Which is the "great" live tail design?**

- A) A WebSocket fed by a dedicated Kafka consumer per connection, with filters, a 100-message buffer, heartbeats and reconnect with `since`
- B) The browser polls `POST /logs/search` every second
- C) SSE push from the Search Svc, which polls Elasticsearch
- D) Email digests of new logs every minute

<details><summary>Answer</summary>

**A.** Reading from Kafka gives under 1 s lag without loading Elasticsearch. C is the good option: nicer for the browser, but it still polls the index and waits for indexing.

</details>

**10. The payment service throws 1,000 errors in one minute. What should the on-call engineer receive?**

- A) 1,000 pages, one per error
- B) Nothing until the daily digest
- C) One aggregated alert like "Payment ERROR spike: 1,000 in 5 min", then a 10-minute cooldown
- D) A page only after Elasticsearch re-indexes

<details><summary>Answer</summary>

**C.** Aggregating counts in a window with cooldown and grouping prevents alert fatigue. A is the bad solution that trains people to ignore alerts.

</details>

**11. Elasticsearch goes down. What is the best behaviour?**

- A) Stop accepting logs until it returns
- B) Fall back to Cassandra, queue failed index writes in `es_retry`, and show a "Limited search mode" banner
- C) Search S3 for all queries
- D) Return empty results silently

<details><summary>Answer</summary>

**B.** Search degrades rather than stops, and ingestion keeps going because Kafka decouples it. Stopping ingestion (A) breaks the 99.9% availability goal.

</details>

**12. Which sampling setup does the source's agent use?**

- A) 10% of every level, including ERROR
- B) 100% of DEBUG and 10% of ERROR
- C) No sampling, only batching
- D) 10% of DEBUG and 100% of ERROR and FATAL, cutting volume about 60%

<details><summary>Answer</summary>

**D.** Low-value logs are sampled, but ERROR and above must never be dropped. A would throw away the logs engineers need most.

</details>

**13. Why is writing logs straight into Elasticsearch on ingestion a mistake?**

- A) Ingestion becomes only as fast and available as Elasticsearch, so slowdowns or merges cause timeouts and dropped logs
- B) Elasticsearch can't store JSON
- C) Elasticsearch doesn't support time ranges
- D) It forces the use of PostgreSQL

<details><summary>Answer</summary>

**A.** Coupling the sender to indexing means a busy store drops logs exactly during incidents. Elasticsearch handles JSON and time ranges fine, so B and C are false.

</details>

**14. At senior (E5) level, what is the interviewer mainly looking for?**

- A) Only a clear API and data model, with the interviewer driving all deep dives
- B) Real-world trivia about ELK and Splunk
- C) A quick high-level design, then depth on at least two areas like Kafka durability, Flink, Cassandra keys, ILM or tiering, with clear trade-offs
- D) Raising every problem across three or more areas before being asked

<details><summary>Answer</summary>

**C.** That matches the senior bar. D describes Staff+, and A describes mid-level.

</details>

**15. A 10-second agent batch window conflicts with which requirement, and what's the fix?**

- A) Durability; remove the disk buffer
- B) The 5-second freshness target; cap the window at 1–2 seconds for quiet services
- C) The 200 ms search target; send each log alone
- D) Cost; increase the window to 60 seconds

<details><summary>Answer</summary>

**B.** Busy services hit 100 logs quickly, but quiet ones could wait 10 s, breaking freshness. Sending each log alone (C) is the bad solution with huge request overhead.

</details>

---

## 13. Design BookMyShow (Movie Ticket Booking) <a id="quiz-bookmyshow"></a>

> Notes: [bookmyshow-detailed.md](bookmyshow/bookmyshow-detailed.md) | [bookmyshow-recap.md](bookmyshow/bookmyshow-recap.md) | [Back to index](#index)

### Flashcards

<details><summary><b>1.</b> What are the three core functional requirements?</summary>

Users should be able to view shows (with a seat map), search for shows, and book tickets to shows.

</details>

<details><summary><b>2.</b> What are the "two personalities" of this system?</summary>

Browsing and searching must be highly available and can show slightly old data. Booking must be consistent, so a seat is never sold twice.

</details>

<details><summary><b>3.</b> What is the search latency target and the read-to-write ratio?</summary>

Search should answer in under 500 ms. Reads outnumber writes about 100 to 1.

</details>

<details><summary><b>4.</b> Why is storage not the bottleneck?</summary>

Even 50,000 shows a day with 200 to 400 seats each is only about 10 to 20 million ticket rows a day. The real problem is the spike when millions fight over the same few hundred seats.

</details>

<details><summary><b>5.</b> What is a Ticket in this design?</summary>

One seat for one show, with show ID, seat, price and status. When a show is created, one ticket is created for every seat on that screen's seat map.

</details>

<details><summary><b>6.</b> Why keep Booking separate from Ticket?</summary>

People usually buy several seats together. A Booking gives one order with one total and one payment status.

</details>

<details><summary><b>7.</b> Why is `(show_id, seat_label)` unique on the tickets table?</summary>

So the same seat can never exist twice for the same show.

</details>

<details><summary><b>8.</b> How does the booking API change once seat holds are added?</summary>

The single `POST /bookings` is split into two calls: one to reserve seats (`POST /bookings`) and one to confirm and pay (`POST /bookings/:id/pay`).

</details>

<details><summary><b>9.</b> Where should the user ID and ticket prices come from?</summary>

The user comes from the session or JWT, and prices are looked up on the server. Never trust them from the request body.

</details>

<details><summary><b>10.</b> Why is it fine for several services to share one PostgreSQL database here?</summary>

The data is tightly linked (bookings need tickets, tickets need shows), and booking needs ACID transactions across those tables. Splitting the database would add work for no real benefit.

</details>

<details><summary><b>11.</b> Why is a long-running `SELECT ... FOR UPDATE` lock the bad solution for seat holds?</summary>

Database locks are meant for milliseconds, not minutes. Holding them while a user types card details eats connections, adds contention and deadlocks, and it is unclear when the lock goes away if the app crashes.

</details>

<details><summary><b>12.</b> What is the weakness of the status-plus-cron-job solution?</summary>

Expired holds linger until the next cron run, which loses sales for hot shows. If the job fails or lags, seats look taken for a long time.

</details>

<details><summary><b>13.</b> In the "implicit status" great solution, when is a seat free?</summary>

When it is available, or when it is reserved but its hold has already expired. A short transaction checks both conditions, so no job is needed to flip it back.

</details>

<details><summary><b>14.</b> Why add Redis for seat holds if PostgreSQL is already consistent?</summary>

We want a temporary hold that disappears on its own. Redis has a built-in TTL on keys and is fast in memory, while PostgreSQL has no row-level TTL.

</details>

<details><summary><b>15.</b> What Redis command takes a seat hold, and why does it work?</summary>

`SET lock:ticket:<id> <userId> NX EX 600`. NX makes it atomic so only one client wins, and EX 600 makes it expire after 10 minutes.

</details>

<details><summary><b>16.</b> Why must the Stripe webhook handler be idempotent?</summary>

Stripe can retry webhooks. Using the booking ID as the idempotency key and checking the booking status first means a retry changes nothing and never confirms twice.

</details>

<details><summary><b>17.</b> How does the client keep raw card numbers away from our servers?</summary>

It uses Stripe.js to turn the card into a token and sends only that token. This is the standard way to stay PCI compliant.

</details>

<details><summary><b>18.</b> What makes Elasticsearch fast for keyword search?</summary>

An inverted index, which maps each word to the documents that contain it, so a search is a lookup instead of a scan. It also supports fuzzy search for typos.

</details>

<details><summary><b>19.</b> How is Elasticsearch kept in sync with PostgreSQL?</summary>

Change data capture (CDC) streams inserts, updates and deletes from the database's change log into the search index in near real time.

</details>

<details><summary><b>20.</b> What is a good shard key for shows, tickets and bookings?</summary>

City or theatre. Their data is tightly linked, so a booking stays on one shard and its transaction stays local.

</details>

### Quiz

**1. Which non-functional requirement best describes the consistency choice in this design?**

- A) Strong consistency everywhere, including search
- B) High availability for viewing and searching, but consistency for booking
- C) Eventual consistency everywhere, including booking
- D) High availability for booking, but consistency for search

<details><summary>Answer</summary>

**B.** Browsing can tolerate slightly stale data but must stay up, while booking must never double sell a seat. Option A wastes availability on search, where stale data is fine.

</details>

**2. Which of these is explicitly "below the line" (out of scope) for functional requirements?**

- A) Searching for shows
- B) Viewing a seat map
- C) Dynamic pricing for popular shows
- D) Booking tickets

<details><summary>Answer</summary>

**C.** Dynamic pricing, admin flows and viewing past bookings are parked below the line. The other three options are the core requirements.

</details>

**3. Where do temporary seat holds live in the final design?**

- A) In Redis, as keys with a TTL
- B) In the tickets table, as a RESERVED status
- C) In the bookings table, as an IN_PROGRESS status
- D) In the CDN

<details><summary>Answer</summary>

**A.** The ticket table only keeps available and booked; holds live in Redis so they expire on their own. Option B is the "implicit status" alternative, not the chosen design.

</details>

**4. The interviewer asks: "If the Redis lock decides who holds a seat, why also make the final database write conditional?" What is the best answer?**

- A) The conditional write makes Redis faster
- B) It is only needed for analytics
- C) It lets us skip the Stripe webhook
- D) The lock decides who gets to pay, but the database decides who gets the seat, so a lost or expired hold can never cause a double booking

<details><summary>Answer</summary>

**D.** If Redis loses locks or a hold expires mid-payment, the `WHERE status = 'AVAILABLE'` write still lets only one buyer win. Trusting the Redis lock alone is listed as a common mistake.

</details>

**5. Why is a plain Redis set of locked seats a trap for drawing the seat map?**

- A) Redis sets cannot store ticket IDs
- B) Set members do not expire with the lock keys, so abandoned checkouts leave ghost seats that look taken forever
- C) Sets are slower than PostgreSQL
- D) Sets cannot be read by the Show Service

<details><summary>Answer</summary>

**B.** The fix is a sorted set scored by expiry time, counting only entries with a future score. Option C is wrong; speed is not the issue, stale membership is.

</details>

**6. A user's 10-minute hold expires at minute 10, but their payment finishes at minute 11 after another user grabbed the seat. What happens?**

- A) The final conditional database write fails for one of them, and that payment is automatically refunded through Stripe
- B) Both users get the seat
- C) The system blocks the second user until the first payment finishes
- D) The cron job resolves the conflict on its next run

<details><summary>Answer</summary>

**A.** Only one conditional write succeeds and the loser is refunded; a generous TTL or extending the hold at payment start makes this rare. Option B is exactly the double booking the design forbids.

</details>

**7. Which deep-dive solution for seat holds is the minimum a mid-level (E4) candidate should reach?**

- A) A long-running database lock
- B) A Redis distributed lock with a Lua script
- C) A status field with an expiry time, cleaned up by a cron job
- D) A virtual waiting queue

<details><summary>Answer</summary>

**C.** Mid-level should solve double booking with at least the "good" status-plus-cron solution. Option B is what a senior candidate is expected to reach.

</details>

**8. Why can't the database simply hold seats with a TTL like Redis does?**

- A) PostgreSQL does not support transactions
- B) PostgreSQL cannot store timestamps
- C) PostgreSQL is too slow for any reads
- D) PostgreSQL has no row-level TTL, so we would be back to cron jobs to clean up holds

<details><summary>Answer</summary>

**D.** Redis deletes expired keys by itself, which is exactly the "hold that disappears" behaviour we want. Option A is false; ACID transactions are why PostgreSQL was chosen.

</details>

**9. A user books four seats at once. How should the locks be taken?**

- A) Sort the ticket IDs, lock one at a time, and release the ones already taken if any fails; or use a Lua script if all seats are on one Redis node
- B) Lock only the first seat and assume the rest are free
- C) Hold a database transaction open across all four seats during payment
- D) Lock them in random order for fairness

<details><summary>Answer</summary>

**A.** Sorting gives a consistent lock order between overlapping users, and a `{showId}` hash tag lets a Lua script take them all atomically. Option C is the bad long-running lock approach.

</details>

**10. For a blockbuster where millions open the booking page at once, why is a virtual waiting queue better than pushing seat updates with SSE?**

- A) SSE cannot send messages from server to client
- B) The waiting queue removes the need for Redis locks
- C) SSE alone lets users watch seats vanish instantly and does not reduce load, while a queue admits users at a pace the system and seats can handle
- D) The queue makes the seat map load faster for everyone at the same time

<details><summary>Answer</summary>

**C.** The queue controls the stampede before users see the seat map. Option A is wrong; SSE is one-way server-to-client, which is why it is also used to push queue position.

</details>

**11. How do we stop users from skipping the waiting queue by calling the booking API directly?**

- A) Hide the booking URL in the client
- B) Mark admitted users in Redis (for example `admitted:{showId}` with a TTL) and have the Booking Service check it before any reservation
- C) Rate limit by IP address only
- D) Cache the booking API in the CDN

<details><summary>Answer</summary>

**B.** The server-side admitted check enforces the queue. Option A is security by obscurity and anyone can still call the API.

</details>

**12. Why is `WHERE name LIKE '%Avengers%'` a problem for search?**

- A) It returns too few results
- B) It only works in MySQL
- C) It breaks the CDN cache
- D) The leading wildcard forces a full table scan, which gets slower as the catalogue grows

<details><summary>Answer</summary>

**D.** Normal indexes cannot help a leading-wildcard match. Option A is wrong; the issue is speed, not result count.

</details>

**13. What is the main advantage of Elasticsearch over PostgreSQL full-text (GIN) indexes in this design?**

- A) A search engine built for full-text and high traffic, with an inverted index and fuzzy search for typos like "Avengrs"
- B) It removes the need for any data sync pipeline
- C) It replaces PostgreSQL as the booking database
- D) It is cheaper to run than any database index

<details><summary>Answer</summary>

**A.** Fuzzy matching and high-traffic full-text search are hard in plain SQL. Option B is wrong; Elasticsearch needs a reliable CDC pipeline, which is one of its costs.

</details>

**14. The interviewer asks: "Can we put seat availability behind the CDN too?" What do you say?**

- A) Yes, with a 24-hour TTL
- B) Yes, because seat data is not personalised
- C) No. Cache non-personalised "which shows exist" search results in the CDN, but availability must come from the Show Service, Redis holds and the database
- D) No, because CDNs cannot cache any API responses

<details><summary>Answer</summary>

**C.** Availability changes by the second, so CDN caching would show wrong seats. Option D is wrong; the CDN is used for search responses.

</details>

**15. A payment succeeded at Stripe, but our webhook never arrived. What is the right move?**

- A) Mark the booking confirmed immediately without checking
- B) Keep the booking in-progress and run a reconciliation job that asks Stripe for old PaymentIntent statuses, then confirm or refund
- C) Delete the booking and keep the money
- D) Wait for the Redis lock TTL and do nothing else

<details><summary>Answer</summary>

**B.** Reconciliation ensures money is never taken without a booking. Option D silently loses the seat while the user has already paid.

</details>

---

## 14. Design a Multi-Tenant SaaS Platform <a id="quiz-multi-tenant-saas"></a>

> Notes: [multi-tenant-saas-detailed.md](multi-tenant-saas/multi-tenant-saas-detailed.md) | [multi-tenant-saas-recap.md](multi-tenant-saas/multi-tenant-saas-recap.md) | [Back to index](#index)

### Flashcards

<details><summary><b>1.</b> What is a tenant in a multi-tenant SaaS platform?</summary>

A tenant is one customer company using the shared product. It has its own users, data and settings, and it should feel like it has the product to itself.

</details>

<details><summary><b>2.</b> Which non-functional requirement is never traded away?</summary>

Tenant isolation. We accept slightly stale config or usage numbers, but one customer must never see another customer's data, because a single leak can end a SaaS business.

</details>

<details><summary><b>3.</b> Why does a database per tenant not fit the numbers?</summary>

100k databases at about $25 a month each is around $2.5M a month, and most would sit idle. It also causes connection pool exhaustion and 100k-times migrations.

</details>

<details><summary><b>4.</b> What does the tenant catalog store, and who reads it?</summary>

For each tenant it stores plan, status, and where its data lives (deployment, cell, shard, region, schema version). Almost every component reads it, especially the gateway for routing.

</details>

<details><summary><b>5.</b> Where must the tenant id come from on every request?</summary>

Only from the signed JWT issued by the identity provider. A tenant id in the URL or body must never be trusted, and if present it must be checked against the token.

</details>

<details><summary><b>6.</b> Why is the plan kept out of the JWT?</summary>

So an upgrade takes effect in seconds instead of when the token expires. The token says who you are; the catalog says what you're allowed.

</details>

<details><summary><b>7.</b> Why does every business table's primary key start with tenant_id?</summary>

One tenant's queries stay on one index range, a tenant always lives on one shard, and it becomes easy to shard, move, export, restore or delete a single tenant.

</details>

<details><summary><b>8.</b> What are the silo, pool and bridge models?</summary>

Silo gives each tenant its own resources. Pool shares resources and separates data by a tenant_id column. Bridge mixes them, sharing some layers or tenants while siloing others.

</details>

<details><summary><b>9.</b> What is the "great" answer for choosing an isolation model?</summary>

A tiered model chosen per tenant: pool for free and standard, silo for enterprise, shared platform services for everyone. Same codebase; the tenant catalog decides where each tenant lives.

</details>

<details><summary><b>10.</b> How is a tenant's effective config built?</summary>

In three layers where later layers win: platform defaults, then plan defaults, then tenant overrides. It is cached per tenant and flags are evaluated with the tenant as input.

</details>

<details><summary><b>11.</b> What does PostgreSQL row-level security add to isolation?</summary>

The database itself hides other tenants' rows for every query, using a policy on tenant_id. A forgotten WHERE clause no longer becomes a data leak.

</details>

<details><summary><b>12.</b> Why use SET LOCAL app.tenant_id rather than a session-wide setting?</summary>

SET LOCAL only lasts for the current transaction, so a pooled connection can't carry one tenant's setting into the next request.

</details>

<details><summary><b>13.</b> What role must the app NOT connect as when using RLS?</summary>

A superuser or a role with BYPASSRLS, because those skip the policy entirely.

</details>

<details><summary><b>14.</b> How are files in object storage kept isolated per tenant?</summary>

Store objects under a tenant prefix and give each request short-lived credentials that can only touch that prefix (for example an IAM role with a tenant session tag). A wrong path gets "access denied".

</details>

<details><summary><b>15.</b> How does a per-tenant token bucket work?</summary>

Each tenant has a bucket in Redis that refills at its plan's rate and holds a few seconds of burst. Each request takes a token; an empty bucket returns 429 with Retry-After.

</details>

<details><summary><b>16.</b> What is a cell?</summary>

An independent full copy of the stack with its own databases, serving a subset of tenants. A bad tenant or bad deploy can only affect its own cell.

</details>

<details><summary><b>17.</b> What is shuffle sharding? (extra)</summary>

Each tenant is assigned a small, random-looking combination of servers, like 2 of 8. Few tenants share the exact same combination, so one bad tenant fully takes down very few others.

</details>

<details><summary><b>18.</b> What are the steps of expand and contract for renaming a column?</summary>

Add the new column, deploy code that writes both and reads the new one with fallback, backfill in small batches, then drop the old column in a later release.

</details>

<details><summary><b>19.</b> Why do quotas and invoices read different usage data?</summary>

Quotas read fast near-real-time Redis counters, where being a minute behind is fine. Invoices read closed, deduplicated hourly totals, because being wrong on a bill is not fine.

</details>

<details><summary><b>20.</b> What is crypto-shredding? (extra)</summary>

Encrypting each tenant's data with its own key and destroying that key when the tenant leaves, so any copies left in backups can no longer be read.

</details>

### Quiz

**1. A client calls `GET /tenants/{tenantId}/projects` and the server uses the path value. What is the problem?**

- A) The URL is too long for most gateways
- B) Anyone can change the number and read another tenant's data
- C) It breaks caching at the CDN
- D) It forces a database per tenant

<details><summary>Answer</summary>

**B.** The tenant must come from the signed token, and the server must reject a path tenant that doesn't match it. Caching (C) isn't the issue; trusting client input is.

</details>

**2. Roughly what would 100k tenants each with their own ~$25/month database cost?**

- A) About $25k a month
- B) About $250k a month
- C) About $25M a month
- D) About $2.5M a month

<details><summary>Answer</summary>

**D.** 100k × $25 is about $2.5M a month, mostly for idle databases. That alone rules out a database per tenant for everyone; B is off by a factor of ten.

</details>

**3. During onboarding, the billing provider call fails. What should happen?**

- A) Retry the billing step alone, safely, without creating a second tenant or admin user
- B) Restart the whole signup and create a fresh tenant
- C) Mark the tenant ACTIVE and fix billing later by hand
- D) Delete the tenant and ask the customer to sign up again

<details><summary>Answer</summary>

**A.** Every onboarding step must be safe to retry, and the tenant stays PROVISIONING until all steps finish. Restarting everything (B) risks duplicate tenants and users.

</details>

**4. Which is the "good" (not "great") solution for preventing cross-tenant leaks?**

- A) Tell developers to always add `WHERE tenant_id = ?` and rely on code review
- B) Row-level security plus scoped credentials plus tenant-prefixed keys
- C) A tenant-aware data access layer that adds the tenant filter automatically
- D) A separate database for every tenant

<details><summary>Answer</summary>

**C.** An ORM global filter is a big improvement but raw SQL or a job without context can still bypass it. A is the bad option; B is the great defence-in-depth option.

</details>

**5. The interviewer asks why one global rate limit of 50k rps isn't enough. What do you say?**

- A) It is too expensive to run in Redis
- B) It can't return a 429 status code
- C) When one tenant floods the system, everyone gets throttled, including small tenants who did nothing wrong
- D) It only works for enterprise tenants

<details><summary>Answer</summary>

**C.** A global limit protects servers, not tenants. Limits must be per tenant, based on plan; A is wrong because cost isn't the real problem.

</details>

**6. Per-tenant rate limits are in place, yet one tenant's million background jobs still delay everyone. What fixes this?**

- A) Fair scheduling across tenants with per-tenant concurrency caps on the job queue
- B) Raising the tenant's rate limit so jobs finish faster
- C) One first-in-first-out queue shared by all tenants
- D) Moving the job queue into the JWT

<details><summary>Answer</summary>

**A.** Rate limits only protect the request path; workers should take jobs tenant by tenant. A single FIFO queue (C) is exactly what lets one tenant block everyone.

</details>

**7. Why is `shard = hash(tenant_id) % N` the bad routing option?**

- A) Hashing is too slow for 50k rps
- B) It forces cross-shard queries for every request
- C) It doesn't work with JWTs
- D) Adding a shard moves almost every tenant, and you can't place or move a single tenant

<details><summary>Answer</summary>

**D.** Changing N reshuffles nearly everyone and gives no control over whales or EU placement. Consistent hashing reduces movement but still gives no per-tenant control.

</details>

**8. What is the main risk of the "great" routing design using a tenant catalog, and how is it handled?**

- A) Catalog rows grow too large; split them across many tables
- B) The catalog becomes critical; replicate it, cache it at the gateway, and serve from cache if it's briefly down
- C) Tenants can edit their own catalog entry; sign it with the JWT key
- D) It needs a cross-shard join per request; denormalise into every shard

<details><summary>Answer</summary>

**B.** If the catalog is down nobody can be routed, so it's replicated and heavily cached. It's only ~100k rows, so size (A) isn't the issue.

</details>

**9. A standard tenant upgrades to enterprise. When does the new plan take effect?**

- A) Within seconds, once the gateway's short-lived catalog cache refreshes
- B) Only when the user's JWT expires and is reissued
- C) After the next schema migration wave
- D) At the end of the billing period

<details><summary>Answer</summary>

**A.** The plan lives in the catalog, not the token, so the change applies on the next cache refresh. B would be true only if the plan were stored in the JWT, which the design avoids.

</details>

**10. Which cache key is safe in a shared Redis cluster?**

- A) `project:42`
- B) `42`
- C) `{t_acme}:project:42`
- D) `project:{42}`

<details><summary>Answer</summary>

**C.** Keys must carry the tenant, and using it as a hash tag keeps one tenant's keys on the same node. A has no tenant and is a leak waiting to happen.

</details>

**11. A migration fails on database 312 of 800 and nobody knows who is on which version. Which approach caused this?**

- A) Expand and contract in waves
- B) Running migrations on app startup or in one loop everywhere at once
- C) A migration orchestrator that records per-database schema versions
- D) A canary cell rollout

<details><summary>Answer</summary>

**B.** That's the bad option: no versions, no resume, and a locking migration can freeze every tenant. C is the good option precisely because it records versions and can resume.

</details>

**12. Why does expand and contract make the order of migrations and deploys stop mattering?**

- A) It runs all migrations in a single transaction
- B) It locks every table during the rollout
- C) It only applies to silo databases
- D) The app always supports schema versions N and N-1

<details><summary>Answer</summary>

**D.** Every change is backwards compatible, so code works whether a tenant's database is migrated yet or not. A single transaction (A) is impossible across hundreds of databases.

</details>

**13. Kafka delivers usage events at least once. How does the great metering design avoid double-billing?**

- A) Dedupe by eventId, keep hourly totals, and report to Stripe with an idempotency key per tenant, metric and hour
- B) Switch to a synchronous database counter update per request
- C) Bill directly from raw event counts as they arrive
- D) Drop any event that arrives late

<details><summary>Answer</summary>

**A.** Deduplication plus idempotent reports means retries never double-charge, and daily reconciliation catches gaps. B is the bad option: hot rows, slow requests and double counts on retry.

</details>

**14. How should "storage used" or "number of seats" be metered?**

- A) Count one event per byte written
- B) Read it from the JWT
- C) Take a scheduled snapshot, because it is a level rather than a count
- D) Estimate it from the plan's limit

<details><summary>Answer</summary>

**C.** Levels are snapshotted on a schedule instead of counting events. Counting per-byte events (A) would be huge and still wouldn't reflect deletions correctly.

</details>

**15. A pooled tenant wants to move to a silo. What is the right cut-over approach?**

- A) Change the tenant's hash so it lands on a new shard
- B) Build the silo, copy rows by tenant_id, sync with change data capture, briefly block writes, flip the catalog entry
- C) Restore last night's backup into the silo and switch immediately
- D) Ask the tenant to re-create its data in a new account

<details><summary>Answer</summary>

**B.** Keys starting with tenant_id make the copy clean, CDC keeps it in sync, and flipping deployment and cell_id in the catalog reroutes traffic. C would lose every write since the backup.

</details>

---

## 15. Design a News Feed (Facebook-style) <a id="quiz-news-feed"></a>

> Notes: [news-feed-detailed.md](news-feed/news-feed-detailed.md) | [news-feed-recap.md](news-feed/news-feed-recap.md) | [Back to index](#index)

### Flashcards

<details><summary><b>1.</b> What are the four core functional requirements of the news feed?</summary>

Users can create posts, follow other people, view a newest-first feed of posts from people they follow, and page through that feed.

</details>

<details><summary><b>2.</b> Which features are explicitly out of scope?</summary>

Liking and commenting on posts, and private or restricted-visibility posts.

</details>

<details><summary><b>3.</b> How long can a new post take to show up in followers' feeds, and why does that matter?</summary>

Up to 1 minute (eventual consistency). That staleness budget is what lets us do the fan-out work in the background through a queue.

</details>

<details><summary><b>4.</b> What latency target do posting and loading the feed have?</summary>

Under 500 ms.

</details>

<details><summary><b>5.</b> What scale and follow limits must the system support?</summary>

2 billion users, and an unlimited number of follows and followers per user.

</details>

<details><summary><b>6.</b> What are the three core entities?</summary>

User, Follow (a one-way "A follows B" link, modeled as its own entity), and Post.

</details>

<details><summary><b>7.</b> Why is following an account a `PUT` instead of a `POST`?</summary>

Following is a yes/no state, so `PUT` is idempotent. Calling it twice (for example a double-click) has the same effect as once and creates no duplicate row.

</details>

<details><summary><b>8.</b> What is the feed cursor, and why use it instead of page numbers?</summary>

The cursor is the timestamp of the oldest post the user has seen. With page numbers, new posts at the top shift everything down and cause duplicates; a timestamp anchor does not move.

</details>

<details><summary><b>9.</b> What are the keys of the Follow table and its GSI?</summary>

Follow table: `userFollowing` as partition key, `userFollowed` as sort key. The Follow GSI flips them, so it can answer "who follows this user?"

</details>

<details><summary><b>10.</b> Why add a Post GSI, and what are its keys?</summary>

The Posts table is keyed by post ID, so it can't quickly return a user's posts newest first. The Post GSI uses `creatorId` as partition key and `createdAt` as sort key.

</details>

<details><summary><b>11.</b> Why not use a graph database like Neo4j for follows?</summary>

Graph databases shine for multi-step walks like friends-of-friends. We only ask one-step questions, so a key-value table with a GSI is enough and avoids hard questions about scaling the graph DB.

</details>

<details><summary><b>12.</b> What is fan-out on read?</summary>

Building the feed at read time: look up everyone the user follows, query each one's recent posts, then merge and sort. It turns one request into thousands of DB queries for heavy followers.

</details>

<details><summary><b>13.</b> What is fan-out on write?</summary>

When someone posts, push the post ID into each follower's precomputed feed right away, so reading the feed is a single cheap lookup.

</details>

<details><summary><b>14.</b> How big is the PrecomputedFeed table at full scale?</summary>

About 200 post IDs × ~10 bytes = ~2 KB per user, so about 4 TB for 2 billion users, which is very reasonable.

</details>

<details><summary><b>15.</b> What happens if a user scrolls past the ~200 precomputed posts?</summary>

Fall back to the naive fan-out-on-read path for older posts. Almost nobody scrolls that far, and the 200 cap can be tuned.

</details>

<details><summary><b>16.</b> What is the celebrity problem?</summary>

With fan-out on write, one post from an account with ~90 million followers means ~90 million feed writes, which one request or server cannot handle.

</details>

<details><summary><b>17.</b> How does the hybrid feed handle big accounts?</summary>

A `precomputed` flag on the Follow row is false for big accounts, so workers skip them. The Feed Service merges those accounts' recent posts in at read time from the Post GSI.

</details>

<details><summary><b>18.</b> Why must writing a post into a feed be safe to repeat?</summary>

The queue (e.g. SQS) is at-least-once, so a message may be processed twice. Using the post ID as part of the feed row's key makes the write idempotent.

</details>

<details><summary><b>19.</b> What is the downside of a replicated post cache compared to a sharded one?</summary>

Every copy holds the same posts, so fewer distinct posts fit in total. That's acceptable because copies hold popular posts and DynamoDB handles the long tail.

</details>

<details><summary><b>20.</b> How should unfollows and deleted posts be handled in precomputed feeds?</summary>

Filter them out at read time in the Feed Service, and clean up stored feeds later with a background job, instead of removing them from millions of feeds right away.

</details>

### Quiz

**1. Roughly what is the read-to-write ratio from the back-of-the-envelope numbers?**

- A) 1 to 1
- B) 50 to 1
- C) 5 to 1
- D) 1,000 to 1

<details><summary>Answer</summary>

**B.** ~10 billion feed reads a day versus ~200 million posts a day is about 50 to 1. That read-heavy shape is why we do the work at write time; 1 to 1 would not justify precomputing.

</details>

**2. Where does the backend get the current user's ID when creating a post or following someone?**

- A) From a `userId` field in the request body
- B) From a query string parameter
- C) From the Follow table
- D) From the session or JWT in the auth header

<details><summary>Answer</summary>

**D.** Users are assumed logged in and the ID comes from the JWT. Sending `userId` in the body is listed as a common mistake because a client could impersonate someone else.

</details>

**3. In the Follow table, which query does the Follow GSI make cheap?**

- A) "Who follows user B?"
- B) "Does A follow B?"
- C) "Who does A follow?"
- D) "What are B's newest posts?"

<details><summary>Answer</summary>

**A.** The GSI flips the keys so `userFollowed` is the partition key, giving a range query for all followers. "Who does A follow?" is already served by the base table's partition key.

</details>

**4. The interviewer asks you to sketch the feed endpoint before you have fixed scaling. What is the best move?**

- A) Stop and design fan-out on write before finishing the API
- B) Skip the feed and spend the time on the Post schema
- C) Build the naive fan-out-on-read version end to end, say out loud it won't scale, and fix it in the deep dives
- D) Pick a graph database so the feed scales automatically

<details><summary>Answer</summary>

**C.** Covering breadth first and naming the scaling problem is the recommended approach. Getting stuck on one scaling problem before the design is complete is a very common way to fail.

</details>

**5. A user follows 10,000 accounts. What is the "great" solution from Deep Dive 1?**

- A) Add more Feed Service servers so each read finishes faster
- B) Precompute the feed (fan-out on write) into a PrecomputedFeed table of recent post IDs
- C) Cache the Follow table in Redis
- D) Use page numbers so fewer posts are sorted

<details><summary>Answer</summary>

**B.** Precomputing turns the read into a single lookup by user ID. More servers don't remove the thousands of DB queries each read still triggers, which is the real problem with fan-out on read.

</details>

**6. Why does the PrecomputedFeed store only post IDs, not full posts?**

- A) To keep each feed tiny (~2 KB per user) and avoid duplicating post content across millions of feeds
- B) Because DynamoDB cannot store JSON
- C) So posts can be ranked by an ML model
- D) Because post IDs are required for the cursor

<details><summary>Answer</summary>

**A.** IDs keep storage around 4 TB total, and content is hydrated from the post cache. Storing whole posts in every feed is listed as a common mistake; DynamoDB can store JSON fine.

</details>

**7. What is the "bad" solution for the celebrity problem, and why does it fail?**

- A) A queue with feed workers, because queues are too slow
- B) The hybrid feed, because merging is too expensive
- C) A replicated cache, because it holds fewer posts
- D) The Post Service writes to every follower's feed inline, because one server can't finish millions of writes and load becomes wildly uneven

<details><summary>Answer</summary>

**D.** Inline fan-out can't open enough connections or finish in time, and one server grinds while others sit idle. The queue with workers is the "good" fix, not the bad one.

</details>

**8. A fan-out message for an account with 1 million followers is 1,000× more work than one with 1,000 followers. How do you handle it?**

- A) Process it on the Post Service before returning
- B) Drop the message and let followers pull
- C) Have the first worker page through followers and enqueue one message per batch of about 1,000 followers
- D) Give that message its own dedicated database

<details><summary>Answer</summary>

**C.** Splitting big jobs into chunks spreads work evenly across the worker fleet. Doing it in the Post Service brings back the bad solution's latency and uneven load.

</details>

**9. In the hybrid ("great") design, how does a follower see a celebrity's new post?**

- A) The Feed Service reads that celebrity's recent posts from the Post GSI and merges them with the precomputed feed at read time
- B) Feed Workers write it into every follower's feed anyway, just slower
- C) A push notification delivers the full post
- D) The follower must open the celebrity's profile page

<details><summary>Answer</summary>

**A.** Follows of big accounts have `precomputed = false`, so workers skip them and the Feed Service pulls them in at read time. Writing to all followers anyway is exactly the celebrity problem we wanted to avoid.

</details>

**10. What knob do you tune in the hybrid design to balance write cost against read cost?**

- A) The cache TTL
- B) The follower threshold above which an account is not fanned out
- C) The page size
- D) The number of DynamoDB tables

<details><summary>Answer</summary>

**B.** A higher threshold means more write work; a lower one means more merging at read time. The cache TTL affects post caching, not the fan-out trade-off.

</details>

**11. Besides cutting write cost, what extra benefit of pulling (fan-out on read) for celebrities does ByteByteGo mention?**

- A) It makes ranking easier
- B) It removes the need for a cursor
- C) It avoids wasting work precomputing feeds for inactive users
- D) It guarantees strong consistency

<details><summary>Answer</summary>

**C.** Pulling means inactive users who rarely log in don't get feeds built for nothing. It does not give strong consistency; the system is eventually consistent by design.

</details>

**12. Why is a sharded Redis post cache only the "good" solution for hot posts?**

- A) Redis cannot store posts with a long TTL
- B) It needs invalidation on every new post
- C) It holds fewer distinct posts than a replicated cache
- D) Each post lives on exactly one node, so a viral post still hammers one node

<details><summary>Answer</summary>

**D.** Sharding by post ID has the same hot key problem as the table. Holding fewer distinct posts is actually the downside of the replicated cache, not the sharded one.

</details>

**13. With N independent replicated cache copies, what happens for a brand-new viral post?**

- A) Each copy misses once, so the database sees N reads, then reads are spread across all N copies
- B) Only one copy ever caches it, so the database sees 1 read
- C) The copies sync with each other, so there are no misses
- D) The post bypasses the cache entirely

<details><summary>Answer</summary>

**A.** N misses is tiny compared to millions of uncached reads, and you get N× throughput for the hot key. The copies don't talk to each other, so there is no syncing.

</details>

**14. When should a post's cache entry be invalidated?**

- A) When it is created
- B) When it is edited
- C) Every minute
- D) When a new follower is added

<details><summary>Answer</summary>

**B.** Posts rarely change, so they get a long TTL with LRU eviction and are only invalidated on edit. Invalidating on create makes no sense because a new post isn't cached yet.

</details>

**15. What does a senior (E5) candidate need to show that a mid-level (E4) candidate does not?**

- A) Only clear API endpoints and a data model
- B) Coverage of every deep dive plus new ones, with no steering
- C) A fast high-level design, real depth on at least two deep dives, and raising fan-out and hot-spot problems themselves
- D) Exact column types for every table

<details><summary>Answer</summary>

**C.** Senior is about 60% breadth / 40% depth with fan-out on read, write and hybrid known cold. Covering all deep dives without steering is the Staff+ bar, not senior.

</details>

---

## 16. Design a Notification System <a id="quiz-notification-system"></a>

> Notes: [notification-system-detailed.md](notification-system/notification-system-detailed.md) | [notification-system-recap.md](notification-system/notification-system-recap.md) | [Back to index](#index)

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

---

## 17. Design an Order Management System <a id="quiz-order-management-system"></a>

> Notes: [order-management-system-detailed.md](order-management-system/order-management-system-detailed.md) | [order-management-system-recap.md](order-management-system/order-management-system-recap.md) | [Back to index](#index)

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

---

## 18. Design a Distributed Rate Limiter <a id="quiz-rate-limiter"></a>

> Notes: [rate-limiter-detailed.md](rate-limiter/rate-limiter-detailed.md) | [rate-limiter-recap.md](rate-limiter/rate-limiter-recap.md) | [Back to index](#index)

### Flashcards

<details><summary><b>1.</b> What does a rate limiter do, and what status code does it return when a client goes over the limit?</summary>

It caps how many requests a client can send in a time period, like 100 per minute per user. Requests over the cap are rejected with HTTP 429 "Too Many Requests".

</details>

<details><summary><b>2.</b> What are the three functional requirements for this rate limiter?</summary>

Identify clients by user ID, IP address or API key. Limit requests based on configurable rules. Reject requests over the limit with HTTP 429 and useful headers.

</details>

<details><summary><b>3.</b> What are the three non-functional requirements?</summary>

Under 10 ms per check, high availability with eventual consistency being fine, and handling 1M requests per second across 100M daily active users.

</details>

<details><summary><b>4.</b> Why is the rate limiter on the server side and not trusted to the client?</summary>

We can't trust clients to slow themselves down. Client-side limiting is a useful helper layer, but it can't replace server-side limiting.

</details>

<details><summary><b>5.</b> What are the three core entities?</summary>

Rule (the policy: how many requests, what window, who and which endpoints), Client (user, IP or API key being limited) and Request (an incoming call with identity, endpoint and timestamp).

</details>

<details><summary><b>6.</b> What does the rate limiter's interface look like?</summary>

One function, not REST endpoints: `isRequestAllowed(clientId, ruleId)` returning `passes`, `remaining` and `resetTime`. The last two become response headers.

</details>

<details><summary><b>7.</b> Why is this a write-heavy problem?</summary>

Every one of the 1M checks per second reads and then updates a counter. So every check is a write, not just a read.

</details>

<details><summary><b>8.</b> Roughly how many Redis nodes do we need for 1M checks per second, and why?</summary>

About 10 or more. One node does about 100k–200k simple operations per second, and each check needs more than one operation, so one node handles roughly 50k–100k checks.

</details>

<details><summary><b>9.</b> Is memory the bottleneck for storing token buckets? Why or why not?</summary>

No. A bucket is two small numbers, so even 100M buckets at about 100 bytes each is around 10 GB. Operations per second is the real limit.

</details>

<details><summary><b>10.</b> Why did we pick the API gateway as the place for the rate limiter?</summary>

Every request hits it first, so blocked requests never reach the backend, like a bouncer at the door. It gives central control without the extra network hop of a separate limiter service.

</details>

<details><summary><b>11.</b> Where does the gateway get the user ID, the API key and the IP?</summary>

User ID from the JWT in the Authorization header, API key from the `X-API-Key` header, and IP usually from `X-Forwarded-For`.

</details>

<details><summary><b>12.</b> When several rules apply to one request, which one wins?</summary>

The strictest one. If Alice has plenty of user allowance left but her IP has hit its limit, she is blocked.

</details>

<details><summary><b>13.</b> How does a token bucket work?</summary>

Each client has a bucket holding up to a max number of tokens (burst size) that refills at a steady rate. Each request takes one token, and with no token the request is rejected.

</details>

<details><summary><b>14.</b> What two values does Redis store per token bucket, and why set `EXPIRE`?</summary>

`tokens` and `last_refill`. `EXPIRE` (1 hour) deletes buckets of idle users so they don't fill up Redis forever.

</details>

<details><summary><b>15.</b> Why isn't `MULTI`/`EXEC` alone enough to make the token bucket check safe?</summary>

It makes the writes atomic, but the read happens outside the transaction. Two gateways can both read "1 token left" and both let a request through. A Lua script makes the whole read-calculate-write one atomic step.

</details>

<details><summary><b>16.</b> Why do we fail fast with 429 instead of queuing extra requests?</summary>

Queues eat memory, clients assume failure and retry (adding load), and response times become unpredictable. Queuing only fits niche cases like batch jobs.

</details>

<details><summary><b>17.</b> Which headers do we send with a 429?</summary>

`X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` (Unix timestamp), and in some systems `Retry-After` (seconds to wait).

</details>

<details><summary><b>18.</b> How does Redis Cluster shard keys, and what limit does it put on Lua scripts?</summary>

It splits keys into 16,384 hash slots spread over nodes, and the client library routes each command. A Lua script can only touch keys on the same slot, so use a hash tag like `bucket:{alice}:search` to group a user's keys.

</details>

<details><summary><b>19.</b> What is the "great" answer for keeping latency low?</summary>

Connection pooling plus regional deployment: run gateways and Redis in several regions close to users, accepting eventual consistency between regions.

</details>

<details><summary><b>20.</b> What separates a senior (E5) answer from a mid-level (E4) answer?</summary>

Mid-level explains one algorithm well, puts the limiter at the gateway and uses Redis with a rough idea of sharding. Senior compares algorithms, knows checks must be atomic, knows consistent hashing, Redis Cluster and pooling, explains fail open vs closed, and raises hot keys and latency on their own.

</details>

### Quiz

**1. Which item is explicitly out of scope for this design?**

- A) Identifying clients by API key
- B) Strong consistency across all nodes
- C) Returning helpful headers with a 429
- D) Handling 1M requests per second

<details><summary>Answer</summary>

**B.** The design chooses availability with eventual consistency and puts strong consistency below the line. Handling 1M requests per second (D) is a core non-functional requirement, not out of scope.

</details>

**2. Why is putting the rate limiter inside each service (in-process) the bad option?**

- A) It adds a network round trip to every request
- B) It needs a ZooKeeper cluster to work
- C) It can't return HTTP 429
- D) Each server only sees its own slice of traffic, so limits can be off by a factor of the server count

<details><summary>Answer</summary>

**D.** With 5 servers and a limit of 100, each might see only 20 requests and think all is fine. The extra network hop (A) is the problem with a separate limiter service, not with in-process limiting.

</details>

**3. What is the main downside of a dedicated rate-limiting service compared with the gateway option?**

- A) An extra network hop on every request and another service that can fail
- B) It can't see any business context like the user's tier
- C) Its limits are only correct with one app server
- D) It can't use Redis for state

<details><summary>Answer</summary>

**A.** Every request pays for an extra round trip, and you must decide what happens when the service is down. Lack of business context (B) is actually the gateway's weakness; the dedicated service can receive rich context.

</details>

**4. With a fixed window counter of 100 per minute, what problem can happen?**

- A) It needs to store every request timestamp
- B) It never resets the count
- C) A client can send 100 at 12:00:59 and 100 at 12:01:00, getting 200 in two seconds
- D) It assumes traffic was spread evenly over the previous window

<details><summary>Answer</summary>

**C.** The boundary problem lets a client double the intended rate around the window edge. Assuming even traffic (D) is the weakness of the sliding window counter, not the fixed window.

</details>

**5. Sliding window counter, limit 100 per minute. Last minute had 80 requests, this minute has 30 so far, and we're 25% into this minute. What happens?**

- A) Rejected, estimate is 110
- B) Allowed, estimate is 90
- C) Allowed, estimate is 50
- D) Rejected, estimate is 100

<details><summary>Answer</summary>

**B.** The estimate is 75% of 80 (60) plus 30, which is 90, under the limit. Adding the full 80 plus 30 (A) ignores the weighting the algorithm relies on.

</details>

**6. Why is the sliding window log a poor fit at 1M requests per second?**

- A) It stores a timestamp for every request, so memory and CPU grow quickly
- B) It is inaccurate at window boundaries
- C) It cannot reject requests
- D) It only works with a single Redis node

<details><summary>Answer</summary>

**A.** It's perfectly accurate, but a client sending 1000 a minute means 1000 stored timestamps, times millions of users. Boundary inaccuracy (B) belongs to the fixed window, not the log.

</details>

**7. Why was the token bucket chosen?**

- A) It is the only algorithm with exact accuracy
- B) It needs no shared state across gateways
- C) It never allows bursts
- D) It's simple, uses two values per client and handles both a steady rate and short bursts

<details><summary>Answer</summary>

**D.** It fits bursty real API traffic cheaply, and Stripe uses it. Exact accuracy (A) is the sliding window log's strength, and the token bucket does allow bursts up to the bucket size.

</details>

**8. Two requests for Alice arrive at the same moment on two gateways. Both read "1 token left" and both are allowed. What's the fix?**

- A) Wrap only the writes in `MULTI`/`EXEC`
- B) Keep buckets in each gateway's memory
- C) Run the whole read, calculate and write as one Lua script in Redis
- D) Increase the bucket size by one

<details><summary>Answer</summary>

**C.** Redis runs a Lua script start to finish with nothing in between, so the read-modify-write becomes atomic. `MULTI`/`EXEC` (A) makes the writes atomic but leaves the read outside, which is exactly the race.

</details>

**9. To scale Redis to 1M checks per second, what is the key rule when sharding?**

- A) All of a client's requests must land on the same shard, so shard by the client key
- B) Spread each client's requests evenly across all shards
- C) Shard by endpoint so each shard handles one API
- D) Shard by timestamp so each shard owns a time window

<details><summary>Answer</summary>

**A.** If Alice's bucket lived on different shards for different requests, her state would be split and useless. Spreading one client across shards (B) is the "sharding by the wrong key" mistake.

</details>

**10. Interviewer asks: "Why not just use Redis Cluster instead of writing consistent hashing in the gateway?" What's the best reply?**

- A) Redis Cluster can't shard data
- B) Agree: Redis Cluster is the great option, using 16,384 hash slots and client-library routing, so no custom hashing code
- C) Redis Cluster requires a single big node
- D) Consistent hashing in the gateway is always better because it supports Lua

<details><summary>Answer</summary>

**B.** Redis Cluster does the sharding and routing for you, removing custom routing logic. Option D is wrong because Redis Cluster supports Lua too; it just limits a script to keys on one slot.

</details>

**11. For the social media platform, what does the design choose when Redis can't be reached, and why?**

- A) Fail open, because availability is a core requirement
- B) Queue requests until Redis comes back
- C) Fail closed, because limiter failures tend to happen during traffic spikes, when protection matters most
- D) Switch every gateway to in-process counters forever

<details><summary>Answer</summary>

**C.** A short period of rejected requests beats a full platform collapse during a viral spike. Fail open (A) sounds like it fits availability, but it can cascade by sending the full spike straight to the backend.

</details>

**12. What is the "great" solution for Redis high availability, and what is its trade-off?**

- A) A single bigger Redis machine; costs more money
- B) Fail open; loses protection briefly
- C) Local caching in gateways; stale counts
- D) Replicas per shard with automatic failover; async replication may lose a few recent token updates

<details><summary>Answer</summary>

**D.** Replicas prevent the outage instead of just choosing a failure mode, and losing a few updates fits "availability over consistency". Fail open (B) is only damage control, not prevention.

</details>

**13. One API key is sending tens of thousands of requests per second and keeps hitting the limit. Its shard is overloaded. What's the "great" move?**

- A) Queue its extra requests
- B) Auto-blocklist the key after repeated violations, checked before touching the bucket, plus DDoS protection
- C) Give it a bigger token bucket
- D) Move the key to every shard at once

<details><summary>Answer</summary>

**B.** A blocklist rejects abusive traffic without touching the hot bucket, and services like Cloudflare or AWS Shield drop attacks earlier. Bigger limits (C) are for legitimate heavy users via premium tiers, not abusers.

</details>

**14. An attack starts and you must tighten a rule right now. Gateways poll config every 30 seconds. What does the doc suggest?**

- A) Push changes with ZooKeeper (or etcd) watches so gateways get updates within seconds
- B) Redeploy every gateway with new code
- C) Poll every 30 minutes instead
- D) Store rules only in Redis buckets

<details><summary>Answer</summary>

**A.** ZooKeeper watches notify gateways immediately, at the cost of more complexity and needing a fallback. Polling (C) only makes the delay worse, and redeploying (B) is what we're trying to avoid.

</details>

**15. Why should IP-based rules have higher limits than user-based rules?**

- A) IPs are easier to fake than JWTs
- B) IP lookups are slower in Redis
- C) Many real users can share one IP behind an office NAT or public Wi-Fi
- D) IP rules are only used for the global limit

<details><summary>Answer</summary>

**C.** A tight IP limit can block a whole office; lean on user-based limits wherever people are logged in. Option A is not the reason the doc gives; the concern is shared IPs, not spoofing.

</details>

---

## 19. Design Uber <a id="quiz-uber"></a>

> Notes: [uber-detailed.md](uber/uber-detailed.md) | [uber-recap.md](uber/uber-recap.md) | [Back to index](#index)

### Flashcards

<details><summary><b>1.</b> What are the four core functional requirements for Uber?</summary>

Riders get a fare estimate, request a ride based on it, and get matched with a nearby available driver. Drivers can accept or decline a request and navigate to pickup and drop-off.

</details>

<details><summary><b>2.</b> Name three features that are usually kept "below the line".</summary>

Rating rides and drivers, drivers rating passengers, scheduled rides, and ride categories like X, XL or Comfort. Listing them shows product sense.

</details>

<details><summary><b>3.</b> What are the three core non-functional requirements?</summary>

Low-latency matching (under 1 minute or fail), strong consistency in matching so a driver never gets two rides at once, and high throughput during peaks like 100k requests from a stadium.

</details>

<details><summary><b>4.</b> Where do we need strong consistency, and where is stale data fine?</summary>

Only the driver assignment step needs strong consistency. Driver positions, ETAs and fare quotes can be a few seconds old in favour of availability.

</details>

<details><summary><b>5.</b> How many location writes per second do we expect, and why?</summary>

About 2 million per second: roughly 10 million drivers each sending a location every 5 seconds. This is the biggest load in the system.

</details>

<details><summary><b>6.</b> Why is the ride workflow considered a "small" system compared to locations?</summary>

30 million rides a day is only about 350 rides per second. It is small in volume but must be correct, so it is designed separately from the huge location stream.

</details>

<details><summary><b>7.</b> What are the five core entities?</summary>

Rider, Driver, Fare, Ride and Location.

</details>

<details><summary><b>8.</b> Why does `POST /rides` take only a `fareId`?</summary>

So the client can't change the price. The server looks up the stored Fare, and the user comes from the session or JWT, not the body.

</details>

<details><summary><b>9.</b> How do we stop a double tap on "Request" from creating two rides?</summary>

`rides.fare_id` is unique, so a retried `POST /rides` just returns the existing ride.

</details>

<details><summary><b>10.</b> Why is there no "match" endpoint in the API?</summary>

Matching happens inside the backend after the Ride is created. The rider only creates the ride and waits.

</details>

<details><summary><b>11.</b> What does the Ride Service do in the final design?</summary>

It handles fare estimates (using a third-party mapping API), creates rides, triggers matching via the queue, and records driver accept or decline.

</details>

<details><summary><b>12.</b> How does Redis make "drivers near me" fast?</summary>

It turns each lat/long into a geohash number and stores it in a sorted set. Nearby points get similar numbers, so a 2-D search becomes a few 1-D range lookups via `GEOSEARCH`.

</details>

<details><summary><b>13.</b> How do we remove drivers who went offline without telling us?</summary>

Keep a second sorted set with each driver's last-seen time. A background job removes anyone silent for about 30 seconds from both sets.

</details>

<details><summary><b>14.</b> Why is losing the Redis location data not a disaster?</summary>

Every active driver sends a new location within about 5 seconds, so the index rebuilds itself. Rides and fares are safe in the main database.

</details>

<details><summary><b>15.</b> What is the "adaptive update intervals" idea?</summary>

The driver app pings rarely when parked and more often when moving fast, turning or near a pickup. It cuts server load while keeping accuracy where it matters.

</details>

<details><summary><b>16.</b> What Redis command takes a driver lock, and how long does it last?</summary>

`SET lock:driver:42 ride:9001 NX PX 10000`. It only succeeds if nobody holds the lock, and it expires after 10 seconds.

</details>

<details><summary><b>17.</b> When does the matching service commit its Kafka offset?</summary>

Only after a match is found. If an instance crashes midway, the request stays in the queue and another instance picks it up.

</details>

<details><summary><b>18.</b> What pattern fits "wait for a human with a timeout"?</summary>

The multi-step process pattern, also called durable execution, using tools like Temporal or AWS Step Functions. Uber built Cadence, which became Temporal.

</details>

<details><summary><b>19.</b> Why does geo-sharding work so well for Uber?</summary>

Rides are local: a rider in Mumbai never needs a driver in London. Splitting services, queues and databases by region also puts servers close to users.

</details>

<details><summary><b>20.</b> What is expected from a senior (E5) candidate?</summary>

Move quickly through the high-level design, then go deep on at least two of location search, driver locking and request queueing, with clear trade-offs.

</details>

### Quiz

**1. Which load shapes the whole Uber design the most?**

- A) Fare estimate requests
- B) Driver location updates
- C) Ride creation requests
- D) Push notifications to drivers

<details><summary>Answer</summary>

**B.** About 2 million location writes per second dwarfs everything else. Ride creation is only around 350 per second, so it is not the bottleneck.

</details>

**2. Why is a normal B-tree index on lat/long a poor fit for "drivers within 3 km"?**

- A) B-trees cannot store decimal numbers
- B) B-trees are too slow to write to
- C) B-trees only work in Redis
- D) It sorts by one column, so it still scans a whole latitude band around the planet

<details><summary>Answer</summary>

**D.** A B-tree narrows down latitude, then still scans every driver in that band. Storing decimals is not the issue.

</details>

**3. In the location deep dive, what is the "good" solution and its main downside?**

- A) Batch writes plus a spatial index like PostGIS; locations can be a few seconds stale
- B) Write every ping to the database; too many writes
- C) Redis geo; data can be lost on a crash
- D) Adaptive pings; hard to tune

<details><summary>Answer</summary>

**A.** Batching cuts writes and a quadtree or PostGIS index speeds search, but batching adds delay. Writing every ping is the bad option, and Redis is the great one.

</details>

**4. The interviewer asks: "Redis keeps data in memory. What if it crashes?" What is the best answer?**

- A) Move driver locations back into PostgreSQL
- B) Write every ping to both Redis and DynamoDB
- C) Use persistence and Sentinel replicas, and note drivers refill the index within about 5 seconds
- D) Stop matching until Redis is restored from backup

<details><summary>Answer</summary>

**C.** Persistence and replicas soften the risk, and the data rebuilds itself from fresh pings. Moving locations back to the main database brings back the write-overload problem.

</details>

**5. Why must we filter search results by driver status or remove busy drivers from the geo set?**

- A) `GEOSEARCH` only returns offline drivers
- B) The geo index knows where drivers are, not whether they are free
- C) Redis can't store more than one driver per cell
- D) Status filtering is needed to compute fares

<details><summary>Answer</summary>

**B.** The geo set only tracks position, so on-trip drivers would still show up. `GEOSEARCH` returns any driver in range, not just offline ones.

</details>

**6. What is the main problem with keeping driver locks in each matching instance's memory?**

- A) Instances don't share locks, and a crash can leave a driver locked forever
- B) Memory is too small to hold locks
- C) It makes fare estimates wrong
- D) It needs a Kafka queue to work

<details><summary>Answer</summary>

**A.** There is no coordination between instances and no way to clear a crashed instance's locks. Memory size is not the issue, since locks are tiny.

</details>

**7. Why is a Redis lock with a TTL better than a database status plus an in-memory timer?**

- A) Redis locks never fail
- B) The database cannot store driver status
- C) TTL locks make the lock last forever
- D) The lock expires on its own, so a server crash can't leave it stuck

<details><summary>Answer</summary>

**D.** With the database approach, the timer dies with the server and you need a cleanup cron job. Redis locks can still fail, but they only last 10 seconds, so losing one is minor.

</details>

**8. The lock expires at 10.0 s, the ride is offered to the next driver, and the first driver taps accept at 10.1 s. What prevents a double booking?**

- A) The Redis lock alone
- B) The Notification Service cancels the first offer
- C) A conditional update that sets the driver only if the ride is still `REQUESTED`
- D) The driver app checks the timer locally

<details><summary>Answer</summary>

**C.** The lock coordinates, but the database decides: only one update can match `status = 'REQUESTED'`. The lock alone is not enough because it has already expired and Redis failover can lose locks.

</details>

**9. What happens without a queue when a big event ends and thousands request rides at once?**

- A) Requests can be dropped, and a crashed instance loses everything it was handling
- B) Requests are automatically retried by the API Gateway
- C) Riders get matched faster
- D) The Location Service slows down instead

<details><summary>Answer</summary>

**A.** Without a queue, spikes overwhelm the matching service and in-memory requests are lost on a crash. The gateway does not retry them for us.

</details>

**10. Since the Kafka offset is committed only after a match, what must the matching service do?**

- A) Commit the offset before reading the message
- B) Check the ride is still `REQUESTED` before acting, since a request may be processed twice
- C) Disable partitions to avoid duplicates
- D) Store driver locations in Kafka

<details><summary>Answer</summary>

**B.** Late commits give at-least-once delivery, so duplicates are possible and must be ignored. Committing early would lose requests when an instance crashes.

</details>

**11. For "driver doesn't respond in time", what is the weakness of the delay queue (SQS) solution?**

- A) It cannot delay messages by 10 seconds
- B) It needs Redis to store messages
- C) It loses requests if Redis goes down
- D) Many delayed messages to track, and a race if the driver accepts just as the message fires

<details><summary>Answer</summary>

**D.** Stale delayed messages must be ignored and the accept-vs-timeout race handled. SQS can delay messages, so that is not the problem.

</details>

**12. The interviewer asks how to make matching survive server crashes mid-wait. What is the "great" answer?**

- A) Keep timers in memory and restart quickly
- B) Use vertical scaling for the matching service
- C) Model each ride's matching as a durable workflow in Temporal or Step Functions
- D) Ask the rider to request again

<details><summary>Answer</summary>

**C.** The workflow engine saves progress and timers, so another server resumes it after a crash. In-memory timers are exactly what gets lost.

</details>

**13. Why is "buy bigger machines" considered a bad scaling plan?**

- A) Bigger machines can't run Redis
- B) It is costly, needs downtime, has a hard limit and is a single point of failure
- C) It breaks geo-sharding
- D) It makes location data stale

<details><summary>Answer</summary>

**B.** Vertical scaling hits limits and has no redundancy. Horizontal scaling with geo-sharding is the great option, not something vertical scaling breaks.

</details>

**14. When does a request need to query more than one geo shard?**

- A) When the pickup is near a region border
- B) For every ride request
- C) Only when Redis is down
- D) When the rider uses a different app version

<details><summary>Answer</summary>

**A.** Near a border, nearby drivers may live in the neighbouring shard, so we search both and merge. Querying every shard on every request would defeat sharding.

</details>

**15. Which is a red flag in an Uber interview?**

- A) Using the `fareId` to look up the price on the server
- B) Committing the Kafka offset after a match
- C) Sending `userId`, timestamps or the price in the request body
- D) Removing drivers silent for about 30 seconds

<details><summary>Answer</summary>

**C.** Clients can tamper with those values; the user comes from the JWT, timestamps from the server and price from the stored Fare. Looking up the price via `fareId` is the correct pattern, not a red flag.

</details>

---

## 20. Design a URL Shortener (Bitly) <a id="quiz-url-shortener"></a>

> Notes: [url-shortener-detailed.md](url-shortener/url-shortener-detailed.md) | [url-shortener-recap.md](url-shortener/url-shortener-recap.md) | [Back to index](#index)

### Flashcards

<details><summary><b>1.</b> What are the two core functional requirements of a URL shortener?</summary>

Users can submit a long URL and get a short one back (optionally with a custom alias and an expiration date). Users can visit the short URL and get redirected to the original.

</details>

<details><summary><b>2.</b> Which features are kept out of scope, and why?</summary>

User auth and account management, and click analytics. They add complexity without being part of the core job of shortening and redirecting.

</details>

<details><summary><b>3.</b> What are the four core non-functional requirements?</summary>

Unique short codes, redirects under about 100 ms, high availability (around 99.99%, availability over consistency), and scale to 1B short URLs and 100M daily active users.

</details>

<details><summary><b>4.</b> What is the most important shape of the traffic, and what does it drive?</summary>

It is heavily read-skewed, about 1,000 clicks for every new link. That drives caching, the database choice and splitting reads from writes.

</details>

<details><summary><b>5.</b> How many redirects per second should you plan for on average and at peak?</summary>

About 6k per second on average (100M DAU times 5 clicks a day), and about 600k per second at peak (around 100x).

</details>

<details><summary><b>6.</b> How big is the dataset at 1B URLs?</summary>

About 500 GB (1B rows at roughly 500 bytes each). That fits on one modern database server.

</details>

<details><summary><b>7.</b> What are the two API endpoints?</summary>

`POST /urls` with `long_url`, optional `custom_alias` and optional `expiration_date`, returning `{ short_url }`. And `GET /{short_code}`, which answers with a 302 redirect to the long URL.

</details>

<details><summary><b>8.</b> Why use a 302 redirect instead of a 301?</summary>

Browsers cache a 301 and may skip our server on later clicks. A 302 keeps us in control so edits, expiry and deletes take effect immediately, and every click comes through us for future analytics.

</details>

<details><summary><b>9.</b> What does the redirect service return for an expired link?</summary>

410 Gone. It compares the current time with the stored expiration time before redirecting.

</details>

<details><summary><b>10.</b> Why is "first N characters of the long URL" a bad short code?</summary>

It breaks uniqueness. Every URL that starts with the same N characters maps to the same code, so we cannot tell which one the user meant.

</details>

<details><summary><b>11.</b> Why use base62 instead of base64 for short codes?</summary>

Base62 uses only `a-z`, `A-Z` and `0-9`. Base64 adds `/`, which is a path separator, and `+`, which can turn into a space in query strings.

</details>

<details><summary><b>12.</b> How do you handle collisions when generating codes with a hash?</summary>

Put a UNIQUE constraint on the short code column. If the insert fails, add a random salt and retry, capped at 3 to 5 tries, then fall back or return an error.

</details>

<details><summary><b>13.</b> Why is Redis a good home for the global counter?</summary>

It runs commands one at a time on a single thread, and `INCR` adds one and returns the new value atomically. Two requests at the same moment always get different numbers.

</details>

<details><summary><b>14.</b> How long will 6 base62 characters last?</summary>

About 56 billion codes. One billion in base62 is just `15ftgG`, and 7 characters cover about 3.5 trillion.

</details>

<details><summary><b>15.</b> What is the downside of sequential counter codes, and how do you fix it?</summary>

They are predictable, so an attacker can walk through every link. Scramble the number with a reversible step like XOR with a secret key before encoding, and rate-limit at the gateway.

</details>

<details><summary><b>16.</b> Why make the short code the primary key?</summary>

It gives a B-tree index for O(log n) lookups automatically and also enforces uniqueness, which we wanted anyway.

</details>

<details><summary><b>17.</b> What is the cache-aside pattern for redirects?</summary>

Check the cache first. On a hit, redirect right away. On a miss, read from the database, put the result in the cache, then redirect.

</details>

<details><summary><b>18.</b> What is counter batching?</summary>

Each Write Service instance asks Redis for a block of values (for example `INCRBY url_counter 1000`) and hands them out locally. Uniqueness still holds and Redis sees a thousand times fewer calls.

</details>

<details><summary><b>19.</b> How do you run counters across multiple regions?</summary>

Give each region its own non-overlapping range of numbers, each served by a local Redis. No cross-region coordination is needed for writes.

</details>

<details><summary><b>20.</b> Why not just use a UUID as the short code?</summary>

A UUID is 128 bits, about 22 base62 characters. That defeats the point of a short link.

</details>

### Quiz

**1. Roughly how many writes per second does the system need to handle?**

- A) About 600k
- B) About 1
- C) About 6k
- D) About 100k

<details><summary>Answer</summary>

**B.** About 100k new URLs a day is roughly 1 write per second. 6k and 600k are the average and peak read numbers, not writes.

</details>

**2. You use a hash function like SHA-256 to make codes. What is the main remaining problem?**

- A) Hashes are too slow to compute
- B) Hashes always produce the same code for different URLs
- C) Hashes cannot be base62-encoded
- D) Collisions still happen and get more likely as the table fills up

<details><summary>Answer</summary>

**D.** With n codes taken out of |S| possible, the next code collides with probability n / |S|, so you need a UNIQUE constraint and retries. Hashes are cheap to compute, so speed is not the issue.

</details>

**3. Why does the "great" counter approach not need collision checks?**

- A) Every counter value is used only once, so every encoded code is unique
- B) Redis checks the database for duplicates on every call
- C) The codes are long enough that collisions are statistically impossible
- D) The counter is reset each day

<details><summary>Answer</summary>

**A.** A counter never reuses a number, so base62 of it is always new. It is not about length or probability like hashing; uniqueness is guaranteed by construction.

</details>

**4. You run 20 Write Service instances, each with its own in-memory counter starting at 1. What goes wrong?**

- A) Writes become too slow
- B) Codes become too long
- C) Two instances hand out the same number, so codes clash
- D) Nothing, since the database will sort it out

<details><summary>Answer</summary>

**C.** Separate counters overlap, which is a listed common mistake. The fix is one shared counter in Redis; relying on the database alone just turns every clash into a failed insert.

</details>

**5. Why is adding an index on the short code only a "good" solution, not "great", for fast redirects?**

- A) B-tree lookups are O(n)
- B) Every redirect still hits disk, and ~600k reads per second is too much for one database
- C) Indexes cannot be built on text columns
- D) Indexes break the UNIQUE constraint

<details><summary>Answer</summary>

**B.** Lookups become O(log n) and fast per query, but the problem is volume. B-tree lookups are O(log n), not O(n), so A is wrong.

</details>

**6. The interviewer asks: "A link expires tomorrow. How should its cache entry be set?"**

- A) Give the cache entry a TTL no longer than the link's expiry
- B) Never cache links that have an expiry date
- C) Cache it forever and rely on LRU eviction
- D) Cache it for 30 days to maximise hit rate

<details><summary>Answer</summary>

**A.** The cache entry must expire no later than the link, so we never redirect to a dead link. Relying on LRU alone could keep serving an expired link.

</details>

**7. Roughly how much faster is a memory read than an SSD read?**

- A) About 10 times
- B) About 100,000 times
- C) About the same
- D) About 1,000 times

<details><summary>Answer</summary>

**D.** Memory is ~100 ns and SSD is ~0.1 ms, so about 1,000x. 100,000x is the gap between memory and a spinning HDD.

</details>

**8. Which database should you pick, according to the design?**

- A) Only a distributed NoSQL store can handle 1B rows
- B) A sharded cluster from day one
- C) Almost any (Postgres, MySQL, DynamoDB); pick what you know, Postgres if unsure
- D) An in-memory database only

<details><summary>Answer</summary>

**C.** Reads go to the cache, writes are ~1 per second and data is ~500 GB, so the choice barely matters. Sharding early is called out as wasted effort.

</details>

**9. Why split the Primary Server into a Read Service and a Write Service?**

- A) Reads vastly outnumber writes, so each can be scaled horizontally on its own
- B) Writes need a different programming language
- C) The API Gateway requires exactly two services
- D) It removes the need for a cache

<details><summary>Answer</summary>

**A.** The lopsided traffic means you want many more read instances than write instances. The split does not replace the cache; the Read Service still uses it.

</details>

**10. Redis fails over before the latest counter value was copied, and some numbers get skipped. What do you do?**

- A) Stop all writes until the gap is filled
- B) Nothing; we need unique codes, not a gap-free sequence
- C) Scan the database to reuse the missing numbers
- D) Switch to hashing permanently

<details><summary>Answer</summary>

**B.** Gaps are harmless, and the database UNIQUE constraint is the last line of defence. Reusing numbers (C) adds work and risk for no benefit.

</details>

**11. What is the main trade-off of serving redirects from a CDN or edge functions?**

- A) It makes redirects slower for popular links
- B) It removes the need for a database
- C) It forces you to use 301 redirects
- D) Lower latency in exchange for more cost, harder invalidation and harder debugging

<details><summary>Answer</summary>

**D.** Popular links redirect near the user, but keeping edges correct, paying for traffic and debugging hundreds of locations is harder. It does not force 301; you can set a short cache lifetime at the CDN.

</details>

**12. A custom alias could clash with a code generated later. What is a clean fix?**

- A) Ban custom aliases entirely
- B) Make generated codes longer than 20 characters
- C) Give generated codes a prefix character aliases cannot use, or use separate namespaces
- D) Let the latest write overwrite the earlier one

<details><summary>Answer</summary>

**C.** Keeping the two apart guarantees they never overlap. Overwriting (D) would silently break an existing link.

</details>

**13. The interviewer asks you to add click analytics. What is the best approach?**

- A) Write a counter row to the database before every redirect
- B) Have the Read Service push a small event to a queue like Kafka and aggregate it separately
- C) Switch to 301 so the browser tracks clicks
- D) Count clicks in the cache only

<details><summary>Answer</summary>

**B.** Firing an event keeps the redirect fast while a consumer builds counts. A 301 is the opposite of what you want, because browsers skip our server and we never see the click.

</details>

**14. Which behaviour best signals a Staff+ (E6+) candidate rather than Senior?**

- A) Raising multi-region counter ranges, Redis failover and guessable-code security without being prompted
- B) Proposing one sensible uniqueness method
- C) Suggesting a cache after a nudge
- D) Knowing that 302 is used for redirects

<details><summary>Answer</summary>

**A.** Staff+ looks past the textbook answer to production concerns unprompted. B, C and D are mid-level expectations.

</details>

**15. With a hash approach, why might you mix a secret salt into the hash (an HMAC)?**

- A) To make the hash compute faster
- B) To make codes shorter
- C) To allow several codes per URL and stop codes from being guessable
- D) To remove the need for a UNIQUE constraint

<details><summary>Answer</summary>

**C.** A plain hash is deterministic, so the same URL always gives the same code and anyone can compute it. Salting does not remove collisions, so you still need the UNIQUE constraint and retries.

</details>

---

## 21. Design YouTube <a id="quiz-youtube"></a>

> Notes: [youtube-detailed.md](youtube/youtube-detailed.md) | [youtube-recap.md](youtube/youtube-recap.md) | [Back to index](#index)

### Flashcards

<details><summary><b>1.</b> What are the two core functional requirements for YouTube in this design?</summary>

Users can upload videos, and users can watch (stream) videos. Search, comments, recommendations, view counts, channels and subscriptions are out of scope.

</details>

<details><summary><b>2.</b> What are the five core non-functional requirements?</summary>

High availability (over consistency), support for very large videos (tens of GB), low-latency streaming even on poor connections, scale to ~1M uploads and ~100M views a day, and resumable uploads.

</details>

<details><summary><b>3.</b> Why is availability preferred over consistency here?</summary>

If a new video shows up a few seconds late for some viewers, nobody minds. Staying up and serving videos matters more than everyone seeing the exact same state at once.

</details>

<details><summary><b>4.</b> Roughly how many uploads and views per second do 1M uploads and 100M views a day mean?</summary>

About 12 uploads per second and about 1,200 views per second on average. Reads outnumber writes roughly 100 to 1.

</details>

<details><summary><b>5.</b> What is the difference between a codec and a container?</summary>

The codec (H.264, VP9, AV1) decides how the video is compressed. The container (MP4, WebM) decides how video, audio and metadata are packaged into one file.

</details>

<details><summary><b>6.</b> What is the difference between a primary manifest and a media manifest?</summary>

The primary manifest lists every available version of the video, like 1080p, 720p and 480p. Each version has a media manifest that lists the URLs of its short segments.

</details>

<details><summary><b>7.</b> What are the three core entities?</summary>

User, Video (the actual video data), and VideoMetadata (uploader, name, description, status, chunks, and links to where the video files live).

</details>

<details><summary><b>8.</b> What is a presigned URL and why do we use it?</summary>

It is a temporary, signed link that lets the client write one specific object to S3 without AWS credentials. It keeps gigabyte uploads off our own API servers.

</details>

<details><summary><b>9.</b> Why is `videoId` the partition key for the metadata DB?</summary>

We only ever look up one video at a time, so point lookups by `videoId` are the only access pattern. Partitioning by it also spreads videos evenly across nodes.

</details>

<details><summary><b>10.</b> What does `GET /videos/{videoId}` return in the final design?</summary>

Only the VideoMetadata, which contains the manifest URL. The video bytes themselves come from S3 through the CDN.

</details>

<details><summary><b>11.</b> What is adaptive bitrate streaming (ABR)?</summary>

The player switches quality segment by segment based on current network speed. It needs segments stored in several formats and a manifest that lists them.

</details>

<details><summary><b>12.</b> What triggers the Video Processing Service to start?</summary>

An S3 event notification. With multipart upload, S3 fires one `ObjectCreated:CompleteMultipartUpload` event when the client calls CompleteMultipartUpload.

</details>

<details><summary><b>13.</b> What are the steps of the processing pipeline, in order?</summary>

Split the original into segments (e.g. with ffmpeg), transcode each segment into every format in parallel along with audio and transcript work, build the manifests, then mark the upload as done.

</details>

<details><summary><b>14.</b> Why is the processing pipeline called a DAG?</summary>

Work fans out after splitting, every segment is processed independently, then it fans back in to build manifests, with no loops. That is a directed acyclic graph.

</details>

<details><summary><b>15.</b> Which pipeline step is the most expensive, and what does that imply?</summary>

Transcoding, because it is CPU-heavy. We want as many machines and cores as possible working on segments in parallel.

</details>

<details><summary><b>16.</b> Why do workers pass S3 URLs instead of files?</summary>

Intermediate files like segments and audio tracks are large. Storing them in S3 and passing URLs avoids moving big files between workers directly.

</details>

<details><summary><b>17.</b> How does the system know which chunks of an upload are already done?</summary>

VideoMetadata has a `chunks` list with a fingerprint and status per chunk. The client reports each part's ETag from S3, the backend verifies it and marks the chunk Uploaded.

</details>

<details><summary><b>18.</b> Why can't the Upload Monitor alone track per-chunk progress from S3 events?</summary>

S3 doesn't send an event for each individual part of a multipart upload, only one when the whole object is complete. Per-chunk progress comes from the client reporting ETags.

</details>

<details><summary><b>19.</b> What two fixes come out of the scaling deep dive?</summary>

An LRU metadata cache (partitioned by `videoId`) plus more Cassandra replicas for hot videos, and a CDN in front of S3 caching segments and manifests for distant viewers.

</details>

<details><summary><b>20.</b> Why must processing steps write to predictable S3 keys?</summary>

The orchestrator retries failed tasks. A predictable key like `videoId/720p/seg_0042.ts` makes a retry overwrite the same file, so steps are idempotent.

</details>

### Quiz

**1. Where should the client send the raw video bytes during upload?**

- A) To the Video Service, which streams them to S3
- B) Directly to S3 using a presigned URL
- C) To the API Gateway, which buffers them in memory
- D) To the Cassandra metadata DB as a blob

<details><summary>Answer</summary>

**B.** Big files should never go through our own servers; the client uploads straight to S3 with a presigned URL. Routing through the Video Service (A) wastes bandwidth and server capacity on gigabytes of data.

</details>

**2. In the "what do we store" options, why is "convert the video into several formats, one file each" only a good (not great) solution?**

- A) It doesn't support enough devices
- B) S3 can't store more than one file per video
- C) It requires a relational database
- D) Each format is one big file, so the player can't fetch small parts

<details><summary>Answer</summary>

**D.** Good streaming needs small pieces, and one big file per format gives the player no clean way to fetch part of it. Device support (A) is actually what this option fixes compared to storing the raw file.

</details>

**3. What is the great solution for what to store after upload?**

- A) Split into short segments first, then convert each segment into every format
- B) Convert into every format first, then compress the files
- C) Keep the raw upload and transcode on demand when a viewer requests it
- D) Store only the highest quality version and let the player downscale

<details><summary>Answer</summary>

**A.** Splitting first and converting each segment lets the player fetch small pieces in whichever format suits it at that moment. Keeping one high-quality version (D) forces slow connections to download huge segments and buffer.

</details>

**4. A 10 GB video on a 100 Mbps connection takes over 13 minutes to download. Which watch option does this number argue against?**

- A) Adaptive bitrate streaming
- B) Fetching segments one at a time in a fixed format
- C) Downloading the whole file, then playing
- D) Serving segments from a CDN

<details><summary>Answer</summary>

**C.** Download-then-play makes the user wait for the whole file and a network blip near the end loses all progress. Fixed-format segments (B) start playing within seconds, so the number doesn't argue against it.

</details>

**5. A user starts watching at 1080p with fixed-format segment streaming, then walks into a lift and the video buffers. Which change fixes this?**

- A) Adaptive bitrate streaming, switching to lower-quality segments when the network slows
- B) Making segments longer so fewer requests are needed
- C) Downloading the whole file in advance
- D) Raising Cassandra's replication factor

<details><summary>Answer</summary>

**A.** ABR lets the player switch quality segment by segment based on current network speed. Cassandra replication (D) helps hot metadata reads, not segment download speed.

</details>

**6. The interviewer asks, "Why not just download the file in 5 MB byte-range chunks instead of real segments?" What is the best answer?**

- A) Byte ranges are not supported by HTTP
- B) S3 charges more for byte-range requests
- C) 5 MB chunks are too small for a CDN to cache
- D) Many formats aren't playable from an arbitrary byte range, while real segments each play on their own

<details><summary>Answer</summary>

**D.** Only some formats happen to be playable from any byte range; real segments starting on keyframes are independently playable and lead naturally to ABR. HTTP does support byte ranges (A), so that's not the reason.

</details>

**7. Which database does the design pick for VideoMetadata, and why?**

- A) PostgreSQL, because we need ACID transactions per video
- B) Cassandra, because it partitions horizontally, is highly available, and we only do point lookups by `videoId`
- C) Redis, because metadata must live in memory only
- D) S3, because metadata is just another file

<details><summary>Answer</summary>

**B.** About 365M rows a year with single-key reads and availability over consistency fits Cassandra well. ACID per entity (A) is the Ticketmaster reason for a sharded relational DB, which this problem doesn't need (though sharded PostgreSQL could also work).

</details>

**8. What happens right after the original video is split into segments in the processing DAG?**

- A) Manifests are built
- B) The video is marked as done
- C) Transcoding, audio processing and transcript generation run in parallel
- D) The client is asked to upload again

<details><summary>Answer</summary>

**C.** After splitting, every segment is independent, so transcoding and other work fan out across workers in parallel. Manifests (A) can only be built after that work fans back in.

</details>

**9. The interviewer asks how you would run the processing DAG reliably. What do you propose?**

- A) A cron job on one large machine that runs each step in sequence
- B) Have the client run ffmpeg and upload finished segments
- C) Put all steps in the Video Service request handler
- D) Use an orchestrator like Temporal that schedules tasks to workers and retries failures

<details><summary>Answer</summary>

**D.** An orchestrator builds the task graph, hands work to workers at the right time and retries failures. Running steps in sequence on one machine (A) is a listed common mistake because transcoding should run in parallel.

</details>

**10. A transcoding worker crashes halfway through a segment. What happens in the design?**

- A) The orchestrator retries the task on another worker, and the predictable S3 key means the retry just overwrites partial output
- B) The whole upload is lost and the user must upload again
- C) The video is marked READY with that segment missing
- D) The CDN fills in the missing segment from another video

<details><summary>Answer</summary>

**A.** Idempotent steps writing to fixed keys make retries safe, and the video stays PROCESSING until the DAG finishes. Losing the whole upload (B) doesn't happen because the original stays in S3.

</details>

**11. For resumable uploads, roughly what chunk size does the client split the file into?**

- A) A few seconds of video each
- B) About 1 KB each
- C) About 5–10 MB each
- D) About 1 GB each

<details><summary>Answer</summary>

**C.** Upload chunks are about 5–10 MB with a fingerprint each. "A few seconds" (A) describes playback segments produced by the pipeline, not upload chunks.

</details>

**12. An upload drops at 80%. How does the client resume?**

- A) It restarts from zero, since S3 discards partial multipart uploads immediately
- B) It fetches VideoMetadata, sees which chunks are marked Uploaded, and sends only the rest
- C) It asks the CDN for the parts it already sent
- D) It waits for the Upload Monitor to re-upload the missing parts

<details><summary>Answer</summary>

**B.** The `chunks` list records which parts are done, so the client skips them. S3 keeps uploaded parts until completion or cleanup (A is wrong), and S3's `ListParts` can even serve as a backup source of truth.

</details>

**13. One viral video's metadata row is overloading a few Cassandra nodes. What is the main fix?**

- A) Put a distributed LRU cache, partitioned by `videoId`, in front of the DB and raise replication
- B) Repartition the DB by uploader id
- C) Move metadata into S3
- D) Add more Video Service instances

<details><summary>Answer</summary>

**A.** The cache serves popular videos from memory and extra replicas let several nodes serve the hot row. Adding Video Service instances (D) helps the stateless tier but does nothing for the hot DB partition.

</details>

**14. Viewers far from the S3 region see slow starts and buffering. What should the CDN cache?**

- A) Only the VideoMetadata rows
- B) Only the original uploaded file
- C) Only the primary manifest
- D) Both segments and manifests

<details><summary>Answer</summary>

**D.** If segments and manifests are both in the CDN, playback never touches our backend after the first metadata call. Caching only the manifest (C) still forces every segment fetch back to the distant S3 region.

</details>

**15. Which balance of breadth and depth is expected from a Senior (E5) candidate?**

- A) About 80% breadth, 20% depth, with the interviewer driving the deep dives
- B) About 20% breadth, 80% depth, skipping the high-level design
- C) About 60% breadth, 40% depth, moving fast to go deep on video processing and resumable uploads
- D) About 40% breadth, 60% depth, steering the discussion as a peer

<details><summary>Answer</summary>

**C.** Seniors move quickly through the high-level design to spend time on the pipeline and multipart upload. Option D describes Staff+, and A describes Mid-level.

</details>
