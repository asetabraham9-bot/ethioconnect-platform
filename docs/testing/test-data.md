# EthioConnect Test Data

**File:** `docs/testing/test-data.md`  
**Version:** 1.0  
**Status:** Initial test data specification  
**Related documents:**
- `testing-strategy.md`
- `test-cases.md`

---

## 1. Purpose

Define standardized, reusable test data for EthioConnect.

The data supports:

- Authentication and account testing.
- Organization verification.
- Membership and role authorization.
- Event creation and publication.
- Participant registration.
- Capacity and reservation testing.
- Chapa payment integration.
- QR tickets and attendance.
- Notifications and WebSockets.
- Platform administration.
- AI feature testing.
- Security and tenant-isolation testing.

All names, emails, telephone numbers, organizations, and transactions in this document are fictional.

## 2. Test Data Rules

1. Never use real participant information.
2. Never use real payment credentials.
3. Never use production database records.
4. Use deterministic identifiers in automated tests where practical.
5. Reset test data between independent test runs.
6. Use separate test environments and database configurations.
7. Use mocked external services unless a controlled integration test is required.
8. Do not store plaintext passwords in database fixtures.
9. Store test passwords only in secure local test configuration or CI secrets.
10. Keep test data consistent across related test scenarios.

## 3. Standard Test Accounts

Use the following fictional accounts.

| ID | Name | Email | Account type |
|---|---|---|---|
| USER-001 | Dawit Kebede | dawit.participant@example.test | Participant |
| USER-002 | Hana Bekele | hana.participant@example.test | Participant |
| USER-003 | Samuel Tadesse | samuel.participant@example.test | Participant |
| USER-004 | Meron Alemu | meron.owner@example.test | Organization Owner |
| USER-005 | Abel Girma | abel.admin@example.test | Organization Administrator |
| USER-006 | Rahel Tesfaye | rahel.events@example.test | Event Manager |
| USER-007 | Yonatan Mulu | yonatan.finance@example.test | Finance Manager |
| USER-008 | Selamawit Desta | selam.participants@example.test | Participant Coordinator |
| USER-009 | Bethlehem Worku | bethlehem.owner@example.test | Second Organization Owner |
| USER-010 | Admin Tester | admin@example.test | Platform Administrator |

Use `.test` domains for fictional accounts. These addresses are not intended for real email delivery.

### Account scenarios

- USER-001: Normal participant with active account.
- USER-002: Participant with existing registrations.
- USER-003: Participant with cancelled and previous registrations.
- USER-004: Owner of the first organization.
- USER-005: Administrator of the first organization.
- USER-006: Event Manager of the first organization.
- USER-007: Finance Manager of the first organization.
- USER-008: Participant Coordinator of the first organization.
- USER-009: Owner of the second organization.
- USER-010: Platform administrator.

Additional test accounts should be created for unauthenticated, disabled-by-session-expiration, and unauthorized-access scenarios. Do not introduce a permanent account-suspension feature just for testing.

## 4. Organizations

Create the following fictional organizations.

| ID | Organization | Category | Verification status |
|---|---|---|---|
| ORG-001 | Bahir Dar Skills Center | Private Training Center | Verified |
| ORG-002 | Blue Nile Learning Association | Association | Pending |
| ORG-003 | Horizon Community Foundation | NGO / Nonprofit | Returned for Correction |
| ORG-004 | Highland Technology Institute | Educational Institution | Rejected |
| ORG-005 | Ethiopian Digital Innovation Group | Company | Verified |

### Organization scenarios

**ORG-001**
- Verified organization.
- Has all five approved organization roles.
- Can publish events.
- Has existing registrations and payment records.

**ORG-002**
- Verification application submitted.
- Awaiting platform administrator review.
- Can manage unpublished drafts.
- Cannot publish events.

**ORG-003**
- Verification application returned for correction.
- Has previous application revision history.
- Can edit and resubmit the same application.

**ORG-004**
- Verification application rejected.
- Cannot publish events.

**ORG-005**
- Verified organization.
- Used for multi-organization membership and tenant-isolation tests.

## 5. Organization Membership Fixtures

