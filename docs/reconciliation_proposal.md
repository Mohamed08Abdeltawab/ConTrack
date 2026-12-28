# ConTrack — Reconciliation Proposal (`plan.md` vs. `Graduation_Project_Chapters_1-4.pdf`)

> **Status:** Proposal awaiting approval — **no code, `plan.md`, or scaffolded files have been modified.**
> **Inputs compared:**
> - [`ConTrack/plan.md`](file:///D:/Projects/Graduation%20Project/ConTrack/plan.md) (synthesized from the 20 Arabic AI Engineering PDFs + master roadmap; hereinafter **`plan.md`**)
> - [`Graduation_Project_Chapters_1-4.pdf`](file:///D:/Projects/Graduation%20Project/Graduation_Project_Chapters_1-4.pdf) (84 pages, Chapters 1–4; hereinafter **`Thesis PDF`**)
>
> **Decision Priority Order:**
> 1. **Explicit Product Decisions (Highest — override both documents):**
>    - **Exactly 2 roles only:** `PlatformAdmin` (system owner: manages users, subscriptions/plans, API usage/errors, audit logs, and shared legal corpus — **zero access to user contract contents** and no impersonation) and `User` (isolated workspace, ChatGPT-style conversational interface over uploaded contracts + structured review/obligations/reminders).
>    - All other technical choices in the Thesis PDF are **candidate inputs to reconcile**, not blind mandates.
> 2. **Non-Negotiable Safety, Validation & RAG Guardrails** retained from `plan.md` (Section 4 below).
> 3. **Reconciled engineering decisions** drawn from both documents.

---

## 1. Gap & Conflict Report

### 1.1 Roles, Auth, Privacy & Subscriptions

| Dimension | `plan.md` | Thesis PDF (`Ch. 1–4`) | Conflict / Gap & Reconciled Position |
|---|---|---|---|
| **Roles & RBAC** | 4 roles: `Admin`, `ContractManager`, `LegalReviewer`, `Viewer` (`§3`, `§7 Day 21, p. 7`). Tenant key drifts between `tenant_id` and `CustomerId`. | 2 roles: `User (Workspace Owner)` and `Platform Admin` (`§1.3.1 p. 13`, `§1.8 p. 19`, `§2.4.6 p. 34`, `Table 4.1 p. 52`). External non-account actor `Other Party` (WhatsApp consent only). | **CONFLICT → Override applied.** Lock **exactly 2 roles**: `User` and `PlatformAdmin`. Keep `Workspace` separate from `User` (1:1 in MVP) so future multi-member accounts require no schema rewrite. Standardize tenant key to `workspace_id` everywhere (replacing `tenant_id` / `CustomerId` / `app.customer_id`). |
| **Platform Admin Privacy Boundary** | `Admin` is a generic role; no explicit ban on reading contract contents. | Explicitly forbids `Platform Admin` from opening user contracts or impersonating users (`§1.8 p. 19`, `§2.4.6 p. 34`, `UC-13 p. 62`). | **GAP in `plan.md` → Adopt & harden in DB.** Enforce at three layers: (a) `PlatformAdmin` JWT carries no `workspace_id`; (b) PostgreSQL RLS denies `PlatformAdmin` `SELECT` on all contract, page, chunk, field, party, obligation, alert, and chat tables; (c) `audit_logs` & `api_usage_logs` store **metadata only** (never titles, file names, prompts, raw outputs, party names, or PII). |
| **Auth Mechanism** | `JWT / OpenID Connect`, RBAC, resource-based auth (`§3`, `Phase 7`). No register/login endpoints or `User` table columns defined. | Email + password registration/login, hashed passwords, active/suspended toggle (`FR-01 p. 53`, `UC-01/02 p. 57`, `Fig. 16 p. 66`). | **Reconcile.** ASP.NET Core Identity / custom password hashing (Argon2id or bcrypt) + short-lived JWT access token + rotating refresh token table. Immediate account activation on signup (`FR-01`), toggleable by `PlatformAdmin` (`is_active`). |
| **Privacy & Egyptian Law** | Encryption at rest/in transit, zero-retention provider check, no secret/full-text logs (`§3`, `Phase 3`). | Cites **Egyptian PDPL Law No. 151/2020** & **Executive Regulations (Decree No. 816/2025)** (`§2.6.3 p. 37`, `NFR-09 p. 54`). Mandates **synthetic/anonymised contracts only** during dev/eval (unpaid Gemini terms); production needs local PII redaction pre-LLM, explicit consent, paid tier, TLS 1.2+, AES-256, and cross-border transfer permits. Also note WhatsApp/email reminders contain **only** obligation type + due date (`§4.14.3 p. 78`). | **GAP in `plan.md` → Adopt.** Add `IPiiRedactionService` boundary (no-op/synthetic guard in dev; pluggable redactor pre-prod), document synthetic-only dev constraint, and keep WhatsApp/email minimal-payload rule. |
| **Subscriptions, Plans & Quotas** | **COMPLETELY MISSING** (zero tables, limits, or endpoints). | **COMPLETELY MISSING** despite claiming "multi-tenant SaaS" (`Abstract`, `§2.4.6`). `UC-12` only toggles `isActive`. Note: `FR-10 p. 53` (*"No payment is processed by the system"*) applies to **rent/installments** between landlord and tenant, leaving SaaS billing unspecified. | **CRITICAL GAP IN BOTH DOCS.** Must add minimum viable SaaS subscription model (see Section 2): `subscription_plans`, `workspace_subscriptions`, and `IQuotaEnforcer` covering monthly contracts, page cap, AI chat messages, storage MB, WhatsApp reminders, and model tier access. **Needs product decision:** manual admin-assigned plans in MVP vs. payment gateway integration (e.g., Paymob/Stripe) later. |

### 1.2 AI Models, Document Parsers & Vector Dimensions

> All Thesis PDF model IDs are treated as **candidate baselines** (`[59]`, retrieved Dec 23, 2026) — verify live API availability, structured-output support, context limits, pricing, retention/no-training terms, and Arabic OCR benchmark scores before locking Phase 0.

| Component | `plan.md` | Thesis PDF (`§2.8.4 pp. 43–44`, `Table 4.19 p. 78`) | Conflict / Nuance & Reconciled Position |
|---|---|---|---|
| **Digital Document Parsing** | PDF only (`PdfPig` or `iText`). Word/images absent. | **PDF:** `PdfPig` (inside ASP.NET Core, no AI). **Word (`.docx`):** `Open XML SDK`. **Images/scans:** direct to vision LLM. (`FR-02 p. 53`, `§2.8.4 p. 43`). | **GAP in `plan.md` → Adopt candidates.** Support `.pdf` (`PdfPig` per-page check → OCR fallback), `.docx` (`Open XML SDK` + check embedded images), and `.jpg`/`.png` (camera scans → OCR). Verify Arabic reading order on test fixtures. Keep magic-byte, size, encryption, and malware validation (`plan.md Phase 4`). |
| **OCR / Vision + Fast Extraction Model** | Unspecified OCR (`Tesseract`, Azure AI Doc Intelligence, Textract, Google Doc AI) + placeholder `"example-model"`. **Assumes OCR returns confidence scores + bounding boxes** (`Day 16/20/21`). | Candidate: **`gemini-3.5-flash-lite`** for scanned/photographed pages, classification, and JSON-schema extraction (`§2.8.4 p. 44`). **Explicitly warns (`§2.4.1 p. 26`) that multimodal VLMs do NOT produce reliable token-level confidence scores or bounding boxes.** | **MAJOR TECHNICAL CONFLICT.** Keep `IOcrService` + `ILLMService` provider-agnostic so `gemini-3.5-flash-lite` is the MVP candidate adapter. **Do not assume bounding boxes/token confidence exist** when using a vision LLM: rely on deterministic quality checks (dates, amounts, negation particles `لا`/`غير`, missing fields) + side-by-side original page image + mandatory human confirmation. Make `bounding_box` / `ocr_confidence` **nullable** in schema so a future engine (e.g., Azure Doc Intelligence / Tesseract) can populate them. |
| **Deep Reasoning Model** | Single placeholder `"example-model"`; tiered routing not specified. | Candidate: **`gemini-3.8-flash`**, reserved for deep contradiction detection, ambiguity flagging, and RAG-grounded legal review due to cost/rate limits (`§2.8.4 p. 44`). | **Upgrade over `plan.md` → Adopt tiered routing via config.** Map logical task profiles (`ExtractionFast`, `DeepLegalReview`, `ChatQa`) in `LLMOptions` rather than hard-coding model IDs inside services. |
| **Embeddings & Vector Dimensions** | Placeholder `"example-embedding-model"`; DDL uses **`VECTOR(1536)`** (`~6.1 KB/vector` Float32; `384/768/1536/3072` noted). | Candidate: **`gemini-embedding-001` @ `768` dims** (`VECTOR(768)` → `3,072 bytes (~3.0 KB)/vector`, `~3.07 GB / 1M vectors` raw before HNSW overhead; 50% smaller than 1536). Notes changing model/dims requires full re-embedding (`§2.8.4 p. 44`). | **CONFLICT (`768` vs `1536`).** Adopt **`VECTOR(768)`** as the reconciled candidate baseline (matching `gemini-embedding-001` @ 768) **provided Arabic–English retrieval evaluation meets `Context Recall ≥ 85%`**. Always store `embedding_model` + `embedding_dim` on chunk/provision rows; switching either requires a versioned re-embedding job for **both** `document_chunks` and `legal_provisions`. |
| **Cross-Encoder Reranker** | Treated as mandatory after RRF (`Day 19 pp. 12–14`; no model named). | Described as *"optional"* (`§2.4.4 p. 31`, `Fig. 6 p. 33`); omitted from `Fig. 27 p. 77` & `Table 4.19 p. 78`. | **CONFLICT.** Keep `IRerankingService` behind DI; ship MVP with a **pass-through / RRF-only default** and benchmark whether adding a reranker (external Cross-Encoder or Gemini-based rescorer) is justified by Golden QA `Precision@5` / `MRR`. |
| **Resilience, Cost & Paid Tier** | `IHttpClientFactory`, `Timeout=60s`, exponential backoff + jitter + `Retry-After`, `Idempotency Keys`, `maxAttempts=2` for parse/schema only. | High-level retry/fallback (`NFR-05 p. 54`, `§3.4 p. 48`); notes unpaid Gemini API retention risk (`§2.6.3 p. 37`). | **Adopt `plan.md` resilience spec verbatim** and add startup warning/config guard preventing real PII from being sent when `LLM:Tier == "Unpaid"`. |
| **Tool / Function Calling** | Missing **Day 6 PDF** (`§8.1`). | Briefly named as a modern LLM pattern (`§2.4.2 p. 28`, `§2.4.6 p. 35`), absent from `Fig. 27 p. 77` pipeline. | **Defer from MVP v1.** Keep deterministic backend orchestration for all DB reads/writes. Revisit only if multi-contract chat requires explicit read-only tools. |

### 1.3 Database Schema Comparison

| Concern | `plan.md` | Thesis PDF (`Fig. 21 p. 71`, `Fig. 24–26 pp. 74–76`) | Reconciled Decision |
|---|---|---|---|
| **Dialect, Keys & Naming** | Drift: Day 5 T-SQL vs PostgreSQL + `pgvector`; `UUID` vs `BIGSERIAL`; `PascalCase` vs `snake_case`; `tenant_id` vs `CustomerId`. | PostgreSQL + `pgvector`; conceptual `camelCase` attributes; `workspaceId` FK. | **PostgreSQL 16+ + `pgvector`**, **`UUID` PKs**, **`snake_case`**, **`workspace_id`** tenant key everywhere. Retire Day 5 T-SQL permanently. |
| **Chunks & 3-Copy Preservation** | `document_chunks` with `original_text` (immutable) + `normalized_text` + `DocumentTables (JSONB)` + `content_tsv TSVECTOR` + `VECTOR(N)` + `article_number`, `clause_number TEXT`, `start_page`/`end_page`, `embedding_model`, `tenant_id` directly on row. | `ContractPage` (single `text` col) + `Clause` (single `text` col + `embedding`; **no `workspace_id`, no `original_text`/`normalized_text`, no `content_tsv`, no `embedding_model`, no version/chunk index**). Conflates legal clauses with retrieval chunks. | **CRITICAL RECONCILIATION.** Keep `document_pages` (upgraded with `original_text` + `normalized_text` + `source_type` + image key + nullable OCR metadata) and `document_tables` (`JSONB`). Separate **`contract_clauses`** (logical legal units for UI/alerts/obligations) from **`document_chunks`** (retrieval units with `workspace_id`, 3-copy text, `content_tsv`, `embedding VECTOR(768)`, `clause_id` FK, version, `embedding_model`/`dim`). |
| **Workspace / Multi-Tenancy** | Generic `Tenants` + `Users` (conceptual). | `User` + separate `Workspace` (1:1 in MVP, extensible to teams). | **Adopt `users` + `workspaces`** (1:1 enforced via `UNIQUE(owner_user_id)` in MVP). Keep `workspace_id` denormalized on all tenant-owned tables for direct, join-free RLS. |
| **Domain Scope & Contract Types** | `Commercial`, `Employment`, `Rental`, `Service`, `Sales`, `NDA`, `Other`, `Unknown`. | MVP: real-estate `Sale` & `Rental` + `property_type` (`House`, `Shop`, `Land`, `Apartment`); excludes old-rent laws (`OutOfScope`). | Keep `contract_type` extensible; add `property_type` + `governing_regime` (`CivilCode`, `Law4Of1996`, `OldRentExcluded`, `Unknown`). Non-MVP types / old-rent leases route to `OutOfScope`. |
| **Parties & Consent** | `ContractParties(name, role[FirstParty/SecondParty/Other], address)`. | `Party(name, partyRole, nationalId, phoneNumber, consentStatus, consentAt)` — `nationalId` PII + WhatsApp consent for `Other Party`. | Merge: add `address` (nullable) + `national_id` (encrypted/masked at rest!) + `phone_number` + `consent_status`/`consent_at`/`consent_withdrawn_at` + expanded `party_role` (`Seller`, `Buyer`, `Landlord`, `Tenant`, `FirstParty`, `SecondParty`, `Other`). |
| **Extracted Fields & Evidence** | `ExtractedContractFields` + `ContractExtractionEvidence` (`verification_status`, `is_explicit`, `source_quote`, offsets, `is_verified`) + `HumanReviewRecords` (preserves original AI value). | `ExtractedField(contractId, clauseId, name, value, isConfirmed)` — lacks evidence quote, 4-gate status, and AI original value. | **Adopt `plan.md` rigor:** keep `extracted_fields` with `field_status` (`found`/`inferred`/`not_found`/`ambiguous`), `verification_status`, `original_ai_value`, `confirmed_value`, `is_confirmed`, `reviewed_at` + separate `extraction_evidence` table. |
| **Legal Corpus (`LegalProvision`)** | **Absent.** | `LegalProvision` in `Fig. 26` (`lawName`, `articleNumber`, `text`, `contractType`, `effectiveFrom`, `effectiveTo`, `embedding`). Prose `§2.4.5 p. 33` also requires instrument type, subject, property use, parent law, linked exceptions, Official Gazette source, retrieval date, reviewer, repeal date. | **Adopt shared read-only `legal_provisions` (NO `workspace_id`)** with ALL `§2.4.5` provenance columns + `original_text`/`normalized_text` + `content_tsv` + `embedding VECTOR(768)` + `embedding_model`/`dim` + `is_published`. Old versions remain immutable (`effective_to`). |
| **Alerts & Citations** | `Citations` (answer citations only; no review alert table). | `Alert(contractId, clauseId, category, explanation, reviewStatus)` + `AlertCitation(alertId, provisionId, quotedText)`. | Adopt `alerts` (make `clause_id` **nullable** for `MissingInfo` alerts; add `severity`, `is_abstention`, `contract_evidence_quote`) + `alert_citations` (surrogate `id`, `provision_id` FK, `quoted_text`, `is_verified`, `date_validity_verified`, `verified_at`). |
| **Obligations & Reminders** | **Absent.** | `Obligation(type, dueDate, amount, paymentStatus, paidDate, isConfirmed)`, `ReminderSetting(daysBefore, customDate, channels, notifyOtherParty)`, `Notification(channel, status, sentAt)`. | Adopt with critical fixes: add **`currency`**, **`is_recurring` / `recurrence_rule`** (required by `Fig. 2 p. 13`!), `workspace_id` for RLS, normalized `channels` (`TEXT[]`), `Notification` `scheduled_for`, `idempotency_key`, `attempt_count`, `failure_reason`, `provider_message_id`. |
| **Chat History** | Single-shot Q&A only; no session/thread model. | `ChatSession(workspaceId, createdAt)` + `ChatMessage(sessionId, sender, content, citations, createdAt)`. | Adopt `chat_sessions` (add `title`, optional nullable `contract_id` for single-contract vs. workspace-wide chat, `updated_at`) + `chat_messages` (add `has_sufficient_evidence`, `prompt_version`, `model_name`, `input_tokens`, `output_tokens`) + **`chat_message_citations`** table (instead of untyped JSONB alone) unifying `plan.md`'s `Citations` entity! |
| **Usage, Cost & Audit Logs** | `ContractAIAnalyses` (versioned AI outputs + tokens), `ProcessingJobs`, `AuditLogs`. | `AuditLog(userId, action, createdAt)` + `ApiUsageLog(workspaceId, model, tokens, status, createdAt)`. | Keep all four: `contract_ai_analyses`, `processing_jobs`, `audit_logs` (metadata-only, nullable `workspace_id` for admin actions), and `api_usage_logs` (split `tokens` → `input_tokens` + `output_tokens` + `estimated_cost_usd`, `task_type`, `duration_ms`, `http_status`, `error_code`, nullable `workspace_id` for corpus indexing). |

### 1.4 RAG Design Reconciliation (Dual-Corpus)

| Aspect | `plan.md` | Thesis PDF (`§2.4.4–2.4.5`, `§4.14 pp. 77–78`) | Reconciled Design |
|---|---|---|---|
| **Corpora** | Single corpus: tenant-scoped `document_chunks` only. | **Dual corpus:** (1) tenant-scoped contract chunks + (2) shared, read-only, date-versioned Egyptian `legal_provisions`. | **Dual-corpus hybrid retrieval**, queried via **separate SQL branches** so RLS isolation on `document_chunks` never mixes with public `legal_provisions`. |
| **Query Scope** | Single contract only (`WHERE tenant_id = @T AND contract_id = @C`). | **Workspace-wide** AI Chat across user's contracts + single-contract **Legal Review** (`Fig. 18 p. 68`, `Fig. 20 p. 70`). | Chat supports `contract_id` = `null` (all active contracts in `workspace_id`) or pinned to one contract (or subset IDs). Always filter `is_active = true` (latest confirmed/indexed version). |
| **Temporal & Scope Pre-Filtering** | Version/active filter only. | Filter `legal_provisions` by `contract_type`, `property_use`, `governing_regime` (exclude old-rent laws), and **`effective_from <= @ref_date AND (effective_to IS NULL OR effective_to >= @ref_date)`** *before* ranking (`§2.4.5 p. 33`, `§4.14.2 p. 78`). | Use `contract.execution_date` (or `start_date`, fallback explicitly flagged) for historical clause compliance review; default to current date (or contract date shown in UI) in Chat. Never apply repealed provisions silently. |
| **Retrieval Fusion** | 3-way parallel (`Exact` + `FTS/BM25` + `Vector`) → `RRF` (bug in `plan.md §8.5`: `IRankFusionService.Fuse` dropped `exactResults`) → `Cross-Encoder` → `ContextAssembly`. | Vector + keyword → `RRF` (`§4.14.2 p. 78`); Cross-Encoder optional. Notes `BM25` conceptually. | Keep **3-way search** (`Exact` + `FTS` + `Vector`) per corpus; fix `IRankFusionService.Fuse` to accept `exactResults`, `keywordResults`, `vectorResults`. Keep `plan.md` caveat: **PostgreSQL `ts_rank_cd` is NOT `BM25`** (configure Arabic text-search dictionary / `simple` + safe normalization in v1, evaluate true BM25 extension later). Make `Cross-Encoder` pluggable. |
| **Context Assembly & Citations** | Backend-owned `[Source 1]`, `[Source 2]`, XML delimiters `<document>`, token budget (`6000` illustrative), `hasSufficientEvidence`. | Distinct citation types: contract clause vs. legal provision (`AlertCitation` + `ChatMessage` citations); verifies retrieval + verbatim quote + date validity (`§4.14.2 p. 78`). | Use **distinct backend-owned prefixes**: **`[C1]`, `[C2]`** (contract chunks) and **`[L1]`, `[L2]`** (legal provisions), wrapped inside `<untrusted_contract_data>` vs `<legal_corpus_reference>`. LLM may never invent article/page numbers. Verify every cited ID was retrieved, quoted span exists in `normalized_text`/`original_text`, and provision was in force on `@ref_date`. |
| **Abstention & Evaluation Targets** | Abstention required (`hasSufficientEvidence: false`), no numeric KPI targets. | Proposes concrete **initial targets** (not measured results): OCR `CER ≤ 8%`, `WER ≤ 18%`; extraction `P/R/F1 ≥ 85%`, exact match `≥ 90%` (amounts/dates/IDs); issues `Recall ≥ 80%`, `Precision ≥ 75%`; RAG `P@5 ≥ 80%`, `Context Recall ≥ 85%`, `Citation Faithfulness ≥ 90%`, `Abstention ≥ 85%`; dataset `60–100` contracts + `100` Golden QA (`20%` double-annotated) (`§1.5 pp. 15–16`, `§2.8.1–2.8.2 pp. 41–43`). | Adopt PDF KPIs as **evaluation targets** inside `plan.md` Phase 9 (clearly labeled *"proposed targets, not measured results"*). |

```mermaid
flowchart TD
    Q["User Question (AI Chat) or Contract Clause (Legal Review)<br/>JWT supplies role='User' + workspace_id"]
    QA["QueryAnalysisService<br/>(article/clause IDs, contract_type, ref_date, keywords, semantic_query)"]
    Sub1["Tenant-Scoped Branch: document_chunks<br/>RLS: workspace_id = app.workspace_id<br/>(+ optional contract_id filter, active version only)<br/>Exact + FTS + Vector(768) -> RRF"]
    Sub2["Shared Corpus Branch: legal_provisions<br/>Read-only, NO workspace_id<br/>Pre-filter: contract_type, published,<br/>effective_from <= ref_date <= effective_to (excl. old-rent)<br/>Exact + FTS + Vector(768) -> RRF"]
    RR["Optional Pluggable IRerankingService<br/>(v1: RRF pass-through; benchmark Cross-Encoder in Phase 6)"]
    Ctx["ContextAssemblyService<br/>Assign [C1..Cn] & [L1..Lm] IDs, token budget,<br/>untrusted XML delimiters"]
    Gate{"Evidence Sufficiency Gate"}
    Abstain["Explicit Abstention<br/>(has_sufficient_evidence = false)"]
    LLM["ILLMService (Grounded Prompt, Temp = 0)"]
    Val["CitationValidationService<br/>1. ID retrieved? 2. Workspace authorized?<br/>3. Quote matches stored text? 4. Statute in force on ref_date?"]
    Persist["Persist ChatMessage / Alert + Verified Citations<br/>+ ApiUsageLog (metadata only)"]

    Q --> QA
    QA --> Sub1
    QA --> Sub2
    Sub1 --> RR
    Sub2 --> RR
    RR --> Ctx --> Gate
    Gate -->|"Insufficient"| Abstain --> Persist
    Gate -->|"Sufficient"| LLM --> Val
    Val -->|"Any Citation Invalid"| Abstain
    Val -->|"All Verified"| Persist
```

### 1.5 API Endpoints & Frontend (`Flutter` Mobile/Web)

- **Frontend Conflict:** `plan.md` assumes `React / Next.js` (`Day 14 p. 2`); Thesis PDF commits to **single `Flutter` (Dart) codebase for Mobile + Web** (`§1.4 p. 14`, `§2.8.4 p. 44`, `NFR-07 p. 54`) with camera scanning, bilingual RTL/LTR display, split-screen human verification, ChatGPT-style AI Chat, dashboard, reminders, and PDF/Excel export. **Recommendation:** Adopt **Flutter (Mobile + Web)**; note Flutter Web needs careful RTL/BiDi testing for mixed Arabic–English contract text and PDF/image side-by-side rendering.
- **API Endpoint Gap:** `plan.md` lists Day 21's 9 contract/document endpoints plus 7+ conflicting legacy routes (`§8.4`). Thesis PDF defines 15 Use Cases (`UC-01`–`UC-15`) but **zero HTTP routes**.
- **Reconciled Canonical REST API Surface** (retire legacy `/analyze`, `/ask`, `/upload`, `/ai/summarize`, `/contracts/{id}/summarize`; keep optional raw-text `/api/contracts/extract` only for dev/eval):

| Group | Method & Route | Auth / Role | Purpose | Source |
|---|---|---|---|---|
| **Auth** | `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/refresh`, `POST /api/auth/logout`, `GET /api/auth/me` | Public / Any | Email+password signup (creates 1:1 `Workspace` + default plan), JWT + refresh | Thesis `UC-01/02` |
| **Contracts & Ingestion** | `POST /api/contracts` (`202 Accepted`, multipart: PDF/DOCX/image) | `User` | Upload/scan contract (quota check → storage → async job) | `plan.md` Day 21 + `UC-03` |
| | `GET /api/contracts`, `GET /api/contracts/{id}`, `DELETE /api/contracts/{id}` | `User` | List/filter, get metadata, cascade delete + cancel reminders | Day 21 + `UC-11` |
| | `GET /api/contracts/{id}/status`, `GET /api/contracts/{id}/pages/{pageNo}/image` | `User` | Track pipeline stage; short-lived/proxied original image for HITL review | Day 21 + `UC-04` |
| | `POST /api/documents/{id}/reprocess` *(standardize: `POST /api/contracts/{id}/reprocess`)* | `User` | Scoped retry/reprocess by pipeline stage/version (`NFR-05`) | Day 21 fix (`§8.4`) |
| **Extraction, Review & Alerts** | `GET /api/contracts/{id}/fields`, `GET /api/contracts/{id}/clauses` | `User` | Extracted fields (with evidence) & logical clauses | Day 21 |
| | `POST /api/contracts/{id}/review` | `User` | Edit/confirm extracted values & obligations (`PendingReview → Confirmed`, audit-logged) | Day 21 + `UC-04` |
| | `GET /api/contracts/{id}/alerts`, `PATCH /api/alerts/{id}` | `User` | View 4-category alerts + `AlertCitation`s; dismiss/acknowledge | Thesis `UC-05` |
| **Obligations, Payments & Reminders** | `GET /api/obligations`, `POST /api/obligations/{id}/payment`, `DELETE /api/obligations/{id}/payment` | `User` | List confirmed obligations; mark paid / reverse mistake (`FR-10`, no gateway) | Thesis `UC-08` |
| | `GET/PUT /api/obligations/{id}/reminders`, `GET /api/notifications` | `User` | Configure days-before / custom date / channels / `notifyOtherParty` | Thesis `UC-09` |
| | `POST /api/webhooks/whatsapp/consent` | Signed provider | Record Other Party opt-in / withdrawal (`FR-12`) | Thesis `UC-09` |
| **AI Chat (Dual-Corpus RAG)** | `POST /api/chat/sessions`, `GET /api/chat/sessions`, `GET /api/chat/sessions/{id}/messages`, `DELETE /api/chat/sessions/{id}` | `User` | ChatGPT-style thread CRUD (optional `contractId` scope; `null` = workspace-wide) | Thesis `UC-06` |
| | `POST /api/chat/sessions/{id}/messages` *(support optional SSE streaming later)* | `User` | Send question → dual-corpus hybrid RAG → verified citations / abstention | Replaces Day 21 `/{id}/questions` |
| | `GET /api/contracts/{id}/citations` | `User` | View all verified alert + chat citations referencing contract | Day 21 |
| **Dashboard & Reports** | `GET /api/dashboard/summary` | `User` | Active/expiring/expired counts, required/paid/remaining totals, alerts | Thesis `UC-07` |
| | `POST /api/reports/export` (`format=pdf\|xlsx`) | `User` | Export filtered contracts/payments/obligations report | Thesis `UC-10` |
| **Subscription (User)** | `GET /api/subscriptions/plans`, `GET /api/workspace/subscription`, `GET /api/workspace/usage` | `User` | View plans, active entitlement, and remaining quota | **New (gap fill)** |
| **Platform Admin (Zero Contract Access)** | `GET /api/admin/users`, `PATCH /api/admin/users/{id}/status` | `PlatformAdmin` | List accounts (no contract content), activate/suspend/reactivate | Thesis `UC-12` |
| | `GET/POST/PATCH /api/admin/plans`, `PUT /api/admin/workspaces/{id}/subscription` | `PlatformAdmin` | Manage subscription plans & assign/override workspace plan | **New (gap fill)** |
| | `GET /api/admin/api-usage`, `GET /api/admin/api-usage/summary` | `PlatformAdmin` | Monitor calls, tokens, cost, latency, error codes (no prompts/text) | Thesis `UC-13` |
| | `GET/POST/PATCH /api/admin/legal-provisions`, `POST /api/admin/legal-provisions/{id}/publish` | `PlatformAdmin` | Curate, version, index & publish shared Egyptian legal corpus | Thesis `UC-14` |
| | `GET /api/admin/audit-logs` | `PlatformAdmin` | Inspect metadata-only audit logs | Thesis `UC-15` |

---

## 2. Single Source-of-Truth `database/schema.sql` Entity List

All tables use **PostgreSQL 16+**, `CREATE EXTENSION IF NOT EXISTS vector;` + `pgcrypto`, **`UUID` PKs**, **`snake_case`**, and `TIMESTAMPTZ` UTC timestamps.

**RLS Policy Classes:**
- **`T` (Tenant-strict):** `app.user_role = 'User' AND workspace_id = current_setting('app.workspace_id')::UUID` — **`PlatformAdmin` has zero `SELECT` access.**
- **`U` (User/Self or Admin metadata):** Users see own row; `PlatformAdmin` sees metadata columns only (no contract content).
- **`P` (Platform-shared read):** Read-only for `User` (published rows only); write/manage for `PlatformAdmin`.
- **`A` (Admin / Append-only telemetry):** Metadata only; `PlatformAdmin` reads all; `User` sees none (or own workspace usage summary via projection).

| # | Table Name | Boundary | PK & Key Columns (concise) | Key FKs & Indexes / Constraints | RLS |
|---|---|---|---|---|---|
| 1 | `users` | Identity | `id`, `full_name`, `email UNIQUE`, `password_hash`, `phone_number`, `role CHECK IN ('User','PlatformAdmin')`, `is_active`, `created_at`, `updated_at` | Unique lower(`email`) | `U` |
| 2 | `refresh_tokens` | Identity | `id`, `user_id`, `token_hash UNIQUE`, `expires_at`, `revoked_at`, `created_at` | FK `users(id)` ON DELETE CASCADE | `U` |
| 3 | `workspaces` | SaaS Tenant | `id`, `owner_user_id UNIQUE`, `name`, `created_at` | FK `users(id)` (`1:1` in MVP; future team join table ready) | `T` (id) / `A` (id+owner) |
| 4 | `subscription_plans` | Subscriptions | `id`, `code UNIQUE`, `name`, `monthly_price_egp`, `max_contracts_per_month`, `max_pages_per_contract`, `max_chat_messages_per_month`, `max_storage_mb`, `max_whatsapp_reminders_per_month`, `allow_deep_review`, `is_active`, `created_at` | `CHECK` non-negative quotas | `P` |
| 5 | `workspace_subscriptions` | Subscriptions | `id`, `workspace_id`, `plan_id`, `status CHECK IN ('Trial','Active','PastDue','Expired','Cancelled')`, `starts_at`, `ends_at`, `assigned_by_admin_id`, `created_at`, `updated_at` | FK `workspaces`, `subscription_plans`, `users`; partial unique active row per workspace | `T` (read) / `A` (write) |
| 6 | `contracts` | Contracts | `id`, `workspace_id`, `title`, `contract_number`, `contract_type`, `property_type`, `governing_regime`, `status` (user-facing), `pipeline_stage`, `execution_date`, `start_date`, `end_date`, `total_amount`, `currency`, `termination_clause`, `language_profile`, `active_document_version_id`, `created_at`, `updated_at`, `deleted_at` | FK `workspaces`; `CHECK (total_amount IS NULL OR total_amount >= 0)`; B-Tree `(workspace_id, status, end_date)` | `T` |
| 7 | `documents` | Ingestion | `id`, `workspace_id`, `contract_id`, `version_number`, `file_format CHECK IN ('pdf','docx','image')`, `storage_key` (private), `sha256_hash`, `file_size_bytes`, `page_count`, `extraction_pipeline_version`, `is_active`, `created_at` | FK `workspaces`, `contracts`; `UNIQUE(contract_id, version_number)` | `T` |
| 8 | `document_pages` | 3-Copy Raw | `id`, `workspace_id`, `document_id`, `pdf_page_index` (0-based), `printed_page_number`, `source_type CHECK IN ('digital','ocr','hybrid')`, `original_image_key`, `original_text` (**immutable**), `normalized_text`, `normalization_version`, `ocr_model`, `ocr_confidence` (nullable), `quality_flags JSONB`, `created_at` | FK `workspaces`, `documents`; `UNIQUE(document_id, pdf_page_index)` | `T` |
| 9 | `document_tables` | 3-Copy Tables | `id`, `workspace_id`, `document_id`, `page_id`, `table_index`, `table_json JSONB`, `flattened_text`, `created_at` | FK `workspaces`, `documents`, `document_pages` | `T` |
| 10 | `contract_clauses` | Legal Units | `id`, `workspace_id`, `contract_id`, `document_id`, `page_id`, `article_number`, `article_title`, `section_title`, `clause_number TEXT`, `language`, `original_text`, `normalized_text`, `start_page`, `end_page`, `clause_order` | FK `workspaces`, `contracts`, `documents`, `document_pages`; B-Tree `(workspace_id, contract_id, article_number, clause_number)` | `T` |
| 11 | `document_chunks` | RAG Index | `id`, `workspace_id`, `contract_id`, `document_id`, `clause_id` (nullable), `chunk_index`, `chunk_part`, `total_parts`, `start_page`, `end_page`, `article_number`, `article_title`, `section_title`, `clause_number TEXT`, `language VARCHAR(10)`, `original_text NOT NULL`, `normalized_text NOT NULL`, `content_tsv TSVECTOR`, `embedding VECTOR(768)`, `embedding_model`, `embedding_dim INT`, `chunking_version`, `content_hash`, `is_active`, `created_at` | FK `workspaces`, `contracts`, `documents`, `contract_clauses`; **HNSW** `(embedding vector_cosine_ops)`; **GIN** `(content_tsv)`; B-Tree `(workspace_id, contract_id, is_active)` | `T` |
| 12 | `contract_parties` | Extraction | `id`, `workspace_id`, `contract_id`, `name`, `party_role`, `national_id_encrypted` (PII), `phone_number`, `address`, `consent_status CHECK IN ('NotRequested','Pending','Granted','Withdrawn','Declined')`, `consent_at`, `consent_withdrawn_at` | FK `workspaces`, `contracts`; no PII in logs/reminders | `T` |
| 13 | `extracted_fields` | 4-Gate HITL | `id`, `workspace_id`, `contract_id`, `clause_id` (nullable), `field_name`, `original_ai_value`, `confirmed_value`, `field_status CHECK IN ('found','inferred','not_found','ambiguous')`, `verification_status CHECK IN ('Pending','Verified','Rejected','NeedsReview')`, `is_explicit`, `is_confirmed`, `reviewed_by_user_id`, `reviewed_at` | FK `workspaces`, `contracts`, `contract_clauses`, `users` | `T` |
| 14 | `extraction_evidence` | Evidence Gate | `id`, `workspace_id`, `field_id`, `document_id`, `page_id`, `source_quote`, `start_offset`, `end_offset`, `bounding_box JSONB` (nullable), `is_verified`, `verified_at` | FK `workspaces`, `extracted_fields`, `documents`, `document_pages` | `T` |
| 15 | `contract_ai_analyses` | Versioning | `id`, `workspace_id`, `contract_id`, `document_id`, `task_type`, `pipeline_version`, `prompt_version`, `model_name`, `result_json JSONB`, `input_tokens`, `output_tokens`, `status`, `created_at` | FK `workspaces`, `contracts`, `documents`; cache key indexed | `T` |
| 16 | `processing_jobs` | Async Jobs | `id`, `workspace_id`, `contract_id`, `document_id`, `stage`, `status CHECK IN ('Queued','Running','Completed','Failed','Cancelled')`, `attempt_count`, `error_code`, `started_at`, `completed_at`, `created_at` | FK `workspaces`, `contracts`, `documents` | `T` |
| 17 | `human_review_records` | HITL Audit | `id`, `workspace_id`, `contract_id`, `entity_type`, `entity_id`, `previous_value`, `new_value`, `reason`, `reviewed_by_user_id`, `reviewed_at` | FK `workspaces`, `contracts`, `users` | `T` |
| 18 | `legal_provisions` | Shared Corpus | `id`, `law_name`, `instrument_type CHECK IN ('Law','Decree','Regulation')`, `article_number`, `parent_law`, `subject`, `contract_type`, `property_use`, `governing_regime`, `linked_exceptions JSONB`, `effective_from DATE NOT NULL`, `effective_to DATE`, `official_source`, `gazette_issue`, `retrieved_at DATE`, `reviewer_name`, `language`, `original_text NOT NULL`, `normalized_text NOT NULL`, `content_tsv TSVECTOR`, `embedding VECTOR(768)`, `embedding_model`, `embedding_dim INT`, `is_published`, `created_at` | **NO `workspace_id`**; **HNSW** `(embedding vector_cosine_ops)`; **GIN** `(content_tsv)`; B-Tree `(contract_type, is_published, effective_from, effective_to)` | `P` |
| 19 | `alerts` | Legal Review | `id`, `workspace_id`, `contract_id`, `clause_id` (nullable for `MissingInfo`), `category CHECK IN ('MissingInfo','InternalContradiction','AmbiguousClause','PotentialLegalRisk')`, `severity`, `explanation`, `contract_evidence_quote`, `is_abstention`, `review_status CHECK IN ('Open','Accepted','Dismissed')`, `created_at` | FK `workspaces`, `contracts`, `contract_clauses` | `T` |
| 20 | `alert_citations` | Legal Trace | `id`, `workspace_id`, `alert_id`, `provision_id`, `quoted_text`, `is_quote_verified`, `is_date_validity_verified`, `verified_at` | FK `workspaces`, `alerts`, `legal_provisions` | `T` |
| 21 | `obligations` | Post-Sign | `id`, `workspace_id`, `contract_id`, `clause_id` (nullable), `party_id` (nullable), `obligation_type`, `description`, `due_date`, `is_recurring`, `recurrence_rule`, `amount`, `currency`, `payment_status CHECK IN ('Unpaid','Paid','Overdue','NotApplicable')`, `paid_date`, `is_confirmed`, `confirmed_at`, `created_at` | FK `workspaces`, `contracts`, `contract_clauses`, `contract_parties`; only `is_confirmed = true` reach dashboard/reminders | `T` |
| 22 | `reminder_settings` | Post-Sign | `id`, `workspace_id`, `obligation_id`, `contract_id`, `days_before INT`, `custom_date DATE`, `channels TEXT[]`, `notify_other_party BOOL`, `is_active`, `created_at` | FK `workspaces`, `obligations`, `contracts`; `CHECK` at least one of `days_before` or `custom_date` | `T` |
| 23 | `notifications` | Delivery | `id`, `workspace_id`, `reminder_id`, `recipient_user_id` (nullable), `recipient_party_id` (nullable), `channel CHECK IN ('App','Email','WhatsApp')`, `status CHECK IN ('Pending','Sent','Failed','SkippedNoConsent','Cancelled')`, `scheduled_for`, `sent_at`, `attempt_count`, `provider_message_id`, `failure_reason`, `idempotency_key UNIQUE` | FK `workspaces`, `reminder_settings`, `users`, `contract_parties`; payload = obligation type + due date only | `T` |
| 24 | `chat_sessions` | AI Chat | `id`, `workspace_id`, `contract_id` (nullable = workspace-wide), `title`, `created_at`, `updated_at` | FK `workspaces`, `contracts` | `T` |
| 25 | `chat_messages` | AI Chat | `id`, `workspace_id`, `session_id`, `sender CHECK IN ('User','Assistant')`, `content`, `has_sufficient_evidence`, `prompt_version`, `model_name`, `input_tokens`, `output_tokens`, `created_at` | FK `workspaces`, `chat_sessions` | `T` |
| 26 | `chat_message_citations` | RAG Trace | `id`, `workspace_id`, `message_id`, `source_label` (`C1`/`L1`), `source_type CHECK IN ('ContractChunk','LegalProvision')`, `chunk_id` (nullable), `provision_id` (nullable), `contract_id` (nullable), `page_number`, `article_number`, `clause_number`, `quoted_text`, `is_verified`, `verified_at` | FK `workspaces`, `chat_messages`, `document_chunks`, `legal_provisions`; `CHECK` exactly one of `chunk_id`/`provision_id` NOT NULL | `T` |
| 27 | `audit_logs` | Ops / Sec | `id`, `actor_user_id`, `actor_role`, `workspace_id` (nullable for admin corpus ops), `action`, `entity_type`, `entity_id`, `correlation_id`, `metadata_json JSONB` (**NO contract text / PII**), `created_at` | Append-only (revoke `UPDATE`/`DELETE` from app role) | `A` |
| 28 | `api_usage_logs` | Ops / Quota | `id`, `workspace_id` (nullable for admin corpus indexing), `provider`, `model`, `task_type`, `input_tokens`, `output_tokens`, `estimated_cost_usd`, `duration_ms`, `http_status`, `status`, `error_code`, `correlation_id`, `created_at` | **NO prompts/raw outputs/contract text**; B-Tree `(created_at, model)`, `(workspace_id, created_at)` | `A` / `T` (agg.) |

*(Optional later phase: `outbox_messages` table when introducing a Message Queue + Transactional Outbox Pattern per `plan.md Phase 7`.)*

### Unified Contract Status & Pipeline Stage State Machine

Separate **user-facing `contracts.status`** from **technical `contracts.pipeline_stage`**:
- **`pipeline_stage`:** `Uploaded → Classifying → ExtractingText → Normalizing → ExtractingFields → Validating → ChunkingAndEmbedding → ReviewingLegal → ReadyForReview` *(side states: `NeedsOcrReview`, `OutOfScope`, `Failed`)*.
- **`status` (UX):** `Processing` → `PendingReview` (mandatory human confirmation gate per Thesis `O7`/`FR-08`) → `Confirmed` (reaches dashboard & reminders) → `Expired` / `Deleted` *(side states: `OutOfScope`, `Failed`)*.

---

## 3. Clean Folder Structure Delta for `ConTrack`

### 3.1 Duplicate Aliases to **REMOVE** (existing 0-byte placeholders in `ConTrack\`)

| Alias Group | Remove These 0-Byte Files | Keep / Canonical Replacement |
|---|---|---|
| **OCR Abstractions & Infra** | `Application/Abstractions/IArabicOcrService.cs`, `Infrastructure/Documents/ArabicOcrService.cs` | `IOcrService.cs` (page/image input, nullable confidence/bbox) + `OcrProviderAdapter.cs` (or rename → `GeminiVisionOcrService.cs`) |
| **PDF / Digital Text Infra** | `Infrastructure/Documents/PdfTextExtractionService.cs` | `PdfLibraryAdapter.cs` (or rename → `PdfPigTextExtractor.cs`) + add `OpenXmlDocxExtractor.cs` |
| **LLM Infra & Response DTOs** | `Infrastructure/LLM/OpenAIService.cs`, `Application/DTOs/LLMResult.cs` | `GeminiLLMService.cs` (primary), `OpenAILLMService.cs` (optional fallback), `AnthropicLLMService.cs` (optional fallback — remove if unused), `LLMResponse.cs` |
| **Embedding Abstraction** | `Application/Abstractions/IQueryEmbeddingService.cs` | `IEmbeddingService.cs` (both single & batch methods) |
| **Vector Search Abstractions & DTOs** | `Application/Abstractions/IVectorRepository.cs`, `Application/Abstractions/IVectorSearchService.cs`, `Application/DTOs/VectorSearchRequest.cs`, `Application/DTOs/RetrievedChunkDto.cs` | `IVectorSearchRepository.cs` (dual-corpus methods) + `SearchResult.cs` + `SearchCriteria` DTO |
| **Q&A / RAG Orchestrators** | `Application/Abstractions/IContractQuestionService.cs`, `Application/Services/ContractQuestionService.cs`, `Application/Services/AskContractQuestionHandler.cs`, `Application/Services/ContractRetrievalService.cs` | `ContractQaService.cs` (implements `IChatService` / `IContractQaService`) + `HybridSearchService.cs` |
| **Extraction / Analysis Aliases** | `Application/Abstractions/IContractAiService.cs`, `Application/Services/ContractAiService.cs`, `Application/Services/AnalyzeContractUseCase.cs`, `Application/Services/ContractAnalysisService.cs`, `Application/Services/ExtractContractUseCase.cs`, `Application/DTOs/ContractDto.cs`, `Application/DTOs/ContractSummaryDto.cs`, `Application/DTOs/AnalyzeContractRequest.cs` | `ContractExtractionService.cs` + `ContractExtractionDto.cs` + `ContractSummaryService.cs` (`ContractSummaryResponse.cs`) + new `LegalReviewService.cs` |
| **Ingestion Orchestrators** | `Application/Services/DocumentIngestionService.cs`, `Application/Services/DocumentProcessingService.cs` | `ContractProcessingOrchestrator.cs` + `DocumentIngestionRouter.cs` |
| **Prose-Only Aliases (already not on disk)** | *Permanently retire:* `IContractService`, `SummarizationService`, `ExtractionService`, `ContractValidationService`, `ReviewWorkflowService`, `ContractPersistenceService` | Mapped to canonical services above |
| **Unused Legacy Chunking (optional)** | `Application/Services/FixedSizeChunkingStrategy.cs` *(keep only if benchmarking baseline vs. Structure-Aware + Recursive)* | `StructureAwareChunkingService.cs` + `RecursiveChunkingStrategy.cs` |

*(Total removed: **24 redundant 0-byte placeholder files**, or **25** if dropping `FixedSizeChunkingStrategy.cs` — leaving zero alias ambiguity before Phase 1 coding.)*

### 3.2 Net **ADD** Delta (Only When Approved — Do NOT Scaffold Yet)

- **`src/ConTrack.Domain/Entities/`**
  - *Keep:* `Contract.cs`, `ContractClause.cs`, `DocumentChunk.cs`, `ExtractedField.cs`, `Citation.cs` (→ chat/RAG citation or rename `ChatMessageCitation.cs`)
  - *Add:* `User.cs`, `RefreshToken.cs`, `Workspace.cs`, `SubscriptionPlan.cs`, `WorkspaceSubscription.cs`, `Document.cs`, `DocumentPage.cs`, `DocumentTable.cs`, `ContractParty.cs`, `ExtractionEvidence.cs`, `ContractAiAnalysis.cs`, `ProcessingJob.cs`, `HumanReviewRecord.cs`, `LegalProvision.cs`, `Alert.cs`, `AlertCitation.cs`, `Obligation.cs`, `ReminderSetting.cs`, `Notification.cs`, `ChatSession.cs`, `ChatMessage.cs`, `AuditLog.cs`, `ApiUsageLog.cs`
- **`src/ConTrack.Domain/Enums/`**
  - *Keep & update:* `ContractType.cs`, `PartyRole.cs`, `VerificationStatus.cs`
  - *Add:* `UserRole.cs` (`User`, `PlatformAdmin`), `PropertyType.cs`, `GoverningRegime.cs`, `ContractStatus.cs`, `PipelineStage.cs`, `DocumentSourceType.cs`, `FieldExtractionStatus.cs`, `AlertCategory.cs`, `AlertReviewStatus.cs`, `ObligationType.cs`, `PaymentStatus.cs`, `ConsentStatus.cs`, `NotificationChannel.cs`, `NotificationStatus.cs`, `SubscriptionStatus.cs`, `LegalInstrumentType.cs`, `CitationSourceType.cs`
- **`src/ConTrack.Application/`**
  - *Add Abstractions:* `IAuthService.cs`, `ITokenService.cs`, `IWorkspaceContext.cs`, `ISubscriptionService.cs`, `IQuotaEnforcer.cs`, `IDocxTextExtractor.cs`, `ILegalCorpusService.cs`, `ILegalReviewService.cs`, `IConsistencyCheckService.cs`, `IObligationService.cs`, `IReminderService.cs`, `IConsentService.cs`, `INotificationSender.cs`, `IChatService.cs`, `IDashboardService.cs`, `IReportExportService.cs`, `IAdminService.cs`, `IApiUsageLogger.cs`, `IAuditLogger.cs`, `ICacheService.cs`, `IPiiRedactionService.cs`, `IExactSearchService.cs`, `IHybridSearchService.cs`
  - *Add Services:* `AuthService.cs`, `SubscriptionService.cs`, `QuotaEnforcer.cs`, `LegalCorpusService.cs`, `LegalReviewService.cs`, `ConsistencyCheckService.cs`, `StructureAwareChunkingService.cs`, `ObligationService.cs`, `ReminderService.cs`, `ConsentService.cs`, `DashboardService.cs`, `AdminService.cs`
  - *Add Feature DTO folders* (replacing flat `DTOs/` pile): `DTOs/Auth/`, `DTOs/Contracts/`, `DTOs/Review/`, `DTOs/Obligations/`, `DTOs/Chat/`, `DTOs/Subscriptions/`, `DTOs/Admin/`
- **`src/ConTrack.Infrastructure/`**
  - *Documents:* add `OpenXmlDocxExtractor.cs`, `GeminiVisionOcrService.cs` (or repurpose `OcrProviderAdapter.cs`)
  - *LLM:* add `GeminiEmbeddingService.cs`, `PiiRedactionService.cs` (dev no-op/guard)
  - *Persistence:* add `ConTrackDbContext.cs` (or `NpgsqlConnectionFactory` with `SET LOCAL app.workspace_id` / `app.user_role` interceptor), `VectorSearchRepository.cs`, `LegalProvisionRepository.cs`, `SubscriptionRepository.cs`, `AuditLogRepository.cs`, `ApiUsageLogRepository.cs`
  - *Notifications/* *(new folder):* `EmailNotificationSender.cs`, `PushNotificationSender.cs`, `WhatsAppNotificationSender.cs`
  - *Reports/* *(new folder):* `PdfReportExporter.cs`, `ExcelReportExporter.cs`
  - *Scheduling/* *(new folder):* `ReminderDispatchWorker.cs`, `ContractProcessingWorker.cs`
  - *Security/* *(new folder):* `JwtTokenService.cs`, `PasswordHasher.cs`, `FieldEncryptionService.cs` (for `national_id_encrypted`)
  - *Caching/* *(new folder):* `ExactCacheService.cs`
- **`src/ConTrack.Api/`**
  - *Keep Controllers:* `ContractsController.cs`, `DocumentsController.cs` *(optionally fold `/reprocess` into `ContractsController.cs` and drop `DocumentsController.cs`)*
  - *Add Controllers:* `AuthController.cs`, `ObligationsController.cs`, `RemindersController.cs`, `WebhooksController.cs`, `ChatController.cs`, `DashboardController.cs`, `ReportsController.cs`, `SubscriptionsController.cs`, `AdminController.cs`
  - *Add Middleware:* `WorkspaceContextMiddleware.cs`, `CorrelationIdMiddleware.cs`
- **`docs/`:** `reconciliation_proposal.md` (this file).
- **`tests/`:** keep `ConTrack.UnitTests/` (`FakeLLMService.cs`) & `ConTrack.IntegrationTests/` (add cross-tenant RLS isolation + `PlatformAdmin` zero-contract-access test suites).

---

## 4. Preserved Safety, Validation & RAG Quality Guardrails

Every core guardrail from `plan.md` remains **mandatory** after reconciliation:
1. **3-Copy Text Preservation:** `original_text` (immutable, never overwritten) + `normalized_text` (safe Arabic normalization only — never strip negation `لا يجوز` → `يجوز`; dual numerals `١٥٠,٠٠٠` ↔ `150,000`) + `document_tables` (`JSONB`).
2. **4 Validation Gates Before Persistence:** (1) JSON Parse → (2) Schema/DTO (`System.Text.Json` + `FluentValidation`) → (3) Business/Domain rules (dates, currency, arithmetic sums, required fields per contract type) → (4) Source/Evidence Verification. Bounded retry (`maxAttempts = 2`) on parse/schema failure only — **never retry on `null`** (prevents guessing).
3. **`CanPersistAsVerified` & `Extracted != Approved`:** Plus Thesis `O7` human confirmation gate — nothing reaches dashboard or reminders without explicit `User` confirmation (`PendingReview → Confirmed`).
4. **Evidence Verification & Distinct Citation Prefixes:** Verify every `[C*]` / `[L*]` citation was actually retrieved, its quote matches stored text, and (for `[L*]`) the statute was in force on `@ref_date`.
5. **Explicit Abstention:** Return `has_sufficient_evidence = false` when retrieval score is low, sources conflict, a citation fails verification, or contract falls outside scope (e.g., old-rent laws).
6. **Pre-LLM Tenant Isolation, RLS & Zero-Access Admin:** Derive `workspace_id` and `role` solely from validated JWT; apply `SET LOCAL` per transaction; enforce RLS on all tenant tables (denying `PlatformAdmin` all contract content).
7. **Prompt-Injection Defense:** Wrap contract text in untrusted XML delimiters; never let LLM output trigger actions or bypass backend authorization.
8. **No Secrets in Code & Metadata-Only Logs:** `User Secrets` / Secret Manager / `.env` (gitignored); never commit API keys; never log API keys, auth headers, PII, prompts, raw LLM outputs, or contract text; exact cache key includes `workspace_id + contract_id + version + task_type + prompt_version + model`.
9. **Honest Retrieval & Dev-Data Hygiene:** `ts_rank_cd` is **not** `BM25`; synthetic/anonymised contracts only during dev/eval until paid tier + PDPL 151/2020 controls are in place; decision-support disclaimer on all legal outputs.

---

## 5. Open Decisions Required Before Updating `plan.md` / Scaffolding

1. **SaaS Subscription Billing in MVP:** Manual admin-assigned plans only (`PUT /api/admin/workspaces/{id}/subscription`) — **recommended** — or integrate a payment gateway (Paymob/Stripe)? Also confirm default free/trial plan limits.
2. **Flutter Repository Layout:** Place Flutter Mobile/Web inside `ConTrack/frontend/` (monorepo) or in a separate repo?
3. **Model Verification Gate (Phase 0):** Confirm you want us to verify live Gemini API specs for `gemini-3.5-flash-lite`, `gemini-3.8-flash`, and `gemini-embedding-001` @ `768` dims (pricing, structured-output support, retention tier, Arabic OCR accuracy) before locking `VECTOR(768)` in `schema.sql`.
4. **Cross-Encoder Reranking:** Ship MVP with RRF-only (pluggable `IRerankingService` pass-through) and add Cross-Encoder only if Golden QA requires it?
5. **External Notification Providers:** Which concrete providers for Email, Push (e.g., FCM), and WhatsApp Business API (and consent webhook)?
6. **Route & Controller Cleanup:** Fold `POST /api/documents/{id}/reprocess` into `POST /api/contracts/{id}/reprocess` and remove `DocumentsController.cs`, and keep/drop dev-only `POST /api/contracts/extract`?
7. **Tool / Function Calling (Day 6):** Confirm deferred/out-of-scope for MVP v1.
8. **`.NET` SDK & Target Framework:** Confirm `.NET 8 LTS` vs `.NET 9` (note: `.NET 9` STS vs `.NET 8/10 LTS`).
9. **Citation & Alert Table Details:** Approve normalized `chat_message_citations` (table #26 above) alongside `alert_citations` (table #20), and `national_id_encrypted` at rest with strict masking in API responses.
10. **Approval to Proceed:** Once confirmed, tell me whether to (a) rewrite `ConTrack/plan.md` from this single source of truth, (b) remove the 24–25 redundant 0-byte aliases and scaffold the new 0-byte files + `database/schema.sql`, or (c) both.
