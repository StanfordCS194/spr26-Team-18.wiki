| `GET /api/bills`, `GET /api/bills/search`, `GET /api/bills/{bill_number}` | Bill browsing and detail retrieval. |
| `POST /api/match`, `POST /api/match/chat` | Company-to-bill matching, including tool-calling chat flow. |
| `POST /api/grade`, `GET /api/grade/featured` | Regulatory exposure grading and cached featured companies. |
| `POST /api/scan` | Public GitHub repository scan through `startup-risk`. |
| `POST /api/startup/license/scan` | Focused license scanner run. |
| `/api/legal-intelligence/*` | Legal source setup, fetch/import/sync, distillation, rule review, and status. |
| `POST /api/compliance/audit` | Stage-aware IRS/tax document audit. |
| `/api/pipeline/*` | Manual trigger and status for the bill pipeline scheduler. |

## Bill Data Pipeline

```mermaid
sequenceDiagram
    participant Scheduler as APScheduler / CLI / API
    participant Pipeline as legi_bill.pipeline
    participant LegiScan as LegiScan API
    participant DB as SQLite
    participant LLM as LLM provider

    Scheduler->>Pipeline: run_nightly_pipeline()
    Pipeline->>LegiScan: fetch environmental bills
    LegiScan-->>Pipeline: bill records and text
    Pipeline->>DB: upsert bills
    Pipeline->>DB: load bills without summaries
    Pipeline->>LLM: summarize bill + compliance questions
    LLM-->>Pipeline: summary payload
    Pipeline->>DB: upsert summary and questions
    Pipeline->>DB: clear raw bill text and vacuum
```

The bill database schema is defined in `legi_bill/storage.py`:

- `bills`: source bill metadata, subjects, status, text, category, and history.
- `summaries`: plain-language summaries, model metadata, token counts, and extra metadata.
- `compliance_questions`: business-facing questions linked to each bill.

Configuration comes from `.env` through `legi_bill/config.py`, with `LEGI_BILL_DB_PATH` overriding the default `data/bills.db`.

## Repository Scan Flow

```mermaid
sequenceDiagram
    participant UI as RepoScanner.jsx
    participant API as POST /api/scan
    participant Engine as ScanEngine
    participant Ingestor as RepositoryIngestor
    participant Scanners as Scanner registry
    participant Legal as LegalGuidanceIndex

    UI->>API: repo_url, industry, product_name, questionnaire
    API->>API: validate public GitHub HTTPS URL
    API->>Scanners: build default scanner list
    API->>Legal: load legal guidance for profile
    API->>Engine: scan(repo_url)
    Engine->>Ingestor: shallow clone and snapshot files
    Engine->>Scanners: run scanner set concurrently
    Scanners-->>Engine: Finding[]
    Engine->>Legal: enrich findings with legal context
    Engine-->>API: ScanResult
    API-->>UI: normalized findings, summary, timing, counts
```

Scanner execution details:

- `RepositoryIngestor` only reads files; scanned code is not executed.
- Remote targets are restricted to public `https://github.com/{owner}/{repo}` URLs.
- The engine runs scanners concurrently with `ThreadPoolExecutor`.
- Runtime scanner failures are logged and skipped, while programming-contract failures such as mismatched `scanner_id` raise errors.
- LLM agents are designed to return no findings when the necessary LLM configuration is absent.
- Legal guidance is applied after scanner execution, then findings are adjusted for the startup profile.

Default scanner categories include repository hygiene, dependency inventory, secrets, license risk, OSV vulnerability checks, outdated dependencies, analytics/privacy, AI governance, crypto misuse, accessibility, code compliance, auth/access control, PII flow, infrastructure misconfiguration, vulnerability exploitability, financial compliance, legal documents, CI/CD security, error disclosure, rate limiting, and custom startup-specific rules.

## Legal Intelligence Flow

```mermaid
flowchart TD
    Sources["Public API/feed or bulk legal sources"] --> Authorities["Normalized legal authorities"]
    Authorities --> Store["LegalIntelligenceStore<br/>JSONL files"]
    Store --> Distill["LLM distillation"]
    Distill --> Rules["Legal guidance rules"]
    Rules --> Review["Rule enable/review status"]
    Review --> Scan["ScanEngine legal enrichment"]
    Scan --> Findings["Findings with legal_context citations"]
```

Legal intelligence is stored outside SQLite in `.startup-risk/legal-intelligence` by default, or in `STARTUP_RISK_LEGAL_INTELLIGENCE_DIR` when configured. The backend exposes endpoints to configure source presets, fetch public authorities, import/sync bulk sources, distill rules, verify citations, and patch rule status.

