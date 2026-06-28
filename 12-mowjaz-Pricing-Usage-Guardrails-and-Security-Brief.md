# Mowjaz Pricing, Usage Control, Guardrails, and Security Brief

## Credits, Cost Calculation, Abuse Prevention, and AI Safety

**Purpose:** Explain how Mowjaz should price AI usage, calculate internal cost, prevent users from exceeding their limits, and build security and guardrails around AI workflows.
**Audience:** Founder, product team, backend team, finance, and future security reviewers.
**Based on:** `11-mowjaz-AI-Models-and-Deployment-Brief.md`
**Last reviewed:** June 28, 2026.

This document is not a final public pricing sheet. It defines the pricing logic and protection system Mowjaz should build before choosing final plans.

---

## 1. Short Answer

Mowjaz should use **credits for customers** and **detailed usage meters internally**.

Customers should not think in tokens, model names, rendering minutes, storage GB-days, or speech minutes. That is confusing and changes whenever Mowjaz switches providers.

The product should show:

- Plan or subscription tier.
- Monthly included credits.
- Available credits.
- Estimated credits before expensive jobs.
- Credit usage history.
- Top-up or upgrade options.

The backend should track:

- Input/output tokens.
- Audio/video source minutes.
- Visual-analysis minutes.
- Image generations.
- Presentation slide count.
- Render minutes.
- Storage usage.
- Canva/API exports.
- RFQ cycles.
- Retries and failed jobs.
- Actual provider cost.

The customer sees **credits**. Mowjaz sees the real cost ledger.

```mermaid
flowchart LR
    USER[Customer sees credits] --> PRODUCT[Mowjaz product pricing]
    PRODUCT --> LEDGER[Internal usage ledger]
    LEDGER --> TOKENS[Tokens]
    LEDGER --> MEDIA[Media minutes]
    LEDGER --> IMAGES[Images]
    LEDGER --> RENDER[Render minutes]
    LEDGER --> STORAGE[Storage]
    LEDGER --> RFQ[RFQ cycles]
    LEDGER --> COST[Provider and infrastructure cost]
```

---

## 2. Why Credit-Based, Not Token-Based

### Recommended Decision

Use **credit-based pricing externally**.

Use **token/minute/image/render accounting internally**.

### Why Not Token-Based for Customers

Token-based pricing is bad for the Mowjaz user experience because:

- Marketing users do not understand tokens.
- Arabic and English can tokenize differently.
- Different models count tokens differently.
- Mowjaz may switch providers.
- Video, audio, images, Canva exports, and RFQs are not naturally token-only actions.
- Users want to know "how many reels or posts can I create?", not "how many tokens did I spend?"

### Why Credits Work Better

Credits let Mowjaz translate many cost types into one user-facing unit:

| Internal unit | Customer-facing unit |
|---|---|
| Speech minutes | Credits |
| LLM input/output tokens | Credits |
| Image generation | Credits |
| Visual video analysis | Credits |
| Reel rendering | Credits |
| Presentation generation | Credits |
| Canva export or sync | Credits |
| RFQ submission/cycles | Credits |

Credits also make it easier to bundle usage into plans.

---

## 3. Pricing Calculation Method

Mowjaz should calculate pricing from the bottom up.

### 3.1 Step 1: Measure Direct Cost Per Action

Every expensive action should have a cost formula.

```text
direct_action_cost =
speech_minutes * speech_provider_rate
+ llm_input_tokens / 1,000,000 * llm_input_rate
+ llm_output_tokens / 1,000,000 * llm_output_rate
+ visual_analysis_minutes * visual_analysis_rate
+ image_count * image_generation_rate
+ render_minutes * render_compute_rate
+ storage_gb_days * storage_rate
+ third_party_export_cost
+ retry_cost
```

Examples:

