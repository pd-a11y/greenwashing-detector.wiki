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
| `500` | Internal server error |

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
  "company_name": "Shell",
  "completed_at": "2026-06-20T14:32:00Z",
  "score": 78,
  "risk_level": "High Risk",
  "summary": "Shell's sustainability claims present a high greenwashing risk...",
  "flags": [
    {
      "type": "Data Contradiction",
      "description": "Company claims a 15% reduction in carbon emissions, but CDP data shows a 3% increase over the same period.",
      "source": "CDP Database 2023"
    },
    {
      "type": "Vague Claims",
      "description": "Report relies heavily on phrases such as 'committed to' and 'striving towards' with no defined timelines.",
      "source": "Shell Official ESG Page"
    },
    {
      "type": "Negative News",
      "description": "Reuters reported in 2024 that Shell was investigated by Dutch regulators over misleading carbon-neutral advertising.",
      "source": "Reuters, 2024-03-12"
    }
  ],
  "sources": [
    "https://www.shell.com/sustainability",
    "CDP Public Database",
    "Reuters 2024-03-12"
  ]
}
```

**Analysis Failed `200 OK`:**

```json
{
  "job_id": "a1b2c3d4",
  "status": "failed",
  "fail_reason": "scraping_failed",
  "message": "Unable to automatically retrieve content. Please provide it manually."
}
```

**Error Responses:**

| Status | Reason |
|--------|--------|
| `404` | `job_id` does not exist |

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

**Error Responses:**

| Status | Reason |
|--------|--------|
| `404` | Report does not exist or analysis is not yet complete |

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
