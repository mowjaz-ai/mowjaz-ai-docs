# Mowjaz Backend Quick Start Implementation Plan

## What To Start First, Why, and How

**Purpose:** Give the backend team a clear starting sequence for building Mowjaz.
**Audience:** Backend developers, AI engineers, DevOps/cloud partner, and product owner.
**Based on:** `11-mowjaz-AI-Models-and-Deployment-Brief.md`, `12-mowjaz-Pricing-Usage-Guardrails-and-Security-Brief.md`, `13-mowjaz-Google-Cloud-Serverless-Architecture-Brief.md`, and `14-mowjaz-Database-Tables-Design.md`
**Last reviewed:** June 28, 2026.

This is not a full backlog. It is the recommended build order for the first backend foundation.

Important distinction:

- **MVP logic foundation** means the first working slice that proves Mowjaz can control users, credits, jobs, provider calls, generated content, and audit logs.
- **MVP release scope** means everything required before customers can use the product safely.

The foundation should be built first, but the planned MVP should not be released until the required release scope is complete.

---

## 1. Short Answer

Start with a **thin but safe vertical slice**:

1. FastAPI backend on Cloud Run.
2. Local model benchmark and provider decision.
3. PostgreSQL schema and migrations.
4. Workspace/user/role model.
5. Plans, credits, and reservation ledger.
6. Signed upload flow to Cloud Storage.
7. Cloud Tasks queue and worker.
8. AI job model and mock provider interface.
9. Provider router with the selected first provider.
10. One simple generation flow end to end.
11. Audit logs and admin usage view.

Do not start by building every model, every RFQ feature, every reel feature, or every Canva integration at the same time.

The first real milestone should prove:

> A user can create a workspace, receive credits, upload a file, request a generation, reserve credits, run a background job, store output, charge/refund credits, and see the result in history.

This milestone proves the core logic. It is not the full release MVP.

---

## 2. Why This Order

Mowjaz has three dangerous areas:

- Cost can run away if credits/reservations are not built.
- Privacy can fail if workspace/RFQ rules are weak.
- AI workflows can become messy if jobs/providers are not tracked.

So the backend should not start with fancy generation.

Start with the control layer:

```mermaid
flowchart TD
    A[Project setup] --> B[Local model benchmark]
    A --> C[Database schema]
    B --> D[Provider decision]
    C --> E[Auth and workspace]
    E --> F[Plans and credits]
    F --> G[Uploads and storage]
    G --> H[Job queue and workers]
    H --> I[Mock provider interface]
    D --> J[Provider router]
    I --> J
    J --> K[First generation flow]
    K --> L[Approval and content history]
    L --> M[RFQ and advanced media]
```

This lets Mowjaz complete the rest of the MVP without rebuilding the product foundation.

---

## 3. Recommended MVP Stack

| Layer | Recommended starting choice |
|---|---|
| Backend framework | Python + FastAPI |
| Runtime | Cloud Run service |
| Database | Cloud SQL PostgreSQL |
| Migrations | Alembic |
| ORM/data access | SQLAlchemy 2.x or SQLModel |
| Vector search | pgvector |
| File storage | Cloud Storage |
| Async queue | Cloud Tasks |
| Heavy jobs | Cloud Run Jobs |
| Secrets | Secret Manager |
| Logs/metrics | Cloud Logging and Monitoring |
| Auth | Managed auth or JWT-based provider; keep provider replaceable |
| Payments/billing later | Stripe or manual invoicing, after credit ledger exists |

Important:

- Build the internal credit ledger before integrating external billing.
- Build the local benchmark before connecting the first real production provider.
- Build provider routing before adding many AI providers.
- Build one generation workflow before adding reels, RFQ, Canva, and presentations.
- Treat later phases as release requirements, not optional ideas, when they are part of the promised MVP.

---

## 4. First Vertical Slice

Build this before expanding:

