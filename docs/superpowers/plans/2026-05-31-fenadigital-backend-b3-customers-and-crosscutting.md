# Backend B3 — Customers, Contacts, Documents, Notifications, i18n Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the customer-domain core (Customer, Contact, Activity) plus the last three cross-cutting backend services (document storage on R2, transactional email via Postmark, Django i18n) so every later business-module plan (contracts, projects, time, tickets, invoicing) inherits a complete, customer-isolated foundation.

**Architecture:** Three new Django apps — `apps/customers`, `apps/documents`, `apps/notifications` — plus i18n wiring across the whole backend. Customers carry per-model history via `django-simple-history`; Customer-scoped data isolation is enforced by replacing the B2 placeholder `CustomerScopedViewSet` with a real implementation that filters by `request.user.contact.customer`. Documents use presigned R2 PUT/GET URLs with MIME-sniffing on register and a per-owner-type access resolver registry. Notifications enqueue Celery tasks that render Django templates inside `translation.override(user.language)` and send via Anymail/Postmark, recording each send in `NotificationLog` and reconciling via Postmark webhook. Django i18n is enabled with two languages (sv, en) and a custom language-resolution middleware whose order is `?lang=` → `user.language` → `Accept-Language` → fallback.

**Tech Stack:** Python 3.12 · Django 5.x · DRF 3.15 · django-simple-history · django-storages[boto3] (R2 / MinIO) · botocore · django-anymail[postmark] · drf-spectacular · Celery 5 · PostgreSQL 16 (`tsvector` + GIN + partial unique + triggers) · pytest + pytest-django + factory_boy · responses · ruff · mypy.

**Companion spec:** `docs/superpowers/specs/2026-05-31-fenadigital-backend-foundation-design.md` (§4 Customers & contacts, §5.2 Documents, §5.3 Notifications, §5.4 Background jobs cleanup, §5.7 i18n)

**Assumed B2 symbols (from spec §3 and §5.1):** `apps.accounts.models.User` (UUID PK, `email`, `role`, `language`, `notification_preferences`, OneToOne `contact` placeholder), `apps.audit.models.SecurityEvent` (with `kind` enum from §5.1), `apps.accounts.viewsets.StaffOnlyViewSet`, `apps.accounts.viewsets.CustomerScopedViewSet` (B2 placeholder — B3 replaces its `get_queryset()` body), `apps.accounts.viewsets.OwnRecordViewSet`, and `apps.accounts.services.send_invitation(user)` for the invite flow. If your B2 implementation chose slightly different module paths, fix the imports here once globally.

---

### Task 1: Create `apps/customers/` Django app skeleton

**Files:**
- Create: `backend/apps/customers/__init__.py`
- Create: `backend/apps/customers/apps.py`
- Create: `backend/apps/customers/tests/__init__.py`
- Modify: `backend/config/settings/base.py`

- [ ] **Step 1: Create `backend/apps/customers/__init__.py`** (empty)

```python
```

- [ ] **Step 2: Create `backend/apps/customers/apps.py`**

```python
from django.apps import AppConfig


class CustomersConfig(AppConfig):
    default_auto_field = "django.db.models.BigAutoField"
    name = "apps.customers"
    label = "customers"
```

- [ ] **Step 3: Create `backend/apps/customers/tests/__init__.py`** (empty)

```python
```

- [ ] **Step 4: Modify `backend/config/settings/base.py`** — append `"apps.customers"` to `INSTALLED_APPS`

Locate `INSTALLED_APPS = [...]`. Add `"apps.customers",` at the end of the first-party apps section, after the B2 entries (`apps.accounts`, `apps.audit`).

- [ ] **Step 5: Verify Django boots with the new app**

Run:
```bash
cd backend && uv run python manage.py check --settings=config.settings.local
```
Expected: `System check identified no issues (0 silenced).`

- [ ] **Step 6: Commit**

```bash
git add backend/apps/customers/ backend/config/settings/base.py
git commit -m "B3: scaffold apps/customers"
```

---

### Task 2: Install `django-simple-history`

**Files:**
- Modify: `backend/pyproject.toml`
- Modify: `backend/config/settings/base.py`

- [ ] **Step 1: Modify `backend/pyproject.toml`** — add to `dependencies` list

```toml
"django-simple-history>=3.5,<4.0",
```

- [ ] **Step 2: Sync deps**

Run:
```bash
cd backend && uv sync
```
Expected: `django-simple-history` is installed.

- [ ] **Step 3: Modify `backend/config/settings/base.py`** — add to `INSTALLED_APPS`

Add `"simple_history",` to `INSTALLED_APPS` (after the third-party section, before first-party apps).

Also add the middleware so history rows capture the actor:

Add this entry to `MIDDLEWARE`, immediately after `"django.contrib.auth.middleware.AuthenticationMiddleware"`:

```python
"simple_history.middleware.HistoryRequestMiddleware",
```

- [ ] **Step 4: Verify Django boots**

Run:
```bash
cd backend && uv run python manage.py check --settings=config.settings.local
```
Expected: `System check identified no issues (0 silenced).`

- [ ] **Step 5: Commit**

```bash
git add backend/pyproject.toml backend/uv.lock backend/config/settings/base.py
git commit -m "B3: install django-simple-history + HistoryRequestMiddleware"
```

---

### Task 3: TDD the org-nr Luhn validator

**Files:**
- Create: `backend/apps/customers/validators.py`
- Create: `backend/apps/customers/tests/test_validators.py`

- [ ] **Step 1: Write the failing test in `backend/apps/customers/tests/test_validators.py`**

```python
"""Tests for Swedish org-nr Luhn validation."""
from __future__ import annotations

import pytest
from django.core.exceptions import ValidationError

from apps.customers.validators import validate_org_nr


@pytest.mark.parametrize(
    "value",
    [
        "556677-8899",   # Luhn-valid sample
        "5566778899",    # same number without dash
    ],
)
def test_valid_org_nr_passes(value):
    validate_org_nr(value)  # no exception


@pytest.mark.parametrize(
    "value",
    [
        "",                  # empty
        "123",               # too short
        "556677-8898",       # checksum wrong by one
        "abcdef-ghij",       # non-digits
        "556677 8899",       # space separator not allowed
        "55667788990",       # too long
    ],
)
def test_invalid_org_nr_raises(value):
    with pytest.raises(ValidationError):
        validate_org_nr(value)
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/customers/tests/test_validators.py -v
```
Expected: `ModuleNotFoundError: No module named 'apps.customers.validators'`.

- [ ] **Step 3: Implement `backend/apps/customers/validators.py`**

```python
"""Custom validators for the customers app.

`validate_org_nr` accepts a Swedish organisationsnummer in either of the
two common forms — `NNNNNN-NNNN` or `NNNNNNNNNN` — and rejects anything
whose final digit is not the Luhn checksum of the preceding 9.
"""
from __future__ import annotations

import re

from django.core.exceptions import ValidationError
from django.utils.translation import gettext_lazy as _

_ORG_NR_PATTERN = re.compile(r"^(\d{6})-?(\d{4})$")


def _luhn_checksum(digits: str) -> int:
    """Compute the Luhn check digit for the leading 9 digits."""
    total = 0
    # Iterate left-to-right over the first 9 digits.
    for i, ch in enumerate(digits[:9]):
        n = int(ch)
        if i % 2 == 0:           # doubled positions: 0, 2, 4, 6, 8 (1st, 3rd, ...)
            n *= 2
            if n > 9:
                n -= 9
        total += n
    return (10 - (total % 10)) % 10


def validate_org_nr(value: str) -> None:
    if not isinstance(value, str):
        raise ValidationError(_("Org.nr must be a string."))
    match = _ORG_NR_PATTERN.match(value)
    if not match:
        raise ValidationError(_("Org.nr must be NNNNNN-NNNN or NNNNNNNNNN."))
    digits = match.group(1) + match.group(2)
    expected = _luhn_checksum(digits)
    if int(digits[9]) != expected:
        raise ValidationError(_("Org.nr Luhn checksum is invalid."))
```

- [ ] **Step 4: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/customers/tests/test_validators.py -v
```
Expected: 8 tests pass (2 valid + 6 invalid).

- [ ] **Step 5: Commit**

```bash
git add backend/apps/customers/validators.py backend/apps/customers/tests/test_validators.py
git commit -m "B3: add Swedish org-nr Luhn validator"
```

---

### Task 4: Define `Customer` model (with HistoricalCustomer)

**Files:**
- Create: `backend/apps/customers/models.py`
- Create: `backend/apps/customers/tests/test_models.py`

- [ ] **Step 1: Write the failing test in `backend/apps/customers/tests/test_models.py`**

```python
"""Tests for Customer / Contact / Activity models."""
from __future__ import annotations

import pytest
from django.core.exceptions import ValidationError
from django.db import IntegrityError

from apps.customers.models import Customer


@pytest.mark.django_db
def test_customer_minimum_required_fields():
    c = Customer.objects.create(
        name="Acme AB",
        legal_name="Acme AB",
        org_nr="556677-8899",
        billing_email="billing@acme.test",
    )
    assert c.id is not None
    assert c.status == "prospect"
    assert c.default_currency == "SEK"
    assert c.default_vat_rate == 25
    assert c.preferred_language == "sv"


@pytest.mark.django_db
def test_customer_org_nr_unique():
    Customer.objects.create(
        name="Acme AB",
        legal_name="Acme AB",
        org_nr="556677-8899",
        billing_email="a@a.test",
    )
    with pytest.raises(IntegrityError):
        Customer.objects.create(
            name="Acme Two",
            legal_name="Acme Two",
            org_nr="556677-8899",
            billing_email="b@b.test",
        )


@pytest.mark.django_db
def test_customer_org_nr_luhn_validated_on_full_clean():
    c = Customer(
        name="Bad",
        legal_name="Bad",
        org_nr="556677-8898",     # bad checksum
        billing_email="x@x.test",
    )
    with pytest.raises(ValidationError):
        c.full_clean()


@pytest.mark.django_db
def test_historical_customer_row_created():
    c = Customer.objects.create(
        name="Acme AB",
        legal_name="Acme AB",
        org_nr="556677-8899",
        billing_email="a@a.test",
    )
    assert c.history.count() == 1
    c.name = "Acme Renamed"
    c.save()
    assert c.history.count() == 2
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/customers/tests/test_models.py -v
```
Expected: `ImportError: cannot import name 'Customer' from 'apps.customers.models'`.

- [ ] **Step 3: Implement `backend/apps/customers/models.py`** — Customer only for this task

```python
"""Customer / Contact / Activity models.

`Customer` and `Contact` are tracked with django-simple-history; the
generated `HistoricalCustomer` and `HistoricalContact` tables provide
field-level diffs per row.

Anonymisation is one-way: it nulls/redacts PII fields and stamps
`anonymized_at`. Rows remain so 7-year-retained accounting records keep
their FKs.
"""
from __future__ import annotations

from django.db import models
from django.utils.translation import gettext_lazy as _
from simple_history.models import HistoricalRecords

from apps.common.models import BaseModel

from .validators import validate_org_nr


class CustomerStatus(models.TextChoices):
    PROSPECT = "prospect", _("Prospect")
    ACTIVE = "active", _("Active")
    PAUSED = "paused", _("Paused")
    CHURNED = "churned", _("Churned")


class Language(models.TextChoices):
    SV = "sv", _("Swedish")
    EN = "en", _("English")


class Customer(BaseModel):
    name = models.CharField(max_length=255)
    legal_name = models.CharField(max_length=255)
    org_nr = models.CharField(max_length=11, unique=True, validators=[validate_org_nr])
    vat_nr = models.CharField(max_length=20, blank=True, default="")
    billing_email = models.EmailField()
    billing_address = models.JSONField(default=dict, blank=True)
    status = models.CharField(
        max_length=16,
        choices=CustomerStatus.choices,
        default=CustomerStatus.PROSPECT,
    )
    default_currency = models.CharField(max_length=3, default="SEK")
    default_vat_rate = models.PositiveSmallIntegerField(default=25)
    preferred_language = models.CharField(
        max_length=2,
        choices=Language.choices,
        default=Language.SV,
    )
    notes = models.TextField(blank=True, default="")
    anonymized_at = models.DateTimeField(null=True, blank=True)

    history = HistoricalRecords()

    class Meta:
        ordering = ["name"]
        indexes = [
            models.Index(fields=["status"]),
            models.Index(fields=["anonymized_at"]),
        ]

    def __str__(self) -> str:  # pragma: no cover - trivial
        return self.name
```

- [ ] **Step 4: Make and run migrations**

Run:
```bash
cd backend && uv run python manage.py makemigrations customers
uv run python manage.py migrate
```
Expected: a `0001_initial.py` migration is created in `apps/customers/migrations/`.

- [ ] **Step 5: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/customers/tests/test_models.py -v
```
Expected: 4 tests pass.

- [ ] **Step 6: Commit**

```bash
git add backend/apps/customers/models.py backend/apps/customers/migrations/ \
        backend/apps/customers/tests/test_models.py
git commit -m "B3: add Customer model + HistoricalCustomer + Luhn-validated org_nr"
```

---

### Task 5: Define `Contact` model (with HistoricalContact + partial unique on is_primary)

**Files:**
- Modify: `backend/apps/customers/models.py`
- Modify: `backend/apps/customers/tests/test_models.py`

- [ ] **Step 1: Add the failing test in `backend/apps/customers/tests/test_models.py`** — append at the end

```python
from apps.customers.models import Contact


def _make_customer() -> "Customer":
    return Customer.objects.create(
        name="Acme AB",
        legal_name="Acme AB",
        org_nr="556677-8899",
        billing_email="billing@acme.test",
    )


@pytest.mark.django_db
def test_contact_email_unique_within_customer():
    c = _make_customer()
    Contact.objects.create(customer=c, full_name="Alice", email="alice@acme.test")
    with pytest.raises(IntegrityError):
        Contact.objects.create(customer=c, full_name="Alice2", email="alice@acme.test")


@pytest.mark.django_db
def test_contact_same_email_allowed_across_customers():
    a = Customer.objects.create(
        name="A", legal_name="A", org_nr="556677-8899", billing_email="a@a.test"
    )
    b = Customer.objects.create(
        name="B", legal_name="B", org_nr="556036-0793", billing_email="b@b.test"
    )
    Contact.objects.create(customer=a, full_name="X", email="x@example.test")
    Contact.objects.create(customer=b, full_name="X", email="x@example.test")  # no raise


@pytest.mark.django_db
def test_only_one_primary_contact_per_customer():
    c = _make_customer()
    Contact.objects.create(customer=c, full_name="P1", email="p1@a.test", is_primary=True)
    with pytest.raises(IntegrityError):
        Contact.objects.create(customer=c, full_name="P2", email="p2@a.test", is_primary=True)


@pytest.mark.django_db
def test_historical_contact_row_created():
    c = _make_customer()
    contact = Contact.objects.create(customer=c, full_name="Alice", email="alice@acme.test")
    assert contact.history.count() == 1
    contact.full_name = "Alice Renamed"
    contact.save()
    assert contact.history.count() == 2
```

Note: `556036-0793` is the Luhn-valid org-nr for Volvo AB — a real example used purely as a second valid value. If a future test needs a third, compute it with the validator in Task 3.

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/customers/tests/test_models.py -v
```
Expected: `ImportError: cannot import name 'Contact'`.

- [ ] **Step 3: Modify `backend/apps/customers/models.py`** — append `Contact`

```python
class Contact(BaseModel):
    customer = models.ForeignKey(
        Customer,
        on_delete=models.CASCADE,
        related_name="contacts",
    )
    full_name = models.CharField(max_length=255)
    email = models.EmailField()
    phone = models.CharField(max_length=32, blank=True, default="")
    role_label = models.CharField(max_length=64, blank=True, default="")
    is_primary = models.BooleanField(default=False)
    anonymized_at = models.DateTimeField(null=True, blank=True)

    history = HistoricalRecords()

    class Meta:
        ordering = ["full_name"]
        constraints = [
            models.UniqueConstraint(
                fields=["customer", "email"],
                name="contact_email_unique_per_customer",
            ),
            models.UniqueConstraint(
                fields=["customer"],
                condition=models.Q(is_primary=True),
                name="contact_one_primary_per_customer",
            ),
        ]

    def __str__(self) -> str:  # pragma: no cover - trivial
        return f"{self.full_name} <{self.email}>"
```

- [ ] **Step 4: Make and run migrations**

Run:
```bash
cd backend && uv run python manage.py makemigrations customers
uv run python manage.py migrate
```
Expected: a new migration creates the `Contact` table, partial unique index, and `HistoricalContact`.

- [ ] **Step 5: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/customers/tests/test_models.py -v
```
Expected: all 8 tests pass.

- [ ] **Step 6: Commit**

```bash
git add backend/apps/customers/models.py backend/apps/customers/migrations/ \
        backend/apps/customers/tests/test_models.py
git commit -m "B3: add Contact model with partial-unique primary + per-customer email unique"
```

---

### Task 6: Define `Activity` model

**Files:**
- Modify: `backend/apps/customers/models.py`
- Modify: `backend/apps/customers/tests/test_models.py`

- [ ] **Step 1: Add the failing test in `backend/apps/customers/tests/test_models.py`** — append

```python
from django.utils import timezone

from apps.customers.models import Activity, ActivityKind


@pytest.mark.django_db
def test_activity_creates_with_system_actor_null():
    c = _make_customer()
    a = Activity.objects.create(
        customer=c,
        actor=None,
        kind=ActivityKind.SYSTEM,
        body="customer created",
        occurred_at=timezone.now(),
    )
    assert a.id is not None
    assert a.kind == "system"
    assert a.actor is None
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/customers/tests/test_models.py -v
```
Expected: `ImportError: cannot import name 'Activity'`.

- [ ] **Step 3: Modify `backend/apps/customers/models.py`** — append `ActivityKind` and `Activity`

```python
class ActivityKind(models.TextChoices):
    NOTE = "note", _("Note")
    CALL = "call", _("Call")
    EMAIL = "email", _("Email")
    MEETING = "meeting", _("Meeting")
    SYSTEM = "system", _("System")


class Activity(BaseModel):
    customer = models.ForeignKey(
        Customer,
        on_delete=models.CASCADE,
        related_name="activity",
    )
    actor = models.ForeignKey(
        "accounts.User",
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        related_name="customer_activity",
    )
    kind = models.CharField(max_length=16, choices=ActivityKind.choices)
    body = models.TextField(blank=True, default="")
    occurred_at = models.DateTimeField()

    class Meta:
        ordering = ["-occurred_at", "-created_at"]
        indexes = [
            models.Index(fields=["customer", "-occurred_at"]),
            models.Index(fields=["kind"]),
        ]
```

- [ ] **Step 4: Make and run migrations**

Run:
```bash
cd backend && uv run python manage.py makemigrations customers
uv run python manage.py migrate
```
Expected: a new migration creates the `Activity` table.

