# EthioConnect Requirements Resolution Register

**Document ID:** EC-RR-001  
**Version:** 0.1  
**Status:** Project Owner Approved  
**Project:** EthioConnect  
**File:** `docs/04-system-design/requirements-resolution.md`

---

## 1. Purpose

This document records the decisions made by the EthioConnect project owner during requirements resolution.

Its objectives are to:

- Resolve ambiguous business and technical requirements.
- Establish approved policies before detailed system design.
- Prevent unapproved assumptions from entering the database schema or application code.
- Maintain consistency across requirements, architecture, workflows and acceptance criteria.
- Provide a reference for implementation and future project maintenance.

All decisions marked **Confirmed** have been approved by the project owner.

## 2. Decision Status

| Status | Meaning |
|---|---|
| Confirmed | Explicitly approved by the project owner |
| Pending | Requires further clarification or approval |
| Proposed | Recommended but not yet approved |
| Deferred | Intentionally postponed |
| Rejected | Explicitly excluded from the initial scope |

## 3. Previously Established Confirmed Requirements

| ID | Requirement | Confirmed decision |
|---|---|---|
| RR-C01 | Architecture | Modular monolith |
| RR-C02 | Organization publishing | Only approved organizations can publish events |
| RR-C03 | Organization correction | Edit and resubmit the existing verification application |
| RR-C04 | Organization categories | All eligible organization categories may register |
| RR-C05 | Verification evidence | Requirements vary by organization category |
| RR-C06 | Organization staff | Multiple staff accounts with predefined roles |
| RR-C07 | Participant accounts | Participants register individually |
| RR-C08 | Public browsing | Visitors can browse events without an account |
| RR-C09 | Event questions | Organizations can add custom registration questions |
| RR-C10 | QR-code tickets | **Superseded:** QR-code tickets are now included for event check-in |
| RR-C11 | Registration history | Participants can access registration history and digital confirmations |
| RR-C12 | Event capacity | Events can have limited or unlimited capacity |
| RR-C13 | Capacity closure | Registration automatically closes when confirmed capacity is reached |
| RR-C14 | Paid registration | Payment must be verified before registration confirmation |
| RR-C15 | Payment provider | Chapa, with ETB as the initial currency |
| RR-C16 | Payment security | Server-side verification, amount checking, authenticated webhooks and idempotency |
| RR-C17 | Refunds | Refunds are excluded from the initial scope |
| RR-C18 | Organization suspension | Suspended organizations cannot publish or accept new registrations |
| RR-C19 | Administration | Admins can review verification applications and moderate users, organizations and events |
| RR-C20 | Reporting | User-generated reporting is excluded |
| RR-C21 | General audit logs | A general centralized audit-log feature is excluded |
| RR-C22 | Verification history | Verification application correction and revision history is retained |
| RR-C23 | Public organization directory | A public verified-organization directory is excluded |
| RR-C24 | Notifications | In-app notifications are required |
| RR-C25 | Real-time communication | WebSockets support notifications, announcements and dashboard updates |
| RR-C26 | AI functionality | Event description assistance, event discovery and FAQ assistance |
| RR-C27 | Email | Actual email delivery is postponed; architecture remains future-ready |
| RR-C28 | Language | English initially, with future Amharic support considered |
| RR-C29 | File storage | Cloudinary |
| RR-C30 | Frontend/backend | React and Express |
| RR-C31 | Database | Neon PostgreSQL with Prisma |

## 4. Confirmed Business Decisions

### RR-001: Organization Membership

**Priority:** High  
**Status:** Confirmed  
**Selected option:** B, Multiple-organization membership

One user account can belong to multiple organizations and have different roles in each organization.

Confirmed rules:

- Membership and assigned roles are organization-specific.
- Membership in one organization does not grant access to another.
- Backend authorization must verify the user's membership and permissions for the requested organization.
- Removing one organization membership must not remove the user's other memberships.
- A single user account is used across the platform.

### RR-002: Organization Staff Roles

**Priority:** High  
**Status:** Confirmed

The initial organization role set contains five predefined roles:

| Role | Responsibility |
|---|---|
| Organization Owner | Full organization management and ownership |
| Organization Administrator | Manage organization profile, staff and events |
| Event Manager | Create, edit and manage events |
| Finance Manager | Access financial and payment-related functions |
| Participant Coordinator | Manage participant registrations and attendance |

Confirmed rules:

- Organization staff use separate user accounts.
- A user's role is assigned within a specific organization.
- Permissions are centrally defined by the platform.
- Custom permission creation is excluded from the initial scope.

