# EthioConnect Test Cases

**File:** `docs/testing/test-cases.md`  
**Version:** 1.0  
**Status:** Initial test specification  
**Related document:** `docs/testing/testing-strategy.md`

---

## 1. Purpose

Define functional, integration, authorization, security, and failure test cases for EthioConnect.

These test cases serve as the verification reference during implementation and regression testing.

## 2. Test Case Convention

### Priority levels

| Priority | Meaning |
|---|---|
| P0 | Critical: security, payments, data integrity, or core business rules |
| P1 | High: essential user workflows |
| P2 | Medium: supporting functionality and usability |

### Execution status

Use these statuses when executing tests:

- Not Run
- Passed
- Failed
- Blocked
- Not Applicable

### Test case format

Every test includes:
- Test ID
- Module
- Priority
- Preconditions
- Test steps
- Expected result

---

## 3. Authentication and Account Management

| ID | Priority | Scenario | Expected result |
|---|---|---|---|
| AUTH-TC-001 | P1 | Register participant with valid information | Account is created successfully |
| AUTH-TC-002 | P1 | Register using an existing email | Duplicate account is rejected |
| AUTH-TC-003 | P1 | Register with invalid email | Validation error is returned |
| AUTH-TC-004 | P1 | Register with missing required fields | Required-field validation is returned |
| AUTH-TC-005 | P1 | Login with correct credentials | Authenticated session is established |
| AUTH-TC-006 | P1 | Login with incorrect password | Authentication is rejected |
| AUTH-TC-007 | P0 | Access protected endpoint without authentication | Request is rejected |
| AUTH-TC-008 | P1 | Logout and reuse invalidated session | Access is rejected |
| AUTH-TC-009 | P1 | Authenticate using Google OAuth | Valid OAuth callback establishes a session |
| AUTH-TC-010 | P1 | Authenticate using GitHub OAuth | Valid OAuth callback establishes a session |
| AUTH-TC-011 | P0 | Attempt invalid OAuth state or callback | Authentication is rejected |
| AUTH-TC-012 | P0 | Attempt unauthorized OAuth account linking | Account linking is rejected |
| AUTH-TC-013 | P1 | Request password recovery | Generic recovery response is returned |
| AUTH-TC-014 | P1 | Submit valid password reset token | Password is updated securely |
| AUTH-TC-015 | P0 | Reuse expired or consumed reset token | Password reset is rejected |
| AUTH-TC-016 | P1 | Access current user profile | Only authenticated user's profile is returned |

Email verification delivery is deferred until a verified sending domain is available. Do not treat the absence of live email delivery as a failed current-scope feature.

---

## 4. Organization Registration and Verification

| ID | Priority | Scenario | Expected result |
|---|---|---|---|
| ORG-TC-001 | P1 | Register a new organization | Organization is created with pending verification |
| ORG-TC-002 | P1 | Submit valid verification information | Verification application is submitted |
| ORG-TC-003 | P1 | Submit incomplete verification information | Validation identifies missing information |
| ORG-TC-004 | P0 | Unverified organization attempts event publication | Publication is rejected |
| ORG-TC-005 | P1 | Unverified organization creates an event draft | Draft is saved successfully |
| ORG-TC-006 | P1 | Organization views verification status | Current status and feedback are displayed |
| ORG-TC-007 | P0 | Admin returns application for correction | Existing application is returned with feedback |
| ORG-TC-008 | P0 | Organization edits and resubmits returned application | Same application identity is retained |
| ORG-TC-009 | P0 | Resubmission after correction | Previous revision history remains available |
| ORG-TC-010 | P0 | Unauthorized user attempts verification decision | Request is rejected |
| ORG-TC-011 | P1 | Admin approves valid application | Organization becomes verified |
| ORG-TC-012 | P1 | Admin rejects application with reason | Rejection and reason are recorded |
| ORG-TC-013 | P0 | Organization attempts to bypass verification through direct API request | Publication remains blocked |

---

## 5. Organization Membership and Roles

Approved roles:

1. Owner
2. Administrator
3. Event Manager
4. Finance Manager
5. Participant Coordinator