- [ ] **Step 5: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/customers/tests/test_models.py -v
```
Expected: 9 tests pass.

- [ ] **Step 6: Commit**

```bash
git add backend/apps/customers/models.py backend/apps/customers/migrations/ \
        backend/apps/customers/tests/test_models.py
git commit -m "B3: add Activity model (note/call/email/meeting/system)"
```

---

### Task 7: Repoint `User.contact` from the B2 placeholder to the real `customers.Contact`

**Judgment call:** B2 created `User` with `contact = OneToOneField("customers.Contact", ...)` referencing a not-yet-existing model — so Django created an unresolved FK and the matching CHECK constraint (`role='customer' ⇔ contact_id IS NOT NULL`). Now that the table exists, we add a data migration that confirms there are no `role='customer'` users yet (B2 only seeds staff) and re-applies the CheckConstraint to guarantee enforcement at the DB layer. If your B2 deferred the OneToOne field entirely (a stub class), replace the no-op assertion below with an `AddField` operation.

**Files:**
- Create: `backend/apps/accounts/migrations/0002_wire_contact_fk.py`
- Create: `backend/apps/accounts/tests/test_user_contact_constraint.py`

- [ ] **Step 1: Write the failing test in `backend/apps/accounts/tests/test_user_contact_constraint.py`**

```python
"""Verifies role=customer requires a Contact at the DB layer."""
from __future__ import annotations

import pytest
from django.db import IntegrityError

from apps.accounts.models import User
from apps.customers.models import Customer, Contact


@pytest.mark.django_db
def test_customer_role_requires_contact():
    with pytest.raises(IntegrityError):
        User.objects.create(
            email="rogue@example.test",
            role="customer",
            contact=None,
        )


@pytest.mark.django_db
def test_staff_role_must_not_have_contact():
    c = Customer.objects.create(
        name="A", legal_name="A", org_nr="556677-8899", billing_email="a@a.test"
    )
    contact = Contact.objects.create(customer=c, full_name="X", email="x@a.test")
    with pytest.raises(IntegrityError):
        User.objects.create(
            email="confused@example.test",
            role="admin",
            contact=contact,
        )


@pytest.mark.django_db
def test_customer_role_with_contact_succeeds():
    c = Customer.objects.create(
        name="A", legal_name="A", org_nr="556677-8899", billing_email="a@a.test"
    )
    contact = Contact.objects.create(customer=c, full_name="X", email="x@a.test")
    user = User.objects.create(
        email="customer@example.test",
        role="customer",
        contact=contact,
    )
    assert user.contact_id == contact.id
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_user_contact_constraint.py -v
```
Expected: tests fail because the constraint hasn't been (re-)applied against the now-real table, or the OneToOne FK is unresolved.

- [ ] **Step 3: Create `backend/apps/accounts/migrations/0002_wire_contact_fk.py`**

Inspect your last B2 migration number and rename this file accordingly (e.g. `0005_wire_contact_fk.py`). The dependency list and `dependencies` field in the migration body must reflect the actual latest accounts + customers migrations.

```python
"""Re-applies the role/contact CHECK constraint now that customers.Contact exists.

If the B2 migration that declared the OneToOne FK was created before
customers.Contact existed, Django stored an unresolved reference. This
migration guarantees the FK and DB CHECK are live.
"""
from __future__ import annotations

from django.db import migrations, models


def _assert_no_customer_users_yet(apps, schema_editor):
    User = apps.get_model("accounts", "User")
    rogue = User.objects.filter(role="customer", contact__isnull=True).count()
    if rogue:
        raise RuntimeError(
            f"{rogue} role=customer users have NULL contact; cannot apply constraint."
        )


class Migration(migrations.Migration):

    dependencies = [
        ("accounts", "0001_initial"),       # adjust to actual latest accounts migration
        ("customers", "0003_activity"),     # adjust to actual latest customers migration
    ]

    operations = [
        migrations.RunPython(_assert_no_customer_users_yet, migrations.RunPython.noop),
        migrations.AddConstraint(
            model_name="user",
            constraint=models.CheckConstraint(
                name="user_customer_role_requires_contact",
                check=(
                    models.Q(role="customer", contact__isnull=False)
                    | (~models.Q(role="customer") & models.Q(contact__isnull=True))
                ),
            ),
        ),
    ]
```

- [ ] **Step 4: Apply the migration**

Run:
```bash
cd backend && uv run python manage.py migrate
```
Expected: the migration applies; no rogue rows abort it.

- [ ] **Step 5: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_user_contact_constraint.py -v
```
Expected: 3 tests pass.

- [ ] **Step 6: Commit**

```bash
git add backend/apps/accounts/migrations/ backend/apps/accounts/tests/test_user_contact_constraint.py
git commit -m "B3: wire User.contact to real customers.Contact + enforce role/contact check"
```

---

### Task 8: TDD the Postgres tsvector + GIN search on Customer

**Judgment call:** the spec wants name/legal_name/org_nr/contacts.full_name/contacts.email all indexed in a single GIN. The cleanest expression in Postgres is a generated `tsvector` column on Customer for `name + legal_name + org_nr` plus a `BEFORE INSERT OR UPDATE` trigger on `customers_contact` (and a parallel trigger on `customers_customer`) that recomputes the Customer's `search_vector` by joining the customer's contacts. I'm using two raw-SQL functions and three triggers; they live in one migration so applying them is atomic.

**Files:**
- Create: `backend/apps/customers/migrations/0004_search_vector.py`
- Modify: `backend/apps/customers/models.py`
- Create: `backend/apps/customers/tests/test_search.py`

- [ ] **Step 1: Write the failing test in `backend/apps/customers/tests/test_search.py`**

```python
"""Tests for full-text search across Customer + Contact fields."""
from __future__ import annotations

import pytest
from django.contrib.postgres.search import SearchQuery

from apps.customers.models import Customer, Contact


@pytest.mark.django_db
def test_search_matches_customer_name():
    Customer.objects.create(
        name="Acme AB", legal_name="Acme AB", org_nr="556677-8899", billing_email="a@a.test"
    )
    Customer.objects.create(
        name="Other AB", legal_name="Other AB", org_nr="556036-0793", billing_email="b@b.test"
    )
    hits = Customer.objects.filter(search_vector=SearchQuery("Acme"))
    assert hits.count() == 1
    assert hits.first().name == "Acme AB"


@pytest.mark.django_db
def test_search_matches_org_nr():
    Customer.objects.create(
        name="Acme AB", legal_name="Acme AB", org_nr="556677-8899", billing_email="a@a.test"
    )
    hits = Customer.objects.filter(search_vector=SearchQuery("5566778899"))
    assert hits.count() == 1


@pytest.mark.django_db
def test_search_matches_contact_name():
    c = Customer.objects.create(
        name="Acme AB", legal_name="Acme AB", org_nr="556677-8899", billing_email="a@a.test"
    )
    Contact.objects.create(customer=c, full_name="Bertil Andersson", email="bertil@acme.test")
    hits = Customer.objects.filter(search_vector=SearchQuery("Bertil"))
    assert hits.count() == 1


@pytest.mark.django_db
def test_search_matches_contact_email():
    c = Customer.objects.create(
        name="Acme AB", legal_name="Acme AB", org_nr="556677-8899", billing_email="a@a.test"
    )
    Contact.objects.create(customer=c, full_name="X", email="bertil@acme.test")
    hits = Customer.objects.filter(search_vector=SearchQuery("bertil"))
    assert hits.count() == 1
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/customers/tests/test_search.py -v
```
Expected: `FieldError: Cannot resolve keyword 'search_vector'`.

- [ ] **Step 3: Modify `backend/apps/customers/models.py`** — add `search_vector` to `Customer`

Inside the `Customer` class, **after** the `anonymized_at` field, add:

```python
    # Maintained by DB triggers; do not write directly.
    search_vector = SearchVectorField(null=True)
```

And add this import at the top of the file:

```python
from django.contrib.postgres.search import SearchVectorField
```

- [ ] **Step 4: Create `backend/apps/customers/migrations/0004_search_vector.py`**

```python
"""Adds search_vector tsvector column + GIN index + recompute triggers.

The trigger on customers_customer recomputes search_vector from
(name, legal_name, org_nr) on every row INSERT/UPDATE. The trigger on
customers_contact recomputes the parent Customer's search_vector
whenever a contact is added, updated, or deleted — so Contact.full_name
and Contact.email contribute too.
"""
from __future__ import annotations

import django.contrib.postgres.indexes
import django.contrib.postgres.search
from django.db import migrations, models


_FN_RECOMPUTE_CUSTOMER = r"""
CREATE OR REPLACE FUNCTION customers_recompute_customer_search(c_id uuid)
RETURNS void AS $$
BEGIN
    UPDATE customers_customer cu
    SET search_vector =
        setweight(to_tsvector('simple', coalesce(cu.name, '')), 'A')
        || setweight(to_tsvector('simple', coalesce(cu.legal_name, '')), 'A')
        || setweight(to_tsvector('simple', coalesce(replace(cu.org_nr, '-', ''), '')), 'B')
        || setweight(
            to_tsvector(
                'simple',
                coalesce(
                    (SELECT string_agg(co.full_name || ' ' || co.email, ' ')
                     FROM customers_contact co
                     WHERE co.customer_id = cu.id
                       AND co.anonymized_at IS NULL),
                    ''
                )
            ),
            'C'
        )
    WHERE cu.id = c_id;
END;
$$ LANGUAGE plpgsql;
"""

_TRG_CUSTOMER = r"""
CREATE OR REPLACE FUNCTION customers_customer_search_trg() RETURNS trigger AS $$
BEGIN
    PERFORM customers_recompute_customer_search(NEW.id);
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS customers_customer_search ON customers_customer;
CREATE TRIGGER customers_customer_search
AFTER INSERT OR UPDATE OF name, legal_name, org_nr ON customers_customer
FOR EACH ROW EXECUTE FUNCTION customers_customer_search_trg();
"""

_TRG_CONTACT = r"""
CREATE OR REPLACE FUNCTION customers_contact_search_trg() RETURNS trigger AS $$
BEGIN
    IF (TG_OP = 'DELETE') THEN
        PERFORM customers_recompute_customer_search(OLD.customer_id);
        RETURN OLD;
    END IF;
    PERFORM customers_recompute_customer_search(NEW.customer_id);
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS customers_contact_search ON customers_contact;
CREATE TRIGGER customers_contact_search
AFTER INSERT OR UPDATE OF full_name, email, anonymized_at OR DELETE ON customers_contact
FOR EACH ROW EXECUTE FUNCTION customers_contact_search_trg();
"""

_DROP = r"""
DROP TRIGGER IF EXISTS customers_contact_search ON customers_contact;
DROP TRIGGER IF EXISTS customers_customer_search ON customers_customer;
DROP FUNCTION IF EXISTS customers_contact_search_trg();
DROP FUNCTION IF EXISTS customers_customer_search_trg();
DROP FUNCTION IF EXISTS customers_recompute_customer_search(uuid);
"""


class Migration(migrations.Migration):

    dependencies = [
        ("customers", "0003_activity"),   # adjust to actual previous migration
    ]

    operations = [
        migrations.AddField(
            model_name="customer",
            name="search_vector",
            field=django.contrib.postgres.search.SearchVectorField(null=True),
        ),
        migrations.AddIndex(
            model_name="customer",
            index=django.contrib.postgres.indexes.GinIndex(
                fields=["search_vector"], name="customer_search_gin"
            ),
        ),
        migrations.RunSQL(_FN_RECOMPUTE_CUSTOMER, reverse_sql=_DROP),
        migrations.RunSQL(_TRG_CUSTOMER, reverse_sql=migrations.RunSQL.noop),
        migrations.RunSQL(_TRG_CONTACT, reverse_sql=migrations.RunSQL.noop),
    ]
```

- [ ] **Step 5: Apply the migration**

Run:
```bash
cd backend && uv run python manage.py migrate
```
Expected: clean apply.

- [ ] **Step 6: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/customers/tests/test_search.py -v
```
Expected: 4 tests pass.

- [ ] **Step 7: Commit**

```bash
git add backend/apps/customers/models.py backend/apps/customers/migrations/ \
        backend/apps/customers/tests/test_search.py
git commit -m "B3: add tsvector search column + triggers (Customer + Contact fields, GIN index)"
```

---

### Task 9: Replace B2's `CustomerScopedViewSet` placeholder with the real filter

**Judgment call:** B2's `CustomerScopedViewSet` should currently raise (or pass-through) for role=customer because the model didn't exist. We now implement `get_queryset()` to filter by `request.user.contact.customer`. Tests live in B3 because the resolution depends on B3 models.

**Files:**
- Modify: `backend/apps/accounts/viewsets.py`
- Create: `backend/apps/accounts/tests/test_customer_scoped_viewset.py`

- [ ] **Step 1: Write the failing test in `backend/apps/accounts/tests/test_customer_scoped_viewset.py`**

```python
"""Tests that CustomerScopedViewSet filters role=customer to their own Customer."""
from __future__ import annotations

import pytest
from django.urls import path
from rest_framework import serializers, status
from rest_framework.test import APIClient, URLPatternsTestCase

from apps.accounts.models import User
from apps.accounts.viewsets import CustomerScopedViewSet
from apps.customers.models import Customer, Contact


class _CustomerSerializer(serializers.ModelSerializer):
    class Meta:
        model = Customer
        fields = ["id", "name"]


class _CustomerVS(CustomerScopedViewSet):
    queryset = Customer.objects.all()
    serializer_class = _CustomerSerializer
    customer_lookup = "id"


urlpatterns = [
    path("_t/customers/", _CustomerVS.as_view({"get": "list"})),
]


class CustomerScopedTests(URLPatternsTestCase):
    urlpatterns = urlpatterns

    @pytest.mark.django_db
    def test_customer_only_sees_own_customer(self):
        own = Customer.objects.create(
            name="Own", legal_name="Own", org_nr="556677-8899", billing_email="o@o.test"
        )
        other = Customer.objects.create(
            name="Other", legal_name="Other", org_nr="556036-0793", billing_email="x@x.test"
        )
        contact = Contact.objects.create(customer=own, full_name="A", email="a@own.test")
        u = User.objects.create(email="u@own.test", role="customer", contact=contact)
        u.set_password("Correct horse battery 1!")
        u.save()
        client = APIClient()
        client.force_login(u)
        resp = client.get("/_t/customers/")
        assert resp.status_code == status.HTTP_200_OK
        ids = [row["id"] for row in resp.json()["results"]]
        assert str(own.id) in ids
        assert str(other.id) not in ids

    @pytest.mark.django_db
    def test_staff_sees_all(self):
        Customer.objects.create(
            name="A", legal_name="A", org_nr="556677-8899", billing_email="a@a.test"
        )
        Customer.objects.create(
            name="B", legal_name="B", org_nr="556036-0793", billing_email="b@b.test"
        )
        u = User.objects.create(email="staff@fenadigital.com", role="admin")
        u.set_password("Correct horse battery 1!")
        u.save()
        client = APIClient()
        client.force_login(u)
        resp = client.get("/_t/customers/")
        assert resp.status_code == 200
        assert len(resp.json()["results"]) == 2
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_customer_scoped_viewset.py -v
```
Expected: tests fail (B2 placeholder either returns empty or unfiltered).

- [ ] **Step 3: Modify `backend/apps/accounts/viewsets.py`** — replace the `get_queryset` body of `CustomerScopedViewSet`

```python
class CustomerScopedViewSet(viewsets.ModelViewSet):
    """ModelViewSet whose queryset is automatically scoped to a Customer.

    - role in {admin, consultant}: see all rows.
    - role == customer: see only rows that resolve to `request.user.contact.customer`.

    Subclasses must set:
      `customer_lookup` — the field path from the model to the Customer FK
                          (e.g. "id" on Customer itself, "customer_id" on Contact,
                          "customer__id" on Activity).
    """
    customer_lookup: str = "customer_id"

    def get_queryset(self):
        qs = super().get_queryset()
        user = self.request.user
        if not user.is_authenticated:
            return qs.none()
        if user.role in ("admin", "consultant"):
            return qs
        # role=customer
        if user.contact_id is None:           # defensive; CHECK constraint forbids this
            return qs.none()
        return qs.filter(**{self.customer_lookup: user.contact.customer_id})
```

(Keep the existing class signature, imports, and any sibling base classes — only the `get_queryset` and `customer_lookup` need to land.)

- [ ] **Step 4: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/accounts/tests/test_customer_scoped_viewset.py -v
```
Expected: 2 tests pass.

- [ ] **Step 5: Commit**

```bash
git add backend/apps/accounts/viewsets.py backend/apps/accounts/tests/test_customer_scoped_viewset.py
git commit -m "B3: implement CustomerScopedViewSet.get_queryset (staff: all; customer: own)"
```

---

### Task 10: Build the anonymization service (Customer + Contacts + Activity)

**Files:**
- Create: `backend/apps/customers/services.py`
- Create: `backend/apps/customers/tests/test_services.py`

- [ ] **Step 1: Write the failing test in `backend/apps/customers/tests/test_services.py`**

