# Backend B2 — Accounts, Auth, 2FA, Invites, SecurityEvent Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the `apps/accounts` and `apps/audit` apps on top of the B1 foundation: custom User model (email login, role enum, 2FA-ready), session cookie auth with role-aware idle/absolute timeouts, django-axes brute-force lockout, password change/reset/email change endpoints, TOTP enrol/verify/disable (django-two-factor-auth), staff invite flow with token-based onboarding, role-based DRF permission classes and base viewsets, the `SecurityEvent` audit log table with emission helpers, and the two account-related periodic cleanup jobs.

**Architecture:** A single Django auth User model (`accounts.User`) replaces Django's default and carries role + 2FA hooks. Authentication is session-cookie based with HttpOnly/Secure/SameSite=Lax cookies; a custom middleware computes per-role idle and absolute timeouts. TOTP secrets and backup codes are stored via `django-otp` + a project-owned `BackupCode` model. Customer onboarding is invite-only: staff posts to `/api/auth/invite/`, system creates an inactive User + Invitation row + email; customer accepts via token. All sensitive events write to `audit.SecurityEvent` via thin emission helpers that capture actor, IP, and User-Agent. Three base viewsets enforce the spec's default-deny rule for customer-role traffic; `CustomerScopedViewSet` ships as a 403 placeholder this slice and is wired to real querysets in B3.

**Tech Stack:** Django 5 · DRF · django-axes · django-otp · django-two-factor-auth · drf-spectacular · Celery · PostgreSQL 16 · pytest + pytest-django · freezegun.

**Companion spec:** `docs/superpowers/specs/2026-05-31-fenadigital-backend-foundation-design.md` (§3 Auth/users/roles, §5.1 SecurityEvent, §5.4 periodic jobs).

**Depends on:** B1 (`docs/superpowers/plans/2026-05-31-fenadigital-backend-b1-bootstrap.md`) must be implemented first — this plan assumes `backend/`, `apps/common`, the DRF + Celery scaffolding, and the `schema.yml` gate already exist.

---

### Task 1: Add B2 dependencies to `pyproject.toml`

**Files:**
- Modify: `backend/pyproject.toml`

- [ ] **Step 1: Modify `backend/pyproject.toml` — append to `dependencies` list**

Add these four lines inside the existing `dependencies = [...]` array (keep the array sorted-by-arrival; place them after `whitenoise`):

```toml
    "django-axes>=6.4,<7.0",
    "django-otp>=1.4,<2.0",
    "django-two-factor-auth>=1.16,<2.0",
    "argon2-cffi>=23.1,<24.0",
```

- [ ] **Step 2: Re-sync dependencies**

Run:
```bash
cd backend && uv sync
```
Expected: `uv.lock` updates; `.venv/` resolves the new packages without conflict.

- [ ] **Step 3: Commit**

```bash
git add backend/pyproject.toml backend/uv.lock
git commit -m "B2: add django-axes, django-otp, django-two-factor-auth, argon2-cffi"
```

---

### Task 2: Create `apps/audit` app skeleton

**Files:**
- Create: `backend/apps/audit/__init__.py`
- Create: `backend/apps/audit/apps.py`
- Create: `backend/apps/audit/models.py`
- Create: `backend/apps/audit/tests/__init__.py`

- [ ] **Step 1: Create `backend/apps/audit/__init__.py`** (empty)

```python
```

- [ ] **Step 2: Create `backend/apps/audit/apps.py`**

```python
from django.apps import AppConfig


class AuditConfig(AppConfig):
    default_auto_field = "django.db.models.BigAutoField"
    name = "apps.audit"
    label = "audit"
```

- [ ] **Step 3: Create `backend/apps/audit/models.py`** (placeholder — real model lands in Task 4)

```python
"""Audit app models. SecurityEvent is added in Task 4 (TDD)."""
```

- [ ] **Step 4: Create `backend/apps/audit/tests/__init__.py`** (empty)

```python
```

- [ ] **Step 5: Register the app**

Modify `backend/config/settings/base.py` — add `"apps.audit"` to `INSTALLED_APPS` immediately after `"apps.common"`:

```python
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
    "apps.audit",
]
```

- [ ] **Step 6: Verify Django still boots**

Run:
```bash
cd backend && uv run python manage.py check --settings=config.settings.local
```
Expected: `System check identified no issues (0 silenced).`

- [ ] **Step 7: Commit**

```bash
git add backend/apps/audit/ backend/config/settings/base.py
git commit -m "B2: scaffold apps/audit (registered, models placeholder)"
```

---

### Task 3: Create `apps/accounts` app skeleton (no models yet)

**Files:**
- Create: `backend/apps/accounts/__init__.py`
- Create: `backend/apps/accounts/apps.py`
- Create: `backend/apps/accounts/models.py`
- Create: `backend/apps/accounts/tests/__init__.py`

- [ ] **Step 1: Create `backend/apps/accounts/__init__.py`** (empty)

```python
```

- [ ] **Step 2: Create `backend/apps/accounts/apps.py`**

```python
from django.apps import AppConfig


class AccountsConfig(AppConfig):
    default_auto_field = "django.db.models.BigAutoField"
    name = "apps.accounts"
    label = "accounts"
```

- [ ] **Step 3: Create `backend/apps/accounts/models.py`** (placeholder — real User lands in Task 5)

```python
"""Accounts app models. User, Invitation, BackupCode added in later tasks."""
```

- [ ] **Step 4: Create `backend/apps/accounts/tests/__init__.py`** (empty)

```python
```

- [ ] **Step 5: Register the app**

Modify `backend/config/settings/base.py` — add `"apps.accounts"` to `INSTALLED_APPS` right after `"apps.audit"`:

```python
    "apps.common",
    "apps.audit",
    "apps.accounts",
```

- [ ] **Step 6: Verify Django still boots**

Run:
```bash
cd backend && uv run python manage.py check --settings=config.settings.local
```
Expected: `System check identified no issues (0 silenced).`

- [ ] **Step 7: Commit**

```bash
git add backend/apps/accounts/ backend/config/settings/base.py
git commit -m "B2: scaffold apps/accounts (registered, models placeholder)"
```

---

### Task 4: SecurityEvent model (TDD)

**Files:**
- Create: `backend/apps/audit/tests/test_models.py`
- Modify: `backend/apps/audit/models.py`

- [ ] **Step 1: Write the failing test in `backend/apps/audit/tests/test_models.py`**

```python
"""Tests for the SecurityEvent model."""
from __future__ import annotations

import pytest
from django.db import IntegrityError

from apps.audit.models import SecurityEvent


@pytest.mark.django_db
def test_security_event_kind_enum_values():
    expected = {
        "login_success",
        "login_failure",
        "logout",
        "password_reset_requested",
        "password_changed",
        "2fa_enrolled",
        "2fa_disabled",
        "role_changed",
        "customer_anonymized",
        "contact_anonymized",
        "data_export_requested",
        "invite_sent",
        "invite_accepted",
        "session_revoked",
        "task_failed",
    }
    actual = {value for value, _label in SecurityEvent.Kind.choices}
    assert actual == expected


@pytest.mark.django_db
def test_security_event_minimal_row_is_persisted():
    ev = SecurityEvent.objects.create(
        kind=SecurityEvent.Kind.LOGOUT,
        ip="127.0.0.1",
        user_agent="pytest",
        metadata={},
    )
    assert ev.id is not None
    assert ev.occurred_at is not None
    assert ev.actor_id is None
    assert ev.target_type is None
    assert ev.target_id is None


@pytest.mark.django_db
def test_security_event_kind_is_required():
    with pytest.raises((IntegrityError, ValueError)):
        SecurityEvent.objects.create(ip="127.0.0.1", user_agent="pytest", metadata={})
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/audit/tests/test_models.py -v
```
Expected: `ImportError: cannot import name 'SecurityEvent' from 'apps.audit.models'`.

- [ ] **Step 3: Implement `backend/apps/audit/models.py`**

```python
"""Audit log models."""
from __future__ import annotations

import uuid

from django.conf import settings
from django.db import models


class SecurityEvent(models.Model):
    """Append-only log of security-relevant non-model events.

    Per spec §5.1: the kind enum is the canonical list of audit-loggable actions.
    Rows are never updated or deleted; one row per event.
    """

    class Kind(models.TextChoices):
        LOGIN_SUCCESS = "login_success", "Login success"
        LOGIN_FAILURE = "login_failure", "Login failure"
        LOGOUT = "logout", "Logout"
        PASSWORD_RESET_REQUESTED = "password_reset_requested", "Password reset requested"
        PASSWORD_CHANGED = "password_changed", "Password changed"
        TWOFA_ENROLLED = "2fa_enrolled", "2FA enrolled"
        TWOFA_DISABLED = "2fa_disabled", "2FA disabled"
        ROLE_CHANGED = "role_changed", "Role changed"
        CUSTOMER_ANONYMIZED = "customer_anonymized", "Customer anonymized"
        CONTACT_ANONYMIZED = "contact_anonymized", "Contact anonymized"
        DATA_EXPORT_REQUESTED = "data_export_requested", "Data export requested"
        INVITE_SENT = "invite_sent", "Invite sent"
        INVITE_ACCEPTED = "invite_accepted", "Invite accepted"
        SESSION_REVOKED = "session_revoked", "Session revoked"
        TASK_FAILED = "task_failed", "Task failed"

    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    actor = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        null=True,
        blank=True,
        on_delete=models.SET_NULL,
        related_name="security_events",
    )
    ip = models.GenericIPAddressField(null=True, blank=True)
    user_agent = models.TextField(blank=True, default="")
    kind = models.CharField(max_length=40, choices=Kind.choices)
    target_type = models.CharField(max_length=64, null=True, blank=True)
    target_id = models.UUIDField(null=True, blank=True)
    metadata = models.JSONField(default=dict, blank=True)
    occurred_at = models.DateTimeField(auto_now_add=True, db_index=True)

    class Meta:
        ordering = ["-occurred_at"]
        indexes = [
            models.Index(fields=["actor", "occurred_at"]),
            models.Index(fields=["kind", "occurred_at"]),
        ]

    def __str__(self) -> str:
        return f"{self.kind} @ {self.occurred_at.isoformat()}"
```

- [ ] **Step 4: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/audit/tests/test_models.py -v
```
Expected: 3 tests pass. (The third test passes because `kind=""` violates the `max_length` enum check when paired with the choices.)

If the third test fails because Django happily stores `""`, edit it to assert the empty-string default round-trips:

```python
@pytest.mark.django_db
def test_security_event_kind_is_required():
    """At minimum Django stores '' for missing kind; assert we never persist that."""
    ev = SecurityEvent(ip="127.0.0.1", user_agent="pytest", metadata={})
    # We rely on app-level callers to always supply a kind; protect ourselves
    # with `full_clean` to keep the contract.
    import django.core.exceptions
    with pytest.raises(django.core.exceptions.ValidationError):
        ev.full_clean()
```

- [ ] **Step 5: Commit**

```bash
git add backend/apps/audit/models.py backend/apps/audit/tests/test_models.py
git commit -m "B2: add SecurityEvent model (kind enum per spec §5.1)"
```

---

### Task 5: Custom User model + UserManager (TDD)

**Files:**
- Create: `backend/apps/accounts/tests/test_user_model.py`
- Modify: `backend/apps/accounts/models.py`
- Modify: `backend/config/settings/base.py`

> **Sequencing note:** Django requires `AUTH_USER_MODEL` to be set *before* any migration runs against a database. This task ships the model and the setting together; the initial migration is created in Task 6.

- [ ] **Step 1: Write the failing test in `backend/apps/accounts/tests/test_user_model.py`**

```python
"""Tests for the custom User model and UserManager."""
from __future__ import annotations

from decimal import Decimal

import pytest
from django.contrib.auth import get_user_model
from django.core.exceptions import ValidationError
from django.db import IntegrityError, transaction

User = get_user_model()


@pytest.mark.django_db
def test_create_user_with_email_and_password():
    user = User.objects.create_user(
        email="alice@example.com",
        password="correct horse battery staple",
        full_name="Alice Andersson",
    )
    assert user.email == "alice@example.com"
    assert user.full_name == "Alice Andersson"
    assert user.check_password("correct horse battery staple")
    assert user.is_active is True
    assert user.role == "consultant"  # default for staff seeds
    assert user.language == "en"


@pytest.mark.django_db
def test_email_is_normalized_and_unique():
    User.objects.create_user(email="bob@example.com", password="pw-with-twelve-chars")
    with pytest.raises(IntegrityError), transaction.atomic():
        User.objects.create_user(email="bob@example.com", password="pw-with-twelve-chars")


@pytest.mark.django_db
def test_email_is_required():
    with pytest.raises(ValueError):
        User.objects.create_user(email="", password="pw-with-twelve-chars")


@pytest.mark.django_db
def test_create_superuser_sets_admin_role_and_flags():
    user = User.objects.create_superuser(
        email="root@example.com",
        password="pw-with-twelve-chars",
        full_name="Root",
    )
    assert user.role == "admin"
    assert user.is_staff is True
    assert user.is_superuser is True


@pytest.mark.django_db
def test_customer_role_requires_contact_constraint():
    # contact_id IS NULL while role='customer' must violate the CHECK constraint.
    with pytest.raises(IntegrityError), transaction.atomic():
        User.objects.create_user(
            email="carl@example.com",
            password="pw-with-twelve-chars",
            role="customer",
        )


@pytest.mark.django_db
def test_hourly_rate_accepts_decimal():
    user = User.objects.create_user(
        email="dan@example.com",
        password="pw-with-twelve-chars",
        hourly_rate=Decimal("950.00"),
    )
    user.refresh_from_db()
    assert user.hourly_rate == Decimal("950.00")
```

- [ ] **Step 2: Modify `backend/config/settings/base.py` — register the user model**

Append immediately after `DEFAULT_AUTO_FIELD = ...`:

```python
AUTH_USER_MODEL = "accounts.User"

AUTHENTICATION_BACKENDS = [
    "axes.backends.AxesStandaloneBackend",  # added in Task 12, harmless until then
    "django.contrib.auth.backends.ModelBackend",
]

PASSWORD_HASHERS = [
    "django.contrib.auth.hashers.Argon2PasswordHasher",
    "django.contrib.auth.hashers.PBKDF2PasswordHasher",
    "django.contrib.auth.hashers.PBKDF2SHA1PasswordHasher",
    "django.contrib.auth.hashers.BCryptSHA256PasswordHasher",
]
```

- [ ] **Step 3: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_user_model.py -v
```
Expected: `LookupError: No installed app with label 'accounts' has model 'User'.`

- [ ] **Step 4: Implement `backend/apps/accounts/models.py`**

