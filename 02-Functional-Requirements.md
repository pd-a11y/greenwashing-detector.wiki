# Functional Requirements

## Overview

This document defines the functional scope of the Greenwashing Detector. Features are categorised by priority to reflect realistic delivery within a 48-hour hackathon timeline, ensuring the core demo remains deliverable regardless of time constraints. The Must Have tier represents the non-negotiable minimum; Should Have and Could Have items are pursued only once the core is stable.

## Priority Levels

| Label | Meaning |
|-------|---------|
| 🔴 Must Have | Core demo functionality — without this, the product cannot be demonstrated |
| 🟡 Should Have | Value-adding features — implement if time allows |
| 🟢 Could Have | Nice-to-have — cut if time is tight |

---

## FR-01 Company Search & Input

| Field | Details |
|-------|---------|
| Priority | 🔴 Must Have |
| Description | User enters a company name on the home page to trigger the analysis pipeline |

**Acceptance Criteria:**
- A clearly visible search input field is present on the home page
- Submitting an empty input displays a validation message and does not send a request
- After submission, the page enters a loading state with a progress indicator

---

## FR-02 Automated Content Scraping

| Field | Details |
|-------|---------|
| Priority | 🔴 Must Have |
| Description | The system automatically retrieves ESG-related public content for the target company |

**Acceptance Criteria:**
- Attempts to scrape the company's official ESG / sustainability web page
- Attempts to download any publicly available sustainability PDF reports
- Automatically triggers the fallback mechanism (FR-03) if scraping fails

---

## FR-03 Manual Input Fallback

| Field | Details |
|-------|---------|
| Priority | 🔴 Must Have |
| Description | When automated scraping fails, the user can manually provide content for analysis |

**Acceptance Criteria:**
- Page automatically switches to manual input mode when scraping fails
- A text area is provided for the user to paste company statement content
- A PDF upload option is available (PDF format only, ≤10MB)
- Submitting manual content continues the analysis pipeline seamlessly

---

## FR-04 External Data Enrichment

| Field | Details |
|-------|---------|
| Priority | 🟡 Should Have |
| Description | The system automatically queries external data sources to enrich the AI analysis |

**Acceptance Criteria:**
- Queries NewsAPI for negative news related to the company (past 12 months)
- Queries the CDP public database for the company's carbon emissions records
- Query results are passed as additional context to the AI analyser

---

## FR-05 AI Analysis & Scoring

| Field | Details |
|-------|---------|
| Priority | 🔴 Must Have |
| Description | Calls the Claude API to analyse content and return a structured scored result |

**Acceptance Criteria:**
- Outputs a greenwashing risk score (0–100; higher = greater risk)
- Identifies and lists specific risk flags (e.g. vague claims, data contradictions, negative news)
- Outputs an overall analysis summary (100–150 words)
- Result is returned as structured JSON for frontend rendering

---

## FR-06 Report Display Page

| Field | Details |
|-------|---------|
| Priority | 🔴 Must Have |
| Description | Analysis results are presented in a clear, visual format |

**Acceptance Criteria:**
- Displays company name and analysis timestamp
- Visualises risk score using a gauge or ring chart
- Lists all risk flags, each with a supporting evidence description
- Displays the AI-generated summary paragraph
- Displays a list of data sources

---

## FR-07 PDF Report Export

| Field | Details |
|-------|---------|
| Priority | 🟡 Should Have |
| Description | Users can download the analysis report as a PDF file |

**Acceptance Criteria:**
- A "Download Report" button is available on the report page
- PDF includes the score, risk flags, summary, and data sources
- File naming format: `CompanyName_greenwashing_report.pdf`
- PDF is generated within 10 seconds

---

## FR-08 Analysis History

| Field | Details |
|-------|---------|
| Priority | 🟢 Could Have |
| Description | Previously analysed companies are saved and displayed |

**Acceptance Criteria:**
- Home page displays a list of recently analysed companies (up to 10 entries)
- Each entry shows company name, score, and analysis timestamp
- Clicking an entry navigates directly to the saved report
- No login or registration required

---

## Feature Scope Summary

```
🔴 Must Have (Core Demo)
  FR-01  Company Search & Input
  FR-02  Automated Content Scraping
  FR-03  Manual Input Fallback
  FR-05  AI Analysis & Scoring
  FR-06  Report Display Page

🟡 Should Have (Value-Adding)
  FR-04  External Data Enrichment
  FR-07  PDF Report Export

🟢 Could Have (Time Permitting)
  FR-08  Analysis History
```
