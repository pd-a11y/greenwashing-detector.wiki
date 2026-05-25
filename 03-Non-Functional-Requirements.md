# Non-Functional Requirements

## Overview

This document defines the quality standards the Greenwashing Detector must meet beyond its core features. Given the constraints of a 48-hour hackathon, requirements are scoped to what is meaningful and achievable — with particular emphasis on reliability and fault tolerance, since a failed demo is the worst possible outcome on presentation day.

## NFR-01 Performance

| Metric | Requirement |
|--------|-------------|
| Analysis response time (auto scraping) | Report delivered within 60 seconds |
| Analysis response time (manual input) | Report delivered within 30 seconds |
| Page initial load | Completed within 3 seconds |
| PDF export generation | Completed within 10 seconds |

---

## NFR-02 Usability

| Metric | Requirement |
|--------|-------------|
| Browser compatibility | Latest versions of Chrome, Edge, and Firefox |
| Responsive design | Desktop-optimised (primary demo scenario) |
| Error messaging | All errors must be displayed in user-friendly language; raw technical errors must not be exposed |
| Loading states | All asynchronous operations must display a loading animation or progress indicator |

---

## NFR-03 Reliability

| Metric | Requirement |
|--------|-------------|
| Scraping failure handling | Fallback must be triggered automatically; the application must not crash or show a blank screen |
| Input validation | Both frontend and backend must validate inputs to prevent empty submissions or malformed data |

### AI API Fault Tolerance

Given that AI APIs may become unavailable during periods of high demand, the system implements a three-layer fault tolerance strategy:

**Layer 1 — Multi-Model Fallback**
```
Call Claude API
    ↓ Failure / Timeout
Call Gemini API (fallback)
    ↓ Failure / Timeout
Display user-friendly error message + allow retry
```

**Layer 2 — Cached Results for Popular Companies**
- Pre-analyse at least 5 well-known companies before the demo (e.g. Shell, H&M, Patagonia)
- Persist results to the database
- Return cached results immediately for previously analysed companies without re-calling the API

**Layer 3 — Mock Mode**
- Backend supports an environment variable `USE_MOCK=true`
- When enabled, bypasses all real API calls and returns a pre-defined example report
- For emergency use only; not part of the normal flow

---

## NFR-04 Security

| Metric | Requirement |
|--------|-------------|
| API key management | All API keys (Claude, Gemini, NewsAPI) must be stored in environment variables and must never be committed to the repository |
| User data | The application does not collect personal user information; no login or registration is required |
| PDF upload restriction | Uploaded files must be limited to PDF format and must not exceed 10MB |

---

## NFR-05 Maintainability

| Metric | Requirement |
|--------|-------------|
| Code structure | Frontend and backend are separated; modules are organised by responsibility (scraper / enricher / analyzer are independent) |
| Environment configuration | An `.env.example` file must list all required environment variables |
| README | The project README must include local setup steps; anyone who clones the repository should be able to run the project within 10 minutes |

---

## NFR-06 Deployment

| Metric | Requirement |
|--------|-------------|
| Frontend | Deployed to Vercel; a public URL must be available for judges |
| Backend | Deployed to Railway; free tier is sufficient for demo purposes |
| Demo environment | Services must be verified as accessible before demo day |

---

## Summary

```
Performance     Analysis ≤60s, page load ≤3s
Usability       Major browser support, friendly error messages
Reliability     Fallback at every failure point, no blank screens
Security        API keys never committed, no user data collected
Maintainability Clear module separation, complete README
Deployment      Vercel + Railway, verified before demo day
```
