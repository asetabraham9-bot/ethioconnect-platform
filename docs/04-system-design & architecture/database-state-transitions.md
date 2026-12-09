# Database State Transitions

**Project:** EthioConnect  
**Document ID:** EC-DB-004  
**Version:** 0.1  
**Status:** Initial Design  
**Parent Document:** `database-erd.md`  
**Related Documents:**
- `database-dictionary.md`
- `database-constraints-and-indexes.md`
- `business-rules.md`
- `requirements-resolution.md`

---

## 1. Purpose

This document defines the permitted state transitions for the main EthioConnect database entities.

It establishes:

- Valid states for each entity.
- Events and actions that trigger transitions.
- Conditions that must be satisfied before a transition.
- Related database updates that must happen atomically.
- Invalid transitions that the application must reject.
- Background processes required for time-dependent transitions.

The backend must enforce these rules through service-layer business logic and PostgreSQL transactions. Database constraints must provide additional protection against invalid data.

## 2. General Transition Principles

1. Every state-changing operation must be authorized.
2. A transition must start from a valid current state.
3. Invalid transitions must be rejected.
4. Important state changes must record timestamps.
5. Related database updates must be atomic where consistency requires it.
6. Payment and registration transitions must be safe against duplicate requests and concurrent operations.
7. Historical records must be preserved when business rules require them.
8. External provider callbacks must never be trusted without server-side verification.
9. Background jobs must be idempotent because the same job may execute more than once.
10. State transitions must be implemented in the relevant service layer, not directly from frontend code.

## 3. User Account Transitions

### 3.1 User account states

| Current state | Action / event | Next state | Conditions |
|---|---|---|---|
| ACTIVE | Administrator suspends account | SUSPENDED | Authorized administrator |
| SUSPENDED | Administrator reactivates account | ACTIVE | Authorized administrator |
| ACTIVE | Account deletion request accepted | DELETION_PENDING | Valid deletion request |
| SUSPENDED | Account deletion request accepted | DELETION_PENDING | Valid deletion request |
| DELETION_PENDING | Anonymization completed | ANONYMIZED | Retention obligations preserved |

**Design notes:**

- `ACTIVE`, `SUSPENDED`, and `ANONYMIZED` are the proposed account states.
- `DELETION_PENDING` may be represented by the deletion request record rather than a separate user status. The implementation must choose one authoritative representation.
- An anonymized user must no longer be able to authenticate.
- Required registration, payment, and financial history must remain available in anonymized form where legally and operationally necessary.
- OAuth accounts and refresh sessions must be disabled or revoked when an account is suspended or anonymized.

## 4. Organization Verification Transitions

### 4.1 Verification application states

| Current state | Action / event | Next state | Conditions |
|---|---|---|---|
| NOT_SUBMITTED | Organization submits application | SUBMITTED | Required information and evidence provided |
| SUBMITTED | Admin begins review | UNDER_REVIEW | Authorized administrator |
| UNDER_REVIEW | Admin approves | APPROVED | Verification requirements satisfied |
| UNDER_REVIEW | Admin requests correction | CORRECTION_REQUIRED | Feedback provided |
| CORRECTION_REQUIRED | Organization resubmits | SUBMITTED | Existing application updated |
| UNDER_REVIEW | Admin rejects | REJECTED | Rejection reason provided |
| REJECTED | Organization submits a permitted correction | SUBMITTED | Same application is reused |

**Important rules:**

- One verification application belongs to one organization.
- Returning an application for correction does not create a new application.
- Every submission and administrative review must be represented in the verification revision history.
- The current application status must represent the latest valid application state.
- Rejection must preserve the reason and review history.
- Only authorized platform administrators can approve or reject applications.
- Organizations can edit and resubmit their own applications when correction is required.

### 4.2 Organization operational states

| Current state | Action / event | Next state |
|---|---|---|
| PENDING_VERIFICATION | Verification approved | ACTIVE |
| ACTIVE | Administrator suspends organization | SUSPENDED |
| SUSPENDED | Administrator reactivates organization | ACTIVE |

An organization must be verified and active before it can publish events or accept registrations.

Suspension must not delete historical events, registrations, payments, or verification records.

## 5. Organization Membership Transitions

### 5.1 Membership states