```mermaid
sequenceDiagram
    participant U as User
    participant API as FastAPI
    participant DB as PostgreSQL
    participant Q as Cloud Tasks
    participant W as Worker
    participant LLM as LLM Provider

    U->>API: Create workspace and brand profile
    API->>DB: Save workspace, member, brand
    U->>API: Request 3 social posts
    API->>DB: Estimate and reserve credits
    API->>Q: Queue generation job
    Q->>W: Dispatch job
    W->>LLM: Generate posts
    LLM-->>W: Return posts
    W->>DB: Save content, usage, ai_request
    W->>DB: Charge/release credits
    U->>API: View generated content
```

This proves:

- Tenant isolation.
- Credit reservation.
- Background jobs.
- Provider routing.
- Usage logging.
- Content storage.

Do this first.

---

## 5. Phase 0: Project Setup

### Goal

Create the backend repo foundation.

### Build

- FastAPI app.
- Health endpoint.
- Environment configuration.
- Structured logging.
- Error handling pattern.
- Alembic migrations.
- Local Docker setup.
- Basic CI checks.
- Deployment target for Cloud Run.

### First endpoints

| Endpoint | Purpose |
|---|---|
| `GET /health` | Service health |
| `GET /version` | Build/version info |
| `GET /ready` | Database readiness |

### Done When

- App runs locally.
- App connects to local PostgreSQL.
- Migrations run from empty database.
- App can be deployed to a Cloud Run dev environment.

---

## 6. Phase 1: Local Model Benchmark and Provider Decision

### Goal

Test candidate models and providers before Mowjaz commits to the first production provider.

This phase should start immediately after project setup and can run in parallel with the backend foundation work. It is not a public feature.

Important:

- "Local test" means the backend team runs the benchmark harness locally.
- Some candidates can run fully local if hardware is available.
- Some candidates, especially STT and managed image providers, will still be called through APIs.
- The decision should come from benchmark results, not preference or hype.

### Build

- Benchmark runner script or small internal command.
- Shared test dataset folder.
- Prompt templates for each tested task.
- Provider adapter stubs for each candidate.
- Scoring sheet or JSON report.
- Cost calculator using current provider rates.

### Test Datasets

| Area | Minimum local/dev test set |
|---|---|
| Kuwaiti Arabic STT | 10-20 real audio/video samples with human-corrected transcripts |
| Social posts | 10 brand briefs with Arabic, English, and bilingual output requests |
| RFQ questions | 10 service requests with expected required fields |
| RAG retrieval | Brand rules, service catalog rows, and approved examples |
| Image generation | 10 campaign prompts with brand constraints |
| Presentation generation | 5 source documents with expected slide outlines |

### Candidate Tests

| Capability | What to compare |
|---|---|
| STT | Google STT, Deepgram, Azure, Groq Whisper baseline |
| Writing/chat | Qwen3-32B, Jais benchmark, one managed fallback if needed |
| Classification | Llama 3.1 8B Instant or smaller Qwen |
| Embeddings | BGE-M3 quality, speed, storage size, pgvector query behavior |
| Image | FLUX.1-schnell and current managed Gemini image option |
| Rendering | FFmpeg template output, subtitles, logo placement, aspect ratios |

### Decision Output

The backend team should produce a short benchmark report:

| Decision | Required output |
|---|---|
| First STT provider | Winner, fallback, cost per media hour, quality notes |
| First writing model | Winner, fallback, Arabic/English quality notes |
| First embedding setup | BGE-M3 dimension, chunk size, pgvector index choice |
| First image provider | Winner, fallback, cost per image, quality notes |
| Provider routing | Which provider is used for each MVP action |
| Pricing input | Estimated provider cost used by credit estimator |

### Done When

- Benchmark runner can run from a developer machine.
- Results are stored in a repeatable report.
- The selected providers are added to `model_providers` and `model_catalog`.
- Provider prices are added to `provider_price_versions`.
- The team has approved which provider is used in the first real generation flow.

---

## 7. Phase 2: Identity, Workspace, Roles, and Minimal Brand Profile

### Goal

Make every future record tenant-safe.

### Build Tables

- `workspaces`
- `users`
- `workspace_members`
- `roles`
- `permissions`
- `role_permissions`
- `brand_profiles` with basic brand voice, language, colors, logo reference, and forbidden terms. RAG tables come later.

