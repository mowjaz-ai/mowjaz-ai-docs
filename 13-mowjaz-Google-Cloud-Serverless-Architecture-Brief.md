# Mowjaz Google Cloud Serverless Architecture Brief

## Cloud Run, Functions, Jobs, Tasks, Storage, Database, and AI Workflows

**Purpose:** Define the recommended Google Cloud serverless architecture for Mowjaz.
**Audience:** Founder, backend team, DevOps/cloud partner, AI team, and security reviewers.
**Based on:** `11-mowjaz-AI-Models-and-Deployment-Brief.md` and `12-mowjaz-Pricing-Usage-Guardrails-and-Security-Brief.md`
**Last reviewed:** June 28, 2026.

This document answers:

- What is the Google alternative to AWS Lambda?
- Should Mowjaz use serverless architecture?
- Which Google Cloud services should be used?
- How should uploads, AI jobs, credits, rendering, RFQ, and security work together?

---

## 1. Short Answer

The Google alternative to AWS Lambda is **Cloud Run functions**.

But Mowjaz should not build the whole platform as many small functions.

Recommended approach:

> Use **Cloud Run services** as the main backend, **Cloud Run Jobs** for heavy processing, **Cloud Tasks** for controlled background work, and **Cloud Run functions** only for small event handlers.

Simple mapping:

| Need | Google Cloud service |
|---|---|
| Main Python/FastAPI backend | Cloud Run service |
| Lambda-style small function | Cloud Run functions |
| Background job queue | Cloud Tasks |
| Heavy media/render job | Cloud Run Jobs |
| File upload event | Eventarc / Pub/Sub |
| Multi-step orchestration | Workflows |
| PostgreSQL database | Cloud SQL for PostgreSQL |
| Vector search | Cloud SQL PostgreSQL + pgvector first |
| File storage | Cloud Storage |
| API keys/secrets | Secret Manager |
| Logs, metrics, alerts | Cloud Logging / Cloud Monitoring |

---

## 2. Why Serverless Is Good for Mowjaz

Serverless is a strong fit for Mowjaz MVP because usage will be uneven.

Some days users may only chat. Other days they may upload large videos, generate reels, create presentations, and submit RFQs. Serverless lets Mowjaz scale parts of the system only when needed.

Benefits:

- Lower DevOps burden.
- Faster MVP delivery.
- Scales up when media jobs increase.
- Scales down when traffic is low.
- Easier cost tracking per job.
- Easier provider switching because AI calls stay behind the backend.
- No need to manage Kubernetes at the beginning.

Important warning:

> Serverless does not mean "no architecture" and it does not mean "everything is free when idle." Cloud SQL and storage still cost money. Heavy video processing can still become expensive if limits are not enforced.

---

## 3. Cloud Run vs Cloud Run Functions

### Recommended Decision

Use **Cloud Run services** for the main Mowjaz backend.

Use **Cloud Run functions** only for small event-driven tasks.

### Comparison

| Option | Best for | Use in Mowjaz |
|---|---|---|
| Cloud Run service | Full backend services, APIs, FastAPI, webhooks, model routing | Main Mowjaz API |
| Cloud Run functions | Small event handlers, simple triggers, lightweight jobs | File-upload events, simple notifications |
| Cloud Run Jobs | Batch or long-running work that starts, finishes, and exits | Rendering, transcription orchestration, exports |
| Cloud Tasks | Controlled async jobs with retries and rate limits | AI job queue, credit-reserved work |
| Workflows | Multi-step processes across services | RFQ or media pipelines when steps become complex |

Why Cloud Run service is better for the core backend:

- Mowjaz needs a real API, not only isolated functions.
- FastAPI fits naturally in a container.
- Credits, permissions, uploads, RFQ privacy, and approvals need centralized backend rules.
- Containers make it easier to include media tools and Python dependencies.
- Cloud Run supports request-based APIs and background-facing services.

---

## 4. Recommended High-Level Architecture