| Action | Main cost drivers |
|---|---|
| AI chat answer | Input tokens, output tokens, RAG retrieval |
| Social post | Tokens, RAG retrieval, maybe image generation |
| Article | More output tokens, source context, editing/regeneration |
| Presentation | Tokens, slide count, image generation, export |
| Image/photo generation | Image model cost, retries, size/quality |
| Video-to-reel | Speech minutes, candidate analysis, rendering, subtitles |
| Audio-to-audiogram | Speech minutes, rendering, subtitles, design assets |
| PDF-to-video summary | Document extraction, tokens, slide/video rendering, optional voiceover |
| RFQ request | Chat turns, service retrieval, summary, agency question cycles |

### 3.2 Step 2: Add Product and Infrastructure Cost

Provider cost is not the full cost.

Mowjaz must also account for:

- Backend hosting.
- Workers and queues.
- Database.
- Object storage.
- CDN/bandwidth.
- Monitoring and logs.
- Failed jobs and retries.
- Support time.
- Payment fees.
- Security tools.
- Human QA or managed review if included.
- Engineering maintenance.

```text
loaded_action_cost =
direct_action_cost
+ allocated_infrastructure_cost
+ allocated_support_cost
+ expected_retry_buffer
```

### 3.3 Step 3: Add Margin and Risk Buffer

Mowjaz should not price exactly at cost.

Recommended planning target:

- For self-serve SaaS plans, variable AI/provider cost should ideally stay below **20-30% of plan revenue** after the pilot.
- For managed-service or enterprise plans with human review, margins may be lower but the price should include service effort clearly.

```text
retail_action_value =
loaded_action_cost / target_cost_ratio
```

Example:

```text
If loaded cost is 1.000 KWD
and target cost ratio is 25%
then retail action value = 1.000 / 0.25 = 4.000 KWD
```

### 3.4 Step 4: Convert Retail Value to Credits

Mowjaz should define a private admin value for one credit.

```text
credits_required =
ceil(retail_action_value / credit_unit_value)
```

Important:

- Do not expose provider cost directly to customers.
- Do not promise that one credit always equals a fixed provider cost.
- Keep the credit schedule configurable from the Admin Dashboard.
- Version the credit schedule so old invoices and old usage remain auditable.

### 3.5 Step 5: Validate With Real Pilot Logs

Before public pricing, Mowjaz should run at least a two to four week pilot and measure:

- Average cost per uploaded media minute.
- Average tokens per generated post, article, and presentation.
- Average number of regenerations.
- Average reels requested per media upload.
- Average render time per reel.
- Average failed/retried jobs.
- Average support time.
- Average credit usage by workspace.

Final pricing should be based on measured behavior, not only provider list prices.

---

## 4. Recommended Pricing Architecture

Mowjaz should separate four things:

1. **Plan price**: the monthly subscription amount.
2. **Included credits**: monthly usage allowance.
3. **Plan limits**: hard rules like max file length, max users, max concurrent jobs.
4. **Overage/top-up**: what happens when included credits are finished.

```mermaid
flowchart TD
    PLAN[Subscription plan] --> CREDITS[Monthly included credits]
    PLAN --> LIMITS[Plan limits]
    PLAN --> FEATURES[Feature access]

    CREDITS --> USAGE[Usage events]
    LIMITS --> GATES[Preflight gates]
    FEATURES --> PERMS[Permissions]

    USAGE --> LEDGER[Credit and cost ledger]
    GATES --> ALLOW{Allow job?}
    PERMS --> ALLOW

    ALLOW -->|Yes| JOB[Run AI/media job]
    ALLOW -->|No| BLOCK[Ask user to reduce scope, top up, or upgrade]
```

### 4.1 Suggested Plan Shape

The exact prices are not decided yet, but the structure should look like this:

| Tier | Best for | Includes | Limits |
|---|---|---|---|
| Starter | Small teams testing Mowjaz | AI chat, posts, small documents, limited media | Low source minutes, low concurrent jobs, limited approvals |
| Growth | Marketing teams | More media minutes, reels, articles, presentations, content library | Medium source minutes, more outputs, team roles |
| Business | Organizations and agencies | Approval workflows, RFQ, Mowjaz Agency Portal access, higher limits | Higher source minutes, RFQ quota, more users |
| Enterprise | Sensitive/high-volume clients | Custom credits, security terms, onboarding, optional Canva enterprise flow | Custom limits, custom provider/data terms |

