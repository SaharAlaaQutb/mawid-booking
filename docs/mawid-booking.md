# Mawid: Appointment Booking Platform for Clinics and Salons

**Software Requirements Specification (SRS)**

| | |
|---|---|
| Product | Mawid (موعد), repository `mawid-booking` |
| Version | 1.0 |
| Baseline | `main` at `63920c8`, plus the unmerged branches listed in section 2.4 |
| Languages | Arabic (RTL) and English (LTR) |

**How to read this document.** "Must" marks an MVP requirement, "should" a strong preference, "may" an option. Every requirement has a stable ID (for example `FR-BOOK-03`) that issues, pull requests and tests refer to. Status values are **Done** (on `main`), **Partial** (some of it is on `main`, or it has a known defect), **In review** (on an unmerged branch) and **Planned**. Work items are referenced by the ID at the start of the GitHub issue title, such as `MWD-04`.

---

## 1. Introduction

### 1.1 Purpose
This document defines what Mawid must do, how it is structured, and how each requirement is verified. It is the reference for implementation, review and acceptance.

### 1.2 Product summary
Mawid is a web application in which a small business (clinic, salon, barber, gym, tutor) publishes its services and working hours, and customers book free slots online without creating an account. Staff run their day from a calendar. Customers receive confirmation, reminder, reschedule and cancellation emails in the language they booked in.

### 1.3 Goals
1. A customer can book an appointment in four short steps on a phone, in Arabic or English.
2. Two customers can never hold the same staff member at the same time.
3. Customers can cancel or reschedule from a link, without an account or a phone call.
4. Staff can see and update their day on one screen.
5. The project demonstrates production practice: layered architecture, tests, CI/CD, accessibility and a live bilingual demo.

### 1.4 Scope
**In scope:** business settings, services, staff, working hours, time off, slot generation, booking, cancelling, rescheduling, email notifications, calendar invites, staff calendar and dashboard, Arabic/English with RTL, demo data, deployment to one server.

**Out of scope (future work):** online payment, SMS or WhatsApp delivery, native mobile apps, several businesses in one deployment, drag-and-drop rescheduling, recurring appointments, staff self-registration.

### 1.5 Definitions
| Term | Meaning |
|---|---|
| Slot | A start time at which a given service can be booked with at least one staff member |
| Buffer | Time reserved before or after a service, not shown to the customer |
| Lead time | Minimum time between now and the start of a bookable slot |
| Horizon | How many days ahead customers may book |
| Management link | Secret URL that lets a customer view, cancel or reschedule one booking |
| Active appointment | An appointment whose status is `pending` or `confirmed` |

---

## 2. Overall Description

### 2.1 Users
| Role | Signs in | Can do |
|---|---|---|
| Customer | No | Browse services and staff, book, manage own booking through the management link |
| Staff | Yes (email and password) | View own calendar, working hours and time off; update the status of own appointments |
| Owner | Yes | Everything staff can do, for all staff, plus manage services, staff, working hours, time off and settings |

A staff or owner account must be linked to an active staff record. Accounts are created by an administrator through Django admin.

### 2.2 Operating environment
- Browsers: latest two versions of Chrome, Edge, Firefox and Safari, including iOS Safari and Android Chrome.
- Server: Linux host with Docker Compose. One active business per deployment.
- PostgreSQL 16 is required outside unit tests, because double-booking protection relies on an exclusion constraint.

### 2.3 Technology
| Area | Choice |
|---|---|
| Backend | Python 3.12, Django 5.2, Django REST Framework, SimpleJWT, drf-spectacular, `uv` |
| Async | Celery worker and beat, Redis 7 |
| Database | PostgreSQL 16 with `btree_gist` |
| Frontend | React 18, TypeScript, Vite 6, React Router 7, TanStack Query 5, i18next |
| UI | Tailwind CSS, Radix primitives, lucide-react, React Hook Form and Zod |
| Infrastructure | Docker Compose, nginx, GitHub Actions, GHCR |
| Quality | ruff, mypy, pytest, factory_boy, ESLint, Prettier, Vitest, Testing Library, jest-axe, MSW, Playwright |

