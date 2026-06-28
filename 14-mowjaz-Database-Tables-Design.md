# Mowjaz Database Tables Design

## PostgreSQL, pgvector, Credits, AI Jobs, Content, RFQ, and Audit

**Purpose:** Define the first database design for Mowjaz.
**Audience:** Backend team, AI team, DevOps/cloud partner, and product owner.
**Based on:** `11-mowjaz-AI-Models-and-Deployment-Brief.md`, `12-mowjaz-Pricing-Usage-Guardrails-and-Security-Brief.md`, and `13-mowjaz-Google-Cloud-Serverless-Architecture-Brief.md`
**Last reviewed:** June 28, 2026.

This is a product database design, not a final migration file. The backend team should translate it into SQLAlchemy/Alembic or the selected migration tool.

---

## 1. Database Decision

Use **Cloud SQL for PostgreSQL** as the main source-of-truth database.

Use **pgvector** inside PostgreSQL for MVP vector search.

Move to Qdrant or another vector database later only if retrieval scale, speed, or filtering becomes a real bottleneck.

```mermaid
flowchart TD
    API[Cloud Run FastAPI Backend] --> DB[(Cloud SQL PostgreSQL)]
    DB --> CORE[Core product tables]
    DB --> BILLING[Credits and usage ledger]
    DB --> AI[AI jobs and provider calls]
    DB --> CONTENT[Content and approvals]
    DB --> RFQ[RFQ privacy and Mowjaz Agency Portal]
    DB --> VECTOR[pgvector knowledge embeddings]
    DB --> AUDIT[Audit and security logs]
```

---

## 2. Design Principles

The database must support:

- Multi-tenant workspaces.
- Strong role and permission checks.
- Credit reservations before expensive jobs.
- Actual usage reconciliation after jobs finish.
- AI provider switching.
- Files and generated assets.
- Brand memory and design preferences.
- RAG retrieval with embeddings.
- Content versions, review, and approval.
- RFQ anonymization and identity reveal.
- Admin dashboard monitoring.
- Audit logs for security, billing, approvals, and identity reveal.

Rules:

- Every customer-owned record should include `workspace_id`.
- Every agency-owned record should include `agency_id`.
- Hidden RFQ identity data should not be stored in the same table as the public/anonymized RFQ view.
- Credits should be ledger-based, not a single mutable number only.
- AI provider calls should be logged for cost, debugging, and audit.
- Use enums or constrained values for important states.
- Use soft deletion for important business records.
- Store timestamps in UTC.

---

## 3. Table Groups

| Group | Tables | Build priority |
|---|---|---|
| Identity and tenancy | `workspaces`, `users`, `workspace_members`, `roles`, `permissions`, `role_permissions` | MVP foundation |
| Plans and credits | `plans`, `plan_limits`, `subscriptions`, `credit_balances`, `credit_transactions`, `job_reservations`, `usage_events`, `provider_price_versions` | MVP foundation |
| Files and projects | `projects`, `source_files`, `media_transcripts`, `generated_assets` | MVP foundation |
| AI orchestration | `ai_jobs`, `ai_job_steps`, `ai_requests`, `prompt_templates`, `model_providers`, `model_catalog` | MVP foundation |
| Content workflow | `content_items`, `content_versions`, `approval_requests`, `approval_actions`, `content_comments` | MVP foundation |
| Audit and security | `audit_events`, `security_events`, `admin_actions`, `webhook_events` | MVP foundation |
| Brand and knowledge | `brand_profiles`, `brand_assets`, `knowledge_sources`, `knowledge_chunks`, `knowledge_embeddings` | Build minimal brand profile early; add RAG after first AI flow |
| RFQ and Mowjaz Agency Portal | `agencies`, `agency_users`, `service_catalog`, `service_required_fields`, `rfq_requests`, `rfq_identity_links`, `rfq_questions`, `rfq_quotes`, `rfq_events` | After core controls are proven |
| Optional Canva/design integration | `design_templates`, `canva_connections`, `canva_exports` | Later or enterprise add-on |

---

## 4. Identity and Tenancy

### 4.1 `workspaces`

Represents a customer/company workspace.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK | Workspace ID |
| `name` | text | Company/workspace name |
| `slug` | text unique | URL/admin identifier |
| `status` | enum | `active`, `paused`, `suspended`, `closed` |
| `default_language` | text | Example: `en`, `ar`, `ar-KW` |
| `region_preference` | text | Optional data residency preference |
| `created_at` | timestamptz |  |
| `updated_at` | timestamptz |  |
| `deleted_at` | timestamptz nullable | Soft delete |

### 4.2 `users`

Represents people who can log in.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK | User ID |
| `email` | citext unique | Case-insensitive email |
| `full_name` | text |  |
| `avatar_url` | text nullable |  |
| `status` | enum | `active`, `invited`, `disabled` |
| `auth_provider_id` | text nullable | External auth ID |
| `last_login_at` | timestamptz nullable |  |
| `created_at` | timestamptz |  |
| `updated_at` | timestamptz |  |