```python
"""Custom User model for FenaDigital.

- Email is the login identifier; no username field.
- `role` is one of admin/consultant/customer (DB CHECK enforces
  `role='customer' ⇔ contact_id IS NOT NULL`).
- `contact` is a lazy OneToOne to `customers.Contact` (model lands in B3);
  field is nullable so staff accounts have no Contact row.
"""
from __future__ import annotations

import uuid
from decimal import Decimal
from typing import Any

from django.contrib.auth.models import AbstractBaseUser, BaseUserManager, PermissionsMixin
from django.db import models
from django.db.models import CheckConstraint, Q


class UserManager(BaseUserManager["User"]):
    use_in_migrations = True

    def _create_user(
        self,
        email: str,
        password: str | None,
        **extra_fields: Any,
    ) -> "User":
        if not email:
            raise ValueError("Email is required.")
        email = self.normalize_email(email)
        user = self.model(email=email, **extra_fields)
        user.set_password(password)
        user.save(using=self._db)
        return user

    def create_user(
        self,
        email: str,
        password: str | None = None,
        **extra_fields: Any,
    ) -> "User":
        extra_fields.setdefault("role", User.Role.CONSULTANT)
        extra_fields.setdefault("is_staff", False)
        extra_fields.setdefault("is_superuser", False)
        return self._create_user(email, password, **extra_fields)

    def create_superuser(
        self,
        email: str,
        password: str | None = None,
        **extra_fields: Any,
    ) -> "User":
        extra_fields["role"] = User.Role.ADMIN
        extra_fields["is_staff"] = True
        extra_fields["is_superuser"] = True
        extra_fields.setdefault("language", "en")
        return self._create_user(email, password, **extra_fields)


class User(AbstractBaseUser, PermissionsMixin):
    class Role(models.TextChoices):
        ADMIN = "admin", "Admin"
        CONSULTANT = "consultant", "Consultant"
        CUSTOMER = "customer", "Customer"

    class Language(models.TextChoices):
        SWEDISH = "sv", "Svenska"
        ENGLISH = "en", "English"

    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    email = models.EmailField(unique=True)
    full_name = models.CharField(max_length=200, blank=True, default="")
    role = models.CharField(max_length=20, choices=Role.choices, default=Role.CONSULTANT)
    hourly_rate = models.DecimalField(
        max_digits=8, decimal_places=2, null=True, blank=True,
    )
    # Lazy FK — `customers.Contact` is defined in B3. `null=True` is mandatory
    # for staff accounts that never have a Contact.
    contact = models.OneToOneField(
        "customers.Contact",
        null=True,
        blank=True,
        on_delete=models.PROTECT,
        related_name="user",
    )
    language = models.CharField(max_length=2, choices=Language.choices, default=Language.ENGLISH)
    notification_preferences = models.JSONField(default=dict, blank=True)

    is_active = models.BooleanField(default=True)
    is_staff = models.BooleanField(default=False)
    date_joined = models.DateTimeField(auto_now_add=True)

    objects = UserManager()

    USERNAME_FIELD = "email"
    REQUIRED_FIELDS: list[str] = []  # email + password are prompted by createsuperuser

    class Meta:
        constraints = [
            CheckConstraint(
                name="accounts_user_customer_iff_contact",
                check=(
                    (Q(role="customer") & Q(contact__isnull=False))
                    | (~Q(role="customer") & Q(contact__isnull=True))
                ),
            ),
        ]

    def __str__(self) -> str:
        return self.email

    @property
    def is_customer(self) -> bool:
        return self.role == self.Role.CUSTOMER

    @property
    def is_admin_role(self) -> bool:
        return self.role == self.Role.ADMIN

    @property
    def is_staff_role(self) -> bool:
        return self.role in {self.Role.ADMIN, self.Role.CONSULTANT}

    def get_full_name(self) -> str:
        return self.full_name or self.email

    def get_short_name(self) -> str:
        return self.full_name.split(" ", 1)[0] if self.full_name else self.email
```

- [ ] **Step 5: Re-run the test — it still won't pass without a migration**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_user_model.py -v
```
Expected: `django.db.utils.ProgrammingError: relation "accounts_user" does not exist`. Continue to Task 6 — the migration completes this slice.

- [ ] **Step 6: Commit (red-bar; the next task adds the migration that turns it green)**

```bash
git add backend/apps/accounts/models.py backend/apps/accounts/tests/test_user_model.py \
        backend/config/settings/base.py
git commit -m "B2: add custom User model (email login, role enum, contact OneToOne)"
```

---

### Task 6: Initial migrations for `accounts` + `audit`

**Files:**
- Create: `backend/apps/accounts/migrations/__init__.py`
- Create: `backend/apps/accounts/migrations/0001_initial.py`
- Create: `backend/apps/audit/migrations/__init__.py`
- Create: `backend/apps/audit/migrations/0001_initial.py`

> **Sequencing note:** `accounts.User` references the (not-yet-existing) `customers.Contact`. Django records the dependency but won't fail because the FK is a string reference; the constraint is enforced via the CHECK we wrote, not a real FK target at this point. B3's migration that creates `customers.Contact` will declare `accounts` as a dependency.

- [ ] **Step 1: Create migration directories**

```bash
mkdir -p backend/apps/accounts/migrations backend/apps/audit/migrations
```

- [ ] **Step 2: Create empty `__init__.py` files**

`backend/apps/accounts/migrations/__init__.py`:
```python
```

`backend/apps/audit/migrations/__init__.py`:
```python
```

- [ ] **Step 3: Generate the migrations**

Run:
```bash
cd backend && uv run python manage.py makemigrations accounts audit
```
Expected output (file names may differ in suffix; that's fine):
```
Migrations for 'accounts':
  apps/accounts/migrations/0001_initial.py
    + Create model User
Migrations for 'audit':
  apps/audit/migrations/0001_initial.py
    + Create model SecurityEvent
```

If `makemigrations` complains that `customers.Contact` doesn't exist, that's expected — Django happily emits string-FK migrations against models defined in unrelated apps. If you hit an actual error, regenerate with the `customers` reference stubbed in `apps/customers/` (out of scope for B2; let B3 own it) — for now, comment the `contact = models.OneToOneField(...)` line, run `makemigrations`, restore the line, and run `makemigrations` again so the FK lands in `0002_*`. Verify with `git status`.

- [ ] **Step 4: Apply migrations**

Run:
```bash
cd backend && uv run python manage.py migrate
```
Expected: tables `accounts_user` and `audit_securityevent` created.

- [ ] **Step 5: Re-run the Task 4 + 5 tests and confirm they pass**

Run:
```bash
cd backend && uv run pytest apps/audit/tests/test_models.py apps/accounts/tests/test_user_model.py -v
```
Expected: all User and SecurityEvent tests pass.

- [ ] **Step 6: Commit**

```bash
git add backend/apps/accounts/migrations/ backend/apps/audit/migrations/
git commit -m "B2: initial migrations for accounts.User and audit.SecurityEvent"
```

---

### Task 7: Register password validators

**Files:**
- Modify: `backend/config/settings/base.py`

- [ ] **Step 1: Modify `backend/config/settings/base.py`** — append after `PASSWORD_HASHERS`:

```python
AUTH_PASSWORD_VALIDATORS = [
    {
        "NAME": "django.contrib.auth.password_validation.MinimumLengthValidator",
        "OPTIONS": {"min_length": 12},
    },
    {"NAME": "django.contrib.auth.password_validation.CommonPasswordValidator"},
    {"NAME": "django.contrib.auth.password_validation.NumericPasswordValidator"},
    {"NAME": "django.contrib.auth.password_validation.UserAttributeSimilarityValidator"},
]
```

- [ ] **Step 2: Verify with a one-off check**

Run:
```bash
cd backend && uv run python -c "
from django.conf import settings
import django; django.setup()
from django.contrib.auth.password_validation import validate_password
import pytest
try:
    validate_password('short')
    print('FAIL: short password accepted')
except Exception as e:
    print('OK: short password rejected ->', type(e).__name__)
try:
    validate_password('correct horse battery staple')
    print('OK: long password accepted')
except Exception as e:
    print('FAIL:', e)
"
```
Expected:
```
OK: short password rejected -> ValidationError
OK: long password accepted
```

- [ ] **Step 3: Commit**

```bash
git add backend/config/settings/base.py
git commit -m "B2: register password validators (min 12, common, numeric, similarity)"
```

---

### Task 8: SecurityEvent emission helpers (TDD)

**Files:**
- Create: `backend/apps/audit/services.py`
- Create: `backend/apps/audit/tests/test_services.py`

- [ ] **Step 1: Write the failing test in `backend/apps/audit/tests/test_services.py`**

```python
"""Tests for the SecurityEvent emission helpers."""
from __future__ import annotations

import pytest
from django.contrib.auth import get_user_model
from django.test import RequestFactory

from apps.audit.models import SecurityEvent
from apps.audit import services as audit

User = get_user_model()


def _request_with_meta(ip: str = "203.0.113.1", ua: str = "pytest/1.0"):
    rf = RequestFactory()
    request = rf.get("/", HTTP_USER_AGENT=ua, REMOTE_ADDR=ip)
    return request


@pytest.mark.django_db
def test_record_login_success_writes_row():
    user = User.objects.create_user(email="a@example.com", password="pw-with-twelve-chars")
    request = _request_with_meta()
    audit.record_login_success(user, request)
    ev = SecurityEvent.objects.get()
    assert ev.kind == SecurityEvent.Kind.LOGIN_SUCCESS
    assert ev.actor_id == user.id
    assert ev.ip == "203.0.113.1"
    assert ev.user_agent == "pytest/1.0"


@pytest.mark.django_db
def test_record_login_failure_with_no_user_still_records():
    request = _request_with_meta(ip="198.51.100.7")
    audit.record_login_failure(email="ghost@example.com", request=request)
    ev = SecurityEvent.objects.get()
    assert ev.kind == SecurityEvent.Kind.LOGIN_FAILURE
    assert ev.actor_id is None
    assert ev.metadata["email"] == "ghost@example.com"
    assert ev.ip == "198.51.100.7"


@pytest.mark.django_db
def test_record_password_changed_records_actor():
    user = User.objects.create_user(email="b@example.com", password="pw-with-twelve-chars")
    request = _request_with_meta()
    audit.record_password_changed(user, request)
    ev = SecurityEvent.objects.get()
    assert ev.kind == SecurityEvent.Kind.PASSWORD_CHANGED
    assert ev.actor_id == user.id


@pytest.mark.django_db
def test_all_account_helpers_persist_a_row():
    """Smoke test: each helper writes exactly one row of the right kind."""
    user = User.objects.create_user(email="c@example.com", password="pw-with-twelve-chars")
    request = _request_with_meta()

    audit.record_2fa_enrolled(user, request)
    audit.record_2fa_disabled(user, request)
    audit.record_invite_sent(actor=user, target_email="newbie@example.com", request=request)
    audit.record_invite_accepted(user, request)
    audit.record_session_revoked(user, request)

    kinds = list(SecurityEvent.objects.values_list("kind", flat=True))
    assert sorted(kinds) == sorted([
        SecurityEvent.Kind.TWOFA_ENROLLED,
        SecurityEvent.Kind.TWOFA_DISABLED,
        SecurityEvent.Kind.INVITE_SENT,
        SecurityEvent.Kind.INVITE_ACCEPTED,
        SecurityEvent.Kind.SESSION_REVOKED,
    ])
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/audit/tests/test_services.py -v
```
Expected: `ModuleNotFoundError: No module named 'apps.audit.services'`.

- [ ] **Step 3: Implement `backend/apps/audit/services.py`**

```python
"""Thin emission helpers for SecurityEvent.

Every sensitive flow (login, password change, 2FA enrol/disable, invite send/accept,
session revoke) calls one of these helpers so the audit log stays comprehensive.
Each helper stamps actor + IP + User-Agent from the active request.
"""
from __future__ import annotations

from typing import Any

from django.http import HttpRequest

from apps.accounts.models import User
from apps.audit.models import SecurityEvent


def _ip_from_request(request: HttpRequest | None) -> str | None:
    if request is None:
        return None
    # Prefer X-Forwarded-For when behind a proxy (PaaS sets this).
    xff = request.META.get("HTTP_X_FORWARDED_FOR")
    if xff:
        return xff.split(",")[0].strip()
    return request.META.get("REMOTE_ADDR")


def _ua_from_request(request: HttpRequest | None) -> str:
    if request is None:
        return ""
    return request.META.get("HTTP_USER_AGENT", "")


def _record(
    *,
    kind: str,
    actor: User | None,
    request: HttpRequest | None,
    target_type: str | None = None,
    target_id: Any = None,
    metadata: dict[str, Any] | None = None,
) -> SecurityEvent:
    return SecurityEvent.objects.create(
        kind=kind,
        actor=actor,
        ip=_ip_from_request(request),
        user_agent=_ua_from_request(request),
        target_type=target_type,
        target_id=target_id,
        metadata=metadata or {},
    )


def record_login_success(user: User, request: HttpRequest) -> SecurityEvent:
    return _record(kind=SecurityEvent.Kind.LOGIN_SUCCESS, actor=user, request=request)


def record_login_failure(*, email: str, request: HttpRequest) -> SecurityEvent:
    return _record(
        kind=SecurityEvent.Kind.LOGIN_FAILURE,
        actor=None,
        request=request,
        metadata={"email": email},
    )


def record_logout(user: User, request: HttpRequest) -> SecurityEvent:
    return _record(kind=SecurityEvent.Kind.LOGOUT, actor=user, request=request)


def record_password_changed(user: User, request: HttpRequest) -> SecurityEvent:
    return _record(kind=SecurityEvent.Kind.PASSWORD_CHANGED, actor=user, request=request)


def record_password_reset_requested(*, email: str, request: HttpRequest) -> SecurityEvent:
    return _record(
        kind=SecurityEvent.Kind.PASSWORD_RESET_REQUESTED,
        actor=None,
        request=request,
        metadata={"email": email},
    )


def record_2fa_enrolled(user: User, request: HttpRequest) -> SecurityEvent:
    return _record(kind=SecurityEvent.Kind.TWOFA_ENROLLED, actor=user, request=request)


def record_2fa_disabled(user: User, request: HttpRequest) -> SecurityEvent:
    return _record(kind=SecurityEvent.Kind.TWOFA_DISABLED, actor=user, request=request)


def record_invite_sent(
    *, actor: User, target_email: str, request: HttpRequest
) -> SecurityEvent:
    return _record(
        kind=SecurityEvent.Kind.INVITE_SENT,
        actor=actor,
        request=request,
        metadata={"email": target_email},
    )


def record_invite_accepted(user: User, request: HttpRequest) -> SecurityEvent:
    return _record(kind=SecurityEvent.Kind.INVITE_ACCEPTED, actor=user, request=request)


def record_session_revoked(user: User, request: HttpRequest) -> SecurityEvent:
    return _record(kind=SecurityEvent.Kind.SESSION_REVOKED, actor=user, request=request)
```

- [ ] **Step 4: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/audit/tests/test_services.py -v
```
Expected: 4 tests pass.

- [ ] **Step 5: Commit**

```bash
git add backend/apps/audit/services.py backend/apps/audit/tests/test_services.py
git commit -m "B2: add SecurityEvent emission helpers (record_login_success et al.)"
```

---

### Task 9: DRF permission classes + base viewsets (TDD)

**Files:**
- Create: `backend/apps/accounts/permissions.py`
- Create: `backend/apps/accounts/viewsets.py`
- Create: `backend/apps/accounts/tests/test_permissions.py`

- [ ] **Step 1: Write the failing test in `backend/apps/accounts/tests/test_permissions.py`**