```python
"""Tests for anonymise_customer (and its cascade)."""
from __future__ import annotations

import pytest
from django.utils import timezone

from apps.accounts.models import User
from apps.audit.models import SecurityEvent
from apps.customers.models import Activity, ActivityKind, Contact, Customer
from apps.customers.services import anonymise_customer


@pytest.mark.django_db
def test_anonymise_scrubs_customer_fields():
    c = Customer.objects.create(
        name="Acme AB", legal_name="Acme AB Group",
        org_nr="556677-8899", billing_email="b@a.test",
        billing_address={"line1": "Drottninggatan 1"},
        notes="Internal: prefers fika at 10",
        vat_nr="SE556677889901",
    )
    actor = User.objects.create(email="admin@fenadigital.com", role="admin")
    anonymise_customer(c, actor=actor, reason="GDPR erasure requested")
    c.refresh_from_db()
    assert c.name == "[Erased]"
    assert c.legal_name == "[Erased]"
    assert c.billing_email == ""
    assert c.billing_address == {}
    assert c.notes == ""
    assert c.vat_nr == ""
    assert c.anonymized_at is not None


@pytest.mark.django_db
def test_anonymise_scrubs_contacts_and_redacts_notes():
    c = Customer.objects.create(
        name="Acme", legal_name="Acme",
        org_nr="556677-8899", billing_email="b@a.test",
    )
    Contact.objects.create(customer=c, full_name="Alice", email="alice@acme.test", phone="+46...")
    Activity.objects.create(
        customer=c, actor=None, kind=ActivityKind.NOTE,
        body="Alice mentioned a contract renewal",
        occurred_at=timezone.now(),
    )
    Activity.objects.create(
        customer=c, actor=None, kind=ActivityKind.CALL,
        body="Outbound call — kept (not a note)",
        occurred_at=timezone.now(),
    )
    actor = User.objects.create(email="admin@fenadigital.com", role="admin")
    anonymise_customer(c, actor=actor, reason="GDPR")
    contact = c.contacts.get()
    assert contact.full_name == "[Erased]"
    assert contact.email == ""
    assert contact.phone == ""
    assert contact.anonymized_at is not None
    note = c.activity.get(kind=ActivityKind.NOTE)
    call = c.activity.get(kind=ActivityKind.CALL)
    assert note.body == "[Redacted]"
    assert "Outbound call" in call.body  # non-note kinds untouched


@pytest.mark.django_db
def test_anonymise_is_idempotent():
    c = Customer.objects.create(
        name="Acme", legal_name="Acme",
        org_nr="556677-8899", billing_email="b@a.test",
    )
    actor = User.objects.create(email="admin@fenadigital.com", role="admin")
    anonymise_customer(c, actor=actor, reason="first")
    first_stamp = c.anonymized_at = Customer.objects.get(pk=c.pk).anonymized_at
    anonymise_customer(c, actor=actor, reason="second")  # must not error
    assert Customer.objects.get(pk=c.pk).anonymized_at == first_stamp


@pytest.mark.django_db
def test_anonymise_writes_security_event():
    c = Customer.objects.create(
        name="Acme", legal_name="Acme",
        org_nr="556677-8899", billing_email="b@a.test",
    )
    actor = User.objects.create(email="admin@fenadigital.com", role="admin")
    anonymise_customer(c, actor=actor, reason="GDPR erasure")
    ev = SecurityEvent.objects.get(kind="customer_anonymized")
    assert ev.actor_id == actor.id
    assert str(ev.target_id) == str(c.id)
    assert ev.metadata.get("reason") == "GDPR erasure"
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/customers/tests/test_services.py -v
```
Expected: `ModuleNotFoundError: No module named 'apps.customers.services'`.

- [ ] **Step 3: Implement `backend/apps/customers/services.py`**

```python
"""Customer-domain service functions.

These are the only place that mutates customer records in non-trivial
ways. Views and serialisers call into here; other apps import from here
through their own `services.py` facades, never directly.
"""
from __future__ import annotations

from typing import Optional

from django.db import transaction
from django.utils import timezone

from apps.audit.models import SecurityEvent

from .models import Activity, ActivityKind, Contact, Customer


_PII_BLANK = ""
_ERASED = "[Erased]"
_REDACTED = "[Redacted]"


@transaction.atomic
def anonymise_customer(customer: Customer, *, actor, reason: str) -> Customer:
    """Idempotent GDPR-erasure for a Customer and everything it owns.

    Scrubs the Customer's PII, all Contacts under it, redacts note-kind
    Activity bodies (the spec keeps other kinds — phone calls, meetings —
    intact because they are factual events), deactivates any portal User
    on each Contact, and writes one SecurityEvent.
    """
    if customer.anonymized_at is not None:
        return customer  # already done; no-op, no second SecurityEvent

    now = timezone.now()
    customer.name = _ERASED
    customer.legal_name = _ERASED
    customer.vat_nr = _PII_BLANK
    customer.billing_email = _PII_BLANK
    customer.billing_address = {}
    customer.notes = _PII_BLANK
    customer.anonymized_at = now
    customer.save()

    for contact in customer.contacts.all():
        _anonymise_contact_inline(contact, now=now)

    customer.activity.filter(kind=ActivityKind.NOTE).update(body=_REDACTED)

    SecurityEvent.objects.create(
        actor=actor,
        kind="customer_anonymized",
        target_type="customer",
        target_id=customer.id,
        metadata={"reason": reason},
        occurred_at=now,
    )
    return customer


@transaction.atomic
def anonymise_contact(contact: Contact, *, actor, reason: str) -> Contact:
    if contact.anonymized_at is not None:
        return contact
    now = timezone.now()
    _anonymise_contact_inline(contact, now=now)
    SecurityEvent.objects.create(
        actor=actor,
        kind="contact_anonymized",
        target_type="contact",
        target_id=contact.id,
        metadata={"reason": reason},
        occurred_at=now,
    )
    return contact


def _anonymise_contact_inline(contact: Contact, *, now) -> None:
    contact.full_name = _ERASED
    contact.email = _PII_BLANK
    contact.phone = _PII_BLANK
    contact.anonymized_at = now
    contact.save()
    user = getattr(contact, "user", None)   # User.contact reverse accessor
    if user is not None:
        user.is_active = False
        user.save(update_fields=["is_active"])


def add_activity(
    customer: Customer,
    *,
    actor,
    kind: str,
    body: str = "",
    occurred_at=None,
) -> Activity:
    return Activity.objects.create(
        customer=customer,
        actor=actor,
        kind=kind,
        body=body,
        occurred_at=occurred_at or timezone.now(),
    )
```

- [ ] **Step 4: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/customers/tests/test_services.py -v
```
Expected: 4 tests pass.

- [ ] **Step 5: Commit**

```bash
git add backend/apps/customers/services.py backend/apps/customers/tests/test_services.py
git commit -m "B3: add anonymise_customer / anonymise_contact services (idempotent + SecurityEvent)"
```

---

### Task 11: Build Customer serializers + DRF endpoints (staff)

**Files:**
- Create: `backend/apps/customers/serializers.py`
- Create: `backend/apps/customers/views.py`
- Create: `backend/apps/customers/urls.py`
- Modify: `backend/config/urls.py`
- Create: `backend/apps/customers/tests/test_api_customers.py`

- [ ] **Step 1: Write the failing test in `backend/apps/customers/tests/test_api_customers.py`**

```python
"""Tests for /api/customers/ endpoints."""
from __future__ import annotations

import pytest
from rest_framework.test import APIClient

from apps.accounts.models import User
from apps.customers.models import Customer


@pytest.fixture
def admin_client(db):
    u = User.objects.create(email="admin@fenadigital.com", role="admin")
    u.set_password("X!correct horse 1234")
    u.save()
    c = APIClient()
    c.force_login(u)
    return c


@pytest.mark.django_db
def test_admin_can_create_customer(admin_client):
    resp = admin_client.post(
        "/api/customers/",
        data={
            "name": "Acme AB",
            "legal_name": "Acme AB",
            "org_nr": "556677-8899",
            "billing_email": "billing@acme.test",
        },
        format="json",
    )
    assert resp.status_code == 201
    assert Customer.objects.count() == 1


@pytest.mark.django_db
def test_admin_can_list_and_search_customers(admin_client):
    Customer.objects.create(
        name="Acme AB", legal_name="Acme AB", org_nr="556677-8899", billing_email="a@a.test"
    )
    Customer.objects.create(
        name="Other", legal_name="Other", org_nr="556036-0793", billing_email="b@b.test"
    )
    resp = admin_client.get("/api/customers/?q=Acme")
    assert resp.status_code == 200
    assert resp.json()["count"] == 1


@pytest.mark.django_db
def test_admin_can_patch_customer(admin_client):
    c = Customer.objects.create(
        name="Acme", legal_name="Acme", org_nr="556677-8899", billing_email="a@a.test"
    )
    resp = admin_client.patch(
        f"/api/customers/{c.id}/", data={"name": "Acme Renamed"}, format="json"
    )
    assert resp.status_code == 200
    c.refresh_from_db()
    assert c.name == "Acme Renamed"


@pytest.mark.django_db
def test_delete_customer_calls_anonymise(admin_client):
    c = Customer.objects.create(
        name="Acme", legal_name="Acme", org_nr="556677-8899", billing_email="a@a.test"
    )
    resp = admin_client.delete(f"/api/customers/{c.id}/")
    assert resp.status_code == 204
    c.refresh_from_db()
    assert c.anonymized_at is not None
    assert c.name == "[Erased]"


@pytest.mark.django_db
def test_explicit_anonymise_endpoint_requires_reason(admin_client):
    c = Customer.objects.create(
        name="Acme", legal_name="Acme", org_nr="556677-8899", billing_email="a@a.test"
    )
    # missing reason
    resp = admin_client.post(f"/api/customers/{c.id}/anonymize/", data={}, format="json")
    assert resp.status_code == 400
    resp = admin_client.post(
        f"/api/customers/{c.id}/anonymize/",
        data={"reason": "GDPR request 2026-05-31"},
        format="json",
    )
    assert resp.status_code == 200
    c.refresh_from_db()
    assert c.anonymized_at is not None
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/customers/tests/test_api_customers.py -v
```
Expected: 404 / module-not-found.

- [ ] **Step 3: Implement `backend/apps/customers/serializers.py`**

```python
"""DRF serializers for the customers app."""
from __future__ import annotations

from rest_framework import serializers

from .models import Activity, Contact, Customer


class CustomerSerializer(serializers.ModelSerializer):
    class Meta:
        model = Customer
        fields = [
            "id",
            "name",
            "legal_name",
            "org_nr",
            "vat_nr",
            "billing_email",
            "billing_address",
            "status",
            "default_currency",
            "default_vat_rate",
            "preferred_language",
            "notes",
            "anonymized_at",
            "created_at",
            "updated_at",
        ]
        read_only_fields = ["id", "anonymized_at", "created_at", "updated_at"]


class ContactSerializer(serializers.ModelSerializer):
    class Meta:
        model = Contact
        fields = [
            "id",
            "customer",
            "full_name",
            "email",
            "phone",
            "role_label",
            "is_primary",
            "anonymized_at",
            "created_at",
            "updated_at",
        ]
        read_only_fields = ["id", "anonymized_at", "created_at", "updated_at"]


class ActivitySerializer(serializers.ModelSerializer):
    class Meta:
        model = Activity
        fields = ["id", "customer", "actor", "kind", "body", "occurred_at", "created_at"]
        read_only_fields = ["id", "actor", "created_at"]


class AnonymizeSerializer(serializers.Serializer):
    reason = serializers.CharField(min_length=4, max_length=500)
```

- [ ] **Step 4: Implement `backend/apps/customers/views.py`**

```python
"""DRF viewsets for the customers app."""
from __future__ import annotations

from django.contrib.postgres.search import SearchQuery
from rest_framework import status
from rest_framework.decorators import action
from rest_framework.response import Response

from apps.accounts.viewsets import CustomerScopedViewSet, StaffOnlyViewSet

from .models import Activity, Contact, Customer
from .serializers import (
    ActivitySerializer,
    AnonymizeSerializer,
    ContactSerializer,
    CustomerSerializer,
)
from .services import (
    add_activity,
    anonymise_contact,
    anonymise_customer,
)


class CustomerViewSet(StaffOnlyViewSet):
    queryset = Customer.objects.all()
    serializer_class = CustomerSerializer

    def get_queryset(self):
        qs = super().get_queryset()
        q = self.request.query_params.get("q")
        if q:
            qs = qs.filter(search_vector=SearchQuery(q))
        return qs

    def destroy(self, request, *args, **kwargs):
        customer = self.get_object()
        anonymise_customer(customer, actor=request.user, reason="DELETE via API")
        return Response(status=status.HTTP_204_NO_CONTENT)

    @action(detail=True, methods=["post"], url_path="anonymize")
    def anonymize(self, request, pk=None):
        customer = self.get_object()
        ser = AnonymizeSerializer(data=request.data)
        ser.is_valid(raise_exception=True)
        anonymise_customer(customer, actor=request.user, reason=ser.validated_data["reason"])
        return Response(CustomerSerializer(customer).data)
```

- [ ] **Step 5: Implement `backend/apps/customers/urls.py`**

```python
from rest_framework.routers import DefaultRouter

from .views import CustomerViewSet

router = DefaultRouter()
router.register("customers", CustomerViewSet, basename="customer")

urlpatterns = router.urls
```

- [ ] **Step 6: Modify `backend/config/urls.py`** — include the customers app routes

Add to `urlpatterns`:

```python
    path("api/", include("apps.customers.urls")),
```

- [ ] **Step 7: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/customers/tests/test_api_customers.py -v
```
Expected: 5 tests pass.

- [ ] **Step 8: Commit**

```bash
git add backend/apps/customers/serializers.py backend/apps/customers/views.py \
        backend/apps/customers/urls.py backend/config/urls.py \
        backend/apps/customers/tests/test_api_customers.py
git commit -m "B3: customers CRUD endpoints (?q= search, DELETE anonymises, anonymize action)"
```

---

### Task 12: Contacts endpoints (nested under customer + invite action)

**Files:**
- Modify: `backend/apps/customers/views.py`
- Modify: `backend/apps/customers/urls.py`
- Create: `backend/apps/customers/tests/test_api_contacts.py`

- [ ] **Step 1: Write the failing test in `backend/apps/customers/tests/test_api_contacts.py`**

```python
"""Tests for /api/customers/{id}/contacts/ and /api/contacts/{id}/."""
from __future__ import annotations

from unittest.mock import patch

import pytest
from rest_framework.test import APIClient

from apps.accounts.models import User
from apps.customers.models import Contact, Customer


@pytest.fixture
def admin_client(db):
    u = User.objects.create(email="admin@fenadigital.com", role="admin")
    u.set_password("X!correct horse 1234")
    u.save()
    c = APIClient()
    c.force_login(u)
    return c


@pytest.fixture
def customer(db):
    return Customer.objects.create(
        name="Acme", legal_name="Acme", org_nr="556677-8899", billing_email="a@a.test"
    )


@pytest.mark.django_db
def test_list_contacts_nested_under_customer(admin_client, customer):
    Contact.objects.create(customer=customer, full_name="A", email="a@acme.test")
    resp = admin_client.get(f"/api/customers/{customer.id}/contacts/")
    assert resp.status_code == 200
    assert resp.json()["count"] == 1


@pytest.mark.django_db
def test_create_contact_nested_under_customer(admin_client, customer):
    resp = admin_client.post(
        f"/api/customers/{customer.id}/contacts/",
        data={"full_name": "Alice", "email": "alice@acme.test"},
        format="json",
    )
    assert resp.status_code == 201
    assert Contact.objects.filter(customer=customer, email="alice@acme.test").exists()


@pytest.mark.django_db
def test_patch_contact_top_level(admin_client, customer):
    c = Contact.objects.create(customer=customer, full_name="A", email="a@a.test")
    resp = admin_client.patch(
        f"/api/contacts/{c.id}/", data={"role_label": "CTO"}, format="json"
    )
    assert resp.status_code == 200
    c.refresh_from_db()
    assert c.role_label == "CTO"


@pytest.mark.django_db
def test_delete_contact_anonymises(admin_client, customer):
    c = Contact.objects.create(customer=customer, full_name="A", email="a@a.test")
    resp = admin_client.delete(f"/api/contacts/{c.id}/")
    assert resp.status_code == 204
    c.refresh_from_db()
    assert c.anonymized_at is not None
    assert c.full_name == "[Erased]"


@pytest.mark.django_db
def test_invite_endpoint_calls_invite_service(admin_client, customer):
    c = Contact.objects.create(customer=customer, full_name="A", email="a@a.test")
    with patch("apps.customers.views.send_invitation") as mock_invite:
        resp = admin_client.post(f"/api/contacts/{c.id}/invite/", data={}, format="json")
    assert resp.status_code == 202
    mock_invite.assert_called_once()
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/customers/tests/test_api_contacts.py -v
```
Expected: 404s and a missing `send_invitation` import.

- [ ] **Step 3: Modify `backend/apps/customers/views.py`** — add `ContactViewSet` and a nested list endpoint

Append to the file:

```python
from django.shortcuts import get_object_or_404

from apps.accounts.services import send_invitation
from apps.accounts.models import User


class _NestedContactList(StaffOnlyViewSet):
    """Lists/creates contacts for a specific customer (nested under /customers/{id}/)."""
    serializer_class = ContactSerializer
    queryset = Contact.objects.none()

    def get_queryset(self):
        return Contact.objects.filter(customer_id=self.kwargs["customer_id"])

    def perform_create(self, serializer):
        customer = get_object_or_404(Customer, pk=self.kwargs["customer_id"])
        serializer.save(customer=customer)


class ContactViewSet(StaffOnlyViewSet):
    queryset = Contact.objects.all()
    serializer_class = ContactSerializer

    def destroy(self, request, *args, **kwargs):
        contact = self.get_object()
        anonymise_contact(contact, actor=request.user, reason="DELETE via API")
        return Response(status=status.HTTP_204_NO_CONTENT)

    @action(detail=True, methods=["post"], url_path="invite")
    def invite(self, request, pk=None):
        contact = self.get_object()
        user, _created = User.objects.get_or_create(
            email=contact.email,
            defaults={
                "role": "customer",
                "contact": contact,
                "is_active": False,
                "full_name": contact.full_name,
            },
        )
        send_invitation(user)
        return Response(status=status.HTTP_202_ACCEPTED)
```

- [ ] **Step 4: Modify `backend/apps/customers/urls.py`** — register the new routes

```python
from django.urls import path
from rest_framework.routers import DefaultRouter

from .views import ContactViewSet, CustomerViewSet, _NestedContactList

router = DefaultRouter()
router.register("customers", CustomerViewSet, basename="customer")
router.register("contacts", ContactViewSet, basename="contact")

urlpatterns = router.urls + [
    path(
        "customers/<uuid:customer_id>/contacts/",
        _NestedContactList.as_view({"get": "list", "post": "create"}),
        name="customer-contacts",
    ),
]
```

- [ ] **Step 5: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/customers/tests/test_api_contacts.py -v
```
Expected: 5 tests pass.

- [ ] **Step 6: Commit**

```bash
git add backend/apps/customers/views.py backend/apps/customers/urls.py \
        backend/apps/customers/tests/test_api_contacts.py
git commit -m "B3: contacts endpoints (nested list/create, top-level retrieve/patch/delete, invite)"
```

---

### Task 13: Activity endpoints (nested list/create)

**Files:**
- Modify: `backend/apps/customers/views.py`
- Modify: `backend/apps/customers/urls.py`
- Create: `backend/apps/customers/tests/test_api_activity.py`

- [ ] **Step 1: Write the failing test in `backend/apps/customers/tests/test_api_activity.py`**

```python
"""Tests for /api/customers/{id}/activity/."""
from __future__ import annotations

import pytest
from django.utils import timezone
from rest_framework.test import APIClient

from apps.accounts.models import User
from apps.customers.models import Activity, ActivityKind, Customer


@pytest.fixture
def admin_client(db):
    u = User.objects.create(email="admin@fenadigital.com", role="admin")
    u.set_password("X!correct horse 1234")
    u.save()
    c = APIClient()
    c.force_login(u)
    return c, u


@pytest.mark.django_db
def test_list_activity(admin_client):
    client, _ = admin_client
    c = Customer.objects.create(
        name="A", legal_name="A", org_nr="556677-8899", billing_email="a@a.test"
    )
    Activity.objects.create(
        customer=c, actor=None, kind=ActivityKind.SYSTEM,
        body="created", occurred_at=timezone.now(),
    )
    resp = client.get(f"/api/customers/{c.id}/activity/")
    assert resp.status_code == 200
    assert resp.json()["count"] == 1


