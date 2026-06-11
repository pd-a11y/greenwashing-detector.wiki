# System Architecture

## Overview

This document describes how GreenCheck is structured, how its components interact, and why key technical decisions were made. The system is split into two services — a web-service handling the API and frontend, and an analysis-service responsible for scraping and AI processing — allowing the team to develop and deploy each independently while keeping overall complexity manageable for a small team.

The system follows a **modular dual-service architecture**. Two services communicate internally over HTTP and are deployed independently on Railway, presenting a microservice-like structure externally.

---

## System Context (C4 Level 1)

Three user roles interact with GreenCheck. Three external systems supply the data that makes analysis possible.

```
┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
│   ESG Investor  │   │   Journalist    │   │   Regulator     │
│ Evaluates claim │   │ Fact-checks     │   │ Surfaces        │
│ credibility     │   │ with evidence   │   │ violations      │
└────────┬────────┘   └────────┬────────┘   └────────┬────────┘
         │                     │                     │
         └─────────────────────┼─────────────────────┘
                               │
                    ┌──────────▼──────────┐
                    │      GreenCheck     │
                    │  [Software System]  │
                    │                     │
                    │ AI-powered ESG      │
                    │ fact-checking       │
                    │ engine              │
                    └──┬──────┬──────┬───┘
                       │      │      │
             ┌─────────┘  ┌───┘  ┌───┘
             ▼            ▼      ▼
     ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
     │ Google       │  │ Groq         │  │ Serper API   │
     │ Gemini API   │  │ Llama 3.3    │  │ + Guardian   │
     │ ① Primary AI │  │ ② Backup AI  │  │ News+Search  │
     │ [External]   │  │ [External]   │  │ [External]   │
     └──────────────┘  └──────────────┘  └──────────────┘
                    │
                    ▼
             ┌──────────────┐
             │   Supabase   │
             │ PostgreSQL   │
             │ [External]   │
             └──────────────┘
```

Arrows: solid = active relationship · dashed = fallback / planned

---

## Service Structure

```
┌─────────────────────────────────────────────────────┐
│                    User Browser                      │
└─────────────────────┬───────────────────────────────┘
                      │ HTTPS
┌─────────────────────▼───────────────────────────────┐
│               Frontend · :5173 · Vercel              │
│            React + Vite · custom CSS                 │
└─────────────────────┬───────────────────────────────┘
                      │ API calls
┌─────────────────────▼───────────────────────────────┐
│           web-service · :8000 · Railway              │
│                                                      │
│  Routes                DB Module        PDF          │
│  /api/analyze          supabase.py      Generator    │
│  /api/report/:id     + local cache      WeasyPrint   │
│  /api/history          fallback                      │
└─────────────────────┬───────────────────────────────┘
                      │ HTTP (internal)
┌─────────────────────▼───────────────────────────────┐
│         analysis-service · :8001 · Railway           │
│                                                      │
│  Scraper          Enricher            Analyzer       │
│  Serper API →     Serper News +       5-dim scoring  │
│  Playwright       Guardian → evidence TCFD·GRI·EU GCD│
└──────┬────────────────────┬───────────┬─────────────┘
       │                    │           │
       ▼                    ▼           ▼
  ┌──────────┐    ┌──────────────┐  ┌──────────────────────┐
  │ Supabase │    │ Serper News  │  │ ① Gemini 2.5 chain   │
  │ + local  │    │ + Guardian   │  │ ② Groq Llama chain   │
  │ cache +  │    │   API        │  │ ③ Claude (optional)  │
  │ relay    │    │              │  │ ④ cache → mock       │
  └──────────┘    └──────────────┘  └──────────────────────┘
```

---

## Service Responsibilities

### web-service

| Module | Technology | Responsibility |
|--------|-----------|----------------|
| Frontend | React + Vite + custom CSS | User interface, polling report status, rendering results |
| API Layer | FastAPI | Receives frontend requests, writes to database, calls analysis-service |
| PDF Generation | WeasyPrint | Renders reports as downloadable PDFs |
| Database | Supabase Python SDK | Reads and writes analysis_jobs, analysis_flags, cached_companies |

