# Mowjaz AI Models and Deployment Brief

## Value-First Model Strategy for Media Work, AI Chat, and RFQ

**Purpose:** Recommend the AI models, service providers, backend approach, and deployment direction for Mowjaz.
**Audience:** Founder, AI/backend team, product team, and delivery partners.
**Last reviewed:** June 28, 2026.

This document is intentionally vendor-neutral. Mowjaz should not choose a model because of brand name, hype, or who recommended it. The default rule is:

> Pick the provider that gives the best Kuwaiti Arabic quality, English/Arabic writing quality, latency, reliability, and price for Mowjaz's real workflow.

No OpenAI API is recommended as the default stack in this document. OpenAI-origin open models may appear only as benchmark candidates when they are available through low-cost independent providers.

---

## 1. Executive Recommendation

Mowjaz should be built as a **Python backend with replaceable AI providers**, not as a workflow-only n8n product.

The best value-first starting stack is:

| Capability | Recommended starting choice | Why |
|---|---|---|
| Speech-to-text for Kuwaiti Arabic | Benchmark **Google Speech-to-Text V2 ar-KW dynamic batch**, **Deepgram Nova-3 Multilingual ar-KW**, and **Azure Speech ar-KW** | All have official Arabic/Kuwait or Arabic locale support. Google has very low batch pricing; Deepgram has strong multilingual/noisy audio positioning; Azure has custom speech support for ar-KW. |
| Cheap STT cost benchmark | Groq-hosted **Whisper Large v3 Turbo** | Very low listed price, but not officially ar-KW-specific. Use only as a benchmark, not as the automatic winner. |
| Main AI chat, RFQ, content writing | **Qwen3-32B** served through Groq first, self-hostable later | Strong price/performance, open model reference on Hugging Face, 100+ languages/dialects, agent/tool capability, long context. |
| Low-cost routing/classification | **Llama 3.1 8B Instant** or a smaller Qwen model | Cheap enough for intent detection, service classification, credit estimation, and simple extraction. |
| RAG embeddings | **BAAI/bge-m3** | Open, multilingual, long-document capable, supports hybrid retrieval. |
| Arabic writing benchmark | **Jais family** | Arabic/English model family optimized for Arabic. Use as an evaluator or fallback benchmark, not necessarily the main runtime model. |
| Image generation | **FLUX.1-schnell** first, with Gemini Flash Image as managed fallback | FLUX.1-schnell is Apache 2.0 and designed for fast image generation. Gemini Flash Image is useful where managed image generation/editing is worth the per-image cost. |
| Canva integration | Optional design/template/export layer | Useful for editable branded social posts, presentations, banners, and client-facing design workflows, but not a replacement for Mowjaz backend, AI generation, approvals, credits, or RFQ logic. |
| Reel suggestion | Transcript-first scoring with Qwen3 plus deterministic video tools; optional current low-cost Gemini Flash model for visual review | Cheaper than analyzing full videos with large multimodal models. Mowjaz should own the reel scoring logic. |
| Articles and presentations | Qwen3-32B plus brand RAG and deterministic templates | The model writes; Mowjaz controls structure, brand rules, layout, and exports. |
| Backend | **FastAPI + PostgreSQL + object storage + workers** | Better control over auth, credits, RFQ privacy, approvals, media processing, and audit logs. |
| AI orchestration | Mowjaz backend model router | One control layer chooses the right model/tool per task, sends only the needed context, tracks cost, and stores the audit trail. |
| Automation | n8n only for internal/admin automations | Good for integrations, not enough as the core customer product. |
| Primary cloud direction | **Google Cloud** in a GCC-friendly region, with provider-independent AI APIs | Good fit if using Google STT/Gemini options and regional infrastructure such as Doha or Dammam. Azure remains an enterprise alternative. |

---

## 2. Key Principle: Benchmark Before Final Selection

There is no honest public answer that proves one model is the best for **Kuwaiti Arabic, code-switching, business audio, noisy events, and marketing context**.

The recommendations in this document are starting candidates. Mowjaz should run a paid benchmark before finalizing the speech and writing stack.

Minimum benchmark dataset:

- 10 to 20 real Kuwaiti Arabic / English mixed recordings.
- Video and audio from events, interviews, meetings, and marketing situations.
- Male and female speakers where possible.
- Clean audio and noisy event audio.
- Human-corrected transcript ground truth.
- A few samples with brand names, local names, places, and industry terms.

