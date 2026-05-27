# GreenCheck — Project Wiki

> ImagineHack 2026 · A Sustainable Tomorrow · Taylor's University · 19–21 June 2026

---

## Overview

GreenCheck is an AI-powered ESG fact-checking engine that cross-references corporate sustainability claims against verified external data — emissions databases, regulatory records, and news — then produces a structured credibility report with an explainable risk score aligned to TCFD, GRI, EU Taxonomy, and the EU Green Claims Directive 2024.

---

## Team

| Member | Responsibility |
|--------|---------------|
| Person A | Frontend (React + Vite) |
| Person B | Backend API + Database |
| Person C | Scraper + External Data + AI Analysis |

---

## Documentation

### 📋 Requirements
- [[01-Project-Overview]] — Problem statement, target users, core value proposition
- [[02-Functional-Requirements]] — Full feature list with MoSCoW priority (37 features across 6 epics)
- [[03-Non-Functional-Requirements]] — Performance, reliability, security, fault tolerance, deployment
- [[04-User-Stories]] — 20 user stories with acceptance criteria

### 🏗️ Design
- [[05-API-Design]] — Endpoint list, request/response formats, polling logic
- [[06-Database-Schema]] — Table structure, field definitions, pre-seeded data
- [[07-System-Architecture]] — Service breakdown, request flow, directory structure, tech stack

### 🤖 AI & Evidence
- [[08-Prompt-Design]] — Scoring rubric (TCFD/GRI/EU Taxonomy aligned), evidence weight rules, full system prompt, output schema
- [[10-Evidence-Pipeline]] — Evidence lifecycle from NewsAPI → enricher → AI weight assignment → frontend

### 🗺️ Scope
- [[09-System-Scope]] — What is built, what is not, company name resolution behaviour, design decisions, demo acceptance criteria

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React + Vite |
| Backend | Python + FastAPI |
| Database | Supabase (PostgreSQL) |
| Scraper | Playwright |
| Primary AI | Claude Sonnet |
| Fallback AI | Gemini 2.5 Flash Lite |
| Evidence | NewsAPI |
| Frontend Deployment | Vercel |
| Backend Deployment | Railway |

---

## Fault Tolerance Summary

| Layer | Failure | Fallback |
|-------|---------|---------|
| Claude API | Unavailable / timeout | Auto-switch to Gemini (Layer 1) |
| Gemini API | Unavailable | Pre-cached results — `local_cache.json` (Layer 2) |
| Local cache | Company not found | Generic mock result — `USE_MOCK` path (Layer 3) |
| NewsAPI | Rate limit / error | Empty evidence list; analysis continues |
| Playwright scraper | Anti-bot / timeout | Manual input fallback (FR-04) |
| Supabase | Connection error | Local cache for reads; in-memory for writes |

---

## Quick Start

```bash
# 1. Clone
git clone https://github.com/kong-pd/greenwashing-detector.git
cd greenwashing-detector

# 2. Environment
cp .env.example .env
# Fill in: SUPABASE_URL, SUPABASE_ANON_KEY, ANTHROPIC_API_KEY,
#          GEMINI_API_KEY, NEWS_API_KEY

# 3. Database
# Paste database/schema.sql into Supabase SQL Editor and run

# 4. Backend
cd backend
pip install -r ../requirements.txt
uvicorn main:app --reload --port 8000

# 5. Analysis service (new terminal)
cd analysis
playwright install chromium
uvicorn main:app --reload --port 8001

# 6. Frontend (new terminal)
cd frontend
npm install
npm run dev
# Visit http://localhost:5173
```

---

## Pre-Demo Checklist

- [ ] Vercel frontend deployed and publicly accessible
- [ ] Railway backend (port 8000) deployed and responding
- [ ] Railway analysis service (port 8001) deployed and responding
- [ ] Supabase tables created via `database/schema.sql`
- [ ] All API keys valid: Claude, Gemini, NewsAPI, Supabase
- [ ] Local cache (`analysis/local_cache.json`) present with Shell, H&M, Patagonia, Tesla, BP
- [ ] Mock mode tested: `USE_MOCK=true` produces complete report
- [ ] Supabase fallback tested: disable DB, confirm Shell still returns from local cache
- [ ] PDF export renders clean print layout
- [ ] Command Palette (⌘K) opens and returns results

---

*Last updated: June 2026*
