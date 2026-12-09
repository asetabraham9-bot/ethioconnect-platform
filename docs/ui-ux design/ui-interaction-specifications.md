# EC-UX-006: UI Interaction Specifications

**Project:** EthioConnect  
**Document ID:** EC-UX-006  
**Version:** 0.1  
**Status:** Proposed  
**Location:** `docs/ui-ux/ui-interaction-specifications.md`

---

## 1. Purpose

Define the expected interaction behavior and visual feedback across EthioConnect.

This document guides:

- Google Stitch interface generation.
- Interactive prototype design.
- User feedback and error handling.
- Responsive interaction patterns.
- React component implementation.

All interactions must respect approved business rules, authentication requirements, and authorization permissions.

## 2. General Interaction Principles

1. Provide immediate and understandable feedback.
2. Make important actions visually distinguishable.
3. Prevent accidental destructive operations.
4. Preserve user input when recoverable errors occur.
5. Clearly communicate processing and waiting states.
6. Avoid duplicate submissions.
7. Keep interactions accessible on touch and keyboard devices.
8. Never communicate an operation as successful before backend confirmation.

## 3. Standard Interaction States

Interactive components should support relevant states.

| State | Expected Behavior |
|---|---|
| Default | Normal interactive appearance |
| Hover | Subtle visual feedback |
| Focus | Visible keyboard focus |
| Active | Indicates interaction |
| Disabled | Clearly unavailable |
| Loading | Indicates ongoing operation |
| Success | Confirms completed operation |
| Error | Explains failure and recovery |
| Empty | Explains missing information |

Components should not implement meaningless states merely for visual completeness.

## 4. Buttons and Actions

### 4.1 Button Types

| Type | Usage |
|---|---|
| Primary | Main page action |
| Secondary | Supporting action |
| Outline | Alternative action |
| Ghost | Low-emphasis action |
| Destructive | Deletion, cancellation, suspension |

### 4.2 Interaction Rules

- Show a visible hover and focus state.
- Display loading feedback during asynchronous operations.
- Prevent duplicate submissions while processing.
- Keep button labels descriptive.
- Require confirmation for destructive actions.
- Provide clear success or failure feedback.

Examples:

- Publish Event
- Save Draft
- Approve Registration
- Cancel Event
- Suspend Organization
- Delete Account

## 5. Form Interactions

### 5.1 General Form Behavior

Forms must provide:

- Visible labels.
- Required-field indicators.
- Helpful input hints.
- Appropriate validation.
- Inline error messages.
- Submission feedback.
- Protection against duplicate submission.
- Clear cancellation or navigation actions.

### 5.2 Validation Behavior

Validation should happen at appropriate times:

- Basic format validation during input or when leaving a field.
- Required-field validation on submission.
- Business-rule validation after server responses.
- Clear error messages near the affected fields.

Do not show errors before users have had a reasonable opportunity to provide input.

### 5.3 Long Forms

For organization verification and event creation:

- Divide content into logical sections.
- Use clear section headings.
- Preserve entered information when navigating between sections.
- Show missing required fields.
- Provide a clear final submission action.
- Distinguish saving a draft from publishing or submitting.

### 5.4 File Uploads

Display:

- Accepted file types.
- Maximum file size.
- Upload progress.
- Successful upload state.
- Failed upload state.
- Remove or replace action where permitted.

Verification documents must display an appropriate privacy notice.

## 6. Authentication Interactions

### 6.1 Login

Expected behavior:

1. User enters email and password.
2. User submits the form.
3. Validation is performed.
4. Loading state appears.
5. On success, user enters the appropriate application area.
6. On failure, an understandable error appears.

Google and GitHub authentication options must be clearly visible.

### 6.2 Registration

Participant registration and organization registration must be clearly separated.

Participants provide the required account information.

Organizations begin the organization onboarding process.

OAuth users must not be forced to provide organization details or participant-only information during authentication.

### 6.3 Session and Access Errors

When authentication expires:

- Inform the user when interaction cannot continue.
- Attempt the approved session-refresh process.
- Preserve recoverable form data where possible.
- Redirect to login if reauthentication is required.

Do not expose authentication tokens in interface messages or URLs.

## 7. Public Event Discovery

### 7.1 Search and Filters

Users should be able to:

- Search events.
- Filter by category.
- Filter by location.
- Filter by date.
- Filter by format.
- Filter by price.

Interaction behavior:

- Search input should provide clear feedback.
- Active filters should be visible.
- Users should be able to remove individual filters.
- Provide a clear-all action.
- Display an empty state when no matching events exist.
- Keep filter controls usable on mobile.

### 7.2 Event Cards

Each card should present relevant information:

- Event title.
- Organization.
- Date.
- Location or format.
- Price where applicable.
- Relevant registration availability information.
- Event image.

Clicking the card opens event details.

## 8. Event Creation and Management

### 8.1 Create Event

The event creation experience should use logical sections:

1. Basic information.
2. Description and objectives.
3. Event format and location.
4. Schedule and sessions.
5. Registration configuration.
6. Capacity and pricing.
7. Custom registration questions.
8. Media.
9. Review and publication.

Users should be able to save unpublished drafts.

### 8.2 Edit Event

- Existing information must be prefilled.
- Editable fields must be clearly identified.
- Saving changes must provide feedback.
- Changes must not silently overwrite unrelated information.
- Historical registration-question snapshots must remain unchanged.

### 8.3 Publish Event

Before publication:

- Validate required information.
- Check organization verification and permissions.
- Present a clear summary of publication requirements.
- Provide a confirmation action where appropriate.

Unverified organizations cannot publish events.

### 8.4 Event Cancellation

Cancellation requires:

- A mandatory cancellation reason.
- Clear explanation of consequences.
- Confirmation before submission.
- Processing feedback.
- Confirmation after successful cancellation.

After cancellation, new registrations must be blocked and existing participants notified through the approved notification system.

## 9. Registration Interactions

### 9.1 Registration Form

The registration interface must:

- Display relevant event information.
- Present required and optional fields clearly.
- Render event-specific custom questions.
- Validate submitted answers.
- Allow users to review their information.
- Clearly communicate the next step.

Participants register individually.

### 9.2 Free Registration

For automatic approval:

1. Participant submits registration.
2. System validates eligibility and availability.
3. Registration is confirmed if all checks pass.
4. Confirmation is displayed.
5. QR ticket becomes available for the confirmed registration.

For manual approval:

1. Participant submits registration.
2. Registration enters pending approval.
3. Capacity is not consumed yet.
4. Organization reviews the request.
5. If approved, capacity is rechecked and allocated transactionally.
6. Participant receives the decision through in-app notification.

### 9.3 Paid Registration

Expected interface flow:

1. Display event price and registration summary.
2. Participant proceeds to checkout.
3. Display payment processing information.
4. Redirect to Chapa hosted checkout.
5. Provide a clear return state.
6. Display the payment result only after backend verification.
7. Provide access to the confirmed ticket when payment is verified.

Failed or unverified payments must never appear as successful.

### 9.4 Registration Cancellation

Before cancellation:

- Explain the cancellation consequences.
- Display applicable event cancellation deadline.
- Ask for confirmation.

After successful cancellation:

- Update the displayed registration status.
- Communicate that capacity has been released.
- Clearly explain that refunds are not supported in the initial release.

Re-registration is permitted if registration remains open and capacity is available.

## 10. Payment Feedback

### 10.1 Payment States

The interface must represent the approved payment states:

- Initiated
- Pending
- Successful
- Failed
- Expired
- Reconciliation Required

### 10.2 Payment State Presentation

| State | Interface Feedback |
|---|---|
| Initiated | Checkout preparation |
| Pending | Payment awaiting verification |
| Successful | Payment verified |
| Failed | Payment unsuccessful |
| Expired | Payment attempt expired |
| Reconciliation Required | Payment requires further review |

### 10.3 Payment Rules

- Never trust a browser redirect as payment proof.
- Do not allow participants to manually mark payments as successful.
- Prevent repeated payment actions while processing.
- Clearly communicate retry availability.
- If payment reconciliation is required, explain that the result is being reviewed.
- Keep payment references and amounts readable.

The final displayed state must come from the backend.

## 11. QR Ticket Interactions

### Participant Ticket

The ticket should display:

- Event title.
- Organization name.
- Participant name.
- Event date and relevant location.
- Ticket status.
- QR code.

Only confirmed registrations receive active tickets.

### Organization Check-in

Expected interaction:

1. Staff opens the event check-in interface.
2. Authorized staff scans a QR ticket.
3. Backend validates the ticket.
4. Interface displays the participant and event information.
5. Successful attendance is recorded.
6. Duplicate check-ins are rejected with clear feedback.

The interface should distinguish:

- Valid ticket.
- Invalid ticket.
- Revoked ticket.
- Already checked-in ticket.
- Unauthorized check-in attempt.

Attendance is recorded once for the whole event.

## 12. Organization Membership Interactions

Organization membership interfaces should support:

- Viewing current members.
- Viewing assigned roles.
- Changing roles where authorized.
- Removing memberships where authorized.
- Confirming important membership changes.

Only approved predefined roles may be assigned.

Membership changes must take effect according to backend authorization rules.

## 13. Organization Verification Interactions