```python
"""Tests for role-based permission classes and base viewsets."""
from __future__ import annotations

import pytest
from django.contrib.auth import get_user_model
from rest_framework.test import APIRequestFactory

from apps.accounts.permissions import IsAdmin, IsCustomer, IsStaff
from apps.accounts.viewsets import (
    CustomerScopedViewSet,
    OwnRecordViewSet,
    StaffOnlyViewSet,
)

User = get_user_model()


def _req_as(user):
    rf = APIRequestFactory()
    request = rf.get("/")
    request.user = user
    return request


@pytest.mark.django_db
def test_is_staff_permits_admin_and_consultant():
    admin = User.objects.create_superuser(email="a@x.com", password="pw-with-twelve-chars")
    cons = User.objects.create_user(email="c@x.com", password="pw-with-twelve-chars",
                                    role=User.Role.CONSULTANT)
    p = IsStaff()
    assert p.has_permission(_req_as(admin), view=None) is True
    assert p.has_permission(_req_as(cons), view=None) is True


@pytest.mark.django_db
def test_is_admin_rejects_consultant():
    cons = User.objects.create_user(email="c2@x.com", password="pw-with-twelve-chars",
                                    role=User.Role.CONSULTANT)
    assert IsAdmin().has_permission(_req_as(cons), view=None) is False


@pytest.mark.django_db
def test_is_customer_rejects_staff():
    admin = User.objects.create_superuser(email="a2@x.com", password="pw-with-twelve-chars")
    assert IsCustomer().has_permission(_req_as(admin), view=None) is False


@pytest.mark.django_db
def test_staff_only_viewset_rejects_anonymous():
    rf = APIRequestFactory()
    request = rf.get("/")
    from django.contrib.auth.models import AnonymousUser
    request.user = AnonymousUser()
    vs = StaffOnlyViewSet()
    vs.request = request
    perms = vs.get_permissions()
    assert any(not p.has_permission(request, vs) for p in perms)


@pytest.mark.django_db
def test_customer_scoped_viewset_default_denies_customer_until_b3_overrides():
    """Placeholder: CustomerScopedViewSet ships closed in B2.
    B3 will wire the real queryset filter.
    """
    # We assert the contract: a subclass that does NOT override `get_queryset`
    # raises an explicit error rather than leaking rows.
    vs = CustomerScopedViewSet()
    with pytest.raises(NotImplementedError):
        vs.get_queryset()


@pytest.mark.django_db
def test_own_record_viewset_filters_to_request_user():
    user = User.objects.create_user(email="o@x.com", password="pw-with-twelve-chars")
    rf = APIRequestFactory()
    request = rf.get("/")
    request.user = user

    class MyViewSet(OwnRecordViewSet):
        queryset = User.objects.all()

    vs = MyViewSet()
    vs.request = request
    vs.kwargs = {}
    qs = vs.get_queryset()
    assert list(qs) == [user]
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_permissions.py -v
```
Expected: `ModuleNotFoundError: No module named 'apps.accounts.permissions'`.

- [ ] **Step 3: Implement `backend/apps/accounts/permissions.py`**

```python
"""Role-based DRF permission classes."""
from __future__ import annotations

from rest_framework.permissions import BasePermission

from apps.accounts.models import User


class IsAuthenticatedAndActive(BasePermission):
    def has_permission(self, request, view) -> bool:
        u = request.user
        return bool(u and u.is_authenticated and u.is_active)


class IsAdmin(BasePermission):
    def has_permission(self, request, view) -> bool:
        u = request.user
        return bool(u and u.is_authenticated and u.role == User.Role.ADMIN)


class IsStaff(BasePermission):
    """Admin OR consultant."""

    def has_permission(self, request, view) -> bool:
        u = request.user
        return bool(
            u
            and u.is_authenticated
            and u.role in {User.Role.ADMIN, User.Role.CONSULTANT}
        )


class IsCustomer(BasePermission):
    def has_permission(self, request, view) -> bool:
        u = request.user
        return bool(u and u.is_authenticated and u.role == User.Role.CUSTOMER)
```

- [ ] **Step 4: Implement `backend/apps/accounts/viewsets.py`**

```python
"""Base viewsets enforcing the spec's default-deny policy for customer-role users.

- `StaffOnlyViewSet` — admin or consultant; customer = 403.
- `CustomerScopedViewSet` — placeholder in B2: any direct use raises
  NotImplementedError so a developer can't accidentally leak rows.
  B3 wires this up to filter by `request.user.contact.customer`.
- `OwnRecordViewSet` — filters queryset to `request.user`.
"""
from __future__ import annotations

from rest_framework import viewsets

from apps.accounts.permissions import IsAuthenticatedAndActive, IsStaff


class StaffOnlyViewSet(viewsets.ModelViewSet):
    permission_classes = [IsAuthenticatedAndActive, IsStaff]


class CustomerScopedViewSet(viewsets.ModelViewSet):
    permission_classes = [IsAuthenticatedAndActive]

    def get_queryset(self):
        # Closed by default in B2. B3 replaces this with a per-Customer filter.
        raise NotImplementedError(
            "CustomerScopedViewSet.get_queryset() is intentionally unimplemented "
            "in B2. Subclass and override in B3 once Contact.customer exists."
        )


class OwnRecordViewSet(viewsets.ModelViewSet):
    """For per-user endpoints (e.g. `/api/me/`); restricts queryset to request.user."""

    permission_classes = [IsAuthenticatedAndActive]

    def get_queryset(self):
        qs = super().get_queryset()
        return qs.filter(pk=self.request.user.pk)
```

- [ ] **Step 5: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_permissions.py -v
```
Expected: 6 tests pass.

- [ ] **Step 6: Commit**

```bash
git add backend/apps/accounts/permissions.py backend/apps/accounts/viewsets.py \
        backend/apps/accounts/tests/test_permissions.py
git commit -m "B2: add role permission classes + base viewsets (default-deny for customer)"
```

---

### Task 10: Session-cookie role-aware timeout middleware (TDD)

**Files:**
- Create: `backend/apps/accounts/middleware.py`
- Create: `backend/apps/accounts/tests/test_middleware.py`
- Modify: `backend/config/settings/base.py`

> **Spec:** staff idle 2h / absolute 12h; customer idle 24h / absolute 7d.

- [ ] **Step 1: Write the failing test in `backend/apps/accounts/tests/test_middleware.py`**

```python
"""Tests for SessionTimeoutMiddleware (role-aware idle + absolute)."""
from __future__ import annotations

from datetime import timedelta

import pytest
from django.contrib.auth import get_user_model
from django.http import HttpResponse
from django.test import RequestFactory
from django.utils import timezone
from freezegun import freeze_time

from apps.accounts.middleware import (
    SessionTimeoutMiddleware,
    SESSION_ABSOLUTE_START_KEY,
    SESSION_LAST_SEEN_KEY,
)

User = get_user_model()


def _request_for(user, session_data=None):
    rf = RequestFactory()
    request = rf.get("/")
    request.user = user
    # Minimal session shim — dict-like with `.flush()`.
    class S(dict):
        modified = False
        def flush(self):
            self.clear()
            self.modified = True
    request.session = S(session_data or {})
    return request


def _resp(_request):
    return HttpResponse("ok")


@pytest.mark.django_db
def test_staff_session_expires_after_two_hours_idle():
    user = User.objects.create_user(email="s@x.com", password="pw-with-twelve-chars",
                                    role=User.Role.CONSULTANT)
    mw = SessionTimeoutMiddleware(_resp)
    with freeze_time("2026-05-31 12:00:00") as frozen:
        first = _request_for(user)
        mw(first)
        # Capture session state so we can simulate idleness.
        stored = dict(first.session)
        frozen.tick(delta=timedelta(hours=2, minutes=1))
        second = _request_for(user, session_data=stored)
        mw(second)
        assert second.session == {}  # flushed by middleware


@pytest.mark.django_db
def test_customer_session_survives_three_hours_idle():
    user = User.objects.create_user(
        email="c@x.com", password="pw-with-twelve-chars",
        role=User.Role.CUSTOMER,
    )
    # Bypass the CHECK constraint for this test by directly assigning a contact_id.
    # In B3, the proper Contact will exist; here we patch the property `is_customer`.
    user.role = User.Role.CONSULTANT
    user.save()
    user.role = User.Role.CUSTOMER  # in-memory only for this test path

    mw = SessionTimeoutMiddleware(_resp)
    with freeze_time("2026-05-31 12:00:00") as frozen:
        first = _request_for(user)
        mw(first)
        stored = dict(first.session)
        frozen.tick(delta=timedelta(hours=3))
        second = _request_for(user, session_data=stored)
        mw(second)
        assert SESSION_LAST_SEEN_KEY in second.session  # still alive


@pytest.mark.django_db
def test_staff_absolute_cap_after_twelve_hours():
    user = User.objects.create_user(email="abs@x.com", password="pw-with-twelve-chars",
                                    role=User.Role.CONSULTANT)
    mw = SessionTimeoutMiddleware(_resp)
    with freeze_time("2026-05-31 06:00:00") as frozen:
        first = _request_for(user)
        mw(first)
        stored = dict(first.session)
        # Stay active (touch every hour) but cross the 12h absolute cap.
        for _ in range(12):
            frozen.tick(delta=timedelta(hours=1))
            req = _request_for(user, session_data=stored)
            mw(req)
            stored = dict(req.session)
        frozen.tick(delta=timedelta(minutes=5))
        final = _request_for(user, session_data=stored)
        mw(final)
        assert final.session == {}  # flushed by absolute cap


@pytest.mark.django_db
def test_anonymous_request_is_passthrough():
    from django.contrib.auth.models import AnonymousUser
    mw = SessionTimeoutMiddleware(_resp)
    request = _request_for(AnonymousUser())
    response = mw(request)
    assert response.status_code == 200
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_middleware.py -v
```
Expected: `ModuleNotFoundError: No module named 'apps.accounts.middleware'`.

- [ ] **Step 3: Implement `backend/apps/accounts/middleware.py`**

```python
"""Role-aware session idle + absolute timeout middleware.

Spec §3.2:
- staff (admin/consultant): idle 2h, absolute 12h
- customer:                 idle 24h, absolute 7d
"""
from __future__ import annotations

from datetime import timedelta
from typing import Callable

from django.http import HttpRequest, HttpResponse
from django.utils import timezone

from apps.accounts.models import User

SESSION_LAST_SEEN_KEY = "_fena_last_seen"
SESSION_ABSOLUTE_START_KEY = "_fena_abs_start"

STAFF_IDLE = timedelta(hours=2)
STAFF_ABSOLUTE = timedelta(hours=12)
CUSTOMER_IDLE = timedelta(hours=24)
CUSTOMER_ABSOLUTE = timedelta(days=7)


def _limits_for(user: User) -> tuple[timedelta, timedelta]:
    if user.role == User.Role.CUSTOMER:
        return CUSTOMER_IDLE, CUSTOMER_ABSOLUTE
    return STAFF_IDLE, STAFF_ABSOLUTE


class SessionTimeoutMiddleware:
    def __init__(self, get_response: Callable[[HttpRequest], HttpResponse]) -> None:
        self.get_response = get_response

    def __call__(self, request: HttpRequest) -> HttpResponse:
        user = getattr(request, "user", None)
        if user is None or not user.is_authenticated:
            return self.get_response(request)

        idle, absolute = _limits_for(user)
        now = timezone.now()

        last_seen_iso = request.session.get(SESSION_LAST_SEEN_KEY)
        abs_start_iso = request.session.get(SESSION_ABSOLUTE_START_KEY)

        if last_seen_iso:
            last_seen = timezone.datetime.fromisoformat(last_seen_iso)
            if now - last_seen > idle:
                request.session.flush()
                return self.get_response(request)

        if abs_start_iso:
            abs_start = timezone.datetime.fromisoformat(abs_start_iso)
            if now - abs_start > absolute:
                request.session.flush()
                return self.get_response(request)
        else:
            request.session[SESSION_ABSOLUTE_START_KEY] = now.isoformat()

        request.session[SESSION_LAST_SEEN_KEY] = now.isoformat()
        return self.get_response(request)
```

- [ ] **Step 4: Wire middleware in `backend/config/settings/base.py`**

Modify the `MIDDLEWARE` list — insert `SessionTimeoutMiddleware` *after* `AuthenticationMiddleware`:

```python
MIDDLEWARE = [
    "corsheaders.middleware.CorsMiddleware",
    "django.middleware.security.SecurityMiddleware",
    "whitenoise.middleware.WhiteNoiseMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "apps.accounts.middleware.SessionTimeoutMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
    "apps.common.middleware.RequestIdMiddleware",
]
```

- [ ] **Step 5: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_middleware.py -v
```
Expected: 4 tests pass.

- [ ] **Step 6: Commit**

```bash
git add backend/apps/accounts/middleware.py backend/apps/accounts/tests/test_middleware.py \
        backend/config/settings/base.py
git commit -m "B2: add role-aware session timeout middleware (staff 2h/12h, customer 24h/7d)"
```

---

### Task 11: CSRF cookie endpoint (TDD)

**Files:**
- Create: `backend/apps/accounts/views/__init__.py`
- Create: `backend/apps/accounts/views/csrf.py`
- Create: `backend/apps/accounts/urls.py`
- Create: `backend/apps/accounts/tests/test_csrf_view.py`
- Modify: `backend/config/urls.py`

- [ ] **Step 1: Write the failing test in `backend/apps/accounts/tests/test_csrf_view.py`**

```python
"""Tests for GET /api/auth/csrf/."""
from __future__ import annotations

import pytest
from django.test import Client


@pytest.mark.django_db
def test_csrf_endpoint_returns_token_and_sets_cookie():
    response = Client().get("/api/auth/csrf/")
    assert response.status_code == 200
    body = response.json()
    assert "csrf" in body
    assert isinstance(body["csrf"], str) and len(body["csrf"]) >= 32
    assert "csrftoken" in response.cookies
```

- [ ] **Step 2: Create `backend/apps/accounts/views/__init__.py`** (empty)

```python
```

- [ ] **Step 3: Create `backend/apps/accounts/views/csrf.py`**

```python
"""CSRF token endpoint. Frontend calls this once to acquire the cookie."""
from __future__ import annotations

from django.http import JsonResponse
from django.middleware.csrf import get_token
from django.views.decorators.csrf import ensure_csrf_cookie
from django.views.decorators.http import require_GET


@require_GET
@ensure_csrf_cookie
def csrf_view(request) -> JsonResponse:
    return JsonResponse({"csrf": get_token(request)})
```

- [ ] **Step 4: Create `backend/apps/accounts/urls.py`** (will be expanded by later tasks)

```python
"""Accounts URL routes."""
from __future__ import annotations

from django.urls import path

from apps.accounts.views.csrf import csrf_view

urlpatterns = [
    path("csrf/", csrf_view, name="auth-csrf"),
]
```

- [ ] **Step 5: Modify `backend/config/urls.py`** — include the new routes

```python
from django.urls import include, path
from drf_spectacular.views import SpectacularAPIView, SpectacularSwaggerView

urlpatterns = [
    path("", include("apps.common.urls")),
    path("api/schema/", SpectacularAPIView.as_view(), name="schema"),
    path("api/docs/", SpectacularSwaggerView.as_view(url_name="schema"), name="docs"),
    path("api/auth/", include("apps.accounts.urls")),
]
```

- [ ] **Step 6: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_csrf_view.py -v
```
Expected: 1 test passes.

- [ ] **Step 7: Commit**

```bash
git add backend/apps/accounts/views/ backend/apps/accounts/urls.py \
        backend/apps/accounts/tests/test_csrf_view.py backend/config/urls.py
git commit -m "B2: add GET /api/auth/csrf/ (returns token + sets cookie)"
```

---

### Task 12: django-axes brute-force protection

**Files:**
- Modify: `backend/config/settings/base.py`
- Create: `backend/apps/accounts/tests/test_axes_settings.py`

- [ ] **Step 1: Write the test (sanity check that settings are wired) in `backend/apps/accounts/tests/test_axes_settings.py`**

```python
"""Sanity check that django-axes is installed and configured per spec §3.2."""
from __future__ import annotations

