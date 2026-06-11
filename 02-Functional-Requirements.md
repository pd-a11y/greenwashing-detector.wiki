# Functional Requirements

## Overview

This document defines the functional scope of GreenCheck. Requirements reflect the system as currently built, expanded from the initial product brief to capture the full ESG analysis platform. Features are prioritised using MoSCoW to communicate delivery intent for the v1 release.

---

## Priority Levels

| Label | Meaning |
|-------|---------|
| 🔴 Must Have | Core demo functionality — without this, the product cannot be demonstrated |
| 🟡 Should Have | Implemented and working — adds significant value |
| 🟢 Could Have | Implemented but non-critical — cut if unstable |
| ⚪ Won't Have (this release) | Identified but explicitly deferred |

---

## Epic 1 — Search & Analysis Entry

### FR-01 Company Search

| Field | Detail |
|-------|--------|
| Priority | 🔴 Must Have |
| Description | User enters a company name on the landing page to trigger the analysis pipeline |

**Acceptance Criteria:**
- Landing page presents a prominent search input as the primary action
- Input accepts company name, ticker symbol, or ISIN
- Submitting an empty input displays a validation message without sending a request
- After submission, the UI transitions to the analysis pipeline screen

---

### FR-02 Input Mode Switching

| Field | Detail |
|-------|--------|
| Priority | 🔴 Must Have |
| Description | Users can switch between three analysis entry modes within the same input area |

**Acceptance Criteria:**
- **Company Search** — enter a name or ticker; system fetches ESG data automatically
- **Paste Claim** — user pastes a verbatim sustainability claim for direct analysis
- **Upload PDF** — user uploads a sustainability report PDF for batch extraction
- Mode switch clears the input field; each mode starts fresh to avoid cross-mode confusion
- Each mode has appropriate placeholder text explaining the expected input

---

### FR-03 Automated Content Scraping

| Field | Detail |
|-------|--------|
| Priority | 🔴 Must Have |
| Description | System automatically retrieves ESG-related public content for the target company |

**Acceptance Criteria:**
- Attempts to scrape the company's official ESG / sustainability web page via Google search
- Extracts and truncates page text content for AI analysis (first 3,000 characters)
- Scraping failure automatically triggers the manual fallback (FR-04) without crashing

---

### FR-04 Manual Input Fallback

| Field | Detail |
|-------|--------|
| Priority | 🔴 Must Have |
| Description | When automated scraping fails, users can provide content manually |

**Acceptance Criteria:**
- UI automatically switches to manual input mode on scraping failure
- Banner message explains the reason for the switch (no ESG page found, or access blocked)
- Text area provided for pasting company statement content
- PDF upload option available (PDF format only, ≤ 10 MB)
- Submitting manual content continues the analysis pipeline seamlessly

---

### FR-05 Quick-Access Company Chips

| Field | Detail |
|-------|--------|
| Priority | 🟡 Should Have |
| Description | Pre-populated shortcut chips on the landing page for common demo companies |

**Acceptance Criteria:**
- Chips displayed below the search input (Shell, H&M, Patagonia, BP, Tesla)
- Clicking a chip populates the search input and focuses it
- Chips are visually distinct from the input area

---

## Epic 2 — Analysis Pipeline

### FR-06 Live Analysis Screen

| Field | Detail |
|-------|--------|
| Priority | 🔴 Must Have |
| Description | A dedicated screen visualises the analysis pipeline in real time while the backend processes the request |

**Acceptance Criteria:**
- Five pipeline steps displayed sequentially: Fetch → Extract → Enrich → Score → Compose
- Each step shows one of three states: pending, running (animated), done
- Active step displays a progress bar animation
- Step detail text explains what the system is doing at each stage

---

### FR-07 Live Signal Dashboard

| Field | Detail |
|-------|--------|
| Priority | 🟡 Should Have |
| Description | A right-side panel on the analysis screen shows live counters building toward the final verdict |

**Acceptance Criteria:**
- Risk score counter animates from 0 toward the final score as steps complete
- Confidence percentage counter builds in parallel
- Evidence sources found counter increments
- Contradictions detected counter increments, coloured red when > 0
- Live query log displays the actual API calls being made

---

### FR-08 Analysis Timeout & Retry

| Field | Detail |
|-------|--------|
| Priority | 🔴 Must Have |
| Description | If analysis exceeds 60 seconds, the UI displays a timeout message with a retry option |

