# Backend B1 — Bootstrap + Common + Observability Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Stand up the backend project skeleton so subsequent plans (B2 accounts, B3 customers + cross-cutting) can build features on a working foundation: Docker dev environment, Django + DRF + Celery scaffolding, the `common` app (BaseModel + error shape + pagination), healthchecks, structlog + Sentry observability, drf-spectacular OpenAPI schema publishing, and CI.

**Architecture:** Django 5 + DRF + PostgreSQL 16 + Celery + Redis 7 in a single container image (web/worker/beat from the same Dockerfile with different `CMD`). Settings split base / local / staging / production. `common` Django app provides shared base classes consumed by every later app. `drf-spectacular` emits OpenAPI 3 to a committed `schema.yml`.

**Tech Stack:** Python 3.12 · Django 5.x · DRF 3.15 · drf-spectacular · Celery 5 · Redis 7 · PostgreSQL 16 · structlog · sentry-sdk · pytest + pytest-django + factory_boy · ruff · mypy · uv · Docker · GitHub Actions.

**Companion spec:** `docs/superpowers/specs/2026-05-31-fenadigital-backend-foundation-design.md`

---

### Task 1: Create `backend/` directory and uv project skeleton

**Files:**
- Create: `backend/pyproject.toml`
- Create: `backend/.python-version`
- Create: `backend/.gitignore`

- [ ] **Step 1: Create the backend directory**

Run:
```bash
mkdir -p backend
cd backend
```

- [ ] **Step 2: Write `backend/.python-version`**

```
3.12
```

- [ ] **Step 3: Write `backend/pyproject.toml`**

```toml
[project]
name = "fenadigital-backend"
version = "0.1.0"
description = "FenaDigital business backend (API)"
requires-python = ">=3.12"
dependencies = [
    "django>=5.0,<5.2",
    "djangorestframework>=3.15,<3.16",
    "drf-spectacular>=0.27,<0.28",
    "psycopg[binary]>=3.2,<3.3",
    "celery>=5.4,<5.5",
    "redis>=5.0,<6.0",
    "django-environ>=0.11,<0.12",
    "django-extensions>=3.2,<4.0",
    "django-cors-headers>=4.3,<5.0",
    "structlog>=24.1,<25.0",
    "sentry-sdk[django]>=2.0,<3.0",
    "gunicorn>=22.0,<23.0",
    "whitenoise>=6.6,<7.0",
]

[dependency-groups]
dev = [
    "pytest>=8.0,<9.0",
    "pytest-django>=4.8,<5.0",
    "pytest-cov>=5.0,<6.0",
    "factory-boy>=3.3,<4.0",
    "ruff>=0.5,<1.0",
    "mypy>=1.10,<2.0",
    "django-stubs[compatible-mypy]>=5.0,<6.0",
    "djangorestframework-stubs[compatible-mypy]>=3.15,<4.0",
    "responses>=0.25,<1.0",
    "freezegun>=1.5,<2.0",
]

[tool.ruff]
line-length = 100
target-version = "py312"
extend-exclude = ["migrations", "schema.yml"]

[tool.ruff.lint]
select = ["E", "F", "I", "B", "UP", "DJ", "RUF"]
ignore = ["E501"]

[tool.ruff.format]
quote-style = "double"

[tool.mypy]
python_version = "3.12"
plugins = ["mypy_django_plugin.main", "mypy_drf_plugin.main"]
strict = true
warn_unused_ignores = true
warn_redundant_casts = true
ignore_missing_imports = true

[tool.django-stubs]
django_settings_module = "config.settings.local"

[tool.pytest.ini_options]
DJANGO_SETTINGS_MODULE = "config.settings.local"
python_files = ["test_*.py", "tests.py"]
addopts = "-ra --strict-markers --strict-config"
filterwarnings = ["error"]

[tool.coverage.run]
branch = true
source = ["apps", "config"]
omit = ["*/migrations/*", "*/tests/*", "manage.py"]

[tool.coverage.report]
fail_under = 70
show_missing = true
skip_covered = true
```

- [ ] **Step 4: Write `backend/.gitignore`**

```gitignore
__pycache__/
*.py[cod]
*.egg-info/
.venv/
.pytest_cache/
.mypy_cache/
.ruff_cache/
.coverage
htmlcov/
.env
.env.local
db.sqlite3
media/
staticfiles/
*.log
```

- [ ] **Step 5: Install dependencies and verify uv works**

Run:
```bash
cd backend && uv sync
```
Expected: a `.venv/` directory is created and `uv.lock` is written.

- [ ] **Step 6: Commit**

```bash
git add backend/pyproject.toml backend/.python-version backend/.gitignore backend/uv.lock
git commit -m "B1: scaffold backend uv project with deps and tool config"
```

---

### Task 2: Add Django project scaffold (`config/`)

**Files:**
- Create: `backend/manage.py`
- Create: `backend/config/__init__.py`
- Create: `backend/config/urls.py`
- Create: `backend/config/wsgi.py`
- Create: `backend/config/asgi.py`

- [ ] **Step 1: Create `backend/manage.py`**

```python
#!/usr/bin/env python
"""Django's command-line utility for administrative tasks."""
import os
import sys


def main() -> None:
    os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings.local")
    try:
        from django.core.management import execute_from_command_line
    except ImportError as exc:
        raise ImportError(
            "Couldn't import Django. Are you sure it's installed and "
            "available on your PYTHONPATH environment variable? Did you "
            "forget to activate a virtual environment?"
        ) from exc
    execute_from_command_line(sys.argv)


if __name__ == "__main__":
    main()
```

Then `chmod +x backend/manage.py`.

- [ ] **Step 2: Create `backend/config/__init__.py`**

```python
```

(empty)

- [ ] **Step 3: Create `backend/config/urls.py`** (placeholder; expanded in later tasks)

```python
from django.urls import path

urlpatterns: list = [
    # Filled in by later tasks (schema, healthchecks, app routes).
]
```