### 4.3 `workspace_members`

Connects users to workspaces.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `workspace_id` | UUID FK | `workspaces.id` |
| `user_id` | UUID FK | `users.id` |
| `role_id` | UUID FK | `roles.id` |
| `status` | enum | `active`, `invited`, `disabled` |
| `invited_by_user_id` | UUID FK nullable |  |
| `created_at` | timestamptz |  |
| `updated_at` | timestamptz |  |

Unique index:

- `(workspace_id, user_id)`

### 4.4 `roles`, `permissions`, `role_permissions`

Use role-based access control for content approval, RFQ, brand settings, admin actions, and exports.

Suggested roles:

- `workspace_owner`
- `brand_manager`
- `content_creator`
- `content_approver`
- `viewer`
- `mowjaz_admin`

Suggested permissions:

- `brand.manage`
- `content.create`
- `content.review`
- `content.approve`
- `content.download`
- `rfq.create`
- `rfq.approve_submit`
- `rfq.accept_quote`
- `workspace.manage_users`
- `credits.manage`
- `admin.view_usage`

---

## 5. Plans, Credits, and Usage

### 5.1 `plans`

Defines subscription tiers.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `code` | text unique | `starter`, `growth`, `business`, `enterprise` |
| `name` | text | Display name |
| `monthly_price_kwd` | numeric nullable | Null for custom enterprise |
| `included_monthly_credits` | integer | Monthly allowance |
| `is_public` | boolean | Public self-serve plan |
| `status` | enum | `draft`, `active`, `archived` |
| `created_at` | timestamptz |  |
| `updated_at` | timestamptz |  |

### 5.2 `plan_limits`

Stores hard plan limits.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `plan_id` | UUID FK | `plans.id` |
| `limit_key` | text | Example: `max_upload_mb`, `max_source_minutes`, `max_users` |
| `limit_value` | numeric |  |
| `unit` | text | `mb`, `minutes`, `count`, `gb` |
| `created_at` | timestamptz |  |

Suggested limits:

- `max_upload_mb`
- `max_source_minutes_per_file`
- `max_pdf_pages`
- `max_outputs_per_job`
- `max_concurrent_jobs`
- `max_users`
- `max_storage_gb`
- `max_rfqs_per_month`
- `max_agency_question_cycles`

### 5.3 `subscriptions`

Active plan per workspace.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `workspace_id` | UUID FK | `workspaces.id` |
| `plan_id` | UUID FK | `plans.id` |
| `status` | enum | `trialing`, `active`, `past_due`, `paused`, `canceled` |
| `billing_provider` | text nullable | Stripe, manual invoice, etc. |
| `billing_customer_id` | text nullable | External customer ID |
| `current_period_start` | timestamptz |  |
| `current_period_end` | timestamptz |  |
| `created_at` | timestamptz |  |
| `updated_at` | timestamptz |  |

### 5.4 `credit_balances`

Fast current balance view per workspace. The ledger remains the source of truth.

| Column | Type | Notes |
|---|---|---|
| `workspace_id` | UUID PK/FK | `workspaces.id` |
| `available_credits` | integer | Spendable credits |
| `reserved_credits` | integer | Held for running jobs |
| `lifetime_granted_credits` | integer | Optional reporting |
| `lifetime_charged_credits` | integer | Optional reporting |
| `updated_at` | timestamptz |  |

Rule:

```text
available_credits = granted - charged - reserved - expired
```

### 5.5 `credit_transactions`

Credit ledger. This is the financial control table.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `workspace_id` | UUID FK | `workspaces.id` |
| `type` | enum | `grant`, `reserve`, `charge`, `release`, `refund`, `expire`, `adjustment` |
| `amount` | integer | Positive or negative depending implementation |
| `balance_after_available` | integer | Snapshot after transaction |
| `balance_after_reserved` | integer | Snapshot after transaction |
| `related_job_id` | UUID FK nullable | `ai_jobs.id` |
| `related_reservation_id` | UUID FK nullable | `job_reservations.id` |
| `reason` | text | Human-readable reason |
| `created_by_user_id` | UUID FK nullable | User/admin/action |
| `created_at` | timestamptz |  |

Indexes:

- `(workspace_id, created_at)`
- `(related_job_id)`

### 5.6 `job_reservations`