### 2.4 Implementation status
| Area | Status | Notes |
|---|---|---|
| Foundation, Compose dev stack, CI | Done | Backend and frontend jobs run on every pull request |
| Domain model, migrations, exclusion constraint | Done | |
| Availability engine and endpoint | Partial | Buffers of already booked appointments are ignored (`MWD-06`) |
| Booking, cancel, reschedule APIs | Partial | Staff name is returned in the wrong format (`MWD-04`); rescheduling a deactivated service returns 500 (`MWD-05`) |
| Staff calendar, catalog, schedule and settings APIs | Done | |
| Emails, reminders, `.ics` | Partial | Short-notice bookings get an immediate "reminder" that breaks the emailed link (`MWD-07`); email is sent inside the request (`MWD-09`) |
| Backend localization and error codes | Done | |
| Security settings, logging, request IDs | Done | |
| OpenAPI types and coverage gates | In review | Pull requests 16 and 17 (`MWD-02`) |
| Shared UI component set | In review | Branch `feat/fe-003-ui-components`, no pull request yet (`MWD-03`) |
| Frontend shell, login, language switcher | Done | |
| Customer booking wizard, manage page | Planned | Placeholder pages exist |
| Staff calendar, dashboard and admin screens | Planned | Placeholder dashboard exists |
| E2E tests, production images, deployment | Planned | Current Dockerfiles run development servers only |

The backend suite has 240 tests, with 92% overall coverage, 99% on `domain/` and 95% on `application/`. One test depends on today's date and now fails (`MWD-01`).

### 2.5 Assumptions and constraints
- Money is stored as an integer in minor units with an ISO 4217 currency code.
- Timestamps are stored in UTC and shown in the business time zone.
- Customers are identified by email address within the business.

---

## 3. Functional Requirements

### 3.1 Authentication and accounts (AUTH)
| ID | Requirement | Status |
|---|---|---|
| FR-AUTH-01 | Staff must sign in with email and password. The API returns a short-lived access token (15 minutes) and sets the refresh token (7 days) in an HttpOnly cookie limited to `/api/auth/`. | Done |
| FR-AUTH-02 | Refresh tokens must rotate on use, and the previous token must be blacklisted. Signing out must blacklist the current token and clear the cookie. | Done |
| FR-AUTH-03 | The web app must restore a session on reload, refresh an expired access token once without interrupting the user, and return to login when refresh fails. | Partial |
| FR-AUTH-04 | Accounts not linked to an active staff member must be refused access to staff endpoints. | Done |
| FR-AUTH-05 | A user must be able to save a preferred language that applies on every device. | Partial |

### 3.2 Business settings (BIZ)
| ID | Requirement | Status |
|---|---|---|
| FR-BIZ-01 | The public profile must expose name, address, phone, time zone, currency and default language. | Done |
| FR-BIZ-02 | Owners must be able to edit both-language names and addresses, phone, time zone, default language, currency, slot interval, lead time, horizon and cancellation window. Staff may only read settings. | API done, UI planned |
| FR-BIZ-03 | Limits: slot interval at least 5 minutes; horizon at least 1 day; time zone must be a valid IANA name; currency must have three letters. | Done |

### 3.3 Catalog (CAT)
| ID | Requirement | Status |
|---|---|---|
| FR-CAT-01 | Visitors must see active services with name, description, duration and price in their language. | API done, UI planned |
| FR-CAT-02 | Visitors must see active staff, optionally limited to those who provide a given service. | API done, UI planned |
| FR-CAT-03 | Owners must be able to create, edit and deactivate services, including duration, buffers, price, currency and sort order. Deleting deactivates, so that history is kept. | API done, UI planned |
| FR-CAT-04 | Owners must be able to create, edit and deactivate staff, set calendar colour and language, and assign services. | API done, UI planned |
| FR-CAT-05 | Both language names are required. Other texts fall back to the other language when one is empty. | Done |

### 3.4 Working hours and time off (SCH)
| ID | Requirement | Status |
|---|---|---|
| FR-SCH-01 | Owners must be able to define several shifts per weekday and staff member. Overlapping shifts are rejected. A shift may end at midnight (`00:00`). | API done, UI planned |
| FR-SCH-02 | Owners must be able to add, edit and remove time off with a start, an end and an optional reason. | API done, UI planned |
| FR-SCH-03 | Staff may read their own working hours and time off, and nobody else's. | Done |

