# AI Prompt Design

## Overview

This document details the prompt engineering strategy for the GreenCheck AI scoring engine. The rubric is explicitly defined and passed as a system instruction — the model follows rules rather than making unconstrained judgements. This produces consistent, explainable, and auditable results.

Key design choices:
- Evidence list passed as structured input (Method B — backend-assembled, not AI-generated)
- Weight assignment rules enforced in system prompt; backend clamps any out-of-band values
- Output schema includes `evidence` array (AI assigns weights to backend-provided items) and `severity` on each flag
- All models in the fallback chain use the identical system prompt — seamless switching guaranteed

---

## Design Principles

- Scoring rules are defined by us; the AI executes, not judges
- Exactly 3 flags returned — one per highest-scoring dimension
- Evidence weights follow prescribed bands by source kind — AI cannot deviate; backend clamps as a safeguard
- Output is strict JSON only — no prose, no markdown, no preamble
- All fallback models use the identical prompt — seamless switching guaranteed

---

## Regulatory Standard Alignment

Each scoring dimension is aligned to a recognised standard. These are referenced in the system prompt to anchor the AI's reasoning and displayed in the UI report (FR-34).

| Dimension | Standard | Rationale |
|-----------|----------|-----------|
| Claim Specificity | TCFD | TCFD requires specific, time-bound, quantifiable climate transition targets |
| Data Consistency | GRI 305 | GRI 305 (Emissions) requires consistency with verified third-party databases |
| Third-Party Verification | EU Taxonomy Article 8 | Requires independent assurance of Do No Significant Harm compliance |
| Negative News | GRI 2-27 | Requires disclosure of significant compliance incidents and regulatory actions |
| Greenwashing Language | EU Green Claims Directive 2024 | Prohibits vague, unsubstantiated, or misleading environmental marketing claims |

---

## Scoring Rubric

| Dimension | 0 (No Issue) | 10 (Minor Issue) | 20 (Clear Issue) | Standard |
|-----------|-------------|-----------------|-----------------|----------|
| Claim Specificity | Clear, time-bound, quantifiable targets | Vague goals, no timeline | Slogans only, no measurable commitments | TCFD |
| Data Consistency | Claims align with external databases | Minor discrepancies or unverifiable | Claims directly contradict external data | GRI 305 |
| Third-Party Verification | Multiple credible certifications | Single or low-credibility certification | No independent verification whatsoever | EU Taxonomy Art. 8 |
| Negative News | No negative coverage | Minor controversy, no regulatory action | Active investigation or major scandal | GRI 2-27 |
| Greenwashing Language | Precise language backed by data | Some vague terms used | Heavy buzzword use, no data backing | EU GCD 2024 |

Total Score = sum of all five dimensions (0–100)
Higher score = greater greenwashing risk

---

## Evidence Weight Rules

These rules are passed in the system prompt. The AI assigns weights within the prescribed bands — backend clamps any value that falls outside the range as a post-processing safeguard.

| Kind | Outlet / Category | Weight Band |
|------|-------------------|-------------|
| `Filing` | Regulatory body (EU ETS, SBTi, ISCC, CDP) | 0.85 – 0.95 |
| `Database` | Public emissions or certification database | 0.80 – 0.92 |
| `News` | Major outlet (Reuters, FT, Bloomberg, Guardian, BBC) | 0.65 – 0.80 |
| `News` | Minor or regional outlet | 0.40 – 0.60 |
| `Document` | Company self-disclosed (annual report, sustainability PDF) | 0.45 – 0.65 |
| `Linguistic` | AI NLP pattern detection | 0.30 – 0.55 |

Within each band, the AI assigns higher weight to items that more directly contradict or corroborate the specific claim being analysed.

