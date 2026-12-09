# EthioConnect Acceptance Criteria

**Document ID:** EC-AC-001  
**Version:** 0.1  
**Status:** Initial Draft  
**Parent Documents:** EC-SRS-001, EC-FR-001, EC-US-001

## 1. Purpose

This document defines the conditions that must be satisfied for EthioConnect features to be considered complete and acceptable.

Acceptance criteria use the Given/When/Then format:

- **Given:** The initial condition or context.
- **When:** The user or system performs an action.
- **Then:** The expected result.

A feature is not accepted merely because its interface appears to work. Its business rules, authorization, data integrity, and error handling must also behave correctly.

## 2. Authentication and Account Management

### AC-AUTH-001: Participant registration

**Related stories:** US-PAR-001

- Given a visitor provides valid required registration information,
- When the visitor submits the registration form,
- Then the system creates a participant account and provides an appropriate success response.

Additional conditions:
- Invalid or missing required fields are rejected.
- An already registered email cannot create a duplicate account.
- Passwords are securely hashed before storage.
- Sensitive authentication information is never returned in API responses.

### AC-AUTH-002: Participant login

**Related stories:** US-PAR-001

- Given an existing active participant account,
- When the participant submits valid credentials,
- Then the system authenticates the participant and establishes an authorized session.

Additional conditions:
- Invalid credentials are rejected.
- Suspended accounts cannot access protected features.
- Protected endpoints reject unauthenticated requests.

### AC-AUTH-003: Google and GitHub authentication

**Related stories:** US-PAR-002, US-PAR-003

- Given a participant selects Google or GitHub authentication,
- When the external provider successfully authenticates the participant,
- Then the system establishes or links the appropriate EthioConnect account according to the account-linking rules.

Additional conditions:
- Provider identity must be validated by the backend.
- Duplicate accounts must not be created for an already-linked provider identity.
- Account linking must not allow unauthorized access to another user's account.
- Failed or cancelled OAuth attempts must not authenticate the user.

### AC-AUTH-004: Profile management

**Related stories:** US-PAR-004

- Given an authenticated participant,
- When the participant updates permitted profile fields,
- Then the system validates and saves the changes.

Additional conditions:
- Users cannot modify protected account fields without authorization.
- Invalid profile data is rejected.
- The updated profile is returned accurately.

## 3. Public Event Discovery

### AC-VIS-001: Browse public events

**Related stories:** US-VIS-001

- Given a visitor accesses the public events page,
- When published and publicly visible events are available,
- Then the system displays those events without requiring authentication.

Additional conditions:
- Draft, hidden, removed, and unpublished events are not publicly accessible.
- Suspended organizations cannot expose new published opportunities through the public listing.
- Empty results display an appropriate message.

### AC-VIS-002: Search and filter events

**Related stories:** US-VIS-002

- Given public events are available,
- When a visitor searches or applies supported filters,
- Then the system returns events matching the selected criteria.

Additional conditions:
- Multiple supported filters work together.
- Invalid filter values are handled safely.
- Results do not include inaccessible events.

### AC-VIS-003: View event details

**Related stories:** US-VIS-003

- Given a visitor selects a publicly accessible event,
- When the visitor opens its details,
- Then the system displays its published information, registration availability, organization information, and applicable price.

Additional conditions:
- Non-public event data is not exposed.
- Closed or fully booked registration is clearly indicated.
- Event information is consistent with the latest saved publication.

## 4. Organization Registration and Verification

### AC-ORG-001: Organization registration

**Related stories:** US-ORG-001, US-ORG-002

- Given a visitor provides valid organization registration information,
- When the visitor submits the organization registration form,
- Then the system creates an organization account with an unverified status.

Additional conditions:
- The selected organization category is stored.
- Registration does not automatically grant publishing privileges.
- Required fields are validated.

### AC-ORG-002: Upload verification documents

**Related stories:** US-ORG-003

- Given an organization owner is authenticated,
- When the owner uploads an accepted verification document,
- Then the system securely stores the document and associates it with the appropriate application.

Additional conditions:
- Only permitted file types and sizes are accepted.
- Upload authorization is checked by the backend.
- Cloudinary credentials and secrets are never exposed to the frontend.
- Failed uploads do not create misleading document records.

