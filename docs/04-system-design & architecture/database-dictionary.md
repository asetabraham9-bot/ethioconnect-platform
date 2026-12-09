# EthioConnect Database Dictionary

**Document ID:** EC-DB-003  
**Version:** 0.1  
**Status:** Initial Design  
**Project:** EthioConnect  
**Database:** PostgreSQL (Neon)  
**ORM:** Prisma  
**File:** `docs/04-system-design/database-dictionary.md`

---

## 1. Purpose

This document defines the logical database structure of EthioConnect.

It specifies:

- Database tables and their purposes.
- Column names and PostgreSQL data types.
- Primary and foreign keys.
- Required and optional attributes.
- Default values.
- Unique constraints.
- Relationships.
- Important implementation notes.

All timestamps use PostgreSQL `TIMESTAMPTZ` to preserve timezone-aware values.

UUIDs are used as primary identifiers.

Database naming convention:

- Tables: `snake_case`, plural.
- Columns: `snake_case`.
- Primary keys: `id`.
- Foreign keys: descriptive names ending in `_id`.
- Timestamps: `created_at`, `updated_at`, where applicable.

## 2. Common Data Type Standards

| PostgreSQL type | Purpose |
|---|---|
| UUID | Primary and foreign identifiers |
| VARCHAR(n) | Limited-length text |
| TEXT | Long text |
| BOOLEAN | True/false values |
| INTEGER | Whole-number values |
| BIGINT | Large integer values |
| NUMERIC(12,2) | Financial amounts |
| TIMESTAMPTZ | Timezone-aware timestamps |
| DATE | Calendar dates |
| JSONB | Structured flexible data |
| CHAR(3) | ISO-style currency code |

Financial amounts must use `NUMERIC`, not floating-point types.

JSONB is reserved for genuinely variable structured data, not ordinary relational attributes.

## 3. Identity and Access Management

### 3.1 users

**Purpose:** Central user account and participant profile.

| Column | PostgreSQL type | Nullable | Default / constraint |
|---|---|---|---|
| id | UUID | No | PK, generated UUID |
| full_name | VARCHAR(150) | No | |
| email | VARCHAR(255) | No | Unique, normalized |
| password_hash | VARCHAR(255) | Yes | Null for OAuth-only accounts |
| phone | VARCHAR(30) | Yes | |
| profile_photo_url | TEXT | Yes | |
| institution | VARCHAR(200) | Yes | |
| professional_info | TEXT | Yes | |
| platform_role | VARCHAR(30) | No | PARTICIPANT |
| account_status | VARCHAR(30) | No | ACTIVE |
| email_verified_at | TIMESTAMPTZ | Yes | |
| deleted_at | TIMESTAMPTZ | Yes | |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |
| updated_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |

**Constraints:**

- Primary key: `id`.
- Unique: normalized `email`.
- `platform_role`: PARTICIPANT, ADMIN.
- `account_status`: ACTIVE, SUSPENDED, DEACTIVATED.
- A suspended user cannot perform protected platform operations.
- `deleted_at` supports account-deletion processing and anonymization.

Email normalization should be performed consistently before insertion. A case-insensitive unique index can be used if the implementation does not store normalized email separately.

### 3.2 oauth_accounts

**Purpose:** External authentication provider accounts linked to users.

| Column | PostgreSQL type | Nullable | Default / constraint |
|---|---|---|---|
| id | UUID | No | PK |
| user_id | UUID | No | FK → users.id |
| provider | VARCHAR(30) | No | GOOGLE or GITHUB |
| provider_account_id | VARCHAR(255) | No | |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |
| updated_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |

**Constraints:**

- Unique: `(provider, provider_account_id)`.
- Foreign key: `user_id`.
- Index: `user_id`.

OAuth access and refresh tokens should not be stored unless a required integration explicitly needs them. Any stored provider credentials must be encrypted and protected.

### 3.3 organizations

**Purpose:** Stores organization profiles and platform verification information.