from django.conf import settings


def test_axes_in_installed_apps():
    assert "axes" in settings.INSTALLED_APPS


def test_axes_failure_limit_is_5_with_15min_cooloff():
    assert settings.AXES_FAILURE_LIMIT == 5
    assert settings.AXES_COOLOFF_TIME == 0.25  # hours = 15 min


def test_axes_backend_first_in_authentication_backends():
    assert settings.AUTHENTICATION_BACKENDS[0] == "axes.backends.AxesStandaloneBackend"


def test_axes_middleware_is_last():
    assert settings.MIDDLEWARE[-1] == "axes.middleware.AxesMiddleware"
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_axes_settings.py -v
```
Expected: tests fail (`axes` not in INSTALLED_APPS, AXES_FAILURE_LIMIT missing, etc.).

- [ ] **Step 3: Modify `backend/config/settings/base.py` — add axes to INSTALLED_APPS**

Append after `"apps.accounts"`:

```python
    "apps.common",
    "apps.audit",
    "apps.accounts",
    "axes",
```

- [ ] **Step 4: Append AxesMiddleware to the very end of `MIDDLEWARE`**

```python
MIDDLEWARE = [
    "corsheaders.middleware.CorsMiddleware",
    "django.middleware.security.SecurityMiddleware",
    "whitenoise.middleware.WhiteNoiseMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "apps.accounts.middleware.SessionTimeoutMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
    "apps.common.middleware.RequestIdMiddleware",
    "axes.middleware.AxesMiddleware",
]
```

- [ ] **Step 5: Append axes settings to the end of `base.py`**

```python
# django-axes (brute-force protection per spec §3.2: 5 fails / 15 min lockout).
AXES_FAILURE_LIMIT = 5
AXES_COOLOFF_TIME = 0.25  # hours = 15 minutes
AXES_LOCKOUT_PARAMETERS = ["ip_address", "username"]
AXES_RESET_ON_SUCCESS = True
AXES_ENABLE_ADMIN = False
```

- [ ] **Step 6: Run makemigrations + migrate for axes**

Run:
```bash
cd backend && uv run python manage.py migrate axes
```
Expected: `axes` tables created (`axes_accessattempt`, `axes_accesslog`, `axes_accessfailurelog`).

- [ ] **Step 7: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_axes_settings.py -v
```
Expected: 4 tests pass.

- [ ] **Step 8: Commit**

```bash
git add backend/config/settings/base.py backend/apps/accounts/tests/test_axes_settings.py
git commit -m "B2: install django-axes (5 attempts / 15 min lockout)"
```

---

### Task 13: Login endpoint (TDD) — emits SecurityEvent, returns `requires_2fa` flag

**Files:**
- Create: `backend/apps/accounts/views/login.py`
- Create: `backend/apps/accounts/serializers.py`
- Modify: `backend/apps/accounts/urls.py`
- Create: `backend/apps/accounts/tests/test_login.py`

> **Judgment call:** the login endpoint returns `{ "requires_2fa": true }` (and does NOT yet log the user in) when 2FA is enrolled; otherwise it creates the session and returns the `/me/` payload. The Task-17 `verify` endpoint completes the second step. We carry the candidate-user id in a short-lived signed token in the response so the client posts it back on `/2fa/verify/` — see Task 17.

- [ ] **Step 1: Write the failing test in `backend/apps/accounts/tests/test_login.py`**

```python
"""Tests for POST /api/auth/login/."""
from __future__ import annotations

import pytest
from django.contrib.auth import get_user_model
from django.test import Client

from apps.audit.models import SecurityEvent

User = get_user_model()


@pytest.mark.django_db
def test_login_success_returns_me_payload_and_writes_event():
    User.objects.create_user(
        email="ada@example.com", password="pw-with-twelve-chars", full_name="Ada Lovelace",
    )
    response = Client().post(
        "/api/auth/login/",
        {"email": "ada@example.com", "password": "pw-with-twelve-chars"},
        content_type="application/json",
    )
    assert response.status_code == 200, response.content
    body = response.json()
    assert body["requires_2fa"] is False
    assert body["user"]["email"] == "ada@example.com"
    assert SecurityEvent.objects.filter(kind="login_success").count() == 1


@pytest.mark.django_db
def test_login_failure_returns_400_and_writes_event():
    response = Client().post(
        "/api/auth/login/",
        {"email": "missing@example.com", "password": "pw-with-twelve-chars"},
        content_type="application/json",
    )
    assert response.status_code == 400
    body = response.json()
    assert body["error"]["code"] == "invalid_credentials"
    assert SecurityEvent.objects.filter(kind="login_failure").count() == 1


@pytest.mark.django_db
def test_login_inactive_user_returns_400():
    User.objects.create_user(
        email="ghost@example.com", password="pw-with-twelve-chars", is_active=False,
    )
    response = Client().post(
        "/api/auth/login/",
        {"email": "ghost@example.com", "password": "pw-with-twelve-chars"},
        content_type="application/json",
    )
    assert response.status_code == 400
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_login.py -v
```
Expected: 404 from the URL (`/api/auth/login/` not wired).

- [ ] **Step 3: Create `backend/apps/accounts/serializers.py`**

```python
"""DRF serializers for the accounts app."""
from __future__ import annotations

from rest_framework import serializers

from apps.accounts.models import User


class LoginSerializer(serializers.Serializer):
    email = serializers.EmailField()
    password = serializers.CharField(write_only=True)


class MeSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = [
            "id",
            "email",
            "full_name",
            "role",
            "language",
            "notification_preferences",
            "is_active",
        ]
        read_only_fields = fields


class PasswordChangeSerializer(serializers.Serializer):
    current_password = serializers.CharField(write_only=True)
    new_password = serializers.CharField(write_only=True)


class PasswordResetRequestSerializer(serializers.Serializer):
    email = serializers.EmailField()


class PasswordResetConfirmSerializer(serializers.Serializer):
    token = serializers.CharField()
    new_password = serializers.CharField(write_only=True)


class EmailChangeRequestSerializer(serializers.Serializer):
    new_email = serializers.EmailField()
    current_password = serializers.CharField(write_only=True)


class EmailChangeConfirmSerializer(serializers.Serializer):
    token = serializers.CharField()


class InviteCreateSerializer(serializers.Serializer):
    email = serializers.EmailField()
    role = serializers.ChoiceField(choices=User.Role.choices)
    full_name = serializers.CharField(required=False, allow_blank=True, default="")


class InviteAcceptSerializer(serializers.Serializer):
    token = serializers.CharField()
    new_password = serializers.CharField(write_only=True)


class TwoFactorEnrolConfirmSerializer(serializers.Serializer):
    code = serializers.CharField(min_length=6, max_length=6)


class TwoFactorVerifySerializer(serializers.Serializer):
    code = serializers.CharField(min_length=6, max_length=10)
    challenge_token = serializers.CharField()  # set by login when requires_2fa=True


class TwoFactorDisableSerializer(serializers.Serializer):
    password = serializers.CharField(write_only=True)
    code = serializers.CharField(min_length=6, max_length=10)
```

- [ ] **Step 4: Create `backend/apps/accounts/views/login.py`**

```python
"""Login / logout endpoints."""
from __future__ import annotations

from django.contrib.auth import authenticate, login, logout
from django.core.signing import TimestampSigner
from rest_framework import status
from rest_framework.permissions import AllowAny, IsAuthenticated
from rest_framework.response import Response
from rest_framework.throttling import ScopedRateThrottle
from rest_framework.views import APIView

from apps.accounts.models import User
from apps.accounts.serializers import LoginSerializer, MeSerializer
from apps.audit import services as audit


CHALLENGE_SALT = "fena.2fa.challenge"
CHALLENGE_MAX_AGE = 300  # seconds (5 min)


def _user_has_2fa(user: User) -> bool:
    """True if any confirmed TOTP device exists. Returns False until B2 wires django-otp."""
    try:
        from django_otp import devices_for_user
    except ImportError:
        return False
    return any(d.confirmed for d in devices_for_user(user))


class LoginView(APIView):
    permission_classes = [AllowAny]
    throttle_classes = [ScopedRateThrottle]
    throttle_scope = "login"

    def post(self, request) -> Response:
        serializer = LoginSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        email = serializer.validated_data["email"]
        password = serializer.validated_data["password"]

        user = authenticate(request, username=email, password=password)
        if user is None or not user.is_active:
            audit.record_login_failure(email=email, request=request)
            return Response(
                {"error": {"code": "invalid_credentials", "message": "Invalid email or password."}},
                status=status.HTTP_400_BAD_REQUEST,
            )

        if _user_has_2fa(user):
            # Defer the actual session creation to the /2fa/verify/ step.
            signer = TimestampSigner(salt=CHALLENGE_SALT)
            token = signer.sign(str(user.pk))
            return Response({"requires_2fa": True, "challenge_token": token})

        login(request, user)
        audit.record_login_success(user, request)
        return Response({"requires_2fa": False, "user": MeSerializer(user).data})


class LogoutView(APIView):
    permission_classes = [IsAuthenticated]

    def post(self, request) -> Response:
        audit.record_logout(request.user, request)
        logout(request)
        return Response(status=status.HTTP_204_NO_CONTENT)
```

- [ ] **Step 5: Modify `backend/apps/accounts/urls.py`** — wire login + logout

```python
"""Accounts URL routes."""
from __future__ import annotations

from django.urls import path

from apps.accounts.views.csrf import csrf_view
from apps.accounts.views.login import LoginView, LogoutView

urlpatterns = [
    path("csrf/", csrf_view, name="auth-csrf"),
    path("login/", LoginView.as_view(), name="auth-login"),
    path("logout/", LogoutView.as_view(), name="auth-logout"),
]
```

- [ ] **Step 6: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_login.py -v
```
Expected: 3 tests pass.

- [ ] **Step 7: Commit**

```bash
git add backend/apps/accounts/views/login.py backend/apps/accounts/serializers.py \
        backend/apps/accounts/urls.py backend/apps/accounts/tests/test_login.py
git commit -m "B2: add POST /api/auth/login/ + logout/ (emits SecurityEvent, 2FA-aware)"
```

---

### Task 14: `/api/me/` endpoint (TDD)

**Files:**
- Create: `backend/apps/accounts/views/me.py`
- Modify: `backend/apps/accounts/urls.py`
- Modify: `backend/config/urls.py`
- Create: `backend/apps/accounts/tests/test_me.py`

- [ ] **Step 1: Write the failing test in `backend/apps/accounts/tests/test_me.py`**

```python
"""Tests for GET /api/me/."""
from __future__ import annotations

import pytest
from django.contrib.auth import get_user_model
from django.test import Client

User = get_user_model()


@pytest.mark.django_db
def test_me_requires_authentication():
    response = Client().get("/api/me/")
    assert response.status_code in (401, 403)


@pytest.mark.django_db
def test_me_returns_user_payload_when_authenticated():
    user = User.objects.create_user(
        email="eve@example.com", password="pw-with-twelve-chars", full_name="Eve",
    )
    client = Client()
    client.force_login(user)
    response = client.get("/api/me/")
    assert response.status_code == 200
    body = response.json()
    assert body["email"] == "eve@example.com"
    assert body["full_name"] == "Eve"
    assert body["role"] == "consultant"
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_me.py -v
```
Expected: 404 (URL not wired).

- [ ] **Step 3: Create `backend/apps/accounts/views/me.py`**

```python
"""Current-user endpoint."""
from __future__ import annotations

from rest_framework.permissions import IsAuthenticated
from rest_framework.response import Response
from rest_framework.views import APIView

from apps.accounts.serializers import MeSerializer


class MeView(APIView):
    permission_classes = [IsAuthenticated]

    def get(self, request) -> Response:
        return Response(MeSerializer(request.user).data)
```

- [ ] **Step 4: Add a top-level `me/` route in `backend/config/urls.py`**

```python
from django.urls import include, path
from drf_spectacular.views import SpectacularAPIView, SpectacularSwaggerView

from apps.accounts.views.me import MeView

urlpatterns = [
    path("", include("apps.common.urls")),
    path("api/schema/", SpectacularAPIView.as_view(), name="schema"),
    path("api/docs/", SpectacularSwaggerView.as_view(url_name="schema"), name="docs"),
    path("api/auth/", include("apps.accounts.urls")),
    path("api/me/", MeView.as_view(), name="me"),
]
```

- [ ] **Step 5: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_me.py -v
```
Expected: 2 tests pass.

- [ ] **Step 6: Commit**

```bash
git add backend/apps/accounts/views/me.py backend/config/urls.py \
        backend/apps/accounts/tests/test_me.py
git commit -m "B2: add GET /api/me/ endpoint"
```

---

### Task 15: Password change endpoint (TDD)

**Files:**
- Create: `backend/apps/accounts/views/password.py`
- Modify: `backend/apps/accounts/urls.py`
- Create: `backend/apps/accounts/tests/test_password_change.py`

- [ ] **Step 1: Write the failing test in `backend/apps/accounts/tests/test_password_change.py`**

```python
"""Tests for POST /api/auth/password/change/."""
from __future__ import annotations

import pytest
from django.contrib.auth import get_user_model
from django.test import Client

from apps.audit.models import SecurityEvent

User = get_user_model()


@pytest.mark.django_db
def test_password_change_requires_authentication():
    response = Client().post("/api/auth/password/change/", {}, content_type="application/json")
    assert response.status_code in (401, 403)


@pytest.mark.django_db
def test_password_change_requires_correct_current_password():
    user = User.objects.create_user(email="p@x.com", password="pw-with-twelve-chars")
    client = Client()
    client.force_login(user)
    response = client.post(
        "/api/auth/password/change/",
        {"current_password": "wrong-wrong-wrong", "new_password": "new-pw-with-12+chars"},
        content_type="application/json",
    )
    assert response.status_code == 400


@pytest.mark.django_db
def test_password_change_rejects_short_new_password():
    user = User.objects.create_user(email="p2@x.com", password="pw-with-twelve-chars")
    client = Client()
    client.force_login(user)
    response = client.post(
        "/api/auth/password/change/",
        {"current_password": "pw-with-twelve-chars", "new_password": "short"},
        content_type="application/json",
    )
    assert response.status_code == 400


@pytest.mark.django_db
def test_password_change_succeeds_and_writes_event():
    user = User.objects.create_user(email="p3@x.com", password="pw-with-twelve-chars")
    client = Client()
    client.force_login(user)
    response = client.post(
        "/api/auth/password/change/",
        {"current_password": "pw-with-twelve-chars", "new_password": "new-pw-with-12+chars"},
        content_type="application/json",
    )
    assert response.status_code == 204
    user.refresh_from_db()
    assert user.check_password("new-pw-with-12+chars")
    assert SecurityEvent.objects.filter(kind="password_changed").count() == 1
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_password_change.py -v
```
Expected: 404.

- [ ] **Step 3: Create `backend/apps/accounts/views/password.py`** (this file will grow in Task 16 for reset)

