# EthioConnect Logical Database Entity Relationship Design

**Document ID:** EC-DB-002  
**Version:** 0.1  
**Status:** Initial Logical Design  
**Project:** EthioConnect  
**Database:** PostgreSQL (Neon)  
**ORM:** Prisma  
**Prerequisite:** EC-DB-001 and approved database decisions

---

## 1. Design Principles

The logical database design follows these principles:

1. One central user identity system.
2. Organization-specific memberships and authorization.
3. Historical records are retained where operationally necessary.
4. Registration and payment have separate lifecycles.
5. Capacity allocation is protected against concurrent requests.
6. Financial records are not deleted when a user cancels or requests account deletion.
7. Registration question answers preserve their original question snapshots.
8. QR tickets are uniquely associated with confirmed registrations.
9. Foreign keys and database constraints protect referential integrity.
10. PostgreSQL transactions enforce critical business operations.

## 2. Approved Database Decisions

| ID | Decision | Database consequence |
|---|---|---|
| DB-001 | One owner per organization | One active OWNER membership per organization |
| DB-002 | Re-registration after cancellation allowed | Multiple historical registrations per participant and event |
| DB-003 | Manual free approval does not consume capacity until approval | Capacity allocated atomically when approval occurs |
| DB-004 | One QR ticket per confirmed registration | Unique registration ID in QR ticket |
| DB-005 | Event-level attendance | One attendance record per ticket, not per session |
| DB-006 | Registration question snapshots | Preserve question content and configuration with each submitted answer |