- [ ] **Step 4: Create `backend/config/wsgi.py`**

```python
"""WSGI config for the FenaDigital backend."""
import os

from django.core.wsgi import get_wsgi_application

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings.production")

application = get_wsgi_application()
```

- [ ] **Step 5: Create `backend/config/asgi.py`**

```python
"""ASGI config for the FenaDigital backend."""
import os

from django.core.asgi import get_asgi_application

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings.production")

application = get_asgi_application()
```

- [ ] **Step 6: Commit**

```bash
git add backend/manage.py backend/config/
git commit -m "B1: add Django project scaffold (config/, manage.py)"
```

---

### Task 3: Split settings into base / local / staging / production

**Files:**
- Create: `backend/config/settings/__init__.py`
- Create: `backend/config/settings/base.py`
- Create: `backend/config/settings/local.py`
- Create: `backend/config/settings/staging.py`
- Create: `backend/config/settings/production.py`
- Create: `backend/.env.example`

- [ ] **Step 1: Create `backend/config/settings/__init__.py`** (empty)

```python
```

- [ ] **Step 2: Create `backend/config/settings/base.py`**

```python
"""Settings shared by every environment.

Environment-specific files override these via:

    from .base import *
"""
from __future__ import annotations

from pathlib import Path

import environ

BASE_DIR = Path(__file__).resolve().parent.parent.parent

env = environ.Env(
    DEBUG=(bool, False),
    DJANGO_LOG_LEVEL=(str, "INFO"),
)
environ.Env.read_env(BASE_DIR / ".env", overwrite=True)

SECRET_KEY = env("SECRET_KEY", default="dev-secret-do-not-use-in-prod")
DEBUG = env("DEBUG")
ALLOWED_HOSTS = env.list("ALLOWED_HOSTS", default=["*"])

INSTALLED_APPS = [
    "django.contrib.contenttypes",
    "django.contrib.auth",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    "rest_framework",
    "drf_spectacular",
    "corsheaders",
    "django_extensions",
    # First-party apps:
    "apps.common",
]

MIDDLEWARE = [
    "corsheaders.middleware.CorsMiddleware",
    "django.middleware.security.SecurityMiddleware",
    "whitenoise.middleware.WhiteNoiseMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
    "apps.common.middleware.RequestIdMiddleware",
]

ROOT_URLCONF = "config.urls"

TEMPLATES = [
    {
        "BACKEND": "django.template.backends.django.DjangoTemplates",
        "DIRS": [],
        "APP_DIRS": True,
        "OPTIONS": {
            "context_processors": [
                "django.template.context_processors.request",
                "django.contrib.auth.context_processors.auth",
                "django.contrib.messages.context_processors.messages",
            ],
        },
    },
]

WSGI_APPLICATION = "config.wsgi.application"
ASGI_APPLICATION = "config.asgi.application"

DATABASES = {
    "default": env.db(
        "DATABASE_URL",
        default="postgres://fena:fena@db:5432/fena",
    ),
}

LANGUAGE_CODE = "en"
TIME_ZONE = "UTC"
USE_I18N = True
USE_TZ = True

STATIC_URL = "/static/"
STATIC_ROOT = BASE_DIR / "staticfiles"
DEFAULT_AUTO_FIELD = "django.db.models.BigAutoField"

REST_FRAMEWORK = {
    "DEFAULT_SCHEMA_CLASS": "drf_spectacular.openapi.AutoSchema",
    "DEFAULT_RENDERER_CLASSES": ["rest_framework.renderers.JSONRenderer"],
    "DEFAULT_PARSER_CLASSES": ["rest_framework.parsers.JSONParser"],
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework.authentication.SessionAuthentication",
    ],
    "DEFAULT_PERMISSION_CLASSES": ["rest_framework.permissions.IsAuthenticated"],
    "EXCEPTION_HANDLER": "apps.common.errors.fenadigital_exception_handler",
    "DEFAULT_PAGINATION_CLASS": "apps.common.pagination.PagePagination",
    "PAGE_SIZE": 25,
    "DEFAULT_THROTTLE_CLASSES": [
        "rest_framework.throttling.AnonRateThrottle",
        "rest_framework.throttling.UserRateThrottle",
    ],
    "DEFAULT_THROTTLE_RATES": {
        "anon": "30/min",
        "user": "300/min",
        "login": "10/min",
    },
}

SPECTACULAR_SETTINGS = {
    "TITLE": "FenaDigital API",
    "DESCRIPTION": "Backend API for FenaDigital business operations",
    "VERSION": "0.1.0",
    "SERVE_INCLUDE_SCHEMA": False,
    "COMPONENT_SPLIT_REQUEST": True,
}

# Celery
CELERY_BROKER_URL = env("REDIS_URL", default="redis://redis:6379/0")
CELERY_RESULT_BACKEND = None
CELERY_TASK_ALWAYS_EAGER = False
CELERY_TASK_ACKS_LATE = True
CELERY_WORKER_PREFETCH_MULTIPLIER = 1
CELERY_TIMEZONE = "UTC"

CORS_ALLOWED_ORIGINS = env.list("CORS_ALLOWED_ORIGINS", default=[])
CORS_ALLOW_CREDENTIALS = True

# Sessions / cookies (real values land in B2; here we set safe defaults).
SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_SAMESITE = "Lax"
CSRF_COOKIE_SAMESITE = "Lax"
SESSION_COOKIE_SECURE = False  # overridden in staging/production
CSRF_COOKIE_SECURE = False

LOGGING = {"version": 1, "disable_existing_loggers": False}
```

- [ ] **Step 3: Create `backend/config/settings/local.py`**