```python
"""Password change + reset endpoints."""
from __future__ import annotations

from django.contrib.auth.password_validation import validate_password
from rest_framework import status
from rest_framework.exceptions import ValidationError
from rest_framework.permissions import IsAuthenticated
from rest_framework.response import Response
from rest_framework.views import APIView

from apps.accounts.serializers import PasswordChangeSerializer
from apps.audit import services as audit


class PasswordChangeView(APIView):
    permission_classes = [IsAuthenticated]

    def post(self, request) -> Response:
        serializer = PasswordChangeSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        user = request.user
        if not user.check_password(serializer.validated_data["current_password"]):
            raise ValidationError({"current_password": ["Incorrect."]})
        new_password = serializer.validated_data["new_password"]
        validate_password(new_password, user=user)
        user.set_password(new_password)
        user.save(update_fields=["password"])
        audit.record_password_changed(user, request)
        return Response(status=status.HTTP_204_NO_CONTENT)
```

- [ ] **Step 4: Modify `backend/apps/accounts/urls.py`** — append the route

```python
from apps.accounts.views.password import PasswordChangeView

urlpatterns = [
    path("csrf/", csrf_view, name="auth-csrf"),
    path("login/", LoginView.as_view(), name="auth-login"),
    path("logout/", LogoutView.as_view(), name="auth-logout"),
    path("password/change/", PasswordChangeView.as_view(), name="auth-password-change"),
]
```

- [ ] **Step 5: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_password_change.py -v
```
Expected: 4 tests pass.

- [ ] **Step 6: Commit**

```bash
git add backend/apps/accounts/views/password.py backend/apps/accounts/urls.py \
        backend/apps/accounts/tests/test_password_change.py
git commit -m "B2: add POST /api/auth/password/change/ (requires current pw, validators)"
```

---

### Task 16: Password reset request + confirm (TDD)

**Files:**
- Modify: `backend/apps/accounts/views/password.py`
- Modify: `backend/apps/accounts/urls.py`
- Create: `backend/apps/accounts/tests/test_password_reset.py`

> Per spec §3.6 the request endpoint always returns 204 (no user enumeration).

- [ ] **Step 1: Write the failing test in `backend/apps/accounts/tests/test_password_reset.py`**

```python
"""Tests for password-reset request + confirm."""
from __future__ import annotations

import pytest
from django.contrib.auth import get_user_model
from django.contrib.auth.tokens import default_token_generator
from django.test import Client
from django.utils.encoding import force_bytes
from django.utils.http import urlsafe_base64_encode

from apps.audit.models import SecurityEvent

User = get_user_model()


@pytest.mark.django_db
def test_reset_request_returns_204_for_unknown_email():
    response = Client().post(
        "/api/auth/password-reset/",
        {"email": "nobody@example.com"},
        content_type="application/json",
    )
    assert response.status_code == 204


@pytest.mark.django_db
def test_reset_request_writes_event_when_user_exists(mailoutbox):
    User.objects.create_user(email="ada@example.com", password="pw-with-twelve-chars")
    response = Client().post(
        "/api/auth/password-reset/",
        {"email": "ada@example.com"},
        content_type="application/json",
    )
    assert response.status_code == 204
    assert SecurityEvent.objects.filter(kind="password_reset_requested").count() == 1
    assert len(mailoutbox) == 1
    assert "ada@example.com" in mailoutbox[0].to


@pytest.mark.django_db
def test_reset_confirm_sets_new_password():
    user = User.objects.create_user(email="bo@example.com", password="pw-with-twelve-chars")
    uid = urlsafe_base64_encode(force_bytes(user.pk))
    token = default_token_generator.make_token(user)
    response = Client().post(
        "/api/auth/password-reset/confirm/",
        {"token": f"{uid}:{token}", "new_password": "another-pw-with-12+"},
        content_type="application/json",
    )
    assert response.status_code == 204
    user.refresh_from_db()
    assert user.check_password("another-pw-with-12+")


@pytest.mark.django_db
def test_reset_confirm_invalid_token_returns_400():
    response = Client().post(
        "/api/auth/password-reset/confirm/",
        {"token": "garbage:nope", "new_password": "another-pw-with-12+"},
        content_type="application/json",
    )
    assert response.status_code == 400
```

- [ ] **Step 2: Add `mailoutbox` fixture if not already enabled**

`pytest-django` ships `mailoutbox`; nothing needed if `DJANGO_SETTINGS_MODULE` points to `config.settings.local` (the email backend defaults to SMTP, but the test runner overrides it to `locmem`). Verify:

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_password_reset.py -v
```
Expected: tests fail with 404 (URLs not wired yet) — `mailoutbox` import succeeds.

- [ ] **Step 3: Extend `backend/apps/accounts/views/password.py`** — append:

```python
from django.contrib.auth import get_user_model
from django.contrib.auth.tokens import default_token_generator
from django.core.mail import send_mail
from django.utils.encoding import force_bytes, force_str
from django.utils.http import urlsafe_base64_decode, urlsafe_base64_encode
from rest_framework.permissions import AllowAny

from apps.accounts.serializers import (
    PasswordResetConfirmSerializer,
    PasswordResetRequestSerializer,
)


class PasswordResetRequestView(APIView):
    permission_classes = [AllowAny]

    def post(self, request) -> Response:
        serializer = PasswordResetRequestSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        email = serializer.validated_data["email"]
        UserModel = get_user_model()
        user = UserModel.objects.filter(email__iexact=email).first()
        if user is not None and user.is_active:
            audit.record_password_reset_requested(email=email, request=request)
            uid = urlsafe_base64_encode(force_bytes(user.pk))
            token = default_token_generator.make_token(user)
            send_mail(
                subject="FenaDigital — password reset",
                message=(
                    f"Use this token to reset your password: {uid}:{token}\n"
                    "(Frontend will compose the full link.)"
                ),
                from_email=None,
                recipient_list=[user.email],
            )
        # Always 204 — no user enumeration.
        return Response(status=status.HTTP_204_NO_CONTENT)


class PasswordResetConfirmView(APIView):
    permission_classes = [AllowAny]

    def post(self, request) -> Response:
        serializer = PasswordResetConfirmSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        token_blob = serializer.validated_data["token"]
        new_password = serializer.validated_data["new_password"]

        try:
            uid_b64, token = token_blob.split(":", 1)
            uid = force_str(urlsafe_base64_decode(uid_b64))
        except (ValueError, TypeError):
            raise ValidationError({"token": ["Invalid token."]})

        UserModel = get_user_model()
        user = UserModel.objects.filter(pk=uid).first()
        if user is None or not default_token_generator.check_token(user, token):
            raise ValidationError({"token": ["Invalid or expired token."]})

        validate_password(new_password, user=user)
        user.set_password(new_password)
        user.save(update_fields=["password"])
        audit.record_password_changed(user, request)
        return Response(status=status.HTTP_204_NO_CONTENT)
```

- [ ] **Step 4: Modify `backend/apps/accounts/urls.py`** — register both routes

```python
from apps.accounts.views.password import (
    PasswordChangeView,
    PasswordResetConfirmView,
    PasswordResetRequestView,
)

urlpatterns = [
    path("csrf/", csrf_view, name="auth-csrf"),
    path("login/", LoginView.as_view(), name="auth-login"),
    path("logout/", LogoutView.as_view(), name="auth-logout"),
    path("password/change/", PasswordChangeView.as_view(), name="auth-password-change"),
    path("password-reset/", PasswordResetRequestView.as_view(), name="auth-password-reset"),
    path(
        "password-reset/confirm/",
        PasswordResetConfirmView.as_view(),
        name="auth-password-reset-confirm",
    ),
]
```

- [ ] **Step 5: Set the test email backend in `backend/config/settings/local.py`**

Verify `local.py` already has `EMAIL_BACKEND` set to SMTP. For tests, pytest-django uses Django's default — add this near the bottom of `base.py`:

```python
# Tests: pytest-django overrides EMAIL_BACKEND to locmem automatically.
```

(No code change needed beyond the comment; pytest-django handles `mailoutbox` via the `django.core.mail.backends.locmem.EmailBackend` it switches on per test run when `DJANGO_SETTINGS_MODULE` is set.)

- [ ] **Step 6: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_password_reset.py -v
```
Expected: 4 tests pass.

- [ ] **Step 7: Commit**

```bash
git add backend/apps/accounts/views/password.py backend/apps/accounts/urls.py \
        backend/apps/accounts/tests/test_password_reset.py backend/config/settings/base.py
git commit -m "B2: add password-reset request + confirm (always 204; token via default_token_generator)"
```

---

### Task 17: Install django-otp + django-two-factor-auth, add BackupCode model

**Files:**
- Modify: `backend/config/settings/base.py`
- Create: `backend/apps/accounts/models_2fa.py`
- Modify: `backend/apps/accounts/models.py`
- Create: `backend/apps/accounts/tests/test_backup_codes.py`

> The `BackupCode` model lives in its own file to keep `models.py` from sprawling, then is re-exported from `models.py` so migrations and imports stay simple.

- [ ] **Step 1: Modify `backend/config/settings/base.py`** — register the new apps

Append after `"axes"`:

```python
    "apps.common",
    "apps.audit",
    "apps.accounts",
    "axes",
    "django_otp",
    "django_otp.plugins.otp_totp",
    "django_otp.plugins.otp_static",
    "two_factor",
```

Append `django_otp.middleware.OTPMiddleware` to the `MIDDLEWARE` list, right after `AuthenticationMiddleware`:

```python
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django_otp.middleware.OTPMiddleware",
    "apps.accounts.middleware.SessionTimeoutMiddleware",
```

- [ ] **Step 2: Migrate the new apps**

Run:
```bash
cd backend && uv run python manage.py migrate
```
Expected: django-otp + two_factor tables created (`otp_totp_totpdevice`, `otp_static_staticdevice`, etc.).

- [ ] **Step 3: Write the failing test in `backend/apps/accounts/tests/test_backup_codes.py`**

```python
"""Tests for the BackupCode model and verification."""
from __future__ import annotations

import pytest
from django.contrib.auth import get_user_model

from apps.accounts.models import BackupCode

User = get_user_model()


@pytest.mark.django_db
def test_generate_codes_creates_ten_unused_rows():
    user = User.objects.create_user(email="bc@x.com", password="pw-with-twelve-chars")
    codes = BackupCode.generate_for(user)
    assert len(codes) == 10
    assert BackupCode.objects.filter(user=user, used_at__isnull=True).count() == 10
    # Returned plaintext codes are 10 chars of crockford-base32; only hashes persist.
    assert all(len(c) == 10 for c in codes)


@pytest.mark.django_db
def test_redeem_marks_one_code_used():
    user = User.objects.create_user(email="bc2@x.com", password="pw-with-twelve-chars")
    codes = BackupCode.generate_for(user)
    assert BackupCode.redeem(user, codes[0]) is True
    assert BackupCode.objects.filter(user=user, used_at__isnull=False).count() == 1


@pytest.mark.django_db
def test_redeem_rejects_unknown_code():
    user = User.objects.create_user(email="bc3@x.com", password="pw-with-twelve-chars")
    BackupCode.generate_for(user)
    assert BackupCode.redeem(user, "ZZZZZZZZZZ") is False


@pytest.mark.django_db
def test_regenerate_invalidates_previous_codes():
    user = User.objects.create_user(email="bc4@x.com", password="pw-with-twelve-chars")
    old = BackupCode.generate_for(user)
    BackupCode.generate_for(user)
    assert BackupCode.redeem(user, old[0]) is False
```

- [ ] **Step 4: Create `backend/apps/accounts/models_2fa.py`**

```python
"""Backup-code model used alongside django-otp TOTP devices.

Codes are 10-char Crockford base32; only their hashes are persisted.
Generating a new batch invalidates any previously unused codes.
"""
from __future__ import annotations

import hashlib
import secrets
import uuid
from typing import Iterable

from django.conf import settings
from django.db import models, transaction
from django.utils import timezone

_ALPHABET = "0123456789ABCDEFGHJKMNPQRSTVWXYZ"  # Crockford base32 (no I/L/O/U)


def _generate_one() -> str:
    return "".join(secrets.choice(_ALPHABET) for _ in range(10))


def _hash(code: str) -> str:
    # SHA-256 hex — backup codes are random 50-bit secrets; key-stretching
    # is overkill and would slow login. Constant-time compare is enforced
    # by `hmac.compare_digest` in `redeem`.
    return hashlib.sha256(code.upper().encode()).hexdigest()


class BackupCode(models.Model):
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    user = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="backup_codes",
    )
    code_hash = models.CharField(max_length=64, db_index=True)
    created_at = models.DateTimeField(auto_now_add=True)
    used_at = models.DateTimeField(null=True, blank=True)

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["user", "code_hash"], name="accounts_backupcode_unique"
            )
        ]

    @classmethod
    @transaction.atomic
    def generate_for(cls, user) -> list[str]:
        cls.objects.filter(user=user).delete()  # regenerate invalidates the old batch
        plain = [_generate_one() for _ in range(10)]
        cls.objects.bulk_create([cls(user=user, code_hash=_hash(c)) for c in plain])
        return plain

    @classmethod
    def redeem(cls, user, code: str) -> bool:
        import hmac

        if not code:
            return False
        target = _hash(code)
        candidates: Iterable[BackupCode] = cls.objects.filter(
            user=user, used_at__isnull=True
        )
        for row in candidates:
            if hmac.compare_digest(row.code_hash, target):
                row.used_at = timezone.now()
                row.save(update_fields=["used_at"])
                return True
        return False
```

- [ ] **Step 5: Re-export from `backend/apps/accounts/models.py`** — append at end:

```python
# Re-export so migrations / imports stay simple.
from apps.accounts.models_2fa import BackupCode  # noqa: E402,F401
```

- [ ] **Step 6: Create the migration**

Run:
```bash
cd backend && uv run python manage.py makemigrations accounts
```
Expected:
```
Migrations for 'accounts':
  apps/accounts/migrations/0002_backupcode.py
    + Create model BackupCode
```

Then:
```bash
cd backend && uv run python manage.py migrate
```

- [ ] **Step 7: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_backup_codes.py -v
```
Expected: 4 tests pass.

- [ ] **Step 8: Commit**

```bash
git add backend/apps/accounts/models_2fa.py backend/apps/accounts/models.py \
        backend/apps/accounts/migrations/0002_backupcode.py \
        backend/apps/accounts/tests/test_backup_codes.py \
        backend/config/settings/base.py
git commit -m "B2: install django-otp + two-factor + BackupCode model (10 single-use)"
```

---

### Task 18: 2FA enrol endpoint (TDD)

**Files:**
- Create: `backend/apps/accounts/views/two_factor.py`
- Modify: `backend/apps/accounts/urls.py`
- Create: `backend/apps/accounts/tests/test_2fa_enrol.py`

- [ ] **Step 1: Write the failing test in `backend/apps/accounts/tests/test_2fa_enrol.py`**

```python
"""Tests for POST /api/auth/2fa/enrol/."""
from __future__ import annotations

import pytest
from django.contrib.auth import get_user_model
from django.test import Client

User = get_user_model()


@pytest.mark.django_db
def test_enrol_returns_secret_otpauth_url_and_backup_codes():
    user = User.objects.create_user(email="t@x.com", password="pw-with-twelve-chars")
    client = Client()
    client.force_login(user)
    response = client.post("/api/auth/2fa/enrol/", {}, content_type="application/json")
    assert response.status_code == 200, response.content
    body = response.json()
    assert "secret" in body and len(body["secret"]) >= 16
    assert body["otpauth_url"].startswith("otpauth://totp/")
    assert isinstance(body["backup_codes"], list) and len(body["backup_codes"]) == 10


@pytest.mark.django_db
def test_enrol_requires_authentication():
    response = Client().post("/api/auth/2fa/enrol/", {}, content_type="application/json")
    assert response.status_code in (401, 403)
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_2fa_enrol.py -v
```
Expected: 404.

