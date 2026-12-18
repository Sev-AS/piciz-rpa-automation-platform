<div align="center">

# PICIZ RPA Automation Platform

**Production-grade containerized Robotic Process Automation (RPA) platform for automated visitor registration in the PICIZ enterprise portal.**

[![CI](https://github.com/Sev-AS/piciz-rpa-automation-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/Sev-AS/piciz-rpa-automation-platform/actions/workflows/ci.yml)
![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-009688?logo=fastapi&logoColor=white)
![Robot Framework](https://img.shields.io/badge/Robot%20Framework-7.0+-000000?logo=robotframework&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-Browser-2EAD33?logo=playwright&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-Workflows-EA4B71?logo=n8n&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

</div>

---

## Context & Technical Challenges Solved

> **End-to-End Workflow Scope:** In the full Campuslands visitor-registration flow, external form submissions enter via **Tally.so** webhooks into **n8n**, and operational records stored in **PostgreSQL** feed downstream reporting in **Looker Studio**. This repository packages the core self-hosted execution stack (`PostgreSQL`, `n8n`, `FastAPI`, and `Robot Framework / Playwright`) with zero real credentials or PII so anyone can test and validate the automation engine locally.

Manual visitor registration in legacy enterprise portals (such as **PICIZ**, built on AngularJS) is slow, prone to human error, and hard to integrate because it exposes no public API.

This platform solves the problem end-to-end using a decoupled **Docker Compose** architecture:

| Technical challenge | Implemented solution |
| :--- | :--- |
| **No official API on the target portal** | Headless browser automation with **Robot Framework + Playwright** wrapped behind a modern **FastAPI** REST API. |
| **Complex AngularJS controls** | Direct synchronization of `angular.element(el).scope()` with `$apply()` and 0-based date handling for time and calendar pickers. |
| **Collisions from concurrent executions** | Thread-safe concurrency lock (`threading.Lock`) returning `409 Conflict` if a Chromium browser is already active, plus a configurable timeout (`504 Gateway Timeout`). |
| **Credential security & privacy (PII)** | Zero secrets in the repository, constant-time `X-API-Key` authentication (`secrets.compare_digest`), password masking in RPA logs (`Fill Secret`), and ports bound strictly to `127.0.0.1`. |
| **Safe testing without affecting production** | `RPA_DRY_RUN=true` switch that executes the full flow and captures visual evidence without clicking **Save** until explicitly enabled. |

---

## Architecture

```mermaid
flowchart LR
    Client["Client / Webhook"] -->|"Optional (--profile tunnel)"| Ngrok["ngrok"]
    Ngrok --> N8N["n8n (Port 5678)"]
    Client --> N8N
    N8N -->|"INSERT visitor"| PG[("PostgreSQL 16 (Port 5432)")]
    N8N -->|"POST + X-API-Key"| API["FastAPI rpa-api (Port 8000)"]
    API -->|"Controlled subprocess"| RF["Robot Framework + Playwright"]
    RF -->|"SELECT latest visitor"| PG
    RF -->|"Headless Chromium"| PICIZ["PICIZ Web Portal"]
```

### Stack Components

| Service | Technology | Local port | Responsibility |
| :--- | :--- | :---: | :--- |
| `postgres` | PostgreSQL 16 Alpine | `127.0.0.1:5432` | Stores the `n8n` database (`n8n_db`) and visitor records (`gestion_usuarios.usuarios`). |
| `n8n` | n8n | `127.0.0.1:5678` | Orchestrates webhooks, transforms data, inserts into PostgreSQL, and triggers the RPA microservice. |
| `rpa-api` | FastAPI + Robot Framework + Playwright | `127.0.0.1:8000` | Exposes the REST API (OpenAPI/Swagger), manages concurrency/timeouts, and runs headless Chromium. |
| `ngrok` | ngrok *(optional `tunnel` profile)* | — | Temporarily exposes `n8n` for external webhooks only when `--profile tunnel` is enabled. |

> **Additional technical documentation:**
> - [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — Sequence diagram, engineering decisions, and data model.
> - [docs/N8N_INTEGRATION.md](docs/N8N_INTEGRATION.md) — Step-by-step guide to connect n8n workflows with PostgreSQL and `rpa-api`.
> - [SECURITY.md](SECURITY.md) — Security policy and implemented controls.

---

## Project Structure

```text
piciz-rpa-automation-platform/
├── .github/
│   ├── workflows/ci.yml              # CI pipeline: Compose validation, Ruff, Unit Tests, and Robot AST
│   └── pull_request_template.md      # Standard PR review template
├── database/
│   ├── init.sql                      # Database creation, usuarios table, and timestamp index
│   └── seed.example.sql              # Synthetic data (no PII) for local testing
├── docs/
│   ├── ARCHITECTURE.md               # Technical architecture, sequence, and data model
│   └── N8N_INTEGRATION.md            # Integration guide for n8n nodes
├── services/
│   └── rpa-api/
│       ├── app/
│       │   ├── config.py             # Typed, immutable configuration loaded from environment
│       │   ├── main.py               # FastAPI endpoints and X-API-Key authentication
│       │   ├── models.py             # Pydantic v2 contracts with OpenAPI examples
│       │   └── runner.py             # Thread-safe runner with Lock, timeout, and observability
│       ├── robot/
│       │   ├── rpa_login.robot       # High-level RPA suite with Suite Teardown
│       │   └── resources/
│       │       └── keywords.resource # Reusable keywords (SQL COALESCE, Fill Secret, AngularJS)
│       ├── tests/
│       │   └── test_api.py           # 8 hermetic unit tests with mocks
│       ├── .dockerignore
│       ├── Dockerfile                # Playwright + Node 20 image with native HEALTHCHECK
│       ├── pyproject.toml            # Ruff rules (code quality and security)
│       └── requirements.txt
├── .env.example                      # Documented environment variable template
├── .gitignore
├── CONTRIBUTING.md
├── docker-compose.yml                # Multi-service orchestration with healthchecks and isolated network
├── LICENSE
├── Makefile                          # Quick commands for development and operations
├── README.md
└── SECURITY.md
```

---

## Quick Start

### Prerequisites

- **Docker** and **Docker Compose v2+**
- *(Optional)* **Make** and **Python 3.10+** (to run local tests outside Docker)

### 1. Clone the repository and configure environment variables

```bash
git clone https://github.com/Sev-AS/piciz-rpa-automation-platform.git
cd piciz-rpa-automation-platform
cp .env.example .env
# Or with Make:
make setup
```

Edit `.env` and set your credentials for `POSTGRES_PASSWORD`, `API_KEY`, `PICIZ_USER`, and `PICIZ_PASSWORD`.

### 2. Start the environment

```bash
# Start postgres, n8n, and rpa-api
docker compose up --build -d

# (Optional) Include the public ngrok tunnel
docker compose --profile tunnel up --build -d
```

### 3. Load synthetic sample data (optional)

```bash
make seed
```

### 4. Verify service health

```bash
docker compose ps
curl http://localhost:8000/health
```

- **Swagger UI (API Docs):** `http://localhost:8000/docs`
- **n8n UI:** `http://localhost:5678`

---

## API Reference

| Method | Endpoint | Auth (`X-API-Key`) | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/health` | Public | Checks microservice availability. |
| `GET` | `/api/v1/rpa/status` | Required* | Checks whether an execution is active and returns metadata from the last run. |
| `POST` | `/api/v1/rpa/register-visitor` | Required* | Triggers the RPA suite to register the latest visitor in PICIZ. |
| `GET` | `/ejecutar-login` | Required* | Backward-compatible alias for earlier n8n workflows. |

*\*Required whenever `API_KEY` has a value defined in `.env`.*

### Example invocation

```bash
curl -X POST http://localhost:8000/api/v1/rpa/register-visitor \
  -H "X-API-Key: your_api_key"
```

Success response (`200 OK`):

```json
{
  "status": "success",
  "mensaje": "Bot ejecutado correctamente",
  "returncode": 0,
  "duration_seconds": 14.32,
  "salida": "Registrar Ultimo Visitante En PICIZ | PASS |",
  "error_log": ""
}
```

### Handled status codes

- `200 OK`: Suite executed successfully.
- `401 Unauthorized`: Missing or invalid `X-API-Key` header.
- `409 Conflict`: A bot execution is already in progress.
- `500 Internal Server Error`: Failure during Robot Framework execution (includes `returncode` and `error_log`).
- `504 Gateway Timeout`: Execution exceeded `RPA_TIMEOUT_SECONDS`.

---

## Key Environment Variables

| Variable | Description | Default value |
| :--- | :--- | :--- |
| `BIND_HOST` | Network interface where ports are published | `127.0.0.1` |
| `POSTGRES_USER` | PostgreSQL username | `piciz_admin` |
| `POSTGRES_PASSWORD` | PostgreSQL password | *(required)* |
| `RPA_DB_NAME` | Visitor database name | `gestion_usuarios` |
| `API_KEY` | Token for `X-API-Key` header | *(recommended)* |
| `PICIZ_URL` | PICIZ portal login URL | `https://picizweb31.grupozfb.com/picizweb/#/home` |
| `PICIZ_USER` | PICIZ portal username | *(required)* |
| `PICIZ_PASSWORD` | PICIZ portal password | *(required)* |
| `RPA_DRY_RUN` | If `true`, skips the final click on **Save** | `true` |
| `RPA_HEADLESS` | Runs Chromium without a graphical UI | `true` |
| `RPA_TIMEOUT_SECONDS` | Maximum time per bot execution (seconds) | `120` |

---

## Testing, Linting, and CI/CD

The repository includes a [GitHub Actions](.github/workflows/ci.yml) pipeline that runs automatically on every push and pull request:

1. Validation of `docker-compose.yml` (base profile and `tunnel` profile).
2. Static analysis and security rules with **Ruff**.
3. Suite of 8 hermetic API unit tests (`unittest` + `TestClient` + mocks).
4. AST syntax validation of the **Robot Framework** suite.

Local commands via `Makefile`:

```bash
make validate   # Validate docker-compose.yml (base profile and tunnel profile)
make lint       # Run static analysis with Ruff on app/ and tests/
make test       # Run the API unit test suite
make logs       # Follow logs across all containers
make down       # Stop and remove containers
```

---

## Author

**Sebastian Montoya Ochoa** — [@Sev-AS](https://github.com/Sev-AS)

## License

Distributed under the [MIT](LICENSE) license.