**Acceptance Criteria:**
- Timeout UI appears after 60 seconds with a clear message
- Retry button re-triggers the full analysis without requiring page reload
- On timeout, the system falls back to demo data so the screen is never blank

---

### FR-09 External Data Enrichment

| Field | Detail |
|-------|--------|
| Priority | 🟡 Should Have |
| Description | The analysis service queries external data sources to enrich AI scoring using real, live data |

**Acceptance Criteria:**
- Serper News queried with the real company name for ESG-related articles (Guardian tops up when Serper returns fewer than 3)
- CDP public database queried for carbon emissions records (stub; full integration on the roadmap)
- Results passed as structured evidence objects to the AI analyser (see FR-32)
- Enrichment failure is non-blocking — analysis continues with available data
- All enrichment uses the company name provided by the user; demo/placeholder company names must not be substituted

---

### FR-10 AI Scoring Engine

| Field | Detail |
|-------|--------|
| Priority | 🔴 Must Have |
| Description | Claude API analyses the collected content against a five-dimension rubric and returns structured JSON |

**Acceptance Criteria:**
- Five dimensions scored 0–20 each: Claim Specificity, Data Consistency, Third-Party Verification, Negative News, Greenwashing Language
- Total score 0–100; higher = greater greenwashing risk
- Exactly three risk flags returned, one per highest-scoring dimension
- Each flag includes type, severity (`high` / `medium` / `low`), description, and evidence source
- 100–150 word summary returned in English
- Output is valid JSON matching the defined schema

---

### FR-11 AI Fallback Chain

| Field | Detail |
|-------|--------|
| Priority | 🔴 Must Have |
| Description | If the primary AI model is unavailable, the system falls back through a chain to ensure the demo always completes |

**Acceptance Criteria:**
- Primary: Claude Sonnet API
- Fallback: Gemini 2.5 Flash Lite API
- Emergency: Mock mode (`USE_MOCK=true`) returns pre-defined example data
- Each transition is silent to the user; the UI continues normally

---

## Epic 3 — Credibility Report

### FR-12 Report Masthead

| Field | Detail |
|-------|--------|
| Priority | 🔴 Must Have |
| Description | The report page opens with an institutional-style masthead identifying the company and claim |

**Acceptance Criteria:**
- Company legal name, exchange, ticker, and sector displayed
- Claim headline rendered in large display type
- Verbatim short quote shown in styled blockquote
- Source attribution displayed

---

### FR-13 Verdict Panel

| Field | Detail |
|-------|--------|
| Priority | 🔴 Must Have |
| Description | The hero section of the report presents the overall risk verdict with three visualisation variants |

**Acceptance Criteria:**
- Risk score displayed prominently (0–100)
- Three score display variants selectable via Tweaks Panel: arc gauge, banded thermometer, credit-rating letter (AAA→D)
- Risk level label shown: Low Risk / Medium Risk / High Risk
- Model confidence percentage displayed
- Evidence source count and flag count displayed

---

### FR-14 Five-Dimension Scoring Breakdown

| Field | Detail |
|-------|--------|
| Priority | 🔴 Must Have |
| Description | Dimension scores are displayed as labelled bar charts with contextual descriptions |

**Acceptance Criteria:**
- All five dimensions shown with individual scores (x/20)
- Bar fill colour reflects severity: green (ok), amber (warn), red (bad)
- Threshold tick marks at 40% and 70% on each bar
- Dimension gloss text explains what each dimension measures
- Dense mode available for compact display in portfolio view

---

### FR-15 Risk Flags

| Field | Detail |
|-------|--------|
| Priority | 🔴 Must Have |
| Description | Three highest-risk findings displayed as structured flag cards |

**Acceptance Criteria:**
- Each flag shows: sequential ID, type, severity badge, description, source citation
- Left border colour indicates severity: red (high), amber (medium), green (low)
- Source citation styled in monospace and visually separated

---

### FR-16 Evidence Trail

| Field | Detail |
|-------|--------|
| Priority | 🔴 Must Have |
| Description | Ranked list of evidence sources with weight scores |

**Acceptance Criteria:**
- Each source shows: sequential index, kind badge, title, organisation, date, verbatim quote, URL
- Evidence weight bar and numeric score displayed per item
- Top 5 shown inline; "open full trail" button reveals all in the Evidence Drawer
- Kind badges colour-coded: Filing/Database (green), News (amber), Document (neutral), Linguistic (grey)

