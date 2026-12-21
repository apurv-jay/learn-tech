# cohort-service — Knowledge Transfer

**Repo:** `github.com/Vance-Club/cohort-service` · **Local path:** `/Users/apple/code/java/cohort-service`
**Last updated:** 2026-12-21 · **Code state:** branch `main` @ `79f738a` (`79f738a272b5a6d47fe6b2a4df6a5dc9013b3186`, 2026-12-16)  
**Document written:** 2026-09-01 (first edition: commit `6a159d7`) · **Telemetry window:** 30 days ending 2026-09-01 18:00 UTC (7 days where noted)
**Datadog site:** `app.datadoghq.eu` · **Production env tag:** `env:prod` · **Region:** `eu-west-2` (London)

> 🔄 **2026-12-21 refresh** (`6a159d7..79f738a`, 21 merged PRs). The main changes:
> 1. **ECS is retired.** Both binaries run on EKS only (#154, `README.md:529`). §1, §2.4, §5.1, §15.1, §17.1, §17.3 and §19.4 are updated.
> 2. **The signup path is now a registry of 8 salted splits** with 18 cohort names and per-group failure handling. See the callout at the top of [§9.3](#93-sqs-external-events-disabled-in-production).
> 3. **Bulk uploads and bulk deletes no longer publish Kafka events** (#127). See §9.2.
> 4. **DogStatsD on EKS now uses the UDS socket** (#115). Before this fix, EKS pods lost their custom metrics. A Prometheus endpoint `/cohort-service/metrics` is new. See §12.7 and §13.10.
> 5. **The evaluator moved to EKS without the tracer fix**, so its traces are probably dropped (§12.6).
>
> [§13.12 Performance & Metrics](#1312-performance--metrics--changes-since-2026-09-01) lists every change with its source. The production figures in §13 were not re-queried. They still describe the 30 days to 2026-09-01.

---

## Table of contents

| # | Section |
|---|---|
| 0 | [How to read this document](#0-how-to-read-this-document) |
| 1 | [The service in one page](#1-the-service-in-one-page) |
| 2 | [Business & domain context](#2-business--domain-context) |
| 3 | [Glossary](#3-glossary) |
| 4 | [Where this service sits](#4-where-this-service-sits-system-context) |
| 5 | [Architecture overview](#5-architecture-overview) |
| 6 | [Codebase tour](#6-codebase-tour) |
| 7 | [Data layer](#7-data-layer) |
| 8 | [API surface](#8-api-surface) |
| 9 | [Async surface](#9-async-surface-queues-events-schedulers) |
| 10 | [Core flows (deep dives)](#10-core-flows-deep-dives) |
| 11 | [State machines & lifecycles](#11-state-machines--lifecycles) |
| 12 | [Cross-cutting concerns](#12-cross-cutting-concerns) |
| 13 | [Production behaviour & metrics](#13-production-behaviour--metrics-datadog) |
| 14 | [Failure modes & resilience](#14-failure-modes--resilience) |
| 15 | [Operations & runbook](#15-operations--runbook) |
| 16 | [Security, privacy & compliance](#16-security-privacy--compliance) |
| 17 | [Environments, config & deployment](#17-environments-config--deployment) |
| 18 | [Testing](#18-testing) |
| 19 | [Known issues, tech debt & gotchas](#19-known-issues-tech-debt--gotchas) |
| 20 | [Onboarding path for a new joiner](#20-onboarding-path-for-a-new-joiner) |
| 21 | [Open questions / needs verification](#21-open-questions--needs-verification) |
| 22 | [Appendices](#22-appendices) |

---

## 0. How to read this document

Every substantial topic in this document is written three times, in three different registers, under three literal sub-headings:

```markdown
#### What's happening (plain English)
#### How it works in code
#### Why it's built this way
```

* **What's happening (plain English)** — the version you could read to a product manager or a support agent. No class names, no jargon, usually an analogy or a worked example with realistic values.
* **How it works in code** — the same story mapped onto real files, functions, line numbers, SQL, config keys and table names, walked in execution order.
* **Why it's built this way** — the constraint, trade-off, historical accident, or landmine. This is where the non-obvious stuff lives.

**Callouts used throughout:**

> ⚠️ **Gotcha:** a footgun. Something that behaves differently from how it reads.

> 💡 **Why:** design reasoning that didn't fit in the main text.

> 🔥 **Incident risk:** something that has caused, or plausibly could cause, a production incident.

> ❓ **Unverified:** something inferred from the code, telemetry or config, rather than confirmed by a person or a document. Treat as a hypothesis, not a fact.

**Navigation advice**

| When | Read |
|---|---|
| **Day 1** | §1, §2, §3, §4, §5, then §10.1 (the read path) |
| **Day 2–3** | §6, §7, §8 |
| **Week 1** | §9, §10 in full, §11, §12 |
| **Before your first on-call** | §13, §14, §15 — end to end, twice |
| **Before your first change** | §17, §18, §19 |

**A note on numbers.** Every figure in §13 and in the metric tables elsewhere came from a live Datadog query, and the exact query text is recorded next to it. Where a metric does not exist, this document says so explicitly rather than estimating. Nothing is illustrative.

---

## 1. The service in one page

**What it does, in five sentences a non-engineer would understand:**

The cohort service is the platform's answer to the question *"which groups does this user belong to?"*. A cohort is a named label — `PRIORITY_SUPPORT`, `HAS_FIRST_TRANSFER`, `NRI_SHIVALIK_ONBOARDING` — that can be attached to a user either by a human (an ops person adds one user, or uploads a CSV of 200,000), or automatically by a rule engine that watches for changes in the user's data. Every time the mobile app opens, some service asks cohort-service for that user's labels, and uses them to decide what screens, prices, rewards and features that person sees. The service holds no opinion about *what* the labels mean — it is a membership registry, not a product-rules engine. If it goes down or starts returning empty lists, users silently drop to the default experience: no priority support, no gold offers, no personalised navbar.

**Top three responsibilities**

1. **Serve memberships fast.** `GET /users/:id/cohorts` is called ~44.8 million times per 30 days at a p95 of 1.43 ms. This is the whole point of the service.
2. **Let humans and machines write memberships.** Single upsert, name-keyed upsert, hard delete, and bulk upload (JSON or CSV, sync under 1,000 rows, async via S3 above).
3. **Derive memberships from user data automatically.** A separate binary consumes attribute-change events from Kafka, fetches the user's current attributes from the Beacon service, runs a rule, and writes the resulting membership.

**What it explicitly does *not* do**

* It does not decide *what a cohort means* to the product. Consumers do that.
* It does not schedule, retry, or backfill rule evaluations. Evaluation is purely event-driven — if no event arrives for a user, their rule-based memberships are never re-checked. `internal/backfill/` is an empty placeholder (`internal/backfill/service.go:9-13`).
* It does not consume its own membership-change events. It publishes them and forgets them (`docs/cohort-evaluator-trd.md:1150`, "Decision 6: Evaluator does not produce events" — since superseded; it now does produce, but does not consume).
* It does not do A/B experiment analysis, cohort analytics, or funnel reporting. It is a lookup table with a rule engine bolted on.
* It does not store per-user rows for *composite* cohorts (see §10.5). Those are computed at read time and thrown away.

**Ownership and links**

| Item | Value |
|---|---|
| Repo | `github.com/Vance-Club/cohort-service` (default branch `pre-prod`; deploy branches `main` → prod, `sandbox` → stage) |
| Prod ECS cluster | 🔄 Retired. The ECS workflows were deleted (#154, AS-12186). `README.md:529`: "The ECS backend clusters these services used to run on no longer exist." |
| Prod ECS services | 🔄 Retired. They were `…-cohort-service-svc` and `…-cohort-evaluator-service-svc` |
| Prod EKS | API and evaluator, prod London, through shared-lib `build.yaml` and ArgoCD. API: namespace `cohort-service`, deployment `cohort-service`. The evaluator's namespace and replica count are not in this repo |
| PagerDuty | `pagerduty-vance-core-prod-london-01-cohort-service` |
| Slack (P0) | `#core-ex-prod-alerts-p0`; anomaly heads-up → `#anomaly-alerts` |
| Dashboard | [Cohort Service — Pipeline Health](https://app.datadoghq.eu/dashboard/d9g-zxt-79x) (`d9g-zxt-79x`) |
| Named owners (from PagerDuty escalation text on monitor 106241864) | L1 `rishi@aspora.com`, L3 `pavan.kulkarni@aspora.com` |
| Monitor authors | Sahil Kapoor (observability monitors), Amal Madhavan (APM/anomaly monitors) |

> ❓ **Unverified:** the owning *team* name is not recorded anywhere in the repo or in Datadog tags. The PagerDuty service and the two named engineers above are the only ownership signal available. Confirm with the service owner and record it here.

**What breaks in the product if this service goes down**

Confirmed from live production traces, nine distinct services call it (§4). Concretely: `canvas-service` resolves the mobile navbar layout from cohorts (observed log: `Resolved navbar skeleton=navbar.gb.nre_active for country=GB, diasporaCountry=IN, cohort=NRE_ELIGIBLE`); `wealth-service` uses cohort membership to decide whether to auto-opt a user into gold leasing, and has its own alert for the fallback path (`[prod] wealth-service leasing onboarding opt-in fallback > 1 in 30m`, monitor 111132427); `rewards-api-service` and `rewards-worker-service` gate rewards; `goblin-service`, `prediction-service`, `app-server-service`, `canopy-service` and `workflow-op-service` all read the same endpoint.

Because the read endpoint returns **HTTP 200 with an empty array** for a user with no cohorts, a cohort-service failure that produces empty results is **invisible to error-rate and latency alerting**. This is the single most important operational fact about this service, and §13.9 / §15.6 cover the one monitor that catches it.


---

## 2. Business & domain context

### 2.1 The business problem

#### What's happening (plain English)

Before this service existed, the platform decided "is this user special?" using one table with three columns: a user id, a *whitelist type*, and a yes/no flag. If you wanted to give 5,000 users early access to a new send flow, someone inserted 5,000 rows with `whitelist_type = 'NEW_SEND_FLOW'` and `isWhitelisted = true`. It worked, and it was terrible for anything beyond a boolean.

It had no way to say *when* someone joined a group, *who* put them there, *why*, or *what the group is for*. There was no way to retire a group without deleting rows. There was no way to say "everyone whose lifetime spend crossed £5,000" without a human running a query and pasting the result back in. And every consuming service had to know the magic string for every whitelist it cared about.

cohort-service replaces that with a proper registry: a cohort is a **named, described, versioned object** with metadata; a membership is a **row with a source, an activation timestamp and a deactivation timestamp**; and memberships can be produced by four different mechanisms that coexist without fighting each other.

#### How it works in code

The legacy shape is still visible in the one-time migration script: `scripts/migrate_from_stage/main.go:33-37` reads MongoDB documents shaped `{userId, whitelistType, isWhitelisted}` out of `appserver.user_whitelist` and replays them into cohort-service by creating a cohort per `whitelistType` and bulk-uploading its members 5,000 at a time (`scripts/migrate_from_stage/main.go:25-27`). A simpler variant, `scripts/migrate_whitelist/main.go`, takes a JSON array of user ids and pushes them into a named cohort.

The four membership mechanisms are the four values of `cohort_participations.source`, defined at `internal/participation/model.go:21-26`:

```go
// internal/participation/model.go:21
const (
	SourceManual     = "MANUAL"
	SourceBulkUpload = "BULK_UPLOAD"
	SourceBackfill   = "BACKFILL"
	SourceRuleEngine = "RULE_ENGINE"
)
```

#### Why it's built this way

`source` is not decoration. It is the field that makes the rule engine and the humans coexist: the rule engine's upsert SQL refuses to touch any row whose source is `MANUAL` or `BULK_UPLOAD` (`internal/evaluator/membership_updater.go:139-164`). An ops person can therefore pin a user into or out of a cohort and the automation will never quietly undo it. Everything else in the design follows from wanting that guarantee to be enforced by the database rather than by application logic that a race could bypass.

### 2.2 Who the users are

| Audience | How they touch the service |
|---|---|
| **End users (mobile app)** | Indirectly. Every app open triggers one or more services to read that user's cohorts. They never call it directly. |
| **Consuming services** | Nine of them in production (§4). They call the public read API with a service-to-service bearer token. |
| **Growth / ops / product** | Through the admin API — creating cohorts, bulk-uploading member lists, archiving. Confirmed volume: 12 cohorts created and 51,656 bulk-upload calls in the last 30 days. |
| **Engineers adding a rule-based cohort** | Through the admin API only. Adding a rule-based cohort requires **zero code changes** — it is a `POST /admin/api/v1/cohorts` with `rule_type`, `rule_expression`, `depends_on` and `enabled: true`. |

### 2.3 The stakes

Cohorts gate money-adjacent product behaviour: pricing tiers, reward eligibility, gold-leasing auto-opt-in, priority support, and which send flow a user is put into at signup. Two consequences:

* **A wrong `false` is expensive but silent.** If cohort-service returns an empty list, the user gets the default experience. No error, no crash, no 5xx. They just quietly don't get the offer they were entitled to.
* **A wrong `true` is worse.** Granting someone a pricing cohort they aren't entitled to costs real money per transaction.

There is no explicit regulatory constraint recorded in the repo for the cohort data itself. The one PII consideration is that `cohort_participations.user_id` is a user identifier, and cohort *names* can be inferential about a user (§16.3).

### 2.4 Why it's a separate service at all

#### What's happening (plain English)

Reading a user's cohorts happens on every app open — tens of millions of times a month — and must be a couple of milliseconds. Evaluating rules happens whenever a user's underlying data changes, is bursty, involves calling another service over HTTP, and can take tens of milliseconds. Those are two completely different workloads, so they are two completely different processes, deployed and scaled independently, sharing one database.

Separately, the *whole thing* is its own service rather than a table inside `app-server` because nine services need the same answer, and none of them should own the write path for the others.

#### How it works in code

Two `main` packages in one Go module:

| Binary | Entry point | Deployed as |
|---|---|---|
| `cohort-service` | `cmd/main.go` | EKS deployment `cohort-service` (prod London). 🔄 ECS is retired |
| `cohort-evaluator` | `cmd/evaluator/main.go` | EKS (prod London) since #110 and #154. 🔄 ECS is retired. The replica count is set in manifests outside this repo |

They share `internal/cohort` (the definition cache), `internal/database`, `internal/metrics` and `internal/publisher`. They do **not** share `internal/participation` (API only) or `internal/evaluator` (evaluator only).

#### Why it's built this way

From `docs/cohort-evaluator-trd.md:275` ("Why a separate binary, not a goroutine in the API server"): the evaluator does blocking outbound HTTP with retries and a circuit breaker, and holds a Kafka consumer-group membership. Colocating it with the read path would mean (a) a Beacon outage adding goroutine and connection pressure to the endpoint that serves every app open, and (b) every API-server scale-out event triggering a Kafka consumer-group rebalance. The read path currently runs 4 instances; the evaluator runs 1.

> 💡 **Why:** the evaluator being a single task is deliberate and load-bearing — see §19.4. It is not a capacity decision.

### 2.5 History, in brief

The repo's own documents record the evolution, and reading them in order is the fastest way to understand why the code looks the way it does:

| Phase | Artifact | What changed |
|---|---|---|
| **v0** — manual registry | `docs/cohort-service-trd.md`, `migrations/001`, `migrations/002` | Definitions + participations + bulk operations. No rules. `002` drops and recreates all three tables to move from natural keys to `BIGSERIAL id` + external `uuid`. |
| **v1** — rule engine | `docs/cohort-evaluator-trd.md`, `migrations/004` | Adds `rule_type`, `rule_expression`, `rule_decision_table`, `params`, `depends_on`, `enabled` to `cohort_definitions` and the whole `cmd/evaluator` binary. |
| **Composite layer** | `docs/readme_composite_cohort.md`, `migrations/005` | Adds read-time boolean composition over base cohorts. Nothing per-user is stored. |
| **Surface prioritisation** | `docs/priority-composite.md`, `migrations/006` | Adds "which of these composites wins on the home screen?" ranking. |
| **Activate/deactivate** | `docs/active-inactive.md` | Splits composite lifecycle out of the generic update endpoint; adds the archive guard (§10.7). |
| **Read/write split** | commits `c47db00`, `8667042` | Adds a read-replica pool and then a `_consistent` endpoint that deliberately bypasses it. |
| **Event-driven assignment** | `internal/evaluator/signup_split.go` (branch `ft/signup-cohort-split`, commits `54a3ffc`, `6a159d7`) | Adds a second ingestion path: an SQS consumer that assigns cohorts directly from other services' events, with no attribute fetch and no rule. **Ships disabled** (`external_events_sqs.enabled` defaults `false`). |
| **Observability remediation** | `docs/operational-review-remediation-plan.md`, `observability/` | Adds 9 monitors and 8 metrics that specifically target *silent* failure modes. |

> ⚠️ **Gotcha:** `docs/bulk-upload-redesign.md` (804 lines) proposes replacing the current in-process bulk pipeline with Temporal. **None of it is implemented.** It is a design document, not a description of the system. The current bulk implementation is §10.4.

---

## 3. Glossary

Alphabetical. Assume zero prior context.

| Term | Meaning |
|---|---|
| **Admin API** | The `/cohort-service/admin/api/v1` route group. Write operations plus definition CRUD. Guarded by a separate auth client list from the public API. Called by internal services and ops tooling, never by the mobile app. |
| **Archived** | A cohort definition's terminal-ish status (`status = 'ARCHIVED'`). The definition row survives, but it drops out of the in-memory cache, so every membership in it becomes invisible to the read path. Reversible via `/activate`. |
| **Attribute** | A named fact about a user held by the **Beacon** service — e.g. `total_orders`, `kyc_status`, `country`, `total_spent`. The rule engine's inputs. |
| **Attribute source** | A configured HTTP endpoint that can supply attributes. Two exist: `beacon` (REST, query-param style) and `beacon_pinot` (SQL over Apache Pinot, POSTed to Beacon). Defined under `attribute_sources` in `configs/evaluator.json`. |
| **Backfill** | A `source` value (`BACKFILL`) reserved for bulk-seeding a newly-created rule-based cohort with its existing eligible members. **Not implemented** — `internal/backfill/` is a stub. |
| **Base cohort** | A cohort with real rows in `cohort_participations`. Contrast with a *composite cohort*, which is computed. |
| **Beacon** | The Vance service that aggregates per-user attributes. cohort-evaluator's only outbound dependency. Base URL from `${BEACON_API_URL}`. |
| **Bulk operation** | A tracked, long-running membership write. One row in `bulk_operations`, one UUID, a status machine (§11.3). |
| **Category** | A namespace for composite cohorts. Lowercase slug (e.g. `nri_cross_sell`). Required query parameter on both composite read endpoints. |
| **Circuit breaker** | Per-attribute-source failure guard. 5 consecutive failures → open for 30 s → all fetches from that source fail fast. `internal/evaluator/attribute_client.go:332-359`. |
| **cohort** | A named user segment. Uppercase, `^[A-Z][A-Z0-9_]{0,99}$`. |
| **cohort-evaluator** | The second binary. Kafka consumer + rule engine. Datadog service name is `cohort-evaluator-service` (note the `-service` suffix, which the `DD_SERVICE` in `Dockerfile.evaluator` does *not* have — see §19.9). |
| **cohort-service** | The first binary. HTTP API. |
| **Composite cohort** | A cohort *derived at read time* from a boolean expression over base cohorts, e.g. `NOT_HAS_FIRST_TRANSFER = not(has("HAS_FIRST_TRANSFER"))`. Never persisted per user. |
| **Decision table** | One of the two ZEN rule formats: a spreadsheet-like set of condition rows. Stored in `cohort_definitions.rule_decision_table` (JSONB). |
| **Dedup buffer** | A 5-second per-user coalescing window in the evaluator. Several attribute-change events for one user inside the window collapse into a single evaluation. |
| **depends_on** | A `TEXT[]` column on `cohort_definitions` naming the attributes a rule reads. The evaluator uses it, not the rule text, to decide whether an event is relevant. |
| **DogStatsD** | The Datadog agent's UDP metrics protocol. All `cohort.*` custom metrics go over it. Namespace `cohort.` is set at `internal/metrics/metrics.go:23`. |
| **enabled** | On a *base* cohort: "this cohort's rule should be evaluated". On a *composite* cohort: "this composite should be returned by reads". Two different meanings, same column name in two different tables. |
| **Expression** | The other ZEN rule format: a single boolean expression string, e.g. `total_completed_orders >= min_orders`. Stored in `cohort_definitions.rule_expression`. |
| **has()** | A leaf in a composite rule expression. `{"has": "PRIORITY_SUPPORT"}` means "the user is an active member of base cohort `PRIORITY_SUPPORT`". |
| **is_active** | The boolean on a participation row. `false` means "was a member, isn't now" — the row is kept for audit; the read path filters it out. |
| **Layer** | A free-text value in a cohort definition's `metadata.layer`. The public read endpoint can filter by it (`?layer=`). Purely a convention; the service assigns no meaning. |
| **NRI** | Non-Resident Indian. Appears in many cohort names (`NRI_ONBOARDING_STARTED`, `NRI_SHIVALIK_ONBOARDING`). |
| **Participation** | One row in `cohort_participations` — the fact that a user is (or was) in a cohort. |
| **Pinot** | Apache Pinot, an OLAP store. Reached only via Beacon's `/query` endpoint, never directly. Used by the `beacon_pinot` source. |
| **Priority** | Two unrelated things. (a) `metadata.priority` on a base cohort definition — an integer used only to sort the public read response. (b) `composite_cohort_surface_priorities.rank` — the precedence of a composite on a surface. |
| **Public API** | The `/cohort-service/api/v1` route group. Read-only membership queries. Rate-limited to 1,000 rps. |
| **RULE_ENGINE** | The `source` value written by the evaluator. Rows with this source are the only ones the evaluator will overwrite. |
| **SSFB / Shivalik** | A separate deployment target — Shivalik Small Finance Bank's own EKS cluster and AWS account, deployed by `deploy-cohort-ssfb-*.yaml` using `configs/shivalik-config.json`. Auth is **disabled** in that config. |
| **Surface** | A named screen or experience (`home`, `rewards`) used to rank composite cohorts against each other. Lowercase slug. |
| **user_id** | An opaque string, 1–256 chars. In practice a UUID (the Pinot source validates it as one, `internal/evaluator/attribute_client.go:22`). |
| **UUID (external id)** | Every table has both a `BIGSERIAL id` (internal, never exposed) and a `UUID uuid` (external, serialised as `"id"` in JSON). |
| **ZEN** | GoRules ZEN (`github.com/gorules/zen-go v0.20.0`) — the embedded rule engine that evaluates base-cohort rules. Requires cgo. |

---

## 4. Where this service sits (system context)

### 4.1 Context diagram

```mermaid
flowchart LR
    subgraph Callers["Upstream callers (all read, some write)"]
        GOB[goblin-service]
        PRED[prediction-service]
        REWA[rewards-api-service]
        REWW[rewards-worker-service]
        APPS[app-server-service]
        CANV[canvas-service]
        CANO[canopy-service]
        WFOP[workflow-op-service]
        WLTH[wealth-service]
    end

    subgraph CS["cohort-service (2 ECS tasks + 2 EKS pods)"]
        API["Gin HTTP :8080"]
        DEFCACHE["definition cache<br/>86 entries, 60s refresh"]
    end

    subgraph CE["cohort-evaluator (1 ECS task)"]
        KC["sarama consumer group<br/>cohort-evaluator"]
        ZEN["ZEN rule engine"]
    end

    PGW[("Postgres writer<br/>common-pg-db-writer<br/>db: cohort_db")]
    PGR[("Postgres reader<br/>common-pg-db-reader<br/>db: cohort_db")]
    BEACON["beacon-service<br/>attributes + Pinot SQL"]
    S3[("S3 bucket<br/>prefix bulk-uploads/")]
    KIN[("Kafka analytics<br/>topic notifications-mission-events")]
    KOUT[("Kafka commons<br/>topic cohort-membership-events")]
    SQS[("SQS external-events queue<br/>DISABLED in prod")]

    GOB -->|"GET /api/v1/users/:id/cohorts"| API
    PRED -->|"GET /api/v1/users/:id/cohorts"| API
    REWA -->|"GET /api/v1/users/:id/cohorts"| API
    CANV -->|"GET /api/v1/users/:id/cohorts<br/>GET .../composite-cohorts/resolve"| API
    CANO -->|"GET .../composite-cohorts/resolve<br/>PUT /admin/.../by-name/NRI_BENE_ACTIVATE_CLICK/..."| API
    APPS -->|"GET .../cohorts<br/>PUT /admin/.../by-name/VOICE_AGENT_ENABLED/..."| API
    WFOP -->|"GET /api/v1/users/:id/cohorts"| API
    WLTH -->|"GET /api/v1/users/:id/cohorts"| API
    REWW -->|"GET .../cohorts/_consistent<br/>PUT /admin/.../by-name/PRIORITY_SUPPORT/..."| API
    GOB -->|"PUT /admin/.../cohorts/:id/participations/:uid"| API

    API --> DEFCACHE
    API -->|"SELECT cohort_participations"| PGR
    API -->|"INSERT/UPDATE/DELETE"| PGW
    API -->|"PutObject bulk-uploads/&lt;op-uuid&gt;.csv"| S3
    API -->|"publish cohort.membership_changed"| KOUT

    KIN -->|"consume user_aggregate_updated"| KC
    KC --> ZEN
    ZEN -->|"GET /beacon-service/api/v1/user/attributes<br/>POST /beacon-service/api/v1/query"| BEACON
    ZEN -->|"INSERT ... ON CONFLICT cohort_participations"| PGW
    ZEN -->|"SELECT active cohorts, definitions"| PGR
    ZEN -->|"publish cohort.membership_changed"| KOUT
    SQS -.->|"user.sign_up (off)"| CE
```

**What to look at:** everything flowing *into* the API box on the left is a read of one user's memberships — that is 96% of all traffic. Everything flowing *out* of the evaluator box is the write path. The two boxes never talk to each other; they communicate only through `cohort_db` and through the 60-second definition-cache refresh that both of them run independently.

### 4.2 Dependency table

| Dependency | Direction | Protocol | What we use it for | If it's down | Owner | Timeout / retry |
|---|---|---|---|---|---|---|
| **Postgres writer** `vance-core-prod-london-01-common-pg-db-writer.internal.genorim.xyz:5432` | out | pgx/v5 (Postgres wire) | All writes; the `_consistent` read; the evaluator's `cohort_participations` upsert | Writes 5xx. Replica reads keep working. Health check fails → ECS/EKS restarts the container (it pings the **writer** pool). | Platform/DBA | 5 s per query, 30 s for bulk (`internal/participation/repo.go:17-18`); 10 s for the evaluator's batch upsert (`internal/evaluator/membership_updater.go:54`). No application retry. |
| **Postgres reader** `…-common-pg-db-reader.internal.genorim.xyz:5432` | out | pgx/v5 | The hot read path, definition-cache refresh, all admin list queries, composite/surface resolution | Reads fail. **There is no automatic fallback to the writer** once `read_host` is set (`cmd/main.go:124-140`). | Platform/DBA | 5 s per query. No retry. |
| **beacon-service** | out (evaluator only) | HTTP/JSON | Fetch user attributes; run Pinot SQL | Cohorts depending on the failed source are skipped for that cycle; memberships go stale but are never wrongly removed | Beacon team | 5 s timeout; `retry_count` 1 (REST) / 2 (Pinot); backoff 500 ms / 200 ms; circuit breaker 5 failures → 30 s open |
| **Kafka (analytics)** topic `notifications-mission-events`, group `cohort-evaluator` | in (evaluator) | Kafka, sarama, `OffsetNewest`, round-robin rebalance | Attribute-change events that trigger evaluation | Evaluation stops entirely. Existing memberships keep serving. Monitor 113991116 pages. | Data platform | Sarama defaults; offset committed *after* handoff to the dedup buffer |
| **Kafka (commons)** topic from `${KAFKA_DEFAULT_TOPIC}` / `${COMMONS_KAFKA_TOPIC}` | out (both) | Kafka producer via `go-commons/lib/eventbus` | Publish `cohort.membership_changed` | Best-effort. DB stays correct; downstream consumers miss the change. Monitor 114038893 warns. | Data platform | Batched 100 per request (`internal/publisher/publisher.go:72`). No retry beyond the client's own. |
| **AWS S3** bucket `${s3_bucket_name}`, prefix `bulk-uploads/` | both (API) | AWS SDK v2 | Durably park a CSV so async bulk processing survives the HTTP request | CSV uploads ≥ 1,000 rows fail with 400 `ErrS3NotConfigured`; smaller ones still work | Platform | SDK defaults. No explicit timeout beyond the caller's context. |
| **AWS SSM Parameter Store** | in | AWS SDK v2 via `go-commons` bootstrap | Non-secret config | Startup falls back to the baked JSON defaults, logging an error. Observed failing in stage (§19.7). | Platform | SDK defaults |
| **AWS Secrets Manager** prefix `${AWS_SECRETS_MANAGER_NAME}` | in | AWS SDK v2 via `go-commons` bootstrap | DB password, Beacon token, auth token, Kafka SASL creds | Service starts with empty credentials and fails to connect to Postgres → `logger.Fatal` → container restart loop | Platform | SDK defaults |
| **SQS external-events queue** `${EXTERNAL_EVENTS_SQS_QUEUE_URL}` | in (evaluator) | AWS SDK v2, long poll 20 s, concurrency 2, batch 10 | `user.sign_up` events → signup split cohorts | **Disabled in production on 2026-09-01** (zero `cohort.external_event.processed` data points in 30 days). 🔄 *2026-12-21:* the code default is still `false`, but commit messages describe the signup splits as live, so prod has probably enabled it (inferred) | Platform | Handled by `go-commons/lib/aws/sqs`; redelivery + DLQ per queue config |
| **Datadog agent** (`DD_AGENT_HOST`) | out | UDP :8125 (statsd), HTTP/UDS :8126 (traces) | Metrics, traces, profiles | Metrics and traces silently vanish; the service itself is unaffected (`internal/metrics/metrics.go:46-48` returns a no-op client when both `DD_DOGSTATSD_URL` and `DD_AGENT_HOST` are empty). 🔄 Since #115 (2026-09-25), the statsd address prefers `DD_DOGSTATSD_URL`, the UDS socket on EKS | Observability | fire-and-forget |


---

## 5. Architecture overview

### 5.1 Runtime shape

#### What's happening (plain English)

Two programs. The first is a web server that answers "which cohorts is this user in?" and accepts writes; four copies of it run at once. The second is a background worker that listens to a firehose of "this user's data changed" messages and decides whether that changes anyone's cohort membership; exactly one copy of it runs.

Both keep a small copy of the cohort *catalogue* (86 cohorts today) in their own memory, refreshed from the database every minute. That is why the read path only ever needs one database query: it fetches the user's membership rows and looks up the cohort names, descriptions and metadata locally.

#### How it works in code

| | `cohort-service` | `cohort-evaluator` |
|---|---|---|
| Entry point | `cmd/main.go` | `cmd/evaluator/main.go` |
| Concurrency model | goroutine-per-HTTP-request (Gin), plus a background cache ticker, plus bounded goroutine fan-out for bulk uploads | one consumer goroutine → dedup timers → semaphore-bounded (50) evaluation goroutines |
| Measured goroutines (30 d) | avg 87.9, max 122 | avg 141.8, max 651 |
| Measured heap in use (30 d) | avg 59.1 MB | avg 123.1 MB |
| Prod instances | 2026-09-01: 2 ECS Fargate tasks + 2 EKS pods (EKS observed 2→7 during rollouts). 🔄 2026-12-21: EKS only. The pod count is not in this repo | 2026-09-01: 1 ECS Fargate task. 🔄 2026-12-21: EKS only. The replica count is not in this repo |
| CPU / memory limits | 2048 CPU units (2 vCPU), 4 GiB (both runtimes) | ❓ Unverified — no `ecs.fargate.cpu.limit` series is tagged `service:cohort-evaluator-service` |
| Measured CPU (30 d, ECS) | avg 1.95 %, max 22.9 % of the 2 vCPU limit | ❓ Unverified |
| Measured memory (30 d, ECS) | avg 91.6 MB of 4 GiB (2.1 %) | ❓ Unverified |

#### Why it's built this way

The read path is 4-way replicated because it is on the critical path of every app open and must survive an instance loss with no latency change. The evaluator is single-instance on purpose: see §19.4 — the 5-second dedup buffer is **per-process in-memory state**, so N evaluator instances give N independent dedup windows and N× the Beacon fetches for the same user. Running one instance keeps the dedup window globally correct.

### 5.2 Tech stack and versions

From `go.mod`:

| Component | Version | Notes |
|---|---|---|
| Go | `1.25.0` (`go.mod:3`) | CI builds with `go-version: '1.24'` for the API binary (`deploy-prod-uk-new.yaml`) and Go 1.25 in `Dockerfile.evaluator`. The EKS shared-lib workflow pins `go_version: "1.23"`. Three different Go versions across build paths. |
| Gin | `github.com/gin-gonic/gin v1.11.0` | HTTP framework |
| pgx | `github.com/jackc/pgx/v5 v5.8.0` | Postgres driver + pool, Datadog-wrapped |
| Sarama | `github.com/IBM/sarama v1.47.0` | Kafka consumer group |
| ZEN | `github.com/gorules/zen-go v0.20.0` | Rule engine. **Requires cgo** — `Dockerfile.evaluator` builds with `CGO_ENABLED=1` while every cohort-service build uses `CGO_ENABLED=0`. |
| AWS SDK | `aws-sdk-go-v2 v1.41.4`, `s3 v1.97.1`, `sqs v1.37.0` | S3, SQS, SSM, Secrets Manager |
| go-commons | `github.com/Vance-Club/go-commons v1.0.8` | Private. Bootstrap, Viper config with SSM/SecretsManager providers, logger, `eventbus` (Kafka producer/consumer abstraction), `lib/aws/sqs`, auth middleware, `bootstrap/gin` router, `bootstrap/service` HTTP lifecycle |
| Datadog | `dd-trace-go.v1 v1.74.8` + `dd-trace-go/v2 v2.3.0` contribs, `datadog-go/v5 v5.6.0` | **Both tracer major versions are in the tree simultaneously** — v1 for `tracer.Start`/profiler, v2 for the sarama / pgx / net-http contribs. |
| SCRAM | `github.com/xdg-go/scram v1.1.2` | Kafka SASL-SCRAM auth (`internal/evaluator/scram.go`) |
| mongo-driver | `v1.14.0` | **Only** used by `scripts/migrate_from_stage/main.go`. Not part of either binary's runtime. |

### 5.3 Layering

```
HTTP (Gin)            pkg/router/router.go
  └─ Controller       internal/{cohort,participation,composite}/controller.go
       └─ Service     internal/{cohort,participation,composite}/service.go
            └─ Repo   internal/{cohort,participation,composite}/repo.go
                 └─ pgxpool (writer + reader)
```

Strict downward dependency. Every service depends on **interfaces**, not concrete repos (`internal/cohort/interfaces.go`, `internal/participation/interfaces.go`, `internal/composite/interfaces.go`) so all 293 unit tests run with in-memory fakes and no database.

Two deliberate exceptions to the layering:

1. `participation.Controller.GetOperation` reaches through the service into `c.service.cohortService` (`internal/participation/controller.go:320`) to enrich a bulk-operation response with the cohort's UUID and name.
2. `cohort.Service` depends *upward* on the composite layer at runtime through two `atomic.Value`-held interfaces (`CompositeReferenceChecker`, `CompositeReferenceDisabler`), wired in `cmd/main.go:209-210` after both services exist. This inverts the dependency to avoid an import cycle — §10.7.

### 5.4 Request lifecycle, load balancer to response

```mermaid
sequenceDiagram
    autonumber
    participant C as Caller (e.g. goblin-service)
    participant LB as ALB / k8s Service
    participant GT as gintrace.Middleware
    participant SH as securityHeaders
    participant MB as maxBodySize(50MB)
    participant AU as middleware.AuthHandler
    participant RL as rateLimiter(1000,2000)
    participant H as participationCtrl.GetUserCohorts
    participant S as participation.Service
    participant R as Repository (read pool)
    participant DC as cohort DefinitionCache

    C->>LB: GET /cohort-service/api/v1/users/{id}/cohorts
    LB->>GT: forward
    GT->>GT: start APM span "http.request", service cohort-service
    GT->>SH: next
    SH->>SH: X-Content-Type-Options, X-Frame-Options,<br/>CSP default-src 'none', Cache-Control no-store
    SH->>MB: next
    MB->>AU: wrap body in http.MaxBytesReader
    AU->>AU: bearer token vs auth.clients map
    AU->>RL: next
    RL->>RL: golang.org/x/time/rate, 1000 rps / burst 2000
    RL->>H: next
    H->>S: GetUserCohorts(ctx, userID, layer, cohortNames)
    S->>R: FindActiveByUser(userID, limit=1001)
    R-->>S: []Participation
    loop per participation
        S->>DC: GetCachedByID(cohort_id)
        DC-->>S: *CohortDefinition (deep copy) or nil
    end
    S->>S: layer filter, priority sort
    S-->>H: UserCohortResponse
    H-->>C: 200 {user_id, cohorts[], has_more}
```

**What to look at:** exactly one network round trip leaves the process (step 13, to the Postgres reader). Everything after it is in-process map lookups. That is why p50 is 0.91 ms.

Middleware order is set in `pkg/router/router.go:33-52` and matters:

```go
// pkg/router/router.go:32
// Must be the first middleware so spans wrap auth, rate-limit, and handlers
engine.Use(gintrace.Middleware(TracingServiceName))
engine.Use(securityHeaders())
engine.Use(maxBodySize(50 << 20))
...
api.Use(middleware.AuthHandler(clients))
api.Use(rateLimiter(1000, 2000))
```

> ⚠️ **Gotcha:** the rate limiter is registered on the `api` group *after* the four public routes above it are declared? No — it is registered before `api.GET(...)` at lines 53–62, so it does apply to them. But it is a **single process-local `rate.Limiter`**, so the effective cluster limit is 1,000 rps × number of instances (4 today = 4,000 rps), and it is not shared, not per-caller, and not per-IP. It is a crude self-protection valve, not a quota system.

> ⚠️ **Gotcha:** the `/health` and `/ready` routes are registered on `api` *before* `AuthHandler` and `rateLimiter` are added to the group (`pkg/router/router.go:42-52`). Gin snapshots the middleware chain at route-registration time, so health checks are **unauthenticated and unthrottled** — which is what you want, but it is an ordering accident that a refactor could silently break.

### 5.5 Full architecture diagram

```mermaid
flowchart TD
    subgraph API["cohort-service — cmd/main.go"]
        direction TB
        BOOT["bootstrap.Initialize()<br/>Viper + SSM + SecretsManager"]
        TR["tracer.Start / profiler.Start"]
        POOLS["NewPostgresPool(writer)<br/>NewReadPool(reader)"]
        S3C["storage.NewS3Client<br/>(skipped if s3.bucket empty)"]
        PUB["publisher.NewKafkaPublisher<br/>(or NoopPublisher)"]
        CSVC["cohort.NewService<br/>sync refreshCache() then 60s ticker"]
        PSVC["participation.NewService"]
        KSVC["composite.NewService<br/>composite.NewSurfaceService"]
        LINT["OnCacheRefresh → LintStaleLeaves<br/>CAS-guarded goroutine, 10s timeout"]
        STALE["bulkOpRepo.MarkStaleOperationsFailed(30m)"]
        RT["router.Setup"]
        SRV["service.NewHTTPService(engine).Serve()"]
        BOOT --> TR --> POOLS --> S3C --> PUB --> CSVC --> PSVC --> KSVC --> LINT --> STALE --> RT --> SRV
    end

    subgraph EVAL["cohort-evaluator — cmd/evaluator/main.go"]
        direction TB
        EBOOT["bootstrap.Initialize()"]
        EPOOLS["writer + reader pools"]
        ECSVC["cohort.NewService (cache)"]
        EZEN["NewZenEvaluator"]
        EVAL0["ValidateStartup<br/>kafka.enabled set? mapping OK? schema OK?<br/>compile rules, probe sources"]
        ECB["OnCacheRefresh → zen.LoadDefinitions"]
        EATTR["NewAttributeClient + NewAttributeCache"]
        EPUB["Kafka producer"]
        EMU["NewMembershipUpdater"]
        ESQS["External-event SQS consumer<br/>(disabled in prod)"]
        EDEDUP["NewDedupBuffer(5s, 50000) → chan"]
        ELOOP["NewEvaluationLoop(sem=50).Start()"]
        ECONS["NewConsumer(kafka).Start()<br/>only if kafka.enabled"]
        EBOOT --> EPOOLS --> ECSVC --> EZEN --> EVAL0 --> ECB --> EATTR --> EPUB --> EMU --> ESQS --> EDEDUP --> ELOOP --> ECONS
    end
```

**What to look at:** the bootstrap order is not arbitrary. `cohort.NewService` performs a **synchronous** first cache load (`internal/cohort/service.go:47`) before returning, so neither binary can ever serve or evaluate against an empty catalogue. `ValidateStartup` runs *before* the consumer starts, so a mis-configured evaluator exits rather than silently consuming and doing nothing.

### 5.6 ADR-style summary of the major design decisions

| # | Decision | Alternatives considered | Consequence / what bites you |
|---|---|---|---|
| **D1** | **Manual writes always beat the rule engine**, enforced in SQL, not application code | App-level check-then-write | `internal/evaluator/membership_updater.go:139-164`. A rule can never reclaim a row a human touched — including to *deactivate* it. Once a user is `MANUAL`, they are permanently outside automation until someone deletes the row. |
| **D2** | **`depends_on` is explicit, not derived from the rule text** | Parse the ZEN expression for identifiers | `docs/cohort-evaluator-trd.md:518`. A rule can reference an attribute that isn't in `depends_on`; the cohort then never fires for changes to that attribute, and nothing warns you at runtime (startup validation warns only in the opposite direction). |
| **D3** | **5-second per-user dedup window, in process memory** | Redis, or no dedup | `internal/evaluator/dedup_buffer.go`. Correct only while exactly one evaluator instance runs. Buffered entries are lost on a consumer-group rebalance (`internal/evaluator/consumer.go:161`). |
| **D4** | **Never remove memberships when an attribute fetch fails** | Treat a fetch error as "attribute absent" → rule false → deactivate | `internal/evaluator/evaluation_loop.go:150-156`. `found:false` (user genuinely unknown to Beacon) *does* evaluate, so stale memberships get cleaned up; a 5xx or timeout does not. |
| **D5** | **GoRules ZEN as the rule engine** | Custom expression evaluator in go-commons | `docs/cohort-evaluator-trd.md:1142`. Buys decision tables and a mature expression language; costs cgo, which forces a different Dockerfile and build flag for the evaluator. |
| **D6** | **Composite cohorts are derived at read time, never materialised** | Store composite membership rows | `internal/composite/service.go:26-28`. Rule edits are instantly effective and there is no reconciliation job. Costs an extra read per request and means composites cannot be queried "who is in it?". |
| **D7** | **No cache in the composite/surface layer** | Cache like base definitions | Same reasoning as D6. Every composite resolve does 3–4 Postgres round trips (category lookup, definitions, base memberships, and for surfaces the ranked join). Measured p95 4.55 ms — acceptable at 3.17 M calls/30 d. |
| **D8** | **`BIGSERIAL id` internally, `UUID uuid` externally** | UUID primary key | Keeps `cohort_participations` narrow (8-byte FK, composite PK `(user_id, cohort_id)`) while never leaking a guessable sequential id. Costs a UUID→id resolution on every admin path, served from the cache. |
| **D9** | **Read/write pool split, with an explicit "read from primary" escape hatch** | Single pool | `cmd/main.go:110-140`, `internal/participation/repo.go:148-152`. Callers that just wrote and immediately read (rewards-worker) use `GET .../cohorts/_consistent`. |
| **D10** | **Bulk uploads run in-process, not in a job system** | Temporal (designed in `docs/bulk-upload-redesign.md`, not built), SQS | Async ops die with the process. Mitigated by `MarkStaleOperationsFailed` on boot, which flipped 5 abandoned ops to FAILED in the last 30 days. |
| **D11** | **Archiving a base cohort is blocked if an enabled composite references it** | Allow, and let the composite silently change meaning | `internal/cohort/service.go:193-232`. Returns 409 with the blocking list, or cascades with `?cascade=disable_composites`. |


---

## 6. Codebase tour

### 6.1 Directory tree with purpose

```
cohort-service/
├── cmd/
│   ├── main.go                       API binary bootstrap: config → tracer → pools → S3 → Kafka →
│   │                                 services → linter hook → stale-op recovery → router → serve
│   └── evaluator/main.go             Evaluator bootstrap: config → tracer → pools → cache → ZEN →
│                                     startup validation → SQS → dedup → eval loop → Kafka consumer
├── internal/
│   ├── cohort/                       COHORT DEFINITIONS domain (the catalogue)
│   │   ├── model.go                  CohortDefinition + Create/Update DTOs + deepCopy
│   │   ├── repo.go                   pgx CRUD on cohort_definitions; scan helpers; 5s query timeout
│   │   ├── service.go                Validation, the triple-indexed DefinitionCache, 60s refresh
│   │   │                             loop, OnCacheRefresh callback, Archive + archive guard
│   │   ├── controller.go             Admin HTTP handlers + handleError status mapping
│   │   ├── interfaces.go             RepositoryInterface, CompositeReferenceChecker/Disabler
│   │   ├── errors.go                 Sentinel errors + ArchiveBlockedError
│   │   ├── service_test.go           28 tests
│   │   └── controller_test.go        14 tests
│   ├── participation/                MEMBERSHIP domain (the rows)
│   │   ├── model.go                  Participation, source constants, request/response DTOs
│   │   ├── repo.go                   Upsert / BulkUpsert / find-by-user / find-by-cohort / delete
│   │   ├── bulk_operation_repo.go    BulkOperation struct + CRUD + MarkStaleOperationsFailed
│   │   ├── batch_reader.go           BatchReader iface, slice + streaming-CSV impls, countCSVLines
│   │   ├── service.go                Read path, upsert, bulk pipeline, event publishing, shutdown
│   │   ├── controller.go             Public + admin HTTP handlers
│   │   ├── interfaces.go             Repo / BulkOpRepo / CohortServicer test seams
│   │   ├── errors.go                 Sentinel errors
│   │   └── *_test.go                 service 37, controller 20, batch_reader 6
│   ├── composite/                    DERIVED COHORTS (read-time boolean composition) — API binary only
│   │   ├── model.go                  Category, CompositeCohortDefinition, RuleExpression, DTOs
│   │   ├── evaluator.go              Evaluate() recursive boolean walk, validateExpression,
│   │   │                             collectLeafNames
│   │   ├── repo.go                   Category + definition CRUD; the LIKE-based archive-guard query
│   │   ├── service.go                CRUD, ResolveForCategory, activate/deactivate, leaf validation,
│   │   │                             EnabledReferencing / DisableEnabledReferencing (archive guard)
│   │   ├── controller.go             Public resolve + admin category/definition handlers
│   │   ├── surface_model.go          Surface, SurfacePriority, resolve DTOs
│   │   ├── surface_repo.go           Surface + priority CRUD + FindRankedDefinitionsForSurface
│   │   ├── surface_service.go        Surface/priority CRUD + the 3-gate ranked resolve
│   │   ├── surface_controller.go     Public resolve + admin surface/priority handlers
│   │   ├── linter.go                 LintStaleLeaves — periodic scan for dangling has() leaves
│   │   ├── interfaces.go             Repo ifaces + narrow metricsRecorder seams
│   │   ├── errors.go                 Sentinel errors
│   │   └── *_test.go                 service 37, surface_service 15, controller 18,
│   │                                 surface_controller 9, evaluator 7, linter 5, repo 1
│   ├── evaluator/                    RULE ENGINE — evaluator binary only
│   │   ├── config.go                 Typed config incl. dynamic attribute_sources / attribute_mapping
│   │   ├── consumer.go               Sarama consumer group; AttributeChangeEvent /
│   │   │                             TransformedEvent normalisation; event_name allow-list
│   │   ├── scram.go                  SASL-SCRAM client adapter for sarama
│   │   ├── dedup_buffer.go           Per-user 5s coalescing window with overflow bypass
│   │   ├── attribute_client.go       HTTP attribute fetch: query_params + pinot_query modes,
│   │   │                             retry, circuit breaker, 1 MB response cap
│   │   ├── attribute_cache.go        TTL + LRU cache keyed "userID:source"
│   │   ├── zen_evaluator.go          ZEN decision compile/evaluate; expression→graph JSON builder
│   │   ├── evaluation_loop.go        The orchestrator: tables→attrs→cohorts→fetch→evaluate→write
│   │   ├── membership_updater.go     Batch upsert SQL with manual-override protection; publishes
│   │   ├── cohort_external_event_handler.go  Generic SQS event → cohort assignment dispatcher
│   │   ├── signup_processor.go       EventProcessor for user.sign_up
│   │   ├── signup_split.go           The 4-arm deterministic CRC32 split table
│   │   ├── startup_validator.go      Pre-flight checks; hard-fails on unset kafka.enabled
│   │   └── *_test.go                 evaluation_loop 18, attribute_client 18, zen 10, dedup 8,
│   │                                 signup_split 8, signup_processor 7, external handler 6,
│   │                                 membership_updater 4, consumer 4, external_events_config 2
│   ├── backfill/                     STUB. controller.go + service.go, no routes, no logic.
│   ├── publisher/publisher.go        EventPublisher iface, KafkaPublisher, NoopPublisher
│   ├── storage/s3.go                 FileStorage iface + S3Client (Upload/Download/Delete)
│   ├── database/postgres.go          NewPostgresPool, NewReadPool, resolveReadConn (host:port aware)
│   ├── config/application_config.go  Typed config loader for the API binary
│   └── metrics/metrics.go            DogStatsD wrapper — every cohort.* metric is defined here
├── pkg/
│   ├── router/router.go              ALL routes + middleware + health/ready + auth client loading
│   └── model/pagination.go           Shared PaginationResponse
├── migrations/                       001..006, applied manually with psql
├── configs/
│   ├── config.json                   API binary, vance-core stage/prod
│   ├── evaluator.json                Evaluator binary
│   └── shivalik-config.json          SSFB deployment — note auth.enabled = false
├── observability/
│   ├── dashboards/cohort-service-dashboard.json
│   └── monitors/*.json               9 monitor definitions (source of truth for §15.6)
├── docs/                             TRDs and design docs — see §2.5 for which are real vs proposed
├── scripts/
│   ├── migrate_whitelist/main.go     JSON array of user ids → bulk upload
│   └── migrate_from_stage/main.go    MongoDB user_whitelist → cohorts + bulk uploads
├── test-csv/                         test_users.csv, test_users_1m.csv — bulk upload fixtures
├── Dockerfile                        API binary. Single stage; expects the binary built by CI.
├── Dockerfile.evaluator              Evaluator. Multi-stage, CGO_ENABLED=1 (ZEN needs cgo).
├── docker-compose.yaml               Local Postgres 16 + the API binary
├── Makefile                          build / run / run-local / test / lint / docker-*
└── .github/workflows/                8 workflows — see §17.5
```

### 6.2 Where to look when you need to change X

| I need to… | Go to |
|---|---|
| Add or change an HTTP route | `pkg/router/router.go` — every route in the service is declared in `Setup()` |
| Change what the public read returns | `internal/participation/service.go:118-238` (`getUserCohorts`) |
| Change how a membership write behaves | `internal/participation/repo.go:94-124` (`Upsert`) and `:279-330` (`BulkUpsert`) |
| Change what the rule engine may overwrite | `internal/evaluator/membership_updater.go:120-167` — **read D1 in §5.6 first** |
| Add a new attribute source (e.g. a new upstream API) | `configs/evaluator.json` → `attribute_sources._names` + a config block. Only code change needed is a new `request_format` in `internal/evaluator/attribute_client.go:142-149` if it isn't query-params or Pinot SQL. |
| Make a new table trigger evaluation | `configs/evaluator.json` → `attribute_mapping._tables` + an entry. No code change. |
| Add a rule-based cohort | No code. `POST /admin/api/v1/cohorts` with `rule_type`, `rule_expression`/`rule_decision_table`, `depends_on`, `params`, `enabled: true`. Picked up within 60 s by the cache refresh → `LoadDefinitions`. |
| Add a cohort driven by another service's event | Write an `EventProcessor` (`internal/evaluator/cohort_external_event_handler.go:81-84`), register it in `cmd/evaluator/main.go:202`, enable `external_events_sqs.enabled`. |
| Add a metric | `internal/metrics/metrics.go` — one method per metric, all no-op safe on a nil receiver |
| Add a monitor | Add a JSON file under `observability/monitors/` **and** create it in Datadog. The files are documentation; nothing applies them automatically. |
| Change the schema | Write `migrations/00N_*.sql`, apply by hand with `psql` (§7.9) |

### 6.3 Conventions the codebase follows

* **Sentinel errors + a single `handleError` switch per package.** Services return `errors.New`-style sentinels; controllers map them to HTTP codes in exactly one place (`internal/cohort/controller.go:142`, `internal/participation/controller.go:328`, `internal/composite/controller.go:172`). New error → add to the sentinel list *and* the switch, or it silently becomes a 500.
* **`context.WithTimeout` on every repository method**, set at the top of the function, `defer cancel()`. Defaults: 5 s (`internal/participation/repo.go:17`), 30 s for bulk (`:18`), 10 s for the evaluator's batch upsert and the cache refresh.
* **Never `SELECT *`.** Column lists are package-level consts (`allColumns`, `participationColumns`, `allDefColumns`, `allSurfaceColumns`, `allPriorityColumns`) shared between the query and the scan helper, so adding a column is a two-line change in one place.
* **Upsert, never read-then-write.** Every write is `INSERT ... ON CONFLICT DO UPDATE`, so concurrent writers cannot interleave.
* **`COUNT(*) OVER()` for pagination**, so the count and the page come from one query and one snapshot (`internal/cohort/repo.go:185`, `internal/participation/repo.go:214`).
* **Interfaces are declared by the consumer, not the producer.** `composite.metricsRecorder` (`internal/composite/interfaces.go:14-17`) declares only the two metric methods the composite layer uses, so its tests need no statsd.
* **Metrics client is nil-safe.** `func (c *Client) isNoop() bool { return c == nil || c.dd == nil }` (`internal/metrics/metrics.go:42`) — every call site can pass `nil`.
* **Comments explain *why*, at length.** This codebase has unusually good "why" comments; when something looks wrong, read the comment above it before changing it. Examples worth reading: `cmd/main.go:45-50` (the DD_TRACE_AGENT_URL fix), `internal/composite/repo.go:86-98` (LIKE wildcard escaping), `internal/evaluator/signup_processor.go:62-67` (why only the winning arm is written).

---

## 7. Data layer

### 7.1 The datastore

#### What's happening (plain English)

Everything this service knows lives in one PostgreSQL database called `cohort_db`. It is not a dedicated database server — it is a schema on a shared "common Postgres" instance that other services also use. There is a primary (which accepts writes) and a read replica (which only serves reads), and the service is wired to send the hot read traffic to the replica and everything else to the primary.

There is also an S3 bucket, but it holds nothing durable: it is a temporary parking spot for CSV files during a large bulk upload, and the file is deleted once processing succeeds.

#### How it works in code

Confirmed from a live production span (`operation_name:pgx.query`, `service:cohort-service`, `env:prod`):

| Property | Value |
|---|---|
| `db.system` | `postgresql` |
| `db.instance` | `cohort_db` |
| `db.user` | `cohort_service` |
| Reader endpoint | `vance-core-prod-london-01-common-pg-db-reader.internal.genorim.xyz:5432` |
| Writer endpoint | `vance-core-prod-london-01-common-pg-db-writer.internal.genorim.xyz:5432` |

Pool construction is in `internal/database/postgres.go`. The writer pool is built from the full DSN; the reader pool is built by **parsing the writer DSN and swapping the host**, so credentials are configured once:

```go
// internal/database/postgres.go:19
func resolveReadConn(writerDSN, readHost string) (*pgxpool.Config, error) {
	cfg, err := pgxpool.ParseConfig(writerDSN)
	...
	if h, p, splitErr := net.SplitHostPort(readHost); splitErr == nil { ... }
	cfg.ConnConfig.Host = host
	// pgconn precomputes ConnConfig.Fallbacks at parse time … Repoint them too —
	// otherwise a failed first attempt (such as TLS being unavailable) silently
	// falls back to the writer instead of the replica.
	for _, fb := range cfg.ConnConfig.Fallbacks {
		fb.Host = host
		if havePort { fb.Port = port }
	}
```

Pool sizing (`configs/config.json:41-53`):

| Pool | max_open | max_idle (pgx `MinConns`) | conn_max_lifetime |
|---|---|---|---|
| Writer (API) | 25 | 10 | 5 m |
| Reader (API) | 10 | 2 | 30 m |
| Writer + Reader (evaluator) | 10 | 5 | 5 m (`configs/evaluator.json:24-30`; the evaluator applies the *same* numbers to both pools — `cmd/evaluator/main.go:109-115`) |

#### Why it's built this way

> 💡 **Why:** the reader pool is deliberately *smaller* than the writer pool (10 vs 25) even though it takes ~96% of the query volume. The read query is a single indexed lookup with a p95 of 1.33 ms, so 10 connections sustain ~7,500 queries/s; the writer pool has to absorb bulk-upload fan-out (4 concurrent 500-row multi-row INSERTs) which holds connections for tens of milliseconds each.

> ⚠️ **Gotcha:** in pgx, `MaxConns` is a hard ceiling and `MinConns` is a *floor* of idle connections — it is not "max idle". The config key is named `max_idle_connections` and is passed to `cfg.MinConns` (`internal/database/postgres.go:65`, `:94`). The name is misleading; raising it raises the number of connections held open permanently.

> 🔥 **Incident risk:** `cmd/main.go:124-140`. If `database.read_host` is set and the replica is unreachable **at boot**, `logger.Fatal` kills the process and the container crash-loops. If the replica dies *after* boot, there is no fallback — every read fails, and the writer keeps happily serving `/health` so the container is never restarted. Recovery is manual: point `POSTGRES_READ_HOST` at the writer and redeploy.

**Sizing, backup and retention.** ❓ **Unverified** — no RDS instance in the Datadog inventory carries a `cohort` identifier; `cohort_db` is a database on one of the shared `vance-core-prod-london-01-common-pg-db-*` instances (the writer/reader hostnames above are the CNAMEs). Instance class, storage, backup window, PITR retention and snapshot policy are owned by the platform team and are not recorded in this repo. There is **no application-level retention or archival policy** for any of the three tables — nothing is ever deleted except by an explicit `DELETE /participations/:user_id` call (404 such calls in the last 30 days).

### 7.2 Entity-relationship diagrams

**Overall ERD**

```mermaid
erDiagram
    cohort_definitions ||--o{ cohort_participations : "cohort_id → id"
    cohort_definitions ||--o{ bulk_operations : "cohort_id → id"
    composite_cohort_categories ||--o{ composite_cohort_definitions : "category_id → id (RESTRICT)"
    composite_cohort_categories ||--o{ composite_cohort_surface_priorities : "category_id → id (RESTRICT)"
    composite_cohort_surfaces ||--o{ composite_cohort_surface_priorities : "surface_id → id (RESTRICT)"
    composite_cohort_definitions ||--o{ composite_cohort_surface_priorities : "composite_cohort_id → id (CASCADE)"
    cohort_definitions }|..|{ composite_cohort_definitions : "referenced BY NAME inside rule_expression JSONB (no FK)"
```

**What to look at:** the dotted relationship at the bottom is the important one. A composite cohort's rule refers to base cohorts **by name, inside a JSONB document**. Postgres knows nothing about that link — there is no foreign key, no index, and no referential integrity. Everything in §10.7 (the archive guard) and the stale-leaf linter exists to compensate for that missing constraint.

**Per-domain ERD — base cohorts (v0 + v1)**

```mermaid
erDiagram
    cohort_definitions {
        bigserial id PK
        uuid uuid UK
        varchar100 name UK
        text description
        varchar20 status
        jsonb metadata
        varchar255 created_by
        varchar255 updated_by
        timestamptz created_at
        timestamptz updated_at
        text rule_type
        text rule_expression
        jsonb rule_decision_table
        jsonb params
        text_array depends_on
        boolean enabled
    }
    cohort_participations {
        varchar256 user_id PK
        bigint cohort_id PK
        boolean is_active
        varchar20 source
        jsonb metadata
        timestamptz activated_at
        timestamptz deactivated_at
        timestamptz created_at
        timestamptz updated_at
    }
    bulk_operations {
        bigserial id PK
        uuid uuid UK
        varchar20 type
        bigint cohort_id FK
        varchar20 status
        integer total_records
        integer processed_records
        integer success_count
        integer failure_count
        jsonb error_details
        varchar255 initiated_by
        timestamptz started_at
        timestamptz completed_at
    }
    cohort_definitions ||--o{ cohort_participations : has
    cohort_definitions ||--o{ bulk_operations : tracks
```

**Per-domain ERD — composite + surface layer**

```mermaid
erDiagram
    composite_cohort_categories {
        bigserial id PK
        uuid uuid UK
        varchar100 name UK
        timestamptz created_at
        timestamptz updated_at
    }
    composite_cohort_definitions {
        bigserial id PK
        uuid uuid UK
        varchar100 composite_cohort_name UK
        bigint category_id FK
        jsonb rule_expression
        boolean enabled
        varchar100 sub_category
        varchar255 created_by
        varchar255 updated_by
        timestamptz created_at
        timestamptz updated_at
    }
    composite_cohort_surfaces {
        bigserial id PK
        uuid uuid UK
        varchar100 name UK
        text description
        varchar255 created_by
        varchar255 updated_by
        timestamptz created_at
        timestamptz updated_at
    }
    composite_cohort_surface_priorities {
        bigserial id PK
        uuid uuid UK
        bigint surface_id FK
        bigint category_id FK
        bigint composite_cohort_id FK
        int rank
        varchar255 created_by
        varchar255 updated_by
        timestamptz created_at
        timestamptz updated_at
    }
    composite_cohort_categories ||--o{ composite_cohort_definitions : scopes
    composite_cohort_surfaces ||--o{ composite_cohort_surface_priorities : ranks
    composite_cohort_categories ||--o{ composite_cohort_surface_priorities : scopes
    composite_cohort_definitions ||--o{ composite_cohort_surface_priorities : ranked_by
```


### 7.3 Full schemas, column by column

#### `cohort_definitions` — the cohort catalogue

DDL: `migrations/002_uuid_and_fk_migration.sql:9-24` plus `migrations/004_add_rule_columns.sql`. Read by every request; 86 ACTIVE rows in production.

| Column | Type | Null? | Default | Meaning in plain English | Example |
|---|---|---|---|---|---|
| `id` | `BIGSERIAL` | no | sequence | Internal primary key. **Never exposed** — `json:"-"` on the struct field (`internal/cohort/model.go:11`). Used as the FK target and the cache's `byID` key. | `47` |
| `uuid` | `UUID` | no | `gen_random_uuid()` | The external identifier. Serialised as `"id"` in every API response. | `1f66b1d4-6a3f-4c60-9f4e-5c9db0a9e2f1` |
| `name` | `VARCHAR(100)` | no | — | The cohort's name. Immutable after creation (no update path touches it). Must match `^[A-Z][A-Z0-9_]{0,99}$` (`internal/cohort/service.go:16`). | `PRIORITY_SUPPORT` |
| `description` | `TEXT` | yes | `NULL` | Free text for humans. Not used by any logic. | `Users entitled to priority support queue` |
| `status` | `VARCHAR(20)` | no | `'ACTIVE'` | Lifecycle. `CHECK (status IN ('ACTIVE','ARCHIVED'))`. Only `ACTIVE` rows enter the cache, so archiving hides all its memberships. | `ACTIVE` |
| `metadata` | `JSONB` | yes | `NULL` | Free-form string→string map. Two keys have behaviour: `layer` (filterable via `?layer=`) and `priority` (sorts the read response). Keys ≤ 50 chars, values ≤ 500 (`internal/cohort/service.go:493-503`). | `{"layer":"pricing","priority":"10"}` |
| `created_by` | `VARCHAR(255)` | no | — | Who created it. Free text supplied by the caller; not validated against any identity system. | `growth-ops@aspora.com` |
| `updated_by` | `VARCHAR(255)` | no | — | Who last changed it. Set to `created_by` on insert (`VALUES (…, $4, $4, …)`, `internal/cohort/repo.go:109`). | `sahil.kapoor@aspora.com` |
| `created_at` | `TIMESTAMPTZ` | no | `NOW()` | Insert time, DB clock. | `2026-06-14T09:12:03.441Z` |
| `updated_at` | `TIMESTAMPTZ` | no | `NOW()` | Last change. Set explicitly by the app with `time.Now().UTC()` on update, not by a trigger (`internal/cohort/repo.go:234`). | `2026-08-21T17:02:55.108Z` |
| `rule_type` | `TEXT` | yes | `NULL` | `'expression'`, `'decision_table'`, or NULL for a manually-managed cohort. `CHECK` constrained. | `expression` |
| `rule_expression` | `TEXT` | yes | `NULL` | A ZEN boolean expression. Mutually exclusive with `rule_decision_table` (enforced by `chk_rule_consistency`). | `total_completed_orders >= min_orders` |
| `rule_decision_table` | `JSONB` | yes | `NULL` | A full ZEN decision-graph JSON, passed verbatim to `engine.CreateDecision` (`internal/evaluator/zen_evaluator.go:65`). | `{"nodes":[…],"edges":[…]}` |
| `params` | `JSONB` | no | `'{}'` | Named constants merged into the evaluation context, so one expression template can be reused with different thresholds. Values must be JSON primitives or arrays of primitives (`internal/cohort/service.go:429-461`). The key `cohorts` is **reserved**. | `{"min_orders":3}` |
| `depends_on` | `TEXT[]` | no | `'{}'` | The attribute names this rule reads. Drives *whether the cohort is evaluated at all* for a given event. Required non-empty when `enabled = true`. | `{total_completed_orders}` |
| `enabled` | `BOOLEAN` | no | `FALSE` | "Evaluate this rule." `CHECK (NOT (enabled = TRUE AND rule_type IS NULL))`. | `true` |

**Constraints**

| Name | Definition | Why |
|---|---|---|
| `cohort_definitions_pkey` | PK on `id` | |
| `idx_cohort_definitions_uuid` | UNIQUE on `uuid` | External id lookups |
| `idx_cohort_definitions_name` | UNIQUE on `name` | Name is the human key; drives `23505` → `ErrCohortAlreadyExists` (`internal/cohort/repo.go:119`) |
| `chk_status` | `status IN ('ACTIVE','ARCHIVED')` | |
| `chk_rule_consistency` | all-NULL, **or** expression-only, **or** decision-table-only | Makes a half-configured rule impossible even if app validation is bypassed |
| `chk_enabled_requires_rule_type` | `NOT (enabled AND rule_type IS NULL)` | Prevents "enabled but nothing to evaluate" |

> ⚠️ **Gotcha:** there is **no index on `status`**, despite `CLAUDE.md` claiming one. `FindAllActive` (`internal/cohort/repo.go:313`) does `WHERE status = 'ACTIVE'` on every 60-second refresh in every instance. At 86 rows that is a trivial sequential scan; it will stay trivial for a long time. Do not "fix" it without measuring.

#### `cohort_participations` — the membership rows

DDL: `migrations/002_uuid_and_fk_migration.sql:27-43` plus `migrations/003_add_cohort_id_index.sql`. The hot table.

| Column | Type | Null? | Default | Meaning in plain English | Example |
|---|---|---|---|---|---|
| `user_id` | `VARCHAR(256)` | no | — | The user. Opaque string, validated only for length 1–256 (`internal/participation/service.go:85-90`). In practice a UUID. | `11a05e2b-4623-4f2b-ad37-3cfb06e7ac15` |
| `cohort_id` | `BIGINT` | no | — | FK to `cohort_definitions(id)`. The **internal** id, not the UUID. | `47` |
| `is_active` | `BOOLEAN` | no | `TRUE` | Currently a member? `false` rows are kept for audit and filtered out of the read path. | `true` |
| `source` | `VARCHAR(20)` | no | — | Who wrote this row. `CHECK (source IN ('MANUAL','BULK_UPLOAD','BACKFILL','RULE_ENGINE'))`. **Load-bearing** — see D1. | `RULE_ENGINE` |
| `metadata` | `JSONB` | yes | `NULL` | Per-membership free-form map. Same 50/500 char limits. Set only on the single-upsert path; bulk CSV writes `{}` and the evaluator writes nothing (leaves prior value). | `{"campaign":"aug_nri"}` |
| `activated_at` | `TIMESTAMPTZ` | yes | `NULL` | When the user *most recently became* active. Set by SQL `CASE`, never by the app. Preserved across repeated activations. | `2026-08-14T06:31:02.882Z` |
| `deactivated_at` | `TIMESTAMPTZ` | yes | `NULL` | When they most recently became inactive. Cleared to `NULL` on reactivation. | `NULL` |
| `created_at` | `TIMESTAMPTZ` | no | `NOW()` | First time this (user, cohort) pair ever existed. | `2026-07-02T11:44:19.006Z` |
| `updated_at` | `TIMESTAMPTZ` | no | `NOW()` | Last write. **On the evaluator path this only moves when `is_active` actually flips** (`internal/evaluator/membership_updater.go:160-164`) — a no-op re-evaluation leaves it untouched. On the API paths it always moves. | `2026-08-14T06:31:02.882Z` |

**Keys and indexes**

| Name | Definition | Which query it serves |
|---|---|---|
| `cohort_participations_pkey` | PK `(user_id, cohort_id)` | The `ON CONFLICT` target of every upsert; also serves `FindByUserAndCohort` |
| FK | `cohort_id REFERENCES cohort_definitions(id)` | No `ON DELETE` clause → default `NO ACTION`, so a definition can never be hard-deleted while memberships exist |
| `idx_participations_user_active` | `(user_id) WHERE is_active = true` | **The hot path.** `FindActiveByUser` (`internal/participation/repo.go:158`) and `FindActiveByUserAndCohorts` (`:183`) |
| `idx_participations_cohort_active` | `(cohort_id) WHERE is_active = true` | Counting/listing active members of one cohort |
| `idx_participations_cohort_id` | `(cohort_id)` — non-partial, created `CONCURRENTLY` in `migrations/003` | `FindByCohort` with `is_active=false` or no filter — the partial index above cannot serve those |
| `idx_participations_source` | `(source)` | The `?source=` filter on `GET /cohorts/:id/participations` |

> 💡 **Why partial indexes:** `WHERE is_active = true` keeps the index to just the live memberships. Deactivated rows are never deleted, so over time the table will hold substantially more dead than live rows; the partial index means the hot query's index stays proportional to *live* membership, not to total history.

> ⚠️ **Gotcha:** `idx_participations_cohort_id` and `idx_participations_cohort_active` overlap. The partial one is strictly narrower, so Postgres may pick either. Both are kept because the admin list endpoint can filter `is_active=false`, which the partial index cannot serve at all.

#### `bulk_operations` — bulk upload job tracking

DDL: `migrations/002_uuid_and_fk_migration.sql:46-66`.

| Column | Type | Null? | Default | Meaning in plain English | Example |
|---|---|---|---|---|---|
| `id` | `BIGSERIAL` | no | sequence | Internal PK | `9182` |
| `uuid` | `UUID` | no | `gen_random_uuid()` | The `operation_id` returned to the caller and used in `GET /operations/:operation_id` | `4de1c1e0-…` |
| `type` | `VARCHAR(20)` | no | — | `CHECK IN ('BULK_UPLOAD','BACKFILL')`. Only `BULK_UPLOAD` is ever written (`internal/participation/service.go:420`). | `BULK_UPLOAD` |
| `cohort_id` | `BIGINT` | no | — | FK to `cohort_definitions(id)`. The cohort being modified. | `47` |
| `status` | `VARCHAR(20)` | no | `'PENDING'` | `CHECK IN ('PENDING','IN_PROGRESS','COMPLETED','FAILED')`. §11.3. | `COMPLETED` |
| `total_records` | `INTEGER` | no | — | How many rows the caller submitted. For CSV this comes from `countCSVLines`, a newline scan (`internal/participation/batch_reader.go:118`). | `48500` |
| `processed_records` | `INTEGER` | no | `0` | Progress. Updated after **every batch**, so a poll shows live progress. Forced to `total_records` at the end. | `48500` |
| `success_count` | `INTEGER` | no | `0` | Sum of `RowsAffected()` across successful batches. | `48500` |
| `failure_count` | `INTEGER` | no | `0` | Rows in batches that errored or panicked, plus all unread rows after a read error. | `0` |
| `error_details` | `JSONB` | yes | `NULL` | Array of `{user_id, error}`. Capped at `MaxErrorDetails = 1000` (`internal/participation/service.go:21`) to bound memory and JSONB size. `user_id` is almost always empty — errors are recorded per *batch*, not per row. | `[{"user_id":"","error":"batch at offset 1000 failed: …"}]` |
| `initiated_by` | `VARCHAR(255)` | no | — | Caller-supplied identity. | `growth-ops@aspora.com` |
| `started_at` | `TIMESTAMPTZ` | no | `NOW()` | When the op row was created. Also the input to stale-op recovery. | `2026-08-31T08:14:00.221Z` |
| `completed_at` | `TIMESTAMPTZ` | yes | `NULL` | Set once, at terminal status. `NULL` means "still running (or abandoned)". | `2026-08-31T08:14:23.809Z` |

Indexes: `idx_bulk_operations_uuid` (UNIQUE), `idx_bulk_operations_status`, `idx_bulk_operations_cohort`.

> ⚠️ **Gotcha:** `BulkOperationRepository.FindByUUID` reads from **`r.pool`, the writer** (`internal/participation/bulk_operation_repo.go:111`), not `r.readPool` — even though the struct holds a reader. This is arguably correct (you want to see your own async progress without replica lag) but it is inconsistent with every other read in the codebase and is not commented. 27 calls in 30 days, so the cost is nil.

#### `composite_cohort_categories`

DDL: `migrations/005_create_composite_cohort_tables.sql:10-18`.

| Column | Type | Null? | Default | Meaning | Example |
|---|---|---|---|---|---|
| `id` | `BIGSERIAL` | no | sequence | Internal PK | `3` |
| `uuid` | `UUID` | no | `gen_random_uuid()` | External id | `a3f2…` |
| `name` | `VARCHAR(100)` | no | — | The namespace. Lowercase slug `^[a-z][a-z0-9_]{0,99}$` (`internal/composite/service.go:20`). This is the value callers pass as `?category=`. | `nri_cross_sell` |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | no | `NOW()` | Audit. **No `created_by`/`updated_by`** on this table, unlike every other. | |

Indexes: `idx_composite_categories_uuid` (UNIQUE), `idx_composite_categories_name` (UNIQUE).

#### `composite_cohort_definitions`

DDL: `migrations/005_create_composite_cohort_tables.sql:20-34`, **plus a `sub_category VARCHAR(100)` column that no migration in this repo creates** (see the gotcha below).

| Column | Type | Null? | Default | Meaning | Example |
|---|---|---|---|---|---|
| `id` | `BIGSERIAL` | no | sequence | Internal PK | `12` |
| `uuid` | `UUID` | no | `gen_random_uuid()` | External id | `7c91…` |
| `composite_cohort_name` | `VARCHAR(100)` | no | — | The derived cohort's name. Same uppercase regex as base cohorts, and globally unique across composites — but **not** checked against base cohort names, so a composite may shadow a base name. | `NOT_HAS_FIRST_TRANSFER` |
| `category_id` | `BIGINT` | no | — | FK → `composite_cohort_categories(id)` `ON DELETE RESTRICT` | `3` |
| `rule_expression` | `JSONB` | no | — | The boolean tree. Exactly one of `and` / `or` / `not` / `has` per node. Leaves name **base** cohorts only. | `{"not":{"has":"HAS_FIRST_TRANSFER"}}` |
| `enabled` | `BOOLEAN` | no | `TRUE` | Whether reads consider it. Toggled only via `/activate` and `/deactivate`. | `true` |
| `sub_category` | `VARCHAR(100)` | yes | `NULL` | An optional, **un-indexed**, non-taxonomy label echoed back by the surface resolve API. Lowercase slug. `null`/omitted/`""` all store NULL. | `premium_tier` |
| `created_by` / `updated_by` | `VARCHAR(255)` | no | — | Audit | `product@aspora.com` |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | no | `NOW()` | Audit | |

Indexes: `idx_composite_defs_uuid` (UNIQUE), `idx_composite_defs_name` (UNIQUE on `composite_cohort_name`), `idx_composite_defs_category` (on `category_id`).

> 🔥 **Incident risk:** `docs/readme_composite_cohort.md:101` says `sub_category` was "added in migration 007", but **`migrations/` contains only 001–006**. Every read of this table selects `d.sub_category` (`internal/composite/repo.go:33`, `:38`, `:297`), so a fresh environment built from the migration files alone will fail *every* composite query with `column d.sub_category does not exist` — including the read-time linter that runs on the 60-second cache refresh. Production has the column (composite surface resolves succeed, 1.70 M in 30 days), so it was applied out of band. **The missing migration file must be written before anyone rebuilds an environment from scratch.** See §21.

#### `composite_cohort_surfaces`

DDL: `migrations/006_create_surface_prioritization_tables.sql:10-21`.

| Column | Type | Null? | Default | Meaning | Example |
|---|---|---|---|---|---|
| `id` | `BIGSERIAL` | no | sequence | Internal PK | `2` |
| `uuid` | `UUID` | no | `gen_random_uuid()` | External id | `b41c…` |
| `name` | `VARCHAR(100)` | no | — | The screen/experience. Lowercase slug (`internal/composite/surface_service.go:13`). Passed as `?surface=`. | `home` |
| `description` | `TEXT` | yes | `NULL` | Free text. Scanned via `*string` and flattened to `""` when NULL (`internal/composite/surface_repo.go:29-34`). | `App home screen hero card` |
| `created_by` / `updated_by` | `VARCHAR(255)` | no | — | Audit; `updated_by` seeded from `created_by` on insert | `product@aspora.com` |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | no | `NOW()` | Audit | |

Indexes: `idx_composite_surfaces_uuid` (UNIQUE), `idx_composite_surfaces_name` (UNIQUE).

#### `composite_cohort_surface_priorities`

DDL: `migrations/006_create_surface_prioritization_tables.sql:23-39`.

| Column | Type | Null? | Default | Meaning | Example |
|---|---|---|---|---|---|
| `id` | `BIGSERIAL` | no | sequence | Internal PK | `41` |
| `uuid` | `UUID` | no | `gen_random_uuid()` | External id | `d0aa…` |
| `surface_id` | `BIGINT` | no | — | FK → `composite_cohort_surfaces(id)` `ON DELETE RESTRICT` | `2` |
| `category_id` | `BIGINT` | no | — | FK → `composite_cohort_categories(id)` `ON DELETE RESTRICT`. **Denormalised** — also derivable from the definition. | `3` |
| `composite_cohort_id` | `BIGINT` | no | — | FK → `composite_cohort_definitions(id)` `ON DELETE CASCADE` | `12` |
| `rank` | `INT` | no | — | Precedence. **Lower wins.** Not unique per surface — two composites may share a rank; the tie-break is `composite_cohort_name ASC` (`internal/composite/surface_repo.go:304`). | `1` |
| `created_by` / `updated_by` | `VARCHAR(255)` | no | — | Audit | |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | no | `NOW()` | Audit | |

Indexes: `idx_surface_prio_uuid` (UNIQUE), `idx_surface_prio_unique` (UNIQUE on `(surface_id, composite_cohort_id)` — a composite is ranked at most once per surface; drives `23505` → `ErrPriorityExists`), `idx_surface_prio_lookup` (`(surface_id, category_id, rank)` — the hot resolve path).

> 💡 **Why `category_id` is denormalised here:** it lets the create-priority guardrail (`internal/composite/surface_service.go:149`) and the resolve join both work without a second lookup, and it lets `FindRankedDefinitionsForSurface` add the defence-in-depth predicate `AND d.category_id = p.category_id` (`internal/composite/surface_repo.go:302`) so a composite that was *moved* to a different category silently drops out of the ranking rather than mis-ranking.

> ⚠️ **Gotcha:** `ON DELETE CASCADE` on `composite_cohort_id` but `RESTRICT` on the other two. Deleting a composite definition silently removes all its surface rankings. Deleting a surface or a category is blocked.


### 7.4 Enums and status values — every possible value

| Field | Value | Meaning | Who sets it | Transitions to |
|---|---|---|---|---|
| `cohort_definitions.status` | `ACTIVE` | In the cache; memberships visible; can be a composite rule leaf | `POST /cohorts` (hardcoded in the INSERT, `internal/cohort/repo.go:109`), `PUT /activate` | `ARCHIVED` |
| | `ARCHIVED` | Row survives; dropped from the cache; **all its memberships become invisible** | `PUT /archive` | `ACTIVE` |
| `cohort_definitions.rule_type` | `NULL` | Manually-managed cohort. The evaluator ignores it. | default | `expression`/`decision_table` |
| | `expression` | `rule_expression` holds a ZEN boolean expression | admin API | any |
| | `decision_table` | `rule_decision_table` holds a ZEN decision graph | admin API | any |
| `cohort_definitions.enabled` | `false` | Rule not evaluated (default) | default | `true` |
| | `true` | Rule compiled into a ZEN decision and evaluated. Requires `rule_type` + a rule + non-empty `depends_on`. | admin API | `false` |
| `cohort_participations.is_active` | `true` | Member. Returned by reads. | any write path | `false` |
| | `false` | Ex-member. Row retained; invisible to reads. | any write path | `true` |
| `cohort_participations.source` | `MANUAL` | Written by `PUT /participations/:user_id` or `PUT /by-name/…`. **Immune to the rule engine.** | `internal/participation/service.go:332` | never changes once set (the evaluator's SQL preserves it) |
| | `BULK_UPLOAD` | Written by `POST /bulk-upload`. **Also immune.** | `internal/participation/service.go:570`, `:581`, `batch_reader.go:105` | as above |
| | `BACKFILL` | Reserved. Accepted by the `CHECK` and by the `?source=` filter, but **nothing in the codebase ever writes it**. | nobody | n/a |
| | `RULE_ENGINE` | Written by the evaluator and by the external-event SQS handler. The only source the evaluator will overwrite. | `internal/evaluator/membership_updater.go:137` | can be overwritten by MANUAL/BULK_UPLOAD |
| `bulk_operations.type` | `BULK_UPLOAD` | The only value ever written | `internal/participation/service.go:420`, `:489` | terminal |
| | `BACKFILL` | Allowed by the `CHECK`, never written | nobody | n/a |
| `bulk_operations.status` | `PENDING` | Row created, work not started | `internal/participation/service.go:422` | `IN_PROGRESS`, `FAILED` |
| | `IN_PROGRESS` | Batches running; `processed_records` climbing | `internal/participation/service.go:589` | `COMPLETED`, `FAILED` |
| | `COMPLETED` | Finished with failure ratio ≤ `failure_threshold_percent` (10 %) | `internal/participation/service.go:697` | terminal |
| | `FAILED` | Read error, or failure ratio > 10 %, or an early error (S3 upload, CSV header), or abandoned and swept on boot | `:698-700`, `:728` | terminal |
| `composite_cohort_definitions.enabled` | `true` | Returned by resolve; blocks archiving of its leaf base cohorts | create (DB default), `PUT /activate` | `false` |
| | `false` | Ignored by resolve; does not block archiving | `PUT /deactivate`, cascade disable | `true` |

### 7.5 Table → flow cross-reference matrix

R = read, W = write, — = untouched.

| Flow (§10) | `cohort_definitions` | `cohort_participations` | `bulk_operations` | `composite_cohort_categories` | `composite_cohort_definitions` | `composite_cohort_surfaces` | `..._surface_priorities` |
|---|---|---|---|---|---|---|---|
| §10.1 Read user cohorts | R (via cache) | R | — | — | — | — | — |
| §10.2 Read single membership | R (cache, DB fallback) | R | — | — | — | — | — |
| §10.3 Upsert participation (UUID / by-name) | R (cache, DB fallback) | **W** | — | — | — | — | — |
| §10.4 Bulk upload | R (cache, DB fallback) | **W** | **W** | — | — | — | — |
| §10.5 Composite resolve (`/composite-cohorts`) | R (cache: active names) | R (via §10.1) | — | R | R | — | — |
| §10.6 Surface resolve (`/composite-cohorts/resolve`) | R (via §10.1) | R (via §10.1) | — | R | R | R | R |
| §10.7 Archive / activate cohort | **W** | — | — | R (join) | R + **W** (cascade) | — | — |
| §10.8 Definition cache refresh (60 s, both binaries) | R | — | — | — | — | — | — |
| §10.9 Stale-leaf linter (piggybacks on 10.8) | R (cache) | — | — | R (join) | R | — | — |
| §10.10 Evaluator: Kafka → evaluate → write | R (cache) | R (active names) + **W** | — | — | — | — | — |
| §10.11 External-event SQS → assign (disabled) | R (cache, DB fallback) | **W** | — | — | — | — | — |
| §10.12 Stale bulk-op recovery (boot) | — | — | **W** | — | — | — | — |
| §10.13 Delete participation | R (cache, DB fallback) | **W** (hard delete) | — | — | — | — | — |
| §10.14 Admin definition CRUD | R + **W** | — | — | — | — | — | — |
| §10.15 Admin composite/surface CRUD | R (leaf validation) | — | — | R + **W** | R + **W** | R + **W** | R + **W** |
| §10.16 Bulk op status poll | R (cache) | — | R | — | — | — | — |

Every table is written by at least one flow and read by at least one flow. Every entry point in the Phase-0 inventory appears in at least one row.

### 7.6 Caching

#### What's happening (plain English)

There are exactly two caches, and one of them isn't a cache in the usual sense.

The first is the **cohort catalogue**: both binaries keep all 86 active cohort definitions in memory and reload them from the database once a minute. This is why answering "which cohorts is this user in?" needs only a single database query — the names, descriptions and metadata come from local memory. If the reload fails, the old copy keeps being served indefinitely; there is no expiry.

The second is the evaluator's **attribute cache**: when it fetches a user's data from Beacon it keeps the answer for 15 seconds, so a burst of events for one user doesn't hammer Beacon.

There is **no cache at all** in the composite / surface layer — every request reads those tables fresh.

#### How it works in code

| | Definition cache | Attribute cache |
|---|---|---|
| Type | `cohort.DefinitionCache` (`internal/cohort/service.go:507-638`) | `evaluator.AttributeCache` (`internal/evaluator/attribute_cache.go`) |
| Where | Both binaries | Evaluator only |
| Key(s) | Triple-indexed: `byName map[string]`, `byUUID map[string]`, `byID map[int64]`, plus an `enabledRuleBased []*CohortDefinition` slice | `userID + ":" + source` |
| Population | `SELECT … WHERE status='ACTIVE'` (`internal/cohort/repo.go:313`), synchronous at boot then every 60 s | Lazily, on fetch miss |
| Eviction | None. `ReplaceAll` swaps the whole map atomically under a write lock. | TTL 15 s **and** LRU at 100,000 entries (`container/list`-backed) |
| TTL | **None — fail-static.** A failed refresh keeps the last-good snapshot forever. | 15 s (`evaluator.attribute_cache_ttl`) |
| Invalidation | Write-through on create/update/activate (`cache.Set`) and archive (`cache.Remove`), plus the 60 s full replace | None — TTL only |
| Miss behaviour | `GetByUUID`/`GetByName` fall through to the repository (`internal/cohort/service.go:87`, `:100`) | Fetch from the source |
| Measured hit rate (30 d, prod) | **99.976 %** — 1,327,449 hits vs 23 misses | ⚠️ Not instrumented |
| Measured size | 86 entries (`cohort.definition.cache.size`) | ⚠️ Not instrumented |

Reads return **deep copies** (`internal/cohort/model.go:36-55`) so a caller cannot mutate the shared cache — with one deliberate exception: `GetEnabledRuleBased()` returns shared pointers because it is on the evaluator's per-event hot path and the definitions are immutable between atomic replacements (`internal/cohort/service.go:553-562`).

#### Why it's built this way

> 💡 **Why fail-static rather than fail-empty:** a stale catalogue serves *slightly wrong* names and metadata. An empty catalogue makes `GetCachedByID` return `nil` for every row, the read loop `continue`s past every membership (`internal/participation/service.go:168-172`), and **every user in the platform gets an empty cohort list** — silently, with HTTP 200. Fail-static is strictly safer.

> 🔥 **Incident risk:** the trade is that staleness is invisible. `cohort.definition.cache.refresh.failure` exists precisely to expose it, and monitor 114326795 pages on ≥ 1 failure in 15 minutes. **That metric has zero data points in the last 30 days in production**, meaning either no refresh has ever failed, or the metric is not reaching Datadog. Given the DogStatsD gap documented in §13.10, treat "no data" here as weaker evidence than it looks — the monitor is in `No Data` state, and `notify_no_data` is `false`.

> ⚠️ **Gotcha:** archiving a cohort calls `cache.Remove(def.Name)` on **the instance that served the request only** (`internal/cohort/service.go:230`). The other three instances keep serving that cohort until their own 60-second refresh. Expect up to 60 s of divergence between instances after any definition change. The same applies to create/update.

### 7.7 Data volumes and growth

| Signal | Value | Query |
|---|---|---|
| Active cohort definitions | **86** | `avg:cohort.definition.cache.size{env:prod}` (last, 30 d) |
| Participation rows written, 30 d — manual | **1,300,236** metric increments (see §13.10 for the 2× caveat; APM says 2,601,002 upsert requests) | `sum:cohort.participation.write{env:prod} by {source}.as_count()` |
| Participation rows written, 30 d — bulk | **988,008** records processed across **24,767** operations | `sum:cohort.bulk.records_processed{env:prod}.as_count()`, `sum:cohort.bulk.operation{env:prod} by {outcome}.as_count()` |
| Participation rows written, 30 d — rule engine | **1,851,248** matched + 1,848,319 unmatched rule evaluations → 3,699,460 membership-change events published | `sum:cohort.evaluator.rule_evaluated{env:prod} by {outcome}.as_count()`, `sum:cohort.evaluator.publish_events{env:prod} by {outcome}.as_count()` |
| Distinct cohorts the evaluator matched, 30 d | 7 (see §13.8) | `top(sum:cohort.evaluator.rule_evaluated{env:prod,outcome:matched} by {cohort}.as_count(), 15, 'sum', 'desc')` |

⚠️ **Not instrumented — no metric exists for the row count of any table.** There is no `cohort.participations.total`, no table-size gauge, and no RDS instance in Datadog tagged for `cohort_db`, so table size, index bloat, dead-tuple ratio and storage growth are all invisible from telemetry. **Suggested addition:** a cheap gauge emitted from the 60-second cache-refresh tick — `SELECT reltuples FROM pg_class WHERE relname IN ('cohort_participations','cohort_definitions','bulk_operations')` → `cohort.table.rows{table}`. `reltuples` is an estimate and costs nothing.

**Hot table:** `cohort_participations`, unambiguously — 65.6 M `pgx.query` spans from cohort-service in 30 days, virtually all of them the single-user read.

**Archival:** none. Deactivated participations, completed bulk operations and their `error_details` JSONB all accumulate forever. At current bulk volume (~1 M records/30 d) and ~25 k operations/30 d this is not yet a problem, but there is no plan of record for when it becomes one.

### 7.8 Sample rows (anonymised)

A real entity in four different states.

**`cohort_definitions` — a manually-managed cohort**

```
id                  | 47
uuid                | 1f66b1d4-6a3f-4c60-9f4e-5c9db0a9e2f1
name                | PRIORITY_SUPPORT
description         | Users routed to the priority support queue
status              | ACTIVE
metadata            | {"layer": "support", "priority": "10"}
created_by          | growth-ops@aspora.com
updated_by          | growth-ops@aspora.com
created_at          | 2026-06-14 09:12:03.441+00
updated_at          | 2026-06-14 09:12:03.441+00
rule_type           | NULL
rule_expression     | NULL
rule_decision_table | NULL
params              | {}
depends_on          | {}
enabled             | f
```

**`cohort_definitions` — a rule-based cohort (the highest-volume one in production)**

```
id                  | 61
uuid                | 9b2c0f18-7c41-4b0f-8ab2-1d2e37f4c001
name                | HAS_FIRST_TRANSFER
description         | User has completed at least one transfer
status              | ACTIVE
metadata            | {"layer": "activation"}
rule_type           | expression
rule_expression     | has_first_transfer
rule_decision_table | NULL
params              | {}
depends_on          | {has_first_transfer}
enabled             | t
```
*(the `has_first_transfer` attribute is produced by the `beacon_pinot` source running
`SELECT 1 FROM orders WHERE owner_id = '{{user_id}}' AND (status = 'COMPLETED' OR sub_state = 'CNR_RESERVED_WAIT') LIMIT 1`,
reduced with `exists` → boolean — `configs/evaluator.json:94-100`.)*

**`cohort_participations` — three states of one user**

```
-- (a) active, written by a human
user_id        | 11a05e2b-4623-4f2b-ad37-3cfb06e7ac15
cohort_id      | 47
is_active      | t
source         | MANUAL
metadata       | {"reason": "vip escalation"}
activated_at   | 2026-08-14 06:31:02.882+00
deactivated_at | NULL
created_at     | 2026-08-14 06:31:02.882+00
updated_at     | 2026-08-14 06:31:02.882+00

-- (b) deactivated by a bulk 'remove' upload — row kept, not deleted
user_id        | 11a05e2b-4623-4f2b-ad37-3cfb06e7ac15
cohort_id      | 52
is_active      | f
source         | BULK_UPLOAD
metadata       | {}
activated_at   | 2026-07-02 11:44:19.006+00
deactivated_at | 2026-08-20 15:03:41.220+00
created_at     | 2026-07-02 11:44:19.006+00
updated_at     | 2026-08-20 15:03:41.220+00

-- (c) written and owned by the rule engine
user_id        | 11a05e2b-4623-4f2b-ad37-3cfb06e7ac15
cohort_id      | 61
is_active      | t
source         | RULE_ENGINE
metadata       | NULL
activated_at   | 2026-08-03 19:22:07.774+00
deactivated_at | NULL
created_at     | 2026-08-03 19:22:07.774+00
updated_at     | 2026-08-03 19:22:07.774+00
```

**`bulk_operations` — a completed async CSV upload**

```
id                | 9182
uuid              | 4de1c1e0-8a44-4c2f-9d55-6b0a4f7cd311
type              | BULK_UPLOAD
cohort_id         | 47
status            | COMPLETED
total_records     | 48500
processed_records | 48500
success_count     | 48500
failure_count     | 0
error_details     | []
initiated_by      | growth-ops@aspora.com
started_at        | 2026-08-31 08:14:00.221+00
completed_at      | 2026-08-31 08:14:23.809+00
```

**`composite_cohort_definitions` — a real composite observed in production logs**

```
id                    | 12
uuid                  | 7c91b0a2-3f5e-4d18-a0b7-9c1d2e3f4a5b
composite_cohort_name | NOT_HAS_FIRST_TRANSFER
category_id           | 3        -- e.g. 'nri_cross_sell'
rule_expression       | {"not": {"has": "HAS_FIRST_TRANSFER"}}
enabled               | t
sub_category          | NULL
created_by            | product@aspora.com
```

*(`NOT_HAS_FIRST_TRANSFER`, `SEND_PLUS_V1_COHORT`, `NRI_SHIVALIK_ONBOARDING` and `NRE_ELIGIBLE` were all observed together in a live `canvas-service` log line: `Composite cohorts: [SEND_PLUS_V1_COHORT, NRI_SHIVALIK_ONBOARDING, NOT_HAS_FIRST_TRANSFER, NRE_ELIGIBLE]`.)*

### 7.9 Migrations and safe schema change

#### What's happening (plain English)

There is no migration tool. Migrations are SQL files in a folder, numbered, and someone runs them by hand against the database with `psql`. Nothing records which have been applied. The only automatic one is `001`, which docker-compose mounts as a Postgres init script for local development.

#### How it works in code

```bash
psql cohort_db < migrations/002_uuid_and_fk_migration.sql
psql cohort_db < migrations/003_add_cohort_id_index.sql
psql cohort_db < migrations/004_add_rule_columns.sql
psql cohort_db < migrations/005_create_composite_cohort_tables.sql
psql cohort_db < migrations/006_create_surface_prioritization_tables.sql
# 007 (sub_category) DOES NOT EXIST as a file — see the incident-risk note in §7.3
```

`docker-compose.yaml:12` mounts only `001` into `/docker-entrypoint-initdb.d/`.

The evaluator has a partial safety net: `validateDBSchema` (`internal/evaluator/startup_validator.go:84-114`) queries `information_schema.columns` for the six rule columns and refuses to start if any is missing — with the error text *"run migration 004"*. The API binary has no such check.

#### Why it's built this way

> 💡 **Why:** the service was built pre-production, and `002` freely drops and recreates all three tables (`migrations/002_uuid_and_fk_migration.sql:4-6`, comment: *"WARNING: Drops and recreates all tables. Pre-production only."*). That was fine then. It is now a live service with millions of rows.

**Rules for making a safe schema change here**

1. **Never** re-run `002`. It is a destructive reset and there is no guard against running it.
2. Write the migration as a file, numbered, even if you apply it by hand. The `sub_category` incident is what happens otherwise.
3. Additive only, in this order: (a) add a nullable column with a default, (b) deploy code that writes it, (c) deploy code that reads it, (d) backfill, (e) only then add `NOT NULL`.
4. Index creation on `cohort_participations` **must** use `CREATE INDEX CONCURRENTLY IF NOT EXISTS` — `migrations/003` is the template. A plain `CREATE INDEX` takes an `ACCESS EXCLUSIVE`-adjacent lock that blocks every write, and this table takes writes from four API instances plus the evaluator.
5. Adding a column to `cohort_definitions` means adding it to `allColumns` **and** `definitionScanTargets.pointers()` in the same commit (`internal/cohort/repo.go:28`, `:39-58`) — they are positionally coupled and a mismatch is a runtime scan error on every read, not a compile error.
6. Deploy both binaries. They share `internal/cohort` and both run `FindAllActive` with the same column list. A schema change deployed to only one of them breaks the other's cache refresh — which fails **silently, fail-static** (§7.6).
7. Before touching `cohort_participations`' upsert SQL, read D1 in §5.6 and `internal/evaluator/membership_updater.go:118-167`.


---

## 8. API surface

All routes are declared in one function: `router.Setup` (`pkg/router/router.go:24-120`). It registers **38 handlers** across three groups; the table below collapses the composite/surface CRUD families into single rows, so it shows 32.

### 8.1 Route catalogue at a glance

Volumes are 30-day production totals from `sum:trace.http.request.hits{service:cohort-service,env:prod} by {resource_name}.as_count()`; latency from `p50/p95/p99:trace.http.request{...} by {resource_name}`.

| # | Method | Path | Auth | 30-d calls | p50 | p95 | p99 | Flow |
|---|---|---|---|---|---|---|---|---|
| 1 | GET | `/cohort-service/api/v1/health` | none | 2,074,567 | 1.24 ms | 2.48 ms | 6.97 ms | §8.5 |
| 2 | GET | `/cohort-service/api/v1/ready` | none | 0 | — | — | — | §8.5 |
| 3 | GET | `/cohort-service/api/v1/users/:user_id/cohorts` | public client | **44,828,026** | 0.91 ms | 1.43 ms | 2.10 ms | §10.1 |
| 4 | GET | `/cohort-service/api/v1/users/:user_id/cohorts/_consistent` | public client | 44,223 | 3.27 ms | 8.22 ms | 16.04 ms | §10.1 |
| 5 | GET | `/cohort-service/api/v1/users/:user_id/cohorts/:cohort_id` | public client | 4,766,157 | 0.92 ms | 1.78 ms | 2.97 ms | §10.2 |
| 6 | GET | `/cohort-service/api/v1/users/:user_id/composite-cohorts` | public client | **0** | — | — | — | §10.5 |
| 7 | GET | `/cohort-service/api/v1/users/:user_id/composite-cohorts/resolve` | public client | 3,172,324 | 2.84 ms | 4.55 ms | 5.06 ms | §10.6 |
| 8 | POST | `/cohort-service/admin/api/v1/cohorts` | admin client | 12 | 10.36 ms | 10.37 ms | 10.37 ms | §10.14 |
| 9 | GET | `/cohort-service/admin/api/v1/cohorts` | admin client | 277 | 2.04 ms | 2.63 ms | 2.63 ms | §10.14 |
| 10 | GET | `/cohort-service/admin/api/v1/cohorts/:cohort_id` | admin client | 367 | 0.08 ms | 0.14 ms | 0.15 ms | §10.14 |
| 11 | PUT | `/cohort-service/admin/api/v1/cohorts/:cohort_id` | admin client | 1 | 8.29 ms | 8.29 ms | 8.29 ms | §10.14 |
| 12 | PUT | `/cohort-service/admin/api/v1/cohorts/:cohort_id/archive` | admin client | 0 | — | — | — | §10.7 |
| 13 | PUT | `/cohort-service/admin/api/v1/cohorts/:cohort_id/activate` | admin client | 0 | — | — | — | §10.7 |
| 14 | PUT | `/cohort-service/admin/api/v1/cohorts/:cohort_id/participations/:user_id` | admin client | 1,588,601 | 8.02 ms | 24.55 ms | 45.59 ms | §10.3 |
| 15 | PUT | `/cohort-service/admin/api/v1/cohorts/by-name/:cohort_name/participations/:user_id` | admin client | 1,012,401 | 8.49 ms | 27.16 ms | 50.40 ms | §10.3 |
| 16 | DELETE | `/cohort-service/admin/api/v1/cohorts/:cohort_id/participations/:user_id` | admin client | 404 | 6.10 ms | 7.15 ms | 7.26 ms | §10.13 |
| 17 | GET | `/cohort-service/admin/api/v1/cohorts/:cohort_id/participations` | admin client | 1,554 | 60.24 ms | **159.20 ms** | **164.00 ms** | §10.14 |
| 18 | POST | `/cohort-service/admin/api/v1/cohorts/:cohort_id/bulk-upload` | admin client | 51,656 | 28.42 ms | 68.29 ms | 104.72 ms | §10.4 |
| 19 | GET | `/cohort-service/admin/api/v1/operations/:operation_id` | admin client | 27 | 2.11 ms | 9.96 ms | 14.59 ms | §10.16 |
| 20 | POST | `…/composite-cohort-categories` | admin client | 0 | — | — | — | §10.15 |
| 21 | GET | `…/composite-cohort-categories` | admin client | 0 | — | — | — | §10.15 |
| 22 | GET | `…/composite-cohort-categories/:category_id` | admin client | 0 | — | — | — | §10.15 |
| 23 | DELETE | `…/composite-cohort-categories/:category_id` | admin client | 0 | — | — | — | §10.15 |
| 24 | POST | `…/composite-cohorts` | admin client | 0 | — | — | — | §10.15 |
| 25 | GET | `…/composite-cohorts` | admin client | 0 | — | — | — | §10.15 |
| 26 | GET | `…/composite-cohorts/:composite_id` | admin client | 0 | — | — | — | §10.15 |
| 27 | PUT | `…/composite-cohorts/:composite_id` | admin client | 0 | — | — | — | §10.15 |
| 28 | DELETE | `…/composite-cohorts/:composite_id` | admin client | 0 | — | — | — | §10.15 |
| 29 | PUT | `…/composite-cohorts/:composite_id/activate` | admin client | 0 | — | — | — | §10.15 |
| 30 | PUT | `…/composite-cohorts/:composite_id/deactivate` | admin client | 0 | — | — | — | §10.15 |
| 31 | POST/GET/DELETE | `…/composite-cohort-surfaces[/:surface_id]` | admin client | 0 | — | — | — | §10.15 |
| 32 | POST/GET/PUT/DELETE | `…/composite-cohort-surfaces/:surface_id/priorities[/:priority_id]` | admin client | 0 | — | — | — | §10.15 |

**How to read this:** three endpoints carry 96 % of the traffic (rows 3, 5, 7). All of the composite/surface *admin* endpoints show zero calls in 30 days — the definitions are managed rarely enough that no call landed in the window, while the *read* side (row 7) does 3.17 M. Row 6 (`/composite-cohorts`, the non-surface variant) has **never been called in production** — it is dead API surface (§19.3). Rows 12 and 13 (archive/activate) have also never been called: no cohort has been archived in production in the last 30 days.

> ⚠️ **Gotcha:** rows 12, 13, 20–32 having zero traffic does **not** mean the code paths are unused — it means no *HTTP* call arrived. The composite resolve path (row 7) exercises the composite tables 3.17 M times, and the stale-leaf linter reads them 39,457 times.

### 8.2 Authentication

#### What's happening (plain English)

Every caller is a service, not a person. Each one is issued a shared bearer token; the service holds a map of `client-id → token` and checks the incoming token against it. There are two separate maps: one for the read endpoints, one for the admin endpoints, so a service that only needs to read cannot be given write access by accident.

#### How it works in code

```go
// pkg/router/router.go:46
if commonsConfig.GetBool("auth.enabled") {
    clients := loadAuthorisedClients("auth.clients")
    api.Use(middleware.AuthHandler(clients))
}
...
// pkg/router/router.go:66
if commonsConfig.GetBool("auth.enabled") {
    adminClients := loadAuthorisedClients("auth.admin_clients")
    if len(*adminClients) == 0 {
        adminClients = loadAuthorisedClients("auth.clients")   // fallback
    }
    admin.Use(middleware.AuthHandler(adminClients))
}
```

`loadAuthorisedClients` (`pkg/router/router.go:122-139`) decodes a `map[clientID]{client_name, access_token}` out of Viper into `go-commons`' `auth.AuthorisedClients`. In `configs/config.json:68-82` both maps contain exactly **one** client, `internal-service`, sharing the **same** token `${AUTH_SERVICE_TOKEN}`.

#### Why it's built this way

> ⚠️ **Gotcha:** the two-map RBAC design exists, but in production both maps are identical and hold a single shared credential. Any service that can read can also write, delete, and archive. There is no per-caller identity in the logs, no scoping, and no rotation path beyond changing one secret everywhere at once.

> 🔥 **Incident risk:** `configs/shivalik-config.json:69` sets `"auth": {"enabled": false}`. The SSFB deployment runs the **entire admin API unauthenticated**, relying purely on network isolation inside the Shivalik EKS cluster. If that cluster's ingress is ever exposed, `DELETE /admin/api/v1/cohorts/:id/participations/:user_id` is open to the world. Commit `20a1957` is literally titled *"Disable authentication in shivalik-config.json"*.

### 8.3 Conventions that apply to every endpoint

| Concern | Behaviour |
|---|---|
| **Base path** | Everything is under `/cohort-service`. Public: `/cohort-service/api/v1`. Admin: `/cohort-service/admin/api/v1`. |
| **Versioning** | Path-based `v1`. There is no `v2` and no content negotiation. Breaking changes have been made by *adding* endpoints (`/cohorts/_consistent`, `/by-name/…`) rather than versioning. |
| **IDs on the wire** | Always the `uuid`, serialised as `"id"`. The internal `BIGSERIAL` is `json:"-"`. Two exceptions accept a **name** instead: `PUT /cohorts/by-name/:cohort_name/participations/:user_id` and the `?cohort_names=` filter. |
| **Pagination** | `?page` (1-based) + `?page_size`. Response carries `pagination: {page, page_size, total_count, total_pages}` (`pkg/model/pagination.go`). Caps: definitions 100, participations 1000 (controller) but the service silently clamps to 500 (`internal/participation/service.go:361-363`) — see the gotcha in §10.14. |
| **Rate limiting** | 1,000 rps, burst 2,000, **public group only**, **per process**. Returns `429 {"error":"rate limit exceeded"}`. Admin routes are not rate-limited. |
| **Body size** | 50 MiB globally (`pkg/router/router.go:36`). Exceeding it produces a read error inside the handler, surfacing as 400 or 500 depending on path. |
| **Idempotency** | No idempotency keys anywhere. Safety comes from the operations being *naturally* idempotent: every write is an upsert keyed on `(user_id, cohort_id)`. Re-POSTing the same bulk upload creates a **new** `bulk_operations` row but converges the same participations. |
| **Error shape** | `{"error": "<message>"}` — always. No error codes, no field-level detail, no trace id in the body. Two endpoints add extra keys: archive-blocked adds `blocking_composites`, cascade-archive adds `archived` + `disabled_composites`. |
| **404 semantics on the public API** | **The public read endpoints never 404 for a missing membership.** An unknown user returns `200 {"cohorts": []}`; an unknown cohort UUID on the single-check endpoint returns `200 {"is_active": false}`. Composite/surface resolve *does* 404, but only for an unknown **category** or **surface** — never for an unknown user. |
| **Security headers** | Every response: `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `X-XSS-Protection: 0`, `Content-Security-Policy: default-src 'none'`, `Cache-Control: no-store`. |
| **Timeouts** | Server read 30 s, write 30 s, idle 60 s, post-shutdown grace 60 s (`configs/config.json:21-24`). |

### 8.4 Error-code reference

| HTTP | When | Sentinel(s) |
|---|---|---|
| 200 | Success | |
| 201 | Definition / category / surface / priority created | |
| 202 | Bulk upload accepted asynchronously (`status: IN_PROGRESS`) | |
| 204 | Composite / category / surface / priority deleted | |
| 400 | Bad request body; invalid name; metadata too long; bad rule config; empty bulk upload; bulk too large; bad CSV header/action; missing `initiated_by` or `file`; S3 not configured; unknown/archived base cohort in a composite rule; composite not in the named category; missing required query param | `ErrInvalidCohortName`, `ErrMetadataKeyTooLong`, `ErrMetadataValTooLong`, `ErrInvalidRuleType`, `ErrConflictingRuleTypes`, `ErrRuleTypeMismatch`, `ErrRuleRequiredForEnabled`, `ErrDependsOnRequired`, `ErrInvalidRuleExpression`, `ErrInvalidDecisionTable`, `ErrInvalidParamValue`, `ErrParamAttributeCollision`, `ErrReservedParamName`, `ErrInvalidUserID`, `ErrCohortNotActive`, `ErrBulkUploadTooLarge`, `ErrInvalidCSVHeader`, `ErrInvalidCSVAction`, `ErrEmptyBulkUpload`, `ErrMissingCSVFile`, `ErrMissingInitiatedBy`, `ErrS3NotConfigured`, `ErrInvalidCompositeName`, `ErrInvalidCategoryName`, `ErrInvalidSubCategory`, `ErrUnknownBaseCohort`, `ErrArchivedBaseCohort`, `ErrInvalidSurfaceName`, `ErrCompositeNotInCategory` |
| 404 | Definition / participation / operation / category / composite / surface / priority not found | `ErrCohortNotFound`, `ErrParticipationNotFound`, `ErrCategoryNotFound`, `ErrDefinitionNotFound`, `ErrSurfaceNotFound`, `ErrPriorityNotFound` |
| 409 | Duplicate name; category still has definitions; surface still has priorities; composite already ranked on this surface; **archive blocked by referencing composites** | `ErrCohortAlreadyExists`, `ErrCategoryAlreadyExists`, `ErrDefinitionExists`, `ErrCategoryHasDefs`, `ErrSurfaceHasPriorities`, `ErrPriorityExists`, `ArchiveBlockedError` |
| 429 | Public group rate limit | — |
| 500 | Anything unmapped. Logged as `"Unhandled <domain> error"`. Also `ErrCascadeDisablerNotWired` and a corrupt stored `rule_expression` on composite activate. | |
| 503 | `/health` or `/ready` when the **writer** pool ping fails | — |

> ⚠️ **Gotcha:** `ErrCohortNotActive` maps to **400**, not 404 (`internal/participation/controller.go:331`). Writing to a cohort UUID that doesn't exist, and writing to one that exists but is archived, are indistinguishable to the caller: both give `400 {"error":"cohort definition does not exist or is not active"}`.

### 8.5 Health and readiness

Both handlers ping **the writer pool** with a 2-second timeout (`pkg/router/router.go:141-184`).

```bash
curl -s https://<host>/cohort-service/api/v1/health
# {"postgres":"connected","service":"cohort-service","status":"UP"}          → 200
# {"postgres":"disconnected","service":"cohort-service","status":"DOWN"}     → 503

curl -s https://<host>/cohort-service/api/v1/ready
# {"status":"READY"}                                                          → 200
# {"reason":"PostgreSQL connection failed","status":"NOT_READY"}              → 503
```

> 🔥 **Incident risk:** the health check pings the **writer**, but ~96 % of traffic reads the **replica**. If the replica dies the instance stays "UP", keeps receiving traffic, and 500s every read. Conversely, a writer blip fails health on all four instances simultaneously and can trigger a full restart cascade even though reads were fine. **Suggested fix:** ping both pools and report them separately.

Note also that `configs/config.json:13` sets `gin.health_check_path: /cohort-service/actuator/health` — a *different* path, registered by go-commons' router bootstrap, in addition to the two above. Which one the orchestrator actually probes is deployment configuration and is not in this repo. ❓ **Unverified.**

### 8.6 Endpoint detail — the three that matter

#### 8.6.1 `GET /cohort-service/api/v1/users/:user_id/cohorts`

**Purpose (plain English):** "Tell me every group this user is currently in." The single most important call in the service.

| | |
|---|---|
| Auth | `Authorization: Bearer <auth.clients token>` |
| Path params | `user_id` — opaque string, not validated on this path |
| Query params | `layer` (optional, ≤ 100 chars — keeps only cohorts whose `metadata.layer` equals it); `cohort_names` (optional, comma-separated cohort **names** — restricts the query to those cohorts) |
| Status codes | 200 always, except 429 (rate limit) and 500 (DB error) |
| Idempotency | Read-only |
| Pagination | None. Hard-capped at 1,000 cohorts; a 1,001st sets `has_more: true` and truncates. |

**Response schema**

| Field | Type | Meaning |
|---|---|---|
| `user_id` | string | Echoed back verbatim |
| `cohorts` | array | Always present, `[]` when empty (never `null` — `internal/participation/service.go:190-192`) |
| `cohorts[].cohort_id` | string (UUID) | The cohort's external id |
| `cohorts[].cohort_name` | string | e.g. `PRIORITY_SUPPORT` |
| `cohorts[].is_active` | bool | Always `true` here — the query filters `is_active = true` |
| `cohorts[].activated_at` | RFC3339, omitted if null | When they most recently joined |
| `cohorts[].source` | string | `MANUAL` / `BULK_UPLOAD` / `RULE_ENGINE` / `BACKFILL` |
| `cohorts[].cohort_metadata` | object, omitted if empty | The **definition's** metadata, not the participation's |
| `has_more` | bool, omitted when false | `true` if the user has > 1,000 active cohorts |

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  'https://<host>/cohort-service/api/v1/users/11a05e2b-4623-4f2b-ad37-3cfb06e7ac15/cohorts'
```
```json
{
  "user_id": "11a05e2b-4623-4f2b-ad37-3cfb06e7ac15",
  "cohorts": [
    { "cohort_id": "1f66b1d4-6a3f-4c60-9f4e-5c9db0a9e2f1", "cohort_name": "PRIORITY_SUPPORT",
      "is_active": true, "activated_at": "2026-08-14T06:31:02.882Z", "source": "MANUAL",
      "cohort_metadata": { "layer": "support", "priority": "10" } },
    { "cohort_id": "9b2c0f18-7c41-4b0f-8ab2-1d2e37f4c001", "cohort_name": "HAS_FIRST_TRANSFER",
      "is_active": true, "activated_at": "2026-08-03T19:22:07.774Z", "source": "RULE_ENGINE",
      "cohort_metadata": { "layer": "activation" } }
  ]
}
```

Deep dive: **§10.1**.

#### 8.6.2 `GET /cohort-service/api/v1/users/:user_id/cohorts/_consistent`

Byte-identical contract to 8.6.1. The only difference is that the participation lookup is served from the **writer** pool, so a caller that just wrote a membership sees it immediately.

> ⚠️ **Gotcha:** `_consistent` is a **static path segment matched ahead of the `:cohort_id` sibling** (`pkg/router/router.go:54-57`). It works only because no cohort UUID can ever be the literal string `_consistent`. If someone ever adds a route that makes `:cohort_id` match first, this endpoint silently becomes "check membership in a cohort called `_consistent`" and returns `is_active: false` for everyone. Its only caller today is `rewards-worker-service` (1,875 calls / 7 d).

Measured cost of consistency: p95 **8.22 ms** vs **1.43 ms** on the replica path — 5.7× slower, because the writer is also absorbing all the write traffic.

#### 8.6.3 `GET /cohort-service/api/v1/users/:user_id/composite-cohorts/resolve`

**Purpose (plain English):** "Of the derived cohorts that are ranked on this screen, which ones does this user match, and which one wins?"

| | |
|---|---|
| Query params | `category` (**required**), `surface` (**required**) — both must exist or 404 |
| Status codes | 200; 400 if either param missing; 404 unknown surface or category; 500 DB error |

**Response schema**

| Field | Type | Meaning |
|---|---|---|
| `user_id`, `category`, `surface` | string | Echoed |
| `winner` | string or **null** | The highest-precedence matched composite. `null` when nothing matched. Key always present. |
| `cohorts` | array | All matches, in rank order (winner first) |
| `cohorts[].cohort_name` | string | |
| `cohorts[].rank` | int | Lower = higher precedence |
| `cohorts[].sub_category` | string or **null** | Key always present |

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  'https://<host>/cohort-service/api/v1/users/11a05e2b-.../composite-cohorts/resolve?category=nri_cross_sell&surface=home'
```
```json
{
  "user_id": "11a05e2b-4623-4f2b-ad37-3cfb06e7ac15",
  "category": "nri_cross_sell",
  "surface": "home",
  "winner": "NOT_HAS_FIRST_TRANSFER",
  "cohorts": [
    { "cohort_name": "NOT_HAS_FIRST_TRANSFER", "rank": 1, "sub_category": null },
    { "cohort_name": "NRI_SHIVALIK_ONBOARDING", "rank": 4, "sub_category": "onboarding" }
  ]
}
```

Deep dive: **§10.6**.

### 8.7 Remaining endpoints — request/response summary

| Endpoint | Request body / params | Response | Notes |
|---|---|---|---|
| `GET /users/:uid/cohorts/:cohort_id` | `cohort_id` is a UUID | `{user_id, cohort_id, cohort_name, is_active, activated_at?, source?, cohort_metadata?}` | Never 404s. Unknown UUID → `{is_active:false}` with `cohort_name` absent. |
| `POST /admin/api/v1/cohorts` | `{name*, description, metadata, created_by*, rule_type, rule_expression, rule_decision_table, params, depends_on, enabled}` | `201` full definition | `name` immutable thereafter; `409` on duplicate |
| `GET /admin/api/v1/cohorts` | `?status=ACTIVE\|ARCHIVED` (default ACTIVE), `?page`, `?page_size` (1–100, default 20) | `{cohorts:[…], pagination:{…}}` | Any other `status` → 400 |
| `GET /admin/api/v1/cohorts/:cohort_id` | UUID | full definition | Cache-served; 0.08 ms p50 — no DB hit on a cache hit |
| `PUT /admin/api/v1/cohorts/:cohort_id` | `{description?, metadata?, updated_by*, rule_type??, rule_expression??, rule_decision_table?, params?, depends_on?, enabled?}` | full definition | Partial update: omitted fields are untouched. `rule_type`/`rule_expression` are `**string` — outer nil = omit, inner nil = set SQL NULL. Merged state is re-validated. |
| `PUT /admin/api/v1/cohorts/:cohort_id/archive` | `?updated_by=*`, `?cascade=disable_composites` | `200` definition, or `{archived, disabled_composites}` when cascading | `409 {error, blocking_composites:[{id,name,category}]}` if enabled composites reference it. §10.7 |
| `PUT /admin/api/v1/cohorts/:cohort_id/activate` | `?updated_by=*` | `200` definition | No validation |
| `PUT /admin/api/v1/cohorts/:cohort_id/participations/:user_id` | `{is_active?, metadata?}` — `is_active` defaults **true** | `200` participation | Writes `source: MANUAL`. §10.3 |
| `PUT /admin/api/v1/cohorts/by-name/:cohort_name/participations/:user_id` | same | `200` participation, `cohort_id` = resolved UUID | Same checks; name-keyed. §10.3 |
| `DELETE /admin/api/v1/cohorts/:cohort_id/participations/:user_id` | — | `200 {"message":"participation deleted"}` | **Hard delete.** `404` if the row didn't exist. §10.13 |
| `GET /admin/api/v1/cohorts/:cohort_id/participations` | `?is_active` (default **true**), `?source`, `?page`, `?page_size` | `{cohort_id, cohort_name, users:[…], pagination:{…}}` | Slowest endpoint in the service — p95 159 ms. §10.14 |
| `POST /admin/api/v1/cohorts/:cohort_id/bulk-upload` | JSON `{add_users[], remove_users[], initiated_by*}` **or** multipart `file` (CSV `user_id,action`) + `initiated_by` | `200` (sync) or `202` (async) `{operation_id, status, total_records, …}` | §10.4 |
| `GET /admin/api/v1/operations/:operation_id` | UUID | `{operation_id, type, cohort_id, cohort_name, status, total_records, processed_records, success_count, failure_count, initiated_by, started_at, completed_at, error_details?, error_details_truncated?}` | `404` if unknown. §10.16 |
| `POST /admin/api/v1/composite-cohort-categories` | `{name*}` lowercase slug | `201` category | `409` duplicate |
| `GET /admin/api/v1/composite-cohort-categories` | — | `{categories:[…]}` | ordered by name |
| `DELETE …/composite-cohort-categories/:category_id` | — | `204` | `409 ErrCategoryHasDefs` if non-empty (checked twice: count + FK RESTRICT) |
| `POST /admin/api/v1/composite-cohorts` | `{composite_cohort_name*, category*, sub_category?, rule_expression*, created_by*}` | `201` definition (`enabled: true`) | **No `enabled` field accepted** — always created active. Rule leaves strictly validated. |
| `PUT …/composite-cohorts/:composite_id` | `{category?, sub_category?, rule_expression?, updated_by*}` | `200` | Content only. `sub_category: ""` clears to NULL; omitted keeps. |
| `PUT …/composite-cohorts/:composite_id/activate` | `?updated_by=*` | `200` | **Re-validates every leaf.** `400` if a leaf was archived while deactivated. Idempotent (refreshes audit fields). |
| `PUT …/composite-cohorts/:composite_id/deactivate` | `?updated_by=*` | `200` | **Deliberately no validation** — must always work as a safety valve. |
| `POST /admin/api/v1/composite-cohort-surfaces` | `{name*, description, created_by*}` | `201` | lowercase slug |
| `DELETE …/composite-cohort-surfaces/:surface_id` | — | `204` | `409` if it still has priorities |
| `POST …/composite-cohort-surfaces/:surface_id/priorities` | `{category*, composite_cohort_name*, rank*, created_by*}` | `201` | `rank` is `*int` so `0` is distinguishable from omitted. Guardrail: composite must belong to `category` → else `400`. `409` if already ranked here. |
| `PUT …/priorities/:priority_id` | `{rank*, updated_by*}` | `200` | Rank only. Scoped: a priority reached via the wrong surface → `404`. |
| `DELETE …/priorities/:priority_id` | — | `204` | Same scoping |

`*` = required by gin's binding tag.


---

## 9. Async surface (queues, events, schedulers)

Four async surfaces exist. Two are live in production, one is disabled, one is an in-process scheduler.

| Surface | Direction | Status in prod | Owner binary |
|---|---|---|---|
| Kafka topic `notifications-mission-events`, group `cohort-evaluator` | consume | **live** — 8,018,447 consumes / 30 d | cohort-evaluator |
| Kafka topic `cohort-membership-events` (`${KAFKA_DEFAULT_TOPIC}` / `${COMMONS_KAFKA_TOPIC}`) | produce | **live** — 3,699,460 events / 30 d from the evaluator alone | both |
| SQS external-events queue | consume | **disabled** — `cohort.external_event.processed` has zero data points in 30 d | cohort-evaluator |
| 60-second definition-cache ticker (+ piggybacked stale-leaf linter) | in-process | **live** — 39,457 linter runs / 30 d | both |

### 9.1 Inbound Kafka — `notifications-mission-events`

#### What's happening (plain English)

Another service, Beacon, keeps a per-user rollup of facts: how many orders they've placed, how much they've spent, how many refunds they've had, what their KYC status is, what country they signed up from. Whenever one of those underlying tables changes for a user, Beacon publishes a small message onto a shared Kafka topic saying "user X's `orders` row changed". The evaluator listens to that topic, and for every such message it asks: *does any cohort rule care about anything derived from the `orders` table?* If yes, it goes and re-checks that user.

The topic is **shared** — it carries far more than cohort's traffic. Of 8.0 million messages consumed in 30 days, only 2.19 million produced an evaluation; the rest were filtered out by the event-name allow-list before reaching the pipeline.

#### How it works in code

| Property | Value | Source |
|---|---|---|
| Topic | `notifications-mission-events` | `configs/evaluator.json:34` |
| Consumer group | `cohort-evaluator` | `configs/evaluator.json:35` |
| Event-name allow-list | `["user_aggregate_updated"]` — empty list means accept all | `configs/evaluator.json:36`, filter at `internal/evaluator/consumer.go:198-204` |
| Rebalance strategy | round-robin | `internal/evaluator/consumer.go:57` |
| Initial offset | `OffsetNewest` — a fresh consumer group **skips all history** | `internal/evaluator/consumer.go:58` |
| Offset commit | `session.MarkMessage(msg, "")` immediately after handing the event to the dedup buffer — **before** evaluation | `internal/evaluator/consumer.go:219-220` |
| SASL | optional, `SCRAM-SHA-512` / `SCRAM-SHA-256` / plaintext; currently `enabled: false` | `internal/evaluator/consumer.go:66-84`, `configs/evaluator.json:37-39` |
| TLS | optional; currently `false` | `configs/evaluator.json:40-42` |
| Kill switch | `kafka.enabled` (`${KAFKA_CONSUMER_ENABLED}`). **Must be set explicitly** or startup fails. | `internal/evaluator/startup_validator.go:27-31` |
| Batching / concurrency | None at the consumer. One goroutine per partition claim; all work is handed to the dedup buffer synchronously. | `internal/evaluator/consumer.go:165-170` |
| Tracing | `saramatrace.WrapConsumerGroupHandler` — each message becomes a `kafka.consume` root span with propagated trace context | `internal/evaluator/consumer.go:112-114` |

**Message schemas.** The consumer accepts **two** shapes and normalises them.

Canonical `AttributeChangeEvent` (`internal/evaluator/consumer.go:22-29`):
```json
{
  "id": "e3a1…",
  "event_name": "user_aggregate_updated",
  "entity_id": "11a05e2b-4623-4f2b-ad37-3cfb06e7ac15",
  "entity_type": "user",
  "payload": { "user_id": "11a05e2b-…", "table_name": "orders", "status": "COMPLETED" },
  "headers": { }
}
```

Beacon's flat `TransformedEvent` (`internal/evaluator/consumer.go:33-42`):
```json
{
  "table_name": "orders",
  "id": "ord_88213",
  "user_id": "11a05e2b-4623-4f2b-ad37-3cfb06e7ac15",
  "event_type": "UPDATE",
  "event_category": "aggregate",
  "status": "COMPLETED",
  "updated_at": "2026-09-01T18:10:20Z",
  "sequence": 4471203
}
```

Normalisation (`internal/evaluator/consumer.go:180-196`): if `event_name` is empty **and** `table_name` and `user_id` are both non-empty, the consumer synthesises `event_name = "user_aggregate_updated"`, `entity_type = "user"` and builds the payload itself.

| Field | Type | Meaning |
|---|---|---|
| `table_name` | string | Which Beacon table changed. Matched against `attribute_mapping._tables` and each entry's `trigger_tables`. |
| `user_id` | string (UUID) | The user to re-evaluate |
| `status` | string | Carried into `EventPayload` but **never read** by any downstream code |

**Delivery and ordering guarantees**

* **At-most-once, effectively.** The offset is committed as soon as the event reaches the dedup buffer, which is in-memory. A crash between commit and evaluation loses that event permanently. This is deliberate: Beacon re-emits on the next change, and the rule is a pure function of current attributes, so a lost event self-heals the next time anything about that user changes.
* **Ordering** is per-partition and irrelevant here — the evaluator re-reads current attributes rather than applying a delta, so processing two events out of order converges to the same result.
* **No DLQ.** A message that cannot be parsed is logged at WARN and marked consumed (`internal/evaluator/consumer.go:174-178`, `:206-211`). A poison message can never block the partition.
* **No retry.** There is no redelivery path for this topic.

**Measured behaviour, 30 days, production**

| Metric | Value | Query |
|---|---|---|
| Messages consumed | 8,018,447 | `sum:trace.kafka.consume.hits{service:cohort-evaluator-service,env:prod}.as_count()` |
| …of which produced an evaluation | 2,190,623 (27.3 %) | `sum:trace.cohort.evaluator.evaluate_user.hits{env:prod}.as_count()` |
| Consume rate, avg | 3.09 msg/s (derived: 8,018,447 / 2,592,000 s) | — |
| Evaluations/s, avg / peak / trough | 0.846 / 1.909 / 0.221 | `sum:cohort.evaluator.user_processed{env:prod}.as_rate()` |
| Consumer time lag, avg | **0.754 s** | `avg:aws.kafka.estimated_time_lag{consumer_group:cohort-evaluator,topic:notifications-mission-events}` |
| Consumer time lag, worst | **360 s** | `max:aws.kafka.estimated_time_lag{…}` |
| Offset lag (sum across partitions), avg / worst | **1.96 / 188** | `avg\|max:aws.kafka.sum_offset_lag{consumer_group:cohort-evaluator,topic:notifications-mission-events}` |
| Per-message processing time (the `evaluate_user` span) p50 / p95 / p99 | **34.6 / 77.5 / 163.8 ms** | `p50\|p95\|p99:trace.cohort.evaluator.evaluate_user{env:prod}` |

**How to read this:** the consumer normally runs less than a second behind real time and the whole topic backlog is 2 messages. The 360-second worst case is a single excursion — the alert threshold is 120 s averaged over an hour (monitor 114544144), which that excursion did not breach on an hourly average. A sustained lag above ~5 s means the evaluator is CPU- or Beacon-bound, not that Kafka is unhealthy.

⚠️ **Not instrumented — there is no metric for dedup-buffer depth.** `DedupBuffer.Size()` exists (`internal/evaluator/dedup_buffer.go:122`) but is never called outside tests. If the buffer ever hits its 50,000 cap, the overflow path silently disables deduplication and the only signal is a WARN log. **Suggested addition:** gauge `cohort.evaluator.dedup.buffer_size` from the 60-second cache-refresh callback, plus a counter `cohort.evaluator.dedup.overflow`.

#### Why it's built this way

> 💡 **Why commit the offset before evaluating:** the alternative is committing after a successful write, which turns a Beacon outage into unbounded consumer lag on a *shared* topic, holding back every other consumer group's view of partition health and eventually breaching retention. Given that a lost event is self-healing (the rule is idempotent and attribute-driven), the team chose availability of the shared topic over delivery guarantees. Recorded at `docs/cohort-evaluator-trd.md:1134`, "Decision 4: Never remove memberships on failure".

> 🔥 **Incident risk:** `OffsetNewest` means that if the consumer group is ever deleted and recreated — or the group name changes — the evaluator resumes at the **tip of the topic** and every event produced during the gap is gone. There is no backfill path (`internal/backfill/` is a stub). Recovery would mean manually re-triggering the relevant users through the admin API.

### 9.2 Outbound Kafka — `cohort.membership_changed`

> 🔄 **Updated 2026-12-21:** bulk uploads and bulk deletes **no longer publish** `cohort.membership_changed` events. `publishBulkChanges` was deleted in `c52ef1e` (#127). Only single upserts (`publishChange`, `internal/participation/service.go:740-750`) and the evaluator publish now. The two `publishBulkChanges` gotchas below are historical. The bulk mutex is no longer released around a publish, so the `success_count > processed_records` race is gone.

#### What's happening (plain English)

Every time a user's membership in a cohort changes — by hand, in bulk, or by rule — the service shouts about it on a Kafka topic so other systems can react. It is a fire-and-forget announcement: if the shout fails, the database change still stands and nobody retries.

#### How it works in code

| Property | Value |
|---|---|
| Event name | `cohort.membership_changed` (`internal/publisher/publisher.go:15`) |
| Default topic | `cohort-membership-events` (`internal/publisher/publisher.go:16`); actually configured via `${KAFKA_DEFAULT_TOPIC}` (API) and `${COMMONS_KAFKA_TOPIC}` (evaluator) |
| Producers | `participation.Service.publishChange` (single upsert), `publishBulkChanges` (per bulk batch), `MembershipUpdater.publishChanges` (per evaluation) |
| Batching | `PublishBatchedEvents(ctx, events, 100)` — 100 events per request (`internal/publisher/publisher.go:72`) |
| Partition key | Not set explicitly. `EntityID` is the user id but is a body field, not a Kafka key. ❓ **Unverified** whether `go-commons/lib/eventbus` derives a key from `EntityID`. |
| Failure handling | Logged, metric incremented, **never retried, never rolled back** |
| Disabled path | `publisher.NewNoopPublisher()` when `producer.enabled` is false or the topic is empty (`cmd/main.go:185`) |

**Envelope** (`internal/publisher/publisher.go:82-100`):

```json
{
  "id": "8f2b7c3e-1a44-4a9e-9c0d-2f8a6b1e4d77",
  "event_name": "cohort.membership_changed",
  "entity_id": "11a05e2b-4623-4f2b-ad37-3cfb06e7ac15",
  "entity_type": "user",
  "payload": {
    "user_id":     "11a05e2b-4623-4f2b-ad37-3cfb06e7ac15",
    "cohort_id":   "1f66b1d4-6a3f-4c60-9f4e-5c9db0a9e2f1",
    "cohort_name": "PRIORITY_SUPPORT",
    "is_active":   true,
    "source":      "MANUAL"
  },
  "headers": {
    "timestamp":   "2026-08-14T06:31:02Z",
    "cohort_id":   "1f66b1d4-6a3f-4c60-9f4e-5c9db0a9e2f1",
    "cohort_name": "PRIORITY_SUPPORT",
    "source":      "MANUAL"
  }
}
```

| Payload field | Type | Meaning |
|---|---|---|
| `user_id` | string | The user |
| `cohort_id` | string (UUID) | External cohort id — **never** the internal `BIGSERIAL` |
| `cohort_name` | string | Denormalised for consumer convenience |
| `is_active` | bool | The **new** state. There is no "previous state" field. |
| `source` | string | Which mechanism wrote it |

**Measured behaviour, 30 days, production**

| Metric | Value | Query |
|---|---|---|
| Events published by the evaluator | **3,699,460** | `sum:cohort.evaluator.publish_events{env:prod} by {outcome}.as_count()` (outcome `success`) |
| Publish failures | **0** — no `outcome:failure` series exists | same query |

⚠️ **Not instrumented — the API binary does not count its publishes.** `participation.Service.publishChange` and `publishBulkChanges` (`internal/participation/service.go:743-776`) log on failure but emit **no metric**. So of the ~2.6 M manual upserts and ~1 M bulk records in the window, we cannot tell how many produced a successful publish. **Suggested addition:** call the existing `metrics.Client.EvaluatorMembershipPublish` (or a new `ParticipationPublish`) from both API publish helpers, so monitor 114038893 covers both producers instead of one.

#### Why it's built this way

> 💡 **Why fire-and-forget:** the database write has already committed by the time the publish is attempted. Rolling it back would mean either a distributed transaction or an outbox table; the team decided that consumers can reconcile from the database and that DB correctness is what matters. `internal/participation/service.go:742` is explicit: *"Best-effort: failures are logged."*

> ⚠️ **Gotcha:** `publishBulkChanges` publishes events for **every row in the batch**, including rows whose state did not actually change (a re-upload of the same list republishes everything). By contrast the evaluator only publishes when `RowsAffected() > 0` (`internal/evaluator/membership_updater.go:66-68`) — and even that over-fires, because `ON CONFLICT DO UPDATE` counts a row as affected even when the `CASE` expressions produce identical values. Consumers of this topic **must be idempotent**.

> ⚠️ **Gotcha:** `publishBulkChanges` silently skips the whole batch if the cohort isn't in the local cache (`internal/participation/service.go:757-761`) — which happens for up to 60 s after a cohort is created on a different instance. The database write still lands; only the events are dropped, with a WARN.

### 9.3 SQS external events (disabled in production)

> 🔄 **Updated 2026-12-21. Read this before the rest of §9.3 and §10.11.**
>
> - **Status.** The code default is still `external_events_sqs.enabled=false` (`cmd/evaluator/main.go:233` logs the DISABLED warning). The prod value is not in the repo. Commit messages (`fb220b8`, `06c0f61`, `d1cde73`) describe the signup splits as live and feeding Canvas, app-server and goblin, so prod has probably enabled the consumer (inferred).
> - **Processor.** `SignupSplitProcessor` and `signup_split.go` are gone. `SignupProcessor` (`internal/evaluator/signup_processor.go`) runs a registry of 8 `SignupAssigner`s (`signup_processor.go:44-53`). Each one is a `bucketedSplit` (`bucketed_split.go`). The processor is registered at `cmd/evaluator/main.go:194`. To add a signup experiment, add a `split_<name>.go` and one entry in `signupAssigners`.
> - **Bucketing is salted per split:** `crc32(salt + user_id) % 100`. `send_flow` keeps an empty salt, so its users keep their arms. Guards: `TestRegisteredSplitsHaveDistinctSalts`, `TestBucketedSplitRangesTile`.
> - **Failure handling is per group** (one group per assigner). A missing cohort drops that group, the other groups are written, and the event still errors and goes to the DLQ. An inactive cohort drops the group with a WARN, and the event is acked. If every group is inactive, the outcome is `skipped`. A transient lookup error fails the whole event before any write (`cohort_external_event_handler.go:176-213`).
> - **Fan-out.** A GB or AE signup resolves up to 9 cohort names, runs one multi-row `BatchUpdate` and publishes up to 9 Kafka events. Other countries resolve 1 name (`reminder_overlay`).
>
> **Splits on `main` @ `79f738a`.** 18 cohort names. Each one must exist and be ACTIVE.
>
> | Split (salt) | Countries | Arms, by bucket range |
> |---|---|---|
> | `rate_prediction` (`prediction:`) | GB | `NEW_PREDICTION_UK_TEST` [0,60), `NEW_PREDICTION_UK_CONTROL` [60,100) |
> | | AE | `NEW_PREDICTION_UAE_TEST` [0,60), `NEW_PREDICTION_UAE_CONTROL` [60,100) |
> | `send_flow` (empty) | GB, AE | `SEND_FLOW_V2_ASPORA_PLUS` [0,100) |
> | `nux_home` (`nux_home:`) | GB, AE | `NUX_HOME_V1_TEST` [0,50), `NUX_HOME_V1_CONTROL` [50,100) |
> | `rate_page_v2` (`rate_page_v2:`) | GB, AE | `RATE_PAGE_V2_TEST` [0,70), `RATE_PAGE_V2_CONTROL` [70,100) |
> | `is_ia_v3` (`is_ia_v3:`) | GB, AE | `IS_IA_V3` + `IA_V3_EXP_RATE_SEND_CARD` [0,90), `IA_V3_HOLDOUT` [90,100) |
> | `transfer_complete_v2` (`transfer_complete_v2:`) | GB, AE | `TRANSFER_COMPLETE_V2_TEST` [0,90), `TRANSFER_COMPLETE_V2_CONTROL` [90,100) |
> | `reminder_overlay` (`reminder_overlay:`) | all (`*`, including a missing country) | `REMINDER_OVERLAY` [0,90), `REMINDER_OVERLAY_CONTROL` [90,100) |
> | `gold_aum` (`gold_aum:`) | GB, AE | `GOLD_AUM` [0,80), `GOLD_AUM_CONTROL` [80,100) |

#### What's happening (plain English)

A second, newer way for a user to get into a cohort: instead of the evaluator inferring it from the user's data, another service just tells it. When `users-service` publishes "this person signed up, they're in the UK", the evaluator picks that up off an SQS queue and assigns them to one of four A/B test arms for the send flow, chosen by hashing their user id.

This whole path is **switched off in production today**.

#### How it works in code

Wiring: `cmd/evaluator/main.go:189-242`. Config: `configs/evaluator.json:44-51`.

| Property | Value | Source |
|---|---|---|
| Enable flag | `external_events_sqs.enabled` ← `${EXTERNAL_EVENTS_SQS_ENABLED}`, default **false** | `internal/evaluator/config.go:148` |
| Queue URL | `${EXTERNAL_EVENTS_SQS_QUEUE_URL}` — "the dedicated cohort-service queue, not the shared Plotline one" | `internal/evaluator/config.go:59` |
| Region | `${EXTERNAL_EVENTS_SQS_REGION}`; empty → AWS SDK default resolution | `internal/evaluator/config.go:60` |
| Concurrency (workers) | 2 | `configs/evaluator.json:48` |
| Max messages per receive | 10 | `configs/evaluator.json:49` |
| Long-poll wait | 20 s | `configs/evaluator.json:50` |
| Visibility timeout, max receive count, DLQ | **Set on the queue itself, not in this repo** — ❓ Unverified | — |
| Registered processors | exactly one: `SignupSplitProcessor` for `user.sign_up` | `cmd/evaluator/main.go:202` |

**Message schema** — the `go-commons` `eventbus.Event` envelope, routed by `event_name`. The processor decodes only two fields out of `users-service`'s `UserEventDTO`:

```go
// internal/evaluator/signup_processor.go:19
type signupPayload struct {
	UserID  string `json:"user_id"`
	Country string `json:"country"`
}
```

```json
{
  "id": "b2c3…",
  "event_name": "user.sign_up",
  "entity_id": "11a05e2b-…",
  "entity_type": "user",
  "payload": { "user_id": "11a05e2b-…", "country": "GB" }
}
```

> ⚠️ **Gotcha:** the payload also carries phone and email. They are **deliberately not decoded**, because this path applies no PII masking (`internal/evaluator/signup_processor.go:15-18`). Do not add fields to `signupPayload` without addressing that.

**Retry / DLQ contract** (`internal/evaluator/cohort_external_event_handler.go:146-189`):

| Processor outcome | Metric tag | Message fate |
|---|---|---|
| Assignment produced and written | `assigned` | deleted (ack) |
| `(nil, nil)` — legitimately out of scope (e.g. country not GB/AE) | `skipped` | deleted (ack) |
| Payload decode failure, missing `user_id`, unmapped bucket | `process_error` | **left on the queue** → redelivered → DLQ |
| No processor registered for the event name | `no_processor` | left on queue → DLQ |
| Assignment fails validation (empty user, no targets, duplicate cohort) | `invalid_assignment` | left on queue → DLQ |
| A target cohort name doesn't resolve | `cohort_lookup_error` | left on queue → DLQ |
| Batch upsert fails | `db_error` | left on queue → DLQ |

**Idempotency:** total. The bucket is a pure function of the user id (`crc32.ChecksumIEEE(userID) % 100`), and the write is the same `ON CONFLICT` upsert the evaluator uses. Redelivering the same signup event ten times produces one row, ten times.

**Measured behaviour:** `cohort.external_event.processed` has **zero data points in production over 30 days**, and no `aws.sqs.*` series is tagged for a cohort queue. The consumer is off.

#### Why it's built this way

> 💡 **Why a separate ingestion path at all:** the signal (a signup, with the country in the payload) needs no attribute fetch and no rule. Routing it through the ZEN pipeline would mean creating an attribute in Beacon, mapping a table, writing a rule, and adding a Beacon round trip per signup — for a decision that is `crc32(user_id) % 100`. `internal/evaluator/config.go:53-56` states this explicitly.
>
> The cost, stated in `internal/evaluator/signup_processor.go:28-30`: these arms **cannot later gain a condition on an attribute the payload doesn't carry** (e.g. `kyc_status`) without moving them onto the rule-engine path.

### 9.4 The 60-second cache ticker and the piggybacked linter

#### What's happening (plain English)

Every minute, each running copy of both binaries reloads the cohort catalogue from the database. In the API binary, that same tick also kicks off a background scan that looks for composite rules whose ingredients no longer exist — a rule that says "user is in `OLD_COHORT`" when `OLD_COHORT` has been archived. Such a rule silently evaluates to false forever, which is exactly the kind of failure nobody notices, so the scan exists purely to shout about it.

#### How it works in code

| Property | Value |
|---|---|
| Schedule | `cohort.Service.startCacheRefresh` → `time.NewTicker(cfg.Cache.DefinitionRefreshInterval)`, default **60 s** (`internal/cohort/service.go:309-320`) |
| First run | Synchronous, inside `NewService`, before it returns (`internal/cohort/service.go:47`) |
| Query | `SELECT <allColumns> FROM cohort_definitions WHERE status = 'ACTIVE'` on the **reader** pool, 10 s timeout |
| On success | `cache.ReplaceAll(defs)` → fire `OnCacheRefresh(defs)` → `metrics.CacheRefresh(len(defs))` |
| On failure | Increment a consecutive-failure counter; log at ERROR from the 3rd failure onward; `metrics.CacheRefreshFailure()`; **keep the old cache** |
| API-binary callback | Build the active-name set, then run `composite.LintStaleLeaves` in a goroutine under a CAS guard, with a 10 s timeout (`cmd/main.go:220-237`) |
| Evaluator callback | `zenEval.LoadDefinitions(defs)` — recompiles **every** rule from scratch, disposing the old decisions (`cmd/evaluator/main.go:144-150`) |

Linter internals (`internal/composite/linter.go:26-62`): `FindAllEnabled()` → for each definition, unmarshal `rule_expression`, `collectLeafNames`, and for every leaf not present in the active-name set emit `cohort.composite.lint.stale_leaf{composite,leaf,category}` plus a WARN log. Ends with `cohort.composite.lint.run{outcome}`.

**Measured behaviour, 30 days, production**

| Metric | Value | Query |
|---|---|---|
| Linter runs | **39,457**, all `outcome:success` | `sum:cohort.composite.lint.run{env:prod} by {outcome}.as_count()` |
| Stale leaves found | **0** — `cohort.composite.lint.stale_leaf` has no data points | `sum:cohort.composite.lint.stale_leaf{env:prod}.as_count()` |
| Linter runs skipped (overlap) | **0** — `cohort.composite.lint.skipped` has no data points | `sum:cohort.composite.lint.skipped{env:prod}.as_count()` |
| Cache refresh failures | **0** — `cohort.definition.cache.refresh.failure` has no data points | `sum:cohort.definition.cache.refresh.failure{env:prod}.as_count()` |

**How to read this:** 39,457 runs over 30 days ≈ 1 run every 66 s, consistent with a 60-second tick from the instances whose statsd reaches Datadog. Zero stale leaves and zero cache-refresh failures is the healthy state. A non-zero `stale_leaf` count is not an outage — it means someone archived a base cohort that a composite still references, and the composite has quietly changed meaning.

#### Why it's built this way

> 💡 **Why piggyback rather than run its own ticker:** the linter's input *is* the cache-refresh result — the set of active cohort names. Running it on its own schedule would mean either duplicating the query or reading a cache snapshot of unknown age. The CAS guard (`atomic.CompareAndSwapInt32`, `cmd/main.go:225-228`) means a slow linter run can never pile up goroutines or delay the next cache refresh; overlaps are recorded as `composite.lint.skipped`, which the comment calls "a leading indicator that the DB is sick".

> ⚠️ **Gotcha:** the linter runs on **all four API instances independently**, so a genuinely stale leaf will emit ~4 metric points per minute, not 1. Alert on the metric's *presence*, not its rate.


---

## 10. Core flows (deep dives)

### 10.1 Read a user's cohorts — the primary read path

*Endpoints 3 and 4. 44,872,249 calls / 30 d. p95 1.43 ms.*

#### What's happening (plain English)

A user in the UK opens the app. Before the home screen renders, `canvas-service` needs to know which layout to use, `wealth-service` needs to know whether to offer gold, and `rewards-api-service` needs to know which rewards tier applies. Each of them asks cohort-service the same question: *"give me every group user `11a05e2b…` is currently in."*

cohort-service does exactly one thing that touches a network: it asks the database read-replica for that user's live membership rows. Everything else — turning a numeric cohort id into a name, attaching the cohort's description and metadata, filtering, sorting — happens against a copy of the catalogue it already holds in memory. That is why the whole call is under 1.5 ms at p95 even though it is called 44.8 million times a month.

Two things the caller can ask for on top: *"only the cohorts tagged with this layer"* (`?layer=pricing`), or *"only these specific cohorts, by name"* (`?cohort_names=PRIORITY_SUPPORT,HAS_FIRST_TRANSFER`). The second one is a real optimisation — it turns an open-ended "give me everything" into a targeted lookup.

The result comes back sorted: cohorts whose definition metadata carries a `priority` number come first, lowest number first, and anything without a priority sinks to the bottom.

#### How it works in code

**Sequence**

```mermaid
sequenceDiagram
    autonumber
    participant CL as canvas-service
    participant CT as participation.Controller
    participant SV as participation.Service
    participant RP as participation.Repository
    participant PGR as Postgres reader
    participant DC as cohort.DefinitionCache
    participant M as metrics.Client (DogStatsD)

    CL->>CT: GET /api/v1/users/{uid}/cohorts?layer=pricing
    CT->>CT: validate len(layer) <= 100
    CT->>CT: split ?cohort_names= on ","
    CT->>SV: GetUserCohorts(ctx, uid, layer, names)
    SV->>SV: start := time.Now()

    alt cohort_names supplied
        SV->>DC: GetCachedDefinitions() -> map[name]*def
        SV->>SV: names -> []int64 cohortIDs (unknown names silently dropped)
        SV->>RP: FindActiveByUserAndCohorts(uid, cohortIDs)
        RP->>PGR: SELECT ... WHERE user_id=$1 AND cohort_id = ANY($2) AND is_active
    else no filter
        SV->>RP: FindActiveByUser(uid, limit=1001)
        RP->>PGR: SELECT ... WHERE user_id=$1 AND is_active=true LIMIT 1001
        PGR-->>RP: rows
        SV->>SV: hasMore = len > 1000, truncate to 1000
    end

    loop each participation row
        SV->>DC: GetCachedByID(cohort_id)
        alt definition missing (archived / not yet cached)
            DC-->>SV: nil
            SV->>SV: continue (row silently dropped)
        else present
            DC-->>SV: deep copy of *CohortDefinition
            SV->>SV: if layer != "" and metadata["layer"] != layer -> skip
            SV->>SV: append UserCohortEntry
        end
    end

    SV->>SV: sort.SliceStable by metadata["priority"] asc
    SV->>M: ReadLatency(elapsed, len(entries)), ReadCount()
    opt entries empty AND no layer AND no names
        SV->>M: ReadEmptyResult()
    end
    SV-->>CT: UserCohortResponse
    CT-->>CL: 200 JSON
```

**Step-by-step, tied to code**

1. `participation.Controller.GetUserCohorts` (`internal/participation/controller.go:33`) reads `:user_id`, `?layer` and `?cohort_names`. `layer` longer than 100 chars → `400`. `cohort_names` is split on commas, trimmed, empties dropped (`:43-50`).
2. `Service.GetUserCohorts` → `getUserCohorts(..., fromPrimary=false)` (`internal/participation/service.go:105-118`). The `_consistent` endpoint is the identical function with `fromPrimary=true`; nothing else differs.
3. **Branch A — `cohort_names` given** (`:129-148`): resolve names to internal ids through `GetCachedDefinitions()`. Names not in the cache are **silently dropped**; if none resolve, no query runs at all and the response is empty.
4. **Branch B — no filter** (`:149-164`): `FindActiveByUser(ctx, userID, 1001)`.

   ```sql
   -- internal/participation/repo.go:158
   SELECT user_id, cohort_id, is_active, source, metadata,
          activated_at, deactivated_at, created_at, updated_at
   FROM cohort_participations
   WHERE user_id = $1 AND is_active = true
   LIMIT $2
   ```
   Served by `idx_participations_user_active`, the partial index. `limit = maxCohorts+1 = 1001` so `hasMore` can be detected without a `COUNT`.
5. **Enrichment loop** (`:166-188`): `s.cohortService.GetCachedByID(p.CohortID)`. `nil` → `continue`. That single `continue` is the mechanism by which archiving a cohort makes all its memberships vanish.
6. **Layer filter** (`:173-178`): compares `def.Metadata["layer"]`. A cohort with no `layer` key is excluded whenever `?layer=` is set.
7. **Nil guard** (`:190-192`): `entries` is forced to `[]UserCohortEntry{}` so the JSON is `[]`, never `null`.
8. **Sort** (`:197-221`): `sort.SliceStable` on `metadata["priority"]`. Missing priority sorts last; both missing → stable (input order); non-numeric on both sides → lexicographic; non-numeric on one side → the numeric one wins.
9. **Metrics** (`:223-231`): `ReadLatency` (timing, tagged `cohort_count:<n>`), `ReadCount`, and `ReadEmptyResult` **only** when the result is empty *and* neither filter was used.

**Data touched**

| Step | Table | Columns | R/W |
|---|---|---|---|
| 4 | `cohort_participations` | `user_id`, `cohort_id`, `is_active`, `source`, `metadata`, `activated_at`, `deactivated_at`, `created_at`, `updated_at` | R |
| 5 | `cohort_definitions` | via cache: `id`, `uuid`, `name`, `metadata` | R (in-memory) |

**Transaction boundaries:** none. A single autocommit `SELECT`. Nothing to leave half-done.

**Alternate paths**

| Path | Behaviour |
|---|---|
| Unknown user | `200 {"cohorts": []}` + `cohort.read.empty_result` incremented |
| User with zero active cohorts | Identical to the above — indistinguishable |
| Cohort archived between the SELECT and the cache lookup | Row silently dropped from the response. No error, no log, no metric. |
| Cohort created < 60 s ago on another instance | Same silent drop, until this instance's next refresh |
| `?cohort_names=TYPO` | No ids resolve → empty response, **and `read_empty_result` is NOT emitted** (the filter suppresses it), so a typo'd name is completely invisible |
| > 1,000 active cohorts | Truncated at 1,000, `has_more: true`. No caller checks this field today. |
| DB error | `500 {"error":"internal server error"}`, logged as `"Failed to get user cohorts"` |
| Rate limit exceeded | `429 {"error":"rate limit exceeded"}` |

**Idempotency / retries:** pure read. Safe to retry.

**What you see while it runs**

| Signal | Value |
|---|---|
| APM span | `http.request`, service `cohort-service`, resource `get_/cohort-service/api/v1/users/:user_id/cohorts` |
| Child span | `pgx.query`, resource `SELECT user_id, cohort_id, is_active, source, metadata, activated_at, deactivated_at, created_at, updated_at FROM cohort_participations WHERE user_id = ? AND is_active = ? LIMIT ?`, tags `db.instance:cohort_db`, `peer.hostname:…-common-pg-db-reader…`, `db.result.rows_affected:<n>` |
| Also | `pgx.pool.acquire` span (67.6 M in 30 d, p99 0.91 ms) |
| Metrics | `cohort.read.count`, `cohort.read.latency{cohort_count:<n>}`, sometimes `cohort.read.empty_result`, plus `cohort.definition.cache.hit` if a UUID/name lookup happened |
| Logs | **Nothing on the happy path.** Only `"Failed to get user cohorts"` on error. |

**Concrete end-to-end example**

Request: `GET /cohort-service/api/v1/users/11a05e2b-4623-4f2b-ad37-3cfb06e7ac15/cohorts`

1. SQL returns 8 rows (`rows_affected: 8`, taken from a real production span).
2. All 8 cohort ids resolve in the cache; none archived.
3. No `?layer`, so nothing filtered.
4. Two entries carry `priority` (`"10"` and `"20"`); they sort to positions 1 and 2, the other six keep their relative order behind them.
5. `cohort.read.latency` recorded with tag `cohort_count:8`; `cohort.read.count` +1.
6. Response: `200`, 8 entries, `has_more` absent.
7. Span duration in the sampled trace: **360 µs** for the `pgx.query` child; the whole request lands around the 0.91 ms p50.

#### Why it's built this way

> 💡 **Why enrich from a cache instead of joining:** the obvious implementation is one `SELECT … FROM cohort_participations JOIN cohort_definitions`. That would be a single query too, but it would make every app open pay for a join against a table whose contents change a few times a month. The cache turns the join into a hash lookup and makes the query plan a pure partial-index scan. At 44.8 M calls/30 d the difference is real.

> ⚠️ **Gotcha:** the priority sort reads `metadata.priority` from the **definition**, and the definition's metadata values are `string`, so `"9"` vs `"10"` is parsed with `strconv.Atoi` and compared numerically — but `"9.5"` fails to parse and falls back to lexicographic. Mixed numeric and non-numeric priorities in one response produce a sort order that is stable but hard to predict.

> 🔥 **Incident risk:** the silent-drop behaviour in step 5 is the mechanism behind the worst realistic incident for this service. If the definition cache is empty or stale-and-wrong on all instances, **every** row is dropped and every user gets `{"cohorts": []}` with HTTP 200. No 5xx, no latency change, no error-rate alert. The only signal is `cohort.read.empty_result / cohort.read.count` crossing 10 % (monitor 114328357, §15.6). Baseline is **0.595 %**.

> 💡 **Why `has_more` rather than pagination:** paginating the primary read would push a second round trip onto the app-open path for a case that has never occurred (86 cohorts exist in total, so 1,000 is ~12× the theoretical maximum). The cap is a memory guard, not a feature.

### 10.2 Check one membership

*Endpoint 5. 4,766,157 calls / 30 d. p95 1.78 ms.*

#### What's happening (plain English)

"Is this specific user in this specific cohort?" — used by callers that only care about one flag and don't want the whole list. It never fails with "not found": if the cohort doesn't exist, or the user isn't in it, the answer is simply *no*.

#### How it works in code

`participation.Controller.GetUserSingleCohort` (`internal/participation/controller.go:93`) → `Service.GetUserSingleCohort` (`internal/participation/service.go:240-279`).

```mermaid
flowchart TD
    A["GET /users/:uid/cohorts/:cohort_id"] --> B["cohortService.GetCachedByUUID(cohort_id)"]
    B -->|hit| E["repo.FindByUserAndCohort(uid, def.ID)"]
    B -->|miss| C["cohortService.GetByUUID(ctx, uuid) → DB"]
    C -->|error| D["200 {user_id, cohort_id, is_active:false}<br/>NOTE: no cohort_name"]
    C -->|found| E
    E -->|row nil OR !is_active| F["200 {…, cohort_name, is_active:false}"]
    E -->|active row| G["200 {…, is_active:true, activated_at, source, cohort_metadata}"]
    E -->|db error| H["500 internal server error"]
```

The DB read is `SELECT … WHERE user_id = $1 AND cohort_id = $2` on the **reader** pool (`internal/participation/repo.go:131`), served by the composite primary key. `pgx.ErrNoRows` is translated to `(nil, nil)` — not an error (`:135-138`).

**Data touched:** `cohort_participations` (R), `cohort_definitions` (R via cache, DB fallback).

**Alternate paths**

| Path | Response |
|---|---|
| Unknown cohort UUID | `200 {"user_id":…, "cohort_id":"<echoed input>", "is_active":false}` — **`cohort_name` is absent**, which is the only way to tell this case from "user not a member" |
| Cohort exists, user not a member | `200 {…, "cohort_name":"X", "is_active":false}` |
| Cohort exists, membership inactive | Identical to the previous row — `activated_at` and `source` are withheld |
| Archived cohort | Cache miss → DB fallback succeeds → treated as a normal cohort. **An archived cohort still answers `true` here**, unlike the list endpoint which drops it. |
| DB error on the participation read | `500` |

**Signals:** APM `http.request` resource `get_/cohort-service/api/v1/users/:user_id/cohorts/:cohort_id`; one `pgx.query`; `cohort.definition.cache.hit`/`miss`. **No `cohort.read.count`** — this path does not emit the read counters at all.

#### Why it's built this way

> ⚠️ **Gotcha:** the archived-cohort inconsistency is real and undocumented. `GET /users/:id/cohorts` filters archived cohorts out (the cache is active-only). `GET /users/:id/cohorts/:cohort_id` falls back to `repo.FindByUUID`, which has **no status filter** (`internal/cohort/repo.go:147`), so it happily returns `is_active: true` for a membership in an archived cohort. A caller that switches between the two endpoints will see different answers for the same user and cohort.

> 💡 **Why never 404:** these are service-to-service calls on a render path. A 404 forces every caller to write error handling for a case that is semantically just "no". Returning `is_active: false` means a caller can do `if resp.is_active { … }` and be correct in every case. Recorded as a house convention in `CLAUDE.md`.

### 10.3 Upsert a single participation (by UUID or by name)

*Endpoints 14 and 15. 2,601,002 calls / 30 d combined. p95 24.5 / 27.2 ms.*

#### What's happening (plain English)

Put one user into a cohort, or take them out. This is how another service says "this person just clicked the NRI activation button, tag them" — `canopy-service` does exactly that 709 times a week against `NRI_BENE_ACTIVATE_CLICK`, and `app-server-service` does it against `VOICE_AGENT_ENABLED`.

Two variants exist because some callers know the cohort's UUID and some only know its name. `by-name` was added later (commit `690dc5e`, "adding new endpoint") so a caller can hard-code `PRIORITY_SUPPORT` in its own source instead of carrying a UUID through config.

Whichever variant you use, the write is marked `MANUAL`, and **that makes it permanent as far as automation is concerned** — the rule engine will never change it back.

#### How it works in code

```mermaid
sequenceDiagram
    autonumber
    participant CL as canopy-service
    participant CT as participation.Controller
    participant SV as participation.Service
    participant CS as cohort.Service
    participant RP as participation.Repository
    participant PGW as Postgres writer
    participant K as Kafka producer

    CL->>CT: PUT /admin/api/v1/cohorts/by-name/NRI_BENE_ACTIVATE_CLICK/participations/{uid}
    CT->>CT: ShouldBindJSON(UpsertParticipationRequest)
    CT->>SV: UpsertParticipationByName(ctx, name, uid, req)
    SV->>SV: validateUserID (1..256 chars)
    SV->>SV: validateMetadata (key<=50, value<=500)
    SV->>CS: GetByName(ctx, name)  [cache first, DB fallback]
    alt not found OR status != ACTIVE
        CS-->>SV: err / archived
        SV-->>CT: ErrCohortNotActive
        CT-->>CL: 400 {"error":"cohort definition does not exist or is not active"}
    else active
        CS-->>SV: *CohortDefinition{ID, UUID, Name}
        SV->>RP: Upsert(&Participation{uid, def.ID, isActive, MANUAL, metadata})
        RP->>PGW: INSERT ... ON CONFLICT (user_id,cohort_id) DO UPDATE ... RETURNING
        PGW-->>RP: row
        SV->>SV: metrics.ParticipationWrite("MANUAL")
        SV->>K: PublishMembershipChange(cohort.membership_changed)
        Note over SV,K: best effort, failure only logged
        SV-->>CT: (participation, def.UUID)
        CT-->>CL: 200 UpsertParticipationResponse
    end
```

Both entry points converge on one function so they cannot drift:

```go
// internal/participation/service.go:327
func (s *Service) upsertForDef(ctx context.Context, def *cohort.CohortDefinition,
                               userID string, req *UpsertParticipationRequest) (*Participation, error) {
	p := &Participation{
		UserID: userID, CohortID: def.ID,
		IsActive: req.GetIsActive(),      // defaults to TRUE when omitted
		Source:   SourceManual,
		Metadata: req.Metadata,
	}
	result, err := s.repo.Upsert(ctx, p)
	if err == nil {
		s.metrics.ParticipationWrite(SourceManual)
		s.publishChange(ctx, def.UUID, def.Name, result.UserID, result.IsActive, SourceManual)
	}
	return result, err
}
```

**The upsert SQL** (`internal/participation/repo.go:103-120`) — the timestamp transitions are entirely in SQL:

```sql
INSERT INTO cohort_participations
  (user_id, cohort_id, is_active, source, metadata, activated_at, created_at, updated_at)
VALUES ($1, $2, $3, $4, $5, CASE WHEN $3 THEN NOW() ELSE NULL END, NOW(), NOW())
ON CONFLICT (user_id, cohort_id) DO UPDATE SET
  is_active = $3,
  source    = $4,
  metadata  = $5,
  activated_at = CASE
      WHEN $3 AND NOT cohort_participations.is_active THEN NOW()          -- reactivation
      WHEN $3 AND     cohort_participations.is_active THEN cohort_participations.activated_at
      ELSE cohort_participations.activated_at                              -- deactivating: keep
  END,
  deactivated_at = CASE
      WHEN NOT $3 AND cohort_participations.is_active THEN NOW()           -- just deactivated
      WHEN $3 THEN NULL                                                    -- reactivated: clear
      ELSE cohort_participations.deactivated_at
  END,
  updated_at = NOW()
RETURNING user_id, cohort_id, is_active, source, metadata,
          activated_at, deactivated_at, created_at, updated_at
```

**Data touched:** `cohort_participations` (W, one row), `cohort_definitions` (R via cache / DB).

**Transaction boundaries:** the SQL statement is atomic. The **Kafka publish is outside it** — the row is committed before the event is attempted, so a publish failure leaves the DB correct and the event stream short by one.

**Alternate paths**

| Path | Result |
|---|---|
| `is_active` omitted | Defaults to `true` (`internal/participation/model.go:34-39`) |
| `user_id` empty or > 256 chars | `400 ErrInvalidUserID` |
| metadata key > 50 or value > 500 chars | `400 ErrMetadataKeyTooLong` / `…ValTooLong` |
| Unknown cohort UUID/name | `400 ErrCohortNotActive` |
| Archived cohort | `400 ErrCohortNotActive` — identical message |
| Row already exists with the same values | Still an `UPDATE`; `updated_at` moves; an event is still published |
| Row currently owned by `RULE_ENGINE` | **Overwritten**, and `source` flips to `MANUAL` — the user is now permanently outside automation for this cohort |
| Kafka down | Row committed; `logger.Errorf("Failed to publish membership change …")`; `200` returned |
| Writer DB down | `500` |

**Idempotency:** yes, by construction. Same request twice → same final row (only `updated_at` moves) and two events.

**Signals:** APM resource `put_/cohort-service/admin/api/v1/cohorts/:cohort_id/participations/:user_id` (or `…/by-name/:cohort_name/…`); one `pgx.query` against the **writer**; metric `cohort.participation.write{source:manual}`; a Kafka produce span. No log on success.

**Concrete example**

`PUT /cohort-service/admin/api/v1/cohorts/by-name/PRIORITY_SUPPORT/participations/11a05e2b-…` with `{"metadata":{"reason":"vip escalation"}}`:

1. `is_active` omitted → `true`.
2. `PRIORITY_SUPPORT` resolves from the cache to `id=47`, `uuid=1f66b1d4-…`, status `ACTIVE`.
3. No row exists → `INSERT`; `activated_at = NOW()`, `deactivated_at = NULL`.
4. `cohort.participation.write{source:manual}` +1.
5. Event published: `{"user_id":"11a05e2b-…","cohort_id":"1f66b1d4-…","cohort_name":"PRIORITY_SUPPORT","is_active":true,"source":"MANUAL"}`.
6. `200` with `cohort_id` set to the resolved **UUID** (not the name).

#### Why it's built this way

> 💡 **Why `is_active` defaults to true:** the overwhelmingly common call is "add this user". Making the common case a body-less PUT keeps callers simple. Removal is the explicit `{"is_active": false}`.

> ⚠️ **Gotcha:** deactivating does **not** clear `activated_at` — the `ELSE cohort_participations.activated_at` branch keeps it. So a row can have both `activated_at` and `deactivated_at` set, which is correct (it records when they joined and when they left) but surprises people writing reports.

> ⚠️ **Gotcha:** `metadata` is **replaced wholesale**, not merged. `{"metadata":{}}` wipes any existing metadata; omitting `metadata` sends `null`, which `json.Marshal` renders as the JSON literal `null` and stores as SQL `NULL` — also wiping it. There is no way to update `is_active` while preserving metadata in one call.

> 🔥 **Incident risk:** the `RULE_ENGINE → MANUAL` promotion is one-way and silent. A well-meaning ops fix ("just tag this one user manually") permanently removes that user from automation for that cohort. There is no alert, no audit trail beyond `source`, and the only way back is `DELETE` the row and wait for the next attribute event. If someone bulk-fixes 10,000 users this way, 10,000 users leave automation. §19.1.


### 10.4 Bulk upload

> 🔄 **Updated 2026-12-21:** the bulk pipeline no longer publishes Kafka events (`c52ef1e`, #127). Each 500-row batch now does only the DB upsert and the progress UPDATE (`internal/participation/service.go:670-673`). Skip the publish step in the flow below.

*Endpoint 18. 51,656 calls / 30 d. 988,008 records processed. 24,756 COMPLETED, 11 FAILED. p95 68.3 ms.*

#### What's happening (plain English)

Growth wants to put 200,000 users into a new cohort. They don't want to make 200,000 API calls, so they hand the service either a JSON list or a CSV file.

The service makes one decision up front: **is this small or large?** Under 1,000 rows, it does the work right there in the HTTP request and returns the final result — you get a `200` and it's done. At 1,000 rows or more, it can't hold the connection open that long, so it returns a `202` with a tracking id and does the work in the background. For CSV files that means first parking the file in S3, because the background work has to survive the HTTP request ending.

Either way, the work is the same shape: chop the list into batches of 500, run up to 4 batches at a time, and write each batch with a single multi-row `INSERT ... ON CONFLICT` so re-uploading the same list is harmless. Progress is written back to a tracking row after every batch, so you can poll and watch `processed_records` climb.

If more than 10 % of the rows fail, the whole operation is marked `FAILED` — a deliberate "this went badly enough that a human should look" signal. The rows that *did* succeed are **not** rolled back.

#### How it works in code

```mermaid
flowchart TD
    A["POST /admin/api/v1/cohorts/:cohort_id/bulk-upload"] --> B{"Content-Type<br/>multipart/form-data?"}

    B -->|no| C["bulkUploadJSON<br/>ShouldBindJSON(BulkUploadRequest)"]
    C --> C1["totalRecords = len(add_users)+len(remove_users)"]
    C1 --> C2{"0 rows?"}
    C2 -->|yes| CE["400 ErrEmptyBulkUpload"]
    C2 -->|no| C3{"> max_bulk_upload_records<br/>(1,000,000)?"}
    C3 -->|yes| CE2["400 ErrBulkUploadTooLarge"]
    C3 -->|no| D

    B -->|yes| E["bulkUploadCSV<br/>PostForm initiated_by + FormFile file"]
    E --> E1["countCSVLines(file)<br/>newline scan, no parsing"]
    E1 --> E2["file.Seek(0, SeekStart)"]
    E2 --> D

    D["cohortService.GetByUUID → must be ACTIVE"] -->|not active| DE["400 ErrCohortNotActive"]
    D -->|active| F["bulkRepo.Create → bulk_operations row<br/>status=PENDING, RETURNING id, uuid"]

    F --> G{"totalRecords < 1000?"}

    G -->|"yes (JSON)"| H1["newSliceBatchReader(entries, 500)"]
    G -->|"yes (CSV)"| H2["newCSVBatchReader(multipart.File, 500)"]
    H1 --> P["processBulkUpload (SYNCHRONOUS)"]
    H2 --> P
    P --> R200["200 with final counts"]

    G -->|"no (JSON)"| I1["go func with 30m timeout<br/>on s.shutdownCtx"]
    I1 --> P2["processBulkUpload"]
    G -->|"no (CSV)"| J{"fileStorage == nil?"}
    J -->|yes| JE["400 ErrS3NotConfigured"]
    J -->|no| K["S3 PutObject bulk-uploads/&lt;op-uuid&gt;.csv"]
    K -->|upload fails| KE["failOperation(FAILED) + 500"]
    K -->|ok| L["go func: S3 GetObject → newCSVBatchReader"]
    L --> P2
    P2 --> M{"result.Status == COMPLETED?"}
    M -->|yes| N["S3 DeleteObject"]
    M -->|no| O["keep the object for debugging"]
    I1 --> R202["202 IN_PROGRESS + operation_id"]
    L --> R202
```

**The batch pipeline** — `processBulkUpload` (`internal/participation/service.go:587-725`):

```mermaid
sequenceDiagram
    autonumber
    participant P as processBulkUpload
    participant BR as BatchReader
    participant SEM as semaphore (cap 4)
    participant W as batch goroutine
    participant PGW as Postgres writer
    participant BO as bulk_operations
    participant K as Kafka

    P->>BO: UPDATE status = IN_PROGRESS
    loop until NextBatch returns (nil, nil)
        P->>BR: NextBatch()
        alt read error
            BR-->>P: err
            P->>P: failureCount += (total - processed), readErr = true, break
        else batch of <=500
            P->>SEM: acquire
            P->>W: go func(batch, offset)
            W->>PGW: multi-row INSERT ... ON CONFLICT DO UPDATE (30s timeout)
            alt ok
                PGW-->>W: RowsAffected
                W->>W: successCount += affected
                W->>K: publishBulkChanges(batch)   [outside the mutex]
            else error or panic
                W->>W: failureCount += len(batch), append ErrorDetail (cap 1000)
            end
            W->>BO: UPDATE progress (processed/success/failure/error_details)
            W->>SEM: release
        end
    end
    P->>P: wg.Wait()
    P->>P: status = COMPLETED, unless readErr OR failure% > 10
    P->>BO: final UPDATE (status, counts, completed_at, error_details)
    P->>P: metrics BulkRecordsProcessed / BulkOperationDuration / BulkOperation(status)
```

**Key implementation details**

| Detail | Where | Value |
|---|---|---|
| Sync/async threshold | `internal/participation/service.go:444`, `:504` | hardcoded `1000` — **not** configurable |
| Batch size | `bulk_operations.batch_size` | 500 |
| Max concurrent batches | `bulk_operations.max_concurrent_batches` | 4 (semaphore channel, `:601`) |
| Max records | `bulk_operations.max_bulk_upload_records` | 1,000,000 |
| Failure threshold | `bulk_operations.failure_threshold_percent` | 10 % |
| Error-detail cap | `MaxErrorDetails` | 1,000 (`:21`) |
| Async timeout | `context.WithTimeout(s.shutdownCtx, 30*time.Minute)` | 30 min |
| Per-batch SQL timeout | `bulkQueryTimeout` | 30 s (`internal/participation/repo.go:18`) |
| S3 key | `fmt.Sprintf("%s/%s.csv", s.s3Prefix, op.UUID)` | `bulk-uploads/<operation-uuid>.csv` |
| Graceful shutdown | `Service.Shutdown` waits on a `WaitGroup`, then force-cancels after **5 minutes** (`:69-83`) | |

**CSV format** (`internal/participation/batch_reader.go:48-114`): header must be exactly `user_id,action` (case-insensitive, trimmed). Each row: `<user_id>,add` → `is_active = true`; `<user_id>,remove` → `is_active = false`. Anything else → `ErrInvalidCSVAction`. Rows are streamed with `encoding/csv`, never fully materialised; `metadata` is set to `{}`.

`countCSVLines` (`:118-156`) counts `\n` bytes in 32 KiB chunks, subtracts one for the header, and adds one if the file doesn't end in a newline. It explicitly assumes **no quoted fields containing newlines** — valid for `user_id,action`, and would silently miscount otherwise.

**Data touched**

| Step | Table | R/W |
|---|---|---|
| Resolve cohort | `cohort_definitions` | R (cache/DB) |
| Create op | `bulk_operations` | W (INSERT, `RETURNING id, uuid`) |
| Per batch | `cohort_participations` | W (multi-row upsert) |
| Per batch | `bulk_operations` | W (progress UPDATE) |
| Final | `bulk_operations` | W (terminal UPDATE) |

**Transaction boundaries — read this carefully**

* Each **batch** is one atomic statement (500 rows in, 500 rows upserted, or none).
* The **operation** is *not* transactional. There is no rollback. A run that dies at batch 300 of 400 leaves 150,000 rows written and 50,000 not.
* The progress `UPDATE` and the participation upsert are **separate statements**, so `bulk_operations` can be momentarily behind reality.
* An interrupted async run leaves the op row at `IN_PROGRESS` with `completed_at = NULL` forever, until §10.12 sweeps it on the next boot.

**Alternate paths**

| Path | Behaviour |
|---|---|
| Empty payload / empty CSV | `400 ErrEmptyBulkUpload` |
| > 1,000,000 rows | `400 ErrBulkUploadTooLarge` |
| Bad CSV header | `400 ErrInvalidCSVHeader` |
| Bad action word | `400` on the sync path. **On the async path the reader error surfaces mid-run**: all unprocessed rows are counted as failures and the op ends `FAILED`. |
| Invalid `user_id` in the JSON list | `400` before anything is written (`buildBulkEntries`, `:560-585`) |
| Invalid `user_id` in a CSV row | Reader error mid-stream → all remaining rows counted failed → op `FAILED` |
| Missing `initiated_by` on multipart | `400 ErrMissingInitiatedBy` |
| Missing `file` on multipart | `400 ErrMissingCSVFile` |
| CSV ≥ 1,000 rows and no S3 bucket | `400 ErrS3NotConfigured` |
| S3 upload fails | Op marked `FAILED` with the error text, `500` returned |
| S3 download fails in the goroutine | Op marked `FAILED`, object **kept** |
| One batch fails | Other batches continue; 500 rows counted failed; `error_details` gets one entry |
| A batch goroutine panics | `recover()` (`:635-651`) counts the batch failed and records it. Other batches unaffected. |
| Duplicate user in the same batch | 🔥 **Postgres aborts the whole statement** — `ON CONFLICT DO UPDATE command cannot affect row a second time`. The entire 500-row batch fails. There is **no de-duplication** of the input list. |
| > 10 % failures | Terminal status `FAILED`; the successful rows stay written |
| Process killed mid-run | Op stuck `IN_PROGRESS`; swept to `FAILED` on next boot (30-min threshold) |
| Shutdown during an async run | `Shutdown()` waits up to 5 min, then cancels the context; in-flight batches error out |

**Idempotency:** the *writes* are idempotent (upsert). The *operation* is not — every POST creates a new `bulk_operations` row. Re-running a failed upload is safe and is the documented recovery (`observability/monitors/cohort-bulk-failed.json`: *"Re-run the upload once the root cause is fixed (upserts are idempotent)"*).

**What you see while it runs**

| Signal | Value |
|---|---|
| APM | `http.request` resource `post_/cohort-service/admin/api/v1/cohorts/:cohort_id/bulk-upload`; N `pgx.query` spans against the writer. **Async work happens after the HTTP span closes**, so background batches are orphan spans on `s.shutdownCtx`, not children of the request. |
| Metrics | `cohort.bulk.records_processed` (+total), `cohort.bulk.operation.duration` (timing), `cohort.bulk.operation{outcome:completed\|failed}` |
| Logs (failure only) | `"Bulk write error"` with fields `batch_start`, `batch_size`, `cohort_id`; `"Panic in bulk batch goroutine"`; `"Failed to download CSV from S3 for async bulk upload"`; `"Failed to parse CSV header in async bulk upload"`; `"Failed to delete CSV from S3 after processing"` |
| Logs (info) | `"publishing %d bulk membership change events: cohort=%s"` — one per batch |
| Poll | `GET /admin/api/v1/operations/<uuid>` |

**Concrete end-to-end example**

A 48,500-row CSV for `PRIORITY_SUPPORT` (`cohort_id = 47`):

1. `POST … /cohorts/1f66b1d4-…/bulk-upload`, multipart, `initiated_by=growth-ops@aspora.com`.
2. `countCSVLines` → 48,500. Under 1,000,000, over 1,000.
3. `bulk_operations` row inserted: `uuid=4de1c1e0-…`, `status=PENDING`, `total_records=48500`, `started_at=2026-08-31T08:14:00.221Z`.
4. `PutObject bulk-uploads/4de1c1e0-….csv`.
5. `202 {"operation_id":"4de1c1e0-…","status":"IN_PROGRESS","total_records":48500,"message":"Bulk upload initiated. Use GET /admin/api/v1/operations/4de1c1e0-… to check status."}`.
6. Goroutine: `GetObject` → streaming CSV reader → 97 batches of 500.
7. 4 batches in flight at a time. After each, `bulk_operations.processed_records` advances by 500.
8. All succeed → `success_count = 48500`, `failure_count = 0`, `status = COMPLETED`, `completed_at = 08:14:23.809Z` — **23.6 s**, matching the measured median `cohort.bulk.operation.duration` of 23.58 ms… ⚠️ note the unit: the metric's median is **23.58 ms**, so the *typical* production bulk op is tiny (a handful of rows), not a 48 k CSV. The 30-day maximum is **2,144 ms**.
9. `DeleteObject` removes the CSV.
10. 97 batches × 500 = 48,500 `cohort.membership_changed` events published in batches of 100.

#### Why it's built this way

> 💡 **Why 1,000 as the sync/async cut-off:** at 500 rows per batch and 4 concurrent batches, 999 rows is two batch waves. A production batch takes ~5–25 ms, so the sync path stays comfortably inside a client timeout. The number is hardcoded twice (`:444`, `:504`) rather than configurable — changing it means editing two lines.

> 💡 **Why S3 rather than keeping the multipart file:** `multipart.File` is backed by a temp file that Gin deletes when the request ends. The async goroutine outlives the request, so the bytes must go somewhere durable first. S3 also means the file survives a crash and can be inspected — which is why the object is **deliberately not deleted on failure** (`:544-549`).

> 💡 **Why `error_details` is capped at 1,000:** a 1,000,000-row upload where everything fails would otherwise build a 1 M-element JSONB document in memory and try to write it to a single column. The cap bounds both. `error_details_truncated: true` tells the caller they're seeing a sample.

> ⚠️ **Gotcha:** errors are recorded **per batch, not per row**. `ErrorDetail.UserID` is almost always `""` and the message is `"batch at offset 1000 failed: <pg error>"`. You cannot tell *which* of the 500 users in that batch was the problem — you have to reason from the Postgres error text.

> 🔥 **Incident risk:** the duplicate-user-in-one-batch failure is the most likely real-world bulk failure and it is completely undocumented in the API contract. A CSV exported from a query with a bad join will contain duplicates; Postgres will reject the whole 500-row batch; if duplicates are spread through the file, more than 10 % of batches fail and the whole operation is marked `FAILED` even though most rows would have been fine. **De-duplicate your input before uploading.**

> 🔥 **Incident risk:** async work runs on `s.shutdownCtx`, and a deploy calls `Shutdown()`, which waits **5 minutes** and then cancels. A 30-minute bulk upload will be killed by any deploy. The op is then swept to `FAILED` on the next boot (after the 30-minute staleness threshold) — 5 such sweeps happened in the last 30 days (`cohort.bulk.stale_recovered` = 5).

### 10.5 Composite cohorts — resolve for a category

*Endpoint 6. **Zero production traffic.** Documented because the code path is live and the surface variant (§10.6) reuses most of it.*

#### What's happening (plain English)

Some product questions aren't "is the user in cohort X?" but "is the user in A and B but not C?". Rather than making every consumer implement that boolean logic, a **composite cohort** is a named rule over the base cohorts: `NOT_HAS_FIRST_TRANSFER` is literally *"not in `HAS_FIRST_TRANSFER`"*.

Nothing is stored per user. When the question is asked, the service reads the user's real memberships, evaluates each rule against them, and returns the base memberships plus the names of every composite that matched. Ask again a second later and it recomputes from scratch.

Composites are grouped into **categories**, and you must name one — you never get "all composites everywhere".

#### How it works in code

`composite.Controller.GetUserCompositeCohorts` (`internal/composite/controller.go:22`) → `Service.ResolveForCategory` (`internal/composite/service.go:43-110`).

```mermaid
sequenceDiagram
    autonumber
    participant CL as caller
    participant CT as composite.Controller
    participant SV as composite.Service
    participant RP as composite.Repository
    participant PS as participation.Service
    participant CS as cohort.Service (cache)
    participant M as metrics

    CL->>CT: GET /users/{uid}/composite-cohorts?category=nri_cross_sell
    CT->>CT: category empty? -> 400
    CT->>SV: ResolveForCategory(ctx, uid, category)
    SV->>RP: FindCategoryByName(category)
    alt unknown
        RP-->>SV: ErrCategoryNotFound
        SV-->>CT: err
        CT-->>CL: 404
    end
    SV->>RP: FindEnabledDefinitionsByCategory(category)
    SV->>PS: GetUserCohorts(ctx, uid, "", nil)   [full §10.1 read]
    SV->>CS: GetActiveCohortNames()
    loop each enabled definition
        SV->>SV: json.Unmarshal(rule_expression)
        alt malformed
            SV->>SV: log WARN, skip this definition only
        else
            SV->>SV: Evaluate(expr, has)
            opt leaf not in user's set AND not an active cohort
                SV->>M: CompositeLeafStale(composite, leaf, category)
            end
            opt matched
                SV->>SV: append {cohort_name, source: "COMPOSITE"}
            end
        end
    end
    SV->>M: CompositeResolved(elapsed, matched, ok)
    SV-->>CT: {user_id, category, cohorts[]}
    CT-->>CL: 200
```

**The rule tree** (`internal/composite/model.go:42-47`) — exactly one field set per node:

```go
type RuleExpression struct {
	And []RuleExpression `json:"and,omitempty"`
	Or  []RuleExpression `json:"or,omitempty"`
	Not *RuleExpression  `json:"not,omitempty"`
	Has *string          `json:"has,omitempty"`
}
```

`Evaluate` (`internal/composite/evaluator.go:12-38`) is a plain recursive walk. **A nil node evaluates to `true`** — the "unconditional / DEFAULT rule" convention borrowed from canvas.

The `has` closure is where the stale-leaf detection lives (`internal/composite/service.go:87-95`):

```go
has := func(n string) bool {
	if _, ok := names[n]; ok { return true }                 // user is in it
	if _, active := activeNames[n]; !active && s.metrics != nil {
		s.metrics.CompositeLeafStale(currentComposite, n, category)  // it doesn't exist any more
	}
	return false
}
```

That distinguishes *"the user isn't in this cohort"* from *"this cohort no longer exists"* — both return false, but the second is a bug.

**Response shape:** base cohorts (with their real `source`) **merged with** matched composites (`source: "COMPOSITE"`). A name can legitimately appear twice, once as each — `internal/composite/model.go:79-81` says this is intentional and preserved.

**Data touched:** `composite_cohort_categories` (R), `composite_cohort_definitions` (R), plus everything §10.1 touches.

**Alternate paths**

| Path | Result |
|---|---|
| `?category=` missing | `400` |
| Unknown category | `404 ErrCategoryNotFound` |
| Category with no enabled definitions | `200` with only the base cohorts |
| One definition has malformed JSON | Logged `"skipping malformed composite rule %s"`, that definition skipped, request succeeds |
| A `has` leaf names an archived cohort | Evaluates `false`; `cohort.composite.leaf.stale` emitted |
| Base read fails | Error propagates → `500` |

**Signals:** `cohort.composite.resolve.latency{outcome,matched_count}` — **has never reported in production**, consistent with zero traffic. `cohort.composite.leaf.stale{composite,leaf,category}` — also no data.

#### Why it's built this way

> 💡 **Why derived rather than materialised:** a stored composite membership would need recomputing whenever *any* base membership changed — i.e. on every one of the 3.7 M rule-engine writes per month, fanned out across every composite that references the affected cohort. Computing at read time makes rule edits instantly effective and eliminates a whole class of reconciliation bugs. The cost is measurable and small: p95 4.55 ms for the surface variant.

> 💡 **Why single-layer only:** `has` leaves may reference base cohorts only, never other composites. That removes recursion, evaluation ordering, and cycle detection from the design entirely (`internal/composite/model.go:39-41`).

> ⚠️ **Gotcha:** a nil node evaluating to `true` means `{}` — an empty JSON object — would match everyone. `validateExpression` (`internal/composite/evaluator.go:44-93`) rejects `{}` and `{"and":[]}` at write time by counting *field presence*, not length. The `true` default only applies to genuinely absent sub-nodes.


### 10.6 Surface-prioritised resolve

*Endpoint 7. 3,172,324 calls / 30 d. p95 4.55 ms. Callers: `canopy-service` (11,134 / 7 d), `app-server-service` (4,207 / 7 d), `canvas-service` (588 / 7 d).*

#### What's happening (plain English)

The composite layer answers "which derived cohorts does this user match?". That isn't enough for a screen with one slot. The home screen can show *one* hero card; if a user matches three different cross-sell composites, something has to decide which one wins.

A **surface** is a named slot — `home`, `rewards`. For each surface you rank the composites that are allowed to appear there. At read time the service takes the intersection of *"defined in this category"* and *"ranked on this surface"*, evaluates each candidate in rank order against the user's real memberships, and hands back the matches with the best-ranked one flagged as `winner`.

If nothing matches, `winner` is `null` — and the key is always present, so callers can rely on it existing.

#### How it works in code

Three gates, in order (`internal/composite/surface_service.go:29-96`):

```
gate 1  DEFINED_IN(category) ∩ RANKED_ON(surface)   → one SQL join
gate 2  enabled = TRUE                              → in the same join
gate 3  MATCHED(user)                               → Evaluate() per candidate, in rank order
```

```mermaid
sequenceDiagram
    autonumber
    participant CL as canopy-service
    participant CT as composite.SurfaceController
    participant SS as composite.SurfaceService
    participant RP as composite.Repository
    participant PS as participation.Service
    participant M as metrics

    CL->>CT: GET /users/{uid}/composite-cohorts/resolve?category=nri_cross_sell&surface=home
    CT->>CT: category or surface empty -> 400
    CT->>SS: ResolveRankedForSurface(ctx, uid, category, surface)
    SS->>RP: FindSurfaceByName(surface)
    alt not found
        SS->>M: SurfaceUnknown("surface")
        SS-->>CT: ErrSurfaceNotFound -> 404
    end
    SS->>RP: FindCategoryByName(category)
    alt not found
        SS->>M: SurfaceUnknown("category")
        SS-->>CT: ErrCategoryNotFound -> 404
    end
    SS->>RP: FindRankedDefinitionsForSurface(surface, category)
    Note over RP: 4-table join, ORDER BY p.rank ASC, d.composite_cohort_name ASC
    SS->>PS: GetUserCohorts(ctx, uid, "", nil)
    SS->>SS: names := set of active base cohort names
    loop candidates in rank order
        SS->>SS: json.Unmarshal(rule_expression)
        alt malformed
            SS->>SS: log WARN, skip
        else Evaluate(expr, has)
            opt true
                SS->>SS: append {cohort_name, rank, sub_category}
                SS->>SS: if winner == nil -> winner = name
            end
        end
    end
    SS->>M: SurfaceResolved(elapsed, matched, ok)
    SS-->>CT: SurfaceResolveResponse
    CT-->>CL: 200
```

**The resolve query** (`internal/composite/surface_repo.go:297-304`):

```sql
SELECT d.composite_cohort_name, d.rule_expression, d.sub_category, p.rank
FROM composite_cohort_surface_priorities p
JOIN composite_cohort_surfaces   s ON s.id = p.surface_id  AND s.name = $1
JOIN composite_cohort_categories c ON c.id = p.category_id AND c.name = $2
JOIN composite_cohort_definitions d ON d.id = p.composite_cohort_id
                                   AND d.category_id = p.category_id   -- defence in depth
WHERE d.enabled = TRUE
ORDER BY p.rank ASC, d.composite_cohort_name ASC
```

Served by `idx_surface_prio_lookup (surface_id, category_id, rank)`.

**Data touched:** `composite_cohort_surfaces` (R), `composite_cohort_categories` (R), `composite_cohort_surface_priorities` (R), `composite_cohort_definitions` (R), plus everything §10.1 touches. **Four Postgres round trips per request** (surface, category, ranked join, participations) — no cache anywhere in this path.

**Alternate paths**

| Path | Result |
|---|---|
| Either query param missing | `400 {"error":"category and surface query parameters are required"}` |
| Unknown surface | `404` + `cohort.composite.surface.unknown{kind:surface}` |
| Unknown category | `404` + `cohort.composite.surface.unknown{kind:category}` |
| Nothing ranked for that (surface, category) | `200 {"winner": null, "cohorts": []}` |
| Composite moved to a different category after being ranked | Dropped by `AND d.category_id = p.category_id` — it silently stops appearing rather than mis-ranking |
| Composite deactivated | Dropped by `WHERE d.enabled = TRUE` |
| Malformed stored rule | Skipped with a WARN; the rest of the ranking still resolves |
| Two composites share a rank | Both returned; the winner is the alphabetically-first `composite_cohort_name` |
| Base read fails | `500` |

**Measured behaviour, 30 days**

| Metric | Value | Query |
|---|---|---|
| Resolves | **1,699,552** (statsd; APM counts 3,172,324 HTTP calls — see §13.10) | `sum:cohort.composite.surface.resolve.latency.count{env:prod} by {outcome}.as_count()` — all `outcome:success` |
| Latency p50 / p95 / max | **2.71 / 3.13 / 49.43 ms** | `avg:cohort.composite.surface.resolve.latency.median\|.95percentile{env:prod}`, `max:…max{env:prod}` |
| Failures | **0** — no `outcome:failure` series | same |
| Unknown surface/category 404s | **0** — `cohort.composite.surface.unknown` has no data | `sum:cohort.composite.surface.unknown{env:prod} by {kind}.as_count()` |

**How to read this:** zero `outcome:failure` and zero `surface.unknown` over 3.17 M calls means every caller is passing a valid `(category, surface)` pair and no DB error has occurred. The 49 ms maximum against a 3.13 ms p95 is a single tail excursion, most likely a slow Postgres round trip.

**Concrete example**

`GET …/users/11a05e2b-…/composite-cohorts/resolve?category=nri_cross_sell&surface=home`

1. Surface `home` → id 2. Category `nri_cross_sell` → id 3.
2. Ranked join returns three candidates: `NOT_HAS_FIRST_TRANSFER` (rank 1), `NRI_PREMIUM` (rank 2, `sub_category: premium_tier`), `NRI_SHIVALIK_ONBOARDING` (rank 4, `sub_category: onboarding`).
3. Base read: the user is in `{PRIORITY_SUPPORT, NRI_SHIVALIK_ONBOARDING, NRE_ELIGIBLE, …}` — **not** in `HAS_FIRST_TRANSFER`.
4. Rank 1: `{"not":{"has":"HAS_FIRST_TRANSFER"}}` → `has` returns false → `not` → **true**. Winner set.
5. Rank 2: `{"and":[{"has":"NRE_ELIGIBLE"},{"has":"HAS_FIRST_TRANSFER"}]}` → false.
6. Rank 4: `{"has":"NRI_SHIVALIK_ONBOARDING"}` → **true**.
7. Response: `winner: "NOT_HAS_FIRST_TRANSFER"`, `cohorts: [rank 1, rank 4]`.
8. `cohort.composite.surface.resolve.latency` recorded with `outcome:success, matched_count:2`.

#### Why it's built this way

> 💡 **Why `matched_count` is a metric tag rather than a separate metric:** it makes "how many users match nothing on the home surface?" a one-line Datadog query (`matched_count:0`) without a second emission. The tag is deliberately **omitted on failure** (`internal/metrics/metrics.go:252-261`), because on the error path `matched` is meaningless and would pollute the legitimate `matched_count:0` series.

> 💡 **Why no `has_winner` tag:** a winner exists iff `matched_count > 0`, so it is fully derivable. The comment at `internal/metrics/metrics.go:250-251` says exactly that.

> ⚠️ **Gotcha:** ranks are **not unique**. `idx_surface_prio_unique` is on `(surface_id, composite_cohort_id)`, not on `(surface_id, rank)`. Two composites can share rank 1, and the tie-break is alphabetical — which is deterministic but almost certainly not what whoever set the ranks intended.

> ⚠️ **Gotcha:** the composite that wins is **not** guaranteed to be in the response of §10.5 for the same category, because §10.5 evaluates *all* enabled definitions in the category while this evaluates only the *ranked* subset. A composite that exists but was never ranked on any surface is invisible here.

### 10.7 Archive a base cohort (and the composite archive guard)

*Endpoints 12 and 13. **Zero calls in the last 30 days** — but this is the highest-blast-radius operation in the service.*

#### What's happening (plain English)

Archiving a cohort is the closest thing to deleting it. The row stays, but it drops out of the in-memory catalogue, and because the read path silently ignores memberships whose cohort isn't in the catalogue, **every membership in that cohort instantly becomes invisible to every consumer**. If 200,000 users were in `PRIORITY_SUPPORT` and you archive it, 200,000 users lose priority support within 60 seconds, with no errors anywhere.

There is one guard, and it protects a subtler failure. A composite rule can say "user is *not* in `HAS_FIRST_TRANSFER`". If you archive `HAS_FIRST_TRANSFER`, that leaf starts evaluating false for everyone, so the composite starts matching *everyone* — its meaning silently inverts. To prevent that, archiving is **refused with a 409** if any enabled composite references the cohort, and the response lists exactly which ones. If you really mean it, you pass `?cascade=disable_composites` and the service disables those composites first, then archives.

#### How it works in code

```mermaid
sequenceDiagram
    autonumber
    participant OPS as admin caller
    participant CT as cohort.Controller
    participant CS as cohort.Service
    participant COMP as composite.Service (via interface)
    participant RP as composite.Repository
    participant CR as cohort.Repository
    participant CACHE as DefinitionCache

    OPS->>CT: PUT /admin/api/v1/cohorts/{uuid}/archive?updated_by=me[&cascade=disable_composites]
    CT->>CT: updated_by empty -> 400
    CT->>CS: Archive(ctx, uuid, updatedBy, {Cascade})
    CS->>CS: GetByUUID (cache, DB fallback)
    CS->>CS: checker := loadChecker()  [atomic.Value, nil = guard disabled]
    alt checker == nil
        CS->>CS: skip the guard entirely
    else cascade == false
        CS->>COMP: EnabledReferencing(baseName)
        COMP->>RP: SELECT ... WHERE enabled AND rule_expression::text LIKE the quoted-name pattern
        alt refs found
            CS-->>CT: *ArchiveBlockedError{BlockedBy}
            CT-->>OPS: 409 {error, blocking_composites:[{id,name,category}]}
        end
    else cascade == true
        CS->>CS: disabler := loadDisabler()
        alt disabler == nil
            CS-->>CT: ErrCascadeDisablerNotWired -> 500
        end
        CS->>COMP: DisableEnabledReferencing(baseName, updatedBy)
        COMP->>RP: EnabledReferencing (for the return list)
        COMP->>RP: UPDATE composite_cohort_definitions SET enabled=FALSE<br/>WHERE enabled AND rule_expression::text LIKE ... 
    end
    CS->>CR: UpdateStatus(id, 'ARCHIVED', updatedBy)
    CS->>CACHE: Remove(def.Name)   [THIS INSTANCE ONLY]
    CS-->>CT: definition (+ disabled refs)
    CT-->>OPS: 200
```

**The reference query** (`internal/composite/repo.go:374-386`) is a substring match on the JSONB text projection:

```sql
SELECT ... FROM composite_cohort_definitions d JOIN composite_cohort_categories c ...
WHERE d.enabled = TRUE
  AND d.rule_expression::text LIKE $1 ESCAPE '\'
ORDER BY d.composite_cohort_name
-- $1 = '%"' || escapeLikeWildcards(baseName) || '"%'
```

`escapeLikeWildcards` (`internal/composite/repo.go:93-98`) escapes `\`, `%` and `_`. That escaping is **load-bearing**: cohort names match `[A-Z][A-Z0-9_]{0,99}` and `_` is a single-character LIKE wildcard, so without it `"NRI_CROSS_SELL"` would false-match `"NRIACROSSXSELL"`. The `"` anchors prevent `"NRI"` matching inside `"NRI_ONBOARDING"`.

**Ordering is deliberate** (`internal/cohort/service.go:185-192`): on the cascade path, composites are disabled **before** the base archive. If the archive then fails, composites are merely conservatively disabled — no read-time meaning has flipped — and the whole operation can be retried idempotently.

**Data touched:** `cohort_definitions` (W, one row), `composite_cohort_definitions` (R always, W on cascade), `composite_cohort_categories` (R, joined).

**Transaction boundaries:** ⚠️ **none.** The cascade `UPDATE` and the base `UPDATE` are **two separate statements with no surrounding transaction**. A crash between them leaves composites disabled and the base cohort still active — the conservative direction, but not atomic.

**Alternate paths**

| Path | Result |
|---|---|
| `?updated_by` missing | `400` |
| Unknown UUID | `404 ErrCohortNotFound` |
| Already archived | Succeeds, `200`, `updated_at` refreshed — idempotent |
| Enabled composites reference it, no cascade | `409` + `blocking_composites` list; **nothing mutated** |
| `?cascade=disable_composites` but the disabler was never wired | `500 ErrCascadeDisablerNotWired` — deliberately *not* silently downgraded to the read-only guard |
| Guard not wired at all (tests, or a `cmd/main.go` bootstrap bug) | Guard skipped entirely; the archive proceeds unguarded |
| Composite references it but is **already disabled** | Not blocking. Archiving proceeds. When someone later re-activates that composite, `Activate` re-validates leaves and **400s** — closing the loop. |

**Signals:** APM resource `put_/cohort-service/admin/api/v1/cohorts/:cohort_id/archive`; `pgx.query` spans for the LIKE scan and the status update. **No dedicated metric.** The downstream effect shows up as a step change in `cohort.read.count` vs `cohort.read.empty_result`.

#### Why it's built this way

> 💡 **Why a LIKE on JSONB text rather than a JSONB containment query:** the rule tree is arbitrarily nested, so `@>` containment cannot express "a `has` leaf anywhere in the tree equal to X" without a recursive CTE or `jsonb_path_query`. A quoted substring match is exact enough for names constrained to `[A-Z0-9_]` and needs no index gymnastics. It is a full scan of `composite_cohort_definitions`, which is a table of tens of rows.

> 💡 **Why the guard is wired through `atomic.Value` interfaces rather than a direct import:** `composite` already imports `cohort` (for `cohort.CohortDefinition`, `cohort.ErrCohortNotFound`). A direct back-reference would be an import cycle. Instead `cohort` declares two tiny interfaces (`internal/cohort/interfaces.go:29-39`), `composite.Service` happens to satisfy them, and `cmd/main.go:209-210` wires them at runtime. A `nil` value means "no guard", which keeps `cohort` unit-testable in isolation.

> 🔥 **Incident risk:** the cache eviction on archive happens on **one instance**. The other three keep serving that cohort for up to 60 seconds. During that window, two callers asking the same question get different answers. Worse, the reverse is true for `/activate`. There is no cross-instance invalidation.

> 🔥 **Incident risk:** archiving is a **one-call, no-confirmation, instantly-global-within-60s** operation that can silently strip a benefit from every member of a cohort. There is no dry-run, no member count in the response, and no metric that fires on archive. **Suggested addition:** emit `cohort.definition.archived{cohort}` and include the active member count in the 200 response.

### 10.8 Definition cache refresh (both binaries)

Covered in full in §7.6 (mechanics) and §9.4 (schedule and measurements). Summary of the flow:

1. The `startCacheRefresh` ticker fires every 60 s (`internal/cohort/service.go:309-320`).
2. `refreshCache` opens a 10 s context and calls `repo.FindAllActive` on the **reader** pool.
3. On error: increment `cacheFailureCount`, log (ERROR from the 3rd consecutive), emit `cohort.definition.cache.refresh.failure`, **return without touching the cache**.
4. On success: reset the counter, `cache.ReplaceAll(defs)` under a write lock (rebuilding `byName`, `byUUID`, `byID`, `enabledRuleBased` in one pass), fire `OnCacheRefresh`, emit `cohort.definition.cache.size`.

**Failure path is the important one.** There is no expiry, so a permanently failing refresh serves a permanently stale catalogue and the only signal is the metric.

### 10.9 Stale-leaf linter

Covered in §9.4. Flow: `OnCacheRefresh` → build active-name set → CAS guard → goroutine with a 10 s timeout → `FindAllEnabled()` → per definition, `collectLeafNames` → any leaf not in the active set emits `cohort.composite.lint.stale_leaf{composite,leaf,category}` and a WARN log → `cohort.composite.lint.run{outcome}`.

Production: 39,457 runs, all successful, **zero** stale leaves, **zero** skips.


### 10.10 The rule engine — Kafka event to membership write

*8,018,447 messages consumed / 30 d → 2,190,623 evaluations → 3,700,421 rule evaluations → 3,699,460 events published. p95 per evaluation: 77.5 ms.*

This is the most complex flow in the service. Read it twice.

#### What's happening (plain English)

A user in the UK completes their first transfer. Beacon, the service that keeps a running summary of each user's activity, notices that the user's `orders` data changed and shouts about it on a shared Kafka topic.

The evaluator hears the shout. It doesn't act immediately — it waits five seconds, because a single user action often produces several of these messages in a burst, and re-checking the same user five times in a row would be wasteful. When the five seconds are up, it does the following:

1. **"What actually changed?"** The message only says which *table* changed (`orders`). A static config maps table names to attribute names — `orders` maps to `total_orders`, `total_spent`, `failed_order_count` and three others, and (via a `trigger_tables` indirection) also to the Pinot-derived `has_first_transfer`.
2. **"Does anybody care?"** It looks at every enabled rule-based cohort and keeps only those whose declared `depends_on` list overlaps with the changed attributes. If none do — which happens for 3.3 % of processed events — it stops here.
3. **"Go get the numbers."** For the surviving cohorts it works out which attribute sources are needed, and fetches them from Beacon in parallel — first checking a 15-second local cache.
4. **"What else is this user already in?"** It queries the database for the user's current active cohort names, because a rule is allowed to say things like `'CONVERTED_NRI' in cohorts`.
5. **"Run the rules."** For each cohort it builds an evaluation context — the fetched attributes, the cohort's own constant parameters, and the `cohorts` array — and runs the compiled rule. The answer is a plain true/false.
6. **"Write it down."** All the answers for that user go into a single multi-row database write, which is carefully constructed so it can never overwrite anything a human set.
7. **"Tell everyone."** One `cohort.membership_changed` event per result.

The critical safety property is in step 6, and the second-most-critical is in step 3: **if a source genuinely fails (timeout, 5xx), the cohorts depending on it are skipped for this cycle rather than evaluated with missing data.** Otherwise a Beacon outage would deactivate everybody.

#### How it works in code

```mermaid
sequenceDiagram
    autonumber
    participant K as Kafka notifications-mission-events
    participant CH as consumerGroupHandler
    participant DB as DedupBuffer (5s/user)
    participant CHAN as dedupCh (cap 50000)
    participant EL as EvaluationLoop (sem 50)
    participant CACHE as cohort DefinitionCache
    participant AC as AttributeCache (15s TTL/LRU 100k)
    participant BE as beacon-service
    participant PGR as Postgres reader
    participant ZEN as ZenEvaluator
    participant MU as MembershipUpdater
    participant PGW as Postgres writer
    participant KP as Kafka cohort-membership-events

    K->>CH: ConsumerMessage
    CH->>CH: json.Unmarshal → AttributeChangeEvent
    opt event_name == ""
        CH->>CH: try TransformedEvent, synthesise user_aggregate_updated
    end
    CH->>CH: allow-list check on event_name
    CH->>CH: parse payload {user_id, table_name}
    CH->>DB: Add(user_id, table_name)
    CH->>K: MarkMessage (COMMIT OFFSET NOW)

    alt user already buffered
        DB->>DB: tables[table] = {}, timer.Reset(5s)
    else buffer full (>= 50000)
        DB->>CHAN: emit immediately, NO dedup (+ WARN log)
    else new
        DB->>DB: time.AfterFunc(5s, fire)
    end
    DB->>CHAN: DedupResult{UserID, Tables[]} after 5s quiet

    CHAN->>EL: range dedupCh
    EL->>EL: acquire semaphore (max 50 concurrent)
    EL->>EL: span cohort.evaluator.evaluate_user

    EL->>EL: 1. resolveAttributes(tables) via attribute_mapping
    alt no attributes
        EL->>EL: outcome = skipped_no_attrs, return
    end
    EL->>CACHE: 2. GetCachedEnabledRuleBased()
    EL->>EL: keep cohorts whose depends_on ∩ changedAttrs
    alt none
        EL->>EL: outcome = skipped_no_cohorts, return
    end
    EL->>EL: 3. collectSourceFields → map[source][]attr
    EL->>AC: 4a. Get(userID, source) per source
    EL->>BE: 4b. FetchMultiSource(misses) in parallel
    BE-->>EL: {Attributes, Found, Err} per source
    EL->>AC: Set(userID, source, attrs, found) for non-error results
    EL->>PGR: 5. SELECT cd.name FROM cohort_participations cp JOIN cohort_definitions cd ...
    loop 6. each matched cohort
        EL->>ZEN: HasDecision(uuid)?
        opt no compiled decision
            EL->>EL: continue (SILENT)
        end
        opt a required source had Err != nil
            EL->>EL: outcome = eval_error, rule_evaluated{skipped_failed_source}, continue
        end
        EL->>EL: buildEvalContext(attrs, activeCohorts, def)
        EL->>ZEN: Evaluate(def, ctx)
        ZEN-->>EL: bool / error
        EL->>EL: rule_evaluated{cohort, matched|unmatched|error}
    end
    EL->>MU: 7. BatchUpdate(userID, results)
    MU->>PGW: multi-row INSERT ... ON CONFLICT with MANUAL/BULK_UPLOAD guard
    PGW-->>MU: RowsAffected
    opt rowsAffected > 0
        MU->>KP: PublishMembershipChanges(events)
        MU->>MU: evaluator.publish_events{outcome}
    end
    EL->>EL: evaluator.user_duration, evaluator.user_processed{outcome}
```

**Step 1 — tables → attributes** (`internal/evaluator/evaluation_loop.go:194-216`)

The mapping is pure config (`configs/evaluator.json:103-142`). Nine entries today:

| Mapping key | Source | Trigger tables | Attributes |
|---|---|---|---|
| `orders` | `beacon` | (itself) | `total_orders`, `total_completed_orders`, `total_spent`, `total_payments`, `total_transaction_volume`, `failed_order_count` |
| `refunds` | `beacon` | (itself) | `total_refunds`, `total_refund_amount` |
| `users` | `beacon` | (itself) | `country`, `sign_up_method` |
| `kyc` | `beacon` | (itself) | `kyc_status` |
| `orders_pinot` | `beacon_pinot` | **`orders`** | `has_first_transfer` |
| `nri_onboarding_events` | `beacon` | (itself) | `nri_onboarding_submitted_events` |
| `ogold_onboarding_events` | `beacon` | (itself) | `gold_onboarding_submitted_events` |
| `gold_purchase_events` | `beacon` | (itself) | `total_gold_buys` |
| `nri_shivalik_events` | `beacon` | (itself) | `nri_shivalik_events` |

`trigger_tables` is the indirection that lets one physical table fire two different sources: an `orders` event fires both the `orders` entry (REST) **and** the `orders_pinot` entry (Pinot SQL).

**Step 2 — which cohorts care** (`:219-232`): iterate `GetCachedEnabledRuleBased()` (shared pointers, no deep copy — hot path) and keep any whose `DependsOn` intersects the changed set.

**Step 3 — group attributes by source** (`:235-264`): an O(cohorts × depends_on × mappings × attributes) nested loop. Fine at 86 cohorts and 9 mappings; would need an index if either grew by an order of magnitude.

**Step 4 — fetch** (`:268-306` + `internal/evaluator/attribute_client.go`):

* Cache first, per `(userID, source)`, 15 s TTL, LRU-capped at 100,000.
* Misses fetched **in parallel, one goroutine per source** (`FetchMultiSource`, `attribute_client.go:118-140`).
* Per source: circuit breaker check → up to `1 + retry_count` attempts with context-aware backoff → `dispatch` to either `doFetchQueryParams` (REST) or `doFetchPinotQuery` (SQL).
* Responses capped at 1 MiB (`io.LimitReader`).
* URLs are **never logged**; `url.Error` is unwrapped so query params (which contain the user id) stay out of logs (`attribute_client.go:168-172`).
* Pinot mode validates the user id as a UUID **before** substituting it into the SQL template — and wraps a failure in `permanentError` so it is neither retried nor counted against the breaker (`attribute_client.go:192-195`, `:103-107`). This is the injection guard.

**Step 5 — current memberships** (`:310-331`): a raw query, not a repository call:

```sql
SELECT cd.name FROM cohort_participations cp
JOIN cohort_definitions cd ON cp.cohort_id = cd.id
WHERE cp.user_id = $1 AND cp.is_active = true
```

**Step 6 — evaluate** (`:143-181`). Three guards before evaluation:

```go
if !l.zenEval.HasDecision(def.UUID) { continue }              // no compiled rule — SILENT skip
if l.cohortDependsOnFailedSource(def, fetchResults) {         // D4
    outcome = "eval_error"
    l.metrics.EvaluatorRuleEvaluated(def.Name, "skipped_failed_source")
    continue
}
```

`buildEvalContext` (`:354-389`) builds the map in three layers:

```go
for _, attr := range def.DependsOn { ctx[attr] = 0 }   // seed EVERY declared attribute with 0
for k, v := range userAttrs        { ctx[k] = v }      // real values overwrite
ctx["cohorts"] = activeCohorts                          // never nil
// then merge def.Params
```

> ⚠️ **Gotcha:** the seed value is **integer `0`**, not `nil` — because ZEN throws `NodeError` on nil in arithmetic. The comment at `:359-365` walks through it: `failed_order_count > 0` with the seed → false (correct); `kyc_status == 'VERIFIED'` with the seed → false (correct). But `kyc_status != 'REJECTED'` with the seed → **true**, which is almost certainly not what the rule author meant. Negative conditions on string attributes are dangerous when the attribute might be absent.

**Step 7 — the write** (`internal/evaluator/membership_updater.go:120-167`). This SQL is the single most important thing in the service:

```sql
INSERT INTO cohort_participations
  (user_id, cohort_id, is_active, source, activated_at, created_at, updated_at)
VALUES ($1, $2, $3, 'RULE_ENGINE', CASE WHEN $3 THEN NOW() ELSE NULL END, NOW(), NOW()),
       ($1, $4, $5, 'RULE_ENGINE', CASE WHEN $5 THEN NOW() ELSE NULL END, NOW(), NOW())
       -- … one tuple per evaluated cohort
ON CONFLICT (user_id, cohort_id) DO UPDATE SET
    is_active = CASE
        WHEN cohort_participations.source IN ('MANUAL','BULK_UPLOAD') THEN cohort_participations.is_active
        ELSE EXCLUDED.is_active END,
    source = CASE
        WHEN cohort_participations.source IN ('MANUAL','BULK_UPLOAD') THEN cohort_participations.source
        ELSE 'RULE_ENGINE' END,
    activated_at = CASE
        WHEN cohort_participations.source IN ('MANUAL','BULK_UPLOAD') THEN cohort_participations.activated_at
        WHEN EXCLUDED.is_active AND NOT cohort_participations.is_active THEN NOW()
        WHEN EXCLUDED.is_active AND     cohort_participations.is_active THEN cohort_participations.activated_at
        ELSE cohort_participations.activated_at END,
    deactivated_at = CASE
        WHEN cohort_participations.source IN ('MANUAL','BULK_UPLOAD') THEN cohort_participations.deactivated_at
        WHEN NOT EXCLUDED.is_active AND cohort_participations.is_active THEN NOW()
        WHEN EXCLUDED.is_active THEN NULL
        ELSE cohort_participations.deactivated_at END,
    updated_at = CASE
        WHEN cohort_participations.source IN ('MANUAL','BULK_UPLOAD') THEN cohort_participations.updated_at
        WHEN EXCLUDED.is_active <> cohort_participations.is_active THEN NOW()
        ELSE cohort_participations.updated_at END
```

Every one of the five `SET` clauses opens with the same `MANUAL`/`BULK_UPLOAD` guard. Note the last one: `updated_at` only moves when `is_active` actually **flips**, so a no-op re-evaluation leaves the row byte-identical.

**Data touched**

| Step | Table | R/W |
|---|---|---|
| 2 | `cohort_definitions` | R (cache, shared pointers) |
| 5 | `cohort_participations` ⋈ `cohort_definitions` | R (reader pool) |
| 7 | `cohort_participations` | W (writer pool, multi-row upsert, 10 s timeout) |

**Transaction boundaries:** step 7 is one atomic statement per user. The Kafka publish is outside it and best-effort. Steps 4–6 have no transaction — the attribute snapshot and the `cohorts` array are read at slightly different instants, and `docs/cohort-evaluator-trd.md` calls this "frozen per cycle" deliberately (`internal/evaluator/evaluation_loop.go:353`): cross-cohort checks reflect state **before** the current evaluation.

**Alternate paths**

| Path | Behaviour | Metric |
|---|---|---|
| Unparseable Kafka message | WARN, message acked | none |
| `event_name` not in the allow-list | Acked silently | none |
| Payload missing `user_id` or `table_name` | Acked silently | none |
| Tables map to no attributes | Stop | `user_processed{outcome:skipped_no_attrs}` — 266,747 / 30 d (12.2 %) |
| No enabled cohort depends on those attributes | Stop | `user_processed{outcome:skipped_no_cohorts}` — 71,535 / 30 d (3.3 %) |
| Attribute source returns a 5xx / times out | Cohorts depending on it skipped **this cycle**; memberships unchanged | `rule_evaluated{outcome:skipped_failed_source}` — 829 / 30 d; `user_processed{outcome:eval_error}` |
| Source responds `found: false` (user unknown to Beacon) | **Still evaluated**, with seeded zeros → rules go false → stale `RULE_ENGINE` memberships deactivate | normal outcomes |
| Circuit breaker open for a source | Immediate error, same as a failure | as above |
| Cohort has no compiled ZEN decision | **Silently skipped, no metric on this path.** The compile failure itself is counted at load time. | `rule_compile_failure{cohort,reason}` at load |
| ZEN evaluation error | Logged, cohort skipped, others continue | `rule_evaluated{outcome:error}` — 25 / 30 d; `user_processed{outcome:eval_error}` |
| Batch upsert fails | Logged; nothing published | `user_processed{outcome:db_error}` — **0 / 30 d** |
| Publish fails | Logged; DB unaffected | `publish_events{outcome:failure}` — **0 / 30 d** |
| Dedup buffer full (50,000 users) | Event emitted immediately with no dedup + WARN | ⚠️ no metric |
| Consumer-group rebalance | Buffered entries for reassigned partitions are lost; INFO log at `consumer.go:161` | none |

**Idempotency:** completely idempotent. The rule is a pure function of current attributes; the write is an upsert; `updated_at` doesn't even move on a no-op. Replaying the same event twice changes nothing.

**Measured behaviour, 30 days, production**

| Stage | Count | % of previous |
|---|---|---|
| Kafka messages consumed | 8,018,447 | — |
| Reached `evaluate_user` | 2,190,623 | 27.3 % |
| `skipped_no_attrs` | 266,747 | 12.2 % of evaluations |
| `skipped_no_cohorts` | 71,535 | 3.3 % |
| `eval_error` | 754 | 0.034 % |
| `db_error` | 0 | 0 % |
| `success` | 1,850,120 | 84.5 % |
| Individual rule evaluations | 3,700,421 | ~2.0 per successful user |
| …`matched` | 1,851,248 | **50.03 %** |
| …`unmatched` | 1,848,319 | 49.95 % |
| …`skipped_failed_source` | 829 | 0.022 % |
| …`error` | 25 | 0.0007 % |
| Membership-change events published | 3,699,460 | 100 % success |

Queries: `sum:cohort.evaluator.user_processed{env:prod} by {outcome}.as_count()`, `sum:cohort.evaluator.rule_evaluated{env:prod} by {outcome}.as_count()`, `sum:cohort.evaluator.publish_events{env:prod} by {outcome}.as_count()`, `sum:trace.kafka.consume.hits{service:cohort-evaluator-service,env:prod}.as_count()`, `sum:trace.cohort.evaluator.evaluate_user.hits{env:prod}.as_count()`.

| Latency | p50 | p95 | p99 | max |
|---|---|---|---|---|
| `evaluate_user` span | 34.6 ms | 77.5 ms | 163.8 ms | — |
| `cohort.evaluator.user_duration` (statsd) | 30.7 ms | 50.7 ms | — | 13,935 ms |
| Beacon `GET beacon` | 25.4 ms | 68.8 ms | 155.1 ms | — |
| Beacon `POST beacon_pinot` | 17.4 ms | 46.2 ms | 124.3 ms | — |
| Evaluator `pgx.query` | — | — | 16.2 ms | — |

**How to read this:** the two Beacon calls run in parallel and together account for essentially all of the p50 (25.4 ms of a 34.6 ms span). The evaluator is **network-bound on Beacon**, not CPU-bound on ZEN. The 13.9-second maximum is a single tail event — almost certainly a retry after a Beacon timeout (5 s timeout × 2 attempts + backoff, plus a slow DB write).

Beacon volume over 30 days: `GET beacon` **1,847,955** calls, `POST beacon_pinot` **1,836,859** calls, **1** error on the Pinot resource. Roughly one of each per successful evaluation — the 15-second attribute cache is buying very little, because the traffic pattern is "many different users once each" rather than "one user many times".

**Concrete end-to-end example**

A UK user completes their first transfer.

1. Beacon publishes `{"table_name":"orders","user_id":"11a05e2b-…","status":"COMPLETED","sequence":4471203}`.
2. Consumer sees an empty `event_name`, detects `TransformedEvent`, synthesises `event_name: user_aggregate_updated`, payload `{user_id, table_name: "orders", status: "COMPLETED"}`. Offset committed.
3. `DedupBuffer.Add("11a05e2b-…", "orders")`. Two more `orders` events arrive within 3 s → the timer resets twice.
4. 5 s of quiet → `DedupResult{UserID:"11a05e2b-…", Tables:["orders"]}` onto `dedupCh`.
5. `resolveAttributes(["orders"])` → `{total_orders, total_completed_orders, total_spent, total_payments, total_transaction_volume, failed_order_count, has_first_transfer}` (the last via `orders_pinot`'s `trigger_tables`).
6. `findMatchingCohorts` → `HAS_FIRST_TRANSFER` (`depends_on: [has_first_transfer]`) and any spend/order-count cohorts.
7. `collectSourceFields` → `{beacon: [total_orders, …], beacon_pinot: [has_first_transfer]}`.
8. Both fetched in parallel. Pinot runs `SELECT 1 FROM orders WHERE owner_id = '11a05e2b-…' AND (status = 'COMPLETED' OR sub_state = 'CNR_RESERVED_WAIT') LIMIT 1`, reduced by `exists` → `true`.
9. `fetchActiveCohortNames` → `["PRIORITY_SUPPORT","NRE_ELIGIBLE"]`.
10. Context for `HAS_FIRST_TRANSFER`: `{has_first_transfer: true, cohorts: ["PRIORITY_SUPPORT","NRE_ELIGIBLE"]}`. ZEN → `true`. `rule_evaluated{cohort:has_first_transfer, outcome:matched}`.
11. `BatchUpdate` writes one tuple. The existing row (if any) had `source = 'RULE_ENGINE'`, so it is updated; `is_active` flips false→true, so `activated_at = NOW()`, `deactivated_at = NULL`, `updated_at = NOW()`.
12. `RowsAffected = 1` → publish `{"user_id":"11a05e2b-…","cohort_id":"9b2c0f18-…","cohort_name":"HAS_FIRST_TRANSFER","is_active":true,"source":"RULE_ENGINE"}`.
13. Log: `publishing 1 membership change events: user=11a05e2b-… cohorts=[HAS_FIRST_TRANSFER=true]` then `published 1 membership change events: …`.
14. `evaluator.user_duration` ≈ 35 ms; `user_processed{outcome:success}`.
15. Within milliseconds, the composite `NOT_HAS_FIRST_TRANSFER` stops matching this user on every subsequent read — no write required, because composites are derived (§10.5).

#### Why it's built this way

> 💡 **Why `depends_on` gates evaluation rather than the rule text:** parsing a ZEN expression to discover its free variables would couple the evaluator to ZEN's grammar and break on decision tables entirely. Making it explicit is a small tax on the rule author and removes a whole category of parser bugs. `docs/cohort-evaluator-trd.md:518`.

> 💡 **Why `found:false` is not an error:** if Beacon authoritatively says "I have no record of this user", the correct rule result is false, and the correct action is to deactivate stale `RULE_ENGINE` memberships. If Beacon says "I'm broken", the correct action is to do nothing. Conflating them would mean a Beacon outage silently emptying every rule-based cohort. `internal/evaluator/evaluation_loop.go:128-130`.

> ⚠️ **Gotcha:** a cohort with **no compiled ZEN decision is skipped silently** at `evaluation_loop.go:147-149` with no per-evaluation metric. The signal is `cohort.evaluator.rule_compile_failure`, emitted once per cohort per **cache refresh** (i.e. every 60 s while broken). Monitor 114532900 pages on ≥ 1 in 15 minutes. That metric has **no data in the last 30 days** — no rule has failed to compile.

> ⚠️ **Gotcha:** the 50 % match rate is not a coincidence and not a bug. `HAS_FIRST_TRANSFER` accounts for 1,838,976 of the 1,851,248 matches (99.3 %), and it is evaluated on essentially every `orders` event — matching for users who have transferred, not matching for those who haven't. It is a single-cohort statistic wearing a fleet-wide costume.

> 🔥 **Incident risk:** the dedup buffer is unbounded in *time*: `timer.Reset(5s)` on every new event means a user receiving a steady stream of events every 4 seconds **never gets evaluated**. There is no maximum-wait cap. A hot user (a test account in a load-test loop, or a bug in an upstream producer) can be starved indefinitely, invisibly.

### 10.11 External-event assignment (SQS) — currently disabled

> 🔄 **Updated 2026-12-21:** this flow is no longer one signup split. See the callout at the top of [§9.3](#93-sqs-external-events-disabled-in-production) for the processor registry, the 8 splits, salted bucketing and per-group failure handling. The rest of this section describes the first edition's `SignupSplitProcessor`. Line references to `signup_split.go` no longer resolve.

*Zero production traffic. Code is complete and unit-tested.*

#### What's happening (plain English)

A parallel, much simpler way for a user to be assigned a cohort. `users-service` publishes "user signed up, country GB" to a queue. The evaluator reads it, hashes the user id into one of 100 buckets, looks up which of four A/B arms owns that bucket, and writes that one membership. No Beacon call, no rule, no attributes.

The four arms split GB and AE signups 45 % / 5 % / 45 % / 5 % between two send-flow variants and their "plus" / "no plus" sub-variants.

#### How it works in code

```mermaid
flowchart TD
    A["SQS message"] --> B["eventbus.Consumer routes by event_name"]
    B --> C["CohortExternalEventHandler.Handle"]
    C --> D{"processor registered<br/>for event_name?"}
    D -->|no| DE["metric no_processor<br/>RETURN ERROR → redeliver → DLQ"]
    D -->|yes| E["SignupSplitProcessor.Process"]
    E --> F{"payload decodes?<br/>user_id present?"}
    F -->|no| FE["metric process_error → DLQ"]
    F -->|yes| G{"country in {GB, AE}<br/>(upper+trim)?"}
    G -->|no| GE["return (nil, nil)<br/>metric skipped → ACK"]
    G -->|yes| H["bucket = crc32.ChecksumIEEE(user_id) % 100"]
    H --> I["armForBucket(bucket)"]
    I -->|"no arm"| IE["metric process_error → DLQ<br/>'range table is not tiling'"]
    I -->|arm| J["CohortAssignment{user, [{arm, true}]}"]
    J --> K["assignment.validate()<br/>non-empty user, targets, no dup cohort"]
    K -->|fail| KE["metric invalid_assignment → DLQ"]
    K -->|ok| L["resolve each cohort name → internal id<br/>via cohortService.GetByName"]
    L -->|any fails| LE["metric cohort_lookup_error → DLQ"]
    L --> M["MembershipUpdater.BatchUpdate (same SQL as §10.10)"]
    M -->|error| ME["metric db_error → DLQ"]
    M --> N["metric assigned<br/>log 'cohort external event user.sign_up: user=… memberships=[…]'<br/>ACK"]
```

**The split table** (`internal/evaluator/signup_split.go:41-46`):

| Bucket range | Cohort | Share |
|---|---|---|
| `[0, 45)` | `SEND_FLOW_V1_SEND_PLUS` | 45 % |
| `[45, 50)` | `SEND_FLOW_V1_NO_SEND_PLUS` | 5 % |
| `[50, 95)` | `SEND_FLOW_V2_ASPORA_PLUS` | 45 % |
| `[95, 100)` | `SEND_FLOW_V2_NO_ASPORA_PLUS` | 5 % |

```go
// internal/evaluator/signup_split.go:54
func userBucket(userID string) int {
	return int(crc32.ChecksumIEEE([]byte(userID)) % signupSplitBuckets)
}
```

**Only the winning arm is written** — the other three are left absent, not present-and-inactive (`internal/evaluator/signup_processor.go:62-67`). The reasoning in the comment: the read path filters `is_active`, so inactive rows are invisible anyway, and `user.sign_up` fires once per user, so there is no later event whose job would be to turn an old arm off.

**Data touched:** `cohort_definitions` (R, by name), `cohort_participations` (W, via the same guarded upsert as §10.10 — so the arm is written with `source = 'RULE_ENGINE'`).

**Idempotency:** total. Deterministic bucket, upsert write.

#### Why it's built this way

> 💡 **Why CRC32 and unsalted:** determinism with **no stored state**. There is no "first write wins" table, no backfill, no assignment ledger — the arm is recomputable from the user id at any time. The comment (`signup_split.go:50-53`) is explicit about the two consequences: changing the hash or the ratios **reshuffles every already-enrolled user**, and any future split keyed the same way partitions the identical users identically.

> 🔥 **Incident risk:** the four cohort names are **Go constants** that must exactly match `name` rows in `cohort_definitions`, and *nothing enforces that link* (`internal/evaluator/signup_split.go:8-10`). Renaming a cohort in the admin API without changing the constant makes every GB/AE signup fail `cohort_lookup_error` and land in the DLQ. Before enabling this consumer, verify all four cohorts exist:
> ```sql
> SELECT name, status FROM cohort_definitions
> WHERE name IN ('SEND_FLOW_V1_SEND_PLUS','SEND_FLOW_V1_NO_SEND_PLUS',
>                'SEND_FLOW_V2_ASPORA_PLUS','SEND_FLOW_V2_NO_ASPORA_PLUS');
> ```

> ⚠️ **Gotcha:** `targetCountries` uses the **Country enum name** as `users-service` serialises it — `"GB"`, not `"UK"` (`internal/evaluator/signup_split.go:22-29`). A gate written as `"UK"` would silently match nobody, produce `(nil, nil)`, ack every message, and emit only `outcome:skipped`. The comment calls this out because it is the one failure mode here that is invisible in the metrics.

> 💡 **Why `validate()` rejects a duplicate cohort in one assignment:** two rows for the same cohort in one multi-row upsert makes Postgres fail the whole statement with *"ON CONFLICT DO UPDATE command cannot affect row a second time"*. Catching it in Go means the error message names the offending cohort (`cohort_external_event_handler.go:60-65`).


### 10.12 Stale bulk-operation recovery (on boot)

*Ran 5 times in the last 30 days (`sum:cohort.bulk.stale_recovered{env:prod}.as_count()` = 5).*

#### What's happening (plain English)

If the API process dies while a big background upload is running, the tracking row is left saying "in progress" forever. Nobody ever finishes it, and anyone polling it waits for a status that will never arrive. So on every boot, before serving traffic, the service sweeps up: any operation still marked pending or in-progress that started more than 30 minutes ago is declared failed.

#### How it works in code

`cmd/main.go:239-247`, before the router is built:

```go
staleCtx, staleCancel := context.WithTimeout(ctx, 10*time.Second)
defer staleCancel()
if marked, err := bulkOpRepo.MarkStaleOperationsFailed(staleCtx, 30*time.Minute); err != nil {
	logger.Error(ctx, "Failed to recover stale bulk operations", err)
} else if marked > 0 {
	logger.Infof(ctx, "Marked %d stale bulk operations as FAILED", marked)
	metricsClient.BulkStaleRecovered(int(marked))
}
```

```sql
-- internal/participation/bulk_operation_repo.go:90
UPDATE bulk_operations
SET status = 'FAILED',
    error_details = '[{"user_id":"","error":"abandoned: operation was stale on service startup"}]',
    completed_at = NOW()
WHERE status IN ('PENDING','IN_PROGRESS')
  AND started_at < NOW() - make_interval(secs => $1)
```

**Data touched:** `bulk_operations` (W). **Transaction:** one atomic statement.

**Alternate paths:** a sweep failure is logged and startup continues — it is never fatal. If it errors, stale rows simply persist to the next boot.

#### Why it's built this way

> 💡 **Why on boot rather than on a timer:** the only way an operation becomes abandoned is for the process running it to die, and the only guaranteed moment afterwards is that process's replacement starting up. A periodic sweeper would need to distinguish "abandoned" from "running on another instance", which the schema cannot express — there is no owner column and no heartbeat. Sweeping at boot sidesteps that question entirely, at the cost of the cross-instance race described below.

> 💡 **Why mark FAILED rather than delete or retry:** the participations the dead run already wrote are still in the database. Deleting the tracking row would hide that a partial write happened; retrying automatically could double-apply a `remove` list that a human had since changed their mind about. `FAILED` with an explicit `error_details` message is the honest state, and re-running is a one-line, idempotent manual action.

> ⚠️ **Gotcha:** the sweep runs **before** the router is built (`cmd/main.go:239-247`), so it is on the startup critical path. It has a 10-second timeout and is never fatal, but a slow `UPDATE` here delays the instance becoming healthy by up to 10 seconds.

> 🔥 **Incident risk:** the 30-minute threshold and the async-run timeout are **both 30 minutes** (`internal/participation/service.go:452`, `:525`). An operation that legitimately takes 29 minutes and is still running when *another instance* restarts will be marked `FAILED` by that instance's sweep while it is still writing rows. The final `UPDATE` from the still-running goroutine will then flip it back to `COMPLETED`. Whichever write lands last wins. This is racy and, with four instances restarting during a rolling deploy, not theoretical. **Suggested fix:** make the staleness threshold strictly greater than the async timeout (e.g. 45 min), or add a heartbeat column.

### 10.13 Delete a participation

*Endpoint 16. 404 calls / 30 d. p95 7.2 ms. Only caller observed: `rewards-worker-service` (12 / 7 d).*

Flow: `Controller.DeleteParticipation` (`internal/participation/controller.go:167`) → `Service.DeleteParticipation` (`internal/participation/service.go:346-355`) → resolve UUID via the cohort service → `repo.Delete`:

```sql
DELETE FROM cohort_participations WHERE user_id = $1 AND cohort_id = $2
```

`RowsAffected() == 0` → `ErrParticipationNotFound` → **404**.

**This is a hard delete.** Unlike `is_active = false`, it destroys the audit trail: `created_at`, `activated_at` and `deactivated_at` are gone. It is also the **only** way to return a user to automation after a manual override (§19.1) — deleting the `MANUAL` row lets the evaluator write a fresh `RULE_ENGINE` row on the next relevant event.

**Alternate paths:** unknown cohort UUID → `404 ErrCohortNotFound` (note: **not** the 400 that the upsert path gives for the same input — the two write endpoints disagree on the status code for an unknown cohort). Resolution error other than not-found → wrapped and 500'd. No membership-change event is published on delete — ⚠️ **downstream consumers are never told about a hard delete.**

### 10.14 Admin definition CRUD

*Endpoints 8–11 and 17.*

| Operation | Notable behaviour |
|---|---|
| `POST /cohorts` | Name regex → `ErrInvalidCohortName`; metadata limits; `validateRuleFields` on the *effective* state; `INSERT` with `status='ACTIVE'` hardcoded and `created_by` duplicated into `updated_by`; `23505` → `409 ErrCohortAlreadyExists`; **write-through to this instance's cache** (`internal/cohort/service.go:73`). |
| `GET /cohorts` | `status` must be exactly `ACTIVE` or `ARCHIVED` (400 otherwise); `page ≥ 1`; `page_size` 1–100; single query with `COUNT(*) OVER()`; `ORDER BY created_at DESC`. |
| `GET /cohorts/:cohort_id` | Cache-first. **p50 0.08 ms** — a cache hit does no I/O at all. Falls back to `FindByUUID`, which has **no status filter**, so archived cohorts are still fetchable by UUID. |
| `PUT /cohorts/:cohort_id` | Partial update built by string concatenation of `SET` clauses with positional placeholders (`internal/cohort/repo.go:221-290`). The merged (existing + requested) state is re-validated before the write (`service.go:146-174`). `name` and `status` are untouchable here. |
| `GET /cohorts/:cohort_id/participations` | **The slowest endpoint: p50 60.2 ms, p95 159.2 ms, p99 164.0 ms.** |

**`validateRuleFields`** (`internal/cohort/service.go:352-426`) is the gate that protects the evaluator, and it runs on both create and update with the *merged* state:

1. `rule_type` must be `expression` or `decision_table` if set.
2. Expression and decision table are mutually exclusive.
3. `rule_type` must match whichever rule field is populated.
4. A rule field without a `rule_type` is rejected.
5. If `enabled`, all of `rule_type`, a rule, and a non-empty `depends_on` are required.
6. `params` values must be JSON primitives or arrays of primitives (no nested objects).
7. `params` may not contain the reserved key `cohorts`.
8. `params` keys may not collide with `depends_on` names.

> ⚠️ **Gotcha:** validation checks **shape**, never **semantics**. It does not compile the ZEN expression, does not check that `depends_on` names real attributes, and does not check that the rule actually reads what `depends_on` declares. A syntactically fine but uncompilable rule is accepted by the API and only fails later, in the evaluator, as `rule_compile_failure` — with the cohort silently skipped for every user in the meantime.

> ⚠️ **Gotcha:** `UpdateCohortRequest.RuleType` and `.RuleExpression` are `**string` (`internal/cohort/model.go:80-81`). Outer `nil` = "field omitted, keep current"; non-nil pointer to `nil` = "set this column to SQL NULL". JSON `null` for these fields deserialises to a non-nil outer pointer holding nil, i.e. *clear the column*. This is subtle and easy to get wrong from a client.

**`GET /cohorts/:cohort_id/participations` — why it's slow.** Query at `internal/participation/repo.go:214-216`:

```sql
SELECT <participationColumns>, COUNT(*) OVER() AS total_count
FROM cohort_participations
WHERE cohort_id = $1 [AND is_active = $2] [AND source = $3]
ORDER BY created_at DESC
LIMIT $n OFFSET $n+1
```

`COUNT(*) OVER()` forces Postgres to materialise **every matching row** to compute the count, and `ORDER BY created_at DESC` has no supporting index (there is no index on `(cohort_id, created_at)`). For a cohort with 200,000 members that is a full index scan plus a sort, on every page. 1,554 calls in 30 days keeps it survivable.

> 🔥 **Incident risk:** deep pagination on a large cohort will get worse linearly with `OFFSET`, and the endpoint is **not rate-limited** (the limiter is only on the public group). A script paging through a 1 M-member cohort at `page_size=1000` would issue 1,000 full scans against the read replica. **Suggested fix:** keyset pagination on `(created_at, user_id)` and drop `COUNT(*) OVER()` in favour of an optional `?with_count=true`.

> ⚠️ **Gotcha:** the controller accepts `page_size` up to **1000** (`internal/participation/controller.go:190`) but the service silently clamps anything above **500** down to the default **50** (`internal/participation/service.go:361-363`). Asking for 800 gives you 50, with no error and no indication. That is a bug, not a design.

> ⚠️ **Gotcha:** `is_active` defaults to **true** when the query param is absent (`controller.go:201-208`), and any value other than the literal string `"true"` is treated as `false` — so `?is_active=1` means *inactive*.

### 10.15 Admin composite / surface CRUD

*Endpoints 20–32. Zero HTTP traffic in the last 30 days.*

| Operation | Notable behaviour |
|---|---|
| Create category | Lowercase-slug regex; `23505` → 409 |
| Delete category | Count check **and** FK `ON DELETE RESTRICT`, both mapping to `409 ErrCategoryHasDefs` |
| Create composite | Name regex; **strict leaf validation** (below); `sub_category` slug check; category must exist; `enabled` is **not accepted on the wire** — always created active |
| Update composite | Content only (category, rule, sub_category). Leaf validation re-runs if the rule changes. `sub_category: ""` clears to NULL, omitted keeps. |
| Activate composite | Re-parses the stored rule and **re-validates every leaf**. Idempotent — activating an already-enabled definition still refreshes `updated_by`/`updated_at`. A corrupt stored rule → 500, not 400 (it is a data-integrity bug, not user error). |
| Deactivate composite | **Deliberately no validation.** Must always work, especially when the rule references an archived base (`internal/composite/service.go:269-271`). |
| Create surface | Lowercase-slug regex; `23505` → 409 |
| Delete surface | Count check + FK RESTRICT → `409 ErrSurfaceHasPriorities` |
| Create priority | Guardrail: surface exists, category exists, composite exists, **and the composite belongs to that category** → else `400 ErrCompositeNotInCategory`. `23505` on `(surface_id, composite_cohort_id)` → `409 ErrPriorityExists`. |
| Update / delete priority | **Scoped to the surface in the path** via `findPriorityScoped` (`internal/composite/surface_service.go:164-177`) — a priority reached through the wrong surface returns 404 rather than silently operating on another surface's row. |

**Strict leaf validation** (`internal/composite/service.go:347-369`) walks every `has` leaf and calls `registry.GetByName` (cache-first, DB fallback), classifying each into two buckets:

* **unknown** → `400 ErrUnknownBaseCohort: <names>` — a typo or a dangling reference.
* **archived** → `400 ErrArchivedBaseCohort: <names>` — the cohort exists but would evaluate false forever, silently flipping the composite's meaning.

Unknown takes precedence when both are present, "because typos are the more common and more confusing failure".

> 💡 **Why activate re-validates but deactivate doesn't:** together they close the loop `deactivate → archive the base → reactivate`. Without re-validation on activate, that sequence would silently revive a stale rule. Without the *absence* of validation on deactivate, an operator could not turn off a broken composite during an incident. `docs/active-inactive.md:32-44`.

### 10.16 Bulk operation status poll

*Endpoint 19. 27 calls / 30 d.*

`Controller.GetOperation` (`internal/participation/controller.go:284-326`) → `Service.GetOperation` → `bulkRepo.FindByUUID` (reads the **writer** pool). `nil` → `404 {"error":"operation not found"}`.

The response is assembled by hand as a `gin.H`, not from a struct, and is enriched with the cohort's UUID and name by reaching through the service into the cohort cache (`:320-323`). If the cohort isn't cached, `cohort_id` and `cohort_name` come back as **empty strings** rather than being omitted.

`error_details` is included only when non-empty; `error_details_truncated: true` is added when it hit the 1,000 cap.

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  https://<host>/cohort-service/admin/api/v1/operations/4de1c1e0-8a44-4c2f-9d55-6b0a4f7cd311
```
```json
{
  "operation_id": "4de1c1e0-8a44-4c2f-9d55-6b0a4f7cd311",
  "type": "BULK_UPLOAD",
  "cohort_id": "1f66b1d4-6a3f-4c60-9f4e-5c9db0a9e2f1",
  "cohort_name": "PRIORITY_SUPPORT",
  "status": "COMPLETED",
  "total_records": 48500,
  "processed_records": 48500,
  "success_count": 48500,
  "failure_count": 0,
  "initiated_by": "growth-ops@aspora.com",
  "started_at": "2026-08-31T08:14:00.221Z",
  "completed_at": "2026-08-31T08:14:23.809Z"
}
```

---

## 11. State machines & lifecycles

### 11.1 Cohort definition

```mermaid
stateDiagram-v2
    [*] --> ACTIVE : POST /admin/api/v1/cohorts<br/>(status hardcoded in the INSERT)
    ACTIVE --> ARCHIVED : PUT /:id/archive?updated_by=X<br/>cohort.Service.Archive
    ARCHIVED --> ACTIVE : PUT /:id/activate?updated_by=X<br/>cohort.Service.Activate
    ACTIVE --> ACTIVE : PUT /:id (content edit)<br/>PUT /:id/activate (idempotent)
    ARCHIVED --> ARCHIVED : PUT /:id/archive (idempotent)

    note right of ACTIVE
      In the definition cache on every instance.
      Memberships visible to reads.
      Can be a composite rule leaf.
      Rules evaluated when enabled = true.
    end note

    note right of ARCHIVED
      Row still exists, FK still intact.
      Dropped from the cache on the instance
      that served the archive, and from the
      others within 60s.
      ALL memberships become invisible.
      Still fetchable by UUID via the admin GET
      and via GET /users/:id/cohorts/:cohort_id.
    end note
```

* **Terminal states:** none. Both are reversible.
* **Who performs each transition:** `internal/cohort/service.go:193` (archive), `:234` (activate). Both go through `repo.UpdateStatus` → `UPDATE cohort_definitions SET status=$1, updated_by=$2, updated_at=$3`.
* **Stuck states:** none possible — there is no intermediate state.
* **Distribution today:** the cache holds **86** `ACTIVE` definitions (`avg:cohort.definition.cache.size{env:prod}`). The `ARCHIVED` count is ⚠️ **not instrumented**; `GET /admin/api/v1/cohorts?status=ARCHIVED` is the only way to see it.
* **Transition volume, 30 d:** 12 creations, 1 content update, **0 archives, 0 activations**.

### 11.2 Participation

```mermaid
stateDiagram-v2
    [*] --> ACTIVE_MANUAL : PUT /participations/:user_id {is_active:true}<br/>PUT /by-name/…
    [*] --> ACTIVE_BULK : POST /bulk-upload (add_users / action=add)
    [*] --> ACTIVE_RULE : evaluator BatchUpdate, rule true<br/>SQS signup split
    [*] --> INACTIVE_BULK : POST /bulk-upload (remove_users / action=remove)<br/>on a user with no prior row

    ACTIVE_MANUAL --> INACTIVE_MANUAL : PUT {is_active:false}
    INACTIVE_MANUAL --> ACTIVE_MANUAL : PUT {is_active:true}<br/>activated_at = NOW(), deactivated_at = NULL

    ACTIVE_BULK --> INACTIVE_BULK : bulk remove
    INACTIVE_BULK --> ACTIVE_BULK : bulk add

    ACTIVE_RULE --> INACTIVE_RULE : evaluator, rule now false
    INACTIVE_RULE --> ACTIVE_RULE : evaluator, rule now true

    ACTIVE_RULE --> ACTIVE_MANUAL : manual upsert overwrites (source flips)
    ACTIVE_RULE --> ACTIVE_BULK : bulk upload overwrites
    INACTIVE_RULE --> ACTIVE_MANUAL : manual upsert
    INACTIVE_RULE --> ACTIVE_BULK : bulk upload

    ACTIVE_MANUAL --> [*] : DELETE /participations/:user_id (hard)
    INACTIVE_MANUAL --> [*] : DELETE
    ACTIVE_BULK --> [*] : DELETE
    ACTIVE_RULE --> [*] : DELETE

    note right of ACTIVE_MANUAL
      ONE-WAY DOOR.
      The evaluator's upsert preserves
      is_active, source, activated_at,
      deactivated_at and updated_at for
      MANUAL and BULK_UPLOAD rows.
      Only DELETE returns the row
      to automation.
    end note
```

* **Terminal state:** deletion only. Deactivation is not terminal — the row survives and can be reactivated.
* **The one-way door:** `MANUAL` and `BULK_UPLOAD` are absorbing with respect to the evaluator. `RULE_ENGINE` → `MANUAL`/`BULK_UPLOAD` is possible; the reverse is not.
* **How a stuck entity gets unstuck:** `DELETE /admin/api/v1/cohorts/:cohort_id/participations/:user_id`, then wait for the next relevant attribute event (or nudge one).
* **Distribution:** ⚠️ **not instrumented.** There is no gauge of active vs inactive participations, nor a breakdown by source. What *is* measured is the **write** mix over 30 days: manual 1,300,236 (statsd), bulk 988,008 records, rule-engine 1,851,248 matched + 1,848,319 unmatched evaluations. **Suggested addition:** a periodic gauge `cohort.participations{source,is_active}` from a `GROUP BY` on the read replica, emitted once per cache-refresh tick from one designated instance.

### 11.3 Bulk operation

```mermaid
stateDiagram-v2
    [*] --> PENDING : bulkRepo.Create<br/>(status literal 'PENDING')
    PENDING --> IN_PROGRESS : processBulkUpload first line<br/>op.Status = "IN_PROGRESS"
    IN_PROGRESS --> IN_PROGRESS : per-batch progress UPDATE<br/>processed/success/failure climb
    IN_PROGRESS --> COMPLETED : wg.Wait() and failure% <= 10 and no read error
    IN_PROGRESS --> FAILED : read error OR failure% > 10
    PENDING --> FAILED : failOperation()<br/>(S3 upload failed, CSV header bad)
    IN_PROGRESS --> FAILED : MarkStaleOperationsFailed on boot<br/>(started_at older than 30m)
    PENDING --> FAILED : MarkStaleOperationsFailed on boot
    COMPLETED --> [*]
    FAILED --> [*]

    note right of IN_PROGRESS
      completed_at is NULL here.
      A row sitting in this state with
      started_at more than 30 min ago and no
      running process is ABANDONED — it will
      be swept on the next service boot.
    end note
```

* **Terminal states:** `COMPLETED`, `FAILED`. Neither is ever left.
* **Stuck state:** `IN_PROGRESS` with a dead process. Detection: `SELECT * FROM bulk_operations WHERE status IN ('PENDING','IN_PROGRESS') AND started_at < NOW() - INTERVAL '30 minutes'`. Unsticking: restart any API instance (the boot sweep runs on every instance), or run the same `UPDATE` by hand.
* **Distribution, 30 days:** **COMPLETED 24,756 (99.96 %)**, **FAILED 11 (0.04 %)**, **stale-recovered 5**. Query: `sum:cohort.bulk.operation{env:prod} by {outcome}.as_count()`, `sum:cohort.bulk.stale_recovered{env:prod}.as_count()`.
* ⚠️ There is **no metric for `PENDING`/`IN_PROGRESS` depth**. A pile-up of abandoned operations is invisible until the next boot.

### 11.4 Composite cohort definition

```mermaid
stateDiagram-v2
    [*] --> ENABLED : POST /composite-cohorts<br/>(no enabled field accepted, DB DEFAULT TRUE)
    ENABLED --> DISABLED : PUT /:id/deactivate?updated_by=X<br/>(NO validation — always works)
    ENABLED --> DISABLED : PUT /cohorts/:base/archive?cascade=disable_composites<br/>(BulkDisableByBaseRef)
    DISABLED --> ENABLED : PUT /:id/activate?updated_by=X<br/>(RE-VALIDATES every has() leaf)
    ENABLED --> ENABLED : PUT /:id/activate (idempotent, refreshes audit)
    DISABLED --> DISABLED : PUT /:id/deactivate (idempotent)
    ENABLED --> [*] : DELETE /:id (cascades its surface priorities)
    DISABLED --> [*] : DELETE /:id

    note right of DISABLED
      Invisible to both resolve endpoints.
      Does NOT block archiving of its leaves.
      Reactivation is BLOCKED with 400 if any
      leaf was archived in the meantime —
      this is what closes the
      deactivate → archive → reactivate loop.
    end note
```

* **Terminal state:** deletion.
* **Stuck state:** a `DISABLED` composite whose leaf was archived cannot be re-enabled. Recovery: reactivate the base cohort (`PUT /cohorts/:id/activate`), **or** edit the composite's `rule_expression` to drop the dead leaf (`PUT /composite-cohorts/:id`, which re-validates), then activate.
* **Distribution:** ⚠️ **not instrumented.** `GET /admin/api/v1/composite-cohorts` is the only way to see the enabled/disabled split. Given zero admin traffic in 30 days, the set is static.

### 11.5 Attribute-source circuit breaker

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> CLOSED : success → failures = 0, openUntil = 0
    CLOSED --> CLOSED : failure → failures++ (below 5)
    CLOSED --> OPEN : 5th consecutive failure<br/>openUntil = now + 30s, failures = 0
    OPEN --> OPEN : any fetch → immediate error<br/>"circuit breaker open for source: X"
    OPEN --> CLOSED : 30s elapsed (time-based, no half-open probe)

    note right of OPEN
      Per source (beacon, beacon_pinot),
      per process. Only the evaluator has one,
      and only one evaluator instance runs.
      permanentError (invalid UUID) never
      counts toward the failure tally.
    end note
```

`internal/evaluator/attribute_client.go:332-359`. There is **no half-open state**: after 30 seconds the breaker simply closes and the next real request is the probe. ⚠️ **Not instrumented** — there is no metric for breaker state or trips. The only trace is `rule_evaluated{outcome:skipped_failed_source}` (829 in 30 days), which conflates breaker-open with plain fetch failures. **Suggested addition:** `cohort.evaluator.source.breaker{source,state}`.


---

## 12. Cross-cutting concerns

### 12.1 Authentication and authorisation

Covered in §8.2. Summary: shared bearer tokens, two client maps (`auth.clients`, `auth.admin_clients`), both currently holding the same single credential. `auth.enabled: false` disables it entirely — which is the case in `configs/shivalik-config.json`.

There is **no user-level authorisation** anywhere. The service never inspects who the end user is; `user_id` is just a path parameter. Any authorised caller can read or write any user's memberships.

### 12.2 Tenancy

There is no tenancy model in the code. Multi-tenancy is achieved by **deploying separate stacks**: the SSFB/Shivalik deployment is a completely separate AWS account, EKS cluster, ECR repository, database and config file. Nothing in the schema distinguishes tenants.

### 12.3 Validation

| Layer | What it checks | Where |
|---|---|---|
| **Gin binding** | Required fields (`binding:"required"`), JSON shape | struct tags on every request DTO |
| **Controller** | Query-param ranges (`page`, `page_size`, `status`, `source`, `layer` length), presence of `updated_by` / `category` / `surface` | `*/controller.go` |
| **Service** | Name regexes, metadata limits, user-id length, rule-field consistency, composite leaf existence + status, sub-category slug, composite-in-category guardrail | `*/service.go` |
| **Database** | `CHECK` constraints on `status`, `source`, `type`, rule consistency, enabled-requires-rule-type; UNIQUE indexes; FK integrity | `migrations/*.sql` |

Three regexes govern naming:

```go
cohortNameRegex      = `^[A-Z][A-Z0-9_]{0,99}$`   // internal/cohort/service.go:16
compositeNameRegex   = `^[A-Z][A-Z0-9_]{0,99}$`   // internal/composite/service.go:19
categoryNameRegex    = `^[a-z][a-z0-9_]{0,99}$`   // internal/composite/service.go:20
subCategoryNameRegex = `^[a-z][a-z0-9_]{0,99}$`   // internal/composite/service.go:23
surfaceNameRegex     = `^[a-z][a-z0-9_]{0,99}$`   // internal/composite/surface_service.go:13
```

> 💡 **Why uppercase cohorts and lowercase categories/surfaces:** so that a name is self-describing in a log line or a URL. `nri_cross_sell` is obviously a category; `NRI_CROSS_SELL` is obviously a cohort. `subCategoryNameRegex` is a deliberate duplicate of `categoryNameRegex` so the two can diverge later "without surprise coupling" (`internal/composite/service.go:21-23`).

### 12.4 Error handling and the error taxonomy

Three tiers:

1. **Sentinel errors** (`errors.New`) declared in each package's `errors.go`. Compared with `errors.Is`.
2. **Wrapped sentinels** (`fmt.Errorf("%w: %s", ErrUnknownBaseCohort, names)`) so the caller gets both the class and the detail.
3. **Typed errors** for structured responses — only one: `cohort.ArchiveBlockedError`, which carries `BlockedBy []CompositeRef` and is matched with `errors.As` in the controller (`internal/cohort/controller.go:103-110`).

Everything unmapped falls to `default:` → log + `500 {"error":"internal server error"}`. **Internal error text never reaches the client on a 500.**

> ⚠️ **Gotcha:** adding a sentinel to `errors.go` without adding it to the controller's switch makes it a silent 500. There is no compile-time link. When adding an error, grep for the existing sentinel's name to find the switch.

### 12.5 Logging and correlation

* **Library:** `go-commons/lib/logger`, JSON formatter, level `info`, to stdout.
* **Trace correlation:** `enable_datadog_context_log: true` and `DD_LOGS_INJECTION=true` inject `dd.trace_id` / `dd.span_id`, so a log line links to its APM trace.
* **Context fields** propagated from headers into every log line (`configs/config.json:57-63`): `x-req-id`, `x-txn-id`, `x-user-id`, `x-requester-id`. The same headers are promoted to trace-context keys (`:25-29`).
* **Volume:** the happy path logs **nothing**. The read endpoint at 44.8 M calls/30 d produces zero log lines unless something fails.

**Log lines worth knowing** (all of these are searchable strings):

| Message | Where | Meaning |
|---|---|---|
| `Failed to refresh definition cache` | `internal/cohort/service.go:332` | Cache is now stale. Escalates to `Cache refresh failed %d consecutive times` from the 3rd. |
| `Failed to get user cohorts` | `internal/participation/controller.go:54` | The hot read path 500'd |
| `Bulk write error` (fields `batch_start`, `batch_size`, `cohort_id`) | `internal/participation/service.go:658` | One bulk batch failed |
| `Panic in bulk batch goroutine` | `:639` | A batch goroutine panicked and was recovered |
| `publishing %d bulk membership change events: cohort=%s` | `:772` | Per-batch publish attempt |
| `skip publish: cohort definition not in cache` | `:759` | Bulk events dropped because the cohort isn't cached yet |
| `Failed to publish membership change for user %s cohort %s` | `:751` | Single-upsert publish failed |
| `Kafka consumer group rebalance: partitions assigned` / `revoked (dedup buffer entries … may be lost)` | `internal/evaluator/consumer.go:156`, `:161` | Rebalance boundary |
| `Dedup buffer full (%d), emitting immediately for user %s` | `internal/evaluator/dedup_buffer.go:58` | Deduplication has stopped working |
| `Attribute fetch failed for user %s source %s` | `internal/evaluator/evaluation_loop.go:133` | Beacon problem |
| `Evaluation failed for user %s cohort %s` | `:165` | ZEN error |
| `Membership batch update failed for user %s` | `:187` | DB write failed |
| `Failed to compile ZEN rule for cohort %s` | `internal/evaluator/zen_evaluator.go:75` | A rule is broken; that cohort is now skipped for everyone |
| `publishing %d membership change events: user=%s cohorts=[…]` / `published …` | `internal/evaluator/membership_updater.go:106`, `:115` | Before/after pair — a missing `published` means the publish failed |
| `stale composite leaf: composite=%s leaf=%s category=%s` | `internal/composite/linter.go:56` | A composite references a cohort that no longer exists |
| `skipping malformed composite rule %s` | `internal/composite/service.go:99`, `surface_service.go:82` | Corrupt `rule_expression` JSONB |
| `cohort external event %s: user=%s memberships=[…]` | `internal/evaluator/cohort_external_event_handler.go:187` | SQS assignment succeeded |
| `Marked %d stale bulk operations as FAILED` | `cmd/main.go:245` | Boot sweep did something |

> 🔥 **Incident risk:** a Datadog log search for `service:(cohort-service OR cohort-evaluator-service)` over the last 2 days returns **zero results**. Production logs from these services are **not in Datadog**. The Quickwit instance available here indexes only `core-stage-*` (staging). At 3 am you may find you have traces and metrics but no logs. **Verify where prod logs actually land before your first on-call shift** — see §21.

### 12.6 Tracing

* **Tracer:** `dd-trace-go.v1 v1.74.8`, started in both `main`s with `WithService`, `WithEnv`, `WithServiceVersion` (the git SHA) and `WithRuntimeMetrics`.
* **Agent resolution (API binary):** prefers `DD_TRACE_AGENT_URL` when set, falling back to `DD_AGENT_HOST:DD_TRACE_AGENT_PORT` only when it is empty (`cmd/main.go:61-63`). The comment explains why: on EKS the Datadog admission controller injects a Unix-domain-socket URL, and the node agent is **socket-only with no TCP :8126** — unconditionally forcing `WithAgentAddr` overrides the injected socket and drops every span. This was fixed in commit `e8bc425`.
* **The evaluator does not have this fix** — `cmd/evaluator/main.go:47` unconditionally sets `WithAgentAddr`. 🔄 *2026-12-21:* the evaluator now runs on EKS (ECS is retired), and the fix is still not ported. Its image bakes `DD_AGENT_HOST=localhost`, so its traces are probably dropped unless the pod spec overrides the address (inferred). Monitors 113991116 and 106268050 depend on these traces.
* **Instrumented layers:** Gin (`gintrace.Middleware`), pgx (`pgxtrace.NewPoolWithConfig` on both pools), outbound HTTP (`httptrace.WrapClient` with a resource namer of `METHOD + sourceName` → `GET beacon`, `POST beacon_pinot`), sarama consume.
* **Custom spans:** `cohort.evaluator.evaluate_user` (tags `cohort.user_id`, `cohort.tables`, `cohort.matched_count`, `cohort.outcome`), `cohort.evaluator.batch_upsert` (`SpanTypeSQL`, tags `cohort.user_id`, `cohort.result_count`, `cohort.rows_affected`), `cohort.evaluator.publish_changes` (`SpanTypeMessageProducer`, tag `cohort.event_count`).
* **Profiler:** CPU, heap, goroutine, mutex and block profiles when `DD_PROFILING_ENABLED=true`. 🔄 *2026-12-21:* only `Dockerfile-evaluator-new` sets it. The API `Dockerfile` sets no `DD_*`, so the API profiler depends on the pod spec. Non-fatal on failure.

> ⚠️ **Gotcha:** the span tag `cohort.user_id` puts a user identifier into APM. It is not a direct identifier (it is an internal UUID), but it does make traces user-attributable. See §16.3.

### 12.7 Metrics emission

Everything goes through `internal/metrics/metrics.go`, one method per metric, DogStatsD namespace `cohort.`, global tag `env:<DD_ENV>`. The client is nil-safe and returns a no-op when both `DD_DOGSTATSD_URL` and `DD_AGENT_HOST` are unset, so local development needs no agent. 🔄 Since #115 (`ad5e7db`, 2026-09-25), `metrics.AddrFromEnv()` (`internal/metrics/metrics.go:29-42`) prefers `DD_DOGSTATSD_URL` (the UDS socket on EKS), then `DD_AGENT_HOST:DD_DOGSTATSD_PORT` (default 8125). Before this fix, every EKS pod sent its custom metrics to `localhost:8125`, where they were dropped.

Full inventory in §13.7. **Read §13.10 before trusting any counter's absolute value.**

### 12.8 Feature flags

There are no feature flags in the usual sense. Behaviour is switched by **config keys**, all of which require a redeploy or a task restart:

| Key | Effect | Default |
|---|---|---|
| `kafka.enabled` | Evaluator consumes or doesn't. **Must be set explicitly** or startup fails. | none (fails) |
| `external_events_sqs.enabled` | SQS consumer on/off | `false` |
| `producer.enabled` | Kafka publishing on/off (falls back to `NoopPublisher`) | `false` in code, `true` in both config files |
| `auth.enabled` | Auth middleware on/off | `true` (`false` in shivalik-config) |
| `s3.bucket` empty | Disables async CSV bulk uploads | `""` in code, `${s3_bucket_name}` in config |
| `database.read_host` empty | Reads fall back to the writer pool | `""` in code, `${POSTGRES_READ_HOST}` in config |

### 12.9 Rate limiting, circuit breaking, concurrency and locking

| Mechanism | Where | Setting |
|---|---|---|
| HTTP rate limit | `pkg/router/router.go:52` | 1,000 rps, burst 2,000, **public group only, per process**, no per-caller dimension |
| Request body cap | `:36` | 50 MiB globally |
| Circuit breaker | `internal/evaluator/attribute_client.go:56-59` | 5 consecutive failures → 30 s open, per source, per process |
| Bulk fan-out semaphore | `internal/participation/service.go:601` | 4 concurrent batches |
| Evaluation semaphore | `internal/evaluator/evaluation_loop.go:58` | 50 concurrent user evaluations |
| Dedup buffer cap | `internal/evaluator/dedup_buffer.go:56` | 50,000 users; overflow bypasses dedup |
| Attribute cache cap | `internal/evaluator/attribute_cache.go:76` | 100,000 entries, LRU |
| Linter overlap guard | `cmd/main.go:225` | `atomic.CompareAndSwapInt32` |
| pgx pool | `internal/database/postgres.go` | 25/10 writer, 10/2 reader (API); 10/5 both (evaluator) |

**Locking.** There are no database locks taken by application code — no `SELECT … FOR UPDATE`, no advisory locks, no explicit transactions anywhere in the codebase. Concurrency safety comes entirely from `INSERT … ON CONFLICT DO UPDATE` being atomic at the statement level. In-process locking is limited to: `sync.RWMutex` on `DefinitionCache`, `sync.Mutex` on `DedupBuffer` and `AttributeCache`, `sync.RWMutex` on `ZenEvaluator.decisions`, a `sync.Mutex` guarding the bulk pipeline's shared counters, and three `atomic.Value`s on `cohort.Service`.

> ⚠️ **Gotcha:** the bulk pipeline releases and re-acquires its mutex around the Kafka publish (`internal/participation/service.go:672-675`) so it doesn't hold the lock during I/O. Between the release and the re-acquire, `successCount` is already incremented but `processedRecords` is not — so a concurrent progress `UPDATE` from another batch can briefly write `success_count > processed_records`. Harmless, but it will confuse anyone reading the row mid-run.

### 12.10 Clock and timezone handling

Everything is UTC. Two sources of "now" coexist:

* **Database clock** — `NOW()` in every upsert, for `activated_at`, `deactivated_at`, `created_at`, `updated_at`. This is the authoritative one.
* **Application clock** — `time.Now().UTC()` in `cohort.Repository.Update`, `UpdateStatus`, `composite.Repository.UpdateDefinition`, `SetEnabled`, `UpdatePriorityRank`, and `BulkOperation.StartedAt`.

> ⚠️ **Gotcha:** the two are mixed within the same table. `cohort_definitions.created_at` is DB-clock; `cohort_definitions.updated_at` is app-clock on an update but DB-clock on insert. Any clock skew between the API hosts and the database shows up as `updated_at < created_at`. Nothing depends on the ordering today, but do not build one without checking.

All timestamps are `TIMESTAMPTZ` and serialise as RFC3339 with a `Z` offset. There is no local-timezone handling anywhere.

### 12.11 i18n and money

Neither applies. The service handles no user-facing text and no monetary amounts. The *attributes* it evaluates include money-shaped values (`total_spent`, `total_refund_amount`, `total_transaction_volume`), but they arrive as opaque JSON numbers from Beacon, are compared by ZEN, and are never stored, summed, rounded or displayed. **Currency is never carried** — a rule comparing `total_spent > 5000` is implicitly comparing in whatever unit and currency Beacon supplies, and cohort-service has no way to know or check it.

> 🔥 **Incident risk:** if Beacon ever changes the unit of a monetary attribute (pounds → pence, or per-currency → normalised), every threshold rule using it silently becomes wrong by a factor of 100. There is no schema, no contract test, and no type checking between Beacon's response and the rule's expectation.

---

## 13. Production behaviour & metrics (Datadog)

All figures below are from live queries against `app.datadoghq.eu`, `env:prod`, over **30 days ending 2026-09-01 18:00 UTC** unless stated. The exact query is recorded with each table.

> 🔄 **2026-12-21:** these figures were not re-queried. Three changes since then affect them: ECS is retired (every `platform:ecs` series stops), EKS pods now deliver DogStatsD metrics (#115), and bulk writes no longer publish. See [§13.12](#1312-performance--metrics--changes-since-2026-09-01).

### 13.1 Traffic profile

**Overall** — `sum:trace.http.request.hits{service:cohort-service,env:prod}.as_count()` and `.as_rate()`

| Measure | Value |
|---|---|
| Total requests, 30 d | **57,540,611** |
| Mean, per day | ~1.92 M |
| Mean rate (hourly buckets) | **22.26 rps** |
| Peak hourly rate | **101.78 rps** |
| Minimum hourly rate | **4.57 rps** |
| Peak : trough ratio | ~22× |

**Per endpoint** — `sum:trace.http.request.hits{service:cohort-service,env:prod} by {resource_name}.as_count()`

| Resource | 30-d calls | % of total |
|---|---|---|
| `get_/…/api/v1/users/:user_id/cohorts` | 44,828,026 | 77.91 % |
| `get_/…/api/v1/users/:user_id/cohorts/:cohort_id` | 4,766,157 | 8.28 % |
| `get_/…/api/v1/users/:user_id/composite-cohorts/resolve` | 3,172,324 | 5.51 % |
| `get_/…/api/v1/health` | 2,074,567 | 3.61 % |
| `put_/…/admin/api/v1/cohorts/:cohort_id/participations/:user_id` | 1,588,601 | 2.76 % |
| `put_/…/admin/api/v1/cohorts/by-name/:cohort_name/participations/:user_id` | 1,012,401 | 1.76 % |
| `post_/…/admin/api/v1/cohorts/:cohort_id/bulk-upload` | 51,656 | 0.09 % |
| `get_/…/api/v1/users/:user_id/cohorts/_consistent` | 44,223 | 0.08 % |
| `get_/…/admin/api/v1/cohorts/:cohort_id/participations` | 1,554 | <0.01 % |
| `delete_/…/admin/api/v1/cohorts/:cohort_id/participations/:user_id` | 404 | <0.01 % |
| `get_/…/admin/api/v1/cohorts/:cohort_id` | 367 | <0.01 % |
| `get_/…/admin/api/v1/cohorts` | 277 | <0.01 % |
| `get_/…/admin/api/v1/operations/:operation_id` | 27 | <0.01 % |
| `post_/…/admin/api/v1/cohorts` | 12 | <0.01 % |
| `get` (unrouted) | 13 | <0.01 % |
| `put_/…/admin/api/v1/cohorts/:cohort_id` | 1 | <0.01 % |
| `put` (unrouted) | 1 | <0.01 % |

**Daily shape** — `sum:trace.http.request.hits{service:cohort-service,env:prod}.as_rate()`, hourly raw, 3 days (Sun 30 Aug → Tue 1 Sep 2026)

| UTC hour | Sun | Mon | Tue |
|---|---|---|---|
| 00 | **6.01** | **5.71** | 7.36 |
| 02 | 8.18 | 10.85 | 12.17 |
| 04 | 14.36 | 22.07 | 21.33 |
| 06 | 21.39 | 36.81 | 26.40 |
| 08 | 27.44 | **40.01** | 27.94 |
| 10 | 24.98 | 35.77 | 26.96 |
| 12 | 21.83 | 33.30 | 30.23 |
| 14 | 22.91 | 33.11 | 29.23 |
| 15 | 22.51 | 36.49 | **40.19** |
| 17 | 20.73 | 34.51 | 33.41 |
| 19 | 14.67 | 13.73 | 18.11 |
| 21 | 9.14 | 8.98 | 10.16 |
| 23 | 6.26 | 6.27 | 7.30 |

**How to read this.** The trough is **00:00–01:00 UTC** (≈05:30 IST / 01:00 BST) at ~6 rps; the ramp starts at ~02:00 UTC and the plateau runs 06:00–18:00 UTC at 25–40 rps. Weekday volume is roughly 1.4× Sunday. There is no month-end or payday spike visible in the 30-day series — the highest single hour in the whole window (101.78 rps) sits inside the 11–13 Aug bin and is a ~2.5× excursion above the plateau, consistent with a bulk campaign rather than organic traffic. **A healthy Tuesday looks like: a floor around 6 rps overnight, a plateau of 25–40 rps through the working day, p95 under 3 ms throughout, and an empty-result rate near 0.6 %.**

> 💡 The daily shape is India-timezone-shaped, not UK-shaped: the ramp begins at 02:00 UTC (07:30 IST) and the peak sits in the Indian working day. That matches a remittance product whose users are in the UK/AE corridor but whose usage tracks the recipient side's waking hours.

### 13.2 Latency profile

**Overall** — `p50|p90|p95|p99|avg:trace.http.request{service:cohort-service,env:prod}`

| Percentile | Value |
|---|---|
| avg | **1.26 ms** |
| p50 | **1.06 ms** |
| p90 | **1.61 ms** |
| p95 | **2.54 ms** |
| p99 | **6.69 ms** |

**Per endpoint** — `p50|p95|p99:trace.http.request{service:cohort-service,env:prod} by {resource_name}`, converted to milliseconds

| Resource | p50 | p95 | p99 |
|---|---|---|---|
| `get …/admin/api/v1/cohorts/:cohort_id` | **0.08** | 0.14 | 0.15 |
| `get …/users/:user_id/cohorts` | 0.91 | 1.43 | 2.10 |
| `get …/users/:user_id/cohorts/:cohort_id` | 0.92 | 1.78 | 2.97 |
| `get …/api/v1/health` | 1.24 | 2.48 | 6.97 |
| `get …/admin/api/v1/cohorts` | 2.04 | 2.63 | 2.63 |
| `get …/admin/api/v1/operations/:operation_id` | 2.11 | 9.96 | 14.59 |
| `get …/composite-cohorts/resolve` | 2.84 | 4.55 | 5.06 |
| `get …/users/:user_id/cohorts/_consistent` | 3.27 | 8.22 | 16.04 |
| `delete …/participations/:user_id` | 6.10 | 7.15 | 7.26 |
| `put …/cohorts/:cohort_id` | 8.29 | 8.29 | 8.29 |
| `put …/participations/:user_id` | 8.02 | 24.55 | 45.59 |
| `put …/by-name/:cohort_name/participations/:user_id` | 8.49 | 27.16 | 50.40 |
| `post …/admin/api/v1/cohorts` | 10.36 | 10.37 | 10.37 |
| `post …/bulk-upload` | 28.42 | 68.29 | 104.72 |
| `get …/cohorts/:cohort_id/participations` | **60.24** | **159.20** | **164.00** |

**Slowest by p99:** `GET /cohorts/:id/participations` (164 ms) — see §10.14 for why. **Largest total time consumed:** `GET /users/:id/cohorts` — 44.8 M × 0.91 ms ≈ **11.3 hours of cumulative request time per 30 days**, against ~4.2 minutes for the participations listing. Optimise the hot path, not the slow one.

**Downstream dependency latency** — `p50|p95|p99:trace.http.request{service:cohort-evaluator-service,env:prod} by {resource_name}` and `p50|p95|p99:trace.pgx.query{...}`

| Dependency call | p50 | p95 | p99 | 30-d calls |
|---|---|---|---|---|
| Beacon `GET beacon` (REST attributes) | 25.44 ms | 68.82 ms | 155.05 ms | 1,847,955 |
| Beacon `POST beacon_pinot` (SQL) | 17.40 ms | 46.17 ms | 124.30 ms | 1,836,859 |
| Postgres query — cohort-service | 0.76 ms | 1.33 ms | 3.60 ms | 65,577,034 |
| Postgres query — cohort-evaluator | — | — | 16.21 ms | 3,747,682 |
| Postgres pool acquire — cohort-service | — | — | 0.91 ms | 67,655,919 |

**How to read this.** The read path spends **~84 % of its p50 inside Postgres** (0.76 ms of 0.91 ms) — there is essentially no application overhead left to remove. The evaluator, by contrast, spends ~74 % of its p50 waiting on Beacon. Writer-pool queries are dramatically slower than reader-pool ones (sampled 7-day p95: 25.9 ms writer vs 1.14 ms reader for cohort-service), which is why `_consistent` costs 5.7× a normal read.

### 13.3 Error profile

**Status classes, 30 d** — `sum:trace.http.request.hits.by_http_status{service:cohort-service,env:prod} by {http.status_class}.as_count()`

| Class | Count | Share |
|---|---|---|
| 2xx | 57,540,563 | 99.999917 % |
| 4xx | **42** | 0.000073 % |
| 5xx | **6** | 0.0000104 % |

**Error spans, 30 d** — `aggregate_spans` on `service:cohort-service env:prod status:error`, grouped by resource / error type / status code

| Resource | Error type | Status | Count |
|---|---|---|---|
| `GET /cohort-service/admin/api/v1/cohorts/:cohort_id/participations` | `*errors.errorString` | 500 | **6** |
| `POST /cohort-service/admin/api/v1/cohorts/:cohort_id/bulk-upload` | `*errors.errorString` | 500 | **1** |

Evaluator: `trace.http.request.errors{service:cohort-evaluator-service,env:prod} by {resource_name}` shows **1** error on `post_beacon_pinot` and **none** on `get_beacon` over 30 days. (Indexed-span search over 7 days shows 10 × `GET beacon` 500 and 1 × `POST beacon_pinot` 500; those are *sampled* spans and Datadog retains errors preferentially, so the two counts are not directly comparable. Treat the metric as the volume of record and the span search as the place to read individual failures.)

**How to read this.** Six 5xx in 57.5 million requests is an availability of **99.99999 %** on the HTTP surface. This number is *not* a health indicator for this service, because its dominant failure mode returns 200. Read §13.9 alongside it, always.

⚠️ **Not instrumented — there is no timeout or retry counter anywhere.** Neither the pgx timeouts, the Beacon retries, nor the circuit-breaker trips emit a metric. **Suggested additions:** `cohort.evaluator.source.retry{source}`, `cohort.evaluator.source.breaker{source,state}`, and `cohort.db.timeout{pool,operation}`.

⚠️ **Not instrumented — there is no SLO or error budget defined for this service.** No Datadog SLO object references `cohort-service`. **Suggested addition:** an availability SLO on `trace.http.request` for the public read resource, plus a *correctness* SLI on `1 - (cohort.read.empty_result / cohort.read.count)`, because the latter is the one that actually reflects user impact.


### 13.4 Async / Kafka profile

**Consumer** — see §9.1 for full context.

| Metric | Value | Query |
|---|---|---|
| Messages consumed, 30 d | 8,018,447 | `sum:trace.kafka.consume.hits{service:cohort-evaluator-service,env:prod}.as_count()` |
| Mean consume rate | 3.09 msg/s | derived |
| Relevant events (reached `evaluate_user`) | 2,190,623 (27.3 %) | `sum:trace.cohort.evaluator.evaluate_user.hits{env:prod}.as_count()` |
| Evaluation rate — mean / peak / trough | 0.846 / 1.909 / 0.221 per s | `sum:cohort.evaluator.user_processed{env:prod}.as_rate()` |
| Backlog (sum offset lag) — mean / worst | **1.96 / 188** messages | `avg\|max:aws.kafka.sum_offset_lag{consumer_group:cohort-evaluator,topic:notifications-mission-events}` |
| Age of oldest message (time lag) — mean / worst | **0.754 s / 360 s** | `avg\|max:aws.kafka.estimated_time_lag{consumer_group:cohort-evaluator,topic:notifications-mission-events}` |
| Per-message processing p50 / p95 / p99 | 34.6 / 77.5 / 163.8 ms | `p50\|p95\|p99:trace.cohort.evaluator.evaluate_user{env:prod}` |
| Batch size | 1 (no batching at the consumer) | code |
| Concurrency | 50 (evaluation semaphore); 1 goroutine per partition claim | `evaluator.max_concurrent_evaluations` |
| Visibility timeout / max receive count | n/a (Kafka, not SQS) | — |
| DLQ | **none** | code |
| Redrive / replay | **none.** `OffsetNewest` on a fresh group skips history. | `internal/evaluator/consumer.go:58` |

**Producer**

| Metric | Value | Query |
|---|---|---|
| Events published (evaluator), 30 d | 3,699,460 | `sum:cohort.evaluator.publish_events{env:prod} by {outcome}.as_count()` |
| Publish failures | **0** | same |
| Mean produce rate | 1.43 events/s | derived |
| Batch size | 100 per request | `internal/publisher/publisher.go:72` |
| Events published (API binary) | ⚠️ **not instrumented** | — |

**SQS** — the external-events consumer is disabled; `cohort.external_event.processed` has zero data points and no `aws.sqs.*` series is attributable to a cohort queue. Nothing lands in a DLQ because nothing is consumed.

**How to read this.** A healthy evaluator sits at **< 1 s time lag and < 5 messages of offset lag**. Sustained lag above ~5 s with normal consume throughput means Beacon is slow (check `p95:trace.http.request{service:cohort-evaluator-service} by {resource_name}`). Consume throughput at zero means the consumer is dead — monitor 113991116. Consume throughput normal but `user_processed` collapsed means the *producer* stopped emitting `user_aggregate_updated`, or the dedup buffer wedged — monitor 114033982.

### 13.5 Datastore profile

| Metric | cohort-service | cohort-evaluator | Query |
|---|---|---|---|
| Queries, 30 d | **65,577,034** | 3,747,682 | `sum:trace.pgx.query.hits{service:…,env:prod}.as_count()` |
| Mean query rate | 25.3 /s | 1.45 /s | derived |
| p50 / p95 / p99 latency | 0.76 / 1.33 / 3.60 ms | — / — / 16.21 ms | `p50\|p95\|p99:trace.pgx.query{service:…,env:prod}` |
| Pool acquires, 30 d | 67,655,919 | — | `sum:trace.pgx.pool.acquire.hits{service:cohort-service,env:prod}.as_count()` |
| Pool acquire p99 | **0.91 ms** | — | `p99:trace.pgx.pool.acquire{service:cohort-service,env:prod}` |

**Split by endpoint** (7-day *indexed spans*, therefore sampled — use for the ratio, not the absolute):

| Service | Endpoint | Sampled spans | Sampled p95 |
|---|---|---|---|
| cohort-service | `…-common-pg-db-reader` | 166,320 | 1.14 ms |
| cohort-service | `…-common-pg-db-writer` | 6,951 | 25.92 ms |
| cohort-evaluator | `…-common-pg-db-reader` | 9,182 | 4.46 ms |
| cohort-evaluator | `…-common-pg-db-writer` | 7,613 | 29.82 ms |

**Most frequent query** (from the span resource name, verbatim):
`SELECT user_id, cohort_id, is_active, source, metadata, activated_at, deactivated_at, created_at, updated_at FROM cohort_participations WHERE user_id = ? AND is_active = ? LIMIT ?`

**How to read this.** Pool acquires (67.7 M) slightly exceed queries (65.6 M) because the health check's `pool.Ping` also acquires. A p99 acquire of 0.91 ms means **the pool is never saturated** — if the writer pool were exhausted you would see acquire latency climb into the tens of milliseconds while query latency stayed flat. That is the single best signal for pool pressure and it is already there.

⚠️ **Not instrumented:** no metric for pool utilisation (`AcquiredConns` / `MaxConns`), no saturation event counter, no replica-lag metric for `cohort_db`, no per-datastore CPU/memory/IOPS/storage attributable to this service (the DB is shared and no `cohort` RDS instance exists in the Datadog inventory). **Suggested addition:** export `pgxpool.Stat()` as gauges (`cohort.db.pool.acquired`, `.idle`, `.max`, `.acquire_wait_ns`) from the cache-refresh tick — pgx already computes them.

⚠️ **Not instrumented:** cache hit ratio, eviction rate and key count for the evaluator's `AttributeCache`. `Size()` exists but is never called.

### 13.6 Infrastructure profile

**cohort-service — ECS Fargate** (`task_family:vance-core-prod-london-01-cohort-service-svc`)

| Metric | Value | Query |
|---|---|---|
| CPU limit | 2048 units (2 vCPU) | `avg:ecs.fargate.cpu.limit{service:cohort-service} by {task_family}` |
| CPU used — avg / max | **1.95 % / 22.9 %** | `avg\|max:ecs.fargate.cpu.percent{service:cohort-service} by {task_family}` |
| Memory limit | 4 GiB (4,294,967,296 B) | `avg:ecs.fargate.mem.limit{…}` |
| Memory used — avg | **91.6 MB (2.1 %)** | `avg:ecs.fargate.mem.usage{…}` |
| Concurrent tasks (7 d) | **2**, constant (min 2, max 2) | `count_not_null(avg:ecs.fargate.mem.usage{service:cohort-service} by {task_arn})` |

**cohort-service — EKS** (`kube_namespace:cohort-service`, `kube_deployment:cohort-service`)

| Metric | Value | Query |
|---|---|---|
| CPU limit | 2 cores | `avg:kubernetes.cpu.limits{service:cohort-service} by {kube_namespace,kube_deployment}` |
| CPU used — avg | 9,038,234 nanocores ≈ **0.009 cores (0.45 %)** | `avg:kubernetes.cpu.usage.total{…}` |
| Memory limit | 4 GiB | `avg:kubernetes.memory.limits{…}` |
| Memory used — avg | **69.6 MB (1.6 %)** | `avg:kubernetes.memory.usage{…}` |
| Concurrent pods (7 d) — min / avg / max | **2 / 2.05 / 7** | `count_not_null(avg:kubernetes.memory.usage{service:cohort-service} by {pod_name})` |

**cohort-evaluator — ECS Fargate**

| Metric | Value | Query |
|---|---|---|
| Concurrent tasks (7 d) | **1**, constant | `count_not_null(avg:ecs.fargate.mem.usage{service:cohort-evaluator-service} by {task_arn})` |
| CPU / memory limits and usage | ⚠️ **not available** — no `ecs.fargate.*` series is tagged `service:cohort-evaluator-service` | — |

**Go runtime** (`runtime.go.*`, enabled by `WithRuntimeMetrics()`)

| Metric | cohort-service | cohort-evaluator |
|---|---|---|
| Goroutines — avg / max | 87.9 / 122 | 141.8 / **651** |
| Heap in use — avg | 59.1 MB | 123.1 MB |
| GC pause total (cumulative) | 2.99 s | — |

**How to read this.** Both services are **enormously over-provisioned**: 2 vCPU and 4 GiB each, running at ~2 % CPU and ~2 % memory. That is not a problem to fix urgently, but it is the first place to look for cost savings. The evaluator's goroutine max of 651 against an evaluation semaphore of 50 is expected — each evaluation spawns one goroutine per attribute source, plus the sarama consumer's internal pool and the dedup buffer's `time.AfterFunc` timers.

**Autoscaling.** The ECS side is pinned at 2 tasks with no observed variation over 7 days. The EKS side varied between 2 and 7 pods with a mean of 2.05, i.e. two steady-state pods plus brief rollout overlaps. ❓ **Unverified** — no autoscaling policy, HPA manifest, or min/max is present in this repo; deployment configuration lives in the `shared-lib` and ArgoCD repositories.

⚠️ **Not instrumented / not observed:** zero OOM kills and zero container restarts appear in the window, but there is no monitor for either. No cost metric is attributable to this service.

### 13.7 Business metrics — the complete custom-metric inventory

Every metric emitted by `internal/metrics/metrics.go`, its tags, the function that emits it, and its 30-day production value.

| Metric | Type | Tags | Emitted by | 30-d prod value |
|---|---|---|---|---|
| `cohort.read.count` | count (rate, 10 s) | — | `participation.getUserCohorts` (`service.go:122`) | **24,053,795** |
| `cohort.read.latency` | timing | `cohort_count:<n>` | same (`:224`) | p50 0.83 ms · p95 1.10 ms · avg 0.87 ms · max 266.99 ms |
| `cohort.read.empty_result` | count | — | same, unfiltered reads only (`:229`) | **135,116** → **0.595 %** of reads |
| `cohort.participation.write` | count | `source:<manual>` | `upsertForDef` (`:339`) | **1,300,236** (all `manual`) |
| `cohort.bulk.records_processed` | count | — | `processBulkUpload` (`:711`) | **988,008** |
| `cohort.bulk.operation.duration` | timing | — | same (`:712`) | p50 23.58 ms · p95 25.64 ms · max 2,144.46 ms |
| `cohort.bulk.operation` | count | `outcome:completed\|failed` | same (`:713`), `failOperation` (`:734`) | completed **24,756** · failed **11** |
| `cohort.bulk.stale_recovered` | count | — | `cmd/main.go:246` | **5** |
| `cohort.definition.cache.hit` | count | — | `cohort.Service.GetByUUID/GetByName` | **1,327,449** |
| `cohort.definition.cache.miss` | count | — | same | **23** → hit rate **99.976 %** |
| `cohort.definition.cache.size` | gauge | — | `refreshCache` (`:346`) | **86** |
| `cohort.definition.cache.refresh.failure` | count | — | `refreshCache` failure branch (`:335`) | **no data** (0) |
| `cohort.evaluator.user_processed` | count | `outcome:success\|skipped_no_attrs\|skipped_no_cohorts\|eval_error\|db_error` | `evaluateUser` defer (`:104`) | success **1,850,120** · skipped_no_attrs **266,747** · skipped_no_cohorts **71,535** · eval_error **754** · db_error **0** |
| `cohort.evaluator.user_duration` | timing | — | same (`:103`) | p50 30.68 ms · p95 50.70 ms · avg 32.16 ms · max 13,935 ms |
| `cohort.evaluator.rule_evaluated` | count | `cohort:<name>`, `outcome:matched\|unmatched\|error\|skipped_failed_source` | `evaluateUser` (`:154`, `:164`, `:173`) | matched **1,851,248** · unmatched **1,848,319** · skipped_failed_source **829** · error **25** |
| `cohort.evaluator.rule_compile_failure` | count | `cohort:<name>`, `reason:compile_error\|unknown_rule_type` | `ZenEvaluator.LoadDefinitions` (`:68`, `:76`) | **no data** (0) |
| `cohort.evaluator.publish_events` | count | `outcome:success\|failure` | `MembershipUpdater.publishChanges` (`:110`, `:114`) | success **3,699,460** · failure **0** |
| `cohort.external_event.processed` | count | `event:<name>`, `outcome:assigned\|skipped\|process_error\|no_processor\|invalid_assignment\|cohort_lookup_error\|db_error` | `CohortExternalEventHandler.Handle` | **no data** (consumer disabled) |
| `cohort.composite.resolve.latency` | timing | `outcome`, `matched_count:<n>` (success only) | `composite.Service.ResolveForCategory` (`:51`) | **no data** (endpoint never called) |
| `cohort.composite.surface.resolve.latency` | timing | `outcome`, `matched_count:<n>` (success only) | `SurfaceService.ResolveRankedForSurface` (`:40`) | count **1,699,552** all success · p50 2.71 ms · p95 3.13 ms · max 49.43 ms |
| `cohort.composite.surface.unknown` | count | `kind:surface\|category` | same (`:48`, `:55`) | **no data** (0) |
| `cohort.composite.leaf.stale` | count | `composite`, `leaf`, `category` | the `has` closure in `ResolveForCategory` (`:92`) | **no data** |
| `cohort.composite.lint.stale_leaf` | count | `composite`, `leaf`, `category` | `LintStaleLeaves` (`:55`) | **no data** (0 stale leaves) |
| `cohort.composite.lint.run` | count | `outcome:success\|failure` | `LintStaleLeaves` (`:34`, `:61`) | success **39,457** · failure 0 |
| `cohort.composite.lint.skipped` | count | — | `cmd/main.go:226` | **no data** (0) |

**Core business volumes per day** (30-day averages):

| Event | Per day |
|---|---|
| Cohort membership lookups | ~1.50 M (statsd) / ~1.50 M (APM `/users/:id/cohorts` alone: 1.49 M) |
| Rule evaluations | ~123,347 |
| Membership changes published | ~123,315 |
| Manual membership writes | ~43,341 (statsd) / ~86,700 (APM) |
| Bulk records processed | ~32,934 |
| Bulk operations | ~826 |

**Main state-machine breakdown**

| State machine | Success | Failure | Skipped/other |
|---|---|---|---|
| Evaluator per-user outcome | 84.5 % | 0.034 % (`eval_error`) + 0 % (`db_error`) | 15.5 % (`skipped_no_attrs` 12.2 % + `skipped_no_cohorts` 3.3 %) |
| Rule evaluation outcome | matched 50.03 % | error 0.0007 % | unmatched 49.95 %, skipped_failed_source 0.022 % |
| Bulk operation terminal status | COMPLETED 99.96 % | FAILED 0.04 % | — |
| Membership publish | 100 % | 0 % | — |
| Surface resolve | 100 % | 0 % | — |

**Funnel — Kafka message to membership change**

```
8,018,447  messages consumed
     ↓ 72.7% filtered by the event_name allow-list
2,190,623  evaluations started
     ↓ 12.2% dropped: tables map to no attributes
     ↓  3.3% dropped: no enabled cohort depends on those attributes
1,851,341  evaluations that ran at least one rule (success + eval_error)
     ↓
3,700,421  individual rule evaluations (~2.0 per user)
     ↓ 50.0% matched
3,699,460  membership-change events published
```

The largest drop-off by far is the allow-list filter, which is expected and healthy — the topic is shared. The second drop-off (`skipped_no_attrs`, 266,747) is worth understanding: those are events whose `table_name` is not in `attribute_mapping._tables` at all. **That number is the size of the gap between what Beacon emits and what cohort configuration knows about**, and it is a good place to look when adding a new cohort ("is my table already flowing?").

**Top rule-based cohorts by matched evaluations, 30 d** — `top(sum:cohort.evaluator.rule_evaluated{env:prod,outcome:matched} by {cohort}.as_count(), 15, 'sum', 'desc')`

| Cohort | Matches |
|---|---|
| `has_first_transfer` | **1,838,976** |
| `nri_onboarding_started` | 5,579 |
| `nri_shivalik_onboarding_completed` | 2,671 |
| `gold_consent_given` | 2,228 |
| `gold_activated` | 897 |
| `nri_onboarding_aspora_journey_completed` | 713 |
| `nri_activated` | 550 |

**How to read this.** Only **seven** rule-based cohorts matched anything in 30 days, and one of them is 99.3 % of the volume. The other 79 of the 86 cached definitions are either manually-managed, disabled, or rule-based but never matched. If you are debugging "why didn't my cohort fire?", check whether it appears in this list at all — a cohort with rules that has zero `rule_evaluated` entries (any outcome) is not being *reached*, which points at `depends_on` or `attribute_mapping`, not at the rule itself.

⚠️ **Not instrumented — no value-based metrics.** The service processes no money and emits no GMV/amount metrics. That is correct for what it does.


### 13.8 Dashboards

| Dashboard | ID | URL | What it's for |
|---|---|---|---|
| **Cohort Service — Pipeline Health** | `d9g-zxt-79x` | https://app.datadoghq.eu/dashboard/d9g-zxt-79x | The only dashboard for this service. Template variable `$env` (prod / stage), default prod. |

Its five groups, and what each widget actually watches:

| Group | Widgets |
|---|---|
| 🟢 **Health at a Glance** | Read req/s (`sum:cohort.read.count{$env}.as_rate()`) · Read p95 ms (`p95:trace.http.request{service:cohort-service,$env} * 1000`, green < 25, yellow ≥ 25, red ≥ 100) · Empty-result % (green < 5, yellow ≥ 5, red ≥ 10) · Evaluator events/s · Consumer lag seconds (green < 60, yellow ≥ 60, red ≥ 120) · Active cohort defs (`avg:cohort.definition.cache.size{$env}`) |
| 📖 **Read Path** | Read throughput · p50/p95/p99 latency · Empty-result % with a dashed marker at 10 % · HTTP responses by status code |
| ⚙️ **Evaluator** | Consumer lag with markers at 60 s (target) and 120 s (alert) · Users processed by outcome · `evaluate_user` p95 · Top 10 cohorts by rule evaluations · Publishes by outcome |
| 🧠 **Cache, Rules & Freshness** | Definition cache hits vs misses · **"⚠️ Silent-failure counters (should be flat 0)"** — `cache.refresh.failure` + `rule_compile_failure` on one graph |
| 📦 **Bulk Ops & Dependencies** | Bulk operations by outcome · Beacon p95 by source (`p95:trace.http.request{service:cohort-evaluator-service,$env} by {resource_name}`) · Postgres p95 by service |

**The single most useful widget** is "Silent-failure counters (should be flat 0)". Both series being flat at zero is the invariant; anything above zero on either is a real problem that no latency or error-rate graph will show you.

⚠️ There is **no dashboard for the composite / surface layer** despite it serving 3.17 M requests a month, and no widget anywhere plots `cohort.composite.surface.resolve.latency`, `composite.leaf.stale`, or `composite.lint.stale_leaf`. **Suggested addition:** a sixth group covering the composite layer.

### 13.9 Monitors and alerts

Nineteen monitors mention "cohort"; **eleven** are owned by this service (the others belong to `wealth-service`). Sorted by what wakes you up.

| ID | Name | Query | Priority / routing | Status now |
|---|---|---|---|---|
| 114532900 | Cohort evaluator rule failed to compile | `sum(last_15m):sum:cohort.evaluator.rule_compile_failure{env:prod}.as_count() >= 1` | **P1** → PagerDuty + Slack P0 | No Data |
| 113991116 | [prod] cohort-evaluator-service consumer stalled | `sum(last_10m):sum:trace.kafka.consume.hits{service:cohort-evaluator-service,env:prod}.as_count() <= 0` | P2 → PagerDuty + Slack P0. `notify_no_data: true`, 20 min | OK |
| 114020513 | cohort-evaluator-service evaluations failing | `sum(last_10m):sum:cohort.evaluator.user_processed{outcome IN (eval_error,db_error) AND env:prod}.as_count() >= 5` | P2 → PagerDuty + Slack P0 | No Data |
| 114328357 | Cohort read returning empty (mass zero-cohort spike) | `sum(last_10m):100 * (sum:cohort.read.empty_result{env:prod}.as_count() / sum:cohort.read.count{env:prod}.as_count()) > 10` | P2 → PagerDuty + Slack P0 | OK |
| 114326795 | Cohort definition-cache refresh failing | `sum(last_15m):sum:cohort.definition.cache.refresh.failure{env:prod}.as_count() >= 1` | P2 → PagerDuty + Slack P0 | No Data |
| 114331616 | Cohort bulk upload failing | `sum(last_1h):sum:cohort.bulk.operation{outcome:failed,env:prod}.as_count() >= 1` | P2 → PagerDuty + Slack P0 | No Data |
| 114544144 | Cohort evaluator consumer lag high | `avg(last_1h):max:aws.kafka.estimated_time_lag{consumer_group:cohort-evaluator,topic:notifications-mission-events} > 120` | P2 → Slack P0 | OK |
| 106241864 | [prod] cohort-service APM error rate > 1% (min 5 errors) | `avg(last_5m):(sum:trace.http.request.errors{…} by {platform} / clamp_min(sum:trace.http.request.hits{…} by {platform}, 500)) * 100 > 1` | → PagerDuty. Terraform-managed | OK |
| 106241865 | [prod] cohort-service APM latency p95 > 500ms sustained | `min(last_15m):p95:trace.http.request{service:cohort-service,env:prod} by {platform} > 0.5` | → PagerDuty. Terraform-managed | OK |
| 106268050 | [prod] cohort-evaluator-service APM error rate > 1% | ratio on `trace.kafka.consume.errors / hits` | → PagerDuty. Terraform-managed | OK |
| 114038893 | cohort-evaluator-service membership-change publish failures | `sum(last_10m):sum:cohort.evaluator.publish_events{outcome:failure,env:prod}.as_count() >= 10` | P3 → Slack P0 only | No Data |
| 114033982 | cohort-evaluator-service relevant-event throughput dropped | `anomalies(sum:cohort.evaluator.user_processed{env:prod}.as_count(), 'agile', 3, direction='below', seasonality='weekly')` | P4 → Slack P0 only | OK |
| 116487423 | [prod] cohort-service traffic anomaly | `anomalies(sum:trace.http.request.hits{service:cohort-service,env:prod}.as_count(), 'agile', 3, below, weekly)` | → `#anomaly-alerts`, no paging | OK |
| 116492004 | [prod] cohort-service error-rate anomaly | `anomalies(errors/clamp_min(hits,10), 'agile', 3, above, weekly)` | → `#anomaly-alerts`, no paging | OK |
| 116487417 | [prod] cohort-evaluator-service traffic anomaly | as above, evaluator | → `#anomaly-alerts` | OK |
| 116491997 | [prod] cohort-evaluator-service error-rate anomaly | as above, evaluator | → `#anomaly-alerts` | OK |

**A "No Data" status is expected for six of these** — they watch counters that should be permanently zero (`rule_compile_failure`, `cache.refresh.failure`, `publish_events{outcome:failure}`, `bulk.operation{outcome:failed}`, `user_processed{outcome IN (eval_error,db_error)}`). All of them have `notify_no_data: false`, so No Data is silent, which is correct for a should-be-zero counter.

> ⚠️ **Gotcha:** monitor 114020513 watches `outcome IN (eval_error, db_error)` and sits at No Data — yet §13.7 records **754 `eval_error`** events over 30 days. That is ~25/day, i.e. ~0.17 per 10-minute window, comfortably below the threshold of 5, and the monitor evaluates on a sparse series that is frequently genuinely empty. The monitor is working as designed; do not "fix" the No Data.

> 🔥 **The gap:** monitors 116487423 / 116492004 (anomaly) and 106241864 / 106241865 (APM) all watch `trace.http.request`, which is **unsampled and complete**. Every other cohort monitor watches a **DogStatsD counter that under-reports by ~2×** (§13.10). The ratio-based ones (`empty_result / read.count`) are unaffected because both sides scale identically, but the **absolute-threshold ones are effectively twice as insensitive as their author intended**. In particular: monitor 114020513's threshold of 5 real errors behaves like a threshold of 10.

**Alert-by-alert response guide:** §15.6.

### 13.10 ⚠️ Read this before trusting any DogStatsD counter

> 🔄 **2026-12-21:** `ad5e7db` (#115, on `main` 2026-09-25) found that every EKS pod sent DogStatsD metrics to `localhost:8125`, where they were dropped. On 2026-09-01 EKS served part of the API traffic, so this may explain part of the ~2× under-count below (inferred). Measure the ratio again before you trust it.

This is the most important measurement caveat in the document.

**The observation.** Three independent checks, all over the same 30-day window:

| Custom counter | Value | Matching APM (unsampled) value | Ratio |
|---|---|---|---|
| `cohort.participation.write{source:manual}` | 1,300,236 | 1,588,601 + 1,012,401 = **2,601,002** upsert requests | **0.49990** |
| `cohort.read.count` | 24,053,795 | 44,828,026 + 44,223 + 3,172,324 (composite resolve also calls `GetUserCohorts`) = **48,044,573** | **0.50066** |
| `cohort.composite.surface.resolve.latency.count` | 1,699,552 | 3,172,324 | **0.53573** |

Meanwhile the evaluator's counters are **accurate**:

| Evaluator counter | Value | Matching APM value | Ratio |
|---|---|---|---|
| `cohort.evaluator.user_processed` (all outcomes) | 2,189,156 | `trace.cohort.evaluator.evaluate_user.hits` = **2,190,623** | **0.99933** |

**The distinguishing fact.** `cohort.read.count` carries **no per-instance tag at all**. Grouping it by `host`, by `task_arn` and by `pod_name` each returns a single `N/A` bucket holding the identical total (6,058,283 over 7 days in all three cases). Its indexed tags are only: `cluster_arn`, `ecs_cluster_name`, `env`, `platform`, `service`, `version`. Meanwhile cohort-service runs **2 ECS tasks + 2 EKS pods**, and cohort-evaluator runs **exactly 1 ECS task**.

**The hypothesis.** ❓ **Unverified.** Two (or more) instances emit the *same* metric with an *identical* tag set at the same timestamps; the backend keeps one value per (metric, tag-set, timestamp) rather than summing them, so N replicas collapse to 1 and the recorded count is ~1/N of reality. The evaluator, being a single instance, has no collision and reads true. The ratios (~0.50 for a 4-replica service — but note the split by `platform` shows ECS 15.7 M / non-ECS 8.3 M, i.e. ~2 replicas per platform group) are consistent with this.

**What this means in practice**

| Do | Don't |
|---|---|
| Use `cohort.*` counters for **ratios and trends** — `empty_result / read.count` is correct because both sides are affected identically | Quote `cohort.read.count` as the true number of reads |
| Use `trace.http.request.hits` and `trace.kafka.consume.hits` for **absolute volume** — they are unsampled and complete | Set an absolute-count alert threshold on a `cohort.*` counter without doubling it |
| Trust the **evaluator's** counters absolutely (1 instance, verified 99.93 % against APM) | Compare a `cohort.*` counter against an APM count and conclude something is broken |
| Trust the **timings** (`.median`, `.95percentile`) — a sampling gap changes the population, not the distribution | |

**Suggested fix.** Add a per-instance dimension to the DogStatsD client so replicas no longer collide — e.g. `statsd.WithTags([]string{"env:"+env, "instance:"+hostname})` at `internal/metrics/metrics.go:24`, or enable origin detection / `DD_ENTITY_ID` on the agent so it attaches the container tag itself. Until then, treat every `cohort.*` count as a **lower bound**. This belongs in §21 as the highest-priority open question.

### 13.11 What a normal Tuesday looks like — and what an incident looks like

**A normal Tuesday**

* Traffic climbs from ~6 rps at 00:00 UTC to a 25–40 rps plateau by 06:00, holds until ~18:00, decays overnight.
* p50 latency sits at 0.9–1.1 ms and p95 under 3 ms all day, dead flat — this service's latency does not care about its load at these volumes.
* Zero 5xx. Possibly one or two 4xx.
* Empty-result rate hovers at **0.6 %**, well under the 10 % alarm.
* Definition cache size: **86**, unchanged.
* Evaluator: ~3 messages/s consumed, ~0.85 evaluations/s, time lag under 1 second, offset lag 0–5.
* Beacon p95 around 69 ms (REST) and 46 ms (Pinot).
* One bulk operation every ~1.7 minutes, all COMPLETED, median 24 ms.
* Linter runs every minute, finds nothing.
* Both silent-failure counters flat at zero.

**What an incident looks like — four distinct shapes**

| Shape | What you see | What you do NOT see | First check |
|---|---|---|---|
| **Mass empty reads** (the worst one) | `cohort.read.empty_result / read.count` jumps from 0.6 % to double digits. Downstream services report "users lost their benefits". | **No 5xx. No latency change. No error-rate alert.** Every response is a healthy 200. | Monitor 114328357. Then §15.7. |
| **Stale catalogue** | `cohort.definition.cache.refresh.failure` goes non-zero. Cohorts created in the last hour don't appear. Evaluator uses stale ZEN rules. | No user-visible failure at all until the stale data diverges enough to matter. | Monitor 114326795. Then Postgres reader health. |
| **Evaluator stalled** | `trace.kafka.consume.hits` → 0. Consumer lag climbs linearly. Memberships freeze. | Reads keep working perfectly. The read path is entirely unaffected. | Monitor 113991116. Is the ECS task running? |
| **Evaluator alive but broken** | Consume throughput normal, but `user_processed{outcome:eval_error}` spikes and/or `user_processed` total collapses below its seasonal baseline. | The stall monitor stays green — the consumer is consuming. | Monitors 114020513 and 114033982. Then Beacon health. |

The common thread: **three of the four are invisible to conventional error-rate and latency alerting.** That is the entire reason the observability remediation work (`docs/operational-review-remediation-plan.md`) exists, and it is the single most important thing to internalise about operating this service.


### 13.12 Performance & Metrics — changes since 2026-09-01

Added 2026-12-21. Compares `6a159d7` (first edition) with `main` @ `79f738a`. Nothing changed in `migrations/`, `pkg/`, `internal/{database,cohort,composite,publisher}`, `configs/evaluator.json` or `go.mod`. So pool sizes, timeouts, retries, cache TTLs and rate limits are the same as in the first edition.

| Change | Effect | Status | Source |
|---|---|---|---|
| Bulk upload and bulk delete stop publishing to Kafka | Each 500-row batch does only the DB upsert and the progress UPDATE. The mutex is no longer released around a publish | Confirmed | `c52ef1e` (#127); `internal/participation/service.go:670-673` |
| Signup fan-out grew | A GB or AE `user.sign_up` resolves up to 9 cohort names, runs one multi-row `BatchUpdate` and publishes up to 9 events. Other countries resolve 1 name | Confirmed in code. No throughput figure in repo | `signup_processor.go:44-53`; `cohort_external_event_handler.go:235-283` |
| Archived or missing arm cohort | Not in the ACTIVE-only cache, so every signup does a DB `FindByName` for it and counts `cohort.definition.cache.miss` | Inferred from code | `internal/cohort/service.go:90-101` |
| DogStatsD address | Prefers `DD_DOGSTATSD_URL` (UDS), then `DD_AGENT_HOST:DD_DOGSTATSD_PORT` (default 8125), else no-op. Before the fix, EKS pods lost their custom metrics | Confirmed | `ad5e7db` (#115, 2026-09-25); `internal/metrics/metrics.go:29-42` |
| Prometheus endpoint | `GET /cohort-service/metrics`, unauthenticated: `http_requests_total`, `http_request_duration_seconds`, Go runtime metrics. The commit says VictoriaMetrics scrapes it on EKS. Only `configs/config.json` enables it | Confirmed in config. The route is registered in go-commons | `c075f26`; `configs/config.json:41-44` |
| `cohort.external_event.processed` meaning | `cohort_lookup_error` can follow a partial write. `skipped` also means "every group was inactive". A `user.sign_up` is never out of scope now, because `reminder_overlay` covers every country | Confirmed | `cohort_external_event_handler.go:176-213` |
| Datadog env in images | The API `Dockerfile` bakes no `DD_*`, and the EKS API workflow passes no `DD_VERSION`. The APM `version` tag and the API profiler depend on the pod spec | Files confirmed. Effect inferred | `b7230ab`; `Dockerfile` |
| Monitors and dashboards as code | No change since 2026-08-05. No file watches `external_event` or SQS | Confirmed | `observability/` |
| Tests | 341 test functions in 33 files (293 in 26 at the first edition). No load tests | Confirmed | `git grep '^func Test'` |

**Not found in repo (fill in by hand):** `user.sign_up` rate, `cohort.external_event.processed` by outcome, DLQ depth and per-arm assignment counts. EKS pod counts, CPU and memory limits and HPA min/max for both binaries (these replace the ECS rows in §5.1 and §13.6). Values from the new Prometheus endpoint. Whether the ~0.5 counter ratio in §13.10 still holds after the UDS fix. Bulk-upload duration after the publish removal.

---

## 14. Failure modes & resilience

### 14.1 Failure scenario table

| # | What fails | Blast radius | How it manifests to the user | How you detect it | Mitigation | Auto or manual |
|---|---|---|---|---|---|---|
| 1 | **Postgres reader down** | All reads (96 % of traffic) on all 4 instances | Every consumer gets a 500; the app falls back to defaults | `trace.http.request.errors` spike; monitor 106241864 pages | **None automatic.** No fallback to the writer once `read_host` is set. | **Manual** — repoint `POSTGRES_READ_HOST` at the writer and redeploy |
| 2 | **Postgres writer down** | All writes; the `_consistent` read; **health checks on every instance** | Admin writes 500. Reads still work — but `/health` fails, so the orchestrator may restart all four instances at once | `/health` 503; monitor 106241864 | Container restarts (which do not help) | Manual |
| 3 | **Postgres reader dies *after* boot** | All reads | 500s, unrestarted | Health check stays green (it pings the writer) — so **only the error-rate monitor catches this** | none | Manual |
| 4 | **Definition cache goes empty or badly stale on all instances** | **Every user gets `{"cohorts": []}` with HTTP 200** | Silent loss of every cohort-gated benefit, platform-wide | `cohort.read.empty_result / read.count` > 10 % → monitor 114328357 | Fail-static keeps the last good snapshot, so "empty" requires a restart against a broken DB | Manual |
| 5 | **Beacon down or slow** | Rule evaluation only. Reads unaffected. | Memberships stop updating; users don't gain/lose rule-based cohorts | `rule_evaluated{outcome:skipped_failed_source}`; `user_processed{outcome:eval_error}` → monitor 114020513; Beacon p95 on the dashboard | Circuit breaker (5 failures → 30 s open) + **D4: never deactivate on fetch failure** | **Automatic** — resumes when Beacon recovers |
| 6 | **Kafka (inbound) unreachable** | Rule evaluation stops entirely | Memberships freeze at their last value | `trace.kafka.consume.hits` = 0 → monitor 113991116 pages | Sarama reconnects automatically | Automatic |
| 7 | **Consumer-group rebalance** | Brief pause; buffered dedup entries for reassigned partitions are **lost** | A handful of users' evaluations skipped | INFO log `partitions revoked (dedup buffer entries … may be lost)` | Self-healing — Beacon re-emits on the next change | Automatic |
| 8 | **Kafka (outbound) unreachable** | Membership-change events only | Downstream consumers miss changes. **The DB stays correct.** | `publish_events{outcome:failure}` → monitor 114038893 (warning only) | Best-effort; no retry | Manual reconciliation from the DB if it matters |
| 9 | **S3 unreachable** | CSV bulk uploads ≥ 1,000 rows | Ops get a 500 or a `FAILED` operation | `bulk.operation{outcome:failed}` → monitor 114331616 | The object is kept on failure for debugging | Manual re-upload |
| 10 | **Bulk operation crashes mid-run** | Partial membership state — some rows written, some not | Half a campaign applied | Op stuck `IN_PROGRESS`; swept to `FAILED` on the next boot | `MarkStaleOperationsFailed(30m)` | Automatic detection, **manual re-run** (idempotent) |
| 11 | **Deploy during a long bulk upload** | The upload is killed after a 5-minute grace period | As above | Same | 5-min graceful shutdown wait | Manual re-run |
| 12 | **A ZEN rule fails to compile** | That one cohort, for every user | Nobody is added to or removed from it, indefinitely | `rule_compile_failure{cohort,reason}` → monitor 114532900, **P1** | The rest of the engine is unaffected — per-cohort isolation | Manual fix via the admin API; picked up in ≤ 60 s |
| 13 | **A stored `rule_expression` is corrupt JSON (composite)** | That one composite | It silently stops matching anyone | WARN log `skipping malformed composite rule` — ⚠️ **no metric** | Per-definition isolation; the request still succeeds | Manual |
| 14 | **A base cohort referenced by a composite is archived** | That composite's meaning silently flips | Users see the wrong variant on a surface | `composite.leaf.stale` + `composite.lint.stale_leaf` — ⚠️ **no monitor exists** | The archive guard (§10.7) prevents this for *enabled* composites | Automatic prevention, manual detection |
| 15 | **Poison Kafka message** | One message | Nothing | WARN log | Parse failures are acked and dropped — **a poison message can never block a partition** | Automatic |
| 16 | **Dedup buffer fills (50,000 users)** | Deduplication stops; Beacon load multiplies | Beacon may start failing → cascades into #5 | WARN log only — ⚠️ **no metric** | Overflow bypass keeps the pipeline moving | Manual |
| 17 | **Thundering herd on the read path** | Read latency; pool saturation | Slow app opens | `pgx.pool.acquire` p99 climbing; read p95 | Per-process rate limiter (1,000 rps × 4) | Automatic (rejects with 429) |
| 18 | **Duplicate users inside one bulk batch** | That 500-row batch fails entirely; > 10 % → whole op `FAILED` | Campaign not applied | `bulk.operation{outcome:failed}` → monitor 114331616 | none | Manual — de-duplicate and re-upload |
| 19 | **Two evaluator instances running** | Dedup window halves in effectiveness; Beacon load doubles | Higher Beacon latency | Beacon p95; `trace.kafka.consume.hits` by `task_arn` | Deployment convention only — **nothing enforces one instance** | Manual |
| 20 | **DogStatsD packet loss / series collision** | All `cohort.*` metrics under-report | Alerts fire late or not at all | The cross-check in §13.10 | none | Manual (§21) |

### 14.2 Degradation behaviour

The service degrades in a specific, deliberate order:

```mermaid
flowchart TD
    A["Full service"] --> B{"Beacon degraded?"}
    B -->|yes| B1["Rule-based memberships FREEZE at last value.<br/>Reads unaffected. Manual writes unaffected.<br/>NOTHING is deactivated — D4."]
    B -->|no| C{"Kafka inbound down?"}
    C -->|yes| C1["Rule evaluation STOPS.<br/>Everything else works."]
    C -->|no| D{"Kafka outbound down?"}
    D -->|yes| D1["DB stays correct.<br/>Event stream has gaps."]
    D -->|no| E{"Postgres writer down?"}
    E -->|yes| E1["Reads work. Writes 5xx.<br/>Health checks fail -> restart risk."]
    E -->|no| F{"Postgres reader down?"}
    F -->|yes| F1["READS FAIL. Worst case.<br/>No fallback."]
    F -->|no| G{"Definition cache stale?"}
    G -->|yes| G1["Serving last-good catalogue.<br/>Invisible except via the metric."]
    G -->|no| H["Healthy"]
```

**The design principle throughout is: prefer stale-but-present over absent.** Fail-static caching, never-deactivate-on-fetch-failure, keep-the-S3-object-on-failure, keep-deactivated-rows. The one place this principle is violated is the read-replica path, which has no fallback at all.

### 14.3 Bulkheads and isolation

| Bulkhead | What it isolates |
|---|---|
| **Two binaries** | A Beacon outage cannot add load to the read path; an API scale-out cannot trigger a Kafka rebalance |
| **Circuit breaker per source** | `beacon` failing does not stop `beacon_pinot` cohorts evaluating |
| **Per-cohort evaluation isolation** | One bad rule (compile error, ZEN error) skips that cohort only; the loop `continue`s |
| **Per-definition composite isolation** | One malformed `rule_expression` is logged and skipped; the request still returns the other composites |
| **Per-batch bulk isolation** | One failed or panicking batch does not abort the others; `recover()` at `internal/participation/service.go:635` |
| **Evaluation semaphore (50)** | A Beacon slowdown cannot spawn unbounded goroutines |
| **Bulk semaphore (4)** | A million-row upload cannot exhaust the writer pool |
| **Read/write pool split** | Bulk write pressure cannot starve the read path of connections |
| **Linter CAS guard** | A slow linter cannot pile up goroutines or delay a cache refresh |
| **`nil`-safe metrics client** | A metrics misconfiguration can never panic a request |

**Missing bulkheads:** there is no per-caller quota (one misbehaving consumer can consume the whole 1,000 rps budget), no bulkhead between the admin API and the public API (they share pools, process and goroutine budget), and no timeout on the *overall* evaluation of one user (only per-call timeouts).

### 14.4 Deploy-time failure modes

| Mode | Effect |
|---|---|
| Bad config (missing `kafka.enabled`) | **Evaluator exits at startup** — deliberate. `internal/evaluator/startup_validator.go:27-31`. |
| Missing rule columns | Evaluator exits with *"run migration 004"*. The API binary does **not** check and will fail every cache refresh silently instead. |
| Secrets Manager unreachable | Empty DB password → `logger.Fatal` → crash loop |
| SSM unreachable | Logged error, startup continues with baked defaults (observed in stage, §19.7) |
| Rolling deploy during a bulk upload | 5-minute grace, then the operation is killed (§14.1 #11) |
| Rolling deploy of one binary only | The two binaries share `internal/cohort`; a schema change deployed to one breaks the other's cache refresh **silently** |
| New instance with a cold cache | Impossible to serve empty — `NewService` loads synchronously before returning |

---

## 15. Operations & runbook

Written to be usable at 3 am. Commands are copy-pasteable; substitute the obvious placeholders.

### 15.1 Deploy and roll back

> 🔄 **Updated 2026-12-21:** ECS is retired. A push to `main` now runs 3 prod deploys: `deploy-cohort-service-eks-prod-london.yml` and `deploy-cohort-evaluator-service-eks-prod-london.yml` (both shared-lib `build.yaml`, rolled out by ArgoCD) and `deploy-cohort-ssfb-prod.yaml`. The ECS deploy and rollback commands below no longer apply. The EKS rollback path is defined outside this repo (k8s-manifests and ArgoCD).

**Deploy** is push-to-branch. There is no manual gate.

| Target | Trigger | Workflow | Mechanism |
|---|---|---|---|
| Prod ECS — API | push to `main` | `.github/workflows/deploy-prod-uk-new.yaml` | build → ECR → `aws ecs update-service --force-new-deployment` |
| Prod ECS — evaluator | push to `main` | `.github/workflows/cohort-evaluator-prod.yml` | same, cluster `vance-core-prod-london-01-backend-cluster`, service `…-cohort-evaluator-service-svc` |
| Prod EKS — API | push to `main` | `.github/workflows/deploy-cohort-service-eks-prod-london.yml` | delegates to `Vance-Club/shared-lib/.github/workflows/build.yaml@main` |
| Prod SSFB EKS | push to `main` | `.github/workflows/deploy-cohort-ssfb-prod.yaml` | ECR → ArgoCD kustomization bump in a separate repo |
| Stage ECS — API | push to `sandbox` | `deploy-stg-new.yaml` | `vance-core-stage-mumbai-01-…` |
| Stage ECS — evaluator | push to `sandbox` | `cohort-evaluator-stage.yml` | same |
| Stage SSFB EKS | push to `stage-env` or `sandbox` | `deploy-cohort-ssfb-stage.yaml` | ArgoCD |
| Ephemeral PR env | `workflow_dispatch` from Simba | `build-ephemeral.yaml` | builds `pr-<n>-<sha8>`, pushes to a supplied ECR URI |

> 🔥 **A single push to `main` triggers four production deployments simultaneously** — ECS API, ECS evaluator, EKS API, and SSFB EKS (a different company's cluster and AWS account). There is no ordering, no gating and no coordination between them.

**Roll back**

```bash
# ECS — redeploy a known-good image tag (tags are git SHAs)
aws ecs describe-task-definition \
  --task-definition vance-core-prod-london-01-cohort-service-svc \
  --region eu-west-2 --query 'taskDefinition.containerDefinitions[0].image'

# Register a task definition pointing at the previous SHA, then:
aws ecs update-service \
  --cluster vance-core-prod-london-01-backend-cluster \
  --service vance-core-prod-london-01-cohort-service-svc \
  --task-definition <previous-revision> \
  --region eu-west-2

# Or, if 'latest' still points at the old image, just force a new deployment:
aws ecs update-service --cluster vance-core-prod-london-01-backend-cluster \
  --service vance-core-prod-london-01-cohort-service-svc \
  --force-new-deployment --region eu-west-2
```

> ⚠️ **Gotcha:** the prod workflows push **both** `:$GITHUB_SHA` and `:latest`, and the running ECS task definition references `…/cohort-service:latest` (confirmed from a production span's `docker_image` tag). A `--force-new-deployment` therefore pulls whatever `latest` currently is — which after a bad deploy is the **bad** image. To actually roll back you must register a task definition pinned to the previous SHA, or re-push the old image as `latest`.

**Verify a deploy landed:** compare the `version` tag (git SHA) in APM:
```
sum:trace.http.request.hits{service:cohort-service,env:prod} by {version}.as_count()
```
Eight distinct versions ran in the last 30 days; the dominant one (`618b4b3f373651f7a32d8198758d8c6276c116e3`) served 34.5 M of 57.5 M requests. Release cadence is therefore roughly **one production deploy every 3–4 days**, with both binaries always moving together (identical SHAs in both series).

### 15.2 Health, scaling and draining

```bash
# Health
curl -sf https://<host>/cohort-service/api/v1/health   | jq .
curl -sf https://<host>/cohort-service/api/v1/ready    | jq .

# Scale ECS (API). NOTE: safe to scale — the read path is stateless.
aws ecs update-service --cluster vance-core-prod-london-01-backend-cluster \
  --service vance-core-prod-london-01-cohort-service-svc \
  --desired-count 4 --region eu-west-2

# Scale EKS
kubectl -n cohort-service scale deployment/cohort-service --replicas=4
```

> 🔥 **Do NOT scale the evaluator above 1 task.** The 5-second dedup buffer is per-process in-memory state. Two instances give two independent dedup windows and roughly double the Beacon fetch rate for the same user population. Scaling is also bounded above by the partition count of `notifications-mission-events`. If the evaluator is genuinely CPU-bound (it is not today — it is Beacon-bound), fix the bottleneck rather than scaling. See §19.4.

**Draining.** Both binaries handle `SIGTERM` gracefully:
* API: `go-commons` `service.HTTPService` stops accepting, drains in-flight requests within `max_post_shutdown_timeout_duration` (60 s), then `participationService.Shutdown()` waits up to **5 minutes** for async bulk operations, then force-cancels. `cohortService.Shutdown()` closes the cache ticker.
* Evaluator: consumer stops → SQS workers stop (blocking up to `wait_time_seconds` = 20 s per worker) → dedup buffer drains its pending entries → `close(dedupCh)` → evaluation loop finishes in-flight work.

### 15.3 Kill switches

| Switch | Where | Effect | How to flip |
|---|---|---|---|
| `KAFKA_CONSUMER_ENABLED=false` | evaluator env | Stops all rule evaluation. Reads and manual writes keep working. | SSM/env change + task restart |
| `EXTERNAL_EVENTS_SQS_ENABLED=false` | evaluator env | Stops signup-split assignment (already the prod state) | as above |
| `producer.enabled=false` | either binary | Stops publishing membership events (`NoopPublisher`) | config + restart |
| Scale the evaluator to 0 tasks | ECS | Same as `KAFKA_CONSUMER_ENABLED=false`, but instant | `aws ecs update-service --desired-count 0` |
| `PUT /composite-cohorts/:id/deactivate` | admin API | Turns off one composite immediately, no validation, no restart | HTTP call |
| `PUT /cohorts/:id/archive` | admin API | Hides one cohort and all its memberships within 60 s | HTTP call — **very high blast radius** |

There is **no kill switch for the read path** and no way to disable a single endpoint.

### 15.4 Common operational tasks

**Create a cohort**
```bash
curl -sX POST https://<host>/cohort-service/admin/api/v1/cohorts \
  -H "Authorization: Bearer $ADMIN_TOKEN" -H 'Content-Type: application/json' \
  -d '{"name":"PRIORITY_SUPPORT","description":"Priority support queue",
       "metadata":{"layer":"support","priority":"10"},"created_by":"you@aspora.com"}' | jq .
```

**Add one user**
```bash
curl -sX PUT "https://<host>/cohort-service/admin/api/v1/cohorts/by-name/PRIORITY_SUPPORT/participations/$USER_ID" \
  -H "Authorization: Bearer $ADMIN_TOKEN" -H 'Content-Type: application/json' -d '{}' | jq .
```

**Remove one user (keep the audit row)**
```bash
curl -sX PUT "https://<host>/cohort-service/admin/api/v1/cohorts/by-name/PRIORITY_SUPPORT/participations/$USER_ID" \
  -H "Authorization: Bearer $ADMIN_TOKEN" -H 'Content-Type: application/json' \
  -d '{"is_active": false}' | jq .
```

**Return a user to automation (destroys the audit row)**
```bash
curl -sX DELETE "https://<host>/cohort-service/admin/api/v1/cohorts/$COHORT_UUID/participations/$USER_ID" \
  -H "Authorization: Bearer $ADMIN_TOKEN" | jq .
```

**Bulk upload a CSV** — `user_id,action` header; `add` / `remove`. **De-duplicate first** (§10.4).
```bash
sort -u -t, -k1,1 members.csv > members.dedup.csv   # keep the header manually!

curl -sX POST "https://<host>/cohort-service/admin/api/v1/cohorts/$COHORT_UUID/bulk-upload" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -F "file=@members.dedup.csv" -F "initiated_by=you@aspora.com" | jq .
# → 202 {"operation_id":"…","status":"IN_PROGRESS","total_records":48500}
```

**Poll it**
```bash
watch -n5 "curl -s -H 'Authorization: Bearer $ADMIN_TOKEN' \
  https://<host>/cohort-service/admin/api/v1/operations/$OP_ID | jq '{status,processed_records,total_records,success_count,failure_count}'"
```

**List a cohort's members**
```bash
curl -s -H "Authorization: Bearer $ADMIN_TOKEN" \
  "https://<host>/cohort-service/admin/api/v1/cohorts/$COHORT_UUID/participations?page=1&page_size=500&is_active=true" | jq .
# page_size above 500 is silently clamped to 50 — see §10.14
```

**Force a definition-cache refresh:** there is no endpoint. Wait ≤ 60 s, or restart the instances.

### 15.5 Investigating a specific stuck record, end to end

**"User X should be in cohort Y but isn't."** Work down this list in order.

```bash
# 1. Is the cohort ACTIVE? (an archived cohort makes every membership invisible)
curl -s -H "Authorization: Bearer $ADMIN_TOKEN" \
  "https://<host>/cohort-service/admin/api/v1/cohorts?status=ACTIVE&page_size=100" \
  | jq '.cohorts[] | select(.name=="Y") | {id,name,status,enabled,rule_type,depends_on}'

# 2. What does the service think this user is in?
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://<host>/cohort-service/api/v1/users/$USER_ID/cohorts" | jq .

# 3. Read-after-write? Compare against the primary.
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://<host>/cohort-service/api/v1/users/$USER_ID/cohorts/_consistent" | jq .
#    Different results => replica lag. Same => not a lag problem.

# 4. Is there a row at all, and who owns it?
psql "$COHORT_DB_URL" -c "
  SELECT cd.name, cp.is_active, cp.source, cp.activated_at, cp.deactivated_at, cp.updated_at
  FROM cohort_participations cp JOIN cohort_definitions cd ON cd.id = cp.cohort_id
  WHERE cp.user_id = '$USER_ID' ORDER BY cd.name;"
```

Interpretation of step 4:

| What you see | What it means | Fix |
|---|---|---|
| No row for Y | The evaluator never wrote one | Go to step 5 |
| `is_active = false, source = MANUAL` | Someone manually removed them. **The rule engine will never re-add them.** | `DELETE` the row, then trigger an attribute change |
| `is_active = false, source = BULK_UPLOAD` | A bulk `remove` did this. Also permanent w.r.t. automation. | Same |
| `is_active = false, source = RULE_ENGINE` | The rule genuinely evaluated false | Step 5 |
| `is_active = true` but the API says no | The definition is `ARCHIVED`, or the cache is stale on the instance you hit | `GET /admin/api/v1/cohorts/<uuid>` and check `status` |

```bash
# 5. Is the cohort even reachable by the evaluator?
#    (a) is it enabled with a rule and a non-empty depends_on?
#    (b) is every depends_on attribute present in configs/evaluator.json attribute_mapping?
#    (c) is the table that produces it in attribute_mapping._tables?
```
In Datadog:
```
# Did the rule run at all for anyone in the last day?
sum:cohort.evaluator.rule_evaluated{env:prod,cohort:<lowercased_cohort_name>} by {outcome}.as_count()
```
* **No series at all** → the cohort is never *reached*. The problem is `depends_on` or `attribute_mapping`, not the rule.
* **Only `unmatched`** → the rule runs and says no. Check the attribute values in Beacon directly.
* **`skipped_failed_source`** → Beacon is failing for the source that supplies its attributes.
* **`error`** → the rule throws. Check the log `Evaluation failed for user … cohort …`.

```bash
# 6. Find the actual trace for that user's evaluation
#    Datadog APM span search:
#    service:cohort-evaluator-service env:prod operation_name:cohort.evaluator.evaluate_user @cohort.user_id:<USER_ID>
```

**"A bulk upload says FAILED."**
```bash
curl -s -H "Authorization: Bearer $ADMIN_TOKEN" \
  https://<host>/cohort-service/admin/api/v1/operations/$OP_ID | jq '.error_details, .failure_count, .total_records'
```
`"abandoned: operation was stale on service startup"` → the process died mid-run; re-run it.
`"batch at offset N failed: ERROR: ON CONFLICT DO UPDATE command cannot affect row a second time"` → **duplicate user ids in the input**; de-duplicate and re-run.
Anything else → a Postgres error; check DB health, then re-run (upserts are idempotent).

### 15.6 Alert-by-alert response guide

Each entry: what it means in plain English → what to do.

---
**114532900 — "Cohort evaluator rule failed to compile" (P1, pages)**
*A cohort's rule is broken, so that cohort is being skipped for **every** user until someone fixes it. Nobody is being added to or removed from it.*
1. Read `cohort` and `reason` off the alert tags.
2. `GET /admin/api/v1/cohorts/<uuid>` and inspect `rule_expression` / `rule_decision_table`.
3. `reason:compile_error` → the ZEN expression or table is malformed. Fix it with `PUT /admin/api/v1/cohorts/<uuid>`.
4. `reason:unknown_rule_type` → `rule_type` is neither `expression` nor `decision_table`.
5. The fix takes effect on the next cache refresh (≤ 60 s). Confirm the metric returns to zero.

---
**113991116 — "cohort-evaluator-service consumer stalled" (pages)**
*The evaluator has consumed zero Kafka messages in 10 minutes. Membership updates have stopped. Reads are unaffected.*
1. `aws ecs describe-services --cluster vance-core-prod-london-01-backend-cluster --services vance-core-prod-london-01-cohort-evaluator-service-svc --region eu-west-2` — is the task running? Any recent stops?
2. Check for OOM or a crash loop in the ECS event stream.
3. Check `KAFKA_CONSUMER_ENABLED` — if it was set to `false`, this monitor firing is *expected*.
4. Check broker reachability and whether the group is stuck rebalancing.
5. Confirm with `max:aws.kafka.estimated_time_lag{consumer_group:cohort-evaluator}` — climbing lag confirms a genuine stall rather than an idle topic.

---
**114020513 — "cohort-evaluator-service evaluations failing" (pages)**
*The consumer is alive and pulling messages, but the actual cohort work is failing. ≥ 5 failures in 10 minutes.*
1. Beacon first — `p95:trace.http.request{service:cohort-evaluator-service,env:prod} by {resource_name}` and the error counts on `get_beacon` / `post_beacon_pinot`.
2. If Beacon is fine, look for `db_error` specifically: `sum:cohort.evaluator.user_processed{env:prod,outcome:db_error}.as_count()`. Non-zero → Postgres writer problem.
3. Check the circuit breaker indirectly via `rule_evaluated{outcome:skipped_failed_source}`.
4. Find the failing user/cohort in the logs: `Evaluation failed for user … cohort …` or `Membership batch update failed for user …`.
5. **Remember the ~2× under-count (§13.10):** 5 counted failures means ~10 real ones.

---
**114328357 — "Cohort read returning empty (mass zero-cohort spike)" (pages)**
*More than 10 % of user-cohort reads returned zero cohorts. Baseline is 0.6 %. This is the only alert that catches a silent, all-200s outage where every user loses their benefits.*
1. Check monitor 114326795 (cache refresh) — an empty or badly stale definition cache is the most likely cause and makes every lookup return nil.
2. `avg:cohort.definition.cache.size{env:prod}` — should be **86**. A drop is the smoking gun.
3. Check for a mass archive: `GET /admin/api/v1/cohorts?status=ARCHIVED`.
4. Check for a recent deploy: `sum:trace.http.request.hits{service:cohort-service,env:prod} by {version}.as_count()` — did a new SHA appear right before the spike?
5. Check the evaluator — a mass deactivation would also raise empties.
6. **Escalate fast.** This alert means users are currently getting wrong pricing / missing rewards / disabled features.

---
**114326795 — "Cohort definition-cache refresh failing" (pages)**
*Refreshes from Postgres are failing. Both binaries keep serving the last-good snapshot, so definitions — and the evaluator's compiled rules — are silently going stale.*
1. Postgres **reader** health (`FindAllActive` runs on the read pool).
2. Recent schema/migration change — a missing column fails the definitions query. This exact failure has been seen before with a missing `rule_type` column.
3. Logs: `Failed to refresh definition cache`, escalating to `Cache refresh failed N consecutive times`.
4. Check the `service` tag — the metric is emitted by **both** binaries. If it's the evaluator, its ZEN rules are stale and memberships may be wrong until it recovers.

---
**114331616 — "Cohort bulk upload failing" (pages)**
*A bulk operation finished as FAILED — either > 10 % of rows failed, or it hit an early error.*
1. `GET /admin/api/v1/operations/<uuid>` for `error_details`.
2. `ON CONFLICT … a second time` → duplicate users in the input.
3. `abandoned: operation was stale on service startup` → the process died; just re-run.
4. Otherwise check Postgres writer health.
5. Re-run the upload once fixed — upserts are idempotent.

---
**114544144 — "Cohort evaluator consumer lag high" (Slack only)**
*The evaluator is more than 2 minutes behind (hourly average). Lag equals staleness: a user's data changed but their cohorts haven't caught up.*
1. Is it stalled or just slow? Check 113991116 and `trace.kafka.consume.hits`.
2. `p95:trace.cohort.evaluator.evaluate_user{env:prod}` — normal is 77 ms. If it's up, check Beacon p95 and Postgres.
3. Look for a partition imbalance or a rebalance storm.
4. Look for an input spike — a mass Beacon attribute update flooding the topic.
5. Scaling is bounded by partition count **and** by the single-instance dedup constraint (§19.4). Fix the downstream bottleneck instead.

---
**114038893 — "membership-change publish failures" (Slack, warning)**
*The DB is correct; downstream consumers are missing events.*
1. Kafka broker reachability and auth from the evaluator.
2. Logs for publish errors.
3. Confirm the DB writes landed (they should — publish is decoupled).
4. Downstream consumers can reconcile from `cohort_participations`.

---
**114033982 — "relevant-event throughput dropped" (Slack, warning, anomaly)**
*The consumer is alive but the stream of relevant events has dried up. Either the dedup buffer wedged, or Beacon stopped emitting.*
1. Check 113991116 first — if the consumer is also at zero, treat this as the stall.
2. Is Beacon still publishing `user_aggregate_updated`?
3. Evaluator logs for dedup-buffer warnings or rebalances.

---
**106241864 / 106241865 / 106268050 — APM error rate and latency (page)**
Standard Terraform-managed APM monitors. Error rate > 1 % with ≥ 5 errors over 5 min; p95 > 500 ms for three consecutive 5-minute windows. Given the baseline (6 5xx in 30 days, p95 2.54 ms), either firing means something dramatic. Start with Postgres.

---
**116487423 / 116492004 / 116487417 / 116491997 — anomaly monitors (`#anomaly-alerts`, no paging)**
Weekly-seasonality anomaly detection on traffic and error rate for both services. Heads-up only. A traffic-anomaly alert during a known deploy or a known upstream incident is noise; one at 03:00 on a Tuesday with no other signal is worth ten minutes of looking.

### 15.7 Useful queries

**Datadog — metrics**
```
# Is the read path healthy right now?
p95:trace.http.request{service:cohort-service,env:prod,resource_name:get_/cohort-service/api/v1/users/:user_id/cohorts} * 1000

# THE correctness signal
100 * (sum:cohort.read.empty_result{env:prod}.as_count() / sum:cohort.read.count{env:prod}.as_count())

# Catalogue size — should be 86
avg:cohort.definition.cache.size{env:prod}

# Both silent-failure counters (must be flat zero)
sum:cohort.definition.cache.refresh.failure{env:prod}.as_count()
sum:cohort.evaluator.rule_compile_failure{env:prod} by {cohort,reason}.as_count()

# Evaluator health, one line
sum:cohort.evaluator.user_processed{env:prod} by {outcome}.as_rate()

# Freshness
max:aws.kafka.estimated_time_lag{consumer_group:cohort-evaluator,topic:notifications-mission-events}

# Is a specific cohort's rule firing?
sum:cohort.evaluator.rule_evaluated{env:prod,cohort:has_first_transfer} by {outcome}.as_count()

# Which version is serving?
sum:trace.http.request.hits{service:cohort-service,env:prod} by {version}.as_count()

# Beacon health
p95:trace.http.request{service:cohort-evaluator-service,env:prod} by {resource_name} * 1000

# Pool pressure (climbing = saturation)
p99:trace.pgx.pool.acquire{service:cohort-service,env:prod} * 1000
```

**Datadog — APM span search**
```
service:cohort-service env:prod status:error
service:cohort-service env:prod resource_name:get_/cohort-service/api/v1/users/:user_id/cohorts @duration:>50000000
service:cohort-evaluator-service env:prod operation_name:cohort.evaluator.evaluate_user @cohort.outcome:eval_error
service:cohort-evaluator-service env:prod operation_name:cohort.evaluator.evaluate_user @cohort.user_id:<USER_ID>
service:cohort-service env:prod operation_name:pgx.query @db.instance:cohort_db
```

**SQL**
```sql
-- Catalogue overview
SELECT status, enabled, rule_type, count(*) FROM cohort_definitions GROUP BY 1,2,3 ORDER BY 1,2,3;

-- Membership mix (the gauge that does not exist as a metric)
SELECT source, is_active, count(*) FROM cohort_participations GROUP BY 1,2 ORDER BY 1,2;

-- Biggest cohorts
SELECT cd.name, count(*) AS active_members
FROM cohort_participations cp JOIN cohort_definitions cd ON cd.id = cp.cohort_id
WHERE cp.is_active GROUP BY 1 ORDER BY 2 DESC LIMIT 20;

-- Abandoned bulk operations
SELECT uuid, cohort_id, status, total_records, processed_records, started_at
FROM bulk_operations
WHERE status IN ('PENDING','IN_PROGRESS') AND started_at < NOW() - INTERVAL '30 minutes';

-- Composites referencing a base cohort (the archive-guard query, by hand)
SELECT d.composite_cohort_name, c.name AS category, d.enabled
FROM composite_cohort_definitions d JOIN composite_cohort_categories c ON c.id = d.category_id
WHERE d.rule_expression::text LIKE '%"PRIORITY\_SUPPORT"%' ESCAPE '\';

-- Stale leaves, by hand (what the linter does)
SELECT d.composite_cohort_name, d.rule_expression
FROM composite_cohort_definitions d WHERE d.enabled = TRUE;
-- then eyeball every has() leaf against:
SELECT name FROM cohort_definitions WHERE status = 'ACTIVE';

-- Users the rule engine cannot touch in a given cohort
SELECT count(*) FROM cohort_participations cp JOIN cohort_definitions cd ON cd.id = cp.cohort_id
WHERE cd.name = 'HAS_FIRST_TRANSFER' AND cp.source IN ('MANUAL','BULK_UPLOAD');
```


---

## 16. Security, privacy & compliance

### 16.1 Authentication and authorisation model

Covered in §8.2. The short version, restated because it matters:

* Service-to-service **shared bearer tokens** only. No mTLS, no JWT, no OAuth, no per-request signing.
* Two client maps exist (`auth.clients`, `auth.admin_clients`) but in production both contain the **same single client with the same token**. There is effectively one credential for the whole service, and it grants full read *and* write *and* archive.
* `auth.enabled: false` in `configs/shivalik-config.json` disables the middleware entirely for the SSFB deployment.
* No end-user authorisation. `user_id` is a path parameter; any authorised caller can read or modify any user.
* Health and readiness are deliberately unauthenticated.

### 16.2 Secrets management

| Secret | Source | Referenced as |
|---|---|---|
| Postgres password | AWS Secrets Manager, prefix `${AWS_SECRETS_MANAGER_NAME}` | `${POSTGRES_PASSWORD}` inside `database.dsn` |
| Beacon auth token | Secrets Manager | `${BEACON_AUTH_TOKEN}` |
| Service auth token | Secrets Manager | `${AUTH_SERVICE_TOKEN}` |
| Kafka SASL username/password | Secrets Manager | `kafka.sasl.username` / `.password`, `producer.sasl.*` |
| GitHub access for private Go modules and manifests | GitHub App `K8S_MANIFESTS_APP_ID` / `K8S_MANIFESTS_APP_PRIVATE_KEY` (🔄 replaced `PACKAGES_TOKEN` in #154) | build and deploy time |
| SSFB AWS keys | GitHub Actions secrets `SHIVALIK_*_AWS_ACCESS_KEY_ID` / `_SECRET` | deploy-time |
| SSFB ArgoCD access | GitHub App `SHIVALIK_ARGOCD_GITHUB_APP_ID` / `_PRIVATE_KEY` (🔄 replaced the ArgoCD PAT in #154) | deploy-time |

Loading is via `go-commons` `bootstrap.Initialize()`, which layers Secrets Manager and SSM providers under Viper and expands `${VAR}` in the JSON before parsing.

**No secret is committed to the repo.** Every occurrence is a `${…}` placeholder.

> ⚠️ **Gotcha:** the SSFB prod and stage workflows authenticate with **long-lived AWS access keys** (`aws-access-key-id` / `aws-secret-access-key`), while every vance-core workflow uses **OIDC role assumption**. The SSFB path is the weaker one and is the only place static AWS credentials appear.

> ⚠️ **Gotcha:** the Beacon token is sent as `Authorization: Bearer <token>` on every attribute fetch (`internal/evaluator/attribute_client.go:162-164`). The client deliberately unwraps `url.Error` before logging so the **URL — which contains the user id in a query parameter — never reaches the logs** (`:168-172`). Preserve that when touching the error paths.

### 16.3 PII inventory

| Column / field | Contains | Classification | Protection |
|---|---|---|---|
| `cohort_participations.user_id` | Internal user UUID | **Pseudonymous identifier.** Not a name, email or phone — but it joins to everything about that person elsewhere. | At rest: whatever the shared RDS instance provides (❓ unverified). In transit: TLS to Postgres depends on `sslmode` in the DSN — `configs/shivalik-config.json` parameterises it as `${DB_SSLMODE}`; `configs/config.json` **does not set `sslmode` at all**, so it defaults to libpq's `prefer` (encrypt if the server offers it, silently fall back to plaintext otherwise). |
| `cohort_definitions.name` | e.g. `NRI_SHIVALIK_ONBOARDING`, `PRIORITY_SUPPORT` | **Inferential about a user** once joined to a participation row — reveals nationality-adjacent, financial-product and support-tier facts. | Same as above |
| `cohort_definitions.created_by` / `updated_by`, `bulk_operations.initiated_by` | Staff email addresses in practice | **Staff PII.** Free-text, unvalidated. | None |
| `cohort_participations.metadata` | Free-form. Nothing stops a caller writing PII into it. | **Unbounded risk** | Only length limits (50/500) |
| APM span tag `cohort.user_id` | User UUID | Pseudonymous | Datadog retention |
| Log line `cohort external event %s: user=%s memberships=[…]` | User UUID + cohort names | Pseudonymous + inferential | Log retention |
| Log line `publishing … user=%s cohorts=[…]` | Same | Same | Same |
| Kafka `cohort.membership_changed` payload | `user_id` + `cohort_name` | Pseudonymous + inferential | Topic ACLs |
| Beacon request query string | `user_id` | Pseudonymous | **Never logged** — deliberate (`attribute_client.go:168-172`) |
| Signup SQS payload | Carries phone and email in the source DTO | **Direct PII** | **Deliberately not decoded** (`signup_processor.go:15-18`) |

**What the service does NOT hold:** no names, no emails, no phone numbers, no addresses, no card or account numbers, no amounts. `total_spent` and friends are *read* during evaluation and discarded — they are never persisted by this service.

### 16.4 Encryption

| Channel | Status |
|---|---|
| Client → cohort-service | ❓ **Unverified.** TLS terminates at the ALB / ingress; nothing in this repo configures it. The Go server listens plain HTTP on 8080. |
| cohort-service → Postgres | `sslmode` is unset in `configs/config.json` → libpq default `prefer` → **encrypted only if the server insists**. `configs/shivalik-config.json` parameterises it as `${DB_SSLMODE}`. `internal/database/postgres.go:41-51` explicitly handles the `sslmode=prefer` fallback list, confirming `prefer` is in play. |
| cohort-evaluator → Beacon | Depends on `${BEACON_API_URL}` scheme. The default in code is `http://localhost:8081`. ❓ Unverified for prod. |
| → Kafka | `tls.enabled: false` in both `configs/config.json` and `configs/evaluator.json`; `true` in `configs/shivalik-config.json` for the producer. |
| → S3 | HTTPS, AWS SDK default |
| At rest — Postgres | ❓ Unverified — shared RDS instance, platform-owned |
| At rest — S3 | ❓ Unverified — no `ServerSideEncryption` is set on `PutObject` (`internal/storage/s3.go:42-47`), so it relies on the bucket's default encryption policy |

> 🔥 **Incident risk:** `sslmode` being unset means a Postgres connection *may* be plaintext across the VPC and nothing will tell you. Setting `?sslmode=require` in the DSN is a one-line change and should be verified against the RDS parameter group. See §21.

### 16.5 Data retention and deletion

**There is none.** Concretely:

* Deactivated participations are kept forever.
* Completed and failed `bulk_operations` rows, including their `error_details` JSONB, are kept forever.
* Archived cohort definitions are kept forever.
* There is no scheduled cleanup job, no TTL, and no partitioning.
* The only deletion path in the entire service is `DELETE /admin/api/v1/cohorts/:cohort_id/participations/:user_id` — one user, one cohort, by hand.

**Right-to-erasure implications.** If a user exercises a deletion right, someone must find every `cohort_participations` row for that `user_id` and delete each one individually through the API, or by direct SQL. There is no bulk-delete-by-user endpoint and no documented process. ❓ **Unverified** whether an upstream orchestrator handles this — it is worth confirming, because the rows are pseudonymous but joinable.

**S3:** bulk-upload CSVs are deleted on success and **deliberately retained on failure** (`internal/participation/service.go:544-549`). Those CSVs are lists of user ids. ❓ **Unverified** whether the bucket has a lifecycle policy; if not, failed-upload CSVs accumulate indefinitely.

### 16.6 Audit logging

Weak, and worth knowing precisely how weak:

| What is recorded | Where |
|---|---|
| Who created / last-updated a definition | `created_by`, `updated_by` — free text, caller-supplied, unvalidated |
| Who initiated a bulk operation | `bulk_operations.initiated_by` — same |
| Which mechanism wrote a membership | `cohort_participations.source` |
| When a membership changed state | `activated_at`, `deactivated_at`, `updated_at` |

| What is **not** recorded |
|---|
| Which API client made a call (the auth middleware does not log or tag the client name) |
| Who deleted a participation — `DELETE` takes no `deleted_by` and leaves no trace at all |
| The previous value of anything — there is no history table |
| Who added or removed a single user (`PUT /participations/…` takes no `updated_by`) |
| Any archive/activate action beyond `updated_by` on the row itself |

> 🔥 **Incident risk:** a hard `DELETE` of a participation is **completely untraceable**. No row, no event, no log, no metric. If someone deletes 10,000 participations, the only evidence is the absence of rows and a step change in read volume.

### 16.7 Regulatory constraints

Nothing in the repo names a specific regulation for cohort data. The **inferential** nature of cohort names (nationality-adjacent, product-holding, support tier) is the main consideration: a `user_id → cohort_name` pair is a statement about a person.

The SSFB/Shivalik deployment is a separate legal entity's infrastructure. Data does not cross between it and vance-core — separate accounts, clusters, databases and ECR repositories. That isolation is the compliance boundary, and it is enforced only by deployment topology, not by anything in the code.

### 16.8 Security rules a contributor must not break

1. **Never log the Beacon request URL.** It carries the user id. Unwrap `url.Error` before logging (`attribute_client.go:168-172`).
2. **Never decode phone or email in `signupPayload`.** That path applies no masking (`signup_processor.go:15-18`).
3. **Never build SQL by concatenating user input.** The two places that concatenate (`cohort.Repository.Update`, `composite.Repository.UpdateDefinition`) build only *placeholder positions*; every value is a bound parameter.
4. **Keep the Pinot UUID guard.** `internal/evaluator/attribute_client.go:192-195` validates `user_id` as a UUID before substituting it into a SQL template. That template substitution is **string interpolation into SQL** — the regex is the only thing preventing injection into Pinot. Do not relax it, and do not add another `{{…}}` placeholder without an equivalent guard.
5. **Keep `escapeLikeWildcards` on every LIKE pattern** built from a cohort name (`composite/repo.go:93`). Without it the archive guard both false-matches and can be defeated.
6. **Never remove the `MANUAL`/`BULK_UPLOAD` guard** from the evaluator's upsert. It is a safety control, not an optimisation.
7. **Do not add response fields that echo request input unfiltered.** The security headers set `Content-Security-Policy: default-src 'none'`, but the real protection is that this API returns only known-shape JSON.
8. **Do not enable `auth.enabled: false` outside the SSFB config**, and treat that config as a known exception, not a template.

---

## 17. Environments, config & deployment

### 17.1 Environments

| Environment | AWS account | Region | Runtime | DD env tag | Notes |
|---|---|---|---|---|---|
| **Local** | — | — | `docker-compose` (Postgres 16 + API binary) | unset (metrics no-op) | Only migration 001 auto-applies |
| **Stage (vance-core)** | 878097483768 | `ap-south-1` (Mumbai) | ECS `vance-core-stage-mumbai-01-*` **and** EKS | `stage` | ⚠️ **No cohort telemetry reaches this Datadog org** — `cohort.read.count{env:stage}` and `trace.http.request{service:cohort-service,env:stage}` both return no data over 30 days |
| **Prod (vance-core)** | 383313560245 | `eu-west-2` (London) | 🔄 EKS only (API and evaluator). ECS is retired. On 2026-09-01: ECS (2 API tasks + 1 evaluator task) **and** EKS (2 API pods) | `prod` | The subject of this document |
| **SSFB stage** | Shivalik's account | `ap-south-1` | EKS via ArgoCD | ❓ | `configs/shivalik-config.json`, **auth disabled** |
| **SSFB prod** | Shivalik's account | `ap-south-1` | EKS via ArgoCD | ❓ | Same config, ECR repo `aspora-prod-cohort-svc` |
| **Ephemeral PR** | supplied by Simba | derived from the ECR URI | ECS/EKS | ❓ | `build-ephemeral.yaml`, tag `pr-<n>-<sha8>` |

> 🔄 **Resolved by 2026-12-21:** ECS is retired. The ECS workflows were deleted (#154, AS-12186), and `README.md:529` says "The ECS backend clusters these services used to run on no longer exist." Both binaries run on EKS only. *First edition (2026-09-01):* cohort-service ran on ECS Fargate and EKS at the same time in production, and both served live traffic (34.6 M requests tagged `platform:ecs` and 22.9 M untagged over 30 days).

**Config differences that actually matter**

| Setting | `config.json` (vance-core) | `shivalik-config.json` (SSFB) |
|---|---|---|
| `providers` | Secrets Manager + SSM (`/vance-core/stage/mumbai/01/service/configs/cohort-service`) | **empty** — pure env vars |
| `auth.enabled` | `true` | **`false`** |
| `database.dsn` | fixed port 5432, database `cohort_db`, **no `sslmode`** | `${POSTGRES_PORT}`, `${POSTGRES_DB}`, `sslmode=${DB_SSLMODE}` |
| `producer.tls.enabled` | `false` | **`true`** |
| Everything else | identical | identical |

> ⚠️ **Gotcha:** `configs/config.json` hardcodes the SSM prefix to the **stage Mumbai** path (`/vance-core/stage/mumbai/01/service/configs/cohort-service`) even though the same file is baked into the **production London** image. Either prod overrides it via an env var not visible in this repo, or the prod SSM provider is silently fetching from a path that doesn't exist and falling back to defaults. The evaluator does it correctly, using `${AWS_CONFIGS_PATH}`. ❓ **Unverified — worth checking.**

### 17.2 Configuration reference

**`cohort-service`** — loaded by `internal/config/application_config.go`

| Key | Env var | Default (code) | Value (config.json) | Meaning | Blast radius of changing it |
|---|---|---|---|---|---|
| `service.name` | — | `cohort-service` | `cohort-service` | Service identity | Low |
| `service.port` | — | `8080` | `8080` | Listen port | Restart |
| `service.environment` | — | `development` | — | Informational | Low |
| `database.dsn` | `${POSTGRES_USER}`, `${POSTGRES_PASSWORD}`, `${POSTGRES_HOST}` | `postgresql://postgres:postgres@localhost:5432/cohort_service` | `…@${POSTGRES_HOST}:5432/cohort_db` | Writer connection | **Total** — wrong value = crash loop |
| `database.read_host` | `${POSTGRES_READ_HOST}` | `""` | `${POSTGRES_READ_HOST}` | Replica host, or `host:port` | **High** — empty means reads use the writer; wrong means boot fails |
| `database.max_open_connections` | — | 25 | 25 | Writer pool `MaxConns` | Medium |
| `database.max_idle_connections` | — | 10 | 10 | Writer pool **`MinConns`** (misleading name) | Medium |
| `database.conn_max_lifetime_duration` | — | 5m | 5m | Writer conn lifetime | Low |
| `database.read_max_open_connections` | — | inherit | 10 | Reader `MaxConns` | **High** — too low throttles the hot path |
| `database.read_max_idle_connections` | — | inherit | 2 | Reader `MinConns` | Low |
| `database.read_conn_max_lifetime_duration` | — | inherit | 30m | Reader conn lifetime | Low |
| `bulk_operations.batch_size` | — | 500 | 500 | Rows per multi-row INSERT | Medium — larger = fewer statements, longer locks |
| `bulk_operations.max_concurrent_batches` | — | 4 | 4 | Fan-out semaphore | **High** — raising it can exhaust the writer pool |
| `bulk_operations.max_bulk_upload_records` | — | 1,000,000 | 1,000,000 | Hard cap | Low |
| `bulk_operations.failure_threshold_percent` | — | 10 | 10 | COMPLETED vs FAILED | Medium |
| `cache.definition_refresh_interval` | — | 60s | 60s | Catalogue reload + linter cadence | **High** — also the propagation delay for every definition change |
| `s3.bucket` | `${s3_bucket_name}` | `""` | `${s3_bucket_name}` | Bulk CSV bucket | **High** — empty disables async CSV |
| `s3.region` | `${S3_REGION}` | `ap-south-1` | `${S3_REGION}` | | Medium |
| `s3.prefix` | — | `bulk-uploads` | `bulk-uploads` | Key prefix | Low |
| `producer.enabled` | — | `false` | `true` | Publish membership events | Medium — off means downstream sees nothing |
| `producer.bootstrap_servers` | `${KAFKA_BOOTSTRAP_SERVERS}` | `localhost:9092` | `${KAFKA_BOOTSTRAP_SERVERS}` | | Medium |
| `producer.topic` | `${KAFKA_DEFAULT_TOPIC}` | `cohort-membership-events` | `${KAFKA_DEFAULT_TOPIC}` | | Medium |
| `producer.sasl.*`, `producer.tls.enabled` | — | disabled | disabled (TLS `true` in SSFB) | | Medium |
| `auth.enabled` | — | — | `true` | Auth middleware | **Total** |
| `auth.clients`, `auth.admin_clients` | `${AUTH_SERVICE_TOKEN}` | — | one client each | Bearer tokens | **Total** |
| `gin.health_check_path` | — | — | `/cohort-service/actuator/health` | go-commons health route | Low |
| `logger.log_level` | — | — | `info` | | Low |
| `otel.*` | — | — | enabled, `localhost:4317` | OpenTelemetry export — **coexists with the Datadog tracer** | ❓ see §19.9 |

**`cohort-evaluator`** — loaded by `internal/evaluator/config.go`

| Key | Env var | Default | Value (evaluator.json) | Meaning | Blast radius |
|---|---|---|---|---|---|
| `kafka.enabled` | `${KAFKA_CONSUMER_ENABLED}` | `false` | `${KAFKA_CONSUMER_ENABLED}` | Consumer on/off. **Must be explicitly set or startup fails.** | **Total** |
| `kafka.bootstrap_servers` | `${KAFKA_BOOTSTRAP_SERVERS}` | `localhost:9092` | env | Analytics brokers (consume) | Total |
| `kafka.topic` | — | `notifications-mission-events` | same | | Total |
| `kafka.consumer_group` | — | `cohort-evaluator` | same | **Changing it resets to `OffsetNewest` and loses all history** | **Total** |
| `kafka.event_names` | — | `["user_aggregate_updated"]` | same | Allow-list; empty = accept all | High |
| `kafka.sasl.*`, `kafka.tls.enabled` | — | disabled | disabled | | Medium |
| `external_events_sqs.enabled` | `${EXTERNAL_EVENTS_SQS_ENABLED}` | `false` | env | SQS consumer on/off | High |
| `external_events_sqs.queue_url` | `${EXTERNAL_EVENTS_SQS_QUEUE_URL}` | `""` | env | | High |
| `external_events_sqs.region` | `${EXTERNAL_EVENTS_SQS_REGION}` | `""` (SDK default) | env | | Medium |
| `external_events_sqs.concurrency` | — | 2 | 2 | Workers | Medium |
| `external_events_sqs.max_num_of_messages_per_receive` | — | 10 | 10 | | Low |
| `external_events_sqs.wait_time_seconds` | — | 20 | 20 | Long poll; also the shutdown delay per worker | Low |
| `producer.bootstrap_servers` | `${COMMONS_KAFKA_BOOTSTRAP_SERVERS}` | falls back to `kafka.bootstrap_servers` | env | **Commons** brokers (produce) — deliberately different from the consume brokers | High |
| `producer.topic` | `${COMMONS_KAFKA_TOPIC}` | `cohort-membership-events` | env | | High |
| `evaluator.dedup_window` | — | 5s | 5s | Per-user coalescing window | **High** — also the max staleness floor |
| `evaluator.max_buffer_size` | — | 50,000 | 50,000 | Users buffered before dedup is bypassed | High |
| `evaluator.definition_refresh_interval` | — | 60s | 60s | Catalogue + ZEN recompile cadence | High |
| `evaluator.attribute_cache_ttl` | — | 15s | 15s | Beacon response TTL | Medium |
| `evaluator.attribute_cache_max_size` | — | 100,000 | 100,000 | LRU cap | Medium |
| `evaluator.max_concurrent_evaluations` | — | 50 | 50 | Semaphore; caps concurrent Beacon load | **High** |
| `attribute_sources._names` | — | `["beacon"]` | `["beacon","beacon_pinot"]` | Which source blocks to load | High |
| `attribute_sources.<n>.base_url` | `${BEACON_API_URL}` | `http://localhost:8081` | env | | Total for that source |
| `attribute_sources.<n>.endpoint` | — | `/beacon-service/api/v1/user/attributes` | `/…/attributes` and `/…/query` | | Total |
| `attribute_sources.<n>.auth_token` | `${BEACON_AUTH_TOKEN}` | `""` | env | | Total |
| `attribute_sources.<n>.timeout` | — | 5s | 5s | | High |
| `attribute_sources.<n>.retry_count` | — | 1 | 1 (REST) / 2 (Pinot) | Retries **after** the first attempt | Medium |
| `attribute_sources.<n>.retry_backoff` | — | 500ms | 500ms / 200ms | | Low |
| `attribute_sources.<n>.request_format` | — | `query_params` | `query_params` / `pinot_query` | Dispatch mode | Total |
| `attribute_sources.<n>.queries.*` | — | — | `has_first_transfer` | Pinot SQL + reduce (`exists`/`count`/`scalar`) | Total for that attribute |
| `attribute_mapping._tables` | — | 4 defaults | 9 entries | Which tables trigger evaluation | **High** |
| `attribute_mapping.<t>.source` | — | `beacon` | per entry | | High |
| `attribute_mapping.<t>.attributes` | — | — | per entry | Attribute names this table produces | High |
| `attribute_mapping.<t>.trigger_tables` | — | none | `orders_pinot → ["orders"]` | Fire on other tables' names | High |
| `database.*` | as above | 10/5/5m | 10/5/5m | Both pools use the same numbers | High |

**Datadog environment variables** (set in both Dockerfiles): `DD_SERVICE`, `DD_VERSION` (git SHA, injected at build), `DD_ENV`, `DD_AGENT_HOST` (default `localhost`), `DD_TRACE_AGENT_PORT=8126`, `DD_DOGSTATSD_PORT=8125`, `DD_LOGS_INJECTION=true`, `DD_TRACE_ENABLED=true`, `DD_RUNTIME_METRICS_ENABLED=true`, `DD_PROFILING_ENABLED=true`. The API binary additionally honours `DD_TRACE_AGENT_URL` (§12.6).

### 17.3 CI/CD pipeline

> 🔄 **Updated 2026-12-21:** the ECS workflows in the diagram below are deleted. On push to `main`, prod deploys through `deploy-cohort-service-eks-prod-london.yml` and `deploy-cohort-evaluator-service-eks-prod-london.yml` (shared-lib `build.yaml`, `go_version: "1.25"`, evaluator with `cgo_enabled: "1"`) and `deploy-cohort-ssfb-prod.yaml`. Stage EKS workflows exist only on `sandbox`. Runners are `infra-arc-runner-amd64`. The API image is `golden-base-images/go-runtime:1.26` (distroless, nonroot UID 65532, no shell). The evaluator image is `go-runtime:1.26-cgo` from `Dockerfile-evaluator-new` (`Dockerfile.evaluator` is deleted). It copies in `/bin/true` for the exec probes. Both Dockerfiles copy a binary built on the runner. `go.mod` is `go 1.25.0`. There is still no `go test` step.

```mermaid
flowchart TD
    PR["Pull request"] -->|workflow_dispatch from Simba| EPH["build-ephemeral.yaml<br/>go build → docker → ECR pr-N-sha8"]
    PR --> MERGE{"merge target"}

    MERGE -->|sandbox| S1["deploy-stg-new.yaml<br/>ECS stage API"]
    MERGE -->|sandbox| S2["cohort-evaluator-stage.yml<br/>ECS stage evaluator"]
    MERGE -->|sandbox or stage-env| S3["deploy-cohort-ssfb-stage.yaml<br/>SSFB EKS via ArgoCD"]

    MERGE -->|main| P1["deploy-prod-uk-new.yaml<br/>ECS prod API"]
    MERGE -->|main| P2["cohort-evaluator-prod.yml<br/>ECS prod evaluator"]
    MERGE -->|main| P3["deploy-cohort-service-eks-prod-london.yml<br/>shared-lib build.yaml → EKS"]
    MERGE -->|main| P4["deploy-cohort-ssfb-prod.yaml<br/>SSFB EKS via ArgoCD"]

    P1 --> ECS1["aws ecs update-service --force-new-deployment"]
    P2 --> ECS2["aws ecs update-service --force-new-deployment"]
    P4 --> ARGO["update-argo-image-ssfb-prod.sh<br/>+ SBOM / Trivy / CBOM artifacts"]

    ECS1 --> SLACK["Slack notification"]
    ECS2 --> SLACK
```

> 🔥 **There is no test step in any deployment workflow.** No `go test`, no `golangci-lint`, no build gate beyond the compile. `make test` and `make lint` exist and are never invoked by CI. 293 unit tests exist and nothing runs them automatically.

> ⚠️ **Gotcha:** three different Go versions across the build paths — `1.24` in the ECS workflows, `1.25` in `Dockerfile.evaluator`, `1.23` in the EKS `shared-lib` call — against `go 1.25.0` in `go.mod`. A `go.mod` directive above the toolchain version is a build failure waiting to happen on the 1.23 path.

> ⚠️ **Gotcha:** the API `Dockerfile` is **single-stage** and just `COPY cohort-service .` — it expects CI to have built the binary already. Running `docker build .` locally without first running `make docker-build` produces an image with no binary. `Dockerfile.evaluator` is multi-stage and self-contained.

### 17.4 Migration ordering rules

See §7.9. The rules restated for deployment:

1. Apply the migration **before** deploying code that reads the new column.
2. Deploy **both binaries** — they share `internal/cohort` and its column list.
3. Never run `002` against a live database.
4. Index changes on `cohort_participations` must be `CONCURRENTLY`.
5. There is no migration runner and no applied-migrations table — keep a record somewhere outside the repo.

---

## 18. Testing

### 18.1 Layout and volume

**341 test functions** across 33 files (🔄 2026-12-21; 293 in 26 files at the first edition, which the per-file table below still shows). All unit tests; **no integration tests, no contract tests, no load tests** are present in the repo (`docs/cohort-evaluator-trd.md:1441-1461` describes both, as a plan).

| Package | File | Tests | What it covers |
|---|---|---|---|
| `composite` | `service_test.go` | 37 | CRUD, resolve, leaf validation, activate/deactivate, archive guard |
| `participation` | `service_test.go` | 37 | Read path, upsert, the whole bulk pipeline, publish |
| `cohort` | `service_test.go` | 28 | Cache, validation, rule fields, archive semantics |
| `participation` | `controller_test.go` | 20 | HTTP status mapping, query-param parsing |
| `composite` | `controller_test.go` | 18 | Status mapping |
| `evaluator` | `evaluation_loop_test.go` | 18 | Attribute resolution, cohort matching, context building |
| `evaluator` | `attribute_client_test.go` | 18 | Retry, circuit breaker, Pinot reduce, response parsing |
| `composite` | `surface_service_test.go` | 15 | Ranked resolve, guardrails, scoping |
| `cohort` | `controller_test.go` | 14 | Status mapping, archive 409 shape |
| `evaluator` | `zen_evaluator_test.go` | 10 | Compile, evaluate, result extraction |
| `composite` | `surface_controller_test.go` | 9 | |
| `evaluator` | `dedup_buffer_test.go` | 8 | Window, merge, overflow, shutdown drain |
| `evaluator` | `signup_split_test.go` | 8 | **Range-table tiling** — the only guard against an unmapped bucket |
| `evaluator` | `signup_processor_test.go` | 7 | Country gate, payload decode, arm selection |
| `composite` | `evaluator_test.go` | 7 | Boolean tree evaluation and structural validation |
| `participation` | `batch_reader_test.go` | 6 | CSV streaming, header validation, line counting |
| `evaluator` | `cohort_external_event_handler_test.go` | 6 | Dispatch, validation, DLQ contract |
| `composite` | `linter_test.go` | 5 | Stale-leaf detection |
| `evaluator` | `consumer_test.go` | 4 | Event normalisation, allow-list |
| `evaluator` | `membership_updater_test.go` | 4 | **Batch upsert SQL shape** |
| `config`, `database`, `router`, `metrics`, `composite/repo`, `evaluator/external_events_config` | | 3+3+3+2+1+2 | |

### 18.2 How to run

```bash
make test                 # go test ./...
make test-verbose         # go test -v ./...
make test-coverage        # coverage summary to stdout
make test-coverage-html   # writes coverage.html
make lint                 # golangci-lint run ./...  (requires golangci-lint installed)
```

No database, no Kafka, no Beacon and no AWS credentials are needed — every external dependency is behind an interface with an in-memory fake.

### 18.3 Running the service locally

```bash
# 1. Postgres 16 with migration 001 auto-applied
make docker-up

# 2. Apply the rest by hand
psql postgresql://postgres:postgres@localhost:5432/cohort_db -f migrations/002_uuid_and_fk_migration.sql
psql postgresql://postgres:postgres@localhost:5432/cohort_db -f migrations/003_add_cohort_id_index.sql
psql postgresql://postgres:postgres@localhost:5432/cohort_db -f migrations/004_add_rule_columns.sql
psql postgresql://postgres:postgres@localhost:5432/cohort_db -f migrations/005_create_composite_cohort_tables.sql
psql postgresql://postgres:postgres@localhost:5432/cohort_db -f migrations/006_create_surface_prioritization_tables.sql
# ⚠️ AND the missing 007: composite_cohort_definitions.sub_category — see §7.3
psql postgresql://postgres:postgres@localhost:5432/cohort_db \
  -c "ALTER TABLE composite_cohort_definitions ADD COLUMN IF NOT EXISTS sub_category VARCHAR(100);"

# 3. Run the API binary
make run
# or with local overrides layered on top of the base config
make run-local     # CONFIG_PATH=configs/config.json,configs/config_local.json
```

**Dependency stubs for local work**

| Dependency | Local behaviour |
|---|---|
| Datadog agent | Not needed. `metrics.New("")` returns a no-op client; the tracer buffers and drops. |
| S3 | Leave `s3.bucket` empty — bulk uploads under 1,000 rows still work. |
| Kafka | Leave `producer.enabled` false → `NoopPublisher`. |
| Auth | Set `auth.enabled: false` in a local override file. |
| Read replica | Leave `database.read_host` empty → reads use the writer pool. |
| Beacon | Only the evaluator needs it. **Run only the API binary for API work.** |

Fixtures: `test-csv/test_users.csv` and `test-csv/test_users_1m.csv` exercise the sync and async bulk paths.

### 18.4 What is well covered and what isn't

| Well covered | Thinly or not covered |
|---|---|
| The batch-upsert SQL shape (`membership_updater_test.go`) | **Anything touching a real database.** All repo tests are interface fakes; the actual SQL is never executed against Postgres. |
| The signup-split range table tiling every bucket exactly once | **The Postgres `ON CONFLICT` semantics** — the `activated_at`/`deactivated_at` `CASE` ladders are asserted only as query *strings* |
| Bulk pipeline concurrency, failure threshold, panic recovery | **The duplicate-user-in-batch failure** (§10.4) — no test reproduces it |
| Dedup buffer window, merge, overflow, shutdown | **Multi-instance behaviour** — dedup correctness under 2 instances |
| Circuit breaker, retry, permanent-error bypass | **Real Beacon contract** — no contract test, no schema validation |
| Composite boolean evaluation and structural validation | **Migration correctness** — nothing applies or verifies migrations |
| HTTP status mapping for every sentinel error | **The router's radix-tree ordering** (`_consistent` vs `:cohort_id`) has one test (`router_test.go`) but the fragility is structural |
| Stale-leaf linting | **The archive guard's LIKE escaping** against real Postgres |
| Event normalisation (both Kafka formats) | **Load / soak behaviour** at any scale |

### 18.5 How to test a change to each major flow

| Flow | How |
|---|---|
| Read path (§10.1) | `internal/participation/service_test.go` — fake repo returns participations, fake `CohortServicer` returns definitions. Assert order, layer filter, `has_more`, empty-array-not-null. |
| Upsert (§10.3) | Same file. Assert `source: MANUAL`, `GetIsActive()` default, publish called. For the SQL itself, run it by hand against local Postgres. |
| Bulk (§10.4) | `service_test.go` drives `processBulkUpload` with a fake `BatchReader` and a fake repo that can be made to fail on the Nth batch. Assert the threshold flip, error-detail cap, progress updates. |
| Composite resolve (§10.5/10.6) | `composite/service_test.go`, `surface_service_test.go` — fake repo + fake `BaseCohortReader` + `recordingMetrics`. |
| Archive guard (§10.7) | `cohort/service_test.go` with a fake checker/disabler; `controller_test.go` for the 409 body shape. |
| Evaluator pipeline (§10.10) | `evaluation_loop_test.go` for attribute resolution and context building; `attribute_client_test.go` with `httptest` servers for retry/breaker; `zen_evaluator_test.go` for real ZEN compilation. |
| Batch upsert SQL (§10.10 step 7) | `membership_updater_test.go` asserts the generated string. **Also run it against local Postgres with a `MANUAL` row present and confirm it is untouched.** |
| Signup split (§10.11) | `signup_split_test.go` (tiling), `signup_processor_test.go` (country gate, decode), `cohort_external_event_handler_test.go` (dispatch and DLQ outcomes). |
| Routes | `pkg/router/router_test.go` — verify no radix conflicts after adding a route. |


---

## 19. Known issues, tech debt & gotchas

The honest list. Ordered roughly by how likely each is to hurt you.

### 19.1 The manual-override one-way door

`MANUAL` and `BULK_UPLOAD` rows are permanently immune to the rule engine (D1, §10.3, §11.2). This is a **feature**, and it is also the most likely source of "why is this user's cohort wrong?" tickets. There is no metric, no alert and no report telling you how many users are stranded outside automation. A single bulk upload of 200,000 users to a rule-based cohort permanently removes all 200,000 from automation for it.

Query to find out:
```sql
SELECT cd.name, cp.source, count(*)
FROM cohort_participations cp JOIN cohort_definitions cd ON cd.id = cp.cohort_id
WHERE cd.enabled = TRUE AND cp.source IN ('MANUAL','BULK_UPLOAD')
GROUP BY 1,2 ORDER BY 3 DESC;
```

### 19.2 The missing migration 007

`composite_cohort_definitions.sub_category` is read by every composite query but is created by no file in `migrations/`. Production has it; a rebuild from source would not. **Write the file.** (§7.3, §21)

### 19.3 Dead and near-dead API surface

* `GET /users/:user_id/composite-cohorts` — **zero production calls, ever.** Fully implemented, tested, and superseded by the `/resolve` variant.
* `internal/backfill/` — a `Controller` and a `Service` with no methods, no routes and no logic. Referenced in `CLAUDE.md` as "placeholder for v1+".
* `source = 'BACKFILL'` — allowed by the `CHECK`, exposed in the `?source=` filter, **never written by anything**.
* `bulk_operations.type = 'BACKFILL'` — same.
* `ErrInvalidRuleExpression` and `ErrInvalidDecisionTable` in `internal/cohort/errors.go` — declared and mapped to 400, but **never returned** by any code path. `validateRuleFields` checks shape, not syntax.
* `DedupBuffer.Size()` — never called outside tests.
* `scripts/migrate_from_stage/main.go` — a one-time MongoDB migration that drags `go.mongodb.org/mongo-driver` into `go.mod` for the whole module.

### 19.4 The evaluator must stay at one instance, and nothing enforces it

The dedup buffer is per-process. Two instances = two independent 5-second windows = up to 2× the Beacon fetches for the same user. There is no lock, no leader election, no config assertion, and no alert. The ECS service's desired count was the only thing holding the invariant (🔄 *2026-12-21:* the evaluator now runs on EKS, so the k8s replica count, set in manifests outside this repo, holds it), and it is not documented anywhere except here and a comment about scaling in `docs/cohort-evaluator-trd.md:1314`.

**Related:** the dedup timer has **no maximum wait**. `timer.Reset(5s)` on every event means a user with a steady 4-second event cadence is never evaluated. Invisible.

### 19.5 The health check watches the wrong pool

`/health` and `/ready` ping the **writer**; 96 % of traffic reads the **replica**. A dead replica leaves the instance "UP" and 500-ing; a writer blip fails health on all instances at once. (§8.5)

### 19.6 Read-replica failure has no fallback

Once `database.read_host` is set, there is no runtime fallback to the writer. Boot-time failure is `logger.Fatal`; post-boot failure is total read failure with no self-healing. (§7.1)

### 19.7 Stage is misconfigured, and stage telemetry doesn't reach this Datadog org

From live stage logs (Quickwit, `core-stage-app-logs`, last 7 days), on every pod start:

```
SSM fetch failed for prefix /vance-core/stage/mumbai/01/service/configs/cohort-service:
  AccessDeniedException: User: arn:aws:sts::878097483768:assumed-role/vc-stage-mumbai-01-app-cohort-service-role/eks-...
  is not authorized to perform: ssm:GetParametersByPath
```
```
[GIN-debug] [WARNING] Running in "debug" mode. Switch to "release" mode in production.
```
```
Datadog Tracer v1.74.8 ERROR: lost 1 traces: Post "http://localhost:8126/v0.4/traces": dial tcp [::1]:8126: connect: connection refused
Datadog Tracer v1.74.8 ERROR: Failed to upload profile: ... connection refused
```

Three separate problems: the stage IAM role lacks SSM read permission (so stage runs on baked defaults); **Gin runs in debug mode** (`GIN_MODE` is not set to `release`, which means verbose per-request logging and debug-mode route dumps); and the Datadog agent is unreachable from the stage EKS pods (the same UDS-vs-TCP issue that commit `e8bc425` fixed for prod). Separately, `cohort.read.count{env:stage}` and `trace.http.request{service:cohort-service,env:stage}` both return **no data** in this Datadog org.

> The `GIN_MODE` finding applies to production too — nothing in the Dockerfiles, workflows or configs sets it, and `gin.SetMode(gin.ReleaseMode)` is never called. ❓ **Unverified** whether the prod orchestrator injects it.

### 19.8 The `_consistent` route is one refactor from silently breaking

`GET /users/:user_id/cohorts/_consistent` is a static segment registered before its `:cohort_id` sibling. It works only because Gin's radix tree prefers static segments and no cohort UUID equals the literal `_consistent`. Any route change in that subtree needs `pkg/router/router_test.go` to stay green — and even then, a silent match would return `is_active: false` for everyone rather than erroring. (§8.6.2)

### 19.9 Observability plumbing oddities

* **Both Datadog tracer major versions** are in `go.mod`: `dd-trace-go.v1 v1.74.8` (for `tracer.Start` and the profiler) and `dd-trace-go/v2 v2.3.0` contribs (sarama, pgx, net/http). They coexist today; a version bump on either could break span parenting.
* **OpenTelemetry is also configured** (`otel.enabled: true`, `metrics_enabled: true`, endpoint `localhost:4317`) alongside Datadog. Stage logs show `Both "OTEL_SERVICE_NAME" and "DD_SERVICE" are set, using DD_SERVICE` and `Both "OTEL_METRICS_EXPORTER" and "DD_RUNTIME_METRICS_ENABLED" are set, using DD_RUNTIME_METRICS_ENABLED=false`. Two telemetry stacks are half-wired and quietly fighting.
* **`DD_SERVICE` mismatch:** `Dockerfile.evaluator` (🔄 now `Dockerfile-evaluator-new`) sets `DD_SERVICE="cohort-evaluator"`, but every monitor and every metric series uses `service:cohort-evaluator-service`. The orchestrator must be overriding it. Any query written against `cohort-evaluator` returns nothing.
* **The evaluator lacks the `DD_TRACE_AGENT_URL` fix** that the API binary has (§12.6). Moving it to EKS without porting `cmd/main.go:61-63` will silently drop every trace. 🔄 *2026-12-21:* the move happened without the fix, so evaluator traces are probably being dropped (inferred; §12.6).
* **DogStatsD counters under-report ~2×** (§13.10). The single highest-value observability fix available.
* **Production logs are not in Datadog** (§12.5). Verify where they are before your first on-call.

### 19.10 Bulk upload rough edges

* Duplicate user ids in one 500-row batch fail the entire batch (§10.4). Undocumented in the API contract.
* The stale-op threshold (30 min) equals the async timeout (30 min) — racy across instances (§10.12).
* Errors are recorded per batch, not per row; `ErrorDetail.UserID` is almost always empty.
* `page_size > 500` on the participations listing is silently clamped to 50 (§10.14).
* A deploy kills any bulk operation still running after the 5-minute grace period.
* The sync/async threshold of 1,000 is hardcoded in two places.

### 19.11 Smaller things worth knowing

* `BulkOperationRepository.FindByUUID` reads the writer pool while holding an unused reader (`bulk_operation_repo.go:111`).
* `ErrCohortNotActive` is a **400**, while the delete path returns **404** for the same unknown cohort. The two write endpoints disagree.
* `GET /users/:id/cohorts/:cohort_id` returns `is_active: true` for memberships in **archived** cohorts; the list endpoint does not (§10.2).
* `metadata` on upsert is replace-not-merge, and omitting it wipes it (§10.3).
* Mixed DB-clock and app-clock timestamps in the same tables (§12.10).
* `cohort_definitions.status` has no index despite `CLAUDE.md` claiming one.
* `internal/composite/repo_test.go` contains exactly **one** test for a 404-line file.
* There is no CI test gate at all (§17.3).
* `configs/config.json` hardcodes a **stage Mumbai** SSM path into the production image (§17.1).
* `cohort.read.count` is not emitted by `GET /users/:id/cohorts/:cohort_id`, so 4.77 M reads/30 d are invisible to the read counters.

### 19.12 The things you'd be told over coffee

1. **"200 doesn't mean it worked."** The read endpoint returns 200 with an empty array for every failure mode that isn't a database error. Watch `empty_result / read.count`, not the error rate.
2. **"Never manually fix a rule-based cohort."** You will permanently remove that user from automation. Delete the row instead, or fix the rule.
3. **"There are two of everything in prod."** ECS and EKS both serve. When someone says "restart cohort-service", ask which one.
4. **"The evaluator is one task, on purpose."** Don't scale it.
5. **"Archiving is a very big button."** Every membership in that cohort disappears within 60 seconds, silently, everywhere.
6. **"Anything you change takes up to 60 seconds to propagate, and instances disagree during that window."**
7. **"Half the metrics are half the real number."** §13.10. Use APM for volume.
8. **"The design docs describe things that don't exist."** `bulk-upload-redesign.md` is a proposal, not a description.
9. **"`depends_on` is what makes a rule fire, not the rule text."** If your cohort never evaluates, that's where to look first.
10. **"De-duplicate your CSV."**

---

## 20. Onboarding path for a new joiner

### 20.1 Suggested reading order

| When | Read | Then do |
|---|---|---|
| **Day 1 morning** | §1, §2, §3 | Skim `README.md` in the repo. Get the vocabulary. |
| **Day 1 afternoon** | §4, §5, §10.1 | Open the [Pipeline Health dashboard](https://app.datadoghq.eu/dashboard/d9g-zxt-79x) and find every number from §13.1 on it yourself. |
| **Day 2** | §6, §7 | Run the service locally (§18.3). Create a cohort, add yourself, read yourself back. |
| **Day 3** | §8, §10.2–10.4 | Do a bulk upload of 2,000 rows locally and watch it go async. Then break it: upload a CSV with a duplicated user id and read the `error_details`. |
| **Week 1** | §9, §10.5–10.11, §11 | Trace one real production `evaluate_user` span end to end in APM. |
| **Week 1, before on-call** | §12, §13, §14, §15 | Read every monitor's message text in Datadog. They are unusually good — the authors wrote real triage steps into them. |
| **Week 2** | §16, §17, §18, §19 | Read §19 twice. |
| **Month 1** | §21, §22 | Pick up one of the open questions and close it. |

### 20.2 Goals

**Day 1** — you can explain, without notes, what a cohort is, what a participation is, why there are two binaries, and why a 200 response is not proof of health.

**Week 1** — you can take a "user X should be in cohort Y" ticket and work §15.5 top to bottom without help. You can name the four incident shapes in §13.11 and say which monitor catches each.

**Month 1** — you have shipped a change to production, you have been on call, and you can explain the manual-override invariant and why it is enforced in SQL rather than Go.

### 20.3 Three good starter tasks

1. **Write `migrations/007_add_sub_category.sql`** (§19.2). Small, self-contained, high value, forces you to read the composite layer, and removes a real footgun. `ALTER TABLE composite_cohort_definitions ADD COLUMN IF NOT EXISTS sub_category VARCHAR(100);` plus the header comment style of 005/006.
2. **Add a per-instance tag to the DogStatsD client** (§13.10). One line in `internal/metrics/metrics.go`, but you must first reproduce the 2× discrepancy yourself with the queries in that section, then verify the fix by watching `cohort.read.count` converge on `trace.http.request.hits`. Teaches you the whole metrics stack.
3. **Instrument the API binary's Kafka publishes** (§9.2). `participation.Service.publishChange` and `publishBulkChanges` log failures but emit no metric, so monitor 114038893 covers only the evaluator. Add the counter, extend the monitor. Teaches you the write path and the publisher.

Stretch: fix the health check to ping both pools (§19.5), or add the `pgxpool.Stat()` gauges (§13.5).

### 20.4 Who to ask about what

| Topic | Who / where |
|---|---|
| Service ownership, on-call | PagerDuty `vance-core-prod-london-01-cohort-service`; named L1 `rishi@aspora.com`, L3 `pavan.kulkarni@aspora.com` (from monitor 106241864) |
| Observability, monitors, the remediation work | Sahil Kapoor (author of monitors 113991116, 114020513, 114033982, 114038893, 114326795, 114328357, 114331616, 114532900, 114544144) |
| APM monitors, Terraform-managed alerting, anomaly monitors | Amal Madhavan (author of 106241864, 106241865, 106268050, 116487417, 116487423, 116491997, 116492004) |
| Beacon attributes and the Pinot query surface | Beacon team |
| `cohort_db` sizing, backups, replica topology | Platform / DBA (the DB is a shared `common-pg-db` instance) |
| Kafka topics, MSK, consumer groups | Data platform |
| ECS↔EKS migration state, ArgoCD, `shared-lib` workflows | Platform / infra |
| SSFB / Shivalik deployment | Whoever owns the Shivalik integration — note it is a separate AWS account and legal entity |
| Downstream cohort consumers | `goblin-service`, `prediction-service`, `rewards-api-service`, `rewards-worker-service`, `app-server-service`, `canvas-service`, `canopy-service`, `workflow-op-service`, `wealth-service` |

### 20.5 Self-check questions

Answer these without looking. If you can't, re-read the section in brackets.

1. A user opens the app and gets no cohorts. Every dashboard is green. What do you check first, and why is nothing else green-or-red? [§13.11, §10.1]
2. Why can't the rule engine remove a user that an ops person added by hand? Where exactly is that enforced? [§5.6 D1, §10.10 step 7]
3. What happens to every member of `PRIORITY_SUPPORT` if you archive it? How long does it take, and on how many instances at once? [§10.7, §7.6]
4. Beacon starts returning 500s. Do users lose their rule-based cohorts? Why not? [§5.6 D4, §10.10]
5. Why is the evaluator a single ECS task? What breaks if you scale it to 3? [§19.4, §5.1]
6. What is the difference between `/users/:id/cohorts` and `/users/:id/cohorts/_consistent`, and what does it cost? [§8.6.2]
7. A composite cohort references a base cohort that gets archived. What are the two mechanisms that stop this being silent, and which one is preventive? [§10.7, §9.4]
8. `cohort.read.count` says 24 M and APM says 48 M. Which is right, and why do they differ? [§13.10]
9. You upload a 50,000-row CSV and it comes back `FAILED` with `"ON CONFLICT DO UPDATE command cannot affect row a second time"`. What happened and what do you do? [§10.4]
10. Where does `has_first_transfer` come from, and which two config blocks have to agree for the cohort using it to ever fire? [§10.10 step 1, §17.2]
11. Which table has no foreign key protecting a reference it depends on, and what compensates? [§7.2]
12. Name the two caches. What is the TTL of each, and what happens when one fails to refresh? [§7.6]
13. Why is `sub_category` dangerous for anyone rebuilding an environment? [§7.3, §19.2]
14. A bulk operation has been `IN_PROGRESS` for two hours. Is it running? How do you tell, and how does it get cleaned up? [§10.12, §11.3]
15. Which four production deployments does a single push to `main` trigger? [§15.1, §17.1]

---

## 21. Open questions / needs verification

Ordered by importance. Each one is something this document could not determine from the code, config or telemetry.

| # | Question | Why it matters | How to resolve |
|---|---|---|---|
| 1 | **Why do DogStatsD counters read ~50 % of APM?** Series collision between replicas sharing an identical tag set is the leading hypothesis (§13.10), but it is unproven. | Every absolute-threshold monitor on a `cohort.*` counter is ~2× less sensitive than intended. | Add a per-instance tag (or enable agent-side origin detection) and watch `cohort.read.count` converge on `trace.http.request.hits`. |
| 2 | **Where is `migrations/007` — the file that adds `sub_category`?** Production has the column; the repo has no migration. | A rebuild from source breaks **every** composite query, including the read-time linter. | Write the file to match production's actual DDL (`\d composite_cohort_definitions`). |
| 3 | **Where do production logs go?** Datadog has none; the Quickwit instance available here holds only `core-stage-*`. | At 3 am you may have traces and metrics but no logs. | Ask the observability team. Record the answer in §12.5. |
| 4 | **What is the plan and timeline for ECS → EKS?** Both are live in prod, serving the same traffic, right now. | Two runtimes = two restart procedures, two config paths, and the `kafka.enabled` toggle exists solely to manage the overlap. | Ask platform. Record the cutover plan and which one is authoritative today. |
| 5 | **Is `sslmode` set on the production Postgres connection?** `configs/config.json` omits it, so libpq defaults to `prefer` — plaintext if the server allows. | User identifiers may be crossing the VPC unencrypted. | Check the RDS parameter group's `rds.force_ssl`, then set `?sslmode=require` explicitly. |
| 6 | **Does the production image's SSM prefix resolve?** `configs/config.json:9` hardcodes the **stage Mumbai** path into the prod image. | If it doesn't resolve, prod is silently running on baked defaults for every SSM-sourced key. | Check the prod task definition for an override; if none, fix it to use `${AWS_CONFIGS_PATH}` like the evaluator. |
| 7 | **Is `GIN_MODE=release` set in production?** Nothing in the repo sets it, and stage logs confirm debug mode. | Debug mode adds per-request logging and route dumps. | Check the task definition / pod spec. |
| 8 | **Which RDS instance hosts `cohort_db`, and what are its size, backup and PITR settings?** The hostnames are `…-common-pg-db-{writer,reader}` CNAMEs on a shared instance. | Nobody can reason about capacity, restore time or replica lag without it. | Ask the DBA. Add a `cohort_db`-scoped view to the dashboard. |
| 9 | **What is the actual row count and growth rate of `cohort_participations`?** Not instrumented; no RDS metrics attributable. | Determines when the missing archival policy becomes urgent. | `SELECT reltuples FROM pg_class WHERE relname = 'cohort_participations';` then add the gauge from §7.7. |
| 10 | **Which team owns this service?** No team tag in Datadog, no CODEOWNERS, no OWNERS file. | Everything about escalation. | Ask, then add a `team:` tag to every monitor and a CODEOWNERS file. |
| 11 | **What are the SQS queue's visibility timeout, max receive count and DLQ?** Set on the queue, not in this repo. | Determines redelivery behaviour before enabling the signup-split consumer. | Read the queue's attributes in AWS. |
| 12 | **Do all four `SEND_FLOW_*` cohorts exist as ACTIVE definitions?** They are Go constants with no enforced link. | Enabling the SQS consumer without them DLQs every GB/AE signup. | Run the query in §10.11. |
| 13 | **Is there a lifecycle policy on the bulk-upload S3 bucket?** Failed uploads deliberately leave CSVs of user ids behind. | Unbounded accumulation of pseudonymous data. | Check the bucket policy. |
| 14 | **Is there an upstream right-to-erasure process that deletes `cohort_participations` rows?** This service has no bulk-delete-by-user path. | Compliance. | Ask. If not, build one. |
| 15 | **Which health path does the orchestrator actually probe** — `/cohort-service/api/v1/health`, `/ready`, or the go-commons `/cohort-service/actuator/health`? | Determines restart behaviour, and whether the wrong-pool problem (§19.5) is even reachable. | Check the ECS task definition and the k8s probes. |
| 16 | **Does `eventbus.Producer` set a Kafka partition key from `EntityID`?** | Determines whether membership changes for one user are ordered. | Read `go-commons/lib/eventbus`. |
| 17 | **Are the EKS pods autoscaled, and with what min/max?** Observed 2→7, but no HPA is in this repo. | Capacity planning. | Check the ArgoCD manifests. |
| 18 | **Why is OpenTelemetry configured alongside Datadog?** Half-wired, and the stage logs show them conflicting. | Two telemetry stacks is a maintenance and cost problem. | Decide on one; remove the other's config. |
| 19 | **Is anything consuming `cohort.membership_changed`?** The topic is produced to 3.7 M times a month; no consumer is identifiable from this side. | If nothing consumes it, that is 3.7 M messages a month of pure cost. | Check the Kafka consumer groups on the topic. |
| 20 | **Is `GET /users/:id/composite-cohorts` safe to delete?** Zero calls in 30 days. | Dead surface area. | Confirm with consumers, then remove the route (keep `ResolveForCategory`, which the linter and tests use). |

---

## 22. Appendices

### Appendix A — Full schema DDL

```sql
-- migrations/002_uuid_and_fk_migration.sql (+ 003, 004 applied on top)
CREATE TABLE cohort_definitions (
    id          BIGSERIAL PRIMARY KEY,
    uuid        UUID NOT NULL DEFAULT gen_random_uuid(),
    name        VARCHAR(100) NOT NULL,
    description TEXT,
    status      VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    metadata    JSONB,
    created_by  VARCHAR(255) NOT NULL,
    updated_by  VARCHAR(255) NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CONSTRAINT chk_status CHECK (status IN ('ACTIVE', 'ARCHIVED'))
);
CREATE UNIQUE INDEX idx_cohort_definitions_name ON cohort_definitions (name);
CREATE UNIQUE INDEX idx_cohort_definitions_uuid ON cohort_definitions (uuid);

-- migrations/004_add_rule_columns.sql
ALTER TABLE cohort_definitions
    ADD COLUMN rule_type           TEXT CHECK (rule_type IN ('expression', 'decision_table')),
    ADD COLUMN rule_expression     TEXT,
    ADD COLUMN rule_decision_table JSONB,
    ADD COLUMN params              JSONB NOT NULL DEFAULT '{}',
    ADD COLUMN depends_on          TEXT[] NOT NULL DEFAULT '{}',
    ADD COLUMN enabled             BOOLEAN NOT NULL DEFAULT FALSE;

ALTER TABLE cohort_definitions ADD CONSTRAINT chk_rule_consistency CHECK (
       (rule_type IS NULL AND rule_expression IS NULL AND rule_decision_table IS NULL)
    OR (rule_type = 'expression'     AND rule_expression     IS NOT NULL AND rule_decision_table IS NULL)
    OR (rule_type = 'decision_table' AND rule_decision_table IS NOT NULL AND rule_expression     IS NULL)
);
ALTER TABLE cohort_definitions ADD CONSTRAINT chk_enabled_requires_rule_type
    CHECK (NOT (enabled = TRUE AND rule_type IS NULL));

CREATE TABLE cohort_participations (
    user_id        VARCHAR(256) NOT NULL,
    cohort_id      BIGINT NOT NULL REFERENCES cohort_definitions(id),
    is_active      BOOLEAN NOT NULL DEFAULT TRUE,
    source         VARCHAR(20) NOT NULL,
    metadata       JSONB,
    activated_at   TIMESTAMPTZ,
    deactivated_at TIMESTAMPTZ,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (user_id, cohort_id),
    CONSTRAINT chk_source CHECK (source IN ('MANUAL', 'BULK_UPLOAD', 'BACKFILL', 'RULE_ENGINE'))
);
CREATE INDEX idx_participations_user_active   ON cohort_participations (user_id)   WHERE is_active = true;
CREATE INDEX idx_participations_cohort_active ON cohort_participations (cohort_id) WHERE is_active = true;
CREATE INDEX idx_participations_source        ON cohort_participations (source);
-- migrations/003
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_participations_cohort_id ON cohort_participations (cohort_id);

CREATE TABLE bulk_operations (
    id                BIGSERIAL PRIMARY KEY,
    uuid              UUID NOT NULL DEFAULT gen_random_uuid(),
    type              VARCHAR(20) NOT NULL,
    cohort_id         BIGINT NOT NULL REFERENCES cohort_definitions(id),
    status            VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    total_records     INTEGER NOT NULL,
    processed_records INTEGER NOT NULL DEFAULT 0,
    success_count     INTEGER NOT NULL DEFAULT 0,
    failure_count     INTEGER NOT NULL DEFAULT 0,
    error_details     JSONB,
    initiated_by      VARCHAR(255) NOT NULL,
    started_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    completed_at      TIMESTAMPTZ,
    CONSTRAINT chk_op_type   CHECK (type   IN ('BULK_UPLOAD', 'BACKFILL')),
    CONSTRAINT chk_op_status CHECK (status IN ('PENDING', 'IN_PROGRESS', 'COMPLETED', 'FAILED'))
);
CREATE UNIQUE INDEX idx_bulk_operations_uuid   ON bulk_operations (uuid);
CREATE INDEX        idx_bulk_operations_status ON bulk_operations (status);
CREATE INDEX        idx_bulk_operations_cohort ON bulk_operations (cohort_id);

-- migrations/005_create_composite_cohort_tables.sql
CREATE TABLE composite_cohort_categories (
    id         BIGSERIAL PRIMARY KEY,
    uuid       UUID NOT NULL DEFAULT gen_random_uuid(),
    name       VARCHAR(100) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE UNIQUE INDEX idx_composite_categories_uuid ON composite_cohort_categories (uuid);
CREATE UNIQUE INDEX idx_composite_categories_name ON composite_cohort_categories (name);

CREATE TABLE composite_cohort_definitions (
    id                    BIGSERIAL PRIMARY KEY,
    uuid                  UUID NOT NULL DEFAULT gen_random_uuid(),
    composite_cohort_name VARCHAR(100) NOT NULL,
    category_id           BIGINT NOT NULL REFERENCES composite_cohort_categories(id) ON DELETE RESTRICT,
    rule_expression       JSONB NOT NULL,
    enabled               BOOLEAN NOT NULL DEFAULT TRUE,
    created_by            VARCHAR(255) NOT NULL,
    updated_by            VARCHAR(255) NOT NULL,
    created_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at            TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE UNIQUE INDEX idx_composite_defs_uuid     ON composite_cohort_definitions (uuid);
CREATE UNIQUE INDEX idx_composite_defs_name     ON composite_cohort_definitions (composite_cohort_name);
CREATE INDEX        idx_composite_defs_category ON composite_cohort_definitions (category_id);

-- MISSING FROM THE REPO but present in production — see §7.3 / §19.2:
ALTER TABLE composite_cohort_definitions ADD COLUMN sub_category VARCHAR(100);

-- migrations/006_create_surface_prioritization_tables.sql
CREATE TABLE composite_cohort_surfaces (
    id          BIGSERIAL PRIMARY KEY,
    uuid        UUID NOT NULL DEFAULT gen_random_uuid(),
    name        VARCHAR(100) NOT NULL,
    description TEXT,
    created_by  VARCHAR(255) NOT NULL,
    updated_by  VARCHAR(255) NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE UNIQUE INDEX idx_composite_surfaces_uuid ON composite_cohort_surfaces (uuid);
CREATE UNIQUE INDEX idx_composite_surfaces_name ON composite_cohort_surfaces (name);

CREATE TABLE composite_cohort_surface_priorities (
    id                  BIGSERIAL PRIMARY KEY,
    uuid                UUID NOT NULL DEFAULT gen_random_uuid(),
    surface_id          BIGINT NOT NULL REFERENCES composite_cohort_surfaces(id)    ON DELETE RESTRICT,
    category_id         BIGINT NOT NULL REFERENCES composite_cohort_categories(id)  ON DELETE RESTRICT,
    composite_cohort_id BIGINT NOT NULL REFERENCES composite_cohort_definitions(id) ON DELETE CASCADE,
    rank                INT NOT NULL,
    created_by          VARCHAR(255) NOT NULL,
    updated_by          VARCHAR(255) NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE UNIQUE INDEX idx_surface_prio_uuid   ON composite_cohort_surface_priorities (uuid);
CREATE UNIQUE INDEX idx_surface_prio_unique ON composite_cohort_surface_priorities (surface_id, composite_cohort_id);
CREATE INDEX        idx_surface_prio_lookup ON composite_cohort_surface_priorities (surface_id, category_id, rank);
```

### Appendix B — Message schemas

**Inbound: Beacon `TransformedEvent`** (the shape actually seen in production)
```json
{
  "table_name": "orders",
  "id": "ord_88213",
  "user_id": "11a05e2b-4623-4f2b-ad37-3cfb06e7ac15",
  "event_type": "UPDATE",
  "event_category": "aggregate",
  "status": "COMPLETED",
  "updated_at": "2026-09-01T18:10:20Z",
  "sequence": 4471203
}
```

**Inbound: canonical `AttributeChangeEvent`**
```json
{
  "id": "e3a1c9f2-…",
  "event_name": "user_aggregate_updated",
  "entity_id": "11a05e2b-4623-4f2b-ad37-3cfb06e7ac15",
  "entity_type": "user",
  "payload": { "user_id": "11a05e2b-…", "table_name": "orders", "status": "COMPLETED" },
  "headers": {}
}
```

**Inbound: SQS `user.sign_up`** (only `user_id` and `country` are decoded)
```json
{
  "id": "b2c3d4e5-…",
  "event_name": "user.sign_up",
  "entity_id": "11a05e2b-…",
  "entity_type": "user",
  "payload": { "user_id": "11a05e2b-…", "country": "GB" }
}
```

**Outbound: `cohort.membership_changed`**
```json
{
  "id": "8f2b7c3e-1a44-4a9e-9c0d-2f8a6b1e4d77",
  "event_name": "cohort.membership_changed",
  "entity_id": "11a05e2b-4623-4f2b-ad37-3cfb06e7ac15",
  "entity_type": "user",
  "payload": {
    "user_id": "11a05e2b-4623-4f2b-ad37-3cfb06e7ac15",
    "cohort_id": "1f66b1d4-6a3f-4c60-9f4e-5c9db0a9e2f1",
    "cohort_name": "PRIORITY_SUPPORT",
    "is_active": true,
    "source": "MANUAL"
  },
  "headers": {
    "timestamp": "2026-08-14T06:31:02Z",
    "cohort_id": "1f66b1d4-6a3f-4c60-9f4e-5c9db0a9e2f1",
    "cohort_name": "PRIORITY_SUPPORT",
    "source": "MANUAL"
  }
}
```

**Beacon Pinot query response** (`internal/evaluator/attribute_client.go:259-267`)
```json
{ "success": true, "data": { "rows": [[1]] }, "error": "" }
```
Reduced by `exists` → `true`, `count` → `int64`, `scalar` → `rows[0][0]`.

### Appendix C — Error-code table

See §8.4 for the full mapping. Quick lookup by sentinel:

| Sentinel | HTTP | Package |
|---|---|---|
| `ErrCohortNotFound` | 404 | cohort |
| `ErrCohortAlreadyExists` | 409 | cohort |
| `ErrInvalidCohortName`, `ErrMetadataKeyTooLong`, `ErrMetadataValTooLong` | 400 | cohort |
| `ErrInvalidRuleType`, `ErrConflictingRuleTypes`, `ErrRuleTypeMismatch`, `ErrRuleRequiredForEnabled`, `ErrDependsOnRequired`, `ErrInvalidRuleExpression`, `ErrInvalidDecisionTable`, `ErrInvalidParamValue`, `ErrParamAttributeCollision`, `ErrReservedParamName` | 400 | cohort |
| `ArchiveBlockedError` | 409 + `blocking_composites` | cohort |
| `ErrCascadeDisablerNotWired` | 500 | cohort |
| `ErrCohortNotActive`, `ErrInvalidUserID`, `ErrBulkUploadTooLarge`, `ErrMetadataKeyTooLong`, `ErrMetadataValTooLong`, `ErrInvalidCSVHeader`, `ErrInvalidCSVAction`, `ErrEmptyBulkUpload`, `ErrMissingCSVFile`, `ErrMissingInitiatedBy`, `ErrS3NotConfigured` | 400 | participation |
| `ErrParticipationNotFound` | 404 | participation |
| `ErrCategoryNotFound`, `ErrDefinitionNotFound`, `ErrSurfaceNotFound`, `ErrPriorityNotFound` | 404 | composite |
| `ErrCategoryAlreadyExists`, `ErrDefinitionExists`, `ErrCategoryHasDefs`, `ErrSurfaceAlreadyExists`, `ErrSurfaceHasPriorities`, `ErrPriorityExists` | 409 | composite |
| `ErrInvalidCompositeName`, `ErrInvalidCategoryName`, `ErrInvalidSubCategory`, `ErrInvalidRuleExpression`, `ErrUnknownBaseCohort`, `ErrArchivedBaseCohort`, `ErrInvalidSurfaceName`, `ErrCompositeNotInCategory` | 400 | composite |

### Appendix D — External links

| What | Where |
|---|---|
| Dashboard | https://app.datadoghq.eu/dashboard/d9g-zxt-79x |
| Monitors | Datadog → Monitors → search `cohort` (11 owned by this service; see §13.9 for IDs) |
| APM service — API | https://app.datadoghq.eu/apm/services/cohort-service |
| APM service — evaluator | https://app.datadoghq.eu/apm/services/cohort-evaluator-service |
| AWS SSO | https://d-9c6744377a.awsapps.com/start/#/?tab=accounts |
| Prod account | `383313560245`, `eu-west-2` |
| Stage account | `878097483768`, `ap-south-1` |
| In-repo docs | `README.md`, `docs/cohort-service-trd.md`, `docs/cohort-evaluator-trd.md`, `docs/api-contracts-and-schema.md`, `docs/readme_composite_cohort.md`, `docs/priority-composite.md`, `docs/composite-cohort-api-sop.md`, `docs/active-inactive.md`, `docs/operational-review-remediation-plan.md`, `docs/bulk-upload-redesign.md` (**proposal, not implemented**) |
| Monitor definitions as code | `observability/monitors/*.json` — documentation only, not applied automatically |

### Appendix E — Datadog query reference used in this document

Every number in §13 came from one of these, run against `app.datadoghq.eu` with `env:prod`.

```
# Traffic
sum:trace.http.request.hits{service:cohort-service,env:prod}.as_count()
sum:trace.http.request.hits{service:cohort-service,env:prod} by {resource_name}.as_count()
sum:trace.http.request.hits{service:cohort-service,env:prod} by {platform}.as_count()
sum:trace.http.request.hits{service:cohort-service,env:prod} by {version}.as_count()
sum:trace.http.request.hits{service:cohort-service,env:prod}.as_rate()
sum:trace.http.request.hits.by_http_status{service:cohort-service,env:prod} by {http.status_class}.as_count()

# Latency
avg|p50|p90|p95|p99:trace.http.request{service:cohort-service,env:prod}
p50|p95|p99:trace.http.request{service:cohort-service,env:prod} by {resource_name}
p50|p95|p99:trace.http.request{service:cohort-evaluator-service,env:prod} by {resource_name}
p50|p95|p99:trace.cohort.evaluator.evaluate_user{env:prod}

# Errors
sum:trace.http.request.errors{service:cohort-evaluator-service,env:prod} by {resource_name}.as_count()
# span search: service:cohort-service env:prod status:error  (group by resource_name, @error.type, @http.status_code)

# Custom metrics
sum:cohort.read.count{env:prod}.as_count()
sum:cohort.read.empty_result{env:prod}.as_count()
100 * (sum:cohort.read.empty_result{env:prod}.as_count() / sum:cohort.read.count{env:prod}.as_count())
avg:cohort.read.latency.median|.95percentile|.avg{env:prod} ; max:cohort.read.latency.max{env:prod}
sum:cohort.participation.write{env:prod} by {source}.as_count()
sum:cohort.definition.cache.hit|miss{env:prod}.as_count() ; avg:cohort.definition.cache.size{env:prod}
sum:cohort.definition.cache.refresh.failure{env:prod}.as_count()
sum:cohort.bulk.records_processed{env:prod}.as_count()
sum:cohort.bulk.operation{env:prod} by {outcome}.as_count()
sum:cohort.bulk.stale_recovered{env:prod}.as_count()
avg:cohort.bulk.operation.duration.median|.95percentile{env:prod} ; max:…max{env:prod}
sum:cohort.evaluator.user_processed{env:prod} by {outcome}.as_count() / .as_rate()
avg:cohort.evaluator.user_duration.median|.95percentile|.avg{env:prod} ; max:…max{env:prod}
sum:cohort.evaluator.rule_evaluated{env:prod} by {outcome}.as_count()
top(sum:cohort.evaluator.rule_evaluated{env:prod,outcome:matched} by {cohort}.as_count(), 15, 'sum', 'desc')
sum:cohort.evaluator.rule_compile_failure{env:prod} by {reason}.as_count()
sum:cohort.evaluator.publish_events{env:prod} by {outcome}.as_count()
sum:cohort.external_event.processed{env:prod} by {outcome}.as_count()
sum:cohort.composite.surface.resolve.latency.count{env:prod} by {outcome}.as_count()
avg:cohort.composite.surface.resolve.latency.median|.95percentile|.avg{env:prod} ; max:…max{env:prod}
sum:cohort.composite.surface.unknown{env:prod} by {kind}.as_count()
sum:cohort.composite.leaf.stale{env:prod}.as_count()
sum:cohort.composite.lint.run{env:prod} by {outcome}.as_count()
sum:cohort.composite.lint.stale_leaf|skipped{env:prod}.as_count()

# Kafka
sum:trace.kafka.consume.hits{service:cohort-evaluator-service,env:prod}.as_count()
sum:trace.cohort.evaluator.evaluate_user.hits{env:prod}.as_count()
avg|max:aws.kafka.estimated_time_lag{consumer_group:cohort-evaluator,topic:notifications-mission-events}
avg|max:aws.kafka.sum_offset_lag{consumer_group:cohort-evaluator,topic:notifications-mission-events}

# Datastore
sum:trace.pgx.query.hits{service:cohort-service|cohort-evaluator-service,env:prod}.as_count()
p50|p95|p99:trace.pgx.query{service:…,env:prod}
sum:trace.pgx.pool.acquire.hits{service:cohort-service,env:prod}.as_count()
p99:trace.pgx.pool.acquire{service:cohort-service,env:prod}
# span aggregate: env:prod (service:cohort-service OR service:cohort-evaluator-service) operation_name:pgx.query
#                 group by service, @peer.hostname, @db.operation

# Infra
avg|max:ecs.fargate.cpu.percent{service:cohort-service} by {task_family}
avg:ecs.fargate.cpu.limit|mem.limit|mem.usage{service:cohort-service} by {task_family}
avg:kubernetes.cpu.usage.total|memory.usage|memory.limits|cpu.limits{service:cohort-service} by {kube_namespace,kube_deployment}
count_not_null(avg:kubernetes.memory.usage{service:cohort-service} by {pod_name})
count_not_null(avg:ecs.fargate.mem.usage{service:cohort-service|cohort-evaluator-service} by {task_arn})
avg|max:runtime.go.num_goroutine{service:…,env:prod}
avg:runtime.go.mem_stats.heap_inuse{service:…,env:prod}

# Callers (7d, indexed spans — SAMPLED, use for ratios not absolutes)
# span aggregate: env:prod -service:cohort-service -service:cohort-evaluator-service resource_name:*cohort-service*
#                 group by service, resource_name
```

### Appendix F — Document changelog

| Date | Change |
|---|---|
| 2026-09-01 | First edition. Written from a full read of the repository at commit `6a159d7` (branch `ft/signup-cohort-split`) plus live Datadog queries over the 30 days ending 2026-09-01 18:00 UTC. Every metric figure is a real query result; queries are recorded in Appendix E. Gaps and inferences are marked ⚠️ / ❓ throughout and collected in §21. |
| 2026-12-21 | Refresh against `main` @ `79f738a` (`6a159d7..79f738a`, 21 merged PRs, #103–#158). ECS retired (§1, §2.4, §5.1, §15.1, §17.1, §17.3, §19.4). The signup registry with 8 salted splits and per-group failure handling (§9.3, §10.11). Bulk writes stop publishing (§9.2, §10.4). DogStatsD UDS fix and Prometheus endpoint (§4.2, §12.7, §13.10). Evaluator tracer on EKS (§12.6, §19.9). GitHub App tokens (§16.2). Test count (§18.1). Added §13.12. §13 telemetry was not re-queried. |
