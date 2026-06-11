# Compliance Architecture

## Purpose

This document describes the compliance architecture in this repository: the frontend surfaces, backend endpoints, scanner engine, legal-intelligence layer, financial audit flow, PRD compliance engine, data model, and persisted state.

The compliance system has four main capabilities:

- **Repository compliance scanning**: static analysis of public GitHub repositories for privacy, security, supply-chain, legal-document, and startup-readiness signals.
- **Legal intelligence**: ingestion and distillation of public legal sources into citation-backed guidance attached to findings.
- **Financial compliance audit**: review of startup tax and finance documents against stage-specific IRS/tax expectations.
- **Product/PRD compliance triage**: rule-based product compliance review from PRD text.

# Key Challenges or Issues
- One of the challenges of working with LLMs is that they may hallucinate. This poses a great risk to our product, as we want our findings to be real and evidence based. To achieve this, we have a legal intelligence pipeline which provides context to our agents/scanners, so that their findings are based in truth.

- The judges at the software fair helped us realize that one challenge to be aware of with our product is that source code is some of a company's most valuable assets. A future improvement that could be made to our product is working on a pipeline to scan a company's code in a secure way.

## System Context

```mermaid
flowchart LR
    User["Founder / operator"] --> Frontend["React compliance UI"]
    Frontend --> API["FastAPI API<br/>legi_bill.api"]

    API --> RepoScan["Repository scanner<br/>startup-risk"]
    API --> LegalIntel["Legal intelligence<br/>startup_risk.legal_intelligence"]
    API --> FinanceAudit["Financial compliance audit<br/>/api/compliance/audit"]
    API --> PRDEngine["PRD compliance engine<br/>app/compliance-engine"]

    RepoScan --> GitHub["Public GitHub repo"]
    RepoScan --> OSV["OSV vulnerability data"]
    RepoScan --> Registries["Package registries"]
    LegalIntel --> PublicLaw["Public legal sources<br/>Federal Register, eCFR, GovInfo, agencies"]
    API --> LLM["LLM provider<br/>OpenAI / Anthropic / Gemini"]

    LegalIntel --> LegalStore["Legal JSONL store<br/>.startup-risk/legal-intelligence"]
    RepoScan --> Findings["Repository findings"]
    FinanceAudit --> AuditResult["Tax/finance audit result"]
    PRDEngine --> ProductReport["Product compliance report"]
```

## Compliance Surfaces

| Surface | Frontend | Backend endpoint/module | Main inputs | Main output |
|---|---|---|---|---|
| Repository scan | `frontend/src/components/RepoScanner.jsx` | `POST /api/scan`, `startup-risk/startup_risk/core/engine.py` | GitHub URL, industry, product name, questionnaire | Findings with severity, confidence, evidence, recommendation, and optional legal context |
| Issue review | `frontend/src/components/IssueCodeReview.jsx` | Frontend state from latest scan | Scan findings | File-oriented finding review |
| Legal insights | `frontend/src/components/LegalIntelligence.jsx` | `/api/legal-intelligence/*` | Company profile, industry, source presets, legal sources | Insights, legal rules, citations, source counts, savings estimate |
| Financial compliance | `frontend/src/components/FinancialCompliance.jsx` | `POST /api/compliance/audit` | Funding stage, entity type, states, international status, uploaded finance/tax documents | Risk score, issues, notes, summary |
| Active recommendations | `frontend/src/components/ActiveRecommendations.jsx` | Frontend aggregation | Latest scan and startup recommendations | Prioritized remediation items |
| PRD compliance prototype | `app/compliance-engine` | CLI / programmatic engine | PRD PDF, TXT, Markdown, or DOCX | Product compliance report |

## Backend Composition

`legi_bill/api.py` is the compliance API composition root. It connects upload extraction, LLM access, repository scanning, legal intelligence, financial audit, and savings calculation.