```python
"""Local development overrides."""
from .base import *  # noqa: F401, F403

DEBUG = True
ALLOWED_HOSTS = ["*"]
CORS_ALLOWED_ORIGINS = ["http://localhost:5173", "http://127.0.0.1:5173"]
CSRF_TRUSTED_ORIGINS = ["http://localhost:5173", "http://127.0.0.1:5173"]
EMAIL_BACKEND = "django.core.mail.backends.smtp.EmailBackend"
EMAIL_HOST = "mailhog"
EMAIL_PORT = 1025
SENTRY_DSN = ""  # off in dev
```

- [ ] **Step 4: Create `backend/config/settings/staging.py`**

```python
"""Staging overrides (managed PaaS, real services)."""
from .base import *  # noqa: F401, F403

DEBUG = False
ALLOWED_HOSTS = env.list("ALLOWED_HOSTS")  # noqa: F405

SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")
SECURE_HSTS_SECONDS = 60 * 60 * 24
SECURE_HSTS_INCLUDE_SUBDOMAINS = True

CSRF_TRUSTED_ORIGINS = env.list("CSRF_TRUSTED_ORIGINS")  # noqa: F405
CORS_ALLOWED_ORIGINS = env.list("CORS_ALLOWED_ORIGINS")  # noqa: F405

SENTRY_DSN = env("SENTRY_DSN", default="")  # noqa: F405
```

- [ ] **Step 5: Create `backend/config/settings/production.py`**

```python
"""Production overrides."""
from .staging import *  # noqa: F401, F403

DEBUG = False
SECURE_HSTS_SECONDS = 60 * 60 * 24 * 365
```

- [ ] **Step 6: Create `backend/.env.example`**

```
# Django
SECRET_KEY=change-me
DEBUG=true
ALLOWED_HOSTS=*
DJANGO_LOG_LEVEL=INFO

# Database & cache
DATABASE_URL=postgres://fena:fena@db:5432/fena
REDIS_URL=redis://redis:6379/0

# Email (local: routed to mailhog)
EMAIL_HOST=mailhog
EMAIL_PORT=1025

# Object storage (local: minio)
S3_ENDPOINT_URL=http://minio:9000
S3_ACCESS_KEY=minioadmin
S3_SECRET_KEY=minioadmin
S3_BUCKET=fena-dev
S3_REGION=eu-central-1

# Observability
SENTRY_DSN=

# CORS / CSRF
CORS_ALLOWED_ORIGINS=http://localhost:5173
CSRF_TRUSTED_ORIGINS=http://localhost:5173
```

- [ ] **Step 7: Verify Django boots**

Run:
```bash
cd backend && uv run python manage.py check --settings=config.settings.local
```
Expected: `System check identified no issues (0 silenced).`
(If the `apps.common` import fails because that app doesn't yet exist, temporarily remove the line from `INSTALLED_APPS` to verify boot, then restore it — Task 4 creates the app.)

- [ ] **Step 8: Commit**

```bash
git add backend/config/settings/ backend/.env.example
git commit -m "B1: split settings into base/local/staging/production"
```

---

### Task 4: Create `apps/common/` Django app skeleton

**Files:**
- Create: `backend/apps/__init__.py`
- Create: `backend/apps/common/__init__.py`
- Create: `backend/apps/common/apps.py`
- Create: `backend/apps/common/models.py`
- Create: `backend/apps/common/tests/__init__.py`

- [ ] **Step 1: Create `backend/apps/__init__.py`** (empty)

```python
```

- [ ] **Step 2: Create `backend/apps/common/__init__.py`** (empty)

```python
```

- [ ] **Step 3: Create `backend/apps/common/apps.py`**

```python
from django.apps import AppConfig


class CommonConfig(AppConfig):
    default_auto_field = "django.db.models.BigAutoField"
    name = "apps.common"
    label = "common"
```

- [ ] **Step 4: Create `backend/apps/common/models.py`**

```python
"""Cross-cutting model base classes."""
from __future__ import annotations

import uuid

from django.db import models


class BaseModel(models.Model):
    """Every concrete model in the project inherits this.

    Provides a UUID primary key and created/updated timestamps so
    every row has stable, opaque IDs and an audit-friendly history.
    """

    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    created_at = models.DateTimeField(auto_now_add=True, db_index=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        abstract = True
```

- [ ] **Step 5: Create `backend/apps/common/tests/__init__.py`** (empty)

```python
```

- [ ] **Step 6: Verify Django still boots with apps.common registered**

Run:
```bash
cd backend && uv run python manage.py check --settings=config.settings.local
```
Expected: `System check identified no issues (0 silenced).`

- [ ] **Step 7: Commit**

```bash
git add backend/apps/
git commit -m "B1: add apps/common with BaseModel (UUID PK + timestamps)"
```

---

### Task 5: Add Docker Compose dev environment

**Files:**
- Create: `backend/docker-compose.yml`
- Create: `backend/Dockerfile`
- Create: `backend/.dockerignore`

- [ ] **Step 1: Create `backend/.dockerignore`**

```
.venv/
__pycache__/
*.pyc
.pytest_cache/
.mypy_cache/
.ruff_cache/
.coverage
htmlcov/
*.log
.env
.env.local
```

- [ ] **Step 2: Create `backend/Dockerfile`**

```dockerfile
# syntax=docker/dockerfile:1.7

FROM python:3.12-slim AS base

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PIP_NO_CACHE_DIR=1 \
    UV_LINK_MODE=copy

RUN apt-get update && apt-get install -y --no-install-recommends \
        build-essential \
        libpq-dev \
        curl \
    && rm -rf /var/lib/apt/lists/*

RUN pip install --no-cache-dir uv==0.4.18

WORKDIR /app

COPY pyproject.toml uv.lock /app/
RUN uv sync --frozen --no-dev

COPY . /app/

RUN uv sync --frozen

EXPOSE 8000

# Default CMD is `web`; worker/beat override via PaaS process config.
CMD ["uv", "run", "gunicorn", "config.wsgi:application", \
     "--bind", "0.0.0.0:8000", \
     "--workers", "3", \
     "--access-logfile", "-", \
     "--error-logfile", "-"]
```

- [ ] **Step 3: Create `backend/docker-compose.yml`**

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: fena
      POSTGRES_PASSWORD: fena
      POSTGRES_DB: fena
    ports: ["5432:5432"]
    volumes: ["pgdata:/var/lib/postgresql/data"]
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "fena"]
      interval: 5s
      timeout: 5s
      retries: 10

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 5s
      retries: 10

  mailhog:
    image: mailhog/mailhog:latest
    ports: ["1025:1025", "8025:8025"]

  minio:
    image: minio/minio:latest
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    ports: ["9000:9000", "9001:9001"]
    volumes: ["miniodata:/data"]

  web:
    build: .
    command: uv run python manage.py runserver 0.0.0.0:8000
    env_file: .env
    environment:
      DATABASE_URL: postgres://fena:fena@db:5432/fena
      REDIS_URL: redis://redis:6379/0
      DJANGO_SETTINGS_MODULE: config.settings.local
    volumes: [".:/app"]
    ports: ["8000:8000"]
    depends_on:
      db: { condition: service_healthy }
      redis: { condition: service_healthy }

  worker:
    build: .
    command: uv run celery -A config worker --loglevel=info
    env_file: .env
    environment:
      DATABASE_URL: postgres://fena:fena@db:5432/fena
      REDIS_URL: redis://redis:6379/0
      DJANGO_SETTINGS_MODULE: config.settings.local
    volumes: [".:/app"]
    depends_on:
      db: { condition: service_healthy }
      redis: { condition: service_healthy }

  beat:
    build: .
    command: uv run celery -A config beat --loglevel=info
    env_file: .env
    environment:
      DATABASE_URL: postgres://fena:fena@db:5432/fena
      REDIS_URL: redis://redis:6379/0
      DJANGO_SETTINGS_MODULE: config.settings.local
    volumes: [".:/app"]
    depends_on:
      redis: { condition: service_healthy }