| Current state | Action / event | Next state |
|---|---|---|
| INVITED | User accepts invitation | ACTIVE |
| INVITED | Invitation expires | EXPIRED |
| ACTIVE | Owner or authorized administrator removes member | REMOVED |
| ACTIVE | Authorized administrator suspends member | SUSPENDED |
| SUSPENDED | Authorized administrator restores membership | ACTIVE |

**Design notes:**

- Each membership belongs to one user and one organization.
- The same user may have memberships in multiple organizations.
- Membership roles are organization-specific.
- Removing a membership must not remove the user's other organization memberships.
- An organization must have exactly one active owner under the approved ownership model.
- Ownership transfer must be handled as an atomic operation: the new owner becomes OWNER while the previous owner receives the permitted new role or is removed.
- The system must prevent an organization from ending up without an active owner.

**Invitation note:** Staff invitations are included in this proposed lifecycle, but the final invitation workflow, expiry duration, and notification rules must be confirmed before implementation.

## 6. Event Lifecycle Transitions

### 6.1 Event states

The event lifecycle uses the following proposed states:

- `DRAFT`
- `PUBLISHED`
- `REGISTRATION_OPEN`
- `REGISTRATION_CLOSED`
- `COMPLETED`
- `CANCELLED`

### 6.2 Permitted transitions

| Current state | Action / event | Next state | Conditions |
|---|---|---|---|
| DRAFT | Organization publishes event | PUBLISHED | Organization verified and active; event data valid |
| PUBLISHED | Registration opens | REGISTRATION_OPEN | Registration opening conditions satisfied |
| PUBLISHED | Registration period ends or is manually closed | REGISTRATION_CLOSED | Authorized action or scheduled closure |
| REGISTRATION_OPEN | Capacity reached | REGISTRATION_CLOSED | Capacity rules satisfied |
| REGISTRATION_OPEN | Organization manually closes registration | REGISTRATION_CLOSED | Authorized organization member |
| REGISTRATION_CLOSED | Organization reopens registration | REGISTRATION_OPEN | Event eligible, before applicable deadline, capacity available |
| PUBLISHED | Organization cancels event | CANCELLED | Cancellation reason required |
| REGISTRATION_OPEN | Organization cancels event | CANCELLED | Cancellation reason required |
| REGISTRATION_CLOSED | Organization cancels event | CANCELLED | Cancellation reason required |
| PUBLISHED | Event end time passes | COMPLETED | Completion conditions satisfied |
| REGISTRATION_CLOSED | Event end time passes | COMPLETED | Completion conditions satisfied |
| COMPLETED | Administrative correction | No automatic transition | Exceptional, authorized process only |

**Important design clarification:**

Publication and registration are conceptually separate concerns. The initial database dictionary uses one event status field. This is acceptable for the initial implementation only if the service layer carefully controls transitions.

A later refinement may separate:

- Publication status: `DRAFT`, `PUBLISHED`, `CANCELLED`.
- Registration status: `NOT_OPEN`, `OPEN`, `CLOSED`.

This avoids making event publication and registration availability represent the same lifecycle dimension.

### 6.3 Event cancellation rules

When an event is cancelled:

1. Require a cancellation reason.
2. Set the event status to `CANCELLED`.
3. Record cancellation timestamp and actor.
4. Block new registrations immediately.
5. Release active seat reservations.
6. Stop new payment checkout attempts.
7. Preserve existing registration and payment records.
8. Create in-app notifications for affected participants.
9. Do not process refunds in the initial scope.

The event cancellation transaction must commit before notification delivery is attempted. Notifications should be created through a reliable post-commit process.

## 7. Event Registration Transitions

### 7.1 Registration states

- `PENDING_APPROVAL`
- `PENDING_PAYMENT`
- `CONFIRMED`
- `REJECTED`
- `CANCELLED`
- `EXPIRED`

### 7.2 Free registration: automatic approval

| Current state | Action / event | Next state |
|---|---|---|
| No registration | Participant submits valid registration | CONFIRMED |
| CONFIRMED | Participant cancels within allowed period | CANCELLED |

Conditions for immediate confirmation:

- Participant is authenticated.
- Event registration is open.
- Participant satisfies eligibility requirements.
- Capacity is available.
- Registration answers pass validation.

The registration and capacity allocation must be handled atomically.

### 7.3 Free registration: manual approval