Decision metrics:

- Arabic/Kuwaiti transcript accuracy.
- English/Arabic code-switching accuracy.
- Speaker separation quality.
- Timestamp quality for reels.
- Brand name and proper noun accuracy.
- Hallucination rate.
- Human correction time.
- Cost per media hour.
- Latency and reliability.

The winner should be whichever option reduces real human correction time at acceptable cost.

---

## 3. How Multiple Models Work Together

Mowjaz should not work as "one big AI model." It should work as a **controlled AI orchestration system**.

The backend decides:

- Which model or tool should be used.
- What information that model is allowed to see.
- What structured output is expected.
- How much credit the action should consume.
- Whether the output needs review or approval.
- Which model can be replaced later if a better value option appears.

The models do not directly control the product. The Mowjaz backend controls the flow.

### 3.1 Visual Model Map

Use this version when presenting the system to non-technical people.

The simple idea:

> Mowjaz is the manager. It sends each task to the right specialist model, then checks credits, privacy, and approvals before anything becomes final.

```mermaid
flowchart TD
    A[User request] --> B[Mowjaz backend]

    B --> C[Understand source]
    C --> C1[Speech-to-text for video/audio]
    C --> C2[Document extraction for PDF/files]

    B --> D[Find relevant knowledge]
    D --> D1[BGE-M3 searches brand and service knowledge]

    B --> E[Create output]
    E --> E1[Qwen writes, summarizes, and asks RFQ questions]
    E --> E2[FLUX or Gemini Flash Image creates images]
    E --> E3[FFmpeg renders reels/videos]
    E --> E4[Canva or templates create designs]

    B --> F[Control and protect]
    F --> F1[Credits]
    F --> F2[Roles and approvals]
    F --> F3[RFQ privacy]
    F --> F4[Audit history]

    E --> G[Review]
    F --> G
    G --> H[Final content or RFQ history]
```

### 3.2 Roles at a Glance

| Layer | What it does | Example models/tools |
|---|---|---|
| Source understanding | Understand uploaded video, audio, PDFs, and documents | Google STT, Deepgram, Azure Speech, document parsers |
| Knowledge retrieval | Finds the right brand/service information | BGE-M3 + pgvector or Qdrant |
| Generation | Creates text, questions, summaries, images, and content plans | Qwen3-32B, FLUX, Gemini Flash Image |
| Rendering/design | Turns content into final assets | FFmpeg, Mowjaz templates, Canva |
| Control layer | Protects money, privacy, approvals, and history | Mowjaz backend, credits, roles, audit logs |

### 3.3 What BGE-M3 Means

**BGE-M3 is a retrieval/embedding model, not a chatbot.**

Its job is to help Mowjaz find the right information before asking the main writing/chat model to answer.

For example, when a user asks:

> "Create a premium Kuwaiti Arabic caption for this campaign."

BGE-M3 helps retrieve:

- The client's tone of voice.
- Brand colors and design preferences.
- Approved Arabic examples.
- Words or claims to avoid.
- Relevant service requirements for RFQ flows.
- Similar previous approved outputs.

Then Qwen3-32B receives that selected context and writes the actual answer.

Simple explanation:

```text
BGE-M3 = search brain
Qwen3-32B = writing and reasoning brain
Mowjaz backend = controller and rule enforcer
```

Why BGE-M3 is useful for Mowjaz:

- It supports multilingual retrieval, useful for Arabic and English content.
- It can work with longer text chunks than many small embedding models.
- It helps Mowjaz avoid sending the entire customer history to the LLM.
- It makes answers more brand-aware because the LLM receives relevant brand snippets.
- It supports RAG, which means retrieval-augmented generation.

In practical terms:

```text
User request
-> BGE-M3 finds relevant brand/service knowledge
-> Qwen3 writes using only the selected context
-> Mowjaz stores the output and audit trail
```

### 3.4 Orchestration Graph