Tracks preflight reservation before expensive jobs.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `workspace_id` | UUID FK |  |
| `job_id` | UUID FK nullable | Created before or after `ai_jobs` depending flow |
| `status` | enum | `estimated`, `reserved`, `running`, `charged`, `released`, `refunded`, `expired`, `failed_no_charge`, `failed_partial_charge` |
| `estimated_credits` | integer | User-facing estimate |
| `reserved_credits` | integer | Held credits |
| `charged_credits` | integer default 0 | Final charged credits |
| `released_credits` | integer default 0 | Returned credits |
| `estimate_payload` | jsonb | Inputs used in estimate |
| `expires_at` | timestamptz nullable | Reservation expiry |
| `created_at` | timestamptz |  |
| `updated_at` | timestamptz |  |

### 5.7 `usage_events`

Stores actual metered usage.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `workspace_id` | UUID FK |  |
| `user_id` | UUID FK nullable |  |
| `job_id` | UUID FK nullable |  |
| `product_area` | enum | `media_work`, `ai_chat`, `rfq`, `admin` |
| `action_type` | text | `transcription`, `image_generation`, `render`, etc. |
| `provider_id` | UUID FK nullable | `model_providers.id` |
| `model_id` | UUID FK nullable | `model_catalog.id` |
| `input_units` | numeric | Tokens, minutes, pages, images, etc. |
| `input_unit_type` | text | `tokens`, `minutes`, `pages`, `count`, `gb_days` |
| `output_units` | numeric nullable |  |
| `output_unit_type` | text nullable |  |
| `estimated_credits` | integer nullable |  |
| `reserved_credits` | integer nullable |  |
| `charged_credits` | integer nullable |  |
| `provider_cost_usd` | numeric nullable |  |
| `provider_cost_kwd` | numeric nullable |  |
| `status` | enum | `started`, `succeeded`, `failed`, `refunded`, `partial` |
| `metadata` | jsonb | Details and provider response metadata |
| `created_at` | timestamptz |  |

### 5.8 `provider_price_versions`

Stores provider prices with effective dates.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `provider_id` | UUID FK | `model_providers.id` |
| `model_id` | UUID FK nullable | `model_catalog.id` |
| `price_key` | text | `input_1m_tokens`, `output_1m_tokens`, `minute`, `image`, `render_minute` |
| `unit_price` | numeric | Price in the currency below |
| `currency` | text | Usually `USD`; keep provider rates versioned if currency changes |
| `effective_from` | timestamptz |  |
| `effective_to` | timestamptz nullable |  |
| `source_url` | text nullable | Provider pricing source |
| `created_at` | timestamptz |  |

---

## 6. Brand, Knowledge, and RAG

### 6.1 `brand_profiles`

Workspace brand memory.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `workspace_id` | UUID FK |  |
| `brand_name` | text |  |
| `industry` | text nullable |  |
| `description` | text nullable |  |
| `tone_of_voice` | text nullable |  |
| `language_preferences` | jsonb | English/Arabic/Kuwaiti preferences |
| `design_preferences` | jsonb | Style, colors, typography notes |
| `required_wording` | text[] | Disclaimers or required phrases |
| `forbidden_terms` | text[] | Claims/words to avoid |
| `status` | enum | `draft`, `active`, `archived` |
| `created_at` | timestamptz |  |
| `updated_at` | timestamptz |  |

### 6.2 `brand_assets`

Stores logo/font/color/source asset metadata.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `workspace_id` | UUID FK |  |
| `brand_profile_id` | UUID FK |  |
| `asset_type` | enum | `logo`, `font`, `color_palette`, `image`, `guideline_pdf`, `other` |
| `storage_uri` | text nullable | Cloud Storage URI |
| `public_label` | text | Display name |
| `metadata` | jsonb | Colors, file info, etc. |
| `created_at` | timestamptz |  |

### 6.3 `knowledge_sources`

Raw knowledge documents, service catalog sources, brand docs, uploaded references.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `workspace_id` | UUID FK nullable | Null for global Mowjaz service catalog |
| `source_type` | enum | `brand_profile`, `approved_example`, `service_catalog`, `document`, `rfq_history` |
| `title` | text |  |
| `storage_uri` | text nullable | If file-backed |
| `text_content` | text nullable | If text-backed |
| `visibility` | enum | `workspace`, `global`, `admin_only` |
| `status` | enum | `active`, `archived`, `processing_failed` |
| `created_at` | timestamptz |  |
| `updated_at` | timestamptz |  |

### 6.4 `knowledge_chunks`

Chunked text ready for embedding.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `knowledge_source_id` | UUID FK |  |
| `workspace_id` | UUID FK nullable | Copied for filtering |
| `chunk_index` | integer |  |
| `text` | text | Chunk text |
| `token_count` | integer nullable |  |
| `metadata` | jsonb | Page, section, language, tags |
| `created_at` | timestamptz |  |

### 6.5 `knowledge_embeddings`

Vector embeddings using BGE-M3 or future embedding model.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `knowledge_chunk_id` | UUID FK |  |
| `workspace_id` | UUID FK nullable | Required for tenant filtering |
| `embedding_model` | text | Example: `BAAI/bge-m3` |
| `embedding` | vector | pgvector column, dimension set by chosen embedding output |
| `created_at` | timestamptz |  |

