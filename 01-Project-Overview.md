# Project Overview

## Overview

This document establishes the foundation of the GreenCheck project. It defines the problem being addressed, the users the product serves, and the core value it delivers. All subsequent design and technical decisions in this wiki trace back to the goals outlined here.

---

## Basic Information

| Field | Details |
|-------|---------|
| Project Name | GreenCheck |
| Team Name | `[TBD]` |
| Hackathon | ImagineHack 2026 |
| Theme | A Sustainable Tomorrow |
| Date | 19–21 June 2026, Taylor's University |
| Team Size | 3 members |

---

## Problem Statement

Companies increasingly publish sustainability and ESG (Environmental, Social, Governance) claims across their marketing materials, annual reports, and public communications. However, many of these claims are vague, unverifiable, or outright misleading — a practice widely known as **greenwashing**.

The EU Green Claims Directive 2024 now prohibits such claims, yet enforcement is reactive. Consumers, investors, and journalists currently lack a fast, accessible tool to verify whether a company's sustainability claims are credible or deceptive before the harm is done.

---

## Proposed Solution

An AI-powered web application that automatically analyses a company's sustainability claims and produces a credibility report containing:

- A **greenwashing risk score** (0–100) across five dimensions aligned to TCFD, GRI, EU Taxonomy, and the EU Green Claims Directive
- Specific **risk flags with supporting evidence** traceable to real external sources
- A ranked **evidence trail** with source citations and relevance weights
- A **downloadable PDF report**

---

## Target Users

| User Type | Pain Point | How GreenCheck Helps |
|-----------|-----------|----------------------|
| ESG Investors | Need to verify company claims before committing capital | Structured score with five-dimension breakdown and regulatory standard references |
| Conscious Consumers | Want to support genuinely sustainable brands | Simple, readable analysis with plain-language summary |
| Journalists / Researchers | Manual fact-checking is time-consuming | Automated evidence aggregation with citable sources and verbatim quotes |
| Regulators / Compliance Officers | Need to surface potential violations | Flag cards with severity ratings and traceable regulatory source citations |

---

## Core Value Proposition

> "Not just another AI chatbot — an automated ESG fact-checking engine that pulls real data, cross-references it against company claims using recognised reporting standards, and delivers a structured, evidence-backed credibility report in seconds."

---

## Out of Scope

- Financial advisory or investment recommendations
- Comprehensive professional ESG audits
- Real-time live data tracking

---

## Demo Success Criteria

- [ ] User enters a company name and receives a complete report within 60 seconds
- [ ] Report includes score, five dimension bars with standard reference tags, three flag cards, AI summary, evidence trail with real sources
- [ ] Evidence Drawer shows full source detail including verbatim quotes and weight scores
- [ ] PDF export renders a clean, printable layout
- [ ] All five pre-cached companies (Shell, H&M, Patagonia, Tesla, BP) return results even when both AI APIs are unavailable
