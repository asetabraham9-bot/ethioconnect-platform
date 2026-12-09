# EthioConnect Requirements Consistency and Traceability Review

**Document ID:** EC-REV-001  
**Version:** 0.1  
**Status:** Review Baseline  
**Project:** EthioConnect  
**File:** `docs/04-system-design/requirements-consistency-review.md`  
**Prerequisite:** `requirements-resolution.md` v0.1

---

## 1. Purpose

This review establishes the consistency requirements that must be applied across EthioConnect's existing project documentation before database design begins.

It focuses on:

- Removing contradictions between approved requirements and earlier drafts.
- Ensuring all approved business rules are represented in the relevant documents.
- Maintaining traceability from business decisions to system requirements and acceptance criteria.
- Identifying missing workflow and security requirements.
- Establishing a stable foundation for the database ERD.

This review is based on the approved requirements decisions and the existing document inventory. Exact source-line verification and final requirement-ID mapping must be completed against the saved source documents.

## 2. Documents Under Review

| Document | Location | Review focus |
|---|---|---|
| Software Requirements Specification | `02-requirements/SRS.md` | Overall scope and requirements |
| Functional Requirements | `02-requirements/functional-requirements.md` | System behavior |
| Non-Functional Requirements | `02-requirements/non-functional-requirements.md` | Security, performance and reliability |
| Business Rules | `02-requirements/business-rules.md` | Approved business policies |
| User Stories | `02-requirements/user-stories.md` | User goals and system behavior |
| Acceptance Criteria | `02-requirements/acceptance-criteria.md` | Verifiable outcomes |
| Glossary | `02-requirements/glossary.md` | Consistent terminology |
| Stakeholder Analysis | `03-system-analysis/stakeholder-analysis.md` | Actors and responsibilities |
| Use Case Diagram | `03-system-analysis/use-case-diagram.md` | System interactions |
| Use Case Specifications | `03-system-analysis/use-case-specifications.md` | Detailed interaction behavior |
| Activity Diagrams | `03-system-analysis/activity-diagrams.md` | Workflow logic |
| Process Flows | `03-system-analysis/process-flows.md` | Business processes |
| Architecture | `04-system-design/architecture.md` | Technical feasibility |
| Requirements Resolution | `04-system-design/requirements-resolution.md` | Approved decisions |

## 3. Critical Consistency Findings

### CR-001: QR-Code Ticket Contradiction

<badge color="danger">Critical correction</badge>

**Affected documents:**

- SRS
- Functional requirements
- Business rules
- User stories
- Acceptance criteria
- Glossary
- Use case diagram
- Use case specifications
- Activity diagrams
- Process flows
- Architecture

**Problem:**

Earlier documentation excluded QR-code tickets. The project owner subsequently approved QR-code tickets for event attendance and check-in under RR-007.

**Required correction:**

The earlier exclusion must be removed everywhere.

The system must support:

1. Ticket generation after registration confirmation.
2. Event-specific QR-code tickets.
3. Authorized staff scanning.
4. Server-side ticket validation.
5. Attendance recording.
6. Duplicate check-in prevention.
7. Rejection of invalid or cancelled tickets.

**Acceptance expectation:**

A valid confirmed registration can be checked in once. Repeated scans must not create duplicate attendance records.

### CR-002: Free-Event Approval Must Be Configurable Per Event

**Affected documents:**

- SRS
- Functional requirements
- Business rules
- User stories
- Acceptance criteria
- Use case specifications
- Process flows

**Approved decision:** RR-003, Option C.

**Required behavior:**

Every free event has an approval method:

- Automatic approval.
- Manual organization approval.

Automatic approval confirms an eligible registration immediately after capacity checks.

Manual approval creates a registration request awaiting an authorized organization decision.

The system must not treat every free registration as automatically confirmed.

**Acceptance expectation:**

Two events belonging to the same organization can use different approval methods without affecting each other's registration workflows.

### CR-003: Paid Registration Must Reserve Capacity

<badge color="danger">Critical correction</badge>

**Affected documents:**