---

### FR-17 Evidence Drawer

| Field | Detail |
|-------|--------|
| Priority | 🟡 Should Have |
| Description | A full-screen side drawer provides deep-dive access to each evidence source |

**Acceptance Criteria:**
- Drawer slides in from the right; background remains accessible but dimmed
- Left panel lists all sources with kind badge, title, weight bar
- Right panel shows selected source detail: full quote, weight breakdown, why-it-matters text, supports/contradicts verdict
- "Open source ↗", "Cite this source", and "Flag as misranked" actions available
- Clicking outside the drawer closes it

---

### FR-18 Report Export (PDF)

| Field | Detail |
|-------|--------|
| Priority | 🟡 Should Have |
| Description | Users can export the report as a PDF |

**Acceptance Criteria:**
- "Export PDF ↓" button in the report toolbar triggers browser print dialog
- CSS print stylesheet hides all chrome (nav, sidebar, toolbar)
- Report content renders cleanly across A4 pages
- File title pre-set to `{TICKER}_{CLAIM_ID}_credibility_report`

---

### FR-19 Citation Copy

| Field | Detail |
|-------|--------|
| Priority | 🟢 Could Have |
| Description | Users can copy a formatted citation of the report or any individual source |

**Acceptance Criteria:**
- "Cite ⌘C" button copies a structured citation string to the clipboard
- Per-source "Cite this source" copies that source's citation
- Toast confirmation displayed on copy

---

## Epic 4 — Company Portfolio

### FR-20 Company Masthead

| Field | Detail |
|-------|--------|
| Priority | 🟡 Should Have |
| Description | The company portfolio page opens with a masthead summarising the company's aggregate risk profile |

**Acceptance Criteria:**
- Legal name, ticker, exchange, ISIN, sector, headquarters, employee count, revenue displayed
- Aggregate risk score displayed with trend delta (e.g. ▲4)
- Total claims analysed, last updated timestamp shown

---

### FR-21 Peer Comparison Table

| Field | Detail |
|-------|--------|
| Priority | 🟡 Should Have |
| Description | A sector league table compares the company's risk score against peers |

**Acceptance Criteria:**
- Table shows rank, company name, ticker, risk score, mini bar chart
- Current company row highlighted with "YOU" tag
- Sorted by risk score descending

---

### FR-22 Risk Distribution Donut

| Field | Detail |
|-------|--------|
| Priority | 🟡 Should Have |
| Description | A donut chart visualises the distribution of claims across risk bands |

**Acceptance Criteria:**
- Three segments: High (red), Medium (amber), Low (green)
- Centre displays total claim count
- Legend shows count per band
- 12-month aggregate risk trend shown as a bar sparkline below

---

### FR-23 Claim Portfolio

| Field | Detail |
|-------|--------|
| Priority | 🟡 Should Have |
| Description | Full list of analysed claims for the company, filterable and sortable |

**Acceptance Criteria:**
- Filter by risk band: All / High / Medium / Low
- Sort by risk score descending or ascending
- Each claim row shows: ID, headline, verbatim quote, source, top flag preview, dimension bars (dense), score, actions
- Actions per claim: Open report, Re-analyse, Open evidence drawer

---

## Epic 5 — Watchlist

### FR-24 Watchlist Screen

| Field | Detail |
|-------|--------|
| Priority | 🟡 Should Have |
| Description | A monitored company list with live risk scores and deltas |

**Acceptance Criteria:**
- Table shows rank, company, ticker, sector, risk score, delta (▲/▼)
- Sorted by risk score descending by default
- "Analyse →" action per row triggers the analysis pipeline
- "Add company" action visible (backend wiring on the roadmap)

---

### FR-25 Sidebar Watchlist Panel

| Field | Detail |
|-------|--------|
| Priority | 🟡 Should Have |
| Description | A condensed watchlist shown in the sidebar for quick navigation across portfolio screens |

**Acceptance Criteria:**
- Top 6 watchlist companies displayed with name, ticker, risk score, delta
- Active company highlighted
- "All →" link navigates to the full watchlist screen

---

## Epic 6 — Navigation & Workspace

### FR-26 Global Navigation Bar

| Field | Detail |
|-------|--------|
| Priority | 🔴 Must Have |
| Description | A persistent top bar provides access to all major sections |

