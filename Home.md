<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Greenwashing Detector — Project Wiki</h1>
<blockquote>
<p>ImagineHack 2026 · A Sustainable Tomorrow · Taylor's University · 19–21 June 2026</p>
</blockquote>
<h2>Overview</h2>
<p>This wiki serves as the single source of truth for the Greenwashing Detector project, covering everything from problem definition and requirements through to system design and AI implementation. It is intended for both internal team reference during development and external review by judges and stakeholders.</p>
<hr>
<h2>Team</h2>

Member | Responsibility
-- | --
Person A | Frontend (React + Vite)
Person B | Backend API + Database
Person C | Scraper + External Data + AI Analysis


<hr>
<h2>Quick Start</h2>
<blockquote>
<p>See <code>README.md</code> in the project root for full setup instructions.</p>
</blockquote>
<pre><code class="language-bash">git clone https://github.com/kong-pd/greenwashing-detector.git
cp .env.example .env
cd backend &amp;&amp; pip install -r requirements.txt &amp;&amp; uvicorn main:app --reload --port 8000
cd analysis &amp;&amp; uvicorn main:app --reload --port 8001
cd frontend &amp;&amp; npm install &amp;&amp; npm run dev
</code></pre>
<hr>
<h2>Pre-Demo Checklist</h2>
<ul>
<li>[ ] Vercel frontend deployed and publicly accessible</li>
<li>[ ] Railway backend deployed and API responding</li>
<li>[ ] Supabase database connected</li>
<li>[ ] Claude API key valid</li>
<li>[ ] Gemini API key valid (fallback)</li>
<li>[ ] NewsAPI key valid</li>
<li>[ ] Pre-cached results: Shell, H&amp;M, Patagonia, Tesla</li>
<li>[ ] Manual input fallback flow tested</li>
<li>[ ] Mock mode (<code>USE_MOCK=true</code>) tested</li>
<li>[ ] PDF export tested</li>
</ul>
<hr>
<p><em>Last updated: June 2026</em></p></body></html><!--EndFragment-->
</body>
</html>