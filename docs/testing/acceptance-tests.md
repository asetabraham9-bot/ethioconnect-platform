# EthioConnect Acceptance Tests

## 1. Purpose

This document defines the end-to-end acceptance criteria for EthioConnect. It verifies that the platform's major user journeys, business workflows, security boundaries, and integrations work together as specified.

Acceptance tests validate the system from the user's perspective. They complement unit tests, integration tests, API tests, and individual test cases.

**Acceptance principle:** A workflow passes only when all mandatory steps and expected outcomes succeed without violating an approved business rule.

## 2. References

Use these documents as the source of truth:

- `docs/requirements/` - approved requirements and requirements resolution.
- `docs/business-rules.md` - business rules.
- `docs/user-stories.md` - user stories.
- `docs/acceptance-criteria.md` - feature-level acceptance criteria.
- `docs/database/` - approved database design and constraints.
- `docs/api/openapi.yaml` - REST API contract.
- `docs/api/websocket-events.md` - real-time event contract.
- `docs/testing/testing-strategy.md` - testing approach.
- `docs/testing/test-cases.md` - detailed test cases.
- `docs/testing/test-data.md` - test fixtures.

If an implementation conflicts with an approved business rule, the business rule takes precedence until formally changed.

## 3. Execution conventions

### 3.1 Test environment

- Execute acceptance tests in an isolated test or staging environment.
- Use fictional test accounts, organizations, events, and payment references.
- Use a test database separate from development and production databases.
- Use mocked Chapa responses or an authorized payment sandbox.
- Use a mocked AI provider until a provider is selected and configured.
- Use a test Cloudinary environment or isolated test folders.
- Never use real participant information or production credentials.

### 3.2 Test accounts and roles

Use the fixtures defined in `test-data.md`.

The primary test identities should cover:

- Public visitor.
- Participant.
- Organization Owner.
- Organization Administrator.
- Event Manager.
- Finance Manager.
- Participant Coordinator.
- Platform Administrator.

Use separate organizations to verify tenant isolation and organization-specific permissions.

### 3.3 Acceptance results

Each scenario must be recorded as one of:

- **PASS:** All mandatory expected outcomes are satisfied.
- **FAIL:** One or more mandatory outcomes are not satisfied.
- **BLOCKED:** The scenario cannot be executed because a required dependency or environment is unavailable.
- **NOT RUN:** The scenario has not been executed.

A blocked scenario is not a passing scenario.

## 4. Acceptance scenarios

### AT-001: Participant account registration and login

**Priority:** Critical

**Actors:** Visitor, Participant

**Preconditions:**
- The visitor does not already have an account using the test email.
- Authentication services are available.

**Steps:**
1. Open the public website.
2. Navigate to participant registration.
3. Submit valid registration information.
4. Attempt registration with an already-used email.
5. Log in using valid credentials.
6. Attempt login using an incorrect password.
7. Access a protected participant page without authentication.

**Expected outcomes:**
- A valid account is created successfully.
- Duplicate email registration is rejected safely.
- Valid credentials establish an authenticated session.
- Invalid credentials do not establish a session.
- Protected pages require authentication.
- Passwords are stored securely, never as plaintext.
- Authentication responses do not expose sensitive account information.

**Related tests:** AUTH-TC-001 to AUTH-TC-016.

**Acceptance:** PASS only if registration, login, duplicate prevention, and protected-route behavior work correctly.

### AT-002: Organization registration and verification

**Priority:** Critical

**Actors:** Organization Applicant, Platform Administrator

**Preconditions:**
- A user account exists.
- No organization with the test identity already exists.

**Steps:**
1. Submit a new organization registration.
2. Provide the required organization information.
3. Upload the required verification documents.
4. Submit the verification application.
5. Confirm that the application is pending.
6. Sign in as a platform administrator.
7. Review the application and return it for correction with a reason.
8. Sign in as the organization owner.
9. Edit the existing application and resubmit it.
10. Review the updated application as the administrator.
11. Approve the application.

