<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Detector and Incidents</h1>
<h2>Concept first</h2>
<p>The detector is a small program that asks Prometheus, over and over, "what fraction of customer orders are failing right now?" If the answer stays bad for long enough, it opens an incident. If it stays good for long enough, it closes it. Waiting for several checks in a row stops one bad moment from causing a false alarm.</p>
<h2>The failure ratio</h2>
<pre><code>failure ratio = rate of 5xx responses on /orders / rate of all responses on /orders
</code></pre>
<p>measured over the last 1 minute. A ratio of 0.3 means 30% of orders are failing.</p>
<h2>Open and resolve rules</h2>

Event | Rule | Time at 10 s checks
-- | -- | --
Open | 3 consecutive checks at or above 0.3 | about 30 s
Resolve | 3 consecutive checks below 0.1 | about 30 s


<p>Older incidents use a flat, single-service format. The investigator converts them automatically.</p>
<h2>Important behavior</h2>
<ul>
<li>Incidents only resolve while <code>traffic.py</code> is running, because the ratio needs live traffic to be measured.</li>
<li>The 1-minute window means evidence collected right after a previous failure can include leftover errors. Wait about a minute between tests.</li>
<li>Slowness that stays under Order's 3 s timeout is not detected yet. A latency-based detector is on the <a href="https://claude.ai/chat/Roadmap">Roadmap</a>.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Detector and Incidents

## Concept first

The detector is a small program that asks Prometheus, over and over, "what fraction of customer orders are failing right now?" If the answer stays bad for long enough, it opens an incident. If it stays good for long enough, it closes it. Waiting for several checks in a row stops one bad moment from causing a false alarm.

## The failure ratio

```
failure ratio = rate of 5xx responses on /orders / rate of all responses on /orders
```

measured over the last 1 minute. A ratio of 0.3 means 30% of orders are failing.

## Open and resolve rules

| Event | Rule | Time at 10 s checks |
|---|---|---|
| Open | 3 consecutive checks at or above 0.3 | about 30 s |
| Resolve | 3 consecutive checks below 0.1 | about 30 s |

```mermaid
stateDiagram-v2
    [*] --> Healthy
    Healthy --> Open: 3 checks at or above 0.3
    Open --> Resolved: 3 checks below 0.1
    Resolved --> Healthy
    Open --> Open: same fingerprint, no duplicate
```

## Fingerprint and duplicates

Each incident has a fingerprint, currently `order-service:error_ratio`. If an incident with that fingerprint is already open, a new one is not created. This stops one outage from filling the database with copies. The catch: an open incident blocks new ones, so a stuck open incident hides later problems.

## Evidence

When an incident opens, the detector collects a snapshot and sends it with the incident:

| Field | Meaning |
|---|---|
| collected_at | Time of the snapshot |
| order_failure_ratio | The ratio that triggered the incident |
| order_status_rates_per_second | Rate of each HTTP status, for example `{"200": 2.1, "503": 2.9}` |
| order_p95_latency_seconds | 95th percentile latency of `/orders` |
| dependencies | One entry per dependency (user-service, payment-service) with `up`, `own_error_ratio` and `failure_rates_per_second` split into `error`, `timeout`, `unreachable` |

Older incidents use a flat, single-service format. The investigator converts them automatically.

## Important behavior

- Incidents only resolve while `traffic.py` is running, because the ratio needs live traffic to be measured.
- The 1-minute window means evidence collected right after a previous failure can include leftover errors. Wait about a minute between tests.
- Slowness that stays under Order's 3 s timeout is not detected yet. A latency-based detector is on the [[Roadmap](https://claude.ai/chat/Roadmap)](Roadmap).