```mermaid
flowchart TD
    USER[User action] --> API[Mowjaz Platform API]
    API --> AUTH[Auth, roles, credits]
    AUTH --> ORCH[AI Orchestrator]

    ORCH --> STORE[(Files and generated assets)]
    ORCH --> DB[(Projects, history, approvals, credits)]

    ORCH --> STT[Speech-to-text provider]
    ORCH --> DOCS[Document extraction tools]
    ORCH --> RAG[BGE-M3 retrieval]
    RAG --> KB[(Brand profile, service catalog, approved examples)]

    ORCH --> ROUTER[Cheap router or classifier]
    ORCH --> LLM[Qwen3-32B main reasoning and writing]
    ORCH --> IMG[FLUX or Gemini image generation]
    ORCH --> VIDEO[Optional Gemini visual review]
    ORCH --> CANVA[Optional Canva template workflow]
    ORCH --> RENDER[FFmpeg and Mowjaz templates]

    STT --> ORCH
    DOCS --> ORCH
    RAG --> ORCH
    ROUTER --> ORCH
    LLM --> ORCH
    IMG --> ORCH
    VIDEO --> ORCH
    CANVA --> ORCH
    RENDER --> ORCH

    ORCH --> REVIEW[Review and approval]
    REVIEW --> LIBRARY[Content library or RFQ history]
```

### 3.5 Model Roles

| Role | Model or tool | What it does | What it should not do |
|---|---|---|---|
| Orchestrator | Mowjaz backend | Chooses providers, tracks credits, stores audit logs, enforces privacy and approvals | Should not be replaced by a chatbot or n8n workflow |
| Speech understanding | Google STT, Deepgram, Azure, or Groq Whisper benchmark | Turns video/audio into timestamps, transcripts, and speaker data | Should not decide final marketing messages |
| Retrieval | BGE-M3 + vector database | Finds the right brand rules, examples, service requirements, and RFQ knowledge | Should not chat with users or generate final content alone |
| Cheap router | Llama 3.1 8B Instant or smaller Qwen | Classifies intent, detects service type, estimates simple structure | Should not write final client-facing Arabic/English content |
| Main writer and reasoner | Qwen3-32B | Writes content, summarizes, plans reels, asks RFQ questions, creates structured outputs | Should not reveal identities or bypass approvals |
| Arabic benchmark | Jais family | Tests Arabic/English quality and may support evaluation or fallback | Should not be assumed better before benchmark |
| Image generator | FLUX.1-schnell or Gemini Flash Image | Creates campaign visuals or backgrounds | Should not be trusted to render final Arabic/English text |
| Video tools | FFmpeg, scene detection, optional Gemini visual review | Cuts, renders, reviews shortlisted visual moments | Should not analyze every full video unless needed |
| Design layer | Mowjaz templates or Canva | Produces editable/exportable designs and presentations | Should not own credits, approvals, RFQ, or source-of-truth history |

### 3.6 Data Flow Rules

Every model call should receive the minimum context needed for the task.

For example:

- STT receives media/audio, not the whole client history.
- BGE-M3 receives text chunks to retrieve relevant knowledge.
- Qwen3 receives the transcript, user notes, selected brand snippets, and output request.
- FLUX receives image prompts and visual direction, not confidential RFQ identity data.
- Canva receives approved template fields and assets, not raw private conversations unless needed.

Every output should be stored with:

- Source file or request.
- Model/provider used.
- Prompt or instruction version.
- Retrieved brand or service knowledge.
- Credit cost.
- User edits.
- Approval status.

Example for one social-post request:

| Step | Context sent |
|---|---|
| BGE-M3 retrieval | Brand profile chunks, approved examples, service/catalog text, and the user's request as search text |
| Qwen3-32B writing | User notes, selected source excerpts, selected brand snippets, output count, language, tone, and required JSON schema |
| FLUX/Gemini Flash Image | Approved visual prompt, style direction, aspect ratio, and non-sensitive brand assets only |
| Backend controls | Workspace ID, credit reservation, role permission, approval status, and audit metadata |

### 3.7 Product 1: Media Workflow Preview

```mermaid
flowchart TD
    A[User uploads video, audio, PDF, or document] --> B[Extract audio, text, and metadata]
    B --> C[Speech-to-text benchmark winner]
    B --> D[Document extraction]
    C --> E[Transcript with timestamps]
    D --> E
    E --> F[BGE-M3 retrieves brand profile and approved examples]
    F --> G[Qwen3 creates content plan]

    G --> H{Requested outputs}
    H -->|Reels| I[Qwen3 ranks candidate moments]
    I --> J[Optional Gemini visual review]
    J --> K[FFmpeg renders reels and subtitles]

    H -->|Posts and articles| L[Qwen3 writes bilingual copy]
    H -->|Presentations| M[Qwen3 creates slide structure]
    H -->|Images| N[FLUX or Gemini creates visuals]

    L --> O[Mowjaz templates or Canva]
    M --> O
    N --> O
    K --> P[Review and approval]
    O --> P
    P --> Q[Download, share, or save to content library]
```