Indexes:

- Vector index on `embedding`
- `(workspace_id)`
- `(knowledge_chunk_id)`

Important:

- Always filter by `workspace_id` or `visibility` before retrieval.
- Do not retrieve another tenant's brand data.

---

## 7. Files, Projects, and Media

### 7.1 `projects`

Groups uploads, outputs, and RFQ-related work.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `workspace_id` | UUID FK |  |
| `created_by_user_id` | UUID FK |  |
| `title` | text |  |
| `description` | text nullable |  |
| `project_type` | enum | `media_work`, `ai_chat`, `rfq`, `mixed` |
| `status` | enum | `draft`, `active`, `archived` |
| `created_at` | timestamptz |  |
| `updated_at` | timestamptz |  |

### 7.2 `source_files`

Original uploads and derived source files.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `workspace_id` | UUID FK |  |
| `project_id` | UUID FK nullable |  |
| `uploaded_by_user_id` | UUID FK |  |
| `file_type` | enum | `video`, `audio`, `pdf`, `document`, `image`, `other` |
| `original_filename` | text |  |
| `storage_uri` | text | Cloud Storage URI |
| `mime_type` | text |  |
| `size_bytes` | bigint |  |
| `duration_seconds` | integer nullable | Media only |
| `page_count` | integer nullable | PDF/doc only |
| `checksum_sha256` | text nullable | Duplicate/security check |
| `processing_status` | enum | `uploaded`, `queued`, `processing`, `ready`, `failed`, `archived` |
| `metadata` | jsonb | Dimensions, codec, etc. |
| `created_at` | timestamptz |  |

### 7.3 `media_transcripts`

Transcript and timestamps from video/audio.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `workspace_id` | UUID FK |  |
| `source_file_id` | UUID FK |  |
| `provider_id` | UUID FK nullable |  |
| `model_id` | UUID FK nullable |  |
| `language_detected` | text nullable | Example `ar-KW`, `en` |
| `transcript_text` | text | Full transcript |
| `segments` | jsonb | Timestamped segments and speaker data |
| `confidence` | numeric nullable | Provider confidence if available |
| `status` | enum | `draft`, `ready`, `corrected`, `failed` |
| `created_at` | timestamptz |  |
| `updated_at` | timestamptz |  |

### 7.4 `generated_assets`

Generated files: reels, images, PDFs, presentations, exports.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `workspace_id` | UUID FK |  |
| `project_id` | UUID FK nullable |  |
| `content_item_id` | UUID FK nullable |  |
| `asset_type` | enum | `reel`, `image`, `presentation`, `article_pdf`, `subtitle`, `audio`, `video_summary`, `canva_export`, `other` |
| `storage_uri` | text | Cloud Storage URI |
| `mime_type` | text |  |
| `size_bytes` | bigint nullable |  |
| `duration_seconds` | integer nullable |  |
| `metadata` | jsonb | Aspect ratio, dimensions, render settings |
| `created_by_job_id` | UUID FK nullable | `ai_jobs.id` |
| `created_at` | timestamptz |  |

---

## 8. AI Orchestration

### 8.1 `model_providers`

AI/media provider registry.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `code` | text unique | `groq`, `google`, `deepgram`, `azure`, `fal`, `canva` |
| `name` | text |  |
| `provider_type` | enum | `llm`, `stt`, `image`, `video`, `design`, `embedding`, `other` |
| `status` | enum | `active`, `disabled`, `benchmarking` |
| `config` | jsonb | Non-secret config only |
| `created_at` | timestamptz |  |

### 8.2 `model_catalog`

Model registry for replaceable providers.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `provider_id` | UUID FK | `model_providers.id` |
| `model_code` | text | Example: `qwen/qwen3-32b`, `BAAI/bge-m3` |
| `capability` | enum | `chat`, `classification`, `embedding`, `stt`, `image`, `vision`, `rerank` |
| `display_name` | text |  |
| `status` | enum | `active`, `disabled`, `benchmarking` |
| `metadata` | jsonb | Context length, language notes, etc. |
| `created_at` | timestamptz |  |

### 8.3 `prompt_templates`

Versioned prompts/instructions.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `name` | text | `generate_social_posts`, `rfq_collect_fields` |
| `version` | integer | Increment on changes |
| `template_text` | text | Prompt content |
| `schema_json` | jsonb nullable | Required structured output schema |
| `status` | enum | `draft`, `active`, `archived` |
| `created_by_user_id` | UUID FK nullable |  |
| `created_at` | timestamptz |  |

Unique index:

- `(name, version)`

### 8.4 `ai_jobs`

