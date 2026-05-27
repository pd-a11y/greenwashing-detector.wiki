# User Stories

## Overview

This document captures functional requirements from the perspective of the end user. Each story describes a specific goal and the criteria that define completion. Stories are organised by epic and mapped to the Functional Requirements document. They serve as the basis for frontend development and acceptance testing.

---

## Format

> As a **[user type]**, I want to **[do something]**, so that **[I can achieve a goal]**.

---

## Epic 1 — Search & Analysis Entry

### US-01 Search for a Company

> As a **journalist**, I want to **enter a company name and trigger an analysis**, so that **I can start investigating their sustainability claims without manually gathering data first**.

**Acceptance Criteria:**
- [ ] Landing page shows a prominent search input as the first thing I see
- [ ] I can enter a company name, ticker, or ISIN
- [ ] Submitting an empty field shows a validation message — nothing is sent
- [ ] After submitting, I am taken to the analysis pipeline screen

---

### US-02 Switch Between Input Modes

> As a **researcher**, I want to **choose how I provide content** — by company name, pasted claim, or uploaded PDF — so that **I can analyse any source of ESG data, not just named companies**.

**Acceptance Criteria:**
- [ ] Three tabs visible within the input area: Company, Paste Claim, Upload PDF
- [ ] Switching tabs clears the input field; each mode starts fresh to avoid cross-mode confusion
- [ ] Each tab shows appropriate placeholder text
- [ ] PDF upload accepts only PDF files up to 10 MB

---

### US-03 Use Quick-Access Chips

> As a **judge evaluating the demo**, I want to **click a pre-loaded company chip and immediately start an analysis**, so that **I can see results without typing**.

**Acceptance Criteria:**
- [ ] Chips for Shell, H&M, Patagonia, BP, Tesla visible below the search input
- [ ] Clicking a chip populates the input field
- [ ] After click analysis I can immediately submit without further interaction

---

### US-04 Provide Content Manually After Scraping Fails

> As a **researcher**, I want to **paste a company statement manually when automatic scraping fails**, so that **I can still complete an analysis even if the website has anti-scraping protections**.

**Acceptance Criteria:**
- [ ] If scraping fails, the UI automatically switches to manual input — I am not left on a blank or error screen
- [ ] A clear message explains why the switch happened (page not found vs. access blocked)
- [ ] A text area is provided for pasting content
- [ ] PDF upload is available as an alternative
- [ ] Submitting manual content continues the analysis identically to the automated path

---

## Epic 2 — Analysis Pipeline

### US-05 See the Analysis Running in Real Time

> As a **conscious consumer**, I want to **watch the analysis progress step by step**, so that **I know the system is working and I understand what it is checking**.

**Acceptance Criteria:**
- [ ] Five labelled pipeline steps shown in sequence
- [ ] Each step progresses from pending → running (animated) → done
- [ ] The active step shows a progress bar and a descriptive detail line
- [ ] I never see a blank or frozen screen

---

### US-06 See Live Signals Building Toward a Verdict

> As an **ESG investor**, I want to **see the risk score and evidence count building in real time**, so that **I get a sense of the verdict before the analysis completes**.

**Acceptance Criteria:**
- [ ] Risk score counter animates from 0 toward the final value
- [ ] Confidence percentage, evidence sources, and contradictions counters all animate
- [ ] Contradiction counter turns red when greater than zero
- [ ] Live query log shows what external sources are being contacted

---

### US-07 Retry After a Timeout

> As a **demo presenter**, I want to **retry an analysis that timed out with one click**, so that **I can recover from a slow API response without reloading the page**.

**Acceptance Criteria:**
- [ ] If analysis exceeds 60 seconds, a timeout message appears
- [ ] A "Retry →" button re-triggers the full analysis
- [ ] The pipeline animation resets and starts again

---

## Epic 3 — Credibility Report

### US-08 Read the Risk Verdict at a Glance

> As an **ESG investor**, I want to **see a single clear risk score with a visual indicator**, so that **I can make an immediate judgement before reading the detail**.

**Acceptance Criteria:**
- [ ] Score (0–100) prominently displayed at the top of the report
- [ ] Score visualised as one of: arc gauge, banded thermometer, or credit-rating letter
- [ ] Risk level label shown: Low / Medium / High Risk
- [ ] Colour communicates risk: green, amber, red

---

### US-09 Understand How the Score Was Calculated

> As a **regulator**, I want to **see the five individual dimension scores that make up the total**, so that **I can understand which specific aspects of the claim are most problematic**.

**Acceptance Criteria:**
- [ ] All five dimensions shown with individual scores (x/20)
- [ ] Bar fill colour reflects severity
- [ ] Descriptive label and gloss text explain each dimension
- [ ] Dimension breakdown is clearly separated from the total score

---

### US-10 Read the Three Specific Risk Findings

> As a **journalist**, I want to **see exactly which claims are flagged and why**, so that **I can reference specific findings in my reporting with confidence**.

**Acceptance Criteria:**
- [ ] Three flag cards displayed, one per highest-risk dimension
- [ ] Each flag shows: type, severity badge, 1–2 sentence description, source citation
- [ ] Left border colour communicates severity
- [ ] Source is clearly attributed and readable

---

### US-11 Read the AI Summary

> As a **general public user**, I want to **read a plain-language summary of the overall verdict**, so that **I can understand the situation without interpreting scores or individual flags**.

**Acceptance Criteria:**
- [ ] A 100–150 word summary paragraph displayed
- [ ] Language is clear and avoids excessive jargon
- [ ] Summary reflects the actual flags and score — not a generic statement