```mermaid
flowchart TD
    API["legi_bill.api"] --> Extract["Upload extraction<br/>PDF / CSV / XLSX / text"]
    API --> LLMGateway["LLM gateway<br/>legi_bill.llm -> startup_risk.llm"]
    API --> ScanEngine["ScanEngine"]
    API --> LegalStore["LegalIntelligenceStore"]
    API --> TaxAudit["Financial audit prompt builder"]
    API --> Savings["Legal savings calculator"]

    ScanEngine --> Ingestor["RepositoryIngestor"]
    ScanEngine --> Registry["default_scanners()"]
    ScanEngine --> Enrichment["Legal guidance enrichment"]
```

Endpoint groups in `legi_bill/api.py`:

| Endpoint group | Function |
|---|---|
| `POST /api/scan` | Runs the startup-risk scanner pack on a public GitHub repository. |
| `POST /api/startup/license/scan` | Runs the license scanner on a local workspace path or GitHub target. |
| `/api/legal-intelligence/*` | Manages legal source setup, fetch/import/sync, distillation, rules, and status. |
| `POST /api/compliance/audit` | Runs the financial compliance audit over uploaded documents and company profile fields. |
| `POST /api/startup/custom-rules` | Generates startup-specific compliance rules from questionnaire, PRD, and repo summary input. |
| `POST /api/startup/custom-grade` | Grades available evidence against generated custom rules. |
| `POST /api/startup/prd/extract` | Extracts text from uploaded PRD files. |
| `POST /api/startup/summary` | Produces a short summary over deterministic startup-health grading output. |

## Repository Compliance Scan Flow

```mermaid
sequenceDiagram
    participant UI as RepoScanner.jsx
    participant API as POST /api/scan
    participant Engine as ScanEngine
    participant Ingestor as RepositoryIngestor
    participant Inventory as RepoInventoryScanner
    participant Scanners as Compliance scanners
    participant Legal as LegalGuidanceIndex

    UI->>API: repo_url, industry, product_name, questionnaire
    API->>API: validate public GitHub HTTPS URL
    API->>Scanners: create default scanner list
    API->>Legal: load legal guidance for profile
    API->>Engine: scan(repo_url)
    Engine->>Ingestor: shallow clone and snapshot files
    Engine->>Inventory: derive repository inventory
    Engine->>Scanners: run scanners concurrently
    Scanners-->>Engine: Finding[]
    Engine->>Legal: enrich findings with legal context
    Engine->>Engine: adjust findings for profile
    Engine-->>API: ScanResult
    API-->>UI: normalized findings, summary, timing, counts
```

Implementation modules:

- `startup-risk/startup_risk/ingest/repository.py`: creates static repository snapshots from local directories or public GitHub HTTPS URLs.
- `startup-risk/startup_risk/core/engine.py`: coordinates repository ingestion, inventory scanning, concurrent scanner execution, legal enrichment, and profile adjustment.
- `startup-risk/startup_risk/core/models.py`: defines `RepositorySnapshot`, `RepositoryInventory`, `Finding`, `FindingEvidence`, `LegalFindingContext`, `ScanResult`, severity, and confidence.
- `startup-risk/startup_risk/scanners/registry.py`: builds the default scanner list.
- `legi_bill/api.py`: validates the API request, invokes `ScanEngine`, and normalizes results for the frontend.

## Scanner Layers

| Layer | Examples | Function |
|---|---|---|
| Static deterministic scanners | `StaticHygieneScanner`, `SecretScanner`, `DependencyRiskScanner`, `DependencyVulnScanner`, `OutdatedDepsScanner`, `LicenseRiskScanner` | Analyze files, manifests, OSV data, registry metadata, and explicit patterns. |
| Compliance-domain scanners | `AnalyticsPrivacyScanner`, `AIGovernanceScanner`, `FinancialComplianceScanner`, `LegalDocScanner`, `CICDSecurityScanner`, `ErrorDisclosureScanner`, `RateLimitScanner`, `AccessibilityScanner`, `CryptoMisuseScanner` | Detect domain-specific compliance signals. |
| LLM reasoning agents | `CodeComplianceScanner`, `AuthAccessControlAgent`, `PIIDataFlowAgent`, `InfraMisconfigAgent`, `VulnExploitabilityAgent`, `CustomScanner` | Analyze judgment-heavy code paths and profile-specific custom rules. |