High-level jobs requested by users.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `workspace_id` | UUID FK |  |
| `project_id` | UUID FK nullable |  |
| `requested_by_user_id` | UUID FK |  |
| `job_type` | enum | `transcription`, `media_generation`, `image_generation`, `presentation_generation`, `reel_render`, `rfq`, `chat`, `export` |
| `status` | enum | `draft`, `estimated`, `queued`, `running`, `succeeded`, `failed`, `canceled`, `partial` |
| `request_payload` | jsonb | User request and options |
| `estimated_credits` | integer nullable |  |
| `reserved_credits` | integer nullable |  |
| `charged_credits` | integer nullable |  |
| `error_message` | text nullable |  |
| `created_at` | timestamptz |  |
| `started_at` | timestamptz nullable |  |
| `completed_at` | timestamptz nullable |  |

### 8.5 `ai_job_steps`

Sub-steps inside a job.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `job_id` | UUID FK | `ai_jobs.id` |
| `step_type` | enum | `extract_audio`, `transcribe`, `retrieve_context`, `generate_text`, `generate_image`, `render_video`, `export`, `notify` |
| `status` | enum | `queued`, `running`, `succeeded`, `failed`, `skipped` |
| `attempt_count` | integer | Retry count |
| `input_payload` | jsonb nullable |  |
| `output_payload` | jsonb nullable |  |
| `error_message` | text nullable |  |
| `started_at` | timestamptz nullable |  |
| `completed_at` | timestamptz nullable |  |

### 8.6 `ai_requests`

Individual provider/model calls.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `workspace_id` | UUID FK |  |
| `job_id` | UUID FK nullable |  |
| `job_step_id` | UUID FK nullable |  |
| `provider_id` | UUID FK |  |
| `model_id` | UUID FK nullable |  |
| `prompt_template_id` | UUID FK nullable |  |
| `prompt_version` | integer nullable |  |
| `request_summary` | text nullable | Avoid storing secrets |
| `input_tokens` | integer nullable |  |
| `output_tokens` | integer nullable |  |
| `media_seconds` | integer nullable |  |
| `status` | enum | `succeeded`, `failed`, `timeout`, `rate_limited` |
| `latency_ms` | integer nullable |  |
| `provider_request_id` | text nullable | Provider trace ID |
| `cost_usd` | numeric nullable |  |
| `metadata` | jsonb |  |
| `created_at` | timestamptz |  |

### 8.7 Example Row Lifecycle: Social Post Generation

When a user requests three social posts, the backend should create rows in this order:

| Step | Table | What is stored |
|---|---|---|
| 1 | `job_reservations` | Estimated and reserved credits for the request |
| 2 | `ai_jobs` | One parent generation job with status `queued` |
| 3 | `ai_job_steps` | Retrieval, writing, safety check, and save steps |
| 4 | `ai_requests` | Each provider/model call with model, prompt version, latency, tokens, and cost |
| 5 | `usage_events` | Actual token/image/render units and internal provider cost |
| 6 | `content_items` | The logical generated post set |
| 7 | `content_versions` | The generated text version ready for review |
| 8 | `credit_transactions` | Final charge and release of unused reserved credits |
| 9 | `audit_events` | User request, job completion, approval, rejection, export, or admin action |

---

## 9. Content Workflow

### 9.1 `content_items`

Logical generated content item.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `workspace_id` | UUID FK |  |
| `project_id` | UUID FK nullable |  |
| `created_by_user_id` | UUID FK |  |
| `content_type` | enum | `reel`, `social_post`, `image`, `article`, `presentation`, `caption`, `summary`, `video_summary` |
| `title` | text nullable |  |
| `status` | enum | `draft`, `generating`, `ready_for_review`, `changes_requested`, `approved`, `rejected`, `archived` |
| `source_file_id` | UUID FK nullable | Original source |
| `created_by_job_id` | UUID FK nullable | AI job |
| `created_at` | timestamptz |  |
| `updated_at` | timestamptz |  |

### 9.2 `content_versions`

Versions of text/metadata/content.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `content_item_id` | UUID FK |  |
| `version_number` | integer |  |
| `body` | text nullable | Text content |
| `structured_body` | jsonb nullable | Posts, slides, captions, etc. |
| `asset_id` | UUID FK nullable | `generated_assets.id` |
| `created_by_user_id` | UUID FK nullable | Human or system user |
| `created_by_job_id` | UUID FK nullable |  |
| `change_summary` | text nullable |  |
| `created_at` | timestamptz |  |

Unique index:

- `(content_item_id, version_number)`

### 9.3 `approval_requests`

Routes content to approvers.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `workspace_id` | UUID FK |  |
| `content_item_id` | UUID FK |  |
| `requested_by_user_id` | UUID FK |  |
| `assigned_to_user_id` | UUID FK nullable |  |
| `status` | enum | `pending`, `approved`, `rejected`, `changes_requested`, `canceled` |
| `due_at` | timestamptz nullable |  |
| `created_at` | timestamptz |  |
| `updated_at` | timestamptz |  |

