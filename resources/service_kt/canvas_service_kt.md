# Canvas Service — Knowledge Transfer

> **Service:** `canvas` (deployed and traced as `canvas-service`)
> **Repo:** `/Users/apple/code/java/canvas` — GitHub `Vance-Club/canvas`
> **Written:** 2026-09-01 · **Production figures pulled:** 2026-09-01 (Datadog, site `datadoghq.eu`)
> **Last updated:** 2026-12-21 · **Code state:** branch `master` @ `5a40fac1` (`5a40fac1dddd33d94ccb766963b45c74eeef0e67`, 2026-12-16). First edition: `master` @ `cffedd26`.
> **Audience:** a new joiner on day one, with or without repo access.

> 🔄 **2026-12-21 refresh** (`cffedd26..5a40fac1`: 31 merged PRs, #348–#457, 911 files changed). Read these first:
> 1. **MySQL → PostgreSQL (Aurora)** (#438). Upserts use `ON CONFLICT … DO UPDATE`. Config keys are `.POSTGRES_DB_HOST` and `.POSTGRES_DB_NAME` (§4, §7.1, §17.3).
> 2. **Config is the only widget path.** The per-user config-engine flag, `AdminConfigEngineController`, `CODE_ONLY` mode and the Java WRT/WUIT classes are deleted (#427, #430). §2, §5, §10.1 and §12.6 are updated.
> 3. **Circuit breakers on 15 HTTP clients**, all in `METRICS_ONLY` mode: they count but never block. The Redis breaker now opens for 30 s, not 5 min (#431, §12.12).
> 4. **Overlays** are a new subsystem, off by default (`.OVERLAY_ENABLED:false`), with a public interactions endpoint and 18 admin endpoints (§8).
> 5. **Java 25, Spring Boot 3.5.16, golden base image, no Datadog agent** (#414, #446). The APM figures in §13 may have no data after 2026-11-10. Only the EKS deploy workflows remain (#436).
> 6. Three §19.1 findings are fixed: `/test/skeletons/**` is deleted, `POST /api/v1/attributes/query` exists only in stg and local, and only one prod pipeline remains.
>
> [§13.12 Performance & Metrics](#1312-performance--metrics--changes-since-2026-09-01) lists every change with its source. The production figures in §13 were not re-queried.

---

## Table of contents

| # | Section |
|---|---|
| 0 | [How to read this document](#0-how-to-read-this-document) |
| 1 | [The service in one page](#1-the-service-in-one-page) |
| 2 | [Business & domain context](#2-business--domain-context) |
| 3 | [Glossary](#3-glossary) |
| 4 | [Where this service sits](#4-where-this-service-sits) |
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
| 20 | [Onboarding path](#20-onboarding-path-for-a-new-joiner) |
| 21 | [Open questions / needs verification](#21-open-questions--needs-verification) |
| 22 | [Appendices](#22-appendices) |

---

## 0. How to read this document

### The convention

Every flow, component, table and knob in this document is explained three times, in this order:

- **What's happening (plain English)** — no code, no class names. What a support engineer or a PM would need to hear.
- **How it works in code** — the actual files, classes, methods, line numbers, SQL, queue names.
- **Why it's built this way** — the reasoning, the constraint, the trade-off, and the thing that will bite you.

If you only have twenty minutes, read the plain-English beats and skip the rest.

### Callouts

> ⚠️ **Gotcha:** a footgun. Something that looks fine and isn't.

> 💡 **Why:** design reasoning worth knowing before you change something.

> 🔥 **Incident risk:** something that has caused, or could cause, an outage.

> ❓ **Unverified:** inferred from code or telemetry rather than confirmed. Treat as a lead, not a fact.

### What to read on day 1

Sections **1**, **2**, **3**, **4**, **10.1**. That is enough to sit in an incident call and follow along.

### What to read in week 1

Sections **5**, **6**, **7**, **8**, **13**, **15**.

### Everything else

Read on demand. Section **19** is worth skimming early — it is the honest list.

### Two naming facts you need before anything else

1. **The repo is `canvas`, not `canvas-service`.** `settings.gradle` line 1 is `rootProject.name = 'canvas'`. There is no `canvas-service` directory in the workspace. The `-service` suffix appears only in deployment and telemetry names.
2. **The Datadog service name is `canvas-service`, not `canvas`.** The `Dockerfile` sets `ENV DD_SERVICE="canvas"`, but every APM span in production carries `service:canvas-service` — the deployment overrides the image default. When you query Datadog, use `service:canvas-service`. The Prometheus scrape label in the Dockerfile (`tags:["service:canvas"]`) is a *third* name, and it is why some infrastructure metrics answer to `service:canvas` and application metrics answer to `service:canvas-service`.

---

## 1. The service in one page

### What it does, in five sentences

Canvas decides what the Aspora mobile app shows you when you open a screen. Instead of the app having the home screen hardcoded, it asks Canvas "what should the home screen look like for this user, right now?", and Canvas replies with a complete description of the screen: which cards, in which order, with which text, numbers and buttons. Canvas works this out by looking up a stored screen *layout* for that user's country and customer segment, running a small business rule for each card slot to decide whether that card should appear at all and which variant of it to use, and then fetching live data (exchange rates, transfer status, rewards balances) from a dozen other services to fill the card in. The app then just renders what it is told. This means the product team can change the home screen — add a promo, reorder cards, change copy, target a new country — by writing a database row, with no app release.

### What breaks if Canvas goes down

The **home screen, the bottom navigation bar, and the promo/interstitial screens go blank or fail to load** in the Aspora mobile app on both Android and iOS. Users can still be logged in, and any screen the app renders on its own still works, but the main landing surface of the app is the thing Canvas serves. There is currently **one production pod** (verified: `kubernetes.pods.running{kube_deployment:canvas-service,env:prod}` = 1, min = max = 1, over every one of 168 samples in the last 7 days), so this is a real single point of failure — see [§14](#14-failure-modes--resilience).

### Top three responsibilities

| # | Responsibility | Where |
|---|---|---|
| 1 | **Compose a screen** — resolve layout → evaluate rules → fetch data → assemble a component tree | [§10.1](#101-flow-post-apiv1screensquery--generate-a-screen) |
| 2 | **Serve the navigation bar** — resolve which set of bottom tabs a user gets | [§10.3](#103-flow-get-apiv1navbar--resolve-the-bottom-navigation-bar) |
| 3 | **Be the config plane for all of the above** — ~108 admin endpoints (🔄 ~90 at the first edition) that let operators register layouts, widget rules, widget templates, attributes, assets, cohorts, events and version gates without a deploy | [§8.2](#82-admin-api) |

### What Canvas explicitly does **not** do

| Canvas does not… | Who does |
|---|---|
| Own any business data | The 14 upstream services it queries (FX rates, KYC, transfers, rewards, …) |
| Authenticate users | Kong (the API gateway) — Canvas trusts the headers Kong stamps ([§16](#16-security-privacy--compliance)) |
| Decide *cohort membership* | `cohort-service` — Canvas reads cohort signals and composes them into layout-selection rules |
| Render pixels | The mobile client. Canvas emits a semantic component tree; the app owns typography, spacing and animation |
| Store user PII | It stores `user_id` in one table (`widget_engagement_counters`) and caches attribute values in Redis under a user-keyed TTL — nothing else |
| Process payments, transfers or KYC | Everything transactional lives upstream |

### Key links

| Thing | Where |
|---|---|
| Repo | `/Users/apple/code/java/canvas` (GitHub `Vance-Club/canvas`) |
| Datadog dashboard | [Canvas - Application Performance](https://app.datadoghq.eu/dashboard/h4n-t3u-kgr/canvas---application-performance) (`h4n-t3u-kgr`, site `datadoghq.eu`) |
| Datadog APM | `service:canvas-service`, `env:prod` / `env:stage` |
| PagerDuty | `pagerduty-vance-core-prod-london-01-canvas-service` |
| On-call escalation | L1 `rishi@aspora.com`, L3 `pavan.kulkarni@aspora.com` (from the monitor bodies — see [§15.6](#156-alert-by-alert-response-guide)) |
| In-repo architecture doc | `documentation/TRD.md` |
| In-repo doc index | `documentation/README.md`, plus `.claude/skills/dev/SKILL.md` which is a routing table to ~120 markdown files under `documentation/` |
| Admin UI repo | `/Users/apple/code/java/canvas-admin` (separate service, `canvas-admin-service` in Datadog) |

---

## 2. Business & domain context

#### What's happening (plain English)

Aspora is a cross-border remittance app. A user in the UK or the UAE sends money to India or the Philippines. The home screen of that app is the single most valuable piece of real estate the company has: it is where you show today's exchange rate, nudge someone who abandoned a transfer, surface a rewards offer, ask a user to finish their identity checks, or advertise a new product like gold savings or an NRE bank account.

Before Canvas, changing that screen meant changing the mobile app, which meant a release, which meant App Store review, which meant one to two weeks — and then months of tail before the majority of users actually upgraded. Worse, *every* user got the same screen, because the app had no way to know that this particular user is a new signup in Dubai who has never sent money, versus a five-year customer in London who sends £2,000 every month.

Canvas removes the app release from that loop. The screen is described by data in a database. A product manager (or an engineer with a curl command) can change what a card says, whether it appears, who sees it, and in what order — and the change is live on the next request.

#### How it works in code

The unit of change is a **skeleton** row in `component_skeletons` (the structure) plus **WRT/WUIT config** rows in `wrt_config` / `wuit_config` (the rule and the rendering) plus a **layout_resolution** row (who gets which structure). None of these require a code change or a deploy. The full authoring workflow is documented in `documentation/guides/WIDGET_CREATION_FLOW_CONFIG.md`.

#### Why it's built this way

Two constraints drove it:

1. **App release latency.** Cross-border remittance is a rate-sensitive, promotion-driven business. A campaign that has to wait two weeks for an app release is a campaign that missed its window.
2. **Version fragmentation.** A server-driven screen still has to render on an app build from six months ago. That is why Canvas has a first-class **app version gate** ([§12.7](#127-app-version-gating)) on every widget rule and every layout resolution — a widget that needs a client component shipped in 8.9.0 simply does not appear for a user on 8.4.0, rather than crashing their screen.

> 💡 **Why a separate service?** Screen composition is a fan-out read problem: one request becomes up to a dozen parallel calls to other services, plus a cache layer, plus a rules engine. Putting that inside `app-server` would have coupled the app's transactional write path to a dozen read dependencies. Canvas is deliberately a read-mostly aggregator with its own failure domain — an FX-service outage degrades one card, it does not fail a transfer.

### History in brief

The in-repo `documentation/TRD.md` tracks three generations:

| Generation | Shape | Status |
|---|---|---|
| **V0 Foundation** | Skeleton rows → `IWidgetGenerator` Java class per widget → widget. Single-phase attribute fetch. No filtering. | Superseded |
| **V0 Final** | Skeleton rows → `IWidgetRuleTemplate` (WRT, "which") → `IWidgetUiTemplate` (WUIT, "how") → widget. Two-phase fetch. WRT can return `null` to hide a widget. Still Java classes. | 🔄 Java classes deleted in #430 (2026-12-02) |
| **V1 / "platformisation"** | The same WRT/WUIT interfaces, but backed by **JSON config rows in MySQL** interpreted by a small DSL engine, instead of Java classes. | 🔄 The only path for every user since #427 (2026-12-01). The flag is removed |

🔄 *Updated 2026-12-21:* the codebase now runs **only** the config generation. #427 (`aa702ee3`) removed the per-user switch (`ConfigEngineFeatureFlagService`, `AdminConfigEngineController`, `CODE_ONLY`). #430 (`13f35dc7`, `3a596673`) deleted the Java widget classes: `widget_generators/` went from 294 to 26 files, and only the `ConfigBased*` adapters and 2 abstract classes are left. To roll back a bad config, activate an older version. Do not deactivate it (`CLAUDE.md`). *First edition:* both generations ran side by side, chosen per request by `ConfigEngineFeatureFlagService.isEligible(userId)`.

---

## 3. Glossary

Assume zero prior context. Alphabetical.

| Term | Meaning |
|---|---|
| **Aspora** | The company / the consumer remittance app Canvas serves. Formerly "Vance" — you will see `vance` in package names, infra names and the commons libraries. They are the same thing. |
| **Assembler** | The step that takes the structural skeleton plus the generated widgets and produces the final nested JSON tree the client receives. `ComponentTreeAssembler`. |
| **Attribute** | A named piece of business data fetched from another service, e.g. `latest_fx_rate`, `user_kycs`, `active_transfer`. The atom of data in Canvas. Always snake_case on the wire. |
| **Attribute registry** | The `attribute_registry` MySQL table: for each attribute, which service serves it, its typed field schema, and its cache policy. |
| **Attribute source** | A Java bean implementing `IAttributeSource` that knows how to fetch a group of attributes from one upstream service. 17 of them exist. |
| **Canvas** | This service. Named for the idea of a blank canvas the server paints a screen onto. |
| **Cohort** | A named user segment, e.g. `NEW_USER`, `PLUS_MEMBER`. **Raw cohorts** come from `cohort-service`; **composite cohorts** are boolean expressions over raw cohorts, evaluated by Canvas. |
| **Component** | Any node in the response tree. Types: `LAYOUT`, `SECTION`, `WIDGET_GROUP`, `WIDGET`, `SCREEN_CONTEXT`. |
| **Composite cohort** | A named rule over raw cohort signals, stored in `composite_cohort_definitions`. This is what layouts are targeted at. |
| **Cooldown** | A per-widget cap: "show this card at most N distinct sessions". Implemented in [§10.4](#104-flow-post-apiv1widgetsevents--record-a-widget-impression) / [§10.5](#105-flow-widget-interaction-consumer--persist-the-counter). |
| **Corridor** | A (send country, receive country) pair, e.g. GB→IN. Also a Redis cache **scope**: a value shared by everyone on that corridor rather than per user. |
| **DD** | Datadog. |
| **Diaspora country** | The user's *destination* / origin-of-family country (IN, PH). Comes from the `x-diaspora-country` header; falls back to a live user-service lookup. Half of the layout resolution key. |
| **DLQ** | Dead letter queue. An SQS queue that receives messages the main queue failed to process. |
| **Engine (config engine)** | The interpreter for the JSON rule/template DSL. Package `com.aspora.api.canvas.engine`. Also the thing the feature flag turns on and off. |
| **Event registry** | The `event_registry` + `event_attribute` tables: which external events invalidate which attributes, and where in the event payload the `user_id` lives. |
| **Footer items** | Widgets pinned below the scroll, listed in `LayoutSkeleton.footerItems` rather than `items`. |
| **Header (region)** | An optional section rendered above the scroll, in `LayoutSkeleton.header`. Typically a `PRODUCT_SUMMARY` widget. |
| **Hydration** | Phase 2: turning a chosen WUIT into an actual widget object with real data in it. |
| **IA** | "Intelligence/Attribute" — the internal protocol other Aspora services expose for Canvas to pull attributes: `POST <host><prefix>/ia/v1/query` with a set of attribute names, returning a map of name → value or error. |
| **Kong** | The API gateway in front of every Aspora service. Terminates auth and stamps `x-user-id`, `x-country`, `x-diaspora-country` headers from the user's JWT. |
| **L1 cache** | The in-process Caffeine cache for config tables (skeletons, registries, resolutions). Distinct from the Redis attribute cache ("L2" in spirit, though never called that in code). |
| **Layout** | The root component of a screen. Identified `layout.<name>`, e.g. `layout.home`. |
| **Layout resolution** | A `layout_resolution` row: "(screen, country, diaspora country, cohort) → this layout id, at this priority, gated to this app version". |
| **Navbar** | The bottom navigation bar. Separately resolved, separately cached, separate tables. |
| **Platformisation** | The internal project name for moving WRTs/WUITs from Java classes into database config. |
| **Promo screen** | A full-screen interstitial (`nri_banking` or `gold`) served by `GET /api/v1/screens/promo`. |
| **Raw cohort** | An unprocessed segment signal from `cohort-service` (or another provider), before composite rules are applied. |
| **Render path** | A dotted position string (`1.3.2`) stamped on each widget so the client and analytics can identify where on the screen it appeared. |
| **SDUI** | Server-Driven UI. The general pattern Canvas implements. |
| **Section** | A grouping component between Layout and WidgetGroup. Identified `section.<name>`. |
| **SETNX** | Redis "SET if Not eXists". Used as the first-of-session dedupe primitive in the impression pipeline. |
| **Skeleton** | The stored structural description of a component: an ordered list of child references. Lives in `component_skeletons.skeleton` (JSON). |
| **Tracking key** | The identifier a widget reports impressions under. Defaults to the WRT id; a WUIT may override it for finer granularity. |
| **Two-phase fetching** | Phase 1 fetches only what the *rules* need and evaluates them; Phase 2 fetches the delta the *chosen templates* additionally need. Avoids fetching data for widgets that will not be shown. |
| **Vance commons / java commons** | Shared internal Maven libraries (`tech.vance.commons:*`) published from separate repos. Canvas pins `javaCommonsVersion = 3.3.16` and `vanceCommonsVersion = 2.8.6`. |
| **Widget** | A leaf card in the tree. 28 widget component types exist (`components/widget/*`). |
| **Widget group** | A container that lays widgets out horizontally or vertically. Identified `wg.<name>`. |
| **WRT** | **Widget Rule Template.** Decides *whether* a widget appears and *which* variant. Id `wrt.<name>`. Returns a WUIT id, or `null` to hide the widget. |
| **WUIT** | **Widget UI Template.** Renders one specific variant. Id `wuit.<name>.<variant>`. |

---

## 4. Where this service sits

#### What's happening (plain English)

The mobile app never talks to Canvas directly. It talks to Kong, the company's API gateway, which checks the user's login token and then forwards the request to Canvas with a handful of extra headers describing who the user is. Canvas then turns around and calls fourteen other internal services (🔄 sixteen since 2026-12: canopy-service and midas are new, and FeatureLab is needed at startup) to collect the data it needs — the FX service for today's rate, the rewards service for the user's points balance, the workflow service for their KYC state, and eleven more, all listed in the dependency table below. It reads and writes its own small MySQL database (which holds the *configuration* of screens, not user data), uses a shared Redis for caching, listens on two SQS queues, publishes to Kafka, and writes to Firestore to poke the app when something changes.

#### How it works in code

Every outbound HTTP client is an OkHttp client configured from the `clients:` block in `src/main/resources/application.yml` (lines ~96–190). All the "IA-protocol" services share a base class that appends `/ia/v1/query` to the configured `path-prefix`.

#### Why it's built this way

> 💡 **Why:** the IA protocol exists so Canvas has *one* client shape rather than fourteen. Each upstream service exposes a single `POST .../ia/v1/query` endpoint taking `{userId, country, diasporaCountry, attributes:[…]}` and returning `{attributes:{name:{value|isError}}}`. Adding a new data source is a bean plus a config block, not a new bespoke client. The two exceptions — `cohort-service` and `prediction-service` — are plain REST and are called out in the config comments.

### 4.1 Context diagram

```mermaid
flowchart LR
    subgraph client["Client"]
        APP["Aspora mobile app<br/>Android / iOS"]
    end
    subgraph gw["Gateway"]
        KONG["Kong API gateway<br/>stamps x-user-id, x-country,<br/>x-diaspora-country"]
    end
    subgraph canvas["canvas-service (1 pod, EKS London)"]
        CV["Canvas"]
    end
    subgraph stores["Canvas-owned + shared stores"]
        MYSQL[("PostgreSQL (Aurora)<br/>16 config tables + 4 overlay tables")]
        REDIS[("Redis / ElastiCache<br/>attribute cache + dedupe + pubsub")]
    end
    subgraph queues["Messaging"]
        Q1[["SQS eventbus-canvas-ext-events-queue-prod-01"]]
        Q2[["SQS canvas-widget-interaction-events-prod-01.fifo"]]
        KAFKA[["Kafka topic prod-events-default"]]
        FS[("Firestore<br/>HOME_SCREEN_V3_UPDATED<br/>NAVBAR_UPDATED")]
    end
    subgraph deps["Upstream data services (IA protocol unless noted)"]
        WF["workflow-service"]
        GOB["goblin-service"]
        REW["reward-service"]
        APPS["app-server"]
        COH["cohort-service (REST)"]
        VER["verification-service"]
        FX["fx-api-service"]
        UV["user-vault"]
        WOP["workflow-op"]
        WEA["wealth-service"]
        BEN["beneficiary-service"]
        PRED["prediction-service (REST)"]
        USR["users-service"]
        MINI["minipit"]
    end

    APP -->|"POST /canvas/api/v1/screens/query"| KONG
    KONG --> CV
    ADMIN["canvas-admin-service"] -->|"/canvas/admin/api/v1/**"| CV

    CV --> MYSQL
    CV --> REDIS
    Q1 -->|"consume: external events"| CV
    CV -->|"produce"| Q2
    Q2 -->|"consume"| CV
    CV -->|"user.reached_home_screen"| KAFKA
    CV -->|"write doc keyed by userId"| FS
    FS -.->|"app listens, re-queries Canvas"| APP

    CV --> WF
    CV --> GOB
    CV --> REW
    CV --> APPS
    CV --> COH
    CV --> VER
    CV --> FX
    CV --> UV
    CV --> WOP
    CV --> WEA
    CV --> BEN
    CV --> PRED
    CV --> USR
    CV --> MINI
```

**What to look at:** the shape is a fan-out. One inbound request from Kong becomes up to a dozen parallel outbound IA calls plus MySQL and Redis reads. The Firestore arrow is the only place Canvas pushes *to* the client — it writes a timestamp document, the app has a live listener on it, and the app then re-issues a normal screen query. Canvas has no websocket and no push channel of its own.

### 4.2 Dependency table

Volumes and latencies below are real production measurements over the **last 7 days**, from Datadog APM spans (`service:canvas-service env:prod operation_name:okhttp.request`, grouped by `resource_name`). "Timeouts/7d" is from the same window filtered to `status:error`, grouped by `@error.type`.

| Dependency | Direction | Protocol | What we use it for | Calls/7d | p50 | p95 | p99 | Timeouts/7d | If it's down |
|---|---|---|---|---|---|---|---|---|---|
| **Kong** | inbound | HTTP | Auth + header stamping | — | — | — | — | — | Canvas receives nothing. Total outage of the surface. |
| **canvas-admin-service** | inbound | HTTP | Admin/config UI | 668 spans/7d total | — | — | — | — | Config can still be changed by curl. No user impact. |
| **workflow-service** | outbound | IA `POST /workflow/v2/admin/ia/v1/query` | KYC workflow counts | 36,534 | 5.67 ms | 8.13 ms | 16.69 ms | 8 | KYC-driven cards drop out; screen still renders |
| **goblin-service** | outbound | IA `POST /goblin-service/admin/ia/v1/query` | Pricing, competitor rates, guarantees, remittance history | 30,451 | 71.88 ms | 207.49 ms | 452.64 ms | 112 | FX/pricing cards drop out. Second-slowest dependency. |
| **prediction-service** | outbound | REST `GET /prediction/api/v1/me/contests` | Rate-prediction contest card | 22,390 | 9.92 ms | 22.09 ms | 50.15 ms | 5 | Prediction card falls back to the FX rates card (by design) |
| **reward-service** | outbound | IA `POST /reward/admin/ia/v1/query` | Referrals, offers, Aspora Cash, membership | 21,583 | 89.57 ms | 169.88 ms | 363.25 ms | **136** | Rewards cards drop out. Highest timeout count. |
| **app-server** | outbound | IA `POST /admin/ia/v1/query` | Active transfers, campaigns (🔄 free-transfer balance moved to midas) | 19,633 | 39.45 ms | 139.08 ms | 269.10 ms | 91 | Transfer-status cards drop out |
| **cohort-service** | outbound | REST `GET /cohort-service/api/v1/users/{id}/cohorts` | Raw cohort signals — **feeds layout resolution** | 17,869 | 3.24 ms | 5.67 ms | 18.08 ms | 0 | 🔥 user resolves to no cohorts → falls back to the `DEFAULT` layout for everyone |
| **verification-service** | outbound | IA `POST /verification-service/admin/ia/v1/query` | KYC status | 14,019 | 8.46 ms | 20.39 ms | 57.69 ms | 9 | KYC nudge cards drop out |
| **fx-api-service** | outbound | IA `POST /fx-api-service/admin/ia/v1/query` | Live rate, historical summary, rate alerts | 5,421 | 8.13 ms | 17.03 ms | 33.62 ms | 2 | FX rate card drops out |
| **user-vault** | outbound | IA `POST /user-vault/admin/ia/v1/query` | User vault attributes | 4,589 | 7.96 ms | 20.80 ms | 48.18 ms | 0 | Dependent cards drop out |
| **workflow-op** | outbound | IA `POST /workflow-op/admin/ia/v1/query` | NRI onboarding workflow state | 2,360 | 8.46 ms | 21.22 ms | 35.70 ms | 0 | NRI onboarding cards drop out |
| **wealth-service** | outbound | IA `POST /wealth/v1/admin/ia/v1/query` | Gold portfolio | 2,350 | **480.63 ms** | **1799.29 ms** | **2333.58 ms** | 2 | 🔥 Slowest dependency by an order of magnitude — see [§14.3](#143-the-wealth-service-latency-problem) |
| **beneficiary-service** | outbound | IA `POST /beneficiary-service/admin/ia/v1/query` | Recipient info | 741 | 8.80 ms | 24.41 ms | 34.99 ms | 0 | `recipients_info` degrades. 🔄 The empty-host default no longer fails soft: per the `application.yml` comments the URL must be set, and in stg and prod an empty breaker URL stops startup |
| **cohort-service (resolve)** | outbound | REST `GET .../composite-cohorts/resolve` | Promo screen winner | 587 | 5.67 ms | 9.54 ms | 13.94 ms | 0 | Promo screen serves its navigation fallback |
| **users-service** | outbound | IA | Diaspora-country fallback (`user_details`) | ❓ not separable in span data — shares an ALB resource path with others | — | — | — | — | Diaspora country stays blank → default `IN` applies |
| **minipit** | outbound | IA `POST /minis/admin/ia/v1/query` | Centhealth lead details | ❓ not separately visible in 7d spans | — | — | — | — | One card drops out |
| **canopy-service** (🔄 new) | outbound | IA `/canopy/v1/admin` | `banking_onboarding_status` | not measured | — | — | — | — | Banking-onboarding cards drop out (inferred). Has a circuit breaker |
| **midas** (🔄 new) | outbound | REST `GET /midas/internal/api/v1/users/{id}/wallets/FREE_TRANSFER` | `free_transfer_balance`, `free_transfer_expiry_info` (always wins over app-server) | not measured | — | — | — | — | Free-transfer cards degrade (inferred). **No circuit breaker** |
| **FeatureLab** (🔄 new) | outbound | HTTP | Runtime mode of each circuit breaker (`cb.<breaker>.mode`) | not measured | — | — | — | — | Needed at startup (`.FEATURELAB_SERVICE_URL`) |
| **PostgreSQL** (🔄 Aurora since #438. The figures in this row describe the earlier MySQL `vance-core-prod-london-01-common-mysql-1`) | outbound | JDBC/JDBI | All config tables + engagement counters | 129,794 query spans | ~0.9 ms | ~1.9 ms | ~2.1 ms | 0 | 🔥 Total outage after L1 caches expire (30 min) |
| **Redis / ElastiCache** (`vance-core-prod-london-01-common-cache-1`) | outbound | RESP | Attribute cache, impression dedupe, L1 eviction pub/sub | 509,107 query spans | ~1.1 ms | ~1.7 ms | ~2.8 ms | 0 | Degraded: every attribute becomes a live fetch (fail-open) |
| **SQS × 2** | both | AWS SDK | External-event invalidation; impression ingest | 37,993 `aws.http` spans | — | — | — | 0 DLQ | Cache staleness grows; impressions stop counting |
| **Kafka** (`prod-events-default`) | outbound | Kafka | `user.reached_home_screen` analytics event | 11,278 produces | 2.87 ms | 4.03 ms | 9.35 ms | 0 | Event lost; screen unaffected (wrapped in try/catch) |
| **Firestore** | outbound | gRPC `google.firestore.v1.Firestore/Commit` | Live screen/navbar refresh signal | 6,267 | 35.70 ms | 130.98 ms | 184.03 ms | 0 | App stops auto-refreshing; next manual pull still works |
| **AWS Parameter Store / Secrets Manager** | outbound | AWS SDK | Config + secrets at boot | 18 `Ssm.GetParametersByPath`, 10 `SecretsManager.GetSecretValue` /7d | 37.15 ms / **531.18 ms** | 97.03 ms / 575.43 ms | — | 0 | Pod cannot start ([§17.3](#173-configuration-reference)) |

**How to read this:** the top three by volume (workflow, goblin, prediction) each run at roughly 1.5–2× the inbound screen request rate, because a single screen fans out to several of them. Latency is what matters, not volume: `goblin-service` at p99 452 ms and `wealth-service` at p99 2.33 s are the two that can meaningfully move Canvas's own p99. A healthy day has ~50 total downstream timeouts; 365 over 7 days is the current normal.

> ⚠️ **Gotcha:** the `okhttp` default timeout is **5 seconds** for connect, read and write (`clients.okhttp.default-config.timeout`, application.yml), with **`retry-attempts: 0`**. A slow dependency does not get retried; it times out and the widget that needed it disappears. That is the intended degradation, but it means a dependency at p99 2.3 s is only ~2× away from silently dropping cards.

### 4.3 Timeout and retry policy

| Setting | Value | Source |
|---|---|---|
| OkHttp connect timeout | 5 s | `application.yml` `clients.okhttp.default-config.timeout.connect-timeout-seconds` |
| OkHttp read timeout | 5 s | same, `read-timeout-seconds` |
| OkHttp write timeout | 5 s | same, `write-timeout-seconds` |
| OkHttp call timeout | 0 (disabled) | same, `call-timeout-seconds` |
| OkHttp retries | **0** | same, `retry.retry-attempts` |
| OkHttp retry on connection failure | true | same, `retry.retry-on-connection-failure` |
| OkHttp idle connections | 50, keep-alive 3 min | same, `pool` |
| Redis command timeout | 500 ms | `spring.data.redis.timeout` |
| Redis connect timeout | 500 ms | `spring.data.redis.connect-timeout` |
| MySQL connection timeout | 5000 ms | `app.database-configuration.connection-timeout` |
| SQS `maxReceiveCount` | 2 (one retry, then DLQ) | `ExternalEventsHandler` Javadoc; queue-side config |
| SQS visibility timeout | ~60 s | `ExternalEventsHandler` Javadoc — ❓ not set in this repo; queue-side |


---

## 5. Architecture overview

### 5.1 Runtime shape

#### What's happening (plain English)

Canvas is a single Java web application in a Docker container, running as **one pod** on the production Kubernetes cluster in London. That one pod handles all traffic — about 28 requests a second on average, peaking at 62. It also runs two background loops that pull messages off two queues. It keeps a lot of its configuration in memory (loaded at startup), so most requests never touch the database at all.

#### How it works in code

| Property | Value | Source |
|---|---|---|
| Language / runtime | 🔄 Java **25**, base image `441250065216.dkr.ecr.ap-south-1.amazonaws.com/golden-base-images/java-runtime:25` (JRE). First edition: Java 21, `eclipse-temurin:21-jdk` | `build.gradle` toolchain; `Dockerfile` |
| Framework | 🔄 Spring Boot **3.5.16** (was 3.4.4). java-commons 3.7.0 (was 3.3.16), vance-commons 2.8.34 (was 2.8.6) | `build.gradle` |
| HTTP server | Embedded Tomcat, port **8069**, context path **`/canvas`** | `application.yml` `server.port`, `server.servlet.context-path` |
| Concurrency | **Virtual threads enabled** (`spring.threads.virtual.enabled: true`) | `application.yml` |
| Tomcat threads | max 200, min-spare 10, max-connections 8192, accept-count 200 | `application.yml` `server.tomcat` |
| JVM flags | `-XX:MaxRAMPercentage=${MAX_RAM_PERCENTAGE} -XX:+UseG1GC -XX:MaxGCPauseMillis=${MAX_GC_PAUSE_MS} -XX:+UseStringDeduplication -XX:+UseContainerSupport -Dlogging.level.root=info` (🔄 the RAM and GC-pause values are now build args `MAX_RAM_PERCENTAGE` and `MAX_GC_PAUSE_MS`, with defaults 50.0 and 100) | `Dockerfile` `JAVA_TOOL_OPTIONS` |
| APM | 🔄 None in the image since #414 (`af146454`, 2026-11-10). The Dockerfile comment points to Odigos through k8s-manifests. First edition: dd-java-agent 1.56.1 | `Dockerfile` |
| Graceful shutdown | `server.shutdown: graceful`, 30 s drain | `application.yml` |
| Response compression | gzip for `application/json` over 1024 bytes | `application.yml` `server.compression` |
| Prod pods | **1** (min = max = 1 across 168 samples/7d) | `kubernetes.pods.running{kube_deployment:canvas-service,env:prod}` |
| Prod CPU request / limit | 2 cores / 2 cores | `kubernetes.cpu.requests`, `kubernetes.cpu.limits` |
| Prod memory limit | 4 GiB (4,294,967,296 B) | `kubernetes.memory.limits` |
| Prod cluster | `vance-core-prod-london-01-application-cluster` (EKS, eu-west-2) | `kube_cluster_name` tag on prod series |

#### Why it's built this way

> 💡 **Why virtual threads.** A screen request is almost entirely I/O wait: up to a dozen concurrent HTTP calls to other services. `AttributesFetcher` submits one task per *source* onto a virtual-thread executor, so total latency is `max(source latency)` rather than `sum(source latency)`. With platform threads, 200 Tomcat threads × a dozen blocking calls each would exhaust the pool at trivial load. This is why prod CPU sits at 0.014–0.142 cores against a 2-core limit while serving 28 rps — the pod is almost entirely idle, waiting.

> 🔥 **Incident risk: one pod.** Verified over 7 days: `kubernetes.pods.running{kube_deployment:canvas-service,env:prod}` never leaves 1. There is no rolling-update headroom, no AZ redundancy, and no capacity to absorb a pod eviction. `kubernetes.containers.restarts` has been **0** for 30 days, so this has not bitten yet — but every deploy is a full outage of the surface for the duration of pod replacement, and any node drain is the same. This is the single highest-value thing to change.

### 5.2 Layering

```mermaid
flowchart TD
    subgraph L1["Edge"]
        C["@RestController<br/>ScreenController, WidgetController,<br/>NavbarController, PromoScreenController,<br/>WidgetInteractionController, 17 Admin*Controller"]
        CAR["ContextArgumentResolver<br/>header → SecureUserDeviceRichContext"]
        EX["CanvasExceptionHandler<br/>@ControllerAdvice"]
    end
    subgraph L2["Orchestration"]
        SO["ScreenOrchestrator"]
        NO["NavbarOrchestrator"]
        PO["PromoScreenOrchestrator"]
    end
    subgraph L3["Resolution"]
        UCR["UserCohortResolver"]
        LR["LayoutResolver"]
        LSR["LayoutSkeletonResolver"]
        WR["WidgetResolver"]
        WRTR["WidgetRuleTemplateResolver (Phase 1)"]
        WUITH["WidgetUiTemplateHydrator (Phase 2)"]
        CTA["ComponentTreeAssembler"]
    end
    subgraph L4["Generation"]
        CODE["Java WRTs / WUITs<br/>(deleted in #430)"]
        CFG["Config engine<br/>WrtRuleEvaluator + ComponentBindingResolver"]
    end
    subgraph L5["Data access"]
        AF["AttributesFetcher<br/>17 IAttributeSource beans"]
        ACL["AttributeCacheLayer (Redis)"]
        L1C["L1 Caffeine caches (13)"]
        DAO["10 JDBI DAOs"]
    end
    subgraph L6["Infrastructure"]
        MY[("MySQL")]
        RD[("Redis")]
        HTTP["OkHttp clients"]
    end

    C --> CAR
    C --> SO & NO & PO
    C -.throws.-> EX
    SO --> UCR & LR & LSR & WR & CTA
    NO --> UCR
    WR --> WRTR --> WUITH
    WRTR --> CODE & CFG
    WUITH --> CODE & CFG
    WRTR --> AF
    WUITH --> AF
    AF --> ACL --> RD
    AF --> HTTP
    LR --> L1C
    LSR --> L1C
    L1C --> DAO --> MY
```

**What to look at:** the only two paths to the outside world are `AttributesFetcher → OkHttp` (business data) and `L1 cache → JDBI DAO → MySQL` (configuration). Everything in the Resolution layer is pure orchestration over those two. That separation is why the widget-preview and screen-preview admin endpoints can run the *exact* production flow with a different attribute provider swapped in ([§10.7](#107-flow-admin-preview--post-adminapiv1widgetspreview-and-screenspreview)).

### 5.3 Request lifecycle

#### What's happening (plain English)

A request lands on the load balancer, gets forwarded to the one pod, passes through a couple of servlet filters that pull out tracking identifiers and turn the HTTP headers into an object describing the user, hits the controller, runs the orchestration, and comes back as JSON. If anything throws, one global handler turns it into a consistent error shape.

#### How it works in code

1. **ALB → Tomcat** on `:8069`, path `/canvas/**`.
2. **`TrackingFilter`** (highest precedence, from `springboot-commons`) reads `x-request-id` and `x-device-id`, generating a UUID (hyphens stripped) for the former if absent, and puts `x-txn-id`, `x-req-id`, `x-device-id` into the SLF4J MDC. Documented in `documentation/guides/CLOUDWATCH_LOG_SEARCH.md`.
3. **`RequestResponseLoggingFilter`** logs one `Incoming Request:` line with method, URI and all headers (with `authorization` masked).
4. **Spring Security** — `SecurityConfig.securityFilterChain` (`config/SecurityConfig.java:23`) disables CSRF, sets `SessionCreationPolicy.STATELESS`, and **permits all requests** (`auth.requestMatchers("/**").permitAll()`, line 30). See [§16](#16-security-privacy--compliance).
5. **`ContextArgumentResolver`** (`common/context/resolver/ContextArgumentResolver.java`) binds headers to a `SecureUserDeviceRichContext` parameter using the `@HeaderField` annotations on that class. Missing a `required = true` header throws `MissingHeaderException` → HTTP 400.
6. **Controller** → orchestrator → response.
7. **`CanvasExceptionHandler`** (`exception/CanvasExceptionHandler.java`) catches everything.

The header contract, from `SecureUserDeviceRichContext.java` and its parent `SecureUserContext`:

| Header | Required | Field | Notes |
|---|---|---|---|
| `x-user-id` | yes | `userId` | From Kong / JWT |
| `x-country` | yes | `countryCode` | Send country, e.g. `GB`, `AE` |
| `x-app-platform` | yes | `platformRaw` → `getPlatform()` | `ANDROID` / `IOS` / `WEB`; parsed via `PlatformType.safeValueOf` (null on unknown, does not throw) |
| `x-request-id` | no | auto UUID | Correlation id |
| `x-diaspora-country` | no | `diasporaCountryCode` | Falls back to a live users-service lookup, then to `IN` |
| `x-app-version-name` | no | `appVersion` | Drives all version gating |
| `x-session-id` | no | `sessionId` | **Required by `POST /api/v1/widgets/events` only** — validated in the controller, line 45–47 |
| `x-device-id` | no | MDC only | Present for user APIs, absent for admin |

> ⚠️ **Gotcha:** the Javadoc on `SecureUserDeviceRichContext` says the app-version header is `x-app-version`. The annotation on line 53 says `x-app-version-name`. **The annotation wins.** The CloudWatch guide agrees with the annotation. If version gating "doesn't work", check the header name first.

#### Why it's built this way

> 💡 **Why `permitAll`.** Every Aspora service sits behind Kong, which does authentication once and stamps identity headers. Duplicating JWT validation in fourteen services was rejected. The consequence is that Canvas has no defence in depth: anything that can reach the pod's port can call any endpoint, including the ~90 admin ones. See [§16.1](#161-authentication-and-authorisation).

### 5.4 ADR-style summary of the major design decisions

| # | Decision | Alternatives considered | Why | Consequence if reversed |
|---|---|---|---|---|
| **ADR-1** | Screens are described by **database rows**, not code | Hardcode in app; hardcode in server | App-release latency (weeks) vs config latency (seconds) | Lose the whole point of the service |
| **ADR-2** | Split **WRT (which) from WUIT (how)** | One generator per widget | Rules are testable without rendering; a WUIT is reusable M:N across WRTs; maps 1:1 onto the future config schema | 4 FX-card variants become 4 near-duplicate classes |
| **ADR-3** | **Two-phase** attribute fetching | Fetch everything up front | A WRT that hides its widget must not have cost a fetch. Phase 2 fetches only the delta the *chosen* WUITs need | Over-fetch on every request; a hidden widget still costs its dependency call |
| **ADR-4** | WRT returning **`null` filters the widget** (not an error) | Exceptions; a separate "visible" predicate | Hiding is the *normal* case, not a failure. Keeps error metrics clean | Every hidden card looks like a failure in telemetry |
| **ADR-5** | Cache the **resolved layout tree**, not individual components | Per-component cache | The expensive part is the BFS walk, not the row read. A warm hit costs zero queries | Every request pays 3–4 batched queries |
| **ADR-6** | **Whole-cache invalidation** on any skeleton write | Reverse index from component → layouts | Writes are rare admin operations; re-warming is ~3 batched queries per layout. Sidesteps maintaining a reverse index | Need to build and keep correct a component→layout index |
| **ADR-7** | Config engine is **per-user flag-gated**, code path retained. 🔄 *Superseded in 2026-12:* #427 and #430 removed the flag and the code path | Big-bang cutover | A config bug affects one whitelisted user, not the fleet. Kill switch is a single DB row | No safe rollback for a bad config row. 🔄 Rollback is now "activate an older version" |
| **ADR-8** | Config tables live in **L1 Caffeine, warmed at startup** | Lazy load; Redis | Platformisation roughly doubled per-request DB fan-out (5–6 → 11–12 queries), and most additions are whole-table reads independent of the request | First request after a deploy pays 12 queries |
| **ADR-9** | Impression dedupe is **Redis SETNX**, not SQS content dedupe | SQS `messageDeduplicationId` content hash | Legitimate repeat impressions inside SQS's 5-minute window must still flow. Dedupe is per (user, session, key, type), 30-min TTL | Real impressions silently dropped |
| **ADR-10** | Canvas owns its **SQS receive loop** rather than using the commons `EventConsumer` | commons `EventConsumer` | That class builds its routing map in its *constructor* from a fixed event list, so a new `event_registry` row needed a restart and a mis-subscribed queue was invisible | New event registrations need a pod restart |
| **ADR-11** | Live refresh is a **Firestore document write**, not a push | Websocket; APNs/FCM | Reuses the app's existing Firestore listener; no new connection state in Canvas | Canvas has to own a push channel |

---

## 6. Codebase tour

> 🔄 **2026-12-21:** 761 main and 221 test Java files (901 and 218 at the first edition). `widget_generators/` has 26 files (was 294): only `ConfigBased*` adapters and 2 abstract classes. `documentation/widgets/` and `WIDGET_GENERATOR.md` are removed, and `reference/widgets` has 33 files. New packages: `overlay/` and `navbar/service/`. There are 36 widget types (was 28). The new ones are `nav_tag`, `nba_action_card_v2`, `product_balance_card`, `rate_send_card`, `reveal_rate_banner`, `send_card`, `trend_card` and `wealth_card`. New transformer: `transformer.select`.

901 Java files under `src/main/java`, 218 under `src/test/java`.

### 6.1 Top level

```
canvas/
├── build.gradle                  Spring Boot 3.4.4, Java 21, dependency pins
├── settings.gradle               rootProject.name = 'canvas'
├── Dockerfile                    temurin 21, dd-java-agent, OpenMetrics labels
├── canvas-dashboard.json         Datadog dashboard h4n-t3u-kgr, as code
├── CLAUDE.md                     repo conventions
├── documentation/                ~120 markdown files — the real knowledge base
│   ├── TRD.md                    architecture (loaded by CLAUDE.md)
│   ├── CONTRACT.md               2,109-line client wire contract
│   ├── SERVICE_DOCUMENTATION.md  older service overview (partly stale — see §19)
│   ├── PLATFORMISATION.md        config-engine programme status
│   ├── concepts/                 19 conceptual docs (caching, cohorts, cooldown, gating…)
│   ├── guides/                   22 how-to guides (registration flows, metrics, logs)
│   ├── reference/engine/         the config DSL reference (11 files)
│   ├── reference/widgets/        per-widget wire contracts (23 files)
│   └── widgets/                  per-widget architecture notes (20 files)
├── scripts/                      historical registration curl scripts + run logs
└── src/
    ├── main/java/com/aspora/api/canvas/
    ├── main/resources/
    │   ├── application.yml       base config
    │   ├── application-{local,stg,prod}.yml
    │   ├── db/migration/V002..V020  Flyway-shaped DDL — NOT auto-applied (see §7.9)
    │   └── logback.xml
    └── test/
```

> ⚠️ **Gotcha:** `CLAUDE.md` says *"Never use scripts as a source of truth for what's currently registered."* The files in `scripts/` are historical artifacts of past registration runs. To know what is live, query the admin GET APIs.

### 6.2 Main source packages

| Package | Purpose | Key entry points |
|---|---|---|
| `assembler/` | Turns skeleton + resolved widgets into the response tree. Visitor pattern shared between assemble and validate. | `ComponentTreeAssembler`, `AssembleVisitor`, `ValidateVisitor`, `ComponentTreeValidator`, `HeaderSectionValidator` |
| `attribute_fetcher/` | Everything about pulling business data | `AttributesFetcher`, `AttributeProvider` (interface), `FetchedAttributes`, `AttributeRequirement` |
| `attribute_fetcher/attribute_sources/` | 17 `IAttributeSource` beans, one per upstream service, + `AttributeSourceProvider` (registry-or-legacy routing) and `AttributeSourceCatalog` | `FxServiceAttributeSource`, `GoblinServiceAttributeSource`, … |
| `attribute_fetcher/cache/` | Redis attribute cache: key generation by scope, policy resolution, read/write | `AttributeCacheLayer`, `AttributeCacheKeyGenerator`, `AttributeCachePolicyProvider` |
| `attribute_fetcher/invalidation/` | External-event → cache eviction pipeline | `AttributesUpdateHandler`, `EventMappingResolver`, `EventOutcomeReporter`, `EventWireTree`, `EventInvalidationMetrics` |
| `attribute_schema/` | The typed-fields schema model for `attribute_registry.definition` | — |
| `client/` | 15 OkHttp client packages, one per upstream | `GoblinServiceClient`, `CohortServiceClient`, … |
| `common/context/` | Header → context binding | `SecureUserDeviceRichContext`, `ContextArgumentResolver`, `@HeaderField` |
| `components/` | The response model: layout, section, widget group, 28 widget types, and shared sub-components | `BaseComponent`, `BaseWidget`, `Layout`, `Section`, `WidgetGroup` |
| `config/` | Spring config: security, metrics AOP, database, OkHttp, executors | `SecurityConfig`, `MetricsAopConfig` |
| `config_model/wrt`, `config_model/wuit` | The Java model of the JSON config bodies (`rule_config`, `template_config`) | — |
| `controller/` | 19 controllers (2 public, 1 test, 16 admin) | `ScreenController`, `WidgetController`, `Admin*Controller` |
| `dao/` | 10 JDBI SQL-object DAOs | `ComponentSkeletonDao`, `WrtConfigDao`, `LayoutResolutionDao`, … |
| `di/` | Bean wiring: datasource, jdbi, objectmapper, okhttp, firebase, IA, serde, clock | `JdbiConfig`, `FireBaseDi`, `ClockConfig` |
| `engine/` | **The config DSL interpreter.** Condition ops, operand resolution, semantic types, transformers, component bindings | `WrtRuleEvaluator`, `ComponentBindingResolver`, `OperandResolver`, `TransformerRegistry`, `SemanticTypeHandlerRegistry` |
| `events/` | Outbound Kafka analytics event | `ScreenEventProducer`, `HomeScreenEventCache` |
| `exception/` | Error taxonomy + global handler | `CanvasErrorTemplate`, `CanvasExceptionHandler`, `ErrorStructure` |
| `models/` | JDBI row models for the config tables | `LayoutResolution`, `WrtConfigRecord`, `ComponentSkeletonRecord`, … |
| `navbar/` | Self-contained bottom-nav vertical: controller, orchestrator, resolver, DAOs, models | `NavbarOrchestrator`, `NavbarResolver`, `NavbarAssembler` |
| `promo/` | Self-contained promo-screen vertical | `PromoScreenOrchestrator`, `PromoScreenAssembler`, `PromoCohortResolver` |
| `repository/` | Thin repository wrappers over DAOs | — |
| `rule_engine/` | The **cohort** rule engine (boolean expressions over raw cohorts). Distinct from `engine/`. | — |
| `server/cache/` | Redis client wrapper + the L1 Caffeine framework (warm, evict, cross-pod pub/sub) | `RedisClient`, `L1CacheWarmer`, `L1CacheEvictionPublisher/Subscriber`, `L1CacheRegistry` |
| `server/circuit_breaker/` | Resilience4j wrapper — currently used for the cache | `CircuitBreakerManager`, `CircuitBreakerType` |
| `server/sqs/` | External-events queue consumer | `ExternalEventsConsumer`, `ExternalEventsHandler`, `SqsConfig` |
| `service/` | Business services + all the cache-service wrappers for config tables | `LayoutResolver`, `LayoutSkeletonResolver`, `UserCohortResolver`, `ComponentSkeletonService`, `*CacheService`, `ConfigEngineFeatureFlagService` |
| `service/orchestrators/` | `ScreenOrchestrator` — the top-level screen flow | |
| `service/raw_cohort_provider/` | Pluggable raw-cohort signal providers | `RawCohortProviderFactory` |
| `skeletons/` | The stored skeleton model | `LayoutSkeleton`, `SectionSkeleton`, `WidgetGroupSkeleton`, `SkeletonItem`, `SkeletonItemType` |
| `widget_engagement/` | The impression/cooldown vertical: ingest controller, SQS producer + consumer, Redis dedupe, MySQL counters, cooldown filter | `WidgetInteractionController`, `WidgetInteractionProducer/Consumer/Dispatcher/Dedupe`, `WidgetCooldownManager` |
| `widget_generators/` | 62 Java WRTs and 98 Java WUITs, plus the two-phase core | `WidgetResolver`, `WidgetRuleTemplateResolver`, `WidgetUiTemplateHydrator`, `WidgetGeneratorResolver` |

### 6.3 Where to look when you need to change X

| I need to… | Go to |
|---|---|
| Change what a card says | Usually a `wuit_config` row via `POST /admin/api/v1/wuit-configs` — **not** code. If the widget is still Java: `widget_generators/<name>/template/*Template.java` |
| Change when a card appears | `wrt_config.rule_config` via `POST /admin/api/v1/wrt-configs`, or `widget_generators/<name>/rule/*RuleTemplate.java` |
| Change the order of cards on a screen | `component_skeletons` row for the layout/section, via `POST /admin/api/v1/components` |
| Target a screen at a new country or cohort | `POST /admin/api/v1/layout-resolutions` |
| Add a new data field to a card | Register an attribute (`POST /admin/api/v1/attribute-registry`), which may require the upstream service to expose it via IA first |
| Add a whole new upstream data source | New `IAttributeSource` bean + a `clients.<name>` block in `application.yml` + Parameter Store keys. **This is a deploy.** |
| Make a card refresh when something happens | `POST /admin/api/v1/event-registry` + attribute triggers |
| Gate something to an app version | `PUT /admin/api/v1/app-version-boundaries` then reference the boundary from the WRT envelope |
| Add a metric | `documentation/guides/METRICS.md` §7 — usually one `@Timed` annotation |
| Change the bottom nav | `/admin/api/v1/navbar/**` |
| Debug "why isn't my widget showing" | `documentation/reference/engine/resolution.md` — the gate → cap → fetch → dependency-order → ladder sequence |

### 6.4 Conventions the codebase follows

| Convention | Detail |
|---|---|
| Lombok everywhere | `@Slf4j @Service @RequiredArgsConstructor @FieldDefaults(level = PRIVATE, makeFinal = true)` is the standard class header. Constructor injection via final fields, no `@Autowired`. |
| JSON naming | Java camelCase auto-serialises to snake_case via a global `ObjectMapper` config in `di/objectmapper/`. **Do not add `@JsonProperty`.** |
| Null policy | `spring.jackson.default-property-inclusion: non_null` globally, but component models each carry their own `@JsonInclude` — there is no single global rule for the component tree. |
| Registration | `@Service` on a WRT/WUIT auto-registers it into `WidgetRuleTemplateGeneratorFactory` / `WidgetUiTemplateGeneratorFactory` via Spring's `List<T>` injection. No manual registry edit. |
| ID prefixes | `layout.`, `section.`, `wg.`, `wrt.`, `wuit.` |
| Package per widget | `widget_generators/{widget}/{rule,template,helpers}/` |
| Helpers are data-only | A `{Widget}Helper` parses attributes and evaluates predicates. It **never** builds UI — UI builders live on the domain base WUIT class. (`documentation/guides/WIDGET_GENERATOR.md` §6–§7) |
| Metric naming | `canvas.{domain}.{operation}` — `documentation/guides/METRICS.md` §6 |
| Branch workflow | Feature branches off `stage-env`; PRs target `stage-env`; **never PR directly to `master`**. `master` is what deploys to production. |
| Comments | Unusually dense and unusually good. Most non-obvious decisions are explained in Javadoc at the point of the decision. Read them. |

---

## 7. Data layer

### 7.1 What stores exist

#### What's happening (plain English)

Canvas has three places it keeps things. **PostgreSQL** (🔄 MySQL until #438) holds the configuration of every screen — which cards exist, what they say, who sees them. It is small, it changes rarely, and almost all of it is loaded into the pod's memory at startup. **Redis** holds two short-lived things: cached copies of business data pulled from other services (so we do not ask the FX service for today's rate on every single request), and one-per-session markers used to count widget impressions. **Firestore** is not really a store for Canvas — it writes one timestamp document per user to poke the mobile app into refreshing.

#### How it works in code

| Store | Technology | Hosting | What lives there | Why this technology |
|---|---|---|---|---|
| **PostgreSQL** (🔄 since #438, 2026-12-09; MySQL 8 at the first edition) | PostgreSQL via JDBI 3.41 + HikariCP, driver `org.postgresql:postgresql`. Upserts use `ON CONFLICT … DO UPDATE` (`EXCLUDED.*`), JSON binds use `Types.OTHER` | Aurora PostgreSQL. URL `jdbc:postgresql://${.POSTGRES_DB_HOST}:5432/${.POSTGRES_DB_NAME}`, credentials `POSTGRES_DB_USERNAME` / `POSTGRES_DB_PASSWORD`. The prod cluster id is not in the repo | 16 configuration tables + 1 counter table + 4 overlay tables (V022–V024) | Relational config with versioning and uniqueness constraints. JDBI (not JPA) because every query is hand-written and the models are flat rows. |
| **Redis** | Spring Data Redis / Lettuce | Shared ElastiCache `vance-core-prod-london-01-common-cache-1:6379/0` (confirmed from the span resource name `CONNECT:VANCE-CORE-PROD-LONDON-01-COMMON-CACHE-1.INTERNAL.GENORIM.XYZ:6379/0`) | Attribute value cache (`canvas:attr:*`), impression dedupe markers (`dedupe:*`), L1 cache-eviction pub/sub | TTL-native, shared across pods, cheap |
| **Caffeine (in-process)** | Caffeine 3.1.8 | Pod heap | 12 named L1 caches over the config tables (🔄 `Canvas_featureFlag` removed) | Zero-network reads of data that changes a few times a week |
| **Firestore** | Firebase Admin SDK 9.2.0 | GCP | One document per user in `HOME_SCREEN_V3_UPDATED` and `NAVBAR_UPDATED`, payload `{timestamp}` | The app already has a Firestore listener; no new transport needed |

Connection pool (`application.yml` `app.database-configuration`):

| Setting | Value |
|---|---|
| pool-name | `canvas-pool` |
| initial / min / max pool size | 5 / 5 / **30** |
| connection-timeout | 5000 ms |
| max-life-time | 1,800,000 ms (30 min) |
| max-idle-time | 600,000 ms |
| keep-alive-time | 600,000 ms |
| test-statement | `SELECT 1` |

> 💡 **Why:** the `SELECT ?` query that shows up 33,352 times in 7 days of prod spans is Hikari's `SELECT 1` keep-alive, not application traffic. Do not chase it.

Redis pool (`spring.data.redis.lettuce.pool`): max-active 20, max-idle 10, min-idle 2, max-wait 1500 ms. Command and connect timeouts are both **500 ms**.

#### Why it's built this way

> 💡 **Why no ORM.** Every table here is flat: scalar columns plus one or two opaque JSON blobs. JDBI's SQL-object DAOs make the actual SQL visible in the code, which matters because those exact query strings are what you see in Datadog APM as `resource_name`. You can go from a slow span straight to the DAO method.

> ⚠️ **Gotcha:** the JSON columns are serialised by Jackson with **no schema in the database**. Renaming a Java field on a model that maps to a JSON column silently nulls that field for every existing row — the column is opaque text to MySQL, so nothing fails. See [§19](#19-known-issues-tech-debt--gotchas).

### 7.2 Full schema

All DDL is in `src/main/resources/db/migration/`. **Flyway does not run** — these files are audit artifacts and the DDL is applied by hand (stated explicitly in the header comment of `V011`, `V012`, `V013`). Every table uses `TIMESTAMP(6)` for audit columns with `DEFAULT CURRENT_TIMESTAMP(6)` and `ON UPDATE CURRENT_TIMESTAMP(6)` on `updated_at`.

#### 7.2.1 `component_skeletons` — the structure of every screen

`V002__create_component_skeletons.sql`

| Column | Type | Null | Default | Meaning | Example |
|---|---|---|---|---|---|
| `id` | BIGINT AUTO_INCREMENT | no | — | Surrogate PK; also the version ordinal (higher = newer) | `4127` |
| `component_id` | VARCHAR(255) | no | — | The logical id, stable across versions | `layout.home` |
| `component_type` | VARCHAR(50) | no | — | `LAYOUT` / `SECTION` / `WIDGET_GROUP` | `LAYOUT` |
| `is_active` | BOOLEAN | no | `FALSE` | Exactly one row per `component_id` should be true | `1` |
| `created_by` | VARCHAR(255) | yes | NULL | Actor identifier | `apurva.verma@aspora.com` |
| `updated_by` | VARCHAR(255) | yes | NULL | Actor on last update | `NULL` |
| `skeleton` | JSON | no | — | The body: `{items:[{item_type,item_id}], header?, footer_items?}` | see below |
| `created_at` | TIMESTAMP(6) | no | now | | `2026-08-27 05:21:03.412` |
| `updated_at` | TIMESTAMP(6) | no | now, on update | | |

Indexes: PK `id`; `idx_component_id_active (component_id, is_active)`; `idx_type_active (component_type, is_active)`.

Sample `skeleton` for a layout:
```json
{
  "header":       { "item_type": "SECTION", "item_id": "section.product_summary" },
  "items": [
    { "item_type": "WIDGET_RULE",  "item_id": "wrt.fx_rates_card" },
    { "item_type": "WIDGET_GROUP", "item_id": "wg.quick_actions" },
    { "item_type": "SECTION",      "item_id": "section.offers" }
  ],
  "footer_items": [ { "item_type": "WIDGET_RULE", "item_id": "wrt.partners_info" } ]
}
```

> ⚠️ **Gotcha:** `header` and `footer_items` are **not** in `items`. `LayoutSkeletonResolver.extractNextLevel` (line 205–211) has an explicit special case to seed the header section id into the BFS frontier, and `extractFooterItems` (line 147) special-cases the footer. If you add a third out-of-band region, the BFS will not find it.

> ⚠️ **Gotcha:** a footer item that is **not** `WIDGET_RULE` is silently skipped with a `log.warn` (`LayoutSkeletonResolver.java:121–124`). The footer is a flat widget list only.

#### 7.2.2 `layout_resolution` — who gets which screen

Created before `V002` (the `V001` file is not in the repo); columns reconstructed from `models/LayoutResolution.java`, the DAO SQL visible in production spans, and `V004`/`V006`/`V009`/`V010`.

| Column | Type | Null | Default | Meaning | Example |
|---|---|---|---|---|---|
| `id` | BIGINT AUTO_INCREMENT | no | — | PK | `312` |
| `cohort_name` | VARCHAR | no | — | Composite cohort this row targets; `DEFAULT` is the catch-all | `PLUS_MEMBER` |
| `country` | VARCHAR(10) | no | — | Send country | `GB` |
| `diaspora_country` | VARCHAR(10) | no | `'IN'` | Receive/origin country (added `V010`) | `IN` |
| `screen_name` | VARCHAR | no | — | Which screen | `HOME` |
| `layout_id` | VARCHAR | no | — | The `component_skeletons.component_id` to serve | `layout.home.plus` |
| `priority` | INT | no | `0` | Higher wins (added `V006`) | `100` |
| `version_gate` | JSON | yes | NULL | `AppVersionGate` — min/until per platform (added `V004`) | `{"android":{"min":"8.9.0"}}` |
| `is_active` | TINYINT(1) | no | `1` | Soft delete (added `V009`) | `1` |
| `created_at` / `updated_at` | TIMESTAMP(6) | no | now | | |

Indexes: PK `id`; `uq_layout_screen_country_diaspora_cohort (screen_name, country, diaspora_country, cohort_name)` UNIQUE — its prefix also serves the read path, which is why `V010` dropped the separate `idx_layout_resolution_lookup`.

The production read query (exactly as it appears in APM, 1,852 executions/7d):
```sql
SELECT id, cohort_name, country, diaspora_country, screen_name, layout_id, priority,
       version_gate, is_active, created_at, updated_at
FROM layout_resolution
WHERE screen_name = ? AND country = ? AND diaspora_country = ? AND is_active = ?
ORDER BY priority DESC, id ASC
```

> ⚠️ **Gotcha:** `cohort_name` is part of the uniqueness tuple. Re-targeting a layout at a different cohort is a **create + retire**, not an update — a `PUT` that changes `cohort_name` collides with the unique index.

#### 7.2.3 `composite_cohort_definitions` — the cohort rules

`V005__split_cohort_definitions.sql`, `V009` added `is_active`.

| Column | Type | Null | Default | Meaning | Example |
|---|---|---|---|---|---|
| `id` | BIGINT AUTO_INCREMENT | no | — | PK | `44` |
| `composite_cohort_name` | VARCHAR(100) | no | — | The name layouts target | `PLUS_MEMBER` |
| `rule_expression` | JSON | yes | NULL | Boolean expression over raw cohort signals | `{"and":[{"has":"PLUS_12M"}]}` |
| `is_active` | TINYINT(1) | no | `1` | Soft delete | `1` |
| `created_at` / `updated_at` | TIMESTAMP(6) | no | now | | |

Read query (1,363/7d): `SELECT … FROM composite_cohort_definitions WHERE is_active = ? ORDER BY composite_cohort_name` — a whole-table read, warmed at startup.

> 💡 **Why country-agnostic.** `V005` split `rule_expression` out of the old `composite_cohort_registrations` table because a cohort *definition* ("is this user a Plus member?") does not depend on country; only the *targeting* does. `V006` then moved `priority` onto `layout_resolution` and dropped the registrations table entirely.

#### 7.2.4 `attribute_registry` — what each piece of data is and how it is cached

`V011`, extended by `V017` (cache policy + source backfill) and `V018` (scope rename).

| Column | Type | Null | Default | Meaning | Example |
|---|---|---|---|---|---|
| `id` | BIGINT AUTO_INCREMENT | no | — | PK / version ordinal | `98` |
| `attribute_name` | VARCHAR(255) | no | — | The wire name; versioning key | `latest_fx_rate` |
| `source_id` | VARCHAR(255) | **no** (made NOT NULL in `V017`) | — | The `IAttributeSource` bean id that serves it; validated against the live bean map on write | `fx_service` |
| `is_active` | BOOLEAN | no | `FALSE` | At most one active row per name (enforced in the service layer, not the DB) | `1` |
| `definition` | JSON | no | — | `AttributeSchema` body: the typed `fields[]` contract | `{"fields":[{"name":"rate","type":"BIG_DECIMAL"}]}` |
| `cache_policy` | JSON | **no** (made NOT NULL in `V017`) | — | `{scope, ttl_seconds}`; `scope: NONE` means explicitly uncached | `{"scope":"CORRIDOR","ttl_seconds":5}` |
| `created_by` / `updated_by` | VARCHAR(255) | yes | NULL | | |
| `created_at` / `updated_at` | TIMESTAMP(6) | no | now | | |

Index: `idx_attr_name_active (attribute_name, is_active)`.

Cache scopes and the TTLs `V017` seeded:

| Scope | Key layout | Meaning |
|---|---|---|
| `CORRIDOR` (was `GLOBAL` until `V018`) | `canvas:attr:{country}:{diaspora}:{attribute}` | Shared by everyone on that corridor |
| `USER` | `canvas:attr:{userId}:{attribute}` | Per user |
| `NONE` | — | Never cached |

| TTL | Attributes (from `V017`) |
|---|---|
| 5 s, CORRIDOR | `latest_fx_rate`, `fx_rates_historical_summary` |
| 5 s, USER | `standard_pricing`, `gold_portfolio` |
| 10 s, USER | `rate_alerts_summary`, `nri_onboarding_workflow_details` |
| 30 s, USER | `competitors_rate_comparison`, `active_transfer`, `referral_reward_info`, `dynamic_campaign_info`, `bold_pitch_info`, `eligible_metis_offer`, `free_transfer_balance`, `aspora_cash_balance`, `financial_details_info`, `preferential_rates_applicable`, `higher_than_google_rates_applicable`, `send_plus_info`, `send_plus_fee_config`, `membership_program` |
| 60 s, USER | `user_kycs`, `invite_code_eligibility`, `active_cohorts`, `free_transfer_expiry_info`, `referee_reward_social_proof`, `centhealth_lead_details`, `aspora_guarantee_m2_info`, `trial_transfer_info` |
| 300 s, USER | `active_support_callback`, `has_completed_remittance_orders`, `user_details`, `gold_offer`, `remittance_saved_amount` |
| 600 s, USER | `referral_info_summary`, `referral_screen_cta` |
| `NONE` | everything else with no explicit row |

> ⚠️ **Gotcha:** `AttributesUpdateHandler` can only evict **USER**-scoped attributes, because an event carries a userId and nothing else. A `CORRIDOR`-scoped attribute in an event's care-set is skipped and counted on `canvas.attribute.cache.evict.skipped` — it goes stale until its TTL. That counter sitting non-zero means a registry row has the wrong scope.

#### 7.2.5 `wrt_config` — a Widget Rule Template as data

`V012__create_wrt_config.sql`

| Column | Type | Null | Default | Meaning | Example |
|---|---|---|---|---|---|
| `id` | BIGINT AUTO_INCREMENT | no | — | PK / version ordinal | `328` |
| `wrt_id` | VARCHAR(255) | no | — | External `wrt.*` id; the versioning key | `wrt.fx_rates_card` |
| `widget_type` | VARCHAR(255) | no | — | Widget discriminator; validated on write | `FX_RATE_CARD` |
| `app_version_gate` | JSON | yes | NULL | `AppVersionGateConfig {boundary, mode}` — `boundary` is a symbolic ref into `app_version_boundary` | `{"boundary":"GOLD_LAUNCH","mode":"MIN"}` |
| `cooldown` | JSON | yes | NULL | `CooldownConfig {max_views, …}`; null = no cap | `{"max_views":3}` |
| `is_active` | BOOLEAN | no | `FALSE` | At most one active per `wrt_id` (service-enforced) | `1` |
| `rule_config` | JSON | no | — | The rule body: `required_attributes`, `depends_on`, `predicates`, `derive`, `rules`, `default_wuit` | see `documentation/reference/engine/rule-body.md` |
| `created_by` / `updated_by` | VARCHAR(255) | yes | NULL | | |
| `created_at` / `updated_at` | TIMESTAMP(6) | no | now | | |

Index: `idx_wrt_id_active (wrt_id, is_active)`.

> ⚠️ **Gotcha:** `app_version_gate` and `cooldown` are **envelope** columns, not `rule_config` fields. Nesting them inside `rule_config` is silently dropped. Conversely, a `POST` that omits them creates a new active version **without** them — an omitted gate is a lost gate. (`documentation/reference/engine/envelope.md`)

#### 7.2.6 `wuit_config` — a Widget UI Template as data

`V013`, extended by `V020`.

| Column | Type | Null | Default | Meaning | Example |
|---|---|---|---|---|---|
| `id` | BIGINT AUTO_INCREMENT | no | — | PK / version ordinal | `1204` |
| `widget_ui_template_id` | VARCHAR(255) | no | — | External `wuit.*` id; versioning key | `wuit.fx_rates_card.neutral_diff_alerts_inactive` |
| `widget_type` | VARCHAR(255) | no | — | Widget discriminator; derived from the component | `FX_RATE_CARD` |
| `is_active` | BOOLEAN | no | `FALSE` | At most one active per id | `1` |
| `template_config` | JSON | no | — | `additional_attributes`, `derive`, `component` (the static component tree with binding markers) | see `documentation/reference/engine/template-body.md` |
| `sample_attributes` | JSON | yes | NULL | Added `V020`. Sample data used by admin preview. | `{"latest_fx_rate":{"rate":83.45}}` |
| `created_by` / `updated_by` | VARCHAR(255) | yes | NULL | | |
| `created_at` / `updated_at` | TIMESTAMP(6) | no | now | | |

Index: `idx_wuit_id_active (widget_ui_template_id, is_active)`.

#### 7.2.7 `asset_registry` — image token → CDN path

`V014`. **Mutable row, not versioned** — note there is no `id`, no history, and create overwrites.

| Column | Type | Null | Default | Meaning | Example |
|---|---|---|---|---|---|
| `asset_token` | VARCHAR(255) **PK** | no | — | Globally unique symbolic name | `GIFT_BLACK_OUTLINE` |
| `cdn_relative_path` | VARCHAR(512) | no | — | Path under the CDN root; may carry a `?v=` cache-bust | `/Plus91/icons/gift-black-no-bg.png` |
| `label` | VARCHAR(255) | yes | NULL | Admin grouping only — **never read at resolve time** | `plus-icons` |
| `is_active` | BOOLEAN | no | `TRUE` | | `1` |
| `created_by` / `updated_by` | VARCHAR(255) | yes | NULL | | |
| `created_at` / `updated_at` | TIMESTAMP(6) | no | now | | |

> ⚠️ **Gotcha:** there is no delete and no history. A `POST` with an existing token overwrites the path for every config that references it. Search the blast radius before re-pathing an asset.

#### 7.2.8 `app_version_boundary` — symbolic app-version milestones

`V015`. Also a mutable, unversioned row keyed by identifier.

| Column | Type | Null | Default | Meaning | Example |
|---|---|---|---|---|---|
| `identifier` | VARCHAR(255) **PK** | no | — | Symbolic milestone name | `GOLD_LAUNCH` |
| `android_version` | VARCHAR(64) | yes | NULL | NULL = no bound on Android (all versions pass) | `7.0.51` |
| `ios_version` | VARCHAR(64) | yes | NULL | NULL = no bound on iOS | `10.0.0` |
| `is_active` | BOOLEAN | no | `TRUE` | | `1` |
| `created_by` / `updated_by` | VARCHAR(255) | yes | NULL | | |
| `created_at` / `updated_at` | TIMESTAMP(6) | no | now | | |

Read query (1,663/7d): `SELECT … FROM app_version_boundary WHERE is_active = ? ORDER BY identifier` — whole-table, warmed at startup.

#### 7.2.9 `feature_flag` — the kill switches

`V016`.

| Column | Type | Null | Default | Meaning | Example |
|---|---|---|---|---|---|
| `flag_key` | VARCHAR(255) **PK** | no | — | Flag name | `canvas.platformisation.config_engine` |
| `flag_value` | TEXT | no | — | JSON blob; shape owned by the typed wrapper service | `{"enabled_for_everyone":false,"whitelisted_user_ids":["u-1"]}` |
| `description` | VARCHAR(512) | yes | NULL | | |
| `created_by` / `updated_by` | VARCHAR(255) | yes | NULL | | |
| `created_at` / `updated_at` | TIMESTAMP(6) | no | now | | |

Read query (1,570/7d): `SELECT … FROM feature_flag ORDER BY flag_key` — whole-table, warmed.

#### 7.2.10 `event_registry` + `event_attribute` — event-driven freshness

`V019`.

**`event_registry`**

| Column | Type | Null | Default | Meaning | Example |
|---|---|---|---|---|---|
| `id` | BIGINT AUTO_INCREMENT | no | — | PK | `12` |
| `event_name` | VARCHAR(255) | no | — | The **full wire name**, not the enum constant | `transfer_state.updated` |
| `user_id_locator` | VARCHAR(255) | no | — | Slash path into the wire tree where the userId lives | `payload/user_id` |
| `is_active` | BOOLEAN | no | `TRUE` | | `1` |
| `created_by` / `updated_by` | VARCHAR(255) | yes | NULL | | |
| `created_at` / `updated_at` | TIMESTAMP(6) | no | now | | |

Unique: `uq_event_registry_name (event_name)`.

**`event_attribute`**

| Column | Type | Null | Default | Meaning | Example |
|---|---|---|---|---|---|
| `id` | BIGINT AUTO_INCREMENT | no | — | PK | `47` |
| `event_name` | VARCHAR(255) | no | — | Soft ref to `event_registry.event_name` (no FK) | `transfer_state.updated` |
| `attribute_name` | VARCHAR(255) | no | — | The attribute this event makes stale | `active_transfer` |
| `is_active` | BOOLEAN | no | `TRUE` | | `1` |
| `created_by` / `updated_by` | VARCHAR(255) | yes | NULL | | |
| `created_at` / `updated_at` | TIMESTAMP(6) | no | now | | |

Unique: `uq_event_attribute (event_name, attribute_name)`; index `idx_event_attribute_event (event_name)`.

Read query (1,506/7d), a join, whole-table, warmed:
```sql
SELECT e.event_name, e.user_id_locator, a.attribute_name
FROM event_registry e
JOIN event_attribute a ON a.event_name = e.event_name AND a.is_active = ?
WHERE e.is_active = ?
ORDER BY e.event_name, a.attribute_name
```

#### 7.2.11 `widget_engagement_counters` — the only user-data table

`V008`. This is the one table in Canvas that stores per-user rows.

| Column | Type | Null | Default | Meaning | Example |
|---|---|---|---|---|---|
| `id` | BIGINT AUTO_INCREMENT | no | — | PK | `881204` |
| `user_id` | VARCHAR(64) | no | — | The user | `9f3c…` |
| `tracking_key` | VARCHAR(128) | no | — | What was seen — defaults to the WRT id, may be WUIT-overridden | `wrt.prediction_contest_card:c-42` |
| `event_type` | VARCHAR(32) | no | — | `VIEW` or `CLICKED` | `VIEW` |
| `event_count` | INT | no | `0` | Number of **distinct sessions** in which this fired | `3` |
| `first_at` | TIMESTAMP(6) | no | now | First occurrence | |
| `last_at` | TIMESTAMP(6) | no | now | Most recent occurrence | |
| `last_session_id` | VARCHAR(64) | no | — | Session of the most recent occurrence — the cross-session test reads this | `s-88f1` |
| `created_at` / `updated_at` | TIMESTAMP(6) | no | now | | |

Unique: `uk_user_event_tracking (user_id, event_type, tracking_key)` — this is what makes the upsert idempotent.

Production queries:
- Read (39,689/7d, the single busiest application query): `SELECT … WHERE user_id = ? AND event_type = ? AND tracking_key IN (?)`
- Write (2,928 + 2,274/7d): `INSERT … ON DUPLICATE KEY UPDATE event_count = event_count + VALUES(event_count), last_at = VALUES(last_at), last_session_id = VALUES(last_session_id)`

> ⚠️ **Gotcha:** rows are **vertical** — one per `(user_id, tracking_key, event_type)`. A new event type is a new handler class with **no schema change**. Do not add columns for new event types.

> 🔥 **Incident risk:** there is **no archival or retention policy** on this table. It grows with (users × tracked widgets × event types) forever. ❓ Unverified: current row count — Canvas has no metric for it and no DBM integration is visible for this instance.

#### 7.2.12 Navbar tables

`V007`, extended by `V009`/`V010`.

**`navbar_resolution`**

| Column | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `id` | BIGINT AUTO_INCREMENT | no | — | PK |
| `cohort_name` | VARCHAR(255) | no | — | Composite cohort |
| `country` | VARCHAR(10) | no | — | Send country |
| `diaspora_country` | VARCHAR(10) | no | `'IN'` | Added `V010`, positioned `AFTER country` |
| `navbar_skeleton_id` | VARCHAR(255) | no | — | Which skeleton to serve |
| `priority` | INT | no | `0` | Higher wins |
| `version_gate` | JSON | yes | NULL | App-version gate |
| `is_active` | TINYINT(1) | no | `1` | Added `V009` |
| `created_at` / `updated_at` | TIMESTAMP(6) | no | now | |

Indexes: `uq_navbar_cohort_country_diaspora (cohort_name, country, diaspora_country)` UNIQUE; `idx_navbar_country_diaspora (country, diaspora_country)`.

**`navbar_skeletons`**

| Column | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `id` | BIGINT AUTO_INCREMENT | no | — | PK / version ordinal |
| `skeleton_id` | VARCHAR(255) | no | — | Logical id |
| `is_active` | BOOLEAN | no | `FALSE` | One active per id |
| `skeleton` | JSON | no | — | Ordered list of tab references |
| `created_by` / `updated_by` | VARCHAR(255) | yes | NULL | |
| `created_at` / `updated_at` | TIMESTAMP(6) | no | now | |

Index: `idx_navbar_skeleton_id_active (skeleton_id, is_active)`.

**`navbar_tabs`**

| Column | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `id` | BIGINT AUTO_INCREMENT | no | — | PK |
| `tab_id` | VARCHAR(255) **UNIQUE** | no | — | Logical tab id |
| `tab_name` | VARCHAR(255) | no | — | Display name |
| `tab_type` | VARCHAR(20) | no | — | Tab kind (`NavbarTabType`) |
| `ui` | JSON | yes | NULL | `NavbarTabUi` — icons, tooltip |
| `is_active` | BOOLEAN | no | `TRUE` | |
| `created_by` / `updated_by` | VARCHAR(255) | yes | NULL | |
| `created_at` / `updated_at` | TIMESTAMP(6) | no | now | |

Index: `idx_navbar_tab_type (tab_type)`.

#### 7.2.13 Promo tables

No migration file exists for these; columns reconstructed from `promo/model/PromoScreen.java`, `promo/model/PromoScreenFeature.java` and the production query text.

**`promo_screen`**

| Column | Type | Null | Meaning | Example |
|---|---|---|---|---|
| `id` | BIGINT | no | PK | `7` |
| `product` | VARCHAR | no | Feature discriminator: `nri_banking` or `gold` | `gold` |
| `cohort_name` | VARCHAR | no | Winning composite cohort from the Resolve API — the resolution key | `GOLD_INTENT_HIGH` |
| `country` | VARCHAR | no | Targeting; `'*'` is the read-path wildcard | `GB` |
| `config` | JSON | no | `PromoScreenConfig` body | |
| `is_active` | BOOLEAN | no | | `1` |
| `created_by` / `updated_by` | VARCHAR | yes | | |
| `created_at` / `updated_at` | TIMESTAMP(6) | no | | |

Read query (67/7d): `… WHERE product = ? AND cohort_name = ? AND country IN (?) AND is_active = ? ORDER BY country DESC, id DESC LIMIT ?` — `ORDER BY country DESC` is how an exact-country row beats the `'*'` wildcard row.

**`promo_screen_feature`**

| Column | Type | Null | Meaning |
|---|---|---|---|
| `id` | BIGINT | no | PK |
| `promo_screen_id` | BIGINT | no | Soft ref → `promo_screen.id` (**no FK**) |
| `display_order` | INT | no | Ascending order within the screen |
| `title` | VARCHAR | no | Row title |
| `subtitle` | VARCHAR | yes | Row subtitle |
| `icon_url` | VARCHAR | yes | Row icon |
| `is_active` | BOOLEAN | no | |
| `created_by` / `updated_by` | VARCHAR | yes | |
| `created_at` / `updated_at` | TIMESTAMP(6) | no | |

Read query (67/7d): `… WHERE promo_screen_id = ? AND is_active = ? ORDER BY display_order ASC, id ASC`.

### 7.3 Entity relationships

**Overall configuration ERD.** Note: Canvas declares **no foreign keys anywhere**. Every relationship below is a soft reference enforced (or not) in the service layer.

```mermaid
erDiagram
    LAYOUT_RESOLUTION }o--|| COMPONENT_SKELETONS : "layout_id -> component_id (soft)"
    LAYOUT_RESOLUTION }o--|| COMPOSITE_COHORT_DEFINITIONS : "cohort_name (soft)"
    LAYOUT_RESOLUTION }o--o| APP_VERSION_BOUNDARY : "version_gate is inline JSON, not a ref"
    COMPONENT_SKELETONS ||--o{ COMPONENT_SKELETONS : "skeleton.items[].item_id -> component_id (soft, BFS)"
    COMPONENT_SKELETONS ||--o{ WRT_CONFIG : "skeleton.items[] WIDGET_RULE -> wrt_id (soft)"
    WRT_CONFIG }o--o| APP_VERSION_BOUNDARY : "app_version_gate.boundary -> identifier (soft)"
    WRT_CONFIG ||--o{ WUIT_CONFIG : "rule_config rules -> widget_ui_template_id (soft, M:N)"
    WRT_CONFIG ||--o{ ATTRIBUTE_REGISTRY : "rule_config.required_attributes (soft)"
    WUIT_CONFIG ||--o{ ATTRIBUTE_REGISTRY : "template_config.additional_attributes (soft)"
    WUIT_CONFIG ||--o{ ASSET_REGISTRY : "component tree asset tokens (soft)"
    ATTRIBUTE_REGISTRY ||--o{ EVENT_ATTRIBUTE : "attribute_name (soft)"
    EVENT_REGISTRY ||--o{ EVENT_ATTRIBUTE : "event_name (soft, indexed)"
    WRT_CONFIG ||--o{ WIDGET_ENGAGEMENT_COUNTERS : "wrt_id -> tracking_key (soft, default)"
    FEATURE_FLAG {
        varchar flag_key PK
        text flag_value
    }

    LAYOUT_RESOLUTION {
        bigint id PK
        varchar cohort_name
        varchar country
        varchar diaspora_country
        varchar screen_name
        varchar layout_id
        int priority
        json version_gate
        tinyint is_active
    }
    COMPONENT_SKELETONS {
        bigint id PK
        varchar component_id
        varchar component_type
        boolean is_active
        json skeleton
    }
    COMPOSITE_COHORT_DEFINITIONS {
        bigint id PK
        varchar composite_cohort_name
        json rule_expression
        tinyint is_active
    }
    WRT_CONFIG {
        bigint id PK
        varchar wrt_id
        varchar widget_type
        json app_version_gate
        json cooldown
        boolean is_active
        json rule_config
    }
    WUIT_CONFIG {
        bigint id PK
        varchar widget_ui_template_id
        varchar widget_type
        boolean is_active
        json template_config
        json sample_attributes
    }
    ATTRIBUTE_REGISTRY {
        bigint id PK
        varchar attribute_name
        varchar source_id
        boolean is_active
        json definition
        json cache_policy
    }
    ASSET_REGISTRY {
        varchar asset_token PK
        varchar cdn_relative_path
        varchar label
        boolean is_active
    }
    APP_VERSION_BOUNDARY {
        varchar identifier PK
        varchar android_version
        varchar ios_version
        boolean is_active
    }
    EVENT_REGISTRY {
        bigint id PK
        varchar event_name UK
        varchar user_id_locator
        boolean is_active
    }
    EVENT_ATTRIBUTE {
        bigint id PK
        varchar event_name
        varchar attribute_name
        boolean is_active
    }
    WIDGET_ENGAGEMENT_COUNTERS {
        bigint id PK
        varchar user_id
        varchar tracking_key
        varchar event_type
        int event_count
        varchar last_session_id
    }
```

**What to look at:** the whole configuration graph hangs off `layout_resolution` at the top and bottoms out in `attribute_registry` / `asset_registry`. Because there are no FKs, **every one of those arrows can dangle**. A skeleton can reference a WRT id that has no active row; a WUIT can reference an asset token that does not exist. Some of those are caught at write time by validators, most are not — see [§19](#19-known-issues-tech-debt--gotchas).

**Navbar ERD** (a parallel, smaller copy of the same shape):

```mermaid
erDiagram
    NAVBAR_RESOLUTION }o--|| NAVBAR_SKELETONS : "navbar_skeleton_id -> skeleton_id (soft)"
    NAVBAR_SKELETONS ||--o{ NAVBAR_TABS : "skeleton JSON tab refs -> tab_id (soft)"
    NAVBAR_RESOLUTION {
        bigint id PK
        varchar cohort_name
        varchar country
        varchar diaspora_country
        varchar navbar_skeleton_id
        int priority
        json version_gate
        tinyint is_active
    }
    NAVBAR_SKELETONS {
        bigint id PK
        varchar skeleton_id
        boolean is_active
        json skeleton
    }
    NAVBAR_TABS {
        bigint id PK
        varchar tab_id UK
        varchar tab_name
        varchar tab_type
        json ui
        boolean is_active
    }
```

**Promo ERD:**

```mermaid
erDiagram
    PROMO_SCREEN ||--o{ PROMO_SCREEN_FEATURE : "id -> promo_screen_id (soft, no FK)"
    PROMO_SCREEN {
        bigint id PK
        varchar product
        varchar cohort_name
        varchar country
        json config
        boolean is_active
    }
    PROMO_SCREEN_FEATURE {
        bigint id PK
        bigint promo_screen_id
        int display_order
        varchar title
        varchar subtitle
        varchar icon_url
        boolean is_active
    }
```

### 7.4 Table → flow cross-reference

| Table | Read by | Written by | Prod query volume /7d |
|---|---|---|---|
| `component_skeletons` | [§10.1](#101-flow-post-apiv1screensquery--generate-a-screen) skeleton BFS (via L1 `Canvas_resolvedLayouts`) | [§10.8](#108-flow-admin-config-write--activate) admin create/activate | 10,929 batched `IN` + 16 single + 8 by id + 4 all |
| `layout_resolution` | [§10.1](#101-flow-post-apiv1screensquery--generate-a-screen) step 2 (via L1 `Canvas_layoutResolution`) | admin create/update/activate/delete | 1,852 read + 15 admin-search + 3 insert |
| `composite_cohort_definitions` | [§10.1](#101-flow-post-apiv1screensquery--generate-a-screen) step 1, [§10.3](#103-flow-get-apiv1navbar--resolve-the-bottom-navigation-bar) (via L1, warmed) | admin | 1,363 |
| `attribute_registry` | [§10.2](#102-attribute-fetching-the-shared-subsystem) source routing + cache policy (via L1, warmed) | admin | 1,422 all + 10 by name + 9 by id + 3 insert |
| `wrt_config` | [§10.1](#101-flow-post-apiv1screensquery--generate-a-screen) Phase 1, when the config engine is on for that user (via L1 `Canvas_wrtConfig`) | admin | 11,428 by id + 853 batched + 27 by pk + 10 all + 6 insert + 14 update |
| `wuit_config` | [§10.1](#101-flow-post-apiv1screensquery--generate-a-screen) Phase 2 (via L1 `Canvas_wuitConfig`) | admin | 9,993 by id + 2,037 batched + 28 by pk + 6 all + 7 insert + 14 update |
| `asset_registry` | [§10.1](#101-flow-post-apiv1screensquery--generate-a-screen) rendering — asset token → URL (via L1, warmed) | admin | 1,631 all + 11 by token + 3 insert |
| `app_version_boundary` | [§10.1](#101-flow-post-apiv1screensquery--generate-a-screen) Phase-1 gate, layout/navbar resolution (via L1, warmed) | admin | 1,663 all + 4 by identifier |
| `feature_flag` | Every request — `ConfigEngineFeatureFlagService.isEligible` (via L1, warmed) | admin config-engine endpoints | 1,570 |
| `event_registry` + `event_attribute` | [§10.6](#106-flow-external-event-consumer--invalidate-stale-attributes) (via L1 `Canvas_eventRegistry`, warmed) | admin | 1,506 join + 4 by attribute |
| `widget_engagement_counters` | [§10.1](#101-flow-post-apiv1screensquery--generate-a-screen) Phase-1 cooldown filter | [§10.5](#105-flow-widget-interaction-consumer--persist-the-counter) | **39,689 read** + 5,202 upsert |
| `navbar_resolution` | [§10.3](#103-flow-get-apiv1navbar--resolve-the-bottom-navigation-bar) | admin navbar | 1,679 |
| `navbar_skeletons` | [§10.3](#103-flow-get-apiv1navbar--resolve-the-bottom-navigation-bar) | admin navbar | 1,889 |
| `navbar_tabs` | [§10.3](#103-flow-get-apiv1navbar--resolve-the-bottom-navigation-bar) | admin navbar | 1,375 |
| `promo_screen` | [§10.9](#109-flow-get-apiv1screenspromo--serve-a-promo-interstitial) | admin promo | 67 |
| `promo_screen_feature` | [§10.9](#109-flow-get-apiv1screenspromo--serve-a-promo-interstitial) | admin promo | 67 |

All volumes are from Datadog APM `operation_name:mysql.query`, `service:canvas-service env:prod`, last 7 days, grouped by `resource_name`.

**How to read this:** the busiest application query by a wide margin is the cooldown counter read (39,689) — it runs once per screen request that has any cooldown-configured widget in scope. The whole-table config reads all sit around 1,400–1,900, which is *not* per-request: those are L1 cache loads. At ~1,500 loads over 7 days for a whole-table cache with a 5-minute refresh, that is roughly one refresh every 6.7 minutes — consistent with `refresh-after-write-minutes: 5` plus the startup warm.

### 7.5 Caching

#### What's happening (plain English)

Canvas caches in two completely different places for two completely different reasons.

The first is **configuration**: the definitions of screens, widgets, attributes and assets. This changes a handful of times a week and is identical for every user, so Canvas loads it into the pod's own memory at startup and keeps it there. Reading it costs nothing. When an operator changes a config row, the pod that handled the write tells all the other pods (via a Redis message) to throw away their copy.

The second is **business data**: today's exchange rate, this user's KYC status, their rewards balance. This changes constantly and is different per user, so it lives in Redis with a short expiry — anywhere from 5 seconds for an FX rate to 10 minutes for a referral summary. When an upstream service tells Canvas something changed (via a queue message), Canvas deletes the relevant Redis keys immediately rather than waiting for the expiry.

#### How it works in code

**L1 (Caffeine, in-process).** 12 named caches (🔄 13 at the first edition; `Canvas_featureFlag` removed), all configured under `canvas.l1-cache.caches` in `application.yml`:

| Cache name | refresh-after-write | expire-after-write | maximum-size | Bounded? |
|---|---|---|---|---|
| `Canvas_compositeCohortDefinitions` | 5 min | 30 min | — | whole table |
| `Canvas_attributeRegistry` | 5 min | 30 min | — | whole table |
| `Canvas_eventRegistry` | 5 min | 30 min | — | whole table under a single `"all"` key |
| `Canvas_assetRegistry` | 5 min | 30 min | — | whole table |
| `Canvas_appVersionBoundary` | 5 min | 30 min | — | whole table |
| ~~`Canvas_featureFlag`~~ (🔄 removed in #427) | 5 min | 30 min | — | whole table |
| `Canvas_wrtConfig` | 5 min | 30 min | **500** | per-id |
| `Canvas_wuitConfig` | 5 min | 30 min | **2000** | per-id |
| `Canvas_layoutResolution` | 5 min | 30 min | **100** | per-key |
| `Canvas_resolvedLayouts` | 5 min | 30 min | **100** | per-layoutId, holds the whole BFS result |
| `Canvas_navbarResolution` | 5 min | 30 min | **100** | |
| `Canvas_navbarSkeletons` | 5 min | 30 min | **100** | |
| `Canvas_navbarTabs` | 5 min | 30 min | **100** | |

`refreshAfterWrite` means a stale entry is served **instantly** while a background thread reloads it — reads never block on the DB after the first load.

Startup warming: `L1CacheWarmer` (`server/cache/l1/L1CacheWarmer.java`) listens for `ApplicationReadyEvent` at `Ordered.HIGHEST_PRECEDENCE` and warms every `L1CacheWarmable` **serially** before the pod reports ready. Toggle: `canvas.l1-cache.warm-on-startup` (default `true`). Metrics: `canvas.cache.warm` (Timer, tag `cache`) and `canvas.cache.warm.failure` (Counter, tag `cache`).

Cross-pod invalidation: `L1CacheEvictionPublisher` publishes to a Redis channel; `L1CacheEvictionSubscriber` receives and calls `invalidateAll()` on the named cache. In prod, `redis.query PUBLISH` fired **32** times and `SUBSCRIBE` **10** times over 7 days — i.e. config writes are genuinely rare.

**Redis attribute cache.** `AttributeCacheLayer` + `AttributeCacheKeyGenerator`. Key prefix `canvas:attr:`. Key layout by scope:

| Scope | Key |
|---|---|
| `CORRIDOR` | `canvas:attr:{countryCode}:{diasporaCountry}:{attributeName}` |
| `USER` | `canvas:attr:{userId}:{attributeName}` |
| `NONE` | never keyed |

Reads are a single `MGET` for all cacheable attributes in the batch (104,379 `MGET` spans/7d); writes were individual `SET`s at the first edition (344,770/7d). 🔄 Since `1490769d` (AS-11945) they go as one pipelined `SET EX` batch (`RedisClient.pipelinedSetEx`), and Redis errors now reach the breaker; evictions are `DEL` (17,496/7d).

Policy resolution (`AttributeCachePolicyProvider`): registry row wins → else the legacy `ia-commons` jar map → else not cacheable. Every resolution increments `canvas.attribute.cache_policy.resolution{attribute, outcome=db|legacy|none}`. The class Javadoc records **"as of 2026-07-28, 15 of 42 attributes still resolve `legacy`"** — when that reaches zero, `LegacyCachePolicyProvider` can be deleted.

**Cache miss / stale read behaviour:**

| Situation | Behaviour |
|---|---|
| Redis miss | Fetch from source, then `SET` with the policy TTL |
| Redis unavailable | Treated as a miss (**fail-open**). Every attribute becomes a live fetch. |
| L1 miss | Caffeine `CacheLoader` runs the DB query synchronously for that key only |
| L1 stale (past refresh, before expire) | Stale value served immediately; background reload |
| L1 load throws | For warming: logged + counted + skipped, cache loads lazily later. For a request-time load: propagates. |

A Resilience4j circuit breaker guards the cache (`circuit-breaker.cache` in `application.yml`): failure-rate threshold **50%**, sliding window **50**, open for **5 minutes**, 3 permitted calls in half-open.

#### Why it's built this way

> 💡 **Why cache the whole resolved tree, not individual components.** `LayoutSkeletonResolver` caches `ResolvedLayoutSkeleton` — the entire BFS result — keyed by `layoutId`. A warm hit costs **zero** skeleton queries; a miss costs one batched `IN (…)` query per BFS level, about 3–4. Caching per component would keep the BFS on every request, which is the expensive part. The cost is that components shared across layouts are stored once *per layout*, which is fine at ~100 layouts.

> 💡 **Why whole-cache invalidation.** Any skeleton write calls `evictCache()` → `invalidateAll()` plus a cross-pod publish. That sidesteps needing a reverse index from component → layouts. It is acceptable precisely because writes are rare (32 publishes in 7 days) and re-warming is ~3 batched queries.

> ⚠️ **Gotcha:** the L1 caches use **5-minute refresh / 30-minute expiry**. If a config write's cross-pod eviction message is lost, a stale value persists for up to 5 minutes (refresh) and the pod keeps serving until 30 minutes (expire). With one prod pod the cross-pod path is currently moot, but it will matter the moment the deployment is scaled up.

### 7.6 Data volumes and growth

| Signal | Value | Source |
|---|---|---|
| Shared RDS instance CPU | avg 5.53%, min 3.77%, max 8.13% | `avg:aws.rds.cpuutilization{dbinstanceidentifier:vance-core-prod-london-01-common-mysql-1-db-two}`, 7d |
| Shared ElastiCache engine CPU | 6.65% | `avg:aws.elasticache.engine_cpuutilization{cacheclusterid:vance-core-prod-london-01-common-cache}`, 7d |
| ElastiCache current connections | 1,778.5 | same window |
| ElastiCache current items (all tenants) | 608,474 | same window |
| ElastiCache memory usage | 8.29% | same window |
| ElastiCache evictions | **0** | `sum:aws.elasticache.evictions{…}.as_count()`, 7d |
| MySQL query rate from Canvas | 129,794 spans / 7 days ≈ 0.21 qps | APM `operation_name:mysql.query` |
| Redis command rate from Canvas | 509,107 spans / 7 days ≈ 0.84 ops/s | APM `operation_name:redis.query` |

> ⚠️ **Not instrumented — no metric exists for Canvas's own table row counts, table sizes, index sizes, or storage growth.** Datadog Database Monitoring is not enabled for this instance. **Suggested addition:** either enable DBM on `vance-core-prod-london-01-common-mysql-1`, or emit a nightly gauge `canvas.table.rows{table}` from a scheduled job — `widget_engagement_counters` is the only unbounded table and the only one worth watching.

> ⚠️ **Not instrumented — no metric exists for Canvas's HikariCP pool utilisation in production.** `hikaricp.*` is emitted by the actuator but production does not ship Prometheus metrics to Datadog ([§13.1](#131-the-single-most-important-fact-about-canvas-telemetry)). The stage series exists.

> ⚠️ **Not instrumented — no cache hit-ratio metric reaches production Datadog.** `canvas.attribute.cache{source,outcome=hit|miss}` is emitted by the code (`AttributesFetcher`) and is visible on **stage** only.

### 7.7 Sample rows

A single home-screen configuration, anonymised, showing one entity in three states.

**A layout resolution targeting Plus members in the UK→India corridor, gated to app 8.9.0+:**
```
id=312  cohort_name='PLUS_MEMBER'  country='GB'  diaspora_country='IN'
screen_name='HOME'  layout_id='layout.home.plus'  priority=100
version_gate='{"android":{"min":"8.9.0"},"ios":{"min":"10.4.0"}}'  is_active=1
```

**The catch-all fallback for the same corridor:**
```
id=118  cohort_name='DEFAULT'  country='GB'  diaspora_country='IN'
screen_name='HOME'  layout_id='layout.home'  priority=0
version_gate=NULL  is_active=1
```

**A retired earlier version of the Plus row (create + retire, because `cohort_name` is in the unique key):**
```
id=205  cohort_name='PLUS_MEMBER'  country='GB'  diaspora_country='IN'
screen_name='HOME'  layout_id='layout.home.plus_v1'  priority=100
version_gate=NULL  is_active=0
```

**A WRT config with a cooldown and a gate:**
```
id=328  wrt_id='wrt.prediction_contest_card'  widget_type='SPLIT_PROMO_CARD'
app_version_gate='{"boundary":"RATE_PREDICTION_LAUNCH","mode":"MIN"}'
cooldown='{"max_views":3}'  is_active=1
rule_config='{"required_attributes":[{"name":"active_contest","critical":true}],
              "rules":[{"when":{"op":"EXISTS","left":"attr/active_contest"},
                        "then":"wuit.prediction_contest_card.live"}],
              "default_wuit":null}'
```

**An engagement counter for a user who has seen that card twice:**
```
id=881204  user_id='9f3c…'  tracking_key='wrt.prediction_contest_card'
event_type='VIEW'  event_count=2  last_session_id='s-88f1'
first_at='2026-08-28 09:14:02.118'  last_at='2026-08-31 07:02:44.901'
```

### 7.8 Rules for a safe schema change

1. **Write the migration file** in `src/main/resources/db/migration/` with the next `Vnnn__` number, even though Flyway will not run it. It is the audit trail.
2. **Apply the DDL by hand** to stage first, then prod. There is no automation.
3. **Add indexes before dropping them.** `V010` does exactly this and explains why in its header comment: never leave a window with no serving or uniqueness-enforcing index.
4. **Never rename a Java field that maps into a JSON column.** The column is opaque text; a rename nulls the field for every existing row and nothing errors.
5. **New columns must be nullable or have a default.** The pod that is running while you apply the DDL is selecting an explicit column list, so an added column is invisible to it until the next deploy — but a `NOT NULL` with no default breaks its inserts.
6. **Do not add a foreign key.** The codebase has none, and the soft-reference model (create child, then activate parent) depends on that.
7. **Widening a VARCHAR is safe; narrowing is not.** Do not read a current column width off a migration file — Flyway never ran, so the file may not match reality.

### 7.9 Migration process

There is **no migration runner**. From the header of `V011__create_attribute_registry.sql`:

> `-- NOTE: Flyway is NOT auto-applied in Canvas — this file is an audit artifact only; run the DDL manually.`

The `build.gradle` has no Flyway dependency, and there is no `spring.flyway` block in any profile. The files exist to record what was done and in what order.

> 🔥 **Incident risk:** because DDL is manual, **stage and prod schemas can drift silently**, and there is nothing that detects it. Before shipping code that reads a new column, confirm the column exists in the target environment.


---

## 8. API surface

Everything is under the servlet context path **`/canvas`**. A full URL is therefore `https://<host>/canvas/api/v1/screens/query`.

> ⚠️ **Gotcha:** the admin paths in this section are written as the controller declares them (`/admin/api/v1/…`). The context path still applies, so the real URL is `/canvas/admin/api/v1/…`. Forgetting the `/canvas` prefix is the single most common cause of a 404 when curling an admin endpoint.

### 8.0 A note on the numbers in this section

Per-endpoint counts and percentiles come from **indexed APM spans** (`aggregate_spans`, `service:canvas-service env:prod operation_name:servlet.request`, last 7 days). Indexed spans are a retained sample: 80,896 servlet spans were indexed against 16,921,828 actual requests in the same window (`sum:trace.servlet.request.hits`), a retention ratio of ~0.48%. **Treat per-endpoint counts as proportions, not absolutes**, and prefer the trace-metric percentiles in [§13.3](#133-latency-profile) for service-level latency. Per-endpoint percentiles below are good enough to rank endpoints against each other.

### 8.1 Public API (client-facing, via Kong)

> 🔄 **Updated 2026-12-21:**
> - `POST /api/v1/attributes/query` is now `@Profile({"stg","local"})`, so prod returns 404 (`c535baed`).
> - `TestSkeletonController` (`/test/skeletons/**`) and `test-data/test-layout-components.json` are deleted (`7c98fee7`).
> - New: `POST /api/v1/overlays/interactions` (writes synchronously; overlays are off unless `.OVERLAY_ENABLED=true`) and `GET /api/v1/screens/promo/live` (polled).
> - Screens can carry a `layout.overlay` field.
> - Promo `type` adds `BOOSTER_RATE` (category `booster_rate_interstitial`, fallback `FX_RATES_HISTORY`).
> - The navbar now resolves tag rules (§10.3).

| Method | Path | Purpose | Auth | Share of sampled traffic | p50 | p95 | p99 | Flow |
|---|---|---|---|---|---|---|---|---|
| POST | `/api/v1/screens/query` | Generate a whole screen | Kong headers | 36,568 (45%) | 27.52 ms | 274.54 ms | 1473.13 ms | [§10.1](#101-flow-post-apiv1screensquery--generate-a-screen) |
| POST | `/api/v1/widgets/query` | Refresh a named subset of widgets | Kong headers | 18,675 (23%) | 39.45 ms | 180.38 ms | 1027.75 ms | [§10.10](#1010-flow-post-apiv1widgetsquery--refresh-a-subset-of-widgets) |
| GET | `/api/v1/navbar` | Resolve the bottom nav | Kong headers | 12,649 (16%) | 5.67 ms | 15.41 ms | 31.03 ms | [§10.3](#103-flow-get-apiv1navbar--resolve-the-bottom-navigation-bar) |
| POST | `/api/v1/widgets/events` | Report a widget impression / click | Kong headers **+ `x-session-id`** | 3,330 (4%) | 16.04 ms | 49.16 ms | 91.38 ms | [§10.4](#104-flow-post-apiv1widgetsevents--record-a-widget-impression) |
| GET | `/api/v1/screens/promo?type=` | Serve a promo interstitial | Kong headers | 587 (0.7%) | 8.80 ms | 14.81 ms | 51.16 ms | [§10.9](#109-flow-get-apiv1screenspromo--serve-a-promo-interstitial) |
| POST | `/api/v1/attributes/query` | Attribute pass-through (`AttributeSourceController`) | Kong headers | not seen in 7d of sampled prod spans | — | — | — | [§10.11](#1011-flow-post-apiv1attributesquery--attribute-pass-through) |

**Infrastructure endpoints** (not client-facing but present in the same server):

| Method | Path | Purpose | Sampled hits/7d | p50 |
|---|---|---|---|---|
| GET | `/actuator/health` | K8s liveness/readiness | 5,924 | 2.45 ms |
| GET | `/actuator/prometheus` | Prometheus scrape | 2,933 | 17.03 ms |
| GET | `/actuator/info`, `/actuator/metrics` | Exposed but unused | — | — |
| GET/POST | `/test/skeletons/**` | `TestSkeletonController` — dev helper | not seen in prod | — |

> 🔥 **Incident risk: `TestSkeletonController` is mapped in production.** `@RequestMapping("/test/skeletons")` with `POST /load-test-layout` is registered unconditionally — no profile guard, and `SecurityConfig` permits everything. It has not been called in 7 days of prod traffic, but it is reachable. See [§16.4](#164-the-security-rules-a-contributor-must-not-break).

**`TestSkeletonController` — what it does.** Two endpoints, both developer conveniences with no production role:

| Method | Path | Behaviour |
|---|---|---|
| `GET` | `/test/skeletons/layout/{layoutId}` | Returns the resolved skeleton for a layout — the same BFS result `LayoutSkeletonResolver` produces, without rendering any widgets. Superseded by `GET /admin/api/v1/components/{componentId}/resolved`. |
| `POST` | `/test/skeletons/load-test-layout` | Loads the fixture in `src/main/resources/test-data/test-layout-components.json` into `component_skeletons`. **This writes to the database.** |

It has no flow deep-dive because it has no production role and zero production traffic. It is listed here so the entry-point inventory is complete, and flagged in [§19.1](#191-the-things-that-would-keep-me-up) because it should be deleted.

#### `POST /api/v1/screens/query`

**Request**

```
POST /canvas/api/v1/screens/query
x-user-id: 9f3c1b7e-...
x-country: GB
x-app-platform: ANDROID
x-app-version-name: 8.9.2
x-diaspora-country: IN          # optional
x-session-id: s-88f1            # optional
x-request-id: <uuid>            # optional, auto-generated
Content-Type: application/json

{
  "screen_name": "HOME",
  "reference_id": null,
  "layout_id": null
}
```

| Field | Type | Required | Meaning |
|---|---|---|---|
| `screen_name` | enum `ScreenName` (from `vance-commons`) | **yes** (`@NotNull`, message `"Please provide screen_name"`) | Which screen. Serialised in kebab-case on the wire. |
| `reference_id` | string | no | For dynamic screens — e.g. an order id on a transfer-details page. Carried but not used by the core flow. |
| `layout_id` | string | no | **Override**: skips cohort and layout resolution entirely and serves this layout with `cohortId = DEFAULT` (`LayoutResolver.java:66–68`). Marked `// todo -> temp for testing` in the DTO. |

> 🔥 **Incident risk: `layout_id` is a client-supplied layout override with no authorisation check.** Any caller that reaches the endpoint can render any layout by id, bypassing cohort targeting and version gating. It is labelled temporary in `ScreenContextRequest.java`. See [§19](#19-known-issues-tech-debt--gotchas).

> ⚠️ **Gotcha:** `screen_name` is a **throwing enum** on deserialisation. An unknown value produces an opaque failure rather than a clean validation message. The wire form is kebab-case; `documentation/CONTRACT.md` §1.1 has previously been wrong about this.

**Response** — `200 OK`, a `ScreenContext`:

```json
{
  "id": "screen_context.home",
  "component_type": "SCREEN_CONTEXT",
  "screen_name": "HOME",
  "layout": {
    "component_type": "LAYOUT",
    "id": "layout.home",
    "cohort_id": "PLUS_MEMBER",
    "header": { "component_type": "SECTION", "id": "section.product_summary", "items": [ … ] },
    "items": [
      {
        "component_type": "WIDGET",
        "widget_type": "FX_RATE_CARD",
        "id": "wrt.fx_rates_card",
        "widget_ui_template_id": "wuit.fx_rates_card.neutral_diff_alerts_inactive",
        "render_path": "1",
        "instance_id": "…",
        "tracking_key": "wrt.fx_rates_card",
        "fx_rate": 83.45,
        "title": { "text": "USD → INR from Google" }
      }
    ],
    "footer_items": [ … ]
  }
}
```

| Field | Set by | Meaning |
|---|---|---|
| `layout.cohort_id` | `ScreenOrchestrator` line 111 | The winning cohort — the single most useful field when debugging "why did this user see that?" |
| `widget.id` | `WidgetUiTemplateHydrator` (`widget.setId(wrtId)`) | The **WRT** id — used for skeleton assembly and for `/widgets/query` refresh |
| `widget.widget_ui_template_id` | The template itself | Which variant rendered |
| `widget.render_path` | `ComponentTreeAssembler` | Dotted position, e.g. `1.3.2`. Suppressed for header and footer subtrees. |
| `widget.tracking_key` | Hydrator, defaulting to `wrtId` when the WRT has a cooldown config | What to report impressions under |

**Status codes**

| Code | When | Body `error_code` |
|---|---|---|
| 200 | Success — including a screen with zero widgets | — |
| 400 | Missing required header | `MISSING_REQUIRED_HEADER` |
| 400 | `screen_name` absent or body invalid | `VALIDATION_FAILED` |
| 400 | Query/path param cannot bind to its enum | `GENERAL_INVALID_EXCEPTION` |
| 404 | No handler for the path | `NOT_FOUND` |
| 405 | Wrong method | `METHOD_NOT_ALLOWED` |
| 500 | No layout resolution matched | `LAYOUT_RESOLUTION_NOT_FOUND` |
| 500 | A skeleton referenced a component that does not exist | `NOT_FOUND` (message `"Components not found: […]"`) |
| 500 | Anything else | `SERVER_ERROR` |

**Idempotency / rate limiting / pagination / versioning**

- **Idempotent:** yes for the response, no for side effects — the call publishes `user.reached_home_screen` to Kafka (deduped per user for 5 minutes by `HomeScreenEventCache`) and warms the Redis attribute cache.
- **Rate limits:** none in Canvas. ❓ Unverified whether Kong applies any.
- **Pagination:** none. A screen is returned whole.
- **Versioning:** the path carries `v1`. There is no content negotiation; the contract evolves additively and old clients are protected by app-version gating rather than by API versions.

**Example error body** (`ErrorStructure`):
```json
{
  "message": "Required header 'x-app-platform' is missing",
  "status": "BAD_REQUEST",
  "path": "/api/v1/screens/query",
  "time_stamp": "2026-09-01T14:22:07.113",
  "error_code": "MISSING_REQUIRED_HEADER"
}
```

#### `POST /api/v1/widgets/query`

```
POST /canvas/api/v1/widgets/query
<same headers>
{ "widget_ids": ["wrt.fx_rates_card", "wrt.nba_card.active_transfer"] }
```

Returns `200` with a map of WRT id → widget:
```json
{
  "wrt.fx_rates_card": { "component_type": "WIDGET", "widget_type": "FX_RATE_CARD", "id": "wrt.fx_rates_card", … }
}
```

A WRT that resolves to `null`, or whose WUIT fails, is simply **absent from the map**. There is no error entry. `WidgetRefreshRequest` has **no validation annotations** — an empty or null set returns `{}` via `WidgetResolver.resolveWidgets`'s early return.

> ⚠️ **Gotcha:** this endpoint bypasses skeleton resolution and layout resolution entirely. It runs the same two-phase funnel over an arbitrary caller-supplied WRT id set, which means it does **not** respect where those widgets sit in a layout, and does not apply the layout's version gate (though each WRT's own gate still applies).

#### `POST /api/v1/widgets/events`

```
POST /canvas/api/v1/widgets/events
x-user-id, x-country, x-app-platform, x-session-id   # session id REQUIRED here
{ "event_type": "VIEW", "tracking_keys": ["wrt.fx_rates_card", "wrt.offer_banner"] }
```

| Field | Type | Validation |
|---|---|---|
| `event_type` | string | `@NotBlank`, `@KnownEventType` — must be `VIEW` or `CLICKED` |
| `tracking_keys` | set of string | `@NotEmpty`, `@Size(max = 50)`; each element `@NotBlank @Size(max = 128)` |

Returns **`202 Accepted`** with an empty body. The work happens asynchronously — see [§10.4](#104-flow-post-apiv1widgetsevents--record-a-widget-impression).

Missing `x-session-id` throws `MissingHeaderException("x-session-id")` from the controller (line 45–47) → 400 with `error_code: MISSING_REQUIRED_HEADER`, and increments `canvas.cooldown.ingest.rejected_4xx{reason=missing_header}`. A body validation failure increments the same counter with `reason=validation_failed`. Both are path-scoped to `/widgets/events` by `CanvasExceptionHandler.emitCooldownIngest4xxIfMatch`.

#### `GET /api/v1/navbar`

No body, no query params. Returns a `NavbarResponse`. See [§10.3](#103-flow-get-apiv1navbar--resolve-the-bottom-navigation-bar).

#### `GET /api/v1/screens/promo?type={nri_banking|gold}`

`type` binds to the `PromoType` enum by its **wire value**. An unknown value produces HTTP 400 via `MethodArgumentTypeMismatchException` → `GENERAL_INVALID_EXCEPTION` (this handler exists specifically so an unknown type does not leak a 500 — `CanvasExceptionHandler.java:131–145`).

Returns exactly **one of** `screen_details` or `screen_navigation_action`, never both. See [§10.9](#109-flow-get-apiv1screenspromo--serve-a-promo-interstitial).

### 8.2 Admin API

> 🔄 **Updated 2026-12-21:** 17 admin controllers and **108** admin mappings (116 in total). `AdminConfigEngineController` and its 5 endpoints are deleted (#427). New: 18 overlay endpoints under `/admin/api/v1/overlays/{template-configs,rule-configs,resolutions}`. `DELETE` on a WRT or WUIT config now returns **409** while a component places it or another rule depends on it, and `?force=true` overrides (`08c3c443`). Admin GET, DELETE and activate on layout and navbar resolutions now need `priority` (V021).

16 admin controllers, ~90 endpoints, all under `/admin/api/v1/`. Called by `canvas-admin-service` and by engineers with curl. **All are `permitAll`** ([§16](#16-security-privacy--compliance)).

The recurring shape across the versioned registries (`components`, `wrt-configs`, `wuit-configs`, `attribute-registry`) is: `POST` creates a **new inactive version**, `POST /activate` flips which version is live, `GET /{id}` returns the active one, `GET /{id}/history` lists versions, `DELETE /{id}` archives. The mutable registries (`asset-registry`, `app-version-boundaries`, `composite-cohort-definitions`, `layout-resolutions`, `navbar`) use `POST` / `PUT` / `PUT /activate` / `PUT /deactivate` / `DELETE`.

| Controller | Base path | Endpoints |
|---|---|---|
| `AdminComponentController` | `/admin/api/v1/components` | `POST`, `POST /activate`, `GET /{componentId}`, `DELETE /{componentId}`, `GET`, `GET /{componentId}/resolved`, `GET /{componentId}/usages` |
| `AdminWrtConfigController` | `/admin/api/v1/wrt-configs` | `POST`, `POST /activate`, `GET /search`, `POST /manifest`, `GET /{wrtId}`, `GET /{wrtId}/history`, `DELETE /{wrtId}` |
| `AdminWuitConfigController` | `/admin/api/v1/wuit-configs` | `POST`, `POST /activate`, `GET /search`, `POST /batch`, `GET /{id}`, `GET /{id}/history`, `PUT /{id}/sample-attributes`, `DELETE /{id}` |
| `AdminAttributeRegistryController` | `/admin/api/v1/attribute-registry` | `POST`, `POST /{name}/schema`, `POST /{name}/cache-policy`, `POST /{name}/triggers`, `DELETE /{name}/triggers`, `GET /{name}/triggers`, `POST /activate`, `GET /search`, **`GET /sources`**, `GET /{name}`, `GET /{name}/history`, `DELETE /{name}` |
| `AdminAssetRegistryController` | `/admin/api/v1/asset-registry` | `GET`, `GET /all`, `GET /{assetToken}`, `POST`, `PUT`, `PUT /activate`, `PUT /deactivate` |
| `AdminAppVersionBoundaryController` | `/admin/api/v1/app-version-boundaries` | `GET`, `GET /all`, `GET /{identifier}`, `POST`, `PUT`, `PUT /activate`, `PUT /deactivate` |
| `AdminLayoutResolutionController` | `/admin/api/v1/layout-resolutions` | `GET /all`, `GET`, `POST`, `PUT`, `DELETE`, `PUT /activate` |
| `AdminCompositeCohortDefinitionController` | `/admin/api/v1/composite-cohort-definitions` | `GET`, `GET /all`, `POST`, `PUT`, `DELETE`, `PUT /activate` |
| `AdminEventRegistryController` | `/admin/api/v1/event-registry` | `POST`, `GET /search`, `GET`, `GET /{eventName}`, `DELETE /{eventName}` |
| `AdminConfigEngineController` | `/admin/api/v1/config-engine` | `GET`, `POST /enable-all`, `POST /disable-all`, `POST /whitelist/{userId}`, `DELETE /whitelist/{userId}` |
| `AdminWidgetPreviewController` | `/admin/api/v1/widgets` | `POST /preview`, `POST /preview-batch` |
| `AdminScreenPreviewController` | `/admin/api/v1/screens` | `POST /preview` |
| `AdminRegistryController` | `/admin/api/v1/registry` | `GET /wrt-ids` |
| `AdminTransformerController` | `/admin/api/v1/transformers` | `GET` — discovery of the config-DSL transformer vocabulary |
| `AdminSemanticTypeController` | `/admin/api/v1/semantic-types` | `GET` — discovery of the DSL type system |
| `AdminNavbarController` | `/admin/api/v1/navbar` | `GET/POST/PUT/DELETE /resolutions`, `PUT /resolutions/activate`, `GET /resolutions/all`, `GET /skeletons/all`, `POST /skeletons`, `POST /skeletons/activate`, `GET/DELETE /skeletons/{id}`, `GET /tabs/all`, `POST /tabs`, `PUT /tabs`, `GET /tabs/{tabId}` |
| `AdminPromoScreenController` | `/admin/api/v1/promo-screens` | `GET`, `GET /{id}`, `POST`, `PUT /{id}` |

Admin traffic is tiny: the busiest admin endpoint over 7 days of sampled prod spans is `GET /admin/api/v1/wrt-configs/{wrtId}` at 21 hits.

**Admin error profile** (7 days, prod, `status:error`): the top admin failures are `MethodArgumentNotValidException` on `AdminAssetRegistryController.create` (23) and `AdminLayoutResolutionController.create` (19) — operators submitting invalid bodies — and `CanvasServiceException` on the various `getActive`/`getComponentById` reads (21 + 13 + 8 + 2 + 2), which is the normal "not found" shape.

> ⚠️ **Gotcha:** `GET /search` on the config endpoints **ignores its parameters** — a filtered search silently returns everything. Do not build a workflow that trusts the filter.

> ⚠️ **Gotcha:** `GET /admin/api/v1/components/{componentId}/usages` returns `[]` for any WRT id and fails open. Empty does **not** mean unused.

> ⚠️ **Gotcha:** `DELETE /admin/api/v1/components/{componentId}` returns 200 and will happily archive a component that a live layout still references, blanking that region of the screen.

### 8.3 Curl examples

```bash
BASE=https://<host>/canvas

# Render a screen as a real user
curl -sS -X POST "$BASE/api/v1/screens/query" \
  -H 'content-type: application/json' \
  -H 'x-user-id: 9f3c1b7e-0000-0000-0000-000000000000' \
  -H 'x-country: GB' \
  -H 'x-diaspora-country: IN' \
  -H 'x-app-platform: ANDROID' \
  -H 'x-app-version-name: 8.9.2' \
  -d '{"screen_name":"HOME"}' | jq '.layout.cohort_id, [.layout.items[].id]'

# Refresh two widgets
curl -sS -X POST "$BASE/api/v1/widgets/query" \
  -H 'content-type: application/json' \
  -H 'x-user-id: 9f3c…' -H 'x-country: GB' -H 'x-app-platform: ANDROID' \
  -d '{"widget_ids":["wrt.fx_rates_card"]}'

# Report an impression
curl -sS -i -X POST "$BASE/api/v1/widgets/events" \
  -H 'content-type: application/json' \
  -H 'x-user-id: 9f3c…' -H 'x-country: GB' -H 'x-app-platform: ANDROID' \
  -H 'x-session-id: s-88f1' \
  -d '{"event_type":"VIEW","tracking_keys":["wrt.fx_rates_card"]}'
# -> HTTP/1.1 202

# What is currently live for a layout?
curl -sS "$BASE/admin/api/v1/components/layout.home/resolved" | jq

# Which sources can an attribute be registered against?
curl -sS "$BASE/admin/api/v1/attribute-registry/sources" | jq

# Config engine state (the kill switch)
curl -sS "$BASE/admin/api/v1/config-engine" | jq
```

> 💡 **Why these headers are enough:** there is no bearer token. Five headers render any screen for any user off the internal ALB. That is a deliberate consequence of Kong owning auth, and it is also why the ALB is internal-only.

---

## 9. Async surface (queues, events, schedulers)

Canvas has **two SQS queues, one Kafka producer, one Firestore writer, and no cron jobs.**

> ⚠️ **Not instrumented — there are no scheduled jobs in this service.** No `@Scheduled`, no Quartz, no cron. The only startup-time work is `L1CacheWarmer` on `ApplicationReadyEvent`. If you are looking for a nightly batch, it does not exist here.

### 9.1 Queue inventory

| Queue | Type | Direction | Purpose | Consumer | Pollers |
|---|---|---|---|---|---|
| `eventbus-canvas-ext-events-queue-prod-01` | Standard | consume | External domain events that make cached attributes stale | `ExternalEventsConsumer` | 3 (`.EXTERNAL_EVENT_POLLER_COUNT`, default 3) |
| `eventbus-canvas-ext-events-queue-prod-01-dlq` | Standard | — | DLQ for the above | — | — |
| `canvas-widget-interaction-events-prod-01.fifo` | **FIFO** | produce **and** consume | Widget impression / click events | `WidgetInteractionConsumer` | 3 (`.WIDGET_INTERACTIONS_POLLER_COUNT`, default 3) |
| `canvas-widget-interaction-events-prod-01-dlq.fifo` | FIFO | — | DLQ for the above | — | — |

Configuration lives in `application.yml` under `queues:`:

```yaml
queues:
  external-event-sqs-properties:
    consumer-url: ${.EXTERNAL_EVENT_CONSUMER_QUEUE_URL}
    polling-enabled: ${.EXTERNAL_EVENT_POLLING_ENABLED:true}
    region: ${.SQS_REGION}
    poller-count: ${.EXTERNAL_EVENT_POLLER_COUNT:3}
  widget-interactions-sqs-properties:
    consumer-url: ${.WIDGET_INTERACTIONS_QUEUE_URL}
    polling-enabled: ${.WIDGET_INTERACTIONS_POLLING_ENABLED:true}
    region: ${.SQS_REGION}
    poller-count: ${.WIDGET_INTERACTIONS_POLLER_COUNT:3}
```

> 💡 **Why `polling-enabled` matters:** setting either to `false` is the queue-level kill switch. It stops the consumer without stopping the service — useful when a poison-message storm is burning the pod.

### 9.2 Production throughput (30 days, `aws.sqs.*`)

| Metric | ext-events | ext-events DLQ | widget-interactions | widget-interactions DLQ |
|---|---|---|---|---|
| Messages sent, 30d | **15,273,378** | 0 | **1,029,445** | 0 |
| Messages received, 30d | 15,273,502 | 0 | 1,029,479 | 0 |
| Avg rate | ≈ 5.9 msg/s | 0 | ≈ 0.40 msg/s | 0 |
| Backlog (`approximate_number_of_messages_visible`) — avg | 0.364 | 0 | 0.0000231 | 0 |
| Backlog — **worst** | **60.85** | 0 | 0.004167 | 0 |
| Age of oldest message — avg | 0.0429 s | 0 | 0.0170 s | 0 |
| Age of oldest message — **worst** | **1.333 s** | 0 | 0.592 s | 0 |
| Peak 4-hour bin | 1,476,166 (2026-08-11→13) | — | 14,739 | — |
| Second peak 4-hour bin | 991,336 (2026-08-23) | — | — | — |

Queries used: `avg:aws.sqs.approximate_number_of_messages_visible{queuename:*canvas*} by {queuename}`, `avg:aws.sqs.approximate_age_of_oldest_message{queuename:*canvas*} by {queuename}`, `sum:aws.sqs.number_of_messages_received{queuename:*canvas*} by {queuename}.as_count()`, `sum:aws.sqs.number_of_messages_sent{queuename:*canvas*} by {queuename}.as_count()`, all `now-30d`.

Canvas-side SQS API call volume, 7 days (`operation_name:aws.http`):

| Operation | Calls/7d | p50 | p95 | p99 |
|---|---|---|---|---|
| `Sqs.ReceiveMessage` | 28,514 | 0.034 ms | 0.088 ms | 0.185 ms |
| `Sqs.DeleteMessageBatch` | 6,119 | 5.45 ms | 46.29 ms | 84.36 ms |
| `Sqs.SendMessageBatch` | 3,331 | 14.22 ms | 46.29 ms | 89.57 ms |

**How to read this:** both queues are essentially always empty. A backlog of 60 messages and a 1.3-second oldest-message age are the *worst* readings in 30 days on the busier queue — that is a queue keeping up comfortably. **Both DLQs have been at zero for 30 days**, which means the ack contract in [§10.6](#106-flow-external-event-consumer--invalidate-stale-attributes) is working: nothing has been unprocessable. The 1.48M-message 4-hour spike on 2026-08-11→13 is ~103 msg/s sustained, roughly 17× normal, and the backlog stayed under 0.31 through it — the consumers absorbed it.

> ⚠️ **The `Sqs.ReceiveMessage` p50 of 0.034 ms is not a real network round trip.** Long-poll receives that return immediately with no message dominate the distribution. Do not read it as "SQS is fast".

### 9.3 Queue 1 — `eventbus-canvas-ext-events-queue-prod-01`

#### What's happening (plain English)

Other services publish events onto a shared event bus when something changes — a transfer moves state, a KYC completes, a reward is granted. Canvas subscribes to a queue fed from that bus. When a message arrives, Canvas looks up "which cached pieces of data does this event make wrong, and for which user?", deletes those Redis keys, and writes a Firestore document so the user's app knows to re-fetch its screen. If Canvas is subscribed to an event nobody has configured, it counts it and throws the message away. If the *configuration* is wrong — the event says where the user id lives and it isn't there — it throws, so the message retries once and then lands in the DLQ where a human can see it.

#### Message schema

The envelope is `tech.vance.commons.eventbus.dto.Event` (from the shared commons library):

| Field | Type | Meaning |
|---|---|---|
| `id` | string | Event id |
| `eventName` | string | Full wire name, e.g. `transfer_state.updated` |
| `payload` | byte[] | Serialised body — the shape is owned by the producing service |
| `entityId` | string | Usually the user id |
| `entityType` | string | e.g. `user` |

Canvas re-reads it through `EventMessage.of(event, objectMapper)` into a generic tree (`EventWireTree`), so it can apply the registry's `user_id_locator` slash path (e.g. `payload/user_id`) without knowing the concrete DTO.

Example message:
```json
{
  "id": "evt-9c1f",
  "event_name": "transfer_state.updated",
  "entity_id": "9f3c1b7e-…",
  "entity_type": "user",
  "payload": { "user_id": "9f3c1b7e-…", "transfer_id": "t-4471", "state": "FULFILLED" }
}
```

#### Delivery guarantees, batching, ack

| Property | Value | Source |
|---|---|---|
| Ordering | none (standard queue) | queue type |
| Delivery | at-least-once | SQS standard |
| Batch size | **1** (`prefetchCount = 1`) | `ExternalEventsConsumer` Javadoc |
| Concurrency | 3 pollers | `.EXTERNAL_EVENT_POLLER_COUNT` |
| Visibility timeout | ~60 s | `ExternalEventsHandler` Javadoc — ❓ set queue-side, not in this repo |
| `maxReceiveCount` | **2** — one retry, then DLQ | `ExternalEventsHandler` Javadoc |
| Ack | return = delete, throw = retry then DLQ | `ExternalEventsHandler.handleEvent` |

> 💡 **Why batch size 1.** The poller deletes the whole batch when the receiver returns. With `prefetchCount = 1` a throw cannot strand a sibling message's success, which is what makes the batch-level delete equivalent to a per-message ack.

The ack policy, stated in `ExternalEventsHandler`'s Javadoc as a one-liner worth memorising:

> **Throw when a human can fix the config and replay; delete when replay is meaningless.**

| Outcome | Acked? | Meaning |
|---|---|---|
| `processed` | delete | Mapping found, userId extracted, attributes evicted |
| `no_config` | delete | Nothing in the registry or the jar cares about this event. Harmless authoring gap. |
| `bad_message` | delete | No readable event name. Replaying an unreadable message changes nothing. |
| `bad_config` | **throw** | The registry row's `user_id_locator` does not resolve. A human must fix the row. |
| `transient` | **throw** | Something downstream failed; retry is meaningful. |

A body that will not deserialise at all throws from `ExternalEventsConsumer.receive` — "an unreadable envelope is indistinguishable from a truncated one, so the DLQ is the only honest place for it."

#### Idempotency

Eviction is idempotent by construction: deleting an already-absent Redis key is a no-op, and writing a Firestore timestamp twice just moves the timestamp. There is no dedupe layer and none is needed.

#### Replay

Redrive from the DLQ using the AWS console or CLI ([§15.4](#154-common-operational-tasks)). Because the pipeline is idempotent, redrive is always safe.

#### Metrics

All owned by one bean, `EventInvalidationMetrics`, because every one is tagged by event name and the series count is `events × N`:

| Metric | Type | Tags | Meaning |
|---|---|---|---|
| `canvas.sqs.event.handle` | Timer | none (deliberately) | Per-message processing time. Untagged so latency stays one series. |
| `canvas.sqs.event.outcome` | Counter | `event`, `outcome=processed\|no_config\|bad_config\|bad_message\|transient` | **Exactly one per message** — the ack contract made observable |
| `canvas.event.mapping.resolution` | Counter | `event`, `outcome=db\|legacy\|unknown` | Which leg of the strangler answered. `legacy → 0` is the signal to delete `LegacyEventMappingSource`. |
| `canvas.event_registry.active_events` | Gauge | none | Active rows, set on every L1 load |
| `canvas.event_registry.mapping_drift` | Counter | `event` | The DB care-set disagreeing with the jar for an event both know. Row-level precedence means a later jar edit is silently ineffective — this counter is the only thing that says so. |

> 💡 **Why `processed` and `mapping_drift` are pre-registered at zero for every active event on each L1 load, and why that is load-bearing:** Micrometer creates no series for a counter that never increments, so `increase(...[7d]) == 0` matches *nothing* for an event that never arrives. The "active row, zero traffic" and "drift is flat" dashboards cannot be built without a series sitting at zero. The other outcomes are deliberately **not** pre-registered — they are alert-on-presence.

> ⚠️ **`bad_config` wants a Datadog monitor and does not have one.** The METRICS.md guide flags it explicitly ("this one wants a Datadog monitor (follow-up in the dashboard repo)"). Currently the only signal is the DLQ. And because production does not ship Prometheus metrics to Datadog at all ([§13.1](#131-the-single-most-important-fact-about-canvas-telemetry)), **none of these five metrics exist in prod Datadog** — they exist on stage only.

### 9.4 Queue 2 — `canvas-widget-interaction-events-prod-01.fifo`

#### What's happening (plain English)

When the app shows a card, it tells Canvas. Canvas does not write that to the database on the spot — it drops a message on a queue and immediately returns "accepted", so the app is not waiting. A background loop picks the messages up, throws away any that are a repeat within the same app session, and bumps a counter in MySQL. That counter is what powers "show this card at most three times".

#### Message schema

`WidgetInteractionEvent`, serialised snake_case:

| Field | Type | Meaning |
|---|---|---|
| `user_id` | string | From `x-user-id` |
| `session_id` | string | From `x-session-id` |
| `event_type` | string | `VIEW` or `CLICKED` |
| `tracking_keys` | set of string | Up to 50 keys, each ≤ 128 chars |
| `server_ts` | ISO-8601 instant | Stamped by the controller with `Instant.now()`, **not** client time |

Example:
```json
{
  "user_id": "9f3c1b7e-…",
  "session_id": "s-88f1",
  "event_type": "VIEW",
  "tracking_keys": ["wrt.fx_rates_card", "wrt.offer_banner"],
  "server_ts": "2026-09-01T14:22:07.113Z"
}
```

#### FIFO properties

| Property | Value | Source |
|---|---|---|
| `messageGroupId` | **`userId`** | `WidgetInteractionProducer.java:58–59` |
| `messageDeduplicationId` | **random UUID** | line 60 |
| Ordering | per user, across redrives | consequence of the group id |
| Concurrency | 3 pollers; different users processed in parallel | poller count |

> 💡 **Why `messageGroupId = userId`:** per-user FIFO ordering across redrives is what guarantees the consumer-side upsert cannot land a stale `session_id` on top of a newer one. The cooldown mid-session-stability rule depends on that invariant.

> 💡 **Why a random `messageDeduplicationId` and not a content hash:** SQS FIFO's built-in 5-minute content dedupe would drop *legitimate* repeat impressions inside that window. Real idempotency is owned by the Redis SETNX dedupe in the consumer (30-minute TTL), which is scoped to `(user, session, trackingKey, eventType)` — exactly the right granularity.

#### Consumer pipeline and metrics

Group by event type → flatten to one entry per `(envelope × trackingKey)` → SETNX dedupe → per-type handler aggregates → MySQL upsert → roll back Redis markers on failure. Full walkthrough in [§10.5](#105-flow-widget-interaction-consumer--persist-the-counter).

| Metric | Type | Where | Meaning |
|---|---|---|---|
| `canvas.cooldown.ingest.received` | Counter | `WidgetInteractionController` | Accepted after validation and publish |
| `canvas.cooldown.ingest.rejected_4xx` | Counter, `reason=missing_header\|validation_failed` | `CanvasExceptionHandler` | 4xx on the ingest path |
| `canvas.cooldown.ingest.dropped_duplicate` | Counter | `WidgetInteractionEventDispatcher` | Entries SETNX rejected as duplicates |
| `canvas.cooldown.dedupe.pipeline_failure` | Counter | dispatcher | Redis SETNX pipeline failed → whole batch NACKs |
| `canvas.cooldown.counter_upsert.failure` | Counter | dispatcher | MySQL upsert failed → markers rolled back, batch NACKs |
| `canvas.cooldown.dedupe.rollback_failed` | Counter | `WidgetInteractionDedupe` | Redis `DEL` on the rollback path failed; markers expire on the 24 h… **30-minute** TTL |
| `canvas.cooldown.filter` | Timer | `WidgetCooldownManager` | Read-path suppression evaluation |
| `canvas.cooldown.suppressed` | Counter, `tracking_key` | `WidgetCooldownManager` | A widget suppressed because its cap was reached in a prior session |
| `canvas.cooldown.counter_fetch.failure` | Counter | `WidgetCooldownManager` | SQL counter fetch threw |
| `canvas.cooldown.evaluator.error` | Counter | `WidgetCooldownManager` | Any uncaught exception → fail-open, input returned unchanged |

> ⚠️ **Doc/code disagreement:** `documentation/guides/METRICS.md` describes the dedupe TTL as "24h". The code says `DEDUPE_TTL_SECONDS = 1_800L` — **30 minutes** (`WidgetInteractionDedupe.java:32`), and the class Javadoc agrees ("30min TTL"). **The code is right.**

### 9.5 Kafka producer — `prod-events-default`

| Property | Value |
|---|---|
| Topic | `prod-events-default` (`app.events.producer.default-event-topic` → `.EVENTBUS_DEFAULT_TOPIC`) |
| Bootstrap servers | `.KAFKA_BOOTSTRAP_SERVERS` |
| Event name | `user.reached_home_screen` |
| Entity | `entityType = "user"`, `entityId = userId`, `id = "user.reached_home_screen-" + userId` |
| Payload | `HomeScreenEventDTO {userId, country, event: "REACHED_HOME_SCREEN", appPlatform, appVersionName}` |
| Volume | 11,278 produces/7d, p50 2.87 ms, p95 4.03 ms, p99 9.35 ms |
| Dedupe | `@Cacheable(CacheNameConstants.HOME_SCREEN_EVENT, key = "#userId")` — **5-minute** TTL (`caches.cache-list` → `Canvas_homeScreenEvent: expiry-in-minutes: 5`) |
| Failure handling | `try/catch` around `eventbusProducer.produce`, logs an error, never fails the request |

> ⚠️ **Gotcha:** the dedupe is a Spring `@Cacheable` on a **`void`** method. It works (Spring caches the null return and short-circuits the second call within the window) but it is an unusual construction. It is also why the admin screen-preview path explicitly suppresses analytics: a preview would both fabricate an app-open *and* swallow the user's next genuine one for 5 minutes (`ScreenOrchestrator.java:114–119`).

Volume sanity check: 11,278 events over 7 days against 16.9M screen requests. The 5-minute per-user dedupe is doing almost all of the work — this fires roughly once per user per app-open session, not once per request.

### 9.6 Firestore writer — the live-refresh channel

| Collection | Written by | Trigger |
|---|---|---|
| `HOME_SCREEN_V3_UPDATED` | `ScreenUpdateNotifier` | **Every** attribute-update event |
| `NAVBAR_UPDATED` | `NavbarUpdateNotifier` | Only when the care-set contains `active_cohorts` |

Both write `{documentId: userId, payload: {"timestamp": System.currentTimeMillis()}}`.

Volume: 6,267 `google.firestore.v1.Firestore/Commit` gRPC calls in 7 days, p50 35.70 ms, p95 130.98 ms, p99 184.03 ms — comfortably the slowest thing in the event-consumer path.

Both implement `AttributeUpdateListener` and are fanned out by `AttributesUpdateHandler.handleAttributeUpdates`, which wraps each listener in its own try/catch so one notifier crashing does not prevent the others from running (`AttributesUpdateHandler.java:47–54`).

> 💡 **Why:** this is Canvas's only push channel. The app holds a Firestore listener on its own user document; when the timestamp changes it re-issues a normal `POST /api/v1/screens/query`. That re-query runs the full flow again against a now-cold cache for the evicted attributes, so the user sees fresh data within a second or two of the upstream event.

### 9.7 Async surface diagram

```mermaid
flowchart TD
    subgraph upstream["Other services"]
        SVC["transfer / kyc / rewards services"]
    end
    subgraph bus["Event bus"]
        EB[["shared event bus"]]
    end
    Q1[["SQS eventbus-canvas-ext-events-queue-prod-01<br/>~5.9 msg/s · prefetch 1 · maxReceive 2"]]
    D1[["…-dlq (0 messages / 30d)"]]
    subgraph cv["canvas-service"]
        EC["ExternalEventsConsumer<br/>deserialize + txn id"]
        EH["ExternalEventsHandler<br/>mapping → userId → invalidate"]
        AUH["AttributesUpdateHandler"]
        ACL["AttributeCacheLayer.evictCache()"]
        SUN["ScreenUpdateNotifier"]
        NUN["NavbarUpdateNotifier"]
        WIC["WidgetInteractionController"]
        WIP["WidgetInteractionProducer"]
        WICON["WidgetInteractionConsumer"]
        WIED["WidgetInteractionEventDispatcher"]
        DED["WidgetInteractionDedupe (SETNX, 1800s)"]
        REPO["WidgetEngagementCounterRepository.upsertBatch"]
        SEP["ScreenEventProducer"]
    end
    Q2[["SQS canvas-widget-interaction-events-prod-01.fifo<br/>~0.40 msg/s · group=userId"]]
    D2[["…-dlq.fifo (0 messages / 30d)"]]
    RD[("Redis")]
    MY[("MySQL widget_engagement_counters")]
    FS[("Firestore HOME_SCREEN_V3_UPDATED / NAVBAR_UPDATED")]
    KAFKA[["Kafka prod-events-default"]]
    APP["Mobile app"]

    SVC --> EB --> Q1 --> EC --> EH --> AUH
    EH -. "throw on bad_config / transient" .-> D1
    AUH --> ACL --> RD
    AUH --> SUN --> FS
    AUH --> NUN --> FS
    FS -.->|"listener fires"| APP
    APP -->|"POST /api/v1/widgets/events"| WIC --> WIP --> Q2
    Q2 --> WICON --> WIED --> DED --> RD
    WIED --> REPO --> MY
    WIED -. "throw after rollback" .-> D2
    APP -->|"POST /api/v1/screens/query"| SEP -->|"user.reached_home_screen"| KAFKA
```

**What to look at:** the loop on the right-hand side. The app posts an impression, it comes back to the same service through a queue, and it lands in a counter that the *next* screen request reads to decide whether to show that card again. The loop on the left is the freshness path: an upstream event evicts a cache entry and pokes the app, which re-queries.


---

## 10. Core flows (deep dives)

### 10.1 Flow: `POST /api/v1/screens/query` — generate a screen

> 🔄 **Updated 2026-12-21:** `resolveMode` no longer returns `CODE_ONLY`. The only modes are `DB_OVER_CODE` (every user) and `SIMULATED_OVER_DB`. No Java WRT or WUIT is left. Per-user widgets now stay in a local map, not on the L1-cached shared `ResolvedLayoutSkeleton` (`f0bec7b8` fixed a cross-request race). Two steps are new: overlay planning (3b) and overlay resolution (5b). A per-request `RequestAttributeMemo` stops a value from being fetched twice (`2f5944e4`). `canvas.widget.skipped` now has the same tags everywhere: `phase` (`wrt` or `wuit`), `reason` and `wrt` (`f98432a3`).

This is the flow. Everything else in the service exists to support it, or to configure it.

#### What's happening (plain English)

A user in London opens the Aspora app. Their phone asks Canvas: "what does the HOME screen look like for me?"

Canvas works through seven steps.

**First**, it needs to know which corridor this user is on. The gateway usually tells it — "this person sends from the UK to India" — but for a brand-new signup who hasn't finished onboarding, the destination country isn't in their login token yet. In that case Canvas asks the user service directly, live, rather than trusting a cached copy: getting the corridor wrong means showing the wrong screen entirely.

**Second**, it works out which customer segments this user belongs to. It asks the cohort service "what segments is this person in?", gets back raw labels like `HAS_SENT_MONEY` and `PLUS_12M`, and then evaluates a set of stored boolean rules over those labels to produce named segments the product team actually targets, like `PLUS_MEMBER`.

**Third**, it looks up which screen layout matches. There is a table of rows saying "for the HOME screen, in the UK, sending to India, if the user is a `PLUS_MEMBER`, and if their app is at least version 8.9.0, use `layout.home.plus`." It walks those rows in priority order and takes the first that fits, falling back to a catch-all `DEFAULT` row if none does. If even that is missing, the whole request fails — this is one of the few places Canvas will 500.

**Fourth**, it expands that layout into its full structure: the layout contains sections, sections contain widget groups, widget groups contain card slots. It walks that tree breadth-first, one batched database query per level, and comes out with a flat list of every card slot on the screen. This whole result is cached in memory keyed by layout id, so on a warm pod this step costs nothing at all.

**Fifth** — the interesting part — it decides, for every card slot, whether that card appears and which variant of it. This runs in two phases. Phase one asks each card's *rule* what data it needs to make that decision, fetches all of it at once in parallel, and then runs each rule. A rule can say "use this variant", or say nothing at all, in which case the card simply doesn't appear. Before any of that, two cheap filters run: cards that need a newer app version than this user has are dropped, and cards the user has already seen too many times are dropped. Phase two takes the surviving variants, works out what *extra* data they need beyond what phase one already fetched, fetches only that difference, and builds the actual cards.

**Sixth**, it slots those cards back into the structure from step four, in order, stamping each one with its position on the screen.

**Seventh**, it fires an analytics event saying this user reached the home screen (at most once every five minutes per user) and returns the whole tree.

Concretely, for a UK Plus member on app 8.9.2: the layout resolves to `layout.home.plus`, the skeleton expands to 14 card slots, phase one fetches 11 attributes across 7 services in parallel and 4 of those 14 rules return nothing (no active transfer, no KYC nudge needed, no offer, cooldown hit on the prediction card), phase two fetches 2 extra attributes for the 10 surviving variants, and the response is a tree of 10 widgets plus a header. The whole thing takes about 28 milliseconds at the median.

#### How it works in code

Entry point: `controller/ScreenController.java:27–33`.

```java
@PostMapping("/query")
public ResponseEntity<ScreenContext> getScreenContext(
        SecureUserDeviceRichContext context,
        @Valid @RequestBody ScreenContextRequest request) {
    log.info("Fetching screen context for: {}", request.getScreenName());
    return ResponseEntity.ok(screenOrchestrator.generateScreen(context, request));
}
```

`service/orchestrators/ScreenOrchestrator.java:90–123` is the whole flow, and it is worth reading in full because it is only 30 lines:

```java
public ScreenContext generateScreen(SecureUserDeviceRichContext ctx, ScreenContextRequest request,
                                    boolean enableAnalytics) {
    // 0. Resolve diaspora country from origin country when the header is absent
    diasporaCountryResolver.applyDiasporaCountry(ctx);
    // 1. Resolve user's eligible cohorts
    Set<String> eligibleCohorts = userCohortResolver.resolveCohorts(ctx);
    // 2. Resolve layout ID and cohort by matching eligible cohorts against candidates
    LayoutResolutionResult layoutResult = layoutResolver.resolveLayout(ctx, request, eligibleCohorts);
    // 3. Resolve skeleton (BFS traversal, collects widget rule IDs)
    ResolvedLayoutSkeleton skeleton = layoutSkeletonResolver.resolve(ctx, layoutResult.layoutId());
    // 4. Resolve widgets (two-phase: rule resolution → template hydration)
    widgetResolver.resolveWidgetsForSkeleton(ctx, skeleton);
    // 5. Assemble layout tree with resolved widgets (includes footer hydration)
    Layout layout = (Layout) componentTreeAssembler.assemble(skeleton.getRootComponentId(), skeleton);
    layout.setCohortId(layoutResult.cohortId());
    layout.setHeader(componentTreeAssembler.assembleHeader(skeleton));
    // 6. Publish screen-level events
    if (enableAnalytics) {
        screenEventProducer.publishScreenEvents(ctx, request);
    }
    // 7. Build screen context response
    return buildScreenContext(request, layout);
}
```

**Step 0 — diaspora country.** `service/DiasporaCountryResolver.java:65–90`. No-op if `x-diaspora-country` was present. Otherwise calls `UsersServiceClient.getIAData` for `IAAttributeName.USER_DETAILS` and writes `originCountry` onto the context. Any failure is caught and logged at WARN, leaving the value blank — `LayoutResolver` then applies `AppConstants.DEFAULT_DIASPORA_COUNTRY` (`"IN"`).

**Step 1 — cohorts.** `service/UserCohortResolver.java:47–55` → `RawCohortProviderFactory.getRawCohorts(ctx)` → `CompositeCohortResolver.resolveCompositeCohorts(rawCohorts)`.

`RawCohortProviderFactory` collects the attributes every enabled `IRawCohortSignalProvider` needs, adds `IAAttributeName.ACTIVE_COHORTS`, and does **one** parallel fetch for the lot. Cohort-service results pass through as-is; the signal providers exist only for cohorts the cohort service cannot yet determine (e.g. "has completed a remittance") and are explicitly documented as temporary.

**Step 2 — layout.** `service/LayoutResolver.java:62–93`.

```java
if (request.getLayoutId() != null) {                       // line 66 — the test override
    return new LayoutResolutionResult(request.getLayoutId(), CohortNameConstants.DEFAULT);
}
String screenName = request.getScreenName().name();
String country = ctx.getCountryCode();
String diasporaCountry = StringUtils.defaultIfBlank(
        ctx.getDiasporaCountryCode(), AppConstants.DEFAULT_DIASPORA_COUNTRY);   // line 72–73

List<LayoutResolution> candidates = layoutResolutionCacheService
        .findCandidatesByScreenAndCountryAndDiasporaCountryOrderedByPriorityDesc(
                screenName, country, diasporaCountry);                          // line 76
LayoutResolution winner = CohortBasedResolver.resolve(
        candidates, eligibleCohorts, ctx.getAppVersion(), ctx.getPlatformRaw()); // line 81
if (winner != null) { … return new LayoutResolutionResult(winner.getLayoutId(), winner.getCohortName()); }
log.error("No layout resolution found for screen={}, country={}, diasporaCountry={}, eligibleCohorts={}", …);
throw CanvasErrorTemplate.LAYOUT_RESOLUTION_NOT_FOUND.toException();            // line 92 — HTTP 500
```

`CohortBasedResolver.resolve` walks candidates highest-priority first, checking cohort membership **and** version gate, then falls back to the explicit `DEFAULT` row *ignoring both* (per the class Javadoc, lines 39).

**Step 3 — skeleton BFS.** `service/LayoutSkeletonResolver.java:88–139`. `resolve()` is a one-liner: `return cache.get(layoutId)`. The Caffeine `CacheLoader` is `resolveFromSource`:

```java
List<String> currentLevel = List.of(layoutId);
while (!currentLevel.isEmpty()) {
    depth++;
    List<ComponentSkeletonRecord> fetched = componentSkeletonService.getComponentsByIds(currentLevel);
    addToComponents(fetched, currentLevel, components, visitedIds);
    currentLevel = extractNextLevel(fetched, widgetRuleTemplateIds, visitedIds);
}
```

One batched `WHERE component_id IN (…) AND is_active = ?` per level, typically 3–4 levels. `extractNextLevel` (lines 189–230) collects `WIDGET_RULE` items into `widgetRuleTemplateIds` and pushes everything else onto the next level, and has the header special case at lines 205–211. `addToComponents` (lines 163–183) throws `NOT_FOUND` if any requested id came back missing — that is the "Components not found: […]" 500.

Log line to look for: `Resolved layout: layoutId=…, depth=…, components=…, widgetRuleTemplates=…, footerItems=…` (line 129).

**Step 4 — two-phase widget resolution.** `widget_generators/core/resolver/WidgetResolver.java:149–172` → `resolveWidgets(ctx, wrtIds, WidgetResolutionOptions.defaults())`.

Inside `resolveWidgets` (lines 84–119):
1. Pick the attribute provider — production always the real `AttributesFetcher` (line 91–93).
2. `resolveMode(ctx, opts)` (lines 187–204): `configEngineFlag.isEligible(ctx.getUserId()) ? DB_OVER_CODE : CODE_ONLY`.
3. `generatorResolver.resolveWrts(mode, wrtIds, opts)` resolves each id to an implementation — a DB config row wrapped in an adapter, or the Java `@Service` bean. Ids that resolve to nothing become per-widget `CONFIG_NOT_FOUND` skips rather than failing the batch.
4. **Phase 1** — `wrtResolver.resolve(...)`.
5. `generatorResolver.resolveWuits(...)` for the chosen WUIT ids.
6. **Phase 2** — `wuitHydrator.hydrate(...)`.

**Phase 1 in detail** — `WidgetRuleTemplateResolver.resolve` (lines 74–138):

```java
// a) app version gate, before ANY attribute work
for (String wrtId : wrtIds) {
    AppVersionGate gate = resCtx.wrt(wrtId).getAppVersionGate();
    if (AppVersionGateManager.isEligible(ctx.getAppVersion(), ctx.getPlatformRaw(), gate)) {
        eligibleWrtIds.add(wrtId);
    } else { versionFilteredWrts.put(wrtId, null); }
}
// b) cooldown filter, still before attribute fetch  (lines 104–110)
eligibleWrtIds = cooldownManager.applyCooldown(ctx, beforeCooldown, resCtx);
// c) collect requirements from the survivors only  (line 113)
// d) one batched parallel fetch                    (line 122)
FetchedAttributes fetchedAttrs = fetchAttributes(ctx, allAttrNames, attributeProvider);
// e) topologically sort by depends_on, then evaluate (resolveWrts, lines 164–238)
```

The evaluation loop (lines 199–235) does three things per WRT: check that no **critical** attribute failed (skip + `canvas.widget.skipped{phase=wrt,reason=critical_attribute_failure}` if so), build a `WidgetGenerationRequest` carrying the attribute values *and* the peers resolved so far, and call `resolveWidgetUiTemplateId`. A thrown exception is caught, counted on `canvas.widget.skipped{phase=rule, reason=…, wrt=…}`, and mapped to `null`.

Dependency ordering: `TopologicalSorter.sort(depGraph, wrtIds)`. A `CyclicDependencyException` at runtime logs an ERROR and **falls back to unordered evaluation** rather than failing (lines 188–192).

**Phase 2 in detail** — `WidgetUiTemplateHydrator.hydrate`:

```java
Set<String> deltaAttrNames = wuitAttrNames.stream()
        .filter(name -> !phase1Attrs.getAttemptedAttributes().contains(name))
        .collect(Collectors.toSet());
DistributionSummary.builder("canvas.attribute.phase2_delta").register(meterRegistry)
        .record(deltaAttrNames.size());
if (!deltaAttrNames.isEmpty()) { phase2Attrs = fetchAttributes(ctx, deltaAttrNames, attributeProvider); }
FetchedAttributes allAttrs = phase1Attrs.merge(phase2Attrs);
```

Then per widget: critical check → `resCtx.wuit(wuitId).generate(ctx, request, attributeParser)` → `widget.setId(wrtId)` → default the tracking key if the WRT has a cooldown config and the WUIT did not set one itself.

> 💡 **Why the delta filter uses `getAttemptedAttributes()` and not the successful ones:** an attribute that was fetched in Phase 1 and *failed* must not be re-fetched in Phase 2. Attempted, not succeeded, is the right set.

**Step 5 — assembly.** `assembler/ComponentTreeAssembler.assemble(rootComponentId, skeleton)` walks the same tree with an `AssembleVisitor`, pulling each widget out of `skeleton.getResolvedWidgets()` by WRT id. Render paths are computed as dotted 1-based indices (`traverse`, lines 118–147), with decorative widgets (dividers) excluded from the index so a divider does not shift every card's analytics path (`traverseLayoutItems`, lines 163–170). `assembleHeader` (lines 76–83) re-runs the same traversal rooted at the header section with `renderPathEnabled = false`.

**Step 6 — analytics.** `ScreenEventProducer.publishScreenEvents` fires only for `ScreenName.HOME`, into `HomeScreenEventCache` which is `@Cacheable` per userId for 5 minutes.

#### Sequence diagram

```mermaid
sequenceDiagram
    autonumber
    participant APP as Mobile app
    participant K as Kong
    participant SC as ScreenController
    participant SO as ScreenOrchestrator
    participant DCR as DiasporaCountryResolver
    participant UCR as UserCohortResolver
    participant AF as AttributesFetcher
    participant RD as Redis canvas:attr:*
    participant SRC as 17 IAttributeSource beans
    participant LR as LayoutResolver
    participant L1 as L1 Caffeine
    participant MY as MySQL
    participant LSR as LayoutSkeletonResolver
    participant WR as WidgetResolver
    participant CD as WidgetCooldownManager
    participant P1 as WidgetRuleTemplateResolver
    participant P2 as WidgetUiTemplateHydrator
    participant CTA as ComponentTreeAssembler
    participant SEP as ScreenEventProducer
    participant KF as Kafka prod-events-default

    APP->>K: POST /canvas/api/v1/screens/query {screen_name:HOME}
    K->>SC: + x-user-id, x-country, x-app-platform, x-app-version-name
    SC->>SO: generateScreen(ctx, request)
    SO->>DCR: applyDiasporaCountry(ctx)
    alt x-diaspora-country absent
        DCR->>SRC: users-service IA query USER_DETAILS (live, uncached)
        SRC-->>DCR: originCountry=IN
    end
    SO->>UCR: resolveCohorts(ctx)
    UCR->>AF: fetchAttributes(ACTIVE_COHORTS + provider attrs)
    AF->>RD: MGET canvas:attr:{user}:*
    RD-->>AF: hits / misses
    AF->>SRC: parallel IA queries for misses (virtual threads)
    SRC-->>AF: IAAttribute values
    AF->>RD: SET misses with per-attribute TTL
    AF-->>UCR: FetchedAttributes
    UCR-->>SO: {PLUS_MEMBER, HAS_SENT_MONEY}
    SO->>LR: resolveLayout(ctx, request, cohorts)
    LR->>L1: Canvas_layoutResolution
    L1->>MY: SELECT … FROM layout_resolution WHERE screen/country/diaspora ORDER BY priority DESC
    MY-->>L1: candidates
    LR-->>SO: layoutId=layout.home.plus, cohortId=PLUS_MEMBER
    SO->>LSR: resolve(ctx, layout.home.plus)
    LSR->>L1: Canvas_resolvedLayouts
    alt cache miss
        loop per BFS level (3-4)
            L1->>MY: SELECT … FROM component_skeletons WHERE component_id IN (…) AND is_active
            MY-->>L1: rows
        end
    end
    LSR-->>SO: ResolvedLayoutSkeleton {components, widgetRuleTemplateIds, footerItems}
    SO->>WR: resolveWidgetsForSkeleton(ctx, skeleton)
    WR->>WR: resolveMode -> DB_OVER_CODE or CODE_ONLY (feature flag)
    WR->>P1: resolve(ctx, wrtIds, resCtx, attributesFetcher)
    P1->>P1: app version gate filter
    P1->>CD: applyCooldown(ctx, eligible, resCtx)
    CD->>MY: SELECT … FROM widget_engagement_counters WHERE user_id AND event_type AND tracking_key IN (…)
    MY-->>CD: counters
    CD-->>P1: survivors
    P1->>AF: fetchAttributes(union of WRT required attributes)
    AF-->>P1: FetchedAttributes
    P1->>P1: topo-sort by depends_on, evaluate each rule
    P1-->>WR: WrtResolutionResult {wrtToWuitMap, fetchedAttributes}
    WR->>P2: hydrate(ctx, wrtResult, resCtx, attributesFetcher)
    P2->>AF: fetchAttributes(delta only)
    AF-->>P2: FetchedAttributes
    P2->>P2: generate() per WUIT, setId(wrtId), set tracking_key
    P2-->>WR: Map wrtId -> BaseWidget
    WR-->>SO: skeleton.resolvedWidgets populated
    SO->>CTA: assemble(rootComponentId, skeleton)
    CTA-->>SO: Layout with render paths
    SO->>CTA: assembleHeader(skeleton)
    CTA-->>SO: Section or null
    SO->>SEP: publishScreenEvents(ctx, request)
    SEP->>KF: user.reached_home_screen (deduped 5 min per user)
    SO-->>SC: ScreenContext
    SC-->>K: 200 JSON
    K-->>APP: 200 JSON
```

#### Data touched

| Step | Reads | Writes |
|---|---|---|
| 0 | users-service `USER_DETAILS` (live HTTP, **no cache**) | context object only |
| 1 | Redis `canvas:attr:*`, cohort-service, plus whatever the signal providers need | Redis `canvas:attr:*` (warms misses) |
| 2 | `layout_resolution` (via L1) | — |
| 3 | `component_skeletons` (via L1) | — |
| 4 | `widget_engagement_counters` (read), `wrt_config` + `wuit_config` (via L1, config path only), `app_version_boundary` (via L1), `asset_registry` (via L1), all Phase-1/2 attributes | Redis attribute cache |
| 5 | `feature_flag` (via L1, for the mode decision) | — |
| 6 | — | Kafka `prod-events-default`; the `Canvas_homeScreenEvent` Spring cache |

#### Transaction boundaries

**There are none.** The whole flow is read-only against MySQL. The only writes are the Redis cache warm and the Kafka event, and neither is transactional with anything. An interrupted request leaves: possibly some warm Redis entries (harmless — they are the values a completed request would have written), and possibly a published Kafka event with no response delivered (harmless — it is an analytics signal).

#### Alternate paths

| Path | Trigger | Behaviour |
|---|---|---|
| **Missing header** | `x-user-id` / `x-country` / `x-app-platform` absent | 400 `MISSING_REQUIRED_HEADER` before any work |
| **Layout override** | `layout_id` in the body | Steps 1–2 skipped; `cohortId = DEFAULT` |
| **Diaspora lookup fails** | users-service down or `USER_DETAILS` errors | Caught, WARN logged, blank → defaults to `IN` |
| **Cohort fetch fails** | cohort-service down | 🔥 `ACTIVE_COHORTS` errors → user has no cohorts → only the `DEFAULT` layout row can match. **Everyone gets the default screen.** |
| **No layout matched** | No candidate passes and no `DEFAULT` row exists | ERROR log + `LAYOUT_RESOLUTION_NOT_FOUND` → HTTP 500 |
| **Skeleton references a missing component** | Someone archived a component a live layout uses | `NOT_FOUND` "Components not found: […]" → HTTP 500. **The whole screen fails, not just that region.** |
| **Component has a null skeleton or null items** | Bad row | WARN `Skipping component with null skeleton or items: {id}`, that subtree is empty, screen still renders |
| **WRT id not resolvable** | Config-only id with no active row, in `DB_OVER_CODE` mode | Per-widget `CONFIG_NOT_FOUND` skip; other widgets unaffected |
| **App version gate fails** | User's app is too old | Widget silently absent. Dependent WRTs see it as "not visible". |
| **Cooldown cap hit** | `event_count >= max_views` AND current session ≠ last session | Widget silently absent; `canvas.cooldown.suppressed{tracking_key}` |
| **Cooldown evaluation throws** | Redis/MySQL problem inside the filter | **Fail-open** — input returned unchanged; `canvas.cooldown.evaluator.error` |
| **Critical attribute failed (Phase 1)** | An attribute marked `critical` errored | Widget dropped; `canvas.widget.skipped{phase=wrt,reason=critical_attribute_failure}` |
| **WRT throws** | Bug or bad config | Widget dropped; `canvas.widget.skipped{phase=rule,reason=transformer_coercion\|config_error\|error,wrt=…}` |
| **Cyclic `depends_on`** | Bad config | ERROR log, **unordered evaluation fallback**, request still succeeds |
| **Critical attribute failed (Phase 2)** | Delta attribute errored | Widget dropped; `canvas.widget.skipped{phase=wuit,reason=critical_attribute_failure}` |
| **WUIT throws** | Bug or bad config | Widget dropped; `canvas.widget.skipped{phase=hydration,reason=…,wuit=…}` |
| **Every widget filtered** | Legitimately, or a bad config day | 200 with an empty (or header-only) layout. **This is not an error and nothing alerts on it.** |
| **Header collapses to empty** | Every header widget filtered | `layout.header` is `null` |
| **Kafka publish fails** | Broker unavailable | Caught in `HomeScreenEventCache`, ERROR logged, response unaffected |

> 🔥 **Incident risk: "everything filtered" is silent.** A screen that returns 200 with zero widgets looks identical to a healthy request in every metric Canvas emits in production (APM sees a fast 200). There is **no metric for widgets-per-response** and no alert on it. The `canvas.widget.skipped` counters that would catch it exist in code but do not reach prod Datadog ([§13.1](#131-the-single-most-important-fact-about-canvas-telemetry)).

#### Idempotency and retries

The endpoint is safe to retry. Canvas performs no retries of its own — `retry-attempts: 0` on every OkHttp client. A failed downstream call is a failed attribute, which is a dropped widget.

#### What you see while it runs

| Signal | Where |
|---|---|
| `Incoming Request: Method=POST, URI=/canvas/api/v1/screens/query, Headers={…}` | INFO, `RequestResponseLoggingFilter` |
| `Fetching screen context for: HOME` | INFO, `ScreenController:31` |
| `Raw cohorts: […]` / `Composite cohorts: […]` | DEBUG, `UserCohortResolver:49,52` |
| `Resolved layout=… for screen=…, country=…, diasporaCountry=…, cohort=…` | DEBUG, `LayoutResolver:85` |
| `Resolved layout: layoutId=…, depth=…, components=…, widgetRuleTemplates=…, footerItems=…` | INFO, `LayoutSkeletonResolver:129` (only on L1 miss) |
| `WRT {id} resolved to WUIT {id}` / `WRT {id} filtered out widget` | DEBUG, `WidgetRuleTemplateResolver:224,226` |
| `WRT {id} skipped: critical attributes failed: […]` | WARN, line 206 |
| `Widget resolution complete: N WRTs → M resolved to a WUIT → K widgets` | **INFO**, `WidgetResolver:168` — the single most useful line in the log |
| APM span | `service:canvas-service`, `operation_name:servlet.request`, `resource_name:POST /api/v1/screens/query` |
| Metrics (**stage only**) | `canvas.screen.generate`, `canvas.layout.resolve`, `canvas.skeleton.resolve`, `canvas.widget.resolve.skeleton`, `canvas.wrt.resolve`, `canvas.wuit.hydrate`, `canvas.tree.assemble`, `canvas.tree.assemble.header`, `canvas.attribute.*` |

The log line `Widget resolution complete: 14 WRTs → 10 resolved to a WUIT → 10 widgets` tells you at a glance: 14 slots existed, 4 rules hid their widget, and none of the 10 chosen templates failed to render. If the second and third numbers diverge, Phase 2 is dropping widgets.

#### End-to-end worked example

**Input**

```
POST /canvas/api/v1/screens/query
x-user-id: 9f3c1b7e-4a2d-4c11-9f88-7ac0e2b41d55
x-country: GB
x-diaspora-country: IN
x-app-platform: ANDROID
x-app-version-name: 8.9.2
x-session-id: s-88f1
{"screen_name":"HOME"}
```

**Trace**

| Step | Result |
|---|---|
| 0 | `x-diaspora-country` present → no users-service call |
| 1 | cohort-service returns raw `{ACTIVE_USER, PLUS_12M, HAS_SENT_MONEY}`; composite rules yield `{PLUS_MEMBER, RETURNING_SENDER}` |
| 2 | `layout_resolution` candidates for `(HOME, GB, IN)` ordered by priority: `id=312 PLUS_MEMBER prio=100 gate>=8.9.0` → cohort matches, 8.9.2 ≥ 8.9.0 → **winner**. `layoutId=layout.home.plus`, `cohortId=PLUS_MEMBER` |
| 3 | L1 hit on `Canvas_resolvedLayouts:layout.home.plus` → 0 queries; 14 WRT ids, 1 footer item, header `section.product_summary` |
| 4a | Version gate: 14 → 13 (`wrt.gold_xsell_v2` needs `GOLD_LAUNCH` = Android 9.1.0) |
| 4b | Cooldown: 13 → 12 (`wrt.prediction_contest_card` at `event_count=3 >= max_views=3`, `last_session_id=s-7712 ≠ s-88f1` → suppressed; `canvas.cooldown.suppressed{tracking_key=wrt.prediction_contest_card}`) |
| 4c | Union of required attributes = 11 names across 7 sources; Redis `MGET` returns 6 hits, 5 misses; 5 parallel IA calls; total ~90 ms bounded by `reward_service` |
| 4d | 12 rules evaluated in topological order; 3 return `null` (no active transfer, KYC already complete, no eligible offer) → 9 WUITs chosen |
| 4e | Phase 2 delta = 2 attributes not attempted in Phase 1 → one extra call; `canvas.attribute.phase2_delta` records 2 |
| 4f | 9 `generate()` calls, all succeed → 9 widgets, each `id = wrtId`, one carrying `tracking_key` |
| 5 | Assembly: 9 widgets placed, render paths `1`, `2`, `3.1`, `3.2`, … ; header assembled without render paths; footer widget appended |
| 6 | `user.reached_home_screen` published (first request for this user in 5 minutes) |
| 7 | 200, `layout.cohort_id = "PLUS_MEMBER"`, 9 items + header + 1 footer item |

Log line: `Widget resolution complete: 12 WRTs → 9 resolved to a WUIT → 9 widgets`.

**Final DB state:** unchanged. Redis gained 5 attribute entries with TTLs between 5 s and 600 s.

#### Why it's built this way

> 💡 **Why two phases and not one.** Consider the FX rates card: its *rule* needs the latest rate, the historical summary and the alert state to pick one of four variants. Its *variants* need nothing extra. Now consider a card whose rule only needs "does this user have an active transfer?" but whose chosen variant needs the full transfer detail, the beneficiary name and the ETA. In a single-phase design you would fetch all of that for every user, including the 80% with no active transfer. Two phases means the expensive detail fetch happens only for users who will actually see the card. `canvas.attribute.phase2_delta` is the metric that tells you how much that is saving.

> 💡 **Why the version gate and cooldown filters run before the attribute fetch.** Both are cheap and both are pure "will this widget appear at all" decisions. Running them first shrinks the attribute union, which shrinks the fan-out. The cooldown filter costs one indexed MySQL read (p50 0.96 ms) and can remove several widgets' worth of HTTP calls.

> 💡 **Why the same code serves preview.** `generateScreen(ctx, request, enableAnalytics)` is the *only* implementation. Admin preview calls it with `enableAnalytics = false` and nothing else changed. The Javadoc is explicit about why: "preview is worth trusting only because it runs the code real users run, so this is a flag on one side effect rather than a second copy of the flow."

---

### 10.2 Attribute fetching: the shared subsystem

> 🔄 **Updated 2026-12-21:** `RatePredictionAttributeSource` is deleted. The A/B split now comes from cohort-service prediction cohorts (`NEW_PREDICTION_*` and `PREDICTION_*`, `_TEST` / `_CONTROL`). Config `canvas.rate-prediction.enabled-by-country` (`.RATE_PREDICTION_ENABLED_AE` / `_GB`, boolean, default false) replaces the `RATE_PREDICTION_ROLLOUT_<CC>` percentage. After #430 nothing calls `RatePredictionConfig.isEnabledFor`, so this switch is dead config. New attribute sources: canopy-service (`banking_onboarding_status`) and midas (`free_transfer_balance`, `free_transfer_expiry_info`; midas always wins over app-server).

Not an endpoint — the machine every flow above sits on.

#### What's happening (plain English)

Canvas needs data it does not own. A card might need today's exchange rate, the user's KYC status and their rewards balance — three facts from three different services. Fetching them one after another would take as long as the sum; fetching them at once takes as long as the slowest.

So Canvas does this: given a list of the data it needs, it first checks Redis for anything it already has a fresh copy of. Whatever is missing gets grouped by which service can answer it, and then one lightweight thread is started per *service* — not per fact — so a service that can answer five questions is asked once. All the threads run at the same time. Whatever comes back gets written to Redis with a per-fact expiry, from five seconds for an exchange rate to ten minutes for a referral summary.

Crucially, **nothing here ever throws**. If a service is down, every fact it was supposed to supply is marked as errored, and the cards that needed it quietly disappear. One broken service does not break a screen.

#### How it works in code

`attribute_fetcher/AttributesFetcher.java`, `fetchAttributes(SecureUserContext, Set<String>)`:

```java
// 0. Resolve every attribute to its source once — registry row wins, else the legacy jar map.
Map<String, String> sourceByAttribute = sourceProvider.resolveSources(attributeIds);
// 1. Cache first
CachedAttributeResult cacheResult = cacheLayer.getFromCache(
        attributeIds, context.getUserId(), context.getCountryCode(), context.getDiasporaCountryCode());
// … per-attribute canvas.attribute.cache{source,outcome=hit|miss} counters …
if (cacheResult.isFullyHit()) {
    meterRegistry.counter("canvas.attribute.fetch.resolution", "resolution", "fully_cached").increment();
    return new FetchedAttributes(cacheResult.getCacheHits(), attributeIds);
}
meterRegistry.counter("canvas.attribute.fetch.resolution", "resolution",
        cacheResult.hitCount() > 0 ? "partial_cache" : "full_miss").increment();
// 2. Group misses by source and fan out
Map<String, Set<String>> sourceToAttributesMap = groupAttributesBySource(cacheResult.getCacheMisses(), sourceByAttribute);
Set<String> unplaceable = cacheResult.getCacheMisses().stream()
        .filter(attr -> !sourceByAttribute.containsKey(attr)).collect(Collectors.toSet());
if (!unplaceable.isEmpty()) { markAttributesAsError(fetchedResults, unplaceable); }
fetchFromSourcesInParallel(context, sourceToAttributesMap, fetchedResults);
// 3. Cache successes
cacheLayer.cacheResults(fetchedResults, context.getUserId(), context.getCountryCode(), context.getDiasporaCountryCode());
// 4. Merge
```

`fetchFromSourcesInParallel` submits one `Callable` **per source** onto the virtual-thread executor, each wrapped in `VirtualThreadExecutorConfig.withMdc(...)` so the correlation id follows the thread. `waitForAllFutures` joins them all; an `ExecutionException` there is defensive only, because `fetchFromSource` already catches everything.

Source routing (`AttributeSourceProvider`): registry row wins → else the legacy `ia-commons` jar map → else the attribute is unplaceable and is marked errored. Every resolution increments `canvas.attribute.source.resolution{attribute, outcome=db|legacy|unknown}`.

The 17 source beans and their ids (`IAttributeSource.getId()`):

| Bean | id constant |
|---|---|
| `AppServerAttributeSource` | `IAAttributeSourceName.APP_SERVER` |
| `BeneficiaryServiceAttributeSource` | `BENEFICIARY_SERVICE` |
| `CohortServiceAttributeSource` | `COHORT_SERVICE` |
| `FxServiceAttributeSource` | `FX_SERVICE` |
| `GlobalDataAggregationsAttributeSource` | `GLOBAL_DATA_AGGREGATIONS` |
| `GoblinServiceAttributeSource` | `GOBLIN_SERVICE` |
| `MinipitAttributeSource` | `MINIPIT` |
| `PreKycAttributeSource` | `PRE_KYC_CONFIG` |
| `PredictionAttributeSource` | `PREDICTION_SERVICE` |
| `RateIntelligenceAttributeSource` | `RATE_INTELLIGENCE_CONFIG` |
| `RatePredictionAttributeSource` | `RatePredictionRolloutClient.RATE_PREDICTION_CONFIG_SOURCE` |
| `RewardServiceAttributeSource` | `REWARD_SERVICE` |
| `UsersServiceAttributeSource` | `USER_SERVICE` |
| `VerificationServiceAttributeSource` | `VERIFICATION_SERVICE` |
| `WealthServiceAttributeSource` | `WEALTH_SERVICE` |
| `WorkflowOpAttributeSource` | `WORKFLOW_OP` |
| `WorkflowServiceAttributeSource` | `WORKFLOW_SERVICE` |

Three of these (`PRE_KYC_CONFIG`, `RATE_INTELLIGENCE_CONFIG`, `RATE_PREDICTION_CONFIG_SOURCE`) are **not HTTP at all** — they are config-backed sources that read a rollout percentage out of `application.yml` / Parameter Store and answer a boolean eligibility attribute. That is how percentage rollouts are expressed as data the rules engine can read.

`AttributeSourceCatalog` builds the set of legal `source_id` values by reading the live bean map, deliberately **shorter** than the jar's constant list — `IAAttributeSourceName` names sources Canvas has no implementation for, and offering those to an author would produce an attribute that errors at render.

#### Sequence diagram

```mermaid
sequenceDiagram
    autonumber
    participant CALLER as Phase 1 / Phase 2 / cohort resolver
    participant AF as AttributesFetcher
    participant ASP as AttributeSourceProvider
    participant L1 as L1 Canvas_attributeRegistry
    participant ACL as AttributeCacheLayer
    participant RD as Redis
    participant VT as Virtual-thread executor
    participant S1 as fx_service
    participant S2 as goblin_service
    participant S3 as reward_service

    CALLER->>AF: fetchAttributes(ctx, {a,b,c,d,e})
    AF->>ASP: resolveSources({a..e})
    ASP->>L1: registry rows
    L1-->>ASP: a,b -> fx_service ; c,d -> goblin_service ; e -> reward_service
    ASP-->>AF: sourceByAttribute
    AF->>ACL: getFromCache({a..e}, userId, country, diaspora)
    ACL->>RD: MGET canvas:attr:GB:IN:a, canvas:attr:{user}:c, …
    RD-->>ACL: a hit, rest miss
    ACL-->>AF: CachedAttributeResult{hits:{a}, misses:{b,c,d,e}}
    Note over AF: counter canvas.attribute.cache{source,outcome} per attribute<br/>counter canvas.attribute.fetch.resolution{resolution=partial_cache}
    AF->>VT: submit 3 tasks (one per SOURCE, not per attribute)
    par
        VT->>S1: POST /fx-api-service/admin/ia/v1/query {b}
        S1-->>VT: {b:value}
    and
        VT->>S2: POST /goblin-service/admin/ia/v1/query {c,d}
        S2-->>VT: {c:value, d:isError}
    and
        VT->>S3: POST /reward/admin/ia/v1/query {e}
        S3--xVT: SocketTimeoutException after 5s
    end
    Note over AF: canvas.attribute.source_fetch{source,outcome}<br/>canvas.attribute.result{source,outcome} per attribute
    AF->>ACL: cacheResults(successes)
    ACL->>RD: SET canvas:attr:… EX ttl
    AF-->>CALLER: FetchedAttributes{a,b,c ok; d,e error}
```

**What to look at:** three tasks for five attributes. The total latency is `max(fx, goblin, reward)`, and because reward timed out at 5 s that is what this call cost. Attributes `d` and `e` come back marked errored, not missing — the difference matters, because a WRT that declared them `critical` will drop its widget, and one that did not will carry on with a null.

#### Failure semantics

| Failure | Handling | Metric |
|---|---|---|
| Redis read fails | Treated as a full miss (fail-open) | miss counters |
| Attribute unplaceable (no registry row, no jar entry) | Marked errored, **never thrown** | `canvas.attribute.source.resolution{outcome=unknown}` |
| Source bean not found for a resolved id | All its attributes errored, ERROR log `No attribute source registered for sourceId: {id}` | — |
| Source throws (timeout, 5xx, parse) | All its attributes errored, ERROR log | `canvas.attribute.source_fetch{source,outcome=error}` |
| Source returns null response | All errored, WARN `Source {id} returned null response` | same |
| One attribute in a good response is errored | Only that attribute errored | `canvas.attribute.result{source,outcome=error}` |
| Attribute requested but absent from the response | Errored (`createErrorAttribute()`) | same |

> 💡 **Why "never throws" is a hard rule here.** The class Javadoc records the history: an unplaceable attribute *used to* throw out of the metric loop and 500 the entire screen. It was changed to mark-errored in slice W2. A data-layer helper that can 500 a screen is a screen that goes blank because someone typo'd an attribute name in a config row.

> ⚠️ **Gotcha:** unknown enum values in an upstream DTO throw during parse, and that throw is caught at the *source* level — so one bad field in one service's response errors **every attribute that source was asked for**, not just the one containing the bad field.

#### Why it's built this way

> 💡 **Why one task per source, not per attribute.** Every upstream exposes a batch endpoint (`POST …/ia/v1/query` takes a *set* of attribute names). Fanning out per attribute would turn one call to goblin-service into five, multiplying load on the dependency for no latency benefit — the batch already returns everything in one round trip. Grouping by source is what makes total latency `max(source)` rather than `max(attribute)`.

> 💡 **Why virtual threads rather than a fixed pool.** A bounded pool sized for the worst case would be idle almost always and a bottleneck exactly when a dependency is slow. Virtual threads cost ~1 KB of stack each, so the fan-out width is free and the pod can hold thousands of in-flight blocking calls. This is the single design choice that lets Canvas serve 28 rps on 4% of one core.

> 💡 **Why routing is a strangler (registry → jar → errored).** Source routing used to live in a hardcoded `getSourceName` switch in the commons jar. Moving it to `attribute_registry.source_id` had to be per-attribute and unforced: an attribute with no row behaves exactly as it did before. `canvas.attribute.source.resolution{outcome=legacy}` reaching zero is the signal that the jar leg can be deleted. Without that counter the fallback silently becomes permanent — which is why the metric is not optional.

> 💡 **Why the source catalogue is deliberately shorter than the jar's constant list.** `AttributeSourceCatalog` builds its set from the live `IAttributeSource` bean map, not from `IAAttributeSourceName`. The jar names sources Canvas has no implementation for. Offering those in the authoring picker would let someone register an attribute whose every fetch errors at render. Membership in the catalogue proves a fetch is *possible*, not that a name exists.

---

### 10.3 Flow: `GET /api/v1/navbar` — resolve the bottom navigation bar

> 🔄 **Updated 2026-12-21:** the navbar is no longer pure config. `NavbarTagResolver` runs tag rules through the WRT engine, with a user-data fetch (for example the gold balance from wealth), on the virtual-thread executor. Timeout: `canvas.navbar.tag.timeout` (`.NAVBAR_TAG_TIMEOUT`, default **1s**). It fails open. Metric: `canvas.navbar.tag.resolve` (timer, `outcome=shown|none|timeout|error`). The Javadoc says the navbar is fetched "about 6 a second on prod" (`d7efe803`).

#### What's happening (plain English)

The row of tabs at the bottom of the app is also server-driven, and for the same reason: a Plus member might get a "Rewards" tab that a new user does not, and a new market might launch with a different set entirely. This flow is a smaller copy of the screen flow — work out the user's corridor and segments, look up which tab set matches, load that tab set, and return it. It does **not** run any rules or fetch any business data, so it is much faster: 5.7 ms at the median versus 27.5 ms for a screen.

#### How it works in code

`navbar/NavbarController.java:23–26` → `navbar/NavbarOrchestrator.java:32–47`:

```java
public NavbarResponse getNavbar(SecureUserDeviceRichContext ctx) {
    diasporaCountryResolver.applyDiasporaCountry(ctx);                       // 0
    Set<String> eligibleCohorts = userCohortResolver.resolveCohorts(ctx);    // 1
    NavbarResolutionResult resolution = navbarResolver.resolve(ctx, eligibleCohorts);  // 2
    NavbarSkeletonRecord skeleton = navbarSkeletonCacheService.getActiveSkeleton(resolution.getNavbarSkeletonId()); // 3
    return navbarAssembler.assemble(resolution, skeleton);                   // 4
}
```

Steps 0 and 1 are **identical calls** to the screen flow's steps 0 and 1 — same resolvers, same attribute fetch, same cache. Step 2 uses the same `CohortBasedResolver` over `navbar_resolution` rows (`WHERE country = ? AND diaspora_country = ? AND is_active = ? ORDER BY priority DESC, id ASC`, 1,679 executions/7d). Step 3 reads `navbar_skeletons` via `Canvas_navbarSkeletons` (1,889/7d). Step 4 dereferences tab ids against `navbar_tabs` via `Canvas_navbarTabs` (1,375/7d).

```mermaid
sequenceDiagram
    autonumber
    participant APP as Mobile app
    participant NC as NavbarController
    participant NO as NavbarOrchestrator
    participant DCR as DiasporaCountryResolver
    participant UCR as UserCohortResolver
    participant NR as NavbarResolver
    participant L1 as L1 caches
    participant MY as MySQL
    participant NA as NavbarAssembler

    APP->>NC: GET /canvas/api/v1/navbar
    NC->>NO: getNavbar(ctx)
    NO->>DCR: applyDiasporaCountry(ctx)
    NO->>UCR: resolveCohorts(ctx)
    UCR-->>NO: {PLUS_MEMBER}
    NO->>NR: resolve(ctx, cohorts)
    NR->>L1: Canvas_navbarResolution
    L1->>MY: SELECT … FROM navbar_resolution WHERE country AND diaspora_country AND is_active ORDER BY priority DESC, id ASC
    NR-->>NO: navbarSkeletonId=navbar.plus
    NO->>L1: Canvas_navbarSkeletons getActiveSkeleton(navbar.plus)
    L1->>MY: SELECT … FROM navbar_skeletons WHERE skeleton_id AND is_active ORDER BY id DESC LIMIT 1
    NO->>NA: assemble(resolution, skeleton)
    NA->>L1: Canvas_navbarTabs
    L1->>MY: SELECT … FROM navbar_tabs WHERE is_active
    NA-->>NO: NavbarResponse
    NO-->>APP: 200
```

#### Failure paths

| Path | Behaviour |
|---|---|
| No navbar resolution matched | `NAVBAR_RESOLUTION_NOT_FOUND` → HTTP 500 |
| Skeleton id resolves to no active row | `NAVBAR_SKELETON_NOT_FOUND` → HTTP 500 |
| A tab id in the skeleton has no row | `NAVBAR_TAB_NOT_FOUND` → HTTP 500 |
| Cohort fetch fails | Falls to the `DEFAULT` navbar row |

> ⚠️ **Gotcha:** unlike the screen flow, the navbar has **no partial degradation**. A single dangling tab reference 500s the whole navbar. Since there are no FKs, that is one careless `DELETE` away.

#### Why it's built this way

> 💡 **Why a separate resolution table instead of reusing `layout_resolution`?** Navbar resolution has no `screen_name` dimension — a user has one navbar, not one per screen. Reusing the layout table would have meant a magic sentinel screen name. `V007`'s comment says exactly this: "same pattern as layout_resolution, minus screen_name".

> ⚠️ **Gotcha:** the navbar flow performs the **same cohort resolution as the screen flow**, which means the same cohort-service call and the same attribute fetch. An app cold start therefore does that work twice — once for `/navbar` and once for `/screens/query`. The Redis attribute cache (`active_cohorts`, TTL 60 s, USER scope) absorbs the second one.

---

### 10.4 Flow: `POST /api/v1/widgets/events` — record a widget impression

#### What's happening (plain English)

When the app draws a card on screen, it tells Canvas. Canvas does almost nothing with it on the spot: it checks the request is well-formed, stamps a server timestamp, puts it on a queue and immediately replies "accepted". The app never waits for the counter to be written. Everything real happens in the background flow in [§10.5](#105-flow-widget-interaction-consumer--persist-the-counter).

#### How it works in code

`widget_engagement/controller/WidgetInteractionController.java:38–60`:

```java
if (context.getSessionId() == null || context.getSessionId().isBlank()) {
    throw new MissingHeaderException("x-session-id");            // line 46
}
WidgetInteractionEvent envelope = WidgetInteractionEvent.builder()
        .userId(context.getUserId())
        .sessionId(context.getSessionId())
        .eventType(request.getEventType())
        .trackingKeys(request.getTrackingKeys())
        .serverTs(Instant.now())                                  // line 54 — server time, not client
        .build();
producer.publish(envelope);
meterRegistry.counter("canvas.cooldown.ingest.received").increment();
return ResponseEntity.accepted().build();                         // 202
```

`WidgetInteractionProducer.publish` serialises to JSON and produces a FIFO message with `messageGroupId = userId` and a random `messageDeduplicationId`, then logs `Published widget interaction event. userId=…, eventType=…, trackingKeys=…` at INFO.

```mermaid
sequenceDiagram
    autonumber
    participant APP as Mobile app
    participant WC as WidgetInteractionController
    participant WP as WidgetInteractionProducer
    participant Q as SQS canvas-widget-interaction-events-prod-01.fifo
    participant EH as CanvasExceptionHandler

    APP->>WC: POST /api/v1/widgets/events {event_type, tracking_keys}
    alt x-session-id missing/blank
        WC->>EH: MissingHeaderException("x-session-id")
        EH-->>APP: 400 MISSING_REQUIRED_HEADER<br/>+ canvas.cooldown.ingest.rejected_4xx{reason=missing_header}
    else body invalid (@NotBlank / @KnownEventType / @Size)
        WC->>EH: MethodArgumentNotValidException
        EH-->>APP: 400 VALIDATION_FAILED<br/>+ canvas.cooldown.ingest.rejected_4xx{reason=validation_failed}
    else valid
        WC->>WP: publish(envelope with serverTs=now)
        WP->>Q: SendMessage(groupId=userId, dedupId=random UUID)
        WC-->>APP: 202 Accepted<br/>+ canvas.cooldown.ingest.received
    end
```

#### Alternate paths

| Path | Behaviour |
|---|---|
| Missing `x-session-id` | 400, counter `reason=missing_header` |
| `event_type` not `VIEW`/`CLICKED` | 400 via `@KnownEventType`, counter `reason=validation_failed` |
| `tracking_keys` empty, > 50, or an element > 128 chars | 400, same counter |
| JSON serialisation fails | `RuntimeException` → 500 `SERVER_ERROR`. ERROR log `Failed to serialize widget interaction event.` |
| SQS send fails | Propagates → 500. **The impression is lost.** No local buffer, no retry. |

> ⚠️ **Gotcha:** the endpoint is **not idempotent at the HTTP layer** — the app can post the same impression twice and both messages enter the queue. Idempotency is entirely the consumer's Redis SETNX gate. A retry storm from the client is absorbed there, not here.

> 💡 **Why 202 and not 200:** the response is a promise that the message was queued, not that the counter moved. Returning 200 would imply durability the endpoint does not provide.

#### Volume

3,330 sampled hits over 7 days on the endpoint; 1,029,445 messages actually sent to the queue over 30 days (`sum:aws.sqs.number_of_messages_sent{queuename:canvas-widget-interaction-events-prod-01.fifo}.as_count()`). That works out to roughly 0.4 messages per second, against ~28 screen requests per second — so only a small fraction of screen renders produce an impression report. ❓ **Unverified:** whether that ratio is expected (only cooldown-enrolled widgets are reported) or whether client-side reporting is under-firing.

#### Why it's built this way

> 💡 **Why the write is asynchronous at all.** The counter is only ever read at the *start* of the next screen request, and cooldown is a soft product rule, not an invariant. Nothing is harmed by the counter landing a second late. Making the app wait for a MySQL upsert would put a write on the render path of the busiest surface in the product for no user-visible benefit.

> 💡 **Why the server stamps the timestamp.** `serverTs(Instant.now())` at line 54 ignores any client-supplied time. Device clocks are wrong often enough that `last_at` would be unusable, and a client that could set the timestamp could also manipulate cooldown ordering.

> 💡 **Why validation is strict here but absent on `/widgets/query`.** This endpoint writes. `@Size(max = 50)` on the key set and `@Size(max = 128)` per key bound what a malicious or buggy client can push into the queue and then into the counter table. The refresh endpoint has no equivalent cap, which is an inconsistency rather than a decision — see [§10.10](#1010-flow-post-apiv1widgetsquery--refresh-a-subset-of-widgets).

---

### 10.5 Flow: widget-interaction consumer — persist the counter

#### What's happening (plain English)

A background loop picks impression messages off the queue. For each batch it does four things.

First it flattens: one message might say "the user saw these three cards", which becomes three separate entries.

Second it deduplicates. Cards get redrawn constantly as a user scrolls, and the app may report each redraw. But "how many times have you seen this card" means *how many distinct app sessions*, not how many draws. So Canvas asks Redis, for each entry, "is this the first time in this session?" — using an operation that atomically sets a marker only if one isn't already there. Entries that lose that race are dropped.

Third it groups the survivors and bumps a counter row in MySQL: `+1` for the count, update the last-seen time, update the last-seen session id.

Fourth — and this is the part that matters for correctness — if the database write fails, it **deletes the Redis markers it just set** before letting the message fail. Otherwise the retry would find the markers already present, conclude "already seen this session", drop the entries, and the counter would never be written.

#### How it works in code

`widget_engagement/service/WidgetInteractionConsumer.receive` sets a `correlationId` in the MDC, parses each message into a `WidgetInteractionEvent` (a parse failure throws → the whole batch NACKs), and calls `dispatcher.dispatch(envelopes)`.

`WidgetInteractionEventDispatcher.dispatch` groups by `eventType` and calls `dispatchGroup` per type. `dispatchGroup` (lines 59–85) is the whole pipeline:

```java
List<WidgetEngagement> entries = flatten(group);          // one per (envelope × trackingKey)
SetnxResult deduped;
try {
    deduped = dedupe.markFirstOfSession(entries);
} catch (RuntimeException pipelineErr) {
    meterRegistry.counter("canvas.cooldown.dedupe.pipeline_failure").increment();
    throw pipelineErr;                                     // whole batch NACKs
}
int droppedCount = entries.size() - deduped.survivors().size();
if (droppedCount > 0) { meterRegistry.counter("canvas.cooldown.ingest.dropped_duplicate").increment(droppedCount); }
if (deduped.survivors().isEmpty()) { return; }             // nothing to write
try {
    List<WidgetEngagementCounterRecord> rows = handlerFactory.get(eventType).aggregate(deduped.survivors());
    repository.upsertBatch(rows);
} catch (RuntimeException err) {
    meterRegistry.counter("canvas.cooldown.counter_upsert.failure").increment();
    dedupe.rollback(deduped.survivorKeys());               // ← the correctness-critical line
    throw err;
}
```

`WidgetInteractionDedupe.markFirstOfSession` builds one key per entry — `dedupe:{userId}:{sessionId}:{trackingKey}:{eventType}` — and issues a **pipelined** SETNX with `DEDUPE_TTL_SECONDS = 1_800L` (30 minutes). Entries whose SETNX returned `true` survive.

`rollback` issues a `DEL` on the survivor keys; if that itself fails it increments `canvas.cooldown.dedupe.rollback_failed` and logs — the markers then expire naturally within the TTL.

The MySQL write:
```sql
INSERT INTO widget_engagement_counters
  (user_id, tracking_key, event_type, event_count, first_at, last_at, last_session_id)
VALUES (?)
ON DUPLICATE KEY UPDATE
  event_count     = event_count + VALUES(event_count),
  last_at         = VALUES(last_at),
  last_session_id = VALUES(last_session_id)
```
2,928 + 2,274 executions over 7 days, p50 3.95 / 4.20 ms, p99 11.19 / 8.98 ms. (Two `resource_name` variants appear because the obfuscator truncates the long statement differently.)

```mermaid
sequenceDiagram
    autonumber
    participant Q as SQS FIFO (groupId=userId)
    participant WC as WidgetInteractionConsumer
    participant D as WidgetInteractionEventDispatcher
    participant DD as WidgetInteractionDedupe
    participant RD as Redis
    participant H as ViewEventHandler / ClickEventHandler
    participant R as WidgetEngagementCounterRepository
    participant MY as MySQL widget_engagement_counters
    participant DLQ as ...-dlq.fifo

    Q->>WC: receive(messages)
    WC->>WC: MDC correlationId; parse each body
    alt parse fails
        WC--xQ: RuntimeException -> batch NACK
    end
    WC->>D: dispatch(envelopes)
    D->>D: group by event_type
    loop per event-type group
        D->>D: flatten -> one entry per (envelope x trackingKey)
        D->>DD: markFirstOfSession(entries)
        DD->>RD: pipelined SETNX dedupe:{user}:{session}:{key}:{type} EX 1800
        RD-->>DD: [true,false,true,...]
        alt pipeline throws
            DD--xD: RuntimeException
            D->>D: canvas.cooldown.dedupe.pipeline_failure
            D--xQ: NACK -> redeliver -> DLQ after maxReceiveCount
        end
        DD-->>D: survivors + survivorKeys
        D->>D: canvas.cooldown.ingest.dropped_duplicate += dropped
        alt no survivors
            D->>D: return (message still ACKed)
        else
            D->>H: aggregate(survivors)
            H-->>D: counter rows
            D->>R: upsertBatch(rows)
            R->>MY: INSERT ... ON DUPLICATE KEY UPDATE event_count = event_count + VALUES(event_count)
            alt upsert throws
                D->>D: canvas.cooldown.counter_upsert.failure
                D->>DD: rollback(survivorKeys)
                DD->>RD: DEL keys
                alt DEL fails
                    DD->>DD: canvas.cooldown.dedupe.rollback_failed (markers expire on 1800s TTL)
                end
                D--xQ: rethrow -> NACK
                Q-->>DLQ: after maxReceiveCount
            end
        end
    end
```

#### Transaction boundaries

There is **no distributed transaction**, and the code is explicit about it. Redis SETNX and the MySQL upsert are two independent writes. The try/catch spanning handler resolution, aggregation *and* the upsert as one unit is what makes redelivery safe — the comment on lines 51–58 says so directly: "without this, a thrown aggregation/lookup error would leave markers in Redis and silently drop subsequent retries until the 30min TTL."

The failure mode that remains: **upsert succeeds, then the process dies before the SQS delete.** Redelivery finds the markers present, drops the entries as duplicates, and the counter is *not* double-incremented. That is the correct outcome — the dedupe marker is doing double duty as an idempotency token.

The opposite failure — markers set, upsert failed, rollback also failed — leaves those entries un-counted for up to 30 minutes. `canvas.cooldown.dedupe.rollback_failed` is the signal.

#### Alternate paths

| Path | Behaviour |
|---|---|
| All entries deduped | DEBUG `All entries deduped for eventType=…, batchSize=…`; message ACKed, no DB write |
| `trackingKeys` null on an envelope | Skipped in `flatten` (line 92: `if (trackingKeys == null) continue;`) |
| Redis pipeline fails | Counter + rethrow → NACK → redrive → DLQ |
| MySQL upsert fails | Counter + rollback + rethrow → NACK → redrive → DLQ |
| Redis `DEL` on rollback fails | Counter, logged, markers expire on TTL. The batch still NACKs. |
| Unknown `eventType` reaches the dispatcher | `handlerFactory.get(eventType)` — ❓ Unverified whether this throws or returns null; the controller's `@KnownEventType` validator makes it unreachable from the HTTP path |

#### Why it's built this way

> 💡 **Why Redis SETNX and not a MySQL unique constraint.** The natural "have I seen this in this session" key includes `sessionId`, which is not in the counter table's unique index (`user_id, event_type, tracking_key`) — deliberately, because the counter is *cumulative across sessions*. You cannot express "first of session" as a constraint on a table that does not store the session dimension per event. Redis with a TTL matched to session length is the right shape.

> 💡 **Why a 30-minute TTL specifically.** From the class Javadoc: it must outlast `max(session length) + SQS redelivery window`. Once the session ends the marker is unreachable anyway — a different `sessionId` produces a different key — so a stale marker can no longer block anything.

> 💡 **Why counters are stored long/vertical.** One row per `(user_id, tracking_key, event_type)` means a new event type is a new `WidgetInteractionEventHandler` `@Service` class with **no schema change and no SQL change**. `CLICKED` was added exactly this way.

---

### 10.6 Flow: external-event consumer — invalidate stale attributes

#### What's happening (plain English)

Suppose a user's transfer completes while they have the app open. The transfer service publishes an event. Canvas is subscribed. Canvas looks up its registry — "when `transfer_state.updated` happens, the cached `active_transfer` value is now wrong, and the user id is at `payload/user_id`" — pulls the user id out of the message, deletes that user's cached `active_transfer` from Redis, and writes a timestamp into Firestore. The user's app is listening on that Firestore document, notices the change, and re-asks Canvas for the home screen. This time the transfer card fetches fresh data and shows "delivered".

The whole round trip is typically well under a second.

#### How it works in code

`server/sqs/handler/ExternalEventsConsumer.receive` (lines 60–71) deserialises to `tech.vance.commons.eventbus.dto.Event`, ensures an `x-txn-id` in the MDC (minting one only if nothing upstream set one), and calls `handler.handleEvent(event)`.

`ExternalEventsHandler.handleEvent` (lines 60–69):
```java
EventResult result = reporter.report(
        () -> EventMessage.of(event, objectMapper), this::invalidateStaleAttributes);
if (!result.outcome().isAcked()) {
    throw new IllegalStateException("Unusable configuration for event " + result.eventName()
            + " (eventId=" + event.getId() + "); see the ERROR above. Fix the row and redrive.");
}
```

`invalidateStaleAttributes` (lines 78–96) is the entire pipeline — three steps, no metrics, no logging:
```java
String eventName = message.eventName();
if (eventName == null) return EventResult.unreadable("…");
EventMapping mapping = mappings.resolve(eventName).orElse(null);
if (mapping == null) return EventResult.noConfig(eventName);
UserIdResolution userId = mapping.userIdFrom(message);
if (!userId.resolved()) return EventResult.unresolvedUserId(eventName, mapping, userId);
attributesUpdateHandler.handleAttributeUpdates(mapping.attributeNames(), userId.userId());
return EventResult.processed(eventName, mapping, userId.userId());
```

`AttributesUpdateHandler.handleAttributeUpdates` (lines 40–55) evicts and fans out:
```java
log.info("Handling attribute updates for userId: {}, attributes: {}", userId, attributeNames);
cacheLayer.evictCache(attributeNames, userId);
listeners.forEach(listener -> {
    try { listener.onAttributesUpdated(userId, attributeNames); }
    catch (Exception e) { log.error("Notifier {} failed for userId: {}, attributes: {}", …); }
});
```

Two listeners: `ScreenUpdateNotifier` (always writes `HOME_SCREEN_V3_UPDATED`) and `NavbarUpdateNotifier` (writes `NAVBAR_UPDATED` **only** if the care-set contains `ACTIVE_COHORTS`).

```mermaid
sequenceDiagram
    autonumber
    participant SVC as transfer-service
    participant EB as Event bus
    participant Q as SQS eventbus-canvas-ext-events-queue-prod-01
    participant EC as ExternalEventsConsumer
    participant EOR as EventOutcomeReporter
    participant EH as ExternalEventsHandler
    participant EMR as EventMappingResolver
    participant L1 as L1 Canvas_eventRegistry
    participant AUH as AttributesUpdateHandler
    participant ACL as AttributeCacheLayer
    participant RD as Redis
    participant SUN as ScreenUpdateNotifier
    participant FS as Firestore
    participant APP as Mobile app
    participant DLQ as ...-dlq

    SVC->>EB: transfer_state.updated {payload:{user_id, transfer_id, state}}
    EB->>Q: enqueue
    Q->>EC: receive (prefetch 1)
    EC->>EC: deserialize Event; ensure MDC x-txn-id
    alt body will not deserialize
        EC--xQ: throw -> redeliver -> DLQ (maxReceiveCount=2)
    end
    EC->>EH: handleEvent(event)
    EH->>EOR: report(EventMessage.of, invalidateStaleAttributes)
    EOR->>EH: run pipeline
    EH->>EMR: resolve("transfer_state.updated")
    EMR->>L1: event_registry JOIN event_attribute
    L1-->>EMR: {user_id_locator: payload/user_id, attributes:[active_transfer]}
    alt no mapping
        EH-->>EOR: EventResult.noConfig -> outcome=no_config -> ACK (delete)
    end
    EH->>EH: mapping.userIdFrom(message) via slash path
    alt locator does not resolve
        EH-->>EOR: unresolvedUserId -> outcome=bad_config -> THROW
        EH--xQ: redeliver once -> DLQ
    end
    EH->>AUH: handleAttributeUpdates({active_transfer}, userId)
    AUH->>ACL: evictCache(attributeNames, userId)
    ACL->>RD: DEL canvas:attr:{userId}:active_transfer
    Note over ACL: non-USER scope -> skipped +<br/>canvas.attribute.cache.evict.skipped{attribute,scope}
    AUH->>SUN: onAttributesUpdated(userId, attrs)
    SUN->>FS: Commit HOME_SCREEN_V3_UPDATED/{userId} {timestamp}
    FS-->>APP: listener fires
    APP->>APP: re-issue POST /api/v1/screens/query
    EH-->>EOR: EventResult.processed -> outcome=processed -> ACK (delete)
    EOR->>EOR: canvas.sqs.event.outcome{event,outcome}<br/>canvas.event.mapping.resolution{event,outcome}
```

#### Alternate paths

| Path | Outcome | Ack | Metric |
|---|---|---|---|
| Happy | `processed` | delete | `outcome=processed` |
| No `event_name` readable | `bad_message` | delete | `outcome=bad_message`, `event=unknown` |
| Nothing maps this event | `no_config` | delete | `outcome=no_config` — **the subscribed-but-unconfigured drift detector** |
| `user_id_locator` does not resolve | `bad_config` | **throw** → DLQ | `outcome=bad_config` |
| Downstream failure | `transient` | **throw** → DLQ | `outcome=transient` |
| Body will not deserialise | — | **throw** from the consumer → DLQ | — |
| A non-USER-scoped attribute in the care-set | skipped, not thrown | — | `canvas.attribute.cache.evict.skipped{attribute,scope}` |
| A Firestore notifier throws | isolated, other notifiers still run | — | ERROR `Notifier {class} failed for userId: …` |
| DB care-set disagrees with the jar | processed using the DB row | — | `canvas.event_registry.mapping_drift{event}` |

#### Idempotency

Fully idempotent. Deleting an absent Redis key is a no-op; a duplicate Firestore write just advances the timestamp. Redrive is always safe.

#### Volume and health

15,273,502 messages received over 30 days ≈ 5.9/s. Both DLQs at **zero** for 30 days. Worst backlog 60.85 messages, worst oldest-message age 1.333 s.

> ⚠️ **Not instrumented in prod — `canvas.sqs.event.outcome` and the other four event-registry metrics do not reach production Datadog.** They exist in code and on stage. In prod, the only observable signals for this flow are the DLQ depth, the queue backlog, and the `canvas.sqs.event.handle` **APM span** (which does exist, because APM is agent-side). **Suggested addition:** a Datadog monitor on `aws.sqs.approximate_number_of_messages_visible{queuename:eventbus-canvas-ext-events-queue-prod-01-dlq} > 0`, which would catch every `bad_config` today with no new instrumentation.

#### Why it's built this way

> 💡 **Why Canvas owns the receive loop.** The commons `EventConsumer` builds its routing map **in its constructor** from a fixed set of event names. Under it, the set of events Canvas could act on was frozen at boot: a new `event_registry` row needed a restart, and a mis-subscribed queue was invisible. Here there is **no allow-list at all** — every message is classified against the live registry, and one nothing maps is counted `no_config` rather than silently discarded.

> 💡 **Why bookkeeping is kept out of the pipeline.** `invalidateStaleAttributes` has no metrics and no logs; `EventOutcomeReporter` turns the returned `EventResult` into both. The Javadoc gives the reason: the DB-vs-jar strangler is temporary, and retiring it must not mean auditing interleaved instrumentation.


---

### 10.7 Flow: admin preview — `POST /admin/api/v1/widgets/preview` and `/screens/preview`

#### What's happening (plain English)

Someone is authoring a new card. They want to see what it will look like before it goes live for real users. Preview lets them submit a widget's configuration — either an id that is already stored, or a whole config body typed in the browser — plus some sample data, and get back exactly the JSON a real user would receive.

The important design property is that preview is **not a second implementation**. It runs the same resolver, the same rules engine, the same rendering code that production runs. The only things it swaps out are where the config comes from and where the data comes from. That is deliberate: a preview that ran different code would tell you nothing useful.

Screen preview is the same idea one level up: render a whole layout for a hypothetical user, with real attribute fetching, but without publishing the analytics event.

#### How it works in code

**Widget preview.** `controller/AdminWidgetPreviewController.java` → `WidgetPreviewService.preview(request)`. The controller Javadoc states the contract: *"Config-only and fail-loud (a missing config row → 404, no code fallback); stateless and independent of the per-user config-engine feature flag (resolves in `SIMULATED_OVER_DB` mode)."*

`POST /preview-batch` renders many slots in one call, each in isolation, each at a named variant — the whole-skeleton review case. It "never fails as a whole: a bad slot is a status on its own result."

Both funnel into the *same* `WidgetResolver.resolveWidgets(ctx, wrtIds, opts)` as production, with three overrides on `WidgetResolutionOptions`:

| Override | Effect |
|---|---|
| `modeOverride = SIMULATED_OVER_DB` | Caller-supplied config bodies beat stored rows; an id covered by neither throws |
| `attributeProvider` | A mock / fetch-only / hybrid provider instead of the real `AttributesFetcher` |
| `simulatedWrts` / `simulatedWuits` | Preview-by-value: the config body itself, not an id |

The legality of those overrides is checked in exactly one place — `WidgetResolver.resolveMode` (lines 187–204):

```java
if (mode != WidgetResolutionMode.SIMULATED_OVER_DB
        && (opts.getSimulatedWrts() != null || opts.getSimulatedWuits() != null)) {
    throw new IllegalStateException(
            "Simulated widget configs require " + WidgetResolutionMode.SIMULATED_OVER_DB
                    + ", but the resolution mode is " + mode);
}
```

> 💡 **Why that guard exists:** live entry points all pass `WidgetResolutionOptions.defaults()`, which carries no simulated configs, so this can only fire on a code miswire. It fires **loudly** rather than serving a caller-supplied widget definition to real users. That is the only thing standing between the preview API and arbitrary widget injection into production responses.

Preview also needs richer output than production: `resolveWidgets` returns a `WidgetResolutionOutcome` (widgets + `wrtToWuitMap` + skips) rather than a bare map, so preview can tell a Phase-2 hydration failure apart from a rule-ladder hide. Live callers just take `.widgets()`.

Skip reasons preview surfaces (`WidgetSkip.Reason`): `CONFIG_NOT_FOUND`, `CRITICAL_ATTRIBUTE_MISSING`, `RENDER_FAILED`.

**Screen preview.** `controller/AdminScreenPreviewController.java` → `ScreenOrchestrator.generateScreen(ctx, request, /* enableAnalytics */ false)`. Everything else is identical to production, including the real attribute fetch and the per-user config-engine eligibility of whichever userId the caller supplies.

```mermaid
sequenceDiagram
    autonumber
    participant OP as Author (admin UI / curl)
    participant AC as AdminWidgetPreviewController
    participant WPS as WidgetPreviewService
    participant WR as WidgetResolver
    participant GR as WidgetGeneratorResolver
    participant DB as wrt_config / wuit_config
    participant AP as AttributeProvider (mock or hybrid)
    participant P1 as Phase 1
    participant P2 as Phase 2

    OP->>AC: POST /admin/api/v1/widgets/preview {wrtId or body, sample attributes}
    AC->>WPS: preview(request)
    WPS->>WR: resolveWidgets(ctx, {wrtId}, opts{SIMULATED_OVER_DB, attributeProvider, simulatedWrts/Wuits})
    WR->>WR: resolveMode -> override wins; guard simulated configs
    WR->>GR: resolveWrts(SIMULATED_OVER_DB, ids, opts)
    GR->>DB: active row lookup (only if no simulated body)
    alt neither simulated body nor active row
        GR-->>WR: unresolved -> WidgetSkip(CONFIG_NOT_FOUND)
        WR-->>AC: outcome with skip -> 404
    end
    WR->>P1: resolve(ctx, ids, resCtx, attributeProvider)
    P1->>AP: fetchAttributes(...)  (mock / hybrid, NOT the live fetcher)
    P1-->>WR: wrtToWuitMap
    WR->>P2: hydrate(ctx, result, resCtx, attributeProvider)
    P2-->>WR: widgets + skips
    WR-->>WPS: WidgetResolutionOutcome{widgets, wrtToWuitMap, skips}
    WPS-->>OP: 200 with the exact production JSON, or a named skip reason
```

#### Alternate paths

| Path | Behaviour |
|---|---|
| No config found for the id | 404 — fail-loud, **no code fallback** |
| A batch item is bad | That item carries a status; the batch still returns 200 |
| A `@Valid` body fails | 400 `VALIDATION_FAILED` (this is the most common admin error in prod: 23 hits on asset-registry create, 19 on layout-resolution create in 7 days) |
| Preview render throws | `CanvasServiceException` — 6 hits in 7 days on `AdminWidgetPreviewController.preview` |

> ⚠️ **Gotcha:** preview does **not** apply the app-version gate, the cooldown filter, or layout resolution. It renders the widget you asked for. A widget that previews perfectly can still be invisible in production for any of those three reasons.

> ⚠️ **Gotcha:** screen preview *does* warm the real Redis attribute cache under the real user's key. That is harmless — the value written is the value a real request would have written — but it means a preview reflects what is cached, not necessarily what the source would return right now. The `ScreenOrchestrator` Javadoc (lines 82–86) says so explicitly.

#### Why it's built this way

> 💡 **Why preview shares the production code path rather than reimplementing it.** A preview that ran a second implementation would drift, and the moment it drifted it would be worse than useless — it would give authors confidence in output production does not produce. Making preview a set of *options* on the one funnel (`WidgetResolutionOptions`) means every future change to resolution automatically applies to preview. The cost is a slightly wider `WidgetResolver` signature and one guard against caller-supplied configs leaking into live traffic.

> 💡 **Why preview is fail-loud where production is fail-soft.** Production drops a widget it cannot build, because a missing card is better than a broken screen. Preview 404s, because an author who asked to see `wrt.foo` and got a silent empty response would conclude the widget is fine. Same funnel, opposite posture, chosen deliberately per caller.

> 💡 **Why preview returns skip reasons and production does not.** `WidgetResolutionOutcome` carries `skips` precisely so preview can distinguish `CONFIG_NOT_FOUND` from `CRITICAL_ATTRIBUTE_MISSING` from `RENDER_FAILED`. The live path calls `.widgets()` and throws the reasons away, because no client can act on them and serialising them would leak internals to the app.

---

### 10.8 Flow: admin config write + activate

#### What's happening (plain English)

Changing a screen is a two-step operation, on purpose. First you *create* a new version of the thing — a layout structure, a widget rule, a widget template. That new version is created **inactive**: it exists in the database, you can inspect it, but no user sees it. Then you *activate* it, which flips it live and retires whatever was live before. That gives you a review step, and it gives you a rollback — the old version is still sitting there and can be re-activated.

When something is activated, every pod has to throw away its cached copy of the old configuration. Canvas does this the blunt way: it drops the *entire* config cache and tells all other pods to do the same.

#### How it works in code

`service/ComponentSkeletonService.java` is the reference implementation of the pattern:

| Method | Line | Metric | Cache action |
|---|---|---|---|
| `createComponent(ctx, request)` | 42 | `canvas.skeleton.create` | `layoutSkeletonCacheService.evictCache()` at line 60 |
| `activateComponent(ctx, request)` | 71 | `canvas.skeleton.activate` | `evictCache()` at line 93 |
| `archiveComponent(ctx, componentId)` | 104 | `canvas.skeleton.archive` | `evictCache()` at line 117 |

`evictCache()` calls `invalidateAll()` on the Caffeine cache plus a cross-pod `publishAll` over Redis pub/sub (`L1CacheEvictionPublisher` → channel → `L1CacheEvictionSubscriber.onMessage` → `invalidateAll()` on the named cache).

The corresponding SQL, visible in prod spans:
```sql
INSERT INTO component_skeletons (component_id, component_type, is_active, created_by, skeleton) VALUES (?)
UPDATE component_skeletons SET is_active = ? WHERE component_id = ? AND is_active = ? AND id != ?
```
The `UPDATE … AND id != ?` is the retire-the-others step: activate the new row, deactivate every other row for that `component_id`.

`wrt_config` and `wuit_config` follow the identical shape:
```sql
UPDATE wrt_config  SET is_active = ? WHERE wrt_id = ? AND is_active = ? AND id != ?
UPDATE wrt_config  SET is_active = ? updated_by = ? WHERE id = ?
UPDATE wuit_config SET is_active = ? WHERE widget_ui_template_id = ? AND is_active = ? AND id != ?
UPDATE wuit_config SET is_active = ? updated_by = ? WHERE id = ?
```

```mermaid
sequenceDiagram
    autonumber
    participant OP as Operator / canvas-admin
    participant AC as AdminComponentController
    participant CSS as ComponentSkeletonService
    participant MY as MySQL component_skeletons
    participant LSC as LayoutSkeletonCacheService
    participant CAF as Caffeine Canvas_resolvedLayouts
    participant PUB as L1CacheEvictionPublisher
    participant RD as Redis pub/sub
    participant POD as other pods (currently none in prod)

    OP->>AC: POST /admin/api/v1/components {componentId, type, skeleton}
    AC->>CSS: createComponent(ctx, request)
    CSS->>MY: INSERT INTO component_skeletons (... is_active=false ...)
    CSS->>LSC: evictCache()
    LSC->>CAF: invalidateAll()
    LSC->>PUB: publishAll()
    PUB->>RD: PUBLISH l1-eviction {cache:"Canvas_resolvedLayouts"}
    RD-->>POD: L1CacheEvictionSubscriber.onMessage -> invalidateAll()
    CSS-->>OP: 200 (inactive version created)

    OP->>AC: POST /admin/api/v1/components/activate {componentId, componentType, id}
    AC->>CSS: activateComponent(ctx, request)
    CSS->>MY: UPDATE ... SET is_active=true WHERE id=?
    CSS->>MY: UPDATE ... SET is_active=false WHERE component_id=? AND is_active=true AND id!=?
    CSS->>LSC: evictCache()
    LSC->>CAF: invalidateAll()
    LSC->>PUB: publishAll()
    CSS-->>OP: 200 (live)
```

#### Transaction boundaries

The activate step is **two separate UPDATE statements** with no explicit transaction visible in the service. Between them there is a window in which two rows for the same `component_id` are active. `LayoutSkeletonResolver` reads with `WHERE component_id IN (…) AND is_active = ?` and takes what it gets, and the single-row reads use `ORDER BY id DESC LIMIT ?` — so the *newest* active wins. ❓ **Unverified:** whether JDBI wraps these in a transaction via an annotation on the DAO. The blast radius of the window is a few milliseconds on a rarely-used path.

#### Alternate paths

| Path | Behaviour |
|---|---|
| Body fails `@Valid` | 400 `VALIDATION_FAILED` |
| Component id not found on activate | `CanvasServiceException` → the `NOT_FOUND` shape |
| Activating a component whose children are not yet active | Succeeds. **Nothing checks child activation state at activate time** — but see the gotcha below |
| Redis publish fails | ❓ Unverified. The local `invalidateAll()` has already happened; other pods keep stale config for up to 5 minutes (refresh) / 30 minutes (expire). Moot at one pod. |

> ⚠️ **Gotcha (write ordering):** child components must be created **and activated** before the parent that references them, because `LayoutSkeletonResolver.addToComponents` throws `NOT_FOUND` if a BFS level comes back short. Activating a parent that points at an inactive child does not fail the write — it fails the *screen*, at render time, with a 500.

> ⚠️ **Gotcha (envelope loss on WRT POST):** a `POST /admin/api/v1/wrt-configs` that omits `app_version_gate` or `cooldown` creates a new active version **without them**. There is no merge-with-previous. Always re-send the full envelope.

> ⚠️ **Gotcha (`config` GET drops nulls):** `rule_config` is serialised `NON_NULL` on read, `template_config` is not. A round-trip of `GET` → edit → `POST` on a WRT silently drops any field whose stored value was null.

> 🔥 **Incident risk:** `DELETE /admin/api/v1/components/{componentId}` archives all versions and returns 200 even when a live layout still references the component. The next screen request for that layout throws `NOT_FOUND: Components not found: […]` → **HTTP 500 for the entire screen**, not a degraded region. `GET /{componentId}/usages` is supposed to help here and returns `[]` for any WRT id and fails open, so it cannot be trusted as a pre-flight.

#### Why it's built this way

> 💡 **Why append-only versioning with an explicit activate.** It gives you three things for free: a review step, an audit trail (`created_by`, `created_at` per version), and a rollback that is a single `POST /activate` on a prior id, re-validated against the current world. The mutable registries (`asset_registry`, `app_version_boundary`) deliberately opt out because they are small key-value maps where a version history would be noise — the trade-off is that they have **no undo**.

> 💡 **Why whole-cache invalidation rather than a targeted evict.** See [ADR-6](#54-adr-style-summary-of-the-major-design-decisions). A skeleton is reachable from many layouts; a targeted evict needs a reverse index. Writes are rare (32 Redis `PUBLISH` calls in 7 days of production) and re-warming is ~3 batched queries per layout, coalesced per key by Caffeine.

---

### 10.9 Flow: `GET /api/v1/screens/promo` — serve a promo interstitial

#### What's happening (plain English)

Some products get a full-screen pitch rather than a card on the home screen — the NRI bank account and the gold savings product. The app asks Canvas "should I show the gold interstitial to this user?", and Canvas either returns the full screen content, or returns a "go here instead" instruction pointing at the product's normal home screen.

It never returns both. The decision is: does this user win an eligible promo cohort, and is there content configured for that cohort in their country? If either answer is no, they get the redirect.

#### How it works in code

`promo/PromoScreenController.java:34–40` binds `?type=` to the `PromoType` enum by its wire value (`nri_banking` / `gold`) and resolves the per-type target from injected config:

```yaml
canvas:
  promo:
    targets:
      NRI_BANKING: { category: nri_interstitial, fallback-screen: ACCOUNTS }
      GOLD:        { category: gold_interstitial, fallback-screen: GOLD }
```

`PromoScreenOrchestrator.getPromoScreen` (`@Timed("canvas.promo_screen.resolve")`):

```java
BaseAction navigationAction = target.navigationAction();
String userId = ctx.getUserId();
if (!StringUtils.hasText(userId)) {                       // guard before building the resolve URL
    return PromoScreenResponse.ofNavigation(navigationAction);
}
String winner;
try { winner = cohortResolver.resolveWinner(userId, target); }
catch (OkHttpClientException e) {
    log.warn("Cohort resolve failed for userId={}, category={} — serving navigation action", …);
    return PromoScreenResponse.ofNavigation(navigationAction);
}
if (winner == null) { return PromoScreenResponse.ofNavigation(navigationAction); }
PromoScreenDetails details = assembler.assemble(target, winner, ctx.getCountryCode(), navigationAction);
return details == null ? PromoScreenResponse.ofNavigation(navigationAction)
                       : PromoScreenResponse.ofScreen(details);
```

`PromoCohortResolver` calls `GET /cohort-service/api/v1/users/{id}/composite-cohorts/resolve` (587 calls/7d, p50 5.67 ms). `PromoScreenAssembler` then reads:

```sql
SELECT … FROM promo_screen
WHERE product = ? AND cohort_name = ? AND country IN (?) AND is_active = ?
ORDER BY country DESC, id DESC LIMIT ?

SELECT … FROM promo_screen_feature
WHERE promo_screen_id = ? AND is_active = ?
ORDER BY display_order ASC, id ASC
```

67 executions each per 7 days.

> 💡 **Why `ORDER BY country DESC`:** the `country IN (?)` list contains both the user's actual country and the `'*'` wildcard. Descending string order puts a real country code (e.g. `'GB'`) ahead of `'*'`, so an exact-country row beats the wildcard. This is a neat trick and also completely non-obvious — it is the reason a wildcard row does not shadow a targeted one.

```mermaid
flowchart TD
    A["GET /api/v1/screens/promo?type=gold"] --> B{"type binds to PromoType?"}
    B -->|no| B1["400 GENERAL_INVALID_EXCEPTION"]
    B -->|yes| C{"userId present?"}
    C -->|no| Z["screen_navigation_action<br/>(product home fallback)"]
    C -->|yes| D["cohort-service<br/>GET /composite-cohorts/resolve"]
    D -->|OkHttpClientException| Z
    D --> E{"winner cohort?"}
    E -->|null| Z
    E -->|yes| F["SELECT promo_screen<br/>WHERE product, cohort_name, country IN (cc,'*')<br/>ORDER BY country DESC, id DESC LIMIT 1"]
    F --> G{"row found and usable?"}
    G -->|no| Z
    G -->|yes| H["SELECT promo_screen_feature<br/>ORDER BY display_order ASC"]
    H --> I["screen_details<br/>(navigationAction doubles as the CTA default)"]
```

**What to look at:** every failure edge points at the same place. There is no error response on this endpoint short of a malformed `type` — a missing user, a dead cohort service, no winning cohort, no content row, and unusable content all produce the same graceful redirect. That is why it has zero errors in 7 days of prod spans.

#### Why it's built this way

> 💡 **Why the fallback is a navigation action rather than a 404.** The app has already navigated the user toward the interstitial by the time it asks. A 404 would leave it with nowhere to go; a navigation action tells it exactly where to send them instead. The same action also becomes the CTA's default inside the assembled screen, so there is one destination definition rather than two.

> 💡 **Why targets are injected config and not an enum switch.** From the class Javadoc: *"PR review #7: injected config, not a static enum lookup."* Adding a third promo product is a YAML block, not a code change to a switch statement.

---

### 10.10 Flow: `POST /api/v1/widgets/query` — refresh a subset of widgets

#### What's happening (plain English)

Sometimes the app does not need a whole new screen — it needs one card re-rendered. Maybe the exchange rate ticks, or the user came back from a flow and one card is stale. Rather than re-fetch the entire home screen, the app names the cards it wants and Canvas re-runs just those.

This is also what the Firestore live-refresh signal leads to in some cases: a poke arrives, and the app decides whether to re-query the whole screen or just the affected widgets.

#### How it works in code

`controller/WidgetController.java:28–34`:
```java
@PostMapping("/query")
public ResponseEntity<Map<String, BaseWidget>> getWidgets(
        SecureUserDeviceRichContext context,
        @RequestBody WidgetRefreshRequest request) {
    Map<String, BaseWidget> widgets = widgetResolver.resolveWidgets(context, request.getWidgetIds());
    return ResponseEntity.ok(widgets);
}
```

`WidgetResolver.resolveWidgets(ctx, wrtIds)` (lines 61–69) — the 2-arg overload, which is the `@Timed("canvas.widget.resolve")` boundary:
```java
diasporaCountryResolver.applyDiasporaCountry(ctx);
return resolveWidgets(ctx, wrtIds, WidgetResolutionOptions.defaults()).widgets();
```

From there it is byte-for-byte the same two-phase funnel as [§10.1](#101-flow-post-apiv1screensquery--generate-a-screen) step 4 — same mode resolution, same gate, same cooldown, same Phase 1 and Phase 2. What it skips: cohort resolution, layout resolution, skeleton BFS, tree assembly, render paths, and the analytics event.

```mermaid
sequenceDiagram
    autonumber
    participant APP as Mobile app
    participant WC as WidgetController
    participant WR as WidgetResolver
    participant DCR as DiasporaCountryResolver
    participant CD as WidgetCooldownManager
    participant P1 as Phase 1
    participant P2 as Phase 2

    APP->>WC: POST /api/v1/widgets/query {widget_ids:[wrt.a, wrt.b]}
    WC->>WR: resolveWidgets(ctx, ids)   [@Timed canvas.widget.resolve]
    WR->>DCR: applyDiasporaCountry(ctx)
    WR->>WR: resolveMode -> DB_OVER_CODE | CODE_ONLY
    WR->>P1: app-version gate -> cooldown -> batched attribute fetch -> evaluate rules
    P1->>CD: applyCooldown
    P1-->>WR: wrtToWuitMap
    WR->>P2: delta fetch -> generate()
    P2-->>WR: widgets
    WR-->>APP: 200 { "wrt.a": {...} }   // wrt.b absent = filtered or failed
```

#### Alternate paths

| Path | Behaviour |
|---|---|
| `widget_ids` null or empty | `WidgetResolutionOutcome.empty()` → `200 {}` |
| A WRT id does not exist | In `CODE_ONLY`: `WidgetRuleTemplateNotFoundException` path → recorded as a skip; the widget is absent from the map. In `DB_OVER_CODE`: `CONFIG_NOT_FOUND` skip, same result. |
| A WRT filters its widget | Absent from the map |
| Cooldown suppresses | Absent from the map |
| Version gate fails | Absent from the map |
| WUIT throws | Absent from the map, `canvas.widget.skipped{phase=hydration,…}` |

> ⚠️ **Gotcha: absence is ambiguous.** A caller cannot distinguish "the rule decided to hide this" from "the config is missing" from "rendering blew up" — the map simply has no entry. Only the admin preview path returns skip reasons. If you are debugging a missing widget from this endpoint, you must read the logs.

> 🔥 **Incident risk:** the request body is **unvalidated**. `WidgetRefreshRequest` has no `@Size` cap on `widgetIds`. A caller supplying 500 WRT ids would trigger a Phase-1 attribute union across every source, on the request thread. `@Size(max = …)` is cheap insurance and is present on the sibling impression endpoint but not here.

#### Volume and latency

18,675 sampled hits / 7 days (23% of sampled traffic — the second-busiest endpoint), p50 39.45 ms, p95 180.38 ms, p99 1027.75 ms. Its p50 is *higher* than the full screen endpoint's (27.52 ms) because a refresh is usually a cache-miss on exactly the attribute that changed, whereas a screen render benefits from a mixed hit/miss batch.

#### Why it's built this way

> 💡 **Why a separate endpoint instead of re-querying the screen.** A full screen render resolves cohorts, resolves a layout, walks a skeleton and assembles a tree — all of which are unchanged when one card's data goes stale. Skipping them turns a live refresh from a full recomposition into a targeted two-phase run over one or two WRT ids. At 23% of traffic, that saving is substantial.

> 💡 **Why the response is a map keyed by WRT id rather than a list.** The client already knows where each widget sits — it has the tree from the original screen query, and `widget.id` in that tree *is* the WRT id. A map lets the client patch in place without re-deriving positions, which is also why this endpoint does not compute render paths.

> 💡 **Why the per-WRT gate and cooldown still apply but the layout's gate does not.** The WRT envelope travels with the widget, so it is enforced wherever the widget is resolved. The layout gate belongs to the *layout*, and this endpoint never resolves one. That is consistent — a client can only ask to refresh a widget it was already given — but it does mean this path trusts the caller's id list rather than deriving it.

---

### 10.11 Flow: `POST /api/v1/attributes/query` — attribute pass-through

#### What's happening (plain English)

A thin debugging endpoint. You give it a list of data names and it gives you back the values for the user in the headers — no rules, no widgets, no rendering. It is a direct window onto the attribute-fetching subsystem.

#### How it works in code

`controller/AttributeSourceController.java` — the entire class:
```java
@PostMapping("/query")
Map<String, Object> getAttributes(SecureUserContext ctx, @RequestBody Set<String> attributeIds) {
    return attributesFetcher.fetchAttributes(ctx, attributeIds).toValueMap();
}
```

The request body is a bare JSON array of strings; the response is a name → value map with errored attributes omitted (`toValueMap()` excludes errors).

```bash
curl -sS -X POST "$BASE/api/v1/attributes/query" \
  -H 'content-type: application/json' \
  -H 'x-user-id: 9f3c…' -H 'x-country: GB' \
  -d '["latest_fx_rate","user_kycs"]'
```

```mermaid
sequenceDiagram
    autonumber
    participant C as Caller
    participant AC as AttributeSourceController
    participant AF as AttributesFetcher
    participant RD as Redis
    participant SRC as IAttributeSource beans

    C->>AC: POST /api/v1/attributes/query ["latest_fx_rate","user_kycs"]
    AC->>AF: fetchAttributes(SecureUserContext, ids)
    AF->>RD: MGET cacheable keys
    AF->>SRC: parallel IA queries for misses
    SRC-->>AF: values or errors
    AF-->>AC: FetchedAttributes
    AC-->>C: 200 toValueMap() — errored attributes OMITTED, not reported
```

Note it binds `SecureUserContext`, not `SecureUserDeviceRichContext` — so **`x-app-platform` is not required** here, unlike every other public endpoint.

#### Alternate paths

| Path | Behaviour |
|---|---|
| Unknown attribute name | Unplaceable → marked errored → **omitted from the response**, no error |
| Source down | Same — attribute omitted |
| Empty body array | `FetchedAttributes.empty()` → `{}` |

It did not appear in 7 days of sampled production spans, so it is effectively unused in prod.

> 🔥 **Incident risk: this endpoint is an unauthenticated per-user data read.** Combined with `permitAll` ([§16](#16-security-privacy--compliance)), anyone who can reach the pod can supply an arbitrary `x-user-id` and read that user's KYC status, transfer state, rewards balance and financial details — bypassing every widget rule. It has **no validation, no size cap, and no allow-list of attribute names**. It exists for debugging. It should either be moved under `/admin` with the rest of the operator surface or removed. See [§19](#19-known-issues-tech-debt--gotchas).

#### Why it's built this way

> 💡 **Why it exists.** The two-phase funnel makes "did this attribute arrive?" hard to answer from the outside: a missing card could be a rule decision, a gate, a cooldown or a failed fetch. This endpoint collapses the question to one call, which is genuinely the fastest way to answer step 5 of [§15.5](#155-investigating-a-specific-stuck-record-end-to-end).

> 💡 **Why it binds `SecureUserContext` rather than `SecureUserDeviceRichContext`.** Attribute fetching only needs `userId`, `countryCode` and `diasporaCountryCode` — platform and app version play no part. Requiring `x-app-platform` would have been friction with no purpose. The side effect is that this is the one public endpoint you can call with two headers.

> ⚠️ **None of that justifies its current placement.** The debugging value is real; the exposure is real too, and the same capability under `/admin` would be equally useful and consistent with every other operator tool in the service.

---

## 11. State machines & lifecycles

Canvas is a read-mostly composition service, so it has fewer state machines than a transactional service would. There are four that matter.

### 11.1 Config version lifecycle (`component_skeletons`, `wrt_config`, `wuit_config`, `attribute_registry`)

#### What's happening (plain English)

Every versioned configuration object follows the same life: it is created but switched off, it gets switched on (which switches off whatever was on before), and eventually it is either superseded by a newer version or archived entirely. Rolling back is just switching an older version back on.

#### The machine

```mermaid
stateDiagram-v2
    [*] --> DRAFT: POST /admin/api/v1/{resource}<br/>INSERT is_active = FALSE
    DRAFT --> ACTIVE: POST /activate<br/>UPDATE SET is_active=TRUE WHERE id=?
    ACTIVE --> SUPERSEDED: another version activated<br/>UPDATE SET is_active=FALSE WHERE {key}=? AND is_active=TRUE AND id!=?
    SUPERSEDED --> ACTIVE: POST /activate on the older id (rollback)
    ACTIVE --> ARCHIVED: DELETE /{id}<br/>deactivate ALL versions
    DRAFT --> ARCHIVED: DELETE /{id}
    SUPERSEDED --> ARCHIVED: DELETE /{id}
    ARCHIVED --> ACTIVE: POST /activate on any version
    ACTIVE --> [*]
    ARCHIVED --> [*]

    note right of DRAFT
        Invisible to users.
        Visible via GET /{id}/history.
    end note
    note right of ARCHIVED
        No active version exists.
        A parent still referencing this
        id now 500s at render time.
    end note
```

| State | `is_active` | Who sets it | Visible to users? |
|---|---|---|---|
| `DRAFT` | `FALSE` | `POST` create | no |
| `ACTIVE` | `TRUE` | `POST /activate` | **yes** |
| `SUPERSEDED` | `FALSE` | side effect of activating a sibling | no |
| `ARCHIVED` | `FALSE` on every version | `DELETE` | no — and the parent breaks |

**Terminal states:** none are truly terminal — `ARCHIVED` is reversible by activating any version.

**Stuck state:** `ARCHIVED` while a live parent still references the id. Detection: a 500 on `/screens/query` with `Components not found: […]`. Unsticking: re-activate any version (`POST /admin/api/v1/components/activate`), or remove the reference from the parent's skeleton.

**Distribution:** ❓ **Not instrumented.** There is no metric for how many rows are in each state. `SELECT component_type, is_active, COUNT(*) FROM component_skeletons GROUP BY 1,2` is the query; nothing runs it on a schedule.

### 11.2 Widget resolution lifecycle (per WRT, per request)

#### What's happening (plain English)

Every card slot on a screen goes through a funnel on every single request. It can drop out at six different points, and only one of those six is an actual error — the rest are the system working as designed. This distinction is the single most important thing to understand when someone asks "why isn't my widget showing".

#### The machine

```mermaid
stateDiagram-v2
    [*] --> IN_SKELETON: WRT id collected by the BFS
    IN_SKELETON --> CONFIG_NOT_FOUND: no impl (DB_OVER_CODE with no active row)
    IN_SKELETON --> VERSION_FILTERED: AppVersionGateManager.isEligible == false
    IN_SKELETON --> COOLDOWN_SUPPRESSED: eventCount >= maxViews AND session changed
    IN_SKELETON --> ELIGIBLE: passed gate + cooldown
    ELIGIBLE --> WRT_SKIPPED_CRITICAL: a critical Phase-1 attribute errored
    ELIGIBLE --> WRT_THREW: rule threw
    ELIGIBLE --> RULE_HID: resolveWidgetUiTemplateId returned null
    ELIGIBLE --> WUIT_CHOSEN: returned a WUIT id
    WUIT_CHOSEN --> WUIT_NOT_FOUND: WUIT id has no impl
    WUIT_CHOSEN --> WUIT_SKIPPED_CRITICAL: a critical Phase-2 attribute errored
    WUIT_CHOSEN --> WUIT_THREW: generate() threw
    WUIT_CHOSEN --> RENDERED: widget built, id=wrtId, tracking_key set
    RENDERED --> [*]: placed in the tree with a render path

    RULE_HID --> [*]: normal, not an error
    VERSION_FILTERED --> [*]: normal, not an error
    COOLDOWN_SUPPRESSED --> [*]: normal, not an error
    CONFIG_NOT_FOUND --> [*]: authoring error
    WRT_SKIPPED_CRITICAL --> [*]: data failure
    WUIT_SKIPPED_CRITICAL --> [*]: data failure
    WRT_THREW --> [*]: bug
    WUIT_THREW --> [*]: bug
    WUIT_NOT_FOUND --> [*]: authoring error
```

| Exit | Trigger | Code | Metric | Decision or failure? |
|---|---|---|---|---|
| `CONFIG_NOT_FOUND` | No impl for the id | `WidgetResolver:103–104` | — (a `WidgetSkip` only) | authoring error |
| `VERSION_FILTERED` | Gate check | `WidgetRuleTemplateResolver:89` | — | **decision** |
| `COOLDOWN_SUPPRESSED` | Cap + cross-session | `WidgetCooldownManager:89` | `canvas.cooldown.suppressed{tracking_key}` | **decision** |
| `WRT_SKIPPED_CRITICAL` | `fetchedAttrs.hasCriticalFailures` | `WidgetRuleTemplateResolver:204` | `canvas.widget.skipped{phase=wrt,reason=critical_attribute_failure}` | data failure |
| `RULE_HID` | rule returned `null` | line 226 | — | **decision** |
| `WRT_THREW` | exception | line 229–234 | `canvas.widget.skipped{phase=rule,reason=…,wrt=…}` | bug |
| `WUIT_NOT_FOUND` | unresolved WUIT | `WidgetResolver:128–139` | — | authoring error |
| `WUIT_SKIPPED_CRITICAL` | Phase-2 critical fail | `WidgetUiTemplateHydrator` | `canvas.widget.skipped{phase=wuit,reason=critical_attribute_failure}` | data failure |
| `WUIT_THREW` | exception in `generate()` | hydrator catch | `canvas.widget.skipped{phase=hydration,reason=…,wuit=…}` | bug |
| `RENDERED` | success | — | — | — |

**Distribution:** ❓ **Not instrumented in production.** All the `canvas.widget.skipped` and `canvas.cooldown.suppressed` counters exist in code and appear on stage. In prod, the only per-request signal is the INFO log line `Widget resolution complete: N WRTs → M resolved to a WUIT → K widgets` — and Canvas logs do not reach Datadog either ([§13.6](#136-logging-and-log-search)). **Suggested addition:** the highest-value single metric this service could gain is a gauge or distribution of `K / N` per request, alertable when it drops.

### 11.3 Widget engagement counter lifecycle

#### What's happening (plain English)

A counter row tracks "how many distinct sessions has this user seen this card in". It comes into existence the first time the card is reported, ticks up once per new session, and once it hits the cap the card stops being shown — but only from the *next* session onward, so a card never vanishes mid-scroll.

#### The machine

```mermaid
stateDiagram-v2
    [*] --> NO_ROW: user has never seen this widget
    NO_ROW --> COUNTING: first VIEW survives SETNX -> INSERT event_count=1
    COUNTING --> COUNTING: new session VIEW -> event_count += 1, last_session_id updated
    COUNTING --> COUNTING: same-session VIEW -> SETNX rejects, no write
    COUNTING --> CAPPED: event_count >= cooldown.max_views
    CAPPED --> CAPPED: same session -> still shown (mid-session stability)
    CAPPED --> SUPPRESSED: new session (currentSessionId != last_session_id)
    SUPPRESSED --> SUPPRESSED: widget dropped in Phase 1, no further VIEWs, count frozen
    NO_ROW --> [*]
    SUPPRESSED --> [*]

    note right of CAPPED
        isCapBreached == true
        isCrossSession == false
        -> shouldSuppress == false
    end note
    note right of SUPPRESSED
        Terminal in practice: no impressions
        can be reported for a widget that is
        never rendered, so the counter can
        never advance again.
    end note
```

The two predicates, from `WidgetCooldownManager.java:124–133`:
```java
private boolean isCapBreached(WidgetEngagementCounterRecord row, WidgetCooldownConfig config) {
    return row != null && row.getEventCount() != null && row.getEventCount() >= config.maxViews();
}
private boolean isCrossSession(WidgetEngagementCounterRecord row, String currentSessionId) {
    return currentSessionId != null && !currentSessionId.equals(row.getLastSessionId());
}
```

> 💡 **Why `currentSessionId != null` is part of the cross-session test:** a request with no `x-session-id` header cannot prove it is a new session, so it **fails open** and the widget is shown. That is the deliberate D4 rule — an app build that does not send a session id keeps working, it just never gets cooldowns.

> 🔥 **`SUPPRESSED` is effectively terminal and there is no expiry.** Once a user crosses the cap, the widget is suppressed forever: it is never rendered, so no impression is ever reported, so the counter never changes, so nothing ever un-suppresses it. To reset a widget for everyone you must delete rows: `DELETE FROM widget_engagement_counters WHERE tracking_key = ? AND event_type = 'VIEW'`. There is no admin endpoint for this.

**Distribution:** ❓ **Not instrumented.** Query it directly: `SELECT event_count, COUNT(*) FROM widget_engagement_counters WHERE event_type='VIEW' GROUP BY 1 ORDER BY 1`.

### 11.4 External event lifecycle (SQS message)

```mermaid
stateDiagram-v2
    [*] --> RECEIVED: SqsPoller receive, prefetch 1
    RECEIVED --> UNREADABLE: body will not deserialize
    RECEIVED --> CLASSIFIED: Event parsed
    CLASSIFIED --> BAD_MESSAGE: no readable event_name
    CLASSIFIED --> NO_CONFIG: no registry row and no jar entry
    CLASSIFIED --> MAPPED: mapping resolved
    MAPPED --> BAD_CONFIG: user_id_locator does not resolve
    MAPPED --> TRANSIENT: downstream failure
    MAPPED --> PROCESSED: attributes evicted + notifiers fired
    PROCESSED --> DELETED: poller deletes
    NO_CONFIG --> DELETED
    BAD_MESSAGE --> DELETED
    BAD_CONFIG --> REDELIVERED: throw, visibility timeout ~60s
    TRANSIENT --> REDELIVERED
    UNREADABLE --> REDELIVERED
    REDELIVERED --> DLQ: receiveCount > maxReceiveCount (2)
    REDELIVERED --> CLASSIFIED: second attempt
    DELETED --> [*]
    DLQ --> [*]
```

**Real distribution:** over 30 days, **zero** messages reached either DLQ. 15,273,502 messages were received on the ext-events queue, so every one of them landed in `PROCESSED`, `NO_CONFIG` or `BAD_MESSAGE`. ❓ **Unverified:** the split between those three — `canvas.sqs.event.outcome` is the metric that answers it and it does not exist in prod Datadog.


---

## 12. Cross-cutting concerns

### 12.1 Authentication and tenancy

Covered in depth in [§16](#16-security-privacy--compliance). Summary: **Canvas performs no authentication.** `SecurityConfig` permits every path. Identity arrives as headers stamped by Kong. There is no tenancy dimension — "tenant" in this codebase means (country, diaspora country), and it is a *targeting* dimension in `layout_resolution`, not an isolation boundary. There is one `documentation/cross_tenant/DB_VENDOR_FORK_MYSQL_POSTGRES.md` doc, which is about supporting a Postgres deployment, not about tenant isolation.

### 12.2 Validation

Three layers:

| Layer | Mechanism | Example |
|---|---|---|
| Header | `@HeaderField(required = true)` + `ContextArgumentResolver` | missing `x-user-id` → `MissingHeaderException` → 400 |
| Body | Jakarta Bean Validation via `@Valid` | `@NotNull ScreenName screenName`, `@NotEmpty @Size(max=50) trackingKeys` |
| Domain | Hand-written validators at the admin write path | `AttributeRegistryValidator`, `EventRegistryValidator`, `CohortLeafValidator`, `CohortReferenceValidator`, `ComponentTreeValidator`, `HeaderSectionValidator`, `KnownEventTypeValidator` |

> ⚠️ **Gotcha:** `@Valid` is present on `ScreenContextRequest` and `WidgetInteractionEventRequest` but **absent on `WidgetRefreshRequest`** (`WidgetController.java:31` is a bare `@RequestBody`). That endpoint has no size cap.

Custom constraint: `@KnownEventType` (`widget_engagement/validation/`) validates `event_type` against `VIEW` / `CLICKED`.

### 12.3 Error handling and the error taxonomy

`CanvasExceptionHandler` (`@ControllerAdvice`) has six handlers. Every response is an `ErrorStructure`:

```json
{"message":"…","status":"BAD_REQUEST","path":"/api/v1/…","time_stamp":"2026-09-01T14:22:07.113","error_code":"…"}
```

| Handler | Catches | Status | Notes |
|---|---|---|---|
| `handleNotFoundException` | `NoHandlerFoundException`, `NoResourceFoundException` | 404 | WARN log |
| `handleMethodNotSupported` | `HttpRequestMethodNotSupportedException` | 405 | WARN log |
| `handleMissingHeaderException` | `MissingHeaderException` | 400 | Lists all missing headers; emits the cooldown-ingest 4xx counter if the path matches `/widgets/events` |
| `handleValidationException` | `MethodArgumentNotValidException` | 400 | Aggregates field errors as `field: message, field: message` |
| `handleTypeMismatch` | `MethodArgumentTypeMismatchException` | 400 | Exists so an unknown `?type=` enum does not leak a 500 |
| `handleCanvasServiceException` | `CanvasServiceException` | per-template | **Masks the message for non-4xx**: `"Oops, something went wrong!"` |
| `handleGenericException` | `Exception` | 500 | ERROR log with stack trace; body is `SERVER_ERROR` / `"Something went wrong!"` |

The full error-code vocabulary is `CanvasErrorTemplate` — 25 constants, listed in [Appendix D](#appendix-d--error-code-reference).

> 💡 **Why 5xx messages are masked (`CanvasExceptionHandler.java:169–172`):** a `CanvasServiceException` for a 5xx often carries internal detail (component ids, SQL fragments). 4xx messages are the caller's own fault and are safe to return; 5xx messages are not. The real message is always in the ERROR log.

> ⚠️ **Gotcha:** `CanvasErrorTemplate` has **mutable enum state**. `setMessage` and `updateTemplate` assign to the enum's `message` field:
> ```java
> public CanvasErrorTemplate updateTemplate(String... args) {
>     this.message = String.format(this.message, (Object[]) args);   // mutates the singleton
>     return this;
> }
> ```
> Calling `VALIDATION_FAILED.updateTemplate("x")` permanently rewrites the template for every subsequent caller in the JVM, and calling it twice formats an already-formatted string. Prefer `toException(customMessage)`.

### 12.4 Logging, correlation and tracing

> 🔄 **2026-12-21:** the dd-java-agent is removed from the Dockerfile, with all `DD_*` env vars (#414, `af146454`). The Dockerfile comment points to Odigos through k8s-manifests. The OpenMetrics `LABEL`s stay, and `logback.xml` still prints `dd.trace_id` / `dd.span_id`, which are now probably empty.

**Pattern** (`src/main/resources/logback.xml`, single console appender, root level `info`):
```
%d{yyyy-MM-dd HH:mm:ss} [%X{x-txn-id}] [%X{x-req-id}] [%X{x-device-id}] %-5p [%t] %c{1}:%L - dd.service=%X{dd.service} dd.trace_id=%X{dd.trace_id} dd.span_id=%X{dd.span_id} - %m%n
```

| Position | Field | Notes |
|---|---|---|
| 1st bracket | `x-txn-id` — the **correlation id** | Always present. UUID without hyphens. |
| 2nd bracket | `x-req-id` | Backward compat — always identical to the first |
| 3rd bracket | `x-device-id` | Present for user APIs, **absent for admin APIs** |
| `dd.trace_id` / `dd.span_id` | Datadog trace context | Injected by the agent (`DD_LOGS_INJECTION=true`) |

**MDC propagation:**
1. `TrackingFilter` (highest precedence) reads `x-request-id` / `x-device-id`, generating a hyphen-stripped UUID if absent.
2. `VirtualThreadExecutorConfig.withMdc()` wraps every parallel attribute-fetch task so the correlation id follows the virtual thread.
3. MDC is cleared in a `finally` block.
4. For SQS: `ExternalEventsConsumer.beginTxnScope()` mints `txn-<32 hex>` **only if nothing upstream set one** — an id from the producing service is worth more than a locally minted one. `WidgetInteractionConsumer` sets a plain `correlationId` key and removes only what it put, to avoid clobbering MDC entries set by commons filters on shared consumer threads.

**Log levels by environment:** root `INFO` everywhere; `application-stg.yml` additionally sets `com.aspora.api.canvas: DEBUG`. **Production runs at INFO**, which means every `log.debug` in the flows above is invisible in prod.

**Tracing:** dd-java-agent 1.56.1 with `DD_TRACE_ENABLED=true`, `DD_RUNTIME_METRICS_ENABLED=true`, `DD_PROFILING_ENABLED=true` (CPU, wallclock, allocation, heap), `DD_TRACE_AGENT_MAX_QUEUE_SIZE=1000`, `DD_PROFILING_UPLOAD_PERIOD=60`, `DD_PROFILING_STACKDEPTH=128`. In the APM service map Canvas sits between Kong (upstream) and the 14 data services (downstream).

### 12.5 Metrics emission

Three tiers, per `documentation/guides/METRICS.md`:

| Tier | Pattern | When |
|---|---|---|
| 1 | `@Timed(value = "canvas.{domain}.{operation}")` | Static labels; success = normal return |
| 2 | `@MeteredOperation(labels = {...})` with SpEL | Dynamic tags from method parameters |
| 3 | `meterRegistry.counter(...)` / `Timer.Sample` inline | Gauges, queue depth, anything that is not a method |

`config/MetricsAopConfig.java` registers `TimedAspect` and `CountedAspect`. **Without those beans the annotations are silently ignored.**

The **Zero Mutation Rule** from the guide: all instrumentation must be purely additive. Removing every `@Timed` annotation and metrics call must leave behavior byte-for-byte identical — no business logic, control flow, exception handling or signature changes.

> ⚠️ **Gotcha (self-invocation):** several classes deliberately keep an un-timed 3-arg delegate that calls the `@Timed` 4-arg method. A self-invocation bypasses the Spring proxy, so the timer does not fire. `WidgetRuleTemplateResolver` and `WidgetUiTemplateHydrator` both exploit this on purpose so skeleton renders stay off the per-widget timers. If you "fix" it, the metrics change meaning.

> ⚠️ **Gotcha:** `@Timed` on a private method does nothing — not AOP-proxied. The guide lists this under "what not to instrument".

Prometheus name mapping: dots → underscores; `@Timed` timers gain `_seconds` with `_count`/`_sum`/`_max`; counters gain `_total` (which Datadog surfaces as `.count`); `DistributionSummary` keeps its name.

### 12.6 The config engine feature flag: the most important knob in the service

> 🔄 **Removed in 2026-12 (#427, `aa702ee3`).** The config-engine flag, its whitelist, `/admin/api/v1/config-engine` and the kill switch no longer exist. Config is the only path for every user. To roll back a bad config, activate an older version. This section is kept for history.

#### What's happening (plain English)

Canvas can build a widget two ways: by running a Java class that was compiled into the service, or by interpreting a JSON document out of the database. Which one a given user gets is decided by a single row in a table. That row says either "everyone gets the database version" or "nobody does, except these specific user ids".

This is the safety net for the whole platformisation project. A bad config row can only hurt whoever is on the whitelist. Turning it off for everyone is one API call.

#### How it works in code

`service/ConfigEngineFeatureFlagService.java`, a typed wrapper over the generic `FeatureFlagService` pinned to `FeatureFlagName.CONFIG_ENGINE` → `feature_flag.flag_key = 'canvas.platformisation.config_engine'`, value shape `FeatureWhitelistDto {enabledForEveryone, whitelistedUserIds}`.

```java
public boolean isEligible(@Nullable String userId) { return load().isWhitelisted(userId); }

private FeatureWhitelistDto load() {
    return featureFlagService.getValue(
            FeatureFlagName.CONFIG_ENGINE, FeatureWhitelistDto.defaultDisabled(), new TypeReference<>() {});
}
```

A missing flag or **any read error** resolves to `defaultDisabled()` — the engine stays inert. That is the fail-safe direction.

Read on every `/screens/query` and every `/widgets/query` at `WidgetResolver.resolveMode`:
```java
mode = configEngineFlag.isEligible(ctx.getUserId())
        ? WidgetResolutionMode.DB_OVER_CODE
        : WidgetResolutionMode.CODE_ONLY;
```

| Mode | Meaning |
|---|---|
| `CODE_ONLY` | Engine inert. Only Java `@Service` WRTs/WUITs resolve. A config-only id resolves to nothing. |
| `DB_OVER_CODE` | An active DB row wins; fall back to the Java class if there is no row. |
| `SIMULATED_OVER_DB` | Preview only. A caller-supplied body wins over a DB row; neither present → throw. |

Controls (`AdminConfigEngineController`, `/admin/api/v1/config-engine`):

| Endpoint | Effect |
|---|---|
| `GET` | Current `FeatureWhitelistDto` |
| `POST /enable-all` | `enabledForEveryone = true`; whitelist preserved but moot |
| `POST /disable-all` | `enabledForEveryone = false`; **whitelisted users remain eligible** |
| `POST /whitelist/{userId}` | Add. **Rejected with 400 while globally enabled** |
| `DELETE /whitelist/{userId}` | Remove. Same restriction. |

> 🔥 **`POST /disable-all` is not a full kill switch.** Its Javadoc says it plainly: *"Whitelisted users remain eligible; clear the whitelist to fully disable."* To fully disable you must `POST /disable-all` **and then** `DELETE /whitelist/{userId}` for every id. `documentation/guides/CONFIG_ENGINE_ROLLOUT.md` documents three kill tiers — read it before an incident, not during one.

> 💡 **Why whitelist edits are rejected while globally enabled:** the whitelist is meaningless when everyone is eligible, and silently accepting the edit would make the operator believe they had scoped something. Failing with a 400 forces the operator to disable globally first, which is also the correct incident sequence.

### 12.7 App version gating

#### What's happening (plain English)

A card might need a component the mobile app only learned to draw in version 8.9.0. Sending it to someone on 8.4.0 produces a blank space, or worse a crash. So every widget rule, and every layout row, can carry a rule saying "only for app version X or newer" (or "only up to version X"). Versions are referred to by a **symbolic name** — `GOLD_LAUNCH` — rather than a literal number, so when the launch slips you change one registry row instead of forty configs.

#### How it works in code

Four gate sites: the layout resolution row (`layout_resolution.version_gate`), the navbar resolution row (`navbar_resolution.version_gate`), the WRT envelope (`wrt_config.app_version_gate`), and — inside a config rule — a branch condition. Evaluation is `AppVersionGateManager.isEligible(appVersion, platformRaw, gate)` from `tech.vance.commons:feature-commons`, called at `WidgetRuleTemplateResolver.java:89` and inside `CohortBasedResolver`.

Symbolic boundaries live in `app_version_boundary` (identifier → android_version, ios_version), resolved by `engine/resolver/AppVersionBoundaryResolver`. A `NULL` version column means **no bound on that platform** — every version passes.

Modes: `MIN`, `UNTIL`, and `RANGE`. `documentation/reference/engine/envelope.md` records that **`RANGE` is unusable** in the WRT envelope.

Failure taxonomy and the fail-open vs fail-closed edges are documented in `documentation/concepts/APP_VERSION_GATING.md`. Two that matter operationally:

> ⚠️ **Gotcha:** the app-version header is `x-app-version-name`, not `x-app-version`. A missing header means `ctx.getAppVersion()` is `null`, and the gate's null handling decides the outcome. Gating "not working" is usually the header name.

> ⚠️ **Gotcha:** a `try/catch` wraps the whole gate check (`WidgetRuleTemplateResolver.java:96–99`) and puts the WRT into `versionFilteredWrts` — i.e. **hides the widget** — on any exception. A malformed gate config hides the widget rather than showing it. That is fail-closed, which is the safe direction, but it means a broken gate looks identical to a correctly-excluded user.

### 12.8 Concurrency and locking

| Concern | Mechanism |
|---|---|
| Request concurrency | Virtual threads (`spring.threads.virtual.enabled: true`), Tomcat max 200 |
| Parallel attribute fetch | One virtual-thread task **per source**, joined by `waitForAllFutures`; results into a `ConcurrentHashMap` |
| MDC across threads | `VirtualThreadExecutorConfig.withMdc()` |
| Distributed locking | **None.** There is no lock anywhere in the service. |
| Optimistic concurrency | **None.** No version columns, no compare-and-set on config writes. Last writer wins. |
| Idempotency primitive | Redis SETNX (impression dedupe) and MySQL `ON DUPLICATE KEY UPDATE` (counter upsert) |
| Ordering | SQS FIFO `messageGroupId = userId` for impressions only |
| Cache coalescing | Caffeine coalesces concurrent loads per key |

> ⚠️ **Gotcha:** two operators activating different versions of the same component at the same time will both succeed, and the final state depends on interleaving. There is no lock, no optimistic version check, and no audit of who lost. At current write volume (32 config publishes in 7 days) this has not mattered.

### 12.9 Clock and timezone handling

`di/ClockConfig.java` provides an injectable `Clock` bean — the codebase does not call `Instant.now()` ad hoc everywhere. Two places do call it directly and both are deliberate:

- `WidgetInteractionController.java:54` — `serverTs(Instant.now())`, stamping **server** time on the impression rather than trusting the client.
- `ScreenUpdateNotifier` / `NavbarUpdateNotifier` — `System.currentTimeMillis()` in the Firestore payload; the value is a change token, not a timestamp anyone reads.

Everything else uses `TIMESTAMP(6)` columns with MySQL-side `CURRENT_TIMESTAMP(6)` defaults. Log timestamps are **UTC** (`documentation/guides/CLOUDWATCH_LOG_SEARCH.md`). The `canvas.total-transferred-today` config is the one place a wall-clock hour matters — it has per-currency `breakpoints` at hours 6, 18 and 24 that shape a simulated running total.

> ⚠️ **Gotcha:** those breakpoints are hour-of-day, and the config does not state a timezone. ❓ **Unverified** which zone the widget interprets them in — for a service whose users are in GB, AE, IN and PH, that matters.

### 12.10 Money handling

Canvas does not compute money; it renders values other services produce. Two documented hazards:

> ⚠️ **Gotcha:** the currency formatter **strips trailing zeros** — £42.50 renders as "£42.5". Wrong for any two-decimal money list.

> ⚠️ **Gotcha:** `BigDecimal` scale is lost through the config path. A literal `0.20` in a `template_config` ships as `0.2`. Numeric slots that must keep their scale have to be transformer-fed, not literal.

The commons `Currency` enum has gaps — no `SEK` despite Sweden being live — so some prices are deliberately rendered unquoted.

### 12.11 Feature flags and rollout controls

> 🔄 **2026-12-21:** the config-engine flag is gone (#427). `RATE_PREDICTION_ROLLOUT_<CC>` is replaced by `.RATE_PREDICTION_ENABLED_<CC>` (boolean), which has no caller. New switches: `canvas.overlay.enabled` (`.OVERLAY_ENABLED`, default false), `canvas.navbar.tag.timeout` (default 1s), the FeatureLab flag `cb.<breaker>.mode` for each circuit breaker, and `app.db-failover.enabled` (`.DB_FAILOVER_ENABLED`, default false).

| Control | Mechanism | Scope | Where |
|---|---|---|---|
| Config engine | `feature_flag` row + whitelist | per user | `/admin/api/v1/config-engine` |
| Rate intelligence (FX card + Live Rates pill) | `canvas.rate-intelligence.rollout-percentage` + `user-ids` allow-list | percentage of users | Parameter Store `RATE_INTELLIGENCE_ROLLOUT_PERCENTAGE`, `RATE_INTELLIGENCE_USER_IDS` |
| Pre-KYC stepper | `canvas.pre-kyc-config.rollout-by-country` | percentage, **per country** | `PRE_KYC_STEPPER_ROLLOUT_<CC>` (AE defaults to 50) |
| Rate prediction contest | `canvas.rate-prediction.rollout-by-country` | percentage, per country | `RATE_PREDICTION_ROLLOUT_<CC>` (AE, GB default 0 in prod; 100 in stage) |
| L1 warm on startup | `canvas.l1-cache.warm-on-startup` | pod | `.L1_CACHE_WARM_ON_STARTUP` |
| SQS consumers | `polling-enabled` per queue | pod | `.EXTERNAL_EVENT_POLLING_ENABLED`, `.WIDGET_INTERACTIONS_POLLING_ENABLED` |
| App version gates | `app_version_boundary` + per-config gate | per user's app version | `/admin/api/v1/app-version-boundaries` |
| Any widget | `is_active` on its `wrt_config` row | global | `/admin/api/v1/wrt-configs` |

> 💡 **Why the percentage rollouts are modelled as attributes.** `PreKycAttributeSource`, `RateIntelligenceAttributeSource` and `RatePredictionAttributeSource` are `IAttributeSource` beans that make **no HTTP call** — they read the rollout percentage from config, bucket the user, and answer a boolean attribute (`pre_kyc_stepper_eligible`, `rate_intelligence_eligible`). That lets a rules engine that only understands attributes express "is this user in the experiment?" with no special-casing.

### 12.12 Circuit breakers and bulkheads

> 🔄 **Updated 2026-12-21** (`724cb807`, `1490769d`, #431):
> - **15 HTTP clients now have circuit breakers**, through `CircuitBreakerInterceptor` in `OkHttpDi`. Shared defaults: TIME_BASED 60 s window, 20 minimum calls, 50 % failure rate, 80 % slow-call rate, open 30 s, 5 half-open calls. Each service sets slow at 3 s. **Every HTTP breaker starts in `METRICS_ONLY`: it counts but never blocks.** The FeatureLab flag `cb.<breaker>.mode` (namespace `com.aspora.canvas`) switches the mode at runtime.
> - **The Redis breaker** moved to commons as instance `redis`, `default-mode: ENABLED`: COUNT_BASED window 50, minimum 50 calls, slow ≥ 300 ms at an 80 % slow rate, **open 30 s (was 5 min)**, 3 half-open calls. The old `circuit-breaker.cache.*` keys are gone.
> - **midas has no breaker.**
> - The breaker metrics come from `circuitbreaker-commons-starter`, outside this repo.

Resilience4j 2.2.0 is on the classpath. One circuit breaker is configured:

```yaml
circuit-breaker:
  cache:
    failure-rate-threshold: 50
    sliding-window-size: 50
    wait-duration-in-open-state: 5m
    permitted-number-of-calls-in-half-open-state: 3
```

Wired through `server/circuit_breaker/CircuitBreakerFactoryDi` and `CircuitBreakerManager`, with `CircuitBreakerType` naming the instances. 215,599 `resilience4j` spans over 7 days in prod — comparable to the Redis span count, which is consistent with it wrapping cache calls.

> ⚠️ **There is no circuit breaker on the HTTP clients.** `goblin-service` at p99 452 ms and `wealth-service` at p99 2.33 s are protected only by a 5-second timeout with zero retries. A dependency that degrades to 5 s does not trip anything — it just adds 5 s to every screen that needs it, until the timeout fires and the widget drops. See [§14.3](#143-the-wealth-service-latency-problem).

**Bulkheads:** the natural bulkhead is the two-phase funnel itself. A failed source errors only *its* attributes, which drops only the widgets that declared them critical. There is no thread-pool bulkhead per source (virtual threads make one unnecessary for thread exhaustion, but not for latency).

### 12.13 Rate limiting

**None in Canvas.** No `@RateLimiter`, no bucket, no per-user quota on any endpoint including the admin surface. ❓ **Unverified** whether Kong applies any for the public paths; the admin paths are not behind Kong at all.

---

## 13. Production behaviour & metrics (Datadog)

> 🔄 **2026-12-21:** the figures in this section were not re-queried. They describe 2026-09-01. Since #414 (2026-11-10) the image carries no dd-java-agent, so the APM-derived series (`trace.servlet.request.*`) may have no data after that date. The datastore is now PostgreSQL, so the MySQL latency figures no longer apply. See [§13.12](#1312-performance--metrics--changes-since-2026-09-01).

### 13.1 The single most important fact about Canvas telemetry

#### What's happening (plain English)

Canvas is thoroughly instrumented. There are 40-odd custom metrics covering every phase of screen generation, every attribute source, the cooldown pipeline and the event pipeline. There is a dashboard built on them.

**None of those metrics exist in production.** They exist on staging only. In production, the only telemetry Canvas has is what the Datadog agent collects on its own: APM traces, spans, and infrastructure metrics. Everything the application itself measures is invisible in prod.

#### How it works in code, and how it breaks

The Dockerfile asks the Datadog agent to scrape the Prometheus endpoint via OpenMetrics autodiscovery:

```dockerfile
LABEL com.datadoghq.ad.check_names='["openmetrics"]'
LABEL com.datadoghq.ad.init_configs='[{}]'
LABEL com.datadoghq.ad.instances='[{"openmetrics_endpoint":"http://%%host%%:8069/canvas/actuator/prometheus","namespace":"","metrics":[".*"],"tags":["service:canvas"]}]'
```

**Evidence that this does not reach prod Datadog:**

| Query | Window | Result |
|---|---|---|
| `sum:canvas_screen_generate_seconds_count{*} by {env,service,kube_cluster_name}.as_count()` | 30d | **One scope only**: `env:stage, kube_cluster_name:N/A, service:canvas-service` |
| `sum:canvas_screen_generate_seconds_count{env:prod}.as_count()` | 30d | **no series** |
| `sum:canvas_screen_generate_seconds_count{service:canvas}.as_count()` | 30d | **no series** |
| `sum:http_server_requests_seconds_count{*} by {env,service}.as_count()` | 30d | `service:canvas-service` present **only** under `env:stage` |
| `search_datadog_metrics name_filter:"canvas"` | 30d | 155 `canvas_*` metric names exist — all stage-fed |

Meanwhile production **is** running and **is** traced: 1,250,627 APM spans for `service:canvas-service env:prod` over 7 days, and `GET /actuator/prometheus` shows 2,933 sampled hits in prod — so *something* scrapes the endpoint, but those samples are not arriving in Datadog tagged `env:prod`.

> 🔥 **Incident risk.** Every phase timer, every widget-skip counter, every cache hit-rate, every cooldown counter, every event-registry outcome is **blind in production**. If Phase 2 starts dropping every widget, the four production monitors ([§13.8](#138-monitors-and-slos)) will all stay green, because Canvas will keep returning fast 200s containing nothing. This is the highest-priority observability gap in the service.

> ❓ **Unverified:** the root cause. Candidates: the prod agent does not have OpenMetrics autodiscovery enabled; the pod annotation form differs on EKS from the Docker LABEL form; or the metrics arrive under a scope none of the above queries matched. Resolving it is one of the [open questions](#21-open-questions--needs-verification).

**What this means for the rest of this section:** everything below marked "prod" comes from APM (`trace.*`), AWS integration metrics (`aws.sqs.*`, `aws.rds.*`, `aws.elasticache.*`) or the Kubernetes integration (`kubernetes.*`). Anything sourced from `canvas_*` is explicitly labelled **stage**.

### 13.2 Traffic profile

All from `sum:trace.servlet.request.hits{service:canvas-service,env:prod}`.

| Measure | Value | Window / query |
|---|---|---|
| Mean throughput | **24.99 req/s** | `.as_rate()`, 30d |
| Minimum | 5.73 req/s | same |
| Maximum | 57.41 req/s | same |
| Mean throughput (last 7d) | **28.15 req/s** | hourly rollup, 167 full hours |
| Peak hour | **62.12 req/s** (223,634 hits in one hour) | same |
| Trough hour | 5.95 req/s (21,422 hits) | same |
| Total, 7 days | **16,921,828 requests** | same |
| Peak : trough ratio | **4.4×** | same |

**Daily totals (complete UTC days, last 7 days):**

| Date | Requests |
|---|---|
| 2026-08-26 | 1,659,276 |
| 2026-08-27 | 2,466,308 |
| 2026-08-28 | 2,653,544 |
| 2026-08-29 | 2,292,078 |
| 2026-08-30 | 1,994,696 |
| 2026-08-31 | **3,046,514** |

**Shape of a day (UTC hour → mean hits/hour over 7 days):**

| Hour (UTC) | Hits/h | rps | | Hour (UTC) | Hits/h | rps |
|---|---|---|---|---|---|---|
| 00 | 34,454 | 9.6 | | 12 | 130,489 | 36.2 |
| 01 | 41,902 | 11.6 | | 13 | 129,816 | 36.1 |
| 02 | 53,740 | 14.9 | | 14 | 144,642 | 40.2 |
| 03 | 67,114 | 18.6 | | **15** | **152,604** | **42.4** |
| 04 | 83,333 | 23.1 | | 16 | 148,919 | 41.4 |
| 05 | 113,347 | 31.5 | | 17 | 140,313 | 39.0 |
| 06 | 128,262 | 35.6 | | 18 | 105,057 | 29.2 |
| 07 | 126,437 | 35.1 | | 19 | 78,582 | 21.8 |
| 08 | 139,405 | 38.7 | | 20 | 66,918 | 18.6 |
| 09 | 143,667 | 39.9 | | 21 | 52,164 | 14.5 |
| 10 | 135,038 | 37.5 | | 22 | 44,803 | 12.4 |
| 11 | 132,021 | 36.7 | | 23 | 39,387 | 10.9 |

**Day of week (mean hits/hour):**

| Day | Hits/h | rps |
|---|---|---|
| Mon | 126,938 | 35.3 |
| Tue | 122,148 | 33.9 |
| Wed | 69,136 | 19.2 |
| Thu | 102,763 | 28.5 |
| Fri | 110,564 | 30.7 |
| Sat | 95,503 | 26.5 |
| Sun | 83,112 | 23.1 |

**Per-endpoint split** (sampled spans, 7d — see [§8.0](#80-a-note-on-the-numbers-in-this-section) for the caveat):

| Endpoint | Sampled hits | Share |
|---|---|---|
| `POST /api/v1/screens/query` | 36,568 | 45.2% |
| `POST /api/v1/widgets/query` | 18,675 | 23.1% |
| `GET /api/v1/navbar` | 12,649 | 15.6% |
| `GET /actuator/health` | 5,924 | 7.3% |
| `POST /api/v1/widgets/events` | 3,330 | 4.1% |
| `GET /actuator/prometheus` | 2,933 | 3.6% |
| `GET /api/v1/screens/promo` | 587 | 0.7% |
| all admin endpoints combined | ~200 | 0.2% |

**How to read this.** The daily shape is a single broad plateau from about 05:00 to 18:00 UTC with a 4.4× swing to a 00:00 trough, and the peak sits at **15:00 UTC**. That is consistent with a user base spread across GB (UTC/+1), AE (+4) and IN (+5:30): 15:00 UTC is late afternoon in London, evening in Dubai, and 20:30 in India — the overlap of everyone's active hours. There is no month-end or payday spike visible in a 7-day window; you would need a 60-day pull to see one. Weekends are ~25% below the Monday peak, which is normal for a consumer finance app.

The one anomaly is **Wednesday at 69,136 hits/h**, roughly half of Monday. With only one Wednesday in the window that is a single day, not a pattern — and looking at the daily totals, 2026-08-26 (a Wednesday) at 1,659,276 is the lowest complete day in the window. ❓ **Unverified** whether that was a real dip, a deploy, or a partial-data artifact.

A healthy day looks like: a smooth sinusoid, no step changes, the trough never below ~5 rps, the peak never above ~65 rps. An incident looks like: a step change at a deploy boundary, or the trough not recovering.

### 13.3 Latency profile

From `p50/p95/p99:trace.servlet.request{service:canvas-service,env:prod}` over 30 days. These are agent-computed over **all** requests, not sampled.

| Percentile | Mean over 30d | Min | Max |
|---|---|---|---|
| p50 | **15.93 ms** | 13.64 ms | 17.75 ms |
| p95 | **180.40 ms** | 99.25 ms | **3198.83 ms** |
| p99 | **384.31 ms** | 196.33 ms | **5093.22 ms** |

**Per-endpoint** (sampled spans, 7d, ranked by p99):

| Endpoint | p50 | p95 | p99 |
|---|---|---|---|
| `POST /api/v1/screens/query` | 27.52 ms | 274.54 ms | **1473.13 ms** |
| `POST /api/v1/widgets/query` | 39.45 ms | 180.38 ms | **1027.75 ms** |
| `POST /api/v1/widgets/events` | 16.04 ms | 49.16 ms | 91.38 ms |
| `GET /api/v1/screens/promo` | 8.80 ms | 14.81 ms | 51.16 ms |
| `GET /actuator/prometheus` | 17.03 ms | 27.52 ms | 34.30 ms |
| `GET /api/v1/navbar` | 5.67 ms | 15.41 ms | 31.03 ms |
| `GET /actuator/health` | 2.45 ms | 7.65 ms | 15.10 ms |
| `POST /admin/api/v1/wuit-configs` | 47.23 ms | 274.54 ms | 274.54 ms |

**Slowest by total time consumed** (hits × p50, an approximation): `/screens/query` dominates at roughly 45% of requests and the second-highest p50, so it accounts for the large majority of Canvas's total wall-clock.

**Downstream latency** — see the [dependency table in §4.2](#42-dependency-table). Ranked by p99:

| Dependency | p99 |
|---|---|
| wealth-service | **2333.58 ms** |
| goblin-service | 452.64 ms |
| reward-service | 363.25 ms |
| app-server | 269.10 ms |
| verification-service | 57.69 ms |
| prediction-service | 50.15 ms |
| user-vault | 48.18 ms |
| workflow-op | 35.70 ms |
| beneficiary-service | 34.99 ms |
| fx-api-service | 33.62 ms |
| cohort-service | 18.08 ms |
| workflow-service | 16.69 ms |

**Datastore latency:** MySQL p50 ~0.9 ms / p99 ~2.1 ms across every query; Redis p50 ~1.1 ms / p99 ~2.8 ms for `GET`/`SET`/`MGET`. Redis `DEL` has a longer tail (p99 11.88 ms) because it is issued in batches on the eviction path.

**How to read this.** A p50 of 16 ms against a p99 of 384 ms is a 24× spread, and that spread is entirely explained by cache state and dependency fan-out: a warm request that hits Redis for everything returns in single-digit milliseconds, while a cold one waits on the slowest of up to a dozen parallel calls. The p95 excursion to 3.2 s and the p99 excursions to 5.09 s are the interesting datapoints — 5 s is exactly the OkHttp timeout, so those are requests where a dependency hung to the timeout and Canvas waited it out.

A healthy day: p50 flat at 14–18 ms, p95 under 200 ms, p99 under 400 ms. Warning sign: p95 climbing while p50 stays flat — that is a dependency degrading, not Canvas. Incident: p50 moving. p50 is almost pure Canvas-side work, so it only moves if the pod itself is in trouble.

### 13.4 Error profile

| Measure | Value | Query |
|---|---|---|
| Error rate (30d) | Only **6 non-zero 4-hour bins** out of 180 | `sum:trace.servlet.request.errors{service:canvas-service,env:prod}.as_rate()` |
| Peak error rate | **0.000278 errors/s** | same |
| Typical error rate | 0.000069 errors/s | same |
| Overall error ratio | ≈ 0.0002% of requests | derived |

**Errors by operation, exception type and resource** (`status:error`, 7d):

| operation | exception | resource | count |
|---|---|---|---|
| okhttp.request | `java.net.SocketTimeoutException` | `POST /reward/admin/ia/v1/query` | 136 |
| okhttp.request | `java.net.SocketTimeoutException` | `POST /goblin-service/admin/ia/v1/query` | 112 |
| okhttp.request | `java.net.SocketTimeoutException` | `POST /admin/ia/v1/query` (app-server) | 91 |
| spring.handler | `MethodArgumentNotValidException` | `AdminAssetRegistryController.create` | 23 |
| spring.handler | `CanvasServiceException` | `AdminComponentController.getComponentById` | 21 |
| spring.handler | `MethodArgumentNotValidException` | `AdminLayoutResolutionController.create` | 19 |
| spring.handler | `NoResourceFoundException` | `ResourceHttpRequestHandler.handleRequest` | 18 |
| spring.handler | `CanvasServiceException` | `AdminAttributeRegistryController.getActive` | 13 |
| okhttp.request | `SocketTimeoutException` | `POST /verification-service/admin/ia/v1/query` | 9 |
| okhttp.request | `SocketTimeoutException` | `POST /workflow/v2/admin/ia/v1/query` | 8 |
| spring.handler | `CanvasServiceException` | `AdminWrtConfigController.getActive` | 8 |
| **servlet.request** | **`CanvasServiceException`** | **`POST /api/v1/screens/query`** | **6** |
| spring.handler | `CanvasServiceException` | `AdminWidgetPreviewController.preview` | 6 |
| spring.handler | `CanvasServiceException` | `ScreenController.getScreenContext` | 6 |
| okhttp.request | `SocketTimeoutException` | `GET /prediction/api/v1/me/contests` | 5 |
| servlet.request | `MissingServletRequestParameterException` | `GET /admin/api/v1/layout-resolutions` | 4 |
| spring.handler | `CanvasServiceException` | `AdminAttributeRegistryController.replaceTriggers` | 4 |
| spring.handler | `MissingServletRequestParameterException` | `AdminLayoutResolutionController.get` | 4 |
| okhttp.request | `SocketTimeoutException` | `POST /fx-api-service/admin/ia/v1/query` | 2 |
| okhttp.request | `SocketTimeoutException` | `POST /wealth/v1/admin/ia/v1/query` | 2 |
| spring.handler | `CanvasServiceException` | `AdminAssetRegistryController.get` | 2 |
| spring.handler | `CanvasServiceException` | `AdminWuitConfigController.getActive` | 2 |

**4xx vs 5xx:** ❓ **Not directly instrumented.** `trace.servlet.request.hits.by_http_status` exists as a metric name for this org but was not queried per-status for Canvas. The proxy available is the exception type: `MethodArgumentNotValidException` and `MissingServletRequestParameterException` are 4xx by construction; `CanvasServiceException` on a read is the 404-shaped `NOT_FOUND`; `CanvasServiceException` on `/screens/query` is a 500.

**How to read this.** Total downstream timeouts: **365 over 7 days** across all dependencies, or roughly 52/day, against ~2.4 million requests/day. That is the normal background. **Only 6 user-facing errors on `/screens/query` in 7 days** — 0.00004% of that endpoint's traffic. The service is, by error rate, extremely healthy.

The number that would concern you: `reward-service` and `goblin-service` account for 248 of the 365 timeouts (68%). Both sit on the slow end of the latency table. If either degrades further, those become dropped widgets, and **dropped widgets do not appear in any production metric**.

Warning sign: any appearance of `CanvasServiceException` on `servlet.request` for `POST /api/v1/screens/query` above single digits per week — that is a `LAYOUT_RESOLUTION_NOT_FOUND` or a `Components not found` and means a config change broke a screen.

**Availability / SLO attainment / error budget:** ❓ **Not instrumented — no SLO object exists for canvas-service in Datadog.** No `slo` widget appears on the dashboard and no monitor references one. **Suggested addition:** an availability SLO of 99.9% on `trace.servlet.request.errors / trace.servlet.request.hits` for `POST /api/v1/screens/query`, and a latency SLO on p95 < 500 ms (matching the existing monitor threshold).

**Timeout and retry counts:** timeouts are the 365 above. **Retries are zero by configuration** (`retry-attempts: 0`), so there is nothing to count.

### 13.5 Async / SQS profile

Reproduced from [§9.2](#92-production-throughput-30-days-awssqs) for completeness.

| Metric | ext-events | widget-interactions | Either DLQ |
|---|---|---|---|
| Sent, 30d | 15,273,378 | 1,029,445 | 0 |
| Received, 30d | 15,273,502 | 1,029,479 | 0 |
| Avg rate | 5.9 msg/s | 0.40 msg/s | 0 |
| Backlog avg | 0.364 | 0.0000231 | 0 |
| Backlog worst | 60.85 | 0.004167 | 0 |
| Oldest-message age avg | 0.0429 s | 0.0170 s | 0 |
| Oldest-message age worst | 1.333 s | 0.592 s | 0 |

| Canvas-side SQS call | Calls/7d | p50 | p95 | p99 |
|---|---|---|---|---|
| `Sqs.ReceiveMessage` | 28,514 | 0.034 ms | 0.088 ms | 0.185 ms |
| `Sqs.DeleteMessageBatch` | 6,119 | 5.45 ms | 46.29 ms | 84.36 ms |
| `Sqs.SendMessageBatch` | 3,331 | 14.22 ms | 46.29 ms | 89.57 ms |

**Per-message processing time:** ❓ **Not available in prod.** `canvas.sqs.event.handle` is the timer and it is stage-only. The APM `operation_name` breakdown does not separate consumer work from request work.

**DLQ contents:** empty. Nothing has landed in either DLQ in 30 days.

**How to read this.** Both queues run essentially dry. A backlog reading above ~100 on ext-events, or any non-zero DLQ depth, is the signal. The 1.48M-message 4-hour burst (≈103 msg/s, 17× normal) on 2026-08-11→13 is the stress test this pipeline has already passed: peak backlog through it stayed at 0.31.

### 13.6 Logging and log search

> ⚠️ **Not instrumented — Canvas logs do not reach Datadog.** `search_datadog_logs query:"service:canvas-service"` over 7 days returns **0 results**, with and without a status filter. There is no Datadog log index for this service.

Logs go to stdout in the format in [§12.4](#124-logging-correlation-and-tracing) and are collected by the container runtime. `documentation/guides/CLOUDWATCH_LOG_SEARCH.md` documents the CloudWatch log groups:

| Environment | Log group | Region |
|---|---|---|
| Stage | `/ecs/vance-core/stage/mumbai/01/canvas-service-logs` | ap-south-1 |
| Prod | `/ecs/vance-core/prod/london/01/canvas-service-logs` | eu-west-2 |

> ⚠️ **That table is partly stale, and the doc says so.** Its own warning box records that as of 2026-07-29 the stage log group **does not exist** in any of the 130 log groups in the stage account (878097483768, ap-south-1) — Canvas moved to EKS and where its stdout lands has not been re-established. Prod was not checkable from that account. The naming pattern `/ecs/vance-core/{env}/{city}/{tier}/{service}-logs` still has `/ecs/` in it while the service runs on EKS, which is itself a clue that the entry predates the migration.

> ❓ **Unverified:** whether the prod log group exists and receives logs. **Do not plan a debugging step around "CloudWatch has the logs" without confirming the group first.**

Useful CloudWatch Insights queries (from the guide):

```
# Trace one request end to end
filter @message like "d7932bf02237489bbf36dc0499c25266" | sort @timestamp asc | limit 200

# Everything from one device
filter @message like "bb8616821053700a" | sort @timestamp desc | limit 100

# Screen queries only
filter @message like "Incoming Request" and @message like "/canvas/api/v1/screens/query" | sort @timestamp desc | limit 100

# Errors
filter @message like "ERROR" | sort @timestamp desc | limit 100

# Widget rule failures
filter @message like "wrt." and @message like "ERROR" | sort @timestamp desc | limit 50
```

### 13.7 Infrastructure profile

`kube_deployment:canvas-service, env:prod`, cluster `vance-core-prod-london-01-application-cluster`.

| Metric | Value | Window |
|---|---|---|
| `kubernetes.pods.running` | **min 1, max 1, avg 1** across all 168 samples | 7d |
| `kubernetes.cpu.requests` | 2 cores | 7d |
| `kubernetes.cpu.limits` | 2 cores | 30d |
| `kubernetes.memory.limits` | 4,294,967,296 B (4 GiB) | 30d |
| `kubernetes.cpu.usage.total` | min 14,229,594 / avg 36,744,024 / max 141,820,608 nanocores → **0.014 / 0.037 / 0.142 cores** | 7d |
| CPU utilisation vs limit | **0.7% – 7.1%** | derived |
| `kubernetes.memory.working_set` | min 739 MB / avg 879 MB / max **953 MB** | 7d |
| Memory utilisation vs limit | 17% – 22% | derived |
| `kubernetes.containers.restarts` | **0** across all 140 samples | 30d |
| OOM kills | 0 (implied by zero restarts) | 30d |
| `kubernetes_state.deployment.replicas_desired` | ❓ **no series** — not collected for this deployment | 7d |

**Autoscaling:** ❓ **Unverified.** No HPA metric series is visible and the pod count has been pinned at 1 for the entire observable window, so either there is no HPA or its min = max = 1.

**GC pauses:** ❓ **Not instrumented in prod.** `DD_RUNTIME_METRICS_ENABLED=true` is set in the Dockerfile, but `jvm_memory_used_bytes{service:canvas,env:prod}` returns host-level series with `pod_name:N/A` and values around 45–55 MB — which do not look like this JVM's heap (the container's working set is ~880 MB). Treat prod JVM metrics as unreliable. Stage has real `jvm_*` series.

**Cost signals:** ❓ **Not queried.** Cloud Cost Management data was not pulled for this service.

**How to read this.** One pod, 2 cores requested, using 4% of one core, with 880 MB of a 4 GiB limit. The service is enormously over-provisioned on CPU and comfortably provisioned on memory — which is exactly what you would expect from an I/O-bound service on virtual threads. **The scarce resource here is not CPU or memory; it is pod count.**

Two trends worth watching:
1. **CPU is climbing.** The 4-hour bins over the last 7 days go 15M nanocores → 112M nanocores, an ~7× increase, with the steepest rise in the final two days. Still trivial in absolute terms (0.11 of 2 cores) but it is a trend, not noise.
2. **Memory working set climbs monotonically within a run**, 826 MB → 953 MB over the observed week, with sawtooth drops that line up with deploys. That is the expected shape for a service whose L1 caches fill up, but the ceiling is worth confirming: `Canvas_wuitConfig` alone is bounded at 2,000 entries of arbitrary JSON.

### 13.8 Monitors and SLOs

Five monitors exist, all on `service:canvas-service env:prod`, all currently **OK**. Four are Terraform-managed, two were added by script in August 2026.

| # | Name | Query | Threshold | Severity / routing |
|---|---|---|---|---|
| 106241811 | `[prod] canvas-service APM error rate > 1% (min 5 errors)` | `avg(last_5m):( sum:trace.servlet.request.errors{service:canvas-service,env:prod} by {platform}.as_count() / clamp_min(sum:trace.servlet.request.hits{…} by {platform}.as_count(), 500) ) * 100 > 1` | 1% over 5 m, floor 500 hits | **Pages** `@pagerduty-vance-core-prod-london-01-canvas-service` |
| 106241810 | `[prod] canvas-service APM latency p95 > 500ms (sustained)` | `min(last_15m):p95:trace.servlet.request{service:canvas-service,env:prod} by {platform} > 0.5` | p95 > 500 ms for 3 consecutive 5 m windows | **Pages** same |
| 111951564 | `[prod] canvas-service APM throughput dropped to zero` | `sum(last_10m):sum:trace.servlet.request.hits{…} by {platform}.as_count() < 1` | < 1 hit in 10 m | **Pages** same |
| 116491991 | `[prod] canvas-service error-rate anomaly` | `anomalies(errors/clamp_min(hits,10), 'agile', 3, direction='above', alert_window='last_15m', interval=60, count_default_zero='true', seasonality='weekly') >= 1` | anomaly band 3, weekly seasonality | Slack `@slack-anomaly-alerts`, no paging |
| 116487414 | `[prod] canvas-service traffic anomaly` | `anomalies(hits, 'agile', 3, direction='below', …, seasonality='weekly') >= 1` | anomaly band 3, weekly seasonality | Slack `@slack-anomaly-alerts`, no paging |

Tags: `env:prod`, `service:canvas-service`, `region:london`, `managed_by:terraform` (the three paging ones) or `managed_by:manual-script` (the two anomaly ones), and `layer:datadog-apm-ecs`.

> ⚠️ **The `layer:datadog-apm-ecs` tag is wrong** — Canvas runs on EKS, not ECS. It is a legacy tag from before the migration, mirroring the stale `/ecs/` path in the log-group naming. Harmless, but do not use it to reason about the runtime.

**Escalation** (from the monitor message bodies): PagerDuty escalation policy `vance-core-prod-london-01-canvas-service`, with L1 `rishi@aspora.com` and L3 `pavan.kulkarni@aspora.com`.

**What is NOT monitored:**

| Gap | Why it matters | Suggested monitor |
|---|---|---|
| DLQ depth | The **only** production signal for `bad_config` events | `sum:aws.sqs.approximate_number_of_messages_visible{queuename:eventbus-canvas-ext-events-queue-prod-01-dlq} > 0` |
| Widgets per response | An empty screen is a fast 200 and looks healthy | Needs new instrumentation; see [§13.1](#131-the-single-most-important-fact-about-canvas-telemetry) |
| Queue backlog | 60-message worst case seen; nothing alerts | `aws.sqs.approximate_number_of_messages_visible{queuename:eventbus-canvas-ext-events-queue-prod-01} > 500` |
| Pod count | One pod, no alert if it becomes zero | Throughput-to-zero is the current proxy, at 10 minutes |
| Downstream timeout rate | 365/7d today; a 10× rise is invisible | `sum:trace.okhttp.request.errors{service:canvas-service,env:prod} by {resource_name}` |
| Memory ceiling | Working set climbing 826→953 MB | `kubernetes.memory.working_set{kube_deployment:canvas-service} > 3.4e9` (80% of limit) |
| Any SLO | No SLO object exists | Availability + latency SLO on `/screens/query` |

### 13.9 Dashboards

| Dashboard | ID | URL | What it is for |
|---|---|---|---|
| Canvas - Application Performance | `h4n-t3u-kgr` | https://app.datadoghq.eu/dashboard/h4n-t3u-kgr/canvas---application-performance | "SRE dashboard following Four Golden Signals. Monitors screen generation, attribute fetching, widget resolution (WRT/WUIT two-phase flow), and service health." |

It is the only dashboard matching "canvas" in the org. Its definition is checked into the repo as `canvas-dashboard.json` and is updated by `PUT`ting that file to the Datadog API (`documentation/guides/METRICS.md` §14).

Row layout (from METRICS.md):

| Row | Group | Widgets |
|---|---|---|
| 0 | Note | Service overview, key operations, SLO thresholds |
| 1 | Service Health Summary | HTTP request rate, HTTP error rate %, HTTP latency p95 |
| 2 | Traffic | HTTP by endpoint, screen generation rate, attribute fetch by source |
| 3 | Errors | HTTP errors by status, widget skipped count, attribute source errors |
| 4 | Latency | HTTP percentiles, screen flow latency, attribute source latency |
| 5 | Attribute Deep Dive | Cache hit/miss, fetch resolution, per-attribute outcome |
| 6 | Saturation | HikariCP connections, JVM heap, Phase 2 delta |

> 🔥 **Most of this dashboard is blank in production.** Three sample queries pulled from the live dashboard:
> - `avg:canvas_attribute_phase2_delta{service:canvas,$env,$platform}` — **stage only**
> - `sum:canvas_widget_skipped.count{service:canvas,$env,$platform} by {phase,reason}.as_rate()` — **stage only**
> - `p95:trace.servlet.request{service:canvas-service,env:prod,$platform} by {resource_name}` — **works in prod**
>
> Note the two different service tags in those queries: the `canvas_*` widgets filter `service:canvas`, the trace widget filters `service:canvas-service`. Only the trace widgets have prod data. Set the `$env` template variable to `stage` to see the dashboard as designed.

### 13.10 What a normal Tuesday looks like

Traffic climbs from about 10 requests per second at midnight UTC, crosses 30 rps by 06:00, plateaus in the high thirties through the working day, peaks around 42 rps at 15:00, and falls back through the evening. Total for the day: roughly 2.4 million requests.

p50 sits flat at 15–16 ms all day — it does not track load, because the pod is 96% idle. p95 hovers around 180 ms and p99 around 380 ms; both drift up slightly during the plateau as the mix of cold-cache requests rises with new sessions.

Around fifty downstream calls time out over the course of the day, almost all to `reward-service` or `goblin-service`. Each one costs one widget on one user's screen, and nobody notices.

The ext-events queue takes about 500,000 messages, staying at a backlog of zero. Around 34,000 impression events arrive on the FIFO queue. Both DLQs stay empty. About 1,600 `user.reached_home_screen` events go to Kafka, and around 900 Firestore documents are written.

The pod uses about 4% of one core and 880 MB of RAM. It does not restart. All five monitors stay green.

### 13.11 What an incident looks like

**A dependency degrades** (the most likely incident, and the one the data supports). `goblin-service` p99 goes from 452 ms to 4 s. Canvas p50 does not move — the fan-out is parallel and goblin is not on every request's critical path. p95 climbs to 800 ms, then p99 pins to 5,000 ms as the OkHttp timeout fires. The **latency monitor pages at p95 > 500 ms sustained 15 minutes**. Downstream timeout count jumps from 50/day into the thousands. FX and pricing cards silently vanish from home screens. The error-rate monitor stays green, because a dropped widget is not an error.

**The pod dies.** Throughput goes to zero. The **throughput monitor pages after 10 minutes**, and the traffic-anomaly monitor fires into Slack sooner. With one replica there is no partial degradation: the home screen is gone for everyone until Kubernetes reschedules.

**A bad config activation.** Someone archives a component a live layout references. Every `/screens/query` for that layout throws `NOT_FOUND: Components not found: […]` → HTTP 500. The **error-rate monitor pages within 5 minutes** provided the affected layout carries at least 500 hits in the window and 1% of them fail — a layout serving a small cohort might not clear the floor. `CanvasServiceException` on `servlet.request` for `POST /api/v1/screens/query` appears in APM.

**A bad rule config.** Someone activates a `wrt_config` whose rule throws for every user. The widget disappears; nothing else changes. **No monitor fires.** Latency may even improve. The only detection is a human looking at the app, or `canvas.widget.skipped` on stage. This is the blind spot.

**The event pipeline breaks.** A registry row's `user_id_locator` is wrong. Every message for that event throws, retries once, and DLQs. **No monitor fires** — there is no DLQ alert. Cached attributes for that event stop being invalidated, so users see stale data until the TTL (5 s to 600 s). Detection today is manual: check the DLQ.


### 13.12 Performance & Metrics — changes since 2026-09-01

Added 2026-12-21. Compares `cffedd26` (first edition) with `master` @ `5a40fac1`.

| Change | Value | Status | Source |
|---|---|---|---|
| HTTP circuit breakers | 15 clients, `METRICS_ONLY` by default. TIME_BASED 60 s, 20 minimum calls, 50 % failures, 80 % slow (slow = 3 s), open 30 s | Confirmed | `724cb807`; `application.yml` `resilience4j.circuitbreaker.*`, `vance.circuit-breaker.breakers.*` |
| Redis breaker | COUNT_BASED 50, slow ≥ 300 ms at 80 %, open 30 s (was 5 min) | Confirmed | `1490769d`; `resilience4j.circuitbreaker.instances.redis` |
| Attribute cache writes | One pipelined `SET EX` batch, not one `SET` per value | Confirmed | `1490769d`; `AttributeCacheLayer.cacheResults` |
| Per-request attribute memo | A value is fetched at most once per screen request. Overlay attributes are fetched with phase 1 | Confirmed | `2f5944e4`; `RequestAttributeMemo.java` |
| Shared-skeleton race fixed | Per-user widgets stay in a local map, not on the cached skeleton | Confirmed | `f0bec7b8` (#411) |
| Navbar tag rules | One more WRT evaluation and user-data fetch per navbar call. 1 s timeout, fails open | Confirmed. Latency impact not measured | `d7efe803`; `NavbarTagResolver.java` |
| More request-path reads | A `widget_engagement_counters` read per capped rung (serial), Redis rung holds, `$once_per_session` stamps. With overlays on: an uncached `overlay_resolution` query, an engagement read and a Redis session-anchor read per screen | Confirmed in code. Latency impact inferred | `METRICS.md`; `OverlayResolver.java`, `OverlayCandidateNarrower.java` |
| SQS interceptor race | A java-commons bump fixes a race in `InterceptorChain` with poller-count 3 | Confirmed. The commit cites 57 `InterceptorChain.java:22` hits in prod London over 30 days | `0e7819b2` (#372) |
| Aurora failover handler | Evicts the Hikari pool at 0 s, 15 s and 30 s on a `DB_FAILOVER` event. Off by default (`.DB_FAILOVER_ENABLED:false`) | Confirmed | `19388358`; `DbFailoverDi.java` |
| Datastore | PostgreSQL (Aurora) replaces MySQL | Confirmed | #438 (`3d2278e4`) |
| APM agent | dd-java-agent removed | Confirmed | `af146454` (#414) |
| Virtual-thread metrics | `micrometer-java21` adds `jvm.threads.virtual.*`, including pinned threads | Confirmed | `d6e5815b`; `build.gradle` |
| New custom metrics | `canvas.overlay.{served,none,session_capped,cooldown_capped,candidate.error,resolution.error,interaction.received,session_guard.*.error}`, `canvas.navbar.tag.resolve`, `canvas.navbar.tag.intro`, `canvas.cooldown.rung_cap.{read,outcome}`, `canvas.rung_hold.outcome`, `canvas.session_once.outcome`, `canvas.session_anchor.read.error`, `canvas.promo_screen.live` | Confirmed | `git grep '"canvas\.'` |
| `canvas.widget.skipped` tags | The same tags at every call site: `phase` (`wrt` or `wuit`), `reason`, `wrt`. Before, mismatched tag sets made Prometheus drop series | Confirmed | `f98432a3`; `WidgetSkipCounter.java` |
| Dashboards, monitors, SLOs, load tests | No change. `canvas-dashboard.json` is unchanged. No load-test files | Confirmed | `git diff --stat` |

**Figures that are in the repo:** the navbar is fetched "about 6 a second on prod" (`NavbarTagResolver` Javadoc). A Redis read "takes ~1 ms" (`application.yml` comment).

**Not found in repo (fill in by hand):** every §13 figure on the current stack (rps, p50/p95/p99, error rates, SQS throughput, pod count, CPU, memory, restarts, dependency latencies). Overlay read-path latency and traffic. `/overlays/interactions` volume. Navbar tag latency and timeout rate. `/screens/promo/live` poll rate. canopy-service and midas latency. Breaker failure and slow rates. PostgreSQL query latency (replaces the MySQL ~0.9/2.1 ms). Pipelined Redis write latency. DB failover events. Pinned virtual threads. Memo hit rate (no metric exists).

---

## 14. Failure modes & resilience

### 14.1 Failure scenario matrix

> 🔄 **2026-12-21:** HTTP clients now have circuit breakers, but they run in `METRICS_ONLY` and do not block (§12.12). The Redis breaker opens for 30 s, not 5 min. Database failover now has an optional handler (`app.db-failover.*` evicts the Hikari pool on a `DB_FAILOVER` event, off by default). The database is PostgreSQL (Aurora), not MySQL.

| # | What fails | Blast radius | How it manifests to the user | Detection | Mitigation | Auto or manual |
|---|---|---|---|---|---|---|
| 1 | **The single pod dies** | 🔥 Total — every screen, navbar and promo | App shows blank/error home screen | Throughput-to-zero monitor (10 min); traffic-anomaly monitor (Slack, faster) | Kubernetes reschedules | Auto, but with a full outage window |
| 2 | **Deploy** | 🔥 Total, for the replacement duration | Same as #1 | Same monitors | Graceful shutdown drains in-flight for 30 s, then the pod is gone until the new one is ready **and warmed** | Auto, but there is no rolling headroom at 1 replica |
| 3 | **cohort-service down** | 🔥 Wide — every user resolves to zero cohorts | Everyone gets the `DEFAULT` layout. Personalised screens vanish; the app still works. | **None.** No error, no metric in prod, 200s throughout. | None automatic. The `DEFAULT` layout is the safety net. | Manual — someone has to notice |
| 4 | **A data service times out** (reward, goblin, app-server…) | One or more widgets on affected screens | Cards missing | `trace.okhttp.request.errors` in APM. `canvas.widget.skipped` on stage only. | 5 s timeout, 0 retries, widget dropped, screen still renders | Auto degradation |
| 5 | **A data service is slow but not timing out** | Latency on every screen that needs it | Slow home screen | p95 latency monitor pages at >500 ms sustained 15 min | **None** — no circuit breaker on HTTP clients | Manual |
| 6 | **MySQL down** | Total, after L1 caches expire | Screens work for up to 30 min (expire-after-write) then 500 | Error-rate monitor | L1 `refreshAfterWrite` serves stale on refresh failure; hard stop at `expireAfterWrite` (30 min) | Partial auto, then manual |
| 7 | **Redis down** | Degraded, not broken | Everything slower; every attribute becomes a live fetch. Impression dedupe fails → consumer NACKs → queue backs up. | p95 latency monitor; queue backlog (unmonitored) | Attribute cache fails open. Circuit breaker on the cache path (50% / 50 / 5 min). | Auto for reads; **not** for the impression consumer |
| 8 | **Queue backlog** | Cache staleness grows; impressions delayed | Users see stale card data for longer | **Unmonitored** — `approximate_number_of_messages_visible` has no alert | 3 pollers per queue; worst observed backlog 60.85 | Manual |
| 9 | **Poison message (`bad_config`)** | That event's invalidations stop | Stale data for the affected attributes | **Unmonitored** — DLQ has no alert | `maxReceiveCount = 2` → DLQ after one retry, so it does not block the queue | Manual |
| 10 | **Bad config activated (missing component)** | 🔥 Every screen using that layout 500s | Blank/error screen for an entire cohort | Error-rate monitor **if** the layout carries ≥500 hits/5 min | Re-activate the archived component, or fix the parent skeleton | Manual |
| 11 | **Bad rule config** (rule throws or hides everything) | One widget, or many | Card silently missing | **None in prod.** `canvas.widget.skipped` is stage-only. | Deactivate the `wrt_config` row, or turn off the config engine | Manual |
| 12 | **Bad WUIT config** (render throws) | One widget | Card silently missing | Same as #11 | Same | Manual |
| 13 | **Firestore unavailable** | Live refresh stops | Screens do not auto-update; a manual pull still works | Notifier ERROR logs (not in Datadog) | Listener failures are isolated per notifier; the eviction still happened | Auto degradation |
| 14 | **Kafka unavailable** | Analytics event lost | None | Nothing | try/catch in `HomeScreenEventCache` | Auto |
| 15 | **Parameter Store / Secrets Manager unavailable at boot** | Pod cannot start | Combined with #1: total outage | Pod not ready | None. Most placeholders have no default and an unresolvable placeholder fails context refresh. | Manual |
| 16 | **Thundering herd after a restart** | First requests are slow | Brief latency spike | p95 monitor | `L1CacheWarmer` loads all whole-table caches **before** the pod reports ready | Auto |
| 17 | **Cyclic `depends_on` in WRT configs** | Ordering guarantees lost for that screen | Dependent widgets may see peers as unresolved | ERROR log only | Falls back to unordered evaluation; request still succeeds | Auto degradation |
| 18 | **Commons library enum drift** | 🔥 Whole widget drops at render | Card missing | Same blind spot as #11 | A token the deployed pod's jar does not know throws at render | Manual |

### 14.2 The single-pod problem

> 🔥 This is the top resilience finding in the document.

`kubernetes.pods.running{kube_deployment:canvas-service,env:prod}` has a minimum, maximum and average of exactly **1** across every one of 168 samples in the last 7 days, and the pattern holds across the 140 4-hour samples of the last 30 days.

Consequences:

- **Every deploy is an outage** of the home screen for the pod-replacement window. There is no second replica to serve during the swap, and the new pod does not report ready until `L1CacheWarmer` finishes.
- **Any node eviction, drain, spot reclaim or OOM is an outage**, mitigated only by reschedule time.
- **Cross-pod L1 cache invalidation is dead code in prod.** The Redis pub/sub eviction machinery works, but with one subscriber it is invalidating the cache it just invalidated locally. It becomes load-bearing the moment you scale up.
- **There is no headroom for a traffic spike beyond one pod's capacity** — although at 4% CPU utilisation that ceiling is very far away.

The counter-argument, and it is a real one: `kubernetes.containers.restarts` has been **0 for 30 days**, and CPU sits at 0.7–7% of a 2-core limit. The pod is stable and enormously over-provisioned. Scaling to 2 replicas would cost almost nothing (the pod uses 880 MB of a 4 GiB limit) and would remove failure modes #1 and #2 from the table above.

> ❓ **Unverified:** whether the deployment has an HPA, and whether its min/max are pinned at 1 deliberately (e.g. because something in the service is not safe to run twice). Nothing in the codebase suggests a singleton constraint — there are no locks, no leader election, and the SQS consumers are designed for concurrent pollers. **Confirm before scaling.**

### 14.3 The wealth-service latency problem

`POST /wealth/v1/admin/ia/v1/query` measures p50 **480.63 ms**, p95 **1799.29 ms**, p99 **2333.58 ms** over 7 days — between 50× and 100× slower than the median dependency. It carries only 2,350 calls in that window (it serves `gold_portfolio`), so it does not dominate aggregate latency, but:

- The OkHttp timeout is **5 s**. A p99 of 2.33 s means this dependency is within about 2× of silently dropping the gold card.
- There is **no circuit breaker on HTTP clients**, so a further degradation adds latency to every screen containing a gold widget until the timeout fires.
- Every request that needs it pays at least ~480 ms at the median, and because `AttributesFetcher` bounds a batch by `max(source latency)`, wealth-service **sets the floor** for any screen that touches it.

Mitigations available today, in order of effort:
1. Make `gold_portfolio` non-critical in every WRT that declares it, so a timeout drops one card rather than delaying the screen. (Already the case? ❓ Unverified — check the `critical` flag on the requirement.)
2. Lower the timeout for this one client so it fails faster.
3. Add a Resilience4j circuit breaker on the client.
4. Push the fix upstream.

### 14.4 Degradation behaviour, ranked

Canvas degrades in this order as things get worse:

```mermaid
flowchart TD
    A["Everything healthy<br/>full personalised screen"] --> B["One data source slow/down<br/>widgets needing it disappear"]
    B --> C["Redis down<br/>every attribute a live fetch; latency up; impressions stop counting"]
    C --> D["cohort-service down<br/>everyone gets the DEFAULT layout"]
    D --> E["MySQL down, L1 still warm (<30 min)<br/>screens keep working from cache"]
    E --> F["MySQL down, L1 expired (>30 min)<br/>500 on every screen"]
    F --> G["Pod down<br/>total outage"]
```

**What to look at:** the first three steps are silent to monitoring. Only steps E→F and G produce an alert. That is the shape of the observability gap: Canvas fails gracefully, and graceful failure is invisible.

### 14.5 Resilience mechanisms that exist

> 🔄 **2026-12-21:** the config-engine kill switch is gone (#427). New mechanisms: 15 HTTP circuit breakers (metrics-only by default), the Aurora failover pool eviction (off by default), and WRT/WUIT delete protection (409 while in use). Empty beneficiary and prediction hosts no longer degrade softly: per the `application.yml` comments these URLs must be set, and in stg and prod an empty breaker URL stops startup.

| Mechanism | Where | What it protects |
|---|---|---|
| Fail-open attribute fetch | `AttributesFetcher` — never throws | One bad source cannot 500 a screen |
| Critical-attribute flag | `AttributeRequirement.critical` | Lets an author choose per-widget whether missing data means "hide" or "render with a null" |
| Widget-level try/catch | Phase 1 and Phase 2 loops | One broken widget cannot break the screen |
| Fail-open cooldown | `WidgetCooldownManager` catch-all → returns input unchanged | A Redis/MySQL blip cannot blank a screen |
| Fail-safe feature flag | `ConfigEngineFeatureFlagService.load()` → `defaultDisabled()` on any error | A flag read failure leaves the engine inert |
| Fail-open diaspora resolution | `DiasporaCountryResolver` catch → blank → default `IN` | A users-service outage does not break routing |
| Non-fatal cache warming | `L1CacheWarmer` — each cache warmed independently, failures logged and skipped | One unparseable config row cannot crash-loop the fleet. The Javadoc notes the recovery problem this avoids: the admin API that would deactivate the bad row is served by this same application. |
| Graceful shutdown | 30 s drain | In-flight requests complete on deploy |
| Circuit breaker (cache) | Resilience4j, 50%/50/5 min | Stops hammering a broken cache |
| Topological-sort fallback | `TopologicalSorter` cycle → unordered | A bad `depends_on` cannot fail a screen |
| Notifier isolation | `AttributesUpdateHandler` per-listener try/catch | Firestore failure does not block cache eviction |
| Dedupe rollback | `WidgetInteractionEventDispatcher` | A failed upsert cannot permanently swallow impressions |
| Empty-host defaults | `beneficiary-service`, `prediction-service` config blocks | A not-yet-provisioned env var degrades one attribute instead of preventing startup |

> 💡 **Why those two empty-host defaults are worth understanding.** Most `${.FOO}` placeholders in `application.yml` have **no default**, and an unresolvable placeholder fails Spring context refresh — i.e. the pod does not start. The comments on `beneficiary-service` and `prediction-service` spell out the deliberate exception: "an unresolvable placeholder fails context refresh, so shipping this before the env vars are provisioned would take the whole service down. Empty instead degrades one non-critical attribute." When you add a new client, decide which of those two behaviours you want, on purpose.

---

## 15. Operations & runbook

Written for someone paged at 3am who has never touched this service.

### 15.1 First five minutes

> 🔄 **2026-12-21:** the image carries no dd-java-agent since #414, so APM views (`trace.servlet.request.*`) may be empty. Before your first on-call, confirm where traces and metrics land now. The Dockerfile comment names Odigos.

1. **Open the dashboard**: https://app.datadoghq.eu/dashboard/h4n-t3u-kgr/canvas---application-performance — set `$env` to `prod`. **Only the trace-based widgets will have data.**
2. **Check the pod**: `kubectl -n <ns> get pods -l app=canvas-service` on `vance-core-prod-london-01-application-cluster`. There should be exactly **one**, `Running`, `1/1`.
3. **Check throughput**: `sum:trace.servlet.request.hits{service:canvas-service,env:prod}.as_rate()`. Normal for the hour is in [§13.2](#132-traffic-profile) — 10 rps at midnight UTC, 42 rps at 15:00.
4. **Check latency**: `p95:trace.servlet.request{service:canvas-service,env:prod}`. Normal is ~180 ms.
5. **Check dependencies**: `sum:trace.okhttp.request.errors{service:canvas-service,env:prod} by {resource_name}.as_count()`. Baseline is ~52/day total.
6. **Check the DLQs** — nothing alerts on these: `avg:aws.sqs.approximate_number_of_messages_visible{queuename:eventbus-canvas-ext-events-queue-prod-01-dlq}` and the `.fifo` one. Both should be 0.

### 15.2 Deploy and rollback

> 🔄 **Updated 2026-12-21:** only the EKS workflows remain: `deploy-canvas-service-eks-prod-london.yml` and `deploy-canvas-service-eks-stage-mumbai.yml` (shared-lib `build.yaml@main`, `java_version: "25"`). `canvas-prod.yml` (ECS) and `deploy-canvas-staging.yml` are deleted (#436). Every merge to `master` comes from `pre-prod`. Whether shared-lib runs tests, and the EKS rollback path, are defined outside this repo.

**Pipelines** (`.github/workflows/`):

| Workflow | Trigger | Target |
|---|---|---|
| `deploy-canvas-service-eks-prod-london.yml` | push to `master`, or manual | **EKS prod London** — the current path. Delegates to `Vance-Club/shared-lib/.github/workflows/build.yaml@main` with `service_name: canvas-service, organization: vance-core, environment: prod, index: 01, aws_region: eu-west-2, gradle_profile: prod` |
| `canvas-prod.yml` | push to `master`, or manual with a `triggered_by_user` input | **ECS prod London** — legacy. Builds the JAR (`./gradlew clean build -x test`), pushes to ECR `383313560245.dkr.ecr.eu-west-2.amazonaws.com/vance-core/prod/london/01/canvas-service`, deploys to ECS service `vance-core-prod-london-01-canvas-service-svc` on cluster `vance-core-prod-london-01-backend-cluster` |
| `deploy-canvas-service-eks-stage-mumbai.yml` | push to `sandbox` | EKS stage Mumbai |
| `deploy-canvas-staging.yml` | push to `sandbox` | ECS stage (legacy) |

> ⚠️ **Gotcha: two prod pipelines fire on every push to `master`.** Both `canvas-prod.yml` (ECS) and `deploy-canvas-service-eks-prod-london.yml` (EKS) are triggered by `push: branches: [master]`. Datadog shows the running service on **EKS** (`kube_cluster_name: vance-core-prod-london-01-application-cluster`, `kubernetes.pods.running` = 1), so the EKS pipeline is the live one. ❓ **Unverified** whether the ECS deploy still targets a live service, a scaled-to-zero one, or fails. Two of the five monitors are tagged `layer:datadog-apm-ecs`, which is a legacy tag. **Establish which pipeline is authoritative before your first deploy.**

> ⚠️ **`./gradlew clean build -x test` — tests are skipped in CI.** See [§18](#18-testing).

**Branch flow:** feature branch → PR into `sandbox` (deploys to stage) → PR `sandbox` → `master` (deploys to prod). Never PR directly to `master`.

**Rollback:** re-run the deploy workflow (`workflow_dispatch`) against the previous commit, or `kubectl rollout undo deployment/canvas-service -n <ns>`. There is no blue/green and no canary. **With one replica, a rollback is a second outage window.**

**Migration ordering:** DDL is manual and Flyway does not run ([§7.9](#79-migration-process)). Apply schema changes **before** deploying code that reads them, and make them backward-compatible so the currently-running pod keeps working.

### 15.3 Health, scaling, draining

| Task | How |
|---|---|
| Health check | `GET /canvas/actuator/health` (port 8069). `show-details: when-authorized`. |
| Readiness gate | `L1CacheWarmer` runs on `ApplicationReadyEvent` at `HIGHEST_PRECEDENCE`, before `ACCEPTING_TRAFFIC` is published — so readiness implies caches are warm. |
| Scale | `kubectl scale deployment/canvas-service --replicas=N`. See the [caveat in §14.2](#142-the-single-pod-problem): confirm there is no HPA fighting you, and confirm nothing requires a singleton. |
| Drain | `server.shutdown: graceful`, `spring.lifecycle.timeout-per-shutdown-phase: 30s`. A `SIGTERM` stops new requests and finishes in-flight ones for up to 30 s. |
| Skip cache warming | `.L1_CACHE_WARM_ON_STARTUP=false` in Parameter Store — falls back to lazy loading, no rollback needed. Use if a bad config row is making startup slow. |

### 15.4 Common operational tasks

> 🔄 **2026-12-21:** the config-engine whitelist tasks are obsolete (#427). To roll back a widget config, activate an older version. `DELETE /wrt-configs/{id}` returns 409 while the row is in use. Pass `?force=true` only when you mean it.

**Turn the config engine off for everyone (the big kill switch)**
```bash
BASE=https://<host>/canvas
# 1. Global off
curl -sS -X POST "$BASE/admin/api/v1/config-engine/disable-all"
# 2. Check who is still whitelisted — disable-all does NOT clear the whitelist
curl -sS "$BASE/admin/api/v1/config-engine" | jq '.whitelisted_user_ids'
# 3. Remove each one
curl -sS -X DELETE "$BASE/admin/api/v1/config-engine/whitelist/<userId>"
```
Read `documentation/guides/CONFIG_ENGINE_ROLLOUT.md` for the three kill tiers.

**Disable one widget everywhere**
```bash
curl -sS -X DELETE "$BASE/admin/api/v1/wrt-configs/wrt.<name>"       # archives all versions
# or, safer, roll back to a known-good version:
curl -sS "$BASE/admin/api/v1/wrt-configs/wrt.<name>/history" | jq '.[].id'
curl -sS -X POST "$BASE/admin/api/v1/wrt-configs/activate" -H 'content-type: application/json' \
  -d '{"id": <previousGoodId>}'
```

**Roll back a layout**
```bash
curl -sS "$BASE/admin/api/v1/components/layout.home" | jq          # what is live now
curl -sS -X POST "$BASE/admin/api/v1/components/activate" -H 'content-type: application/json' \
  -d '{"componentId":"layout.home","componentType":"LAYOUT","id":<previousGoodId>}'
```
> ⚠️ `componentType` is required on activate — omitting it fails.

**Stop a queue consumer**

Set `.EXTERNAL_EVENT_POLLING_ENABLED=false` (or `.WIDGET_INTERACTIONS_POLLING_ENABLED=false`) in Parameter Store at `/vance-core/prod/london/01/service/configs/canvas-service` and restart the pod. There is no runtime toggle.

**Redrive a DLQ**
```bash
aws sqs start-message-move-task --profile vance-prod --region eu-west-2 \
  --source-arn arn:aws:sqs:eu-west-2:<acct>:eventbus-canvas-ext-events-queue-prod-01-dlq
```
Safe — the pipeline is idempotent. Fix the offending `event_registry` row **first**, or it will DLQ again.

**Reset a widget's cooldown for one user**
```sql
DELETE FROM widget_engagement_counters
WHERE user_id = '<userId>' AND event_type = 'VIEW' AND tracking_key = 'wrt.<name>';
```
There is no admin endpoint. Drop the `user_id` predicate to reset for everyone.

**Force-refresh a user's cached attributes**

There is no admin endpoint for this either. Options: wait for the TTL (5 s – 600 s), delete the Redis keys directly (`DEL canvas:attr:{userId}:{attribute}`), or publish the relevant external event.

**Warm-check the prometheus endpoint** (mostly useful on stage)
```bash
BASE=https://vance-core-stage-mumbai-01-common-application-alb.internal.genorim.xyz
curl -s $BASE/canvas/actuator/prometheus | grep canvas_screen_generate_seconds_count
```

### 15.5 Investigating a specific stuck record, end to end

**"User X says their home screen is missing the FX card."**

1. **Reproduce it.** Render their screen exactly as the app does:
   ```bash
   curl -sS -X POST "$BASE/api/v1/screens/query" -H 'content-type: application/json' \
     -H "x-user-id: $USER" -H "x-country: GB" -H "x-diaspora-country: IN" \
     -H "x-app-platform: ANDROID" -H "x-app-version-name: 8.9.2" \
     -d '{"screen_name":"HOME"}' | jq '{cohort: .layout.cohort_id, ids: [.layout.items[].id]}'
   ```
   Note the `cohort_id` — that tells you which layout they got.
2. **Is the slot even in the layout?**
   ```bash
   curl -sS "$BASE/admin/api/v1/components/<layoutId>/resolved" | jq
   ```
   If `wrt.fx_rates_card` is not in the resolved tree, this is a skeleton problem, not a rule problem.
3. **Is the WRT active and gated?**
   ```bash
   curl -sS "$BASE/admin/api/v1/wrt-configs/wrt.fx_rates_card" | jq '{gate:.app_version_gate, cooldown:.cooldown, active:.is_active}'
   ```
   If there is a gate, resolve the boundary: `curl -sS "$BASE/admin/api/v1/app-version-boundaries/<IDENTIFIER>"` and compare against `x-app-version-name`.
4. **Is it cooldown-suppressed?**
   ```sql
   SELECT event_count, last_session_id, last_at
   FROM widget_engagement_counters
   WHERE user_id = '<userId>' AND event_type = 'VIEW' AND tracking_key = 'wrt.fx_rates_card';
   ```
   Suppressed iff `event_count >= max_views` **and** the caller's `x-session-id` differs from `last_session_id`. Re-run step 1 with a fresh `x-session-id` to confirm.
5. **Did an attribute fail?** Pull the attributes directly:
   ```bash
   curl -sS -X POST "$BASE/api/v1/attributes/query" -H 'content-type: application/json' \
     -H "x-user-id: $USER" -H "x-country: GB" \
     -d '["latest_fx_rate","fx_rates_historical_summary","rate_alerts_summary"]' | jq
   ```
   An attribute **missing from the response** errored.
6. **Did the rule hide it, or did rendering fail?** Only preview tells you the reason:
   ```bash
   curl -sS -X POST "$BASE/admin/api/v1/widgets/preview" -H 'content-type: application/json' \
     -d '{"wrt_id":"wrt.fx_rates_card", …}' | jq
   ```
   Look for a `WidgetSkip` reason: `CONFIG_NOT_FOUND`, `CRITICAL_ATTRIBUTE_MISSING`, `RENDER_FAILED`.
7. **Read the logs** (CloudWatch — confirm the group exists first, [§13.6](#136-logging-and-log-search)). Find the request by correlation id and look for `Widget resolution complete: N → M → K` and any `WRT … skipped` / `WUIT … threw` lines.
8. **Check the trace.** In APM, filter `service:canvas-service env:prod resource_name:"POST /api/v1/screens/query"` and inspect the `okhttp.request` children for a timeout.

> 💡 **Order matters.** Steps 2–4 are free and answer most cases. Steps 5–8 cost time. The most common causes, in order: version gate, cooldown, a dependency timeout, then an actual config bug.

### 15.6 Alert-by-alert response guide

#### `[prod] canvas-service APM error rate > 1% (min 5 errors)` — id 106241811, **pages**

**What it means in plain English:** more than one in a hundred requests is returning a 5xx (or otherwise erroring), and there have been at least 5 in the last five minutes. Given that the normal error rate is roughly 0.0002%, this is a 5,000× departure from baseline. Something is genuinely broken.

**What to do:**
1. Find the failing endpoint: APM, `service:canvas-service env:prod status:error`, group by `resource_name`.
2. If it is `POST /api/v1/screens/query` with `CanvasServiceException` → almost certainly a **config change**. Check what was activated recently (`GET /admin/api/v1/components/{id}/history` on the layouts in play) and roll it back ([§15.4](#154-common-operational-tasks)).
3. If it is `LAYOUT_RESOLUTION_NOT_FOUND` → a `layout_resolution` row was deactivated or a cohort stopped resolving. Check `GET /admin/api/v1/layout-resolutions/all`.
4. If it is `Components not found: […]` → a component was archived while a live layout referenced it. Re-activate it.
5. If it is a generic 500 → read the ERROR log for the stack trace (the response body is masked).
6. If the config engine was recently enabled or widened, **disable it** ([§15.4](#154-common-operational-tasks)) as the fastest revert.

#### `[prod] canvas-service APM latency p95 > 500ms (sustained)` — id 106241810, **pages**

**What it means:** the 95th-percentile response time has been above half a second for three consecutive five-minute windows. Normal is ~180 ms. One in twenty users is waiting more than half a second for their home screen.

**What to do:**
1. **Check p50 first.** If p50 is still ~16 ms, this is a *dependency*, not Canvas. If p50 has moved, it is the pod.
2. Dependency case: APM, `operation_name:okhttp.request`, group by `resource_name`, sort by p95. The usual suspects are `goblin-service` (baseline p95 207 ms) and `reward-service` (baseline p95 170 ms); `wealth-service` is always slow (baseline p95 1.8 s).
3. Escalate to the owning team. Canvas has **no circuit breaker on HTTP clients** — there is nothing to trip, and no config knob short of a deploy.
4. Emergency mitigation: deactivate the `wrt_config` rows for widgets that depend on the slow source. That removes the attribute from the fetch union entirely.
5. Pod case (p50 moved): check `kubernetes.cpu.usage.total` and `kubernetes.memory.working_set` against limits, and check for a recent deploy.

#### `[prod] canvas-service APM throughput dropped to zero` — id 111951564, **pages**

**What it means:** fewer than one request reached Canvas in ten minutes. Either the service is down, or nothing upstream is reaching it. **Canvas serves ~10 requests per second even at 03:00 UTC**, so this is never normal.

**What to do:**
1. `kubectl get pods -l app=canvas-service` — is the one pod there, and `Running`?
2. If not: `kubectl describe pod` for the reason (OOM, eviction, image pull, node drain), and `kubectl logs --previous`.
3. If the pod is healthy, the problem is upstream — check Kong and the ALB.
4. Cross-check: is this a Datadog agent problem rather than a service problem? If `kubernetes.*` metrics are still flowing but `trace.*` stopped, suspect the agent.
5. **There is no second replica.** Expect a user-visible outage for the whole duration.

#### `[prod] canvas-service error-rate anomaly` — id 116491991, Slack only

**What it means:** the error rate is unusual *for this time of week*, even if it has not crossed the 1% absolute threshold. Heads-up, not a page.

**What to do:** look, but do not wake anyone. Same investigation as the error-rate page, at a lower urgency. Most likely: a downstream partner having a bad afternoon, or an operator submitting invalid admin bodies.

#### `[prod] canvas-service traffic anomaly` — id 116487414, Slack only

**What it means:** throughput has dropped below its normal weekly pattern — possible silent failure or traffic collapse. This fires **before** the throughput-to-zero page and is the earlier warning.

**What to do:** compare against the hour-of-day table in [§13.2](#132-traffic-profile). If traffic is genuinely down, the cause is almost always upstream (Kong, an app release, a mobile rollout pause) rather than Canvas — Canvas does not shed load. Confirm the pod is healthy and then go ask the client team.

### 15.7 Useful queries

**Datadog metric queries**
```
sum:trace.servlet.request.hits{service:canvas-service,env:prod}.as_rate()
p50:trace.servlet.request{service:canvas-service,env:prod}
p95:trace.servlet.request{service:canvas-service,env:prod} by {resource_name}
sum:trace.servlet.request.errors{service:canvas-service,env:prod}.as_rate()
sum:trace.okhttp.request.errors{service:canvas-service,env:prod} by {resource_name}.as_count()
avg:aws.sqs.approximate_number_of_messages_visible{queuename:*canvas*} by {queuename}
avg:aws.sqs.approximate_age_of_oldest_message{queuename:*canvas*} by {queuename}
avg:kubernetes.memory.working_set{kube_deployment:canvas-service,env:prod}
avg:kubernetes.cpu.usage.total{kube_deployment:canvas-service,env:prod}
max:kubernetes.pods.running{kube_deployment:canvas-service,env:prod}
```

**Datadog APM searches**
```
service:canvas-service env:prod status:error
service:canvas-service env:prod operation_name:okhttp.request @duration:>1000000000
service:canvas-service env:prod resource_name:"POST /api/v1/screens/query" @duration:>1000000000
service:canvas-service env:prod operation_name:mysql.query
```

**Stage-only metric queries** (the application's own instrumentation)
```
sum:canvas_screen_generate_seconds_count{env:stage}.as_count()
sum:canvas_widget_skipped.count{env:stage} by {phase,reason}.as_rate()
sum:canvas_attribute_cache.count{env:stage} by {source,outcome}.as_rate()
sum:canvas_cooldown_suppressed.count{env:stage} by {tracking_key}.as_rate()
sum:canvas_sqs_event_outcome.count{env:stage} by {event,outcome}.as_rate()
avg:canvas_event_registry_active_events{env:stage}
```

**SQL**
```sql
-- What is live for a layout?
SELECT id, component_id, component_type, is_active, created_by, created_at
FROM component_skeletons WHERE component_id = 'layout.home' ORDER BY id DESC;

-- Which layouts serve a screen/corridor?
SELECT * FROM layout_resolution
WHERE screen_name='HOME' AND country='GB' AND diaspora_country='IN'
ORDER BY priority DESC, id ASC;

-- Cooldown state for a user
SELECT tracking_key, event_type, event_count, last_session_id, last_at
FROM widget_engagement_counters WHERE user_id = ? ORDER BY last_at DESC;

-- Which attributes does an event invalidate?
SELECT e.event_name, e.user_id_locator, a.attribute_name
FROM event_registry e JOIN event_attribute a ON a.event_name = e.event_name
WHERE e.is_active = 1 AND a.is_active = 1 ORDER BY 1,3;

-- Attributes with no cache policy scope (should be none)
SELECT attribute_name, source_id, cache_policy FROM attribute_registry WHERE is_active = 1;
```

---

## 16. Security, privacy & compliance

### 16.1 Authentication and authorisation

#### What's happening (plain English)

Canvas checks nothing. It trusts that whoever is calling it has already been authenticated by the gateway, and it trusts the `x-user-id` header to say who that is. There is no token, no signature, and no difference in treatment between a request from a real phone and a request from anything else that can reach the pod. The admin endpoints — the ones that can change every screen every user sees — have exactly the same (non-)protection as the public ones.

#### How it works in code

`config/SecurityConfig.java:23–36`, the entire security configuration:

```java
http
    .csrf(AbstractHttpConfigurer::disable)
    .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
    .authorizeHttpRequests(auth -> auth.requestMatchers("/**").permitAll())
    .httpBasic(AbstractHttpConfigurer::disable)
    .formLogin(AbstractHttpConfigurer::disable);
```

The class Javadoc: *"Authentication is handled at the application layer via context resolution. Modify authorizeHttpRequests() to add endpoint-specific security rules."* — an invitation that has not been taken up.

Identity binding is `ContextArgumentResolver` reading `@HeaderField` annotations. A missing required header is a 400, not a 401 — the only "authorisation" in the service is the presence of three header names.

`CanvasErrorTemplate` defines `UNAUTHORIZED`, `FORBIDDEN`, `UNAUTHORIZED_ADMIN_EXCEPTION`, `INVALID_ADMIN_TOKEN`, `TOKEN_EXPIRED` and `INVALID_CREDENTIALS`. **None of them are thrown anywhere in the codebase.** They are vestigial.

#### Why it's built this way

> 💡 **Why:** Kong terminates auth once for the whole estate and stamps identity headers derived from the JWT. Duplicating JWT validation in fourteen services was rejected as cost without benefit, and the network is closed — the ALB is internal (`*.internal.genorim.xyz`).

#### The consequences, stated plainly

> 🔥 **Anything that can reach the pod's port can:**
> - render any user's screen by supplying their `x-user-id` ([§8.1](#81-public-api-client-facing-via-kong));
> - read any user's attribute values directly — KYC status, transfer state, rewards balance, financial details — via `POST /api/v1/attributes/query` ([§10.11](#1011-flow-post-apiv1attributesquery--attribute-pass-through));
> - render **any layout** by id via the `layout_id` override, bypassing cohort and version targeting;
> - change every screen every user sees, via ~90 unauthenticated admin endpoints;
> - archive a component and 500 an entire screen;
> - enable the config engine for everyone;
> - call `POST /test/skeletons/load-test-layout`.
>
> The only control is network reachability.

### 16.2 PII inventory

| Where | Data | Protection | Retention |
|---|---|---|---|
| `widget_engagement_counters.user_id` | User identifier (opaque UUID) | Encryption at rest (RDS default) | **None — grows forever** |
| `widget_engagement_counters.last_session_id` | Session identifier | same | same |
| Redis `canvas:attr:{userId}:{attribute}` | **Cached attribute values** — includes `user_kycs`, `financial_details_info`, `user_details`, `aspora_cash_balance`, `active_transfer`, `gold_portfolio` | Encryption in transit/at rest per ElastiCache config ❓ Unverified | TTL 5 s – 600 s. Self-expiring. |
| Redis `dedupe:{userId}:{sessionId}:{key}:{type}` | User + session ids | same | 1,800 s TTL |
| Firestore `HOME_SCREEN_V3_UPDATED/{userId}` | **User id as the document id**, payload is a timestamp only | GCP IAM ❓ Unverified | **No expiry configured in Canvas** ❓ Unverified whether Firestore TTL is set |
| Kafka `user.reached_home_screen` | `userId`, `country`, `appPlatform`, `appVersionName` | Topic-level ❓ Unverified | Topic retention ❓ Unverified |
| Logs | `x-user-id` and every other header appear in the `Incoming Request` line; `authorization` is **masked** | CloudWatch retention ❓ Unverified | ❓ Unverified |
| Datadog APM | Span tags; `@peer.hostname`, resource names. ❓ Unverified whether user ids are attached as span tags | Datadog retention | Datadog default |

**Canvas stores no names, emails, phone numbers, addresses, document images or payment details.** It stores opaque identifiers and *caches* attribute values that other services own.

> ⚠️ **The `Incoming Request` log line dumps all headers inline**, including `x-user-id`, `x-device-id`, `x-session-id`, `x-country`. Only `authorization` is masked. If log retention is long, that is a per-user activity trail.

### 16.3 Encryption, secrets, audit

| Concern | Status |
|---|---|
| In transit — client → Kong | TLS, Kong-terminated |
| In transit — Kong → Canvas | ❓ Unverified. Internal ALB; the OpenMetrics scrape URL in the Dockerfile is plain `http://` |
| In transit — Canvas → dependencies | Hostnames are `*.internal.genorim.xyz`; scheme ❓ Unverified |
| At rest — MySQL | RDS-managed ❓ Unverified whether KMS encryption is on |
| At rest — Redis | ElastiCache-managed ❓ Unverified |
| Secrets | AWS Secrets Manager at `vance-core/prod/london/01/service/secrets/canvas-service`, loaded via `spring-cloud-aws-starter-secrets-manager`. Names only: `SQL_DB_USERNAME`, `SQL_DB_PASSWORD`, `FIREBASE_SERVICE_TOKEN`, and one `*_AUTH_TOKEN` per client (`VERIFICATION_SERVICE_AUTH_TOKEN`, `FX_SERVICE_AUTH_TOKEN`, `WORKFLOW_SERVICE_AUTH_TOKEN`, `GOBLIN_SERVICE_AUTH_TOKEN`, `BENEFICIARY_SERVICE_AUTH_TOKEN`, `APP_SERVER_AUTH_TOKEN`, `REWARD_SERVICE_AUTH_TOKEN`, `MINIPIT_AUTH_TOKEN`, `USERS_SERVICE_AUTH_TOKEN`, `WEALTH_SERVICE_AUTH_TOKEN`, `WORKFLOW_OP_AUTH_TOKEN`), plus `COHORT_SERVICE_CLIENT_ID` / `COHORT_SERVICE_ACCESS_TOKEN`. **No secret values appear in the repo.** |
| Non-secret config | AWS Parameter Store at `/vance-core/prod/london/01/service/configs/canvas-service` |
| Audit logging | Per-row `created_by` / `updated_by` / `created_at` / `updated_at` on every config table, plus append-only versioning on the four versioned registries. **There is no separate audit log and no record of *reads*.** The `created_by` value is whatever the caller supplied — it is not authenticated. |
| CI secrets | `PACKAGES_TOKEN`, `PACKAGES_USER` (GitHub Packages for the commons libraries), assumed IAM role `arn:aws:iam::383313560245:role/github-actions-role` |

### 16.4 The security rules a contributor must not break

1. **Never log a secret or a raw `authorization` header.** The masking in `RequestResponseLoggingFilter` is the only thing standing between the log and a bearer token.
2. **Never add an endpoint that takes a `userId` in the body or a query parameter.** Identity comes from `x-user-id` via the context resolver, and only from there. Anything else is a trivially-exploitable IDOR given `permitAll`.
3. **Never widen `SecurityConfig`.** It cannot get wider. If you *narrow* it — please do — start with `/admin/**` and `/test/**`.
4. **Never return an internal message on a 5xx.** `CanvasExceptionHandler` masks these; do not add a handler that bypasses it.
5. **Never put a secret in `application.yml`.** Secrets come from Secrets Manager; non-secret config from Parameter Store. The distinction in the YAML is the leading dot: `${.FOO}` is Parameter Store, `${FOO}` is Secrets Manager.
6. **Never add a foreign key or a cascade delete** — see [§7.8](#78-rules-for-a-safe-schema-change).
7. **Do not extend `TestSkeletonController`.** It should be removed, not grown.
8. **Do not add PII columns to `widget_engagement_counters`** — it has no retention policy.

### 16.5 Regulatory constraints

Canvas is a presentation layer for a regulated remittance business, but it is not itself in the regulated path: it moves no money, makes no KYC decision, and stores no transaction record. Its exposure is (a) the cached copies of regulated data in Redis, which self-expire within ten minutes, and (b) the unbounded `user_id` history in `widget_engagement_counters`.

> ❓ **Unverified:** whether Canvas is in scope for the company's GDPR erasure process. If a user requests deletion, `widget_engagement_counters` rows and Firestore documents keyed by their `userId` would need removing, and **there is no endpoint or job that does either**. This is a real gap worth raising with whoever owns data deletion.

---

## 17. Environments, config & deployment

### 17.1 Environment list

| Environment | Profile | Cluster / region | Parameter Store path | Secrets path |
|---|---|---|---|---|
| **local** | `local` | — | `application-local.yml` | — |
| **stage** | `stg` | `vance-core-stage-mumbai-01-application-cluster` (EKS, ap-south-1) | `/vance-core/stage/mumbai/01/eks/configs/canvas-service` | `vance-core/stage/mumbai/01/eks/secrets/canvas-service` |
| **prod** | `prod` | `vance-core-prod-london-01-application-cluster` (EKS, eu-west-2) | `/vance-core/prod/london/01/service/configs/canvas-service` | `vance-core/prod/london/01/service/secrets/canvas-service` |

Note the asymmetry: stage's paths contain `/eks/`, prod's contain `/service/`. That is a real difference, not a typo — check the right path when comparing config.

Both non-local profiles import config the same way:
```yaml
spring:
  config:
    import:
      - "optional:aws-parameterstore:${service.parameter-store-path}"
      - "optional:aws-secretsmanager:${service.secret-name}"
```

> ⚠️ **`optional:` means a missing Parameter Store path does not fail startup — but a missing *key* still does**, because most placeholders have no default. The failure surfaces as an unresolvable-placeholder context-refresh error, not a clear "config missing" message.

### 17.2 Stage vs prod differences

Everything in `application-stg.yml` beyond the config import:

| Setting | Stage | Prod |
|---|---|---|
| `logging.level.com.aspora.api.canvas` | **DEBUG** | INFO (root default) |
| `canvas.rate-intelligence.rollout-percentage` | **100** | `.RATE_INTELLIGENCE_ROLLOUT_PERCENTAGE`, base default **0** |
| `canvas.rate-prediction.rollout-by-country.AE` | **100** | `.RATE_PREDICTION_ROLLOUT_AE`, base default **0** |
| `canvas.rate-prediction.rollout-by-country.GB` | **100** | `.RATE_PREDICTION_ROLLOUT_GB`, base default **0** |
| Custom metrics in Datadog | **yes** | **no** ([§13.1](#131-the-single-most-important-fact-about-canvas-telemetry)) |
| APM traces in Datadog | ❓ not checked | yes |

Everything else — timeouts, pool sizes, cache TTLs, queue poller counts — comes from the shared `application.yml` and per-environment Parameter Store values.

> ⚠️ **Gotcha:** the actual prod rollout percentages are in Parameter Store, not in the repo. The `0` defaults you see in `application.yml` are only what applies when the key is absent. Read the real value with `aws ssm get-parameters-by-path --profile vance-prod --region eu-west-2 --path /vance-core/prod/london/01/service/configs/canvas-service`.

### 17.3 Configuration reference

> 🔄 **2026-12-21:** the database keys are `.POSTGRES_DB_HOST`, `.POSTGRES_DB_NAME`, `POSTGRES_DB_USERNAME` and `POSTGRES_DB_PASSWORD`. The pool keys keep the `.SQL_DB_*` names. `RATE_PREDICTION_ROLLOUT_<CC>` is replaced by `.RATE_PREDICTION_ENABLED_<CC>`. New keys: `.OVERLAY_ENABLED`, `.NAVBAR_TAG_TIMEOUT`, `.DB_FAILOVER_ENABLED`, `.DB_FAILOVER_CLUSTER_ID`, `.FEATURELAB_SERVICE_URL`, `FEATURELAB_SERVICE_TOKEN`, `clients.canopy-service.*`, `clients.midas.*` and `vance.circuit-breaker.breakers.*`. The old `circuit-breaker.cache.*` keys are gone.

`${.FOO}` = AWS Parameter Store. `${FOO}` = AWS Secrets Manager. Defaults shown after `:`.

**Server and runtime**

| Key | Default | Meaning | Blast radius of changing it |
|---|---|---|---|
| `server.port` | 8069 | HTTP port | Breaks probes and the OpenMetrics scrape URL |
| `server.servlet.context-path` | `/canvas` | Path prefix | **Breaks every client and every admin script** |
| `.TOMCAT_THREADS_MAX` | 200 | Tomcat max threads | Low impact — virtual threads carry the work |
| `.TOMCAT_THREADS_MIN_SPARE` | 10 | | Low |
| `.TOMCAT_MAX_CONNECTIONS` | 8192 | | Connection ceiling |
| `.TOMCAT_ACCEPT_COUNT` | 200 | Accept backlog | Queue depth before refusal |
| `.TOMCAT_CONNECTION_TIMEOUT` | 10000 ms | | |
| `MAX_RAM_PERCENTAGE` (Docker arg) | 50.0 | JVM heap as % of container | Too high → OOM kill; too low → GC pressure |
| `MAX_GC_PAUSE_MS` (Docker arg) | 100 | G1 pause target | Latency tail |
| `PROFILE` (Docker arg) | — | `--spring.profiles.active` | Wrong profile → wrong Parameter Store path → pod will not start |

**Datastores**

| Key | Default | Meaning | Blast radius |
|---|---|---|---|
| `.SQL_DB_HOST`, `.SQL_DB_NAME` | none | MySQL endpoint | Pod will not start |
| `SQL_DB_USERNAME`, `SQL_DB_PASSWORD` | none (secret) | Credentials | Pod will not start |
| `.SQL_DB_MIN_POOL_SIZE` / `.SQL_DB_MAX_POOL_SIZE` | 5 / 30 | Hikari pool | Too low → contention under a cold-cache burst |
| `.SQL_DB_CONNECTION_TIMEOUT` | 5000 ms | | Slow failure vs fast failure |
| `.SQL_DB_MAX_LIFE_TIME` | 1,800,000 ms | | Connection churn |
| `.REDIS_HOST`, `.REDIS_PORT` | none | Redis endpoint | Pod will not start |
| `.REDIS_TIMEOUT`, `.REDIS_CONNECT_TIMEOUT` | 500 ms | Command / connect timeout | Raising it puts Redis latency on the request path |
| `.REDIS_POOL_MAX_ACTIVE` / `MAX_IDLE` / `MIN_IDLE` / `MAX_WAIT` | 20 / 10 / 2 / 1500 ms | Lettuce pool | Contention under load |

**HTTP clients** — every `clients.<name>` block takes `.{NAME}_HOST`, `.{NAME}_PATH_PREFIX` and `{NAME}_AUTH_TOKEN`. Shared defaults:

| Key | Default | Blast radius |
|---|---|---|
| `clients.okhttp.default-config.timeout.{connect,read,write}-timeout-seconds` | 5 | **High** — this is the only thing bounding a slow dependency |
| `…call-timeout-seconds` | 0 (off) | Total call ceiling |
| `…pool.max-idle-connections` | 50 | Connection reuse |
| `…pool.keep-alive-duration-minutes` | 3 | |
| `…retry.retry-attempts` | **0** | Raising it multiplies load on a struggling dependency |
| `…retry.retry-on-connection-failure` | true | |

Clients with **empty defaults on purpose** (so a missing key degrades one attribute instead of preventing startup): `beneficiary-service` (`host`, `auth-token`, `path-prefix`) and `prediction-service` (`host`, `path-prefix`). Every other client has no default.

**Queues, events, Firebase**

| Key | Default | Blast radius |
|---|---|---|
| `.EXTERNAL_EVENT_CONSUMER_QUEUE_URL` | none | Pod will not start |
| `.EXTERNAL_EVENT_POLLING_ENABLED` | true | **Kill switch** for the invalidation consumer |
| `.EXTERNAL_EVENT_POLLER_COUNT` | 3 | Consumer throughput |
| `.WIDGET_INTERACTIONS_QUEUE_URL` | none | Pod will not start |
| `.WIDGET_INTERACTIONS_POLLING_ENABLED` | true | **Kill switch** for the impression consumer |
| `.WIDGET_INTERACTIONS_POLLER_COUNT` | 3 | |
| `.SQS_REGION` | none | |
| `.EVENTBUS_DEFAULT_TOPIC` | none | Kafka topic |
| `.KAFKA_BOOTSTRAP_SERVERS` | none | |
| `FIREBASE_SERVICE_TOKEN` | none (secret) | Live refresh stops |

**Canvas-specific**

| Key | Default | Blast radius |
|---|---|---|
| `.L1_CACHE_WARM_ON_STARTUP` | true | false → lazy loading; slower first requests, faster startup |
| `canvas.l1-cache.caches.*.refresh-after-write-minutes` | 5 | How stale config can be |
| `canvas.l1-cache.caches.*.expire-after-write-minutes` | 30 | **How long Canvas survives a MySQL outage** |
| `canvas.l1-cache.caches.Canvas_wuitConfig.maximum-size` | 2000 | Memory vs miss rate |
| `.RATE_INTELLIGENCE_ROLLOUT_PERCENTAGE` | 0 (100 on stage) | FX card + Live Rates pill visibility |
| `.RATE_INTELLIGENCE_USER_IDS` | empty | Comma-separated allow-list bypassing the percentage |
| `.PRE_KYC_STEPPER_ROLLOUT_AE` | 50 | Pre-KYC stepper in the UAE |
| `.RATE_PREDICTION_ROLLOUT_AE` / `_GB` | 0 (100 on stage) | Prediction contest card |
| `.RATE_PREDICTION_REG_ENDING_THRESHOLD` | `150m` | Contest registration cutoff |
| `canvas.total-transferred-today.currencies.*` | INR 750M–1.5B, PHP 5M–12M | Drives the simulated "transferred today" figure. **PHP is marked `TODO: replace with business-provided AE→PH daily figures before deploy.`** |
| `canvas.promo.targets.*` | NRI_BANKING→`nri_interstitial`/`ACCOUNTS`, GOLD→`gold_interstitial`/`GOLD` | Promo routing |
| `circuit-breaker.cache.*` | 50 / 50 / 5m / 3 | Cache circuit breaker |
| `caches.cache-list` | `FeatureFlag` 10m, `LongLiveGenericCache` 60m, `ShortLiveGenericCache` 5m, `Canvas_homeScreenEvent` 5m | Spring cache TTLs |

### 17.4 CI/CD pipeline

> 🔄 **Updated 2026-12-21:** only the two EKS workflows remain (#436). The ECS pipeline and the `-x test` step below are gone. The image uses `golden-base-images/java-runtime:25` and builds with `java_version: "25"`.

```mermaid
flowchart LR
    A["feature branch"] -->|PR| B["sandbox"]
    B -->|push| C1["deploy-canvas-service-eks-stage-mumbai.yml"]
    B -->|push| C2["deploy-canvas-staging.yml (legacy ECS)"]
    C1 --> D["EKS stage Mumbai<br/>ap-south-1"]
    C2 --> D2["ECS stage (legacy)"]
    B -->|PR| E["master"]
    E -->|push| F1["deploy-canvas-service-eks-prod-london.yml<br/>-> shared-lib build.yaml@main"]
    E -->|push| F2["canvas-prod.yml (legacy ECS)"]
    F1 --> G["EKS prod London<br/>eu-west-2<br/>1 pod"]
    F2 --> G2["ECS prod<br/>vance-core-prod-london-01-canvas-service-svc"]

    subgraph steps["canvas-prod.yml steps"]
      S1["checkout"] --> S2["assume arn:aws:iam::383313560245:role/github-actions-role"]
      S2 --> S3["ECR login"] --> S4["JDK 21 temurin"] --> S5["cache ~/.gradle/caches"]
      S5 --> S6["./gradlew clean build -x test"] --> S7["docker build --build-arg PROFILE=prod"]
      S7 --> S8["push to ECR :{github.sha}"] --> S9["deploy to ECS"]
    end
```

**What to look at:** two arrows leave `master` and two leave `sandbox`. Both prod workflows trigger on the same push. Datadog says the live runtime is EKS. See the gotcha in [§15.2](#152-deploy-and-rollback).

| Property | Value |
|---|---|
| Runner | `[self-hosted, aws]` |
| Image tag | `${{ github.sha }}` |
| ECR (prod) | `383313560245.dkr.ecr.eu-west-2.amazonaws.com/vance-core/prod/london/01/canvas-service` |
| IAM role | `arn:aws:iam::383313560245:role/github-actions-role` (OIDC, `id-token: write`) |
| Build command | `./gradlew clean build -x test` — **tests skipped** |
| GitHub Environment gate | `environment: prod` on the ECS job — may carry a required-reviewer rule ❓ Unverified |
| Release cadence | Every merge to `master`. ❓ Unverified how often that is in practice. |

### 17.5 Building and running locally

> 🔄 **2026-12-21:** build and run with JDK 25. A local database must be PostgreSQL now.

```bash
./gradlew build          # compile + test
./gradlew test           # tests only
./gradlew bootRun        # run with the default profile
```

Gradle needs credentials for the two private GitHub Packages repositories (`vance-club/java-commons`, `vance-club/vance-commons`):

```bash
export PACKAGES_USER=<github-username>
export PACKAGES_TOKEN=<github-pat-with-read:packages>
# or in ~/.gradle/gradle.properties:  gpr.user=…  gpr.key=…
```

Dependency versions are pinned in `build.gradle`: `javaCommonsVersion = '3.3.16'`, `vanceCommonsVersion = '2.8.6'`.

> ⚠️ **Cross-repo gotcha:** a new IA attribute must be published in `vance-commons` **before** Canvas can build against it, and the pinned version here must be bumped. A commons enum constant the deployed pod's jar does not know throws at render and drops the whole widget — so a config referencing a new token must not go live before the Canvas deploy that carries the new jar. Push ≠ deploy: probe the running pod, do not trust the merge.

---

## 18. Testing

### 18.1 Layout

218 test files under `src/test/java`, mirroring the main package structure. Notable clusters:

| Area | Coverage |
|---|---|
| `engine/` | The config DSL: `resolver/`, `transform/impl/`, `semantictype/`, `validation/`, `context/` — the most heavily tested area, appropriately, since it is an interpreter |
| `widget_generators/` | ~40 packages, one per widget family, with `rule/`, `template/` and `helpers/` tests |
| `widget_engagement/` | Controller, cooldown, handler, service, validation |
| `attribute_fetcher/` | Sources, cache, invalidation |
| `assembler/`, `navbar/`, `promo/`, `service/`, `server/sqs/`, `server/cache/l1/` | Present |
| `config_model/wrt`, `config_model/wuit` | Config body model tests |

Test resources: `src/test/resources/aspora_rewards_config/{registry/attributes, shared, wrt, wuit}` — real config bodies used as fixtures — and `src/test/resources/validation/`.

Framework: JUnit 5 (`useJUnitPlatform()`), Mockito and AssertJ via `spring-boot-starter-test`, plus `spring-security-test`.

### 18.2 Running tests

```bash
./gradlew test                                             # everything
./gradlew test --tests '*WidgetRuleTemplateResolverTest'   # one class
./gradlew test --tests 'com.aspora.api.canvas.engine.*'    # one package
```

> ⚠️ **CI does not run tests.** Both prod workflows build with `./gradlew clean build -x test`. Tests are a local and PR-review gate only. Whatever the local suite says is the only signal you get before production.

### 18.3 Known state of the suite

> ⚠️ There is a known baseline of pre-existing failures in this suite (recorded during earlier work as 36 failures, all pre-existing and unrelated to the change under test, with one test requiring an untracked local file). **Establish your own baseline before you start**: run `./gradlew test` on a clean checkout of `master`, record what fails, and compare against that — not against zero.

### 18.4 Running locally with dependency stubs

There is **no docker-compose, no testcontainers dependency, and no seed script** in the repo. To run `bootRun` you need a reachable MySQL, a reachable Redis, and either reachable upstream services or acceptance that every attribute will error (which is a legitimate way to test the fail-open paths — you get a screen skeleton with no widgets).

The practical local loop is:
1. `./gradlew test` for unit-level work.
2. Deploy to stage (push to `sandbox`) for anything touching the full flow.
3. Use `POST /admin/api/v1/widgets/preview` on stage to render a widget without a real user.

### 18.5 What is well covered and what is not

| Well covered | Thin or absent |
|---|---|
| The config DSL engine — operators, operands, transformers, semantic types, validation | End-to-end HTTP tests. There are controller tests but no full-flow integration test. |
| Individual WRT rule logic | Cross-widget interactions and `depends_on` ordering at realistic scale |
| Cooldown: manager, dedupe, dispatcher, handlers, validation | The SQS consumer loops themselves (`ExternalEventsConsumer`, `WidgetInteractionConsumer` are thin, but the poller integration is untested) |
| Attribute cache key generation and policy resolution | The parallel fetch path under partial failure |
| Component tree assembly and validation | Render-path calculation across header/footer/decorative-widget interactions |
| Config model serialisation | Schema drift between stage and prod (nothing can test this) |

**Blind spots worth knowing about:**

> ⚠️ Offline tests build from tracked JSON fixtures, not from live config rows. A render test passing tells you the code renders that fixture correctly — it tells you **nothing** about whether the row currently active in stage or prod matches. The two can and do diverge.

> ⚠️ A test fixture that invents producer fields will pass forever. Nothing in the suite proves that a fixture's shape matches what the upstream service actually returns, so a dead attribute path can stay green indefinitely.

> ⚠️ Preview output is not a valid oracle for the assembled tree, and vice versa. They differ in render paths, gating and cooldown.

### 18.6 How to test a change to each major flow

| Change | How to test |
|---|---|
| A Java WRT rule | Unit test the rule with a `WidgetGenerationRequest` carrying stub attributes; assert the returned WUIT id (or `null`) |
| A Java WUIT template | Unit test `generate()`; assert on the built widget's fields |
| A config WRT/WUIT | `POST /admin/api/v1/widgets/preview` on stage with sample attributes, then verify against a real render with `POST /api/v1/screens/query` using a real stage user |
| A skeleton change | `GET /admin/api/v1/components/{id}/resolved` to confirm the tree, then render the screen |
| A layout resolution | Render with each targeted cohort's user and assert `layout.cohort_id` |
| An attribute registration | `POST /api/v1/attributes/query` with just that attribute name; if it is absent from the response, it errored |
| Version gating | Render twice with `x-app-version-name` on either side of the boundary and diff. **Verify twice** — probes issued immediately after a boundary `PUT` can fail open on every version while caches settle. |
| A cooldown | Render with the same `x-session-id` repeatedly (should not suppress), then with a new one (should suppress once the cap is reached) |
| An event registration | Publish the event onto the stage queue, then confirm the Redis key is gone and a Firestore document was written |
| A cache policy change | `POST /api/v1/attributes/query` twice in quick succession and compare against the TTL |

> 💡 **The negative control.** For any config-gated behaviour, drop the `config` key from your preview request and re-issue the same call. That exercises the **stored row** rather than your supplied body, and is the only way to prove the row itself is correct rather than your test payload.

> ⚠️ **A synthetic user proves nothing about a gate.** A freshly-created test user is eligible for nothing, so a widget filters out whether the gate works or not. Use a real user who is genuinely on the right side of the boundary.


---

## 19. Known issues, tech debt & gotchas

The honest list. Ordered roughly by how much they should worry you.

### 19.1 The things that would keep me up

| # | Issue | Why it matters | Evidence |
|---|---|---|---|
| 1 | **One production pod.** | Every deploy is an outage. Any eviction is an outage. No rolling headroom. | `kubernetes.pods.running{kube_deployment:canvas-service,env:prod}` min=max=1 across 168/168 samples, 7d |
| 2 | **No production metrics.** Every `canvas_*` metric exists in code and on stage; **none** reach prod Datadog. | Widget drops, cache misses, cooldown suppressions, event-registry outcomes are all invisible in prod. A screen that renders zero widgets is indistinguishable from a healthy one. | `sum:canvas_screen_generate_seconds_count{env:prod}` → no series; `{*} by {env}` → `env:stage` only |
| 3 | **No production logs in Datadog.** | Debugging depends on CloudWatch, and the documented stage log group **does not exist**; prod is unconfirmed. | `search_datadog_logs service:canvas-service` 7d → 0 results; `documentation/guides/CLOUDWATCH_LOG_SEARCH.md` warning box |
| 4 | **`SecurityConfig` is `permitAll` on `/**`**, including ~90 admin endpoints, an unauthenticated per-user attribute read, and a client-supplied layout override. | Anything with network reach can read any user's financial attributes and rewrite every screen. | `config/SecurityConfig.java:30` |
| 5 | ✅ *Fixed in 2026-12 (`c535baed`): stg and local only.* **`POST /api/v1/attributes/query`** returns any user's raw attribute values for a caller-supplied `x-user-id`, with no validation and no allow-list. | Direct PII read. Unused in prod (0 sampled hits/7d), so removing it is cheap. | `controller/AttributeSourceController.java` |
| 6 | **`layout_id` override on the public screen endpoint** bypasses cohort and version targeting. Marked `// todo -> temp for testing`. | Any caller can render any layout. | `dto/request/ScreenContextRequest.java`; `LayoutResolver.java:66` |
| 7 | ✅ *Fixed in 2026-12 (`7c98fee7`): deleted.* **`TestSkeletonController` is mapped in production** at `/test/skeletons/**` with a `POST /load-test-layout`, no profile guard. | Unauthenticated write-ish surface. 0 sampled prod hits. | `controller/TestSkeletonController.java` |
| 8 | **No DLQ alert.** The only production detector for a `bad_config` event is someone looking at the queue. | Silent staleness. | Monitor inventory in [§13.8](#138-monitors-and-slos) |
| 9 | ✅ *Fixed in 2026-12 (#436): only EKS remains.* **Two prod deploy pipelines fire on every push to `master`** (ECS + EKS). | Unclear which is authoritative; a rollback might target the wrong one. | `.github/workflows/canvas-prod.yml` and `…-eks-prod-london.yml`, both `push: branches: [master]` |
| 10 | 🔄 *2026-12: the `-x test` workflows are deleted. Whether shared-lib `build.yaml` runs tests is not in this repo.* **CI skips tests** (`./gradlew clean build -x test`). | Nothing between a merge and production but review. | both prod workflows |

### 19.2 Data-layer landmines

> 🔄 **2026-12-21:** V021 adds `priority` to the unique keys: `uq_layout_screen_country_diaspora_cohort_priority` and `uq_navbar_cohort_country_diaspora_priority`. The database is now PostgreSQL. The Flyway files in `db/migration` (V002–V025) are still in MySQL syntax, and the PostgreSQL DDL is not in the repo. The `feature_flag` table has no code reader.

| Issue | Detail |
|---|---|
| **Flyway does not run.** | `db/migration/*.sql` are audit artifacts. DDL is applied by hand, so stage and prod schemas can drift silently and nothing detects it. Stated in the header of `V011`/`V012`/`V013`. |
| **No foreign keys anywhere.** | Every relationship in the ERDs is a soft reference. Most dangling references are caught at write time by a validator; some are not. |
| **`DELETE /admin/api/v1/components/{id}` orphans a live layout.** | Returns 200, blanks the screen, and the next render is a 500 for the whole layout — not a degraded region. |
| **`GET /{componentId}/usages` returns `[]` for any WRT id and fails open.** | Empty ≠ unused. It cannot be used as a pre-flight before a delete. |
| **`GET /search` on the config endpoints ignores its parameters.** | A filtered search silently returns everything. |
| **`asset_registry` and `app_version_boundary` have no history and no delete.** | Create overwrites. Re-pathing an asset changes it for every config that references it, with no undo. |
| **JSON columns are opaque to MySQL.** | Renaming a Java field that maps into `skeleton`, `rule_config`, `template_config`, `definition`, `cache_policy` or `ui` silently nulls that field for every existing row. Nothing errors. |
| **`widget_engagement_counters` has no retention policy.** | Grows with users × tracked widgets × event types, forever. No archival, no metric on its size. |
| **`SUPPRESSED` cooldown state is effectively permanent.** | Once suppressed, the widget is never rendered, so no impression is reported, so the counter never advances. Resetting needs a manual `DELETE`. |
| **`config` GET drops stored nulls asymmetrically.** | `rule_config` serialises `NON_NULL`; `template_config` does not. A `GET` → edit → `POST` round-trip on a WRT silently drops null fields. |
| **A WRT `POST` that omits `app_version_gate` or `cooldown` loses them.** | There is no merge-with-previous. Always send the full envelope. |
| **`layout_resolution.cohort_name` is in the unique key.** | Re-targeting is create + retire, not `PUT`. |

### 19.3 Engine and config gotchas

Most of these are documented in `documentation/reference/engine/`, which is worth reading before authoring anything.

| Gotcha | Detail |
|---|---|
| `RANGE` mode on a WRT `app_version_gate` is **unusable**. | `documentation/reference/engine/envelope.md` |
| A `null` transformer result interpolates the literal string `"null"` into user copy. | Inline `{{ }}` is not the same as a pointer read. |
| `EXISTS` passes an explicit zero. | Wrong guard for any number you render — use `GT 0`. |
| An `ARRAY` attribute probed with `{{ }}` renders as an empty string. | Probe with `CONTAINS`. |
| `BigDecimal` scale is lost through literals: stored `0.20` ships as `0.2`. | Numeric slots that need scale must be transformer-fed. |
| `depends_on` is validated at create time only. | An unknown peer fails the write; layout order is the wrong seed order. |
| Cohort gates are an **attribute** (`CONTAINS` over `active_cohorts`), not a root namespace. | And `active_cohorts` is **not** the same set as the cohorts layout resolution used. |
| Transformer arguments are operands. | Every arg resolves through `OperandResolver`, so `map`/`equals` can be `$bind`. |
| Adding a transformer touches 4 places, 2 of which are hand-maintained and uncompiled. | See `documentation/concepts/` and the transformer checklist. |
| `ctx/*` has five keys including `country_code` and `diaspora_country_code`. | The Javadoc says otherwise. |
| Preview skips the asset-token check that save performs. | A green preview does **not** prove the image resolved. |
| `screen_name` is a throwing enum, and the wire format is kebab-case. | A placeholder value stores fine, then drops the widget at every render. `documentation/CONTRACT.md` §1.1 has been wrong about the case. |
| Actions serialise with `redirect_type`, not `action_type`. | |
| A pill slot is drawn encircled by the client regardless of payload. | And `TextWithBgBlock` has no alignment field. |
| A commons enum the deployed pod's jar does not know **drops the whole widget** at render. | Push ≠ deploy. Probe the running pod. |
| The currency formatter strips trailing zeros — £42.50 → "£42.5". | Wrong for any 2dp money list. The commons `Currency` enum also has gaps (no `SEK`). |

### 19.4 Code-level smells

| Smell | Where | Impact |
|---|---|---|
| `CanvasErrorTemplate` mutates enum state | `exception/CanvasErrorTemplate.java:67–75` | `setMessage`/`updateTemplate` permanently rewrite the shared template. Use `toException(customMessage)`. |
| Javadoc says `x-app-version`, annotation says `x-app-version-name` | `common/context/SecureUserDeviceRichContext.java:22 vs :53` | The single most common cause of "version gating doesn't work" |
| `WidgetRefreshRequest` has no validation and no size cap | `dto/request/WidgetRefreshRequest.java` | An unbounded id list fans out across every attribute source on the request thread |
| Two Java fields collide on the JSON key `footer_items` | Contract level | Documented; be careful when adding fields near it |
| `@Cacheable` on a `void` method | `events/HomeScreenEventCache.java` | Works, but unusual. Do not copy the pattern without understanding it. |
| Dedupe TTL documented as 24 h, implemented as 30 min | `METRICS.md` vs `WidgetInteractionDedupe.java:32` | The code is right |
| `documentation/SERVICE_DOCUMENTATION.md` says "ECS (ap-south-1)" | Prod is EKS, eu-west-2 | The doc predates the migration |
| Monitors tagged `layer:datadog-apm-ecs` | Prod is EKS | Legacy tag |
| CloudWatch log-group pattern still says `/ecs/` | Prod is EKS | Same |
| `canvas.total-transferred-today.currencies.PHP` carries a `TODO` | `application.yml` | "replace with business-provided AE→PH daily figures before deploy" — it is deployed |
| Hour-of-day breakpoints with no stated timezone | `application.yml` `total-transferred-today` | Users span GB/AE/IN/PH |

### 19.5 Deliberate strangler patterns (do not "fix" these)

Three legacy legs are being retired incrementally, each with an explicit exit metric. **Do not delete the legacy leg until its metric reaches zero.**

| Legacy component | Replaced by | Exit signal |
|---|---|---|
| `LegacyAttributeSourceProvider` | `attribute_registry.source_id` | `canvas.attribute.source.resolution{outcome=legacy}` → 0 |
| `LegacyCachePolicyProvider` | `attribute_registry.cache_policy` | `canvas.attribute.cache_policy.resolution{outcome=legacy}` → 0. **As of 2026-07-28, 15 of 42 attributes still resolve `legacy`** (recorded in the class Javadoc). |
| `LegacyEventMappingSource` | `event_registry` + `event_attribute` | `canvas.event.mapping.resolution{outcome=legacy}` → 0 |

> ⚠️ All three exit metrics are **stage-only** ([§13.1](#131-the-single-most-important-fact-about-canvas-telemetry)). You cannot currently prove from production that a leg is dead.

> ⚠️ `LegacyEventMappingSource` has a known merge hazard: it contains an exhaustive `switch` that breaks in two opposite ways during a merge. A `duplicate case label` compile error means the commons side is fine.

### 19.6 The things I'd tell you over coffee

- **Read the Javadoc.** This codebase's comments are unusually good. Nearly every non-obvious decision is explained at the point of the decision, with the reasoning and often the history. When something looks wrong, check the comment above it first — there is a decent chance it is deliberate and the comment says why.
- **The `documentation/` directory is the real knowledge base**, not the code. ~120 markdown files, and `.claude/skills/dev/SKILL.md` is a routing table telling you which one to open for which question.
- **"Why isn't my widget showing" has six answers and only one of them is a bug.** Version gate, cooldown, rule returned null, critical attribute failed, config not found, render threw. `documentation/reference/engine/resolution.md` walks the sequence. Check the free ones first.
- **The scripts in `scripts/` are lies.** They are historical registration artifacts. Query the admin GET APIs for current state. `CLAUDE.md` says this explicitly and it is worth repeating.
- **A config row existing is not the same as it being correct.** There is a documented case of the wrong divider rendering for three weeks with every check green, because no step in any workflow asks "is this the row you meant?".
- **Test fixtures do not watch live rows.** The offline suite builds from tracked JSON. A row can drift from its fixture indefinitely and everything stays green.
- **Preview does not apply gates or cooldowns.** A widget that previews perfectly can be invisible in production for three different reasons.
- **The blast radius of an archive is the whole screen, not the widget.** Missing component → 500, not a gap.
- **Prod and stage differ in more than config.** Stage has metrics; prod does not. Stage runs the config engine at 100% for the rate features; prod runs them at 0 by default.

---

## 20. Onboarding path for a new joiner

### 20.1 Reading order through this document

| Order | Sections | Why |
|---|---|---|
| 1 | [§1](#1-the-service-in-one-page), [§2](#2-business--domain-context), [§3](#3-glossary) | What it is and what the words mean |
| 2 | [§4](#4-where-this-service-sits), [§5.1–5.2](#5-architecture-overview) | Where it sits and what it is made of |
| 3 | [§10.1](#101-flow-post-apiv1screensquery--generate-a-screen) — plain-English beat only | The one flow that matters |
| 4 | [§13.1](#131-the-single-most-important-fact-about-canvas-telemetry), [§13.2](#132-traffic-profile), [§13.8](#138-monitors-and-slos) | What you can and cannot see in prod |
| 5 | [§15.1](#151-first-five-minutes), [§15.6](#156-alert-by-alert-response-guide) | Enough to be on call |
| 6 | [§7.1–7.3](#7-data-layer), [§8.1](#81-public-api-client-facing-via-kong) | The data and the contract |
| 7 | [§10.1](#101-flow-post-apiv1screensquery--generate-a-screen) — the code beat, with the files open | Now go deep |
| 8 | [§10.2](#102-attribute-fetching-the-shared-subsystem), [§10.4](#104-flow-post-apiv1widgetsevents--record-a-widget-impression)–[§10.6](#106-flow-external-event-consumer--invalidate-stale-attributes) | The subsystems |
| 9 | [§12](#12-cross-cutting-concerns), [§14](#14-failure-modes--resilience) | Cross-cutting and failure |
| 10 | [§19](#19-known-issues-tech-debt--gotchas) | The honest list, once you have context for it |

### 20.2 Day 1

- [ ] Read sections 1–4 of this document.
- [ ] Get repo access, `PACKAGES_USER` / `PACKAGES_TOKEN`, and run `./gradlew build` successfully.
- [ ] Get Datadog access to `datadoghq.eu` and open the dashboard. Set `$env` to `stage` and look at the widgets that have data.
- [ ] Get AWS SSO access (`vance-stage`, `vance-prod`) via https://d-9c6744377a.awsapps.com/start/#/?tab=accounts
- [ ] Render a screen against stage with curl ([§8.3](#83-curl-examples)) and read the JSON.
- [ ] Find `layout.home`'s resolved tree: `GET /admin/api/v1/components/layout.home/resolved`.

**You should be able to answer:** what does Canvas do, what breaks if it is down, and what are a WRT and a WUIT.

### 20.3 Week 1

- [ ] Read `documentation/TRD.md` and `documentation/reference/engine/README.md`.
- [ ] Read sections 5–10 here, with `ScreenOrchestrator.java` and `WidgetRuleTemplateResolver.java` open beside them.
- [ ] Trace one real production request end to end in Datadog APM: pick a slow `POST /api/v1/screens/query` span and walk its `okhttp.request` children.
- [ ] Run `./gradlew test` and record your baseline of pre-existing failures.
- [ ] Preview a widget on stage: `POST /admin/api/v1/widgets/preview`.
- [ ] Shadow an on-call handover.

**You should be able to answer:** why are there two phases; what are the six ways a widget fails to appear; which prod signals exist and which do not.

### 20.4 Month 1

- [ ] Ship a config-only change end to end: author a WUIT, preview it, activate on stage, verify with a real render, promote to prod.
- [ ] Ship a code change: a new WRT or a new transformer, with tests.
- [ ] Take a primary on-call shift.
- [ ] Read `documentation/PLATFORMISATION.md` and understand where the config-engine rollout stands.
- [ ] Form your own opinion on the top three items in [§19.1](#191-the-things-that-would-keep-me-up).

### 20.5 Three good starter tasks

1. **Add a DLQ monitor.** Small, self-contained, high value, and it closes the largest unmonitored failure mode in the service. Query: `avg:aws.sqs.approximate_number_of_messages_visible{queuename:eventbus-canvas-ext-events-queue-prod-01-dlq} > 0`. You will learn the monitor tooling and the event pipeline at the same time. See [§13.8](#138-monitors-and-slos).
2. **Fix the header-name Javadoc.** `SecureUserDeviceRichContext.java` line 22 says `x-app-version`; line 53 says `x-app-version-name`. One-line change, but you have to read the context resolver and the version-gating path to be sure which is right — which is exactly the tour you want. See [§19.4](#194-code-level-smells).
3. **Add `@Size(max = …)` to `WidgetRefreshRequest.widgetIds`.** Requires understanding the two-phase funnel and why an unbounded id list is a problem, plus a controller test. The sibling impression endpoint already has the pattern to copy. See [§10.10](#1010-flow-post-apiv1widgetsquery--refresh-a-subset-of-widgets).

Stretch, if you want something meatier: **work out why production Prometheus metrics do not reach Datadog** ([§13.1](#131-the-single-most-important-fact-about-canvas-telemetry)). It is the highest-value fix in the service and it is an investigation, not a code change.

### 20.6 Who to ask about what

| Topic | Who |
|---|---|
| On-call escalation | L1 `rishi@aspora.com`, L3 `pavan.kulkarni@aspora.com` (from the PagerDuty routing in the monitor bodies) |
| Monitors and dashboards | Created by Amal Madhavan (from the monitor `creator` field) |
| Recent config and widget work | `apurva.verma@aspora.com` (the git user for this workspace) |
| Everything else | ❓ **Unverified — this document could not determine the owning team, the on-call rotation name, or the Slack channel.** See [§21](#21-open-questions--needs-verification). |

### 20.7 Self-check questions

You should be able to answer all of these from this document alone.

1. A user opens the app. Name the seven steps between the request arriving and the response leaving.
2. What are the six ways a widget can fail to appear, and which of them are errors?
3. Why does Canvas fetch attributes in two phases instead of one?
4. What happens to a screen if `reward-service` returns 500 for every call?
5. What happens to a screen if `cohort-service` returns 500 for every call? Why is that worse?
6. How does the cooldown mechanism prevent a card disappearing mid-scroll?
7. Where does the "first of session" guarantee come from, and why not SQS's own dedupe?
8. An event arrives whose `user_id_locator` is wrong. Trace the message to its final resting place.
9. Which Datadog metrics can you use to debug a production incident, and which cannot you use?
10. How would you turn the config engine off for everyone, and why is one API call not enough?
11. Which table has no retention policy, and why does that matter?
12. What does `layout.cohort_id` in the response tell you, and why is it the first thing to look at?
13. Why is there no foreign key anywhere in this schema?
14. What is the blast radius of `DELETE /admin/api/v1/components/layout.home`?
15. Why does the pod use 4% of a CPU while serving 28 requests per second?

---

## 21. Open questions / needs verification

Everything this document could not determine. Grouped by who can answer it.

### For the service owner / team

| # | Question |
|---|---|
| 1 | **Which team owns canvas-service?** No `CODEOWNERS`, no team tag on the monitors, no service-catalog entry found. The document names individuals from PagerDuty routing and git history only. |
| 2 | **What is the on-call rotation and its Slack channel?** Only the PagerDuty escalation policy name (`vance-core-prod-london-01-canvas-service`) is known. |
| 3 | **Is the single production replica deliberate?** Is there an HPA? Is anything in the service unsafe to run twice? Nothing in the codebase suggests a singleton constraint. This is the highest-value question in the list. |
| 4 | **Which prod deploy pipeline is authoritative** — `canvas-prod.yml` (ECS) or `deploy-canvas-service-eks-prod-london.yml` (EKS)? Both fire on push to `master`. Datadog shows EKS. Is the ECS service still running, scaled to zero, or failing every deploy? |
| 5 | **What is the release cadence?** How often does `master` merge in practice? |
| 6 | Does the `environment: prod` GitHub Environment carry a required-reviewer gate? |

### Observability

| # | Question |
|---|---|
| 7 | **Why do production Prometheus metrics not reach Datadog?** The Dockerfile has OpenMetrics autodiscovery LABELs; prod serves `/actuator/prometheus` (2,933 sampled hits/7d); yet no `canvas_*` series carries `env:prod`. Candidates: the EKS agent needs pod annotations rather than image labels; the `service:canvas` tag in the LABEL vs `service:canvas-service` elsewhere; or the check is not enabled. |
| 8 | **Do prod logs reach CloudWatch, and in which log group?** `documentation/guides/CLOUDWATCH_LOG_SEARCH.md` records that the documented stage group does not exist post-EKS and that prod was not checkable. Datadog has zero canvas logs. |
| 9 | Should Canvas logs be shipped to Datadog? At ~2.4M requests/day with one INFO line per request plus per-widget DEBUG (off in prod), volume and cost need sizing. |
| 10 | What are the 4xx vs 5xx split and the top HTTP status codes? `trace.servlet.request.hits.by_http_status` exists as a metric name but was not queried per-status. |
| 11 | Are user ids attached as APM span tags? Relevant to the PII inventory. |

### Data layer

| # | Question |
|---|---|
| 12 | **Which RDS instance does Canvas actually use?** `.SQL_DB_HOST` is in Parameter Store. `vance-core-prod-london-01-common-mysql-1-db-two` is inferred from naming and is shared. |
| 13 | **How many rows are in `widget_engagement_counters`, and how fast is it growing?** No metric, no DBM integration. |
| 14 | Should DBM be enabled on the shared MySQL instance? Canvas's own query latency is visible in APM but connection-pool saturation, lock waits and table growth are not. |
| 15 | Is `V001` (the original `layout_resolution` DDL) recoverable? It is not in the repo; the schema in [§7.2.2](#722-layout_resolution--who-gets-which-screen) is reconstructed. |
| 16 | Is there DDL anywhere for `promo_screen` / `promo_screen_feature`? No migration file exists; [§7.2.13](#7213-promo-tables) is reconstructed from the models and the query text. |
| 17 | Are `activateComponent`'s two `UPDATE`s transactional? A JDBI `@Transaction` annotation on the DAO would settle it. |
| 18 | Is ElastiCache encryption at rest / in transit enabled? Is RDS KMS encryption enabled? |

### Behaviour

| # | Question |
|---|---|
| 19 | **What is the split of `canvas.sqs.event.outcome` across `processed` / `no_config` / `bad_message`?** 15.3M messages in 30 days with zero DLQ, but we cannot see how many are doing useful work versus being discarded as `no_config`. |
| 20 | Is `gold_portfolio` marked `critical` in the WRTs that use it? If so, a wealth-service timeout drops the card; if not, the 480 ms p50 is pure added latency for nothing. |
| 21 | Only ~0.4 impression messages/s against ~28 screen requests/s. Is that the expected ratio (only cooldown-enrolled widgets report) or is client-side reporting under-firing? |
| 22 | What timezone do `canvas.total-transferred-today.currencies.*.breakpoints` hours refer to? |
| 23 | Does `WidgetInteractionEventHandlerFactory.get(eventType)` throw or return null for an unknown type? Unreachable from HTTP, reachable from a hand-crafted queue message. |
| 24 | The Wednesday traffic dip (69,136 hits/h vs 126,938 on Monday, and 2026-08-26 the lowest complete day) — real, a deploy, or a data artifact? One Wednesday is not a pattern. |
| 25 | Does Kong apply rate limits to the public Canvas paths? Canvas applies none. |
| 26 | Is the admin surface network-restricted, or reachable from anywhere inside the VPC? |

### Compliance

| # | Question |
|---|---|
| 27 | **Is Canvas in scope for GDPR erasure?** If a user requests deletion, `widget_engagement_counters` rows and Firestore documents keyed by their `userId` persist. There is no endpoint or job that removes either. |
| 28 | What is the CloudWatch log retention, given the `Incoming Request` line contains every header including `x-user-id`? |
| 29 | What is the Kafka retention on `prod-events-default`, which carries `userId` + `country` + device info? |
| 30 | Is a Firestore TTL configured on `HOME_SCREEN_V3_UPDATED` / `NAVBAR_UPDATED`? Canvas sets none. |

### Repo hygiene

| # | Question |
|---|---|
| 31 | Can `TestSkeletonController` be deleted, or does something depend on it? |
| 32 | Can `POST /api/v1/attributes/query` be moved under `/admin` or removed? Zero prod traffic in 7 days. |
| 33 | Can the `layout_id` override be removed from `ScreenContextRequest`, or gated to non-prod? |
| 34 | Should CI run tests? If the 36-failure baseline is the blocker, is fixing or quarantining them scheduled? |
| 35 | `documentation/SERVICE_DOCUMENTATION.md` describes ECS/ap-south-1. Retire it in favour of this document, or update it? |

---

## 22. Appendices

### Appendix A — Schema DDL

Authoritative source: `src/main/resources/db/migration/V002__*.sql` … `V020__*.sql`. Remember these are **audit artifacts** — Flyway does not run them ([§7.9](#79-migration-process)).

| File | What it does |
|---|---|
| *(V001, absent)* | Original `layout_resolution` DDL — not in the repo |
| `V002__create_component_skeletons.sql` | `component_skeletons` |
| `V003__create_composite_cohort_registrations.sql` | `composite_cohort_registrations` (**dropped by V006**) |
| `V004__add_version_gating_to_layout_resolution.sql` | `layout_resolution.version_gate JSON` |
| `V005__split_cohort_definitions.sql` | `composite_cohort_definitions` — rule expressions are country-agnostic |
| `V006__merge_registrations_into_layout_resolution.sql` | `layout_resolution.priority`; drops `composite_cohort_registrations` |
| `V007__create_navbar_tables.sql` | `navbar_resolution`, `navbar_skeletons`, `navbar_tabs` |
| `V008__create_widget_engagement_counters.sql` | `widget_engagement_counters` |
| `V009__add_is_active_to_resolution_tables.sql` | `is_active` on `composite_cohort_definitions`, `layout_resolution`, `navbar_resolution` |
| `V010__add_diaspora_country_to_resolution_tables.sql` | `diaspora_country` on `layout_resolution` + `navbar_resolution`; **adds new indexes before dropping old ones** |
| `V011__create_attribute_registry.sql` | `attribute_registry` |
| `V012__create_wrt_config.sql` | `wrt_config` |
| `V013__create_wuit_config.sql` | `wuit_config` |
| `V014__create_asset_registry.sql` | `asset_registry` |
| `V015__create_app_version_boundary.sql` | `app_version_boundary` |
| `V016__create_feature_flag.sql` | `feature_flag` |
| `V017__add_cache_policy_to_attribute_registry.sql` | `cache_policy` column + backfill of policies and `source_id` for 42 attributes; then `MODIFY … NOT NULL` on both |
| `V018__rename_cache_scope_global_to_corridor.sql` | `GLOBAL` → `CORRIDOR` scope rename via `JSON_SET`, with before/after verification `SELECT`s |
| `V019__create_event_registry.sql` | `event_registry`, `event_attribute` |
| `V020__add_sample_attributes_to_wuit_config.sql` | `wuit_config.sample_attributes JSON NULL` |

Full column-level detail for every table is in [§7.2](#72-full-schema). Two tables have no migration file and are reconstructed there: `layout_resolution` ([§7.2.2](#722-layout_resolution--who-gets-which-screen)) and the promo pair ([§7.2.13](#7213-promo-tables)).

### Appendix B — Configuration reference

See [§17.3](#173-configuration-reference) for the annotated table. Source of truth: `src/main/resources/application.yml` plus `application-{local,stg,prod}.yml`.

Convention: `${.FOO}` = AWS Parameter Store, `${FOO}` = AWS Secrets Manager, `${X:default}` = with a default.

Secret **names** (values never in the repo): `SQL_DB_USERNAME`, `SQL_DB_PASSWORD`, `FIREBASE_SERVICE_TOKEN`, `VERIFICATION_SERVICE_AUTH_TOKEN`, `FX_SERVICE_AUTH_TOKEN`, `WORKFLOW_SERVICE_AUTH_TOKEN`, `GOBLIN_SERVICE_AUTH_TOKEN`, `BENEFICIARY_SERVICE_AUTH_TOKEN`, `APP_SERVER_AUTH_TOKEN`, `REWARD_SERVICE_AUTH_TOKEN`, `MINIPIT_AUTH_TOKEN`, `USERS_SERVICE_AUTH_TOKEN`, `WEALTH_SERVICE_AUTH_TOKEN`, `WORKFLOW_OP_AUTH_TOKEN`, `COHORT_SERVICE_CLIENT_ID`, `COHORT_SERVICE_ACCESS_TOKEN`.

### Appendix C — Message schemas

**Inbound: external event** (`eventbus-canvas-ext-events-queue-prod-01`)
```json
{
  "id": "evt-9c1f",
  "event_name": "transfer_state.updated",
  "entity_id": "9f3c1b7e-4a2d-4c11-9f88-7ac0e2b41d55",
  "entity_type": "user",
  "payload": {
    "user_id": "9f3c1b7e-4a2d-4c11-9f88-7ac0e2b41d55",
    "transfer_id": "t-4471",
    "state": "FULFILLED"
  }
}
```
Java type: `tech.vance.commons.eventbus.dto.Event`. Canvas reads `payload` as a generic tree (`EventWireTree`) and applies `event_registry.user_id_locator` (e.g. `payload/user_id`) as a slash path.

**Outbound + inbound: widget interaction** (`canvas-widget-interaction-events-prod-01.fifo`)
```json
{
  "user_id": "9f3c1b7e-4a2d-4c11-9f88-7ac0e2b41d55",
  "session_id": "s-88f1",
  "event_type": "VIEW",
  "tracking_keys": ["wrt.fx_rates_card", "wrt.offer_banner"],
  "server_ts": "2026-09-01T14:22:07.113Z"
}
```
FIFO attributes: `messageGroupId = user_id`, `messageDeduplicationId = random UUID`.

**Outbound: Kafka** (`prod-events-default`)
```json
{
  "id": "user.reached_home_screen-9f3c1b7e-…",
  "event_name": "user.reached_home_screen",
  "entity_id": "9f3c1b7e-…",
  "entity_type": "user",
  "payload": {
    "user_id": "9f3c1b7e-…",
    "country": "GB",
    "event": "REACHED_HOME_SCREEN",
    "app_platform": "ANDROID",
    "app_version_name": "8.9.2"
  }
}
```

**Outbound: Firestore document** (`HOME_SCREEN_V3_UPDATED` / `NAVBAR_UPDATED`)
```
documentId: "9f3c1b7e-…"
payload:    { "timestamp": 1788286227113 }
```

**HTTP request/response schemas:** see [§8](#8-api-surface).

### Appendix D — Error code reference

`exception/CanvasErrorTemplate.java`. 25 constants.

| Code | HTTP | Default message | Thrown? |
|---|---|---|---|
| `GENERAL_INVALID_EXCEPTION` | 400 | Invalid Request | yes — `MethodArgumentTypeMismatchException` handler |
| `NOT_FOUND_EXCEPTION` | 404 | Data not found | — |
| `INTERNAL_ERROR` | 500 | Something went wrong | — |
| `SERVER_ERROR` | 500 | Something went wrong! | yes — generic handler |
| `INVALID_REQUEST` | 400 | Invalid request | yes — `ComponentTreeAssembler`, `ConfigEngineFeatureFlagService` |
| `NOT_FOUND` | 404 | Resource not found | yes — `LayoutSkeletonResolver.addToComponents` |
| `UNAUTHORIZED` | 401 | Unauthorized access | **no** |
| `FORBIDDEN` | 403 | Access forbidden | **no** |
| `UNAUTHORIZED_EXCEPTION` | 401 | Unauthorized access | **no** |
| `UNAUTHORIZED_ADMIN_EXCEPTION` | 401 | Invalid admin token | **no** |
| `INVALID_CLIENT` | 401 | Invalid authorization | **no** |
| `INVALID_CREDENTIALS` | 403 | Invalid credentials | **no** |
| `INVALID_ADMIN_TOKEN` | 401 | Invalid admin token | **no** |
| `TOKEN_EXPIRED` | 401 | Token has expired | **no** |
| `USER_NOT_FOUND` | 404 | User not found | — |
| `GENERAL_BAD_REQUEST` | 400 | Bad request | — |
| `VALIDATION_FAILED` | 400 | Validation failed: %s | — (bean validation is handled separately) |
| `CONFLICT` | 409 | Conflict | — |
| `WIDGET_GENERATOR_NOT_FOUND` | 500 | Widget generator not found | yes |
| `COMPONENT_NOT_FOUND` | 500 | Component not found in skeleton | yes |
| `WIDGET_NOT_FOUND` | 500 | Widget not found for assembly | yes |
| `LAYOUT_RESOLUTION_NOT_FOUND` | 500 | Layout resolution not found | yes — `LayoutResolver:92` |
| `NAVBAR_RESOLUTION_NOT_FOUND` | 500 | Navbar resolution not found | yes |
| `NAVBAR_SKELETON_NOT_FOUND` | 500 | Navbar skeleton not found or not active | yes |
| `NAVBAR_TAB_NOT_FOUND` | 500 | Navbar tab not found | yes |

Plus the framework-mapped codes emitted by `CanvasExceptionHandler` directly: `MISSING_REQUIRED_HEADER` (400), `VALIDATION_FAILED` (400), `NOT_FOUND` (404), `METHOD_NOT_ALLOWED` (405).

Dedicated exception types: `CanvasServiceException`, `AttributeSourceMissingException`, `ConfigInvalidException`, `WidgetRuleTemplateNotFoundException`, `WidgetUiTemplateNotFoundException`, `TransformerCoercionException`, `CyclicDependencyException`, `MissingHeaderException`.

> ⚠️ Six of the auth-related codes are defined and never thrown, which is consistent with [§16.1](#161-authentication-and-authorisation): there is no authorisation in this service.

### Appendix E — External links and in-repo docs

| Resource | Where |
|---|---|
| Datadog dashboard | https://app.datadoghq.eu/dashboard/h4n-t3u-kgr/canvas---application-performance |
| Datadog APM | `service:canvas-service` on `datadoghq.eu` |
| AWS SSO | https://d-9c6744377a.awsapps.com/start/#/?tab=accounts |
| ECR (prod) | `383313560245.dkr.ecr.eu-west-2.amazonaws.com/vance-core/prod/london/01/canvas-service` |
| Shared CI workflow | `Vance-Club/shared-lib/.github/workflows/build.yaml@main` |
| Commons packages | `maven.pkg.github.com/vance-club/java-commons`, `…/vance-commons` |

**Most useful in-repo docs, by question:**

| Question | Doc |
|---|---|
| Overall architecture | `documentation/TRD.md` |
| The client wire contract | `documentation/CONTRACT.md` (2,109 lines) |
| Where is the platformisation programme | `documentation/PLATFORMISATION.md` |
| How do I create a widget from config | `documentation/guides/WIDGET_CREATION_FLOW_CONFIG.md` |
| How do I create a widget in code | `documentation/guides/WIDGET_CREATION_FLOW_CODE.md` |
| The config DSL | `documentation/reference/engine/README.md` and siblings |
| **Why isn't my widget showing** | `documentation/reference/engine/resolution.md` |
| The WRT envelope (gate, cooldown) | `documentation/reference/engine/envelope.md` |
| Attribute registration | `documentation/guides/ATTRIBUTE_REGISTRATION_FLOW.md` |
| Event registration | `documentation/guides/EVENT_REGISTRATION_FLOW.md` |
| Asset registration | `documentation/guides/ASSET_REGISTRATION_FLOW.md` |
| App version gating | `documentation/concepts/APP_VERSION_GATING.md` + `guides/APP_VERSION_GATING_FLOW.md` |
| Skeleton registration | `documentation/guides/SKELETON_REGISTRATION.md` |
| Cohort registration | `documentation/guides/COHORT_REGISTRATION.md` |
| Config engine rollout / kill switch | `documentation/guides/CONFIG_ENGINE_ROLLOUT.md` |
| Admin API reference | `documentation/guides/PLATFORMISATION_ADMIN_API.md` |
| Metrics | `documentation/guides/METRICS.md` |
| Log search | `documentation/guides/CLOUDWATCH_LOG_SEARCH.md` |
| Caching | `documentation/concepts/CACHING.md`, `concepts/L1_CACHE_DESIGN.md` |
| Cooldown | `documentation/concepts/WIDGET_COOLDOWN.md`, `trds/WIDGET_COOLDOWN_TRD.md` |
| Container sizing | `documentation/concepts/CONTAINER_SIZING.md` |
| Connection pools | `documentation/concepts/CONNECTION_POOL_CONFIG.md` |
| Per-widget specs | `documentation/widgets/*.md`, `documentation/reference/widgets/*.md` |
| Doc routing table | `.claude/skills/dev/SKILL.md` |

### Appendix F — Provenance of every number in this document

Every production figure came from a Datadog query run on **2026-09-01** against site `datadoghq.eu`. The queries, verbatim:

| Section | Query | Window |
|---|---|---|
| Metric inventory | `search_datadog_metrics name_filter:"canvas"` | 30d |
| Env split | `sum:canvas_screen_generate_seconds_count{*} by {env,service,kube_cluster_name}.as_count()` | 30d |
| Prod absence | `sum:canvas_screen_generate_seconds_count{env:prod}.as_count()`; `…{service:canvas}.as_count()` | 30d |
| Traffic | `sum:trace.servlet.request.hits{service:canvas-service,env:prod}.as_rate()` | 30d |
| Traffic shape | `sum:trace.servlet.request.hits{service:canvas-service,env:prod}.as_count().rollup(sum, 3600)` with `raw_data:true` | 7d |
| Latency | `p50/p95/p99:trace.servlet.request{service:canvas-service,env:prod}` | 30d |
| Errors | `sum:trace.servlet.request.errors{service:canvas-service,env:prod}.as_rate()` | 30d |
| Span inventory | `aggregate_spans query:"service:canvas-service env:prod"` group_by `operation_name` | 7d |
| Per-endpoint | `aggregate_spans query:"service:canvas-service env:prod operation_name:servlet.request"` group_by `resource_name`, computes COUNT/P50/P95/P99 on `@duration` | 7d |
| Dependencies | same, `operation_name:okhttp.request`, group_by `resource_name` and `@peer.hostname` | 7d |
| Datastores | same, `operation_name:(mysql.query OR redis.query OR kafka.produce OR aws.http OR grpc.client)`, group_by `operation_name, resource_name` | 7d |
| Error breakdown | `aggregate_spans query:"service:canvas-service env:prod status:error"` group_by `operation_name, @error.type, resource_name` | 7d |
| SQS | `avg:aws.sqs.approximate_number_of_messages_visible{queuename:*canvas*} by {queuename}`; `…approximate_age_of_oldest_message…`; `sum:aws.sqs.number_of_messages_received/sent{…}.as_count()` | 30d |
| Pods | `max:kubernetes.pods.running{kube_deployment:canvas-service,env:prod}`; `avg:…{kube_deployment:canvas*,env:prod} by {kube_deployment}` | 7d / 30d |
| Resources | `avg:kubernetes.cpu.usage.total`, `cpu.requests`, `cpu.limits`, `memory.working_set`, `memory.limits`, `max:kubernetes.containers.restarts`, all `{kube_deployment:canvas-service,env:prod}` | 7d / 30d |
| RDS | `avg:aws.rds.cpuutilization{dbinstanceidentifier:*prod*london*} by {dbinstanceidentifier}` | 7d |
| ElastiCache | `avg:aws.elasticache.{engine_cpuutilization,curr_connections,curr_items,database_memory_usage_percentage}` and `sum:aws.elasticache.evictions{…}.as_count()`, all `{cacheclusterid:*prod-london-01-common-cache*} by {cacheclusterid}` | 7d |
| Monitors | `search_datadog_monitors query:"canvas" include_tags:["*"]` | current |
| Dashboards | `search_datadog_dashboards query:"canvas"` | current |
| Logs | `search_datadog_logs query:"service:canvas-service"` and `"… status:error"` | 7d |

Where a figure could not be obtained, the document says **"⚠️ Not instrumented"** or **"❓ Unverified"** rather than estimating. No number in this document is illustrative.

### Appendix G — Changelog of this document

| Date | Change |
|---|---|
| 2026-09-01 | Initial version. Written from a full read of `src/main/`, `src/main/resources/`, `.github/workflows/`, `documentation/`, and 20 Datadog queries against `env:prod` (APM, AWS integrations, Kubernetes) plus `env:stage` (custom metrics). |
| 2026-12-21 | Refresh against `master` @ `5a40fac1` (`cffedd26..5a40fac1`, PRs #348–#457). PostgreSQL replaces MySQL (§4, §7.1, §17.3, §19.2). Config-only widget path; config-engine flag and Java widgets removed (§2, §5, §6, §10.1, §12.6, §15.4). HTTP and Redis circuit breakers (§12.12, §14). Overlays, navbar tag rules, new endpoints and dependencies (§4, §8, §10.2, §10.3). Java 25, Boot 3.5.16, golden image, no Datadog agent, EKS-only deploys (§5.1, §12.4, §15, §17.4). §19.1 items 5, 7 and 9 fixed. Added §13.12. §13 telemetry was not re-queried. |

---

*End of document.*
