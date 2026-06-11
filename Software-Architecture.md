# Software Architecture

## Purpose

This repository contains a compliance and legal-risk analysis product with two major product surfaces:

- **Legi-Bill**: California environmental bill discovery, summarization, company matching, and regulatory exposure grading.
- **Startup Risk Scanner**: static repository scanning for compliance, security, supply-chain, legal-document, and startup-readiness signals.

The current system is optimized for local/demo operation: a React frontend talks to a FastAPI backend, while scanner and legal-intelligence logic runs in-process as Python modules.

## System Context

```mermaid
flowchart LR
    User["User"] --> Frontend["React/Vite frontend"]
    Frontend --> Backend["FastAPI backend<br/>legi_bill.api"]
    Backend --> SQLite["SQLite bill database<br/>data/bills.db or LEGI_BILL_DB_PATH"]
    Backend --> Scanner["startup-risk scanner package"]
    Backend --> LegalStore["Legal intelligence JSONL store<br/>.startup-risk/legal-intelligence"]
    Backend --> LLM["LLM providers<br/>OpenAI / Anthropic / Gemini"]
    Backend --> LegiScan["LegiScan API"]
    Scanner --> GitHub["Public GitHub repositories"]
    Scanner --> OSV["OSV vulnerability API"]
    Scanner --> Registries["Package registries<br/>npm / PyPI / crates.io / RubyGems"]
    Backend --> PublicLaw["Public legal sources<br/>Federal Register, eCFR, GovInfo, etc."]
```

## High-Level Components

| Component | Location | Responsibility |
|---|---|---|
| Frontend app | `frontend/src` | Browser UI for onboarding, repo scans, issue review, benchmarks, legal insights, active recommendations, and financial compliance. |
| FastAPI backend | `legi_bill/api.py` | Main HTTP API, request validation, CORS, file extraction, LLM calls, scanner orchestration, legal-intelligence endpoints, and pipeline control. |
| Legislative data pipeline | `legi_bill/pipeline.py`, `legi_bill/scraper.py`, `legi_bill/summarizer.py`, `legi_bill/storage.py` | Fetches California bills from LegiScan, stores them in SQLite, summarizes new bills, and produces compliance questions. |
| Bill matching and grading | `app/ranking.py`, `legi_bill/grader.py`, `legi_bill/legal_intelligence.py` | Scores company text against bills and generates LLM-assisted regulatory exposure grades and savings estimates. |
| Startup scanner engine | `startup-risk/startup_risk/core`, `startup-risk/startup_risk/scanners` | Ingests a repo snapshot and runs deterministic scanners plus no-op-safe LLM agents. |
| Legal intelligence | `startup-risk/startup_risk/legal_intelligence` | Fetches/imports legal authorities, distills them into scanner guidance, stores JSONL state, and enriches scan findings with citations. |
| Compliance engine prototype | `app/compliance-engine` | Standalone PRD compliance triage engine for product/legal review guidance. |
| Feature prototype | `feature-2-prototype` | Separate React prototype for legislator search/profile workflows; not wired into the main frontend runtime. |

## Runtime Topology

Local development uses two processes:

```mermaid
flowchart TD
    Browser["Browser<br/>http://localhost:3000 or 5173"] --> Vite["Vite dev server<br/>frontend"]
    Vite -->|"proxy /api"| FastAPI["Uvicorn<br/>legi_bill.api:app<br/>port 8000"]
    FastAPI --> PythonModules["In-process Python modules<br/>legi_bill + app + startup_risk"]
```

Important local scripts:

- `run_backend.sh` starts `python -m uvicorn legi_bill.api:app --reload --port 8000`.
- `run_frontend.sh` starts the frontend and expects `/api` to proxy to `http://localhost:8000`.
- `frontend/vite.config.js` currently pins Vite to port `3000` and proxies `/api` to `8000`.
- The root `README.md` and `run_frontend.sh` mention `5173`, while the checked-in Vite config uses `3000`. Treat `3000` as the current frontend dev-server configuration unless the config is changed.

## Frontend Architecture

The main frontend is a single-page React application.

```mermaid
flowchart TD
    App["App.jsx"] --> PublicLanding["PublicLanding"]
    App --> Sidebar["Sidebar"]
    App --> HomePage["HomePage"]
    App --> RepoScanner["RepoScanner"]
    App --> IssueCodeReview["IssueCodeReview"]
    App --> Benchmark["Benchmark"]
    App --> LegalIntelligence["LegalIntelligence"]
    App --> ActiveRecommendations["ActiveRecommendations"]
    App --> FinancialCompliance["FinancialCompliance"]
```

Key frontend patterns:

- Navigation is hash/tab based in `App.jsx`; the app stores a demo session in `sessionStorage`.
- `RepoScanner.jsx` posts `POST /api/scan` with a public GitHub URL, industry, product name, and optional onboarding questionnaire.
- The frontend renders scanner results from backend finding objects: severity, confidence, evidence, legal context, recommendations, and scanner attribution.
- The frontend assumes the backend returns real errors when unavailable; scanner findings are not fabricated in the current `RepoScanner` flow.

## Backend API Architecture

`legi_bill/api.py` is the main composition root. It owns:

- FastAPI app setup and CORS.
- SQLite connection initialization via `legi_bill.storage`.
- Upload parsing for PDF, CSV, Excel, and text files.
- Legislative bill lookup, search, matching, chat, grading, and featured-grade APIs.
- Startup-risk scanner APIs.
- Legal-intelligence source, distillation, pipeline, and rule-review APIs.
- Financial compliance audit APIs.
- Nightly pipeline trigger/status APIs.

Representative endpoint groups:

| Endpoint group | Purpose |
|---|---|