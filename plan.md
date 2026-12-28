# ConTrack — Single Source-of-Truth Architecture & Implementation Blueprint

> **Status:** Architecture Phase (Finalized `2026-12-28`). **No implementation code, PostgreSQL instance, or migrations exist yet.** Every file inside `ConTrack\` other than this `plan.md`, [`docs/reconciliation_proposal.md`](file:///D:/Projects/Graduation%20Project/ConTrack/docs/reconciliation_proposal.md), and `.gitignore` — **including `database/schema.sql`** — is strictly a **0-byte empty placeholder**.
>
> **Lineage:** Synthesized and reconciled from:
> - [`docs/reconciliation_proposal.md`](file:///D:/Projects/Graduation%20Project/ConTrack/docs/reconciliation_proposal.md) (approved with finalized overrides below)
> - [`Graduation_Project_Chapters_1-4.pdf`](file:///D:/Projects/Graduation%20Project/Graduation_Project_Chapters_1-4.pdf) (84 pages, Chapters 1–4; **`Thesis PDF`**)
> - `Ai Learning\` (`AI_Engineering_Learning_Roadmap_Standard.md` + 20 daily Arabic AI Engineering PDFs, 291 pages; **Day 6 missing PDF deferred from MVP v1**)

---

## 0. Finalized Architectural Decision Log (`2026-12-28`)

| # | Decision Area | Finalized Decision (Overrides Earlier Drafts) |
|---|---|---|
| **D1** | **Roles & Subscriptions (MVP)** | **Exactly 2 roles only:** `User` (1:1 isolated `Workspace`, extensible later) and `PlatformAdmin` (**zero access to user contract contents** and no impersonation). Subscription plans/quotas are **manually assigned by `PlatformAdmin`** in MVP (**no payment gateway**). Standardize tenant discriminator to **`workspace_id`** everywhere (retires `tenant_id` / `CustomerId` / `app.customer_id`). |
| **D2** | **Frontend / UI** | Primary production client is **Flutter (Mobile + Web)** owned by a separate team/repo (**do NOT scaffold Flutter inside `ConTrack`**). Keep `dev_ui_prototype/.gitkeep` solely as an optional placeholder boundary for a quick React dev/demo prototype against backend APIs. |
| **D3** | **AI Models (Free Tier Only in MVP)** | No paid LLM/API subscriptions in MVP. Place all LLM, Vision/OCR, and Embedding providers behind configurable interfaces (`ILLMService`, `IOcrService`, `IEmbeddingService`) and `LLMOptions` so model IDs swap cleanly without code changes. Treat `gemini-3.5-flash-lite`, `gemini-3.8-flash`, and `gemini-embedding-001` as **candidate baselines**. Document **`embedding_dim` (`768` candidate baseline)** as configurable until the chosen free-tier model is locked. **Synthetic / anonymised contracts only** during dev & eval (Egyptian PDPL Law No. 151/2020 & Decree No. 816/2025). |
| **D4** | **Retrieval & Reranking** | Use **3-branch hybrid search** (`Exact` + `FTS` + `Vector`) merged via **Reciprocal Rank Fusion (`RRF`)** — fix `IRankFusionService.Fuse` to accept `exactResults`, `keywordResults`, and `vectorResults`. Keep `IRerankingService` pluggable with an **RRF pass-through default** in MVP (benchmark Cross-Encoder later if Golden QA requires it). |
| **D5** | **Notifications & Mobile Extras** | Defer concrete Email / Push / WhatsApp provider implementations until a later phase. Retain clean **`INotificationSender`** and **`IConsentService`** interfaces only (`src/ConTrack.Infrastructure/Notifications/.gitkeep` placeholder). Core backend remains MVP priority. |
| **D6** | **Controller Cleanup** | Fold `POST /api/documents/{id}/reprocess` into `ContractsController.cs` as **`POST /api/contracts/{id}/reprocess`**. **`DocumentsController.cs` deleted.** Retire all 24 redundant 0-byte alias placeholders (Section 9). |
| **D7** | **Day 6 & Runtime** | **Defer Day 6 (`Tool / Function Calling`)** out of MVP v1. Target **`.NET 10 LTS` (`net10.0`, C# 14)** with compatible `Npgsql` / `EF Core 10` / `Pgvector` packages. |
| **D8** | **Database Phase Gate** | Architecture phase only — **do NOT spin up PostgreSQL, run migrations, or write SQL/code yet.** Keep `database/schema.sql` strictly as a **0-byte empty placeholder**; the reconciled 28-table specification lives in Section 5 below. |

---

## 1. Project Overview, Scope & Safety Boundaries

- **Project Name:** `ConTrack` — **`AI-Assisted Contract Analysis & Management System`** (multi-tenant SaaS platform; replaces the ambiguous earlier working label "smart contract" per `Thesis PDF §2.1, p. 22`).
- **Initial Domain Scope (MVP):** Bilingual (**Arabic and English**) **real-estate sale/purchase and rental contracts** covering **houses, shops, land, and apartments** (`Thesis PDF §1.6, pp. 16–17`, `Fig. 3`). **Old-rent exceptional laws are excluded** and flagged as `OutOfScope` rather than analyzed (`Thesis PDF §2.4.5, p. 33`). Schema stays extensible for future contract types.
- **Input Formats:** Printed born-digital **PDF** (`PdfPig`), **Word `.docx`** (`Open XML SDK`), scanned/image-based PDFs, and **mobile camera photographs** (`.jpg`/`.png`). Fully handwritten contracts are outside formal MVP scope (`Thesis PDF §1.6, pp. 17–18`).
- **Architecture Style:** **4-layer Clean Architecture `Modular Monolith`** (inward dependencies only: `Api → Application & Infrastructure`, `Infrastructure → Application & Domain`, `Application → Domain`, `Domain → none`) on **`.NET 10 LTS` (`net10.0`, C# 14)** (`Day 21, pp. 1–2`). Prefer modularity before distributed complexity; background workers/queues scale out later only when load demands.
- **Core Capabilities:**
  1. **Isolated Multi-Tenant Workspaces & Manual SaaS Plans:** 1:1 `User` ↔ `Workspace` (enforced by `workspace_id` + PostgreSQL RLS), `PlatformAdmin` operational dashboard with **zero access to contract content**, manually assigned `subscription_plans` / `workspace_subscriptions`, and `IQuotaEnforcer`.
  2. **Structured Data Path (Ingestion → 4-Gate Extraction → Review):** `Digital/OCR Text → 3-Copy Preservation → Schema-Constrained LLM Extraction → 4 Validation Gates → Transactional SQL → Mandatory Human Confirmation (PendingReview → Confirmed)`.
  3. **Dual-Corpus RAG & Conversational Path:**
     - **Automated Legal Review:** Compares contract clauses against the shared, read-only, **date-versioned Egyptian `legal_provisions` corpus** → produces 4-category alerts (`MissingInfo`, `InternalContradiction`, `AmbiguousClause`, `PotentialLegalRisk`) + verified `AlertCitation`s or explicit abstention.
     - **AI Chat (`ChatSession` / `ChatMessage`):** ChatGPT-style conversational interface over either a single contract or the entire `workspace_id`, querying tenant-scoped `document_chunks` (`[C*]`) and shared date-versioned `legal_provisions` (`[L*]`) via separate SQL branches → 3-way hybrid search → `RRF` → pluggable reranker → grounded generation → citation/date verification → abstention if insufficient.
  4. **Post-Signature Lifecycle (Core Backend Ready):** Confirmed obligations (incl. recurring payments & `currency`), payment tracking (`FR-10`: user marks paid/unpaid — no rent payment processing), reminders & consent schema (`INotificationSender` / `IConsentService` interfaces ready; concrete providers deferred), dashboard summaries, and PDF/Excel report export.
- **Non-Negotiable Domain Posture & Safety Boundaries:**
  - **Legal Decision Support Only:** Never binding legal advice or a substitute for a qualified lawyer (`Day 1 p. 20; Day 21 p. 9; Thesis PDF §1.1 p. 11`).
  - **No Training / Fine-Tuning:** Uses pre-trained cloud APIs + RAG over curated statutes only (`Day 1 p. 15; Thesis PDF §1.6 p. 18`).
  - **AI Model Is Outside the Security Boundary:** Auth, RBAC, `workspace_id` RLS, quota enforcement, 4-gate validation, DB transactions, and deterministic date/math checks live strictly in backend code — never in prompts (`Day 14 pp. 3,17; Day 21 pp. 7,9`).
  - **Synthetic / Anonymised Data Only in Dev & Eval:** Free-tier / unpaid Gemini API terms may allow provider product improvement (`Thesis PDF §2.6.3 p. 37`); production requires paid tier, local PII redaction (`IPiiRedactionService`), explicit consent, TLS 1.2+, AES-256 at rest, RLS, and Egypt PDPL Law 151/2020 + Decree 816/2025 cross-border transfer permits (`NFR-09 p. 54`).

---

## 2. End-to-End Architecture & Data Flow Diagrams (Mermaid)

### 2.1 High-Level System Architecture

```mermaid
flowchart TD
    Flutter["Production Client: Flutter Mobile & Web<br/>(Separate Team / Repo — NOT inside ConTrack)"]
    DevUI["Optional Dev/Demo Prototype: React<br/>(dev_ui_prototype/.gitkeep boundary only)"]
    API["Presentation: ConTrack.Api (.NET 10 LTS / C# 14)<br/>Controllers, JWT Auth, 2-Role RBAC (User | PlatformAdmin),<br/>WorkspaceContextMiddleware, CorrelationId, GlobalExceptionHandler"]
    App["Application: ConTrack.Application<br/>Auth, Subscriptions/Quota, Ingestion Router, 4-Gate Extraction,<br/>Consistency & Legal Review, Dual-Corpus Hybrid RAG, Chat, Obligations, Admin"]
    Domain["Domain: ConTrack.Domain<br/>28 Entities, 20 Enums, Rules (NO external deps)"]
    Abs["Application Abstractions<br/>(ILLMService, IOcrService, IEmbeddingService, IDocxTextExtractor,<br/>IPdfTextExtractor, IVectorSearchRepository, INotificationSender, IConsentService, ...)"]
    Infra["Infrastructure: ConTrack.Infrastructure<br/>PdfPig, Open XML SDK, Swappable Free-Tier LLM/OCR/Embedding Adapters,<br/>EF Core 10 / Npgsql / Pgvector, Reports, Security, Exact Cache, Deferred Notifications"]
    PG[("PostgreSQL 16+ + pgvector + RLS<br/>28 Tables | UUID PKs | snake_case | VECTOR(768 candidate)<br/>Tenant-isolated workspace_id + Shared legal_provisions")]
    Obj["Private Object Storage<br/>(Raw PDFs, DOCX & Original Page Images)"]
    Secrets["User Secrets / Vault / .env<br/>(Zero committed secrets)"]
    Obs["Observability (Metadata Only)<br/>ILogger, OpenTelemetry, ProblemDetails, Correlation ID"]

    Flutter -->|"HTTPS + JWT"| API
    DevUI -.->|"HTTPS + JWT (dev only)"| API
    API --> App
    App --> Domain
    App --> Abs
    Infra -.->|"implements"| Abs
    Infra --> PG
    Infra --> Obj
    Infra --> Secrets
    API -.-> Obs
    App -.-> Obs
    Infra -.-> Obs