### 3.5 Availability (AVL)
| ID | Requirement | Status |
|---|---|---|
| FR-AVL-01 | Free slots must equal working hours minus time off and active appointments, stepped by the slot interval. | Done |
| FR-AVL-02 | Buffers of the requested service **and** of existing appointments must stay free. Each slot must fit its shift including buffers. | Partial |
| FR-AVL-03 | Slots earlier than the lead time or beyond the horizon must not be offered. | Done |
| FR-AVL-04 | Slots must be correct across daylight-saving changes and for shifts ending at midnight. | Done |
| FR-AVL-05 | When no staff member is chosen, the response must list the staff available per slot and recommend the one with the fewest bookings that day, with ties broken by name. | Done |
| FR-AVL-06 | When a day has no slots, the response must include the next available date within 14 days, or `null`. | Done |

### 3.6 Booking lifecycle (BOOK)
| ID | Requirement | Status |
|---|---|---|
| FR-BOOK-01 | A customer must be able to book with service, staff (or "any"), start time, name and email, plus optional phone and notes. New bookings start as `pending`. | API done, UI planned |
| FR-BOOK-02 | Overlapping active appointments for one staff member must be impossible, enforced by a row lock, a service check and a database exclusion constraint. The loser of a race receives `slot_taken`. | Done |
| FR-BOOK-03 | Repeating a request with the same `Idempotency-Key` must return the original booking. Reusing a key for a different booking must return `idempotency_conflict`. | Done |
| FR-BOOK-04 | Price, currency, duration and customer language must be captured at booking time. | Done |
| FR-BOOK-05 | The management link must open the web app and show booking details. After cancellation or completion it must still show the final state, read-only, until the link expires 7 days after the start time. | Partial |
| FR-BOOK-06 | A customer must be able to cancel until the cancellation window (default 24 hours) begins. After that the page must say so and show the business phone number. | API done, UI planned |
| FR-BOOK-07 | A customer must be able to reschedule with the same service and staff within the same window. The old slot is released and the new one taken in one transaction. | Partial |
| FR-BOOK-08 | Status changes must follow section 5.3. Any other change returns `invalid_transition`. | Done |
| FR-BOOK-09 | Management tokens must be random and stored only as SHA-256 hashes. | Done |
| FR-BOOK-10 | Staff should be able to create a booking on a customer's behalf. It starts as `confirmed` and ignores the lead time, but never the overlap rules. | Planned |

### 3.7 Staff workspace (STF)
| ID | Requirement | Status |
|---|---|---|
| FR-STF-01 | Staff must see a day and week calendar. Owners see all staff and may filter; staff see only themselves. A request covers at most 62 days. | API done, UI planned |
| FR-STF-02 | Selecting an appointment must open a drawer with its details and only the status actions allowed by section 5.3. | Planned |
| FR-STF-03 | Cancelling must ask for confirmation and accept an optional reason. Staff may cancel inside the cancellation window. | API done, UI planned |
| FR-STF-04 | The dashboard must show today's appointments in order, the next appointment, and counts by status. | Planned |
| FR-STF-05 | Navigation must show only the sections the role can use, and must work on small screens, including sign-out. | Partial |

### 3.8 Notifications (NTF)
| ID | Requirement | Status |
|---|---|---|
| FR-NTF-01 | Booking, rescheduling and cancelling must each send one email in the customer's language, in HTML and plain text. | Done |
| FR-NTF-02 | A reminder must be sent 24 hours before the start. Bookings made less than 24 hours ahead get no reminder. | Partial |
| FR-NTF-03 | Each reminder must be sent at most once. Failures are retried up to 3 times, then marked `failed`. Reminders of inactive appointments are cancelled. | Done |
| FR-NTF-04 | A link in an earlier email must keep working after a later email is sent for the same booking. | Planned |
| FR-NTF-05 | Email must be sent by a worker after the transaction commits, so a slow or failing mail server never delays or fails a booking. | Planned |
| FR-NTF-06 | A customer must be able to download an `.ics` invite in their language, whose link opens the web app. | Partial |

