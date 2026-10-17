# Roadmap

## Built

- [x] Three FastAPI services with Docker Compose
- [x] Prometheus and Grafana
- [x] Incident database with open and resolve lifecycle
- [x] Failure lab with chaos switches
- [x] Continuous detector with evidence collection
- [x] Multi-service root-cause ranking with blast radius
- [x] Live dashboard
- [x] Unit tests and GitHub Actions CI
- [x] Versioned releases, `deploy.ps1` and deployment records

## Next, in order

**1. Change correlation.** The detector also collects recent deployments as evidence. The investigator adds a "bad release" cause when a failure began shortly after a deploy of that service, and recommends rollback. New unit tests cover it.

**2. Policy engine.** A pure, unit-tested function that turns the investigator's output into a decision: rollback, restart, or escalate. See [[Safety Design](https://claude.ai/chat/Safety-Design)](Safety-Design).

**3. Remediation controller.** A separate service with the allowlist, rate limits, verification, audit log and an off / dry-run / enforce switch.

**4. Dashboard upgrades.** Per-dependency evidence, deployments, escalations and the audit log.

## Later

- LLM-written explanations grounded in the evidence
- OpenTelemetry traces
- PostgreSQL instead of SQLite
- API authentication (starting with `/deployments`)
- Grafana persistence
- Kubernetes
- A latency-based detector, for slowness under the timeout
- An experiment results table: detection time, false alarms, recovery time