**Acceptance Criteria:**
- Brand mark and product name on the left
- Section links: Search, Portfolio, Watchlist, Reports
- Global search bar in the centre (triggers Command Palette)
- Notification bell, settings icon, and user menu on the right
- Active section highlighted

---

### FR-27 Command Palette

| Field | Detail |
|-------|--------|
| Priority | 🟡 Should Have |
| Description | A keyboard-accessible command palette enables rapid navigation across the application |

**Acceptance Criteria:**
- Triggered by ⌘K (or Ctrl+K on Windows)
- Searches across companies, claims, and actions simultaneously
- Results grouped by type with colour-coded icons
- Keyboard navigation: ↑↓ to move, Enter to select, Esc to close
- Empty state shown when no results match

---

### FR-28 Notification Centre

| Field | Detail |
|-------|--------|
| Priority | 🟢 Could Have |
| Description | A notification dropdown surfaces regulatory alerts, risk changes, and digest summaries |

**Acceptance Criteria:**
- Bell icon in the top bar with unread count dot
- Dropdown shows notifications grouped by tone: regulatory, risk change, source, digest
- "Mark all read" and "Alert rules" actions in the footer

---

### FR-29 Analysis History (Reports Screen)

| Field | Detail |
|-------|--------|
| Priority | 🟡 Should Have |
| Description | A saved reports screen lists all previously completed analyses |

**Acceptance Criteria:**
- List shows claim ID, analysis timestamp, headline, source, risk score, risk level
- "Open →" navigates to the full report
- "PDF ↓" triggers export for that report
- "Export all ↓" bulk export action available

---

### FR-30 Live Ticker Strip

| Field | Detail |
|-------|--------|
| Priority | 🟢 Could Have |
| Description | A scrolling ticker strip below the nav bar displays live risk scores for watchlist companies |

**Acceptance Criteria:**
- Displays ticker symbol, risk score, and delta (▲/▼) for each watchlist company
- Continuously scrolling marquee animation
- Hidden on the landing screen
- Labelled "LIVE RISK FEED" on the left

---

### FR-31 Tweaks Panel

| Field | Detail |
|-------|--------|
| Priority | 🟢 Could Have |
| Description | A floating design-customisation panel allows palette, density, font, and score style to be changed at runtime |

**Acceptance Criteria:**
- Three colour palettes: Sage, Slate, Forest
- Score display variant: arc gauge / banded thermometer / credit-rating letter
- Display font: serif / sans
- Density: compact / regular / comfy
- Ticker strip toggle
- Panel is draggable; position persists within session

---

## Feature Scope Summary

```
🔴 Must Have (core demo — non-negotiable)
  FR-01  Company Search
  FR-02  Input Mode Switching
  FR-03  Automated Content Scraping
  FR-04  Manual Input Fallback
  FR-06  Live Analysis Screen
  FR-08  Analysis Timeout & Retry
  FR-10  AI Scoring Engine
  FR-11  AI Fallback Chain
  FR-12  Report Masthead
  FR-13  Verdict Panel
  FR-14  Five-Dimension Scoring
  FR-15  Risk Flags
  FR-16  Evidence Trail
  FR-26  Global Navigation Bar

🟡 Should Have (implemented — adds significant value)
  FR-05  Quick-Access Company Chips
  FR-07  Live Signal Dashboard
  FR-09  External Data Enrichment
  FR-17  Evidence Drawer
  FR-18  Report Export (PDF)
  FR-20  Company Masthead
  FR-21  Peer Comparison Table
  FR-22  Risk Distribution Donut
  FR-23  Claim Portfolio
  FR-24  Watchlist Screen
  FR-25  Sidebar Watchlist Panel
  FR-27  Command Palette
  FR-29  Analysis History

🟢 Could Have (implemented — non-critical)
  FR-19  Citation Copy
  FR-28  Notification Centre
  FR-30  Live Ticker Strip
  FR-31  Tweaks Panel
```

---

## FR-32 Evidence Trail — Source Pipeline

| Field | Detail |
|-------|--------|
| Priority | 🔴 Must Have |
| Description | The Evidence Trail in the credibility report must be built from real, traceable external sources — not AI-generated citations. The backend is responsible for collecting, structuring, and weighting evidence before passing it to the AI for analysis. |

**Source Types and Origin:**