### 3.8 Product 2: AI Chat and RFQ Flow Preview

```mermaid
flowchart TD
    A[User chats with Mowjaz AI] --> B[Cheap router classifies intent]
    B --> C{Request type}

    C -->|Creative content| D[BGE-M3 retrieves brand knowledge]
    D --> E[Qwen3 generates answer or creative output]
    E --> F[Review, edit, approve, export]

    C -->|Service RFQ| G[Service classifier maps request to service type]
    G --> H[BGE-M3 retrieves service requirements]
    H --> I[Qwen3 asks missing questions]
    I --> J{All required fields complete?}
    J -->|No| I
    J -->|Yes| K[Qwen3 creates RFQ summary]
    K --> L[Customer reviews and approves]
    L --> M[Backend anonymizes RFQ]
    M --> N[Mowjaz Agency Portal receives request]
    N --> O[Agency asks questions or sends quote]
    O --> P[Mowjaz routes inquiry back to customer]
    P --> Q[Customer accepts quote]
    Q --> R[Backend reveals approved agency contact]
    R --> S[Final summary and RFQ history]
```

### 3.9 Why This Multi-Model Design Is Better

- It is cheaper because small jobs use cheap models.
- It is safer because privacy and approvals live in the backend.
- It is more accurate because speech, retrieval, writing, image, and video tasks use different specialists.
- It is more flexible because Mowjaz can replace one provider without rebuilding the whole product.
- It creates a defensible product because Mowjaz owns the workflow, scoring, approvals, data, and learning loop.

---

## 4. Product 1: Media Work Model Stack

### 4.1 Upload Understanding

When users upload video, audio, PDFs, and documents, Mowjaz needs to understand the source before generating outputs.

Recommended components:

| Step | Model or tool | Notes |
|---|---|---|
| Audio extraction | FFmpeg | Deterministic media processing. |
| Speech-to-text | Google STT ar-KW, Deepgram Nova-3 Multilingual ar-KW, or Azure Speech ar-KW after benchmark | Do not choose only by sticker price. Accuracy matters more than raw API cost. |
| Speaker diarization | Prefer provider-native diarization when quality is good | Deepgram lists diarization as an add-on. Other providers need benchmark checks. |
| Document extraction | Python document parsers and OCR where needed | Use structured parsers before asking an LLM. |
| Summarization | Qwen3-32B | Use source-grounded summaries with references back to transcript or document sections. |
| Brand retrieval | BGE-M3 embeddings + PostgreSQL pgvector or Qdrant | Retrieves brand voice, design preferences, prohibited terms, approved examples, and disclaimers. |

### 4.2 Best Speech-to-Text Direction

Recommended decision:

1. **Start benchmark with Google Speech-to-Text V2 ar-KW dynamic batch** for async media uploads because Google lists Arabic (Kuwait) support and dynamic batch pricing is low.
2. **Benchmark Deepgram Nova-3 Multilingual ar-KW** where speaker diarization, noisy audio, multilingual audio, and far-field events matter.
3. **Benchmark Azure Speech ar-KW** when enterprise customers care about Microsoft ecosystem, custom speech, or regional procurement.
4. **Use Groq Whisper Large v3 Turbo only as a low-cost baseline**, because it is very cheap but not officially Kuwaiti-specific in the public sources reviewed.

This means the honest answer is:

> The best value candidate is Google dynamic batch if the quality is acceptable. The best production candidate for messy multilingual media may be Deepgram. Azure is the customization/enterprise option. The cheapest baseline is Groq Whisper, but it must not win unless it passes Kuwaiti tests.

### 4.3 Reel Suggestion

Mowjaz should not depend on one black-box "make reels" model.

Recommended approach:

1. Transcribe the media with timestamps.
2. Segment the transcript by topic, speaker, pause, and scene boundary.
3. Use Qwen3-32B to score candidate reel moments by:
   - Hook strength.
   - Clarity.
   - Emotional value.
   - Brand fit.
   - Business relevance.
   - Risk or sensitivity.
   - Arabic/English subtitle readiness.
