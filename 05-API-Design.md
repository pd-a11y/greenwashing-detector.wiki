# API Design

## Overview

This document specifies the HTTP API contract between the frontend and the backend. It defines all available endpoints, their expected inputs and outputs, and the polling logic used to handle asynchronous analysis jobs. This document is the primary reference for both frontend and backend developers to ensure consistent integration.

## Conventions

| Item | Detail |
|------|--------|
| Base URL (local) | `http://localhost:8000` |
| Base URL (production) | `[To be filled after deployment]` |
| Data format | JSON |
| Character encoding | UTF-8 |
| Error format | Unified: `{ "error": "error message" }` |

---

## Endpoints

### POST `/api/analyze`

Triggers a greenwashing analysis for a given company.

**Request Body:**

```json
{
  "company_name": "Shell",
  "manual_content": null
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `company_name` | string | ✅ | Company name |
| `manual_content` | string | ❌ | User-provided content, used when automatic scraping fails |

**Success Response `202 Accepted`:**

```json
{
  "job_id": "a1b2c3d4",
  "status": "processing",
  "message": "Analysis started"
}
```

**Error Responses:**

| Status | Reason |
|--------|--------|
| `400` | `company_name` is empty |
| — | The service never intentionally returns 5xx; infrastructure failures degrade to the unified `{ "error": ... }` envelope or cached/mock results (NFR-09) |

---

### GET `/api/report/{job_id}`

Poll for the analysis result.

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `job_id` | string | Job ID returned by `/api/analyze` |

**Analysis In Progress `200 OK`:**

```json
{
  "job_id": "a1b2c3d4",
  "status": "processing",
  "step": "Fetching company content..."
}
```

**Analysis Complete `200 OK`:**

```json
{
  "job_id": "a1b2c3d4",
  "status": "completed",
  "fail_reason": null,
  "company_name": "Shell",
  "completed_at": "2026-06-20T14:32:00Z",
  "score": 78,
  "risk_level": "High Risk",
  "riskLevel": "High Risk",
  "summary": "Shell's sustainability claims present a high greenwashing risk...",
  "dimension_scores": { "specificity": 15, "data_consistency": 18,
    "third_party_certification": 14, "negative_news": 19,
    "greenwashing_language": 12 },
  "dimensionScores": { "specificity": 15, "data_consistency": 18,
    "third_party_certification": 14, "negative_news": 19,
    "greenwashing_language": 12 },
  "flags": [
    {
      "type": "Data Contradiction",
      "severity": "high",
      "description": "Company claims a 15% reduction in carbon emissions, but verified data shows an 8.5% reduction over the same period.",
      "source": "EU ETS Union Registry 2024"
    }
  ],
  "evidence": [
    {
      "id": "E-01",
      "kind": "Filing",
      "title": "EU ETS Union Registry — verified emissions",
      "org": "EU ETS Union Registry",
      "date": "2024-04-30",
      "url": "https://climate.ec.europa.eu/...",
      "quote": "Verified Scope 1 installations data shows an 8.5% reduction...",
      "reliability": 0.90,
      "recency": 0.65,
      "relevance": 0.95,
      "weight": 0.87
    }
  ],
  "sources": ["https://climate.ec.europa.eu/..."]
}
```

Field conventions:

| Convention | Detail |
|------------|--------|
| Dual casing | Scoring fields are emitted in both `snake_case` and `camelCase` (`risk_level`/`riskLevel`, `dimension_scores`/`dimensionScores`) — the web-service normaliser guarantees both |
| `flags[].severity` | Always present: `high` \| `medium` \| `low`; inferred from flag type when the model omits it |
| `evidence[]` | Always **object-shaped** (legacy string arrays are coerced at the web-service); each object carries the M5 weight components `reliability` / `recency` / `relevance` (see wiki 10 · Weight Component Schema) |
| `sources` | Derived legacy convenience field: the URLs of the evidence objects |

**Analysis Failed `200 OK`:**

```json
{
  "job_id": "a1b2c3d4",
  "status": "failed",
  "fail_reason": "scraping_blocked"
}
```

**`fail_reason` values:**

| Value | Job status | Meaning | Frontend behaviour |
|-------|-----------|---------|--------------------|
| `scraping_not_found` | `failed` | No ESG page found in search results | Manual-input UI, "not found" copy |
| `scraping_blocked` | `failed` | Page found but inaccessible, snippets too thin | Manual-input UI, "blocked" copy |
| `analysis_failed` | `failed` | AI scoring pipeline failed on all layers | Falls back to template / retry |
| `scraping_snippet_fallback` | **`completed`** | Page inaccessible, analysis ran on search-result snippets | Honest "degraded source" banner on the finished report — **not** a failure; never triggers manual input |

> A `completed` job **may carry a non-null `fail_reason`** — the snippet marker is a data-quality note that coexists with success. Frontend code must branch on `status` first.

**Unknown job `200 OK`:**

```json
{ "error": "Job not found" }
```

> Deliberate contract: per NFR-09 the public API never returns hard 4xx/5xx for
> this path. Polling clients treat the `error` envelope as "not ready / not
> found" and decide locally. (Earlier drafts specified `404` — the unified
> envelope above is authoritative.)

**Resilience (NFR-09):** if the web-service's database read finds nothing for
an in-flight job (e.g. Supabase outage prevented the analysis-service write),
the web-service transparently falls back to the analysis-service's in-memory
relay (`GET {ANALYSIS_SERVICE_URL}/result/{job_id}`, internal-only endpoint)
before answering. A finished report therefore reaches the user even when no
database write ever landed.

---

### GET `/api/report/{job_id}/pdf`

Download the analysis report as a PDF file.

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `job_id` | string | Job ID of a completed analysis |

**Success Response `200 OK`:**

```
Content-Type: application/pdf
Content-Disposition: attachment; filename="Shell_greenwashing_report.pdf"
```

**Not ready / unknown `200 OK`:**

```json
{ "error": "Report not ready" }
```

Same unified-envelope rule as `/api/report/{job_id}` — the PDF route returns
the JSON envelope (HTTP 200) until the job is `completed`.

---

### GET `/api/history`

Retrieve the list of recently analysed companies.

**Success Response `200 OK`:**

```json
{
  "results": [
    {
      "job_id": "a1b2c3d4",
      "company_name": "Shell",
      "score": 78,
      "risk_level": "High Risk",
      "completed_at": "2026-06-20T14:32:00Z"
    },
    {
      "job_id": "e5f6g7h8",
      "company_name": "Patagonia",
      "score": 21,
      "risk_level": "Low Risk",
      "completed_at": "2026-06-20T13:10:00Z"
    }
  ]
}
```

---

## Score & Risk Level Definitions

| Score Range | Risk Level | Meaning |
|-------------|------------|---------|
| 0 – 30 | 🟢 Low Risk | Claims are broadly consistent with data; no significant greenwashing detected |
| 31 – 60 | 🟡 Medium Risk | Some vague claims or minor data discrepancies present |
| 61 – 100 | 🔴 High Risk | Clear contradictions or materially misleading claims identified |

---

## Frontend Polling Logic

```
POST /api/analyze
    ↓ Returns job_id
Every 3 seconds: GET /api/report/{job_id}
    ↓ status === "processing"  → Continue polling, update progress message
    ↓ status === "completed"   → Navigate to report page
    ↓ status === "failed"      → Show manual input fallback screen
    ↓ Exceeds 60 seconds       → Show timeout message, allow retry
```
