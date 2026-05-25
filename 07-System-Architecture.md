# System Architecture

## Overview

This document describes how the Greenwashing Detector is structured, how its components interact, and why key technical decisions were made. The system is split into two services — a web-service handling the API and frontend, and an analysis-service responsible for scraping and AI processing — allowing the team to develop and deploy each independently while keeping overall complexity manageable within a hackathon timeline.

## Overview

The system follows a **modular dual-service architecture**. Two services communicate internally over HTTP and are deployed on the same machine, presenting a microservice-like structure externally.

```
┌─────────────────────────────────────────────────────┐
│                    User Browser                      │
└─────────────────────┬───────────────────────────────┘
                      │ HTTPS
┌─────────────────────▼───────────────────────────────┐
│                  web-service                         │
│                                                      │
│   React (Vite)              FastAPI                  │
│   ├── Home page             ├── POST /api/analyze    │
│   ├── Loading page          ├── GET  /api/report/:id │
│   ├── Report page           ├── GET  /api/report/:id/pdf
│   └── Fallback page         └── GET  /api/history    │
│                                   │                  │
└───────────────────────────────────┼──────────────────┘
                                    │ HTTP (internal)
┌───────────────────────────────────▼──────────────────┐
│                 analysis-service                      │
│                                                      │
│   ├── scraper.py      Scrapes company ESG pages/PDFs │
│   ├── enricher.py     Queries NewsAPI + CDP data     │
│   └── analyzer.py     Calls AI API, returns scores   │
│                                                      │
└──────────────────────────────────────────────────────┘
                      │
        ┌─────────────┼──────────────┐
        ▼             ▼              ▼
   Supabase       Claude API     Gemini API
  (PostgreSQL)    (Primary)      (Fallback)
```

---

## Service Responsibilities

### web-service

| Module | Technology | Responsibility |
|--------|-----------|----------------|
| Frontend | React + Vite + TailwindCSS | User interface, polling report status, rendering results |
| API Layer | FastAPI | Receives frontend requests, writes to database, calls analysis-service |
| PDF Generation | WeasyPrint | Renders reports as downloadable PDFs |
| Database | Supabase Python SDK | Reads and writes analysis_jobs, analysis_flags, cached_companies |

### analysis-service

| Module | Technology | Responsibility |
|--------|-----------|----------------|
| scraper.py | Playwright | Scrapes target company's ESG web pages |
| enricher.py | NewsAPI + CDP CSV | Queries related news and public emissions data |
| analyzer.py | Anthropic SDK + Google Generative AI | Cross-references content, generates scores and risk flags |

---

## Full Request Flow

```
1. User enters a company name and clicks Analyse

2. Frontend → POST /api/analyze { company_name: "Shell" }

3. web-service:
   a. Generates a job_id (UUID)
   b. Writes status: "processing" to analysis_jobs
   c. Asynchronously triggers analysis-service
   d. Immediately returns { job_id, status: "processing" }

4. Frontend polls GET /api/report/{job_id} every 3 seconds

5. analysis-service executes in sequence:
   a. scraper.py  → Scrapes content (marks fail_reason on failure)
   b. enricher.py → Appends news and emissions data
   c. analyzer.py → Calls Claude API
                    → Falls back to Gemini if Claude fails
   d. Writes result back to analysis_jobs and analysis_flags
   e. Updates status: "completed"

6. Frontend receives status: "completed" → Renders report page

7. User clicks Download → GET /api/report/{job_id}/pdf
```

---

## AI Analysis Module

### Model Priority

```
Claude Sonnet (primary)
    ↓ Failure / Timeout (>30s)
Gemini 1.5 Flash (fallback)
    ↓ Failure
Return status: "failed" → Frontend shows retry prompt
```

### Prompt Structure

The content sent to the AI by `analyzer.py` consists of three parts:

```
[System Instruction]
You are a professional ESG fact-checking analyst...
(Full scoring rubric and JSON output schema)

[Company Content]
{Scraped ESG page content / user-provided content}

[External Data]
News summary: {NewsAPI results}
Emissions data: {CDP data}

[Output Format]
{JSON schema definition}
```

---

## Fallback Mechanisms

| Scenario | Trigger | Handling |
|----------|---------|----------|
| Scraping fails | Playwright encounters anti-bot protection or timeout | Mark `fail_reason`, frontend switches to manual input |
| Primary AI fails | Claude API timeout or error | Automatically switch to Gemini API |
| Fallback AI fails | Gemini API also unavailable | Return `status: failed`, prompt retry |
| Cached company queried | Hit in `cached_companies` | Return cached result immediately, skip pipeline |
| Mock mode active | `USE_MOCK=true` | Return pre-defined example data, skip all external calls |

---

## Project Directory Structure

```
project-root/
│
├── frontend/                    # web-service frontend
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Home.jsx         # Search home page
│   │   │   ├── Loading.jsx      # Analysis progress page
│   │   │   ├── Report.jsx       # Report display page
│   │   │   └── Fallback.jsx     # Manual input page
│   │   ├── components/
│   │   │   ├── ScoreGauge.jsx   # Risk score ring chart
│   │   │   └── FlagCard.jsx     # Risk flag card
│   │   └── api/
│   │       └── client.js        # API calls and polling logic
│   └── vite.config.js
│
├── backend/                     # web-service backend
│   ├── main.py                  # FastAPI entry point
│   ├── routes/
│   │   └── analyze.py           # /api/analyze and related routes
│   ├── db/
│   │   └── supabase.py          # Database operations
│   └── pdf/
│       └── generator.py         # PDF generation
│
├── analysis/                    # analysis-service
│   ├── main.py                  # Service entry point
│   ├── scraper.py               # Playwright scraper
│   ├── enricher.py              # NewsAPI + CDP data queries
│   └── analyzer.py              # AI scoring engine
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
| Backend | FastAPI (Python) | Same language as scraper and AI SDKs; strong async support |
| Database | Supabase | Zero-config, built-in REST API, free tier sufficient |
| Scraper | Playwright | Supports JS rendering, bypasses basic anti-bot measures |
| Primary AI | Claude Sonnet | Strong analytical capability, stable structured output |
| Fallback AI | Gemini 1.5 Flash | High free-tier quota, low-cost fallback option |
| PDF Generation | WeasyPrint | Native Python, no additional service required |
| Frontend Deploy | Vercel | Free, automatic CI/CD, instant domain |
| Backend Deploy | Railway | Free tier, Python support, simple deployment |