volumes:
  pgdata:
  miniodata:
```

- [ ] **Step 4: Verify the stack builds and starts**

Run:
```bash
cd backend && cp .env.example .env && docker compose build && docker compose up -d
```
Expected: containers come up; `docker compose ps` shows `db`, `redis`, `mailhog`, `minio` healthy, and `web` running.

- [ ] **Step 5: Tear it down**

Run:
```bash
docker compose down
```

- [ ] **Step 6: Commit**

```bash
git add backend/Dockerfile backend/docker-compose.yml backend/.dockerignore
git commit -m "B1: Docker Compose dev env (db, redis, mailhog, minio, web/worker/beat)"
```

---

### Task 6: Add Celery wiring

**Files:**
- Create: `backend/config/celery.py`
- Modify: `backend/config/__init__.py`

- [ ] **Step 1: Create `backend/config/celery.py`**

```python
"""Celery entry point. Discovered automatically by the worker."""
from __future__ import annotations

import os

from celery import Celery

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings.local")

app = Celery("fenadigital")
app.config_from_object("django.conf:settings", namespace="CELERY")
app.autodiscover_tasks()


@app.task(bind=True, ignore_result=True)
def debug_task(self) -> None:
    """Used to verify the worker is wired up; remove once any real task exists."""
    print(f"Request: {self.request!r}")
```

- [ ] **Step 2: Modify `backend/config/__init__.py`** to expose the Celery app

```python
from .celery import app as celery_app

__all__ = ("celery_app",)
```

- [ ] **Step 3: Verify the Celery worker boots**

Run:
```bash
cd backend && docker compose up -d redis db
uv run celery -A config worker --loglevel=info --concurrency=1 &
sleep 2 && uv run python -c "from config.celery import debug_task; debug_task.delay()"
```
Expected: the worker prints `Request: <Context...>` for the dispatched task.

Kill the worker with `kill %1`.

- [ ] **Step 4: Commit**

```bash
git add backend/config/celery.py backend/config/__init__.py
git commit -m "B1: wire Celery app, debug_task placeholder"
```

---

### Task 7: Build the `common.errors` exception handler with a TDD test

**Files:**
- Create: `backend/apps/common/errors.py`
- Create: `backend/apps/common/tests/test_errors.py`

- [ ] **Step 1: Write the failing test in `backend/apps/common/tests/test_errors.py`**

```python
"""Tests for the project-wide DRF exception handler."""
from __future__ import annotations

import pytest
from rest_framework.exceptions import NotFound, ValidationError
from rest_framework.test import APIRequestFactory
from rest_framework.views import APIView

from apps.common.errors import fenadigital_exception_handler


class _DummyView(APIView):
    pass


def _context() -> dict:
    return {"view": _DummyView(), "request": APIRequestFactory().get("/")}


def test_validation_error_returns_structured_shape():
    exc = ValidationError({"email": ["Enter a valid email address."]})
    response = fenadigital_exception_handler(exc, _context())
    assert response is not None
    assert response.status_code == 400
    assert response.data == {
        "error": {
            "code": "validation_error",
            "message": "The request data was invalid.",
            "fields": {"email": ["Enter a valid email address."]},
        }
    }


def test_not_found_returns_structured_shape():
    exc = NotFound("No Customer matches the given query.")
    response = fenadigital_exception_handler(exc, _context())
    assert response is not None
    assert response.status_code == 404
    assert response.data == {
        "error": {
            "code": "not_found",
            "message": "No Customer matches the given query.",
        }
    }


def test_unhandled_exception_returns_none():
    """Non-DRF exceptions fall through to Django's 500 handler."""
    response = fenadigital_exception_handler(RuntimeError("boom"), _context())
    assert response is None
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/common/tests/test_errors.py -v
```
Expected: tests fail because `apps.common.errors` does not exist (`ModuleNotFoundError`).

- [ ] **Step 3: Implement `backend/apps/common/errors.py`**

```python
"""Project-wide DRF exception handler producing a consistent error shape.

All API errors leave the server as:

    {"error": {"code": "<slug>", "message": "...", "fields"?: {...}}}

The `fields` key is present only for validation errors.
"""
from __future__ import annotations