4. Use FFmpeg and scene detection tools to create candidate cuts.
5. Optionally use the current low-cost Gemini Flash model for visual review of only shortlisted candidate windows, not the whole video.
6. Render final reels with Mowjaz-owned templates, subtitles, logo, lower thirds, and aspect ratios.

Example reel scoring output:

| Field | Meaning |
|---|---|
| `start_time` | Candidate start timestamp |
| `end_time` | Candidate end timestamp |
| `hook_strength` | 1-5 score for opening strength |
| `brand_fit` | 1-5 score for brand alignment |
| `risk` | `low`, `medium`, or `high` |
| `subtitle_readiness` | 1-5 score for clean subtitle generation |
| `reason` | Short explanation for reviewer |

The model suggests. Mowjaz owns the workflow, score, review screen, edits, approval, and rendering.

### 4.4 Social Posts, Articles, and Captions

Recommended model:

- Primary: **Qwen3-32B**.
- Retrieval: **BGE-M3** over client brand profile, approved examples, campaign notes, and uploaded source material.
- Optional Arabic benchmark: **Jais family** for comparing Arabic tone and MSA/English quality.

The writing model should generate:

- English posts.
- Arabic posts.
- Bilingual posts.
- Kuwaiti-style Arabic variants when requested.
- Articles.
- Captions.
- Campaign copy.
- Summaries.
- Hashtag sets.

Guardrails:

- Always include source grounding for claims.
- Avoid unsupported business claims.
- Keep brand voice and forbidden terms visible to reviewers.
- Track which source file, transcript section, and prompt generated each output.

### 4.5 Presentations

Presentations should be generated as structured content first, then rendered with brand templates.

Recommended stack:

- Qwen3-32B for slide outline, speaker notes, titles, summaries, and bilingual text.
- BGE-M3 retrieval for brand rules and source facts.
- Deterministic slide templates for layout, logo, colors, fonts, and export.
- Image generation only for supporting visuals, not for text-heavy slides.

Important rule:

> Do not rely on image models to render final Arabic/English slide text. Generate the text separately and place it using a proper presentation/layout renderer.

### 4.6 Image Generation

Recommended first choice:

- **FLUX.1-schnell** for low-cost drafts, concept art, campaign images, and creative visuals.

Why:

- Hugging Face lists FLUX.1-schnell as text-to-image with Apache 2.0 license.
- The model card describes it as a 12B rectified flow transformer suitable for high-quality output in 1 to 4 steps.
- It is available through API providers such as Replicate and fal.ai, and can later be self-hosted if volume justifies it.

Fallback/managed option:

- **Gemini Flash Image** when Mowjaz needs managed image generation/editing and can accept the listed per-image cost.

Production rule:

- For Arabic/English ads, banners, and social cards, generate the background or visual concept with the model, then overlay final text using Mowjaz templates. This avoids broken Arabic typography and misspelled English.

### 4.7 Canva Integration

Yes, Mowjaz can use Canva, but it should be used in the right layer.

Best use cases:

- Create editable branded social media designs from AI-generated copy and visuals.
- Generate presentations from structured slide content.
- Prepare banners, flyers, posters, and campaign assets using approved templates.
- Let users open a generated design in Canva for manual polish.
- Export final designs back to Mowjaz as PNG, JPG, PDF, PPTX, MP4, GIF, HTML, or other supported formats.

Recommended approach:

1. Mowjaz generates the content, image prompt, slide outline, campaign copy, and brand instructions.
2. Mowjaz fills a Canva brand template using approved fields such as headline, body text, CTA, date, logo, and background image.
3. The user edits the design in Canva if needed.
4. Mowjaz exports or stores the final file after approval.

Important limitation:

- Canva's Brand Template and Autofill APIs require Canva Enterprise access for the integration developer and the users acting through the integration. This makes Canva excellent for enterprise clients already using Canva, but risky as the only design-generation path for every Mowjaz customer.

Recommended product decision:

- Build Mowjaz's own basic export templates for core social posts, presentations, and banners.
- Add Canva as a premium/enterprise integration for customers who want editable Canva workflows.
- Use Canva Connect APIs when Mowjaz needs to create and sync Canva designs from the Mowjaz platform.
- Use Canva Apps SDK only if Mowjaz later wants to appear inside the Canva editor as a Canva app.

---