**Expected outcomes:**
- The organization is created with the appropriate initial verification status.
- The application and uploaded documents are associated with the correct organization.
- An unverified organization cannot publish events.
- The administrator can review submitted information and documents.
- Returning an application for correction records a reason.
- The organization edits and resubmits the same application rather than creating an unrelated replacement.
- Application revision history is retained.
- The organization receives the updated verification status.
- Approval changes the organization to verified.

**Acceptance:** PASS only if the complete submission, correction, resubmission, and approval workflow works and preserves its history.

**Related tests:** ORG-TC-001 to ORG-TC-013, ADM-TC-001 to ADM-TC-010, FILE-TC-001 to FILE-TC-008.

### AT-003: Organization membership and role permissions

**Priority:** Critical

**Actors:** Organization Owner, Administrator, Event Manager, Finance Manager, Participant Coordinator

**Preconditions:**
- At least two organizations exist.
- Test users have different memberships and roles.

**Steps:**
1. Sign in as the owner of Organization A.
2. Open the staff management area.
3. Review organization membership.
4. Access the organization using each of the five approved roles.
5. Attempt actions permitted and prohibited for each role.
6. Sign in as a user who belongs to both Organization A and Organization B.
7. Switch between the two organizations.
8. Attempt to access Organization B resources while operating under Organization A's context.

**Expected outcomes:**
- Each organization has one owner.
- Each membership has its own organization-specific role.
- A user can belong to multiple organizations.
- The five roles enforce their approved permission boundaries.
- Finance Manager cannot manually mark a payment as paid or alter payment amounts.
- Event Manager can manage permitted event and registration operations.
- Participant Coordinator can perform permitted participant and attendance operations.
- Owner and Administrator can manage staff within their authorized boundaries.
- Users cannot access another organization's protected information without membership and permission.
- Switching organizations changes the active authorization context safely.

**Acceptance:** PASS only if role permissions and organization isolation are enforced by the backend, not merely hidden in the frontend.

**Related tests:** ROLE-TC-001 to ROLE-TC-012, SEC-TC-001 to SEC-TC-010.

### AT-004: Event creation and publication

**Priority:** Critical

**Actors:** Organization Owner, Event Manager

**Preconditions:**
- A verified organization and an unverified organization exist.
- An authorized organization user is available.

**Steps:**
1. Sign in as an Event Manager of a verified organization.
2. Create a new event.
3. Enter its title, description, objectives, agenda, schedule, format, and other required information.
4. Configure capacity, registration dates, eligibility, and registration questions.
5. Save the event as a draft.
6. Edit and save the draft.
7. Publish the event.
8. Repeat the publication attempt using an unverified organization.

**Expected outcomes:**
- Authorized users can create and edit permitted drafts.
- Drafts remain unpublished until publication is explicitly requested.
- Required event information is validated.
- The verified organization can publish a valid event.
- The unverified organization cannot publish an event.
- Unauthorized users cannot publish events on behalf of an organization.
- Published event information is available through public discovery according to its visibility and publication status.

**Related tests:** EVT-TC-001 to EVT-TC-015, ORG-TC-001 to ORG-TC-013.

### AT-005: Public event discovery

**Priority:** High

**Actors:** Visitor, Participant

**Preconditions:**
- Publicly discoverable events exist.
- Events have different categories, formats, locations, and registration statuses.

**Steps:**
1. Open the public event discovery page.
2. Browse available events.
3. Search using a keyword.
4. Apply available filters.
5. Open an event details page.
6. Attempt to access an unpublished or otherwise non-public event.

**Expected outcomes:**
- Public visitors can discover eligible published events.
- Search and filters return relevant results.
- Event details display accurate information.
- Registration status is represented correctly.
- Unpublished or restricted event information is not exposed through public endpoints.
- Public event discovery does not expose private organization or participant data.

**Related tests:** SEARCH-TC-001 to SEARCH-TC-008, EVT-TC-001 to EVT-TC-015.

### AT-006: Free automatic registration