| Column | PostgreSQL type | Nullable | Default / constraint |
|---|---|---|---|
| id | UUID | No | PK |
| name | VARCHAR(200) | No | |
| slug | VARCHAR(220) | No | Unique |
| category | VARCHAR(50) | No | |
| description | TEXT | Yes | |
| logo_url | TEXT | Yes | |
| website | TEXT | Yes | |
| contact_email | VARCHAR(255) | Yes | |
| contact_phone | VARCHAR(30) | Yes | |
| address | TEXT | Yes | |
| verification_status | VARCHAR(40) | No | UNVERIFIED |
| account_status | VARCHAR(30) | No | ACTIVE |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |
| updated_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |

**Category candidates:**

- UNIVERSITY
- COLLEGE
- GOVERNMENT
- NGO
- PRIVATE_TRAINING_CENTER
- PRIVATE_COMPANY
- COMMUNITY_ORGANIZATION
- PROFESSIONAL_ASSOCIATION
- OTHER

**Verification status candidates:**

- UNVERIFIED
- PENDING
- UNDER_REVIEW
- RETURNED_FOR_CORRECTION
- VERIFIED
- REJECTED

**Account status candidates:**

- ACTIVE
- SUSPENDED
- DEACTIVATED

Verification and account status are independent.

An organization can be verified but suspended.

### 3.4 organization_memberships

**Purpose:** Connects users to organizations and defines their organization-specific roles.

| Column | PostgreSQL type | Nullable | Default / constraint |
|---|---|---|---|
| id | UUID | No | PK |
| organization_id | UUID | No | FK → organizations.id |
| user_id | UUID | No | FK → users.id |
| role | VARCHAR(40) | No | |
| status | VARCHAR(30) | No | ACTIVE |
| joined_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |
| removed_at | TIMESTAMPTZ | Yes | |

**Allowed roles:**

- OWNER
- ADMINISTRATOR
- EVENT_MANAGER
- FINANCE_MANAGER
- PARTICIPANT_COORDINATOR

**Membership status:**

- ACTIVE
- SUSPENDED
- REMOVED

**Constraints:**

- Unique `(organization_id, user_id)`.
- One active OWNER membership per organization.
- Index `(user_id, status)`.
- Index `(organization_id, status)`.

The single-owner rule requires a PostgreSQL partial unique index.

## 4. Organization Verification

### 4.1 verification_applications

**Purpose:** Represents an organization's continuing verification application.

| Column | PostgreSQL type | Nullable | Default / constraint |
|---|---|---|---|
| id | UUID | No | PK |
| organization_id | UUID | No | FK, Unique |
| status | VARCHAR(40) | No | DRAFT |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |
| updated_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |

One organization has one application record. Correction and resubmission create additional revisions.

### 4.2 verification_revisions

**Purpose:** Preserves each application submission and review cycle.

| Column | PostgreSQL type | Nullable | Default / constraint |
|---|---|---|---|
| id | UUID | No | PK |
| application_id | UUID | No | FK |
| revision_number | INTEGER | No | |
| status | VARCHAR(40) | No | |
| submitted_by_id | UUID | No | FK → users.id |
| reviewed_by_id | UUID | Yes | FK → users.id |
| feedback | TEXT | Yes | |
| submitted_at | TIMESTAMPTZ | Yes | |
| reviewed_at | TIMESTAMPTZ | Yes | |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |

**Constraints:**

- Unique `(application_id, revision_number)`.
- Index `(application_id, created_at)`.
- Submitted and reviewed states must be consistent.

### 4.3 verification_documents

**Purpose:** Stores verification document metadata and Cloudinary references.

| Column | PostgreSQL type | Nullable | Default / constraint |
|---|---|---|---|
| id | UUID | No | PK |
| revision_id | UUID | No | FK |
| document_type | VARCHAR(60) | No | |
| cloudinary_public_id | VARCHAR(255) | No | |
| file_url | TEXT | No | |
| file_name | VARCHAR(255) | No | |
| mime_type | VARCHAR(100) | Yes | |
| file_size_bytes | BIGINT | Yes | |
| uploaded_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |

**Constraints:**

- Index `revision_id`.
- Cloudinary public IDs should be unique where the storage lifecycle requires it.
- Document access must be restricted.

## 5. Event Management

### 5.1 events

**Purpose:** Stores training programs and event information.

| Column | PostgreSQL type | Nullable | Default / constraint |
|---|---|---|---|
| id | UUID | No | PK |
| organization_id | UUID | No | FK → organizations.id |
| created_by_id | UUID | No | FK → users.id |
| title | VARCHAR(250) | No | |
| slug | VARCHAR(270) | No | |
| description | TEXT | No | |
| objectives | TEXT | Yes | |
| agenda | TEXT | Yes | |
| event_type | VARCHAR(40) | No | |
| format | VARCHAR(20) | No | |
| status | VARCHAR(40) | No | DRAFT |
| approval_method | VARCHAR(20) | No | AUTOMATIC |
| is_paid | BOOLEAN | No | FALSE |
| price | NUMERIC(12,2) | No | 0 |
| currency | CHAR(3) | No | ETB |
| capacity | INTEGER | Yes | NULL = unlimited |
| registration_opens_at | TIMESTAMPTZ | Yes | |
| registration_closes_at | TIMESTAMPTZ | Yes | |
| cancellation_deadline | TIMESTAMPTZ | Yes | |
| starts_at | TIMESTAMPTZ | No | |
| ends_at | TIMESTAMPTZ | No | |
| timezone | VARCHAR(60) | No | Africa/Addis_Ababa |
| venue | TEXT | Yes | |
| online_url | TEXT | Yes | |
| cancellation_reason | TEXT | Yes | |
| cancelled_at | TIMESTAMPTZ | Yes | |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |
| updated_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |

**Constraints:**

- Unique `(organization_id, slug)`.
- `price >= 0`.
- `capacity IS NULL OR capacity > 0`.
- `ends_at > starts_at`.
- For free events, `price = 0`.
- For paid events, price must be greater than zero.
- Index `(organization_id, status)`.
- Index `(status, starts_at)`.
- Index `(registration_opens_at, registration_closes_at)`.

The database stores timestamps in UTC-aware form. The event timezone identifies the local timezone used when displaying event schedules and interpreting local scheduling input.

### 5.2 event_sessions

**Purpose:** Stores individual agenda sessions belonging to an event.

| Column | PostgreSQL type | Nullable | Default / constraint |
|---|---|---|---|
| id | UUID | No | PK |
| event_id | UUID | No | FK → events.id |
| title | VARCHAR(200) | No | |
| description | TEXT | Yes | |
| starts_at | TIMESTAMPTZ | No | |
| ends_at | TIMESTAMPTZ | No | |
| location | TEXT | Yes | |
| display_order | INTEGER | No | 0 |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |
| updated_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |

**Constraints:**

- `ends_at > starts_at`.
- Index `(event_id, display_order)`.

Attendance remains event-level, not session-level.

### 5.3 event_media

**Purpose:** Stores event media metadata and Cloudinary references.

| Column | PostgreSQL type | Nullable | Default / constraint |
|---|---|---|---|
| id | UUID | No | PK |
| event_id | UUID | No | FK → events.id |
| cloudinary_public_id | VARCHAR(255) | No | |
| file_url | TEXT | No | |
| media_type | VARCHAR(30) | No | |
| display_order | INTEGER | No | 0 |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |

Index: `(event_id, display_order)`.

## 6. Registration and Custom Questions

### 6.1 event_registrations

**Purpose:** Stores individual registration attempts.

| Column | PostgreSQL type | Nullable | Default / constraint |
|---|---|---|---|
| id | UUID | No | PK |
| event_id | UUID | No | FK → events.id |
| user_id | UUID | No | FK → users.id |
| status | VARCHAR(40) | No | |
| registered_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |
| approved_at | TIMESTAMPTZ | Yes | |
| reviewed_by_id | UUID | Yes | FK → users.id |
| rejection_reason | TEXT | Yes | |
| cancelled_at | TIMESTAMPTZ | Yes | |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |
| updated_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |

**Status candidates:**

- PENDING_APPROVAL
- PENDING_PAYMENT
- CONFIRMED
- REJECTED
- CANCELLED
- EXPIRED

A separate payment status is maintained in `payment_attempts`.

**Constraints:**

- No permanent unique constraint on `(event_id, user_id)`.
- Partial unique index prevents multiple active registrations for one user and event.
- Index `(event_id, status)`.
- Index `(user_id, registered_at)`.
- Index `(event_id, registered_at)`.

### 6.2 registration_questions

**Purpose:** Stores the current registration form questions for an event.

| Column | PostgreSQL type | Nullable | Default / constraint |
|---|---|---|---|
| id | UUID | No | PK |
| event_id | UUID | No | FK → events.id |
| question | TEXT | No | |
| question_type | VARCHAR(30) | No | |
| is_required | BOOLEAN | No | FALSE |
| options | JSONB | Yes | |
| display_order | INTEGER | No | 0 |
| is_active | BOOLEAN | No | TRUE |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |
| updated_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |

Question type candidates:

- SHORT_TEXT
- LONG_TEXT
- SINGLE_CHOICE
- MULTIPLE_CHOICE
- NUMBER
- DATE
- YES_NO

The backend validates that each question's options and submitted answer match its type.

### 6.3 registration_answers

**Purpose:** Stores answers with snapshots of the original registration questions.

| Column | PostgreSQL type | Nullable | Default / constraint |
|---|---|---|---|
| id | UUID | No | PK |
| registration_id | UUID | No | FK → event_registrations.id |
| question_id | UUID | Yes | FK → registration_questions.id |
| question_snapshot_key | UUID | No | |
| question_text_snapshot | TEXT | No | |
| question_type_snapshot | VARCHAR(30) | No | |
| options_snapshot | JSONB | Yes | |
| is_required_snapshot | BOOLEAN | No | |
| display_order_snapshot | INTEGER | No | |
| answer | JSONB | No | |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |

**Constraints:**

- Unique `(registration_id, question_snapshot_key)`.
- Index `registration_id`.
- A question may be removed from the active event form without destroying historical answers.
- Snapshot values are immutable after registration submission.

The `question_id` is nullable to allow historical answers to survive deletion of an original question definition when that deletion is permitted.

## 7. Capacity and Payment

### 7.1 seat_reservations

**Purpose:** Stores temporary and historical seat allocations.

| Column | PostgreSQL type | Nullable | Default / constraint |
|---|---|---|---|
| id | UUID | No | PK |
| registration_id | UUID | No | FK → event_registrations.id |
| status | VARCHAR(30) | No | ACTIVE |
| reserved_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |
| expires_at | TIMESTAMPTZ | No | |
| released_at | TIMESTAMPTZ | Yes | |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |
| updated_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |

Status candidates:

- ACTIVE
- CONSUMED
- EXPIRED
- RELEASED

**Constraints:**

- Index `(status, expires_at)`.
- Partial unique index for one active reservation per registration.
- `expires_at > reserved_at`.

### 7.2 payment_attempts

**Purpose:** Stores each payment checkout attempt for a registration.

| Column | PostgreSQL type | Nullable | Default / constraint |
|---|---|---|---|
| id | UUID | No | PK |
| registration_id | UUID | No | FK → event_registrations.id |
| provider | VARCHAR(30) | No | CHAPA |
| provider_reference | VARCHAR(255) | Yes | |
| provider_transaction_id | VARCHAR(255) | Yes | |
| amount | NUMERIC(12,2) | No | |
| currency | CHAR(3) | No | ETB |
| status | VARCHAR(30) | No | INITIATED |
| initiated_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |
| verified_at | TIMESTAMPTZ | Yes | |
| failure_reason | TEXT | Yes | |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |
| updated_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |

Status candidates:

- INITIATED
- PENDING
- SUCCESS
- FAILED
- EXPIRED
- RECONCILIATION_REQUIRED