- SRS
- Functional requirements
- Business rules
- Non-functional requirements
- Acceptance criteria
- Use case specifications
- Activity diagrams
- Process flows
- Architecture

**Approved decision:** RR-004.

**Required behavior:**

1. Check capacity before checkout.
2. Temporarily reserve a seat when checkout begins.
3. Apply a platform-controlled reservation duration.
4. Automatically release expired reservations.
5. Verify payment server-side.
6. Confirm registration only after successful verification.
7. Reconcile late payments without exceeding event capacity.

**Important distinction:**

A pending payment is not a confirmed registration.

An expired reservation is not a permanent seat allocation.

A late verified payment must be reconciled according to the approved policy.

**Acceptance expectation:**

If two participants attempt to reserve the last available seat, the system must prevent both from receiving the same capacity allocation.

### CR-004: Participant Cancellation Policy

**Affected documents:**

- SRS
- Functional requirements
- Business rules
- User stories
- Acceptance criteria
- Use case specifications
- Process flows

**Approved decision:** RR-005.

**Required behavior:**

- Organizations configure an event cancellation deadline.
- Participants can cancel when permitted.
- The system enforces the deadline.
- Successful cancellation releases capacity.
- Participants receive an in-app notification.
- Refunds are not supported in the initial scope.

**Acceptance expectation:**

A successful cancellation releases capacity exactly once. A rejected or unsuccessful cancellation must not release capacity.

### CR-005: Event Cancellation Policy

**Affected documents:**

- SRS
- Functional requirements
- Business rules
- User stories
- Acceptance criteria
- Use case specifications
- Activity diagrams
- Process flows

**Approved decision:** RR-006.

**Required behavior:**

- Cancellation requires a reason.
- New registrations stop immediately.
- Existing participants receive notifications.
- Historical registrations remain accessible.
- Payment records remain accessible.
- No refunds are processed in the initial scope.

**Acceptance expectation:**

After cancellation, participants cannot create new registrations, but authorized users can still access the event's historical registration and payment information.

### CR-006: Platform Administrator Permissions

**Affected documents:**

- Functional requirements
- Business rules
- User stories
- Acceptance criteria
- Stakeholder analysis
- Use case specifications
- Authorization design

**Approved decision:** RR-008.

**Required behavior:**

The initial system has one platform administrator role with the same permission set for all administrators.

Do not introduce an unapproved Super Admin or Moderator hierarchy.

Platform administrators can:

- Review organization verification applications.
- Suspend and reactivate organizations.
- Suspend and reactivate users.
- Moderate events.
- Perform platform administration tasks.

A general centralized audit-log module and user-generated reporting remain excluded.

### CR-007: Notification Requirements

**Affected documents:**

- SRS
- Functional requirements
- Business rules
- Non-functional requirements
- User stories
- Acceptance criteria
- Use case specifications
- Activity diagrams
- Process flows
- WebSocket design

**Approved decision:** RR-009.

**Required behavior:**

The platform automatically creates in-app notifications for relevant events, including:

- Registration confirmation.
- Payment success or failure.
- Registration approval or rejection.
- Event cancellation or schedule changes.
- Registration opening or closing.
- Organization verification updates.
- Relevant event announcements.

Notifications must be persisted. WebSocket delivery supports real-time updates but must not be the only way users receive notifications.

Email delivery and user-controlled notification preferences are excluded from the initial release.

### CR-008: Participant Profile Fields

**Affected documents:**

- SRS
- Functional requirements
- Business rules
- User stories
- Acceptance criteria
- Use case specifications
- Database dictionary

**Approved decision:** RR-010.

**Required fields:**

- Full name.
- Email address.

**Optional fields:**

- Phone number.
- Profile photo.
- Institution.
- Education and professional information.

Event-specific registration questions must remain separate from permanent profile fields.

### CR-009: Privacy and Account Deletion

**Affected documents:**

- SRS
- Functional requirements
- Non-functional requirements
- Business rules
- Acceptance criteria
- Use case specifications
- Authentication and authorization design
- Database design

**Approved decision:** RR-011.