**Priority:** Critical

**Actors:** Participant

**Preconditions:**
- A published, open, free event exists.
- Its registration mode is automatic.
- Capacity is available.

**Steps:**
1. Sign in as a participant.
2. Open the event.
3. Complete the registration form.
4. Submit the registration.
5. Review the registration status.
6. Open the participant's registrations or tickets area.

**Expected outcomes:**
- A valid registration is accepted.
- The registration is confirmed automatically.
- Capacity is consumed exactly once.
- A confirmation notification is persisted.
- A QR ticket is created for the confirmed registration.
- Duplicate submissions cannot create duplicate confirmed registrations.
- The participant can access the registration and ticket.

**Related tests:** REG-TC-001 to REG-TC-019, TKT-TC-001 to TKT-TC-003, NOT-TC-001 to NOT-TC-012.

### AT-007: Free manual-approval registration

**Priority:** Critical

**Actors:** Participant, Authorized Organization Staff

**Preconditions:**
- A published, open, free event exists.
- Its registration mode is manual approval.
- Capacity is available.

**Steps:**
1. Register as a participant.
2. Submit the registration request.
3. Confirm that the registration is pending.
4. Check the remaining event capacity.
5. Sign in as authorized organization staff.
6. Approve the registration.
7. Repeat the process with another registration and reject it.

**Expected outcomes:**
- The initial registration is pending.
- A pending manual-approval request does not consume confirmed capacity.
- Approval consumes capacity exactly once and confirms the registration.
- Rejection does not consume confirmed capacity.
- The participant receives the appropriate persisted status notification.
- A QR ticket is issued only after confirmation.
- Capacity cannot be exceeded through concurrent approvals.

**Related tests:** REG-TC-001 to REG-TC-019, ROLE-TC-001 to ROLE-TC-012, NOT-TC-001 to NOT-TC-012.

### AT-008: Registration questions and historical answers

**Priority:** High

**Actors:** Participant, Event Manager

**Preconditions:**
- An event has organization-defined registration questions.

**Steps:**
1. Open the registration form.
2. Submit answers to the configured questions.
3. Confirm successful registration.
4. Sign in as an authorized Event Manager.
5. Edit the event's registration questions.
6. Review the previously submitted registration.

**Expected outcomes:**
- The participant receives the questions configured at submission time.
- Required answers are validated.
- Submitted answers are retained.
- The original question text and configuration are preserved as a registration snapshot.
- Later event-question changes do not modify historical registration questions or answers.

**Related tests:** REG-TC-001 to REG-TC-019.

### AT-009: Paid registration and payment verification

**Priority:** Critical

**Actors:** Participant, Payment Provider, Backend

**Preconditions:**
- A published, open, paid event exists.
- The test payment provider is configured.
- A participant is authenticated.

**Steps:**
1. Open the paid event.
2. Start registration.
3. Confirm that a temporary seat reservation is created.
4. Proceed to the Chapa checkout flow.
5. Simulate a successful payment.
6. Return to the platform.
7. Verify payment status through the backend.
8. Submit the same successful webhook more than once.
9. Attempt a payment with an incorrect amount or currency.
10. Simulate a failed or unverified payment.
11. Allow another reservation to expire.

**Expected outcomes:**
- Checkout uses the correct event price and ETB currency.
- A temporary reservation is created using the platform-controlled reservation duration.
- The reservation prevents another participant from taking the same available seat during its valid period.
- A browser redirect alone never confirms a payment.
- The backend verifies payment with the provider or validates an authenticated provider webhook according to the integration contract.
- Amount, currency, transaction reference, and relevant payment ownership are checked.
- Only verified successful payments confirm registrations.
- Repeated webhook delivery does not duplicate payment processing or registration confirmation.
- Incorrect amount or currency is rejected and flagged for reconciliation.
- Failed or unverified payments do not create confirmed registrations.
- Expired reservations release capacity.
- Payment processing cannot exceed event capacity.
- Late payment events are handled through reconciliation without allowing confirmed capacity to exceed the event limit.

