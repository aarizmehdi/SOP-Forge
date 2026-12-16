<div align="center">

# SOP Forge

**Enterprise SOP Knowledge & Governed Request Engine: evidence-grounded policy retrieval, bilingual conversational intake, and deterministic compliance enforcement.**

[![Live App](https://img.shields.io/badge/Live_Product-sop--forge--web.vercel.app-0ea5e9?style=for-the-badge)](https://sop-forge-web.vercel.app)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776ab?style=for-the-badge&logo=python&logoColor=white)](backend/pyproject.toml)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.141.1-009688?style=for-the-badge&logo=fastapi&logoColor=white)](backend/requirements.txt)
[![LangGraph](https://img.shields.io/badge/LangGraph-1.2.11-1c3c3c?style=for-the-badge)](backend/requirements.txt)
[![MongoDB](https://img.shields.io/badge/MongoDB-Motor_3.7.1-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](backend/requirements.txt)

[Live Product](https://sop-forge-web.vercel.app) · [Architecture](#architecture) · [API Reference](#api-reference) · [Getting Started](#getting-started) · [Author](https://aarizm.dev)

</div>

---

## What It Is

**In plain terms:** SOP Forge turns static company Standard Operating Procedure (SOP) documents into an interactive workspace where employees get policy-grounded answers in English or Roman Urdu and submit leave, expense reimbursement, or IT access requests that are checked against deterministic company rules before routing to managers or executives.

**Technically:** SOP Forge is a FastAPI and LangGraph orchestration platform backed by MongoDB, optional Redis caching, OpenAI embeddings (`text-embedding-3-small`), and DeepSeek (`deepseek-chat`) structured language understanding. Language models are strictly isolated to candidate fact extraction and response phrasing. All request schemas, Monday-through-Friday working-day arithmetic, evidence collection gates, compliance math (Decision Model and Notation, or DMN), role-based access control (RBAC), and immutable audit logging are owned and enforced by deterministic Python services.

---

## Who It Is For & The Problem

Enterprise teams (HR, Finance Operations, IT Security, Department Managers, and Executives) rely on written SOP manuals for compliance, yet employees often struggle to navigate dense policy documents and managers spend hours reviewing routine requests or chasing missing context.

| Operational Challenge | General Chatbot Approach | SOP Forge Governed Approach |
| :--- | :--- | :--- |
| **Policy discovery** | Generates plausible-sounding policy answers without verifiable grounding | Retrieves active SOP chunks through `PolicyRetrievalAdapter` with chunk references and typed retrieval states (`match`, `no_match`, `degraded`, `error`) |
| **Decision integrity** | Lets an LLM approve requests or invent leave balances and dates | Separates LLM parsing from deterministic Python DMN rules (`dmn_rule_engine`) and live HRMS data |
| **Incomplete or ambiguous requests** | Submits partial guesses or loops endlessly on unclear replies | Validates server-owned `RequestDraft` state, resolves natural dates, clarifies up to 3 times per concept, and closes stalled threads cleanly without creating orphan requests |
| **Supporting documentation** | Trusts chat text claiming a document was uploaded | Enforces an authenticated `EVIDENCE_GATE` (`upload_evidence` or explicit `skip_evidence`), verifies file magic bytes, and always routes required-evidence cases for human review |
| **Language barriers** | Mixes languages inconsistently or fails on Roman Urdu | Locks a chosen output language (`en` or `roman_urdu`) per conversation while understanding English, Roman Urdu, and mixed-language input |
| **Governance & compliance** | Mixes casual errors with policy bypass attempts and leaves opaque logs | Logs typed `HRIncident` alerts separately from normal workflows and records append-only `AuditLog` entries across every transition |

---

## How It Works Step by Step

### A. Conversational Request & Policy Flow
1. **Domain & Language Selection (`DOMAIN_SELECTION` -> `LANGUAGE_SELECTION`)**: An authenticated employee selects one of four scoped domains (`leave_hr`, `expenses_finance`, `it_system_access`, or `policies_general`) and an immutable output language (`en` or `roman_urdu`). Only after both selections does the client call `POST /api/request/assistant/start`, creating a server-owned `RequestDraft` UUID in MongoDB.
2. **Holistic Turn Understanding**: On each message (`POST /api/request/assistant`), `extract_candidates` (DeepSeek `deepseek-chat`, with a bounded regex fallback `development_candidates` when unconfigured or unavailable) extracts allowlisted `facts`, `recovered_facts`, `corrections`, conversational intent (`request`, `policy`, `balance`, `help`, `general`, `request_policy`), leave category inference, and typed governance signals.
3. **Deterministic Repair & Normalization**: Python repairs partial candidate payloads (`repair_candidate`), recovers references from server-owned `recent_turns` (`recover_prior_reference`), blocks silent resolution of ambiguous slash dates like `10/11` (`enforce_date_ambiguity`), preserves substantive free-form explanations (`preserve_last_required_explanation`), merges only domain-valid fields (`merge_candidates`), and runs working-day date normalization (`normalization.py`).
4. **Side Questions & Clarification Guardrails**: Policy and balance questions (`policy`, `balance`, `request_policy`) query `PolicyRetrievalAdapter` or `MockHRMSBridge` and answer while preserving all collected draft fields. Unresolved concepts trigger progressively clearer prompts up to 3 attempts; failing a third clarification closes the draft as `incomplete_conversation` without creating a request.
5. **Evidence Gate (`EVIDENCE_GATE`)**: For sick leave meeting or exceeding `SICK_EVIDENCE_THRESHOLD_DAYS` (default `3` working days), the server locks ordinary chat controls and exposes exactly two authenticated actions: **Upload Evidence** (`POST /api/evidence/draft/{conversation_id}`) or **Skip Evidence** (`POST /api/evidence/draft/{conversation_id}/skip`).
6. **Governed Submission & Response Composition**: Completed drafts run a live preflight, claim a stable `request_id` with optimistic compare-and-set revision checks (`revision`), execute the LangGraph DMN workflow, transition to `TERMINAL` (`View Request` and `Start New Conversation`), and compose a reply validated by `is_safe_composition` to prevent UUID leaks, wrong-language text, or contradicted statuses.

### B. Direct Form Submission & Review Flow
1. **Structured Form Path**: Employees can also submit leave, reimbursement, or IT access requests directly via `POST /api/request/submit`, which shares the exact same `normalize_submission` boundary and triggers the LangGraph evaluation pipeline in the background.
2. **Manager Review & Executive Override**: Escalated requests appear in the department-scoped Review Panel (`GET /api/review/pending`) with an SLA countdown (`SLA_DEFAULT_HOURS=2`). Managers approve, reject, or request more info (`POST /api/review/{request_id}/decide`), while executives can apply an override with mandatory justification (`POST /api/review/{request_id}/override`), protected by optimistic timestamp/status guards against stale background writes.

---

## Features

### Employee Experience & Conversational AI
- **Scoped 4-Domain Assistant**: Dedicated domain boundaries for `leave_hr`, `expenses_finance`, `it_system_access`, and read-only `policies_general` (which answers policy questions and never creates requests).
- **Bilingual Output Locking**: Understands English, Roman Urdu, and mixed-language input while guaranteeing replies strictly stay in the user's selected output language (`en` or `roman_urdu`).
- **Typo-Tolerant Natural Date & Working-Day Engine**: Parses ISO dates, named months, ordinals, relative terms (`today`, `tomorrow`, `aaj`, `kal`, `parso`), and `this`/`next` weekdays using organization-local timezone (`ORGANIZATION_TIMEZONE`), computes inclusive Monday-Friday working days, rejects half-day multi-day combinations, stops past start dates before submission, and flags ambiguous numeric slash dates for clarification.
- **Voice Dictation Support**: Includes browser microphone speech-to-text (`webkitSpeechRecognition` in `chat-assistant.js`) alongside a backend AssemblyAI realtime token endpoint (`GET /api/speech/token`).
- **Structured Request Form & Tracking**: Dynamic form submission (`RequestForm`) and request tracker (`MyRequests`) with authenticated evidence upload and in-browser blob file viewing.

### Deterministic Policy & DMN Decision Engine
- **Leave Governance**: Checks valid leave categories (`annual`, `sick`, `casual`, `unpaid`), deterministic zero-backdate rejection (`start_date < today_local()`), >365-day advance planning escalation, live HRMS leave balances, company blackout date overlaps, team leave overlap (`>= 2` approved teammates), and sick-leave medical evidence thresholds.
- **Reimbursement Governance**: Normalizes `USD` currency notation without FX conversion and evaluates category auto-approval limits (`travel`: $500, `medical`: $1,000, `equipment`: $300, `other`: $150), escalating out-of-bounds claims for review.
- **IT Access Governance**: Auto-approves `read` access requests and escalates `write`, `admin`, and `root` privilege requests for manual IT manager review.
- **Fail-Closed Safety**: HRMS outages, missing employee profiles, workflow exceptions, or invalid states automatically route requests to `escalated` / `routed` for human review rather than failing open.

### Policy RAG & No-Code SOP Administration
- **No-Code SOP Management**: Admins create, update (auto-incrementing `version` and re-embedding on text change), inspect chunk vector status, and soft-deactivate (`is_active=false`) SOP manuals via the UI.
- **Section-Aware Chunking & Typed Retrieval**: Splits markdown manuals on `##` / `###` headings (or paragraphs) up to 800 characters, embeds via OpenAI, and exposes `PolicyRetrievalAdapter` returning typed `match`, `no_match`, `degraded` (keyword overlap fallback), or `error` outcomes completely decoupled from DMN approval rules.

### Governance, Security & Oversight
- **4-Tier RBAC Hierarchy**: `employee` (0) < `manager` (1) < `executive` (2) < `admin` (3), enforced via FastAPI dependencies (`require_employee`, `require_manager`, `require_executive`, `require_admin`) and SPA route guards.
- **Role-Adapted Views**:
  - **Managers**: Team Action Center dashboard, department-scoped Review Panel with live SLA timers, Audit Trail with CSV export, and HR Incidents queue.
  - **Executives & Admins**: Executive Command Center (AI Resolution Rate, Total Volume, Escalation Rate, SLA Breaches), organization-wide Review Panel with Executive Override controls, and SOP Administration.
- **Evidence Security**: Allows only PDF, JPEG, and PNG uploads up to 5 MB, validates file magic-byte signatures (`%PDF-`, JPEG SOI, PNG header), strips internal storage paths from API responses, enforces employee/department/org authorization on reads and uploads, and sends `X-Content-Type-Options: nosniff`.
- **Segregated HR Incidents**: Detects typed governance concerns (`policy_bypass_attempt`, `authority_impersonation`, `fraudulent_authoritative_claim`, `security_control_manipulation`, `serious_threat_or_harassment`) above `INCIDENT_CONFIDENCE_THRESHOLD` and isolates them in `hr_incidents` without polluting request audit trails or letting ordinary frustration trigger false incidents.

---

## Architecture

SOP Forge separates conversational interpretation, RAG policy retrieval, deterministic DMN workflow execution, and human review into clear authority boundaries:

```mermaid
flowchart TD
    UI["Frontend SPA (Vanilla HTML / CSS / JS)"] -->|"JWT Bearer Auth and API Requests"| API["FastAPI Application (backend/app/main.py)"]

    subgraph ConversationLayer["Conversational Engine (Leave / Expense / IT / Policies)"]
        API -->|"POST /api/request/assistant"| CS["Conversation Service"]
        CS -->|"Structured Turn Extraction"| CE["Candidate Extraction (DeepSeek / Fallback)"]
        CS -->|"Date & Schema Validation"| NORM["Normalization & Working-Day Engine"]
        CS -->|"Draft CAS State"| DB[("MongoDB Collections")]
        CS -->|"Typed Response Plan"| RC["Response Composition & Safety Validator"]
        CS -->|"Policy Bypass Signals"| INC[("hr_incidents")]
    end

    subgraph WorkflowLayer["Governed LangGraph + DMN Pipeline"]
        API -->|"POST /api/request/submit"| GRAPH["LangGraph StateGraph"]
        CS -->|"finalize_draft"| GRAPH
        GRAPH --> INTAKE["intake Node (HRMS + Evidence Check)"]
        INTAKE --> RETRIEVE["retrieve_policy Node"]
        RETRIEVE --> DMN["dmn_rule_engine Node"]
        DMN -->|"check_confidence"| BRANCH{"DMN Pass & Confidence >= Threshold?"}
        BRANCH -->|"Yes"| AUTO["auto_decide (resolved)"]
        BRANCH -->|"No / Fail-Closed"| ESC["escalate (SLA + Redis Cache)"]
        ESC --> OVR["override_check"]
        AUTO --> AUDIT["audit_log Node"]
        OVR --> AUDIT
        AUDIT --> DB
    end

    subgraph DataAndIntegrations["Storage & External Adapters"]
        RETRIEVE -->|"PolicyRetrievalAdapter"| SOP["SOP Service (Python Cosine / Keyword Fallback)"]
        SOP --> DB
        SOP -->|"text-embedding-3-small"| OPENAI["OpenAI Embeddings API"]
        INTAKE --> HRMS["HRMSBridge (MockHRMSBridge)"]
        ESC -->|"Non-authoritative State Cache"| REDIS[("Redis / InMemoryRedis")]
        API -->|"GET /api/speech/token"| AAI["AssemblyAI Realtime Token API"]
        API -->|"File Storage (uploads/evidence)"| DISK[("Local Filesystem")]
    end
```

### Active vs. Dormant Modules
- **Active Graph (`backend/orchestration/graph.py`)**: `intake` -> `retrieve_policy` -> `dmn_rule_engine` -> `check_confidence` -> `auto_decide` / (`escalate` -> `override_check`) -> `audit_log`.
- **Dormant Modules**: `backend/orchestration/nodes/extract_variables.py` and `backend/orchestration/nodes/evaluate.py` exist on disk but are not wired into `build_sop_graph()`. Neither conversational flows nor form submissions invoke them.

---

## Tech Stack

Versions below are taken directly from `backend/requirements.txt`, `requirements.txt`, `backend/pyproject.toml`, and `frontend/index.html`.

| Layer | Technology | Version / Constraint | Manifest Source |
| :--- | :--- | :--- | :--- |
| **Runtime** | Python | `>=3.11` | `backend/pyproject.toml` |
| **API Framework** | FastAPI | `0.141.1` (`>=0.115.0`) | `backend/requirements.txt`, `requirements.txt` |
| **ASGI Server** | Uvicorn (`standard`) | `>=0.30.0` | `requirements.txt`, `backend/pyproject.toml` |
| **Workflow Engine** | LangGraph | `1.2.11` (`>=0.2.0`) | `backend/requirements.txt`, `requirements.txt` |
| **LLM Integration** | `langchain-core`, `langchain-openai` | `1.6.0` (`>=0.3.0`) | `backend/requirements.txt`, `requirements.txt` |
| **LLM Provider** | DeepSeek (`deepseek-chat` via OpenAI-compatible API) | `https://api.deepseek.com/v1` | `candidate_extraction.py`, `response_composition.py` |
| **Embeddings** | OpenAI Embeddings (`text-embedding-3-small`) | 1536 dims via `httpx==0.28.1` | `backend/app/config.py`, `sop_service.py` |
| **Primary Database** | MongoDB via `motor` (async driver) | `3.7.1` (`>=3.6.0`) | `backend/requirements.txt`, `requirements.txt` |
| **Cache (Optional)** | Redis via `redis` (with `InMemoryRedis` fallback) | `8.1.0` (`>=5.0.0`) | `backend/requirements.txt`, `requirements.txt` |
| **Validation & Settings** | `pydantic`, `pydantic-settings` | `2.13.4`, `2.15.0` | `backend/requirements.txt` |
| **Auth & Crypto** | `python-jose` (`HS256`), `passlib` (`pbkdf2_sha256` / `bcrypt`) | `3.5.0`, `1.7.4` | `backend/requirements.txt` |
| **File Uploads & TZ** | `python-multipart`, `tzdata` | `>=0.0.9`, `>=2024.1` | `backend/requirements.txt` |
| **Frontend** | Vanilla HTML5, CSS3, ES6+ SPA (hash router) | Built-in | `frontend/` |
| **Speech** | Browser `webkitSpeechRecognition`, `RecordRTC`, AssemblyAI v2 token API | RecordRTC `5.6.2` | `frontend/index.html`, `backend/app/api/speech.py` |
| **Dev & Testing** | `pytest`, `pytest-asyncio`, `pytest-cov`, `ruff`, Node `node:test` | `pytest>=8.0.0`, `ruff>=0.6.0` | `backend/pyproject.toml`, `frontend_contract.test.js` |

> **Manifest Note**: `backend/requirements.txt` holds pinned runtime versions (`fastapi==0.141.1`, `pydantic==2.13.4`, etc.), whereas root `requirements.txt` and `backend/pyproject.toml` specify minimum bounds and include `uvicorn[standard]`, `python-dotenv`, `tiktoken`, `langchain-deepseek`, and `langchain-community` not listed in `backend/requirements.txt`.

---

## Repository Structure

```text
SOP-Forge/
├── .env.example                                # Sample environment variable template
├── docker-compose.yml                          # Local Redis 7 & legacy PostgreSQL/pgvector service definitions
├── railway.toml                                # Railway Nixpacks deploy configuration
├── render.yaml                                 # Render web service deployment configuration
├── requirements.txt                            # Root Python dependency ranges (includes uvicorn)
├── sopforge.md                                 # Legacy AI context notes (superseded by docs/ & code)
├── backend/
│   ├── pyproject.toml                          # Package metadata (sop-forge v0.1.0), pytest & ruff config
│   ├── requirements.txt                        # Pinned backend runtime dependencies
│   ├── app/
│   │   ├── main.py                             # FastAPI entrypoint, CORS, /health, router & static SPA mounts
│   │   ├── config.py                           # Pydantic Settings loaded from environment / .env
│   │   ├── database.py                         # Async Motor MongoDB client & Redis/InMemoryRedis setup
│   │   ├── api/
│   │   │   ├── admin.py                        # /api/admin/sop CRUD & chunk inspection
│   │   │   ├── audit.py                        # /api/audit logs & summary statistics
│   │   │   ├── auth.py                         # /api/auth/login & /api/auth/me
│   │   │   ├── evidence.py                     # Draft & request evidence upload, skip, list, & file download
│   │   │   ├── incident.py                     # /api/incidents listing & dismissal
│   │   │   ├── request.py                      # Conversational assistant, form submission, & request queries
│   │   │   ├── review.py                       # Manager pending review, decision, & executive override
│   │   │   └── speech.py                       # /api/speech/token AssemblyAI temporary token issuer
│   │   ├── auth/
│   │   │   ├── jwt.py                          # Password hashing & JWT Bearer validation
│   │   │   └── rbac.py                         # 4-tier RBAC hierarchy dependencies
│   │   ├── integrations/
│   │   │   ├── hrms_bridge.py                  # Abstract HRMSBridge contract
│   │   │   ├── hrms_mock.py                    # MockHRMSBridge (balances, profiles, blackout dates, overlap)
│   │   │   └── zkteco_biometric.py             # Mock ZKTeco biometric punch adapter (not active in routes)
│   │   ├── models/                             # Pydantic/MongoDB ODM schemas (audit, draft, evidence, incident, request, sop, user)
│   │   ├── schemas/                            # API request/response schemas & field-level strict validators
│   │   └── services/
│   │       ├── audit_service.py                # Append-only audit creation, queries, & aggregation
│   │       ├── candidate_extraction.py         # DeepSeek structured parser & regex fallback
│   │       ├── conversation_service.py         # Server-owned draft lifecycle, planner, preflight, & submission
│   │       ├── normalization.py                # Shared form/chat date parsing, working-day math, & validation
│   │       ├── policy_retrieval.py             # PolicyRetrievalAdapter & typed status outcomes
│   │       ├── request_service.py              # Request CRUD, dept-scoped access, review, & override logic
│   │       ├── response_composition.py         # ResponsePlan validation, DeepSeek phrasing, & safe fallbacks
│   │       └── sop_service.py                  # SOP chunking, OpenAI embeddings, & cosine/keyword search
│   ├── orchestration/
│   │   ├── state.py                            # LangGraph RequestState TypedDict
│   │   ├── graph.py                            # StateGraph builder & run_request_workflow entrypoint
│   │   ├── edges.py                            # Conditional DMN + confidence routing edge
│   │   └── nodes/                              # intake, retrieve_policy, dmn_rule_engine, auto_decide, escalate, override_check, audit_log (+ dormant extract_variables, evaluate)
│   └── tests/
│       ├── fakes.py                            # In-memory Mongo-compatible test adapter
│       ├── test_conversation_engine.py         # End-to-end backend regression suite
│       ├── frontend_contract.test.js           # Node contract tests for UI auth, escaping, & state machine
│       └── redteam_conversations.py            # 30-case live DeepSeek / fallback evaluation harness
├── docs/
│   ├── architecture/
│   │   ├── SOP_FORGE_PHASE1_RUNTIME_ARCHITECTURE.md
│   │   └── SOP_FORGE_CONVERSATIONAL_AI_V2.md
│   └── reports/
│       └── SOP_FORGE_CONVERSATION_ENGINE_REFACTOR_REPORT.md
├── frontend/
│   ├── index.html                              # Login screen, sidebar shell, & script loader
│   ├── index.css                               # Dark design system styles
│   ├── vercel.json                             # /api/* rewrite proxy to Railway backend
│   └── js/
│       ├── api.js                              # Fetch API client with Bearer headers
│       ├── auth.js                             # localStorage token/user state & role helpers
│       ├── router.js                           # Hash router with RBAC guards
│       ├── app.js                              # Bootstrap, login handler, toast, & escapeHtml
│       └── components/                         # admin-panel, audit-viewer, chat-assistant, dashboard, incidents, my-requests, request-form, review-panel
└── scripts/
    ├── init_prod.py                            # Active MongoDB bootstrap seeder (departments, 4 role users, 2 SOPs)
    ├── test_flow.py                            # Local HTTP end-to-end smoke script
    ├── migrations/migrate_legacy_evidence.py   # Idempotent MongoDB migration for legacy awaiting_evidence rows
    ├── clean_db.py                             # Legacy SQLAlchemy script (incompatible with MongoDB runtime)
    ├── generate_mock_sop.py                    # Legacy SQLAlchemy script (incompatible with MongoDB runtime)
    ├── init_db.sql                             # Legacy PostgreSQL pgvector initialization SQL
    ├── seed_sop.py                             # Legacy SQLAlchemy SOP seeder (incompatible with MongoDB runtime)
    └── seed_users.py                           # Legacy SQLAlchemy user seeder (incompatible with MongoDB runtime)
```

---

## API Reference

All endpoints except `GET /health`, static frontend routes (`/`), and `POST /api/auth/login` require an `Authorization: Bearer <token>` header.

### System & Authentication
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/health` | Public | Returns service health, `version`, `llm_configured`, and `redis_connected` |
| `POST` | `/api/auth/login` | Public | Authenticates `email` and `password`, returning a JWT Bearer token and user profile fields |
| `GET` | `/api/auth/me` | Authenticated | Returns the current user profile with resolved `department_name` |

### Employee Requests & Conversational AI
| Method | Endpoint | Min Role | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/request/assistant/start` | `employee` | Starts an owned conversation (`domain`, `language`), returning `201` with `conversation_id`, `ui_state`, and welcome reply |
| `POST` | `/api/request/assistant` | `employee` | Processes one conversational turn (`message`, `conversation_id`), handling extraction, policy/balance questions, clarifications, or submission |
| `POST` | `/api/request/submit` | `employee` | Submits a normalized `leave`, `reimbursement`, or `it_access` form payload (`201`) and runs the LangGraph workflow in `BackgroundTasks` |
| `GET` | `/api/request/my` | `employee` | Lists the authenticated user's submitted requests (`limit`, `offset`) with internal `confidence` stripped |
| `GET` | `/api/request/leave-balances` | `employee` | Fetches live HRMS leave balances for the current employee |
| `GET` | `/api/request/{request_id}` | `employee` | Fetches request details; enforces own / same-department manager / org-wide executive & admin scope and hides AI internal reasoning from `employee` users |

### Supporting Evidence
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/evidence/draft/{conversation_id}` | `employee`+ | Uploads PDF/JPEG/PNG (<= 5 MB) for an `awaiting_evidence` draft, confirms persistence, submits through LangGraph, and closes the conversation |
| `POST` | `/api/evidence/draft/{conversation_id}/skip` | `employee`+ | Records explicit omission (`evidence_omitted` audit event), routes the request for human review, and closes the conversation |
| `POST` | `/api/evidence/upload/{request_id}` | Owner / Dept Manager / Exec / Admin | Attaches evidence to an `in_progress` or `escalated` request and routes it for human review (blocked on `resolved` or `overridden` requests) |
| `GET` | `/api/evidence/file/{evidence_id}` | Owner / Dept Manager / Exec / Admin | Streams stored evidence bytes with `X-Content-Type-Options: nosniff` |
| `GET` | `/api/evidence/request/{request_id}` | Owner / Dept Manager / Exec / Admin | Lists safe evidence metadata (`id`, `original_filename`, `content_type`, `size_bytes`, `uploaded_at`) |

### Manager Review & Executive Override
| Method | Endpoint | Min Role | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/review/pending` | `manager` | Lists requests by `status_filter` (`escalated`, `past`/`resolved`, `all`) with SLA remaining minutes; department-scoped for managers, org-wide for executives/admins |
| `POST` | `/api/review/{request_id}/decide` | `manager` | Applies `approved`, `rejected`, or `routed` (more info) with `comment` (`5-2000` chars) using optimistic concurrency checks |
| `POST` | `/api/review/{request_id}/override` | `executive` | Overrides a request (`approved` or `rejected`) with mandatory `justification` (`10-2000` chars); prevented if already overridden |

### SOP Administration, Audit, Incidents & Speech
| Method | Endpoint | Min Role | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/admin/sop` | `admin` | Lists SOP documents (`active_only=true` by default) |
| `POST` | `/api/admin/sop` | `admin` | Ingests a new SOP document (`title`, `category`, `content_text` >= 50 chars), chunks, embeds, and logs `SOP_UPDATED` |
| `GET` | `/api/admin/sop/{document_id}` | `admin` | Retrieves an SOP document and its `chunk_count` |
| `PUT` | `/api/admin/sop/{document_id}` | `admin` | Updates an SOP document; increments `version` and regenerates chunks/embeddings when `content_text` changes |
| `DELETE` | `/api/admin/sop/{document_id}` | `admin` | Soft-deactivates (`is_active=false`) an SOP document |
| `GET` | `/api/admin/sop/{document_id}/chunks` | `admin` | Lists chunks and embedding presence flags for a document |
| `GET` | `/api/audit/logs` | `manager` | Queries immutable audit logs (`request_id`, `event_type`, `days`, `limit`, `offset`) |
| `GET` | `/api/audit/logs/{request_id}` | `manager` | Returns the audit trail for a specific request |
| `GET` | `/api/audit/summary` | `manager` | Returns aggregate counts (`total_entries`, `auto_approved`, `auto_rejected`, `escalated`, `overridden`, `sla_breaches`) |
| `GET` | `/api/incidents` | `manager` | Lists flagged conversational `HRIncident` entries (up to 100, newest first) |
| `PUT` | `/api/incidents/{incident_id}/dismiss` | `manager` | Marks an `HRIncident` as `reviewed` |
| `GET` | `/api/speech/token` | Authenticated | Issues a 1-hour AssemblyAI realtime streaming token |

---

## Data Flow

### MongoDB Collections
SOP Forge persists authoritative runtime state across 10 MongoDB collections:
- `users`, `departments`: Identity, bcrypt/PBKDF2 password hashes, role assignments, and department hierarchy.
- `sop_documents`, `sop_chunks`: Versioned policy documents, markdown/paragraph chunks, OpenAI embeddings, and provider/model metadata tags.
- `request_drafts`: Server-owned conversational drafts (`collecting`, `awaiting_evidence`, `attaching_evidence`, `submitting`, `submitted`, `closed`), bounded `recent_turns`, `clarification_attempts`, `revision` CAS counter, and `preflight` state.
- `sop_requests`, `request_history`: Submitted requests (`status`: `in_progress` / `escalated` / `resolved` / `overridden`; `decision`: `pending` / `routed` / `approved` / `rejected`), `evidence_list`, `override_log`, and transition timeline.
- `evidence`: Attachment records linked to `draft_id` and/or `request_id`, pointing to UUID-renamed files under `uploads/evidence/`.
- `audit_logs`: Append-only trail covering `draft_created`, `request_submitted`, `evidence_attached`, `evidence_omitted`, `dmn_evaluated`, `auto_approved`, `auto_rejected`, `escalated`, `manager_approved`, `manager_rejected`, `more_info_requested`, `executive_override`, `workflow_failed`, and `sop_updated`.
- `hr_incidents`: Dedicated collection for typed conversational governance alerts, segregated from standard `audit_logs` and `sop_requests`.

### Request Lifecycle State Machine
1. **Creation**: Form submissions and finalized conversational drafts insert an `in_progress` + `pending` `SOPRequest` document and cache initial state in Redis (best-effort).
2. **Graph Evaluation**: `intake` refreshes live HRMS profile/balances/attendance/team overlap and verifies MongoDB evidence existence. `retrieve_policy` queries `PolicyRetrievalAdapter` for references and diagnostics. `dmn_rule_engine` evaluates normalized fields deterministically.
3. **Branching & Persistence**:
   - **Auto-Decision**: DMN passes and confidence meets `CONFIDENCE_THRESHOLD` -> `auto_decide` sets `resolved` + `approved`.
   - **Backdate Rejection**: `start_date < today_local()` -> DMN + `escalate` preserve `resolved` + `rejected`.
   - **Human Review**: All other DMN fails, evidence-threshold sick leaves, elevated IT access, over-cap reimbursements, low confidence, or HRMS/workflow errors -> `escalate` sets `escalated` + `routed` with an SLA deadline.
4. **Concurrency & Protection Guards**: Background workflow persistence updates only where `status == "in_progress"`, preventing delayed executions from overwriting manager or executive decisions. Interrupted `submitting` drafts become recoverable on a subsequent turn after 5 minutes.

---

## Getting Started

### Prerequisites
- **Python 3.11+**
- **MongoDB** (local instance or MongoDB Atlas URI via `MONGO_URI`)
- **Redis** (optional; SOP Forge falls back automatically to `InMemoryRedis` if Redis is unavailable)
- **Node.js 18+** (optional; only needed to run `backend/tests/frontend_contract.test.js`)

### 1. Configure Environment
Copy `.env.example` to `.env` (in `backend/` or repository root depending on your working directory when launching Uvicorn) and set `MONGO_URI`, `JWT_SECRET`, and provider keys:

```bash
cp .env.example backend/.env
```

> **Important Configuration Note**: Check the [Environment Variables](#environment-variables) table below carefully. `backend/app/config.py` reads `MONGO_URI`, `OPENAI_API_KEY`, `ASSEMBLYAI_API_KEY`, and `ORGANIZATION_TIMEZONE`, which are not included in `.env.example`. Without `DEEPSEEK_API_KEY` or `OPENAI_API_KEY`, SOP Forge runs using its deterministic regex extraction fallback, templated response fallback, and `degraded_keyword` policy search.

### 2. Install Dependencies
Using the backend package manifest (matches `render.yaml`), or including dev test dependencies:

```bash
cd backend
pip install -e .
# Optional: include pytest, pytest-asyncio, pytest-cov, ruff
pip install -e ".[dev]"
```

*(Note: Ensure `uvicorn` is available; it is declared in root `requirements.txt` and `backend/pyproject.toml`.)*

### 3. Start Redis (Optional)
If running Redis via Docker Compose (do not use the legacy `postgres` service in `docker-compose.yml` for the active MongoDB runtime):

```bash
docker compose up -d redis
```

### 4. Bootstrap Initial MongoDB Data
Run the MongoDB production initializer from the **repository root** to seed 4 departments (`Engineering`, `Marketing`, `HR`, `Executive`), 4 role accounts (`EMP001`, `EMP006`, `EMP008`, `EMP009`), and 2 starter SOP documents if the `users` collection is empty:

```bash
python scripts/init_prod.py
```

*(Inspect `scripts/init_prod.py` before running in production to review or customize the seeded account credentials.)*

### 5. Run the Server
From `backend/` (FastAPI automatically serves the SPA from `frontend/` at `/` and mounts all `/api/*` routes):

```bash
cd backend
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Open `http://localhost:8000` in your browser or verify health at `http://localhost:8000/health`.

### 6. Run Tests & Migrations
Verify changes using the repository's existing test harnesses:

```bash
# Backend unit and integration regressions (uses isolated fake Mongo + mock HRMS)
cd backend
python -m unittest discover -s tests -t . -q

# Optional live-DeepSeek 30-conversation red-team suite
python -m tests.redteam_conversations --live

# Frontend JS contract & XSS-escaping tests (from repository root)
node --test backend/tests/frontend_contract.test.js

# Dry-run legacy invalid awaiting_evidence request migration (from repository root)
python scripts/migrations/migrate_legacy_evidence.py
```

---

## Environment Variables

All settings are loaded case-insensitively by `Settings` in `backend/app/config.py` via `pydantic-settings`.

| Variable Name | Requirement | Default Behavior | Description |
| :--- | :--- | :--- | :--- |
| `MONGO_URI` | Required for persistence | `mongodb://localhost:27017/sopforge` | Async Motor MongoDB connection URI |
| `REDIS_URL` | Optional | `redis://localhost:6379/0` | Redis URL; automatically falls back to `InMemoryRedis` if unreachable |
| `DEEPSEEK_API_KEY` | Optional (Recommended) | Fallback mode when unset | API key for `deepseek-chat` turn understanding and response composition |
| `OPENAI_API_KEY` | Optional (Recommended) | `degraded_keyword` mode when empty | API key for OpenAI embeddings (`https://api.openai.com/v1/embeddings`) |
| `ASSEMBLYAI_API_KEY` | Optional | Speech token endpoint returns HTTP 500 | API key for `GET /api/speech/token` realtime speech token generation |
| `JWT_SECRET` | Required in production | Built-in dev fallback string | Secret key used to sign and verify JWT Bearer tokens (override with a strong random secret) |
| `JWT_ALGORITHM` | Optional | `HS256` | JWT signing algorithm |
| `JWT_EXPIRY_MINUTES` | Optional | `480` | JWT token expiration lifetime in minutes (8 hours) |
| `ORGANIZATION_TIMEZONE` | Optional | `Asia/Karachi` | IANA timezone (`ZoneInfo`) used for organization-local date resolution and backdate checks |
| `SICK_EVIDENCE_THRESHOLD_DAYS` | Optional | `3` | Minimum working days (`>= 1`) of sick leave requiring supporting evidence |
| `CONFIDENCE_THRESHOLD` | Optional | `0.85` | Minimum confidence required for LangGraph `check_confidence` to route to `auto_decide` |
| `CATEGORY_INFERENCE_CONFIDENCE_THRESHOLD` | Optional | `0.85` | Minimum confidence (`0..1`) to accept an LLM-inferred leave category |
| `INCIDENT_CONFIDENCE_THRESHOLD` | Optional | `0.85` | Minimum confidence (`0..1`) to persist a conversational `HRIncident` |
| `CONVERSATION_HISTORY_TURNS` | Optional | `12` | Bounded number of recent turns (`4..30`) kept per draft |
| `SLA_DEFAULT_HOURS` | Optional | `2` | Escalation SLA deadline window in hours |
| `EMBEDDING_MODEL` | Optional | `text-embedding-3-small` | OpenAI embedding model name |
| `EMBEDDING_DIMENSIONS` | Optional | `1536` | Expected vector dimension configuration |

> **Legacy Variables Note**: `.env.example` lists commented `DATABASE_URL` and `DATABASE_URL_SYNC` placeholders from the older PostgreSQL setup; they are ignored by `backend/app/config.py`.

---

## Deployment

Deployment configurations verified in the repository target split or single-origin hosting:
- **Frontend (`frontend/vercel.json`)**: Hosted on Vercel (`https://sop-forge-web.vercel.app`). Rewrites `/api/(.*)` traffic to `https://sop-forge-production.up.railway.app/api/$1`.
- **Backend on Railway (`railway.toml`)**: Builds with `nixpacks` and runs `cd backend && uvicorn app.main:app --host 0.0.0.0 --port $PORT`.
- **Backend on Render (`render.yaml`)**: Python web service with `rootDir: backend`, `buildCommand: pip install -e .`, `startCommand: uvicorn app.main:app --host 0.0.0.0 --port $PORT`, provisioning `DEEPSEEK_API_KEY` (`sync: false`) and auto-generated `JWT_SECRET`.

---

## Security and Privacy

- **Strict Trust Boundaries**: Browser payloads supply only `domain`, `language`, `message`, `conversation_id`, or file bytes. Client-supplied `history` in `AssistantChatRequest` is excluded and deprecated (`exclude=True`). Neither the browser nor the LLM can assert approvals, leave balances, evidence existence, roles, or department membership.
- **Department-Scoped RBAC**:
  - `GET /api/request/{request_id}` and `/api/evidence/*` enforce owner access for employees, same-department access via `users.department_id` for managers, and organization-wide access for executives and admins.
  - `POST /api/review/{request_id}/decide` restricts managers to requests within their own `department_id`.
  - Employees never receive internal `confidence`, `evaluation_reasoning`, or `retrieved_policy_refs` on request reads (`GET /api/request/{request_id}` and `GET /api/request/my`).
- **Evidence Validation & Safe Serving**: Uploads validate extensions (`.pdf`, `.jpeg`, `.jpg`, `.png`), MIME types, 5 MB max size, and file magic-byte signatures, store files under UUID names, strip `storage_path`/`stored_filename` from API payloads, and return `X-Content-Type-Options: nosniff`.
- **XSS Output Encoding**: `App.escapeHtml` encodes untrusted employee, policy, audit, incident, override, and filename strings before HTML template insertion; notifications render via `textContent`.
- **Composition Guardrails**: `is_safe_composition` blocks LLM replies that leak internal field keys (`start_date`, `leave_type`, `yyyy-mm-dd`), expose UUIDs, contradict terminal state, omit required evidence actions, or switch languages.
- **Audit Immutability**: `audit_logs` is append-only; executive overrides create new `override_log` and `EXECUTIVE_OVERRIDE` entries rather than mutating historical records.

---

## Limitations

Documented honestly from direct code inspection and `docs/reports/SOP_FORGE_CONVERSATION_ENGINE_REFACTOR_REPORT.md`:

1. **Mock HRMS & Unconnected Biometric Adapter**: Active runtime integrations use `MockHRMSBridge` (`backend/app/integrations/hrms_mock.py`) with 9 sample employee profiles, hardcoded 2026 blackout dates, and an Engineering team-overlap fixture covering October 12-14, 2026. `zkteco_biometric.py` is a standalone mock not connected to active routes, and `missed_punch` / `overtime` DMN branches in `dmn_rule_engine.py` are not exposed in active schemas or UI forms.
2. **MongoDB + In-Process Python RAG**: Vector similarity is computed in Python over up to 10,000 chunks fetched from MongoDB rather than an indexed external vector database. Without `OPENAI_API_KEY`, or on legacy untagged vectors, retrieval drops to `degraded_keyword` scoring.
3. **No Holiday Calendar**: Working-day duration excludes Saturdays and Sundays (`weekday() < 5`), but does not subtract public holidays because no authoritative organization holiday calendar is integrated.
4. **Local File Storage & Non-Atomic Persistence**: Evidence files are written to local disk (`uploads/evidence/`) without antivirus/malware scanning, OCR, or document authenticity verification. MongoDB writes, audit inserts, and local disk writes do not form a distributed transaction, so production deployments require persistent disk volumes.
5. **Legacy Script & Config Drift**: `docker-compose.yml` (`pgvector/pgvector:pg16`), `scripts/init_db.sql`, and four legacy scripts (`scripts/clean_db.py`, `scripts/seed_users.py`, `scripts/seed_sop.py`, `scripts/generate_mock_sop.py`) still target SQLAlchemy/PostgreSQL and fail against the active Motor/MongoDB runtime.
6. **Runtime & Security Hardening Notes**:
   - `CORSMiddleware` in `backend/app/main.py` allows `["*"]` origins and `get_mongodb_client()` sets `tlsAllowInvalidCertificates=True` for local compatibility; tighten both before strict production rollouts.
   - `GET /api/audit/logs` and `GET /api/incidents` enforce `require_manager` without per-department filtering.
   - `POST /api/request/submit` runs `_run_ai_workflow` inside FastAPI `BackgroundTasks` (in-process, non-durable on sudden worker crash), and no scheduled worker automatically emits `SLA_BREACHED` audit records.
   - Navigating away or refreshing the SPA chat screen resets UI state to `DOMAIN_SELECTION` (no client draft-resume browser UI exists yet, although drafts persist in MongoDB).
   - `frontend/index.html` loads `RecordRTC` and the backend provides `/api/speech/token` for AssemblyAI, while `chat-assistant.js` uses `webkitSpeechRecognition` (Chrome/Edge only).

---

## Roadmap

The following directions are **planned** based on existing abstraction boundaries and architecture documentation:

- **Planned - Live HRMS / ERP Adapter**: Implement the abstract `HRMSBridge` interface (`backend/app/integrations/hrms_bridge.py`) against live enterprise HRMS, payroll, and attendance APIs, and add an authoritative organization holiday calendar to working-day calculations.
- **Planned - External Vector Store Adapter**: Implement a dedicated vector database backend behind `PolicyRetrievalAdapter` (`backend/app/services/policy_retrieval.py`) without altering DMN or conversation engine semantics.
- **Planned - SAML / OIDC Enterprise SSO**: Replace local JWT login (`backend/app/auth/jwt.py`) with enterprise SSO identity providers.
- **Planned - Persistent Object Storage & Verification**: Move evidence attachments from local disk (`uploads/evidence/`) to encrypted object storage with malware scanning and optional document verification.
- **Planned - Draft Restoration & Retention UI**: Surface active `collecting` and `awaiting_evidence` drafts in the SPA so employees can resume conversations across page reloads, alongside configurable draft retention policies and background SLA breach monitoring.
- **Planned - Cleanup of Legacy SQL Scripts**: Remove or migrate legacy SQLAlchemy seed scripts and align `.env.example` and `docker-compose.yml` strictly with MongoDB and Redis.

---

## Contributing

Contributions should preserve the authority boundaries documented in `docs/architecture/SOP_FORGE_CONVERSATIONAL_AI_V2.md`:
1. Never let LLM output set approvals, balances, evidence verification, or lifecycle transitions.
2. Keep form and conversational validation converged through `backend/app/services/normalization.py` and `backend/orchestration/graph.py`.
3. Escape all untrusted strings before DOM insertion and run both `python -m unittest discover -s tests -t . -q` (from `backend/`) and `node --test backend/tests/frontend_contract.test.js` (from the repository root) before submitting changes.

---

## License

No `LICENSE` file or manifest license declaration is currently included in this repository. All rights remain reserved by the author unless an explicit license is added.

---

## Author

- **Aariz Mehdi** - [https://aarizm.dev](https://aarizm.dev)
- **Live Product** - [https://sop-forge-web.vercel.app](https://sop-forge-web.vercel.app)