| User ID | Organization ID | Role |
|---|---|---|
| USER-004 | ORG-001 | Owner |
| USER-005 | ORG-001 | Administrator |
| USER-006 | ORG-001 | Event Manager |
| USER-007 | ORG-001 | Finance Manager |
| USER-008 | ORG-001 | Participant Coordinator |
| USER-009 | ORG-005 | Owner |
| USER-001 | ORG-005 | Event Manager |

The USER-001 membership demonstrates that one account may be a participant and also hold an organization-specific role.

Test that permissions are evaluated using the active organization membership, not merely the user's account type.

Also create fixtures for:
- Removed membership.
- Pending membership invitation, if invitation workflow is implemented.
- Attempted second owner.
- User with memberships in multiple organizations.

Do not create an unapproved custom role or custom permission system.

## 6. Organization Verification Fixtures

| ID | Organization | Application state | Scenario |
|---|---|---|---|
| VER-001 | ORG-001 | Approved | Normal verified organization |
| VER-002 | ORG-002 | Pending | Waiting for review |
| VER-003 | ORG-003 | Returned for Correction | Resubmission workflow |
| VER-004 | ORG-004 | Rejected | Rejected application |
| VER-005 | ORG-005 | Approved | Second verified organization |

For VER-003, preserve:
- Original application ID.
- Initial submitted data.
- Administrator correction feedback.
- Organization's updated submission.
- Revision history.

Resubmission must retain the same application identity.

Use fictional documents or generated test files only. Never use real organizational legal documents.

## 7. Event Fixtures

Create the following events.

| ID | Event title | Organization | Category | Format | Status |
|---|---|---|---|---|---|
| EVT-001 | Web Development Fundamentals | ORG-001 | Training | Physical | Registration Open |
| EVT-002 | AI Innovation Workshop | ORG-001 | Workshop | Hybrid | Registration Open |
| EVT-003 | Digital Transformation Conference | ORG-005 | Conference | Physical | Published |
| EVT-004 | Community Technology Seminar | ORG-005 | Seminar | Online | Registration Closed |
| EVT-005 | Advanced JavaScript Training | ORG-001 | Training | Physical | Completed |
| EVT-006 | Unpublished Design Workshop | ORG-001 | Workshop | Online | Draft |
| EVT-007 | Community Leadership Program | ORG-002 | Training | Physical | Draft |
| EVT-008 | Cancelled Entrepreneurship Workshop | ORG-001 | Workshop | Hybrid | Cancelled |

Use fictional descriptions, objectives, schedules, and venue information.

Use Africa/Addis_Ababa as the initial event timezone.

### Event configuration fixtures

| Event ID | Registration type | Approval mode | Capacity | Price |
|---|---|---|---:|---:|
| EVT-001 | Free | Automatic | 50 | ETB 0 |
| EVT-002 | Free | Manual | 30 | ETB 0 |
| EVT-003 | Paid | Not applicable | 100 | ETB 500 |
| EVT-004 | Free | Automatic | 40 | ETB 0 |
| EVT-005 | Free | Automatic | 25 | ETB 0 |
| EVT-006 | Free | Automatic | 20 | ETB 0 |
| EVT-007 | Free | Manual | 20 | ETB 0 |
| EVT-008 | Free | Automatic | 30 | ETB 0 |

Include an additional unlimited-capacity event fixture for capacity-rule testing.

Use separate fixtures for:
- Registration not yet open.
- Registration deadline passed.
- Event with full capacity.
- Event with one remaining seat.
- Event with no registrations.
- Event with custom registration questions.

Draft events belonging to unverified organizations must remain unpublished.

## 8. Registration Fixtures

| ID | Participant | Event | Registration status | Payment status |
|---|---|---|---|---|
| REG-001 | USER-001 | EVT-001 | Confirmed | Not Required |
| REG-002 | USER-002 | EVT-001 | Confirmed | Not Required |
| REG-003 | USER-003 | EVT-001 | Cancelled | Not Required |
| REG-004 | USER-001 | EVT-002 | Pending Approval | Not Required |
| REG-005 | USER-002 | EVT-002 | Confirmed | Not Required |
| REG-006 | USER-003 | EVT-003 | Confirmed | Paid |
| REG-007 | USER-001 | EVT-003 | Pending Payment | Pending |
| REG-008 | USER-002 | EVT-003 | Pending Payment | Failed |

