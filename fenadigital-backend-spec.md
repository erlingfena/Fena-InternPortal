# FenaDigital Backend — Technical Specification

## 1. Overview

FenaDigital (FenaDigital.com) is an app development and IT consulting firm. This document specifies the backend system used to run the business: managing customers, projects, time, support, contracts and invoicing, plus a customer-facing support/portal layer served through the same API.

The deliverable is a backend application (API + data layer + business logic). An optional admin UI and customer portal frontend may consume the API but are out of scope unless agreed.

## 2. Goals

- Single source of truth for customers, projects, time, contracts and invoices.
- Let customers self-serve support tickets and view their projects, invoices and contracts.
- Turn billable time into invoices with minimal manual work.
- Give the team visibility into utilization, outstanding invoices and project profitability.
- Comply with Swedish business norms (SEK, moms) and GDPR.

## 3. Users & roles

| Role | Description | Access |
|------|-------------|--------|
| `admin` | Owner/operations | Full access |
| `consultant` | Employee delivering work | Projects, time, tickets, customers; no admin/billing settings |
| `customer` | External client contact | Only their own projects, tickets, invoices and contracts |

Authentication, password reset, and role-based permissions are required. Customer data isolation must be enforced on every endpoint — a customer must never be able to read another customer's data.

## 4. Functional requirements

### 4.1 Customers (CRM)
- Company record: name, org.nr, billing address, status.
- One or more contacts per customer (name, email, phone); one marked primary.
- Notes and an activity history/timeline per customer.

### 4.2 Contracts
- Per-customer contracts: type, scope, start/end dates, value, status.
- Renewal/expiry dates surfaced with reminders.
- Signed document attachment.
- Support for recurring/retainer contracts (e.g. monthly maintenance).

### 4.3 Projects & tasks
- Project belongs to a customer; has status (active / on hold / done), budget, deadline.
- Team members assigned to projects.
- Tasks/milestones within a project, each with status and assignee.
- Project view of hours logged vs budget.

### 4.4 Time tracking
- Time entries against a project (optionally a task): user, date, duration, description.
- Billable vs non-billable flag with an hourly rate (per user or per project).
- Entries can be approved/locked before invoicing.
- Reports: hours per project, per consultant, billable utilization.

### 4.5 Support / ticketing
- Customers create tickets via the portal: subject, description, attachments, priority.
- Lifecycle: `open → in progress → waiting → resolved → closed`.
- Tickets assignable to consultants; internal notes kept separate from customer-visible replies.
- Phone support: staff can log a ticket on a customer's behalf from a phone call, tagged as phone-originated, with call notes.
- Basic SLA tracking (first-response / resolution time) and email notifications on updates.
- A ticket links to a customer and optionally a project.

### 4.6 Invoicing & billing
- Invoices generated from approved billable time entries and/or fixed-price project amounts.
- Recurring invoices for retainer/maintenance contracts.
- Invoice contains line items (quantity, rate, VAT), totals, and status (draft / sent / paid / overdue).
- Payment tracking and automated overdue reminders.
- PDF export.

### 4.7 Expenses / project costs
- Costs logged against a project (third-party services, licenses, subcontractors).
- Feeds project profitability: revenue vs (hours cost + expenses).

### 4.8 Documents
- File attachments on customers, contracts, projects and tickets.

### 4.9 Dashboards & reporting
- Internal: revenue, outstanding invoices, billable hours, utilization, open tickets, project profitability.
- Customer portal: their projects, tickets, invoices and contracts.

### 4.10 Notifications
- Email notifications for ticket updates, invoice sent/overdue, and contract renewals.

## 5. Data model (proposed core entities)

- **User** — id, name, email, role, hourly_rate (nullable), auth fields.
- **Customer** — id, name, org_nr, billing_address, status.
- **Contact** — id, customer_id, name, email, phone, is_primary.
- **Contract** — id, customer_id, type, scope, value, start_date, end_date, status, is_recurring, document_ref.
- **Project** — id, customer_id, name, status, budget, deadline.
- **ProjectMember** — project_id, user_id.
- **Task** — id, project_id, title, status, assignee_id.
- **TimeEntry** — id, user_id, project_id, task_id (nullable), date, minutes, description, billable, rate, status (draft/approved/invoiced).
- **Ticket** — id, customer_id, project_id (nullable), subject, description, priority, status, origin (portal/phone), assignee_id, sla fields.
- **TicketMessage** — id, ticket_id, author_id, body, visibility (internal/customer).
- **Invoice** — id, customer_id, status, issue_date, due_date, vat_rate, totals.
- **InvoiceLine** — id, invoice_id, description, quantity, unit_price, source_ref (time entry / fixed amount).
- **Expense** — id, project_id, description, amount, date, category.
- **Document** — id, owner_type, owner_id, file_ref.
- **AuditLog** — id, actor_id, action, entity_type, entity_id, timestamp.

Final schema to be confirmed before implementation.

## 6. Non-functional requirements

- **Localization:** currency in SEK; VAT (moms) default 25%, configurable; org.nr support.
- **GDPR:** data minimization; export and delete a customer's personal data on request; audit log of access/changes.
- **API:** clean, documented REST (or GraphQL).
- **Security:** auth on every endpoint; strict customer data isolation; input validation; safe file handling.
- **Testing:** automated tests covering each module.
- **Seed data:** realistic seed data (Swedish company names, SEK amounts) for immediate local testing.

## 7. Out of scope (initial version)

- Frontend UI (unless explicitly added).
- Native mobile apps.
- Direct bookkeeping/ERP integration (e.g. Fortnox) — design invoices so this can be added later.
- Payment gateway integration — track payment status only for now.

## 8. Open decisions (resolve before build)

- Tech stack and database.
- API only, or include a minimal admin UI?
- Hosting/deployment target.
- Email provider for notifications.
- Whether rates live on the user, the project, or both.

## 9. Suggested build order

1. Auth, users, roles.
2. Customers + contacts.
3. Projects + tasks.
4. Time tracking.
5. Tickets (incl. phone-logged).
6. Contracts.
7. Invoicing + expenses.
8. Dashboards, reporting, notifications.

Propose the architecture and confirm the data model before implementing. Build one module at a time with tests; flag assumptions as they arise.
