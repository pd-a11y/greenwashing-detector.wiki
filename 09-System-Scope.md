# System Scope

## Overview

This document defines the boundaries of GreenCheck — what the system does, what it intentionally does not do, and how the v1 build relates to the longer-term product vision. It exists so that stakeholders, contributors, and future developers have a single, authoritative reference for understanding the system's ambition and its deliberate constraints.

---

## What GreenCheck Is

GreenCheck is an **AI-powered ESG fact-checking engine** that cross-references corporate sustainability claims against verified external data — emissions databases, regulatory records, and news — then produces a structured credibility report with an explainable risk score aligned to recognised reporting standards (TCFD, GRI, EU Taxonomy, EU Green Claims Directive).

It is designed for three primary users:

| User | Core Job | How GreenCheck Helps |
|------|----------|----------------------|
| ESG Analyst / Investor | Evaluate claim credibility before committing capital | 0–100 score with five-dimension breakdown and regulatory standard references |
| Journalist / Fact-Checker | Identify specific greenwashing findings with citable evidence | Evidence trail with real sources, verbatim quotes, and weight scores |
| Regulator / Compliance Officer | Surface potential violations in corporate disclosures | Flag cards with severity ratings and traceable source citations |

---

## What Is Built (v1)

### Core Analysis Engine
- Five-dimension AI scoring rubric (0–100) aligned to TCFD, GRI 305, EU Taxonomy Art. 8, GRI 2-27, EU Green Claims Directive 2024
- Gemini 2.5 Flash-Lite as primary AI; Groq Llama 3.3 as independent backup; Claude Sonnet as optional paid fallback
- Local cache (`local_cache.json`) as zero-network fallback for five demo companies
- Playwright-based web scraper for ESG page content
- Serper News + Guardian integration returning structured evidence objects with rule-based weights (max 5 items per analysis)
- CDP data stub (wired; full dataset integration on the roadmap)
- Asynchronous job processing with polling

### Fault Tolerance
- AI: 8-layer chain (Gemini Flash-Lite → Flash → Pro → Groq 70B → Groq 8B → Claude → local cache → mock)
- Scraper: two distinct failure modes (`scraping_blocked`, `scraping_not_found`) with contextual manual input fallback
- Serper News / Guardian: returns empty evidence list; analysis not blocked
- Supabase: local cache for reads; in-memory for writes on DB outage
- No single external API failure causes a blank screen or 500 error

### Frontend Application
- Landing screen with three input modes (Company / Paste Claim / Upload PDF)
- Live analysis pipeline screen with real-time step progression and signal counters
- Credibility report: masthead, verdict panel (three score variants), dimension bars with standard reference tags, flag cards with severity, evidence trail
- Evidence Drawer with full source detail, weight breakdown, and citation copy
- Company portfolio: peer comparison, risk distribution donut, claim portfolio (Petrovera Global plc demo data)
- Watchlist with live risk deltas
- Reports history
- Command Palette (⌘K), notification centre, ticker strip, Tweaks Panel

### Infrastructure
- FastAPI backend (web-service + analysis-service, separate Railway instances)
- Supabase (PostgreSQL) with defined fallback on outage
- Vercel (frontend) + Railway (backend) deployment

---

## What Is Not Built (Explicitly Out of Scope)

| Capability | Status | Notes |
|------------|--------|-------|
| User authentication and accounts | ❌ Deferred | Single-tenant deployment is sufficient for v1 |
| CDP full dataset integration | ⚠️ Stub only | Stub in place with no-penalty AI instruction; full dataset requires registration; scheduled on the roadmap |
| Formal company entity resolution | ❌ Deferred | Current resolution is keyword-based (see below); no ISIN lookup or Bloomberg ticker API |
| Watchlist management (add/remove) | ⚠️ UI only | Shell exists; backend wiring deferred |
| Alert rules and notification delivery | ⚠️ UI only | Notification centre rendered; delivery logic not implemented |
| Batch PDF analysis | ⚠️ UI only | Upload mode exists; multi-claim extraction not implemented |
| Historical risk trend tracking | ❌ Deferred | Requires longitudinal data collection |
| Comparison view (company vs. company) | ❌ Deferred | High-value post-MVP feature |
| Multi-language support | ❌ Deferred | English only |
| Mobile-responsive layout | ❌ Deferred | Desktop-first (1280px+) |
| API rate limiting and authentication | ❌ Deferred | Accepted risk for v1; required before public multi-tenant rollout |

---

## Demo Data vs. Live Data — Boundaries

GreenCheck operates in two modes which must not be confused:

| Mode | Data Source | When Used |
|------|-------------|-----------|
| **Live analysis** | Scraper + Serper News / Guardian + AI scoring | All user searches |
| **Petrovera portfolio** | Static demo data in `data.js` | Company Portfolio screen only |

The Petrovera Global plc portfolio exists as a development fixture to demonstrate the portfolio and watchlist screens with rich, pre-populated data. It is **never returned as the result of a user search**. Any company name typed into the search bar triggers a real backend analysis request or a local cache hit for one of the five pre-computed companies (Shell, H&M, Patagonia, Tesla, BP).

See FR-37 for the formal requirement.

