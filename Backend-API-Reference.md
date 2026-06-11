# Backend API

Base URL: `http://localhost:8000`  
Interactive docs: `http://localhost:8000/docs`

The backend is a FastAPI app served from `legi_bill.api:app`. The frontend proxies `/api/*` to port `8000`.

## Common Notes

- JSON endpoints use `Content-Type: application/json`.
- Upload endpoints use `multipart/form-data`.
- File parsing supports `.pdf`, `.csv`, `.xlsx`, `.xls`, and plain text.
- LLM-backed endpoints may return `503` for missing provider configuration or `502` for provider failures.

## Endpoint Summary

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/bills` | List bills. Optional query: `session=<year>`. |
| `GET` | `/api/bills/search?q=<term>` | Search bills by title or description. |
| `GET` | `/api/bills/{bill_number}` | Get one bill with summary, metadata, history, and compliance questions. |
| `POST` | `/api/match` | Rank bills from company text or uploaded file. |
| `POST` | `/api/match/chat` | Chat-based company matching with LLM tool calls. |
| `POST` | `/api/grade` | Grade company exposure across regulatory axes. |
| `GET` | `/api/grade/featured` | List baked featured-company grades. |
| `GET` | `/api/grade/featured/{ticker}` | Get one featured grade by ticker. |
| `POST` | `/api/startup/prd/extract` | Extract readable text from a PRD upload. |
| `POST` | `/api/startup/summary` | Generate a short verdict from startup grade data. |
| `POST` | `/api/startup/custom-rules` | Generate custom startup diligence rules. |
| `POST` | `/api/startup/custom-grade` | Grade evidence against custom rules. |
| `POST` | `/api/startup/license/scan` | Run the startup-risk license scanner. |
| `POST` | `/api/compliance/audit` | Run a stage-aware IRS/tax compliance audit. |
| `POST` | `/api/scan` | Run startup-risk scanners on a public GitHub repo. |
| `POST` | `/api/legal-savings` | Estimate legal-cost savings. |
| `GET` | `/api/legal-intelligence/status` | Get legal-intelligence store status. |
| `GET` | `/api/legal-intelligence/sources` | List source queries and authorities. |
| `GET` | `/api/legal-intelligence/rules` | List distilled guidance rules. |
| `GET` | `/api/legal-intelligence/catalog` | List legal source presets. |
| `POST` | `/api/legal-intelligence/source-setup` | Add source presets for an industry. |
| `POST` | `/api/legal-intelligence/auto` | Configure, fetch, and return legal insights. |
| `POST` | `/api/legal-intelligence/fetch` | Fetch public legal authorities. |
| `POST` | `/api/legal-intelligence/bulk-import` | Import legal authorities from bulk/local data. |
| `POST` | `/api/legal-intelligence/bulk-sync` | Sync a bulk legal source or preset. |
| `POST` | `/api/legal-intelligence/distill` | Distill authorities into guidance rules. |
| `POST` | `/api/legal-intelligence/pipeline` | Run the legal-intelligence pipeline. |
| `PATCH` | `/api/legal-intelligence/rules/{rule_id}` | Update a guidance rule. |
| `POST` | `/api/pipeline/run` | Trigger the bill pipeline immediately. |
| `GET` | `/api/pipeline/status` | Get scheduler status and next run time. |

## Bills

### `GET /api/bills`

Optional query parameters:

| Name | Type | Description |
|---|---|---|
| `session` | integer | Filter by legislative session year. |

Response:

```json
[
  {
    "bill_number": "SB253",
    "title": "Climate Corporate Data Accountability Act",
    "status": "Passed",
    "session_year": 2025,
    "subjects": ["Climate Change"],
    "url": "https://...",
    "category": "environmental"
  }
]
```

### `GET /api/bills/{bill_number}`

Response:

```json
{
  "bill_number": "SB253",
  "title": "Climate Corporate Data Accountability Act",
  "description": "Bill description...",
  "status": "Passed",
  "session_year": 2025,
  "subjects": ["Climate Change"],
  "url": "https://...",
  "history": [],
  "summary": "Plain-language summary...",
  "metadata": {},
  "compliance_questions": []
}
```

## Company Matching

### `POST /api/match`

Content type: `multipart/form-data`

| Field | Type | Required | Description |
|---|---|---|---|
| `company_text` | string | no | Company description or 10-K excerpt. |
| `file` | file | no | Uploaded company document. |

Response:

```json
[
  {
    "bill_number": "SB253",
    "title": "Climate Corporate Data Accountability Act",
    "status": "Passed",
    "session_year": 2025,
    "subjects": ["Climate Change"],
    "url": "https://...",
    "score": 0.8123,
    "tier": "High"
  }
]
```

### `POST /api/match/chat`

Content type: `multipart/form-data`

| Field | Type | Required |
|---|---|---|
| `messages` | JSON-encoded array | yes |
| `file` | file | no |
| `llm_provider` | string | no |
| `llm_model` | string | no |

Response:

```json
{
  "message": "Assistant response.",
  "matches": []
}
```

## Regulatory Exposure Grading

### `POST /api/grade`

Content type: `multipart/form-data`

| Field | Type | Required |
|---|---|---|
| `company_text` | string | no |
| `company_name` | string | no |
| `file` | file | no |
| `llm_provider` | string | no |
| `llm_model` | string | no |

Response:

```json
{
  "company": "ExampleCo",
  "is_featured": false,
  "generated_at": "2026-06-10T00:00:00Z",
  "axes": {
    "emissions": { "score": 75, "evidence": [] },
    "water": { "score": 20, "evidence": [] },
    "packaging": { "score": 40, "evidence": [] },
    "labor": { "score": 10, "evidence": [] },
    "disclosure": { "score": 90, "evidence": [] }
  },
  "composite": 55,
  "grade": "C-",
  "top_bills": [],
  "no_signal": false
}
```

## Startup APIs

### `POST /api/startup/prd/extract`

Content type: `multipart/form-data`

| Field | Type | Required |
|---|---|---|
| `file` | file | yes |

Response:

```json
{
  "filename": "prd.pdf",
  "text": "Extracted text...",
  "length": 12345
}
```

### `POST /api/startup/license/scan`

Request:

```json
{
  "repo_path": "https://github.com/org/repo",
  "options": {
    "deterministic_only": false,
    "llm_provider": null,
    "llm_model": null,
    "batch_timeout_hours": 24,
    "poll_interval_seconds": 60,
    "registry_metadata": false,
    "artifact_inspection": false,
    "source_repo": false
  }
}
```

## Compliance Audit

### `POST /api/compliance/audit`

Content type: `multipart/form-data`

Common fields:

| Field | Type |
|---|---|
| `company_name` | string |
| `funding_round` | string |
| `entity_type` | string |
| `company_size` | string |
| `industry` | string |
| `operating_states` | JSON array |
| `international_presence` | `"yes"` or `"no"` |
| `document_text` | string |
| `file` | file |
| `files` | file array |
| `document_types` | JSON array |
| `llm_provider` | string |
| `llm_model` | string |

Response:

```json
{
  "overall_risk": "Low",
  "risk_score": 20,
  "summary": "Summary text.",
  "issues": [
    {
      "area": "Payroll tax",
      "irc_section": "§3402",
      "finding": "What the document shows or is missing.",
      "recommendation": "Specific next step.",
      "severity": "medium"
    }
  ],
  "notes": [],
  "stage": "Seed"
}
```

## Repository Scanner

### `POST /api/scan`

Request:

```json
{
  "repo_url": "https://github.com/org/repo",
  "industry": "tech",
  "product_name": "Example Product",
  "vuln_osv": true,
  "outdated_registry": false,
  "questionnaire": {},
  "prd_text": "Optional PRD text"
}
```

Response:

```json
{
  "repo": "org/repo",
  "findings": [],
  "summary": {},
  "timing_seconds": 12.3,
  "scanners_run": [],
  "trivy_comparison": null,
  "our_vuln_count": 0,
  "our_secret_count": 0
}
```

## Legal Intelligence

### Example Fetch Request

`POST /api/legal-intelligence/fetch`

```json
{
  "source": "federal_register",
  "query": "AI privacy enforcement",
  "topic": "privacy",
  "jurisdiction": "US",
  "industry_tags": ["tech"],
  "limit": 10,
  "save_source": true
}
```

### Example Rule Patch

`PATCH /api/legal-intelligence/rules/{rule_id}`

```json
{
  "enabled": true,
  "review_status": "approved"
}
```

Valid `review_status` values are `pending`, `approved`, and `rejected`.

## Legal Savings

### `POST /api/legal-savings`

Content type: `multipart/form-data`

| Field | Type | Required |
|---|---|---|
| `company_text` | string | no |
| `state` | string | no |
| `hourly_rate` | number | no |

Response includes:

- `industry`
- `lawyer_title`
- `hourly_rate`
- `matched_bill_count`
- `total_hours`
- `total_cost`
- `benchmark_low`
- `benchmark_high`
- `categories`

## Pipeline Admin

### `POST /api/pipeline/run`

Response:

```json
{
  "status": "triggered",
  "message": "Pipeline dispatched in background."
}
```

### `GET /api/pipeline/status`

Response:

```json
{
  "scheduler": "running",
  "next_run": "2026-06-11T02:00:00-07:00"
}
```