### AC-ORG-003: View verification status

**Related stories:** US-ORG-004

- Given an organization owner has submitted a verification application,
- When the owner opens the verification section,
- Then the system displays the current application status and relevant administrator feedback.

### AC-ORG-004: Return application for correction

**Related stories:** US-ORG-005

- Given an administrator identifies missing or incorrect application information,
- When the administrator returns the application with an explanation,
- Then the application status changes to a correction-required state and the organization can view the feedback.

### AC-ORG-005: Correct and resubmit application

**Related stories:** US-ORG-005

- Given an existing application has been returned for correction,
- When the organization owner updates the required information and resubmits it,
- Then the same application is resubmitted for review.

Additional conditions:
- A new application is not created for ordinary corrections.
- Previous application revisions and correction history are retained.
- The updated application is available to authorized administrators.

### AC-ORG-006: Organization approval

**Related stories:** US-ADM-001, US-ADM-002

- Given an authorized administrator reviews a complete organization application,
- When the administrator approves it,
- Then the organization receives verified status and becomes eligible to publish events.

Additional conditions:
- Only authorized administrators can approve applications.
- The approval result is reflected in the organization's dashboard.
- Approval does not bypass event-level validation.

### AC-ORG-007: Unverified organization restrictions

**Related stories:** US-ORG-010, US-ORG-011

- Given an organization has not been approved,
- When its owner accesses the organization dashboard,
- Then the owner can manage permitted profile information, verification documents, and unpublished event drafts.

Additional conditions:
- The organization cannot publish events.
- It cannot accept participant registrations.
- It cannot collect event payments.
- It cannot display itself as verified.
- Backend authorization must enforce these restrictions even if the frontend is bypassed.

## 5. Organization Staff Management

### AC-STAFF-001: Invite staff

**Related stories:** US-ORG-007

- Given an authorized organization owner,
- When the owner invites a staff member,
- Then the system creates or sends the appropriate staff invitation according to the invitation workflow.

### AC-STAFF-002: Assign predefined roles

**Related stories:** US-ORG-008

- Given an organization owner has permission to manage staff,
- When the owner assigns an available predefined role,
- Then the staff member receives the permissions associated with that role.

### AC-STAFF-003: Enforce staff permissions

**Related stories:** US-STF-001, US-STF-002, US-STF-003

- Given a staff member is authenticated,
- When the staff member accesses an organizational function,
- Then the system checks the assigned role and organization membership before granting access.

Additional conditions:
- Staff cannot access another organization's private information.
- Unauthorized actions are rejected by the backend.
- Removing or changing staff access takes effect on subsequent authorized requests.

**Note:** Exact role names and permission mappings remain pending.

## 6. Event Management

### AC-EVENT-001: Create event draft

**Related stories:** US-ORG-010

- Given an authorized organization member,
- When the member submits valid event information,
- Then the system saves the event as a draft.

Additional conditions:
- Drafts are not publicly visible.
- The event belongs to the correct organization.
- Invalid event information is rejected.

### AC-EVENT-002: Publish an event

**Related stories:** US-ORG-011

- Given an approved and active organization has a valid event draft,
- When an authorized member publishes the event,
- Then the system validates publication requirements and makes the event publicly available.

Additional conditions:
- Unverified or suspended organizations cannot publish.
- Required event details must be present.
- Invalid dates and registration periods are rejected.
- The event must follow the defined lifecycle rules.

### AC-EVENT-003: Configure event details

**Related stories:** US-ORG-012

- Given an authorized member is creating or editing an event,
- When the member submits event information,
- Then the system validates and saves the supported event details, including its category, format, description, schedule, and venue or online access information as applicable.

### AC-EVENT-004: Configure event capacity

**Related stories:** US-ORG-013

- Given an organization member is configuring an event,
- When the member specifies a participant quota,
- Then the system stores the capacity and uses it to control registration availability.

Additional conditions:
- Unlimited capacity is supported where selected.
- Capacity cannot be set below the number of existing confirmed registrations.
- Concurrent registrations must not cause the confirmed count to exceed capacity.

### AC-EVENT-005: Configure registration period

**Related stories:** US-ORG-014

- Given an organization member configures registration dates,
- When the event is saved or published,
- Then the system validates the opening and closing dates and enforces the configured registration period.

