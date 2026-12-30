[🇫🇷 Version française](README.fr.md) | 🇬🇧 English version

---

# 📡 CC-Beacon

> *Lightweight Claude Code task tracker: a FastAPI service on a VPS that stores structured JSON work files, served behind Traefik and readable from any smartphone.*

![Python](https://img.shields.io/badge/Python-3.14+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2022-F7DF1E?logo=javascript&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
[![CI](https://github.com/MarvinLeRouge/CC-Beacon/actions/workflows/ci.yml/badge.svg)](https://github.com/MarvinLeRouge/CC-Beacon/actions/workflows/ci.yml)
[![Coverage](https://img.shields.io/codecov/c/github/MarvinLeRouge/CC-Beacon?label=coverage&logo=codecov)](https://app.codecov.io/gh/MarvinLeRouge/CC-Beacon)
[![License](https://img.shields.io/github/license/MarvinLeRouge/CC-Beacon?cacheSeconds=3600)](LICENSE)

## 💡 Concept

Standard Claude Code sessions produce a stream of steps and decisions that are invisible once the terminal closes. **CC-Beacon** makes that work visible: every session writes a structured JSON file (a *work*) describing its steps, status, and duration, pushed over HTTP to a small FastAPI service. The API is the single source of truth: it stores the data, computes the index, and serves the mobile interface itself, behind a Bearer-token-protected API and a bookmarkable URL.

The tracking hierarchy is intentionally flat:

```
project
└── sl1  (label is configurable: "module", "feature", "component"…)
    └── work
        └── steps
```

---

## 📸 Screenshots

### Projects view

[![Projects view](docs/screenshots/projects.png)](docs/screenshots/projects.png)

### SL1 view: modules within a project

[![SL1 view: modules within a project](docs/screenshots/sl1.png)](docs/screenshots/sl1.png)

### Works view: all works collapsed

[![Works view: all works collapsed](docs/screenshots/works.png)](docs/screenshots/works.png)

### Works view: done work expanded

[![Works view: done work expanded](docs/screenshots/work-done.png)](docs/screenshots/work-done.png)

### Works view: in-progress work expanded

[![Works view: in-progress work expanded](docs/screenshots/work-in-progress.png)](docs/screenshots/work-in-progress.png)

---

## 🧱 Tech stack

### Backend
- **FastAPI**: Python web framework, serves both the API and the static mobile interface
- **Pydantic**: request/response validation
- **uvicorn**: ASGI server

### Frontend
- **Vanilla JavaScript** (ES2022): no framework, no build step
- **Vanilla CSS**: custom properties for theming (dark/light), no framework

### DevOps & deployment
- **Docker**: single production image
- **GitHub Container Registry (GHCR)**: image hosting
- **Traefik**: reverse proxy, automatic TLS
- **GitHub Actions**: CI/CD

### Testing & quality
- **Pytest** + **pytest-cov**: test suite and coverage
- **Codecov**: coverage tracking and reporting
- **Ruff**: linting and formatting
- **Mypy**: static type checking
- **pip-audit**: dependency vulnerability scanning
- **pre-commit**: local quality gate

---

## 🏗️ Architecture

1. **Claude Code hook**: a `Stop` hook in `~/.claude/settings.json` calls `scripts/update_work.sh --sync-only` at the end of each session
2. **HTTP client**: the script pushes work updates to the API (`POST /api/work`) and caches the returned index locally; no SSH, no rsync
3. **FastAPI + Traefik**: a single container serves the mobile interface (`GET /`, `GET /app.js`) and the REST API (`/api/*`, protected by `Authorization: Bearer`), behind a Traefik reverse proxy with automatic TLS
4. **Mobile interface**: `web/index.html` + `web/app.js` call the API and render project/sl1/work views with pagination, deletion, and auto-refresh when a work is `in_progress`
5. **CI/CD deploy**: pushing to `main` triggers `.github/workflows/ci.yml` (ruff, mypy, pytest); on success, `.github/workflows/build-push-deploy.yml` builds the API image, pushes it to GHCR, and deploys it to the VPS over SSH

### Data structure and repository layout

See [`docs/architecture/api_architecture.md`](docs/architecture/api_architecture.md) for the work/index JSON schemas and the repository layout.

---

## 🧮 Progress calculation

**Work**: `steps done / steps total`

**SL1**
- Phase 1 (fewer than 2 completed works on this sl1): `works done / works total`
- Phase 2 (2 or more completed works): weighted by rolling average duration
  - Weight of each work = its actual duration (`started_at` → `updated_at`)
  - Estimated duration of remaining works = average of completed works on this sl1
  - Formula: `Σ duration of completed works / Σ estimated duration of all works`

**Project**: simple average of all sl1 progress values

---

## 🤖 Claude Code integration

Add the following hook to `~/.claude/settings.json` so the script syncs automatically at the end of each Claude Code session:

```json
{
  "hooks": {
    "Stop": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "~/projets/CC-Beacon/scripts/update_work.sh --sync-only"
          }
        ]
      }
    ]
  }
}
```

The `--sync-only` flag skips work creation and just refreshes the local `index.json` cache from `GET /api/index`: it acts as a safety net. During the session, call the script explicitly with full arguments to create and update a work.

---

## 🎨 Interface

`web/index.html` + `web/app.js` form a mobile-first app (vanilla HTML/CSS/JS, no build step), served directly by the API. Dark mode follows the OS preference by default, with a manual toggle in the header (persisted per device). Access is gated by a token entered once per device (cached in `localStorage`, never carried in a URL) and sent as `Authorization: Bearer` on every API call.

| View | Description |
|------|-------------|
| **Projects** | List of projects with aggregated progress bar |
| **SL1** | List of sl1 entries for a project, with weighted progress |
| **Works** | Paginated list of works for an sl1, with step detail on tap |

- Done works show: `Completed on DD/MM HH:mm · X min`
- In-progress works with steps done show: `Estimated end in X min`
- In-progress works with no steps done show: `Running for X min`
- When any work has `status: in_progress`, the page automatically refreshes every 30 seconds; the live indicator is scoped to whatever view is currently visible
- Projects and sl1 entries can be deleted from their list view, through an in-app confirmation sheet (not a native browser dialog; cannot be undone)
- Cards are keyboard-navigable (`Tab` + `Enter`/`Space`), and step status icons carry a screen-reader label

---

## 🚀 Getting started

**Prerequisites:** Python 3.14+ and [uv](https://docs.astral.sh/uv/), plus `jq` and `curl` for the script.

```bash
git clone https://github.com/MarvinLeRouge/CC-Beacon.git && cd CC-Beacon
(cd api && uv sync)
TOKEN=dev-token CC_BEACON_DATA_DIR=/tmp/cc-beacon uv run --project api uvicorn api.main:app --reload --port 8000
```

Open `http://localhost:8000` and enter the token `dev-token`. No Docker is needed locally.

To create a first work, from another terminal at the project root:

```bash
mkdir -p ~/.CC-Beacon
cp -n config.example.json ~/.CC-Beacon/config.json   # then set token to dev-token and base_url to http://localhost:8000
./scripts/update_work.sh --project demo --sl1 setup --title "First work" --status in_progress \
  --steps '[{"label":"Try the API","status":"done"}]'
```

---

## ⚙️ Configuration

`config.example.json` is the versioned template. Copy it to `~/.CC-Beacon/config.json` and fill in the real values.

```json
{
  "token": "your-secret-token",
  "base_url": "https://beacon.your-domain.com",
  "sl1_label": "module"
}
```

`~/.CC-Beacon/` is outside the repository, so the token is never committed.

---

## 📡 API

See [`docs/api/api_endpoints.md`](docs/api/api_endpoints.md) for the full route reference.

---

## 🧪 Testing

```bash
(cd api && uv sync)   # creates api/.venv from api/uv.lock

# API tests (27 tests)
uv run --project api pytest api/tests --cov=api --cov-config=api/pyproject.toml --cov-report=term-missing -v
```

Quality gate (also run automatically by `.github/workflows/ci.yml` and the local pre-commit hook):
```bash
uv run --project api ruff check api/
uv run --project api ruff format --check api/
cd api && uv run mypy .
```

Coverage thresholds (`codecov.yml`, blocking): project 85% (±2%), patch 90% (±5%).

---

## 🐳 Deployment

See [`docs/operations.md`](docs/operations.md) for the deployment pipeline, server layout, and configuration.

---

## 🔒 Security

- **Auth**: every `/api/*` route requires `Authorization: Bearer <token>`, checked with a timing-safe comparison; failed attempts are throttled per IP (20/min)
- **Input validation**: work ids are restricted to `[A-Za-z0-9_-]+` (prevents path traversal into the storage directory); text fields are length-bounded
- **Headers**: CSP (`script-src 'self'`, no inline/external scripts), HSTS, X-Content-Type-Options, X-Frame-Options, Referrer-Policy, Permissions-Policy
- **No public API docs**: `/docs`, `/redoc`, `/openapi.json` are disabled; no reason to expose the API schema to unauthenticated visitors
- **No secrets in the client**: the token lives in `localStorage`, entered once per device, never carried in a URL, query string, or `Referer` header
- **Errors**: unhandled exceptions are logged server-side with request context and return a generic message; no internals ever reach the client
- **Supply chain**: dependencies pinned to exact versions, scanned with `pip-audit` in CI on every push/PR

---

## 🗺️ Roadmap

Both major versions are complete: v1.0.0 (nginx + rsync, 8 phases) and v2.0.0
(FastAPI + GHCR, 7 phases). See [`docs/roadmap.md`](docs/roadmap.md) for the
full phase-by-phase detail.

---

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the setup, the branch and commit conventions, and the pull request process.

---

## 📋 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