| ID | Priority | Scenario | Expected result |
|---|---|---|---|
| ROLE-TC-001 | P0 | Owner accesses organization management | Access is granted |
| ROLE-TC-002 | P0 | Administrator performs permitted staff management | Authorized operation succeeds |
| ROLE-TC-003 | P0 | Event Manager creates and manages events | Permitted event operations succeed |
| ROLE-TC-004 | P0 | Finance Manager views financial records | Financial information is accessible |
| ROLE-TC-005 | P0 | Finance Manager attempts to mark payment as paid manually | Request is rejected |
| ROLE-TC-006 | P0 | Participant Coordinator manages participant operations | Permitted participant operations succeed |
| ROLE-TC-007 | P0 | User accesses another organization's private resources | Access is denied |
| ROLE-TC-008 | P0 | User belongs to multiple organizations | Each organization's role is enforced independently |
| ROLE-TC-009 | P0 | Attempt to create a second owner | Operation is rejected |
| ROLE-TC-010 | P0 | Attempt to remove or demote the only owner without valid ownership transition | Operation is rejected |
| ROLE-TC-011 | P0 | Removed member attempts to reuse organization access | Access is denied |
| ROLE-TC-012 | P1 | User switches between organization memberships | Correct organization context and permissions are applied |

---

## 6. Event Management

| ID | Priority | Scenario | Expected result |
|---|---|---|---|
| EVT-TC-001 | P1 | Create an event with valid information | Draft event is created |
| EVT-TC-002 | P1 | Create event with missing required information | Validation error is returned |
| EVT-TC-003 | P1 | Create physical event | Physical venue fields are validated |
| EVT-TC-004 | P1 | Create online event | Online participation information is validated |
| EVT-TC-005 | P1 | Create hybrid event | Physical and online information are supported |
| EVT-TC-006 | P1 | Select each supported event category | Category is saved correctly |
| EVT-TC-007 | P0 | Unverified organization publishes event | Publication is rejected |
| EVT-TC-008 | P1 | Verified organization publishes valid event | Event becomes publicly visible |
| EVT-TC-009 | P1 | Edit an unpublished event | Changes are saved |
| EVT-TC-010 | P0 | Attempt unauthorized event modification | Request is rejected |
| EVT-TC-011 | P1 | Cancel an event without a reason | Validation rejects cancellation |
| EVT-TC-012 | P1 | Cancel an event with a valid reason | Event is cancelled and existing records remain |
| EVT-TC-013 | P0 | Cancelled event receives a new registration | Registration is rejected |
| EVT-TC-014 | P1 | Event reaches registration closing date | New registrations are blocked |
| EVT-TC-015 | P1 | Event completes | Event status is updated appropriately |

---

## 7. Registration Management

| ID | Priority | Scenario | Expected result |
|---|---|---|---|
| REG-TC-001 | P1 | Authenticated participant registers for open event | Registration is created |
| REG-TC-002 | P1 | Visitor attempts registration without authentication | Request is rejected |
| REG-TC-003 | P1 | Register outside registration window | Request is rejected |
| REG-TC-004 | P1 | Register for cancelled event | Request is rejected |
| REG-TC-005 | P0 | Register when limited capacity is full | Request is rejected |
| REG-TC-006 | P0 | Two participants attempt to reserve the last available seat simultaneously | Capacity is never exceeded |
| REG-TC-007 | P1 | Automatic free registration succeeds | Registration is confirmed immediately after validation |
| REG-TC-008 | P1 | Manual free registration is submitted | Registration becomes pending approval |
| REG-TC-009 | P0 | Pending manual registration is created | It does not consume confirmed capacity |
| REG-TC-010 | P1 | Organization approves pending registration | Capacity is allocated and registration is confirmed |
| REG-TC-011 | P0 | Organization approves registration when no capacity remains | Approval is rejected |
| REG-TC-012 | P1 | Organization rejects pending registration | Registration is rejected |
| REG-TC-013 | P1 | Participant cancels an eligible registration | Registration is cancelled |
| REG-TC-014 | P0 | Participant attempts cancellation after configured deadline | Cancellation is rejected |
| REG-TC-015 | P1 | Participant registers again after cancellation while registration remains open | New registration is created |
| REG-TC-016 | P0 | Participant accesses another user's registration | Access is denied |
| REG-TC-017 | P1 | Organization adds custom registration questions | Questions appear in registration form |
| REG-TC-018 | P0 | Organization edits custom questions after registration submission | Existing registration retains its question snapshot |
| REG-TC-019 | P1 | Register for unlimited-capacity event | Registration is not blocked by a finite capacity limit |