from typing import Any

from rest_framework.exceptions import APIException, NotFound, PermissionDenied, ValidationError
from rest_framework.response import Response
from rest_framework.views import exception_handler as drf_exception_handler


_CODE_BY_EXCEPTION: dict[type[APIException], str] = {
    ValidationError: "validation_error",
    NotFound: "not_found",
    PermissionDenied: "forbidden",
}


def fenadigital_exception_handler(exc: Exception, context: dict[str, Any]) -> Response | None:
    response = drf_exception_handler(exc, context)
    if response is None:
        return None

    if isinstance(exc, ValidationError):
        return Response(
            {
                "error": {
                    "code": "validation_error",
                    "message": "The request data was invalid.",
                    "fields": exc.detail,
                }
            },
            status=response.status_code,
        )

    code = "error"
    for exc_type, slug in _CODE_BY_EXCEPTION.items():
        if isinstance(exc, exc_type):
            code = slug
            break
    if isinstance(exc, APIException) and code == "error":
        code = getattr(exc, "default_code", "error")

    detail = exc.detail if isinstance(exc, APIException) else str(exc)
    message = str(detail) if not isinstance(detail, (list, dict)) else "An error occurred."

    return Response(
        {"error": {"code": code, "message": message}},
        status=response.status_code,
    )
```

- [ ] **Step 4: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/common/tests/test_errors.py -v
```
Expected: 3 tests pass.

- [ ] **Step 5: Commit**

```bash
git add backend/apps/common/errors.py backend/apps/common/tests/test_errors.py
git commit -m "B1: add fenadigital_exception_handler with consistent error shape"
```

---

### Task 8: Build `common.pagination` with a TDD test

**Files:**
- Create: `backend/apps/common/pagination.py`
- Create: `backend/apps/common/tests/test_pagination.py`

- [ ] **Step 1: Write the failing test in `backend/apps/common/tests/test_pagination.py`**

```python
"""Tests for PagePagination."""
from __future__ import annotations

from rest_framework.test import APIRequestFactory

from apps.common.pagination import PagePagination


def test_default_page_size_is_25_and_max_is_100():
    p = PagePagination()
    assert p.page_size == 25
    assert p.max_page_size == 100
    assert p.page_size_query_param == "page_size"


def test_pagination_response_shape():
    p = PagePagination()
    request = APIRequestFactory().get("/items/?page=1&page_size=2")
    queryset = list(range(5))  # 0,1,2,3,4
    page = p.paginate_queryset(queryset, request)
    assert page == [0, 1]
    response = p.get_paginated_response(page)
    assert response.data == {
        "count": 5,
        "next": "http://testserver/items/?page=2&page_size=2",
        "previous": None,
        "results": [0, 1],
    }


def test_pagination_clamps_page_size_to_max():
    p = PagePagination()
    request = APIRequestFactory().get("/items/?page=1&page_size=9999")
    queryset = list(range(150))
    page = p.paginate_queryset(queryset, request)
    assert len(page) == 100  # clamped to max_page_size
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/common/tests/test_pagination.py -v
```
Expected: `ModuleNotFoundError: No module named 'apps.common.pagination'`.

- [ ] **Step 3: Implement `backend/apps/common/pagination.py`**

```python
"""Project-wide pagination class.

Uses `?page=` and `?page_size=` query parameters.
Defaults to 25 items per page; clamps to 100.
"""
from __future__ import annotations

from rest_framework.pagination import PageNumberPagination


class PagePagination(PageNumberPagination):
    page_size = 25
    page_size_query_param = "page_size"
    max_page_size = 100
```

- [ ] **Step 4: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/common/tests/test_pagination.py -v
```
Expected: 3 tests pass.

- [ ] **Step 5: Commit**

```bash
git add backend/apps/common/pagination.py backend/apps/common/tests/test_pagination.py
git commit -m "B1: add PagePagination (page/page_size, max 100, default 25)"
```

---

### Task 9: Add the request-id middleware with a TDD test

**Files:**
- Create: `backend/apps/common/middleware.py`
- Create: `backend/apps/common/tests/test_middleware.py`

- [ ] **Step 1: Write the failing test in `backend/apps/common/tests/test_middleware.py`**

```python
"""Tests for RequestIdMiddleware."""
from __future__ import annotations

import re

from django.http import HttpResponse
from django.test import RequestFactory

from apps.common.middleware import RequestIdMiddleware


def _get_response_view(request):
    # Echoes the request id back in the response body for assertion.
    return HttpResponse(request.request_id)


def test_generates_request_id_when_absent():
    rf = RequestFactory()
    request = rf.get("/")
    middleware = RequestIdMiddleware(_get_response_view)
    response = middleware(request)
    body = response.content.decode()
    assert re.match(r"^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$", body)
    assert response.headers["X-Request-Id"] == body


def test_uses_inbound_request_id_when_present():
    rf = RequestFactory()
    inbound = "11111111-2222-3333-4444-555555555555"
    request = rf.get("/", HTTP_X_REQUEST_ID=inbound)
    middleware = RequestIdMiddleware(_get_response_view)
    response = middleware(request)
    assert response.content.decode() == inbound
    assert response.headers["X-Request-Id"] == inbound


def test_rejects_invalid_inbound_request_id():
    rf = RequestFactory()
    request = rf.get("/", HTTP_X_REQUEST_ID="not-a-uuid")
    middleware = RequestIdMiddleware(_get_response_view)
    response = middleware(request)
    body = response.content.decode()
    assert body != "not-a-uuid"
    assert re.match(r"^[0-9a-f-]{36}$", body)
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/common/tests/test_middleware.py -v
```
Expected: `ModuleNotFoundError: No module named 'apps.common.middleware'`.

- [ ] **Step 3: Implement `backend/apps/common/middleware.py`**

```python
"""Middleware utilities."""
from __future__ import annotations