### Build APIs

| Endpoint | Purpose |
|---|---|
| `POST /workspaces` | Create workspace |
| `GET /workspaces/current` | Current workspace context |
| `GET /workspaces/{id}/members` | List members |
| `POST /workspaces/{id}/members` | Invite/add member |
| `PATCH /workspaces/{id}/members/{member_id}` | Update role/status |

### Backend Rules

- Every request must resolve current user.
- Every workspace endpoint must check membership.
- Every workspace-scoped query must filter by `workspace_id`.
- Backend must enforce role permissions, not frontend only.

### Done When

- User can belong to one or more workspaces.
- Role checks work.
- A user from Workspace A cannot read Workspace B.
- Audit event is written when membership/role changes.

---

## 8. Phase 3: Plans, Credits, and Reservations

### Goal

Prevent cost leaks before any AI provider is connected.

### Build Tables

- `plans`
- `plan_limits`
- `subscriptions`
- `credit_balances`
- `credit_transactions`
- `job_reservations`
- `usage_events`
- `provider_price_versions`

### Build APIs

| Endpoint | Purpose |
|---|---|
| `GET /billing/plan` | Current plan and limits |
| `GET /billing/credits` | Current available/reserved credits |
| `GET /billing/transactions` | Credit history |
| `POST /billing/estimate` | Estimate credits for a proposed job |
| `POST /billing/reservations` | Reserve credits before job |
| `POST /billing/reservations/{id}/release` | Release unused reservation |

### Implement Services

- `CreditEstimator`
- `CreditLedger`
- `PlanLimitChecker`
- `UsageRecorder`

### Required Credit Logic

```text
available_credits =
granted_credits
- charged_credits
- reserved_credits
- expired_credits
```

### Done When

- Backend can grant credits to a workspace.
- Backend can estimate a job.
- Backend can reserve credits.
- Backend blocks a job if credits are insufficient.
- Backend can charge actual credits and release unused credits.
- All credit movements are visible in `credit_transactions`.

Do not connect expensive AI providers before this is done.

---

## 9. Phase 4: Uploads and Storage

### Goal

Let users upload source files safely without pushing large files through the API.

### Build Tables

- `projects`
- `source_files`
- `generated_assets`

### Build APIs

| Endpoint | Purpose |
|---|---|
| `POST /projects` | Create project |
| `POST /uploads/sign` | Create signed Cloud Storage upload URL |
| `POST /uploads/complete` | Confirm upload and create `source_files` row |
| `GET /projects/{id}/files` | List project files |
| `GET /assets/{id}/download-url` | Create signed download URL |

### Rules

- Check plan file size before creating upload URL.
- Store file metadata in `source_files`.
- Keep Cloud Storage buckets private.
- Use signed URLs.
- Do not expose raw bucket paths to users.
- Mark file as `uploaded`, then `queued`, then `processing`, then `ready`.

### Done When

- User can upload a PDF/audio/video into private storage.
- Metadata is saved in DB.
- User can see uploaded file in a project.
- Backend can generate a short-lived download URL.

---

## 10. Phase 5: Jobs, Queue, and Workers

### Goal

Move slow or expensive work out of user requests.

### Build Tables

- `ai_jobs`
- `ai_job_steps`
- `ai_requests`
- `audit_events`
- `security_events`

### Build Services

- Cloud Tasks queue.
- Worker Cloud Run service.
- Job status updater.
- Retry/idempotency handling.

### Build APIs

| Endpoint | Purpose |
|---|---|
| `POST /jobs` | Create job after reservation |
| `GET /jobs/{id}` | Job status |
| `POST /internal/tasks/jobs/{id}/run` | Cloud Tasks worker handler |
| `POST /internal/jobs/{id}/complete` | Internal completion hook if needed |

### Worker Rule

Every worker execution should:

1. Load job.
2. Verify workspace and reservation.
3. Check idempotency.
4. Run step.
5. Record `ai_job_steps`.
6. Record `usage_events`.
7. Charge/release credits.
8. Update job status.
9. Write audit/security event if needed.