Use the following additional scenarios:

- Pending manual approval.
- Rejected manual registration.
- Cancelled registration.
- New registration after cancellation.
- Registration with a payment reservation.
- Expired payment reservation.
- Confirmed registration with a ticket.
- Registration with historical custom-question answers.

### Registration snapshot fixture

For REG-001, create a registration question snapshot:

- Original question: "What is your experience level?"
- Original options: Beginner, Intermediate, Advanced.
- Submitted answer: Beginner.

Then update the event's current question.

Verify that REG-001 still retains its original question and submitted answer.

### Capacity fixtures

Prepare separate test datasets for:
- One remaining available seat.
- Fully occupied event.
- Multiple simultaneous registration attempts.
- Pending manual approvals.
- Expired temporary reservations.
- Unlimited-capacity event.

Use isolated database state for concurrency tests.

## 9. Payment Fixtures

Use fictional payment records and mocked Chapa responses.

| ID | Registration | Amount | Currency | Payment status |
|---|---|---:|---|---|
| PAY-001 | REG-006 | 500 | ETB | Successful |
| PAY-002 | REG-007 | 500 | ETB | Pending |
| PAY-003 | REG-008 | 500 | ETB | Failed |

### Payment scenarios

Create controlled mock responses for:

1. Successful payment with matching amount and currency.
2. Failed payment.
3. Pending payment.
4. Incorrect amount.
5. Incorrect currency.
6. Invalid webhook signature.
7. Duplicate webhook delivery.
8. Expired reservation.
9. Late payment after reservation expiration.
10. Provider unavailable.
11. Verification timeout.
12. Valid payment response with an unexpected transaction reference.

Requirements:
- Use ETB as the initial currency.
- Do not generate real transactions.
- Do not store real provider credentials.
- Do not mark a registration confirmed based only on a browser redirect.
- Use stable mocked transaction references.
- Ensure webhook tests are repeatable and idempotent.

Example mock transaction references:

- `CHAPA-TEST-0001`
- `CHAPA-TEST-0002`
- `CHAPA-TEST-0003`

These are fictional identifiers, not actual Chapa transactions.

## 10. Ticket and Attendance Fixtures

| ID | Registration | Ticket state | Attendance |
|---|---|---|---|
| TKT-001 | REG-001 | Valid | Not Checked In |
| TKT-002 | REG-002 | Valid | Checked In |
| TKT-003 | REG-006 | Valid | Not Checked In |

Additional fixtures:
- Invalid QR token.
- Tampered QR payload.
- Ticket belonging to another event.
- Duplicate check-in attempt.
- Ticket for an unconfirmed registration.

QR test payloads should be generated by the application during test setup. Do not hardcode production signing secrets or expose private ticket credentials in test reports.

## 11. Notification Fixtures

Create sample notifications for:

- Registration confirmed.
- Payment successful.
- Payment failed.
- Registration cancelled.
- Event schedule changed.
- Event cancelled.
- Registration opening.
- Registration closing.
- Organization verification approved.
- Organization verification returned for correction.
- New event announcement.

Use different recipient accounts to test notification ownership and isolation.

Include:
- Unread notification.
- Read notification.
- Multiple notifications.
- Notification delivered while user is offline.
- Duplicate delivery attempt.

## 12. Announcement Fixtures

Create announcements for EVT-001 and EVT-002.

Example:
- Title: "Training Schedule Update"
- Message: "The event schedule has been updated. Please review the latest program details."
- Organization: ORG-001

Test that:
- Eligible registered participants receive the announcement.
- Unrelated users do not receive it.
- Announcement records remain available after disconnection.
- Unauthorized organization staff cannot publish announcements.

## 13. File Upload Fixtures

Generate fictional files for controlled upload testing.

| File | Format | Purpose |
|---|---|---|
| valid-logo.png | PNG | Organization logo |
| valid-event.webp | WebP | Event image |
| valid-verification.pdf | PDF | Verification document |
| valid-document.jpg | JPG | Verification document |
| unsupported-file.exe | EXE | Rejection scenario |
| oversized-image.png | PNG | File-size rejection |
| oversized-document.pdf | PDF | File-size rejection |

Initial provisional limits:
- Logo and event images: 5 MB.
- Verification documents: 10 MB.