```

### 2.2 Document Ingestion, 3-Copy Preservation, Extraction & Legal Review Pipeline

```mermaid
flowchart TD
    Up["POST /api/contracts (202 Accepted)<br/>Role=User -> Extract workspace_id from JWT -> IQuotaEnforcer"]
    ValFile["Validate File: Magic Bytes, Extension (.pdf/.docx/.jpg/.png),<br/>Size, Page Cap, Encryption, Malware Scan"]
    Store["Save Raw File in Private Object Storage<br/>Create Contract (Processing) + ProcessingJob (Uploaded)"]
    Route{"DocumentIngestionRouter<br/>Format & Per-Page Check"}
    Docx["DOCX: Open XML SDK<br/>(Direct Text + Check Embedded Images)"]
    PdfDig["Digital PDF Page: PdfPig<br/>(Coordinate Reading Order + 5 Quality Signals)"]
    Qual{"Page Quality OK?"}
    OCR["Scanned / Poor / Image Page:<br/>IOcrService (Free-Tier Vision LLM candidate: gemini-3.5-flash-lite)<br/>Note: nullable confidence & bounding_box"]
    Keep3["3-Copy Data Preservation (document_pages + document_tables)<br/>1. original_text (Immutable — NEVER overwrite)<br/>2. normalized_text (Safe Arabic normalization)<br/>3. table_json (JSONB)"]
    Extract["Structured Extraction (ExtractionFast profile, Temp=0)<br/>JSON Schema + untrusted XML delimiters + null on missing"]
    Gates["4-Gate Validation (ExtractionValidationService)<br/>1. JSON Parse -> 2. Schema/DTO -> 3. Business/Domain Rules<br/>4. Source/Evidence Verification (maxAttempts=2 on Parse/Schema ONLY)"]
    Chunk["Structure-Aware + Recursive Chunking<br/>(contract_clauses + document_chunks w/ Contextual Headers)<br/>Batch IEmbeddingService -> VECTOR(embedding_dim) + TSVECTOR"]
    Scope{"In Supported Scope?<br/>(Real-estate Sale/Rental, NOT Old-Rent)"}
    OutScope["Status = OutOfScope<br/>(Report clearly; skip statutory check)"]
    Review["Dual-Corpus Legal Review (DeepLegalReview profile)<br/>Consistency Rules + Shared legal_provisions pre-filtered<br/>by contract_type & ref_date -> Verify Citations or Abstain -> Alerts"]
    Pending["Status = PendingReview (Mandatory Human Gate)<br/>Show extracted values & alerts beside original image + verbatim text"]
    Confirm["POST /api/contracts/{id}/review (User Confirms/Edits)<br/>Audit-logged in human_review_records -> Status = Confirmed<br/>Only Confirmed obligations reach Dashboard & Reminders"]

    Up --> ValFile --> Store --> Route
    Route -->|".docx"| Docx --> Keep3
    Route -->|".pdf"| PdfDig --> Qual
    Qual -->|"Good"| Keep3
    Qual -->|"Empty/Garbled/Image"| OCR --> Keep3
    Route -->|".jpg/.png"| OCR
    Keep3 --> Extract --> Gates
    Gates --> Chunk --> Scope
    Scope -->|"No"| OutScope
    Scope -->|"Yes"| Review --> Pending --> Confirm
```

### 2.3 Online Dual-Corpus Hybrid RAG Sequence Diagram (AI Chat)

```mermaid
sequenceDiagram
    actor User
    participant API as ChatController
    participant MW as WorkspaceContextMiddleware
    participant QA as QueryAnalysisService
    participant Emb as IEmbeddingService
    participant HS as HybridSearchService
    participant DB as PostgreSQL + pgvector
    participant RRF as RankFusionService (3-Way)
    participant RR as IRerankingService (RRF Pass-Through)
    participant Ctx as ContextAssemblyService
    participant LLM as ILLMService (Temp=0)
    participant Val as CitationValidationService

    User->>API: POST /api/chat/sessions/{id}/messages
    API->>MW: Validate JWT (Role='User', workspace_id) & Quota
    MW->>DB: SET LOCAL app.user_role='User', app.workspace_id=@ws
    API->>QA: AnalyzeAsync(question, session.contract_id, ct)
    QA-->>API: ParsedQuery (article/clause IDs, contract_type, ref_date, keywords, semantic_query)
    API->>Emb: GenerateEmbeddingAsync(semantic_query, ct)
    Emb-->>API: queryEmbedding (must match stored embedding_model & dim)

    par Tenant-Scoped Branch (document_chunks — RLS enforced)
        HS->>DB: Exact + FTS(content_tsv) + Vector(<=>) WHERE workspace_id=@ws AND is_active=true (+ optional contract_id)
        DB-->>HS: contractExact, contractKeyword, contractVector
    and Shared Read-Only Corpus Branch (legal_provisions — NO workspace_id)
        HS->>DB: Exact + FTS(content_tsv) + Vector(<=>) WHERE is_published=true AND contract_type=@type AND effective_from<=@ref AND (effective_to IS NULL OR effective_to>=@ref)
        DB-->>HS: lawExact, lawKeyword, lawVector
    end

    HS->>RRF: Fuse(exactResults, keywordResults, vectorResults) per corpus
    RRF-->>HS: Fused candidates
    HS->>RR: RerankAsync(query, candidates, ct) (MVP: pass-through)
    RR-->>Ctx: Ranked contract + legal passages
    Ctx-->>API: AssembledContext ([C1..Cn], [L1..Lm], untrusted XML tags, token budget)

    alt Insufficient Evidence
        API-->>User: Explicit Abstention (has_sufficient_evidence = false)
    else Sufficient Evidence
        API->>LLM: Grounded prompt (ChatQa profile, Temp=0)
        LLM-->>API: Draft answer + cited [C*]/[L*] IDs + quotes
        API->>Val: Verify ID retrieved, workspace authorized, quote matches stored text, statute valid on @ref_date
        alt Any Citation Fails Validation
            API-->>User: Explicit Abstention (reject unverified claim)
        else All Verified
            API->>DB: Save chat_messages + chat_message_citations + api_usage_logs (metadata only)
            API-->>User: 200 OK (Answer + Verified Citations + Decision-Support Notice)
        end
    end