### Done When

- A job can be queued.
- Worker can process it.
- Failed job retries are limited.
- The same task can be retried safely without double charging.
- Job status is visible to frontend.

---

## 11. Phase 6: Provider Router and First AI Flow

### Goal

Add the selected AI provider in a controlled, replaceable way.

### Build Tables

- `model_providers`
- `model_catalog`
- `prompt_templates`
- `ai_requests`

### Build Services

- `ModelRouter`
- `PromptRenderer`
- `ProviderClient` interface
- One provider client for the selected first LLM provider
- One embedding/retrieval interface placeholder

### First Flow Recommendation

Start with **text generation from user notes + brand profile**, not video rendering.

Example:

> User creates brand profile, adds notes, requests 3 social posts.

Why:

- Fast to build.
- Lower cost.
- Tests credits, jobs, model routing, prompts, content storage, and review.
- Does not require FFmpeg or video complexity yet.

### Build APIs

| Endpoint | Purpose |
|---|---|
| `POST /brand-profile` | Create/update brand profile |
| `POST /generate/social-posts/estimate` | Estimate credits |
| `POST /generate/social-posts` | Reserve credits and start job |
| `GET /content` | List generated content |
| `GET /content/{id}` | View content item |

Example estimate request:

```json
{
  "source_type": "notes",
  "notes": "Announce our new Ramadan catering package.",
  "language": "arabic_kuwaiti_and_english",
  "output_count": 3,
  "tone": "premium_marketing",
  "include_hashtags": true
}
```

Example estimate response:

```json
{
  "estimated_credits": 14,
  "reservation_expires_in_seconds": 900,
  "included_steps": ["brand_context", "copy_generation", "safety_check"],
  "can_start": true
}
```

Example start response:

```json
{
  "job_id": "uuid",
  "reservation_id": "uuid",
  "status": "queued",
  "reserved_credits": 14
}
```

### Done When

- User can request 3 posts.
- Backend estimates credits.
- User confirms.
- Credits are reserved.
- Job runs in worker.
- Provider call is recorded in `ai_requests`.
- Usage is recorded.
- Credits are charged/released.
- Generated posts are stored in `content_items` and `content_versions`.

---

## 12. Phase 7: Brand Knowledge and BGE-M3 Retrieval

### Goal

Make outputs brand-aware without sending the entire workspace history to the LLM.

### Build Tables

- `brand_assets`
- `knowledge_sources`
- `knowledge_chunks`
- `knowledge_embeddings`

### Build Services

- `KnowledgeIndexer`
- `EmbeddingClient`
- `RetrievalService`
- pgvector search query.

### First Retrieval Use Case

When generating social posts:

1. Pull brand profile.
2. Chunk relevant brand examples.
3. Generate embeddings with BGE-M3.
4. Store embeddings in pgvector.
5. For a user request, retrieve top relevant chunks.
6. Send only those chunks to Qwen.

### Done When

- Brand profile and approved examples can be embedded.
- Retrieval returns only current workspace knowledge.
- Generated output uses retrieved brand snippets.
- `ai_requests` records which knowledge source IDs were used.

---

## 13. Phase 8: Content Review and Approval

### Goal

Make generated outputs reviewable and controllable.

### Build Tables

- `content_items`
- `content_versions`
- `approval_requests`
- `approval_actions`
- `content_comments`

### Build APIs

| Endpoint | Purpose |
|---|---|
| `GET /content` | Content library |
| `POST /content/{id}/submit-review` | Send for approval |
| `POST /approvals/{id}/approve` | Approve |
| `POST /approvals/{id}/reject` | Reject |
| `POST /approvals/{id}/request-changes` | Request edits |
| `POST /content/{id}/comments` | Comment |

### Done When

- Creator can generate but not approve if role does not allow it.
- Approver can approve/reject/request changes.
- Approval actions are stored.
- Content status changes correctly.
- Audit events are written.

---

## 14. Phase 9: Media Processing

### Goal

Add video/audio/PDF processing after the core job and credit system is safe.