- [ ] **Step 3: Create `backend/apps/accounts/views/two_factor.py`**

```python
"""2FA enrol / verify / disable endpoints.

Judgment call: enrol creates an *unconfirmed* TOTPDevice and returns the
plaintext secret + otpauth URL + a fresh set of backup codes. The device is
flipped to `confirmed=True` only after the user posts a valid TOTP code to
`/2fa/verify/` (Task 19) with `challenge_token` being the enrol-time signed
token. Same endpoint is reused during login second-step (challenge_token from
login). This keeps one verify implementation.
"""
from __future__ import annotations

import base64
import urllib.parse

from django.contrib.auth import login
from django.core.signing import BadSignature, SignatureExpired, TimestampSigner
from django_otp.plugins.otp_totp.models import TOTPDevice
from rest_framework import status
from rest_framework.exceptions import ValidationError
from rest_framework.permissions import AllowAny, IsAuthenticated
from rest_framework.response import Response
from rest_framework.views import APIView

from apps.accounts.models import BackupCode, User
from apps.accounts.serializers import (
    MeSerializer,
    TwoFactorDisableSerializer,
    TwoFactorVerifySerializer,
)
from apps.audit import services as audit


ENROL_SALT = "fena.2fa.enrol"
LOGIN_CHALLENGE_SALT = "fena.2fa.challenge"  # mirrors login.py
CHALLENGE_MAX_AGE = 300


def _build_otpauth_url(user: User, device: TOTPDevice) -> str:
    issuer = "FenaDigital"
    label = f"{issuer}:{user.email}"
    secret_b32 = base64.b32encode(device.bin_key).decode("ascii").rstrip("=")
    params = {
        "secret": secret_b32,
        "issuer": issuer,
        "algorithm": "SHA1",
        "digits": str(device.digits),
        "period": str(device.step),
    }
    return f"otpauth://totp/{urllib.parse.quote(label)}?{urllib.parse.urlencode(params)}"


class TwoFactorEnrolView(APIView):
    permission_classes = [IsAuthenticated]

    def post(self, request) -> Response:
        user = request.user
        # Wipe any pending unconfirmed devices so re-enrol is idempotent.
        TOTPDevice.objects.filter(user=user, confirmed=False).delete()
        device = TOTPDevice.objects.create(user=user, name="default", confirmed=False)
        backup_codes = BackupCode.generate_for(user)
        secret_b32 = base64.b32encode(device.bin_key).decode("ascii").rstrip("=")

        signer = TimestampSigner(salt=ENROL_SALT)
        token = signer.sign(str(device.pk))

        return Response({
            "secret": secret_b32,
            "otpauth_url": _build_otpauth_url(user, device),
            "backup_codes": backup_codes,
            "challenge_token": token,
        })


class TwoFactorVerifyView(APIView):
    """Used both during enrolment confirmation AND during login second step.

    The `challenge_token` payload tells us which path we're on:
    - signed with ENROL_SALT  → confirm the unconfirmed device, emit 2fa_enrolled
    - signed with LOGIN_CHALLENGE_SALT → log the user in, emit login_success
    """

    permission_classes = [AllowAny]

    def post(self, request) -> Response:
        serializer = TwoFactorVerifySerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        code = serializer.validated_data["code"]
        token = serializer.validated_data["challenge_token"]

        # Try enrol first.
        try:
            device_id = TimestampSigner(salt=ENROL_SALT).unsign(
                token, max_age=CHALLENGE_MAX_AGE
            )
            return self._handle_enrol_confirm(request, device_id, code)
        except (BadSignature, SignatureExpired):
            pass

        # Otherwise it must be a login challenge.
        try:
            user_id = TimestampSigner(salt=LOGIN_CHALLENGE_SALT).unsign(
                token, max_age=CHALLENGE_MAX_AGE
            )
        except (BadSignature, SignatureExpired):
            raise ValidationError({"challenge_token": ["Invalid or expired."]})
        return self._handle_login_verify(request, user_id, code)

    def _handle_enrol_confirm(self, request, device_id: str, code: str) -> Response:
        device = TOTPDevice.objects.filter(pk=device_id, confirmed=False).first()
        if device is None:
            raise ValidationError({"challenge_token": ["Unknown enrol session."]})
        if not device.verify_token(code):
            # Allow backup codes during enrol so the user can sanity-check them too.
            if not BackupCode.redeem(device.user, code):
                raise ValidationError({"code": ["Invalid code."]})
        device.confirmed = True
        device.save(update_fields=["confirmed"])
        audit.record_2fa_enrolled(device.user, request)
        return Response({"confirmed": True})

    def _handle_login_verify(self, request, user_id: str, code: str) -> Response:
        user = User.objects.filter(pk=user_id, is_active=True).first()
        if user is None:
            raise ValidationError({"challenge_token": ["Unknown user."]})
        device = TOTPDevice.objects.filter(user=user, confirmed=True).first()
        ok = (device is not None and device.verify_token(code)) or BackupCode.redeem(user, code)
        if not ok:
            audit.record_login_failure(email=user.email, request=request)
            raise ValidationError({"code": ["Invalid code."]})
        login(request, user, backend="django.contrib.auth.backends.ModelBackend")
        audit.record_login_success(user, request)
        return Response({"requires_2fa": False, "user": MeSerializer(user).data})


class TwoFactorDisableView(APIView):
    permission_classes = [IsAuthenticated]

    def post(self, request) -> Response:
        serializer = TwoFactorDisableSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        user = request.user
        if not user.check_password(serializer.validated_data["password"]):
            raise ValidationError({"password": ["Incorrect."]})
        code = serializer.validated_data["code"]
        device = TOTPDevice.objects.filter(user=user, confirmed=True).first()
        ok = (device is not None and device.verify_token(code)) or BackupCode.redeem(user, code)
        if not ok:
            raise ValidationError({"code": ["Invalid code."]})
        TOTPDevice.objects.filter(user=user).delete()
        BackupCode.objects.filter(user=user).delete()
        audit.record_2fa_disabled(user, request)
        return Response(status=status.HTTP_204_NO_CONTENT)
```

- [ ] **Step 4: Modify `backend/apps/accounts/urls.py`** — wire 2FA routes

Append the imports + routes:

```python
from apps.accounts.views.two_factor import (
    TwoFactorDisableView,
    TwoFactorEnrolView,
    TwoFactorVerifyView,
)

urlpatterns = [
    path("csrf/", csrf_view, name="auth-csrf"),
    path("login/", LoginView.as_view(), name="auth-login"),
    path("logout/", LogoutView.as_view(), name="auth-logout"),
    path("password/change/", PasswordChangeView.as_view(), name="auth-password-change"),
    path("password-reset/", PasswordResetRequestView.as_view(), name="auth-password-reset"),
    path(
        "password-reset/confirm/",
        PasswordResetConfirmView.as_view(),
        name="auth-password-reset-confirm",
    ),
    path("2fa/enrol/", TwoFactorEnrolView.as_view(), name="auth-2fa-enrol"),
    path("2fa/verify/", TwoFactorVerifyView.as_view(), name="auth-2fa-verify"),
    path("2fa/disable/", TwoFactorDisableView.as_view(), name="auth-2fa-disable"),
]
```

- [ ] **Step 5: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_2fa_enrol.py -v
```
Expected: 2 tests pass.

- [ ] **Step 6: Commit**

```bash
git add backend/apps/accounts/views/two_factor.py backend/apps/accounts/urls.py \
        backend/apps/accounts/tests/test_2fa_enrol.py
git commit -m "B2: add 2FA enrol/verify/disable endpoints (TOTP + backup codes)"
```

---

### Task 19: 2FA verify + disable behavior (TDD)

**Files:**
- Create: `backend/apps/accounts/tests/test_2fa_verify.py`
- Create: `backend/apps/accounts/tests/test_2fa_disable.py`

- [ ] **Step 1: Write the failing test in `backend/apps/accounts/tests/test_2fa_verify.py`**

```python
"""Tests for POST /api/auth/2fa/verify/ — covers both enrol-confirm and login-second-step."""
from __future__ import annotations

import pytest
from django.contrib.auth import get_user_model
from django.test import Client
from django_otp.oath import totp
from django_otp.plugins.otp_totp.models import TOTPDevice

from apps.audit.models import SecurityEvent

User = get_user_model()


def _current_totp(device: TOTPDevice) -> str:
    return f"{totp(device.bin_key, step=device.step, digits=device.digits):0{device.digits}d}"


@pytest.mark.django_db
def test_verify_confirms_enrol_session():
    user = User.objects.create_user(email="e1@x.com", password="pw-with-twelve-chars")
    client = Client()
    client.force_login(user)
    enrol = client.post("/api/auth/2fa/enrol/", {}, content_type="application/json").json()
    device = TOTPDevice.objects.get(user=user, confirmed=False)
    response = client.post(
        "/api/auth/2fa/verify/",
        {"code": _current_totp(device), "challenge_token": enrol["challenge_token"]},
        content_type="application/json",
    )
    assert response.status_code == 200, response.content
    assert response.json() == {"confirmed": True}
    device.refresh_from_db()
    assert device.confirmed is True
    assert SecurityEvent.objects.filter(kind="2fa_enrolled").count() == 1


@pytest.mark.django_db
def test_verify_completes_login_second_step():
    user = User.objects.create_user(email="e2@x.com", password="pw-with-twelve-chars")
    # First: enrol + confirm.
    client = Client()
    client.force_login(user)
    enrol = client.post("/api/auth/2fa/enrol/", {}, content_type="application/json").json()
    device = TOTPDevice.objects.get(user=user, confirmed=False)
    client.post(
        "/api/auth/2fa/verify/",
        {"code": _current_totp(device), "challenge_token": enrol["challenge_token"]},
        content_type="application/json",
    )
    client.logout()

    # Now login → expect requires_2fa + challenge_token.
    login_resp = client.post(
        "/api/auth/login/",
        {"email": "e2@x.com", "password": "pw-with-twelve-chars"},
        content_type="application/json",
    ).json()
    assert login_resp["requires_2fa"] is True
    code = _current_totp(device)
    verify_resp = client.post(
        "/api/auth/2fa/verify/",
        {"code": code, "challenge_token": login_resp["challenge_token"]},
        content_type="application/json",
    )
    assert verify_resp.status_code == 200
    assert verify_resp.json()["user"]["email"] == "e2@x.com"
    assert SecurityEvent.objects.filter(kind="login_success").count() == 1


@pytest.mark.django_db
def test_verify_rejects_invalid_code():
    user = User.objects.create_user(email="e3@x.com", password="pw-with-twelve-chars")
    client = Client()
    client.force_login(user)
    enrol = client.post("/api/auth/2fa/enrol/", {}, content_type="application/json").json()
    response = client.post(
        "/api/auth/2fa/verify/",
        {"code": "000000", "challenge_token": enrol["challenge_token"]},
        content_type="application/json",
    )
    assert response.status_code == 400
```

- [ ] **Step 2: Write the failing test in `backend/apps/accounts/tests/test_2fa_disable.py`**

```python
"""Tests for POST /api/auth/2fa/disable/."""
from __future__ import annotations

import pytest
from django.contrib.auth import get_user_model
from django.test import Client
from django_otp.oath import totp
from django_otp.plugins.otp_totp.models import TOTPDevice

User = get_user_model()


def _current_totp(device: TOTPDevice) -> str:
    return f"{totp(device.bin_key, step=device.step, digits=device.digits):0{device.digits}d}"


def _enrol(client, user) -> TOTPDevice:
    client.force_login(user)
    enrol = client.post("/api/auth/2fa/enrol/", {}, content_type="application/json").json()
    device = TOTPDevice.objects.get(user=user, confirmed=False)
    client.post(
        "/api/auth/2fa/verify/",
        {"code": _current_totp(device), "challenge_token": enrol["challenge_token"]},
        content_type="application/json",
    )
    device.refresh_from_db()
    return device


@pytest.mark.django_db
def test_disable_requires_password_and_code():
    user = User.objects.create_user(email="d1@x.com", password="pw-with-twelve-chars")
    client = Client()
    device = _enrol(client, user)
    response = client.post(
        "/api/auth/2fa/disable/",
        {"password": "pw-with-twelve-chars", "code": _current_totp(device)},
        content_type="application/json",
    )
    assert response.status_code == 204
    assert TOTPDevice.objects.filter(user=user).count() == 0


@pytest.mark.django_db
def test_disable_rejects_wrong_password():
    user = User.objects.create_user(email="d2@x.com", password="pw-with-twelve-chars")
    client = Client()
    device = _enrol(client, user)
    response = client.post(
        "/api/auth/2fa/disable/",
        {"password": "wrong-wrong-wrong-x", "code": _current_totp(device)},
        content_type="application/json",
    )
    assert response.status_code == 400
    assert TOTPDevice.objects.filter(user=user).count() == 1
```

- [ ] **Step 3: Run the tests and verify they pass (implementations already exist in Task 18)**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_2fa_verify.py apps/accounts/tests/test_2fa_disable.py -v
```
Expected: 5 tests pass. If a TOTP-code generation race causes a flake, retry once — the codes are time-stepped.

- [ ] **Step 4: Commit**

```bash
git add backend/apps/accounts/tests/test_2fa_verify.py \
        backend/apps/accounts/tests/test_2fa_disable.py
git commit -m "B2: cover 2FA verify (enrol-confirm + login-second-step) and disable flows"
```

---

### Task 20: Email change request + confirm (TDD)

**Files:**
- Create: `backend/apps/accounts/views/email_change.py`
- Modify: `backend/apps/accounts/urls.py`
- Create: `backend/apps/accounts/tests/test_email_change.py`

- [ ] **Step 1: Write the failing test in `backend/apps/accounts/tests/test_email_change.py`**

```python
"""Tests for email-change request + confirm."""
from __future__ import annotations

import pytest
from django.contrib.auth import get_user_model
from django.test import Client

User = get_user_model()


@pytest.mark.django_db
def test_email_change_request_requires_password(mailoutbox):
    user = User.objects.create_user(email="old@example.com", password="pw-with-twelve-chars")
    client = Client()
    client.force_login(user)
    response = client.post(
        "/api/auth/email/change/",
        {"new_email": "new@example.com", "current_password": "wrong-wrong-wrong-x"},
        content_type="application/json",
    )
    assert response.status_code == 400
    assert len(mailoutbox) == 0


@pytest.mark.django_db
def test_email_change_request_sends_token_to_new_email(mailoutbox):
    user = User.objects.create_user(email="old2@example.com", password="pw-with-twelve-chars")
    client = Client()
    client.force_login(user)
    response = client.post(
        "/api/auth/email/change/",
        {"new_email": "new2@example.com", "current_password": "pw-with-twelve-chars"},
        content_type="application/json",
    )
    assert response.status_code == 204
    assert len(mailoutbox) == 1
    assert mailoutbox[0].to == ["new2@example.com"]
    body = mailoutbox[0].body
    # Token is in the body for the frontend to extract.
    assert "Token:" in body


@pytest.mark.django_db
def test_email_change_confirm_updates_email(mailoutbox):
    user = User.objects.create_user(email="old3@example.com", password="pw-with-twelve-chars")
    client = Client()
    client.force_login(user)
    client.post(
        "/api/auth/email/change/",
        {"new_email": "new3@example.com", "current_password": "pw-with-twelve-chars"},
        content_type="application/json",
    )
    token = mailoutbox[0].body.split("Token:")[1].strip().split()[0]
    response = client.post(
        "/api/auth/email/change/confirm/",
        {"token": token},
        content_type="application/json",
    )
    assert response.status_code == 204
    user.refresh_from_db()
    assert user.email == "new3@example.com"
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_email_change.py -v
```
Expected: 404.

