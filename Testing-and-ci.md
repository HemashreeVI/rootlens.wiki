<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Testing and CI</h1>
<h2>Unit tests</h2>
<pre><code class="language-powershell">python .\order-service\test_investigator.py
</code></pre>
<p><strong>Expected:</strong> 8 tests pass. They cover:</p>

Case | Dependencies
-- | --
Returning errors | user and payment
Too slow | user and payment
Down | user and payment
Older flat evidence format | converted automatically
Both dependencies failing at once | ranked with a note


<p>Check results in the <strong>Actions</strong> tab of the repository. A green check on a commit means both jobs passed.</p>
<h2>Why CI matters here</h2>
<p>The controller will be allowed to change running services. Tests and CI make sure the decision logic behaves the same way every time before it is trusted with that power.</p></body></html><!--EndFragment-->
</body>
</html>