### 9.4 `approval_actions`

Approval audit trail.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `approval_request_id` | UUID FK |  |
| `actor_user_id` | UUID FK |  |
| `action` | enum | `approve`, `reject`, `request_changes`, `comment`, `cancel` |
| `comment` | text nullable |  |
| `created_at` | timestamptz |  |

### 9.5 `content_comments`

Comments on generated content.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `workspace_id` | UUID FK |  |
| `content_item_id` | UUID FK |  |
| `version_id` | UUID FK nullable |  |
| `user_id` | UUID FK |  |
| `body` | text |  |
| `created_at` | timestamptz |  |

---

## 10. RFQ and Mowjaz Agency Portal

### 10.1 `agencies`

Agency/vendor accounts.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `display_code` | text unique | Public anonymous code, not company name |
| `legal_name` | text | Hidden from customer until reveal |
| `category` | text nullable | Printing, design, production, etc. |
| `status` | enum | `active`, `paused`, `disabled` |
| `contact_email` | text nullable | Hidden until reveal |
| `contact_phone` | text nullable | Hidden until reveal |
| `metadata` | jsonb | Capabilities, locations, notes |
| `created_at` | timestamptz |  |

### 10.2 `agency_users`

Agency portal users.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `agency_id` | UUID FK |  |
| `user_id` | UUID FK | `users.id` |
| `role` | enum | `agency_admin`, `agency_member` |
| `status` | enum | `active`, `disabled` |
| `created_at` | timestamptz |  |

### 10.3 `service_catalog`

Services the RFQ AI can identify.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `service_code` | text unique | `banner_printing`, `event_video`, etc. |
| `name_en` | text |  |
| `name_ar` | text nullable |  |
| `description` | text |  |
| `category` | text |  |
| `status` | enum | `active`, `archived` |
| `created_at` | timestamptz |  |

### 10.4 `service_required_fields`

Questions/fields required for each service.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `service_id` | UUID FK |  |
| `field_key` | text | `size`, `quantity`, `deadline` |
| `label_en` | text |  |
| `label_ar` | text nullable |  |
| `field_type` | enum | `text`, `number`, `date`, `select`, `boolean`, `file`, `location` |
| `is_required` | boolean |  |
| `options` | jsonb nullable | For select fields |
| `display_order` | integer |  |
| `created_at` | timestamptz |  |

### 10.5 `rfq_requests`

Internal RFQ workflow state. Agency-facing and customer-facing APIs must expose only the safe/anonymized fields from this table.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `workspace_id` | UUID FK | Internal owner workspace; never expose to agencies |
| `project_id` | UUID FK nullable |  |
| `service_id` | UUID FK | `service_catalog.id` |
| `created_by_user_id` | UUID FK | Internal creator; never expose to agencies |
| `public_rfq_code` | text unique | Safe anonymous RFQ code |
| `status` | enum | `draft`, `collecting_info`, `customer_review`, `submitted`, `agency_questions`, `quoted`, `accepted`, `closed`, `canceled` |
| `requirements` | jsonb | Anonymized requirements |
| `attachments` | jsonb nullable | Safe attachment IDs/metadata |
| `submitted_at` | timestamptz nullable |  |
| `accepted_quote_id` | UUID nullable | FK added after `rfq_quotes` exists |
| `created_at` | timestamptz |  |
| `updated_at` | timestamptz |  |

Important:

- This table can contain internal ownership IDs needed for backend enforcement.
- Agency-facing API must not return `workspace_id`, `created_by_user_id`, customer name, contact details, company identity, or private attachment paths.
- Real customer and selected-agency identity reveal fields belong in `rfq_identity_links`.

### 10.6 `rfq_identity_links`

Private identity mapping.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `rfq_request_id` | UUID FK |  |
| `customer_workspace_id` | UUID FK | Hidden from agency |
| `customer_user_id` | UUID FK | Hidden from agency |
| `selected_agency_id` | UUID FK nullable | Hidden from customer until reveal |
| `reveal_status` | enum | `hidden`, `approved_to_reveal`, `revealed` |
| `revealed_at` | timestamptz nullable |  |
| `revealed_by_user_id` | UUID FK nullable |  |
| `created_at` | timestamptz |  |

Strict rule:

- Only backend/admin services can access this table.
- Never send this table to customer or agency frontend before allowed reveal.

### 10.7 `rfq_questions`

Agency questions and customer answers routed through Mowjaz.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `rfq_request_id` | UUID FK |  |
| `agency_id` | UUID FK |  |
| `question_text` | text |  |
| `answer_text` | text nullable |  |
| `status` | enum | `asked`, `answered`, `closed` |
| `asked_at` | timestamptz |  |
| `answered_at` | timestamptz nullable |  |