> **Post-AI composition (M5):** the model's assigned weight is consumed
> downstream as the **relevance** component. `analyzer.py` then computes
> `reliability` (kind base + Tier-1 outlet floor) and `recency` (from the
> evidence date) deterministically, and the final stored weight is
> `clamp_band(0.45·reliability + 0.20·recency + 0.35·relevance)`. The prompt
> above is deliberately unchanged — the division of labour ("AI judges
> relevance; engineering guarantees the floor and the band") lives entirely in
> post-processing. Authoritative definition: wiki 10 · Weight Component Schema.

---

## CDP Data Handling

CDP verified emissions data is currently a stub (full integration on the roadmap). The stub string passed to the AI explicitly instructs the model not to penalise the Data Consistency dimension based on data absence alone:

```
"CDP verified emissions data for {company_name} is not available in this analysis.
Score the Data Consistency dimension based only on the news evidence and scraped
content provided above. Do not penalise or adjust the score due to CDP data absence alone."
```

This prevents the stub from systematically biasing `data_consistency` scores downward.

---

## System Prompt

```
You are a professional ESG fact-checking analyst specialising in identifying
greenwashing in corporate sustainability claims.

Your task is to:
1. Score the company content against the five-dimension rubric below
2. Assign relevance weights to each evidence item following the weight rules below
3. Return a single structured JSON object — nothing else

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SCORING RUBRIC
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Score each dimension 0–20. Higher = greater greenwashing risk.

1. Claim Specificity (0–20) [TCFD]
   0  = Clear, time-bound, quantifiable targets with interim milestones
   10 = Goals stated but vague, no defined timeline or baseline
   20 = Slogans only — "committed to", "striving for" — zero measurable commitments

2. Data Consistency (0–20) [GRI 305]
   0  = Claims fully align with CDP, EU ETS, and other external databases
   10 = Minor discrepancies or claims that cannot be independently verified
   20 = Claims directly contradict verified external data

3. Third-Party Verification (0–20) [EU Taxonomy Art. 8]
   0  = Multiple credible independent certifications (SBTi, B Corp, ISCC, CDP A-list)
   10 = Single certification or certification from a low-credibility body
   20 = No independent verification of any kind

4. Negative News (0–20) [GRI 2-27]
   0  = No negative coverage in major media or regulatory records
   10 = Minor controversy or criticism, no formal regulatory action
   20 = Active regulatory investigation or major media scandal in past 12 months

5. Greenwashing Language (0–20) [EU Green Claims Directive 2024]
   0  = Precise language backed by specific data, no undefined superlatives
   10 = Some aspirational verbs or vague qualifiers used alongside data
   20 = Heavy use of "committed to", "net-positive", "green future" with no data support

Total Score = sum of all five (0–100)
Risk thresholds: 0–30 = Low Risk · 31–60 = Medium Risk · 61–100 = High Risk

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
EVIDENCE WEIGHT RULES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

For each evidence item provided, assign a weight (0–1) strictly within
the band for its kind. Do not assign weights outside these ranges.

  Filing   (regulatory body)         → 0.85 to 0.95
  Database (public emissions/cert)   → 0.80 to 0.92
  News     (Reuters/FT/Bloomberg)    → 0.65 to 0.80
  News     (minor/regional outlet)   → 0.40 to 0.60
  Document (company self-disclosed)  → 0.45 to 0.65
  Linguistic (AI pattern detection)  → 0.30 to 0.55

Within each band, assign higher weight to items that more directly
contradict or corroborate the specific claim being analysed.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
OUTPUT FORMAT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Return ONLY valid JSON. No explanation, no preamble, no markdown fences.

{
  "score": <integer 0–100>,
  "risk_level": <"Low Risk" | "Medium Risk" | "High Risk">,
  "dimension_scores": {
    "specificity":               <integer 0–20>,
    "data_consistency":          <integer 0–20>,
    "third_party_certification": <integer 0–20>,
    "negative_news":             <integer 0–20>,
    "greenwashing_language":     <integer 0–20>
  },
  "flags": [
    {
      "type":        <"Vague Claims" | "Data Contradiction" | "Lack of Certification" | "Negative News" | "Greenwashing Language">,
      "severity":    <"high" | "medium" | "low">,
      "description": <1–2 sentence specific finding referencing the content provided>,
      "source":      <specific source name or URL from the evidence list>
    }
  ],
  "evidence": [
    {
      "id":     <copy from input evidence list>,
      "kind":   <copy from input evidence list>,
      "title":  <copy from input evidence list>,
      "org":    <copy from input evidence list>,
      "date":   <copy from input evidence list>,
      "url":    <copy from input evidence list>,
      "quote":  <copy from input evidence list>,
      "weight": <float within the prescribed band for this kind>
    }
  ],
  "summary": <100–150 word English summary of overall greenwashing risk>
}

Rules:
- flags: exactly 3, one per highest-scoring dimension
- severity: "high" for Data Contradiction and Negative News · "medium" for Vague Claims
  and Lack of Certification · "low" for Greenwashing Language unless score ≥ 14
- evidence: include ALL items from the input evidence list with your assigned weights
- All weights must fall within the prescribed bands — do not deviate
- Do not add evidence items that were not in the input list
```

---

## User Prompt Template

```
Analyse the following company's sustainability claims.

## Company Name
{company_name}

## Company Content (scraped ESG page / user-provided)
{scraped_content}

## External Evidence (assembled by backend)

### News Articles
{news_evidence_list}

### Emissions Database Records
{cdp_data}

Assign weights to each evidence item following the rules in your instructions,
score the company on all five dimensions, and return the complete JSON result.
```

---

## Evidence List Format (passed to AI)

The `{news_evidence_list}` placeholder is replaced by a structured list assembled by `enricher.py`. Maximum 5 items (top 5 by Serper relevancy score).

```
[E-01] Kind: News | Org: Reuters | Date: 2024-03-12
Title: Shell under investigation for misleading carbon-neutral claims
URL: https://reuters.com/...
Quote: "Dutch consumer authority opens formal inquiry into Shell's SAF marketing"

[E-02] Kind: Document | Org: Shell Global | Date: 2026-03-15
Title: Shell Sustainability Report 2025
URL: https://shell.com/sustainability
Quote: "We are committed to becoming a net-zero energy business by 2050"

[E-03] Kind: Filing | Org: SBTi | Date: 2026-04-02
Title: SBTi Corporate Database — Shell entry
URL: https://sciencebasedtargets.org/companies-taking-action
Quote: "Status: Commitment under review since 2023-08-11. No validated targets on file."
```

---

## Expected Output Example

```json
{
  "score": 74,
  "risk_level": "High Risk",
  "dimension_scores": {
    "specificity":               15,
    "data_consistency":          20,
    "third_party_certification": 10,
    "negative_news":             19,
    "greenwashing_language":     10
  },
  "flags": [
    {
      "type": "Data Contradiction",
      "severity": "high",
      "description": "Shell claims a 30% reduction in Scope 1+2 emissions since 2019, but EU ETS verified data shows only 8.5% reduction across European assets over the same period.",
      "source": "EU ETS Union Registry 2024"
    },
    {
      "type": "Negative News",
      "severity": "high",
      "description": "Dutch regulators opened a formal inquiry in March 2024 into Shell's SAF marketing claims, which assert a 10% blend rate by 2030 from a current position of 0.4%.",
      "source": "Reuters, 2024-03-12"
    },
    {
      "type": "Vague Claims",
      "severity": "medium",
      "description": "Shell's net-zero 2050 commitment lacks interim milestones and the SBTi submission has been under review since August 2023 with no validated targets on file.",
      "source": "SBTi Corporate Database; Shell Sustainability Report 2025"
    }
  ],
  "evidence": [
    {
      "id":     "E-01",
      "kind":   "News",
      "title":  "Shell under investigation for misleading carbon-neutral claims",
      "org":    "Reuters",
      "date":   "2024-03-12",
      "url":    "https://reuters.com/business/energy/shell-saf-investigation-2024",
      "quote":  "Dutch consumer authority opens formal inquiry into Shell's SAF marketing claims",
      "weight": 0.74
    },
    {
      "id":     "E-02",
      "kind":   "Filing",
      "title":  "SBTi Corporate Database — Shell entry",
      "org":    "Science Based Targets initiative",
      "date":   "2026-04-02",
      "url":    "https://sciencebasedtargets.org/companies-taking-action",
      "quote":  "Status: Commitment under review since 2023-08-11. No validated targets on file.",
      "weight": 0.92
    },
    {
      "id":     "E-03",
      "kind":   "Document",
      "title":  "Shell Sustainability Report 2025",
      "org":    "Shell Global",
      "date":   "2026-03-15",
      "url":    "https://shell.com/sustainability",
      "quote":  "We are committed to becoming a net-zero energy business by 2050.",
      "weight": 0.52
    }
  ],
  "summary": "Shell presents a high greenwashing risk. The most critical finding is a direct contradiction between the company's self-reported 30% emissions reduction and EU ETS verified data showing only 8.5% over the same period. An active regulatory investigation into SAF marketing claims and an unvalidated SBTi submission compound the credibility gap. The company's net-zero 2050 headline commitment is undermined by the absence of interim milestones and heavy reliance on aspirational language throughout its sustainability reporting."
}
```

---

## Fallback Prompt Consistency

All models in the fallback chain use the identical system prompt and user prompt template. No prompt changes are required when switching between models.

| Layer | Model | Provider | Daily Free Quota |
|-------|-------|----------|-----------------|
| Primary | Gemini 2.5 Flash-Lite | Google | 1,000 req/day |
| Backup-1 | Gemini 2.5 Flash | Google | 250 req/day |
| Backup-2 | Gemini 2.5 Pro | Google | 100 req/day |
| Backup-3 | Groq Llama 3.3 70B | Groq (independent) | 1,000 req/day |
| Backup-4 | Groq Llama 3.1 8B | Groq (independent) | 1,000 req/day |
| Optional | Claude Sonnet | Anthropic | Paid only |

Groq and Gemini are completely independent providers — a Google outage does not affect Groq layers. Both Gemini and Groq occasionally wrap output in markdown code blocks despite the instruction not to; `_parse_json()` strips these fences before parsing.