**Related tests:** PAY-TC-001 to PAY-TC-015, REG-TC-001 to REG-TC-019, SEC-TC-001 to SEC-TC-010.

**Important:** Actual payment methods depend on the organization's Chapa merchant account and provider availability. Test only methods enabled in the configured environment.

### AT-010: Participant cancellation and re-registration

**Priority:** High

**Actors:** Participant

**Preconditions:**
- A participant has a confirmed registration.
- The event is open for registration.
- The cancellation deadline permits cancellation.

**Steps:**
1. Open the participant's confirmed registration.
2. Request cancellation.
3. Confirm the cancellation.
4. Review the registration status and event capacity.
5. Register again while registration remains open and capacity is available.

**Expected outcomes:**
- An eligible cancellation is processed.
- The previous registration remains in the system with its cancelled status.
- Capacity is released according to the approved cancellation workflow.
- Re-registration creates a new registration record.
- The cancelled registration is not overwritten or reactivated.
- Re-registration is rejected when registration is closed or capacity is unavailable.
- No refund is issued for paid registrations.

**Related tests:** REG-TC-001 to REG-TC-019, PAY-TC-001 to PAY-TC-015.

### AT-011: Event cancellation

**Priority:** High

**Actors:** Authorized Organization Staff, Participant

**Preconditions:**
- A published event has existing registrations.

**Steps:**
1. Sign in as authorized organization staff.
2. Cancel the event with a cancellation reason.
3. Open the event as a participant.
4. Review existing registrations and payment records.
5. Attempt a new registration.

**Expected outcomes:**
- Cancellation requires a reason.
- The event is marked cancelled.
- New registrations are blocked.
- Existing registrations and payment records are retained.
- Affected participants receive cancellation notifications.
- No automatic or manual refund is performed as part of the initial product scope.

**Related tests:** EVT-TC-001 to EVT-TC-015, REG-TC-001 to REG-TC-019, PAY-TC-001 to PAY-TC-015, NOT-TC-001 to NOT-TC-012.

### AT-012: QR ticket and attendance check-in

**Priority:** Critical

**Actors:** Participant, Authorized Organization Staff

**Preconditions:**
- A participant has a confirmed registration and a valid QR ticket.
- An authorized staff member can access event attendance operations.

**Steps:**
1. Open the participant's ticket.
2. Display the QR code.
3. Sign in as authorized event staff.
4. Scan or submit the ticket for the correct event.
5. Repeat the same check-in.
6. Attempt to use the ticket for another event.
7. Attempt check-in using an invalid or cancelled ticket.

**Expected outcomes:**
- A confirmed registration has one associated QR ticket.
- A valid ticket is accepted for its own event.
- Attendance is recorded at the event level.
- A second check-in is rejected without duplicating attendance.
- A ticket cannot be used for another event.
- Invalid, cancelled, or otherwise ineligible tickets are rejected.
- Only authorized staff can perform check-in.
- Ticket data does not expose unnecessary personal information.

**Related tests:** TKT-TC-001 to TKT-TC-003, ATT-TC-001 to ATT-TC-006, SEC-TC-001 to SEC-TC-010.

### AT-013: Notifications and real-time updates

**Priority:** High

**Actors:** Participant, Organization Staff

**Preconditions:**
- Authenticated user sessions are available.
- Socket.IO is configured.
- At least two organizations and their users exist.

**Steps:**
1. Register a participant for an event.
2. Confirm that the registration notification is persisted.
3. Keep the participant connected and trigger another notification.
4. Confirm that the notification arrives in real time.
5. Disconnect the participant and trigger another notification.
6. Reconnect and synchronize notifications.
7. Publish an organization announcement.
8. Confirm that eligible registered participants receive it.
9. Confirm that organization dashboard updates are delivered after a registration or payment status change.
10. Attempt to subscribe to another organization's protected room.

