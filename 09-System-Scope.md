# System Scope

## Overview

This document defines the boundaries of GreenCheck — what the system does, what it intentionally does not do, and how the hackathon build relates to a longer-term product vision. It exists so that judges, contributors, and future developers have a single, authoritative reference for understanding the system's ambition and its deliberate constraints.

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

## What Is Built (Hackathon MVP)

### Core Analysis Engine
- Five-dimension AI scoring rubric (0–100) aligned to TCFD, GRI 305, EU Taxonomy Art. 8, GRI 2-27, EU Green Claims Directive 2024
- Claude Sonnet as primary AI model; Gemini 1.5 Flash as automatic fallback
- Local cache (`local_cache.json`) as zero-network fallback for five demo companies
- Playwright-based web scraper for ESG page content
- NewsAPI integration returning structured evidence objects with rule-based weights
- CDP data stub (wired; full dataset integration post-hackathon)
- Asynchronous job processing with polling

### Fault Tolerance
- AI: 4-layer chain (Claude → Gemini → Local cache → Generic mock)
- Scraper: automatic fallback to manual input on failure
- NewsAPI: returns empty evidence list; analysis not blocked
- Supabase: local cache for reads; in-memory for writes on DB outage
- No single external API failure causes a blank screen or 500 error

### Frontend Application
- Landing screen with three input modes (Company / Paste Claim / Upload PDF)
- Live analysis pipeline screen with real-time step progression and signal counters
- Credibility report: masthead, verdict panel (three score variants), dimension bars with standard reference tags, flag cards, evidence trail
- Evidence Drawer with full source detail, weight breakdown, and citation copy
- Company portfolio: peer comparison, risk distribution donut, claim portfolio
- Watchlist with live risk deltas
- Reports history
- Command Palette (⌘K), notification centre, ticker strip, Tweaks Panel

### Infrastructure
- FastAPI backend (web-service + analysis-service)
- Supabase (PostgreSQL) with defined fallback on outage
- Vercel (frontend) + Railway (backend) deployment

---

## What Is Not Built (Explicitly Out of Scope)

| Capability | Status | Notes |
|------------|--------|-------|
| User authentication and accounts | ❌ Deferred | Single-tenant demo is sufficient for hackathon |
| CDP full dataset integration | ⚠️ Stub only | API stub in place; full dataset requires registration and post-hackathon integration |
| Formal company entity resolution | ❌ Deferred | Current resolution is keyword-based (see below); no ISIN lookup or Bloomberg ticker API |
| Watchlist management (add/remove) | ⚠️ UI only | Shell exists; backend wiring deferred |
| Alert rules and notification delivery | ⚠️ UI only | Notification centre rendered; delivery logic not implemented |
| Batch PDF analysis | ⚠️ UI only | Upload mode exists; multi-claim extraction not implemented |
| Historical risk trend tracking | ❌ Deferred | Requires longitudinal data collection |
| Comparison view (company vs. company) | ❌ Deferred | High-value post-MVP feature |
| Multi-language support | ❌ Deferred | English only |
| Mobile-responsive layout | ❌ Deferred | Desktop-first (1280px+) |
| API rate limiting and authentication | ❌ Deferred | Acceptable risk for hackathon demo |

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
2. Supabase cached_companies lookup
   — case-insensitive exact match on company_name field
    ↓ Miss
3. Google search: "{input} sustainability ESG report"
   — Playwright scrapes first URL matching ESG keywords
    ↓ Scrape fails
4. NewsAPI: "{input} greenwashing OR sustainability OR ESG"
   — Article content used as partial analysis input
    ↓ No results
5. Manual input fallback (FR-04)
   — User prompted to paste content directly
```

### Known Limitations (Accepted)

- No formal company entity API — no ISIN, LEI, or Bloomberg ticker resolution
- Ambiguous names (e.g. "Apple") may return irrelevant content — mitigated by ESG keyword filtering in scraper
- Non-English company names may return limited NewsAPI results
- These limitations are accepted for the hackathon scope and flagged for post-MVP resolution via a dedicated company entity API (e.g. OpenCorporates, Refinitiv)

---

## Hackathon vs. Post-Hackathon Vision

```
HACKATHON MVP (now)
────────────────────────────────────────────────────────────────
Search (keyword) → Scrape → NewsAPI enrichment → AI Score
→ Evidence Trail (real sources) → Credibility Report
Fault tolerance: 4-layer AI + DB fallback + local cache

POST-HACKATHON V2
────────────────────────────────────────────────────────────────
+ Formal company entity resolution (ISIN / LEI lookup)
+ Full CDP dataset integration
+ Authenticated user accounts and saved workspaces
+ Watchlist automation (re-analysis on new disclosures)
+ Email / Slack alerts on risk score changes
+ Comparison view: company vs. company, claim vs. claim
+ Mobile-responsive layout

LONG-TERM VISION
────────────────────────────────────────────────────────────────
+ Real-time EU Green Claims Directive enforcement feed
+ B2B SaaS tier for institutional ESG teams
+ Browser extension for inline claim detection on company websites
+ Auditor-grade PDF with full methodology appendix and GRI index
```

---

## Key Design Decisions & Rationale

### Why keyword-based company resolution rather than a formal entity API?

A formal entity API (OpenCorporates, Refinitiv) requires registration, has rate limits, and adds a dependency that could fail on demo day. Keyword-based Google search is sufficient for the five demo companies and recovers gracefully via manual input if it fails. Formal entity resolution is the first post-hackathon engineering priority.

### Why a custom scoring rubric rather than free-form AI judgement?

Predictable, explainable, and auditable output. Aligning each dimension to a recognised standard (TCFD, GRI, EU Taxonomy) means that when a judge asks "why did Shell score 78?", the answer is specific: "15 on Claim Specificity because the TCFD framework requires time-bound milestones and none were found, plus 20 on Data Consistency because the CDP database contradicts the self-reported figure." Free-form AI scoring cannot be audited this way.

### Why Method B (backend-assembled evidence) rather than AI-generated citations?

AI-generated citations risk hallucination — the model may invent plausible-sounding but non-existent sources. Backend-assembled evidence from NewsAPI returns real articles with real URLs that can be opened and verified. This is critical for a fact-checking product where source credibility is the core value proposition.

### Why two separate services (web-service + analysis-service)?

Analysis jobs take 30–60 seconds. A synchronous API would time out. Separating concerns allows the web-service to return a job ID immediately while the analysis-service processes independently. Each service can be scaled, restarted, or replaced without affecting the other.

### Why Supabase rather than a self-managed database?

Zero-configuration deployment. The full schema is created from a single SQL file (`database/schema.sql`). The defined Supabase fallback (local cache + in-memory writes) means even a database outage does not stop the demo.

---

## Acceptance Definition for Demo Day

The MVP is deliverable when all of the following are true:

- [ ] User types "Shell" → receives a complete credibility report within 60 seconds
- [ ] Report shows: score, five dimension bars with standard reference tags, three flag cards, AI summary, evidence trail with real sources
- [ ] Evidence Drawer opens and shows full detail for at least one source
- [ ] PDF export renders a clean printable layout
- [ ] Command Palette (⌘K) finds at least one company and one action
- [ ] Shell, H&M, Patagonia, Tesla, BP return results from local cache when both APIs are unavailable
- [ ] `USE_MOCK=true` produces a complete report with zero external API calls
- [ ] Supabase outage does not cause a 500 — local cache serves demo companies
- [ ] All services accessible at public URLs (Vercel + Railway)