**Constraints:**

- Index `(registration_id, created_at)`.
- Unique provider reference where populated.
- Unique provider transaction ID where populated.
- `amount > 0`.

### 7.3 payment_webhook_events

**Purpose:** Stores received provider webhook events for idempotent processing.

| Column | PostgreSQL type | Nullable | Default / constraint |
|---|---|---|---|
| id | UUID | No | PK |
| payment_attempt_id | UUID | Yes | FK → payment_attempts.id |
| provider | VARCHAR(30) | No | |
| provider_event_id | VARCHAR(255) | No | |
| event_type | VARCHAR(100) | No | |
| processing_status | VARCHAR(30) | No | RECEIVED |
| payload | JSONB | Yes | |
| received_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |
| processed_at | TIMESTAMPTZ | Yes | |
| error_message | TEXT | Yes | |

**Constraints:**

- Unique `(provider, provider_event_id)`.
- Index `(processing_status, received_at)`.
- Payload must not contain unnecessary sensitive data.

## 8. QR Tickets and Attendance

### 8.1 qr_tickets

**Purpose:** Stores one secure QR ticket for each confirmed registration.

| Column | PostgreSQL type | Nullable | Default / constraint |
|---|---|---|---|
| id | UUID | No | PK |
| registration_id | UUID | No | FK → event_registrations.id, Unique |
| token_hash | VARCHAR(255) | No | Unique |
| status | VARCHAR(30) | No | ACTIVE |
| issued_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |
| revoked_at | TIMESTAMPTZ | Yes | |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |

Status candidates:

- ACTIVE
- REVOKED

The original secret token must not be stored in plaintext.

### 8.2 attendance_records

**Purpose:** Stores successful event-level check-in records.

| Column | PostgreSQL type | Nullable | Default / constraint |
|---|---|---|---|
| id | UUID | No | PK |
| ticket_id | UUID | No | FK → qr_tickets.id, Unique |
| checked_in_by_id | UUID | No | FK → users.id |
| checked_in_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |
| check_in_method | VARCHAR(20) | No | QR_SCAN |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |

The unique ticket relationship prevents duplicate successful attendance records.

## 9. Notifications and Announcements

### 9.1 notifications

**Purpose:** Stores in-app notifications.

| Column | PostgreSQL type | Nullable | Default / constraint |
|---|---|---|---|
| id | UUID | No | PK |
| user_id | UUID | No | FK → users.id |
| type | VARCHAR(60) | No | |
| title | VARCHAR(200) | No | |
| message | TEXT | No | |
| related_entity_type | VARCHAR(40) | Yes | |
| related_entity_id | UUID | Yes | |
| read_at | TIMESTAMPTZ | Yes | |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |

Indexes:

- `(user_id, created_at)`.
- `(user_id, read_at)`.

The generic related-entity reference is validated in application services.

### 9.2 event_announcements

**Purpose:** Stores organization announcements associated with events.

| Column | PostgreSQL type | Nullable | Default / constraint |
|---|---|---|---|
| id | UUID | No | PK |
| organization_id | UUID | No | FK → organizations.id |
| event_id | UUID | No | FK → events.id |
| created_by_id | UUID | No | FK → users.id |
| title | VARCHAR(200) | No | |
| message | TEXT | No | |
| published_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |

The publishing service must verify that the organization owns the event and that the creator has permission to publish announcements.

## 10. Privacy and AI Usage

### 10.1 account_deletion_requests

**Purpose:** Tracks user account deletion requests.

| Column | PostgreSQL type | Nullable | Default / constraint |
|---|---|---|---|
| id | UUID | No | PK |
| user_id | UUID | No | FK → users.id |
| status | VARCHAR(30) | No | PENDING |
| reason | TEXT | Yes | |
| requested_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |
| processed_at | TIMESTAMPTZ | Yes | |
| processing_notes | TEXT | Yes | |

Status candidates:

- PENDING
- PROCESSING
- COMPLETED
- REJECTED

Only one unresolved deletion request should exist per user.