**Expected outcomes:**
- Notifications are persisted before being emitted.
- Real-time delivery works for authorized recipients.
- Disconnected users can retrieve missed notifications after reconnecting.
- Announcements reach their intended event participants.
- Organization dashboard updates are delivered only to authorized organization members.
- Users cannot join arbitrary protected rooms or receive another organization's private updates.
- Socket.IO events do not replace backend authorization or REST business operations.

**Related tests:** NOT-TC-001 to NOT-TC-012, WS-TC-001 to WS-TC-011, ROLE-TC-001 to ROLE-TC-012.

### AT-014: Platform administration

**Priority:** Critical

**Actors:** Platform Administrator

**Preconditions:**
- A platform administrator account exists.
- Organizations, users, and events exist in different states.

**Steps:**
1. Sign in as a platform administrator.
2. Open the administration dashboard.
3. Review organization verification applications.
4. Approve or return an eligible application for correction.
5. Inspect organization information.
6. Inspect user information.
7. Inspect event information.
8. Review available platform settings.

**Expected outcomes:**
- Platform administrators can access authorized administration functions.
- Administrators can review and manage organization verification.
- Administrators can inspect organization, user, and event records within the approved scope.
- Administrators have equal platform privileges; no additional Super Admin or Moderator hierarchy is assumed.
- Administrative actions respect validation and security controls.
- Private verification documents are accessible only through authorized operations.
- Administrative interfaces do not expose passwords, secrets, or unnecessary sensitive information.

**Related tests:** ADM-TC-001 to ADM-TC-010, SEC-TC-001 to SEC-TC-010.

### AT-015: AI event description assistant

**Priority:** Medium

**Actors:** Authorized Organization Staff

**Preconditions:**
- The AI test provider is available or mocked.
- An authorized organization user can create event drafts.

**Steps:**
1. Open an event draft.
2. Provide event facts and request description assistance.
3. Generate a suggested description.
4. Review the generated result.
5. Edit the result.
6. Save the event draft.
7. Attempt to publish without satisfying normal event publication requirements.

**Expected outcomes:**
- The assistant produces a suggested description based on supplied information.
- The output does not silently become published event content.
- The user can review and edit the suggestion.
- The assistant does not invent dates, prices, venues, capacity, or other event facts.
- Normal event validation and publication permissions remain enforced.
- AI failure does not corrupt the event draft.

**Related tests:** AI-TC-001 to AI-TC-009.

### AT-016: AI event discovery assistant

**Priority:** Medium

**Actors:** Visitor, Participant

**Preconditions:**
- Public discoverable events exist.
- The AI provider is available or mocked.

**Steps:**
1. Ask the discovery assistant for events matching a topic or preference.
2. Review the suggested events.
3. Open a suggested event.
4. Ask for events that do not exist in the test dataset.

**Expected outcomes:**
- Recommendations refer to actual public discoverable events.
- Event details link to valid event records.
- The assistant does not invent events, prices, availability, or registration status.
- No private or unpublished event information is exposed.
- When no suitable event exists, the assistant communicates that accurately.

**Related tests:** AI-TC-001 to AI-TC-009, SEARCH-TC-001 to SEARCH-TC-008.

### AT-017: AI FAQ assistant

**Priority:** Medium

**Actors:** Visitor, Participant

**Preconditions:**
- Approved platform documentation and event information are available.
- The AI provider is available or mocked.

**Steps:**
1. Ask a question answered by approved platform documentation.
2. Ask a question about a public event.
3. Ask a question requiring private participant or organization information.
4. Ask a question whose answer is not present in approved sources.

**Expected outcomes:**
- Answers are grounded in approved platform or public event information.
- Private participant and organization data is not disclosed.
- The assistant does not invent unsupported policy or event information.
- Unanswered questions are handled transparently.
- AI responses do not claim a payment or registration is successful without verified system data.

**Related tests:** AI-TC-001 to AI-TC-009, SEC-TC-001 to SEC-TC-010.

### AT-018: Secure file uploads

**Priority:** High

**Actors:** Organization Owner, Authorized Organization Staff