### AC-EVENT-006: Configure custom registration questions

**Related stories:** US-ORG-015, US-PAR-006

- Given an authorized organization member edits an event,
- When the member creates custom registration questions,
- Then the questions are associated with that event and displayed to participants during registration.

Additional conditions:
- Supported question types and validation rules must be respected.
- Required questions must be answered before submission.
- Responses are associated with the correct participant and event.

### AC-EVENT-007: Configure event price

**Related stories:** US-ORG-016

- Given an organization member configures an event,
- When the member selects free or paid registration,
- Then the system stores the correct pricing configuration.

Additional conditions:
- Paid events require a valid positive amount.
- The initial platform currency is ETB.
- Participants see the correct amount before checkout.

### AC-EVENT-008: Automatic registration closure

**Related stories:** US-ORG-013, US-SYS-004

- Given an event has a defined participant quota,
- When the confirmed registration count reaches that quota,
- Then the system automatically closes registration.

Additional conditions:
- Further registration attempts are rejected.
- The event's registration status is updated consistently.
- Concurrent requests cannot exceed the quota.

### AC-EVENT-009: Manual registration closure

**Related stories:** US-ORG-019

- Given an authorized organization member manages an open event,
- When the member manually closes registration,
- Then the system prevents new registrations for that event.

### AC-EVENT-010: Manage registered participants

**Related stories:** US-ORG-017

- Given an authorized organization member opens an event's participant management section,
- When participant records are requested,
- Then the system displays only records belonging to events managed by that organization and permitted by the member's role.

### AC-EVENT-011: Record attendance

**Related stories:** US-ORG-018

- Given an authorized organization member accesses an event's attendance function,
- When the member records participant attendance,
- Then the system stores the attendance information against the correct event and participant.

**Note:** The exact attendance method and supported attendance states remain pending.

### AC-EVENT-012: Cancel an event

**Related stories:** US-ORG-020

- Given an authorized organization member manages an event,
- When the member cancels it and provides a reason,
- Then the system changes the event status to cancelled and makes the cancellation information available to affected participants.

Additional conditions:
- New registrations are prevented.
- Affected participants receive in-app notifications.
- The initial scope does not include event cancellation refunds.

## 7. Participant Registration and Payments

### AC-REG-001: Individual registration

**Related stories:** US-PAR-005

- Given an authenticated participant views an event with open registration,
- When the participant submits a valid registration,
- Then the system creates a registration associated with that participant only.

Additional conditions:
- Visitors must authenticate before registering.
- A participant cannot register multiple people through one registration.
- Duplicate active registrations are prevented.
- Registration is rejected if the event is closed or full.

### AC-REG-002: Free-event registration

**Related stories:** US-PAR-005, US-PAR-007

- Given a participant submits a valid registration for a free event,
- When the system processes the registration,
- Then it applies the configured free-event registration policy and records the resulting status.

**Note:** Whether free-event registrations require organization approval or are automatically confirmed remains pending. Final acceptance behavior depends on that decision.

### AC-REG-003: Paid-event registration

**Related stories:** US-PAR-011, US-SYS-001

- Given a participant submits a valid registration for a paid event,
- When the system accepts the registration request,
- Then the participant is directed to the Chapa checkout process.

Additional conditions:
- The backend calculates and validates the payable amount.
- The payment is associated with the correct participant, event, and registration.
- A redirect from Chapa alone does not confirm registration.

### AC-REG-004: Successful payment verification

**Related stories:** US-PAR-012, US-SYS-001

- Given a participant has initiated payment,
- When the backend receives a payment result,
- Then it independently verifies the transaction with the trusted payment provider or authenticated provider notification before confirming registration.

Additional conditions:
- The verified amount must match the expected amount.
- The currency must match the expected currency.
- The transaction must belong to the correct registration.
- Duplicate payment notifications must not create duplicate confirmations.
- Failed or unverified payments must not count as confirmed registrations.

### AC-REG-005: Failed payment

**Related stories:** US-PAR-012

- Given a participant's payment fails or cannot be verified,
- When the system processes the result,
- Then the payment is not marked as successful and the registration is not confirmed as paid.

### AC-REG-006: Payment retry

**Related stories:** US-PAR-013