## 5. Product 2: AI Chat and RFQ Model Stack

### 5.1 General Chat

Recommended main model:

- **Qwen3-32B** through Groq for MVP and early scale.

Why:

- Hugging Face describes Qwen3 as supporting reasoning, instruction-following, agent capabilities, and 100+ languages/dialects.
- Groq lists Qwen3-32B with a long context and low token prices compared with many premium hosted models.
- The model can be self-hosted later if Mowjaz volume, privacy, or margins justify it.

Use cases:

- Campaign ideas.
- Image prompts.
- Social copy.
- Articles.
- Presentation drafts.
- RFQ question flow.
- Summary generation.
- Customer support inside Mowjaz.

### 5.2 RFQ Agent

The RFQ product should not be a free-form chatbot only. It should be a structured state machine assisted by an LLM.

Recommended architecture:

| Component | Recommended approach |
|---|---|
| Intent detection | Cheap classifier model such as Llama 3.1 8B Instant or small Qwen. |
| Service matching | RAG over Mowjaz service catalog using BGE-M3. |
| Question generation | Qwen3-32B, constrained by service templates. |
| Missing-field detection | Deterministic validation plus LLM assistance. |
| Customer review summary | Qwen3-32B with structured JSON output. |
| Agency anonymization | Backend rules, not model judgment. |
| Agency questions | Routed through Mowjaz, summarized by AI when useful. |
| Quote comparison | Deterministic table plus AI summary. |
| Finalization | AI summary after acceptance, then reveal approved agency contact/number. |

Privacy rule:

- The model should never decide when to reveal customer or agency identity.
- Identity reveal must be controlled by backend permissions and RFQ status.
- Before acceptance, agency and customer identity fields must be hidden at the data/API layer, not only in the UI.

### 5.3 RAG Knowledge Base

The RFQ agent needs a controlled knowledge base, not internet guessing.

Recommended knowledge sources:

- Mowjaz service catalog.
- Required fields for each service.
- Agency categories and capabilities.
- Pricing guidance if internally available.
- Past anonymized RFQs and accepted quotes.
- Client brand profiles.
- Legal/privacy rules.

Recommended retrieval model:

- **BAAI/bge-m3** for multilingual embeddings.

Recommended storage:

- PostgreSQL with pgvector for the MVP if the team wants simplicity.
- Qdrant if retrieval scale, filtering, or vector-specific operations become more important.

---

## 6. Backend Service vs n8n

### Recommendation

Use **Python/FastAPI as the core backend**.

Use **n8n only as an internal automation layer**.

### Why Python/FastAPI Should Own the Product

Mowjaz needs product-level control over:

- Authentication and roles.
- Workspace and brand profiles.
- File uploads and storage.
- Media processing.
- Credits and subscriptions.
- RFQ privacy.
- Agency/customer identity masking.
- Approval workflows.
- Generated content history.
- Audit logs.
- Provider switching.
- Cost tracking per action.
- Long-running AI/media jobs.

Those are core product capabilities, not simple workflow automations.

Recommended backend components:

| Area | Recommended tool |
|---|---|
| API backend | FastAPI |
| Database | PostgreSQL |
| Vector search | pgvector first, Qdrant later if needed |
| File storage | Cloud object storage |
| Background jobs | Cloud Tasks with Cloud Run worker handlers in the Google Cloud architecture |
| Long-running orchestration | Google Workflows later if RFQ/media workflows become complex |
| Media rendering | FFmpeg workers |
| Admin automations | n8n |

### Where n8n Is Useful

n8n can help with:

- Internal notifications.
- CRM sync.
- Email workflows.
- Manual agency alerts.
- Admin reporting.
- Prototype integrations.
- One-off operational tasks.

n8n should not be the source of truth for credits, RFQ privacy, approvals, or customer-facing workflow state.

---

## 7. Cloud Provider Direction

### Recommended Primary Cloud

Use **Google Cloud** as the primary starting cloud if the team is choosing from zero.

Reasons:

- Google Cloud lists Middle East availability for Cloud Run, Cloud SQL PostgreSQL, and Cloud Storage in Doha, Qatar and Dammam, Saudi Arabia.
- Google Speech-to-Text has Arabic (Kuwait) language support.
- Google dynamic batch STT pricing is attractive if quality passes the benchmark.
- Gemini models can be used selectively for multimodal review and image fallback.
- Cloud Run, Cloud SQL, Cloud Storage, and managed queues fit an MVP without overbuilding Kubernetes.

