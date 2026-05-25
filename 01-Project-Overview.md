# Project Overview

## Overview

This document establishes the foundation of the Greenwashing Detector project. It defines the problem being addressed, the users the product serves, and the core value it delivers. All subsequent design and technical decisions in this wiki trace back to the goals outlined here.

## Basic Information

| Field | Details |
|-------|---------|
| Project Name | `[TBD]` |
| Team Name | `[TBD]` |
| Hackathon | ImagineHack 2026 |
| Theme | A Sustainable Tomorrow |
| Date | 19–21 June 2026, Taylor's University |
| Team Size | 3 members |

---

## Problem Statement

Companies increasingly publish sustainability and ESG (Environmental, Social, Governance) claims across their marketing materials, annual reports, and public communications. However, many of these claims are vague, unverifiable, or outright misleading — a practice widely known as **greenwashing**.

Consumers, investors, and journalists currently lack a fast, accessible tool to verify whether a company's sustainability claims are credible or deceptive.

---

## Proposed Solution

An AI-powered web application that automatically analyses a company's sustainability claims and produces a credibility report containing:

- A **greenwashing risk score** (0–100)
- Specific **risk flags with supporting evidence**
- Cross-referenced data from public sources (news, emissions databases)
- A **downloadable PDF report**

---

## Target Users

| User Type | Pain Point | How We Help |
|-----------|-----------|-------------|
| ESG Investors | Need to verify company claims before committing capital | Quick credibility score backed by evidence |
| Conscious Consumers | Want to support genuinely sustainable brands | Simple, readable analysis report |
| Journalists / Researchers | Manual fact-checking is time-consuming and resource-intensive | Automated evidence aggregation |

---

## Core Value Proposition

> "Not just another AI chatbot — an automated ESG fact-checking engine that pulls real data, cross-references it against company claims, and delivers structured evidence in seconds."

---

## Out of Scope

- Financial advisory or investment recommendations
- Comprehensive professional ESG audits
- Real-time live data tracking

---

## Demo Success Criteria

- [ ] User inputs a company name and receives a report within 60 seconds
- [ ] Report includes a score, at least 3 evidence-backed flags, and a summary
- [ ] Fallback works: user can paste content manually if scraping fails
- [ ] Report is exportable as PDF