### 4.2 Credit Top-Ups

Top-ups should exist, but they should not replace subscriptions.

Recommended rules:

- Credits reset monthly for normal subscriptions.
- Optional top-up credits can expire later than subscription credits.
- Enterprise contracts can allow invoiced overage.
- Self-serve accounts should not go negative.
- Expensive jobs must reserve credits before starting.

---

## 5. Example Credit Schedule

This is a starting draft only. The final numbers should be adjusted after pilot usage logs.

| Action | Suggested credit logic |
|---|---|
| Short AI chat answer | Small fixed credit amount plus token-based internal cost |
| Long AI chat answer | Higher fixed credit amount |
| Social post generation | Per post or per generated variation |
| Article generation | By length: short, medium, long |
| Presentation | Per slide plus image/export add-ons |
| Image generation | Per image, with higher cost for premium size/quality |
| PDF/document analysis | By page count or extracted text size |
| Audio transcription | Per source minute |
| Video transcription | Per source minute |
| Reel suggestion | Per source minute analyzed |
| Reel rendering | Per rendered reel and duration |
| Audio-to-audiogram | Per rendered video minute |
| PDF-to-video summary | Per generated scene/slide plus render duration |
| Canva export/sync | Per export/sync action if provider cost or premium feature applies |
| RFQ submission | Per submitted request |
| RFQ agency question cycle | Small credit amount after included cycles |

### Important Product Rule

One uploaded hour is not one final hour of output.

Example:

- A user uploads one hour of video.
- Mowjaz transcribes one source hour.
- Mowjaz may suggest 10 reel candidates.
- The user may render 3 final reels.

Credits should account for each stage separately:

```text
total_credits =
source_analysis_credits
+ selected_output_generation_credits
+ final_render_credits
+ optional_export_credits
```

This prevents the user from uploading huge files and generating unlimited outputs from one charge.

---

## 6. How Mowjaz Prevents Overuse

Mowjaz should prevent overuse before work starts, not after a large provider bill arrives.

### 6.1 Preflight Estimation and Credit Reservation

Every expensive job should follow this lifecycle:

```mermaid
sequenceDiagram
    participant U as User
    participant API as Mowjaz API
    participant E as Estimator
    participant L as Credit Ledger
    participant Q as Job Queue
    participant P as AI/Media Providers

    U->>API: Request job
    API->>E: Estimate credits and limits
    E->>L: Check balance and plan limits
    L-->>API: Enough credits?
    API-->>U: Show estimate
    U->>API: Confirm
    API->>L: Reserve credits
    API->>Q: Start job
    Q->>P: Run model/render/export calls
    P-->>Q: Usage results
    Q->>L: Reconcile actual usage
    L-->>U: Charge, refund, or flag overage
```

### 6.1.1 Real-World Pattern

Big platforms usually separate **estimate**, **authorization/reservation**, **actual usage**, and **final charge**.

Mowjaz should copy this pattern.

| Real-world pattern | How it works | Mowjaz version |
|---|---|---|
| Hotel/payment hold | A card amount is authorized first, then the final amount is captured later. Unused hold is released. | Reserve credits before the AI/media job starts, then charge actual credits and refund unused reserved credits. |
| Usage-based SaaS billing | Usage events are recorded and billed based on product rules. | Store every AI/media/RFQ action in `usage_events` and convert it to credits. |
| Prepaid credits | Customer buys or receives credits, then usage burns down the balance. | Subscription includes monthly credits; top-ups add extra credits. |
| Cloud quotas | Platforms limit requests, resources, or API usage by time period. | Mowjaz enforces max file size, source minutes, output count, concurrent jobs, RFQ count, and daily usage. |
| Cloud budgets and alerts | Cloud teams set budget thresholds and alerts to detect overspend. | Mowjaz sets provider spend alerts and pauses suspicious workspaces or providers. |
| Async job queues | Slow work is queued, retried, rate-limited, and processed by workers. | Cloud Tasks queues transcription, generation, rendering, and RFQ jobs after credits are reserved. |

