# rfi-service — Knowledge Transfer

**Service:** `rfi-service` · **Repo:** `Vance-Club/rfi-service` · **Language:** Java 21 / Spring Boot 3.5.12
**Document written:** 2026-09-01 (first edition: branch `pre-prod` @ `c12b34d`) · **Telemetry window:** 2026-08-02 → 2026-09-01 (Datadog `env:prod`)  
**Last updated:** 2026-12-21 · **Code state:** branch `main` @ `b08f8db` (`b08f8db849fe3b7692cf7db46215c57994e7ea58`, 2026-08-18)

> 🔄 **2026-12-21 refresh.** `main` has no commits after 2026-08-18, and `src/` on `main` is identical to `c12b34d`. So every class, flow, config and timeout fact in this document still holds. What changed is the branch and deploy story. `c12b34d` is fully merged into `main` (#23 on 2026-08-09, #25 on 2026-08-18). `main` now carries the ECS workflow, the `Dockerfile`, both EKS workflows and the Prometheus dependency, so every push to `main` triggers both the ECS and the EKS prod workflow. §5.1, §6, §12.6, §15.2, §17.3, §19.1 and Appendix F are corrected. [§13.12](#1312-performance--metrics--changes-since-2026-09-01) is new. The production figures in §13 were not re-queried. They still describe 2026-08-02 → 2026-09-01.

---

## Table of contents

| # | Section | Read on |
|---|---|---|
| 0 | [How to read this document](#0-how-to-read-this-document) | Day 1 |
| 1 | [The service in one page](#1-the-service-in-one-page) | Day 1 |
| 2 | [Business and domain context](#2-business-and-domain-context) | Day 1 |
| 3 | [Glossary](#3-glossary) | Day 1, then keep open |
| 4 | [Where this service sits](#4-where-this-service-sits-system-context) | Day 1 |
| 5 | [Architecture overview](#5-architecture-overview) | Day 1 |
| 6 | [Codebase tour](#6-codebase-tour) | Week 1 |
| 7 | [Data layer](#7-data-layer) | Week 1 |
| 8 | [API surface](#8-api-surface) | Week 1 |
| 9 | [Async surface](#9-async-surface-queues-events-schedulers) | Week 1 |
| 10 | [Core flows (deep dives)](#10-core-flows-deep-dives) | Week 1 |
| 11 | [State machines and lifecycles](#11-state-machines-and-lifecycles) | Week 1 |
| 12 | [Cross-cutting concerns](#12-cross-cutting-concerns) | Week 1 |
| 13 | [Production behaviour and metrics](#13-production-behaviour-and-metrics-datadog) | Week 1 |
| 14 | [Failure modes and resilience](#14-failure-modes-and-resilience) | Before first on-call |
| 15 | [Operations and runbook](#15-operations-and-runbook) | Before first on-call |
| 16 | [Security, privacy and compliance](#16-security-privacy-and-compliance) | Week 1 |
| 17 | [Environments, config and deployment](#17-environments-config-and-deployment) | Week 1 |
| 18 | [Testing](#18-testing) | Month 1 |
| 19 | [Known issues, tech debt and gotchas](#19-known-issues-tech-debt-and-gotchas) | Day 1 (seriously) |
| 20 | [Onboarding path](#20-onboarding-path-for-a-new-joiner) | Day 1 |
| 21 | [Open questions / needs verification](#21-open-questions--needs-verification) | Reference |
| 22 | [Appendices](#22-appendices) | Reference |

---

## 0. How to read this document

### The convention: explain first, then code

Every flow, component, table and config knob in this document is written in three beats, with these literal sub-headings:

- **What's happening (plain English)** — the story, in words you could say to someone on the support or product team. No class names.
- **How it works in code** — the same story mapped onto real files, line numbers, tables, queues and config values, walked through in execution order.
- **Why it's built this way** — the design reasoning, the constraint, the historical accident, and the thing that will bite you if you change it.

If you only read the plain-English beat of every section, you will still be able to reason about a production incident on this service. That is deliberate — you may not have repo access on day one.

### Callouts used

> ⚠️ **Gotcha:** a footgun. Something that behaves differently from how it reads.

> 💡 **Why:** design reasoning worth internalising.

> 🔥 **Incident risk:** this has caused, or could plausibly cause, a production problem.

> ❓ **Unverified:** inferred from code or telemetry rather than confirmed with a person or a system of record. Treat as a hypothesis.

### Ground rules I followed writing this

Every number in [§13](#13-production-behaviour-and-metrics-datadog) came from an actual Datadog query, and the query text is printed next to it. Where a thing is not instrumented, it says so explicitly rather than guessing. Where the code and the repo's own docs disagree, the code wins and the disagreement is flagged — there are several, and they are listed in [§19](#19-known-issues-tech-debt-and-gotchas).

### Day-1 reading path

Read §1, §2, §3, §4, §5, then §19. That is about forty minutes and gives you enough to sit in a standup. Everything else is reference you pull in when you need it. §20 has a fuller plan.

---

## 1. The service in one page

### What it does, in five sentences

When someone sends money abroad through Aspora (formerly Vance), the transfer sometimes gets stopped mid-flight because a compliance rule fired or the partner bank on the other end asked a question. At that point we need to go back to the customer and ask for something extra — a bank statement, a passport page, an explanation of who the recipient is. `rfi-service` is the system that keeps track of exactly that: what was asked for, who it was asked of, what they uploaded, whether an ops reviewer approved or rejected it, and whether the transfer is now clear to proceed. It does **not** do anything about the answer — it records the state change and shouts about it, and other systems listen and act. RFI stands for **Request For Information**.

### What breaks in the product if this service goes down

| Broken thing | Who notices | How bad |
|---|---|---|
| The "we need more documents" screen in the mobile app fails to load | Customers with a stuck transfer | High — the customer cannot unblock their own money |
| Customers cannot submit documents | Customers with a stuck transfer | High |
| Ops cannot approve or reject in AlphaDesk | Ops team | High — the review queue stops draining |
| No new RFIs can be raised | Compliance / partner-triggered transfers | High — transfers that need an RFI stall in `PROCESSING_DEAL_IN` |
| Order completion cannot auto-close its RFI | app-server | Low — the close call is fire-and-forget and idempotent; it can be replayed |

Money is not lost when this service is down. Money is *stuck*. Transfers that need an RFI sit in a holding state until the service comes back. That is bad — the customer's money is in limbo and support tickets spike — but nothing is irreversibly wrong.

### Top three responsibilities

1. **Own the RFI state machine.** One MongoDB document per order per RFI type, moving through `REQUESTED → SUBMITTED → VERIFIED` (with detours through `REJECTED`, `RE_OPEN`, `SENT_TO_PROVIDER`, `EXPIRED`, `FAILED`).
2. **Publish one event per state change.** Every status transition fires `rfi.updates` onto Kafka. Nine handlers in `app-server` fan out from it.
3. **Pre-fill what we already know.** Before asking a customer for a passport we check whether we already hold their passport. If every requested item can be filled from existing data, the RFI is born already `SUBMITTED`.

### What it explicitly does **not** do

This list matters more than the previous one, because the most common mistake a new joiner makes here is adding a direct call that should be an event.

- It does **not** refund orders, re-trigger fulfilment, recalculate settlement, purge caches, create Intercom tickets, or send push notifications. Those are all `app-server` event handlers reacting to `rfi.updates`.
- It does **not** decide *which* documents to ask for in most cases — the caller sends the list. (There is a config-driven mapping for compliance tags at `application.yaml:125-137`, but nothing in this service reads it — see [§19](#19-known-issues-tech-debt-and-gotchas).)
- It does **not** receive file uploads. The mobile app uploads straight to S3; this service only ever sees S3 keys.
- It does **not** run any scheduled job, cron, or queue consumer. It is a pure HTTP request/response service plus a Kafka producer. Expiry is driven lazily on read, or by an external caller hitting a bulk endpoint.
- It does **not** do OCR or automated document approval. That is a planned Milestone 3 and none of it exists in the code yet.

### Key links

| Thing | Where |
|---|---|
| Repo | `Vance-Club/rfi-service` (local: `/Users/apple/code/java/rfi-service`) |
| Prod base URL | `https://api.vance.club/rfi-service` |
| Stage base URL | `https://in.stg-api.vance.club/rfi-service` |
| Datadog APM service | `rfi-service`, `env:prod` (EU site: `app.datadoghq.eu`) |
| PagerDuty service | `vance-core-prod-london-01-rfi-service` |
| Prod monitors | 4, listed in [§13.9](#139-monitors-and-alerts) |
| Prod dashboard | ⚠️ **None exists.** Verified via `search_datadog_dashboards(query="rfi-service")` — no dashboard matched. See [§21](#21-open-questions--needs-verification). |
| Stage logs | Quickwit index `core-stage-app-logs`, `service:rfi-service` |
| Prod logs | CloudWatch, `eu-west-2`, AWS profile `vance-prod` (not in Datadog — verified 0 results) |

### Ownership

Named on the PagerDuty escalation policy embedded in the prod monitors:

| Level | Contact |
|---|---|
| L1 | `rishi@aspora.com` |
| L3 | `pavan.kulkarni@aspora.com` |
| Monitors authored by | Amal Madhavan |
| Most recent code commits | `apurvaverma-aspora` |

> ❓ **Unverified:** these names come from monitor definitions and git history, not from an ownership registry. Confirm the current rota before your first on-call.

---

## 2. Business and domain context

### The business problem

Aspora moves money from the UK, UAE and other corridors into India. A typical transaction: a user in the UK sends £2,000 to a family member in India, receiving about ₹257,000 at a rate of ~128.5 INR/GBP. (Those are real shapes taken from a live staging order payload — order `UK1E4RCR6B00`, GBP→INR, `FAMILY_SUPPORT`.)

Cross-border remittance is regulated at both ends. Two independent things can stop a transfer after the customer has already paid:

1. **Our own compliance engine (TRM — Transaction Risk Monitoring)** flags the transaction. Example rules: the amount is unusually large; the sending bank account's name does not match the customer's name; the customer has breached a monthly limit.
2. **The partner who actually delivers the money** (Lulu, HDFC, and others reached through `falcon-service`) comes back and says "we need a document before we'll pay this out."

In both cases somebody has to go back to the customer and ask. That request — its contents, its state, and its resolution — is an RFI.

### Why it exists as a separate service at all

It used to live inside `app-server`, the monolith, in a package called `transfer_rfi`. It was extracted because it is unusually well-bounded for a piece of a monolith:

- It owns exactly one MongoDB collection (`transfer_rfi`) and nothing else touches it.
- Its API surface is small and stable.
- Its heavyweight reads (order data, document storage) were *already* HTTP calls to other services, so extraction did not create new network hops for them.
- It already published status-change events, so the fan-out pattern was already in place.

The stated motivation in `README.md:35-42` is progressive monolith decomposition, with RFI chosen as a low-risk first candidate.

### History, in brief

| Milestone | State | What it covers |
|---|---|---|
| **Milestone 1** | **Done** | Extract the service, migrate all five caller systems to HTTP |
| **Milestone 2** | Next | Delete the now-dead RFI code still sitting in app-server, alphadesk-api and falcon-service |
| **Milestone 3** | Planned, no code | OCR-based auto-verification, a rule engine, and a new `LLM_APPROVED` status |

> ⚠️ **Gotcha:** `README.md` is largely a *design* document for the whole three-milestone programme, not a description of what runs today. Large parts of it — the `LLM_APPROVED` state machine, the OCR flow, the rule engine, the per-status event names like `rfi.created` — describe things that do not exist in the code. When README and code disagree, trust the code. Specific divergences are catalogued in [§19](#19-known-issues-tech-debt-and-gotchas).

### The money and regulatory stakes

An RFI sits directly on the critical path of a customer's money. The order is in `PROCESSING_DEAL_IN` or `ON_HOLD` — the customer has paid, and we are holding funds. Three things follow:

- **Speed matters commercially.** Every hour an RFI sits unreviewed is an hour a customer's money is not delivered. This is the single biggest driver of support contacts on a stuck transfer.
- **Correctness matters legally.** If ops approves a document that should have been rejected, we have potentially processed a transaction we were obliged to stop. `opsManagerUserId` is stored on every RFI precisely so that decision is attributable.
- **Failure has a financial consequence.** When an RFI is marked `FAILED`, the downstream effect is a refund of the customer's money. That refund is executed by an app-server event handler, not here — but the button that starts it is a `PUT` to this service.

### Who the users are

| User | How they touch RFI |
|---|---|
| Remittance customers | The mobile app shows them the RFI screen (rendered by `workflow-service`, which reads and writes through this service) |
| Ops / compliance reviewers | AlphaDesk web UI (`alphadesk-api` → this service) to view, verify, reject, fail, or forward to a partner |
| Partner banks | Indirectly — `falcon-service` and `email-service` translate their requests into RFI creations |
| Automated compliance (TRM) | Indirectly — `app-server` creates the RFI when a rule fires |

---

## 3. Glossary

Alphabetical. Generous by design — assume zero prior context.

| Term | Meaning |
|---|---|
| **Acquirer** | The payment provider that took the customer's money on the sending side. Values seen: `TRUELAYER`, `LEANTECH`, `LEANTECH_ON_RAMP`, `UAE_MANUAL`, `CHECKOUT`. Used by the Lulu-refund validator. |
| **AlphaDesk** | Aspora's internal ops console. Reaches this service through `alphadesk-api`. Sends an `alphadesk-user-id` header so the reviewer's identity lands on the RFI. |
| **allowedDocTypes** | The list of document types a customer may pick from for one requested item. Derived server-side in `TransferRFIMapper.getAllowedDocument()`, not sent by the caller. |
| **app-server** | The original monolith. Both an upstream caller (creates and closes RFIs) *and* a downstream dependency (this service calls its NonDocInfo API). Also the home of all nine `rfi.updates` event handlers. |
| **Aspora / Vance** | Same company. `Vance` is the older name; it survives in package names (`tech.vance.*`), domains (`api.vance.club`) and AWS account names. Email addresses are `@aspora.com`. |
| **BANK_ACCOUNT_DETAILS** | One of the three item input types. Holds account holder name, bank name and IBAN. Used only by Lulu refunds. |
| **Beneficiary / Recipient** | The person receiving the money in India. Referenced by `beneficiary_id`. |
| **Correlation ID** | A per-request UUID set by `RequestTrackingFilter`, exposed in logs as `[corrId:...]`, forwarded downstream as `x-req-id`, and reused as the Kafka event id so a request can be traced end-to-end. |
| **DigiNine** | The partner integration behind Lulu document submission. Appears only as `extras` keys (`diginine_request_id`, `diginine_customer_number`, `diginine_type_mapping`) and in `LuluRfiSubmissionService`. |
| **DOCUMENT** | One of the three item input types. Carries a front and (optionally) back S3 key, each with its own status and rejection reason. |
| **eventbus-service** | A separate service that consumes the shared Kafka topic and fans events out to configured HTTP destinations and SQS queues. It sits between this service and app-server. It has a known, active, unfixed batch-drop defect — see [§14.3](#143-the-event-bus-batch-drop-defect). |
| **Falcon / falcon-service** | The partner-payout integration service. Detects `ADDITIONAL_DOCUMENTS_REQUIRED` from partner banks and causes an RFI to be raised. Has its own separate MySQL-backed RFI subsystem — do not confuse it with this one. |
| **Fulfilment provider** | Who actually pays out in India. Values seen: `FALCON`, `LULU`. |
| **Goblin / goblin-service** | The order service. This service calls it to look up an order's state before allowing most RFI operations. |
| **IBAN** | International Bank Account Number. Stored in `BANK_ACCOUNT_DETAILS` items. PII. |
| **LULU_REFUND** | The second RFI type. Simplified: collects bank details so a failed Lulu transfer can be refunded to the customer. Auto-verifies on submit; has no ops review cycle. |
| **NonDocInfo** | "Non-document information" — structured text facts about a user (profession, relationship to recipient). Lives in app-server; this service reads and writes it over HTTP. A temporary coupling. |
| **Odigos** | The OpenTelemetry auto-instrumentation layer used on the EKS/stage deployment. Explains why stage traces and logs are OTel-shaped while prod ECS uses the Datadog Java agent. |
| **Order / orderId** | The transfer. `orderId` is the RFI's `referenceId` — e.g. `UK1E4RCR6B00`. There is at most one RFI per (order, type). |
| **RE_OPEN** | A status meaning "we came back and asked for more, after this RFI had already been resolved once". |
| **referenceId** (on the RFI) | The order id. Confusingly, **also** the name of a field on each requested item, where it means something different — see the next row. |
| **referenceId** (on a requested item) | The id of *whatever the item is about*: the user id, the beneficiary id, or the source bank account id. Chosen by `TransferRFIMapper.getReferenceId()` based on `requestedFor`. |
| **requestedFor** | Who/what an item concerns: `USER`, `RECIPIENT`, `SOURCE_ACCOUNT`, `SOURCE_OF_FUNDS`. |
| **requestedInfo** | What is being asked for: `ID_PROOF`, `DOCUMENT_PROOF`, `RELATIONSHIP`, `RELATIONSHIP_PROOF`, `PROFESSION`, `PURPOSE_OF_TRANSFER`, `BANK_STATEMENT_DOCUMENT_PROOF`, `BANK_ACCOUNT_DETAILS`. |
| **RFI** | Request For Information. The unit this service manages. |
| **rfi.updates** | The single Kafka event name this service publishes on every status change. Payload is the full RFI. |
| **rfi.audit_trail** | A second Kafka event published alongside every `rfi.updates`, for the audit pipeline. |
| **Service token** | The shared secret in the `X-Service-Token` header. One value, shared by all five caller services. There is no per-caller identity. |
| **sourceTenant** | A free-text string naming the system that raised the RFI. Values seen in code and config: `lulu-fulfillment`, `falcon`, `compliance`, `app-server`. Drives the auto-submit behaviour. |
| **Sub-document** | One physical side/page of a document. `PASSPORT` has sub-documents `PASSPORT_FRONT` and `PASSPORT_BACK`. Workflow-service stores documents at sub-document granularity. |
| **TEXT** | One of the three item input types. A single string answer plus a status. |
| **TRANSFER** | The main RFI type. Full ops review cycle. |
| **TRM** | Transaction Risk Monitoring — Aspora's compliance rule engine. `TRM_VIOLATED` is one of the two live RFI reasons. |
| **workflow-service** | Owns the document store and renders the customer-facing RFI screens. Both an upstream caller and a downstream dependency of this service. |

---

## 4. Where this service sits (system context)

### What's happening (plain English)

Picture the service as a small clerk's office in the middle of a busy building. Five different departments walk in to file paperwork or ask about a case. The clerk keeps one folder per case, and whenever anything changes in a folder, they pin a note to a shared noticeboard. Nine other departments watch that noticeboard and go do their own work when a relevant note appears. The clerk themselves only ever leaves the office for four errands: to check a case is still open (Goblin), to look up documents already on file (workflow-service), to look up facts already on file (app-server's NonDocInfo), and — for one specific partner — to hand-deliver documents (lulu-fulfillment).

The important structural fact: **almost nothing this service does causes a direct side effect elsewhere.** It writes to its own folder and pins a note. Everything else is somebody reacting to the note.

### How it works in code

```mermaid
flowchart LR
    subgraph Callers["Upstream callers (HTTP, X-Service-Token)"]
        AS["app-server<br/>create / close"]
        WF["workflow-service<br/>get / submit"]
        AD["alphadesk-api<br/>get / update / search"]
        ES["email-service<br/>create / re-open"]
        FS["falcon-service<br/>(via app-server)"]
    end

    RFI["<b>rfi-service</b><br/>:8080 /rfi-service<br/>AdminRFIController"]

    subgraph Deps["Downstream dependencies"]
        GOB["goblin-service<br/>POST /admin/order/unified/query/single"]
        WFD["workflow-service<br/>POST /admin/{userId}/v2/docs*"]
        NDI["app-server NonDocInfo<br/>POST /admin/non-doc-info/*"]
        LULU["lulu-fulfillment<br/>POST /admin/rfi/submit-docs"]
        S3["AWS S3<br/>presign + getObject"]
    end

    MONGO[("MongoDB<br/>db: appserver<br/>coll: transfer_rfi")]
    KAFKA{{"Kafka topic<br/>prod-events-default"}}

    AS -->|"POST /admin/rfi, POST .../close"| RFI
    WF -->|"GET /admin/rfi/{id}/{type}, PUT .../submit"| RFI
    AD -->|"GET, PUT, POST /admin/rfi/search"| RFI
    ES -->|"POST /admin/rfi, POST /admin/rfi/re-open"| RFI
    FS -.->|"webhook to app-server"| AS

    RFI -->|"order lookup, rfiFailed"| GOB
    RFI -->|"docs search / save / reject"| WFD
    RFI -->|"bulk-get / bulk-save / mark-rejected"| NDI
    RFI -->|"submit-docs (lulu tenant only)"| LULU
    RFI -->|"presign GET, getObject"| S3
    RFI <-->|"read / write transfer_rfi"| MONGO
    RFI -->|"rfi.updates + rfi.audit_trail"| KAFKA

    KAFKA --> EB["eventbus-service"]
    EB -->|"SQS rfi-updates-events"| ASH["app-server<br/>RfiEventDispatcher<br/>→ 9 handlers"]
```

*Figure 4.1 — System context. Look at the asymmetry: solid arrows into `rfi-service` are synchronous HTTP from five callers; the only path out to business side-effects is the single Kafka arrow at the bottom right.*

Note that `app-server` and `workflow-service` each appear on **both** sides. Those are genuine bidirectional HTTP dependencies, not diagram errors. Neither is recursive — app-server calls `POST /admin/rfi`, and this service calls app-server's `/admin/non-doc-info/*`; the two never call back into each other within one request.

### Dependency table

| Dependency | Direction | Protocol | What we use it for | If it's down | Timeout / retry |
|---|---|---|---|---|---|
| **goblin-service** | out | HTTP POST | Fetch order state, userId, beneficiaryId, sourceAccountId, fulfilment provider, acquirer. Also `rfiFailed` notification. | **Create and re-open fail hard** (`getOrder` rethrows as `RuntimeException` → 500). Submit and update degrade to `order == null` and continue. | connect 10s / read 35s / call 50s, **0 retries** (`application.yaml:56-67`) |
| **workflow-service** | out | HTTP POST | Search existing documents for auto-population; save submitted documents; reject workflow on RFI rejection | Silent degradation. `getWorkflowDocuments` returns empty set on any exception (`WorkflowServiceClient.java:49-52`), so nothing auto-populates. Saves are lost with only a log line. | connect 10s / read 35s / call 50s, **0 retries** |
| **app-server (NonDocInfo)** | out | HTTP POST | Look up stored profession/relationship for auto-population; persist them on submit; mark rejected | Silent degradation, same shape — returns empty map / logs and continues | connect 10s / read 30s / call 50s, **0 retries** |
| **lulu-fulfillment** | out | HTTP POST | Hand submitted documents to the DigiNine/Lulu partner (only when `sourceTenant == "lulu-fulfillment"`) | Exception is caught in `LuluRfiSubmissionService`, a Slack alert is raised, and the RFI stays `SENT_TO_PROVIDER` with docs undelivered | connect 10s / read 30s / write 30s / call 60s, **0 retries** |
| **AWS S3** | out | AWS SDK | Presign document URLs for ops/customer viewing; read bytes for Lulu submission | Presign is client-side maths — it does not call S3, so it cannot fail on S3 outage. `getObject` failure means Lulu docs go without base64 payloads. | SDK defaults |
| **MongoDB** | out | Mongo wire | The system of record | **Total outage.** Every endpoint fails. | Driver defaults |
| **Kafka** | out | Kafka producer | Publish `rfi.updates` and `rfi.audit_trail` | 🔥 State changes still commit to Mongo, but no downstream effect happens: no refund, no fulfilment re-trigger, no cache purge, no analytics. Silent divergence. | Producer defaults |
| **AWS Secrets Manager / Parameter Store** | out | AWS SDK | All config and secrets, loaded at startup only | Service will not start. Running instances are unaffected. | SDK defaults |
| **app-server** | in | HTTP | Creates RFIs (TRM + Falcon paths), closes them on order completion | — | — |
| **workflow-service** | in | HTTP | Customer-facing RFI screen: read + submit | — | — |
| **alphadesk-api** | in | HTTP | Ops review: get, update, search | — | — |
| **email-service** | in | HTTP | Creates/re-opens RFIs parsed from partner compliance emails | — | — |
| **falcon-service** | in (indirect) | HTTP | Reaches this service via app-server | — | — |

> ⚠️ **Gotcha: every outbound client is configured with `retry-attempts: 0`.** (`application.yaml:52-53, 65-66, 77-78, 89-90, 101-102`.) There is no retry anywhere in this service. A single transient blip on Goblin is a failed RFI creation. The only thing set is `retry-on-connection-failure: true`, which is OkHttp's own connection-level retry, not a request-level retry.

> 💡 **Why:** the pattern across the codebase is "fail fast on the read that gates a decision, degrade silently on the read that only enriches." Goblin gates the decision (is this order eligible for an RFI at all?), so it throws. Workflow and NonDocInfo only enrich (can we pre-fill this?), so they swallow. That asymmetry is deliberate and you should preserve it — see `TransferRFIMapper.java:225-242` where both enrichment lookups are wrapped in try/catch that returns an empty collection.

### Why it's built this way

The event-driven split is the single most important architectural decision here, and it was made to solve a specific problem: the original `transfer_rfi` package inside app-server had **twelve** in-process dependencies (TxnMonitoring, Settlement, two different caches, BoldPitch, Fulfilment, Intercom, Falcon, and more — `README.md:230-246`). Extracting it as-is would have meant twelve new synchronous network calls on the RFI critical path, each one a new failure mode and a new source of latency on a customer-facing action.

Instead the extraction inverted the dependency: this service emits one event, and app-server — which already has all twelve dependencies in-process — reacts. The cost is eventual consistency and one extra hop through `eventbus-service`. The benefit is that this service has four outbound HTTP dependencies instead of twelve, and a p99 of 4.5ms instead of whatever the sum of twelve calls would be.

> ⚠️ **Do not add a direct downstream call for a business side-effect.** If you find yourself wanting to call TxnMonitoring, Fulfilment, Settlement, a cache, Intercom, or an analytics pipeline from this service, the answer is an event handler in app-server. `CLAUDE.md` states this as a hard rule and the code follows it — see the deliberately-empty method bodies at `TransferRFIStrategy.java:238-241` and `:269-271`.

---

## 5. Architecture overview

### What's happening (plain English)

It is a plain Spring Boot web application. A request arrives at a load balancer, gets routed here by URL prefix, passes two filters (one that stamps a tracing id on it, one that checks a shared password), lands on a controller method, gets validated, reads or writes one MongoDB document, fires off one or two Kafka messages, and returns. There is no queue consumer, no scheduler, no background worker, and no state held in memory between requests. Two small thread pools exist for fire-and-forget work: syncing documents to other services after a submit, and sending Slack alerts.

The one structural idea worth learning is the **strategy pattern**. There are two kinds of RFI — the full one (`TRANSFER`) and the simplified refund one (`LULU_REFUND`) — and rather than scattering `if (type == ...)` through the code, each type gets a class implementing the same interface, and a factory picks the right one at the top of every operation.

### How it works in code

**Runtime shape.** In production the service currently runs on **two platforms at once**:

| Platform | Instances (30d) | CPU limit | Memory limit | JVM heap max | Deployed from | Traffic share (30d) |
|---|---|---|---|---|---|---|
| ECS Fargate (`vance-core-prod-london-01-backend-cluster`) | 2 tasks, stable | 1024 (1 vCPU) | 2 GiB | 1.5 GiB (`-Xmx1536m`) | branch `main` via `.github/workflows/rfi-prod.yml` | 2,061,474 hits (`platform:ecs`) |
| EKS (`vance-core-prod-london-01-application-cluster`) | 1 pod from ~2026-08-08, 2 from ~2026-08-19 | 2 cores | 4 GiB | not reported | branch `main` via `.github/workflows/deploy-rfi-service-eks-prod-london.yml` (on `main` since #23, 2026-08-09) | 1,050,847 hits (`platform:eks`) |
| Untagged (older ECS deploys, before the `platform` tag existed) | — | — | — | — | — | 1,148,624 hits (`platform:N/A`) |

> 🔥 **Incident risk: the service is live on two runtimes simultaneously.** 🔄 *Updated 2026-12-21:* the branch split in the first edition is resolved. `c12b34d` is an ancestor of `main` (`b08f8db`, 2026-08-18). `main` carries the ECS workflow `rfi-prod.yml`, the `Dockerfile`, both EKS workflows and the micrometer dependency. Both prod workflows trigger on `push` to `main`, so one merge starts an ECS deploy and an EKS deploy. `pre-prod` (`31cf6b4`, 2026-10-09) is 1 commit ahead of `main` (a service manifest, no runtime code) and still has no `Dockerfile`, so a container build from `pre-prod` fails. It is not known whether ECS prod is still meant to be live ([§21](#21-open-questions--needs-verification)). See [§19.1](#191-the-branch-and-platform-split).

**Tech stack.**

| Layer | Choice | Version | Where declared |
|---|---|---|---|
| Language | Java | 21 (Temurin, `21.0.11+10-LTS` observed) | `build.gradle:14-18` |
| Framework | Spring Boot | 3.5.12 | `build.gradle:3` |
| Build | Gradle | wrapper in repo | `gradlew` |
| Datastore | MongoDB via Spring Data | starter | `build.gradle:41` |
| HTTP client | OkHttp via `tech.vance.commons:core-commons` | okhttp 4.12.0 | `build.gradle:63`, `config/OkHttpDi.java` |
| Messaging | Spring Kafka + `tech.vance.commons:eventbus-producer` | commons 3.3.9 | `build.gradle:50,60` |
| Security | Spring Security (filter chain only, no auth provider) | starter | `build.gradle:42` |
| Config | AWS Parameter Store + Secrets Manager via `spring-cloud-aws` | 3.3.0 | `build.gradle:56-57` |
| Metrics | Actuator + micrometer-prometheus | runtime only | `build.gradle:39-40` |
| Tracing | Datadog Java agent 1.56.1 (ECS) / OpenTelemetry via Odigos (EKS, stage) | — | `Dockerfile:15` on `main` |
| Boilerplate | Lombok | managed | `build.gradle:69-70` |

**Layering.**

```
HTTP  →  Filter chain  →  Controller  →  Service  →  Strategy  →  Repository  →  MongoDB
                                                        ↓
                                                    Validator (business rules)
                                                    Mapper    (entity ↔ DTO, auto-population)
                                                    Clients   (Goblin, Workflow, NonDocInfo, Lulu)
                                                    Observers (Kafka publish)
```

There is one controller, one service interface with one implementation, one abstract strategy with two concrete subclasses, one mapper, one validator, one repository. The whole service is 76 Java files.

**Request lifecycle, from load balancer to response:**

```mermaid
sequenceDiagram
    autonumber
    participant C as Caller (app-server / workflow / alphadesk / email)
    participant ALB as ALB (path /rfi-service/*)
    participant RTF as RequestTrackingFilter
    participant ATF as ApiTokenAuthFilter
    participant CTL as AdminRFIController
    participant SVC as RFIServiceImpl
    participant FAC as RFIStrategyFactory
    participant STR as TransferRFIStrategy
    participant M as MongoDB transfer_rfi
    participant OBS as Observers
    participant K as Kafka prod-events-default

    C->>ALB: HTTPS + X-Service-Token + x-request-id
    ALB->>RTF: forward :8080
    RTF->>RTF: MDC correlationId = x-request-id or new UUID<br/>MDC x-req-id, alphadesk-user-id<br/>response header x-request-id
    RTF->>ATF: chain
    ATF->>ATF: compare X-Service-Token to rfi.security.service-token
    alt token mismatch or absent
        ATF-->>C: 401 JSON, chain stops
    end
    ATF->>CTL: chain
    CTL->>SVC: e.g. updateRFI(orderId, type, req)
    SVC->>FAC: getStrategy(type)
    FAC-->>SVC: TransferRFIStrategy
    SVC->>STR: updateTransferRFI(...)
    STR->>M: findByReferenceIdAndRfiType
    STR->>STR: validator + Goblin order check
    STR->>M: save (status change)
    STR->>OBS: rfiStatusUpdated(entity, sendAnalytics)
    OBS->>K: rfi.updates (id = correlationId)
    OBS->>K: rfi.audit_trail (id = random UUID)
    STR-->>CTL: RFIResponse
    CTL-->>C: 200 CommonResponse<RFIResponse>
    Note over RTF: finally { MDC.clear() }
```

*Figure 5.1 — Request lifecycle. Note step 5: the correlation id becomes the Kafka event id, which is how a request is traced across the service boundary into app-server's handlers.*

**Filter order.** `RequestTrackingFilter` is `@Order(Ordered.HIGHEST_PRECEDENCE)` (`config/RequestTrackingFilter.java:20`) and both filters are registered before `UsernamePasswordAuthenticationFilter` (`config/SecurityConfig.java:34-35`). Both skip any URI containing `/health` or `/actuator` (`RequestTrackingFilter.java:45-48`, `ApiTokenAuthFilter.java:57-60`).

**Concurrency model.** Standard servlet thread-per-request on Tomcat. Production sets `max: 200`, `min-spare: 50` (`application-prod.yml:1-5`); other profiles use Spring Boot defaults. One shared async executor named `defaultExecutor`:

```java
// src/main/java/tech/vance/rfi_service/config/AsyncConfig.java:20-31
@Bean(name = "defaultExecutor")
public Executor defaultExecutor() {
  ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
  executor.setCorePoolSize(5);
  executor.setMaxPoolSize(10);
  executor.setQueueCapacity(50);
  executor.setThreadNamePrefix("rfi-async-");
  executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
  executor.setTaskDecorator(mdcTaskDecorator());
  ...
}
```

Three things use it: post-submit document sync (`TransferRFIStrategy.java:108-117`), Lulu document submission (`TransferRFIStrategy.java:245`), and Slack alerts (`SlackClient.java:46`). The `TaskDecorator` copies the MDC into the worker thread so async work keeps the correlation id.

> ⚠️ **Gotcha:** `CallerRunsPolicy` means that if all 10 threads are busy and the 50-slot queue is full, the *HTTP request thread* runs the "background" sync inline. A workflow-service or NonDocInfo slowdown can therefore turn a fast `submit` into a slow one. At current volumes (≈212 submits/day) this is nowhere near a risk, but it is the mechanism if you ever see submit latency spike without a Mongo or Goblin cause.

### ADR-style summary of the major decisions

| # | Decision | Alternative rejected | Consequence you must live with |
|---|---|---|---|
| 1 | **All business side-effects go through one Kafka event.** `rfi.updates` carries the full RFI; nine app-server handlers filter on `status` + `type`. | Direct HTTP calls to each downstream. | Eventual consistency. A lost event means a silently un-refunded order. There is no reconciliation job. |
| 2 | **Order closure comes in over HTTP, not as an event.** app-server's `OrderServiceImpl` calls `POST .../close` directly. | Consuming an order-lifecycle event. | This service has zero queue consumers, which keeps it very simple. But `close` is called 625k times a month and is a no-op ~99.8% of the time (see [§13.7](#137-business-volumes)). |
| 3 | **Order validation is a synchronous Goblin call on the create path.** | Trusting the caller's assertion that the order is valid. | Goblin is a hard dependency for RFI creation. Its p99 is 200ms and its observed max is 35.2s. |
| 4 | **NonDocInfo stays in app-server and is reached over HTTP.** | Duplicating the data, or blocking extraction on a second extraction. | A bidirectional HTTP dependency between this service and the monolith. Explicitly time-limited: `CLAUDE.md` says this is the *only* permitted app-server-internals dependency. |
| 5 | **Strategy pattern keyed on `RFIType`.** | `if/else` on type. | Adding a third RFI type means implementing seven methods, several of which are no-ops. `LuluRefundRFIStrategy` is mostly empty bodies. |
| 6 | **Observer pattern for status changes, with per-observer exception isolation.** | Calling the Kafka producer inline. | An observer failure is logged and swallowed (`AbstractRFIStrategy.java:200-206`) — the request still returns 200. That is why a Kafka outage is silent. |
| 7 | **Documents are uploaded to S3 by the frontend; the backend only sees keys.** | Multipart upload through the API. | The service never handles file bytes on the write path, so no upload size limits, virus scanning, or content validation happen here. |
| 8 | **Shared MongoDB with app-server** (`db: appserver`, collection `transfer_rfi`). | A dedicated database. | Zero-migration extraction, but no data isolation. app-server can still technically read and write the collection. |
| 9 | **A `LegacyClassTypeMapper` translates old `_class` values on read.** Documents written by app-server carry `_class: in.vance.appserver.transfer_rfi...`. | A one-off data migration. | Reads of pre-extraction documents work. New writes get `tech.vance.rfi_service.*`. The collection permanently contains both. |

---

## 6. Codebase tour

### What's happening (plain English)

Seventy-six Java files in one Gradle module. If you learn four of them you can follow almost any change: the controller (what the outside world can ask for), the abstract strategy (the shared create/re-open logic), the transfer strategy (everything about the main RFI type), and the mapper (all the fiddly auto-population and item-merging logic, and by far the largest file).

### How it works in code

```
rfi-service/
├── build.gradle                     Dependencies, Java 21 toolchain, GitHub Packages repo for java-commons
├── Dockerfile                       ⚠️ Present on `main` only, NOT on `pre-prod`
├── CLAUDE.md                        Repo conventions and architecture rules (partly stale — see §19)
├── README.md                        1931-line design doc for Milestones 1–3 (largely aspirational — see §19)
├── docs/
│   ├── deployment.md                ECS-era deployment runbook (stale paths — see §19)
│   ├── rfi-api-guide.md             Endpoint-by-endpoint curl + response examples (accurate)
│   ├── test.md                      18 manual production verification test cases
│   ├── cleanup.md                   Milestone 2 checklist: what to delete from app-server et al
│   ├── files.md                     File-by-file inventory vs app-server (partly stale)
│   └── eventbus-batch-drop-incident.md   Active, unfixed prod defect in eventbus-service — READ THIS (local only: untracked, not in git)
├── Dockerfile                                     on `main` only (not on `pre-prod`); used by both prod workflows
├── .github/workflows/
│   ├── rfi-prod.yml                              push to main → ECS eu-west-2 (`main` only)
│   ├── deploy-rfi-service-eks-prod-london.yml    push to main → EKS eu-west-2
│   └── deploy-rfi-service-eks-stage-mumbai.yml   push to sandbox → EKS ap-south-1
└── src/main/
    ├── java/tech/vance/rfi_service/
    │   ├── RfiServiceApplication.java        Bare @SpringBootApplication, 13 lines
    │   ├── config/
    │   │   ├── SecurityConfig.java           Filter chain wiring; CSRF off; stateless; everything permitAll
    │   │   ├── ApiTokenAuthFilter.java       X-Service-Token equality check → 401 JSON
    │   │   ├── RequestTrackingFilter.java    correlationId + x-req-id + alphadesk-user-id into MDC
    │   │   ├── MongoConfig.java              @EnableMongoAuditing + custom type mapper chain
    │   │   ├── LegacyClassTypeMapper.java    Rewrites in.vance.appserver.transfer_rfi → tech.vance.rfi_service on read
    │   │   ├── AsyncConfig.java              defaultExecutor 5/10/50 + MDC TaskDecorator
    │   │   ├── EventBusConfig.java           Two EventbusProducer beans: default topic + slack topic
    │   │   ├── JacksonConfig.java            Exposes SerdeUtil bean
    │   │   ├── OkHttpDi.java                 Four named OkHttpRestClient beans
    │   │   ├── OkHttpClientFactoryConfig.java  Binds clients.okhttp.*
    │   │   ├── S3Config.java                 S3Client + S3Presigner, DefaultCredentialsProvider
    │   │   ├── RFIMappingsConfig.java        Binds rfi-mappings.* — ⚠️ nothing injects this bean
    │   │   ├── StartupConfig.java            StartupManager over Startable/Stoppable beans (currently none)
    │   │   └── properties/                   6 @ConfigurationProperties classes
    │   ├── controller/
    │   │   ├── AdminRFIController.java       ALL 13 endpoints, base path /admin/rfi
    │   │   ├── HealthController.java         GET /health, unauthenticated
    │   │   └── GlobalExceptionHandler.java   @ControllerAdvice: AppException, validation, catch-all
    │   ├── service/
    │   │   ├── RFIService.java  + impl/RFIServiceImpl.java   Delegates to strategy; owns lazy expiry + search
    │   │   ├── LuluRfiSubmissionService.java  Builds the DigiNine payload, fetches S3 bytes, calls lulu-fulfillment
    │   │   ├── RfiPresignService.java         Rewrites DOCUMENT item values into S3 presigned GET URLs
    │   │   └── S3DocumentService.java         getObject → base64 + content type
    │   ├── factory/                           The strategy pattern
    │   │   ├── IRFIStrategy.java              7-method interface
    │   │   ├── AbstractRFIStrategy.java       create, re-open, observer notification, item submission
    │   │   ├── TransferRFIStrategy.java       submit, update, close, reject side-effects, doc sync
    │   │   ├── LuluRefundRFIStrategy.java     submit (auto-verify); everything else no-op
    │   │   └── RFIStrategyFactory.java        Map<RFIType, IRFIStrategy> built from injected List
    │   ├── mapper/TransferRFIMapper.java      766 lines. Auto-population, item submit/update, dedup, doc mapping
    │   ├── validator/TransferRFIValidator.java  All business-rule gates, 121 lines
    │   ├── entity/                            BaseMongoEntity (audit dates) + TransferRFIEntity
    │   ├── repository/TransferRFIRepo.java    6 derived queries
    │   ├── observer/                          RFIStatusChangeObserver + 2 Kafka implementations
    │   ├── dto/
    │   │   ├── enums/                         9 enums — the domain vocabulary
    │   │   ├── commons/                       RFIRequestedItem + 3 polymorphic value types
    │   │   ├── request/  response/  client/   API and client DTOs
    │   ├── client/                            4 HTTP clients + their DTOs
    │   ├── utils/                             RFIUtils (status classification), DateUtils, RfiExtrasKeys
    │   └── exception/RfiException.java        6 static AppException factories
    └── resources/
        ├── application.yaml                   Base config, all defaults
        ├── application-{local,dev,stg,prod}.yml
        └── logback.xml                        Console appender with [corrId:...] [user:...]
```

### Where to look when you need to change X

| I need to… | Go to |
|---|---|
| Add or change an endpoint | `controller/AdminRFIController.java`, then `service/RFIService.java` + impl |
| Change what statuses an operation is allowed from | `validator/TransferRFIValidator.java` — every gate is here |
| Change what documents are offered for a request type | `mapper/TransferRFIMapper.getAllowedDocument()` (`:538-571`) |
| Change auto-population behaviour | `mapper/TransferRFIMapper.populateExistingDetails()` (`:107-159`) and the four `populate*` helpers below it |
| Change what goes into the Kafka event | `observer/RFIEventBusProducerObserver.java` and `dto/response/RFIResponse.java` |
| Add a third RFI type | Implement `IRFIStrategy` (extend `AbstractRFIStrategy`), annotate `@Service`; the factory picks it up automatically |
| Change expiry behaviour | `AbstractRFIStrategy.getRFIExpiresAfterHours()` + `TransferRFIEntity.checkAndResetExpiry()` + `RFIServiceImpl.checkAndExpireRFI()` |
| Change status classification (`isInputRequired`, `isPendingForReview`) | `dto/enums/RFIStatus.java` and `utils/RFIUtils.java` |
| Change the auth mechanism | `config/ApiTokenAuthFilter.java` + `config/SecurityConfig.java` |
| Add an outbound HTTP dependency | `config/OkHttpDi.java` for the bean, `config/properties/ServiceUrlProperties.java` for the URL, `application.yaml` `clients.okhttp.client-config-map` for timeouts |

### Naming and code conventions

Followed consistently across the codebase (and stated in `CLAUDE.md`):

- **Packages** are `snake_case` (`rfi_service`, `requested_item_values`). Unusual for Java; inherited from app-server.
- **DI** is constructor injection expressed as `@RequiredArgsConstructor(onConstructor_ = @Autowired)` plus `@FieldDefaults(level = AccessLevel.PRIVATE, makeFinal = true)`. Fields are declared with no modifiers; Lombok makes them private final. Classes with `@Qualifier` needs write the constructor by hand (`TransferRFIStrategy.java:57-71`, `SlackClient.java:31-37`).
- **DTOs** use `@Data @Builder @NoArgsConstructor @AllArgsConstructor @FieldDefaults(level = PRIVATE)` with explicit `@JsonProperty` snake_case names — even though `spring.jackson.property-naming-strategy: SNAKE_CASE` would do it. The explicit annotations are the contract; do not remove them.
- **Services** are interface + `impl/` package. Only `RFIService` actually follows this; the other three services are concrete classes.
- **Controllers** return `ResponseEntity<CommonResponse<T>>` from `tech.vance.commons.core.dto`. Controller methods are package-private, not public.
- **Errors** are `AppException` from core-commons, built by static factories in `RfiException`.
- **Logging** is SLF4J via `@Slf4j`, with MDC-carried `correlationId`.
- **HTTP clients** are OkHttp via `OkHttpRestClient` from java-commons. Never `RestTemplate`.

---

## 7. Data layer

### 7.1 The datastore

#### What's happening (plain English)

There is exactly one database: a MongoDB collection called `transfer_rfi`. One document per (order, RFI type). Everything about an RFI — including the whole list of requested items, their values, their per-side statuses and rejection reasons — lives inside that single document. There are no joins, no child collections and no foreign keys. When ops rejects a document, we update one nested field inside one document.

It is **not** a database this service owns exclusively. It is the same MongoDB instance and the same database (`appserver` in production) that the app-server monolith uses. The collection existed before this service did; app-server was writing to it for years.

#### How it works in code

| Property | Value | Evidence |
|---|---|---|
| Engine | MongoDB | `build.gradle:41` |
| Database name (prod) | `appserver` | Datadog Mongo span resource names all end `db:_appserver` |
| Database name (default/local) | `vance` | `application.yaml:17` (`MONGO_DB_NAME` default) |
| Collection | `transfer_rfi` | `entity/TransferRFIEntity.java:28` |
| Connection | Single connection string, no read/write split | `application.yaml:15-17` |
| Auditing | `@EnableMongoAuditing` populates `created_at` / `modified_at` | `config/MongoConfig.java:19` |
| Access | Spring Data `MongoRepository` for everything except search, which uses `MongoTemplate` | `repository/TransferRFIRepo.java`, `service/impl/RFIServiceImpl.java:103-140` |
| Backup / retention | ⚠️ Not determinable from this repo | see [§21](#21-open-questions--needs-verification) |

#### Why it's built this way

> 💡 **Why a shared database:** it made the extraction a zero-migration event. On cut-over day, the new service simply pointed at the collection app-server was already writing and started serving reads and writes for it. No dual-write, no backfill, no consistency window. `README.md:1346-1374` records this as the deliberate "initial state", with database separation deferred to a later, optional milestone.

> ⚠️ **Gotcha: this means the isolation is by convention, not by permission.** app-server still has the `transfer_rfi` mapping and the local `RFIServiceImpl` in its codebase — dead code with no active callers, scheduled for deletion in Milestone 2 (`docs/cleanup.md`). Until it is deleted, a stray caller reintroduced in app-server would silently dual-write. `docs/deployment.md:10.8` names this "Dual-Write Risk" and suggests grepping app-server logs for `checkAndExpireRFI` as the detection signal.

> 💡 **Why one big document instead of a child collection for items:** an RFI is always read and written whole. There is no query that fetches "all items of type X across all RFIs", and there is no partial update — every mutation rewrites the whole `requestedItems` array via `repo.save(rfi)`. A nested array is therefore the natural shape, and it makes every write a single-document atomic operation, which is the only transactional guarantee this service has.

### 7.2 Full schema: `transfer_rfi`

Top-level document. Field names below are the **Java field names**, which are also the MongoDB field names for everything except the two audit dates (Spring Data camelCases by default; `BaseMongoEntity` overrides the two audit fields with explicit `@Field` names).

| Field | Mongo type | Null? | Default | Meaning in plain English | Example |
|---|---|---|---|---|---|
| `_id` | ObjectId | no | generated | MongoDB document id. Only used by the bulk-expire endpoint. | `ObjectId("66d1f0...")` |
| `referenceId` | String | no | — | **The order id.** Unique index. This is the business key. | `"UK1E4RCR6B00"` |
| `rfiType` | String (enum) | no | — | `TRANSFER` or `LULU_REFUND` | `"TRANSFER"` |
| `userId` | String | no | from Goblin | The customer who placed the order. Indexed. | `"11111111-2222-4333-8444-555555555555"` |
| `status` | String (enum) | no | `REQUESTED` on create | Current lifecycle state. See [§11](#11-state-machines-and-lifecycles). | `"SUBMITTED"` |
| `previousStatus` | String (enum) | yes | `null` | The state before the last transition. Maintained automatically by the `setStatus` override. | `"REQUESTED"` |
| `requestedAt` | Date | no | `new Date()` on construction | When the RFI was first raised. Never updated on re-open. | `2026-09-01T13:36:26Z` |
| `expiresAt` | Date | yes | `null` | Deadline after which an input-required RFI lazily flips to `EXPIRED`. **In practice always null for TRANSFER** — see gotcha below. | `null` |
| `requestedItems` | Array&lt;Object&gt; | no | — | The list of things being asked for. Schema below. | see §7.3 |
| `rejectionMessage` | String | yes | `null` | Overall free-text rejection reason, set only when status becomes `REJECTED`; explicitly nulled on any other update. | `"Document is not legible"` |
| `opsManagerUserId` | String | yes | `null` | Who last acted. Populated from the `alphadesk-user-id` header, or from the request body. | `"efd4e5ed-3af1-4cc6-9fee-ba40715a3faa"` |
| `sourceTenant` | String | yes | `null` | Free text naming the system that raised or last touched the RFI. Drives auto-submit. | `"lulu-fulfillment"`, `"falcon"`, `"compliance"` |
| `requestReason` | String (enum) | yes | `null` | `TRM_VIOLATED`, `REQUESTED_BY_PROVIDER`, or `MANUAL_REQUEST` (unused) | `"TRM_VIOLATED"` |
| `remarks` | String | yes | `null` | Free text. Only ever written by one code path: the "everything already present" re-open branch. | `"RE-RFI existed, but all items already present."` |
| `extras` | Object | no | `{}` | Untyped bag of caller-supplied metadata. Known keys in `utils/RfiExtrasKeys.java`. | `{"diginine_request_id": "..."}` |
| `created_at` | Date | no | `@CreatedDate` | Document creation timestamp | `2026-09-01T13:36:26Z` |
| `modified_at` | Date | no | `@LastModifiedDate` | Last write timestamp. Surfaced in the API as `updated_at`. | `2026-09-01T14:15:02Z` |
| `_class` | String | no | written by driver | Java type discriminator. **Two values coexist** — see §7.6. | `"tech.vance.rfi_service.entity.TransferRFIEntity"` |

Source: `entity/TransferRFIEntity.java:30-64` and `entity/BaseMongoEntity.java:20-28`.

> ⚠️ **Gotcha: `expiresAt` is effectively dead for TRANSFER RFIs.** `TransferRFIStrategy.getRFIExpiresAfterHours()` returns `null`, with this comment at `TransferRFIStrategy.java:286-289`:
> ```java
> @Override
> protected Integer getRFIExpiresAfterHours() {
>   // TODO -> TEMP FIX FOR HDFC RE-ROUTING, DISCUSS WITH @PRAVEEN LATER
>   return null;
> }
> ```
> `LuluRefundRFIStrategy` does not override it, so it inherits `null` from `AbstractRFIStrategy.java:239-241` too. The consequence: **no RFI created by the current code ever gets an expiry**, so the entire `EXPIRED` state, the lazy-expiry logic, and the `/sync/bulk` endpoint are unreachable for new records. Only pre-existing documents written before this "temp fix" can still expire. This is a temporary fix that has outlived its author's intent, and it is the highest-value thing to clarify with the team.

> ⚠️ **Gotcha: `checkAndResetExpiry` only fires for `VERIFIED` RFIs.** `TransferRFIEntity.java:87-92` returns early unless `status == VERIFIED`. So the "extend the deadline when we re-open" behaviour described in the API guide only applies to an RFI that was previously verified — not to one that was rejected or sent to a provider.

### 7.3 Nested schema: `requestedItems[]`

Each element (`dto/commons/RFIRequestedItem.java`):

| Field | Type | Null? | Meaning | Example |
|---|---|---|---|---|
| `requestedInfo` | String (enum) | no | What is being asked for | `"DOCUMENT_PROOF"` |
| `requestedFor` | String (enum) | no | Who/what it is about | `"SOURCE_OF_FUNDS"` |
| `allowedDocTypes` | Array&lt;String&gt; | yes | Which document types the customer may choose. Server-derived; `null` for TEXT and BANK_ACCOUNT_DETAILS items. | `["BANK_STATEMENT","SALARY_SLIP","LOAN_PROCEEDS","SALE_PROCEEDS","OTHER"]` |
| `value` | Object | no | Polymorphic. Discriminated by `input_type`. Three shapes below. | see below |
| `referenceId` | String | yes | The id of the entity this item is about (user / beneficiary / source account). **Not** the order id. | `"11111111-2222-4333-8444-555555555555"` |

The polymorphism is Jackson-driven, `dto/commons/requested_item_values/RFIRequestedItemValue.java:19-29`:

```java
@JsonSubTypes({
    @Type(value = RFIDocumentTypeItemValue.class, name = "DOCUMENT"),
    @Type(value = RFITextTypeItemValue.class, name = "TEXT"),
    @Type(value = RFIBankAccountDetailsTypeItemValue.class, name = "BANK_ACCOUNT_DETAILS"),
})
@JsonTypeInfo(use = Id.NAME, include = As.EXISTING_PROPERTY, property = "input_type", visible = true)
public abstract class RFIRequestedItemValue { RFIInputType inputType; }
```

**`value` when `input_type = "DOCUMENT"`** (`RFIDocumentTypeItemValue.java`):

| Field | Type | Null? | Meaning | Example |
|---|---|---|---|---|
| `input_type` | String | no | Always `"DOCUMENT"` | `"DOCUMENT"` |
| `selected_document` | String (enum) | yes | Which document type the customer chose. Auto-set on create when only one is allowed. | `"BANK_STATEMENT"` |
| `front_value` | String | yes | S3 **key** for the front/only page. Presigned only on the two `/presigned` endpoints. | `"11111111/workflow-docs/USER/11111111/SOURCE_OF_FUNDS-DOCUMENT_PROOF-BANK_STATEMENT-1776160361461.jpg"` |
| `front_status` | String (enum) | no | Per-side status. Starts `REQUESTED`. | `"VERIFIED"` |
| `front_rejection_reason` | String | yes | Why the front was rejected | `"Document is blurry"` |
| `back_value` | String | yes | S3 key for the back page. `null` for single-page documents. | `null` |
| `back_status` | String (enum) | no | Per-side status. Starts `REQUESTED` even for single-page documents. | `"VERIFIED"` |
| `back_rejection_reason` | String | yes | Why the back was rejected | `null` |

**`value` when `input_type = "TEXT"`** (`RFITextTypeItemValue.java`):

| Field | Type | Null? | Meaning | Example |
|---|---|---|---|---|
| `input_type` | String | no | Always `"TEXT"` | `"TEXT"` |
| `value` | String | yes | The customer's answer | `"SELF"` |
| `status` | String (enum) | no | Item status. Starts `REQUESTED`. | `"SUBMITTED"` |
| `rejection_reason` | String | yes | Why it was rejected | `null` |

**`value` when `input_type = "BANK_ACCOUNT_DETAILS"`** (`RFIBankAccountDetailsTypeItemValue.java`):

| Field | Type | Null? | Meaning | Example |
|---|---|---|---|---|
| `input_type` | String | no | Always `"BANK_ACCOUNT_DETAILS"` | `"BANK_ACCOUNT_DETAILS"` |
| `account_holder_name` | String | yes | Name on the refund account. **PII.** | `"Priya Sharma"` |
| `bank_name` | String | yes | Bank name | `"Emirates NBD"` |
| `iban` | String | yes | IBAN / account number. **PII, financial.** | `"AE070331234567890123456"` |
| `status` | String (enum) | no | Item status | `"SUBMITTED"` |
| `rejection_reason` | String | yes | Why it was rejected | `null` |

> ⚠️ **Gotcha: `back_status` is initialised to `REQUESTED` even for documents that have no back side.** `TransferRFIMapper.getDefaultDocumentValueBuilder()` (`:573-585`) sets both sides unconditionally. A `BANK_STATEMENT` (one sub-document) therefore has `back_status: "REQUESTED"` forever, and it never moves. Any UI or rule that treats "all item statuses are VERIFIED" as the completion condition will be wrong. Nothing in *this* service reads per-side statuses aggregate-wise — the RFI-level `status` is set explicitly — but a downstream consumer could easily be caught by it.

### 7.4 Indexes, keys and constraints

| Kind | Field(s) | Declared where | Which query it serves | 30-day call count |
|---|---|---|---|---|
| Primary key | `_id` | implicit | `findByIdIn` (bulk expire) | 0 observed |
| **Unique index** | `referenceId` | `TransferRFIEntity.java:35` — `@Indexed(unique = true)` | `findByReferenceId`, and enforces one-RFI-per-order | 1,969,010 finds |
| Index | `userId` | `TransferRFIEntity.java:40` — `@Indexed` | `findByUserId` | 18,361 finds |
| *(none declared)* | `referenceId + rfiType` | — | `findByReferenceIdAndRfiType`, `existsByReferenceIdAndRfiType` | 676,078 finds + 3,505 counts |
| *(none declared)* | `status`, `requestReason`, `requestedAt`, `createdAt` | — | `searchRFIs` filters and sorts | 331 finds + 331 counts |

> 🔥 **Incident risk: `@Indexed(unique = true)` on `referenceId` alone contradicts the documented data model.** The entity declares the unique constraint on `referenceId` (the order id) *by itself*, not on `(referenceId, rfiType)`. But `docs/deployment.md:326` lists the expected index as "`referenceId + rfiType` (unique)", `TransferRFIRepo.findByReferenceId` returns a `List`, and `RFIServiceImpl.getActiveRFIsForOrder` (`:82-89`) is written with the comment *"assuming for each order, there will only single rfi for each type"* — i.e. the code expects an order to be able to have both a `TRANSFER` and a `LULU_REFUND` RFI. If the unique index in the live database really is on `referenceId` alone, creating a `LULU_REFUND` RFI for an order that already has a `TRANSFER` RFI would fail with a duplicate-key error. Two possibilities: the live index differs from the annotation (likely, since app-server created the collection years ago and Spring Data will not alter an existing index), or the combination genuinely never occurs. **Verify the actual index with `db.transfer_rfi.getIndexes()` before relying on either.** Flagged in [§21](#21-open-questions--needs-verification).

> ⚠️ **Gotcha: the two highest-volume queries are unindexed on their full predicate.** `findByReferenceIdAndRfiType` runs 676k times a month and `existsByReferenceIdAndRfiType` 3.5k times, both filtering on `referenceId + rfiType`. In practice this is fine — the `referenceId` index is unique, so Mongo resolves to at most one document and then filters in memory. Observed p50 is 1.6ms and p99 is 2.2ms. If the unique constraint were ever relaxed, this would degrade.

> ⚠️ **Gotcha: `searchRFIs` has no supporting index at all.** It filters on `status`, `rfiType`, `requestReason`, `requestedAt` and does a **regex match** on `referenceId` (`RFIServiceImpl.java:111`). A regex without a `^` anchor cannot use an index. At 329 calls a month from AlphaDesk this is harmless; p50 is 10.7ms. If AlphaDesk ever adds a polling dashboard on top of it, it becomes a full collection scan on a shared database.

### 7.5 Enum reference

Every enum value, what it means, who sets it.

**`RFIStatus`** (`dto/enums/RFIStatus.java`) — the RFI-level state, and also reused for per-item and per-side statuses.

| Value | Meaning | Set by |
|---|---|---|
| `REQUESTED` | Raised; waiting for the customer | `TransferRFIEntity` constructor |
| `SUBMITTED` | Customer has provided everything; waiting for ops | `submitTransferRFI`; also on create/re-open when everything auto-populated |
| `SENT_TO_PROVIDER` | Ops forwarded the documents to the partner bank | `updateTransferRFI`; also `onRfiAutoSubmitted` for auto-submit tenants |
| `VERIFIED` | Approved. Terminal for the happy path. | `updateTransferRFI`; `closeRFI`; Lulu submit |
| `REJECTED` | Ops rejected; back to the customer | `updateTransferRFI` |
| `EXPIRED` | Deadline passed while awaiting input | `RFIServiceImpl.checkAndExpireRFI` / `bulkCheckAndExpireRFIs` |
| `FAILED` | Permanently failed; triggers a refund downstream | `updateTransferRFI` (explicitly, or forced when Goblin says the order is `FAILED`) |
| `RE_OPEN` | Re-opened with additional items; waiting for the customer again | `reOpenRFIAgainstTransfer` |

Two classification helpers derived from this enum decide almost every gate in the service:

```java
// dto/enums/RFIStatus.java:15-17
public boolean isInputRequired() { return Set.of(REJECTED, REQUESTED).contains(this); }

// utils/RFIUtils.java:56-58
isRequestedFromUser(s) -> Set.of(REQUESTED, REJECTED, RE_OPEN).contains(s)
// utils/RFIUtils.java:68-70
isPendingForReview(s)  -> Set.of(SUBMITTED, SENT_TO_PROVIDER).contains(s)
```

> ⚠️ **Gotcha: `isInputRequired()` omits `RE_OPEN`, but `isRequestedFromUser()` includes it.** They are almost-but-not-quite the same set. The practical effect: an RFI sitting in `RE_OPEN` **can be submitted** (submit gates on `isRequestedFromUser`) but **can never be expired** (expiry gates on `isInputRequired`). Whether that is intentional is unclear; it looks like an oversight from when `RE_OPEN` was added. Because `expiresAt` is always null today it has no live effect, but it will the moment expiry is switched back on.

**`RFIType`**: `TRANSFER`, `LULU_REFUND`.
**`RFIRequestReason`**: `TRM_VIOLATED`, `REQUESTED_BY_PROVIDER`, `MANUAL_REQUEST` (**never used** — `README.md:64` confirms).
**`RFIInputType`**: `TEXT`, `DOCUMENT`, `BANK_ACCOUNT_DETAILS`.
**`RFIRequestedFor`** (with the UI string each carries): `USER` ("Your"), `SOURCE_ACCOUNT` ("Source account"), `RECIPIENT` ("Recipient"), `SOURCE_OF_FUNDS` ("Source of funds").
**`RFIRequestedInfoType`**: `RELATIONSHIP`, `DOCUMENT_PROOF`, `ID_PROOF`, `BANK_ACCOUNT_DETAILS`, `PURPOSE_OF_TRANSFER`, `PROFESSION`, `BANK_STATEMENT_DOCUMENT_PROOF`, `RELATIONSHIP_PROOF`.
**`DocumentsEnum`** (16 values, each mapping to one or two sub-documents): `PASSPORT`, `UK_DRIVING_LICENSE`, `EMIRATES_ID`, `AADHAR_CARD`, `BANK_STATEMENT`, `UTILITY_BILL`, `TENANCY_AGREEMENT`, `LOCAL_AUTHORITY_TAX_BILL`, `CANCELLED_CHEQUE`, `NR_ACCOUNT_BANK_STATEMENT`, `SALARY_SLIP`, `MARRIAGE_CERTIFICATE`, `BIRTH_CERTIFICATE`, `LOAN_PROCEEDS`, `SALE_PROCEEDS`, `OTHER`.
**`SubDocumentsEnum`** (25 values, includes two `@Deprecated` Emirates ID variants). Its `isFrontSide()` is implemented as `!name().contains("_BACK")` (`SubDocumentsEnum.java:90-92`) — a string check, not a declared property.

**Which `requestedInfo` + `requestedFor` combinations offer which documents** (`TransferRFIMapper.getAllowedDocument()`, `:538-571`):

| requestedInfo | requestedFor | allowedDocTypes |
|---|---|---|
| `ID_PROOF` | `USER` or `SOURCE_ACCOUNT` | `PASSPORT` |
| `ID_PROOF` | `RECIPIENT` | `PASSPORT`, `AADHAR_CARD` |
| `DOCUMENT_PROOF` | `SOURCE_OF_FUNDS` | `BANK_STATEMENT`, `SALARY_SLIP`, `LOAN_PROCEEDS`, `SALE_PROCEEDS`, `OTHER` |
| `BANK_STATEMENT_DOCUMENT_PROOF` | *(any)* | `BANK_STATEMENT` |
| `RELATIONSHIP_PROOF` | `SOURCE_ACCOUNT` | `PASSPORT`, `BANK_STATEMENT`, `BIRTH_CERTIFICATE`, `MARRIAGE_CERTIFICATE`, `OTHER` |
| anything else | — | `null` |

> ⚠️ **Gotcha: an unmapped combination silently produces a DOCUMENT item with `allowedDocTypes: null`.** For example `ID_PROOF` + `SOURCE_OF_FUNDS` falls through to `return null` at `:570`. The item is still created, still shows in the response, but the customer has nothing to pick and auto-population is skipped (`canPopulateFromExistingDocs` requires a non-empty list, `:388-395`). No error is raised. If a caller starts sending a new combination, this is how it will fail — quietly.

### 7.6 The `_class` field and legacy documents

#### What's happening (plain English)

Spring Data stamps every MongoDB document with the full Java class name that wrote it, so it knows what to turn it back into on read. Documents written by the old monolith carry a class name that does not exist in this service. Without special handling, reading one of those old documents would blow up. A small adapter rewrites the old package prefix into the new one on the way in.

#### How it works in code

```java
// src/main/java/tech/vance/rfi_service/config/LegacyClassTypeMapper.java:20-42
private static final String OLD_PREFIX = "in.vance.appserver.transfer_rfi";
private static final String NEW_PREFIX = "tech.vance.rfi_service";

public TypeInformation<?> resolveTypeFrom(Alias alias) {
  if (!(alias.getValue() instanceof String className)) return null;
  if (!className.startsWith(OLD_PREFIX)) return null;   // let the next mapper handle it
  return TypeInformation.of(Class.forName(className.replace(OLD_PREFIX, NEW_PREFIX)));
}
public Alias createAliasFor(TypeInformation<?> type) { return Alias.NONE; }  // writes use the default
```

It is wired as the **first** mapper in a chain, with the standard mapper second (`config/MongoConfig.java:33-39`).

#### Why it's built this way

Returning `Alias.NONE` from `createAliasFor` is the key detail: it makes the adapter read-only. Old documents can be read, but every write stamps the new class name. Over time the collection converges on the new prefix without any migration job.

> ⚠️ **Gotcha:** this relies on the *class simple names and package structure* matching between the two codebases. `in.vance.appserver.transfer_rfi.entity.TransferRFIEntity` → `tech.vance.rfi_service.entity.TransferRFIEntity` works. If you ever move or rename `TransferRFIEntity`, `RFIRequestedItem`, or any of the three value classes, reads of legacy documents will start logging `Could not resolve legacy _class` (`:39`) and fall back to whatever the default mapper decides — most likely a deserialisation failure. Renaming these classes is a data-compatibility change, not a refactor.

### 7.7 Table → flow cross-reference

There is one collection, so this is really "which flow touches which fields".

| Flow | Reads | Writes |
|---|---|---|
| [Create RFI](#101-create-rfi) | `existsByReferenceIdAndRfiType` | **insert** full document, `status=REQUESTED` (or `SUBMITTED`) |
| [Re-open RFI](#102-re-open-rfi) | `findByReferenceIdAndRfiType` | `requestedItems` (append), `status`, `sourceTenant`, `requestReason`, `opsManagerUserId`, `expiresAt`, `remarks` |
| [Submit RFI](#103-submit-rfi) | `findByReferenceIdAndRfiType` | `requestedItems[].value`, `status` |
| [Update RFI](#104-update-rfi-verify--reject--fail--send-to-provider) | `findByReferenceIdAndRfiType` | `requestedItems[].value.*status`, `*rejection_reason`, `status`, `opsManagerUserId`, `rejectionMessage`, `extras.ops_populate` |
| [Close RFI](#105-close-rfi) | `findByReferenceIdAndRfiType` | `status = VERIFIED` (only if pending-review or awaiting-input) |
| [Get RFI](#106-read-paths) | `findByReferenceIdAndRfiType` | `status = EXPIRED` (lazy, only if expired) |
| [Get active RFIs](#106-read-paths) | `findByReferenceId` | `status = EXPIRED` (lazy, bulk) |
| [Get all RFIs for order](#106-read-paths) | `findByReferenceId` | — |
| [Get RFI presigned](#107-presigned-read-paths) | `findByReferenceId` | — |
| [Get user RFIs presigned](#107-presigned-read-paths) | `findByUserId` | — |
| [Search RFIs](#108-search) | `MongoTemplate.find` + `count` | — |
| [Bulk sync expired](#109-bulk-expire) | `findByIdIn` | `status = EXPIRED` (bulk) |

### 7.8 Caching

**There is none.** No Redis, no Caffeine, no `@Cacheable`, no in-memory map. Every read goes to MongoDB.

> 💡 **Why:** RFI caching *does* exist — but it lives in app-server, which is why one of the nine event handlers is `RfiCacheEventHandler` ("purge RFI + transfer state caches", fires on every event). Caching in two places would have created an invalidation problem across a service boundary. Given Mongo p50 of 1.6ms, this service does not need a cache of its own.

### 7.9 Data volumes and growth

Derived from Datadog Mongo span counts over 30 days (`env:prod`) — see [§13.4](#134-datastore-profile) for the queries.

| Metric | 30-day value | Per day |
|---|---|---|
| Documents inserted | 3,491 | ~116 |
| Documents updated | 14,132 | ~471 |
| Total reads (all find + aggregate) | ~2,667,600 | ~88,900 |
| Read : write ratio | ~151 : 1 | — |

> ❓ **Unverified:** total collection size, document count and storage growth rate. This service emits no metric for it and MongoDB storage metrics were not found in Datadog under `service:rfi-service`. At ~116 new documents/day and a document size dominated by a handful of S3 key strings, growth is on the order of a few MB/month — but that is an estimate, not a measurement. See [§21](#21-open-questions--needs-verification).

**Archival:** none. There is no TTL index, no archive job, and no delete path anywhere in the code. RFI documents are retained forever.

### 7.10 Making a safe schema change

There are no migration scripts and no migration framework in this repo. The schema is defined entirely by the Java entity. Rules that follow from that:

1. **Adding a nullable field is safe.** Old documents deserialise with `null`. Do it.
2. **Adding a non-null field is not safe** unless you give it a Java-side default, because existing documents will not have it.
3. **Renaming a field is a breaking change** — Spring Data will read `null` for the new name across every existing document. Use `@Field("oldName")` to keep the stored name if you rename the Java field.
4. **Renaming or moving `TransferRFIEntity`, `RFIRequestedItem`, or any `RFIRequestedItemValue` subclass breaks legacy-document reads.** See §7.6.
5. **Adding an enum value is safe to write but risky to read** — app-server still deserialises this collection into its own copy of the enums. A value app-server does not know will fail there. Coordinate any enum addition with app-server (this is the practical reason `LLM_APPROVED` cannot simply be added in isolation).
6. **Adding an index must be done out-of-band.** Spring Data `@Indexed` creates an index at startup only if one with that name does not already exist; it will not modify an existing index. Create indexes with an explicit `createIndex` against the cluster and treat the annotation as documentation.

### 7.11 Sample documents

**A freshly created TRANSFER RFI awaiting the customer** (shape taken from `docs/rfi-api-guide.md` and the entity; ids anonymised):

```json
{
  "_id": {"$oid": "68b5c1a4f0e2d31a4c7b9012"},
  "referenceId": "UK1E4RCR6B00",
  "rfiType": "TRANSFER",
  "userId": "11111111-2222-4333-8444-555555555555",
  "status": "REQUESTED",
  "previousStatus": null,
  "requestedAt": {"$date": "2026-09-01T13:36:26.210Z"},
  "expiresAt": null,
  "requestedItems": [
    {
      "requestedInfo": "DOCUMENT_PROOF",
      "requestedFor": "SOURCE_OF_FUNDS",
      "allowedDocTypes": ["BANK_STATEMENT","SALARY_SLIP","LOAN_PROCEEDS","SALE_PROCEEDS","OTHER"],
      "value": {
        "input_type": "DOCUMENT",
        "selected_document": null,
        "front_value": null, "front_status": "REQUESTED",
        "back_value": null,  "back_status": "REQUESTED"
      },
      "referenceId": "11111111-2222-4333-8444-555555555555"
    }
  ],
  "rejectionMessage": null,
  "opsManagerUserId": null,
  "sourceTenant": "compliance",
  "requestReason": "TRM_VIOLATED",
  "remarks": null,
  "extras": {},
  "created_at": {"$date": "2026-09-01T13:36:26.210Z"},
  "modified_at": {"$date": "2026-09-01T13:36:26.210Z"},
  "_class": "tech.vance.rfi_service.entity.TransferRFIEntity"
}
```

**The same RFI after the customer submitted and ops rejected the front page:**

```json
{
  "status": "REJECTED",
  "previousStatus": "SUBMITTED",
  "rejectionMessage": "Statement does not cover the last 3 months",
  "opsManagerUserId": "efd4e5ed-3af1-4cc6-9fee-ba40715a3faa",
  "requestedItems": [
    {
      "requestedInfo": "DOCUMENT_PROOF",
      "requestedFor": "SOURCE_OF_FUNDS",
      "allowedDocTypes": ["BANK_STATEMENT","SALARY_SLIP","LOAN_PROCEEDS","SALE_PROCEEDS","OTHER"],
      "value": {
        "input_type": "DOCUMENT",
        "selected_document": "BANK_STATEMENT",
        "front_value": null,
        "front_status": "REJECTED",
        "front_rejection_reason": "Statement is older than 3 months",
        "back_value": null,
        "back_status": "REQUESTED"
      },
      "referenceId": "11111111-2222-4333-8444-555555555555"
    }
  ],
  "modified_at": {"$date": "2026-09-01T15:02:11.774Z"}
}
```

Note `front_value` is now `null` — rejection deletes the S3 key from the document (`TransferRFIMapper.java:500-503`). The file itself stays in S3; only the pointer is dropped.

**A LULU_REFUND RFI, auto-verified on submit:**

```json
{
  "referenceId": "AE1D9KLM4X00",
  "rfiType": "LULU_REFUND",
  "userId": "66666666-7777-4888-8999-aaaaaaaaaaaa",
  "status": "VERIFIED",
  "previousStatus": "REQUESTED",
  "requestedItems": [
    {
      "requestedInfo": "BANK_ACCOUNT_DETAILS",
      "requestedFor": "USER",
      "allowedDocTypes": null,
      "value": {
        "input_type": "BANK_ACCOUNT_DETAILS",
        "account_holder_name": "Priya Sharma",
        "bank_name": "Emirates NBD",
        "iban": "AE070331234567890123456",
        "status": "SUBMITTED"
      },
      "referenceId": "66666666-7777-4888-8999-aaaaaaaaaaaa"
    }
  ],
  "sourceTenant": "app-server",
  "requestReason": "REQUESTED_BY_PROVIDER"
}
```

Note the item value stays `SUBMITTED` while the RFI itself is `VERIFIED` — `LuluRefundRFIStrategy.submitTransferRFI` sets the RFI status directly and never touches per-item statuses (`LuluRefundRFIStrategy.java:52-57`).

### 7.12 ER diagram

```mermaid
erDiagram
    TRANSFER_RFI ||--|{ REQUESTED_ITEM : "embeds 1..n in requestedItems array"
    REQUESTED_ITEM ||--|| ITEM_VALUE : "embeds exactly 1 (polymorphic on input_type)"

    TRANSFER_RFI {
        ObjectId _id PK
        String referenceId UK "orderId, unique index"
        String rfiType "TRANSFER or LULU_REFUND"
        String userId "indexed"
        String status
        String previousStatus
        Date requestedAt
        Date expiresAt "always null in current code"
        String rejectionMessage
        String opsManagerUserId
        String sourceTenant
        String requestReason
        String remarks
        Object extras
        Date created_at
        Date modified_at
        String _class "two prefixes coexist"
    }
    REQUESTED_ITEM {
        String requestedInfo
        String requestedFor
        Array allowedDocTypes
        String referenceId "userId or beneficiaryId or sourceAccountId"
    }
    ITEM_VALUE {
        String input_type "discriminator"
        String selected_document "DOCUMENT only"
        String front_value "DOCUMENT only, S3 key"
        String front_status "DOCUMENT only"
        String back_value "DOCUMENT only, S3 key"
        String back_status "DOCUMENT only"
        String value "TEXT only"
        String status "TEXT and BANK_ACCOUNT_DETAILS"
        String account_holder_name "BANK_ACCOUNT_DETAILS only, PII"
        String bank_name "BANK_ACCOUNT_DETAILS only"
        String iban "BANK_ACCOUNT_DETAILS only, PII"
    }
```

*Figure 7.1 — The whole data model. Both relationships are embedding, not references: everything is one MongoDB document. `ITEM_VALUE` is drawn as one box but is really three mutually exclusive shapes selected by `input_type`.*

**External entities this document points at but does not own:**

```mermaid
erDiagram
    TRANSFER_RFI }o--|| ORDER : "referenceId = order_id (owned by goblin-service)"
    TRANSFER_RFI }o--|| USER : "userId (owned by users-service)"
    REQUESTED_ITEM }o--o| BENEFICIARY : "referenceId when requestedFor=RECIPIENT"
    REQUESTED_ITEM }o--o| SOURCE_ACCOUNT : "referenceId when requestedFor=SOURCE_ACCOUNT"
    REQUESTED_ITEM }o--o| WORKFLOW_DOCUMENT : "front_value / back_value = S3 key, mirrored in workflow-service"
    REQUESTED_ITEM }o--o| NON_DOC_INFO : "TEXT values mirrored into app-server NonDocInfo"

    ORDER {
        String order_id PK
    }
    USER {
        String user_id PK
    }
    BENEFICIARY {
        String beneficiary_id PK
    }
    SOURCE_ACCOUNT {
        String account_id PK
    }
    WORKFLOW_DOCUMENT {
        String sub_document_type
        String reference_id
        String url_path
    }
    NON_DOC_INFO {
        String reference_id
        String reference_type
        String info_type
        String value
    }
```

*Figure 7.2 — Cross-service relationships. None of these are enforced anywhere: they are string ids with no referential integrity. An RFI can outlive its order, and nothing cleans it up.*

---

## 8. API surface

### What's happening (plain English)

Thirteen endpoints, all on one controller, all under `/rfi-service/admin/rfi`, all gated by one shared password in a header. Plus one unauthenticated health check. There is no public API here at all — every caller is another Aspora service. The `/admin` prefix does not mean "for administrators"; it is this organisation's convention for "service-to-service".

The endpoints split into four groups: things that change an RFI's state (create, re-open, submit, update, close), things that read one (five variants, differing in whether they filter, whether they presign S3 URLs, and whether they key by order or user), search, and one bulk maintenance endpoint.

### How it works in code

All 13 live in `controller/AdminRFIController.java`. Every one returns `ResponseEntity<CommonResponse<T>>` except `/sync/bulk`, which returns `WebhookRes`.

| # | Method | Path | Purpose | Auth | Idempotent? | Flow |
|---|---|---|---|---|---|---|
| 1 | `POST` | `/admin/rfi` | Raise a new RFI against an order | token | No — second call returns 409 | [§10.1](#101-create-rfi) |
| 2 | `POST` | `/admin/rfi/re-open` | Add more requested items to an existing RFI | token | No — items are deduped, but status and audit fields are overwritten | [§10.2](#102-re-open-rfi) |
| 3 | `PUT` | `/admin/rfi/{orderId}/submit` | Customer submits their answers | token | Effectively yes for the same payload, but only from an input-required status | [§10.3](#103-submit-rfi) |
| 4 | `PUT` | `/admin/rfi/{orderId}/{rfiType}` | Ops decision: verify / reject / fail / send-to-provider | token | No — only valid from `SUBMITTED` or `SENT_TO_PROVIDER` | [§10.4](#104-update-rfi-verify--reject--fail--send-to-provider) |
| 5 | `POST` | `/admin/rfi/{orderId}/{rfiType}/close` | Order reached a terminal state; close the RFI | token | **Yes** — no-op unless the RFI is open | [§10.5](#105-close-rfi) |
| 6 | `GET` | `/admin/rfi/{orderId}/{rfiType}` | Fetch one RFI by order + type | token | Yes (but may write an `EXPIRED` transition) | [§10.6](#106-read-paths) |
| 7 | `GET` | `/admin/rfi/{orderId}/active` | All non-expired RFIs for an order, keyed by type | token | Yes (may write `EXPIRED` transitions) | [§10.6](#106-read-paths) |
| 8 | `GET` | `/admin/rfi/order/{orderId}` | All RFIs for an order, any status, raw | token | Yes, pure read | [§10.6](#106-read-paths) |
| 9 | `GET` | `/admin/rfi/order/{orderId}/presigned` | First RFI for an order, with S3 presigned URLs | token | Yes, pure read | [§10.7](#107-presigned-read-paths) |
| 10 | `GET` | `/admin/rfi/user/{userId}/presigned` | All RFIs for a user, with S3 presigned URLs | token | Yes, pure read | [§10.7](#107-presigned-read-paths) |
| 11 | `POST` | `/admin/rfi/search` | Paged, filtered search for the ops console | token | Yes, pure read | [§10.8](#108-search) |
| 12 | `POST` | `/admin/rfi/sync/bulk` | Expire a batch of RFIs by document id | token | Yes | [§10.9](#109-bulk-expire) |
| 13 | `GET` | `/health` | Liveness | **none** | Yes | — |

Note there is **no `DELETE` anywhere**. RFIs are never removed.

### Authentication

```java
// src/main/java/tech/vance/rfi_service/config/ApiTokenAuthFilter.java:34-51
String token = request.getHeader("X-Service-Token");
String expectedToken = rfiSecurityProperties.getServiceToken();
if (expectedToken == null || expectedToken.isBlank() || !expectedToken.equals(token)) {
  log.warn("Unauthorized request: {} {}", request.getMethod(), request.getRequestURI());
  response.setStatus(HttpStatus.UNAUTHORIZED.value());
  ... writes {"status":401,"error":"Unauthorized","message":"Missing or invalid service token","timestamp":...}
  return;   // chain stops
}
```

One string, compared with `equals`. Skipped for any URI containing `/health` or `/actuator` (`:57-60`). See [§16](#16-security-privacy-and-compliance) for the security implications.

An optional second header, `alphadesk-user-id`, is read by `RequestTrackingFilter` into the MDC and then copied onto the RFI as `opsManagerUserId` by the controller for create, re-open and update (`AdminRFIController.java:64-67, 123-128`). It is not authenticated in any way.

### Error codes

Produced by `exception/RfiException.java` and rendered by `controller/GlobalExceptionHandler.java`.

| HTTP | `error` code | `message` | Raised when | 30-day prod count |
|---|---|---|---|---|
| 400 | `INVALID_RFI_REQUEST` | "Invalid RFI request" or a specific reason | Order not in `PROCESSING_DEAL_IN`/`ON_HOLD`; RFI in the wrong status for the operation; disallowed target status; re-open of a `FAILED`/`EXPIRED` RFI; Lulu validation failure | 63 |
| 400 | `VALIDATION_ERROR` | `"field: message, field: message"` | Bean-validation failure on the request body | included in the 63 |
| 404 | `RFI_NOT_FOUND` | "RFI does not exist for given order" | Submit/update/re-open on an order with no RFI; `/presigned` with no RFI | 2,804 |
| 404 | `ORDER_NOT_FOUND` | "Order not found" | Goblin returned no order on create | included above |
| 409 | `RFI_ALREADY_EXISTS` | "RFI request already exists for this order" | Create when one already exists for (order, TRANSFER) | 17 |
| 500 | `SERVER_ERROR` | caller-supplied | No strategy registered for the requested `RFIType` | 0 |
| 500 | `INTERNAL_SERVER_ERROR` | "An unexpected error occurred" | Anything uncaught — notably a Goblin failure, which `GoblinServiceClient` rethrows as `RuntimeException` | 1 |
| 401 | `Unauthorized` | "Missing or invalid service token" | Bad or missing `X-Service-Token` | **0** (not one 401 in 30 days) |

Response body shape for every error (`GlobalExceptionHandler.java:23-28`):

```json
{"status": 404, "error": "RFI_NOT_FOUND", "message": "RFI does not exist for given order", "timestamp": "2026-09-01T14:15:02.193"}
```

> ⚠️ **Gotcha: the error envelope is different from the success envelope.** Success is `CommonResponse<T>` (`{"status":"SUCCESS","message":"","data":{...}}`); errors are a flat map with a numeric `status`. A caller parsing responses generically must branch on the HTTP code, not on the body shape.

> ⚠️ **Gotcha: a missing RFI on `GET /admin/rfi/{orderId}/{rfiType}` returns 200 with `"data": null`, not 404** (`RFIServiceImpl.java:59-66` returns null; the controller wraps it). But `GET /admin/rfi/order/{orderId}/presigned` on a missing RFI returns **404** (`RFIServiceImpl.java:189-191` throws). Two read endpoints, two different not-found conventions. This asymmetry accounts for essentially the entire 4xx volume of the service: 2,804 of the 2,885 handler errors in 30 days are `RFI_NOT_FOUND` from the presigned endpoint.

### Rate limits, pagination, versioning

- **Rate limits:** none. There is no throttling, no bucket, no per-caller quota anywhere in the service.
- **Pagination:** only on `POST /admin/rfi/search`. `page` is 0-indexed, `page_size` is whatever the caller sends — **there is no maximum** (`RFIServiceImpl.java:106`). A caller asking for `page_size: 1000000` gets a million-document scan.
- **Versioning:** none. No `/v1` prefix, no version header, no content negotiation. The contract is whatever is deployed. Breaking a response field breaks all five callers simultaneously.

### Endpoint detail

#### 1. `POST /admin/rfi` — Create RFI

Request (`dto/request/CreateRFIRequest.java`):

| Field | Type | Required | Meaning |
|---|---|---|---|
| `order_id` | string | **yes** (`@NotNull @NotEmpty`) | The order to attach the RFI to |
| `type` | enum | **yes** (`@NotNull`) | `TRANSFER` or `LULU_REFUND` |
| `requested_items` | array | **yes** (`@NotNull @NotEmpty`) | Each `{requested_info, requested_for}`. De-duplicated by that pair via a custom `equals`/`hashCode` (`:67-77`) — it is a `Set`. |
| `ops_manager_user_id` | string | no | Overwritten by the `alphadesk-user-id` header when present |
| `source_tenant` | string | no | Free text. `lulu-fulfillment` triggers auto-submit. |
| `request_reason` | enum | no | `TRM_VIOLATED` / `REQUESTED_BY_PROVIDER` |
| `extras` | object | no | Stored verbatim on the entity |

```bash
curl -X POST 'https://api.vance.club/rfi-service/admin/rfi' \
  -H 'Content-Type: application/json' \
  -H 'X-Service-Token: <token>' \
  -H 'x-request-id: 7f3c19b84a2d4e1e9b0f5a6c8d2e1f30' \
  -d '{
    "order_id": "UK1E4RCR6B00",
    "type": "TRANSFER",
    "requested_items": [
      {"requested_info": "DOCUMENT_PROOF", "requested_for": "SOURCE_OF_FUNDS"}
    ],
    "request_reason": "TRM_VIOLATED",
    "source_tenant": "compliance"
  }'
```

Response `200` (trimmed):

```json
{"status":"SUCCESS","message":"","data":{
  "reference_id":"UK1E4RCR6B00","rfi_type":"TRANSFER",
  "user_id":"11111111-2222-4333-8444-555555555555",
  "status":"REQUESTED","previous_status":null,
  "requested_at":"2026-09-01T13:36:26.210+00:00","expires_at":null,
  "requested_items":[{"requested_info":"DOCUMENT_PROOF","requested_for":"SOURCE_OF_FUNDS",
    "allowed_doc_types":["BANK_STATEMENT","SALARY_SLIP","LOAN_PROCEEDS","SALE_PROCEEDS","OTHER"],
    "value":{"input_type":"DOCUMENT","selected_document":null,
      "front_value":null,"front_status":"REQUESTED","back_value":null,"back_status":"REQUESTED"},
    "reference_id":"11111111-2222-4333-8444-555555555555"}],
  "request_reason":"TRM_VIOLATED","source_tenant":"compliance","extras":{}}}
```

Status codes: `200`, `400` (order not in an eligible state, or validation), `404` (order unknown to Goblin), `409` (RFI already exists), `500` (Goblin unreachable).

#### 2. `POST /admin/rfi/re-open`

Same request body as create. Additional behaviours: items already present on the RFI are dropped (`TransferRFIMapper.deDuplicateRequestedItems`, `:677-687`); if *nothing new* is being asked and the RFI is currently `VERIFIED` or `SENT_TO_PROVIDER`, the RFI is pushed back to `SUBMITTED`, `remarks` is set, and a Slack alert fires. Status codes: `200`, `400` (RFI is `FAILED`/`EXPIRED`, or type is not `TRANSFER`, or order not in `PROCESSING_DEAL_IN`/`ON_HOLD`), `404` (no RFI).

#### 3. `PUT /admin/rfi/{orderId}/submit`

| Field | Type | Required | Meaning |
|---|---|---|---|
| `type` | enum | **yes** | Which RFI on the order |
| `submitted_items` | array | **yes**, non-empty | Full `RFIRequestedItem` objects. Matched to stored items on `requestedFor + "_" + requestedInfo`. Items in the request that do not match anything stored are **silently ignored**. |

Status codes: `200`, `400` (RFI is not in `REQUESTED`/`REJECTED`/`RE_OPEN`), `404`.

#### 4. `PUT /admin/rfi/{orderId}/{rfiType}`

| Field | Type | Required | Meaning |
|---|---|---|---|
| `status` | enum | **yes** | Must be one of `VERIFIED`, `REJECTED`, `FAILED`, `SENT_TO_PROVIDER` |
| `updated_items` | array | **yes**, non-empty | `{requested_info, requested_for, front_status, back_status, front_rejection_reason, back_rejection_reason}` |
| `rejection_reasons` | string | no | Overall message. Note the **plural JSON name for a singular field** (`UpdateRFIRequest.java:35-36`). |
| `ops_manager_user_id` | string | no | Overwritten by the header |
| `extras` | object | no | Only the `ops_populate` key is extracted and merged into `entity.extras.ops_populate` |

Status codes: `200`, `400` (RFI not in `SUBMITTED`/`SENT_TO_PROVIDER`, or target status not in the allowed four), `404`.

#### 5–13

Bodies for the remaining endpoints are given in the flow deep-dives ([§10](#10-core-flows-deep-dives)) and, with full JSON, in `docs/rfi-api-guide.md`, which is accurate for the current code.

### Why it's built this way

> 💡 **Why one controller with `/admin` for everything:** `CLAUDE.md` mandates `/admin` (not `/internal`) as the org-wide service-to-service prefix, and the auth filter keys off nothing but the token, so a second controller would buy no separation. An earlier design had a separate `InternalRFIController` at `/internal/rfi` (`docs/files.md` still documents it) — it was merged into `AdminRFIController` and the file no longer exists.

> ⚠️ **Gotcha:** `CLAUDE.md` and `docs/files.md` both describe an `InternalRFIController` and a `GET /admin/rfi/user/{userId}/{rfiType}` endpoint. Neither exists. `RFIService.getRFIsForUser(type, userId)` is still declared and implemented (`RFIServiceImpl.java:68-73`) but has **no caller** — it is dead code.

---

## 9. Async surface (queues, events, schedulers)

### What's happening (plain English)

This service does not consume anything. It has no queue listener, no scheduled job, no cron, no polling thread. It only *produces*: every time an RFI's status changes, it drops two messages onto Kafka. One is the real event that other systems act on; the other is a copy for the audit trail. A third, much rarer message type carries Slack alerts.

The message goes to a shared Kafka topic, not a dedicated one. A separate service called `eventbus-service` reads that topic and delivers each event to whoever has registered interest — for `rfi.updates` that means an SQS queue that app-server polls.

### How it works in code

#### Producers

Two `EventbusProducer` beans, distinguished by target topic (`config/EventBusConfig.java:19-30`):

| Bean | Topic property | Prod topic (observed) | Used by |
|---|---|---|---|
| `eventbusProducer` (primary) | `events.producer.default-event-topic` ← `EVENT_TOPIC` | `prod-events-default` | `RFIEventBusProducerObserver`, `RFIEventTrackerObserver` |
| `slackEventbusProducer` | `events.producer.slack-event-topic` ← `SLACK_EVENTBUS_TOPIC` | ❓ not observed | `SlackClient` |

> ❓ **Unverified:** over 30 days in prod, Datadog recorded Kafka produce spans to **exactly one topic**: `prod-events-default` (35,252 spans). No span to a Slack topic appeared. Two readings are possible: either no Slack alert fired at all in 30 days (entirely plausible — the only triggers are the rare "everything already present" re-open branch and a Lulu submission failure, and re-open ran only 9 times), or `SLACK_EVENTBUS_TOPIC` resolves to the same topic. Confirm the Parameter Store value before relying on Slack alerting from this service.

#### Event 1: `rfi.updates` — the one that matters

**Purpose in plain English:** "this RFI just changed state; here is the whole thing, do what you need to do."

Published by `observer/RFIEventBusProducerObserver.java:27-43`:

```java
byte[] eventPayload = serdeUtil.serializeObject(new RFIResponse(transferRFIEntity));
String correlationId = MDC.get("correlationId");
String eventId = correlationId != null ? correlationId : UUID.randomUUID().toString();

Event event = Event.builder()
    .id(eventId)                                        // == the HTTP correlation id
    .eventName(RfiEvent.RFI_UPDATES.getFullEventName()) // "rfi.updates"
    .entityId(transferRFIEntity.getReferenceId())       // orderId — the partition key
    .entityType("rfi_event")
    .payload(eventPayload)
    .build();
eventbusProducer.produce(event);
log.info("rfi.updates event produced with id {}, entity id: {}", event.getId(), event.getEntityId());
```

| Property | Value |
|---|---|
| Event name | `rfi.updates` (built from `RfiEvent.RFI_UPDATES("rfi","updates")`) |
| Event id | The request's correlation id, or a random UUID for non-HTTP-originated changes |
| Entity id | The order id |
| Entity type | `rfi_event` |
| Payload | The complete `RFIResponse` — every field in [§8](#8-api-surface)'s response schema, JSON, snake_case |
| Topic | `prod-events-default` |
| Ordering | Partition key is `entityId` = orderId ⇒ **all events for one order are ordered**; no ordering across orders |
| Delivery | At-least-once in principle. In practice see the batch-drop defect, [§14.3](#143-the-event-bus-batch-drop-defect) |

**Example payload** (this is literally the `RFIResponse` JSON, so see the create response in §8 for the full shape).

**Consumers:** `eventbus-service` reads the topic and routes `rfi.updates` to the SQS queue `rfi-updates-events` (prod DLQ observed as `rfi-updates-events-prod-01-dlq`). app-server's SQS poller reads that queue and hands each message to `RfiEventDispatcher`, which fans out to nine handlers:

| Handler | Guard | Side-effect |
|---|---|---|
| `RfiCreatedEventHandler` | `REQUESTED` + `TRANSFER` | Fulfilment sub-status → `RFI_REQUESTED`; BoldPitch campaign |
| `RfiSubmittedEventHandler` | `SUBMITTED` + `TRANSFER` | Settlement recalculation |
| `RfiVerifiedEventHandler` | `VERIFIED` + `TRANSFER` | TxnMonitoring approval **or** fulfilment re-trigger |
| `RfiFailedEventHandler` | `FAILED` + `TRANSFER` | Fulfilment failure + **order refund** + Slack |
| `RfiSentToProviderEventHandler` | `SENT_TO_PROVIDER` + source `falcon` | Submit documents to Falcon |
| `RfiLuluVerifiedEventHandler` | `VERIFIED` + `LULU_REFUND` | Extract bank details, process the Lulu refund |
| `RfiCacheEventHandler` | always | Purge RFI + transfer-state caches |
| `RfiIntercomEventHandler` | `SUBMITTED` | Create an Intercom support ticket |
| `RfiAnalyticsEventHandler` | always (deduped) | Analytics + MoEngage push notifications |

Source: `docs/deployment.md:8.1` and `CLAUDE.md`. Those handlers live in app-server, not this repo.

> ⚠️ **Gotcha: `CLAUDE.md` says app-server's `rfi-updates` SQS consumer is `enabled: false` and must be flipped on. That is out of date.** `docs/eventbus-batch-drop-incident.md:319-321` states it is live in production, running on both the public and internal app-server deployments as **competing consumers on one queue**. The evidence in that incident write-up (handlers demonstrably firing for nine of ten transitions on order `UK1CKJYLSM00`) supports the incident doc. Trust the incident doc.

> ⚠️ **Gotcha: `analyticsRequiredForEvent` is passed to every observer and ignored by both of them.** `RFIEventBusProducerObserver.rfiStatusUpdated` takes the flag and never reads it (`:28-29`); same for the tracker. Callers carefully pass `true` or `false` (`false` for close and for auto-submit, `true` otherwise, `AbstractRFIStrategy.java:83,143,168,252`), and it has no effect on what is published. If app-server's `RfiAnalyticsEventHandler` is meant to dedupe on this signal, **the signal is not in the payload.** This looks like a bug carried over from the app-server version, where the flag was consumed in-process.

#### Event 2: `rfi.audit_trail`

**Purpose in plain English:** a permanent, append-only record of every state the RFI has ever been in, for compliance and debugging.

Published by `observer/RFIEventTrackerObserver.java:26-43` on the **same** trigger, immediately after `rfi.updates`.

| Property | Value |
|---|---|
| Event name | `rfi.audit_trail` |
| Event id | A fresh random UUID — **not** the correlation id |
| Entity id | The order id |
| Entity type | `rfi_audit` |
| Payload | Identical `RFIResponse` JSON |
| Topic | Same (`prod-events-default`) |

The whole method body is wrapped in try/catch, so an audit failure never affects the request (`:29-42`).

> ⚠️ **Gotcha: the audit event does not carry the correlation id.** `rfi.updates` uses `MDC.get("correlationId")` as the event id; the audit event uses `UUID.randomUUID()`. That means you cannot join an audit record back to the request that produced it, or to the corresponding `rfi.updates`. Given the event's whole purpose is traceability, this is worth fixing — a one-line change.

> ❓ **Unverified:** who consumes `rfi.audit_trail`, and where the audit records land. Nothing in this repo says. See [§21](#21-open-questions--needs-verification).

#### Event 3: `internal_notification.triggered` (Slack)

Published by `client/SlackClient.java:39-69`, asynchronously on `defaultExecutor`.

| Property | Value |
|---|---|
| Event name | `internal_notification.triggered` |
| Entity id | The Slack channel id (`slack.rfi-alerts-channel-id` ← `SLACK_RFI_ALERTS_CHANNEL_ID`) |
| Entity type | `SLACK_CHANNEL_ID` |
| Payload | `{"message": "...", "slack_channel_id": "...", "severity": "INFO"}` |
| Topic | `events.producer.slack-event-topic` |

Only two call sites: the "everything already present" re-open branch (`AbstractRFIStrategy.java:177-184`) and a Lulu submission failure (`LuluRfiSubmissionService.java:113`).

> ⚠️ **Gotcha: `SlackClient.sendAlert` does its own `{}` substitution with `String.replaceFirst`** (`:40-44`), which is *not* SLF4J. It works, but if a substituted value contains regex-special characters it is handled by `Matcher.quoteReplacement` on the replacement side only — the pattern `"\\{}"` is fine. More importantly, `severity` is hard-coded to `INFO` for every alert including genuine failures, so a Lulu submission failure arrives in Slack looking like an informational message.

#### Throughput

All from Datadog, 30 days, `env:prod` — queries in [§13.5](#135-kafka-producer-profile).

| Metric | Value |
|---|---|
| Kafka produce spans, topic `prod-events-default` | 35,252 |
| ⇒ status-change notifications (÷2 observers) | ~17,626 |
| Cross-check: Mongo inserts + updates | 3,491 + 14,132 = 17,623 ✅ |
| Produce p50 / p99 / max | 2.81 ms / 10.03 ms / 342 ms |
| Produce errors | **0** |
| Average rate | ~13.6 events/min (~0.23/s) |

#### Consumers, schedulers, cron

**None.** To be explicit, because the repo's own docs claim otherwise:

- `docs/files.md` documents `event/OrderLifecycleEventConsumer.java` (an SQS consumer for order completion) and `config/SqsConfig.java`. **Neither file exists.** Order closure comes in over HTTP instead.
- `README.md:1337-1344` lists two consumed events (`ocr.rfi.completion.v1`, `order.completed`/`order.failed`). Neither is implemented.
- `config/StartupConfig.java` builds a `StartupManager` over `List<Startable>` and `List<Stoppable>` — but no bean in this service implements either interface, so it manages nothing.
- The AWS SQS SDK is on the classpath (`build.gradle:54`) and unused.

The only "scheduled"-shaped thing is `POST /admin/rfi/sync/bulk`, which an *external* caller is expected to drive on a schedule. **In 30 days of production it was called zero times** — it does not appear in the endpoint breakdown at all.

### Why it's built this way

> 💡 **Why one event name instead of `rfi.created`, `rfi.verified`, …:** the README design called for per-transition event names. The implementation publishes one name and puts the discriminating information (`status`, `previous_status`, `rfi_type`, `source_tenant`) in the payload, leaving each handler to guard itself. That keeps the eventbus routing configuration to a single rule and means adding a new status needs no infrastructure change. The cost is that all nine handlers wake for every event and eight of them immediately return.

> 💡 **Why the correlation id is the event id:** it makes distributed tracing work across an async boundary. The HTTP request sets `correlationId`; the observer stamps it on the event; app-server's dispatcher reads the event id back into its own MDC. One grep for a correlation id spans both services. The logback pattern (`logback.xml:5`) puts `[corrId:%X{correlationId}]` on every line to support exactly this.

> 🔥 **Incident risk: publishing is fire-and-forget with no failure signal.** `AbstractRFIStrategy.rfiStatusUpdated` (`:196-207`) wraps each observer in try/catch and only logs. If Kafka is unreachable, the RFI status still changes in Mongo, the HTTP caller gets a `200`, and nothing downstream happens — no refund, no fulfilment re-trigger, no cache purge. There is **no monitor on this**. The nearest signal is the traffic-anomaly monitor, which watches HTTP throughput, not Kafka. See [§14.2](#142-failure-mode-table) and the suggested addition in [§13.9](#139-monitors-and-alerts).

---

## 10. Core flows (deep dives)

Every entry point from the Phase-0 inventory appears here. Thirteen HTTP endpoints plus health; no consumers or jobs exist.

### 10.1 Create RFI

#### What's happening (plain English)

A user in the UK sends £2,000 to India. Their payment goes through, and then the compliance engine flags it: the amount is above the threshold that requires proof of where the money came from. Compliance tells app-server, and app-server calls us: *"raise an RFI on order UK1E4RCR6B00 asking for proof of source of funds."*

We do four things, in order:

1. **Check the order is real and still stoppable.** We ask Goblin about the order. If it does not exist, or if it has already moved past the point where an RFI makes sense, we refuse. We also refuse if this order already has an RFI.
2. **Turn the request into a proper item.** "DOCUMENT_PROOF for SOURCE_OF_FUNDS" becomes a structured item: it is a document upload, the customer may choose from bank statement / salary slip / loan proceeds / sale proceeds / other, and it is about *them* (so the item's reference id is their user id).
3. **Check whether we already have it.** This is the interesting bit. We ask workflow-service "do you already hold a bank statement for this user?" and app-server "do you already hold their stated profession?" If we already have everything asked for, we skip straight past the customer and mark the RFI `SUBMITTED` — the customer is never bothered.
4. **Save it, and shout.** Write one document to MongoDB, fire the `rfi.updates` event. app-server's handler picks it up and flips the order's fulfilment sub-status to `RFI_REQUESTED`, which is what makes the "we need something from you" card appear in the app.

If the caller is the special `lulu-fulfillment` tenant *and* everything was auto-filled, there is a fifth step: the RFI jumps immediately to `SENT_TO_PROVIDER` and the documents are shipped to the Lulu/DigiNine partner in the background.

#### How it works in code

```mermaid
sequenceDiagram
    autonumber
    participant AS as app-server / email-service / alphadesk
    participant CTL as AdminRFIController:42
    participant SVC as RFIServiceImpl:143
    participant STR as AbstractRFIStrategy:66
    participant VAL as TransferRFIValidator:33
    participant GOB as goblin-service
    participant MAP as TransferRFIMapper
    participant WFC as workflow-service
    participant NDI as app-server NonDocInfo
    participant M as MongoDB transfer_rfi
    participant OBS as Observers
    participant K as Kafka

    AS->>CTL: POST /admin/rfi
    CTL->>CTL: opsManagerUserId = MDC["alphadesk-user-id"] if present
    CTL->>SVC: createRFI(request)
    SVC->>SVC: rfiStrategyFactory.getStrategy(TRANSFER)
    SVC->>STR: createRFIAgainstTransfer(request)
    STR->>VAL: validateCreateRFIRequest(request)
    VAL->>GOB: POST /admin/order/unified/query/single {order_ids:[id]}
    GOB-->>VAL: OrderInfo
    alt order == null
        VAL-->>AS: 404 ORDER_NOT_FOUND
    else status not PROCESSING_DEAL_IN or ON_HOLD
        VAL-->>AS: 400 INVALID_RFI_REQUEST
    end
    VAL->>M: existsByReferenceIdAndRfiType(orderId, TRANSFER)
    alt exists
        VAL-->>AS: 409 RFI_ALREADY_EXISTS
    end
    VAL-->>STR: OrderInfo
    loop each requested item
        STR->>MAP: populateRFIDataFromRequest(item, order)
        MAP->>MAP: pick value shape, allowedDocTypes, referenceId
    end
    STR->>MAP: populateExistingDetails(userId, orderId, items)
    MAP->>WFC: POST /admin/{userId}/v2/docs/search
    WFC-->>MAP: existing sub-documents (or [] on any error)
    MAP->>NDI: POST /admin/non-doc-info/bulk-get
    NDI-->>MAP: existing text facts (or {} on any error)
    MAP-->>STR: allInputsSubmitted (boolean)
    STR->>MAP: createTransferRFI(order, request, items, expiresAfter=null)
    alt allInputsSubmitted
        STR->>STR: status = SUBMITTED
    end
    STR->>M: save (insert)
    STR->>STR: rfiRequested() — deliberately empty for TRANSFER
    STR->>OBS: rfiStatusUpdated(rfi, sendAnalytics=true)
    OBS->>K: rfi.updates (id = correlationId)
    OBS->>K: rfi.audit_trail
    opt allInputsSubmitted AND sourceTenant in rfi.auto-submit-tenants
        STR->>STR: onRfiAutoSubmitted → status=SENT_TO_PROVIDER, save, publish again
        Note over STR: (async, on defaultExecutor)<br/>LuluRfiSubmissionService.submitRfiDocs<br/>reads S3 and POSTs to lulu-fulfillment
    end
    STR-->>AS: 200 RFIResponse
```

*Figure 10.1 — Create. Look at steps 8–14: three network calls happen before anything is written, and only the first of them (Goblin) can fail the request.*

**Step by step, with the code:**

| # | What | Where | Data touched |
|---|---|---|---|
| 1 | Copy `alphadesk-user-id` from MDC onto the request | `AdminRFIController.java:123-128` | — |
| 2 | Pick the strategy by type | `RFIServiceImpl.java:143-146` → `RFIStrategyFactory.java:32-38` | — |
| 3 | Validate. For `TRANSFER`: fetch the order, require status in `{PROCESSING_DEAL_IN, ON_HOLD}`, require no existing RFI. For `LULU_REFUND`: require `fulfillment_provider == LULU` and acquirer in `{LEANTECH, LEANTECH_ON_RAMP, UAE_MANUAL, CHECKOUT}`. | `TransferRFIValidator.java:33-90` | reads `existsByReferenceIdAndRfiType` |
| 4 | Build each item: pick the value shape from `requestedInfo`, look up `allowedDocTypes`, resolve `referenceId` from `requestedFor` | `TransferRFIMapper.java:61-85` | — |
| 5 | Auto-populate from existing data | `TransferRFIMapper.java:107-159` | calls workflow + NonDocInfo |
| 6 | Build the entity; copy `requestReason`, `sourceTenant`, `opsManagerUserId`, `extras` | `TransferRFIMapper.java:88-99`, `TransferRFIEntity.java:74-85` | — |
| 7 | If everything auto-filled, set `SUBMITTED` before the first save | `AbstractRFIStrategy.java:77-79` | — |
| 8 | Insert | `AbstractRFIStrategy.java:81` | **insert into `transfer_rfi`** |
| 9 | `rfiRequested(rfi)` — empty for `TRANSFER` and `LULU_REFUND` | `TransferRFIStrategy.java:269-271` | — |
| 10 | Notify observers → two Kafka events | `AbstractRFIStrategy.java:83, 196-207` | Kafka |
| 11 | Auto-submit branch | `AbstractRFIStrategy.java:85-87, 247-253` | second **update** + two more Kafka events |

**The `referenceId` resolution rule** (`TransferRFIMapper.java:648-674`) — this is the bit people get wrong:

| `requestedFor` | item `referenceId` becomes |
|---|---|
| `USER` | `order.userId` |
| `RECIPIENT` | `order.beneficiaryId` |
| `SOURCE_ACCOUNT` | `order.sourceAccountReferenceId` (JSON `account_id`) |
| `SOURCE_OF_FUNDS` | `order.userId` |

If the caller supplied a `reference_id` on the item, it wins and no lookup happens (`:650-652`).

> ⚠️ **Gotcha: `SOURCE_ACCOUNT` items get a null `referenceId` for most orders.** Goblin's `account_id` is `null` in the observed payloads (see the staging order dump for `UK1E4RCR6B00`: `"account_id": null`). A null item `referenceId` fails both `canPopulateFromExistingDocs` (`:388-395`) and `canPopulateFromExistingNonDocInfo` (`:397-402`), so `SOURCE_ACCOUNT` items are never auto-populated and `allInputsSubmitted` is forced to `false`. That is why the `source-account-name-mismatch` compliance scenario always reaches the customer.

**Auto-population, in detail.** `populateExistingDetails` (`:107-159`) runs in two passes:

*Pass 1 — collect lookup keys.* For each item, by input type:
- `DOCUMENT`: expand `allowedDocTypes` → sub-documents → `{subDocumentType, referenceId}` search keys (`:189-204`). If the expansion is empty, `allInputsSubmitted = false`.
- `TEXT`: build a NonDocInfo lookup key. If it cannot, `allInputsSubmitted = false`.
- `BANK_ACCOUNT_DETAILS`: unconditionally `allInputsSubmitted = false` (`:140-143`) — bank details are never pre-filled.

*Pass 2 — fetch and fill.* One batched call to each of workflow-service and NonDocInfo, then per item:
- `TEXT` (`:272-303`): key is `"{referenceType}-{referenceId}-{infoType}"`. Fills only if the value is present, non-empty and not rejected. Sets item status `SUBMITTED`.
- `DOCUMENT` (`:305-322` → `:324-362`): walks `allowedDocTypes` in order and takes the **first** type for which every required side is present. Sets `selectedDocument` and the side statuses to `SUBMITTED`.

> 💡 **Why "first complete document type wins":** the customer is being asked for *proof of source of funds*, and any of the five accepted documents satisfies it. If we already hold a bank statement, asking again is pure friction. The ordering in `getAllowedDocument` is therefore a priority list, not an alphabetical one — `BANK_STATEMENT` first because it is the most common and most useful.

> ⚠️ **Gotcha: rejected documents are excluded from auto-population, but only via `isRejected`.** `getExistingDocuments` filters `!Boolean.TRUE.equals(document.getIsRejected())` (`:231`). A document that was rejected in a *previous* RFI on a *different* order is filtered out — good. But there is no recency check: a bank statement from two years ago auto-fills a new RFI just as readily as one from yesterday. If compliance ever needs "within the last 3 months", that rule does not exist here.

#### Alternate paths

| Path | Trigger | Behaviour |
|---|---|---|
| Order not found | Goblin returns `null` body | `404 ORDER_NOT_FOUND` |
| Order in the wrong state | Not `PROCESSING_DEAL_IN` or `ON_HOLD` | `400 INVALID_RFI_REQUEST`, logged `"Invalid order state for RFI update request"` |
| Duplicate create | RFI already exists for (order, `TRANSFER`) | `409 RFI_ALREADY_EXISTS`, logged `"RFI request already exists for order {}"`. **17 occurrences in 30 days.** |
| Goblin unreachable | Any exception in `getOrder` | `GoblinServiceClient.java:49-52` logs and rethrows `RuntimeException` → `500 INTERNAL_SERVER_ERROR` |
| Workflow-service down | Exception in `getWorkflowDocuments` | Returns empty set (`WorkflowServiceClient.java:49-52`); nothing auto-populates; the customer is asked for something we may already have. **No alert.** |
| NonDocInfo down | Exception in `bulkGet` | Returns empty map (`NonDocInfoClient.java:42-45`); same degradation |
| Kafka down | Producer throws | Caught and logged by the observer loop; **RFI exists but no downstream effect** |
| Lulu validation fails | Provider ≠ LULU or acquirer not in the allowed set | `400 INVALID_RFI_REQUEST` |
| Unmapped item combination | e.g. `ID_PROOF` + `SOURCE_OF_FUNDS` | Item created with `allowedDocTypes: null`; no error |
| Race: two concurrent creates | Both pass `existsBy`, both insert | Second insert violates the unique index on `referenceId` → `DuplicateKeyException` → `500`. **Not observed in prod** (the 500 count is 1, on submit). |

#### Transaction boundaries

There are none beyond the single-document write. `repo.save()` is one atomic MongoDB operation; everything before and after it is not. Specifically, an interrupted create can leave:

- **Nothing** — if it died before line 81. Safe; the caller retries.
- **A document with no event** — if the process died between the save and the Kafka publish, or if Kafka was down. This is the dangerous state: the RFI exists, ops can see it, but the order's fulfilment sub-status never moved and the customer never got the card. **There is no repair job.** Manual repair: re-fire the event by making any state change, or replay from the audit trail.
- **A `SENT_TO_PROVIDER` RFI whose documents were never delivered** — if the auto-submit branch's async task failed. A Slack alert fires in that case (`LuluRfiSubmissionService.java:110-114`).

#### What you'd see in logs, traces and metrics

Logs (stage format shown; prod is the same message with the logback pattern):
```
[corrId:ec86fef0f34f4680b759777fb2ef29e4] ===== HTTP Request: URI=.../goblin-service/admin/order/unified/query/single Method=POST
[corrId:ec86fef0f34f4680b759777fb2ef29e4] ===== HTTP Response: StatusCode=200 ...
[corrId:ec86fef0f34f4680b759777fb2ef29e4] RFI status updated for order UK1E4RCR6B00 to REQUESTED, notifying observers
[corrId:ec86fef0f34f4680b759777fb2ef29e4] rfi.updates event produced with id ec86fef0f34f4680b759777fb2ef29e4, entity id: UK1E4RCR6B00
```

Trace: one `servlet.request` span `post_/admin/rfi`, one `spring.handler` span `adminrficontroller.createrfi`, one `okhttp.request` span `post_/goblin-service/admin/order/unified/query/single`, optionally `.../v2/docs/search` and `.../non-doc-info/bulk-get`, one `mongo.query` aggregate (the `existsBy`), one `mongo.query` insert, two `kafka.produce` spans.

Metrics: `trace.servlet.request.hits{resource_name:post_/admin/rfi}` and `trace.spring.handler.hits{resource_name:adminrficontroller.createrfi}`.

#### Concrete end-to-end example

> A user (`11111111-2222-4333-8444-555555555555`) sends £2,000 GBP → ₹257,000 INR on order `UK1E4RCR6B00`, fulfilment provider `FALCON`, acquirer `TRUELAYER`. TRM fires `large-amount`.
>
> 1. app-server → `POST /admin/rfi` with `{order_id: "UK1E4RCR6B00", type: "TRANSFER", requested_items: [{requested_info: "DOCUMENT_PROOF", requested_for: "SOURCE_OF_FUNDS"}], request_reason: "TRM_VIOLATED", source_tenant: "compliance"}`, header `x-request-id: ec86fef0...`.
> 2. Goblin returns the order: `order_status: "PROCESSING_DEAL_IN"`, `user_id: 11111111…`, `beneficiary_id: ca8acd93…`, `account_id: null`.
> 3. Validator passes; no existing RFI.
> 4. Mapper builds one DOCUMENT item, `allowedDocTypes = [BANK_STATEMENT, SALARY_SLIP, LOAN_PROCEEDS, SALE_PROCEEDS, OTHER]`, `referenceId = 11111111…` (because `SOURCE_OF_FUNDS` → userId).
> 5. Workflow-service is asked for `{BANK_STATEMENT, SALARY_SLIP, …} × 11111111…`. It has nothing. `allInputsSubmitted = false`.
> 6. Insert: `status: REQUESTED`, `expiresAt: null`, `_class: tech.vance.rfi_service.entity.TransferRFIEntity`.
> 7. Two Kafka events with id `ec86fef0…`.
> 8. Response `200`, the exact body shown in [§8](#8-api-surface).
> 9. Downstream: app-server's `RfiCreatedEventHandler` sets the fulfilment sub-status to `RFI_REQUESTED`; `RfiCacheEventHandler` purges caches; `RfiAnalyticsEventHandler` fires a MoEngage notification. The customer sees a card in the app.

**Final DB state:** exactly the "freshly created" sample document in [§7.11](#711-sample-documents).

#### Why it's built this way

> 💡 **Why validate against Goblin instead of trusting the caller:** the caller is app-server, which already knows the order state — so on the face of it this call is redundant. But there are five distinct callers, three of which (email-service, alphadesk-api, and falcon via app-server) are reacting to *external* stimuli that may be minutes or hours stale. A partner email parsed at 14:02 may refer to an order that completed at 14:01. Validating here means one rule, enforced once, for all five.

> 💡 **Why auto-population exists at all:** it removes the single biggest source of customer friction. If we already hold the passport, asking for it again converts a two-minute unblock into a multi-hour one. The `allInputsSubmitted` short-circuit means a meaningful fraction of RFIs are resolved without the customer ever seeing them.

> ⚠️ **Changing the order of `allowedDocTypes` changes behaviour, not just presentation.** `getFirstExistingSubDocumentFor` (`:324-362`) breaks on the first complete match, so the list order is the auto-population priority. Re-ordering it silently changes which stored document gets attached.

### 10.2 Re-open RFI

#### What's happening (plain English)

A transfer already had an RFI. The customer supplied a bank statement, ops approved it, and the transfer moved on — and then the partner bank in India came back and said "actually we also need a copy of the passport." Rather than create a second RFI (which the unique index forbids anyway), we re-open the existing one and append the new ask.

Three things make this more subtle than it sounds:

- **We drop anything already on the RFI.** If the partner asks for the bank statement we already have, that item is filtered out rather than reset.
- **If nothing new is actually needed**, and the RFI was already resolved (verified or sent to the partner), we do not bother the customer at all. We push the RFI back to `SUBMITTED`, write a note in `remarks`, and Slack the ops channel saying "someone asked again but we already have everything — please review or forward."
- **We tell workflow-service to reset the customer's screen**, but only if we are actually going back to the customer *and* the RFI was not already sitting with them.

#### How it works in code

```mermaid
flowchart TD
    A["POST /admin/rfi/re-open"] --> B["findByReferenceIdAndRfiType<br/>404 if missing"]
    B --> C["goblinServiceClient.getOrder"]
    C --> D{"validateReOpenRFIRequest"}
    D -->|"type != TRANSFER"| E1["400 Re-Open not supported for this RFI type"]
    D -->|"status in {FAILED, EXPIRED}"| E2["400 Invalid state to re-open existing RFI"]
    D -->|"order not PROCESSING_DEAL_IN / ON_HOLD"| E3["400 Cannot re-open, order is already in X state"]
    D -->|ok| F["deDuplicateRequestedItems<br/>drop items already on the RFI"]
    F --> G{"nothing new<br/>AND status in<br/>{VERIFIED, SENT_TO_PROVIDER}?"}
    G -->|yes| H["moveExistingRFIToSubmittedState<br/>status=SUBMITTED, remarks set"]
    H --> H2{"auto-submit tenant?"}
    H2 -->|yes| H3["onRfiAutoSubmitted → SENT_TO_PROVIDER"]
    H2 -->|no| H4["Slack alert to ops channel"]
    G -->|no| I["populateRFIDataFromRequest for each new item"]
    I --> J["populateExistingDetails → allInputsSubmitted"]
    J --> K["append to requestedItems<br/>updateSourceOfRequest(tenant, reason, opsUser)"]
    K --> L["checkAndResetExpiry(null)<br/>no-op: getRFIExpiresAfterHours() == null"]
    L --> M{"allInputsSubmitted?"}
    M -->|yes| N["status = SUBMITTED"]
    M -->|no| O["status = RE_OPEN"]
    N --> P["save + rfiStatusUpdated(true)"]
    O --> P
    P --> Q{"NOT allInputsSubmitted<br/>AND previous status not in<br/>{REQUESTED, REJECTED}?"}
    Q -->|yes| R["resetWorkflow → workflow-service /rfi/{orderId}/reject"]
    Q -->|no| S["skip"]
    R --> T{"allInputsSubmitted AND auto-submit tenant?"}
    S --> T
    T -->|yes| U["onRfiAutoSubmitted"]
    T -->|no| V["200 RFIResponse"]
    U --> V
```

*Figure 10.2 — Re-open decision tree. The left branch (G→H) is the "we already have everything" case; the right branch is the normal append.*

Source: `AbstractRFIStrategy.java:97-187`.

**Ordering subtlety worth reading twice.** In `moveExistingRFIToSubmittedState` (`:160-187`) the observer notification happens **before** the save:

```java
rfi.setStatus(RFIStatus.SUBMITTED);
rfi.setRemarks("RE-RFI existed, but all items already present.");
rfiStatusUpdated(rfi, false);   // :168 — publishes
rfi = repo.save(rfi);           // :170 — then persists
```

Everywhere else in the codebase the save comes first. Here the event is published from an unsaved in-memory entity.

> 🔥 **Incident risk:** if `repo.save` at `:170` fails, the event has already gone out claiming the RFI is `SUBMITTED` while Mongo still says `VERIFIED`. app-server will recalculate settlement and open an Intercom ticket for an RFI that, on reload, is not submitted. This branch ran only 9 times in 30 days so the exposure is tiny, but the ordering is wrong and should be swapped.

#### Alternate paths

| Path | Behaviour |
|---|---|
| No RFI exists | `404 RFI_NOT_FOUND` (`:101-102`) |
| RFI is `LULU_REFUND` | `400` — re-open is TRANSFER-only (`TransferRFIValidator.java:43-45`) |
| RFI is `FAILED` or `EXPIRED` | `400 Invalid state to re-open existing RFI` |
| Order no longer eligible | `400 Cannot re-open RFI, order is already in {status} state` |
| Nothing new + status `REQUESTED`/`REJECTED`/`RE_OPEN`/`SUBMITTED` | Falls to the **right** branch with an empty item list: status is set to `SUBMITTED` if `allInputsSubmitted` (vacuously true for an empty list — `AtomicBoolean` starts `true` and nothing sets it false), so an RFI awaiting the customer is silently flipped to `SUBMITTED` with no items filled in. ⚠️ **This is a real bug.** See [§19.6](#196-re-open-with-no-new-items-on-an-open-rfi-force-submits-it). |
| Goblin unreachable | `500` — `getOrder` is called unguarded at `:104` |
| Auto-submit tenant | RFI jumps to `SENT_TO_PROVIDER` and documents ship to Lulu |

#### Production volume

**9 calls in 30 days.** This is the least-used write endpoint by three orders of magnitude. p50 latency 51ms.

#### Why it's built this way

> 💡 **Why re-open rather than a second RFI:** the unique index on `referenceId` makes a second RFI impossible, and more fundamentally, "what does this transfer still need from the customer?" has to have one answer. Splitting it across two documents would mean every reader has to merge them.

> 💡 **Why `resetWorkflow` is conditional:** `workflow-service`'s reject endpoint tears down and rebuilds the customer's RFI screen. If the customer is already looking at that screen (status `REQUESTED` or `REJECTED`), resetting it mid-interaction would lose whatever they had started. The guard at `:146` skips the reset in exactly those two cases.

### 10.3 Submit RFI

#### What's happening (plain English)

The customer has uploaded their bank statement in the app. The mobile app put the file directly into S3 and handed workflow-service the resulting key. Workflow-service now calls us: *"here is what the customer provided for order UK1E4RCR6B00."*

We check the RFI is actually waiting for the customer, then double-check the order has not completed or failed in the meantime — if it has, there is nothing to review, so we quietly close the RFI instead. Otherwise we merge the submitted values into the stored items, flip the RFI to `SUBMITTED`, and shout. Ops now sees it in their queue.

Then, in the background and without making the customer wait, we copy what they gave us into the two shared stores: documents into workflow-service's document library, and text answers into app-server's NonDocInfo. Next time this customer needs a bank statement, auto-population will find it.

#### How it works in code

```mermaid
sequenceDiagram
    autonumber
    participant WF as workflow-service
    participant CTL as AdminRFIController:73
    participant STR as TransferRFIStrategy:79
    participant VAL as TransferRFIValidator:92
    participant GOB as goblin-service
    participant M as MongoDB
    participant OBS as Observers → Kafka
    participant EX as defaultExecutor
    participant WFC as workflow-service /v2/docs
    participant NDI as NonDocInfo /bulk-save

    WF->>CTL: PUT /admin/rfi/{orderId}/submit
    CTL->>STR: submitTransferRFI(orderId, request)
    STR->>M: findByReferenceIdAndRfiType → 404 if absent
    STR->>VAL: validateSubmitTransferRFIRequest
    VAL->>VAL: require status in {REQUESTED, REJECTED, RE_OPEN}
    alt not input-required
        VAL-->>WF: 400 INVALID_RFI_REQUEST
    end
    STR->>GOB: getOrder(orderId)
    alt order_status is COMPLETED or FAILED
        STR->>STR: closeRFI(rfi) → status=VERIFIED, save, publish
        STR-->>WF: 200 (RFI closed, not submitted)
    end
    STR->>STR: submitRequestedItems — merge by requestedFor_requestedInfo
    STR->>M: save (status = SUBMITTED)
    STR->>OBS: rfiStatusUpdated(rfi, true)
    OBS->>OBS: rfi.updates + rfi.audit_trail
    STR->>EX: CompletableFuture.runAsync(syncGlobalData)
    STR-->>WF: 200 RFIResponse
    EX->>WFC: POST /admin/{userId}/v2/docs  (documents)
    EX->>NDI: POST /admin/non-doc-info/bulk-save  (text)
```

*Figure 10.3 — Submit. The response returns at step 12; steps 13–14 happen after the caller has already been answered.*

**Item merging** (`AbstractRFIStrategy.submitRequestedItems`, `:209-231`). The submitted items are keyed by `requestedFor + "_" + requestedInfo` (`RFIUtils.getRfiRequestedItemsMapKey`, `:32-34`), then the code walks the **stored** items and merges any that have a match. Two consequences:

- A submitted item that matches nothing stored is **silently discarded**. No error, no log.
- A stored item with no submission is left untouched — so a partial submit is accepted and still flips the whole RFI to `SUBMITTED`.

Per-type merge logic (`TransferRFIMapper.java:405-478`):

```java
// TransferRFIMapper.java:431-439  — submitDocumentItem
if (submittedValue.getFrontValue() != null) {
  itemValue.setFrontValue(submittedValue.getFrontValue());
  itemValue.setFrontStatus(RFIStatus.SUBMITTED);
}
if (submittedValue.getFrontValue() != null) {      // <-- :436  should be getBackValue()
  itemValue.setBackValue(submittedValue.getBackValue());
  itemValue.setBackStatus(RFIStatus.SUBMITTED);
}
```

> 🔥 **Confirmed bug at `TransferRFIMapper.java:436`.** The guard for the *back* side tests the *front* value. Two failure cases follow. (a) If the customer resubmits only the back page after a partial rejection — front already accepted, back rejected — `submittedValue.getFrontValue()` is null, the block is skipped, and **the newly uploaded back page is dropped on the floor** while the RFI still flips to `SUBMITTED`. Ops sees a submission with a missing back page. (b) If the front is present and the back is not, `setBackValue(null)` overwrites any previously stored back value with null and then marks `backStatus = SUBMITTED`. This defect is independently recorded in `docs/eventbus-batch-drop-incident.md:314-317`. It has not been fixed.

**Background sync** (`TransferRFIStrategy.java:108-156`). Guarded to statuses `{SUBMITTED, VERIFIED}` (`:123`). For each item:

- `DOCUMENT` → `getSubmittedWorkflowDocs` (`:689-734`) expands `selectedDocument` into sub-documents and emits one `{sub_document_type, reference_id, url, source: "USER", reference_type}` per side that has a value.
- `TEXT` → `getUpdatedNonDocItems` (`:736-764`) emits `{reference_id, reference_type, info_type, value}`, but **only for `PROFESSION` and `RELATIONSHIP`** — `NonDocInfoType.convertFromRFIRequestedInfo` returns `null` for everything else (`NonDocInfoType.java:21-27`). So `PURPOSE_OF_TRANSFER` answers are never persisted to NonDocInfo and never auto-populate on a later RFI.

Failures in the sync are caught at three levels: the whole task (`:110-115`), the NonDocInfo call specifically (`:148-155`), and inside each client. Nothing propagates to the caller and nothing alerts.

#### Alternate paths

| Path | Behaviour |
|---|---|
| No RFI | `404 RFI_NOT_FOUND` |
| RFI not in `{REQUESTED, REJECTED, RE_OPEN}` | `400`, logged `"RFI not requested, skip submit {orderId}"`. **9 occurrences in 30 days.** |
| Order already `COMPLETED` or `FAILED` | RFI is **closed** (set to `VERIFIED`) and returned. HTTP 200, but the customer's submission is discarded. |
| `LULU_REFUND` submit | Different path entirely: gate is `status == REQUESTED` only; result is `VERIFIED`, not `SUBMITTED`; no Goblin check, no background sync (`LuluRefundRFIStrategy.java:46-64`) |
| Goblin unreachable | `500` — the `getOrder` at `:86` is unguarded |
| Workflow-service down during sync | Documents are not mirrored. RFI is correct; future auto-population misses. Silent. |
| Duplicate submit | Second call hits the `isRequestedFromUser` gate (status is now `SUBMITTED`) → `400` |

#### Production volume and behaviour

| Metric | Value (30d prod) |
|---|---|
| Calls | 6,382 (~213/day, range 144–347) |
| Errors | 10 (9 × 400, 1 × 500) |
| p50 / p95 / p99 | 40.0 ms / 60.7 ms / 303 ms |
| Max | **35.17 s** — the single slowest request in the whole service, and it is a Goblin call: `max:trace.okhttp.request{resource_name:post_/goblin-service/...}` is also 35.169 s. Same request. |

> 🔥 **Incident risk:** with `call-timeout-seconds: 50` on the Goblin client and no retry, a Goblin stall parks a submit request thread for up to 50 seconds. The one observed 35-second submit is the tail of that. Tomcat has 200 threads in prod, so it takes a sustained Goblin outage to exhaust them, but the mechanism is there.

#### Concrete example

> Order `UK1E4RCR6B00`, RFI in `REQUESTED` with one `DOCUMENT_PROOF`/`SOURCE_OF_FUNDS` item.
> Workflow-service sends `submitted_items: [{requested_info: "DOCUMENT_PROOF", requested_for: "SOURCE_OF_FUNDS", value: {input_type: "DOCUMENT", selected_document: "BANK_STATEMENT", front_value: "11111111/workflow-docs/USER/11111111/SOURCE_OF_FUNDS-DOCUMENT_PROOF-BANK_STATEMENT-1776160361461.jpg", front_status: "SUBMITTED", back_value: null, back_status: "SUBMITTED"}}]`.
> Goblin says the order is still `PROCESSING_DEAL_IN`. Merge sets `selectedDocument = BANK_STATEMENT` (allowed list has 5 entries, so the customer's choice is honoured — `:426-429`), `frontValue` = the key, `frontStatus = SUBMITTED`. RFI status → `SUBMITTED`, `previousStatus = REQUESTED`.
> Two Kafka events. Background: one `SubmitWorkflowDocItem{sub_document_type: "BANK_STATEMENT", reference_id: "11111111…", url: "…jpg", source: "USER", reference_type: "USER"}` posted to workflow-service. No NonDocInfo items (no TEXT items on this RFI).
> Downstream: `RfiSubmittedEventHandler` recalculates settlement; `RfiIntercomEventHandler` opens a support ticket; `RfiCacheEventHandler` purges caches.

#### Why it's built this way

> 💡 **Why the terminal-order check on submit:** the customer might be uploading a document at the exact moment the transfer completes or fails through some other route (a payment webhook, an ops cancellation). Accepting the submission and leaving the RFI `SUBMITTED` would put a permanently un-actionable item in the ops queue. Closing it instead keeps the queue clean. The cost is that the customer's upload is discarded with a `200` and no explanation.

> 💡 **Why the sync is asynchronous:** it is two extra HTTP round-trips (p50 12.6ms + 13.2ms) that the customer does not need to wait for, and neither of them affects correctness of the RFI itself. They only make *future* RFIs cheaper.

### 10.4 Update RFI (verify / reject / fail / send-to-provider)

#### What's happening (plain English)

An ops reviewer in AlphaDesk opens the submitted RFI, looks at the bank statement, and clicks one of four buttons:

- **Verify** — looks good. The transfer is cleared to proceed.
- **Reject** — not good enough, with a reason per document side. The customer is asked again.
- **Send to provider** — the documents are fine on our side; forward them to the partner bank who asked.
- **Fail** — this cannot be resolved. Downstream, the customer's money is refunded.

All four go through the same endpoint with a different `status` in the body. Before doing anything we re-check the order with Goblin, because the world may have moved: if the order completed, we close the RFI and ignore the reviewer's decision; if the order *failed*, we override whatever they clicked and force `FAILED`.

#### How it works in code

```mermaid
sequenceDiagram
    autonumber
    participant AD as alphadesk-api
    participant CTL as AdminRFIController:62
    participant STR as TransferRFIStrategy:160
    participant VAL as TransferRFIValidator:108
    participant GOB as goblin-service
    participant M as MongoDB
    participant WFC as workflow-service
    participant NDI as NonDocInfo
    participant LULU as lulu-fulfillment
    participant OBS as Observers → Kafka

    AD->>CTL: PUT /admin/rfi/{orderId}/{rfiType} + alphadesk-user-id header
    CTL->>CTL: request.opsManagerUserId = MDC["alphadesk-user-id"]
    CTL->>STR: updateTransferRFI(orderId, type, request)
    STR->>M: findByReferenceIdAndRfiType → 404 if absent
    STR->>VAL: validateUpdateTransferRFIRequest
    VAL->>VAL: require current status in {SUBMITTED, SENT_TO_PROVIDER}
    VAL->>VAL: require target status in {VERIFIED, REJECTED, FAILED, SENT_TO_PROVIDER}
    alt either check fails
        VAL-->>AD: 400 INVALID_RFI_REQUEST
    end
    STR->>GOB: getOrder(orderId)
    alt order_status == COMPLETED
        STR->>STR: closeRFI(rfi)  →  returns early
        STR-->>AD: 200 (reviewer decision ignored)
    else order_status == FAILED
        STR->>STR: request.status = FAILED  (override)
    end
    STR->>STR: merge per-item front/back statuses + rejection reasons
    STR->>M: save (status, opsManagerUserId, rejectionMessage, extras.ops_populate)
    alt REJECTED
        STR->>WFC: POST /admin/{userId}/rfi/{orderId}/reject   (synchronous)
        STR->>NDI: POST /admin/non-doc-info/mark-rejected      (synchronous)
    else SENT_TO_PROVIDER and sourceTenant == lulu-fulfillment
        STR-->>LULU: (async) LuluRfiSubmissionService.submitRfiDocs
    else FAILED
        STR->>GOB: POST /admin/api/v1/rfi/update {rfiUpdateType: FAILED}
    else VERIFIED
        STR->>STR: no-op — handled by app-server event handler
    end
    STR->>OBS: rfiStatusUpdated(rfi, true)
    OBS->>OBS: rfi.updates + rfi.audit_trail
    STR-->>AD: 200 RFIResponse
```

*Figure 10.4 — Update. Note steps 9–12: Goblin can silently rewrite the reviewer's decision.*

**Side-effect dispatch** (`TransferRFIStrategy.java:214-219`):

```java
switch (rfi.getStatus()) {
  case REJECTED         -> rfiRejected(rfi);        // resetWorkflow + rejectNonDocInfo, SYNCHRONOUS
  case SENT_TO_PROVIDER -> rfiSentToProvider(rfi);  // async Lulu submission, only for lulu tenant
  case VERIFIED         -> rfiVerified(rfi);        // deliberately empty
  case FAILED           -> rfiFailed(rfi);          // goblinServiceClient.rfiFailed
}
```

**Item update logic** (`TransferRFIMapper.java:480-535`). Only `DOCUMENT` and `TEXT` are handled — `BANK_ACCOUNT_DETAILS` items are ignored entirely (`:482-486` has no third branch). On rejection of a side, the stored S3 key is **nulled out** (`:502`, `:510`, `:532`). If both sides are rejected, `selectedDocument` is cleared too (`:514-517`) so the customer must choose again.

For a `TEXT` item, the `front_status` field of the update request drives the item's single `status` (`:528-534`) — the request DTO has no dedicated text status field.

**`extras.ops_populate`** (`:210`, `TransferRFIEntity.java:101-112`, `TransferRFIStrategy.java:291-298`): if the request body's `extras` map contains an `ops_populate` key whose value is a map, it is merged (not replaced) into `entity.extras.ops_populate`. It is only ever read again by `LuluRfiSubmissionService` (`:92-93`), which forwards it to lulu-fulfillment. Everything else in `extras` sent on an update is **discarded** — only `ops_populate` survives.

#### Alternate paths

| Path | Behaviour |
|---|---|
| No RFI | `404` |
| RFI not `SUBMITTED`/`SENT_TO_PROVIDER` | `400`, logged `"RFI not submitted, skip update {orderId}"` |
| Target status not one of the four | `400`, logged `"RFI status update not allowed for order {} to {}"`. **22 occurrences in 30 days** — the largest single 400 source. |
| Order `COMPLETED` | `closeRFI` runs, **but the return value is discarded**: `closeRFI(rfi)` at `:171` (no assignment) then `return new RFIResponse(rfi)` at `:172`. Since `closeRFI` mutates the same object this happens to be correct — but it is fragile, and it differs from the submit path which does assign (`:89`). |
| Order `FAILED` | The reviewer's chosen status is silently replaced with `FAILED`, triggering a refund downstream. **No log line records the override.** |
| `LULU_REFUND` update | Completely inert: logs `"Update RFI not supported for LULU"` and returns the unchanged RFI with **HTTP 200** (`LuluRefundRFIStrategy.java:67-75`). A caller cannot tell it did nothing. |
| Goblin unreachable | `500` — unguarded `getOrder` at `:168` |
| Workflow reject fails | Swallowed inside the client; the RFI is `REJECTED` but the customer's screen was never reset |
| Lulu submission fails | Slack alert; RFI stays `SENT_TO_PROVIDER` with documents undelivered |

#### Production volume

| Metric | Value (30d prod) |
|---|---|
| Calls | 6,418 (~214/day, range 143–352) |
| Errors | 22, all `400` |
| p50 / p95 / p99 | 50.2 ms / 76.0 ms / 116 ms |
| Max | 27.3 s (Goblin tail) |
| Workflow reject calls | 4,202 → **~65% of updates are rejections** |
| NonDocInfo mark-rejected calls | 868 |
| Goblin `rfiFailed` calls | 106 → **~1.7% of updates are failures** |

> 💡 **How to read that:** submit count (6,382) and update count (6,418) are almost identical, which means essentially every submission gets an ops decision — the queue is being worked, not accumulating. But 4,202 of those decisions are rejections. Combined with ~118 RFIs created per day and ~213 submissions per day, the picture is roughly **1.8 submissions per RFI**: most RFIs go round the reject/resubmit loop at least once. That is a product-quality signal worth watching — it is the difference between a customer unblocking their transfer in ten minutes and in two days.

#### Why it's built this way

> 💡 **Why `rfiRejected` is synchronous while everything else is async or event-driven:** rejection must leave three systems consistent — the RFI (item status `REJECTED`, S3 key dropped), workflow-service (customer's screen reset so they can re-upload), and NonDocInfo (the stored text marked rejected so it does not auto-populate again). If workflow-service were not reset, the customer would see a completed screen with nothing to do. `TransferRFIStrategy.java:274-278` comments this explicitly: *"Workflow rejection and NonDocInfo rejection are synchronous (data consistency)."*

> 💡 **Why `rfiFailed` calls Goblin directly rather than emitting an event:** `TransferRFIStrategy.java:252` says *"Goblin needs immediate notification."* Failure means a refund, and the order service needs to know before anything else acts on the order. Everything else about a failure — the actual refund, the fulfilment update, the Slack alert — is still event-driven via `RfiFailedEventHandler`.

> ⚠️ **The Goblin `FAILED` override is the highest-consequence silent behaviour in the service.** An ops reviewer clicks "Verify"; if Goblin happens to report the order as `FAILED` at that instant, the RFI is marked `FAILED` and a refund is initiated. The reviewer sees a `200` and a response body saying `FAILED`, but no log line explains why their decision was changed. If you are ever debugging "ops says they approved it but it got refunded", this is the mechanism — `TransferRFIStrategy.java:173-175`.

### 10.5 Close RFI

#### What's happening (plain English)

An order finished — either it completed successfully or it failed — and app-server tells us so we can tidy up. If the RFI is still open (waiting on the customer or waiting on ops), we mark it `VERIFIED`, which is this service's way of saying "no longer outstanding". If it is already resolved, we do nothing at all.

This endpoint is called a *lot* — 625,000 times in 30 days — and does nothing about 99.8% of the time.

#### How it works in code

`AdminRFIController.java:85-89` → `RFIServiceImpl.java:170-177` → `TransferRFIStrategy.java:258-266`:

```java
@Override
public TransferRFIEntity closeRFI(TransferRFIEntity transferRFIEntity) {
  if (!RFIUtils.isPendingForReview(transferRFIEntity) && !RFIUtils.isRequestedFromUser(transferRFIEntity)) {
    return transferRFIEntity;                       // no-op for VERIFIED / FAILED / EXPIRED
  }
  transferRFIEntity.setStatus(RFIStatus.VERIFIED);
  transferRFIEntity = repo.save(transferRFIEntity);
  rfiStatusUpdated(transferRFIEntity, false);       // analytics flag false — and ignored anyway
  return transferRFIEntity;
}
```

So it acts only when the current status is one of `{SUBMITTED, SENT_TO_PROVIDER, REQUESTED, REJECTED, RE_OPEN}`.

For `LULU_REFUND`, `closeRFI` is not overridden, so it falls through to `AbstractRFIStrategy.java:190-193`, which logs `"CLOSE rfi not supported for type LULU_REFUND"` and returns unchanged. That log line is expected, not an error — `docs/deployment.md:12` calls it out.

If no RFI exists for the order, `RFIServiceImpl.java:172-174` returns silently. The endpoint always returns `200` with `"data": null`.

```mermaid
flowchart LR
    A["POST /admin/rfi/{orderId}/{type}/close"] --> B{"RFI exists?"}
    B -->|no| Z["200, data: null"]
    B -->|yes| C{"type"}
    C -->|LULU_REFUND| L["log 'CLOSE rfi not supported' → 200"]
    C -->|TRANSFER| D{"status pending-review<br/>OR awaiting-user?"}
    D -->|no| Z
    D -->|yes| E["status = VERIFIED"]
    E --> F["save"]
    F --> G["rfi.updates + rfi.audit_trail"]
    G --> Z
```

*Figure 10.5 — Close. Three of the four paths write nothing.*

#### Production volume

| Metric | Value (30d prod) |
|---|---|
| Calls | **625,033** — the second-busiest endpoint (~20,800/day) |
| Errors | 0 |
| p50 / p95 / p99 | 2.84 ms / 3.49 ms / 4.57 ms |
| Max | 516 ms |
| Mongo reads it drives | 625,190 of the 676,078 `findByReferenceIdAndRfiType` calls |
| Estimated writes | ❓ **~1,350 over 30 days (≈0.2%)** — inferred by subtracting known submit/update/re-open writes (12,782) from total document updates (14,132). Not directly instrumented. |

#### Why it's built this way

> 💡 **Why HTTP and not an order-lifecycle event:** `CLAUDE.md` records the reasoning. `closeRFI` is embedded in a larger app-server orchestration (cache purge, rewards, analytics) that has to happen in a specific order; and not every terminal order state goes through Goblin — payment webhooks and user cancellations happen inside app-server. Making it an event would have meant either publishing from two places or missing cases.

> ⚠️ **Gotcha: closing an RFI sets it to `VERIFIED`, not to some distinct "closed" state.** From the data you cannot distinguish "ops approved this" from "the order finished so we stopped caring". Both look like `VERIFIED`. The only tell is that a close publishes with `sendAnalytics = false` — and since that flag is not in the payload, downstream cannot tell either. If you need to report on genuine ops approvals, `VERIFIED` over-counts.

> 💡 **Why the volume is so high:** app-server calls it on **every** order reaching a terminal state, not only orders that had an RFI. With ~20,800 calls/day against ~118 RFIs created/day, the ratio is about 176:1. Each call is a single indexed Mongo lookup at ~1.6ms, so it is cheap — but it is a third of this service's Mongo read load doing nothing.

### 10.6 Read paths

Three endpoints read RFIs without presigning. They differ in what they filter and whether they can write.

#### What's happening (plain English)

- **`GET /admin/rfi/{orderId}/{rfiType}`** — "give me *the* RFI for this order of this kind." Returns `null` data if there is none.
- **`GET /admin/rfi/{orderId}/active`** — "what is currently outstanding on this order?" Returns a map keyed by RFI type, with expired ones filtered out. This is the single busiest endpoint in the service.
- **`GET /admin/rfi/order/{orderId}`** — "give me everything, including finished and expired ones." A flat list, no filtering, no expiry check.

The first two have a side effect that surprises people: **reading can write.** If an RFI is past its deadline and still waiting on the customer, the read flips it to `EXPIRED` first, saves it, and publishes an event. There is no scheduled expiry job — expiry happens lazily, whenever someone happens to look.

#### How it works in code

```mermaid
flowchart TD
    subgraph one["GET /{orderId}/{rfiType} — RFIServiceImpl:59"]
        A1["findByReferenceIdAndRfiType"] --> A2{"found?"}
        A2 -->|no| A3["return null → 200 with data:null"]
        A2 -->|yes| A4["checkAndExpireRFI"]
        A4 --> A5["new RFIResponse"]
    end
    subgraph two["GET /{orderId}/active — RFIServiceImpl:77"]
        B1["findByReferenceId (all types)"] --> B2["bulkCheckAndExpireRFIs"]
        B2 --> B3["drop status == EXPIRED"]
        B3 --> B4["Map&lt;RFIType, RFIResponse&gt;"]
    end
    subgraph three["GET /order/{orderId} — RFIServiceImpl:96"]
        C1["findByReferenceId"] --> C2["map to RFIResponse, no filtering, no expiry"]
    end
    subgraph exp["checkAndExpireRFI — RFIServiceImpl:204"]
        D1{"status.isInputRequired()<br/>i.e. REQUESTED or REJECTED"} -->|no| D2["return unchanged"]
        D1 -->|yes| D3{"expiresAt in the past?"}
        D3 -->|no| D2
        D3 -->|yes| D4["status = EXPIRED"]
        D4 --> D5["repo.save"]
        D5 --> D6["strategy.rfiStatusUpdated(rfi, true)<br/>→ two Kafka events"]
    end
```

*Figure 10.6 — The three plain read paths and the shared lazy-expiry routine.*

The bulk variant (`RFIServiceImpl.java:215-236`) differs from the single one in one important way: it also calls `strategy.rfiFailed(rfi)` before publishing.

```java
// RFIServiceImpl.java:229-233
updatedRFIs.forEach(rfi -> {
  IRFIStrategy strategy = rfiStrategyFactory.getStrategy(rfi.getRfiType());
  strategy.rfiFailed(rfi);                    // TRANSFER: notifies Goblin rfiUpdateType=FAILED
  strategy.rfiStatusUpdated(rfi, true);
});
```

> ⚠️ **Gotcha: expiring an RFI in bulk tells Goblin the RFI *failed*, but expiring one singly does not.** `checkAndExpireRFI` (`:204-213`) publishes the event but never calls `rfiFailed`. `bulkCheckAndExpireRFIs` does. So the same logical transition (`REQUESTED → EXPIRED`) produces a different set of side effects depending on which endpoint the reader happened to hit. Since `expiresAt` is always null today, neither path fires — but this asymmetry is live code waiting for expiry to be re-enabled.

> ⚠️ **Gotcha: the `active` endpoint returns a map, so an order can never have two RFIs of the same type in the response** — `rfisMap.put(rfi.getRfiType(), ...)` (`:87`) silently keeps the last one. The comment at `:84` admits the assumption: *"assuming for each order, there will only single rfi for each type"*.

> ⚠️ **Gotcha: `GET /admin/rfi/order/{orderId}` skips expiry entirely.** It can therefore return an RFI as `REQUESTED` that the `active` endpoint would have shown as `EXPIRED`. Two endpoints, two answers, same order.

#### Production volume

| Endpoint | Calls (30d) | Share of all traffic | p50 | p95 | p99 | Max | Errors |
|---|---|---|---|---|---|---|---|
| `GET /{orderId}/active` | **1,842,522** | 43.2% | 2.84 ms | 3.51 ms | 3.93 ms | 964 ms | 0 |
| `GET /order/{orderId}` | 86,556 | 2.0% | 2.92 ms | 3.57 ms | 3.99 ms | 220 ms | 0 |
| `GET /{orderId}/{rfiType}` | 39,733 | 0.9% | 3.08 ms | 3.79 ms | 4.18 ms | 82 ms | 0 |

> 💡 **How to read this:** `/active` at 1.84M calls in 30 days is ~61,400/day, ~43 calls/minute. That is far more than the ~118 RFIs created per day, so the overwhelming majority of these calls are on orders with **no RFI at all** — the caller (app-server building transfer state) asks every time regardless. It is a cheap indexed lookup, but it is 43% of this service's entire request volume answering "no".

#### Why it's built this way

> 💡 **Why expiry is lazy instead of scheduled:** the service deliberately has no scheduler, no queue consumer and no background thread ([§9](#9-async-surface-queues-events-schedulers)). Making it stateless in that sense means any number of instances can run with no leader election, no cron de-duplication and no partial-run recovery. The cost is that expiry only happens when someone reads, so an RFI nobody looks at is never expired — and the `/sync/bulk` endpoint exists precisely to let an external scheduler drive the sweep. That endpoint has been called zero times in 30 days.

> 💡 **Why three read endpoints instead of one with query parameters:** each has a different caller with a different need. `/active` is app-server assembling transfer state and only cares about what is outstanding. `/{orderId}/{rfiType}` is a targeted lookup by workflow-service. `/order/{orderId}` is AlphaDesk wanting the full history including resolved and expired RFIs. Collapsing them into one endpoint with flags would mean every caller has to know about expiry semantics.

### 10.7 Presigned read paths

#### What's happening (plain English)

When an ops reviewer opens an RFI in AlphaDesk, they need to actually *look* at the bank statement. The RFI stores an S3 key, not a URL — and the S3 bucket is private. So these two endpoints return the same RFI data but with every document key swapped for a temporary, signed URL that lets the browser fetch the file directly from S3 for the next fifteen minutes.

Signing is pure local cryptography. It does not call S3, so it cannot fail because S3 is slow or down.

#### How it works in code

`RfiPresignService.java:35-49` walks the response and rebuilds only `DOCUMENT` items, leaving `TEXT` and `BANK_ACCOUNT_DETAILS` untouched (`:51-82`). For each side:

```java
// service/RfiPresignService.java:84-106
private String generatePresignedUrl(String s3KeyOrUrl) {
  if (s3KeyOrUrl == null || s3KeyOrUrl.isBlank()) return null;
  try {
    String key = extractS3Key(s3KeyOrUrl);                       // strips scheme+host if a full URL
    GetObjectRequest get = GetObjectRequest.builder()
        .bucket(s3Properties.getDocumentBucket()).key(key).build();
    GetObjectPresignRequest req = GetObjectPresignRequest.builder()
        .signatureDuration(Duration.ofMinutes(s3Properties.getPresignDurationMinutes()))  // 15
        .getObjectRequest(get).build();
    return s3Presigner.presignGetObject(req).url().toExternalForm();
  } catch (Exception e) {
    log.warn("Failed to generate presigned URL for key: {}, returning raw value. error: {}", s3KeyOrUrl, e.getMessage());
    return s3KeyOrUrl;                                            // fall back to the raw key
  }
}
```

```mermaid
sequenceDiagram
    autonumber
    participant AD as alphadesk-api
    participant CTL as AdminRFIController:104
    participant SVC as RFIServiceImpl:187
    participant M as MongoDB
    participant PS as RfiPresignService:35
    participant SDK as S3Presigner (local, no network)

    AD->>CTL: GET /admin/rfi/order/{orderId}/presigned
    CTL->>SVC: getRFIForOrderWithPresignedUrls(orderId)
    SVC->>M: findByReferenceId(orderId)
    alt no RFI for this order
        SVC-->>AD: 404 RFI_NOT_FOUND (2,804 times in 30 days)
    end
    SVC->>SVC: take rfis.get(0) — no ordering clause
    SVC->>PS: withPresignedUrls(response)
    loop each requested item
        alt input_type == DOCUMENT
            PS->>PS: extractS3Key(front_value / back_value)
            PS->>SDK: presignGetObject(bucket, key, 15 min)
            SDK-->>PS: signed URL (pure local crypto)
            PS->>PS: rebuild RFIDocumentTypeItemValue with signed URLs
        else TEXT or BANK_ACCOUNT_DETAILS
            PS->>PS: pass through unchanged
        end
    end
    opt presign throws
        PS->>PS: log.warn, return the RAW S3 key
    end
    PS-->>AD: 200 RFIResponse with signed URLs
```

*Figure 10.6b — Presigned read. Note step 5: the 404 branch is 8% of this endpoint's traffic, and the `opt` at the end is the silent fallback that leaks a raw key.*

`extractS3Key` (`:108-122`) handles both bare keys and full `https://` URLs by taking the URI path minus the leading slash — so historical values stored as full URLs still work.

| Endpoint | Query | Returns | Not-found behaviour |
|---|---|---|---|
| `GET /admin/rfi/order/{orderId}/presigned` | `findByReferenceId(orderId)` | **The first** RFI only — `rfis.get(0)` (`RFIServiceImpl.java:192`) | `404 RFI_NOT_FOUND` |
| `GET /admin/rfi/user/{userId}/presigned` | `findByUserId(userId)` | A list of all the user's RFIs | Empty list, `200` |

> ⚠️ **Gotcha: `/order/{orderId}/presigned` returns `rfis.get(0)` with no ordering clause.** `findByReferenceId` is a derived query with no sort, so if an order somehow has both a `TRANSFER` and a `LULU_REFUND` RFI, which one comes back is whatever MongoDB's natural order gives you — effectively insertion order, but not guaranteed. There is no filter by type on this endpoint.

> ⚠️ **Gotcha: presign failure degrades silently to leaking the raw S3 key.** The catch at `:101-105` returns the unsigned key. AlphaDesk then renders an image tag pointing at a string that is not a URL, and the reviewer sees a broken image with no explanation. Look for `Failed to generate presigned URL for key:` at WARN.

> ⚠️ **Gotcha: presign uses `s3Properties.getDocumentBucket()` for every key.** If a document was ever written to a different bucket, the signed URL points at the wrong bucket and returns 403. The stored value carries no bucket information.

#### Production volume

| Endpoint | Calls (30d) | p50 | p95 | p99 | Max | Errors |
|---|---|---|---|---|---|---|
| `GET /order/{orderId}/presigned` | 34,681 | 3.82 ms | 5.22 ms | 6.03 ms | 304 ms | **2,804 × 404 (8.1%)** |
| `GET /user/{userId}/presigned` | 18,318 | 3.82 ms | 5.85 ms | 7.77 ms | 256 ms | 0 |

> 🔥 **The 8.1% error rate on `/order/{orderId}/presigned` is the entire non-routing error budget of this service.** 2,804 of the service's 2,885 handler errors come from this one endpoint returning `RFI_NOT_FOUND`. It is almost certainly a caller asking about an order that has no RFI, using an endpoint that throws instead of returning empty. Two options: change the caller to use `/admin/rfi/order/{orderId}` (which returns `[]`), or change this endpoint to return `null` data like its sibling `GET /{orderId}/{rfiType}` does. Until then, the error-rate anomaly monitor is permanently baselined against an 8% floor on this route, which reduces its sensitivity. See [§19.4](#194-the-presigned-endpoint-404-flood).

No S3 API spans appear in Datadog for this service (`trace.aws.http` shows only `ssm.getparametersbypath` ×70 and `secretsmanager.getsecretvalue` ×35, both at startup), which confirms presigning does no network I/O.

#### Why it's built this way

> 💡 **Why presign at all rather than proxying the file:** the documents are passport scans and bank statements sitting in a private bucket. Proxying them through this service would mean every ops page load streams megabytes through a JVM that is otherwise doing 2ms indexed lookups, and it would put file bytes on the read path for the first time. Presigning hands the browser a time-boxed capability and keeps this service out of the data path entirely — it never touches S3 on this endpoint.

> 💡 **Why 15 minutes:** long enough for a reviewer to open several documents in tabs and work through them, short enough that a URL copied into a ticket or a Slack message stops working the same session. It is configurable per environment (`aws.s3.presign-duration-minutes`) but has never been overridden.

> 💡 **Why these are separate endpoints rather than a flag on the existing reads:** signing is not free (one HMAC per document side) and the vast majority of reads — `/active` at 43% of traffic — never display a document. Making presigning opt-in by endpoint keeps the hot path cheap.

### 10.8 Search

#### What's happening (plain English)

The ops console needs a queue view: "show me all submitted TRM RFIs from the last 24 hours, newest first, page 2." That is this endpoint. It is the only place in the service that builds a dynamic query.

#### How it works in code

`RFIServiceImpl.java:103-140`, using `MongoTemplate` rather than the repository:

```java
String sortKey = VALID_SORT_KEYS.contains(request.getSortKey()) ? request.getSortKey() : "createdAt";
Sort.Direction dir = "ASC".equalsIgnoreCase(request.getSortValue()) ? ASC : DESC;
Pageable paging = PageRequest.of(request.getPage(), request.getPageSize(), Sort.by(dir, sortKey));

Query query = new Query();
if (query != null && !empty) query.addCriteria(Criteria.where("referenceId").regex(request.getQuery()));
if (rfiType     present)     query.addCriteria(Criteria.where("rfiType").is(request.getRfiType()));
if (status      present)     query.addCriteria(Criteria.where("status").is(request.getStatus()));
if (reason      present)     query.addCriteria(Criteria.where("requestReason").is(request.getRequestReason()));
if (pendingForHours != null) query.addCriteria(Criteria.where("requestedAt").gte(now - hours));

long totalCount = mongoTemplate.count(Query.of(query).limit(-1).skip(-1), TransferRFIEntity.class);
List<TransferRFIEntity> results = mongoTemplate.find(query.with(paging), TransferRFIEntity.class);
```

`VALID_SORT_KEYS` is `{"createdAt", "requestedAt"}` (`:54`) — an allow-list, so sort-key injection is not possible.

Response is a `PageResponse<RFIResponse>` with `data`, `total_pages`, `page`, `page_size`, `total_results`.

> 🔥 **Incident risk: `Criteria.where("referenceId").regex(request.getQuery())` passes caller input straight into a MongoDB regex.** Three problems. (1) **No index use** — an unanchored regex cannot use the `referenceId` index, so every search with a `query` term is a full collection scan on a database shared with app-server. (2) **ReDoS** — a caller sending a catastrophic-backtracking pattern such as `(a+)+$` can pin a Mongo thread. (3) **No `page_size` cap** — `PageRequest.of(page, pageSize)` accepts any integer. The mitigation today is that the only caller is alphadesk-api behind ops auth, and volume is 329 calls in 30 days. The fix is to anchor the pattern (`"^" + Pattern.quote(query)`) and cap `page_size`.

> ⚠️ **Gotcha: `pending_for_hours` does the opposite of what it sounds like.** The name suggests "RFIs pending for longer than N hours" — i.e. a staleness filter. The code is `requestedAt >= now - hours` (`:123-124`), which selects RFIs requested **within** the last N hours: the *newest* ones, not the oldest. `docs/rfi-api-guide.md` describes it correctly ("filters RFIs created within the last N hours") but the field name is misleading and an ops user building a "what's been stuck longest" view will get the inverse.

> ⚠️ **Gotcha: `status`, `rfi_type` and `request_reason` are matched as raw strings, not enums.** `Criteria.where("status").is("submitted")` (lowercase) matches nothing and returns an empty page with `200`. There is no validation that the value is a legal enum name.

#### Production volume

329 calls in 30 days (~11/day). p50 10.7 ms, p95/p99 11.3 ms, max 97 ms. Zero errors. Two Mongo operations per call (a `count` aggregate and a `find`), 331 of each observed.

#### Why it's built this way

> 💡 **Why `MongoTemplate` instead of a Spring Data derived query:** the filters are all optional and independently combinable — five fields giving 32 possible predicates. A derived query would need 32 method signatures or a `@Query` with conditional JSON. `MongoTemplate` with incrementally-added `Criteria` is the idiomatic answer, and it is the only place in the service that needs it.

> 💡 **Why a sort-key allow-list:** `VALID_SORT_KEYS` (`RFIServiceImpl.java:54`) exists because the sort key goes straight into `Sort.by(...)`. Without the allow-list a caller could sort on any field, including one with no index, and turn a paged query into a full in-memory sort. The `query` regex, by contrast, has no such protection — see the incident-risk callout above. The inconsistency suggests the allow-list was added in response to a specific problem and the regex was never revisited.

### 10.9 Bulk expire

#### What's happening (plain English)

An external scheduler is supposed to hand us a list of RFI document ids and say "check whether any of these have run out of time." For each one that has, we mark it expired and publish. It is the only intended non-lazy expiry mechanism.

**It has never been called in production during the observed window.** Combined with the fact that no RFI ever gets an `expiresAt` (see [§7.2](#72-full-schema-transfer_rfi)), the entire expiry subsystem is currently inert.

#### How it works in code

`AdminRFIController.java:79-83` → `RFIServiceImpl.java:161-167` → `bulkCheckAndExpireRFIs` (`:215-236`).

```java
public void bulkSyncExpiredRFIs(List<String> rfiIds) {
  List<TransferRFIEntity> rfis = repo.findByIdIn(rfiIds);
  if (rfis.isEmpty()) return;
  bulkCheckAndExpireRFIs(rfis);
}
```

The ids are **MongoDB `_id` values**, not order ids. Response is `WebhookRes` — `{"status":"Success"}` — not `CommonResponse`. It returns success unconditionally, even if every id was unknown.

> ⚠️ **Gotcha: no batch-size limit and no request validation.** `BulkSyncExpiredRFIsReq` has no `@NotNull` or `@Size`, and the controller does not use `@Valid`. A caller sending `{"rfi_ids": null}` gets an NPE inside `findByIdIn` → `500`. A caller sending 100,000 ids gets a 100,000-document `$in` query loaded into memory, then up to 100,000 saves and 200,000 Kafka events, all inside one synchronous HTTP request.

#### Production volume

**0 calls in 30 days.** The resource does not appear in `trace.servlet.request.hits` breakdown at all.

#### Why it's built this way

> 💡 **Why an HTTP endpoint instead of a `@Scheduled` method:** the same reason there is no other scheduler here. With two or more instances running, an in-process cron would either run N times or need leader election. Pushing the trigger outside means the service stays stateless and horizontally trivial, and whoever owns the schedule owns the batching and the retry policy too.

> 💡 **Why it takes document ids rather than a query:** the caller — presumably a job with its own view of which RFIs are near their deadline — already knows the candidate set. Making this endpoint do the "find expiring RFIs" query itself would put an unindexed scan on `expiresAt` into a service that has no index for it.

> ⚠️ Neither of those justifications is worth much while `expiresAt` is always null ([§19.2](#192-expiry-is-switched-off-and-nobody-may-realise)). This endpoint is currently a well-designed door onto an empty room.

### 10.10 Sub-flow: Lulu / DigiNine document delivery

#### What's happening (plain English)

For one specific partner — Lulu, reached through an integration called DigiNine — we do not just tell them documents are ready; we physically send the files. When an RFI raised by the `lulu-fulfillment` tenant reaches `SENT_TO_PROVIDER`, a background task pulls each document out of S3, base64-encodes it, and posts the whole bundle to `lulu-fulfillment`, which forwards it to the partner.

This is the only place in the service that reads file *bytes*.

#### How it works in code

Triggered from two places, both async on `defaultExecutor`:

- `TransferRFIStrategy.rfiSentToProvider` (`:243-248`) — when ops clicks "Send to provider" and `sourceTenant == "lulu-fulfillment"`.
- `AbstractRFIStrategy.onRfiAutoSubmitted` (`:247-253`) — when a create or re-open from an auto-submit tenant auto-fills everything.

The auto-submit tenant list is config (`application.yaml:23-24`):
```yaml
rfi:
  auto-submit-tenants:
    - lulu-fulfillment
```

`LuluRfiSubmissionService.submitRfiDocs` (`:40-115`) then:

1. Reads four keys out of `rfi.extras`: `diginine_request_id`, `diginine_customer_number`, `transaction_ref_number`, `diginine_type_mapping` (a `Map<String,String>`).
2. For each requested item, builds a mapping key `requestedInfo + "_" + requestedFor` and looks up the DigiNine type name in `diginine_type_mapping`, **falling back to the raw mapping key** if absent (`:68`, `:81`).
3. `DOCUMENT` items: fetches front and back from S3 via `S3DocumentService.fetchDocument` → `{base64Data, contentType}`. A fetch failure logs and yields `null` rather than aborting (`:117-125`).
4. `TEXT` items: sends the raw value.
5. `BANK_ACCOUNT_DETAILS` items: `log.warn("Unhandled RFIInputType: ...")` — silently skipped.
6. Also forwards `extras.auto_resolve_text_fields` (a `List<String>`) and `extras.ops_populate` verbatim.
7. POSTs to `{lulu-fulfillment}/admin/rfi/submit-docs`.
8. Any exception → `log.error` + Slack alert with severity `INFO`.

```mermaid
sequenceDiagram
    autonumber
    participant STR as TransferRFIStrategy
    participant EX as defaultExecutor
    participant LSS as LuluRfiSubmissionService
    participant S3 as AWS S3
    participant LF as lulu-fulfillment
    participant SL as SlackClient → Kafka

    STR->>EX: runAsync(submitRfiDocs(rfi))
    STR-->>STR: HTTP response already returned
    EX->>LSS: submitRfiDocs
    LSS->>LSS: read extras: diginine_request_id, customer_number,<br/>transaction_ref_number, type_mapping
    loop each requested item
        alt DOCUMENT
            LSS->>S3: getObjectAsBytes(front key)
            LSS->>S3: getObjectAsBytes(back key)
            S3-->>LSS: bytes → base64 + contentType
        else TEXT
            LSS->>LSS: take value as-is
        else BANK_ACCOUNT_DETAILS
            LSS->>LSS: log.warn Unhandled RFIInputType, skip
        end
    end
    LSS->>LF: POST /admin/rfi/submit-docs
    alt any exception
        LSS->>SL: sendAlert("Failed to submit DigiNine RFI docs for order X")
    end
```

*Figure 10.7 — Lulu document delivery. Everything after step 2 is invisible to the HTTP caller.*

> ❓ **Unverified: this flow appears never to have run in production during the observed window.** Evidence: no `trace.aws.http` span for `s3.getobject` (only SSM and Secrets Manager, both startup-only); no `okhttp.request` span for `post_/admin/rfi/submit-docs` (the eight observed okhttp resources are all Goblin, workflow and NonDocInfo); `application-prod.yml:33` defaults `LULU_FULFILLMENT_SERVICE_URL` to `http://localhost:8084/lulu-fulfillment` if the Parameter Store value is absent. Either no Lulu-tenant RFI reached `SENT_TO_PROVIDER` in 30 days, or the flow is failing before the S3 call. **Verify before assuming this path works.**

> 🔥 **Incident risk: base64-encoded documents are held entirely in heap.** Two documents per item, each a full file, base64-inflated by ~33%, all assembled into one request body. The JVM has a 1.5 GiB heap and the executor allows 10 concurrent tasks. A handful of large multi-page PDFs submitted at once is a plausible OOM. There is no size check anywhere — not on read, not on encode, not on send. `container.memory.oom_events` is 0 over 30 days, but this path has not exercised.

> ⚠️ **Gotcha: `S3DocumentService.getBase64FromS3` (`:26-29`) is dead code** — nothing calls it. `fetchDocument` superseded it.

#### Why it's built this way

> 💡 **Why this partner gets file bytes when nobody else does:** every other consumer of RFI documents is inside Aspora's own AWS account and can be handed an S3 key or a presigned URL. DigiNine/Lulu is outside it, and their API takes inline base64 rather than fetching a URL. So this is the one place where the "backend never handles file bytes" rule is broken, and it is broken because of a partner API shape, not a design choice.

> 💡 **Why it is async and fire-and-forget:** the trigger is an ops click ("Send to provider") or an automatic RFI creation. Neither should block on downloading two files from S3, base64-encoding them and posting a multi-megabyte body to a partner-facing service with a 60-second call timeout. The trade-off is that failure is invisible to the caller and surfaces only as a Slack alert.

> 💡 **Why the DigiNine type mapping lives in `extras` rather than in code:** the mapping from `{requestedInfo}_{requestedFor}` to a DigiNine document type is partner-specific and changes without our release cycle. Putting it in the caller-supplied `extras` bag means lulu-fulfillment (which owns the partner relationship) controls it, and this service just forwards. The fallback to the raw mapping key when no mapping is supplied (`:68`) means a new combination degrades to sending an unrecognised type rather than dropping the document.

### 10.11 Health check

`GET /rfi-service/health` → `HealthController.java:12-15` → literal string `"Welcome to vance rfi-service"`, HTTP 200.

It has no authentication (skipped by both filters), no MDC, and — importantly — **it checks nothing**. It does not touch MongoDB, Kafka, or any dependency. A pod whose Mongo connection is dead still reports healthy.

Spring Boot Actuator's real health endpoint *is* enabled (`application.yaml:139-147` exposes `health,info,metrics,prometheus` with `show-details: always`) and would include a Mongo health indicator — but the ALB target group is configured against `/rfi-service/health` (`docs/deployment.md:3.4`), not `/rfi-service/actuator/health`.

| Metric | Value (30d prod) |
|---|---|
| Calls | 1,464,616 (34.4% of all requests) |
| Rate | ~34/minute across ~4 instances ⇒ one probe every ~7s per instance |
| p50 / p99 | 0.77 ms / 1.39 ms |
| Max | 592 ms |

> 🔥 **Incident risk: the load balancer's liveness signal is a hardcoded string.** If MongoDB becomes unreachable, every business endpoint starts returning 500 while `/health` keeps returning 200, so no target is ever taken out of rotation and no ALB health alarm fires. Switching the target group to `/rfi-service/actuator/health` would give a genuine dependency check for free — the endpoint is already exposed. This is the single cheapest reliability improvement available. See [§19.5](#195-the-health-check-checks-nothing).

### 10.12 Entry-point coverage check

Every entry point from the Phase-0 inventory, and where it is documented:

| Entry point | Type | Documented in | 30d prod calls |
|---|---|---|---|
| `POST /admin/rfi` | HTTP | [§10.1](#101-create-rfi) | 3,536 |
| `POST /admin/rfi/re-open` | HTTP | [§10.2](#102-re-open-rfi) | 9 |
| `PUT /admin/rfi/{orderId}/submit` | HTTP | [§10.3](#103-submit-rfi) | 6,382 |
| `PUT /admin/rfi/{orderId}/{rfiType}` | HTTP | [§10.4](#104-update-rfi-verify--reject--fail--send-to-provider) | 6,418 |
| `POST /admin/rfi/{orderId}/{rfiType}/close` | HTTP | [§10.5](#105-close-rfi) | 625,033 |
| `GET /admin/rfi/{orderId}/{rfiType}` | HTTP | [§10.6](#106-read-paths) | 39,733 |
| `GET /admin/rfi/{orderId}/active` | HTTP | [§10.6](#106-read-paths) | 1,842,522 |
| `GET /admin/rfi/order/{orderId}` | HTTP | [§10.6](#106-read-paths) | 86,556 |
| `GET /admin/rfi/order/{orderId}/presigned` | HTTP | [§10.7](#107-presigned-read-paths) | 34,681 |
| `GET /admin/rfi/user/{userId}/presigned` | HTTP | [§10.7](#107-presigned-read-paths) | 18,318 |
| `POST /admin/rfi/search` | HTTP | [§10.8](#108-search) | 329 |
| `POST /admin/rfi/sync/bulk` | HTTP | [§10.9](#109-bulk-expire) | **0** |
| `GET /health` | HTTP | [§10.11](#1011-health-check) | 1,464,616 |
| `GET /actuator/prometheus` | HTTP (Actuator) | [§13.8](#138-instrumentation-gaps) | 46,805 |
| Queue consumers | — | **none exist** ([§9](#9-async-surface-queues-events-schedulers)) | — |
| Schedulers / cron | — | **none exist** ([§9](#9-async-surface-queues-events-schedulers)) | — |
| Webhooks | — | **none** (`WebhookRes` is a response shape, not an inbound webhook) | — |

---

## 11. State machines and lifecycles

There is exactly one stateful entity: the RFI. Its state machine differs by type, so both are drawn.

### 11.1 TRANSFER RFI lifecycle

#### What's happening (plain English)

A transfer RFI is a conversation with three participants. It starts when someone raises it. It sits with the customer until they answer. Then it sits with ops until they decide. Ops has four verdicts: approve, reject (back to the customer), forward to the partner bank, or give up (which refunds the customer). It can be re-opened after being resolved if the partner asks for more. And it can be closed from the outside at any point, which counts as approval.

Two states are genuinely terminal: `FAILED` (nothing more can be done; money refunded) and `EXPIRED` (the deadline passed). `VERIFIED` looks terminal but is not — a re-open can pull it back.

#### How it works in code

```mermaid
stateDiagram-v2
    [*] --> REQUESTED: createRFI<br/>AbstractRFIStrategy:81
    [*] --> SUBMITTED: createRFI when<br/>allInputsSubmitted<br/>AbstractRFIStrategy:77

    REQUESTED --> SUBMITTED: submitRFI<br/>TransferRFIStrategy:97
    REJECTED --> SUBMITTED: submitRFI (resubmit)
    RE_OPEN --> SUBMITTED: submitRFI

    SUBMITTED --> VERIFIED: updateRFI status=VERIFIED
    SUBMITTED --> REJECTED: updateRFI status=REJECTED
    SUBMITTED --> SENT_TO_PROVIDER: updateRFI status=SENT_TO_PROVIDER
    SUBMITTED --> FAILED: updateRFI status=FAILED<br/>or Goblin says order FAILED

    SENT_TO_PROVIDER --> VERIFIED: updateRFI status=VERIFIED
    SENT_TO_PROVIDER --> REJECTED: updateRFI status=REJECTED
    SENT_TO_PROVIDER --> FAILED: updateRFI status=FAILED

    SUBMITTED --> SENT_TO_PROVIDER: onRfiAutoSubmitted<br/>(auto-submit tenant)<br/>AbstractRFIStrategy:249

    VERIFIED --> SUBMITTED: re-open, nothing new needed<br/>AbstractRFIStrategy:116
    SENT_TO_PROVIDER --> SUBMITTED: re-open, nothing new needed
    VERIFIED --> RE_OPEN: re-open with new items
    SENT_TO_PROVIDER --> RE_OPEN: re-open with new items
    REJECTED --> RE_OPEN: re-open with new items
    REQUESTED --> RE_OPEN: re-open with new items
    SUBMITTED --> RE_OPEN: re-open with new items

    REQUESTED --> VERIFIED: closeRFI (order terminal)
    REJECTED --> VERIFIED: closeRFI
    RE_OPEN --> VERIFIED: closeRFI
    SUBMITTED --> VERIFIED: closeRFI
    SENT_TO_PROVIDER --> VERIFIED: closeRFI

    REQUESTED --> EXPIRED: lazy expiry on read<br/>RFIServiceImpl:208
    REJECTED --> EXPIRED: lazy expiry on read

    FAILED --> [*]
    EXPIRED --> [*]

    note right of FAILED
        Terminal. Re-open is
        explicitly rejected
        (validator :47-49).
        Downstream: refund.
    end note
    note right of EXPIRED
        Terminal. Unreachable
        today: expiresAt is
        always null.
    end note
```

*Figure 11.1 — TRANSFER RFI state machine. Every transition above is enforced by `TransferRFIValidator`; there is no transition table anywhere in the code, so this diagram is reconstructed from the guards.*

**Transition rules, as actually enforced:**

| Guard | Rule | Where |
|---|---|---|
| Submit | current status ∈ `{REQUESTED, REJECTED, RE_OPEN}` | `TransferRFIValidator.java:92-98` via `RFIUtils.isRequestedFromUser` |
| Update | current status ∈ `{SUBMITTED, SENT_TO_PROVIDER}` **and** target ∈ `{VERIFIED, REJECTED, FAILED, SENT_TO_PROVIDER}` | `TransferRFIValidator.java:108-119` |
| Re-open | type = `TRANSFER`; current status ∉ `{FAILED, EXPIRED}`; order ∈ `{PROCESSING_DEAL_IN, ON_HOLD}` | `TransferRFIValidator.java:41-54` |
| Close | current status ∈ `{SUBMITTED, SENT_TO_PROVIDER, REQUESTED, REJECTED, RE_OPEN}` | `TransferRFIStrategy.java:259-261` |
| Expire | current status ∈ `{REQUESTED, REJECTED}` **and** `expiresAt` in the past | `RFIStatus.isInputRequired` + `RFIUtils.isExpired` |
| Auto-submit | `allInputsSubmitted` **and** `sourceTenant ∈ rfi.auto-submit-tenants` | `AbstractRFIStrategy.java:85, 255-257` |

`previousStatus` is maintained automatically and only changes when the status actually changes:

```java
// entity/TransferRFIEntity.java:66-72
public void setStatus(RFIStatus status) {
  if (status == this.status) return;         // no-op, previousStatus preserved
  this.previousStatus = this.status;
  this.status = status;
}
```

> ⚠️ **Gotcha: a same-status update publishes an event with an unchanged `previous_status`.** Ops verifying an already-`SUBMITTED`… no — verifying always changes it. But ops clicking "Send to provider" on an RFI already in `SENT_TO_PROVIDER` passes the validator (current status is in the allowed set, target is in the allowed set), `setStatus` no-ops, and the code still saves and publishes. Downstream `RfiSentToProviderEventHandler` will re-submit the documents to Falcon a second time. Idempotency there is app-server's problem, but this service happily generates the duplicate.

> ⚠️ **Notable legal transition that surprises people: `REJECTED → SUBMITTED`.** This is by design — a rejected RFI is awaiting the customer, and their resubmission is a normal submit. `docs/eventbus-batch-drop-incident.md:291-296` records an investigation that started from exactly this confusion. Order `UK1CKJYLSM00` went round the reject/resubmit loop **four times** before being verified.

#### Why it's built this way

> 💡 **Why there is no explicit transition table:** the legal transitions are expressed as guards in `TransferRFIValidator` rather than as a declared state machine. That keeps each rule next to the operation it governs and avoids a table that drifts out of sync with the code — but it also means the diagram above had to be reconstructed by reading the guards, and nothing enforces that a new operation respects the existing model. If a third RFI type or the planned `LLM_APPROVED` status arrives, an explicit transition table becomes worth the cost.

> 💡 **Why `VERIFIED` is not terminal:** a partner bank can come back after we have already cleared a transfer. Making `VERIFIED` terminal would force a second RFI per order, which the unique index forbids and which would fragment the answer to "what does this transfer still need?". So `VERIFIED → RE_OPEN` is legal and deliberate.

> 💡 **Why closure sets `VERIFIED` rather than a distinct `CLOSED`:** adding a status is not free — app-server deserialises this collection into its own copy of `RFIStatus`, so a value it does not know breaks it ([§7.10](#710-making-a-safe-schema-change)). Reusing `VERIFIED` avoided a coordinated two-service change. The cost is that "approved by ops" and "the order finished so we stopped caring" are indistinguishable in the data.

> ⚠️ **Gotcha: `rejectionMessage` and per-item rejection reasons are not cleared on resubmit.** `submitRequestedItems` sets values and statuses but never touches `rejectionReason` / `frontRejectionReason` / `backRejectionReason`, and the RFI-level `rejectionMessage` is only nulled on the *next update* (`TransferRFIStrategy.java:204-208`). So an RFI in `SUBMITTED` still carries the previous round's rejection text. Any UI that renders `rejection_message` whenever it is non-null will show a stale rejection on a freshly submitted RFI. Independently noted in `docs/eventbus-batch-drop-incident.md:315-316`.

### 11.2 LULU_REFUND RFI lifecycle

#### What's happening (plain English)

Much simpler. A Lulu transfer failed and the money needs to come back to the customer, but we do not have refund bank details on file. We raise an RFI asking for them. The customer types in their account holder name, bank and IBAN. The moment they submit, we treat it as verified — there is no ops review, because there is nothing to review. app-server's handler then reads the bank details straight out of the event payload and processes the refund.

#### How it works in code

```mermaid
stateDiagram-v2
    [*] --> REQUESTED: createRFI type=LULU_REFUND<br/>validated: provider LULU +<br/>acquirer in {LEANTECH, LEANTECH_ON_RAMP,<br/>UAE_MANUAL, CHECKOUT}
    REQUESTED --> VERIFIED: submitRFI<br/>LuluRefundRFIStrategy:55
    VERIFIED --> [*]

    note right of REQUESTED
        Only REQUESTED is a legal
        submit source (validator :100-106),
        unlike TRANSFER which also
        allows REJECTED and RE_OPEN.
    end note
    note right of VERIFIED
        No ops review. No reject.
        No re-open (validator :43-45).
        No close (base no-op).
        updateRFI logs a warning
        and does nothing.
    end note
```

*Figure 11.2 — LULU_REFUND lifecycle. Two states, one transition.*

Everything else is a no-op: `rfiVerified`, `rfiFailed`, `rfiRejected`, `resetWorkflow`, `rfiSentToProvider`, `rfiRequested` are all empty (`LuluRefundRFIStrategy.java:78-105`), `updateTransferRFI` logs and returns unchanged (`:67-75`), and `closeRFI` inherits the base no-op.

`allInputsSubmitted` is forced to `false` for `BANK_ACCOUNT_DETAILS` items (`TransferRFIMapper.java:140-143`), so a Lulu RFI can never be auto-submitted at creation — bank details always come from the customer.

> ⚠️ **Gotcha: the item's own status stays `SUBMITTED` while the RFI becomes `VERIFIED`.** `LuluRefundRFIStrategy.java:52-56` merges the items (which sets each item value's status to `SUBMITTED`) and then sets the RFI status to `VERIFIED` without touching them. A consumer reading item-level status will disagree with the RFI-level status.

#### Why it's built this way

> 💡 **Why there is no ops review:** there is nothing to review. The customer is supplying their own bank details so we can return their own money. A reviewer cannot verify an IBAN by looking at it, and every hour of review delay is an hour a customer waits for a refund they are already owed. Auto-verifying on submit is the correct trade.

> 💡 **Why it reuses the same entity, collection and strategy interface as TRANSFER:** the two flows share the "ask the customer for structured things and track their answers" shape, and reusing the machinery meant no second collection, no second set of endpoints and no second event contract. The cost is visible in `LuluRefundRFIStrategy` — seven methods, five of them empty — and in the `updateTransferRFI` override that returns 200 while doing nothing. That is the price of a strategy interface shaped around the richer of the two types.

### 11.3 Stuck states and how to unstick them

| Stuck in | How it happens | Symptom | How to unstick |
|---|---|---|---|
| `SUBMITTED` forever | Nobody in ops reviews it | Customer's money sits in `PROCESSING_DEAL_IN`; support ticket | Ops action in AlphaDesk. Find them with `POST /admin/rfi/search {"status":"SUBMITTED"}`. |
| `REQUESTED` forever | Customer never uploads. **`expiresAt` is null so it never expires.** | Order held indefinitely | No automated path. Ops must `FAILED` it (which refunds) or the order must be terminated another way, which triggers `closeRFI`. |
| `SENT_TO_PROVIDER` forever | Partner never responds; or the Lulu submission silently failed | Order held | Ops can move it to `VERIFIED` or `FAILED` — both are legal from `SENT_TO_PROVIDER`. |
| `SUBMITTED` with no event delivered | Kafka down, or the eventbus batch-drop defect ([§14.3](#143-the-event-bus-batch-drop-defect)) | RFI looks correct; settlement not recalculated, no Intercom ticket, caches stale | Make any state change to re-publish, e.g. a no-op `SENT_TO_PROVIDER → SENT_TO_PROVIDER` update, or reject-then-resubmit. There is no replay tool. |
| RFI exists, order does not | Order deleted or never created; no referential integrity | `GET .../presigned` returns data for a phantom order | Nothing cleans this up. RFI documents are never deleted. |
| `VERIFIED` by close, indistinguishable from approved | Order completed while the RFI was open | Reporting over-counts genuine approvals | Cross-reference `opsManagerUserId` — a close leaves it unchanged from whatever it was. Imperfect. |

### 11.4 Real distribution across states

⚠️ **Not instrumented — no metric exists for the distribution of RFIs across statuses.** The service emits no custom metric, its Prometheus endpoint is not ingested into Datadog ([§13.8](#138-instrumentation-gaps)), and prod application logs are not in Datadog either.

What *can* be established from Datadog, as a proxy for transition volume (30 days, `env:prod`):

| Transition | Proxy metric | Count | Per day |
|---|---|---|---|
| `→ REQUESTED` (or `SUBMITTED`) — creation | Mongo `insert` on `transfer_rfi` | 3,491 | 116 |
| `→ SUBMITTED` — customer submits | successful `submitRFI` (6,382 − 10 errors) | 6,372 | 212 |
| `→ VERIFIED / REJECTED / FAILED / SENT_TO_PROVIDER` — ops decision | successful `updateRFI` (6,418 − 22 errors) | 6,396 | 213 |
| of which **rejections** | `okhttp` calls to `/rfi/{orderId}/reject` | 4,202 | 140 |
| of which **failures** | `okhttp` calls to Goblin `/rfi/update` | 106 | 3.5 |
| of which verified / sent-to-provider | 6,396 − 4,202 − 106 (inferred) | ~2,088 | ~70 |
| `→ VERIFIED` by close | inferred: total updates − known writes | ~1,350 | ~45 |
| `→ EXPIRED` | none possible (`expiresAt` always null) | 0 | 0 |
| `→ RE_OPEN` or re-open to `SUBMITTED` | `reOpenRFI` calls | 9 | 0.3 |

> 💡 **How to read this: the funnel is roughly 116 RFIs raised → 212 submissions → 213 decisions → 140 rejections.** Read as a per-RFI rate that is about **1.8 submissions and 1.2 rejections per RFI raised**. The dominant loss point is the reject/resubmit loop: for every RFI created, more than one rejection is issued. Either the documents customers upload are frequently unacceptable, or the ask is unclear, or the acceptance criteria are strict. This is the single highest-leverage business metric in the service and **nothing measures it directly** — the numbers above are all derived from HTTP call counts. See the suggested instrumentation in [§13.8](#138-instrumentation-gaps).

> ⚠️ The "inferred" rows are arithmetic on other metrics, not measurements. Treat them as ❓ Unverified.

---

## 12. Cross-cutting concerns

### 12.1 Authentication and authorisation

#### What's happening (plain English)

There is one password. Every caller sends it in a header. If it matches, you can do anything; if it does not, you can do nothing. There are no roles, no per-caller identity, and no per-endpoint permissions. The service cannot tell app-server from AlphaDesk.

#### How it works in code

`config/ApiTokenAuthFilter.java:26-60`. A plain `equals` against `rfi.security.service-token`, which resolves from AWS Secrets Manager (`rfi.service-token`) in dev/stg/prod and defaults to `local-dev-token` locally. Skipped for `/health` and `/actuator`.

Spring Security is on the classpath but does essentially nothing: `SecurityConfig.java:28-31` is `anyRequest().permitAll()`. The security filter chain exists only to register the two custom filters in the right order and to turn off CSRF and sessions.

A second header, `alphadesk-user-id`, is read into the MDC and attached to RFIs as `opsManagerUserId` — but it is **not authenticated**. Any caller holding the shared token can assert any ops user's identity.

#### Why it's built this way

> 💡 **Why:** it matches the `ocr-service` pattern used across this estate (`docs/files.md` says so explicitly) and the service is not internet-reachable — the ALB only routes `/rfi-service/*` from inside the VPC. The threat model is "another service in our VPC", not "the internet".

> 🔥 **Incident risk (documented, not hypothetical): the shared token is logged in plaintext.** `LoggingOkHttpInterceptor` from java-commons logs full outbound request headers at INFO. A real stage log line:
> ```
> ===== HTTP Request: URI=https://.../goblin-service/admin/order/unified/query/single Method=POST
> Headers=Accept: application/json
> x-req-id: ec86fef0f34f4680b759777fb2ef29e4
> Content-Type: application/json
> x-admin-token: <REDACTED-36-CHAR-TOKEN>
> ```
> That is Goblin's admin token, in a log index, in cleartext. The same interceptor is active in prod. Anyone with log read access has service credentials. See [§16](#16-security-privacy-and-compliance).

### 12.2 Validation

Two layers, in this order:

1. **Bean validation** on request bodies via `@Valid` on the controller parameter. `CreateRFIRequest` requires `order_id`, `type`, and a non-empty `requested_items`; `SubmitRFIRequest` requires non-empty `submitted_items` and `type`; `UpdateRFIRequest` requires non-empty `updated_items` and `status`. Failures produce `400 VALIDATION_ERROR` with a concatenated `field: message` string (`GlobalExceptionHandler.java:32-46`).
2. **Business validation** in `TransferRFIValidator`, entirely status- and order-state-based. Every rule is in that one 121-line file.

> ⚠️ **Gotcha: `POST /admin/rfi/search` and `POST /admin/rfi/sync/bulk` have no `@Valid`.** `SearchRFIRequest` and `BulkSyncExpiredRFIsReq` carry no constraints at all. `sync/bulk` with a null `rfi_ids` is an NPE → 500.

> ⚠️ **Gotcha: enum path variables are strict, enum body fields are lenient.** `spring.jackson.mapper.accept-case-insensitive-enums: true` (`application.yaml:12-13`) means `"transfer"` in a JSON body parses fine. But `@PathVariable RFIType rfiType` is converted by Spring's default converter, which **is** case-sensitive — `/admin/rfi/ORDER_1/transfer` gives a 400 while `/TRANSFER` works. Two different behaviours for the same enum.

### 12.3 Error handling and taxonomy

Single `@ControllerAdvice` at `@Order(1)` with three handlers (`controller/GlobalExceptionHandler.java`):

| Exception | HTTP | Body `error` | Logged as |
|---|---|---|---|
| `AppException` (core-commons) | its `httpStatusCode` | its `errorCode` | `log.error("AppException: {} - {}", code, message)` — **no stack trace** |
| `MethodArgumentNotValidException` | 400 | `VALIDATION_ERROR` | not logged |
| `Exception` (catch-all) | 500 | `INTERNAL_SERVER_ERROR`, message replaced with `"An unexpected error occurred"` | `log.error("Unhandled exception", ex)` — with stack trace |

The error taxonomy is the six factories in `RfiException` ([§8](#8-api-surface)).

> ⚠️ **Gotcha: `AppException`s are logged without a stack trace.** For a 404 that is fine. But `RfiException.serverError(...)` is also an `AppException` with a 500 status, so a genuine server error raised through that path is logged as a one-line message with no trace. Only truly unhandled exceptions get a trace.

> ⚠️ **Gotcha: the catch-all hides the cause from the caller but the HTTP status is still 500** — which is correct, but it means a Goblin timeout (thrown as `RuntimeException` by `GoblinServiceClient.java:51`) is indistinguishable in the response from a NullPointerException. Only the log tells you.

### 12.4 Logging conventions and correlation

**Pattern** (`resources/logback.xml:5`):
```
%d{yyyy-MM-dd HH:mm:ss.SSS} [corrId:%X{correlationId}] [user:%X{alphadesk-user-id}] %-5p [%t] %c{1}:%L - %m%n
```

Root level `info`. Console appender only — container stdout, collected by CloudWatch on ECS and by Odigos/OTel on EKS.

**MDC keys** set by `RequestTrackingFilter.java:26-38`:

| Key | Source | Used for |
|---|---|---|
| `correlationId` | `x-request-id` header, else a UUID with dashes stripped | Log prefix; becomes the `rfi.updates` event id |
| `x-req-id` | same value | Forwarded as an outbound header by `GoblinServiceClient` and `LuluFulfillmentClient` |
| `alphadesk-user-id` | header, if present | Log prefix; copied to `opsManagerUserId` |

The response always carries `x-request-id` back (`:37`). MDC is cleared in a `finally` (`:39-41`) and propagated into async tasks by the `TaskDecorator` in `AsyncConfig.java:43-56`.

**Key log lines to know:**

| Line | Where | Means |
|---|---|---|
| `RFI status updated for order {} to {}, notifying observers` | `AbstractRFIStrategy.java:197` | A state change committed. The canonical "something happened" line. |
| `rfi.updates event produced with id {}, entity id: {}` | `RFIEventBusProducerObserver.java:42` | Event published successfully |
| `Error in observer {}. e: {}` | `AbstractRFIStrategy.java:204` | 🔥 **An event was NOT published.** Highest-value error line in the service. |
| `RFI request already exists for order {}` | `TransferRFIValidator.java:69` | 409 |
| `Invalid order state for RFI update request` | `TransferRFIValidator.java:64` | 400 on create |
| `RFI status update not allowed for order {} to {}` | `TransferRFIValidator.java:116` | 400 on update |
| `order already in terminal state. closing RFI` | `TransferRFIStrategy.java:88, 170` | Submit or update was overridden by order state |
| `CLOSE rfi not supported for type {}` | `AbstractRFIStrategy.java:191` | Expected for `LULU_REFUND`, not an error |
| `Update RFI not supported for LULU` | `LuluRefundRFIStrategy.java:72` | A caller tried something inert |
| `Auto-advancing RFI to SENT_TO_PROVIDER for order {}` | `AbstractRFIStrategy.java:248` | Auto-submit tenant path |
| `Failed to generate presigned URL for key: {}` | `RfiPresignService.java:102` | Ops will see a broken image |
| `Failed to submit DigiNine RFI docs for order {}` | `LuluRfiSubmissionService.java:111` | Partner did not get the documents |
| `Unauthorized request: {} {}` | `ApiTokenAuthFilter.java:38` | Token mismatch. **Zero in 30 days.** |

> 🔥 **Gotcha: `LoggingOkHttpInterceptor` logs full request and response bodies at INFO.** The stage logs contain complete Goblin order payloads — `user_id`, `beneficiary_id`, amounts, rates, `payment_purpose`, `country_code` — on every RFI operation, plus the `x-admin-token` header. This is a large volume of PII in logs and it is on by default in prod. See [§16](#16-security-privacy-and-compliance).

### 12.5 Tracing

Two different mechanisms depending on platform:

| Platform | Instrumentation | Evidence |
|---|---|---|
| ECS Fargate (prod) | Datadog Java agent 1.56.1, `-javaagent` in `JAVA_TOOL_OPTIONS` | `Dockerfile:15,40` on `main`; `DD_LOGS_INJECTION=true`, `DD_PROFILING_ENABLED=true` |
| EKS (prod + stage) | OpenTelemetry Java auto-instrumentation 2.10.0 via Odigos | Stage log `resources` block: `telemetry.distro.name: opentelemetry-java-instrumentation`, `odigos.workload.kind: Deployment` |

Both feed Datadog APM under `service:rfi-service`. Span types observed: `servlet.request`, `spring.handler`, `mongo.query`, `okhttp.request`, `kafka.produce`, `aws.http`, `repository.operation`, `http.request`.

`CommonOkHttpTracingInterceptor` from java-commons is registered on every OkHttp client (`config/OkHttpDi.java:26`) and propagates trace context outbound.

> ⚠️ **Gotcha: `DD_VERSION="latest"` is hardcoded in the Dockerfile** (`:20`). Every deploy reports the same version, so Datadog cannot distinguish releases, deploy-tracking is useless, and `sum:trace.servlet.request.hits by {version}` returns one bucket. Setting it to the git SHA (which the workflow already has as `${{ github.sha }}`) would make "did the deploy cause this?" answerable.

> ⚠️ **Gotcha: span search returns nothing for this service.** `search_datadog_spans(query="service:rfi-service …")` returned 0 results over both 2h and 7d windows, while the aggregated `trace.*` metrics are fully populated. Individual spans are not being retained/indexed. You can get rates and percentiles, but you cannot pull up a single slow trace. Worth raising with whoever owns the Datadog retention filters.

### 12.6 Metrics emission

The service emits **no custom application metrics**. Everything in [§13](#13-production-behaviour-and-metrics-datadog) is derived from APM trace metrics generated by the agent, plus JVM and container metrics.

`micrometer-registry-prometheus` was added in `85237fd` (authored 2026-08-17; on `pre-prod` and `main` from 2026-08-18) and `/actuator/prometheus` is exposed and being scraped ~1.1×/minute (46,805 hits in 30 days). But **none of those metrics reach Datadog** — `search_datadog_metrics(name_filter="rfi_service")` and `(name_filter="http_server_requests", tag_filter="service:rfi-service")` both return nothing service-specific, while peer services (e.g. `fx_market_rate_service.*`) have their full micrometer set ingested. Either the scrape target is a different sink or the Datadog Prometheus check does not include this service.

> ❓ **Unverified:** what scrapes `/actuator/prometheus` and where those metrics land. `vm_promscrape_*` metrics exist in the org's Datadog, suggesting VictoriaMetrics. See [§21](#21-open-questions--needs-verification).

### 12.7 Feature flags

There is exactly one flag-shaped piece of configuration:

```yaml
# application.yaml:22-24
rfi:
  auto-submit-tenants:
    - lulu-fulfillment
```

Bound to `RfiProperties.autoSubmitTenants` (a `Set<String>`, default empty). It is read in one place, `AbstractRFIStrategy.isAutoSubmitTenant` (`:255-257`), and it gates whether a fully-auto-populated RFI jumps straight to `SENT_TO_PROVIDER` with document delivery.

It is **not** overridden in any environment profile, so all environments use the base value. It is a static property — changing it requires a redeploy, not a config push.

There is no MySQL-backed feature manager here (unlike app-server), no LaunchDarkly, no runtime toggle. `README.md:558-566` describes an `rfi.ocr-verification.enabled` flag; it does not exist.

### 12.8 Rate limiting, circuit breakers, bulkheads

**None of the three exist.**

- No rate limiting of any kind, inbound or outbound.
- No circuit breaker. `retry-attempts: 0` on every client means no retry storm, which is the main thing a breaker protects against — but a permanently-down dependency is hammered at full request rate.
- The only bulkhead-ish thing is the async executor's bounded queue (50) with `CallerRunsPolicy`, which is a backpressure mechanism rather than isolation — and its failure mode is to push work back onto the request thread.

### 12.9 Concurrency and locking

**There is no locking, optimistic or pessimistic.** `TransferRFIEntity` has no `@Version` field. Every write is a full-document `repo.save()`.

The concurrency model is therefore last-write-wins on the whole document. Concrete races:

| Race | Result |
|---|---|
| Two ops reviewers act on the same RFI simultaneously | Both pass validation (both see `SUBMITTED`), both save. The later write wins entirely — the earlier reviewer's item statuses and rejection reasons are lost. Both publish an event, so downstream sees two transitions. |
| Customer submits while ops rejects | Same shape. One of the two mutations vanishes. |
| Two concurrent creates for one order | Both pass `existsBy`, both insert; the unique index on `referenceId` rejects the second with a `DuplicateKeyException` → 500. This is the only place the database saves us. |
| `closeRFI` racing an ops decision | Both may write `VERIFIED`; harmless. |

> 💡 **Why no locking:** the write rate is about 471 document updates per day across the whole service — roughly one every three minutes. Genuine concurrent writes to the *same* RFI are vanishingly unlikely, and the operational cost of optimistic-locking conflicts (which would surface to ops as "please retry") was judged worse than the theoretical loss. If ops volume grows or an automated verifier is added (Milestone 3), add `@Version`.

### 12.10 Clock and timezone handling

Everything is `java.util.Date`, stored as MongoDB BSON dates, which are always UTC. `DateUtils.getDatesXMinutesFromNow` (`:11-15`) uses `Calendar.getInstance()` — the **JVM default timezone** — to add minutes, then returns a `Date`. Adding minutes is timezone-invariant, so this is correct despite looking suspect. Logback timestamps use the JVM default zone with no zone marker, so log timestamps are ambiguous unless you know the container's TZ.

`RFIUtils.isExpired` compares `expiresAt.before(new Date())` — a plain UTC instant comparison. Correct.

No business logic depends on wall-clock time of day, day of week, or business hours.

### 12.11 Money handling

**This service handles no money and no amounts.** It stores no currency, no amount, no rate. Order amounts appear only transiently inside the `OrderInfo` deserialisation — and `OrderInfo` (`dto/client/OrderInfo.java`) deliberately maps only seven fields (`order_id`, `user_id`, `beneficiary_id`, `order_status`, `account_id`, `fulfillment_provider`, `payment_acquirer`) with `@JsonIgnoreProperties(ignoreUnknown = true)`, so amounts are dropped on parse.

The one financially-adjacent field is the `iban` on `BANK_ACCOUNT_DETAILS` items, stored as an opaque string with no validation, no checksum verification, and no formatting rules.

### 12.12 Internationalisation

There is none, and there is a small amount of English UI text embedded in enums that arguably should not be:

- `RFIRequestedFor.uiText` — `"Your"`, `"Source account"`, `"Recipient"`, `"Source of funds"`
- `RFIRequestedInfoType.uiText` — `"Relationship"`, `"Proof"`, `"ID proof"`, …
- `SubDocumentsEnum.getUiText()` — a 28-branch switch returning `"Passport (Front Page)"`, `"Take a selfie"`, etc.

None of these are serialised in any API response (they have no `@JsonProperty` and are not referenced by any DTO), so they are effectively dead. But they are a trap: if someone wires them into a response, the mobile app gets hardcoded English.

---

## 13. Production behaviour and metrics (Datadog)

**All figures below come from live Datadog queries against the EU site (`app.datadoghq.eu`), scoped `service:rfi-service, env:prod`.** The exact query string is printed beside every table. Window is **2026-08-02 20:00 UTC → 2026-09-01 16:00 UTC** (30 days) unless a row says otherwise; high-cardinality breakdowns use 7 or 14 days as noted.

Where a metric does not exist, the section says so explicitly and proposes what to add. No number in this section is estimated, and derived numbers are labelled as such.

> 🔄 **2026-12-21:** these figures were not re-queried. `src/` did not change since `c12b34d`, so no code change explains a shift in them. See [§13.12](#1312-performance--metrics--changes-since-2026-09-01) for what did change.

### 13.1 Traffic profile

**Total volume**

| Metric | Value | Query |
|---|---|---|
| Total requests, 30 days | **4,260,846** | `sum:trace.servlet.request.hits{service:rfi-service,env:prod} by {resource_name}.as_count()`, aggregator `sum` |
| Mean requests/day | 141,670 | same, `.rollup(sum, 86400)`, mean of 30 daily buckets |
| Min day / Max day | 94,842 (2026-08-08) / 188,954 (2026-08-31) | same |
| Mean rate, all requests | **1.64 req/s** | 4,260,846 ÷ 30 days |
| Mean requests/minute (24h) | **141.6** | `sum:trace.servlet.request.hits{...}.as_count().rollup(sum, 60)`, `from: now-24h` |
| Min / Max minute (24h) | 59 / **274** | same |
| Peak rate observed | **4.57 req/s** | 274 ÷ 60 |
| Business requests only (excl. `/health`, `/actuator/prometheus`, unmatched 404s) | 2,663,517 over 30 d ⇒ **88,784/day**, mean **1.03 req/s**, peak hour **2.67 req/s** | `sum:trace.servlet.request.hits{service:rfi-service,env:prod,!resource_name:get_/health,!resource_name:get_/actuator/prometheus,!resource_name:404}.as_count().rollup(sum, 3600)`, 14 d raw |

**Per endpoint, 30 days**

Query: `sum:trace.servlet.request.hits{service:rfi-service,env:prod} by {resource_name}.as_count()` with `aggregator: sum`, `response_format: scalar`.

| Endpoint (Datadog resource name) | Hits | Share | Mean/day |
|---|---:|---:|---:|
| `get_/admin/rfi/_orderid_/active` | 1,842,522 | 43.24% | 61,417 |
| `get_/health` | 1,464,616 | 34.37% | 48,821 |
| `post_/admin/rfi/_orderid_/_rfitype_/close` | 625,033 | 14.67% | 20,834 |
| `404` (no matching route) | 85,908 | 2.02% | 2,864 |
| `get_/admin/rfi/order/_orderid` | 86,556 | 2.03% | 2,885 |
| `get_/actuator/prometheus` | 46,805 | 1.10% | 1,560 |
| `get_/admin/rfi/_orderid_/_rfitype` | 39,733 | 0.93% | 1,324 |
| `get_/admin/rfi/order/_orderid_/presigned` | 34,681 | 0.81% | 1,156 |
| `get_/admin/rfi/user/_userid_/presigned` | 18,318 | 0.43% | 611 |
| `put_/admin/rfi/_orderid_/_rfitype` | 6,418 | 0.15% | 214 |
| `put_/admin/rfi/_orderid_/submit` | 6,382 | 0.15% | 213 |
| `post_/admin/rfi` | 3,536 | 0.08% | 118 |
| `post_/admin/rfi/search` | 329 | 0.01% | 11 |
| `post_/admin/rfi/re-open` | 9 | 0.0002% | 0.3 |
| `post_/admin/rfi/sync/bulk` | **0** | — | 0 |

**How to read this.** Three endpoints are 92% of all traffic and none of them changes anything most of the time: `/active` (43%) is a read that usually returns an empty map, `/health` (34%) is a probe, and `/close` (15%) is a no-op 99.8% of the time. The genuinely mutating endpoints — create, submit, update, re-open — together are **0.38% of traffic**. A healthy day looks like ~118 creates, ~213 submits, ~214 updates. If create drops to zero while `/active` and `/close` keep flowing, that is not a rfi-service problem — it means nothing upstream is raising RFIs. If `/active` and `/close` both drop, app-server is in trouble.

**Traffic shape**

Query: `sum:trace.servlet.request.hits{service:rfi-service,env:prod,!resource_name:get_/health,!resource_name:get_/actuator/prometheus,!resource_name:404}.as_count().rollup(sum, 3600)`, `from: now-14d`, `raw_data: true` — 335 complete hourly buckets, business traffic only.

| Hour (UTC) | Mean req/hour | Min | Max |
|---:|---:|---:|---:|
| 00 | 996 | 693 | 1,652 |
| 01 | 1,251 | 880 | 2,105 |
| 02 | 1,781 | 1,156 | 3,186 |
| 03 | 2,368 | 1,637 | 3,974 |
| 04 | 3,236 | 2,274 | 5,793 |
| 05 | 4,144 | 2,710 | 7,721 |
| 06 | 4,981 | 3,353 | 8,238 |
| 07 | 5,284 | 3,610 | 8,148 |
| 08 | 5,266 | 3,351 | 7,216 |
| 09 | **5,377** | 3,596 | 7,728 |
| 10 | 5,332 | 3,646 | 7,353 |
| 11 | 4,744 | 3,745 | 6,690 |
| 12 | 4,945 | 3,768 | 7,189 |
| 13 | 5,202 | 3,772 | 7,932 |
| 14 | 5,214 | 3,619 | 7,720 |
| 15 | 5,344 | 3,524 | 8,966 |
| 16 | **5,350** | 3,628 | **9,616** |
| 17 | 4,887 | 3,165 | 9,155 |
| 18 | 3,523 | 2,659 | 5,619 |
| 19 | 2,666 | 1,892 | 3,766 |
| 20 | 2,109 | 1,705 | 2,838 |
| 21 | 1,562 | 1,102 | 2,054 |
| 22 | 1,242 | 856 | 1,739 |
| 23 | 1,113 | 760 | 1,884 |

| Shape metric | Value |
|---|---|
| Peak plateau | **06:00–17:00 UTC** — a broad 11-hour plateau, not a single spike |
| Trough | **23:00–01:00 UTC** (~1,000–1,250/hour) |
| Peak : trough ratio | **5.4×** |
| Weekday mean | **89,209 business req/day** (n = 9) |
| Weekend mean | **75,809 business req/day** (n = 4) |
| Weekend dip | **−15%** |
| Trend over 14 days | Rising — 65k–87k/day in the first week, 112k–114k/day in the last three days |

**How to read this.** The plateau starting at 06:00 UTC and running to 17:00 UTC covers the UK working day (07:00–18:00 BST) and the Indian evening (11:30–22:30 IST). The corridor is UK → India, so the sending side sets the rhythm. There is no sharp payday or month-end spike visible in this window. The 15% weekend dip is mild — remittance is not an office-hours activity. **The rising trend is the thing to watch:** business traffic roughly doubled across the fortnight. That is consistent with the EKS rollout adding a second serving path and/or more callers migrating onto `/active`, not with a doubling of RFI volume — creates stayed flat at 82–198/day. Confirm before capacity-planning off it.

### 13.2 Latency profile

**Overall.** Query: `p50|p75|p90|p95|p99:trace.servlet.request{service:rfi-service,env:prod}` (aggregator `avg` over the window) and `max:...` (aggregator `max`). Values are seconds; converted below.

| Percentile | Value |
|---|---|
| p50 | **2.19 ms** |
| p75 | 2.92 ms |
| p90 | 3.26 ms |
| p95 | 3.46 ms |
| p99 | **4.51 ms** |
| max | **35.17 s** |

These are dominated by `/health` (34% of requests at 0.77ms) and the 404s (2% at 0.11ms), so treat them as a floor rather than a user-facing number.

**Per endpoint.** Query: `p50|p95|p99:trace.servlet.request{service:rfi-service,env:prod} by {resource_name}` (aggregator `avg`), `max:...` (aggregator `max`). Sorted by p99.

| Endpoint | p50 | p95 | p99 | max |
|---|---:|---:|---:|---:|
| `put_/admin/rfi/_orderid_/submit` | 40.0 ms | 60.7 ms | **303 ms** | **35.17 s** |
| `put_/admin/rfi/_orderid_/_rfitype` | 50.2 ms | 76.0 ms | 116 ms | 27.32 s |
| `post_/admin/rfi` | 49.5 ms | 69.8 ms | 76.3 ms | 34.63 s |
| `post_/admin/rfi/re-open` | 51.0 ms | 51.0 ms | 51.0 ms | 68.7 ms |
| `post_/admin/rfi/search` | 10.7 ms | 11.3 ms | 11.3 ms | 97.2 ms |
| `get_/admin/rfi/user/_userid_/presigned` | 3.82 ms | 5.85 ms | 7.77 ms | 256 ms |
| `get_/admin/rfi/order/_orderid_/presigned` | 3.82 ms | 5.22 ms | 6.03 ms | 304 ms |
| `get_/actuator/prometheus` | 3.28 ms | 4.23 ms | 5.53 ms | 216 ms |
| `post_/admin/rfi/_orderid_/_rfitype_/close` | 2.84 ms | 3.49 ms | 4.57 ms | 516 ms |
| `get_/admin/rfi/_orderid_/_rfitype` | 3.08 ms | 3.79 ms | 4.18 ms | 82.4 ms |
| `get_/admin/rfi/_orderid_/active` | 2.84 ms | 3.51 ms | 3.93 ms | 964 ms |
| `get_/admin/rfi/order/_orderid` | 2.92 ms | 3.57 ms | 3.99 ms | 220 ms |
| `get_/health` | 0.77 ms | 1.11 ms | 1.39 ms | 592 ms |
| `404` | 0.11 ms | 0.18 ms | 0.21 ms | 201 ms |

**Slowest by total time consumed** (hits × p50, derived):

| Endpoint | Hits × p50 | Share of total service time |
|---|---:|---:|
| `get_/admin/rfi/_orderid_/active` | ~5,233 s | 43% |
| `post_/admin/rfi/_orderid_/_rfitype_/close` | ~1,775 s | 15% |
| `get_/health` | ~1,128 s | 9% |
| `put_/admin/rfi/_orderid_/_rfitype` | ~322 s | 3% |
| `put_/admin/rfi/_orderid_/submit` | ~255 s | 2% |

**Downstream dependency latency.** Query: `p50|p99:trace.okhttp.request{service:rfi-service,env:prod} by {resource_name}`, `max:...`, and `sum:trace.okhttp.request.hits{...}.as_count()`.

| Downstream call | Calls (30d) | p50 | p99 | max | Errors |
|---|---:|---:|---:|---:|---:|
| Goblin `POST /goblin-service/admin/order/unified/query/single` | 16,362 | 21.3 ms | **200 ms** | **35.17 s** | **1** |
| workflow-service `POST /admin/{userId}/rfi/{orderId}/reject` | 4,202 | 12.7 ms | 15.9 ms | 72.9 ms | 0 |
| workflow-service `POST /admin/{userId}/v2/docs` (save) | 3,415 | 12.6 ms | 17.8 ms | 159 ms | 0 |
| app-server `POST /admin/non-doc-info/bulk-save` | 2,564 | 13.2 ms | 16.4 ms | 651 ms | 0 |
| workflow-service `POST /admin/{userId}/v2/docs/search` | 2,146 | 7.84 ms | 9.54 ms | 58.7 ms | 0 |
| app-server `POST /admin/non-doc-info/bulk-get` | 1,692 | 6.61 ms | 7.76 ms | 34.9 ms | 0 |
| app-server `POST /admin/non-doc-info/mark-rejected` | 868 | 12.7 ms | 13.7 ms | 61.3 ms | 0 |
| Goblin `POST /goblin-service/admin/api/v1/rfi/update` (rfiFailed) | 106 | 5.24 ms | 5.29 ms | 66.6 ms | 0 |
| **Total okhttp** | **31,295** | | | | **1** |

Plus AWS SDK calls, query `sum:trace.aws.http.hits{service:rfi-service,env:prod} by {resource_name}.as_count()`:

| AWS call | Calls (30d) | p50 | p99 | When |
|---|---:|---:|---:|---|
| `ssm.getparametersbypath` | 70 | 30.8 ms | 58.3 ms | Startup only |
| `secretsmanager.getsecretvalue` | 35 | 636 ms | 638 ms | Startup only |

**How to read this.** A healthy day: p99 under 5ms overall, under 120ms on the write paths. **Goblin is the entire latency story of this service.** Its p99 of 200ms is ten times any other dependency, and it accounts for the 27–35 second maxima on all three write endpoints — the max okhttp duration (35.169 s) is byte-identical to the max submit duration, which means they are literally the same request. 70 SSM calls and 35 Secrets Manager calls in 30 days is a startup fingerprint: roughly 35 process starts across all instances and platforms in the window, i.e. ~1.2 restarts/day across ~4 instances (deploys, EKS rollout, scaling).

**Warning signs:** submit or update p50 rising above ~100ms means Goblin is degrading. `/active` p99 rising above ~10ms means MongoDB is degrading. `/health` p99 above ~5ms means the JVM itself is under pressure (GC, CPU starvation).

### 13.3 Error profile

**By HTTP status.** Query: `sum:trace.servlet.request.hits.by_http_status{service:rfi-service,env:prod} by {http.status_code}.as_count()`, aggregator `sum`.

| Status | Count (30d) | Rate |
|---|---:|---:|
| 200 | 4,172,081 | 97.92% |
| 404 | 88,712 | 2.08% |
| 400 | 63 | 0.0015% |
| 409 | 17 | 0.0004% |
| **500** | **1** | **0.000023%** |
| 401 | **0** | 0% |

**Overall 5xx rate: 1 in 4.26 million requests.**

**By endpoint and status.** Query: `sum:trace.servlet.request.hits.by_http_status{service:rfi-service,env:prod,!http.status_code:200} by {resource_name,http.status_code}.as_count()`.

| Endpoint | Status | Count | Cause |
|---|---|---:|---|
| `404` (unmatched route) | 404 | 85,908 | Requests to paths with no handler — ❓ source unidentified, see [§21](#21-open-questions--needs-verification) |
| `get_/admin/rfi/order/_orderid_/presigned` | 404 | **2,804** | `RFI_NOT_FOUND` — a caller asking about orders with no RFI |
| `post_/admin/rfi` | 400 | 32 | Order in the wrong state, or Lulu validation failure |
| `put_/admin/rfi/_orderid_/_rfitype` | 400 | 22 | RFI not `SUBMITTED`/`SENT_TO_PROVIDER`, or a disallowed target status |
| `post_/admin/rfi` | 409 | 17 | `RFI_ALREADY_EXISTS` |
| `put_/admin/rfi/_orderid_/submit` | 400 | 9 | RFI not in an input-required status |
| `put_/admin/rfi/_orderid_/submit` | 500 | 1 | The single unhandled exception in 30 days |

**By handler.** Query: `sum:trace.spring.handler.errors{service:rfi-service,env:prod} by {resource_name}.as_count()`.

| Handler | Errors | Hits | Error rate |
|---|---:|---:|---:|
| `adminrficontroller.getrfifororderwithpresignedurls` | 2,804 | 34,681 | **8.08%** |
| `adminrficontroller.createrfi` | 49 | 3,536 | 1.39% |
| `adminrficontroller.updaterfi` | 22 | 6,419 | 0.34% |
| `adminrficontroller.submitrfi` | 10 | 6,386 | 0.16% |
| everything else | 0 | — | 0% |
| **Total** | **2,885** | 4,175,836 | 0.069% |

**Span-level errors.** Query: `sum:trace.servlet.request.errors{service:rfi-service,env:prod} by {resource_name}.as_count()` → **1** (the submit 500). Note the discrepancy with the 2,885 handler errors: handled `AppException`s are recorded as errors on the `spring.handler` span but the `servlet.request` span still completes with a 4xx and is not marked `error`. **This matters for the alerts**: both prod error-rate monitors are built on `trace.servlet.request.errors`, so they see 1 error in 30 days, not 2,885. They are effectively 5xx-only monitors regardless of their names.

**Timeouts and retries.** ⚠️ **Not instrumented — no metric distinguishes a timeout from any other error, and there is no retry counter because there are no retries** (`retry-attempts: 0` on every client). The one Goblin error and the 35-second maxima are the only timeout evidence available. *Suggested addition:* a counter on `OkHttpRestClient` failures tagged by client name and exception class.

**SLO attainment.** ⚠️ **Not instrumented — no SLO is defined for this service in Datadog.** No `datadog.slo.*` metric and no SLO object was found. Against a notional 99.9% availability target, the observed 5xx rate of 0.000023% consumes essentially none of the error budget. *Suggested addition:* an availability SLO on `trace.servlet.request.errors / hits` excluding `/health`, and a latency SLO on p99 of the four write endpoints.

**How to read this.** A normal day has **zero 5xx**, single-digit 4xx on the write paths, and ~94 `RFI_NOT_FOUND` from the presigned endpoint. An incident looks like: 5xx appearing on `post_/admin/rfi` (Goblin down — `GoblinServiceClient` rethrows as `RuntimeException`), or a step change in 400s on update (an AlphaDesk deploy sending a bad status), or 401s appearing at all (a token rotated in one service and not the others — the classic deployment failure per `docs/deployment.md:10.1`, though it has never happened in this window).

### 13.4 Datastore profile

**MongoDB operation counts.** Query: `sum:trace.mongo.query.hits{service:rfi-service,env:prod} by {resource_name}.as_count()`, with `p50`/`p99` from `trace.mongo.query` by the same grouping. Resource names below are simplified from Datadog's obfuscated form.

| Operation (repository method) | Calls (30d) | p50 | p99 | Errors | Driven by |
|---|---:|---:|---:|---:|---|
| `find {referenceId}` → `findByReferenceId` | 1,968,978 | **1.58 ms** | 2.22 ms | 0 | `/active`, `/order/{id}`, `/order/{id}/presigned` |
| `find {referenceId, rfiType}` → `findByReferenceIdAndRfiType` | 676,077 | 1.61 ms | 2.20 ms | 0 | close, get, update, submit |
| `find {userId}` → `findByUserId` | 18,361 | 1.70 ms | 3.13 ms | 0 | `/user/{id}/presigned` |
| **`update transfer_rfi`** | **14,132** | 3.95 ms | 5.31 ms | 0 | every status change |
| `aggregate {referenceId, rfiType} count` → `existsByReferenceIdAndRfiType` | 3,505 | 1.92 ms | 2.30 ms | 0 | create |
| **`insert transfer_rfi`** | **3,491** | 4.44 ms | 5.19 ms | 0 | create |
| `find {status, requestedAt≥} sort createdAt` → search | 331 | 2.23 ms | 2.35 ms | 0 | `/search` |
| `aggregate {status, requestedAt≥} count` → search count | 331 | 5.46 ms | 5.71 ms | 0 | `/search` |
| `find {referenceId}` (no clusterTime variant) | 32 | 22.1 ms | 22.4 ms | 0 | first query after a connection is established |
| other variants | 3 | — | — | 0 | — |
| **Total** | **~2,685,241** | | | **0** | |

Cross-check: `sum:trace.mongo.query.hits{service:rfi-service,env:prod}.as_count()` (ungrouped) = **2,682,000**; `sum:trace.repository.operation.hits{...}` = **2,681,389**. Consistent.

| Derived metric | Value |
|---|---|
| Mongo ops/second (mean) | **1.04** |
| Read : write ratio | **151 : 1** |
| Writes/day | ~588 (471 updates + 116 inserts) |
| Query errors, 30 days | **0** |
| Slowest query type | The 32 "cold" finds at 22ms — these are the first query on a newly-opened connection |

**Connection pool, saturation, CPU, IOPS, replica lag, storage growth:** ⚠️ **Not instrumented for this service.** No `mongodb.*` metric is tagged `service:rfi-service`, and this service emits no driver pool metrics (peer services that do have `*.mongodb_driver_pool_size` via micrometer — this one's micrometer output does not reach Datadog, see [§13.8](#138-instrumentation-gaps)). Cluster-level MongoDB metrics, if they exist, are under whoever owns the shared cluster. *Suggested addition:* ingest `mongodb_driver_pool_size`, `mongodb_driver_pool_checkedout`, `mongodb_driver_pool_waitqueuesize` and `mongodb_driver_commands_seconds` from the existing Prometheus endpoint.

**Cache:** none exists. Hit ratio, eviction rate and key count are not applicable.

**How to read this.** MongoDB is not a constraint on this service and never has been in this window: 1 op/second, p99 under 6ms, zero errors. A healthy `/active` p50 of 2.84ms is essentially the 1.58ms Mongo read plus framework overhead. **Warning sign:** if `find {referenceId}` p99 climbs past ~10ms, either the shared cluster is loaded by app-server or the collection has grown past what the working set can hold. That would show up first as `/active` latency, since `/active` is 43% of traffic.

### 13.5 Kafka producer profile

Query: `sum:trace.kafka.produce.hits{service:rfi-service,env:prod} by {resource_name}.as_count()`, plus `p50`/`p99`/`max` on `trace.kafka.produce` and `errors`.

| Metric | Value (30d) |
|---|---|
| Topic | **`prod-events-default`** (the only topic observed) |
| Produce spans | **35,252** |
| ⇒ status-change notifications (÷ 2 observers per change) | **~17,626** |
| Cross-check: Mongo inserts + updates | 3,491 + 14,132 = **17,623** ✅ |
| Mean rate | 13.6 events/min (0.23/s) |
| p50 | **2.81 ms** |
| p99 | 10.03 ms |
| max | 342 ms |
| **Errors** | **0** |

**Queue depth, consumer lag, DLQ volume, redrive:** ⚠️ **Not instrumented from this service** — it is a producer only. Kafka topic depth, the `eventbus-service` consumer lag, the SQS queue `rfi-updates-events`, and its DLQ `rfi-updates-events-prod-01-dlq` are all outside this service's telemetry. `docs/eventbus-batch-drop-incident.md:141` records the SQS DLQ as empty (0 messages) as of 2026-08-04 — which in that case was bad news, because it meant the events never got that far. *Suggested addition:* a monitor on the SQS queue's `ApproximateAgeOfOldestMessage` and on the Kafka DLQ topic depth, owned jointly with the eventbus team.

**Batch size, concurrency, visibility timeout, max receive count:** not applicable here — this service produces one event at a time, synchronously, inside the request thread.

**How to read this.** A healthy day is ~1,175 produce spans (≈588 status changes × 2). **Zero errors over 35,252 produces is the number to keep an eye on** — because the failure mode is silent. If `sum:trace.kafka.produce.errors` becomes non-zero at all, RFIs are changing state without anything downstream happening: no refunds, no fulfilment updates, no cache purges. There is currently **no monitor on this metric.** Adding one is the highest-value alerting change available ([§13.9](#139-monitors-and-alerts)).

### 13.6 Runtime and infrastructure profile

**Instance counts.** Query: `count_not_null(avg:kubernetes.cpu.usage.total{service:rfi-service,env:prod} by {pod_name})` and `count_not_null(avg:ecs.fargate.cpu.percent{service:rfi-service,env:prod} by {task_arn})`.

| Platform | Mean | Min | Max | Distinct instances seen in 30 d | Notes |
|---|---:|---:|---:|---:|---|
| ECS Fargate | **2.05** | 2 | 4 | 11 task ARNs | Flat at 2 for the whole window; brief 4s are deploys |
| EKS pods | **1.76** | 1 | 7 | 27 pod names | 1 pod from ~2026-08-08, 2 from ~2026-08-19; a 7 spike on 2026-08-28 |

Autoscaling min/max: ❓ **not determinable from this repo** — no HPA manifest, no ECS service-autoscaling config, no IaC. The ECS desired count is documented as 2 for prod (`docs/deployment.md:3.3`) and the observed flat 2 is consistent with **no autoscaling at all**. See [§21](#21-open-questions--needs-verification).

**Resource limits and utilisation.**

Query: `avg:kubernetes.cpu.limits|cpu.requests|memory.limits|memory.requests|memory.usage|cpu.usage.total{service:rfi-service,env:prod}` and the `ecs.fargate.*` equivalents.

| Platform | CPU limit | CPU used (mean) | CPU used (max) | Mem limit | Mem used (mean) | Mem used (max) | Mem util |
|---|---|---|---|---|---|---|---|
| EKS | 2 cores (request = limit) | 10.85 m-cores (0.54%) | 1.856 cores (92.8%) | 4.00 GiB (request = limit) | 1.046 GB | 1.150 GB | **26%** |
| ECS Fargate | 1024 (1 vCPU) | 1.23% | 134.72% | 2.00 GiB | 1.488 GB | 1.597 GB | **74%** |

| Metric | Value | Query |
|---|---|---|
| Container restarts | **0** | `sum:kubernetes.containers.restarts{service:rfi-service,env:prod}`, aggregator `max` |
| OOM kills | **0** | `sum:container.memory.oom_events{service:rfi-service,env:prod}`, aggregator `sum` |
| CPU throttled periods | 45.2 (negligible) | `sum:kubernetes.cpu.cfs.throttled.periods{service:rfi-service,env:prod}` |

> 🔥 **ECS memory sits at 74% of its 2 GiB limit steadily, with a 1.5 GiB max heap in a 2 GiB container.** Heap max (1,610,612,736 B = exactly `-Xmx1536m`) plus metaspace, thread stacks, direct buffers and the Datadog agent leaves very little headroom. Observed max container memory is 1.597 GB — 78% of the limit. Nothing has OOMed in 30 days, but there is no room for a burst. Two candidate bursts exist: the Lulu base64 document path ([§10.10](#1010-sub-flow-lulu--diginine-document-delivery)), and an uncapped `/search` `page_size`. The EKS pods, with a 4 GiB limit, are comfortable at 26%. **Either raise the ECS task memory to 4 GiB or lower `-Xmx` — do not leave it as is.**

**JVM.** Query: `avg|max:jvm.heap_memory|jvm.heap_memory_max|jvm.thread_count|jvm.gc.*|jvm.cpu_load.process{service:rfi-service,env:prod}` (and `by {platform}`).

| Metric | Value |
|---|---|
| Heap max | **1.50 GiB** (1,610,612,736 B) — matches `-Xmx1536m` |
| Heap used, mean | **279.4 MB** (18% of max) |
| Heap used, max | **539.5 MB** (34% of max) |
| Thread count, mean / max | 98.7 / 102 |
| Process CPU load, mean | 0.25% |
| Minor GC time (mean per interval) | 3.35 ms |
| Minor GC count (weighted sum) | 0.20 |
| **Major GC count** | **0** |
| **Major GC time** | **0** |

> ⚠️ JVM metrics are reported only under `platform:ecs` and `platform:N/A`. The EKS pods use OpenTelemetry via Odigos rather than the Datadog Java agent, and no `jvm.*` series appears for them. **You have no JVM visibility into half your production fleet.**

**How to read this.** Zero major GCs, 18% mean heap, 0.25% CPU, zero restarts, zero OOMs. This service is enormously over-provisioned for its load — 4.26M requests in a month on two 1-vCPU tasks and two 2-core pods. A normal Tuesday is invisible in every infrastructure metric. Warning signs would be: heap used trending above ~1 GB (approaching the GC cliff), thread count above ~200 (Tomcat exhaustion from a stalled downstream), or any restart at all.

**Cost signals:** ⚠️ **Not available** — no `aws.cost` or `datadog.estimated_usage` metric is scoped to this service in a usable form.

### 13.7 Business volumes

There are no custom business metrics ([§13.8](#138-instrumentation-gaps)). Everything below is derived from HTTP handler and MongoDB counts. Query for the daily series: `sum:trace.spring.handler.hits{service:rfi-service,env:prod,resource_name:adminrficontroller.<name>}.as_count().rollup(sum, 86400)`, `raw_data: true`, 30 days.

| Business event | Metric used | 30-day total | Mean/day | Min day | Max day |
|---|---|---:|---:|---:|---:|
| **RFIs created** | `adminrficontroller.createrfi` hits | 3,536 | **117.7** | 82 | 198 |
| RFIs actually inserted | Mongo `insert transfer_rfi` | 3,491 | 116.4 | — | — |
| **Customer submissions** | `adminrficontroller.submitrfi` hits | 6,382 | **212.2** | 144 | 347 |
| **Ops decisions** | `adminrficontroller.updaterfi` hits | 6,418 | **213.4** | 143 | 352 |
| of which **rejections** | okhttp `.../rfi/{orderId}/reject` | 4,202 | 140.1 | — | — |
| of which **failures** | okhttp Goblin `/rfi/update` | 106 | 3.5 | — | — |
| of which verified / sent-to-provider (derived) | 6,396 − 4,202 − 106 | ~2,088 | ~70 | — | — |
| RFIs re-opened | `adminrficontroller.reopenrfi` hits | 9 | 0.3 | — | — |
| Close calls received | `adminrficontroller.closerfi` hits | 625,190 | 20,840 | — | — |
| Close calls that wrote (derived) | total updates − known writes | ~1,350 | ~45 | — | — |
| Text facts persisted to NonDocInfo | okhttp `/non-doc-info/bulk-save` | 2,564 | 85.5 | — | — |
| Document batches saved to workflow | okhttp `/v2/docs` | 3,415 | 113.8 | — | — |
| Auto-population lookups (docs) | okhttp `/v2/docs/search` | 2,146 | 71.5 | — | — |
| Auto-population lookups (text) | okhttp `/non-doc-info/bulk-get` | 1,692 | 56.4 | — | — |

**Funnel and conversion**

| Ratio | Value | Meaning |
|---|---:|---|
| Submissions per RFI created | **1.80** | Most RFIs go round the loop at least once |
| Ops decisions per submission | **1.006** | The review queue is being fully worked — nothing accumulates |
| Rejections per RFI created | **1.19** | More rejections issued than RFIs raised |
| Rejection rate of decisions | **65.7%** | Two out of three ops decisions are "not good enough" |
| Failure rate of decisions | **1.7%** | ~3.5 refunds triggered per day |
| Auto-population attempt rate | 2,146 doc searches ÷ 3,536 creates = **61%** | 39% of creates skip the document lookup entirely (no eligible DOCUMENT item, or a null item `referenceId`) |
| Creates rejected as duplicate | 17 ÷ 3,536 = **0.48%** | |
| Creates rejected on order state | 32 ÷ 3,536 = **0.90%** | |

**How to read this — and where the drop-off is.** The single most important business fact in this document: **for every 100 RFIs raised, ops issues about 119 rejections.** The reject/resubmit loop, not the initial ask, is where customers lose time. `docs/eventbus-batch-drop-incident.md:298-309` shows a real order (`UK1CKJYLSM00`) going through **four** full reject/submit cycles across three days before being verified.

Two candidate explanations, and the data cannot distinguish them: the ask is unclear to customers (they upload the wrong thing), or the acceptance criteria are strict (right thing, wrong date range/legibility). Distinguishing them needs rejection-reason data, which this service stores (`front_rejection_reason`, `rejectionMessage`) but never aggregates. That is the highest-value analysis anyone could do next.

**Value-based metrics** (amount processed, GMV at risk): ⚠️ **Not instrumented and not instrumentable here** — this service deliberately discards order amounts (`OrderInfo` maps only seven fields). To answer "how much money is currently held behind an unresolved RFI" you must join RFI state to Goblin's order data outside this service.

### 13.8 Instrumentation gaps

Everything the service does *not* measure, and what to add.

| Gap | Impact | Suggested addition |
|---|---|---|
| ⚠️ **No custom business metrics at all** | RFI counts by status, by reason, by tenant, and the whole funnel in §13.7 are reconstructed from HTTP call counts | Micrometer counters: `rfi.created{type,reason,source_tenant}`, `rfi.transition{from,to,type}`, `rfi.auto_populated{result}`, `rfi.rejected{requested_info}` |
| ⚠️ **Micrometer output is not ingested into Datadog** | `/actuator/prometheus` is scraped 46,805×/30d but nothing lands under `service:rfi-service`. `http_server_requests`, `mongodb_driver_pool_*`, `jvm_gc_*`, `executor_*` are all being emitted and discarded | Point the Datadog Prometheus check at the endpoint, matching what peer services already do (`fx_market_rate_service.*` is ingested) |
| ⚠️ **No RFI status-distribution metric** | Cannot answer "how many RFIs are stuck in SUBMITTED right now" without a Mongo query | A gauge refreshed on a short interval, or an aggregation exported by the ops console |
| ⚠️ **No metric on Kafka publish failure at the observer level** | `trace.kafka.produce.errors` covers producer-level failures, but `AbstractRFIStrategy` catches everything, including serialisation failures, before the producer is reached | Counter `rfi.event.publish{result=success\|failure,event}` incremented in the observer loop |
| ⚠️ **No timeout / retry counters** | Cannot distinguish a Goblin timeout from a Goblin 500 | Counter on `OkHttpRestClient` tagged `{client, outcome, exception}` |
| ⚠️ **No JVM metrics from EKS pods** | Half the fleet has no heap, thread or GC visibility | Enable JVM metric collection in the Odigos/OTel pipeline, or run the DD agent there too |
| ⚠️ **No SLO defined** | No error budget, no burn-rate alerting | Availability SLO on `errors/hits` excluding `/health`; latency SLO on write-path p99 |
| ⚠️ **`DD_VERSION="latest"` hardcoded** | Deploys are invisible in Datadog; cannot correlate a regression to a release | Set `DD_VERSION` to the git SHA the workflow already computes |
| ⚠️ **Prod application logs are not in Datadog** | Verified: `search_datadog_logs(query="service:rfi-service env:prod")` returns 0 over 24h, and `query="rfi-service"` returns 0 over 7d. Log-based investigation requires CloudWatch CLI access | Ship prod logs to Datadog (stage already reaches Quickwit via OTel) |
| ⚠️ **No dashboard** | Verified: no dashboard matches `rfi-service`. Every peer service has one | Build one: traffic by endpoint, latency percentiles, error rate by endpoint, Kafka produce rate + errors, Mongo op rate + latency, business funnel, pod/task count, heap |
| ⚠️ **Spans are not searchable** | Aggregated `trace.*` metrics work; individual span search returns 0 results | Check the APM retention filters for this service |

### 13.9 Monitors and alerts

Four monitors exist. Query: `search_datadog_monitors(query="rfi-service")`.

---

**1. `[prod] rfi-service APM latency p95 > 500ms (sustained)`** — id `106242307`, created 2026-05-05 by Amal Madhavan, status OK

```
min(last_15m):p95:trace.servlet.request{service:rfi-service,env:prod} by {platform} > 0.5
```

**Pages:** `@pagerduty-vance-core-prod-london-01-rfi-service` (L1 `rishi@aspora.com`, L3 `pavan.kulkarni@aspora.com`)

**What it means in plain English:** for three consecutive 5-minute windows, 95% of requests took longer than half a second. Given the normal p95 is 3.5ms, this is a **143× degradation** — it means something is badly wrong, not marginally slow.

**What to do when it fires:**
1. Check which `platform` fired — `ecs` or `eks`. If only one, it is a platform problem (node, network, a bad rollout), not a code problem.
2. Check `p99:trace.okhttp.request{service:rfi-service,env:prod} by {resource_name}`. Goblin is the overwhelmingly likely cause — it is the only dependency with a p99 above 20ms and it is on the create/submit/update paths with a 50-second call timeout and no retry.
3. Check `p99:trace.mongo.query{service:rfi-service,env:prod}`. Above ~10ms means the shared cluster is loaded.
4. Check `avg:jvm.heap_memory` and `jvm.gc.major_collection_count` on ECS. A sudden major-GC count means memory pressure (see the 74% ECS memory note in §13.6).
5. If Goblin is the cause, this is a Goblin incident — escalate there. rfi-service will recover on its own.

---

**2. `[prod] rfi-service APM error rate > 1% (min 5 errors)`** — id `106242308`, created 2026-05-05, status OK

```
avg(last_5m):( sum:trace.servlet.request.errors{service:rfi-service,env:prod} by {platform}.as_count()
             / clamp_min(sum:trace.servlet.request.hits{service:rfi-service,env:prod} by {platform}.as_count(), 500) ) * 100 > 1
```

**Pages:** same PagerDuty service

**What it means in plain English:** more than 1% of requests on one platform are failing, with at least 5 failures and a floor of 500 requests so it cannot fire on a trickle.

**What to do when it fires:**
1. `sum:trace.servlet.request.hits.by_http_status{service:rfi-service,env:prod} by {resource_name,http.status_code}.as_count()` to see what is failing and how.
2. **401s** → token mismatch. One of the five services deployed with a stale `rfi.service-token`. `docs/deployment.md:10.1` calls this the single most common deployment failure. Fix the caller's secret; do not rotate rfi-service's.
3. **500s on `post_/admin/rfi`** → Goblin is down or timing out. `GoblinServiceClient.java:51` rethrows as `RuntimeException`.
4. **500s elsewhere** → check for `Unhandled exception` in the logs. Prod logs are in CloudWatch, not Datadog (see §15.5).
5. **400s spiking** → a caller deployed a bad payload. Check which endpoint; `updaterfi` 400s mean AlphaDesk is sending a disallowed target status.

> 🔥 **Known limitation: this monitor is effectively 5xx-only.** It uses `trace.servlet.request.errors`, which counted **1** over 30 days, while `trace.spring.handler.errors` counted **2,885**. Handled `AppException`s (all 4xx) do not mark the servlet span as an error. So the 8% error rate on the presigned endpoint is invisible to this monitor — which is arguably fine, but it means the monitor's name over-promises. Do not assume 4xx regressions will page you.

---

**3. `[prod] rfi-service traffic anomaly`** — id `116487868`, created 2026-08-14, status OK

```
avg(last_15m):anomalies(sum:trace.servlet.request.hits{service:rfi-service,env:prod}.as_count(),
  'agile', 3, direction='below', alert_window='last_15m', interval=60,
  count_default_zero='true', seasonality='weekly') >= 1
```

**Notifies:** `@slack-anomaly-alerts` — **no paging**

**What it means in plain English:** traffic has dropped below what this service normally does at this hour on this day of the week. Because 92% of traffic is `/active`, `/health` and `/close`, this is really a "are my callers still calling me?" monitor. It catches silent failures — an ALB rule change, a security-group change, a caller that deployed with the wrong URL — that no error-rate monitor would see, because in those cases requests never arrive.

**What to do when it fires:**
1. Check whether **all** endpoints dropped or only some. `sum:trace.servlet.request.hits by {resource_name}` over the last hour. If `/health` is still flowing but business endpoints are not, the service is fine and the callers are not.
2. Check the instance count — if pods/tasks went to zero, this is a deploy or scheduling problem.
3. Check the ALB listener rule for `/rfi-service/*` still exists and still points at the right target group.
4. Remember the weekly seasonality: this monitor should not fire for the normal 15% weekend dip. If it fires on a Saturday morning, treat it as real.

---

**4. `[prod] rfi-service error-rate anomaly`** — id `116492178`, created 2026-08-14, status OK

```
avg(last_15m):anomalies(sum:trace.servlet.request.errors{service:rfi-service,env:prod}.as_count()
  / clamp_min(sum:trace.servlet.request.hits{service:rfi-service,env:prod}.as_count(), 10),
  'agile', 3, direction='above', alert_window='last_15m', interval=60,
  count_default_zero='true', seasonality='weekly') >= 1
```

**Notifies:** `@slack-anomaly-alerts` — **no paging**

**What it means in plain English:** the error rate is unusual for this time of week, independent of traffic volume. It catches a regression that is proportionally small but statistically odd — e.g. errors appearing at 3am when there are normally none.

**What to do when it fires:** same triage as monitor 2, but with lower urgency. Since the baseline is essentially zero errors, almost any 5xx will trip this.

---

**Monitors that do not exist and should**

| Missing monitor | Why it matters | Suggested condition |
|---|---|---|
| 🔥 **Kafka publish failure** | The single worst silent failure in the service. RFIs change state; nothing downstream happens; no refunds; HTTP still 200. | `sum:trace.kafka.produce.errors{service:rfi-service,env:prod}.as_count() > 0` over 5m — **page** |
| 🔥 **Kafka publish rate drop** | Catches the case where the observer swallows an exception before the producer span is created | `sum:trace.kafka.produce.hits{...}.as_count()` anomaly below, weekly seasonality |
| **Mongo error rate** | Currently zero, but a Mongo failure is total service failure | `sum:trace.mongo.query.errors{...}.as_count() > 0` — page |
| **Instance count below desired** | `docs/deployment.md:12` lists "ECS task count < desired" as critical; no such monitor exists | `count_not_null(...) < 2` per platform |
| **Heap utilisation** | ECS runs at 74% container memory with a 1.5 GiB heap in 2 GiB | `avg:jvm.heap_memory / jvm.heap_memory_max > 0.85` |
| **Goblin dependency latency** | Goblin is the sole latency risk and a 50s stall parks request threads | `p99:trace.okhttp.request{...,resource_name:post_/goblin-service/admin/order/unified/query/single} > 1` |
| **401 rate** | `docs/deployment.md:12` lists this as a High-severity alert; it does not exist | `sum:trace.servlet.request.hits.by_http_status{...,http.status_code:401}.as_count() > 10` in 5m |
| **SQS `rfi-updates-events` depth / oldest-message age** | Owned by whoever runs the queue, but rfi-service's on-call needs it | `ApproximateAgeOfOldestMessage > 300s` |

### 13.10 What a normal Tuesday looks like

Between roughly 06:00 and 17:00 UTC the service handles about 5,300 business requests an hour, plus a steady 2,000/hour of health probes. Of the business traffic, about 3,500 are `/active` lookups from app-server building transfer state, about 1,200 are `close` calls from orders finishing, and a few hundred are real RFI work: five or six new RFIs raised, nine or ten customer submissions, nine or ten ops decisions of which six are rejections.

p50 sits at 2.2ms, p99 at 4.5ms. Goblin answers in about 21ms. MongoDB answers in about 1.6ms and the collection takes roughly 25 writes an hour. Kafka takes about 50 events an hour. Heap sits around 280 MB of a 1.5 GB max with no major GCs. Two ECS tasks and two EKS pods, none of which have restarted. Zero 5xx. About four `RFI_NOT_FOUND` responses an hour from the presigned endpoint, which is normal and always has been.

By 23:00 UTC business traffic has fallen to about 1,100/hour and everything else scales down with it. Nothing pages.

### 13.11 What an incident looks like

**Goblin degradation** — the most likely incident. Create, submit and update p50 jump from ~45ms to hundreds of milliseconds or seconds; `p99:trace.okhttp.request{resource_name:post_/goblin-service/...}` goes from 200ms to seconds; 500s appear on `post_/admin/rfi` only (create rethrows; submit and update tolerate a null order). The latency monitor pages within 15 minutes. Read endpoints are completely unaffected because they never call Goblin — so `/active` stays at 2.8ms and the service looks half-healthy. **Recovery is automatic** when Goblin recovers; there is nothing to do here.

**MongoDB degradation.** Everything degrades at once, including `/active` and `/close`. `trace.mongo.query` p99 climbs. `/health` stays green because it checks nothing, so no target is removed from the load balancer and no ALB alarm fires. Both the latency and the error-rate monitors page.

**Kafka outage.** *Nothing pages.* HTTP latency is unchanged (produce is 2.8ms of a 45ms request), error rate is unchanged (the observer swallows the exception), and traffic is unchanged. The only visible signal is `Error in observer RFIEventBusProducerObserver` in the logs — which are in CloudWatch, not Datadog. Downstream, refunds stop, settlement stops recalculating, caches go stale and Intercom tickets stop being created. **This is the incident you will find out about from a customer or from app-server's on-call, not from your own alerts.** See [§14.2](#142-failure-mode-table).

**A caller deployed with the wrong token.** 401s appear from exactly one caller. Business volume from that caller drops to zero. The traffic-anomaly monitor may fire (Slack, no page) if that caller was a large share of traffic; the error-rate monitor does **not** fire, because 401s are written by the filter before any span records an error. The tell is `Unauthorized request: {method} {uri}` in the logs.

**The eventbus batch-drop defect firing.** Completely invisible from this service. Every metric here is green. See [§14.3](#143-the-event-bus-batch-drop-defect).

### 13.12 Performance & Metrics — changes since 2026-09-01

Added 2026-12-21. `src/` on `main` (`b08f8db`) is identical to `c12b34d`. So there is **no performance change in code**: no change to caching, queries, indexes, pools, timeouts, retries or concurrency.

| Item | State at `main` @ `b08f8db` | Source |
|---|---|---|
| Prometheus endpoint `/actuator/prometheus` | In `main` builds (ECS and EKS) since #25 on 2026-08-18. Before that it was only on `pre-prod` | `build.gradle:40` `runtimeOnly 'io.micrometer:micrometer-registry-prometheus'` (from `85237fd`) |
| Custom application metrics | None | `src/` unchanged since `c12b34d` |
| Datadog agent in the image | `main`'s `Dockerfile` runs `-javaagent:/app/dd-java-agent.jar`. Both prod workflows build from it, so EKS images probably carry the agent too (inferred) | `main:Dockerfile`; EKS workflow `dockerfile_path: Dockerfile` |
| Dashboards, monitors, SLOs, load tests as code | None in the repo | `git ls-tree -r main` |

**Not found in repo (fill in by hand):** QPS and throughput, p50/p95/p99 latency, error rate, Mongo pool and replica metrics, HPA or ECS autoscaling min/max, load-test and capacity numbers, SLO or SLA targets. The only volume figure in git is on `origin/pre-prod`, not on `main`: `.github/service-metadata.yml` (`31cf6b4`) says "~78 RFIs/day created, ~150 ops verifications/day" and `slos: "None defined yet."`.

**Coming, not on `main` (on `origin/sandbox` as of 2026-12-21):**

- **RFI auto review**, shadow mode, off by default (`rfi.auto-review.enabled` = `RFI_AUTO_REVIEW_ENABLED:false`). It adds endpoints under `/admin/rfi/auto-review`, the collections `rfi_auto_review`, `rfi_auto_review_config` and `rfi_reason_codes`, and an `autoReviewExecutor` (core 2, max 4, queue 200, `AbortPolicy`). It also adds OkHttp clients `kyc` (read 150 s, call 160 s) and `bro` (read 20 s, call 30 s).
- **Golden base image** (`c4dcd31`, `0ec5d13`): runs as UID 10001 and drops the Datadog agent and all `DD_*` env. When this reaches `main`, the APM-derived figures in this section stop.

---

## 14. Failure modes and resilience

### 14.1 What's happening (plain English)

This service has almost no resilience machinery of its own — no retries, no circuit breakers, no fallbacks, no queues to buffer work. What it has instead is a very clear split between dependencies it *needs* and dependencies it merely *uses*. When something it needs breaks (MongoDB, Goblin on the create path), the request fails loudly with a 500 and the caller sees it. When something it merely uses breaks (workflow-service, NonDocInfo, Slack), the request succeeds and quietly does less.

The dangerous category is the third one: **things that break without anyone finding out.** Kafka is the big one. When Kafka is unavailable, an RFI's state still changes, the caller still gets a 200, and nothing downstream ever happens — no refund, no fulfilment update, no cache purge. Nothing in this service's alerting will tell you.

### 14.2 Failure mode table

| # | What fails | Blast radius | How it manifests to the user | How you detect it | Mitigation | Auto or manual |
|---|---|---|---|---|---|---|
| 1 | **MongoDB unreachable** | Total. Every endpoint. | Mobile RFI screen fails; ops console fails; RFIs cannot be created | Latency + error-rate monitors page. `trace.mongo.query.errors > 0`. **`/health` stays green** so no target is removed. | None in this service. Wait for the cluster. | Manual |
| 2 | **Goblin down / slow** | Create fails hard (500). Submit and update proceed with `order == null` and skip the terminal-state check. Reads unaffected. | Compliance cannot raise new RFIs; existing ones still work | Latency monitor pages; `p99:trace.okhttp.request{resource_name:post_/goblin-service/...}` spikes | None. `retry-attempts: 0`, 50 s call timeout. | Auto-recovers |
| 3 | 🔥 **Kafka unreachable** | **Silent.** Every downstream side-effect stops: refunds, fulfilment, settlement, caches, Intercom, analytics. | Nothing visible immediately. Later: transfers stuck after ops approval; failed RFIs never refunded | ⚠️ **Nothing alerts.** Only `Error in observer RFIEventBusProducerObserver` in CloudWatch. | Add the Kafka-error monitor from §13.9. Recovery: re-trigger a state change per affected RFI. | Manual, and only if you notice |
| 4 | **workflow-service down** | Auto-population returns empty; document mirroring on submit is lost; rejection does not reset the customer's screen | Customer is asked for a document we already hold; after a rejection the screen may not reset | Silent — client swallows. `sum:trace.okhttp.request.hits{resource_name:post_/workflow*}` drops to zero | Graceful degradation by design | Auto-recovers; lost mirrors are not backfilled |
| 5 | **NonDocInfo (app-server) down** | Text auto-population empty; text answers not persisted; rejections not marked | Customer retypes their profession | Silent — client swallows | Graceful degradation by design | Auto-recovers |
| 6 | **lulu-fulfillment down** | Lulu partner does not receive documents; RFI sits in `SENT_TO_PROVIDER` | That partner's transfers stall | Slack alert (severity `INFO`) from `LuluRfiSubmissionService.java:113` | Re-drive by re-issuing the `SENT_TO_PROVIDER` update | Manual |
| 7 | **S3 unavailable** | Presigning is unaffected (client-side). Lulu document fetch returns null base64. | Ops sees images fail to load *at fetch time*, not at API time | `Failed to read doc from S3` in logs | None | Auto-recovers |
| 8 | **Secrets Manager / Parameter Store unavailable** | New instances cannot start. Running instances unaffected. | Nothing, until a deploy or a scale-up | Deploy fails; `Could not resolve placeholder` in startup logs | Roll back the deploy | Manual |
| 9 | **Token mismatch after a deploy** | One caller loses all access | That caller's function breaks entirely | `Unauthorized request:` in logs; caller-side 401s. **No monitor.** | Fix the caller's secret. Never rotate rfi-service's to match one caller. | Manual |
| 10 | **Ops thread pool saturated** | `CallerRunsPolicy` pushes background sync onto the request thread | Submit latency rises | Submit p50 rises with no Goblin or Mongo cause | Raise pool size, or make the sync properly async | Manual |
| 11 | **Tomcat thread exhaustion** | All requests queue | Everything times out | `jvm.thread_count` climbs; latency monitor pages | Root cause is always a stalled downstream (Goblin). Reduce the Goblin call timeout below 50 s. | Manual |
| 12 | **ECS OOM** | One task restarts, brief capacity loss | Transient errors | `container.memory.oom_events > 0` (currently 0). **No monitor.** | Raise ECS memory to 4 GiB or lower `-Xmx`. See §13.6. | Auto-restart |
| 13 | **Concurrent writes to one RFI** | Last write wins; one actor's decision silently vanishes | Ops reviewer's rejection reasons disappear | Invisible. No versioning, no conflict detection. | Add `@Version` if ops volume grows | None |
| 14 | **Poison payload** | A malformed request body → 400 from bean validation; a malformed *stored* document → deserialisation error → 500 | One RFI becomes unreadable | 500 on every read of that order | Fix the document in Mongo directly | Manual |
| 15 | **Deploy-time** | ECS: min-healthy 100%, max 200% → rolling, no capacity dip. EKS: standard rolling. | None expected | Health check goes green immediately even before dependencies are reachable (§10.11) | Watch error rate for 5 min post-deploy | Manual |
| 16 | 🔥 **eventbus-service batch drop** | Whole batches of events discarded — up to 281 events at a time — across all event types | Random RFIs get no downstream effect | **Invisible from here.** Detected only in eventbus-service logs. | See §14.3 | Manual, unowned |

### 14.3 The event bus batch-drop defect

> 🔥 **This is an active, unfixed production defect that silently discards `rfi.updates` events. Everyone on call for this service must know about it.** Full write-up: `docs/eventbus-batch-drop-incident.md` (321 lines). Summary below.

#### What's happening (plain English)

`eventbus-service` reads the shared Kafka topic in batches and delivers each event to its registered HTTP destinations. If **any single destination fails for any single event**, the whole batch is treated as failed. The batch is retried three times *as a whole*, and then the entire batch — up to 281 unrelated events — is dumped into a Kafka dead-letter topic. Nothing logs that it happened.

The trigger found in production was a `webhook.site` scratch URL left configured as a live destination for an unrelated event type (`nri_rfi_raised`). It had expired, so it returned HTTP 404 forever. Every batch that happened to contain one of those events was destroyed.

#### How it works in code

`java-commons/msg-commons/.../RetryableKafkaMessageReceiver.java`:

```java
public void receive(List<KafkaMessage> messageList) {
    long attempt = 0;
    while (attempt < retryConfig.getMaxRetries()) {   // :25 — total attempts == maxRetries, not 1+N
        attempt++;
        try { delegateReceiver.receive(messageList); return; }   // :28 — whole batch, all-or-nothing
        catch (Exception e) {
            log.error("Error occurred during attempt %s, error: {}", attempt, e);  // :31 — broken format string
            TimerUtils.sleepWithBackoff(attempt, retryConfig);
        }
    }
    producer.produce(retryConfig.getDlqTopic(), messageList);    // :39 — ENTIRE batch to DLQ, no log at all
}
```

#### Measured scope (from the incident doc, CloudWatch, `eventbus-service`, eu-west-2)

| Day (UTC) | Abandoned batch sequences |
|---|---:|
| 2026-08-01 | **124** |
| 2026-08-02 | 52 |
| 2026-08-03 | 57 |
| 2026-08-04 (to 06:30) | 30 |

On 2026-08-03 alone, **1,333 events** were confirmed abandoned — a verified floor, since only 26 of 57 sequences could be tied back to their event lists. Largest batches: 281, 181, 162, 155, 135, 121, 107, 95, 63 events.

#### The confirmed RFI impact

One `rfi.updates` event, id `5f2886855e2245859f184e616d75cf47`, published by this service at 2026-08-02 21:39:03 for order `UK1CKJYLSM00`, sat at index **170 of 207** in a poisoned batch. It was **never delivered** to any app-server handler and never re-polled. The effects that did not happen for that transition: settlement recalculation, Intercom ticket creation, and RFI/transfer cache invalidation.

The RFI's own state was correct throughout. **This service did nothing wrong.** That is precisely why it is dangerous — every metric here was green.

#### What this means for you

- **You cannot detect this from rfi-service.** Publish succeeds, the span is recorded, the log says `rfi.updates event produced`. The loss happens two hops downstream.
- **The events are probably not lost, but nothing recovers them.** They are in a Kafka DLQ topic. `docs/eventbus-batch-drop-incident.md:189-193` could not determine the topic name or whether anything consumes it, and the evidence (the RFI event never reappeared over the following 33 hours) suggests nothing does.
- **If a customer reports "ops approved my RFI but nothing happened", this is the first hypothesis.** Confirm by grepping app-server logs for the order id and checking whether any handler ran.
- **The immediate remediation is not in this repo.** It is: remove the `webhook.site` destination, confirm the DLQ has a consumer, and add per-event/per-destination failure isolation in `msg-commons`. Owner: whoever owns `eventbus-service` and `java-commons`.

#### Why it's built this way

> 💡 **Why the batch-level retry exists at all:** `RetryableKafkaMessageReceiver` is generic infrastructure in `java-commons/msg-commons`, written to make *any* Kafka consumer resilient to a transient failure without each consumer implementing its own retry. Batching is what makes Kafka consumption efficient, and retrying the batch is the simplest correct thing to do **when failures are transient and affect the whole batch** — a broker blip, a database reconnect. The design assumption is that a failure means "the consumer could not process anything right now."

> ⚠️ **The assumption breaks for a fan-out consumer.** `eventbus-service` is not one consumer with one dependency; it is a router with N independent HTTP destinations. A failure there almost always means "one destination is unhappy about one event", which is exactly the case the batch-level model handles worst. The generic component is not wrong; it is being used outside the shape it was designed for. That is why the fix is per-event, per-destination isolation rather than tuning the retry count.

> 🔥 **Why this matters to you specifically:** it is the one failure mode where this service is provably healthy and the customer outcome is still wrong. Every instinct you build about "check the metrics, they are green, so we are fine" is wrong here.

### 14.4 Degradation behaviour summary

```mermaid
flowchart TD
    R["Incoming request"] --> A{"MongoDB reachable?"}
    A -->|no| F1["500 — total failure"]
    A -->|yes| B{"Operation needs Goblin?"}
    B -->|"create / re-open"| C{"Goblin reachable?"}
    C -->|no| F2["500 — hard fail"]
    C -->|yes| D
    B -->|"submit / update"| C2{"Goblin reachable?"}
    C2 -->|no| F3["500 — unguarded getOrder"]
    C2 -->|yes| D
    B -->|"read / close"| D["Proceed"]
    D --> E{"workflow-service / NonDocInfo reachable?"}
    E -->|no| G1["Degrade silently:<br/>no auto-population,<br/>no doc mirroring,<br/>200 returned"]
    E -->|yes| G2["Full behaviour"]
    G1 --> H["Write to MongoDB"]
    G2 --> H
    H --> I{"Kafka reachable?"}
    I -->|no| J1["🔥 Observer catches, logs,<br/>returns 200.<br/>NO downstream effect.<br/>NO alert."]
    I -->|yes| J2["rfi.updates + rfi.audit_trail"]
    J1 --> K["200 OK"]
    J2 --> K
```

*Figure 14.1 — Degradation decision tree. Note that every path except a MongoDB or Goblin failure ends in a 200, including the Kafka path that loses all downstream behaviour.*

### 14.5 Bulkheads and isolation

The three isolation mechanisms that do exist:

1. **Per-observer exception isolation** (`AbstractRFIStrategy.java:200-206`). If the Kafka producer throws, the audit observer still runs, and vice versa. This is why a Kafka failure does not fail the request — a feature that is also the reason a Kafka failure is silent.
2. **Per-client try/catch in `WorkflowServiceClient` and `NonDocInfoClient`.** Every method catches `Exception` and returns an empty result. `GoblinServiceClient.getOrder` deliberately does **not** — it rethrows.
3. **Bounded async executor** (5 core / 10 max / 50 queue). Background work cannot spawn unbounded threads. But `CallerRunsPolicy` means saturation degrades request latency rather than shedding load.

There is no bulkhead between endpoints — all 13 share one Tomcat thread pool. A stall on submit (Goblin) will eventually starve `/active`.

---

## 15. Operations and runbook

Written to be usable at 3am by someone who has never touched this service.

### 15.1 The 60-second orientation

| Question | Answer |
|---|---|
| What does it do? | Tracks "we need more documents from this customer" for stuck money transfers |
| Is money at risk right now? | No — money gets *stuck*, not lost. Recovery is always possible. |
| Where does it run? | **Both** ECS Fargate and EKS, `eu-west-2`, London. 2 tasks + 2 pods. |
| What can I restart? | ECS: `aws ecs update-service --force-new-deployment`. EKS: `kubectl rollout restart deployment/rfi-service -n rfi-service`. Both are safe — the service is stateless. |
| Will restarting lose data? | No. Except: in-flight background tasks (document mirroring, Lulu submission) are lost. |
| Who do I escalate to? | PagerDuty `vance-core-prod-london-01-rfi-service`. L1 `rishi@aspora.com`, L3 `pavan.kulkarni@aspora.com`. |
| What is the most likely cause of a page? | Goblin. It is the only dependency with meaningful latency and it is on all three write paths. |

### 15.2 Deploy and roll back

**Production (ECS, from branch `main`)** — `.github/workflows/rfi-prod.yml` on `main`:

```
push to main  →  self-hosted runner
              →  assume arn:aws:iam::383313560245:role/github-actions-role
              →  ./gradlew clean build -x test          (tests are SKIPPED)
              →  docker build --build-arg PROFILE=prod
              →  push to 383313560245.dkr.ecr.eu-west-2.amazonaws.com/vance-core/prod/london/01/rfi-service
                 (tags: <git-sha> and latest)
              →  aws ecs update-service
                   --cluster vance-core-prod-london-01-backend-cluster
                   --service vance-core-prod-london-01-rfi-service-svc
                   --force-new-deployment
```

**Production (EKS, from branch `main`)** — `.github/workflows/deploy-rfi-service-eks-prod-london.yml`, on `main` since #23 (`e670ae9`, 2026-08-09):

```yaml
uses: Vance-Club/shared-lib/.github/workflows/build.yaml@main
with:
  service_name: rfi-service, organization: vance-core, environment: prod,
  index: "01", aws_region: eu-west-2, language: java, java_version: "21",
  gradle_profile: prod, dockerfile_path: Dockerfile
```

**Stage (EKS Mumbai, from branch `sandbox`)** — same shared workflow with `environment: stage`, `aws_region: ap-south-1`, no `gradle_profile`.

> 🔥 **Read this before you deploy anything.** 🔄 *Updated 2026-12-21:* the branches are reconciled. `pre-prod` was merged into `main` (#23, #25), and the merge deleted nothing. `main` holds `rfi-prod.yml` (ECS) and `deploy-rfi-service-eks-prod-london.yml` (EKS), and both trigger on `push` to `main`. So one merge to `main` deploys to ECS and to EKS. The EKS workflow builds from `dockerfile_path: Dockerfile`, and `main`'s `Dockerfile` contains the Datadog agent (`-javaagent:/app/dd-java-agent.jar`). EKS images built from `main` therefore probably carry the agent too (inferred). Ask the platform team whether the ECS service is still meant to be live. See [§19.1](#191-the-branch-and-platform-split).

**Rollback**

| Scenario | Action |
|---|---|
| Bad image on ECS | Re-tag the previous SHA as `latest` in ECR, then `aws ecs update-service --force-new-deployment`. Or update the task definition to the previous image and deploy that revision. |
| Bad image on EKS | `kubectl rollout undo deployment/rfi-service -n rfi-service` |
| Service broken but callers must keep working | All callers try/catch. Reads degrade to empty, writes fail loudly. There is no need to roll back callers. |
| Nuclear option | Remove the ALB listener rule for `/rfi-service/*` and set `app.events.rfi-updates.enabled: false` in app-server. RFI functionality is then entirely offline; orders needing an RFI will stall. `docs/deployment.md:11` documents this. |

> ⚠️ **`./gradlew clean build -x test` — tests are skipped in the pipeline.** There is only one test (a Spring context load), so this changes nothing today, but the moment real tests are added the pipeline must be updated or they will never run.

### 15.3 Health, scaling and draining

**Health:** `GET https://api.vance.club/rfi-service/health` → `200 "Welcome to vance rfi-service"`. No auth. **Checks nothing** — see [§10.11](#1011-health-check). For a real check use `GET /rfi-service/actuator/health` (exposed, `show-details: always`, includes the Mongo indicator).

**Scaling:** ❓ no autoscaling configuration was found in this repo or in the observed metrics (ECS held a flat 2 tasks for 30 days). To scale manually:
```bash
# ECS
aws ecs update-service --profile vance-prod --region eu-west-2 \
  --cluster vance-core-prod-london-01-backend-cluster \
  --service vance-core-prod-london-01-rfi-service-svc --desired-count 4
# EKS
kubectl scale deployment/rfi-service -n rfi-service --replicas=4
```
At 0.25% CPU and 18% heap, this service will not need scaling for load. Scale for availability, not throughput.

**Draining:** ECS deregistration delay is 60 s (`docs/deployment.md:3.4`). The service is stateless with no consumers, so a drain only needs to let in-flight HTTP requests finish. In-flight **async** tasks (document mirroring, Lulu submission) are lost on shutdown with no shutdown hook — the executor is not gracefully drained.

### 15.4 Kill switches

There are none inside the service. The available levers, in increasing order of severity:

| Lever | Effect | Where |
|---|---|---|
| `rfi.auto-submit-tenants: []` | Disables the auto-submit / Lulu document-delivery path. Requires a redeploy — it is a static property, not a runtime flag. | `application.yaml:22-24` |
| `app.events.rfi-updates.enabled: false` in **app-server** | Stops all nine downstream handlers. Events accumulate in SQS (4-day retention). | app-server config |
| Remove the ALB listener rule for `/rfi-service/*` | Takes the service entirely offline | ALB |

### 15.5 Investigating a specific stuck RFI, end to end

You have an order id — say `UK1E4RCR6B00`. Work down this list.

**Step 1 — what does the RFI actually say?**
```bash
curl -s -H "X-Service-Token: $RFI_TOKEN" \
  "https://api.vance.club/rfi-service/admin/rfi/order/UK1E4RCR6B00" | jq
```
Gives you every RFI on the order, raw, with no expiry side effects. Look at `status`, `previous_status`, `updated_at`, `requested_items[].value.*status`, `rejection_message`, `source_tenant`, `ops_manager_user_id`.

**Step 2 — with viewable documents (for ops):**
```bash
curl -s -H "X-Service-Token: $RFI_TOKEN" \
  "https://api.vance.club/rfi-service/admin/rfi/order/UK1E4RCR6B00/presigned" | jq
```
URLs are valid for 15 minutes. A `404` here means no RFI exists for the order — that is the normal, expected response, not an error.

**Step 3 — is the order itself still open?** Ask Goblin. If the order is `COMPLETED` or `FAILED`, the RFI is irrelevant and any submit or update will be overridden.

**Step 4 — read the story from the logs.** Prod logs are **CloudWatch, `eu-west-2`, profile `vance-prod`** — not Datadog (verified: zero results). Based on the sibling log group naming in `docs/eventbus-batch-drop-incident.md:266`, the group is most likely `/ecs/vance-core/prod/london/01/rfi-service-logs`. ❓ verify.
```bash
aws logs filter-log-events --profile vance-prod --region eu-west-2 \
  --log-group-name /ecs/vance-core/prod/london/01/rfi-service-logs \
  --start-time $(( $(date -u -d '24 hours ago' +%s) * 1000 )) \
  --filter-pattern '"UK1E4RCR6B00"' \
  --query 'events[].message' --output text
```
For stage, use Quickwit instead: index `core-stage-app-logs`, query `service:rfi-service AND UK1E4RCR6B00`.

**Step 5 — did the event get published?** Look for:
```
rfi.updates event produced with id <corrId>, entity id: UK1E4RCR6B00
```
If that line is missing but `RFI status updated for order ... notifying observers` is present, the publish failed. Look for `Error in observer`.

**Step 6 — did the event get delivered?** Take the correlation id from step 5 and grep app-server's logs for it. If the RFI transition happened but no handler ran, you are looking at the eventbus batch-drop defect ([§14.3](#143-the-event-bus-batch-drop-defect)). Confirm with:
```bash
aws logs filter-log-events --profile vance-prod --region eu-west-2 \
  --log-group-name /ecs/vance-core/prod/london/01/eventbus-service-logs \
  --start-time <ms> --end-time <ms> \
  --filter-pattern '"<the rfi.updates event id>"'
```
If it appears in a `Processing batch event-id: ... containing events: ...` line more than once with different batch ids, it was retried and abandoned.

**Step 7 — re-drive.** There is no replay tool. To force a re-publish, make any state change that passes validation:
- RFI in `SUBMITTED`/`SENT_TO_PROVIDER` → issue an update with the status it should already have. `setStatus` no-ops but the save and publish still happen.
- RFI in `REQUESTED`/`REJECTED`/`RE_OPEN` → nothing safe. Do not resubmit on the customer's behalf.

### 15.6 Useful queries

**Datadog (paste into the metric explorer, `env:prod`)**

```
# Request rate by endpoint, last hour
sum:trace.servlet.request.hits{service:rfi-service,env:prod} by {resource_name}.as_count().rollup(sum, 60)

# Error rate by endpoint and status
sum:trace.servlet.request.hits.by_http_status{service:rfi-service,env:prod,!http.status_code:200} by {resource_name,http.status_code}.as_count()

# Latency percentiles per endpoint
p50:trace.servlet.request{service:rfi-service,env:prod} by {resource_name}
p99:trace.servlet.request{service:rfi-service,env:prod} by {resource_name}

# Is Goblin the problem?
p99:trace.okhttp.request{service:rfi-service,env:prod} by {resource_name}

# 🔥 Are events being published? (no monitor exists — check manually)
sum:trace.kafka.produce.hits{service:rfi-service,env:prod}.as_count().rollup(sum, 300)
sum:trace.kafka.produce.errors{service:rfi-service,env:prod}.as_count()

# MongoDB health
p99:trace.mongo.query{service:rfi-service,env:prod} by {resource_name}
sum:trace.mongo.query.errors{service:rfi-service,env:prod}.as_count()

# Instance count, both platforms
count_not_null(avg:kubernetes.cpu.usage.total{service:rfi-service,env:prod} by {pod_name})
count_not_null(avg:ecs.fargate.cpu.percent{service:rfi-service,env:prod} by {task_arn})

# Memory pressure (ECS runs at 74% of limit)
avg:jvm.heap_memory{service:rfi-service,env:prod} / avg:jvm.heap_memory_max{service:rfi-service,env:prod}
avg:ecs.fargate.mem.usage{service:rfi-service,env:prod} / avg:ecs.fargate.mem.limit{service:rfi-service,env:prod}

# Business volume today
sum:trace.spring.handler.hits{service:rfi-service,env:prod,resource_name:adminrficontroller.createrfi}.as_count().rollup(sum, 86400)
sum:trace.spring.handler.hits{service:rfi-service,env:prod,resource_name:adminrficontroller.submitrfi}.as_count().rollup(sum, 86400)
sum:trace.spring.handler.hits{service:rfi-service,env:prod,resource_name:adminrficontroller.updaterfi}.as_count().rollup(sum, 86400)
```

**CloudWatch Logs Insights (prod)**

```
# All errors in the last hour
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc | limit 100

# 🔥 Events that failed to publish
fields @timestamp, @message
| filter @message like /Error in observer/
| sort @timestamp desc

# Every state change, with the order id
fields @timestamp, @message
| filter @message like /RFI status updated for order/
| sort @timestamp desc | limit 200

# Auth failures
fields @timestamp, @message | filter @message like /Unauthorized request/

# One request, end to end
fields @timestamp, @message | filter @message like /corrId:<correlationId>/ | sort @timestamp asc

# Ops decisions rejected by validation
fields @timestamp, @message | filter @message like /RFI status update not allowed/
```

**Quickwit (stage)** — index `core-stage-app-logs`:
```
service:rfi-service AND message:"Error in observer"
service:rfi-service AND message:"RFI status updated for order"
```

**MongoDB (read-only; you are on a shared cluster — be careful)**
```javascript
db.transfer_rfi.findOne({ referenceId: "UK1E4RCR6B00" })
db.transfer_rfi.countDocuments({ status: "SUBMITTED" })
db.transfer_rfi.aggregate([{ $group: { _id: "$status", n: { $sum: 1 } } }])
db.transfer_rfi.find({ status: "SUBMITTED" }).sort({ requestedAt: 1 }).limit(20)   // oldest unreviewed
db.transfer_rfi.getIndexes()   // ⚠️ run this — see §7.4
```

### 15.7 Common operational tasks

| Task | How |
|---|---|
| Find every unreviewed RFI | `POST /admin/rfi/search {"status":"SUBMITTED","page":0,"page_size":100,"sort_key":"requestedAt","sort_value":"ASC"}` |
| Find RFIs raised in the last 24 h | add `"pending_for_hours": 24` (note: this means *within* the last 24 h, not *stuck for*) |
| Force-close an RFI | `POST /admin/rfi/{orderId}/TRANSFER/close` — sets it to `VERIFIED` and publishes |
| Re-publish an event | Issue a no-op `PUT /admin/rfi/{orderId}/TRANSFER` with the current status (only legal from `SUBMITTED`/`SENT_TO_PROVIDER`) |
| Check a token is right | `curl -i -H "X-Service-Token: $T" .../admin/rfi/NONEXISTENT/TRANSFER` → 200 with `data:null` if the token is good, 401 if not |
| Run locally | `./gradlew bootRun --args='--spring.profiles.active=local'` (needs Mongo on 27017 and Kafka on 9092) |
| Read config in prod | `aws ssm get-parameters-by-path --profile vance-prod --region eu-west-2 --path /vance-core/prod/london/01/service/configs/rfi-service --recursive` |

### 15.8 Alert-by-alert response guide

See [§13.9](#139-monitors-and-alerts) — every monitor has a plain-English "what it means" and a numbered triage list there. Summary card:

| Alert | Pages? | First thing to check |
|---|---|---|
| `[prod] rfi-service APM latency p95 > 500ms (sustained)` | **Yes** | `p99:trace.okhttp.request by {resource_name}` — it is almost always Goblin |
| `[prod] rfi-service APM error rate > 1% (min 5 errors)` | **Yes** | `trace.servlet.request.hits.by_http_status by {resource_name,http.status_code}` |
| `[prod] rfi-service traffic anomaly` | No (Slack) | Did `/health` also drop? If not, it is a caller problem, not ours |
| `[prod] rfi-service error-rate anomaly` | No (Slack) | Same as the paging error monitor, lower urgency |
| *(no alert exists)* Kafka publish failure | — | 🔥 Check `sum:trace.kafka.produce.errors` manually whenever anything else looks odd |

---

## 16. Security, privacy and compliance

### 16.1 Authentication and authorisation model

One shared static bearer-style token in the `X-Service-Token` header, compared with `String.equals`. No caller identity, no roles, no scopes, no per-endpoint permissions. Detail in [§12.1](#121-authentication-and-authorisation).

Implications you must hold in your head:

- **Any service holding the token can do anything.** email-service, which only needs to create RFIs, can also mark them `FAILED` — which triggers a customer refund.
- **`alphadesk-user-id` is an unauthenticated assertion.** The audit field `opsManagerUserId` records whoever the caller *claims* acted. It is a good-faith audit trail, not an attestation.
- **The comparison is not constant-time.** `equals` on `String` short-circuits on the first differing character. A timing attack is theoretically possible but requires network-level precision from inside the VPC; treat it as low risk, but `MessageDigest.isEqual` would cost nothing.
- **Rotating the token is a five-service coordinated change** — `docs/deployment.md:5.3` calls a mismatch "the #1 misconfiguration that causes deployment failures". There is no dual-token grace period in the code, so rotation requires either a maintenance window or a temporary code change to accept two values.

### 16.2 Secrets management

| Secret | Where it lives | How it is loaded |
|---|---|---|
| `rfi.service-token` | AWS Secrets Manager | `spring.config.import: aws-secretsmanager:...` |
| `goblin.service-token` | AWS Secrets Manager | same |
| `workflow.service-token` | AWS Secrets Manager | same |
| `non-doc-info.token` | AWS Secrets Manager | same |
| `mongo.uri` | AWS Secrets Manager | same |
| Non-secret config (URLs, topics, bucket, region) | AWS Parameter Store | `spring.config.import: aws-parameterstore:...` |

Prod paths come from the `AWS_SECRETS_MANAGER_NAME` and `AWS_CONFIGS_PATH` environment variables with **no default** (`application-prod.yml:9-11`) — so a missing env var fails startup, which is the right behaviour. Stage and dev default to `vance-core/{env}/mumbai/01/service/secrets/rfi-service` and `/vance-core/{env}/mumbai/01/service/configs/rfi-service`.

The naming convention: a YAML placeholder with a leading dot (`${.GOBLIN_SERVICE_URL}`) resolves from Parameter Store; without a dot (`${goblin.service-token}`) from Secrets Manager.

No secret is in the repo. `application-local.yml` uses the literal `local-dev-token`, which is correct for local development.

### 16.3 🔥 Secrets and PII in logs

This is the most significant security finding in this document.

**`LoggingOkHttpInterceptor` (from java-commons, registered at `config/OkHttpDi.java:26`) logs complete outbound HTTP requests and responses at INFO — headers and bodies.** Verified against real stage logs:

```
===== HTTP Request: URI=https://.../goblin-service/admin/order/unified/query/single Method=POST
Headers=Accept: application/json
x-req-id: ec86fef0f34f4680b759777fb2ef29e4
Content-Type: application/json
x-admin-token: <REDACTED-36-CHAR-TOKEN>        <-- SERVICE CREDENTIAL, CLEARTEXT
```

```
===== HTTP Response Body: {"id":159287,"beneficiary_id":"bbbbbbbbccccddddeeeeffff00001111",
"order_id":"UK1E4RCR6B00","amount":2000,"currency_from":"GBP","currency_to":"INR",
"transfer_rate":128.5,"send_amount":2000.0,"receive_amount":257000.0,
"payment_purpose":"FAMILY_SUPPORT","payment_acquirer":"TRUELAYER","fulfillment_provider":"FALCON",
"user_id":"11111111-2222-4333-8444-555555555555","country_code":"GB", ...}
```

Two distinct problems:

1. **Credentials in logs.** Goblin's `x-admin-token` is written in cleartext on every order lookup — 16,362 times in 30 days. Anyone with log read access has Goblin admin credentials. The same interceptor is on the workflow and NonDocInfo clients, so their tokens are logged too.
2. **PII and transaction data in logs.** Every order lookup logs the full Goblin response: user id, beneficiary id, amount, currency pair, rate, payment purpose, country. Combined across a log index this is a complete transaction history keyed by user id.

**Remediation is in java-commons, not here** — the interceptor needs a header redaction list and body-logging suppression, or the client must be constructed without it. Until then, treat the log indexes as credential stores and restrict access accordingly. This is worth raising as a security ticket today.

### 16.4 PII inventory

| Where | Field | Classification | Protection |
|---|---|---|---|
| `transfer_rfi.userId` | Internal user id (UUID) | Pseudonymous identifier | None beyond DB access control |
| `transfer_rfi.requestedItems[].referenceId` | user / beneficiary / account id | Pseudonymous identifier | None |
| `transfer_rfi.requestedItems[].value.front_value` / `back_value` | **S3 key of a passport, bank statement, salary slip, birth or marriage certificate** | **Sensitive PII — identity and financial documents** | The key is stored; the file is in a private S3 bucket. Access is via 15-minute presigned URLs. |
| `transfer_rfi.requestedItems[].value.value` (TEXT) | Profession, relationship to recipient, purpose of transfer | Personal data | None |
| `transfer_rfi.requestedItems[].value.account_holder_name` | Full name | **PII** | None |
| `transfer_rfi.requestedItems[].value.iban` | **Bank account number** | **Financial PII** | None — plaintext in Mongo |
| `transfer_rfi.opsManagerUserId` | Staff identifier | Internal | None |
| `transfer_rfi.rejectionMessage` / per-item rejection reasons | Free text written by ops — **may contain anything** | Potentially sensitive | None |
| Logs | Full Goblin order payloads + service tokens | **PII + credentials** | ⚠️ **None** — see §16.3 |

**Nothing in this service is encrypted at the field level.** IBANs and account-holder names are stored as plain strings.

### 16.5 Encryption

| Layer | State |
|---|---|
| In transit, inbound | HTTPS terminated at the ALB. ALB→container is plain HTTP on port 8080 inside the VPC. |
| In transit, outbound | Stage evidence shows `https://` for Goblin. ❓ Prod scheme is a Parameter Store value; `docs/deployment.md:5.1` suggests `http://<internal>` for service URLs. **Verify whether internal service-to-service traffic is TLS.** |
| MongoDB connection | ❓ depends on the `mongo.uri` in Secrets Manager. A `mongodb+srv://` URI implies TLS; a plain `mongodb://` may not. Verify. |
| Kafka | ❓ no SASL/SSL configuration appears in `application.yaml`. `docs/deployment.md:10.3` asks "Check if Kafka requires SASL/SSL" as an open item. |
| At rest, MongoDB | ❓ cluster-level; not determinable here |
| At rest, S3 | ❓ bucket-level; not determinable here |

Every row marked ❓ is in [§21](#21-open-questions--needs-verification).

### 16.6 Data retention and deletion

**There is no deletion path anywhere in this service.** No `DELETE` endpoint, no TTL index, no archive job, no repository delete method. RFI documents — including IBANs, account holder names and pointers to passport scans — are retained indefinitely.

> 🔥 **This is a GDPR exposure that has not been designed for.** A subject-access request or a right-to-erasure request covering a user's RFI data has no supported mechanism. Under UK/EU GDPR, personal data must not be kept longer than necessary and erasure requests must be actionable. There is no documented retention policy, no lawful-basis note, and no deletion tooling. **Raise this with whoever owns data protection.** The likely answer is that a longer retention period is justified by AML/KYC record-keeping obligations (typically five years after the end of the business relationship) — but that justification needs to be written down and a deletion path built for data that falls outside it.

### 16.7 Audit logging

Two mechanisms:

1. **`rfi.audit_trail` Kafka event** on every status change, carrying the full RFI. ❓ Nothing in this repo says who consumes it or where it is stored. It is also missing the correlation id ([§9](#9-async-surface-queues-events-schedulers)), so records cannot be joined back to the request that caused them.
2. **`opsManagerUserId` on the entity** — who last acted. It is overwritten on each update, so only the most recent actor is retained; the history exists only in the audit event stream.

Application logs carry `[corrId:...]` and `[user:...]` on every line, which is a usable audit trail for as long as the log retention allows.

### 16.8 Regulatory constraints

- This service sits directly on the AML/KYC evidence path. The documents it points at are the evidence a regulator would want to see for a flagged transaction.
- `opsManagerUserId` is the attribution for a compliance decision. It is unauthenticated ([§16.1](#161-authentication-and-authorisation-model)) — worth knowing if someone asks "who approved this".
- The `FAILED` transition triggers a customer refund. It is reachable by any holder of the shared token, with no second approval and no rate limit.

### 16.9 Rules a contributor must not break

1. **Never log a token, a header dump, or a full downstream response body.** The existing violation ([§16.3](#163--secrets-and-pii-in-logs)) is a bug, not a precedent.
2. **Never return a raw S3 key to a client that should get a presigned URL.** The presign fallback at `RfiPresignService.java:104` already violates this on error — do not add more.
3. **Never add a `DELETE` endpoint without a retention and audit design.**
4. **Never widen the auth model without adding per-caller identity.** If you need to restrict one caller, you need caller identity first — a second shared token is not a solution.
5. **Never store an unhashed document, image, or file body in MongoDB.** This service handles keys, never bytes, on the write path. The Lulu read path is the single exception and it holds bytes only transiently in memory.
6. **Never add a field containing PII without adding it to the inventory in [§16.4](#164-pii-inventory).**
7. **Never disable `@Valid` on a request body** to make a caller's malformed payload work.

---

## 17. Environments, config and deployment

### 17.1 Environments

| Environment | Profile | Region | Platform | Branch | Config path | Secrets path |
|---|---|---|---|---|---|---|
| Local | `local` | — | laptop | any | hardcoded in `application-local.yml` | hardcoded |
| Dev | `dev` | ap-south-1 (Mumbai) | ❓ unknown | ❓ no workflow in this repo | `/vance-core/dev/mumbai/01/service/configs/rfi-service` | `vance-core/dev/mumbai/01/service/secrets/rfi-service` |
| Stage | `stg` | ap-south-1 (Mumbai) | EKS (`vance-core-stage-mumbai-01-application-cluster`), Odigos/OTel | `sandbox` | `/vance-core/stage/mumbai/01/service/configs/rfi-service` | `vance-core/stage/mumbai/01/service/secrets/rfi-service` |
| **Prod** | `prod` | **eu-west-2 (London)** | **ECS Fargate + EKS, both live** | `main` | from `AWS_CONFIGS_PATH` (no default) | from `AWS_SECRETS_MANAGER_NAME` (no default) |

**Differences that matter**

| Aspect | local | dev | stg | prod |
|---|---|---|---|---|
| Tomcat threads | default (200 max / 10 spare) | default | default | **200 max / 50 min-spare** (`application-prod.yml:1-5`) |
| Config source | file | Parameter Store + Secrets Manager | Parameter Store + Secrets Manager | Parameter Store + Secrets Manager, **no defaults** |
| `lulu-fulfillment` URL | not configured | **not configured** (absent from `application-dev.yml`) | Parameter Store | Parameter Store, falling back to `http://localhost:8084/lulu-fulfillment` ⚠️ |
| Mongo database | `vance` | from `.MONGO_DB_NAME` | from `.MONGO_DB_NAME` | `appserver` (observed) |
| Kafka topic | `vance-events` | from `.EVENT_TOPIC` | from `.EVENT_TOPIC` | `prod-events-default` (observed) |
| S3 bucket | `vance-documents-dev` | from `.S3_DOCUMENT_BUCKET` | from `.S3_DOCUMENT_BUCKET` | from Parameter Store |
| Tracing | none | ❓ | OTel via Odigos | DD agent (ECS) + OTel (EKS) |

> ⚠️ **Gotcha: `services.lulu-fulfillment` is missing entirely from `application-dev.yml`.** The `ServiceUrlProperties.luluFulfillment` field will be null, so `LuluFulfillmentClient`'s constructor stores a null config and any call NPEs. In dev, the Lulu path is broken by configuration. In prod it falls back to `localhost:8084` if the Parameter Store value is absent (`application-prod.yml:33`) — which would silently fail rather than error at startup.

> ⚠️ **Gotcha: `docs/deployment.md` documents entirely different config paths** (`/secret/rfi-service/{env}` and `/config/rfi-service/{env}`) from what the code actually uses (`vance-core/{env}/mumbai/01/service/{secrets,configs}/rfi-service`). The code is right; the doc predates a platform-wide path convention change.

### 17.2 Full configuration reference

Every property, its meaning, its default, and what changing it does.

**Server and framework**

| Property | Env var | Default | Meaning | Blast radius of changing it |
|---|---|---|---|---|
| `server.port` | — | `8080` | Listen port | Must match the ALB target group and container port |
| `server.servlet.context-path` | — | `/rfi-service` | URL prefix | **Breaks every caller and the ALB rule** |
| `server.tomcat.threads.max` | — | 200 (prod only) | Max request threads | Too low → queueing under a Goblin stall; too high → memory |
| `server.tomcat.threads.min-spare` | — | 50 (prod only) | Warm threads | Cold-start latency only |
| `spring.jackson.property-naming-strategy` | — | `SNAKE_CASE` | JSON field naming | **Breaks every caller** |
| `spring.jackson.mapper.accept-case-insensitive-enums` | — | `true` | `"transfer"` parses as `TRANSFER` in bodies | Tightening it would break lenient callers |
| `spring.jackson.default-property-inclusion` | — | `non_null` | Nulls omitted from responses | Callers relying on absent-vs-null |

**Data**

| Property | Env var | Default | Meaning | Blast radius |
|---|---|---|---|---|
| `spring.data.mongodb.uri` | `MONGO_URI` / `mongo.uri` | `mongodb://localhost:27017` | Connection string | **Total outage if wrong.** Shared with app-server. |
| `spring.data.mongodb.database` | `MONGO_DB_NAME` | `vance` (prod: `appserver`) | Database name | **Points at an empty collection if wrong** — reads return nothing, writes create a shadow dataset |

**Security**

| Property | Env var | Default | Meaning | Blast radius |
|---|---|---|---|---|
| `rfi.security.service-token` | `RFI_SERVICE_TOKEN` / `rfi.service-token` | `local-dev-token` | The one shared password | **All five callers get 401.** Must be changed in six places simultaneously. |
| `rfi.auto-submit-tenants` | — | `[lulu-fulfillment]` | Tenants whose fully-auto-populated RFIs jump to `SENT_TO_PROVIDER` and ship documents | Adding a tenant makes that tenant's RFIs bypass ops review entirely. **Treat as a high-risk change.** |

**Service URLs and tokens**

| Property | Env var | Default | Blast radius |
|---|---|---|---|
| `services.goblin.url` | `GOBLIN_SERVICE_URL` | `http://localhost:8081/goblin-service` | **Create/re-open/submit/update all 500** |
| `services.goblin.token` | `GOBLIN_SERVICE_TOKEN` | `local-dev-token` | Same — Goblin returns 401, client rethrows |
| `services.workflow.url` | `WORKFLOW_SERVICE_URL` | `http://localhost:8082/workflow-service` | Silent: no auto-population, no doc mirroring, no workflow reset |
| `services.workflow.token` | `WORKFLOW_SERVICE_TOKEN` | `local-dev-token` | Same |
| `services.non-doc-info.url` | `NON_DOC_INFO_URL` | `http://localhost:5000` | Silent: no text auto-population or persistence |
| `services.non-doc-info.token` | `NON_DOC_INFO_TOKEN` | `local-dev-token` | Same |
| `services.lulu-fulfillment.url` | `LULU_FULFILLMENT_SERVICE_URL` | `http://localhost:8084/lulu-fulfillment` | Lulu documents silently undelivered (a Slack alert fires) |

**HTTP client tuning** — `clients.okhttp.default-config` plus per-client overrides in `clients.okhttp.client-config-map` for `goblin`, `workflow`, `app-server`, `lulu-fulfillment`.

| Property | default | goblin | workflow | app-server | lulu-fulfillment | Blast radius |
|---|---|---|---|---|---|---|
| `connect-timeout-seconds` | 10 | 10 | 10 | 10 | 10 | |
| `read-timeout-seconds` | 15 | **35** | **35** | 30 | 30 | Raising the Goblin value increases thread-hold time |
| `write-timeout-seconds` | 30 | 10 | 10 | 10 | 30 | |
| `call-timeout-seconds` | 50 | **50** | 50 | 50 | 60 | **This is the real ceiling.** 50 s on Goblin is the mechanism behind the 35 s max latency. Lowering it to ~5 s would bound the blast radius of a Goblin stall. |
| `max-idle-connections` | 50 | 500 | 500 | 500 | 50 | |
| `keep-alive-duration-minutes` | 5 | 1 | 1 | 1 | 1 | |
| `retry-attempts` | **0** | **0** | **0** | **0** | **0** | ⚠️ No retries anywhere. Raising this is a behaviour change with idempotency implications — `POST /admin/rfi` is not idempotent. |
| `retry-on-connection-failure` | true | true | true | true | true | OkHttp connection-level only |

**AWS S3**

| Property | Env var | Default | Blast radius |
|---|---|---|---|
| `aws.s3.region` | `AWS_REGION` | `ap-south-1` | Presigned URLs point at the wrong region → 403 |
| `aws.s3.document-bucket` | `S3_DOCUMENT_BUCKET` | `vance-documents-dev` | **Presigned URLs point at the wrong bucket → 403 for ops on every document** |
| `aws.s3.presign-duration-minutes` | `S3_PRESIGN_DURATION_MINUTES` | `15` | Longer = wider exposure window for a leaked URL; shorter = ops links expire mid-review |

**Event bus**

| Property | Env var | Default | Blast radius |
|---|---|---|---|
| `events.producer.default-event-topic` | `EVENT_TOPIC` | `vance-events` (prod: `prod-events-default`) | **Wrong topic = no downstream effects, silently** |
| `events.producer.slack-event-topic` | `SLACK_EVENTBUS_TOPIC` | `vance-slack-events` | No Slack alerts |
| `events.producer.producer-config.bootstrap-servers` | `KAFKA_BOOTSTRAP_SERVERS` | `localhost:9092` | Same — silent loss of all downstream effects |

**Slack**

| Property | Env var | Default | Blast radius |
|---|---|---|---|
| `slack.rfi-alerts-channel-id` | `SLACK_RFI_ALERTS_CHANNEL_ID` | *(empty)* | Alerts published with an empty channel id — probably dropped by the notification service |

**RFI mappings** (`rfi-mappings.txn-monitoring.*`, `application.yaml:125-137`) — bound to `RFIMappingsConfig` for three compliance tags. ⚠️ **No bean injects `RFIMappingsConfig`.** This whole configuration block is dead: it is parsed on startup and never read. See [§19.7](#197-dead-configuration-and-dead-code).

**Actuator**

| Property | Default | Notes |
|---|---|---|
| `management.endpoints.web.exposure.include` | `health,info,metrics,prometheus` | ⚠️ All unauthenticated — the auth filter skips `/actuator` |
| `management.endpoint.health.show-details` | `always` | ⚠️ Exposes dependency status (Mongo host, etc.) to anyone who can reach the port |

> 🔥 **`/actuator/*` is completely unauthenticated** — `ApiTokenAuthFilter.shouldNotFilter` returns true for any URI containing `/actuator` (`:57-60`) and `SecurityConfig` permits it (`:30`). With `show-details: always`, `/rfi-service/actuator/health` discloses infrastructure detail, `/actuator/metrics` discloses operational detail, and `/actuator/prometheus` discloses the full metric set. This is only reachable inside the VPC, but it should be either token-gated or restricted to the scrape source.

### 17.3 CI/CD pipeline

```mermaid
flowchart TD
    subgraph branches["Branches"]
        PP["pre-prod (origin/HEAD)<br/>31cf6b4, 2026-10-09<br/>1 commit ahead of main (service manifest)<br/>MISSING: Dockerfile"]
        SB["sandbox<br/>16a11b9, 2026-12-07"]
        MN["main<br/>b08f8db, 2026-08-18<br/>has: ECS workflow, Dockerfile,<br/>EKS workflows, micrometer"]
    end

    PP -->|"PR (1 commit ahead)"| MN
    SB -->|"push"| STG["deploy-rfi-service-eks-stage-mumbai.yml<br/>shared-lib build.yaml@main<br/>environment: stage, ap-south-1"]
    MN -->|"push"| PRODECS["rfi-prod.yml (on main)<br/>gradlew clean build -x test<br/>docker build --build-arg PROFILE=prod<br/>ECR: .../vance-core/prod/london/01/rfi-service<br/>aws ecs update-service --force-new-deployment"]
    MN -->|"push"| PRODEKS["deploy-rfi-service-eks-prod-london.yml<br/>shared-lib build.yaml@main<br/>environment: prod, eu-west-2, gradle_profile: prod"]

    STG --> EKSSTG["EKS vance-core-stage-mumbai-01<br/>namespace rfi-service"]
    PRODECS --> ECSPROD["ECS vance-core-prod-london-01-backend-cluster<br/>service ...-rfi-service-svc, 2 tasks"]
    PRODEKS --> EKSPROD["EKS vance-core-prod-london-01-application-cluster<br/>1-2 pods"]

```

*Figure 17.1 — The pipeline at `main` @ `b08f8db` (updated 2026-12-21). One push to `main` triggers both prod pipelines: ECS and EKS.*

**Release cadence:** from git history, roughly one merge to `main` per week during Milestone 1 (to 2026-05-21), then two release merges: #23 on 2026-08-09 and #25 on 2026-08-18. As of 2026-12-21, `main` has not moved since 2026-08-18, and `pre-prod` last moved on 2026-10-09 (`31cf6b4`). `pre-prod` is `origin/HEAD` — the repository default branch — which means PRs target `pre-prod` by default while prod deploys from `main`.

**Migration ordering rules:** there are no database migrations. The only ordering constraint is the cross-service one in `docs/deployment.md:2` — rfi-service must deploy before its callers, and app-server second because it owns the event handlers. That mattered for the original cut-over; for routine releases it does not.

### 17.4 The Dockerfile (from `main`)

```dockerfile
FROM eclipse-temurin:21-jdk
ARG JAR_FILE
ARG PROFILE
ENV profile=$PROFILE
COPY ${JAR_FILE} /app.jar
ADD https://github.com/DataDog/dd-trace-java/releases/download/v1.56.1/dd-java-agent-1.56.1.jar /app/dd-java-agent.jar
ENV DD_SERVICE="rfi-service"
ENV DD_VERSION="latest"
ENV DD_AGENT_HOST="localhost"
ENV DD_LOGS_INJECTION="true"
ENV DD_PROFILING_ENABLED="true"           # plus 10 more profiling flags
ENV JAVA_TOOL_OPTIONS="-Xms512m -Xmx1536m -XX:+UseG1GC -XX:MaxGCPauseMillis=100 \
    -XX:+UseStringDeduplication -XX:+UseContainerSupport \
    -Dlogging.level.root=info -javaagent:/app/dd-java-agent.jar"
ENTRYPOINT ["sh", "-c", "java -jar /app.jar --spring.profiles.active=${profile}"]
```

Observations:

- `-Xmx1536m` in a 2 GiB ECS task — the memory-headroom problem from [§13.6](#136-runtime-and-infrastructure-profile).
- `eclipse-temurin:21-jdk`, not `-jre`. A full JDK image is larger and has more surface area than needed at runtime.
- `DD_VERSION="latest"` — deploys are invisible in Datadog ([§12.5](#125-tracing)).
- Full Datadog profiling enabled (CPU, wallclock, allocation, heap). Useful, but it has a cost in both overhead and Datadog spend.
- `ADD` from a GitHub release URL at build time — the build depends on GitHub being reachable, and the agent version is pinned only by URL.
- No `HEALTHCHECK`, no non-root `USER`.

---

## 18. Testing

### What's happening (plain English)

There is one test. It starts the Spring application context and asserts nothing. That is the entire automated test suite for a service that sits on the critical path of customers' money.

Verification is done manually instead, against a real environment, using an 18-case checklist in `docs/test.md`.

### How it works in code

```java
// src/test/java/tech/vance/rfi_service/RfiServiceApplicationTests.java
@SpringBootTest
class RfiServiceApplicationTests {
  @Test void contextLoads() {}
}
```

That is the whole file. Note that even this test will fail without a reachable MongoDB and the AWS config sources, because `@SpringBootTest` loads the full context — which is probably why the pipeline runs `./gradlew clean build -x test`.

**Test dependencies available but unused:** `spring-boot-starter-test` (JUnit 5, Mockito, AssertJ) and `spring-security-test` (`build.gradle:74-76`). No Testcontainers, no embedded Mongo, no WireMock.

**How to run what exists:**
```bash
./gradlew test          # runs the one test; needs Mongo on localhost:27017
./gradlew clean build   # compiles + runs tests
./gradlew clean build -x test   # what CI actually does
```

**How to run the service locally:**
```bash
# Dependencies
docker run -d -p 27017:27017 --name mongo mongo:7
docker run -d -p 9092:9092 --name kafka apache/kafka:latest   # or your preferred image

# Run
./gradlew bootRun --args='--spring.profiles.active=local'

# Smoke test
curl localhost:8080/rfi-service/health
curl -H 'X-Service-Token: local-dev-token' localhost:8080/rfi-service/admin/rfi/TEST_ORDER/TRANSFER
```

Goblin, workflow-service and NonDocInfo default to `localhost:8081/8082/5000` and will not be there. Consequences locally: **create and re-open will fail with a 500** (Goblin rethrows); reads and close work fine; submit and update fail on the same unguarded Goblin call. There are no stubs and no docker-compose in this repo. To do meaningful local work on the write paths you need to stand up a stub on 8081 that answers `POST /goblin-service/admin/order/unified/query/single` with an `OrderInfo` JSON body.

You also need GitHub Packages credentials for `tech.vance.commons:*` (`build.gradle:28-34`): set `PACKAGES_USER` / `PACKAGES_TOKEN`, or `gpr.user` / `gpr.key` in `~/.gradle/gradle.properties`.

### Manual verification: `docs/test.md`

Eighteen numbered cases with full curl commands, designed to be run against a real deployed environment:

| # | Case | # | Case |
|---|---|---|---|
| 1 | Health check | 10 | Close RFI |
| 2 | Auth: missing / wrong / valid token | 11 | Close RFI — LULU_REFUND (no-op) |
| 3 | Create RFI (TRANSFER, TRM_VIOLATED) | 12 | Update — Fail |
| 4 | Get RFI | 13 | Update — Send to provider |
| 5 | Get active RFIs for order | 14 | Idempotent create (duplicate → 409) |
| 6 | Get active RFIs — none exist | 15 | Bulk sync expired |
| 7 | Submit RFI | 16 | Event flow end-to-end |
| 8 | Update — Verify | 17 | Per-caller verification (app-server, workflow, alphadesk, email) |
| 9 | Create + reject + re-open flow | 18 | Negative cases (unknown order, unknown RFI, invalid transition) |

This is a good checklist and it covers the important paths. Its weakness is that it requires a real environment, real orders in the right state, and a human.

### What is well covered and what is not

| Area | Automated | Manual (`docs/test.md`) | Risk if it breaks |
|---|---|---|---|
| Spring context loads | ✅ | — | Low |
| Auth filter | ❌ | ✅ | High — a bug here is a 401 storm or an open door |
| Create validation and 409 | ❌ | ✅ | High |
| **Auto-population** (`populateExistingDetails`, ~250 lines, the most complex logic in the service) | ❌ | ❌ | **Very high — completely untested** |
| **Item merge on submit** (where the `:436` bug lives) | ❌ | partial | **Very high — the bug would have been caught by one unit test** |
| Item update / rejection | ❌ | ✅ | High |
| State-transition guards | ❌ | ✅ (case 18) | High |
| Strategy routing | ❌ | ✅ | Medium |
| Event publishing | ❌ | ✅ (case 16) | **Very high — silent failure mode** |
| Presigning | ❌ | ❌ | Medium |
| Search | ❌ | ❌ | Low |
| Lulu / DigiNine submission | ❌ | ❌ | Medium — and it may not work at all in prod ([§10.10](#1010-sub-flow-lulu--diginine-document-delivery)) |
| Legacy `_class` mapping | ❌ | ❌ | **High — a rename silently breaks reads of old documents** |
| Concurrency | ❌ | ❌ | Low today |

### How to test a change to each major flow

| Change to… | Test it by |
|---|---|
| `TransferRFIValidator` | Pure unit test — it has two dependencies (`GoblinServiceClient`, `TransferRFIRepo`), both trivially mockable. **This is the easiest high-value test to add and there is no excuse for its absence.** |
| `TransferRFIMapper` auto-population | Unit test with mocked `WorkflowServiceClient` and `NonDocInfoClient`. Assert on `allInputsSubmitted` and on the mutated items. |
| `TransferRFIMapper` submit/update merge | Pure unit test — no dependencies at all for `submitRequestedItem` / `updateRequestedItem`. Start here; write the case that fails on line 436. |
| Strategy flow | `@SpringBootTest` with `@MockBean` for the four clients and the repo, or plain constructor-injected unit tests. |
| Controller / serialisation | `@WebMvcTest` with `@MockBean RFIService`, plus `spring-security-test` for the filter. |
| Repository queries | Testcontainers MongoDB. Would also let you assert the actual index shape ([§7.4](#74-indexes-keys-and-constraints)). |
| Event payload | Unit-test the observers with a mocked `EventbusProducer`; assert the event name, id, entityId, entityType and the deserialised payload. |
| End to end | `docs/test.md` against stage. |

**Suggested first three tests, in priority order:**
1. `TransferRFIMapper.submitDocumentItem` — front-only, back-only, both, and neither. Case two currently fails.
2. `TransferRFIValidator` — every guard, every status, both types.
3. `RFIEventBusProducerObserver` — asserts the event id equals the MDC correlation id and the payload round-trips.

---

## 19. Known issues, tech debt and gotchas

The honest list. Ordered roughly by how likely each is to hurt you.

### 19.1 The branch and platform split

🔥 **The highest-priority operational issue.** 🔄 *Updated 2026-12-21:* the branch split is resolved. `c12b34d` is merged into `main` (#23 on 2026-08-09, #25 on 2026-08-18), and the merge deleted nothing. These facts are still true: production runs on ECS Fargate *and* EKS. `pre-prod` has no `Dockerfile`, so a build from `pre-prod` fails. The local `origin/HEAD` points to `pre-prod`, but that ref is set at clone time, so confirm the default branch on GitHub. (The first edition compared against a stale local `main` at `2b22df5`. `origin/main` was already at `b08f8db` on 2026-08-18.)

The risk now: `rfi-prod.yml` (ECS) and `deploy-rfi-service-eks-prod-london.yml` (EKS) both trigger on `push` to `main`, so one merge starts two prod deploys. **Decide whether ECS prod is still meant to be live, and remove the pipeline that is not.**

### 19.2 Expiry is switched off and nobody may realise

⚠️ `TransferRFIStrategy.getRFIExpiresAfterHours()` returns `null` with the comment `// TODO -> TEMP FIX FOR HDFC RE-ROUTING, DISCUSS WITH @PRAVEEN LATER` (`:286-289`). `LuluRefundRFIStrategy` inherits the same `null`. So **no RFI created by current code ever gets an `expiresAt`**, which means:

- The `EXPIRED` state is unreachable for new records.
- `checkAndExpireRFI` and `bulkCheckAndExpireRFIs` are dead paths.
- `POST /admin/rfi/sync/bulk` has nothing to do (and was called 0 times in 30 days).
- An RFI a customer ignores stays `REQUESTED` forever, holding their order indefinitely.

This is a "temporary fix" of unknown age. **Find out from Praveen whether it should still be off.** If expiry is re-enabled, note the two latent inconsistencies below first.

### 19.3 The back-document bug

🔥 `TransferRFIMapper.java:436` tests `submittedValue.getFrontValue()` where it must test `getBackValue()`:

```java
if (submittedValue.getFrontValue() != null) {   // :431 — correct, for the front
  itemValue.setFrontValue(submittedValue.getFrontValue());
  itemValue.setFrontStatus(RFIStatus.SUBMITTED);
}
if (submittedValue.getFrontValue() != null) {   // :436 — WRONG, should be getBackValue()
  itemValue.setBackValue(submittedValue.getBackValue());
  itemValue.setBackStatus(RFIStatus.SUBMITTED);
}
```

Effects: a back-only resubmission after a partial rejection is silently dropped; and a front-only submission nulls out any previously stored back value while marking it `SUBMITTED`. Independently recorded in `docs/eventbus-batch-drop-incident.md:316-317`. **A three-line unit test would have caught this. Fix it and add the test.**

### 19.4 The presigned-endpoint 404 flood

⚠️ `GET /admin/rfi/order/{orderId}/presigned` returns `404 RFI_NOT_FOUND` **2,804 times in 30 days — an 8.1% error rate**, and that is 97% of all handler errors in the service. Its sibling `GET /admin/rfi/{orderId}/{rfiType}` returns `200` with `data: null` in the same situation. Either fix the caller to use `/admin/rfi/order/{orderId}` (which returns `[]`), or make this endpoint consistent with its sibling. Until then the anomaly monitor is baselined against a permanent 8% error floor on that route.

### 19.5 The health check checks nothing

🔥 `GET /rfi-service/health` returns a hardcoded string. It does not touch MongoDB or anything else. If Mongo dies, every business endpoint 500s while the ALB keeps every target in rotation and no health alarm fires. `/rfi-service/actuator/health` is already exposed with `show-details: always` and includes a Mongo indicator. **Point the ALB target group at it.** Cheapest reliability win available.

### 19.6 Re-open with no new items on an open RFI force-submits it

⚠️ In `AbstractRFIStrategy.reOpenRFIAgainstTransfer`, the special-case branch at `:113-117` only catches the case where the existing status is `VERIFIED` or `SENT_TO_PROVIDER`. If the RFI is currently `REQUESTED`, `REJECTED`, `RE_OPEN` or `SUBMITTED` and the re-open asks for nothing new, execution falls through to the normal path with an **empty** item list. `populateExistingDetails` is called with an empty list, `AtomicBoolean allInputsSubmitted` starts `true` and nothing sets it false, so `allInputsSubmitted` is vacuously `true` and the RFI is flipped to `SUBMITTED` (`:125-127`) with nothing actually submitted. An RFI genuinely waiting on the customer is pushed into the ops queue with empty items.

Volume is tiny (9 re-opens in 30 days), but this is a correctness bug. Extend the guard at `:113-115` to cover all statuses, or short-circuit when the de-duplicated item set is empty.

### 19.7 Dead configuration and dead code

| Thing | Where | Status |
|---|---|---|
| `rfi-mappings.txn-monitoring.*` (13 lines of YAML) | `application.yaml:125-137`, `config/RFIMappingsConfig.java` | Bound to a bean **nothing injects**. Never read. |
| `RFIService.getRFIsForUser(type, userId)` | `RFIServiceImpl.java:68-73` | Implemented, **no caller** — the endpoint it served no longer exists |
| `S3DocumentService.getBase64FromS3` | `:26-29` | No caller |
| `TransferRFIMapper.groupRequestedRFIItems` | `:607-636` | No caller |
| `TransferRFIMapper.getReferenceId(item)` (one-arg overload) | `:638-646` | No caller |
| `RFIRequestReason.MANUAL_REQUEST` | enum | Never set by any code path (`README.md:64` confirms) |
| `RFIRequestedFor.uiText`, `RFIRequestedInfoType.uiText`, `SubDocumentsEnum.getUiText()` | enums | Never serialised; hardcoded English waiting to leak into an API |
| AWS SQS SDK | `build.gradle:54` | On the classpath, no consumer exists |
| `StartupConfig` / `StartupManager` | `config/StartupConfig.java` | Manages an empty list — no `Startable` or `Stoppable` bean exists |
| `analyticsRequiredForEvent` flag | `RFIStatusChangeObserver` interface | Passed by every caller, **read by neither observer** |

### 19.8 Documentation that contradicts the code

| Document | Claim | Reality |
|---|---|---|
| `CLAUDE.md` | `InternalRFIController.java` exists with 3 endpoints | It does not exist; everything is in `AdminRFIController` |
| `CLAUDE.md` | `GET /admin/rfi/user/{userId}/{rfiType}` | Does not exist |
| `CLAUDE.md` | app-server's `rfi-updates` SQS consumer is `enabled: false` | It is live in prod on two deployments (`docs/eventbus-batch-drop-incident.md:319-321`) |
| `CLAUDE.md` | Deployment is "AWS ECS Fargate" | Both ECS and EKS, concurrently |
| `CLAUDE.md` | CI/CD: `master` deploys prod | The branch is `main`; there is no `master` |
| `README.md` §10 | Publishes `rfi.created`, `rfi.verified`, `rfi.failed`, … | Publishes exactly one name: `rfi.updates` |
| `README.md` §4, §5, §6 | `LLM_APPROVED` status, OCR flow, rule engine | None of it exists |
| `README.md` §9 | Fields `ocrRequestId`, `ocrVerificationStatus`, `llmApprovedAt`, … | Not in the entity |
| `README.md` §9 | `requestedFor` includes `PAYOR` | The enum has `USER`, not `PAYOR` |
| `README.md` §10 | Two consumed events (`ocr.rfi.completion.v1`, `order.completed`) | No consumers exist |
| `docs/files.md` | `config/SqsConfig.java`, `event/OrderLifecycleEventConsumer.java`, `controller/InternalRFIController.java` | None exist |
| `docs/deployment.md` §3.2, §5 | ECS task definition, secret paths `/secret/rfi-service/{env}`, config `/config/rfi-service/{env}` | Real paths are `vance-core/{env}/mumbai/01/service/{secrets,configs}/rfi-service`; prod is also on EKS |
| `docs/deployment.md` §3.2 | Prod JVM heap `-Xmx1024m` | The `Dockerfile` says `-Xmx1536m`, and Datadog confirms 1.5 GiB |
| `docs/deployment.md` §3.6 | Log groups `/ecs/rfi-service-prod` | Sibling services use `/ecs/vance-core/prod/london/01/<service>-logs` |

`docs/rfi-api-guide.md` and `docs/test.md` are accurate. `docs/eventbus-batch-drop-incident.md` is accurate and important.

### 19.9 The smaller footguns

- **`rejectionMessage` is not cleared on resubmit** ([§11.1](#111-transfer-rfi-lifecycle)). A `SUBMITTED` RFI still carries the previous round's rejection text. Per-item rejection reasons likewise.
- **`back_status` is `REQUESTED` forever on single-sided documents** ([§7.3](#73-nested-schema-requesteditems)).
- **Enum case sensitivity differs between path variables (strict) and body fields (lenient)** ([§12.2](#122-validation)).
- **`pending_for_hours` selects the newest RFIs, not the oldest** ([§10.8](#108-search)) — the name says the opposite of what it does.
- **Search regex is unanchored and unindexed, and `page_size` is uncapped** ([§10.8](#108-search)).
- **`POST /admin/rfi/sync/bulk` has no `@Valid` and no batch cap**; a null `rfi_ids` is a 500 ([§10.9](#109-bulk-expire)).
- **The single-expiry path does not notify Goblin but the bulk path does** ([§10.6](#106-read-paths)).
- **`isInputRequired()` excludes `RE_OPEN` but `isRequestedFromUser()` includes it** ([§7.5](#75-enum-reference)) — a `RE_OPEN` RFI can be submitted but never expired.
- **The observer notification precedes the save in `moveExistingRFIToSubmittedState`** ([§10.2](#102-re-open-rfi)) — the only place in the codebase where that ordering is inverted.
- **A same-status update still saves and publishes**, generating a duplicate downstream action ([§11.1](#111-transfer-rfi-lifecycle)).
- **Goblin can silently override an ops decision to `FAILED`** with no log line ([§10.4](#104-update-rfi-verify--reject--fail--send-to-provider)).
- **`LULU_REFUND` update returns 200 and does nothing** ([§10.4](#104-update-rfi-verify--reject--fail--send-to-provider)).
- **`services.lulu-fulfillment` is absent from `application-dev.yml`** → NPE on that path in dev ([§17.1](#171-environments)).
- **`/actuator/*` is unauthenticated with `show-details: always`** ([§17.2](#172-full-configuration-reference)).
- **`DD_VERSION="latest"`** — no deploy tracking ([§12.5](#125-tracing)).
- **ECS memory sits at 74% of limit with a 1.5 GiB heap in a 2 GiB container** ([§13.6](#136-runtime-and-infrastructure-profile)).
- **No JVM metrics from EKS pods** ([§13.6](#136-runtime-and-infrastructure-profile)).
- **Individual APM spans are not searchable** despite aggregated metrics working ([§12.5](#125-tracing)).
- **`rfi.audit_trail` events do not carry the correlation id** ([§9](#9-async-surface-queues-events-schedulers)) — the audit trail cannot be joined to requests.
- **Renaming `TransferRFIEntity` or any value class breaks legacy-document reads** ([§7.6](#76-the-_class-field-and-legacy-documents)).

### 19.10 The things I'd tell you over coffee

1. **This service is not the problem, and that is the hard part.** Its own reliability is excellent — 1 five-hundred error in 4.26 million requests, p99 of 4.5ms, zero Mongo errors, zero Kafka errors, zero restarts. Almost every incident you will work on will actually be Goblin, the event bus, or a caller. Learn to prove quickly that it is not us.
2. **Read `docs/eventbus-batch-drop-incident.md` on day one.** It is the single most useful document in the repo, it is about an active defect, and it teaches you how events actually flow.
3. **Trust the code, then `docs/rfi-api-guide.md`, then `docs/test.md`. Treat `README.md` as a wishlist.** Roughly a third of `README.md` describes Milestone 3 as if it exists.
4. **The reject/resubmit loop is the real product problem.** 140 rejections a day against 118 RFIs created. Nobody is measuring why.
5. **Kafka going down is the failure you will not be told about.** Add that monitor.
6. **There is one test.** Any change you make to the mapper or the validator is unverified unless you write the test yourself. The mapper is 766 lines and the trickiest code here.
7. **Do not add a direct downstream call.** Emit the event. Nine handlers already exist for it. `CLAUDE.md` is right about this even though it is wrong about other things.

---

## 20. Onboarding path for a new joiner

### Suggested reading order through this document

**Hour 1 — orient.** [§1](#1-the-service-in-one-page) → [§2](#2-business-and-domain-context) → [§3](#3-glossary) (skim, then keep it open) → [§4](#4-where-this-service-sits-system-context) → [§5](#5-architecture-overview).

**Hour 2 — the honest picture.** [§19](#19-known-issues-tech-debt-and-gotchas) in full, then read `docs/eventbus-batch-drop-incident.md` in the repo. You will understand more about how this system really behaves from those two than from any amount of code reading.

**Day 1 afternoon — the shape of the data and the API.** [§7.1](#71-the-datastore)–[§7.5](#75-enum-reference) and [§8](#8-api-surface). Then read `docs/rfi-api-guide.md` alongside, which has full request/response bodies.

**Day 2–3 — the flows.** [§10](#10-core-flows-deep-dives) end to end, then [§11](#11-state-machines-and-lifecycles). Read each flow's plain-English beat, then open the actual file and follow the line references. Four files carry 80% of the logic: `AbstractRFIStrategy`, `TransferRFIStrategy`, `TransferRFIMapper`, `TransferRFIValidator`.

**Week 1 — production reality.** [§13](#13-production-behaviour-and-metrics-datadog) with the Datadog metric explorer open beside it; run the queries yourself. Then [§12](#12-cross-cutting-concerns) and [§17](#17-environments-config-and-deployment).

**Before your first on-call — the runbook.** [§14](#14-failure-modes-and-resilience) and [§15](#15-operations-and-runbook). Actually run the investigation steps in [§15.5](#155-investigating-a-specific-stuck-rfi-end-to-end) against a real order id while nothing is on fire.

**Month 1 — the rest.** [§16](#16-security-privacy-and-compliance), [§18](#18-testing), [§6](#6-codebase-tour) as reference, [§21](#21-open-questions--needs-verification) as your backlog.

### Day 1 goals

- [ ] Clone the repo and get it to build: `./gradlew clean build -x test`. You will need GitHub Packages credentials (`PACKAGES_USER` / `PACKAGES_TOKEN`) for `tech.vance.commons:*`.
- [ ] Run it locally against a Docker MongoDB and hit `/rfi-service/health`.
- [ ] Get Datadog access (EU site, `app.datadoghq.eu`) and run three queries from [§15.6](#156-useful-queries).
- [ ] Get AWS SSO access for `vance-prod` (eu-west-2) and `vance-stage` (ap-south-1). Verify you can list CloudWatch log groups.
- [ ] Read `docs/eventbus-batch-drop-incident.md`.
- [ ] Find out who currently owns this service and what the on-call rota is — the names in [§1](#1-the-service-in-one-page) come from monitor definitions, not a registry.

### Week 1 goals

- [ ] Trace one real RFI end to end in production: pick an order from `POST /admin/rfi/search {"status":"SUBMITTED"}`, read its document, find its logs, find its `rfi.updates` event id, find the app-server handler that consumed it.
- [ ] Draw the create flow from memory and check it against Figure 10.1.
- [ ] Explain to someone else, out loud, why this service publishes an event instead of calling TxnMonitoring — and what breaks if the event is lost.
- [ ] Run through `docs/test.md` against stage.
- [ ] Answer: which endpoint is 43% of traffic and what does it usually return? (`/active`; an empty map.)

### Month 1 goals

- [ ] Ship one of the starter tasks below.
- [ ] Take a shadow on-call shift.
- [ ] Form your own opinion on the branch/platform split ([§19.1](#191-the-branch-and-platform-split)) and drive it to a decision.
- [ ] Read app-server's nine `rfi.updates` handlers. You cannot reason about this service's blast radius without knowing what reacts to it.

### Three good starter tasks

**1. Fix the back-document bug and write the tests around it.** *(Small, high value, teaches you the mapper.)*
`TransferRFIMapper.java:436` tests `getFrontValue()` where it must test `getBackValue()` ([§19.3](#193-the-back-document-bug)). One-character-class fix. The real work is writing the first genuine unit tests in the repo: `submitDocumentItem` with front-only, back-only, both and neither. Case two currently fails. You will learn the item model, the value polymorphism, and why nobody caught this.

**2. Add a Kafka publish-failure monitor and the metric behind it.** *(Medium, highest operational value.)*
Today a Kafka outage is completely silent ([§14.2](#142-failure-mode-table)). Add a Micrometer counter in `AbstractRFIStrategy.rfiStatusUpdated`'s catch block — `rfi.event.publish{result, observer}` — then a Datadog monitor on `trace.kafka.produce.errors > 0` and on the counter. You will learn the observer pattern, the event contract, the Datadog monitor tooling, and why the current alerting misses the worst failure mode. (You will also discover the micrometer-ingestion gap in [§13.8](#138-instrumentation-gaps), which is a good second PR.)

**3. Point the ALB health check at `/actuator/health`.** *(Small, infrastructure, high value.)*
The current health check is a hardcoded string that stays green when MongoDB is dead ([§19.5](#195-the-health-check-checks-nothing)). Actuator's health endpoint is already exposed with a Mongo indicator. Change the target group's health-check path on both the ECS target group and the EKS readiness/liveness probes, then verify by killing the Mongo connection in stage. You will learn the deployment topology, both platforms, and the ALB routing.

### Who to ask about what

| Topic | Who / where |
|---|---|
| This service, escalation | PagerDuty `vance-core-prod-london-01-rfi-service`; L1 `rishi@aspora.com`, L3 `pavan.kulkarni@aspora.com` |
| Recent code changes | `apurvaverma-aspora` (all recent commits) |
| Datadog monitors | Amal Madhavan (author of all four) |
| The expiry "temp fix" | @Praveen — named in the TODO at `TransferRFIStrategy.java:287` |
| Goblin / order state | goblin-service owners |
| The nine event handlers, NonDocInfo | app-server owners |
| eventbus-service and the batch-drop defect | eventbus-service / java-commons owners — ⚠️ this defect appears unowned |
| Documents, the customer RFI screen | workflow-service owners |
| Ops console behaviour | alphadesk-api owners |
| Lulu / DigiNine | lulu-fulfillment owners |
| Infrastructure, EKS vs ECS | platform team (owner of `Vance-Club/shared-lib`) |

### Self-check questions

You should be able to answer all of these after reading. Answers are in the linked sections.

1. A customer says their transfer has been stuck for two days. Name three places you would look, in order. *(§15.5)*
2. What happens to an RFI if Kafka is down when ops clicks Verify? What does the ops user see? *(§14.2 row 3)*
3. Why does creating an RFI fail when Goblin is down, but submitting one does not? *(§4, §10.1, §10.3)*
4. An RFI has been in `REQUESTED` for three weeks. Why has it not expired? *(§7.2, §19.2)*
5. What is the difference between `referenceId` on the RFI and `referenceId` on a requested item? *(§3, §7.3, §10.1)*
6. Which endpoint is 43% of all traffic, and what does it return most of the time? *(§13.1)*
7. Name the four statuses an ops reviewer can set, and the two statuses they can set them from. *(§10.4, §11.1)*
8. Why can an RFI go from `REJECTED` to `SUBMITTED`? *(§11.1)*
9. If you rename `TransferRFIEntity`, what breaks and why? *(§7.6)*
10. What does `allInputsSubmitted` do, and what makes it false for a `SOURCE_ACCOUNT` item? *(§10.1)*
11. Which two dependencies fail loudly, and which three fail silently? *(§4)*
12. Why is `sum:trace.servlet.request.errors` 1 while `trace.spring.handler.errors` is 2,885? *(§13.3)*
13. What does `sourceTenant: "lulu-fulfillment"` change about how an RFI behaves? *(§10.10, §12.7)*
14. Where would you look to find out whether an `rfi.updates` event was actually delivered? *(§15.5 step 6, §14.3)*
15. Why does this service run on two container platforms at once? *(§5, §19.1)*

---

## 21. Open questions / needs verification

Everything I could not determine from the code, the repo docs, or telemetry. Grouped by who can most likely answer.

### For the service owner

| # | Question | Why it matters | How to answer |
|---|---|---|---|
| 1 | **Is the expiry "temp fix" still needed?** `TransferRFIStrategy.java:287` says `TEMP FIX FOR HDFC RE-ROUTING, DISCUSS WITH @PRAVEEN LATER`. | Every RFI is currently immortal; customers' orders can be held indefinitely. Whole subsystems are dead code. | Ask @Praveen. |
| 2 | **Which platform is authoritative — ECS or EKS?** Both serve prod traffic today. | Determines the branch strategy, the Dockerfile, and where a fix actually lands. | Platform team + service owner. |
| 3 | **What is the actual MongoDB index on `transfer_rfi`?** The entity declares `@Indexed(unique = true)` on `referenceId` alone; `docs/deployment.md` documents `referenceId + rfiType`. | If it really is `referenceId` alone, an order can never have both a `TRANSFER` and a `LULU_REFUND` RFI. | `db.transfer_rfi.getIndexes()` |
| 4 | **Does the Lulu / DigiNine submission path work in production?** No S3 `getObject` span and no `lulu-fulfillment` okhttp span appears in 30 days. | An entire integration may be silently non-functional. | Check `LULU_FULFILLMENT_SERVICE_URL` in prod Parameter Store; check for `Submitting RFI docs to lulu-fulfillment` in CloudWatch. |
| 5 | **What are the 85,908 unmatched-route 404s?** 2,864/day to paths with no handler. | Could be a misconfigured probe, a stale caller, or a scanner. | Enable access logging, or query APM by `@http.url` where `resource_name:404`. |
| 6 | **Who consumes `rfi.audit_trail` and where do the records land?** | It is the compliance audit trail; if nothing consumes it, there is no audit trail. | Ask the eventbus / data team. |
| 7 | **Is `SLACK_EVENTBUS_TOPIC` set in prod, and did any Slack alert fire in 30 days?** Only one Kafka topic (`prod-events-default`) appears in traces. | Ops may believe they are alerted when they are not. | Read the Parameter Store value; grep for `Slack alert published to channel`. |
| 8 | **What is the intended RFI review SLA?** | Determines whether "SUBMITTED for 6 hours" is normal or an incident, and whether an alert is warranted. | Ops / product. |
| 9 | **Should `rfi-mappings.txn-monitoring.*` be wired up or deleted?** It is parsed and never read. | Either a missing feature or dead config. | Service owner. |

### For the platform / infrastructure team

| # | Question | Why it matters |
|---|---|---|
| 10 | **What is the exact prod CloudWatch log group name?** Inferred as `/ecs/vance-core/prod/london/01/rfi-service-logs` from the sibling eventbus group. And what is the EKS log destination? | You cannot run the [§15.5](#155-investigating-a-specific-stuck-rfi-end-to-end) investigation without it. |
| 11 | **What autoscaling exists?** ECS held a flat 2 tasks for 30 days; no HPA or ECS scaling policy is in this repo. | Determines behaviour under an unexpected load spike. |
| 12 | **Where do the `/actuator/prometheus` metrics go?** Scraped 46,805×/30d, absent from Datadog. `vm_promscrape_*` metrics suggest VictoriaMetrics. | A full micrometer metric set is being collected and is invisible to on-call. |
| 13 | **Why are individual APM spans not searchable** for this service, when aggregated `trace.*` metrics are populated? | You cannot pull up a single slow trace. |
| 14 | **Is service-to-service traffic TLS in prod?** Stage uses `https://` for Goblin; `docs/deployment.md` suggests `http://<internal>`. | Tokens are in headers; [§16.3](#163--secrets-and-pii-in-logs) already shows them in logs. |
| 15 | **Does the MongoDB connection use TLS?** Depends on the `mongo.uri` scheme in Secrets Manager. | PII including IBANs travels over it. |
| 16 | **Does Kafka require SASL/SSL?** No such config exists in `application.yaml`; `docs/deployment.md:10.3` lists it as an open item. | |
| 17 | **MongoDB backup, retention and point-in-time-recovery policy** for the shared cluster. | This is the only system of record for RFI state. |
| 18 | **Collection size, document count and growth rate** for `transfer_rfi`. | Not measured anywhere. |
| 19 | **Is there a dev environment, and what deploys to it?** `application-dev.yml` exists; no workflow targets it. | |

### For the eventbus / java-commons team

| # | Question | Why it matters |
|---|---|---|
| 20 | 🔥 **What is the Kafka DLQ topic name for `eventbus-service`, and does anything consume it?** `docs/eventbus-batch-drop-incident.md:189-193` could not determine this. | If nothing drains it, thousands of abandoned events — including `rfi.updates` — are permanently lost. **This is the crux of the incident remediation.** |
| 21 | 🔥 **Has the `webhook.site` destination for `nri_rfi_raised` been removed?** As of 2026-08-04 it was a live prod destination returning 404 forever. | It is the confirmed cause of batch abandonment. |
| 22 | **Is the batch-drop defect still firing?** The incident doc says "Active in production (still firing)" as of 2026-08-04. | Determines whether `rfi.updates` events are being lost right now. |
| 23 | **Can `LoggingOkHttpInterceptor` redact headers and suppress bodies?** It currently logs service tokens and full PII payloads at INFO. | [§16.3](#163--secrets-and-pii-in-logs) — this is a live security issue. |

### For data protection / compliance

| # | Question | Why it matters |
|---|---|---|
| 24 | 🔥 **What is the retention policy for RFI data, and how is a right-to-erasure request served?** There is no deletion path anywhere in this service. | GDPR exposure. IBANs, names and pointers to passport scans are retained indefinitely with no documented lawful basis for the duration. |
| 25 | **Is the unauthenticated `opsManagerUserId` acceptable as a compliance audit attribution?** Any holder of the shared token can assert any ops identity. | It is the attribution for a regulated approval decision. |
| 26 | **Is S3 server-side encryption enabled on the document bucket, and with which key?** | |

### Answered by this document, recorded so nobody re-asks

- Prod application logs are **not** in Datadog (0 results over 7 days for both `service:rfi-service env:prod` and free-text `rfi-service`).
- There is **no Datadog dashboard** for this service.
- There are **no queue consumers, no schedulers and no cron jobs** in this service, despite what `docs/files.md` and `README.md` say.
- The prod Kafka topic is `prod-events-default`; the prod Mongo database is `appserver`.
- The prod JVM heap max is exactly 1.5 GiB, matching `-Xmx1536m` in the `Dockerfile` on `main` (not the `-Xmx1024m` in `docs/deployment.md`).
- `POST /admin/rfi/sync/bulk` was called **zero** times in 30 days.
- Zero 401s in 30 days — the shared token is correctly distributed across all five callers today.

---

## 22. Appendices

### Appendix A — Full schema (MongoDB, `transfer_rfi`)

MongoDB has no DDL. This is the equivalent: the collection's shape as defined by the Java entity, plus the index creation statements that should exist.

```javascript
// Collection: transfer_rfi   (database: appserver in prod, vance by default)
// Defined by: tech.vance.rfi_service.entity.TransferRFIEntity extends BaseMongoEntity
{
  _id:              ObjectId,      // PK, generated
  referenceId:      String,        // orderId. @Indexed(unique = true)
  rfiType:          String,        // enum RFIType: TRANSFER | LULU_REFUND
  userId:           String,        // @Indexed
  status:           String,        // enum RFIStatus
  previousStatus:   String | null, // enum RFIStatus, maintained by setStatus()
  requestedAt:      ISODate,
  expiresAt:        ISODate | null,// always null in current code
  requestedItems: [                // embedded array, 1..n
    {
      requestedInfo:   String,     // enum RFIRequestedInfoType
      requestedFor:    String,     // enum RFIRequestedFor
      allowedDocTypes: [String] | null,   // enum DocumentsEnum[]
      referenceId:     String | null,     // userId | beneficiaryId | sourceAccountId
      value: {                     // polymorphic, discriminated by input_type
        input_type: "DOCUMENT" | "TEXT" | "BANK_ACCOUNT_DETAILS",

        // input_type == "DOCUMENT"
        selected_document:      String | null,   // enum DocumentsEnum
        front_value:            String | null,   // S3 key
        front_status:           String,          // enum RFIStatus
        front_rejection_reason: String | null,
        back_value:             String | null,   // S3 key
        back_status:            String,          // enum RFIStatus
        back_rejection_reason:  String | null,

        // input_type == "TEXT"
        value:            String | null,
        status:           String,                // enum RFIStatus
        rejection_reason: String | null,

        // input_type == "BANK_ACCOUNT_DETAILS"
        account_holder_name: String | null,      // PII
        bank_name:           String | null,
        iban:                String | null,      // PII, financial
        status:              String,             // enum RFIStatus
        rejection_reason:    String | null
      }
    }
  ],
  rejectionMessage: String | null,
  opsManagerUserId: String | null,
  sourceTenant:     String | null,
  requestReason:    String | null, // enum RFIRequestReason
  remarks:          String | null,
  extras:           Object,        // default {}
  created_at:       ISODate,       // @CreatedDate
  modified_at:      ISODate,       // @LastModifiedDate
  _class:           String         // "tech.vance.rfi_service.entity.TransferRFIEntity"
                                   // or legacy "in.vance.appserver.transfer_rfi.entity.TransferRFIEntity"
}

// Indexes declared by the entity
db.transfer_rfi.createIndex({ referenceId: 1 }, { unique: true });
db.transfer_rfi.createIndex({ userId: 1 });

// Indexes that the query patterns argue for but which are NOT declared:
// db.transfer_rfi.createIndex({ referenceId: 1, rfiType: 1 }, { unique: true });   // see §7.4
// db.transfer_rfi.createIndex({ status: 1, requestedAt: -1 });                     // serves /search
```

### Appendix B — Full configuration reference

Consolidated from `application.yaml` and the four profile files. See [§17.2](#172-full-configuration-reference) for meanings and blast radius.

| Property | Env var / secret key | Base default |
|---|---|---|
| `server.port` | — | `8080` |
| `server.servlet.context-path` | — | `/rfi-service` |
| `server.tomcat.threads.max` | — | 200 (prod only) |
| `server.tomcat.threads.min-spare` | — | 50 (prod only) |
| `spring.application.name` | — | `rfi-service` |
| `spring.jackson.property-naming-strategy` | — | `SNAKE_CASE` |
| `spring.jackson.mapper.accept-case-insensitive-enums` | — | `true` |
| `spring.jackson.default-property-inclusion` | — | `non_null` |
| `spring.data.mongodb.uri` | `MONGO_URI` / secret `mongo.uri` | `mongodb://localhost:27017` |
| `spring.data.mongodb.database` | `MONGO_DB_NAME` | `vance` |
| `rfi.security.service-token` | `RFI_SERVICE_TOKEN` / secret `rfi.service-token` | `local-dev-token` |
| `rfi.auto-submit-tenants` | — | `[lulu-fulfillment]` |
| `services.goblin.url` | `GOBLIN_SERVICE_URL` | `http://localhost:8081/goblin-service` |
| `services.goblin.token` | `GOBLIN_SERVICE_TOKEN` / secret `goblin.service-token` | `local-dev-token` |
| `services.workflow.url` | `WORKFLOW_SERVICE_URL` | `http://localhost:8082/workflow-service` |
| `services.workflow.token` | `WORKFLOW_SERVICE_TOKEN` / secret `workflow.service-token` | `local-dev-token` |
| `services.non-doc-info.url` | `NON_DOC_INFO_URL` | `http://localhost:5000` |
| `services.non-doc-info.token` | `NON_DOC_INFO_TOKEN` / secret `non-doc-info.token` | `local-dev-token` |
| `services.lulu-fulfillment.url` | `LULU_FULFILLMENT_SERVICE_URL` | `http://localhost:8084/lulu-fulfillment` |
| `clients.okhttp.default-config.timeout.connect-timeout-seconds` | — | 10 |
| `clients.okhttp.default-config.timeout.read-timeout-seconds` | — | 15 |
| `clients.okhttp.default-config.timeout.write-timeout-seconds` | — | 30 |
| `clients.okhttp.default-config.timeout.call-timeout-seconds` | — | 50 |
| `clients.okhttp.default-config.pool.max-idle-connections` | — | 50 |
| `clients.okhttp.default-config.pool.keep-alive-duration-minutes` | — | 5 |
| `clients.okhttp.default-config.retry.retry-attempts` | — | **0** |
| `clients.okhttp.default-config.retry.retry-on-connection-failure` | — | `true` |
| `clients.okhttp.client-config-map.{goblin,workflow,app-server,lulu-fulfillment}.*` | — | see [§17.2](#172-full-configuration-reference) |
| `aws.s3.region` | `AWS_REGION` | `ap-south-1` |
| `aws.s3.document-bucket` | `S3_DOCUMENT_BUCKET` | `vance-documents-dev` |
| `aws.s3.presign-duration-minutes` | `S3_PRESIGN_DURATION_MINUTES` | 15 |
| `events.producer.default-event-topic` | `EVENT_TOPIC` | `vance-events` |
| `events.producer.slack-event-topic` | `SLACK_EVENT_TOPIC` / `SLACK_EVENTBUS_TOPIC` | `vance-slack-events` |
| `events.producer.producer-config.bootstrap-servers` | `KAFKA_BOOTSTRAP_SERVERS` | `localhost:9092` |
| `slack.rfi-alerts-channel-id` | `SLACK_RFI_ALERTS_CHANNEL_ID` | *(empty)* |
| `rfi-mappings.txn-monitoring.*` | — | 3 tags, 4 items — **dead config** |
| `management.endpoints.web.exposure.include` | — | `health,info,metrics,prometheus` |
| `management.endpoint.health.show-details` | — | `always` |
| `AWS_CONFIGS_PATH` (env) | — | dev/stg have defaults; **prod has none** |
| `AWS_SECRETS_MANAGER_NAME` (env) | — | dev/stg have defaults; **prod has none** |
| `SPRING_PROFILES_ACTIVE` (env) | — | set by the container entrypoint from the `PROFILE` build arg |

### Appendix C — Event schemas

**`rfi.updates`**

```json
{
  "id": "ec86fef0f34f4680b759777fb2ef29e4",
  "eventName": "rfi.updates",
  "entityId": "UK1E4RCR6B00",
  "entityType": "rfi_event",
  "payload": {
    "reference_id": "UK1E4RCR6B00",
    "rfi_type": "TRANSFER",
    "user_id": "11111111-2222-4333-8444-555555555555",
    "status": "SUBMITTED",
    "previous_status": "REQUESTED",
    "requested_at": "2026-09-01T13:36:26.210+00:00",
    "expires_at": null,
    "created_at": "2026-09-01T13:36:26.210+00:00",
    "updated_at": "2026-09-01T14:15:02.180+00:00",
    "requested_items": [
      {
        "requested_info": "DOCUMENT_PROOF",
        "requested_for": "SOURCE_OF_FUNDS",
        "allowed_doc_types": ["BANK_STATEMENT","SALARY_SLIP","LOAN_PROCEEDS","SALE_PROCEEDS","OTHER"],
        "value": {
          "input_type": "DOCUMENT",
          "selected_document": "BANK_STATEMENT",
          "front_value": "11111111/workflow-docs/USER/11111111/SOURCE_OF_FUNDS-DOCUMENT_PROOF-BANK_STATEMENT-1776160361461.jpg",
          "front_status": "SUBMITTED",
          "back_value": null,
          "back_status": "SUBMITTED"
        },
        "reference_id": "11111111-2222-4333-8444-555555555555"
      }
    ],
    "rejection_message": null,
    "ops_manager_user_id": null,
    "request_reason": "TRM_VIOLATED",
    "source_tenant": "compliance",
    "remarks": null,
    "extras": {}
  }
}
```

Field notes: `id` is the HTTP correlation id (or a random UUID if there was no MDC value); `entityId` is the order id and acts as the Kafka partition key; `payload` is the serialised `RFIResponse` with `default-property-inclusion: non_null`, so null fields may be absent rather than null.

**`rfi.audit_trail`** — identical payload; `eventName: "rfi.audit_trail"`, `entityType: "rfi_audit"`, `id` is a fresh random UUID (⚠️ not the correlation id).

**`internal_notification.triggered`** (Slack)

```json
{
  "id": "8b0e2c1f-4d9a-4b3e-9f21-5c7d0a1e6b44",
  "eventName": "internal_notification.triggered",
  "entityId": "C0XXXXXXXXX",
  "entityType": "SLACK_CHANNEL_ID",
  "payload": {
    "message": "RFI requested for order: UK1E4RCR6B00\nall documents already present in existing RFI.\nPlease mark VERIFIED or provided relevant data to partner.\nrequested by: falcon\nreason: REQUESTED_BY_PROVIDER.\n",
    "slack_channel_id": "C0XXXXXXXXX",
    "severity": "INFO"
  }
}
```

### Appendix D — Error code table

| HTTP | `error` | `message` | Factory | Raised by |
|---|---|---|---|---|
| 400 | `INVALID_RFI_REQUEST` | `"Invalid RFI request"` | `RfiException.invalidRfiRequest()` | create (bad order state), submit (bad RFI status), update (bad RFI or target status), Lulu create validation |
| 400 | `INVALID_RFI_REQUEST` | caller-specific | `RfiException.invalidRfiRequest(String)` | re-open: `"Re-Open RFI not supported for this RFI type"`, `"Invalid state to re-open existing RFI"`, `"Cannot re-open RFI, order is already in {status} state"` |
| 400 | `VALIDATION_ERROR` | `"field: message, …"` | `GlobalExceptionHandler` | Bean validation on `@Valid` bodies |
| 404 | `RFI_NOT_FOUND` | `"RFI does not exist for given order"` | `RfiException.rfiNotFound()` | submit, update, re-open, `/order/{id}/presigned` |
| 404 | `ORDER_NOT_FOUND` | `"Order not found"` | `RfiException.orderNotFound()` | create, when Goblin returns no order |
| 409 | `RFI_ALREADY_EXISTS` | `"RFI request already exists for this order"` | `RfiException.rfiAlreadyExists()` | create |
| 500 | `SERVER_ERROR` | caller-specific | `RfiException.serverError(String)` | `RFIStrategyFactory` with an unknown `RFIType` |
| 500 | `INTERNAL_SERVER_ERROR` | `"An unexpected error occurred"` | `GlobalExceptionHandler` | anything uncaught, notably `GoblinServiceClient` rethrows |
| 401 | `Unauthorized` | `"Missing or invalid service token"` | `ApiTokenAuthFilter` (direct write, bypasses the advice) | bad or missing `X-Service-Token` |

### Appendix E — External links

| Resource | Location |
|---|---|
| Repo | `Vance-Club/rfi-service` |
| Prod API | `https://api.vance.club/rfi-service` |
| Stage API | `https://in.stg-api.vance.club/rfi-service` |
| Datadog (EU) | `https://app.datadoghq.eu` — APM service `rfi-service`, `env:prod` |
| Monitor: latency p95 | `https://app.datadoghq.eu/monitors/106242307` |
| Monitor: error rate | `https://app.datadoghq.eu/monitors/106242308` |
| Monitor: traffic anomaly | `https://app.datadoghq.eu/monitors/116487868` |
| Monitor: error-rate anomaly | `https://app.datadoghq.eu/monitors/116492178` |
| PagerDuty | service `vance-core-prod-london-01-rfi-service` |
| Prod ECR | `383313560245.dkr.ecr.eu-west-2.amazonaws.com/vance-core/prod/london/01/rfi-service` |
| Prod ECS | cluster `vance-core-prod-london-01-backend-cluster`, service `vance-core-prod-london-01-rfi-service-svc` |
| Prod EKS | cluster `vance-core-prod-london-01-application-cluster` |
| Stage EKS | cluster `vance-core-stage-mumbai-01-application-cluster`, namespace `rfi-service` |
| Stage logs | Quickwit index `core-stage-app-logs`, `service:rfi-service` |
| Prod logs | CloudWatch, `eu-west-2`, profile `vance-prod` — ❓ exact group name unconfirmed |
| AWS SSO | `https://d-9c6744377a.awsapps.com/start/#/?tab=accounts` |
| Shared CI workflows | `Vance-Club/shared-lib/.github/workflows/build.yaml@main` |
| java-commons | `https://maven.pkg.github.com/Vance-Club/java-commons`, version `3.3.9` |

### Appendix F — In-repo documents

| File | Lines | Accuracy | Read it for |
|---|---:|---|---|
| `docs/eventbus-batch-drop-incident.md` (local only: untracked, in no commit on any branch) | 321 | **Accurate** as of 2026-09-01 (not re-checked) | An active production defect that silently drops `rfi.updates` events. **Read first.** |
| `docs/rfi-api-guide.md` | 1,283 | **Accurate** | Full curl + request/response bodies for all 15 documented endpoints |
| `docs/test.md` | 707 | **Accurate** | 18 manual production verification cases with commands |
| `docs/cleanup.md` | 396 | Plan, not yet executed | The Milestone 2 checklist of what to delete from app-server, alphadesk-api and falcon-service |
| `docs/deployment.md` | 759 | **Stale** — ECS-era, wrong secret/config paths, wrong heap size | Historical cut-over plan; the caller-by-caller impact table in §8 is still useful |
| `docs/files.md` | 176 | **Partly stale** — documents three files that do not exist | A useful file-by-file comparison against the app-server originals and *why* each differs |
| `README.md` | 1,931 | **Largely aspirational** | The Milestone 3 design (OCR, rule engine, `LLM_APPROVED`). Do not read it as a description of what runs. |
| `CLAUDE.md` | — | **Partly stale** — see [§19.8](#198-documentation-that-contradicts-the-code) | The architectural rules (event-driven decoupling, no direct downstream calls) are correct and binding |

### Appendix G — Changelog of this document

| Version | Date | Author | Notes |
|---|---|---|---|
| 1.0 | 2026-09-01 | Knowledge-transfer pass | Written against branch `pre-prod` @ `c12b34d`. All production figures from Datadog `env:prod`, window 2026-08-02 20:00 UTC → 2026-09-01 16:00 UTC (30 days), with 7- and 14-day windows used for high-cardinality breakdowns as noted inline. Prod application logs were not accessible during writing (not in Datadog; AWS prod credentials expired), so all log-line examples come from the stage Quickwit index or from source. **Identifiers in examples are anonymised:** user and beneficiary UUIDs are synthetic, and the service token quoted in §16.3 is redacted (the real 36-character value is in the stage log index — that is the finding). |
| 1.1 | 2026-12-21 | Refresh pass | Re-based on `main` @ `b08f8db` (2026-08-18). `src/` is identical to `c12b34d`, so flows, data model and config are unchanged. Corrected the branch and deploy story (§5.1, §6, §15.2, §17.3, §19.1): `pre-prod` is merged into `main`, and both prod workflows trigger on push to `main`. Corrected the micrometer date (§12.6). Marked `docs/eventbus-batch-drop-incident.md` as untracked (§6, Appendix F). Added §13.12. §13 telemetry was not re-queried. |

**Maintaining this document:** the parts most likely to go stale are [§13](#13-production-behaviour-and-metrics-datadog) (re-run the queries; they are all printed), [§19](#19-known-issues-tech-debt-and-gotchas) (tick items off as they are fixed) and [§21](#21-open-questions--needs-verification) (move answers into the body). The structural sections — flows, state machines, data model — change only when the code does.