**Required behavior:**

- Participants can request account deletion.
- Required financial and registration history must not be unintentionally destroyed.
- Personal information is anonymized where appropriate.
- Verification documents are restricted to authorized administrators and the relevant organization.
- Suspended organizations retain historical records.
- Exact retention periods must be established before production.

### CR-010: Authentication and Technical Security

**Affected documents:**

- SRS
- Non-functional requirements
- Architecture
- Authentication design
- Authorization design
- API specification

**Approved decision:** RR-T01.

**Required direction:**

- Local email/password authentication.
- Google OAuth.
- GitHub OAuth.
- Short-lived access tokens.
- Secure HTTP-only refresh cookies.
- Secure token rotation and revocation.
- Safe OAuth account linking.

The architecture must not assume that an OAuth provider automatically verifies every account-linking decision safely.

### CR-011: Payment Security and Reliability

**Affected documents:**

- Functional requirements
- Non-functional requirements
- Business rules
- Acceptance criteria
- Architecture
- Payment integration design

**Approved decision:** RR-T02.

The payment design must include:

- Server-side verification.
- Authenticated webhook processing.
- Amount and currency validation.
- Idempotent processing.
- Payment reconciliation.
- Protection against duplicate notifications.
- Handling of delayed and out-of-order notifications.

### CR-012: Database Capacity and Concurrency

**Affected documents:**

- Non-functional requirements
- Functional requirements
- Acceptance criteria
- Architecture
- Database ERD
- Payment integration design

**Approved decision:** RR-T03.

The database design must support:

- Atomic capacity updates.
- Concurrency-safe seat reservations.
- Reservation expiration.
- Capacity release after cancellation.
- Protection against overselling.
- Consistent payment and registration states.

### CR-013: AI and WebSocket Requirements

**Affected documents:**

- SRS
- Functional requirements
- Non-functional requirements
- Use case specifications
- Architecture
- AI integration design
- WebSocket design

**Approved decisions:** RR-T04 and RR-T05.

AI requirements must include human review before generated event content is published, grounded information, and usage/cost controls.

WebSocket requirements must include authenticated connections, authorization checks, appropriate rooms, reconnection handling and persisted notifications.

### CR-014: File Access and Storage

**Affected documents:**

- Functional requirements
- Non-functional requirements
- Acceptance criteria
- Architecture
- Database dictionary
- File storage design

**Approved decision:** RR-T06.

Public event media and restricted organization verification documents must use different access policies.

Upload authorization, file validation and restricted-document access must be enforced server-side.

### CR-015: Deployment, Backups and Monitoring

**Affected documents:**

- Non-functional requirements
- Architecture
- Deployment documentation
- Maintenance documentation

**Approved decisions:** RR-T07 through RR-T10.

Documentation must include:

- Automated backup direction.
- Restoration procedures and testing.
- Performance target of API p95 under 2 seconds under agreed demonstration-load conditions.
- Initial Vercel, Render, Neon and Cloudinary deployment direction.
- Operational logging, monitoring and alerts.
- Sensitive-data protection in logs.

---

## 4. Cross-Document Traceability Matrix

The following matrix identifies where each approved decision must be represented.

| Decision | SRS / FR | BR | US / AC | Use cases / flows | Design |
|---|---|---|---|---|---|
| RR-001 | Yes | Yes | Yes | Yes | Authorization |
| RR-002 | Yes | Yes | Yes | Yes | Authorization |
| RR-003 | Yes | Yes | Yes | Yes | Registration |
| RR-004 | Yes | Yes | Yes | Yes | Payment / capacity |
| RR-005 | Yes | Yes | Yes | Yes | Registration |
| RR-006 | Yes | Yes | Yes | Yes | Event management |
| RR-007 | Yes | Yes | Yes | Yes | Attendance / QR |
| RR-008 | Yes | Yes | Yes | Yes | Authorization |
| RR-009 | Yes | Yes | Yes | Yes | Notification / WS |
| RR-010 | Yes | Yes | Yes | Yes | User profile |
| RR-011 | Yes | Yes | Yes | Yes | Privacy / data |
| RR-T01 | Yes | If applicable | Yes | Authentication | Authentication |
| RR-T02 | Yes | Yes | Yes | Payment | Payment |
| RR-T03 | Yes | Yes | Yes | Registration | Database |
| RR-T04 | Yes | If applicable | Yes | Notifications | WebSocket |
| RR-T05 | Yes | If applicable | Yes | AI | AI integration |
| RR-T06 | Yes | If applicable | Yes | Uploads | File storage |
| RR-T07 | NFR | No | Yes | No | Backup / recovery |
| RR-T08 | NFR | No | Yes | No | Performance |
| RR-T09 | NFR | No | Yes | No | Deployment |
| RR-T10 | NFR | No | Yes | No | Monitoring |