| Current state | Action / event | Next state |
|---|---|---|
| No registration | Participant submits valid registration | PENDING_APPROVAL |
| PENDING_APPROVAL | Organization approves | CONFIRMED |
| PENDING_APPROVAL | Organization rejects | REJECTED |
| PENDING_APPROVAL | Participant cancels | CANCELLED |
| CONFIRMED | Participant cancels within allowed period | CANCELLED |

**Capacity rule:** `PENDING_APPROVAL` registrations do not consume event capacity.

When an organization approves a registration:

1. Start a database transaction.
2. Recheck event registration availability.
3. Recheck participant eligibility.
4. Lock or safely update the relevant capacity allocation.
5. Confirm that capacity remains available.
6. Change the registration to `CONFIRMED`.
7. Commit the transaction.

If capacity is no longer available, approval must fail without changing the registration state.

### 7.4 Paid registration

| Current state | Action / event | Next state |
|---|---|---|
| No registration | Participant submits valid registration | PENDING_PAYMENT |
| PENDING_PAYMENT | Checkout initiated and seat reserved | PENDING_PAYMENT |
| PENDING_PAYMENT | Payment verified successfully | CONFIRMED |
| PENDING_PAYMENT | Payment fails | PENDING_PAYMENT or EXPIRED |
| PENDING_PAYMENT | Reservation expires without timely verified payment | EXPIRED |
| PENDING_PAYMENT | Participant cancels, where permitted | CANCELLED |
| CONFIRMED | Participant cancels within allowed period | CANCELLED |

A failed payment attempt does not automatically mean the registration must be expired. The participant may retry while registration remains open and a valid reservation or new capacity allocation is available.

### 7.5 Registration cancellation

Cancellation must satisfy the event's configured cancellation deadline.

When cancellation succeeds:

- Change registration status to `CANCELLED`.
- Record cancellation timestamp.
- Preserve registration answers and historical details.
- Release any active seat reservation.
- Release the allocated capacity.
- Recalculate whether registration can reopen, subject to event configuration and deadlines.

No refund is processed in the initial scope.

### 7.6 Re-registration

A participant may register again after cancellation when:

- Registration is still open.
- The participant remains eligible.
- Capacity is available.
- Any applicable registration restrictions are satisfied.

The cancelled registration remains in the database. The new attempt creates a new registration record.

A partial unique index must prevent simultaneous active registrations by the same participant for the same event.

## 8. Seat Reservation Transitions

### 8.1 Reservation states

- `ACTIVE`
- `CONSUMED`
- `EXPIRED`
- `RELEASED`

### 8.2 Permitted transitions

| Current state | Action / event | Next state |
|---|---|---|
| No reservation | Paid checkout starts | ACTIVE |
| ACTIVE | Payment verified and registration confirmed | CONSUMED |
| ACTIVE | Reservation expiry reached | EXPIRED |
| ACTIVE | Participant cancels or checkout is abandoned | RELEASED |
| ACTIVE | Event cancelled | RELEASED |

**Important rules:**

- Reservation duration is fixed and controlled by the platform.
- Organizations cannot configure reservation duration.
- The exact duration will be established after Chapa integration testing.
- Only one active reservation may exist for a registration.
- Expiry processing must be idempotent.
- Expired or released reservations must no longer consume capacity.

### 8.3 Capacity accounting

The capacity calculation must avoid double-counting:

- Confirmed registrations consume capacity.
- Active paid seat reservations consume capacity.
- Pending manual free registrations do not consume capacity.
- Rejected, cancelled, expired registrations do not consume capacity.
- A reservation converted into a confirmed registration must stop counting as an active reservation while the confirmed registration begins counting.

Conceptually:

`Occupied capacity = Confirmed registrations + Active seat reservations`

The implementation must ensure a reservation is not counted twice during confirmation.

## 9. Payment Attempt Transitions

### 9.1 Payment states

- `INITIATED`
- `PENDING`
- `SUCCESS`
- `FAILED`
- `EXPIRED`
- `RECONCILIATION_REQUIRED`

### 9.2 Permitted transitions

| Current state | Action / event | Next state |
|---|---|---|
| INITIATED | Checkout request accepted | PENDING |
| INITIATED | Checkout initialization fails | FAILED |
| PENDING | Verified successful payment | SUCCESS |
| PENDING | Verified failed payment | FAILED |
| PENDING | Payment deadline passes | EXPIRED |
| PENDING | Conflicting or uncertain provider result | RECONCILIATION_REQUIRED |
| EXPIRED | Provider proves timely successful payment | RECONCILIATION_REQUIRED |
| FAILED | A separate retry begins | New payment attempt |
| RECONCILIATION_REQUIRED | Authorized reconciliation confirms success | SUCCESS |
| RECONCILIATION_REQUIRED | Authorized reconciliation confirms failure | FAILED |