### analysis-service

| Module | Technology | Responsibility |
|--------|-----------|----------------|
| scraper.py | Playwright + Serper API | Finds ESG URL via Serper search, then Playwright fetches content |
| enricher.py | Serper News + Guardian | Queries ESG news; produces structured evidence objects (max 5) |
| analyzer.py | Anthropic SDK + Google Generative AI | Cross-references content against rubric; returns scored JSON |

---

## Full Request Flow

```
1. User enters a company name and clicks Analyse

2. Frontend → POST /api/analyze { company_name: "Shell" }

3. web-service:
   a. Checks local_cache.json and Supabase for cached result
   b. Cache hit → return result immediately (skip steps 4–5)
   c. Cache miss → generate job_id, write status: "processing" to DB
   d. Trigger analysis-service asynchronously
   e. Return { job_id, status: "processing" }

4. Frontend polls GET /api/report/{job_id} every 3 seconds

5. analysis-service executes in sequence:
   a. scraper.py   → Serper finds the ESG URL, Playwright scrapes it
                      → Blocked + rich snippets (≥200 chars): assembles a
                        snippet digest, marks fail_reason =
                        scraping_snippet_fallback, pipeline CONTINUES
                        (degraded source; honest banner on the report)
                      → Hard fail: marks fail_reason as scraping_blocked
                        or scraping_not_found; triggers FR-04 fallback
   b. enricher.py  → Fetches Serper News (+ Guardian top-up) evidence
                      (real articles for the searched company; max 5 items)
   c. analyzer.py  → Calls Gemini 2.5 Flash-Lite (primary, free tier)
                    → Falls back to Gemini Flash / Pro if quota exceeded
                    → Falls back to Groq Llama 3.3 (independent provider)
                    → Falls back to Claude Sonnet (optional paid)
                    → Falls back to local_cache.json if all AIs fail
                    → Falls back to generic mock as last resort
   d. Composes per-evidence weight components (reliability · recency ·
      relevance) and the final clamped weight  (wiki 10)
   e. Writes result to the in-memory relay FIRST, then to analysis_jobs
      and analysis_flags; updates status: "completed"

6. Frontend receives status: "completed" → Renders report page
   (If the Supabase write never landed, the web-service falls back to
    the analysis-service relay — GET /result/{job_id} — so the report
    still reaches the user. NFR-09.)

7. User clicks Download → GET /api/report/{job_id}/pdf
```

---

## AI Fallback Chain

```
① Gemini 2.5 Flash-Lite   (primary   — 1,000 req/day free)
    ↓ Quota / Failure
② Gemini 2.5 Flash        (backup-1  —   250 req/day free)
    ↓ Quota / Failure
③ Gemini 2.5 Pro          (backup-2  —   100 req/day free)
    ↓ All Google models fail
④ Groq Llama 3.3 70B      (backup-3  — 1,000 req/day free, independent)
    ↓ Quota / Failure
⑤ Groq Llama 3.1 8B       (backup-4  — lighter Groq model)
    ↓ Failure
⑥ Claude Sonnet           (optional paid fallback)
    ↓ Unavailable
⑦ local_cache.json        (pre-computed: Shell, H&M, Patagonia, Tesla, BP)
    ↓ Company not in cache
⑧ Generic mock result     (USE_MOCK path — absolute last resort)
```

Each layer is transparent to the user. The UI continues normally regardless of which layer served the result.

---

## Project Directory Structure