**Preconditions:**
- Cloudinary test configuration is available.
- An organization account is available.

**Steps:**
1. Upload an organization logo.
2. Upload an event image.
3. Upload an organization verification document.
4. Attempt uploads with unsupported file types.
5. Attempt uploads exceeding the configured limits.
6. Attempt to access a private verification document without authorization.
7. Review the stored file metadata.

**Expected outcomes:**
- Authorized users can upload permitted files.
- File type and size restrictions are enforced on the backend.
- Verification documents remain private.
- Unauthorized users cannot access private verification documents.
- Cloudinary identifiers and relevant metadata are stored in the database.
- Binary files are not stored directly in PostgreSQL.
- Upload errors are handled safely.
- Secrets and privileged Cloudinary credentials are never exposed to the frontend.

**Related tests:** FILE-TC-001 to FILE-TC-008, SEC-TC-001 to SEC-TC-010.

### AT-019: Responsive interface and accessibility

**Priority:** High

**Actors:** All user types

**Preconditions:**
- Core user interfaces are implemented.

**Steps:**
1. Open public pages at mobile, tablet, and desktop widths.
2. Repeat for authentication pages.
3. Repeat for participant, organization, and administration interfaces.
4. Navigate important forms using a keyboard.
5. Inspect form labels, validation messages, focus states, and status indicators.
6. Check representative pages for horizontal overflow and inaccessible controls.

**Expected outcomes:**
- Interfaces adapt to the approved responsive breakpoints.
- Important workflows remain usable on mobile, tablet, and desktop.
- Navigation and forms are keyboard accessible.
- Interactive controls have accessible names and visible focus states.
- Form errors are understandable and associated with the relevant fields.
- Text and status indicators remain readable.
- Important controls meet the approved touch-target requirements.
- Color is not the only way status or errors are communicated.

**Related tests:** UI-TC-001 to UI-TC-007 and relevant accessibility checks.

## 5. End-to-end critical journeys

The following journeys combine multiple acceptance scenarios and must pass as complete workflows.

### E2E-001: Organization onboarding to published event

1. Organization user creates an account.
2. User registers an organization.
3. User submits verification information and documents.
4. Platform administrator returns the application for correction.
5. Organization corrects and resubmits the same application.
6. Administrator approves the organization.
7. Authorized organization staff create an event draft.
8. Staff publish the event.
9. A visitor can discover and view the event.

**Required scenarios:** AT-001, AT-002, AT-003, AT-004, AT-005.

**Pass condition:** The organization cannot publish before verification, and can publish after successful approval when all other requirements are satisfied.

### E2E-002: Free event registration to attendance

1. Participant creates an account or signs in.
2. Participant discovers a free event.
3. Participant submits registration.
4. Registration is confirmed according to the event's automatic or manual approval mode.
5. A QR ticket is issued after confirmation.
6. Participant receives a persisted notification.
7. Authorized staff check in the participant.
8. A repeated check-in is rejected.

**Required scenarios:** AT-001, AT-005, AT-006 or AT-007, AT-008, AT-012, AT-013.

**Pass condition:** Registration, capacity, ticket issuance, notification, and attendance remain consistent.

### E2E-003: Paid event registration to verified confirmation

1. Participant signs in.
2. Participant discovers a paid event.
3. Participant starts registration.
4. The platform reserves a seat temporarily.
5. Participant completes the provider checkout.
6. Backend verifies payment.
7. Registration becomes confirmed.
8. A QR ticket and persisted notification are created.
9. The organization dashboard receives an authorized update.

**Required scenarios:** AT-005, AT-009, AT-012, AT-013.

**Pass condition:** Only verified payment confirms registration. Repeated callbacks cannot duplicate processing, and capacity is never exceeded.

### E2E-004: Organization isolation and role enforcement

1. Create or use two organizations.
2. Assign different roles to staff in each organization.
3. Sign in as a user belonging to both organizations.
4. Switch between organizations.
5. Attempt authorized and unauthorized operations.
6. Attempt to access another organization's records through direct API requests and Socket.IO.

