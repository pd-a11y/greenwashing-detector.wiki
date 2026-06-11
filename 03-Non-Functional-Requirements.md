# Non-Functional Requirements

## Overview

This document defines the quality standards GreenCheck must meet beyond its core features. Requirements are scoped to what is meaningful and achievable for the v1 release — with particular emphasis on reliability, fault tolerance, and showcase stability, since a failed live walkthrough in front of stakeholders is the worst possible outcome.

---

## NFR-01 Performance

| Metric | Requirement | Rationale |
|--------|-------------|-----------|
| Analysis response time (auto scraping) | Report delivered within 60 seconds | US-02 timeout threshold |
| Analysis response time (manual input) | Report delivered within 30 seconds | No scraping delay |
| Page initial load | Under 3 seconds | First impression in live walkthroughs |
| PDF export generation | Under 10 seconds | Judge may request it during presentation |
| Command Palette open | Instant (< 100 ms) | Keyboard shortcut must feel responsive |
| Ticker strip animation | Smooth 60 fps | Visual quality signal |

---

## NFR-02 Usability

| Metric | Requirement |
|--------|-------------|
| Browser compatibility | Latest versions of Chrome, Edge, and Firefox |
| Responsive design | Desktop-optimised (1280px+); primary demo scenario |
| Error messaging | All errors displayed in plain language; raw stack traces never exposed to users |
| Loading states | All async operations show a loading animation or progress indicator |
| Keyboard accessibility | ⌘K opens Command Palette; Esc closes all overlays; Enter confirms selections |
| Empty states | All list views show a meaningful empty state, never a blank screen |

---

## NFR-03 Reliability & Fault Tolerance

Given the high-stakes nature of a live demo, the system implements fault tolerance at every failure point.

### AI API Fault Tolerance (three-layer chain)

**Layer 1 — Multi-Model Fallback**
```
Call Gemini 2.5 Flash-Lite (primary, 1,000 req/day free)
    ↓ Quota / Failure
Call Gemini 2.5 Flash / Pro (250 / 100 req/day free)
    ↓ All Gemini fail
Call Groq Llama 3.3 70B (independent provider, 1,000 req/day free)
    ↓ Failure
Call Claude Sonnet (optional paid fallback)
    ↓ Failure / Timeout
Proceed to Layer 2
```

**Layer 2 — Pre-Cached Results**
- Shell, H&M, Patagonia, Tesla, and BP analysed and cached before any live showcase
- Cache hit returns result immediately, bypassing the entire analysis pipeline
- Eliminates API dependency for the most likely demo companies

**Layer 3 — Mock Mode**
- Environment variable `USE_MOCK=true` bypasses all external calls
- Returns a realistic pre-defined report
- Last-resort fallback; never used in normal operation

### Scraping Fault Tolerance

| Scenario | Handling |
|----------|----------|
| Anti-bot protection encountered, search snippets rich enough (≥ 200 chars combined) | **Degrades, does not fail**: pipeline continues on the Serper snippet digest; job completes with `fail_reason = scraping_snippet_fallback` kept as a data-quality note; finished report shows an honest "based on search-result snippets" banner |
| Anti-bot protection encountered, snippets too thin | Marked as `scraping_blocked`; frontend shows "page found but inaccessible" banner and switches to manual input |
| No ESG link found in search results | Marked as `scraping_not_found`; frontend shows "ESG page not found" banner and switches to manual input |
| Network timeout | Treated as `scraping_blocked` (same snippet-first degradation applies) |
| Empty page content | Treated as `scraping_not_found` |

> The snippet middle state sits **beside** the two hard failures and never masks `scraping_blocked` — when snippets are insufficient, the manual-input path is preserved unchanged.

### Frontend Fault Tolerance

| Scenario | Handling |
|----------|----------|
| API not yet reachable (404 / network error) | Silent fallback to demo data; analysis screen continues normally |
| Analysis exceeds 60 seconds | Timeout UI shown with retry button |
| Any screen renders empty | Impossible by design; all screens have a populated demo data fallback |

---

## NFR-04 Security

| Requirement | Detail |
|-------------|--------|
| API key management | All keys (Gemini, Groq, Claude, Serper, Guardian, Supabase) stored in environment variables; never committed to the repository |
| `.gitignore` | `.env` excluded; `venv/` excluded; `*.pdf` excluded |
| User data | No personal information collected; no login or registration required |
| File upload restriction | PDF only; maximum 10 MB |
| CORS policy | Backend configured to allow frontend origin only in production (currently `*` in development) |

---

## NFR-05 Maintainability

| Requirement | Detail |
|-------------|--------|
| Code structure | Frontend and backend separated; analysis service independent; modules organised by responsibility |
| Component system | Shared UI components (`SharedComponents.jsx`) used across all screens to ensure visual consistency |
| Environment configuration | `.env.example` lists all required variables with descriptions |
| README | Local setup completable in under 10 minutes from a fresh clone |
| Dead code | `frontend/src/api/client.js` (legacy polling helper) to be removed before final commit |

---

## NFR-06 Deployment

| Requirement | Detail |
|-------------|--------|
| Frontend | Deployed to Vercel; public URL available for judges |
| Backend (web-service) | Deployed to Railway; free tier sufficient for demo |
| Analysis service | Deployed to Railway; separate service instance |
| Database | Supabase free tier; tables created via `database/schema.sql` |
| Pre-showcase verification | All services verified accessible the evening before a live showcase |
| Rollback plan | If deployment fails, run locally and share screen — acceptable fallback for a showcase |

---

## NFR-07 Observability