- Given a participant has an eligible failed or incomplete payment,
- When the participant requests another payment attempt,
- Then the system permits retry only if the event remains eligible for registration and the payment workflow allows another attempt.

**Note:** Exact retry and pending-payment expiry behavior remains pending.

### AC-REG-007: Registration history

**Related stories:** US-PAR-008, US-PAR-014

- Given an authenticated participant,
- When the participant views registration or payment history,
- Then the system displays only records belonging to that participant.

### AC-REG-008: Cancellation request

**Related stories:** US-PAR-009

- Given a participant has an eligible registration,
- When the participant requests cancellation,
- Then the system records the request and makes it available to the appropriate organization workflow.

**Note:** Cancellation eligibility, approval behavior, and quota release remain pending.

## 8. Notifications and WebSockets

### AC-NOT-001: Registration notifications

**Related stories:** US-PAR-015

- Given a registration reaches a relevant status,
- When the status transition is successfully committed,
- Then the system creates the appropriate in-app notification.

### AC-NOT-002: Payment notifications

**Related stories:** US-PAR-015

- Given a payment is verified as successful or failed,
- When the system processes the verified result,
- Then the participant receives the corresponding payment notification.

### AC-NOT-003: Event update notifications

**Related stories:** US-PAR-015

- Given an event is cancelled or its relevant schedule information changes,
- When the change is saved,
- Then affected registered participants receive an appropriate notification.

### AC-NOT-004: Verification notifications

**Related stories:** US-ORG-004

- Given an organization's verification application changes status,
- When the status change is committed,
- Then the organization owner receives an in-app notification.

### AC-NOT-005: Real-time notification delivery

**Related stories:** US-PAR-016, US-SYS-005

- Given a user has an active authenticated connection,
- When a relevant notification is created,
- Then the system delivers the notification through the authorized real-time channel.

Additional conditions:
- Users cannot receive private notifications belonging to other users.
- WebSocket failure must not prevent notification persistence.
- Reconnection must allow users to retrieve missed notifications through the normal application interface.

### AC-NOT-006: Organization announcements

**Related stories:** US-ORG-022

- Given an authorized organization member manages an event,
- When the member sends an announcement,
- Then the system makes the announcement available to the registered participants of that event.

Additional conditions:
- Only authorized organization members can send announcements.
- Participants from unrelated events cannot receive private event announcements.
- Announcement delivery is supported through the real-time notification mechanism.

### AC-NOT-007: Live organization dashboard

**Related stories:** US-ORG-023

- Given an authorized organization member is viewing the organization dashboard,
- When a registration is confirmed or a payment status changes,
- Then relevant dashboard information is updated through the real-time channel.

## 9. AI Features

### AC-AI-001: AI event description assistant

**Related stories:** US-ORG-021

- Given an authorized organization member is preparing an event,
- When the member submits suitable event information to the AI assistant,
- Then the assistant generates a proposed event description based on the supplied information.

Additional conditions:
- The generated content is a draft, not an automatic publication.
- The organization member can review and edit the result.
- The AI must not invent dates, prices, locations, or other event details.
- AI failure must not prevent ordinary event creation.

### AC-AI-002: AI event discovery

**Related stories:** US-PAR-017

- Given a participant provides interests or search preferences,
- When the participant requests AI-assisted event discovery,
- Then the assistant recommends relevant events based on available platform information.

Additional conditions:
- Recommendations must reference real, published, eligible events.
- The assistant must not invent event listings or availability.
- Empty or insufficient results must be communicated clearly.

### AC-AI-003: AI FAQ assistant

**Related stories:** US-PAR-018, US-SYS-006

- Given a user asks a question about the platform or an event,
- When the AI FAQ assistant processes the question,
- Then it responds using approved and available platform information.

Additional conditions:
- The assistant must not invent payment status, registration availability, or event information.
- It must communicate when the requested information is unavailable.
- Private information must not be exposed to unauthorized users.

## 10. Platform Administration

### AC-ADM-001: Organization verification management

**Related stories:** US-ADM-001, US-ADM-002

- Given an authorized administrator accesses verification applications,
- When the administrator selects an application,
- Then the system displays its submitted information and supporting documents.

The administrator can:
- Approve a valid application.
- Reject an application with a reason.
- Return an application for correction with an explanation.