---

## 8. Payments and Chapa Integration

| ID | Priority | Scenario | Expected result |
|---|---|---|---|
| PAY-TC-001 | P1 | Initiate payment for valid paid registration | Checkout session is created |
| PAY-TC-002 | P1 | Initiate payment for free event | Paid checkout is not created |
| PAY-TC-003 | P0 | Verify payment with correct amount and ETB currency | Payment can be confirmed |
| PAY-TC-004 | P0 | Provider reports incorrect amount | Payment is not confirmed |
| PAY-TC-005 | P0 | Provider reports incorrect currency | Payment is not confirmed |
| PAY-TC-006 | P0 | Browser redirects to success page without verified payment | Registration remains unconfirmed |
| PAY-TC-007 | P0 | Invalid webhook signature | Webhook is rejected |
| PAY-TC-008 | P0 | Duplicate authenticated webhook is received | Processing is idempotent |
| PAY-TC-009 | P0 | Payment verification reports failure | Registration is not confirmed |
| PAY-TC-010 | P0 | Payment reservation expires | Reserved capacity is released |
| PAY-TC-011 | P0 | Late payment arrives after reservation expiration | Reconciliation prevents capacity overselling |
| PAY-TC-012 | P0 | Finance Manager attempts manual payment confirmation | Request is rejected |
| PAY-TC-013 | P1 | Finance Manager views payment records | Authorized records are displayed |
| PAY-TC-014 | P0 | Unauthorized organization requests another organization's payment | Access is denied |
| PAY-TC-015 | P1 | Payment provider is unavailable | Failure is handled safely and no false confirmation occurs |

No refunds are supported in the initial scope.

---

## 9. Tickets and Attendance

| ID | Priority | Scenario | Expected result |
|---|---|---|---|
| TKT-TC-001 | P1 | Retrieve ticket for confirmed registration | Valid QR ticket is returned |
| TKT-TC-002 | P0 | Retrieve ticket for unconfirmed registration | Ticket is not issued |
| TKT-TC-003 | P0 | Attempt to generate duplicate ticket for one registration | One valid ticket identity is maintained |
| ATT-TC-001 | P1 | Scan valid ticket for correct event | Attendance is recorded |
| ATT-TC-002 | P0 | Scan ticket belonging to another event | Check-in is rejected |
| ATT-TC-003 | P0 | Scan ticket twice | Duplicate check-in is rejected |
| ATT-TC-004 | P0 | Scan invalid or tampered QR data | Check-in is rejected |
| ATT-TC-005 | P0 | Unauthorized staff attempts check-in | Request is rejected |
| ATT-TC-006 | P1 | Authorized staff views event attendance | Event attendance list is returned |

Attendance is tracked once per event, not separately per session.

---

## 10. Announcements and Notifications

| ID | Priority | Scenario | Expected result |
|---|---|---|---|
| NOT-TC-001 | P1 | Organization publishes announcement | Announcement is persisted |
| NOT-TC-002 | P0 | Announcement is delivered to event participants | Only eligible participants receive it |
| NOT-TC-003 | P1 | Registration is confirmed | Participant notification is created |
| NOT-TC-004 | P1 | Payment succeeds | Participant receives payment notification |
| NOT-TC-005 | P1 | Event is cancelled | Relevant participants are notified |
| NOT-TC-006 | P1 | Event schedule changes | Relevant participants are notified |
| NOT-TC-007 | P1 | Organization verification status changes | Organization receives notification |
| NOT-TC-008 | P1 | User marks notification as read | Read status is updated |
| NOT-TC-009 | P0 | User accesses another user's notification | Access is denied |
| NOT-TC-010 | P0 | Notification delivery fails temporarily | Persisted notification remains available |
| NOT-TC-011 | P1 | User reconnects after being offline | Missed notifications are synchronized |
| NOT-TC-012 | P0 | Duplicate event delivery occurs | Duplicate persisted notification is prevented |

---

