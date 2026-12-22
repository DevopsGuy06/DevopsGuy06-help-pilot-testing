# Neomax Help Pilot

A small OTP-protected Flask web app used as a **practice ground for DevOps and SRE skills**: CI/CD, containers, Kubernetes, observability and alerting. Built with free tools only and **synthetic data only**.

> The app is a pilot and is not production-ready by design (see [Known limitations](#known-limitations)). The pipeline, safety checks and monitoring around it are the point of this project.

## Architecture

```mermaid
flowchart LR
  Dev["Developer (Codespaces)"] -->|branch and pull request| GH["GitHub"]
  GH --> CI["GitHub Actions: pytest, Bandit, pip-audit, Docker smoke test"]
  CI -->|"green checks (branch protection)"| Main["main"]
  Main --> Render["Render deploy"]
  Main --> GHCR["GHCR image"]
  GHCR --> K8s["kind cluster: 3 replicas, probes"]
  App["Flask app /metrics"] --> Prom["Prometheus"]
  Prom --> Graf["Grafana"]
  Prom --> Alerts["Alert rules"]
```

## What is implemented

| Area | What | Evidence |
|---|---|---|
| Workflow | Branch + pull request for every change; branch protection requires the `test`, `security` and `docker` checks | Merge blocked on a deliberately failing PR |
| Tests | pytest: login required for depositor data and admin API (403), wrong OTP rejected (401), `/metrics` endpoint, regression test for a JavaScript bug | CI `test` job |
| Security | Bandit and pip-audit in CI; secrets read from environment variables; admin login refuses to start unconfigured | Bandit findings 3 to 0 |
| Container | Slim Python base, non-root user, `exec gunicorn` so the app receives SIGTERM; images published to GitHub Container Registry | Anonymous `docker pull` works |
| Observability | `http_requests_total{method,route,status}` using the route pattern (not the raw URL) to avoid label explosion; Prometheus and Grafana in Docker Compose | Target UP, rate queries in Grafana |
| Alerting | `NeomaxAppDown` (`up == 0` for 30 s) and `NeomaxHighRateLimiting` (HTTP 429 rate) | Outage drill: Pending, Firing, recovery |
| Kubernetes | kind cluster, 3-replica Deployment, Secret via `envFrom`, readiness and liveness probes, rolling update | Pod deleted, replacement created |

## Measured results

| What went wrong | Fix | Result |
|---|---|---|
| Slow shutdown: shell-form `CMD` kept SIGTERM from gunicorn | `exec gunicorn` | `docker stop` 10.2 s to 0.5 s; `kubectl delete pod` 31.3 s to 1.1 s |
| Record lists rendered blank (bare `return` followed by a newline) | Parentheses around the expression; test written first | Test red, then green |
| Hardcoded secrets | Environment variables | Bandit findings 3 to 0 |
| Image size | Analysed layers: about 84% is the base image, so multi-stage would not help | 205 MB on disk, about 50 MB compressed |

## Run it locally

Requires Python 3.11+ (developed on 3.14) and Docker. Demo data: depositors `PILOT1001` and `PILOT1002`; the OTP is a fixed demo value (`123456`) and exists for pilot testing only.

```bash
# app
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
export ADMIN_USERNAME=demo ADMIN_PASSWORD=change-me SECRET_KEY=local-test-key
python app.py                 # http://127.0.0.1:5000
pytest -v

# container
docker build -t neomax-help:dev .
docker run --rm -p 8000:8000 -e ADMIN_USERNAME=demo -e ADMIN_PASSWORD=change-me -e SECRET_KEY=local-test-key neomax-help:dev

# app + Prometheus + Grafana
docker compose up -d          # app :8000, Prometheus :9090, Grafana :3000

# Kubernetes (kind)
kind create cluster --name neomax
kind load docker-image neomax-help:dev --name neomax
kubectl create secret generic neomax-secrets \
  --from-literal=ADMIN_USERNAME=demo --from-literal=ADMIN_PASSWORD=change-me --from-literal=SECRET_KEY=local-test-key
kubectl apply -f k8s/deployment.yaml
```

The values above are for local testing only. Never commit real credentials.

## Known limitations

- The OTP is a fixed demo value; OTPs, sessions, rate limits and activity logs live in memory, so the app runs a single worker.
- The rate limiter trusts the `X-Forwarded-For` header, and `/metrics` is public.
- Pages build HTML with `innerHTML`; this is acceptable for synthetic data and needs hardening before real data.
- No real database yet.

## Next steps

Redis for shared state, Alertmanager and runbooks, Terraform and Ansible (local), nginx and Postgres with TLS, GitOps with a pull-based controller, log search, and AI-assisted incident summaries with read-only access.

## Documentation

The full learning log, with every error hit and how it was fixed, is in [`docs/DEVOPS_JOURNEY.md`](docs/DEVOPS_JOURNEY.md).

## Data and cost policy

Synthetic data only. Free tiers only; no paid cloud resources.
