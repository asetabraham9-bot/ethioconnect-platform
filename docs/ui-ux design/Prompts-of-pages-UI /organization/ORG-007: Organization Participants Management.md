# Prompt: ORG-007: Organization Participants Management

Design **ORG-007: Organization Participants Management** for EthioConnect, reusing the established Organization Portal shell and design system from ORG-001 through ORG-006.

Generate three responsive frames:
- **@ORG-007: Organization Participants Management (Desktop)**
- **@ORG-007: Organization Participants Management (Tablet)**
- **@ORG-007: Organization Participants Management (Mobile)**

## 1. Page purpose

Create a workspace for authorized organization members to view and manage participants with confirmed registrations across their organization's events.

Support:
- Viewing confirmed participant rosters.
- Filtering participants by event.
- Searching participant records.
- Viewing participant registration information.
- Reviewing participant-specific event history.
- Sending event-related announcements to eligible participants.
- Accessing relevant participant registration details.

This page focuses on confirmed participants. Pending approval requests belong in ORG-006.

## 2. Shared Organization Portal shell

Reuse the exact Organization Portal shell:
- Organization identity and switcher.
- Role-filtered navigation.
- Current member profile photo, name, and organization role.
- Responsive desktop, tablet, and mobile navigation.
- Established EthioConnect typography, colors, spacing, cards, and status styles.

Page title: **Participants**

Description: "View confirmed participants and manage event participant rosters."

Include an event selector:
- All Events
- Individual organization events

Clearly show the currently selected event or all-event scope.

## 3. Participant summary cards

Display four summary cards:
- Total Confirmed Participants
- Upcoming Event Participants
- Currently Active Event Participants
- Completed Event Participants

Use illustrative values consistent with the preview dataset.

Count participants based on confirmed registrations. Do not include pending, rejected, cancelled, or expired registrations.

Explain that the same participant may appear in multiple event registrations. Avoid implying that registration counts always equal unique people.

## 4. Search and filters

Provide:
- Search by participant name or email.
- Event filter.
- Event status filter.
- Registration date range.
- Participation status filter, where relevant.

Support:
- Upcoming
- Ongoing
- Completed
- Cancelled

Keep event status separate from registration and payment status.

Provide active filter chips and a Clear Filters action.

## 5. Participant roster

Use a responsive desktop table and structured participant cards on smaller screens.

Each roster entry should show:
- Participant name.
- Participant email.
- Event title.
- Event date.
- Registration confirmation date.
- Ticket status, where relevant.
- Attendance status, where relevant.
- Contextual actions.

Use EAT for dates and times.

Provide pagination or Load More.

For All Events:
- A participant may appear in multiple event-specific roster entries.
- Make event context visible.
- Avoid accidental merging of separate registrations.

For a selected event:
- Show only participants with confirmed registrations for that event.

## 6. Participant detail view

Selecting a participant roster entry should open a detail drawer or dedicated detail view.

Display:
- Participant name and available profile information.
- Participant email.
- Selected event details.
- Registration reference.
- Registration confirmation date.
- Relevant submitted custom-question answers.
- Ticket information and ticket status.
- Attendance status, if available.
- Registration and attendance history relevant to that event.

Do not expose unnecessary sensitive participant data.

Preserve the original registration question snapshot. Do not substitute current event question wording for the historical questions answered by the participant.

## 7. Participant communication

Include an event-related communication entry point.

Allow authorized members to compose an announcement for:
- All confirmed participants of the selected event.
- A clearly defined eligible participant group, if supported by the interface.

Announcement composer:
- Announcement title.
- Message body.
- Selected event context.
- Recipient count preview.
- Review-before-send step.
- Send Announcement confirmation.

Use persisted in-app notifications delivered through the platform's notification system and real-time WebSocket delivery.

Clearly explain that announcements are sent to eligible confirmed participants.

Do not include email or SMS sending as a current feature.

Do not invent recipient identities, delivery guarantees, or notification preferences.

## 8. Participant and ticket integrity

Display participant and ticket information accurately.

Rules:
- Only confirmed registrations appear in the confirmed roster.
- One QR ticket belongs to each confirmed registration.
- Attendance is tracked once per event, not separately for each agenda session.
- Duplicate check-in must not be allowed.
- Cancelled registrations do not remain active participants.
- Historical registration and attendance records remain preserved.

The participant management page is not a QR scanner. Provide navigation to the dedicated attendance workflow.

## 9. Role-based permissions

Respect the five organization roles:

- **Owner:** Full participant oversight and authorized management.
- **Administrator:** Manage participant operations and communications.
- **Event Manager:** View and manage participants for organization events, including announcements.
- **Finance Manager:** Read-only participant and registration overview where needed for financial context; no participant communication or profile modification.
- **Participant Coordinator:** Full participant roster and authorized participant communication operations.

For restricted roles:
- Hide unauthorized actions.
- Use clear read-only explanations.
- Never imply access to another organization's participants.

Include an interactive role previewer for all five roles.

## 10. Interactive preview states

Create an interactive previewer covering:

1. All-event participant overview.
2. Selected event participant roster.
3. Upcoming event participants.
4. Ongoing event participants.
5. Completed event participants with attendance information.
6. Participant detail drawer.
7. Historical custom-question answers.
8. Announcement composer with recipient count.
9. Announcement review and confirmation.
10. Announcement success state.
11. Empty roster state.
12. Role-based access across all five organization roles.
13. Loading and error states.

Demonstrate:
- Event switching.
- Participant search and filtering.
- Participant detail inspection.
- Announcement composition.
- Recipient count preview.
- Confirmation before sending.
- Navigation to attendance management.
- Role-specific actions.

## 11. Responsive requirements

**Desktop**
- Persistent Organization Portal sidebar.
- Summary cards in a compact grid.
- Search and filters above the roster table.
- Participant details in a side drawer.
- Announcement composer in a clear modal or dedicated panel.

**Tablet**
- Adapt summary cards and filters.
- Use a reduced table or structured cards.
- Keep participant and event context visible.

**Mobile**
- Single-column summary cards.
- Participant cards instead of dense tables.
- Compact filter drawer.
- Full-screen participant detail view or mobile-friendly sheet.
- Mobile-friendly announcement composer.
- Touch-friendly actions and readable status labels.
- Avoid horizontal overflow.

## 12. Design quality and constraints

- Match ORG-001 through ORG-006.
- Clearly distinguish confirmed participants from pending registrations.
- Keep event, registration, ticket, and attendance statuses separate.
- Use EAT for event dates and times.
- Use realistic illustrative data only.
- Do not invent participant records or communication delivery results.
- Do not introduce bulk email, SMS, or unsupported participant account-editing capabilities.
- Do not generate React code or backend implementation.

The final result should be a clean participant operations workspace that helps organizations understand who is confirmed for each event, inspect relevant participant information, and communicate event-related announcements without compromising registration or attendance integrity.