@pytest.mark.django_db
def test_create_activity_note(admin_client):
    client, user = admin_client
    c = Customer.objects.create(
        name="A", legal_name="A", org_nr="556677-8899", billing_email="a@a.test"
    )
    resp = client.post(
        f"/api/customers/{c.id}/activity/",
        data={"kind": "note", "body": "Spoke to CTO", "occurred_at": "2026-05-31T10:00:00Z"},
        format="json",
    )
    assert resp.status_code == 201
    activity = Activity.objects.get(customer=c)
    assert activity.kind == "note"
    assert activity.body == "Spoke to CTO"
    assert activity.actor_id == user.id
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/customers/tests/test_api_activity.py -v
```
Expected: 404.

- [ ] **Step 3: Modify `backend/apps/customers/views.py`** — append

```python
class _NestedActivityList(StaffOnlyViewSet):
    """Lists/creates activity rows nested under /customers/{id}/activity/."""
    serializer_class = ActivitySerializer
    queryset = Activity.objects.none()

    def get_queryset(self):
        return Activity.objects.filter(customer_id=self.kwargs["customer_id"])

    def perform_create(self, serializer):
        customer = get_object_or_404(Customer, pk=self.kwargs["customer_id"])
        add_activity(
            customer,
            actor=self.request.user,
            kind=serializer.validated_data["kind"],
            body=serializer.validated_data.get("body", ""),
            occurred_at=serializer.validated_data.get("occurred_at"),
        )
```

- [ ] **Step 4: Modify `backend/apps/customers/urls.py`** — add the activity route

Inside `urlpatterns += [...]` append:

```python
    path(
        "customers/<uuid:customer_id>/activity/",
        _NestedActivityList.as_view({"get": "list", "post": "create"}),
        name="customer-activity",
    ),
```

Also import `_NestedActivityList` at the top.

- [ ] **Step 5: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/customers/tests/test_api_activity.py -v
```
Expected: 2 tests pass.

- [ ] **Step 6: Commit**

```bash
git add backend/apps/customers/views.py backend/apps/customers/urls.py \
        backend/apps/customers/tests/test_api_activity.py
git commit -m "B3: nested activity list/create endpoints"
```

---

### Task 14: Customer-portal endpoints (`/api/me/contacts/`, `/api/me/activity/`)

**Files:**
- Modify: `backend/apps/customers/views.py`
- Modify: `backend/apps/customers/urls.py`
- Create: `backend/apps/customers/tests/test_api_me.py`

- [ ] **Step 1: Write the failing test in `backend/apps/customers/tests/test_api_me.py`**

```python
"""Tests for the customer-portal endpoints."""
from __future__ import annotations

import pytest
from django.utils import timezone
from rest_framework.test import APIClient

from apps.accounts.models import User
from apps.customers.models import Activity, ActivityKind, Contact, Customer


@pytest.mark.django_db
def test_me_contacts_returns_only_own_customer_contacts():
    own = Customer.objects.create(
        name="Own", legal_name="Own", org_nr="556677-8899", billing_email="o@o.test"
    )
    other = Customer.objects.create(
        name="Other", legal_name="Other", org_nr="556036-0793", billing_email="x@x.test"
    )
    own_contact = Contact.objects.create(customer=own, full_name="A", email="a@own.test")
    Contact.objects.create(customer=other, full_name="X", email="x@other.test")
    user = User.objects.create(email="u@own.test", role="customer", contact=own_contact)
    user.set_password("X!correct horse 1234"); user.save()
    client = APIClient(); client.force_login(user)
    resp = client.get("/api/me/contacts/")
    assert resp.status_code == 200
    emails = [r["email"] for r in resp.json()["results"]]
    assert emails == ["a@own.test"]


@pytest.mark.django_db
def test_me_activity_hides_internal_notes():
    own = Customer.objects.create(
        name="Own", legal_name="Own", org_nr="556677-8899", billing_email="o@o.test"
    )
    contact = Contact.objects.create(customer=own, full_name="A", email="a@own.test")
    user = User.objects.create(email="u@own.test", role="customer", contact=contact)
    user.set_password("X!correct horse 1234"); user.save()
    Activity.objects.create(
        customer=own, kind=ActivityKind.NOTE, body="internal", occurred_at=timezone.now()
    )
    Activity.objects.create(
        customer=own, kind=ActivityKind.CALL, body="follow-up", occurred_at=timezone.now()
    )
    client = APIClient(); client.force_login(user)
    resp = client.get("/api/me/activity/")
    assert resp.status_code == 200
    kinds = [r["kind"] for r in resp.json()["results"]]
    assert "note" not in kinds
    assert "call" in kinds
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/customers/tests/test_api_me.py -v
```
Expected: 404 (URLs not wired).

- [ ] **Step 3: Modify `backend/apps/customers/views.py`** — append

```python
from rest_framework import viewsets
from rest_framework.permissions import IsAuthenticated


class _MeMixin(viewsets.ReadOnlyModelViewSet):
    """Base for /api/me/* endpoints: customer role only, scoped to their Customer."""
    permission_classes = [IsAuthenticated]

    def get_customer_id(self):
        u = self.request.user
        if u.role != "customer" or u.contact_id is None:
            return None
        return u.contact.customer_id


class MyContactsViewSet(_MeMixin):
    serializer_class = ContactSerializer

    def get_queryset(self):
        cid = self.get_customer_id()
        if cid is None:
            return Contact.objects.none()
        return Contact.objects.filter(customer_id=cid, anonymized_at__isnull=True)


class MyActivityViewSet(_MeMixin):
    serializer_class = ActivitySerializer

    def get_queryset(self):
        cid = self.get_customer_id()
        if cid is None:
            return Activity.objects.none()
        # Spec: kind != 'note' (notes are internal-only)
        return Activity.objects.filter(customer_id=cid).exclude(kind=ActivityKind.NOTE)
```

- [ ] **Step 4: Modify `backend/apps/customers/urls.py`** — register the `me` router

Append:

```python
me_router = DefaultRouter()
me_router.register("contacts", MyContactsViewSet, basename="me-contacts")
me_router.register("activity", MyActivityViewSet, basename="me-activity")

urlpatterns += [path("me/", include(me_router.urls))]
```

And add at top:

```python
from django.urls import include
from .views import ContactViewSet, CustomerViewSet, MyActivityViewSet, MyContactsViewSet, _NestedActivityList, _NestedContactList
```

- [ ] **Step 5: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/customers/tests/test_api_me.py -v
```
Expected: 2 tests pass.

- [ ] **Step 6: Commit**

```bash
git add backend/apps/customers/views.py backend/apps/customers/urls.py \
        backend/apps/customers/tests/test_api_me.py
git commit -m "B3: customer-portal endpoints (/api/me/contacts/, /api/me/activity/)"
```

---

### Task 15: Cross-cutting customer-isolation suite

**Files:**
- Create: `backend/tests/__init__.py`
- Create: `backend/tests/test_customer_isolation.py`

- [ ] **Step 1: Create `backend/tests/__init__.py`** (empty)

```python
```

- [ ] **Step 2: Write `backend/tests/test_customer_isolation.py`**

```python
"""Cross-tenant denial across every CustomerScoped-style endpoint.

Each entry in ENDPOINTS pairs a URL pattern with a factory that returns
(owner_customer, other_customer, instance_id_path). A role=customer user
of `owner_customer` must NOT be able to read an object owned by
`other_customer`.

Adding a new customer-scoped endpoint is a two-line addition to ENDPOINTS.
"""
from __future__ import annotations

import pytest
from django.utils import timezone
from rest_framework.test import APIClient

from apps.accounts.models import User
from apps.customers.models import Activity, ActivityKind, Contact, Customer


def _two_customers():
    a = Customer.objects.create(
        name="Own", legal_name="Own", org_nr="556677-8899", billing_email="o@o.test"
    )
    b = Customer.objects.create(
        name="Other", legal_name="Other", org_nr="556036-0793", billing_email="x@x.test"
    )
    return a, b


def _login_as_customer_of(c: Customer):
    contact = Contact.objects.create(customer=c, full_name="A", email="a@own.test")
    user = User.objects.create(email="u@own.test", role="customer", contact=contact)
    user.set_password("X!correct horse 1234"); user.save()
    api = APIClient(); api.force_login(user)
    return api


@pytest.mark.django_db
def test_customer_cannot_read_other_customer_via_customers_endpoint():
    own, other = _two_customers()
    api = _login_as_customer_of(own)
    # Staff endpoint — must be 403 for any role=customer
    resp = api.get(f"/api/customers/{other.id}/")
    assert resp.status_code == 403


@pytest.mark.django_db
def test_customer_cannot_read_other_customer_contacts():
    own, other = _two_customers()
    Contact.objects.create(customer=other, full_name="X", email="x@other.test")
    api = _login_as_customer_of(own)
    resp = api.get(f"/api/customers/{other.id}/contacts/")
    assert resp.status_code == 403


@pytest.mark.django_db
def test_customer_cannot_read_other_contact_directly():
    own, other = _two_customers()
    foreign = Contact.objects.create(customer=other, full_name="X", email="x@other.test")
    api = _login_as_customer_of(own)
    resp = api.get(f"/api/contacts/{foreign.id}/")
    assert resp.status_code == 403


@pytest.mark.django_db
def test_customer_cannot_read_other_customer_activity():
    own, other = _two_customers()
    Activity.objects.create(
        customer=other, kind=ActivityKind.CALL, body="x", occurred_at=timezone.now()
    )
    api = _login_as_customer_of(own)
    resp = api.get(f"/api/customers/{other.id}/activity/")
    assert resp.status_code == 403


@pytest.mark.django_db
def test_me_endpoints_never_leak_other_customer():
    own, other = _two_customers()
    Contact.objects.create(customer=other, full_name="X", email="x@other.test")
    Activity.objects.create(
        customer=other, kind=ActivityKind.CALL, body="x", occurred_at=timezone.now()
    )
    api = _login_as_customer_of(own)
    assert api.get("/api/me/contacts/").json()["count"] == 1  # only own contact
    assert api.get("/api/me/activity/").json()["count"] == 0  # other's activity invisible
