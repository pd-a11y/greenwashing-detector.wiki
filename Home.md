<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Greenwashing Detector — Project Wiki</h1>
<blockquote>
<p>ImagineHack 2026 · A Sustainable Tomorrow · Taylor's University · 19–21 June 2026</p>
</blockquote>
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
<pre><code class="language-bash"># Clone the repository
git clone https://github.com/kong-pd/greenwashing-detector.git

# Configure environment variables
cp .env.example .env

# Start backend
cd backend &amp;&amp; pip install -r requirements.txt &amp;&amp; uvicorn main:app --reload --port 8000

# Start analysis service
cd analysis &amp;&amp; uvicorn main:app --reload --port 8001

# Start frontend
cd frontend &amp;&amp; npm install &amp;&amp; npm run dev
</code></pre>
<hr>
<h2>Pre-Demo Checklist</h2>
<blockquote>
<p>Verify each item the day before the competition.</p>
</blockquote>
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