```

### 2.4 Unified Contract Status & Pipeline Stage State Machine

Separating technical **`pipeline_stage`** from user-facing **`status`** keeps retries/reprocessing granular without cluttering the UI:
- **`pipeline_stage`:** `Uploaded → Classifying → ExtractingText → Normalizing → ExtractingFields → Validating → ChunkingAndEmbedding → ReviewingLegal → ReadyForReview` *(side states: `NeedsOcrReview`, `OutOfScope`, `Failed`)*.
- **`status` (UX):** `Processing` → `PendingReview` (mandatory HITL gate) → `Confirmed` (visible on dashboard & eligible for reminders) → `Expired` / `Deleted` *(side states: `OutOfScope`, `Failed`)*.

---

## 3. Reconciled Technology Stack, Free-Tier Models & Config Parameters

| Component | Technology / Candidate | Version / Target | Exact Configuration / Constraint | Source / Decision |
|---|---|---|---|---|
| **Runtime & Backend** | `C#`, `ASP.NET Core Web API` (`Modular Monolith`) | **`.NET 10 LTS` (`net10.0`, C# 14)** | 4-layer Clean Architecture; `CancellationToken` on every async method | **D7**; `Day 21, p. 2` |
| **Database & Vectors** | `PostgreSQL` + `pgvector` + `pgcrypto` | PostgreSQL **16+** (compatible `EF Core 10`, `Npgsql`, `Pgvector` packages) | **Architecture phase: `schema.sql` stays 0 bytes (D8).** `UUID` PKs, `snake_case`, `HNSW (vector_cosine_ops)`, `GIN (content_tsv)`, RLS on tenant tables | **D7, D8**; `Day 13, pp. 3–7; Day 21, pp. 4,7` |
| **Digital Doc Parsers** | `PdfPig` (`.pdf`), `Open XML SDK` (`.docx`) | Compatible `.NET 10` versions (pin in Phase 0) | Coordinate-based reading order for Arabic/multi-column PDFs; embedded-image check for `.docx`; zero AI cost | `Day 16, pp. 4,9; Thesis PDF §2.8.4 p. 43` |
| **OCR / Vision & Fast Extraction (Free Tier)** | Swappable via `IOcrService` + `ILLMService` (`ExtractionFast` profile). **Candidate:** `gemini-3.5-flash-lite` | Free tier only in MVP (verify live API before Phase 0) | **Caveat (`Thesis PDF §2.4.1 p. 26`):** multimodal VLMs do **NOT** yield reliable token-level confidence or bounding boxes → store `ocr_confidence`/`bounding_box` as **nullable**; rely on deterministic checks + original image + HITL confirmation. `Temp = 0.0`, `Top-P = 1.0`. | **D3**; `Thesis PDF §2.4.1, §2.8.4 p. 44` |
| **Deep Legal Review & Chat LLM (Free Tier)** | Swappable via `ILLMService` (`DeepLegalReview`, `ChatQa` profiles). **Candidate:** `gemini-3.8-flash` | Free tier only in MVP (verify live API & rate limits) | Configured via `LLMOptions` task-profile map — never hard-coded. `Temp = 0.0` for extraction/review/grounded QA; `Temp = 0.7` only for optional creative summarization (`Day 2, p. 11`). | **D3**; `Thesis PDF §2.8.4 p. 44` |
| **Embeddings (Free Tier)** | Swappable via `IEmbeddingService`. **Candidate:** `gemini-embedding-001` | Configurable **`embedding_dim` (`768` candidate baseline)** | `768 × 4 bytes = 3,072 bytes (~3.0 KB)/vector` raw (50% smaller than 1536). Always store `embedding_model` + `embedding_dim`. Switching either requires full re-embedding of **both** `document_chunks` & `legal_provisions`. | **D3**; `Thesis PDF §2.8.4 p. 44` |
| **Hybrid Search, RRF & Reranking** | `Exact` + PostgreSQL FTS (`TSVECTOR` / `ts_rank_cd`) + `pgvector` (`<=>`) → **`RRF`** → pluggable `IRerankingService` | MVP: **RRF pass-through** (no mandatory Cross-Encoder) | **`IRankFusionService.Fuse` MUST accept all 3 lists** (`exactResults`, `keywordResults`, `vectorResults`). **`ts_rank_cd` is NOT `BM25`** (configure Arabic normalization/`simple` dict; benchmark true BM25 later). `RRF k` & similarity cutoff calibrated in Phase 6/9. | **D4**; `Day 19, pp. 10–14` |
| **Auth, Security & Encryption** | `JWT` (short-lived access) + rotating hashed `refresh_tokens`, Argon2id/bcrypt hashing, field-level encryption (`FieldEncryptionService` for `national_id_encrypted`) | Built-in / pin packages in Phase 0 | **2 roles only:** `User`, `PlatformAdmin`. `PlatformAdmin` JWT has NO `workspace_id`. TLS 1.2+ in transit, AES-256 at rest, private object storage with short-lived/proxied access. | **D1**; `Thesis PDF §2.6.3 p. 37, FR-01 p. 53` |
| **Validation & Serialization** | `System.Text.Json`, `Data Annotations`, `FluentValidation` | Built-in + pin `FluentValidation` | `PropertyNameCaseInsensitive = true`; `JsonStringEnumConverter`; `additionalProperties: false` on extraction JSON schemas; `>= 2` parties; valid currency (`EGP`, `USD`, `EUR`); `end_date >= start_date`; `total_amount >= 0` (nullable if missing). | `Day 4 p. 14; Day 5 pp. 6,9; Day 14 p. 13` |
| **HTTP Resilience, Errors & Caching** | `IHttpClientFactory` (typed clients), `IOptions<LLMOptions>`, `ProblemDetails`, `GlobalExceptionHandler`, `ExactCacheService` | Built-in (optional Polly in Phase 3) | `Timeout = 60s`; backoff `1s → 2s → 4s → 8s` + jitter; honor `Retry-After` on `429`; `maxAttempts = 2` on parse/schema only; exact cache key includes `workspace_id`. | `Day 9 p. 9; Day 10 pp. 7–13; Day 14 pp. 11–14,19` |
| **Logging & Observability** | `ILogger<T>`, `OpenTelemetry`, `CorrelationIdMiddleware` | Pin in Phase 0 | **Metadata only** (never log API keys, auth headers, PII, prompts, raw LLM output, or contract text). | `Day 10 p. 11; Day 14 p. 14; Day 21 p. 7` |
| **Notifications & Consent** | Interfaces only: `INotificationSender`, `IConsentService` | **Concrete providers deferred** | Email / Push / WhatsApp adapters deferred; schema & webhook contract preserved. Minimal-payload rule: **obligation type + due date only** (no national ID or contract text). | **D5**; `Thesis PDF §4.14.3 p. 78` |
| **Reports** | `PdfReportExporter`, `ExcelReportExporter` | Pin PDF/XLSX libs in Phase 0 | Filtered contracts, payments & obligations exports (`FR-13`, `UC-10`). | `Thesis PDF p. 53, p. 61` |
| **Frontend Clients** | **Production:** Flutter (Mobile + Web) — **separate repo**. **Dev/Demo:** optional React (`dev_ui_prototype/`). | External | Do NOT scaffold Flutter inside `ConTrack`. | **D2**; `Thesis PDF §1.4 p. 14, NFR-07 p. 54` |
| **Python Prototypes (Optional)** | Python `.venv`, `pydantic==2.12.0`, `requests==2.32.5`, `httpx`, `python-dotenv` | Optional sandbox | `json.dumps(..., ensure_ascii=False)` for Arabic; `.env` excluded in `.gitignore`. Do NOT split into microservice without need. | `Day 8 pp. 2–12` |
| **Tool / Function Calling** | Day 6 (`GetContractById`, `CheckClauseCompliance`) | **Deferred out of MVP v1** | All DB reads/writes remain strictly deterministic backend orchestration. | **D7** |

---

## 4. Clean Repository Architecture Tree (Exact Live Disk Layout)

