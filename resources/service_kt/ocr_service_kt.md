# ocr-service — Knowledge Transfer

**Repository:** `github.com/vance-club/ocr-service`
**Service name (Datadog / ECS):** `ocr-service`
**Document written:** 2026-09-01
**Last updated:** 2026-12-21 · **Code state:** branch `main` @ `3069688` (`30696881f5127ed6ad5cc7e4e38423a62315244e`, 2026-04-15)
**Telemetry window:** 30 days ending 2026-09-01 (7 days where noted)
**Author's role:** outgoing owner. Reader: a new joiner on day one with no repo access and no company context.

> 🔄 **2026-12-21 refresh.** `main` has no new commits since 2026-04-15, so the code this document describes did not change. This pass corrects five details that did not match the code: the dev document `poller-count` (§9.1, §17.1), the prod retry count (§4), the unmentioned `retry-on-connection-failure: true` (§12.10, §17.2), two untracked files in the §6 tree, and the "production is one merge behind `main`" claim (§17.5, §21 #16). It also adds [§13.13 Performance & Metrics](#1313-performance--metrics--code-defined-limits). The production figures in §13 were not re-queried. They still describe the 30 days to 2026-09-01.

---

## Table of contents

0. [How to read this document](#0-how-to-read-this-document)
1. [The service in one page](#1-the-service-in-one-page)
2. [Business & domain context](#2-business--domain-context)
3. [Glossary](#3-glossary)
4. [Where this service sits (system context)](#4-where-this-service-sits-system-context)
5. [Architecture overview](#5-architecture-overview)
6. [Codebase tour](#6-codebase-tour)
7. [Data layer](#7-data-layer)
8. [API surface](#8-api-surface)
9. [Async surface (queues, events, schedulers)](#9-async-surface-queues-events-schedulers)
10. [Core flows (deep dives)](#10-core-flows-deep-dives)
11. [State machines & lifecycles](#11-state-machines--lifecycles)
12. [Cross-cutting concerns](#12-cross-cutting-concerns)
13. [Production behaviour & metrics (Datadog)](#13-production-behaviour--metrics-datadog)
14. [Failure modes & resilience](#14-failure-modes--resilience)
15. [Operations & runbook](#15-operations--runbook)
16. [Security, privacy & compliance](#16-security-privacy--compliance)
17. [Environments, config & deployment](#17-environments-config--deployment)
18. [Testing](#18-testing)
19. [Known issues, tech debt & gotchas](#19-known-issues-tech-debt--gotchas)
20. [Onboarding path for a new joiner](#20-onboarding-path-for-a-new-joiner)
21. [Open questions / needs verification](#21-open-questions--needs-verification)
22. [Appendices](#22-appendices)

---

## 0. How to read this document

### The convention: explain first, then code

Every flow, component, table, queue and config knob in this document is written in three beats, always in the same order and always under these three headings:

| Heading | What you get |
|---|---|
| **What's happening (plain English)** | The story with no code and no class names. If you work in product, support or compliance, you can read only these and understand the service. |
| **How it works in code** | The same story mapped onto real files, classes, methods, line numbers, table names and queue names, walked through in execution order. |
| **Why it's built this way** | The design reasoning, the constraint that forced it, the trade-off, and the thing that will bite you if you change it. |

You should never have to open the repository to follow a flow. If you do, this document has failed — please fix it.

### Callouts used throughout

> ⚠️ **Gotcha:** something that looks wrong but is deliberate, or something that will silently misbehave.

> 💡 **Why:** design reasoning worth calling out on its own.

> 🔥 **Incident risk:** something that has caused, or is actively causing, production damage.

> ❓ **Unverified:** reasoned from the code or telemetry but not directly confirmed. Treat as a hypothesis, not fact.

### What to read on day 1 vs later

| When | Read |
|---|---|
| **First 30 minutes** | §1 (service in one page), §3 (glossary), §13.1 (the single most important production fact about this service today). |
| **Day 1** | §2, §4, §5, §11. You should be able to draw the architecture from memory afterwards. |
| **Week 1** | §6, §7, §8, §9, §10. This is the bulk. Read §10 flow by flow with the code open beside you once. |
| **Before you are on call** | §13, §14, §15, §19. Do not take a shift without reading §15 and §19. |
| **Before your first PR** | §12, §16, §17, §18, §19. |

### A warning about the existing docs in the repo

The repository contains three markdown files that predate this one: `README.md`, `service_readme.md` and `CLAUDE.md`.

- `README.md` and `CLAUDE.md` are broadly accurate and current.
- **`service_readme.md` is stale and actively wrong.** It describes an architecture that was replaced — Spring `ApplicationEventPublisher` and `@TransactionalEventListener`, SQS publishing inside the database transaction, and a `createAndPublish()` method — none of which exist in the code any more. It also omits the entire query API, the completion SQS queue, the completion consumer, and `group_id`. See [§19.11](#1911-service_readmemd-is-stale-and-wrong) for the full discrepancy list.

Where this document and any repo doc disagree, **this document describes what the code actually does**, and the discrepancy is flagged.

---

## 1. The service in one page

### What it does, in five sentences

When someone signs up to send money abroad, the law requires us to collect identity documents — a passport, an Aadhaar card, a bank statement — and check them. This service is the automated first pass over those photos. A caller uploads the document images to an S3 bucket and tells this service where they are; the service downloads each image, shows it to a vision-capable large language model, and asks two questions at once: *"is this image good enough for a human compliance analyst to work with?"* and *"if yes, read every field off it."* If the image is unusable — blurry, cropped so a field is cut off, the wrong document entirely — the service records a rejection with a plain-English reason the end user can act on ("The bottom of your passport is cut off — please re-upload the full page"). If the image is usable, it records the extracted fields with a confidence score for each, and when every document in the batch is finished it fires an event so whoever asked can come and collect the results.

### What breaks in the product if this service goes down

> 🔥 **Nothing, today.** As of 2026-09-01 this service has never processed a single production document. Over the last 30 days it received **zero** OCR requests, sent **zero** queue messages, made **zero** LLM calls and made **zero** S3 fetches. Its entire production traffic is health checks and a misconfigured monitoring probe. See [§13](#13-production-behaviour--metrics-datadog) for the evidence.

This is the single most important thing to understand about the service on day one: **the code is written, deployed and running in production, but no caller has been wired up to it.** Document OCR in production today is done elsewhere — by `verification-service` calling Claude through OpenRouter behind the `ai_document_qc_enabled` feature flag, and by the older Sumsub-based path in `workflow-service`. This service is the intended replacement.

So the honest answer to "what breaks if it goes down" is:

| Timeframe | Blast radius if this service is unavailable |
|---|---|
| **Today** | Nothing. No caller depends on it. |
| **After the first tenant is onboarded** | That tenant's document verification stalls. Documents submitted are persisted but never analysed; the completion event never fires; the caller's onboarding funnel blocks at the document step until a human reviews manually. |

### Its three responsibilities

1. **Accept and track batches of documents.** Take a request containing N documents, give it an idempotent identity, persist it, and fan the documents out for individual processing.
2. **Validate and extract, in one LLM call per document.** Decide accept-or-reject on image quality, and on accept, pull out the structured fields with per-field confidence scores.
3. **Announce completion.** When every document in a batch reaches a terminal state, publish a Kafka event naming the tenant, the counts and the group, so downstream systems know results are ready to fetch.

### What it explicitly does **not** do

| It does not… | Who does instead |
|---|---|
| Decide whether a customer passes KYC | `workflow-service` / compliance rules |
| Check whether a document is forged or tampered with | Out of scope entirely — the prompt says so explicitly (`system_prompt.txt:25`) |
| Check whether a document is expired or recent enough | The caller. The prompt says "extract the date and let the backend decide" (`BANK_STATEMENT.txt`) |
| Upload documents to S3 | The caller uploads first, then passes the bucket and key |
| Store the document images | It reads them from the caller's bucket and never writes back |
| Match extracted names against a customer record | The caller |
| Push results anywhere | It fires a "done" event; consumers pull results via the GET APIs |
| Retry a failed batch on a schedule | There is no scheduler. Recovery is caller-driven — see [§10.3](#103-flow-2b-duplicate-request--self-healing-republish) |

### Key links

| Thing | Where |
|---|---|
| Repo | `github.com/vance-club/ocr-service` |
| Prod ECS service | `vance-core-prod-london-01-ocr-service-svc` in cluster `vance-core-prod-london-01-backend-cluster`, region `eu-west-2`, AWS account `383313560245` |
| Stage ECS service | `vance-core-stage-mumbai-01-ocr-service-svc` in cluster `vance-core-stage-mumbai-01-backend-cluster`, region `ap-south-1`, AWS account `878097483768` |
| Datadog dashboard | [OCR Service — Golden Signals + KYC Metrics](https://app.datadoghq.eu/dashboard/6xt-pux-9rh) (`6xt-pux-9rh`) |
| Datadog APM | [service:ocr-service](https://app.datadoghq.eu/apm/traces?query=service%3Aocr-service) |
| Prod ALB target group | `arn:aws:elasticloadbalancing:eu-west-2:383313560245:targetgroup/tg-01-ocr/cda7a85177973267` |
| Prod database | `vance-core-prod-london-01-common-pg-db-writer.internal.genorim.xyz:5432`, database `ocr_db`, user `ocr_service` |
| Deploy workflows | `.github/workflows/ocr-stage.yml` (branch `sandbox`), `.github/workflows/ocr-prod.yml` (branch `main`) |

> ❓ **Unverified:** owning team and on-call rotation. The Datadog service catalog entry for `ocr-service` has `owner: null`, and neither monitor pages anyone — both notify `@slack-anomaly-alerts` only. There is no PagerDuty integration for this service. See [§21](#21-open-questions--needs-verification).

---

## 2. Business & domain context

### What's happening (plain English)

Vance moves money across borders — a person in the UK or UAE sending money home to India, for example. Financial regulators require that before we move anyone's money we know who they are (**KYC** — Know Your Customer) and, above a threshold, where the money came from (**source of funds**). In practice that means collecting documents: a passport bio page, an Aadhaar card, a PAN card, a bank statement proving an address, a payslip proving income, a sale deed proving where a large lump sum came from.

Customers photograph these on their phones. A large share of those photos are unusable: a thumb over the Aadhaar number, the bottom third of the passport cut off so the machine-readable strip is gone, a screenshot of a screenshot, a bank statement whose header with the name and address has been cropped away. Historically, a human compliance analyst opened each one, discovered the problem, and raised a **Request for Information** (RFI) asking the customer to send a better photo. That round trip costs days and the customer often drops out.

This service exists to move that discovery to the moment of upload. It looks at the image immediately and either says "this is fine, and here is everything written on it" or "this is not usable, and here is exactly what the customer needs to do differently." The rejection text is written for the customer, not for us — the prompt is explicit that "Document is not readable" is a bad reason and "The bottom of the document is cut off — key fields are not visible. Please re-upload the full document." is a good one (`src/main/resources/prompts/system_prompt.txt:126`).

The second job is data entry. Once a document is accepted, every field on it is read out into structured JSON with a confidence score per field, so downstream systems get `date_of_birth: "1985-03-12"` instead of a JPEG.

### How it works in code

The domain shows up in the code in three places.

**The document catalogue** — `src/main/java/tech/vance/ocr_service/entity/enums/DocumentType.java:3`:

```java
public enum DocumentType {
    // Active types
    PASSPORT_FRONT, PASSPORT_BACK, AADHAR_CARD, DRIVING_LICENCE, PAN_CARD,
    BANK_STATEMENT, UTILITY_BILL, SALARY_SLIP, NR_ACCOUNT_BANK_STATEMENT,
    LOAN_PROCEEDS, SALE_PROCEEDS,
    // Deprecated — kept for backward compatibility with existing DB rows, no prompt configs
    @Deprecated AADHAAR_FRONT, @Deprecated AADHAAR_BACK,
    @Deprecated DRIVING_LICENSE, @Deprecated VOTER_ID
}
```

Those eleven active types map one-to-one onto eleven prompt files under `src/main/resources/prompts/configs/`. Each file names the document, lists the regions that must not be cropped, lists the fields to pull out, gives document-specific rules, and shows worked examples of an accept and a reject.

**The regulatory framing lives in the prompt**, not in Java. `system_prompt.txt:1` opens with:

> "You are a document validation and extraction agent for a KYC compliance pipeline. You operate as the first automated gate in a Request for Information (RFI) workflow."

and `system_prompt.txt:15` sets the bar deliberately low:

> "You are calibrated for RFI-level review — not forensic authentication. Your threshold is: *Can a human compliance analyst read and act on this document?*"

**The link back to the business object** is `DocumentReferenceType` (`entity/enums/DocumentReferenceType.java:3`) — `USER`, `RECIPIENT`, `SOURCE_ACCOUNT`, `TRANSFER`. Each document carries a `reference_id` plus one of these, saying what the document is *about*: the sender, the person receiving the money, the bank account the money leaves from, or a specific transfer.

### Why it's built this way

**Why a separate service at all.** Three reasons.

1. *Blast radius.* An LLM vision call takes seconds and occasionally minutes. Putting that inside `workflow-service` — the P0 service that gates all KYC onboarding — means one slow model provider can consume the request threads of the service that everything else depends on. Isolating it means an OpenRouter outage degrades document extraction without touching onboarding itself.
2. *Cost and provider churn.* The LLM provider will change. The whole point of the `OcrProviderAdapter` seam ([§5.4](#54-adr-2-config-driven-provider-adapter)) is to swap OpenRouter for AWS Textract or Google Vision without touching business logic. That seam is much easier to hold inside a small service than inside a large one.
3. *Multi-tenancy.* The service is built to serve more than one internal caller from day one, each with its own Kafka event name — see [§12.2](#122-tenancy).

**Why the LLM is asked to do quality and extraction in one call, not two.** The obvious design is: classifier decides accept/reject, then a second call extracts. That doubles cost and latency, and creates a class of bug where the two calls disagree. Instead the prompt is staged internally — "Complete Stage 1 before attempting Stage 2. If Stage 1 results in rejection, do NOT attempt extraction" (`system_prompt.txt:7`) — and returns both verdict and fields in a single JSON object.

**Why "lean towards accepting".** `system_prompt.txt:127` says: *"When in doubt about quality, lean towards ACCEPTING. This is an RFI gate, not forensic review. A human analyst reviews next."* This is a deliberate asymmetry. A false accept costs a human a few seconds of review. A false reject costs the customer a re-upload cycle and a real chance they abandon. The one exception, stated twice for emphasis (`system_prompt.txt:21` and `:129`), is cropping that eats a data field — because there the human analyst genuinely cannot recover the information either.

> 💡 **Why:** the "is it cropped" test is deliberately *not* "are all four edges in frame". `system_prompt.txt:21` phrases it as: *"The question is not 'are all four edges in frame?' — it is 'did the crop eat any data?'"* Phone photos almost always clip an edge. Rejecting on that alone would reject most legitimate uploads.

### History in brief

Reconstructed from `git log` — the repository has ~40 commits, all from 2026.

| Commit | What changed |
|---|---|
| `b52361a` initial commit | Spring Boot skeleton |
| `c6be9eb` added the basic structure | Entities, repositories, controller, first pass at services |
| `dcf8913` added the indexes | The three JPA `@Index` declarations still in the entities |
| `1fed35b` added the event bus and tenant based system | `tenant_configs`, `EventbusProducer`, `X-Tenant-Name` |
| `cc6e684` added the sqs for the consumer | `OcrDocumentConsumer`, SQS FIFO wiring |
| `70c0390` added the s3 bucket in the api call | `bucket_name` moved from config to request body |
| `c9973ac` made some changes related to the operouter | Switch from a direct OpenAI client to OpenRouter |
| `76a77da` added the prompt engine | `PromptTemplateEngine` + the `{{DOCUMENT_CONFIG}}` shell |
| `40bdd6e`, `937876b` removed sqs from transactional | **The architectural turning point.** SQS publishing pulled out of the DB transaction; the Spring-event completion path replaced by an SQS queue + consumer |
| `b4f7ccd` updated the heap memory | Set `-Xms2g -Xmx3g` in `docker/Dockerfile-prod` — see [§13.6](#136-infrastructure-profile) |
| `7336905` adding extra column and updating the logic | `group_id`, `quality_assessment`, `overall_extraction_confidence`, `document_type_detected`, and the query API |

The two commits titled *"removed sqs from transactional"* are the most consequential in the history and explain most of the seemingly-odd class splitting in [§6](#6-codebase-tour). `service_readme.md` was written **before** those commits and never updated, which is why it is wrong.

---

## 3. Glossary

Every term, acronym, internal codename and enum value used anywhere in this document or in the code. Assume zero prior context.

| Term | Meaning |
|---|---|
| **Aadhaar / Aadhar** | India's 12-digit national identity number and the card that carries it. Spelled `AADHAR_CARD` in the active enum and `AADHAAR_FRONT`/`AADHAAR_BACK` in the deprecated ones — the inconsistency is real and permanent. |
| **ACCEPT** | `ValidationResult.ACCEPT`. The LLM judged the image usable. Set when the model returns `validation_result: "accepted"`. |
| **ADR** | Architecture Decision Record. A short note recording a design decision and its reasoning. §5 contains ADR-style summaries; the repo has no formal ADR directory. |
| **ai-commons** | Internal shared library `tech.vance.commons:ai-commons`. This service uses exactly one class from it: `OpenAiPromptResponse`, for deserialising the LLM reply. |
| **ALB** | AWS Application Load Balancer. Fronts the service in production and calls `GET /ocr-service/health` to decide whether a task is healthy. |
| **APM** | Application Performance Monitoring. Here, Datadog's tracing product. |
| **aws-commons** | Internal shared library providing `S3Service`, a thin wrapper over the AWS S3 SDK. |
| **Base64 data URI** | A string of the form `data:image/jpeg;base64,<encoded bytes>`. How the document image is embedded in the JSON sent to the LLM. Built by `Base64Util.toDataUri()`. |
| **BaseEntity** | This service's own JPA mapped superclass giving every table a UUID primary key plus `created_at` / `updated_at`. Deliberately *not* the org-wide `BaseEntityV2`, which uses `Long` IDs. |
| **COMPLETED** | `OcrDocumentStatus.COMPLETED`. Terminal. The document was accepted and fields were extracted. |
| **Completion event** | The Kafka event fired when every document in a request reaches a terminal state. Its name is per-tenant, read from `tenant_configs`. |
| **Completion queue** | The standard (non-FIFO) SQS queue `ocr-completion-consumer-prod-01`, used to defer the Kafka publish until after the database commit is durable. |
| **core-commons** | Internal shared library providing `SerdeUtil`, `OkHttpRestClient`, `OkHttpClientFactory` and base utilities. |
| **Correlation ID** | A per-request opaque ID put into the logging context so all log lines for one request can be grouped. Taken from the inbound `x-request-id` header or generated. |
| **DLQ** | Dead Letter Queue. Where SQS parks a message that has failed processing too many times. Both queues have one; both are empty. |
| **Document processing queue** | The FIFO SQS queue `ocr-document-extraction-prod-01.fifo`. One message per document. |
| **DocumentReferenceType** | What a document is *about*: `USER`, `RECIPIENT`, `SOURCE_ACCOUNT`, `TRANSFER`. |
| **DocumentType** | Which kind of document this is. Eleven active values, four deprecated. Drives which prompt config file is loaded. |
| **ECS / Fargate** | AWS Elastic Container Service; Fargate is its serverless compute mode. The service runs as 4 Fargate tasks in production. |
| **EventbusProducer** | Class from internal library `eventbus-producer` that wraps a Kafka producer and publishes a standard `Event` envelope. |
| **FAILED** | `OcrDocumentStatus.FAILED`. Terminal. Processing threw an exception and retries were exhausted. Distinct from `REJECTED` — this is *our* failure, not a bad image. |
| **FIFO queue** | An SQS queue that preserves ordering within a *message group* and de-duplicates by a *deduplication ID*. Used so that documents belonging to one request are processed in order and never twice. |
| **group_id** | Optional caller-supplied key linking several independent OCR requests that concern the same real-world thing (an order, say). Opaque to this service; stored and echoed back. |
| **HikariCP** | The JDBC connection pool Spring Boot uses by default. Its background `HikariPool-1:housekeeper` thread is responsible for essentially all of this service's current database traffic. |
| **Idempotency** | Sending the same request twice has the same effect as sending it once. Here, keyed on `request_id`. |
| **JSONB** | PostgreSQL's binary JSON column type. Used for `extracted_fields`, `rejection_reasons`, `quality_assessment` and `tenant_config`. |
| **KYC** | Know Your Customer. The regulatory obligation to verify a customer's identity before providing financial services. |
| **AML** | Anti-Money Laundering. The related obligation to understand where money comes from. |
| **LLM** | Large Language Model. Here, a vision-capable model reached through OpenRouter. |
| **MDC** | Mapped Diagnostic Context. SLF4J's per-thread key-value store, used here to stamp `requestId`, `documentId` and `correlationId` onto every log line. |
| **MRZ** | Machine Readable Zone. The two or three lines of `<<<`-padded characters at the bottom of a passport bio page. The passport prompt treats losing it to a crop as an automatic reject. |
| **msg-commons** | Internal shared library providing `SqsMessageProducer`, `SqsMessageReceiver`, `SqsConsumerManager`. |
| **NRE / NRO** | Non-Resident External / Non-Resident Ordinary. Two designations of Indian bank account available to non-resident Indians. Distinguishing them is the whole point of the `NR_ACCOUNT_BANK_STATEMENT` document type. |
| **NRI** | Non-Resident Indian. |
| **OpenRouter** | A third-party gateway that exposes many LLM providers behind one OpenAI-compatible HTTP API. Reached at `https://openrouter.ai/api/v1/chat/completions`. |
| **Optimistic locking** | Concurrency control where each row carries a version number; a write fails if the version changed underneath you. Applied to `ocr_requests` via the `version` column. |
| **PAN** | Permanent Account Number. India's ten-character tax identifier and the card that carries it. |
| **PENDING / PROCESSING / PROCESSED** | The three states of `OcrRequestStatus` (the parent batch). |
| **PoA** | Proof of Address. What a bank statement or utility bill is being used for here. |
| **Prompt config** | One of the eleven `.txt` files under `prompts/configs/`, holding everything document-type-specific. |
| **Prompt shell** | `prompts/system_prompt.txt` — the fixed part of the prompt, containing a `{{DOCUMENT_CONFIG}}` placeholder. |
| **QUEUED** | `OcrDocumentStatus.QUEUED`. Non-terminal. Persisted and awaiting (or re-awaiting) processing. |
| **REJECTED** | `OcrDocumentStatus.REJECTED`. Terminal. The LLM judged the image unusable. Not an error — a normal, expected outcome. |
| **REJECT** | `ValidationResult.REJECT`. The verdict that produces status `REJECTED`. |
| **RFI** | Request for Information. The compliance process of going back to a customer to ask for a better or additional document. |
| **SerdeUtil** | Serialisation helper from `core-commons`. House rule: use it, never a raw `ObjectMapper`. |
| **Service token** | The static shared secret passed in the `X-Service-Token` header. The only authentication this service has. |
| **SNAKE_CASE** | The JSON property naming convention configured globally, so Java `requestId` becomes JSON `request_id`. |
| **springboot-commons** | Internal shared library providing `StartupManager` and other Spring Boot glue. |
| **SQS** | AWS Simple Queue Service. |
| **SSM Parameter Store** | AWS service holding non-secret configuration. Properties referenced with a leading dot — `${.OCR_QUEUE_URL}` — resolve from here. |
| **Secrets Manager** | AWS service holding secrets. Properties without a leading dot — `${sql-db.url}` — resolve from here. |
| **Sumsub** | A third-party KYC vendor used by the older document pipeline in `workflow-service`. Not used by this service. |
| **Tenant** | An internal caller of this service, identified by the `X-Tenant-Name` header and registered in `tenant_configs`. |
| **Visibility timeout** | How long SQS hides a message from other consumers after one consumer receives it. |
| **Vance commons / java-commons** | The organisation's shared Java libraries, published to GitHub Packages, versioned together (currently `3.3.4`). |

---

## 4. Where this service sits (system context)

#### What's happening (plain English)

Picture the service as a small workshop with one door in, one door out, and a set of supplies it needs.

Something upstream — an internal service acting on behalf of a customer — has already put document photos into an S3 bucket. It knocks on the door and hands over a note: *"here is a batch ID, here is the customer, here is the bucket, and here are the five files inside it I want you to look at."* The workshop takes the note, files it, and drops five job tickets into an in-tray.

Workers pull tickets from the in-tray one at a time. For each ticket the worker fetches the photo from the bucket, posts it to an outside expert (the LLM, reached through OpenRouter), and writes down the verdict. When the last ticket for a batch is done, the workshop puts a card in a second in-tray; a different worker picks that card up a few seconds later and posts a notice on the company noticeboard (Kafka) saying "batch 12345 is finished — two accepted, one rejected."

Whoever was waiting reads the noticeboard and comes back to the workshop's counter (the GET endpoints) to collect the actual results.

The supplies the workshop needs to open at all: a filing cabinet (PostgreSQL), and — at opening time only — the safe combination and the address book (AWS Secrets Manager and SSM Parameter Store).

#### How it works in code

```mermaid
flowchart LR
    subgraph Callers["Upstream callers"]
        TEN["Registered tenant service<br/>(none wired up yet)"]
        ALB["AWS ALB<br/>target group tg-01-ocr"]
        DDA["Datadog Agent<br/>(sidecar)"]
    end

    subgraph OCR["ocr-service (4 ECS Fargate tasks, eu-west-2)"]
        CTRL["OcrController<br/>POST /api/v1/ocr/process"]
        QCTRL["OcrQueryController<br/>GET requests / groups"]
        HC["HealthController<br/>GET /health"]
        DCON["OcrDocumentConsumer"]
        CCON["OcrCompletionConsumer"]
    end

    subgraph Data["Datastores"]
        PG[("PostgreSQL ocr_db<br/>ocr_requests, ocr_documents,<br/>tenant_configs")]
        S3[("S3 bucket<br/>named per request")]
    end

    subgraph Queues["AWS SQS"]
        DQ["ocr-document-extraction-prod-01.fifo"]
        DDLQ["...-dlq.fifo"]
        CQ["ocr-completion-consumer-prod-01"]
        CDLQ["...-dlq"]
    end

    subgraph External["External / platform"]
        OR["OpenRouter<br/>POST /api/v1/chat/completions"]
        KAF["Kafka topic<br/>from EVENT_TOPIC"]
        SM["AWS Secrets Manager"]
        SSM["AWS SSM Parameter Store"]
    end

    TEN -->|"POST /process<br/>X-Service-Token + X-Tenant-Name"| CTRL
    TEN -->|"GET results"| QCTRL
    ALB -->|"GET /ocr-service/health every 10s"| HC
    DDA -->|"GET /beacon-service/metrics → 404"| HC

    CTRL -->|"INSERT ocr_requests + ocr_documents"| PG
    CTRL -->|"SendMessage 1 per document"| DQ
    QCTRL -->|"SELECT"| PG

    DQ -->|"ReceiveMessage"| DCON
    DCON -->|"UPDATE ocr_documents"| PG
    DCON -->|"GetObject bucket + s3_url"| S3
    DCON -->|"POST chat/completions"| OR
    DCON -->|"SendMessage on completion"| CQ
    DQ -.->|"after maxReceiveCount"| DDLQ

    CQ -->|"ReceiveMessage"| CCON
    CCON -->|"SELECT ocr_requests / count documents"| PG
    CCON -->|"produce Event"| KAF
    CQ -.->|"after maxReceiveCount"| CDLQ

    OCR -->|"at startup only"| SM
    OCR -->|"at startup only"| SSM
```

**Diagram caption:** every arrow is labelled with the actual endpoint, operation or queue name. Note that the two SQS queues are drawn *inside* the boundary of things this service both writes and reads — the service is its own producer and its own consumer for both queues. Nothing external publishes to them. Dotted arrows are DLQ paths that have never been exercised (zero messages in 30 days).

#### Dependency table

| Dependency | Direction | Protocol | What we use it for | If it is down | Owner | Timeout / retry |
|---|---|---|---|---|---|---|
| Registered tenant service | Inbound | HTTPS/JSON | Submits document batches; fetches results | Service idles; no work arrives | Tenant team | Caller's concern |
| AWS ALB | Inbound | HTTP | Health checks; routes external traffic to tasks | Tasks deregistered; service unreachable | Platform/infra | ALB-side config |
| PostgreSQL `ocr_db` | Outbound | JDBC (pgjdbc) via HikariCP | All persistence and all reads | **Total outage.** `POST /process` returns 500; consumers throw and messages redeliver until DLQ | Platform/infra (shared `common-pg` cluster) | Spring Boot HikariCP defaults — no explicit timeouts set. ⚠️ see [§19.6](#196-no-explicit-jdbc-or-hikaricp-timeouts) |
| AWS S3 | Outbound | HTTPS (AWS SDK v2) | `GetObject` to fetch each document image | Every document fails, retries, then `FAILED` | Caller owns the bucket | AWS SDK v2 defaults; no override in `S3Config` |
| SQS document queue | Outbound + inbound | HTTPS (AWS SDK v2) | Fan-out of one message per document | New requests persist as `QUEUED` and are re-published on the caller's next duplicate call | Platform/infra | 2 publish attempts in app code (`OcrRequestService:77`); SDK retries beneath |
| SQS completion queue | Outbound + inbound | HTTPS (AWS SDK v2) | Defers the Kafka publish past DB commit | Request stays `PROCESSED`; **Kafka event never fires** — accepted trade-off | Platform/infra | 2 publish attempts (`OcrRequestCompletionService:54`) |
| OpenRouter | Outbound | HTTPS/JSON | The single vision call per document | Every document fails → retries → `FAILED`. No fallback provider, no circuit breaker | Third party (openrouter.ai) | `llm` OkHttp profile: connect 10 s, read 90 s, write 30 s, **call 140 s**, `retry-attempts: 0` |
| Kafka | Outbound | Kafka protocol | Publishes the completion event | Consumer throws → SQS redelivers → eventually DLQ | Platform/infra | Kafka producer defaults from `KafkaProducerConfig` |
| AWS Secrets Manager | Outbound | HTTPS | DB credentials, LLM API key, service token — **at startup only** | **Application will not start** | Platform/infra | AWS SDK defaults. Observed p50 1.28 s, max 2.38 s |
| AWS SSM Parameter Store | Outbound | HTTPS | Queue URLs, region, model, topic — **at startup only** | **Application will not start** | Platform/infra | AWS SDK defaults. Observed p50 151 ms, max 400 ms |
| Datadog Agent | Outbound | UDP/HTTP to `localhost:8126` / `:8125` | Traces, runtime metrics, profiling | Telemetry lost; app unaffected | Observability | Agent-side |

#### Why it's built this way

**Why the caller uploads to S3 first rather than posting the bytes.** Document images are hundreds of kilobytes to several megabytes. Pushing them through an HTTP API means large request bodies, a body-size limit to tune, memory pressure on the request thread, and the same bytes stored twice. Instead the caller uploads once and passes a pointer. It also means the bucket stays under the caller's ownership and lifecycle policy — this service has no retention obligation for the images themselves.

**Why the bucket name is per-request rather than configuration.** Different tenants and different flows keep documents in different buckets. Commit `70c0390` ("added the s3 bucket in the api call") moved it from config into the request body precisely so that onboarding a new tenant with a new bucket needs no redeploy. The cost is that `bucket_name` is denormalised onto both `ocr_requests` and `ocr_documents`.

> ⚠️ **Gotcha:** the field is called `s3_url` on both the API and the table, but it is **not a URL**. It is a bare S3 object key, e.g. `user_12345/passport_front.jpg`. It is combined with the separate `bucket_name` at fetch time in `OcrDocumentProcessingService.fetchImageAsBase64()` (`service/OcrDocumentProcessingService.java:62`). Passing a real `s3://bucket/key` URL here will fail at `GetObject`.

**Why there is no circuit breaker on OpenRouter.** There genuinely isn't one — no Resilience4j, no fallback provider, no bulkhead. The reasoning is that failure is already asynchronous and bounded: a failing document consumes one consumer thread for at most the 140-second call timeout, then fails and lands in `FAILED`. In prod the first failure is terminal: `processing.max-retries` is **1** (`application-prod.yaml:43`). The base value of 2 applies only to a profile that does not override it (§10.5, §19.17). Nothing user-facing blocks on it. The cost is that a sustained OpenRouter outage will burn the whole retry budget of every in-flight document and mark them all `FAILED`, requiring a manual replay. See [§14](#14-failure-modes--resilience) and [§19.4](#194-no-circuit-breaker-and-no-provider-fallback).

> 💡 **Why:** `retry-attempts: 0` on the `llm` OkHttp client is deliberate, not an oversight. Retrying a 90-second vision call inside the HTTP client would multiply the tail latency and hold the SQS message hostage past its visibility timeout. Retry is handled one level up, by SQS redelivery plus the `retry_count` column.

---

## 5. Architecture overview

### 5.1 Runtime shape

#### What's happening (plain English)

The service runs as four identical copies. Each copy is a single Java process inside a container, and each container runs on AWS's serverless container platform, so there are no servers to patch. Every copy does the same three jobs at once: it answers web requests, it pulls document jobs off a queue with five workers, and it pulls completion notices off a second queue with one worker. There is no leader, no shared memory, no sticky sessions — any copy can serve any request and any copy can process any document. The database and the queues are the only shared state.

#### How it works in code

| Property | Value | Source |
|---|---|---|
| Language / runtime | Java 21 (Eclipse Temurin JDK) | `build.gradle:13`, `docker/Dockerfile-prod:1` |
| Framework | Spring Boot 3.5.11 | `build.gradle:3` |
| Build | Gradle 8.14 (wrapper) | `build.gradle` |
| Web container | Embedded Tomcat, port 8080 | `application.yaml:2`; span tag `server.name:tomcat` |
| Context path | `/ocr-service` | `application.yaml:4` |
| Compute | AWS ECS Fargate | ECS events, span tags |
| Desired tasks (prod) | **4** | `avg:aws.ecs.service.desired{servicename:vance-core-prod-london-01-ocr-service-svc}` = 4 |
| CPU per app container | 1024 units (1 vCPU) | `avg:ecs.fargate.cpu.limit{service:ocr-service}` = 1024 |
| Memory per app container | **2 GiB hard limit** | `avg:container.memory.limit{service:ocr-service}` = 2,147,483,648 |
| Task size | 2.0 vCPU / 4295 MB (task total, incl. sidecars) | Datadog dashboard `6xt-pux-9rh` description |
| JVM flags (prod) | `-Xms2g -Xmx3g -XX:+UseG1GC -XX:MaxGCPauseMillis=100 -XX:+UseStringDeduplication -XX:+UseContainerSupport` | `docker/Dockerfile-prod:40` |
| JVM flags (stage) | `-Xms1g -Xmx1536m` + same GC flags | `docker/Dockerfile-stg:40` |
| Observability agent | `dd-java-agent` 1.56.1, attached via `-javaagent` | `docker/Dockerfile-prod:15,40` |
| Threads | ~51 total | `avg:jvm.thread_count{service:ocr-service}` = 51.03 |

> 🔥 **Incident risk:** `-Xms2g` on a container with a **2 GiB** hard memory limit means the JVM commits the container's entire memory allowance to heap at startup, before counting the ~257 MB of non-heap (metaspace, code cache, thread stacks, direct buffers) that the JVM also needs. `-Xmx3g` allows it to try to grow 1 GiB *beyond* what the container can ever hold. The result is measurable: the container sits at 99.9 % of its limit permanently and is OOM-killed roughly twelve times a day. Full evidence and the fix in [§13.6](#136-infrastructure-profile) and [§19.1](#191-the-jvm-heap-settings-guarantee-oom-kills).

#### Concurrency model per task

```mermaid
flowchart TD
    subgraph Task["One ECS task = one JVM (~51 threads)"]
        direction TB
        T1["Tomcat http-nio-8080-exec-*<br/>serves HTTP; Spring Boot default max 200"]
        T2["ocr-document-consumer x5<br/>poller-count: 5 (prod)"]
        T3["ocr-completion-consumer x1<br/>poller-count: 1"]
        T4["HikariPool-1:housekeeper<br/>connection pool maintenance"]
        T5["dd-trace / dd-profiler threads"]
    end
    T1 --> POOL[("HikariCP connection pool<br/>Spring Boot defaults")]
    T2 --> POOL
    T3 --> POOL
    T4 --> POOL
    POOL --> PG[("PostgreSQL ocr_db")]
```

**Diagram caption:** the thing to look at is that **all** three workloads — HTTP, document consumers, completion consumers — share one HikariCP connection pool with Spring Boot's default sizing (maximum pool size 10). With `poller-count: 5` on 4 tasks, twenty document consumers compete for connections across the fleet, but only five per task against a pool of ten. That is comfortable today; it is a number to revisit if `poller-count` is raised. See [§19.7](#197-connection-pool-sizing-has-never-been-tuned-or-load-tested).

Across the fleet that gives **20 concurrent document pollers** and **4 concurrent completion pollers**. This is directly observable in the SQS empty-receive rate — see [§13.5](#135-async--sqs-profile), where the measured 5:1 ratio between the two queues matches the 5:1 poller ratio exactly.

#### Why it's built this way

Four tasks with no leader election is the simplest thing that survives a single task dying. Because every unit of work is a self-contained SQS message keyed by document ID, and because FIFO deduplication makes redelivery safe, there is nothing to coordinate between tasks. The only cross-task contention is the parent-request row update, and that is handled with optimistic locking rather than a distributed lock — see [§5.5](#55-adr-3-optimistic-locking-on-the-parent-row).

### 5.2 Request lifecycle: load balancer to response

#### What's happening (plain English)

A request arrives at the load balancer, which picks one of the four tasks. Inside that task the request passes two gates before any business code sees it. The first gate stamps a tracking number on the request so every log line it produces can be tied together. The second gate checks the shared secret in the header and slams the door with a 401 if it is missing or wrong. Health checks and monitoring endpoints skip both gates entirely. After that, Spring routes to a controller, the controller does its work, and on the way out the tracking number is wiped from the thread so it cannot leak into the next request that reuses it.

#### How it works in code

```mermaid
sequenceDiagram
    autonumber
    participant C as Caller
    participant ALB as AWS ALB (tg-01-ocr)
    participant RTF as RequestTrackingFilter
    participant ATF as ApiTokenAuthFilter
    participant SEC as Spring SecurityFilterChain
    participant CTL as Controller
    participant SVC as Service layer
    participant DB as PostgreSQL

    C->>ALB: HTTPS request
    ALB->>RTF: forward to one of 4 tasks
    Note over RTF: shouldNotFilter() skips /health and /actuator
    RTF->>RTF: MDC.put("correlationId", x-request-id or random UUID)
    RTF->>RTF: response header x-request-id = correlationId
    RTF->>ATF: chain.doFilter
    Note over ATF: shouldNotFilter() skips /health and /actuator
    ATF->>ATF: compare X-Service-Token to ocr.security.service-token
    alt token missing or wrong
        ATF-->>C: 401 JSON ErrorResponse, chain stops
    else token valid
        ATF->>SEC: chain.doFilter
        SEC->>CTL: anyRequest().permitAll()
        CTL->>SVC: business call
        SVC->>DB: JPA read/write
        DB-->>SVC: rows
        SVC-->>CTL: DTO
        CTL-->>C: 200 / 202 / 4xx / 5xx
    end
    Note over RTF: finally { MDC.clear() }
```

**Diagram caption:** the two filters are both `OncePerRequestFilter`s registered *before* `UsernamePasswordAuthenticationFilter`. Notice that Spring Security itself authorises nothing — `anyRequest().permitAll()`. All authorisation is in `ApiTokenAuthFilter`. Notice also that the MDC is cleared in a `finally` block; without that, a pooled Tomcat thread would carry the previous request's correlation ID into the next one.

Ordering is set in `config/SecurityConfig.java:34`:

```java
.addFilterBefore(requestTrackingFilter, UsernamePasswordAuthenticationFilter.class)
.addFilterBefore(apiTokenAuthFilter, UsernamePasswordAuthenticationFilter.class);
```

`RequestTrackingFilter` additionally carries `@Order(Ordered.HIGHEST_PRECEDENCE)` (`config/RequestTrackingFilter.java:18`) so the correlation ID exists before anything else can log.

The skip rule is identical in both filters and is worth reading carefully (`config/ApiTokenAuthFilter.java:56`):

```java
private boolean isOpenEndpoint(HttpServletRequest request) {
    String uri = request.getRequestURI();
    return uri.contains("/health") || uri.contains("/actuator");
}
```

> ⚠️ **Gotcha:** this is `contains()`, not a path match. Any URI containing the substring `/health` or `/actuator` anywhere bypasses authentication. `POST /api/v1/ocr/process/health` would be unauthenticated (it would then 404, so it is not exploitable today) — but if a future endpoint is ever named with `health` in the path it will be silently public. `contains()` was chosen because the servlet context path `/ocr-service` is included in `getRequestURI()`, so a prefix match would need to account for it. A `startsWith("/ocr-service/health")` check, or `getServletPath()`, would be safer. Tracked in [§19.3](#193-authentication-bypass-check-uses-substring-matching).

### 5.3 ADR-1: separate persistence services purely to make `@Transactional` work

#### What's happening (plain English)

Spring's "make this database work all-or-nothing" annotation is implemented with a wrapper object placed around your class. When an outside caller calls the method, they go through the wrapper and the transaction starts. But when a method inside the class calls *another method in the same class*, the call never leaves the object, never touches the wrapper, and the transaction silently does not start. Your code looks correct, compiles fine, and quietly writes without a transaction.

To make that impossible, every database operation in this service lives in its own dedicated class, so it can only ever be reached from outside. That is why there appear to be twice as many service classes as the logic needs.

#### How it works in code

The pattern appears three times, always as a non-transactional orchestrator plus a transactional persistence class:

| Orchestrator (no `@Transactional`) | Persistence class (`@Transactional`) | What the split protects |
|---|---|---|
| `OcrRequestService` | `OcrRequestPersistenceService` | The insert of the request + its documents |
| `OcrDocumentProcessingService` | `OcrDocumentPersistenceService` | `markProcessing`, `applyResult`, `handleFailure` |
| `OcrRequestCompletionService` | `OcrRequestCompletionPersistenceService` | `doCheckAndUpdate` under `REQUIRES_NEW` |

`OcrRequestCompletionService` is the clearest case. The retry loop and the transactional work *must* be in different classes, because each retry needs a genuinely fresh transaction (`service/OcrRequestCompletionService.java:35`):

```java
for (int attempt = 1; attempt <= MAX_OPTIMISTIC_LOCK_RETRIES; attempt++) {
    try {
        completionReached = ocrRequestCompletionPersistenceService.doCheckAndUpdate(requestId);
        break;
    } catch (OptimisticLockException | ObjectOptimisticLockingFailureException e) {
        log.warn("Optimistic lock conflict on request: {}, attempt: {}/{}", requestId, attempt, MAX_OPTIMISTIC_LOCK_RETRIES);
        if (attempt == MAX_OPTIMISTIC_LOCK_RETRIES) { log.error(...); throw e; }
    }
}
```

and the target (`service/OcrRequestCompletionPersistenceService.java:35`):

```java
@Transactional(propagation = Propagation.REQUIRES_NEW)
public boolean doCheckAndUpdate(String requestId) { ... }
```

#### Why it's built this way

Had the loop and `doCheckAndUpdate` shared a class, the self-invocation would bypass the proxy, `REQUIRES_NEW` would be ignored, and every retry would re-read the same stale entity from the same still-open persistence context — retrying forever against data that can never change. The bug would be invisible in unit tests and would appear in production only under concurrency.

> 💡 **Why:** `REQUIRES_NEW` rather than the default `REQUIRED` matters for the same reason. The caller (`OcrDocumentProcessingService.processDocument`) is not transactional, but if it ever becomes so, `REQUIRED` would join the caller's transaction and the retry loop would again be re-reading stale state. `REQUIRES_NEW` makes the isolation explicit and future-proof.

### 5.4 ADR-2: config-driven provider adapter

#### What's happening (plain English)

The service does not hard-code "use OpenRouter." It defines what an OCR provider must be able to do, collects every implementation available at startup, and picks one by name from a configuration value. Swapping to AWS Textract tomorrow means writing one new class and changing one config string — no edits to any business logic.

#### How it works in code

The contract (`provider/OcrProviderAdapter.java:6`):

```java
public interface OcrProviderAdapter {
    OcrAnalysisResult analyzeDocument(DocumentType type, String base64DataUri);
    String getProviderName();
    boolean supportsDocumentType(DocumentType type);
}
```

The resolver builds a name→adapter map once at startup and looks up by config (`provider/OcrProviderResolver.java:27`):

```java
@PostConstruct
void init() {
    providerMap = providers.stream()
            .collect(Collectors.toMap(OcrProviderAdapter::getProviderName, Function.identity()));
    log.info("Registered OCR providers: {}", providerMap.keySet());
}

public OcrProviderAdapter resolve() {
    String defaultProvider = ocrProcessingProperties.getDefaultProvider();
    OcrProviderAdapter adapter = providerMap.get(defaultProvider);
    if (adapter == null) {
        throw new IllegalStateException("OCR provider not found: '" + defaultProvider + "'. Available: " + providerMap.keySet());
    }
    return adapter;
}
```

The only implementation returns `"openrouter"` (`provider/openrouter/OpenRouterOcrAdapter.java:48`), and `ocr.processing.default-provider` is `${OCR_DEFAULT_PROVIDER:openrouter}` (`application.yaml:93`).

#### Why it's built this way

`@Primary` or `@ConditionalOnProperty` would also work, but both put provider selection into bean wiring, where a misconfiguration produces an obscure startup failure. This design fails loudly and legibly instead: `resolve()` throws `IllegalStateException` naming the bad value *and listing the valid ones*, and that exception is mapped to a 500 with the message passed through (`exception/OcrExceptionHandler.java:158`).

> ⚠️ **Gotcha:** `resolve()` is called **per document**, on the consumer thread, not once at startup. A bad `OCR_DEFAULT_PROVIDER` value therefore does not stop the service booting — it starts happily, passes health checks, and then fails every single document. Look for `IllegalStateException: OCR provider not found` in the logs before assuming an LLM problem. The `supportsDocumentType()` method on the interface is currently dead — `OpenRouterOcrAdapter` returns `true` unconditionally and nothing calls it ([§19.9](#199-dead-code)).

### 5.5 ADR-3: optimistic locking on the parent row

#### What's happening (plain English)

If five documents in one batch finish at nearly the same moment on five different workers, all five try to update the same "batch progress" row. Rather than making them queue up behind a lock, each one carries a version stamp; whoever writes second notices the stamp changed, throws the work away, re-reads and tries again. Three attempts, then it gives up.

#### How it works in code

`entity/OcrRequest.java:51`:

```java
@Version
@Column(name = "version", nullable = false)
Long version;
```

The retry is the loop shown in [§5.3](#53-adr-1-separate-persistence-services-purely-to-make-transactional-work), `MAX_OPTIMISTIC_LOCK_RETRIES = 3` (`service/OcrRequestCompletionService.java:25`).

Crucially, `doCheckAndUpdate` does not increment a counter — it **recounts from the documents table** every time (`service/OcrRequestCompletionPersistenceService.java:40`):

```java
long terminalCount = ocrDocumentRepository.countByRequestIdAndStatusIn(requestId, TERMINAL_STATUSES);
int processedCount = (int) terminalCount;
ocrRequest.setProcessedDocuments(processedCount);
```

#### Why it's built this way

> 💡 **Why:** recounting instead of incrementing is what makes the whole scheme safe. An increment (`processed_documents = processed_documents + 1`) would be wrong under any lost update or duplicate delivery; a recount is idempotent by construction. Even if `doCheckAndUpdate` runs five times for the same document, the count is whatever the documents table says. This is also why a stuck request can be repaired simply by re-triggering the rollup — the truth lives in `ocr_documents`, not in the counter.

The cost is a `SELECT COUNT(*)` per document completion, served by the `idx_ocr_documents_request_id_status` index. With batches of single-digit document counts this is negligible.

> ⚠️ **Gotcha:** `completionReached` is computed as `processedCount >= ocrRequest.getTotalDocuments()` — a `>=`, not `==`. That is deliberate defensive coding, but it also means that if the same `requestId` ever accumulated more documents than `total_documents` records, completion would fire early. Nothing in the current code path can add documents to an existing request, so this is safe today.

### 5.6 ADR-4: the completion event goes through SQS, not a Spring event

#### What's happening (plain English)

When a batch finishes we need to tell the outside world, and we must never announce a result that the database has not actually saved. The obvious approach — fire the announcement right after saving — has a race: the announcement can go out microseconds before the save is durable, and if the save then fails the world has been told about something that never happened.

The service solves this by writing a note to a second queue instead. AWS holds that note for about five seconds before delivering it, by which time the save is certainly committed. A separate worker picks the note up, checks the database really does say "finished," and only then makes the announcement. If the database says otherwise, the note is discarded silently.

#### How it works in code

Three participants:

1. `OcrRequestCompletionPersistenceService.doCheckAndUpdate()` — sets `status = PROCESSED`, `completed_at = now()`, returns `true`. Pure database, `REQUIRES_NEW`.
2. `OcrRequestCompletionService.publishCompletionWithRetry()` (`service/OcrRequestCompletionService.java:53`) — runs **after** the transaction returns, publishes `{"request_id": "..."}` to `ocr-completion-consumer-prod-01`, two attempts.
3. `OcrCompletionConsumer.processMessage()` (`consumer/OcrCompletionConsumer.java:38`) — the guard:

```java
OcrRequest ocrRequest = ocrRequestRepository.findByRequestId(requestId).orElse(null);
if (ocrRequest == null) { log.warn("Request not found for completion notification: {}, skipping", requestId); return; }
if (ocrRequest.getStatus() != OcrRequestStatus.PROCESSED) {
    log.warn("Request {} not in PROCESSED status (current: {}), skipping completion event", requestId, ocrRequest.getStatus());
    return;
}
ocrCompletionEventProducer.publishCompletionEvent(requestId);
```

#### Why it's built this way

This design **replaced** an earlier one, in commits `40bdd6e` and `937876b`. The old design used `ApplicationEventPublisher` plus `@TransactionalEventListener(phase = AFTER_COMMIT)` — and that is still what `service_readme.md` describes. It was correct about ordering but had two flaws the queue fixes:

1. **It did not survive a restart.** A Spring event lives in the JVM's memory. If the task was OOM-killed between commit and listener — and this service is OOM-killed about twelve times a day ([§13.6](#136-infrastructure-profile)) — the event was simply lost, with no trace and no retry. An SQS message survives the process dying.
2. **It had no retry.** The old code swallowed Kafka failures in a `try/catch` and logged. Now, a Kafka failure throws out of the consumer, SQS redelivers after the visibility timeout, and after `maxReceiveCount` the message lands in a DLQ where it is visible and replayable.

The status guard exists because the queue introduces a new failure mode the Spring event did not have: a message can outlive the state that justified it. If the completion transaction somehow rolled back after the message was already sent, the consumer would otherwise announce a completion that never happened. Checking `status == PROCESSED` at consumption time makes the message advisory rather than authoritative.

> ⚠️ **Gotcha:** the ~5 second delivery delay is configured **on the AWS queue**, not anywhere in this repository. Nothing in the code or config files sets it. If the queue is ever recreated without `DelaySeconds`, the consumer can read the message before the producer's transaction has committed, see a non-`PROCESSED` status, log a warning and **drop the completion event permanently** — because the guard returns normally, the message is acknowledged and deleted. This is a silent, permanent data-loss path. See [§19.2](#192-the-completion-guard-can-silently-drop-an-event-forever).

> ❓ **Unverified:** the exact `DelaySeconds`, `VisibilityTimeout`, `ReceiveMessageWaitTimeSeconds` and `maxReceiveCount` on both production queues. These live in infrastructure-as-code outside this repository. The 20-second long-poll wait is inferred from the measured empty-receive rate ([§13.5](#135-async--sqs-profile)); the ~5 s delay is asserted by `README.md` but not verifiable from here.

### 5.7 Full architecture diagram

```mermaid
flowchart TB
    subgraph L1["Edge"]
        ALB["AWS ALB → tg-01-ocr"]
    end
    subgraph L2["Web layer"]
        RTF["RequestTrackingFilter<br/>correlationId into MDC"]
        ATF["ApiTokenAuthFilter<br/>X-Service-Token"]
        OC["OcrController<br/>POST /process"]
        OQC["OcrQueryController<br/>GET requests/groups"]
        HCC["HealthController<br/>GET /health"]
        EH["OcrExceptionHandler<br/>@RestControllerAdvice"]
    end
    subgraph L3["Orchestration (no @Transactional)"]
        ORS["OcrRequestService<br/>idempotency + publish retry"]
        ODPS["OcrDocumentProcessingService<br/>S3 → LLM → persist"]
        ORCS["OcrRequestCompletionService<br/>lock retry + publish retry"]
        OQS["OcrQueryService"]
        TCS["TenantConfigService"]
    end
    subgraph L4["Persistence (@Transactional)"]
        ORPS["OcrRequestPersistenceService"]
        ODPersist["OcrDocumentPersistenceService"]
        ORCPS["OcrRequestCompletionPersistenceService<br/>REQUIRES_NEW"]
    end
    subgraph L5["Provider"]
        RES["OcrProviderResolver"]
        ADP["OpenRouterOcrAdapter"]
        VC["OpenRouterVisionClient<br/>OkHttpRestClient profile 'llm'"]
        PTE["PromptTemplateEngine<br/>ConcurrentHashMap cache"]
    end
    subgraph L6["Consumers"]
        ODC["OcrDocumentConsumer"]
        OCC["OcrCompletionConsumer"]
        OCEP["OcrCompletionEventProducer"]
    end
    subgraph L7["Repositories"]
        RR["OcrRequestRepository"]
        DR["OcrDocumentRepository"]
        TR["TenantConfigRepository"]
    end

    ALB --> RTF --> ATF --> OC
    ATF --> OQC
    ALB --> HCC
    OC --> TCS
    OC --> ORS --> ORPS --> RR
    ORPS --> DR
    OQC --> OQS --> RR
    OQS --> DR
    ODC --> ODPS
    ODPS --> ODPersist --> DR
    ODPS --> RES --> ADP --> VC
    ADP --> PTE
    ODPS --> ORCS --> ORCPS --> RR
    ORCPS --> DR
    OCC --> OCEP --> TCS --> TR
    OCEP --> RR
    OCEP --> DR
    OC -.-> EH
    OQC -.-> EH
```

**Diagram caption:** read this top to bottom as layers. The important structural fact is the strict alternation between layer 3 (orchestration, never transactional, holds retry loops and external calls) and layer 4 (persistence, always transactional, touches only the database). Every arrow crossing from 3 to 4 crosses a Spring proxy boundary — that is the whole point of the split. Dotted lines are exception paths to the `@RestControllerAdvice`.

---

## 6. Codebase tour

#### What's happening (plain English)

The code is organised by *what a thing is*, not by *what feature it belongs to*: all the controllers together, all the entities together, all the services together. There are 60 Java files and 12 prompt text files. If you are looking for where a decision is made, the fastest route is: the endpoint is in `controller/`, the rules are in `service/`, the database shape is in `entity/`, the LLM conversation is in `provider/openrouter/` and — importantly — most of the actual document-reading intelligence is not Java at all, it is the plain-text prompt files under `resources/prompts/`.

#### How it works in code

```
ocr-service/
├── build.gradle                       Java 21, Spring Boot 3.5.11, deps incl. 6 vance-commons libs at 3.3.4
├── settings.gradle                    rootProject.name = 'ocr-service'
├── README.md                          accurate architecture + API reference
├── CLAUDE.md                          project conventions (accurate)
├── service_readme.md                  ⚠️ STALE — describes a removed architecture, see §19.11
├── HELP.md                            (local only: gitignored, not in git) Spring Initializr boilerplate; only real content: package is ocr_service not ocr-service
├── ocr_service_kt.md                  this document (local only: untracked, not in git)
├── docker/
│   ├── Dockerfile-prod                temurin 21, dd-java-agent, -Xms2g -Xmx3g  ← see §19.1
│   └── Dockerfile-stg                 same but -Xms1g -Xmx1536m
├── .github/workflows/
│   ├── ocr-stage.yml                  push to `sandbox` → build → ECR ap-south-1 → force ECS deploy
│   └── ocr-prod.yml                   push to `main` → build → ECR eu-west-2 → force ECS deploy
└── src/
    ├── main/java/tech/vance/ocr_service/
    │   ├── OcrServiceApplication.java          @SpringBootApplication; nothing else
    │   ├── config/                             all Spring wiring
    │   │   ├── SecurityConfig.java             filter chain; anyRequest().permitAll()
    │   │   ├── ApiTokenAuthFilter.java         X-Service-Token check → 401
    │   │   ├── RequestTrackingFilter.java      correlationId → MDC + response header
    │   │   ├── SqsConfig.java                  SqsClient, producer, 2 consumer managers, StartupManager
    │   │   ├── S3Config.java                   S3Client + S3Service beans
    │   │   ├── OkHttpConfig.java               OkHttpClientFactory + llmOkHttpRestClient ("llm" profile)
    │   │   ├── OpenAiConfig.java               OpenRouterVisionClient bean (name is a historical leftover)
    │   │   ├── EventbusConfig.java             KafkaMessageProducer + EventbusProducer
    │   │   ├── JacksonConfig.java              SerdeUtil bean wrapping Spring's ObjectMapper
    │   │   ├── StartupConfigLogger.java        CommandLineRunner; logs resolved config, masks secrets
    │   │   └── properties/                     8 @ConfigurationProperties classes, one per config prefix
    │   ├── controller/
    │   │   ├── HealthController.java           GET /health — no auth
    │   │   ├── OcrController.java              POST /api/v1/ocr/process — the only write endpoint
    │   │   └── OcrQueryController.java         GET requests/{id}/documents, groups/{id}/documents
    │   ├── dto/
    │   │   ├── TenantConfigData.java           shape of the tenant_configs JSONB: { event_name }
    │   │   ├── request/                        OcrProcessRequest, DocumentRequest (+ bean validation)
    │   │   ├── response/                       OcrProcessResponse, OcrDocumentResponse,
    │   │   │                                   OcrRequestDocumentsResponse, OcrGroupDocumentsResponse
    │   │   ├── sqs/                            OcrDocumentMessage, OcrCompletionMessage
    │   │   └── event/                          OcrCompletionEventPayload (the Kafka body)
    │   ├── entity/
    │   │   ├── BaseEntity.java                 UUID id + created_at + updated_at
    │   │   ├── OcrRequest.java                 ocr_requests, @Version optimistic lock
    │   │   ├── OcrDocument.java                ocr_documents, 3 JSONB columns
    │   │   ├── TenantConfig.java               tenant_configs
    │   │   └── enums/                          5 enums — see §11
    │   ├── repository/                         3 Spring Data JPA interfaces, 8 derived queries total
    │   ├── service/                            9 classes — see the orchestrator/persistence split in §5.3
    │   ├── consumer/
    │   │   ├── OcrDocumentConsumer.java        FIFO queue → OcrDocumentProcessingService
    │   │   └── OcrCompletionConsumer.java      standard queue → status guard → Kafka
    │   ├── provider/
    │   │   ├── OcrProviderAdapter.java         the swap-a-provider seam
    │   │   ├── OcrProviderResolver.java        name → adapter, chosen by config
    │   │   ├── dto/OcrAnalysisResult.java      provider-neutral result; note value is Object, not String
    │   │   └── openrouter/
    │   │       ├── OpenRouterOcrAdapter.java   prompt + call + parse
    │   │       ├── OpenRouterVisionClient.java builds the multimodal request, posts it
    │   │       ├── dto/                        VisionRequest/Message/ContentPart/Text/ImageUrl
    │   │       └── prompt/PromptTemplateEngine.java  shell + config, cached per DocumentType
    │   ├── exception/                          6 exception types + OcrExceptionHandler advice
    │   └── util/Base64Util.java                bytes + filename → data: URI with MIME sniffing
    ├── main/resources/
    │   ├── application.yaml                    base config, all envs
    │   ├── application-local.yaml              localhost Postgres + LocalStack SQS
    │   ├── application-dev.yaml                AWS dev (ap-south-1)
    │   ├── application-stg.yaml                AWS stage (ap-south-1), poller-count 3
    │   ├── application-prod.yaml               AWS prod (eu-west-2), poller-count 5, max-retries 1
    │   ├── logback.xml                         console pattern with reqId/docId/corrId
    │   └── prompts/
    │       ├── system_prompt.txt               the fixed shell with {{DOCUMENT_CONFIG}}
    │       └── configs/*.txt                   11 files, one per active DocumentType
    └── test/java/tech/vance/ocr_service/
        └── OcrServiceApplicationTests.java     one empty contextLoads() test — see §18
```

#### Configuration binding: prefix → class

Each `@ConfigurationProperties` class owns exactly one YAML prefix. When you need to know where a property lands, this is the map. Full property reference in [§17.2](#172-full-configuration-reference).

| YAML prefix | Class (`config/properties/`) | Binds |
|---|---|---|
| `queues.ocr-document-processing` | `OcrQueueProperties` | `polling-enabled`, `consumer-url`, `producer-url`, `region`, `poller-count` |
| `queues.ocr-completion-notification` | `OcrCompletionQueueProperties` | same five fields, for the completion queue |
| `aws.s3` | `S3Properties` | `region` |
| `llm` | `LlmProperties` | `host`, `api-key`, `path-prefix`, `model`, `max-tokens`, `temperature` |
| `clients.okhttp` | `OkHttpClientFactoryConfig` | `default-config`, `client-config-map` (the `llm` profile lives here) |
| `events.producer` | `EventProducerProperties` | `default-event-topic`, `producer-config` (a `KafkaProducerConfig` from msg-commons) |
| `ocr.processing` | `OcrProcessingProperties` | `default-provider`, `max-retries` |
| `ocr.security` | `OcrSecurityProperties` | `service-token` |

> ⚠️ **Gotcha — `LlmProperties` is bound to the `llm:` prefix, not `openai:`,** even though the bean that consumes it is created in a class called `OpenAiConfig`. Searching the YAML for `openai` finds nothing.


#### Where to look when you need to change X

| I need to… | Go to |
|---|---|
| Change what fields are extracted from a passport | `src/main/resources/prompts/configs/PASSPORT_FRONT.txt` — **no Java change, no redeploy of logic, but a redeploy of the image** |
| Change the accept/reject rules for all document types | `src/main/resources/prompts/system_prompt.txt` |
| Add a new document type | Add an enum constant to `entity/enums/DocumentType.java`, add `prompts/configs/<NAME>.txt`. Nothing else. |
| Add a request field | `dto/request/OcrProcessRequest.java` + `entity/OcrRequest.java` + a manual DDL migration |
| Add a response field | `dto/response/OcrDocumentResponse.java` + the mapper `OcrQueryService.toDocumentResponse()` |
| Change the LLM model | Config only: `OPENROUTER_MODEL` in SSM Parameter Store. No code change. |
| Add a second OCR provider | Implement `OcrProviderAdapter`, return a new `getProviderName()`, set `OCR_DEFAULT_PROVIDER` |
| Change retry behaviour on a document | `ocr.processing.max-retries` (prod = 1, base default = 2) and `OcrDocumentPersistenceService.handleFailure()` |
| Change who may call the service | `ocr.security.service-token` in Secrets Manager, and `ApiTokenAuthFilter` |
| Onboard a new tenant | Insert a row into `tenant_configs`. **No deploy.** See [§15.6](#156-onboard-a-new-tenant) |
| Change the Kafka event name for a tenant | `UPDATE tenant_configs SET tenant_config = ...` |
| Change queue URLs or region | SSM Parameter Store, then restart tasks |
| Change memory or CPU | The ECS task definition (outside this repo) **and** `docker/Dockerfile-{stg,prod}` `JAVA_TOOL_OPTIONS` together — see [§19.1](#191-the-jvm-heap-settings-guarantee-oom-kills) |

#### Naming conventions the codebase follows

| Convention | Detail |
|---|---|
| Base package | `tech.vance.ocr_service` — underscore, not hyphen (`HELP.md` explains why: `ocr-service` is not a legal Java package name) |
| Lombok everywhere | `@Data @Builder @NoArgsConstructor @AllArgsConstructor` on DTOs and entities; `@RequiredArgsConstructor` + `@FieldDefaults(level = PRIVATE, makeFinal = true)` for constructor injection on beans. **There are no `@Autowired` fields anywhere.** |
| Logging | `@Slf4j`, SLF4J parameterised messages, never string concatenation |
| JSON | Global `SNAKE_CASE`; explicit `@JsonProperty` only on LLM-facing DTOs where the wire format must be pinned regardless of global config |
| Enums in the DB | Always `@Enumerated(EnumType.STRING)` — never ordinal |
| JSONB | Always `@JdbcTypeCode(SqlTypes.JSON)` **plus** `columnDefinition = "jsonb"` |
| Serialisation | `SerdeUtil` from core-commons, never a bare `ObjectMapper` |
| HTTP clients | `OkHttpRestClient` from core-commons, never `RestTemplate` |
| Exceptions | Extend `OcrServiceException`; map to HTTP in `OcrExceptionHandler`, never in the controller |
| Persistence classes | Suffix `PersistenceService`, always `@Transactional`, never call external systems |

#### Why it's built this way

**Why layer-by-type rather than feature-by-feature.** The service has one feature. Slicing by feature would produce a single package containing everything, which is worse than useless. Layering by type also makes the transaction-safety rule from [§5.3](#53-adr-1-separate-persistence-services-purely-to-make-transactional-work) visually enforceable: if a class in `service/` ends in `PersistenceService` it must be transactional and must not call S3, SQS, Kafka or HTTP. That is a rule a reviewer can check by reading the class name.

**Why the domain intelligence lives in text files rather than code.** Eleven prompt configs, roughly 100–150 lines each, encode which fields exist on an Indian passport back page versus a UK driving licence, which regions must not be cropped, and how to handle a masked Aadhaar number. Expressing that in Java would be thousands of lines of per-country conditionals that no compliance analyst could read or review. As text, a compliance specialist can read and correct them directly.

> ⚠️ **Gotcha:** the prompt files are classpath resources baked into the jar (`PromptTemplateEngine.loadResource` uses `ClassPathResource`). "No code change" does **not** mean "no deploy" — editing a prompt still requires a full build, image push and ECS deployment. There is no runtime reload and no way to hot-patch a prompt during an incident.

> ⚠️ **Gotcha:** `config/OpenAiConfig.java` is named after OpenAI but constructs an **OpenRouter** client. The service does not talk to OpenAI directly. Similarly `LlmProperties` is bound to the `llm:` prefix, not `openai:`. This is leftover naming from commit `c9973ac` ("made some changes related to the operouter") and is purely cosmetic.

---

## 7. Data layer

### 7.1 Datastore inventory

#### What's happening (plain English)

The service keeps its own records in a PostgreSQL database. There are only three tables: one for the batch, one for the individual documents in that batch, and one tiny lookup table that says which internal callers are allowed in and what to shout on the noticeboard when their work is done.

It also reads — never writes — from S3, where the caller has already put the images. There is no Redis, no Elasticsearch, no separate cache tier. The only in-memory cache is a small map of assembled prompt text, which is rebuilt on every restart and never invalidated.

#### How it works in code

| Store | Technology | Hosting | What lives there | Written by | Read by |
|---|---|---|---|---|---|
| `ocr_db` | PostgreSQL | Shared cluster `vance-core-prod-london-01-common-pg-db-writer.internal.genorim.xyz:5432`, DB user `ocr_service` | `ocr_requests`, `ocr_documents`, `tenant_configs` | This service only | This service only |
| S3 | AWS S3 | Bucket named per request in the API body | The document images | **The caller**, before calling us | `OcrDocumentProcessingService` via `S3Service.getS3Object()` |
| Prompt cache | `ConcurrentHashMap<DocumentType, String>` | JVM heap, per task | Assembled prompt text | `PromptTemplateEngine` | `OpenRouterOcrAdapter` |

Connection details are visible in the APM span attributes on every `postgresql.query` span:

```
db.instance: ocr_db
db.system:   postgresql
db.user:     ocr_service
db.pool.name: HikariPool-1
peer.hostname: vance-core-prod-london-01-common-pg-db-writer.internal.genorim.xyz
```

#### Why it's built this way

**Why PostgreSQL and not DynamoDB.** The access patterns are relational and small: fetch a parent and its children, count children by status, look up by a natural key. Three of the columns are semi-structured LLM output, which PostgreSQL handles natively as JSONB without giving up transactions. The optimistic-locking rollup in [§5.5](#55-adr-3-optimistic-locking-on-the-parent-row) needs a `SELECT COUNT(*) ... WHERE request_id = ? AND status IN (...)` served by a compound index — trivial in Postgres, awkward in a key-value store.

**Why a shared cluster rather than a dedicated instance.** It is the org-standard `common-pg` cluster used by the other Java services. The trade-off is that a noisy neighbour on that cluster affects this service, and this service's connection pool is one of several competing for the cluster's connection budget.

> ⚠️ **Gotcha:** the JDBC URL points at the **writer** endpoint. There is no reader endpoint configured and no read/write split. The two GET endpoints ([§8](#8-api-surface)), which are pure reads and could be arbitrarily heavy for a large group, hit the primary. If group queries ever become hot, that is the first thing to change.

### 7.2 Schema: `ocr_requests`

#### What's happening (plain English)

One row per batch. It remembers who asked, which bucket the images are in, how many documents were promised, how many have finished, and whether the batch as a whole is not-started, in-flight or done. The `version` column is the concurrency stamp described in [§5.5](#55-adr-3-optimistic-locking-on-the-parent-row).

#### How it works in code

Mapped by `entity/OcrRequest.java`, which extends `entity/BaseEntity.java` for the first three columns.

| Column | Type | Null? | Default | Meaning in plain English | Example |
|---|---|---|---|---|---|
| `id` | `uuid` | NOT NULL | generated by app (`GenerationType.UUID`) | Surrogate primary key. Never used as a business identifier — nothing references it. | `3f2a1c88-9d40-4a1e-b7c9-5e2f1d0a7b34` |
| `created_at` | `timestamp` | NOT NULL | set by Hibernate `@CreationTimestamp` | When the batch was accepted | `2026-09-01 14:29:00.112` |
| `updated_at` | `timestamp` | NOT NULL | set by Hibernate `@UpdateTimestamp` | Last time any column changed — bumped on every rollup | `2026-09-01 14:30:02.771` |
| `request_id` | `varchar` | NOT NULL, **UNIQUE** | — | **The real key.** Caller-supplied idempotency key. Everything joins and looks up on this, not on `id`. | `550e8400-e29b-41d4-a716-446655440000` |
| `user_id` | `varchar` | NOT NULL | — | The end customer the documents belong to. Opaque to this service. | `user_12345` |
| `bucket_name` | `varchar` | NOT NULL | — | S3 bucket holding every image in this batch | `kyc-documents-prod` |
| `tenant_name` | `varchar` | NULL | — | Which internal caller submitted this, from `X-Tenant-Name`. Nullable in the schema but always set on the write path — the controller requires the header. | `app-server` |
| `group_id` | `varchar` | NULL | — | Optional caller key linking several batches about one real-world thing. Opaque; stored and echoed. | `order_12345` |
| `total_documents` | `integer` | NOT NULL | — | How many documents the caller submitted. Set once, never changed. The denominator of completion. | `3` |
| `processed_documents` | `integer` | NULL | `0` set by app builder | How many documents have reached a terminal state. **Recomputed by counting, never incremented.** | `3` |
| `status` | `varchar` | NOT NULL | — | `PENDING`, `PROCESSING` or `PROCESSED`. See [§11.1](#111-ocrrequest-lifecycle). | `PROCESSED` |
| `completed_at` | `timestamp` | NULL | — | When the last document finished. `NULL` until then. | `2026-09-01 14:30:02.769` |
| `version` | `bigint` | NOT NULL | — | Hibernate `@Version` optimistic-lock counter. Incremented on every update; a stale value aborts the write. | `4` |

**Keys, constraints and indexes**

| Kind | Definition | Which query it serves |
|---|---|---|
| Primary key | `id` | Hibernate `findById` (not used on this table in practice) |
| Unique constraint | `request_id` | `OcrRequestRepository.findByRequestId` — the idempotency check, the rollup, the completion consumer, the query API. **Also the mechanism that catches the concurrent-duplicate race** ([§10.4](#104-flow-2c-concurrent-duplicate-race)). |
| Index (declared) | `idx_ocr_requests_user_id (user_id)` | Nothing in the current code. There is no `findByUserId`. |
| Foreign key (inbound) | `ocr_documents.request_id → ocr_requests.request_id` | The parent/child join |

> 🔥 **Incident risk:** `OcrRequestRepository.findByGroupId(String groupId)` — the backing query for `GET /groups/{groupId}/documents` — has **no supporting index**. The only declared index on this table is on `user_id`, which no query uses. Every group lookup is a sequential scan of `ocr_requests`. It is invisible today at zero rows; it becomes a full-table scan on the primary writer once the table grows. Add `CREATE INDEX CONCURRENTLY idx_ocr_requests_group_id ON ocr_requests (group_id) WHERE group_id IS NOT NULL;` before the first tenant goes live. See [§19.5](#195-group_id-queries-have-no-index).

> ⚠️ **Gotcha:** the `@Index` annotations in the entity classes generate **nothing**, because `spring.jpa.hibernate.ddl-auto` is `none` (`application.yaml:20`). They are documentation of intent only. Whether `idx_ocr_requests_user_id` actually exists in the production database cannot be established from this repository — it must be checked with `\d ocr_requests` against the live database. The same caveat applies to every index in this section.

### 7.3 Schema: `ocr_documents`

#### What's happening (plain English)

One row per document. It starts as a pointer to an image plus a declaration of what the caller *thinks* the document is, and ends as either a set of extracted fields or a list of reasons the image was unusable. Alongside the answer it stores the model's own opinions: what it *actually* thought the document was, how sure it was, whether the image was blurry or cropped or a screenshot, and how confident it was overall.

#### How it works in code

Mapped by `entity/OcrDocument.java`, extending `BaseEntity`.

| Column | Type | Null? | Default | Meaning in plain English | Example |
|---|---|---|---|---|---|
| `id` | `uuid` | NOT NULL | app-generated | Primary key — **and** the SQS message deduplication ID, and the `document_id` in the API response | `a1b2c3d4-1111-2222-3333-444455556666` |
| `created_at` | `timestamp` | NOT NULL | `@CreationTimestamp` | When the document row was written | `2026-09-01 14:29:00.118` |
| `updated_at` | `timestamp` | NOT NULL | `@UpdateTimestamp` | Last change — moves on each status transition | `2026-09-01 14:29:45.902` |
| `request_id` | `varchar` | NOT NULL | — | Parent batch. **Foreign key to `ocr_requests.request_id`, not to its `id`.** | `550e8400-e29b-41d4-a716-446655440000` |
| `user_id` | `varchar` | NOT NULL | — | Copied from the parent at insert time | `user_12345` |
| `bucket_name` | `varchar` | NOT NULL | — | Copied from the parent. Used with `s3_url` to fetch the image. | `kyc-documents-prod` |
| `tenant_name` | `varchar` | NULL | — | Copied from the parent | `app-server` |
| `document_type` | `varchar` | NOT NULL | — | What the **caller declared** it is. Selects the prompt config file. | `PASSPORT_FRONT` |
| `document_type_detected` | `varchar` | NULL | — | What the **model actually saw**, free text, lowercase, e.g. `passport`, `driving_licence`, `unknown`. Populated on both accept and reject. Comparing it to `document_type` is how you detect a wrong-document upload. | `passport` |
| `s3_url` | `varchar` | NOT NULL | — | **The S3 object key, not a URL.** Combined with `bucket_name`. | `user_12345/passport_front.jpg` |
| `reference_id` | `varchar` | NULL | — | Caller's identifier for the thing this document is about | `ref_001` |
| `document_reference_type` | `varchar` | NULL | — | What `reference_id` points at: `USER`, `RECIPIENT`, `SOURCE_ACCOUNT`, `TRANSFER` | `USER` |
| `status` | `varchar` | NOT NULL | — | `QUEUED`, `PROCESSING`, `COMPLETED`, `REJECTED`, `FAILED`. See [§11.2](#112-ocrdocument-lifecycle). | `COMPLETED` |
| `validation_result` | `varchar` | NULL | — | `ACCEPT` or `REJECT`. `NULL` while queued/processing, and `NULL` forever if the document ends `FAILED`. | `ACCEPT` |
| `rejection_reasons` | `jsonb` | NULL | — | Array of customer-facing strings. Set **only** on reject. | `["The bottom of the passport bio page is cut off..."]` |
| `extracted_fields` | `jsonb` | NULL | — | Object of `field → {value, confidence, evidence?}`. Set **only** on accept. `value` may be a string, boolean or array. | `{"surname":{"value":"KHAN","confidence":0.97}}` |
| `document_type_confidence` | `numeric` | NULL | — | 0.0–1.0, how sure the model was about `document_type_detected`. Set on **both** accept and reject. | `0.98` |
| `quality_assessment` | `jsonb` | NULL | — | `{is_blurry, is_cropped, is_photocopy, is_screenshot, overall_quality}`. Set on both accept and reject when the model returns it. | `{"is_blurry":false,"is_cropped":true,"is_photocopy":false,"is_screenshot":false,"overall_quality":"good"}` |
| `overall_extraction_confidence` | `numeric` | NULL | — | The **lowest** per-field confidence across all extracted fields (the prompt mandates the minimum, not the average). Set **only** on accept. | `0.72` |
| `retry_count` | `integer` | NULL | `0` set by app builder | How many times processing has thrown. Compared against `ocr.processing.max-retries`. | `0` |
| `error_message` | `text` | NULL | — | `e.getMessage()` of the last exception. Overwritten each failure. | `Failed to parse OCR analysis result for document type: PAN_CARD` |
| `processing_started_at` | `timestamp` | NULL | — | When the document first moved to `PROCESSING`. **Overwritten on every retry.** | `2026-09-01 14:29:03.410` |
| `processing_completed_at` | `timestamp` | NULL | — | When it reached a terminal state. `NULL` for `QUEUED`/`PROCESSING`. | `2026-09-01 14:29:45.899` |

**Keys, constraints and indexes**

| Kind | Definition | Which query it serves |
|---|---|---|
| Primary key | `id` | `OcrDocumentRepository.findById` — the consumer's first action for every message |
| Foreign key | `request_id → ocr_requests(request_id)` | Parent/child integrity |
| Index (declared) | `idx_ocr_documents_request_id_status (request_id, status)` | `countByRequestIdAndStatusIn` (rollup), `countByRequestIdAndStatus` (event payload), `findByRequestIdAndStatus` (stranded-document recovery), and `findByRequestId` / `findByRequestIdIn` via the leading column |
| Index (declared) | `idx_ocr_documents_user_id (user_id)` | Nothing in the current code. There is no `findByUserId`. |

> ⚠️ **Gotcha — the dual mapping of `request_id`.** The entity maps the same column twice, on purpose (`entity/OcrDocument.java:29`):
> ```java
> @ManyToOne(fetch = FetchType.LAZY)
> @JoinColumn(name = "request_id", referencedColumnName = "request_id", nullable = false)
> OcrRequest ocrRequest;
>
> @Column(name = "request_id", insertable = false, updatable = false)
> String requestId;
> ```
> The association is the writable side; the plain `String` is a **read-only shadow** (`insertable = false, updatable = false`) that lets code read the parent key without initialising the lazy proxy and without a second query. This matters because `open-in-view` is `false` (`application.yaml:23`), so touching `getOcrRequest()` outside a transaction throws `LazyInitializationException`. Every read of the parent key in this codebase — `OcrDocumentProcessingService:51`, `OcrQueryService:56` — uses `getRequestId()`, never `getOcrRequest().getRequestId()`. **Keep it that way.** Setting `requestId` directly does nothing; you must set `ocrRequest`.

> ⚠️ **Gotcha — JSONB needs two annotations, not one.** Every JSONB column carries both:
> ```java
> @JdbcTypeCode(SqlTypes.JSON)
> @Column(name = "extracted_fields", columnDefinition = "jsonb")
> String extractedFields;
> ```
> `columnDefinition` only affects DDL generation, which is disabled here — so on its own it does nothing at all. Without `@JdbcTypeCode(SqlTypes.JSON)`, Hibernate 6 binds the value as `varchar` and PostgreSQL rejects it with `column "extracted_fields" is of type jsonb but expression is of type character varying`. This was fixed in commit `a117ae2` ("added the json hibernate type"). **If you add a JSONB column, you need both annotations.**

> ⚠️ **Gotcha:** the JSONB columns are stored as Java `String`. The API returns them as **strings containing JSON**, not as nested JSON objects — see the example response in [§8.3](#83-get-ocr-serviceapiv1ocrrequestsrequestiddocuments). Callers must parse them a second time. Changing this to return real objects would be a breaking API change.

### 7.4 Schema: `tenant_configs`

#### What's happening (plain English)

A tiny allow-list. Each row is one internal service that is permitted to use this API, plus a blob of settings for it. Today the blob holds exactly one setting: the name to put on the Kafka announcement when that tenant's batch finishes. A caller whose name is not in this table is refused with a 422.

#### How it works in code

Mapped by `entity/TenantConfig.java`.

| Column | Type | Null? | Default | Meaning | Example |
|---|---|---|---|---|---|
| `id` | `uuid` | NOT NULL | app-generated | Primary key | `7c1e2a90-3b55-41ab-9d02-88fe4c0a1122` |
| `created_at` | `timestamp` | NOT NULL | `@CreationTimestamp` | When the tenant was onboarded | `2026-08-14 09:12:44.001` |
| `updated_at` | `timestamp` | NOT NULL | `@UpdateTimestamp` | Last config change | `2026-08-14 09:12:44.001` |
| `tenant_name` | `varchar` | NOT NULL, **UNIQUE** | — | Must match the `X-Tenant-Name` header **exactly** — no trimming, no case folding | `app-server` |
| `tenant_config` | `jsonb` | NOT NULL | — | Settings blob. Deserialised into `dto/TenantConfigData.java`, which currently declares exactly one field, `eventName`. | `{"event_name": "ocr_request.completed"}` |

**Keys and indexes**

| Kind | Definition | Query served |
|---|---|---|
| Primary key | `id` | — |
| Unique constraint | `tenant_name` | `TenantConfigRepository.findByTenantName` — called on **every** `POST /process` (tenant validation) and again on **every** completion event (event-name lookup) |

#### Why it's built this way

Putting the allow-list in the database rather than in configuration means onboarding a tenant is a single `INSERT` with no deploy, no restart and no config-store change. That is the right trade for something that changes when a new internal team integrates.

The JSONB column rather than typed columns is future-proofing: adding a per-tenant setting (a rate limit, a model override, a callback URL) means changing `TenantConfigData` and the rows, with no migration.

> ⚠️ **Gotcha:** `TenantConfigData` is deserialised by `SerdeUtil`, which uses the Spring `ObjectMapper` configured with global `SNAKE_CASE` (`application.yaml:14`). So the JSONB key must be `event_name`, matching the Java field `eventName`. Writing `eventName` into the JSONB will deserialise to `null`, and the completion event will be silently skipped with `log.warn("No tenant config or event_name for tenant {}, skipping event", ...)` (`service/OcrCompletionEventProducer.java:46`). **The request still completes successfully; only the notification is lost.**

> ⚠️ **Gotcha:** there is **no caching** of tenant config. `validateTenantExists()` hits the database on every single write request, and `getTenantConfigData()` hits it again on every completion event. For a table that changes on tenant onboarding — perhaps a handful of times ever — this is pure overhead. It is harmless at current volumes and a trivial win (`@Cacheable` or a `ConcurrentHashMap` loaded at startup) if request rates ever climb.

### 7.5 Entity relationship diagram

```mermaid
erDiagram
    OCR_REQUESTS ||--o{ OCR_DOCUMENTS : "request_id — one batch has many documents"
    TENANT_CONFIGS ||..o{ OCR_REQUESTS : "tenant_name — soft reference, NOT a foreign key"

    OCR_REQUESTS {
        uuid id PK
        varchar request_id UK "caller idempotency key; the real join key"
        varchar user_id "end customer"
        varchar bucket_name "S3 bucket for all documents"
        varchar tenant_name "from X-Tenant-Name"
        varchar group_id "optional; links re-upload attempts"
        integer total_documents "denominator of completion"
        integer processed_documents "recounted, never incremented"
        varchar status "PENDING PROCESSING PROCESSED"
        timestamp completed_at
        bigint version "optimistic lock"
        timestamp created_at
        timestamp updated_at
    }

    OCR_DOCUMENTS {
        uuid id PK "also the SQS dedup id"
        varchar request_id FK "references ocr_requests.request_id"
        varchar user_id
        varchar bucket_name
        varchar tenant_name
        varchar document_type "declared by caller"
        varchar document_type_detected "seen by the model"
        varchar s3_url "S3 KEY not a URL"
        varchar reference_id
        varchar document_reference_type "USER RECIPIENT SOURCE_ACCOUNT TRANSFER"
        varchar status "QUEUED PROCESSING COMPLETED REJECTED FAILED"
        varchar validation_result "ACCEPT REJECT"
        jsonb rejection_reasons "reject only"
        jsonb extracted_fields "accept only"
        numeric document_type_confidence
        jsonb quality_assessment
        numeric overall_extraction_confidence "accept only; lowest field confidence"
        integer retry_count
        text error_message
        timestamp processing_started_at
        timestamp processing_completed_at
        timestamp created_at
        timestamp updated_at
    }

    TENANT_CONFIGS {
        uuid id PK
        varchar tenant_name UK "must equal X-Tenant-Name exactly"
        jsonb tenant_config "currently only event_name"
        timestamp created_at
        timestamp updated_at
    }
```

**Diagram caption:** two things to notice. First, the parent/child relationship is on `request_id` (the business key), **not** on `ocr_requests.id` — so `ocr_documents` has no `uuid` foreign key at all. Second, `tenant_name` is drawn with a dotted line because it is a **soft** reference: there is no database foreign key between `ocr_requests.tenant_name` and `tenant_configs.tenant_name`. A tenant row can be deleted while requests referencing it remain, and the only consequence is that the completion event is skipped with a warning.

### 7.6 Enum reference

Every enum value, what it means, who sets it and where it can go next.

**`OcrRequestStatus`** — `entity/enums/OcrRequestStatus.java`

| Value | Meaning | Set by | Transitions to |
|---|---|---|---|
| `PENDING` | Batch accepted and persisted; no document has finished yet | `OcrRequestPersistenceService.persistRequest():49` | `PROCESSING`, or straight to `PROCESSED` if the batch completes in one rollup |
| `PROCESSING` | At least one document terminal, not all | `OcrRequestCompletionPersistenceService:46` (only from `PENDING`, only when `processedCount > 0`) | `PROCESSED` |
| `PROCESSED` | **Terminal.** Every document reached a terminal state | `OcrRequestCompletionPersistenceService:52` | — |

**`OcrDocumentStatus`** — `entity/enums/OcrDocumentStatus.java`

| Value | Meaning | Set by | Transitions to |
|---|---|---|---|
| `QUEUED` | Persisted, awaiting processing. Also the state a document **returns to** after a retryable failure. | `persistRequest():65`; `handleFailure():84` | `PROCESSING` |
| `PROCESSING` | A consumer has claimed it and is working | `OcrDocumentPersistenceService.markProcessing():32` | `COMPLETED`, `REJECTED`, `FAILED`, or back to `QUEUED` |
| `COMPLETED` | **Terminal.** Accepted; fields extracted | `applyResult():48` when `validation_result` is not reject | — |
| `REJECTED` | **Terminal.** Image unusable. *Not an error* — a normal outcome | `applyResult():44` when `validation_result` is `REJECT`/`REJECTED` (case-insensitive) | — |
| `FAILED` | **Terminal.** An exception occurred and retries are exhausted. *Our* failure, not the image's | `handleFailure():79` | — |

**`ValidationResult`** — `entity/enums/ValidationResult.java`: `ACCEPT`, `REJECT`. Set only in `applyResult()`. Remains `NULL` for `FAILED` documents.

**`DocumentType`** — 11 active, 4 deprecated. Set by the caller, never by the service. Deprecated values exist only so old rows still deserialise; they have **no prompt config file**, so submitting one raises `PromptTemplateNotFoundException` inside the consumer and the document ends `FAILED`.

**`DocumentReferenceType`** — `USER`, `RECIPIENT`, `SOURCE_ACCOUNT`, `TRANSFER`. Set by the caller, optional, never interpreted by this service.

> 💡 **Why the accept branch is the `else`.** `applyResult()` tests for rejection first and treats *everything else* as acceptance (`service/OcrDocumentPersistenceService.java:43`):
> ```java
> if ("REJECT".equalsIgnoreCase(validationResult) || "REJECTED".equalsIgnoreCase(validationResult)) { ... }
> else { /* COMPLETED */ }
> ```
> Both spellings are checked because the prompt asks for `"rejected"` while earlier code and the DTO used `"REJECT"`. **The consequence to understand: if the model returns a value nobody anticipated — `"unclear"`, `"error"`, an empty string, or `null` — the document is marked `COMPLETED` and `ACCEPT`, with whatever `extracted_fields` came back (possibly `{}`).** A stricter design would reject unknown verdicts. This bias-to-accept is consistent with the prompt's own instruction to lean towards accepting, but it is a real correctness gap. See [§19.8](#198-unknown-validation-verdicts-are-treated-as-acceptance).

### 7.7 Table → flow cross-reference

Every table, and every flow that touches it.

| Table | Flow | Operation | Columns touched |
|---|---|---|---|
| `ocr_requests` | [F2 New request](#102-flow-2a-submit-documents--new-request) | `SELECT` by `request_id` (idempotency), then `INSERT` | all |
| | [F2b Duplicate](#103-flow-2b-duplicate-request--self-healing-republish) | `SELECT` by `request_id` | `request_id`, `status` |
| | [F2c Concurrent duplicate](#104-flow-2c-concurrent-duplicate-race) | `INSERT` fails on unique constraint, then `SELECT` | `request_id` |
| | [F5 Document processing](#105-flow-3-document-processing-the-core-pipeline) | — (reads only the child) | — |
| | [F6 Completion rollup](#106-flow-4-completion-rollup) | `SELECT` by `request_id`, `UPDATE` | `processed_documents`, `status`, `completed_at`, `version`, `updated_at` |
| | [F7 Completion consumer](#107-flow-5-completion-consumer--kafka-event) | `SELECT` by `request_id` (guard + payload) | `status`, `group_id`, `user_id`, `tenant_name`, `total_documents`, `processed_documents`, `completed_at` |
| | [F8 Query by request](#108-flow-6-get-request-documents) | `SELECT` by `request_id` | all |
| | [F9 Query by group](#109-flow-7-get-group-documents) | `SELECT` by `group_id` — **unindexed** | all |
| `ocr_documents` | [F2 New request](#102-flow-2a-submit-documents--new-request) | `INSERT` batch (`saveAll`) | `request_id`, `user_id`, `bucket_name`, `tenant_name`, `document_type`, `s3_url`, `reference_id`, `document_reference_type`, `status`, `retry_count` |
| | [F2b Duplicate](#103-flow-2b-duplicate-request--self-healing-republish) | `SELECT` by `(request_id, status = QUEUED)` | `id`, `user_id`, `bucket_name`, `document_type`, `s3_url`, `reference_id`, `document_reference_type` |
| | [F5 Document processing](#105-flow-3-document-processing-the-core-pipeline) | `SELECT` by `id`; `UPDATE` ×2 (mark processing, apply result/failure) | `status`, `processing_started_at`, `validation_result`, `rejection_reasons`, `extracted_fields`, `document_type_detected`, `document_type_confidence`, `quality_assessment`, `overall_extraction_confidence`, `processing_completed_at`, `retry_count`, `error_message` |
| | [F6 Completion rollup](#106-flow-4-completion-rollup) | `SELECT COUNT(*)` by `(request_id, status IN terminal)` | `status` |
| | [F7 Completion consumer](#107-flow-5-completion-consumer--kafka-event) | `SELECT COUNT(*)` ×3, one per terminal status | `status` |
| | [F8](#108-flow-6-get-request-documents) / [F9](#109-flow-7-get-group-documents) Query | `SELECT` by `request_id` / `request_id IN (...)` | all |
| `tenant_configs` | [F2 New request](#102-flow-2a-submit-documents--new-request) | `SELECT` by `tenant_name` (validate) | `tenant_name` |
| | [F7 Completion consumer](#107-flow-5-completion-consumer--kafka-event) | `SELECT` by `tenant_name` (read `event_name`) | `tenant_name`, `tenant_config` |

Note what is **absent**: nothing ever `DELETE`s, and nothing updates `tenant_configs`. The service is append-and-update-in-place only.

### 7.8 Caching

#### What's happening (plain English)

The only cache in the service holds the fully assembled instruction text sent to the model. Building it means reading two files off disk and doing a string replacement, which is cheap but pointless to repeat thousands of times. So the first document of a given type builds it and every subsequent document of that type reuses it. The cache is never cleared, never expires, and disappears when the process restarts.

#### How it works in code

`provider/openrouter/prompt/PromptTemplateEngine.java:24`:

```java
String systemPromptTemplate;                                        // loaded once in the constructor
ConcurrentHashMap<DocumentType, String> assembledPromptCache = new ConcurrentHashMap<>();

public String getPrompt(DocumentType documentType) {
    return assembledPromptCache.computeIfAbsent(documentType, this::assemblePrompt);
}
```

| Property | Value |
|---|---|
| Key | `DocumentType` (max 15 entries) |
| Value | Assembled prompt string, roughly 8–12 KB each |
| TTL | None |
| Invalidation | None. Process restart only. |
| Max size | Bounded by the enum — at most 15 entries |
| On miss | `assemblePrompt()` reads `prompts/system_prompt.txt` (already in memory) and `prompts/configs/<TYPE>.txt` from the classpath, substitutes `{{DOCUMENT_CONFIG}}`, logs `Assembled prompt for document type: {} ({} chars)` |
| On a missing config file | `PromptTemplateNotFoundException`, which propagates up and fails the document |

The shell is validated once at construction (`PromptTemplateEngine.java:29`): if `system_prompt.txt` has lost its `{{DOCUMENT_CONFIG}}` placeholder, the constructor throws `IllegalStateException` and **the application will not start**.

#### Why it's built this way

`computeIfAbsent` on a `ConcurrentHashMap` is atomic per key, so five consumer threads hitting `PASSPORT_FRONT` simultaneously produce one assembly, not five. No TTL is needed because the inputs are immutable classpath resources — they cannot change without a new jar, and a new jar means a new process.

> 💡 **Why:** the fail-fast placeholder check in the constructor is deliberate. Losing the `{{DOCUMENT_CONFIG}}` marker would otherwise ship a prompt with no document-specific instructions at all — the model would still respond, plausibly, and produce garbage that looks like real extraction. Failing at boot converts a silent data-quality disaster into a loud deployment failure.

### 7.9 Data volumes, growth and archival

| Measure | Value | Source |
|---|---|---|
| Rows in `ocr_requests` | **0 written in the last 30 days** | Zero SQS messages sent, zero business SQL. See [§13](#13-production-behaviour--metrics-datadog). |
| Rows in `ocr_documents` | **0 written in the last 30 days** | Same |
| Rows in `tenant_configs` | ❓ Unverified — not observable from telemetry | — |
| Storage growth | Effectively zero | — |
| Hottest table (by query count) | None. All 925,441 database round trips in 30 days are HikariCP pool housekeeping, from the `HikariPool-1:housekeeper` thread. | `sum:trace.postgresql.query.hits{service:ocr-service,resource_name:postgresql.query}.as_count()` = 925,441 |

> ⚠️ **Not instrumented — there is no metric for table row counts, table size, or index bloat for `ocr_db`.** No Datadog Database Monitoring is configured for this service's database, and no custom gauge is emitted. **Suggested addition:** enable Datadog DBM on the `common-pg` cluster, or emit a daily gauge `ocr.requests.row_count` and `ocr.documents.row_count` from a scheduled job.

**Archival strategy: there is none.** No TTL, no partitioning, no delete job, no archive table. `ocr_documents` in particular will grow without bound and holds three JSONB columns of extracted personal data per row. Once real traffic starts, this becomes both a storage problem and a data-retention compliance problem — see [§16.5](#165-data-retention-and-deletion).

**Sizing projection.** ❓ Unverified but worth stating so someone can sanity-check it: assume a KYC batch is ~4 documents and `extracted_fields` averages 1.5 KB of JSONB. At 10,000 batches a day that is 40,000 document rows a day, roughly 100 MB a day including the JSONB, or **~36 GB a year** in `ocr_documents` alone. Plan partitioning by `created_at` before that becomes a migration under pressure.

### 7.10 Migrations: how to change this schema safely

#### What's happening (plain English)

There is no migration tool. No Flyway, no Liquibase. The application is explicitly told not to create or alter anything. Somebody runs SQL by hand against the database, and separately somebody merges a code change. Nothing checks that the two agree.

#### How it works in code

`application.yaml:20`:
```yaml
jpa:
  hibernate:
    ddl-auto: none
```
and `build.gradle` contains no Flyway or Liquibase dependency. `CLAUDE.md` states it plainly: *"No Flyway/Liquibase: Database schema managed externally. JPA `ddl-auto: none`."*

#### Why it's built this way

> ❓ **Unverified:** the reason. The most likely explanation is an org-wide convention that DDL on the shared `common-pg` cluster is applied by a platform team or through a tool such as Bytebase — the IDE data-source cache in `.idea/dataSources/` shows a `bytebase_db` alongside `ocr_db` on the same connection, which is suggestive but not proof. Confirm with the platform team.

#### The rules for a safe schema change here

Because there is no automated migration, the ordering discipline has to be manual and strict:

1. **Apply DDL first, deploy code second.** Always. The deploy is a rolling ECS replacement, so old and new code run simultaneously for a minute or two.
2. **Additive only, in one step.** New columns must be `NULL`-able or have a database default. A `NOT NULL` column without a default breaks the *currently running* old code's `INSERT`s.
3. **Never rename or drop in one release.** Add the new column, deploy code that writes both and reads the new one, backfill, deploy code that writes only the new one, and only then drop the old one — at least three releases apart.
4. **Never remove an enum constant.** Values are persisted as strings (`@Enumerated(EnumType.STRING)`); removing a constant makes every historical row containing it fail to deserialise with an `IllegalArgumentException` on read. This is exactly why `AADHAAR_FRONT`, `AADHAAR_BACK`, `DRIVING_LICENSE` and `VOTER_ID` are still in `DocumentType` marked `@Deprecated`.
5. **Adding an enum constant is safe** on the read path but changes the write contract — a caller sending an unknown `document_type` gets a 400 from `HttpMessageNotReadableException` today.
6. **Build indexes with `CONCURRENTLY`.** The database is shared; a plain `CREATE INDEX` takes an `ACCESS EXCLUSIVE`-adjacent lock that blocks writes.
7. **Mirror the change into the entity's `@Index` list even though it does nothing.** It is the only in-repo record of what indexes are supposed to exist.

### 7.11 Sample rows

Anonymised, showing one batch in three states. These illustrate the shape; the values are constructed, not copied from production (there is no production data).

**A batch mid-flight** — one document done, one still queued:

```
ocr_requests
 id                  | 3f2a1c88-9d40-4a1e-b7c9-5e2f1d0a7b34
 request_id          | 550e8400-e29b-41d4-a716-446655440000
 user_id             | user_12345
 bucket_name         | kyc-documents-prod
 tenant_name         | app-server
 group_id            | order_12345
 total_documents     | 2
 processed_documents | 1
 status              | PROCESSING
 completed_at        | NULL
 version             | 1
 created_at          | 2026-09-01 14:29:00.112
 updated_at          | 2026-09-01 14:29:46.004
```

**The accepted document** (`COMPLETED` / `ACCEPT`):

```
ocr_documents
 id                            | a1b2c3d4-1111-2222-3333-444455556666
 request_id                    | 550e8400-e29b-41d4-a716-446655440000
 user_id                       | user_12345
 bucket_name                   | kyc-documents-prod
 tenant_name                   | app-server
 document_type                 | PASSPORT_FRONT
 document_type_detected        | passport
 s3_url                        | user_12345/passport_front.jpg
 reference_id                  | ref_001
 document_reference_type       | USER
 status                        | COMPLETED
 validation_result             | ACCEPT
 rejection_reasons             | NULL
 extracted_fields              | {"surname":{"value":"KHAN","confidence":0.97},
                               |  "given_names":{"value":"MUHAMMED RAJAB","confidence":0.96},
                               |  "date_of_birth":{"value":"1985-03-12","confidence":0.95},
                               |  "passport_number":{"value":"T1234567","confidence":0.94},
                               |  "photo_present":{"value":true,"confidence":1.0}}
 document_type_confidence      | 0.98
 quality_assessment            | {"is_blurry":false,"is_cropped":true,"is_photocopy":false,
                               |  "is_screenshot":false,"overall_quality":"good"}
 overall_extraction_confidence | 0.94
 retry_count                   | 0
 error_message                 | NULL
 processing_started_at         | 2026-09-01 14:29:03.410
 processing_completed_at       | 2026-09-01 14:29:45.899
```

**A rejected document** (`REJECTED` / `REJECT`) — note `extracted_fields` and `overall_extraction_confidence` are both `NULL`:

```
 id                            | b2c3d4e5-2222-3333-4444-555566667777
 document_type                 | BANK_STATEMENT
 document_type_detected        | bank_statement
 status                        | REJECTED
 validation_result             | REJECT
 rejection_reasons             | ["The top of the bank statement is cut off — the account holder
                               |   name and address are not visible. Please re-upload showing the
                               |   full first page including the header with your name and address."]
 extracted_fields              | NULL
 document_type_confidence      | 0.82
 quality_assessment            | {"is_blurry":false,"is_cropped":true,"is_photocopy":false,
                               |  "is_screenshot":false,"overall_quality":"fair"}
 overall_extraction_confidence | NULL
 retry_count                   | 0
 error_message                 | NULL
```

**A failed document** (`FAILED`) — note `validation_result` is `NULL` and `error_message` is set. This is the shape that means *we* broke, not the image:

```
 id                            | c3d4e5f6-3333-4444-5555-666677778888
 document_type                 | PAN_CARD
 document_type_detected        | NULL
 status                        | FAILED
 validation_result             | NULL
 rejection_reasons             | NULL
 extracted_fields              | NULL
 quality_assessment            | NULL
 retry_count                   | 1
 error_message                 | Failed to process document: c3d4e5f6-3333-4444-5555-666677778888
 processing_started_at         | 2026-09-01 14:31:10.002
 processing_completed_at       | 2026-09-01 14:33:31.447
```

**A tenant row:**

```
tenant_configs
 id            | 7c1e2a90-3b55-41ab-9d02-88fe4c0a1122
 tenant_name   | app-server
 tenant_config | {"event_name": "ocr_request.completed"}
 created_at    | 2026-08-14 09:12:44.001
 updated_at    | 2026-08-14 09:12:44.001
```

> 💡 **How to read a document row at a glance.** Look at `status` and `validation_result` together:
> - `COMPLETED` + `ACCEPT` → worked, read `extracted_fields`
> - `REJECTED` + `REJECT` → the image was bad, show `rejection_reasons` to the customer
> - `FAILED` + `NULL` → **we** failed, read `error_message`, the customer did nothing wrong
> - `QUEUED` + `NULL` with `retry_count > 0` → mid-retry
> - `QUEUED` + `NULL` with `retry_count = 0` and an old `created_at` → **stranded**; the SQS publish failed. See [§15.8](#158-investigate-a-stuck-request-end-to-end).

---

## 8. API surface

All endpoints sit under the servlet context path `/ocr-service` (`application.yaml:4`). There are four HTTP endpoints plus Spring Boot Actuator.

### 8.0 Access matrix

| Endpoint | Method | Service token | Tenant header | Documented flow |
|---|---|---|---|---|
| `/ocr-service/health` | GET | No | No | [F1](#101-flow-1-health-check) |
| `/ocr-service/actuator/**` | GET | No | No | [§8.5](#85-actuator) |
| `/ocr-service/api/v1/ocr/process` | POST | **Yes** | **Yes** | [F2](#102-flow-2a-submit-documents--new-request), [F2b](#103-flow-2b-duplicate-request--self-healing-republish), [F2c](#104-flow-2c-concurrent-duplicate-race) |
| `/ocr-service/api/v1/ocr/requests/{requestId}/documents` | GET | **Yes** | No | [F6](#108-flow-6-get-request-documents) |
| `/ocr-service/api/v1/ocr/groups/{groupId}/documents` | GET | **Yes** | No | [F7](#109-flow-7-get-group-documents) |

> 💡 **Why the GETs need a token but not a tenant.** Token authentication is a global servlet filter — a cross-cutting concern applied to everything under `/api/v1/**`. Tenant validation is a single explicit line inside `OcrController.processDocuments()` (`controller/OcrController.java:35`), opted into per endpoint. That split is deliberate: identity of the *caller service* is an infrastructure concern; identity of the *tenant* is a business rule that only the write path currently needs. **The consequence is real and worth stating plainly: any holder of the service token can read any tenant's extracted documents, for any user, via the GET endpoints.** There is no per-tenant authorisation on reads. See [§16.2](#162-authorisation-and-its-limits).

### 8.1 `GET /ocr-service/health`

#### What's happening (plain English)

The load balancer's "are you alive?" poke. It returns a fixed sentence and touches nothing — no database, no queue, no external call. It exists so the load balancer can decide whether to send real traffic to a task.

#### How it works in code

`controller/HealthController.java:12`:

```java
@RestController
@RequestMapping("/health")
public class HealthController {
    @GetMapping
    public ResponseEntity<String> healthCheck() {
        return ResponseEntity.ok("Welcome to vance ocr-service");
    }
}
```

| Property | Value |
|---|---|
| Auth | None. Both filters skip it via `shouldNotFilter()`. |
| Response | `200 OK`, `text/plain`, body `Welcome to vance ocr-service` |
| Failure modes | None reachable — no dependencies |

```bash
curl -i https://<host>/ocr-service/health
# HTTP/1.1 200 OK
# Welcome to vance ocr-service
```

#### Why it's built this way

> ⚠️ **Gotcha — this is a liveness check masquerading as a readiness check.** It reports healthy even when the database is unreachable, the LLM API key is invalid, the SQS consumers have died, or the provider name is misconfigured. The ALB will happily keep a completely non-functional task in rotation. This is not accidental — a health check that depends on Postgres would take every task out of rotation during a database blip, turning a degradation into an outage — but it does mean **"health check green" tells you almost nothing about whether this service works.** Spring Boot Actuator's `/actuator/health` (which does include a `DataSource` indicator) is available and unauthenticated but is not what the ALB uses.

### 8.2 `POST /ocr-service/api/v1/ocr/process`

#### What's happening (plain English)

The only way to give this service work. You hand it a batch identifier of your choosing, the customer it concerns, the bucket the images are in, and a list of documents. It answers immediately — it does not wait for any document to be read. `202` means "new, accepted, I have started." `200` means "I have seen this batch identifier before, and I am not doing it twice."

#### How it works in code

Handler: `controller/OcrController.java:31`.

**Headers**

| Header | Required | Purpose | Failure |
|---|---|---|---|
| `X-Service-Token` | Yes | Static shared secret | `401` from `ApiTokenAuthFilter`, request never reaches the controller |
| `X-Tenant-Name` | Yes | Which internal caller this is | `400` if the header is absent (`MissingRequestHeaderException`); `422` if the value is not in `tenant_configs` |
| `Content-Type` | Yes | `application/json` | `415` from Spring |
| `x-request-id` | No | Correlation ID; echoed back in the response header | Generated if absent |

**Request body** — `dto/request/OcrProcessRequest.java`

| Field | Type | Required | Validation | Meaning |
|---|---|---|---|---|
| `request_id` | string | Yes | `@NotBlank` | Your idempotency key. Must be globally unique per batch. A UUID is the convention. |
| `user_id` | string | Yes | `@NotBlank` | The end customer. Opaque. |
| `bucket_name` | string | Yes | `@NotBlank` | S3 bucket holding **all** documents in this batch |
| `group_id` | string | No | — | Optional key linking several batches about one thing (an order). Opaque; stored and echoed in the completion event. |
| `tenant_name` | string | — | — | **Present in the DTO but ignore it.** The controller overwrites it from the header (`OcrController.java:36`), so anything you send is discarded. |
| `documents` | array | Yes | `@NotNull @NotEmpty @Valid` | One or more documents |

**Each element of `documents`** — `dto/request/DocumentRequest.java`

| Field | Type | Required | Validation | Meaning |
|---|---|---|---|---|
| `document_type` | enum | Yes | `@NotNull` | One of the 11 active `DocumentType` values. Case-insensitive (`accept-case-insensitive-enums: true`). |
| `s3_url` | string | Yes | `@NotBlank` | **The S3 object key**, e.g. `user_12345/passport.jpg`. Not an `s3://` URL. |
| `reference_id` | string | No | — | Your identifier for the subject of this document |
| `document_reference_type` | enum | No | — | `USER`, `RECIPIENT`, `SOURCE_ACCOUNT` or `TRANSFER` |

**Example request**

```bash
curl -i -X POST https://<host>/ocr-service/api/v1/ocr/process \
  -H 'Content-Type: application/json' \
  -H 'X-Service-Token: <token from Secrets Manager>' \
  -H 'X-Tenant-Name: app-server' \
  -H 'x-request-id: 9f1c2d3e4a5b6c7d' \
  -d '{
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "group_id": "order_12345",
    "user_id": "user_12345",
    "bucket_name": "kyc-documents-prod",
    "documents": [
      { "document_type": "PASSPORT_FRONT", "s3_url": "user_12345/passport_front.jpg",
        "reference_id": "ref_001", "document_reference_type": "USER" },
      { "document_type": "BANK_STATEMENT", "s3_url": "user_12345/bank_statement.pdf",
        "reference_id": "ref_002", "document_reference_type": "SOURCE_ACCOUNT" }
    ]
  }'
```

**Response `202 Accepted` — new batch**

```json
{
  "request_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACCEPTED",
  "message": "OCR processing request accepted",
  "documents_queued": 2
}
```

**Response `200 OK` — idempotent duplicate**

```json
{
  "request_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "EXISTS",
  "message": "Request already exists",
  "documents_queued": 0
}
```

The status-code choice is made in the controller (`controller/OcrController.java:43`):

```java
HttpStatus status = "EXISTS".equals(response.getStatus()) ? HttpStatus.OK : HttpStatus.ACCEPTED;
```

**All status codes**

| Code | `error` field | When | Retryable by the caller? |
|---|---|---|---|
| `202` | — | New batch accepted and queued | n/a |
| `200` | — | `request_id` already exists | n/a — you already have a batch |
| `400` | `Validation Failed` | A `@NotBlank`/`@NotNull`/`@NotEmpty` constraint failed. Body includes a `details` array like `["user_id: must not be blank"]`. | No — fix the request |
| `400` | `Malformed Request` | Unparseable JSON, or an unknown enum value for `document_type` / `document_reference_type` | No |
| `400` | `Missing Required Header` | `X-Tenant-Name` absent. Message names the header. | No |
| `401` | `Unauthorized` | `X-Service-Token` missing or wrong, **or the server-side token is unset/blank** | No |
| `422` | `Tenant Not Found` | `X-Tenant-Name` is not a row in `tenant_configs`. Message echoes the name. | No — onboard the tenant |
| `500` | `Database Error` | Any `DataAccessException`. Details logged server-side, never returned. | **Yes** — safe, the operation is idempotent |
| `500` | `Configuration Error` | `IllegalStateException` — e.g. a bad `OCR_DEFAULT_PROVIDER` | No |
| `500` | `Internal Server Error` | Anything else | Yes, with caution |
| `502` | `AWS Service Error` | An AWS `SdkException` escaped to the controller | Yes |

Every error body has the same shape (`exception/OcrExceptionHandler.java:191`):

```json
{
  "status": 422,
  "error": "Tenant Not Found",
  "message": "Tenant not found: 'unknown-tenant'. Not registered in tenant_configs.",
  "details": null,
  "timestamp": "2026-09-01T14:29:00.112"
}
```

**Idempotency, rate limits, pagination, versioning**

| Property | Behaviour |
|---|---|
| Idempotency | Keyed on `request_id`. A repeat returns `200 EXISTS` and **additionally re-publishes any documents still stuck in `QUEUED`** — see [F2b](#103-flow-2b-duplicate-request--self-healing-republish). Re-sending is therefore not merely safe, it is the documented recovery mechanism. |
| Rate limits | **None.** No limiter, no bulkhead, no per-tenant quota anywhere in the service. |
| Pagination | Not applicable — the request carries its own list |
| Versioning | Path-based, `/api/v1/`. One version exists; there is no deprecation policy. |

#### Why it's built this way

**Why `202` rather than `200` for a new batch.** `202 Accepted` is precisely the semantic: received, valid, will be processed, not finished. Returning `200` would imply the documents had been read. The split also gives callers a machine-readable way to distinguish "I created this" from "this already existed" without parsing the body.

> ⚠️ **Gotcha — a `202` does not mean the documents were queued.** `OcrRequestService.processRequest()` calls `publishWithRetry()`, which **catches and logs every exception and never rethrows** (`service/OcrRequestService.java:76`). If both SQS publish attempts fail, the caller still receives `202 ACCEPTED` with `documents_queued: 2` while the documents sit in `QUEUED` forever. This is deliberate — the recovery path is the caller re-sending the same `request_id` — but it means **`202` is a promise of durability, not of progress.** Callers must poll the GET endpoint or wait for the completion event; they must not treat `202` as "work started." See [§14](#14-failure-modes--resilience) row *SQS publish fails after DB commit*.

> ⚠️ **Gotcha — `tenant_name` in the request body is a trap.** The DTO declares it and the field is serialised in examples, but `OcrController.java:36` unconditionally overwrites it with the header value. A caller who sets the body field and omits the header gets a `400`, which is confusing given the body appeared to contain the answer. The field exists only so the DTO can carry the value from controller to service; it should not be in the public request contract.

### 8.3 `GET /ocr-service/api/v1/ocr/requests/{requestId}/documents`

#### What's happening (plain English)

Come back to the counter and collect the results for one batch. You get the batch's own status and progress, plus every document in it with whatever the model found.

#### How it works in code

Handler: `controller/OcrQueryController.java:25` → `OcrQueryService.getDocumentsByRequestId()`.

| Property | Value |
|---|---|
| Auth | `X-Service-Token` required. **No `X-Tenant-Name`, and no tenant scoping.** |
| Path parameter | `requestId` — the caller's original `request_id` |
| Queries run | `ocr_requests` by `request_id` (unique index), then `ocr_documents` by `request_id` (leading column of the compound index) |
| Pagination | **None.** All documents are returned. Unbounded, but bounded in practice by batch size. |

**Response `200 OK`** — `OcrRequestDocumentsResponse`

```json
{
  "request_id": "550e8400-e29b-41d4-a716-446655440000",
  "group_id": "order_12345",
  "user_id": "user_12345",
  "tenant_name": "app-server",
  "status": "PROCESSED",
  "total_documents": 2,
  "processed_documents": 2,
  "completed_at": "2026-09-01T14:30:02.769",
  "documents": [
    {
      "document_id": "a1b2c3d4-1111-2222-3333-444455556666",
      "document_type": "PASSPORT_FRONT",
      "reference_id": "ref_001",
      "document_reference_type": "USER",
      "s3_url": "user_12345/passport_front.jpg",
      "status": "COMPLETED",
      "validation_result": "ACCEPT",
      "extracted_fields": "{\"surname\":{\"value\":\"KHAN\",\"confidence\":0.97}}",
      "rejection_reasons": null,
      "document_type_detected": "passport",
      "document_type_confidence": 0.98,
      "quality_assessment": "{\"is_blurry\":false,\"overall_quality\":\"good\"}",
      "overall_extraction_confidence": 0.94,
      "processing_started_at": "2026-09-01T14:29:03.410",
      "processing_completed_at": "2026-09-01T14:29:45.899"
    }
  ]
}
```

> ⚠️ **Gotcha — the JSONB fields come back as escaped strings, not objects.** `extracted_fields`, `rejection_reasons` and `quality_assessment` are typed `String` in `dto/response/OcrDocumentResponse.java` and are passed through from the entity verbatim (`OcrQueryService.java:99`). Every caller must JSON-parse them a second time. This is a leaky abstraction inherited from storing JSONB as `String` in the entity, and fixing it would break every existing consumer.

**Status codes**

| Code | When |
|---|---|
| `200` | Found |
| `401` | Bad or missing service token |
| `404` | No request with that `requestId` (`RequestNotFoundException` → `Not Found`, message `OcrRequest not found for requestId: <id>`) |
| `500` | Database error |

```bash
curl -s https://<host>/ocr-service/api/v1/ocr/requests/550e8400-e29b-41d4-a716-446655440000/documents \
  -H 'X-Service-Token: <token>' | jq .
```

#### Why it's built this way

Read paths live in a separate controller from the write path — a deliberate command/query split introduced in commit `7336905`. The reasoning is that the two have different auth requirements (tenant vs no tenant), different failure modes, and different scaling characteristics, and keeping them apart makes it obvious at a glance which endpoints mutate state.

Results are **pulled, not pushed**. The completion event carries only counts and identifiers, never the extracted fields. That keeps the Kafka message small and bounded, keeps personal data out of the event bus, and means a consumer that missed an event can still recover by polling.

### 8.4 `GET /ocr-service/api/v1/ocr/groups/{groupId}/documents`

#### What's happening (plain English)

The same as above, but for every batch that shares a group identifier. This is the endpoint you use after a customer has re-uploaded: the first attempt is one batch, the re-upload is a second batch with a fresh batch ID but the same group ID, and this returns both so the caller can work out the current best result per document.

#### How it works in code

Handler: `controller/OcrQueryController.java:33` → `OcrQueryService.getDocumentsByGroupId()` (`service/OcrQueryService.java:39`).

The implementation avoids the N+1 query problem explicitly:

```java
List<OcrRequest> requests = ocrRequestRepository.findByGroupId(groupId);
if (requests.isEmpty()) {
    return OcrGroupDocumentsResponse.builder().groupId(groupId).requests(List.of()).build();
}
List<String> requestIds = requests.stream().map(OcrRequest::getRequestId).toList();
List<OcrDocument> allDocuments = ocrDocumentRepository.findByRequestIdIn(requestIds);
Map<String, List<OcrDocument>> documentsByRequestId =
        allDocuments.stream().collect(Collectors.groupingBy(OcrDocument::getRequestId));
```

Two queries total, regardless of how many batches are in the group, then an in-memory group-by.

**Response `200 OK`** — `OcrGroupDocumentsResponse`

```json
{
  "group_id": "order_12345",
  "requests": [
    { "request_id": "uuid-aaa", "status": "PROCESSED", "total_documents": 2, "processed_documents": 2,
      "documents": [ { "document_type": "PASSPORT_FRONT", "status": "COMPLETED" },
                     { "document_type": "BANK_STATEMENT", "status": "REJECTED" } ] },
    { "request_id": "uuid-bbb", "status": "PROCESSED", "total_documents": 1, "processed_documents": 1,
      "documents": [ { "document_type": "BANK_STATEMENT", "status": "COMPLETED" } ] }
  ]
}
```

**Status codes**

| Code | When |
|---|---|
| `200` | Always, when authenticated — **including when the group does not exist**, in which case `requests` is `[]` |
| `401` | Bad or missing service token |
| `500` | Database error |

#### Why it's built this way

**Why an empty list rather than a 404.** A group is not an entity in this service — there is no `groups` table. `group_id` is an opaque string on `ocr_requests`. "No rows match" is a legitimate empty result, not a missing resource. It also means a caller can poll this endpoint before submitting anything without special-casing a 404.

**Why ordering is unspecified.** `findByGroupId` has no `ORDER BY`, so PostgreSQL returns rows in whatever order it likes. **Callers must not assume the first element is the earliest attempt.** Sort client-side on `completed_at` or `created_at`.

> 🔥 **Incident risk:** as noted in [§7.2](#72-schema-ocr_requests), `group_id` is **not indexed**. Every call to this endpoint sequentially scans `ocr_requests` on the shared primary. At zero rows it is free; at ten million rows it is an outage for every service on that cluster. Index it before the first tenant goes live.

### 8.5 Actuator

Spring Boot Actuator is on the classpath (`build.gradle:41`) with no explicit exposure configuration, so Spring Boot 3 defaults apply: only `/actuator/health` (and `/actuator/info` if populated) are exposed over HTTP. Both filters skip anything containing `/actuator`, so these are **unauthenticated**.

| Endpoint | Auth | Notes |
|---|---|---|
| `GET /ocr-service/actuator/health` | None | Includes Spring's `DataSource` health indicator, so unlike `/health` it *does* reflect database reachability. Useful during an incident. |
| `GET /ocr-service/actuator/info` | None | Empty unless build info is configured |

> ⚠️ **Gotcha:** these are unauthenticated by design, but the exposure set was never explicitly pinned. If someone later sets `management.endpoints.web.exposure.include=*` to debug something, `/actuator/env`, `/actuator/configprops` and `/actuator/heapdump` become publicly readable — and `/actuator/env` would expose resolved configuration. Pin the exposure list explicitly.

---

## 9. Async surface (queues, events, schedulers)

### 9.0 Inventory

| Thing | Type | Name (prod) | Producer | Consumer |
|---|---|---|---|---|
| Document processing queue | SQS **FIFO** | `ocr-document-extraction-prod-01.fifo` | `OcrRequestPersistenceService.publishToSqs()` | `OcrDocumentConsumer` |
| Document DLQ | SQS FIFO | `ocr-document-extraction-prod-01-dlq.fifo` | SQS (redrive) | **Nobody** |
| Completion queue | SQS **standard** | `ocr-completion-consumer-prod-01` | `OcrRequestCompletionService.publishCompletionWithRetry()` | `OcrCompletionConsumer` |
| Completion DLQ | SQS standard | `ocr-completion-consumer-prod-01-dlq` | SQS (redrive) | **Nobody** |
| Completion event | Kafka topic | value of `EVENT_TOPIC` | `OcrCompletionEventProducer` via `EventbusProducer` | Downstream tenant services |
| Scheduled jobs | — | **None** | — | — |

**There are no schedulers.** There is no `@Scheduled`, no `@EnableScheduling`, no cron, no Quartz, no `TaskScheduler` anywhere in the codebase. The only non-request-driven code is `StartupConfigLogger`, a `CommandLineRunner` that runs once at boot. This matters for [§14](#14-failure-modes--resilience): **nothing sweeps up stranded work on a timer.** Every recovery path is either SQS redelivery or a caller re-sending the request.

> ⚠️ **Nothing consumes either DLQ, and no monitor watches their depth.** A message that exhausts its receive count lands in a DLQ and stays there silently and indefinitely. See [§13.10](#1310-monitors-and-alerts) and [§19.10](#1910-dlqs-are-unmonitored-and-unconsumed).

### 9.1 Document processing queue

#### What's happening (plain English)

When a batch of five documents arrives, the service does not process them inside the web request. It writes five job tickets into a queue and answers the caller immediately. Each ticket names exactly one document.

The queue is a FIFO queue, which buys two guarantees. First, all tickets from the same batch are stamped with the batch ID as their *group*, so AWS hands them to workers in the order they were written and will not release the next one until the current one is finished or times out. Second, each ticket is stamped with the document ID as its *deduplication key*, so if the same ticket is written twice within a five-minute window, AWS silently drops the second copy. That second property is what makes the recovery mechanism in [F2b](#103-flow-2b-duplicate-request--self-healing-republish) safe.

#### How it works in code

Publishing (`service/OcrRequestPersistenceService.java:75`):

```java
public void publishToSqs(String requestId, List<OcrDocument> documents) {
    List<SqsMessage> sqsMessages = documents.stream()
        .map(doc -> {
            OcrDocumentMessage message = OcrDocumentMessage.builder()
                    .documentId(doc.getId().toString())
                    .requestId(requestId)
                    .userId(doc.getUserId())
                    .bucketName(doc.getBucketName())
                    .documentType(doc.getDocumentType())
                    .s3Url(doc.getS3Url())
                    .referenceId(doc.getReferenceId())
                    .documentReferenceType(doc.getDocumentReferenceType())
                    .build();
            String data = new String(serdeUtil.serializeObject(message));
            return SqsMessage.toDedupFifoSqsMessage(
                    doc.getId().toString(),   // message id
                    requestId,                // MessageGroupId  → ordering scope
                    doc.getId().toString(),   // MessageDeduplicationId
                    data,
                    Collections.emptyMap());
        })
        .toList();
    sqsMessageProducer.produce(ocrQueueProperties.getProducerUrl(), sqsMessages);
}
```

Consuming (`consumer/OcrDocumentConsumer.java:34`):

```java
private void processMessage(Message message) {
    OcrDocumentMessage documentMessage = null;
    try {
        documentMessage = serdeUtil.deserializeObject(message.body().getBytes(), OcrDocumentMessage.class);
        MDC.put("correlationId", UUID.randomUUID().toString().replace("-", ""));
        MDC.put("requestId", documentMessage.getRequestId());
        MDC.put("documentId", documentMessage.getDocumentId());
        log.info("Received SQS message for document: {}, request: {}, type: {}", ...);
        ocrDocumentProcessingService.processDocument(UUID.fromString(documentMessage.getDocumentId()));
        log.info("Successfully processed document: {}", documentMessage.getDocumentId());
    } catch (Exception e) {
        log.error("Failed to process SQS message for document: {}", docId, e);
        throw new RuntimeException("Failed to process document: " + docId, e);  // ← do not ack
    } finally {
        MDC.clear();
    }
}
```

Wiring (`config/SqsConfig.java:44`) builds a `SqsConsumerManager` with `poolSize = queueProperties.getPollerCount()` and thread prefix `ocr-document-consumer`, started via `StartupManager`.

**Message schema — `OcrDocumentMessage`** (serialised `SNAKE_CASE`)

| Field | Type | Meaning | Example |
|---|---|---|---|
| `document_id` | string (UUID) | `ocr_documents.id`. The only field the consumer actually uses. | `a1b2c3d4-1111-2222-3333-444455556666` |
| `request_id` | string | Parent batch; used for MDC logging | `550e8400-e29b-41d4-a716-446655440000` |
| `user_id` | string | End customer; informational only | `user_12345` |
| `bucket_name` | string | Informational only — the consumer re-reads it from the database | `kyc-documents-prod` |
| `document_type` | enum | Informational only | `PASSPORT_FRONT` |
| `s3_url` | string | Informational only | `user_12345/passport_front.jpg` |
| `reference_id` | string / null | Informational only | `ref_001` |
| `document_reference_type` | enum / null | Informational only | `USER` |

Example message body:

```json
{
  "document_id": "a1b2c3d4-1111-2222-3333-444455556666",
  "request_id": "550e8400-e29b-41d4-a716-446655440000",
  "user_id": "user_12345",
  "bucket_name": "kyc-documents-prod",
  "document_type": "PASSPORT_FRONT",
  "s3_url": "user_12345/passport_front.jpg",
  "reference_id": "ref_001",
  "document_reference_type": "USER"
}
```

> 💡 **Why seven of the eight fields are unused.** `OcrDocumentProcessingService.processDocument(UUID)` takes only the document ID and re-reads everything from the database (`service/OcrDocumentProcessingService.java:35`). That is deliberate: **the database is the single source of truth, and the message is only a pointer.** A message sitting in the queue for an hour cannot carry a stale bucket name or a stale document type into the LLM call. The redundant fields exist purely so a human reading the queue in the AWS console can tell what a message is about without a database lookup.

**Queue properties**

| Property | Value | Source |
|---|---|---|
| Queue type | FIFO | Name ends `.fifo` |
| `MessageGroupId` | `request_id` | `publishToSqs()` |
| `MessageDeduplicationId` | `document_id` (the row's UUID) | `publishToSqs()` |
| Ordering guarantee | Per `request_id`. Documents of one batch are processed strictly in order; different batches proceed in parallel. |
| Delivery guarantee | Exactly-once within the 5-minute dedup window; at-least-once beyond it |
| Consumers per task | `poller-count`: **5** prod, **3** stage, **5** dev (base default: `application-dev.yaml` sets only the completion queue), **1** local | `application-{env}.yaml` |
| Fleet concurrency | 5 × 4 tasks = **20 pollers** in prod | |
| Batch size | ❓ Unverified — set by `SqsClientConfig.defaultConfig()` in msg-commons, not in this repo |
| Visibility timeout | ❓ Unverified — AWS-side |
| Long-poll wait | ~20 s ❓ inferred from the measured empty-receive rate ([§13.5](#135-async--sqs-profile)) |
| `maxReceiveCount` before DLQ | ❓ Unverified — AWS-side |
| DLQ | `ocr-document-extraction-prod-01-dlq.fifo` |

**30-day production numbers** (see [§13.5](#135-async--sqs-profile) for queries)

| Metric | Value |
|---|---|
| Messages sent | **0** |
| Messages received | **0** |
| Empty receives | **2,571,837** |
| Peak backlog (`ApproximateNumberOfMessagesVisible`) | **0** |
| Peak age of oldest message | **0 s** |
| DLQ messages | **0** |

#### Why it's built this way

**Why FIFO rather than a standard queue.** Two reasons, and the deduplication one is the load-bearing one.

1. *Ordering per batch.* Documents of one batch complete in submission order, so the parent rollup's `processed_documents` counter advances monotonically and the "first document done → PENDING to PROCESSING" transition is meaningful.
2. *Deduplication makes recovery safe.* Because `MessageDeduplicationId` is the document's own UUID, re-publishing a message for a document already in flight is a no-op at the AWS level. This is what lets `handleExistingRequest()` blindly re-publish every `QUEUED` document without needing to know whether a message already exists — and it is why the self-healing path in [F2b](#103-flow-2b-duplicate-request--self-healing-republish) cannot cause double processing.

> ⚠️ **Gotcha — the deduplication window is five minutes, and it is the outer bound of the safety guarantee.** SQS FIFO deduplication only suppresses a duplicate within 5 minutes of the original. If a document is genuinely stranded for longer than that (say, an SQS publish failed an hour ago), re-publishing produces a real second message. That is *fine*, because there is a second line of defence: `processDocument()` returns immediately unless the document is `QUEUED` (`service/OcrDocumentProcessingService.java:39`):
> ```java
> if (document.getStatus() != OcrDocumentStatus.QUEUED) {
>     log.warn("Document {} is not in QUEUED status (current: {}), skipping", documentId, document.getStatus());
>     return;
> }
> ```
> **Two independent mechanisms, at different layers, both required.** Remove either one and duplicate processing becomes possible.

> ⚠️ **Gotcha — the status guard is a check, not a lock.** Two consumers reading the same document simultaneously could both see `QUEUED` before either writes `PROCESSING`, and both would proceed — two LLM calls, two `applyResult` writes, double cost. FIFO ordering within a message group makes this extremely unlikely (the same document is in one group and one message), so it has never been an issue, but there is no `SELECT ... FOR UPDATE` and no compare-and-set. If you ever switch this queue to standard, you must add one.

> ⚠️ **Gotcha — throwing to trigger redelivery is load-bearing.** `OcrDocumentConsumer` rethrows on any exception so that `SqsMessageReceiver` does **not** delete the message. Swallowing the exception to "make the logs cleaner" would silently discard work. Note the asymmetry with `OcrDocumentProcessingService`, which deliberately does *not* rethrow once retries are exhausted (`service/OcrDocumentProcessingService.java:52`) — at that point the document is terminally `FAILED` and redelivering would just burn the receive count on a document that will never succeed.

### 9.2 Completion notification queue

#### What's happening (plain English)

A one-line note saying "batch X is finished." It exists purely to put a few seconds and a process boundary between "we saved the result" and "we told the world," so we can never announce something the database has not durably recorded. See the full reasoning in [§5.6](#56-adr-4-the-completion-event-goes-through-sqs-not-a-spring-event).

#### How it works in code

Publishing (`service/OcrRequestCompletionService.java:53`), after the transaction has returned:

```java
private void publishCompletionWithRetry(String requestId) {
    for (int attempt = 1; attempt <= 2; attempt++) {
        try {
            OcrCompletionMessage completionMessage = OcrCompletionMessage.builder().requestId(requestId).build();
            String data = new String(serdeUtil.serializeObject(completionMessage));
            SqsMessage sqsMessage = new SqsMessage(requestId, data, Collections.emptyMap());
            sqsMessageProducer.produce(ocrCompletionQueueProperties.getProducerUrl(), List.of(sqsMessage));
            log.info("Published completion notification to SQS for request: {} (attempt {})", requestId, attempt);
            return;
        } catch (Exception e) {
            log.warn("SQS completion publish failed for request: {}, attempt {}/2", requestId, attempt, e);
            if (attempt == 2) {
                log.error("SQS completion publish exhausted retries for request: {}. "
                        + "Request is in PROCESSED status but completion event will not fire.", requestId);
            }
        }
    }
}
```

**Message schema — `OcrCompletionMessage`**

| Field | Type | Meaning |
|---|---|---|
| `request_id` | string | The batch that finished. That is the entire message. |

```json
{ "request_id": "550e8400-e29b-41d4-a716-446655440000" }
```

**Queue properties**

| Property | Value |
|---|---|
| Queue type | Standard (no ordering needed — exactly one message per batch) |
| Delivery delay | ~5 s, configured **at the AWS queue level**, not in this repo ❓ Unverified |
| Consumers per task | `poller-count`: **1** in every environment |
| Fleet concurrency | 1 × 4 tasks = **4 pollers** |
| Idempotency | The status guard in the consumer. A redelivered message finds the request already `PROCESSED` and **publishes the Kafka event again** — see the gotcha below |
| DLQ | `ocr-completion-consumer-prod-01-dlq` |

**30-day production numbers**

| Metric | Value |
|---|---|
| Messages sent | **0** |
| Messages received | **0** |
| Empty receives | **515,214** |
| Peak backlog | **0** |
| DLQ messages | **0** |

#### Why it's built this way

Standard rather than FIFO because there is exactly one message per batch — nothing to order and nothing to deduplicate at the queue level. A single poller per task is ample: completion messages are one per batch, whereas document messages are N per batch.

> ⚠️ **Gotcha — the completion event is at-least-once, not exactly-once.** The status guard checks `status == PROCESSED`, which stays true forever. So a redelivered completion message (SQS standard queues duplicate occasionally by design; a visibility-timeout expiry during a slow Kafka publish will also do it) results in **a second identical Kafka event**. The two events differ only in the `Event.id` UUID; `request_id`, `entity_id` and all counts are identical. **Downstream consumers must be idempotent on `request_id`.** This is not documented anywhere else and is the most likely integration surprise for the first tenant.

> 🔥 **Incident risk — the guard can silently and permanently drop an event.** If the consumer reads the message *before* the producer's transaction has committed (which happens if the AWS-level delivery delay is ever removed, or if commit is unusually slow), the guard sees a non-`PROCESSED` status, logs a warning, and **returns normally**. Returning normally means the message is acknowledged and deleted. There is no retry, no DLQ, and no alert. The batch stays `PROCESSED` in the database while the downstream system never learns it finished. Because `processDocument` is the only trigger for a rollup and every document is already terminal, **nothing will ever fire that event again.** See [§19.2](#192-the-completion-guard-can-silently-drop-an-event-forever) for the suggested fix (throw instead of return, so SQS redelivers).

### 9.3 Kafka completion event

#### What's happening (plain English)

The public announcement. It says which batch finished, which tenant it belonged to, which group it was part of, and how many documents were accepted, rejected and failed. It does **not** contain any extracted data — consumers come back to the GET endpoints for that. The name of the announcement is chosen per tenant, so different callers can subscribe to different event names on the same topic.

#### How it works in code

`service/OcrCompletionEventProducer.java:33`:

```java
public void publishCompletionEvent(String requestId) {
    OcrRequest ocrRequest = ocrRequestRepository.findByRequestId(requestId)
            .orElseThrow(() -> new RequestNotFoundException(requestId));

    String tenantName = ocrRequest.getTenantName();
    if (tenantName == null || tenantName.isBlank()) {
        log.warn("No tenant name on request {}, skipping completion event", requestId); return; }

    TenantConfigData configData = tenantConfigService.getTenantConfigData(tenantName).orElse(null);
    if (configData == null || configData.getEventName() == null) {
        log.warn("No tenant config or event_name for tenant {}, skipping event", tenantName); return; }

    long completedCount = ocrDocumentRepository.countByRequestIdAndStatus(requestId, OcrDocumentStatus.COMPLETED);
    long rejectedCount  = ocrDocumentRepository.countByRequestIdAndStatus(requestId, OcrDocumentStatus.REJECTED);
    long failedCount    = ocrDocumentRepository.countByRequestIdAndStatus(requestId, OcrDocumentStatus.FAILED);

    OcrCompletionEventPayload payload = OcrCompletionEventPayload.builder()
            .requestId(requestId).groupId(ocrRequest.getGroupId()).userId(ocrRequest.getUserId())
            .tenantName(tenantName).totalDocuments(ocrRequest.getTotalDocuments())
            .processedDocuments(ocrRequest.getProcessedDocuments()).status(ocrRequest.getStatus().name())
            .completedAt(ocrRequest.getCompletedAt() != null ? ocrRequest.getCompletedAt().toString() : null)
            .completedCount((int) completedCount).rejectedCount((int) rejectedCount).failedCount((int) failedCount)
            .build();

    Event kafkaEvent = Event.builder()
            .id(UUID.randomUUID().toString())
            .eventName(configData.getEventName())   // ← per-tenant
            .entityId(requestId).entityType("ocr_request")
            .payload(serdeUtil.serializeObject(payload))
            .build();

    eventbusProducer.produce(kafkaEvent);
    log.info("Published completion event for request: {}, tenant: {}, event: {}", requestId, tenantName, configData.getEventName());
}
```

**Envelope** — `tech.vance.commons.eventbus.dto.Event`

| Field | Value |
|---|---|
| `id` | A fresh random UUID per publish. **Not stable across redeliveries** — do not deduplicate on it. |
| `eventName` | From `tenant_configs.tenant_config->>'event_name'`, e.g. `ocr_request.completed` |
| `entityId` | The `request_id` |
| `entityType` | Literal `"ocr_request"` |
| `payload` | `OcrCompletionEventPayload`, serialised `SNAKE_CASE` |

**Payload — `OcrCompletionEventPayload`**

| Field | Type | Meaning | Example |
|---|---|---|---|
| `request_id` | string | The batch | `550e8400-e29b-41d4-a716-446655440000` |
| `group_id` | string / null | The caller's group key, echoed | `order_12345` |
| `user_id` | string | End customer | `user_12345` |
| `tenant_name` | string | Which tenant | `app-server` |
| `total_documents` | int | How many were submitted | `3` |
| `processed_documents` | int | How many reached a terminal state — equals `total_documents` at this point | `3` |
| `status` | string | Always `"PROCESSED"` at publish time | `PROCESSED` |
| `completed_at` | string / null | `LocalDateTime.toString()`, **no timezone offset** | `2026-09-01T14:30:02.769` |
| `completed_count` | int | Accepted and extracted | `2` |
| `rejected_count` | int | Image unusable — customer action needed | `1` |
| `failed_count` | int | **Our** failure — needs investigation, not a customer re-upload | `0` |

```json
{
  "request_id": "550e8400-e29b-41d4-a716-446655440000",
  "group_id": "order_12345",
  "user_id": "user_12345",
  "tenant_name": "app-server",
  "total_documents": 3,
  "processed_documents": 3,
  "status": "PROCESSED",
  "completed_at": "2026-09-01T14:30:02.769",
  "completed_count": 2,
  "rejected_count": 1,
  "failed_count": 0
}
```

**Topic:** the value of `EVENT_TOPIC` from SSM Parameter Store, wired through `events.producer.default-event-topic` (`application.yaml:86`). ❓ Unverified — the actual topic name is not in the repo.

#### Why it's built this way

**Why one topic and a per-tenant event *name*, rather than one topic per tenant.** Creating and permissioning a Kafka topic is an infrastructure change; adding a row to `tenant_configs` is not. Routing by `eventName` on a shared topic means onboarding a tenant needs zero infrastructure work. The cost is that every consumer sees every tenant's events and must filter — which is why `tenant_name` is in the payload as well as being encoded in the event name.

**Why counts and not content.** Three reasons: the event stays small and bounded regardless of batch size; extracted personal data never enters the event bus, where retention and access control are outside this service's control; and a consumer that missed an event can recover by polling the GET endpoint, which no push-based design would allow.

> ⚠️ **Gotcha — `completed_at` carries no timezone.** It is `LocalDateTime.toString()` of a value produced by `LocalDateTime.now()` on the server (`OcrRequestCompletionPersistenceService.java:53`), so it is the container's local time with no offset and no zone. The container's zone is unset in the Dockerfile, so it will be UTC — but that is a default, not a guarantee. **Consumers should treat this as UTC and should not attempt to parse it as an instant.** See [§12.8](#128-clocks-and-timezones).

> ⚠️ **Gotcha — the two "skip" branches are silent data loss to the consumer.** If `tenant_name` is blank, or the tenant row is gone, or the JSONB key is misspelled, the method logs a warning and returns. The SQS message is then acknowledged, the batch remains `PROCESSED`, and **no event will ever fire for that batch.** The only trace is a `WARN` log line — and [§13.9](#139-logs) shows that this service's logs do not reach Datadog at all, so in practice that trace is invisible. Onboarding checklist item: verify the tenant row and its `event_name` spelling *before* pointing traffic at the service.

> 💡 **Why `failed_count` deserves its own field.** `rejected_count` and `failed_count` are operationally opposite. A rejection means "ask the customer for a better photo." A failure means "something in our pipeline broke — investigate, then replay." Collapsing them into one number would send customers pointless re-upload requests during an OpenRouter outage.

---

## 10. Core flows (deep dives)

Every entry point from the inventory appears here. The flows:

| # | Flow | Entry point |
|---|---|---|
| [10.1](#101-flow-1-health-check) | Health check | `GET /health` |
| [10.2](#102-flow-2a-submit-documents--new-request) | Submit documents — new request | `POST /process` |
| [10.3](#103-flow-2b-duplicate-request--self-healing-republish) | Duplicate request + self-healing republish | `POST /process` |
| [10.4](#104-flow-2c-concurrent-duplicate-race) | Concurrent duplicate race | `POST /process` |
| [10.5](#105-flow-3-document-processing-the-core-pipeline) | Document processing | SQS `ocr-document-extraction-prod-01.fifo` |
| [10.6](#106-flow-4-completion-rollup) | Completion rollup | called from 10.5 |
| [10.7](#107-flow-5-completion-consumer--kafka-event) | Completion consumer → Kafka | SQS `ocr-completion-consumer-prod-01` |
| [10.8](#108-flow-6-get-request-documents) | Fetch one batch | `GET /requests/{id}/documents` |
| [10.9](#109-flow-7-get-group-documents) | Fetch a group | `GET /groups/{id}/documents` |
| [10.10](#1010-flow-8-startup-and-configuration-resolution) | Startup and config resolution | process start |
| [10.11](#1011-flow-9-authentication-and-correlation) | Auth + correlation | every HTTP request |

### 10.1 Flow 1: Health check

#### What's happening (plain English)

Every ten seconds the load balancer asks each of the four running copies whether it is alive. The copy answers with a fixed sentence. That is the whole flow. It accounts for **87 % of all HTTP traffic this service has ever received in production.**

#### How it works in code

```mermaid
sequenceDiagram
    autonumber
    participant ALB as AWS ALB (tg-01-ocr)
    participant F as RequestTrackingFilter / ApiTokenAuthFilter
    participant HC as HealthController

    ALB->>F: GET /ocr-service/health
    Note over F: shouldNotFilter() sees "/health" → both filters skipped
    F->>HC: dispatch
    HC-->>ALB: 200 "Welcome to vance ocr-service"
```

1. ALB issues `GET /ocr-service/health` to a task on port 8080.
2. `RequestTrackingFilter.shouldNotFilter()` (`config/RequestTrackingFilter.java:36`) sees `/health` in the URI and skips — **so health-check requests get no correlation ID and no `x-request-id` response header.**
3. `ApiTokenAuthFilter.shouldNotFilter()` (`config/ApiTokenAuthFilter.java:62`) skips for the same reason.
4. `HealthController.healthCheck()` returns a constant string.

**Data touched:** none. No table, no queue, no external call.
**Transaction boundaries:** none.
**Idempotency:** trivially idempotent.

**Alternate paths:** there are none that this service can produce. A non-200 from this endpoint means the JVM is unresponsive (GC pause, OOM, thread starvation) or the process is gone.

**What you see while it runs**

| Signal | Value |
|---|---|
| APM resource | `GET /health` (server span), `HealthController.healthCheck` (Spring handler span) |
| Metric | `trace.servlet.request.hits{service:ocr-service,env:prod,resource_name:get_/health}` |
| Logs | **None.** The controller logs nothing. |

**Concrete example, with real production numbers:** over the 30 days to 2026-09-01, this flow ran **1,035,499** times — 34,517 per day, 0.399 per second, one every 2.5 seconds across four tasks, i.e. one per task every 10 seconds. Median duration **1.036 ms**; p95 **4.371 ms**; p99 **500.2 ms**; slowest **1,173 ms**.

> ⚠️ **Gotcha — that p99 of 500 ms on a method that returns a constant string is the most useful signal this service currently emits.** A handler doing literally no work cannot take half a second. The p99 is measuring JVM stop-the-world time: GC pauses and the moments before an OOM kill. Since the p50 is 1 ms and the p99 is 500× that, roughly 1 % of health checks land inside a pause. Track this number: **if `GET /health` p99 falls back to single-digit milliseconds, the memory problem in [§19.1](#191-the-jvm-heap-settings-guarantee-oom-kills) is fixed.**

### 10.2 Flow 2a: Submit documents — new request

#### What's happening (plain English)

A caller says: *"Batch 550e8400, customer user_12345, bucket kyc-documents-prod, here are two documents: a passport front and a bank statement."*

The service checks the caller is on the allow-list, checks it has not seen batch 550e8400 before, writes one batch row and two document rows to the database in a single all-or-nothing write, and then — **after** that write is safely committed — drops two job tickets into the queue. It answers `202 Accepted` and hangs up. Nothing has been read yet; nothing will be, until a worker picks a ticket up.

The order matters enormously and is the most important thing to understand about this flow: **the database write and the queue write are two separate steps, and they are not atomic.** The design accepts that, and handles the gap with the recovery mechanism in [10.3](#103-flow-2b-duplicate-request--self-healing-republish).

#### How it works in code

```mermaid
sequenceDiagram
    autonumber
    participant C as Caller
    participant ATF as ApiTokenAuthFilter
    participant OC as OcrController
    participant TCS as TenantConfigService
    participant ORS as OcrRequestService
    participant ORPS as OcrRequestPersistenceService
    participant DB as PostgreSQL
    participant SQS as ocr-document-extraction-prod-01.fifo

    C->>ATF: POST /api/v1/ocr/process
    ATF->>ATF: X-Service-Token == ocr.security.service-token?
    ATF->>OC: pass
    OC->>TCS: validateTenantExists("app-server")
    TCS->>DB: SELECT * FROM tenant_configs WHERE tenant_name = 'app-server'
    DB-->>TCS: 1 row
    OC->>OC: request.setTenantName(header) — MDC.put("requestId", ...)
    OC->>ORS: processRequest(request)
    ORS->>DB: SELECT * FROM ocr_requests WHERE request_id = ?
    DB-->>ORS: empty
    rect rgb(232, 242, 254)
        Note over ORPS,DB: @Transactional — DB only, no external calls
        ORS->>ORPS: persistRequest(request)
        ORPS->>DB: INSERT INTO ocr_requests (status = PENDING)
        ORPS->>DB: INSERT INTO ocr_documents x2 (status = QUEUED)
        DB-->>ORPS: COMMIT
    end
    ORS->>ORPS: publishToSqs(requestId, documents) [attempt 1 of 2]
    ORPS->>SQS: SendMessage x2 (group=requestId, dedup=documentId)
    SQS-->>ORPS: ok
    ORS-->>OC: OcrProcessResponse(status = ACCEPTED, documentsQueued = 2)
    OC-->>C: 202 Accepted
```

**Diagram caption:** the shaded block is the only transaction. Notice `publishToSqs` sits **outside** it. Notice too that the response is built from `documents.size()`, not from anything SQS returned — see the gotcha below.

**Step by step**

1. **`ApiTokenAuthFilter.doFilterInternal()`** (`config/ApiTokenAuthFilter.java:32`) compares `X-Service-Token` to `ocr.security.service-token`. Mismatch, missing, or a blank server-side value → `401` and the chain stops.
2. **`OcrController.processDocuments()`** (`controller/OcrController.java:31`). Spring has already run bean validation on the body; a failure never reaches this method.
3. **`tenantConfigService.validateTenantExists(tenantName)`** (`service/TenantConfigService.java:30`) → `SELECT` on `tenant_configs` by `tenant_name`. Absent → `TenantNotFoundException` → `422`.
4. **`request.setTenantName(tenantName)`** — the header overwrites whatever the body contained.
5. **`MDC.put("requestId", request.getRequestId())`** — from here on every log line in this thread carries `[reqId:550e8400-...]`.
6. `log.info("Received OCR process request: {}, tenant: {}, documents: {}", ...)`.
7. **`OcrRequestService.processRequest()`** (`service/OcrRequestService.java:30`) → `ocrRequestRepository.findByRequestId(...)`. Present → [flow 2b](#103-flow-2b-duplicate-request--self-healing-republish).
8. **`OcrRequestPersistenceService.persistRequest()`** — `@Transactional` (`service/OcrRequestPersistenceService.java:39`):
   - builds and saves `OcrRequest` with `status = PENDING`, `processedDocuments = 0`
   - `log.info("Created OcrRequest: {}, documents: {}", ...)`
   - builds one `OcrDocument` per `DocumentRequest`, each `status = QUEUED`, `retryCount = 0`, copying `userId`, `bucketName`, `tenantName` down from the parent
   - `ocrDocumentRepository.saveAll(documents)`
   - **commit**
9. **`publishWithRetry(requestId, documents)`** (`service/OcrRequestService.java:76`), outside the transaction, up to two attempts, calling `publishToSqs()` which sends one FIFO message per document with `MessageGroupId = requestId` and `MessageDeduplicationId = document.id`.
10. Response built with `status = "ACCEPTED"`, `documentsQueued = documents.size()`; controller maps that to `202`.

**Data written**

| Table | Operation | Columns set |
|---|---|---|
| `ocr_requests` | `INSERT` ×1 | `id`, `request_id`, `group_id`, `user_id`, `bucket_name`, `tenant_name`, `total_documents`, `processed_documents = 0`, `status = PENDING`, `version = 0`, `created_at`, `updated_at`. `completed_at` stays `NULL`. |
| `ocr_documents` | `INSERT` ×N | `id`, `request_id`, `user_id`, `bucket_name`, `tenant_name`, `document_type`, `s3_url`, `reference_id`, `document_reference_type`, `status = QUEUED`, `retry_count = 0`, `created_at`, `updated_at`. All result columns `NULL`. |
| `tenant_configs` | `SELECT` | — |

**Transaction boundaries.** Exactly one transaction, `persistRequest()`. It covers both inserts and nothing else. **An interruption leaves:**

| Interrupted at | State left behind |
|---|---|
| Before or during the transaction | Nothing. Full rollback. The caller sees a `500`; a retry with the same `request_id` behaves as a fresh request. |
| After commit, before/during SQS publish | **Batch `PENDING` + N documents `QUEUED`, no queue messages.** Nothing will ever process them on its own. The caller must re-send the same `request_id` — see [10.3](#103-flow-2b-duplicate-request--self-healing-republish). |
| After some messages published | Mixed: some documents will process, some stranded. The same recovery handles it, because the republish only targets rows still `QUEUED`. |

**Alternate paths**

| Path | Cause | Behaviour |
|---|---|---|
| `401` | Bad/absent token | Filter returns JSON error, controller never invoked |
| `400 Missing Required Header` | No `X-Tenant-Name` | `MissingRequestHeaderException` → handler |
| `400 Validation Failed` | Blank `request_id`, empty `documents`, blank `s3_url`… | `MethodArgumentNotValidException`; `details` lists each field |
| `400 Malformed Request` | Bad JSON or unknown enum value | `HttpMessageNotReadableException` |
| `422 Tenant Not Found` | Tenant not in `tenant_configs` | `TenantNotFoundException` |
| Duplicate `request_id` | Seen before | [10.3](#103-flow-2b-duplicate-request--self-healing-republish) — `200 EXISTS` |
| Concurrent duplicate | Two identical requests race | [10.4](#104-flow-2c-concurrent-duplicate-race) — `200 EXISTS` |
| `500 Database Error` | `DataAccessException` | Rollback, generic message to client, detail logged |
| **SQS publish fails twice** | SQS outage / IAM change | **Still `202`.** Two `WARN` + one `ERROR` logged. Documents stranded. |

**Idempotency and retry semantics.** Fully idempotent on `request_id`. A caller may retry a `500` or a timeout with the identical body indefinitely; the worst outcome is a `200 EXISTS` plus a harmless republish of any stranded documents.

**What you would see while this runs**

| Signal | Value |
|---|---|
| Log | `Received OCR process request: 550e8400-..., tenant: app-server, documents: 2` |
| Log | `Created OcrRequest: 550e8400-..., documents: 2` |
| Log | `Published 2 SQS messages for request: 550e8400-...` (from `publishToSqs`) |
| Log | `Published 2 SQS messages for request: 550e8400-... (attempt 1)` (from `publishWithRetry`) |
| Log prefix | `[reqId:550e8400-...] [docId:] [corrId:9f1c2d3e4a5b6c7d]` |
| APM | `servlet.request` resource `POST /api/v1/ocr/process`; child `spring.handler`; `postgresql.query` spans for the tenant lookup, the duplicate check and the inserts; `aws.http` spans for `Sqs.SendMessage` |
| Metric | `trace.servlet.request.hits{resource_name:post_/api/v1/ocr/process}`, `aws.sqs.number_of_messages_sent{queuename:ocr-document-extraction-prod-01.fifo}` |

> ⚠️ **Note:** the "Published N SQS messages" line appears **twice** per successful publish — once inside `publishToSqs` (`OcrRequestPersistenceService.java:102`) and once in `publishWithRetry` (`OcrRequestService.java:80`). Do not read the duplicate as evidence of a double publish.

**Concrete end-to-end example**

Request:
```
POST /ocr-service/api/v1/ocr/process
X-Service-Token: <token>
X-Tenant-Name: app-server
{"request_id":"550e8400-e29b-41d4-a716-446655440000","group_id":"order_12345",
 "user_id":"user_12345","bucket_name":"kyc-documents-prod",
 "documents":[{"document_type":"PASSPORT_FRONT","s3_url":"user_12345/passport_front.jpg",
               "reference_id":"ref_001","document_reference_type":"USER"},
              {"document_type":"BANK_STATEMENT","s3_url":"user_12345/bank_statement.pdf",
               "reference_id":"ref_002","document_reference_type":"SOURCE_ACCOUNT"}]}
```

Database immediately after the response:
```
ocr_requests:  request_id=550e8400-… status=PENDING total_documents=2 processed_documents=0
               group_id=order_12345 tenant_name=app-server version=0 completed_at=NULL
ocr_documents: id=a1b2c3d4-… document_type=PASSPORT_FRONT  status=QUEUED retry_count=0
               id=b2c3d4e5-… document_type=BANK_STATEMENT  status=QUEUED retry_count=0
```

Queue: two FIFO messages, both `MessageGroupId = 550e8400-…`, deduplication IDs `a1b2c3d4-…` and `b2c3d4e5-…`.

Response: `202` with `{"request_id":"550e8400-…","status":"ACCEPTED","message":"OCR processing request accepted","documents_queued":2}`.

#### Why it's built this way

**Why the SQS publish is outside the transaction.** This is the change made in commits `40bdd6e` and `937876b`, and it is a deliberate swap of one failure mode for another.

Inside the transaction, a publish failure rolls the database back — which sounds better, and `service_readme.md` still argues for it. But it creates the opposite and worse hazard: if the publish *succeeds* and the commit then fails, the queue holds messages for document IDs that do not exist. Those messages cannot be processed, cannot be repaired, and grind through their receive count into a DLQ. It also holds a database transaction open across a network call to AWS, so an SQS slowdown becomes database connection-pool exhaustion.

Outside the transaction, the failure mode is *stranded rows with no messages* — which is detectable (`status = QUEUED`), repairable, and repaired automatically by the caller's next retry. The rule that fell out of this is worth internalising: **prefer the failure that leaves recoverable state in your own database over the one that leaves unrecoverable state in someone else's queue.**

> 💡 **Why `publishWithRetry` swallows the exception rather than returning a 5xx.** If the publish fails, the data is already committed and durable. Returning a `500` would tell the caller "this did not work," which is false — the batch exists and will be picked up on their next retry. Returning `202` with a warning in the logs keeps the caller's model of the world correct. The cost is that the failure is invisible to the caller, which is why the log line at `OcrRequestService.java:86` is worded as an operational instruction: *"Documents are persisted in QUEUED status and will be re-published on next duplicate request."*

### 10.3 Flow 2b: Duplicate request — self-healing republish

#### What's happening (plain English)

The caller sends the same batch identifier again — perhaps because their first call timed out, or their own retry logic fired.

The service does not re-do the work. It looks up the batch, and while it is there it checks something else: *are any of this batch's documents still sitting in the "not started" state?* If so, that means the job tickets never made it to the queue the first time, so it writes them again. The queue's deduplication guarantees that any ticket that *did* make it is not duplicated. Then it answers `200 — already exists`.

This is the entire recovery mechanism for a failed queue publish. There is no background sweeper.

#### How it works in code

```mermaid
sequenceDiagram
    autonumber
    participant C as Caller
    participant ORS as OcrRequestService
    participant DB as PostgreSQL
    participant SQS as ocr-document-extraction-prod-01.fifo

    C->>ORS: POST /process with an existing request_id
    ORS->>DB: SELECT * FROM ocr_requests WHERE request_id = ?
    DB-->>ORS: 1 row
    Note over ORS: log "Duplicate request received: {}"
    ORS->>DB: SELECT * FROM ocr_documents WHERE request_id = ? AND status = 'QUEUED'
    alt some documents still QUEUED
        DB-->>ORS: N rows
        Note over ORS: log "Found N stranded QUEUED documents ... re-publishing to SQS"
        ORS->>SQS: SendMessage x N (dedup = documentId)
        Note over SQS: within 5 min, duplicates are silently dropped
    else none QUEUED
        DB-->>ORS: empty
    end
    ORS-->>C: 200 {"status":"EXISTS","documents_queued":0}
```

**Diagram caption:** note the response always says `documents_queued: 0` even when N documents were just republished — the field describes newly *created* documents, of which there are none.

Implementation (`service/OcrRequestService.java:58`):

```java
private OcrProcessResponse handleExistingRequest(OcrRequest existingRequest) {
    List<OcrDocument> queuedDocuments = ocrDocumentRepository.findByRequestIdAndStatus(
            existingRequest.getRequestId(), OcrDocumentStatus.QUEUED);

    if (!queuedDocuments.isEmpty()) {
        log.info("Found {} stranded QUEUED documents for request: {}, re-publishing to SQS",
                queuedDocuments.size(), existingRequest.getRequestId());
        publishWithRetry(existingRequest.getRequestId(), queuedDocuments);
    }

    return OcrProcessResponse.builder()
            .requestId(existingRequest.getRequestId())
            .status("EXISTS").message("Request already exists").documentsQueued(0).build();
}
```

**Data touched:** `ocr_requests` `SELECT` by `request_id`; `ocr_documents` `SELECT` by `(request_id, status = QUEUED)` — served by `idx_ocr_documents_request_id_status`. **No writes at all.**

**Transaction boundaries:** none. Both reads are outside any transaction.

**Alternate paths**

| Path | Behaviour |
|---|---|
| No `QUEUED` documents (normal case) | Two selects, `200 EXISTS`, nothing published |
| Some `QUEUED` documents (recovery case) | Republish, `200 EXISTS` |
| Republish fails twice | Still `200 EXISTS`. Documents remain stranded. The caller can try again. |
| Body differs from the original | **Silently ignored.** The new body is never compared and never applied — the stored batch wins. See gotcha. |

**Idempotency:** this *is* the idempotency path. Calling it a hundred times is safe.

**What you would see**

| Signal | Value |
|---|---|
| Log (always) | `Duplicate request received: 550e8400-...` |
| Log (recovery only) | `Found 2 stranded QUEUED documents for request: 550e8400-..., re-publishing to SQS` |
| Log (recovery only) | `Published 2 SQS messages for request: 550e8400-... (attempt 1)` |
| APM | `POST /api/v1/ocr/process` with two `postgresql.query` children and, in the recovery case, `aws.http` `Sqs.SendMessage` |

**Concrete example.** SQS had an outage at 14:29. The caller retries at 14:35:

- 14:29:00 — `202 ACCEPTED`, batch `PENDING`, both documents `QUEUED`, **zero queue messages** (both publish attempts failed; `ERROR SQS publish exhausted retries for request: 550e8400-…` in the logs).
- 14:35:00 — the caller re-sends the identical body. Log: `Duplicate request received`, then `Found 2 stranded QUEUED documents…`, then `Published 2 SQS messages…`. Response `200 EXISTS`.
- 14:35:04 — both documents processed normally.

Six minutes have passed, so the 5-minute deduplication window has expired. It does not matter: no messages existed to duplicate. Had the outage been partial — say one message got through at 14:29 and the caller retried at 14:35 — the already-published document would by then be `COMPLETED` or `PROCESSING`, so `findByRequestIdAndStatus(..., QUEUED)` would not return it, and it would not be republished. **The status filter is the real protection; deduplication is the belt to its braces.**

#### Why it's built this way

**Why recovery is caller-driven rather than a background job.** A sweeper would need to distinguish "stranded" from "queued five seconds ago and about to be picked up" — which means a staleness threshold, which means a config value to tune, a scheduler, leader election across four tasks (or accepting that four sweepers race), and a new class of bug where the sweeper republishes work that is already in flight. Folding the repair into the duplicate path costs one extra indexed `SELECT` on a code path that already exists, needs no coordination, and is correct by construction because the caller is the one who knows they did not get an answer.

The trade-off is stated plainly: **if the caller never retries, the documents are stranded forever.** There is no other recovery. See [§15.8](#158-investigate-a-stuck-request-end-to-end) for the manual repair.

> ⚠️ **Gotcha — the duplicate path ignores the new request body entirely.** If a caller re-sends `request_id` 550e8400 with a *different* document list, the new list is discarded without comment and the original batch is returned. This is correct idempotency semantics, but there is no validation that the bodies match and no warning logged, so a caller that accidentally reuses a `request_id` for a genuinely different batch will silently get someone else's results. **The `request_id` uniqueness burden is entirely on the caller.**

> ⚠️ **Gotcha — a document stuck in `PROCESSING` is not repaired by this path.** The republish only targets `QUEUED`. If a task is OOM-killed *between* `markProcessing()` and `applyResult()` — which, given ~12 OOM kills a day ([§13.6](#136-infrastructure-profile)), is a real scenario — the document is left `PROCESSING` forever. The SQS message will redeliver (it was never acknowledged), but `processDocument()` will see `status != QUEUED` and skip it. Nothing else will touch it. **This is the single most likely way to get a permanently stuck batch, and it requires manual repair.** See [§14](#14-failure-modes--resilience) and [§19.12](#1912-a-task-killed-mid-document-strands-it-in-processing-forever).

### 10.4 Flow 2c: Concurrent duplicate race

#### What's happening (plain English)

Two identical requests arrive at the same millisecond, land on two different copies of the service, and both look up the batch identifier before either has written it. Both conclude "this is new" and both try to create it. The database's uniqueness rule lets exactly one succeed; the other is rejected. Rather than surfacing that as an error, the loser catches the rejection, re-reads the row the winner just wrote, and returns the same clean "already exists" answer the caller would have got from an ordinary duplicate.

#### How it works in code

```mermaid
sequenceDiagram
    autonumber
    participant A as Caller thread A (task 1)
    participant B as Caller thread B (task 2)
    participant DB as PostgreSQL

    par both check first
        A->>DB: SELECT ... WHERE request_id = ?
        DB-->>A: empty
    and
        B->>DB: SELECT ... WHERE request_id = ?
        DB-->>B: empty
    end
    A->>DB: INSERT ocr_requests + ocr_documents
    DB-->>A: COMMIT
    B->>DB: INSERT ocr_requests
    DB-->>B: ERROR duplicate key on request_id
    Note over B: DataIntegrityViolationException
    Note over B: log "Concurrent duplicate request detected: {}"
    B->>DB: SELECT ... WHERE request_id = ?
    DB-->>B: the row A just wrote
    B->>B: handleExistingRequest(row)
    A-->>A: 202 ACCEPTED
    B-->>B: 200 EXISTS
```

**Diagram caption:** the two callers get *different* status codes for the same logical outcome — A gets `202`, B gets `200`. Both are correct, and a caller retrying an ambiguous request must treat both as success.

Implementation (`service/OcrRequestService.java:37`):

```java
List<OcrDocument> documents;
try {
    documents = ocrRequestPersistenceService.persistRequest(request);
} catch (DataIntegrityViolationException e) {
    log.info("Concurrent duplicate request detected: {}", request.getRequestId());
    OcrRequest concurrentRequest = ocrRequestRepository.findByRequestId(request.getRequestId())
            .orElseThrow(() -> new IllegalStateException(
                    "Request not found after DataIntegrityViolationException for requestId: " + request.getRequestId()));
    return handleExistingRequest(concurrentRequest);
}
```

**Data touched:** loser does a failed `INSERT` (rolled back) then a `SELECT`. No partial rows — the whole `persistRequest` transaction rolls back, so the loser never leaves orphan `ocr_documents`.

**Transaction boundaries:** the loser's transaction rolls back entirely. The winner's commits.

**Alternate paths**

| Path | Behaviour |
|---|---|
| Loser's re-read finds the row | `200 EXISTS` (and possibly a republish, via `handleExistingRequest`) |
| Loser's re-read finds nothing | `IllegalStateException` → `500 Configuration Error`. Only possible if the winner rolled back after the loser's constraint violation — a near-impossible interleaving. |
| A `DataIntegrityViolationException` for some *other* reason (a `NOT NULL` violation, say) | **Misdiagnosed as a concurrent duplicate.** The re-read finds nothing, so the caller gets a `500` with the message `Request not found after DataIntegrityViolationException…` — confusing, but it does fail rather than silently succeed. |

**Idempotency:** preserved. Exactly one batch exists afterwards.

**What you would see:** `INFO Concurrent duplicate request detected: 550e8400-...` — this log line is the *only* way to know the race happened, since the response is indistinguishable from an ordinary duplicate.

#### Why it's built this way

The check-then-insert pattern is inherently racy across four stateless tasks. The alternatives are a distributed lock (new infrastructure, new failure mode), `SELECT ... FOR UPDATE` (nothing to lock — the row does not exist yet), or `INSERT ... ON CONFLICT DO NOTHING` (not expressible through Spring Data JPA's `save()`).

Catching the constraint violation uses the database's own uniqueness guarantee as the arbiter — which is exactly what it is for — and converts a nasty `500` into a clean `200`. The `request_id` unique constraint is therefore **not decoration; it is a load-bearing concurrency-control mechanism.** Dropping it would let two batches with the same `request_id` exist, which would break the rollup, the completion event and both GET endpoints.

> ⚠️ **Gotcha — `DataIntegrityViolationException` is caught broadly.** Spring maps *every* constraint violation to that one exception type: unique, not-null, foreign key, check. The code assumes it always means "duplicate `request_id`". A genuine schema mismatch — someone adds a `NOT NULL` column without a default — would be reported to the caller as `500 Request not found after DataIntegrityViolationException`, which points at the wrong thing entirely. **If you see that message in the logs, look at the original `DataIntegrityViolationException` stack trace above it, not at concurrency.**

### 10.5 Flow 3: Document processing (the core pipeline)

#### What's happening (plain English)

This is the flow the whole service exists for.

A worker picks a job ticket off the queue. The ticket says "document a1b2c3d4." The worker looks that document up in the database. If it is not in the "not started" state — because someone else already took it, or it already finished — the worker puts the ticket down and walks away.

Otherwise it marks the document "in progress," downloads the image from S3, and turns the raw bytes into a text string the model can accept (base64, prefixed with the image type). It then assembles the instructions: the fixed rulebook, with the passport-specific section spliced in where the placeholder is. It posts the instructions and the image to OpenRouter and waits — up to 140 seconds.

The model replies with a single JSON object holding both a verdict and, if the verdict is "accepted," every field it could read with a confidence score for each. The worker writes that into the document row: `COMPLETED` with fields, or `REJECTED` with reasons. Then it asks "is the whole batch finished now?" and moves on to the next ticket.

If anything at all went wrong — S3 404, model timeout, unparseable reply — the worker increments a failure counter on the document. If the counter has hit the limit, the document is marked permanently failed and the batch is re-checked for completion. If not, the document is put back to "not started" and the worker deliberately throws, so the queue redelivers the ticket.

#### How it works in code

```mermaid
sequenceDiagram
    autonumber
    participant SQS as ocr-document-extraction-prod-01.fifo
    participant DC as OcrDocumentConsumer
    participant PS as OcrDocumentProcessingService
    participant PERS as OcrDocumentPersistenceService
    participant DB as PostgreSQL
    participant S3 as AWS S3
    participant RES as OcrProviderResolver
    participant AD as OpenRouterOcrAdapter
    participant PTE as PromptTemplateEngine
    participant VC as OpenRouterVisionClient
    participant OR as OpenRouter API
    participant CS as OcrRequestCompletionService

    SQS->>DC: ReceiveMessage (long poll)
    DC->>DC: deserialize OcrDocumentMessage — MDC reqId/docId/corrId
    DC->>PS: processDocument(UUID)
    PS->>DB: SELECT * FROM ocr_documents WHERE id = ?
    alt not found
        DB-->>PS: empty
        PS-->>DC: throw DocumentNotFoundException
        DC-->>SQS: rethrow → no ack → redeliver → eventually DLQ
    else status != QUEUED
        Note over PS: log WARN "not in QUEUED status ... skipping" — return
        PS-->>DC: return normally
        DC-->>SQS: ack → message deleted
    else status == QUEUED
        rect rgb(232, 242, 254)
            PS->>PERS: markProcessing(document)  @Transactional
            PERS->>DB: UPDATE status=PROCESSING, processing_started_at=now()
        end
        PS->>S3: GetObject(bucketName, s3Url)
        S3-->>PS: bytes
        PS->>PS: Base64Util.toDataUri(bytes, s3Url) → data URI, base64-encoded
        PS->>RES: resolve()
        RES-->>PS: OpenRouterOcrAdapter
        PS->>AD: analyzeDocument(documentType, dataUri)
        AD->>PTE: getPrompt(documentType)
        PTE-->>AD: shell with {{DOCUMENT_CONFIG}} replaced (cached)
        AD->>VC: analyzeImage(systemPrompt, dataUri)
        VC->>OR: POST /api/v1/chat/completions (json_object, temp 0.1, max_tokens 4096)
        OR-->>VC: OpenAiPromptResponse
        VC-->>AD: response
        AD->>AD: parse first choice content into OcrAnalysisResult
        AD-->>PS: OcrAnalysisResult
        rect rgb(232, 242, 254)
            PS->>PERS: applyResult(document, result)  @Transactional
            PERS->>DB: UPDATE status=COMPLETED|REJECTED + result columns
        end
        PS->>CS: checkAndUpdateParent(requestId)
        PS-->>DC: return
        DC-->>SQS: ack → message deleted
    end
```

**Diagram caption:** the two shaded blocks are the only transactions, and there are exactly two of them, both short and both database-only. Everything expensive — S3, the LLM — happens between them, with **no transaction open.** That is why a 140-second model call cannot exhaust the connection pool.

**Step by step**

1. **`OcrDocumentConsumer.receive(List<Message>)`** (`consumer/OcrDocumentConsumer.java:28`) iterates the batch, calling `processMessage` per message.
2. `serdeUtil.deserializeObject(...)` → `OcrDocumentMessage`. A malformed body throws here, before the MDC is set, so the log line reports `document: unknown`.
3. MDC is populated with a fresh `correlationId`, plus `requestId` and `documentId` from the message.
4. `log.info("Received SQS message for document: {}, request: {}, type: {}", ...)`.
5. **`OcrDocumentProcessingService.processDocument(documentId)`** (`service/OcrDocumentProcessingService.java:35`):
   ```java
   OcrDocument document = ocrDocumentRepository.findById(documentId)
           .orElseThrow(() -> new DocumentNotFoundException(documentId));

   if (document.getStatus() != OcrDocumentStatus.QUEUED) {
       log.warn("Document {} is not in QUEUED status (current: {}), skipping", documentId, document.getStatus());
       return;
   }
   ocrDocumentPersistenceService.markProcessing(document);
   ```
6. **`markProcessing`** (`service/OcrDocumentPersistenceService.java:30`) — transaction 1: `status = PROCESSING`, `processing_started_at = now()`, save. Logs `Document {} marked as PROCESSING`.
7. **`fetchImageAsBase64(bucketName, s3Url)`** (`service/OcrDocumentProcessingService.java:62`):
   ```java
   log.info("Fetching image from S3: bucket={}, key={}", bucketName, s3Key);
   ResponseBytes<GetObjectResponse> s3Object = s3Service.getS3Object(bucketName, s3Key);
   byte[] imageBytes = s3Object.asByteArray();
   return Base64Util.toDataUri(imageBytes, s3Key);
   ```
   `Base64Util` picks the MIME type from the **file extension of the S3 key** (`util/Base64Util.java:28`), mapping `jpg`/`jpeg`/`png`/`gif`/`bmp`/`webp`/`tiff`/`pdf`, defaulting to `image/jpeg` for anything else including no extension.
8. **`ocrProviderResolver.resolve()`** → the adapter named by `ocr.processing.default-provider`.
9. **`OpenRouterOcrAdapter.analyzeDocument()`** (`provider/openrouter/OpenRouterOcrAdapter.java:27`) logs `Analyzing document type: {} via OpenRouter`, gets the prompt, calls the client.
10. **`PromptTemplateEngine.getPrompt(type)`** — cached; on first use for a type, reads `prompts/configs/<TYPE>.txt`, substitutes into the shell, logs `Assembled prompt for document type: {} ({} chars)`.
11. **`OpenRouterVisionClient.analyzeImage()`** (`provider/openrouter/OpenRouterVisionClient.java:30`) builds the request:
    ```java
    VisionMessage systemMessage = VisionMessage.systemMessage(systemPrompt);
    List<ContentPart> userContent = List.of(
            TextContentPart.builder().text("Analyze this document image.").build(),
            ImageUrlContentPart.builder()
                    .imageUrl(ImageUrlContentPart.ImageUrl.builder().url(base64DataUri).build()).build());
    return VisionRequest.builder()
            .model(llmProperties.getModel()).maxTokens(llmProperties.getMaxTokens())
            .temperature(llmProperties.getTemperature())
            .responseFormat(VisionRequest.ResponseFormat.builder().type("json_object").build())
            .messages(List.of(systemMessage, VisionMessage.userMessage(userContent))).build();
    ```
    then `POST`s to `llm.host + llm.path-prefix` with `Authorization: Bearer <llm.api-key>`, logging `Calling LLM vision API at {}` and, on return, `LLM vision API response received, tokens used: {}`.
12. **Parse** (`OpenRouterOcrAdapter.java:33`): `response.getFirstChoiceContent()` — empty → `OcrProcessingException("Empty response from LLM...")`. Otherwise `serdeUtil.deserializeObject(content.getBytes(), OcrAnalysisResult.class)`; a parse failure logs the **entire raw model output** and throws.
13. **`applyResult`** (`service/OcrDocumentPersistenceService.java:38`) — transaction 2. Reject branch sets `status = REJECTED`, `validation_result = REJECT`, `rejection_reasons`. Accept branch sets `status = COMPLETED`, `validation_result = ACCEPT`, `extracted_fields`, `overall_extraction_confidence`. **Both** branches then set `document_type_detected`, `document_type_confidence`, `quality_assessment` (if non-null) and `processing_completed_at`. Logs `Document {} completed with result: {}`.
14. **`ocrRequestCompletionService.checkAndUpdateParent(requestId)`** → [flow 10.6](#106-flow-4-completion-rollup).
15. Consumer logs `Successfully processed document: {}`, clears the MDC, and the message is acknowledged.

**Data read and written per step**

| Step | Store | Operation |
|---|---|---|
| 5 | `ocr_documents` | `SELECT` by primary key |
| 6 | `ocr_documents` | `UPDATE status`, `processing_started_at`, `updated_at` |
| 7 | S3 | `GetObject(bucket, key)` — read only |
| 11 | OpenRouter | `POST /api/v1/chat/completions` |
| 13 | `ocr_documents` | `UPDATE` result columns + `processing_completed_at`, `updated_at` |
| 14 | `ocr_requests`, `ocr_documents` | see [10.6](#106-flow-4-completion-rollup) |

**Transaction boundaries and what an interruption leaves**

| Interrupted at | State left behind | Recoverable? |
|---|---|---|
| Before `markProcessing` | `QUEUED`, message unacked → redelivered | ✅ automatic |
| **After `markProcessing`, before `applyResult`** (the wide window — includes the whole LLM call) | **`PROCESSING` forever.** The message redelivers, but `processDocument` sees `status != QUEUED` and skips, then acks. | ❌ **manual only** — see [§15.8](#158-investigate-a-stuck-request-end-to-end) |
| After `applyResult`, before `checkAndUpdateParent` | Document terminal, parent counter stale | ⚠️ self-heals when a *sibling* document completes; if it was the **last** document, the batch is stuck at `PROCESSING` and the completion event never fires |
| After `checkAndUpdateParent`, before ack | Everything correct; message redelivers; the skip-guard makes the replay a no-op | ✅ harmless |

> 🔥 **Incident risk:** row two is the most dangerous line in this document. The window between `markProcessing` and `applyResult` includes an S3 fetch and an LLM call that can take over two minutes. During that window the task can be OOM-killed — and this service is OOM-killed roughly twelve times a day ([§13.6](#136-infrastructure-profile)). Any document in flight at that moment is stranded in `PROCESSING` permanently, with no automatic recovery and no alert. **Under real traffic, at the current restart rate, this would strand documents continuously.** Fixing the memory configuration ([§19.1](#191-the-jvm-heap-settings-guarantee-oom-kills)) is a prerequisite for this service carrying production load; adding a `PROCESSING`-timeout sweeper ([§19.12](#1912-a-task-killed-mid-document-strands-it-in-processing-forever)) is the durable fix.

**Alternate paths — the failure branch**

```java
} catch (Exception e) {
    boolean retriesExhausted = ocrDocumentPersistenceService.handleFailure(document, e);
    if (retriesExhausted) {
        ocrRequestCompletionService.checkAndUpdateParent(document.getRequestId());
    } else {
        throw new OcrProcessingException("Failed to process document: " + documentId, e);
    }
}
```

and `handleFailure` (`service/OcrDocumentPersistenceService.java:70`):

```java
int newRetryCount = document.getRetryCount() + 1;
document.setRetryCount(newRetryCount);
document.setErrorMessage(e.getMessage());
boolean retriesExhausted = newRetryCount >= ocrProcessingProperties.getMaxRetries();
if (retriesExhausted) {
    document.setStatus(OcrDocumentStatus.FAILED);
    document.setProcessingCompletedAt(LocalDateTime.now());
    log.error("Document {} permanently FAILED after {} retries, error: {}", ...);
} else {
    document.setStatus(OcrDocumentStatus.QUEUED);
    log.warn("Document {} failed (retry {}/{}), re-queuing for retry. Error: {}", ...);
}
```

| Failure | Where | Effect |
|---|---|---|
| Document row missing | step 5 | `DocumentNotFoundException` **escapes before the try block** — no `handleFailure`, no retry count. Consumer rethrows, message redelivers until DLQ. |
| Already `PROCESSING`/terminal | step 5 | `WARN … skipping`, return, **ack**. Intentional no-op. |
| S3 object missing / access denied | step 7 | `SdkException` → `handleFailure` |
| Image larger than heap | step 7 | `OutOfMemoryError` — an `Error`, **not** an `Exception`, so `catch (Exception e)` does **not** catch it. Propagates, document left `PROCESSING`. See gotcha. |
| Provider name misconfigured | step 8 | `IllegalStateException` → `handleFailure` → every document fails identically |
| Missing prompt config (deprecated `DocumentType`) | step 10 | `PromptTemplateNotFoundException` → `handleFailure` → guaranteed `FAILED` after retries |
| OpenRouter 4xx/5xx, credits exhausted (402), rate limit (429), timeout | step 11 | Whatever `OkHttpRestClient` throws → `handleFailure` |
| Null body from OpenRouter | step 11 | `OcrProcessingException("Null response from LLM vision API")` |
| Empty `choices` | step 12 | `OcrProcessingException("Empty response from LLM for document type: ...")` |
| Model returned non-JSON or wrong shape | step 12 | Parse failure; **the full raw model output is logged at ERROR** |
| JSONB serialisation failure | step 13 | `OcrProcessingException("Failed to apply OCR result", e)` |

> ⚠️ **Gotcha — `max-retries` is total attempts, not additional attempts.** `retriesExhausted = newRetryCount >= maxRetries`, and `newRetryCount` starts at 1 on the first failure. **In production `ocr.processing.max-retries` is `1` (`application-prod.yaml:43`), so the first failure is terminal — there is no retry at all.** The base default is `2` (`application.yaml:94`) and local is `1`. Whoever set prod to 1 may have intended "one retry"; it means "no retry." Under an OpenRouter blip, every in-flight document goes straight to `FAILED`.

> ⚠️ **Gotcha — `catch (Exception e)` does not catch `OutOfMemoryError`.** `OutOfMemoryError` extends `Error`, not `Exception`. A large image that blows the heap during `asByteArray()` or base64 encoding escapes the handler entirely: no `handleFailure`, no retry count, no `FAILED` — the document stays `PROCESSING`. Given the memory headroom in [§13.6](#136-infrastructure-profile) this is not hypothetical.

> ⚠️ **Gotcha — base64 costs about 4× the file size, three times over.** A 5 MB PDF becomes ~6.7 MB of base64 text, which exists simultaneously as the original `byte[]`, the encoded `String`, and again inside the serialised JSON request body — roughly 20 MB of live heap per concurrent document. With 5 pollers per task that is ~100 MB of transient allocation on a container with essentially no headroom. **There is no size check on the S3 object anywhere in the code.**

**Idempotency and retry semantics**

| Layer | Mechanism |
|---|---|
| SQS FIFO dedup | Same `documentId` within 5 minutes is dropped by AWS |
| Status guard | `processDocument` no-ops unless `QUEUED` |
| Retry counter | `retry_count` on the row, compared to `max-retries` |
| Rethrow contract | Not exhausted → throw → SQS redelivers. Exhausted → return → SQS acks. |

**What you would see while this runs** — the log sequence for one successful document, all lines prefixed `[reqId:550e8400-…] [docId:a1b2c3d4-…] [corrId:…]`:

```
INFO  Received SQS message for document: a1b2c3d4-…, request: 550e8400-…, type: PASSPORT_FRONT
INFO  Document a1b2c3d4-… marked as PROCESSING
INFO  Fetching image from S3: bucket=kyc-documents-prod, key=user_12345/passport_front.jpg
INFO  Analyzing document type: PASSPORT_FRONT via OpenRouter
INFO  Assembled prompt for document type: PASSPORT_FRONT (11842 chars)     ← first time only
INFO  Calling LLM vision API at https://openrouter.ai/api/v1/chat/completions
INFO  LLM vision API response received, tokens used: 3128
INFO  Document type: PASSPORT_FRONT, validation result: accepted, confidence: 0.98
INFO  Document a1b2c3d4-… completed with result: ACCEPT
INFO  All documents processed for request: 550e8400-…, total: 2            ← if last document
INFO  Published completion notification to SQS for request: 550e8400-… (attempt 1)
INFO  Successfully processed document: a1b2c3d4-…
```

**Traces and metrics for this flow** — ⚠️ **the SQS consumer path is not instrumented as an APM trace today.** Over 30 days the only span operations `ocr-service` has ever emitted are `servlet.request`, `spring.handler`, `postgresql.query`, `http.request` and `aws.http` (query: `aggregate_spans service:ocr-service group_by operation_name`, 30 d). There is no consumer span, so a document's processing is not a trace you can open. **There is also no custom metric for anything in this flow** — not documents processed, not LLM latency, not tokens consumed, not accept/reject ratio. See [§13.7](#137-business-metrics) for the full gap list.

**Concrete end-to-end example**

Input: document `a1b2c3d4-…`, `PASSPORT_FRONT`, key `user_12345/passport_front.jpg` in `kyc-documents-prod`, a phone photo of an Indian passport whose edges are slightly clipped but whose MRZ is fully visible.

- The worker marks it `PROCESSING` at `14:29:03.410`.
- It fetches 1.8 MB from S3 and produces `data:image/jpeg;base64,/9j/4AAQSkZJRg…` (~2.4 MB of text).
- It assembles the `PASSPORT_FRONT` prompt: the shell plus the passport config listing the MRZ as a critical region.
- It posts to OpenRouter with `temperature: 0.1`, `max_tokens: 4096`, `response_format: {"type":"json_object"}`.
- 42 seconds later the model returns:

```json
{ "validation_result": "accepted",
  "document_type_detected": "passport",
  "document_type_confidence": 0.98,
  "rejection_reasons": [],
  "quality_assessment": {"is_blurry": false, "is_cropped": true, "is_photocopy": false,
                         "is_screenshot": false, "overall_quality": "good"},
  "overall_extraction_confidence": 0.72,
  "extracted_fields": {
    "surname": {"value":"KHAN","confidence":0.97},
    "given_names": {"value":"MUHAMMED RAJAB","confidence":0.96},
    "full_name": {"value":"MUHAMMED RAJAB KHAN","confidence":0.96},
    "date_of_birth": {"value":"1985-03-12","confidence":0.95},
    "place_of_birth": {"value":"KOZHIKODE","confidence":0.72},
    "passport_number": {"value":"T1234567","confidence":0.94},
    "mrz_line_1": {"value":"P<INDKHAN<<MUHAMMED<RAJAB<<<<<<<<<<<<<<<<<<<<<","confidence":0.90},
    "photo_present": {"value": true, "confidence": 1.0} } }
```

- Final row state: `status = COMPLETED`, `validation_result = ACCEPT`, `document_type_detected = passport`, `document_type_confidence = 0.98`, `overall_extraction_confidence = 0.72`, `quality_assessment` and `extracted_fields` as JSONB, `processing_completed_at = 14:29:45.899`, `retry_count = 0`, `error_message = NULL`.

Note `is_cropped: true` **with** `validation_result: "accepted"` — exactly the calibration described in [§2](#2-business--domain-context). The crop clipped the border but ate no data, so it is recorded and accepted. Note also `overall_extraction_confidence = 0.72`, which is the **minimum** across fields (`place_of_birth`), not the average — mandated by `system_prompt.txt:69`.

#### Why it's built this way

**Why the message carries only a pointer.** Covered in [§9.1](#91-document-processing-queue): the database is the source of truth, so a message that sat in a queue for an hour cannot inject stale data into an LLM call.

**Why two short transactions rather than one long one.** The LLM call is measured in tens of seconds. Holding a database transaction — and therefore a pooled connection — open across it would let five pollers per task exhaust a ten-connection pool with three concurrent documents. Splitting into `markProcessing` and `applyResult` means a connection is held for milliseconds at each end and released in between.

**Why the image is base64 in the request body rather than a presigned URL.** OpenRouter's `image_url` field will accept a public URL, but a KYC document must not be exposed at a URL a third party could fetch. Presigning would put a live, fetchable link to a customer's passport into a third-party system's logs. Inlining the bytes keeps the image inside the request body, which the vendor at least does not need to dereference. The cost is the 4× base64 inflation and the memory profile in the gotcha above.

> 💡 **Why `temperature: 0.1` and `response_format: json_object`.** Temperature near zero makes extraction near-deterministic — the same document should produce the same fields on a retry, which matters when a retry follows a partial failure. `json_object` mode forces the provider to emit syntactically valid JSON, removing the most common failure mode of prompt-only JSON extraction (markdown fences, a preamble sentence). The prompt still says "Return ONLY valid JSON. No markdown." (`system_prompt.txt:75`) as belt and braces, because not every model behind OpenRouter honours the format flag equally.

> ⚠️ **Gotcha — `max_tokens: 4096` is a real ceiling on extraction.** A driving licence back page with a full `category_details` array, or a passport with three MRZ lines, produces a long JSON reply. If the model hits the cap the JSON is truncated mid-object, parsing fails, and the document goes to `FAILED` with `error_message` mentioning a JSON parse error and the full truncated output in the logs. **If you see parse failures clustered on one document type, raise `llm.max-tokens` before suspecting the prompt.**

> ⚠️ **Gotcha — MIME detection trusts the file extension only.** `Base64Util.resolveMimeType()` looks at the S3 key's extension. A PNG uploaded as `scan` with no extension, or as `scan.dat`, is labelled `image/jpeg`. Most vision models tolerate a wrong label; some do not. A PDF **is** mapped (`application/pdf`), so PDF bank statements work — but only if the key ends `.pdf`.

### 10.6 Flow 4: Completion rollup

#### What's happening (plain English)

Every time a document reaches a final state, the service asks: *"has the whole batch finished?"*

It answers by counting — not by keeping a running total. It counts how many documents of this batch are in a final state and writes that number onto the batch row. If the number is above zero and the batch was still marked "not started," it becomes "in progress." If the number has reached the promised total, the batch becomes "finished," a finish time is stamped, and the caller is told to post a note to the completion queue.

Because several documents can finish simultaneously on different workers, the batch row carries a version stamp; a worker that finds the stamp changed underneath it re-reads and tries again, up to three times.

#### How it works in code

```mermaid
sequenceDiagram
    autonumber
    participant PS as OcrDocumentProcessingService
    participant CS as OcrRequestCompletionService
    participant CPS as OcrRequestCompletionPersistenceService
    participant DB as PostgreSQL
    participant CQ as ocr-completion-consumer-prod-01

    PS->>CS: checkAndUpdateParent(requestId)
    loop up to 3 attempts
        rect rgb(232, 242, 254)
            Note over CPS,DB: @Transactional(REQUIRES_NEW) — fresh transaction per attempt
            CS->>CPS: doCheckAndUpdate(requestId)
            CPS->>DB: SELECT * FROM ocr_requests WHERE request_id = ?
            CPS->>DB: SELECT COUNT(*) FROM ocr_documents WHERE request_id = ? AND status IN (COMPLETED, REJECTED, FAILED)
            CPS->>CPS: processed_documents = count
            CPS->>CPS: if status == PENDING && count > 0 → PROCESSING
            CPS->>CPS: completionReached = count >= total_documents
            CPS->>CPS: if completionReached → status = PROCESSED, completed_at = now()
            CPS->>DB: UPDATE ocr_requests (version check)
        end
        alt OptimisticLockException
            Note over CS: log WARN "Optimistic lock conflict ... attempt n/3" — retry
        else success
            CPS-->>CS: completionReached (boolean)
        end
    end
    alt completionReached
        loop up to 2 attempts
            CS->>CQ: SendMessage {"request_id": "..."}
        end
    end
```

**Diagram caption:** the loop wraps the transaction, not the other way round — each retry gets a genuinely new transaction courtesy of `REQUIRES_NEW`, so it re-reads the row that the winning writer just changed. The SQS publish is outside both the loop and the transaction, and happens only when `completionReached` is true.

Full body (`service/OcrRequestCompletionPersistenceService.java:35`):

```java
private static final List<OcrDocumentStatus> TERMINAL_STATUSES =
        List.of(OcrDocumentStatus.COMPLETED, OcrDocumentStatus.REJECTED, OcrDocumentStatus.FAILED);

@Transactional(propagation = Propagation.REQUIRES_NEW)
public boolean doCheckAndUpdate(String requestId) {
    OcrRequest ocrRequest = ocrRequestRepository.findByRequestId(requestId)
            .orElseThrow(() -> new RequestNotFoundException(requestId));

    long terminalCount = ocrDocumentRepository.countByRequestIdAndStatusIn(requestId, TERMINAL_STATUSES);
    int processedCount = (int) terminalCount;
    ocrRequest.setProcessedDocuments(processedCount);

    if (ocrRequest.getStatus() == OcrRequestStatus.PENDING && processedCount > 0) {
        ocrRequest.setStatus(OcrRequestStatus.PROCESSING);
    }

    boolean completionReached = processedCount >= ocrRequest.getTotalDocuments();

    if (completionReached) {
        ocrRequest.setStatus(OcrRequestStatus.PROCESSED);
        ocrRequest.setCompletedAt(LocalDateTime.now());
        log.info("All documents processed for request: {}, total: {}", requestId, processedCount);
    }

    ocrRequestRepository.save(ocrRequest);
    log.debug("Updated request: {}, processed: {}/{}, status: {}", ...);
    return completionReached;
}
```

**Data touched**

| Table | Operation | Columns |
|---|---|---|
| `ocr_requests` | `SELECT` by `request_id`, then `UPDATE` | `processed_documents`, `status`, `completed_at`, `version`, `updated_at` |
| `ocr_documents` | `SELECT COUNT(*)` by `(request_id, status IN (...))` — served by `idx_ocr_documents_request_id_status` | `status` |

**Transaction boundaries.** One `REQUIRES_NEW` transaction per attempt, covering the select, the count and the update. The SQS publish is deliberately outside. An interruption after commit but before publish leaves the batch `PROCESSED` with **no completion event** — permanent, because nothing else triggers a rollup.

**Alternate paths**

| Path | Behaviour |
|---|---|
| Batch not yet complete | `processed_documents` updated, possibly `PENDING → PROCESSING`, returns `false`, no publish |
| Batch complete | `PROCESSED` + `completed_at`, returns `true`, publish |
| Optimistic-lock conflict, attempts 1–2 | `WARN Optimistic lock conflict on request: {}, attempt: n/3`; retried in a fresh transaction |
| Optimistic-lock conflict, attempt 3 | `ERROR Exhausted optimistic lock retries for request: {}`, exception rethrown → propagates into `processDocument`'s `catch` → **`handleFailure` runs on an already-terminal document** |
| Request row missing | `RequestNotFoundException` — impossible via the foreign key |
| SQS publish fails twice | `ERROR SQS completion publish exhausted retries…`. Batch stays `PROCESSED`, event never fires. |

> ⚠️ **Gotcha — exhausting the lock retries corrupts the document row.** `checkAndUpdateParent` is called from inside `processDocument`'s `try` (`service/OcrDocumentProcessingService.java:51`). If it throws after `applyResult` already succeeded, the `catch` runs `handleFailure` on a document that is already `COMPLETED`: `retry_count` is incremented, `error_message` is set to the lock-conflict message, and the status is overwritten to either `QUEUED` (if retries remain) or `FAILED`. **A successfully extracted document can be flipped back to `QUEUED` and re-sent to the LLM, or marked `FAILED` while holding valid `extracted_fields`.** Three retries make this very unlikely with small batches, but it is a genuine correctness bug: `checkAndUpdateParent` should be outside the try, or its failure caught separately. Tracked in [§19.13](#1913-lock-retry-exhaustion-can-corrupt-an-already-completed-document).

> 💡 **Why `PENDING → PROCESSING` requires `processedCount > 0`.** Without that guard, the first rollup would flip a batch to `PROCESSING` even if the count were zero — which cannot happen today (a rollup only follows a terminal transition) but would if a rollup were ever triggered from elsewhere. It keeps `PROCESSING` meaning "at least one document is done."

> ⚠️ **Gotcha — `PROCESSED` does not mean "successful".** It means "every document reached a terminal state." A batch where all three documents are `FAILED` is `PROCESSED` with `completed_at` set, and fires a completion event with `completed_count: 0, rejected_count: 0, failed_count: 3`. **Consumers must read the counts, not the status.**

**What you would see**

| Signal | Value |
|---|---|
| Log (completion only) | `All documents processed for request: 550e8400-..., total: 2` |
| Log (DEBUG, not enabled) | `Updated request: ..., processed: 1/2, status: PROCESSING` — the root logger is `info` (`logback.xml:9`), so **the per-document progress line is invisible in production** |
| Log (contention) | `WARN Optimistic lock conflict on request: ..., attempt: 1/3` |
| Log (publish) | `Published completion notification to SQS for request: ... (attempt 1)` |
| APM | `postgresql.query` spans for the select, the count and the update; `aws.http` for `Sqs.SendMessage` |

**Concrete example.** Batch `550e8400` has two documents.

1. `14:29:45` — passport `COMPLETED`. Rollup: count = 1, `processed_documents = 1`, `PENDING → PROCESSING`, `completionReached = 1 >= 2` → false. `version 0 → 1`. No publish.
2. `14:30:02` — bank statement `REJECTED`. Rollup: count = 2, `processed_documents = 2`, already `PROCESSING`, `2 >= 2` → **true**, `status = PROCESSED`, `completed_at = 2026-09-01T14:30:02.769`, `version 1 → 2`. Log `All documents processed for request: 550e8400-…, total: 2`.
3. `14:30:02` — publish `{"request_id":"550e8400-e29b-41d4-a716-446655440000"}` to `ocr-completion-consumer-prod-01`.

Had both finished in the same millisecond on different tasks, one would have hit `ObjectOptimisticLockingFailureException`, logged `attempt: 1/3`, re-read (now seeing `version = 1` and count = 2) and completed correctly on the second attempt.

#### Why it's built this way

**Why recount rather than increment.** Discussed in [§5.5](#55-adr-3-optimistic-locking-on-the-parent-row): a recount is idempotent, an increment is not. It also means a stuck batch can be unstuck by re-triggering a rollup — the truth lives in `ocr_documents`.

**Why optimistic rather than pessimistic locking.** `SELECT ... FOR UPDATE` would serialise every document completion in a batch behind a row lock held across a count query. Conflicts are rare (documents rarely finish in the same millisecond) and cheap to retry, so optimistic locking is strictly better here — the common case pays nothing.

**Why three retries.** Enough to survive N documents finishing near-simultaneously for realistic N; low enough that a genuine problem surfaces quickly rather than being masked by an unbounded loop.

### 10.7 Flow 5: Completion consumer → Kafka event

#### What's happening (plain English)

A few seconds after a batch is marked finished, a worker picks up the note from the completion queue. Before announcing anything it re-checks the database: does this batch really say "finished"? If not, it throws the note away silently. If yes, it looks up which announcement name this tenant wants, counts how many documents were accepted, rejected and failed, and publishes the announcement to Kafka.

#### How it works in code

```mermaid
sequenceDiagram
    autonumber
    participant CQ as ocr-completion-consumer-prod-01
    participant CC as OcrCompletionConsumer
    participant DB as PostgreSQL
    participant EP as OcrCompletionEventProducer
    participant TCS as TenantConfigService
    participant EB as EventbusProducer
    participant K as Kafka topic (EVENT_TOPIC)

    CQ->>CC: ReceiveMessage (after ~5s delivery delay)
    CC->>CC: deserialize OcrCompletionMessage — MDC corrId + reqId
    CC->>DB: SELECT * FROM ocr_requests WHERE request_id = ?
    alt row missing
        Note over CC: WARN "Request not found ... skipping" — return → ACK
    else status != PROCESSED
        Note over CC: WARN "not in PROCESSED status ... skipping" — return → ACK
    else status == PROCESSED
        CC->>EP: publishCompletionEvent(requestId)
        EP->>DB: SELECT * FROM ocr_requests WHERE request_id = ?
        alt tenant_name blank
            Note over EP: WARN "No tenant name ... skipping" — return
        end
        EP->>TCS: getTenantConfigData(tenantName)
        TCS->>DB: SELECT * FROM tenant_configs WHERE tenant_name = ?
        alt no config or no event_name
            Note over EP: WARN "No tenant config or event_name ... skipping" — return
        end
        EP->>DB: COUNT status = COMPLETED
        EP->>DB: COUNT status = REJECTED
        EP->>DB: COUNT status = FAILED
        EP->>EB: produce(Event{id, eventName, entityId, entityType, payload})
        EB->>K: send
        Note over EP: INFO "Published completion event for request: ..."
    end
    CC-->>CQ: ACK (delete message)
```

**Diagram caption:** every `skip` branch returns normally, which means the message is **acknowledged and deleted**. There is no retry and no DLQ on any of the three skip paths.

**Step by step**

1. `OcrCompletionConsumer.receive()` → `processMessage()` (`consumer/OcrCompletionConsumer.java:38`).
2. Deserialise into `OcrCompletionMessage`; MDC gets a fresh `correlationId` and the `requestId`. Note **no `documentId`** — this flow is batch-level.
3. `log.info("Received completion notification for request: {}", requestId)`.
4. `findByRequestId(...)`; missing → `WARN … skipping`, return, ack.
5. `status != PROCESSED` → `WARN Request {} not in PROCESSED status (current: {}), skipping completion event`, return, ack. **This is the guard from [§5.6](#56-adr-4-the-completion-event-goes-through-sqs-not-a-spring-event).**
6. `OcrCompletionEventProducer.publishCompletionEvent(requestId)` — re-reads the request (a second identical query), then three guard checks and three counts, then builds and produces the `Event`.
7. `log.info("Successfully processed completion notification for request: {}", requestId)`; MDC cleared; message acked.

**Data touched**

| Table | Operation | Count |
|---|---|---|
| `ocr_requests` | `SELECT` by `request_id` | **2** (once in the consumer, once in the producer) |
| `tenant_configs` | `SELECT` by `tenant_name` | 1 |
| `ocr_documents` | `SELECT COUNT(*)` by `(request_id, status)` | **3**, one per terminal status |

Six queries per completion event. Not a problem at any realistic volume, but the duplicate request lookup is gratuitous — the consumer already has the entity and could pass it down.

**Transaction boundaries:** **none.** No method in this flow is `@Transactional`. Each repository call runs in its own implicit transaction. The three counts are therefore not a consistent snapshot — but every document is already terminal, so nothing can change between them.

**Alternate paths**

| Path | Behaviour | Message |
|---|---|---|
| Request missing | `WARN Request not found for completion notification: {}, skipping` | **Acked** |
| Status not `PROCESSED` | `WARN Request {} not in PROCESSED status (current: {}), skipping completion event` | **Acked — event lost forever** |
| `tenant_name` null/blank | `WARN No tenant name on request {}, skipping completion event` | Acked |
| Tenant row missing or `event_name` absent | `WARN No tenant config or event_name for tenant {}, skipping event` | Acked |
| Kafka publish throws | Exception propagates → consumer rethrows | **Not acked → redelivered → DLQ after `maxReceiveCount`** |
| Deserialisation fails | `ERROR Failed to process completion notification for request: unknown` → rethrow | Not acked → DLQ |

**Idempotency:** at-least-once. A redelivered message finds `PROCESSED` still true and **publishes a second, near-identical Kafka event** (only `Event.id` differs). Downstream consumers must deduplicate on `request_id`.

**What you would see**

```
INFO  Received completion notification for request: 550e8400-…
INFO  Published completion event for request: 550e8400-…, tenant: app-server, event: ocr_request.completed
INFO  Successfully processed completion notification for request: 550e8400-…
```
prefixed `[reqId:550e8400-…] [docId:] [corrId:…]`.

**Concrete example.** Continuing the running example, at `14:30:07` (≈5 s after the publish):

- Guard passes: `status = PROCESSED`.
- Tenant `app-server` → `{"event_name": "ocr_request.completed"}`.
- Counts: `COMPLETED = 1`, `REJECTED = 1`, `FAILED = 0`.
- Kafka `Event`: `id = <random uuid>`, `eventName = "ocr_request.completed"`, `entityId = "550e8400-e29b-41d4-a716-446655440000"`, `entityType = "ocr_request"`, payload:

```json
{"request_id":"550e8400-e29b-41d4-a716-446655440000","group_id":"order_12345",
 "user_id":"user_12345","tenant_name":"app-server","total_documents":2,
 "processed_documents":2,"status":"PROCESSED","completed_at":"2026-09-01T14:30:02.769",
 "completed_count":1,"rejected_count":1,"failed_count":0}
```

The consumer sees `rejected_count: 1`, calls `GET /requests/550e8400-…/documents`, finds the bank statement `REJECTED` with a customer-facing reason, and raises an RFI asking for a full first page.

#### Why it's built this way

Covered in [§5.6](#56-adr-4-the-completion-event-goes-through-sqs-not-a-spring-event). Two additions:

**Why the consumer guards rather than trusting the message.** The message is a hint, not a fact. Trusting it would mean the message's mere existence authorises an announcement — and a message can outlive the state that produced it. Re-reading makes the database the authority.

**Why counts are computed at publish time rather than carried in the message.** The message is deliberately one field. Carrying counts would mean computing them inside or near the completion transaction and shipping a snapshot that could be stale by the time it is consumed. Recomputing at publish time guarantees the event matches the database at the instant of publication.

> 🔥 **Incident risk — restated because it is the worst failure in this service.** The `status != PROCESSED` branch returns normally, so the message is deleted. If the delivery delay is ever lost, or a commit is slow, the completion event is **silently and permanently** dropped: no retry, no DLQ, no alert, and only a `WARN` log line — which, per [§13.9](#139-logs), is not shipped to Datadog. The fix is to throw instead of return, letting SQS redeliver until the state settles. See [§19.2](#192-the-completion-guard-can-silently-drop-an-event-forever).

### 10.8 Flow 6: GET request documents

#### What's happening (plain English)

The results counter. Give it a batch identifier and it hands back the batch's progress plus every document with whatever the model found — the extracted fields, or the reasons the image was refused.

#### How it works in code

```mermaid
sequenceDiagram
    autonumber
    participant C as Caller
    participant ATF as ApiTokenAuthFilter
    participant QC as OcrQueryController
    participant QS as OcrQueryService
    participant DB as PostgreSQL

    C->>ATF: GET /api/v1/ocr/requests/{requestId}/documents
    ATF->>QC: token valid (no tenant check)
    QC->>QS: getDocumentsByRequestId(requestId)
    QS->>DB: SELECT * FROM ocr_requests WHERE request_id = ?
    alt not found
        DB-->>QS: empty
        QS-->>C: throw RequestNotFoundException → 404
    else found
        DB-->>QS: 1 row
        QS->>DB: SELECT * FROM ocr_documents WHERE request_id = ?
        DB-->>QS: N rows
        QS->>QS: map to OcrRequestDocumentsResponse + OcrDocumentResponse[]
        QS-->>C: 200 JSON
    end
```

1. `OcrQueryController.getDocumentsByRequestId()` (`controller/OcrQueryController.java:25`) logs `Fetching documents for requestId: {}`.
2. `OcrQueryService.getDocumentsByRequestId()` (`service/OcrQueryService.java:30`) — `findByRequestId(...)` or throw `RequestNotFoundException`.
3. `ocrDocumentRepository.findByRequestId(requestId)`.
4. `toRequestDocumentsResponse()` maps the parent, then `toDocumentResponse()` maps each child, passing the JSONB columns through as strings and `.name()`-ing the enums with null guards on the nullable ones (`validation_result`, `document_reference_type`).

**Data read:** `ocr_requests` by unique index on `request_id`; `ocr_documents` by the leading column of `idx_ocr_documents_request_id_status`.
**Data written:** none.
**Transaction boundaries:** none — `@Transactional` is absent, and `open-in-view: false`, so each repository call is its own read. The mapper touches only scalar columns, never `getOcrRequest()`, so no lazy proxy is initialised.

**Alternate paths**

| Path | Behaviour |
|---|---|
| Unknown `requestId` | `404 Not Found`, message `OcrRequest not found for requestId: <id>` |
| Batch exists, zero documents | `200` with `"documents": []`. Not reachable through the normal write path (`@NotEmpty` on `documents`). |
| Batch mid-flight | `200`; documents show `QUEUED`/`PROCESSING` with `NULL` result columns |
| Bad/absent token | `401` |
| Database error | `500 Database Error` |

**Idempotency:** a pure read; trivially safe and repeatable. **No caching** — every call hits the primary.

**What you would see:** `INFO Fetching documents for requestId: 550e8400-...`, then two `postgresql.query` spans under a `servlet.request` span resourced `GET /api/v1/ocr/requests/?/documents`.

**Concrete example:** for the running batch, a `200` containing `status: "PROCESSED"`, `processed_documents: 2`, and two document objects — the passport `COMPLETED`/`ACCEPT` with an escaped-JSON `extracted_fields` string, and the bank statement `REJECTED`/`REJECT` with an escaped-JSON `rejection_reasons` string and `extracted_fields: null`.

#### Why it's built this way

Results are pulled rather than pushed so that the Kafka event stays small, carries no personal data, and a consumer that missed an event can still recover ([§9.3](#93-kafka-completion-event)).

> ⚠️ **Gotcha — no tenant scoping.** Any holder of the service token can read any batch belonging to any tenant. `tenant_name` is *returned* in the response but never *checked* against the caller. If a second tenant is onboarded, this is a cross-tenant data-exposure path. The fix is to require `X-Tenant-Name` here too and compare it to `ocr_requests.tenant_name`. See [§16.2](#162-authorisation-and-its-limits).

> ⚠️ **Gotcha — no pagination.** All documents are returned. Bounded in practice by batch size, but nothing in the API or the code enforces a maximum: a caller may submit a thousand documents in one `POST` and this endpoint will try to serialise all thousand, including all their JSONB, into one response.

### 10.9 Flow 7: GET group documents

#### What's happening (plain English)

The same counter, but for every batch that shares a group identifier. Use it after a re-upload: attempt one is a batch, attempt two is another batch with the same group, and this returns both so the caller can work out the current best result per document.

#### How it works in code

```mermaid
sequenceDiagram
    autonumber
    participant C as Caller
    participant QC as OcrQueryController
    participant QS as OcrQueryService
    participant DB as PostgreSQL

    C->>QC: GET /api/v1/ocr/groups/{groupId}/documents
    QC->>QS: getDocumentsByGroupId(groupId)
    QS->>DB: SELECT * FROM ocr_requests WHERE group_id = ?   (NO INDEX — seq scan)
    alt no rows
        DB-->>QS: empty
        QS-->>C: 200 {"group_id":"...","requests":[]}
    else rows
        DB-->>QS: M rows
        QS->>QS: requestIds = requests.map(getRequestId)
        QS->>DB: SELECT * FROM ocr_documents WHERE request_id IN (...)
        DB-->>QS: all documents for all M batches
        QS->>QS: groupingBy(OcrDocument::getRequestId) in memory
        QS-->>C: 200 with M request objects
    end
```

**Diagram caption:** two queries total regardless of M — the `IN (...)` plus in-memory grouping is a deliberate N+1 avoidance. The annotation on the first query is the thing to look at.

**Data read:** `ocr_requests` by `group_id` (**sequential scan**), `ocr_documents` by `request_id IN (...)`.
**Data written:** none. **Transaction boundaries:** none.

**Alternate paths**

| Path | Behaviour |
|---|---|
| Unknown group | `200` with `"requests": []` — **never a 404** |
| One batch in the group | `200` with a single-element array |
| `group_id` was never set on any batch | Empty array, since `NULL != 'x'` |
| Bad/absent token | `401` |

**Idempotency:** pure read. Ordering of `requests` is **unspecified** — no `ORDER BY`. Sort client-side.

**Concrete example.** A customer's order `order_12345`:

1. First attempt, batch `uuid-aaa`, `group_id = order_12345`, two documents: passport `COMPLETED`, bank statement `REJECTED` ("the header with your name and address is cut off").
2. The caller raises an RFI. The customer re-uploads only the bank statement.
3. Second attempt, batch `uuid-bbb`, **new `request_id`, same `group_id`**, one document: bank statement `COMPLETED`.
4. `GET /groups/order_12345/documents` returns both batches. The caller walks the union, keeps the latest `COMPLETED` per `document_type`, and concludes the order now has a valid passport and a valid bank statement.

Note what the service does *not* do: it does not merge, deduplicate, or decide which attempt supersedes which. `group_id` is opaque — stored, echoed in the completion event, and used as a filter. **All reconciliation logic belongs to the caller.**

#### Why it's built this way

**Why a new `request_id` per re-upload rather than mutating the original batch.** Mutating would destroy the audit trail — you could no longer show a regulator what was submitted and rejected on the first attempt. It would also break idempotency: `request_id` is the idempotency key, so reusing it for different content is precisely the failure mode described in [10.3](#103-flow-2b-duplicate-request--self-healing-republish). A new batch per attempt keeps every attempt immutable and auditable, and `group_id` is the thread that ties them together.

**Why `group_id` is opaque.** The service has no idea what an order is, and should not. Making it a meaningless string means any caller can use any correlation key — an order, an application, a case, a customer — without this service growing an opinion about their domain.

> 🔥 **Incident risk:** the `group_id` sequential scan. Stated three times in this document because it is the one piece of technical debt that is free to fix now and expensive to fix later: `CREATE INDEX CONCURRENTLY idx_ocr_requests_group_id ON ocr_requests (group_id) WHERE group_id IS NOT NULL;`

### 10.10 Flow 8: Startup and configuration resolution

#### What's happening (plain English)

When a copy of the service starts, it has almost no configuration baked in. The image knows which environment it is (`prod`, `stg`) and little else. Before Spring can build anything it reaches out to two AWS services: one holds the non-secret settings (queue URLs, region, which model to use, which Kafka topic), the other holds the secrets (database password, LLM key, the shared API token). Only once both have answered can the application assemble itself.

Then it connects to the database, starts the web server, starts six queue-polling threads, prints a summary of everything it resolved — with secrets shown only as `RESOLVED`, never as values — and reports itself ready.

If either AWS lookup fails, the application does not start.

#### How it works in code

```mermaid
flowchart TD
    A["ECS starts container<br/>ENTRYPOINT java -jar /app.jar --spring.profiles.active=prod"] --> B["dd-java-agent attaches via -javaagent"]
    B --> C["Spring Boot reads application.yaml + application-prod.yaml"]
    C --> D["spring.config.import resolves<br/>aws-parameterstore:${AWS_CONFIGS_PATH}"]
    C --> E["spring.config.import resolves<br/>aws-secretsmanager:${AWS_SECRETS_MANAGER_NAME}"]
    D --> F["Properties with a dot prefix<br/>${.OCR_QUEUE_URL} ${.AWS_REGION} ${.OPENROUTER_MODEL}<br/>${.EVENT_TOPIC} ${.KAFKA_BOOTSTRAP_SERVERS} ${.OCR_DEFAULT_PROVIDER}"]
    E --> G["Properties without a dot<br/>${sql-db.url} ${sql-db.username} ${sql-db.password}<br/>${llm.api-key} ${ocr.service-token}"]
    F --> H["@ConfigurationProperties beans bind"]
    G --> H
    H --> I["PromptTemplateEngine constructor<br/>loads system_prompt.txt, asserts placeholder present"]
    I --> J["HikariCP creates the pool against ocr_db"]
    J --> K["OcrProviderResolver @PostConstruct<br/>logs Registered OCR providers: [openrouter]"]
    K --> L["StartupManager starts 5 document pollers + 1 completion poller"]
    L --> M["Tomcat binds :8080"]
    M --> N["StartupConfigLogger prints the resolved config summary"]
    N --> O["ALB health check passes; task registered in tg-01-ocr"]
```

**Diagram caption:** the two `spring.config.import` branches are the only difference between environments. Everything downstream is identical. Note that `PromptTemplateEngine`'s constructor runs before the queue pollers start — a broken prompt shell fails the boot rather than failing documents at runtime.

The import declaration (`application-prod.yaml:1`):
```yaml
spring:
  config:
    import:
      - "optional:aws-parameterstore:${AWS_CONFIGS_PATH}"
      - "optional:aws-secretsmanager:${AWS_SECRETS_MANAGER_NAME}"
```

and the startup summary (`config/StartupConfigLogger.java:20`), which masks anything sensitive:
```java
logResolved("spring.datasource.url", "sql-db.url");
logMasked("spring.datasource.password", "sql-db.password");
logMasked("llm.api-key", "llm.api-key");
logMasked("ocr.security.service-token", "ocr.service-token");
logResolved("queues.ocr-document-processing.consumer-url", "OCR_QUEUE_URL");
...
```
`logMasked` prints `RESOLVED` or `NOT RESOLVED`, never the value. `logResolved` prints the value — used only for non-sensitive settings.

**Alternate paths**

| Path | Behaviour |
|---|---|
| SSM or Secrets Manager unreachable | The imports are marked `optional:`, so Spring continues — then placeholder resolution fails and the context does not start |
| A single property missing | Startup fails on the unresolvable `${...}`, **or** the property binds `null` and fails later. `StartupConfigLogger` logs `WARN … = NOT RESOLVED` for anything it knows about. |
| `system_prompt.txt` lost its placeholder | `IllegalStateException` from `PromptTemplateEngine`'s constructor → context fails |
| Database unreachable | Depends on Hikari's fail-fast; typically the context fails |
| Bad `OCR_DEFAULT_PROVIDER` | **Startup succeeds.** Fails per document at `resolve()` — see [§5.4](#54-adr-2-config-driven-provider-adapter) |

**What you would see**

```
INFO  === OCR Service Startup Config ===
INFO  Active profiles: prod
INFO    spring.datasource.url = jdbc:postgresql://vance-core-prod-london-01-common-pg-db-writer... (from sql-db.url)
INFO    spring.datasource.username = ocr_service (from sql-db.username)
INFO    spring.datasource.password = RESOLVED (from sql-db.password)
INFO    llm.api-key = RESOLVED (from llm.api-key)
INFO    ocr.security.service-token = RESOLVED (from ocr.service-token)
INFO    queues.ocr-document-processing.consumer-url = https://sqs.eu-west-2.../ocr-document-extraction-prod-01.fifo (from OCR_QUEUE_URL)
INFO    queues.ocr-completion-notification.consumer-url = https://sqs.eu-west-2.../ocr-completion-consumer-prod-01 (from OCR_COMPLETION_QUEUE_URL)
INFO    aws.s3.region = eu-west-2 (from AWS_REGION)
INFO    llm.host = https://openrouter.ai (from OPENROUTER_HOST)
INFO    llm.model = <model slug> (from OPENROUTER_MODEL)
INFO    ocr.processing.default-provider = openrouter (from OCR_DEFAULT_PROVIDER)
INFO    events.producer.default-event-topic = <topic> (from EVENT_TOPIC)
INFO    events.producer.producer-config.bootstrap-servers = <brokers> (from KAFKA_BOOTSTRAP_SERVERS)
INFO  === End Startup Config ===
INFO  Registered OCR providers: [openrouter]
INFO  Loaded system prompt template (4931 chars)
```

**Real production cost of this flow.** Measured over 30 days:

| Call | Count | p50 | p95 | p99 | max |
|---|---|---|---|---|---|
| `SecretsManager.GetSecretValue` | 367 | **1,280.7 ms** | 1,595.8 ms | 1,799.3 ms | 2,380.9 ms |
| `Ssm.GetParametersByPath` | 367 | 150.7 ms | 274.5 ms | 303.4 ms | 400.3 ms |

*(queries: `sum:trace.aws.http.hits{service:ocr-service,resource_name:<resource>}.as_count()` and `aggregate_spans` percentiles, 30 d)*

Two things follow. First, **~1.4 seconds of every startup is spent waiting on Secrets Manager** — a fixed floor on how fast a task can come back. Second, **367 calls in 30 days, one of each per boot, means ~367 process starts in 30 days.** That number independently corroborates the restart count in [§13.6](#136-infrastructure-profile) — it is one of five separate signals that all agree the service restarts about twelve times a day.

#### Why it's built this way

**Why config lives in AWS rather than the image.** The same image artefact is promoted between environments — the only difference is `--spring.profiles.active` and the two import paths. Rotating the LLM key or moving a queue is a Parameter Store edit plus a task restart, not a rebuild.

> ⚠️ **Gotcha — the dot prefix is the whole convention and it is easy to get wrong.** `${.OCR_QUEUE_URL}` (leading dot) resolves from **Parameter Store**; `${sql-db.url}` (no dot) resolves from **Secrets Manager**. Nothing enforces this. Get it wrong and the property silently fails to resolve, and depending on where it is used you get either a startup failure or a `null` that surfaces much later. `StartupConfigLogger` exists precisely to make this visible at boot — **it is the first thing to read in the logs of a task that will not start.**

> ⚠️ **Gotcha — `optional:` on the imports is dangerous.** It means a total SSM outage does not fail the import; it fails later, at placeholder resolution, with a message about an unresolvable property rather than about SSM. That turns a clear "cannot reach AWS" into a confusing "could not resolve placeholder '.OCR_QUEUE_URL'". If a task will not start and the logs show unresolvable placeholders, **check AWS reachability and IAM before checking your config values.**

> ⚠️ **Gotcha — `application-dev.yaml` and `application-stg.yaml` hard-code their paths as defaults** (`/vance-core/dev/mumbai/01/service/configs/ocr-service`, `.../stage/...`), while `application-prod.yaml` has **no default** — `${AWS_CONFIGS_PATH}` must be supplied by the task definition. A prod task without that environment variable fails to start with an unresolvable-placeholder error that does not mention the missing variable by name.

### 10.11 Flow 9: Authentication and correlation

#### What's happening (plain English)

Every request that is not a health check or a monitoring probe passes two gates. The first gives the request a tracking number — either one the caller supplied or a fresh one — writes it into the logging context so every line the request produces carries it, and echoes it back in a response header so the caller can quote it in a support ticket. The second gate compares a header against a shared secret and refuses the request outright if it does not match.

#### How it works in code

`config/RequestTrackingFilter.java:22`:

```java
try {
    String correlationId = Optional.ofNullable(request.getHeader("x-request-id"))
            .orElse(UUID.randomUUID().toString().replace("-", ""));
    MDC.put("correlationId", correlationId);
    response.setHeader("x-request-id", correlationId);
    chain.doFilter(request, response);
} finally {
    MDC.clear();
}
```

`config/ApiTokenAuthFilter.java:32`:

```java
String token = request.getHeader("X-Service-Token");
String expectedToken = ocrSecurityProperties.getServiceToken();

if (expectedToken == null || expectedToken.isBlank() || !expectedToken.equals(token)) {
    log.warn("Unauthorized request: {} {}", request.getMethod(), request.getRequestURI());
    response.setStatus(HttpStatus.UNAUTHORIZED.value());
    response.setContentType(MediaType.APPLICATION_JSON_VALUE);
    ErrorResponse errorResponse = ErrorResponse.builder()
            .status(HttpStatus.UNAUTHORIZED.value()).error("Unauthorized")
            .message("Missing or invalid service token").timestamp(LocalDateTime.now()).build();
    response.getWriter().write(new String(serdeUtil.serializeObject(errorResponse)));
    return;   // chain stops
}
filterChain.doFilter(request, response);
```

**Alternate paths**

| Path | Behaviour |
|---|---|
| `/health` or `/actuator` in the URI | Both filters skipped; no correlation ID, no auth |
| No `x-request-id` supplied | One is generated (32 hex chars, no dashes) |
| `x-request-id` supplied | Used verbatim — **no validation, no length limit, no sanitisation** |
| Token absent or wrong | `401`, request never reaches Spring MVC |
| **Server-side token unset or blank** | `401` for *every* request — the config guard makes a missing secret fail closed |

**What you would see:** on rejection, `WARN Unauthorized request: POST /ocr-service/api/v1/ocr/process`. On success, no log line from either filter — but every subsequent line in that request carries `[corrId:<id>]`.

#### Why it's built this way

**Why a servlet filter rather than Spring Security.** The requirement is one static shared secret. Expressing that through Spring Security's authentication manager means a custom `AuthenticationProvider`, a custom token, and an entry point — dozens of lines of framework ceremony for a string comparison. A filter is five lines of logic and can be read by anyone. The cost is that `SecurityFilterChain` becomes decorative (`anyRequest().permitAll()`), which looks alarming until you know the authorisation lives one filter earlier.

> 💡 **Why the blank-token check makes it fail closed.** `expectedToken == null || expectedToken.isBlank()` means that if Secrets Manager did not resolve the token, **every** request is rejected rather than every request being accepted (which is what a naive `!expectedToken.equals(token)` would do when `expectedToken` is `null` — actually an NPE, but a naive `token.equals(expectedToken)` would silently accept a null token). This is the right default: a misconfigured deployment is unreachable rather than wide open.

> ⚠️ **Gotcha — the token comparison is not constant-time.** `String.equals` short-circuits on the first differing character, which is theoretically a timing oracle. Over the public internet, with network jitter dwarfing the signal, this is not practically exploitable, and the endpoint is internal. Use `MessageDigest.isEqual` if you touch this code anyway.

> ⚠️ **Gotcha — `x-request-id` is echoed back unvalidated.** Whatever the caller sends is written into a response header and into every log line. A caller sending a newline-containing value could inject fake lines into the plain-text log format (`logback.xml:5`). Internal-only callers make this low risk, but sanitising to `[A-Za-z0-9-]{0,64}` would cost nothing.

---

## 11. State machines & lifecycles

### 11.1 `OcrRequest` lifecycle

#### What's happening (plain English)

A batch has three states. It is created "not started." The moment any one of its documents finishes — however it finished — it becomes "in progress." When the number of finished documents reaches the number promised, it becomes "finished" and gets a timestamp. There is no failure state for a batch: a batch in which every document failed is still "finished." Whether the outcome was good is a question you answer by reading the counts, not the status.

#### How it works in code

```mermaid
stateDiagram-v2
    [*] --> PENDING: OcrRequestPersistenceService.persistRequest()<br/>POST /process accepted
    PENDING --> PROCESSING: doCheckAndUpdate()<br/>first document terminal (processedCount > 0)
    PENDING --> PROCESSED: doCheckAndUpdate()<br/>single-document batch finishes in one rollup
    PROCESSING --> PROCESSED: doCheckAndUpdate()<br/>processedCount >= total_documents
    PROCESSED --> [*]: terminal — completed_at set, completion event published

    note right of PENDING
        Documents all QUEUED.
        Stuck here forever if the
        SQS publish failed and the
        caller never retries.
    end note

    note right of PROCESSING
        Stuck here forever if any
        document is stranded in
        PROCESSING (OOM mid-flight).
        No sweeper exists.
    end note
```

**Diagram caption:** note the `PENDING → PROCESSED` edge. A single-document batch never passes through `PROCESSING`, because one rollup both sets `processedCount = 1` and finds `1 >= 1`. Code that assumes every batch is observed in `PROCESSING` is wrong.

| Transition | Trigger | Code | Columns changed |
|---|---|---|---|
| `[*] → PENDING` | `POST /process` accepted for a new `request_id` | `OcrRequestPersistenceService.java:49` | all, `status = PENDING` |
| `PENDING → PROCESSING` | A rollup with `processedCount > 0` and `< total` | `OcrRequestCompletionPersistenceService.java:46` | `status`, `processed_documents`, `version`, `updated_at` |
| `PENDING → PROCESSED` | A rollup where `processedCount >= total` and status was still `PENDING` | `…:52` | `status`, `processed_documents`, `completed_at`, `version`, `updated_at` |
| `PROCESSING → PROCESSED` | The same condition from `PROCESSING` | `…:52` | as above |

**Terminal state:** `PROCESSED`. Nothing in the codebase moves a request out of it.

**Invalid and stuck states**

| Stuck state | Cause | How it presents | How to unstick |
|---|---|---|---|
| `PENDING` with all documents `QUEUED`, no queue messages | Both SQS publish attempts failed | Batch never progresses; no event | Caller re-sends the same `request_id` ([10.3](#103-flow-2b-duplicate-request--self-healing-republish)), or manually re-publish |
| `PROCESSING` forever | One or more documents stranded in `PROCESSING` after an OOM kill | `processed_documents < total_documents`, `completed_at` null | **Manual only** — see [§15.8](#158-investigate-a-stuck-request-end-to-end) |
| `PROCESSED` with no completion event | Both completion publishes failed, or a guard branch skipped, or the Kafka event was dropped | Database looks perfect; downstream never told | Manually publish a completion message ([§15.9](#159-manually-re-fire-a-completion-event)) |
| `processed_documents` stale | The rollup after the last document's `applyResult` was interrupted | Counter lags reality | Re-trigger a rollup, or update by hand — it is a pure recount |

**Real distribution across states:** ⚠️ **Not instrumented — no metric exists for the count of requests by status.** With zero production requests there is also nothing to measure. **Suggested addition:** a gauge `ocr.requests.by_status{status}` emitted on a short schedule, plus a monitor on `PENDING` or `PROCESSING` older than 15 minutes — the single most valuable alert this service could have.

#### Why it's built this way

**Why there is no `FAILED` state for a batch.** A batch is a container, not a unit of work. "Did this batch succeed?" is not a yes/no question — three documents can produce three different outcomes. Forcing a single verdict onto the parent would either lose information or need arbitrary rules ("failed if any document failed?" "if the majority failed?"). Instead the parent reports only *whether it is finished*, and the event carries the three counts so the consumer applies its own policy.

**Why `completed_at` is separate from `updated_at`.** `updated_at` moves on every rollup, including partial ones. `completed_at` is set once, at the moment of completion, and is the only trustworthy answer to "when did this batch finish?"

### 11.2 `OcrDocument` lifecycle

#### What's happening (plain English)

A document has five states and three ways to end. It starts "waiting." A worker claims it and it becomes "working." Then it ends in one of three ways: the model read it (**completed**), the model refused it because the image was unusable (**rejected**), or something in our pipeline broke and we ran out of retries (**failed**). If something broke but retries remain, it goes back to "waiting" and the queue tries again.

The distinction between *rejected* and *failed* is the one to hold on to. Rejected is a normal outcome and the customer needs to act. Failed is our problem and the customer did nothing wrong.

#### How it works in code

```mermaid
stateDiagram-v2
    [*] --> QUEUED: persistRequest()<br/>row inserted, SQS message published
    QUEUED --> PROCESSING: markProcessing()<br/>consumer claimed it, processing_started_at set
    PROCESSING --> COMPLETED: applyResult()<br/>validation_result not REJECT/REJECTED
    PROCESSING --> REJECTED: applyResult()<br/>validation_result is REJECT or REJECTED
    PROCESSING --> QUEUED: handleFailure()<br/>exception, retry_count < max-retries
    PROCESSING --> FAILED: handleFailure()<br/>exception, retry_count >= max-retries
    COMPLETED --> [*]
    REJECTED --> [*]
    FAILED --> [*]

    note right of QUEUED
        Also the retry state.
        retry_count > 0 here means
        mid-retry, not stranded.
    end note

    note right of PROCESSING
        DANGER: no timeout, no sweeper.
        A task killed here strands the
        document permanently — the
        redelivered message is skipped
        by the status guard.
    end note
```

**Diagram caption:** `QUEUED` is both the initial state and the retry state — distinguish them by `retry_count`. The `PROCESSING` note marks the single most dangerous state in the system.

| Transition | Trigger | Code | Columns changed |
|---|---|---|---|
| `[*] → QUEUED` | Batch persisted | `OcrRequestPersistenceService.java:65` | all input columns, `status`, `retry_count = 0` |
| `QUEUED → PROCESSING` | Consumer claims it | `OcrDocumentPersistenceService.java:32` | `status`, `processing_started_at`, `updated_at` |
| `PROCESSING → COMPLETED` | LLM verdict is anything but reject | `…:48` | `status`, `validation_result = ACCEPT`, `extracted_fields`, `overall_extraction_confidence`, `document_type_detected`, `document_type_confidence`, `quality_assessment`, `processing_completed_at` |
| `PROCESSING → REJECTED` | LLM verdict is `REJECT`/`REJECTED` | `…:44` | `status`, `validation_result = REJECT`, `rejection_reasons`, `document_type_detected`, `document_type_confidence`, `quality_assessment`, `processing_completed_at` |
| `PROCESSING → QUEUED` | Exception, retries remain | `…:84` | `status`, `retry_count`, `error_message`, `updated_at` |
| `PROCESSING → FAILED` | Exception, retries exhausted | `…:79` | `status`, `retry_count`, `error_message`, `processing_completed_at` |

**Terminal states:** `COMPLETED`, `REJECTED`, `FAILED` — the exact three in `TERMINAL_STATUSES` (`OcrRequestCompletionPersistenceService.java:26`), which is what the rollup counts.

**Invalid and stuck states**

| Stuck state | Cause | Recovery |
|---|---|---|
| `QUEUED`, `retry_count = 0`, old `created_at`, no queue message | SQS publish failed | Automatic on the caller's next duplicate request |
| **`PROCESSING` forever** | Task OOM-killed / crashed between `markProcessing` and `applyResult`; `OutOfMemoryError` (an `Error`, not caught) | **None automatic.** Manual: set the row back to `QUEUED` and re-publish |
| `FAILED` but recoverable (transient LLM outage) | `max-retries` exhausted during an outage | Manual: reset to `QUEUED`, zero `retry_count`, re-publish |
| `COMPLETED`/`REJECTED` but flipped back | Lock-retry exhaustion in the rollup ([§19.13](#1913-lock-retry-exhaustion-can-corrupt-an-already-completed-document)) | Manual inspection |

**Real distribution across states:** ⚠️ **Not instrumented — no metric exists for document counts by status, and none for the accept-versus-reject ratio.** This is the single most important missing business metric: without it, nobody can tell whether the model's calibration is drifting. **Suggested addition:** `ocr.documents.terminal{status}` as a counter incremented in `applyResult` and `handleFailure`.

#### Why it's built this way

**Why failure returns to `QUEUED` rather than a dedicated `RETRYING` state.** The database status must agree with the guard in `processDocument`, which only proceeds on `QUEUED`. A separate `RETRYING` state would require the guard to accept two states, and every other status check to be updated in step. Reusing `QUEUED` keeps exactly one "ready for work" state. The cost is that `QUEUED` is ambiguous — hence the `retry_count` convention.

**Why `REJECTED` is not `FAILED`.** They demand opposite responses. Rejected → tell the customer to re-upload. Failed → page an engineer. They are counted separately in the completion event ([§9.3](#93-kafka-completion-event)) for exactly this reason, and any dashboard or alert must keep them apart. **A spike in `FAILED` is an incident; a spike in `REJECTED` is a product or prompt-calibration signal.**

**Why `processing_started_at` is overwritten on every retry.** It records the start of the *current* attempt, which is what you want when diagnosing "how long has this been stuck?" The cost is that the original first-attempt time is lost. `created_at` is the fallback for total age.

### 11.3 Combined lifecycle: how the two interact

```mermaid
flowchart TD
    A["POST /process<br/>request PENDING, N documents QUEUED"] --> B["N SQS FIFO messages, group = requestId"]
    B --> C{"Consumer picks a document"}
    C -->|"status != QUEUED"| D["skip, ack, no state change"]
    C -->|"status == QUEUED"| E["PROCESSING"]
    E --> F{"S3 + LLM"}
    F -->|"accepted"| G["COMPLETED"]
    F -->|"rejected"| H["REJECTED"]
    F -->|"exception, retries remain"| I["back to QUEUED, rethrow → SQS redelivers"]
    F -->|"exception, retries exhausted"| J["FAILED"]
    I --> C
    G --> K["checkAndUpdateParent"]
    H --> K
    J --> K
    K --> L{"terminal count >= total_documents?"}
    L -->|no| M["request PROCESSING, processed_documents updated"]
    L -->|yes| N["request PROCESSED, completed_at set"]
    N --> O["SendMessage to completion queue"]
    O --> P["OcrCompletionConsumer, ~5s later"]
    P --> Q{"request status == PROCESSED?"}
    Q -->|no| R["WARN, ack, event LOST FOREVER"]
    Q -->|yes| S["Kafka completion event with the three counts"]
    M --> C
```

**Diagram caption:** follow the loop from `C` back to `C` — that is the retry cycle, and it is bounded by `retry_count` against `max-retries` (which is **1** in production, so in practice there is no loop at all). Follow the branch at `Q` to `R` — that is the silent permanent data-loss path from [§19.2](#192-the-completion-guard-can-silently-drop-an-event-forever). Node `D` is what makes redelivery safe.

---

## 12. Cross-cutting concerns

### 12.1 Authentication

Covered in detail in [§10.11](#1011-flow-9-authentication-and-correlation). Summary:

| Property | Value |
|---|---|
| Mechanism | One static shared secret in the `X-Service-Token` header |
| Implementation | `ApiTokenAuthFilter` (`OncePerRequestFilter`) |
| Scope | Everything **except** URIs containing `/health` or `/actuator` |
| Source of the secret | AWS Secrets Manager key `ocr.service-token` → `ocr.security.service-token` |
| Local value | `local-dev-token`, hard-coded in `application-local.yaml:25` |
| Number of tokens | **One, shared by all callers.** No per-tenant tokens. |
| Rotation | Change the secret and restart every task. **There is no dual-token grace period, so rotation is a hard cutover with a window of 401s.** |
| Spring Security's role | None. `anyRequest().permitAll()`. |

### 12.2 Tenancy

#### What's happening (plain English)

Every caller declares who they are with a header. The service checks the name against a list in the database and refuses anyone not on it. The name is then stamped onto the batch and all its documents, and later determines which announcement name is used on Kafka. That is the entire tenancy model: an allow-list plus a label.

#### How it works in code

| Concern | Where |
|---|---|
| Header | `X-Tenant-Name`, required on `POST /process` (`controller/OcrController.java:33`) |
| Validation | `TenantConfigService.validateTenantExists()` → `422` if absent from `tenant_configs` |
| Propagation | `request.setTenantName(header)` → copied to `ocr_requests.tenant_name` and to each `ocr_documents.tenant_name` |
| Use at completion | `OcrCompletionEventProducer` reads `tenant_configs.tenant_config->>'event_name'` |
| Enforcement on reads | **None.** Neither GET endpoint takes or checks the header. |
| Row-level isolation | **None.** No query filters by tenant. |

#### Why it's built this way

The model is deliberately thin because there is exactly one intended shape of caller: an internal service. The allow-list stops an unregistered service from silently generating work whose completion event could never be routed. Storing `tenant_name` on both tables denormalises deliberately so a document can be attributed without joining to its parent.

> ⚠️ **Gotcha — tenancy is not isolation.** `tenant_name` is a label, not a boundary. Any caller with the shared token can read any tenant's data through the GET endpoints. This is acceptable while there is one tenant and one token; it is a data-exposure bug the moment there are two. See [§16.2](#162-authorisation-and-its-limits).

> ⚠️ **Gotcha — `tenant_name` is nullable in the schema** (`entity/OcrRequest.java:31`), even though the write path always sets it. Rows predating the tenancy feature (commit `1fed35b`) could have `NULL`, and `OcrCompletionEventProducer` explicitly handles that case by skipping the event (`service/OcrCompletionEventProducer.java:38`).

### 12.3 Validation

| Layer | Mechanism | Example failure |
|---|---|---|
| HTTP header | `@RequestHeader(value = "X-Tenant-Name")`, required by default | `MissingRequestHeaderException` → `400` |
| Request body | Jakarta Bean Validation via `@Valid` on the `@RequestBody` | `MethodArgumentNotValidException` → `400` with a `details` array |
| Nested list | `@NotNull @NotEmpty @Valid List<DocumentRequest>` — the `@Valid` cascades into each element | `documents[0].s3Url: must not be blank` |
| JSON parsing / enums | Jackson, with `accept-case-insensitive-enums: true` | `HttpMessageNotReadableException` → `400 Malformed Request` |
| Business rules | `TenantConfigService.validateTenantExists()` | `TenantNotFoundException` → `422` |
| Database | `NOT NULL` and `UNIQUE` constraints | `DataIntegrityViolationException` |

Constraints in force: `OcrProcessRequest` — `@NotBlank` on `requestId`, `userId`, `bucketName`; `@NotNull @NotEmpty @Valid` on `documents`. `DocumentRequest` — `@NotNull` on `documentType`, `@NotBlank` on `s3Url`.

> ⚠️ **What is *not* validated:** that the S3 object exists (discovered only at fetch time, in the consumer, minutes later); that `bucket_name` is one this service may read; that `request_id` is a UUID (any non-blank string is accepted); the size of `documents` (no maximum); the length of any string field; and that `group_id` looks like anything in particular. **The most consequential of these is the missing S3 existence check** — a typo'd key produces a `202`, then a `FAILED` document several seconds later, with no signal to the caller until they poll.

### 12.4 Error handling and the error taxonomy

#### What's happening (plain English)

All errors are turned into HTTP responses in one place. The rule is that the client gets a short, generic message and the full detail goes only to the logs — so a database error never leaks a table name or a connection string to a caller.

#### How it works in code

`exception/OcrExceptionHandler.java`, a `@RestControllerAdvice`. The exception hierarchy:

```
RuntimeException
└── OcrServiceException                       (exception/OcrServiceException.java)
    ├── DocumentNotFoundException             404 — "OcrDocument not found: <uuid>"
    ├── RequestNotFoundException              404 — "OcrRequest not found for requestId: <id>"
    ├── OcrProcessingException                500 — client sees "Document processing failed"
    ├── PromptTemplateNotFoundException       500 — client sees "Prompt template not available…"
    └── TenantNotFoundException               422 — message passed through
```

| Exception | Status | `error` | Message to client | Logged at |
|---|---|---|---|---|
| `MethodArgumentNotValidException` | 400 | `Validation Failed` | `Request validation failed` + `details[]` | `WARN` |
| `HttpMessageNotReadableException` | 400 | `Malformed Request` | Generic | `WARN` |
| `MissingRequestHeaderException` | 400 | `Missing Required Header` | Names the header | `WARN` |
| `TenantNotFoundException` | 422 | `Tenant Not Found` | **Passed through** — includes the tenant name | `WARN` |
| `DocumentNotFoundException`, `RequestNotFoundException` | 404 | `Not Found` | **Passed through** — includes the ID | `WARN` |
| `OcrProcessingException` | 500 | `Processing Error` | `Document processing failed` | `ERROR` + stack |
| `PromptTemplateNotFoundException` | 500 | `Configuration Error` | `Prompt template not available for the requested document type` | `ERROR` + stack |
| `DataAccessException` | 500 | `Database Error` | `A database error occurred` | `ERROR` + `getMostSpecificCause()` |
| `SdkException` | **502** | `AWS Service Error` | `An external service error occurred` | `ERROR` + stack |
| `IllegalStateException` | 500 | `Configuration Error` | **Passed through** | `ERROR` + stack |
| `Exception` (catch-all) | 500 | `Internal Server Error` | `An unexpected error occurred` | `ERROR` + stack |

Uniform body: `{status, error, message, details, timestamp}` (`OcrExceptionHandler.java:191`).

#### Why it's built this way

**Why 502 for AWS errors.** `SdkException` means *someone else's* service failed, not ours. `502 Bad Gateway` tells the caller the failure is upstream of us and is worth retrying, where `500` would suggest a bug in this service.

**Why some messages pass through and some do not.** The rule is: pass through what the caller already knows or supplied (their tenant name, their request ID), suppress anything derived from internal state (SQL, connection strings, class names, stack traces). `TenantNotFoundException` echoes the tenant name because the caller sent it; `DataAccessException` says only "a database error occurred" because its real message contains schema detail.

> ⚠️ **Gotcha — `IllegalStateException` passes its message straight to the client** (`OcrExceptionHandler.java:165`). Today the only source is `OcrProviderResolver`, whose message lists the configured and available provider names — mild internal disclosure. But `IllegalStateException` is thrown by an enormous amount of JDK and library code, and any of those messages would also be returned verbatim. Prefer a specific exception type over `IllegalStateException` in new code.

> ⚠️ **Gotcha — this advice only covers the HTTP path.** SQS consumers do not go through `@RestControllerAdvice`. Their error handling is the `try/catch/rethrow` inside each consumer, and the semantics are entirely different: a rethrow means "do not acknowledge, redeliver me." See [§9.1](#91-document-processing-queue).

### 12.5 Logging and correlation

#### What's happening (plain English)

Every log line carries up to three tracking numbers so that all the lines belonging to one request, one document, or one end-to-end journey can be pulled together. On the web path the tracking number comes from the caller or is generated; on the queue path a fresh one is generated per message.

#### How it works in code

`src/main/resources/logback.xml:5`:

```xml
<pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [reqId:%X{requestId}] [docId:%X{documentId}] [corrId:%X{correlationId}] %-5p [%t] %c{1}:%L - %m%n</pattern>
```

| Key | Set where | Value |
|---|---|---|
| `correlationId` | `RequestTrackingFilter:27` (HTTP), both consumers (queue) | Caller's `x-request-id`, else a random 32-hex string |
| `requestId` | `OcrController:37`, `OcrDocumentConsumer:41`, `OcrCompletionConsumer:45` | The business `request_id` |
| `documentId` | `OcrDocumentConsumer:42` only | The document UUID |

Cleared in a `finally` in all three places.

Example:
```
2026-09-01 14:29:45.899 [reqId:550e8400-…] [docId:a1b2c3d4-…] [corrId:9f1c2d3e…] INFO  [ocr-document-consumer-2] OcrDocumentPersistenceService:63 - Document a1b2c3d4-… completed with result: ACCEPT
```

| Property | Value |
|---|---|
| Root level | `info` (`logback.xml:9`) |
| Appenders | `CONSOLE` only — stdout, captured by the ECS log driver |
| Format | Plain text, **not JSON** |
| Datadog log injection | `DD_LOGS_INJECTION=true` in the Dockerfile — but see the gotcha |
| Log levels used | `INFO` for lifecycle, `WARN` for expected-but-notable, `ERROR` for failures |

> 🔥 **Incident risk — the logs do not reach Datadog.** A search for `service:ocr-service` over 30 days and for the bare string `ocr-service` over 7 days both return **zero log events** (queries in [§13.9](#139-logs)). Every log line quoted in this document exists in the container's stdout and nowhere you can query. **During an incident you cannot grep these logs from Datadog; you must pull the ECS/CloudWatch log stream for the task directly.** This is by far the biggest observability gap.

> ⚠️ **Gotcha — `DD_LOGS_INJECTION=true` cannot work with this pattern.** The setting makes the tracer inject `dd.trace_id` and `dd.span_id` into the MDC — but `logback.xml` uses an explicit pattern listing only `requestId`, `documentId` and `correlationId`. The injected keys are never printed. Even if log shipping were enabled, **logs would not correlate to traces.** Add `[dd.trace_id=%X{dd.trace_id} dd.span_id=%X{dd.span_id}]` to the pattern, or switch to a JSON encoder that emits the whole MDC.

> ⚠️ **Gotcha — `logback.xml` overrides Spring Boot's defaults entirely.** Because the file is named `logback.xml` (not `logback-spring.xml`), Spring Boot's `defaults.xml` is not applied: no colour coding, no `logging.level.*` property support from YAML, and no profile-conditional configuration. Setting `logging.level.tech.vance=DEBUG` in a YAML file **will not work.** Note that `docker/Dockerfile-prod:40` passes `-Dlogging.level.root=info` as a JVM system property, which does apply — that is the only lever available. **This is why the `log.debug` progress line in the rollup ([§10.6](#106-flow-4-completion-rollup)) is invisible and cannot easily be turned on.**

### 12.6 Tracing and metrics

| Concern | Status |
|---|---|
| Distributed tracing | Datadog APM via `dd-java-agent` 1.56.1, auto-instrumentation only |
| Instrumented automatically | Servlet requests, Spring handlers, JDBC/PostgreSQL, OkHttp, AWS SDK v2 |
| Trace context propagation | `CommonOkHttpTracingInterceptor` from core-commons is registered on every OkHttp client (`config/OkHttpConfig.java:25`) |
| Manual spans | **None.** No `@Trace`, no `Tracer` usage anywhere. |
| Custom metrics | **None.** No Micrometer `MeterRegistry`, no StatsD, no DogStatsD client in the code. |
| Runtime metrics | `DD_RUNTIME_METRICS_ENABLED=true` — JVM heap, GC, threads |
| Profiling | `DD_PROFILING_ENABLED=true` with CPU, wall-clock, allocation and heap profiling |

Observed span operations over 30 days: `servlet.request`, `spring.handler`, `postgresql.query`, `http.request`, `aws.http`. **Nothing else.**

> ⚠️ **Not instrumented — the SQS consumer path produces no spans.** A document's journey from queue message through S3, LLM and database is not a trace you can open in APM. Auto-instrumentation covers the AWS SDK calls the *service* makes, but the vance-commons `SqsConsumerManager` polling loop is not a recognised entry point, so nothing roots a trace. **Suggested addition:** wrap `OcrDocumentConsumer.processMessage()` in a manual span, or upgrade to a msg-commons version with tracing support. Without it, the core flow of this service is unobservable end to end.

> ⚠️ **Not instrumented — there are no business metrics at all.** See [§13.7](#137-business-metrics) for the full list of what is missing and what to add.

### 12.7 Concurrency and locking

| Mechanism | Where | Protects |
|---|---|---|
| Optimistic lock | `@Version` on `OcrRequest` | Concurrent parent rollups |
| Retry on conflict | `OcrRequestCompletionService`, 3 attempts | Lost updates under contention |
| SQS FIFO message groups | `MessageGroupId = requestId` | Serialises documents within one batch |
| SQS FIFO deduplication | `MessageDeduplicationId = documentId` | Duplicate messages within 5 minutes |
| Status guard | `processDocument`: proceed only if `QUEUED` | Reprocessing a claimed or finished document |
| Unique constraint | `ocr_requests.request_id` | Concurrent duplicate batch creation |
| `computeIfAbsent` | `PromptTemplateEngine` | Duplicate prompt assembly |

**No pessimistic locking, no distributed locks, no `SELECT ... FOR UPDATE`, no leader election.**

> ⚠️ **Gotcha — the status guard is check-then-act, not compare-and-set.** Two consumers could both read `QUEUED` before either writes `PROCESSING`. FIFO ordering makes this practically impossible today; it becomes possible the moment the queue is changed to standard, or if a message is ever manually re-published while one is in flight beyond the dedup window. The robust fix is a conditional update — `UPDATE ocr_documents SET status='PROCESSING' WHERE id=? AND status='QUEUED'` — and proceeding only if one row was affected.

### 12.8 Clocks and timezones

| Concern | Behaviour |
|---|---|
| Timestamp type | `java.time.LocalDateTime` everywhere — **no timezone, no offset** |
| Source | `LocalDateTime.now()` on the container's default zone; Hibernate `@CreationTimestamp`/`@UpdateTimestamp` |
| Container zone | Not set in either Dockerfile → the JVM default, which on `eclipse-temurin` is **UTC** |
| Database column type | `timestamp` (without time zone) |
| API responses | Jackson-serialised `LocalDateTime`, e.g. `2026-09-01T14:30:02.769` |
| Kafka payload | `completed_at` is `LocalDateTime.toString()` — a plain string |

> ⚠️ **Gotcha — nothing in this service is timezone-aware, and the correctness depends on an implicit default.** Every timestamp is UTC only because the base image's default zone is UTC. Setting `TZ` in the task definition, or a base-image change, would silently shift every timestamp with no error anywhere. **Consumers must treat all timestamps as UTC and must not attempt offset-aware parsing.** Using `Instant` or `OffsetDateTime` would make this explicit; it would be a breaking change to the API and the event payload.

### 12.9 Money, rounding and numeric handling

The service handles no money. It *extracts* monetary strings from documents — `gross_pay`, `loan_amount`, `sale_amount` — and the prompts are explicit that these must be extracted **exactly as printed, including the currency symbol, with no conversion and no reformatting** (`SALARY_SLIP.txt`, `LOAN_PROCEEDS.txt`, `SALE_PROCEEDS.txt`). Indian-format amounts such as `1,25,00,000` must be preserved as written rather than normalised to `12,500,000`.

The only numerics the service itself handles are confidence scores, stored as `BigDecimal` and mapped to PostgreSQL `numeric` — no floating-point rounding anywhere.

> 💡 **Why amounts are strings, not numbers.** Parsing "AED 15,000" or "INR 50,00,000" into a typed amount requires knowing the locale, the currency and the grouping convention — all of which vary by document and can be misread. Extracting the literal string keeps this service honest about what it saw and pushes normalisation to a caller that has more context. A wrong number here would be a compliance defect.

### 12.10 Feature flags, rate limiting, circuit breakers

**All three are absent.**

| Concern | Status |
|---|---|
| Feature flags | None. No flag client, no toggles. The only runtime switches are config properties (`ocr.processing.default-provider`, `queues.*.polling-enabled`, `llm.model`), each requiring a restart. |
| Rate limiting | None. No limiter, no per-tenant quota, no concurrency cap beyond `poller-count`. |
| Circuit breakers | None. No Resilience4j, no Hystrix, no bulkheads. |
| Retries | Hand-written loops only: 2 attempts for each SQS publish, 3 for optimistic-lock conflicts, `max-retries` for document processing. OkHttp `retry-attempts` is `0` on both profiles. Both profiles also set `retry-on-connection-failure: true` (`application.yaml:68,81`). This may allow one retry when a connection fails (inferred: the mapping is in java-commons `OkHttpClientFactory`). |
| Timeouts | Only on the LLM HTTP client. **No JDBC query timeout, no `HikariCP` connection timeout override, no S3 SDK timeout override, no Kafka delivery timeout override.** |

> 🔥 **Incident risk — `queues.*.polling-enabled` is the only kill switch, and it needs a redeploy.** During an OpenRouter incident there is no way to stop consuming, no way to slow down, and no way to shed load without changing configuration and restarting all four tasks. In the meantime every document burns its (single, in production) retry and lands in `FAILED`, requiring a manual replay once the provider recovers. The nearest equivalent capability elsewhere in the estate is the `ai_document_qc_enabled` flag on `verification-service`, whose monitor runbook names "toggle the flag off" as the mitigation — this service has no such lever. See [§19.4](#194-no-circuit-breaker-and-no-provider-fallback).

---

## 13. Production behaviour & metrics (Datadog)

**Datadog site:** `app.datadoghq.eu`. **Service tag:** `ocr-service`. **Window:** 30 days ending 2026-09-01 unless stated. Every number below came from a real query, and the query is printed with it. Where a figure does not exist, this section says so explicitly rather than estimating.

> 🔄 **2026-12-21:** the figures below were not re-queried. They describe the 30 days to 2026-09-01. The code did not change since, so the code-defined limits in [§13.13](#1313-performance--metrics--code-defined-limits) still apply.

### 13.1 The headline: this service has never done its job in production

Before any table, the fact that reframes all of them.

| Question | Answer | Query |
|---|---|---|
| Environments reporting APM | **`prod` only.** Zero spans from `stg`, `stage`, `dev`. | `aggregate_spans query:"service:ocr-service AND -env:prod"` → 0 buckets, 30 d |
| OCR requests received | **0** | No `POST /api/v1/ocr/process` resource exists in `aggregate_spans service:ocr-service group_by resource_name`, 30 d |
| SQS messages produced | **0** | `sum:aws.sqs.number_of_messages_sent{queuename:*ocr*}.as_count()` = 0, 30 d |
| LLM calls made | **0** | No `okhttp`/`http.request` span to `openrouter.ai`; span operations are only `servlet.request`, `spring.handler`, `postgresql.query`, `http.request`, `aws.http` |
| S3 objects fetched | **0** | No S3 span in the operation list |
| Business SQL executed | **0** | 925,441 of 927,232 Postgres spans are `resource_name:postgresql.query` from `HikariPool-1:housekeeper` |
| Error spans | **0** | `aggregate_spans query:"service:ocr-service status:error"` → 0 buckets, 30 d |
| Application logs in Datadog | **0** | `search_datadog_logs query:"service:ocr-service"` 30 d → 0; `query:"ocr-service"` 7 d → 0 |
| Incidents ever | **0** | `search_datadog_incidents query:"title:*ocr*"` → 0 |
| Container OOM kills | **2,290 events, ~76/day** | `aggregate_events query:"source:docker service:ocr-service oom"`, 30 d |

**How to read this.** The service is deployed, running, healthy by its own health check, and doing nothing except answering health checks and being killed by the kernel about twelve times a day. Every performance number in the rest of this section is therefore a measurement of an **idle** service. Treat them as a baseline for what "nothing happening" looks like, not as a capacity model. The one number that *is* a genuine warning — the memory profile in [§13.6](#136-infrastructure-profile) — is a warning precisely because it is this bad at idle.

### 13.2 Traffic profile

| Metric | Value | Query |
|---|---|---|
| Total HTTP requests, 30 d | **1,184,577** | `sum:trace.servlet.request.hits{service:ocr-service,env:prod}.as_count()` |
| Requests per day | 39,486 | derived |
| Requests per second (mean) | **0.457/s** | derived; corroborated by `.as_rate()` below |
| Requests per second, 7 d hourly mean | **0.456/s** | `sum:trace.servlet.request.hits{service:ocr-service,env:prod}.as_rate()`, 7 d, 1 h interval |
| Requests per second, 7 d minimum | 0.394/s | same query |
| Requests per second, 7 d maximum (peak) | **0.484/s** | same query |
| Peak-to-trough ratio | **1.23×** | derived |

**Per endpoint, 30 days**

| Resource | Requests | % of total | Per day | Per second | Query |
|---|---|---|---|---|---|
| `get_/health` | **1,035,499** | 87.4 % | 34,517 | 0.3995 | `sum:trace.servlet.request.hits{service:ocr-service,env:prod,resource_name:get_/health}.as_count()` |
| `404` | **149,134** | 12.6 % | 4,971 | 0.0575 | `…,resource_name:404}.as_count()` |
| `post_/api/v1/ocr/process` | **0** | 0 % | 0 | 0 | resource does not exist |
| `get_/api/v1/ocr/requests/?/documents` | **0** | 0 % | 0 | 0 | resource does not exist |
| `get_/api/v1/ocr/groups/?/documents` | **0** | 0 % | 0 | 0 | resource does not exist |

**Daily and weekly shape:** **completely flat.** Across 168 hourly buckets over 7 days the rate never leaves the band 0.394–0.484 req/s. There is no daily peak, no weekday/weekend difference, no month-end or payday spike. That is the signature of 100 % synthetic traffic.

**How to read this.** A healthy day and an incident day look identical on this chart, because nothing real is being measured. The two useful readings are: (a) `get_/health` at ~0.4/s across 4 tasks means each task is polled every ~10 s, which is the ALB health-check interval; (b) if a genuine diurnal curve ever appears in this chart, **a tenant has been switched on** — and everything in [§19](#19-known-issues-tech-debt--gotchas) becomes urgent that day.

> ⚠️ **The 149,134 "404" requests are a monitoring misconfiguration, not an attack.** Every one of them is the Datadog Agent sidecar calling `http://localhost:8080/beacon-service/metrics` with `User-Agent: Datadog Agent/7.72.2`. That path belongs to a *different* service (`beacon-service`); it was copy-pasted into this task's OpenMetrics/Prometheus check configuration. This service exposes no Prometheus endpoint at all, so **12.6 % of its total traffic is a scrape that has never once succeeded**, and any dashboard built on `beacon-service`-style metrics for `ocr-service` is silently empty. Evidence: `search_datadog_spans query:"service:ocr-service resource_name:404"`, where every sampled span carries `http.url: http://localhost:8080/beacon-service/metrics`.

### 13.3 Latency profile

**Per resource, 30 days.** All values converted from nanoseconds. Query for every row: `aggregate_spans query:"service:ocr-service" computes:[P50,P95,P99,MAX of @duration] group_by resource_name`, 30 d.

| Resource | Spans (sampled) | p50 | p95 | p99 | max |
|---|---|---|---|---|---|
| `GET /health` | 17,833 | **1.036 ms** | 4.371 ms | **500.2 ms** | **1,173 ms** |
| `HealthController.healthCheck` | 17,833 | 0.306 ms | 1.426 ms | 111.6 ms | 594.8 ms |
| `postgresql.query` | 14,303 | 0.831 ms | 9.728 ms | 16.69 ms | 218.2 ms |
| `404` | 5,197 | 0.209 ms | 0.722 ms | 1.290 ms | 303.5 ms |
| `GET /v2/credentials/?` | 951 | 1.290 ms | 81.05 ms | 86.06 ms | 92.55 ms |
| `select current_schema ( )` | 438 | 1.370 ms | 79.44 ms | 84.36 ms | 88.98 ms |
| `SecretsManager.GetSecretValue` | 347 | **1,280.7 ms** | 1,595.8 ms | 1,799.3 ms | **2,381.0 ms** |
| `select string_agg…pg_get_keywords…` | 346 | 9.535 ms | 95.11 ms | 111.6 ms | 182.1 ms |
| `SHOW TRANSACTION ISOLATION LEVEL` | 345 | 11.19 ms | 91.38 ms | 98.99 ms | 216.9 ms |
| `Ssm.GetParametersByPath` | 344 | 150.7 ms | 274.5 ms | 303.4 ms | 400.3 ms |
| `select current_catalog` | 343 | 1.316 ms | 79.44 ms | 82.69 ms | 86.25 ms |

**`GET /health` over the last 7 days**, for a finer view (`aggregate_spans query:'service:ocr-service resource_name:"GET /health"'`, 7 d): p50 **1.036 ms**, p90 **2.598 ms**, p95 **4.116 ms**, p99 **480.6 ms** across 4,512 sampled spans.

**Slowest by p99:** `SecretsManager.GetSecretValue` (1.80 s) — startup only.
**Slowest by total time consumed:** also `SecretsManager.GetSecretValue` — 367 calls × ~1.3 s ≈ **8 minutes of wall-clock across 30 days spent waiting for secrets at boot.**

**Downstream dependency latency**

| Dependency | Calls, 30 d | p50 | p99 | When |
|---|---|---|---|---|
| PostgreSQL | 927,232 | 0.831 ms | 16.69 ms | Continuously (pool housekeeping) |
| AWS Secrets Manager | 367 | 1,280.7 ms | 1,799.3 ms | Startup only |
| AWS SSM Parameter Store | 367 | 150.7 ms | 303.4 ms | Startup only |
| ECS credentials endpoint | 951 | 1.290 ms | 86.06 ms | SDK credential refresh |
| **OpenRouter** | **0** | — | — | ⚠️ never called |
| **AWS S3** | **0** | — | — | ⚠️ never called |
| **Kafka** | **0** | — | — | ⚠️ never called |

**How to read this.** The p50s are all sub-millisecond because the work is trivial. **The number that matters is the `GET /health` p99 of 500 ms against a p50 of 1 ms — a 480× spread on a handler that returns a constant string.** No handler doing no work takes half a second; that tail is stop-the-world JVM pause time, and it is the observable shadow of the memory problem in [§13.6](#136-infrastructure-profile). The postgres p95 of 9.7 ms against a p50 of 0.8 ms tells the same story from a different angle — the housekeeper thread is also being paused. **Watch `GET /health` p99: when it drops to single-digit milliseconds, the memory configuration is fixed.**

### 13.4 Error profile

| Metric | Value | Query |
|---|---|---|
| HTTP errors (5xx), 30 d | **0** (metric returns null) | `sum:trace.servlet.request.errors{service:ocr-service,env:prod}.as_count()` |
| Error spans of any kind, 30 d | **0** | `aggregate_spans query:"service:ocr-service status:error"` → 0 buckets |
| Error rate | **0 %** | derived |
| 4xx responses | 149,134 (all `404`, all the agent scrape) | `…resource_name:404` |
| Top exception classes | **None recorded** | no error spans exist |
| Timeouts | **0** | no LLM or S3 calls have been made |
| Retries | **0** | no document has ever been processed |
| Availability / SLO attainment | ⚠️ **No SLO is defined for this service.** No Datadog SLO object exists. | — |
| Error budget remaining | n/a — no SLO | — |

**How to read this.** A 0 % error rate here means "nothing happened," not "everything worked." The 404s do **not** count as errors to the tracer (the span `status` is `ok`), which is correct — but it means the error-rate anomaly monitor in [§13.10](#1310-monitors-and-alerts) is watching a metric that has been flat zero for its entire life and has therefore never been validated against a real signal.

> ⚠️ **Not instrumented — there is no SLO, no availability target and no error budget for this service.** **Suggested addition:** once a tenant is live, define an SLO on `POST /api/v1/ocr/process` availability (say 99.9 % non-5xx over 30 days) and a second on document completion latency (say 95 % of documents terminal within 5 minutes of submission).

### 13.5 Async / SQS profile

**Per queue, 30 days.** Queries: `sum:aws.sqs.number_of_messages_sent{queuename:<name>}.as_count()`, `…number_of_messages_received…`, `…number_of_empty_receives…`, `max:aws.sqs.approximate_number_of_messages_visible{…}`, `max:aws.sqs.approximate_age_of_oldest_message{…}`.

| Queue | Sent | Received | Empty receives | Peak backlog | Peak oldest-message age | DLQ depth |
|---|---|---|---|---|---|---|
| `ocr-document-extraction-prod-01.fifo` | **0** | **0** | **2,571,837** | **0** | **0 s** | — |
| `ocr-document-extraction-prod-01-dlq.fifo` | 0 | 0 | 0 | 0 | 0 s | **0** |
| `ocr-completion-consumer-prod-01` | **0** | **0** | **515,214** | **0** | **0 s** | — |
| `ocr-completion-consumer-prod-01-dlq` | 0 | 0 | 0 | 0 | 0 s | **0** |

**Derived poll rates**

| Queue | Empty receives/s | Expected from config | Match |
|---|---|---|---|
| Document (FIFO) | 2,571,837 ÷ 2,592,000 = **0.9922/s** | `poller-count: 5` × 4 tasks = 20 pollers ÷ 20 s long poll = **1.000/s** | ✅ |
| Completion | 515,214 ÷ 2,592,000 = **0.1988/s** | `poller-count: 1` × 4 tasks = 4 pollers ÷ 20 s = **0.200/s** | ✅ |
| Ratio between them | **4.991 : 1** | 5 : 1 | ✅ |

**How to read this.** This table is the most informative thing in the section, for three reasons.

1. **The consumers are alive and correctly configured.** 2.57 million empty receives is proof of continuous long-polling; the queues are reachable and IAM permits `ReceiveMessage`.
2. **The 4.991:1 ratio confirms the deployed topology independently of any config file** — 5 document pollers to 1 completion poller, on 4 tasks, with a 20-second long poll. This is the only evidence available anywhere for the long-poll wait time.
3. **Zero sent, zero received, zero backlog, zero DLQ, zero message age — the pipeline has never carried a single message.**

A healthy day with real traffic would show: `number_of_messages_sent` matching the document count, `number_of_messages_received` slightly above it (redeliveries), backlog spiking on submission and draining within minutes, `approximate_age_of_oldest_message` staying under a minute, and DLQs at zero. **Any non-zero DLQ depth is an incident** — see [§15.11](#1511-drain-or-replay-a-dlq).

| Property | Value | Source |
|---|---|---|
| Consumer concurrency (document) | 5/task × 4 tasks = 20 | `application-prod.yaml:17`, corroborated by poll rate |
| Consumer concurrency (completion) | 1/task × 4 tasks = 4 | `application-prod.yaml:23`, corroborated |
| Long-poll wait | ~20 s | ❓ inferred from the poll rate |
| Batch size | ❓ Unverified | `SqsClientConfig.defaultConfig()` in msg-commons |
| Visibility timeout | ❓ Unverified | AWS-side |
| `maxReceiveCount` | ❓ Unverified | AWS-side |
| Completion delivery delay | ~5 s ❓ Unverified | AWS-side; asserted by `README.md` |
| Per-message processing time | ⚠️ **Not instrumented** | no consumer spans exist |

> ⚠️ **Not instrumented — there is no per-message processing-time metric and no consumer trace.** **Suggested addition:** a manual APM span around `OcrDocumentConsumer.processMessage()`, plus a timer metric `ocr.document.processing.duration{document_type,outcome}`.

### 13.6 Infrastructure profile

**This is the section that matters today.**

| Metric | Value | Query |
|---|---|---|
| ECS desired tasks | **4** | `avg:aws.ecs.service.desired{servicename:vance-core-prod-london-01-ocr-service-svc}` |
| ECS running tasks (mean) | 3.993 | `avg:aws.ecs.service.running{…}` |
| Task definition revisions seen, 30 d | **1** (`:3`) | `aggregate_spans CARDINALITY task_version` |
| CPU limit per app container | 1024 units (1 vCPU) | `avg:ecs.fargate.cpu.limit{service:ocr-service}` |
| CPU used, mean | **1.85 %** | `avg:ecs.fargate.cpu.percent{service:ocr-service}` |
| CPU used, min / max | 1.51 % / 2.60 % | same |
| CPU throttling | 0 observed | `container.cpu.throttled` present, no non-zero reading found |
| **Memory limit per app container** | **2,147,483,648 B (2.000 GiB)** | `avg:container.memory.limit{service:ocr-service}` |
| **Memory used, 30 d peak** | **2,144,460,572 B — 99.86 % of the limit** | `max:container.memory.usage{service:ocr-service}` |
| **Memory used, 7 d hourly peak (app container)** | **2,146,500,608 B — 99.954 % of the limit** | `max:container.memory.usage{service:ocr-service,ecs_container_name:ocr-service}` |
| Fargate memory used, mean | 1,997,244,560 B (1.860 GiB) = 93.0 % of limit | `avg:ecs.fargate.mem.usage{service:ocr-service}` |
| Fargate memory used, min / max | 1,818,007,203 B / 2,104,395,666 B | same |
| **JVM heap committed** | **2,147,483,648 B (2.000 GiB)** — exactly the container limit | `avg:jvm.heap_memory_committed{service:ocr-service}` |
| **JVM heap max (`-Xmx`)** | **3,221,225,472 B (3.000 GiB)** — 1 GiB beyond the container limit | `avg:jvm.heap_memory_max{service:ocr-service}` |
| JVM heap actually used | mean 677,158,643 B (645.8 MiB); min 547.2 MiB; max 745.3 MiB | `avg:jvm.heap_memory{service:ocr-service}` |
| JVM non-heap | 257,407,842 B (245.5 MiB) | `avg:jvm.non_heap_memory{service:ocr-service}` |
| JVM threads | 51.03 | `avg:jvm.thread_count{service:ocr-service}` |
| **Docker OOM events, 30 d** | **2,290** (range 21–163/day, mean 76/day) | `aggregate_events query:"source:docker service:ocr-service oom"` |
| **Distinct ECS task ARNs, 30 d** | **364** | `aggregate_spans CARDINALITY task_arn` |
| Distinct container IDs, 30 d | 368 | `aggregate_spans CARDINALITY container_id` |
| Distinct JVM runtime IDs, 30 d | 372 | `aggregate_spans CARDINALITY @runtime-id` |
| Distinct JVM runtime IDs per day | 4 – 30 (mean 12.0) | same, `group_by interval 86400000` |
| Longest observed app-container uptime, 7 d | 205,473 s (57.1 h) | `avg:container.uptime{service:ocr-service,ecs_container_name:ocr-service}` |
| Mean task lifetime | 120 task-days ÷ 364 tasks = **7.9 hours** | derived |
| Autoscaling | ❓ None observed — desired stayed at 4 throughout | — |

#### The arithmetic

```
JVM heap committed at startup (-Xms2g)   2,147,483,648 B   (2.000 GiB)
JVM non-heap (metaspace, code cache,
  thread stacks, direct buffers)       +   257,407,842 B   (0.240 GiB)
                                        ────────────────
Minimum resident set the JVM needs       2,404,891,490 B   (2.240 GiB)

Container hard memory limit              2,147,483,648 B   (2.000 GiB)
                                        ────────────────
Deficit                                  −257,407,842 B   (−0.240 GiB)
```

The JVM is configured to require about 240 MB more than the container can ever give it, before running a single line of business logic. `-Xmx3g` compounds it by permitting the heap to grow another gibibyte past a wall it has already hit.

#### Five independent signals, one conclusion

| Signal | Value | Implies |
|---|---|---|
| Docker `oom` + `die` events | 2,290 in 30 d (~6.3 events per kill, duplicated by the collector) | ~365 OOM kills |
| Distinct ECS task ARNs | 364 | ~364 task replacements |
| Distinct container IDs | 368 | ~368 container starts |
| Distinct JVM runtime IDs | 372 | ~372 JVM starts |
| `Ssm.GetParametersByPath` / `SecretsManager.GetSecretValue` calls (one of each per boot) | 367 / 367 | ~367 application boots |

All five land between 364 and 372, on **one** task-definition revision — so these are not deployments. **The service is OOM-killed and replaced roughly 12 times a day, has been for at least 30 days, and nothing alerts on it.**

A representative event, verbatim from the Datadog event stream at `2026-09-01T16:42:24Z`:

```
383313560245.dkr.ecr.eu-west-2.amazonaws.com/vance-core/prod/london/01/ocr-service:latest 1 oom 1 die on
  OOM     ecs-vance-core-prod-london-01-ocr-service-svc-3-ocr-service-dca08b85d8cf80c0d801
  DIE     ecs-vance-core-prod-london-01-ocr-service-svc-3-ocr-service-dca08b85d8cf80c0d801
  CREATE  ecs-vance-core-prod-london-01-ocr-service-svc-3-ocr-service-fa9ee1d9c6b2ffe1bb01
  START   ecs-vance-core-prod-london-01-ocr-service-svc-3-ocr-service-fa9ee1d9c6b2ffe1bb01
```

followed 26 seconds later by ECS starting a replacement task and, 78 seconds after that, `(service vance-core-prod-london-01-ocr-service-svc) has reached a steady state.`

**How to read this.** Memory above 90 % of the limit is a warning; **above 99 % continuously, at zero load, is a system that is already failing.** CPU at 1.85 % of one vCPU shows the container is enormously over-provisioned on CPU and fatally under-provisioned on memory relative to its own JVM flags. The GC counters are effectively flat (heap used never exceeds 745 MiB against a 2 GiB commitment) which proves this is **not** a memory leak — it is a static misconfiguration. See [§19.1](#191-the-jvm-heap-settings-guarantee-oom-kills) for the fix.

> 🔥 **Incident risk:** today the crash loop is invisible because the service does no work — a task dies, ECS replaces it, the ALB re-registers it, nobody notices. **The moment a tenant is switched on, every one of those ~12 daily kills lands on top of in-flight documents, stranding each of them permanently in `PROCESSING` with no automatic recovery ([§10.5](#105-flow-3-document-processing-the-core-pipeline)).** Fixing the memory configuration is a hard prerequisite for carrying traffic.

### 13.7 Business metrics

⚠️ **This service emits no custom metrics of any kind.** There is no Micrometer `MeterRegistry`, no StatsD/DogStatsD client, no `@Timed`, no counter. Every metric tagged `service:ocr-service` in Datadog is auto-generated: `trace.*` from the APM tracer, `jvm.*` from runtime metrics, and `container.*` / `ecs.fargate.*` / `docker.*` from the infrastructure agent.

*(Verified with `search_datadog_metrics tag_filter:"service:ocr-service"`, 30 d — 180 metric names returned, all from those three families.)*

**Every business metric that should exist and does not:**

| Missing metric | Why it matters | Suggested name and emission point |
|---|---|---|
| Documents processed | Core throughput; nothing shows work is happening | `ocr.documents.terminal{document_type,status,tenant}` — counter in `applyResult()` and `handleFailure()` |
| Accept vs reject ratio | **The single most important quality signal.** Prompt drift or a model change shows up here first | derived from the above; alert on a step change |
| Failure rate | Distinguishes our breakage from bad images | derived from `status:FAILED` |
| LLM call latency | The dominant cost of the pipeline; invisible today | `ocr.llm.duration{model,document_type}` — timer in `OpenRouterVisionClient.analyzeImage()` |
| LLM tokens consumed | Directly proportional to spend | `ocr.llm.tokens{model}` — the value is already logged at `OpenRouterVisionClient.java:48` but never emitted as a metric |
| LLM error rate by status | 402 credits-exhausted is a known failure mode elsewhere in the estate | `ocr.llm.errors{status_code}` |
| Extraction confidence distribution | Detects quality degradation before customers complain | histogram of `overall_extraction_confidence` |
| Requests by status | Detects stuck batches | gauge `ocr.requests.by_status{status}` |
| Documents by status | Detects stranded `PROCESSING` documents | gauge `ocr.documents.by_status{status}` |
| Age of oldest non-terminal document | **The best single stuck-work alert available** | gauge `ocr.documents.oldest_non_terminal_age_seconds` |
| S3 fetch latency and size | Explains slow documents; would have caught the missing size guard | `ocr.s3.fetch.duration`, `ocr.s3.object.bytes` |
| Completion events published | Confirms downstream is being told | `ocr.completion.events{tenant,outcome}` |
| Completion events skipped | **Would make the silent-drop bug visible** | `ocr.completion.skipped{reason}` |
| Per-tenant volume | Capacity planning and billing | tag every metric above with `tenant` |

**Volume of core business events per day:** **0** for every one of them — requests created, documents processed, LLM calls, completion events. There is no funnel to measure and no conversion to report, because no entity has ever entered the funnel.

**Value-based metrics:** none emitted, none applicable — this service moves no money.

### 13.8 Dashboards

| Dashboard | ID | URL | What it is for |
|---|---|---|---|
| OCR Service — Golden Signals + KYC Metrics | `6xt-pux-9rh` | https://app.datadoghq.eu/dashboard/6xt-pux-9rh | The only dashboard for this service. Header note: `vance-core-prod-london-01-ocr-service-svc \| 2.0 vCPU \| 4295 MB` |

Its structure, from `get_datadog_dashboard 6xt-pux-9rh`:

| Group | Widgets | Verdict |
|---|---|---|
| Signal 1: Latency | `p50/p95/p99:trace.servlet.request{service:ocr-service,env:prod}` | ✅ Real and useful |
| | `avg:kyc_efr_analyze_ocr_seconds_max{*}`, `avg:kyc_sumsub_sync_ocr_data_seconds_max{*}`, `avg:kyc_workflow_efr_ocr_completed_seconds_max{*}` | ❌ **Wrong service.** These are `workflow-service` metrics from the legacy Sumsub OCR path. They have nothing to do with this service. |
| Signal 2: Traffic | `sum:trace.servlet.request.hits{service:ocr-service,env:prod}.as_rate()` | ✅ Real |
| | `sum:kyc_efr_analyze_ocr_seconds.count{*}.as_rate()`, `sum:kyc_workflow_update_ocr_document_data_seconds.count{*}.as_rate()` | ❌ Wrong service |
| Signal 3: Errors | `sum:trace.servlet.request.errors{service:ocr-service,env:prod}.as_rate()` | ✅ Real, permanently zero |
| Signal 4: Saturation | `avg:ecs.fargate.cpu.percent{ecs_service:…} * 1024 / avg:ecs.fargate.cpu.limit{…}`, marker at 85 % | ⚠️ See gotcha |
| | `avg:ecs.fargate.mem.usage{ecs_service:…} / avg:ecs.fargate.mem.limit{…} * 100`, marker at 85 % | ✅ **The most important widget on the dashboard** — it sits at ~93 % against an 85 % marker, permanently over the line |
| KYC / OCR Business Metrics | four `kyc_*` average-duration widgets | ❌ All `workflow-service` metrics |

> ⚠️ **Gotcha — seven of the thirteen widgets show another service's data.** The `kyc_*` and `workflow_*` metric families belong to `workflow-service`'s legacy Sumsub-based OCR path. Anyone using this dashboard to judge `ocr-service` will read `workflow-service`'s numbers and conclude this service is busy and healthy. **Delete those widgets or relabel the group; they are actively misleading during an incident.**

> ⚠️ **Gotcha — the CPU widget's formula looks wrong.** `ecs.fargate.cpu.percent` is already a percentage; multiplying by 1024 and dividing by `ecs.fargate.cpu.limit` (also 1024) happens to be a no-op here, so the displayed value is correct by coincidence. If the task's CPU allocation ever changes, this widget starts lying.

### 13.9 Logs

| Query | Window | Result |
|---|---|---|
| `search_datadog_logs query:"service:ocr-service"` (patterns, grouped by env/status) | 30 d | **0 patterns, 0 events** |
| `search_datadog_logs query:"ocr-service"` | 7 d | **0 events** |

**No application logs from this service reach Datadog.** The container writes plain text to stdout (`logback.xml`), the ECS log driver captures it, and it does not arrive in Datadog Logs.

| Consequence | Impact |
|---|---|
| No log search during an incident | You must fetch the ECS/CloudWatch log stream for the specific task |
| No alerting on log content | The `WARN` lines that mark silent data loss ([§9.3](#93-kafka-completion-event), [§10.7](#107-flow-5-completion-consumer--kafka-event)) can never be alerted on |
| No log-to-trace correlation | Compounded by the `DD_LOGS_INJECTION` gotcha in [§12.5](#125-logging-and-correlation) |
| Log retention | ❓ Unverified — whatever the ECS log driver is configured with |

> 🔥 **Incident risk:** several of this service's most dangerous failures are **`WARN`-log-only** — the completion guard skip, the missing-tenant skip, the missing-`event_name` skip, and the exhausted SQS publish retry. With no log pipeline, those failures are undetectable by any means short of noticing missing data downstream. **Enabling log shipping is the highest-leverage observability fix after the memory configuration.**

### 13.10 Monitors and alerts

Two monitors reference `service:ocr-service`. Query: `search_datadog_monitors query:"ocr"`.

#### Monitor 1 — `[prod] ocr-service traffic anomaly` (ID `116487813`)

```
avg(last_15m):anomalies(sum:trace.servlet.request.hits{service:ocr-service,env:prod}.as_count(),
  'agile', 3, direction='below', alert_window='last_15m', interval=60,
  count_default_zero='true', seasonality='weekly') >= 1
```

| Property | Value |
|---|---|
| Type | Anomaly (agile, weekly seasonality, 3 deviations, below only) |
| Severity | Heads-up. **Pages nobody.** |
| Notifies | `@slack-anomaly-alerts` |
| Created | 2026-08-14 by Amal Madhavan |
| Current status | OK |
| Tags | `env:prod`, `service:ocr-service`, `signal:anomaly`, `layer:dd-anomaly-slack`, `managed_by:manual-script` |

**What it means in plain English:** "This service is answering noticeably fewer requests than it normally does at this time of week."

**What to do when it fires:**
1. Check the ECS service — are tasks running? `aws ecs describe-services --cluster vance-core-prod-london-01-backend-cluster --services vance-core-prod-london-01-ocr-service-svc`
2. Check the ALB target group `tg-01-ocr` — are targets healthy?
3. **Today, this almost certainly means health checks stopped, not that customer traffic stopped**, because 87 % of the measured traffic *is* health checks. A drop means tasks are down or deregistered.
4. Look for a burst of OOM/die events in the event stream — several kills close together will dip the health-check count.

#### Monitor 2 — `[prod] ocr-service error-rate anomaly` (ID `116492132`)

```
avg(last_15m):anomalies(sum:trace.servlet.request.errors{service:ocr-service,env:prod}.as_count()
  / clamp_min(sum:trace.servlet.request.hits{service:ocr-service,env:prod}.as_count(), 10),
  'agile', 3, direction='above', alert_window='last_15m', interval=60,
  count_default_zero='true', seasonality='weekly') >= 1
```

| Property | Value |
|---|---|
| Type | Anomaly on the 5xx ratio, above only, volume floor of 10 requests |
| Severity | Heads-up. **Pages nobody.** |
| Notifies | `@slack-anomaly-alerts` |
| Created | 2026-08-14 by Amal Madhavan |
| Current status | OK |

**What it means in plain English:** "This service is returning server errors at a rate that is unusual for it."

**What to do when it fires:**
1. `service:ocr-service status:error` in APM to see the failing resource and exception.
2. Since the numerator has been **flat zero for the monitor's entire life**, any firing is the first real signal it has ever produced — treat it as genuine.
3. Check the database first (`DataAccessException` → `500`) and AWS second (`SdkException` → `502`).

#### What is not monitored

| Gap | Consequence | Suggested monitor |
|---|---|---|
| **OOM kills / task restarts** | ~12/day, entirely undetected | `sum:container.memory.oom_events{service:ocr-service}` > 0, or an event monitor on `source:docker service:ocr-service oom` |
| **Container memory utilisation** | Permanently at 99 %+ | `avg:container.memory.usage{…} / avg:container.memory.limit{…} > 0.9` |
| **DLQ depth (both queues)** | A poison message is invisible forever | `aws.sqs.approximate_number_of_messages_visible{queuename:*ocr*dlq*} > 0` |
| **Queue backlog / oldest-message age** | Consumers stalled would be invisible | `aws.sqs.approximate_age_of_oldest_message{queuename:ocr-document-extraction-prod-01.fifo} > 300` |
| **Stuck requests** | The most likely real production failure | needs the `ocr.requests.by_status` gauge from [§13.7](#137-business-metrics) |
| **Stranded `PROCESSING` documents** | Permanent, silent, unrecoverable without intervention | needs `ocr.documents.oldest_non_terminal_age_seconds` |
| **`FAILED` document rate** | An OpenRouter outage would be invisible | needs `ocr.documents.terminal{status:FAILED}` |
| **LLM error rate** | `verification-service` has exactly this monitor (ID `114046182`) for the same provider; this service has nothing | mirror that monitor once LLM calls exist |
| **Log-based alerts** | Impossible — no logs reach Datadog | fix log shipping first |
| **Nobody is paged for anything** | Both monitors are Slack heads-up only; the catalog entry has `owner: null` | assign ownership and a PagerDuty route |

> 💡 **Worth stealing:** monitor `114046182`, `[P1] verification-service - Document QC (Claude/OpenRouter) call failing`, watches the error rate of `post_/api/v1/chat/completions` over 1 hour with a volume floor of 20 and pages PagerDuty. Its runbook names the known failure mode explicitly — *"OpenRouter credits / weekly key limit exhausted → HTTP 402 'requires more credits'"* — and lists rate limits, invalid keys and oversized requests as the other causes. **This service calls the same provider through the same gateway and has no equivalent monitor.** Clone it, changing the service tag, before the first tenant goes live.

### 13.11 What a normal Tuesday looks like

Pick any weekday. From midnight to midnight the request rate holds between 0.39 and 0.48 per second, dead flat. Roughly 34,500 health checks arrive, one per task every ten seconds, each answered in about a millisecond. Roughly 5,000 more requests arrive from the Datadog Agent asking for `/beacon-service/metrics`; all 5,000 get a 404 in about 0.2 ms. No `POST` arrives. No queue message is sent or received; the twenty document pollers and four completion pollers together perform about 103,000 empty receives and find nothing. The connection pool's housekeeper thread runs about 31,000 no-op statements against `ocr_db`. CPU sits at 1.85 % of one core. Memory sits at 99 % of the container limit, where it has sat since the task started.

Somewhere between four and thirty times during the day — twelve on a typical day — the kernel's OOM killer terminates a container. ECS notices within about 25 seconds, starts a replacement, the new JVM spends 1.3 seconds fetching secrets and 150 milliseconds fetching parameters, boots, registers with the load balancer, and the service reaches steady state again about 80 seconds after the kill. No alert fires. No log is searchable. The `GET /health` p99 records the event as a half-second blip, and that is the only trace of it in any dashboard.

### 13.12 What an incident looks like

Because nothing real has ever run, this is a projection based on the code — ❓ **Unverified**, but grounded in the mechanisms documented above.

**Scenario: OpenRouter starts returning HTTP 402 "requires more credits"** — the known failure mode called out in `verification-service`'s runbook.

| Time | What happens | What you would see |
|---|---|---|
| T+0 | The API key's weekly limit is exhausted. Every LLM call returns 402. | Nothing. No LLM metric exists. |
| T+0 to T+2 min | Each in-flight document throws, `handleFailure` runs, `retry_count` goes 0 → 1. **In production `max-retries` is 1, so every document goes straight to `FAILED`.** | `ERROR Document … permanently FAILED after 1 retries` — in a log nobody can query |
| T+2 min | Batches complete with `failed_count` equal to their document count. Kafka events fire saying everything failed. | Downstream sees `failed_count > 0` — **the first externally visible symptom, and it is on someone else's system** |
| T+5 min | The traffic-anomaly monitor does not fire (throughput is normal). The error-rate monitor does not fire (documents fail inside a consumer, not on an HTTP request, so `trace.servlet.request.errors` stays zero). | **No alert from this service, at all.** |
| T+? | Somebody downstream notices customers being asked to re-upload documents that were fine. | An escalation from a different team |
| Recovery | Top up credits or raise the key limit. Then **every `FAILED` document must be manually reset to `QUEUED` and re-published** — there is no automatic replay. See [§15.10](#1510-replay-failed-documents-after-a-provider-outage). |

**The lesson.** A total dependency outage on the critical path of this service currently produces **zero alerts from this service**. Detection depends entirely on a downstream team noticing bad data. The three fixes that change this — the `FAILED`-rate metric, an LLM error-rate monitor cloned from `verification-service`, and log shipping — are all in [§19](#19-known-issues-tech-debt--gotchas).

### 13.13 Performance & Metrics — code-defined limits

Added 2026-12-21. Every row comes from the code at `main` @ `3069688`. None of these values changed since the first edition.

| Item | Value | Source |
|---|---|---|
| LLM HTTP client timeouts | connect 10 s, read 90 s, write 30 s, call 140 s | `application.yaml:72-75` |
| LLM HTTP retries | `retry-attempts: 0`, `retry-on-connection-failure: true` | `application.yaml:80-81` |
| LLM connection pool | 20 idle connections, 1 min keep-alive | `application.yaml:77-78` |
| Default OkHttp profile (no client uses it) | 10 / 30 / 15 / 60 s, pool 50, 5 min keep-alive | `application.yaml:57-68` |
| Document consumers per task | prod 5, stg 3, dev 5 (base default), local 1 | `application*.yaml` `poller-count` |
| Completion consumers per task | 1 in every profile | `application*.yaml` `poller-count` |
| Document processing attempts | prod 1 (no retry), base 2, local 1 | `application-prod.yaml:43`, `application.yaml:94`, `application-local.yaml:23` |
| SQS publish attempts | 2 (document and completion) | `OcrRequestService.java:77`, `OcrRequestCompletionService.java:54` |
| Optimistic-lock retries | 3 | `OcrRequestCompletionService.java:25` |
| Prompt cache | In-process `ConcurrentHashMap`, no TTL, at most 15 keys (one per `DocumentType`) | `PromptTemplateEngine.java:24` |
| LLM request | `max-tokens` 4096, `temperature` 0.1, JSON-object response | `application.yaml:51-52` |
| JVM heap | prod `-Xms2g -Xmx3g`, G1, `MaxGCPauseMillis=100`. stg `-Xms1g -Xmx1536m` | `docker/Dockerfile-prod:40`, `docker/Dockerfile-stg:40` |
| Not set in the app | HikariCP pool size (Spring Boot default), Tomcat threads, S3 and SQS SDK timeouts, rate limits | all `application*.yaml`, `S3Config.java`, `SqsConfig.java` |
| Custom metrics | None: no Micrometer `MeterRegistry` and no StatsD in `src/`. Telemetry comes from dd-java-agent 1.56.1 (runtime metrics and profiling on) | `docker/Dockerfile-prod` |
| Monitors, dashboards, SLOs, load tests | None defined in the repo | `git ls-files` |

**Not found in repo (fill in by hand):** QPS and throughput, p50/p95/p99 latency, error rate, SLA or SLO, capacity and load-test results, ECS desired task count and task size, SQS queue attributes (visibility timeout, delay, `maxReceiveCount`), and the SQS consumer batch size (set in java-commons `SqsClientConfig.defaultConfig()`).

---

## 14. Failure modes & resilience

#### What's happening (plain English)

This section is the list of ways the service can break, what each one looks like from the outside, and whether it fixes itself.

The general shape of the design is: **the database is the truth, the queue is the engine, and recovery is either "the queue tries again" or "the caller asks again."** There is no timer, no sweeper, no self-repair job. Anything that falls outside those two mechanisms needs a human.

#### Failure scenario table

| # | What fails | Blast radius | How it manifests to the user | How you detect it | Mitigation | Auto? |
|---|---|---|---|---|---|---|
| 1 | **Container OOM-killed** (happening now, ~12/day) | One of four tasks, ~80 s | Nothing today. With traffic: every in-flight document stranded in `PROCESSING` forever | ECS/Docker events; `GET /health` p99 spike. **No alert exists.** | ECS replaces the task | ⚠️ Task yes, stranded documents **no** |
| 2 | **PostgreSQL unreachable** | Total | `POST` → `500 Database Error`; GETs → `500`; consumers throw and redeliver | APM `postgresql.query` errors; `/actuator/health` (not `/health`) | None built in. Messages redeliver until `maxReceiveCount`, then DLQ | ⚠️ Partial |
| 3 | **PostgreSQL failover** | Seconds to a minute | A burst of `500`s | Same | HikariCP re-establishes connections | ✅ |
| 4 | **SQS publish fails after DB commit** | One batch | Caller gets `202`; documents never processed | `ERROR SQS publish exhausted retries for request: …` — in an unshippable log | Caller re-sends the same `request_id` ([10.3](#103-flow-2b-duplicate-request--self-healing-republish)) | ⚠️ Only if the caller retries |
| 5 | **Completion SQS publish fails** | One batch | Batch is `PROCESSED` in the DB; downstream never told | `ERROR SQS completion publish exhausted retries…` | Manual: re-publish the completion message ([§15.9](#159-manually-re-fire-a-completion-event)) | ❌ |
| 6 | **Completion guard drops the event** ([§19.2](#192-the-completion-guard-can-silently-drop-an-event-forever)) | One batch | Same as 5, but with no error log — only a `WARN` | `WARN Request … not in PROCESSED status … skipping` | Manual | ❌ |
| 7 | **S3 object missing / wrong key** | One document | `FAILED` with an S3 error in `error_message` | `failed_count > 0` in the completion event | Caller fixes the key and submits a **new** `request_id` | ❌ |
| 8 | **S3 unreachable / IAM revoked** | Every document | All documents `FAILED` | Same | Fix IAM, then replay ([§15.10](#1510-replay-failed-documents-after-a-provider-outage)) | ❌ |
| 9 | **OpenRouter down / 402 credits / 429 rate limit** | Every document | All `FAILED` (prod `max-retries: 1` → no retry at all) | Downstream sees `failed_count`. **No alert from this service.** | Restore the provider, then replay | ❌ |
| 10 | **OpenRouter slow** (> 140 s call timeout) | Per document | Timeout → `FAILED` | Same | Raise `clients.okhttp.client-config-map.llm.timeout.call-timeout-seconds` | ❌ |
| 11 | **Model returns malformed JSON** | One document | `FAILED`; the full raw output is logged at `ERROR` | Clustered parse failures on one document type | Usually `max_tokens` truncation — raise `llm.max-tokens` ([§10.5](#105-flow-3-document-processing-the-core-pipeline)) | ❌ |
| 12 | **Model returns an unexpected verdict** | One document | Silently marked `COMPLETED`/`ACCEPT`, possibly with `{}` fields ([§7.6](#76-enum-reference)) | Only by inspecting rows: `COMPLETED` with `extracted_fields = '{}'` | Code fix — reject unknown verdicts | ❌ |
| 13 | **Kafka unreachable** | Every completion event | Downstream not told | Consumer throws → redelivery → DLQ | Restore Kafka; DLQ replay | ⚠️ Redelivery yes, DLQ replay manual |
| 14 | **Tenant row missing / `event_name` misspelled** | That tenant's events | Batches complete; no events ever | `WARN No tenant config or event_name…` | Fix the row. **Past events are lost.** | ❌ |
| 15 | **Poison message on the document queue** | One document | Redelivered until `maxReceiveCount`, then DLQ | **Nothing.** DLQ depth is unmonitored. | Inspect and replay the DLQ ([§15.11](#1511-drain-or-replay-a-dlq)) | ❌ |
| 16 | **Deprecated `DocumentType` submitted** | One document | `PromptTemplateNotFoundException` → `FAILED` every time | `failed_count` | Caller must use an active type | ❌ |
| 17 | **`OCR_DEFAULT_PROVIDER` misconfigured** | Every document | Service starts healthy, then fails every document | `IllegalStateException: OCR provider not found` | Fix SSM, restart | ❌ |
| 18 | **Secrets Manager / SSM unreachable at boot** | Whole task | Task will not start; ECS loops | ECS events; unresolvable-placeholder errors | Restore AWS; ECS keeps retrying | ✅ once AWS returns |
| 19 | **Service token rotated without coordination** | Total | Every caller gets `401` | Callers complain | Coordinated cutover — there is no dual-token window | ❌ |
| 20 | **Thundering herd after a queue backlog** | Database + LLM | Slow processing, possible pool exhaustion | Backlog draining slowly | `poller-count` is the only throttle, and it needs a redeploy | ❌ |
| 21 | **Deploy of a broken image** | Rolling | `502`/`503` from the ALB during rollout | ECS deployment events; health checks failing | ECS keeps old tasks if new ones fail health checks; roll back ([§15.3](#153-roll-back)) | ⚠️ Partial |
| 22 | **Oversized document image** | One document + possibly the task | `OutOfMemoryError` — **not caught** ([§10.5](#105-flow-3-document-processing-the-core-pipeline)); document stranded in `PROCESSING`, task may die | OOM events | Add a size guard before fetching | ❌ |

#### Degradation behaviour

There is essentially none. The service has no partial-service mode:

- **No fallback provider.** If OpenRouter fails, extraction fails.
- **No cached or default results.**
- **No load shedding.** Requests are always accepted, regardless of backlog.
- **No bulkheads.** HTTP threads and consumer threads share one connection pool.
- **No circuit breaker.** Every document independently attempts a call to a provider already known to be failing.

The one genuine resilience property is that the **write path stays available during a total downstream outage**: `POST /process` only needs PostgreSQL and SQS, so batches keep being accepted and queued even while S3, OpenRouter and Kafka are all down. Work accumulates rather than being rejected — good for the caller, and a reason the backlog metrics in [§13.5](#135-async--sqs-profile) matter.

#### Bulkheads and blast-radius limits that do exist

| Mechanism | What it limits |
|---|---|
| One SQS message per document | A poison document cannot block its siblings — except that FIFO ordering *within a message group* means a document stuck at the head of its batch does delay the rest of that batch |
| `retry_count` / `max-retries` | A permanently failing document cannot loop forever |
| `poller-count` | Caps concurrent LLM calls at 5 per task, 20 fleet-wide — an implicit rate limit on spend |
| `call-timeout-seconds: 140` | Caps how long the LLM call can hold a consumer thread. S3 `GetObject` and JDBC have no timeout set in the app, so they are not capped (§12.10) |
| Optimistic locking + 3 retries | Bounds contention on the parent row |
| Four tasks | One task dying removes 25 % of capacity, not all of it |

> ⚠️ **Gotcha — FIFO message groups turn a stuck document into a stuck batch.** Because `MessageGroupId = requestId`, SQS will not deliver the next message in a batch until the current one is resolved or its visibility timeout expires. A document that takes the full 140-second timeout delays every later document in the same batch. For a ten-document batch of slow documents, worst-case completion is ~23 minutes. **Different batches are unaffected** — that is the point of grouping by `requestId` rather than using a single group.

> 💡 **Why the write path survives a total downstream outage.** `POST /process` deliberately touches only PostgreSQL and SQS. It does not validate the S3 object, does not warm the LLM, does not check Kafka. Every one of those omissions is a validation gap ([§12.3](#123-validation)) *and* a resilience property: the caller's onboarding flow is never blocked by a third party being down. The work simply queues up.

---

## 15. Operations & runbook

Written to be usable at 3 a.m. Every command is complete and copy-pasteable. Substitute the placeholders in angle brackets.

### 15.0 Environment cheat sheet

| | Production | Stage |
|---|---|---|
| AWS account | `383313560245` | `878097483768` |
| Region | `eu-west-2` (London) | `ap-south-1` (Mumbai) |
| AWS CLI profile | `vance-prod` | `vance-stage` |
| ECS cluster | `vance-core-prod-london-01-backend-cluster` | `vance-core-stage-mumbai-01-backend-cluster` |
| ECS service | `vance-core-prod-london-01-ocr-service-svc` | `vance-core-stage-mumbai-01-ocr-service-svc` |
| ECR repository | `383313560245.dkr.ecr.eu-west-2.amazonaws.com/vance-core/prod/london/01/ocr-service` | `878097483768.dkr.ecr.ap-south-1.amazonaws.com/vance-core/stage/mumbai/01/ocr-service` |
| Deploy branch | `main` | `sandbox` |
| Spring profile | `prod` | `stg` |
| ALB target group | `tg-01-ocr` | ❓ Unverified |
| Database | `vance-core-prod-london-01-common-pg-db-writer.internal.genorim.xyz:5432/ocr_db` (user `ocr_service`) | ❓ Unverified |
| Document queue | `ocr-document-extraction-prod-01.fifo` | ❓ Unverified |
| Completion queue | `ocr-completion-consumer-prod-01` | ❓ Unverified |
| SSM config path | value of `AWS_CONFIGS_PATH` (no default) | `/vance-core/stage/mumbai/01/service/configs/ocr-service` |
| Secrets Manager | value of `AWS_SECRETS_MANAGER_NAME` (no default) | `vance-core/stage/mumbai/01/service/secrets/ocr-service` |
| Desired tasks | 4 | ❓ Unverified |
| JVM heap flags | `-Xms2g -Xmx3g` | `-Xms1g -Xmx1536m` |
| SSO portal | https://d-9c6744377a.awsapps.com/start/#/?tab=accounts | same |

### 15.1 Deploy

#### What's happening (plain English)

Merging to a branch builds a container image, pushes it, and tells ECS to swap the running copies for new ones. There is no manual approval on stage; production has a GitHub environment gate.

#### How it works in code

```mermaid
flowchart LR
    A["merge to sandbox"] --> B["GitHub Actions ocr-stage.yml<br/>runs-on self-hosted, aws"]
    A2["merge to main"] --> B2["GitHub Actions ocr-prod.yml<br/>environment: prod"]
    B --> C["OIDC assume role<br/>arn:aws:iam::878097483768:role/github-actions-role"]
    B2 --> C2["OIDC assume role<br/>arn:aws:iam::383313560245:role/github-actions-role"]
    C --> D["gradlew clean build -x test"]
    C2 --> D
    D --> E["docker build -f docker/Dockerfile-{stg|prod}<br/>--build-arg PROFILE={stg|prod}"]
    E --> F["push :SHA and :latest to ECR"]
    F --> G["aws ecs update-service --force-new-deployment"]
    G --> H["ECS rolling replacement, ALB health checks"]
```

**Diagram caption:** note `-x test` — **tests are skipped in both pipelines** ([§18](#18-testing)). Note also that the image is tagged with the commit SHA *and* `:latest`, but the ECS task definition references `:latest`, which is what makes `--force-new-deployment` work and what makes rollback awkward ([§15.3](#153-roll-back)).

**To deploy to stage:** merge to `sandbox`, or trigger `Deploy ocr-service to stage` manually via `workflow_dispatch` (it requires a `triggered_by_user` input).

**To deploy to production:** merge to `main`, or trigger `Deploy ocr-service to prod` manually. The job declares `environment: prod`, so any protection rules on that GitHub environment apply.

**Watch it:**
```bash
aws ecs describe-services \
  --profile vance-prod --region eu-west-2 \
  --cluster vance-core-prod-london-01-backend-cluster \
  --services vance-core-prod-london-01-ocr-service-svc \
  --query 'services[0].{desired:desiredCount,running:runningCount,pending:pendingCount,deployments:deployments[].{status:status,taskDef:taskDefinition,running:runningCount}}'
```
Done when the Datadog event stream shows `(service …-ocr-service-svc) has reached a steady state.`

**Release cadence:** ad hoc, on merge. No schedule, no release train, no change freeze encoded anywhere.

> ⚠️ **Gotcha — a schema change must be applied by hand *before* the deploy.** There is no migration tool ([§7.10](#710-migrations-how-to-change-this-schema-safely)). The pipeline will happily ship code that references a column that does not exist.

### 15.2 Health checks

| Check | Endpoint | What it proves |
|---|---|---|
| ALB | `GET /ocr-service/health` | The JVM is answering HTTP. **Nothing else.** |
| Deeper | `GET /ocr-service/actuator/health` | Adds the Spring `DataSource` indicator, so it does reflect database reachability |

```bash
curl -s https://<host>/ocr-service/health          # → Welcome to vance ocr-service
curl -s https://<host>/ocr-service/actuator/health # → {"status":"UP"} (or DOWN with details)
```

> ⚠️ **A green health check does not mean the service works.** It stays green with a broken LLM key, an unreachable S3 bucket, dead consumers or a misconfigured provider name. See [§8.1](#81-get-ocr-servicehealth).

### 15.3 Roll back

Because the ECS task definition points at the `:latest` tag, you cannot roll back by re-pointing the task definition alone. Two options:

**Option A — revert and redeploy (preferred, ~5 minutes).**
```bash
git revert <bad-merge-sha>
git push origin main     # triggers ocr-prod.yml
```

**Option B — re-tag a known-good image as `:latest` and force a deployment (faster, ~2 minutes).**
```bash
export PROFILE=vance-prod REGION=eu-west-2
export REPO=383313560245.dkr.ecr.eu-west-2.amazonaws.com/vance-core/prod/london/01/ocr-service
export GOOD_SHA=<known-good-commit-sha>

aws ecr batch-get-image --profile $PROFILE --region $REGION \
  --repository-name vance-core/prod/london/01/ocr-service \
  --image-ids imageTag=$GOOD_SHA --query 'images[0].imageManifest' --output text > /tmp/manifest.json

aws ecr put-image --profile $PROFILE --region $REGION \
  --repository-name vance-core/prod/london/01/ocr-service \
  --image-tag latest --image-manifest "$(cat /tmp/manifest.json)"

aws ecs update-service --profile $PROFILE --region $REGION \
  --cluster vance-core-prod-london-01-backend-cluster \
  --service vance-core-prod-london-01-ocr-service-svc --force-new-deployment
```

> ⚠️ **Gotcha — rolling back code does not roll back the database.** If the bad release came with a schema change, reverting the code may leave the schema ahead of it. That is why [§7.10](#710-migrations-how-to-change-this-schema-safely) insists on additive-only changes: an additive schema is always compatible with the previous code.

### 15.4 Scale

```bash
aws ecs update-service --profile vance-prod --region eu-west-2 \
  --cluster vance-core-prod-london-01-backend-cluster \
  --service vance-core-prod-london-01-ocr-service-svc \
  --desired-count 8
```

Bear in mind what scaling out actually multiplies:

| Resource | Effect of going from 4 to 8 tasks |
|---|---|
| Document consumers | 20 → 40 concurrent LLM calls |
| Completion consumers | 4 → 8 |
| Database connections | doubles (each task has its own Hikari pool) |
| LLM spend rate | **doubles** |
| Memory footprint | doubles — and each task is already at its limit |

**To change per-task concurrency instead**, edit `queues.ocr-document-processing.poller-count` in `application-prod.yaml` and redeploy. There is no way to change it at runtime.

> ⚠️ **Do not scale out to fix a backlog before checking the LLM.** Doubling consumers against a rate-limited or credit-exhausted OpenRouter key just doubles the failure rate, and with `max-retries: 1` in production each failure is terminal.

### 15.5 Drain / stop processing (the only kill switch)

There is **no runtime kill switch.** The nearest thing:

1. Set `queues.ocr-document-processing.polling-enabled: false` in `application-prod.yaml`, merge to `main`, wait for the deploy. Messages accumulate in the queue; nothing is lost.
2. Or scale the service to zero — but this also stops the write API, so callers get errors instead of queueing work:
   ```bash
   aws ecs update-service --profile vance-prod --region eu-west-2 \
     --cluster vance-core-prod-london-01-backend-cluster \
     --service vance-core-prod-london-01-ocr-service-svc --desired-count 0
   ```

**Preferred during an LLM incident:** option 1. It stops burning the retry budget while keeping the API up so callers can continue to submit work that will be processed once the provider recovers.

> 🔥 See [§19.4](#194-no-circuit-breaker-and-no-provider-fallback) — the absence of a runtime kill switch is a real operational gap, and the fix (a config-driven `processing-enabled` flag checked in `processDocument`) is small.

### 15.6 Onboard a new tenant

**No deploy required.**

```sql
INSERT INTO tenant_configs (id, tenant_name, tenant_config, created_at, updated_at)
VALUES (gen_random_uuid(), 'new-service-name',
        '{"event_name": "ocr_request.completed"}'::jsonb, now(), now());
```

Then verify:
```sql
SELECT tenant_name, tenant_config FROM tenant_configs WHERE tenant_name = 'new-service-name';
```

**Checklist before telling the tenant they are live:**
1. The row exists and `tenant_name` **exactly** matches the `X-Tenant-Name` they will send — no trailing space, correct case.
2. The JSONB key is `event_name`, snake_case. `eventName` silently yields no events ([§7.4](#74-schema-tenant_configs)).
3. They have the service token.
4. Their S3 bucket is readable by the ECS task role.
5. Their Kafka consumer subscribes to the topic and filters on that `event_name`, and is **idempotent on `request_id`** ([§9.2](#92-completion-notification-queue)).
6. Smoke-test with one document end to end ([§15.7](#157-smoke-test-the-full-pipeline)).

### 15.7 Smoke-test the full pipeline

```bash
export HOST=https://<host>
export TOKEN=<service token>
export TENANT=app-server
export RID=$(uuidgen)

# 1. Submit
curl -i -X POST "$HOST/ocr-service/api/v1/ocr/process" \
  -H 'Content-Type: application/json' \
  -H "X-Service-Token: $TOKEN" -H "X-Tenant-Name: $TENANT" \
  -d "{\"request_id\":\"$RID\",\"group_id\":\"smoke-$RID\",\"user_id\":\"smoke-test\",
       \"bucket_name\":\"<bucket>\",
       \"documents\":[{\"document_type\":\"PASSPORT_FRONT\",\"s3_url\":\"<key>\"}]}"
# expect 202 with "status":"ACCEPTED"

# 2. Poll (documents typically settle within a minute)
curl -s "$HOST/ocr-service/api/v1/ocr/requests/$RID/documents" \
  -H "X-Service-Token: $TOKEN" | jq '{status, processed_documents,
        docs: [.documents[] | {status, validation_result, document_type_detected}]}'
# expect status "PROCESSED" and each document COMPLETED or REJECTED

# 3. Idempotency
curl -i -X POST "$HOST/ocr-service/api/v1/ocr/process" -H 'Content-Type: application/json' \
  -H "X-Service-Token: $TOKEN" -H "X-Tenant-Name: $TENANT" -d "{\"request_id\":\"$RID\", ...same body...}"
# expect 200 with "status":"EXISTS"

# 4. Group query
curl -s "$HOST/ocr-service/api/v1/ocr/groups/smoke-$RID/documents" \
  -H "X-Service-Token: $TOKEN" | jq '.requests | length'
# expect 1

# 5. Confirm the Kafka event fired — check the consumer, or:
#    SELECT status, completed_at FROM ocr_requests WHERE request_id = '<RID>';
```

### 15.8 Investigate a stuck request end to end

This is the single most useful runbook entry. Work top to bottom.

**Step 1 — what does the parent say?**
```sql
SELECT request_id, status, total_documents, processed_documents,
       completed_at, version, created_at, updated_at, tenant_name, group_id
FROM ocr_requests WHERE request_id = '<request_id>';
```

| What you see | What it means | Go to |
|---|---|---|
| No row | The batch was never created. The caller's `POST` failed, or they used a different `request_id`. | — |
| `PENDING`, `processed_documents = 0` | Nothing has been processed. Likely a failed SQS publish. | Step 2 |
| `PROCESSING`, `processed < total` | Some documents are stuck. | Step 2 |
| `PROCESSED`, `completed_at` set | The batch is done. If downstream disagrees, the completion event was lost. | Step 5 |

**Step 2 — what do the documents say?**
```sql
SELECT id, document_type, status, validation_result, retry_count,
       processing_started_at, processing_completed_at, created_at,
       left(coalesce(error_message,''), 200) AS err
FROM ocr_documents WHERE request_id = '<request_id>' ORDER BY created_at;
```

| Row pattern | Diagnosis | Fix |
|---|---|---|
| `QUEUED`, `retry_count = 0`, `created_at` more than a few minutes ago | **Stranded** — the SQS publish failed | Step 3 |
| `QUEUED`, `retry_count > 0` | Mid-retry; wait a visibility timeout | — |
| **`PROCESSING`, `processing_started_at` more than ~5 minutes ago** | **Stranded by a task death** ([§10.5](#105-flow-3-document-processing-the-core-pipeline)) | Step 4 |
| `FAILED` with a transient-looking `error_message` | A downstream outage burned the retry budget | [§15.10](#1510-replay-failed-documents-after-a-provider-outage) |
| All terminal but the parent is not `PROCESSED` | The rollup was interrupted | Step 6 |

**Step 3 — repair stranded `QUEUED` documents.**
The clean fix is to ask the caller to re-send the identical request; the duplicate path republishes them automatically ([§10.3](#103-flow-2b-duplicate-request--self-healing-republish)). If you must do it yourself:
```bash
aws sqs send-message --profile vance-prod --region eu-west-2 \
  --queue-url <document queue url> \
  --message-group-id '<request_id>' \
  --message-deduplication-id '<document_id>' \
  --message-body '{"document_id":"<document_id>","request_id":"<request_id>","user_id":"<user_id>","bucket_name":"<bucket>","document_type":"PASSPORT_FRONT","s3_url":"<key>","reference_id":null,"document_reference_type":null}'
```
The consumer only reads `document_id`, so the other fields need only be well-formed.

**Step 4 — repair documents stranded in `PROCESSING`.**
First confirm nothing is actually working on it — check whether a task died around `processing_started_at`. Then:
```sql
UPDATE ocr_documents
   SET status = 'QUEUED', processing_started_at = NULL, updated_at = now()
 WHERE id = '<document_id>' AND status = 'PROCESSING';
```
Then re-publish as in step 3. **Do not skip the `AND status = 'PROCESSING'` guard.**

**Step 5 — the batch is `PROCESSED` but downstream never heard.** → [§15.9](#159-manually-re-fire-a-completion-event)

**Step 6 — the parent counter is stale.** The counter is a pure recount, so it is safe to correct directly:
```sql
UPDATE ocr_requests r
   SET processed_documents = (SELECT count(*) FROM ocr_documents d
                               WHERE d.request_id = r.request_id
                                 AND d.status IN ('COMPLETED','REJECTED','FAILED')),
       status = CASE WHEN (SELECT count(*) FROM ocr_documents d
                            WHERE d.request_id = r.request_id
                              AND d.status IN ('COMPLETED','REJECTED','FAILED')) >= r.total_documents
                     THEN 'PROCESSED' ELSE r.status END,
       completed_at = CASE WHEN (SELECT count(*) FROM ocr_documents d
                                  WHERE d.request_id = r.request_id
                                    AND d.status IN ('COMPLETED','REJECTED','FAILED')) >= r.total_documents
                                AND r.completed_at IS NULL
                           THEN now() ELSE r.completed_at END,
       updated_at = now()
 WHERE r.request_id = '<request_id>';
```
Then fire the completion event manually ([§15.9](#159-manually-re-fire-a-completion-event)).

### 15.9 Manually re-fire a completion event

Only works if the batch is already `PROCESSED` — the consumer's guard will otherwise drop the message silently.

```sql
-- confirm first
SELECT status FROM ocr_requests WHERE request_id = '<request_id>';   -- must be PROCESSED
```
```bash
aws sqs send-message --profile vance-prod --region eu-west-2 \
  --queue-url <completion queue url> \
  --message-body '{"request_id":"<request_id>"}'
```
Expect `INFO Published completion event for request: …, tenant: …, event: …` in the task logs, and the event downstream.

> ⚠️ Downstream will receive the event **again** if it already got one. This is safe only because consumers are required to be idempotent on `request_id` ([§9.2](#92-completion-notification-queue)) — confirm that with the consuming team before doing this in bulk.

### 15.10 Replay `FAILED` documents after a provider outage

**Only for documents that failed transiently.** A document that failed because its S3 key is wrong will fail identically on replay.

```sql
-- 1. Scope it. Read before you write.
SELECT id, request_id, document_type, retry_count, left(error_message, 120) AS err
FROM ocr_documents
WHERE status = 'FAILED'
  AND processing_completed_at BETWEEN '<outage start>' AND '<outage end>'
ORDER BY processing_completed_at;

-- 2. Reset. Keep the WHERE clause identical to step 1.
UPDATE ocr_documents
   SET status = 'QUEUED', retry_count = 0, error_message = NULL,
       processing_started_at = NULL, processing_completed_at = NULL, updated_at = now()
 WHERE status = 'FAILED'
   AND processing_completed_at BETWEEN '<outage start>' AND '<outage end>';

-- 3. Reset the affected parents so completion fires again.
UPDATE ocr_requests r
   SET status = 'PROCESSING', completed_at = NULL,
       processed_documents = (SELECT count(*) FROM ocr_documents d
                               WHERE d.request_id = r.request_id
                                 AND d.status IN ('COMPLETED','REJECTED','FAILED')),
       updated_at = now()
 WHERE r.request_id IN (SELECT DISTINCT request_id FROM ocr_documents
                         WHERE status = 'QUEUED' AND retry_count = 0
                           AND updated_at > now() - interval '5 minutes');
```

4. Re-publish each document to the queue as in [§15.8](#158-investigate-a-stuck-request-end-to-end) step 3, **or** simply ask the caller to re-send each affected `request_id` — the duplicate path will republish every `QUEUED` document automatically, which is far less error-prone.

> ⚠️ Step 3 must run *after* step 2 and must move the parent out of `PROCESSED`, otherwise the rollup will not fire a fresh completion event when the replayed documents finish.

### 15.11 Drain or replay a DLQ

Nothing consumes either DLQ and nothing alerts on their depth ([§13.10](#1310-monitors-and-alerts)). Check them by hand during any incident.

```bash
# depth
aws sqs get-queue-attributes --profile vance-prod --region eu-west-2 \
  --queue-url <dlq url> --attribute-names ApproximateNumberOfMessages

# peek without consuming (visibility timeout 0)
aws sqs receive-message --profile vance-prod --region eu-west-2 \
  --queue-url <dlq url> --max-number-of-messages 10 --visibility-timeout 0

# replay everything back to the source queue (AWS-native redrive)
aws sqs start-message-move-task --profile vance-prod --region eu-west-2 \
  --source-arn <dlq arn> --destination-arn <source queue arn>
```

Before replaying, understand **why** the messages are there. A poison message replayed unchanged will simply return to the DLQ. Read the message body, find the document, and check its `error_message`.

### 15.12 Useful queries

**Datadog — infrastructure and traffic**
```
# OOM kills (the thing nobody is watching)
source:docker service:ocr-service oom                                   [Events]

# memory headroom
avg:container.memory.usage{service:ocr-service} / avg:container.memory.limit{service:ocr-service} * 100

# restart proxy: distinct JVMs per day
service:ocr-service        CARDINALITY(@runtime-id) group_by interval 1d   [APM]

# GC-pause proxy
p99:trace.servlet.request{service:ocr-service,env:prod,resource_name:get_/health}

# queue health
avg:aws.sqs.approximate_number_of_messages_visible{queuename:ocr-document-extraction-prod-01.fifo}
max:aws.sqs.approximate_age_of_oldest_message{queuename:ocr-document-extraction-prod-01.fifo}
avg:aws.sqs.approximate_number_of_messages_visible{queuename:ocr-document-extraction-prod-01-dlq.fifo}
avg:aws.sqs.approximate_number_of_messages_visible{queuename:ocr-completion-consumer-prod-01-dlq}

# errors
service:ocr-service status:error                                        [APM]
```

**Logs** — ⚠️ **not available in Datadog** ([§13.9](#139-logs)). Use the ECS/CloudWatch stream for the task:
```bash
aws ecs list-tasks --profile vance-prod --region eu-west-2 \
  --cluster vance-core-prod-london-01-backend-cluster \
  --service-name vance-core-prod-london-01-ocr-service-svc
# then read that task's configured log stream
```

**Database**
```sql
-- state of the world
SELECT status, count(*) FROM ocr_requests GROUP BY status;
SELECT status, count(*) FROM ocr_documents GROUP BY status;

-- stuck batches (the alert that should exist)
SELECT request_id, status, processed_documents, total_documents, created_at
FROM ocr_requests
WHERE status <> 'PROCESSED' AND created_at < now() - interval '15 minutes'
ORDER BY created_at;

-- stranded PROCESSING documents (the most dangerous state)
SELECT id, request_id, document_type, processing_started_at
FROM ocr_documents
WHERE status = 'PROCESSING' AND processing_started_at < now() - interval '10 minutes'
ORDER BY processing_started_at;

-- stranded QUEUED documents (failed SQS publish)
SELECT id, request_id, document_type, created_at
FROM ocr_documents
WHERE status = 'QUEUED' AND retry_count = 0 AND created_at < now() - interval '10 minutes'
ORDER BY created_at;

-- failure breakdown
SELECT left(error_message, 80) AS err, count(*)
FROM ocr_documents WHERE status = 'FAILED'
GROUP BY 1 ORDER BY 2 DESC LIMIT 20;

-- accept/reject calibration (the missing quality metric, computed by hand)
SELECT document_type, validation_result, count(*),
       round(avg(overall_extraction_confidence), 3) AS avg_conf
FROM ocr_documents WHERE status IN ('COMPLETED','REJECTED')
GROUP BY 1, 2 ORDER BY 1, 2;

-- wrong-document uploads
SELECT document_type, document_type_detected, count(*)
FROM ocr_documents WHERE document_type_detected IS NOT NULL
GROUP BY 1, 2 ORDER BY 3 DESC;

-- tenants
SELECT tenant_name, tenant_config FROM tenant_configs ORDER BY tenant_name;
```

### 15.13 Alert-by-alert response guide

| Alert | Plain-English meaning | First three actions |
|---|---|---|
| `[prod] ocr-service traffic anomaly` | Fewer requests than usual for this time of week. **Today this means health checks stopped, i.e. tasks are down or deregistered.** | 1. `describe-services` — desired vs running. 2. ALB target group `tg-01-ocr` health. 3. Datadog events for a burst of `oom`/`die`. |
| `[prod] ocr-service error-rate anomaly` | Server errors at an unusual rate. **The numerator has been zero for the monitor's entire life, so any firing is real.** | 1. APM `service:ocr-service status:error` — read `error.type`/`error.message`. 2. Database reachable? (`DataAccessException` → 500). 3. AWS reachable? (`SdkException` → 502). |
| *(should exist)* DLQ depth > 0 | A message failed repeatedly and was parked. | 1. Peek the DLQ ([§15.11](#1511-drain-or-replay-a-dlq)). 2. Find the document, read `error_message`. 3. Fix the cause, then redrive. |
| *(should exist)* Container memory > 90 % | The task is about to be OOM-killed. | 1. Confirm `-Xms`/`-Xmx` against the container limit. 2. Apply [§19.1](#191-the-jvm-heap-settings-guarantee-oom-kills). 3. Check for stranded `PROCESSING` documents afterwards. |
| *(should exist)* Stuck requests > 15 min | Batches are not completing. | 1. The stuck-batch SQL in [§15.12](#1512-useful-queries). 2. [§15.8](#158-investigate-a-stuck-request-end-to-end). 3. Check queue backlog and DLQ. |
| *(should exist)* LLM error rate > 25 % | OpenRouter is failing — most likely credits exhausted (402) or rate limited (429). | 1. OpenRouter credit balance and weekly key limit. 2. Disable polling ([§15.5](#155-drain--stop-processing-the-only-kill-switch)) to stop burning the retry budget. 3. After recovery, replay ([§15.10](#1510-replay-failed-documents-after-a-provider-outage)). |

---

## 16. Security, privacy & compliance

### 16.1 Authentication model

Covered in [§10.11](#1011-flow-9-authentication-and-correlation) and [§12.1](#121-authentication). One static shared secret in `X-Service-Token`, checked by a servlet filter, sourced from AWS Secrets Manager. Fails closed if the secret does not resolve.

### 16.2 Authorisation and its limits

#### What's happening (plain English)

There is one key, and it opens every door. Anyone holding the service token can submit work as any registered tenant and — more importantly — **read the extracted contents of any document belonging to any tenant and any customer.** There is no per-caller restriction on reads at all.

#### How it works in code

| Check | Where | Applies to |
|---|---|---|
| Token valid | `ApiTokenAuthFilter` | All `/api/v1/**` |
| Tenant registered | `TenantConfigService.validateTenantExists()` in `OcrController` | `POST /process` only |
| **Tenant owns this data** | **nowhere** | — |
| **User owns this data** | **nowhere** | — |

`OcrQueryService.getDocumentsByRequestId()` and `getDocumentsByGroupId()` take no tenant argument and apply no tenant predicate. `tenant_name` is returned in the response but never compared to the caller.

#### Why it's built this way

There is currently one caller and one token, so the distinction has no practical consequence. It is a design that does not survive a second tenant.

> 🔥 **Incident risk:** the moment a second tenant is onboarded, the GET endpoints become a cross-tenant data-exposure path for KYC documents — passport numbers, Aadhaar numbers, addresses, dates of birth. **Do not onboard a second tenant without first requiring `X-Tenant-Name` on the GETs and filtering by it.** The change is small: add the header to `OcrQueryController`, pass it into `OcrQueryService`, and add `AND tenant_name = ?` to both lookups, returning `404` rather than `403` so the existence of another tenant's data is not disclosed.

### 16.3 Secrets management

| Secret | Stored in | Config key | Consumed by | Rotation |
|---|---|---|---|---|
| Database password | AWS Secrets Manager | `sql-db.password` | Spring `DataSource` | Restart required |
| Database URL / username | AWS Secrets Manager | `sql-db.url`, `sql-db.username` | Spring `DataSource` | Restart required |
| OpenRouter API key | AWS Secrets Manager | `llm.api-key` | `OpenRouterVisionClient` `Authorization: Bearer` header | Restart required |
| Service token | AWS Secrets Manager | `ocr.service-token` | `ApiTokenAuthFilter` | Restart required; **hard cutover, no grace period** |
| GitHub Packages credentials | GitHub Actions secrets | `PACKAGES_USER`, `PACKAGES_TOKEN` | `build.gradle` repository block | CI only |

**Rules that must not be broken**

1. **Never log a secret.** `StartupConfigLogger` deliberately splits `logResolved` (prints the value) from `logMasked` (prints only `RESOLVED`). Anything sensitive must use `logMasked`.
2. **Never commit a secret.** The only credential in the repository is `local-dev-token` in `application-local.yaml` — a local-only placeholder that is never used outside the `local` profile.
3. **Never return a secret to a client.** The error handler's rule of generic client messages plus detailed server logs exists partly for this.
4. **Never put a secret in Parameter Store.** The dot-prefix convention ([§10.10](#1010-flow-8-startup-and-configuration-resolution)) is the boundary between the two stores; crossing it moves a secret into a store with different access controls.

> ⚠️ **Gotcha — the Datadog Agent's `env` and `configprops` exposure.** If someone ever sets `management.endpoints.web.exposure.include=*`, `/actuator/env` becomes an unauthenticated endpoint returning resolved configuration ([§8.5](#85-actuator)). Spring Boot masks keys matching `password`, `secret`, `key`, `token` by default — which covers `sql-db.password`, `llm.api-key` and `ocr.service-token` — but relying on that default is not a control. Pin the exposure list.

### 16.4 PII inventory

#### What's happening (plain English)

This service handles some of the most sensitive personal data the company holds. The extracted-fields column of a single document row can contain a passport number, a national identity number, a full name, a date of birth, a place of birth, a home address, a bank account number and a salary. It is all stored in plain text in a JSONB column.

#### The inventory

| Table | Column | PII content | Sensitivity |
|---|---|---|---|
| `ocr_documents` | **`extracted_fields`** | Everything the model read: name, DOB, gender, nationality, place of birth, address, passport number and MRZ, Aadhaar number, PAN number, driving-licence number, bank account number, sort code, IBAN, IFSC, employer, gross and net pay, loan and sale amounts, father's/mother's/spouse's names | **Highest.** Government identifiers and financial data |
| `ocr_documents` | `rejection_reasons` | Customer-facing text; **may quote document content** ("The Aadhaar number is obscured…") | Medium |
| `ocr_documents` | `quality_assessment` | No PII (booleans and a quality grade) | None |
| `ocr_documents` | `error_message` | Exception text; **could contain an S3 key that embeds a user identifier** | Low–medium |
| `ocr_documents` | `s3_url` | Object key, conventionally `<user_id>/<filename>` | Low (an indirect identifier) |
| `ocr_documents` | `user_id`, `reference_id` | Pseudonymous identifiers | Low |
| `ocr_requests` | `user_id`, `group_id`, `bucket_name` | Pseudonymous identifiers | Low |
| S3 (external) | the images themselves | The document photographs | **Highest** — but owned by the caller, not this service |
| Logs | log lines | Document IDs, request IDs, bucket names, S3 keys. **Not extracted field values** — no log line prints `extracted_fields`… | Low |
| Logs | **the LLM parse-failure line** | `OpenRouterOcrAdapter.java:42` logs `"Raw content: {}"` — **the model's entire response, including every extracted field value** | 🔥 **Highest** |
| Kafka event | payload | `user_id`, `tenant_name`, `group_id`, counts. **No extracted content** | Low |
| APM spans | attributes | No SQL parameter values are captured; no field values | Low |

> 🔥 **Incident risk — the parse-failure log line writes full PII to stdout.** When the model returns unparseable JSON, `OpenRouterOcrAdapter` logs the complete raw response at `ERROR`, which for a passport is the entire bio page in structured form. That reaches the container log driver and whatever it forwards to. **The fix is to truncate and redact:** log the length and the first 200 characters, or log at `DEBUG` with a redaction filter. This is the highest-priority security item in this document.

**Protection currently in place**

| Control | Status |
|---|---|
| Encryption in transit — caller → service | HTTPS at the ALB ❓ Unverified but standard |
| Encryption in transit — service → PostgreSQL | ❓ Unverified. The JDBC URL is built from Secrets Manager; whether it sets `sslmode=require` is not visible here |
| Encryption in transit — service → S3 / SQS / Secrets Manager / SSM | HTTPS, enforced by AWS SDK v2 defaults |
| Encryption in transit — service → OpenRouter | HTTPS (`https://openrouter.ai`) |
| Encryption at rest — PostgreSQL | ❓ Unverified. Presumed RDS/Aurora encryption at rest |
| Encryption at rest — S3 | Caller's bucket; not this service's control |
| **Column-level encryption of `extracted_fields`** | **None.** Plain-text JSONB. |
| Field-level masking in the API | None. GETs return everything. |
| Audit log of who read what | **None.** No access logging on the GET endpoints beyond a generic `Fetching documents for requestId: {}` line. |

### 16.5 Data retention and deletion

**There is no retention policy, no deletion path and no right-to-erasure implementation.**

| Obligation | Status |
|---|---|
| Retention limit | None. No TTL, no archival, no purge job ([§7.9](#79-data-volumes-growth-and-archival)). |
| Right to erasure (GDPR Art. 17) | **No endpoint, no job, no runbook.** A deletion request would require a manual `DELETE` against `ocr_documents` and `ocr_requests` by `user_id`. |
| Data minimisation | Weak — the service stores every field the model reads, whether or not the caller needs it |
| Purpose limitation | Reasonable — the data exists only to serve KYC document verification |

> 🔥 **Compliance risk:** an unbounded, unencrypted, unauditable store of passport and national-identity numbers with no deletion mechanism is a finding waiting to happen. **Before the first tenant goes live, agree with compliance: (a) a retention period, (b) a deletion mechanism keyed on `user_id`, and (c) whether `extracted_fields` needs column-level encryption.** All three are much cheaper to build now, against an empty table, than later.

### 16.6 Regulatory constraints

- The prompt states explicitly that the model is **not** performing forensic authentication (`system_prompt.txt:25`) and is calibrated for RFI-level review with a human analyst downstream (`:15`, `:127`). **This service must never be represented as a fraud or forgery check.**
- Rejection reasons are written to be shown to end customers (`system_prompt.txt:126`), which makes their wording a customer-communications surface as well as a technical one.
- Data crosses regions: the production deployment is in `eu-west-2` (London), the staging deployment in `ap-south-1` (Mumbai), and the LLM provider is a third party at an unspecified location. ❓ **Unverified — whether sending KYC document images to OpenRouter has a data-processing agreement and a documented sub-processor location. This must be confirmed with legal before production traffic.**

### 16.7 Rules a contributor must not break

1. **Never log `extracted_fields`, `rejection_reasons`, or a raw LLM response** without truncation and redaction. (The existing violation is in [§16.4](#164-pii-inventory).)
2. **Never return internal exception detail to a client.** Follow the pattern in `OcrExceptionHandler`: generic message out, full detail to the log.
3. **Never add an endpoint that reads document data without tenant scoping.** Fix [§16.2](#162-authorisation-and-its-limits) first.
4. **Never widen the auth-skip rule.** `uri.contains("/health") || uri.contains("/actuator")` is already looser than it should be ([§19.3](#193-authentication-bypass-check-uses-substring-matching)); do not add to it.
5. **Never put a secret in Parameter Store**, and never move one out of Secrets Manager.
6. **Never expose an actuator endpoint beyond `health` and `info`** without adding authentication.
7. **Never presign an S3 URL and hand it to the LLM provider.** The current design deliberately inlines the bytes so no third party holds a fetchable link to a customer's passport ([§10.5](#105-flow-3-document-processing-the-core-pipeline)).
8. **Never remove the `request_id` unique constraint.** It is load-bearing concurrency control ([§10.4](#104-flow-2c-concurrent-duplicate-race)).

---

## 17. Environments, config & deployment

### 17.1 Environments

| | `local` | `dev` | `stg` | `prod` |
|---|---|---|---|---|
| Database | `localhost:5432/ocr_db`, `postgres`/`postgres` | Secrets Manager | Secrets Manager | Secrets Manager |
| `show-sql` | `true` | off | off | off |
| Queues | LocalStack `http://localhost:4566/...` | SSM | SSM | SSM |
| Document `poller-count` | 1 | **5** (base default) | **3** | **5** |
| Completion `poller-count` | 1 | 1 | 1 | 1 |
| `polling-enabled` | `true` | `true` | `true` | `true` |
| `ocr.processing.max-retries` | **1** | 2 (base) | 2 (base) | **1** |
| Service token | `local-dev-token` (literal) | Secrets Manager | Secrets Manager | Secrets Manager |
| SSM path default | — | `/vance-core/dev/mumbai/01/service/configs/ocr-service` | `/vance-core/stage/mumbai/01/service/configs/ocr-service` | **none — `${AWS_CONFIGS_PATH}` required** |
| Secrets name default | — | `vance-core/dev/mumbai/01/service/secrets/ocr-service` | `vance-core/stage/mumbai/01/service/secrets/ocr-service` | **none — `${AWS_SECRETS_MANAGER_NAME}` required** |
| Region | — | ap-south-1 | ap-south-1 | eu-west-2 |
| JVM heap | default | — | `-Xms1g -Xmx1536m` | `-Xms2g -Xmx3g` |
| Deployed from | — | ❓ no workflow exists | `sandbox` | `main` |
| APM data present | no | **no** | **no** | yes |

> ⚠️ **Gotcha — `dev` has no deploy pipeline.** `application-dev.yaml` exists and references `/vance-core/dev/mumbai/01/...`, but there is no `.github/workflows/ocr-dev.yml`. Either the environment is deployed by another mechanism, or the profile is vestigial. ❓ Unverified.

> 🔥 **Neither `stg` nor `dev` has produced a single APM span in 30 days** (`aggregate_spans query:"service:ocr-service AND -env:prod"` → 0 buckets). Either the stage service is not running, or its Datadog agent is not configured. **You cannot currently validate a change in staging using telemetry** — which makes production the first place any behaviour is observed.

### 17.2 Full configuration reference

Every property, its source, and the blast radius of changing it.

| Property | Source | Prod value | Meaning | Blast radius of change |
|---|---|---|---|---|
| `server.port` | `application.yaml` | `8080` | HTTP port | Must match the task definition port mapping |
| `server.servlet.context-path` | `application.yaml` | `/ocr-service` | Prefix on every path | **Breaks every caller and the ALB health check** |
| `spring.jackson.property-naming-strategy` | `application.yaml` | `SNAKE_CASE` | JSON field naming | **Breaks the API and the SQS/Kafka message contracts** |
| `spring.jackson.mapper.accept-case-insensitive-enums` | `application.yaml` | `true` | `passport_front` ≡ `PASSPORT_FRONT` | Turning off rejects lower-case enum values |
| `spring.jpa.hibernate.ddl-auto` | `application.yaml` | `none` | No automatic DDL | Anything else risks Hibernate altering a shared production schema |
| `spring.jpa.open-in-view` | `application.yaml` | `false` | No session held open across the view | Turning on masks lazy-loading bugs and holds connections longer |
| `spring.datasource.url/username/password` | Secrets Manager | — | Database connection | Restart required |
| `queues.ocr-document-processing.polling-enabled` | profile YAML | `true` | Start the document consumers | **The only kill switch; needs a redeploy** |
| `queues.ocr-document-processing.consumer-url` / `producer-url` | SSM `.OCR_QUEUE_URL` | — | Document queue | Wrong value = silent no-op or lost messages |
| `queues.ocr-document-processing.poller-count` | profile YAML | **5** | Consumer threads per task | Directly scales LLM concurrency and spend; ×4 tasks |
| `queues.ocr-completion-notification.*` | SSM `.OCR_COMPLETION_QUEUE_URL` | poller-count 1 | Completion queue | Wrong value = no completion events |
| `aws.s3.region` | SSM `.AWS_REGION` | `eu-west-2` | S3 client region | Cross-region reads fail or become slow |
| `llm.host` | SSM `.OPENROUTER_HOST` | `https://openrouter.ai` | Gateway base URL | Pointing elsewhere changes the provider |
| `llm.api-key` | Secrets Manager `llm.api-key` | — | Bearer token | Invalid → every document fails |
| `llm.path-prefix` | `application.yaml` | `/api/v1/chat/completions` | Endpoint path | Provider-specific |
| `llm.model` | SSM `.OPENROUTER_MODEL` | ❓ Unverified | Model slug | **Changes extraction quality and cost. The single highest-leverage config value in the service.** |
| `llm.max-tokens` | `application.yaml` | `4096` | Response cap | Too low truncates JSON → parse failures ([§10.5](#105-flow-3-document-processing-the-core-pipeline)) |
| `llm.temperature` | `application.yaml` | `0.1` | Sampling randomness | Higher makes extraction non-deterministic |
| `clients.okhttp.default-config.timeout.*` | `application.yaml` | connect 10 s, read 30 s, write 15 s, call 60 s | Default HTTP profile | Unused today — only the `llm` profile is instantiated |
| `clients.okhttp.client-config-map.llm.timeout.call-timeout-seconds` | `application.yaml` | **140** | Total LLM call budget | Lower → more timeouts; higher → threads held longer |
| `clients.okhttp.client-config-map.llm.timeout.read-timeout-seconds` | `application.yaml` | 90 | Socket read | Same trade-off |
| `clients.okhttp.client-config-map.llm.retry.retry-attempts` | `application.yaml` | **0** | HTTP-level retries | Deliberately 0 ([§4](#4-where-this-service-sits-system-context)) |
| `clients.okhttp.client-config-map.llm.retry.retry-on-connection-failure` | `application.yaml` | `true` | Connection-level retry flag | May allow one retry on a failed connect (inferred). Confirm in java-commons `OkHttpClientFactory` |
| `clients.okhttp.client-config-map.llm.pool.*` | `application.yaml` | 20 idle, 1 min keep-alive | Connection pool | Minor |
| `events.producer.default-event-topic` | SSM `.EVENT_TOPIC` | ❓ Unverified | Kafka topic | Wrong = events go nowhere |
| `events.producer.producer-config.bootstrap-servers` | SSM `.KAFKA_BOOTSTRAP_SERVERS` | ❓ Unverified | Kafka brokers | Wrong = completion consumer throws → DLQ |
| `ocr.processing.default-provider` | SSM `.OCR_DEFAULT_PROVIDER` | `openrouter` | Which adapter to use | **Wrong value: service starts healthy, every document fails** |
| `ocr.processing.max-retries` | profile YAML | **1** | Total processing attempts | **1 means no retry at all** ([§10.5](#105-flow-3-document-processing-the-core-pipeline)) |
| `ocr.security.service-token` | Secrets Manager `ocr.service-token` | — | The shared API secret | **Rotation is a hard cutover — every caller gets 401 until updated** |

**Environment variables set in the Docker image** (`docker/Dockerfile-prod`)

| Variable | Value | Purpose |
|---|---|---|
| `profile` | build arg `PROFILE` (`prod`/`stg`) | Becomes `--spring.profiles.active` |
| `DD_SERVICE` | `ocr-service` | Datadog service tag |
| `DD_VERSION` | `latest` | Version tag — **always `latest`, so Datadog cannot distinguish releases** |
| `DD_AGENT_HOST` / `DD_TRACE_AGENT_PORT` / `DD_DOGSTATSD_PORT` | `localhost` / `8126` / `8125` | Agent endpoints |
| `DD_LOGS_INJECTION` | `true` | Injects trace IDs into MDC — **ineffective, see [§12.5](#125-logging-and-correlation)** |
| `DD_TRACE_ENABLED`, `DD_RUNTIME_METRICS_ENABLED` | `true` | Tracing and JVM metrics |
| `DD_PROFILING_*` | enabled (CPU, wall-clock, allocation, heap) | Continuous profiler |
| **`JAVA_TOOL_OPTIONS`** | `-Xms2g -Xmx3g -XX:+UseG1GC -XX:MaxGCPauseMillis=100 -XX:+UseStringDeduplication -XX:+UseContainerSupport -Dlogging.level.root=info -javaagent:/app/dd-java-agent.jar` | **The heap flags here are the cause of the crash loop — see [§19.1](#191-the-jvm-heap-settings-guarantee-oom-kills)** |

**Required from the task definition (not in the image or the repo):** `AWS_CONFIGS_PATH` and `AWS_SECRETS_MANAGER_NAME` in production — both have no default and the application will not start without them.

> ⚠️ **Gotcha — `DD_VERSION=latest` is hard-coded.** Every deployment reports the same version to Datadog, so APM's version comparison and deployment-tracking features are useless. Setting it to the commit SHA (which the pipeline already has in `IMAGE_TAG`) would make "did this regression start with the last deploy?" answerable.

> ⚠️ **Gotcha — `-XX:+UseContainerSupport` is redundant and misleading.** It has been on by default since JDK 10, and its presence here suggests the author believed the JVM would size the heap from the container limit. It would have — **but only if `-Xms`/`-Xmx` were absent.** Explicit heap flags override container-aware sizing entirely, which is exactly how the deficit in [§13.6](#136-infrastructure-profile) arises.

### 17.3 Feature flag inventory

**There are none.** The only runtime-adjustable behaviours are configuration properties, and every one of them requires a task restart:

| Pseudo-flag | Property | Effect |
|---|---|---|
| Stop consuming documents | `queues.ocr-document-processing.polling-enabled` | The nearest thing to a kill switch |
| Stop consuming completions | `queues.ocr-completion-notification.polling-enabled` | Stops Kafka events |
| Switch OCR provider | `ocr.processing.default-provider` | Selects the adapter |
| Switch model | `llm.model` | Changes extraction quality and cost |
| Change retry budget | `ocr.processing.max-retries` | 1 = no retry |

### 17.4 CI/CD pipeline

```mermaid
flowchart TD
    A["Developer opens a PR"] --> B["No CI on PRs — no build, no test, no lint"]
    B --> C{"merge target"}
    C -->|"sandbox"| D["ocr-stage.yml"]
    C -->|"main"| E["ocr-prod.yml (environment: prod)"]
    D --> F["self-hosted aws runner"]
    E --> F
    F --> G["OIDC assume github-actions-role"]
    G --> H["setup-java 21 temurin + gradle cache"]
    H --> I["./gradlew clean build -x test<br/>PACKAGES_USER / PACKAGES_TOKEN for GitHub Packages"]
    I --> J["docker build -f docker/Dockerfile-{stg|prod} --build-arg PROFILE"]
    J --> K["push :GITHUB_SHA and :latest to ECR"]
    K --> L["aws ecs update-service --force-new-deployment"]
    L --> M["ECS rolling replacement + ALB health checks"]
    M --> N["steady state"]
```

**Diagram caption:** the two branches that matter are node B — **there is no continuous integration on pull requests at all**, so nothing is compiled or checked before merge — and node I, where `-x test` skips the test task. Both are in [§18](#18-testing) and [§19](#19-known-issues-tech-debt--gotchas).

| Property | Value |
|---|---|
| Runner | `[self-hosted, aws]` |
| AWS auth | OIDC role assumption; no long-lived keys |
| Build | `./gradlew clean build -x test` |
| Private dependencies | GitHub Packages `maven.pkg.github.com/vance-club/java-commons`, `PACKAGES_USER`/`PACKAGES_TOKEN` |
| Image tags | `:<github.sha>` and `:latest` |
| Deploy mechanism | `aws ecs update-service --force-new-deployment` |
| Approval gate | `environment: prod` on the production workflow only |
| Rollback | Not automated ([§15.3](#153-roll-back)) |
| Migration ordering | Manual, before the deploy ([§7.10](#710-migrations-how-to-change-this-schema-safely)) |

### 17.5 Branch model

| Branch | Purpose | Deploys to |
|---|---|---|
| `main` | Production | prod (eu-west-2) |
| `sandbox` | Staging | stage (ap-south-1) |
| `pre-prod` | Integration; the repository's default branch (`origin/HEAD → origin/pre-prod`) | nothing |
| `ft/ocr_service` | Feature branch | nothing |

> ⚠️ **Gotcha — the global convention in `~/.claude/CLAUDE.md` says `sandbox` → staging and `main` → production, and that matches the workflows. But the default branch here is `pre-prod`, and PRs in the history target `pre-prod` before `main`.** So the real flow is `ft/* → pre-prod → main`. The deployed production image reports git SHA `d1a093a`, which is `pre-prod`'s head, while the local `main` is at `3069688` — **production is running one merge behind `main`.** 🔄 *2026-12-21:* `d1a093a` and `3069688` have the same tree (`df70987`). Production runs the same code as `main`. Only the merge commit differs. ❓ Unverified whether that is intentional or a missed deploy.

---

## 18. Testing

#### What's happening (plain English)

There is essentially no automated testing. The repository contains one test, and it does nothing but check that the application can start. Both deployment pipelines skip even that. Nothing verifies that a document is processed correctly, that idempotency works, that the retry logic behaves, or that the prompts produce parseable output — before or after a change reaches production.

#### How it works in code

The entire test suite, `src/test/java/tech/vance/ocr_service/OcrServiceApplicationTests.java`:

```java
@SpringBootTest
class OcrServiceApplicationTests {
    @Test
    void contextLoads() { }
}
```

| Property | Value |
|---|---|
| Test files | **1** |
| Test methods | **1** |
| Assertions | **0** |
| Framework | JUnit 5 (`useJUnitPlatform()`, `build.gradle:80`) |
| Available but unused | `spring-boot-starter-test`, `spring-security-test` (`build.gradle:75`) |
| Unit tests | none |
| Integration tests | none |
| Contract tests | none |
| Testcontainers | not a dependency |
| Mocking (Mockito) | available via the starter, unused |
| Run in CI | **No.** Both workflows use `./gradlew clean build -x test` |
| CI on pull requests | **None.** No workflow triggers on `pull_request`. |

And `contextLoads()` cannot pass without a full environment: `@SpringBootTest` starts the real context, which needs PostgreSQL, resolvable SSM and Secrets Manager values, an SQS client and a Kafka producer. **It almost certainly fails on any developer machine and in CI** — which is presumably why `-x test` is in both pipelines. `CLAUDE.md` acknowledges this obliquely: *"`./gradlew clean build` — Build (skips tests if no DB)."*

**Coverage**

| Area | Covered |
|---|---|
| Everything | **No** |

#### How to run what exists

```bash
./gradlew test          # requires Postgres + AWS credentials + resolvable config
./gradlew clean build   # the CI command, without -x test
./gradlew clean build -x test   # what CI actually runs
```

#### How to run the service locally

```bash
# 1. PostgreSQL
docker run -d --name ocr-pg -p 5432:5432 \
  -e POSTGRES_DB=ocr_db -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres postgres:16

# 2. Create the schema by hand — there is no migration tool.
#    Use the DDL in Appendix A of this document.
psql -h localhost -U postgres -d ocr_db -f schema.sql

# 3. Seed a tenant
psql -h localhost -U postgres -d ocr_db -c \
  "INSERT INTO tenant_configs (id, tenant_name, tenant_config, created_at, updated_at)
   VALUES (gen_random_uuid(), 'app-server', '{\"event_name\":\"ocr_request.completed\"}'::jsonb, now(), now());"

# 4. LocalStack for SQS (application-local.yaml expects http://localhost:4566)
docker run -d --name ocr-localstack -p 4566:4566 -e SERVICES=sqs localstack/localstack
awslocal sqs create-queue --queue-name ocr-document-processing-queue.fifo \
  --attributes FifoQueue=true,ContentBasedDeduplication=false
awslocal sqs create-queue --queue-name ocr-completion-notification-queue

# 5. Environment for the parts application-local.yaml does not set
export OPENROUTER_API_KEY=<a real key, or a stub server URL>
export OPENROUTER_MODEL=<model slug>
export AWS_REGION=eu-west-2
export EVENT_TOPIC=ocr-events
export KAFKA_BOOTSTRAP_SERVERS=localhost:9092
export OCR_SERVICE_TOKEN=local-dev-token

# 6. Run
./gradlew bootRun --args='--spring.profiles.active=local'

# 7. Smoke
curl -s localhost:8080/ocr-service/health
```

**Dependency stubs**

| Dependency | Local approach |
|---|---|
| PostgreSQL | Real, in Docker |
| SQS | LocalStack — `application-local.yaml` already points at `http://localhost:4566` |
| S3 | ⚠️ **No local configuration.** `S3Config` builds a real `S3Client` from `aws.s3.region` with `DefaultCredentialsProvider`. You need real AWS credentials and a real bucket, or a LocalStack endpoint override that **the code does not support** — `S3Config.java:16` has no `.endpointOverride(...)`. |
| OpenRouter | ⚠️ No stub. Either use a real key (real cost) or point `OPENROUTER_HOST` at a local mock returning an `OpenAiPromptResponse` shape. |
| Kafka | ⚠️ No stub, and no config to disable it. `EventbusConfig` always builds a `KafkaMessageProducer`. Completion events will fail locally without a broker. |

> ⚠️ **Gotcha — you cannot exercise the full pipeline locally without real AWS and real LLM credentials.** S3 has no endpoint override, and Kafka has no disable switch. The practical local loop is: submit a request, watch the rows appear, watch the SQS message appear in LocalStack — and stop there.

#### How to test a change to each major flow

Given that no automated test exists, this is the manual procedure until tests are written.

| Change to | How to verify |
|---|---|
| `POST /process` validation | `curl` with a missing field → `400` with the field named in `details` |
| Idempotency | Submit the same `request_id` twice → `202` then `200 EXISTS` |
| Self-healing republish | Stop LocalStack, submit (documents land `QUEUED`, publish fails), restart LocalStack, resubmit → `Found N stranded QUEUED documents` in the logs |
| Document processing | Put a real image in a real bucket, submit, watch the status transitions in the database |
| A prompt change | ⚠️ **Nothing automated exists.** Build a small corpus of anonymised sample documents per type and diff the extracted JSON before and after. **This is the highest-value test to build**, because a prompt change can silently degrade extraction quality with no other signal. |
| Retry behaviour | Point `llm.host` at a server that returns 500; confirm `retry_count` increments and the document reaches `FAILED` |
| Completion rollup | Submit a two-document batch; confirm `PENDING → PROCESSING → PROCESSED` and `completed_at` |
| Completion event | Watch for `Published completion event for request: …` and check the consumer |
| Auth | `curl` with no token, wrong token, correct token → `401`, `401`, `200` |
| A schema change | Apply DDL to the local database first, then run — mirroring the production ordering rule ([§7.10](#710-migrations-how-to-change-this-schema-safely)) |

#### Why it's built this way

There is no principled reason — the service was built quickly and tests were deferred. The honest assessment: **for a service that handles KYC documents and is one config change away from production traffic, the absence of any test coverage, any pull-request CI, and any staging telemetry means the first real validation of any change happens in production.** See [§19](#19-known-issues-tech-debt--gotchas) and [§20.4](#204-three-good-starter-tasks) — the first starter task is precisely to fix the smallest piece of this.

---

## 19. Known issues, tech debt & gotchas

The honest list, roughly in the order I would fix them.

### 19.1 The JVM heap settings guarantee OOM kills

**Severity: critical. Currently causing damage.**

`docker/Dockerfile-prod:40` sets `-Xms2g -Xmx3g`. The container's memory limit is **2 GiB**. `-Xms2g` commits the entire limit to heap at startup, before the JVM's own ~245 MB of non-heap, and `-Xmx3g` permits growth 1 GiB beyond a wall already reached.

Measured consequence over 30 days: memory pinned at **99.86 %–99.95 %** of the limit, **2,290 Docker OOM events**, **364 ECS task replacements** on a single task-definition revision — about **12 kills per day**, corroborated by five independent signals ([§13.6](#136-infrastructure-profile)).

**Fix — pick one, and change the Dockerfile and the task definition together:**

| Option | Change | Notes |
|---|---|---|
| **A (recommended)** | Delete `-Xms2g -Xmx3g` entirely | `-XX:+UseContainerSupport` is already on and default-on since JDK 10. The JVM will size the heap to ~25 % of the container limit automatically and adapt if the limit changes. |
| B | `-Xms512m -Xmx1400m` | Explicit, leaves ~600 MB for non-heap and native memory |
| C | Raise the container limit to 4 GiB and keep `-Xmx3g` | Costs money and leaves no room for the sidecars within the 4295 MB task |

**Do not ship option B or C without also correcting the task definition.** And note `docker/Dockerfile-stg` has the same shape (`-Xms1g -Xmx1536m`) — check the stage container limit too.

**Verification after the fix:** `GET /health` p99 should fall from ~500 ms to single-digit milliseconds, `container.memory.usage / container.memory.limit` should drop well below 90 %, and daily distinct `runtime-id` cardinality should fall to roughly the number of deploys.

### 19.2 The completion guard can silently drop an event forever

**Severity: high. Silent, permanent data loss.**

`OcrCompletionConsumer.processMessage()` (`consumer/OcrCompletionConsumer.java:58`) returns normally when the request is not `PROCESSED`, which acknowledges and deletes the message. If the message is read before the producer's transaction has committed — which the AWS-level ~5 s delivery delay is the *only* thing preventing — the completion event is lost with no retry, no DLQ, no alert, and only a `WARN` in a log that does not reach Datadog ([§13.9](#139-logs)).

Nothing will ever re-fire it: rollups are triggered only by a document transition, and every document is already terminal.

**Fix:** throw instead of returning, so SQS redelivers until the state settles:
```java
if (ocrRequest.getStatus() != OcrRequestStatus.PROCESSED) {
    throw new IllegalStateException("Request " + requestId + " not yet PROCESSED (current: "
            + ocrRequest.getStatus() + "); will retry via SQS redelivery");
}
```
Add a DLQ monitor so a genuinely orphaned message becomes visible rather than looping. Also make the delivery delay explicit and version-controlled rather than an undocumented queue attribute.

### 19.3 Authentication bypass check uses substring matching

**Severity: medium.**

`ApiTokenAuthFilter.isOpenEndpoint()` and `RequestTrackingFilter.shouldNotFilter()` both use `uri.contains("/health") || uri.contains("/actuator")`. Any URI containing those substrings anywhere skips authentication. Not exploitable today (such paths 404), but it is a landmine for any future endpoint whose path contains `health`.

**Fix:** match on the servlet path with `startsWith`, accounting for the `/ocr-service` context path, or use `request.getServletPath()`.

### 19.4 No circuit breaker and no provider fallback

**Severity: medium–high once live.**

No Resilience4j, no fallback provider, no bulkhead, and **no runtime kill switch** ([§12.10](#1210-feature-flags-rate-limiting-circuit-breakers)). During an OpenRouter outage every document independently calls a provider known to be failing, burns its (single, in production) retry, and lands in `FAILED` requiring manual replay. `verification-service` has a feature flag for exactly this scenario; this service has nothing.

**Fix, cheapest first:**
1. Add `ocr.processing.enabled` checked at the top of `processDocument()`, so processing can be paused by config without a code change (still needs a restart, but it is a one-line, low-risk change).
2. Clone `verification-service`'s OpenRouter monitor (ID `114046182`) with `service:ocr-service`.
3. Add a circuit breaker around `OpenRouterVisionClient.analyzeImage()`.

### 19.5 `group_id` queries have no index

**Severity: low today, high once live. Free to fix now.**

`OcrRequestRepository.findByGroupId` backs `GET /groups/{groupId}/documents` and does a sequential scan on the shared primary writer. The only declared index on `ocr_requests` is on `user_id`, which nothing queries.

**Fix:**
```sql
CREATE INDEX CONCURRENTLY idx_ocr_requests_group_id ON ocr_requests (group_id) WHERE group_id IS NOT NULL;
```
and add it to the entity's `@Index` list as documentation. While there, consider dropping `idx_ocr_requests_user_id` and `idx_ocr_documents_user_id` — no query uses either.

### 19.6 No explicit JDBC or HikariCP timeouts

**Severity: medium.**

No `spring.datasource.hikari.*` settings, no `javax.persistence.query.timeout`, no statement timeout. A hung database connection can block a consumer thread indefinitely, past any SQS visibility timeout.

**Fix:** set `spring.datasource.hikari.connection-timeout`, `validation-timeout`, `max-lifetime`, and a statement timeout on the connection.

### 19.7 Connection pool sizing has never been tuned or load tested

**Severity: medium once live.**

Spring Boot's HikariCP default is a maximum pool size of 10 per task. Each task runs 5 document consumers, 1 completion consumer and up to 200 Tomcat threads, all sharing that pool. Untested under load, on a shared cluster where connection budget is finite.

**Fix:** size deliberately, and load-test before the first tenant.

### 19.8 Unknown validation verdicts are treated as acceptance

**Severity: medium. Correctness.**

`applyResult()` tests for `REJECT`/`REJECTED` and treats everything else — including `null`, `""`, `"unclear"` — as acceptance, marking the document `COMPLETED`/`ACCEPT` with whatever `extracted_fields` came back, possibly `{}` ([§7.6](#76-enum-reference)).

**Fix:** accept only `"accepted"`/`"ACCEPT"`, reject only `"rejected"`/`"REJECT"`, and throw `OcrProcessingException` on anything else so the document retries and then fails visibly rather than silently passing.

### 19.9 Dead code

| Item | Where |
|---|---|
| `OcrProviderAdapter.supportsDocumentType()` | Declared on the interface, implemented as `return true`, **never called** |
| `PromptTemplateNotFoundException(DocumentType)` and `(DocumentType, Throwable)` | Two of the three constructors are unused; only `(String, Throwable)` is called |
| `clients.okhttp.default-config` | Only the `llm` profile is instantiated (`OkHttpConfig.java:31`); the default profile's timeouts and pool settings are never used |
| `idx_ocr_requests_user_id`, `idx_ocr_documents_user_id` | No repository method queries by `user_id` |
| `OcrProcessRequest.tenantName` | Always overwritten by the header ([§8.2](#82-post-ocr-serviceapiv1ocrprocess)) |
| `DocumentType.AADHAAR_FRONT/AADHAAR_BACK/DRIVING_LICENSE/VOTER_ID` | Deliberately retained for deserialisation; submitting one guarantees `FAILED` |

### 19.10 DLQs are unmonitored and unconsumed

**Severity: medium.**

Neither DLQ has a consumer or a depth monitor ([§13.10](#1310-monitors-and-alerts)). A poison message parks there permanently and invisibly.

**Fix:** a monitor on `aws.sqs.approximate_number_of_messages_visible{queuename:*ocr*dlq*} > 0`, plus the redrive runbook in [§15.11](#1511-drain-or-replay-a-dlq).

### 19.11 `service_readme.md` is stale and wrong

**Severity: medium — it actively misleads new joiners.**

| `service_readme.md` claims | Reality |
|---|---|
| `OcrRequestPersistenceService.createAndPublish()` publishes to SQS **inside** `@Transactional` | Removed in commits `40bdd6e`/`937876b`. It is now `persistRequest()` (DB only) + `publishToSqs()` (outside), with the retry loop in `OcrRequestService` |
| *"If any SQS publish fails, the RuntimeException rolls back the entire DB transaction — no stranded QUEUED documents"* | **The exact opposite is now true.** Stranded `QUEUED` documents are the designed failure mode, repaired by the caller's retry |
| Completion uses `ApplicationEventPublisher` + `OcrRequestProcessedSpringEvent` + `@TransactionalEventListener(AFTER_COMMIT)` | **None of these exist.** Replaced by the SQS completion queue + `OcrCompletionConsumer` |
| `OcrRequestService.processRequest()` returns `EXISTS` immediately on duplicate | It also republishes stranded documents ([§10.3](#103-flow-2b-duplicate-request--self-healing-republish)) |
| `TenantNotFoundException` → 404 | It is **422** |
| Lists 8 services | Omits `OcrQueryService` |
| No mention of | `OcrCompletionConsumer`, the completion queue, `group_id`, the query API, the concurrent-duplicate handling |

**Fix:** delete the file and point at this document, or rewrite it. Leaving it is worse than having no service-layer doc.

### 19.12 A task killed mid-document strands it in `PROCESSING` forever

**Severity: high once live.**

Between `markProcessing()` and `applyResult()` — a window that includes an S3 fetch and an LLM call of up to 140 seconds — a task death leaves the document `PROCESSING` permanently. The redelivered SQS message is skipped by the status guard and acknowledged. No sweeper exists ([§10.5](#105-flow-3-document-processing-the-core-pipeline)). At the current OOM rate this would happen continuously under real traffic.

**Fix:** either
- a scheduled job that resets documents `PROCESSING` for longer than a threshold back to `QUEUED` and republishes them (needs care across four tasks — use a conditional `UPDATE … WHERE status='PROCESSING' AND processing_started_at < ?` so the update itself is the lock), or
- allow `processDocument()` to reclaim a stale `PROCESSING` document with a conditional update, or
- at minimum, the `ocr.documents.oldest_non_terminal_age_seconds` metric and an alert, so a human is told.

Fixing [§19.1](#191-the-jvm-heap-settings-guarantee-oom-kills) reduces the frequency dramatically but does not remove the class of failure.

### 19.13 Lock-retry exhaustion can corrupt an already-completed document

**Severity: low probability, high impact.**

`checkAndUpdateParent()` is called inside `processDocument()`'s `try`. If it exhausts its three optimistic-lock retries and rethrows, the `catch` runs `handleFailure()` on a document that has already been written as `COMPLETED` — overwriting its status with `QUEUED` or `FAILED`, incrementing `retry_count` and setting `error_message` to a lock-conflict message ([§10.6](#106-flow-4-completion-rollup)).

**Fix:** move `checkAndUpdateParent()` outside the `try`, or wrap it in its own `try/catch` that logs and swallows — a failed rollup is recoverable, a corrupted document row is not.

### 19.14 `OutOfMemoryError` is not caught, and image size is never checked

**Severity: medium.**

`catch (Exception e)` does not catch `Error`. A large document blowing the heap during `asByteArray()` or base64 encoding escapes the handler entirely: no `handleFailure`, no `FAILED`, document stranded in `PROCESSING`, and possibly the task dies. **There is no size check on the S3 object anywhere.** Base64 costs ~4× the file size and the data exists three times over simultaneously ([§10.5](#105-flow-3-document-processing-the-core-pipeline)).

**Fix:** `HeadObject` before `GetObject`, reject anything over a configured maximum with a clear `REJECTED` reason, and consider streaming the encode.

### 19.15 The PII leak in the parse-failure log

**Severity: high (security/privacy).**

`OpenRouterOcrAdapter.java:42` logs the model's **entire raw response** on a parse failure — for a passport, the full bio page in structured form ([§16.4](#164-pii-inventory)).

**Fix:** truncate to a couple of hundred characters and redact, or move to `DEBUG` behind a redaction filter.

### 19.16 No tests, no PR CI, no staging telemetry

**Severity: high (process).**

One assertion-free test, skipped in both pipelines; no workflow triggers on `pull_request`; no APM data from `stg` or `dev` in 30 days ([§17.1](#171-environments)). **The first place any change is observed is production.**

**Fix, in order:** (1) a PR workflow that runs `./gradlew clean build -x test` so at least compilation is checked; (2) unit tests for `OcrRequestService`, `OcrDocumentPersistenceService` and `OcrRequestCompletionPersistenceService` with mocked repositories — the pure-logic classes, no infrastructure needed; (3) Testcontainers for PostgreSQL so `contextLoads()` can actually run; (4) fix the stage Datadog agent so staging is observable.

### 19.17 Prod `max-retries: 1` means no retry at all

**Severity: medium.**

`retriesExhausted = newRetryCount >= maxRetries`, and `newRetryCount` is 1 on the first failure — so `max-retries: 1` in `application-prod.yaml:43` makes the first failure terminal. The base default is 2. Whoever set this may have intended "one retry."

**Fix:** decide the intent, then either change the value to 2+ or rename the property to `max-attempts` and document it. Note that with a transient-failure-prone dependency like an LLM gateway, no retry at all is a poor default.

### 19.18 Smaller gotchas, collected

| Gotcha | Detail |
|---|---|
| `logback.xml` not `logback-spring.xml` | `logging.level.*` YAML properties are ignored; only the `-Dlogging.level.root` JVM flag works ([§12.5](#125-logging-and-correlation)) |
| `DD_LOGS_INJECTION` ineffective | The explicit log pattern omits `dd.trace_id`/`dd.span_id` |
| `DD_VERSION=latest` hard-coded | Datadog cannot distinguish releases |
| Seven of thirteen dashboard widgets show `workflow-service` data | [§13.8](#138-dashboards) |
| Datadog Agent scrapes `/beacon-service/metrics` | 149,134 404s in 30 days; a copy-pasted check config ([§13.2](#132-traffic-profile)) |
| `OpenAiConfig` builds an OpenRouter client | Cosmetic naming leftover |
| `s3_url` is a key, not a URL | Passing `s3://bucket/key` fails at `GetObject` |
| JSONB returned as escaped strings | Callers must parse twice ([§8.3](#83-get-ocr-serviceapiv1ocrrequestsrequestiddocuments)) |
| `LocalDateTime` everywhere | Correct only because the base image defaults to UTC ([§12.8](#128-clocks-and-timezones)) |
| No pagination anywhere | A 1,000-document batch serialises in full |
| Duplicate "Published N SQS messages" log line | Logged in both `publishToSqs` and `publishWithRetry` |
| `IllegalStateException` message returned to clients | [§12.4](#124-error-handling-and-the-error-taxonomy) |
| `x-request-id` echoed unvalidated | Log-injection surface with a plain-text log format |
| Token comparison is not constant-time | Theoretical timing oracle |
| `DataIntegrityViolationException` assumed to mean "duplicate request_id" | Misdiagnoses any other constraint violation ([§10.4](#104-flow-2c-concurrent-duplicate-race)) |
| Completion consumer reads the request twice | Once in the consumer, once in the producer |
| Tenant config is never cached | A database round trip on every write request |
| No S3 endpoint override | Cannot use LocalStack for S3 locally ([§18](#18-testing)) |
| No way to disable Kafka locally | `EventbusConfig` always builds a producer |
| `-XX:+UseContainerSupport` is redundant | And misleading — explicit `-Xms`/`-Xmx` override container-aware sizing |

### 19.19 The things I would tell you over coffee

- **The service has never run.** Do not trust any performance number as a capacity model, and do not assume anything works end to end just because it is deployed. The first real document through this pipeline will find bugs this document has not predicted.
- **The memory bug is the whole ballgame.** Fix it first. Almost every other risk in this document gets worse at twelve restarts a day, and several of them disappear at zero.
- **`service_readme.md` will actively mislead you.** It describes an architecture that was deliberately replaced. If someone quotes it in review, point them at commits `40bdd6e` and `937876b`.
- **The interesting logic is not in the Java.** The eleven prompt files under `resources/prompts/configs/` encode all the domain knowledge — which fields are on an Indian passport back page, that a masked Aadhaar number must not be unmasked, that the account type is the critical field on an NRE statement. Read them before you read the services.
- **`REJECTED` and `FAILED` are the two words to keep straight.** Rejected is a good outcome — the system worked and told a customer to re-upload. Failed is a bad outcome — we broke. Everything from the dashboards to the customer emails depends on not confusing them.
- **The `202` is a promise of durability, not of progress.** It survives an SQS outage on purpose. Callers who treat it as "work started" will be surprised.
- **Nothing sweeps.** No cron, no scheduler, no reaper. Every recovery path is either SQS redelivery or the caller asking again. When you are debugging "why is this stuck," the answer is almost always "because nothing was ever going to unstick it."

---

## 20. Onboarding path for a new joiner

### 20.1 Suggested reading order

| Order | Section | Why here |
|---|---|---|
| 1 | [§1 The service in one page](#1-the-service-in-one-page) | Learn the one fact that reframes everything: it has never run |
| 2 | [§3 Glossary](#3-glossary) | Skim it; come back constantly |
| 3 | [§2 Business & domain context](#2-business--domain-context) | Why it exists and why the prompt leans towards accepting |
| 4 | [§4 Where this service sits](#4-where-this-service-sits-system-context) | The dependency map |
| 5 | [§11 State machines](#11-state-machines--lifecycles) | Two diagrams that make every flow legible |
| 6 | [§5 Architecture overview](#5-architecture-overview) | The four ADRs — especially why there are so many service classes |
| 7 | [§10.2](#102-flow-2a-submit-documents--new-request) and [§10.5](#105-flow-3-document-processing-the-core-pipeline) | The write path and the core pipeline. The two flows that matter most. |
| 8 | [§7 Data layer](#7-data-layer) | Three tables; read the gotchas, especially the dual `request_id` mapping |
| 9 | [§13 Production behaviour](#13-production-behaviour--metrics-datadog) | What is actually happening in production right now |
| 10 | [§19 Known issues](#19-known-issues-tech-debt--gotchas) | The honest list |
| 11 | [§10.3](#103-flow-2b-duplicate-request--self-healing-republish), [§10.6](#106-flow-4-completion-rollup), [§10.7](#107-flow-5-completion-consumer--kafka-event) | Recovery, rollup, completion |
| 12 | [§14](#14-failure-modes--resilience) + [§15](#15-operations--runbook) | Before your first on-call shift |
| 13 | [§8](#8-api-surface), [§9](#9-async-surface-queues-events-schedulers), [§12](#12-cross-cutting-concerns) | Reference; read as needed |
| 14 | [§16](#16-security-privacy--compliance), [§17](#17-environments-config--deployment), [§18](#18-testing) | Before your first pull request |
| 15 | [§21 Open questions](#21-open-questions--needs-verification) | Answer as many as you can and update this document |

### 20.2 Day 1

**Goals**
- Explain in your own words what the service does and what it deliberately does not do.
- Explain why it has processed zero documents in production.
- Draw the two state machines from memory.
- Get read access: AWS SSO (`vance-prod`, `vance-stage`), Datadog (`app.datadoghq.eu`), the GitHub repo, and read-only access to `ocr_db`.

**Do**
1. Read §1, §2, §3, §4, §11.
2. Open the Datadog dashboard `6xt-pux-9rh` and identify which widgets are lying to you ([§13.8](#138-dashboards)).
3. Run `curl https://<host>/ocr-service/health`.
4. Query `SELECT status, count(*) FROM ocr_documents GROUP BY status;` and confirm the table is empty.
5. Read the four `PASSPORT_FRONT.txt`, `AADHAR_CARD.txt`, `BANK_STATEMENT.txt` and `system_prompt.txt` prompt files end to end. This is where the domain knowledge lives.

**Self-check questions**
- What is the difference between `REJECTED` and `FAILED`, and who acts on each?
- Why does `POST /process` return `202` even when the SQS publish failed twice?
- What happens if a caller sends the same `request_id` twice?
- Which column is the real primary key for joins, and why is it not `id`?
- What is `group_id` for, and why does this service not interpret it?

### 20.3 Week 1

**Goals**
- Run the service locally with PostgreSQL and LocalStack.
- Trace one document from `POST` to Kafka event on paper, naming every class and table.
- Be able to diagnose a stuck request using [§15.8](#158-investigate-a-stuck-request-end-to-end) without help.

**Do**
1. Follow [§18](#18-testing) to run locally. Expect friction on S3 and Kafka — that friction is itself a finding.
2. Read §5, §6, §7, §10 in full, with the code open.
3. Reproduce the self-healing republish locally: stop LocalStack, submit, restart, resubmit, and find `Found N stranded QUEUED documents` in the logs.
4. Read [§19](#19-known-issues-tech-debt--gotchas) twice.

**Self-check questions**
- Why is `publishToSqs` outside the `@Transactional` block, and what failure mode does that choose?
- Why are there three `*PersistenceService` classes?
- What are the two independent mechanisms preventing a document from being processed twice?
- Why does `doCheckAndUpdate` recount instead of incrementing?
- Where does the ~5 second completion delay come from, and what breaks if it disappears?
- Which single configuration value would you change to switch OCR provider, and what would happen if you typo'd it?

### 20.4 Three good starter tasks

**Starter 1 — add the missing `group_id` index.** ([§19.5](#195-group_id-queries-have-no-index))
Small, safe, and forces you to learn the manual migration process. Write the `CREATE INDEX CONCURRENTLY`, get it applied by whoever owns DDL on the shared cluster, add the matching `@Index` to `OcrRequest` as documentation, and verify with `EXPLAIN` that `findByGroupId` now uses it. *Teaches: [§7.10](#710-migrations-how-to-change-this-schema-safely), the entity layer, the shared-database constraints.*

**Starter 2 — emit the first business metrics.** ([§13.7](#137-business-metrics))
Add a Micrometer counter `ocr.documents.terminal{document_type,status}` incremented in `applyResult()` and `handleFailure()`, and a timer `ocr.llm.duration{document_type}` around `OpenRouterVisionClient.analyzeImage()`. Then build a Datadog widget for the accept/reject ratio. *Teaches: the core pipeline, the persistence-service split, and it delivers the single most valuable missing signal.*

**Starter 3 — write the first real unit tests.** ([§19.16](#1916-no-tests-no-pr-ci-no-staging-telemetry))
`OcrRequestService` and `OcrDocumentPersistenceService` are pure logic over mocked repositories — no database, no AWS. Cover: new request, duplicate, duplicate with stranded documents, concurrent duplicate, accept, reject, failure with retries remaining, failure with retries exhausted. Add a `pull_request` workflow that runs them. *Teaches: idempotency, retry semantics, the state machine — and it is the highest-leverage process fix in the repository.*

**Stretch, if you want the important one:** fix [§19.1](#191-the-jvm-heap-settings-guarantee-oom-kills). It is a two-line Dockerfile change plus a task-definition review, and it stops twelve production crashes a day.

### 20.5 Month 1

**Goals**
- Own an end-to-end change: design, PR, deploy to stage, verify, deploy to production.
- Answer at least five of the [Open questions](#21-open-questions--needs-verification) and update this document.
- Be comfortable on call.

**Suggested arc:** memory fix → metrics → monitors (OOM, DLQ depth, stuck requests, LLM error rate) → log shipping → tenant scoping on the GET endpoints. That sequence takes the service from "unobservable and crash-looping" to "safe to point a tenant at."

### 20.6 Who to ask about what

| Topic | Ask |
|---|---|
| Why the service exists; which tenant is next | The product/compliance owner for KYC onboarding |
| The legacy OCR path (`kyc_*` metrics, Sumsub) | The `workflow-service` owners — the monitor `[P1] workflow-service - Per-Endpoint 5xx Rate > 5%` names `@slack-core-ex-prod-alerts-p0`, team `core-ex` |
| OpenRouter account, credits, key limits | The `verification-service` owners — team `banking`, `@slack-banking-prod-alerts-p0`. They run the same provider and have hit the 402 failure. |
| ECS, ALB, task definitions, IAM | Platform/infra (the ECS events carry `terraform:true`) |
| The shared `common-pg` cluster and DDL | The database/platform owners |
| Kafka topics and the eventbus | The platform team owning `eventbus-producer` |
| `java-commons` (`SqsConsumerManager`, `OkHttpRestClient`, `SerdeUtil`, `S3Service`) | The shared-libraries owners |
| **Ownership of this service** | ❓ **Unknown — the Datadog catalog entry has `owner: null`. Establishing this is task zero.** |

### 20.7 Self-check: could you answer these?

If you can answer all of these without looking, you have absorbed this document.

1. What are the three responsibilities of this service, and three things it explicitly does not do?
2. Why is `202` returned even when both SQS publish attempts fail, and what is the recovery mechanism?
3. Name the two mechanisms that stop a document being processed twice, and say which layer each lives at.
4. What is stored in `ocr_documents.extracted_fields`, in what format, and why does the API return it as a string?
5. Why is `checkAndUpdateParent` a separate class from `doCheckAndUpdate`?
6. What happens if the ~5-second completion delivery delay is removed from the SQS queue?
7. A batch is `PROCESSING` with `processed_documents = 2` of `3`, and the third document is `PROCESSING` with `processing_started_at` two hours ago. What happened, and what do you do?
8. Why is the container OOM-killed twelve times a day, and what is the one-line fix?
9. Which of the thirteen widgets on the Datadog dashboard are showing a different service's data?
10. A tenant reports they never received a completion event but the database says `PROCESSED`. List three possible causes and how to distinguish them.
11. What does `max-retries: 1` actually mean in production?
12. Where would you add a new document type, and what would break if you added the enum value but forgot the prompt file?

---

## 21. Open questions / needs verification

Everything I could not establish from the code or the telemetry. Each is flagged with why it matters and how to settle it.

| # | Question | Why it matters | How to answer it |
|---|---|---|---|
| 1 | **Who owns this service? Who is on call?** | The Datadog catalog entry has `owner: null`; neither monitor pages anyone. Nobody is accountable for the 12 daily OOM kills. | Set the service-catalog owner; add a PagerDuty route. **Task zero.** |
| 2 | **Which tenant is being onboarded, and when?** | Everything in [§19](#19-known-issues-tech-debt--gotchas) becomes urgent that day | Product owner |
| 3 | **Was `max-retries: 1` in production intentional?** | It means no retry at all ([§19.17](#1917-prod-max-retries-1-means-no-retry-at-all)) | Ask whoever set it; decide the intent |
| 4 | **Was `-Xms2g -Xmx3g` against a 2 GiB container limit intentional?** | Commit `b4f7ccd` "updated the heap memory". Possibly the container limit was expected to be 4 GiB | Check the ECS task definition history and the intent behind `b4f7ccd` |
| 5 | **What are the actual SQS queue attributes?** `DelaySeconds`, `VisibilityTimeout`, `ReceiveMessageWaitTimeSeconds`, `maxReceiveCount`, redrive policy — for all four queues | The correctness of the completion flow depends on `DelaySeconds`; the retry budget depends on `maxReceiveCount` | `aws sqs get-queue-attributes --attribute-names All` on each queue, and find the IaC that defines them |
| 6 | **What is `EVENT_TOPIC` in production?** | Cannot verify where completion events land | Read SSM Parameter Store |
| 7 | **What is `OPENROUTER_MODEL` in production?** | The single highest-leverage config value; determines quality and cost | Read SSM Parameter Store |
| 8 | **Do the declared indexes actually exist?** `idx_ocr_requests_user_id`, `idx_ocr_documents_request_id_status`, `idx_ocr_documents_user_id` | `ddl-auto: none` means the `@Index` annotations generate nothing ([§7.2](#72-schema-ocr_requests)) | `\d ocr_requests` and `\d ocr_documents` against production |
| 9 | **How is DDL applied to `ocr_db`?** | There is no migration tool. `.idea/dataSources` hints at Bytebase | Ask the platform/database team |
| 10 | **Is the JDBC connection TLS-encrypted?** | KYC data in transit ([§16.4](#164-pii-inventory)) | Inspect the `sql-db.url` value in Secrets Manager for `sslmode` |
| 11 | **Is `ocr_db` encrypted at rest, and what is its backup/retention policy?** | Compliance | Platform team |
| 12 | **Is there a data-processing agreement with OpenRouter, and where does it process data?** | KYC document images leave our infrastructure ([§16.6](#166-regulatory-constraints)) | Legal/compliance. **Confirm before production traffic.** |
| 13 | **What retention period applies to `ocr_documents`, and how is a right-to-erasure request served?** | No policy, no mechanism ([§16.5](#165-data-retention-and-deletion)) | Compliance |
| 14 | **Why does `stg` report no APM data?** | Staging is unobservable; changes cannot be validated before production ([§17.1](#171-environments)) | Check whether the stage ECS service is running and whether its Datadog agent is configured |
| 15 | **Is there a `dev` environment at all?** | `application-dev.yaml` exists; no workflow deploys it | Platform team |
| 16 | **Is production intentionally one merge behind `main`?** | The deployed image reports git SHA `d1a093a` (`pre-prod` head) while `main` is `3069688` ([§17.5](#175-branch-model)) | Check the last prod workflow run. 🔄 *2026-12-21:* both SHAs have the same tree (`df70987`), so the code is identical |
| 17 | **Where is the Datadog Agent's OpenMetrics check configured?** | It scrapes `/beacon-service/metrics` on this service, producing 149,134 pointless 404s ([§13.2](#132-traffic-profile)) | Find the ECS task definition's Datadog labels / agent config |
| 18 | **What is `SqsClientConfig.defaultConfig()` in msg-commons?** Batch size, wait time, concurrency | Determines actual consumer behaviour; only inferable from metrics today | Read `java-commons` 3.3.4 |
| 19 | **What is the ECS task's IAM role, and can it read arbitrary S3 buckets?** | `bucket_name` is caller-supplied and unvalidated ([§12.3](#123-validation)) — the role's scope is the only control | Inspect the task role policy |
| 20 | **What is the ALB health-check configuration** (interval, timeout, healthy/unhealthy thresholds)? | The measured ~10 s interval is inferred from traffic volume | ALB target group `tg-01-ocr` |
| 21 | **Is there any autoscaling policy on the ECS service?** | Desired count stayed at 4 for 30 days, but that may be a policy at its minimum | ECS service auto-scaling configuration |
| 22 | **What are the stage environment's queue names, database and task count?** | The runbook cannot cover stage without them | AWS console / IaC, account `878097483768` |
| 23 | **Where do the container logs actually go, and with what retention?** | Nothing reaches Datadog ([§13.9](#139-logs)) | ECS task definition `logConfiguration` |
| 24 | **Is `PromptTemplateEngine`'s per-type prompt intended to be reloadable?** | Today a prompt change needs a full build and deploy ([§6](#6-codebase-tour)) | Product/engineering intent |
| 25 | **What is the expected document volume and batch size once live?** | Determines pool sizing, `poller-count`, LLM spend and the storage projection in [§7.9](#79-data-volumes-growth-and-archival) | Product owner |

---

## 22. Appendices

### Appendix A — Reconstructed schema DDL

> ❓ **Unverified — this DDL is reconstructed from the JPA entity classes, not read from the production database.** The schema is managed externally with `ddl-auto: none` ([§7.10](#710-migrations-how-to-change-this-schema-safely)), so column types, defaults and index existence must be confirmed with `\d` against the real database. Use this to create a local database for development, not as an authoritative record.

```sql
-- ─────────────────────────────────────────────────────────────
-- ocr_db — reconstructed from tech.vance.ocr_service.entity.*
-- ─────────────────────────────────────────────────────────────

CREATE TABLE ocr_requests (
    id                  uuid         PRIMARY KEY,
    request_id          varchar(255) NOT NULL UNIQUE,
    user_id             varchar(255) NOT NULL,
    bucket_name         varchar(255) NOT NULL,
    tenant_name         varchar(255),
    group_id            varchar(255),
    total_documents     integer      NOT NULL,
    processed_documents integer      DEFAULT 0,
    status              varchar(32)  NOT NULL,   -- PENDING | PROCESSING | PROCESSED
    completed_at        timestamp,
    version             bigint       NOT NULL DEFAULT 0,   -- @Version optimistic lock
    created_at          timestamp    NOT NULL,
    updated_at          timestamp    NOT NULL
);

CREATE INDEX idx_ocr_requests_user_id ON ocr_requests (user_id);

-- MISSING IN PRODUCTION — see §19.5. Add before the first tenant goes live:
-- CREATE INDEX CONCURRENTLY idx_ocr_requests_group_id
--     ON ocr_requests (group_id) WHERE group_id IS NOT NULL;


CREATE TABLE ocr_documents (
    id                            uuid         PRIMARY KEY,
    request_id                    varchar(255) NOT NULL
        REFERENCES ocr_requests (request_id),          -- FK targets the business key, not id
    user_id                       varchar(255) NOT NULL,
    bucket_name                   varchar(255) NOT NULL,
    tenant_name                   varchar(255),
    document_type                 varchar(64)  NOT NULL,   -- DocumentType, as a string
    document_type_detected        varchar(255),            -- free text from the LLM
    s3_url                        varchar(1024) NOT NULL,  -- an S3 KEY, not a URL
    reference_id                  varchar(255),
    document_reference_type       varchar(32),             -- USER | RECIPIENT | SOURCE_ACCOUNT | TRANSFER
    status                        varchar(32)  NOT NULL,   -- QUEUED | PROCESSING | COMPLETED | REJECTED | FAILED
    validation_result             varchar(16),             -- ACCEPT | REJECT
    rejection_reasons             jsonb,                   -- reject only
    extracted_fields              jsonb,                   -- accept only
    document_type_confidence      numeric,
    quality_assessment            jsonb,
    overall_extraction_confidence numeric,                 -- accept only; LOWEST field confidence
    retry_count                   integer      DEFAULT 0,
    error_message                 text,
    processing_started_at         timestamp,               -- overwritten on every retry
    processing_completed_at       timestamp,
    created_at                    timestamp    NOT NULL,
    updated_at                    timestamp    NOT NULL
);

CREATE INDEX idx_ocr_documents_request_id_status ON ocr_documents (request_id, status);
CREATE INDEX idx_ocr_documents_user_id           ON ocr_documents (user_id);


CREATE TABLE tenant_configs (
    id            uuid         PRIMARY KEY,
    tenant_name   varchar(255) NOT NULL UNIQUE,
    tenant_config jsonb        NOT NULL,     -- { "event_name": "..." }  — snake_case key
    created_at    timestamp    NOT NULL,
    updated_at    timestamp    NOT NULL
);

-- Seed a tenant
INSERT INTO tenant_configs (id, tenant_name, tenant_config, created_at, updated_at)
VALUES (gen_random_uuid(), 'app-server',
        '{"event_name": "ocr_request.completed"}'::jsonb, now(), now());
```

### Appendix B — Message and event schemas

**`OcrDocumentMessage`** → `ocr-document-extraction-prod-01.fifo`
```json
{
  "document_id": "a1b2c3d4-1111-2222-3333-444455556666",
  "request_id": "550e8400-e29b-41d4-a716-446655440000",
  "user_id": "user_12345",
  "bucket_name": "kyc-documents-prod",
  "document_type": "PASSPORT_FRONT",
  "s3_url": "user_12345/passport_front.jpg",
  "reference_id": "ref_001",
  "document_reference_type": "USER"
}
```
`MessageGroupId` = `request_id`; `MessageDeduplicationId` = `document_id`. Only `document_id` is read by the consumer.

**`OcrCompletionMessage`** → `ocr-completion-consumer-prod-01`
```json
{ "request_id": "550e8400-e29b-41d4-a716-446655440000" }
```

**Kafka `Event` envelope**
```json
{
  "id": "<random uuid, NOT stable across redeliveries>",
  "event_name": "<from tenant_configs.tenant_config->>'event_name'>",
  "entity_id": "<request_id>",
  "entity_type": "ocr_request",
  "payload": "<OcrCompletionEventPayload, serialised>"
}
```

**`OcrCompletionEventPayload`**
```json
{
  "request_id": "550e8400-e29b-41d4-a716-446655440000",
  "group_id": "order_12345",
  "user_id": "user_12345",
  "tenant_name": "app-server",
  "total_documents": 3,
  "processed_documents": 3,
  "status": "PROCESSED",
  "completed_at": "2026-09-01T14:30:02.769",
  "completed_count": 2,
  "rejected_count": 1,
  "failed_count": 0
}
```

**`OcrAnalysisResult`** — the LLM's reply, accepted case
```json
{
  "validation_result": "accepted",
  "document_type_detected": "passport",
  "document_type_confidence": 0.98,
  "rejection_reasons": [],
  "quality_assessment": {
    "is_blurry": false, "is_cropped": true, "is_photocopy": false,
    "is_screenshot": false, "overall_quality": "good"
  },
  "overall_extraction_confidence": 0.72,
  "extracted_fields": {
    "surname": { "value": "KHAN", "confidence": 0.97 },
    "photo_present": { "value": true, "confidence": 1.0 }
  }
}
```
Rejected case: `validation_result: "rejected"`, `rejection_reasons` populated with customer-facing strings, `extracted_fields: {}`.

> ⚠️ `extracted_fields.*.value` is typed `Object` in Java — it may be a string, a boolean, or an array (see `category_details` in `DRIVING_LICENCE.txt`). Consumers must not assume string.

### Appendix C — Error code table

| HTTP | `error` | Trigger | Client action |
|---|---|---|---|
| 200 | — | Duplicate `request_id` (`status: "EXISTS"`) | Poll for results |
| 202 | — | New batch accepted (`status: "ACCEPTED"`) | Poll or wait for the event |
| 400 | `Validation Failed` | Bean-validation failure | Fix the request; `details[]` names the fields |
| 400 | `Malformed Request` | Bad JSON or unknown enum value | Fix the request |
| 400 | `Missing Required Header` | `X-Tenant-Name` absent | Add the header |
| 401 | `Unauthorized` | Bad/absent `X-Service-Token`, or the server-side token is unset | Check the token |
| 404 | `Not Found` | Unknown `requestId` or `documentId` | Check the ID |
| 422 | `Tenant Not Found` | Tenant not in `tenant_configs` | Onboard the tenant ([§15.6](#156-onboard-a-new-tenant)) |
| 500 | `Processing Error` | `OcrProcessingException` | Retry |
| 500 | `Configuration Error` | `PromptTemplateNotFoundException` or `IllegalStateException` | Escalate — a service misconfiguration |
| 500 | `Database Error` | `DataAccessException` | Retry; safe because idempotent |
| 500 | `Internal Server Error` | Unhandled exception | Escalate |
| 502 | `AWS Service Error` | AWS `SdkException` | Retry |

All bodies: `{ "status": int, "error": string, "message": string, "details": string[]|null, "timestamp": "ISO-8601 local" }`

### Appendix D — Complete Datadog query log

Every figure in [§13](#13-production-behaviour--metrics-datadog) came from one of these. Window is 30 days ending 2026-09-01 unless stated.

| # | Purpose | Query | Result |
|---|---|---|---|
| 1 | Service exists in catalog | `search_datadog_entities entity_type=service query="name:*ocr*"` | 1 result, `owner: null` |
| 2 | Metrics named "ocr" | `search_datadog_metrics name_filter="ocr"` | 54 metrics, all `kyc_*`/`workflow_*` from other services |
| 3 | Metrics tagged to this service | `search_datadog_metrics tag_filter="service:ocr-service"` | 180 metrics, all `trace.*` / `jvm.*` / `container.*` / `ecs.fargate.*` / `docker.*` / `datadog.*` — **no custom metrics** |
| 4 | Spans by env and resource | `aggregate_spans query="service:ocr-service" group_by [env, resource_name]` | 11 buckets, all `env:prod` |
| 5 | Non-prod spans | `aggregate_spans query="service:ocr-service AND -env:prod"` | **0 buckets** |
| 6 | Latency per resource | `aggregate_spans query="service:ocr-service" computes [P50,P95,P99,MAX @duration] group_by resource_name` | see [§13.3](#133-latency-profile) |
| 7 | Health latency, 7 d | `aggregate_spans query='service:ocr-service resource_name:"GET /health"' computes [P50,P90,P95,P99]`, 7 d | p50 1.036 ms, p90 2.598 ms, p95 4.116 ms, p99 480.6 ms, n=4,512 |
| 8 | What the 404s are | `search_datadog_spans query="service:ocr-service resource_name:404"` | `http.url: http://localhost:8080/beacon-service/metrics`, UA `Datadog Agent/7.72.2` |
| 9 | Span operation names | `aggregate_spans query="service:ocr-service" group_by operation_name` | `servlet.request` 23,029; `spring.handler` 17,831; `postgresql.query` 15,776; `http.request` 951; `aws.http` 691 |
| 10 | What the DB spans are | `search_spans query="service:ocr-service resource_name:postgresql.query"` custom_attributes `db.*` | `thread.name: HikariPool-1:housekeeper`, `db.instance: ocr_db`, `db.user: ocr_service` |
| 11 | Error spans | `aggregate_spans query="service:ocr-service status:error"` | **0 buckets** |
| 12 | Total HTTP hits | `sum:trace.servlet.request.hits{service:ocr-service,env:prod}.as_count()` | **1,184,577** |
| 13 | Health hits | `…{…,resource_name:get_/health}.as_count()` | **1,035,499** |
| 14 | 404 hits | `…{…,resource_name:404}.as_count()` | **149,134** |
| 15 | HTTP errors | `sum:trace.servlet.request.errors{service:ocr-service,env:prod}.as_count()` | **null (0)** |
| 16 | Request rate, 7 d hourly | `sum:trace.servlet.request.hits{service:ocr-service,env:prod}.as_rate()`, 7 d, 1 h | avg 0.456/s, min 0.394/s, max 0.484/s |
| 17 | Postgres hits total | `sum:trace.postgresql.query.hits{service:ocr-service}.as_count()` | **927,232** |
| 18 | Postgres housekeeper hits | `…{…,resource_name:postgresql.query}.as_count()` | **925,441** |
| 19 | AWS hits total | `sum:trace.aws.http.hits{service:ocr-service}.as_count()` | **734** |
| 20 | Secrets Manager calls | `…{…,resource_name:secretsmanager.getsecretvalue}.as_count()` | **367** |
| 21 | SSM calls | `…{…,resource_name:ssm.getparametersbypath}.as_count()` | **367** |
| 22 | CPU | `avg:ecs.fargate.cpu.percent{service:ocr-service}` | avg 1.853 %, min 1.510 %, max 2.602 % |
| 23 | CPU limit | `avg:ecs.fargate.cpu.limit{service:ocr-service}` | 1024 |
| 24 | Fargate memory used | `avg:ecs.fargate.mem.usage{service:ocr-service}` | avg 1,997,244,560 B; min 1,818,007,203; max 2,104,395,666 |
| 25 | Fargate memory limit | `avg:ecs.fargate.mem.limit{service:ocr-service}` | 2,147,483,648 |
| 26 | Container memory limit | `avg:container.memory.limit{service:ocr-service}` | **2,147,483,648** |
| 27 | Container memory peak | `max:container.memory.usage{service:ocr-service}` | **2,144,460,572** (99.86 %) |
| 28 | App-container memory, 7 d hourly | `max:container.memory.usage{service:ocr-service,ecs_container_name:ocr-service}`, 7 d | peak **2,146,500,608** (99.954 %) |
| 29 | JVM heap used | `avg:jvm.heap_memory{service:ocr-service}` | avg 677,158,643 B; min 547,156,093; max 781,500,141 |
| 30 | JVM heap committed | `avg:jvm.heap_memory_committed{service:ocr-service}` | **2,147,483,648** |
| 31 | JVM heap max | `avg:jvm.heap_memory_max{service:ocr-service}` | **3,221,225,472** |
| 32 | JVM non-heap | `avg:jvm.non_heap_memory{service:ocr-service}` | 257,407,842 |
| 33 | JVM threads | `avg:jvm.thread_count{service:ocr-service}` | 51.03 |
| 34 | Container uptime, 7 d | `avg:container.uptime{service:ocr-service,ecs_container_name:ocr-service}`, 7 d | peak 205,473 s |
| 35 | ECS desired | `avg:aws.ecs.service.desired{servicename:vance-core-prod-london-01-ocr-service-svc}` | **4** |
| 36 | ECS running | `avg:aws.ecs.service.running{…}` | 3.993 |
| 37 | Distinct task ARNs | `aggregate_spans CARDINALITY task_arn` | **364** |
| 38 | Distinct container IDs | `aggregate_spans CARDINALITY container_id` | **368** |
| 39 | Distinct JVM runtime IDs | `aggregate_spans CARDINALITY @runtime-id` | **372** |
| 40 | Distinct task-def revisions | `aggregate_spans CARDINALITY task_version` | **1** |
| 41 | Runtime IDs per day | `aggregate_spans CARDINALITY @runtime-id group_by interval 86400000` | 4–30/day, mean 12.0 |
| 42 | Docker OOM events per day | `aggregate_events query="source:docker service:ocr-service oom" group_by interval 86400000` | **2,290 total**, 21–163/day |
| 43 | Document queue empty receives | `sum:aws.sqs.number_of_empty_receives{queuename:ocr-document-extraction-prod-01.fifo}.as_count()` | **2,571,837** |
| 44 | Completion queue empty receives | `…{queuename:ocr-completion-consumer-prod-01}.as_count()` | **515,214** |
| 45 | Messages sent, all ocr queues | `sum:aws.sqs.number_of_messages_sent{queuename:*ocr*}.as_count()` | **0** |
| 46 | Peak backlog, all ocr queues | `max:aws.sqs.approximate_number_of_messages_visible{queuename:*ocr*}` | **0** |
| 47 | Per-queue SQS breakdown | `…{queuename:*ocr*} by {queuename}` for sent / received / empty / visible / oldest-age | 4 queues, all zero except empty receives |
| 48 | Logs, 30 d | `search_datadog_logs query="service:ocr-service"` (patterns, grouped by env/status) | **0 patterns, 0 events** |
| 49 | Logs, 7 d, bare string | `search_datadog_logs query="ocr-service"` | **0 events** |
| 50 | Monitors | `search_datadog_monitors query="ocr"` | 2 for this service (IDs 116487813, 116492132), both Slack-only |
| 51 | Dashboards | `search_datadog_dashboards query="ocr"` | 1 (`6xt-pux-9rh`) |
| 52 | Dashboard contents | `get_datadog_dashboard 6xt-pux-9rh` | 13 widgets, 7 showing `workflow-service` metrics |
| 53 | Incidents | `search_datadog_incidents query="title:*ocr*"` | **0** |
| 54 | ECS/Docker events | `search_datadog_events query="ocr-service"`, 7 d | OOM/die/create/start sequences; ECS steady-state and target-registration events |

### Appendix E — External links

| Resource | Link |
|---|---|
| Repository | https://github.com/vance-club/ocr-service |
| Datadog dashboard | https://app.datadoghq.eu/dashboard/6xt-pux-9rh |
| Datadog APM | https://app.datadoghq.eu/apm/traces?query=service%3Aocr-service |
| Monitor — traffic anomaly | https://app.datadoghq.eu/monitors/116487813 |
| Monitor — error-rate anomaly | https://app.datadoghq.eu/monitors/116492132 |
| Monitor worth cloning (verification-service / OpenRouter) | https://app.datadoghq.eu/monitors/114046182 |
| verification-service AI doc-QC dashboard | https://app.datadoghq.eu/dashboard/gx7-82f-i2g |
| workflow-service 5xx-by-endpoint dashboard | https://app.datadoghq.eu/dashboard/g34-bdr-k3u |
| AWS SSO portal | https://d-9c6744377a.awsapps.com/start/#/?tab=accounts |
| OpenRouter | https://openrouter.ai |
| Spring Boot 3.5.11 reference | https://docs.spring.io/spring-boot/3.5.11/reference/ |

### Appendix F — Repository documentation status

| File | Status | Use it for |
|---|---|---|
| `README.md` | ✅ Accurate and current | API reference, message formats, config reference |
| `CLAUDE.md` | ✅ Accurate | Conventions, package structure, key dependencies |
| **`service_readme.md`** | ❌ **Stale and wrong** ([§19.11](#1911-service_readmemd-is-stale-and-wrong)) | Nothing. Delete or rewrite. |
| `HELP.md` | ⚪ Spring Initializr boilerplate | One real fact: the package is `ocr_service`, not `ocr-service` |
| `ocr_service_kt.md` | This document | Everything |

### Appendix G — Changelog of this document

| Date | Change |
|---|---|
| 2026-09-01 | Initial version. Written from a full read of the codebase at branch `ft/ocr_service` (`3069688`) and 30 days of Datadog telemetry ending 2026-09-01. Production is running git SHA `d1a093a`. |
| 2026-12-21 | Refresh against `main` @ `3069688` (no new commits on `main`). Corrected the dev document `poller-count` (5, not 1), the prod retry count (no retry), the untracked `HELP.md` and KT file in the §6 tree, and the `service/` class count (9). Documented `retry-on-connection-failure: true`. Resolved §17.5 and §21 #16: `d1a093a` and `3069688` have the same tree. Added §13.13. §13 telemetry was not re-queried. |

---

*End of document. Everything unresolved is in [§21](#21-open-questions--needs-verification) — please answer what you can and update this file rather than starting a new one.*
