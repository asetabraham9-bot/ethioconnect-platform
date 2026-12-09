# Prompt: ORG-009: Organization Announcements

Design **ORG-009: Organization Announcements** for EthioConnect, reusing the established Organization Portal shell and design system from ORG-001 through ORG-008.

Generate three responsive frames:
- **@ORG-009: Organization Announcements (Desktop)**
- **@ORG-009: Organization Announcements (Tablet)**
- **@ORG-009: Organization Announcements (Mobile)**

## 1. Page purpose

Create an organization communication workspace for composing, reviewing, sending, and monitoring event-related announcements to participants.

Support:
- Selecting an organization event.
- Viewing previous announcements.
- Composing new announcements.
- Previewing eligible recipients.
- Reviewing announcement content before sending.
- Sending persisted in-app notifications.
- Delivering announcements through real-time WebSocket updates.
- Viewing announcement delivery and creation history.

Announcements must be associated with a specific organization event.

## 2. Shared Organization Portal shell

Reuse the exact Organization Portal shell:
- Organization identity and switcher.
- Role-filtered sidebar.
- Current member profile photo, name, and organization role.
- Responsive desktop, tablet, and mobile navigation.
- Established EthioConnect typography, colors, spacing, and components.

Page title: **Announcements**

Description: "Communicate important event updates to your confirmed participants."

Include a prominent **Create Announcement** action.

## 3. Event selector and summary cards

Provide an event selector:
- All Events
- Individual organization events

When a specific event is selected, clearly display its title and event context.

Display three compact summary cards:
- Total Announcements
- Announcements Sent
- Recent Announcements

Use illustrative, internally consistent values.

Do not introduce email delivery, SMS delivery, marketing campaign metrics, or unsupported engagement analytics.

## 4. Announcement history

Display previous announcements in a searchable, filterable list.

Each announcement entry should show:
- Announcement title.
- Associated event.
- Short message preview.
- Created by.
- Creation date and time in EAT.
- Recipient count at send time.
- Sending status.
- Contextual actions.

Provide:
- Search by announcement title or message.
- Event filter.
- Date range filter.
- Sorting by newest and oldest.

Possible states:
- Draft, if draft persistence is supported by the design.
- Ready for Review.
- Sent.
- Failed.

Do not imply that a sent announcement can be edited or recalled.

## 5. Create announcement composer

Create a focused composer with:

**Event**
- Select an eligible organization event.
- Keep the selected event visible throughout composition.

**Announcement Title**
- Required.
- Character guidance.
- Clear validation.

**Message**
- Required.
- Multiline text editor.
- Character guidance.
- Readable message preview.

**Recipients**
- Default audience: all eligible confirmed participants of the selected event.
- Show recipient count preview.
- Clearly explain who will receive the announcement.
- Do not include pending, rejected, cancelled, expired, or unconfirmed registrations.

The recipient count must be tied to the selected event and eligible audience.

Do not invent a participant-selection or segmentation feature beyond the approved scope.

## 6. Review before sending

Before sending, display a confirmation/review step with:
- Selected event.
- Announcement title.
- Full message.
- Eligible recipient count.
- Clear explanation that recipients will receive an in-app notification.

Actions:
- Back to Edit
- Send Announcement

Sending must require explicit confirmation.

After successful submission:
- Show a success confirmation.
- Add the announcement to history.
- Display the recipient count recorded at send time.
- Show the sending timestamp in EAT.

If sending fails:
- Show a clear error state.
- Do not falsely label the announcement as sent.
- Provide a safe retry option.

## 7. Notification delivery behavior

Communications use:
- Persisted in-app notifications.
- Real-time WebSocket delivery to connected participants.
- Persisted notifications remain available when participants reconnect or are offline.

Clearly distinguish:
- Announcement submission.
- Notification persistence.
- Real-time delivery to connected clients.

Do not promise that every participant has viewed or read an announcement.

Do not add:
- Email notifications.
- SMS notifications.
- WhatsApp messaging.
- External marketing campaigns.
- Read receipts or open-rate analytics.

## 8. Announcement details view

Selecting an announcement should open a detail drawer or dedicated detail view.

Display:
- Title and full message.
- Associated event.
- Created by.
- Creation/sending timestamp.
- Recipient count at send time.
- Announcement status.
- Delivery method: persisted in-app notification with WebSocket updates.

Sent announcements should be read-only.

Do not provide edit, recall, or delete actions for already-sent announcements unless separately supported by an approved requirement.

## 9. Role-based permissions

Respect the five organization roles:

- **Owner:** Full announcement oversight and authorized creation.
- **Administrator:** Manage organization announcements.
- **Event Manager:** Create and send announcements for organization events.
- **Finance Manager:** Read-only announcement history where appropriate; no composition or sending.
- **Participant Coordinator:** Create and send event-related participant announcements.

For restricted roles:
- Hide unauthorized creation and sending controls.
- Preserve permitted read-only history access.
- Display a clear explanation of restrictions.

Include an interactive role previewer across all five organization roles.

## 10. Interactive preview states

Create an interactive previewer covering:

1. All-event announcement history.
2. Selected event announcement history.
3. Empty announcement history.
4. New announcement composer.
5. Missing title/message validation.
6. Eligible recipient count preview.
7. Review-before-send confirmation.
8. Successful announcement submission.
9. Failed submission with retry.
10. Sent announcement detail view.
11. Read-only view for restricted roles.
12. Loading and error states.

Demonstrate:
- Event selection.
- Announcement composition.
- Recipient count updates.
- Message preview.
- Review and confirmation.
- Successful sending.
- Failed sending and retry.
- Opening announcement history details.
- Role-based action visibility.

## 11. Responsive requirements

**Desktop**
- Persistent Organization Portal sidebar.
- Summary cards at the top.
- Announcement history in a readable table or list.
- Composer in a dedicated panel or modal.
- Review step with clear recipient summary.

**Tablet**
- Adapt summary cards and history layout.
- Use stacked composer sections.
- Preserve readable message preview and recipient information.

**Mobile**
- Single-column layout.
- Announcement history as cards.
- Full-screen composer or mobile-friendly sheet.
- Large, touch-friendly review and send controls.
- Recipient count and selected event remain visible.
- Avoid horizontal overflow.

## 12. Design quality and constraints

- Match ORG-001 through ORG-008.
- Maintain clear separation between drafts and sent announcements.
- Keep event and recipient context visible.
- Use EAT for timestamps.
- Provide loading, validation, success, and error feedback.
- Use illustrative data only.
- Do not fabricate participant delivery or read statistics.
- Do not introduce email, SMS, WhatsApp, or marketing features.
- Do not generate React code or backend implementation.

The final design should provide a simple, trustworthy event communication workflow: select an event, compose an announcement, review the eligible audience, confirm sending, and preserve the announcement history.