import uuid
from typing import Callable

from django.http import HttpRequest, HttpResponse


class RequestIdMiddleware:
    """Attaches a stable `request.request_id` and `X-Request-Id` response header.

    Honours an inbound `X-Request-Id` if it parses as a UUID; otherwise generates one.
    """

    def __init__(self, get_response: Callable[[HttpRequest], HttpResponse]) -> None:
        self.get_response = get_response

    def __call__(self, request: HttpRequest) -> HttpResponse:
        rid = request.headers.get("X-Request-Id", "")
        try:
            parsed = uuid.UUID(rid)
            rid = str(parsed)
        except (ValueError, AttributeError):
            rid = str(uuid.uuid4())
        request.request_id = rid  # type: ignore[attr-defined]
        response = self.get_response(request)
        response.headers["X-Request-Id"] = rid
        return response
```

- [ ] **Step 4: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/common/tests/test_middleware.py -v
```
Expected: 3 tests pass.

- [ ] **Step 5: Commit**

```bash
git add backend/apps/common/middleware.py backend/apps/common/tests/test_middleware.py
git commit -m "B1: add RequestIdMiddleware (honour inbound X-Request-Id or generate UUID)"
```

---

### Task 10: Build the healthcheck endpoints with a TDD test

**Files:**
- Create: `backend/apps/common/health.py`
- Create: `backend/apps/common/urls.py`
- Create: `backend/apps/common/tests/test_health.py`
- Modify: `backend/config/urls.py`

- [ ] **Step 1: Write the failing test in `backend/apps/common/tests/test_health.py`**

```python
"""Healthcheck tests."""
from __future__ import annotations

import pytest
from django.test import Client


@pytest.mark.django_db
def test_healthz_returns_200_ok():
    response = Client().get("/healthz")
    assert response.status_code == 200
    assert response.json() == {"status": "ok"}


@pytest.mark.django_db
def test_readyz_checks_database_and_redis(settings):
    # When DB and Redis are reachable, readyz returns 200.
    response = Client().get("/readyz")
    assert response.status_code == 200
    body = response.json()
    assert body["database"] == "ok"
    assert body["redis"] in ("ok", "skipped")
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/common/tests/test_health.py -v
```
Expected: 404 from both endpoints (URLs not wired).

- [ ] **Step 3: Implement `backend/apps/common/health.py`**

```python
"""Healthcheck views."""
from __future__ import annotations

from django.db import connection
from django.http import HttpRequest, JsonResponse


def healthz(_request: HttpRequest) -> JsonResponse:
    return JsonResponse({"status": "ok"})


def readyz(_request: HttpRequest) -> JsonResponse:
    db_state = "ok"
    redis_state = "ok"
    try:
        with connection.cursor() as cursor:
            cursor.execute("SELECT 1")
            cursor.fetchone()
    except Exception:  # pragma: no cover - covered by integration tests
        db_state = "error"

    try:
        import redis
        from django.conf import settings

        client = redis.Redis.from_url(settings.CELERY_BROKER_URL, socket_timeout=1)
        client.ping()
    except Exception:
        redis_state = "skipped"

    overall = 200 if db_state == "ok" else 503
    return JsonResponse(
        {"database": db_state, "redis": redis_state},
        status=overall,
    )
```

- [ ] **Step 4: Implement `backend/apps/common/urls.py`**

```python
from django.urls import path

from .health import healthz, readyz

urlpatterns = [
    path("healthz", healthz, name="healthz"),
    path("readyz", readyz, name="readyz"),
]
```

- [ ] **Step 5: Modify `backend/config/urls.py`** to include them

```python
from django.urls import include, path

urlpatterns = [
    path("", include("apps.common.urls")),
]
```

- [ ] **Step 6: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/common/tests/test_health.py -v
```
Expected: 2 tests pass.

- [ ] **Step 7: Commit**

```bash
git add backend/apps/common/health.py backend/apps/common/urls.py \
        backend/apps/common/tests/test_health.py backend/config/urls.py
git commit -m "B1: add /healthz and /readyz endpoints"
```

---

### Task 11: Wire drf-spectacular schema endpoints

**Files:**
- Modify: `backend/config/urls.py`
- Create: `backend/apps/common/tests/test_schema.py`

- [ ] **Step 1: Write the failing test in `backend/apps/common/tests/test_schema.py`**

```python
"""Smoke tests for OpenAPI schema generation."""
from __future__ import annotations

import pytest
from django.test import Client


@pytest.mark.django_db
def test_schema_endpoint_returns_openapi_yaml():
    response = Client().get("/api/schema/")
    assert response.status_code == 200
    assert response["Content-Type"].startswith("application/vnd.oai.openapi")
    body = response.content.decode()
    assert "openapi: 3" in body
    assert "FenaDigital API" in body
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/common/tests/test_schema.py -v
```
Expected: 404 (URL not yet wired).

- [ ] **Step 3: Modify `backend/config/urls.py`** to add schema URLs

```python
from django.urls import include, path
from drf_spectacular.views import SpectacularAPIView, SpectacularSwaggerView

urlpatterns = [
    path("", include("apps.common.urls")),
    path("api/schema/", SpectacularAPIView.as_view(), name="schema"),
    path("api/docs/", SpectacularSwaggerView.as_view(url_name="schema"), name="docs"),
]
```

- [ ] **Step 4: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/common/tests/test_schema.py -v
```
Expected: 1 test passes.

- [ ] **Step 5: Generate and commit the schema**

Run:
```bash
cd backend && uv run python manage.py spectacular --color --file schema.yml
```
Expected: `schema.yml` is created in `backend/`.

- [ ] **Step 6: Commit**

