# Prompt: ORG-006: Organization Registrations Management

Design **ORG-006: Organization Registrations Management** for EthioConnect, reusing the established Organization Portal shell and design system from ORG-001 through ORG-005.

Generate three responsive frames:
- **@ORG-006: Organization Registrations Management (Desktop)**
- **@ORG-006: Organization Registrations Management (Tablet)**
- **@ORG-006: Organization Registrations Management (Mobile)**

## 1. Page purpose

Create a workspace where authorized organization members can monitor and manage participant registrations across their organization's events.

Support:
- Viewing registrations across all organization events.
- Filtering registrations by event and registration status.
- Reviewing free-event manual approval requests.
- Viewing participant registration information and submitted custom-question answers.
- Tracking paid registration and payment verification statuses.
- Viewing cancellation and registration history.

This page is the registration management workspace. Detailed participant management and event attendance workflows will be designed separately.

## 2. Shared Organization Portal shell

Reuse the existing Organization Portal shell:
- Organization identity and switcher.
- Role-filtered navigation.
- Current member profile photo, name, and role.
- Responsive desktop, tablet, and mobile navigation.
- Consistent EthioConnect typography, colors, components, and status badges.

Page title: **Registrations**

Description: "Review participant registrations and monitor registration and payment statuses."

Include an event selector with:
- All Events
- Individual organization events

Include a clear active-event context when one event is selected.

## 3. Registration summary cards

Display four summary cards:
- Total Registrations
- Confirmed Registrations
- Pending Approval
- Cancelled Registrations

Use illustrative values consistent with the preview dataset.

Do not combine payment totals with registration counts.

## 4. Search and filtering

Provide:
- Search by participant name or email.
- Event filter.
- Registration status filter.
- Payment status filter.
- Registration date range.
- Registration type filter: Free / Paid.
- Sorting by newest and oldest registration.

Registration statuses:
- Pending Approval
- Pending Payment
- Confirmed
- Rejected
- Cancelled
- Expired

Payment statuses:
- Not Applicable
- Pending
- Successful
- Failed
- Expired
- Verification Required

Keep registration status and payment status visually and semantically separate.

Show active filters and a Clear Filters action.

## 5. Registration listing

Use a readable desktop table and responsive cards on tablet/mobile.

Each record should show:
- Participant name.
- Participant email.
- Event title.
- Registration type: Free / Paid.
- Registration date and time in EAT.
- Registration status.
- Payment status, when applicable.
- Contextual actions.

Do not expose unnecessary private participant information in the listing.

Provide pagination or a Load More interaction.

## 6. Registration details panel

Selecting a registration should open a detail drawer or dedicated detail view.

Display:
- Participant identity information relevant to the registration.
- Event information.
- Registration reference.
- Submission date and time in EAT.
- Registration status.
- Payment status, when applicable.
- Submitted custom registration-question answers.
- Registration history and status changes.
- Cancellation information, where applicable.

Preserve the original question wording and configuration snapshot associated with the registration. Later edits to event questions must not change historical answers.

Avoid displaying sensitive payment credentials or unnecessary personal data.

## 7. Manual approval workflow for free events

For free events configured with Manual Approval:

Pending Approval registrations should provide authorized members with:
- Review Registration
- Approve Registration
- Reject Registration

Approval:
- Require a confirmation step.
- Confirm capacity is available.
- Change registration status to Confirmed only after successful approval.
- Consume capacity upon approval, not when the pending request is first submitted.

Rejection:
- Require confirmation.
- Preserve the registration record and history.
- Do not consume confirmed capacity.

For Automatic Approval free events:
- Valid registrations are confirmed automatically by the platform.
- Do not present manual approval controls for those registrations.

## 8. Paid registration and payment status

For paid events:
- Display the registration's payment status separately from its registration status.
- Show payment amount in ETB.
- Show payment provider as Chapa.
- Show available transaction reference information where appropriate.
- Show payment verification history and timestamps when available.