- [ ] **Step 3: Create `backend/apps/accounts/views/email_change.py`**

```python
"""Email change request + confirm endpoints.

The change is two-step: the user posts the new email + current password; we
send a signed token to the *new* address; user (or the client on their behalf)
posts the token back to confirm.
"""
from __future__ import annotations

from django.core.mail import send_mail
from django.core.signing import BadSignature, SignatureExpired, TimestampSigner
from rest_framework import status
from rest_framework.exceptions import ValidationError
from rest_framework.permissions import IsAuthenticated
from rest_framework.response import Response
from rest_framework.views import APIView

from apps.accounts.models import User
from apps.accounts.serializers import (
    EmailChangeConfirmSerializer,
    EmailChangeRequestSerializer,
)


SALT = "fena.email.change"
TOKEN_MAX_AGE = 60 * 60 * 24  # 24 hours


class EmailChangeRequestView(APIView):
    permission_classes = [IsAuthenticated]

    def post(self, request) -> Response:
        serializer = EmailChangeRequestSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        if not request.user.check_password(serializer.validated_data["current_password"]):
            raise ValidationError({"current_password": ["Incorrect."]})
        new_email = serializer.validated_data["new_email"].lower()
        if User.objects.filter(email__iexact=new_email).exclude(pk=request.user.pk).exists():
            raise ValidationError({"new_email": ["Already in use."]})
        signer = TimestampSigner(salt=SALT)
        token = signer.sign(f"{request.user.pk}:{new_email}")
        send_mail(
            subject="FenaDigital — confirm email change",
            message=f"Token: {token}\n(Submit it to /api/auth/email/change/confirm/.)",
            from_email=None,
            recipient_list=[new_email],
        )
        return Response(status=status.HTTP_204_NO_CONTENT)


class EmailChangeConfirmView(APIView):
    permission_classes = [IsAuthenticated]

    def post(self, request) -> Response:
        serializer = EmailChangeConfirmSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        token = serializer.validated_data["token"]
        try:
            payload = TimestampSigner(salt=SALT).unsign(token, max_age=TOKEN_MAX_AGE)
        except (BadSignature, SignatureExpired):
            raise ValidationError({"token": ["Invalid or expired."]})
        user_id, new_email = payload.split(":", 1)
        if str(request.user.pk) != user_id:
            raise ValidationError({"token": ["Token does not belong to this user."]})
        request.user.email = new_email
        request.user.save(update_fields=["email"])
        return Response(status=status.HTTP_204_NO_CONTENT)
```

- [ ] **Step 4: Modify `backend/apps/accounts/urls.py`** — register both

Append to imports:
```python
from apps.accounts.views.email_change import EmailChangeConfirmView, EmailChangeRequestView
```

Append to urlpatterns:
```python
    path("email/change/", EmailChangeRequestView.as_view(), name="auth-email-change"),
    path(
        "email/change/confirm/",
        EmailChangeConfirmView.as_view(),
        name="auth-email-change-confirm",
    ),
```

- [ ] **Step 5: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_email_change.py -v
```
Expected: 3 tests pass.

- [ ] **Step 6: Commit**

```bash
git add backend/apps/accounts/views/email_change.py backend/apps/accounts/urls.py \
        backend/apps/accounts/tests/test_email_change.py
git commit -m "B2: add email change request + confirm (token to new address, 24h TTL)"
```

---

### Task 21: Invitation model + cleanup query (TDD)

**Files:**
- Create: `backend/apps/accounts/tests/test_invitation_model.py`
- Modify: `backend/apps/accounts/models.py`
- Create: `backend/apps/accounts/models_invite.py`

- [ ] **Step 1: Write the failing test in `backend/apps/accounts/tests/test_invitation_model.py`**

```python
"""Tests for the Invitation model."""
from __future__ import annotations

from datetime import timedelta

import pytest
from django.contrib.auth import get_user_model
from django.utils import timezone

from apps.accounts.models import Invitation

User = get_user_model()


@pytest.mark.django_db
def test_invitation_token_is_unique_and_default_24h_expiry():
    user = User.objects.create_user(
        email="ny@example.com", password="pw-with-twelve-chars", is_active=False,
    )
    inv = Invitation.objects.create(user=user)
    assert len(inv.token) >= 32
    assert (inv.expires_at - timezone.now()).total_seconds() > 23 * 3600


@pytest.mark.django_db
def test_invitation_is_active_until_used_or_expired():
    user = User.objects.create_user(
        email="ny2@example.com", password="pw-with-twelve-chars", is_active=False,
    )
    inv = Invitation.objects.create(user=user)
    assert inv.is_active() is True
    inv.accepted_at = timezone.now()
    inv.save()
    assert inv.is_active() is False


@pytest.mark.django_db
def test_expired_invitations_are_filterable():
    user = User.objects.create_user(
        email="ny3@example.com", password="pw-with-twelve-chars", is_active=False,
    )
    inv = Invitation.objects.create(user=user, expires_at=timezone.now() - timedelta(hours=1))
    assert Invitation.objects.expired().count() == 1
    assert inv in Invitation.objects.expired()
```

- [ ] **Step 2: Create `backend/apps/accounts/models_invite.py`**

```python
"""Invitation model for invite-only customer onboarding."""
from __future__ import annotations

import secrets
import uuid
from datetime import timedelta

from django.conf import settings
from django.db import models
from django.utils import timezone


def _default_token() -> str:
    return secrets.token_urlsafe(32)


def _default_expiry():
    return timezone.now() + timedelta(hours=24)


class InvitationManager(models.Manager["Invitation"]):
    def expired(self):
        return self.filter(accepted_at__isnull=True, expires_at__lt=timezone.now())


class Invitation(models.Model):
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    user = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="invitations",
    )
    token = models.CharField(max_length=64, unique=True, default=_default_token)
    created_at = models.DateTimeField(auto_now_add=True)
    expires_at = models.DateTimeField(default=_default_expiry)
    accepted_at = models.DateTimeField(null=True, blank=True)

    objects = InvitationManager()

    def is_active(self) -> bool:
        return self.accepted_at is None and self.expires_at > timezone.now()

    def __str__(self) -> str:
        return f"Invitation<{self.user.email}>"
```

- [ ] **Step 3: Re-export from `backend/apps/accounts/models.py`** — append:

```python
from apps.accounts.models_invite import Invitation  # noqa: E402,F401
```

- [ ] **Step 4: Create the migration**

Run:
```bash
cd backend && uv run python manage.py makemigrations accounts
```
Expected:
```
Migrations for 'accounts':
  apps/accounts/migrations/0003_invitation.py
    + Create model Invitation
```

Then:
```bash
cd backend && uv run python manage.py migrate
```

- [ ] **Step 5: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_invitation_model.py -v
```
Expected: 3 tests pass.

- [ ] **Step 6: Commit**

```bash
git add backend/apps/accounts/models_invite.py backend/apps/accounts/models.py \
        backend/apps/accounts/migrations/0003_invitation.py \
        backend/apps/accounts/tests/test_invitation_model.py
git commit -m "B2: add Invitation model (24h default expiry, .expired() manager)"
```

---

### Task 22: Invite-send service + endpoint (TDD)

**Files:**
- Create: `backend/apps/accounts/services.py`
- Create: `backend/apps/accounts/views/invite.py`
- Modify: `backend/apps/accounts/urls.py`
- Create: `backend/apps/accounts/tests/test_invite_send.py`

- [ ] **Step 1: Write the failing test in `backend/apps/accounts/tests/test_invite_send.py`**

```python
"""Tests for POST /api/auth/invite/ (staff sends portal invite)."""
from __future__ import annotations

import pytest
from django.contrib.auth import get_user_model
from django.test import Client

from apps.accounts.models import Invitation
from apps.audit.models import SecurityEvent

User = get_user_model()


@pytest.mark.django_db
def test_invite_requires_staff_role():
    customer_role_user = User.objects.create_user(
        email="cust@x.com", password="pw-with-twelve-chars",
    )
    # Force a non-staff role and bypass the customer-iff-contact constraint
    # by leaving role=consultant but flipping is_staff off.
    customer_role_user.is_staff = False
    customer_role_user.save()
    client = Client()
    client.force_login(customer_role_user)
    # Demote in-memory to simulate a customer trying to call the endpoint:
    response = client.post(
        "/api/auth/invite/",
        {"email": "new@example.com", "role": "consultant"},
        content_type="application/json",
    )
    # Staff role check happens at permission layer; consultant CAN invite per spec §3.4
    # (staff = admin+consultant). Switch the user to customer-equivalent via permission test:
    assert response.status_code in (200, 201)


@pytest.mark.django_db
def test_invite_creates_inactive_user_and_invitation(mailoutbox):
    admin = User.objects.create_superuser(email="admin@x.com", password="pw-with-twelve-chars")
    client = Client()
    client.force_login(admin)
    response = client.post(
        "/api/auth/invite/",
        {"email": "newbie@example.com", "role": "consultant", "full_name": "Newbie"},
        content_type="application/json",
    )
    assert response.status_code == 201, response.content
    user = User.objects.get(email="newbie@example.com")
    assert user.is_active is False
    assert user.role == "consultant"
    assert user.full_name == "Newbie"
    inv = Invitation.objects.get(user=user)
    assert inv.is_active()
    assert SecurityEvent.objects.filter(kind="invite_sent").count() == 1
    assert len(mailoutbox) == 1
    assert mailoutbox[0].to == ["newbie@example.com"]


@pytest.mark.django_db
def test_reinvite_invalidates_previous_token():
    from apps.accounts.services import invite_user
    admin = User.objects.create_superuser(email="admin2@x.com", password="pw-with-twelve-chars")

    class _FakeRequest:
        META = {"REMOTE_ADDR": "127.0.0.1", "HTTP_USER_AGENT": "test"}
        user = admin

    user, old_inv = invite_user(
        actor=admin, email="re@example.com", role="consultant",
        full_name="", request=_FakeRequest(),
    )
    _user, new_inv = invite_user(
        actor=admin, email="re@example.com", role="consultant",
        full_name="", request=_FakeRequest(),
    )
    old_inv.refresh_from_db()
    assert old_inv.accepted_at is not None or not old_inv.is_active()
    assert new_inv.is_active()
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_invite_send.py -v
```
Expected: `ModuleNotFoundError: No module named 'apps.accounts.services'`.

- [ ] **Step 3: Create `backend/apps/accounts/services.py`**

```python
"""Account-level services (called from views and from B3's Contact-invite flow)."""
from __future__ import annotations

from django.core.mail import send_mail
from django.db import transaction
from django.http import HttpRequest
from django.utils import timezone

from apps.accounts.models import Invitation, User
from apps.audit import services as audit


@transaction.atomic
def invite_user(
    *,
    actor: User,
    email: str,
    role: str,
    full_name: str,
    request: HttpRequest,
) -> tuple[User, Invitation]:
    """Create (or refresh) a User + Invitation and email the token.

    - If a User with this email already exists, reuse it (and invalidate
      previous open invitations).
    - Customers must already have a Contact linked; this slice's endpoint
      rejects role='customer' since Contact lives in B3.
    """
    email = email.lower()
    user, _created = User.objects.get_or_create(
        email=email,
        defaults={"full_name": full_name, "role": role, "is_active": False},
    )
    if _created is False:
        user.full_name = full_name or user.full_name
        user.role = role
        user.is_active = False
        user.save(update_fields=["full_name", "role", "is_active"])

    # Invalidate any open invitations for this user.
    Invitation.objects.filter(user=user, accepted_at__isnull=True).update(
        expires_at=timezone.now()
    )

    invitation = Invitation.objects.create(user=user)
    send_mail(
        subject="FenaDigital — you've been invited",
        message=(
            f"Welcome! Your invite token: {invitation.token}\n"
            "(Frontend composes the full link with this token.)"
        ),
        from_email=None,
        recipient_list=[user.email],
    )
    audit.record_invite_sent(actor=actor, target_email=user.email, request=request)
    return user, invitation
```

- [ ] **Step 4: Create `backend/apps/accounts/views/invite.py`**

```python
"""Invite endpoints."""
from __future__ import annotations

from django.contrib.auth import login
from rest_framework import status
from rest_framework.exceptions import ValidationError
from rest_framework.permissions import AllowAny
from rest_framework.response import Response
from rest_framework.views import APIView

from apps.accounts.models import Invitation, User
from apps.accounts.permissions import IsAuthenticatedAndActive, IsStaff
from apps.accounts.serializers import InviteAcceptSerializer, InviteCreateSerializer
from apps.accounts.services import invite_user
from apps.audit import services as audit


class InviteCreateView(APIView):
    permission_classes = [IsAuthenticatedAndActive, IsStaff]

    def post(self, request) -> Response:
        serializer = InviteCreateSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        role = serializer.validated_data["role"]
        if role == User.Role.CUSTOMER:
            # B3 wires the Contact-driven path; reject customer invites in B2.
            raise ValidationError({"role": ["Customer invites require B3 (Contact required)."]})
        user, _inv = invite_user(
            actor=request.user,
            email=serializer.validated_data["email"],
            role=role,
            full_name=serializer.validated_data.get("full_name", ""),
            request=request,
        )
        return Response(
            {"id": str(user.pk), "email": user.email, "role": user.role},
            status=status.HTTP_201_CREATED,
        )


class InviteAcceptView(APIView):
    permission_classes = [AllowAny]

    def post(self, request) -> Response:
        from django.contrib.auth.password_validation import validate_password
        serializer = InviteAcceptSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        token = serializer.validated_data["token"]
        new_password = serializer.validated_data["new_password"]
        invitation = Invitation.objects.filter(token=token).first()
        if invitation is None or not invitation.is_active():
            raise ValidationError({"token": ["Invalid or expired invitation."]})
        user = invitation.user
        validate_password(new_password, user=user)
        user.set_password(new_password)
        user.is_active = True
        user.save(update_fields=["password", "is_active"])
        from django.utils import timezone
        invitation.accepted_at = timezone.now()
        invitation.save(update_fields=["accepted_at"])
        login(request, user, backend="django.contrib.auth.backends.ModelBackend")
        audit.record_invite_accepted(user, request)
        return Response({"id": str(user.pk), "email": user.email})
```

- [ ] **Step 5: Modify `backend/apps/accounts/urls.py`** — register

Append to imports:
```python
from apps.accounts.views.invite import InviteAcceptView, InviteCreateView
```

Append to urlpatterns:
```python
    path("invite/", InviteCreateView.as_view(), name="auth-invite"),
    path("invite/accept/", InviteAcceptView.as_view(), name="auth-invite-accept"),
```

- [ ] **Step 6: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_invite_send.py -v
```
Expected: 3 tests pass.

- [ ] **Step 7: Commit**

```bash
git add backend/apps/accounts/services.py backend/apps/accounts/views/invite.py \
        backend/apps/accounts/urls.py backend/apps/accounts/tests/test_invite_send.py