### 3.9 Internationalization (I18N)
| ID | Requirement | Status |
|---|---|---|
| FR-I18N-01 | Every screen, validation message, email and invite must be available in Arabic and English. | Partial |
| FR-I18N-02 | The web app must choose the language in this order: `?lang=`, saved choice, staff profile, browser, default. | Partial |
| FR-I18N-03 | Switching language must not reload the page or lose booking progress, and must persist across reloads. | Partial |
| FR-I18N-04 | The API must choose the language in this order: `?lang=`, `Accept-Language`, staff profile, default. The web app must send its active language explicitly. | Partial |
| FR-I18N-05 | Translation files must have identical keys. CI fails on missing, extra, fuzzy or untranslated entries. | Done |
| FR-I18N-06 | Dates, times, numbers and currency must be formatted with `Intl` in the web app and with Django formats in emails. | Done |

---

## 4. Interface Requirements

### 4.1 REST API
The OpenAPI schema at `/api/schema/` is the authoritative contract; interactive documentation is at `/api/docs/`.

| Method | Path | Access | Purpose |
|---|---|---|---|
| GET | `/health` | Public | Database and Redis status; 503 when either is down |
| POST | `/api/auth/token/` | Public | Sign in |
| POST | `/api/auth/refresh/` | Cookie | Rotate refresh token, return access token |
| POST | `/api/auth/logout/` | Cookie | Sign out |
| GET | `/api/auth/me/` | Staff | Current user |
| PATCH | `/api/auth/me/` | Staff | Update full name and preferred language (**planned**, `MWD-10`) |
| GET | `/api/business/` | Public | Business profile |
| GET, PATCH | `/api/settings/` | Staff read, owner write | Business settings |
| GET, POST | `/api/services/` | Public read, owner write | List or create services |
| GET, PATCH, DELETE | `/api/services/{id}/` | Staff read, owner write | One service; DELETE deactivates |
| GET, POST | `/api/staff/?service=` | Public read, owner write | List or create staff |
| GET, PATCH, DELETE | `/api/staff/{id}/` | Staff read, owner write | One staff member; DELETE deactivates |
| GET | `/api/availability/?service=&staff=&date=` | Public | Free slots for a day |
| POST | `/api/appointments/` | Public | Create a booking; accepts `Idempotency-Key` |
| GET | `/api/appointments/manage/{token}/` | Link | View a booking |
| POST | `/api/appointments/manage/{token}/cancel` | Link | Cancel |
| POST | `/api/appointments/manage/{token}/reschedule` | Link | Reschedule |
| GET | `/api/appointments/manage/{token}/ics` | Link | Calendar invite |
| PATCH | `/api/appointments/{id}/status/` | Staff | Confirm, complete, no-show, cancel |
| GET | `/api/calendar/?from=&to=&staff=` | Staff | Calendar |
| POST | `/api/calendar/appointments/` | Staff | Staff-created booking (**planned**, `MWD-24`) |
| GET, POST | `/api/working-hours/?staff=` | Staff read, owner write | Shifts |
| GET, PATCH, DELETE | `/api/working-hours/{id}/` | Staff read, owner write | One shift |
| GET, POST | `/api/time-off/?staff=` | Staff read, owner write | Time off |
| GET, PATCH, DELETE | `/api/time-off/{id}/` | Staff read, owner write | One time-off entry |

Signed-in users receive both-language fields from the catalog endpoints; anonymous visitors receive text in the resolved language.

### 4.2 Errors
Every error has the same shape. `code` is stable and language-neutral; `detail` is translated.

```json
{ "code": "slot_taken", "detail": "هذا الموعد لم يعد متاحاً", "fields": {}, "request_id": "..." }
```

