<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Root Cause Investigator</h1>
<p><strong>Code:</strong> <code>order-service/investigator.py</code> <strong>Tests:</strong> <code>order-service/test_investigator.py</code></p>
<h2>Concept first</h2>
<p>When Order fails, the visible symptom is "timeouts and errors", but the cause could be different:</p>
<ul>
<li>the dependency is <strong>down</strong> (not running),</li>
<li>the dependency is <strong>returning errors</strong> (running, but broken),</li>
<li>the dependency is <strong>too slow</strong> (running, but takes longer than Order's 3 s timeout).</li>
</ul>
<p>From Order's point of view, a dead dependency and a slow one both look like timeouts. The <code>up</code> metric (is the service reporting at all?) is what tells them apart. The investigator scores each possibility from the evidence and ranks them, instead of announcing one answer.</p>
<h2>What it does</h2>
<ol>
<li>Skips any dependency with zero failures.</li>
<li>For each failing dependency, scores three causes.</li>
<li>Ranks them and assigns a confidence level.</li>
<li>Names the root-cause service and the services it impacts (blast radius).</li>
</ol>
<h2>Scoring</h2>
<p><strong>Down</strong></p>

Signal | Points
-- | --
up is 0 | +0.6
reports no metrics | +0.2
most failures are unreachable | +0.2


<h2>Blast radius</h2>
<p>A dependency graph records who depends on whom. Currently order-service depends on user-service and payment-service. If payment-service is the root cause, order-service is reported as impacted.</p>
<h2>Output (shape, abbreviated)</h2>
<pre><code class="language-json">{
  "root_cause_service": "payment-service",
  "confidence": "high",
  "impacted_services": ["order-service"],
  "notes": ["more than one dependency is failing"],
  "observed_facts": ["payment own error ratio 0.5", "..."],
  "ranked_causes": [
    {
      "service": "payment-service",
      "cause": "returning_errors",
      "score": 0.85,
      "supporting_evidence": ["..."],
      "contradicting_evidence": ["..."]
    }
  ]
}
</code></pre>
<p>The exact field names follow the code. This sketch shows the structure.</p>
<h2>Why scores and not just rules</h2>
<p>Every score comes with the evidence that supports it and the evidence that contradicts it. A human reading the dashboard can see why the system believes something, and the future policy engine can refuse to act when the evidence is weak.</p>
<h2>Coming next</h2>
<p>Change correlation: if a service was deployed shortly before the failure started, add a "bad release" cause that recommends rollback. See the <a href="https://claude.ai/chat/Roadmap">Roadmap</a>.</p></body></html><!--EndFragment-->
</body>
</html># Root Cause Investigator

**Code:** `order-service/investigator.py` **Tests:** `order-service/test_investigator.py`

## Concept first

When Order fails, the visible symptom is "timeouts and errors", but the cause could be different:

- the dependency is **down** (not running),
- the dependency is **returning errors** (running, but broken),
- the dependency is **too slow** (running, but takes longer than Order's 3 s timeout).

From Order's point of view, a dead dependency and a slow one both look like timeouts. The `up` metric (is the service reporting at all?) is what tells them apart. The investigator scores each possibility from the evidence and ranks them, instead of announcing one answer.

## What it does

1. Skips any dependency with zero failures.
2. For each failing dependency, scores three causes.
3. Ranks them and assigns a confidence level.
4. Names the root-cause service and the services it impacts (blast radius).

## Scoring

**Down**

| Signal | Points |
|---|---|
| up is 0 | +0.6 |
| reports no metrics | +0.2 |
| most failures are `unreachable` | +0.2 |

**Returning errors**

| Signal | Points |
|---|---|
| up is 1 | +0.25 |
| own error ratio at or above 0.2 | +0.45 |
| errors are at least 80% of failures | +0.15 |
| p95 latency below 2.1 s | +0.15 |

**Too slow**

| Signal | Points |
|---|---|
| up is 1 | +0.2 |
| timeouts are at least 50% of failures | +0.4 |
| and p95 latency at or above 2.4 s | +0.3 more |
| up and own errors below 0.1 | +0.1 |
| up is 0 | -0.4 |

## Confidence

| Level | Rule |
|---|---|
| High | top score at least 0.75 and leads the second by at least 0.3 |
| Medium | top score at least 0.5 |
| Low | anything else |
| Insufficient evidence | top score below 0.4 |

## Blast radius

A dependency graph records who depends on whom. Currently order-service depends on user-service and payment-service. If payment-service is the root cause, order-service is reported as impacted.

## Output (shape, abbreviated)

```json
{
  "root_cause_service": "payment-service",
  "confidence": "high",
  "impacted_services": ["order-service"],
  "notes": ["more than one dependency is failing"],
  "observed_facts": ["payment own error ratio 0.5", "..."],
  "ranked_causes": [
    {
      "service": "payment-service",
      "cause": "returning_errors",
      "score": 0.85,
      "supporting_evidence": ["..."],
      "contradicting_evidence": ["..."]
    }
  ]
}
```

The exact field names follow the code. This sketch shows the structure.

## Why scores and not just rules

Every score comes with the evidence that supports it and the evidence that contradicts it. A human reading the dashboard can see why the system believes something, and the future policy engine can refuse to act when the evidence is weak.

## Coming next

Change correlation: if a service was deployed shortly before the failure started, add a "bad release" cause that recommends rollback. See the [[Roadmap](https://claude.ai/chat/Roadmap)](Roadmap).