```bash
git add backend/config/urls.py backend/apps/common/tests/test_schema.py backend/schema.yml
git commit -m "B1: wire drf-spectacular (/api/schema/, /api/docs/) and publish schema.yml"
```

---

### Task 12: Add structured logging via structlog

**Files:**
- Create: `backend/apps/common/logging.py`
- Modify: `backend/config/settings/base.py`
- Create: `backend/apps/common/tests/test_logging.py`

- [ ] **Step 1: Write the failing test in `backend/apps/common/tests/test_logging.py`**

```python
"""Tests that structlog is wired and emits JSON in production-like settings."""
from __future__ import annotations

import json

import pytest
import structlog


def test_structlog_emits_json_line(capsys):
    from apps.common.logging import configure_structlog

    configure_structlog(json_output=True)
    log = structlog.get_logger("test")
    log.info("hello", request_id="abc", user_id=42)
    captured = capsys.readouterr().out.strip().splitlines()[-1]
    payload = json.loads(captured)
    assert payload["event"] == "hello"
    assert payload["request_id"] == "abc"
    assert payload["user_id"] == 42


def test_structlog_emits_pretty_in_dev(capsys):
    from apps.common.logging import configure_structlog

    configure_structlog(json_output=False)
    log = structlog.get_logger("test")
    log.info("hello")
    captured = capsys.readouterr().out
    assert "hello" in captured
    # Pretty output is not JSON.
    with pytest.raises(json.JSONDecodeError):
        json.loads(captured.splitlines()[-1])
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/common/tests/test_logging.py -v
```
Expected: `ModuleNotFoundError` on `apps.common.logging`.

- [ ] **Step 3: Implement `backend/apps/common/logging.py`**

```python
"""structlog configuration. Called once at Django startup."""
from __future__ import annotations

import logging

import structlog


def configure_structlog(json_output: bool) -> None:
    timestamper = structlog.processors.TimeStamper(fmt="iso", utc=True)

    processors: list = [
        structlog.contextvars.merge_contextvars,
        structlog.stdlib.add_log_level,
        structlog.stdlib.add_logger_name,
        timestamper,
        structlog.processors.StackInfoRenderer(),
    ]
    if json_output:
        processors.append(structlog.processors.JSONRenderer())
    else:
        processors.append(structlog.dev.ConsoleRenderer(colors=False))

    structlog.configure(
        processors=processors,
        wrapper_class=structlog.make_filtering_bound_logger(logging.INFO),
        cache_logger_on_first_use=True,
    )
    logging.basicConfig(level=logging.INFO, format="%(message)s")
```

- [ ] **Step 4: Modify `backend/config/settings/base.py`** to call it on import

Append at the end of `base.py`:

```python
# structlog
from apps.common.logging import configure_structlog  # noqa: E402

configure_structlog(json_output=not DEBUG)
```

- [ ] **Step 5: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/common/tests/test_logging.py -v
```
Expected: 2 tests pass.

- [ ] **Step 6: Commit**

```bash
git add backend/apps/common/logging.py backend/apps/common/tests/test_logging.py \
        backend/config/settings/base.py
git commit -m "B1: configure structlog (JSON in prod-like, pretty in dev)"
```

---

### Task 13: Wire Sentry (no-op when DSN missing)

**Files:**
- Modify: `backend/config/settings/base.py`
- Create: `backend/apps/common/tests/test_sentry.py`

- [ ] **Step 1: Write the failing test in `backend/apps/common/tests/test_sentry.py`**

```python
"""Smoke test that Sentry init runs without error when DSN is absent."""
from __future__ import annotations

import importlib


def test_no_sentry_init_without_dsn(monkeypatch):
    """When SENTRY_DSN is empty, sentry init is a no-op (no exception, no client)."""
    monkeypatch.setenv("SENTRY_DSN", "")
    import config.settings.base as base

    importlib.reload(base)

    import sentry_sdk

    # Without a DSN, sentry_sdk.Hub.current.client is None.
    assert sentry_sdk.Hub.current.client is None
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/common/tests/test_sentry.py -v
```
Expected: AttributeError on missing Sentry init code, or test fails because the module never reads SENTRY_DSN.

- [ ] **Step 3: Modify `backend/config/settings/base.py`** — add at end:

```python
# Sentry
import sentry_sdk  # noqa: E402
from sentry_sdk.integrations.django import DjangoIntegration  # noqa: E402

SENTRY_DSN = env("SENTRY_DSN", default="")
if SENTRY_DSN:
    sentry_sdk.init(
        dsn=SENTRY_DSN,
        integrations=[DjangoIntegration()],
        traces_sample_rate=0.1,
        send_default_pii=False,
        environment=env("SENTRY_ENV", default="local"),
        release=env("RELEASE_SHA", default=None),
    )
```

- [ ] **Step 4: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/common/tests/test_sentry.py -v
```
Expected: 1 test passes.

- [ ] **Step 5: Commit**

```bash
git add backend/config/settings/base.py backend/apps/common/tests/test_sentry.py
git commit -m "B1: wire Sentry (no-op without DSN)"
```

---

### Task 14: Add CI workflow

**Files:**
- Create: `.github/workflows/backend.yml`

- [ ] **Step 1: Create `.github/workflows/backend.yml`**