| Code | HTTP | Meaning |
|---|---|---|
| `validation_error` | 400 | Invalid input; see `fields` |
| `date_outside_horizon` | 400 | Date is beyond the booking horizon |
| `invalid_range` | 400 | Calendar range is reversed or too long |
| `authentication_required`, `refresh_required` | 401 | Sign-in needed |
| `permission_denied` | 403 | Role or ownership does not allow the action |
| `not_found`, `service_not_available`, `appointment_not_found` | 404 | Missing or inactive resource |
| `staff_not_available` | 404, or 422 when booking | Staff member missing, inactive or not offering the service |
| `management_link_invalid` | 404 | Unknown or expired link |
| `slot_taken`, `idempotency_conflict`, `cancellation_not_allowed`, `invalid_transition`, `conflict` | 409 | Conflict with current state |
| `slot_unavailable` | 422 | The time is not an offered slot |
| `throttled` | 429 | Rate limit reached |
| `server_error` | 500 | Unexpected failure |
| `business_not_configured` | 503 | No active business exists |

### 4.3 External interfaces
SMTP for outgoing email (Mailpit in development) and iCalendar (RFC 5545) for invites.

---

## 5. Data Requirements

### 5.1 Entities
```mermaid
erDiagram
    USER |o--o| STAFF : "signs in as"
    BUSINESS ||--o{ SERVICE : offers
    BUSINESS ||--o{ STAFF : employs
    BUSINESS ||--o{ CUSTOMER : serves
    BUSINESS ||--o{ APPOINTMENT : owns
    STAFF ||--o{ STAFF_SERVICE : provides
    SERVICE ||--o{ STAFF_SERVICE : "provided by"
    STAFF ||--o{ WORKING_HOURS : works
    STAFF ||--o{ TIME_OFF : takes
    STAFF ||--o{ APPOINTMENT : performs
    SERVICE ||--o{ APPOINTMENT : "booked as"
    CUSTOMER ||--o{ APPOINTMENT : books
    APPOINTMENT ||--o{ REMINDER : schedules
    APPOINTMENT |o--o{ APPOINTMENT : "rescheduled from"
```

### 5.2 Integrity rules
| Rule | Enforced by |
|---|---|
| No overlapping active appointments per staff member | PostgreSQL exclusion constraint on `tstzrange(starts_at, ends_at, '[)')` |
| End is after start (appointments, time off, shifts) | Check constraints |
| One customer per email and business | Unique constraint; email is stored lower-case |
| One idempotency key per business | Partial unique constraint |
| One reminder of each kind per appointment | Unique constraint |
| Referenced services, staff and customers cannot be deleted | `PROTECT` foreign keys |

Entities use UUID primary keys. The default reminder lead and token lifetime are constants in the application and domain layers.

### 5.3 Appointment states
```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> confirmed
    pending --> cancelled
    pending --> no_show
    confirmed --> completed
    confirmed --> cancelled
    confirmed --> no_show
    completed --> [*]
    cancelled --> [*]
    no_show --> [*]
```
Rescheduling cancels the old appointment and creates a new `pending` one linked by `rescheduled_from`.

---

## 6. Architecture

### 6.1 Backend layers
```text
presentation/   DRF views and serializers (thin, no business logic)
application/    use cases: BookingService, BookingManagementService, AvailabilityService, ...
domain/         entities, value objects, policies, state transitions, Protocols
infrastructure/ Django ORM repositories, email senders, renderers, probes
container.py    composition root
```
Django apps: `core`, `accounts`, `businesses`, `catalog`, `scheduling`, `bookings`, `notifications`.

Dependencies point inward: `presentation -> application -> domain`, and `infrastructure` implements domain Protocols. Services receive collaborators through `__init__`; views obtain services from `container.py`; tests pass fakes. Simple owner CRUD (catalog, working hours, time off, settings) deliberately uses DRF model serializers directly, because it has no rules beyond model validation.

### 6.2 SOLID mapping
| Principle | Where |
|---|---|
| Single responsibility | `SlotGenerator`, `BookingService` and `ReminderService` each have one job |
| Open/closed | A new cancellation rule is a new `CancellationPolicy` |
| Liskov substitution | Email, console and fake `NotificationSender` are interchangeable |
| Interface segregation | Separate repository Protocols per aggregate |
| Dependency inversion | Services depend on Protocols; `container.py` chooses implementations |

