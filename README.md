# fastapi-observability-stack

[![CI](https://github.com/JuanDiegoPenaMayorga/fastapi-observability-stack/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/JuanDiegoPenaMayorga/fastapi-observability-stack/actions/workflows/ci.yml?query=branch%3Amain)
![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## Overview
This repository is a small FastAPI application packaged with Prometheus scraping and a pre-provisioned Grafana dashboard so you can study how request counters, error counters and latency histograms flow from middleware into Prometheus and onto graphs without wiring everything by hand each time, and the demo API keeps items in an in-memory store that disappears when the process restarts which is intentional for a metrics-focused example rather than a production data layer.

- RED-style HTTP observability with request, error and latency metrics.
- Pre-provisioned Prometheus datasource and Grafana dashboard with no manual UI setup.
- Tested `High5xxErrorRate` alert with traffic thresholds to reduce low-volume noise.
- CI validation for the FastAPI application, Prometheus configuration and rules, and Docker build.

## Architecture

Traffic and metrics move through three Docker Compose services that share the default network, and the application listens on port 8000 while Prometheus scrapes `http://app:8000/metrics` and Grafana queries Prometheus as its default datasource.

```text
 Client ----HTTP----> app:8000 (/health, /items, /metrics)
                           |
                           v
                    prometheus:9090 (scrapes app + self)
                           |
                           v
                    grafana:3000 (dashboards + queries)
```

The application image is built from the root `Dockerfile`, Prometheus loads `monitoring/prometheus.yml` and `monitoring/alert.rules.yml`, and Grafana loads datasource and dashboard provisioning from `monitoring/grafana/provisioning` plus JSON dashboards from `monitoring/grafana/dashboards`.

## Requirements

You need a current Docker Engine with Compose v2 for the full stack, and you need Python 3.14 when running the app or tests on the host the same way GitHub Actions does, and on Linux or macOS host setups you can install pinned dependencies from `requirements.lock.txt` while native Windows installs often fail on the locked `uvloop` wheel so Docker or WSL is the practical path for lockfile parity on Windows.

## Quick start with Docker Compose

Copy the example environment file so Grafana picks up admin credentials, then build and start every service in the background, and when the `app` container reports healthy the stack brings Prometheus and Grafana up behind it.

### Linux or macOS

```bash
cd fastapi-observability-stack
cp .env.example .env
docker compose up --build -d
```

### Windows PowerShell

```powershell
Set-Location fastapi-observability-stack
Copy-Item .env.example .env
docker compose up --build -d
```

Once containers are running you can reach the stack on these URLs:

- Application API and OpenAPI UI at `http://127.0.0.1:8000` (interactive docs at `/docs` and `/redoc`)
- Prometheus UI at `http://127.0.0.1:9090`
- Grafana at `http://127.0.0.1:3000` (login uses `GF_SECURITY_ADMIN_USER` and `GF_SECURITY_ADMIN_PASSWORD` from `.env`)

The `admin` / `admin` pair in `.env.example` and the Compose fallback password `change-me` are initial example credentials only, so change the Grafana admin password when the first-login prompt appears and set a strong `GF_SECURITY_ADMIN_PASSWORD` in `.env` before you rely on the stack beyond a local trial.

## Trying it out

After `docker compose up` finishes, probe the application metrics endpoint and health check from your host, then confirm Prometheus is scraping and open the preloaded Grafana dashboard.

### Linux or macOS

```bash
curl -s http://localhost:8000/health
curl -s http://localhost:8000/metrics
```

### Windows PowerShell

```powershell
Invoke-RestMethod http://localhost:8000/health
Invoke-RestMethod http://localhost:8000/metrics
```

Open `http://localhost:9090/targets` in a browser and confirm the `app` and `prometheus` jobs both show state UP with recent successful scrapes, then sign in to Grafana at `http://localhost:3000`, browse to the FastAPI folder and open the FastAPI Observability dashboard to watch traffic, errors and latency panels update as you repeat the curl or PowerShell calls above.

Stop the stack and remove containers when you are done, and add `-v` only if you also want to delete the named volumes `prometheus_data` and `grafana_data`.

### Linux or macOS

```bash
docker compose down
```

### Windows PowerShell

```powershell
docker compose down
```

## Local development without Docker

You can run Uvicorn directly while working on the Python code, and you still need dependencies installed in a virtual environment at the repository root so imports resolve to the `app` package.

### Linux or macOS

```bash
cd fastapi-observability-stack
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

### Windows PowerShell without lockfile

Install this way on native Windows when `uvloop` from `requirements.lock.txt` cannot build.

```powershell
Set-Location fastapi-observability-stack
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
pip install pytest httpx2 ruff
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

### Windows PowerShell with lockfile

Use this path on WSL or another environment where the full lockfile installs.

```powershell
Set-Location fastapi-observability-stack
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

The production container installs only `requirements.lock.txt` via the `Dockerfile` and starts Uvicorn on `0.0.0.0:8000` without the reload flag.

## Configuration

Environment variables matter for Grafana and for nothing else in the sample application layer today.

| Variable | Used by | Purpose |
| --- | --- | --- |
| `GF_SECURITY_ADMIN_USER` | Grafana container | Grafana admin username |
| `GF_SECURITY_ADMIN_PASSWORD` | Grafana container | Grafana admin password |

Create `.env` in the repository root next to `docker-compose.yml` because Compose loads it automatically for Grafana, replace the sample `admin` password from `.env.example` with a strong secret in `GF_SECURITY_ADMIN_PASSWORD`, and expect Grafana to ask you to change the admin password again on first login even when the variable matches the example file.

## API usage

All item routes share Pydantic validation where `name` is a string between 1 and 100 characters and `price` must be zero or greater, and failed validation returns HTTP 422 from FastAPI.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/health` | Liveness JSON `{"status":"ok"}` |
| `GET` | `/items` | List every stored item |
| `POST` | `/items` | Create an item, returns 201 with assigned `id` |
| `GET` | `/items/{item_id}` | Fetch one item or 404 with detail `Item no encontrado` |
| `PUT` | `/items/{item_id}` | Replace fields or 404 with the same detail text |
| `DELETE` | `/items/{item_id}` | Remove an item, 204 with empty body, or 404 |
| `GET` | `/metrics` | Prometheus text exposition format |

FastAPI also publishes OpenAPI at `/openapi.json` and the usual Swagger UI and ReDoc entrypoints on `/docs` and `/redoc`.

## Prometheus metrics

An HTTP middleware records every request except calls to `/metrics` itself so the scrape endpoint does not inflate counters, and labels use the Starlette route template when available so paths appear as `/items/{item_id}` instead of raw IDs.

| Metric | Type | Labels | Meaning |
| --- | --- | --- | --- |
| `http_requests_total` | Counter | `method`, `path`, `status` | Total requests seen by the middleware |
| `http_errors_total` | Counter | `method`, `path`, `status` | Requests whose status is 4xx or 5xx |
| `http_request_duration_seconds` | Histogram | `method`, `path` | Request duration in seconds |

The histogram uses sub-millisecond buckets up to one second which suits a local demo more than slow upstream dependencies.

## Monitoring and observability

Prometheus 3.13.4 scrapes every five seconds according to `monitoring/prometheus.yml`, loads alerting rules from `monitoring/alert.rules.yml`, and registers two jobs named `prometheus` and `app` where the latter targets `app:8000` with `metrics_path` `/metrics`.

Grafana 12.3.2 mounts provisioning that points the default Prometheus datasource at `http://prometheus:9090` and loads a dashboard file into the `FastAPI` folder with refresh every five seconds, and the dashboard titled FastAPI Observability includes:

- HTTP traffic plotting `rate(http_requests_total[...])` grouped by method, path and status
- HTTP errors plotting positive rates from `http_errors_total`
- HTTP latency p95 using `histogram_quantile(0.95, ...)` on `http_request_duration_seconds_bucket`

## Dashboard screenshot

![FastAPI observability dashboard](docs/dashboard.png)

*Grafana dashboard showing HTTP traffic, errors and p95 latency*

## Alerting

Prometheus loads the `High5xxErrorRate` alert from `monitoring/alert.rules.yml`. The alert enters the firing state when the ratio of 5xx errors to total HTTP requests exceeds 5%, the total request rate remains above 0.1 requests per second, and the condition persists for 30 seconds. The rule is labelled with `severity: critical`.

The rule is covered by deterministic tests in `monitoring/alert.rules.test.yml` with three scenarios:

- Approximately 2% 5xx errors under active traffic: the alert must not fire.
- 10% 5xx errors under active traffic: the alert must fire.
- 50% errors under very low traffic: the alert must not fire, avoiding noise when request volume is too low.

The loaded rule and its current state can be inspected from the Alerts page in the Prometheus UI. Alertmanager is not included in this stack.

The alert tests use synthetic Prometheus series rather than requiring the demo API to expose an endpoint that intentionally returns HTTP 500 responses. This keeps failure injection out of the application while still validating the alert expression, traffic threshold and firing behavior.

You can validate Prometheus config and rule tests the same way CI does, and those commands need Docker on the host.

### Linux or macOS

```bash
docker run --rm -v "$PWD:/workspace" -w /workspace --entrypoint promtool \
  prom/prometheus:v3.13.4 check config monitoring/prometheus.yml

docker run --rm -v "$PWD:/workspace" -w /workspace --entrypoint promtool \
  prom/prometheus:v3.13.4 test rules monitoring/alert.rules.test.yml
```

### Windows PowerShell

```powershell
docker run --rm -v "${PWD}:/workspace" -w /workspace --entrypoint promtool `
  prom/prometheus:v3.13.4 check config monitoring/prometheus.yml

docker run --rm -v "${PWD}:/workspace" -w /workspace --entrypoint promtool `
  prom/prometheus:v3.13.4 test rules monitoring/alert.rules.test.yml
```

## Running tests

Tests live under `tests/` and use `fastapi.testclient.TestClient` with `httpx2` underneath, and each items test resets the in-memory store through an autouse fixture so order does not leak state.

### Linux or macOS

After `pip install -r requirements-dev.txt` run the following.

```bash
pytest
ruff check .
```

### Windows PowerShell

After installing dependencies the same way you do for local Uvicorn above, run the following.

```powershell
pytest
ruff check .
```

## Continuous integration

Workflow `.github/workflows/ci.yml` runs on pushes and pull requests targeting `main`, and three jobs run in parallel without posting artifacts.

| Job | What it does |
| --- | --- |
| `test-app` | Python 3.14, `pip install -r requirements.lock.txt` plus `requirements-dev.txt`, `ruff check .`, then `pytest` |
| `validate-prometheus` | `promtool check config` on `monitoring/prometheus.yml` and `promtool test rules` on `monitoring/alert.rules.test.yml` inside `prom/prometheus:v3.13.4` |
| `validate-docker` | `docker compose config -q` and `docker build -t fastapi-observability-stack:ci .` |

## Project layout

```text
.
├── app/
│   ├── main.py           # FastAPI app, routes, metrics middleware
│   ├── metrics.py        # Prometheus metric definitions
│   └── schemas.py        # Pydantic models
├── monitoring/
│   ├── prometheus.yml
│   ├── alert.rules.yml
│   ├── alert.rules.test.yml
│   └── grafana/
│       ├── dashboards/   # fastapi-dashboard.json
│       └── provisioning/ # datasources and dashboard providers
├── tests/
├── .github/workflows/ci.yml
├── docker-compose.yml
├── Dockerfile
├── requirements.txt          # unpinned runtime deps for simple installs
├── requirements.lock.txt     # pinned deps used in Docker and CI
├── requirements-dev.txt      # lockfile plus pytest, httpx2, ruff
└── .env.example
```

## License

This project is released under the MIT License, and `LICENSE` contains the full text attributed to Copyright (c) 2026 Juan Diego Peña Mayorga.