| Requirement | Detail |
|-------------|--------|
| Analysis step visibility | Live pipeline screen shows exactly which step is running and what queries are being made |
| API status | Analysis screen shows "API unavailable · using demo data" if backend is unreachable |
| Toast notifications | All background actions (PDF export, citation copy, re-analysis trigger) confirmed via toast |
| Error classification | Scraping failures (`scraping_blocked` vs `scraping_not_found`), analysis failures, and timeout failures produce distinct UI states |

---

## Summary

```
Performance     Analysis ≤ 60s · page load ≤ 3s · UI interactions instant
Usability       Major browsers · keyboard accessible · no blank screens
Reliability     3-layer AI fallback · scraping fallback · mock mode · pre-cached demos
Security        API keys never committed · no user data collected
Maintainability Modular structure · shared components · complete README
Deployment      Vercel + Railway + Supabase · verified before each showcase
Observability   Live pipeline steps · toast confirmations · clear error states
```

---

## NFR-08 External API Resilience

The system depends on multiple external APIs across the analysis pipeline. Each must have a defined failure mode that keeps the demo functional.

### Full Fallback Map

| API | Used For | Failure Behaviour | Impact if Failed |
|-----|---------|-------------------|-----------------|
| Gemini 2.5 Flash-Lite | Primary AI scoring | Auto-switch to Groq | None visible to user |
| Groq Llama 3.3 | Backup AI scoring | Proceed to Layer 2 (pre-cached results) | None visible to user |
| Serper API | ESG URL discovery + news enrichment | Return empty evidence list; analysis continues with scraped content only | Reduced evidence count in report |
| Playwright / Google | ESG page scraping | Trigger manual input fallback (FR-04) | User prompted to paste content |
| CDP Dataset | Emissions data enrichment | Return stub string with no-penalty instruction; analysis continues | CDP section omitted from scoring context |
| Supabase | Job storage and caching | See NFR-09 below | See NFR-09 below |

### Serper News / Guardian Specific Failure Handling

```
Serper News / Guardian call
    ↓ Success → structured evidence list returned
    ↓ Rate limit (429) → wait 1s, retry once → if still fails, return []
    ↓ Network error → return []
    ↓ Zero results → return []

Analysis continues in all cases.
Evidence list is empty but analysis is not blocked.
```

### Requirement

- [ ] No single external API failure causes a 500 error or blank screen
- [ ] Every API call is wrapped in try/except with a defined fallback value
- [ ] API failures are logged server-side with the error type and company name
- [ ] The frontend is never aware of which fallback layer was used — it receives a result regardless

---

## NFR-09 Database (Supabase) Fault Tolerance

The Supabase database is the only infrastructure component with no currently defined fallback. This requirement closes that gap.

### Failure Modes and Responses

| Failure Mode | Detection | Response |
|-------------|-----------|----------|
| Connection timeout | Exception on any DB call | Catch, log, continue with in-memory state |
| Authentication error | 401 from Supabase client | Catch, log, fall back to local cache for reads |
| Table not found | 404 from Supabase client | Catch, log, treat as empty result |
| Write failure | Exception on insert/update | Catch, log, return result directly without persisting |

### Read Fallback Chain (for `get_cached_company`)

```
Query Supabase cached_companies table
    ↓ Supabase unavailable
Query local_cache.json (case-insensitive match)
    ↓ Company not in local cache
Return None → trigger full analysis pipeline
```

### Write Failure Handling

If `save_result` fails due to a Supabase outage:
- Result is returned directly to the frontend via the polling response
- Job is not persisted — it will not appear in history
- User still receives their complete report
- Error is logged for post-incident investigation

**Implementation:** the analysis-service keeps every job's latest state in a
bounded in-memory relay (last 50 jobs) and serves it at the internal endpoint
`GET /result/{job_id}`. The web-service's `/api/report/{job_id}` falls back to
that relay whenever its own database read returns nothing, so the guarantee
above holds end-to-end without any database write landing.

### Requirement

- [ ] All Supabase operations wrapped in try/except
- [ ] `get_cached_company` falls back to `local_cache.json` automatically on DB failure
- [ ] `get_history` returns `[]` on DB failure, not an error
- [ ] Frontend polling receives either a result or `status: "failed"` — never a 500

---

## NFR-10 Evidence Pipeline Quality

The evidence pipeline (FR-32, FR-33) has its own quality requirements to ensure the output is meaningful and not misleading.

### Evidence Quality Minimum

| Requirement | Threshold |
|-------------|-----------|
| Minimum evidence items per report | 1 (analysis not blocked if 0, but flagged) |
| Maximum evidence items passed to AI | 5 (top 5 by Serper News / Guardian relevancy score) |
| Minimum quote length | 20 characters (empty or too-short quotes excluded) |
| Maximum quote length | 300 characters (truncated with ellipsis if longer) |
| Date format | ISO 8601 (YYYY-MM-DD) |

### Weight Assignment Compliance

- AI-assigned weights must fall within the defined band for their source kind (FR-33)
- If the AI returns a weight outside the band, the backend clamps it to the nearest bound
- Weight values stored to 2 decimal places

### Requirement

- [ ] Evidence items with empty quotes or missing URLs are excluded from the returned list
- [ ] Weight values are clamped to their defined bands server-side before storage
- [ ] Evidence list is sorted by weight descending before being returned to the frontend
- [ ] If Serper News / Guardian returns zero articles, the analysis proceeds and the evidence section displays "No external sources found" rather than an empty state

---

## Updated NFR Summary

```
Reliability     AI: 3-layer chain · Scraper: manual fallback (2 distinct fail reasons)
                Serper News / Guardian: empty list · Supabase: local cache for reads · in-memory for writes
Evidence        Min 1 item · Max 5 items · Weights clamped to defined bands
Security        No change from base document
Performance     No change from base document
```