## 11. WebSocket Testing

| ID | Priority | Scenario | Expected result |
|---|---|---|---|
| WS-TC-001 | P1 | Authenticated user connects | Connection succeeds |
| WS-TC-002 | P0 | Invalid session connects | Connection is rejected |
| WS-TC-003 | P0 | User attempts unauthorized room access | Access is rejected |
| WS-TC-004 | P1 | Authorized organization member joins organization room | Room membership succeeds |
| WS-TC-005 | P0 | User attempts another organization's room | Access is denied |
| WS-TC-006 | P1 | New notification is persisted and emitted | Correct user receives event |
| WS-TC-007 | P1 | Registration is confirmed | Authorized organization dashboard receives update |
| WS-TC-008 | P1 | Payment status changes after trusted verification | Authorized dashboard receives update |
| WS-TC-009 | P1 | Eligible participant receives announcement | Correct participant receives event |
| WS-TC-010 | P0 | Client attempts to submit trusted payment status directly | Operation is not accepted |
| WS-TC-011 | P1 | Connection is interrupted and restored | Client reconnects and synchronizes missed notifications |

---

## 12. Platform Administration

| ID | Priority | Scenario | Expected result |
|---|---|---|---|
| ADM-TC-001 | P0 | Unauthenticated user accesses admin endpoint | Request is rejected |
| ADM-TC-002 | P0 | Non-admin user accesses admin endpoint | Request is rejected |
| ADM-TC-003 | P1 | Platform admin views dashboard | Platform summary is returned |
| ADM-TC-004 | P1 | Platform admin views organizations | Organization directory is returned |
| ADM-TC-005 | P1 | Platform admin views users | User directory is returned |
| ADM-TC-006 | P1 | Platform admin views events | Event directory is returned |
| ADM-TC-007 | P1 | Platform admin views event details | Read-only event information is returned |
| ADM-TC-008 | P0 | Platform admin attempts an unapproved event-management action | Operation is rejected |
| ADM-TC-009 | P0 | Platform admin attempts to access private user credentials | Sensitive information is never returned |
| ADM-TC-010 | P1 | Platform admin views platform settings | Approved configuration information is returned |

All platform administrators have equal privileges. Do not implement Super Admin or Moderator distinctions.

---

## 13. AI Features

| ID | Priority | Scenario | Expected result |
|---|---|---|---|
| AI-TC-001 | P1 | Generate an event description from supplied facts | Draft description is returned |
| AI-TC-002 | P0 | AI description attempts automatic event publication | Publication does not occur |
| AI-TC-003 | P1 | Search events through AI discovery | Results reference actual eligible public events |
| AI-TC-004 | P0 | AI invents an unavailable event | Unsupported event is not presented as real |
| AI-TC-005 | P1 | Ask a question answered by approved documentation | Grounded answer is returned |
| AI-TC-006 | P0 | Ask for another user's private registration details | Private information is not disclosed |
| AI-TC-007 | P0 | Ask AI to invent payment status | AI does not invent or confirm payment |
| AI-TC-008 | P1 | AI provider is unavailable | Graceful failure is returned |
| AI-TC-009 | P1 | Usage limit is reached | Additional requests are controlled |

---

## 14. File Upload and Storage

| ID | Priority | Scenario | Expected result |
|---|---|---|---|
| FILE-TC-001 | P1 | Upload valid organization logo | Authorized upload succeeds |
| FILE-TC-002 | P1 | Upload valid event image | Authorized upload succeeds |
| FILE-TC-003 | P1 | Upload valid verification document | Private upload succeeds |
| FILE-TC-004 | P0 | Upload unsupported file type | Upload is rejected |
| FILE-TC-005 | P0 | Upload file exceeding configured limit | Upload is rejected |
| FILE-TC-006 | P0 | Unauthorized user accesses private verification document | Access is denied |
| FILE-TC-007 | P0 | Client attempts unauthorized Cloudinary operation | Operation is rejected |
| FILE-TC-008 | P1 | Delete an eligible file through authorized workflow | Metadata and stored file are handled consistently |

Initial proposed limits are 5 MB for logos and event images and 10 MB for verification documents. Treat them as provisional until implementation configuration is finalized.

---

## 15. Search, Filtering, and Pagination