Detailed permission mapping will be completed during authorization design.

### RR-003: Free-Event Registration Approval

**Priority:** High  
**Status:** Confirmed  
**Selected option:** C, Per-event configuration

Organizations can select one of two approval methods for each free event.

**Automatic approval:**

- Participant submits a valid registration.
- System checks eligibility and available capacity.
- If the checks pass, the registration is confirmed immediately.

**Manual approval:**

- Participant submits a registration request.
- Organization reviews the request.
- Organization accepts or rejects it.
- Participant receives an appropriate in-app notification.

Confirmed rules:

- Approval method is configured separately for each event.
- Capacity and eligibility checks apply regardless of approval method.
- The selected method is applied consistently throughout the event's registration workflow.

### RR-004: Paid Registration Capacity Reservation

**Priority:** Critical  
**Status:** Confirmed by project owner

**Selected approach:** Temporary seat reservation with a platform-controlled fixed duration.

Confirmed rules:

1. The system checks event availability before initiating checkout.
2. A seat is temporarily reserved when checkout begins.
3. Reservation duration is fixed and controlled by the platform.
4. Organizations cannot configure or extend the reservation duration.
5. Expired reservations are automatically released.
6. Successful payment must be verified before registration becomes confirmed.
7. Payment processing must use server-side verification and authenticated webhook handling.
8. Duplicate payment notifications must not create duplicate confirmations.

**Late payment reconciliation:**

- If payment is verified after reservation expiry, the system checks whether the seat is still available.
- If the payment can be safely honored without exceeding capacity, the system can reconcile it and confirm the registration.
- If capacity is no longer available, the payment is flagged for reconciliation.
- The system must not silently confirm an expired reservation or exceed event capacity.
- Payment records must remain traceable during reconciliation.

**Technical validation:**

The exact reservation duration will be established through Chapa integration testing. Checkout retry behavior and delayed webhook processing will also be tested.

### RR-005: Participant Cancellation

**Priority:** High  
**Status:** Confirmed by project owner

**Selected approach:** Immediate cancellation with an event-configurable cancellation deadline.

Confirmed rules:

- Participants can cancel their confirmed registrations directly when cancellation is permitted.
- Organizations can configure the cancellation deadline for their events.
- The system enforces the deadline.
- Successful cancellation releases the participant's reserved event capacity.
- The participant receives an appropriate in-app notification.
- A participant may register again if registration is still open and capacity is available.
- Refunds are excluded from the initial scope.

### RR-006: Event Cancellation

**Priority:** High  
**Status:** Confirmed by project owner

Confirmed policy:

- Organizations can cancel their events.
- Cancellation requires a reason.
- New registrations are blocked immediately.
- Registered participants receive in-app notifications.
- Existing registration history remains available.
- Existing payment records remain accessible.
- The platform does not initiate refunds in the initial scope.

### RR-007: Attendance Recording and QR-Code Tickets

**Priority:** Medium  
**Status:** Confirmed by project owner

**Selected approach:** QR-code tickets for event attendance and check-in.

Confirmed direction:

- Confirmed participants receive a digital registration confirmation containing a QR-code ticket.
- Each ticket is associated with the relevant event and participant registration.
- Authorized organization staff can scan tickets to record attendance.
- The backend validates ticket authenticity and event association.
- Duplicate check-ins are prevented.
- Invalid, cancelled or otherwise ineligible registrations cannot be checked in.
- Attendance information is available to authorized organization staff.

**Security requirements:**

- QR codes must not expose sensitive participant information.
- Ticket identifiers or tokens must be securely generated and validated server-side.
- QR-code validation must be event-specific.
- Check-in operations must be protected against unauthorized access and replay.
- The system must record the attendance status and check-in time.

### RR-008: Platform Administrator Access Model

**Priority:** High  
**Status:** Confirmed by project owner

**Selected approach:** One platform administrator role.

Confirmed rules:

- All platform administrators initially share the same permission set.
- No Super Admin and Moderator hierarchy is introduced.
- Administrators can manage organization verification.
- Administrators can suspend and reactivate organizations.
- Administrators can suspend and reactivate users.
- Administrators can moderate events.
- User-generated reporting remains excluded.
- A general centralized audit-log module remains excluded.

Operational logs required for system reliability and troubleshooting are still permitted.

### RR-009: Notification Preferences

**Priority:** Medium  
**Status:** Confirmed by project owner