### Build Features

- Audio extraction.
- Speech-to-text provider integration.
- Transcript storage.
- PDF text extraction.
- Reel candidate planning.
- Basic render job with FFmpeg.
- Subtitle file generation.

### Suggested Order

1. PDF/document extraction.
2. Audio transcription.
3. Video transcription.
4. Audio-to-audiogram.
5. Video-to-reel rendering.
6. PDF-to-presentation/video summary.

Why:

- PDF and audio are simpler than full video rendering.
- Transcription validates media jobs and provider cost tracking.
- Rendering should come after workers and storage are reliable.

### Done When

- User can upload audio/video/PDF.
- Backend checks limits.
- Source is processed in background.
- Transcript or extracted text is stored.
- User can generate content from it.
- Credits are charged by source minutes/pages and output type.

---

## 15. Phase 10: RFQ and Mowjaz Agency Portal

### Goal

Build RFQ only after core privacy, roles, and audit logs are proven.

### Build Tables

- `agencies`
- `agency_users`
- `service_catalog`
- `service_required_fields`
- `rfq_requests`
- `rfq_identity_links`
- `rfq_questions`
- `rfq_quotes`
- `rfq_events`

### Build APIs

Customer:

| Endpoint | Purpose |
|---|---|
| `POST /rfqs/estimate` | Estimate RFQ credits |
| `POST /rfqs` | Create RFQ draft |
| `POST /rfqs/{id}/submit` | Submit after customer approval |
| `GET /rfqs/{id}/quotes` | View quotes |
| `POST /rfqs/{id}/quotes/{quote_id}/accept` | Accept quote |

Agency:

| Endpoint | Purpose |
|---|---|
| `GET /agency/rfqs` | View anonymized RFQs |
| `POST /agency/rfqs/{id}/questions` | Ask question |
| `POST /agency/rfqs/{id}/quotes` | Submit quote |

### Backend Privacy Rules

- Customer identity stored only in `rfq_identity_links`.
- Agency identity hidden from customer before acceptance.
- Agency API never returns customer identity before reveal.
- Customer API never returns agency identity before acceptance.
- Reveal is a backend state transition with audit log.

### Done When

- User can create RFQ draft.
- AI asks required questions from service catalog.
- Customer reviews and submits.
- Agency sees anonymized request.
- Agency submits quote.
- Customer accepts quote.
- Backend reveals approved contact.
- Full audit trail exists.

---

## 16. Phase 11: Admin Dashboard APIs

### Goal

Give Mowjaz team visibility and control.

### Build APIs

| Endpoint | Purpose |
|---|---|
| `GET /admin/workspaces` | Workspace list/status |
| `GET /admin/usage` | Usage by workspace/provider/model |
| `GET /admin/jobs` | Failed/running jobs |
| `POST /admin/workspaces/{id}/pause` | Pause workspace |
| `POST /admin/credits/grant` | Manual credit grant |
| `POST /admin/providers/{id}/disable` | Disable provider |
| `GET /admin/rfqs` | RFQ monitoring |
| `GET /admin/audit-events` | Audit search |

### Done When

- Admin can see credit usage.
- Admin can see provider cost.
- Admin can pause suspicious workspace.
- Admin can disable provider.
- Admin can review RFQ identity reveal events.
- All admin actions are logged.

## 17. Suggested Initial Seed Data

Seed the database with:

### Plans

- `starter`
- `growth`
- `business`
- `enterprise`

### Roles

- `workspace_owner`
- `brand_manager`
- `content_creator`
- `content_approver`
- `viewer`
- `mowjaz_admin`

### Providers

Seed provider candidates with status `benchmarking`. Change only the selected providers to `active` after Phase 1.

- `groq`
- `google`
- `deepgram`
- `azure`
- `fal`
- `canva`

### Models

Seed model candidates with status `benchmarking`. The benchmark report decides which model becomes the first production default.

- `qwen/qwen3-32b`
- `llama-3.1-8b-instant`
- `BAAI/bge-m3`
- `google-stt-ar-kw`
- `deepgram-nova-3-multilingual`
- `azure-speech-ar-kw`
- `flux-1-schnell`