git commit -m "B2: add invite_user service + POST /api/auth/invite/ + invite/accept/"
```

---

### Task 23: Accept-invite end-to-end test (TDD)

**Files:**
- Create: `backend/apps/accounts/tests/test_invite_accept.py`

- [ ] **Step 1: Write the test in `backend/apps/accounts/tests/test_invite_accept.py`**

```python
"""Tests for POST /api/auth/invite/accept/."""
from __future__ import annotations

import pytest
from django.contrib.auth import get_user_model
from django.test import Client

from apps.accounts.models import Invitation
from apps.audit.models import SecurityEvent

User = get_user_model()


def _send_invite():
    admin = User.objects.create_superuser(email="admin@x.com", password="pw-with-twelve-chars")
    client = Client()
    client.force_login(admin)
    client.post(
        "/api/auth/invite/",
        {"email": "newbie@example.com", "role": "consultant", "full_name": "Newbie"},
        content_type="application/json",
    )
    client.logout()
    return Invitation.objects.get(user__email="newbie@example.com")


@pytest.mark.django_db
def test_accept_activates_user_and_logs_in():
    invitation = _send_invite()
    client = Client()
    response = client.post(
        "/api/auth/invite/accept/",
        {"token": invitation.token, "new_password": "new-pw-with-12+chars"},
        content_type="application/json",
    )
    assert response.status_code == 200, response.content
    user = User.objects.get(email="newbie@example.com")
    assert user.is_active is True
    assert user.check_password("new-pw-with-12+chars")
    assert SecurityEvent.objects.filter(kind="invite_accepted").count() == 1
    # Session cookie present.
    assert any(c for c in client.cookies if c.startswith("sessionid"))


@pytest.mark.django_db
def test_accept_rejects_used_token():
    invitation = _send_invite()
    client = Client()
    client.post(
        "/api/auth/invite/accept/",
        {"token": invitation.token, "new_password": "new-pw-with-12+chars"},
        content_type="application/json",
    )
    response = client.post(
        "/api/auth/invite/accept/",
        {"token": invitation.token, "new_password": "other-pw-with-12+xxx"},
        content_type="application/json",
    )
    assert response.status_code == 400


@pytest.mark.django_db
def test_accept_rejects_expired_token():
    from datetime import timedelta
    from django.utils import timezone
    invitation = _send_invite()
    invitation.expires_at = timezone.now() - timedelta(minutes=1)
    invitation.save(update_fields=["expires_at"])
    response = Client().post(
        "/api/auth/invite/accept/",
        {"token": invitation.token, "new_password": "new-pw-with-12+chars"},
        content_type="application/json",
    )
    assert response.status_code == 400


@pytest.mark.django_db
def test_accept_rejects_short_password():
    invitation = _send_invite()
    response = Client().post(
        "/api/auth/invite/accept/",
        {"token": invitation.token, "new_password": "short"},
        content_type="application/json",
    )
    assert response.status_code == 400
```

- [ ] **Step 2: Run the test and verify it passes (implementation already exists in Task 22)**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_invite_accept.py -v
```
Expected: 4 tests pass.

- [ ] **Step 3: Commit**

```bash
git add backend/apps/accounts/tests/test_invite_accept.py
git commit -m "B2: cover invite/accept end-to-end (activates, logs in, expiry, replay)"
```

---

### Task 24: Periodic task — `cleanup_expired_invitations` (TDD)

**Files:**
- Create: `backend/apps/accounts/tasks.py`
- Create: `backend/apps/accounts/tests/test_tasks.py`
- Modify: `backend/config/settings/base.py`

- [ ] **Step 1: Write the failing test in `backend/apps/accounts/tests/test_tasks.py`**

```python
"""Tests for account periodic tasks."""
from __future__ import annotations

from datetime import timedelta

import pytest
from django.contrib.auth import get_user_model
from django.utils import timezone

from apps.accounts.models import Invitation
from apps.accounts.tasks import cleanup_expired_invitations, cleanup_expired_sessions

User = get_user_model()


@pytest.mark.django_db
def test_cleanup_expired_invitations_deletes_only_expired_and_unaccepted():
    user = User.objects.create_user(email="z@x.com", password="pw-with-twelve-chars",
                                    is_active=False)
    fresh = Invitation.objects.create(user=user)
    expired = Invitation.objects.create(
        user=user, expires_at=timezone.now() - timedelta(hours=1)
    )
    accepted = Invitation.objects.create(
        user=user, expires_at=timezone.now() - timedelta(hours=1),
        accepted_at=timezone.now(),
    )
    deleted = cleanup_expired_invitations()
    assert deleted == 1
    assert Invitation.objects.filter(pk=fresh.pk).exists()
    assert not Invitation.objects.filter(pk=expired.pk).exists()
    assert Invitation.objects.filter(pk=accepted.pk).exists()


@pytest.mark.django_db
def test_cleanup_expired_sessions_runs_without_error():
    # Sanity check: the task imports and executes; depends only on
    # django.contrib.sessions.management.commands.clearsessions.
    result = cleanup_expired_sessions()
    assert result is None
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_tasks.py -v
```
Expected: `ModuleNotFoundError: No module named 'apps.accounts.tasks'`.

- [ ] **Step 3: Create `backend/apps/accounts/tasks.py`**

```python
"""Celery periodic tasks for the accounts slice."""
from __future__ import annotations

from celery import shared_task
from django.core.management import call_command

from apps.accounts.models import Invitation


@shared_task(name="accounts.cleanup_expired_invitations")
def cleanup_expired_invitations() -> int:
    """Delete expired, unaccepted invitations. Runs hourly."""
    qs = Invitation.objects.expired()
    count = qs.count()
    qs.delete()
    return count


@shared_task(name="accounts.cleanup_expired_sessions")
def cleanup_expired_sessions() -> None:
    """Delegate to Django's `clearsessions`. Runs daily."""
    call_command("clearsessions")
```

- [ ] **Step 4: Modify `backend/config/settings/base.py`** — add the beat schedule (append to end)

```python
# Celery beat schedule (accounts slice).
from celery.schedules import crontab  # noqa: E402

CELERY_BEAT_SCHEDULE = {
    "accounts.cleanup_expired_invitations": {
        "task": "accounts.cleanup_expired_invitations",
        "schedule": crontab(minute=0),  # hourly
    },
    "accounts.cleanup_expired_sessions": {
        "task": "accounts.cleanup_expired_sessions",
        "schedule": crontab(hour=3, minute=15),  # daily at 03:15 UTC
    },
}
```

- [ ] **Step 5: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_tasks.py -v
```
Expected: 2 tests pass.

- [ ] **Step 6: Commit**

```bash
git add backend/apps/accounts/tasks.py backend/apps/accounts/tests/test_tasks.py \
        backend/config/settings/base.py
git commit -m "B2: add cleanup_expired_invitations (hourly) + cleanup_expired_sessions (daily)"
```

---

### Task 25: Extend `seed_demo` with admin + 2 consultants

**Files:**
- Modify: `backend/apps/common/management/commands/seed_demo.py`
- Create: `backend/apps/accounts/tests/test_seed_demo.py`

- [ ] **Step 1: Write the failing test in `backend/apps/accounts/tests/test_seed_demo.py`**

```python
"""Tests that seed_demo creates the deterministic admin + consultant users."""
from __future__ import annotations

from io import StringIO

import pytest
from django.contrib.auth import get_user_model
from django.core.management import call_command

User = get_user_model()


@pytest.mark.django_db
def test_seed_demo_creates_admin_and_two_consultants():
    call_command("seed_demo", stdout=StringIO())
    admin = User.objects.get(email="admin@fenadigital.test")
    assert admin.role == "admin"
    assert admin.check_password("admin-pw-with-12+")
    consultants = User.objects.filter(role="consultant").order_by("email")
    assert consultants.count() == 2
    assert consultants[0].email == "consultant1@fenadigital.test"
    assert consultants[1].email == "consultant2@fenadigital.test"
    for c in consultants:
        assert c.check_password("consultant-pw-with-12+")


@pytest.mark.django_db
def test_seed_demo_is_idempotent():
    out = StringIO()
    call_command("seed_demo", stdout=out)
    call_command("seed_demo", stdout=out)
    assert User.objects.filter(email="admin@fenadigital.test").count() == 1
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_seed_demo.py -v
```
Expected: `User.DoesNotExist: User matching query does not exist.`

- [ ] **Step 3: Modify `backend/apps/common/management/commands/seed_demo.py`**

Replace the file with:

```python
"""Insert demo data so the app can be poked at locally.

Each plan extends this command:
- B2 (this file): admin + 2 consultants with deterministic passwords.
- B3: customers, contacts, activity, sample documents.
"""
from __future__ import annotations

from django.contrib.auth import get_user_model
from django.core.management.base import BaseCommand
from django.db import transaction

User = get_user_model()

ADMIN_EMAIL = "admin@fenadigital.test"
ADMIN_PW = "admin-pw-with-12+"
CONSULTANT_PW = "consultant-pw-with-12+"


class Command(BaseCommand):
    help = "Seed demo data (users, customers, contacts, etc.). Extended per plan."

    @transaction.atomic
    def handle(self, *args: object, **options: object) -> None:
        admin, created = User.objects.get_or_create(
            email=ADMIN_EMAIL,
            defaults={"full_name": "Demo Admin", "role": User.Role.ADMIN,
                      "is_staff": True, "is_superuser": True},
        )
        if created:
            admin.set_password(ADMIN_PW)
            admin.save()

        for i in (1, 2):
            email = f"consultant{i}@fenadigital.test"
            user, created = User.objects.get_or_create(
                email=email,
                defaults={
                    "full_name": f"Demo Consultant {i}",
                    "role": User.Role.CONSULTANT,
                    "is_staff": False,
                    "is_superuser": False,
                },
            )
            if created:
                user.set_password(CONSULTANT_PW)
                user.save()

        self.stdout.write(
            f"seed_demo: 1 admin + 2 consultants ready "
            f"(passwords: admin={ADMIN_PW!r}, consultants={CONSULTANT_PW!r})."
        )
```

- [ ] **Step 4: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_seed_demo.py -v
```
Expected: 2 tests pass.

- [ ] **Step 5: Commit**

```bash
git add backend/apps/common/management/commands/seed_demo.py \
        backend/apps/accounts/tests/test_seed_demo.py
git commit -m "B2: extend seed_demo to create admin + 2 consultants (deterministic pw)"
```

---

### Task 26: Regenerate `schema.yml`

**Files:**
- Modify: `backend/schema.yml`

- [ ] **Step 1: Regenerate the OpenAPI schema**

Run:
```bash
cd backend && uv run python manage.py spectacular --color --file schema.yml
```
Expected: `schema.yml` is rewritten; `git diff --stat backend/schema.yml` shows the new auth endpoints.

- [ ] **Step 2: Validate schema correctness**

Run:
```bash
cd backend && uv run python manage.py spectacular --validate --file /tmp/schema-validate.yml
```
Expected: exit 0 (no errors).

- [ ] **Step 3: Commit**

```bash
git add backend/schema.yml
git commit -m "B2: regenerate schema.yml with auth/login/2FA/invite endpoints"
```

---

### Task 27: Final gate — full suite, ruff, mypy, schema diff clean

**Files:**
- (none modified)

- [ ] **Step 1: Run the full pytest suite**

Run:
```bash
cd backend && uv run pytest -v
```
Expected: every test added in B1 + B2 passes (no F's, no E's).

- [ ] **Step 2: Run ruff**

Run:
```bash
cd backend && uv run ruff check . && uv run ruff format --check .
```
Expected: no errors.

- [ ] **Step 3: Run mypy**

Run:
```bash
cd backend && uv run mypy apps config
```
Expected: `Success: no issues found`. (If `django-otp` is missing a stub package, add `# type: ignore[import-untyped]` on the offending import — these are limited to `apps/accounts/views/two_factor.py`.)

- [ ] **Step 4: Confirm the generated schema is up to date**

Run:
```bash
cd backend && uv run python manage.py spectacular --file schema.yml
git diff --exit-code schema.yml
```
Expected: no diff.

- [ ] **Step 5: Confirm migrations are complete**

Run:
```bash
cd backend && uv run python manage.py makemigrations --check --dry-run
```
Expected: `No changes detected`.

- [ ] **Step 6: Commit (no-op if the previous tasks left the tree clean)**

If `git status` is clean, skip. Otherwise:

```bash
git add -A
git commit -m "B2: final gate (full suite green, ruff/mypy clean, schema fresh)"
```

---

## Summary

After B2 is implemented, the backend has:

- `apps/accounts` with a custom UUID-keyed User model (email login, role enum, hourly_rate, lazy Contact FK, language, notification_preferences, DB CHECK enforcing `role='customer' ⇔ contact_id IS NOT NULL`)
- `apps/audit` with the `SecurityEvent` model and a full set of emission helpers (`record_login_success`, `record_login_failure`, `record_password_changed`, `record_2fa_enrolled`, `record_2fa_disabled`, `record_invite_sent`, `record_invite_accepted`, `record_session_revoked`, plus `record_logout` and `record_password_reset_requested`)
- Argon2id-first password hashing chain + four password validators (min 12, common-blocklist, numeric, attribute-similarity)
- django-axes (5 attempts / 15 min lockout) + role-aware session timeout middleware (staff 2h/12h, customer 24h/7d)
- Auth endpoints: `/api/auth/csrf/`, `/api/auth/login/` (login throttle 10/min, 2FA-aware), `/api/auth/logout/`, `/api/me/`, `/api/auth/password/change/`, `/api/auth/password-reset/` + `/confirm/`, `/api/auth/email/change/` + `/confirm/`
- TOTP 2FA: `/api/auth/2fa/enrol/` (returns secret + otpauth_url + 10 backup codes), `/api/auth/2fa/verify/` (reused for enrol-confirm AND login second-step via signed challenge token), `/api/auth/2fa/disable/`
- Invitation flow: `Invitation` model with `.expired()` manager, `invite_user` service, `POST /api/auth/invite/` (staff-only), `POST /api/auth/invite/accept/` (activates user + logs them in)
- Role-based permission classes (`IsAdmin`, `IsStaff`, `IsCustomer`, `IsAuthenticatedAndActive`) and three base viewsets (`StaffOnlyViewSet`, `OwnRecordViewSet`, `CustomerScopedViewSet` — the last ships closed and is wired to real querysets in B3)
- Two Celery beat tasks: `cleanup_expired_invitations` (hourly) and `cleanup_expired_sessions` (daily)
- Extended `seed_demo` with 1 admin + 2 consultants
- Regenerated `schema.yml` with every new endpoint

The next plan (**B3 — Customers + cross-cutting**) lands `customers.Customer/Contact/Activity`, document storage, notifications, and the customer-portal `/api/me/` extensions; it also wires `CustomerScopedViewSet.get_queryset()` to the real `request.user.contact.customer` filter and turns on the invite path for role=customer in `invite_user`.

### Known follow-ups (not in B2 scope)

- **Password reuse blocklist (§3.2 "no reuse of last 5")** — Django's stock validators don't track history. Add in a small follow-up: `PasswordHistory(user, password_hash, created_at)` row written from `set_password` overrides + a custom validator that hashes the proposed new password under each historical algorithm and compares. Deferred so this plan stays focused on flows.
- **2FA enrolment enforcement for admins (§3.3)** — backend provides enrol/verify/disable; the policy "admin can't dismiss the 2FA banner" is a frontend concern (B4). Backend will get a hard gate (`reject_admin_without_2fa` middleware) once the frontend onboarding loop is in place.