**Selected approach:** Automatic in-app notifications.

Confirmed notification events include:

- Registration confirmation.
- Payment success or failure.
- Event cancellation or schedule changes.
- Registration opening or closing.
- Organization verification updates.
- Registration approval or rejection.
- Participant cancellation updates.
- Relevant event announcements.

Confirmed rules:

- Required in-app notifications are delivered automatically.
- User-controlled notification preferences are excluded from the initial release.
- Transactional and security-related notifications must not be silently suppressed.
- WebSockets provide real-time delivery when users are connected.
- Notifications must remain persisted so users can access them after reconnecting.

Actual email delivery remains deferred.

### RR-010: User Profile Requirements

**Priority:** Medium  
**Status:** Confirmed by project owner

Confirmed participant profile fields:

| Field | Requirement |
|---|---|
| Full name | Required |
| Email address | Required |
| Phone number | Optional |
| Profile photo | Optional |
| Institution or organization | Optional |
| Education or professional information | Optional |

Confirmed rules:

- Only full name and email address are mandatory profile fields.
- Optional information can be completed later.
- Event-specific custom registration questions remain separate from permanent profile information.
- Registration workflows may collect additional information when required by an event.

### RR-011: Privacy, Data Retention and Account Deletion

**Priority:** High  
**Status:** Confirmed by project owner

Confirmed policy direction:

- Participants can request account deletion.
- Account deletion must not unintentionally destroy required registration or financial records.
- Personal information should be anonymized where appropriate.
- Organization verification documents are accessible only to authorized administrators and the relevant organization.
- Suspended organizations retain their historical records.
- Data needed for operational or legal purposes must be retained appropriately.
- Exact retention periods will be established before production launch after legal and operational review.

## 5. Confirmed Technical Design Decisions

The project owner approved the initial engineering directions for RR-T01 through RR-T10.

These decisions establish the implementation direction. Provider-specific capabilities, security details and deployment limitations must still be validated before production.

### RR-T01: Authentication Strategy

**Priority:** High  
**Status:** Approved

Initial direction:

- Local email/password authentication.
- Google OAuth.
- GitHub OAuth.
- Short-lived access tokens.
- Secure HTTP-only refresh cookies.
- Secure refresh-token rotation and revocation.
- Safe OAuth account linking.
- Password hashing and server-side authentication validation.

Actual email verification remains deferred until a verified sending domain is available.

### RR-T02: Payment Integration

**Priority:** Critical  
**Status:** Approved

Initial direction:

- Chapa integration through a backend payment service.
- Server-side payment verification.
- Authenticated webhook processing.
- Amount and currency validation.
- Idempotent payment handling.
- Payment status reconciliation.
- Protection against duplicate payment processing.
- Secure handling of delayed and failed payment notifications.

A redirect from Chapa alone must never be treated as proof of successful payment.

### RR-T03: Capacity Management

**Priority:** Critical  
**Status:** Approved

Initial direction:

- PostgreSQL transactions.
- Concurrency-safe registration and seat reservation.
- Platform-controlled reservation expiry.
- Automatic release of expired reservations.
- Protection against overselling.
- Correct capacity updates after registration confirmation or cancellation.

### RR-T04: WebSocket Architecture

**Priority:** High  
**Status:** Approved

Initial direction:

- Socket.IO for real-time communication.
- Authenticated connections.
- Organization-specific and event-specific authorization.
- Authorized notification and dashboard rooms.
- Reconnection handling.
- Persisted notifications to support users who disconnect.
- Secure event-announcement delivery.

### RR-T05: AI Integration

**Priority:** High  
**Status:** Approved

Initial direction:

- External AI provider.
- Grounded platform information.
- Usage limits and cost controls.
- Safe handling of user input.
- AI-generated content requires human review before publication.
- AI must not invent event details, registration availability or payment status.

The specific provider and model will be selected after evaluation.

### RR-T06: File Upload and Storage

**Priority:** High  
**Status:** Approved

Initial direction:

- Cloudinary for file storage.
- Server-side upload authorization.
- File type and size validation.
- Public event media separated from restricted verification documents.
- Access controls for organization and administrator documents.
- No storage of uploaded binary files directly in PostgreSQL.

### RR-T07: Database Backup and Recovery

**Priority:** High  
**Status:** Approved

Initial direction:

- Automated database backups.
- Defined backup retention.
- Documented restoration procedures.
- Periodic restoration testing.
- Protection of backup credentials and access.

Exact frequency, retention and recovery objectives will be established before production launch.