### 10.8 `rfq_quotes`

Agency quotes.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `rfq_request_id` | UUID FK |  |
| `agency_id` | UUID FK |  |
| `price_amount` | numeric |  |
| `currency` | text | Example: `KWD` |
| `timeline` | text nullable |  |
| `scope` | text |  |
| `assumptions` | text nullable |  |
| `exclusions` | text nullable |  |
| `status` | enum | `submitted`, `withdrawn`, `accepted`, `rejected` |
| `submitted_at` | timestamptz |  |
| `accepted_at` | timestamptz nullable |  |

### 10.9 `rfq_events`

RFQ timeline and audit trail.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `rfq_request_id` | UUID FK |  |
| `event_type` | text | `submitted`, `agency_question`, `quote_submitted`, `identity_revealed` |
| `actor_type` | enum | `customer`, `agency`, `mowjaz_admin`, `system` |
| `actor_user_id` | UUID FK nullable |  |
| `agency_id` | UUID FK nullable |  |
| `metadata` | jsonb |  |
| `created_at` | timestamptz |  |

---

## 11. Audit and Security

### 11.1 `audit_events`

General audit log.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `workspace_id` | UUID FK nullable | Null for global admin event |
| `actor_user_id` | UUID FK nullable |  |
| `actor_type` | enum | `user`, `agency_user`, `mowjaz_admin`, `system` |
| `event_type` | text | `content_approved`, `credits_adjusted`, `rfq_identity_revealed` |
| `entity_type` | text | `content_item`, `rfq_request`, `workspace`, etc. |
| `entity_id` | UUID nullable |  |
| `ip_address` | inet nullable |  |
| `user_agent` | text nullable |  |
| `metadata` | jsonb |  |
| `created_at` | timestamptz |  |

Indexes:

- `(workspace_id, created_at)`
- `(entity_type, entity_id)`
- `(event_type, created_at)`

### 11.2 `security_events`

Security-specific events.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `workspace_id` | UUID FK nullable |  |
| `user_id` | UUID FK nullable |  |
| `severity` | enum | `info`, `warning`, `high`, `critical` |
| `event_type` | text | `rate_limit_hit`, `suspicious_usage`, `failed_login`, `tenant_access_denied` |
| `metadata` | jsonb |  |
| `created_at` | timestamptz |  |

### 11.3 `admin_actions`

Admin dashboard actions.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `admin_user_id` | UUID FK |  |
| `workspace_id` | UUID FK nullable | Target workspace |
| `action_type` | text | `pause_workspace`, `grant_credits`, `disable_provider` |
| `reason` | text | Required |
| `metadata` | jsonb |  |
| `created_at` | timestamptz |  |

### 11.4 `webhook_events`

Stores external webhook deliveries for idempotency and debugging.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `provider` | text | `stripe`, `canva`, `google`, etc. |
| `external_event_id` | text | Provider event ID |
| `event_type` | text |  |
| `payload` | jsonb | Consider redaction |
| `processing_status` | enum | `received`, `processed`, `failed`, `ignored` |
| `received_at` | timestamptz |  |
| `processed_at` | timestamptz nullable |  |

Unique index:

- `(provider, external_event_id)`

---

## 12. Optional Canva and Design Integration

### 12.1 `design_templates`

Mowjaz-owned templates or Canva template references.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `workspace_id` | UUID FK nullable | Null for global templates |
| `template_type` | enum | `social_post`, `presentation`, `banner`, `reel_overlay`, `audiogram` |
| `provider` | enum | `mowjaz`, `canva` |
| `provider_template_id` | text nullable | Canva ID |
| `name` | text |  |
| `status` | enum | `active`, `archived` |
| `metadata` | jsonb | Aspect ratios, fields, styles |
| `created_at` | timestamptz |  |

### 12.2 `canva_connections`

Workspace Canva integration.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `workspace_id` | UUID FK |  |
| `connected_by_user_id` | UUID FK |  |
| `canva_team_id` | text nullable |  |
| `status` | enum | `active`, `expired`, `revoked` |
| `scopes` | text[] |  |
| `created_at` | timestamptz |  |
| `updated_at` | timestamptz |  |

Secrets/tokens should be stored in Secret Manager or encrypted storage, not plain text here.

### 12.3 `canva_exports`

Tracks Canva-generated/exported designs.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK |  |
| `workspace_id` | UUID FK |  |
| `content_item_id` | UUID FK nullable |  |
| `canva_design_id` | text |  |
| `export_format` | text | `png`, `pdf`, `pptx`, `mp4`, etc. |
| `status` | enum | `queued`, `processing`, `succeeded`, `failed` |
| `output_asset_id` | UUID FK nullable | `generated_assets.id` |
| `created_at` | timestamptz |  |
| `completed_at` | timestamptz nullable |  |

---

## 13. Critical Relationships

