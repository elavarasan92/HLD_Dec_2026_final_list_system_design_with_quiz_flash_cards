# Design a Multi-Tenant SaaS Platform: Quiz & Flashcards

> Test yourself on [14-multi-tenant-saas-detailed.md](14-multi-tenant-saas-detailed.md). Click each item to reveal the answer.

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