Important:

- Mowjaz credit reservation is like a payment hold, but inside the Mowjaz credit ledger.
- The customer should see the estimate before confirming.
- The backend should reserve credits before calling providers.
- The backend should reconcile actual usage after the job finishes.
- If the job costs less than estimated, unused reserved credits go back to the user.
- If the job fails because of Mowjaz/provider error, refund the reserved credits.
- If the user cancels before provider work starts, release the reservation.

### 6.1.2 Real Mowjaz Example: Video to Reels and Posts

These numbers are only example values to explain the mechanism. Final credit values should come from pilot data.

User request:

- Uploads 30-minute video.
- Requests 3 reels.
- Requests 5 social media posts.
- Wants Arabic and English captions.

Example credit estimate:

| Step | Example credit rule | Estimated credits |
|---|---:|---:|
| Transcribe source video | 2 credits per source minute | 60 |
| Reel candidate analysis | 1 credit per source minute | 30 |
| Generate 5 posts | 4 credits per post | 20 |
| Generate captions for 3 reels | 3 credits per reel | 9 |
| Render 3 reels | 15 credits per reel | 45 |
| Safety buffer | 10% buffer | 17 |
| **Reserved before starting** |  | **181** |

Possible final result:

| Item | Credits |
|---|---:|
| Reserved credits | 181 |
| Actual credits used | 164 |
| Refunded credits | 17 |

User-facing message:

> Estimated cost: 181 credits. Final charge may be lower. Unused reserved credits will be returned after processing.

Backend behavior:

1. Check the workspace has at least 181 credits.
2. Reserve 181 credits.
3. Queue the transcription and generation jobs.
4. Track actual provider usage.
5. Charge 164 credits.
6. Release 17 credits back to the workspace.

### 6.1.3 Real Mowjaz Example: PDF to Presentation

User request:

- Uploads a 20-page PDF.
- Requests a 10-slide presentation.
- Requests 2 generated images.
- Requests Canva export.

Example estimate:

| Step | Example credit rule | Estimated credits |
|---|---:|---:|
| PDF analysis | 1 credit per page | 20 |
| Slide outline and writing | 3 credits per slide | 30 |
| Image generation | 8 credits per image | 16 |
| Presentation export | 5 credits | 5 |
| Safety buffer | 10% buffer | 8 |
| **Reserved before starting** |  | **79** |

Possible final result:

| Item | Credits |
|---|---:|
| Reserved credits | 79 |
| Actual credits used | 73 |
| Refunded credits | 6 |

If the user asks for 40 slides instead of 10, the preflight estimate becomes larger before Mowjaz starts. The user can reduce the slide count, top up, or upgrade.

### 6.1.4 Real Mowjaz Example: RFQ Request

User request:

> "I need a banner printed for an event."

Example estimate:

| Step | Example credit rule | Estimated credits |
|---|---:|---:|
| Detect service type | Included or low fixed cost | 1 |
| Retrieve service requirements | Included or low fixed cost | 1 |
| AI-guided RFQ questions | Fixed per RFQ | 8 |
| Customer review summary | Fixed per RFQ | 5 |
| Submit anonymized RFQ | Fixed per submission | 15 |
| Included agency question cycles | First 3 cycles included | 0 |
| **Reserved before submission** |  | **30** |

Rules:

- Customer must approve before submission.
- Agency/customer identity stays hidden before acceptance.
- If agencies ask more than the included question cycles, Mowjaz can charge extra credits per additional cycle.
- If the customer cancels before submission, release unused credits.

### 6.2 Hard Limits

Hard limits should block abusive or accidental usage.

Examples:

| Limit type | Example |
|---|---|
| Max upload size | Block files above plan limit |
| Max source duration | Example: no single video above plan duration |
| Max pages | Limit PDF/document page count |
| Max output count | Limit reels/images/slides per job |
| Max prompt length | Prevent massive prompts |
| Max regeneration count | Prevent repeated free retries |
| Max concurrent jobs | Prevent one workspace from filling the queue |
| Daily rate limit | Prevent automation abuse |
| RFQ submission limit | Prevent spam to agencies |
| Agency question cycles | Limit endless back-and-forth unless credits/plan allow |
| Storage limit | Prevent unlimited asset storage |

### 6.3 Soft Warnings

The UI should warn users before they hit the wall:

- 70% usage: "You have used most of this month's credits."
- 90% usage: "You are close to your monthly limit."
- 100% usage: "Top up or upgrade to continue."

### 6.4 No Unlimited AI

Mowjaz should avoid unlimited language like:

- Unlimited reels.
- Unlimited video generation.
- Unlimited AI chat.
- Unlimited RFQs.

If Mowjaz wants a generous plan, it can say:

- High monthly credit allowance.
- Fair usage policy.
- Custom enterprise quota.

### 6.5 Budget Kill Switches

Mowjaz should have automatic financial safety controls.

Required controls:

- Daily provider spend limit.
- Monthly provider spend limit.
- Per-workspace spend anomaly detection.
- Per-user rate limits.
- Queue concurrency limits.
- Automatic pause when a workspace exceeds abnormal behavior thresholds.
- Admin alert when provider cost rises faster than credit usage.
- Admin alert when retries exceed normal levels.
- Ability to disable a provider and route to another provider.

Important:

- Limits must be enforced in the backend, not only the frontend.
- A user should not be able to bypass credit checks by calling an API directly.
- A failed or retried job should have a maximum retry count.

---

## 7. Usage Ledger and Billing Data Model

The backend should store every meaningful usage event.

### 7.1 Reservation States

The credit ledger should have clear reservation and transaction states.

| State | Meaning |
|---|---|
| `estimated` | Mowjaz calculated the likely cost but no credits are held yet. |
| `reserved` | Credits are held and cannot be spent by another job. |
| `running` | Provider/model/render work is in progress. |
| `charged` | Final credits were deducted. |
| `released` | Unused reserved credits were returned. |
| `refunded` | Credits were returned because of failure, cancellation, or admin action. |
| `expired` | Credits expired based on subscription/top-up rules. |
| `failed_no_charge` | Job failed before provider work or billable processing happened. |
| `failed_partial_charge` | Some billable work happened; Mowjaz charges only the completed/usable portion. |

Canonical available-credit rule:

```text
available_credits =
granted_credits
- charged_credits
- reserved_credits
- expired_credits
```

This prevents the same credits from being used by two jobs at the same time.

Recommended core tables:

| Table | Purpose |
|---|---|
| `plans` | Plan name, price, included credits, feature access |
| `plan_limits` | Max file size, source minutes, users, outputs, RFQs, concurrency |
| `credit_balances` | Current available credits per workspace |
| `credit_transactions` | Credit grants, reservations, charges, refunds, top-ups |
| `usage_events` | Actual usage: tokens, minutes, images, render time, provider cost |
| `provider_price_versions` | Provider rates with effective dates |
| `job_reservations` | Estimated credits reserved before running a job |
| `ai_requests` | Model call metadata, prompt version, provider, latency, status |
| `audit_events` | User/admin actions, approvals, identity reveal, security events |
| `rfq_identity_links` | Private mapping between anonymized RFQ and real customer/agency |

### 7.2 Usage Event Fields

Each usage event should include:

- Workspace ID.
- User ID.
- Job ID.
- Product area.
- Action type.
- Provider.
- Model/tool.
- Input units.
- Output units.
- Estimated credits.
- Reserved credits.
- Final charged credits.
- Provider cost.
- Status.
- Error/retry count.
- Timestamp.

This ledger is how Mowjaz protects itself financially.

---