---

### US-12 Drill Into Evidence Sources

> As a **researcher**, I want to **open the full evidence trail and click through each source**, so that **I can verify the AI's reasoning and follow up on specific documents**.

**Acceptance Criteria:**
- [ ] Top 5 evidence sources shown inline in the report
- [ ] "Open full trail" link opens the Evidence Drawer
- [ ] Each source shows: kind, title, organisation, date, verbatim quote, weight score
- [ ] "Open source ↗" navigates to the original URL
- [ ] "Cite this source" copies a formatted citation to the clipboard

---

### US-13 Export the Report as a PDF

> As an **ESG investor**, I want to **download the report as a PDF**, so that **I can share it with colleagues in meetings or internal briefings**.

**Acceptance Criteria:**
- [ ] "Export PDF ↓" button available in the report toolbar
- [ ] Browser print dialog opens with a clean print layout
- [ ] All navigation chrome is hidden in print view
- [ ] Report content renders cleanly across pages

---

### US-14 Copy a Report Citation

> As a **journalist**, I want to **copy a formatted citation of the report**, so that **I can properly attribute GreenCheck findings in my article**.

**Acceptance Criteria:**
- [ ] "Cite ⌘C" button copies a structured citation string
- [ ] Toast confirmation shown after copy
- [ ] Individual sources also have a "Cite this source" action in the Evidence Drawer

---

## Epic 4 — Company Portfolio

### US-15 View a Company's Full Claim Portfolio

> As an **ESG analyst**, I want to **see all analysed claims for a company in one place**, so that **I can assess patterns across multiple statements rather than just one**.

**Acceptance Criteria:**
- [ ] All claims listed with headline, quote, dimension bars, and risk score
- [ ] Filterable by risk band (All / High / Medium / Low)
- [ ] Sortable by score
- [ ] Top flag preview shown per claim without opening the full report

---

### US-16 Compare the Company Against Sector Peers

> As an **institutional investor**, I want to **see how this company's risk score compares to sector peers**, so that **I can understand relative ESG credibility, not just an absolute number**.

**Acceptance Criteria:**
- [ ] Peer league table showing rank, name, ticker, risk score, mini bar
- [ ] Current company highlighted with "YOU" indicator
- [ ] Sorted by risk score descending

---

### US-17 See the Risk Distribution Across Claims

> As an **ESG analyst**, I want to **see a breakdown of how many claims fall into each risk band**, so that **I can understand the overall risk profile of a company's communications**.

**Acceptance Criteria:**
- [ ] Donut chart with three segments: High, Medium, Low
- [ ] Centre shows total claim count
- [ ] Legend shows count per band
- [ ] 12-month risk trend shown as a bar sparkline

---

## Epic 5 — Watchlist & Navigation

### US-18 Monitor Multiple Companies

> As an **ESG analyst**, I want to **maintain a watchlist of companies with live risk scores**, so that **I can track changes across my coverage universe without running individual searches**.

**Acceptance Criteria:**
- [ ] Watchlist table shows all monitored companies with risk score and delta
- [ ] Delta colour-coded: red (increasing risk), green (decreasing)
- [ ] "Analyse →" action per row available

---

### US-19 Navigate Quickly With the Command Palette

> As a **power user**, I want to **press ⌘K and search for any company, claim, or action**, so that **I can navigate the entire application without using my mouse**.

**Acceptance Criteria:**
- [ ] ⌘K opens the command palette from anywhere in the app
- [ ] Results grouped: Companies, Claims, Actions
- [ ] ↑↓ keyboard navigation; Enter to select; Esc to close
- [ ] Empty state shown when no results match the query

---

### US-20 Browse My Analysis History

> As a **returning user**, I want to **see all my previous analyses in a list**, so that **I can reopen any past report without re-running the analysis**.

**Acceptance Criteria:**
- [ ] Reports screen lists all completed analyses with claim ID, headline, score, and timestamp
- [ ] "Open →" navigates directly to the saved report
- [ ] "PDF ↓" triggers export for that report

---

## User Story Summary

| ID | Story | Epic | Priority |
|----|-------|------|----------|
| US-01 | Search for a Company | Entry | 🔴 Must |
| US-02 | Switch Between Input Modes | Entry | 🔴 Must |
| US-03 | Use Quick-Access Chips | Entry | 🟡 Should |
| US-04 | Provide Content Manually | Entry | 🔴 Must |
| US-05 | See the Analysis Running | Pipeline | 🔴 Must |
| US-06 | See Live Signals Building | Pipeline | 🟡 Should |
| US-07 | Retry After a Timeout | Pipeline | 🔴 Must |
| US-08 | Read the Risk Verdict | Report | 🔴 Must |
| US-09 | Understand Score Calculation | Report | 🔴 Must |
| US-10 | Read the Three Risk Findings | Report | 🔴 Must |
| US-11 | Read the AI Summary | Report | 🔴 Must |
| US-12 | Drill Into Evidence Sources | Report | 🟡 Should |
| US-13 | Export as PDF | Report | 🟡 Should |
| US-14 | Copy a Citation | Report | 🟢 Could |
| US-15 | View Full Claim Portfolio | Portfolio | 🟡 Should |
| US-16 | Compare Against Peers | Portfolio | 🟡 Should |
| US-17 | See Risk Distribution | Portfolio | 🟡 Should |
| US-18 | Monitor Multiple Companies | Watchlist | 🟡 Should |
| US-19 | Navigate With Command Palette | Navigation | 🟡 Should |
| US-20 | Browse Analysis History | Navigation | 🟡 Should |