> Every file below (except `plan.md`, `docs/reconciliation_proposal.md`, and `.gitignore`) is currently a **0-byte empty placeholder** on disk (**215 total files** in `ConTrack\`, of which **212 are 0-byte placeholders**). All 24 redundant alias placeholders + `DocumentsController.cs` have been removed.

```text
ConTrack/
├── .gitignore                                       # Existing (2084 B) — must exclude .env, secrets, bin/obj
├── ConTrack.sln                                     # .NET 10 solution
├── plan.md                                          # THIS FILE — Single source-of-truth blueprint
├── docs/
│   └── reconciliation_proposal.md                   # Approved gap/conflict audit (49 KB)
├── database/
│   └── schema.sql                                   # 0-byte placeholder (DO NOT populate SQL until Phase 1)
├── dev_ui_prototype/
│   └── .gitkeep                                     # [D2] Optional quick React dev/demo prototype boundary (NO Flutter here)
├── python_prototypes/
│   ├── .env.example                                 # Env var names only (LLM_API_KEY, LLM_BASE_URL)
│   └── requirements.txt                             # pydantic==2.12.0, requests==2.32.5, httpx, python-dotenv
├── src/
│   ├── ConTrack.Domain/                             # Innermost layer (zero external dependencies)
│   │   ├── ConTrack.Domain.csproj                   # TargetFramework: net10.0
│   │   ├── Entities/                                # 28 Entities — 1:1 with Section 5 database tables
│   │   │   ├── Alert.cs                             # alerts
│   │   │   ├── AlertCitation.cs                     # alert_citations
│   │   │   ├── ApiUsageLog.cs                       # api_usage_logs (metadata only)
│   │   │   ├── AuditLog.cs                          # audit_logs (metadata only, append-only)
│   │   │   ├── ChatMessage.cs                       # chat_messages
│   │   │   ├── ChatSession.cs                       # chat_sessions
│   │   │   ├── Citation.cs                          # chat_message_citations (backend-verified [C*]/[L*])
│   │   │   ├── Contract.cs                          # contracts (dual status + pipeline_stage)
│   │   │   ├── ContractAiAnalysis.cs                # contract_ai_analyses
│   │   │   ├── ContractClause.cs                    # contract_clauses (logical legal units)
│   │   │   ├── ContractParty.cs                     # contract_parties (encrypted PII + consent)
│   │   │   ├── Document.cs                          # documents (versioned PDF/DOCX/image)
│   │   │   ├── DocumentChunk.cs                     # document_chunks (3-copy + TSVECTOR + VECTOR(dim))
│   │   │   ├── DocumentPage.cs                      # document_pages (original_text immutable + normalized)
│   │   │   ├── DocumentTable.cs                     # document_tables (JSONB)
│   │   │   ├── ExtractedField.cs                    # extracted_fields (4-gate + HITL confirmation)
│   │   │   ├── ExtractionEvidence.cs                # extraction_evidence (quote + nullable bbox)
│   │   │   ├── HumanReviewRecord.cs                 # human_review_records
│   │   │   ├── LegalProvision.cs                    # legal_provisions (shared read-only, date-versioned)
│   │   │   ├── Notification.cs                      # notifications (minimal payload)
│   │   │   ├── Obligation.cs                        # obligations (currency + recurrence + confirmed gate)
│   │   │   ├── ProcessingJob.cs                     # processing_jobs
│   │   │   ├── RefreshToken.cs                      # refresh_tokens
│   │   │   ├── ReminderSetting.cs                   # reminder_settings
│   │   │   ├── SubscriptionPlan.cs                  # subscription_plans
│   │   │   ├── User.cs                              # users (User | PlatformAdmin)
│   │   │   ├── Workspace.cs                         # workspaces (1:1 per User in MVP)
│   │   │   └── WorkspaceSubscription.cs             # workspace_subscriptions (manually assigned by Admin)
│   │   ├── Enums/                                   # 20 Domain enums
│   │   │   ├── AlertCategory.cs                     # MissingInfo, InternalContradiction, AmbiguousClause, PotentialLegalRisk
│   │   │   ├── AlertReviewStatus.cs                 # Open, Accepted, Dismissed
│   │   │   ├── CitationSourceType.cs                # ContractChunk, LegalProvision
│   │   │   ├── ConsentStatus.cs                     # NotRequested, Pending, Granted, Withdrawn, Declined
│   │   │   ├── ContractStatus.cs                    # Processing, PendingReview, Confirmed, Expired, OutOfScope, Failed, Deleted
│   │   │   ├── ContractType.cs                      # Sale, Rental (active MVP); Commercial, Employment, Service, NDA, Other, Unknown
│   │   │   ├── DocumentSourceType.cs                # Digital, Ocr, Hybrid
│   │   │   ├── FieldExtractionStatus.cs             # Found, Inferred, NotFound, Ambiguous
│   │   │   ├── GoverningRegime.cs                   # CivilCode, Law4Of1996, OldRentExcluded, Unknown
│   │   │   ├── LegalInstrumentType.cs               # Law, Decree, Regulation
│   │   │   ├── NotificationChannel.cs               # App, Email, WhatsApp
│   │   │   ├── NotificationStatus.cs                # Pending, Sent, Failed, SkippedNoConsent, Cancelled
│   │   │   ├── ObligationType.cs                    # Payment, Deposit, Handover, Maintenance, Notice, Renewal, Other
│   │   │   ├── PartyRole.cs                         # Seller, Buyer, Landlord, Tenant, FirstParty, SecondParty, Other
│   │   │   ├── PaymentStatus.cs                     # Unpaid, Paid, Overdue, NotApplicable
│   │   │   ├── PipelineStage.cs                     # Uploaded .. ReadyForReview (+ NeedsOcrReview, OutOfScope, Failed)
│   │   │   ├── PropertyType.cs                      # House, Shop, Land, Apartment, NotApplicable
│   │   │   ├── SubscriptionStatus.cs                # Trial, Active, PastDue, Expired, Cancelled
│   │   │   ├── UserRole.cs                          # User, PlatformAdmin  [D1: EXACTLY 2 ROLES]
│   │   │   └── VerificationStatus.cs                # Pending, Verified, Rejected, NeedsReview
│   │   └── Rules/.gitkeep
│   ├── ConTrack.Application/
│   │   ├── ConTrack.Application.csproj              # Refs: ConTrack.Domain
│   │   ├── Abstractions/                            # 43 Application-facing interfaces
│   │   │   ├── IAdminService.cs, IApiUsageLogger.cs, IAuditLogger.cs, IAuthService.cs
│   │   │   ├── ICacheService.cs, IChatService.cs, IConsentService.cs [D5], IConsistencyCheckService.cs
│   │   │   ├── IContextAssemblyService.cs, IContractChunkingService.cs, IContractExtractionService.cs
│   │   │   ├── IContractPromptBuilder.cs, IContractRepository.cs
│   │   │   ├── IContractRetrievalService.cs         # *Note: legacy-retained; fold behind IHybridSearchService in Phase 2
│   │   │   ├── IDashboardService.cs, IDocxTextExtractor.cs, IEmbeddingService.cs [D3]
│   │   │   ├── IExactSearchService.cs, IExtractionQualityEvaluator.cs, IFileStorage.cs
│   │   │   ├── IHybridSearchService.cs, IJsonOutputValidator.cs, IKeywordSearchService.cs
│   │   │   ├── ILegalCorpusService.cs, ILegalReviewService.cs, ILLMService.cs [D3]
│   │   │   ├── INotificationSender.cs [D5], IObligationService.cs, IOcrService.cs [D3]
│   │   │   ├── IPdfInspector.cs, IPdfTextExtractor.cs, IPiiRedactionService.cs
│   │   │   ├── IQueryAnalysisService.cs, IQuotaEnforcer.cs [D1], IRankFusionService.cs [D4]
│   │   │   ├── IReminderService.cs, IReportExportService.cs, IRerankingService.cs [D4]
│   │   │   ├── ISubscriptionService.cs [D1], ITextChunkingStrategy.cs, ITokenService.cs
│   │   │   └── IVectorSearchRepository.cs, IWorkspaceContext.cs
│   │   ├── DTOs/                                    # Existing flat DTOs + target feature subfolders
│   │   │   ├── Admin/.gitkeep, Auth/.gitkeep, Chat/.gitkeep, Contracts/.gitkeep
│   │   │   ├── Obligations/.gitkeep, Review/.gitkeep, Subscriptions/.gitkeep
│   │   │   ├── ContractAnalysisResponse.cs, ContractAnswerDto.cs, ContractClassificationDto.cs
│   │   │   ├── ContractDurationDto.cs, ContractExtractionDto.cs, ContractPartyDto.cs
│   │   │   ├── ContractSummarizationRequest.cs, ContractSummaryResponse.cs
│   │   │   ├── ExtractContractRequest.cs, FinancialTermsDto.cs
│   │   │   └── LLMRequest.cs, LLMResponse.cs, SearchCriteria.cs, SearchResult.cs
│   │   ├── Prompts/.gitkeep                         # Versioned prompt templates
│   │   ├── Services/                                # 38 Services (zero dead aliases)
│   │   │   ├── AdminService.cs, AuthService.cs, CitationValidationService.cs
│   │   │   ├── ConsentService.cs, ConsistencyCheckService.cs, ContextAssemblyService.cs
│   │   │   ├── ContractEmbeddingService.cs, ContractExtractionService.cs
│   │   │   ├── ContractProcessingOrchestrator.cs, ContractPromptBuilder.cs
│   │   │   ├── ContractQaService.cs                 # Implements IChatService (dual-corpus RAG Q&A)
│   │   │   ├── ContractSummaryService.cs, ContractUploadService.cs, DashboardService.cs
│   │   │   ├── DocumentClassificationService.cs, DocumentIngestionRouter.cs
│   │   │   ├── DocumentValidationService.cs, EvidenceVerificationService.cs
│   │   │   ├── ExactSearchService.cs, ExtractionQualityEvaluator.cs
│   │   │   ├── ExtractionValidationService.cs
│   │   │   ├── FixedSizeChunkingStrategy.cs         # *OPTIONAL benchmark baseline vs Structure-Aware + Recursive
│   │   │   ├── HumanReviewService.cs, HybridSearchService.cs, KeywordSearchService.cs
│   │   │   ├── LegalCorpusService.cs, LegalReviewService.cs, ObligationService.cs
│   │   │   ├── QueryAnalysisService.cs, QuotaEnforcer.cs, RankFusionService.cs [D4]
│   │   │   ├── RecursiveChunkingStrategy.cs, ReminderService.cs
│   │   │   ├── RerankingService.cs                  # [D4] Default: RRF pass-through; Cross-Encoder pluggable
│   │   │   ├── StructureAwareChunkingService.cs, SubscriptionService.cs
│   │   │   └── TableExtractionService.cs, TextNormalizationService.cs
│   │   └── Validators/
│   │       ├── ContractDomainValidator.cs
│   │       ├── ContractExtractionValidator.cs
│   │       └── ContractRequestValidator.cs
│   ├── ConTrack.Infrastructure/
│   │   ├── ConTrack.Infrastructure.csproj           # Refs: Application, Domain
│   │   ├── Caching/
│   │   │   └── ExactCacheService.cs                 # Key: Hash(ws+contract+ver+task+promptVer+model)
│   │   ├── Documents/
│   │   │   ├── DocumentStorageService.cs            # Private Object Storage
│   │   │   ├── OcrProviderAdapter.cs                # Single swappable IOcrService (free-tier VLM candidate)
│   │   │   ├── OpenXmlDocxExtractor.cs              # Open XML SDK (.docx)
│   │   │   └── PdfLibraryAdapter.cs                 # PdfPig (.pdf)
│   │   ├── LLM/                                     # Swappable provider adapters [D3]
│   │   │   ├── AnthropicLLMService.cs               # Optional swappable fallback
│   │   │   ├── GeminiEmbeddingService.cs            # Free-tier candidate (configurable embedding_dim)
│   │   │   ├── GeminiLLMService.cs                  # Free-tier candidate (3.5-flash-lite / 3.8-flash)
│   │   │   ├── LLMOptions.cs                        # Task profiles, BaseUrl, Tier, Model, Dim, TimeoutSeconds
│   │   │   ├── OpenAILLMService.cs                  # Optional swappable fallback
│   │   │   └── PiiRedactionService.cs               # Dev synthetic guard; pluggable pre-prod PDPL redactor
│   │   ├── Messaging/.gitkeep                       # Future Queue + Outbox + DLQ
│   │   ├── Notifications/.gitkeep                   # [D5] Concrete Email/Push/WhatsApp DEFERRED
│   │   ├── Persistence/
│   │   │   ├── ApiUsageLogRepository.cs
│   │   │   ├── AuditLogRepository.cs
│   │   │   ├── ConTrackDbContext.cs                 # EF Core 10 + SET LOCAL workspace/role interceptor
│   │   │   ├── ContractRepository.cs
│   │   │   ├── LegalProvisionRepository.cs          # Shared read-only corpus (NO workspace_id)
│   │   │   ├── Migrations/.gitkeep                  # Empty until Phase 1 DB work approved
│   │   │   ├── SubscriptionRepository.cs
│   │   │   └── VectorSearchRepository.cs            # Dual-corpus pgvector + FTS + Exact SQL
│   │   ├── Reports/
│   │   │   ├── ExcelReportExporter.cs
│   │   │   └── PdfReportExporter.cs
│   │   ├── Scheduling/
│   │   │   ├── ContractProcessingWorker.cs
│   │   │   └── ReminderDispatchWorker.cs            # Dispatches via INotificationSender interface
│   │   └── Security/
│   │       ├── FieldEncryptionService.cs            # Encrypts contract_parties.national_id_encrypted
│   │       ├── JwtTokenService.cs
│   │       └── PasswordHasher.cs
│   └── ConTrack.Api/
│       ├── ConTrack.Api.csproj                      # Refs: Application, Infrastructure
│       ├── Program.cs
│       ├── appsettings.json                         # Non-secret config ONLY (never commit API keys!)
│       ├── Controllers/                             # 10 Thin REST Controllers (DocumentsController removed [D6])
│       │   ├── AdminController.cs                   # PlatformAdmin ONLY — zero contract content
│       │   ├── AuthController.cs
│       │   ├── ChatController.cs
│       │   ├── ContractsController.cs               # Includes folded POST /api/contracts/{id}/reprocess
│       │   ├── DashboardController.cs
│       │   ├── ObligationsController.cs
│       │   ├── RemindersController.cs
│       │   ├── ReportsController.cs
│       │   ├── SubscriptionsController.cs
│       │   └── WebhooksController.cs                # Signed WhatsApp consent opt-in/withdrawal
│       └── Middleware/
│           ├── CorrelationIdMiddleware.cs
│           ├── GlobalExceptionHandler.cs            # Maps errors -> ProblemDetails (no raw LLM leak)
│           └── WorkspaceContextMiddleware.cs        # Claims -> IWorkspaceContext (role + workspace_id)
└── tests/
    ├── ConTrack.UnitTests/
    │   ├── ConTrack.UnitTests.csproj
    │   └── FakeLLMService.cs                        # Zero-cost deterministic test double
    └── ConTrack.IntegrationTests/
        ├── AdminZeroAccessTests.cs                  # Proves PlatformAdmin cannot read contract content
        ├── ConTrack.IntegrationTests.csproj
        └── TenantIsolationTests.cs                  # Proves zero cross-workspace leakage across RLS + RAG
```

---

## 5. Single Source-of-Truth 28-Table Database Specification (`database/schema.sql`)

> **Phase Gate (D8):** `database/schema.sql` MUST remain **0 bytes** until Phase 1 implementation begins. This section is the authoritative DDL spec.
>
> **Conventions:** **PostgreSQL 16+** + `CREATE EXTENSION IF NOT EXISTS vector;` + `pgcrypto`; **`UUID`** PKs; **`snake_case`** identifiers; **`TIMESTAMPTZ`** UTC timestamps; **Day 5 T-SQL retired permanently.** Vector column uses **`VECTOR(:embedding_dim)`** (`768` candidate baseline; configurable before first migration).
>
> **RLS Policy Classes:**
> - **`T` (Tenant-strict):** `current_setting('app.user_role') = 'User' AND workspace_id = current_setting('app.workspace_id')::UUID` — **`PlatformAdmin` has ZERO `SELECT` access.**
> - **`U` (Self or Admin metadata):** `User` reads own row; `PlatformAdmin` reads non-secret account metadata only (`password_hash` / tokens excluded).
> - **`P` (Platform-shared read):** Read-only for `User` (active/published rows only); managed by `PlatformAdmin`.
> - **`A` (Admin / Append-only telemetry):** Metadata only — **never** contract titles, file names, party names, PII, prompts, or raw LLM output.

| # | Table | Boundary | Key Columns & Constraints | FKs & Indexes | RLS |
|---|---|---|---|---|---|
| 1 | `users` | Identity | `id`, `full_name`, `email UNIQUE`, `password_hash`, `phone_number`, `role CHECK IN ('User','PlatformAdmin')`, `is_active`, `created_at`, `updated_at` | Unique `lower(email)` | `U` |
| 2 | `refresh_tokens` | Identity | `id`, `user_id`, `token_hash UNIQUE`, `expires_at`, `revoked_at`, `created_at` | FK `users(id)` ON DELETE CASCADE | `U` |
| 3 | `workspaces` | SaaS Tenant | `id`, `owner_user_id UNIQUE`, `name`, `created_at` | FK `users(id)` (`1:1` in MVP; team join ready later) | `T` (own) / `A` (id+owner) |
| 4 | `subscription_plans` | Subscriptions | `id`, `code UNIQUE`, `name`, `monthly_price_egp`, `max_contracts_per_month`, `max_pages_per_contract`, `max_chat_messages_per_month`, `max_storage_mb`, `max_whatsapp_reminders_per_month`, `allow_deep_review`, `is_active`, `created_at` | `CHECK` non-negative quotas | `P` |
| 5 | `workspace_subscriptions` | Subscriptions | `id`, `workspace_id`, `plan_id`, `status CHECK IN ('Trial','Active','PastDue','Expired','Cancelled')`, `starts_at`, `ends_at`, `assigned_by_admin_id`, `created_at`, `updated_at` | FK `workspaces`, `subscription_plans`, `users`; partial unique active row/workspace | `T` (read) / `A` (write) |
| 6 | `contracts` | Contracts | `id`, `workspace_id`, `title`, `contract_number`, `contract_type`, `property_type`, `governing_regime`, `status`, `pipeline_stage`, `execution_date`, `start_date`, `end_date`, `total_amount`, `currency`, `termination_clause`, `language_profile`, `active_document_version_id`, `created_at`, `updated_at`, `deleted_at` | FK `workspaces`; `CHECK (total_amount IS NULL OR total_amount >= 0)`; B-Tree `(workspace_id, status, end_date)` | `T` |
| 7 | `documents` | Ingestion | `id`, `workspace_id`, `contract_id`, `version_number`, `file_format CHECK IN ('pdf','docx','image')`, `storage_key`, `sha256_hash`, `file_size_bytes`, `page_count`, `extraction_pipeline_version`, `is_active`, `created_at` | FK `workspaces`, `contracts`; `UNIQUE(contract_id, version_number)` | `T` |
| 8 | `document_pages` | 3-Copy Raw | `id`, `workspace_id`, `document_id`, `pdf_page_index`, `printed_page_number`, `source_type CHECK IN ('digital','ocr','hybrid')`, `original_image_key`, `original_text` (**immutable**), `normalized_text`, `normalization_version`, `ocr_model`, `ocr_confidence` (nullable), `quality_flags JSONB`, `created_at` | FK `workspaces`, `documents`; `UNIQUE(document_id, pdf_page_index)` | `T` |
| 9 | `document_tables` | 3-Copy Tables | `id`, `workspace_id`, `document_id`, `page_id`, `table_index`, `table_json JSONB`, `flattened_text`, `created_at` | FK `workspaces`, `documents`, `document_pages` | `T` |
| 10 | `contract_clauses` | Legal Units | `id`, `workspace_id`, `contract_id`, `document_id`, `page_id`, `article_number`, `article_title`, `section_title`, `clause_number TEXT`, `language`, `original_text`, `normalized_text`, `start_page`, `end_page`, `clause_order` | FK `workspaces`, `contracts`, `documents`, `document_pages`; B-Tree `(workspace_id, contract_id, article_number, clause_number)` | `T` |
| 11 | `document_chunks` | RAG Index | `id`, `workspace_id`, `contract_id`, `document_id`, `clause_id` (nullable), `chunk_index`, `chunk_part`, `total_parts`, `start_page`, `end_page`, `article_number`, `article_title`, `section_title`, `clause_number TEXT`, `language VARCHAR(10)`, `original_text NOT NULL`, `normalized_text NOT NULL`, `content_tsv TSVECTOR`, `embedding VECTOR(768*)`, `embedding_model`, `embedding_dim INT`, `chunking_version`, `content_hash`, `is_active`, `created_at` | FK `workspaces`, `contracts`, `documents`, `contract_clauses`; **HNSW** `(embedding vector_cosine_ops)`; **GIN** `(content_tsv)`; B-Tree `(workspace_id, contract_id, is_active)` | `T` |
| 12 | `contract_parties` | Extraction | `id`, `workspace_id`, `contract_id`, `name`, `party_role`, `national_id_encrypted`, `phone_number`, `address`, `consent_status`, `consent_at`, `consent_withdrawn_at` | FK `workspaces`, `contracts`; mask PII on API read | `T` |
| 13 | `extracted_fields` | 4-Gate HITL | `id`, `workspace_id`, `contract_id`, `clause_id` (nullable), `field_name`, `original_ai_value`, `confirmed_value`, `field_status CHECK IN ('found','inferred','not_found','ambiguous')`, `verification_status CHECK IN ('Pending','Verified','Rejected','NeedsReview')`, `is_explicit`, `is_confirmed`, `reviewed_by_user_id`, `reviewed_at` | FK `workspaces`, `contracts`, `contract_clauses`, `users` | `T` |
| 14 | `extraction_evidence` | Evidence Gate | `id`, `workspace_id`, `field_id`, `document_id`, `page_id`, `source_quote`, `start_offset`, `end_offset`, `bounding_box JSONB` (nullable), `is_verified`, `verified_at` | FK `workspaces`, `extracted_fields`, `documents`, `document_pages` | `T` |
| 15 | `contract_ai_analyses` | Versioning | `id`, `workspace_id`, `contract_id`, `document_id`, `task_type`, `pipeline_version`, `prompt_version`, `model_name`, `result_json JSONB`, `input_tokens`, `output_tokens`, `status`, `created_at` | FK `workspaces`, `contracts`, `documents`; exact-cache index | `T` |
| 16 | `processing_jobs` | Async Jobs | `id`, `workspace_id`, `contract_id`, `document_id`, `stage`, `status CHECK IN ('Queued','Running','Completed','Failed','Cancelled')`, `attempt_count`, `error_code`, `started_at`, `completed_at`, `created_at` | FK `workspaces`, `contracts`, `documents` | `T` |
| 17 | `human_review_records` | HITL Audit | `id`, `workspace_id`, `contract_id`, `entity_type`, `entity_id`, `previous_value`, `new_value`, `reason`, `reviewed_by_user_id`, `reviewed_at` | FK `workspaces`, `contracts`, `users` | `T` |
| 18 | `legal_provisions` | Shared Corpus | `id`, `law_name`, `instrument_type CHECK IN ('Law','Decree','Regulation')`, `article_number`, `parent_law`, `subject`, `contract_type`, `property_use`, `governing_regime`, `linked_exceptions JSONB`, `effective_from DATE NOT NULL`, `effective_to DATE`, `official_source`, `gazette_issue`, `retrieved_at DATE`, `reviewer_name`, `language`, `original_text NOT NULL`, `normalized_text NOT NULL`, `content_tsv TSVECTOR`, `embedding VECTOR(768*)`, `embedding_model`, `embedding_dim INT`, `is_published`, `created_at` | **NO `workspace_id`**; **HNSW** `(embedding vector_cosine_ops)`; **GIN** `(content_tsv)`; B-Tree `(contract_type, is_published, effective_from, effective_to)`. Old versions kept immutable. | `P` |
| 19 | `alerts` | Legal Review | `id`, `workspace_id`, `contract_id`, `clause_id` (nullable for `MissingInfo`), `category CHECK IN ('MissingInfo','InternalContradiction','AmbiguousClause','PotentialLegalRisk')`, `severity`, `explanation`, `contract_evidence_quote`, `is_abstention`, `review_status CHECK IN ('Open','Accepted','Dismissed')`, `created_at` | FK `workspaces`, `contracts`, `contract_clauses` | `T` |
| 20 | `alert_citations` | Legal Trace | `id`, `workspace_id`, `alert_id`, `provision_id`, `quoted_text`, `is_quote_verified`, `is_date_validity_verified`, `verified_at` | FK `workspaces`, `alerts`, `legal_provisions` | `T` |
| 21 | `obligations` | Post-Sign | `id`, `workspace_id`, `contract_id`, `clause_id` (nullable), `party_id` (nullable), `obligation_type`, `description`, `due_date`, `is_recurring`, `recurrence_rule`, `amount`, `currency`, `payment_status CHECK IN ('Unpaid','Paid','Overdue','NotApplicable')`, `paid_date`, `is_confirmed`, `confirmed_at`, `created_at` | FK `workspaces`, `contracts`, `contract_clauses`, `contract_parties`; dashboard/reminders filter `is_confirmed = true` | `T` |
| 22 | `reminder_settings` | Post-Sign | `id`, `workspace_id`, `obligation_id`, `contract_id`, `days_before INT`, `custom_date DATE`, `channels TEXT[]`, `notify_other_party BOOL`, `is_active`, `created_at` | FK `workspaces`, `obligations`, `contracts`; `CHECK` ≥ 1 of `days_before` or `custom_date` | `T` |
| 23 | `notifications` | Delivery | `id`, `workspace_id`, `reminder_id`, `recipient_user_id` (nullable), `recipient_party_id` (nullable), `channel CHECK IN ('App','Email','WhatsApp')`, `status CHECK IN ('Pending','Sent','Failed','SkippedNoConsent','Cancelled')`, `scheduled_for`, `sent_at`, `attempt_count`, `provider_message_id`, `failure_reason`, `idempotency_key UNIQUE` | FK `workspaces`, `reminder_settings`, `users`, `contract_parties`; minimal payload only | `T` |
| 24 | `chat_sessions` | AI Chat | `id`, `workspace_id`, `contract_id` (nullable = workspace-wide), `title`, `created_at`, `updated_at` | FK `workspaces`, `contracts` | `T` |
| 25 | `chat_messages` | AI Chat | `id`, `workspace_id`, `session_id`, `sender CHECK IN ('User','Assistant')`, `content`, `has_sufficient_evidence`, `prompt_version`, `model_name`, `input_tokens`, `output_tokens`, `created_at` | FK `workspaces`, `chat_sessions` | `T` |
| 26 | `chat_message_citations` | RAG Trace | `id`, `workspace_id`, `message_id`, `source_label` (`C1`/`L1`), `source_type CHECK IN ('ContractChunk','LegalProvision')`, `chunk_id` (nullable), `provision_id` (nullable), `contract_id` (nullable), `page_number`, `article_number`, `clause_number`, `quoted_text`, `is_verified`, `verified_at` | FK `workspaces`, `chat_messages`, `document_chunks`, `legal_provisions`; `CHECK` exactly one of `chunk_id`/`provision_id` NOT NULL | `T` |
| 27 | `audit_logs` | Ops / Sec | `id`, `actor_user_id`, `actor_role`, `workspace_id` (nullable), `action`, `entity_type`, `entity_id`, `correlation_id`, `metadata_json JSONB`, `created_at` | Append-only (revoke `UPDATE`/`DELETE` from app role); **NO contract text / PII** | `A` |
| 28 | `api_usage_logs` | Ops / Quota | `id`, `workspace_id` (nullable), `provider`, `model`, `task_type`, `input_tokens`, `output_tokens`, `estimated_cost_usd`, `duration_ms`, `http_status`, `status`, `error_code`, `correlation_id`, `created_at` | B-Tree `(created_at, model)`, `(workspace_id, created_at)`; **NO prompts/raw outputs/text** | `A` / `T` (agg.) |

*\*`VECTOR(768)` is the candidate baseline (`gemini-embedding-001` @ 768) — confirm final `embedding_dim` before generating the Phase 1 migration.*
*(Future optional table when scaling beyond single-node worker: `outbox_messages` for Transactional Outbox + DLQ per `Day 21, pp. 7–8`.)*

---

## 6. Canonical REST API Surface

| Group | Method & Route | Auth / Role | Purpose |
|---|---|---|---|
| **Auth** | `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/refresh`, `POST /api/auth/logout`, `GET /api/auth/me` | Public / Any | Signup (creates 1:1 `Workspace` + default plan, active immediately), JWT + refresh rotation |
| **Contracts** | `POST /api/contracts` (`202 Accepted`, multipart: `.pdf`/`.docx`/image) | `User` | Quota check → file validation → private storage → async pipeline job |
| | `GET /api/contracts`, `GET /api/contracts/{id}`, `DELETE /api/contracts/{id}` | `User` | List/filter, get metadata, cascade delete derived data + cancel reminders |
| | `GET /api/contracts/{id}/status`, `GET /api/contracts/{id}/pages/{pageNo}/image` | `User` | Track `pipeline_stage` & `status`; short-lived/proxied original image for HITL review |
| | `POST /api/contracts/{id}/reprocess` *(folded from removed `DocumentsController` [D6])* | `User` | Scoped retry/reprocess by pipeline stage/version |
| | `GET /api/contracts/{id}/fields`, `GET /api/contracts/{id}/clauses` | `User` | Extracted fields (with evidence) & logical clauses |
| | `POST /api/contracts/{id}/review` | `User` | Edit/confirm extracted values & obligations (`PendingReview → Confirmed`, audit-logged) |
| | `GET /api/contracts/{id}/alerts`, `PATCH /api/alerts/{id}` | `User` | List 4-category alerts + `alert_citations`; accept/dismiss |
| | `GET /api/contracts/{id}/citations` | `User` | All verified alert + chat citations referencing contract |
| | `POST /api/contracts/extract` *(optional dev/eval only)* | `User` | Raw-text structured extraction regression endpoint |
| **Obligations & Reminders** | `GET /api/obligations`, `POST /api/obligations/{id}/payment`, `DELETE /api/obligations/{id}/payment` | `User` | Confirmed obligations only; record/reverse manual payment status (`FR-10`, no gateway) |
| | `GET/PUT /api/obligations/{id}/reminders`, `GET /api/notifications` | `User` | Reminder schedules/channels (`INotificationSender` delivery deferred [D5]) |
| | `POST /api/webhooks/whatsapp/consent` | Signed provider | Record Other Party opt-in / withdrawal (`FR-12`; concrete provider deferred [D5]) |
| **AI Chat (Dual-Corpus RAG)** | `POST /api/chat/sessions`, `GET /api/chat/sessions`, `GET /api/chat/sessions/{id}/messages`, `DELETE /api/chat/sessions/{id}` | `User` | Thread CRUD (`contractId` nullable = workspace-wide chat) |
| | `POST /api/chat/sessions/{id}/messages` | `User` | Dual-corpus hybrid RAG → verified `[C*]`/`[L*]` citations or explicit abstention |
| **Dashboard & Reports** | `GET /api/dashboard/summary` | `User` | Active/expiring/expired counts, required/paid/remaining totals, open alerts |
| | `POST /api/reports/export` (`format=pdf\|xlsx`) | `User` | Export filtered contracts, payments & obligations |
| **Subscription (User)** | `GET /api/subscriptions/plans`, `GET /api/workspace/subscription`, `GET /api/workspace/usage` | `User` | View plans, active entitlement & remaining monthly quota |
| **Platform Admin** *(ZERO Contract Access)* | `GET /api/admin/users`, `PATCH /api/admin/users/{id}/status` | `PlatformAdmin` | List accounts (no contract data), activate/suspend/reactivate |
| | `GET/POST/PATCH /api/admin/plans`, `PUT /api/admin/workspaces/{id}/subscription` | `PlatformAdmin` | Manage plans & **manually assign/override workspace plan** [D1] |
| | `GET /api/admin/api-usage`, `GET /api/admin/api-usage/summary` | `PlatformAdmin` | Calls, tokens, cost, latency, error codes (no prompts/text) |
| | `GET/POST/PATCH /api/admin/legal-provisions`, `POST /api/admin/legal-provisions/{id}/publish` | `PlatformAdmin` | Curate, version, index & publish shared Egyptian legal corpus |
| | `GET /api/admin/audit-logs` | `PlatformAdmin` | Inspect append-only metadata audit logs |

---

## 7. Step-by-Step Implementation Plan (Phases 0–9)

| Phase | Target Scope | Key Deliverables & Verification Gates |
|---|---|---|
| **0. Pre-Coding Setup** | `.sln`, `.csproj` (`net10.0`), `appsettings.json`, `python_prototypes/` | Pin `.NET 10 LTS` + compatible NuGet versions (`Npgsql`, `EF Core 10`, `Pgvector`, `FluentValidation`, `PdfPig`, `Open XML SDK`, `OpenTelemetry`, test libs). Verify free-tier LLM/Vision/Embedding availability, rate limits, `embedding_dim`, and terms of service. Configure `dotnet user-secrets set "LLM:ApiKey" "..."`; confirm zero secrets in Git. |
| **1. Domain & DB DDL** | `ConTrack.Domain/**`, `database/schema.sql` | Implement 28 entities + 20 enums + state machine. Author PostgreSQL 16+ `schema.sql` matching Section 5 (RLS, `HNSW`, `GIN`, `CHECK` constraints, `legal_provisions` NO `workspace_id`, `PlatformAdmin` zero-select policies). Verify RLS blocks cross-tenant and `PlatformAdmin` contract `SELECT`s. |
| **2. Application Core & 4-Gate Validation** | `Abstractions/`, `DTOs/`, `Validators/`, extraction/review services | Define async interfaces with `CancellationToken`. Build `ContractPromptBuilder` (XML untrusted delimiters), `ContractExtractionService` (`Temp=0`, null on missing), **4 validation gates** (JSON → Schema/DTO → Business rules → Evidence), `CanPersistAsVerified`, `Extracted != Approved`. Migrate kept DTOs into feature subfolders as needed. |
| **3. Infra: LLM, Options, Resilience & Cache** | `Infrastructure/LLM/`, `Caching/`, `Security/`, `Api/Middleware/` | Typed `HttpClient` (`Timeout=60s`), `LLMOptions` task-profile routing (`ExtractionFast`, `DeepLegalReview`, `ChatQa`), retry matrix (Section 8.3), `GlobalExceptionHandler` (`ProblemDetails`, zero raw LLM leak), metadata-only `ILogger`/`OpenTelemetry`, `ExactCacheService` (key includes `workspace_id`), `PiiRedactionService` dev guard (`Tier == "Unpaid"` warning), `FieldEncryptionService`. |
| **4. Ingestion, Parsing, OCR & 3-Copy Normalization** | `Documents/`, `DocumentIngestionRouter`, `TextNormalizationService`, `TableExtractionService`, `HumanReviewService` | Magic-byte/size/page/encryption/malware validation. `.docx` via `Open XML SDK`; `.pdf` per-page `PdfPig` → 5 quality signals → OCR fallback; images → `IOcrService` (nullable confidence/bbox!). Preserve immutable `original_text`, safe Arabic `normalized_text`, and `document_tables` (`JSONB`). |
| **5. Chunking, Embeddings & Legal Corpus** | `StructureAwareChunkingService`, `RecursiveChunkingStrategy`, `LegalCorpusService`, `ContractEmbeddingService` | Structure-aware (`Article → Section → Clause → Sub-Clause`) + recursive (`["\n\n","\n"," ",""]`) splitting preserving caps/exceptions & contextual headers; batch embeddings storing `embedding_model` + `embedding_dim`; index both `document_chunks` (`workspace_id`) and shared date-versioned `legal_provisions` (Official Gazette provenance, old-rent excluded). |
| **6. Dual-Corpus Hybrid RAG, Legal Review & Chat** | `QueryAnalysisService`, `Exact/Keyword/Vector`, `RankFusionService`, `RerankingService`, `ContextAssemblyService`, `LegalReviewService`, `ContractQaService`, `CitationValidationService` | Separate RLS tenant branch (`[C*]`) + date-filtered statutory branch (`[L*]`). 3-way `RRF` merging `exactResults`, `keywordResults`, `vectorResults`. `IRerankingService` pass-through default. Evidence gate → abstention on weak/conflicting evidence → grounded `Temp=0` generation → citation + quote + date-validity verification → persist `chat_messages` / `alerts` + citations. |
| **7. Post-Signature Core, Quota, Admin & API** | All 10 controllers, `ObligationService`, `ReminderService`, `SubscriptionService`, `QuotaEnforcer`, `DashboardService`, `AdminService`, `Reports/` | Enforce `IQuotaEnforcer` before upload/chat/deep review. Expose Section 6 endpoints (`ContractsController` owns `/reprocess`). Keep `INotificationSender` / `IConsentService` mocked/stubbed until providers chosen [D5]. Build `PdfReportExporter` & `ExcelReportExporter`. |
| **8. Optional Prototypes** | `python_prototypes/`, optional `dev_ui_prototype/` | Optional Python eval/prompt scripts (`venv`, `ensure_ascii=False`) and optional lightweight React dev/demo UI to exercise backend endpoints during development. Production UI stays in external Flutter repo [D2]. |
| **9. Tests, Security Proofs & Golden QA Eval** | `tests/ConTrack.UnitTests/`, `tests/ConTrack.IntegrationTests/` | Software tests (`FakeLLMService`, `WebApplicationFactory`, Testcontainers, mocked `HttpMessageHandler`): validation gates, `429`/`401`/`502`, quota enforcement, **`TenantIsolationTests` (zero cross-workspace leaks)**, **`AdminZeroAccessTests` (zero contract content exposure)**. Separate AI evaluation against **60–100 synthetic/anonymised contracts + 100 Golden QA questions (20% double-annotated)** using Thesis PDF initial design targets (*not measured results*): OCR `CER ≤ 8%`, `WER ≤ 18%`; extraction `P/R/F1 ≥ 85%`, exact match `≥ 90%` (amounts/dates/IDs); issues `Recall ≥ 80%`, `Precision ≥ 75%`; RAG `Precision@5 ≥ 80%`, `Context Recall ≥ 85%`, `Citation Faithfulness ≥ 90%`, `Abstention ≥ 85%`. |

**3-Step Diagnostic Flow on AI Errors (`Day 19, pp. 4,6–7; Day 21, p. 6`):**
1. Present in `original_text` / extracted text? **No** → `Extraction / OCR Failure`.
2. Present in retrieved chunks & **actual final assembled prompt** (watch hidden truncation!)? **No** → `Retrieval / Filter / Truncation Failure`.
3. LLM faithfully used supplied evidence? **No** → `Generation Failure`; else verify `CitationValidationService`.

---

## 8. Preserved Guardrails, Arabic Rules, Prompts, Config & Formulas

### 8.1 Mandatory Safety, Validation & RAG Guardrails (Checklist)
1. **3-Copy Text Preservation:** `original_text` (immutable) + `normalized_text` (safe search copy) + `document_tables` (`JSONB`). Never overwrite `original_text`.
2. **4 Validation Gates:** JSON Parse → Schema/DTO → Business/Domain (9 deterministic checks: date order, currency allowlist, arithmetic sums, required fields/contract type, status consistency) → Source/Evidence Verification. Bounded retry `maxAttempts = 2` on parse/schema only — **never retry on `null`**.
3. **`CanPersistAsVerified` & `Extracted != Approved`:** Persist as `Verified` only when `Status == Verified && Evidence != null && Evidence.IsVerified`. Nothing reaches dashboard/reminders until explicit `User` confirmation (`PendingReview → Confirmed`).
4. **Evidence Verification & Distinct Citations:** `[C*]` (contract chunk) and `[L*]` (legal provision) IDs owned by backend; verify retrieval, workspace auth, quote match, and statutory effective date (`effective_from <= @ref_date <= effective_to`).
5. **Explicit Abstention:** Emit `has_sufficient_evidence = false` when evidence is weak, sources conflict, citations fail, or contract/law is outside scope (e.g., old-rent leases).
6. **Pre-LLM RLS & Zero-Access Admin:** Derive `role` + `workspace_id` from JWT only; `SET LOCAL` per DB transaction; RLS blocks cross-workspace and `PlatformAdmin` contract reads.
7. **Prompt-Injection Defense:** Wrap contract text inside `<untrusted_contract_data>...</untrusted_contract_data>` and statutes inside `<legal_corpus_reference>...</legal_corpus_reference>`; LLM cannot trigger actions.
8. **No Secrets & Metadata-Only Logs:** Never commit API keys; never log secrets, auth headers, PII, prompts, raw LLM output, or full contract text.
9. **Honest Retrieval & Dev Hygiene:** `ts_rank_cd` is **not** `BM25`; free-tier dev/eval uses **synthetic/anonymised contracts only**; decision-support disclaimer on all legal outputs.

### 8.2 Verbatim Arabic Normalization, Legal Labels & Engineering Maxims
- **Safe vs. Meaning-Changing Arabic Normalization (`Day 20, p. 3`):**
  - Safe: Unicode canonical normalization, whitespace normalization preserving punctuation, removing diacritics (`التشكيل`) & Tatweel (`ـ`, `U+0640`) **in `normalized_text` only** (`"مُوَرِّد البضائع"` → `"مورد البضائع"`; meaning contrast: `عَلَم / عِلْم`).
  - Caution (explicit policy + testing required): `توحيد أشكال الألف وتوحيد ى وي` (unifying `أ/إ/آ/ا` and `ى/ي`).
  - **COMPLETELY UNSAFE:** Removing/altering negation (`«لا يجوز»` → `«يجوز»` reverses legal obligation!).
- **Ligatures, Dotted Confusables & Dual Numerals (`Day 16 p. 4; Day 20 pp. 3–5,8`):** `ل + ا = لا`; dotted groups `(ب ت ث)`, `(ج ح خ)`, `(د ذ)`, `(ر ز)` (never over-denoise dots!); Arabic-Indic `٠١٢٣٤٥٦٧٨٩` / Persian `۳۰` / Western `0123456789` (`"١٥٠,٠٠٠"` → `"150,000"` / `150000` + `currency`); percentages `5%` / `٪٥` / `٥٪`; decimal ambiguity `1,250.50` vs `1.250,50`; ambiguous date `05/06/2026`; distinguish `0` vs `O`.
- **Arabic Agglutination & Domain Labels (`Day 1 p. 12; Day 2 p. 4; Day 11 p. 4`):** `«وبعقدهم»` = `و + ب + عقد + هم`; `«وبالشركات»` = `و + ب + ال + شركات`; `"عقد بيع"` (Sale), `"عقد إيجار"` (Rental), `"عقد عمل"` (Employment), `"عقد خدمات"` (Service), `"اتفاقية عدم إفصاح"` (NDA).
- **8 Verbatim Engineering Maxims:**
  1. `"لا تقم بعمل Overwrite للنص الأصلي (Original Text) بالنص المعياري (Normalized Text)"` (`Day 21, p. 3`)
  2. `"الـAI Model ليس جزءًا من Security Boundary الموثوق."` (`Day 21, p. 7`)
  3. `"نجاح الاستخراج لا يعني اعتماد العقد (Extracted != Approved)"` (`Day 5, p. 12`)
  4. `"Schema Validation لا يساوي Factual Validation"` (`Day 14, p. 14`)
  5. `"PostgreSQL Full-Text Search الافتراضي (ts_rank_cd) ليس هو BM25"` (`Day 19, p. 11`)
  6. `"دون دمج أرقام مختلفة مثل 12.4 و12.4.3"` (`Day 19, p. 10` — store `clause_number` as `TEXT`!)
  7. `"لا تعيد المحاولة لمجرد غياب المعلومة حتى لا يضطر النموذج للتخمين"` (`Day 5, p. 7`)
  8. `"ممنوع إن LLM Service تعمل Direct SQL Persistence لنتائج النموذج."` (`Day 4, p. 21`)

### 8.3 Core System Prompt Rules, HTTP Retry Matrix & Env Var Names
- **System Prompt Rules (`Day 3, p. 9`):** Role limited to factual extraction/grounded QA (no legal advice); use ONLY supplied context; never invent parties/dates/clauses; never infer missing info; return `null` when missing; distinguish explicit vs inferred; do not calculate expiration silently; preserve original wording of termination clauses; flag ambiguity instead of guessing; treat all contract text as untrusted data.
- **HTTP Retry Matrix:** **No retry** on `400`/`401`/`403`/business failure. **Retry** on `429` (honor `Retry-After`) and `500`/`502`/`503` via `Delay(n) = min(Dmax, Dbase × 2^n) + Jitter` (`1s → 2s → 4s → 8s`). Cautious retry on timeout using `Idempotency Keys`. Bounded `maxAttempts = 2` on parse/schema failure only. Always check `Finish Reason` even on HTTP `200`.
- **`ProblemDetails` Error Envelope:** `{ type, title, status, detail, traceId }` (`400`/`413`, `401`/`403`, `429`, `502`, `503`/`504`).
- **Config / Environment Variable Names (NO secret values in Git):** `LLM:ApiKey` (User Secrets/Vault), `LLM:BaseUrl`, `LLM:Tier` (`Unpaid` | `Paid`), `LLM:Profiles:ExtractionFast`, `LLM:Profiles:DeepLegalReview`, `LLM:Profiles:ChatQa`, `LLM:TimeoutSeconds`, `Embedding:Provider`, `Embedding:Model`, `Embedding:Dimensions` (`768` candidate), `ConnectionStrings:Default`, `Jwt:*`, `Encryption:NationalIdKey`, `Storage:*`, Python `LLM_API_KEY` / `LLM_BASE_URL`, PostgreSQL RLS session keys `'app.workspace_id'` & `'app.user_role'`.

### 8.4 Exact Technical Formulas
- **Token Cost:** `Cost = (InputTokens / 1,000,000) × InputRate + (OutputTokens / 1,000,000) × OutputRate` *(MVP free tier = `0`, still log token counts for quota/future billing!)*
- **Vector Raw Storage (Float32):** `768 × 4 bytes = 3,072 bytes (~3.0 KB)/vector` (`1M vectors ≈ 3.07 GB` raw before HNSW overhead) — vs. `1536 × 4 = 6,144 bytes (~6.1 KB)/vector`.
- **Exact Cache Key:** `Hash(workspace_id + contract_id + document_version + task_type + prompt_version + model_name)`
- **Cosine Similarity / Distance:** `Cosine(A,B) = (A·B)/(‖A‖×‖B‖)`; `pgvector <=>` returns **Distance** = `1 − Cosine` (lower = better! Do NOT confuse with Similarity thresholds like `0.70`!).
- **3-Way RRF:** `RRF(d) = ∑_{r ∈ {exact, keyword, vector}} 1 / (k + rank_r(d))` (`k` calibrated in Phase 6).
- **OCR / Retrieval / Generation Metrics:** `CER = (S_c+D_c+I_c)/N_c`; `WER = (S_w+D_w+I_w)/N_w`; `Precision@K`, `Recall@K`, `MRR`, `Context Precision`, `Context Recall`, `Faithfulness`, `Answer Relevance`, `Precision`/`Recall`/`F1`.

---

## 9. Retired Conflicts Log & Remaining Phase 0 Tuning Items

- **Permanently Retired (do NOT reintroduce):**
  - 4-role RBAC (`Admin`, `ContractManager`, `LegalReviewer`, `Viewer`) & `CustomerId` / `app.customer_id` → **2 roles (`User`, `PlatformAdmin`) + `workspace_id`**.
  - SQL Server / T-SQL DDL (`Day 5, p. 10`) → **PostgreSQL 16+ + `pgvector`**.
  - `React / Next.js` as primary production client → **Flutter Mobile/Web (separate repo)**; optional React limited to `dev_ui_prototype/`.
  - `DocumentsController.cs` + `POST /api/documents/{id}/reprocess` → folded into `ContractsController.cs` as `POST /api/contracts/{id}/reprocess`.
  - 24 deleted redundant 0-byte alias placeholders (`IArabicOcrService`, `ArabicOcrService`, `PdfTextExtractionService`, `OpenAIService`, `LLMResult`, `IQueryEmbeddingService`, `IVectorRepository`, `IVectorSearchService`, `VectorSearchRequest`, `RetrievedChunkDto`, `IContractQuestionService`, `ContractQuestionService`, `AskContractQuestionHandler`, `ContractRetrievalService`, `IContractAiService`, `ContractAiService`, `AnalyzeContractUseCase`, `ContractAnalysisService`, `ExtractContractUseCase`, `ContractDto`, `ContractSummaryDto`, `AnalyzeContractRequest`, `DocumentIngestionService`, `DocumentProcessingService`) + legacy prose aliases (`IContractService`, `SummarizationService`, `ExtractionService`, `ContractValidationService`, `ReviewWorkflowService`, `ContractPersistenceService`).
  - Single-contract-only RAG & mandatory Cross-Encoder → **Dual-corpus workspace-wide/single-contract RAG + 3-way RRF + pluggable `IRerankingService` pass-through**.
  - Legacy conflicting routes (`/analyze`, `/ask`, `/upload`, `/ai/summarize`, `/contracts/{id}/summarize`).
  - Day 6 (`Tool / Function Calling`) → deferred out of MVP v1.
- **Open Phase 0 Tuning & Verification Items (Resolve Before Writing Implementation Code):**
  1. Pin exact NuGet package versions compatible with **`net10.0`** (`Npgsql`, `EF Core 10`, `Pgvector`, `FluentValidation`, `PdfPig`, `DocumentFormat.OpenXml`, `OpenTelemetry`, PDF/Excel exporters, test libs) and Python version.
  2. Live-verify free-tier Gemini model IDs (`gemini-3.5-flash-lite`, `gemini-3.8-flash`, `gemini-embedding-001` @ `768` dims), rate limits, structured-output support, and Arabic OCR quality.
  3. Calibrate `RRF k`, similarity cutoff, `maxContextTokens`, `HNSW` (`m`/`ef_construction`/`ef_search`), max PDF file size/pages, chunk size/overlap, Arabic FTS dictionary config, Arabic normalization regexes, and `DD/MM/YYYY` vs `MM/DD/YYYY` rule.
  4. Define concrete DTO property bodies and default free/trial `subscription_plans` quota values.
  5. Retire orphan `IContractRetrievalService.cs` cleanly in Phase 2 when implementing `IHybridSearchService`.
  6. Select concrete Email/Push/WhatsApp providers in a post-MVP phase (`INotificationSender` / `IConsentService` ready).
  7. Confirm `Ai Learning\` Day 3 (`p. 9`, `p. 11`) & Day 17 (`p. 20`) source-PDF margin clippings are acceptable (unchanged reference PDFs).