A decision does not need to be repeated verbatim in every artifact. It must, however, be reflected wherever it affects system behavior.

## 5. Use Case Reconciliation

The existing use case specifications contain UC-001 through UC-052, while the use case diagram contains UC-001 through UC-044.

This creates a traceability gap.

Required actions:

1. Compare all use case IDs against their actual descriptions.
2. Identify use cases missing from the diagram.
3. Include the approved QR-ticket generation and check-in workflows.
4. Include payment reservation expiry and reconciliation.
5. Include participant cancellation and event cancellation.
6. Include notification behavior.
7. Include account deletion where applicable.
8. Ensure actor permissions match the approved organization roles.
9. Preserve existing IDs where possible.
10. Avoid assigning duplicate IDs to new use cases.

**Important:** Do not assume every use case must appear as a separate diagram shape. Related use cases can be grouped or represented through appropriate relationships.

## 6. Required Workflow Reconciliation

The following workflows must be represented consistently.

### WF-001: Organization Verification

Organization registration → Profile completion → Verification application submission → Administrator review → Approval or correction request → Resubmission of the same application → Final decision.

An unverified organization may prepare drafts but cannot publish events or accept registrations.

### WF-002: Free Registration

Participant authentication → Event selection → Registration form → Eligibility and capacity checks → Event-specific approval policy:

- Automatic approval → Confirmed registration.
- Manual approval → Pending review → Organization decision → Confirmation or rejection.

### WF-003: Paid Registration

Participant authentication → Event selection → Capacity check → Temporary reservation → Chapa checkout → Server-side payment verification → Registration confirmation → QR-ticket generation.

Failure or expiry must follow the approved payment and reservation policies.

### WF-004: Reservation Expiration

Reservation created → Expiration time reached → Reservation released → Capacity recalculated → Registration availability updated.

A delayed payment must be reconciled without exceeding event capacity.

### WF-005: Participant Cancellation

Participant requests cancellation → Deadline and eligibility validation → Cancellation recorded → Capacity released → Notification generated.

### WF-006: Event Cancellation

Organization submits cancellation reason → Event cancellation recorded → New registrations blocked → Participants notified → Historical records retained.

### WF-007: QR Check-In

Authorized staff authenticate → Select relevant event → Scan QR ticket → Backend validates ticket and registration → Check for previous check-in → Record attendance or reject scan.

### WF-008: Notification Delivery

Business event occurs → Notification generated and persisted → Real-time delivery attempted → User can access notification later if disconnected.

### WF-009: Account Deletion

Participant submits deletion request → System checks related records → Personal information is anonymized or removed where appropriate → Required historical records retained → Deletion outcome recorded.

## 7. Glossary Reconciliation

The glossary must use the following consistent definitions.

| Term | Definition |
|---|---|
| Organization Membership | A user's association with a specific organization |
| Organization Role | Permissions assigned to a user within one organization |
| Verification Application | An organization's submitted request for platform verification |
| Registration Request | A participant's request to register for an event |
| Confirmed Registration | A registration accepted under the event's approval and payment rules |
| Pending Registration | A registration awaiting an organization decision or payment-related outcome |
| Seat Reservation | A temporary allocation of event capacity |
| Reservation Expiry | The point when an unpaid temporary seat allocation is released |
| Payment Verification | Backend confirmation of a transaction through the payment provider |
| QR Ticket | A secure digital credential associated with a confirmed event registration |
| Check-In | The process of validating a ticket and recording attendance |
| Attendance Record | A record showing whether a participant attended an event |
| In-App Notification | A persisted message available inside the platform |
| Organization Suspension | Temporary restriction of an organization's permitted platform operations |
| Anonymization | Removing or transforming personal identifiers while retaining necessary records |