Each scanner returns `Finding` objects with:

- `id`
- `title`
- `description`
- `category`
- `severity`
- `confidence`
- `evidence`
- `legal_context`
- `recommendation`
- `scanner_id`
- `scanner_version`

## Legal Intelligence Architecture

Legal intelligence stores source records, distills them into rules, and attaches matching legal context to scanner findings.

```mermaid
flowchart TD
    Presets["Industry source presets"] --> Sources["Saved source queries"]
    PublicFetch["Public legal fetch"] --> Authorities["LegalAuthority records"]
    BulkImport["Bulk import/sync"] --> Authorities
    Authorities --> Store["LegalIntelligenceStore<br/>JSONL"]
    Store --> Distill["LLM distillation"]
    Distill --> Rules["Legal guidance rules"]
    Rules --> Review["enabled + review_status"]
    Review --> Index["LegalGuidanceIndex"]
    Index --> ScanEngine["ScanEngine"]
    ScanEngine --> Findings["Findings with legal_context"]
```

Primary modules under `startup-risk/startup_risk/legal_intelligence`:

- `store.py`: JSONL persistence for source queries, authorities, and distilled rules.
- `public_sources.py`: public legal API/feed fetchers.
- `bulk_sources.py` and `bulk_sync.py`: bulk legal data import and sync.
- `distill.py`: LLM-backed distillation from authorities into scanner guidance rules.
- `citations.py`: citation verification.
- `enrich.py`: legal-context enrichment for findings.
- `source_catalog.py`: built-in public and bulk source presets.

Backend endpoints:

| Endpoint | Function |
|---|---|
| `GET /api/legal-intelligence/status` | Returns legal store status and counts. |
| `GET /api/legal-intelligence/sources` | Returns saved source queries and stored authorities. |
| `GET /api/legal-intelligence/rules` | Returns distilled legal guidance rules. |
| `GET /api/legal-intelligence/catalog` | Returns built-in source presets. |
| `POST /api/legal-intelligence/source-setup` | Saves industry-relevant source presets. |
| `POST /api/legal-intelligence/auto` | Configures sources, fetches a small authority set when needed, and returns insights and savings. |
| `POST /api/legal-intelligence/fetch` | Fetches authorities from a public source. |
| `POST /api/legal-intelligence/bulk-import` | Imports authorities from a local or remote bulk source. |
| `POST /api/legal-intelligence/bulk-sync` | Discovers and syncs bulk legal datasets. |
| `POST /api/legal-intelligence/distill` | Distills stored authorities into legal guidance rules. |
| `POST /api/legal-intelligence/pipeline` | Runs legal refresh, distillation, and citation verification. |
| `PATCH /api/legal-intelligence/rules/{rule_id}` | Updates rule enabled/review status. |

## Financial Compliance Audit Flow

The financial compliance surface evaluates startup tax and finance documents against company stage and profile.

```mermaid
sequenceDiagram
    participant UI as FinancialCompliance.jsx
    participant API as POST /api/compliance/audit
    participant Extract as _extract_text()
    participant Prompt as Compliance prompt builder
    participant LLM as LLM provider

    UI->>API: company profile + files + document types
    API->>Extract: parse PDF/CSV/XLSX/text
    Extract-->>API: document text
    API->>Prompt: stage, entity, size, industry, states, international presence
    Prompt-->>API: filtered compliance requirements + document excerpts
    API->>LLM: JSON audit request
    LLM-->>API: risk score, issues, notes, summary
    API-->>UI: normalized audit result
```

Frontend document context in `FinancialCompliance.jsx` includes stage-gated document categories such as:

- stock purchase agreements,
- SAFE and convertible note agreements,
- contractor invoices,
- cap tables,
- payroll records,
- payroll tax deposit records,
- state payroll registrations,
- 409A valuation reports,
- IRC Section 174 amortization schedules,
- option grants,
- equity incentive plans,
- severance agreements,
- ESPP records,
- revenue records,
- NOL schedules,
- R&D expense records,
- change-of-control agreements,
- intercompany agreements,
- foreign bank statements,
- executive compensation agreements,
- revenue recognition schedules,
- debt agreements.

Backend audit inputs include:

- `company_name`
- `funding_round`
- `entity_type`
- `company_size`
- `industry`
- `operating_states`
- `international_presence`
- uploaded `file` / `files`
- `document_types`
- optional `document_text`
- optional LLM provider/model fields

The backend parses uploads with `_extract_text()`, builds a stage-aware compliance prompt, calls the configured LLM provider, parses JSON, and returns normalized audit fields.

## Product/PRD Compliance Engine

`app/compliance-engine` is a deterministic PRD compliance engine.

```mermaid
flowchart LR
    PRD["PRD document"] --> Extractor["extractor.py / document.py"]
    Extractor --> Engine["engine.py"]
    Rules["rules.py"] --> Engine
    Engine --> Models["models.py"]
    Models --> Report["report.py"]
    Report --> Output["Markdown report"]
```

Module roles:

- `document.py`: document loading.
- `extractor.py`: factual signal extraction from PRD text.
- `rules.py`: compliance rule catalog.
- `engine.py`: rule evaluation.
- `models.py`: report and finding models.
- `report.py`: Markdown rendering.
- `cli.py`: command-line entry point.

Current rule areas:

- COPPA and children's privacy,
- teen/minor privacy and safety,
- age verification and age assurance,
- HIPAA,
- FTC health privacy and security,
- state consumer privacy,
- biometric privacy,
- FERPA and education privacy,
- marketing and messaging consent.

## Shared Compliance Data Model

The repository scanner uses the model definitions in `startup-risk/startup_risk/core/models.py`.

```mermaid
classDiagram
    class ScanResult {
      source
      scanned_at
      inventory
      findings
      summary
    }
    class Finding {
      id
      title
      description
      category
      severity
      confidence
      evidence
      legal_context
      recommendation
      scanner_id
      scanner_version
    }
    class FindingEvidence {
      location
      description
      excerpt
    }
    class LegalFindingContext {
      rule_id
      legal_basis
      why_it_matters
      citations
      confidence
      source_interpretation
    }
    ScanResult --> Finding
    Finding --> FindingEvidence
    Finding --> LegalFindingContext
```

Related output shapes:

- Financial audit results return `overall_risk`, `risk_score`, `summary`, `issues`, `notes`, and `stage`.
- PRD compliance reports use the models in `app/compliance-engine/models.py`.
- Legal intelligence rules and citations are serialized from `startup-risk/startup_risk/legal_intelligence` models.

## State and Persistence

| State | Storage | Used by |
|---|---|---|
| Legal authorities, source queries, rules | `.startup-risk/legal-intelligence` JSONL store or `STARTUP_RISK_LEGAL_INTELLIGENCE_DIR` | Legal insights and scanner legal-context enrichment |
| Repository snapshots | Temporary directories | Repository scanner |
| Scan results | Frontend state | Scanner results and issue review |
| Financial audit uploads | In-memory request parsing | Financial compliance audit |
| Browser demo profile | `sessionStorage` | Onboarding, repo scan profile, legal insights |
| Startup recommendations | `localStorage` | Active recommendations dashboard |
| Bill database | SQLite via `LEGI_BILL_DB_PATH` or `data/bills.db` | Adjacent bill matching, grading, and savings features |

## Trust Boundaries and Controls

- `/api/scan` accepts public GitHub HTTPS repository URLs.
- `RepositoryIngestor` reads repository files as data and does not execute target code.
- Local path license scans resolve paths inside the workspace root.
- Uploaded financial and PRD documents are parsed in request memory.
- Legal context on scanner findings is represented separately from repository evidence.
- Scanner findings carry separate `severity` and `confidence` fields.
- CORS is configured for local frontend origins.
- API keys are loaded from environment variables through `.env` handling.
