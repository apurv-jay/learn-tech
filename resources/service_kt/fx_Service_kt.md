# fx-service — Knowledge Transfer

**Repo:** `Vance-Club/fx_service_V2` · **Local path:** `/Users/apple/code/java/fx_service_v2/fx_service_V2`
**Deployables:** `fx-api-service`, `fx-worker-service`, `fx-market-rate-service`
**Environment documented:** `prod` (AWS account `383313560245`, region `eu-west-2` / London)
**Telemetry window:** 2026-08-02 → 2026-09-01 (30 days), Datadog EU (`app.datadoghq.eu`)
**Document written:** 2026-09-01 · **Branch inspected (first edition):** `pre-prod` @ `7ce5b9cf`  
**Last updated:** 2026-12-21 · **Code state:** branch `master` @ `cbefcae0` (`cbefcae0cc12352c27d103e55670ac43c4ff55de`, 2026-12-15)

> 🔄 **2026-12-21 refresh** (`7ce5b9cf..cbefcae0`: 13 release PRs to `master`, #316–#349). Read these first:
> 1. **Prod is EKS-only.** The three ECS deploy workflows are deleted. Three EKS workflows build through shared-lib `build.yaml@main` on every push to `master` (§2.5, §15.1, §15.2, §17.1).
> 2. **The images carry no Datadog agent.** Every Dockerfile uses `golden-base-images/java-runtime:21` with no dd-java-agent, no `DD_*` env and no OpenMetrics labels. A commit names VictoriaMetrics as the metrics store. The Datadog queries in §13 may return no data after 2026-12-14 (§5.2, §12.6, §12.7, §13).
> 3. **Rate alerts were rebuilt.** Target alerts have three states (NEAR, REACHED, BREACHED). A new `DAILY_RATE` type exists. The peak rule is now 30-day max and 1.005 × 30-day average. Two new flags drive them (§3, §9, §10.7, §12.8).
> 4. **Rate page V2** adds endpoints under `/rate-intelligence/v2`, calls to goblin-service and rewards-service with 1 s budgets, and new Redis caches (§8.2, §13.14).
> 5. **§19.1 and §19.2 were already fixed in code on 2026-09-01.** All 35 `pre-prod` commits were on `master` from `f4204424` (2026-08-26). The legacy cron is commented out on `master` since 2026-08-07. The first edition compared against a stale local `master`.
>
> [§13.14 Performance & Metrics](#1314-performance--metrics--changes-since-2026-09-01) lists every change with its source. The production figures in §13 were not re-queried.

---

## Table of contents

- [0. How to read this document](#0-how-to-read-this-document)
- [1. The service in one page](#1-the-service-in-one-page)
- [2. Business & domain context](#2-business--domain-context)
- [3. Glossary](#3-glossary)
- [4. Where this service sits (system context)](#4-where-this-service-sits-system-context)
- [5. Architecture overview](#5-architecture-overview)
- [6. Codebase tour](#6-codebase-tour)
- [7. Data layer](#7-data-layer)
- [8. API surface](#8-api-surface)
- [9. Async surface (queues, events, schedulers)](#9-async-surface-queues-events-schedulers)
- [10. Core flows (deep dives)](#10-core-flows-deep-dives)
- [11. State machines & lifecycles](#11-state-machines--lifecycles)
- [12. Cross-cutting concerns](#12-cross-cutting-concerns)
- [13. Production behaviour & metrics (Datadog)](#13-production-behaviour--metrics-datadog)
- [14. Failure modes & resilience](#14-failure-modes--resilience)
- [15. Operations & runbook](#15-operations--runbook)
- [16. Security, privacy & compliance](#16-security-privacy--compliance)
- [17. Environments, config & deployment](#17-environments-config--deployment)
- [18. Testing](#18-testing)
- [19. Known issues, tech debt & gotchas](#19-known-issues-tech-debt--gotchas)
- [20. Onboarding path for a new joiner](#20-onboarding-path-for-a-new-joiner)
- [21. Open questions / needs verification](#21-open-questions--needs-verification)
- [22. Appendices](#22-appendices)

---

# 0. How to read this document

## The convention

Every flow, component, table, queue, config knob and diagram in this document follows the same three beats, in the same order, with the same headings:

```
#### What's happening (plain English)   ← no code, no class names. A story.
#### How it works in code               ← files, classes, line numbers, real snippets.
#### Why it's built this way            ← the reasoning, the constraint, the landmine.
```

If you only read the plain-English beats, you will still be able to hold a conversation with a product manager about what this service does. If you read all three, you will be able to debug it at 3am.

## Callouts

> ⚠️ **Gotcha:** a footgun — something that looks fine and isn't.

> 💡 **Why:** design reasoning that is not obvious from the code.

> 🔥 **Incident risk:** something that has caused, or could cause, an outage.

> ❓ **Unverified:** inferred from code or telemetry, not confirmed with the owning team. Treat as a hypothesis.

## Accuracy contract

- **Every number** in [§13](#13-production-behaviour--metrics-datadog) came from a real Datadog query. The query text is printed beside the value. Nothing is estimated, rounded up for effect, or invented.
- Where a metric does **not** exist, it says so explicitly (`⚠️ Not instrumented`) rather than leaving a hole.
- Where the code and the existing docs disagree, the **code's** behaviour is documented and the discrepancy is flagged.
- Where the code and **production** disagree, that is flagged too — and it happens more than once here (see [§19.1](#191-the-branch-you-check-out-is-not-what-runs-in-production), [§19.2](#192-the-legacy-daily-alert-cron-is-documented-as-off-but-is-running-in-prod)).

## What to read on day 1

| Order | Section | Why |
|---|---|---|
| 1 | [§1 The service in one page](#1-the-service-in-one-page) | Orientation. |
| 2 | [§2 Business & domain context](#2-business--domain-context) | Why the thing exists. |
| 3 | [§3 Glossary](#3-glossary) | Skim it. Come back constantly. |
| 4 | [§4 Where this service sits](#4-where-this-service-sits-system-context) | Who calls us, who we call. |
| 5 | [§10.1 The rate pipeline](#101-flow--the-5-second-rate-pipeline-the-heartbeat) | This is 90% of the service. |
| 6 | [§13 Production behaviour](#13-production-behaviour--metrics-datadog) | What "normal" looks like. |
| 7 | [§15 Operations & runbook](#15-operations--runbook) | So you can take a page. |

**Week 1:** [§5](#5-architecture-overview), [§6](#6-codebase-tour), [§7](#7-data-layer), [§8](#8-api-surface), [§9](#9-async-surface-queues-events-schedulers), the rest of [§10](#10-core-flows-deep-dives).
**Month 1:** [§11](#11-state-machines--lifecycles), [§12](#12-cross-cutting-concerns), [§14](#14-failure-modes--resilience), [§16](#16-security-privacy--compliance)–[§19](#19-known-issues-tech-debt--gotchas).

---

# 1. The service in one page

## What it does, in five sentences

1. Aspora (formerly Vance) lets people living abroad send money home — a nurse in Manchester sending £500 to her parents in Chennai. Before she taps *Send*, she needs to see an exchange rate, and that rate has to be **stable, plausible, and the same number she'll actually get**.
2. **fx-service is the single place in the company that decides what that number is.** It polls Google Finance every five seconds, cross-checks against two paid market-data vendors, smooths out momentary spikes, and publishes one authoritative "Vance rate" per currency pair.
3. It also **keeps the history** — so the app can draw the "GBP→INR over the last month" chart, and so support can answer "what rate were we showing at 14:32 last Tuesday?"
4. It **watches rates on the user's behalf** — if you asked to be told when GBP→INR crosses 108, fx-service notices and fires the push notification.
5. Separately, it **records raw interbank tick data** from LSEG (the London Stock Exchange Group market-data feed) into a long-retention store, for pricing analytics and treasury reconciliation.

## What breaks in the product if this service goes down

| Blast radius | What the user sees |
|---|---|
| **The rate on the home screen** | Stale or missing. `goblin-service` reads the published rate out of Redis with a 60-second TTL, so the app degrades within ~1 minute of the pipeline stopping. |
| **The rate chart** (`GET /rates/{baseCurrency}`) | 5xx or empty — ~24,752 calls/day. |
| **The Rate Intelligence screen** | Fails to load — gauges, histogram, simulator, prediction widget all served by fx-api. |
| **Rate alerts** | Silently stop firing. No user-visible error; the notification simply never arrives. |
| **The home-screen aggregate** (`POST /admin/ia/v1/query`, ~80,454 calls/day — the busiest endpoint) | The FX tile on the app home screen degrades. |
| **Order pricing** | ❓ **Unverified:** whether `goblin-service` can complete an order against a stale Redis rate, or hard-fails. Confirm with the goblin-service owners. |

## Top three responsibilities

1. **Decide the rate.** Ingest Google Finance, XE.com and OpenExchangeRates; normalise; pick one effective provider per pair; publish to MySQL, Redis and Kafka.
2. **Remember the rate.** Persist every 5-second tick plus five downsampled time-series (1 day → 1 year) so the app can chart history and the business can analyse it.
3. **Watch the rate.** Evaluate three kinds of user-configured rate alert and hand them to MoEngage for delivery.

## What it explicitly does **not** do

- **It does not send notifications.** It hands MoEngage an event; MoEngage owns delivery, templating and channels. There is no push/email/WhatsApp code here.
- **It does not price or book orders.** `goblin-service` does that; it reads our rate.
- **It does not do margin/markup.** The "Vance rate" is the mid-market-derived rate. Any spread applied on top belongs to the ordering service.
- **It does not own users.** `user-service` (a.k.a. user-vault) does; we look up country by external user id.
- **It does not own the LSEG *analytics*.** It writes ticks to Mongo and mirrors them to a CDC outbox; Databricks consumes downstream.
- **It has no UI.** Admin operations are token-authenticated HTTP endpoints, driven by internal tooling or curl.

## Key links

| Thing | Where |
|---|---|
| Repo | `https://github.com/Vance-Club/fx_service_V2` |
| Prod deploy branch | `master` (auto-deploys on push) |
| Integration branch | `pre-prod` |
| Dashboard — API golden signals | https://app.datadoghq.eu/dashboard/94c-3vd-gpd/fx-api-service---application-performance |
| Dashboard — Worker golden signals | https://app.datadoghq.eu/dashboard/e94-xn2-8x8/fx-worker-service---application-performance |
| Dashboard — Four Golden Signals (actuator) | https://app.datadoghq.eu/dashboard/njh-sxu-jvb/fx-service---performance-dashboard |
| Dashboard — Rate source switching | https://app.datadoghq.eu/dashboard/jh7-57m-5qw/fx-worker---rate-source-switching-business-observability |
| PagerDuty | `pagerduty-vance-core-prod-london-01-fx-api-service` (all P0/P1 monitors route here) |
| Slack — alerts | `#core-ex-prod-alerts-p0`; anomaly monitors → `slack-anomaly-alerts` |
| Slack — service-emitted | `fx-rate-alerts` (`C07CC3QRY5T`), `circuit-breaker-alerts` (`C0842RNNCP6`), `rate-logging-alerts` (`C09H38KKTMH`) |
| Monitor tag | `team:platform` on every hand-written monitor |

> ❓ **Unverified:** the owning team and on-call rotation. Every monitor carries `team:platform` and pages `pagerduty-vance-core-prod-london-01-fx-api-service`, but the human roster is not in the repo.

---

# 2. Business & domain context

## 2.1 The business problem

#### What's happening (plain English)

Aspora is a cross-border remittance app. Its customers are diaspora workers — Indians in the UK, UAE, US, Canada and the EU sending money to India, and (newly) Filipinos sending money home.

The single most important number in the product is the exchange rate. It drives conversion: a customer opens the app, sees "1 GBP = 108.42 INR", compares it against Wise and their bank, and decides whether to send. Three things must be true about that number:

1. **It must be roughly right.** If we show 108.42 and the real market is 106, we lose money on every order. If we show 104 when the market is 108, nobody sends.
2. **It must be stable.** FX feeds spike. A momentary 2% blip on a thin quote, shown to a customer mid-flow, looks broken — and if they commit against it, we eat the difference.
3. **It must never disappear.** A blank rate is a dead home screen.

Those three requirements are in tension, and resolving that tension is essentially the whole job of this service.

The secondary business problem is **engagement**. Remittance is bursty — people send on payday, at month-end, when the rate moves. Rate alerts ("tell me when GBP→INR hits 110") pull customers back into the app at the moment they're most likely to transact. That's what the Rate Intelligence surface exists for.

The third problem is **evidence**. Treasury and pricing need raw interbank tick data — not our smoothed customer-facing rate — to reconcile what we quoted against what the market actually was. That's what the LSEG tick pipeline exists for.

#### How it works in code

The three problems map cleanly onto the three deployables:

| Business problem | Deployable | Entry point |
|---|---|---|
| Decide & publish the rate | `fx-worker-service` | `GlobalFxRatesCronRegistrar` → `GlobalForexRateServiceImpl.seedForexRates()` every 5s |
| Serve the rate & history to the app | `fx-api-service` | `ForexRatesController`, `RateIntelligenceController` |
| Watch rates for users | `fx-worker-service` | `RateIntelligenceAlertJob`, `DailyRateAlertService`, `PeakRateAlertEventHandler`, `TargetRateAlertEventHandler` |
| Record raw market data | `fx-market-rate-service` | `StreamerStarter` (LSEG WebSocket), `BackfillWorker` (LSEG DataScope REST) |

#### Why it's built this way

> 💡 **Why:** the rate pipeline is a *write-heavy, low-concurrency, must-never-stop* workload. The API is a *read-heavy, high-concurrency, can-degrade-gracefully* workload. They are split into separate deployables so that a burst of app traffic can never starve the pipeline, and so the pipeline can run as a single instance (which several parts of it require — see [§19.4](#194-the-normalisation-window-is-jvm-local-state)) while the API scales horizontally. Production confirms the shape: **3 `fx-api-service` pods, 1 `fx-worker-service`, 1 `fx-market-rate-service`.**

## 2.2 The users

| User | What they touch |
|---|---|
| **Retail customers** (iOS/Android) | `GET /rates/{base}`, `GET /rate-intelligence/*`, `GET|POST|PUT|DELETE /alert`. Authenticated with a JWT. The `app_platform` metric tag shows `android`, `ios`, `admin`, `unknown`. |
| **Other Aspora services** | `goblin-service` (orders) reads the rate from Redis; `app-server` and others call `POST /admin/ia/v1/query` for the home-screen aggregate. Authenticated with a shared service token. |
| **Ops / internal tooling** | The `/admin/**` surface — feature flags, pair registry, rate config, market-rate history, backfill control. |
| **Data platform** | Consumes `market_rate_ticks_outbox` via Debezium CDC into Databricks. |

## 2.3 Money, regulatory and product stakes

- **Money.** The published rate is the price of the product. A wrong rate is a direct P&L event on every order booked against it.
- **Vendor cost.** XE.com and OpenExchangeRates are metered. `market-rates.critical-pairs` is a deliberately narrow allowlist (5 pairs) precisely because enabling a pair costs money — see decision D13 in `documents/multi-diaspora-fx-rearch.md`. Both clients carry a `quota-alert-threshold` config knob and `MarketRateProviderApiQuotaAlertService` warns when it's approached.
- **LSEG entitlement.** The RIC (instrument) list is entitlement-gated. Un-entitled RICs fail with `NotEntitled / PE(6050)` — the composite `=CCCL` RICs are blocked pending an LSEG PAA uplift (documented in `market-rate-service/src/main/resources/application-prod.yaml`).
- **Regulatory.** ❓ **Unverified:** no regulatory retention or rate-disclosure requirement is stated anywhere in the repo. The 10-year (3650-day) tick retention default in `RetentionProperties` is described as "per PRD" but the PRD is not in-repo. Confirm with compliance before shortening it.

## 2.4 Why this is a separate service

#### What's happening (plain English)

Every product surface in the company needs the exchange rate — the home screen, the order flow, the marketing emails, the analytics warehouse. If each of them fetched Google Finance themselves, they would each get a *slightly different* number, at a slightly different time, with a slightly different smoothing. Customers would see one rate on the home screen and a different one at checkout. So the rate is computed exactly once, in one place, and everyone reads the same published value.

#### How it works in code

The publication fan-out lives in `VanceFxRateServiceImpl.notifyObserversForVanceRatesUpdate()`:

```java
// shared-library/src/main/java/tech/vance/shared/service/impl/VanceFxRateServiceImpl.java:256-270
private void notifyObserversForVanceRatesUpdate(Map<CurrencyPair, VanceFxRate> savedVanceFxRates) {
  ...
  for (IVanceRatesUpdatedObserver observer : vanceRatesUpdateObservers) {
    try {
      observer.vanceRatesUpdated(savedVanceFxRatesRes);
    } catch (Exception e) {
      log.error("Error in observer {}. e: {}", observer.getClass().getSimpleName(), e.getMessage());
    }
  }
}
```

Five observers implement `IVanceRatesUpdatedObserver` and are auto-collected by Spring into that list — Redis V2, Redis V3, in-memory cache, historical Mongo, and analytics snapshots. Adding a new consumer of "the rate changed" is a new `@Service` implementing one method; nothing upstream changes.

#### Why it's built this way

> 💡 **Why:** observers are notified sequentially inside a per-observer try/catch. One failing consumer (say Redis is down) cannot stop the others (Mongo history still lands). The trade-off is that the fan-out is **not atomic** — after a partial failure, MySQL and Mongo can hold a rate that Redis does not, until the next 5-second cycle repairs it. Given the pipeline reruns every 5 seconds, self-healing beats transactionality here.

## 2.5 History in brief

The repo carries an unusually good written record. In chronological order, reconstructed from `documents/` and git:

| Era | What changed |
|---|---|
| **v1** | A single Spring Boot app polling Google Finance, INR-only. Traces survive in the schema: the collection `recent_forex_rate` is named for backward compatibility (`FxRateEveryXHours.java:17`), and `vance_fx_rate.actual_rate` / `max_allowed_fluctuation` are `@Deprecated`. |
| **v2 split** | Split into `api-server` + `worker` + `shared-library`. Rate processing moved behind SQS (`fx-rates-processor-queue`) so polling and processing are independent. |
| **Multi-diaspora re-arch** (`documents/multi-diaspora-fx-rearch.md`) | The implicit "everything is quoted in INR" assumption removed end-to-end. `vance_fx_rate` gained `quote_currency`; every in-memory map went from `Map<Currency, …>` to `Map<CurrencyPair, …>`; the pair set moved into the `fx_pair_registry` feature flag. Legacy INR-only API and Redis contracts were **kept frozen** and new `/v2`, `V3` shapes added alongside. Driver: launching PHP (Filipino) corridors. |
| **market-rate-service / LSEG** (`documents/MVP1_ARCHITECTURE.md`, `docs/superpowers/specs/2026-05-*`) | A third deployable added in ~May 2026 to stream LSEG real-time (RTO) ticks over WebSocket and backfill 10 years of history from LSEG DataScope Tick History. Written in phases P0–P5 with per-phase plan documents. |
| **Rate Intelligence** (2026, ongoing) | The alert/insight surface: peak-rate, event-based and time-sensitive alerts in `rate_intelligence_alerts`, plus histogram, gauges, simulator and a prediction-service widget. Actively migrating off the legacy `rate_alerts` collection. |
| **ECS → EKS migration** (🔄 done by 2026-12-21) | `4d89ff75` (on `master` 2026-12-14) deleted the ECS prod workflows. All three deployables deploy to prod London EKS through shared-lib `build.yaml@main` on every push to `master`. *First edition:* prod deployed to ECS via `aws ecs update-service`, and prod `fx-api-service` metrics carried both `platform:ecs` and `platform:eks` tags. |
| **Rebrand** | Vance → Aspora. Package names (`tech.vance.*`), the "Vance rate" domain term and the `vance_fx_rate` table all predate the rebrand and were not renamed. |

---

# 3. Glossary

Assume zero prior context. Every internal term, acronym, codename and enum value used anywhere in this document or the codebase.

| Term | Plain-English meaning |
|---|---|
| **Aspora** | The company and app. Formerly **Vance** — the old name is still all over the code (`tech.vance.*`, "Vance rate", `vance_fx_rate`). Treat *Vance* and *Aspora* as the same thing. |
| **api-server** | Gradle module producing the `fx-api-service` deployable. Serves all customer and admin HTTP. Port 5015, context path `/fx-api-service`. |
| **Backfill** | Fetching *historical* market data from LSEG DataScope Tick History to fill gaps in `market_rate_ticks`. Two modes: **BULK** (big historic catch-up) and **RECON** (small tail fills). |
| **`backfill_progress`** | Mongo collection holding one row per `(source, ric)` recording how far back-filling has got (`filledThrough`) and where it should reach (`targetThrough`). |
| **base currency** | The currency being sold. In `GBP→INR`, `GBP` is the base. Code: `CurrencyPair.base()`. |
| **BULK** | Backfill mode for large historic catch-up. Window sizes are per-RIC (`market-rate.backfill.progress.bulk-window-overrides`), tuned so one chunk stays ≤ ~25k ticks. |
| **CDC** | Change Data Capture. Debezium tails `market_rate_ticks_outbox` and streams changes into Databricks. |
| **circuit breaker** | resilience4j breaker guarding Redis writes. Config `circuit-breaker.cache`; state exposed as the `redis.circuit_breaker.state` gauge (`0` = closed/healthy, `≥1` = open). |
| **corridor** | A send route, e.g. "UK → India". Used loosely as a synonym for a currency pair. |
| **critical pairs** | The pairs for which paid market-rate validation (XE/OXR) is enabled. Config `market-rates.critical-pairs`; today `USD, AED, GBP, CAD, EUR → INR`. Deliberately narrower than the Google-fetched set because each pair costs vendor quota. |
| **CUSTOM_RATES** | Effective-provider value `custom_rates` — an operator has pinned a manual rate for this pair in the `vance_fx_rates_config_v2` feature flag. Highest priority. |
| **DataScope** | LSEG's historical tick REST product (`selectapi.datascope.lseg.com`). Source label `lseg-tickhistory`. |
| **dedup / idempotency key** | For `lseg-rto` ticks: `(meta.source, meta.ric, dateTime, bidPrice, askPrice, midPrice)`. For all other sources: `(meta.source, meta.ric, dateTime, sourceReference)`. Enforced in `IdempotentTickWriter`. |
| **DLQ** | Dead Letter Queue. An SQS queue receiving messages that failed processing too many times. |
| **effective provider** | Which of the three rate sources actually produced the published Vance rate for a pair on this cycle: `google_rates`, `market_rates` or `custom_rates`. Stored in `vance_fx_rate.effective_provider`. |
| **eventbus** | The company-wide SQS FIFO event fabric. fx-service both produces to and consumes from `eventbus-fx-service-v2-prod-01.fifo`. |
| **DAILY_RATE** | 🔄 New alert type (2026-11). A daily rate update per corridor at its configured local send time, inside a send window (default 120 min). MoEngage event `DAILY_RATE_UPDATE`. `DailyRateAlertService` checks every 60 s. |
| **EVENT_BASED** | Rate-Intelligence alert type: fire when the live rate lands within ±2% of the user's chosen threshold. 🔄 *2026-12-21:* now the **target alert**, with three states: NEAR (band from `near.lower_bound_percentage`, default 2.0), REACHED and BREACHED. Each state has its own cooldown (default 1440 min), field and MoEngage event (`TARGET_RATE_NEAR`, `_REACHED`, `_BREACHED`). Config: flag `rate_alert_trigger_config`. |
| **feature flag** | A row in the MySQL `feature_flags` table holding a JSON blob, cached in Redis for 10 minutes. This service's *entire* rate-decision configuration lives in flags, not YAML. |
| **fx-api / fx-api-service** | The customer/admin HTTP deployable. Note the **two different Datadog service names** — see [§19.6](#196-three-datadog-service-names-per-service). |
| **fx-market-rate-service** | The LSEG ingestion deployable. Port 5017, context `/market-rate-service`. |
| **`fx_pair_registry`** | The feature flag that is the single source of truth for which currency pairs exist, their Google Finance entity id, and whether they're active. |
| **fx-worker / fx-worker-service** | The scheduled-jobs + SQS-consumer deployable. Port 5016, context `/fx-worker-service`. |
| **goblin-service** | The internal order/transaction service. Reads our published rate; we call its admin API for the user's last transacted order. |
| **GOOGLE_RATES** | Effective-provider value `google_rates`. The default source: Google Finance, after peak normalisation. |
| **H2** | An in-memory SQL database embedded in each `fx-api-service` pod, holding the five downsampled rate time-series. Ephemeral — rebuilt from Mongo on every boot. |
| **HikariCP** | The JDBC connection pool. `hikaricp_connections_pending > 0` means threads are queuing for a DB connection. |
| **IA** | "Intelligent Aggregation" — the company's home-screen data-aggregation protocol. fx-service implements a provider at `POST /admin/ia/v1/query`. Our busiest endpoint. |
| **`lseg_backfill_runs`** | Mongo audit collection: one document per backfill chunk attempt. |
| **LSEG** | London Stock Exchange Group — the market-data vendor (formerly Refinitiv). Two products used: **RTO** (real-time) and **DataScope Tick History** (historical). |
| **`market_rate_ticks`** | Mongo **time-series** collection holding raw LSEG ticks. `timeField=dateTime`, `metaField=meta`, granularity `seconds`. |
| **MARKET_RATES** | Effective-provider value `market_rates` — the paid vendor rate (XE/OXR) was chosen over Google for this pair. |
| **MDC** | Mapped Diagnostic Context — SLF4J's per-thread log-context map. Carries `request_id`, `correlationId`, `user_id`, `device_id`. |
| **MoEngage** | The third-party customer-engagement platform. fx-service enqueues events; MoEngage owns actual push/email delivery. |
| **normalisation / sharp-peak absorption** | Replacing an incoming Google rate with a rolling average when it exceeds the 5-minute average by more than `max_allowed_deviation_from_average` (default `0.005` = 0.5%). |
| **OER / OXR / OpenExchangeRates** | Paid FX-rate REST vendor. Provider enum value `OPEN_EXCHANGE_RATE`. |
| **outbox** | `market_rate_ticks_outbox` — a plain (non-time-series) Mongo collection mirroring each persisted tick, for Debezium CDC. TTL 72h. |
| **PEAK_RATE** | Rate-Intelligence alert type. 🔄 *2026-12-21 (`PeakRateRule`, `44f0f4e7`):* fire when the rate is ≥ its 30-day max **and** ≥ 1.005 × its 30-day average. *First edition:* within 3% of its 7-day high and above its 30-day average. |
| **prediction-service** | Internal service serving rate-prediction "contests". Called inline from `GET /rate-intelligence` with a hard 3s budget; the widget hides on failure. |
| **provider** (ambiguous!) | Used for three different things: the *rate source* (`FxRateProvider`: GOOGLE / MARKET_RATES / CUSTOM_RATES), the *market-data vendor* (`MarketFxRateProvider`: XE_COM / GOOGLE / OPEN_EXCHANGE_RATE), and the *tick vendor* (`meta.provider` = `lseg`). Read carefully. |
| **quote currency** | The currency being bought. In `GBP→INR`, `INR` is the quote. Code: `CurrencyPair.quote()`. |
| **Rate Intelligence** | The product surface at `/rate-intelligence` — gauges, histogram, simulator, prediction widget, and the three alert types. |
| **RECON** | Backfill mode for small tail fills. Fixed `PT5M` window. Selected when the gap to now is under `recon-tail-threshold` (`PT2H`). |
| **RIC** | Reuters Instrument Code — LSEG's instrument identifier, e.g. `GBP=`, `INR=`, `EURGBP=R`, `INR=IN`. Validated by the `Ric` record (non-blank, ≤32 chars). |
| **RTO** | Real-Time Optimized — LSEG's streaming WebSocket product. Source label `lseg-rto`. |
| **`sourceReference`** | A synthesised per-tick id: `"<source>:<rcv_epoch_ms>:<seq>"`. LSEG sends no tick-level identifier, so we make one. |
| **service token** | A shared secret in the `token` HTTP header, checked by `@ServiceTokenAuthorizer`. Value from the `security.token` property (Secrets Manager key `service.token`). |
| **`fx-admin` role token** | A second, role-scoped token checked by `@FxAdminAuthorizer` (property `fx-admin.role-token`, secret key `FX_ADMIN_TOKEN`). Falls back to the service token — transitional. |
| **snapshot mode** | The default RTO request mode: one batch `Streaming:false` request per interval (default `PT1M`) returning a full image per RIC, instead of LSEG pushing ~3 conflated deltas/sec/RIC. |
| **sustaining** | Once market rates are selected for a pair, keep using them for `sustain_rates_after_switching_for_minutes` regardless of conditions, to stop the effective provider oscillating. |
| **TIME_SENSITIVE** | Rate-Intelligence alert type: fire once a day if today's day-of-month is inside the user's `[calendar_start_day, calendar_end_day]` window. |
| **Vance rate** | The final, published, customer-facing rate for a pair. The output of the whole pipeline. Column `vance_fx_rate.vance_rate`. |
| **Wise** | Competitor whose public comparison API we call for rate benchmarking in the rate-logging job. |
| **XE / XE_COM** | Paid FX-rate REST vendor (xe.com). |

## Enum values at a glance

| Enum | Values |
|---|---|
| `Currency` | `GBP, AED, USD, CAD, EUR, AUD, SGD, INR` + 39 converter-only currencies (`BRL, QAR, CLP, THB, VND, PLN, RON, NGN, ILS, DKK, HKD, MAD, TRY, CZK, SAR, PEN, PKR, KRW, KWD, ARS, BDT, COP, SEK, IDR, KES, CHF, ISK, ZAR, RUB, JPY, NZD, MYR, DZD, PHP, HUF, CNY, MXN, EGP, LKR, NOK`) |
| `TimeSpan` | `ONE_DAY, FIVE_DAYS, ONE_MONTH, SIX_MONTHS, ONE_YEAR` |
| `FxRateProvider` | `GOOGLE, MARKET_RATES, CUSTOM_RATES` |
| `MarketFxRateProvider` | `XE_COM, GOOGLE, OPEN_EXCHANGE_RATE` (active set for fetching = `XE_COM, OPEN_EXCHANGE_RATE`) |
| `EffectiveFxProvider` (String constants) | `google_rates, market_rates, custom_rates` |
| `RateAlertType` (legacy) | `DAILY_ALERT, RATE_ALERT` |
| `RateAlertChannel` | `PUSH_NOTIFICATION, EMAIL, WHATS_APP` |
| `RateIntelligenceAlertType` | `PEAK_RATE, EVENT_BASED, TIME_SENSITIVE` |
| `RateIntelligenceEventType` | `GBP_INR_RATE, AED_INR_RATE, EUR_INR_RATE, USD_INR_RATE, GBP_INR_PEAK_RATE, AED_INR_PEAK_RATE, EUR_INR_PEAK_RATE, USD_INR_PEAK_RATE` |
| `FxRatesEventType` | `GOOGLE_RATES_PUBLISHED` |
| `TickType` | `QUOTE, TRADE, UNKNOWN` |
| `BackfillProgress.Mode` | `BULK, RECON` |
| `Country` | `GB, AE, US, IE, SG, SE, DE, FR, CA, ES, IT, NL, PT` |
| Streamer FSM ordinals (gauge `market_rate_streamer_state`) | `0=INIT, 1=AUTH, 2=WS_OPEN, 3=SUBSCRIBE, 4=STREAMING, 5=RECOVER` |

---

# 4. Where this service sits (system context)

## 4.1 The picture

#### What's happening (plain English)

fx-service sits between **the outside world's opinion of what a currency is worth** and **everything inside Aspora that needs a price**.

On the left are three price sources it *pulls* from (Google Finance, XE.com, OpenExchangeRates) plus one it *streams* from (LSEG). On the right are the app, the order service, the notification platform and the data warehouse, all of which *consume* the one number fx-service decides on. In the middle sit the three stores it writes to: MySQL for the current rate, MongoDB for history, and Redis for the fast read path everyone else uses.

```mermaid
flowchart LR
    subgraph EXT["External vendors"]
        GOOG["Google Finance<br/>batchexecute"]
        XE["XE.com<br/>/convert_from"]
        OXR["OpenExchangeRates<br/>/latest.json"]
        WISE["Wise<br/>comparison API"]
        LSEGRT["LSEG RTO<br/>WebSocket (WSS)"]
        LSEGTH["LSEG DataScope<br/>Tick History REST"]
        MOE["MoEngage<br/>engagement platform"]
        SLACK["Slack<br/>chat.postMessage"]
        MIX["Mixpanel"]
    end

    subgraph FX["fx-service (3 deployables)"]
        WORKER["fx-worker-service<br/>1 pod"]
        API["fx-api-service<br/>3 pods"]
        MRS["fx-market-rate-service<br/>1 pod"]
    end

    subgraph STORE["Datastores"]
        MYSQL[("MySQL<br/>vance_fx_rate")]
        MONGO[("MongoDB 'appserver'<br/>16 collections")]
        REDIS[("Redis<br/>rate cache")]
        H2[("H2 in-memory<br/>per api pod")]
    end

    subgraph INT["Internal Aspora services"]
        GOBLIN["goblin-service<br/>orders"]
        USERSVC["user-service<br/>user-vault"]
        PRED["prediction-service"]
        APPSRV["app-server / home screen"]
        MOBILE["iOS / Android app"]
        KAFKA["Kafka<br/>prod-events-rate-alerts"]
        DBX["Databricks<br/>via Debezium CDC"]
    end

    GOOG -->|"POST /_/GoogleFinanceUi/data/batchexecute every 5s"| WORKER
    XE -->|"GET /convert_from every 10min"| WORKER
    OXR -->|"GET /latest.json every 10min"| WORKER
    WISE -->|"comparison, rate-logging job"| WORKER
    LSEGRT -->|"tick frames"| MRS
    LSEGTH -->|"gzip CSV extractions"| MRS

    WORKER -->|"vance_fx_rate upsert"| MYSQL
    WORKER -->|"global_forex_rate, forex_rate,<br/>market_rates, vance_rate_snapshots"| MONGO
    WORKER -->|"GLOBAL_:vance_fx_rates_v3 SETEX 60s"| REDIS
    WORKER -->|"MoengageEventMessage"| MOE
    WORKER -->|"rate-update events"| KAFKA
    WORKER -->|"alerts"| SLACK
    WORKER -->|"analytics"| MIX

    MRS -->|"market_rate_ticks (time-series)<br/>market_rate_ticks_outbox"| MONGO
    MONGO -.->|"Debezium CDC on outbox"| DBX

    API -->|"reads"| MYSQL
    API -->|"reads"| MONGO
    API -->|"seeds from Mongo at boot"| H2
    API -->|"GET /user-vault/admin/api/v1/user/by-external-id"| USERSVC
    API -->|"POST /goblin-service/admin/order/unified/query/single"| GOBLIN
    API -->|"GET /prediction/api/v1/me/contests"| PRED

    MOBILE -->|"GET /rates, /rate-intelligence, /alert"| API
    APPSRV -->|"POST /admin/ia/v1/query"| API
    GOBLIN -->|"reads rate"| REDIS
    MOE -->|"push / email / WhatsApp"| MOBILE
```

**What to look at:** notice that **nothing calls fx-worker-service over HTTP** except its own health check. The worker is driven entirely by clocks and queues. Notice too that `goblin-service` — the money path — reads the rate from **Redis**, not from our API. That is why a Redis outage is more serious for the business than an fx-api outage.

#### How it works in code

Outbound HTTP clients all live under `shared-library/src/main/java/tech/vance/shared/client/`:

| Client class | Target |
|---|---|
| `google_fx/impl/GoogleFxClientImpl` | `https://www.google.com/finance/_/GoogleFinanceUi/data/batchexecute?rpcids=Ba1tad` |
| `xe_com/impl/XeComClientImpl` | XE.com (`xe-com-client.base-url`) |
| `open_exchange/impl/OpenExchangeRateClientImpl` | OpenExchangeRates (`open-exchange-rate-client.base-url`) |
| `wise/WiseClient` | `https://api.wise.com` |
| `user_service/UserServiceClient` | `${user-service-host}/user-vault/admin/api/v1/user/by-external-id` |
| `goblin/GoblinServiceClient` | `${goblin-service.base-url}/admin/order/unified/query/single` |
| `prediction/PredictionServiceClient` | `${PREDICTION_SERVICE_BASE_URL}/api/v1/me/contests` |
| `slack/SlackClient` | `https://slack.com/api` |
| `message_broker/brokers/sqs/Sqs` | AWS SQS |

LSEG clients live in `market-rate-service`: `sources/lseg/client/LsegAuthClient`, `LsegServiceDiscoveryClient`, and `backfill/tickhistory/lseg/client/TickHistoryClient`.

> ⚠️ **Gotcha:** every outbound HTTP call goes through Spring's `RestTemplate`, configured by `RestTemplateConfigManager`. This contradicts the org-wide guideline in `/Users/apple/code/java/CLAUDE.md` ("Use OkHttp (not RestTemplate) for all service-to-service HTTP clients"). OkHttp *is* on the classpath (pulled by `mixpanel-java`), but no fx-service client uses it. Don't "fix" this casually — the per-client timeout budgets in `rest-template.rest-templates.*` are load-bearing.

## 4.2 Dependency table

| Dependency | Direction | Protocol | What we use it for | If it's down | Timeout / retry | Owner |
|---|---|---|---|---|---|---|
| **Google Finance** | outbound | HTTPS POST (`batchexecute`) | Primary rate source, polled every 5s | `GoogleFxClientImpl` throws → `seedForexRates` logs and returns. No new `global_forex_rate` rows. If Google stays absent past `vance_rates_staleness_threshold` (default 15 min) the calculator falls back to MARKET_RATES for pairs that have one. Otherwise the last stored rate keeps serving. | Default template: 15s connect / 15s response, **0 retries** | External (unofficial endpoint — see [§19.7](#197-the-primary-rate-source-is-an-undocumented-google-endpoint)) |
| **XE.com** | outbound | HTTPS GET | Market-rate cross-check, every 10 min, 5 critical pairs | `fetchAllProviders` catches per-provider and continues with OXR only. Both failing → `MarketRateProviderException`, job logs and exits; snapshots go stale. | Default template 15s, 0 retries | External (paid) |
| **OpenExchangeRates** | outbound | HTTPS GET | Market-rate cross-check, every 10 min, 5 critical pairs | Same as XE | Default template 15s, 0 retries | External (paid) |
| **LSEG RTO** | outbound | WSS (`tr_json2` subprotocol) | Real-time tick stream | `AbstractStreamSupervisor` reconnects with exponential backoff (1s → cap 60s). Tick writing stops; the customer-facing rate is **unaffected** (LSEG does not feed the Vance rate today). | Connect timeout 10s; backoff 1s doubling to 60s | External (LSEG) |
| **LSEG DataScope Tick History** | outbound | HTTPS (POST → poll → GET) | 10-year historical backfill | `BackfillWorker` records failure on the `backfill_progress` row, increments `consecutiveFailures`, schedules `nextAttemptAt` with jitter. After `stuck-threshold` (5) `BackfillAlertSink.onProgressStuck` fires. | `extraction-timeout PT15M`, `poll-interval PT10S`; retry max 5, initial PT10S, ×2, cap PT5M, jitter 0.2 | External (LSEG) |
| **Wise** | outbound | HTTPS | Competitor rate comparison in the rate-logging job | Rate-logging entries lose the Wise comparator. No customer impact. | Default template 15s | External |
| **user-service (user-vault)** | outbound | HTTPS GET | Resolve user → country (drives base currency) | `GET /rates/{base}`, `GET /rate-intelligence`, `GET /rate-intelligence/rate-alert` all fail — they call `userResource.getUserFromRequestContext(userId)` before anything else. | Default template 15s | Internal |
| **goblin-service** | outbound | HTTPS POST | "Your last transaction" card on Rate Intelligence | ❓ **Unverified** whether `buildLastTransactedOrder` swallows the failure. Its p99 is 191.5 ms — the largest single contributor to the `/rate-intelligence` p99 of 263.8 ms. | Default template 15s (**not** given a dedicated budget) | Internal |
| **prediction-service** | outbound | HTTPS GET | Rate-prediction widget on Rate Intelligence | Widget hides, one WARN logged. Explicitly designed to degrade. | **Dedicated budget:** 2s connect / 3s response, pool 20 | Internal |
| **MoEngage** | outbound | via `EventQueueManager` (monitoring-commons) | All customer notifications | Alerts stop being delivered. Silent to the user. | ❓ Unverified — owned by `tech.vance.commons:monitoring-commons` | Internal platform |
| **Mixpanel** | outbound | HTTPS | Product analytics | Analytics gap only. | ❓ Unverified | Internal platform |
| **Slack** | outbound | HTTPS (`chat.postMessage`) | Operator alerts (provider switch, circuit breaker, rate logging) | Operators lose the narrative feed. Datadog monitors are unaffected. | Dedicated `slack` executor: core 3 / max 10 / queue 100 | External |
| **MySQL (Aurora/RDS)** | outbound | JDBC | `vance_fx_rate`, `feature_flags`, `rate_logging*`, `user` | **Total outage.** The rate cannot be read or written; the feature-flag cache expires after 10 min and config falls back to code defaults. | Hikari: pool 15, connect 30s, idle 30s, max-lifetime 2000s | Internal platform |
| **MongoDB** | outbound | Mongo wire | All history, alerts, ticks | Rate *calculation* survives (MySQL + Redis), but history, alerts and the H2 seed break. | ❓ Unverified — driver defaults | Internal platform |
| **Redis (ElastiCache)** | outbound | Jedis | Published rate (the read path for goblin), feature-flag cache, rate-histogram cache | **Highest business impact.** Writes are circuit-broken (`CircuitBreakerType.CACHE`) so the pipeline keeps running, but downstream consumers see a stale/absent rate after the 60s TTL. | timeout 300ms, connect 2000ms; pool max-active 50 / min-idle 15 / max-wait 2s; breaker: 50% failure rate over 30 calls, 2 min open | Internal platform |
| **AWS SQS** | both | HTTPS | 3 FIFO queues (see [§9](#9-async-surface-queues-events-schedulers)) | `fxRatesPublisherService.pushFxRates` throws → `GlobalForexRateServiceImpl` **falls back to in-process processing**, so the pipeline survives an SQS outage. | SDK defaults | AWS |
| **AWS Secrets Manager** | inbound (boot) | `spring.config.import` | All credentials | Pod cannot start. | Boot-time only | AWS |
| **AWS SSM Parameter Store** | inbound (boot + 1 min poll) | `spring.config.import` | The LSEG RIC list (market-rate-service only) | Import is `optional:` — a missing path costs runtime editability, not boot. | Poll `PT1M`, strategy `refresh` | AWS |
| **Kafka** | outbound | Kafka producer | `prod-events-rate-alerts` topic, rate-update events | ❓ Unverified consumer. Producer failure is logged. | ❓ Unverified | Internal platform |

**How to read this table:** the "If it's down" column is ordered roughly by blast radius. Redis and MySQL are the two that turn into customer-visible incidents fastest. Every external *rate vendor* has a fallback path; the *datastores* do not.

---

# 5. Architecture overview

## 5.1 Runtime shape

#### What's happening (plain English)

Three separate programs run in production, built from one repository.

- **The worker** is the engine room. Exactly one copy runs. It wakes up every five seconds, asks Google what the rates are, does the maths, and writes the answer everywhere it needs to go. It also runs about a dozen other clocks: refreshing chart data, checking alerts, pulling paid vendor rates every ten minutes.
- **The API** is the shop front. Three copies run behind a load balancer. They never compute a rate — they only read what the worker wrote, plus a little assembly work for the Rate Intelligence screen.
- **The market-rate service** is a separate recorder. One copy runs. It holds a WebSocket open to LSEG, writes raw interbank ticks into a time-series store, and separately grinds through a ten-year historical backfill in the background.

They share one Gradle library (`shared-library`) that holds all the entities, repositories, clients and the rate-decision logic — which is why the worker and API can both talk about "the Vance rate" without duplicating code.

#### How it works in code

```
settings.gradle
  rootProject.name = 'fx-service'
  include 'api-server'          → fx-api-service          port 5015  ctx /fx-api-service
  include 'worker'              → fx-worker-service       port 5016  ctx /fx-worker-service
  include 'market-rate-service' → fx-market-rate-service  port 5017  ctx /market-rate-service
  include 'shared-library'      → library only (bootJar disabled)
```

`shared-library/build.gradle:` the last two lines are the whole story:

```groovy
// Disable bootJar for library module - this is critical!
tasks.named('bootJar') { enabled = false }
tasks.named('jar')     { enabled = true }
```

`market-rate-service` is **dual-purpose** — it produces both a plain `jar` (historically consumed by api-server) and a `bootJar` with classifier `boot`:

```groovy
// market-rate-service/build.gradle
bootJar { archiveBaseName = 'market-rate-service'; archiveClassifier = 'boot' }
jar     { enabled = true; archiveBaseName = 'market-rate-service' }
```

Component-scan scope differs sharply per module and this matters:

| Module | `scanBasePackages` |
|---|---|
| `ApiServerApplication` | `tech.vance.apiserver`, `tech.vance.shared`, `tech.vance.commons.metrics` |
| `WorkerApplication` | `tech.vance.worker`, `tech.vance.shared`, `tech.vance.commons.metrics` + `@EnableMongoAuditing` |
| `MarketRateServiceApplication` | `tech.vance.marketrate`, **`tech.vance.shared.marketrate`**, `tech.vance.shared.exception`, `tech.vance.commons.metrics` + `@Import(AuthorizationAspect.class)` + `@EnableMongoRepositories` + `@EnableScheduling` |

#### Why it's built this way

> 💡 **Why the narrow scan in market-rate-service:** the javadoc on `MarketRateServiceApplication` (lines 18-24) records that a broad `tech.vance.shared` scan caused **four separate context-load failures** during the P4 smoke test — Hikari, JPA, Slack channels and circuit-breaker beans that the streamer does not need. Only `tech.vance.shared.marketrate` is self-contained. The auth aspect is pulled in by an explicit single-class `@Import` rather than widening the scan.

> ⚠️ **Gotcha:** market-rate-service also sets `app.jpa.enabled: false` in its `application.yaml`, which disables `PrimaryDataSourcesConfig`, `FeatureFlagServiceImpl` and `FxRatesConfigManager` via `@ConditionalOnProperty`. **market-rate-service cannot read feature flags.** If you add a flag-driven behaviour there, it will silently no-op.

## 5.2 Tech stack and versions

| Layer | Choice | Version |
|---|---|---|
| Language | Java | 21 (`sourceCompatibility = VERSION_21`) |
| Framework | Spring Boot | 3.1.5 |
| Build | Gradle multi-project | wrapper in repo |
| Formatting | Spotless + palantir-java-format (GOOGLE style) | 6.20/6.21, palantir 2.39.0 — `compileJava.dependsOn spotlessJavaApply` on api-server & market-rate-service |
| ORM | Spring Data JPA / Hibernate | Boot-managed; `ddl-auto: none` |
| SQL (primary) | MySQL Connector/J | 8.2.0 |
| SQL (secondary) | H2 in-memory | Boot-managed, `hbm2ddl.auto: update` |
| Document store | Spring Data MongoDB | Boot-managed |
| Cache | Jedis (`client-type: jedis`) | Boot-managed |
| Resilience | resilience4j | **`-spring-boot2` 2.2.0** in shared-library, **`-spring-boot3` 2.2.0** in api-server & market-rate-service |
| Metrics | Micrometer + `micrometer-registry-prometheus` + `tech.vance.commons:metrics-commons` | 3.3.5 |
| Messaging | AWS SDK v2 `sqs` (BOM `software.amazon.awssdk:bom:2.29.52`), AWS SDK v1 sns/sqs (BOM `1.12.788`), `spring-cloud-aws` 3.3.0 | |
| WebSocket | `spring-boot-starter-websocket` (raw WS, **not** the LSEG EMA SDK) | Boot-managed |
| CSV | `commons-csv` | 1.10.0 |
| JWT | jjwt | 0.12.3 |
| Analytics | `mixpanel-java` | 1.5.1 |
| PDF | iText 7 + html2pdf (api-server) | 8.0.2 / 4.0.1 |
| Tracing | 🔄 None in the image since `5d47e0e3` (on `master` 2026-12-14). First edition: Datadog Java agent | 1.56.1 at the first edition |
| Internal libs | `tech.vance.commons:{springboot,msg,core,eventbus-producer,monitoring,metrics}-commons` | 🔄 `javaCommonsVersion` **3.5.3** in all modules (was 3.0.2; metrics 3.3.5) |
| Internal libs | `tech.vance.commons:{ia,ui}-commons` | 🔄 **2.8.12** in api-server and shared-library. market-rate-service stays at 2.3.34 |
| Containers | 🔄 `441250065216.dkr.ecr.ap-south-1.amazonaws.com/golden-base-images/java-runtime:21` (JRE; `bd9c8224`). First edition: `eclipse-temurin:21-jdk` | |

> 🔥 **Incident risk — the resilience4j split.** `shared-library` declares `resilience4j-spring-boot2`; api-server and market-rate-service declare `-spring-boot3`. Both starters auto-configure a bean named `spelResolver`, and Spring 6 refuses to override — the context fails to load. Both consuming modules work around it, but *differently*: api-server uses a global `configurations.all { exclude … 'resilience4j-spring-boot2' }`; market-rate-service excludes it only on the `project(':shared-library')` dependency. **The worker does neither** — it has no explicit resilience4j dependency and inherits boot2 transitively. Adding `-spring-boot3` to the worker without an exclude will break its boot.

## 5.3 Layering

```mermaid
flowchart TD
    subgraph L1["Entry layer"]
        C["@RestController<br/>controller/, admin/, read/, ia/"]
        J["@Scheduled jobs<br/>worker/jobs/"]
        Q["SqsMessageReceiver / EventHandler<br/>worker/consumer/"]
        S["StreamerStarter<br/>market-rate-service"]
    end
    subgraph L2["Service layer"]
        SVC["*Service / *ServiceImpl<br/>orchestration, no HTTP types"]
        CALC["VanceFxRatesCalculator<br/>pure static decision logic"]
        OBS["IVanceRatesUpdatedObserver x5<br/>publication fan-out"]
    end
    subgraph L3["Integration layer"]
        CLI["client/*<br/>RestTemplate wrappers"]
        BRK["message_broker/<br/>Sqs wrapper"]
        FF["FeatureFlagService<br/>+ FxRatesConfigManager"]
    end
    subgraph L4["Persistence layer"]
        REPO["Spring Data repositories<br/>repository/, repository/primary/, repository/secondary/"]
        ENT["entities<br/>entity/, entity/primary/, entity/secondary/, marketrate/entity/"]
    end
    C --> SVC
    J --> SVC
    Q --> SVC
    S --> SVC
    SVC --> CALC
    SVC --> OBS
    SVC --> CLI
    SVC --> BRK
    SVC --> FF
    SVC --> REPO
    OBS --> REPO
    REPO --> ENT
```

**What to look at:** `VanceFxRatesCalculator` is deliberately a `final`-ish utility with a private constructor and **only static methods** — no Spring, no I/O. Every input is a parameter. That is what makes the rate decision unit-testable and reasoning-friendly; everything stateful lives one layer up in `VanceFxRateServiceImpl`.

## 5.4 Request lifecycle (fx-api-service)

#### What's happening (plain English)

A request from the phone arrives at the load balancer, gets a trace id stamped on it, gets its user id pulled out of the JWT, runs through the controller, and comes back. Admin requests skip the JWT step entirely and are instead checked against a shared secret at the method level.

#### How it works in code

```mermaid
sequenceDiagram
    participant App as iOS/Android
    participant ALB as ALB / Ingress
    participant Tomcat
    participant UF as UniqueIdFilter
    participant AM as AuthenticationMiddleware
    participant Aspect as AuthorizationAspect
    participant Ctl as Controller
    participant Svc as Service
    participant DB as MySQL / Mongo / H2 / Redis

    App->>ALB: GET /fx-api-service/rates/GBP<br/>Authorization: <JWT>, x-request-id, x-device-id
    ALB->>Tomcat: forward
    Tomcat->>UF: doFilterInternal
    UF->>UF: MDC.put(request_id, device_*, app_*)<br/>echo x-request-id on response
    UF->>AM: chain
    AM->>AM: isOpenEndpoint? /health /actuator /admin<br/>/alert/order /webhooks/ /rate-intelligence/forex/rates-v2
    AM->>AM: else base64-decode JWT payload → claims.sub<br/>MDC.put(user_id)
    AM->>Ctl: chain
    Ctl->>Aspect: (only if @ServiceTokenAuthorizer / @FxAdminAuthorizer)
    Aspect->>Aspect: compare `token` header to security.token / fx-admin.role-token
    Aspect->>Ctl: proceed
    Ctl->>Svc: call
    Svc->>DB: read
    DB-->>Svc: rows
    Svc-->>Ctl: DTO
    Ctl-->>App: 200 JSON (snake_case)
    Note over UF: finally { MDC.clear() }
```

Filter order and the open-endpoint list are in `AuthenticationMiddleware.isOpenEndpoint()` (`shared-library/.../server/security/AuthenticationMiddleware.java:83-94`):

```java
List<String> unAuthorizedUrls = List.of(
    AppConstants.API_SERVICE_URL + "/health",
    AppConstants.API_SERVICE_URL + "/webhooks/",
    AppConstants.API_SERVICE_URL + "/alert/order",
    AppConstants.API_SERVICE_URL + "/admin",
    AppConstants.API_SERVICE_URL + "/actuator",
    AppConstants.API_SERVICE_URL + "/rate-intelligence/forex/rates-v2",
    AppConstants.WORKER_SERVICE_URL + "/health",
    AppConstants.WORKER_SERVICE_URL + "/actuator");
return unAuthorizedUrls.stream().anyMatch(request.getRequestURI()::contains);
```

#### Why it's built this way

> ⚠️ **Gotcha:** the match is `contains`, not `startsWith`. Any URI that merely *contains* `/admin` anywhere bypasses JWT authentication — and `isAdminEndpoint()` (line 59-62) reinforces this with `uri.contains("/admin")`. This is intentional (admin endpoints authenticate with a token, not a JWT) but it means **a new customer-facing path with the substring `/admin` in it would silently become unauthenticated.** Never put `admin` in a customer path segment.

> ⚠️ **Gotcha:** `AuthenticationMiddleware.getUserId` **does not verify the JWT signature.** It splits on `.`, base64-decodes the payload, and reads `sub` (lines 102-111). Anyone who can reach the pod directly can forge a user id. This is only safe because the ALB/ingress in front terminates real authentication. Do not expose these pods outside the mesh.

> 💡 **Why `/rate-intelligence/forex/rates-v2` is open:** it takes base and quote from the path and reads nothing user-specific, so it needs no identity. The rest of `/rate-intelligence/*` does need identity (it resolves the user's country) and is *not* on the list.

## 5.5 Concurrency model

| Pool | Where | Size | Purpose |
|---|---|---|---|
| Tomcat worker threads | api-server, worker, market-rate-service | Boot default (200 max) | HTTP |
| `global-fx-rates-cron` scheduler | worker | **pool-size 1**, prefix `fx-rate-critical-`, graceful shutdown, `AbortPolicy` on rejection | The 5-second Google poll, and *only* that |
| `spring.task.scheduling.pool.size` | worker | **20** | All other `@Scheduled` methods |
| `default` executor | all | core 2 / max 8 / queue 100 | `@Async` work |
| `slack` executor | all | core 3 / max 10 / queue 100 | Slack posts, kept off the default pool |
| SQS pollers | worker | `fx-rates-processor-queue` 1, `fx-sync-request-queue` 1, `eventbus-queue` **5** | Message consumption |
| `streamer-standby-poller` | market-rate-service | 1 daemon thread | HA lease polling (only when `ha.enabled=true`; currently **false** in prod) |
| Backfill scheduler | market-rate-service | `@Scheduled(cron = "*/30 * * * * *")` on the shared pool | Progress-driven backfill advance |

> 💡 **Why the 5-second cron gets a dedicated single-thread pool with `AbortPolicy`:** if the Google poll ever takes longer than 5 seconds, you want the *next* tick to be rejected loudly, not silently queued behind it (which would build an unbounded backlog and publish rates in the wrong order). `CustomCronSchedulerFactory.createScheduler` sets `new ThreadPoolExecutor.AbortPolicy()` explicitly. Measured mean duration of `fx.google.seed_rates` is **61.7 ms** with a 30-day max of **7.07 s** — so it *has* overrun the 5s budget at least once in the window.

## 5.6 Architecture decisions (ADR-style summary)

| # | Decision | Why | Consequence if changed |
|---|---|---|---|
| A1 | Rate computation lives in the **worker**, never the API | Single-writer semantics; the normalisation window is JVM-local static state | Running the pipeline in >1 JVM produces divergent smoothing. The removed `/admin/fx-rates/force-sync` endpoint is a comment in `AdminController.java:100-102` explaining exactly this. |
| A2 | Poll → **SQS** → process, rather than poll-and-process inline | Decouples fetch failures from processing failures; SQS gives retry + DLQ | Removing SQS removes the retry buffer. Note the inline **fallback** already exists (`publishFxRatesEventOrFallBack`) so SQS is not a hard dependency. |
| A3 | All rate-decision config in **feature flags**, not YAML | Thresholds must be changeable in seconds during a market event, without a deploy | Moving thresholds to YAML means a deploy per tweak. |
| A4 | The pair set lives in **one** flag (`fx_pair_registry`) carrying both `google_id` and `active` | Decision D14/D15: the `active ⊆ google-capable` invariant becomes structurally impossible to violate because both fields are in the same record | Splitting them back into two lists reintroduces the NPE class that D14 was written to kill. |
| A5 | Legacy INR-only API/Redis contracts **frozen**, new `/v2` + `V3` added alongside | Decision D7/D8: zero client coordination needed to ship multi-quote | You must dual-write until every consumer migrates. Live today. |
| A6 | Downsampled chart series in **in-memory H2**, per API pod | Chart reads are hot and tiny; H2 gives SQL aggregation at RAM speed with zero shared-DB load | H2 is ephemeral — every pod rebuilds it from Mongo on boot (`@PostConstruct initializeInMemoryForexRates`). Pods can briefly disagree. |
| A7 | Tick prices stored as **Decimal128, never Double** | Mongo serialises Decimal128 natively with no precision loss; a `Double` FX price is a correctness bug | Changing to Double silently corrupts prices. |
| A8 | `market_rate_ticks` is a Mongo **time-series** collection, created **out of band** | The service *verifies* the collection/index shape at boot and refuses to start if it's wrong (`MarketRateMongoConfig.verifyCollections`); DBAs own creation via `documents/mongo/market_rate_ticks_provision.js` | A fresh environment must be provisioned before first boot or the pod crash-loops. |
| A9 | RTO runs in **snapshot mode**, not streaming | Streaming pushes ~3 conflated deltas/sec/RIC — impractical write volume, and partial deltas carry nulls. Snapshot = one batch `Streaming:false` request per `PT1M` returning full images. | Switching to `streaming` multiplies write volume by orders of magnitude. |
| A10 | market-rate-service runs as **exactly one instance**, HA off | Comment in `application-prod.yaml`: "the streamer has no HA leader-election (ha.enabled=false) — market-rate-service MUST run as exactly ONE instance, else each pod opens its own LSEG WS and double-writes ticks." The `MongoLeaseLock` machinery exists and is tested but is switched off. | Scaling to 2 replicas duplicates ticks (dedup catches identical ones, but burns quota and write throughput). |
| A11 | The LSEG RIC list is an **SSM parameter**, not a secret, and reloads at runtime | It isn't a credential, and a write API can be IAM-scoped to that single parameter path | Moving it into the service secret couples RIC edits to credential-write permission. |
| A12 | `RicListGuard` **rejects list shrinkage** unless an explicit allow flag is set | A fat-fingered parameter edit that drops RICs would silently stop ingestion for them; staleness is preferred over silent data loss | Removing the guard makes RIC removal a one-keystroke outage. |

---

# 6. Codebase tour

## 6.1 Directory tree

```
fx_service_V2/
├── settings.gradle                     Declares the 4 Gradle modules
├── gradlew, gradle/                    Gradle wrapper
├── CLAUDE.md                           Repo-level agent instructions (skills index)
├── SERVICE_DOCUMENTATION.md            Older service doc (predates this one)
├── README_MARKET_RATE_HISTORY_API.md   Contract doc for POST /admin/market-rates/history
├── fx-api-dashboard.json               Datadog dashboard export (api)
├── fx-worker-dashboard.json            Datadog dashboard export (worker)
├── setup.sh                            One-liner dev bootstrap
│
├── .github/workflows/
│   ├── deploy-fx-api-prod.yml                       master push → ECS (api)
│   ├── deploy-fx-worker-prod.yml                    master push → ECS (worker)
│   ├── deploy-fx-market-rate-prod.yml               master push → ECS (market-rate)
│   ├── deploy-fx-api-service-eks-prod-london.yml    master push → EKS (api) via shared-lib workflow
│   └── tests.yml                                    PR → ./gradlew :api-server:test :worker:test :shared-library:test
│
├── docker/
│   ├── api-server/{Dockerfile-prod,-stage,-new}
│   ├── worker-server/{Dockerfile-prod,-stage,-new}
│   └── market-rate-service/{Dockerfile-prod,-stage,-new}
│
├── alerts/fx-service/monitors.json     Monitor definitions (source for the Datadog monitors)
│
├── documents/                          Long-form design + ops docs (READ THESE)
│   ├── MVP1_ARCHITECTURE.md            market-rate-service component diagram
│   ├── multi-diaspora-fx-rearch.md     THE pair-aware re-architecture record (decisions D1–D17)
│   ├── MARKET_RATE_READ_API_CONTRACT.md
│   ├── PROD_MONGO_TS_SETUP.md          How the time-series collection is provisioned
│   ├── LSEG_API_VALIDATION.md, LSEG_FIELD_LEGEND.md
│   ├── RTO_SNAPSHOT_CARRYFORWARD_TRD.md
│   ├── rate-intelligence-inr-coupling-audit.md
│   ├── currency-config-sop.md          SOP for adding/enabling a currency pair
│   ├── insert-fx-pair-registry.sql     Seed SQL for the fx_pair_registry flag
│   └── mongo/market_rate_ticks_provision.js   Run-once Mongo provisioner
│
├── docs/superpowers/{plans,specs}/     Phase-by-phase implementation plans (P0–P5, outbox CDC)
│
├── local-dev/                          Boot-smoke harness (docker-compose + boot scripts)
│   ├── docker-compose.yml              MySQL + Mongo + Redis
│   ├── boot-{worker,api-server,market-rate-service}.sh
│   ├── configs/*.yaml                  Local overlays — deliberately OUTSIDE src/main/resources
│   └── mysql-init/01-feature-flags.sql
│
├── .claude/skills/                     Repo-local agent skills (metrics, dashboards, currency config)
│
├── shared-library/     ← 345 source files. Everything reusable.
├── api-server/         ← 58  source files. HTTP surface.
├── worker/             ← 24  source files. Clocks + queues.
└── market-rate-service/← 83  source files. LSEG ingestion.
```

## 6.2 `shared-library` — where most of the code lives

| Package | One-line purpose |
|---|---|
| `adapter/` | `MarketRateProviderAdapter` + XE / OpenExchange implementations — normalise vendor responses into `MarketRateData`. |
| `analytics/` | Mixpanel + MoEngage config and the `EventConstants` catalogue of analytics event names. |
| `assets/` | `AppAssets` — CDN URLs for country flags and icons used in Rate Intelligence UI blocks. |
| `client/` | Every outbound HTTP client: `google_fx`, `xe_com`, `open_exchange`, `wise`, `goblin`, `prediction`, `user_service`, `slack`, and `message_broker` (SQS). |
| `config/` | `MarketRateConfig` (critical-pairs binding), `RateAnalyticsConfig`, DB datasource configs, event producer config. |
| `constants/` | `AppConstants` (context paths), `BeanConstants` (qualifier names), `EffectiveFxProvider` (the three provider strings). |
| `dto/` | All request/response/event DTOs. Sub-packages: `alert/`, `common/`, `enums/`, `event/`, `rate_intelligence/` (33 UI DTOs), `request/`, `response/`, `open_exchange/`, `xe_com/`. `CurrencyPair` is a record here. |
| `entity/` | Mongo + JPA entities. `entity/primary/` = MySQL, `entity/secondary/` = H2, `marketrate/entity/` = tick collections. |
| `exception/` | `ApiException`, `FxServiceException`, `ApiResponseTemplate` (the error-code enum), `GlobalExceptionHandler`. |
| `factory/` | `MarketRateProviderFactory` — enum → adapter lookup. |
| `feature_management/feature_flag/` | `FeatureFlagService`, the four flag names, and the typed config DTOs. |
| `marketrate/` | The self-contained tick subsystem: `domain/`, `entity/`, `persistence/` (`IdempotentTickWriter`, `MongoLeaseLock`, field mappers), `repository/`, `config/`, `catalog/`, `observability/`. **This package is the only part of shared-library that market-rate-service scans.** |
| `repository/` | Mongo repos at the root; `repository/primary/` for MySQL; `repository/secondary/` for H2. |
| `server/` | Cross-cutting web infrastructure: `cache/`, `circuit_breaker/`, `config/` (incl. `AuthorizationAspect`, metrics configs), `decorators/` (the auth annotations, `@LogExecutionTime`), `executer_config/`, `logging/` (MDC filters), `security/` (`AuthenticationMiddleware`). |
| `service/` | The business logic. `impl/` holds the heavyweights: `VanceFxRateServiceImpl`, `VanceFxRatesCalculator`, `GlobalForexRateServiceImpl`, `MarketRateServiceImpl`, `AlertServiceImpl`, `AlertCronServiceV2`, `TimeSensitiveAlertService`, `FxRatesConfigManager`, `VanceFxRatesCacheManager`. `observers/` holds the 5 publication observers. `publisher/` holds the two SQS producers. `rate_logging/` holds the competitor-benchmark job. `rest_template/` holds the per-client HTTP budget factory. |
| `user_resource/` | `UserResource` / `UserServiceResourceImpl` — user lookup + the `Country` enum. |
| `utils/` | `DateUtils`, `FloatUtils`, `ForexCache` (in-process rate map), `JsonConverter`, `NullableUtils`, `Constants` (Redis key builder), `CommonGlobalCacheName`. |
| `validator/` | `AlertServiceValidator`, `MarketRateHistoryValidator`. |

## 6.3 `api-server`

| Package | Purpose |
|---|---|
| `controller/` | 13 controllers. Customer: `ForexRatesController`, `RateIntelligenceController`, `RateAlertController`. Admin: `AdminController`, `AdminFeatureFlagController`, `CrossCurrencyRateController`, `FxPairAdminController`, `FxRatesConfigAdminController`, `MarketRateController`, `RateIntelligenceAlertAdminController`, `SimulatorEventAdminController`, `VanceFxRateAdminController`. Plus `HealthController`. |
| `ia/` | The Intelligent-Aggregation provider — `FxIADataSourceController`, `FxIADataSourceService`, `FxIAAttributeMapper`. Highest-traffic endpoint. |
| `service/rate_search_strategies/` | The five downsampling strategies — `FxRateOneDaySearchStrategy`, `FxRateFiveDaysSearchStrategy`, `FxRateOneMonthSearchStrategy`, `FxRateSixMonthsSearchStrategy`, `FxRateOneYearSearchStrategy` — plus `AbstractFxRatesSearchStrategy`, `IFxRateSearchStrategy` and `FxRateSearchStrategyFactory`. **These own the H2 tables** and their `@Scheduled` seed/expire jobs. |
| `service/impl/` | `ForexServiceImpl`, `ForexSearchServiceImpl`, `RateIntelligenceServiceImpl` (548 lines — the biggest), `SimulatorEventServiceImpl`, `SimulatorEventAdminServiceImpl`. |
| `service/` (root) | `FxPairAdminService`, `FxRatesConfigAdminService`, `FxSyncRequestPublisher`, `RateAlertBandResolver`, `AlertRateProvider`. |
| `config/` | `ApiServerMongoConfig` (`@EnableMongoAuditing`), `SecondaryDataSourcesConfig` (H2), `ConditionalSchedulingConfig`, `AppPlatformObservationConvention`. |
| `dto/` | Admin request DTOs for the pair registry and rate config. |
| `util/` | `RateIntelligenceUiHelper` — builds the UI text/colour blocks. |

## 6.4 `worker`

| Package | Purpose |
|---|---|
| `jobs/` | `GlobalForexRateWorkerJob` (12-hourly cleanup), `MarketRateWorkerJob` (10-min vendor fetch), `RecentFxRatesjob` (3 seeding schedules), `RateLoggingJob` (5s competitor benchmark), `RateIntelligenceAlertJob` (3 alert schedules), `AlertCronJobV2` (legacy daily alerts). |
| `consumer/` | `FxRatesEventConsumer` (fx-rates-processor-queue), `FxSyncRequestConsumer` (fx-sync-request-queue), `PeakRateAlertEventHandler` + `TargetRateAlertEventHandler` (eventbus; 🔄 replaced `RateIntelligenceDailyAlertEventHandler` in `a519ab6e`). |
| `config/scheduling/` | The dedicated single-thread `global-fx-rates-cron` scheduler and the registrar that schedules `seedForexRates` every 5s. |
| `config/sqs/` | Three SQS consumer-manager configs. |
| `controller/` | `HealthController` only. |

## 6.5 `market-rate-service`

| Package | Purpose |
|---|---|
| `streamer/` | Vendor-neutral streaming: `AbstractStreamSupervisor` (reconnect, backoff, metrics, write pipeline), `GenericStreamSupervisor`, `GenericWebSocketSession`, `MarketDataProvider` (the vendor SPI), `StreamEndpointDiscoveryClient`, `DisconnectReason`. |
| `sources/lseg/` | The LSEG implementation of that SPI: `LsegProvider`, `client/` (auth, service discovery), `parser/LsegTickParser`, `stream/` (frame envelope, login state machine, subscription registry, `RtoSnapshotStore`). |
| `backfill/tickhistory/` | The historical backfill: `backfill/` (service, chunk executor, retry policy, window strategies), `lseg/` (DataScope client, CSV/MD5/notes parsers, request builder), `scheduler/` (`BackfillWorker` cron + bootstrap), `config/`, `observability/`. |
| `backfill/` (root) | `OutboxBackfillService` + `OutboxBackfillController` — re-mirror existing ticks into the CDC outbox. |
| `read/` | `TickReadController` (`/v1/ticks/*`), `LsegHistoryController` (`/admin/market-rates/lseg-history`, `/latest-rate`), `RicAllowList`, `TickResponse`. |
| `admin/` | `MarketRateAdminController` (`/v1/admin/rics`, tick-count, gap-repull, progress) and `BackfillAdminController`. |
| `ha/` | Leader election: `StreamerLeaseManager`, `LeaseRenewer`, `PodIdentity`, `MarketRateHaConfig`. **Off in prod.** |
| `gap/` | `MarketHoursWindow`, `BackfillRewindTrigger`, `BackfillRewiringConfig` — detect stale-tick gaps and rewind the backfill watermark. |
| `config/` | `MarketRateMongoConfig` (boot-time collection/index verification), `MarketRateProperties`, `RicListGuard`, `LocalDevContainersConfig`. |
| `persistence/` | `LatestTickCache` (Redis read-through for the latest tick). |
| `service/` | `TickReadService`, `LsegHistoryService`. |
| `observability/` | `MarketRateMetrics`. |

## 6.6 "Where do I look when I need to change X?"

| I need to… | Go to |
|---|---|
| Change how the published rate is chosen | `shared-library/.../service/impl/VanceFxRatesCalculator.java` |
| Change smoothing / peak absorption | `VanceFxRateServiceImpl.getNormalizedVanceForexRates()` + the `google_rates` block of the `vance_fx_rates_config_v2` flag |
| Add a currency pair | `fx_pair_registry` flag via `POST /admin/fx-pairs`; see `documents/currency-config-sop.md` and the `find-fx-pair-id` skill |
| Enable paid market-rate validation for a pair | `market-rates.critical-pairs` YAML **and** the `market_rates.currencies` block of `vance_fx_rates_config_v2` (`PUT /admin/fx-rates-config/market/{from}/{to}`) |
| Pin a manual rate | `PUT /admin/fx-rates-config/custom/{from}/{to}` |
| Change how often rates are polled | `GlobalFxRatesCronRegistrar.GLOBAL_SEED_FOREX_RATE_CRON` (a compile-time constant — needs a deploy) |
| Change the chart downsampling | `api-server/.../rate_search_strategies/FxRate*SearchStrategy.java` — `WINDOW_DATA_POINTS_INTERVAL` / `WINDOW_SIZE_IN_MINUTES` |
| Add a rate-alert type | `RateIntelligenceAlertType` + a repo query in `RateIntelligenceAlertRepository` + a handler/job |
| Add an LSEG instrument | The `MARKET_RATE_LSEG_RICS` SSM parameter (runtime, no deploy) — and add a `bulk-window-overrides` entry if it's dense |
| Add an outbound HTTP client | `shared-library/.../client/` + a `RestTemplateProperties` entry if it needs its own timeout budget |
| Add a metric | `@Timed` / `@MeteredOperation` on the method, or a `MeterRegistry` builder. See [§13.9](#139-full-custom-metric-inventory) for the naming convention. |
| Add an error code | `ApiResponseTemplate` enum |

## 6.7 Conventions the codebase follows

| Convention | Detail |
|---|---|
| **JSON naming** | `spring.jackson.property-naming-strategy: SNAKE_CASE` on all three apps. Java fields are camelCase; the wire is snake_case. |
| **Lombok everywhere** | `@FieldDefaults(level = PRIVATE, makeFinal = true)` + `@RequiredArgsConstructor` is the standard bean shape — fields are declared without modifiers and injected by constructor. |
| **`@Lazy` on the big service** | `VanceFxRateServiceImpl` uses `@RequiredArgsConstructor(onConstructor_ = @Lazy)` to break a circular dependency with the observers. |
| **Interfaces + `Impl`** | Services are `Xxx` (interface) + `impl/XxxImpl`. Not universal — `TimeSensitiveAlertService`, `FxRatesConfigManager` and `AlertCronServiceV2` are concrete classes in `impl/`. |
| **Pair-keyed maps** | Post-re-arch, any map of rates is keyed by `CurrencyPair`, never by `Currency`. A base-only map is a bug (it silently overwrites USD/INR with USD/PHP). |
| **INR pinning at the edge** | Where a legacy v1 contract must stay INR-only, the filter lives in the **controller**, not the service — e.g. `AdminController.filterInrPairs()`. Services are always pair-aware. |
| **Metric naming** | `@Timed` values are `fx.<area>.<operation>`; `@MeteredOperation` for outbound clients is `fx.client.<vendor>`; market-rate metrics use a flat `market_rate_*_total` Prometheus-style name. |
| **MDC discipline** | Every job/consumer entry point does `MDC.put("correlationId", UUID…)` and `MDC.clear()` in a `finally`. |
| **Comment density** | Unusually high, and unusually load-bearing. Many comments record *why a wrong-looking thing is deliberate* (e.g. the resilience4j excludes, the `bulk-window-overrides` OOM analysis, the `PT6H` default rationale). **Read the comments before changing config.** |

---

# 7. Data layer

## 7.1 Overview — four stores, four jobs

#### What's happening (plain English)

fx-service keeps its data in four places, and each has a different job:

1. **MySQL** holds the small set of facts that must be *correct right now* — the current rate for each pair, the feature flags that configure everything, and the competitor rate-logging tables. Think of it as the ledger: few rows, frequently updated, never lost.
2. **MongoDB** holds everything that is *a stream of observations over time* — every 5-second rate reading, the downsampled series, alerts, and the raw LSEG ticks. Think of it as the tape: enormous, append-mostly, aged out by TTL.
3. **Redis** is the shop window. Whatever the pipeline last published is written here with a 60-second expiry so every other service in the company can read it in a millisecond without touching a database.
4. **H2** is a scratchpad that lives inside each API pod's own memory. It holds five pre-thinned copies of the rate history at different resolutions, so drawing a one-year chart doesn't mean scanning a year of 5-second readings.

#### How it works in code

| Store | Tech | Where configured | Hosted |
|---|---|---|---|
| Primary SQL | MySQL 8 (`com.mysql.cj.jdbc.Driver`) | `spring.datasource.primary` in each `application-prod.yaml`; bean wiring in `shared-library/.../config/db/PrimaryDataSourcesConfig` | RDS/Aurora — host from Secrets Manager key `sql-db.host`, db `sql-db.name` |
| Secondary SQL | H2 in-memory | `spring.datasource.secondary` (`jdbc:h2:mem:fx-service;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE`); wiring in `api-server/.../config/db/SecondaryDataSourcesConfig` | Inside the api-server JVM. `hbm2ddl.auto: update` |
| Document store | MongoDB, database `appserver` | `spring.data.mongodb.{uri,database}` — `mongodb.uri` / `mongodb.name` from Secrets Manager | Managed Mongo. Time-series collections require MongoDB ≥ 5.0 |
| Cache | Redis, Jedis client | `spring.data.redis` + `app.cache.redis` | ElastiCache |

`SecondaryDataSourcesConfig` is a hand-rolled second `EntityManagerFactory` scoped to `tech.vance.shared.entity.secondary` with its own `secondaryTransactionManager`, because Spring Boot only auto-configures one datasource:

```java
// api-server/src/main/java/tech/vance/apiserver/config/db/SecondaryDataSourcesConfig.java:4-10
@Configuration
@EnableJpaRepositories(
    basePackages = {"tech.vance.shared.repository.secondary"},
    entityManagerFactoryRef = "secondaryEntityManagerFactory",
    transactionManagerRef = "secondaryTransactionManager")
@EnableTransactionManagement
public class SecondaryDataSourcesConfig { … }
```

#### Why it's built this way

> 💡 **Why H2 in-memory rather than a shared read replica:** the chart endpoints are the hottest customer path (`/rates/{base}` alone is ~24,752 calls/day) and each one wants "all points for this pair at this resolution". Serving that from Mongo would mean either scanning `forex_rate` (a 5-second tape) or maintaining pre-aggregated Mongo collections and paying network latency on every chart. H2 gives SQL aggregation at heap speed with zero shared-DB load. Measured cost: `GET /rates/{baseCurrency}` p95 = **18.45 ms**, p99 = **30.42 ms**.

> ⚠️ **Gotcha:** H2 is **ephemeral and per-pod**. Every api-server pod rebuilds it at startup (`AbstractFxRatesSearchStrategy.initializeInMemoryForexRates()`, `@PostConstruct`) by paging Mongo 2000 rows at a time and sampling one point per interval. Two consequences: (a) a freshly-started pod serves a slightly different chart than its siblings until the seed completes; (b) the seed is a burst of Mongo reads at boot — visible in the APM trace list as thousands of `insert into fx_rate_*_mem` spans.

> 🔥 **Incident risk:** H2 uses `hbm2ddl.auto: update` while MySQL uses `none`. If you add a field to an `entity/secondary/*` class it appears automatically in H2, but if you add one to `entity/primary/*` you **must** ship a migration — there is no migration tool in this repo (no Flyway, no Liquibase). Schema changes to MySQL are manual DBA operations.

## 7.2 Overall entity-relationship diagram

```mermaid
erDiagram
    VANCE_FX_RATE ||--o{ FOREX_RATE : "every 5s snapshot"
    VANCE_FX_RATE ||--o{ VANCE_RATE_SNAPSHOTS : "analytics snapshot"
    VANCE_FX_RATE ||--o{ RECENT_FOREX_RATE : "2-hourly sample"
    VANCE_FX_RATE ||--o{ FX_RATE_EVERY_X_MINUTES : "10-minute sample"
    VANCE_FX_RATE ||--o{ FX_RATE_DAILY_AVG : "daily average"
    GLOBAL_FOREX_RATE }o--|| VANCE_FX_RATE : "raw Google input"
    MARKET_RATES }o--|| VANCE_FX_RATE : "vendor cross-check input"
    MARKET_RATES ||--o{ MARKET_RATES_HISTORY : "critical pairs"
    MARKET_RATES ||--o{ MARKET_RATES_CONVERTER_HISTORY : "non-critical pairs"
    FEATURE_FLAGS ||--|| VANCE_FX_RATE : "fx_pair_registry + vance_fx_rates_config_v2 drive"
    USER ||--o{ RATE_ALERTS : "legacy alerts"
    USER ||--o{ RATE_INTELLIGENCE_ALERTS : "3 alert types"
    RATE_ALERTS ||--|| RATE_INTELLIGENCE_ALERTS : "mirrored EVENT_BASED"
    RATE_LOGGING_CONFIG ||--o{ RATE_LOGGING : "competitor benchmark rows"

    VANCE_FX_RATE {
        bigint id PK
        string base_currency
        string quote_currency
        float vance_rate
        string effective_provider
    }
    GLOBAL_FOREX_RATE {
        objectid _id PK
        string baseCurrency
        date time "TTL 1800s"
    }
    FOREX_RATE {
        objectid _id PK
        string baseCurrency
        long time
    }
    MARKET_RATES {
        objectid _id PK
        string provider
        string fromCurrency
        string toCurrency
    }
    RATE_INTELLIGENCE_ALERTS {
        objectid _id PK
        string user_id
        string alert_type
    }
    FEATURE_FLAGS {
        bigint id PK
        string feature_name UK
        text feature_value
    }
```

### Per-domain ERD — the H2 read tier (api-server, in-memory)

```mermaid
erDiagram
    VANCE_FX_RATE ||--o{ FX_RATE_ONE_DAY_MEM : "seeded every 12 min"
    VANCE_FX_RATE ||--o{ FX_RATE_FIVE_DAYS_MEM : "seeded every 60 min"
    VANCE_FX_RATE ||--o{ FX_RATE_ONE_MONTH_MEM : "seeded every 6 h"
    VANCE_FX_RATE ||--o{ FX_RATE_SIX_MONTHS_MEM : "seeded every 24 h"
    VANCE_FX_RATE ||--o{ FX_RATE_ONE_YEAR_MEM : "seeded every 3 d"
    RECENT_FOREX_RATE ||--o{ FX_RATE_ONE_MONTH_MEM : "boot-time backfill (paged)"
    FX_RATE_ONE_DAY_MEM {
        bigint id PK
        string base_currency
        string quote_currency
        bigint time
        float rate
    }
    FX_RATE_FIVE_DAYS_MEM {
        bigint id PK
        string base_currency
        string quote_currency
        bigint time
        float rate
    }
    FX_RATE_ONE_MONTH_MEM {
        bigint id PK
        string base_currency
        string quote_currency
        bigint time
        float rate
    }
    FX_RATE_SIX_MONTHS_MEM {
        bigint id PK
        string base_currency
        string quote_currency
        bigint time
        float rate
    }
    FX_RATE_ONE_YEAR_MEM {
        bigint id PK
        string base_currency
        string quote_currency
        bigint time
        float rate
    }
```

All five H2 tables share the identical shape (`AbstractForexRateMem`) and the identical unique index `idx_base_currency_quote_currency_time` on `(base_currency, quote_currency, time)`. They differ only in sampling interval and retention window — see the table in [§9.5](#95-scheduled-jobs--the-complete-inventory).

| Column | Type | Null | Default | Meaning | Example |
|---|---|---|---|---|---|
| `id` | BIGINT | no | AUTO_INCREMENT | PK | `41883` |
| `base_currency` | VARCHAR (enum) | yes | — | Currency being sold | `GBP` |
| `quote_currency` | VARCHAR (enum) | **no** | — | Currency being bought | `INR` |
| `time` | BIGINT | **no** | — | Epoch ms of the sampled rate | `1788285600123` |
| `rate` | FLOAT | yes | — | The published Vance rate at that instant | `108.4231` |

**What to look at:** `VANCE_FX_RATE` is the hub — one row per active currency pair, ~7–10 rows total. Everything else is either an *input* to it (`global_forex_rate`, `market_rates`, `feature_flags`) or an *observation of* it (all the history collections). The LSEG tick subsystem is deliberately **not** in this diagram: it has no relationship to the customer rate today (see [§7.4.4](#744-lseg-tick-family)).

## 7.3 MySQL (primary datasource)

### 7.3.1 `vance_fx_rate` — the current published rate

**One row per active currency pair.** This is the single most important table in the service.

| Column | Type | Null | Default | Meaning | Example |
|---|---|---|---|---|---|
| `id` | BIGINT | no | AUTO_INCREMENT | Surrogate PK (`BaseEntityV2`) | `3` |
| `base_currency` | VARCHAR (enum name) | yes | — | Currency being sold | `GBP` |
| `quote_currency` | VARCHAR (enum name) | **no** | — | Currency being bought. Added by the multi-diaspora re-arch (D3) | `INR` |
| `vance_rate` | FLOAT | yes | — | **The published rate.** What the customer sees | `108.4231` |
| `actual_rate` | FLOAT | yes | — | `@Deprecated`. Written as a copy of `raw_google_rates` | `108.51` |
| `max_allowed_fluctuation` | FLOAT | yes | — | `@Deprecated`. No longer read; superseded by the feature flag | `0.005` |
| `is_polling_enabled` | BOOLEAN | no | — | Set `true` on insert; **never read in the current code** | `1` |
| `time` | BIGINT | yes | — | Epoch ms when this rate was *stored* by the pipeline | `1788285600123` |
| `fetched_at_time` | BIGINT | yes | — | Epoch ms of the *source* observation (Google/market/custom) | `1788285597000` |
| `normalized_google_rates` | FLOAT | yes | — | Google rate after sharp-peak absorption | `108.4231` |
| `raw_google_rates` | FLOAT | yes | — | Google rate exactly as received | `108.51` |
| `market_rates` | FLOAT | yes | — | Latest vendor (XE/OXR) rate for this pair, if any | `108.39` |
| `custom_rates` | FLOAT | yes | — | Operator-pinned rate, if the flag enables one | `NULL` |
| `effective_provider` | VARCHAR | yes | — | Which source won: `google_rates` \| `market_rates` \| `custom_rates` | `google_rates` |
| `remarks` | TEXT | yes | — | Human-readable reason for the provider choice | `default` |
| `google_rate_last_changed_at` | BIGINT | yes | — | `rawGoogleRate.providerTimeStamp * 1000` | `1788285597000` |
| `created_at` | TIMESTAMP | — | `@CreationTimestamp` | Row insert time | `2025-11-02 10:14:22` |
| `modified_at` | TIMESTAMP | — | `@UpdateTimestamp` | Last update | `2026-09-01 17:58:03` |
| `optlock` | INT | no | `0` | JPA `@Version` optimistic lock | `4183221` |

**Constraints & indexes**
- PK: `id`
- Unique: `(base_currency, quote_currency)` — declared on the entity (`@UniqueConstraint`). Flipped from `(base_currency)` by decision D3.
- No other indexes declared. The table is ~7–10 rows, so `findAll()` is the normal access pattern.

**Read/write matrix**

| Flow | Reads | Writes |
|---|---|---|
| [§10.1 Rate pipeline](#101-flow--the-5-second-rate-pipeline-the-heartbeat) | `findAll()` every 5s | `saveAll()` every 5s |
| [§10.4 Chart read](#104-flow--the-rate-chart-get-ratesbasecurrency) | `findByBaseCurrencyAndQuoteCurrency` | — |
| [§10.5 Rate Intelligence](#105-flow--rate-intelligence-get-rate-intelligence) | `findByBaseCurrencyAndQuoteCurrency` | — |
| [§10.6 IA aggregate](#106-flow--the-home-screen-aggregate-post-adminiav1query) | `findAll()` (via `getVanceFxRatesResMap`) | — |
| [§10.7 Alert evaluation](#107-flow--rate-intelligence-alerts-three-types) | `getVanceFxRate(pair)` | — |
| H2 seeding (`seedInMemoryForexRates`) | `getVanceFxRatesMap()` | — |

> ⚠️ **Gotcha:** `optlock` increments on every pipeline cycle — 17,280 writes/day/row at a 5-second cadence. Measured: `VanceFxRateRepository.findAll` p99 = **12.87 ms**, the single `findByBaseCurrencyAndQuoteCurrency` p99 = **4.28 ms**. If you ever see optimistic-lock exceptions here, it means a second writer appeared. There should only ever be one.

### 7.3.2 `feature_flags` — the configuration surface

| Column | Type | Null | Default | Meaning | Example |
|---|---|---|---|---|---|
| `id` | BIGINT | no | AUTO_INCREMENT | PK | `12` |
| `feature_name` | VARCHAR | yes | — | Flag key. `@Indexed(unique = true)` (note: this is the **Mongo** annotation on a JPA entity — see gotcha) | `fx_pair_registry` |
| `is_enabled` | BOOLEAN | yes | — | Master on/off | `1` |
| `feature_value` | TEXT | **no** | — | JSON blob | `{"entries":[…]}` |

**The four flags this service read at the first edition** (`FeatureFlagName`). 🔄 *2026-12-21:* there are now six. The new ones are `rate_alert_trigger_config` (target and daily alert timing, see §10.7) and `rate_page_v2_config` (rate page V2 content: `corridors.<CUR>.{slider_amounts, competitor_strip_enabled, share_text, share_text_boosted, refer_and_earn, widget_images, …}`, `providers`, `alert_sheets`, `rate_notes`; read by `RatePageV2ConfigReader`):

| Flag | Consumed by | Shape |
|---|---|---|
| `fx_pair_registry` | `FxRatesConfigManager.getActivePairs()/getGooglePairCode()`; `FxPairAdminService` | `{"entries":[{"from":"USD","to":"INR","google_id":"11bvvzjvx_","active":true}, …]}` |
| `vance_fx_rates_config_v2` | `FxRatesConfigManager.getConfig()` | `{"custom_rates":{…},"market_rates":{…},"google_rates":{…}}` — see [§22.2](#222-full-feature-flag-reference) |
| `vance_fx_rates_config` | — **declared but not read** by any code on this branch | (legacy v1 shape) |
| `rate_alert_config` | `RateAlertBandResolver.getConfig()` | `{"band_percentage":10.0,"default_rate_percentage":0.0,"corridors_based_default_rate_percentage":{"GBP":1.5}}` |

Cached in Redis under cache name `FeatureFlag` with `expiry-in-minutes: 10` (`caches.cache-list` in `application.yaml`).

> ⚠️ **Gotcha:** `FeatureFlagsEntity.featureName` is annotated `org.springframework.data.mongodb.core.index.Indexed(unique = true)` on a **JPA** entity (`entity/primary/FeatureFlagsEntity.java:21,36`). Hibernate ignores it entirely — the uniqueness is not enforced by the ORM. Whether the MySQL table has a real unique key is a DBA question. ❓ **Unverified.**

> 💡 **Why config lives in flags:** during a market event you need to widen a deviation bound or pin a rate in seconds. A YAML change is a build + deploy. The trade-off is that the config has **no schema validation on write** beyond what `FxPairAdminService` / `FxRatesConfigAdminService` enforce — a hand-edited flag row can break the pipeline. `FxRatesConfigManager.validateRegistry()` (`@PostConstruct`) is the only guard, and it only checks that every registry entry has a non-blank `google_id`, at boot.

> 🔥 **Incident risk:** a malformed `fx_pair_registry` throws `IllegalStateException` from `@PostConstruct`, which **prevents the pod from starting**. Editing this flag badly takes out the next deploy of both api-server and worker.

### 7.3.3 `rate_logging` — competitor rate benchmark rows

| Column | Type | Null | Meaning | Example |
|---|---|---|---|---|
| `id` | BIGINT | no | PK | `882401` |
| `send_amount` | DECIMAL | yes | Amount quoted for | `1000.00` |
| `source_currency` | VARCHAR (enum) | yes | Send currency | `GBP` |
| `fx_rate` | VARCHAR | yes | Rate as a string (kept verbatim from the provider) | `"108.21"` |
| `receive_amount` | DECIMAL | yes | Amount received | `108210.00` |
| `target_currency` | VARCHAR (enum) | yes | Receive currency | `INR` |
| `explicit_fee` | DECIMAL | yes | Fee charged | `2.99` |
| `provider` | VARCHAR | yes | Which competitor/acquirer | `WISE` |
| `extras` | VARCHAR | yes | Free-form JSON extras | `{"deliveryEstimate":"…"}` |
| `created_at` / `modified_at` / `optlock` | — | | `BaseEntityV2` audit columns | |

### 7.3.4 `rate_logging_config` — what to benchmark

| Column | Type | Null | Meaning | Example |
|---|---|---|---|---|
| `id` | BIGINT | no | PK | `4` |
| `source_currency` | VARCHAR (enum) | yes | Send currency | `GBP` |
| `target_currency` | VARCHAR (enum) | yes | Receive currency | `INR` |
| `send_amount` | DECIMAL | yes | Amount to quote for | `1000.00` |
| `country` | VARCHAR (enum) | yes | Sender country | `GB` |
| `acquirer_settings` | JSON (via `AcquirerSettingListJsonConverter`) | yes | Which acquirers to price | `[{…}]` |
| `competitor_filter` | JSON (via `StringListJsonConverter`) | yes | Which competitors to include | `["WISE"]` |
| `last_sync_date` | DATETIME | yes | Last successful run — drives "is this config due?" | `2026-09-01 17:00:00` |
| `sync_period_hours` | VARCHAR | yes | Cadence, as a string | `"6"` |
| `created_at` / `modified_at` / `optlock` | — | | audit | |

### 7.3.5 `user`

A **local mirror** of user-vault, not the source of truth. Read by `UserRepo`.

| Column | Type | Meaning |
|---|---|---|
| `id` | BIGINT | PK |
| `user_id` | VARCHAR | External user id (the JWT `sub`). Auto-generated UUID on insert if blank (`@PrePersist`) |
| `code`, `phone_no`, `name`, `nick_name` | VARCHAR | ⚠️ **PII** |
| `email` | VARCHAR UNIQUE | ⚠️ **PII** |
| `country` | VARCHAR (enum) | Drives base currency via `Currency.convertFromCountry` |
| `is_plus91_user` | BOOLEAN | Product segment flag |
| `create_date` / `modify_date` | TIMESTAMP | audit |

> ⚠️ **Gotcha:** in the live path, country comes from `UserResource.getUserFromRequestContext(userId)` which calls **user-service over HTTP** (`GET /user-vault/admin/api/v1/user/by-external-id`, ~20,152 sampled spans/7d, p99 38.67 ms). The local `user` table exists but is not the hot path. Don't assume the two agree.

## 7.4 MongoDB — database `appserver`

Sixteen collections in one database, in three families: **rate history**, **alerts & product config**, and **LSEG ticks**.

```mermaid
erDiagram
    GLOBAL_FOREX_RATE ||--|| FOREX_RATE : "same 5s cycle, different retention"
    FOREX_RATE ||--o{ RECENT_FOREX_RATE : "downsampled 2h"
    FOREX_RATE ||--o{ FX_RATE_EVERY_X_MINUTES : "downsampled 10m"
    RECENT_FOREX_RATE ||--o{ FX_RATE_DAILY_AVG : "daily mean of 24h"
    MARKET_RATES ||--o{ MARKET_RATES_HISTORY : "critical pair append"
    MARKET_RATES ||--o{ MARKET_RATES_CONVERTER_HISTORY : "non-critical pair append"
    RATE_INTELLIGENCE_ALERTS }o--|| SIMULATOR_EVENT_CONFIGS : "same product surface"
    MARKET_RATE_TICKS ||--|| MARKET_RATE_TICKS_OUTBOX : "1:1 CDC mirror"
    BACKFILL_PROGRESS ||--o{ LSEG_BACKFILL_RUNS : "chunk attempts"
    VANCE_RATE_SNAPSHOTS }o--|| GLOBAL_FOREX_RATE : "analytics of the same cycle"
```

### 7.4.1 Rate-history family

| Collection | Written by | Cadence | Retention | Purpose |
|---|---|---|---|---|
| `global_forex_rate` | `GlobalForexRateServiceImpl.processFxRates` | every 5s | **TTL 1800s** (`@Indexed(expireAfterSeconds = 1800)` on `time`) + a 12-hourly sweeper job | Raw Google readings. Feeds the rolling-average seed at boot. |
| `forex_rate` | `HistoricalRatesFxObserver` → `HistoricalFxRatesServiceImpl` | every 5s | **none** | The permanent tape of published Vance rates. Feeds peak-rate stats and the H2 seed. |
| `recent_forex_rate` | `RecentFxRatesServiceImpl.seedFxRatesEveryXMinutes` | **every 2 hours** | none | Coarse series. See the naming gotcha below. |
| `fx_rate_every_x_minutes` | `RecentFxRatesServiceImpl.seedFxRatesEveryXHours` | **every 10 minutes** | none | Fine series. |
| `fx_rate_daily_avg` | `RecentFxRatesServiceImpl.seedDailyAverageFxRates` | daily 11:55 UTC | none | One mean per pair per day, computed from the last 24h of `recent_forex_rate`. |
| `vance_rate_snapshots` | `RateAnalyticsObserver` → `RateAnalyticsServiceImpl` | sampled (`rate-analytics.sampling-interval-seconds`, default 30s) | **TTL 30 days** | Full-fidelity analytics snapshot: every rate source side by side. |

> 🔥 **Incident risk — the two swapped method names.** In `RecentFxRatesjob`:
>
> ```java
> // worker/src/main/java/tech/vance/worker/jobs/RecentFxRatesjob.java:17-28
> @Scheduled(fixedDelay = 2,  timeUnit = TimeUnit.HOURS)
> public void schedulerSeedFxRatesEveryXMinutes(){ recentFxRatesService.seedFxRatesEveryXMinutes(); }
>
> @Scheduled(fixedDelay = 10, timeUnit = TimeUnit.MINUTES)
> public void schedulerSeedFxRatesEveryXHours(){ recentFxRatesService.seedFxRatesEveryXHours(); }
> ```
>
> The method named **"EveryXMinutes" runs every 2 hours** and writes `FxRateEveryXHours` documents into `recent_forex_rate`. The method named **"EveryXHours" runs every 10 minutes** and writes `FxRateEveryXMinutes` documents into `fx_rate_every_x_minutes`. Both name pairs are swapped, so the net data is right — `recent_forex_rate` is the 2-hourly series, `fx_rate_every_x_minutes` is the 10-minute series. Confirmed by production counters: `fx.worker.seed_rates_x_minutes` fires **11.83/day** (≈ 12 = every 2h) and `fx.worker.seed_rates_x_hours` fires **139.57/day** (≈ 144 = every 10min).
> **If you "fix" one name without the other, you silently swap the resolution of two history series.**

**Schemas**

`global_forex_rate` (`GlobalForexRate.java`):

| Field | Type | Meaning | Example |
|---|---|---|---|
| `_id` | ObjectId | PK | `66f3…` |
| `baseCurrency` | String (enum) | required | `GBP` |
| `quoteCurrency` | String (enum) | required | `INR` |
| `rate` | Double | required — the raw Google rate | `108.51` |
| `time` | Date | required, **TTL 1800s** | `ISODate("2026-09-01T17:58:03Z")` |
| `providerTimeStamp` | Long | Google's own timestamp (epoch **seconds**) | `1788285480` |
| `provider` | String (enum) | always `GOOGLE` | `GOOGLE` |

Indexes: `{baseCurrency:1, time:1}` **unique**; `{baseCurrency:1}`; `{time:1}`.

`forex_rate` (`HistoricalForexRate.java`) — identical shape except `time` is a **Long (epoch ms)** and there is **no TTL**:

| Field | Type | Meaning |
|---|---|---|
| `_id` | ObjectId | PK |
| `baseCurrency` / `quoteCurrency` | String (enum) | required |
| `rate` | Double | the **published Vance rate** |
| `time` | Long | epoch ms |
| `provider` | String (enum) | `GOOGLE` \| `MARKET_RATES` \| `CUSTOM_RATES` — derived from `effective_provider` |

Indexes: `{baseCurrency:1, time:1}` **unique**; `{baseCurrency:1}`; `{time:1}`.

> ⚠️ **Gotcha:** `forex_rate` has **no TTL and no archival job**. It receives ~17,280 writes/day × active pairs, forever. As of this document there is no purge. Growth is unbounded. ❓ **Unverified:** current document count and storage size — needs a `db.forex_rate.stats()` from someone with DB access.

> ⚠️ **Gotcha:** the unique index `{baseCurrency:1, time:1}` is **not pair-aware**. Two pairs sharing a base (USD/INR and USD/PHP) written in the same millisecond collide. Decision D6 in `multi-diaspora-fx-rearch.md` calls this out explicitly as "the actual blocker … an active-write conflict". PHP corridors are currently `active: false` in the seed registry, which is why this hasn't bitten yet.

`recent_forex_rate` / `fx_rate_every_x_minutes` / `fx_rate_daily_avg` all share `AbstractRecentForexRate`:

| Field | Type | Meaning |
|---|---|---|
| `_id` | String | PK |
| `baseCurrency` / `quoteCurrency` | String (enum) | required |
| `rate` | Double | required |
| `time` | Date | required, `@Indexed` |
| `provider` | String (enum) | `GOOGLE` |

`vance_rate_snapshots` (`VanceRateSnapshot.java`) — the analytics record:

| Field | Type | Meaning |
|---|---|---|
| `_id` | String | PK |
| `created_at` | Date | `@CreatedDate`, **TTL 2592000s (30 days)** |
| `modified_at` | Date | `@LastModifiedDate` |
| `baseCurrency` / `quoteCurrency` | String (enum) | |
| `vanceFxRate` | Double | published rate |
| `rawGoogleFxRate` / `normalizedGoogleFxRate` | Double | before / after smoothing |
| `marketRate` | Double | vendor rate used |
| `marketRateProvider` | String | which vendor |
| `xeComRate` / `openExchangeRate` | Double | both vendors, side by side |
| `customRate` | Double | pinned rate if any |
| `effectiveProvider` | String | winner |
| `remarks` | String | reason |
| `storedAt` / `fetchedAt` | Long | epoch ms |

Indexes: `{baseCurrency:1, created_at:-1}`, `{effectiveProvider:1, created_at:-1}`, `{created_at:-1}`.

### 7.4.2 Market-rate (vendor) family

| Collection | Purpose | Retention |
|---|---|---|
| `market_rates` | **Latest snapshot** — one document per `(provider, fromCurrency, toCurrency)`, upserted in place | none (fixed row count) |
| `market_rates_history` | Append-only history for **critical pairs** | none |
| `market_rates_converter_history` | Append-only history for **non-critical** (currency-converter) pairs | none |

All three share the same fields:

| Field | Type | Meaning | Example |
|---|---|---|---|
| `_id` | String | PK | |
| `created_at` / `modified_at` | Date | `BaseMongoEntity` audit | |
| `fromCurrency` | String (enum) | required | `GBP` |
| `toCurrency` | String (enum) | required | `INR` |
| `fxRate` | Double | required | `108.39` |
| `time` | Long | epoch ms of the fetch | `1788285600000` |
| `provider` | String | `XE_COM` \| `OPEN_EXCHANGE_RATE` \| `GOOGLE` | `XE_COM` |

Indexes: `market_rates` → `{provider:1, fromCurrency:1, toCurrency:1}` **unique**. Both history collections → `{fromCurrency:1, createdAt:-1}` and `{createdAt:-1}`.

> 💡 **Why Google rates are also written to `market_rates`:** `GlobalForexRateServiceImpl.storeGoogleRatesAsMarketRates()` stores each Google reading under `provider = GOOGLE` in `market_rates`. This is *not* for cross-checking — it is the **staleness reference**. On the next cycle `areGoogleRatesOutdated()` compares the incoming Google `providerTimeStamp` against the stored one and drops the reading if it has gone backwards. Without this, a Google cache serving a stale timestamp would overwrite a fresher rate.

> ⚠️ **Gotcha:** the split between `market_rates_history` and `market_rates_converter_history` is decided at write time by `criticalPairs.contains(data.getPair())` (`MarketRateServiceImpl.bulkSave`, line ~175). Change `market-rates.critical-pairs` and the *same pair's* history starts landing in a different collection, with no backfill. Queries that span the change will silently miss data.

> ⚠️ **Gotcha:** the three writes in `bulkSave` (snapshot, critical history, converter history) are **not transactional**. The code comment is explicit: *"Snapshot before history: snapshot powers live reads … so on a partial failure between these writes we'd rather have stale history than stale live rates."*

### 7.4.3 Alerts & product-config family

> 🔄 **2026-12-21:** a new collection `rate_alert_events` holds the alert funnel: `ALERT_CONDITION_MET` and `MOENGAGE_EVENT_TRIGGERED` rows for target and daily alerts. Indexes `created_at_idx` and `user_created_at_idx`. No TTL. Analytics reads it through Debezium. `rate_intelligence_alerts` gains `near_target_triggered_at`, `target_reached_triggered_at` and `target_breached_triggered_at`, and `alert_type` gains `DAILY_RATE`.

`rate_alerts` (legacy) — `RateAlert.java`:

| Field | Type | Meaning | Example |
|---|---|---|---|
| `_id` | String | PK | |
| `alert_type` | String (enum) | `DAILY_ALERT` \| `RATE_ALERT` | `DAILY_ALERT` |
| `user_id` | String | required. ⚠️ PII-adjacent | `a1b2…` |
| `base_currency` | String (enum) | | `GBP` |
| `rate` | Double | The threshold the user asked for | `110.0` |
| `alert_channels` | Array\<String\> | `PUSH_NOTIFICATION` \| `EMAIL` \| `WHATS_APP` | `["PUSH_NOTIFICATION"]` |
| `archived` | Boolean | Soft delete, default `false` | `false` |
| `last_alert_triggered_at` | Date | 24h cooldown stamp | `ISODate(…)` |
| `created_at` / `updated_at` | Date | | |

No compound index is declared on the entity. Queried by `findFirstByUserIdAndAlertTypeAndArchivedFalse`, `findAllByUserIdAndArchivedFalseAndAlertType`, `existsByUserIdAndArchivedFalse`, and a `@Query` for eligible daily alerts. ❓ **Unverified:** whether a `user_id` index exists in prod. Without one, every alert-list call is a collection scan.

`rate_intelligence_alerts` — `RateIntelligenceAlert.java`. **One document per `(user, alertType)`.**

| Field | Type | Meaning | Example |
|---|---|---|---|
| `_id` | String | PK | |
| `user_id` | String | required | `a1b2…` |
| `alert_type` | String (enum) | `PEAK_RATE` \| `EVENT_BASED` \| `TIME_SENSITIVE` | `EVENT_BASED` |
| `base_currency` | String (enum) | | `GBP` |
| `enabled` | Boolean | default `false` | `true` |
| `event_based_rate_threshold` | Double | EVENT_BASED only — the rate to watch | `110.25` |
| `calendar_start_day` | Integer | TIME_SENSITIVE only — day of month, 1–28 | `25` |
| `calendar_end_day` | Integer | TIME_SENSITIVE only — day of month, 1–28 | `28` |
| `last_alert_triggered_at` | Date | Cooldown stamp (24h for EVENT_BASED/TIME_SENSITIVE, **6h** for PEAK_RATE) | `ISODate(…)` |
| `created_at` / `updated_at` | Date | | |

Indexes (declared on the entity):
- `user_alert_type_idx` on `{user_id:1, alert_type:1}` **unique** — the upsert key.
- `time_sensitive_cron_idx` on `{alert_type:1, enabled:1, calendar_start_day:1, calendar_end_day:1}` — serves the nightly TIME_SENSITIVE sweep.

> ⚠️ **Gotcha:** the EVENT_BASED and PEAK_RATE sweeps query on `{base_currency, alert_type, enabled, event_based_rate_threshold, last_alert_triggered_at}` — **no declared index covers that shape.** The `time_sensitive_cron_idx` prefix (`alert_type, enabled`) partially helps, but `base_currency` is not in it. At current volumes this is fine; at scale it is a collection scan per event, 4 currencies × ~8,372 job runs/day.

`simulator_event_configs` — `SimulatorEventConfig.java`, powers the "what if" rate simulator:

| Field | Type | Meaning | Example |
|---|---|---|---|
| `_id` | String | PK | |
| `event_key` | String | Unique human key, index `event_key_idx` **unique** | `us_inflation_up` |
| `label` | String | Display text | `"US inflation rises"` |
| `icon_url` | String | CDN icon | `https://…/inflation.png` |
| `percent_affected` | Double | Base % move; positive = rate up | `1.2` |
| `country_percent_overrides` | Map\<String,Double\> | Per-country override, keyed by ISO country | `{"AE": 1.5}` |
| `eligible_countries` | Array\<String\> | Who sees this event | `["AE","GB","US"]` |
| `enabled` | Boolean | default `true` | `true` |
| `sort_order` | Integer | Display order within a country | `10` |
| `created_at` / `updated_at` | Date | | |

### 7.4.4 LSEG tick family

`market_rate_ticks` — a Mongo **time-series** collection.

```java
// shared-library/src/main/java/tech/vance/shared/marketrate/entity/MarketRateTick.java:49-51
@Document(collection = MarketRateCollections.TICKS)   // "market_rate_ticks"
@TimeSeries(timeField = "dateTime", metaField = "meta", granularity = Granularity.SECONDS)
public class MarketRateTick { … }
```

| Field | Type | Null | Meaning | Example |
|---|---|---|---|---|
| `meta.source` | String | no | `lseg-rto` \| `lseg-tickhistory` — part of the dedup key | `lseg-rto` |
| `meta.provider` | String | yes | Coarse vendor, derived from source | `lseg` |
| `meta.ric` | String | no | The instrument | `GBP=` |
| `meta.domain` | String | yes | LSEG domain | `MarketPrice` |
| `dateTime` | Instant | no | **Time-series time field.** LSEG feed-capture instant. Part of the dedup key. | `2026-09-01T17:58:03.221Z` |
| `bidPrice` | Decimal128 | yes | Bid — **never Double** | `1.2718` |
| `askPrice` | Decimal128 | yes | Ask | `1.2721` |
| `midPrice` | Decimal128 | yes | LSEG-provided mid, stored verbatim. **Never derived** from bid/ask | `1.27195` |
| `type` | String | yes | Canonical `TickType.name()`: `QUOTE` / `TRADE` / `UNKNOWN` | `QUOTE` |
| `gmtOffset` | Integer | yes | Tick History only; null for RTO | `0` |
| `currency` | String | yes | RTO `Fields.CURRENCY`; null for Tick History | `GBP` |
| `exCntrbId` | String | yes | Contributing bank/source | `BARC` |
| `loc` | String | yes | Contributor location code | `LON` |
| `dealingCode` | String | yes | Dealing code; empty for FX quotes | `""` |
| `sourceReference` | String | yes | **Synthesised** `"<source>:<rcv_epoch_ms>:<seq>"` | `lseg:1788285483221:41` |
| `date` | String | yes | Calendar date `YYYY-MM-DD` | `2026-09-01` |
| `exchTime` | Instant | yes | True exchange-reported time (LSEG `Exch Time` / RTO `TIMACT`) | `2026-09-01T17:58:03.200Z` |
| `ingestedAt` | Instant | yes | Wall-clock persist time — used for ingest-lag analytics | `2026-09-01T17:58:03.5Z` |
| `raw` | Map | — | `@Transient` — **never persisted**. The in-memory vendor payload the mappers read. | |
| `rawResponse` | Map | yes | **Persisted** verbatim vendor payload, keys as LSEG sends them (dotted keys encoded) | `{"BID":"1.2718", …}` |

Subclasses `RtoMarketRateTick` and `TickHistoryMarketRateTick` add per-source typed fields and map to the **same** collection.

**Indexes** (created out of band by `documents/mongo/market_rate_ticks_provision.js`, then *verified* at boot by `MarketRateMongoConfig.verifyCollections()`):
- Time-series clustered index on `dateTime` with `expireAfterSeconds = MARKET_RATE_RETENTION_DAYS × 86400` (default **3650 days = 10 years** → `315360000`)
- Secondary `idem_source_ric_time_ref` on `{meta.source:1, meta.ric:1, dateTime:-1, sourceReference:1}` — **non-unique**. Serves both the dedup existence check and latest-tick lookups.

`market_rate_ticks_outbox` — a **plain** (non-time-series) mirror for Debezium CDC:

| Field | Type | Null | Meaning | Example |
|---|---|---|---|---|
| `_id` | String | no | Natural key: `source|ric|dateTime(ms epoch)|sourceReference`. Makes the mirror write an upsert. | `lseg-rto|GBP=|1788285483221|lseg-rto:1788285483221:41` |
| `meta.source` / `.provider` / `.ric` / `.domain` | String | mixed | Copied verbatim from the tick | `lseg-rto` / `lseg` / `GBP=` / `MarketPrice` |
| `dateTime` | Instant | no | Feed-capture instant | `2026-09-01T17:58:03.221Z` |
| `bidPrice` / `askPrice` / `midPrice` | Decimal128 | yes | Copied verbatim | `1.2718` / `1.2721` / `1.27195` |
| `type` | String | yes | `QUOTE` / `TRADE` / `UNKNOWN` | `QUOTE` |
| `gmtOffset` | Integer | yes | Tick History only | `0` |
| `currency` | String | yes | RTO only | `GBP` |
| `exCntrbId` / `loc` / `dealingCode` | String | yes | Contributor metadata | `BARC` / `LON` / `""` |
| `sourceReference` | String | yes | Synthesised tick id | `lseg-rto:1788285483221:41` |
| `date` | String | yes | `YYYY-MM-DD` | `2026-09-01` |
| `exchTime` | Instant | yes | Exchange-reported time | `2026-09-01T17:58:03.200Z` |
| `rawResponse` | Map | yes | Verbatim vendor payload, dotted keys encoded | `{"BID":"1.2718", …}` |
| `ingestedAt` | Instant | no | Persist time. **TTL index** `outbox_ttl_ingestedAt`, `expireAfterSeconds = MARKET_RATE_OUTBOX_TTL_HOURS × 3600` (default **72h**) | `2026-09-01T17:58:03.512Z` |

The outbox is deliberately transient — the config comment says *"full history lives in S3/Delta after Debezium capture."* Outbox writes are **non-fatal**: a failure increments `market_rate_outbox_write_errors_total` and the time-series write stands as authoritative.

`backfill_progress` — one row per `(source, ric)`, the backfill watermark:

| Field | Type | Meaning | Example |
|---|---|---|---|
| `_id` | String | PK | |
| `source` | String | `lseg-tickhistory` | |
| `ric` | String | | `GBP=` |
| `filledThrough` | Instant | How far history is complete | `2019-04-01T00:00:00Z` |
| `targetThrough` | Instant | Where it should reach | `2026-08-31T17:58:00Z` |
| `mode` | String (enum) | `BULK` \| `RECON` | `BULK` |
| `windowSize` | Duration | Current chunk span | `PT4H` |
| `consecutiveFailures` | int | Drives the stuck alert at 5 | `0` |
| `lastError` | String | Last failure message | `null` |
| `nextAttemptAt` | Instant | `@Indexed` — retry backoff gate | `2026-09-01T18:02:00Z` |
| `createdAt` / `updatedAt` | Instant | audit | |

Indexes: `progress_source_ric` on `{source:1, ric:1}` **unique**; `progress_picker` on `{mode:1, filledThrough:1}`; `nextAttemptAt` single-field.

`lseg_backfill_runs` — one audit document per backfill chunk attempt:

| Field | Type | Null | Meaning | Example |
|---|---|---|---|---|
| `_id` | String | no | PK | `66f4…` |
| `jobId` | String | yes | `@Indexed`. Correlates the attempts of one logical job | `bf-GBP=-20190401` |
| `ric` | String | yes | `@Indexed` | `GBP=` |
| `chunkFrom` | Instant | yes | Start of the requested window | `2019-04-01T00:00:00Z` |
| `chunkTo` | Instant | yes | End of the requested window | `2019-04-01T04:00:00Z` |
| `attempt` | int | no | 1-based retry counter | `1` |
| `status` | String | yes | `@Indexed`. Outcome of this attempt | `COMPLETED` |
| `md5Hex` | String | yes | MD5 from the DataScope `Notes[]` header (**not verified** — `verify-md5: false`) | `9a1f…` |
| `manifestRowCount` | int | no | Rows LSEG said the extraction contained | `18422` |
| `ticksWritten` | int | no | New documents inserted | `18401` |
| `ticksDeduped` | int | no | Rows already present, skipped | `21` |
| `quotaUsedAfter` | int | no | DataScope quota consumed after this chunk | `4127` |
| `errorMessage` | String | yes | Failure detail, null on success | `null` |
| `startedAt` | Instant | yes | Attempt start | `2026-09-01T17:40:02Z` |
| `finishedAt` | Instant | yes | Attempt end | `2026-09-01T17:41:18Z` |

Indexes: single-field on `jobId`, `ric` and `status`. No TTL — this collection grows with the number of backfill chunks executed.

## 7.5 Redis

| Key / cache name | Written by | Value | TTL | Read by |
|---|---|---|---|---|
| `GLOBAL_:vance_fx_rates_v3` | `RedisV3PersistenceObserver` | `VanceFxRatesCacheV3Res` — `{version:3, timestamp, rates:[VanceFxRatesRes…]}`, **pair-aware** | **60s** | Downstream services (pair-aware consumers) |
| `GLOBAL_:vance_fx_rates` | `RedisPersistenceObserver` (`@Deprecated(forRemoval=true)`) | `VanceFxRatesCacheRes` — `Map<Currency, VanceFxRatesRes>`, **INR-only** | **60s** | Legacy consumers, frozen per decision D7 |
| `GLOBAL_:fx_rate_goblin` | ❓ Unverified writer on this branch (`CommonGlobalCacheName.FX_RATE`) | | | `goblin-service` |
| `FeatureFlag` | `FeatureFlagServiceImpl` (`@Cacheable`) | Feature-flag JSON | **10 min** | Everything |
| `FxService_SyncFxRatesCache` | `GlobalForexRateServiceImpl.syncFxRates` (`@Cacheable`) | — (used as a **debounce**, not a value cache) | **5s** | Admin sync path |
| `FxService_RateHistogram` | `RateIntelligenceServiceImpl.getRateHistogram` (`@Cacheable`, key `'rate-intelligence-' + baseCurrency`) | `RateHistogramRes` | **57600s = 16h** | `GET /rate-intelligence/rate-histogram` |
| `FxService_MarketRatesLastSwitchInfoV2` | `VanceFxRatesCacheManager` | `MarketRatesSwitchCacheRes` — `Map<CurrencyPair, Long>` of last market-rate switch time | ❓ Unverified | The calculator's "sustaining" check |
| `FxService_RateAnalyticsLastSnapshotTime` | `RateAnalyticsServiceImpl` | Last snapshot epoch | ❓ Unverified | Analytics sampler |
| Latest-tick cache | `LatestTickCache` (market-rate-service) | Serialised latest `MarketRateTick` per RIC | ❓ Unverified (documented as 60s in `MVP1_ARCHITECTURE.md`) | `TickReadService.latest()` |

Key construction: `Constants.getCacheName(cacheName, prefix)` → `prefix + ":" + name`, with `GLOBAL_PREFIX = "GLOBAL_"`.

#### Why it's built this way

> 💡 **Why a 60-second TTL on the published rate:** the pipeline republishes every 5 seconds, so a 60s TTL gives 12 cycles of headroom. If the pipeline dies, the key expires within a minute and consumers get an explicit miss rather than an indefinitely stale rate. That is the intended failure mode — **a missing rate is safer than a wrong one.**

> ⚠️ **Gotcha:** `FxService_SyncFxRatesCache` (5 s) is on `syncFxRates()`, a `void` method. `@Cacheable` on a void method caches `null` — its only effect is to **debounce** repeated admin sync calls within a 5-second window. It is not caching rates. Don't "fix" it by giving it a return type.

> 🔥 **Incident risk:** Redis writes are wrapped in a resilience4j circuit breaker (`CircuitBreakerType.CACHE`, 50% failure rate over a 30-call window, 2 minutes open, 3 half-open probes). When it opens, `RedisV3PersistenceObserver` calls `forexRateEventProducer.produceRateUpdateEvent(false)` and logs `"Circuit open for redis v3 persistence"`. **The pipeline keeps running and MySQL keeps updating — but every downstream consumer reading Redis sees a stale/absent rate.** The gauge `redis.circuit_breaker.state` and monitors *[P1] FX API/Worker — Redis Cache Circuit Breaker Open* cover this. Both have measured max = **0** over 30 days.

## 7.6 Table → flow cross-reference matrix

| Store | Object | Read by | Written by |
|---|---|---|---|
| MySQL | `vance_fx_rate` | §10.1, §10.4, §10.5, §10.6, §10.7, H2 seed | §10.1 |
| MySQL | `feature_flags` | §10.1 (pairs + thresholds), §10.5 (alert bands), all admin flows | `POST /admin/feature-flag`, `/admin/fx-pairs/*`, `/admin/fx-rates-config/*` |
| MySQL | `rate_logging_config` | §10.8 rate-logging job | manual / admin |
| MySQL | `rate_logging` | analytics | §10.8 |
| MySQL | `user` | `UserRepo` (not the hot path) | external |
| H2 | `fx_rate_one_day_mem` | §10.4, §10.5 (gauges, `rateInfo`, `ExchangeRateV2`) | H2 seed + per-strategy `@Scheduled` (12 min) |
| H2 | `fx_rate_five_days_mem` | §10.4 | H2 seed + `@Scheduled` (60 min) |
| H2 | `fx_rate_one_month_mem` | §10.4, §10.5 (`resolveRateInfo`) | H2 seed + `@Scheduled` (360 min) |
| H2 | `fx_rate_six_months_mem` | §10.4 | H2 seed + `@Scheduled` (1440 min) |
| H2 | `fx_rate_one_year_mem` | §10.4, §10.5 (histogram) | H2 seed + `@Scheduled` (4320 min) |
| Mongo | `global_forex_rate` | §10.1 (rolling-average seed at boot) | §10.1 |
| Mongo | `forex_rate` | §10.7 (peak stats), §10.5 (histogram fallback), H2 seed | §10.1 (via observer) |
| Mongo | `recent_forex_rate` | §10.2 (daily average), H2 seed | §10.2 |
| Mongo | `fx_rate_every_x_minutes` | H2 seed | §10.2 |
| Mongo | `fx_rate_daily_avg` | H2 seed | §10.2 |
| Mongo | `vance_rate_snapshots` | analytics/BI | §10.1 (via observer) |
| Mongo | `market_rates` | §10.1 (`getMarketRates`, staleness ref), `GET /admin/market-rates` | §10.3, §10.1 (Google mirror) |
| Mongo | `market_rates_history` | `POST /admin/market-rates/history` | §10.3 |
| Mongo | `market_rates_converter_history` | `POST /admin/market-rates/history` | §10.3 |
| Mongo | `rate_alerts` | §10.9 legacy alert CRUD, legacy daily cron | §10.9 |
| Mongo | `rate_intelligence_alerts` | §10.7, §10.5 (`getRateAlertConfig`) | §10.5 (`PATCH /rate-alert`), §10.7 (cooldown stamp), §10.9 (mirror) |
| Mongo | `simulator_event_configs` | §10.5 (simulator card) | `/admin/simulator-events/*` |
| Mongo | `market_rate_ticks` | §10.11 read API, §10.10 dedup check | §10.10 streamer, §10.12 backfill |
| Mongo | `market_rate_ticks_outbox` | Debezium → Databricks | §10.10, §10.12, `POST /internal/outbox/backfill` |
| Mongo | `backfill_progress` | §10.12, `GET /v1/admin/rics` | §10.12, `POST /v1/admin/gap-repull`, `POST /v1/admin/progress` |
| Mongo | `lseg_backfill_runs` | audit / support | §10.12 |
| Redis | `GLOBAL_:vance_fx_rates_v3` | goblin & other services | §10.1 |
| Redis | `FxService_RateHistogram` | §10.5 | §10.5 |
| Redis | `FeatureFlag` | everything | `FeatureFlagServiceImpl` |

## 7.7 Data volumes and growth

All figures from Datadog, 30-day window, `env:prod`.

| Signal | Value | Query |
|---|---|---|
| Mongo commands/day — worker | **261,095.9** | `sum:fx_worker.mongodb_driver_commands_seconds.count{env:prod}.as_count().rollup(sum,86400)` |
| Mongo commands/day — market-rate-service | **72,358.3** | `sum:fx_market_rate_service.mongodb_driver_commands_seconds.count{env:prod}.as_count().rollup(sum,86400)` |
| Mongo commands/day — api-server | **44,829.9** | `sum:fx_api.mongodb_driver_commands_seconds.count{env:prod}.as_count().rollup(sum,86400)` |
| Ticks received/day (LSEG RTO) | **22,864** | `sum:fx_market_rate_service.market_rate_ticks_received.count{env:prod}.as_count().rollup(sum,86400)` |
| Ticks **written**/day | **14,589.9** | `sum:fx_market_rate_service.market_rate_ticks_written.count{…}` |
| Ticks **deduped**/day | **8,274.1** | `sum:fx_market_rate_service.market_rate_ticks_deduped.count{…}` |
| Rate pipeline cycles/day | **16,903.8** | `sum:fx_worker.fx_vance_update_rates_seconds.count{env:prod}.as_count().rollup(sum,86400)` |

**How to read this:** 16,903.8 pipeline cycles/day against a theoretical 17,280 (86400 ÷ 5) means the 5-second cron achieves **97.8%** of its nominal rate. Each cycle writes 1 `global_forex_rate` + 1 `forex_rate` + 1 `market_rates` (GOOGLE) document **per active pair**, plus a `vance_fx_rate` row update. With ~3 active pairs that is on the order of 150k Mongo writes/day from the pipeline alone — consistent with the worker's 261k commands/day.

**Hot objects, in order:** `forex_rate` (unbounded append, no TTL) > `global_forex_rate` (append + TTL churn) > `market_rate_ticks` (14.6k/day but a 10-year TTL) > `vance_rate_snapshots` (TTL 30d) > `vance_fx_rate` (17k updates/day on ~7 rows).

⚠️ **Not instrumented — no metric exists for:** Mongo collection sizes, document counts, index sizes, storage growth rate, replica lag, Mongo CPU/IOPS, MySQL CPU/IOPS/storage, Redis key count / eviction rate / memory. *Suggested addition:* enable the Datadog MongoDB and MySQL integrations (DBM) against the `appserver` cluster and the RDS instance, and the Redis integration against the ElastiCache node. Today the only DB-side visibility is client-side: driver command counts, pool gauges and Spring Data repository timers.

## 7.8 Caching summary

| What | Key | TTL | Invalidation | On miss |
|---|---|---|---|---|
| Feature flags | `FeatureFlag` | 10 min | Time only — **no explicit eviction on admin write** | Read MySQL |
| Published rate V3 | `GLOBAL_:vance_fx_rates_v3` | 60 s | Overwritten every 5s | Consumer's problem — key simply absent |
| Published rate V2 (legacy) | `GLOBAL_:vance_fx_rates` | 60 s | Overwritten every 5s | as above |
| Rate histogram | `FxService_RateHistogram:rate-intelligence-{base}` | 16 h | Time only | Recompute from `fx_rate_one_year_mem` + `forex_rate` |
| Admin sync debounce | `FxService_SyncFxRatesCache` | 5 s | Time only | Publishes another sync request |
| Latest tick | per-RIC | ❓ Unverified | Written on each tick | `TickReadService.latest()` falls through to Mongo and records `market_rate_read_cache_hit` miss |

> ⚠️ **Gotcha:** changing a feature flag through the admin API does **not** evict the Redis cache. Your change takes effect on all pods within **10 minutes**, not immediately, and different pods flip at different times. When making a rate-config change during an incident, wait the full 10 minutes before concluding it didn't work.

> ⚠️ **Gotcha:** the latest-tick cache hit counter is essentially **zero** in production (`fx_market_rate_service.market_rate_read_cache_hit` = **0.23/day**). Either the read API is barely used for `latest`, or the cache never hits. Worth investigating before relying on it.

## 7.9 Migration process and safe-change rules

There is **no migration framework** in this repository — no Flyway, no Liquibase, no `db/migration` directory. Schema changes are performed as follows:

| Store | How a change is made | Rules |
|---|---|---|
| **MySQL** | Manual DDL by a DBA, coordinated with the deploy. `hbm2ddl.auto: none` means Hibernate will never create or alter anything. | 1. **Additive first.** Add the nullable column, deploy code that tolerates null, backfill, then make it non-null. 2. Never rename — add + dual-write + drop. 3. `vance_fx_rate` is written every 5 s; do not run a blocking ALTER on it during market hours. |
| **H2** | Automatic (`hbm2ddl.auto: update`) — a new field in `entity/secondary/*` appears on the next pod restart. | Nothing to do. But remember the table is rebuilt from Mongo, so a new column starts empty until the seed populates it. |
| **MongoDB (ordinary collections)** | Schemaless. `spring.data.mongodb.auto-index-creation` is **not set** for api-server/worker (defaults to false in Boot 3) but **is `true`** for market-rate-service. | Adding a field is free. **Adding an `@CompoundIndex` on an api-server/worker entity does nothing at runtime** — you must create it manually. |
| **MongoDB (`market_rate_ticks`, `market_rate_ticks_outbox`)** | **Out of band, before the service boots.** Run `documents/mongo/market_rate_ticks_provision.js` with mongosh. The service only *verifies*. | `MarketRateMongoConfig.verifyCollections()` refuses to boot if the collection is missing or the index shape is wrong. TTL changes are a deliberate, separate DBA action (see `documents/PROD_MONGO_TS_SETUP.md`). |
| **Feature flags** | `POST /admin/feature-flag`, or the typed endpoints (`/admin/fx-pairs/*`, `/admin/fx-rates-config/*`). Seed SQL for a new env is `documents/insert-fx-pair-registry.sql`. | A malformed `fx_pair_registry` blocks pod startup. Validate against `FxPairRegistry` before writing. |

> 💡 **Why decision D6 says "TTL is not relied on":** the re-arch record states *"Annotation TTL (e.g. `@Indexed(expireAfterSeconds=1800)`) ≠ actual Mongo index TTL — indexes are managed at the cluster level and may diverge."* Treat the TTL annotations in this codebase as **documentation of intent**, not as a guarantee. Verify the real index with `db.<coll>.getIndexes()` before assuming data ages out.

## 7.10 Sample rows

**A `vance_fx_rate` row, GBP→INR, served from Google (the common case):**

```json
{
  "id": 3,
  "base_currency": "GBP", "quote_currency": "INR",
  "vance_rate": 108.4231,
  "raw_google_rates": 108.51, "normalized_google_rates": 108.4231,
  "market_rates": 108.39, "custom_rates": null,
  "effective_provider": "google_rates",
  "remarks": "default",
  "time": 1788285600123, "fetched_at_time": 1788285597000,
  "google_rate_last_changed_at": 1788285480000,
  "actual_rate": 108.51, "is_polling_enabled": true,
  "optlock": 4183221
}
```

**The same pair after a spike, absorbed by normalisation** — note `vance_rate` equals `normalized_google_rates`, not `raw_google_rates`:

```json
{
  "base_currency": "GBP", "quote_currency": "INR",
  "vance_rate": 108.4460,
  "raw_google_rates": 110.02, "normalized_google_rates": 108.4460,
  "effective_provider": "google_rates", "remarks": "default"
}
```

**The same pair after switching to the vendor rate** (Google deviated beyond the configured bound):

```json
{
  "base_currency": "GBP", "quote_currency": "INR",
  "vance_rate": 108.39,
  "raw_google_rates": 111.80, "normalized_google_rates": 111.80,
  "market_rates": 108.39,
  "effective_provider": "market_rates",
  "remarks": "significant deviation between market rates and google rates",
  "fetched_at_time": 1788285000000
}
```

**A `rate_intelligence_alerts` document, EVENT_BASED, armed and never yet fired:**

```json
{
  "_id": "66f3a1c2e4b0a1d2c3e4f5a6",
  "user_id": "3f9c1b7e-2a4d-4f8b-9c1e-7d5a2b8e4c10",
  "alert_type": "EVENT_BASED",
  "base_currency": "GBP",
  "enabled": true,
  "event_based_rate_threshold": 110.25,
  "calendar_start_day": null, "calendar_end_day": null,
  "last_alert_triggered_at": null,
  "created_at": "2026-08-14T09:12:44Z", "updated_at": "2026-08-14T09:12:44Z"
}
```

**A `market_rate_ticks` document (RTO), trimmed:**

```json
{
  "meta": { "source": "lseg-rto", "provider": "lseg", "ric": "GBP=", "domain": "MarketPrice" },
  "dateTime": ISODate("2026-09-01T17:58:03.221Z"),
  "bidPrice": NumberDecimal("1.2718"),
  "askPrice": NumberDecimal("1.2721"),
  "midPrice": NumberDecimal("1.27195"),
  "type": "QUOTE",
  "currency": "GBP", "exCntrbId": "BARC", "loc": "LON", "dealingCode": "",
  "sourceReference": "lseg-rto:1788285483221:41",
  "date": "2026-09-01", "exchTime": ISODate("2026-09-01T17:58:03.200Z"),
  "ingestedAt": ISODate("2026-09-01T17:58:03.512Z"),
  "rawResponse": { "BID": "1.2718", "ASK": "1.2721", "CURRENCY": "GBP", "...": "..." }
}
```

**A `backfill_progress` row mid-BULK:**

```json
{
  "source": "lseg-tickhistory", "ric": "GBP=",
  "filledThrough": ISODate("2019-04-01T04:00:00Z"),
  "targetThrough": ISODate("2026-08-31T17:58:00Z"),
  "mode": "BULK", "windowSize": "PT4H",
  "consecutiveFailures": 0, "lastError": null,
  "nextAttemptAt": ISODate("2026-09-01T18:00:30Z"),
  "updatedAt": ISODate("2026-09-01T17:58:12Z")
}
```

---

# 8. API surface

## 8.1 How auth works, in one paragraph

There are exactly **three** authentication modes, and which one applies is decided by the URL path first and the method annotation second.

1. **JWT (customer).** Any path that is not in `AuthenticationMiddleware.isOpenEndpoint()` and does not contain `/admin` requires an `Authorization: <JWT>` header. The filter base64-decodes the payload (it does **not** verify the signature) and puts `claims.sub` into MDC as `user_id`. Missing or malformed → **401** with body `{"error_code":"USER_AUTHENTICATION_FAILED", …}`.
2. **Service token.** Methods annotated `@ServiceTokenAuthorizer` require a `token` header exactly equal to the `security.token` property. Mismatch or missing → **401 `INVALID_AUTH_TOKEN`**.
3. **fx-admin role token.** Methods annotated `@FxAdminAuthorizer` (market-rate-service only today) accept **either** `fx-admin.role-token` **or** `security.token` (transitional fallback). Missing header → **401 `INVALID_AUTH_TOKEN`**; present-but-wrong → **403 `FORBIDDEN_FX_ADMIN`**.

An endpoint with **no annotation** under `/admin/**` is therefore **completely unauthenticated** — see the gotcha at the end of [§8.3](#83-admin-endpoints-fx-api-service).

## 8.2 Customer endpoints (fx-api-service, base `/fx-api-service`)

> 🔄 **New since 2026-09-01: rate page V2** (`RatePageV2Controller`, JWT, base `/rate-intelligence/v2`):
> - `GET /rate-intelligence/v2`: the page payload.
> - `GET /rate-intelligence/v2/live/{baseCurrency}/{quoteCurrency}`: the live rate. The app polls it every 10 s, and a 3 s Redis cache (`FxService_RatePageRate`) absorbs the polls.
> - `PATCH /rate-intelligence/v2/rate-alert` with body `{alert: PEAK|TARGET|DAILY, enabled, rate}`.
>
> `GET /rate-intelligence` now also reads the `x-app-platform` header. No traffic or latency figures exist for these endpoints in the repo.

### `GET /rates/{baseCurrency}` — the rate chart (v1, INR-only)

| | |
|---|---|
| **Purpose (plain English)** | "Give me the rate history I need to draw the chart on the FX screen, plus my alert settings so the UI can show the marker." |
| **Auth** | JWT |
| **Path param** | `baseCurrency` — **ignored**. The controller overwrites it with the currency derived from the caller's country (`ForexRatesController.java:37`). |
| **Query** | `time_span` = `ONE_DAY` \| `FIVE_DAYS` \| `ONE_MONTH` (default) \| `SIX_MONTHS` \| `ONE_YEAR` |
| **Response** | `ForexRatesSearchRes` |
| **Status codes** | 200; 401 (bad JWT); 400 (unparseable `time_span` enum); 500 |
| **Idempotency** | Pure read |
| **Rate limit** | None in this service. ❓ Unverified whether the ingress applies one. |
| **Pagination** | None — the full series for the span is returned |
| **Volume** | **24,752 req/day**; mean 14.25 ms; APM p50 13.67 / p95 18.45 / p99 30.42 ms; max observed 1.781 s |
| **Deep dive** | [§10.4](#104-flow--the-rate-chart-get-ratesbasecurrency) |

```bash
curl -s 'https://<host>/fx-api-service/rates/GBP?time_span=ONE_MONTH' \
  -H 'Authorization: eyJhbGciOi…' -H 'x-device-id: abc-123'
```

```json
{
  "base_currency": "GBP", "quote_currency": "INR",
  "time_span": "ONE_MONTH", "data_points_count": 121,
  "active_alert": 110.0, "min_alert_rate": 97.58, "max_alert_rate": 119.26,
  "rate_alert_enabled": true, "rate_alert_v2_enabled": true,
  "data": [ { "time": 1788285600000, "rate": 108.4231 }, { "time": 1788264000000, "rate": 108.19 } ]
}
```

> ⚠️ **Gotcha:** `{baseCurrency}` in the path is decorative. `ForexRatesController.searchForexRates` line 37 does `baseCurrency = Currency.convertFromCountry(user.getCountry());` — a UK user requesting `/rates/AED` gets GBP data. This is deliberate (the v1 contract predates multi-currency) but it means **you cannot use this endpoint to probe another corridor**. Use `/v2/rates/{base}/{quote}`.

### `GET /v2/rates/{baseCurrency}/{quoteCurrency}` — the rate chart (pair-aware)

Same response shape; both path params are honoured. `time_span` identical. Auth: JWT. ⚠️ **Not instrumented** — this URI does not appear in the `fx_api.http_server_requests_seconds` tag values over 30 days, i.e. **zero production traffic**. It exists for the PHP corridors, which are not yet activated.

### `GET /rate-intelligence` — the Rate Intelligence screen

| | |
|---|---|
| **Purpose (plain English)** | One call that builds the entire Rate Intelligence screen: the currency header, the alert banner, the "add widget" card, the prediction contests, the 24h/7d/30d gauges, your last transaction, and the rate simulator. |
| **Auth** | JWT (needs `user_id` to resolve country) |
| **Params** | none |
| **Response** | `RateIntelligenceRes` — a deeply nested UI DTO (33 supporting DTOs in `dto/rate_intelligence/`) |
| **Volume** | **8,187 req/day**; mean **76.2 ms** — the slowest endpoint by mean; APM p50 49.16 / p95 144.76 / p99 **263.77 ms**; max observed **16.5 s** |
| **Fan-out** | user-service (country), prediction-service (contests, 3s budget), goblin-service (last order), MySQL (rate), H2 ×3 (gauges), Mongo (simulator events) |
| **Deep dive** | [§10.5](#105-flow--rate-intelligence-get-rate-intelligence) |

> 🔥 **Incident risk:** this endpoint fans out to **two internal services synchronously**. Measured downstream p99s: `POST /goblin-service/admin/order/unified/query/single` = **191.54 ms**, `GET /prediction/api/v1/me/contests` = **93.23 ms**. Only prediction-service has a dedicated 3-second timeout budget; **goblin-service runs on the shared 15-second default**. A slow goblin therefore holds a Tomcat thread for up to 15 s. The 16.5 s max observed latency is consistent with exactly that.

### `GET /rate-intelligence/forex/rates-v2/{baseCurrency}/{quoteCurrency}` — the live rate tile

| | |
|---|---|
| **Purpose** | The small "1 GBP = 108.42 INR ↑" tile: the current rate, the rate 5 minutes ago (for the arrow), and an optional "High Rates" badge. |
| **Auth** | **None** — explicitly on the open-endpoint list |
| **Response** | `ExchangeRateV2Res`: `{rate, provider, past_rate, rate_info}` |
| **Volume** | **33,327 req/day** — the busiest *customer* endpoint; mean 3.51 ms; APM p50 3.80 / p95 7.35 / p99 16.04 ms |

> ⚠️ **Gotcha:** the `provider` field is **hard-coded to the literal string `"custom_rates"`** (`RateIntelligenceServiceImpl.java:98`), regardless of the real `effective_provider`. Also, the `{quoteCurrency}` path variable is accepted and then **ignored** — the query pins `Currency.INR` (line 86). Both are known INR-coupling issues; see `documents/rate-intelligence-inr-coupling-audit.md`.

> ⚠️ **Gotcha:** `rate_info` is documented in the DTO as `"max" | "stable" | "min"` but the implementation only ever returns the string **`"High Rates"`** or `null` (`resolveRateInfo`, lines 104-122). The DTO comment is stale.

### `GET /rate-intelligence/rate-histogram?base_currency=GBP`

Monthly % variation (month-open → month-close) for the last 6 months, compared across the current year and the two prior years. Auth: JWT. Cached in Redis for **16 hours** per base currency. **6,703 req/day**; mean 7.08 ms; max observed **13.26 s** (a cold cache recompute).

### `GET /rate-intelligence/rate-alert` and `PATCH /rate-intelligence/rate-alert`

| | GET | PATCH |
|---|---|---|
| Purpose | Read the user's three alert toggles + the slider bounds | Save them |
| Auth | JWT | JWT |
| Body | — | `RateAlertConfigReq`: `{peak_rate_enabled, event_based_enabled, time_sensitive_enabled, calendar_start_day, calendar_end_day, event_based_rate_threshold}` |
| Response | `RateAlertBottomSheetRes` | same |
| Errors | 400 `TIME_SENSITIVE_CALENDAR_REQUIRED` if `time_sensitive_enabled` is true without both calendar days | same |
| Idempotency | read | **Yes** — three targeted Mongo upserts keyed on `(user_id, alert_type)` |
| Volume (combined) | **7,728 req/day**; mean 15.56 ms; max 1.838 s | |

> 💡 **Why three upserts instead of one `saveAll`:** the code comment at `RateIntelligenceServiceImpl.java:268-270` records the bug this fixed — *"the previous saveAll rewrote all three documents from a snapshot of the collection, so two concurrent saves could each miss the other's insert and duplicate a (user, type) pair."* The unique index `user_alert_type_idx` plus per-type upsert makes the write idempotent under concurrency.

### `GET|POST|PUT|DELETE /alert` — legacy rate alerts

| Method | Path | Purpose | Body | Notes |
|---|---|---|---|---|
| GET | `/alert` | List the user's non-archived `DAILY_ALERT`s | — | |
| POST | `/alert` | Create one. Forces `type = DAILY_ALERT`. | `CreateAlertReq` `{type, currency, rate, channels}` | 400 `ALERT_ALREADY_EXIST_FOR_THIS_USER` if one exists. Also **mirrors** into `rate_intelligence_alerts` as EVENT_BASED. |
| PUT | `/alert/{alert-id}` | Update rate/channels | `CreateAlertReq` | 400 `ALERT_NOT_FOUND`, 400 `INVALID_ALERT_UPDATE_REQ` |
| DELETE | `/alert/{alert-id}` | Soft delete (`archived = true`); returns the remaining list | — | Also **disables** the mirrored EVENT_BASED alert |
| POST | `/alert/order` | **Service-to-service.** Archive the user's `RATE_ALERT` after an order completes. | `OrderCompletedReq` `{order_id, user_id}` | `@ServiceTokenAuthorizer` **and** on the open-endpoint list, so JWT is skipped |

Volume: `/alert` **139 req/day** (mean 4.30 ms), `/alert/{alert-id}` **3.6 req/day** (mean 23.0 ms). Business counters: **1.87 creates/day**, **3.30 updates/day**, **0.45 deletes/day**.

### `GET /health`

Returns `200 "Welcome to Vance fx-api-service!"`. Unauthenticated. **48,212 req/day** — pure load-balancer probing, ~22% of all traffic.

## 8.3 Admin endpoints (fx-api-service)

All under `/fx-api-service/admin/**`, which **bypasses JWT** by path. The annotation column is what actually protects them.

| Method | Path | Auth annotation | Purpose | Volume/day |
|---|---|---|---|---|
| POST | `/admin/ia/v1/query` | **none** ⚠️ | Intelligent-Aggregation provider: returns `LATEST_FX_RATE`, `FX_RATES_HISTORICAL_SUMMARY`, `RATE_ALERTS_SUMMARY` for a user+country. 🔄 *2026-12-21:* it also returns `FX_RATES_ONE_MONTH_TREND`, `fx_rates_five_day_trend` and `fx_rate_peak_status`, and `RATE_ALERTS_SUMMARY` adds `is_peak_rate_alert_enabled` | **80,454** |
| GET | `/admin/rates/{baseCurrency}` | `@ServiceTokenAuthorizer` | Admin chart data, INR-only. `time_span`, `required_data_points` | 429 |
| GET | `/admin/v2/rates/{base}/{quote}` | `@ServiceTokenAuthorizer` | Pair-aware version | 0 (no traffic) |
| POST | `/admin/fx-rates/get-and-sync` | `@ServiceTokenAuthorizer` | Publish an async sync request to SQS **and** return current rates (INR-only map) | 31.9 |
| POST | `/admin/v2/fx-rates/get-and-sync` | `@ServiceTokenAuthorizer` | Same, pair-aware `Set<VanceFxRatesRes>` | 0.21 |
| GET | `/admin/vance-fx-rates` | `@ServiceTokenAuthorizer` | All current rates, INR-only map | 14.6 |
| GET | `/admin/v2/vance-fx-rates` | `@ServiceTokenAuthorizer` | All current rates, pair-aware set | 0 |
| GET | `/admin/vance-rates/{currency}` | `@ServiceTokenAuthorizer` | One rate, thin DTO, INR-pinned | 1.26 |
| GET | `/admin/vance-rates/v2/{base}/{quote}` | `@ServiceTokenAuthorizer` | One rate, full DTO | 0 |
| POST | `/admin/feature-flag` | **none** ⚠️ | Upsert any feature flag | 0.29 |
| GET | `/admin/feature-flag/{featureName}` | **none** ⚠️ | Read a flag's raw value | 2.45 |
| GET | `/admin/fx-pairs` | `@ServiceTokenAuthorizer` | List the pair registry | 0 |
| GET | `/admin/fx-pairs/{from}/{to}` | `@ServiceTokenAuthorizer` | One pair | 0 |
| POST | `/admin/fx-pairs` | `@ServiceTokenAuthorizer` | Add a pair (201) | 0 |
| PATCH | `/admin/fx-pairs/{from}/{to}` | `@ServiceTokenAuthorizer` | Change its `google_id` | 0 |
| POST | `/admin/fx-pairs/{from}/{to}/activate` | `@ServiceTokenAuthorizer` | `active = true` → the pipeline starts computing it | 0 |
| POST | `/admin/fx-pairs/{from}/{to}/deactivate` | `@ServiceTokenAuthorizer` | `active = false` | 0 |
| DELETE | `/admin/fx-pairs/{from}/{to}` | `@ServiceTokenAuthorizer` | Remove from the registry (204) | 0 |
| GET | `/admin/fx-rates-config` | `@ServiceTokenAuthorizer` | Read `vance_fx_rates_config_v2` | 0 |
| PUT | `/admin/fx-rates-config/market/{from}/{to}` | `@ServiceTokenAuthorizer` | Upsert the market-rate rules for a pair | 0 |
| DELETE | `/admin/fx-rates-config/market/{from}/{to}` | `@ServiceTokenAuthorizer` | Remove them | 0 |
| PUT | `/admin/fx-rates-config/custom/{from}/{to}` | `@ServiceTokenAuthorizer` | **Pin a manual rate** | 0 |
| DELETE | `/admin/fx-rates-config/custom/{from}/{to}` | `@ServiceTokenAuthorizer` | Unpin | 0 |
| PUT | `/admin/fx-rates-config/thresholds` | `@ServiceTokenAuthorizer` | Update global staleness/sustain/normalisation thresholds | 0 |
| GET | `/admin/market-rates` | `@ServiceTokenAuthorizer` | Latest vendor snapshots, INR-only | 0 |
| GET | `/admin/market-rates/v2` | `@ServiceTokenAuthorizer` | Pair-aware | 0 |
| POST | `/admin/market-rates/fetch` | `@ServiceTokenAuthorizer` | Force a vendor fetch now | 0 |
| POST | `/admin/market-rates/history` | `@ServiceTokenAuthorizer` | Query `market_rates_history` — see `README_MARKET_RATE_HISTORY_API.md` | 0 |
| GET | `/admin/cross-currency/rate` | **none** ⚠️ | Cross-rate for the currency converter. `fromCurrency`, `toCurrency`, optional `amount` | 0 |
| GET | `/admin/rate-intelligence/alerts?userId=` | **none** ⚠️ | Read a user's alert documents | 0 |
| GET | `/admin/rate-intelligence/alerts/config?user_id=` | `@ServiceTokenAuthorizer` | Read a user's alert bottom-sheet state | **13,801** |
| PATCH | `/admin/rate-intelligence/alerts/{id}` | **none** ⚠️ | Patch enabled / threshold / calendar days | 0 |
| POST | `/admin/rate-intelligence/alerts/{id}/reset-trigger` | **none** ⚠️ | Clear the cooldown stamp so the alert can fire again | 0 |
| GET/POST/PATCH/DELETE | `/admin/simulator-events[/{eventKey}]` | **none** ⚠️ | CRUD the rate-simulator event catalogue | 0 |

> 🔥 **Incident risk — unauthenticated admin endpoints.** Eleven of the endpoints above carry **no** auth annotation, and because their path contains `/admin` they also bypass the JWT filter (`AuthenticationMiddleware.isAdminEndpoint`, line 59-62). Anything that can route to the pod can, today, **write feature flags** (`POST /admin/feature-flag`) — which includes pinning an arbitrary custom FX rate — and **mutate any user's alert configuration**. This is only mitigated by network placement. Treat `POST /admin/feature-flag` in particular as a privileged, unauthenticated write to the pricing configuration.
>
> Note `/admin/ia/v1/query` (80,454 req/day) and `/admin/rate-intelligence/alerts/config` (13,801 req/day) are *live, high-volume, service-to-service* endpoints under the same `/admin` prefix — the second one *is* token-protected, the first is not.

## 8.4 market-rate-service endpoints (base `/market-rate-service`)

| Method | Path | Auth | Purpose |
|---|---|---|---|
| GET | `/v1/ticks/latest?ric=&price=` | `@ServiceTokenAuthorizer` | Latest tick for a RIC. `price` ∈ `bid|ask|mid` narrows the response. 404 `RIC_NOT_FOUND`, 400 `INVALID_PRICE_TYPE` |
| GET | `/v1/ticks/at?ric=&time=&price=` | `@ServiceTokenAuthorizer` | Last tick at or before `time` (epoch ms). 404 `NO_TICK_BEFORE_TIME` |
| GET | `/v1/ticks/range?ric=&from=&to=&limit=` | `@ServiceTokenAuthorizer` | Ticks in `[from, to]`. `limit` default 1000, **capped at 10000**. 400 `TICK_INVALID_TIME_RANGE` if `from >= to`, 400 `INVALID_LIMIT` if `limit <= 0` |
| POST | `/admin/market-rates/lseg-history` | `@ServiceTokenAuthorizer` | Bulk tick history query |
| GET | `/admin/market-rates/latest-rate?ric=` | `@ServiceTokenAuthorizer` | Single `{time, fx_rate}` for a RIC |
| GET | `/v1/admin/rics` | `@FxAdminAuthorizer` | Per-RIC operational summary: latest tick, age, market hours, backfill progress, mode, failures, last error, next attempt |
| GET | `/v1/admin/rics/{ric}/tick-count?from=&to=&ingested_from=&ingested_to=` | `@FxAdminAuthorizer` | Count ticks in an event-time window, optionally bounded by write time — the duplicate-detection tool |
| POST | `/v1/admin/rics/{ric}/backfill` | `@FxAdminAuthorizer` | Rewind the backfill watermark for one RIC |
| POST | `/v1/admin/rics/{ric}/retry-now` | `@FxAdminAuthorizer` | Clear `nextAttemptAt` so the next cron tick retries immediately |
| DELETE | `/v1/admin/rics/{ric}/progress` | `@FxAdminAuthorizer` | Delete the progress row |
| POST | `/v1/admin/gap-repull` | `@FxAdminAuthorizer` | Rewind one or all RICs to a point in time. Body `{ric?, from?}`; `from` defaults to a fixed window before now |
| POST | `/v1/admin/progress` | `@FxAdminAuthorizer` | Create a progress row for a `(source, ric)` |
| POST | `/internal/outbox/backfill?from=&to=` | **none** ⚠️ | Re-mirror already-persisted ticks into the CDC outbox |

Volume: **14,396 HTTP req/day** across the whole service (`sum:fx_market_rate_service.http_server_requests_seconds.count{env:prod}` — includes health and actuator). ⚠️ **Not instrumented per-URI** — the `uri` tag is not broken out in the Datadog metric context for this service, so there is no per-endpoint split. *Suggested addition:* the metric is already tagged; add a `by {uri}` panel to the dashboard.

Read-API latency: `market_rate_read_request_seconds_max` peaked at **93.64 s** over 30 days — see [§19.9](#199-a-936-second-read-api-request).

## 8.5 fx-worker-service endpoints

| Method | Path | Auth | Purpose |
|---|---|---|---|
| GET | `/fx-worker-service/health` | none (open-endpoint list) | Liveness |
| GET | `/fx-worker-service/actuator/{health,prometheus}` | none | Scraping |

That's the entire HTTP surface. The worker is driven by clocks and queues.

## 8.6 Error taxonomy

`ApiResponseTemplate` is the single enum of error codes; `GlobalExceptionHandler` maps `ApiException` → its declared `HttpStatus` and emits `{timestamp, status, message, path, error_code}`.

| Code | HTTP | Meaning |
|---|---|---|
| `SERVER_ERROR` | 500 | Catch-all |
| `DATA_VALIDATION_EXCEPTION` | 400 | Bean-validation failure |
| `USER_AUTHENTICATION_FAILED` | 401 | Missing/undecodable JWT |
| `USER_NOT_FOUND` | 400 | user-service returned nothing |
| `INVALID_AUTH_TOKEN` | 401 | Missing/wrong `token` header |
| `FORBIDDEN_FX_ADMIN` | 403 | `token` present but not the fx-admin role token |
| `EVENT_PARSING_ERROR` | — | SQS/event deserialisation |
| `RATE_SHOULD_NOT_BE_NULL` | 400 | Alert create/update without a rate |
| `CHANNEL_LIST_EMPTY` | 400 | Alert create without channels |
| `ALERT_NOT_FOUND` | 400 | Unknown alert id |
| `INVALID_ALERT_UPDATE_REQ` | 400 | Update body doesn't match the alert type |
| `MISSING_ALERT_CURRENCY` | 400 | |
| `ALERT_ALREADY_EXIST_FOR_THIS_USER` | 400 | One `DAILY_ALERT` per user |
| `VANCE_FX_RATE_NOT_FOUND` | 404 | No `vance_fx_rate` row for the pair |
| `MARKET_RATE_FETCH_FAILED` | 500 | Vendor fetch failed |
| `MARKET_RATE_PROVIDER_ERROR` | 502 | Vendor returned an error |
| `MARKET_RATE_NOT_FOUND` | 404 | |
| `INVALID_MARKET_RATE_HISTORY_REQUEST` | 400 | Missing required field / bad limit |
| `INVALID_CURRENCY_FOR_HISTORY` | 400 | Currency outside the allowed set |
| `INVALID_PROVIDER_FOR_HISTORY` | 400 | Provider outside `{OPEN_EXCHANGE_RATE, XE_COM}` |
| `INVALID_TIME_RANGE` | 400 | `start_time >= end_time` |
| `FX_DATA_UNAVAILABLE` | 503 | Rate data temporarily unavailable |
| `TIME_SENSITIVE_CALENDAR_REQUIRED` | 400 | TIME_SENSITIVE enabled without calendar days |
| `SIMULATOR_EVENT_NOT_FOUND` | 404 | |
| `SIMULATOR_EVENT_ALREADY_EXISTS` | 409 | Duplicate `event_key` |
| `RIC_NOT_FOUND` | 404 | RIC not in the allow-list, or no tick |
| `NO_TICK_BEFORE_TIME` | 404 | `/v1/ticks/at` miss |
| `INVALID_PRICE_TYPE` | 400 | `price` not `bid|ask|mid` |
| `TICK_INVALID_TIME_RANGE` | 400 | |
| `INVALID_LIMIT` | 400 | |
| `UPSTREAM_SOURCE_UNAVAILABLE` | 503 | LSEG unreachable |
| `BACKFILL_INVALID_WINDOW` | 400 | `from >= to`, or missing progress fields |
| `BACKFILL_RIC_NOT_CONFIGURED` | 400 | RIC not in the ticker catalogue |
| `BACKFILL_INFLIGHT_CONFLICT` | 409 | Job already running for `(ric, from, to)` |
| `BACKFILL_PROGRESS_ALREADY_EXISTS` | 409 | |
| `BACKFILL_PROGRESS_NOT_FOUND` | 404 | |
| `JOB_NOT_FOUND` | 404 | |

**Observed distribution (30 days, fx-api, excluding `/actuator/prometheus`):**

| Status | Requests/day | Share |
|---|---|---|
| 200 | 213,170.5 | 99.982% |
| 400 | 38.43 | 0.018% |
| 500 | **0.33** | 0.00015% |

*Query:* `sum:fx_api.http_server_requests_seconds.count{env:prod,!uri:/actuator/prometheus} by {status}.as_count().rollup(sum, 86400)`, scalar avg over 30 days.

**How to read this:** one 5xx every three days. The `[P1] FX API Service — Overall HTTP Error Rate > 2%` monitor has ~13,000× of headroom against the current baseline; it will only fire in a genuine outage, not on noise. The 4xx floor of ~38/day is almost certainly clients sending bad enum values (`time_span`, `Currency`) — worth a breakdown, but not an alert.

---

# 9. Async surface (queues, events, schedulers)

## 9.1 Queue map

```mermaid
flowchart LR
    subgraph W1["fx-worker-service"]
      SEED["GlobalForexRateServiceImpl<br/>.seedForexRates() every 5s"]
      CONS1["FxRatesEventConsumer"]
      CONS2["FxSyncRequestConsumer"]
      RIPROD["RateIntelligenceEventProducer"]
      EH1["PeakRateAlertEventHandler"]
      EH2["TargetRateAlertEventHandler"]
    end
    subgraph API["fx-api-service"]
      SYNCPUB["FxSyncRequestPublisher"]
    end

    Q1["fx-rates-consumer-prod-01.fifo"]
    D1["fx-rates-consumer-prod-01-dlq.fifo"]
    Q2["fx-sync-request-prod-01.fifo"]
    D2["fx-sync-request-prod-01-dlq.fifo"]
    Q3["eventbus-fx-service-v2-prod-01.fifo"]
    D3["eventbus-fx-service-v2-prod-01-dlq.fifo"]

    SEED -->|"FxRatesEvent GOOGLE_RATES_PUBLISHED<br/>groupId=FxRatesProcessor"| Q1
    Q1 --> CONS1
    Q1 -.->|"after maxReceiveCount"| D1

    SYNCPUB -->|"FxSyncRequestEvent"| Q2
    Q2 --> CONS2
    Q2 -.-> D2

    RIPROD -->|"Event fx_rate.* / peak_rate.*<br/>groupId=currency"| Q3
    Q3 --> EH1
    Q3 --> EH2
    Q3 -.-> D3
```

**What to look at:** the eventbus queue (`Q3`) is both **produced to and consumed from by the same worker pod**. The producer runs on a 10-second schedule and the consumer polls with 5 pollers. This is deliberate — it makes the alert evaluation restartable and gives it DLQ semantics — but it means an eventbus outage is *self-contained*: nothing outside fx-service is on that path.

## 9.2 `fx-rates-consumer-prod-01.fifo` — the rate pipeline queue

#### What's happening (plain English)

Every five seconds the worker asks Google for rates and drops the answer on a queue instead of processing it immediately. A moment later it picks its own message back up and does the maths. If the maths throws, SQS re-delivers the message; if it keeps throwing, the message lands in a dead-letter queue where a human can look at it.

#### How it works in code

| Property | Value | Source |
|---|---|---|
| Queue URL | `${FX_RATES_PROCESSOR_QUEUE_URL}` (prod: `fx-rates-consumer-prod-01.fifo`) | secret |
| Region | `${FX_RATES_PROCESSOR_QUEUE_REGION}` | secret |
| Type | **FIFO** | `.fifo` suffix |
| Polling enabled | `${FX_RATES_PROCESSOR_QUEUE_POLLING:false}` — **must be explicitly enabled** | `worker/application.yaml` |
| Poller count | **1** | `worker/application.yaml` |
| `MessageGroupId` | `"FxRatesProcessor"` — a single constant → **strict global ordering** | `FxRatesPublisherService.pushFxRates` |
| `MessageDeduplicationId` | `now.toString()` (epoch ms) | same |
| Producer | `FxRatesPublisherService` (worker) | |
| Consumer | `FxRatesEventConsumer implements SqsMessageReceiver` | |
| Visibility timeout / maxReceiveCount / batch size | ❓ **Unverified** — set on the AWS queue, not in this repo or in any IaC here | |

**Message schema** (`FxRatesEvent`):

```json
{
  "type": "GOOGLE_RATES_PUBLISHED",
  "time_stamp": 1788285600123,
  "payload": {                       // DEPRECATED, INR-only, Currency-keyed
    "GBP": { "time": 1788285597, "rate": 108.51 },
    "AED": { "time": 1788285597, "rate": 23.87 }
  },
  "payload_by_pair": {               // canonical, CurrencyPair-keyed
    "GBP-INR": { "time": 1788285597, "rate": 108.51 },
    "AED-INR": { "time": 1788285597, "rate": 23.87 }
  }
}
```

Consumer routing (`FxRatesEventConsumer.handleGoogleFxRatesPublished`, lines 127-157): prefer `payloadByPair`; else fall back to `payload`, casting each `Currency` key to `(base, INR)` and logging a `TODO(slice-5-dual-write-cleanup)` WARN; else log and skip.

Error handling (`receive`, lines 73-87): any exception is logged **with the full message body** and rethrown as `RuntimeException`, which prevents the delete and lets SQS re-deliver.

**Production numbers (30 days):**

| Metric | Value | Query |
|---|---|---|
| Messages sent/day | **16,903.5** | `sum:aws.sqs.number_of_messages_sent{queuename:fx-rates-consumer-prod-01.fifo}.as_count().rollup(sum,86400)` |
| Messages received/day | **16,903.4** | `…number_of_messages_received…` |
| Messages deleted/day | **16,903.4** | `…number_of_messages_deleted…` |
| Backlog (visible), avg | **0.0005** | `avg:aws.sqs.approximate_number_of_messages_visible{queuename:fx-rates-consumer-prod-01.fifo}` |
| Backlog (visible), **max** | **13** | `max:…` |
| Oldest-message age, avg | **0.0026 s** | `avg:aws.sqs.approximate_age_of_oldest_message{…}` |
| Oldest-message age, **max** | **59 s** | `max:…` |
| Per-message processing time, mean | **194.2 ms** | `sum:fx_worker.fx_consumer_rates_event_duration_seconds.sum{env:prod}.as_count() / …count{…}.as_count()` |
| Per-message processing time, **max** | **7.182 s** | `max:fx_worker.fx_consumer_rates_event_duration_seconds_max{env:prod}` |
| DLQ messages sent/day | **0** | `sum:aws.sqs.number_of_messages_sent{queuename:fx-rates-consumer-prod-01-dlq.fifo}.as_count().rollup(sum,86400)` |
| DLQ depth, max | **2** | `max:aws.sqs.approximate_number_of_messages_visible{queuename:fx-rates-consumer-prod-01-dlq.fifo}` |
| DLQ depth, 7-day avg | **0.362** | `avg:aws.sqs.approximate_number_of_messages_visible{…dlq.fifo}` (7d) |

**How to read this:** sent ≈ received ≈ deleted means every message is processed exactly once and nothing is stuck. A backlog of 13 and an oldest-message age of 59 s were both one-off events in a 30-day window; the steady state is effectively empty. The 2 messages that reached the DLQ are still there — the DLQ has a **non-zero standing depth**, meaning nobody has drained it. See [§15.7](#157-draining-the-fx-rates-dlq).

> 💡 **Why a single `MessageGroupId`:** rate messages must be processed in order — an older rate overwriting a newer one would move the published rate backwards. One group id gives FIFO global ordering at the cost of no parallelism, which is fine at 0.2 msg/s.

> 💡 **Why the pipeline survives an SQS outage:** `GlobalForexRateServiceImpl.publishFxRatesEventOrFallBack()` catches any publish failure and calls `processFxRates()` **inline** in the worker JVM. Only if *both* fail does it Slack a `PANIC:` message. The javadoc on `FxSyncRequestConsumer` notes the fallback is safe specifically *because* it runs in the worker JVM, where the normalisation window (`VanceAvgFxRateMap`) is maintained.

> ⚠️ **Gotcha:** the exception path logs `message.body()` at ERROR. The body contains every currency rate — not PII, but it is a large log line at high volume. This contributes to the worker's **1,009,644 INFO log events/day**.

## 9.3 `fx-sync-request-prod-01.fifo` — admin-triggered sync

| Property | Value |
|---|---|
| Producer | `FxSyncRequestPublisher` in **api-server** (`queues.fx-sync-request-queue.polling-enabled: false` — api-server publishes only) |
| Consumer | `FxSyncRequestConsumer` in **worker** |
| Trigger | `POST /admin/fx-rates/get-and-sync` or `/admin/v2/…` |
| Message | `FxSyncRequestEvent {request_id, timestamp, source}` — `source` is `"admin-api"` |
| Effect | `globalForexRateService.syncFxRates()` — an out-of-band Google fetch + publish |

**Production (30 days):** sent **32.07/day**, received **32.03/day**, oldest-message age max **0 s**, DLQ depth max **0**.

> 💡 **Why the API doesn't just call `syncFxRates()` itself:** the comment at `AdminController.java:73-82` spells it out — the returned rates are the *current* DB rates, not the result of the sync, because the sync runs asynchronously **in the worker**. Running it in api-server would touch `VanceAvgFxRateMap`, which is JVM-local static state that only the worker legitimately owns. The removed `/admin/fx-rates/force-sync` endpoint is memorialised as a comment at lines 100-102 for the same reason.

## 9.4 `eventbus-fx-service-v2-prod-01.fifo` — rate-intelligence alert events

| Property | Value |
|---|---|
| URL (prod) | `https://sqs.eu-west-2.amazonaws.com/383313560245/eventbus-fx-service-v2-prod-01.fifo` |
| URL (default/stage in base yaml) | `https://sqs.ap-south-1.amazonaws.com/878097483768/eventbus-fx-service-v2-01.fifo` |
| Poller count | **5** |
| Polling enabled | `true` in both api-server and worker prod configs |
| `MessageGroupId` | the **currency name** (`GBP`, `AED`, …) → per-currency ordering, 4-way parallelism |
| `MessageDeduplicationId` | `UUID.randomUUID()` |
| Producer | `RateIntelligenceEventProducer` (worker) |
| Consumers | `PeakRateAlertEventHandler`, `TargetRateAlertEventHandler` (🔄 replaced `RateIntelligenceDailyAlertEventHandler` in `a519ab6e`) — both `implements EventHandler`, dispatched by name via `EventConsumer` from `tech.vance.commons:eventbus-producer` |

**Event names** (`RateIntelligenceEventType.getEventBusName()` = `"<event>.<subEvent>".toLowerCase()`):

| Enum | Event bus name | Handler |
|---|---|---|
| `GBP_INR_RATE` | `fx_rate.gbp_inr` | `TargetRateAlertEventHandler` (🔄 2026-12-21) |
| `AED_INR_RATE` | `fx_rate.aed_inr` | same |
| `EUR_INR_RATE` | `fx_rate.eur_inr` | same |
| `USD_INR_RATE` | `fx_rate.usd_inr` | same |
| `GBP_INR_PEAK_RATE` | `peak_rate.gbp_inr` | `PeakRateAlertEventHandler` |
| `AED_INR_PEAK_RATE` | `peak_rate.aed_inr` | same |
| `EUR_INR_PEAK_RATE` | `peak_rate.eur_inr` | same |
| `USD_INR_PEAK_RATE` | `peak_rate.usd_inr` | same |

**Envelope** — the shared `tech.vance.commons.eventbus.dto.Event`, with a serialised `RateIntelligenceEvent` as the byte payload:

```json
{
  "id": "9f2c…",                 // UUID
  "event_name": "fx_rate.gbp_inr",
  "entity_id": "GBP",
  "entity_type": "FX_RATE",
  "payload": "<serialised RateIntelligenceEvent>"
}
```

```json
// the decoded payload
{ "type": "GBP_INR_RATE", "user_id": null, "currency": "GBP", "rate": 108.4231, "timestamp": 1788285600123 }
```

**Production (30 days):** sent **33,867.9/day**, received **33,867.9/day**, backlog max **1**, oldest-message age max **1 s**, DLQ depth max **0**.

**How to read this:** 33,868/day ÷ 4 currencies ÷ 2 event families ≈ 4,234 per currency per family. The rate-event producer fires every 10 s (8,372 job runs/day × 4 currencies = 33,488 rate events) and the peak checker every 10 min (139.6 × 4 = 558 candidate checks, only some of which publish). The queue never backs up — this is a healthy, tightly-coupled producer/consumer pair.

> ⚠️ **Gotcha:** both handlers catch every exception inside `handleEvent` and only log. A message is therefore **never redelivered and never reaches the DLQ**, whatever goes wrong. That explains the DLQ max of 0 — it is not proof that nothing fails. The only signal of a broken handler is the ERROR log line `[PeakRateAlertEventHandler] Failed to process event`. ⚠️ **Not instrumented** — there is no counter for handler failures. *Suggested addition:* a `Counter` in the catch block tagged by `event_name`.

## 9.5 Scheduled jobs — the complete inventory

Every `@Scheduled` in the repo, with its measured production behaviour. All counts are 30-day daily averages from Datadog.

### fx-worker-service

| Job | Schedule | Method | Runs/day (measured) | Mean duration | Max duration | Metric |
|---|---|---|---|---|---|---|
| **Google rate poll** | `*/5 * * * * *` (programmatic, dedicated pool) | `GlobalForexRateServiceImpl.seedForexRates` | **16,875.6** | **61.7 ms** | **7.070 s** | `fx.google.seed_rates` |
| Rate logging | `initialDelay 10s, fixedDelay 5s` | `RateLoggingJob.run` | **16,729.7** | **4.44 ms** | 2.175 s | `fx.worker.rate_logging_job` |
| Rate-intelligence event publish | 🔄 `initialDelay 120s`, then last completion + `rate_alert_trigger_config.target.frequency_seconds` (default 10 s), via `RateAlertSchedulingConfig` | `RateIntelligenceAlertJob.publishRateEvents` | **8,371.9** | **41.2 ms** | 1.762 s | `fx.worker.rate_intelligence_alert_job` |
| Market-rate vendor fetch | `0 */10 * * * *` | `MarketRateWorkerJob.scheduleMarketRatesJob` | **142.77** | **3.103 s** | **21.626 s** | `fx.worker.market_rate_job` |
| Peak-rate check | `initialDelay 5m, fixedDelay 10m` | `RateIntelligenceAlertJob.checkPeakRateEvents` | **139.57** | **13.738 s** | **55.177 s** | `fx.worker.peak_rate_check_job` |
| Seed 10-minute series | `fixedDelay 10m` (method named `…EveryXHours`) | `RecentFxRatesjob.schedulerSeedFxRatesEveryXHours` | **139.57** | — | — | `fx.worker.seed_rates_x_hours` |
| Seed 2-hourly series | `fixedDelay 2h` (method named `…EveryXMinutes`) | `RecentFxRatesjob.schedulerSeedFxRatesEveryXMinutes` | **11.83** | — | — | `fx.worker.seed_rates_x_minutes` |
| Cleanup expired global rates | `0 0 */12 * * *` | `GlobalForexRateWorkerJob.cleanupExpiredGlobalRates` | **2** | **830 ms** | — | `fx.worker.cleanup_expired_rates` |
| Daily average | `0 55 11 * * ?` UTC | `RecentFxRatesjob.schedulerSeedDailyAverageFxRates` | **1** | — | — | `fx.worker.seed_daily_avg_rates` |
| Time-sensitive alerts | `0 30 3 * * *` | `RateIntelligenceAlertJob.triggerTimeSensitiveAlerts` | **1** | — | — | `fx.worker.time_sensitive_alert_job` |
| 🔄 Daily rate alerts (new) | `initialDelay 60s, fixedDelay 60s` | `RateIntelligenceAlertJob.triggerDailyRateAlerts` → `DailyRateAlertService` | not measured | — | — | `fx.worker.daily_rate_alert_job` |
| **Legacy daily alerts ×4** | `initialDelay 110–150s, fixedDelay 15s` — **commented out on `master` since `e99161d2` (2026-08-07)** (🔄 2026-12-21; the first edition said live on `master`) | `AlertCronJobV2.schedule{Aed,Gbp,Eur,Usd}Alerts` | **5,338.2 each** (21,352.8 total) | 31.1 ms | 2.427 s | `fx.worker.alert_cron_v2.{aed,gbp,eur,usd}`, `fx.alert.trigger_daily_v2` |

> 🔥 **Incident risk — `fx.worker.peak_rate_check_job` mean duration is 13.7 s with a max of 55.2 s**, against a `fixedDelay` of 10 minutes. It is not close to overrunning, but it is by far the slowest recurring job. Each run does four `getPeakRateStats` Mongo aggregations over 30 days of `forex_rate` — an unbounded, growing collection with no TTL. **This job gets slower every day.** At the current trajectory it will eventually exceed its 10-minute window. See [§19.5](#195-the-peak-rate-check-scales-with-an-unbounded-collection).

> ⚠️ **Gotcha:** `MarketRateWorkerJob` is `@ConditionalOnProperty("market-rates.cron-enabled", havingValue="true")` — the **bean does not exist** if the flag is off, so the job silently doesn't run and the `[P0] FX Worker — Market Rate Fetch Job Stopped` monitor fires with no-data. Prod sets `cron-enabled: true` explicitly in `application-prod.yaml`.

> ⚠️ **Gotcha:** every worker job is gated behind the master switch `scheduling.enabled: ${WORKER_SCHEDULING:false}` — **default false**. `ConditionalSchedulingConfig` and `GlobalFxRatesCronRegistrar` both carry `@ConditionalOnProperty(name="scheduling.enabled", havingValue="true", matchIfMissing=true)`. A worker deployed without `WORKER_SCHEDULING=true` boots healthy, serves `/health`, and **does absolutely nothing**.

### fx-api-service — the H2 downsampling schedules

Each of the five `FxRate*SearchStrategy` classes runs two `@Scheduled` methods (`seedInMemoryForexRates`, `clearExpiredInMemoryForexRates`) at the same cadence:

| Strategy | Interval between points | Window kept | Schedule (both jobs) | H2 table |
|---|---|---|---|---|
| `ONE_DAY` | 12 min | 1,440 min (1 day) | `fixedDelay = 12 min` | `fx_rate_one_day_mem` |
| `FIVE_DAYS` | 60 min | 7,200 min (5 days) | `fixedDelay = 60 min` | `fx_rate_five_days_mem` |
| `ONE_MONTH` | 360 min (6 h) | 43,800 min (1 month) | `fixedDelay = 360 min` | `fx_rate_one_month_mem` |
| `SIX_MONTHS` | 1,440 min (1 day) | 262,800 min (6 months) | `fixedDelay = 1440 min` | `fx_rate_six_months_mem` |
| `ONE_YEAR` | 4,320 min (3 days) | 525,600 min (1 year) | `fixedDelay = 4320 min` | `fx_rate_one_year_mem` |

⚠️ **Not instrumented** — none of the ten api-server H2 schedules carries a `@Timed`. There is no metric for seed duration, rows written, or rows expired. *Suggested addition:* `@Timed(value = "fx.api.h2_seed", extraTags = {"span", "ONE_DAY"})` on `seedInMemoryForexRates` and a companion on `clearExpiredInMemoryForexRates`.

### fx-market-rate-service

| Job | Schedule | Method | Runs/day (measured) | Mean | Max |
|---|---|---|---|---|---|
| Backfill advance | `*/30 * * * * *` (`market-rate.backfill.cron`) | `BackfillWorker` | **2,858.6** | **13.76 ms** | **89.05 ms** |
| RTO snapshot poll | `market-rate.streamer.snapshot.interval` = `PT1M` | inside `LsegProvider` / the supervisor | ⚠️ Not instrumented as a job counter | — | — |
| HA lease poll | every `lease-ttl-seconds` (30) — **disabled in prod** | `StreamerStarter.pollLease` | 0 | — | — |

**How to read this:** 2,858.6 runs/day against a theoretical 2,880 (86400 ÷ 30) is 99.3% — the backfill cron is firing reliably. Its mean of 13.8 ms means it is *almost always finding nothing to do* (the loop is idempotent on an empty queue, which is exactly the design intent stated in the config comment).

## 9.6 Idempotency and retry summary

| Path | Idempotent? | Mechanism |
|---|---|---|
| `fx-rates` consumer | **Effectively yes** | The pipeline recomputes from scratch each time and upserts by `(base, quote)`. A replayed message just recomputes the same rate. |
| `fx-sync-request` consumer | Yes | Triggers a fresh fetch; duplicates are harmless (and debounced 5 s by `FxService_SyncFxRatesCache`) |
| eventbus handlers | **Partially** | The 24h/6h cooldown (`last_alert_triggered_at`) prevents duplicate notifications, but the stamp is written *after* the MoEngage enqueue — a crash between the two re-sends on replay. In practice replay never happens because the handlers swallow all exceptions. |
| Tick writes | **Yes, strongly** | `IdempotentTickWriter` checks the per-source dedup key before insert. Measured: **8,274 of 22,864 daily ticks (36%) are deduped.** |
| Outbox mirror | Yes | `_id` is the natural key `source\|ric\|dateTime\|sourceReference` — an upsert |
| Backfill chunks | Yes | `windowHasExistingTicks` skips a chunk whose `(source, ric, [min,max] dateTime)` window already has ticks |
| Alert config `PATCH` | Yes | Three targeted upserts on the unique `(user_id, alert_type)` index |
| `POST /alert` | **No** | Guarded instead by a uniqueness check that throws `ALERT_ALREADY_EXIST_FOR_THIS_USER` |

---

# 10. Core flows (deep dives)

## 10.1 Flow — the 5-second rate pipeline (the heartbeat)

**This is the flow. If you understand only one thing in this document, make it this one.**

### What's happening (plain English)

Every five seconds, all day, the worker does the same six things:

1. **Ask Google.** It sends one HTTP POST to Google Finance asking for every currency pair we care about in a single batch. Google answers with, say, "GBP→INR is 108.51, AED→INR is 23.87".
2. **Throw away anything stale.** Google occasionally answers from a cache, returning a *timestamp older than the one we already have*. Those readings are dropped — otherwise a stale rate would overwrite a fresh one.
3. **Smooth the spikes.** For each pair, the worker keeps the last five minutes of readings in memory. If the new reading is more than 0.5% above that five-minute average, it is treated as a spike and replaced by the average. A reading 0.4% above the average passes through untouched. *A user in the UK sending £500 to India never sees a rate jump because a thin quote blipped for two seconds.*
4. **Decide which source wins.** Three candidates: the smoothed Google rate, the latest paid-vendor rate, and an operator-pinned rate. The rules are in order of priority: a pinned rate always wins; otherwise the vendor rate wins if Google has drifted too far from it, or if Google has gone quiet for too long; otherwise Google wins. There's a stickiness rule so it can't flip back and forth every few seconds.
5. **Save it.** One row per pair in MySQL, updated in place.
6. **Tell everyone.** Five listeners fire: write to Redis (twice — a legacy INR-only key and a new pair-aware one), update the in-process cache, append a permanent history row in Mongo, and take an analytics snapshot.

Steps 1–2 happen in the worker's dedicated 5-second cron thread. Steps 3–6 happen *after a round trip through an SQS queue*, so a slow database can't block the next poll.

### How it works in code

```mermaid
sequenceDiagram
    autonumber
    participant Cron as fx-rate-critical-1<br/>(dedicated pool, size 1)
    participant GFS as GlobalForexRateServiceImpl
    participant Goog as Google Finance
    participant Pub as FxRatesPublisherService
    participant SQS as fx-rates-consumer-prod-01.fifo
    participant Cons as FxRatesEventConsumer
    participant Mongo as MongoDB
    participant VFS as VanceFxRateServiceImpl
    participant Calc as VanceFxRatesCalculator
    participant MySQL
    participant Obs as 5 observers
    participant Redis

    Cron->>GFS: seedForexRates()  [every 5s]
    GFS->>GFS: MDC.put(correlationId, UUID)
    GFS->>Goog: POST /_/GoogleFinanceUi/data/batchexecute?rpcids=Ba1tad
    Goog-->>GFS: Map<CurrencyPair, ForexRateDto>
    GFS->>Pub: pushFxRates(map)
    Pub->>SQS: FxRatesEvent{GOOGLE_RATES_PUBLISHED, payload, payloadByPair}<br/>groupId=FxRatesProcessor, dedupId=now
    Note over GFS: on publish failure → processFxRates() inline<br/>on double failure → Slack PANIC

    SQS->>Cons: receive(List<Message>)
    Cons->>GFS: processFxRates(payloadByPair)
    GFS->>Mongo: getLatestMarketRatesByPair(GOOGLE) → staleness reference
    GFS->>GFS: filterOutdatedRates()
    GFS->>Mongo: saveAll(global_forex_rate)      [TTL 1800s]
    GFS->>Mongo: storeMarketRates(GOOGLE, …)     [market_rates upsert]
    GFS->>VFS: updateVanceFxRates(map)

    VFS->>MySQL: findAll() → current vance_fx_rate rows
    VFS->>VFS: getNormalizedVanceForexRates()  [5-min rolling window]
    VFS->>Mongo: getLatestMarketRatesByPair()  [XE / OXR snapshots]
    VFS->>VFS: getCustomFxRates(flag)
    VFS->>Redis: getMarketRatesSwitchCache()
    loop for each active pair
      VFS->>Calc: calculateVanceFxRateForPair(pair, agg, config, switchCache)
      Calc-->>VFS: VanceFxRatesRes{vanceFxRate, effectiveProvider, remarks}
    end
    VFS->>MySQL: saveAll(vance_fx_rate)
    VFS->>Redis: updateMarkRatesSwitchCache()  [only on switch]
    VFS->>VFS: handleEffectiveProviderSwitch() → Slack + counter
    VFS->>Obs: vanceRatesUpdated(map)
    Obs->>Redis: SETEX GLOBAL_:vance_fx_rates_v3 60s
    Obs->>Redis: SETEX GLOBAL_:vance_fx_rates 60s   [legacy, INR-only]
    Obs->>Mongo: insert forex_rate rows
    Obs->>Mongo: insert vance_rate_snapshots (sampled)
    Obs->>Obs: ForexCache.patchRates() [in-process]
    VFS->>VFS: lastVancePublishAtMillis.set(now)  [freshness gauge]
```

**Step-by-step, with files:**

| # | Where | What happens |
|---|---|---|
| 1 | `worker/config/scheduling/GlobalFxRatesCronRegistrar.java:23-24` | `fxRateScheduler.schedule(globalForexRateService::seedForexRates, new CronTrigger("*/5 * * * * *"))` |
| 2 | `shared-library/.../GlobalForexRateServiceImpl.java:87-101` | `seedForexRates()` — sets correlationId, calls `googleFxClient.getExchangeRatesByPair()`, publishes, clears MDC in `finally` |
| 3 | `shared-library/.../client/google_fx/impl/GoogleFxClientImpl.java:18-32` | One POST to `batchexecute?rpcids=Ba1tad`, form-urlencoded, parsed by `GoogleFxClientMapper.parseExchangeRatesByPair` |
| 4 | `GlobalForexRateServiceImpl.java:103-122` | `publishFxRatesEventOrFallBack` — try SQS, else inline, else Slack PANIC |
| 5 | `shared-library/.../publisher/FxRatesPublisherService.java:17-50` | Builds the dual-shape `FxRatesEvent`, sends with `groupId="FxRatesProcessor"` |
| 6 | `worker/consumer/FxRatesEventConsumer.java:73-87` | `receive()` — per-message try/catch, rethrow on failure |
| 7 | `GlobalForexRateServiceImpl.java:126-149` | `processFxRates` — filter stale, `saveAll(global_forex_rate)`, mirror to `market_rates` as GOOGLE, then `updateVanceFxRates` |
| 8 | `GlobalForexRateServiceImpl.java:181-213` | `areGoogleRatesOutdated` — drop if `storedGoogleTime > incomingTime*1000` |
| 9 | `VanceFxRateServiceImpl.java:188-244` | `updateVanceFxRates` — the orchestration |
| 10 | `VanceFxRateServiceImpl.java:482-541` | `getNormalizedVanceForexRates` — the smoothing |
| 11 | `VanceFxRatesCalculator.java:87-166` | `calculateVanceFxRateForPair` — provider selection + rate assembly |
| 12 | `VanceFxRateServiceImpl.java:284-340` | `saveAndGetAllVanceRates` — upsert + detect switches |
| 13 | `VanceFxRateServiceImpl.java:256-270` | `notifyObserversForVanceRatesUpdate` |

**The smoothing, in code:**

```java
// shared-library/src/main/java/tech/vance/shared/service/impl/VanceFxRateServiceImpl.java:498-538 (trimmed)
int runningAverageTimeSpan   = config.getAverageRatesTimeSpanInMinutes();   // default 5
float maxAllowedFluctuation  = config.getMaxAllowedDeviationFromAverage();  // default 0.005

normalizedFxRatesMap.clearExpiredRatesFromVanceAvgMap(pair, runningAverageTimeSpan);
float currVanceAvgRate = normalizedFxRatesMap.getAverageRate(pair);   // excludes the new point

if (isFxRateAboveThreshold(globalFxRate.getRate(), currVanceAvgRate, maxAllowedFluctuation)) {
  float newVanceAvgRate = normalizedFxRatesMap.calculateNewFxRatesAverage(pair, globalFxRate.getRate());
  normalizedRatesMap.put(pair, ForexRateDto.builder().rate(newVanceAvgRate).time(globalFxRate.getTime()).build());
} else {
  normalizedRatesMap.put(pair, ForexRateDto.builder().rate(globalFxRate.getRate()).time(globalFxRate.getTime()).build());
}
normalizedFxRatesMap.addAvgRate(pair, /* the RAW rate, always */ …);
```

```java
// line 576-582
private boolean isFxRateAboveThreshold(float fxRate, float currentAverage, float threshold) {
  if (currentAverage == 0) { log.warn("Current rates average is 0, skipping threshold calculation"); return false; }
  return fxRate > (1 + threshold) * currentAverage;
}
```

**The provider decision, in code** — `VanceFxRatesCalculator.getEffectiveFxRateProvider` (lines 193-235) in strict order:

```mermaid
flowchart TD
    A["calculateVanceFxRateForPair(pair, …)"] --> B{"market, normalizedGoogle,<br/>custom ALL null?"}
    B -->|yes| Z1["return null — 'missing all rates for pair'"]
    B -->|no| C{"customRate != null?"}
    C -->|yes| P1["CUSTOM_RATES<br/>'custom rates enabled'"]
    C -->|no| D{"marketRate == null?"}
    D -->|yes| G1["market not eligible:<br/>'market rates missing'"]
    D -->|no| E{"switched to market within<br/>sustain_rates_after_switching_for_minutes?"}
    E -->|yes| P2["MARKET_RATES<br/>'sustaining market rates until threshold is reached'"]
    E -->|no| F{"per-pair market config exists?"}
    F -->|no| G2["'market rates config missing'"]
    F -->|yes| G{"force_enabled == true?"}
    G -->|yes| P3["MARKET_RATES<br/>'market rates force enabled'"]
    G -->|no| H{"market rate older than<br/>staleness_threshold minutes?"}
    H -->|yes| G3["'market rates stale'"]
    H -->|no| I{"googleRate == null?"}
    I -->|yes| J{"current effective provider<br/>== MARKET_RATES?"}
    J -->|yes| P4["MARKET_RATES<br/>'…now waiting on latest google rates'"]
    J -->|no| K{"vance rate older than<br/>vance_rates_staleness_threshold?"}
    K -->|yes| P5["MARKET_RATES<br/>'vance rates staleness threshold reached'"]
    K -->|no| G4["'google rates outdated, but vance<br/>rates staleness threshold not reached'"]
    I -->|no| L{"deviation magnitude beyond<br/>the asymmetric bounds?"}
    L -->|yes| P6["MARKET_RATES<br/>'significant deviation…'"]
    L -->|no| G5["'no criteria met to show market rates'"]
    G1 --> M{"googleRate != null?"}
    G2 --> M
    G3 --> M
    G4 --> M
    G5 --> M
    M -->|yes| P7["GOOGLE_RATES<br/>'default'"]
    M -->|no| Z2["return null — 'no provider eligible'"]
```

Deviation is asymmetric (lines 450-487):

```java
float rateDeviation = (googleRateValue - marketRateValue) / marketRateValue;
if (rateDeviation < 0) return Math.abs(rateDeviation) > allowedDeviationMinBound; // Google BELOW market
return rateDeviation > allowedDeviationMaxBound;                                   // Google ABOVE market
```

### Data written at each step

| Step | Store | Object | Operation |
|---|---|---|---|
| 7 | Mongo | `global_forex_rate` | `saveAll` — one doc per fresh pair, TTL 1800s |
| 7 | Mongo | `market_rates` | upsert one doc per pair with `provider = GOOGLE` |
| 12 | MySQL | `vance_fx_rate` | `saveAll` — update in place, `optlock++` |
| 12 | Redis | `FxService_MarketRatesLastSwitchInfoV2` | only when a pair switched **to** MARKET_RATES |
| 13 | Redis | `GLOBAL_:vance_fx_rates_v3` | `SETEX` 60s |
| 13 | Redis | `GLOBAL_:vance_fx_rates` | `SETEX` 60s (INR-only) |
| 13 | Mongo | `forex_rate` | `saveAll` — permanent, no TTL |
| 13 | Mongo | `vance_rate_snapshots` | sampled at `rate-analytics.sampling-interval-seconds` (30s), TTL 30d |
| 13 | JVM heap | `ForexCache` | `patchRates` |

### Transaction boundaries

**There are none.** No `@Transactional` anywhere in this flow. Specifically:

- The Mongo `global_forex_rate` write and the MySQL `vance_fx_rate` write are independent.
- The five observers each write independently, each wrapped in its own try/catch.
- The market-rate snapshot/history writes in `bulkSave` are three separate `saveAll` calls.

**An interrupted run leaves:** whatever prefix of the sequence completed. Because the whole cycle repeats in 5 seconds and every write is an upsert or an append, the system self-heals. The one exception is `forex_rate` — an interrupted run leaves a **gap** in the permanent history that is never filled.

### Alternate paths

| Situation | Behaviour |
|---|---|
| Google HTTP error | `GoogleFxClientImpl` throws `FxServiceException(SERVER_ERROR)`; `seedForexRates` catches at line 95 and logs `"Exception occurred in seedForexRates"`. **No rate update this cycle.** |
| Google returns a stale timestamp | `areGoogleRatesOutdated` returns true; the pair is filtered out. Log: `"Google rates for pair: {} are outdated. existing rate time: {}, current rate time: {}"` |
| SQS publish fails | `processFxRates` runs **inline** in the cron thread. Log: `"Error while publishing fx rates event. fallback to direct consumption."` |
| SQS publish **and** inline both fail | Slack `#fx-rate-alerts`: `"PANIC: fx rates failed to publish, and direct execution also failed."` |
| Consumer throws | `RuntimeException` → SQS redelivers → eventually DLQ. Log includes the full message body. |
| A pair has no rate from any source | `calculateVanceFxRateForPair` returns null; log `"missing all rates for pair {}"`; that pair keeps its previous stored rate. |
| No pair produced a rate | `updateVanceFxRates` logs `"No vance rates to save"` and returns the **current** rates unchanged. The freshness gauge is **not** stamped. |
| An active pair has a blank `google_id` | `IllegalStateException("Active pair … has missing/blank google_id in fx_pair_registry")` thrown mid-normalisation — kills the whole cycle for all pairs. |
| An observer throws | Caught per-observer; the others still run. Log: `"Error in observer {}. e: {}"` |
| Redis circuit open | `RedisV3PersistenceObserver` logs `"Circuit open for redis v3 persistence"` and emits `produceRateUpdateEvent(false)` |
| Effective provider changed | Slack `#fx-rate-alerts` with a per-pair block (previous → new + reason), and `fx.vance.rate_source_switch` incremented with `from_provider`/`to_provider`/`pair` tags |

### What you'd see in logs, traces and metrics

**Logs** (worker, one cycle):
```
Seeding global forex rate
Google rates fetched successfully
Published FxRatesEvent with 3 pair rates
Google rates update event published
CRON for global forex rates executed.
Message received with id 8f2c…
Received FxRatesEvent from queue: type=GOOGLE_RATES_PUBLISHED
handleGoogleFxRatesPublished called with 3 pair rates
Updating vance fx rates at time Mon Sep 01 17:58:03 UTC 2026
vance fx rates config: {"custom_rates":…,"market_rates":…,"google_rates":…}
Avg rate map size for pair CurrencyPair[base=GBP, quote=INR]: 60
pair: CurrencyPair[base=GBP, quote=INR], market rates eligibility: {"eligible":false,"reason":"no criteria met to show market rates"}
effective provider for pair: CurrencyPair[base=GBP, quote=INR]: google_rates, reason: default
TEMP log: calculated vance fx rates: {…}
notifying all observers for vance rates update
Persisting FX rates v3 to Redis under key: GLOBAL_:vance_fx_rates_v3
Seeding forex rate at time: 1788285600123
Fx Rates consumer queue message 8f2c… received
```

Grep handles: `"Seeding global forex rate"`, `"effective provider for pair"`, `"No vance rates to save"`, `"PANIC: fx rates failed to publish"`, `"fx rates above threshold for pair"`.

**Traces:** the worker's spans appear under `service:fx-worker-service` as `trace.scheduled.call.*` (**29,129.9 hits/day**, **0 errors/day**).

**Metrics:** `fx.google.seed_rates`, `fx.google.process_rates`, `fx.vance.update_rates`, `fx.consumer.rates_event`, `fx.client.google.byPair`, `fx.vance.rate_freshness_seconds`, `fx.vance.rate_source_switch`.

### A concrete end-to-end example

A user in Manchester opens the app at 17:58:03 UTC and sees "1 GBP = 108.42 INR". Here is the cycle that produced that number.

1. **17:58:00.000** — cron fires. `MDC.correlationId = 9c1f4a2b…`
2. **17:58:00.052** — Google returns `GBP-INR → {rate: 108.51, time: 1788285480}` (`providerTimeStamp` in **seconds**). Duration matches the measured mean client latency of **52.4 ms**.
3. **17:58:00.061** — `FxRatesEvent` published. `MessageDeduplicationId = "1788285480061"`.
4. **17:58:00.2** — consumer picks it up.
5. Staleness check: stored `market_rates{provider:GOOGLE, GBP→INR}.time = 1788285420000`; incoming `1788285480 × 1000 = 1788285480000`. Newer → **keep**.
6. `global_forex_rate` insert: `{baseCurrency:"GBP", quoteCurrency:"INR", rate:108.51, time:ISODate("2026-09-01T17:58:00Z"), providerTimeStamp:1788285480, provider:"GOOGLE"}`.
7. Normalisation: the in-memory deque holds 60 readings from the last 5 minutes averaging **108.4231**. Threshold = `1.005 × 108.4231 = 108.9652`. Incoming **108.51 < 108.9652** → **not a spike**, pass through unchanged. The raw 108.51 is appended to the window.
8. Market rate: `market_rates{provider:XE_COM, GBP→INR}` = `108.39`, written at 17:50. Age 8 min < `staleness_threshold` 30 min → fresh.
9. Custom rate: none.
10. Decision: no custom → market present → not sustaining → config exists → not force-enabled → not stale → Google present → deviation `= (108.51 − 108.39) / 108.39 = +0.00111` (0.111%), which is **below** `allowed_deviation_upper_bound` → market **not** eligible → **GOOGLE_RATES, "default"**.
11. `vance_fx_rate` row 3 updated: `vance_rate = 108.51`, `normalized_google_rates = 108.51`, `raw_google_rates = 108.51`, `market_rates = 108.39`, `effective_provider = "google_rates"`, `remarks = "default"`, `time = 1788285480200`, `optlock 4183220 → 4183221`.
12. Observers: Redis V3 `SETEX GLOBAL_:vance_fx_rates_v3 60 {…}`; Redis V2 the same INR-only; `forex_rate` insert with `provider = "GOOGLE"`; `vance_rate_snapshots` insert (this cycle landed on the 30-second sample boundary); `ForexCache` patched.
13. `lastVancePublishAtMillis = 1788285480210`. The freshness gauge now reads ~0.

**Now the spike case.** At 18:04:15 Google returns **110.02** on the same window (average still ~108.44). Threshold `1.005 × 108.44 = 108.98`. `110.02 > 108.98` → **spike**. `calculateNewFxRatesAverage` recomputes the mean *including* 110.02, giving **108.4460**. The customer sees 108.45, not 110.02. `vance_fx_rate` records both: `raw_google_rates = 110.02`, `normalized_google_rates = 108.4460`, `vance_rate = 108.4460`. Log: `fx rates above threshold for pair CurrencyPair[base=GBP, quote=INR], setting value to avg: 108.446`.

### Why it's built this way

> 💡 **Why smoothing is asymmetric (upward only).** `isFxRateAboveThreshold` returns `fxRate > (1 + threshold) * currentAverage`. A downward spike of any size passes through untouched. That is a **business** choice, not an oversight: showing a customer a rate that is too *high* and then failing to honour it is the expensive mistake; showing one too *low* only costs a conversion. **Do not "fix" this into a symmetric check without a product decision.**

> 💡 **Why the raw rate always goes into the window, even when it was classified as a spike.** Line 533: `normalizedFxRatesMap.addAvgRate(pair, /* raw */ globalFxRate.getRate())`. If the smoothed value were fed back instead, the window would drift toward its own output and a genuine sustained move would take much longer to be reflected. Feeding the raw value in means a real 2% move is fully absorbed into the average within the 5-minute window and then serves normally.

> 💡 **Why "sustaining".** Without it, a pair sitting exactly on the deviation boundary would flip between Google and market every 5 seconds — 17,280 provider changes a day, 17,280 Slack messages, and a visibly jittering rate. `sustain_rates_after_switching_for_minutes` pins the choice after each switch to market. Measured: **66.13 switches/day** total, split almost exactly evenly (30-day totals: **911 to `google_rates`, 910 to `market_rates`**) — i.e. ~30 round trips a day. That even split is the signature of pairs oscillating around a boundary; it is worth reviewing whether the bounds are too tight.

> 🔥 **Incident risk:** the 5-minute rolling window is a `private static final VanceAvgFxRateMap` — **static, JVM-local, unsynchronised**. It is seeded from Mongo at `@PostConstruct` and mutated by the cron thread. Two consequences: (a) the worker **must** run as a single instance; (b) for the first few minutes after a worker restart the window is only as good as the seed, and if `global_forex_rate` (TTL 1800s) is empty the average starts at 0 and `isFxRateAboveThreshold` short-circuits to `false` — **smoothing is silently off until the window refills.**

## 10.2 Flow — history downsampling and daily averages

### What's happening (plain English)

The permanent history (`forex_rate`) gets a row every five seconds. Nobody wants to draw a chart from that. So three background jobs periodically take a *snapshot* of the current rate and file it into progressively coarser series: one every ten minutes, one every two hours, and one daily average. The API then builds its five chart resolutions on top of these.

### How it works in code

| Job | Schedule | Reads | Writes |
|---|---|---|---|
| `schedulerSeedFxRatesEveryXHours` | `fixedDelay = 10 min` | `vance_fx_rate` (all rows) | `fx_rate_every_x_minutes` |
| `schedulerSeedFxRatesEveryXMinutes` | `fixedDelay = 2 h` | `vance_fx_rate` (all rows) | `recent_forex_rate` |
| `schedulerSeedDailyAverageFxRates` | `0 55 11 * * ?` UTC | `recent_forex_rate` last 24 h, paged 500 at a time | `fx_rate_daily_avg` |

```mermaid
sequenceDiagram
    autonumber
    participant S1 as @Scheduled fixedDelay 10min
    participant S2 as @Scheduled fixedDelay 2h
    participant S3 as @Scheduled cron 0 55 11 * * ? UTC
    participant Svc as RecentFxRatesServiceImpl
    participant SQL as MySQL vance_fx_rate
    participant M1 as Mongo fx_rate_every_x_minutes
    participant M2 as Mongo recent_forex_rate
    participant M3 as Mongo fx_rate_daily_avg

    S1->>Svc: seedFxRatesEveryXHours()
    Svc->>SQL: getVanceFxRatesMap()
    Svc->>M1: saveAll(FxRateEveryXMinutes per pair)

    S2->>Svc: seedFxRatesEveryXMinutes()
    Svc->>SQL: getVanceFxRatesMap()
    Svc->>M2: saveAll(FxRateEveryXHours per pair)

    S3->>Svc: seedDailyAverageFxRates()
    loop paged 500 at a time over the last 24h
      Svc->>M2: findByTimeGreaterThanEqualOrderByTimeDesc(now-24h, page)
      Svc->>Svc: running mean per CurrencyPair
    end
    Svc->>M3: saveAll(FxRateDailyAvg per pair)
    Note over Svc: every method body is wrapped in try/catch —<br/>a failure costs one data point, never the job
```

Note the crossed names: the method called `…EveryXHours` is the one on the 10-minute schedule. See the incident-risk callout in [§7.4.1](#741-rate-history-family).

`RecentFxRatesServiceImpl.seedDailyAverageFxRates` computes a **running** mean per pair rather than summing (lines 107-109):

```java
float newAverage = (currentAvg * totalEntries + currentFxRate) / (totalEntries + 1);
```

Each job wraps its whole body in try/catch and logs `"Exception occurred in seedRecentForexRates X minutes"` etc.; a failure means one missing data point, nothing more.

Separately, in **api-server**, each of the five `FxRate*SearchStrategy` classes runs `seedInMemoryForexRates()` and `clearExpiredInMemoryForexRates()` on its own `fixedDelay` (see the table in [§9.5](#95-scheduled-jobs--the-complete-inventory)). `seedInMemoryForexRates` reads `vanceFxRateService.getVanceFxRatesMap()` and inserts one H2 row per active pair; `clearExpiredInMemoryForexRates` deletes rows older than the strategy's window.

### Failure paths

| Situation | Behaviour |
|---|---|
| MySQL unavailable when a seed job runs | Caught, logged, one data point missing from that series |
| H2 unique-constraint violation (`base_currency, quote_currency, time`) | `saveAll` throws; caught by the strategy's try/catch; log `"Exception occurred in seedInMemoryForexRates"` |
| Pod restarts mid-seed | The `@PostConstruct` rebuild reruns the whole page loop from Mongo |

⚠️ **Not instrumented** — no metric for rows seeded or rows expired, on either the worker jobs or the H2 strategies. The only signal is the job-run counters in [§9.5](#95-scheduled-jobs--the-complete-inventory).

### Why it's built this way

> 💡 **Why sample the *current* rate rather than aggregate the history:** taking `vance_fx_rate` as-is is O(pairs) and cannot fail on a big collection. Aggregating `forex_rate` down would be correct-er (it would catch intra-interval movement) but would scan a growing collection every ten minutes. The trade-off is accepted: the chart shows *the rate we were serving at that moment*, which is arguably the more honest number anyway.

## 10.3 Flow — the market-rate vendor fetch (every 10 minutes)

### What's happening (plain English)

Google is free and fast but it's a consumer product, not a market-data feed. Every ten minutes the worker buys a second opinion: it asks XE.com and OpenExchangeRates for the same five currency pairs, stores both answers, and keeps a running history. Those numbers are what the rate pipeline cross-checks Google against.

### How it works in code

```mermaid
sequenceDiagram
    autonumber
    participant Cron as @Scheduled 0 */10 * * * *
    participant Job as MarketRateWorkerJob
    participant Svc as MarketRateServiceImpl
    participant XE as XE.com
    participant OXR as OpenExchangeRates
    participant Mongo

    Cron->>Job: scheduleMarketRatesJob()
    Job->>Svc: fetchAndStoreMarketRatesScheduled()
    Svc->>Svc: MDC.put(correlationId)
    loop MarketFxRateProvider.getActiveMarketRateProvider() = [XE_COM, OPEN_EXCHANGE_RATE]
      Svc->>XE: adapter.fetchRates(criticalPairs)
      XE-->>Svc: List<MarketRateData>
      Note over Svc: per-provider try/catch — one failing vendor does not stop the other
    end
    alt all providers failed
      Svc->>Svc: throw MarketRateProviderException("All providers failed")
    end
    Svc->>Mongo: findByProviderInAndFromCurrencyIn(...)  [1 bulk read]
    Svc->>Mongo: saveAll(market_rates)                   [snapshot upsert]
    Svc->>Mongo: saveAll(market_rates_history)           [critical pairs]
    Svc->>Mongo: saveAll(market_rates_converter_history) [non-critical]
```

Critical pairs (`market-rates.critical-pairs`, flattened by `MarketRateConfig.getCriticalPairsFlat()`): **USD→INR, AED→INR, GBP→INR, CAD→INR, EUR→INR**.

### Production numbers (30 days)

| Signal | Value | Query |
|---|---|---|
| Job runs/day | **142.77** | `sum:fx_worker.fx_worker_market_rate_job_seconds.count{env:prod}.as_count().rollup(sum,86400)` |
| Job mean duration | **3.103 s** | `sum:…_seconds.sum{…}.as_count() / sum:…_seconds.count{…}.as_count()` |
| Job max duration | **21.626 s** | `max:fx_worker.fx_worker_market_rate_job_seconds_max{env:prod}` |
| XE.com successful calls/day | **714** | `sum:fx_worker.fx_client_xe_com.count{env:prod,outcome:success}.as_count().rollup(sum,86400)` |
| XE.com **errors**/day | **0** (no series) | `…{outcome:error}…` |
| XE.com mean latency | **170.2 ms** | `sum:fx_worker.fx_client_xe_com_duration_seconds.sum{…}.as_count()/…count…` |
| XE.com max latency | **2.789 s** | `max:fx_worker.fx_client_xe_com_duration_seconds_max{env:prod}` |
| OXR successful calls/day | **714** | `sum:fx_worker.fx_client_open_exchange.count{env:prod,outcome:success}…` |
| OXR **errors**/day | **0** (no series) | `…{outcome:error}…` |
| OXR mean latency | **441.0 ms** | ratio as above |
| OXR max latency | **10.253 s** | `max:fx_worker.fx_client_open_exchange_duration_seconds_max{env:prod}` |

**How to read this:** 142.77 runs/day against a theoretical 144 = 99.1%. 714 calls/day per vendor = 142.8 × 5 pairs exactly — confirming the adapters loop **per base currency**, one call per pair per run (decision D12). Zero errors in 30 days from either vendor. OXR is 2.6× slower than XE and accounts for most of the job's 3.1 s mean.

### Alternate paths

| Situation | Behaviour |
|---|---|
| One vendor fails | `fetchAllProviders` catches per provider, logs `"Failed to fetch from {}: {}"`, and continues with the other. Partial success is normal and expected. |
| **Both** vendors fail | `ratesByProvider` is empty → `throw new MarketRateProviderException("All providers failed to fetch market rates")`. `fetchAndStoreMarketRatesScheduled` catches it, logs `"Failed to fetch market rates in scheduled task"`, and exits. Snapshots go stale; the calculator will reject them once `staleness_threshold` (30 min) passes. |
| Snapshot write succeeds, history write fails | Deliberate ordering — the code comment says *"we'd rather have stale history than stale live rates."* The three `saveAll` calls are **not** transactional. |
| A pair is missing from the vendor response | It simply isn't written that cycle; the previous snapshot keeps serving until it goes stale |
| `market-rates.cron-enabled=false` | The `MarketRateWorkerJob` **bean is not created** — the job silently doesn't exist and its P0 monitor no-datas |
| Called via `POST /admin/market-rates/fetch` | `fetchAndStoreMarketRatesForController` rethrows `MarketRateProviderException` → HTTP **502 `MARKET_RATE_PROVIDER_ERROR`**, or wraps anything else as the same |

> ⚠️ **Gotcha:** the two provider-failure monitors (`[P1] FX Worker — XE.com Provider Failures` and `— OpenExchangeRates Provider Failures`) both use `sum(last_30m) … {outcome:error} >= 2`. With **no `outcome:error` series existing at all**, these monitors evaluate against no data. Confirm their no-data behaviour is configured the way you expect — as written they will only fire once errors start being emitted.

> 💡 **Why one bulk read then three bulk writes** (`bulkReadExistingSnapshots` / `bulkSave`): the naive version did a `findByFromCurrencyAndToCurrency` per pair per provider — 10 round trips. The current version does 1 indexed read (`findByProviderInAndFromCurrencyIn`) and 3 `saveAll`s. At 5 pairs the saving is small; the pattern matters if the critical-pair set grows.

## 10.4 Flow — the rate chart (`GET /rates/{baseCurrency}`)

### What's happening (plain English)

The customer opens the FX screen. The app asks for "my rate history for the last month". The API works out which currency the customer sends from (based on the country on their user record), pulls the pre-thinned month-resolution series out of the pod's own memory, looks up whether they have an active rate alert so the UI can draw the marker line, and returns both.

Nothing in this path touches Google, a vendor, or the rate pipeline. It is a pure read of what the pipeline already wrote.

### How it works in code

```mermaid
sequenceDiagram
    autonumber
    participant App
    participant Ctl as ForexRatesController
    participant UR as UserResource
    participant USvc as user-service
    participant FSvc as ForexServiceImpl
    participant Search as ForexSearchServiceImpl
    participant Fac as FxRateSearchStrategyFactory
    participant Strat as FxRateOneMonthSearchStrategy
    participant H2 as H2 fx_rate_one_month_mem
    participant ASvc as AlertServiceImpl
    participant Mongo as Mongo rate_alerts

    App->>Ctl: GET /rates/GBP?time_span=ONE_MONTH
    Ctl->>UR: getUserFromRequestContext(MDC.user_id)
    UR->>USvc: GET /user-vault/admin/api/v1/user/by-external-id?user_id=…
    USvc-->>UR: {country: "GB"}
    Ctl->>Ctl: baseCurrency = Currency.convertFromCountry(GB) = GBP  [overwrites the path param]
    Ctl->>FSvc: searchForexRates({userId, currency:GBP, timeSpan:ONE_MONTH})
    FSvc->>FSvc: pair = (GBP, INR)   [DEFAULT_QUOTE_CURRENCY]
    FSvc->>Search: getForexRates(pair, ONE_MONTH)
    Search->>Fac: getStrategy(ONE_MONTH)
    Fac-->>Search: FxRateOneMonthSearchStrategy
    Search->>Strat: getForexRates(pair)
    Strat->>H2: findByBaseCurrencyAndQuoteCurrencyOrderByTimeDesc(GBP, INR)
    H2-->>Strat: List<ForexRateMemOneMonth>
    Strat-->>FSvc: List<ForexRateDto>
    FSvc->>ASvc: getAlertByUserAndType(userId, RATE_ALERT)
    ASvc->>Mongo: findFirstByUserIdAndAlertTypeAndArchivedFalse
    Mongo-->>ASvc: RateAlert or empty
    FSvc->>FSvc: activeAlert = round(alert.rate, 2)
    FSvc-->>Ctl: ForexRatesSearchRes
    Ctl-->>App: 200
```

| # | File:line | Detail |
|---|---|---|
| 1 | `ForexRatesController.java:30-43` | Path param overwritten at line 37 |
| 2 | `ForexServiceImpl.java:17-20` | `DEFAULT_QUOTE_CURRENCY = Currency.INR` (line 13) — "sole legitimate INR-pin location for v1 search paths" |
| 3 | `ForexSearchServiceImpl.java:29-32` | `@Timed("fx.forex.get_rates")` — strategy lookup + delegate |
| 4 | `AbstractFxRatesSearchStrategy.java:305-310` | `fxRatesMemeRepo.findByBaseCurrencyAndQuoteCurrencyOrderByTimeDesc(pair.base(), pair.quote())` |
| 5 | `ForexServiceImpl.java:52-55` | Alert lookup and 2-dp rounding |
| 6 | `ForexServiceMapper.getForexSearchRes` | Assembles the response |

**Data read:** H2 `fx_rate_<span>_mem` (all rows for the pair — the table is bounded by the strategy's window), Mongo `rate_alerts` (one document), plus the user-service HTTP call.
**Data written:** none.
**Transaction boundary:** none — a read-only path.

### Alternate paths

| Situation | Behaviour |
|---|---|
| No rows in H2 for the pair | `data: []`, and a WARN: `"Empty forex rates search result userId=… baseCurrency=… quoteCurrency=… timeSpan=…"`. Happens on a freshly started pod before the seed completes. |
| No active `RATE_ALERT` | `active_alert: null`; the other alert fields come from the mapper defaults |
| user-service 404 | `UserServiceClient.findByExternalId` returns `Optional.empty()`; ❓ **Unverified** how `UserResource` handles empty — likely `USER_NOT_FOUND` 400 |
| user-service down | The whole request fails. This is the single point of failure for the v1 chart. |
| Unknown `time_span` value | Spring enum binding → 400 |

### Production numbers

| Signal | Value |
|---|---|
| Requests/day | **24,752** |
| Mean latency | **14.25 ms** |
| APM p50 / p95 / p99 | **13.67 / 18.45 / 30.42 ms** |
| Max observed | **1.781 s** |
| `fx.forex.search_rates` calls/day | **24,763.8** |
| `fx.forex.get_rates` calls/day | **25,192.8** |

*Queries:* volume `sum:fx_api.http_server_requests_seconds.count{env:prod,!uri:/actuator/prometheus} by {uri}.as_count().rollup(sum, 86400)`; percentiles from `aggregate_spans` on `service:fx-api-service env:prod` grouped by `resource_name`, 7-day window.

**How to read this:** `fx.forex.get_rates` (25,193) slightly exceeds `fx.forex.search_rates` (24,764) because `getForexRates` is also called by the admin search path. The APM p50 of 13.67 ms against a mean of 14.25 ms means the distribution is tight — this endpoint is boringly consistent, which is what you want from an H2-backed read.

### Why it's built this way

> 💡 **Why the strategy pattern:** each time-span needs a *different sampling interval and retention window*, but identical seed/expire/read logic. `AbstractFxRatesSearchStrategy` is generic over `<T extends AbstractRecentForexRate, U extends AbstractForexRateMem>`; a subclass supplies two integers and two constructors. Adding a `THREE_MONTHS` span is ~40 lines plus an entity, a repo and an H2 table.

> ⚠️ **Gotcha:** `getForexRates` returns **every row** for the pair with no `limit`. The bound is the table size, which is `window ÷ interval` — 120 rows for ONE_DAY, 120 for FIVE_DAYS, ~122 for ONE_MONTH, ~183 for SIX_MONTHS, ~122 for ONE_YEAR. Safe today, but there is no guard if someone widens a window without widening its interval.

## 10.5 Flow — Rate Intelligence (`GET /rate-intelligence`)

### What's happening (plain English)

This is the "should I send money today?" screen, and it is assembled from six different places in one request:

- the current rate and the currency header (from MySQL),
- an alert banner and an "add the home-screen widget" card (static UI blocks),
- a rate-prediction game section (from prediction-service),
- two gauges showing where today's rate sits inside its 24-hour and 52-week range (from H2),
- your last transaction's rate (from goblin-service),
- and a simulator listing world events with the % each would move the rate (from Mongo).

If prediction-service is slow or broken, that section is simply omitted and the rest of the screen renders. That degradation is deliberate and budgeted.

### How it works in code

```mermaid
sequenceDiagram
    autonumber
    participant App
    participant Ctl as RateIntelligenceController
    participant Svc as RateIntelligenceServiceImpl
    participant UR as UserResource → user-service
    participant SQL as MySQL vance_fx_rate
    participant Pred as prediction-service
    participant H2d as H2 fx_rate_one_day_mem
    participant H2y as H2 fx_rate_one_year_mem
    participant Gob as goblin-service
    participant Mongo as Mongo simulator_event_configs

    App->>Ctl: GET /rate-intelligence (JWT)
    Ctl->>Svc: getRateIntelligence(MDC.user_id)
    Svc->>UR: getUserFromRequestContext(userId) → Country
    Svc->>Svc: baseCurrency = Currency.convertFromCountry(country)
    Svc->>SQL: findByBaseCurrencyAndQuoteCurrency(base, INR) → currentRate
    Svc->>Pred: GET /api/v1/me/contests  [3s budget]
    Pred-->>Svc: ContestListResponse (or failure → section null)
    Svc->>H2d: findByBaseCurrencyAndQuoteCurrencyOrderByTimeDesc → 24h min/max
    Svc->>H2y: findByBaseCurrencyAndQuoteCurrencyOrderByTimeDesc → 52w min/max
    Svc->>Svc: widenWithRange(52w, 24h)
    Svc->>Gob: POST /admin/order/unified/query/single → last order
    Svc->>Mongo: findAllByEnabledTrueAndEligibleCountriesContainingOrderBySortOrderAsc
    Svc-->>Ctl: RateIntelligenceRes
    Ctl-->>App: 200
```

Key implementation points:

```java
// api-server/.../RateIntelligenceServiceImpl.java:306-315
// 52w is sampled every 3 days, so a rate extreme in the last 24h may not appear in it.
// Widen 52w with 24h so the gauge band always contains the more granular recent range.
RateMinMaxResult range52w = widenWithRange(computeMinMax(…one-year rows…), range24h);
```

```java
// lines 369-371 — the deliberate degradation
if (open == null && closed == null) {
  return null; // null → app hides the section
}
```

### Production numbers

| Signal | Value | Note |
|---|---|---|
| Requests/day | **8,187** | |
| Mean latency | **76.2 ms** | slowest endpoint by mean |
| APM p50 / p95 / p99 | **49.16 / 144.76 / 263.77 ms** | |
| Max observed | **16.500 s** | |
| `POST /goblin-service/admin/order/unified/query/single` p50/p95/p99 | **19.20 / 79.44 / 191.54 ms** | the dominant contributor |
| `GET /prediction/api/v1/me/contests` p50/p95/p99 | **11.88 / 46.29 / 93.23 ms** | budgeted at 3s |
| `SimulatorEventConfigRepository.findAllByEnabledTrue…` p50/p95/p99 | **2.00 / 3.37 / 5.34 ms** | |
| `GET /user-vault/admin/api/v1/user/by-external-id` p50/p95/p99 | **7.06 / 13.40 / 38.67 ms** | shared with other endpoints |

**How to read this:** the endpoint's p99 (263.8 ms) is almost exactly goblin's p99 (191.5 ms) plus prediction's p50 plus the local work. The tail is **entirely** downstream. Adding more local computation here is cheap; adding another synchronous internal call is not.

### Alternate paths

| Situation | Behaviour |
|---|---|
| prediction-service slow/down | Times out at 3 s (dedicated budget); `buildRatePrediction` returns null; the app hides the section. One WARN from `PredictionServiceClient`. |
| `PREDICTION_SERVICE_BASE_URL` blank | Contest fetch skipped entirely, widget hidden, one WARN. The config comment explains the empty default is deliberate so a deleted secret key **surfaces** rather than silently pointing at another env. |
| goblin-service returns null | `buildLastTransactedOrder` returns null; the card is omitted. Log: `"[RateIntelligence] lastOrder=null"`. |
| goblin-service **slow** | 🔥 No dedicated budget — falls back to the shared **15 s** default. |
| No `vance_fx_rate` row | `currentRate = 0.0` (`.orElse(0.0)`) — the screen renders with a **zero rate** rather than erroring |
| H2 empty (fresh pod) | `computeMinMax` on an empty list → gauge min/max come only from `current` via `toRangeGauge` |

### The sibling endpoints

**`GET /rate-intelligence/rate-histogram`** — six months of month-open→month-close % change, for this year and the two prior. Reads `fx_rate_one_year_mem` once and `forex_rate` for older months. Cached in Redis for **16 hours** keyed `'rate-intelligence-' + baseCurrency`. **6,703 req/day**, mean 7.08 ms, max **13.26 s** (cold recompute).

**`GET /rate-intelligence/rate-alert`** — reads all three `rate_intelligence_alerts` documents for the user plus the band bounds. Bounds come from `RateAlertBandResolver`, which reads the `rate_alert_config` flag:

```java
// api-server/.../RateAlertBandResolver.java:13-24
BigDecimal band          = asFraction(config.bandPercent());              // default 10.0 → 0.10
BigDecimal defaultOffset = asFraction(config.defaultRatePercent(base));   // per-corridor override
return new RateAlertBounds(
    scale(rate.multiply(ONE.subtract(band))),   // min  = rate × 0.90
    scale(rate.multiply(ONE.add(band))),        // max  = rate × 1.10
    scale(rate.multiply(ONE.add(defaultOffset))) // default slider position
);
```
All three are `BigDecimal`, `HALF_UP`, scale 2.

**`PATCH /rate-intelligence/rate-alert`** — validates (`TIME_SENSITIVE_CALENDAR_REQUIRED`), then three targeted upserts.

### Why it's built this way

> 💡 **Why prediction-service gets its own timeout budget and goblin doesn't.** The config comment in `api-server/src/main/resources/application.yaml` is explicit: *"prediction-service runs on its own budget: the contest fetch is inline in every /rate-intelligence request and degrades to a hidden widget, so a slow upstream must not hold the screen for the shared 15s."* The same argument applies word-for-word to goblin-service, which also degrades to a hidden card — it simply hasn't been given a budget yet. **This is the highest-value one-line change available on this endpoint.** See [§19.8](#198-goblin-service-has-no-timeout-budget).

## 10.6 Flow — the home-screen aggregate (`POST /admin/ia/v1/query`)

### What's happening (plain English)

The app's home screen is assembled by a central aggregator that asks each service "give me your tiles for this user". This endpoint is fx-service's answer. It can return up to three things, and the caller says which it wants: the latest rate, a summary of how the rate has moved over the last month, and whether the user has any rate alerts set.

It is the **busiest endpoint in the service** — roughly one call every second, all day.

### How it works in code

```java
// api-server/src/main/java/tech/vance/apiserver/ia/FxIADataSourceService.java:17-70 (trimmed)
Country country   = Country.valueOf(request.getCountry());
Currency currency = Currency.convertFromCountry(country);

boolean needsRates = requiredAttributes.contains(LATEST_FX_RATE)
                  || requiredAttributes.contains(FX_RATES_HISTORICAL_SUMMARY);
final IAFetched<VanceFxRatesRes> fetchedRates = needsRates ? IAFetched.fetch(() -> getLatestFxRates(currency)) : null;

// LATEST_FX_RATE            → FxIAAttributeMapper.toIAValue(rates)
// FX_RATES_HISTORICAL_SUMMARY → forexService.getForexRateSummary(rates, ONE_MONTH)
// RATE_ALERTS_SUMMARY        → alertService.isAnyRateAlertActive(userId)
```

`getLatestFxRates` calls `vanceFxRateService.getVanceFxRatesResMap().get(new CurrencyPair(currency, Currency.INR))` — i.e. a **`findAll()` on `vance_fx_rate`**, then a map lookup.

`getForexRateSummary` (`ForexServiceImpl.java:70-89`) reads the **oldest** point of the ONE_MONTH H2 series and returns `(latest − oldest) / oldest`.

```mermaid
sequenceDiagram
    autonumber
    participant Agg as home-screen aggregator
    participant Ctl as FxIADataSourceController
    participant Svc as FxIADataSourceService
    participant VFS as VanceFxRateService
    participant SQL as MySQL vance_fx_rate
    participant FS as ForexServiceImpl
    participant H2 as H2 fx_rate_one_month_mem
    participant AS as AlertServiceImpl
    participant Mongo as Mongo rate_alerts

    Agg->>Ctl: POST /admin/ia/v1/query<br/>{country, user_id, required_attributes[]}
    Ctl->>Svc: getAggregateInfo(request)
    Svc->>Svc: currency = Currency.convertFromCountry(country)
    alt LATEST_FX_RATE or FX_RATES_HISTORICAL_SUMMARY requested
      Svc->>VFS: getVanceFxRatesResMap()
      VFS->>SQL: findAll()
      SQL-->>VFS: all rows
      Svc->>Svc: pick (currency, INR)
    end
    opt FX_RATES_HISTORICAL_SUMMARY
      Svc->>FS: getForexRateSummary(rates, ONE_MONTH)
      FS->>H2: findFirstByBaseCurrencyAndQuoteCurrencyOrderByTimeAsc
      FS->>FS: (latest - oldest) / oldest
    end
    opt RATE_ALERTS_SUMMARY
      Svc->>AS: isAnyRateAlertActive(userId)
      AS->>Mongo: existsByUserIdAndArchivedFalse
    end
    Svc-->>Ctl: IADataSourceResponse{attributes, serviceName: FX_SERVICE}
    Ctl-->>Agg: 200
    Note over Svc: each attribute is wrapped by IAAttribute.fetch —<br/>a failure becomes an ERROR ATTRIBUTE, not a failed request
```

### Production numbers

| Signal | Value |
|---|---|
| Requests/day | **80,454** — 37.5% of all fx-api traffic |
| Mean latency | **9.83 ms** |
| APM p50 / p95 / p99 | **6.39 / 12.62 / 15.41 ms** |
| Max observed | **7.536 s** |
| `VanceFxRateRepository.findAll` p50/p95/p99 | **4.64 / 10.12 / 12.87 ms** |
| `FxRatesMemOneMonthRepo.findFirst…OrderByTimeAsc` | included in the above |

**How to read this:** the endpoint's p99 (15.41 ms) is essentially `VanceFxRateRepository.findAll` p99 (12.87 ms) plus overhead. **The entire cost of the busiest endpoint in the service is one unindexed `SELECT *` over a ~7-row MySQL table, 80,454 times a day.** That is fine at 7 rows; it is a latent scaling issue the moment the pair registry grows, and it is the reason the api-server does ~44,830 Mongo commands and a comparable number of MySQL round trips per day.

### Alternate paths

`IAFetched.fetch` / `IAAttribute.fetch` (from `tech.vance.commons:ia-commons`) wrap each attribute so a failure in one becomes an **error attribute in the response** rather than a failed request. If the rates fetch fails, both rate-derived attributes carry that error; `RATE_ALERTS_SUMMARY` still resolves independently.

> ⚠️ **Gotcha:** this endpoint is under `/admin/**` and carries **no auth annotation**. It is unauthenticated. See the callout in [§8.3](#83-admin-endpoints-fx-api-service).

> ⚠️ **Gotcha:** the IA layer is INR-pinned in two places, both commented `// IA layer pins to INR for v1; multi-quote IA exposure tbd.` (lines 78, 87). A PHP-corridor user would get nothing from this endpoint.

## 10.7 Flow — Rate Intelligence alerts (three types)

> 🔄 **Updated 2026-12-21. The alert engine was rebuilt after this section was written** (`a519ab6e` #333, `44f0f4e7` #337, `eea0f3a2`). Read this before the rest of §10.7, which describes the first edition.
> - **Target alerts** (formerly EVENT_BASED): `TargetRateAlertEventHandler` → `TargetRateAlertService` replaces `RateIntelligenceDailyAlertEventHandler`. Three states: NEAR, REACHED, BREACHED. Each has its own cooldown, field (`near_target_triggered_at`, `target_reached_triggered_at`, `target_breached_triggered_at`) and MoEngage event (`TARGET_RATE_NEAR`, `_REACHED`, `_BREACHED`), which replace `RATE_ALERTS`. The check runs up to 3 Mongo queries per rate event (it was 1), and no index covers them.
> - **Peak alerts:** `PeakRateRule` fires when the rate is ≥ the 30-day max and ≥ 1.005 × the 30-day average. The aggregation now takes `$max(rate)` over 30 days, but the `$match` still scans 30 days of `forex_rate` (§19.5). The 6 h cooldown and `PAGE_SIZE` 500 are still constants.
> - **Daily alerts** (new type `DAILY_RATE`): `DailyRateAlertService` runs every 60 s. It sends per corridor at the configured local time, inside a send window (default 120 min). MoEngage event `DAILY_RATE_UPDATE`.
> - **Config:** flag `rate_alert_trigger_config`. Defaults: `target.frequency_seconds` 10, per-state `enabled` true, `cooldown_minutes` 1440, `near.lower_bound_percentage` 2.0, `daily.send_window_minutes` 120, `daily.corridors` empty (`RateAlertTriggerConfig.java:53-56`).
> - **Back-pressure:** alert paths stop at the first MoEngage queue rejection and stamp only the alerts that were sent. The rest retry on a later run (`RateAlertSender.java:76-113`).
> - **Funnel:** each target or daily alert writes `ALERT_CONDITION_MET` and `MOENGAGE_EVENT_TRIGGERED` rows to `rate_alert_events`.

### What's happening (plain English)

Three different promises to the user, three different mechanisms:

- **"Tell me when the rate hits 110."** (EVENT_BASED) Every ten seconds the worker publishes the current rate as an event. A handler picks it up, finds every user whose threshold is within ±2% of that rate, hasn't been told in the last 24 hours, and enqueues a notification.
- **"Tell me when the rate is unusually good."** (PEAK_RATE) Every ten minutes the worker checks whether the rate is within 3% of its 7-day high *and* above its 30-day average. If so it publishes a peak event, and a handler notifies everyone who opted in, with a 6-hour cooldown.
- **"Remind me between the 25th and the 28th."** (TIME_SENSITIVE) Once a night at 03:30 UTC a job finds everyone whose calendar window contains today and enqueues a reminder.

All three end at MoEngage; fx-service never sends a notification itself.

### How it works in code

```mermaid
sequenceDiagram
    autonumber
    participant Job as RateIntelligenceAlertJob
    participant Prod as RateIntelligenceEventProducer
    participant SQL as MySQL vance_fx_rate
    participant Agg as HistoricalForexRateAggregateRepo
    participant SQS as eventbus-fx-service-v2-prod-01.fifo
    participant H1 as RateIntelligenceDailyAlertEventHandler
    participant H2 as PeakRateAlertEventHandler
    participant Mongo as rate_intelligence_alerts
    participant MOE as MoEngage queue

    rect rgb(240,248,255)
    Note over Job: EVENT_BASED — every 10s
    Job->>Prod: publishAllRateEvents()
    loop GBP, AED, EUR, USD
      Prod->>SQL: getVanceFxRate((cur, INR))
      Prod->>SQS: Event{fx_rate.<cur>_inr, groupId=cur}
    end
    SQS->>H1: handleEvent
    H1->>Mongo: findEligibleAlerts(cur, EVENT_BASED, rate*0.98, rate*1.02, now-24h, page 200)
    loop paged
      H1->>MOE: offer(MoengageEventMessage(userId, RATE_ALERTS))
      H1->>Mongo: updateMulti(_id in ids, last_alert_triggered_at = now)
    end
    end

    rect rgb(255,250,240)
    Note over Job: PEAK_RATE — every 10 min
    Job->>Prod: checkAndPublishAllPeakRateEvents()
    loop GBP, AED, EUR, USD
      Prod->>SQL: getVanceFxRate((cur, INR))
      Prod->>Agg: getPeakRateStats(cur, now-30d, now-7d)  [Mongo aggregation on forex_rate]
      alt current >= max7d*0.97 AND current > avg30d
        Prod->>SQS: Event{peak_rate.<cur>_inr}
      end
    end
    SQS->>H2: handleEvent
    H2->>Mongo: findEligiblePeakRateAlerts(cur, now-6h, page 500)
    H2->>MOE: offer(ALL_TIME_HIGH_RATE_ALERT)
    H2->>Mongo: updateMulti(last_alert_triggered_at = now)
    end

    rect rgb(245,255,245)
    Note over Job: TIME_SENSITIVE — 03:30 UTC daily
    Job->>Job: triggerTimeSensitiveAlerts()
    Job->>SQL: getVanceFxRatesMap()
    Job->>Mongo: findEligibleTimeSensitiveAlerts(dayOfMonth, now-24h, page 200)
    Job->>MOE: offer(TIME_SENSITIVE_RATE_ALERT)
    Job->>Mongo: updateMulti(last_alert_triggered_at = now)
    end
```

**The three eligibility queries** (`RateIntelligenceAlertRepository`):

```java
// EVENT_BASED
@Query("{ 'base_currency': ?0, 'alert_type': ?1, 'enabled': true, "
     + "'event_based_rate_threshold': { $gte: ?2, $lte: ?3 }, "
     + "$or: [ { 'last_alert_triggered_at': null }, { 'last_alert_triggered_at': { $lt: ?4 } } ] }")

// PEAK_RATE
@Query("{ 'base_currency': ?0, 'alert_type': 'PEAK_RATE', 'enabled': true, "
     + "$or: [ { 'last_alert_triggered_at': null }, { 'last_alert_triggered_at': { $lt: ?1 } } ] }")

// TIME_SENSITIVE
@Query("{ 'alert_type': 'TIME_SENSITIVE', 'enabled': true, "
     + "'calendar_start_day': { $lte: ?0 }, 'calendar_end_day': { $gte: ?0 }, "
     + "$or: [ { 'last_alert_triggered_at': null }, { 'last_alert_triggered_at': { $lt: ?1 } } ] }")
```

**Constants:** `PERCENT_RANGE_DIFF = 0.02f` (EVENT_BASED band), `PEAK_PROXIMITY_PERCENT = 0.03f` (peak proximity), `MILLIS_IN_24_HOURS` / `MILLIS_IN_6_HOURS` (cooldowns), `PAGE_SIZE` = 200 (EVENT_BASED, TIME_SENSITIVE) / 500 (PEAK_RATE).

**The pagination loop is subtle and load-bearing.** From `AlertCronServiceV2` (the same pattern all three use):

```java
// shared-library/.../AlertCronServiceV2.java:40-53
// No offset pagination — this loop advances because bulkMarkTriggered stamps
// last_alert_triggered_at = now on each batch before the next fetch, making those
// documents fall outside the < cutoff predicate and disappear from page 0.
// Reordering triggerAlerts/bulkMarkTriggered, or removing the cutoff filter from
// findEligibleDailyAlerts, would silently turn this into an infinite loop.
do {
  batch = repo.findEligible…(…, Pageable.ofSize(PAGE_SIZE));
  if (batch.isEmpty()) break;
  triggerAlerts(batch, …);
  bulkMarkTriggered(batch, now);
} while (batch.size() == PAGE_SIZE);
```

> 🔥 **Incident risk:** that comment describes a genuine infinite-loop footgun. The loop always fetches **page 0** and relies on the previous batch mutating itself out of the predicate. Swap the two calls, or drop the cutoff from the query, and this becomes an infinite loop that hammers Mongo and MoEngage with the same 200 users forever.

### Production numbers

| Signal | Value | Query |
|---|---|---|
| Rate-event publish job runs/day | **8,371.9** | `sum:fx_worker.fx_worker_rate_intelligence_alert_job_seconds.count{env:prod}.as_count().rollup(sum,86400)` |
| …mean / max duration | **41.2 ms** / **1.762 s** | ratio; `max:…_seconds_max{env:prod}` |
| Peak-check job runs/day | **139.57** | `sum:fx_worker.fx_worker_peak_rate_check_job_seconds.count{…}` |
| …mean / max duration | **13.738 s** / **55.177 s** | ratio; `max:…` |
| Time-sensitive job runs/day | **1** | `sum:fx_worker.fx_worker_time_sensitive_alert_job_seconds.count{…}` |
| Events onto eventbus/day | **33,867.9** | `sum:aws.sqs.number_of_messages_sent{queuename:eventbus-fx-service-v2-prod-01.fifo}.as_count().rollup(sum,86400)` |
| `fx.vance.get_rate.byPair` calls/day (worker) | **37,611.2** | `sum:fx_worker.fx_vance_get_rate_bypair.count{env:prod}.as_count().rollup(sum,86400)` |

⚠️ **Not instrumented — there is no metric for alerts actually triggered.** The handlers log `"Triggered {} alerts for currency={}"` but emit no counter. You cannot answer "how many users got a rate alert yesterday?" from Datadog; you must count log lines or query MoEngage. *Suggested addition:* `meterRegistry.counter("fx.alert.triggered", "type", …, "currency", …).increment(batch.size())` in `triggerMoengageAlerts` and `TimeSensitiveAlertService.triggerAlerts`.

⚠️ **Not instrumented — there is no metric for the alert-state distribution** (how many users have each alert type enabled). *Suggested addition:* a `Gauge` refreshed by a low-frequency job doing a Mongo `countDocuments` per `(alert_type, enabled)`.

### Alternate paths

| Situation | Behaviour |
|---|---|
| No `vance_fx_rate` row for the pair | `getVanceFxRate` throws `FxServiceException(VANCE_FX_RATE_NOT_FOUND)`; `publishRateEvent` does **not** catch → the whole `publishAllRateEvents` run aborts for the remaining currencies |
| Insufficient `forex_rate` history for peak stats | `getPeakRateStats` returns `Optional.empty()`; WARN `"Insufficient historical data for peak rate check — currency={}"`; no event published |
| SQS publish fails | Caught in `publishEvent`; ERROR `"something went wrong while producing event"`; the event is **lost** (no retry) |
| Handler throws | Caught in `handleEvent`; ERROR logged; **no redelivery, no DLQ** |
| MoEngage queue full | ❓ **Unverified** — `EventQueueManager.offer` semantics are owned by `monitoring-commons` |

### A concrete example

A user in Dubai set an EVENT_BASED alert at **23.90 AED→INR** on 14 August and has never been notified.

At 09:14:20 UTC the rate reaches **23.87**. `publishRateEvents` fires (it fires every 10 s regardless), reads `vance_fx_rate` for `(AED, INR)` → 23.87, and publishes `Event{event_name:"fx_rate.aed_inr", entity_id:"AED", payload:{currency:"AED", rate:23.87, timestamp:…}}` with `MessageGroupId = "AED"`.

`RateIntelligenceDailyAlertEventHandler` receives it, computes `minRange = 23.87 × 0.98 = 23.3926`, `maxRange = 23.87 × 1.02 = 24.3474`, `cutoff = now − 24h`, and queries for `base_currency: "AED", alert_type: "EVENT_BASED", enabled: true, event_based_rate_threshold ∈ [23.3926, 24.3474], last_alert_triggered_at: null or < cutoff`.

The user's threshold of 23.90 is inside the band and `last_alert_triggered_at` is null → match. The handler enqueues `MoengageEventMessage(userId, [MoengageAction{action: RATE_ALERTS.event, attributes: {user_id, rate: 23.87, currency: "AED", sub_event: RATE_ALERTS.subEvent}}])` — note `FloatUtils.toNDecimalPlaces(23.87f, 2)`. Then `updateMulti({_id: {$in: [id]}}, {$set: {last_alert_triggered_at: now}})`.

Log: `[RateIntelligenceAlertEventHandler] Triggered Moengage alert for userId=… currency=AED rate=23.87`, then `Triggered 1 alerts for currency=AED`.

**Ten seconds later** the next event fires with rate 23.88. The same user is now excluded because `last_alert_triggered_at` is within the 24-hour cutoff. Without that cooldown they would receive 8,640 notifications a day.

### Why it's built this way

> 💡 **Why publish an event rather than evaluate alerts in the job.** The publisher stays trivial (read one rate, send one message) and the evaluation — which is the part that scales with user count and needs paging, cooldowns and bulk updates — becomes a restartable consumer with its own concurrency (5 pollers) and its own failure domain. It also means adding a fourth alert type is a new `EventHandler`, not a change to the job.

> ⚠️ **Gotcha:** the ±2% band is a **compile-time constant**, not a feature flag: `private static final float PERCENT_RANGE_DIFF = 0.02f`. Same for the 3% peak proximity and both cooldowns. Changing any of them needs a deploy — unlike every other threshold in this service.

## 10.8 Flow — the rate-logging job (competitor benchmark)

### What's happening (plain English)

Every five seconds a small job checks whether any competitor-benchmark configuration is due to run. When one is, it fetches quotes (including Wise's public comparison API), stores them as rows, and posts a summary to Slack. This is how the pricing team knows where we sit against the market.

### How it works in code

```java
// worker/src/main/java/tech/vance/worker/jobs/RateLoggingJob.java:29-49
@Scheduled(initialDelay = 10, fixedDelay = 5, timeUnit = TimeUnit.SECONDS)
@Timed(value = "fx.worker.rate_logging_job", …)
public void run() {
  Map<RateLoggingConfig, List<FxRateLogging>> map = processor.processDueConfigs();
  for (var e : map.entrySet()) {
    try {
      dataManagerService.saveBatch(cfg, entries);
      alerter.sendAlerts(cfg, entries);   // post-commit alerts
    } catch (Exception ex) {
      log.error("Job failed for cfg {}->{}: {}", cfg.getSourceCurrency(), cfg.getTargetCurrency(), ex.getMessage(), ex);
    }
  }
}
```

```mermaid
sequenceDiagram
    autonumber
    participant Cron as @Scheduled fixedDelay 5s
    participant Job as RateLoggingJob
    participant Proc as RateLoggingProcessorService
    participant SQL as MySQL rate_logging_config
    participant Wise as Wise comparison API
    participant DM as RateLoggingDataManagerService
    participant Log as MySQL rate_logging
    participant Al as RateLoggingAlertService
    participant Slack as Slack #rate-logging-alerts

    Cron->>Job: run()
    Job->>Proc: processDueConfigs()
    Proc->>SQL: configs where last_sync_date + sync_period_hours <= now
    alt nothing due (the common case — mean 4.44 ms)
      Proc-->>Job: empty map
    else a config is due
      Proc->>Wise: fetch comparison quotes
      Proc-->>Job: Map<RateLoggingConfig, List<FxRateLogging>>
      Job->>DM: saveBatch(cfg, entries)
      DM->>Log: insert rows + stamp last_sync_date
      Job->>Al: sendAlerts(cfg, entries)
      Al->>Slack: chat.postMessage
    end
    Note over Job: per-config try/catch — one failing config<br/>cannot stop the others
```

### Alternate paths

| Situation | Behaviour |
|---|---|
| Wise unreachable | The comparator is missing from the batch. No customer impact. |
| `saveBatch` throws | Caught per config: `"Job failed for cfg {}->{}: {}"`. **`last_sync_date` is not stamped**, so the config is retried on the next tick — every 5 seconds until it succeeds. |
| Slack fails | `sendAlerts` is post-commit, so the rows are already saved. Slack failures are swallowed by `SlackClient`. |

Three collaborators, all in `shared-library/.../service/rate_logging/`: `RateLoggingProcessorService` (finds due configs via `last_sync_date` + `sync_period_hours`, fetches quotes), `RateLoggingDataManagerService` (`saveBatch` → `rate_logging` + stamps `last_sync_date`), `RateLoggingAlertService` (Slack `#rate-logging-alerts`, channel `C09H38KKTMH`).

### Production numbers

| Signal | Value |
|---|---|
| Job runs/day | **16,729.7** (≈ 86400/5 = 17,280 → 96.8%) |
| Mean duration | **4.44 ms** — almost always "nothing due" |
| Max duration | **2.175 s** |
| Wise client calls/day | **47.6** |
| Wise mean latency | **76.1 ms** |

**How to read this:** a 4.44 ms mean against a 2.175 s max is the signature of a cheap poll that occasionally does real work. 47.6 Wise calls/day means roughly two configs firing per hour.

> ⚠️ **Gotcha:** a 5-second poll that does nothing 99% of the time is 16,730 log lines and 16,730 MySQL round trips a day for a job whose real cadence is hourly. Worth replacing with a cron matched to the shortest `sync_period_hours`.

## 10.9 Flow — legacy rate alerts and the Rate-Intelligence mirror

### What's happening (plain English)

Before Rate Intelligence there was a simpler feature: one "daily alert" per user with a target rate and a list of channels. That feature is being retired, but its data and its API are still live. To make the migration seamless, **every write to a legacy alert is mirrored into the new Rate Intelligence collection** as an EVENT_BASED alert — so a user who set their alert two years ago automatically has the new-style alert too, and will start getting notifications from the new pipeline without doing anything.

### How it works in code

| Operation | Legacy effect | Mirror effect |
|---|---|---|
| `POST /alert` | Reject if a non-archived `DAILY_ALERT` exists; else insert into `rate_alerts` | `upsertEventBasedAlert(userId, base, now, TRUE, round(rate,2))` |
| `PUT /alert/{id}` | Update rate + channels | Same upsert — but **only if** it was a `DAILY_ALERT` and channels were supplied (`dailyAlertUpdated` flag) |
| `DELETE /alert/{id}` | `archived = true` | `disableEventBasedAlert(userId, now)` — **switch off, not delete**, so the threshold survives a re-create |
| `POST /alert/order` | Archive the user's `RATE_ALERT` (a different type) after an order completes | none |

```mermaid
sequenceDiagram
    autonumber
    participant App
    participant Ctl as RateAlertController
    participant Svc as AlertServiceImpl
    participant V as AlertServiceValidator
    participant Legacy as Mongo rate_alerts
    participant RI as Mongo rate_intelligence_alerts

    App->>Ctl: POST /alert {type, currency, rate, channels}
    Ctl->>Svc: create(req)  [userId from MDC]
    Svc->>Legacy: findFirstByUserIdAndAlertTypeAndArchivedFalse(userId, DAILY_ALERT)
    alt one already exists
      Svc-->>App: 400 ALERT_ALREADY_EXIST_FOR_THIS_USER
    end
    Svc->>V: validateCreateAlertReq(req)
    Svc->>Legacy: save(RateAlert)
    Svc->>RI: upsertEventBasedAlert(userId, base, now, TRUE, round(rate,2))
    Note over Svc,RI: mirror is try/catch'd — a mirror failure<br/>NEVER fails the customer's request
    Svc-->>App: 200 AlertRespDto

    App->>Ctl: DELETE /alert/{id}
    Ctl->>Svc: deleteAlertById(id, userId)
    Svc->>V: validateDeleteAlert(rateAlert, userId)  [ownership check]
    Svc->>Legacy: archived = true
    Svc->>RI: disableEventBasedAlert(userId, now)   [switch OFF, not delete]
    Svc-->>App: 200 remaining list
```

### Alternate paths

| Situation | Behaviour |
|---|---|
| A non-archived `DAILY_ALERT` already exists | 400 `ALERT_ALREADY_EXIST_FOR_THIS_USER` |
| Unknown alert id | 400 `ALERT_NOT_FOUND` |
| `PUT` body matches neither branch | 400 `INVALID_ALERT_UPDATE_REQ` |
| Delete by a non-owner | `AlertServiceValidator.validateDeleteAlert(rateAlert, userId)` rejects it |
| Mirror upsert throws | Caught and logged (`"[AlertService] Failed to mirror legacy alert to rate intelligence"`); the legacy write stands. **The two collections silently drift.** |
| `PUT` on a `RATE_ALERT` | Rate updated, **no mirror** — only `DAILY_ALERT` has a Rate-Intelligence counterpart |

Every mirror call is wrapped in try/catch and logged (`"[AlertService] Failed to mirror legacy alert to rate intelligence"`) — a mirror failure never fails the customer's request.

### Why it's built this way

> 💡 **Why disable rather than delete on the mirror.** The comment at `AlertServiceImpl.java:79-80`: *"Switch the mirror off rather than deleting it, so the threshold survives and re-creating the legacy alert restores the user's setting."* A delete-then-recreate cycle would lose the user's chosen rate.

> 🔄 **2026-12-21:** fixed in code. The legacy cron is commented out on `master` too, since `e99161d2` (2026-08-07). See §19.2.

> 🔥 **Incident risk — double notification.** The javadoc on `AlertCronJobV2` is unambiguous: *"A user present in both collections would receive two pushes a day, because the 24h cooldown is stamped per document and does not dedupe across collections."* Legacy `DAILY_ALERT` and mirrored `EVENT_BASED` both emit the `RATE_ALERTS` MoEngage event. The `pre-prod` branch fixes this by commenting out the legacy cron. **On `master` — which is what is deployed — the legacy cron is still running at 5,338 invocations/day per currency.** See [§19.2](#192-the-legacy-daily-alert-cron-is-documented-as-off-but-is-running-in-prod).

### Production numbers

| Signal | Value |
|---|---|
| Alert creates/day | **1.87** |
| Alert updates/day | **3.30** |
| Alert deletes/day | **0.45** |
| Legacy daily-alert cron invocations/day (all 4 currencies) | **21,352.8** |
| …30-day total | **61,696** |
| Mean duration per invocation | **31.1 ms** |

## 10.10 Flow — LSEG real-time tick ingestion (RTO)

### What's happening (plain English)

Separately from the customer rate, fx-service records what the actual interbank market is doing. It holds an authenticated WebSocket open to LSEG. Once a minute it asks LSEG for a full price snapshot of every instrument we're entitled to, parses each response into a tick, and writes it to a time-series store — skipping anything it has already seen. Every tick written is also mirrored into a second collection that Debezium reads to feed Databricks.

None of this touches the customer-facing rate. It is a recording, not a price source.

### How it works in code

```mermaid
sequenceDiagram
    autonumber
    participant Boot as StreamerStarter @PostConstruct
    participant SD as LsegServiceDiscoveryClient
    participant Sup as GenericStreamSupervisor
    participant WS as GenericWebSocketSession
    participant Prov as LsegProvider
    participant Auth as LsegAuthClient
    participant LSEG as LSEG RTO WebSocket
    participant Parse as LsegTickParser
    participant W as IdempotentTickWriter
    participant Mongo as market_rate_ticks (+outbox)
    participant Cache as LatestTickCache (Redis)

    Boot->>Boot: market-rate.streamer.enabled? lseg.enabled?
    Boot->>SD: discover()
    SD-->>Boot: wss://…optimized-pricing-api.refinitiv.net/WebSocket
    Boot->>Sup: start(endpoint)
    Sup->>WS: open (subprotocol tr_json2, connect timeout 10s)
    WS->>Prov: onConnect(send, tickers)
    Prov->>Prov: registry.clear(); snapshotStore.clear()
    Prov->>Auth: access token (cached)
    Prov->>LSEG: Login frame — NameType AuthnToken, ApplicationId 256, Position 127.0.0.1
    LSEG-->>Prov: LoginRefresh
    Prov->>Prov: stateMachine.onLoginRefresh() → SUBSCRIBE
    Prov->>LSEG: one ItemRequest per RIC (streamId from seq, 1 reserved for Login)
    loop every market-rate.streamer.snapshot.interval (PT1M)
      Prov->>LSEG: batch snapshot request (Streaming:false)
      LSEG-->>Prov: Refresh frame per RIC (full image)
      Prov->>Parse: parse(frame)
      Parse-->>Prov: Tick{ric, dateTime, bid, ask, mid, raw, …}
      Prov->>Sup: sink.accept(tick)
      Sup->>W: writeIfAbsent(tick)
      W->>Mongo: exists(dedupCriteria)?
      alt new
        W->>Mongo: insert market_rate_ticks
        W->>Mongo: upsert market_rate_ticks_outbox (_id = source|ric|dateTime|sourceRef)
        W->>Cache: put latest
      else duplicate
        W->>W: market_rate_ticks_deduped_total++
      end
      Sup->>Sup: stateMachine.onFirstTick() → STREAMING; backoff reset to 1s
    end
```

**The streamer FSM** (`LsegLoginStateMachine.State`, ordinals published as the gauge `market_rate_streamer_state`):

```mermaid
stateDiagram-v2
    [*] --> INIT
    INIT --> AUTH: onAuthTokenObtained()
    AUTH --> WS_OPEN: onWebSocketOpened()
    WS_OPEN --> SUBSCRIBE: onLoginRefresh()
    SUBSCRIBE --> STREAMING: onFirstTick()
    STREAMING --> RECOVER: onDisconnect()
    WS_OPEN --> RECOVER: onDisconnect()
    SUBSCRIBE --> RECOVER: onDisconnect()
    AUTH --> RECOVER: onDisconnect()
    RECOVER --> INIT: onRecoveryComplete()
    note right of STREAMING
      ordinal 4 — the healthy steady state.
      Production gauge reads 4.
    end note
```

**Reconnect** (`AbstractStreamSupervisor`): `INITIAL_BACKOFF_SECONDS = 1`, doubling to `BACKOFF_CAP_SECONDS = 60`; reset to 1 on any successful tick. `CONNECT_TIMEOUT = 10s`. `disconnectedAt` is stamped on the *first* disconnect of an outage; when the first tick after reconnect arrives, `onReconnectComplete` fires with the outage `Duration` — wired by `BackfillRewiringConfig` to trigger a `BackfillRewindTrigger` rewind covering the gap.

**The dedup key** — per-source, in `IdempotentTickWriter`:

| Source | Key |
|---|---|
| `lseg-rto` | `(meta.source, meta.ric, dateTime, bidPrice, askPrice, midPrice)` — **price-keyed**, because RTO `sourceReference`s are synthesised fresh on every ingest and would never collide |
| everything else | `(meta.source, meta.ric, dateTime, sourceReference)` |

### Production numbers (30 days)

| Signal | Value | Query |
|---|---|---|
| Streamer FSM state | **4 (STREAMING)** | `avg:fx_market_rate_service.market_rate_streamer_state{env:prod}` |
| Ticks received/day | **22,864** | `sum:fx_market_rate_service.market_rate_ticks_received.count{env:prod}.as_count().rollup(sum,86400)` |
| Ticks written/day | **14,589.9** | `…market_rate_ticks_written.count…` |
| Ticks deduped/day | **8,274.1** (**36.2%**) | `…market_rate_ticks_deduped.count…` |
| Parse failures/day | **0** | `…market_rate_parse_failures.count…` |
| WS reconnect attempts/day | **0.033** (**1 in 30 days**) | `…market_rate_ws_reconnect_attempts.count…` |
| Disconnects/day | **0.25** (**~7 in 30 days**) | `…market_rate_disconnect.count…` |
| Outbox write errors/day | **0** | `…market_rate_outbox_write_errors.count…` |
| Tick lag, mean | **6.42 s** | `sum:…market_rate_tick_lag_seconds.sum{…}.as_count()/…count…` |
| Tick lag, **max** | **81,347.1 s (22.6 h)** | `max:fx_market_rate_service.market_rate_tick_lag_seconds_max{env:prod}` |

**How to read this:** a 36% dedup rate is *expected and healthy* in snapshot mode — LSEG returns a full image every minute whether or not the price moved, so an unchanged instrument produces an identical tick that the price-keyed dedup correctly rejects. Zero parse failures across 22,864 ticks/day × 30 days is a strong signal the parser matches the wire format. One reconnect in 30 days means the WebSocket is extremely stable.

> 🔥 **Incident risk — the 22.6-hour tick lag maximum.** `market_rate_tick_lag` measures the gap between a tick's `dateTime` and when it was written. A mean of 6.42 s is normal (snapshot poll interval + write). A max of **81,347 s** means at least one tick was written almost a day after its event time. Two plausible explanations: (a) the **backfill** writer shares this timer and a Tick History chunk legitimately writes very old ticks; (b) a genuine RTO stall. The metric is **not tagged by source**, so you cannot tell which from Datadog alone. *Suggested addition:* tag `market_rate_tick_lag` with `source` — the writer already has the value (it tags the three tick counters with it). Until then, treat this figure as **unexplained**; see [§21](#21-open-questions--needs-verification).

### Alternate paths

| Situation | Behaviour |
|---|---|
| `market-rate.streamer.enabled=false` | `StreamerStarter` bean is not created (`@ConditionalOnProperty`) — the service runs as read-API + backfill only |
| `market-rate.sources.lseg.enabled=false` | Bean created but `start()` logs `"Streamer enabled but lseg.enabled=false — skipping connect."` |
| Frame fails to parse | `market_rate_parse_failures_total{source=lseg-rto}` incremented, frame dropped, stream continues |
| WebSocket drops | `disconnectCount(reason)` incremented; backoff reconnect; on the first tick back, the gap-rewind hook fires |
| Duplicate tick | `market_rate_ticks_deduped_total{source}` incremented, no write |
| Outbox write fails | `market_rate_outbox_write_errors_total` incremented — **non-fatal**, the time-series write is authoritative |
| RIC list edited in SSM | `RicListGuard` diffs it: additions applied, **removals rejected** unless `MARKET_RATE_LSEG_RICS_ALLOW_REMOVALS=true`; outcomes counted on `market_rate_ric_reload_changes_total{list, action}` |

### Why it's built this way

> 💡 **Why snapshot mode instead of streaming.** The config comment in `application.yaml` is the record: *"snapshot (default; one batch Streaming:false request per interval, full-image Refresh per RIC — far fewer writes, no partial-delta nulls) or streaming (LSEG pushes conflated delta updates at ~3/sec/RIC; fallback only — write volume is impractical as the standing mode)."* At 16 RICs, streaming would be ~4.1M frames/day versus the measured 22,864.

> 💡 **Why RTO dedup is price-keyed rather than reference-keyed.** `sourceReference` is synthesised as `"<source>:<rcv_epoch_ms>:<seq>"` — a fresh value on every ingest. Using it as the key would make every snapshot a "new" tick and the collection would grow with 100% duplicates. Keying on `(source, ric, dateTime, bid, ask, mid)` means an unchanged instrument is correctly recognised.

> ⚠️ **Gotcha:** `midPrice` is stored **verbatim from LSEG and never derived**. The javadoc is explicit: *"Never derived from bid/ask: a tick without a stored mid stays null, even when both sides are present."* If you compute a mid downstream, say so — do not backfill this column.

> ⚠️ **Gotcha:** the HA machinery (`StreamerLeaseManager`, `LeaseRenewer`, `MongoLeaseLock`) is fully implemented and unit-tested but **`ha.enabled=false` in prod**. The prod config comment is a warning, not a note: *"market-rate-service MUST run as exactly ONE instance, else each pod opens its own LSEG WS and double-writes ticks."* Scaling the ECS service to 2 is a data-quality incident.

## 10.11 Flow — the tick read API

### What's happening (plain English)

Other systems ask three questions of the tick store: "what's the latest price for this instrument?", "what was the price at 14:32 last Tuesday?", and "give me everything between these two times". Each answer is guarded by an allow-list so nobody can probe an instrument we aren't entitled to.

### How it works in code

`TickReadController` (`/v1/ticks/*`), all three methods `@ServiceTokenAuthorizer`:

```java
// market-rate-service/.../read/TickReadController.java:36-83 (trimmed)
@GetMapping("/latest")  allowList.requireAllowed(ric); validatePrice(price);
                        service.latest(ric).orElseThrow(() -> new ApiException(RIC_NOT_FOUND));
@GetMapping("/at")      allowList.requireAllowed(ric); validatePrice(price);
                        service.at(ric, Instant.ofEpochMilli(timeMs)).orElseThrow(() -> new ApiException(NO_TICK_BEFORE_TIME));
@GetMapping("/range")   allowList.requireAllowed(ric);
                        if (fromMs >= toMs) throw new ApiException(TICK_INVALID_TIME_RANGE);
                        if (limit <= 0)     throw new ApiException(INVALID_LIMIT);
                        int capped = Math.min(limit, 10000);
```

```mermaid
sequenceDiagram
    autonumber
    participant C as caller (service token)
    participant Ctl as TickReadController
    participant AL as RicAllowList
    participant Svc as TickReadService
    participant Cache as LatestTickCache (Redis)
    participant Mongo as market_rate_ticks
    participant M as ReadApiMetrics

    C->>Ctl: GET /v1/ticks/latest?ric=GBP=&price=mid
    Ctl->>AL: requireAllowed(ric)
    alt not in read-api.market-rate.allowed-rics
      AL-->>C: 404 RIC_NOT_FOUND
    end
    Ctl->>Ctl: validatePrice(price) — must match bid|ask|mid
    Ctl->>Svc: latest(ric)
    Svc->>Cache: get(ric)
    alt hit
      Cache-->>Svc: MarketRateTick
      Svc->>M: recordCacheHit()
    else miss
      Svc->>M: recordCacheMiss()
      Svc->>Mongo: find by meta.ric, sort dateTime desc, limit 1<br/>(index idem_source_ric_time_ref)
      Mongo-->>Svc: MarketRateTick or empty
      Svc->>Cache: put
    end
    Svc->>M: recordLatency("latest", ric, duration)
    alt empty
      Ctl-->>C: 404 RIC_NOT_FOUND
    else found
      Ctl-->>C: 200 TickResponse{ric, bid, ask, mid, dateTime, exchTime, tickAgeMs, source, …}
    end
```

### Alternate paths

| Situation | Behaviour |
|---|---|
| RIC not on the allow-list | **404 `RIC_NOT_FOUND`** — rejected at the edge before any downstream call |
| `price` not `bid`/`ask`/`mid` | 400 `INVALID_PRICE_TYPE` |
| `/latest` with no tick for the RIC | 404 `RIC_NOT_FOUND` |
| `/at` with no tick at or before the time | 404 `NO_TICK_BEFORE_TIME` |
| `/range` with `from >= to` | 400 `TICK_INVALID_TIME_RANGE` |
| `/range` with `limit <= 0` | 400 `INVALID_LIMIT` |
| `/range` with `limit > 10000` | Silently capped at 10,000 — **no error, no warning** |
| `/range` over a very wide window | 🔥 No time-window cap exists. See [§19.9](#199-a-936-second-read-api-request). |
| Redis unavailable | Every `latest` call falls through to Mongo. Correct, just slower. |
| Missing/wrong `token` header | 401 `INVALID_AUTH_TOKEN` |

`TickReadService.latest()` is read-through Redis (`LatestTickCache`) with a Mongo fallback; both hit and miss are recorded on `market_rate_read_cache_hit_total`, and every query records `market_rate_read_request_seconds` tagged with endpoint and RIC. All Mongo reads are served by the `idem_source_ric_time_ref` index prefix `(meta.source, meta.ric, dateTime)`.

`RicAllowList` reads `read-api.market-rate.allowed-rics`, which defaults to the same SSM parameter as the subscribed set, and **re-snapshots on config refresh**.

### Production numbers

| Signal | Value |
|---|---|
| HTTP requests/day (whole service) | **14,396** |
| Cache hits/day | **0.23** |
| Read-request max latency | **93.642 s** |

⚠️ **Not instrumented** — no per-endpoint breakdown reaches Datadog for this service (no `uri` split in the metric context). *Suggested addition:* add `by {uri}` panels; the tag already exists on `http_server_requests_seconds`.

> 🔥 **Incident risk — a 93.6-second read request.** `market_rate_read_request_seconds_max` peaked at **93.64 s** over 30 days. The most likely cause is a `/range` query with `limit` near the 10,000 cap over a wide window on a dense RIC, served from the time-series collection. There is no server-side time-window cap — only a row cap. *Suggested guard:* reject `to - from` beyond some maximum, or add a query timeout.

## 10.12 Flow — the LSEG Tick History backfill

### What's happening (plain English)

The real-time feed only tells us about *now*. To have ten years of history we buy it from LSEG in bulk. That is a slow, quota-limited, expensive process, so it runs as a patient background grinder: every 30 seconds it picks the single most-behind instrument, asks LSEG for one time-window of data, waits for LSEG to prepare the file, downloads a gzipped CSV, parses it, writes the ticks, and moves its bookmark forward. Then it goes back to sleep.

Two speeds: **BULK** for the big historic catch-up (windows of hours to days, sized per instrument), and **RECON** for topping up the last couple of hours (fixed 5-minute windows).

### How it works in code

```mermaid
sequenceDiagram
    autonumber
    participant Cron as @Scheduled */30s
    participant BW as BackfillWorker
    participant Lease as MongoLeaseLock
    participant Repo as BackfillProgressRepository
    participant Sel as WindowStrategySelector
    participant CE as ChunkExecutor
    participant TH as TickHistoryClient
    participant LSEG as DataScope REST
    participant Parse as TickHistoryCsvParser
    participant W as IdempotentTickWriter
    participant Mongo

    Cron->>BW: tick()
    BW->>Lease: tryAcquire("backfill-worker", podId, leaseTtl=PT20M)
    alt lease held elsewhere
      Lease-->>BW: empty → skip tick
    end
    BW->>Repo: findOldestEligible(now) — index progress_picker (mode, filledThrough)
    alt no eligible row
      BW->>BW: log "No eligible BackfillProgress rows"
    end
    alt filledThrough >= targetThrough
      BW->>Repo: nextAttemptAt = now + 5min; save; return
    end
    BW->>Sel: select(filledThrough, now)  → BULK if gap > recon-tail-threshold (PT2H) else RECON
    Sel-->>BW: WindowStrategy
    BW->>BW: strategy.pickWindow(filledThrough, now, targetThrough, ric)
    alt no window (caught up / inside safety-tail PT24H)
      BW->>Repo: nextAttemptAt = now + 5min; save; return
    end
    BW->>CE: execute(chunk)
    CE->>TH: extract(ric, from, to)
    TH->>LSEG: POST /Extractions/ExtractRaw
    LSEG-->>TH: 202 + Location   (or 200 inline)
    loop poll every PT10S, up to extraction-timeout PT15M
      TH->>LSEG: GET <Location>
      LSEG-->>TH: 202 … then 200 {JobId, Notes[]}
    end
    TH->>LSEG: GET /Extractions/RawExtractionResults(JobId)/value
    LSEG-->>TH: gzipped CSV (streamed, resumable)
    CE->>Parse: parse rows → List<Tick>
    CE->>W: bulkWriteIfAbsent(ticks)
    W->>Mongo: windowHasExistingTicks? → sub-batched exists + insert
    CE->>Mongo: insert lseg_backfill_runs audit doc
    BW->>Repo: filledThrough = chunk.to; consecutiveFailures = 0; save
    BW->>Lease: release
```

**Window sizing** — `market-rate.backfill.progress`:

| Setting | Value | Meaning |
|---|---|---|
| `recon-tail-threshold` | `PT2H` | Gap below this → RECON, above → BULK |
| `bulk-window` | `PT6H` | Default BULK chunk span |
| `recon-window` | `PT5M` | RECON chunk span |
| `safety-tail` | `PT24H` | BULK never fills closer than 24h to now (avoids overlapping the streamer) |
| `lease-ttl` | `PT20M` | ≥ `extraction-timeout` (PT15M) + 5 min headroom, so a lease is never reclaimed mid-chunk |
| `stuck-threshold` | `5` | Consecutive failures before `BackfillAlertSink.onProgressStuck` |
| `retry` | max 5, initial `PT10S`, ×2.0, cap `PT5M`, jitter 0.2 | |

Per-RIC BULK overrides, with the measured tick densities that produced them:

| RIC | Window | Density (from the config comment) |
|---|---|---|
| `EURGBP=R` | `PT3H` | ~185k/day → ~23k/3h (densest) |
| `GBP=`, `GBPPHP=R`, `GBPINR=R` | `PT4H` | ~104–114k/day → ~17–19k/4h |
| `EURPHP=R`, `EUR=`, `AEDPHP=R`, `INRGBP=R`, `AED=`, `AEDUSD=R` | `PT6H` | ~61–87k/day → ~15–22k/6h |
| `PHP=` | `P3D` | ~14k/day → ~41k/3d |
| `INR=`, `USDT=`, `USDC=` | `P7D` | ~6–8k/day → ~40–55k/7d |
| `INRUSD=R`, `INR=IN` | `P14D` | ~2.5k/day → ~35k/14d |

> 🔥 **Incident risk — this is OOM tuning, not performance tuning.** The config comment records the incident: *"A GBP= P1D chunk (~100k ticks) hit ~2.98 GB on the 4 Gi pod (3.0 GB heap ceiling) → OOM. A stage measurement (2026-06-24) showed a single GBP= PT6H chunk (~28k ticks) still peaks ~2.6 GB (82% of ceiling)."* Each tick carries a ~295-key raw map **plus its outbox mirror**. Windows are sized to keep each chunk ≤ ~25k ticks. **The `PT6H` default exists specifically so that a RIC added at runtime via the SSM parameter — which cannot ship an override without a deploy — stays OOM-safe even at major-pair density.** Do not widen `bulk-window` to "speed things up"; RAM alone only delays a volume-bound OOM. Note the market-rate-service pod's measured heap max is **6 GiB** with `-XX:MaxRAMPercentage=75`, so the ceiling has since been raised — but the reasoning stands.

### Production numbers (30 days)

| Signal | Value |
|---|---|
| Worker ticks/day | **2,858.6** (theoretical 2,880 → 99.3%) |
| Mean tick duration | **13.76 ms** |
| Max tick duration | **89.05 ms** |

⚠️ **Not instrumented in Datadog** — `worker.tick.history.backfill.{chunks.attempted, ticks.written, chunk.duration, md5.mismatches, admin.rewinds}` are registered in code but **no series exists** in production for the 30-day window. Either no chunk has executed in that period, or the metrics are not being scraped. Given the 13.76 ms mean tick duration (which is "found nothing to do"), the most likely reading is that **the backfill is currently idle** — every progress row has either reached `targetThrough` or is deferred. *Confirm with:* `GET /v1/admin/rics` and look at `filledThrough` vs `targetThrough` per RIC.

### Alternate paths

| Situation | Behaviour |
|---|---|
| Lease held by another pod | Tick skipped, `log.trace` |
| No eligible progress row | `log.debug "No eligible BackfillProgress rows — nothing to do"` |
| `filledThrough >= targetThrough` | `nextAttemptAt = now + 5min`, deferred |
| No safe window (inside `safety-tail`) | Same 5-minute deferral |
| LSEG 202 never becomes 200 within `PT15M` | `TickHistoryExtractionTimeoutException` |
| LSEG quota exceeded | `TickHistoryQuotaExceededException` |
| MD5 mismatch | `Md5MismatchException` — but **`verify-md5: false` in both stg and prod**. The config comment explains why: *"Spring's RestTemplate auto-decompresses gzip … so the bytes we hold to MD5 are the decoded CSV, not the gzipped bytes LSEG MD5'd in the Notes header."* |
| Any chunk failure | `consecutiveFailures++`, `lastError` set, `nextAttemptAt` = retry backoff with jitter |
| 5 consecutive failures | `BackfillAlertSink.onProgressStuck` fires |
| RIC not in the ticker catalogue | `RicNotConfiguredException` → 400 `BACKFILL_RIC_NOT_CONFIGURED` |

> ⚠️ **Gotcha:** MD5 verification is **off in production**. Downloaded CSVs are not integrity-checked. This is a known, documented workaround, not an oversight — but it means a truncated download would be parsed and written as if complete.

## 10.13 Flow — admin-triggered rate sync

Covered structurally in [§9.3](#93-fx-sync-request-prod-01fifo--admin-triggered-sync). In summary: `POST /admin/fx-rates/get-and-sync` → `FxSyncRequestPublisher` → SQS → `FxSyncRequestConsumer` (worker) → `globalForexRateService.syncFxRates()` → `googleFxClient.getExchangeRatesByPair()` → `publishFxRatesEventOrFallBack()`. The HTTP response returns the **current** DB rates, not the sync result. Volume: **31.9 calls/day**, mean **44.5 ms**, max **1.524 s**.

## 10.14 Flow — cross-currency rate (`GET /admin/cross-currency/rate`)

`CrossCurrencyRateController` → `CrossCurrencyRateServiceImpl`. Computes a rate between two arbitrary currencies (the in-app currency converter), optionally applied to an `amount`. Instrumented with `@MeteredOperation("fx.cross_currency.get_rate")`. **No auth annotation** and under `/admin`, therefore unauthenticated. **Zero production traffic** in the 30-day window.

## 10.15 Flow — pair-registry and rate-config administration

### What's happening (plain English)

Adding a new currency corridor is a configuration change, not a code change. You look up Google's internal id for the pair, add it to the registry as inactive, optionally turn on paid vendor validation, then flip it active. Within one 5-second cycle the pipeline starts computing and publishing that pair.

### How it works in code

| Step | Endpoint | Effect |
|---|---|---|
| 1. Find the Google entity id | — | Use the repo skill `.claude/skills/find-fx-pair-id/SKILL.md`. Match on `data-source`/`data-target`/`data-entity-type="3"`. **Do not** use set-diff heuristics (see the "Banco Santander red herring", `multi-diaspora-fx-rearch.md` §7.4). |
| 2. Add the pair | `POST /admin/fx-pairs` | Writes a new entry into `fx_pair_registry` with `active:false` |
| 3. (optional) Enable vendor validation | `PUT /admin/fx-rates-config/market/{from}/{to}` | Adds a `market_rates.currencies` entry with the deviation bounds. Also requires `market-rates.critical-pairs` in YAML — **a deploy**. |
| 4. Activate | `POST /admin/fx-pairs/{from}/{to}/activate` | `active:true` → `FxRatesConfigManager.getActivePairs()` includes it on the next flag-cache refresh (≤10 min) |
| 5. Verify | `GET /admin/v2/vance-fx-rates` | The pair should appear with a `vance_rate` within ~5 s of activation |

Full SOP: `documents/currency-config-sop.md`; skill: `.claude/skills/manage-currency-config/`.

> 💡 **Why the Google client fetches *inactive* pairs too.** Decision D17: *"Pre-fetching inactive pairs pre-warms the rolling-average buffer, so activation is a pure FF flip with no warmup window."* Without it, a newly activated pair would have an empty 5-minute window and unsmoothed rates for the first five minutes.

> ⚠️ **Gotcha:** activation is **not instantaneous** — the flag is cached in Redis for 10 minutes and each pod refreshes independently. Expect up to 10 minutes, and expect pods to disagree during the window.

---

# 11. State machines & lifecycles

## 11.1 `VanceFxRate` — the effective provider

### What's happening (plain English)

Each currency pair is, at any moment, being priced from exactly one of three sources. It moves between them automatically as market conditions change, with a stickiness rule to stop it flapping.

```mermaid
stateDiagram-v2
    [*] --> GOOGLE_RATES: first successful cycle<br/>(new VanceFxRate inserted)

    GOOGLE_RATES --> MARKET_RATES: deviation beyond bounds<br/>OR google absent + vance rate stale<br/>OR force_enabled
    MARKET_RATES --> GOOGLE_RATES: sustain window elapsed<br/>AND deviation back inside bounds<br/>AND google present
    MARKET_RATES --> MARKET_RATES: sustaining, or google still absent

    GOOGLE_RATES --> CUSTOM_RATES: operator pins a rate
    MARKET_RATES --> CUSTOM_RATES: operator pins a rate
    CUSTOM_RATES --> GOOGLE_RATES: operator unpins, google present
    CUSTOM_RATES --> MARKET_RATES: operator unpins, market eligible

    GOOGLE_RATES --> STUCK: no source eligible<br/>(calculator returns null)
    MARKET_RATES --> STUCK: no source eligible
    STUCK --> GOOGLE_RATES: any source returns

    note right of STUCK
      Not a stored state. The row simply
      keeps its previous values and its
      `time` stops advancing.
      Detect via fx.vance.rate_freshness_seconds
      or `vance_fx_rate.time` age.
    end note
```

| Transition | Trigger | Code |
|---|---|---|
| → `CUSTOM_RATES` | `customRate != null` | `shouldUseCustomRatesAsEffectiveProvider`, line 246-253 |
| → `MARKET_RATES` (sustain) | switched within `sustain_rates_after_switching_for_minutes` | `wereMarketRatesTriggeredWithinThresholdTime`, 373-391 |
| → `MARKET_RATES` (force) | `force_enabled = true` for the pair | line 312-314 |
| → `MARKET_RATES` (deviation) | asymmetric bound breached | `hasSignificantDeviation`, 450-467 |
| → `MARKET_RATES` (google gone, was market) | previous provider was MARKET_RATES | line 331-336 |
| → `MARKET_RATES` (google gone, vance stale) | `now − vance.time > vance_rates_staleness_threshold` | `isVanceRateStalenessThresholdBreached`, 420-425 |
| → `GOOGLE_RATES` | nothing else eligible and `normalizedGoogleRate != null` | `shouldUseGoogleRatesAsEffectiveProvider`, 498-505 |
| → nothing (null) | all three sources null, or google null and nothing else eligible | 99-102, 234 |

**Terminal states:** none. Every state is re-evaluated from scratch every 5 seconds.

**Stuck state:** if `calculateVanceFxRateForPair` returns null for a pair on every cycle, the row is never updated and keeps serving its last value indefinitely. There is **no** state field that says "stuck" — you detect it by the row's `time` column falling behind, or by `fx.vance.rate_freshness_seconds` climbing (though that gauge is global, not per-pair). **Unsticking:** restore any source — fix Google connectivity, wait for a vendor fetch, or pin a custom rate via `PUT /admin/fx-rates-config/custom/{from}/{to}`.

### Observed distribution

⚠️ **Not instrumented — there is no gauge of the current effective provider per pair.** The dashboard *FX Worker – Rate Source Switching* describes one (`fx.vance.effective_provider`), but no such metric exists in the code (`grep` finds no registration) and no such series exists in Datadog. See [§19.3](#193-a-dashboard-documents-a-metric-that-does-not-exist).

What *is* measured is the **transition** counter:

| Signal | Value | Query |
|---|---|---|
| Provider switches, 30-day total → `google_rates` | **911** | `sum:fx_worker.fx_vance_rate_source_switch.count{env:prod} by {to_provider}.as_count().rollup(sum,2592000)` |
| Provider switches, 30-day total → `market_rates` | **910** | same |
| Switches/day (daily-bucket average) | **66.13** | `sum:fx_worker.fx_vance_rate_source_switch.count{env:prod}.as_count().rollup(sum,86400)` |

**How to read this:** 911 vs 910 is a near-perfect round-trip count — every switch to market is followed by a switch back. ~30 round trips a day across all pairs. Each one produces a Slack message in `#fx-rate-alerts`, so that channel receives ~60 provider-switch messages a day. That is high enough to be background noise rather than a signal, and it suggests the deviation bounds sit close to the pairs' normal Google-vs-vendor spread.

## 11.2 `RateIntelligenceAlert` — per (user, type)

```mermaid
stateDiagram-v2
    [*] --> ABSENT
    ABSENT --> DISABLED: PATCH /rate-intelligence/rate-alert with enabled=false<br/>(upsert creates the doc)
    ABSENT --> ARMED: PATCH with enabled=true<br/>OR POST /alert (legacy mirror, EVENT_BASED only)
    DISABLED --> ARMED: PATCH with enabled=true
    ARMED --> DISABLED: PATCH with enabled=false<br/>OR DELETE /alert (mirror → disableEventBasedAlert)
    ARMED --> COOLING: handler matched → MoEngage enqueued<br/>last_alert_triggered_at = now
    COOLING --> ARMED: cooldown elapsed<br/>(24h EVENT_BASED/TIME_SENSITIVE, 6h PEAK_RATE)
    COOLING --> DISABLED: PATCH with enabled=false
    COOLING --> ARMED: POST /admin/rate-intelligence/alerts/{id}/reset-trigger<br/>($unset last_alert_triggered_at)
```

| State | How it's represented |
|---|---|
| `ABSENT` | No document for `(user_id, alert_type)` |
| `DISABLED` | `enabled: false` |
| `ARMED` | `enabled: true` AND (`last_alert_triggered_at` null OR older than the cooldown) |
| `COOLING` | `enabled: true` AND `last_alert_triggered_at` within the cooldown |

**Terminal states:** none — documents are never deleted, only toggled.
**Stuck state:** an alert whose `last_alert_triggered_at` is in the **future** (clock skew, or a bad manual write) would never re-arm. **Unstick:** `POST /admin/rate-intelligence/alerts/{id}/reset-trigger`.

⚠️ **Not instrumented** — no gauge of how many alerts are in each state. See the suggestion in [§10.7](#107-flow--rate-intelligence-alerts-three-types).

## 11.3 `RateAlert` (legacy)

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: POST /alert (type forced to DAILY_ALERT)
    ACTIVE --> ACTIVE: PUT /alert/{id} (rate / channels)
    ACTIVE --> ARCHIVED: DELETE /alert/{id}
    ACTIVE --> ARCHIVED: POST /alert/order (RATE_ALERT only, after an order completes)
    ARCHIVED --> [*]
    note right of ARCHIVED
      archived = true. Soft delete —
      rows are never removed.
      A new POST /alert is then allowed
      because the uniqueness check
      filters on archived=false.
    end note
```

`RateAlertType.RATE_ALERT` and `DAILY_ALERT` behave differently: **no cron fires for `RATE_ALERT`** (per the comment at `AlertServiceImpl.java:61-62`), it exists only to be read by the chart endpoint (`active_alert`) and archived on order completion. Only `DAILY_ALERT` has a Rate-Intelligence counterpart.

## 11.4 `BackfillProgress` — per (source, RIC)

```mermaid
stateDiagram-v2
    [*] --> CREATED: POST /v1/admin/progress<br/>or bootstrap
    CREATED --> BULK: gap to now > recon-tail-threshold (PT2H)
    CREATED --> RECON: gap to now <= PT2H
    BULK --> BULK: chunk succeeds → filledThrough += windowSize
    BULK --> RECON: gap narrows below PT2H
    RECON --> RECON: chunk succeeds → filledThrough += PT5M
    RECON --> BULK: rewind pushes filledThrough far back
    BULK --> RETRYING: chunk fails → consecutiveFailures++, nextAttemptAt = backoff
    RECON --> RETRYING: same
    RETRYING --> BULK: retry succeeds → consecutiveFailures = 0
    RETRYING --> RECON: retry succeeds
    RETRYING --> STUCK: consecutiveFailures >= stuck-threshold (5)
    STUCK --> RETRYING: POST /v1/admin/rics/{ric}/retry-now
    BULK --> CAUGHT_UP: filledThrough >= targetThrough
    RECON --> CAUGHT_UP: no window available
    CAUGHT_UP --> RECON: nextAttemptAt elapses (5 min) and a window opens
    CAUGHT_UP --> RECON: reconnect gap-rewind or POST /v1/admin/gap-repull
    STUCK --> [*]: DELETE /v1/admin/rics/{ric}/progress
```

| State | Representation |
|---|---|
| `BULK` / `RECON` | `mode` field, chosen by `WindowStrategySelector.select(filledThrough, now)` |
| `RETRYING` | `consecutiveFailures > 0` and `nextAttemptAt` in the future |
| `STUCK` | `consecutiveFailures >= 5` — `BackfillAlertSink.onProgressStuck` has fired |
| `CAUGHT_UP` | `filledThrough >= targetThrough`, or `pickWindow` returns empty; `nextAttemptAt = now + 5 min` |

**Inspect with:** `GET /v1/admin/rics` — returns `filledThrough`, `mode`, `targetThrough`, `consecutiveFailures`, `lastError`, `nextAttemptAt`, `updatedAt` per RIC.

## 11.5 Streamer FSM

See the `stateDiagram-v2` in [§10.10](#1010-flow--lseg-real-time-tick-ingestion-rto). Production reads **4 = STREAMING**, steady.

## 11.5b Entities with no state machine

For completeness, these core entities are deliberately **stateless** and therefore have no lifecycle diagram:

| Entity | Why |
|---|---|
| `MarketRateTick` / `MarketRateTickOutbox` | Immutable, append-only observations. A tick is written once and never updated; it only ever ages out via TTL. The nearest thing to a "state" is *present* vs *deduped*, which is a write-time decision in `IdempotentTickWriter`, not a stored field. |
| `GlobalForexRate`, `HistoricalForexRate`, `FxRateEveryXHours`, `FxRateEveryXMinutes`, `FxRateDailyAvg`, `VanceRateSnapshot` | Append-only rate observations. Written once, aged out by TTL (or never). |
| `MarketRate` / `MarketRateHistory` / `MarketRateConverterHistory` | The snapshot is upserted in place with no status field; the two history collections are append-only. |
| `SimulatorEventConfig` | Configuration, not a lifecycle. `enabled` is a flag, not a state. |
| `FeatureFlagsEntity`, `RateLoggingConfig`, `FxRateLogging`, `User` | Configuration and records. |
| `BackfillRunAudit` | An immutable audit row per chunk attempt; its `status` field records the outcome of a `BackfillProgress` transition rather than having a lifecycle of its own. |

## 11.6 A request's MDC lifecycle

```mermaid
stateDiagram-v2
    [*] --> EMPTY
    EMPTY --> IDENTIFIED: UniqueIdFilter puts request_id + device/app headers
    IDENTIFIED --> AUTHENTICATED: AuthenticationMiddleware puts user_id from the JWT sub
    IDENTIFIED --> ADMIN: path contains /admin → JWT step skipped, no user_id
    AUTHENTICATED --> [*]: UniqueIdFilter finally { MDC.clear() }
    ADMIN --> [*]: same

    state "Worker / consumer path" as W {
      [*] --> CORRELATED: job or consumer puts correlationId = UUID
      CORRELATED --> [*]: finally { MDC.clear() }
    }
```

> ⚠️ **Gotcha:** `UniqueIdFilter` puts the *header name constants*, not the header values, for three keys:
> ```java
> // shared-library/.../server/logging/UniqueIdFilter.java:31-33
> MDC.put(MDCConstant.APP_PLATFORM,       HeaderConstant.APP_PLATFORM_HEADER);        // "x-app-platform"
> MDC.put(MDCConstant.APP_VERSION_NAME,   HeaderConstant.APP_VERSION_NAME_HEADER);    // "x-app-version-name"
> MDC.put(MDCConstant.APP_VERSION_CODE,   HeaderConstant.APP_VERSION_CODE_HEADER);    // "x-app-version-code"
> ```
> Every other key correctly reads `request.getHeader(...)`. So **`app_platform`, `app_version_name` and `app_version_code` in the logs are always the literal strings `"x-app-platform"`, `"x-app-version-name"`, `"x-app-version-code"`.** They are useless for filtering. (The `app_platform` *metric* tag is real — it comes from `AppPlatformObservationConvention`, a separate mechanism, and does show `android` / `ios` / `admin` / `unknown`.)

---

# 12. Cross-cutting concerns

## 12.1 Authentication and authorisation

Covered in [§5.4](#54-request-lifecycle-fx-api-service) and [§8.1](#81-how-auth-works-in-one-paragraph). Summary of the risk surface:

| Concern | Status |
|---|---|
| JWT signature verification | **Not performed.** `AuthenticationMiddleware.getUserId` base64-decodes the payload and reads `sub`. Relies entirely on the edge. |
| Path-based auth bypass | Any URI **containing** `/admin` skips JWT. `contains`, not `startsWith`. |
| Unauthenticated admin writes | 11 endpoints, including `POST /admin/feature-flag`. See [§8.3](#83-admin-endpoints-fx-api-service). |
| Token comparison | `requestToken.equals(securityToken)` — **not** constant-time. A timing side channel exists in principle. |
| Role separation | `@FxAdminAuthorizer` accepts the legacy service token as a fallback. Transitional; P5 is meant to remove it. |
| Per-user authorisation | Alert endpoints scope by `MDC.user_id`. `AlertServiceValidator.validateDeleteAlert(rateAlert, userId)` checks ownership on delete. ❓ **Unverified** whether `PUT /alert/{id}` checks ownership — `validateUpdateRateAlert(rateAlert, request)` does not receive the caller's id as a separate argument. |

## 12.2 Tenancy

There is no tenancy model. The only per-user scoping is `user_id` from the JWT `sub`, and country → base currency via user-service. All configuration is global.

## 12.3 Validation

| Layer | Mechanism |
|---|---|
| Bean validation | `spring-boot-starter-validation` on shared-library + market-rate-service. `@NotNull` on `CreateAlertReq.type` / `.currency`; `@NotBlank` on `@ConfigurationProperties` (e.g. `LsegProperties`) so misconfiguration fails at boot |
| Hand-written validators | `AlertServiceValidator`, `MarketRateHistoryValidator` (the 7 rules in `README_MARKET_RATE_HISTORY_API.md`), `RateIntelligenceAlertUtils.validateTimeSensitive` |
| Controller-level guards | `TickReadController.validatePrice` (regex `bid|ask|mid`), range/limit checks |
| Enum binding | Spring converts path/query strings to `Currency` / `TimeSpan` — an unknown value is a 400 before your code runs |
| Boot-time | `FxRatesConfigManager.validateRegistry()`, `MarketRateMongoConfig.verifyCollections()`, `RetentionProperties` [1, 36500], `OutboxProperties` [1, 8760] |
| Runtime config | `RicListGuard` — rejects RIC-list shrinkage |

## 12.4 Error handling

`GlobalExceptionHandler` (shared-library) maps `ApiException` → its declared status and body. api-server adds `ApiServerExceptionHandler` and a custom `StaleForexCacheException`. Server config:

```yaml
server.error:
  include-message: always
  include-binding-errors: ON_PARAM
  include-stacktrace: ON_PARAM     # ⚠️ stack traces on request
  include-exception: false
spring.mvc.throw-exception-if-no-handler-found: true
```

> ⚠️ **Gotcha:** `include-stacktrace: ON_PARAM` means adding `?trace=true` to a failing request returns the **full Java stack trace** in the response body. On an internet-reachable endpoint that is information disclosure. It is set identically in `application.yaml` for all profiles.

**The dominant error-handling idiom in this codebase is catch-log-continue.** Almost every job, observer and consumer wraps its body in try/catch and only logs. That is a deliberate availability choice — one broken pair or one broken observer must not stop the pipeline — but it means **failures are frequently invisible to metrics**. Wherever you see "no metric exists" in this document, that idiom is usually why.

## 12.5 Logging conventions

| Aspect | Detail |
|---|---|
| Framework | Logback via `spring-boot-starter`, config in `api-server/src/main/resources/logback.xml` and `worker/.../logback.xml` |
| Pattern (api, worker) | `%d{yyyy-MM-dd HH:mm:ss.SSS} [reqId:%X{request_id}] [corrId:%X{correlationId}] [deviceId:%X{device_id}] [uid:%X{user_id}] %-5level %logger{36} - %msg%n` |
| Pattern (market-rate-service) | `%d{…} %-5level [%X{traceId:-},%X{spanId:-}] [%X{request_id:-}] %logger{36} - %msg%n` — **includes Datadog trace/span ids**, the others don't |
| Root level | `INFO`; `org.springframework.web: DEBUG`; `hibernate.ERROR: WARN`; `tech.vance.marketrate: INFO` |
| Correlation propagation | `MdcCorrelationOutboundInterceptor` / `MdcOutboundCorrelation` attach the correlation id to outbound `RestTemplate` calls; `ExternalApiRequestLoggingInterceptor` logs them |
| Datadog log injection | `DD_LOGS_INJECTION=true` in all three Dockerfiles — the agent injects `dd.trace_id` / `dd.span_id` |

**Measured volumes (30 days, per day):**

| Service | INFO | WARN | ERROR | DEBUG |
|---|---|---|---|---|
| fx-api-service | **62,419.1** | **47.5** | **15.0** | **1,689,478.0** |
| fx-worker-service | **1,009,643.9** | **60,747.0** | **18.9** | — |
| fx-market-rate-service | **1,458.5** | **2.2** | **1.9** | — |

*Query:* `sum:fx_<svc>.logback_events.count{env:prod,level:<lvl>}.as_count().rollup(sum,86400)`, scalar avg.

> 🔥 **Incident risk — 1.69 million DEBUG events/day from fx-api.** That is 27× its INFO volume and comes from `logging.level.org.springframework.web: DEBUG` being set in the **base** `application.yaml`, i.e. in every environment including production. It is a real cost (log ingestion) and a real risk (Spring Web DEBUG logs request details). **Set `org.springframework.web: INFO` for prod.**

> 🔥 **Incident risk — 60,747 WARN/day from the worker.** That is ~42 warnings a minute, continuously. At that rate WARN is not a signal, it is noise, and a genuinely new warning is invisible. Given the pipeline runs 16,904 cycles/day, the likely sources are the per-cycle `"Avg rate map size for pair …"`-adjacent warnings and the `slice-5-dual-write-cleanup` legacy-payload WARN (which the code says should be used as the cleanup-readiness signal — *"when this log stops appearing, run the cleanup PR"*). **Worth one grep session to identify and demote them.** ❓ **Unverified:** the exact breakdown; the metric is not tagged by logger.

> 💡 **Why the worker logs 1M INFO/day:** the pipeline logs ~8 lines per cycle × 16,904 cycles + the rate-logging job's 16,730 runs. That is ~11.6 INFO/second, sustained.

## 12.6 Tracing

> 🔄 **2026-12-21:** the Datadog Java agent is gone from every image (`5d47e0e3`, on `master` 2026-12-14), together with all `DD_*` env vars and the `com.datadoghq.ad.*` labels. This section describes the first edition. Where traces go now, if anywhere, is defined outside this repo.

Datadog Java agent 1.56.1, downloaded into every image at build time. `DD_TRACE_ENABLED=true`, `DD_RUNTIME_METRICS_ENABLED=true`, and **continuous profiler on** (`DD_PROFILING_ENABLED`, CPU, wall-clock, allocation and heap, 60s upload period, stack depth 128).

APM service names: `fx-api-service`, `fx-worker-service`, `fx-market-rate-service` (from the platform), while `DD_SERVICE` in the Dockerfiles is `fx-api` / `fx_worker` / `fx-market-rate` — see [§19.6](#196-three-datadog-service-names-per-service).

Trace metrics observed: `trace.servlet.request.{hits,errors}` and `trace.servlet.request` (percentiles) for api and market-rate; `trace.scheduled.call.{hits,errors}` for the worker.

## 12.7 Metrics emission

Three mechanisms, all landing on `/actuator/prometheus`. At the first edition, the Datadog agent's OpenMetrics check scraped it (configured by the `com.datadoghq.ad.*` Docker labels). 🔄 *2026-12-21:* those labels are removed, and a commit message (`4e5a32a9`) names VictoriaMetrics as the metrics store. New metrics: the gauge `fx.vance.rate` (`fx_vance_rate{base,quote,source}`, `source` = `vance`, `google_raw` or `market`, NaN when a value is missing; aggregate with `max by (base,quote,source)`) and the timer `fx.worker.daily_rate_alert_job`.

| Mechanism | Used for | Example |
|---|---|---|
| `@Timed(value = "fx.…")` (Micrometer) | Job and service durations | `@Timed(value = "fx.vance.update_rates")` |
| `@MeteredOperation(value, description, labels)` (`tech.vance.commons:metrics-commons`) | Outbound clients — emits a count with an `outcome` tag **and** a duration | `@MeteredOperation(value = "fx.client.google.byPair")` |
| Direct `MeterRegistry` builders | Gauges and counters with dynamic tags | `Gauge.builder("fx.vance.rate_freshness_seconds", …)`, `meterRegistry.counter("fx.vance.rate_source_switch", "from_provider", …)` |

Name mangling: Micrometer converts `fx.vance.update_rates` → Prometheus `fx_vance_update_rates_seconds{_count,_sum,_max}`; the Datadog OpenMetrics namespace then prefixes it → `fx_worker.fx_vance_update_rates_seconds.count`. **That double transformation is why Datadog metric names look the way they do.** When you add `@Timed(value = "fx.foo.bar")` in the worker, the Datadog metric is `fx_worker.fx_foo_bar_seconds.count`.

Also auto-registered: `HikariMetricsConfig`, `JedisPoolMetricsConfig` (→ `redis.pool.{active,idle,waiters}`), `CacheCircuitBreakerMetricsConfig` (→ `redis.circuit_breaker.state`), `AppPlatformObservationConvention` (adds the `app_platform` tag to HTTP metrics).

Full inventory: [§13.9](#139-full-custom-metric-inventory).

## 12.8 Feature flags

Six flags (🔄 four at the first edition; `rate_alert_trigger_config` and `rate_page_v2_config` are new), all MySQL rows cached in Redis for 10 minutes. See [§7.3.2](#732-feature_flags--the-configuration-surface) and [§22.2](#222-full-feature-flag-reference).

There is **no percentage rollout, no user targeting, no kill-switch framework.** These are typed JSON config blobs, not flags in the LaunchDarkly sense. The closest thing to a kill switch is `market-rates.currencies[].force_enabled` (pin a pair to the vendor rate) and `custom_rates` (pin a literal rate).

## 12.9 Rate limiting

**None in this service.** No bucket, no throttle, no per-user quota on any endpoint. ❓ **Unverified** whether the ALB/ingress or Kong applies one.

Vendor-side quota *is* tracked: `xe-com-client.quota-alert-threshold` and `open-exchange-rate-client.quota-alert-threshold`, consumed by `MarketRateProviderApiQuotaAlertService`. ⚠️ **Not instrumented** — quota consumption is not a Datadog metric, only a Slack alert.

## 12.10 Circuit breakers

One breaker, `CircuitBreakerType.CACHE`, guarding Redis writes:

```yaml
circuit-breaker:
  cache:
    failureRateThreshold: 50            # %
    slidingWindowSize: 30               # calls
    waitDurationInOpenState: 2m
    permittedNumberOfCallsInHalfOpenState: 3
```

Wired by `CircuitBreakerFactoryDi` / `CircuitBreakerManager`; state exposed by `CacheCircuitBreakerMetricsConfig` as `redis.circuit_breaker.state` (`0` closed, `≥1` open). Slack channel `circuit-breaker-alerts` (`C0842RNNCP6`).

Measured max over 30 days: **0** on both api-server and worker — it has not opened.

resilience4j retry + breaker are also declared for LSEG calls in market-rate-service (`resilience4j-spring-boot3`), separate from the cache breaker.

**No breaker** protects: Google Finance, XE, OXR, user-service, goblin-service, prediction-service, MySQL or Mongo.

## 12.11 Concurrency and locking

| Mechanism | Where | Purpose |
|---|---|---|
| JPA `@Version optlock` | `BaseEntity`, `BaseEntityV2` | Optimistic locking on `vance_fx_rate`, `rate_logging*` |
| Mongo unique indexes | `user_alert_type_idx`, `progress_source_ric`, `market_rates` provider+pair, `event_key_idx` | Upsert keys |
| `MongoLeaseLock` | `BackfillWorker` (`LOCK_KEY = "backfill-worker"`, TTL `PT20M`), `StreamerLeaseManager` (`market-rate-service:streamer`, TTL 30s) | Single-active-worker election. **Backfill lease is live; streamer lease is disabled.** |
| Single-thread scheduler | `global-fx-rates-cron`, pool size 1, `AbortPolicy` | Serialise the 5-second poll |
| `AtomicLong` / `AtomicReference` / `AtomicInteger` | `lastVancePublishAtMillis`, `currentSession`, `backoffSeconds`, `streamerStateOrdinal` | Lock-free cross-thread state |
| `ConcurrentHashMap` | Metric caches in `IdempotentTickWriter` and `MarketRateMetrics` | Lazy per-tag meter registration |
| **Unsynchronised static mutable state** | `VanceFxRateServiceImpl.normalizedFxRatesMap` | 🔥 The rolling window — see [§19.4](#194-the-normalisation-window-is-jvm-local-state) |

## 12.12 Clock and timezone handling

| Rule | Detail |
|---|---|
| Storage | Epoch milliseconds (`Long`) or `java.util.Date`/`Instant`. Tick times are `Instant`. |
| Google `providerTimeStamp` | **Epoch SECONDS.** Multiplied by 1000 in `GlobalForexRateServiceImpl.areGoogleRatesOutdated` (line 200), `storeGoogleRatesAsMarketRates` (line 222) and `VanceFxRatesCalculator` (line 135). Miss one of those and you are off by a factor of 1000. |
| Cron timezone | `RecentFxRatesjob.schedulerSeedDailyAverageFxRates` is explicitly `zone = "UTC"`. **The other crons specify no zone** and use the JVM default — which is UTC in the containers, but implicitly. |
| Histogram | `LocalDate.now(ZoneOffset.UTC)` — explicit |
| Time-sensitive alerts | `LocalDate.now().getDayOfMonth()` — **no zone**, JVM default |
| Injectable clock | `ClockConfig` provides a `Clock` bean; market-rate-service injects it everywhere (`AbstractStreamSupervisor`, `BackfillWorker`, `IdempotentTickWriter`, `TickReadService`) so time is testable. **api-server and worker call `System.currentTimeMillis()` / `new Date()` directly** — much harder to test. |

> ⚠️ **Gotcha:** the market-hours hint for `INR=IN` is `"Mon-Fri ~03:30-10:00 UTC (Indian onshore interbank; quiet outside IST market hours)"`. That RIC legitimately goes quiet for 18 hours a day. Do not alert on its tick age without a market-hours window — that is precisely what `MarketHoursWindow` exists for.

## 12.13 Money handling and rounding

| Context | Type | Rounding |
|---|---|---|
| Published Vance rate | **`Float`** (`vance_fx_rate.vance_rate`, `VanceFxRatesRes.vanceFxRate`) | none |
| Rate history | `Float` throughout the Mongo and H2 series | none |
| LSEG tick prices | **`Decimal128`** — never `Double`, a stated TRD invariant | none |
| Alert-band bounds | **`BigDecimal`**, `HALF_UP`, scale 2 (`RateAlertBandResolver`) | 2 dp |
| Alert threshold mirroring | `Math.round(rate * 100.0) / 100.0` | 2 dp |
| MoEngage payload rates | `FloatUtils.toNDecimalPlaces(rate, 2)` | 2 dp |
| Chart `active_alert` | `BigDecimal.setScale(2, HALF_UP)` | 2 dp |
| Rate-logging amounts | `BigDecimal` | as stored |

> 🔥 **Incident risk — the customer-facing rate is a 32-bit `Float`.** `Float` has ~7 significant decimal digits. For a GBP→INR rate around 108.4231 that is fine. For a low-value pair — say IDR or VND, both in the `Currency` enum for the converter — a rate like `0.0000512345` loses precision, and any pair quoted above ~10,000 loses integer precision. The tick pipeline made the opposite choice deliberately (`Decimal128`, "NEVER Double"). **The customer-facing rate should be `BigDecimal`.** Changing it touches the MySQL column type, every DTO, every Mongo document and the Redis wire format — it is a real migration, not a refactor. Flagged, not fixed.

## 12.14 Internationalisation

None. All strings are English literals, several assembled in code (`baseCurrency.name() + " → INR rate simulator"`, `"High Rates"`, `"Try the rate simulator"`). There is no message bundle and no locale handling. `Month.getDisplayName(TextStyle.SHORT, Locale.ENGLISH)` is explicitly pinned to English.

---

# 13. Production behaviour & metrics (Datadog)

**All figures below are real queried values.** Window: **2026-08-02 → 2026-09-01** (30 days) unless a row says otherwise; `env:prod`; Datadog EU (`app.datadoghq.eu`). The exact query is printed with every table. Where a signal has no metric, the row says `⚠️ Not instrumented` and proposes one.

> 🔄 **2026-12-21:** these figures were not re-queried. Since `5d47e0e3` (on `master` 2026-12-14) the images carry no Datadog agent and no OpenMetrics labels. So most queries below (APM `trace.*`, `jvm.*`, OpenMetrics `fx_*`) may return no data after that date. Pull them again from the current metrics store (a commit names VictoriaMetrics). See [§13.14](#1314-performance--metrics--changes-since-2026-09-01).

**A note on the two counting systems.** Two independent pipelines measure this service:
- **Prometheus / OpenMetrics** — the app's `/actuator/prometheus` endpoint, scraped by the Datadog agent, namespaced `fx_api.*`, `fx_worker.*`, `fx_market_rate_service.*`. **Exact counts, no sampling. No percentiles** (the histograms don't publish quantiles for HTTP).
- **APM** — the Datadog Java agent, `trace.servlet.request.*` and `trace.scheduled.call.*` under `service:fx-api-service` etc. **Sampled** for retained spans, but the `.hits` / `.errors` metrics are sampling-corrected. **This is the only source of true percentiles.**

Use Prometheus for volume and error counts, APM for latency distribution. Where they disagree slightly (236,133 APM hits/day vs 213,209 Prometheus non-actuator requests/day), the difference is `/actuator/prometheus` plus `/health` accounting.

## 13.1 Traffic profile

### fx-api-service, overall

| Signal | Value |
|---|---|
| Requests/min — **average** | **148.85** |
| Requests/min — **peak minute** | **1,879** |
| Requests/min — **minimum minute** | **38** |
| Requests/sec — average | **2.48 rps** |
| Requests/sec — peak minute | **31.32 rps** |
| Total requests, 30 days | **6,430,535** |
| Requests/day, 30-day average | **214,351** |
| Requests/day, last 7 days | **239,572** |

*Query:* `sum:fx_api.http_server_requests_seconds.count{env:prod,!uri:/actuator/prometheus}.as_count().rollup(sum, 60)` over `now-30d`, reading `overall_stats.{avg,max,min,sum}`.

**Trend:** the 20 binned 36-hour buckets rise from **112.5 req/min** in the first bucket (2026-08-02) to **294.4 req/min** in the last (2026-08-31) — traffic **grew ~2.6× over the 30-day window**, with most of the increase in the final week. Any capacity reasoning based on the 30-day average is already stale; use the last-7-day figures.

### Daily shape (hourly, UTC, last 7 days)

| Hour (UTC) | Avg req/hr | Avg rps |
|---|---|---|
| 00 | 5,483 | 1.52 |
| 01 | 5,687 | 1.58 |
| 02 | 5,876 | 1.63 |
| 03 | 7,413 | 2.06 |
| 04 | 10,835 | 3.01 |
| 05 | 11,047 | 3.07 |
| 06 | 12,134 | 3.37 |
| 07 | 12,441 | 3.46 |
| **08** | **13,139** | **3.65** ← peak |
| 09 | 12,683 | 3.52 |
| 10 | 12,407 | 3.45 |
| 11 | 11,800 | 3.28 |
| 12 | 12,108 | 3.36 |
| 13 | 12,063 | 3.35 |
| 14 | 12,332 | 3.43 |
| 15 | 12,775 | 3.55 |
| 16 | 12,287 | 3.41 |
| 17 | 11,891 | 3.30 |
| 18 | 10,416 | 2.89 |
| 19 | 8,905 | 2.47 |
| 20 | 8,014 | 2.23 |
| 21 | 7,314 | 2.03 |
| 22 | 6,425 | 1.78 |
| 23 | 5,584 | 1.55 |

*Query:* `sum:fx_api.http_server_requests_seconds.count{env:prod,!uri:/actuator/prometheus,!uri:/health}.as_count().rollup(sum, 3600)` over `now-7d`, `raw_data: true`, bucketed by hour-of-day.

**How to read this:** a clean **2.4× diurnal swing**, trough at 00:00 UTC and peak at 08:00 UTC, with a broad plateau from 04:00 to 17:00 UTC. That plateau is the union of the corridors: 08:00 UTC is 13:30 IST and 12:00 GST (Gulf), and the shoulder to 17:00 UTC covers UK evening. The pattern is *user-driven*, not job-driven — the worker's load is flat.

**By day of week** (7-day sample, avg req/hr): Mon 13,399 · Tue 13,079 · Wed 7,835 · Thu 9,401 · Fri 10,116 · Sat 8,181 · Sun 8,410.

> ⚠️ **Caveat:** with only one observation per weekday, this is confounded by the ~2.6× growth trend — Monday and Tuesday are the *most recent* days in the sample. **Do not conclude "Mondays are busy" from this table.** A proper weekday profile needs a multi-week query with the trend removed. ❓ **Unverified:** month-end / payday spikes. Nothing in the 30-day series shows an obvious month-end step, but the growth trend would mask one.

### Per-endpoint volume (requests/day, 30-day average)

| Endpoint | Req/day | Share |
|---|---|---|
| `POST /admin/ia/v1/query` | **80,454.1** | 35.95% |
| `GET /health` | **48,212.3** | 21.54% |
| `GET /rate-intelligence/forex/rates-v2/{base}/{quote}` | **33,326.8** | 14.89% |
| `GET /rates/{baseCurrency}` | **24,751.6** | 11.06% |
| `GET /admin/rate-intelligence/alerts/config` | **13,800.6** | 6.17% |
| `GET /rate-intelligence` | **8,186.8** | 3.66% |
| `GET|PATCH /rate-intelligence/rate-alert` | **7,727.6** | 3.45% |
| `GET /rate-intelligence/rate-histogram` | **6,703.4** | 3.00% |
| `GET /admin/rates/{baseCurrency}` | **428.8** | 0.19% |
| `GET|POST /alert` | **139.0** | 0.06% |
| `POST /admin/fx-rates/get-and-sync` | **31.9** | 0.014% |
| `GET /admin/vance-fx-rates` | **14.6** | 0.007% |
| `PUT|DELETE /alert/{alert-id}` | **3.63** | 0.002% |
| `GET /admin/feature-flag/{featureName}` | **2.45** | 0.001% |
| `GET /admin/vance-rates/{currency}` | **1.26** | 0.001% |
| `POST /admin/feature-flag` | **0.29** | — |
| `POST /admin/v2/fx-rates/get-and-sync` | **0.21** | — |

*Query:* `sum:fx_api.http_server_requests_seconds.count{env:prod,!uri:/actuator/prometheus} by {uri}.as_count().rollup(sum, 86400)`, scalar avg over 30 days. Shares are against the **sum of this column (223,785/day)**, which slightly exceeds the 214,351/day headline figure because each row is independently averaged over the days on which that endpoint saw traffic — the sparse admin endpoints are averaged over fewer days.

**How to read this:** **63.7% of all traffic is machine-to-machine** (`/admin/ia/v1/query` + `/health` + `/admin/rate-intelligence/alerts/config`). Only ~40% is a phone. If you are optimising, `/admin/ia/v1/query` is where the time goes — and it costs one `SELECT *` on a 7-row table per call. Every `/v2` endpoint has **zero** traffic: the pair-aware API surface is built and deployed but not yet consumed.

### Other services

| Service | Signal | Value | Query |
|---|---|---|---|
| fx-worker-service | scheduled-job invocations/day | **29,129.9** | `sum:trace.scheduled.call.hits{service:fx-worker-service,env:prod}.as_count().rollup(sum,86400)` |
| fx-market-rate-service | HTTP requests/day | **14,407.4** | `sum:trace.servlet.request.hits{service:fx-market-rate-service,env:prod}.as_count().rollup(sum,86400)` |
| fx-api-service | APM hits/day | **236,133.5** | `sum:trace.servlet.request.hits{service:fx-api-service,env:prod}.as_count().rollup(sum,86400)` |

## 13.2 Latency profile

### Overall (APM, 30-day scalar average of the percentile series)

| Percentile | fx-api-service |
|---|---|
| p50 | **4.10 ms** |
| p95 | **27.46 ms** |
| p99 | **3.006 s** |

*Query:* `p50:trace.servlet.request{service:fx-api-service,env:prod}` (and p95, p99), scalar avg.

> 🔥 **Read that p99 again: 3.006 seconds** against a p95 of 27 ms. That is a 110× gap between p95 and p99 — the distribution has a very heavy tail. The `[prod] fx-api-service APM latency p95 > 100ms (sustained)` monitor watches p95 (currently 27 ms, comfortable) and **nothing watches p99**. Roughly 1 in 100 requests takes over a second. Given the per-endpoint maxima below, the tail is concentrated in `/rate-intelligence` (max 16.5 s), `/rate-intelligence/rate-histogram` (13.3 s) and `/admin/ia/v1/query` (7.5 s). *Suggested addition:* a p99 monitor, and per-endpoint p99 panels on the dashboard.

### Per-endpoint (APM percentiles, 7-day window, from retained spans)

| Resource | Sampled hits (7d) | p50 | p95 | p99 |
|---|---|---|---|---|
| `GET /rate-intelligence` | 4,250 | **49.16 ms** | **144.76 ms** | **263.77 ms** |
| `GET /rates/{baseCurrency}` | 9,541 | 13.67 ms | 18.45 ms | 30.42 ms |
| `POST /admin/ia/v1/query` | 5,410 | 6.39 ms | 12.62 ms | 15.41 ms |
| `GET /rate-intelligence/forex/rates-v2/{b}/{q}` | 6,951 | 3.80 ms | 7.35 ms | 16.04 ms |
| `GET /health` | 6,893 | 1.14 ms | 2.35 ms | 6.79 ms |

*Query:* `aggregate_spans` on `service:fx-api-service env:prod`, computes `COUNT(*)`, `P50/P95/P99(@duration)`, grouped by `resource_name`, `from: now-7d`.

### Per-endpoint mean latency (Prometheus, 30 days — exact, unsampled)

| Endpoint | Mean | Max observed |
|---|---|---|
| `GET /admin/rates/{baseCurrency}` | **2.33 ms** | 0.033 s |
| `GET /rate-intelligence/forex/rates-v2/{b}/{q}` | **3.51 ms** | 5.992 s |
| `GET|POST /alert` | **4.30 ms** | 0.133 s |
| `GET /admin/feature-flag/{featureName}` | **4.44 ms** | 0.023 s |
| `GET /admin/vance-fx-rates` | **5.69 ms** | 0.016 s |
| `GET /admin/vance-rates/{currency}` | **5.75 ms** | 0.017 s |
| `GET /rate-intelligence/rate-histogram` | **7.08 ms** | **13.259 s** |
| `POST /admin/ia/v1/query` | **9.83 ms** | **7.536 s** |
| `GET /rates/{baseCurrency}` | **14.25 ms** | 1.781 s |
| `GET /admin/rate-intelligence/alerts/config` | **14.58 ms** | 0.573 s |
| `GET|PATCH /rate-intelligence/rate-alert` | **15.56 ms** | 1.838 s |
| `PUT|DELETE /alert/{alert-id}` | **23.01 ms** | 0.149 s |
| `POST /admin/feature-flag` | **42.60 ms** | 0.044 s |
| `POST /admin/fx-rates/get-and-sync` | **44.52 ms** | 1.524 s |
| `GET /rate-intelligence` | **76.21 ms** | **16.500 s** |
| `POST /admin/v2/fx-rates/get-and-sync` | **145.52 ms** | 0.261 s |

*Queries:* mean = `sum:fx_api.http_server_requests_seconds.sum{env:prod,!uri:/actuator/prometheus,!uri:/health} by {uri}.as_count() / sum:fx_api.http_server_requests_seconds.count{…} by {uri}.as_count()`, scalar avg. Max = `max:fx_api.http_server_requests_seconds_max{env:prod,…} by {uri}`, scalar max.

**Slowest by total time consumed** (mean × volume/day): `/rate-intelligence` **624 s/day**, `/admin/ia/v1/query` **791 s/day**, `/rates/{base}` **353 s/day**, `/rate-intelligence/forex/rates-v2` **117 s/day**. So `/admin/ia/v1/query` consumes the most CPU-seconds despite being fast per call — pure volume.

### Downstream dependency latency (APM, 7 days, sampled spans)

| Call | Sampled hits | p50 | p95 | p99 |
|---|---|---|---|---|
| `GET /user-vault/admin/api/v1/user/by-external-id` | 20,152 | 7.06 ms | 13.40 ms | **38.67 ms** |
| `POST /goblin-service/admin/order/unified/query/single` | 4,250 | 19.20 ms | 79.44 ms | **191.54 ms** |
| `GET /prediction/api/v1/me/contests` | 4,251 | 11.88 ms | 46.29 ms | **93.23 ms** |
| `VanceFxRateRepository.findAll` | 8,540 | 4.64 ms | 10.12 ms | 12.87 ms |
| `VanceFxRateRepository.findByBaseCurrencyAndQuoteCurrency` | 21,826 | 1.58 ms | 3.17 ms | 4.28 ms |
| `RateAlertRepository.findFirstByUserIdAndAlertTypeAndArchivedFalse` | 9,551 | 1.64 ms | 2.60 ms | 3.65 ms |
| `RateIntelligenceAlertRepository.findAllByUserId` | 4,767 | 1.81 ms | 3.37 ms | 4.64 ms |
| `SimulatorEventConfigRepository.findAllByEnabledTrue…` | 4,250 | 2.00 ms | 3.37 ms | 5.34 ms |
| `FxRatesMemOneDayRepo.findFirst…TimeLessThanEqual…` | 6,951 | 0.34 ms | 0.85 ms | 2.87 ms |
| `FxRatesMemOneMonthRepo.findBy…TimeGreaterThanEqual` | 6,951 | 0.37 ms | 0.74 ms | 3.65 ms |
| `FxRatesMemOneYearRepo.findBy…OrderByTimeDesc` | 5,028 | 0.31 ms | 0.72 ms | 1.08 ms |
| `insert into fx_rate_one_day_mem …` | 23,462 | 0.026 ms | 0.175 ms | 0.318 ms |

**How to read this:** the H2 reads are all **sub-millisecond at p50** — the in-memory design is doing exactly its job. MySQL round trips are 1.6–4.6 ms. **Every millisecond above ~5 in this service comes from an HTTP call to another service.** goblin-service alone contributes ~192 ms at p99.

### Worker job durations

| Job | Mean | Max | Query (mean = sum/count ratio, max = `max:…_seconds_max{env:prod}`) |
|---|---|---|---|
| `fx.google.seed_rates` | **61.7 ms** | 7.070 s | `fx_worker.fx_google_seed_rates_seconds` |
| `fx.google.process_rates` | **193.9 ms** | 7.182 s | `fx_worker.fx_google_process_rates_seconds` |
| `fx.vance.update_rates` | **159.8 ms** | 7.150 s | `fx_worker.fx_vance_update_rates_seconds` |
| `fx.consumer.rates_event` (duration) | **194.2 ms** | 7.182 s | `fx_worker.fx_consumer_rates_event_duration_seconds` |
| `fx.worker.rate_logging_job` | **4.44 ms** | 2.175 s | `fx_worker.fx_worker_rate_logging_job_seconds` |
| `fx.worker.rate_intelligence_alert_job` | **41.2 ms** | 1.762 s | `fx_worker.fx_worker_rate_intelligence_alert_job_seconds` |
| `fx.alert.trigger_daily_v2` | **31.1 ms** | 2.427 s | `fx_worker.fx_alert_trigger_daily_v2_seconds` |
| `fx.market.fetch_and_store` | **3.103 s** | — | `fx_worker.fx_market_fetch_and_store_seconds` |
| `fx.worker.market_rate_job` | **3.103 s** | **21.626 s** | `fx_worker.fx_worker_market_rate_job_seconds` |
| `fx.worker.peak_rate_check_job` | **13.738 s** | **55.177 s** | `fx_worker.fx_worker_peak_rate_check_job_seconds` |
| `fx.worker.cleanup_expired_rates` | **830 ms** | — | `fx_worker.fx_worker_cleanup_expired_rates_seconds` |
| `worker.tick_history_backfill_worker` | **13.76 ms** | 89.05 ms | `fx_market_rate_service.worker_tick_history_backfill_worker_seconds` |

**How to read this:** the pipeline's three stages nest — `process_rates` (193.9 ms) contains `update_rates` (159.8 ms), and the consumer duration (194.2 ms) is `process_rates` plus deserialisation. So **the whole rate calculation costs ~194 ms and runs every 5 seconds: ~3.9% duty cycle.** Plenty of headroom. The two slow jobs (`market_rate_job` 3.1 s, `peak_rate_check_job` 13.7 s) run every 10 minutes and are both well inside their windows — for now.

### Outbound client latency (worker)

| Client | Mean | Max | Calls/day |
|---|---|---|---|
| Google Finance (`fx.client.google.byPair`) | **52.4 ms** | 7.061 s | 16,904.2 |
| XE.com (`fx.client.xe_com`) | **170.2 ms** | 2.789 s | 714 |
| OpenExchangeRates (`fx.client.open_exchange`) | **441.0 ms** | 10.253 s | 714 |
| Wise (`fx.client.wise`) | **76.1 ms** | — | 47.6 |

*Query pattern:* `sum:fx_worker.fx_client_<x>_duration_seconds.sum{env:prod}.as_count() / sum:fx_worker.fx_client_<x>_duration_seconds.count{env:prod}.as_count()`; max = `max:fx_worker.fx_client_<x>_duration_seconds_max{env:prod}`.

**How to read this:** Google — the free, unofficial endpoint we poll 16,904 times a day — is by far the **fastest and most reliable** of the four (52.4 ms mean, zero errors). OpenExchangeRates, which we pay for, is 8.4× slower and has the worst tail (10.25 s). The 7.06 s Google max is the same event as the 7.07 s `seed_rates` max — one bad minute in 30 days.

## 13.3 Error profile

| Signal | Value | Query |
|---|---|---|
| fx-api 200s/day | **213,170.5** | `sum:fx_api.http_server_requests_seconds.count{env:prod,!uri:/actuator/prometheus} by {status}.as_count().rollup(sum,86400)` |
| fx-api 400s/day | **38.43** | same |
| fx-api 500s/day | **0.33** | same |
| fx-api **5xx rate** | **0.00015%** | derived |
| fx-api **4xx rate** | **0.018%** | derived |
| fx-api APM errors/day | **1.5** | `sum:trace.servlet.request.errors{service:fx-api-service,env:prod}.as_count().rollup(sum,86400)` |
| fx-worker scheduled-call errors/day | **0** (no series) | `sum:trace.scheduled.call.errors{service:fx-worker-service,env:prod}.as_count().rollup(sum,86400)` |
| fx-api ERROR log events/day | **15.03** | `sum:fx_api.logback_events.count{env:prod,level:error}.as_count().rollup(sum,86400)` |
| fx-worker ERROR log events/day | **18.93** | `sum:fx_worker.logback_events.count{env:prod,level:error}…` |
| fx-market-rate ERROR log events/day | **1.93** | `sum:fx_market_rate_service.logback_events.count{env:prod,level:error}…` |
| Google Finance errors/day | **0** (no `outcome:error` series) | `sum:fx_worker.fx_client_google_bypair.count{env:prod,outcome:error}.as_count()…` |
| XE.com errors/day | **0** (no series) | `sum:fx_worker.fx_client_xe_com.count{env:prod,outcome:error}…` |
| OpenExchangeRates errors/day | **0** (no series) | `sum:fx_worker.fx_client_open_exchange.count{env:prod,outcome:error}…` |
| Tick parse failures/day | **0** | `sum:fx_market_rate_service.market_rate_parse_failures.count{env:prod}…` |
| Outbox write errors/day | **0** | `sum:fx_market_rate_service.market_rate_outbox_write_errors.count{env:prod}…` |
| DLQ messages sent/day | **0** | `sum:aws.sqs.number_of_messages_sent{queuename:fx-rates-consumer-prod-01-dlq.fifo}.as_count()…` |

**How to read this — and a caveat.** On paper this service has essentially no errors: one 5xx every three days, zero vendor failures in a month. **That number is partly real and partly an artefact of catch-log-continue.** The ~34 ERROR log lines/day across the three services are failures that never became HTTP 5xxs or metric increments: observer failures, mirror failures, alert-handler failures, Slack failures. **The gap between "0.33 HTTP 5xx/day" and "33.9 ERROR log lines/day" is the part of the failure surface that metrics cannot see.**

⚠️ **Not instrumented — timeouts and retries.** There is no counter for HTTP client timeouts, no retry counter (every `RestTemplate` is configured `retry-attempts: 0`), and no SQS receive-count metric. *Suggested addition:* a `MeterRegistry` counter in `ExternalApiRequestLoggingInterceptor` tagged `{client, outcome}`.

⚠️ **Not instrumented — no SLOs.** No Datadog SLO objects reference these services, so there is no error budget to report. *Suggested addition:* an availability SLO on `sum:trace.servlet.request.errors{service:fx-api-service} / hits` at 99.9%, and a latency SLO on `p95 < 100 ms` — both already have the underlying metrics.

## 13.4 Async / SQS profile

| Queue | Sent/day | Received/day | Backlog avg | Backlog max | Oldest-msg avg | Oldest-msg max | DLQ max |
|---|---|---|---|---|---|---|---|
| `fx-rates-consumer-prod-01.fifo` | **16,903.5** | 16,903.4 | **0.0005** | **13** | **0.0026 s** | **59 s** | **2** |
| `fx-sync-request-prod-01.fifo` | **32.07** | 32.03 | — | — | — | **0 s** | **0** |
| `eventbus-fx-service-v2-prod-01.fifo` | **33,867.9** | 33,867.9 | — | **1** | — | **1 s** | **0** |

*Queries:* `sum:aws.sqs.number_of_messages_{sent,received,deleted}{queuename:<q>}.as_count().rollup(sum,86400)`; `{avg,max}:aws.sqs.approximate_number_of_messages_visible{queuename:<q>}`; `{avg,max}:aws.sqs.approximate_age_of_oldest_message{queuename:<q>}`.

| Consumer | Msg/s avg | Processing p50/p99 |
|---|---|---|
| `fx-rates` | **0.196** | ⚠️ Not instrumented as percentiles — mean **194.2 ms**, max **7.182 s** |
| eventbus | **0.392** | ⚠️ Not instrumented — the handlers carry no `@Timed` |
| `fx-sync-request` | **0.0004** | ⚠️ Not instrumented as percentiles — `fx.consumer.sync_request` count only |

**How to read this:** sent = received = deleted on every queue means nothing is being lost or reprocessed. The maximum backlog ever seen on the busiest queue is 13 messages and it cleared within a minute. **These queues are not a capacity concern; they are a resilience mechanism.**

⚠️ **Not instrumented — visibility timeout, maxReceiveCount, batch size and redrive policy** are AWS-side settings not present in this repo or in any IaC in it. Get them from `aws sqs get-queue-attributes` and record them here. See [§21](#21-open-questions--needs-verification).

## 13.5 Scheduled-job profile

Full table in [§9.5](#95-scheduled-jobs--the-complete-inventory). Key reliability ratios (measured runs ÷ theoretical runs):

| Job | Theoretical/day | Measured/day | Achieved |
|---|---|---|---|
| Google poll (5 s) | 17,280 | 16,875.6 | **97.7%** |
| Rate-logging (5 s) | 17,280 | 16,729.7 | **96.8%** |
| Pipeline cycles (`update_rates`) | 17,280 | 16,903.8 | **97.8%** |
| Rate-intelligence publish (10 s) | 8,640 | 8,371.9 | **96.9%** |
| Backfill worker (30 s) | 2,880 | 2,858.6 | **99.3%** |
| Market-rate fetch (10 min) | 144 | 142.77 | **99.1%** |
| Peak check (10 min) | 144 | 139.57 | **96.9%** |
| Seed 10-min series | 144 | 139.57 | **96.9%** |
| Seed 2-hour series | 12 | 11.83 | **98.6%** |
| Daily average | 1 | 1 | 100% |
| Time-sensitive alerts | 1 | 1 | 100% |
| Cleanup (12 h) | 2 | 2 | 100% |

**How to read this:** the ~3% shortfall on the `fixedDelay` jobs is expected — `fixedDelay` measures from the *end* of the previous run, so each cycle costs `delay + duration`. For the 5-second poll: `5 s + 0.0617 s` → 17,068 theoretical, and the remaining ~1% is deploys and restarts. **Nothing here indicates a missed schedule.** A ratio dropping below ~90% would.

## 13.6 Datastore profile

| Signal | Value | Query |
|---|---|---|
| Mongo commands/day — worker | **261,095.9** | `sum:fx_worker.mongodb_driver_commands_seconds.count{env:prod}.as_count().rollup(sum,86400)` |
| Mongo commands/day — market-rate | **72,358.3** | `sum:fx_market_rate_service.mongodb_driver_commands_seconds.count{env:prod}…` |
| Mongo commands/day — api | **44,829.9** | `sum:fx_api.mongodb_driver_commands_seconds.count{env:prod}…` |
| HikariCP active connections — api, avg | **0.0015** | `avg:fx_api.hikaricp_connections_active{env:prod}` |
| HikariCP **pending** — api, max | **30** | `max:fx_api.hikaricp_connections_pending{env:prod}` |
| HikariCP active connections — worker, avg | **0.0015** | `avg:fx_worker.hikaricp_connections_active{env:prod}` |
| HikariCP **pending** — worker, max | **0** | `max:fx_worker.hikaricp_connections_pending{env:prod}` |
| Redis pool waiters — api, max | **0** | `max:fx_api.redis_pool_waiters{env:prod}` |
| Redis circuit-breaker state — api, max | **0** | `max:fx_api.redis_circuit_breaker_state{env:prod}` |

> 🔥 **Incident risk — 30 HikariCP threads waiting for a connection on fx-api.** The pool is sized `maximum-pool-size: 15`. A pending count of 30 means **twice the pool size was queued at once**. The `[P1] FX API Service — HikariCP Pending Connections` monitor fires at `avg(last_5m) >= 1`, so this event should have paged. Average active connections of 0.0015 means the pool is idle essentially all the time — so this was a **burst**, not sustained load. The most likely cause is api-server startup: `@PostConstruct initializeInMemoryForexRates` runs on **five strategies concurrently**, each paging Mongo 2000 rows at a time and doing bulk H2 inserts. The APM data supports it: **23,462 `insert into fx_rate_one_day_mem` spans in 7 days** on a table that only needs 120 rows.

⚠️ **Not instrumented** — no server-side database metrics at all: no Mongo CPU/IOPS/replica-lag/collection-size, no MySQL CPU/connections/slow-query log, no Redis memory/evictions/keyspace. Everything above is *client-side*. *Suggested addition:* enable the Datadog MongoDB, MySQL and Redis integrations. This is the single biggest observability gap in the service.

⚠️ **Not instrumented** — cache hit ratios, except the market-rate latest-tick cache, which reads **0.23 hits/day**.

## 13.7 Runtime & infrastructure profile

| Service | Pods (steady) | Pods (max) | Heap max | Heap used avg | Heap used max | CPU avg | CPU max | Threads avg | GC pause max |
|---|---|---|---|---|---|---|---|---|---|
| fx-api-service | **3** | **5** | **1 GiB** | **22.26%** | **27.40%** | **0.29%** | **100%** | **64.8** | **54 ms** |
| fx-worker-service | **1** | 1 | **512 MiB** | **41.31%** | **42.19%** | **0.16%** | **7.34%** | **72.6** | **95 ms** |
| fx-market-rate-service | **1** | 1 | **6 GiB** | **2.86%** | **9.70%** | **0.077%** | **100%** | — | **62 ms** |

*Queries:* pods = `count_nonzero(avg:fx_<svc>.jvm_threads_live_threads{env:prod} by {kube_pod_name,host})` over 7 days; heap % = `avg|max:fx_<svc>.jvm_memory_used_bytes{env:prod,area:heap} / …jvm_memory_max_bytes{env:prod,area:heap} * 100`; heap max bytes = `max:fx_<svc>.jvm_memory_max_bytes{env:prod,area:heap}`; CPU = `avg|max:fx_<svc>.process_cpu_usage{env:prod}`; GC = `max:fx_<svc>.jvm_gc_pause_seconds_max{env:prod}`.

| Signal | Value |
|---|---|
| fx-api longest pod uptime | **1,108,777.7 s = 12.83 days** |
| fx-api OOM kills / restarts | ⚠️ **Not instrumented** — no `kubernetes_state.container.restarts` or ECS task-stop metric is scoped to these services |

**How to read this:**

- **fx-api-service** runs 3 pods with ~22% of a 1 GiB heap and ~0.3% CPU. It is massively over-provisioned for its steady state — which is the right call for a service with a 2.6× monthly growth rate and a 110× p95→p99 latency gap. The `CPU max = 1.0` (100% of one core) is a momentary spike, almost certainly the startup H2 seed.
- **fx-worker-service** is the most constrained: **512 MiB heap running at 41–42%**. It is a single instance with no HA, and it is the component whose failure stops the product. It also has the longest GC pause (95 ms). If any job's working set grows (and the peak-rate aggregation's does), this is the first thing to hit a ceiling.
- **fx-market-rate-service** has a **6 GiB heap at 2.9%** — deliberately huge, because of the backfill OOM history documented in [§10.12](#1012-flow--the-lseg-tick-history-backfill). It looks wasteful; it is insurance.
- **12.8 days of continuous uptime** on the busiest api pod is a healthy signal: no crash loops, no OOM kills, no forced restarts in almost two weeks.

⚠️ **Not instrumented — autoscaling.** No HPA/target-tracking metric is visible. The pod count varying 3→5 correlates with deploys (rolling replacement), not load. ❓ **Unverified** whether any autoscaling is configured.

⚠️ **Not instrumented — cost.** No Cloud Cost Management data is tagged to these services.

## 13.8 Business metrics

| Signal | Value/day | Query |
|---|---|---|
| **Rate pipeline cycles** | **16,903.8** | `sum:fx_worker.fx_vance_update_rates_seconds.count{env:prod}.as_count().rollup(sum,86400)` |
| **Rate freshness, avg** | **2.578 s** | `avg:fx_worker.fx_vance_rate_freshness_seconds{env:prod}` |
| **Rate freshness, max** | **47.388 s** | `max:fx_worker.fx_vance_rate_freshness_seconds{env:prod}` |
| **Provider switches** | **66.13** | `sum:fx_worker.fx_vance_rate_source_switch.count{env:prod}.as_count().rollup(sum,86400)` |
| …→ `google_rates` (30d total) | **911** | `…by {to_provider}.as_count().rollup(sum,2592000)` |
| …→ `market_rates` (30d total) | **910** | same |
| Vance rate lookups (worker) | **37,611.2** | `sum:fx_worker.fx_vance_get_rate_bypair.count{env:prod}.as_count().rollup(sum,86400)` |
| Vance rate lookups (api) | **1.26** | `sum:fx_api.fx_vance_get_rate_bypair.count{env:prod}…` — split `aed/inr` 0.63, `gbp/inr` 0.63 |
| Forex searches (customer) | **24,763.8** | `sum:fx_api.fx_forex_search_rates_seconds.count{env:prod}…` |
| Forex searches (admin) | **428.9** | `sum:fx_api.fx_forex_search_rates_admin_seconds.count{env:prod}…` |
| Forex rate fetches (strategy) | **25,192.8** | `sum:fx_api.fx_forex_get_rates_seconds.count{env:prod}…` |
| **Alert creates** | **1.87** | `sum:fx_api.fx_alert_create_seconds.count{env:prod}…` |
| **Alert updates** | **3.30** | `sum:fx_api.fx_alert_update_seconds.count{env:prod}…` |
| **Alert deletes** | **0.45** | `sum:fx_api.fx_alert_delete_seconds.count{env:prod}…` |
| Legacy daily-alert cron invocations | **21,352.8** | `sum:fx_worker.fx_alert_trigger_daily_v2_seconds.count{env:prod}…` |
| Ticks received | **22,864** | `sum:fx_market_rate_service.market_rate_ticks_received.count{env:prod}…` |
| Ticks written | **14,589.9** | `…market_rate_ticks_written.count…` |
| Ticks deduped | **8,274.1** | `…market_rate_ticks_deduped.count…` |

**How to read this — the freshness gauge is the single most important business metric in this service.** `fx.vance.rate_freshness_seconds` is "seconds since the pipeline last published a rate". It averages **2.578 s** (consistent with a 5-second cycle sampled at random points) and peaked at **47.4 s** over 30 days. That 47-second peak is the longest the entire product went without a rate update in a month. The `[P1] FX Worker — Vance Rate Freshness (served rates stale)` monitor fires at `min(last_2m) > 60` — so the worst observed event came within 13 seconds of paging.

⚠️ **Not instrumented — the main state-machine distribution.** There is no metric answering "what fraction of pairs are currently on google vs market vs custom?" See [§19.3](#193-a-dashboard-documents-a-metric-that-does-not-exist).

⚠️ **Not instrumented — alert funnel.** No counter for alerts evaluated, matched, or notified. You can measure that a rate event was published (33,868/day) but not what happened to it. **The conversion funnel of the entire Rate Intelligence feature is invisible.** *Suggested addition:* counters `fx.alert.evaluated`, `fx.alert.matched`, `fx.alert.notified`, each tagged `{type, currency}`.

⚠️ **Not instrumented — value metrics.** No amount-processed, GMV or order-value metric. That belongs to goblin-service.

## 13.9 Full custom metric inventory

Every metric this service registers. **Datadog name** = the OpenMetrics namespace (`fx_api` / `fx_worker` / `fx_market_rate_service`) + the mangled Prometheus name.

### `@Timed` (Micrometer timers → `_seconds.{count,sum}` + `_seconds_max`)

| Metric | Emitted by | Module |
|---|---|---|
| `fx.alert.create` / `.update` / `.delete` / `.order_completed` | `AlertServiceImpl` | api |
| `fx.alert.trigger_daily_v2` | `AlertCronServiceV2.triggerDailyRateAlertsForCurrency` | worker |
| `fx.consumer.sync_request` | `FxSyncRequestConsumer.receive` | worker |
| `fx.forex.get_rates` | `ForexSearchServiceImpl.getForexRates` | api |
| `fx.forex.search_rates` / `.search_rates_v2` / `.search_rates_admin` / `.search_rates_admin_v2` | `ForexServiceImpl` | api |
| `fx.google.seed_rates` / `.process_rates` / `.sync_rates` | `GlobalForexRateServiceImpl` | worker |
| `fx.market.fetch_and_store` / `.fetch_for_controller` | `MarketRateServiceImpl` | worker/api |
| `fx.vance.update_rates` | `VanceFxRateServiceImpl.updateVanceFxRates` | worker |
| `fx.worker.alert_cron_v2.{aed,eur,gbp,usd}` | `AlertCronJobV2` | worker |
| `fx.worker.cleanup_expired_rates` | `GlobalForexRateWorkerJob` | worker |
| `fx.worker.market_rate_job` | `MarketRateWorkerJob` | worker |
| `fx.worker.peak_rate_check_job` / `.rate_intelligence_alert_job` / `.time_sensitive_alert_job` | `RateIntelligenceAlertJob` | worker |
| `fx.worker.rate_logging_job` | `RateLoggingJob` | worker |
| `fx.worker.seed_rates_x_minutes` / `.seed_rates_x_hours` / `.seed_daily_avg_rates` | `RecentFxRatesjob` | worker |
| `worker.tick_history_backfill_worker` | `BackfillWorker.tick` | market-rate |

### `@MeteredOperation` (count with an `outcome` tag + a duration timer)

| Metric | Emitted by |
|---|---|
| `fx.client.google.byPair` | `GoogleFxClientImpl.getExchangeRatesByPair` |
| `fx.client.xe_com` | `XeComClientImpl` |
| `fx.client.open_exchange` / `fx.client.open_exchange_convert` | `OpenExchangeRateClientImpl` |
| `fx.client.wise` | `WiseClient` |
| `fx.consumer.rates_event` | `FxRatesEventConsumer.receive` |
| `fx.cross_currency.get_rate` | `CrossCurrencyRateServiceImpl` |
| `fx.vance.get_rate.byPair` | `VanceFxRateServiceImpl.getVanceFxRate` (labels `base`, `quote`) |

### Direct registry (gauges and counters)

| Metric | Type | Tags | Emitted by | Live in prod? |
|---|---|---|---|---|
| `fx.vance.rate_freshness_seconds` | Gauge | — | `VanceFxRateServiceImpl.registerFreshnessGauge` | ✅ |
| `fx.vance.rate_source_switch` | Counter | `from_provider`, `to_provider`, `pair` | `VanceFxRateServiceImpl.handleEffectiveProviderSwitch` | ✅ |
| `redis.pool.active` / `.idle` / `.waiters` | Gauge | — | `JedisPoolMetricsConfig` | ✅ |
| `redis.circuit_breaker.state` | Gauge | — | `CacheCircuitBreakerMetricsConfig` | ✅ |
| `market_rate_ticks_received_total` / `_written_total` / `_deduped_total` | Counter | `source` | `IdempotentTickWriter` | ✅ |
| `market_rate_tick_lag` | Timer | — (**no `source` tag**) | `IdempotentTickWriter` | ✅ |
| `market_rate_outbox_write_errors_total` | Counter | — | `IdempotentTickWriter` | ✅ |
| `market_rate_parse_failures_total` | Counter | `source=lseg-rto` | `MarketRateMetrics` | ✅ |
| `market_rate_ws_reconnect_attempts_total` | Counter | — | `MarketRateMetrics` | ✅ |
| `market_rate_streamer_state` | Gauge | — | `MarketRateMetrics` | ✅ |
| `market_rate_disconnect_total` | Counter | `reason` | `MarketRateMetrics.disconnectCount` | ✅ |
| `market_rate_read_request_seconds` | Timer | endpoint, ric | `ReadApiMetrics` | ✅ |
| `market_rate_read_cache_hit_total` | Counter | — | `ReadApiMetrics` | ✅ |
| `market_rate_gap_count_total` | Counter | `ric` | `MarketRateMetrics.gapCount` | ❌ no series |
| `market_rate_gap_repull_count_total` | Counter | `ric`, `trigger` | `MarketRateMetrics.gapRepullCount` | ❌ no series |
| `mr_streamer_progress_rewinds_total` | Counter | `ric`, `reason` | `MarketRateMetrics.progressRewinds` | ❌ no series |
| `market_rate_ric_reload_changes_total` | Counter | `list`, `action` | `MarketRateMetrics.ricReloadChanges` | ❌ no series |
| `market_rate_lock_held_seconds` | Gauge | `holder` | `MarketRateMetrics.registerLockHeldGauge` | ❌ HA disabled |
| `worker.tick.history.backfill.chunks.attempted` | Counter | — | `WorkerTickHistoryMetrics` | ❌ no series |
| `worker.tick.history.backfill.ticks.written` | Counter | — | same | ❌ no series |
| `worker.tick.history.backfill.chunk.duration` | Timer | — | same | ❌ no series |
| `worker.tick.history.backfill.md5.mismatches` | Counter | — | same | ❌ no series |
| `worker.tick.history.backfill.admin.rewinds` | Counter | — | same | ❌ no series |

**The ❌ rows are lazily registered** — Micrometer only creates the meter on first increment, so "no series" means "this code path has not executed in 30 days", not "broken". For the gap/rewind/reload counters that is *good news* (no gaps, no RIC-list edits). For the backfill counters it means the backfill has been idle.

### Framework metrics (auto-registered, per service namespace)

`http_server_requests_seconds` (tags: `uri`, `method`, `status`, `outcome`, `exception`, `error`, `app_platform`), `jvm_memory_*`, `jvm_gc_*`, `jvm_threads_*`, `jvm_buffer_*`, `jvm_classes_*`, `process_cpu_usage`, `system_cpu_usage`, `system_load_average_1m`, `process_uptime_seconds`, `process_files_*`, `disk_*_bytes`, `hikaricp_connections*`, `jdbc_connections_*`, `mongodb_driver_pool_*`, `mongodb_driver_commands_seconds`, `spring_data_repository_invocations_seconds`, `tomcat_sessions_*`, `executor_*`, `logback_events`.

## 13.10 Dashboards

| Dashboard | ID | What it's for |
|---|---|---|
| [FX API Service — Application Performance](https://app.datadoghq.eu/dashboard/94c-3vd-gpd/fx-api-service---application-performance) | `94c-3vd-gpd` | Four Golden Signals for api-server: forex lookups, alert CRUD, HTTP traffic. Sources: `@Timed` + Spring auto-instrumentation. |
| [FX Worker Service — Application Performance](https://app.datadoghq.eu/dashboard/e94-xn2-8x8/fx-worker-service---application-performance) | `e94-xn2-8x8` | Four Golden Signals for the worker: scheduled jobs, SQS consumers, provider health. Sources: `@MeteredOperation` + `@Timed`. |
| [fx-service — Performance Dashboard](https://app.datadoghq.eu/dashboard/njh-sxu-jvb/fx-service---performance-dashboard) | `njh-sxu-jvb` | Four Golden Signals built purely on Spring Boot Actuator metrics. |
| [FX Worker — Rate Source Switching (Business Observability)](https://app.datadoghq.eu/dashboard/jh7-57m-5qw/fx-worker---rate-source-switching-business-observability) | `jh7-57m-5qw` | How often the effective provider switches, between what, for which pairs. **Observability, not alerting.** ⚠️ Its description references `fx.vance.effective_provider`, which does not exist — see [§19.3](#193-a-dashboard-documents-a-metric-that-does-not-exist). |

JSON exports of the first two are checked in at the repo root (`fx-api-dashboard.json`, `fx-worker-dashboard.json`).

**No dashboard exists for fx-market-rate-service.** Its metrics are all present in Datadog; nothing renders them. *Suggested addition:* a dashboard covering `market_rate_streamer_state`, ticks received/written/deduped, tick lag, disconnects, reconnects, and backfill progress.

## 13.11 Monitors and alerts

36 monitors reference these services. **Every P0/P1 monitor pages `pagerduty-vance-core-prod-london-01-fx-api-service` and posts to `slack-core-ex-prod-alerts-p0`**; the anomaly monitors post only to `slack-anomaly-alerts`. All hand-written monitors carry `team:platform`.

### P0 — page immediately

| Monitor | Condition | What it means | What to do |
|---|---|---|---|
| **[P0] FX API — GET /rates/{baseCurrency} Error Rate > 2%** (`103658363`) | `avg(last_5m): 5xx/total on uri:/rates/* ≥ 2%` | The customer-facing rate chart is failing. Baseline is 0.00015% — this is 13,000× normal. | Check user-service health first (it is the only synchronous dependency of this endpoint), then H2 seed state on the pods, then MySQL. [§10.4](#104-flow--the-rate-chart-get-ratesbasecurrency) |
| **[P0] FX API Service — JVM Heap Memory Critical (> 90%)** (`103658372`) | `avg(last_10m): heap used/max ≥ 90%` | An api pod is about to OOM. Baseline is 22%. | Check whether a pod is mid-H2-seed. Restart the pod. If it recurs, raise the 1 GiB heap or investigate a leak. |
| **[P0] FX Worker — Google Finance Provider Failure Rate > 25%** (`103658368`) | `sum(last_5m): outcome:error/total ≥ 25%` | Google Finance is failing. **The primary rate source is down.** | The pipeline will fall back to MARKET_RATES for pairs that have one, after the staleness threshold. Verify vendor rates are fresh (`GET /admin/market-rates/v2`). Consider pinning custom rates. [§14](#14-failure-modes--resilience) |
| **[P0] FX Worker — Google Rate Seed Job Stopped (Pipeline Frozen)** (`112619925`) | `sum(last_2m): fx_google_seed_rates count < 1` | **The heartbeat has stopped.** No rate updates at all. | Is the worker running? Is `WORKER_SCHEDULING=true`? Check the worker pod, then the scheduler thread. This is the most serious alert in the service. [§15.4](#154-alert-response-guide) |
| **[P0] FX Worker — Market Rate Fetch Job Stopped** (`112620597`) | `sum(last_20m): fx_worker_market_rate_job count < 1` | No paid-vendor rates are being fetched. | Check `market-rates.cron-enabled` (if false the bean doesn't exist), then XE/OXR reachability. Google keeps serving; you lose the cross-check. |
| **[P0] FX Worker — fx-rates Consumer DLQ Has Messages** (`112632851`) | `min(last_10m): dlq visible ≥ 5` | Rate messages are failing repeatedly. | Inspect the DLQ body (it is logged at ERROR on failure). Fix, then redrive. [§15.7](#157-draining-the-fx-rates-dlq) |
| **[P0] FX Worker — fx-rates Consumer Queue Backlog** (`112630984`) | `avg(last_5m): oldest-message age > 300 s` | The consumer is not keeping up or is stuck. Baseline max is 59 s. | Check worker health and `fx.consumer.rates_event` duration. One poller — a slow Mongo/MySQL will back this up. |
| **[P0] FX Worker Service — Scheduled Job Throughput Dropped to Zero** (`112367901`) | `sum(last_10m): trace.scheduled.call.hits < 1` | The worker has stopped doing anything. | Same triage as "Pipeline Frozen". |

### P1 — investigate promptly

| Monitor | Condition | What it means / what to do |
|---|---|---|
| **[P1] FX API Service — Overall HTTP Error Rate > 2%** (`103658371`) | 5xx/total ≥ 2%, excluding `/health` and `/actuator/prometheus` | Something broad is failing. Break down by `uri`. |
| **[P1] FX API — POST /alert 5xx** (`103658365`) / **PUT /alert/{id} 5xx** (`103658366`) / **GET /alert 5xx** (`112636836`) / **GET /admin/rates/{base} 5xx** (`103658367`) | `sum(last_10m) ≥ 3` | Endpoint-specific 5xxs. At ~139 alert calls/day, 3 in 10 minutes is a genuine spike. |
| **[P1] FX API / FX Worker — Redis Cache Circuit Breaker Open** (`112810008`, `112810081`) | `max(last_5m): redis_circuit_breaker_state ≥ 1` | Redis writes are failing. **The pipeline keeps running but downstream consumers see a stale rate after 60 s.** Check ElastiCache. Highest business impact of any P1. |
| **[P1] FX API / FX Worker — Redis Connection Pool Saturated** (`112810293`, `112810328`) | `avg(last_5m): redis_pool_waiters ≥ 1` | Threads queuing for a Jedis connection. Baseline 0. Pool is max-active 50. |
| **[P1] FX API / FX Worker Service — HikariCP Pending Connections** (`103658376`, `103658377`) | `avg(last_5m): hikaricp_connections_pending ≥ 1` | Threads queuing for a JDBC connection (pool 15). **Has been observed at 30 on api-server.** |
| **[P1] FX API / FX Worker Service — JVM Heap Critical > 90%** (`103658372` is P0 for api; `103658373` is P1 for worker) | heap ≥ 90% | Worker heap is 512 MiB at 41% baseline — less headroom than it looks. |
| **[P1] FX Worker — Vance Rate Freshness (served rates stale)** (`112994106`) | `min(last_2m): fx_vance_rate_freshness_seconds > 60` | **The best single indicator of "is the product working".** Baseline avg 2.6 s, max 47.4 s. Firing means no rate has been published for a minute. |
| **[P1] FX Worker — Market Rate Job Duration > 60s** (`103658381`) | `avg(last_5m): max duration ≥ 60 s` | Baseline mean 3.1 s, max 21.6 s. Firing means a vendor is very slow. |
| **[P1] FX Worker — XE.com / OpenExchangeRates Provider Failures** (`103658369`, `103658370`) | `sum(last_30m): outcome:error ≥ 2` | Vendor failures. ⚠️ No `outcome:error` series exists today — verify the no-data behaviour. |
| **[P1] FX Worker — fx-rates Consumer Error Rate** (`112805657`) | `sum(last_10m): outcome:error/total ≥ 5%` | Rate messages are failing. Precedes the DLQ alert. |
| **[DEPRECATED][P1] FX API — GET /alert Error Rate > 2%** (`103658364`) | status **No Data** | Superseded by `112636836`. **Delete it** — a permanently-no-data monitor trains people to ignore alerts. |

### Terraform-managed APM monitors (`layer:datadog-apm-ecs`, `managed_by:terraform`)

| Monitor | Condition |
|---|---|
| `[prod] fx-api-service APM error rate > 1% (min 5 errors)` (`106802515`) | `errors / clamp_min(hits, 500) * 100 > 1`, by `platform` |
| `[prod] fx-api-service APM latency p95 > 100ms (sustained)` (`106802514`) | `min(last_15m): p95 > 0.1` by `platform` |
| `[prod] fx-api-service APM throughput dropped to zero` (`111941529`) | `sum(last_10m): hits < 1` by `platform` |
| `[prod] fx-worker-service APM error rate > 1%` (`106804343`) | on `trace.scheduled.call.*` |

### Anomaly monitors (`layer:dd-anomaly-slack`, `managed_by:manual-script`, → `slack-anomaly-alerts`)

Six monitors, all `anomalies(…, 'agile', 3, alert_window='last_15m', interval=60, count_default_zero='true', seasonality='weekly')`:

| Service | Traffic anomaly (direction=below) | Error-rate anomaly (direction=above) |
|---|---|---|
| fx-api-service | `116487465` | `116492061` |
| fx-worker-service | `116487477` | `116492072` |
| fx-market-rate-service | `116487469` | `116492068` |

> ⚠️ **Gotcha:** the fx-worker-service **error-rate** anomaly monitor queries `trace.servlet.request.*`, but the worker's only HTTP surface is `/health` and `/actuator/*`. Its real work shows up under `trace.scheduled.call.*`. This monitor is watching the wrong signal.

> ⚠️ **Gotcha:** the traffic-anomaly monitors use `seasonality='weekly'` against a service whose traffic **grew 2.6× in 30 days**. Expect false positives from the trend, especially on the `below` direction after a growth step.

**Monitor coverage gaps** — no monitor exists for: the eventbus queue or its DLQ; the fx-sync-request queue; the market-rate streamer state (`market_rate_streamer_state != 4`); tick ingestion stopping; tick lag; backfill stuck rows; alert delivery; p99 latency; MySQL/Mongo/Redis server-side health.

## 13.12 What a normal Tuesday looks like

From 00:00 UTC the API is at its quietest — about **5,500 requests an hour**, 1.5 per second, three pods each using a fifth of their heap and essentially no CPU. The worker is doing exactly what it does at every other hour: polling Google every five seconds (**~61 ms per poll**), pushing a message onto SQS, picking it back up, recomputing three currency pairs (**~194 ms**) and publishing. Freshness sits at **2.6 seconds**. The market-rate service is idle between snapshot polls; once a minute it wakes, pulls a full image of sixteen instruments, writes about ten of them and dedupes the rest.

From 03:00 traffic climbs steadily as India wakes up, and by **08:00 UTC** it peaks at **13,139 requests an hour** — 3.65 per second. `/admin/ia/v1/query` is doing roughly one call a second on its own. p50 latency stays around 4 ms, p95 around 27 ms. Nothing scales; nothing needs to.

Through the day: two vendor fetches an hour (**3.1 s each**), six peak-rate checks an hour (**13.7 s each**), 360 rate-intelligence event publishes an hour onto the eventbus, and 720 rate-logging polls that almost always find nothing due. Around 11:55 UTC the daily-average job runs once. At 03:30 UTC the time-sensitive alert sweep runs once.

Over the whole day: **~214,000 HTTP requests, 16,900 pipeline cycles, 66 provider switches (each with a Slack message), 33,868 eventbus events, 14,590 ticks written, 8,274 deduped, 2 alert creations, 3 alert updates, one 4xx every 37 minutes, and one 5xx every three days.** Every SQS queue sits empty. No circuit breaker opens. No pod restarts.

## 13.13 What an incident looks like

**"The rate is frozen."** `fx.vance.rate_freshness_seconds` climbs past 60 and keeps climbing — the P1 freshness monitor fires, then `[P0] Google Rate Seed Job Stopped` at the 2-minute mark. `fx_google_seed_rates` count goes to zero. Within 60 seconds the Redis keys expire and every downstream consumer loses the rate. HTTP traffic on fx-api looks **normal** — the API is happily serving a stale `vance_fx_rate` row. **The absence of a metric, not a spike, is the signal.**

**"Google is down."** `fx.client.google.byPair{outcome:error}` — a series that has never existed — appears and climbs. `[P0] Google Finance Provider Failure Rate > 25%` fires. `global_forex_rate` stops receiving rows. For the first 15 minutes nothing changes for the customer: the calculator keeps the last Vance rate because `vance_rates_staleness_threshold` has not been breached. Then, pair by pair, `effective_provider` flips to `market_rates` and `#fx-rate-alerts` fills with switch messages. `fx.vance.rate_source_switch{to_provider:market_rates}` spikes. **The product keeps working, on the vendor rate.**

**"Redis is down."** `redis_circuit_breaker_state` goes to 1; both Redis P1 monitors fire. The pipeline itself is unaffected — MySQL and Mongo keep updating, freshness stays at 2.6 s, no 5xxs on fx-api. But `GLOBAL_:vance_fx_rates_v3` expires after 60 seconds and **goblin-service and every other Redis consumer lose the rate**. This is the failure mode where **fx-service's own dashboards look green while the product is broken.** Watch `redis.circuit_breaker.state`, not the golden signals.

**"A pod is thrashing on startup."** `hikaricp_connections_pending` jumps to 30 (observed), the P1 fires, `insert into fx_rate_*_mem` spans flood APM, `process_cpu_usage` hits 1.0 on one pod, and `/rates/{base}` starts returning `data: []` with the WARN `"Empty forex rates search result"` from that pod while the other two are fine. **Symptoms are per-pod and transient.** Check `kube_pod_name` / `host` before concluding the service is broken.

**"The peak-rate job is eating the worker."** `fx.worker.peak_rate_check_job` mean creeps from 13.7 s toward 600 s. No monitor covers it. The first visible symptom is worker heap climbing past 42% and GC pauses lengthening, then the 10-minute job overlapping itself. **Nothing alerts on this today.**

## 13.14 Performance & Metrics — changes since 2026-09-01

Added 2026-12-21. Compares `7ce5b9cf` (first edition) with `master` @ `cbefcae0`.

| Change | Value | Status | Source |
|---|---|---|---|
| Hikari pool eviction on Aurora failover | On a `DB_FAILOVER` event (Redis channel `rds-cluster-events`) with a matching `cluster_id`, the primary pool is evicted at once, then after 15 s and 30 s. The subscriber retries every 5000 ms, so startup does not need Redis. **Off by default** (`DB_FAILOVER_ENABLED:false`). api-server and worker only | Confirmed (15 s / 30 s timing is in java-commons) | `f3de8bc6`; `shared-library/.../config/db/DbFailoverConfig.java`; `app.db-failover.*` |
| New HTTP budgets | `GOBLIN_RATE_PAGE`: 1 s socket, 1 s connection-request, 1 s response, pool 100/100, 0 retries. `REWARDS_SERVICE`: 1 s / 1 s / 1 s, pool 20/20, 0 retries | Confirmed | api-server `application.yaml` `rest-template.rest-templates.*` |
| New Redis caches | `FxService_UserCountry` 1440 min, `FxService_ReferralLink` 1440 min, `FxService_RatePageRate` 3 s. They keep the 10 s rate-page poll off MySQL and user-service | Confirmed | api-server `application.yaml` `caches.cache-list`; `RatePageLookups.java` |
| MoEngage back-pressure | Alert paths stop at the first queue rejection and stamp only sent alerts | Confirmed. The queue size (1,000 events, one drain thread) is only in the commit message | `eea0f3a2`; `RateAlertSender.java:76-113` |
| Target-alert DB load | Up to 3 Mongo queries per rate event (was 1). No covering index | Confirmed in code. Load impact inferred | `TargetRateAlertService.java:37-82` |
| Peak aggregation | `$max(rate)` over 30 days, not a 7-day `$cond`. The `$match` still scans 30 days of `forex_rate` | Confirmed | `44f0f4e7`; `HistoricalForexRateAggregateRepo.getPeakRateStats` |
| Datadog agent removed | No agent, no profiler, JRE base image. Lower CPU and allocation overhead is likely | Removal confirmed. Overhead effect inferred | `5d47e0e3`, `bd9c8224` |
| New metrics | Gauge `fx.vance.rate` → `fx_vance_rate{base,quote,source}`. Timer `fx.worker.daily_rate_alert_job` | Confirmed | `4e5a32a9`, `da7f4c1f`; `FxRateGaugeObserver.java`; `RateIntelligenceAlertJob.java:51` |
| Alert funnel data | `rate_alert_events` rows make target and daily alert volume measurable | Confirmed | `RateAlertSender.java`, `RateAlertEvent.java` |
| Load-test target (unchanged, not in the first edition) | 1000 rps on `/v1/ticks/latest` for 5 min, p95 < 50 ms, errors < 0.1%. This is a **goal, not a result** | Confirmed | `market-rate-service/src/test/gatling/simulations/TickReadLoadSimulation.scala` |
| Monitors and dashboards as code | `alerts/fx-service/monitors.json` (25 Datadog monitors) and the two dashboard JSONs are unchanged since 2026-07-28. They may now show No Data | Confirmed (no data inferred) | `git log -- alerts/` |
| New LSEG RIC | `INRAED=R` in the default RIC list (now 17) and the read allow-list. Backfill window `PT6H`, "volume not yet measured" | Confirmed | `a44bc448`; `market-rate-service/src/main/resources/application.yaml` |

**Not found in repo (fill in by hand):** every §13 figure on the current platform (QPS, p50/p95/p99, error rates, job run counts, Hikari pending connections, heap and pod counts). QPS and latency for `/rate-intelligence/v2`, `/v2/live`, `PATCH /v2/rate-alert`, the goblin rate-page calls and the rewards-service calls (the new clients have no `@MeteredOperation`). Daily alert volume for target, daily and peak alerts. `rate_alert_events` growth and size. `INRAED=R` tick volume. Load-test results.

---

# 14. Failure modes & resilience

## 14.1 Failure matrix

| # | What fails | Blast radius | How it manifests to the user | How you detect it | Mitigation | Auto? |
|---|---|---|---|---|---|---|
| 1 | **Google Finance unreachable** | Rate freshness | Nothing for ~15 min, then the rate switches to the vendor value | `[P0] Google Finance Provider Failure Rate > 25%`; `fx_google_seed_rates` count falls; ERROR `"Exception occurred in seedForexRates"` | Calculator falls back to MARKET_RATES once `vance_rates_staleness_threshold` (15 min) is breached, per pair. Pairs without a vendor rate keep the last stored value indefinitely. | **Yes**, per pair, after 15 min |
| 2 | **Google returns wrong/spiked data** | Published rate | A visibly wrong rate | Nothing alerts on rate *value*. Slack `#fx-rate-alerts` if the deviation triggers a provider switch. | Peak normalisation absorbs upward spikes >0.5%; deviation bounds switch to the vendor rate | Partly — **downward spikes are not smoothed** |
| 3 | **XE.com or OXR fails** | Cross-check only | None | `[P1] … Provider Failures` (⚠️ no `outcome:error` series exists — verify no-data config) | `fetchAllProviders` catches per provider; the other continues | **Yes** |
| 4 | **Both vendors fail** | Cross-check gone | None immediately; if Google also fails, no fallback exists | `MarketRateProviderException("All providers failed")` logged; `[P0] Market Rate Fetch Job Stopped` after 20 min | None. Google alone. | No |
| 5 | **SQS unavailable** | None | None | ERROR `"Error while publishing fx rates event. fallback to direct consumption."` | `publishFxRatesEventOrFallBack` processes inline in the cron thread | **Yes** |
| 6 | **SQS + inline both fail** | Pipeline stops | Rate freezes, Redis expires in 60 s | Slack `PANIC:` in `#fx-rate-alerts`; freshness monitor at 60 s | None | No |
| 7 | **Poison message on fx-rates** | One cycle lost per redelivery | None (next cycle repairs) | `[P1] fx-rates Consumer Error Rate`, then `[P0] DLQ Has Messages` at ≥5 | SQS redelivery → DLQ. Body logged at ERROR. | Partly |
| 8 | **Redis down / circuit open** | 🔥 **Every Redis consumer loses the rate after 60 s** | goblin-service and others see a missing rate. fx-api itself looks healthy. | `[P1] Redis Cache Circuit Breaker Open`; `redis.circuit_breaker.state ≥ 1` | Circuit breaker keeps the pipeline running; MySQL and Mongo stay current | Pipeline yes, **consumers no** |
| 9 | **MySQL down** | Total | Rate reads and writes fail; feature flags fall back to code defaults after the 10-min cache expires | HikariCP metrics, 5xx spike, `[P0] GET /rates 2%` | None | No |
| 10 | **MySQL slow / pool exhausted** | Latency, then errors | Slow then failing requests | `[P1] HikariCP Pending Connections ≥ 1` — **observed at 30** | Pool 15, 30 s connect timeout | No |
| 10a | **Aurora failover** (🔄 handler added 2026-12-15) | The pool may hold dead connections after the writer moves (inferred) | Errors until the connections are replaced (inferred) | — | `DbFailoverConfig` evicts the Hikari pool on a `DB_FAILOVER` event on Redis channel `rds-cluster-events`: at once, after 15 s and after 30 s. **Off by default** (`DB_FAILOVER_ENABLED=false`). api-server and worker only | Only when enabled |
| 11 | **MongoDB down** | History, alerts, ticks | Charts empty after a pod restart; alerts stop; ticks stop | Mongo driver metrics; `"Empty forex rates search result"` WARNs | Rate calculation survives (MySQL + Redis); H2 keeps serving until the pod restarts | Partly |
| 12 | **user-service down** | 🔥 `/rates/{base}`, `/rate-intelligence`, `/rate-intelligence/rate-alert` all fail | Blank FX screen | 5xx on those URIs; user-vault span errors | **None.** Hard dependency. | No |
| 13 | **goblin-service slow** | `/rate-intelligence` latency | Slow Rate Intelligence screen, up to 15 s | p99 on `/rate-intelligence`; goblin span p99 | ⚠️ **No dedicated timeout budget** — shared 15 s default | No |
| 14 | **prediction-service down/slow** | Prediction widget | Widget hidden | WARN from `PredictionServiceClient` | Dedicated 3 s budget; degrade to null | **Yes** |
| 15 | **MoEngage down** | Alerts | Notifications never arrive. **Silent.** | ⚠️ **Nothing** | ❓ Unverified — owned by `monitoring-commons` | ❓ |
| 16 | **Slack down** | Operator visibility | None | ❌ Nothing — `SlackClient` failures are swallowed | Dedicated executor keeps it off the main pool | n/a |
| 17 | **LSEG WS disconnects** | Tick recording | None (ticks don't feed the customer rate) | `market_rate_disconnect_total`; `market_rate_streamer_state` leaves 4 | Exponential backoff 1 s → 60 s; on reconnect a gap-rewind fires | **Yes** |
| 18 | **LSEG DataScope fails / quota** | Backfill only | None | `consecutiveFailures` on `backfill_progress`; `BackfillAlertSink.onProgressStuck` at 5 | Retry with jitter, max 5, cap PT5M | **Yes** |
| 19 | **market-rate-service scaled to 2** | 🔥 Duplicate ticks, doubled LSEG quota | None visible | ⚠️ **Nothing** — dedup hides it in the data | `ha.enabled=false` means **no lease is held**. The config comment is the only guard. | **No** |
| 20 | **Backfill chunk too large** | 🔥 Pod OOM | None | Pod restart | Per-RIC `bulk-window-overrides`; heap raised to 6 GiB with `MaxRAMPercentage=75` | Partly |
| 21 | **Worker pod dies** | 🔥 **Everything the worker does stops** | Rate freezes; Redis expires in 60 s | `[P0] Scheduled Job Throughput Dropped to Zero`; `[P0] Pipeline Frozen` | **Single instance, no HA.** ECS/K8s restarts it; the 5-min rolling window rebuilds from `global_forex_rate`. | Restart only |
| 22 | **Worker deployed without `WORKER_SCHEDULING=true`** | 🔥 Worker boots healthy and does nothing | Rate freezes | `[P0] Pipeline Frozen` after 2 min | None — `scheduling.enabled` defaults to **false** | No |
| 23 | **Malformed `fx_pair_registry` flag** | 🔥 api-server **and** worker fail to start | Progressive outage as pods roll | `IllegalStateException` at `@PostConstruct`; pods crash-loop | `validateRegistry()` fails fast — which is the failure | No |
| 24 | **`market_rate_ticks` collection missing/wrong** | market-rate-service won't boot | None (customer rate unaffected) | `MarketRateMongoConfig.verifyCollections()` refuses to start | Run `documents/mongo/market_rate_ticks_provision.js` | No |
| 25 | **RIC list edit drops instruments** | Tick gap for those RICs | None | `market_rate_ric_reload_changes_total{action:rejected_removal}` | `RicListGuard` **rejects** shrinkage unless the allow flag is set | **Yes** |
| 26 | **Thundering herd on api restart** | Latency spike, DB pressure | Slow/empty charts on the restarting pod | `hikaricp_connections_pending` (observed 30); `process_cpu_usage = 1.0` | None — five strategies seed concurrently | No |
| 27 | **Deploy-time gap** | Brief pipeline pause | ≤ a few seconds of stale rate | Reliability ratios (~97%) | ECS rolling replacement | **Yes** |

## 14.2 Degradation ladder

```mermaid
flowchart TD
    OK["HEALTHY<br/>Google → normalised → published, freshness ~2.6s"]
    OK -->|Google deviates| DEG1["DEGRADED-1: serving the vendor rate<br/>Slack switch alert. No user impact."]
    OK -->|Google absent < 15 min| DEG2["DEGRADED-2: serving the LAST rate<br/>Freshness climbing. No user impact yet."]
    DEG2 -->|"> vance_rates_staleness_threshold"| DEG1
    DEG2 -->|no vendor rate for the pair| DEG3["DEGRADED-3: rate frozen indefinitely<br/>Freshness monitor fires at 60s"]
    OK -->|Redis circuit opens| DEG4["DEGRADED-4: fx-service healthy,<br/>DOWNSTREAM CONSUMERS BLIND after 60s"]
    OK -->|worker dies| DOWN1["DOWN: no publishing at all<br/>Redis expires in 60s"]
    OK -->|MySQL down| DOWN2["DOWN: cannot read or write the rate"]
    OK -->|user-service down| DOWN3["PARTIAL: /rates and /rate-intelligence fail;<br/>/forex/rates-v2 and Redis consumers unaffected"]
    DEG1 --> OK
    DEG2 --> OK
    DEG3 -->|"operator pins a custom rate"| DEG5["MANUAL: serving custom_rates"]
    DEG4 --> OK
```

**What to look at:** DEGRADED-4 is the dangerous one. Every fx-service golden signal stays green — no 5xx, freshness fine, jobs running — while the actual product is broken because everyone reads the rate from Redis. **`redis.circuit_breaker.state` is the metric that distinguishes "we are fine" from "we are fine and nobody else is".**

## 14.3 Bulkheads

| Bulkhead | What it isolates |
|---|---|
| Three separate deployables | API traffic cannot starve the pipeline; the LSEG streamer cannot affect either |
| Dedicated `global-fx-rates-cron` pool (size 1, `AbortPolicy`) | The 5-second poll cannot be delayed by other scheduled jobs |
| Dedicated `slack` executor (core 3 / max 10) | Slack latency cannot consume the default async pool |
| Per-observer try/catch | One failing publication target cannot stop the others |
| Per-provider try/catch in `fetchAllProviders` | One vendor cannot stop the other |
| Per-message try/catch in consumers | One bad message cannot stop a batch — though it does trigger redelivery of the batch |
| Dedicated `PREDICTION_SERVICE` RestTemplate (2 s/3 s, pool 20) | A slow prediction-service cannot hold a Tomcat thread for 15 s |
| Redis circuit breaker | Redis failure cannot stall the pipeline |
| `MongoLeaseLock` on the backfill | Only one pod runs a chunk at a time |

**Missing bulkheads:** no per-client budget for goblin-service or user-service; no breaker on any database; no bulkhead between the five H2 seed strategies at startup.

---

# 15. Operations & runbook

*Written to be usable at 3am. Every command is copy-pasteable; substitute `<…>` placeholders.*

## 15.1 Deploy

> 🔄 **Updated 2026-12-21:** the ECS deploy described below is gone. `4d89ff75` (on `master` 2026-12-14) deleted `deploy-fx-{api,worker,market-rate}-prod.yml`. Prod now deploys through `deploy-fx-api-service-eks-prod-london.yml`, `deploy-fx-worker-service-eks-prod-london.yml` and `deploy-fx-market-rate-service-eks-prod-london.yml`. Each calls `Vance-Club/shared-lib/.github/workflows/build.yaml@main` with `environment: prod`, `aws_region: eu-west-2`, `java_version: "21"` and `gradle_profile: prod`. They run on every push to `master` with no path filter, and `workflow_dispatch` has no inputs. The `-x test` flag, the `triggered_by_user` input and the two fx-api deploy paths below no longer exist. Whether shared-lib runs tests, and how EKS rolls back, is defined outside this repo.

### What's happening (plain English)

Pushing to `master` builds a container, pushes it to ECR and tells ECS to replace the running tasks. There is no manual approval step, no canary and no automated rollback. Each of the three services has its own workflow, triggered only when files it cares about change.

### How it works

| Service | Workflow | Trigger paths |
|---|---|---|
| fx-api-service (ECS) | `.github/workflows/deploy-fx-api-prod.yml` | `api-server/**`, `shared-library/**`, the workflow, the Dockerfile |
| fx-worker-service | `.github/workflows/deploy-fx-worker-prod.yml` | `worker/**`, `shared-library/**`, … |
| fx-market-rate-service | `.github/workflows/deploy-fx-market-rate-prod.yml` | `market-rate-service/**`, `shared-library/**`, … |
| fx-api-service (**EKS**) | `.github/workflows/deploy-fx-api-service-eks-prod-london.yml` | **any** push to `master` — no path filter; delegates to `Vance-Club/shared-lib/.github/workflows/build.yaml@main` |

```mermaid
flowchart LR
    A["push to master"] --> B{"path filter"}
    B -->|api-server/** or shared-library/**| C["deploy-fx-api-prod"]
    B -->|worker/** or shared-library/**| D["deploy-fx-worker-prod"]
    B -->|market-rate-service/** or shared-library/**| E["deploy-fx-market-rate-prod"]
    A --> F["deploy-fx-api-service-eks-prod-london<br/>(no path filter)"]
    C --> G["checkout → OIDC assume github-actions-role<br/>→ ECR login → JDK 21 → gradle cache"]
    D --> G
    E --> G
    G --> H["./gradlew clean build -x test<br/>(market-rate: :market-rate-service:bootJar -x test)"]
    H --> I["docker build --build-arg JAR_FILE, PROFILE=prod<br/>tag :$GITHUB_SHA and :latest → push both"]
    I --> J["aws ecs update-service --force-new-deployment"]
    F --> K["shared-lib build.yaml → EKS"]
```

Common settings: runner `[self-hosted, aws]`, environment `prod`, region `eu-west-2`, role `arn:aws:iam::383313560245:role/github-actions-role`, cluster `vance-core-prod-london-01-backend-cluster`.

Manual deploy: **Actions → the workflow → Run workflow**, and supply `triggered_by_user` (required — it is echoed into the run name for audit).

> 🔥 **Incident risk — `-x test`.** Every deploy workflow **skips tests**. The only test gate is `tests.yml` on pull requests, which runs `:api-server:test :worker:test :shared-library:test` — **`:market-rate-service:test` is not in that list**, and it is the module with 63 test files. A direct push to `master` deploys with no tests run at all.

> ⚠️ **Gotcha:** a change to `shared-library/**` triggers **all three** ECS workflows simultaneously. Three concurrent builds and three rolling deploys — including the worker, the single-instance component whose restart pauses the pipeline.

> ⚠️ **Gotcha:** two api-server deploy paths run in parallel (ECS and EKS), and the EKS one has **no path filter** so it fires on every `master` push. This matches the metric tags, which show `platform:ecs` **and** `platform:eks` for `fx-api-service`. Confirm which one actually serves production traffic before debugging a "my change didn't take effect" report.

## 15.2 Rollback

> 🔄 **2026-12-21:** options 1 and 2 below are ECS commands and no longer apply. Option 3 (`git revert` on `master`) still redeploys, now through the EKS workflows. The EKS rollback path is defined outside this repo (k8s-manifests and ArgoCD).

**There is no rollback workflow.** Options, in order of preference:

```bash
# 1. Re-tag a known-good image as :latest and force a new deployment
#    (find the SHA from the Actions run history)
aws ecr batch-get-image --repository-name vance-core/prod/london/01/fx-api-service \
  --image-ids imageTag=<good-sha> --query 'images[0].imageManifest' --output text > /tmp/m.json
aws ecr put-image --repository-name vance-core/prod/london/01/fx-api-service \
  --image-tag latest --image-manifest "$(cat /tmp/m.json)"
aws ecs update-service --cluster vance-core-prod-london-01-backend-cluster \
  --service vance-core-prod-london-01-fx-api-service-svc --force-new-deployment --region eu-west-2

# 2. Roll back the ECS task definition to a previous revision
aws ecs update-service --cluster vance-core-prod-london-01-backend-cluster \
  --service vance-core-prod-london-01-fx-api-service-svc \
  --task-definition vance-core-prod-london-01-fx-api-service-svc:<previous-revision> --region eu-west-2

# 3. git revert on master and let the workflow redeploy (slowest — a full build)
```

> ⚠️ **Gotcha:** because every build also pushes `:latest`, the running task definition may point at `:latest` rather than a SHA. Option 1 exists for exactly that case. Check first:
> ```bash
> aws ecs describe-task-definition --task-definition vance-core-prod-london-01-fx-api-service-svc \
>   --query 'taskDefinition.containerDefinitions[0].image' --region eu-west-2
> ```

## 15.3 Health checks

| Service | Liveness | Deep check |
|---|---|---|
| fx-api-service | `GET /fx-api-service/health` → `200 "Welcome to Vance fx-api-service!"` | `GET /fx-api-service/actuator/health` |
| fx-worker-service | `GET /fx-worker-service/health` | `GET /fx-worker-service/actuator/health` |
| fx-market-rate-service | `GET /market-rate-service/actuator/health` (`show-details: when-authorized`) | same |

> ⚠️ **Gotcha:** `/health` returns a hard-coded string. It does not check MySQL, Mongo, Redis or **whether the scheduler is running**. A worker deployed without `WORKER_SCHEDULING=true` passes its health check forever while doing nothing. Use `fx.vance.rate_freshness_seconds`, not `/health`, to decide whether the pipeline is alive.

## 15.4 Alert response guide

### `[P0] FX Worker — Google Rate Seed Job Stopped (Pipeline Frozen)`

**Plain English:** the heartbeat has stopped. No new rates are being computed. Within 60 seconds every Redis consumer loses the rate.

```bash
# 1. Is the worker running at all?
aws ecs describe-services --cluster vance-core-prod-london-01-backend-cluster \
  --services vance-core-prod-london-01-fx-worker-service-svc --region eu-west-2 \
  --query 'services[0].{running:runningCount,desired:desiredCount,deployments:deployments[*].{status:status,rollout:rolloutState}}'

# 2. Is scheduling switched on? (the #1 cause after a config change)
aws ecs describe-task-definition --task-definition vance-core-prod-london-01-fx-worker-service-svc \
  --region eu-west-2 --query 'taskDefinition.containerDefinitions[0].environment[?name==`WORKER_SCHEDULING`]'
```
Datadog: `sum:fx_worker.fx_google_seed_rates_seconds.count{env:prod}.as_count()` and `avg:fx_worker.fx_vance_rate_freshness_seconds{env:prod}`.
Logs: search `service:fx-worker-service "Seeding global forex rate"` — if absent, the cron is not firing; if present but `"Exception occurred in seedForexRates"` follows, Google is the problem.

**Mitigations, in order:** (a) restart the worker task; (b) if Google is down and vendor rates are fresh, the calculator will switch automatically after 15 min — verify with `GET /admin/market-rates/v2`; (c) if nothing else works, **pin custom rates** (see [§15.6](#156-pinning-a-manual-rate-the-emergency-lever)).

### `[P1] FX Worker — Vance Rate Freshness (served rates stale)`

**Plain English:** more than 60 seconds since the last published rate. Baseline is 2.6 s; the worst month-long observation is 47 s.
Same triage as above. This usually fires *before* the P0 and is the earliest warning you get.

### `[P0] FX API — GET /rates/{baseCurrency} Error Rate > 2%`

**Plain English:** the rate chart is failing for customers.
Check, in this order: **user-service** (the only synchronous dependency — `GET /user-vault/admin/api/v1/user/by-external-id` in APM), then whether a pod is mid-startup (`"Empty forex rates search result"` WARNs), then MySQL/Mongo.
```
Logs: service:fx-api-service status:error @http.url_details.path:"/fx-api-service/rates/*"
APM : service:fx-api-service resource_name:"GET /rates/{baseCurrency}" status:error
```

### `[P1] FX API / FX Worker — Redis Cache Circuit Breaker Open`

**Plain English:** we cannot write the rate to Redis. **fx-service is fine; everyone who reads the rate from Redis is not.** This is the alert most likely to be under-reacted to.
```bash
redis-cli -h <REDIS_HOST> -p <REDIS_PORT> PING
redis-cli -h <REDIS_HOST> -p <REDIS_PORT> TTL "GLOBAL_:vance_fx_rates_v3"
redis-cli -h <REDIS_HOST> -p <REDIS_PORT> GET "GLOBAL_:vance_fx_rates_v3" | head -c 400
```
`TTL` returning `-2` means the key is gone — downstream consumers are already blind. The breaker reopens on its own after `waitDurationInOpenState: 2m` with 3 half-open probes; if ElastiCache is healthy it self-heals within minutes.

### `[P1] FX API / FX Worker Service — HikariCP Pending Connections`

**Plain English:** threads are queuing for a database connection. Pool size is 15.
Check `kube_pod_name` / `host` — if it is one pod and it just started, this is the H2 seed thundering herd ([§13.6](#136-datastore-profile)) and it will clear in a minute. If it is all pods or sustained, MySQL is slow.

### `[P0] FX Worker — fx-rates Consumer DLQ Has Messages` / `[P1] Consumer Error Rate`

See [§15.7](#157-draining-the-fx-rates-dlq).

### `[P0] FX Worker — Google Finance Provider Failure Rate > 25%`

**Plain English:** the free Google endpoint we depend on is failing. It may have changed shape, rate-limited us, or gone down.
```
Logs: service:fx-worker-service "Exception in pair-keyed Google FX fetch"
```
Verify vendor rates are fresh, then wait — the fallback is automatic after 15 minutes per pair. If Google's *response format* changed rather than its availability, the parse will fail silently into the same exception; check the raw response before assuming an outage.

### `[P0] FX Worker — Market Rate Fetch Job Stopped`

Check `market-rates.cron-enabled` first — if false, the `MarketRateWorkerJob` **bean does not exist** and the metric is legitimately absent. Then check XE/OXR.

### `[P1] FX Worker — Market Rate Job Duration > 60s`

Baseline mean 3.1 s, max 21.6 s. Break down by vendor: OXR has a 10.25 s observed max and is 2.6× slower than XE.

### Anomaly monitors → `slack-anomaly-alerts`

Low-signal today: traffic grew 2.6× in 30 days and the monitors use `seasonality='weekly'`. Treat a traffic-anomaly page as informational unless a golden-signal monitor also fired.

## 15.5 Common operational tasks

### Check the current published rate

```bash
# From the service (needs the service token)
curl -s -H "token: <SERVICE_TOKEN>" 'https://<host>/fx-api-service/admin/v2/vance-fx-rates' | jq .

# From Redis — what downstream actually sees
redis-cli -h <REDIS_HOST> GET "GLOBAL_:vance_fx_rates_v3" | jq .

# From MySQL — the source of truth
SELECT base_currency, quote_currency, vance_rate, effective_provider, remarks,
       FROM_UNIXTIME(time/1000) AS rate_time, modified_at
FROM vance_fx_rate ORDER BY base_currency;
```

### Force a rate sync

```bash
curl -s -X POST -H "token: <SERVICE_TOKEN>" 'https://<host>/fx-api-service/admin/v2/fx-rates/get-and-sync' | jq .
```
Remember: this **publishes an SQS request** and returns the *current* rates. The sync itself happens asynchronously in the worker. Re-read after ~10 s.

### Read / write a feature flag

```bash
curl -s 'https://<host>/fx-api-service/admin/feature-flag/vance_fx_rates_config_v2' | jq .
curl -s 'https://<host>/fx-api-service/admin/feature-flag/fx_pair_registry' | jq .

curl -s -X POST 'https://<host>/fx-api-service/admin/feature-flag' \
  -H 'Content-Type: application/json' \
  -d '{"feature_name":"vance_fx_rates_config_v2","is_enabled":true,"feature_value":"<json string>"}'
```
> ⚠️ Changes take up to **10 minutes** to reach all pods (Redis `FeatureFlag` cache), and pods flip at different times.

### Tune a threshold

```bash
curl -s -X PUT -H "token: <SERVICE_TOKEN>" -H 'Content-Type: application/json' \
  'https://<host>/fx-api-service/admin/fx-rates-config/market/GBP/INR' \
  -d '{"force_enabled":false,"allowed_deviation_lower_bound":0.005,"allowed_deviation_upper_bound":0.005}'

curl -s -X PUT -H "token: <SERVICE_TOKEN>" -H 'Content-Type: application/json' \
  'https://<host>/fx-api-service/admin/fx-rates-config/thresholds' \
  -d '{"staleness_threshold":30,"vance_rates_staleness_threshold":15,"sustain_rates_after_switching_for_minutes":10}'
```

### Add and activate a currency pair

Full SOP: `documents/currency-config-sop.md`.
```bash
curl -s -X POST -H "token: <SERVICE_TOKEN>" -H 'Content-Type: application/json' \
  'https://<host>/fx-api-service/admin/fx-pairs' \
  -d '{"from":"AED","to":"PHP","google_id":"11bvvzdsjh","active":false}'

curl -s -X POST -H "token: <SERVICE_TOKEN>" \
  'https://<host>/fx-api-service/admin/fx-pairs/AED/PHP/activate'
```

## 15.6 Pinning a manual rate (the emergency lever)

**Use when:** Google and both vendors are unavailable, or a rate is visibly wrong and you need to stop the bleeding now.

```bash
curl -s -X PUT -H "token: <SERVICE_TOKEN>" -H 'Content-Type: application/json' \
  'https://<host>/fx-api-service/admin/fx-rates-config/custom/GBP/INR' \
  -d '{"enabled":true,"fx_rate":108.40}'
```

Custom rates have **absolute priority** — `shouldUseCustomRatesAsEffectiveProvider` is checked first, before any staleness or deviation logic. The next pipeline cycle (≤5 s after the flag cache refreshes, so **up to 10 minutes**) sets `effective_provider = "custom_rates"` and publishes your value.

**To unpin:**
```bash
curl -s -X DELETE -H "token: <SERVICE_TOKEN>" 'https://<host>/fx-api-service/admin/fx-rates-config/custom/GBP/INR'
```

> 🔥 A pinned rate does not expire and nothing alerts on it. **Write yourself a reminder to unpin.** ⚠️ **Not instrumented:** there is no metric or alert for "a pair has been on `custom_rates` for N hours". *Suggested addition:* the effective-provider gauge from [§19.3](#193-a-dashboard-documents-a-metric-that-does-not-exist) would make this trivially alertable.

## 15.7 Draining the fx-rates DLQ

```bash
Q=https://sqs.eu-west-2.amazonaws.com/383313560245/fx-rates-consumer-prod-01-dlq.fifo

# How many, and how old?
aws sqs get-queue-attributes --queue-url $Q --region eu-west-2 \
  --attribute-names ApproximateNumberOfMessages ApproximateAgeOfOldestMessage

# Peek without consuming (visibility timeout 0)
aws sqs receive-message --queue-url $Q --region eu-west-2 \
  --max-number-of-messages 10 --visibility-timeout 0 --wait-time-seconds 2 \
  | jq -r '.Messages[].Body' | jq .

# Look for why it failed
#   Datadog logs: service:fx-worker-service "Caught error while handling message for fx-rates-processor-queue"
```

**Should you redrive?** Usually **no**. A rate message is a snapshot of Google's answer at a moment in time; replaying an hour-old rate would publish a stale price. The pipeline recomputes every 5 seconds, so a lost message costs one cycle. **Read the body to diagnose, then purge**:

```bash
aws sqs purge-queue --queue-url $Q --region eu-west-2
```

> ⚠️ The DLQ has had a **standing depth of ~0.36 messages** over the last 7 days and a max of 2 — meaning someone left messages in it. That is below the `≥ 5` alert threshold, so nothing has paged. Drain it so the next real incident starts from zero.

## 15.8 Investigating a stuck record, end to end

### "A user says their rate alert never fired"

```javascript
// 1. What alerts does the user have?
db.rate_intelligence_alerts.find({ user_id: "<USER_ID>" }).pretty()
// Check: enabled == true? event_based_rate_threshold set? last_alert_triggered_at recent (cooldown)?

// 2. Legacy alert too? (double-notification risk, or the mirror out of sync)
db.rate_alerts.find({ user_id: "<USER_ID>", archived: false }).pretty()
```
```sql
-- 3. Was the rate ever inside the ±2% band?
SELECT vance_rate, effective_provider, FROM_UNIXTIME(time/1000)
FROM vance_fx_rate WHERE base_currency='GBP' AND quote_currency='INR';
-- band = rate*0.98 .. rate*1.02
```
```
4. Did the event get published?  Datadog logs:
   service:fx-worker-service "[RateIntelligenceEventProducer] Publishing fx_rate.gbp_inr"
5. Did the handler match them?
   service:fx-worker-service "Triggered Moengage alert for userId=<USER_ID>"
6. Did the handler fail?
   service:fx-worker-service "[RateIntelligenceAlertEventHandler] Failed to process event"
7. If all of the above look right, the failure is in MoEngage — hand off.
```
**To let it fire again now:** `POST /fx-api-service/admin/rate-intelligence/alerts/{id}/reset-trigger` (clears `last_alert_triggered_at`).

### "A currency pair's rate is frozen"

```sql
SELECT base_currency, quote_currency, vance_rate, effective_provider, remarks,
       FROM_UNIXTIME(time/1000) AS stored, FROM_UNIXTIME(fetched_at_time/1000) AS fetched
FROM vance_fx_rate WHERE base_currency='<BASE>' AND quote_currency='<QUOTE>';
```
`remarks` tells you exactly why the calculator chose what it chose — the strings are the same ones listed in the decision flowchart in [§10.1](#101-flow--the-5-second-rate-pipeline-the-heartbeat). Then:
```javascript
db.global_forex_rate.find({baseCurrency:"<BASE>"}).sort({time:-1}).limit(5)   // is Google arriving?
db.market_rates.find({fromCurrency:"<BASE>", toCurrency:"<QUOTE>"})            // are vendor rates fresh?
```
```
Datadog logs: service:fx-worker-service "effective provider for pair" "<BASE>"
              service:fx-worker-service "missing all rates for pair"
```
Also confirm the pair is **active** in `fx_pair_registry` — an inactive pair is fetched but never computed:
`GET /fx-api-service/admin/fx-pairs/<BASE>/<QUOTE>`

### "The tick backfill for a RIC isn't progressing"

```bash
curl -s -H "token: <FX_ADMIN_TOKEN>" 'https://<mrs-host>/market-rate-service/v1/admin/rics' | jq '.[] | select(.ric=="GBP=")'
# → filledThrough, targetThrough, mode, consecutiveFailures, lastError, nextAttemptAt

curl -s -X POST -H "token: <FX_ADMIN_TOKEN>" \
  'https://<mrs-host>/market-rate-service/v1/admin/rics/GBP=/retry-now'
```

### "Did we write duplicate ticks?"

```bash
# Same event window, once unbounded and once bounded to a recent ingest window.
# Equal counts ⇒ no duplicates from the recent write.
curl -s -H "token: <FX_ADMIN_TOKEN>" \
  'https://<mrs-host>/market-rate-service/v1/admin/rics/GBP=/tick-count?from=2026-09-01T00:00:00Z&to=2026-09-01T01:00:00Z'
curl -s -H "token: <FX_ADMIN_TOKEN>" \
  'https://<mrs-host>/market-rate-service/v1/admin/rics/GBP=/tick-count?from=2026-09-01T00:00:00Z&to=2026-09-01T01:00:00Z&ingested_from=2026-09-01T12:00:00Z&ingested_to=2026-09-01T13:00:00Z'
```

## 15.9 Scaling and draining

| Service | Safe to scale? | Notes |
|---|---|---|
| **fx-api-service** | ✅ Yes, horizontally | Stateless apart from the per-pod H2 cache, which each pod rebuilds. Expect a startup burst of Mongo reads and HikariCP pressure per new pod. Currently 3 pods at ~0.3% CPU — there is no load-driven reason to scale. |
| **fx-worker-service** | 🔥 **NO** | The normalisation window is JVM-local static state. Two workers = divergent smoothing, double SQS publishes, double alert evaluation, double Slack. **Keep `desiredCount = 1`.** |
| **fx-market-rate-service** | 🔥 **NO** (as configured) | `ha.enabled=false` — two pods each open their own LSEG WebSocket and double-write. The lease machinery exists; turning it on is a config change plus a smoke test. |

Draining: `aws ecs update-service --desired-count 0` for a controlled stop. For the worker, remember the pipeline stops the moment it does — Redis expires 60 s later.

## 15.10 Kill switches

| Switch | Where | Effect |
|---|---|---|
| `WORKER_SCHEDULING=false` | worker env | **Stops every scheduled job.** Nuclear. |
| `MARKET_RATE_CRON_ENABLED=false` | worker env | Stops the paid-vendor fetch (saves quota) |
| `FX_RATES_PROCESSOR_QUEUE_POLLING=false` | worker env | Stops rate-message consumption → the pipeline falls back to inline processing only if publishing also fails; otherwise messages pile up |
| `EVENTBUS_QUEUE_POLLING=false` | worker env | Stops all Rate-Intelligence alert delivery |
| `MARKET_RATE_STREAMER_ENABLED=false` | market-rate env | Stops LSEG streaming |
| `MARKET_RATE_SOURCES_LSEG_ENABLED=false` | market-rate env | Same, one level down |
| `market-rate.backfill.lseg.enabled=false` | market-rate config | Stops the historical backfill |
| `RATE_ANALYTICS_ENABLED=false` | worker env | Stops `vance_rate_snapshots` writes |
| `custom_rates` flag | feature flag | Pin a rate — see [§15.6](#156-pinning-a-manual-rate-the-emergency-lever) |
| `force_enabled` per pair | feature flag | Force the vendor rate for one pair |
| `MARKET_RATE_LSEG_RICS` | SSM parameter | Change the instrument set **at runtime**, no deploy |

All env-var switches require an ECS task-definition update and a redeploy. Only the feature flags and the SSM parameter are live-editable.

## 15.11 Useful queries

**Datadog logs**
```
service:fx-worker-service "PANIC: fx rates failed to publish"
service:fx-worker-service "effective provider for pair"
service:fx-worker-service "fx rates above threshold for pair"
service:fx-worker-service "No vance rates to save"
service:fx-worker-service "Error in observer"
service:fx-worker-service "TODO(slice-5-dual-write-cleanup)"
service:fx-api-service "Empty forex rates search result"
service:fx-market-rate-service status:error
(service:fx-api-service OR service:fx-worker-service OR service:fx-market-rate-service) status:error
```

**Datadog metrics**
```
avg:fx_worker.fx_vance_rate_freshness_seconds{env:prod}
sum:fx_worker.fx_google_seed_rates_seconds.count{env:prod}.as_count()
sum:fx_worker.fx_vance_rate_source_switch.count{env:prod} by {pair,to_provider}.as_count()
max:fx_api.hikaricp_connections_pending{env:prod} by {host}
max:fx_api.redis_circuit_breaker_state{env:prod}
avg:fx_market_rate_service.market_rate_streamer_state{env:prod}
sum:fx_market_rate_service.market_rate_ticks_written.count{env:prod}.as_count()
max:aws.sqs.approximate_age_of_oldest_message{queuename:fx-rates-consumer-prod-01.fifo}
sum:fx_api.http_server_requests_seconds.count{env:prod,status:5*} by {uri}.as_count()
```

**APM**
```
service:fx-api-service resource_name:"GET /rate-intelligence"
service:fx-api-service operation_name:http.request        # downstream calls
service:fx-worker-service                                 # trace.scheduled.call.*
```

---

# 16. Security, privacy & compliance

## 16.1 Authentication and authorisation model

Covered in [§8.1](#81-how-auth-works-in-one-paragraph) and [§12.1](#121-authentication-and-authorisation). The security-relevant summary:

| Property | Status |
|---|---|
| Customer identity | JWT `sub`, **signature not verified** by this service |
| Service-to-service | A single shared secret in the `token` header |
| Role separation | `@FxAdminAuthorizer` exists but falls back to the same shared secret |
| Admin surface | `/admin/**` bypasses JWT by path; **11 endpoints have no token check either** |
| Token comparison | `String.equals` — not constant-time |
| Transport | ❓ **Unverified** whether the pods terminate TLS or sit behind an ALB that does. `goblin-service.base-url` in the base YAML is `http://…internal.genorim.xyz/goblin-service` — **plain HTTP** for an internal call. |

## 16.2 Secrets management

Secrets come from **AWS Secrets Manager** via Spring Cloud AWS's config-import model:

```yaml
# api-server/src/main/resources/application-prod.yaml
spring.config.import: aws-secretsmanager:${AWS_SECRETS_MANAGER_NAME}
```

| Environment | Secret path |
|---|---|
| prod (api, worker) | `${AWS_SECRETS_MANAGER_NAME}` — **required**, no default. Boot fails if unset. |
| prod (market-rate) | default `vance-core/prod/london/01/service/secrets/market-rate-service` |
| stage (api) | default `vance-core/stage/mumbai/01/eks/secrets/fx-api-service`, marked `optional:` |
| stage (market-rate) | default `vance-core/stage/mumbai/01/service/secrets/market-rate-service`, `optional:` |

**Secret keys consumed** (names only):

`sql-db.host`, `sql-db.name`, `sql-db.username`, `sql-db.password`, `mongodb.uri`, `mongodb.name`, `MONGODB_URI`, `MONGODB_NAME`, `REDIS_HOST`, `REDIS_PORT`, `service.token`, `SERVICE_TOKEN`, `FX_ADMIN_TOKEN`, `slack-auth-token` / `slack.auth-token`, `moengage.api-key`, `moengage.app-id`, `mixpanel.project-id`, `XE_COM_AUTH`, `XE_COM_BASE_URL`, `XE_COM_QUOTA_ALERT_THRESHOLD`, `OPEN_EXCHANGE_RATE_APP_ID`, `OPEN_EXCHANGE_RATE_BASE_URL`, `OPEN_EXCHANGE_RATE_QUOTA_ALERT_THRESHOLD`, `user-service-host`, `goblin-service.base-url`, `goblin-service.admin-token`, `PREDICTION_SERVICE_BASE_URL`, `PREDICTION_SERVICE_LIST_PATH`, `LSEG_CLIENT_ID`, `LSEG_CLIENT_SECRET`, `LSEG_TICKHISTORY_USERNAME`, `LSEG_TICKHISTORY_PASSWORD`, `FX_RATES_PROCESSOR_QUEUE_URL/REGION`, `FX_SYNC_REQUEST_QUEUE_URL/REGION`, `EVENTBUS_QUEUE_URL/REGION`, `KAFKA_BOOTSTRAP_SERVERS`, `MARKET_RATE_PROVIDER`.

Non-secret runtime config comes from **SSM Parameter Store**, imported `optional:` and polled every minute (market-rate-service only): `.MARKET_RATE_LSEG_RICS`, `.MARKET_RATE_LSEG_RICS_ALLOW_REMOVALS`.

> 💡 **Why the RIC list is a parameter, not a secret:** the config comment says it plainly — *"it isn't a credential, and a future write API can be IAM-scoped to that single parameter path (PutSecretValue on the service secret would also grant credential writes)"*. Good separation.

> 💡 **Why the parameter key has a leading dot:** `.MARKET_RATE_LSEG_RICS`. The comment explains: *"The parameter KEY carries a leading dot (org convention for app-read params): awspring surfaces it verbatim as property `.MARKET_RATE_LSEG_RICS`, a name pod-env injection can't provide — an env-injected copy would outrank this source and silently freeze the list at boot."* A deliberate trick to make the SSM source un-shadowable.

### 🔥 Secrets committed to the repository

Three credentials are hard-coded in files tracked by git:

| Location | What |
|---|---|
| `api-server/build.gradle`, `sonar { }` block | SonarQube `sonar.login` and `sonar.password` for `sonarqube-stg.vance.club:9000` |
| `api-server/src/main/resources/application.yaml`, `goblin-service.admin-token` | A UUID admin token, in the **base** profile (i.e. every environment unless overridden) |
| `worker/src/main/resources/application.yaml`, `goblin-service.admin-token` | The same token |

The prod profile *does* override `goblin-service.admin-token` from Secrets Manager, so the committed value is presumably a stage token — but it is a live credential in a git history regardless. **Rotate all three and move them to Secrets Manager.** These are the highest-priority security items in this document.

## 16.3 PII inventory

| Store | Object | Column/field | Classification | Protection |
|---|---|---|---|---|
| MySQL | `user` | `name`, `nick_name`, `phone_no`, `email`, `code` | **PII** | DB-level only. No application encryption, no masking. |
| MySQL | `user` | `country`, `is_plus91_user` | Quasi-identifier | — |
| MySQL | `user` | `user_id` | Pseudonymous id | — |
| Mongo | `rate_alerts` | `user_id` | Pseudonymous id | — |
| Mongo | `rate_intelligence_alerts` | `user_id` | Pseudonymous id | — |
| Mongo | `rate_alerts` / `rate_intelligence_alerts` | `rate`, `event_based_rate_threshold`, `calendar_start_day`, `calendar_end_day` | **Behavioural** — reveals when and at what price a person intends to send money | — |
| MoEngage payloads | — | `user_id`, `rate`, `currency` | Pseudonymous + behavioural | Leaves our boundary |
| Logs | MDC | `user_id`, `device_id` | Pseudonymous ids | **Present in every log line** via the logback pattern |
| Logs | body dumps | Rate payloads on consumer failure (`log.error("payload: {}", message.body())`) | Not PII | High volume |

**No card data, no bank details, no addresses, no names in any fx-service-owned store except the `user` mirror table.** The heavy PII lives in user-vault.

> ⚠️ **Gotcha:** `user_id` is in the log pattern for every request, and Datadog log retention applies. If `user_id` is considered personal data under your DPA, log retention is in scope.

> ⚠️ **Gotcha:** the local `user` table is a mirror that the hot path does not read (it calls user-service instead). Its existence means fx-service holds a copy of customer names, emails and phone numbers that may be stale and may not be covered by deletion workflows targeting user-vault. ❓ **Unverified:** whether GDPR erasure requests propagate to this table.

## 16.4 Encryption

| Layer | Status |
|---|---|
| At rest — MySQL/RDS | ❓ **Unverified** — no repo-visible IaC. Assume the platform default. |
| At rest — MongoDB | ❓ **Unverified** |
| At rest — Redis/ElastiCache | ❓ **Unverified**. Note two branches exist named `chore/redis-ssl` and `chore/https`, suggesting in-flight work. |
| In transit — vendors (Google, XE, OXR, Wise, LSEG, Slack) | **HTTPS/WSS** — all base URLs are `https://` / `wss://` |
| In transit — internal (goblin) | ⚠️ **HTTP** in the base config (`http://vance-core-stage-mumbai-01-backend-alb.internal.genorim.xyz/goblin-service`). Prod overrides from a secret; the scheme there is unknown. |
| In transit — user-service | `${user-service-host}` — scheme comes from the secret. ❓ Unverified. |
| In transit — datastores | ❓ Unverified (see the `chore/redis-ssl` branch) |
| Application-level field encryption | **None anywhere.** |

## 16.5 Data retention and deletion

| Object | Retention | Mechanism |
|---|---|---|
| `global_forex_rate` | **30 min** | `@Indexed(expireAfterSeconds = 1800)` + a 12-hourly sweeper |
| `vance_rate_snapshots` | **30 days** | `@Indexed(expireAfterSeconds = 2592000)` on `created_at` |
| `market_rate_ticks` | **10 years** (3650 d, configurable 1–36500) | Time-series TTL, set out of band by the provisioner |
| `market_rate_ticks_outbox` | **72 h** (configurable 1–8760) | TTL index `outbox_ttl_ingestedAt` |
| `forex_rate` | 🔥 **Forever** | **No TTL, no archival, no purge job** |
| `recent_forex_rate`, `fx_rate_every_x_minutes`, `fx_rate_daily_avg` | 🔥 **Forever** | No TTL |
| `market_rates_history`, `market_rates_converter_history` | 🔥 **Forever** | No TTL |
| `rate_alerts`, `rate_intelligence_alerts` | **Forever** — soft delete / disable only | Never physically removed |
| `simulator_event_configs` | Forever | `DELETE /admin/simulator-events/{key}` is a hard delete |
| `rate_logging`, `rate_logging_config` | Forever | — |
| H2 tables | Per-strategy window, and lost on pod restart | `clearExpiredInMemoryForexRates` |
| Redis | 5 s – 16 h | `SETEX` |

> ⚠️ **Gotcha:** decision D6 warns that annotation TTLs may not match the real Mongo index TTLs, which are cluster-managed. **Verify with `db.<coll>.getIndexes()` before relying on any of the above.**

> 🔥 There is **no data-deletion path for a user.** Erasing a customer would require manually deleting their `rate_alerts` and `rate_intelligence_alerts` documents and their `user` row. No endpoint, script or job does this. ❓ **Unverified:** whether an org-level erasure process covers fx-service.

## 16.6 Audit logging

| What | Where |
|---|---|
| Rate provider switches | Slack `#fx-rate-alerts` + the `fx.vance.rate_source_switch` counter. **Not persisted anywhere queryable.** |
| Rate history | `forex_rate` is a permanent, immutable record of every rate published — a de-facto audit log |
| Config changes | 🔥 **Not audited.** `POST /admin/feature-flag` overwrites `feature_flags.feature_value` with no history, no actor, no timestamp beyond the row's own. **You cannot answer "who pinned this custom rate and when?"** |
| Alert config changes | Not audited (upsert in place, `updated_at` only) |
| Backfill runs | `lseg_backfill_runs` — a proper per-chunk audit collection |
| Admin API calls | Only the generic HTTP access log; **no actor identity** (a shared token has no identity) |

> 🔥 The combination of *unauthenticated* `POST /admin/feature-flag`, *no audit trail*, and the fact that the flag controls the **customer-facing exchange rate** is the most significant security finding in this document. Anyone who can route to the pod can change the published rate and leave no trace.

## 16.7 Regulatory constraints

❓ **Unverified.** Nothing in the repository states a regulatory requirement. The 10-year tick retention is described as "per PRD" but the PRD is not in-repo. Given the domain (cross-border remittance), likely constraints to confirm with compliance:
- record-keeping for quoted rates (`forex_rate` would satisfy this);
- whether the smoothed rate must be disclosed as derived rather than mid-market;
- GDPR/DPDP erasure obligations against the `user` mirror and the two alert collections.

## 16.8 Rules a contributor must not break

1. **Never log a secret, a JWT or a full request body containing one.** The existing `log.error("payload: {}", message.body())` in the SQS consumers is acceptable only because rate payloads carry no PII — do not copy the pattern elsewhere.
2. **Never add a customer-facing path containing the substring `admin`.** It will silently bypass JWT authentication.
3. **Never add an endpoint under `/admin/**` without `@ServiceTokenAuthorizer` or `@FxAdminAuthorizer`.**
4. **Never store an FX price as `Double`** in the tick pipeline. `Decimal128`, always.
5. **Never commit a credential.** Three are already in the history; do not add a fourth.
6. **Never run the worker or market-rate-service with more than one replica.**
7. **Never widen `market-rate.backfill.progress.bulk-window`** without re-reading the OOM analysis in the config comment.
8. **Never remove the cutoff filter from an alert eligibility query,** or reorder `triggerAlerts` / `bulkMarkTriggered` — it turns the paging loop into an infinite loop.
9. **Never edit `fx_pair_registry` by hand without validating the JSON** — a malformed value stops every api-server and worker pod from starting.
10. **Never enable `include-stacktrace` beyond `ON_PARAM`,** and preferably set it to `never` in prod.

---

# 17. Environments, config & deployment

## 17.1 Environments

| | **local** | **stage (stg)** | **prod** |
|---|---|---|---|
| Platform | Docker Compose + `bootRun` | **EKS, Mumbai** (ArgoCD, since May 2026) | 🔄 **EKS, London** for all three deployables (ECS workflows deleted 2026-12-14) |
| AWS account | — | vance-core-stg | **383313560245** |
| Region | — | `ap-south-1` | `eu-west-2` |
| Cluster | — | `vance-core-stage-mumbai-01-*` | `vance-core-prod-london-01-application-cluster` (EKS). 🔄 The ECS cluster `vance-core-prod-london-01-backend-cluster` is no longer a deploy target |
| Secrets | `optional:aws-secretsmanager:vance-core/stage/mumbai/01/service/secrets/fx-service` | `optional:` stage paths | **required**, no default |
| MySQL pool | 5 | `minimum-idle 2 / max 5` | `minimum-idle 5 / max 15` |
| Redis pool | small | `max-active 10 / min-idle 2 / max-idle 5 / max-wait 200ms` | `max-active 50 / min-idle 15 / max-idle 25 / max-wait 2s` |
| Mongo db | `appserver` | **hardcoded** `appserver` (the `MONGODB_NAME` key is absent from the stage secret) | `${mongodb.name}` |
| Kafka topic | — | `stg-events-rate-alerts`, brokers from `${KAFKA_BOOTSTRAP_SERVERS}` | `prod-events-rate-alerts`, three hardcoded `*.vance-prod-london.kafka.vance.tech:9092` brokers |
| Slack channels | — | circuit-breaker `C059XKZCUV9`, fx-rate `C059XKZCUV9`, rate-logging `C09FBKPHSA3` | circuit-breaker `C0842RNNCP6`, fx-rate `C07CC3QRY5T`, rate-logging `C09H38KKTMH` |
| Eventbus queue | — | `ap-south-1 … eventbus-fx-service-v2-01.fifo` (account `878097483768`) | `eu-west-2 … eventbus-fx-service-v2-prod-01.fifo` |
| LSEG streamer | off | **off** (`enabled: false` — "turn on after manual smoke") | **on** |
| LSEG backfill | off | **on** | **on** |
| Market-rate cron | off | off by default | **on** |

> ⚠️ **Gotcha:** in stage, `circuit-breaker-alerts` and `fx-rate-alerts` are the **same channel** (`C059XKZCUV9`). Provider-switch and circuit-breaker alerts are interleaved there.

> ⚠️ **Gotcha:** prod Kafka brokers are **hardcoded** in `application-prod.yaml` while stage reads `${KAFKA_BOOTSTRAP_SERVERS}`. A broker DNS change in prod needs a code change and a deploy.

## 17.2 Config reference

### Shared (api-server + worker)

| Key | Default | Meaning | Blast radius if changed |
|---|---|---|---|
| `server.port` | api 5015 / worker 5016 / mrs 5017 | Listen port | Must match the Datadog autodiscovery label and the target group |
| `server.servlet.context-path` | `/fx-api-service`, `/fx-worker-service`, `/market-rate-service` | Path prefix | **Breaks every caller and the open-endpoint list** (`AppConstants`) |
| `spring.jackson.property-naming-strategy` | `SNAKE_CASE` | Wire naming | Breaks every client |
| `spring.jpa.hibernate.ddl-auto` | `none` (MySQL) / `update` (H2) | Schema management | Setting MySQL to `update` would let Hibernate alter production tables |
| `scheduling.enabled` | api `true`; worker `${WORKER_SCHEDULING:false}` | Master job switch | 🔥 **`false` on the worker = the whole product stops** |
| `spring.task.scheduling.pool.size` | 20 (worker) | Non-critical job pool | Too small → jobs queue |
| `management.endpoints.web.exposure.include` | `prometheus, health` (+`info` on mrs) | Actuator surface | Removing `prometheus` blinds every dashboard and monitor |
| `logging.level.root` | `INFO` | | |
| `logging.level.org.springframework.web` | **`DEBUG`** | | 🔥 1.69M events/day on fx-api. **Set to INFO in prod.** |
| `server.error.include-stacktrace` | `ON_PARAM` | | ⚠️ `?trace=true` returns a stack trace |
| `google-fx-client.base-url` | `https://www.google.com/finance` | Primary rate source | Total rate outage if wrong |
| `user-service.host` / `.path-prefix` | `${user-service-host}` / `/user-vault/admin` | | `/rates` and `/rate-intelligence` fail |
| `app.cache.redis.pool-config.*` | max-total 25 / min-idle 5 / max-idle 10 / max-wait 2s | Jedis pool | Waiters > 0 |
| `xe-com-client.*`, `open-exchange-rate-client.*` | from secrets | Vendor credentials + quota threshold | Cross-check lost |
| `market-rates.critical-pairs` | `INR: [USD, AED, GBP, CAD, EUR]` | Which pairs get **paid** validation | 💰 Adding a pair costs vendor quota. Also decides `market_rates_history` vs `…_converter_history`. |
| `market-rates.provider` | `${MARKET_RATE_PROVIDER}` | Which provider `fetchAndStoreMarketRatesCore` returns | Only affects the returned list, not what is stored |
| `market-rates.history-limit-threshold` | `180` | Cap on history query results | |
| `market-rates.cron-enabled` | `${MARKET_RATE_CRON_ENABLED:true}` (prod: `true`) | Vendor fetch on/off | `false` removes the bean → the P0 monitor no-datas |
| `rate-analytics.enabled` / `.sampling-interval-seconds` / `.tracked-pairs` | `true` / `30` / `INR: [USD, GBP, EUR, AED]` | `vance_rate_snapshots` | Analytics only |
| `executors.default.*` | core 2 / max 8 / queue 100 | `@Async` pool | |
| `executors.slack.*` | core 3 / max 10 / queue 100 | Slack pool | |
| `circuit-breaker.cache.*` | 50% / 30 calls / 2m / 3 | Redis breaker | Too sensitive → unnecessary Redis bypass; too lax → the pipeline stalls on Redis |
| `rest-template.default-rest-template.*` | 15 s socket / 15 s connect-request / 15 s response / pool 50 / per-route 25 / **0 retries** | Shared HTTP budget | 🔥 goblin and user-service use this |
| `rest-template.rest-templates.PREDICTION_SERVICE.*` | 3 s socket / 2 s connect / 3 s response / pool 20 | Prediction budget | Widening it lets a slow upstream hold the Rate Intelligence screen |
| `caches.cache-list[FeatureFlag]` | 10 min | Flag cache | Longer = slower config rollout; shorter = more MySQL load |
| `caches.cache-list[FxService_SyncFxRatesCache]` | 5 s | Admin sync debounce | |
| `caches.cache-list[FxService_RateHistogram]` | 57600 s (16 h) | Histogram cache | Shorter = more 13 s cold recomputes |
| `queues.*.polling-enabled` | env-driven, default **false** | Consumer on/off | 🔥 See [§15.10](#1510-kill-switches) |
| `queues.eventbus-queue.poller-count` | 5 | Alert concurrency | |
| `slack.channel-mappings.*` | per-env channel ids | Alert routing | |
| `wise.base-url` | `https://api.wise.com` | | |
| `goblin-service.base-url` / `.admin-token` | ⚠️ **hardcoded in base YAML**, overridden per env | | See [§16.2](#162-secrets-management) |
| `prediction-service.base-url` | `${PREDICTION_SERVICE_BASE_URL:}` — **empty default on purpose** | | Blank ⇒ widget hidden + one WARN. Deliberately no fallback URL. |
| `prediction-service.list-path` | `${PREDICTION_SERVICE_LIST_PATH:/api/v1/me/contests}` | | Defaulted because it is the same everywhere |
| `read-api.market-rate.sources` | `[lseg-rto, lseg-tickhistory]` | Read-API source filter | |
| `market-rate.retention.days` (api-server) | `${MARKET_RATE_RETENTION_DAYS:3650}` | **Informational only** in api-server | |

### market-rate-service only

| Key | Default | Meaning | Blast radius |
|---|---|---|---|
| `app.jpa.enabled` | **`false`** | Disables the JPA/feature-flag/Slack chain | 🔥 Setting `true` reintroduces the four context-load failures documented in the app javadoc |
| `market-rate.streamer.enabled` | `false` (prod `${MARKET_RATE_STREAMER_ENABLED:true}`) | LSEG streaming | |
| `market-rate.streamer.mode` | `${MARKET_RATE_STREAMER_MODE:snapshot}` | `snapshot` or `streaming` | 🔥 `streaming` multiplies write volume by orders of magnitude |
| `market-rate.streamer.snapshot.interval` | `PT1M` | Snapshot poll cadence | Shorter = more ticks and more dedup work |
| `market-rate.streamer.ha.enabled` | **`false`** | Leader election | 🔥 Must stay off unless you also cap replicas at 1 by other means; turning it **on** is what would make >1 replica safe |
| `market-rate.streamer.ha.lease-ttl-seconds` / `.lock-key` | 30 / `market-rate-service:streamer` | | |
| `market-rate.sources.lseg.enabled` | `false` (prod `true`) | | |
| `market-rate.sources.lseg.rics` | `${.MARKET_RATE_LSEG_RICS:${MARKET_RATE_LSEG_RICS:<16 inline defaults>}}` | The entitled instrument set | Runtime-reloadable. See the leading-dot trick in [§16.2](#162-secrets-management). |
| `market-rate.sources.lseg.allow-ric-removals` | `false` | `RicListGuard` escape hatch | 🔥 `true` lets a parameter edit silently stop ingestion for a RIC |
| `market-rate.market-hours` | `{"[INR=IN]": "Mon-Fri ~03:30-10:00 UTC …"}` | Operator hints on `GET /v1/admin/rics` | |
| `market-rate.retention.days` | `${MARKET_RATE_RETENTION_DAYS:3650}`, validated [1, 36500] | Tick TTL | `MarketRateMongoConfig` issues a `collMod` at boot to align it |
| `market-rate.outbox.ttl-hours` | `${MARKET_RATE_OUTBOX_TTL_HOURS:72}`, validated [1, 8760] | CDC window | Too short = Debezium misses rows |
| `market-rate.backfill.lseg.{enabled,base-url,token-url,username,password}` | see [§10.12](#1012-flow--the-lseg-tick-history-backfill) | DataScope | |
| `market-rate.backfill.lseg.extraction-timeout` / `.poll-interval` | `PT15M` / `PT10S` | | Must stay ≤ `lease-ttl` |
| `market-rate.backfill.lseg.verify-md5` | **`false`** in stg and prod | Integrity check | ⚠️ Off because RestTemplate auto-decompresses gzip |
| `market-rate.backfill.cron` | `*/30 * * * * *` | Advance loop | |
| `market-rate.backfill.progress.*` | see [§10.12](#1012-flow--the-lseg-tick-history-backfill) | Window sizing, safety tail, lease TTL, stuck threshold. Bound by `BackfillProperties` / `BackfillWindowStep` / `BackfillWindowStepConverter`, which parse a value as either a calendar `Period` (`P1M`, `P3D`) or an absolute `Duration` (`PT6H`). | 🔥 OOM-relevant |
| `market-rate.backfill.retry.*` | max 5, `PT10S`, ×2.0, cap `PT5M`, jitter 0.2 | | |
| `read-api.market-rate.allowed-rics` | follows the entitled set | Read-API allow-list | |
| `spring.cloud.aws.parameterstore.reload` | `strategy: refresh`, `period: PT1M` | Runtime config reload | |
| `security.token` / `fx-admin.role-token` | `${SERVICE_TOKEN:}` / `${FX_ADMIN_TOKEN:}` | Admin auth | Empty fails closed: missing header → 401, any non-empty → 403 |

### Environment variables (container-level)

`AWS_REGION`, `AWS_SECRETS_MANAGER_NAME`, `AWS_PARAMETER_STORE_PATH`, `WORKER_SCHEDULING`, `MARKET_RATE_CRON_ENABLED`, `MARKET_RATE_PROVIDER`, `MARKET_RATE_HISTORY_LIMIT_THRESHOLD`, `MARKET_RATE_RETENTION_DAYS`, `MARKET_RATE_OUTBOX_TTL_HOURS`, `MARKET_RATE_STREAMER_ENABLED`, `MARKET_RATE_STREAMER_MODE`, `MARKET_RATE_STREAMER_SNAPSHOT_INTERVAL`, `MARKET_RATE_SOURCES_LSEG_ENABLED`, `MARKET_RATE_LSEG_RICS`, `MARKET_RATE_LSEG_RICS_ALLOW_REMOVALS`, `MARKET_RATE_READ_ALLOWED_RICS`, `RATE_ANALYTICS_ENABLED`, `RATE_ANALYTICS_SAMPLING_INTERVAL`, `FX_RATES_PROCESSOR_QUEUE_{URL,REGION,POLLING}`, `FX_SYNC_REQUEST_QUEUE_{URL,REGION,POLLING}`, `EVENTBUS_QUEUE_{URL,REGION,POLLING}`, `REDIS_HOST`, `REDIS_PORT`, `SQL_DB`, `MONGODB_URI`, `MONGODB_NAME`, `SPRING_DATA_MONGODB_{URI,DATABASE}`, `KAFKA_BOOTSTRAP_SERVERS`, `SERVICE_TOKEN`, `FX_ADMIN_TOKEN`, `LSEG_{CLIENT_ID,CLIENT_SECRET,TICKHISTORY_USERNAME,TICKHISTORY_PASSWORD}`, `PREDICTION_SERVICE_{BASE_URL,LIST_PATH}`, `XE_COM_*`, `OPEN_EXCHANGE_RATE_*`, plus the Datadog `DD_*` block set in the Dockerfiles.

### JVM flags (from the Dockerfiles)

```
-XX:+UseG1GC -XX:MaxGCPauseMillis=100 -XX:+UseStringDeduplication -XX:+UseContainerSupport
-Dlogging.level.root=info
```
🔄 *2026-12-21:* `-javaagent:/app/dd-java-agent.jar` is removed (`5d47e0e3`). Source: `docker/*/Dockerfile-prod:30`.
plus `-XX:MaxRAMPercentage=75` **on market-rate-service only**.

> ⚠️ **Gotcha:** `-Dlogging.level.root=info` is passed via `JAVA_TOOL_OPTIONS`, which **outranks** `application.yaml`. Changing `logging.level.root` in YAML has no effect; you must change the Dockerfile.

## 17.3 Feature-flag inventory

See [§7.3.2](#732-feature_flags--the-configuration-surface) and [§22.2](#222-full-feature-flag-reference).

## 17.4 Release cadence and migration ordering

❓ **Unverified** cadence — deploys are push-triggered on `master`, so cadence equals merge rate. `pre-prod` currently sits **35 commits / 63 files ahead of `master`**, so the effective cadence is "batched, infrequently".

**Migration ordering rules:**
1. **MySQL DDL before code.** `ddl-auto: none` and no migration tool — a column must exist before the code that reads it deploys.
2. **Mongo provisioning before market-rate-service.** `verifyCollections()` refuses to boot otherwise.
3. **Feature-flag rows before code that requires them.** `fx_pair_registry` must exist and validate, or api-server and worker will not start. `documents/insert-fx-pair-registry.sql` is the seed.
4. **`shared-library` changes deploy all three services** — plan for the worker restart (a pipeline pause) as part of any shared-library release.
5. **Wire-format changes need dual-shape support.** The `FxRatesEvent.payload` / `payloadByPair` pair is the worked example: producer writes both, consumer accepts both, cleanup only after the legacy WARN stops appearing in prod.

---

# 18. Testing

## 18.1 Test layout and coverage

| Module | Test files | Character |
|---|---|---|
| `market-rate-service` | **63** | By far the best-tested. Unit tests, Testcontainers integration tests (`*IT`), a fake Jetty-12 LSEG WebSocket server, LocalStack S3, WireMock, Awaitility, plus two manual real-vendor smoke runners. |
| `shared-library` | **48** (🔄 39 at the first edition) | Unit tests for adapters, clients, DTOs, observers, the auth aspect, repositories, the config manager, the alert services. |
| `api-server` | **10** (🔄 4 at the first edition; `FxIADataSourceServiceTest` now exists) | `FxPairAdminServiceTest`, `FxRatesConfigAdminServiceTest`, `RateIntelligenceServiceImplTest`, `RateAlertBandResolverTest`. |
| `worker` | **5** (🔄 3 at the first edition; 2 real tests now) | Support scaffolding only (`AbstractIntegrationTest`, `MongoTestContainer`, `RedisTestContainer`) — **zero actual tests** at the first edition. |

> 🔥 **The coverage is inverted relative to risk.** The two modules that run the money-critical rate pipeline — `worker` (0 tests) and `api-server` (4 tests) — are the least tested. The module that records data nobody serves to a customer has 63. `VanceFxRatesCalculator`, the pure static class that decides the published rate and is *the single easiest thing in this codebase to unit-test*, has **no test file at all**.

**Notably untested:** `VanceFxRatesCalculator` (provider selection), `VanceFxRateServiceImpl` (normalisation), `GlobalForexRateServiceImpl` (staleness filtering, SQS fallback), every worker job, every SQS consumer, `AbstractFxRatesSearchStrategy` (downsampling), `ForexServiceImpl`, `FxIADataSourceService`.

**Well tested:** the LSEG parsers and field mappers, `IdempotentTickWriter` (dedup and raw-field handling), the backfill window strategies and retry policy, the HA lease manager, `AuthorizationAspect` (both annotations), the market-rate adapters, `RateIntelligenceAlertRepositoryImpl`, all five rate observers.

## 18.2 Running tests

```bash
# What CI runs on a PR (note: market-rate-service is NOT included)
./gradlew :api-server:test :worker:test :shared-library:test

# Everything, including the 63 market-rate-service tests (needs Docker for Testcontainers)
./gradlew test

# One module
./gradlew :market-rate-service:test

# One test
./gradlew :market-rate-service:test --tests '*IdempotentTickWriterIT*'
```

Environment: `PACKAGES_USER` / `PACKAGES_TOKEN` must be set — the `tech.vance.commons:*` artifacts come from GitHub Packages.

The `worker` and `market-rate-service` test tasks add `--add-opens java.base/java.time=ALL-UNNAMED` (Spring Data MongoDB reflects into `Instant`'s private constructors) and forward `DOCKER_HOST` / `DOCKER_API_VERSION` to the test JVM.

> ⚠️ **Gotcha (Docker Desktop 4.71+).** The build comment records it: *"Docker Desktop 4.71+ ships Engine 29.x / API 1.54 which is too new for any published docker-java version… every container probe fails."* Workaround: install **colima** side by side and point `DOCKER_HOST` at its socket. Without this, every `*IT` in `market-rate-service` and `worker` fails on a modern Mac.

## 18.3 Running the service locally

The `local-dev/` harness is a **boot-smoke check**, not a full dev environment. Its purpose, in its own words: *"We've been pushing branches that compile fine, pass unit tests, and then crash on stage with bean-wiring / scan-path / missing-dependency errors that only surface during real ApplicationContext startup."*

```bash
./local-dev/boot-worker.sh
./local-dev/boot-api-server.sh
./local-dev/boot-market-rate-service.sh
```

Each script: `docker compose up -d --wait` (MySQL + Mongo + Redis with healthchecks) → `bootRun` with `--spring.config.additional-location=file:<repo>/local-dev/configs/<svc>.yaml` → tails until `Started XApplication` (exit 0) or `APPLICATION FAILED TO START` (exit 1) or 120 s timeout (exit 2). Logs land in `local-dev/.last-boot-<svc>.log`.

**Catches:** bean collisions, missing scan paths, constructor ambiguity, missing transitive deps, broken `@ConfigurationProperties` binding, Hibernate dialect mismatches, Mongo/Redis misconfig.
**Does not catch:** LSEG protocol issues, Secrets Manager problems (bypassed), Kubernetes manifests, IAM, anything that only fires once a scheduler runs (**all crons are off**).

> 💡 **Why the overlays live outside `src/main/resources`:** *"so they NEVER ship in the production fx-service.jar."* They are loaded only by the boot scripts.

Tear-down: `docker compose -f local-dev/docker-compose.yml down` (`-v` also wipes the data volumes).

Seed data: `local-dev/mysql-init/01-feature-flags.sql`.

## 18.4 Manual smoke tests against real vendors

Two Gradle tasks exist for pre-merge validation against **live** LSEG. Both are excluded from `./gradlew test` and both fail fast with a clear message if their gitignored credentials file is missing.

```bash
# Real LSEG RTO → local Mongo. PASS = ≥3 ticks land within 60s.
#   Needs: local Mongo on 27017 + market-rate-service/src/test/resources/application-local-real-lseg.yaml
./gradlew :market-rate-service:realLsegSmoke

# Real LSEG DataScope Tick History → local Mongo. PASS = a bounded 1-day chunk completes and ≥1 tick lands.
#   Needs: local Mongo + worker/src/test/resources/application-local-real-tickhistory.yaml
./gradlew :worker:realTickHistorySmoke
```

A Gatling load harness also exists, gated behind `-PloadTest` so the Scala toolchain isn't pulled by default. Target: **1000 rps, p95 < 50 ms**. Not wired into CI.

```bash
./gradlew :market-rate-service:gatlingRun -PloadTest -Pbase-url=http://localhost:8080
```

## 18.5 How to test a change to each major flow

| Flow | How to test |
|---|---|
| **Provider selection** ([§10.1](#101-flow--the-5-second-rate-pipeline-the-heartbeat)) | `VanceFxRatesCalculator` is pure static — construct a `VanceRateAggregationReq`, a `VanceFxRatesConfig` and a `MarketRatesSwitchCacheRes` and assert the returned `effectiveProvider` and `remarks`. **No test exists. Start here.** |
| **Normalisation** | Needs a `VanceFxRateServiceImpl` with a stubbed repo/config manager, and the static `normalizedFxRatesMap` reset between tests. The static field is what makes it awkward. |
| **A worker job** | No precedent. `worker/src/test/.../support/AbstractIntegrationTest` + Mongo/Redis Testcontainers exist and are unused — wire a job test onto them. |
| **An SQS consumer** | Call `handleMessage(Message)` directly with a hand-built `Message`; it is `protected`, so a same-package test can reach it. LocalStack is available in `market-rate-service`'s test deps as a precedent. |
| **A rate-search strategy** | Testcontainers Mongo for the seed source + H2 for the target. Assert the sampling interval and the expiry window. |
| **A REST controller** | `@WebMvcTest`. Note `ApiServerMongoConfig` was deliberately restructured (`@EnableMongoAuditing` moved out of the app class) so slices load without a `MongoMappingContext` — that groundwork is already done. |
| **An admin service** | `FxPairAdminServiceTest` and `FxRatesConfigAdminServiceTest` are good templates. |
| **The auth aspect** | `AuthorizationAspectFxAdminTest` / `AuthorizationAspectServiceTokenTest` cover both annotations and all four outcomes. |
| **Tick ingestion** | `LocalStreamerE2EIT` runs the whole streamer against `FakeLsegWebSocketServer` (embedded Jetty 12). The gold standard in this repo. |
| **Tick dedup** | `IdempotentTickWriterIT` + `IdempotentTickWriterRawFieldsIT` against Testcontainers Mongo. |
| **Backfill windows** | `ReconWindowStrategyTest`, `WindowStrategySelectorTest`, `BackfillRetryPolicyTest` — pure unit tests. |
| **Mongo schema/index contract** | `MarketRateMongoConfigVerifyIT` + `MarketRateSchemaTestProvisioner` mirror the production provisioner in Java. |

---

# 19. Known issues, tech debt & gotchas

*The honest list. Ordered roughly by how likely each is to hurt you.*

## 19.1 The branch you check out is not what runs in production

> ✅ **Resolved, and already resolved on 2026-09-01** (🔄 checked 2026-12-21). `origin/master` `f4204424` (PR #314, 2026-08-26) already contained `7ce5b9cf`, and the two trees were identical. The "35 commits ahead" count matches an older `master` (`6c47c797`, 2026-07-31), so the first edition probably compared against a stale local `master`. On 2026-12-21, `origin/pre-prod` has 0 commits that are not on `master`. The `git log master..pre-prod` check below is still a good habit.

`pre-prod` is **35 commits and 63 files ahead of `master`**, and `master` is what deploys. Changed areas: `shared-library/src` (42 files), `api-server/src` (12), `market-rate-service/src` (5), `.github/workflows` (2), `worker/src` (1).

Unreleased on `master` today: the prediction-service integration, the rate-alert shared band config, the rate-intelligence watching-rates and add-widget cards, the LSEG latest-rate endpoints, the newest-end limit truncation fix, the prod-London EKS deploy workflow, the CI test job, and the observability fixes in `f69b5a6a`.

**Before you debug anything in production, check whether the code you are reading is deployed:**
```bash
git log --oneline master..pre-prod            # what's pending
git diff master..pre-prod -- <the file>       # is this file one of them?
```

## 19.2 The legacy daily-alert cron is documented as off but is running in prod

> ✅ **Fixed in code** (🔄 checked 2026-12-21). On `master`, the `@Scheduled` annotations of `AlertCronJobV2` are commented out since `e99161d2` (2026-08-07), and they still are at `cbefcae0`. The first edition's telemetry still showed ~5,338 runs a day per currency through 2026-09-01. Which image prod ran in August is an open question.

`AlertCronJobV2`'s javadoc on `pre-prod` says: *"**Scheduling is switched off.** Rate Intelligence now owns daily rate alerts… A user present in both collections would receive two pushes a day."* The `@Scheduled` annotations are commented out.

**On `master` — the deployed branch — the annotations are live**, at `fixedDelay = 15s` per currency. Production confirms it:

| Metric | 30-day value |
|---|---|
| `fx_worker.fx_worker_alert_cron_v2_aed_seconds.count` /day | **5,338.2** |
| …`_gbp_` /day | **5,338.2** |
| …`_eur_` /day | **5,338.2** |
| …`_usd_` /day | **5,338.2** |
| `fx_worker.fx_alert_trigger_daily_v2_seconds.count`, 30-day total | **61,696** |

`86400 / 5338.2 ≈ 16.2 s` — exactly `fixedDelay 15s` plus execution time. **The legacy path is live, and the double-notification risk the javadoc describes is live with it.** Anyone who has both a legacy `DAILY_ALERT` and a mirrored `EVENT_BASED` alert can receive two pushes a day.

**Action:** either ship `pre-prod` or confirm the migration state before assuming the doc.

## 19.3 A dashboard documents a metric that does not exist

The *FX Worker — Rate Source Switching* dashboard's description says it is built on *"the `fx.vance.rate_source_switch` counter … plus the `fx.vance.effective_provider` gauge (current live provider per pair)."*

`fx.vance.rate_source_switch` exists. **`fx.vance.effective_provider` does not** — `grep -rn 'effective_provider' --include='*.java'` finds no metric registration, and `search_datadog_metrics` for `effective_provider` returns nothing from this service.

**Consequence:** you cannot answer "which pairs are on which provider right now?" from telemetry. You must query MySQL. This also blocks alerting on a forgotten `custom_rates` pin ([§15.6](#156-pinning-a-manual-rate-the-emergency-lever)).

**Fix:** a multi-gauge in `VanceFxRateServiceImpl.saveAndGetAllVanceRates`, one series per `(pair, provider)` set to 1/0 — ~15 lines.

## 19.4 The normalisation window is JVM-local state

```java
// shared-library/.../VanceFxRateServiceImpl.java:123
private static final VanceAvgFxRateMap normalizedFxRatesMap = new VanceAvgFxRateMap();
```

**Static. Mutable. Unsynchronised.** Seeded at `@PostConstruct` from `global_forex_rate` (which has a 30-minute TTL) and mutated by the cron thread on every cycle.

Consequences:
- The worker **must** be a single instance. This is the deepest reason `A1` and `A10` exist.
- After a restart, if `global_forex_rate` is empty the average starts at 0, `isFxRateAboveThreshold` short-circuits to `false` (`if (currentAverage == 0) return false`), and **smoothing is silently disabled until the window refills** — up to 5 minutes of unsmoothed rates with no alert.
- It makes `VanceFxRateServiceImpl` awkward to unit-test, which is part of why it has no tests.

## 19.5 The peak-rate check scales with an unbounded collection

`fx.worker.peak_rate_check_job` — mean **13.738 s**, max **55.177 s**, against a 10-minute `fixedDelay`. Each run does four `getPeakRateStats` aggregations (`$match` + `$group`) over 30 days of `forex_rate`.

`forex_rate` has **no TTL and no archival** and receives ~17,280 writes/day per active pair, forever. The aggregation window is fixed at 30 days, so the *scanned* set is bounded by write rate — but the collection's total size, index size and working set are not. Add a currency pair and this job's cost rises proportionally.

**Watch:** `max:fx_worker.fx_worker_peak_rate_check_job_seconds_max{env:prod}`. **Nothing alerts on it today.**

## 19.6 Three Datadog service names per service

> 🔄 **Obsolete (2026-12-21):** the Dockerfiles no longer set `DD_SERVICE` or any `DD_*` value, and the OpenMetrics labels are gone (`5d47e0e3`).

| Service | `DD_SERVICE` (Dockerfile) | OpenMetrics namespace | Monitors / APM use |
|---|---|---|---|
| api-server | `fx-api` | `fx_api` | **`fx-api-service`** |
| worker | `fx_worker` | `fx_worker` | **`fx-worker-service`** |
| market-rate (prod) | `fx-market-rate` | `fx_market_rate_service` | **`fx-market-rate-service`** |
| market-rate (**stage**) | `fx_market_rate_service` | — | — |

Note the prod/stage inconsistency for market-rate-service. The `service` tag on `fx_api.http_server_requests_seconds` carries **both** `fx-api` and `fx-api-service`. When writing a query, check which system you are querying: `trace.*` metrics use the hyphenated `-service` names; `fx_*.*` metrics use the namespace prefix.

## 19.7 The primary rate source is an undocumented Google endpoint

`POST https://www.google.com/finance/_/GoogleFinanceUi/data/batchexecute?rpcids=Ba1tad`, form-urlencoded, with **opaque per-pair entity ids** (`11bvvxtc_c` = GBP/INR) that are *not derivable from currency codes*. This is Google Finance's internal RPC, not a product API. There is no contract, no SLA, no versioning and no support channel.

Mitigations that exist: the response self-describes the pair (base/quote at field index 8), so the parser is decoupled from the id map (§2.4 of the re-arch doc); the paid vendors provide a fallback for the 5 critical pairs.

Mitigations that do not exist: nothing detects a **format change** distinctly from an outage — both surface as `FxServiceException(SERVER_ERROR)` from `GoogleFxClientImpl`. And 16,904 requests/day to an unofficial endpoint is a rate-limiting risk.

Finding an id for a new pair: `.claude/skills/find-fx-pair-id/SKILL.md`. Do **not** use set-diff heuristics — see the "Banco Santander red herring" in `multi-diaspora-fx-rearch.md` §7.4.

## 19.8 goblin-service has no timeout budget

> 🔄 **Partly fixed (2026-12-21):** the new rate-page goblin calls (`GOBLIN_RATE_PAGE`) have a 1 s budget and 0 retries. `GoblinServiceClient`, which `/rate-intelligence` uses, still runs on the shared 15 s default.

`/rate-intelligence` calls goblin-service synchronously on the shared **15-second** `default-rest-template`. Measured p99: **191.54 ms** — the largest single component of the endpoint's 263.77 ms p99, and consistent with the 16.5 s max observed on that endpoint.

prediction-service, whose failure mode is identical (hide a card), *does* have a 3-second budget and a documented rationale. Giving goblin the same treatment is a ~10-line YAML change:

```yaml
rest-template:
  rest-templates:
    GOBLIN_SERVICE:
      socket: { so-timeout-seconds: 3 }
      pool:   { max-total: 20, default-max-per-route: 20, evict-idle-connections-minutes: 1 }
      timeout:
        connection-request-timeout-seconds: 2
        response-timeout-seconds: 3
        retry-attempts: 0
```
(plus wiring `GoblinServiceClient` to that `RestTemplateConfigType`).

## 19.9 A 93.6-second read-API request

`max:fx_market_rate_service.market_rate_read_request_seconds_max{env:prod}` = **93.642 s** over 30 days. `GET /v1/ticks/range` caps `limit` at 10,000 rows but places **no bound on the time window**, so a wide range over a dense RIC can scan a very large slice of a time-series collection. Add a max-window guard or a query timeout.

## 19.10 Unauthenticated admin endpoints

Eleven endpoints under `/admin/**` have no auth annotation and bypass JWT by path — including `POST /admin/feature-flag`, which can pin an arbitrary customer-facing exchange rate, with **no audit trail**. Full list in [§8.3](#83-admin-endpoints-fx-api-service). This is the top security finding in this document.

## 19.11 Credentials committed to git

SonarQube username/password in `api-server/build.gradle`; a `goblin-service.admin-token` UUID in both `api-server` and `worker` base `application.yaml`. See [§16.2](#162-secrets-management). Rotate.

## 19.12 The customer-facing rate is a 32-bit Float

`vance_fx_rate.vance_rate` and every DTO carrying it are `Float` (~7 significant digits). The tick pipeline deliberately uses `Decimal128` and its javadoc says "NEVER Double". The two halves of the same service disagree about how to represent money. See [§12.13](#1213-money-handling-and-rounding).

## 19.13 Method names that are the wrong way round

`RecentFxRatesjob.schedulerSeedFxRatesEveryXMinutes` runs **every 2 hours**; `…EveryXHours` runs **every 10 minutes**. Both write to the collection whose name matches the *other* method. The net data is correct; the names are not. Fixing one without the other silently swaps the resolution of two history series. See [§7.4.1](#741-rate-history-family).

## 19.14 Deploys skip tests

> 🔄 **2026-12-21:** the `-x test` flag left with the ECS workflows. The EKS builds run shared-lib `build.yaml@main`, and whether it runs tests is not in this repo. `tests.yml` still excludes `:market-rate-service:test`, and it now uses CodeArtifact with `id-token: write`.

Every deploy workflow runs `./gradlew clean build -x test`. The only gate is `tests.yml` on PRs, which **excludes `:market-rate-service:test`** — the module with 63 of the repo's 109 tests. A direct push to `master` deploys untested.

## 19.15 Log volume

1.69M DEBUG events/day on fx-api (from `logging.level.org.springframework.web: DEBUG` in the **base** profile), 1.01M INFO and **60,747 WARN/day** on the worker. At 42 warnings a minute, WARN carries no signal. See [§12.5](#125-logging-conventions).

## 19.16 Deprecated code still in the hot path

| Item | Status |
|---|---|
| `RedisPersistenceObserver` | `@Deprecated(forRemoval = true)` — **still runs every 5 s**, still writes the INR-only V2 key. Frozen per decision D7 until consumers migrate. |
| `FxRatesEvent.payload` | `@Deprecated(since = "multi-diaspora slice 5")` — still dual-written. Three coordinated `TODO(slice-5-dual-write-cleanup)` sites. **Cleanup signal:** when the consumer WARN `"received legacy Currency-keyed FxRatesEvent.payload"` stops appearing in prod. |
| `vance_fx_rate.actual_rate`, `.max_allowed_fluctuation` | `@Deprecated` columns, still written on every cycle |
| `vance_fx_rate.is_polling_enabled` | Written on insert, **never read** |
| `vance_fx_rates_config` (v1 flag) | Declared in `FeatureFlagName`, **read by nothing** |
| `/rates/{base}`, `/admin/rates/{base}`, `/admin/vance-fx-rates`, `/admin/vance-rates/{cur}`, `/admin/market-rates`, `/admin/fx-rates/get-and-sync` | All `@Deprecated` v1 INR-only contracts — **and all still carry essentially all the traffic**, because no client has moved to `/v2` |
| `[DEPRECATED][P1] FX API — GET /alert Error Rate` monitor | Permanently **No Data**. Delete it. |

## 19.17 Smaller footguns

- **`/rates/{baseCurrency}` ignores its path parameter** — it is overwritten from the caller's country.
- **`ExchangeRateV2Res.provider` is hard-coded to `"custom_rates"`** regardless of the real provider, and `{quoteCurrency}` is ignored (INR pinned).
- **`rate_info` is documented as `"max"|"stable"|"min"`** but only ever returns `"High Rates"` or `null`.
- **`MDC` `app_platform` / `app_version_name` / `app_version_code` contain header *names*, not values** — useless for log filtering. See [§11.6](#116-a-requests-mdc-lifecycle).
- **`@Cacheable` on the `void` `syncFxRates()`** caches `null`; its only effect is a 5-second debounce.
- **`FeatureFlagsEntity` uses the Mongo `@Indexed` annotation on a JPA entity** — Hibernate ignores it.
- **`forex_rate`'s unique index `{baseCurrency, time}` is not pair-aware** — a latent collision the moment two quotes share a base (i.e. when PHP activates).
- **MD5 verification is disabled** on Tick History downloads.
- **`server.error.include-stacktrace: ON_PARAM`** — `?trace=true` returns a stack trace.
- **`market_rate_tick_lag` has no `source` tag**, so you cannot attribute the 22.6-hour maximum to RTO vs backfill.
- **The worker's error-rate anomaly monitor queries `trace.servlet.request.*`**, but the worker's work is `trace.scheduled.call.*`.
- **The DLQ has a standing depth** (7-day avg 0.362, max 2) below the alert threshold — nobody has drained it.
- **Alert thresholds (±2%, 3% peak proximity, 24h/6h cooldowns) are compile-time constants**, unlike every other threshold in the service.
- **No index covers the EVENT_BASED / PEAK_RATE eligibility queries** on `rate_intelligence_alerts`.
- **`goblin-service.base-url` is plain HTTP** in the base profile.
- **Stage uses one Slack channel for two alert types.**
- **Prod Kafka brokers are hardcoded** in `application-prod.yaml`.
- **Two parallel deploy paths for fx-api** (ECS and EKS), only one of which has path filters.

## 19.18 The things I'd tell you over coffee

1. **Read the comments before you change any config.** This codebase's comments are unusually load-bearing — the `bulk-window-overrides` block encodes an OOM post-mortem, the resilience4j excludes encode four context-load failures, the `prediction-service.base-url` empty default encodes a reasoned decision about failure visibility. Deleting a "redundant" comment here deletes institutional memory.
2. **`documents/multi-diaspora-fx-rearch.md` is the single most valuable file in the repo.** Seventeen numbered decisions with rationale, plus a "verified facts — do not re-derive" section. Read it before proposing any architectural change.
3. **The worker is the whole product and it is one pod with a 512 MiB heap.** Everything else can be restarted, scaled or degraded. The worker cannot.
4. **The rate is `Float` and the ticks are `Decimal128`.** Somebody eventually has to reconcile that.
5. **`master` and `pre-prod` have diverged.** Always check.
6. **Almost everything catches, logs and continues.** That is why the error metrics look perfect and there are still ~34 ERROR log lines a day. When you're debugging, grep the logs before you trust the dashboards.
7. **The `/v2` API surface has zero traffic.** All the pair-aware work is deployed and unused, because PHP corridors are still `active: false`. That is a lot of built-and-waiting code.
8. **Traffic grew 2.6× in the 30 days I measured.** Any capacity number in this document is already conservative.

---

# 20. Onboarding path for a new joiner

## 20.1 Reading order

**Day 1 (≈2 hours).** [§1](#1-the-service-in-one-page) → [§2](#2-business--domain-context) → skim [§3](#3-glossary) → [§4](#4-where-this-service-sits-system-context) → **[§10.1](#101-flow--the-5-second-rate-pipeline-the-heartbeat) in full, twice** → [§13.12](#1312-what-a-normal-tuesday-looks-like) and [§13.13](#1313-what-an-incident-looks-like).

**Week 1.** [§5](#5-architecture-overview) → [§6](#6-codebase-tour) → [§7](#7-data-layer) → [§8](#8-api-surface) → [§9](#9-async-surface-queues-events-schedulers) → the rest of [§10](#10-core-flows-deep-dives) → [§15](#15-operations--runbook). Then read `documents/multi-diaspora-fx-rearch.md` end to end.

**Month 1.** [§11](#11-state-machines--lifecycles) → [§12](#12-cross-cutting-concerns) → [§14](#14-failure-modes--resilience) → [§16](#16-security-privacy--compliance) → [§17](#17-environments-config--deployment) → [§18](#18-testing) → [§19](#19-known-issues-tech-debt--gotchas). Then `documents/MVP1_ARCHITECTURE.md` and the `docs/superpowers/specs/` phase plans if you will touch market-rate-service.

## 20.2 Goals

**By end of day 1** you can: explain in plain English what the service does and what breaks without it; name the three deployables and what each is for; describe the 5-second pipeline from Google to Redis; open all four dashboards; and find the freshness gauge.

**By end of week 1** you have: run all three services locally with the boot scripts; run the test suite (with colima if you're on a recent Docker Desktop); traced one real request through Datadog APM end to end; read a `vance_fx_rate` row and explained its `effective_provider` and `remarks`; and shadowed one alert firing.

**By end of month 1** you have: shipped a change through `pre-prod` to `master`; taken a page and used [§15.4](#154-alert-response-guide); added one metric or one test; and can answer every question in [§20.4](#204-self-check-questions) without looking.

## 20.3 Three good starter tasks

### 1. Add the effective-provider gauge (small, high value)

Fixes [§19.3](#193-a-dashboard-documents-a-metric-that-does-not-exist). In `VanceFxRateServiceImpl.saveAndGetAllVanceRates`, register a multi-gauge `fx.vance.effective_provider` tagged `{pair, provider}`, set to 1 for the active provider and 0 for the others. Then add a panel to the *Rate Source Switching* dashboard (whose description already claims this metric exists) and an alert for "a pair has been on `custom_rates` for more than N hours".

**You will learn:** the rate pipeline's write path, Micrometer multi-gauges, the metric-name mangling chain (`fx.vance.x` → `fx_vance_x` → `fx_worker.fx_vance_x`), and Datadog dashboards.

### 2. Unit-test `VanceFxRatesCalculator` (medium, highest value in the repo)

The class that decides the published exchange rate has **no tests** and is pure static with no I/O — every input is a parameter. Write a table-driven test covering all nine branches of the decision tree in [§10.1](#101-flow--the-5-second-rate-pipeline-the-heartbeat): custom wins; sustaining; force-enabled; stale market; google-null + previously-market; google-null + vance stale; google-null + vance fresh; deviation above the upper bound; deviation below the lower bound; and the two null-returning cases.

**You will learn:** the provider-selection logic in complete detail — which is the single most important thing to understand in this service.

### 3. Give goblin-service a timeout budget (small, real production impact)

Fixes [§19.8](#198-goblin-service-has-no-timeout-budget). Add a `GOBLIN_SERVICE` entry to `rest-template.rest-templates`, mirroring `PREDICTION_SERVICE`, and wire `GoblinServiceClient` to it. Verify by watching the `/rate-intelligence` p99 (currently 263.77 ms) and the goblin span p99 (191.54 ms).

**You will learn:** `RestTemplateConfigManager`, per-client HTTP budgets, graceful degradation, and how to prove a latency change with APM.

## 20.4 Self-check questions

1. A customer in the UK opens the app. Which endpoint serves the rate on the home screen, and which one serves the chart?
2. Name the three sources a rate can come from, in priority order, and one condition that selects each.
3. Google returns 110.02 when the 5-minute average is 108.44 and the threshold is 0.5%. What rate does the customer see, and what is stored in `raw_google_rates`?
4. Google returns 106.00 in the same situation. What does the customer see? Why is the answer different?
5. Why must the worker run as exactly one instance? Name the specific field.
6. Redis goes down. Which fx-service alert fires, and why do all the golden signals stay green?
7. What does `fx.vance.rate_freshness_seconds` measure, what is its normal value, and at what value does it page?
8. `POST /admin/feature-flag` — who is allowed to call it?
9. Where does the list of currency pairs live, and how long does an activation take to reach every pod?
10. Which collection grows forever with no TTL, and which job's cost grows with it?
11. Why is the RTO tick dedup key based on prices rather than `sourceReference`?
12. `GET /rate-intelligence` p99 is 264 ms. Which downstream call dominates that, and what would you change first?
13. What does `remarks = "sustaining market rates until threshold is reached"` tell you?
14. You need to stop a visibly wrong rate right now. What do you do, and how long does it take?
15. Which branch is deployed to production, and how do you check whether the code you are reading is live?
16. Why does `market-rate-service` scan only `tech.vance.shared.marketrate` and not `tech.vance.shared`?
17. Why is `market-rate.backfill.progress.bulk-window` `PT6H` rather than `P1M`?
18. `/rates/AED` is called by a user whose country is `GB`. What currency's data comes back?

*(Every answer is in this document. Sections: 1→§8.2/§10.5; 2→§10.1; 3-4→§10.1 "Why it's built this way"; 5→§19.4; 6→§14.2; 7→§13.8; 8→§8.3; 9→§7.3.2/§10.15; 10→§7.4.1/§19.5; 11→§10.10; 12→§10.5; 13→§10.1; 14→§15.6; 15→§19.1; 16→§5.1; 17→§10.12; 18→§8.2.)*

## 20.5 Who to ask about what

❓ **Unverified — this table needs filling in by the service owner.** What the repo tells us:

| Topic | Signal from the repo |
|---|---|
| Ownership / on-call | Every monitor is tagged `team:platform` and pages `pagerduty-vance-core-prod-london-01-fx-api-service` |
| Alert channel | `#core-ex-prod-alerts-p0`; anomalies → `slack-anomaly-alerts` |
| Recent contributors | Merged PRs on `pre-prod` reference `Vance-Club` authors; monitor `creator` fields name specific people |
| Multi-diaspora re-arch | `documents/multi-diaspora-fx-rearch.md` — the authoritative decision record |
| market-rate-service / LSEG | `documents/MVP1_ARCHITECTURE.md`, `documents/LSEG_*.md`, `docs/superpowers/specs/2026-05-*` |
| Mongo time-series provisioning | `documents/PROD_MONGO_TS_SETUP.md` — a DBA-owned procedure |
| Currency onboarding | `documents/currency-config-sop.md` + `.claude/skills/manage-currency-config/` |
| goblin-service, user-service, prediction-service | Separate repos in `/Users/apple/code/java` |

---

# 21. Open questions / needs verification

Everything below could not be determined from the code or telemetry available. Grouped by who can answer it.

## For the service owner / team lead
1. **Who owns this service and what is the on-call rotation?** Monitors say `team:platform`; there is no human roster in the repo.
2. **Is `pre-prod` intended to ship?** It is 35 commits ahead of `master`, including the fix for the double-notification risk in [§19.2](#192-the-legacy-daily-alert-cron-is-documented-as-off-but-is-running-in-prod).
3. **Is the legacy daily-alert cron deliberately still live in prod,** or is that an un-shipped fix? How many users currently have both a legacy `DAILY_ALERT` and a mirrored `EVENT_BASED` alert?
4. **What is the ECS → EKS migration state for fx-api-service?** Metrics show both `platform:ecs` and `platform:eks` and there are two active deploy workflows. Which serves production traffic?
5. **Release cadence** — is the batched `pre-prod` → `master` model intentional?

## For the platform / infrastructure team
6. **SQS queue attributes** — visibility timeout, `maxReceiveCount`, batch size and redrive policy for all three queues. None is in this repo or any IaC in it.
7. **Is there any autoscaling** on the fx-api ECS service or EKS deployment? Pod count varies 3→5 but correlates with deploys.
8. **Encryption at rest** for RDS, MongoDB and ElastiCache; **TLS in transit** for all three. Two branches (`chore/redis-ssl`, `chore/https`) suggest in-flight work.
9. **Is `goblin-service.base-url` HTTPS in prod?** The base profile uses plain `http://`.
10. **Where is the ECS task definition / Helm chart?** Not in this repo — CPU/memory limits, replica counts and health-check config are invisible here.
11. **MongoDB `appserver` cluster** — version, sizing, backup policy, replica configuration. `market_rate_ticks` requires MongoDB ≥ 5.0.

## For the DBA
12. **Actual index list** for every Mongo collection. Decision D6 warns that annotation TTLs may diverge from real cluster indexes — verify with `getIndexes()`.
13. **Is there a `user_id` index on `rate_alerts`?** None is declared on the entity.
14. **Current document counts and storage size** for `forex_rate`, `market_rate_ticks`, `market_rates_history`, `vance_rate_snapshots`.
15. **Does MySQL `feature_flags.feature_name` actually have a unique key?** The entity uses the *Mongo* `@Indexed` annotation, which Hibernate ignores.
16. **Is there an archival plan** for the four collections that grow forever?

## For compliance / legal
17. **Regulatory retention requirements** for quoted FX rates. The 10-year tick retention is "per PRD" but the PRD is not in-repo.
18. **Does GDPR/DPDP erasure reach the local `user` mirror table** and the two alert collections? No deletion path exists in this service.
19. **Is `user_id` in every log line** acceptable under the current DPA and log-retention policy?

## For downstream consumers
20. **What does `goblin-service` do when `GLOBAL_:vance_fx_rates_v3` is missing** — fail the order, or use a stale value? This determines the true blast radius of a Redis outage.
21. **Who consumes `GLOBAL_:fx_rate_goblin`,** and who writes it? No writer for that key was found on this branch.
22. **Who consumes the Kafka topic `prod-events-rate-alerts`?**
23. **Are there any `/v2` API consumers planned?** All `/v2` endpoints have zero traffic.

## Technical unknowns from telemetry
24. **What caused `market_rate_tick_lag` to reach 81,347 s (22.6 hours)?** The metric has no `source` tag, so RTO vs backfill cannot be distinguished. Adding the tag is the fix.
25. **What caused `market_rate_read_request_seconds_max` to reach 93.6 s?** Likely a wide `/range` query; needs a per-endpoint breakdown to confirm.
26. **What caused `hikaricp_connections_pending` to reach 30 on fx-api?** The H2 startup seed is the leading hypothesis; confirm by correlating with pod start times.
27. **Why is the market-rate latest-tick cache hit rate effectively zero** (0.23 hits/day)?
28. **Is the LSEG Tick History backfill complete, or stalled?** No backfill chunk metrics exist for the 30-day window. Check `GET /v1/admin/rics`.
29. **What is the current distribution of `effective_provider` across pairs?** Not measurable — see [§19.3](#193-a-dashboard-documents-a-metric-that-does-not-exist).
30. **How many alerts actually fire per day?** Not measurable — see [§10.7](#107-flow--rate-intelligence-alerts-three-types).
31. **What is generating 60,747 WARN/day on the worker?** The metric is not tagged by logger.
32. **Does `PUT /alert/{alert-id}` verify ownership?** `validateUpdateRateAlert(rateAlert, request)` does not obviously receive the caller's id.
33. **What are the MoEngage `EventQueueManager.offer` semantics** on a full queue or a MoEngage outage? Owned by `monitoring-commons`.

---

# 22. Appendices

## 22.1 Schema DDL (reconstructed)

> ❓ **Unverified:** there is no DDL, migration file or schema dump in this repository. The following is **reconstructed from the JPA entity annotations** (`ddl-auto: none`, so Hibernate never generated it). Column types are the natural mapping for the Java types; **verify against the live schema before relying on this.**

```sql
-- MySQL (primary datasource) --------------------------------------------------

CREATE TABLE vance_fx_rate (
  id                          BIGINT       NOT NULL AUTO_INCREMENT,
  base_currency               VARCHAR(8),
  quote_currency              VARCHAR(8)   NOT NULL,
  vance_rate                  FLOAT,
  actual_rate                 FLOAT,                  -- @Deprecated
  max_allowed_fluctuation     FLOAT,                  -- @Deprecated
  is_polling_enabled          BOOLEAN      NOT NULL,
  time                        BIGINT,
  fetched_at_time             BIGINT,
  normalized_google_rates     FLOAT,
  raw_google_rates            FLOAT,
  market_rates                FLOAT,
  custom_rates                FLOAT,
  effective_provider          VARCHAR(32),
  remarks                     TEXT,
  google_rate_last_changed_at BIGINT,
  created_at                  TIMESTAMP,
  modified_at                 TIMESTAMP,
  optlock                     INTEGER      NOT NULL DEFAULT 0,
  PRIMARY KEY (id),
  UNIQUE KEY uk_vance_fx_rate_pair (base_currency, quote_currency)
);

CREATE TABLE feature_flags (
  id            BIGINT NOT NULL AUTO_INCREMENT,
  feature_name  VARCHAR(255),
  is_enabled    BOOLEAN,
  feature_value TEXT   NOT NULL,
  PRIMARY KEY (id)
  -- NOTE: uniqueness on feature_name is declared with the MONGO @Indexed annotation,
  --       which Hibernate ignores. Verify whether a real unique key exists.
);

CREATE TABLE rate_logging (
  id              BIGINT NOT NULL AUTO_INCREMENT,
  send_amount     DECIMAL(19,2),
  source_currency VARCHAR(8),
  fx_rate         VARCHAR(64),
  receive_amount  DECIMAL(19,2),
  target_currency VARCHAR(8),
  explicit_fee    DECIMAL(19,2),
  provider        VARCHAR(64),
  extras          VARCHAR(255),
  created_at      TIMESTAMP,
  modified_at     TIMESTAMP,
  optlock         INTEGER NOT NULL DEFAULT 0,
  PRIMARY KEY (id)
);

CREATE TABLE rate_logging_config (
  id                BIGINT NOT NULL AUTO_INCREMENT,
  source_currency   VARCHAR(8),
  target_currency   VARCHAR(8),
  send_amount       DECIMAL(19,2),
  country           VARCHAR(8),
  acquirer_settings JSON,          -- AcquirerSettingListJsonConverter
  competitor_filter JSON,          -- StringListJsonConverter
  last_sync_date    DATETIME,
  sync_period_hours VARCHAR(16),
  created_at        TIMESTAMP,
  modified_at       TIMESTAMP,
  optlock           INTEGER NOT NULL DEFAULT 0,
  PRIMARY KEY (id)
);

CREATE TABLE user (
  id             BIGINT NOT NULL AUTO_INCREMENT,
  user_id        VARCHAR(64),
  code           VARCHAR(64),
  phone_no       VARCHAR(32),
  name           VARCHAR(255),
  nick_name      VARCHAR(255),
  email          VARCHAR(255) UNIQUE,
  country        VARCHAR(8),
  create_date    TIMESTAMP,
  modify_date    TIMESTAMP,
  is_plus91_user BOOLEAN,
  PRIMARY KEY (id)
);

-- H2 in-memory (secondary datasource, created by hbm2ddl.auto=update) ----------
-- Five identical tables: fx_rate_one_day_mem, fx_rate_five_days_mem,
-- fx_rate_one_month_mem, fx_rate_six_months_mem, fx_rate_one_year_mem

CREATE TABLE fx_rate_one_day_mem (
  id             BIGINT NOT NULL AUTO_INCREMENT,
  base_currency  VARCHAR(8),
  quote_currency VARCHAR(8) NOT NULL,
  time           BIGINT     NOT NULL,
  rate           FLOAT,
  PRIMARY KEY (id),
  UNIQUE KEY idx_base_currency_quote_currency_time (base_currency, quote_currency, time)
);
```

```javascript
// MongoDB — indexes declared on entities (api-server / worker collections).
// NOTE: spring.data.mongodb.auto-index-creation is NOT set for api-server/worker,
// so these are NOT created automatically. Create them by hand.

db.global_forex_rate.createIndex({baseCurrency: 1, time: 1}, {unique: true});
db.global_forex_rate.createIndex({baseCurrency: 1});
db.global_forex_rate.createIndex({time: 1}, {expireAfterSeconds: 1800});

db.forex_rate.createIndex({baseCurrency: 1, time: 1}, {unique: true});
db.forex_rate.createIndex({baseCurrency: 1});
db.forex_rate.createIndex({time: 1});

db.market_rates.createIndex({provider: 1, fromCurrency: 1, toCurrency: 1}, {unique: true});
db.market_rates_history.createIndex({fromCurrency: 1, createdAt: -1});
db.market_rates_history.createIndex({createdAt: -1});
db.market_rates_converter_history.createIndex({fromCurrency: 1, createdAt: -1});
db.market_rates_converter_history.createIndex({createdAt: -1});

db.vance_rate_snapshots.createIndex({baseCurrency: 1, created_at: -1});
db.vance_rate_snapshots.createIndex({effectiveProvider: 1, created_at: -1});
db.vance_rate_snapshots.createIndex({created_at: -1}, {expireAfterSeconds: 2592000});

db.rate_intelligence_alerts.createIndex({user_id: 1, alert_type: 1},
    {unique: true, name: "user_alert_type_idx"});
db.rate_intelligence_alerts.createIndex(
    {alert_type: 1, enabled: 1, calendar_start_day: 1, calendar_end_day: 1},
    {name: "time_sensitive_cron_idx"});

db.simulator_event_configs.createIndex({event_key: 1}, {unique: true, name: "event_key_idx"});

db.backfill_progress.createIndex({source: 1, ric: 1}, {unique: true, name: "progress_source_ric"});
db.backfill_progress.createIndex({mode: 1, filledThrough: 1}, {name: "progress_picker"});
db.backfill_progress.createIndex({nextAttemptAt: 1});

db.lseg_backfill_runs.createIndex({jobId: 1});
db.lseg_backfill_runs.createIndex({ric: 1});
db.lseg_backfill_runs.createIndex({status: 1});

// market_rate_ticks / market_rate_ticks_outbox are created OUT OF BAND — run
// documents/mongo/market_rate_ticks_provision.js. The service only verifies them.
db.createCollection("market_rate_ticks", {
  timeseries: {timeField: "dateTime", metaField: "meta", granularity: "seconds"},
  expireAfterSeconds: 315360000     // 3650 days
});
db.market_rate_ticks.createIndex(
  {"meta.source": 1, "meta.ric": 1, dateTime: -1, sourceReference: 1},
  {name: "idem_source_ric_time_ref"});
db.createCollection("market_rate_ticks_outbox");
db.market_rate_ticks_outbox.createIndex({ingestedAt: 1},
  {name: "outbox_ttl_ingestedAt", expireAfterSeconds: 259200});   // 72h
```

## 22.2 Full feature-flag reference

### `fx_pair_registry`

```json
{
  "entries": [
    {"from": "USD", "to": "INR", "google_id": "11bvvzjvx_", "active": true},
    {"from": "GBP", "to": "INR", "google_id": "11bvvxtc_c", "active": true},
    {"from": "AED", "to": "INR", "google_id": "11bvvzng6m", "active": true},
    {"from": "CAD", "to": "INR", "google_id": "11bvvzm0wn", "active": false},
    {"from": "EUR", "to": "INR", "google_id": "11bvv_1z38", "active": false},
    {"from": "AUD", "to": "INR", "google_id": "11bvvzbhy2", "active": false},
    {"from": "SGD", "to": "INR", "google_id": "11bvvzmmgs", "active": false},
    {"from": "USD", "to": "PHP", "google_id": "11bvvzxg_d", "active": false},
    {"from": "AED", "to": "PHP", "google_id": "11bvvzdsjh", "active": false},
    {"from": "GBP", "to": "PHP", "google_id": "11bvvzsxcx", "active": false}
  ]
}
```
*(Values from the seed script `documents/insert-fx-pair-registry.sql`. ❓ **Unverified** whether the live prod flag still matches — three pairs active in the seed is consistent with the ~3 active pairs implied by the pipeline's Mongo write volume.)*

Consumed by `FxRatesConfigManager.getActivePairs()` / `.getGooglePairCode(pair)` and by `FxPairAdminService`. Validated at boot: every entry must have a non-blank `google_id` or the pod refuses to start.

### `vance_fx_rates_config_v2`

```json
{
  "custom_rates": {
    "currencies": [
      {"from": "GBP", "to": "INR", "enabled": false, "fx_rate": null}
    ]
  },
  "market_rates": {
    "staleness_threshold": 30,
    "vance_rates_staleness_threshold": 15,
    "sustain_rates_after_switching_for_minutes": 10,
    "currencies": [
      {"from": "GBP", "to": "INR", "force_enabled": false,
       "allowed_deviation_lower_bound": 0.005, "allowed_deviation_upper_bound": 0.005}
    ]
  },
  "google_rates": {
    "staleness_check_enabled": true,
    "staleness_threshold_in_seconds": 300,
    "max_allowed_deviation_from_average": 0.005,
    "average_rates_time_span_in_minutes": 5
  }
}
```

| Field | Code default | Effect |
|---|---|---|
| `custom_rates.currencies[].enabled` + `.fx_rate` | disabled, empty set | **Highest priority.** A pinned rate wins unconditionally. |
| `market_rates.staleness_threshold` | **30** min | A vendor rate older than this is rejected |
| `market_rates.vance_rates_staleness_threshold` | **15** min | When Google is absent, how old the stored Vance rate must be before switching to the vendor |
| `market_rates.sustain_rates_after_switching_for_minutes` | *(no code default)* | Stickiness window after switching to the vendor rate |
| `market_rates.currencies[].force_enabled` | — | Force the vendor rate for this pair |
| `market_rates.currencies[].allowed_deviation_{lower,upper}_bound` | — | Asymmetric switch thresholds. `lower` applies when Google is **below** the vendor. |
| `google_rates.max_allowed_deviation_from_average` | **0.005** (0.5%) | Sharp-peak threshold — **upward only** |
| `google_rates.average_rates_time_span_in_minutes` | **5** | Rolling-window size |
| `google_rates.staleness_check_enabled` / `.staleness_threshold_in_seconds` | `true` / `300` | ⚠️ Bound but **not read** by `VanceFxRatesCalculator` or `VanceFxRateServiceImpl` on this branch — Google staleness is handled by the `market_rates`-timestamp comparison instead |

Defaults come from `VanceFxRatesConfig.buildDefault()`, `MarketRatesConfig.buildDefault()` and `GoogleRatesConfig.buildDefault()` and apply if the flag is missing.

### `rate_alert_config`

```json
{
  "band_percentage": 10.0,
  "default_rate_percentage": 0.0,
  "corridors_based_default_rate_percentage": {"GBP": 1.5, "AED": 1.0}
}
```
Fallbacks in code: `band_percentage` 10.0, `default_rate_percentage` 0.0. Drives the alert slider bounds — see `RateAlertBandResolver` in [§10.5](#105-flow--rate-intelligence-get-rate-intelligence).

### `vance_fx_rates_config`

Declared in `FeatureFlagName` but **not read by any code on this branch**. Legacy v1.

## 22.3 Message schemas

```json
// FxRatesEvent → fx-rates-consumer-prod-01.fifo
{
  "type": "GOOGLE_RATES_PUBLISHED",
  "time_stamp": 1788285600123,
  "payload":         { "GBP": {"time": 1788285597, "rate": 108.51} },     // DEPRECATED, INR-only
  "payload_by_pair": { "GBP-INR": {"time": 1788285597, "rate": 108.51} }  // canonical
}
```
```json
// FxSyncRequestEvent → fx-sync-request-prod-01.fifo
{ "requestId": "…", "timestamp": 1788285600123, "source": "admin-api" }
```
```json
// eventbus envelope (tech.vance.commons.eventbus.dto.Event)
{
  "id": "9f2c…",
  "event_name": "fx_rate.gbp_inr",       // or peak_rate.gbp_inr
  "entity_id": "GBP",
  "entity_type": "FX_RATE",              // or PEAK_RATE
  "payload": "<serialised RateIntelligenceEvent>"
}
// decoded payload:
{ "type": "GBP_INR_RATE", "user_id": null, "currency": "GBP", "rate": 108.4231, "timestamp": 1788285600123 }
```
```json
// MoEngage action (via EventQueueManager, monitoring-commons)
{
  // 🔄 2026-12-21: TARGET_RATE_NEAR / _REACHED / _BREACHED and DAILY_RATE_UPDATE replace RATE_ALERTS
  "action": "<TARGET_RATE_NEAR | TARGET_RATE_REACHED | TARGET_RATE_BREACHED | DAILY_RATE_UPDATE | ALL_TIME_HIGH_RATE_ALERT.event | TIME_SENSITIVE_RATE_ALERT.event>",
  // Target and daily alerts (RateAlertSender.java:115-137). Rates are strings with 2 decimals.
  "attributes": { "user_id": "…", "alert_type": "…", "currency": "GBP", "current_rate": "126.60", "target_rate": "…" }
  // First edition (RATE_ALERTS): { "user_id": "…", "rate": 108.42, "currency": "GBP", "sub_event": "…" }
}
```

## 22.4 Error-code table

Full table in [§8.6](#86-error-taxonomy).

## 22.5 External links

| Resource | Link |
|---|---|
| Repository | `https://github.com/Vance-Club/fx_service_V2` |
| FX API dashboard | https://app.datadoghq.eu/dashboard/94c-3vd-gpd/fx-api-service---application-performance |
| FX Worker dashboard | https://app.datadoghq.eu/dashboard/e94-xn2-8x8/fx-worker-service---application-performance |
| fx-service Performance dashboard | https://app.datadoghq.eu/dashboard/njh-sxu-jvb/fx-service---performance-dashboard |
| Rate Source Switching dashboard | https://app.datadoghq.eu/dashboard/jh7-57m-5qw/fx-worker---rate-source-switching-business-observability |
| ECR — api | `383313560245.dkr.ecr.eu-west-2.amazonaws.com/vance-core/prod/london/01/fx-api-service` |
| ECR — worker | `…/vance-core/prod/london/01/fx-worker-service` |
| ECR — market-rate | `…/vance-core/prod/london/01/fx-market-rate-service` |
| ECS cluster | `vance-core-prod-london-01-backend-cluster` |
| EKS cluster (api) | `vance-core-prod-london-01-application-cluster` |
| SonarQube | `http://sonarqube-stg.vance.club:9000`, project `fx-service` |
| AWS SSO | `https://d-9c6744377a.awsapps.com/start/#/?tab=accounts` |
| Google Finance endpoint | `https://www.google.com/finance/_/GoogleFinanceUi/data/batchexecute?rpcids=Ba1tad` |
| LSEG DataScope | `https://selectapi.datascope.lseg.com/RestApi/v1` |

### In-repo documents worth reading

| File | Why |
|---|---|
| `documents/multi-diaspora-fx-rearch.md` | **The** decision record. D1–D17 with rationale, plus "verified facts — do not re-derive". |
| `documents/MVP1_ARCHITECTURE.md` | market-rate-service component diagram and deployment topology |
| `documents/PROD_MONGO_TS_SETUP.md` | Time-series provisioning and TTL-change procedure |
| `documents/currency-config-sop.md` | Adding/enabling a currency pair |
| `documents/LSEG_API_VALIDATION.md`, `LSEG_FIELD_LEGEND.md` | LSEG wire format |
| `documents/RTO_SNAPSHOT_CARRYFORWARD_TRD.md` | Why snapshot mode |
| `documents/rate-intelligence-inr-coupling-audit.md` | The remaining INR pins |
| `documents/MARKET_RATE_READ_API_CONTRACT.md` | Tick read API contract |
| `README_MARKET_RATE_HISTORY_API.md` | `POST /admin/market-rates/history` contract + validation rules |
| `docs/superpowers/specs/2026-05-*` | market-rate-service phase plans P0–P5 |
| `docs/superpowers/plans/2026-06-02-market-rate-outbox-cdc.md` | The CDC outbox design |
| `local-dev/README.md` | The boot-smoke harness |
| `SERVICE_DOCUMENTATION.md` | An older service doc, predating this one |

## 22.6 Changelog of this document

| Version | Date | Change |
|---|---|---|
| 1.0 | 2026-09-01 | Initial version. Code inspected on branch `pre-prod` at `7ce5b9cf`; production telemetry queried from Datadog EU over 2026-08-02 → 2026-09-01. Every metric value carries the query that produced it. |
| 1.1 | 2026-12-21 | Refresh against `master` @ `cbefcae0` (`7ce5b9cf..cbefcae0`, release PRs #316–#349). EKS-only deploy (§2.5, §15.1, §15.2, §17.1). Datadog agent removed and golden base image (§5.2, §12.6, §12.7, §17.2, §19.6). Rate-alert rebuild: target states, `DAILY_RATE`, peak rule, two new flags (§3, §7.3.2, §7.4.3, §9, §10.7, §12.8, §22.3). Rate page V2 endpoints and IA attributes (§8.2, §8.3). Aurora failover row (§14.1). Test counts (§18.1). §19.1 and §19.2 marked resolved, §19.8 partly fixed. Added §13.14. §13 telemetry was not re-queried. |

---

*End of document.*
