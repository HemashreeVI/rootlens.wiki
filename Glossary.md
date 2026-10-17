<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Glossary</h1>

Term | Plain-language meaning
-- | --
Microservice | A small program that does one job. Several of them work together to make an app.
Container | A tiny sealed computer that runs one program. Docker runs them.
Docker Compose | Starts many containers together from one file (compose.yaml).
Volume | Storage that survives when a container is deleted. rootlens-data holds the incident database.
Metric | A number a service reports about itself, such as "requests handled so far".
Prometheus | A tool that collects metrics from services on a schedule.
Grafana | A tool that draws charts from metrics.
Counter | A metric that only goes up, like a request count. Rates are calculated from it.
Histogram | A metric that counts how many requests fell into time ranges (buckets).
p95 latency | The time that 95% of requests finish faster than. It shows how slow the slow ones are.
Timeout | How long a caller waits before giving up. Order waits 3 s for each dependency.
Dependency | A service another service needs. Order depends on user and payment.
5xx | HTTP status codes starting with 5, meaning the server failed.
Failure ratio | Failing requests divided by all requests over a window.
Incident | A recorded failure with a start time, an end time and evidence.
Fingerprint | A label that identifies "the same problem", used to avoid duplicate incidents.
Evidence | The numbers collected at the moment an incident opens.
Root cause | The underlying reason for a failure, not just the symptom.
Blast radius | Which other services are affected by a failure.
Chaos switch | A control that makes a service misbehave on purpose, for testing.
Deployment | Putting a new version of a service into use.
Rollback | Going back to the previous version after a bad deployment.
Dry-run | Doing everything except the final action, and recording what would have happened.
Allowlist | A short list of the only things that are permitted.
Escalate | Hand the problem to a human.
Audit log | A permanent record of every decision and why it was made.
CI | Continuous integration. Automatic tests that run every time you push code.

</body></html><!--EndFragment-->
</body>
</html>