<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Non-Functional Requirements</h1>
<h2>Overview</h2>
<p>This document defines the quality standards the Greenwashing Detector must meet beyond its core features. Given the constraints of a 48-hour hackathon, requirements are scoped to what is meaningful and achievable — with particular emphasis on reliability and fault tolerance, since a failed demo is the worst possible outcome on presentation day.</p>
<h2>NFR-01 Performance</h2>

Metric | Requirement
-- | --
Analysis response time (auto scraping) | Report delivered within 60 seconds
Analysis response time (manual input) | Report delivered within 30 seconds
Page initial load | Completed within 3 seconds
PDF export generation | Completed within 10 seconds


<hr>
<h2>Summary</h2>
<pre><code>Performance     Analysis ≤60s, page load ≤3s
Usability       Major browser support, friendly error messages
Reliability     Fallback at every failure point, no blank screens
Security        API keys never committed, no user data collected
Maintainability Clear module separation, complete README
Deployment      Vercel + Railway, verified before demo day
</code></pre></body></html><!--EndFragment-->
</body>
</html>