Only authorized administrators may perform these actions.

### AC-ADM-002: Organization suspension

**Related stories:** US-ADM-003

- Given an organization is active,
- When an authorized administrator suspends it,
- Then the organization cannot publish new events or accept new registrations.

Additional conditions:
- Existing registration records remain accessible for administrative handling.
- Authorized administrators can reactivate the organization.
- The organization cannot bypass suspension through direct API requests.

### AC-ADM-003: User account management

**Related stories:** US-ADM-004

- Given an authorized administrator views a user account,
- When the administrator suspends or reactivates that account,
- Then the system enforces the updated account status.

### AC-ADM-004: Event moderation

**Related stories:** US-ADM-005, US-ADM-006

- Given an authorized administrator reviews a published event,
- When the administrator hides or removes inappropriate content,
- Then the event is no longer publicly available according to the selected moderation action.

Additional conditions:
- The event's organization cannot bypass the moderation status.
- The moderation result is reflected in public event listings and details.
- Administrative access is required for moderation actions.

## 11. Security and Data Integrity

### AC-SEC-001: Authorization enforcement

- Given a user is authenticated,
- When the user attempts an action outside their permissions,
- Then the backend rejects the request.

### AC-SEC-002: Organization data isolation

- Given a user belongs to one organization,
- When the user requests private resources belonging to another organization,
- Then the system denies access unless an explicitly authorized platform-level permission applies.

### AC-SEC-003: Secure file handling

- Given a user uploads a file,
- When the backend processes the upload,
- Then file type, size, ownership, and upload authorization are validated.

### AC-SEC-004: Payment integrity

- Given a payment notification is received more than once,
- When the backend processes the repeated notification,
- Then the payment and registration state are not duplicated or incorrectly changed.

### AC-SEC-005: Capacity integrity

- Given multiple participants attempt to register near the event's capacity limit,
- When their requests are processed concurrently,
- Then the confirmed registration count never exceeds the configured quota.

### AC-SEC-006: Input validation

- Given an API receives malformed or invalid input,
- When the request is processed,
- Then the system rejects the input with a consistent error response and does not persist invalid data.

## 12. Outstanding Acceptance Decisions

The following acceptance criteria cannot be finalized until their corresponding business decisions are approved.

| ID | Outstanding decision | Affected criteria |
|---|---|---|
| AC-TBD-001 | Exact staff roles and permission matrix | AC-STAFF-001 to 003 |
| AC-TBD-002 | Exact administrator access model | AC-ADM-001 to 004 |
| AC-TBD-003 | Free-event approval workflow | AC-REG-002 |
| AC-TBD-004 | Pending payment reservation duration and expiry | AC-REG-003 to 006 |
| AC-TBD-005 | Registration cancellation eligibility and quota release | AC-REG-008 |
| AC-TBD-006 | Attendance method and attendance states | AC-EVENT-011 |
| AC-TBD-007 | Detailed organization-category verification evidence | AC-ORG-002 to 006 |
| AC-TBD-008 | AI provider, usage limits, and failure behavior | AC-AI-001 to 003 |
| AC-TBD-009 | WebSocket authentication, authorization, and reconnection details | AC-NOT-005 to 007 |
| AC-TBD-010 | Privacy, data retention, and account deletion rules | Security and account criteria |
| AC-TBD-011 | Performance and availability test thresholds | System-wide acceptance |
| AC-TBD-012 | Backup and recovery targets | Operational acceptance |

## 13. Definition of Done

A feature can be considered complete when:

1. Its approved requirements and acceptance criteria are satisfied.
2. Backend validation and authorization are implemented.
3. Relevant business rules are enforced.
4. Data is stored and retrieved correctly.
5. Relevant error and edge cases are handled.
6. Unit and integration tests pass.
7. API behavior is verified.
8. Frontend behavior is tested where applicable.
9. Security-sensitive behavior has been reviewed.
10. Documentation is updated.
11. Code has been reviewed and approved.
12. Changes are committed to the appropriate Git branch.

## 14. Approval

| Role | Name | Approval | Date |
|---|---|---|---|
| Project Owner | TBD | Pending | TBD |
| Technical Reviewer | TBD | Pending | TBD |

**Document status:** Initial Draft. This document must be reviewed against the approved SRS and business rules before implementation.