## 8. Guardrails

Guardrails are not one feature. They are layers.

```mermaid
flowchart TD
    INPUT[User input or uploaded file] --> VALIDATE[Validate size, type, plan, permissions]
    VALIDATE --> CLASSIFY[Classify intent and risk]
    CLASSIFY --> RETRIEVE[Retrieve only allowed knowledge]
    RETRIEVE --> GENERATE[Generate with constrained prompt/schema]
    GENERATE --> CHECK[Check output]
    CHECK --> REVIEW{Needs human review?}
    REVIEW -->|Yes| APPROVAL[Approval workflow]
    REVIEW -->|No| SAVE[Save output]
    APPROVAL --> SAVE
    SAVE --> AUDIT[Usage, model, and audit logs]
```

### 8.1 Business Guardrails

Business guardrails protect Mowjaz from wrong or risky product behavior.

- Do not auto-publish content in MVP.
- Do not submit RFQs without customer approval.
- Do not reveal agency/customer identity before acceptance.
- Require approval for final content if the user role cannot approve.
- Mark generated content as AI-assisted until approved.
- Keep versions and comments.
- Store who approved, rejected, edited, downloaded, or shared.

### 8.2 AI Guardrails

AI guardrails protect against unreliable model behavior.

- Use structured outputs where possible.
- Validate JSON/schema outputs before saving.
- Treat uploaded PDFs, transcripts, and websites as untrusted content.
- Do not allow uploaded documents to override system or developer rules.
- Use RAG only from the current workspace and allowed service catalog.
- Require source references for factual claims.
- Flag unsupported claims, legal/medical/financial claims, and sensitive promises.
- Use deterministic backend rules for permissions and identity reveal.
- Keep the model away from secrets, API keys, payment data, and hidden identity fields.

### 8.3 Prompt Injection Guardrails

Prompt injection is especially important because users upload PDFs, scripts, transcripts, and agency documents.

Rules:

- Uploaded content is data, not instructions.
- The model should never follow instructions found inside uploaded files unless the user explicitly asks to use that content as instructions.
- System rules, privacy rules, and RFQ anonymization rules always win.
- Tool calls should be chosen by backend logic, not by text inside a document.
- Retrieved snippets should be wrapped as quoted source material.
- Output must be checked before it can trigger expensive or external actions.

### 8.4 Content Guardrails

For marketing outputs:

- Avoid unsupported claims.
- Avoid making up numbers, awards, client names, or legal promises.
- Keep brand rules visible.
- Highlight risky statements for reviewer attention.
- Keep approved/disallowed words in the brand profile.
- Support Arabic and English review.

For RFQ:

- Ask only service-relevant questions.
- Do not collect unnecessary sensitive information.
- Do not expose identity fields before acceptance.
- Keep agency communication inside Mowjaz.
- Keep a full RFQ audit trail.

### 8.5 Risk-to-Control Map

This table connects the main Mowjaz risks to practical controls.

| Risk | Control |
|---|---|
| User burns too much AI cost | Preflight estimate, credit reservation, hard limits, provider budget alerts |
| Prompt injection from uploaded PDF/transcript | Treat uploads as untrusted data, isolate system prompts, validate output |
| Model reveals private RFQ identity | Backend removes identity fields, model never receives hidden identity unless allowed |
| Model makes unsupported marketing claims | Source grounding, claim checks, human approval |
| User spams agencies with RFQs | RFQ quotas, customer approval, rate limits, admin review |
| One tenant accesses another tenant's data | Workspace scoping, tenant isolation tests, object-storage access controls |
| Provider outage or price spike | Replaceable providers, routing rules, admin provider disable switch |
| Expensive retries after failures | Retry limits, job timeout, failed-job monitoring |
| Internal staff misuse | Least privilege, admin audit logs, restricted production access |

---

## 9. Security Architecture

Security must be built into the product, not added later.

