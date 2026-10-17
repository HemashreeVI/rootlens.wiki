<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Troubleshooting</h1>
<h2>Lessons learned</h2>

Lesson | Why it matters
-- | --
An open incident blocks new ones | Same fingerprint means no duplicate. Resolve the old one first.
Incidents only resolve while traffic.py runs | The failure ratio needs live traffic to be measured.
The metrics window is 1 minute | Evidence right after a failure can be polluted. Wait about a minute between tests.
Dead and slow dependencies both look like timeouts | The up metric separates them.
Default Prometheus histogram buckets distorted p95 | Custom buckets (0.05 s to 5 s) fixed it.
Stale chaos settings linger | Reset after every test.


<h2>Common problems</h2>
<p><strong><code>deploy.ps1</code> is blocked by PowerShell</strong></p>
<pre><code class="language-powershell">powershell -ExecutionPolicy Bypass -File .\deploy.ps1 payment-service v2
</code></pre>
<p><strong>I added a file to a service and the container cannot find it.</strong> The Dockerfile copies files one by one. Add a <code>COPY</code> line for the new file, then rebuild: <code>docker compose up -d --build order-service</code>.</p>
<p><strong>The dashboard shows no incident after I broke something.</strong></p>
<ol>
<li>Is <code>python .\traffic.py</code> running? Without traffic there is no failure ratio.</li>
<li>Is an older incident still open? Check <code>http://localhost:8002/incidents</code>.</li>
<li>Did you wait 30 s or more? The detector needs 3 consecutive bad checks.</li>
</ol>
<p><strong>An incident will not resolve.</strong> Make sure chaos is reset (<code>/chaos/status</code>), traffic is running, and wait for 3 healthy checks.</p>
<p><strong><code>docker compose ps</code> shows fewer than 6 containers.</strong> Run <code>docker compose up -d</code> again and check the failing one with <code>docker compose logs &lt;service&gt;</code>.</p>
<p><strong>I lost my incident history.</strong> The data lives in the <code>rootlens-data</code> volume. <code>docker compose down -v</code> deletes it. Use <code>docker compose down</code> without <code>-v</code>.</p>
<p><strong><code>.env</code> shows up in <code>git status</code>.</strong> It should be listed in <code>.gitignore</code>. Add the line <code>.env</code> there.</p>
<p><strong><code>git push</code> is rejected after uploading files on github.com.</strong> Run <code>git pull</code> first, then push again.</p></body></html><!--EndFragment-->
</body>
</html>