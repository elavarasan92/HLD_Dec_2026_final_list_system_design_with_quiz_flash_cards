# Design a Multi-Tenant SaaS Platform: Quick Recap

> A 5-minute refresher. Full walkthrough: [14-multi-tenant-saas-detailed.md](14-multi-tenant-saas-detailed.md). There is no Hello Interview breakdown for this topic. Based on the [AWS SaaS Lens](https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/saas-lens.html), [SaaS Tenant Isolation Strategies](https://docs.aws.amazon.com/whitepapers/latest/saas-tenant-isolation-strategies/saas-tenant-isolation-strategies.html), [SaaS Architecture Fundamentals](https://docs.aws.amazon.com/whitepapers/latest/saas-architecture-fundamentals/saas-architecture-fundamentals.html), the Azure [multitenant guidance](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/overview) and [tenancy models](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/considerations/tenancy-models), the [Noisy Neighbor antipattern](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/noisy-neighbor/noisy-neighbor), [PostgreSQL row security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) and [shuffle sharding](https://aws.amazon.com/builders-library/workload-isolation-using-shuffle-sharding/).

## The story in 30 seconds

Each customer company is a **tenant**. Signup creates a row in the **tenant catalog** and an admin user whose token carries a **`tenant_id`**. Every request goes through the **gateway**, which reads the tenant from the signed **JWT** (never from the request), looks the tenant up in the catalog, applies **per-tenant rate limits**, and routes to the tenant's home. Small tenants share a **pool** (shared tables, `tenant_id` on every row, **row-level security**). Enterprise tenants can get a **silo** (their own database or stack). Usage events flow through **Kafka** into hourly totals that drive **quotas and billing**. Schema changes roll out in **waves**.

## Requirements

**Functional.**

1. A new customer can sign up and get a working tenant with an admin who can invite users.
2. Tenant users can sign in and use the product, and only see their own tenant's data.
3. Tenant admins can change settings, and we can toggle features per tenant or plan.
4. The platform measures usage per tenant and bills by plan (free, standard, enterprise).

*Out of scope:* SSO and SCIM details, plugins, white-labelling, the product features themselves.

**Non-functional.** The system should:

1. Guarantee tenant isolation: no cross-tenant access, even with a bug in our code.
2. Be fair: one noisy tenant can't slow down the others.
3. Scale cost-efficiently to ~100k tenants. A free tenant costs close to nothing.
4. Be easy to run at fleet scale: instant self-serve onboarding, zero-downtime migrations.

*Out of scope:* full compliance programme, multi-region DR, general monitoring, CI/CD.

## Numbers worth remembering

- **100k tenants**: ~95k free or tiny, ~5k standard, a few hundred enterprise. **10M users**, **~50k requests per second** at peak.
- The **top 1% of tenants can be 40%+ of traffic**. One whale might send 2,500 requests per second.
- **A database per tenant for everyone is ~$2.5M a month** (100k × ~$25), mostly idle. That's why the pool exists.
- Up to **50k usage events per second**. Total them, don't write each one to a billing table.

## Entities and API

**Tenant**, **User**, **Plan**, **TenantConfig**, **UsageRecord**, business data with `tenant_id`, plus the **tenant catalog** (plan, status, cell, shard, region).

```text
POST  /tenants             { companyName, adminEmail, plan }  -> Tenant
POST  /auth/token          { email, password }                -> { accessToken }
GET   /projects                                               -> Project[]
POST  /tenants/me/users    { email, role }                    -> User
PATCH /tenants/me/config   { key, value }                     -> TenantConfig
GET   /tenants/me/usage                                       -> UsageSummary
```

Never trust the client for the tenant. It comes from the signed token only. `me` means "the tenant in my token".

## High-level design, step by step

1. **Onboarding.** The Onboarding Service creates the tenant in the catalog as *provisioning*, creates the admin user in the identity provider with the `tenant_id`, creates a Stripe customer, then marks the tenant *active*. Every step can be retried safely.
2. **Tenant context.** The identity provider issues a JWT with a `tenant_id` claim. The gateway checks it, looks up the tenant in the catalog (cached), and passes tenant context to the App Service, which scopes every query by `tenant_id`.
3. **Config and flags.** A Tenant Config Service layers platform defaults, plan defaults and tenant overrides, cached per tenant. Code checks flags with the tenant as input.
4. **Metering and billing.** The gateway and services publish usage events to Kafka. A Metering Service totals them per tenant and hour. A Billing Service applies pricing and reports to Stripe.

## Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UC["User Client<br/>(Web/Mobile)"]
    AC["Admin Client<br/>(Web)"]
    IDP["Identity Provider<br/>- JWT with tenant_id"]
    GW["API Gateway & Tenant Router<br/>- Validates JWT<br/>- Tenant context<br/>- Per-tenant rate limits<br/>- Routes to cell or silo"]
    RL[("Rate Limit Store<br/>- Redis<br/>- Bucket per tenant")]
    CAT[("Tenant Catalog<br/>- plan, status<br/>- cell, shard, region")]
    OS["Onboarding Service<br/>- Durable workflow"]
    CFG["Tenant Config Service<br/>- Settings and flags"]
    subgraph POOL["Pool Cell (free and standard)"]
        PAPP["App Service<br/>- Shared by many tenants"]
        PDB[("Shared DB shards<br/>- tenant_id on every row<br/>- Row-level security")]
    end
    subgraph SILO["Enterprise Silo"]
        SAPP["App Service<br/>- One tenant"]
        SDB[("Dedicated DB")]
    end
    UQ[["Usage Queue<br/>(Kafka)"]]
    MS["Metering Service<br/>- Hourly totals"]
    BS["Billing Service"]
    BILL["Billing Provider<br/>(Stripe)"]
    MO["Migration Orchestrator<br/>- Waves"]
    UC -->|"sign in"| IDP
    UC --> GW
    AC --> GW
    GW --> RL
    GW -->|"cached lookup"| CAT
    GW -->|"createTenant()"| OS
    GW -->|"updateConfig()"| CFG
    GW -->|"pool tenant"| PAPP
    GW -->|"silo tenant"| SAPP
    OS --> CAT
    OS --> IDP
    PAPP --> PDB
    SAPP --> SDB
    PAPP --> CFG
    PAPP -->|"usage events"| UQ
    SAPP -->|"usage events"| UQ
    UQ --> MS
    MS --> BS
    BS --> BILL
    MO -.->|"migrate in waves"| PDB
    MO -.->|"migrate in waves"| SDB
```

## Deep dives: bad, good, great

**1. Silo, pool or bridge?**
- *Bad:* a database per tenant for everyone. Isolation is easy, but cost, connections and migrations explode at 100k tenants.
- *Good:* shared tables with `tenant_id` (pool). Cheap and instant, but isolation depends on code, and one whale affects the whole shard.
- *Great:* **tiered**. Pool for free and standard, silo for enterprise, shared platform services for all. Same code everywhere, the catalog decides where each tenant lives. Silo onboarding runs as a durable workflow.

**2. Preventing cross-tenant leaks.**
- *Bad:* trust every developer to write `WHERE tenant_id = ?`.
- *Good:* a tenant-aware data layer that adds the filter automatically, with the tenant taken only from the token.
- *Great:* **defence in depth**. PostgreSQL row-level security with `SET LOCAL app.tenant_id` per transaction, tenant-scoped credentials for object storage, the tenant in every cache key and message, and automated cross-tenant access tests.

**3. Noisy neighbours.**
- *Bad:* one global rate limit. Everyone gets throttled because of one tenant.
- *Good:* **per-tenant token buckets** in Redis, limits from the plan, plus daily quotas.
- *Great:* fairness on every shared resource: fair job scheduling, per-tenant concurrency caps, statement timeouts, moving whales to their own shard, cell or silo. *(extra)* Shuffle sharding limits how many tenants one bad actor can hurt.

**4. Routing and sharding.**
- *Bad:* `hash(tenant_id) % N`. Adding a shard moves everyone, and you can't move one tenant.
- *Good:* consistent hashing. Less movement, still no control.
- *Great:* **tenant catalog as a directory** of cell, shard and region, cached at the gateway. Keys start with `tenant_id`, so a tenant lives on one shard. Cache keys are tenant-prefixed.

**5. Migrations across many databases.**
- *Bad:* migrate on app startup, everywhere at once.
- *Good:* an orchestrator that migrates in batches and records each database's schema version.
- *Great:* **expand and contract** so code supports schema N and N-1, rolled out in **waves** (internal, canary cell, pool cells, silos) that stop automatically on errors.

**6. Metering and billing.**
- *Bad:* a database counter update on every request.
- *Good:* usage events through Kafka, totalled by a Metering Service.
- *Great:* dedupe by `eventId`, hourly totals with a grace period for late events, idempotent reports to Stripe, daily reconciliation. Quotas use fast counters, bills use closed totals.

## Things worth saying out loud

- "The tenant comes from the signed token. Never from the URL or body."
- "The token says who you are. The catalog says where you live and what you're allowed."
- "I'd pick the isolation model per tier: pool for the long tail, silo for enterprise. Same code, different deployment."
- "Row-level security means a forgotten WHERE clause doesn't become a data leak."
- "A global rate limit punishes everyone for one tenant. Limits have to be per tenant."
- "Every key starts with tenant_id, so a tenant always lives on one shard and is easy to move, export or delete."
- "Schema changes must be backwards compatible, because tenants migrate at different times."

## Quick follow-up answers

| Question | Short answer |
|---|---|
| Pool tenant upgrades to a silo? | Build the silo, copy rows by `tenant_id`, sync with change data capture, pause writes, flip the catalog |
| Tenant leaves? | Block it, offer export, delete by `tenant_id` everywhere. *(extra)* Per-tenant keys allow crypto-shredding |
| EU data in the EU? | `region` in the catalog, place the tenant in an EU cell |
| Support needs to see data? | Audited break-glass access, short-lived and scoped to one tenant |
| Restore one pooled tenant? | Restore the backup elsewhere, copy back that tenant's rows |
| User in several tenants? | One token per tenant. Switching tenant means a new token |

## What's expected at each level

- **Mid-level:** tenant from the token, shared tables with `tenant_id`, per-tenant rate limits, and knowing why a database per tenant is expensive.
- **Senior:** a quick high-level design, then deep on at least two of: tiered isolation, row-level security and defence in depth, noisy neighbours, catalog-based routing.
- **Staff+:** deep on three or more, plus migrations in waves, moving tenants between pool and silo, cells, metering correctness and offboarding, all tied back to cost and contracts.

## Red flags

Trusting a tenant id from the client. One isolation model for everyone. A database per tenant with no cost maths. No database-level safety net for isolation. Cache keys without the tenant. Only a global rate limit. Hash-mod sharding. Migrating every tenant at once.

<!-- QUIZ-START -->

---

## Quiz & Flashcards <a id="quiz-and-flashcards"></a>

> Also available as a separate file: [14-multi-tenant-saas-quiz.md](14-multi-tenant-saas-quiz.md). All topics together: [00-all-topics-quiz.md](00-all-topics-quiz.md). Click each item to reveal the answer.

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

<!-- QUIZ-END -->