Suggested MVP deployment:

- Frontend: Vercel or Google Cloud Run.
- Backend API: Google Cloud Run.
- Workers: Cloud Run jobs or containerized workers.
- Database: Cloud SQL for PostgreSQL.
- Storage: Google Cloud Storage.
- Queue/cache: Managed Redis or equivalent.
- Search/RAG: pgvector in PostgreSQL first.
- Model APIs: Groq, Deepgram/Google/Azure speech, FLUX provider, Gemini as needed.

### Enterprise Alternative

Use **Azure** when:

- The first enterprise customer requires Microsoft procurement.
- Customer data residency/compliance points toward Azure.
- Azure Speech custom ar-KW training produces a clear benchmark win.
- The customer already uses Microsoft identity, security, and cloud operations.

Azure is a serious alternative, especially for speech customization and enterprise buyers, but it is not automatically the cheapest path.

### AWS

AWS should not be the default for this specific recommended stack unless:

- The development team already has strong AWS experience.
- A customer explicitly requires AWS.
- AWS pricing or regional constraints become better for Mowjaz after vendor quotes.

---

## 8. Credits and Cost Control

Mowjaz should price user actions through credits, but internally every action must map to measurable usage.

Track:

- Uploaded media minutes.
- Transcription provider and cost.
- Number of generated reels.
- Video rendering time.
- Input/output tokens by model.
- Image generation count and provider.
- Presentation slide count.
- RAG retrieval volume.
- RFQ submissions.
- Agency question cycles.
- Regeneration count.

Cost-control rules:

- Use cheap classifiers before expensive models.
- Analyze full video visually only when necessary.
- For reels, shortlist with transcript first, then visually inspect candidate windows.
- Cache brand profile retrieval.
- Cache summaries and transcript segments.
- Use batch processing for non-urgent jobs.
- Use templates for presentations and social visuals.
- Do not let users regenerate endlessly without visible credit impact.

---

## 9. Recommended Decision Gates

### Gate 1: Speech Benchmark

Select the STT provider only after testing Google, Deepgram, Azure, and Groq Whisper baseline on real Kuwaiti media.

Pass condition:

- Lowest human correction time at acceptable cost.
- Good timestamps for reels.
- Acceptable Arabic/English code-switching.
- Acceptable speaker labels if required.

### Gate 2: Writing Benchmark

Compare Qwen3-32B, Jais, and one managed fallback on:

- Arabic marketing quality.
- Kuwaiti-style tone when requested.
- English marketing quality.
- Bilingual post quality.
- RFQ question accuracy.
- JSON/structured output reliability.
- Cost per 1,000 typical user actions.

### Gate 3: Image Benchmark

Compare FLUX.1-schnell and Gemini Flash Image on:

- Brand-fit visuals.
- Prompt following.
- Arabic/English text handling.
- Speed.
- Cost.
- Commercial licensing comfort.

### Gate 4: Deployment Benchmark

Before enterprise launch:

- Run load tests for uploads, transcription, and reel rendering.
- Verify object storage costs.
- Verify queue and worker retry behavior.
- Verify identity masking in RFQ API responses.
- Verify audit logs and credit calculation.

---

## 10. Source-Backed Model and Provider Notes