---

## Company Name Resolution — Defined Behaviour

GreenCheck resolves user input to a company entity using **keyword-based search**, not formal entity disambiguation. This is a deliberate scope decision.

### Resolution Chain

```
User input (e.g. "Shell", "Shell plc", "Royal Dutch Shell")
    ↓
1. Local cache lookup (local_cache.json)
   — case-insensitive string containment match
   — "Shell plc" matches cache key "shell" ✓
    ↓ Miss
2. Supabase completed jobs lookup
   — most recent completed analysis for this company name
    ↓ Miss
3. Google search: "{input} sustainability ESG report"
   — Playwright scrapes first URL matching ESG keywords
   — Page content returned as analysis input
    ↓ Scrape fails (scraping_blocked or scraping_not_found)
4. Serper News: "{input} greenwashing OR sustainability OR ESG"
   — Article content used as partial analysis input
    ↓ No results
5. Manual input fallback (FR-04)
   — User prompted to paste content directly
```

### Known Limitations (Accepted)

- No formal company entity API — no ISIN, LEI, or Bloomberg ticker resolution
- Ambiguous names (e.g. "Apple") may return irrelevant content — mitigated by ESG keyword filtering in scraper
- Non-English company names may return limited Serper News / Guardian results
- These limitations are accepted for v1 and flagged for post-MVP resolution via a dedicated company entity API (e.g. OpenCorporates, Refinitiv)

---

## v1 vs. Roadmap Vision

```
V1 (now)
────────────────────────────────────────────────────────────────
Search (keyword) → Scrape → Serper News / Guardian enrichment (5 real articles)
→ AI Score (Claude → Gemini → local cache → mock)
→ Evidence Trail (real sources) → Credibility Report
Fault tolerance: 3-layer AI + DB fallback + local cache

ROADMAP V2
────────────────────────────────────────────────────────────────
+ Formal company entity resolution (ISIN / LEI lookup)
+ Full CDP dataset integration
+ Real Playwright scraping replaced by dedicated ESG data API
+ Authenticated user accounts and saved workspaces
+ Watchlist automation (re-analysis on new disclosures)
+ Email / Slack alerts on risk score changes
+ Comparison view: company vs. company, claim vs. claim
+ Mobile-responsive layout
+ Analysis result cache TTL (configurable, default 24h)

LONG-TERM VISION
────────────────────────────────────────────────────────────────
+ Real-time EU Green Claims Directive enforcement feed
+ B2B SaaS tier for institutional ESG teams
+ Browser extension for inline claim detection on company websites
+ Auditor-grade PDF with full methodology appendix and GRI index
```

---

## Key Design Decisions & Rationale

### Why keyword-based company resolution?

A formal entity API requires registration, has rate limits, and adds a dependency that could fail during a live showcase. Keyword-based Google search is sufficient for the five demo companies and recovers gracefully via manual input. Formal entity resolution is the first roadmap engineering priority.

### Why a custom scoring rubric?

Predictable, explainable, and auditable output. Aligning each dimension to a recognised standard means that when a judge asks "why did Shell score 78?", the answer is specific and traceable to a regulatory requirement. Free-form AI scoring cannot be audited this way.

### Why Method B (backend-assembled evidence)?

AI-generated citations risk hallucination. Backend-assembled evidence from Serper News / Guardian returns real articles with real URLs that can be opened and verified. This is critical for a fact-checking product where source credibility is the core value proposition.

### Why two separate services (web-service + analysis-service)?

Analysis jobs take 30–60 seconds. A synchronous API would time out. Separating concerns allows the web-service to return a job ID immediately while the analysis-service processes independently. Each service can also be scaled, restarted, or replaced without affecting the other — this is an intentional long-term maintainability decision, not a temporary workaround.

### Why retain AI discretion within evidence weight bands?

The weight bands constrain the AI's output to a defensible range per source type. Within each band, the AI can use contextual judgement — a Reuters article about a regulatory fine is more relevant than a Reuters trend piece. This hybrid approach prevents both over-mechanisation (all News items get identical weight) and unconstrained AI output (the AI cannot elevate a press release above a regulatory filing).

### Why Supabase rather than a self-managed database?

Zero-configuration deployment. The full schema is created from a single SQL file. The defined Supabase fallback (local cache + in-memory writes) means even a database outage does not stop the demo.

---

## Acceptance Definition (v1 release)

The MVP is deliverable when all of the following are true:

- [ ] User types "Shell" → receives a complete credibility report within 60 seconds
- [ ] Report shows: score, five dimension bars with standard reference tags, three flag cards with severity, AI summary, evidence trail with real sources
- [ ] Evidence Drawer opens and shows full detail for at least one source
- [ ] PDF export renders a clean printable layout
- [ ] Command Palette (⌘K) finds at least one company and one action
- [ ] Shell, H&M, Patagonia, Tesla, BP return results from local cache when both APIs are unavailable
- [ ] `USE_MOCK=true` produces a complete report with zero external API calls
- [ ] Supabase outage does not cause a 500 — local cache serves demo companies
- [ ] All services accessible at public URLs (Vercel + Railway)
- [ ] Searching any real company name does not return Petrovera Global plc data