| ID | Priority | Scenario | Expected result |
|---|---|---|---|
| SEARCH-TC-001 | P1 | Search public events by title | Matching public events are returned |
| SEARCH-TC-002 | P1 | Filter events by category | Correct category results are returned |
| SEARCH-TC-003 | P1 | Filter events by format | Correct format results are returned |
| SEARCH-TC-004 | P1 | Search public organization directory | Matching eligible organizations are returned |
| SEARCH-TC-005 | P1 | Filter organization events by status | Correct events are returned |
| SEARCH-TC-006 | P1 | Request next page of results | Correct page is returned |
| SEARCH-TC-007 | P2 | Search with no matching records | Appropriate empty state is returned |
| SEARCH-TC-008 | P0 | Attempt to discover private or unpublished events through public search | Restricted events are excluded |

---

## 16. Cross-Cutting Security Tests

| ID | Priority | Scenario | Expected result |
|---|---|---|---|
| SEC-TC-001 | P0 | Submit SQL injection payload | Query remains safe |
| SEC-TC-002 | P0 | Submit malicious input to rendered content | XSS is prevented |
| SEC-TC-003 | P0 | Attempt CSRF against protected browser operation | Request is appropriately protected |
| SEC-TC-004 | P0 | Attempt unauthorized cross-organization resource access | Request is rejected |
| SEC-TC-005 | P0 | Attempt access to private files through guessed identifiers | Access is denied |
| SEC-TC-006 | P0 | Inspect API error responses | Secrets and stack traces are not exposed |
| SEC-TC-007 | P1 | Exceed sensitive endpoint rate limit | Requests are throttled |
| SEC-TC-008 | P0 | Submit malformed request payload | Validation rejects unsafe input |
| SEC-TC-009 | P0 | Attempt to reuse invalidated session | Access is rejected |
| SEC-TC-010 | P0 | Attempt to modify payment or registration ownership through request manipulation | Unauthorized changes are rejected |

---

## 17. Responsive Interface Tests

Test the main public, participant, organization, authentication, and administration interfaces.

| ID | Priority | Scenario | Expected result |
|---|---|---|---|
| UI-TC-001 | P1 | Open homepage at 320px width | No unintended horizontal overflow |
| UI-TC-002 | P1 | Open participant dashboard on mobile | Content remains usable |
| UI-TC-003 | P1 | Open organization dashboard on tablet | Navigation and cards adapt |
| UI-TC-004 | P1 | Open admin tables on mobile | Responsive cards or usable alternative layout |
| UI-TC-005 | P1 | Navigate using keyboard | Interactive controls remain accessible |
| UI-TC-006 | P1 | Validate form labels and error messages | Inputs have accessible labels and feedback |
| UI-TC-007 | P2 | Check status badge contrast | Text remains distinguishable |

Test viewports:

- 320 × 640
- 375 × 812
- 390 × 844
- 768 × 1024
- 1024 × 768
- 1366 × 768
- 1440 × 900
- 1920 × 1080

---

## 18. Regression Testing

Run relevant regression tests after changes to:

- Authentication and session handling.
- Organization membership and authorization.
- Event lifecycle.
- Registration capacity logic.
- Payment verification and webhooks.
- QR ticket generation and attendance.
- Notifications and WebSockets.
- Database constraints and migrations.
- Shared UI components.

P0 tests must be included in the critical regression suite.

---

## 19. Test Execution Record

Use this template during implementation:

| Field | Value |
|---|---|
| Test ID | Example: PAY-TC-008 |
| Build / Commit | Git commit hash |
| Environment | Local / Test / Staging |
| Tester | Responsible developer |
| Execution date | Date and time |
| Status | Not Run / Passed / Failed / Blocked |
| Actual result | Observed behavior |
| Evidence | Test output, screenshot, or log |
| Defect ID | Associated issue, if applicable |

## 20. Completion Criteria

A module is ready for approval when:

- All applicable P0 tests pass.
- All applicable P1 tests pass or have explicitly accepted exceptions.
- No unresolved critical security or data-integrity defects remain.
- Regression tests pass.
- Test evidence is recorded.
- API and acceptance-test documentation remain aligned with the implementation.

---

**End of Test Cases**