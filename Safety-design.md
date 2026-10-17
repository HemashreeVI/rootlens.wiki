<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Safety Design</h1>
<h2>Why this page exists</h2>
<p>An automated system that can restart and roll back services is useful, but it is also dangerous if it is wrong. The remediation controller will need access to Docker, which is powerful. RootLens is designed so that a wrong decision can do very little damage.</p>
<h2>The controls</h2>

Control | What it prevents
-- | --
Allowlist of two actions: rollback_deployment, restart_service | The controller doing anything else
Limited targets: user-service and payment-service only | Touching the database, Prometheus or the detector
Rate limits: 2 actions per incident, 60 s apart, 3 per service per hour | Fix loops that make things worse
Mode switch: off, dry-run, enforce | Surprises. Dry-run records what it would do without doing it
Verification after acting | Assuming a fix worked. If the failure ratio does not drop, it escalates
Audit log of every decision, including "chose not to act" | Unexplained behavior
Human escalation | Guessing when the evidence is weak


<h2>When the system must not act</h2>
<ul>
<li>Confidence is medium or low.</li>
<li>More than one dependency is failing at once.</li>
<li>The evidence is insufficient.</li>
<li>A limit has been reached.</li>
</ul>
<p>In all of these the right answer is "tell a human".</p>
<h2>Planned decision rules</h2>
<pre><code class="language-mermaid">flowchart TD
    S[Ranked causes] --&gt; C{Confidence high and more than one dependency failing?}
    C -- no, high and single --&gt; K{Cause}
    C -- yes or not high --&gt; X[No action, escalate]
    K -- errors or slow --&gt; R[Try rollback_deployment, then restart_service]
    K -- down --&gt; T[restart_service]
    R --&gt; V[Verify failure ratio dropped]
    T --&gt; V
    V -- not recovered --&gt; X
    V -- recovered --&gt; L[Record in audit log]
</code></pre>
<h2>Known gaps</h2>
<ul>
<li><code>POST /deployments</code> has no authentication yet.</li>
<li>The audit log and policy engine are not built yet.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>