| Kind | Origin | Example |
|------|--------|---------|
| `News` | Serper News + Guardian — articles matching company name + ESG keywords | Reuters, FT, Bloomberg, Guardian articles |
| `Database` | CDP public dataset (stub; full integration on the roadmap) | CDP emissions records |
| `Filing` | Regulatory databases referenced in news or CDP data | EU ETS, SBTi, ISCC records |
| `Document` | Company self-disclosed materials found via scraper | Annual reports, sustainability PDFs |
| `Linguistic` | NLP pass over scraped content by the AI model | Internal pattern analysis |

**Evidence Object Schema (produced by `enricher.py`):**

```json
{
  "id": "E-01",
  "kind": "News",
  "title": "Shell under investigation for misleading carbon-neutral claims",
  "org": "Reuters",
  "date": "2024-03-12",
  "url": "https://reuters.com/...",
  "quote": "Verbatim excerpt most relevant to the claim being analysed",
  "weight": 0.74
}
```

**Acceptance Criteria:**
- [ ] `enricher.py` returns a structured list of evidence objects, not a plain text summary
- [ ] Each object contains all fields defined in the schema above
- [ ] Evidence list is passed to the AI analyser as part of the prompt context
- [ ] Evidence list is stored in the database and returned to the frontend
- [ ] Frontend Evidence Drawer renders real evidence objects, not demo data

---

## FR-33 Evidence Weight Assignment

| Field | Detail |
|-------|--------|
| Priority | 🔴 Must Have |
| Description | Each evidence item is assigned a relevance weight (0–1) according to a defined rule set. Rules are enforced via prompt engineering — the AI is instructed to assign weights within prescribed bands per source type. |

**Weight Rules (enforced in system prompt):**

| Source Kind | Outlet / Category | Weight Band |
|-------------|-------------------|-------------|
| `Filing` | Regulatory body (EU ETS, SBTi, ISCC, CDP) | 0.85 – 0.95 |
| `Database` | Public emissions database | 0.80 – 0.92 |
| `News` | Major outlet (Reuters, FT, Bloomberg, Guardian) | 0.65 – 0.80 |
| `News` | Minor or regional outlet | 0.40 – 0.60 |
| `Document` | Company self-disclosed (annual report, sustainability PDF) | 0.45 – 0.65 |
| `Linguistic` | AI NLP pattern detection | 0.30 – 0.55 |

**Rationale:**
- Regulatory filings carry highest weight — independently verified, legally binding
- Major news outlets carry medium-high weight — editorially reviewed, citable
- Self-disclosed documents carry medium-low weight — unverified by definition
- Linguistic analysis carries lowest weight — model-internal, not externally sourced

**Acceptance Criteria:**
- [ ] System prompt instructs the AI to assign weights strictly within the defined bands per kind
- [ ] AI is not permitted to assign weights outside the defined range for each kind
- [ ] Weight values are stored per evidence item and displayed as a bar in the Evidence Drawer
- [ ] Weight breakdown (reliability, recency, relevance) displayed in Evidence Drawer detail view

---

## FR-34 Regulatory Standard References in UI

| Field | Detail |
|-------|--------|
| Priority | 🟡 Should Have |
| Description | Each of the five scoring dimensions in the credibility report displays a reference tag indicating the regulatory or reporting standard it is aligned with. This contextualises the scoring rubric for professional users and strengthens the product's authority. |

**Dimension-to-Standard Mapping:**

| Dimension | Standard Reference | Why |
|-----------|-------------------|-----|
| Claim Specificity | TCFD | TCFD requires specific, time-bound, quantifiable climate targets |
| Data Consistency | GRI 305 | GRI 305 (Emissions) requires consistency with third-party databases |
| Third-Party Verification | EU Taxonomy Art. 8 | Requires independent assurance of sustainability claims |
| Negative News | GRI 2-27 | Requires disclosure of compliance incidents and regulatory actions |
| Greenwashing Language | EU Green Claims Directive 2024 | Prohibits vague, unsubstantiated environmental marketing claims |

**UI Requirement:**
- Small reference tag displayed next to each dimension label in the report
- Tag format: `TCFD ·` or `GRI 305 ·` or `EU GCD ·`
- Clicking or hovering the tag shows a tooltip with the full standard name and a brief description
- Tags also displayed in the five-dimension scoring section of the PDF export

**Acceptance Criteria:**
- [ ] All five dimensions display their corresponding standard reference tag
- [ ] Tooltip or label explains the standard in plain language (one sentence)
- [ ] Tags render correctly in both the on-screen report and the PDF print layout

---

## FR-35 Company Name Resolution