| Area | Source-backed note |
|---|---|
| Google STT | Google lists Arabic (Kuwait) `ar-KW` for Chirp/long/short models, and dynamic batch pricing at $0.003/minute. |
| Deepgram STT | Deepgram Nova-3 lists Arabic variants including `ar-KW`; pricing lists Nova-3 Multilingual at $0.0058/min and $0.0092/min depending mode, with diarization add-on at $0.0020/min. |
| Azure Speech | Azure lists `ar-KW` for speech-to-text and custom speech with audio + human-labeled transcript support. |
| Groq Whisper | Groq lists Whisper Large v3 Turbo at $0.04/hour transcribed. Use as a cheap benchmark only. |
| Qwen3-32B | Hugging Face lists Apache 2.0 license, 32.8B parameters, 100+ languages/dialects, tool/agent capability, and long context. Groq lists Qwen3-32B pricing and speed. |
| BGE-M3 | Hugging Face describes BGE-M3 as multilingual, multi-function retrieval, and able to process up to 8192-token inputs. |
| Jais | Hugging Face describes Jais as bilingual Arabic-English, optimized for Arabic with strong English capabilities. |
| FLUX.1-schnell | Hugging Face lists FLUX.1-schnell as Apache 2.0, fast text-to-image, and available through multiple API providers. |
| Gemini | Google lists Gemini models for multimodal use and Flash Image pricing. Use selectively, not as the whole product brain. Recheck the exact active image model name and price before launch because Google image model names change. |
| Canva | Canva Connect APIs can create/sync assets and designs, generate designs from brand templates with Autofill, and export designs. Brand Template and Autofill usage has Canva Enterprise requirements. |
| FastAPI | FastAPI is a Python API framework with automatic docs and production-oriented API features. |
| Cloud Tasks / Cloud Run Jobs | Cloud Tasks handles controlled async dispatch and retries. Cloud Run Jobs handles heavier batch/render/export work. |
| n8n | n8n is useful for workflow automation, integrations, hosting, code, AI, and API workflows, but should not own core Mowjaz state. |
| Google Cloud | Google Cloud lists Middle East availability for Cloud Run, Cloud SQL PostgreSQL, Cloud Storage, and compute regions including Doha and Dammam. |
| Azure | Azure lists Qatar and other GCC geographies; it remains an enterprise alternative. |

---

## 11. References

### Speech-to-Text

- Google Speech-to-Text supported languages: <https://cloud.google.com/speech-to-text/docs/speech-to-text-supported-languages>
- Google Speech-to-Text pricing: <https://cloud.google.com/speech-to-text/pricing>
- Deepgram models and languages: <https://developers.deepgram.com/docs/models-languages-overview>
- Deepgram pricing: <https://deepgram.com/pricing>
- Azure Speech language support: <https://learn.microsoft.com/en-us/azure/ai-services/speech-service/language-support?tabs=stt>
- Groq pricing: <https://groq.com/pricing/>
- Hugging Face Whisper Large v3 Turbo model card: <https://huggingface.co/openai/whisper-large-v3-turbo>

### Language, Chat, RAG, and Arabic Models

- Hugging Face Qwen3-32B: <https://huggingface.co/Qwen/Qwen3-32B>
- Hugging Face BGE-M3: <https://huggingface.co/BAAI/bge-m3>
- Hugging Face Jais family 30B 16K chat: <https://huggingface.co/inceptionai/jais-family-30b-16k-chat>

### Image and Multimodal

- Hugging Face FLUX.1-schnell: <https://huggingface.co/black-forest-labs/FLUX.1-schnell>
- Gemini model list: <https://ai.google.dev/gemini-api/docs/models>
- Gemini pricing: <https://ai.google.dev/gemini-api/docs/pricing>
- Canva Connect APIs: <https://www.canva.dev/docs/connect/>
- Canva Autofill guide: <https://www.canva.dev/docs/connect/autofill-guide/>
- Canva export API: <https://www.canva.dev/docs/connect/api-reference/exports/create-design-export-job/>
- Canva Apps SDK: <https://www.canva.dev/docs/apps/>

### Backend and Deployment

- FastAPI documentation: <https://fastapi.tiangolo.com/>
- Google Cloud Tasks overview: <https://cloud.google.com/tasks/docs/dual-overview>
- Google Cloud Run Jobs: <https://cloud.google.com/run/docs/create-jobs>
- n8n documentation: <https://docs.n8n.io/>
- Google Cloud Run locations: <https://cloud.google.com/run/docs/locations>
- Google Cloud SQL PostgreSQL locations: <https://cloud.google.com/sql/docs/postgres/locations>
- Google Cloud Storage locations: <https://cloud.google.com/storage/docs/locations>
- Google Cloud regions and zones: <https://cloud.google.com/compute/docs/regions-zones>
- Azure geographies: <https://azure.microsoft.com/en-us/explore/global-infrastructure/geographies/>

---

## 12. Final Position

Mowjaz should not compete by claiming it has one magical model.

The defensible product is:

- Strong Kuwaiti Arabic benchmarking.
- Brand-aware bilingual generation.
- Owned reel scoring and rendering workflow.
- Controlled approval and audit history.
- RFQ privacy enforced by backend rules.
- Provider switching so Mowjaz can always move to the best value model.

The first technical build should therefore be a Python product platform with modular AI providers, not a model-only product and not a no-code workflow as the core.