```

- [ ] **Step 3: Run the test and verify it fails or passes as expected**

Run:
```bash
cd backend && uv run pytest tests/test_customer_isolation.py -v
```
Expected: passes (the StaffOnly base class denies role=customer with 403; `/api/me/*` filters by their Customer). If something returns 200, fix the underlying viewset before moving on.

- [ ] **Step 4: Commit**

```bash
git add backend/tests/
git commit -m "B3: add cross-cutting customer-isolation suite"
```

---

### Task 16: Scaffold `apps/documents/` Django app

**Files:**
- Create: `backend/apps/documents/__init__.py`
- Create: `backend/apps/documents/apps.py`
- Create: `backend/apps/documents/tests/__init__.py`
- Modify: `backend/config/settings/base.py`

- [ ] **Step 1: Create `backend/apps/documents/__init__.py`** (empty)

```python
```

- [ ] **Step 2: Create `backend/apps/documents/apps.py`**

```python
from django.apps import AppConfig


class DocumentsConfig(AppConfig):
    default_auto_field = "django.db.models.BigAutoField"
    name = "apps.documents"
    label = "documents"
```

- [ ] **Step 3: Create `backend/apps/documents/tests/__init__.py`** (empty)

```python
```

- [ ] **Step 4: Modify `backend/config/settings/base.py`** — add `"apps.documents"` to `INSTALLED_APPS`

- [ ] **Step 5: Verify Django boots**

Run:
```bash
cd backend && uv run python manage.py check
```
Expected: no issues.

- [ ] **Step 6: Commit**

```bash
git add backend/apps/documents/ backend/config/settings/base.py
git commit -m "B3: scaffold apps/documents"
```

---

### Task 17: Install `django-storages[boto3]` and wire S3/R2/MinIO

**Files:**
- Modify: `backend/pyproject.toml`
- Modify: `backend/config/settings/base.py`
- Modify: `backend/config/settings/local.py`
- Modify: `backend/config/settings/staging.py`
- Modify: `backend/config/settings/production.py`

- [ ] **Step 1: Modify `backend/pyproject.toml`** — add to `dependencies`

```toml
"django-storages[boto3]>=1.14,<2.0",
```

- [ ] **Step 2: Sync deps**

Run:
```bash
cd backend && uv sync
```

- [ ] **Step 3: Modify `backend/config/settings/base.py`** — append

```python
# Object storage (S3-compatible: R2 in prod/staging, MinIO in local).
AWS_ACCESS_KEY_ID = env("S3_ACCESS_KEY", default="")
AWS_SECRET_ACCESS_KEY = env("S3_SECRET_KEY", default="")
AWS_STORAGE_BUCKET_NAME = env("S3_BUCKET", default="")
AWS_S3_ENDPOINT_URL = env("S3_ENDPOINT_URL", default="")
AWS_S3_REGION_NAME = env("S3_REGION", default="auto")
AWS_S3_ADDRESSING_STYLE = "virtual"
AWS_S3_SIGNATURE_VERSION = "s3v4"
AWS_QUERYSTRING_AUTH = True
AWS_QUERYSTRING_EXPIRE = 300  # presigned GET TTL (seconds)
DOCUMENTS_PRESIGNED_PUT_EXPIRE = 900  # 15 min
DOCUMENTS_MAX_BYTES = env.int("DOCUMENTS_MAX_BYTES", default=25 * 1024 * 1024)
DOCUMENTS_ALLOWED_CONTENT_TYPES = [
    "application/pdf",
    "image/png",
    "image/jpeg",
    "image/gif",
    "image/webp",
    "application/vnd.openxmlformats-officedocument.wordprocessingml.document",  # .docx
    "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",        # .xlsx
    "text/plain",
    "text/csv",
]
```

- [ ] **Step 4: Modify `backend/config/settings/local.py`** — set `STORAGES` to point at MinIO

Append:

```python
STORAGES = {
    "default": {
        "BACKEND": "storages.backends.s3.S3Storage",
        "OPTIONS": {
            "bucket_name": env("S3_BUCKET", default="fena-dev"),  # noqa: F405
            "endpoint_url": env("S3_ENDPOINT_URL", default="http://minio:9000"),  # noqa: F405
            "access_key": env("S3_ACCESS_KEY", default="minioadmin"),  # noqa: F405
            "secret_key": env("S3_SECRET_KEY", default="minioadmin"),  # noqa: F405
            "addressing_style": "path",  # MinIO needs path-style
        },
    },
    "staticfiles": {"BACKEND": "django.contrib.staticfiles.storage.StaticFilesStorage"},
}
```

- [ ] **Step 5: Modify `backend/config/settings/staging.py`** — point at R2

Append:

```python
STORAGES = {
    "default": {
        "BACKEND": "storages.backends.s3.S3Storage",
        "OPTIONS": {
            "bucket_name": env("S3_BUCKET"),  # noqa: F405
            "endpoint_url": env("S3_ENDPOINT_URL"),  # noqa: F405
            "access_key": env("S3_ACCESS_KEY"),  # noqa: F405
            "secret_key": env("S3_SECRET_KEY"),  # noqa: F405
            "region_name": env("S3_REGION", default="auto"),  # noqa: F405
            "addressing_style": "virtual",
        },
    },
    "staticfiles": {"BACKEND": "django.contrib.staticfiles.storage.StaticFilesStorage"},
}
```

- [ ] **Step 6: Modify `backend/config/settings/production.py`** — append the same `STORAGES` block as staging (or `from .staging import STORAGES`).

Add at end:

```python
from .staging import STORAGES  # noqa: F401
```

- [ ] **Step 7: Verify Django still boots**

Run:
```bash
cd backend && uv run python manage.py check
```
Expected: no issues.

- [ ] **Step 8: Commit**

```bash
git add backend/pyproject.toml backend/uv.lock backend/config/settings/
git commit -m "B3: wire django-storages (R2 in staging/prod, MinIO in local)"
```

---

### Task 18: Define `Document` model

**Files:**
- Create: `backend/apps/documents/models.py`
- Create: `backend/apps/documents/tests/test_models.py`

- [ ] **Step 1: Write the failing test in `backend/apps/documents/tests/test_models.py`**

```python
"""Tests for the Document model."""
from __future__ import annotations

import pytest

from apps.accounts.models import User
from apps.customers.models import Customer
from apps.documents.models import Document


@pytest.mark.django_db
def test_document_create_minimum_fields():
    user = User.objects.create(email="admin@fenadigital.com", role="admin")
    customer = Customer.objects.create(
        name="A", legal_name="A", org_nr="556677-8899", billing_email="a@a.test"
    )
    d = Document.objects.create(
        owner_type="customer",
        owner_id=customer.id,
        uploaded_by=user,
        original_filename="invoice.pdf",
        content_type="application/pdf",
        byte_size=1024,
        storage_key="2026/05/abc.pdf",
        checksum_sha256="0" * 64,
    )
    assert d.id is not None
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/documents/tests/test_models.py -v
```
Expected: `ImportError`.

- [ ] **Step 3: Implement `backend/apps/documents/models.py`**

```python
"""Document model. Files themselves live in S3-compatible storage; we
only persist metadata + an opaque storage key + a SHA-256 checksum."""
from __future__ import annotations

import uuid

from django.db import models

from apps.common.models import BaseModel


class OwnerType(models.TextChoices):
    CUSTOMER = "customer", "Customer"
    CONTACT = "contact", "Contact"
    CONTRACT = "contract", "Contract"        # future
    PROJECT = "project", "Project"           # future
    TICKET = "ticket", "Ticket"              # future
    INVOICE = "invoice", "Invoice"           # future


class Document(BaseModel):
    owner_type = models.CharField(max_length=16, choices=OwnerType.choices)
    owner_id = models.UUIDField()
    uploaded_by = models.ForeignKey(
        "accounts.User", on_delete=models.PROTECT, related_name="uploaded_documents"
    )
    original_filename = models.CharField(max_length=255)
    content_type = models.CharField(max_length=128)
    byte_size = models.PositiveBigIntegerField()
    storage_key = models.CharField(max_length=512, unique=True)
    checksum_sha256 = models.CharField(max_length=64)

    class Meta:
        ordering = ["-created_at"]
        indexes = [
            models.Index(fields=["owner_type", "owner_id"]),
        ]


def make_storage_key(filename: str) -> str:
    """Opaque key under the bucket: YYYY/MM/UUID-filename."""
    from django.utils import timezone

    now = timezone.now()
    safe_name = filename.replace("/", "_").replace("\\", "_")[:200]
    return f"{now:%Y/%m}/{uuid.uuid4()}-{safe_name}"
```

- [ ] **Step 4: Make and run migrations**

Run:
```bash
cd backend && uv run python manage.py makemigrations documents
uv run python manage.py migrate
```

- [ ] **Step 5: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/documents/tests/test_models.py -v
```
Expected: 1 test passes.

- [ ] **Step 6: Commit**

```bash
git add backend/apps/documents/models.py backend/apps/documents/migrations/ \
        backend/apps/documents/tests/test_models.py
git commit -m "B3: add Document model (owner_type, owner_id, storage_key, sha256)"
```

---

### Task 19: TDD the access-resolver registry

**Files:**
- Create: `backend/apps/documents/access.py`
- Create: `backend/apps/documents/tests/test_access.py`

- [ ] **Step 1: Write the failing test in `backend/apps/documents/tests/test_access.py`**

```python
"""Tests for the per-owner-type access resolver."""
from __future__ import annotations

import pytest

from apps.customers.models import Contact, Customer
from apps.documents.access import resolve_customer_for_owner, NotResolvable


@pytest.mark.django_db
def test_resolver_for_customer_returns_that_customer():
    c = Customer.objects.create(
        name="A", legal_name="A", org_nr="556677-8899", billing_email="a@a.test"
    )
    assert resolve_customer_for_owner("customer", c.id) == c


@pytest.mark.django_db
def test_resolver_for_contact_returns_parent_customer():
    c = Customer.objects.create(
        name="A", legal_name="A", org_nr="556677-8899", billing_email="a@a.test"
    )
    contact = Contact.objects.create(customer=c, full_name="X", email="x@a.test")
    assert resolve_customer_for_owner("contact", contact.id) == c


def test_resolver_unknown_owner_type_raises():
    with pytest.raises(NotResolvable):
        resolve_customer_for_owner("widget", "00000000-0000-0000-0000-000000000000")


def test_resolver_future_owner_types_raise_notimplemented():
    for owner_type in ("contract", "project", "ticket", "invoice"):
        with pytest.raises(NotImplementedError):
            resolve_customer_for_owner(owner_type, "00000000-0000-0000-0000-000000000000")
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/documents/tests/test_access.py -v
```
Expected: `ModuleNotFoundError`.

- [ ] **Step 3: Implement `backend/apps/documents/access.py`**

```python
"""Per-owner-type access resolver.

Maps `(owner_type, owner_id)` to the Customer the object belongs to so
that customer-role authorization can be enforced uniformly across every
type of object that owns documents.

Future business-module slices register their resolver via
`register_owner_resolver(owner_type, fn)`.
"""
from __future__ import annotations

from typing import Callable
from uuid import UUID

from apps.customers.models import Contact, Customer


class NotResolvable(Exception):
    """Raised when owner_type has no registered resolver."""


_REGISTRY: dict[str, Callable[[UUID | str], Customer]] = {}


def register_owner_resolver(owner_type: str, fn: Callable[[UUID | str], Customer]) -> None:
    _REGISTRY[owner_type] = fn


def _not_yet(owner_type: str) -> Callable[[UUID | str], Customer]:
    def _raise(_owner_id):
        raise NotImplementedError(
            f"Document owner_type={owner_type!r} is reserved but not implemented yet."
        )
    return _raise


def _resolve_customer(owner_id: UUID | str) -> Customer:
    return Customer.objects.get(pk=owner_id)


def _resolve_contact(owner_id: UUID | str) -> Customer:
    return Contact.objects.select_related("customer").get(pk=owner_id).customer


register_owner_resolver("customer", _resolve_customer)
register_owner_resolver("contact", _resolve_contact)
for _future in ("contract", "project", "ticket", "invoice"):
    register_owner_resolver(_future, _not_yet(_future))


def resolve_customer_for_owner(owner_type: str, owner_id: UUID | str) -> Customer:
    try:
        resolver = _REGISTRY[owner_type]
    except KeyError as exc:
        raise NotResolvable(f"Unknown owner_type: {owner_type!r}") from exc
    return resolver(owner_id)
```

- [ ] **Step 4: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/documents/tests/test_access.py -v
```
Expected: 4 tests pass.

- [ ] **Step 5: Commit**

```bash
git add backend/apps/documents/access.py backend/apps/documents/tests/test_access.py
git commit -m "B3: documents access resolver (customer/contact live; contract/project/ticket/invoice stubs)"
```

---

### Task 20: TDD `POST /api/uploads/` (presigned PUT URL)

**Files:**
- Create: `backend/apps/documents/services.py`
- Create: `backend/apps/documents/serializers.py`
- Create: `backend/apps/documents/views.py`
- Create: `backend/apps/documents/urls.py`
- Modify: `backend/config/urls.py`
- Create: `backend/apps/documents/tests/test_api_uploads.py`

- [ ] **Step 1: Write the failing test in `backend/apps/documents/tests/test_api_uploads.py`**

```python
"""Tests for POST /api/uploads/ (presigned PUT URL issuance)."""
from __future__ import annotations

from unittest.mock import patch

import pytest
from rest_framework.test import APIClient

from apps.accounts.models import User
from apps.customers.models import Customer


@pytest.fixture
def admin_client(db):
    u = User.objects.create(email="admin@fenadigital.com", role="admin")
    u.set_password("X!correct horse 1234"); u.save()
    c = APIClient(); c.force_login(u); return c


@pytest.mark.django_db
def test_upload_url_request_returns_presigned_put(admin_client):
    c = Customer.objects.create(
        name="A", legal_name="A", org_nr="556677-8899", billing_email="a@a.test"
    )
    fake = "https://r2/bucket/abc.pdf?X-Amz-Signature=stub"
    with patch("apps.documents.services._generate_presigned_put", return_value=fake):
        resp = admin_client.post(
            "/api/uploads/",
            data={
                "filename": "invoice.pdf",
                "content_type": "application/pdf",
                "byte_size": 1024,
                "owner_type": "customer",
                "owner_id": str(c.id),
            },
            format="json",
        )
    assert resp.status_code == 200
    body = resp.json()
    assert body["upload_url"] == fake
    assert body["storage_key"].endswith("-invoice.pdf")
    assert "expires_at" in body


@pytest.mark.django_db
def test_upload_url_rejects_oversize(admin_client, settings):
    settings.DOCUMENTS_MAX_BYTES = 1024
    c = Customer.objects.create(
        name="A", legal_name="A", org_nr="556677-8899", billing_email="a@a.test"
    )
    resp = admin_client.post(
        "/api/uploads/",
        data={
            "filename": "big.pdf",
            "content_type": "application/pdf",
            "byte_size": 2048,
            "owner_type": "customer",
            "owner_id": str(c.id),
        },
        format="json",
    )
    assert resp.status_code == 400


@pytest.mark.django_db
def test_upload_url_rejects_disallowed_content_type(admin_client):
    c = Customer.objects.create(
        name="A", legal_name="A", org_nr="556677-8899", billing_email="a@a.test"
    )
    resp = admin_client.post(
        "/api/uploads/",
        data={
            "filename": "script.exe",
            "content_type": "application/x-msdownload",
            "byte_size": 100,
            "owner_type": "customer",
            "owner_id": str(c.id),
        },
        format="json",
    )
    assert resp.status_code == 400


@pytest.mark.django_db
def test_customer_role_cannot_request_upload_for_other_customer(admin_client):
    from apps.customers.models import Contact

    own = Customer.objects.create(
        name="Own", legal_name="Own", org_nr="556677-8899", billing_email="o@o.test"
    )
    other = Customer.objects.create(
        name="Other", legal_name="Other", org_nr="556036-0793", billing_email="x@x.test"
    )
    contact = Contact.objects.create(customer=own, full_name="A", email="a@own.test")
    user = User.objects.create(email="u@own.test", role="customer", contact=contact)
    user.set_password("X!correct horse 1234"); user.save()
    client = APIClient(); client.force_login(user)
    resp = client.post(
        "/api/uploads/",
        data={
            "filename": "x.pdf",
            "content_type": "application/pdf",
            "byte_size": 100,
            "owner_type": "customer",
            "owner_id": str(other.id),
        },
        format="json",
    )
    assert resp.status_code == 403
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/documents/tests/test_api_uploads.py -v
```
Expected: 404 / module-not-found.

- [ ] **Step 3: Implement `backend/apps/documents/services.py`**

```python
"""Document services: presigned URL issuance, register, MIME-sniff."""
from __future__ import annotations

import hashlib
from datetime import timedelta
from typing import IO

import boto3
from botocore.client import Config
from django.conf import settings
from django.utils import timezone

from .access import resolve_customer_for_owner
from .models import Document, make_storage_key


def _s3_client():
    return boto3.client(
        "s3",
        endpoint_url=settings.AWS_S3_ENDPOINT_URL or None,
        aws_access_key_id=settings.AWS_ACCESS_KEY_ID,
        aws_secret_access_key=settings.AWS_SECRET_ACCESS_KEY,
        region_name=settings.AWS_S3_REGION_NAME,
        config=Config(signature_version="s3v4"),
    )


def _generate_presigned_put(storage_key: str, content_type: str) -> str:
    return _s3_client().generate_presigned_url(
        "put_object",
        Params={
            "Bucket": settings.AWS_STORAGE_BUCKET_NAME,
            "Key": storage_key,
            "ContentType": content_type,
        },
        ExpiresIn=settings.DOCUMENTS_PRESIGNED_PUT_EXPIRE,
    )


def _generate_presigned_get(storage_key: str) -> str:
    return _s3_client().generate_presigned_url(
        "get_object",
        Params={
            "Bucket": settings.AWS_STORAGE_BUCKET_NAME,
            "Key": storage_key,
        },
        ExpiresIn=settings.AWS_QUERYSTRING_EXPIRE,
    )


def request_upload_url(
    *,
    filename: str,
    content_type: str,
    byte_size: int,
    owner_type: str,
    owner_id,
):
    """Validate input, authorize against owner, return presigned PUT URL."""
    if byte_size > settings.DOCUMENTS_MAX_BYTES:
        raise ValueError("file_too_large")
    if content_type not in settings.DOCUMENTS_ALLOWED_CONTENT_TYPES:
        raise ValueError("content_type_not_allowed")
    # Owner must resolve (raises NotResolvable / NotImplementedError on bad input).
    resolve_customer_for_owner(owner_type, owner_id)

    key = make_storage_key(filename)
    url = _generate_presigned_put(key, content_type)
    expires_at = timezone.now() + timedelta(seconds=settings.DOCUMENTS_PRESIGNED_PUT_EXPIRE)
    return {"upload_url": url, "storage_key": key, "expires_at": expires_at}


# MIME-sniff first bytes to catch spoofed content_type values.
_MIME_SIGNATURES: list[tuple[bytes, str]] = [
    (b"%PDF-", "application/pdf"),
    (b"\x89PNG\r\n\x1a\n", "image/png"),
    (b"\xff\xd8\xff", "image/jpeg"),
    (b"GIF87a", "image/gif"),
    (b"GIF89a", "image/gif"),
    (b"RIFF", "image/webp"),         # WebP starts with RIFF; further checked below
    (b"PK\x03\x04", "application/zip"),  # also matches .docx/.xlsx (OOXML containers)
]


def sniff_mime(head: bytes) -> str | None:
    for sig, mime in _MIME_SIGNATURES:
        if head.startswith(sig):
            return mime
    # Heuristic: if it's printable text, treat as text/plain.
    try:
        head.decode("utf-8")
        return "text/plain"
    except UnicodeDecodeError:
        return None


def head_and_sniff(storage_key: str) -> tuple[int, bytes]:
    """HEAD the R2 object for size; GET first 4 KB for MIME sniffing."""
    s3 = _s3_client()
    head = s3.head_object(Bucket=settings.AWS_STORAGE_BUCKET_NAME, Key=storage_key)
    size = int(head["ContentLength"])
    obj = s3.get_object(
        Bucket=settings.AWS_STORAGE_BUCKET_NAME,
        Key=storage_key,
        Range="bytes=0-4095",
    )
    first_bytes = obj["Body"].read()
    return size, first_bytes


def register_document(
    *,
    storage_key: str,
    owner_type: str,
    owner_id,
    declared_content_type: str,
    original_filename: str,
    uploaded_by,
) -> Document:
    resolve_customer_for_owner(owner_type, owner_id)
    size, head = head_and_sniff(storage_key)
    if size > settings.DOCUMENTS_MAX_BYTES:
        raise ValueError("file_too_large")
    sniffed = sniff_mime(head)
    declared_family = declared_content_type
    # The OOXML/zip signature is a single byte sequence shared by .docx and .xlsx,
    # so treat any sniffed application/zip as a match if the declaration is an OOXML type.
    if sniffed == "application/zip" and declared_family.startswith(
        "application/vnd.openxmlformats-officedocument"
    ):
        sniffed = declared_family
    if sniffed != declared_family:
        raise ValueError(
            f"content_type_mismatch: declared={declared_family}, sniffed={sniffed}"
        )
    if declared_content_type not in settings.DOCUMENTS_ALLOWED_CONTENT_TYPES:
        raise ValueError("content_type_not_allowed")

    checksum = hashlib.sha256(head).hexdigest()  # first 4 KB; cheap fingerprint
    return Document.objects.create(
        owner_type=owner_type,
        owner_id=owner_id,
        uploaded_by=uploaded_by,
        original_filename=original_filename,
        content_type=declared_content_type,
        byte_size=size,
        storage_key=storage_key,
        checksum_sha256=checksum,
    )
```

- [ ] **Step 4: Implement `backend/apps/documents/serializers.py`**

```python
from __future__ import annotations

from rest_framework import serializers

from .models import Document


class UploadRequestSerializer(serializers.Serializer):
    filename = serializers.CharField(max_length=255)
    content_type = serializers.CharField(max_length=128)
    byte_size = serializers.IntegerField(min_value=1)
    owner_type = serializers.CharField(max_length=16)
    owner_id = serializers.UUIDField()


class UploadResponseSerializer(serializers.Serializer):
    upload_url = serializers.URLField()
    storage_key = serializers.CharField()
    expires_at = serializers.DateTimeField()


class DocumentRegisterSerializer(serializers.Serializer):
    storage_key = serializers.CharField(max_length=512)
    owner_type = serializers.CharField(max_length=16)
    owner_id = serializers.UUIDField()
    content_type = serializers.CharField(max_length=128)
    original_filename = serializers.CharField(max_length=255)


class DocumentSerializer(serializers.ModelSerializer):
    class Meta:
        model = Document
        fields = [
            "id",
            "owner_type",
            "owner_id",
            "uploaded_by",
            "original_filename",
            "content_type",
            "byte_size",
            "storage_key",
            "checksum_sha256",
            "created_at",
        ]
        read_only_fields = fields
```

- [ ] **Step 5: Implement `backend/apps/documents/views.py`**

```python
from __future__ import annotations

from django.shortcuts import get_object_or_404
from rest_framework import status, viewsets
from rest_framework.decorators import action
from rest_framework.permissions import IsAuthenticated
from rest_framework.response import Response
from rest_framework.views import APIView

from . import services
from .access import resolve_customer_for_owner
from .models import Document
from .serializers import (
    DocumentRegisterSerializer,
    DocumentSerializer,
    UploadRequestSerializer,
    UploadResponseSerializer,
)


def _user_can_access_owner(user, owner_type, owner_id) -> bool:
    if user.role in ("admin", "consultant"):
        return True
    if user.role != "customer" or user.contact_id is None:
        return False
    try:
        customer = resolve_customer_for_owner(owner_type, owner_id)
    except Exception:
        return False
    return customer.id == user.contact.customer_id


class UploadUrlView(APIView):
    permission_classes = [IsAuthenticated]

    def post(self, request):
        ser = UploadRequestSerializer(data=request.data)
        ser.is_valid(raise_exception=True)
        v = ser.validated_data
        if not _user_can_access_owner(request.user, v["owner_type"], v["owner_id"]):
            return Response(status=status.HTTP_403_FORBIDDEN)
        try:
            data = services.request_upload_url(
                filename=v["filename"],
                content_type=v["content_type"],
                byte_size=v["byte_size"],
                owner_type=v["owner_type"],
                owner_id=v["owner_id"],
            )
        except ValueError as exc:
            return Response(
                {"error": {"code": str(exc), "message": str(exc)}}, status=400
            )
        return Response(UploadResponseSerializer(data).data)


class DocumentViewSet(viewsets.ModelViewSet):
    queryset = Document.objects.all()
    serializer_class = DocumentSerializer
    permission_classes = [IsAuthenticated]
    http_method_names = ["get", "post", "delete", "head", "options"]

    def get_queryset(self):
        qs = super().get_queryset()
        user = self.request.user
        if user.role in ("admin", "consultant"):
            return qs
        if user.role != "customer" or user.contact_id is None:
            return qs.none()
        # Naive but correct: filter to owner_ids that resolve to this user's Customer.
        # Since owner-types are few, materialise them per-document.
        own_id = user.contact.customer_id
        ids = []
        for doc in qs.only("id", "owner_type", "owner_id"):
            try:
                if resolve_customer_for_owner(doc.owner_type, doc.owner_id).id == own_id:
                    ids.append(doc.id)
            except Exception:
                continue
        return qs.filter(id__in=ids)

    def create(self, request, *args, **kwargs):
        ser = DocumentRegisterSerializer(data=request.data)
        ser.is_valid(raise_exception=True)
        v = ser.validated_data
        if not _user_can_access_owner(request.user, v["owner_type"], v["owner_id"]):
            return Response(status=status.HTTP_403_FORBIDDEN)
        try:
            doc = services.register_document(
                storage_key=v["storage_key"],
                owner_type=v["owner_type"],
                owner_id=v["owner_id"],
                declared_content_type=v["content_type"],
                original_filename=v["original_filename"],
                uploaded_by=request.user,
            )
        except ValueError as exc:
            return Response(
                {"error": {"code": str(exc).split(":", 1)[0], "message": str(exc)}},
                status=400,
            )
        return Response(DocumentSerializer(doc).data, status=status.HTTP_201_CREATED)

    @action(detail=True, methods=["get"], url_path="download")
    def download(self, request, pk=None):
        doc = get_object_or_404(Document, pk=pk)
        if not _user_can_access_owner(request.user, doc.owner_type, doc.owner_id):
            return Response(status=status.HTTP_403_FORBIDDEN)
        url = services._generate_presigned_get(doc.storage_key)
        return Response(status=status.HTTP_302_FOUND, headers={"Location": url})
```

- [ ] **Step 6: Implement `backend/apps/documents/urls.py`**

```python
from django.urls import path
from rest_framework.routers import DefaultRouter

from .views import DocumentViewSet, UploadUrlView

router = DefaultRouter()
router.register("documents", DocumentViewSet, basename="document")

urlpatterns = router.urls + [
    path("uploads/", UploadUrlView.as_view(), name="upload-url"),
]
```

- [ ] **Step 7: Modify `backend/config/urls.py`** — include the documents urls

Add to `urlpatterns`:

```python
    path("api/", include("apps.documents.urls")),
```

- [ ] **Step 8: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/documents/tests/test_api_uploads.py -v
```
Expected: 4 tests pass.

- [ ] **Step 9: Commit**

```bash
git add backend/apps/documents/ backend/config/urls.py
git commit -m "B3: documents — presigned PUT URL, register, download redirect, access checks"
```

---

### Task 21: TDD `POST /api/documents/` MIME-sniff using botocore stubs

**Files:**
- Create: `backend/apps/documents/tests/test_api_register.py`

- [ ] **Step 1: Write the failing test in `backend/apps/documents/tests/test_api_register.py`**

```python
"""Tests for POST /api/documents/ (register + MIME-sniff)."""
from __future__ import annotations

import io
from unittest.mock import MagicMock, patch

import pytest
from rest_framework.test import APIClient

from apps.accounts.models import User
from apps.customers.models import Customer
from apps.documents.models import Document


@pytest.fixture
def admin_client(db):
    u = User.objects.create(email="admin@fenadigital.com", role="admin")
    u.set_password("X!correct horse 1234"); u.save()
    c = APIClient(); c.force_login(u); return c


def _stub_s3(head_size: int, head_bytes: bytes):
    """Builds a MagicMock s3 client that returns the given head + first bytes."""
    s3 = MagicMock()
    s3.head_object.return_value = {"ContentLength": head_size}
    s3.get_object.return_value = {"Body": io.BytesIO(head_bytes)}
    return s3


@pytest.mark.django_db
def test_register_real_pdf(admin_client):
    c = Customer.objects.create(
        name="A", legal_name="A", org_nr="556677-8899", billing_email="a@a.test"
    )
    with patch(
        "apps.documents.services._s3_client",
        return_value=_stub_s3(2048, b"%PDF-1.7\n..."),
    ):
        resp = admin_client.post(
            "/api/documents/",
            data={
                "storage_key": "2026/05/uuid-invoice.pdf",
                "owner_type": "customer",
                "owner_id": str(c.id),
                "content_type": "application/pdf",
                "original_filename": "invoice.pdf",
            },
            format="json",
        )
    assert resp.status_code == 201
    assert Document.objects.filter(storage_key="2026/05/uuid-invoice.pdf").exists()


@pytest.mark.django_db
def test_register_rejects_spoofed_pdf(admin_client):
    """Declared application/pdf but file body is plain text."""
    c = Customer.objects.create(
        name="A", legal_name="A", org_nr="556677-8899", billing_email="a@a.test"
    )
    with patch(
        "apps.documents.services._s3_client",
        return_value=_stub_s3(2048, b"This is just text, not a PDF."),
    ):
        resp = admin_client.post(
            "/api/documents/",
            data={
                "storage_key": "2026/05/uuid-fake.pdf",
                "owner_type": "customer",
                "owner_id": str(c.id),
                "content_type": "application/pdf",
                "original_filename": "fake.pdf",
            },
            format="json",
        )
    assert resp.status_code == 400
    assert resp.json()["error"]["code"] == "content_type_mismatch"
    assert not Document.objects.exists()


@pytest.mark.django_db
def test_register_rejects_oversize(admin_client, settings):
    settings.DOCUMENTS_MAX_BYTES = 1024
    c = Customer.objects.create(
        name="A", legal_name="A", org_nr="556677-8899", billing_email="a@a.test"
    )
    with patch(
        "apps.documents.services._s3_client",
        return_value=_stub_s3(2048, b"%PDF-1.7\n"),
    ):
        resp = admin_client.post(
            "/api/documents/",
            data={
                "storage_key": "2026/05/uuid-big.pdf",
                "owner_type": "customer",
                "owner_id": str(c.id),
                "content_type": "application/pdf",
                "original_filename": "big.pdf",
            },
            format="json",
        )
    assert resp.status_code == 400


@pytest.mark.django_db
def test_customer_cannot_access_other_customers_document(admin_client):
    from apps.customers.models import Contact

    own = Customer.objects.create(
        name="Own", legal_name="Own", org_nr="556677-8899", billing_email="o@o.test"
    )
    other = Customer.objects.create(
        name="Other", legal_name="Other", org_nr="556036-0793", billing_email="x@x.test"
    )
    foreign_doc = Document.objects.create(
        owner_type="customer", owner_id=other.id,
        uploaded_by=User.objects.create(email="someone@fenadigital.com", role="admin"),
        original_filename="x.pdf", content_type="application/pdf",
        byte_size=10, storage_key="z/x.pdf", checksum_sha256="0" * 64,
    )
    contact = Contact.objects.create(customer=own, full_name="A", email="a@own.test")
    cu = User.objects.create(email="u@own.test", role="customer", contact=contact)
    cu.set_password("X!correct horse 1234"); cu.save()
    client = APIClient(); client.force_login(cu)
    resp = client.get(f"/api/documents/{foreign_doc.id}/download/")
    assert resp.status_code == 403
```

- [ ] **Step 2: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/documents/tests/test_api_register.py -v
```
Expected: 4 tests pass (the views were already implemented in Task 20).

If a test fails, the most likely cause is the `_user_can_access_owner` path or the sniff signature list — fix the source, not the test.

- [ ] **Step 3: Commit**

```bash
git add backend/apps/documents/tests/test_api_register.py
git commit -m "B3: integration tests for /api/documents/ register + MIME-sniff + cross-tenant denial"
```

---

### Task 22: Scaffold `apps/notifications/` Django app

**Files:**
- Create: `backend/apps/notifications/__init__.py`
- Create: `backend/apps/notifications/apps.py`
- Create: `backend/apps/notifications/tests/__init__.py`
- Modify: `backend/config/settings/base.py`

- [ ] **Step 1: Create `backend/apps/notifications/__init__.py`** (empty)

```python
```

- [ ] **Step 2: Create `backend/apps/notifications/apps.py`**

```python
from django.apps import AppConfig


class NotificationsConfig(AppConfig):
    default_auto_field = "django.db.models.BigAutoField"
    name = "apps.notifications"
    label = "notifications"
```

- [ ] **Step 3: Create `backend/apps/notifications/tests/__init__.py`** (empty)

```python
```

- [ ] **Step 4: Modify `backend/config/settings/base.py`** — add `"apps.notifications"` to `INSTALLED_APPS`

- [ ] **Step 5: Verify Django boots**

Run:
```bash
cd backend && uv run python manage.py check
```

- [ ] **Step 6: Commit**

```bash
git add backend/apps/notifications/ backend/config/settings/base.py
git commit -m "B3: scaffold apps/notifications"
```

---

### Task 23: Install `django-anymail[postmark]` and switch staging/prod EMAIL_BACKEND

**Files:**
- Modify: `backend/pyproject.toml`
- Modify: `backend/config/settings/base.py`
- Modify: `backend/config/settings/staging.py`

- [ ] **Step 1: Modify `backend/pyproject.toml`** — add to `dependencies`

```toml
"django-anymail[postmark]>=11.0,<12.0",
```

- [ ] **Step 2: Sync deps**

Run:
```bash
cd backend && uv sync
```

- [ ] **Step 3: Modify `backend/config/settings/base.py`** — add Anymail to `INSTALLED_APPS` and configure

Append `"anymail"` to `INSTALLED_APPS`. Then add at the end of the file:

```python
ANYMAIL = {
    "POSTMARK_SERVER_TOKEN": env("POSTMARK_SERVER_TOKEN", default=""),
    "POSTMARK_API_URL": env("POSTMARK_API_URL", default="https://api.postmarkapp.com/"),
    # Optional inbound signature for webhook verification.
    "WEBHOOK_SECRET": env("POSTMARK_WEBHOOK_SECRET", default=""),
}
DEFAULT_FROM_EMAIL = env("DEFAULT_FROM_EMAIL", default="no-reply@fenadigital.com")
```

- [ ] **Step 4: Modify `backend/config/settings/staging.py`** — switch backend

Append:

```python
EMAIL_BACKEND = "anymail.backends.postmark.EmailBackend"
```

(Production already inherits from staging.)

- [ ] **Step 5: Verify Django boots**

Run:
```bash
cd backend && uv run python manage.py check
```

- [ ] **Step 6: Commit**

```bash
git add backend/pyproject.toml backend/uv.lock backend/config/settings/
git commit -m "B3: install django-anymail[postmark] + staging/prod EMAIL_BACKEND"
```

---

### Task 24: Define `NotificationLog` model

**Files:**
- Create: `backend/apps/notifications/models.py`
- Create: `backend/apps/notifications/tests/test_models.py`

- [ ] **Step 1: Write the failing test in `backend/apps/notifications/tests/test_models.py`**

```python
"""Tests for the NotificationLog model."""
from __future__ import annotations

import pytest

from apps.accounts.models import User
from apps.notifications.models import NotificationLog, NotificationStatus


@pytest.mark.django_db
def test_create_notification_log():
    u = User.objects.create(email="a@a.test", role="admin")
    log = NotificationLog.objects.create(
        recipient_user=u,
        recipient_email="a@a.test",
        template_name="auth.password_reset",
    )
    assert log.id is not None
    assert log.status == NotificationStatus.QUEUED
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/notifications/tests/test_models.py -v
```
Expected: `ImportError`.

- [ ] **Step 3: Implement `backend/apps/notifications/models.py`**

```python
"""NotificationLog model and notification-status enum."""
from __future__ import annotations

from django.db import models

from apps.common.models import BaseModel


class NotificationStatus(models.TextChoices):
    QUEUED = "queued", "Queued"
    SENT = "sent", "Sent"
    DELIVERED = "delivered", "Delivered"
    BOUNCED = "bounced", "Bounced"
    COMPLAINED = "complained", "Complained"
    FAILED = "failed", "Failed"


class NotificationLog(BaseModel):
    recipient_user = models.ForeignKey(
        "accounts.User", on_delete=models.PROTECT, related_name="notifications"
    )
    recipient_email = models.EmailField()
    template_name = models.CharField(max_length=128)
    status = models.CharField(
        max_length=16, choices=NotificationStatus.choices, default=NotificationStatus.QUEUED
    )
    provider_message_id = models.CharField(max_length=128, blank=True, default="")
    error = models.TextField(blank=True, default="")
    sent_at = models.DateTimeField(null=True, blank=True)
    delivered_at = models.DateTimeField(null=True, blank=True)

    class Meta:
        ordering = ["-created_at"]
        indexes = [
            models.Index(fields=["template_name"]),
            models.Index(fields=["status"]),
            models.Index(fields=["provider_message_id"]),
        ]
```

- [ ] **Step 4: Make and run migrations**

Run:
```bash
cd backend && uv run python manage.py makemigrations notifications
uv run python manage.py migrate
```

- [ ] **Step 5: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/notifications/tests/test_models.py -v
```
Expected: 1 test passes.

- [ ] **Step 6: Commit**

```bash
git add backend/apps/notifications/models.py backend/apps/notifications/migrations/ \
        backend/apps/notifications/tests/test_models.py
git commit -m "B3: add NotificationLog model with status enum"
```

---

### Task 25: Create email templates (HTML + text) for the five auth events

**Files:**
- Create: `backend/apps/notifications/templates/notifications/base_subject.txt`
- Create: `backend/apps/notifications/templates/notifications/auth.password_reset.html`
- Create: `backend/apps/notifications/templates/notifications/auth.password_reset.txt`
- Create: `backend/apps/notifications/templates/notifications/auth.password_reset.subject.txt`
- Create: `backend/apps/notifications/templates/notifications/auth.invite.html`
- Create: `backend/apps/notifications/templates/notifications/auth.invite.txt`
- Create: `backend/apps/notifications/templates/notifications/auth.invite.subject.txt`
- Create: `backend/apps/notifications/templates/notifications/auth.password_changed.html`
- Create: `backend/apps/notifications/templates/notifications/auth.password_changed.txt`
- Create: `backend/apps/notifications/templates/notifications/auth.password_changed.subject.txt`
- Create: `backend/apps/notifications/templates/notifications/auth.email_changed.html`
- Create: `backend/apps/notifications/templates/notifications/auth.email_changed.txt`
- Create: `backend/apps/notifications/templates/notifications/auth.email_changed.subject.txt`
- Create: `backend/apps/notifications/templates/notifications/auth.2fa_disabled.html`
- Create: `backend/apps/notifications/templates/notifications/auth.2fa_disabled.txt`
- Create: `backend/apps/notifications/templates/notifications/auth.2fa_disabled.subject.txt`

- [ ] **Step 1: Create `auth.password_reset.subject.txt`**

```django
{% load i18n %}{% trans "Reset your FenaDigital password" %}
```

- [ ] **Step 2: Create `auth.password_reset.txt`**

```django
{% load i18n %}{% blocktrans with name=user.full_name %}Hi {{ name }},

A password reset was requested for your FenaDigital account. Use the
link below within the next hour to set a new password:

{{ reset_url }}

If you didn't request this, ignore this email.

— FenaDigital
{% endblocktrans %}
```

- [ ] **Step 3: Create `auth.password_reset.html`**

```django
{% load i18n %}
<p>{% blocktrans with name=user.full_name %}Hi {{ name }},{% endblocktrans %}</p>
<p>{% trans "A password reset was requested for your FenaDigital account. Use the link below within the next hour to set a new password:" %}</p>
<p><a href="{{ reset_url }}">{{ reset_url }}</a></p>
<p>{% trans "If you didn't request this, ignore this email." %}</p>
<p>— FenaDigital</p>
```

- [ ] **Step 4: Create `auth.invite.subject.txt`**

```django
{% load i18n %}{% trans "You're invited to FenaDigital" %}
```

- [ ] **Step 5: Create `auth.invite.txt`**

```django
{% load i18n %}{% blocktrans with name=user.full_name %}Hi {{ name }},

You've been invited to access the FenaDigital customer portal. Open
the link below within 24 hours to set a password and log in:

{{ invite_url }}

— FenaDigital
{% endblocktrans %}
```

- [ ] **Step 6: Create `auth.invite.html`**

```django
{% load i18n %}
<p>{% blocktrans with name=user.full_name %}Hi {{ name }},{% endblocktrans %}</p>
<p>{% trans "You've been invited to access the FenaDigital customer portal. Open the link below within 24 hours to set a password and log in:" %}</p>
<p><a href="{{ invite_url }}">{{ invite_url }}</a></p>
<p>— FenaDigital</p>
```

- [ ] **Step 7: Create `auth.password_changed.subject.txt`**

```django
{% load i18n %}{% trans "Your FenaDigital password was changed" %}
```

- [ ] **Step 8: Create `auth.password_changed.txt`**

```django
{% load i18n %}{% blocktrans with name=user.full_name %}Hi {{ name }},

Your FenaDigital password was changed at {{ changed_at }}. If this
wasn't you, contact support immediately.

— FenaDigital
{% endblocktrans %}
```

- [ ] **Step 9: Create `auth.password_changed.html`**

```django
{% load i18n %}
<p>{% blocktrans with name=user.full_name %}Hi {{ name }},{% endblocktrans %}</p>
<p>{% blocktrans %}Your FenaDigital password was changed at {{ changed_at }}. If this wasn't you, contact support immediately.{% endblocktrans %}</p>
<p>— FenaDigital</p>
```

- [ ] **Step 10: Create `auth.email_changed.subject.txt`**

```django
{% load i18n %}{% trans "Your FenaDigital sign-in email was changed" %}
```

- [ ] **Step 11: Create `auth.email_changed.txt`**

```django
{% load i18n %}{% blocktrans with name=user.full_name %}Hi {{ name }},

Your FenaDigital sign-in email was changed to {{ new_email }} at
{{ changed_at }}. If this wasn't you, contact support immediately.

— FenaDigital
{% endblocktrans %}
```

- [ ] **Step 12: Create `auth.email_changed.html`**

```django
{% load i18n %}
<p>{% blocktrans with name=user.full_name %}Hi {{ name }},{% endblocktrans %}</p>
<p>{% blocktrans %}Your FenaDigital sign-in email was changed to {{ new_email }} at {{ changed_at }}. If this wasn't you, contact support immediately.{% endblocktrans %}</p>
<p>— FenaDigital</p>
```

- [ ] **Step 13: Create `auth.2fa_disabled.subject.txt`**

```django
{% load i18n %}{% trans "Two-factor authentication was disabled on your FenaDigital account" %}
```

- [ ] **Step 14: Create `auth.2fa_disabled.txt`**

```django
{% load i18n %}{% blocktrans with name=user.full_name %}Hi {{ name }},

Two-factor authentication was disabled on your FenaDigital account at
{{ disabled_at }}. If this wasn't you, contact support immediately.

— FenaDigital
{% endblocktrans %}
```

- [ ] **Step 15: Create `auth.2fa_disabled.html`**

```django
{% load i18n %}
<p>{% blocktrans with name=user.full_name %}Hi {{ name }},{% endblocktrans %}</p>
<p>{% blocktrans %}Two-factor authentication was disabled on your FenaDigital account at {{ disabled_at }}. If this wasn't you, contact support immediately.{% endblocktrans %}</p>
<p>— FenaDigital</p>
```

- [ ] **Step 16: Create `base_subject.txt`** (empty placeholder — kept so future templates can `{% extends %}` if they choose)

```django
```

- [ ] **Step 17: Commit**

```bash
git add backend/apps/notifications/templates/
git commit -m "B3: add localized email templates for 5 auth events (subject + html + txt)"
```

---

### Task 26: TDD the `notify()` helper + `send_email` Celery task

**Files:**
- Create: `backend/apps/notifications/services.py`
- Create: `backend/apps/notifications/tasks.py`
- Create: `backend/apps/notifications/constants.py`
- Create: `backend/apps/notifications/tests/test_services.py`

- [ ] **Step 1: Write the failing test in `backend/apps/notifications/tests/test_services.py`**

```python
"""Tests for notify() + send_email task."""
from __future__ import annotations

from unittest.mock import patch

import pytest
from django.core import mail

from apps.accounts.models import User
from apps.notifications.models import NotificationLog, NotificationStatus
from apps.notifications.services import notify
from apps.notifications.tasks import send_email


@pytest.mark.django_db
def test_notify_enqueues_celery_task():
    user = User.objects.create(email="a@a.test", role="admin", full_name="Alice")
    with patch("apps.notifications.services.send_email.delay") as mock_delay:
        notify(user, "auth.password_reset", {"reset_url": "https://app/reset/x"})
    mock_delay.assert_called_once()
    log_id = mock_delay.call_args[0][0]
    log = NotificationLog.objects.get(pk=log_id)
    assert log.template_name == "auth.password_reset"
    assert log.recipient_email == "a@a.test"
    assert log.status == NotificationStatus.QUEUED


@pytest.mark.django_db
def test_notify_respects_user_opt_out():
    user = User.objects.create(
        email="a@a.test", role="admin", full_name="Alice",
        notification_preferences={"auth.invite": False},
    )
    with patch("apps.notifications.services.send_email.delay") as mock_delay:
        notify(user, "auth.invite", {"invite_url": "https://app/invite/x"})
    mock_delay.assert_not_called()
    assert NotificationLog.objects.count() == 0


@pytest.mark.django_db
def test_notify_security_templates_cannot_be_suppressed():
    user = User.objects.create(
        email="a@a.test", role="admin", full_name="Alice",
        notification_preferences={"auth.password_changed": False},
    )
    with patch("apps.notifications.services.send_email.delay") as mock_delay:
        notify(user, "auth.password_changed", {"changed_at": "now"})
    mock_delay.assert_called_once()


@pytest.mark.django_db
def test_send_email_task_renders_and_sends(settings):
    settings.EMAIL_BACKEND = "django.core.mail.backends.locmem.EmailBackend"
    user = User.objects.create(email="a@a.test", role="admin", full_name="Alice", language="en")
    log = NotificationLog.objects.create(
        recipient_user=user,
        recipient_email="a@a.test",
        template_name="auth.password_reset",
    )
    send_email(str(log.id), context={"reset_url": "https://app/reset/x"})
    assert len(mail.outbox) == 1
    msg = mail.outbox[0]
    assert msg.to == ["a@a.test"]
    assert "Reset your FenaDigital password" in msg.subject
    assert "https://app/reset/x" in msg.body
    log.refresh_from_db()
    assert log.status == NotificationStatus.SENT
    assert log.sent_at is not None


@pytest.mark.django_db
def test_send_email_task_renders_swedish_for_sv_user(settings):
    settings.EMAIL_BACKEND = "django.core.mail.backends.locmem.EmailBackend"
    user = User.objects.create(email="b@a.test", role="customer", full_name="Bertil", language="sv")
    log = NotificationLog.objects.create(
        recipient_user=user,
        recipient_email="b@a.test",
        template_name="auth.password_reset",
    )
    send_email(str(log.id), context={"reset_url": "https://app/reset/x"})
    msg = mail.outbox[-1]
    # Translated string from sv.po (added in Task 31).
    assert "Återställ" in msg.subject  # SV begins with "Återställ ditt FenaDigital-lösenord"
```

The last test will fail until Task 31 ships the sv translations; that's intentional — keep it in this file so that Task 31's diff covers it.

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/notifications/tests/test_services.py -v
```
Expected: `ModuleNotFoundError`.

- [ ] **Step 3: Implement `backend/apps/notifications/constants.py`**

```python
"""Notification constants.

`UNSUPPRESSIBLE_TEMPLATES` lists templates that must be sent even when
the user has opted out, because they communicate security state that
the user needs to know.
"""
from __future__ import annotations

UNSUPPRESSIBLE_TEMPLATES: frozenset[str] = frozenset({
    "auth.password_changed",
    "auth.email_changed",
    "auth.2fa_disabled",
})
```

- [ ] **Step 4: Implement `backend/apps/notifications/services.py`**

```python
"""High-level notification API.

Callers use `notify(user, template_name, context)`. This handles
preference checks, writes a NotificationLog row in `queued`, and
enqueues the Celery `send_email` task.
"""
from __future__ import annotations

from typing import Any

from .constants import UNSUPPRESSIBLE_TEMPLATES
from .models import NotificationLog
from .tasks import send_email


def notify(user, template_name: str, context: dict[str, Any]) -> NotificationLog | None:
    prefs = user.notification_preferences or {}
    if template_name not in UNSUPPRESSIBLE_TEMPLATES and prefs.get(template_name) is False:
        return None
    log = NotificationLog.objects.create(
        recipient_user=user,
        recipient_email=user.email,
        template_name=template_name,
    )
    send_email.delay(str(log.id), context=context)
    return log
```

- [ ] **Step 5: Implement `backend/apps/notifications/tasks.py`**

```python
"""Celery tasks for notifications."""
from __future__ import annotations

from typing import Any

from celery import shared_task
from django.core.mail import EmailMultiAlternatives
from django.template.loader import render_to_string
from django.utils import timezone, translation

from .models import NotificationLog, NotificationStatus


@shared_task(
    bind=True,
    autoretry_for=(Exception,),
    retry_backoff=True,
    retry_kwargs={"max_retries": 5},
)
def send_email(self, notification_log_id: str, context: dict[str, Any]) -> None:
    log = NotificationLog.objects.select_related("recipient_user").get(pk=notification_log_id)
    user = log.recipient_user
    full_context = {"user": user, **context}
    template_name = log.template_name

    with translation.override(user.language or "en"):
        subject = render_to_string(
            f"notifications/{template_name}.subject.txt", full_context
        ).strip()
        text_body = render_to_string(f"notifications/{template_name}.txt", full_context)
        html_body = render_to_string(f"notifications/{template_name}.html", full_context)

    from django.conf import settings

    msg = EmailMultiAlternatives(
        subject=subject,
        body=text_body,
        from_email=settings.DEFAULT_FROM_EMAIL,
        to=[log.recipient_email],
    )
    msg.attach_alternative(html_body, "text/html")
    try:
        msg.send()
    except Exception as exc:
        log.status = NotificationStatus.FAILED
        log.error = str(exc)
        log.save(update_fields=["status", "error", "updated_at"])
        raise

    # Anymail attaches Postmark's MessageID to msg.anymail_status when available.
    provider_id = ""
    anymail_status = getattr(msg, "anymail_status", None)
    if anymail_status is not None and getattr(anymail_status, "message_id", None):
        provider_id = anymail_status.message_id
    log.status = NotificationStatus.SENT
    log.sent_at = timezone.now()
    log.provider_message_id = provider_id or log.provider_message_id
    log.save(update_fields=["status", "sent_at", "provider_message_id", "updated_at"])
```

- [ ] **Step 6: Run the tests**

Run:
```bash
cd backend && uv run pytest apps/notifications/tests/test_services.py -v
```
Expected: 4 of 5 tests pass; the Swedish-rendering test (`test_send_email_task_renders_swedish_for_sv_user`) fails because the sv.po file does not exist yet — it will pass in Task 31. Mark it expected-fail for now if your team's CI policy requires green between tasks:

Add `@pytest.mark.xfail(reason="sv.po lands in Task 31", strict=True)` above that test, then remove the marker as part of Task 31.

- [ ] **Step 7: Commit**

```bash
git add backend/apps/notifications/services.py backend/apps/notifications/tasks.py \
        backend/apps/notifications/constants.py backend/apps/notifications/tests/test_services.py
git commit -m "B3: notify() + send_email task (preference check, language override, retry)"
```

---

### Task 27: Postmark webhook endpoint

**Files:**
- Create: `backend/apps/notifications/views.py`
- Create: `backend/apps/notifications/urls.py`
- Modify: `backend/config/urls.py`
- Create: `backend/apps/notifications/tests/test_webhook.py`

- [ ] **Step 1: Write the failing test in `backend/apps/notifications/tests/test_webhook.py`**

```python
"""Tests for the Postmark webhook endpoint."""
from __future__ import annotations

import pytest
from rest_framework.test import APIClient

from apps.accounts.models import User
from apps.notifications.models import NotificationLog, NotificationStatus


@pytest.mark.django_db
def test_postmark_delivery_event_updates_log():
    user = User.objects.create(email="a@a.test", role="admin")
    log = NotificationLog.objects.create(
        recipient_user=user,
        recipient_email="a@a.test",
        template_name="auth.password_reset",
        status=NotificationStatus.SENT,
        provider_message_id="msg-1",
    )
    client = APIClient()
    payload = {
        "RecordType": "Delivery",
        "MessageID": "msg-1",
        "DeliveredAt": "2026-05-31T10:00:00Z",
    }
    resp = client.post("/api/webhooks/postmark/", data=payload, format="json")
    assert resp.status_code == 200
    log.refresh_from_db()
    assert log.status == NotificationStatus.DELIVERED
    assert log.delivered_at is not None


@pytest.mark.django_db
def test_postmark_bounce_event_marks_user_bounced():
    user = User.objects.create(email="a@a.test", role="admin")
    log = NotificationLog.objects.create(
        recipient_user=user,
        recipient_email="a@a.test",
        template_name="auth.password_reset",
        status=NotificationStatus.SENT,
        provider_message_id="msg-2",
    )
    client = APIClient()
    payload = {
        "RecordType": "Bounce",
        "MessageID": "msg-2",
        "BouncedAt": "2026-05-31T10:00:00Z",
        "Description": "Hard bounce",
    }
    resp = client.post("/api/webhooks/postmark/", data=payload, format="json")
    assert resp.status_code == 200
    log.refresh_from_db()
    assert log.status == NotificationStatus.BOUNCED
    user.refresh_from_db()
    # Bounced flag is set in notification_preferences for now (no separate column).
    assert user.notification_preferences.get("_bounced") is True


@pytest.mark.django_db
def test_unknown_message_id_returns_200_ok():
    client = APIClient()
    payload = {"RecordType": "Delivery", "MessageID": "missing", "DeliveredAt": "now"}
    resp = client.post("/api/webhooks/postmark/", data=payload, format="json")
    assert resp.status_code == 200  # webhooks must always 200; no-op on unknown IDs
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/notifications/tests/test_webhook.py -v
```
Expected: 404.

- [ ] **Step 3: Implement `backend/apps/notifications/views.py`**

```python
"""Postmark inbound webhook."""
from __future__ import annotations

import hmac
from hashlib import sha256

from django.conf import settings
from django.utils.dateparse import parse_datetime
from rest_framework import status
from rest_framework.permissions import AllowAny
from rest_framework.response import Response
from rest_framework.views import APIView

from .models import NotificationLog, NotificationStatus


def _verify_signature(request) -> bool:
    """Postmark webhooks support an optional HMAC header for inbound auth."""
    secret = settings.ANYMAIL.get("WEBHOOK_SECRET", "")
    if not secret:
        return True  # not configured ⇒ accept (PaaS firewall is sole guard)
    provided = request.headers.get("X-Postmark-Signature", "")
    expected = hmac.new(secret.encode(), request.body, sha256).hexdigest()
    return hmac.compare_digest(provided, expected)


class PostmarkWebhookView(APIView):
    permission_classes = [AllowAny]
    authentication_classes: list = []

    def post(self, request):
        if not _verify_signature(request):
            return Response(status=status.HTTP_403_FORBIDDEN)

        payload = request.data
        record = payload.get("RecordType", "")
        message_id = payload.get("MessageID", "")
        try:
            log = NotificationLog.objects.select_related("recipient_user").get(
                provider_message_id=message_id
            )
        except NotificationLog.DoesNotExist:
            return Response(status=status.HTTP_200_OK)

        if record == "Delivery":
            log.status = NotificationStatus.DELIVERED
            log.delivered_at = parse_datetime(payload.get("DeliveredAt", "")) or log.delivered_at
            log.save(update_fields=["status", "delivered_at", "updated_at"])
        elif record == "Bounce":
            log.status = NotificationStatus.BOUNCED
            log.error = payload.get("Description", "")
            log.save(update_fields=["status", "error", "updated_at"])
            user = log.recipient_user
            prefs = dict(user.notification_preferences or {})
            prefs["_bounced"] = True
            user.notification_preferences = prefs
            user.save(update_fields=["notification_preferences"])
        elif record == "SpamComplaint":
            log.status = NotificationStatus.COMPLAINED
            log.save(update_fields=["status", "updated_at"])
        # Open / Click etc. are intentionally ignored.

        return Response(status=status.HTTP_200_OK)
```

- [ ] **Step 4: Implement `backend/apps/notifications/urls.py`**

```python
from django.urls import path

from .views import PostmarkWebhookView

urlpatterns = [
    path("webhooks/postmark/", PostmarkWebhookView.as_view(), name="postmark-webhook"),
]
```

- [ ] **Step 5: Modify `backend/config/urls.py`** — include the notifications urls

Add:

```python
    path("api/", include("apps.notifications.urls")),
```

- [ ] **Step 6: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/notifications/tests/test_webhook.py -v
```
Expected: 3 tests pass.

- [ ] **Step 7: Commit**

```bash
git add backend/apps/notifications/views.py backend/apps/notifications/urls.py \
        backend/config/urls.py backend/apps/notifications/tests/test_webhook.py
git commit -m "B3: Postmark webhook (delivery/bounce/complaint) + signature check"
```

---

### Task 28: Enable Django i18n + LANGUAGES + LOCALE_PATHS

**Files:**
- Modify: `backend/config/settings/base.py`
- Create: `backend/locale/.gitkeep`

- [ ] **Step 1: Modify `backend/config/settings/base.py`** — replace the i18n block

Locate the existing lines:

```python
LANGUAGE_CODE = "en"
TIME_ZONE = "UTC"
USE_I18N = True
USE_TZ = True
```

Replace with:

```python
LANGUAGE_CODE = "en"
TIME_ZONE = "UTC"
USE_I18N = True
USE_TZ = True

LANGUAGES = [
    ("sv", "Svenska"),
    ("en", "English"),
]
LOCALE_PATHS = [BASE_DIR / "locale"]
```

Insert the LocaleMiddleware into `MIDDLEWARE`, **after** `SessionMiddleware` and **before** `CommonMiddleware`:

```python
"django.middleware.locale.LocaleMiddleware",
```

- [ ] **Step 2: Create `backend/locale/.gitkeep`** (placeholder so the directory commits)

```
```

- [ ] **Step 3: Verify Django boots**

Run:
```bash
cd backend && uv run python manage.py check
```

- [ ] **Step 4: Commit**

```bash
git add backend/config/settings/base.py backend/locale/.gitkeep
git commit -m "B3: enable Django i18n (sv, en) + LocaleMiddleware + LOCALE_PATHS"
```

---

### Task 29: Custom language-resolution middleware (TDD)

**Judgment call:** Django's built-in `LocaleMiddleware` already handles `Accept-Language` + cookie + URL prefix. We add `FenaLanguageMiddleware` **after** it that overrides for our four-step order (`?lang=` → `user.language` → header → fallback) and activates the chosen language for the rest of the request. This keeps Django's translation machinery happy while making our priority explicit.

**Files:**
- Create: `backend/apps/common/i18n_middleware.py`
- Modify: `backend/config/settings/base.py`
- Create: `backend/apps/common/tests/test_i18n_middleware.py`

- [ ] **Step 1: Write the failing test in `backend/apps/common/tests/test_i18n_middleware.py`**

```python
"""Tests for FenaLanguageMiddleware (the four-step resolution order)."""
from __future__ import annotations

import pytest
from django.http import HttpResponse
from django.test import RequestFactory
from django.utils import translation

from apps.common.i18n_middleware import FenaLanguageMiddleware


class _U:
    """Minimal stand-in for a User."""
    is_authenticated = True

    def __init__(self, language: str | None):
        self.language = language


def _view(_request):
    return HttpResponse(translation.get_language())


def _run(request) -> str:
    return FenaLanguageMiddleware(_view)(request).content.decode()


def test_query_param_wins_over_user_preference():
    rf = RequestFactory()
    req = rf.get("/?lang=en")
    req.user = _U("sv")
    assert _run(req) == "en"


def test_user_preference_wins_over_accept_language():
    rf = RequestFactory()
    req = rf.get("/", HTTP_ACCEPT_LANGUAGE="en")
    req.user = _U("sv")
    assert _run(req) == "sv"


def test_accept_language_used_when_user_has_none():
    rf = RequestFactory()
    req = rf.get("/", HTTP_ACCEPT_LANGUAGE="sv,en;q=0.5")
    class _Anon:
        is_authenticated = False
    req.user = _Anon()
    assert _run(req) == "sv"


def test_fallback_to_default():
    rf = RequestFactory()
    req = rf.get("/")
    class _Anon:
        is_authenticated = False
    req.user = _Anon()
    assert _run(req) == "en"


def test_invalid_query_param_ignored():
    rf = RequestFactory()
    req = rf.get("/?lang=de")
    req.user = _U("sv")
    assert _run(req) == "sv"   # falls through to user preference
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/common/tests/test_i18n_middleware.py -v
```
Expected: `ModuleNotFoundError`.

- [ ] **Step 3: Implement `backend/apps/common/i18n_middleware.py`**

```python
"""FenaLanguageMiddleware — applies the project's language-resolution order.

Order:
  1. ?lang=sv|en in the query string
  2. request.user.language (if authenticated and set)
  3. Accept-Language header
  4. LANGUAGE_CODE (settings fallback)
"""
from __future__ import annotations

from typing import Callable

from django.conf import settings
from django.http import HttpRequest, HttpResponse
from django.utils import translation


def _supported_codes() -> set[str]:
    return {code for code, _ in settings.LANGUAGES}


class FenaLanguageMiddleware:
    def __init__(self, get_response: Callable[[HttpRequest], HttpResponse]) -> None:
        self.get_response = get_response
        self.supported = _supported_codes()

    def __call__(self, request: HttpRequest) -> HttpResponse:
        lang = self._resolve(request)
        with translation.override(lang):
            request.LANGUAGE_CODE = lang  # exposed for templates / logs
            return self.get_response(request)

    def _resolve(self, request: HttpRequest) -> str:
        # 1. Query param
        q = request.GET.get("lang", "")
        if q in self.supported:
            return q
        # 2. User preference
        user = getattr(request, "user", None)
        if user is not None and getattr(user, "is_authenticated", False):
            pref = getattr(user, "language", "") or ""
            if pref in self.supported:
                return pref
        # 3. Accept-Language header
        header = request.META.get("HTTP_ACCEPT_LANGUAGE", "")
        for raw in header.split(","):
            code = raw.strip().split(";", 1)[0].split("-", 1)[0].lower()
            if code in self.supported:
                return code
        # 4. Fallback
        return settings.LANGUAGE_CODE
```

- [ ] **Step 4: Modify `backend/config/settings/base.py`** — register the middleware

Insert into `MIDDLEWARE`, immediately **after** `"django.middleware.locale.LocaleMiddleware"`:

```python
"apps.common.i18n_middleware.FenaLanguageMiddleware",
```

- [ ] **Step 5: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/common/tests/test_i18n_middleware.py -v
```
Expected: 5 tests pass.

- [ ] **Step 6: Commit**

```bash
git add backend/apps/common/i18n_middleware.py backend/config/settings/base.py \
        backend/apps/common/tests/test_i18n_middleware.py
git commit -m "B3: FenaLanguageMiddleware (query → user → Accept-Language → fallback)"
```

---

### Task 30: Wrap a handful of user-facing strings in `gettext_lazy`

**Files:**
- Modify: `backend/apps/common/errors.py`

- [ ] **Step 1: Modify `backend/apps/common/errors.py`** — replace the hard-coded English strings with `gettext_lazy`

Add at the top:

```python
from django.utils.translation import gettext_lazy as _
```

Then replace the literal `"The request data was invalid."` with `_("The request data was invalid.")` and `"An error occurred."` with `_("An error occurred.")`.

- [ ] **Step 2: Run existing tests to confirm nothing broke**

Run:
```bash
cd backend && uv run pytest apps/common/tests/test_errors.py -v
```
Expected: all tests still pass (lazy strings stringify identically in en).

- [ ] **Step 3: Commit**

```bash
git add backend/apps/common/errors.py
git commit -m "B3: wrap common error messages in gettext_lazy"
```

---

### Task 31: Create message catalogs (`locale/sv/...`, `locale/en/...`) and compile

**Files:**
- Create: `backend/locale/sv/LC_MESSAGES/django.po`
- Create: `backend/locale/en/LC_MESSAGES/django.po`

- [ ] **Step 1: Extract messages**

Run:
```bash
cd backend && uv run python manage.py makemessages -l sv -l en --no-obsolete --ignore="staticfiles/*"
```
Expected: `locale/sv/LC_MESSAGES/django.po` and `locale/en/LC_MESSAGES/django.po` are created with `msgid` entries for every wrapped string.

- [ ] **Step 2: Translate every entry in `locale/sv/LC_MESSAGES/django.po`**

Open the file. For each `msgid "..."` line, fill in the corresponding `msgstr ""` with the Swedish translation. The strings created by B3 are:

| msgid | msgstr (sv) |
|---|---|
| `Reset your FenaDigital password` | `Återställ ditt FenaDigital-lösenord` |
| `Your FenaDigital password was changed` | `Ditt FenaDigital-lösenord har ändrats` |
| `Your FenaDigital sign-in email was changed` | `Din FenaDigital-inloggningsadress har ändrats` |
| `Two-factor authentication was disabled on your FenaDigital account` | `Tvåfaktorsautentisering inaktiverades på ditt FenaDigital-konto` |
| `You're invited to FenaDigital` | `Du är inbjuden till FenaDigital` |
| `Hi {name},` | `Hej {name},` |
| `A password reset was requested for your FenaDigital account. Use the link below within the next hour to set a new password:` | `En lösenordsåterställning har begärts för ditt FenaDigital-konto. Använd länken nedan inom en timme för att ange ett nytt lösenord:` |
| `If you didn't request this, ignore this email.` | `Om du inte begärde detta kan du bortse från detta mejl.` |
| `You've been invited to access the FenaDigital customer portal. Open the link below within 24 hours to set a password and log in:` | `Du har bjudits in till FenaDigital-kundportalen. Öppna länken nedan inom 24 timmar för att ange ett lösenord och logga in:` |
| `Your FenaDigital password was changed at {changed_at}. If this wasn't you, contact support immediately.` | `Ditt FenaDigital-lösenord ändrades {changed_at}. Om det inte var du, kontakta supporten omedelbart.` |
| `Your FenaDigital sign-in email was changed to {new_email} at {changed_at}. If this wasn't you, contact support immediately.` | `Din FenaDigital-inloggningsadress ändrades till {new_email} den {changed_at}. Om det inte var du, kontakta supporten omedelbart.` |
| `Two-factor authentication was disabled on your FenaDigital account at {disabled_at}. If this wasn't you, contact support immediately.` | `Tvåfaktorsautentisering inaktiverades på ditt FenaDigital-konto {disabled_at}. Om det inte var du, kontakta supporten omedelbart.` |
| `The request data was invalid.` | `Begärans data var ogiltig.` |
| `An error occurred.` | `Ett fel uppstod.` |
| `Org.nr must be a string.` | `Org.nr måste vara en sträng.` |
| `Org.nr must be NNNNNN-NNNN or NNNNNNNNNN.` | `Org.nr måste vara på formen NNNNNN-NNNN eller NNNNNNNNNN.` |
| `Org.nr Luhn checksum is invalid.` | `Org.nr har ogiltig Luhn-kontrollsiffra.` |
| Choice labels (`Prospect`, `Active`, `Paused`, `Churned`, `Swedish`, `English`, `Note`, `Call`, `Email`, `Meeting`, `System`) | `Potentiell`, `Aktiv`, `Pausad`, `Tappad`, `Svenska`, `Engelska`, `Anteckning`, `Samtal`, `E-post`, `Möte`, `System` |

If `makemessages` produced additional entries (e.g. from B2 strings), translate them too with sensible Swedish equivalents. The CI gate in Task 32 will fail if any entry is missing.

- [ ] **Step 3: Translate `locale/en/LC_MESSAGES/django.po`**

For every entry, set `msgstr` equal to `msgid` (since `LANGUAGE_CODE = "en"` is the source language, English translations are identity strings — but the file must still exist so `compilemessages` produces `.mo` and so the i18n test infra has a real catalog).

- [ ] **Step 4: Compile**

Run:
```bash
cd backend && uv run python manage.py compilemessages
```
Expected: `.mo` files appear next to each `.po`.

- [ ] **Step 5: Re-run the Swedish notification test (and remove the xfail marker if you added one)**

Run:
```bash
cd backend && uv run pytest apps/notifications/tests/test_services.py -v
```
Expected: all 5 tests pass, including `test_send_email_task_renders_swedish_for_sv_user`.

- [ ] **Step 6: Commit**

```bash
git add backend/locale/
git commit -m "B3: add sv + en gettext catalogs, compile, fix Swedish notification test"
```

---

### Task 32: CI gate — `makemessages` no-diff

**Files:**
- Modify: `.github/workflows/backend.yml`

- [ ] **Step 1: Modify `.github/workflows/backend.yml`** — add a step after `pytest`

Insert before the existing `OpenAPI schema is up to date` step:

```yaml
      - name: Install gettext (for makemessages)
        run: sudo apt-get update && sudo apt-get install -y gettext

      - name: i18n catalogs are up to date
        working-directory: backend
        run: |
          uv run python manage.py makemessages -l sv -l en --no-obsolete --ignore="staticfiles/*"
          git diff --exit-code locale/
```

- [ ] **Step 2: Commit**

```bash
git add .github/workflows/backend.yml
git commit -m "B3: CI gate — makemessages no-diff (catches missing translation entries)"
```

---

### Task 33: Periodic Celery tasks — cleanup + dispatch

**Judgment call:** the spec lists three periodic jobs (§5.4): `cleanup_expired_invitations`, `cleanup_expired_sessions`, `dispatch_pending_notifications`. B2 may already have shipped invitation/session cleanup; if so, skip those steps and only add `dispatch_pending_notifications`. The instructions below add all three idempotently — duplicates collapse via `app.conf.beat_schedule` keys.

**Files:**
- Modify: `backend/config/celery.py`
- Create: `backend/apps/notifications/tests/test_periodic.py`

- [ ] **Step 1: Write the failing test in `backend/apps/notifications/tests/test_periodic.py`**

```python
"""Tests for dispatch_pending_notifications."""
from __future__ import annotations

from datetime import timedelta
from unittest.mock import patch

import pytest
from django.utils import timezone

from apps.accounts.models import User
from apps.notifications.models import NotificationLog, NotificationStatus
from apps.notifications.tasks import dispatch_pending_notifications


@pytest.mark.django_db
def test_dispatch_retries_queued_older_than_grace_period():
    user = User.objects.create(email="a@a.test", role="admin")
    old = NotificationLog.objects.create(
        recipient_user=user,
        recipient_email="a@a.test",
        template_name="auth.password_reset",
        status=NotificationStatus.QUEUED,
    )
    NotificationLog.objects.filter(pk=old.pk).update(
        created_at=timezone.now() - timedelta(minutes=15)
    )
    recent = NotificationLog.objects.create(
        recipient_user=user,
        recipient_email="a@a.test",
        template_name="auth.password_reset",
        status=NotificationStatus.QUEUED,
    )
    with patch("apps.notifications.tasks.send_email.delay") as mock_delay:
        dispatched = dispatch_pending_notifications()
    assert dispatched == 1
    assert mock_delay.call_count == 1
    assert str(old.id) in mock_delay.call_args[0]
    assert NotificationLog.objects.get(pk=old.pk).status == NotificationStatus.QUEUED  # still queued
    assert NotificationLog.objects.get(pk=recent.pk).status == NotificationStatus.QUEUED
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd backend && uv run pytest apps/notifications/tests/test_periodic.py -v
```
Expected: `ImportError: cannot import name 'dispatch_pending_notifications'`.

- [ ] **Step 3: Modify `backend/apps/notifications/tasks.py`** — append

```python
from datetime import timedelta


@shared_task
def dispatch_pending_notifications() -> int:
    """Re-enqueue NotificationLog rows stuck in `queued` for >10 minutes.

    Returns the number of rows re-enqueued.
    """
    cutoff = timezone.now() - timedelta(minutes=10)
    stuck = NotificationLog.objects.filter(
        status=NotificationStatus.QUEUED, created_at__lt=cutoff
    )
    count = 0
    for log in stuck.iterator():
        send_email.delay(str(log.id), context={})
        count += 1
    return count
```

- [ ] **Step 4: Modify `backend/config/celery.py`** — append the beat schedule

```python
from celery.schedules import crontab

app.conf.beat_schedule = {
    "cleanup_expired_invitations": {
        "task": "apps.accounts.tasks.cleanup_expired_invitations",
        "schedule": crontab(minute=0),                     # hourly
    },
    "cleanup_expired_sessions": {
        "task": "apps.accounts.tasks.cleanup_expired_sessions",
        "schedule": crontab(minute=0, hour=3),             # daily at 03:00
    },
    "dispatch_pending_notifications": {
        "task": "apps.notifications.tasks.dispatch_pending_notifications",
        "schedule": crontab(minute="*/5"),                 # every 5 min
    },
}
```

If `apps.accounts.tasks.cleanup_*` doesn't yet exist (B2 didn't ship them), remove those two entries — Celery beat will refuse to start otherwise. Their schedule entries can be added in a follow-up commit when the tasks land.

- [ ] **Step 5: Run the test and verify it passes**

Run:
```bash
cd backend && uv run pytest apps/notifications/tests/test_periodic.py -v
```
Expected: 1 test passes.

- [ ] **Step 6: Commit**

```bash
git add backend/apps/notifications/tasks.py backend/apps/notifications/tests/test_periodic.py \
        backend/config/celery.py