| Field | Detail |
|-------|--------|
| Priority | 🔴 Must Have |
| Description | The system resolves a user's free-text input to a company entity for content retrieval. The resolution mechanism is keyword-based search, not formal entity disambiguation. This behaviour must be documented and handled gracefully when the input is ambiguous. |

**Resolution Mechanism:**

```
User input: "Shell" / "Shell plc" / "Royal Dutch Shell"
    ↓
1. Exact / partial match against local_cache.json
   (case-insensitive string containment)
    ↓ Cache miss
2. Supabase completed jobs lookup
   (most recent completed analysis for this company name)
    ↓ Cache miss
3. Google search: "{user_input} sustainability ESG report"
   → Scraper extracts first URL matching ESG keywords
   → Page content returned as analysis input
    ↓ Scrape fails
4. Serper News search: "{user_input} greenwashing OR sustainability OR ESG"
   → Article content used as partial analysis input
    ↓ News sources fail
5. Manual input fallback (FR-04)
```

**Known Limitations (by design):**
- No formal company entity API (no ISIN lookup, no Bloomberg ticker resolution)
- Ambiguous names (e.g. "Apple" as tech vs. apple as fruit) may retrieve incorrect content — mitigated by ESG keyword filtering
- Non-English company names may return limited results from the news APIs

**Acceptance Criteria:**
- [ ] "Shell", "Shell plc", and "Royal Dutch Shell" all return Shell-related content
- [ ] Ambiguous input that returns no ESG content triggers the manual input fallback (FR-04)
- [ ] The resolution mechanism is never exposed to the user — they see only a loading state or a fallback prompt

---

## FR-36 Supabase Availability Fallback

| Field | Detail |
|-------|--------|
| Priority | 🔴 Must Have |
| Description | If the Supabase database is unavailable, the system must not crash. Analysis results must still be retrievable from the local cache, and the UI must remain functional. |

**Fallback Behaviour by Operation:**

| Operation | Normal | Supabase Unavailable |
|-----------|--------|----------------------|
| `create_job` | Write to DB | Log error, continue in-memory |
| `get_job` (polling) | Read from DB | Return local cache result if company matches |
| `get_cached_company` | Read from DB | Fall back to `local_cache.json` |
| `get_history` | Read from DB | Return empty list `[]` |
| `save_result` | Write to DB | Log error, return result directly to frontend |

**Acceptance Criteria:**
- [ ] If Supabase is unreachable, all DB operations catch the exception and log it
- [ ] `get_cached_company` falls back to `local_cache.json` automatically
- [ ] Frontend never receives a 500 error due to a Supabase outage — it receives either a result or a graceful error message
- [ ] The five pre-cached demo companies (Shell, H&M, Patagonia, Tesla, BP) remain accessible without Supabase

---

## FR-37 Live Data Priority for Company Searches

| Field | Detail |
|-------|--------|
| Priority | 🔴 Must Have |
| Description | Every company analysis must be driven by real external data — scraped ESG content, Serper/Guardian news evidence, and AI scoring. The Petrovera Global plc demo portfolio is a development-only fixture and must not be returned as the result for real company searches. |

**Rationale:**

The product's core value proposition is providing real, verifiable evidence. Returning pre-generated demo data for real company queries would undermine credibility with users and judges alike.

**Acceptance Criteria:**
- [ ] Any user input (company name, ticker, or pasted claim) triggers a real backend analysis request — not a demo data injection
- [ ] The Petrovera Global plc portfolio and its associated claims are accessible only via direct navigation to the Company Portfolio screen; they are never returned as search results
- [ ] If live analysis fails and the company has no local cache entry, the generic mock response is returned — not Petrovera claim data
- [ ] The five pre-cached companies (Shell, H&M, Patagonia, Tesla, BP) are treated as valid cached real-company results and may be returned as cache hits
- [ ] The frontend `normalise()` function uses the API response as the authoritative data source; any structural template used for field defaults must not introduce Petrovera-specific content (headlines, quotes, flags) into the displayed result

---

## Updated Feature Scope Summary

```
🔴 Must Have (additions)
  FR-32  Evidence Trail — Source Pipeline
  FR-33  Evidence Weight Assignment
  FR-35  Company Name Resolution
  FR-36  Supabase Availability Fallback
  FR-37  Live Data Priority for Company Searches

🟡 Should Have (additions)
  FR-34  Regulatory Standard References in UI
```

**Total: 37 features across 6 epics**