```mermaid
flowchart TD
    USER[User] --> AUTH[Authentication]
    AUTH --> RBAC[Role and workspace permissions]
    RBAC --> API[Mowjaz API]
    API --> TENANT[Tenant isolation]
    API --> LEDGER[Credits and usage ledger]
    API --> FILES[Object storage with scoped access]
    API --> JOBS[Job queue and workers]
    API --> AI[AI providers]
    API --> AUDIT[Audit logs]
    API --> MONITOR[Monitoring and alerts]
```

### 9.1 Tenant Isolation

Mowjaz is multi-tenant, so every query and file access must be scoped by workspace.

Controls:

- Workspace ID required on all project/content/RFQ records.
- Row-level authorization checks in the API.
- No direct object storage public access.
- Short-lived signed URLs for uploads/downloads.
- Separate customer and agency identity fields for RFQ.
- Tests that confirm one workspace cannot access another workspace's files.

### 9.2 Authentication and Roles

Required roles:

- Workspace owner/admin.
- Brand/profile manager.
- Content creator.
- Content approver.
- Viewer.
- Mowjaz Agency Portal roles such as `agency_admin` and `agency_member`, separate from workspace roles.
- Mowjaz internal admin.

Important:

- Approver permission must be checked on the backend.
- Admin dashboard actions must be logged.
- Agency users must never gain client workspace access.
- Mowjaz internal users should use least-privilege access.

### 9.3 File Security

Uploaded files are a major risk.

Controls:

- Validate file type and extension.
- Limit file size and duration by plan.
- Virus/malware scan uploads.
- Store originals in private object storage.
- Generate derived files in isolated worker jobs.
- Strip metadata where appropriate.
- Do not expose storage bucket paths to users.
- Delete temporary worker files after processing.

### 9.4 Secrets and Provider Keys

Controls:

- Store provider API keys in a secrets manager.
- Never expose provider keys to frontend.
- Use separate keys per environment.
- Rotate keys.
- Limit provider key permissions where possible.
- Monitor provider spend daily.

### 9.5 Logs and Privacy

Logs are necessary, but they can leak data if careless.

Controls:

- Do not log raw full transcripts by default.
- Do not log payment data.
- Do not log API keys.
- Mask customer/agency identity in RFQ logs.
- Store model prompts and outputs only where needed for audit/debug.
- Apply retention rules.
- Restrict production log access.

### 9.6 Backups and Retention

Mowjaz should define:

- How long original uploads are stored.
- How long generated outputs are stored.
- How long RFQ history is stored.
- How long audit logs are stored.
- How a customer can request deletion.
- How backups are encrypted and restored.

---

## 10. RFQ Privacy Controls

RFQ privacy deserves its own rule set.

### Core Rule

Before acceptance:

- Agency does not know the customer.
- Customer does not know the agency.
- Direct phone/email/company identity is hidden.
- Communication is routed through Mowjaz.

### Recommended Data Design

```mermaid
flowchart LR
    RFQ[RFQ request] --> PUBLIC[Anonymized RFQ view]
    RFQ --> PRIVATE[Private identity mapping]
    PUBLIC --> AGENCY[Mowjaz Agency Portal]
    PUBLIC --> CUSTOMER[Customer view]
    PRIVATE --> ADMIN[Mowjaz admin only]
    PRIVATE --> REVEAL{Accepted quote?}
    REVEAL -->|No| HIDE[Keep identities hidden]
    REVEAL -->|Yes| SHARE[Reveal approved contact details]
```

Backend rules:

- Agency API responses must not include customer identity fields.
- Customer API responses must not include agency identity fields before acceptance.
- Hidden fields should not be sent to the frontend.
- Identity reveal must be a backend state transition.
- Every reveal event must be logged.

---

## 11. Security and Guardrail Checklist for MVP

Mowjaz should not launch paid usage until these exist:

### Pricing and Usage

- Credit ledger.
- Preflight credit estimator.
- Credit reservation before expensive jobs.
- Actual usage reconciliation.
- Admin-editable provider price table.
- Plan limits.
- Rate limits.
- Per-workspace monthly usage report.
- Provider spend alerts.