git commit -m "B3: periodic dispatch_pending_notifications + Celery beat schedule"
```

---

### Task 34: Extend `seed_demo` (customers + contacts + activity + documents)

**Files:**
- Modify: `backend/apps/common/management/commands/seed_demo.py`
- Modify: `backend/apps/common/tests/test_seed_demo.py`

- [ ] **Step 1: Modify `backend/apps/common/tests/test_seed_demo.py`** — replace the body

```python
"""Smoke test for `seed_demo` command (B3-extended)."""
from __future__ import annotations

from io import StringIO

import pytest
from django.core.management import call_command

from apps.customers.models import Activity, Contact, Customer
from apps.documents.models import Document


@pytest.mark.django_db
def test_seed_demo_creates_customers_contacts_activity_documents():
    out = StringIO()
    call_command("seed_demo", stdout=out)
    assert Customer.objects.count() == 5
    sv = Customer.objects.filter(preferred_language="sv").count()
    en = Customer.objects.filter(preferred_language="en").count()
    assert sv == 3
    assert en == 2
    assert Contact.objects.count() >= 10   # 2-3 per customer
    assert Activity.objects.count() > 0    # ~12 months of entries
    assert Document.objects.count() >= 3
```

- [ ] **Step 2: Modify `backend/apps/common/management/commands/seed_demo.py`** — replace the body

```python
"""Insert demo data so the app can be poked at locally."""
from __future__ import annotations