```mermaid
erDiagram
    WORKSPACES ||--o{ WORKSPACE_MEMBERS : has
    USERS ||--o{ WORKSPACE_MEMBERS : joins
    WORKSPACES ||--o{ SUBSCRIPTIONS : has
    WORKSPACES ||--|| CREDIT_BALANCES : has
    WORKSPACES ||--o{ CREDIT_TRANSACTIONS : records
    WORKSPACES ||--o{ PROJECTS : owns
    PROJECTS ||--o{ SOURCE_FILES : contains
    PROJECTS ||--o{ CONTENT_ITEMS : generates
    CONTENT_ITEMS ||--o{ CONTENT_VERSIONS : versions
    CONTENT_ITEMS ||--o{ APPROVAL_REQUESTS : reviews
    WORKSPACES ||--o{ AI_JOBS : runs
    AI_JOBS ||--o{ AI_JOB_STEPS : contains
    AI_JOBS ||--o{ AI_REQUESTS : calls
    WORKSPACES ||--o{ RFQ_REQUESTS : creates
    RFQ_REQUESTS ||--|| RFQ_IDENTITY_LINKS : protects
    RFQ_REQUESTS ||--o{ RFQ_QUOTES : receives
    AGENCIES ||--o{ RFQ_QUOTES : submits
    KNOWLEDGE_SOURCES ||--o{ KNOWLEDGE_CHUNKS : splits
    KNOWLEDGE_CHUNKS ||--o{ KNOWLEDGE_EMBEDDINGS : embeds
```

---

## 14. MVP Build Order

The Phase 1 local model benchmark can start before the full customer database is ready. Benchmark reports can live as files or internal admin artifacts at first.

After the benchmark decision, store the selected provider/model configuration in:

- `model_providers`
- `model_catalog`
- `provider_price_versions`

Build tables in this order:

1. Identity and tenancy:
   - `workspaces`, `users`, `roles`, `permissions`, `workspace_members`
2. Plans and credits:
   - `plans`, `plan_limits`, `subscriptions`, `credit_balances`, `credit_transactions`, `job_reservations`, `usage_events`
3. Projects and files:
   - `projects`, `source_files`, `media_transcripts`, `generated_assets`
4. AI orchestration:
   - `model_providers`, `model_catalog`, `prompt_templates`, `ai_jobs`, `ai_job_steps`, `ai_requests`
5. Brand and RAG:
   - `brand_profiles`, `brand_assets`, `knowledge_sources`, `knowledge_chunks`, `knowledge_embeddings`
6. Content workflow:
   - `content_items`, `content_versions`, `approval_requests`, `approval_actions`, `content_comments`
7. RFQ:
   - `agencies`, `agency_users`, `service_catalog`, `service_required_fields`, `rfq_requests`, `rfq_identity_links`, `rfq_questions`, `rfq_quotes`, `rfq_events`
8. Audit/security:
   - `audit_events`, `security_events`, `admin_actions`, `webhook_events`
9. Canva/design:
   - `design_templates`, `canva_connections`, `canva_exports`

---

## 15. Backend Enforcement Rules

The database design only works if the backend enforces these rules:

- Every query must be scoped by `workspace_id` unless it is a global admin query.
- Agency portal queries must be scoped by `agency_id`.
- RFQ identity fields must be fetched only after reveal rules pass.
- Credits must be reserved before expensive jobs.
- Credit reconciliation must happen after job completion or failure.
- AI provider calls must create `ai_requests` and `usage_events`.
- User-facing content should not be marked `approved` unless approval rules pass.
- Uploaded files must be private and referenced through signed URLs.
- Audit events must be written for approval, credit adjustment, provider disable, RFQ reveal, and admin actions.

---

## 16. Open Decisions

These should be decided during backend implementation:

- Auth provider: managed auth, custom JWT, or identity platform.
- Exact enum names and whether to use PostgreSQL enums or check constraints.
- Whether to use row-level security in PostgreSQL or enforce all tenant isolation in FastAPI service logic.
- Exact pgvector embedding dimension after choosing BGE-M3 embedding output.
- Billing provider and invoice integration.
- Data retention periods for uploads, generated assets, transcripts, logs, and RFQs.
- Whether prompt/output bodies are stored fully, partially, or redacted for privacy.

---

## 17. Final Recommendation

The MVP database should start with PostgreSQL + pgvector and a ledger-first billing design.

The most important tables to get right early are:

- `workspaces`
- `workspace_members`
- `plans`
- `credit_transactions`
- `job_reservations`
- `usage_events`
- `source_files`
- `ai_jobs`
- `ai_requests`
- `content_items`
- `rfq_requests`
- `rfq_identity_links`
- `audit_events`

These tables protect the core Mowjaz risks: tenant isolation, cost control, provider usage, content approval, RFQ privacy, and auditability.
