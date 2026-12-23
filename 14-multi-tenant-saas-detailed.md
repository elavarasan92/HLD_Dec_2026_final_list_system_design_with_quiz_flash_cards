# Design a Multi-Tenant SaaS Platform

> There is no Hello Interview breakdown for this topic. This walkthrough is put together from well-known industry material: the [AWS SaaS Lens](https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/saas-lens.html), the AWS whitepapers [SaaS Tenant Isolation Strategies](https://docs.aws.amazon.com/whitepapers/latest/saas-tenant-isolation-strategies/saas-tenant-isolation-strategies.html) and [SaaS Architecture Fundamentals](https://docs.aws.amazon.com/whitepapers/latest/saas-architecture-fundamentals/saas-architecture-fundamentals.html), the Azure Architecture Center [multitenant guidance](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/overview) and [tenancy models](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/considerations/tenancy-models), the Azure [Noisy Neighbor antipattern](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/noisy-neighbor/noisy-neighbor), the PostgreSQL [Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) docs and the AWS Builders' Library article on [shuffle sharding](https://aws.amazon.com/builders-library/workload-isolation-using-shuffle-sharding/). Short version: [14-multi-tenant-saas-recap.md](14-multi-tenant-saas-recap.md).
>
> Sections marked *(extra)* are advanced or staff-level bonus material.

**Difficulty:** Hard

---

## Understanding the Problem

**What is a multi-tenant SaaS platform?** It's one product, run by us, that many customer companies use at the same time. Think Slack, Jira, Salesforce or Shopify. Each customer company is a **tenant**. A tenant has its own users, its own data and its own settings, and it should feel like it has the product to itself. Behind the scenes, we share as much infrastructure as we safely can, because that's what makes SaaS cheap to run.

To keep it concrete, we'll pretend the product is a project-tracking tool. The product itself doesn't matter much. The interview is about the platform around it: how tenants get created, how every request knows which tenant it belongs to, how we keep their data apart, and how we stop one big customer from hurting everyone else.

Three kinds of people use the system: **tenant users** (people doing their work), **tenant admins** (people managing their company's account) and **our own operators** (the SaaS provider).

### Functional Requirements

**Core requirements**

1. A new customer should be able to sign up and get a working tenant (onboarding), with an admin user who can invite others.
2. Tenant users should be able to sign in and use the product, and only ever see their own tenant's data.
3. Tenant admins should be able to change settings for their tenant, and we should be able to turn features on or off per tenant or per plan (feature flags).
4. The platform should measure what each tenant uses and bill them for it, based on their plan (free, standard, enterprise).

**Below the line (out of scope)**

- Single sign-on (SAML/OIDC) and user provisioning from the customer's directory (SCIM). We'll assume an identity provider handles this.
- A marketplace or plugin system where tenants run their own code.
- White-labelling and custom domains per tenant.
- The actual product features (boards, tickets, comments).

Good clarifying questions to ask up front:

- Is a tenant a company (B2B) or a single person (B2C)? Assume B2B. Users belong to exactly one tenant at a time.
- How many tenants, and how uneven are they? Assume lots of tiny ones and a few huge ones. That shape drives almost every decision.
- Do some customers need their own dedicated infrastructure for compliance? Yes, enterprise customers will ask for it.
- Do we need data residency (EU data stays in the EU)? Nice to have. We'll touch on it in follow-ups.

### Non-Functional Requirements

**Core requirements**

1. The system should guarantee **tenant isolation**. One tenant must never be able to read or change another tenant's data, even if there's a bug in our code.
2. The system should give **fair performance**. One busy tenant (a "noisy neighbour") must not slow everyone else down.
3. The system should **scale cost-efficiently** to around 100k tenants. A free tenant that logs in once a month should cost us close to nothing.
4. The system should be **easy to operate at fleet scale**. Onboarding takes under a minute for self-serve tenants, and we can roll out a schema change to every tenant without downtime.

**Below the line (out of scope)**

- Full GDPR and compliance programme (we'll touch on deletion and residency only).
- Disaster recovery across regions.
- General monitoring and alerting (beyond per-tenant metrics).
- CI/CD for the product code.

One nuance worth saying out loud: isolation is the one requirement we never trade away. We'll happily accept slightly stale config or usage numbers that are a minute behind. We will not accept one customer seeing another customer's data, ever. A single leak can end a SaaS business.

### Back-of-the-envelope numbers

We don't need precision. We need to find what shapes the design.

- **100k tenants**. Roughly 95k are free or tiny, about 5k are paying standard customers, and a couple of hundred are enterprise.
- **10 million users** in total, with about **50k requests per second** at peak.
- Load is very uneven. The top 1% of tenants can create 40% or more of the traffic. A single big tenant might send **2,500 requests per second** by itself.
- If every tenant got its own small managed database at about $25 a month, 100k databases would cost around **$2.5M a month**, and almost all of them would sit idle. That alone rules out "a database per tenant" for everyone.
- If every API call is something we meter, that's up to **50k usage events per second**. We can't write each one straight into a billing table.

So we have two very different populations: a long tail of small tenants where cost matters most, and a few whales where isolation and performance matter most. A good design treats them differently.

---

## The Set Up

### Planning the Approach

We'll build the design one functional requirement at a time: onboarding, then the request path with tenant context, then config and flags, then metering and billing. Once the basic flow works, we'll use the non-functional requirements (isolation, fairness, cost, operability) to choose the deep dives.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

### Core Entities

1. **Tenant**: one customer company. Name, plan (tier), status, and where its data lives.
2. **User**: a person who belongs to a tenant. Email, roles, and the tenant they belong to.
3. **Plan**: a tier such as free, standard or enterprise. It sets limits (requests per second, seats, storage) and which features are included.
4. **TenantConfig**: settings and feature flags for one tenant, layered on top of the plan's defaults.
5. **UsageRecord**: how much of something a tenant used in a time window, for example "acme used 1.2M API calls on 23 Dec between 14:00 and 15:00".
6. **Business data** (Project, Task, and so on): every row carries a `tenant_id`.

We also need one platform-level record that's easy to forget: the **tenant catalog**. It's the single source of truth that says, for each tenant, which plan they're on, whether they're active, and which database or deployment holds their data. Almost every component reads it.

#### Data model

```text
tenants        (id, name, plan, status: PROVISIONING | ACTIVE | SUSPENDED | DELETED,
                deployment: POOL | SILO, cell_id, db_shard, region, created_at)
users          (id, tenant_id, email, roles, status)
plans          (id, name, rps_limit, seat_limit, storage_gb, features)
tenant_config  (tenant_id, key, value, updated_at)
usage_hourly   (tenant_id, metric, hour, quantity)          -- PK (tenant_id, metric, hour)
projects       (tenant_id, id, name, ...)                   -- PK (tenant_id, id)
tasks          (tenant_id, id, project_id, title, ...)      -- PK (tenant_id, id)
```

A few details that pay off later:

- Every business table starts its primary key with `tenant_id`. Queries for one tenant stay on one index range, and we can later shard by `tenant_id` without redesigning anything.
- `tenants.deployment` and `cell_id` tell the router where to send each request (see Deep Dives 1 and 4).
- `usage_hourly` stores totals per hour, not one row per event.

### API

**Sign up a new tenant.** This is public, so it's rate-limited hard and protected against bots.

```text
POST /tenants -> Tenant
Body: { companyName, adminEmail, plan }
```

**Sign in.** The identity provider returns a token. We'll look at what's inside it in a moment.

```text
POST /auth/token -> { accessToken }
Body: { email, password }   (or an SSO redirect)
```

**Use the product.** Notice that there is no tenant id in the URL or body.

```text
GET  /projects            -> Project[]
POST /projects            -> Project
Body: { name }
```

**Manage the tenant.** Admin-only. `me` means "the tenant in my token".

```text
POST  /tenants/me/users    -> User          Body: { email, role }
PATCH /tenants/me/config   -> TenantConfig  Body: { key, value }
GET   /tenants/me/usage    -> UsageSummary
```

> **Never take the tenant id from the client.** The biggest red flag in this problem is an API like `GET /tenants/{tenantId}/projects` where the server trusts the path. Anyone can change the number. The tenant comes from the signed token, and only from there. If you do put the tenant in the URL for readability, the server must check it matches the token and reject it if not.

---

## High-Level Design

### 1) A new customer can sign up and get a working tenant

Onboarding is the front door of every SaaS business. For a self-serve free or standard customer, it should take seconds and need zero humans.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    AC["Admin Client<br/>(Web)"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    OS["Onboarding Service<br/>- Creates tenants<br/>- Runs provisioning steps"]
    IDP["Identity Provider<br/>(Cognito, Auth0, Entra ID)<br/>- Users and passwords<br/>- Issues tokens"]
    BILL["Billing Provider<br/>(Stripe)"]
    CAT[("Tenant Catalog<br/>- id<br/>- name<br/>- plan<br/>- status<br/>- deployment")]
    AC --> GW
    GW -->|"createTenant()"| OS
    OS -->|"insert tenant"| CAT
    OS -->|"create admin user<br/>with tenant_id"| IDP
    OS -->|"create customer"| BILL
```

The components we need:

1. **Admin Client**: the web app where a customer signs up.
2. **API Gateway**: the front door. Routing, authentication and rate limiting.
3. **Onboarding Service**: owns the steps to create a tenant.
4. **Tenant Catalog**: a small, important database of every tenant, its plan, its status and where its data lives.
5. **Identity Provider**: a managed service like Amazon Cognito, Auth0 or Microsoft Entra ID. It stores users and issues tokens. Building our own login system is rarely worth it.
6. **Billing Provider**: something like Stripe, which handles invoices and card payments.

How it works:

1. The customer fills in the signup form. The client calls `POST /tenants`.
2. The gateway rate-limits by IP and checks a captcha, then forwards to the Onboarding Service.
3. The Onboarding Service creates a tenant row in the catalog with status **PROVISIONING** and a new `tenant_id`.
4. It creates the admin user in the identity provider and stores the `tenant_id` on that user.
5. It creates a customer record in the billing provider.
6. For a free or standard tenant, data goes into the shared pool, so there's nothing else to build. It marks the tenant **ACTIVE** and emails the admin.

Each step must be safe to retry. If the billing call fails, we retry it without creating a second tenant or a second admin user. We'll make this a proper workflow when we look at enterprise tenants, whose onboarding means creating real infrastructure.

### 2) Users sign in and use the product, seeing only their own data

This is the heart of the problem. Every request needs to carry **tenant context**: who the tenant is, what plan they're on, and where their data lives.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UC["User Client<br/>(Web/Mobile)"]
    IDP["Identity Provider<br/>- Issues JWT with<br/>tenant_id claim"]
    GW["API Gateway & Load Balancer<br/>- Validates JWT<br/>- Extracts tenant_id<br/>- Adds tenant context"]
    CAT[("Tenant Catalog<br/>- plan<br/>- status<br/>- deployment")]
    APP["App Service<br/>- Handles product features<br/>- Scopes every query<br/>by tenant_id"]
    subgraph DB["Shared App DB (PostgreSQL)"]
        PROJ["Project<br/>- tenant_id<br/>- id<br/>- name"]
        TASK["Task<br/>- tenant_id<br/>- id<br/>- title"]
    end
    UC -->|"sign in"| IDP
    IDP -.->|"JWT"| UC
    UC -->|"request + JWT"| GW
    GW -->|"lookup tenant (cached)"| CAT
    GW -->|"getProjects()"| APP
    APP --> DB
```

A **JWT** (JSON Web Token) is a small signed piece of JSON. The identity provider signs it, so nobody can change what's inside without breaking the signature. We add the tenant as a custom claim:

```json
{
  "sub": "user_8812",
  "tenant_id": "t_acme",
  "roles": ["member"],
  "iss": "https://auth.example.com",
  "exp": 1798000000
}
```

How it works:

1. The user signs in with the identity provider and gets a JWT containing their `tenant_id`.
2. The client sends every request with the JWT in the `Authorization` header.
3. The gateway checks the signature and expiry, then reads `tenant_id` from the token.
4. It looks up the tenant in the catalog (cached for a few seconds) to check it's **ACTIVE** and to find its plan and where its data lives.
5. It forwards the request to the App Service with the tenant context attached, for example as a trusted internal header that outside callers can't set.
6. The App Service puts the tenant context in request scope (a request-local variable) and every database query filters on that `tenant_id`.
7. The shared database stores all tenants' rows side by side, separated by the `tenant_id` column.

We keep the plan out of the token on purpose. If a tenant upgrades, we want it to take effect in seconds, not when the token expires. The token says *who* you are. The catalog says *what you're allowed*.

### 3) Tenant admins can change settings, and we can toggle features per tenant

Tenants want different things: a custom logo, a different session timeout, a beta feature. We also want to roll out new features to a few tenants first, and keep some features for paid plans only.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    AC["Admin Client<br/>(Web)"]
    UC["User Client<br/>(Web/Mobile)"]
    GW["API Gateway & Load Balancer<br/>- Validates JWT<br/>- Adds tenant context"]
    APP["App Service<br/>- Handles product features<br/>- Checks flags before<br/>using a feature"]
    CFG["Tenant Config Service<br/>- Settings per tenant<br/>- Feature flags<br/>- Plan defaults"]
    CC[("Config Cache<br/>- Redis<br/>- Key per tenant")]
    CDB[("Config DB<br/>- tenant_id<br/>- key<br/>- value")]
    AC --> GW
    UC --> GW
    GW -->|"updateConfig()"| CFG
    GW -->|"getProjects()"| APP
    APP -->|"getConfig(tenant)"| CFG
    CFG --> CC
    CFG --> CDB
```

The value a tenant actually sees is built in layers, where later layers win:

1. **Platform defaults** (what everyone gets).
2. **Plan defaults** (what free, standard or enterprise get).
3. **Tenant overrides** (what this admin changed, or what we turned on for them).

How it works:

1. The tenant admin calls `PATCH /tenants/me/config`. The gateway checks they have the admin role.
2. The Tenant Config Service validates the key and value (an admin can't switch on an enterprise-only feature themselves) and saves it.
3. It deletes the cached config for that tenant so the next read picks up the change.
4. When the App Service handles a request, it asks for the tenant's resolved config. Most reads come from the cache, and app instances also keep a local copy for a few seconds.
5. Before using a gated feature, the code checks the flag: `if flags.enabled("new-board-view", tenant)`.

Feature flag tools like LaunchDarkly or AWS AppConfig do exactly this, and buying one is a reasonable answer. The key point for the interview is that flags are evaluated **with the tenant as input**, so we can target by tenant, plan or region.

### 4) The platform measures usage per tenant and bills for it

Free tenants have hard limits. Paid tenants pay per seat plus per usage (API calls, storage, automation runs). We need to count those accurately and turn them into invoices.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    GW["API Gateway & Load Balancer<br/>- Emits request counts"]
    APP["App Service<br/>- Emits usage events"]
    UQ[["Usage Queue<br/>(Kafka, keyed by tenant_id)"]]
    MS["Metering Service<br/>- Removes duplicates<br/>- Totals usage per hour"]
    UDB[("Usage DB<br/>- tenant_id<br/>- metric<br/>- hour<br/>- quantity")]
    BS["Billing Service<br/>- Applies plan pricing<br/>- Sends usage to Stripe"]
    BILL["Billing Provider<br/>(Stripe)"]
    GW -->|"usage events"| UQ
    APP -->|"usage events"| UQ
    UQ --> MS
    MS --> UDB
    BS -->|"read totals"| UDB
    BS -->|"report usage"| BILL
```

How it works:

1. Whenever something billable happens, the gateway or the App Service publishes a small usage event: `{ eventId, tenantId, metric, quantity, timestamp }`. Publishing is asynchronous, so it doesn't slow the request down.
2. Events go onto a queue (Kafka), keyed by `tenant_id`.
3. The Metering Service reads the events, drops duplicates using `eventId`, and adds them up into hourly totals per tenant and metric.
4. Totals are written to the Usage DB.
5. Once a day (and at the end of the billing period) the Billing Service reads the totals, applies the plan's pricing and reports usage to Stripe, which creates the invoice.
6. Tenant admins see their usage through `GET /tenants/me/usage`, which reads the same totals.

This basic design works for a few hundred tenants. At 100k tenants with uneven load, it has real problems: everyone shares one database and one set of servers, isolation depends on every developer remembering a `WHERE` clause, one big tenant can starve the rest, and schema changes hit everyone at once. The deep dives fix that.

---

## Potential Deep Dives

### 1) How should we store tenant data: silo, pool or bridge?

This is the question every multitenant interview gets to. The AWS whitepaper names three models, and it's worth using these words:

- **Silo**: each tenant gets its own resources (its own database, sometimes its own whole stack).
- **Pool**: tenants share the same resources, and data is separated by a `tenant_id` column.
- **Bridge**: a mix. Some layers are shared and some are per tenant, or some tenants are pooled and some are siloed.

There's also a halfway house for the database: **schema per tenant**, where tenants share one database server but each gets its own set of tables (a PostgreSQL schema).

#### Bad solution: a separate database for every tenant

**Approach.** Every tenant gets its own database, created at signup. Isolation is easy to explain: there's simply no other tenant's data in your database. Backups, restores and deletion per tenant are trivial.

**Challenges.** It doesn't fit our numbers. 100k databases is about $2.5M a month, mostly for databases that sit idle. Each database needs its own connection pool, so app servers run out of connections. Every schema change has to be run 100k times. Onboarding means creating infrastructure, which is slow. And capacity is wasted, because you can't share spare room between tenants. Schema per tenant is cheaper, but it hits the same walls a bit later: PostgreSQL gets slow with hundreds of thousands of tables, and migrations still run once per tenant.

#### Good solution: shared tables with a tenant_id column (pool)

**Approach.** All tenants live in the same tables. Every row has a `tenant_id`, every primary key and index starts with it, and every query filters on it. When one database gets too big, we split tenants across several database shards (Deep Dive 4). Onboarding is a single insert. Cost per tenant is close to zero, and spare capacity is shared.

**Challenges.**

- **Isolation depends on code.** One missing `WHERE tenant_id = ?` and we have a leak (Deep Dive 2 fixes this).
- **Noisy neighbours.** A huge tenant shares CPU, memory and I/O with everyone in its shard.
- **Blast radius.** A bad migration or an outage hits every tenant in the pool at once.
- **Enterprise customers say no.** Many large customers or regulated industries require their data on dedicated infrastructure, sometimes with their own encryption key.
- Per-tenant backup and restore is harder, because one tenant's rows are mixed with everyone else's.

#### Great solution: tiered model (pool for most, silo for enterprise), chosen per tenant

**Approach.** Don't pick one model for everyone. Pick per tier, and record the choice in the tenant catalog.

- **Free and standard** tenants go in the **pool**: shared services and shared database shards with `tenant_id` and row-level security. Cheap, instant onboarding.
- **Enterprise** tenants who need it get a **silo**: their own database, and optionally their own copy of the app services, in their own account or region. They pay for it, so the cost is covered.
- Shared platform pieces (gateway, identity, onboarding, metering, billing) stay shared for everyone. That's the bridge part.

The application code is the **same** in both cases. The only difference is where the router sends the request and which connection string the app uses. That's the important design rule: one codebase, many deployment shapes, decided by the tenant catalog.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    GW["API Gateway & Tenant Router<br/>- Reads deployment from catalog<br/>- Routes to pool or silo"]
    CAT[("Tenant Catalog<br/>- deployment: POOL or SILO<br/>- cell_id<br/>- db_shard")]
    subgraph POOL["Pool (free and standard tenants)"]
        PAPP["App Service<br/>- Shared by many tenants"]
        PDB[("Shared DB shards<br/>- tenant_id on every row<br/>- Row-level security")]
    end
    subgraph SILO["Silo (one enterprise tenant)"]
        SAPP["App Service<br/>- Dedicated to one tenant"]
        SDB[("Dedicated DB<br/>- Own encryption key")]
    end
    GW --> CAT
    GW -->|"tenant in pool"| PAPP
    GW -->|"tenant in silo"| SAPP
    PAPP --> PDB
    SAPP --> SDB
```

Enterprise onboarding now creates infrastructure (a database, maybe a whole stack), which can take 10–30 minutes and can fail halfway. So the Onboarding Service runs it as a **durable workflow** (AWS Step Functions or Temporal) that calls infrastructure-as-code templates (Terraform, CloudFormation). Each step is retried on its own, and the tenant stays **PROVISIONING** until every step is done.

**Challenges.** Two deployment shapes means more to operate and test. Every release must work in both. Moving a tenant from pool to silo when they upgrade needs a careful data migration (see the follow-up questions). It's still the standard answer, because it matches cost to what each customer actually pays.

### 2) How do we make sure one tenant can never see another tenant's data?

In the pool, all tenants' rows sit in the same tables. One forgotten filter, one bad cache key or one wrong S3 path, and tenant A sees tenant B's data. We want isolation that holds even when a developer makes a mistake.

#### Bad solution: trust each developer to add the filter

**Approach.** Tell everyone to always add `WHERE tenant_id = ?` and catch mistakes in code review.

**Challenges.** Across hundreds of engineers and thousands of queries, someone will forget. Reports, admin tools, background jobs and hand-written SQL are the usual culprits. And the failure is silent: nothing breaks, the wrong customer just sees the wrong data.

#### Good solution: a tenant-aware data access layer

**Approach.** Put the tenant context in one place and apply it automatically.

- The gateway sets the tenant context from the JWT. Services never read a tenant id from the request body.
- The data access layer or ORM adds the tenant filter to every query on its own, using a global query filter (Hibernate filters, EF Core global query filters, a Django manager, and so on).
- Inserts get `tenant_id` filled in from the context, not from the caller.

**Challenges.** It's still application code. Raw SQL, a new background job that forgets to set the context, or a library that bypasses the ORM can all skip the filter. It's a big improvement, but there's no safety net underneath.

#### Great solution: defence in depth, with the database enforcing the rule

**Approach.** Make every layer check the tenant, so a single mistake isn't enough to leak data.

**1. Row-level security (RLS) in the database.** PostgreSQL can attach a policy to a table that hides rows from other tenants, no matter what query is run. The app sets the tenant at the start of each transaction, and the database does the filtering.

```sql
ALTER TABLE projects ENABLE ROW LEVEL SECURITY;
ALTER TABLE projects FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON projects
  USING      (tenant_id = current_setting('app.tenant_id')::text)
  WITH CHECK (tenant_id = current_setting('app.tenant_id')::text);

-- at the start of every request's transaction
BEGIN;
SET LOCAL app.tenant_id = 't_acme';
SELECT * FROM projects;   -- only acme's rows, even without a WHERE clause
COMMIT;
```

`SET LOCAL` only lasts for that transaction, so a pooled connection can't carry one tenant's setting into the next request. The app must connect as a normal role, not a superuser or one with `BYPASSRLS`, or the policy is skipped.

**2. Tenant-scoped credentials for other storage.** For files in S3 (or similar), store objects under a tenant prefix like `s3://bucket/t_acme/...`. Then give each request short-lived credentials that can only touch that prefix. On AWS, a service assumes an IAM role with the tenant as a session tag, and the policy only allows `bucket/${aws:PrincipalTag/tenant_id}/*`. Even a bug that builds the wrong path gets "access denied".

**3. Tenant in every key.** Cache keys, queue messages, search index documents and log lines all carry the tenant id. A cache key like `project:42` is a leak waiting to happen. `t_acme:project:42` is not.

**4. Test it.** Add automated tests that sign in as tenant A and try to read, update and list tenant B's resources by id. Run them on every build. Alert on any RLS policy violation in production.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UC["User Client"]
    GW["API Gateway<br/>- Tenant from JWT only<br/>- Ignores tenant in body"]
    APP["App Service<br/>- Tenant context per request<br/>- ORM adds tenant filter"]
    DB[("Shared DB<br/>- Row-level security<br/>- SET LOCAL app.tenant_id")]
    CACHE[("Cache<br/>- Keys prefixed with tenant")]
    S3[("Object Storage<br/>- Prefix per tenant<br/>- Tenant-scoped credentials")]
    UC -->|"JWT"| GW
    GW -->|"tenant context"| APP
    APP --> DB
    APP --> CACHE
    APP --> S3
```

**Challenges.** RLS adds a little overhead and some surprises (policies apply to every query, including reporting). Tenant-scoped credentials need an extra token call per request, so cache them for a few minutes. All of this is worth it. Isolation is the requirement we never give up.

### 3) How do we stop a noisy neighbour from hurting everyone else?

A **noisy neighbour** is a tenant that uses so much of a shared resource that other tenants get slow. In our numbers, one big tenant can send 2,500 requests per second, run a huge export, or kick off a million automations at once.

#### Bad solution: one global rate limit

**Approach.** Limit the whole platform to, say, 50k requests per second, and reject anything above that.

**Challenges.** It protects our servers, but not our tenants. When one tenant floods us, the global limit kicks in and rejects requests from **everyone**, including small tenants who did nothing wrong. That's the exact problem we were trying to fix.

#### Good solution: per-tenant rate limits and quotas based on plan

**Approach.** Rate-limit by `tenant_id` at the gateway, with limits taken from the tenant's plan. Use a **token bucket**: each tenant has a bucket that refills at a steady rate (its allowed requests per second) and can hold a few seconds of burst. Each request takes a token. No token means `429 Too Many Requests` with a `Retry-After` header.

The buckets live in Redis so all gateway instances share them.

```text
# key per tenant, limit from the plan (free 20 rps, standard 200 rps, enterprise 2,000 rps)
rl:{t_acme}:api   -> tokens left, last refill time
```

On top of rate limits, we add **quotas**: longer-term caps like "free plan: 10k API calls a day, 5 GB storage, 10 seats". The metering pipeline (Deep Dive 6) feeds the counters, and the gateway or app checks them.

**Challenges.** Rate limits only protect the request path. A tenant can still hurt others through slow, heavy queries, big background jobs or bulk imports that are within their request limit. And a single huge tenant on a shared database shard can still use most of its I/O.

#### Great solution: limit every shared resource, and isolate the whales

**Approach.** Keep per-tenant rate limits, and add fairness everywhere work is shared.

- **Background work.** Don't put all tenants' jobs in one first-in-first-out queue, where one tenant's million jobs block everyone. Use **fair scheduling**: workers take jobs from tenants in turn, or each tenant gets a cap on how many jobs run at once. This is sometimes called per-tenant concurrency limits.
- **Database.** Set a statement timeout, limit concurrent queries per tenant, and send heavy reads (exports, reports) to a read replica.
- **Placement.** Watch per-tenant usage. When a tenant grows into a whale, move it to a less busy shard or its own cell, or offer it a silo. Placement is just a change in the tenant catalog.
- **Cells.** Split the pool into several independent **cells**, each a full copy of the stack with its own databases serving a subset of tenants. A bad tenant (or a bad deploy) can only affect its own cell.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UC["User Client"]
    GW["API Gateway<br/>- Per-tenant token bucket<br/>- Limits from plan"]
    RL[("Rate Limit Store<br/>- Redis<br/>- Bucket per tenant")]
    APP["App Service<br/>- Per-tenant concurrency caps"]
    JQ[["Job Queue<br/>- Fair scheduling<br/>across tenants"]]
    WK["Workers<br/>- Take jobs tenant by tenant"]
    DB[("DB Shard<br/>- Statement timeouts")]
    UC --> GW
    GW -->|"check and take token"| RL
    GW --> APP
    APP --> DB
    APP -->|"enqueue job"| JQ
    JQ --> WK
    WK --> DB
```

*(extra)* **Shuffle sharding.** Instead of assigning each tenant to one cell, assign it to a small, random-looking combination of servers, for example 2 out of 8. Two tenants are very unlikely to share the same full combination, so a tenant that crashes its servers only fully takes down the few tenants that share both. AWS uses this heavily (Route 53 is the classic example).

**Challenges.** More moving parts: fair schedulers, per-tenant metrics, and tooling to move tenants between cells. You need good per-tenant dashboards to even notice who is noisy. It's still the right shape, because "fair" is a promise we make to every paying customer.

### 4) How do we route requests and scale to 100k tenants?

The basic design has one database. We need to spread tenants across many database shards and cells, and every request needs to find its tenant's home quickly.

#### Bad solution: hash the tenant id to pick a shard

**Approach.** `shard = hash(tenant_id) % N`. No lookups needed.

**Challenges.** Adding a shard changes N, which moves almost every tenant to a different shard. And you can't choose where a tenant lives. You can't move one noisy tenant, put a tenant in the EU, or give an enterprise tenant its own shard.

#### Good solution: consistent hashing

**Approach.** Put shards on a hash ring. Adding a shard only moves the tenants next to it on the ring.

**Challenges.** Better for growth, but still no control over individual tenants. A whale lands wherever the hash puts it, and you can't move it on its own.

#### Great solution: a tenant directory (the catalog) plus cells

**Approach.** Store each tenant's location explicitly in the tenant catalog: `cell_id`, `db_shard`, `region`. New tenants are placed on the least full shard in their region. The gateway (or a thin router in front of the cells) looks up the tenant on each request.

- The catalog is small (100k rows) and read constantly, so the gateway caches it in memory with a short TTL and refreshes on change events.
- Moving a tenant is a controlled operation: copy its rows to the new shard, briefly pause writes, flip the catalog entry, resume.
- Because every primary key starts with `tenant_id`, one tenant's data is always on one shard. No cross-shard queries in the normal request path.

**Tenant-aware caching.** Cache keys are always prefixed with the tenant (`t_acme:...`). For shared Redis clusters, using the tenant as the hash tag (`{t_acme}:project:42`) keeps one tenant's keys on the same node. Give each tenant a memory budget, or at least monitor per-tenant key counts, so one tenant can't evict everyone else's cache.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UC["User Client"]
    GW["API Gateway & Tenant Router<br/>- Validates JWT<br/>- Looks up tenant home<br/>- Routes to cell"]
    CAT[("Tenant Catalog<br/>- cell_id<br/>- db_shard<br/>- region")]
    subgraph CELL1["Cell 1 (EU)"]
        A1["App Service"]
        D1[("DB shards 1 to 4")]
    end
    subgraph CELL2["Cell 2 (US)"]
        A2["App Service"]
        D2[("DB shards 5 to 8")]
    end
    UC --> GW
    GW -->|"cached lookup"| CAT
    GW --> A1
    GW --> A2
    A1 --> D1
    A2 --> D2
```

**Challenges.** The catalog becomes critical. If it's down, nobody can be routed. Replicate it, cache it everywhere it's read, and let the gateway keep serving from its cache if the catalog is briefly unavailable. Tenant moves need tooling and testing, but they're rare.

### 5) How do we roll out schema changes to every tenant database?

With a pool, a schema change hits every tenant in that shard at once. With silos, we might have hundreds of separate databases to update. Either way, a bad migration can take everyone down.

#### Bad solution: run migrations when the app starts, everywhere at once

**Approach.** Each app instance runs pending migrations on startup, or one script loops over every database in a single run.

**Challenges.** A migration that locks a big table freezes every tenant. If it fails on database 312 of 800, we're left half-done with no record of who's on which version. And the new code might deploy before the migration finishes, or the other way round.

#### Good solution: a migration orchestrator with per-tenant versions

**Approach.** A separate job runs migrations database by database in batches. It records each database's schema version (in the catalog or a migration table), so it can stop, resume and retry. It limits how many run at once so we don't overload anything.

**Challenges.** We still need the app to work while some databases are on the old schema and some on the new. And there's no early warning if a migration is going to hurt.

#### Great solution: backwards-compatible changes rolled out in waves

**Approach.** Two ideas together.

**Expand and contract.** Never make a change the running code can't handle. To rename a column, for example:

1. **Expand**: add the new column. The old code ignores it.
2. Deploy code that writes to both and reads the new one, falling back to the old.
3. Backfill old rows in small batches.
4. **Contract**: once every database is migrated and all code uses the new column, drop the old one in a later release.

This way the app always supports version N and N-1 of the schema, so the order of migrations and deploys stops mattering.

**Waves.** Roll out in rings: internal test tenants first, then a canary cell, then the rest of the pool cells one by one, then the enterprise silos (often in their own maintenance windows). Watch error rates and latency after each wave and stop automatically if they get worse. The orchestrator runs as a durable workflow so it survives restarts and keeps per-tenant status.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    MO["Migration Orchestrator<br/>- Durable workflow<br/>- Runs in waves<br/>- Stops on errors"]
    CAT[("Tenant Catalog<br/>- schema_version<br/>per database")]
    W1[("Wave 1<br/>Internal tenants")]
    W2[("Wave 2<br/>Canary cell")]
    W3[("Wave 3<br/>All pool cells")]
    W4[("Wave 4<br/>Enterprise silos")]
    MO -->|"read and update versions"| CAT
    MO --> W1
    W1 -.->|"healthy"| W2
    W2 -.->|"healthy"| W3
    W3 -.->|"healthy"| W4
```

**Challenges.** Expand and contract takes discipline and more releases for one change. Long backfills on big tenants need throttling. But it turns "the migration took everyone down" into "the canary cell saw an error and the rollout stopped".

### 6) How do we meter usage accurately and turn it into bills?

Billing mistakes are expensive in both directions. Overcharge, and customers lose trust. Undercharge, and we lose money. We also feed quotas from the same numbers.

#### Bad solution: update a counter in the database on every request

**Approach.** `UPDATE usage SET count = count + 1 WHERE tenant_id = ?` on each API call.

**Challenges.** At 50k requests per second, those updates pile up on a few hot rows (a big tenant's counter row gets hammered), and they slow down the request itself. If the update fails, the usage is lost. If the request is retried, it's counted twice.

#### Good solution: usage events through a queue, totalled by a separate service

**Approach.** This is the high-level design. Publish an event per billable action to Kafka, keyed by `tenant_id`. A Metering Service adds them up into hourly totals. The request path only does a fast, asynchronous publish.

**Challenges.** Kafka delivers at least once, so the same event can arrive twice. Events can also arrive late. If we bill straight from raw counts, we can double-charge.

#### Great solution: idempotent events, time-windowed totals and reconciliation

**Approach.**

- Every event has a unique `eventId`. The Metering Service keeps recently seen ids (for example in Redis with a 24-hour TTL) and ignores duplicates.
- Totals are kept per tenant, metric and hour. Late events update their hour's total. Each hour is "closed" after a grace period, for example 2 hours.
- For metrics that are a level rather than a count (storage used, number of seats), take a snapshot on a schedule instead of counting events.
- The Billing Service reports closed totals to Stripe with an idempotency key per tenant, metric and hour, so a retried report never double-bills.
- A daily reconciliation job compares our totals with what the billing provider recorded and flags gaps.
- Quotas read near-real-time counters (Redis), while bills read the closed, deduplicated totals. Being a minute behind for quotas is fine. Being wrong on an invoice isn't.

**Challenges.** It's more pieces, and "closing" an hour means very late events have to be handled as an adjustment on the next invoice. That's how most metered billing systems work anyway.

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
    UC["User Client<br/>(Web/Mobile)"]
    AC["Admin Client<br/>(Web)"]
    IDP["Identity Provider<br/>- Users per tenant<br/>- JWT with tenant_id"]
    GW["API Gateway & Tenant Router<br/>- Validates JWT<br/>- Tenant context<br/>- Per-tenant rate limits<br/>- Routes to cell or silo"]
    RL[("Rate Limit Store<br/>- Redis<br/>- Bucket per tenant")]
    CAT[("Tenant Catalog<br/>- plan, status<br/>- cell, shard, region<br/>- schema version")]
    OS["Onboarding Service<br/>- Durable workflow<br/>- Pool insert or silo stack"]
    CFG["Tenant Config Service<br/>- Settings and flags<br/>- Plan defaults"]
    CC[("Config Cache<br/>- Redis")]
    subgraph POOL["Pool Cell (free and standard)"]
        PAPP["App Service<br/>- Shared by many tenants"]
        PC[("Cache<br/>- Keys prefixed by tenant")]
        PDB[("Shared DB shards<br/>- tenant_id on every row<br/>- Row-level security")]
        JQ[["Job Queue<br/>- Fair per tenant"]]
    end
    subgraph SILO["Enterprise Silo"]
        SAPP["App Service<br/>- One tenant"]
        SDB[("Dedicated DB<br/>- Own key")]
    end
    S3[("Object Storage<br/>- Prefix per tenant<br/>- Scoped credentials")]
    UQ[["Usage Queue<br/>(Kafka)"]]
    MS["Metering Service<br/>- Dedupe by eventId<br/>- Hourly totals"]
    UDB[("Usage DB")]
    BS["Billing Service"]
    BILL["Billing Provider<br/>(Stripe)"]
    MO["Migration Orchestrator<br/>- Waves<br/>- Expand and contract"]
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
    OS --> BILL
    CFG --> CC
    PAPP --> PC
    PAPP --> PDB
    PAPP --> JQ
    PAPP --> S3
    PAPP -->|"getConfig(tenant)"| CFG
    SAPP --> SDB
    SAPP --> S3
    GW -->|"usage events"| UQ
    PAPP -->|"usage events"| UQ
    SAPP -->|"usage events"| UQ
    UQ --> MS
    MS --> UDB
    BS --> UDB
    BS --> BILL
    MO --> CAT
    MO -.->|"migrate in waves"| PDB
    MO -.->|"migrate in waves"| SDB
```

| Component | What it does |
|---|---|
| Identity Provider | Stores users, signs JWTs that carry `tenant_id` |
| API Gateway & Tenant Router | Validates the token, builds tenant context, applies per-tenant rate limits, routes to the right cell or silo |
| Rate Limit Store (Redis) | Token bucket per tenant, limits from the plan |
| Tenant Catalog | Every tenant's plan, status, home (cell, shard, region) and schema version. Cached heavily |
| Onboarding Service | Creates tenants. A single insert for pool tenants, a durable workflow that builds infrastructure for silo tenants |
| Tenant Config Service + Cache | Settings and feature flags, layered platform, plan and tenant |
| Pool Cell | Shared app services and database shards for many small tenants. Row-level security, tenant-prefixed cache keys, fair job queue |
| Enterprise Silo | Dedicated app and database for one tenant who needs it |
| Object Storage | Files stored under a tenant prefix, accessed with tenant-scoped credentials |
| Usage Queue (Kafka) | Carries usage events, keyed by tenant |
| Metering Service + Usage DB | Removes duplicate events and keeps hourly totals per tenant |
| Billing Service + Stripe | Applies pricing, reports usage, creates invoices |
| Migration Orchestrator | Rolls schema changes across every database in waves, tracking versions per tenant |

### The whole flow, end to end

```mermaid
sequenceDiagram
    autonumber
    participant U as User App
    participant I as Identity Provider
    participant G as API Gateway
    participant C as Tenant Catalog
    participant R as Rate Limiter
    participant A as App Service
    participant D as Shared DB
    participant Q as Usage Queue
    U->>I: sign in
    I-->>U: JWT with tenant_id
    U->>G: GET /projects with JWT
    G->>G: check signature, read tenant_id
    G->>C: lookup tenant (cached)
    C-->>G: ACTIVE, standard plan, cell 2, shard 6
    G->>R: take a token for this tenant
    alt bucket empty
        G-->>U: 429 Too Many Requests
    else token available
        G->>A: forward with tenant context
        A->>D: BEGIN, SET LOCAL app.tenant_id, SELECT
        D-->>A: only this tenant's rows
        A-->>G: projects
        G-->>U: projects
        A--)Q: usage event (async)
    end
```

### Tenant lifecycle

```mermaid
stateDiagram-v2
    [*] --> PROVISIONING: signup
    PROVISIONING --> ACTIVE: all steps done
    PROVISIONING --> FAILED: a step keeps failing
    ACTIVE --> SUSPENDED: unpaid or abuse
    SUSPENDED --> ACTIVE: paid or resolved
    ACTIVE --> OFFBOARDING: customer leaves
    SUSPENDED --> OFFBOARDING: grace period over
    OFFBOARDING --> DELETED: data exported and erased
    DELETED --> [*]
    FAILED --> [*]
```

The gateway rejects requests for any tenant that isn't **ACTIVE**, so suspending a tenant takes effect as soon as the catalog cache refreshes.

---

## More Follow-up Questions

**A pooled tenant upgrades to enterprise and wants a silo. How do you move them?**
Create the silo stack with the onboarding workflow. Copy the tenant's rows from the shared shard (easy, because they all start with its `tenant_id`), then keep it in sync with change data capture (reading the database's change log). At cut-over, briefly block writes for that tenant, let the copy catch up, flip `deployment` and `cell_id` in the catalog, and unblock. Delete the old rows after a safe period.

**How do you delete a tenant's data when they leave?**
Mark the tenant **OFFBOARDING** so the gateway blocks it. Offer an export. Then delete by `tenant_id` from every store (databases, caches, search, object storage prefix, queues). For a silo, delete the whole stack. *(extra)* Encrypting each tenant's data with its own key makes this stronger: destroy the key and any copies left in backups can't be read ("crypto-shredding").

**What about data residency, like EU data staying in the EU?**
Store `region` in the catalog and place the tenant in a cell in that region. The catalog itself only holds routing data, so it can be global. The tenant's business data never leaves its regional cell.

**Can our support engineers see a tenant's data?**
Only through an audited "break-glass" flow: the engineer requests access to one tenant, someone approves it, they get short-lived credentials scoped to that tenant, and everything is logged. Some enterprise customers will ask to approve this themselves.

**How do you restore one pooled tenant from a backup without rolling back everyone?**
Restore the backup to a separate database, then copy just that tenant's rows back. Since every key starts with `tenant_id`, that's a clean selection. It's slower than restoring a silo, which is one reason enterprises pay for silos.

**How do we analyse usage across all tenants?**
Stream changes into a separate analytics warehouse. Keep `tenant_id` on every row there too, and restrict who can query it. Never let product features read across tenants.

**How do per-tenant encryption keys work?** *(extra)*
Each tenant gets its own data key from a key management service (AWS KMS, Azure Key Vault). Enterprise tenants can bring their own key, which they can revoke. Data is encrypted with the tenant's key, so even a leak of raw storage doesn't expose other tenants. Cache decrypted keys briefly to avoid a KMS call per request.

**Should one user be able to belong to several tenants?**
Often yes (consultants, agencies). The user signs in once, picks a tenant, and gets a token for that tenant only. Switching tenant means getting a new token, so a single token never spans two tenants.

---

## What is Expected at Each Level?

**Mid-level (E4).** Mostly breadth. A clear idea of what a tenant is, the tenant id coming from the token (not the request), shared tables with a `tenant_id` column, and per-tenant rate limiting. Knowing that a database per tenant exists and why it's expensive. It's fine if the interviewer drives the deep dives.

**Senior (E5).** Move quickly through the high-level design, then go deep on **at least two** of: the silo, pool and bridge trade-off with a tiered answer, defence-in-depth isolation (row-level security, scoped credentials, tenant-prefixed keys), noisy neighbour controls beyond the gateway, and routing through a tenant catalog. Explain the trade-offs in cost terms.

**Staff+ (E6+).** Go deep on **three or more** areas and raise operational problems before being asked: migrations across many databases with expand and contract and waves, moving tenants between pool and silo, cells and shuffle sharding to limit blast radius, metering correctness, and offboarding. Connect technical choices to the business: tiers exist because silos cost money, and isolation guarantees are part of the sales contract.

---

## Common Mistakes

- Taking the tenant id from the URL or request body and trusting it.
- Picking one isolation model for everyone instead of choosing per tier.
- Proposing a database per tenant for 100k mostly-free tenants without doing the cost maths.
- Relying only on developers remembering `WHERE tenant_id = ?`, with no database-level safety net.
- Cache keys, file paths or search indexes without the tenant in them.
- Only a global rate limit, so one tenant's flood gets everyone throttled.
- Ignoring background jobs and heavy queries when talking about noisy neighbours.
- Hashing tenants straight to shards, so you can't move a single big tenant.
- Running schema migrations on every tenant at once with no versions, waves or rollback plan.
- Counting usage with a synchronous database update per request.

---

## Real-World Trivia *(extra)*

Nice to drop in at senior or staff level. Don't build your answer around it.

- **Salesforce** runs a famously pooled model: huge shared databases where every row carries an `OrgID`, and each customer's custom objects and fields are stored as metadata rather than real tables.
- **AWS** describes the silo, pool and bridge models in its SaaS whitepapers, and uses shuffle sharding in services like Route 53 to limit how many customers one bad actor can affect.
- PostgreSQL added **row-level security** in version 9.5 (2016). The Citus extension distributes PostgreSQL tables by `tenant_id`, which is a common way to scale the pool model.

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
