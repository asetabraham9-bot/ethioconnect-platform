# Prompt: PAR-003: My Registrations

Design **PAR-003: My Registrations** for EthioConnect, reusing the established Participant Portal shell and updated profile photo from PAR-001 and PAR-002.

## 1. Page Purpose

Allow participants to view and manage their individual event registrations, understand each registration's current status, and access relevant event and ticket actions.

This page is the participant's central registration history.

## 2. Responsive Frames

Create:

- PAR-003: My Registrations (Desktop)
- PAR-003: My Registrations (Tablet)
- PAR-003: My Registrations (Mobile)

Preserve the existing navigation:

- Desktop: persistent left sidebar.
- Tablet: collapsible top navigation.
- Mobile: established five-tab bottom navigation.
- Preserve the circular participant profile photo in both sidebar and header.
- Mark **My Registrations** as active.

## 3. Page Header

**Title:** My Registrations

**Supporting text:** Track your event registrations, check their status, and access your confirmed tickets.

Include a search field with placeholder:

"Search by event name or organization..."

## 4. Registration Summary

Show four compact summary cards:

1. All Registrations
2. Confirmed
3. Pending
4. Cancelled

Use clearly illustrative sample values. These cards must represent the current participant's registrations, not platform-wide statistics.

## 5. Registration Filters and Tabs

Provide accessible status tabs or filters:

- All
- Pending
- Confirmed
- Cancelled
- Rejected

Include optional filters for:

- Event format: Physical, Online, Hybrid.
- Registration date.
- Event date.

Provide Clear Filters when filters are active.

## 6. Registration List

Use a responsive table on desktop and structured registration cards on tablet and mobile.

Each registration item should display:

- Event image or thumbnail.
- Event title.
- Organization name and verified indicator.
- Event date and time in EAT.
- Event format and location when applicable.
- Registration reference.
- Registration submission date.
- Registration status.
- Payment status where applicable.
- Relevant available actions.

### Registration Statuses

Use clear, distinct status badges:

- Pending Approval
- Pending Payment
- Confirmed
- Cancelled
- Rejected

Do not combine registration and payment statuses into a single ambiguous status.

### Payment Statuses

For paid registrations, show appropriate statuses such as:

- Awaiting Payment
- Payment Processing
- Paid
- Payment Failed
- Payment Expired

Use payment statuses only where applicable. Free registrations should not display misleading payment labels.

## 7. Registration Actions

Show actions according to the registration state.

**Pending Approval**
- View Details
- View Registration

**Pending Payment**
- View Details
- Continue Payment only when the payment session is genuinely available.

**Confirmed**
- View Details
- View Ticket

**Cancelled**
- View Details

**Rejected**
- View Details

Where cancellation is permitted, show **Cancel Registration** with a confirmation dialog explaining the consequence.

Do not display cancellation actions when the event's cancellation deadline has passed or cancellation is otherwise unavailable.

Never display an action that implies a payment or registration can be changed when the participant is not authorized to do so.

## 8. Registration Detail Preview

Provide a representative registration detail drawer or dialog accessible from a registration item.

Include:

- Event information.
- Organization information.
- Registration reference.
- Submission date.
- Registration status.
- Payment status when applicable.
- Participant's submitted registration answers.
- Relevant available actions.

Preserve historical submitted answers even if the organization later changes its registration questions.

Keep this detail preview visually consistent with the portal.

## 9. Required Interface States

Provide an interactive previewer covering these six states:

1. **All Registrations:** A populated list with mixed registration and payment statuses.
2. **Pending Registrations:** Pending approval and pending payment examples, clearly distinguished.
3. **Confirmed Registrations:** Confirmed registrations with available View Ticket actions.
4. **Cancelled and Rejected:** Historical records with no misleading active actions.
5. **Empty State:** A participant with no registrations, with an Explore Events action.
6. **Loading / Error:** Demonstrate loading skeletons and a recoverable error state with Retry. Preserve filters and search input.

## 10. Business and Data Rules

- Participants register individually only.
- Show only registrations belonging to the authenticated participant.
- Pending manual-approval registrations are not confirmed registrations.
- Paid registrations become confirmed only after successful server-side payment verification.
- Payment redirects alone do not establish successful payment.
- Only confirmed registrations receive QR tickets.
- Cancelled registrations remain in the participant's history.
- Participants may register again after cancellation if registration remains open and capacity is available.
- A new registration attempt after cancellation is a separate registration record.
- Registration question snapshots preserve the exact submitted questions and answers.
- Cancellation follows the event's configured cancellation deadline.
- The initial platform does not support refunds.
- Never expose another participant's personal information.

## 11. Visual and Responsive Requirements

- Reuse the established EthioConnect light-mode design system.
- Preserve the PAR-001/PAR-002 portal shell, navigation, profile photo, and header.
- Use approved Inter typography, colors, spacing, status badges, cards, and buttons.
- Ensure registration and payment statuses are visually distinguishable.
- Use a clear table layout on desktop and readable cards on mobile.
- Avoid horizontal scrolling on mobile.
- Make actions accessible without overcrowding each registration card.
- Maintain visible focus states, readable contrast, and touch-friendly controls.
- Do not introduce unrelated navigation or a new design system.

## 12. Prototype Behavior

Make the six preview states selectable through an interactive previewer.

Demonstrate:

- Registration search.
- Status filtering.
- Registration detail drawer/dialog.
- State-dependent action visibility.
- Cancellation confirmation dialog.
- Loading, empty, and error states.

All registrations and payment records are illustrative. Do not connect to a backend or claim that a registration has actually been cancelled, confirmed, or paid.

## 13. Naming and Organization

Place the page in the existing EthioConnect Participant Portal group.

Reuse the existing Participant Portal shell and components. Preserve the updated circular participant profile photo throughout.