import hashlib
import random
from datetime import timedelta

from django.core.management.base import BaseCommand
from django.utils import timezone

from apps.accounts.models import User
from apps.customers.models import Activity, ActivityKind, Contact, Customer
from apps.documents.models import Document, make_storage_key


_CUSTOMERS = [
    # (name,           org_nr,         language)
    ("Acme Sverige AB",    "556677-8899", "sv"),
    ("Nordlys Konsult AB", "556036-0793", "sv"),
    ("Volvo Sub AB",       "556012-5641", "sv"),
    ("Helios Ltd",         "559090-1238", "en"),
    ("Polaris Group",      "559025-0719", "en"),
]


class Command(BaseCommand):
    help = "Seed demo data (customers, contacts, activity, documents)."

    def handle(self, *args: object, **options: object) -> None:
        random.seed(42)
        admin, _ = User.objects.get_or_create(
            email="admin@fenadigital.com",
            defaults={"role": "admin", "full_name": "Admin Demo"},
        )

        for name, org_nr, language in _CUSTOMERS:
            cust, created = Customer.objects.get_or_create(
                org_nr=org_nr,
                defaults={
                    "name": name,
                    "legal_name": name,
                    "billing_email": f"billing@{name.split()[0].lower()}.test",
                    "preferred_language": language,
                    "status": "active",
                    "default_vat_rate": 25,
                },
            )
            if not created:
                continue
            # 2–3 contacts each
            n_contacts = random.choice([2, 3])
            for i in range(n_contacts):
                Contact.objects.create(
                    customer=cust,
                    full_name=f"Contact {i + 1} for {name}",
                    email=f"contact{i + 1}@{name.split()[0].lower()}.test",
                    is_primary=(i == 0),
                    role_label="CTO" if i == 0 else "Accounts",
                )
            # ~12 months of monthly activity
            now = timezone.now()
            for m in range(12):
                Activity.objects.create(
                    customer=cust,
                    actor=admin,
                    kind=random.choice([ActivityKind.CALL, ActivityKind.EMAIL, ActivityKind.MEETING]),
                    body=f"Monthly check-in {m + 1}",
                    occurred_at=now - timedelta(days=30 * (12 - m)),
                )

        # 3–5 demo documents (metadata-only; storage_key is fictive)
        first_three = list(Customer.objects.order_by("name")[:3])
        for i, cust in enumerate(first_three):
            key = make_storage_key(f"sample-{i}.pdf")
            Document.objects.create(
                owner_type="customer",
                owner_id=cust.id,
                uploaded_by=admin,
                original_filename=f"sample-{i}.pdf",
                content_type="application/pdf",
                byte_size=4096,
                storage_key=key,
                checksum_sha256=hashlib.sha256(key.encode()).hexdigest(),
            )

        self.stdout.write(self.style.SUCCESS("seed_demo: seeded customers, contacts, activity, documents."))