### RR-T08: Performance Requirements

**Priority:** Medium  
**Status:** Approved

Initial performance target:

- Common API requests should complete within 2 seconds at the 95th percentile under agreed demonstration-load conditions.
- External provider delays are excluded from this initial API response target.
- Pages should remain usable under agreed demo traffic.
- Performance must be measured through testing rather than assumed.

Expected concurrent-user targets will be defined during performance planning.

### RR-T09: Deployment Architecture

**Priority:** High  
**Status:** Approved

Initial deployment direction:

| Component | Platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| PostgreSQL | Neon |
| File storage | Cloudinary |
| Source control | GitHub |

Provider limits, WebSocket compatibility, free-tier restrictions and environment configuration must be validated during deployment preparation.

### RR-T10: Monitoring and Operational Logging

**Priority:** Medium  
**Status:** Approved

Initial direction:

- Application error logging.
- Operational monitoring.
- Relevant system alerts.
- Troubleshooting information.
- Protection of sensitive information in logs.
- Monitoring of critical payment and integration failures.

A general centralized audit-log feature remains excluded from the initial scope.

## 6. Deferred Technical and Operational Details

The following items are intentionally left for detailed design, implementation validation or production readiness.

| Area | Deferred detail | Planned stage |
|---|---|---|
| Organization management | Detailed role-permission matrix and ownership transfer rules | Authorization design |
| Payment | Exact reservation duration and late-payment edge-case implementation | Payment integration |
| QR tickets | Token format, expiration, revocation and offline behavior | Attendance design |
| Privacy | Exact data-retention periods and deletion procedures | Privacy and production review |
| Backups | Backup frequency, retention and recovery objectives | Deployment design |
| Performance | Exact concurrency and load targets | Performance testing |
| AI | Provider/model selection | AI integration design |
| WebSockets | Scaling and multi-instance deployment strategy | Real-time implementation |
| Email | Actual delivery and domain verification | Future integration |
| Localization | Amharic translation and language selection | Future enhancement |

Deferred details must be resolved before the affected functionality is released to production.

## 7. Decision Summary

| ID | Requirement | Priority | Status |
|---|---|---|---|
| RR-001 | Organization membership | High | Confirmed |
| RR-002 | Organization staff roles | High | Confirmed |
| RR-003 | Free registration approval | High | Confirmed |
| RR-004 | Paid capacity reservation | Critical | Confirmed |
| RR-005 | Participant cancellation | High | Confirmed |
| RR-006 | Event cancellation | High | Confirmed |
| RR-007 | QR-code attendance | Medium | Confirmed |
| RR-008 | Administrator access | High | Confirmed |
| RR-009 | Notification preferences | Medium | Confirmed |
| RR-010 | User profile requirements | Medium | Confirmed |
| RR-011 | Privacy and data retention | High | Confirmed |
| RR-T01 | Authentication | High | Approved |
| RR-T02 | Payment integration | Critical | Approved |
| RR-T03 | Capacity management | Critical | Approved |
| RR-T04 | WebSocket architecture | High | Approved |
| RR-T05 | AI integration | High | Approved |
| RR-T06 | File uploads | High | Approved |
| RR-T07 | Database backups | High | Approved |
| RR-T08 | Performance | Medium | Approved |
| RR-T09 | Deployment | High | Approved |
| RR-T10 | Monitoring | Medium | Approved |

## 8. Change Management

Future changes to approved requirements must follow this process:

1. Identify the requirement affected.
2. Explain the reason for the proposed change.
3. Assess its impact on related requirements, architecture, database and implementation.
4. Obtain project owner approval where the change affects agreed scope or behavior.
5. Update this document and related specifications.
6. Record significant architectural changes in an Architecture Decision Record (ADR).

Small implementation details that do not change approved behavior do not require reopening the project-owner decisions.

## 9. Completion Criteria

Requirements resolution is considered complete for the current business and technical decision set when:

- All critical business decisions have approved outcomes.
- High-priority workflow decisions have approved outcomes.
- Technical directions have project-owner approval.
- Deferred details have identified design or implementation stages.
- Related requirements and analysis documents are reconciled.
- No unresolved contradiction is carried into detailed design without being explicitly documented.

---

## Document Control

| Field | Value |
|---|---|
| Document ID | EC-RR-001 |
| Version | 0.1 |
| Status | Project Owner Approved |
| Owner | EthioConnect Project |
| Location | `docs/04-system-design/requirements-resolution.md` |
| Next review | Detailed system design |