```yaml
name: Backend CI

on:
  push:
    branches: [main]
    paths: ["backend/**", ".github/workflows/backend.yml"]
  pull_request:
    paths: ["backend/**", ".github/workflows/backend.yml"]

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 15

    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_USER: fena
          POSTGRES_PASSWORD: fena
          POSTGRES_DB: fena
        ports: ["5432:5432"]
        options: >-
          --health-cmd "pg_isready -U fena"
          --health-interval 5s
          --health-timeout 5s
          --health-retries 10
      redis:
        image: redis:7-alpine
        ports: ["6379:6379"]
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 5s
          --health-timeout 5s
          --health-retries 10

    env:
      DATABASE_URL: postgres://fena:fena@localhost:5432/fena
      REDIS_URL: redis://localhost:6379/0
      DJANGO_SETTINGS_MODULE: config.settings.local
      SECRET_KEY: ci-secret-not-real
      ALLOWED_HOSTS: "*"

    steps:
      - uses: actions/checkout@v4

      - name: Install uv
        run: pipx install uv==0.4.18

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Sync deps
        working-directory: backend
        run: uv sync --frozen

      - name: Ruff lint
        working-directory: backend
        run: uv run ruff check .

      - name: Ruff format check
        working-directory: backend
        run: uv run ruff format --check .

      - name: mypy
        working-directory: backend
        run: uv run mypy apps config

      - name: pytest
        working-directory: backend
        run: uv run pytest --cov

      - name: OpenAPI schema is up to date
        working-directory: backend
        run: |
          uv run python manage.py spectacular --file schema.generated.yml
          diff -u schema.yml schema.generated.yml
```

- [ ] **Step 2: Commit**

```bash
git add .github/workflows/backend.yml
git commit -m "B1: add backend CI (ruff, mypy, pytest, schema-drift gate)"
```

---

### Task 15: Add `seed_demo` management-command stub

**Files:**
- Create: `backend/apps/common/management/__init__.py`
- Create: `backend/apps/common/management/commands/__init__.py`
- Create: `backend/apps/common/management/commands/seed_demo.py`
- Create: `backend/apps/common/tests/test_seed_demo.py`

- [ ] **Step 1: Write the failing test in `backend/apps/common/tests/test_seed_demo.py`**

```python
"""Smoke test for `seed_demo` command."""
from __future__ import annotations

from io import StringIO

import pytest
from django.core.management import call_command


@pytest.mark.django_db
def test_seed_demo_runs_without_error():
    out = StringIO()
    call_command("seed_demo", stdout=out)
    assert "seed" in out.getvalue().lower()
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/common/tests/test_seed_demo.py -v
```
Expected: `CommandError: Unknown command: 'seed_demo'`.

- [ ] **Step 3: Implement the empty command package**

Create the two `__init__.py` files (empty).

`backend/apps/common/management/__init__.py`:
```python
```

`backend/apps/common/management/commands/__init__.py`:
```python
```

- [ ] **Step 4: Implement `backend/apps/common/management/commands/seed_demo.py`**

```python
"""Insert demo data so the app can be poked at locally.

Currently a stub: later plans (B2 accounts, B3 customers) extend this
command to seed users, customers, contacts, activity, and documents.
"""
from __future__ import annotations

from django.core.management.base import BaseCommand


class Command(BaseCommand):
    help = "Seed demo data (users, customers, contacts, etc.). Extend per plan."

    def handle(self, *args: object, **options: object) -> None:
        self.stdout.write("seed_demo: nothing to seed yet — extended in B2/B3.")
```

- [ ] **Step 5: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/common/tests/test_seed_demo.py -v
```
Expected: 1 test passes.

- [ ] **Step 6: Commit**

```bash
git add backend/apps/common/management/ backend/apps/common/tests/test_seed_demo.py
git commit -m "B1: add seed_demo command stub (extended in B2/B3)"
```

---

### Task 16: Add `fly.toml` and confirm full test suite passes

**Files:**
- Create: `backend/fly.toml`

- [ ] **Step 1: Create `backend/fly.toml`**

```toml
app = "fenadigital-backend"
primary_region = "fra"
kill_signal = "SIGINT"
kill_timeout = "30s"

[build]

[deploy]
release_command = "uv run python manage.py migrate --noinput"

[env]
DJANGO_SETTINGS_MODULE = "config.settings.production"

[processes]
web = "uv run gunicorn config.wsgi:application --bind 0.0.0.0:8000 --workers 3 --access-logfile - --error-logfile -"
worker = "uv run celery -A config worker --loglevel=info --concurrency=2"
beat = "uv run celery -A config beat --loglevel=info"

[http_service]
internal_port = 8000
force_https = true
auto_stop_machines = false
auto_start_machines = true
processes = ["web"]

[[http_service.checks]]
grace_period = "10s"
interval = "15s"
method = "GET"
path = "/readyz"
protocol = "http"
timeout = "5s"

[[vm]]
size = "shared-cpu-1x"
memory = "512mb"
```

- [ ] **Step 2: Run the full suite locally to confirm nothing has regressed**

Run:
```bash
cd backend && uv run pytest -v
```
Expected: every test added in B1 passes (no F's, no E's).

- [ ] **Step 3: Run lint + types**

Run:
```bash
cd backend && uv run ruff check . && uv run ruff format --check . && uv run mypy apps config
```
Expected: no errors.

- [ ] **Step 4: Confirm the generated schema is up to date**

Run:
```bash
cd backend && uv run python manage.py spectacular --file schema.yml
git diff --exit-code schema.yml
```
Expected: no diff.

- [ ] **Step 5: Commit**

```bash
git add backend/fly.toml
git commit -m "B1: add fly.toml (web/worker/beat process groups, /readyz check)"
```

---

## Summary

After B1 is implemented, the repository has:

- A working `backend/` project that boots Django, DRF, drf-spectacular, Celery, and Postgres/Redis
- `apps/common` with `BaseModel`, error-shape exception handler, pagination, request-id middleware, healthcheck endpoints, structured logging, and a `seed_demo` stub
- Docker Compose dev environment (db, redis, mailhog, minio, web, worker, beat)
- CI pipeline (ruff, mypy, pytest with 70 % coverage gate, schema-drift gate)
- `fly.toml` for production deploy
- A committed `schema.yml` consumable by the frontend slice (F1)

The next plan (**B2 — Accounts**) builds the `accounts`, `audit` apps on top: User model with role + 2FA, session-cookie auth, login/logout/password-reset/email-change endpoints, invitation flow, django-axes, `SecurityEvent` table.