### 6.3 Frontend
Feature folders under `src/features/` and shared code under `src/shared/`. Hooks hold logic and components present it. The API client, authentication and locale are injected through React context, so tests can replace them. TypeScript types are generated from the OpenAPI schema.

### 6.4 Runtime
```mermaid
flowchart LR
    Browser --> Nginx[nginx: TLS, SPA, proxy]
    Nginx --> API[Gunicorn: Django]
    API --> DB[(PostgreSQL)]
    API --> Redis[(Redis)]
    Beat[Celery beat] --> Redis
    Worker[Celery worker] --> Redis
    Worker --> DB
    Worker --> SMTP
```

---

## 7. User Experience

### 7.1 Direction
Calm, trustworthy and friendly, with generous white space, soft teal accents and large tap targets. Booking must feel like four easy steps rather than a form.

### 7.2 Screens
| Audience | Screens |
|---|---|
| Customer (mobile-first) | Landing, service, staff, date and time, details, success, manage booking |
| Staff (desktop-first, responsive) | Login, today dashboard, calendar, appointment drawer |
| Owner | Services, staff, working hours, time off, settings |

### 7.3 Key flows
1. **Book:** landing, service, staff or "any available", date and time, details, confirm, success with "Add to calendar".
2. **Cancel or reschedule:** email link, summary, then cancel with confirmation or pick a new time.
3. **Daily use:** sign in, today, open an appointment, mark it completed, no-show or cancelled.

### 7.4 Wireframes
Date and time step, mobile:
```
+----------------------------+
| <  Choose a time      3/4  |
|----------------------------|
|  [ Mon ][ Tue ][ Wed ][Thu]|
|  Oct 26  27     28     29  |
|----------------------------|
|  Morning                   |
|  [09:00] [09:30] [10:00]   |
|  Afternoon                 |
|  [14:00] [14:30] [15:00]   |
|----------------------------|
|  Dr. Ahmed - Checkup 30min |
|  [        Continue       ] |
+----------------------------+
```
Staff calendar, desktop:
```
+------+----------------------------------------------+
| Nav  | Week of Oct 26   [Day|Week]  [+ New booking] |
|      |----------------------------------------------|
| Cal  |      Mon    Tue    Wed    Thu    Fri          |
| Svc  | 09:00 [Ali] [    ] [Sara]                     |
| Staff| 10:00 [    ] [Omar] [    ]                    |
| Sett | (click block -> drawer with details)          |
+------+----------------------------------------------+
```

### 7.5 States
| State | Behaviour |
|---|---|
| Loading | Skeleton slots and rows, not spinners |
| Empty | "No free times on this day" with a button to the next available date |
| Slot taken | Friendly message and refreshed slots; service, staff and details are kept |
| Validation | Inline on blur, in the active language |
| Destructive action | Always confirmed in a dialog |
| Success | Toast and a summary screen |
| Time zone | The business time zone is always named next to times |

### 7.6 Design tokens
Defined in `frontend/src/app/styles.css`:
```css
:root {
  --color-primary: #0f766e;   --color-primary-hover: #115e59;  --color-accent: #14b8a6;
  --color-bg: #f8fafc;        --color-surface: #ffffff;        --color-text: #0f172a;
  --color-muted: #64748b;     --color-border: #e2e8f0;
  --color-success: #16a34a;   --color-warning: #d97706;        --color-danger: #dc2626;
  --radius: 12px;             --space: 8px;
  --font-sans: "Cairo", "Inter", system-ui, sans-serif;
}
```
A dark theme overrides the background, surface, text, border and muted tokens. Type scale: 12, 14, 16, 20, 24, 32. Transitions last 150 to 200 ms and respect `prefers-reduced-motion`.

### 7.7 Layout
Below 640px the customer flow is a single column. Above 1024px the staff area uses a sidebar and a drawer. Every screen must work at 360px, 768px and 1280px.

### 7.8 RTL
Use logical CSS properties; mirror arrows and chevrons but not clocks or logos; keep phone numbers in LTR runs; never build sentences by joining translated fragments.

---

## 8. Non-Functional Requirements