The verification experience must support:

- Completing organization information.
- Uploading required evidence.
- Submitting an application.
- Viewing review status.
- Reading administrator feedback.
- Correcting existing application information.
- Resubmitting the same application.

Display appropriate states:

- Draft
- Submitted
- Under Review
- Returned for Correction
- Approved
- Rejected

The application and its revision history must remain accessible according to authorization rules.

## 14. Finance Interactions

Finance interfaces should provide:

- Payment summaries.
- Payment records.
- Payment attempt details.
- Search and filtering.
- Reconciliation information.
- Clear payment status indicators.

Finance managers can review payment information but cannot manually mark a payment as successful or initiate refunds in the initial release.

## 15. Notification Interactions

The notification experience should support:

- Notification list.
- Unread indicators.
- Read state.
- Notification timestamps.
- Navigation to related records where authorized.
- Empty state.
- Loading state.

Notifications should reflect approved platform events, including:

- Registration confirmation.
- Registration approval or rejection.
- Payment success or failure.
- Event cancellation and schedule changes.
- Organization verification updates.
- Event announcements.

Real-time delivery must not replace persisted notification history.

## 16. AI Interactions

The platform includes three approved AI features.

### 16.1 Event Description Assistant

Expected behavior:

1. Organization user opens the description assistant.
2. User supplies event information or a writing instruction.
3. AI generates a suggested description.
4. User reviews the suggestion.
5. User may edit or discard it.
6. User explicitly saves the approved content.

AI must not publish events automatically or invent factual event information.

### 16.2 Event Discovery Assistant

Expected behavior:

1. Participant opens the discovery assistant.
2. Participant describes interests or preferences.
3. AI helps interpret the request.
4. The platform retrieves matching public events.
5. Results link to actual event details.

AI must not fabricate events, registration availability, or payment status.

### 16.3 FAQ Assistant

Expected behavior:

1. User opens the assistant.
2. User asks a platform or event-related question.
3. AI answers using approved information.
4. Uncertain answers must be communicated appropriately.
5. Private organization, participant, and financial information must remain protected.

## 17. Loading, Empty, and Error States

### Loading

- Display skeletons or appropriate progress indicators.
- Avoid unnecessary layout shifts.
- Prevent repeated submissions.

### Empty

Examples:

- No events found.
- No registrations yet.
- No notifications.
- No organization members.
- No payment records.

Empty states should explain what the user can do next.

### Error

- Explain the problem clearly.
- Preserve recoverable information.
- Provide retry where appropriate.
- Avoid exposing internal stack traces or sensitive technical information.

### Success

- Confirm the completed action.
- Update affected content.
- Provide the next relevant action where appropriate.

## 18. Confirmation and Destructive Actions

Use confirmation dialogs for:

- Event cancellation.
- Registration cancellation.
- Organization suspension.
- User suspension.
- Membership removal.
- Account deletion.
- Other destructive operations.

Dialogs should clearly explain the action and its consequences.

Destructive confirmation buttons must be visually distinct from ordinary actions.

## 19. Responsive Interaction Behavior

All interactions must work on desktop, tablet, and mobile.

Requirements:

- No hover-only functionality.
- Touch-friendly controls.
- Accessible drawers and dialogs.
- Responsive forms.
- Readable tables or mobile alternatives.
- Clear mobile action placement.
- Keyboard-accessible interactive elements.

Follow `responsive-design-guidelines.md`.

## 20. Security and Authorization Considerations

The interface must never be treated as the security enforcement layer.

- Backend permissions determine available operations.
- Unauthorized operations must be rejected by the server.
- Restricted documents must not be publicly accessible.
- Payment information must follow role-based access restrictions.
- QR validation must occur server-side.
- AI interfaces must not expose private data.
- Error messages must not expose secrets or internal implementation details.

## 21. Google Stitch Requirements

Every Stitch prompt must specify:

1. Page and user role.
2. Main user objective.
3. Required interactions.
4. Primary and secondary actions.
5. Relevant business states.
6. Loading, empty, success, and error states.
7. Responsive behavior.
8. Permission restrictions.
9. Reference design-system and architecture documents.

Generate interactive prototypes for critical workflows where supported.

## 22. Acceptance Criteria

The interaction specifications are ready for implementation when:

- Major user interactions are documented.
- Forms have consistent validation behavior.
- Registration and payment states are represented accurately.
- Event creation and cancellation behavior is defined.
- QR check-in feedback is specified.
- Verification and membership workflows are covered.
- Notifications and AI interactions are described.
- Loading, empty, error, and success states are covered.
- Responsive interaction requirements are defined.
- Security-sensitive operations rely on backend authorization.

---

**End of Document EC-UX-006**