```mermaid
flowchart TD
    USER[Client user] --> WEB[Mowjaz Web App]
    AGENCY[Agency user] --> WEB
    ADMIN[Mowjaz admin] --> WEB

    WEB --> API[Cloud Run Service: FastAPI Backend]

    API --> AUTH[Auth and RBAC]
    API --> SQL[(Cloud SQL PostgreSQL)]
    API --> STORAGE[(Cloud Storage)]
    API --> SECRET[Secret Manager]
    API --> TASKS[Cloud Tasks]
    API --> PUBSUB[Pub/Sub and Eventarc]
    API --> LOGS[Cloud Logging and Monitoring]

    SQL --> PGVECTOR[pgvector for vector search]

    TASKS --> WORKER[Cloud Run Service: Worker Handler]
    TASKS --> JOBS[Cloud Run Jobs]

    PUBSUB --> FUNCTIONS[Cloud Run Functions for small events]
    FUNCTIONS --> API

    WORKER --> AI[External AI Providers]
    JOBS --> AI
    JOBS --> STORAGE

    AI --> WORKER
    WORKER --> SQL
    JOBS --> SQL

    API --> OUTPUT[Content Library, RFQ History, Downloads]
```

How to read the diagram:

| Area | Meaning |
|---|---|
| Web app | User, agency, and admin screens |
| Cloud Run API | Product rules, auth, credits, RFQ privacy, and provider routing |
| Cloud SQL | Source of truth for workspaces, jobs, credits, content, RFQs, and audit logs |
| Cloud Storage | Original uploads and generated files |
| Cloud Tasks / Jobs | Background AI, transcription, rendering, export, and retry-controlled work |
| External AI providers | Replaceable model APIs called only through backend workers |

### Main Idea

The backend is the control center.

Cloud Run runs the application. Cloud Tasks and Cloud Run Jobs run expensive work outside the user request. Cloud SQL stores source-of-truth records. Cloud Storage stores files. Secret Manager protects provider keys.

---

## 5. Core Services

### 5.1 Cloud Run Service: Main API

Use Cloud Run for the main Python/FastAPI backend.

Responsibilities:

- Login/session integration.
- Workspace and user roles.
- Brand profile management.
- Upload authorization.
- Credit estimation.
- Credit reservation.
- AI model routing.
- RFQ privacy rules.
- Approval workflow.
- Content library.
- Admin dashboard APIs.
- Provider cost and usage tracking.

Recommended controls:

- Set maximum instances to control cost.
- Use minimum instances only if cold start becomes a UX problem.
- Use separate services for public API and internal workers.
- Use service accounts with least privilege.

### 5.2 Cloud Run Functions: Small Events

Use Cloud Run functions for small event-driven work only.

Good uses:

- React to a Cloud Storage upload event.
- Trigger metadata extraction.
- Send a notification.
- Start a workflow.
- Light cleanup tasks.

Do not use functions for:

- Main application API.
- Long video rendering.
- Complex RFQ workflow state.
- Credit ledger source of truth.
- Large media processing.

### 5.3 Cloud Tasks: Controlled Background Jobs

Use Cloud Tasks when Mowjaz needs reliable, controlled background execution.

Good uses:

- Start transcription after upload.
- Generate social posts after credit reservation.
- Run image generation.
- Process RFQ summaries.
- Retry provider calls.
- Limit third-party provider call rate.

Why it matters:

- Jobs can be queued.
- Retry behavior can be controlled.
- Dispatch rate can be limited.
- It helps prevent provider cost spikes.

Important:

- Job handlers must be idempotent because retries can happen.
- Expensive work should reserve credits before task creation.
- Jobs should have maximum retry counts.

### 5.4 Cloud Run Jobs: Heavy Work

Use Cloud Run Jobs for batch work that starts, runs, and exits.

Good uses:

- FFmpeg rendering.
- Large export jobs.
- Batch transcription orchestration.
- Subtitle generation.
- Creating video summaries.
- Bulk content generation for a project.

Why not only Cloud Tasks?

- Cloud Tasks is good for dispatching work.
- Cloud Run Jobs is better for heavier processing units that may need more CPU, memory, or job-style execution.

### 5.5 Workflows: Multi-Step Orchestration

Use Workflows later when a process has many steps and needs clearer orchestration.

Good examples:

- Video upload -> transcribe -> retrieve brand -> suggest reels -> render selected reels -> send approval.
- RFQ creation -> collect fields -> anonymize -> send to agencies -> collect questions -> route answers -> receive quote -> reveal identity after acceptance.

