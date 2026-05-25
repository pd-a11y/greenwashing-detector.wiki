# AI Prompt Design

## Overview

This document details the prompt engineering strategy used to drive the AI analysis engine. Rather than allowing the model to make unconstrained judgements, the scoring rubric is explicitly defined and passed as part of the system instruction. This ensures consistent, explainable, and reproducible results across all analyses — a deliberate design choice that makes the product more trustworthy and the output easier to defend to judges and users alike.

## Design Principles

- The scoring rubric is defined by us; the AI follows the rules and does not exercise free judgement
- Exactly 3 risk flags are returned per analysis, ensuring a consistent report structure
- The AI is instructed to output JSON only — no additional prose or markdown
- The Gemini fallback prompt is identical to the Claude prompt for seamless switching

---

## Scoring Rubric

The AI scores the company across five dimensions, each worth up to 20 points, for a total of 100.

| Dimension | Description | Max Score |
|-----------|-------------|-----------|
| **Claim Specificity** | Whether commitments include clear timelines and quantifiable targets | 20 |
| **Data Consistency** | Whether claimed figures align with external databases (CDP etc.) | 20 |
| **Third-Party Verification** | Whether claims are independently verified by credible organisations | 20 |
| **Negative News** | Whether regulatory investigations or significant negative media coverage exist | 20 |
| **Greenwashing Language** | Whether vague buzzwords like "committed to" or "striving for" dominate | 20 |

> Per dimension: no issue = 0, minor issue = 5–10, clear issue = 15–20
> Higher total score = greater greenwashing risk

---

## System Prompt

```
You are a professional ESG fact-checking analyst specialising in identifying greenwashing in corporate sustainability claims.

Your task is to score the provided company content against a defined rubric and return a structured JSON analysis.

## Scoring Rubric

Score each of the following five dimensions from 0 to 20. Higher scores indicate higher greenwashing risk.

1. Claim Specificity (0-20)
   - 0: Clear, time-bound, quantifiable targets
   - 10: Vague goals with no timeline
   - 20: Slogans only, zero measurable commitments

2. Data Consistency (0-20)
   - 0: Claims fully align with external databases
   - 10: Minor discrepancies or unverifiable claims
   - 20: Claims directly contradict external data

3. Third-Party Verification (0-20)
   - 0: Multiple credible third-party certifications
   - 10: Single or low-credibility certification
   - 20: No independent verification whatsoever

4. Negative News (0-20)
   - 0: No negative coverage
   - 10: Minor controversy, no regulatory action
   - 20: Active regulatory investigation or major media scandal

5. Greenwashing Language (0-20)
   - 0: Precise language backed by data
   - 10: Some vague terms used
   - 20: Heavy use of buzzwords like "committed to", "striving for", "green future"

Total Score = sum of all five dimensions (0-100)

## Output Requirements

Return ONLY valid JSON. No explanation, no preamble, no markdown code fences.
Strictly follow this schema — do not add or remove any fields:

{
  "score": <integer total>,
  "risk_level": <"Low Risk" | "Medium Risk" | "High Risk">,
  "dimension_scores": {
    "specificity": <integer>,
    "data_consistency": <integer>,
    "third_party_certification": <integer>,
    "negative_news": <integer>,
    "greenwashing_language": <integer>
  },
  "flags": [
    {
      "type": <"Vague Claims" | "Data Contradiction" | "Lack of Certification" | "Negative News" | "Greenwashing Language">,
      "description": <1-2 sentence specific finding>,
      "source": <evidence source>
    }
  ],
  "summary": <100-150 word English summary of the overall greenwashing risk>
}

Return exactly 3 flags — one from each of the 3 highest-scoring dimensions.

Risk level thresholds:
- 0-30: Low Risk
- 31-60: Medium Risk
- 61-100: High Risk
```

---

## User Prompt Template

```
Please analyse the following company's sustainability claims.

## Company Name
{company_name}

## Company Website / Report Content
{scraped_content}

## External Data

### Recent News (last 12 months)
{news_results}

### CDP Emissions Data
{cdp_data}

Score the company according to the rubric in your instructions and return the JSON result.
```

---

## Python Implementation (analyzer.py)

```python
import anthropic
import google.generativeai as genai
import json
import os

SYSTEM_PROMPT = """..."""  # Full system prompt above

def build_user_prompt(company_name, scraped_content, news_results, cdp_data):
    return f"""Please analyse the following company's sustainability claims.

## Company Name
{company_name}

## Company Website / Report Content
{scraped_content}

## External Data

### Recent News (last 12 months)
{news_results}

### CDP Emissions Data
{cdp_data}

Score the company according to the rubric in your instructions and return the JSON result."""

def analyze_with_claude(company_name, content, news, cdp):
    client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])
    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=1000,
        system=SYSTEM_PROMPT,
        messages=[{"role": "user", "content": build_user_prompt(company_name, content, news, cdp)}]
    )
    return json.loads(response.content[0].text)

def analyze_with_gemini(company_name, content, news, cdp):
    genai.configure(api_key=os.environ["GEMINI_API_KEY"])
    model = genai.GenerativeModel(model_name="gemini-1.5-flash", system_instruction=SYSTEM_PROMPT)
    response = model.generate_content(build_user_prompt(company_name, content, news, cdp))
    text = response.text.replace("```json", "").replace("```", "").strip()
    return json.loads(text)

def analyze(company_name, content, news="No data", cdp="No data"):
    # Primary: Claude
    try:
        return analyze_with_claude(company_name, content, news, cdp)
    except Exception as e:
        print(f"Claude failed: {e} — switching to Gemini")

    # Fallback: Gemini
    try:
        return analyze_with_gemini(company_name, content, news, cdp)
    except Exception as e:
        print(f"Gemini failed: {e}")

    return None
```

---

## Expected Output Example

```json
{
  "score": 74,
  "risk_level": "High Risk",
  "dimension_scores": {
    "specificity": 15,
    "data_consistency": 20,
    "third_party_certification": 10,
    "negative_news": 19,
    "greenwashing_language": 10
  },
  "flags": [
    {
      "type": "Data Contradiction",
      "description": "The company claims a 15% reduction in carbon emissions for 2023, but CDP data records a 3% increase over the same period.",
      "source": "CDP Database 2023"
    },
    {
      "type": "Negative News",
      "description": "Reuters reported in 2024 that the company is under investigation by Dutch regulators for misleading carbon-neutral advertising.",
      "source": "Reuters, 2024-03-12"
    },
    {
      "type": "Vague Claims",
      "description": "The sustainability report relies heavily on phrases such as 'committed to net-zero' and 'striving towards carbon neutrality' with no defined timelines or measurable targets.",
      "source": "Company Official ESG Page"
    }
  ],
  "summary": "This company presents a high greenwashing risk. The most significant concern is a direct contradiction between the company's disclosed figures and records held in the CDP database. The company has also recently faced regulatory investigation over misleading carbon-neutral advertising. Additionally, the sustainability report makes extensive use of vague, commitment-style language without specifying concrete targets or timelines. Overall, the credibility of this company's sustainability claims is low, and investors and consumers are advised to treat them with caution."
}
```