### 10.2 ai_usage_records

**Purpose:** Tracks AI feature consumption and operational usage.

| Column | PostgreSQL type | Nullable | Default / constraint |
|---|---|---|---|
| id | UUID | No | PK |
| user_id | UUID | Yes | FK → users.id |
| feature | VARCHAR(60) | No | |
| provider | VARCHAR(60) | No | |
| model | VARCHAR(100) | No | |
| input_tokens | INTEGER | Yes | |
| output_tokens | INTEGER | Yes | |
| status | VARCHAR(30) | No | |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP |

The system must not retain sensitive AI prompts or generated content here unless a separately approved feature requires it.

Indexes:

- `(user_id, created_at)`.
- `(provider, model, created_at)`.

## 11. Relationship Summary

| Parent | Child | Cardinality |
|---|---|---|
| users | oauth_accounts | 1:N |
| users | organization_memberships | 1:N |
| organizations | organization_memberships | 1:N |
| organizations | verification_applications | 1:1 |
| verification_applications | verification_revisions | 1:N |
| verification_revisions | verification_documents | 1:N |
| organizations | events | 1:N |
| events | event_sessions | 1:N |
| events | event_media | 1:N |
| events | event_registrations | 1:N |
| users | event_registrations | 1:N |
| events | registration_questions | 1:N |
| event_registrations | registration_answers | 1:N |
| event_registrations | seat_reservations | 1:N |
| event_registrations | payment_attempts | 1:N |
| payment_attempts | payment_webhook_events | 1:N |
| event_registrations | qr_tickets | 1:0..1 |
| qr_tickets | attendance_records | 1:0..1 |
| users | notifications | 1:N |
| users | account_deletion_requests | 1:N |
| users | ai_usage_records | 1:N |

## 12. Database Implementation Notes

### 12.1 Referential integrity

Foreign keys must be configured with deliberate deletion behavior.

Recommended defaults:

- `RESTRICT` for financial and registration history.
- `RESTRICT` for organizations with historical events and registrations.
- `CASCADE` only for dependent records that can safely be deleted together.
- `SET NULL` only where losing the relationship does not compromise historical meaning.

### 12.2 Timestamps

All application timestamps should be timezone-aware.

The application should use UTC internally and convert to the user's or event's configured timezone for presentation.

### 12.3 Monetary values

All monetary values use `NUMERIC(12,2)`.

Initial currency is ETB.

Never calculate payment totals using JavaScript floating-point arithmetic without an appropriate decimal or integer-minor-unit strategy.

### 12.4 Historical data

Registration snapshots, payment attempts, payment webhook records and verification revisions must preserve their historical meaning.

Deleting a current question or editing an event must not rewrite previous registrations.

### 12.5 Indexing

Indexes should be created for:

- Foreign keys used in joins.
- Frequently filtered status columns.
- Event discovery queries.
- Registration lookup.
- Payment reconciliation.
- Reservation expiration processing.
- Unread notification queries.

Avoid adding indexes to every column without considering actual query patterns.

### 12.6 Prisma compatibility

The dictionary defines the logical database contract.

The eventual Prisma schema must reflect it while accounting for PostgreSQL-specific features that require custom migrations, particularly:

- Partial unique indexes.
- Advanced check constraints.
- Conditional uniqueness.
- Concurrency-sensitive constraints.

---

## 13. Document Completion Criteria

This document is ready for review when:

- Every conceptual entity has a corresponding definition.
- Required and optional fields are identified.
- PostgreSQL types are defined.
- Primary and foreign keys are identified.
- Unique constraints are documented.
- Financial and historical data retention is addressed.
- Prisma compatibility considerations are documented.
- Database constraints are traceable to approved business rules.

---

## Document Control

| Field | Value |
|---|---|
| Document ID | EC-DB-003 |
| Version | 0.1 |
| Status | Initial Design |
| Owner | EthioConnect Project |
| Database | PostgreSQL |
| ORM | Prisma |
| Next document | Database Constraints and Indexes |