| ID | Requirement | Verified by |
|---|---|---|
| NFR-PERF-01 | Availability for one day and up to 10 staff responds within 300 ms (95th percentile) on the demo server | Timed check against seeded data |
| NFR-PERF-02 | Largest Contentful Paint is under 2.5 s on a simulated mid-range phone | Lighthouse CI |
| NFR-SEC-01 | Production uses HTTPS only, HSTS, secure cookies, and explicit CORS and CSRF origins | `test_security_settings.py`, deploy check |
| NFR-SEC-02 | Rate limits: 60/min anonymous, 120/min signed in, 20/min on booking endpoints, shared across all processes | API test; shared Redis cache (`MWD-32`) |
| NFR-SEC-03 | Responses containing personal data send `Cache-Control: no-store`; secrets and tokens are never logged | Tests and review |
| NFR-REL-01 | A failed email never fails or delays a booking | Service and API tests |
| NFR-REL-02 | Database backups run daily and a restore has been rehearsed | Runbook |
| NFR-OBS-01 | Logs are structured JSON in production with a request ID that is also returned as `X-Request-ID` | `test_request_logging.py` |
| NFR-A11Y-01 | WCAG 2.1 AA: 4.5:1 contrast, visible focus, full keyboard use, labelled fields, `aria-live` for availability, 44px targets | jest-axe, axe in Playwright, Lighthouse of at least 90 |
| NFR-MNT-01 | Coverage of at least 85% overall and 95% on `domain/` and `application/` | CI gate |
| NFR-MNT-02 | ruff, mypy, ESLint, Prettier and `tsc` pass, and the committed OpenAPI schema matches the code | CI gate |
| NFR-I18N-01 | Adding a language needs configuration and translation files, plus columns for bilingual business data | README guide |

---

## 9. Verification

| Level | Scope |
|---|---|
| Unit | Slot generator, policies, transitions, tokens, `LocalizedText`, formatters |
| Application | Use cases with fakes and a fixed clock |
| Integration | Repositories, API and concurrency tests on real PostgreSQL |
| Component | Each UI component and screen state with a mocked API, plus jest-axe |
| End to end | Booking, switching language mid-booking, cancelling, staff completing an appointment |
| Visual | Playwright screenshots in English and Arabic at 360, 768 and 1280px |

Tests must not depend on the current date: use the injected `Clock` or `freezegun`.

---

## 10. Delivery

**Pipeline.** Pull requests run lint, type checks, tests, coverage, schema and translation checks. A merge to `main` builds images, pushes them to GHCR, deploys over SSH, runs migrations and runs a smoke test, with rollback to the previous image on failure.

**Milestones**
| Milestone | Outcome | Issues |
|---|---|---|
| M1 Stabilise the backend | Green `main`, open branches merged, known defects fixed | `MWD-01` to `MWD-10` |
| M2 Customer booking | A customer can book, cancel and reschedule in the browser | `MWD-11` to `MWD-19` |
| M3 Staff workspace | Staff and owners can run the business in the browser | `MWD-20` to `MWD-28` |
| M4 Quality | i18n, accessibility and E2E gates are in place | `MWD-29` to `MWD-31` |
| M5 Delivery | Public bilingual demo | `MWD-32` to `MWD-35` |

**Acceptance.** The MVP is accepted when every "must" requirement is Done, CI is green, a live HTTPS demo with published demo credentials exists, and the README contains an architecture diagram, English and Arabic screenshots and a short recording of the booking flow.

---

## 11. Traceability

| Requirements | Issues |
|---|---|
| FR-AUTH | MWD-10, MWD-11, MWD-20 |
| FR-BIZ | MWD-12, MWD-28 |
| FR-CAT | MWD-14, MWD-25, MWD-26 |
| FR-SCH | MWD-27 |
| FR-AVL | MWD-06, MWD-15 |
| FR-BOOK | MWD-04, MWD-05, MWD-08, MWD-13 to MWD-19, MWD-24 |
| FR-STF | MWD-20 to MWD-23 |
| FR-NTF | MWD-07, MWD-08, MWD-09, MWD-17 |
| FR-I18N | MWD-03, MWD-10, MWD-11, MWD-29 |
| NFR | MWD-01, MWD-02, MWD-30 to MWD-35 |
