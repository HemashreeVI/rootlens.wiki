<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Failure Lab and Releases</h1>
<h2>Concept first</h2>
<p>To test a reliability system you need failures on demand. RootLens has two ways to create them: <strong>chaos switches</strong> that misbehave on command, and <strong>versioned releases</strong> where v2 of a service contains a planted bug, like a real bad deployment.</p>
<h2>Chaos switches</h2>
<p>Replace <code>8003</code> with <code>8001</code> to target user-service. Run these in your commands terminal.</p>
<pre><code class="language-powershell"># 50% of requests fail
Invoke-RestMethod -Method Post "http://localhost:8003/chaos/errors?rate=0.5"

# every request takes 4 seconds (longer than Order's 3 s timeout)
Invoke-RestMethod -Method Post "http://localhost:8003/chaos/latency?seconds=4"

# look at the current setting
Invoke-RestMethod "http://localhost:8003/chaos/status"

# turn all chaos off
Invoke-RestMethod -Method Post "http://localhost:8003/chaos/reset"
</code></pre>
<h2>A full test, step by step</h2>
<ol>
<li>Terminal 1: <code>docker compose logs -f detector</code></li>
<li>Terminal 2: <code>python .\traffic.py</code></li>
<li>Terminal 3: run a chaos command from above.</li>
<li>Watch the dashboard at http://localhost:8002/dashboard. <strong>Expected:</strong> after about 30 s an incident opens, and the investigator names the broken dependency.</li>
<li>Reset chaos. <strong>Expected:</strong> about 30 s later the detector log prints <code>RESOLVE incident</code>.</li>
<li>Wait about a minute before the next test.</li>
</ol>
<h2>Versioned releases</h2>
<p>Each service reads <code>SERVICE_VERSION</code> (default <code>v1</code>) and reports it at <code>/version</code>.</p>

Service | v1 | v2 (planted bug)
-- | -- | --
user-service | healthy | 4 s latency
payment-service | healthy | 50% errors


<pre><code class="language-powershell">.\deploy.ps1 payment-service v2    # release the bad version
.\deploy.ps1 payment-service v1    # roll back
</code></pre>
<p>What <code>deploy.ps1</code> does:</p>
<ol>
<li>Writes the version to <code>.env</code>.</li>
<li>Recreates only that container with <code>docker compose up -d --no-deps --force-recreate</code>.</li>
<li>Waits until <code>/version</code> answers.</li>
<li>Records the deployment through <code>POST /deployments</code>.</li>
</ol>
<p>Chaos settings reset on every deploy. A rollback is simply deploying the previous version.</p>
<p>If PowerShell blocks the script:</p>
<pre><code class="language-powershell">powershell -ExecutionPolicy Bypass -File .\deploy.ps1 payment-service v2
</code></pre>
<h2>Expected result of the release test</h2>
<pre><code class="language-mermaid">sequenceDiagram
    participant You
    participant Deploy as deploy.ps1
    participant Det as detector
    You-&gt;&gt;Deploy: payment-service v2
    Note over Det: failures rise, 3 bad checks
    Det--&gt;&gt;You: incident opens (payment-service)
    You-&gt;&gt;Deploy: payment-service v1
    Note over Det: failures drop, 3 good checks
    Det--&gt;&gt;You: incident resolves
</code></pre>
<h2>Honest note</h2>
<p>The rollback mechanics are real, but the bug in v2 is deliberately planted. This is a simulated release pipeline on one machine, built to test detection and recovery safely.</p></body></html><!--EndFragment-->
</body>
</html>