### Service Catalog Examples

- `banner_printing`
- `social_media_design`
- `event_video`
- `photography`
- `presentation_design`

---

## 18. Engineering Rules

Backend team should follow these rules:

- All workspace data must be scoped by `workspace_id`.
- Do not trust frontend role checks.
- Do not run provider calls before credit reservation.
- Do not charge credits twice on retry.
- All Cloud Tasks handlers must be idempotent.
- All provider calls must write `ai_requests`.
- All costed actions must write `usage_events`.
- All important user/admin actions must write `audit_events`.
- Hidden RFQ identity fields must not be returned to unauthorized APIs.
- Provider API keys must be loaded from Secret Manager.
- Do not store raw secrets in PostgreSQL.

---

## 19. What Not To Start With

Avoid starting with:

- Full reel editor.
- Complex AI agents.
- All providers at once.
- Canva integration first.
- RFQ marketplace first.
- Full Admin Dashboard first.
- Kubernetes.
- n8n as the source of truth.
- Public pricing before pilot usage logs.

These are not optional if they are part of the promised MVP. They should come after the control layer is working, because starting with them first creates cost, privacy, and workflow risk.

---

## 20. Two-Week Backend Foundation Sprint Suggestion

### Week 1

- FastAPI skeleton.
- PostgreSQL + Alembic.
- Workspaces/users/roles.
- Plans/credits schema.
- Credit grant/reserve/charge/release services.
- Basic audit events.
- Start Phase 1 model benchmark dataset and harness in parallel.

### Week 2

- Projects and source files.
- Signed upload URL.
- Cloud Tasks local/dev pattern.
- `ai_jobs`, `ai_job_steps`, `ai_requests`.
- First worker endpoint.
- Mock provider that generates fake social posts.
- End-to-end test of credit reservation and content creation.

After Week 2, use the Phase 1 benchmark results before connecting the real LLM provider to the production generation flow.

---

## 21. Definition of Done for Backend Foundation

The foundation is ready when:

- Migrations run cleanly from zero.
- Workspace isolation tests pass.
- Credit reservation tests pass.
- Retry does not double charge.
- Upload signed URL flow works.
- Cloud Tasks worker can process a job.
- A generated content item is stored and visible.
- AI request and usage event are stored.
- Audit log is written.
- Admin can inspect usage and credits.

Only then should Mowjaz expand into complex media generation and RFQ.

The first build should therefore stay focused on:

```text
Workspace + roles
Credits + reservations
Uploads + storage
Jobs + worker
Local model benchmark
Provider decision
Provider router
One simple generation flow
Content history
Audit logs
```

Then complete the MVP release scope:

```text
RAG with BGE-M3
Media processing
Reel rendering
RFQ privacy flow
Canva integration
Advanced Admin Dashboard
```

---

## 22. Definition of Done for MVP Release

The backend foundation is not the same as the public MVP release.

The MVP is ready to release only when:

- Workspace, users, roles, and permission checks are working.
- Brand profile and design preference data are stored and used in generation.
- Plans, credits, estimates, reservations, charges, refunds, and usage events are working.
- Uploads, source files, transcripts, and generated assets are stored privately.
- AI jobs, workers, provider routing, retries, and idempotency are working.
- At least one real generation flow works end to end.
- Content history, versions, comments, review, approval, reject, download, and share states are working.
- Media processing supports the promised MVP inputs and outputs.
- RFQ flow, anonymization, agency questions, quotes, acceptance, reveal, and audit are working.
- Mowjaz Agency Portal can receive and respond to anonymized RFQs.
- Admin Dashboard can monitor users, jobs, credits, provider usage, RFQs, security events, and manual credit actions.
- Security controls are in place: tenant isolation, private storage, signed URLs, Secret Manager, rate limits, malware scanning, audit logs, backups, and retention rules.
- Pricing and usage limits are configured from pilot data or approved launch assumptions.

Build the logic foundation first. Release the MVP only after the full release checklist is complete.