Verify both declared MIME type and actual file content where appropriate.

Use a controlled test Cloudinary account or mocked upload service.

## 14. AI Test Fixtures

Prepare controlled input and expected constraints.

### Event description assistant

Input:
- Event title.
- Category.
- Objectives.
- Schedule.
- Audience.
- Format.

Expected:
- Draft description based on supplied information.
- No invented venue, date, price, or certification.
- No automatic publication.

### Event discovery assistant

Queries:
- "Find upcoming free workshops."
- "Find online training events."
- "Find events related to web development."

Expected:
- Results reference real event records from the test database.
- Draft, cancelled, and inaccessible events are excluded.

### FAQ assistant

Questions:
- "How do I register for an event?"
- "Can I cancel my registration?"
- "How can an organization become verified?"

Expected:
- Responses are grounded in approved test documentation.
- No private participant information is disclosed.
- Unknown information is acknowledged rather than invented.

## 15. Platform Administration Fixtures

Use USER-010 as the platform administrator.

Prepare records for:
- Pending organization verification.
- Approved organization.
- Rejected organization.
- Multiple participant accounts.
- Multiple organization memberships.
- Published event.
- Draft event.
- Completed event.
- Cancelled event.

Verify that administration endpoints return only authorized platform information.

Never include:
- Password hashes.
- Session tokens.
- OAuth access tokens.
- Payment provider secrets.
- Private verification document contents.
- Private registration answers.

## 16. Security Test Fixtures

Prepare controlled scenarios for:

- Invalid authentication session.
- Expired session.
- Unauthorized organization membership.
- Cross-organization resource identifier.
- Participant accessing another participant's data.
- Invalid webhook signature.
- Malformed JSON payload.
- SQL injection test string.
- XSS test string.
- CSRF test request.
- Oversized file.
- Unauthorized room identifier.

Use harmless test payloads in isolated environments.

## 17. Database Seeding Strategy

Organize test data into reusable seed groups.

Suggested structure:

`prisma/seed/`

- `users.seed.js`
- `organizations.seed.js`
- `memberships.seed.js`
- `verification.seed.js`
- `events.seed.js`
- `registrations.seed.js`
- `payments.seed.js`
- `tickets.seed.js`
- `notifications.seed.js`

These are proposed implementation filenames, not files that must be created during documentation.

Requirements:
- Seed scripts must be repeatable.
- Use stable fixture identifiers where appropriate.
- Avoid duplicate records.
- Support resetting the isolated test database.
- Do not seed production databases.
- Keep fixture relationships valid.
- Use transactions where appropriate.

## 18. Environment Variables

Use environment-specific test configuration.

Example variable names:

- `NODE_ENV=test`
- `DATABASE_URL`
- `SESSION_SECRET`
- `CLOUDINARY_CLOUD_NAME`
- `CLOUDINARY_API_KEY`
- `CLOUDINARY_API_SECRET`
- `CHAPA_SECRET_KEY`
- `CHAPA_WEBHOOK_SECRET`
- `AI_API_KEY`

Use mock providers for external integrations whenever possible.

Do not put actual credentials in this document, source control, or test fixtures.

## 19. Test Data Cleanup

After each independent test suite:

- Remove temporary records.
- Clear test notifications.
- Reset test payment states.
- Remove temporary file uploads.
- Clear expired reservations.
- Reset mock webhook records.
- Restore deterministic database state.

For concurrent registration and payment tests, ensure that each test starts with a known capacity and reservation state.

## 20. Completion Criteria

- [ ] Fictional user fixtures are defined.
- [ ] All five organization roles are represented.
- [ ] Multiple-organization membership is represented.
- [ ] Verification states are represented.
- [ ] Event categories, formats, and statuses are represented.
- [ ] Free and paid registration scenarios are represented.
- [ ] Manual and automatic approval are represented.
- [ ] Capacity and reservation edge cases are represented.
- [ ] Payment success, failure, duplication, and expiration are represented.
- [ ] QR and attendance scenarios are represented.
- [ ] Notification and announcement scenarios are represented.
- [ ] AI test scenarios are represented.
- [ ] Security fixtures are represented.
- [ ] Test data is isolated from production.

---

**End of Test Data Specification**