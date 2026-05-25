# User Stories

## Overview

This document captures the functional requirements from the perspective of the end user. Each story describes a specific goal a user wants to achieve and the criteria that must be met for that goal to be considered complete. User stories serve as the basis for frontend development and acceptance testing.

## Format

Each user story follows this structure:
> As a **[user type]**, I want to **[do something]**, so that **[I can achieve a goal]**.

Acceptance criteria (AC) define when a story is considered complete.

---

## Epic 1: Analysis Flow

### US-01 Search for a Company

> As a **consumer**, I want to **enter a company name and trigger an analysis**, so that **I can find out whether the company is greenwashing without having to gather information myself**.

**Acceptance Criteria:**
- [ ] A prominent search input field is visible on the home page
- [ ] Clicking submit with an empty field shows a validation message and does not send a request
- [ ] After submission, the page enters a loading state with a progress message

---

### US-02 View Analysis Progress

> As a **consumer**, I want to **see a progress indicator while waiting for the analysis**, so that **I know the system is working and the page has not frozen**.

**Acceptance Criteria:**
- [ ] A loading animation or step-by-step progress indicator is shown after submission (e.g. Fetching content → Analysing → Generating report)
- [ ] If the process exceeds 60 seconds, a timeout message is shown with a retry button

---

### US-03 Provide Content Manually

> As a **researcher**, I want to **paste company statements manually when automatic scraping fails**, so that **I can still complete the analysis even if the website has anti-scraping measures**.

**Acceptance Criteria:**
- [ ] The page automatically switches to manual input mode when scraping fails
- [ ] A text area is provided for pasting content
- [ ] A PDF upload option is available (PDF only, ≤10MB)
- [ ] Submitting manual content continues the analysis flow with an experience identical to the automated path

---

## Epic 2: Report Viewing

### US-04 View the Risk Score

> As an **ESG investor**, I want to **see a clear, visual risk score**, so that **I can quickly determine whether this company warrants further investigation**.

**Acceptance Criteria:**
- [ ] The report page prominently displays a risk score from 0 to 100
- [ ] The score is presented visually (e.g. a ring chart or gauge)
- [ ] The score is accompanied by a risk level label (Low Risk / Medium Risk / High Risk)

---

### US-05 View Specific Evidence

> As a **journalist**, I want to **see the specific risk flags identified by the AI along with their sources**, so that **I can cite evidence-backed findings in my reporting**.

**Acceptance Criteria:**
- [ ] The report lists at least 3 risk flags
- [ ] Each flag includes a description of the issue (e.g. Vague Claims / Data Contradiction / Lack of Certification)
- [ ] A list of data sources is displayed (company website, news links, CDP database)

---

### US-06 Read the Analysis Summary

> As a **consumer**, I want to **read a plain-language summary**, so that **I can understand the overall situation without reading through every individual flag**.

**Acceptance Criteria:**
- [ ] The report includes a 100–150 word AI-generated summary
- [ ] The summary uses clear, accessible language and avoids excessive jargon

---

## Epic 3: Report Export

### US-07 Download a PDF Report

> As an **ESG investor**, I want to **export the report as a PDF**, so that **I can share it with colleagues in meetings or internal briefings**.

**Acceptance Criteria:**
- [ ] A "Download Report" button is available on the report page
- [ ] The PDF includes the score, risk flags, summary, and data sources
- [ ] File naming format: `CompanyName_greenwashing_report.pdf`
- [ ] The PDF is generated within 10 seconds

---

## Epic 4: History (Could Have)

### US-08 View Analysis History

> As a **frequent researcher**, I want to **see previously analysed companies on the home page**, so that **I can revisit results without searching again**.

**Acceptance Criteria:**
- [ ] The home page displays a list of recently analysed companies (up to 10 entries)
- [ ] Each entry shows the company name, score, and analysis timestamp
- [ ] Clicking an entry navigates directly to the saved report
- [ ] No login required; based on database records

---

## User Story Summary

| ID | Story | Epic | Priority |
|----|-------|------|----------|
| US-01 | Search for a Company | Analysis Flow | 🔴 Must |
| US-02 | View Analysis Progress | Analysis Flow | 🔴 Must |
| US-03 | Provide Content Manually | Analysis Flow | 🔴 Must |
| US-04 | View the Risk Score | Report Viewing | 🔴 Must |
| US-05 | View Specific Evidence | Report Viewing | 🔴 Must |
| US-06 | Read the Analysis Summary | Report Viewing | 🔴 Must |
| US-07 | Download a PDF Report | Report Export | 🟡 Should |
| US-08 | View Analysis History | History | 🟢 Could |