### 9.3 Payment success requirements

A payment can become `SUCCESS` only after server-side verification.

The backend must verify:

- Payment belongs to the expected registration.
- Provider reference matches the initiated attempt.
- Amount matches the expected amount.
- Currency matches the expected currency.
- Provider transaction is valid.
- Provider reports a successful transaction.

A browser redirect is not sufficient evidence of successful payment.

### 9.4 Late payment handling

If a payment arrives after the seat reservation has expired:

1. Verify the provider transaction independently.
2. Determine whether payment occurred within the permitted reservation period.
3. Check current event capacity.
4. If capacity is available, confirm the registration through a controlled reconciliation transaction.
5. If capacity is unavailable, mark the payment for manual reconciliation.
6. Never exceed event capacity.
7. Preserve the payment and provider event history.

No automatic refund workflow is included in the initial scope.

## 10. Payment Webhook Event Transitions

### 10.1 Webhook processing states

- `RECEIVED`
- `PROCESSING`
- `PROCESSED`
- `FAILED`
- `IGNORED`

### 10.2 Processing lifecycle

| Current state | Action / event | Next state |
|---|---|---|
| New event | Provider callback received and authenticated | RECEIVED |
| RECEIVED | Worker begins processing | PROCESSING |
| PROCESSING | Event handled successfully | PROCESSED |
| PROCESSING | Temporary processing failure | FAILED |
| FAILED | Safe retry begins | PROCESSING |
| RECEIVED | Event is irrelevant or invalid for business processing | IGNORED |

**Rules:**

- Verify webhook authenticity before processing.
- Use the provider event identifier to prevent duplicate processing.
- Store enough provider payload information for reconciliation, with sensitive data handled appropriately.
- A duplicate callback must not create a duplicate payment or registration confirmation.
- Processing must be idempotent.
- A failed webhook must be retried safely or moved to manual reconciliation.

## 11. QR Ticket Transitions

### 11.1 Ticket states

- `ACTIVE`
- `REVOKED`

### 11.2 Permitted transitions

| Current state | Action / event | Next state |
|---|---|---|
| No ticket | Registration becomes confirmed | ACTIVE |
| ACTIVE | Registration is cancelled | REVOKED |
| ACTIVE | Event is cancelled | REVOKED |
| ACTIVE | Authorized administrative revocation | REVOKED |

**Rules:**

- Exactly one QR ticket is issued per confirmed registration.
- A ticket must not be issued for pending, rejected, cancelled, or expired registrations.
- Ticket creation must occur atomically with registration confirmation or through a reliable idempotent process.
- The QR code must contain an opaque, unpredictable token, not personal participant information.
- Store a secure token hash in the database rather than the raw token where practical.
- Revoked tickets must fail check-in validation.

## 12. Attendance Record Transitions

Attendance is tracked once for the whole event, not separately for each session.

### 12.1 Attendance lifecycle

| Current state | Action / event | Next state |
|---|---|---|
| No attendance record | Valid active ticket scanned | CHECKED_IN |
| CHECKED_IN | Duplicate scan | No transition |
| CHECKED_IN | Authorized correction | Corrected record with preserved history |

The database dictionary may represent attendance through the existence of an `attendance_records` row rather than a separate status column.

**Check-in requirements:**

1. Validate the QR token.
2. Confirm that the ticket exists and is active.
3. Confirm that the associated registration is confirmed.
4. Confirm that the event is eligible for check-in.
5. Check whether attendance already exists.
6. Insert the attendance record transactionally.
7. Record the check-in time, method, and authorized staff member.

A unique constraint on `ticket_id` must prevent duplicate attendance records.

## 13. Notification Transitions

### 13.1 Notification states

- `UNREAD`
- `READ`

### 13.2 Permitted transitions

| Current state | Action / event | Next state |
|---|---|---|
| New notification | Notification created | UNREAD |
| UNREAD | Participant opens notification | READ |
| READ | Participant opens notification again | READ |

Notifications must be persisted before real-time delivery.

Socket.IO delivers the notification to authorized connected users. If the user is offline, the notification remains available for later retrieval.