Important states:
- Pending Payment
- Successful
- Failed
- Expired
- Verification Required

Rules:
- Only server-side provider verification can confirm successful payment.
- A participant returning from checkout does not prove payment success.
- Authenticated provider webhooks and backend verification determine payment state.
- Payment processing must be idempotent.
- The organization must not manually mark a payment as successful.
- Organization members must not edit payment amounts or falsify payment status.

If payment verification is delayed or requires reconciliation, show a clear pending/review state without offering a manual success override.

## 9. Cancellation and expiration

Show cancelled registrations with:
- Cancellation date and time.
- Cancellation reason, when available.
- Previous registration status.
- Preserved payment history.

Show expired registrations or reservations distinctly from participant cancellations.

A participant may register again after cancellation if registration remains open and capacity is available. The new attempt must be a separate registration record.

Do not offer refunds or invent refund-processing actions. The initial platform scope does not support refunds.

## 10. Capacity and registration integrity

When showing event capacity, distinguish:
- Confirmed participants.
- Pending manual approval requests.
- Temporary paid-registration reservations.
- Available capacity.

Do not count pending manual approval requests as confirmed participants.

Do not count failed or expired payment attempts as confirmed registrations.

Show a useful capacity indicator where an event is selected, without implying that the organization can bypass platform capacity enforcement.

## 11. Role-based permissions

Respect the five organization roles:

- **Owner:** Full registration oversight and authorized management actions.
- **Administrator:** Manage registrations and authorized event operations.
- **Event Manager:** Review and manage event registrations, including free manual approval.
- **Finance Manager:** Read-only registration overview with payment and financial status visibility; no registration approval or manual payment override.
- **Participant Coordinator:** Review participant details and perform authorized participant-related registration operations, including manual approval where permitted.

For each role:
- Show only permitted actions.
- Keep restricted information and controls unavailable.
- Explain read-only restrictions where relevant.

Include an interactive role previewer for all five roles.

## 12. Interactive preview states

Create an interactive previewer demonstrating:

1. All-event registration overview.
2. Selected event with free Automatic Approval registrations.
3. Free Manual Approval requests awaiting review.
4. Registration approval confirmation and success.
5. Registration rejection confirmation.
6. Paid registration with successful verified payment.
7. Paid registration with pending payment verification.
8. Failed and expired payment states.
9. Cancelled registration with preserved history.
10. Capacity nearly full or fully reached.
11. Registration detail drawer with custom-question answer snapshots.
12. Role-based access across all five organization roles.
13. Loading, empty, and error states.

Demonstrate search, filters, detail inspection, approval/rejection, and payment status presentation.

## 13. Responsive requirements

**Desktop**
- Persistent Organization Portal sidebar.
- Summary cards across the top.
- Search and filters in a compact toolbar.
- Detailed registration table.
- Registration details in a side drawer.

**Tablet**
- Adapt the summary grid and filter toolbar.
- Reduce table columns or use structured cards.
- Keep important registration and payment statuses visible.

**Mobile**
- Single-column summary layout.
- Registration cards instead of dense tables.
- Compact filter drawer.
- Registration details in a full-screen panel or mobile-friendly sheet.
- Clear, touch-friendly approval/rejection controls.
- Avoid horizontal overflow.

## 14. Design quality and constraints

- Match ORG-001 through ORG-005.
- Use distinct visual treatment for registration and payment statuses.
- Keep EAT timestamps and ETB currency formatting consistent.
- Provide loading, empty, error, confirmation, and success feedback.
- Use illustrative data only.
- Do not invent successful payments or provider verification records.
- Never provide a manual mark-as-paid action.
- Do not generate React code or backend implementation.

The final result should be a professional registration operations workspace that makes approval decisions understandable, preserves participant submission history, and clearly separates registration lifecycle from payment verification.