## 8. Requirements Quality Checks

Before proceeding to database design, the documentation should satisfy these checks:

| Check | Expected result |
|---|---|
| Unique requirement IDs | No duplicated IDs |
| Clear requirement statements | Each requirement describes one understandable behavior |
| Testability | Requirements can be verified |
| Consistency | No contradictory business rules |
| Traceability | Important requirements link to user stories, use cases and acceptance criteria |
| Role clarity | Each protected action identifies an authorized actor |
| Payment integrity | Payment and registration states are clearly separated |
| Capacity integrity | Reservation and confirmation rules are consistent |
| Privacy | Restricted information has defined access rules |
| Terminology | The same concept uses the same term across documents |

## 9. Outstanding Design Questions

These are not reasons to reopen approved decisions. They are details that must be finalized in the appropriate design documents.

| ID | Detail | Destination |
|---|---|---|
| DQ-001 | Exact organization role-permission matrix | Authorization design |
| DQ-002 | Ownership transfer and multiple-owner policy | Organization design |
| DQ-003 | Staff invitation, acceptance and removal workflow | Organization design |
| DQ-004 | Exact payment reservation duration | Payment integration design |
| DQ-005 | Payment retry and delayed webhook reconciliation | Payment integration design |
| DQ-006 | QR token format, revocation and validation | Attendance design |
| DQ-007 | QR check-in offline behavior | Attendance design |
| DQ-008 | Exact cancellation deadline enforcement and timezone handling | Event design |
| DQ-009 | Account deletion and anonymization procedure | Privacy design |
| DQ-010 | Data retention periods | Production readiness |
| DQ-011 | Backup frequency and recovery objectives | Deployment design |
| DQ-012 | Expected concurrent users and load profile | Performance design |
| DQ-013 | AI provider and model selection | AI integration design |
| DQ-014 | WebSocket scaling strategy | WebSocket design |

## 10. Database Design Readiness Gate

Database ERD design may begin only after the following conditions are satisfied:

- [ ] Earlier QR-ticket exclusions have been removed.
- [ ] QR-ticket generation and check-in requirements are documented.
- [ ] Free-event approval is configurable per event.
- [ ] Paid registration reservation and expiry behavior is documented.
- [ ] Late-payment reconciliation is documented.
- [ ] Participant cancellation and event cancellation rules are consistent.
- [ ] Notification behavior is consistent.
- [ ] Organization roles and membership rules are consistent.
- [ ] Account deletion and historical-record retention are addressed.
- [ ] Use case IDs and diagram coverage are reconciled.
- [ ] Acceptance criteria cover the critical business workflows.
- [ ] No unresolved contradiction remains in the approved requirements.

**Database design must not invent new business rules to compensate for missing requirements.** Any unresolved business decision must be documented and resolved before it affects the data model.

## 11. Review Outcome

The approved business and technical decisions provide a sufficiently defined direction for the next documentation stage.

However, this review is a reconciliation baseline, not proof that every saved source document has already been edited or line-by-line verified.

The next task is to apply the corrections to the existing requirements and analysis documents, preserve their IDs where possible, and verify the final traceability links.

After that, the project can proceed to:

1. Database entity identification.
2. Entity relationship modeling.
3. ERD development.
4. Database dictionary.
5. Database constraints and indexing strategy.

---

## Document Control

| Field | Value |
|---|---|
| Document ID | EC-REV-001 |
| Version | 0.1 |
| Status | Review Baseline |
| Owner | EthioConnect Project |
| Prepared for | Requirements consistency and traceability |
| Next stage | Requirements reconciliation and database design readiness |