```
greenwashing-detector/
│
├── frontend/                    # web-service frontend
│   └── src/
│       ├── App.jsx              # Main shell and routing
│       ├── screens/
│       │   ├── AnalysisScreen.jsx   # Live pipeline + manual fallback UI
│       │   └── ReportScreen.jsx     # Credibility report + Evidence Drawer
│       ├── components/
│       │   ├── SharedComponents.jsx # Score dial, dimension bars, flag cards, evidence rows
│       │   ├── TweaksPanel.jsx      # Runtime design customisation panel
│       │   └── Interactions.jsx     # Command palette, toasts, notifications, settings
│       ├── pages/               # Thin re-export stubs (legacy; to be removed)
│       │   ├── Home.jsx
│       │   ├── Loading.jsx
│       │   ├── Report.jsx
│       │   └── Fallback.jsx
│       ├── data.js              # Petrovera Global demo portfolio (not used in search results)
│       ├── toast.js             # Lightweight pub/sub toast system
│       └── index.css            # Design tokens and global styles (custom CSS; no Tailwind)
│
├── backend/                     # web-service backend · :8000
│   ├── main.py                  # FastAPI entry point + CORS
│   ├── routes/
│   │   └── analyze.py           # /api/analyze, /api/report/:id, /api/history
│   ├── db/
│   │   └── supabase.py          # DB operations with local cache fallback (NFR-09)
│   └── pdf/
│       └── generator.py         # WeasyPrint PDF generation
│
├── analysis/                    # analysis-service · :8001
│   ├── main.py                  # FastAPI entry point + async job processor
│   ├── scraper.py               # Playwright ESG page scraper
│   ├── enricher.py              # Serper News + Guardian evidence assembly
│   ├── analyzer.py              # AI scoring engine (Claude → Gemini → cache → mock)
│   └── local_cache.json         # Pre-computed results: Shell, H&M, Patagonia, Tesla, BP
│
├── database/
│   ├── schema.sql               # Supabase table definitions (canonical)
│   └── migration.sql            # v2 migration (add dimension_scores, severity columns)
│
├── docs/
│   ├── greencheck-c4-context.drawio   # C4 Level 1 context diagram
│   ├── greencheck-structure.drawio    # Service structure diagram
│   └── greencheck-sequence.drawio     # Request flow sequence diagram
│
├── .env.example
├── requirements.txt
└── README.md
```

---

## Tech Stack Summary

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Frontend | React + Vite | Mature ecosystem, fast HMR, ideal for rapid development |
| Styling | Custom CSS (design tokens) | Full control over design system; no Tailwind dependency |
| Backend | FastAPI (Python) | Same language as scraper and AI SDKs; strong async support |
| Database | Supabase (PostgreSQL) | Zero-config, built-in REST API, free tier sufficient |
| Scraper | Playwright | Supports JS rendering, bypasses basic anti-bot measures |
| Primary AI | Gemini 2.5 Flash-Lite | 1,000 req/day free, fast, sufficient quality for scoring |
| Backup AI | Groq Llama 3.3 / Claude Sonnet | Independent provider + optional paid; zero shared failure mode |
| PDF Generation | WeasyPrint | Native Python, no additional service required |
| Frontend Deploy | Vercel | Free, automatic CI/CD, instant domain |
| Backend Deploy | Railway | Free tier, Python support, simple deployment |

---

## Key Design Decisions

### Why two separate services?

Analysis jobs take 30–60 seconds. A synchronous API would time out. Separating concerns allows the web-service to return a job ID immediately while the analysis-service processes independently. Each service can be scaled, restarted, or replaced without affecting the other. This is an intentional architectural decision for long-term maintainability.

### Why keyword-based company resolution?

A formal entity API (OpenCorporates, Refinitiv) requires registration, has rate limits, and adds a dependency that could fail during a live showcase. Keyword-based Google search is sufficient for the five demo companies and recovers gracefully via manual input if it fails. Formal entity resolution is the first roadmap engineering priority.

### Why custom scoring rubric?

Predictable, explainable, and auditable output. Aligning each dimension to a recognised standard (TCFD, GRI, EU Taxonomy) means that when a stakeholder asks "why did Shell score 78?", the answer is specific and traceable. Free-form AI scoring cannot be audited this way.

### Why Method B (backend-assembled evidence)?

AI-generated citations risk hallucination. Backend-assembled evidence from Serper News and the Guardian API returns real articles with real URLs that can be opened and verified. This is critical for a fact-checking product where source credibility is the core value proposition.