MVP rule:

- Start with backend state + Cloud Tasks.
- Add Workflows when the number of steps becomes difficult to manage in code.

### 5.6 Cloud SQL PostgreSQL + pgvector

Use Cloud SQL for PostgreSQL as the main database.

Store:

- Users.
- Workspaces.
- Roles.
- Brand profiles.
- Projects.
- Content.
- RFQs.
- Credit balances.
- Usage events.
- Audit logs.
- Provider cost versions.

Use `pgvector` for MVP vector search.

Store:

- Brand profile embeddings.
- Approved example embeddings.
- Service catalog embeddings.
- RFQ requirement embeddings.
- Content library embeddings.

MVP recommendation:

- Use PostgreSQL + pgvector first.
- Move to Qdrant or another vector database only if retrieval scale or performance requires it.

### 5.7 Cloud Storage

Use Cloud Storage for:

- Original uploaded videos, audio, PDFs, and documents.
- Extracted audio.
- Generated subtitles.
- Generated images.
- Rendered reels.
- Presentation exports.
- Final downloadable assets.

Controls:

- Buckets should be private.
- Use signed URLs for uploads and downloads.
- Use lifecycle rules for temporary files.
- Do not expose storage paths directly.

### 5.8 Secret Manager

Use Secret Manager for:

- AI provider API keys.
- Canva API credentials.
- Payment provider keys.
- Database credentials if needed.
- Internal webhook secrets.

Rules:

- No API key in frontend code.
- Separate dev/staging/production secrets.
- Rotate provider keys.
- Limit service account access.

---

## 6. User Request Flow

```mermaid
sequenceDiagram
    participant U as User
    participant WEB as Web App
    participant API as Cloud Run API
    participant DB as Cloud SQL
    participant T as Cloud Tasks
    participant W as Cloud Run Worker/Job
    participant AI as AI Providers

    U->>WEB: Request generation
    WEB->>API: Submit request
    API->>DB: Check role, plan, credits
    API-->>WEB: Show estimated credits
    U->>WEB: Confirm
    WEB->>API: Confirm job
    API->>DB: Reserve credits and create job
    API->>T: Queue job
    T->>W: Dispatch work
    W->>AI: Call selected providers
    AI-->>W: Return result
    W->>DB: Save output, cost, usage, status
    WEB->>API: Poll or subscribe for status
    API-->>WEB: Output ready for review
```

Key rule:

> The user request should return quickly. Expensive work should run in background jobs after credits are reserved.

---

## 7. Media Upload Flow

```mermaid
flowchart TD
    A[User selects file] --> B[Cloud Run API checks plan limits]
    B --> C[API creates signed upload URL]
    C --> D[User uploads directly to Cloud Storage]
    D --> E[Storage event through Eventarc or Pub/Sub]
    E --> F[Cloud Run function or API handler creates processing job]
    F --> G[Cloud Tasks queues job]
    G --> H[Cloud Run Job extracts audio/text]
    H --> I[Speech/document provider]
    I --> J[Transcript or extracted text saved to Cloud SQL]
    J --> K[Ready for output selection]
```

Why direct upload to Cloud Storage:

- Large files should not pass through the web backend.
- It is more reliable.
- It reduces API memory and timeout risk.
- It keeps file handling cleaner.

---

## 8. Media Generation Flow

```mermaid
flowchart TD
    A[User selects outputs] --> B[API estimates credits]
    B --> C{Enough credits and within plan limits?}
    C -->|No| D[Ask user to reduce scope, top up, or upgrade]
    C -->|Yes| E[Reserve credits]
    E --> F[Queue generation jobs]

    F --> G[Speech/document result]
    G --> H[BGE-M3 retrieves brand knowledge]
    H --> I[Qwen creates posts, article, slides, or reel plan]

    I --> J{Output type}
    J -->|Reel/video| K[Cloud Run Job + FFmpeg]
    J -->|Image| L[FLUX or Gemini Flash Image]
    J -->|Presentation/design| M[Mowjaz templates or Canva]
    J -->|Text| N[Save draft]

    K --> O[Save output]
    L --> O
    M --> O
    N --> O
    O --> P[Review and approval]
```