The system must not create duplicate transaction notifications simply because an external event or background job is delivered more than once.

## 14. Account Deletion Request Transitions

### 14.1 Request states

- `PENDING`
- `PROCESSING`
- `COMPLETED`
- `REJECTED`

### 14.2 Permitted transitions

| Current state | Action / event | Next state |
|---|---|---|
| New request | Participant requests account deletion | PENDING |
| PENDING | Authorized processing begins | PROCESSING |
| PROCESSING | Anonymization completed | COMPLETED |
| PENDING | Request rejected for a valid reason | REJECTED |
| PROCESSING | Processing fails | PROCESSING or PENDING after controlled recovery |

**Rules:**

- Only one unresolved deletion request may exist per user.
- Account deletion must preserve required financial and registration records.
- Anonymization must remove or replace personal information where appropriate.
- Authentication credentials and linked OAuth access must be disabled.
- Retention requirements must be respected.
- Deletion must be idempotent and recoverable.

## 15. AI Usage Record Transitions

AI usage records are primarily operational records rather than business workflow entities.

### 15.1 AI request states

- `PENDING`
- `SUCCESS`
- `FAILED`

| Current state | Action / event | Next state |
|---|---|---|
| Request initiated | Usage record created | PENDING |
| PENDING | Provider returns valid response | SUCCESS |
| PENDING | Provider request fails | FAILED |

Usage records should capture the AI feature, provider, model, token usage where available, request status, and relevant timestamps.

Failed requests must not be recorded as successful usage.

## 16. Background Jobs and Scheduled Transitions

The platform requires background processing for transitions that depend on time or external events.

| Background process | Entity | Required action |
|---|---|---|
| Seat reservation expiry | SEAT_RESERVATION | Expire overdue active reservations |
| Registration closure | EVENT | Close registration after configured deadline |
| Event completion | EVENT | Mark eligible events completed after their end time |
| Payment reconciliation | PAYMENT_ATTEMPT | Investigate unresolved or late payment results |
| Webhook retry | PAYMENT_WEBHOOK_EVENT | Retry safely failed webhook processing |
| Notification delivery | NOTIFICATION | Deliver persisted notifications to connected users |
| Account deletion processing | ACCOUNT_DELETION_REQUEST | Process approved anonymization requests |

**Background job requirements:**

- Jobs must be safe to execute more than once.
- Use transactions for related state changes.
- Avoid holding database locks while making external API calls.
- Record failures and retry outcomes.
- Use bounded retries and an operational path for unresolved failures.
- Do not assume scheduled jobs execute exactly at their intended time.

## 17. Transaction and Concurrency Requirements

The following operations require transaction-safe execution:

| Operation | Required protection |
|---|---|
| Automatic free registration | Capacity check and confirmation in one transaction |
| Manual free registration approval | Capacity recheck and confirmation in one transaction |
| Paid checkout reservation | Capacity allocation and reservation creation in one transaction |
| Payment confirmation | Payment update, reservation consumption, registration confirmation, and ticket issuance |
| Registration cancellation | Registration cancellation and reservation release |
| Event cancellation | Event cancellation and active reservation release |
| QR check-in | Ticket validation and unique attendance insertion |
| Ownership transfer | Old-owner and new-owner membership updates |
| Account anonymization | Personal data changes and authentication revocation |

For high-contention operations, use appropriate row locking, conditional updates, unique indexes, and retry handling.

Never rely only on a frontend capacity check or a previous availability query. Availability must be checked again inside the transaction that allocates capacity.

## 18. Implementation Notes

Before implementation:

1. Finalize the exact status enums in the database dictionary.
2. Ensure every transition has an authorized service-layer action.
3. Define the constraints and indexes that protect each transition.
4. Define the transaction boundaries for registration, payment, and attendance.
5. Define retry and reconciliation behavior for Chapa callbacks.
6. Define the background-job mechanism and scheduling strategy.
7. Define how event publication and registration status will be represented.
8. Define the final organization staff invitation and ownership-transfer workflow.

The Prisma schema should represent stable entity states, while custom SQL migrations may be required for partial unique indexes, check constraints, and other PostgreSQL-specific protections.

## 19. Document Status

This document establishes the initial state-transition design for EthioConnect. Exact operational settings, including payment reservation duration, retention periods, and some exceptional administrative workflows, remain subject to later integration testing and production-readiness decisions.