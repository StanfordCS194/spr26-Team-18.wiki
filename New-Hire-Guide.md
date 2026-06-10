# New Hire Guide

Welcome to the Legi-Bill / Startup Risk project. This guide is for engineers joining the team.

## What We Are Building

Legi-Bill started as a legislative analysis tool and has expanded into a founder-facing compliance scanner.

The current demo lets a user:

1. Land on a public website.
2. Sign in or complete a short company/repo onboarding flow.
3. Scan a public GitHub repository.
4. Review compliance, security, license, legal, and financial risk findings.
5. Open a GitHub-style file review with line-level comments.
6. View automatic legal intelligence and legal cost-savings estimates.
7. Use recommendations as a post-scan worklist.

Findings should always be framed as risk signals or review triggers, not legal conclusions.

## Repository Map

| Path | Purpose |
|---|---|
| `frontend/` | Main React + Vite + Tailwind demo app. Runs on port `3000`. |
| `frontend/src/components/PublicLanding.jsx` | Landing page and signup wizard. |
| `frontend/src/components/RepoScanner.jsx` | Repo scanner form, progress, and results UI. |
| `frontend/src/components/IssueCodeReview.jsx` | GitHub-style code review with inline issue comments. |
| `frontend/src/components/LegalIntelligence.jsx` | Automatic legal insights and savings panel. |
| `frontend/src/components/HomePage.jsx` | Authenticated dashboard. |
| `frontend/src/components/ActiveRecommendations.jsx` | Post-scan recommendations. |
| `legi_bill/api.py` | Main FastAPI backend, including `/api/scan` and legal intelligence routes. |
| `startup-risk/` | Scanner engine, CLI, scanner implementations, legal intelligence pipeline, and tests. |
| `startup-risk/startup_risk/llm/` | Shared LLM provider gateway. |
| `.startup-risk/legal-intelligence/` | Local legal-intelligence JSONL cache. |

Use `frontend/` for the current demo. `frontend-b/` is older exploratory UI work unless a task explicitly references it.

## Local Setup

### Python

```bash
conda activate cs194
pip install -r requirements.txt
pip install -e startup-risk
```

If you are not using conda:

```bash
pip install -r requirements.txt
pip install -e startup-risk
```

### Frontend

```bash
cd frontend
npm install
```

Use `npm ci` when you want an exact lockfile install.

## Environment Variables

Create a local `.env`:

```bash
cp .env.example .env
```

Common variables:

| Variable | Notes |
|---|---|
| `LEGISCAN_API_KEY` | Needed for LegiScan bill scraping. |
| `OPENAI_API_KEY` | Recommended for the full scanner demo. |
| `ANTHROPIC_API_KEY` | Alternative LLM provider. |
| `GEMINI_API_KEY` | Alternative LLM provider. |
| `LLM_PROVIDER` | Optional override: `openai`, `anthropic`, or `gemini`. |
| `LLM_MODEL` | Optional model override. |
| `STARTUP_RISK_LEGAL_INTELLIGENCE_DIR` | Optional legal-intelligence store override. |

## Run the Demo App

Run backend and frontend in separate terminals.

### Backend

```bash
python -m uvicorn legi_bill.api:app --reload --host 127.0.0.1 --port 8000
```

API docs:

```text
http://127.0.0.1:8000/docs
```
