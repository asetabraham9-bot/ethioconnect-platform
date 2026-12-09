# Prompt: PAR-005: Participant Notifications

Design **PAR-005: Notifications** for EthioConnect, reusing the established Participant Portal shell from PAR-001 through PAR-004.

## 1. Page Purpose

Provide participants with a centralized place to review important platform and event-related notifications.

Participants should quickly understand what happened, when it happened, and which event or registration the notification concerns.

## 2. Responsive Frames

Create:

- PAR-005: Notifications (Desktop)
- PAR-005: Notifications (Tablet)
- PAR-005: Notifications (Mobile)

Preserve the existing Participant Portal shell:

- Desktop: persistent left sidebar.
- Tablet: collapsible top navigation.
- Mobile: established five-tab bottom navigation.
- Preserve the circular participant profile photo in the sidebar and header.
- Keep the notification shortcut and account menu consistent.
- Mark Notifications as active in the appropriate navigation context.

## 3. Page Header

**Title:** Notifications

**Supporting text:** Stay informed about your registrations, payments, and upcoming events.

Display:

- Unread notification count.
- **Mark All as Read** action.
- Optional notification search field if it fits without cluttering the interface.

## 4. Notification Categories and Filters

Provide clear filters or tabs:

- All
- Unread
- Registrations
- Payments
- Events
- Organization Announcements

Show the active filter and provide a clear way to return to All.

## 5. Notification List

Display notifications in a clean, chronological list grouped by date:

- Today
- Yesterday
- Earlier

Each notification item should contain:

- A suitable category icon.
- Short, descriptive title.
- Concise message.
- Related event or organization where applicable.
- Timestamp.
- Read or unread visual indicator.
- Relevant navigation action.

Use distinct but restrained visual treatment for unread notifications.

### Illustrative Notification Examples

**Registration confirmed**
"Your registration for Web Development Workshop has been confirmed."

**Registration awaiting approval**
"Your registration request is waiting for organization approval."

**Payment successful**
"Your payment for the Digital Skills Conference has been verified."

**Payment failed**
"Your payment could not be confirmed. Review your registration for the available next step."

**Event schedule updated**
"The schedule for your registered event has changed."

**Event cancelled**
"An event you registered for has been cancelled. Review the event details for more information."

**Organization announcement**
"An organization has shared an update with registered participants."

**Registration opening**
"Registration is now open for an event you may be interested in."

All content is illustrative and must not imply that an actual registration, payment, or event change occurred.

## 6. Notification Interactions

Provide these interactions:

- Select a notification to open its relevant destination.
- Mark one notification as read.
- Mark all notifications as read.
- Visually distinguish read and unread notifications.
- Preserve chronological ordering.
- Provide a load-more or pagination pattern for older notifications.

Do not include a delete-all action or notification preference settings because these are not part of the initial approved participant scope.

## 7. Required Interface States

Create an interactive previewer covering these six states:

1. **All Notifications:** Populated chronological notification list with mixed categories and read/unread states.
2. **Unread Only:** Only unread notifications displayed with the unread count.
3. **Category Filter:** Example showing a selected category such as Payments or Registrations.
4. **All Read:** Notifications remain visible but are visually marked as read.
5. **Empty State:** No notifications available. Explain that important updates will appear here.
6. **Loading / Error:** Demonstrate loading skeletons and a recoverable error state with Retry.

## 8. Business and Data Rules

- Notifications belong to the authenticated participant.
- Never expose notifications belonging to another user.
- Notifications are persisted in the platform.
- Relevant notifications can be delivered in real time through WebSockets.
- Reconnecting users should still be able to retrieve persisted notifications.
- Notification categories include registration confirmation, payment success/failure, cancellation, event schedule changes, registration opening/closing, and organization announcements.
- Do not invent payment or registration outcomes.
- A notification is not proof of payment. Payment status must come from verified payment records.
- Opening a notification must not automatically perform a consequential action such as cancelling a registration or making a payment.
- Do not introduce email notifications or notification preference controls into this initial scope.

## 9. Visual and Responsive Requirements

- Reuse the approved EthioConnect light-mode design system.
- Preserve the established Participant Portal shell and circular participant profile photo.
- Use approved Inter typography, colors, spacing, cards, icons, and status treatments.
- Keep notification titles easy to scan.
- Use restrained unread indicators and clear category icons.
- Desktop should use a comfortable-width notification list.
- Tablet should retain readable spacing and accessible filters.
- Mobile should use a single-column list with compact but readable notification items.
- Ensure keyboard accessibility, visible focus indicators, readable contrast, and touch-friendly controls.
- Avoid unnecessary decorative elements or a new design system.

## 10. Prototype Behavior

Make the six preview states selectable through an interactive previewer.

Demonstrate:

- Category filtering.
- Unread filtering.
- Mark one as read.
- Mark all as read.
- Notification navigation affordances.
- Load More.
- Empty, loading, and error states.

All notifications are illustrative. Do not connect to a backend or claim that actual messages have been delivered.

## 11. Naming and Organization

Place this page in the existing EthioConnect Participant Portal group.

Reuse the existing dashboard shell and shared components from PAR-001 through PAR-004. Preserve the updated participant profile photo across all viewports.