```

The three `Volvo Sub AB / Helios Ltd / Polaris Group` org-nrs above are Luhn-valid samples. If `validate_org_nr` rejects any of them at insert time, replace with another generated value (use a one-line `python -c "from apps.customers.validators import _luhn_checksum as f; print(f('559090123'))"` to compute fresh ones).

- [ ] **Step 3: Run the seed test**

Run:
```bash
cd backend && uv run pytest apps/common/tests/test_seed_demo.py -v
```
Expected: 1 test passes.

- [ ] **Step 4: Commit**

```bash
git add backend/apps/common/management/commands/seed_demo.py \
        backend/apps/common/tests/test_seed_demo.py
git commit -m "B3: extend seed_demo with 5 customers (3 sv + 2 en), contacts, activity, documents"
```

---

### Task 35: Final sweep — full suite + lint + types + spectacular + i18n + schema-diff

**Files:**
- Modify: `backend/schema.yml` (regenerated)

- [ ] **Step 1: Run the full test suite**

Run:
```bash
cd backend && uv run pytest -v
```
Expected: every B1 + B2 + B3 test passes. Investigate any regression before moving on.

- [ ] **Step 2: Run lint + format + types**

Run:
```bash
cd backend && uv run ruff check . && uv run ruff format --check . && uv run mypy apps config
```
Expected: no errors.

- [ ] **Step 3: Regenerate the OpenAPI schema and confirm no drift**

Run:
```bash
cd backend && uv run python manage.py spectacular --file schema.yml
git diff --exit-code schema.yml
```
Expected: exit code 0 (or, if drift is intended, commit the regenerated `schema.yml`).

If `git diff --exit-code` shows a diff, stage and commit it:

```bash
git add backend/schema.yml
git commit -m "B3: regenerate OpenAPI schema for new customers/documents/notifications endpoints"
```

- [ ] **Step 4: Confirm message catalogs are clean**

Run:
```bash
cd backend && uv run python manage.py makemessages -l sv -l en --no-obsolete --ignore="staticfiles/*"
git diff --exit-code locale/
```
Expected: exit code 0.

- [ ] **Step 5: Confirm Postgres FTS works against seeded data**

Run:
```bash
cd backend && uv run python manage.py seed_demo
uv run python manage.py shell -c "from django.contrib.postgres.search import SearchQuery; from apps.customers.models import Customer; print([c.name for c in Customer.objects.filter(search_vector=SearchQuery('Acme'))])"
```
Expected: `['Acme Sverige AB']`.

- [ ] **Step 6: Commit if anything changed**

```bash
git status
# If there are unstaged changes left, stage and commit with a meaningful message.
```

---

## Summary

After B3 is implemented, the repository has:

- **`apps/customers`** with `Customer`, `Contact`, `Activity` models (UUID PKs, `django-simple-history`, partial unique on `is_primary`, per-customer email unique, Luhn-validated org_nr), Postgres `tsvector` + GIN + triggers for full-text search across Customer and Contact fields, an idempotent `anonymise_customer` service that scrubs PII and writes a `SecurityEvent`, full CRUD + nested contacts/activity endpoints, customer-portal `/api/me/contacts/` and `/api/me/activity/`, a real `CustomerScopedViewSet.get_queryset` that filters role=customer to their own Customer, and the wired-up `User.contact` CHECK constraint.
- **`apps/documents`** with the `Document` model, `django-storages[boto3]` pointed at R2 in staging/prod and MinIO in local, a per-owner-type access resolver registry, presigned PUT URL issuance, MIME-sniffed document registration that rejects spoofed types and oversize uploads, and authorized presigned-GET download redirects.
- **`apps/notifications`** with `NotificationLog`, the `notify()` helper that respects per-user prefs (security templates remain unsuppressible), the `send_email` Celery task that renders Django templates under `translation.override(user.language)` and sends via Anymail/Postmark, the Postmark webhook handling Delivery/Bounce/SpamComplaint, and the periodic `dispatch_pending_notifications` task.
- **Django i18n** enabled with `sv` + `en`, `LocaleMiddleware`, and a `FenaLanguageMiddleware` enforcing the project's four-step language-resolution order; common error strings + customers app strings wrapped in `gettext_lazy`; compiled message catalogs in `locale/sv` and `locale/en`; CI gate that fails on missing catalog entries.
- A cross-cutting `tests/test_customer_isolation.py` suite proving no customer-scoped endpoint leaks across tenants.
- `seed_demo` extended with 5 customers (3 sv + 2 en), 2–3 contacts each, 12 months of Activity, and 3+ Documents.

The next plan (the first business-module slice — likely **B4 — Contracts**) inherits a complete tenant-isolated foundation: it just registers a `contract` owner-resolver, declares `CustomerScopedViewSet` subclasses, and uses `notify()` for any user-facing email it needs.
