# penguins — agent instructions

## Quick start

```bash
uv sync                         # install all deps (prod + dev) — use `uv run` for Python commands
cp .env.example .env            # if missing; edit DATABASE_URL etc. (a .env already exists here)
uv run python manage.py migrate
uv run python manage.py runserver
```

## Commands

| Action          | Command                                                                                                  |
| --------------- | -------------------------------------------------------------------------------------------------------- |
| Run all tests   | `uv run python manage.py test --noinput`                                                                 |
| Run single test | `uv run python manage.py test observations.tests.test_views.PenguinsViewsTest.test_homepage`             |
| Lint Python     | `ruff check .`                                                                                           |
| Lint templates  | `djlint penguins/templates observations/templates --lint`                                                |
| Format          | `ruff format .`                                                                                          |
| Import videos   | `uv run python manage.py video_import [--year YYYY]`                                                     |
| Collect static  | `uv run python manage.py collectstatic --noinput`                                                        |
| Docker build    | `docker build -t penguins .`                                                                             |

**Order for verification:** `ruff check . && uv run python manage.py test --noinput` (no typecheck step — none configured).

## Architecture

- **Django 5.2** project with one app: `observations/`
- Package manager: **uv** only (no pip, no pip-compile, no Poetry)
- **PostGIS** database with `django.contrib.gis`
- **Azure blob storage** (`django-storages[azure]`) for video files — `AZURE_*` env vars required
- **SSO** via `dbca_utils.middleware.SSOLoginMiddleware`
- App URLs mounted at `/` (not `/observations/`)
- WSGI entrypoint loads `.env` via `python-dotenv` before Django boot
- Static files served by **WhiteNoise** (Brotli-compressed)

## Testing

- Tests run with Django's built-in runner (no pytest)
- Fixtures are built with **model-bakery** (`from model_bakery import baker`, `baker.make(...)`) — do not add back mixer or hand-rolled `Model.objects.create()` factories in tests
- `User`/`Group` fixtures use `create_user`/`create_superuser` because tests log in with those passwords
- File-backed tests use `@override_settings` with `InMemoryStorage`
- The test runner creates `test_<db>` — the local Postgres role needs `CREATEDB` and PostGIS available (CI provides a superuser PostGIS service container instead)

## Ruff quirks

- Line length: **140** (not 88 or 120)
- **E501** (line too long) and **E722** (bare except) are **ignored** project-wide

## CI (GitHub Actions)

| Workflow          | What it does                                                                                                                  |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `run-tests.yml`   | Django unit tests on push/PR to `main`: PostGIS service container (`postgis/postgis:16-3.5-alpine`), installs GDAL, `uv sync`, `collectstatic`, then `manage.py test --noinput --failfast` |
| `multi-build.yml` | Builds **multi-arch (amd64 + arm64)** image via Buildx/QEMU, pushes to GHCR, then **Anchore** vulnerability scan (SARIF upload, severity cutoff `high`) |
| `secret-scan.yml` | TruffleHog secret scan on push/PR                                                                                             |

## Kustomize / deploy

- Kustomize in `kustomize/` — base + overlays: `prod` (hourly import, cron `5 * * * *`), `uat` (daily import, cron `5 7 * * *`)
- Workloads pinned to **arm64 nodes** via `nodeSelector`/affinity in `kustomize/base/`
- Image: `ghcr.io/dbca-wa/penguins`

## Important gotchas

- `.env` files with secrets **committed to the repo** (dev, prod, uat) — do not commit additional secrets
- Pre-commit hook runs TruffleHog (`trufflehog git file://. --since-commit HEAD --only-verified --fail --no-update`)
- Python base image in Dockerfile comes from the Docker Hub hardened images registry (`dhi.io/python:3.13-debian13-dev`, with a `ghcr.io/astral-sh/uv` build stage)
- No `make`, no `package.json`, no Node tooling — all JS from CDNs
- `test_video.mp4` is a real binary fixture checked into git (~400 KB)
- **Do not alter environment settings** (database, Postgres roles/extensions, containers, kustomize prod/uat) to make tests or tooling pass — fix at the project level or ask first
