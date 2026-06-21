# ERP_System

Secure bilingual (Arabic-RTL / English-LTR) institutional/government ERP — active development, deployed to speedit-iq.com via Hostinger. RBAC + clearance levels + append-only audit log, all enforced server-side.

## Stack

- Backend: Python 3.12, Django 5.1 + DRF 3.15 modular monolith; PostgreSQL 16 (psycopg3, row-level security), Redis (cache/sessions), Celery worker, gunicorn. Argon2 hashing, django-csp, django-cors-headers.
- Frontend: React 18 + TypeScript 5.6 + Vite 5; MUI 6 (RTL via stylis-plugin-rtl), TanStack Query 5, react-router-dom 6, i18next, Recharts, MapLibre GL / react-map-gl, tesseract.js (OCR), papaparse/xlsx (import).
- Infra: Docker Compose (base + `.override` dev + `.prod`), GitHub Actions CI (`.github/workflows/ci.yml`); pre-commit, gitleaks, semgrep, bandit gates.

## Structure

| Path | Purpose |
|------|---------|
| `backend/config/` | Django project: `urls.py` (all 27 modules mounted under `/api/<module>/`), `settings/{base,dev,prod,test}.py`, `celery.py`, wsgi/asgi |
| `backend/core/` | Shared: `health/`, `dashboard/`, `aggregation/`, `permissions.py`, `exceptions.py`, `db/`, `management/` (seed cmds) |
| `backend/modules/<name>/` | 27 business modules (iam, personnel, finance, gis, payroll, helpdesk, procurement, inventory, fleet, ...). Each layered: `domain` (rules) / `application` (use-cases + public API) / `infrastructure` (ORM + repos) / `interfaces` (DRF views/serializers/urls) |
| `backend/manage.py` | Backend entry point (defaults to `config.settings.dev`) |
| `backend/entrypoint.sh` | Container start: waits for Postgres; runs migrations only if `RUN_MIGRATIONS=1` |
| `frontend/src/main.tsx` | Frontend entry point; also `App.tsx`, `api/` (client per module), `features/` (~45 page dirs), `auth/`, `i18n/`, `theme/`, `nav/`, `components/`, `tests/` |
| `deploy/nginx-speedit-erp.conf` | Host nginx vhost for production |
| `docker-compose*.yml` | base / `.override` (dev hot-reload) / `.prod` (Hostinger, localhost-only ports) |
| `*.html` at root | Standalone Arabic demo/presentation pages — large (45–276 KB), NOT part of the app, mostly untracked |
| `BUILD_PLAN.md` | Original build spec |

## Commands

```bash
# Docker dev (override auto-applies): postgres host 55432, API host 8001, Vite 5173
docker compose up --build
# Production: docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d   (web on 127.0.0.1:8090)

# Backend (from backend/, venv at backend/.venv)
pip install -e ".[dev]"
python manage.py migrate && python manage.py runserver
python manage.py seed_all          # demo data; logins admin/officer/analyst/hr1 (pw <username>-demo-12345)
pytest                             # coverage gate: --cov-fail-under=80 (settings: config.settings.test)
# Pre-commit gate (from backend/):
ruff check . && ruff format --check . && mypy . && pytest --cov && bandit -r . -c pyproject.toml && semgrep --config .semgrep.yml --error

# Frontend (from frontend/)
npm install && npm run dev          # build: npm run build  (tsc -b && vite build)
npm run lint && npm run typecheck && npm run test   # vitest
```

## Conventions & Gotchas

- THE REPO DIRECTORY NAME ENDS WITH A TRAILING SPACE — always double-quote the path in shell commands. Compose project name is pinned to `erp-system` in docker-compose.yml for this reason.
- Env config in root `.env` (template: `.env.example`). Var NAMES only: DJANGO_SETTINGS_MODULE, DJANGO_SECRET_KEY, DJANGO_DEBUG, DJANGO_ALLOWED_HOSTS, DJANGO_CSRF_TRUSTED_ORIGINS, POSTGRES_DB/USER/PASSWORD/HOST/PORT, REDIS_URL, VITE_API_BASE. Never print values.
- Modules may interact ONLY through each other's `application` layer; security (RBAC + clearance levels 1–4, append-only audit log) is enforced server-side, never UI-only.
- Tests use `config.settings.test`; pytest discovers under `modules/` and `core/`.
- Dev API is published on host port 8001 (8000 often taken locally); `web` healthcheck uses 127.0.0.1 (IPv4) not localhost. Prod publishes only `web` on 127.0.0.1:8090 behind host nginx TLS.
- Only the `api` service runs migrations (`RUN_MIGRATIONS=1`); the Celery `worker` skips them. Settings module is selected per environment via DJANGO_SETTINGS_MODULE (dev/prod/test).

## Do NOT read (large/irrelevant; also denied in .claude/settings.json)

- `frontend/node_modules/`, `frontend/dist/`, `frontend/coverage/`, `frontend/package-lock.json`
- `backend/.venv/`, `backend/erp_backend.egg-info/`, any `__pycache__/`, `.pytest_cache/`, `.mypy_cache/`, `.ruff_cache/`, `.coverage`
- `backend/media/` (runtime uploaded attachments)
- Root `*.html` demo files (45–276 KB each, incl. Arabic-named ones) — open only if explicitly asked
- `.git/`, `.env`, `.env.*`
