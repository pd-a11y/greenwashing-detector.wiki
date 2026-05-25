# Greenwashing Detector — Project Wiki

> ImagineHack 2026 · A Sustainable Tomorrow · Taylor's University · 19–21 June 2026

## Overview

This wiki serves as the single source of truth for the Greenwashing Detector project, covering everything from problem definition and requirements through to system design and AI implementation. It is intended for both internal team reference during development and external review by judges and stakeholders.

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
- [[02-Functional-Requirements]] — Feature list with priority levels (Must / Should / Could)
- [[03-Non-Functional-Requirements]] — Performance, reliability, security, and deployment requirements
- [[04-User-Stories]] — Feature scenarios from the user's perspective with acceptance criteria

### 🏗️ Design
- [[05-API-Design]] — Endpoint list, request/response formats, polling logic
- [[06-Database-Schema]] — Table structure, field definitions, pre-seeded data
- [[07-System-Architecture]] — Service breakdown, request flow, directory structure, tech stack

### 🤖 AI
- [[08-Prompt-Design]] — Scoring rubric, system prompt, Python implementation, expected output

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React + Vite + TailwindCSS |
| Backend | Python + FastAPI |
| Database | Supabase (PostgreSQL) |
| Scraper | Playwright |
| Primary AI Model | Claude Sonnet |
| Fallback AI Model | Gemini 1.5 Flash |
| Frontend Deployment | Vercel |
| Backend Deployment | Railway |

---

## Quick Start

> See `README.md` in the project root for full setup instructions.

```bash
git clone https://github.com/kong-pd/greenwashing-detector.git
cp .env.example .env
cd backend && pip install -r requirements.txt && uvicorn main:app --reload --port 8000
cd analysis && uvicorn main:app --reload --port 8001
cd frontend && npm install && npm run dev
```

---

## Pre-Demo Checklist

- [ ] Vercel frontend deployed and publicly accessible
- [ ] Railway backend deployed and API responding
- [ ] Supabase database connected
- [ ] Claude API key valid
- [ ] Gemini API key valid (fallback)
- [ ] NewsAPI key valid
- [ ] Pre-cached results: Shell, H&M, Patagonia, Tesla
- [ ] Manual input fallback flow tested
- [ ] Mock mode (`USE_MOCK=true`) tested
- [ ] PDF export tested

---

*Last updated: June 2026*
