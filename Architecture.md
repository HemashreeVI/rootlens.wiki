<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Architecture</h1>
<p><a href="https://raw.githubusercontent.com/HemashreeVI/RootLens/main/architecture.svg">RootLens architecture</a></p>
<h2>The pieces</h2>

Component | Port | What it does
-- | -- | --
user-service | 8001 | FastAPI. Returns user data. Has chaos switches. Release v2 has a planted 4 s latency bug.
payment-service | 8003 | FastAPI. Processes payments at /pay/{order_id}. Has chaos switches. Release v2 has a planted 50% error bug.
order-service | 8002 | FastAPI. The customer-facing service. Also stores incidents and deployments, runs the investigator, and serves the dashboard.
detector | none | Polls Prometheus every 10 s, opens and resolves incidents.
prometheus | 9090 | Scrapes metrics from the three services every 5 s.
grafana | 3000 | Charts. Currently has no persistent volume, so custom changes are lost on recreate.
SQLite | volume | /data/incidents.db in the named volume rootlens-data.

</body></html><!--EndFragment-->
</body>
</html># Architecture

![[RootLens architecture](https://raw.githubusercontent.com/HemashreeVI/RootLens/main/architecture.svg)](https://raw.githubusercontent.com/HemashreeVI/RootLens/main/architecture.svg)

## The pieces

| Component | Port | What it does |
|---|---|---|
| user-service | 8001 | FastAPI. Returns user data. Has chaos switches. Release v2 has a planted 4 s latency bug. |
| payment-service | 8003 | FastAPI. Processes payments at `/pay/{order_id}`. Has chaos switches. Release v2 has a planted 50% error bug. |
| order-service | 8002 | FastAPI. The customer-facing service. Also stores incidents and deployments, runs the investigator, and serves the dashboard. |
| detector | none | Polls Prometheus every 10 s, opens and resolves incidents. |
| prometheus | 9090 | Scrapes metrics from the three services every 5 s. |
| grafana | 3000 | Charts. Currently has no persistent volume, so custom changes are lost on recreate. |
| SQLite | volume | `/data/incidents.db` in the named volume `rootlens-data`. |

## How a customer request flows

```mermaid
sequenceDiagram
    participant C as Customer (traffic.py)
    participant O as order-service
    participant U as user-service
    participant P as payment-service
    C->>O: GET /orders
    O->>U: look up user (3 s timeout)
    U-->>O: ok
    O->>P: pay (3 s timeout)
    P-->>O: ok
    O-->>C: 200
    Note over O: dependency down -> 503, dependency too slow -> 504
```

`/orders` returns 200 when everything works, 503 when a dependency fails or is unreachable, and 504 when a dependency is too slow.

## How a failure is handled

```mermaid
flowchart TD
    M[Prometheus scrapes metrics] --> D[Detector checks failure ratio every 10 s]
    D -->|3 checks at or above 0.3| E[Collect evidence]
    E --> I[POST /incidents to order-service]
    I --> S[(SQLite incidents table)]
    S --> V[Investigator ranks causes]
    V --> B[Dashboard shows result]
```

## Service endpoints

**user-service and payment-service** share the same pattern:

`/`, `/health`, `/version`, `/metrics`, `/simulate-failure`, `/chaos/errors?rate=`, `/chaos/latency?seconds=`, `/chaos/reset`, `/chaos/status`. User also has `/users/{id}`. Payment has `/pay/{order_id}`.

**order-service:**

`/`, `/health`, `/orders`, `/check-user-service`, `/test-failed-dependency`, `/incidents` (GET list, POST create), `/incidents/resolve`, `/deployments` (GET, POST), `/investigate/{incident_id}`, `/dashboard`, `/metrics`.

## Metrics

| Metric | Where | Meaning |
|---|---|---|
| `rootlens_user_requests_total{endpoint,method,status}` | user-service | Request counter |
| `rootlens_payment_requests_total` | payment-service | Request counter |
| `rootlens_order_requests_total` | order-service | Request counter |
| `rootlens_order_request_duration_seconds` | order-service | Latency histogram, buckets from 0.05 s to 5 s |
| `rootlens_order_dependency_failures_total{dependency,kind}` | order-service | Failures by dependency, where kind is `timeout`, `unreachable` or `error` |

The custom histogram buckets matter. The defaults distorted the p95 latency, and the custom buckets fixed it.

## Database

**incidents**

| Column | Meaning |
|---|---|
| incident_id | Unique id |
| detected_at | When it opened |
| service, endpoint, http_status, message | What failed |
| status | `open` or `resolved` |
| fingerprint | Used to avoid duplicates, for example `order-service:error_ratio` |
| resolved_at | When it closed |
| evidence_json | The evidence collected when it opened |

**deployments**

| Column | Meaning |
|---|---|
| deployment_id | Unique id |
| deployed_at | When it was deployed |
| service, version, previous_version | What changed |
| deployed_by | Who or what deployed it |