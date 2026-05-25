<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Functional Requirements</h1>
<h2>Overview</h2>
<p>This document defines the functional scope of the Greenwashing Detector. Features are categorised by priority to reflect realistic delivery within a 48-hour hackathon timeline, ensuring the core demo remains deliverable regardless of time constraints. The Must Have tier represents the non-negotiable minimum; Should Have and Could Have items are pursued only once the core is stable.</p>
<h2>Priority Levels</h2>

Label | Meaning
-- | --
🔴 Must Have | Core demo functionality — without this, the product cannot be demonstrated
🟡 Should Have | Value-adding features — implement if time allows
🟢 Could Have | Nice-to-have — cut if time is tight


<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Home page displays a list of recently analysed companies (up to 10 entries)</li>
<li>Each entry shows company name, score, and analysis timestamp</li>
<li>Clicking an entry navigates directly to the saved report</li>
<li>No login or registration required</li>
</ul>
<hr>
<h2>Feature Scope Summary</h2>
<pre><code>🔴 Must Have (Core Demo)
  FR-01  Company Search &amp; Input
  FR-02  Automated Content Scraping
  FR-03  Manual Input Fallback
  FR-05  AI Analysis &amp; Scoring
  FR-06  Report Display Page

🟡 Should Have (Value-Adding)
  FR-04  External Data Enrichment
  FR-07  PDF Report Export

🟢 Could Have (Time Permitting)
  FR-08  Analysis History
</code></pre></body></html><!--EndFragment-->
</body>
</html>