## Data and State

| State | Storage | Notes |
|---|---|---|
| Bill catalog, summaries, questions | SQLite via `legi_bill/storage.py` | Default `data/bills.db`; path configurable with `LEGI_BILL_DB_PATH`. |
| Legal authorities/rules | JSONL through `LegalIntelligenceStore` | Default `.startup-risk/legal-intelligence`; path configurable. |
| Featured grades | `legi_bill/data/featured_grades.json` | Static baked cache returned by `/api/grade/featured`. |
| Frontend demo session | Browser `sessionStorage` | Stores onboarding/profile state for the current browser session. |
| Startup grader cache | Browser `localStorage` | Cleared by the demo reset path in `App.jsx`. |
| Temporary scanned repos | OS temp directories | Created by `RepositoryIngestor` for public GitHub scans. |

## External Dependencies

| Dependency | Used by | Purpose |
|---|---|---|
| LegiScan API | Bill pipeline | Source for California legislative data. |
| LLM providers | Summaries, chat, grading, legal distillation, compliance audit, scanner agents | OpenAI, Anthropic, or Gemini through the shared `startup_risk.llm` gateway. |
| GitHub public HTTPS | Startup scanner | Remote repository ingestion via shallow clone. |
| OSV | Dependency vulnerability scanner | Known vulnerability lookup for pinned dependencies. |
| Package registries | Outdated dependency and license metadata flows | npm, PyPI, crates.io, RubyGems, and related ecosystem sources. |
| Public legal sources | Legal intelligence | Federal Register, eCFR, GovInfo, Regulations.gov, agency sources, and bulk imports. |

## Security and Privacy Boundaries

- The scanner is static: it reads repository files and does not execute target code.
- `/api/scan` accepts only public GitHub HTTPS URLs matching the backend regex.
- `/api/startup/license/scan` allows local paths only when they resolve inside the workspace root.
- Uploaded files are read in-memory for text extraction; the backend does not persist uploads in the current implementation.
- CORS is restricted to local frontend origins.
- API keys are read from `.env`; they should never be committed.
- Scanner findings use cautious language and distinguish severity from confidence.

## Deployment Considerations

The current architecture is most suitable for local demos and single-process development. Before production deployment, split or harden these areas:

- Move long-running scanner and legal-distillation jobs out of the request path into a worker queue.
- Add authentication and authorization before exposing scan history, legal-intelligence mutation endpoints, or pipeline triggers.
- Persist scan jobs/results in a database instead of only returning synchronous responses.
- Add request size limits, rate limits, and timeouts for uploads, GitHub clones, LLM calls, legal-source fetches, and registry lookups.
- Normalize frontend ports and docs: scripts mention `5173`, while `frontend/vite.config.js` pins `3000`.
- Separate admin endpoints from user-facing endpoints.
- Add structured logging and trace IDs across frontend requests, FastAPI handlers, scanners, and LLM calls.
- Consider a production database for bill data and legal-intelligence state if multiple backend instances are expected.

## Known Architectural Risks

- **Large composition root**: `legi_bill/api.py` contains many independent domains. Extracting routers by domain would reduce coupling and make testing easier.
- **Synchronous scans**: repository scans can involve cloning, registry calls, OSV calls, LLM agents, and legal enrichment inside one HTTP request.
- **Mixed product surfaces**: Legi-Bill, startup scanning, financial compliance, and legal intelligence share a backend process but have different operational needs.
- **Port drift**: frontend documentation and scripts are not fully aligned with Vite configuration.
- **In-process scheduler**: APScheduler runs inside the FastAPI process; multiple deployed backend instances could run duplicate nightly jobs.
- **Dynamic import path coupling**: `legi_bill` adds `startup-risk` to `sys.path` at runtime, which works locally but should be packaged more cleanly for deployment.

## Suggested Modularization Path

1. Split `legi_bill/api.py` into FastAPI routers: `bills`, `matching`, `startup_scans`, `legal_intelligence`, `compliance`, and `pipeline_admin`.
2. Introduce explicit service classes for bill matching, scanning, legal intelligence, and compliance audit orchestration.
3. Package `startup-risk` as an installable dependency instead of mutating `sys.path`.
4. Add a job table and worker process for scans, legal distillation, and nightly bill refresh.
5. Create a shared API schema layer for frontend/backend contracts, especially scan findings and legal context.
6. Decide whether `feature-2-prototype` remains a separate prototype or gets merged into the main frontend navigation.