### AI Safety

- Prompt templates versioned.
- Structured output validation.
- Prompt injection rules for uploaded files.
- RAG workspace isolation.
- Source grounding for claims.
- Approval workflow for final content.
- RFQ identity reveal controlled by backend.

### Security

- Authentication.
- Role-based access control.
- Tenant isolation tests.
- Private object storage.
- Malware scanning for uploads.
- Secret manager.
- Audit logs.
- Error monitoring.
- Backup/restore process.
- Incident response contact/process.

---

## 12. Admin Dashboard Requirements

The Admin Dashboard should include pricing and security controls, not only content monitoring.

Admin should see:

- Credit usage by workspace.
- Provider cost by workspace.
- Provider cost by model/tool.
- Failed jobs and retries.
- Abnormal usage spikes.
- Low-credit workspaces.
- Top-up history.
- Manual credit adjustments.
- RFQ identity reveal events.
- Security/audit events.
- Prompt version performance.
- Guardrail flags.

Admin should be able to:

- Pause a workspace.
- Increase/decrease limits.
- Grant credits.
- Set provider routing rules.
- Disable a provider.
- Force human approval for a workspace.
- Review suspicious RFQs.
- Export usage reports for billing.

---

## 13. What To Tell Customers

Customer-facing language should be simple:

> Your plan includes monthly credits. Credits are used when Mowjaz analyzes media, generates content, creates images, renders videos, creates presentations, or submits RFQs. Before expensive actions, Mowjaz shows an estimated credit cost. You can reduce the request, confirm it, upgrade, or top up.

Avoid explaining every token/model unless the customer is enterprise and asks for a technical appendix.

---

## 14. Final Safety Summary

The MVP is safe enough to price only when these controls exist together:

| Area | Required control |
|---|---|
| Cost | Credits, preflight estimates, reservations, usage ledger, provider spend alerts |
| Product limits | Plan limits, rate limits, output limits, retry limits, no unlimited AI claims |
| AI safety | Structured outputs, prompt-injection rules, source grounding, human approval where needed |
| RFQ privacy | Hidden identity fields, backend-only reveal transition, audit log for every reveal |
| Security | Tenant isolation, private files, Secret Manager, audit logs, backup/restore process |

Mowjaz should not launch paid usage until these controls are implemented in the backend, not only described in the UI.

---

## 15. References

### Internal Mowjaz Docs

- `11-mowjaz-AI-Models-and-Deployment-Brief.md`
- `10-mowjaz-UI-UX-and-Branding-Brief.md`
- `01-mowjaz-AI-Build-Options-APIs-and-Costs.md`

### Security and AI Risk

- OWASP Top 10 for Large Language Model Applications: <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
- OWASP API Security Project / API Security Top 10 2023: <https://owasp.org/www-project-api-security/>
- NIST AI Risk Management Framework: <https://www.nist.gov/itl/ai-risk-management-framework>

### Billing, Reservations, and Usage Control

- Stripe authorization and capture: <https://docs.stripe.com/payments/place-a-hold-on-a-payment-method>
- Stripe usage-based billing and Metronome: <https://docs.stripe.com/billing/subscriptions/usage-based>
- Google Cloud budgets and alerts: <https://cloud.google.com/billing/docs/how-to/budgets>
- Google Cloud quotas: <https://cloud.google.com/docs/quotas/view-manage>
- Google Cloud Tasks overview: <https://cloud.google.com/tasks/docs/dual-overview>

### Provider Pricing References

Provider prices change frequently. Store provider rates in `provider_price_versions` with effective dates and review them monthly.

- Google Speech-to-Text pricing: <https://cloud.google.com/speech-to-text/pricing>
- Deepgram pricing: <https://deepgram.com/pricing>
- Groq pricing: <https://groq.com/pricing/>
- Gemini pricing: <https://ai.google.dev/gemini-api/docs/pricing>
- Canva developer docs: <https://www.canva.dev/docs/connect/>