## 3. Logical Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ OAUTH_ACCOUNT : authenticates
    USER ||--o{ ORGANIZATION_MEMBERSHIP : joins
    ORGANIZATION ||--o{ ORGANIZATION_MEMBERSHIP : has

    ORGANIZATION ||--o{ VERIFICATION_APPLICATION : submits
    VERIFICATION_APPLICATION ||--|{ VERIFICATION_REVISION : contains
    VERIFICATION_REVISION ||--o{ VERIFICATION_DOCUMENT : includes
    USER o|--o{ VERIFICATION_REVISION : reviews

    ORGANIZATION ||--o{ EVENT : owns
    USER ||--o{ EVENT : creates
    EVENT ||--o{ EVENT_SESSION : contains
    EVENT ||--o{ EVENT_MEDIA : displays

    EVENT ||--o{ EVENT_REGISTRATION : receives
    USER ||--o{ EVENT_REGISTRATION : submits

    EVENT ||--o{ REGISTRATION_QUESTION : defines
    EVENT_REGISTRATION ||--o{ REGISTRATION_ANSWER : preserves
    REGISTRATION_QUESTION o|--o{ REGISTRATION_ANSWER : originates

    EVENT_REGISTRATION ||--o{ SEAT_RESERVATION : has
    EVENT_REGISTRATION ||--o{ PAYMENT_ATTEMPT : has
    PAYMENT_ATTEMPT o|--o{ PAYMENT_WEBHOOK_EVENT : receives

    EVENT_REGISTRATION ||--o| QR_TICKET : receives
    QR_TICKET ||--o| ATTENDANCE_RECORD : produces
    USER ||--o{ ATTENDANCE_RECORD : records

    USER ||--o{ NOTIFICATION : receives
    ORGANIZATION ||--o{ EVENT_ANNOUNCEMENT : publishes
    EVENT ||--o{ EVENT_ANNOUNCEMENT : contains
    USER ||--o{ EVENT_ANNOUNCEMENT : creates

    USER ||--o{ ACCOUNT_DELETION_REQUEST : requests
    USER o|--o{ AI_USAGE_RECORD : uses

    USER {
        uuid id PK
        string fullName
        string email UK
        string passwordHash
        string phone
        string profilePhotoUrl
        string institution
        string professionalInfo
        string platformRole
        string accountStatus
        datetime emailVerifiedAt
        datetime deletedAt
        datetime createdAt
        datetime updatedAt
    }

    OAUTH_ACCOUNT {
        uuid id PK
        uuid userId FK
        string provider
        string providerAccountId
        datetime createdAt
    }

    ORGANIZATION {
        uuid id PK
        string name
        string slug UK
        string category
        string description
        string logoUrl
        string website
        string contactEmail
        string contactPhone
        string address
        string verificationStatus
        string accountStatus
        datetime createdAt
        datetime updatedAt
    }

    ORGANIZATION_MEMBERSHIP {
        uuid id PK
        uuid organizationId FK
        uuid userId FK
        string role
        string status
        datetime joinedAt
        datetime removedAt
    }

    VERIFICATION_APPLICATION {
        uuid id PK
        uuid organizationId FK
        string status
        datetime createdAt
        datetime updatedAt
    }

    VERIFICATION_REVISION {
        uuid id PK
        uuid applicationId FK
        uuid reviewedBy FK
        int revisionNumber
        string status
        string feedback
        datetime submittedAt
        datetime reviewedAt
    }

    VERIFICATION_DOCUMENT {
        uuid id PK
        uuid revisionId FK
        string documentType
        string cloudinaryPublicId
        string fileUrl
        string fileName
        datetime uploadedAt
    }

    EVENT {
        uuid id PK
        uuid organizationId FK
        uuid createdBy FK
        string title
        string slug
        string description
        string eventType
        string format
        string status
        string approvalMethod
        boolean isPaid
        decimal price
        string currency
        int capacity
        datetime registrationOpensAt
        datetime registrationClosesAt
        datetime cancellationDeadline
        datetime startsAt
        datetime endsAt
        string venue
        string onlineUrl
        string cancellationReason
        datetime cancelledAt
        datetime createdAt
        datetime updatedAt
    }

    EVENT_SESSION {
        uuid id PK
        uuid eventId FK
        string title
        string description
        datetime startsAt
        datetime endsAt
        string location
    }

    EVENT_MEDIA {
        uuid id PK
        uuid eventId FK
        string cloudinaryPublicId
        string fileUrl
        string mediaType
        int displayOrder
    }

    EVENT_REGISTRATION {
        uuid id PK
        uuid eventId FK
        uuid userId FK
        string status
        datetime registeredAt
        datetime approvedAt
        uuid reviewedBy FK
        string rejectionReason
        datetime cancelledAt
    }

    REGISTRATION_QUESTION {
        uuid id PK
        uuid eventId FK
        string question
        string questionType
        boolean isRequired
        json options
        int displayOrder
        boolean isActive
    }

    REGISTRATION_ANSWER {
        uuid id PK
        uuid registrationId FK
        uuid questionId FK
        string questionSnapshotKey
        string questionTextSnapshot
        string questionTypeSnapshot
        json optionsSnapshot
        boolean isRequiredSnapshot
        int displayOrderSnapshot
        json answer
    }

    SEAT_RESERVATION {
        uuid id PK
        uuid registrationId FK
        string status
        datetime reservedAt
        datetime expiresAt
        datetime releasedAt
    }

    PAYMENT_ATTEMPT {
        uuid id PK
        uuid registrationId FK
        string provider
        string providerReference
        string providerTransactionId
        decimal amount
        string currency
        string status
        datetime initiatedAt
        datetime verifiedAt
    }

    PAYMENT_WEBHOOK_EVENT {
        uuid id PK
        uuid paymentAttemptId FK
        string provider
        string providerEventId
        string eventType
        string processingStatus
        json payload
        datetime receivedAt
        datetime processedAt
    }

    QR_TICKET {
        uuid id PK
        uuid registrationId FK
        string tokenHash UK
        string status
        datetime issuedAt
        datetime revokedAt
    }

    ATTENDANCE_RECORD {
        uuid id PK
        uuid ticketId FK
        uuid checkedInBy FK
        datetime checkedInAt
        string checkInMethod
    }

    NOTIFICATION {
        uuid id PK
        uuid userId FK
        string type
        string title
        string message
        string relatedEntityType
        uuid relatedEntityId
        datetime readAt
        datetime createdAt
    }

    EVENT_ANNOUNCEMENT {
        uuid id PK
        uuid organizationId FK
        uuid eventId FK
        uuid createdBy FK
        string title
        string message
        datetime publishedAt
    }

    ACCOUNT_DELETION_REQUEST {
        uuid id PK
        uuid userId FK
        string status
        string reason
        datetime requestedAt
        datetime processedAt
    }

    AI_USAGE_RECORD {
        uuid id PK
        uuid userId FK
        string feature
        string provider
        string model
        int inputTokens
        int outputTokens
        string status
        datetime createdAt
    }
```

## 4. Entity Definitions

### 4.1 Identity and access management

#### USER

**Purpose:** Stores the central platform account and participant profile.

Key attributes:

| Attribute | Type | Constraint |
|---|---|---|
| id | UUID | Primary key |
| fullName | VARCHAR | Required |
| email | VARCHAR | Required, unique |
| passwordHash | VARCHAR | Nullable for OAuth-only accounts |
| phone | VARCHAR | Optional |
| profilePhotoUrl | VARCHAR | Optional |
| institution | VARCHAR | Optional |
| professionalInfo | TEXT | Optional |
| platformRole | ENUM | PARTICIPANT, ADMIN |
| accountStatus | ENUM | ACTIVE, SUSPENDED, DEACTIVATED |
| emailVerifiedAt | TIMESTAMP | Nullable |
| deletedAt | TIMESTAMP | Nullable |

Organization roles are not stored in this table.

#### OAUTH_ACCOUNT

Stores external identity provider connections.

Important constraints:

- Unique `(provider, providerAccountId)`.
- Foreign key to USER.
- A user may link multiple provider accounts.
- Provider credentials and tokens must be protected.

#### ORGANIZATION

Stores the organization's profile.

Important attributes:

- Name and unique slug.
- Organization category.
- Contact information.
- Verification status.
- Account status.
- Public profile details.

Verification status and operational account status must remain separate.

For example, an organization can be verified but subsequently suspended.

#### ORGANIZATION_MEMBERSHIP

Connects users to organizations.

Approved role values:

- OWNER
- ADMINISTRATOR
- EVENT_MANAGER
- FINANCE_MANAGER
- PARTICIPANT_COORDINATOR

Important constraints:

- Unique `(organizationId, userId)`.
- One active OWNER membership per organization.
- A user can have multiple organization memberships.
- Membership status controls access independently for each organization.

**Ownership transfer:** The new owner must be assigned the OWNER role and the previous owner must be changed to a different permitted role or have their membership removed within one transaction. The organization must never be left with two active owners.

### 4.2 Organization verification

#### VERIFICATION_APPLICATION

Represents the organization's verification application.

An organization has one application record, which remains available throughout correction and resubmission.

#### VERIFICATION_REVISION

Stores individual submission and review cycles.

Example:

| Revision | Status | Feedback |
|---|---|---|
| 1 | RETURNED_FOR_CORRECTION | Missing supporting document |
| 2 | RETURNED_FOR_CORRECTION | Incorrect organization information |
| 3 | APPROVED | Verification successful |

A new correction creates a new revision, not a new application.

#### VERIFICATION_DOCUMENT

Stores document metadata and references to Cloudinary files.

Restricted documents must not use unrestricted public access.

### 4.3 Event management

#### EVENT

The main event entity.

It contains:

- Event information.
- Organization ownership.
- Event type and format.
- Publication lifecycle.
- Registration approval configuration.
- Pricing and currency.
- Capacity.
- Registration dates.
- Cancellation deadline.
- Event schedule and location.
- Cancellation information.

Recommended enum candidates:

| Field | Values |
|---|---|
| eventType | TRAINING, WORKSHOP, CONFERENCE, SEMINAR, OTHER |
| format | PHYSICAL, ONLINE, HYBRID |
| approvalMethod | AUTOMATIC, MANUAL |
| status | DRAFT, PUBLISHED, REGISTRATION_OPEN, REGISTRATION_CLOSED, COMPLETED, CANCELLED |

The exact event-state transitions must be enforced by the service layer.

A nullable capacity can represent unlimited capacity. A positive integer represents limited capacity.

#### EVENT_SESSION

Stores the individual sessions or agenda entries within an event.

Sessions do not independently issue tickets or attendance records in the approved initial design.

#### EVENT_MEDIA

Stores event image and media references.

Binary files remain in Cloudinary.

### 4.4 Registration and question snapshots

#### EVENT_REGISTRATION

Represents one registration attempt by one participant for one event.

Suggested statuses:

| Status | Meaning |
|---|---|
| PENDING_APPROVAL | Awaiting organization review |
| PENDING_PAYMENT | Checkout initiated or awaiting payment outcome |
| CONFIRMED | Registration accepted |
| REJECTED | Organization rejected the request |
| CANCELLED | Participant or authorized process cancelled it |
| EXPIRED | Registration expired according to its workflow |

The final status set must distinguish payment failure and reservation expiry where operational reporting requires them.

**Important re-registration rule:**

Do not create a permanent unique constraint on `(eventId, userId)`.

Instead:

- Retain the cancelled registration.
- Permit a new registration after cancellation when the event remains open and capacity is available.
- Prevent multiple simultaneous active registrations for the same participant and event.

A PostgreSQL partial unique index can enforce one active registration:

```sql
CREATE UNIQUE INDEX uq_active_registration
ON event_registrations (event_id, user_id)
WHERE status IN (
  'PENDING_APPROVAL',
  'PENDING_PAYMENT',
  'CONFIRMED'
);
```

The exact table and enum identifiers must match the final Prisma-generated database names.

#### REGISTRATION_QUESTION

Stores the current event registration form configuration.

Organizations can add, edit, deactivate or reorder questions before and during event preparation, subject to the application's rules.

#### REGISTRATION_ANSWER

Stores both the participant's answer and the question snapshot.

Snapshot attributes include:

- Original question text.
- Question type.
- Available options.
- Required/optional status.
- Display order.
- Participant answer.

This ensures later edits to an event's questions do not rewrite historical registration submissions.

The optional `questionId` references the original question definition when available. The snapshot itself remains sufficient to interpret the historical answer if the original question is later removed.

A registration should have at most one answer per snapshot question key.

### 4.5 Capacity and payment

#### SEAT_RESERVATION

Represents temporary capacity allocation.

Suggested statuses:

- ACTIVE
- CONSUMED
- EXPIRED
- RELEASED

Important rules:

- Paid checkout creates a temporary reservation.
- Expired reservations are released automatically.
- Successful payment consumes the reservation as the registration becomes confirmed.
- Cancellation releases applicable active capacity allocations.
- A registration must not have multiple simultaneous active reservations.

#### PAYMENT_ATTEMPT

Stores each payment checkout attempt.

A registration can have multiple attempts if an earlier attempt fails or expires.

Important fields:

- Provider.
- Provider reference.
- Provider transaction ID.
- Amount.
- Currency.
- Payment status.
- Initiation time.
- Verification time.

Payment records must be retained for financial traceability.

#### PAYMENT_WEBHOOK_EVENT

Stores incoming payment-provider events.

Important rules:

- Provider event IDs must be unique per provider.
- Duplicate webhooks must not repeat business operations.
- Webhook payloads must be handled securely.
- Processing outcomes must be recorded.
- Failed processing must be recoverable.

Sensitive payment data and unnecessary personal data must not be retained in raw webhook payloads.

### 4.6 QR tickets and attendance

#### QR_TICKET

Represents one digital ticket per confirmed registration.

Important constraints:

- Unique registration ID.
- Unique token hash.
- One ticket per registration.
- Ticket status supports revocation.

The actual QR token must be generated securely. Only a secure hash should be persisted for validation.

#### ATTENDANCE_RECORD

Represents a successful check-in.

Important constraints:

- Unique ticket ID.
- One successful check-in per ticket.
- Authorized staff member recorded.
- Check-in timestamp recorded.

Attendance is event-level, not session-level.

### 4.7 Notifications and announcements

#### NOTIFICATION

Stores persisted in-app notifications.

The notification recipient is a USER.

A generic related-entity reference can identify the associated event, registration or payment. Because this is polymorphic, its integrity must be validated in application services.

#### EVENT_ANNOUNCEMENT

Stores announcements created by authorized organization staff for an event.

Recipients are the participants registered for the relevant event. Delivery should be implemented using persisted notifications and authorized real-time communication.

### 4.8 Account deletion and AI usage

#### ACCOUNT_DELETION_REQUEST

Tracks participant deletion requests and processing status.

The user account must not be physically deleted if required financial and registration history depends on it.

The deletion service must anonymize or remove personal data where appropriate while retaining necessary records.

#### AI_USAGE_RECORD

Tracks AI feature usage for cost and operational management.

It supports:

- Provider and model tracking.
- Feature identification.
- Token usage.
- Success or failure status.
- Usage reporting and cost controls.

This table should not store unnecessary sensitive conversation content.

---

## 5. Critical Database Integrity Rules

### 5.1 Organization ownership

Use a partial unique index to enforce one active owner per organization.

Conceptual SQL:

```sql
CREATE UNIQUE INDEX uq_active_organization_owner
ON organization_memberships (organization_id)
WHERE role = 'OWNER'
  AND status = 'ACTIVE';
```

Prisma's standard `@@unique` cannot express this partial index directly in a portable schema declaration. It may require a custom SQL migration.

### 5.2 Registration capacity

Capacity must be calculated using the relevant capacity-consuming states:

- Confirmed registrations.
- Active paid seat reservations.

Pending manual-approval free registrations do not consume capacity.

When an organization approves a manual free registration:

1. Begin a database transaction.
2. Lock or otherwise safely serialize the relevant event-capacity operation.
3. Recheck event status and available capacity.
4. Confirm the registration only if capacity is available.
5. Commit the transaction.

If capacity is unavailable, approval must fail without creating an over-capacity registration.

### 5.3 Paid checkout

When a paid participant begins checkout:

1. Validate event availability.
2. Create the registration in the appropriate pending state.
3. Create a seat reservation.
4. Create a payment attempt.
5. Commit the database transaction.
6. Initiate the provider checkout through the payment integration.

If provider checkout initialization fails, the reservation must be safely released or expired according to the payment workflow.

### 5.4 Payment success

Payment verification must update the payment, registration and reservation consistently.

The confirmation operation must be idempotent.

The transaction must not count the same seat twice when converting an active reservation into a confirmed registration.

### 5.5 Re-registration

A cancelled registration remains in the database.

A new registration creates a new registration ID.

The old ticket must be revoked and must not authorize attendance.

The new registration receives a new ticket after confirmation.

### 5.6 Question snapshots

Registration answers must preserve the question definition used at submission time.

Editing the current event question must not modify previous registrations or their answers.

### 5.7 Attendance

A ticket may produce only one successful attendance record.

A duplicate scan returns an appropriate already-checked-in result without inserting another attendance record.

---

## 6. Important Prisma and PostgreSQL Considerations

Some business constraints require more than ordinary Prisma model declarations.

The final implementation may require custom SQL migrations for:

- Partial unique indexes.
- Conditional uniqueness.
- Database check constraints.
- Advanced concurrency control.
- Other PostgreSQL-specific integrity rules.

Prisma remains the primary ORM, but PostgreSQL is the final authority for relational integrity.

The application must also use transactions for registration, reservation, payment confirmation, ownership transfer and check-in.

---

## 7. Logical Design Completion Criteria

The logical ERD is ready for review when:

- All approved entities are represented.
- Primary and foreign keys are defined.
- Relationships and cardinalities are documented.
- Organization ownership is enforced.
- Historical registrations are preserved.
- Re-registration is supported.
- Manual approval capacity behavior is defined.
- Paid reservation and payment relationships are clear.
- QR-ticket uniqueness is enforced.
- Attendance is event-level.
- Registration answers preserve snapshots.
- Privacy and account deletion are supported.

---

## 8. Next Deliverables

1. Finalize entity attributes and data types.
2. Review relationships and cardinalities.
3. Produce the complete database dictionary.
4. Define enum values and allowed state transitions.
5. Define unique constraints, foreign keys, indexes and check constraints.
6. Translate the approved logical model into Prisma schema models.

**Implementation is not authorized by this document alone.** Prisma schema development begins after the database design review is complete.

---

## Document Control

| Field | Value |
|---|---|
| Document ID | EC-DB-002 |
| Version | 0.1 |
| Status | Initial Logical Design |
| Owner | EthioConnect Project |
| Database | PostgreSQL |
| ORM | Prisma |
| Next document | Database Dictionary |