---

## 9. RFQ Flow

```mermaid
flowchart TD
    A[User asks for service] --> B[Cloud Run API]
    B --> C[Cheap classifier detects service type]
    C --> D[BGE-M3 retrieves service requirements]
    D --> E[Qwen asks missing questions]
    E --> F{Required fields complete?}
    F -->|No| E
    F -->|Yes| G[API creates RFQ summary]
    G --> H[Customer reviews and approves]
    H --> I[Backend anonymizes RFQ]
    I --> J[Mowjaz Agency Portal sees anonymized request]
    J --> K[Agency asks question or sends quote]
    K --> L[API routes question/quote]
    L --> M[Customer accepts quote]
    M --> N[Backend reveals approved agency contact]
    N --> O[Final summary and audit log]
```

Serverless services involved:

- Cloud Run API for RFQ state.
- Cloud SQL for source of truth.
- Cloud Tasks for async notifications and summaries.
- Secret Manager for external API credentials.
- Cloud Logging/Audit Logs for reveal events.

Important:

- RFQ identity reveal must be controlled in backend code.
- Hidden identity fields must not be sent to the frontend before acceptance.

---

## 10. Recommended MVP Service Layout

| Service | Type | Purpose |
|---|---|---|
| `mowjaz-api` | Cloud Run service | Main FastAPI backend |
| `mowjaz-worker` | Cloud Run service | Handles queued short/medium async jobs |
| `mowjaz-render-job` | Cloud Run Job | FFmpeg rendering and large exports |
| `mowjaz-upload-event` | Cloud Run function | Handles Cloud Storage upload events |
| `mowjaz-scheduled-maintenance` | Cloud Run Job or Cloud Scheduler trigger | Cleanup, usage reports, cost checks |
| `mowjaz-db` | Cloud SQL PostgreSQL | Application database and pgvector |
| `mowjaz-assets` | Cloud Storage | Uploaded/generated files |
| `mowjaz-tasks` | Cloud Tasks queues | Controlled job dispatch |

Suggested queues:

| Queue | Purpose |
|---|---|
| `transcription` | Speech/document processing |
| `generation` | Text/image/content generation |
| `rendering` | Trigger render jobs |
| `rfq` | RFQ summaries, notifications, quote routing |
| `notifications` | Email/admin/user notifications |

---

## 11. Security Controls

Use these controls from day one:

- Private Cloud Storage buckets.
- Signed upload/download URLs.
- Service accounts per service.
- Least-privilege IAM.
- Secret Manager for provider keys.
- Cloud Run services with private/internal endpoints where possible.
- Cloud Armor or equivalent protection for public APIs if needed.
- Audit logs for admin actions and RFQ identity reveal.
- Cloud Logging and Monitoring alerts.
- Budget alerts by project and provider.
- No provider API keys in frontend.
- No customer/agency hidden identity sent to unauthorized frontend views.

### Service Account Separation

| Service account | Access |
|---|---|
| API service account | Database, task creation, signed URLs, limited secrets |
| Worker service account | Read queued job data, call providers, update job status |
| Render job service account | Read source files, write generated outputs |
| Upload function service account | Read storage event metadata, create processing job |
| Admin/reporting service account | Read usage/cost reports, no provider key access unless required |

---

## 12. Cost and Usage Controls

Serverless can still become expensive without controls.

Required controls:

- Preflight credit estimation before jobs.
- Credit reservation before provider calls.
- Maximum file size by plan.
- Maximum source duration by plan.
- Maximum output count per job.
- Maximum concurrent jobs per workspace.
- Cloud Run maximum instances.
- Cloud Tasks dispatch rate limits.
- Retry limits.
- Provider spend alerts.
- Daily usage anomaly alerts.
- Separate production and staging quotas.

The architecture must protect Mowjaz from:

- A user uploading very large media.
- A loop creating unlimited generations.
- A provider retry storm.
- A bug rendering the same video repeatedly.
- Agency RFQ spam.
- Unexpected AI provider price changes.

---

## 13. Region Recommendation

Choose one primary Google Cloud region for the MVP.

Recommended candidates:

- **Doha, Qatar (`me-central1`)**
- **Dammam, Saudi Arabia (`me-central2`)**

Selection should depend on:

- Service availability.
- Customer data requirements.
- Latency to Kuwait and GCC users.
- Cloud SQL availability.
- Cloud Run availability.
- Storage availability.
- AI provider network latency.
- Enterprise procurement expectations.

Important:

- Keep the database, storage, API, and queues in the same region where possible.
- Avoid spreading MVP infrastructure across many regions unless required.
- Multi-region/disaster recovery can be planned later.

---

## 14. What Not To Do

Do not build the MVP as:

- Only n8n workflows.
- Only Cloud Run functions.
- A Kubernetes cluster from day one.
- A monolith that processes uploaded videos inside the user HTTP request.
- A system where the model decides credits, privacy, or approval.
- A frontend that receives hidden RFQ identity fields and "just hides them."
- Unlimited usage without credit reservation.

The correct model:

```text
Cloud Run API controls the product.
Cloud Tasks queues expensive work.
Cloud Run Jobs process heavy media.
Cloud SQL stores truth.
Cloud Storage stores files.
Workers call replaceable AI providers.
```

---

## 15. Architecture Milestones

These are coarse architecture milestones. The detailed backend build order lives in `15-mowjaz-Backend-Quick-Start-Implementation-Plan.md`.

### Early Parallel Track: Model Benchmark and Provider Decision

Start this immediately after project setup.

- Local/dev benchmark harness.
- Test dataset for Kuwaiti Arabic STT, writing, retrieval, image, presentation, and rendering.
- Provider adapters for benchmark candidates.
- Cost comparison using current provider rates.
- Approved provider decision before production generation flow.

This track does not need to wait for the full platform. It informs which providers the backend will connect to later.

### Milestone 1: Core Platform and Controls

- Cloud Run API.
- Cloud SQL PostgreSQL.
- Cloud Storage.
- Secret Manager.
- Basic auth and workspace model.
- Credit ledger.
- Upload signed URLs.
- Rate limits.
- Budget alerts.
- Tenant isolation tests.

### Milestone 2: Async AI Jobs

- Cloud Tasks queues.
- Worker service.
- Provider routing.
- Usage events.
- Credit reservation and reconciliation.
- Basic model output audit trail.
- Cloud Monitoring dashboards.

### Milestone 3: Media Processing

- Upload event handler.
- Audio extraction.
- Transcription jobs.
- FFmpeg render jobs.
- Subtitle generation.
- Content library.

### Milestone 4: RFQ and Mowjaz Agency Portal

- RFQ state machine.
- Service catalog retrieval.
- Mowjaz Agency Portal.
- Anonymized RFQ views.
- Quote routing.
- Identity reveal audit logs.

### Milestone 5: Launch Hardening

- Backup and restore process.
- Security review.
- Load testing.

---

## 16. Final Recommendation

Yes, Mowjaz should use serverless architecture on Google Cloud.

But the right version is:

- **Cloud Run services** for the core backend.
- **Cloud Tasks** for controlled async work.
- **Cloud Run Jobs** for heavy media/render/export work.
- **Cloud Run functions** only for small triggers.
- **Cloud SQL PostgreSQL + pgvector** for application data and MVP vector search.
- **Cloud Storage** for files.
- **Secret Manager, IAM, logging, monitoring, and budget alerts** for security and control.

This gives Mowjaz the benefits of serverless without losing product control.

---

## 17. References

- Cloud Run overview: <https://cloud.google.com/run/docs/overview/what-is-cloud-run>
- Cloud Run functions overview: <https://cloud.google.com/functions/docs/concepts/overview>
- Cloud Tasks overview: <https://cloud.google.com/tasks/docs/dual-overview>
- Workflows overview: <https://cloud.google.com/workflows/docs/overview>
- Cloud SQL PostgreSQL extensions and pgvector: <https://cloud.google.com/sql/docs/postgres/extensions>
- Cloud Run locations: <https://cloud.google.com/run/docs/locations>
- Cloud SQL PostgreSQL locations: <https://cloud.google.com/sql/docs/postgres/locations>
- Cloud Storage locations: <https://cloud.google.com/storage/docs/locations>