**Required scenarios:** AT-003, AT-013, AT-014.

**Pass condition:** Organization boundaries and role permissions are enforced consistently across frontend, backend, and real-time communication.

### E2E-005: Event cancellation and participant notification

1. Publish an event.
2. Register participants.
3. Cancel the event with a reason.
4. Verify that new registrations are blocked.
5. Verify that existing registrations and payment records remain available.
6. Verify that affected participants receive notifications.

**Required scenarios:** AT-011, AT-013.

**Pass condition:** Cancellation preserves historical records, blocks new registrations, and sends appropriate notifications without issuing refunds.

## 6. Cross-cutting acceptance requirements

The following requirements apply to all relevant scenarios:

### Security
- All protected operations require authentication and authorization.
- Organization data is isolated by organization membership and permissions.
- Backend authorization is mandatory even when the frontend hides controls.
- Input is validated on the backend.
- Secrets are kept outside source code and client-side bundles.
- Sensitive information is not exposed through API responses, logs, AI prompts, or real-time events.

### Data integrity
- Registration capacity cannot be exceeded.
- Payment confirmation is idempotent.
- Registration and payment states remain consistent.
- QR attendance cannot be duplicated.
- Historical records are retained where required.
- Database constraints support approved business rules.

### Reliability
- External integration failures are handled without corrupting internal records.
- Repeated provider callbacks do not duplicate operations.
- Socket.IO reconnection can recover persisted notifications.
- Failed AI requests do not break core platform workflows.

### User experience
- Loading, empty, success, and error states are handled.
- Important actions provide clear feedback.
- Destructive actions require appropriate confirmation.
- Responsive layouts preserve the essential functionality of each role.

## 7. Deferred and environment-dependent behavior

These items must not be treated as acceptance failures when their dependencies are intentionally deferred:

1. **Email verification and email delivery:** Resend delivery is postponed until a verified sending domain is available. The application must remain compatible with future email verification, but actual delivery is not a release requirement at this stage.
2. **Payment methods:** Available Chapa payment methods depend on the configured merchant account and provider environment. Do not require an unavailable method to pass acceptance.
3. **AI provider:** The production provider has not yet been selected. Mocked AI responses may be used to validate workflows, grounding, authorization, and failure handling.
4. **Custom domain:** The platform may initially run on hosting-provider URLs. A custom domain is not required for functional acceptance.
5. **Refunds:** Refund processing is outside the initial scope. Paid registration cancellation and event cancellation do not imply a refund.

Deferred behavior must not weaken the security or business rules that can already be tested.

## 8. Acceptance completion criteria

Phase 07 testing documentation is complete when:

- All four testing documents exist:
  - `docs/testing/testing-strategy.md`
  - `docs/testing/test-cases.md`
  - `docs/testing/test-data.md`
  - `docs/testing/acceptance-tests.md`
- Acceptance scenarios cover all critical approved user journeys.
- Critical business rules have explicit expected outcomes.
- Acceptance scenarios map to detailed test cases.
- Test data is fictional and isolated.
- External dependencies have documented test or mock strategies.
- No unresolved acceptance scenario contradicts an approved business rule.

The implementation is ready for release acceptance only when:

- All Critical acceptance scenarios pass.
- All required High-priority scenarios pass or have explicitly approved, documented exceptions.
- No unresolved critical security, authorization, payment, registration-capacity, or data-integrity defect remains.
- Failed and blocked scenarios are documented and reviewed.
- The product owner approves the final acceptance results.

## 9. Phase 07 closure

With this document completed, the testing documentation phase has its agreed four deliverables:

1. Testing strategy.
2. Detailed test cases.
3. Test data and fixtures.
4. End-to-end acceptance tests.

**Phase 07: Testing Documentation is complete.**

The next phase is **Phase 08: Implementation**. Implementation should begin with repository inspection, project baseline verification, and backend foundation setup before building individual business modules.

