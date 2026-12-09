# Prompt: ADM-005 Events Management

Design **ADM-005: Events Management** for EthioConnect across Desktop, Tablet, and Mobile.

## 1. Product and design context

Continue the existing EthioConnect project.

Reuse:
- Approved EthioConnect design system.
- Light-mode palette and Inter typography.
- Existing cards, tables, badges, filters, and navigation components.
- Administration Portal shell established in ADM-001.

Set **Events** as the active navigation item.

This workspace allows platform administrators to browse and inspect events across all organizations.

All platform administrators have equal privileges. Do not introduce additional administrator roles.

## 2. Page header and summary

Page title: **Events Management**

Description: Browse published events and monitor event activity across EthioConnect.

Include four summary cards:

1. Total Events
2. Published Events
3. Upcoming Events
4. Completed Events

Use clearly illustrative sample values.

Do not imply that these are actual platform statistics.

## 3. Events directory

Create a searchable and filterable events table.

Suggested columns:
- Event
- Hosting Organization
- Event Category
- Event Format
- Event Date
- Registration Status
- Event Status
- Actions

Supported event categories:
- Training
- Workshop
- Conference
- Seminar
- Other

Supported formats:
- Physical
- Online
- Hybrid

Supported event statuses:
- Draft
- Published
- Registration Open
- Registration Closed
- Completed
- Cancelled

Include:
- Search by event title or hosting organization.
- Filter by event category.
- Filter by event format.
- Filter by event status.
- Filter by date range.
- Sorting by event date and creation date.
- Pagination or load-more behavior.

Use EAT for displayed event dates and times.

Include loading, empty, and no-search-results states.

## 4. Event details

Selecting an event opens a detailed view or side drawer.

Organize the information into sections.

### A. Event information
- Event title.
- Cover image.
- Description.
- Objectives.
- Category.
- Format.
- Event schedule.
- Venue or online participation information, depending on format.
- Event status.

### B. Hosting organization
- Organization name.
- Organization category.
- Verification status.
- Link to ADM-003 Organizations Management.

Only verified organizations may publish events.

### C. Registration overview

Show illustrative summary information:
- Registration capacity.
- Confirmed registrations.
- Pending manual approval registrations.
- Active temporary payment reservations, when applicable.
- Remaining available capacity, when applicable.

Respect the event's limited or unlimited capacity configuration.

Do not count pending manual approvals as confirmed registrations.

Do not count failed, expired, or unverified payments as confirmed paid registrations.

### D. Registration and payment configuration

Display:
- Free or paid event.
- Registration approval mode for free events.
- ETB price for paid events.
- Payment provider: Chapa, where applicable.
- Registration opening and closing dates.
- Event capacity rules.

Payment information must be read-only.

### E. Event activity

Display a compact overview:
- Event creation date.
- Publication date, when applicable.
- Registration activity.
- Recent status changes.

Use illustrative timestamps and avoid creating an audit-log management feature.

## 5. Platform administration actions

This page is primarily a platform-wide event discovery and inspection workspace.

Supported actions:
- View event details.
- Navigate to the hosting organization.
- Open the public event page when available.
- Navigate to the organization's event management context where appropriate.

Do not introduce:
- Platform-side event editing.
- Event deletion.
- Event suspension or unpublishing.
- Manual registration approval.
- Manual payment verification.
- Refund processing.
- Attendance modification.

Those operations are not part of the approved platform administration scope.

## 6. Business rules

Preserve these rules:

- Organizations must be verified before publishing events.
- Organizations manage their own event content and lifecycle.
- Events may be physical, online, or hybrid.
- Events support limited and unlimited capacity.
- Free events may use automatic or manual registration approval.
- Paid registration requires Chapa payment verification on the server.
- Payment success must never be inferred from a browser redirect.
- A paid registration is confirmed only after successful server-side verification.
- Temporary payment reservations and pending manual approvals must be distinguished from confirmed registrations.
- Cancelled events retain their historical records.
- Use ETB for initial payment currency and EAT for event timestamps.

## 7. Interactive preview states

Include an interactive previewer for:

1. Published event with registration open.
2. Published event with registration closed.
3. Draft event.
4. Completed event.
5. Cancelled event.
6. Free event with automatic approval.
7. Free event with manual approval.
8. Paid event using Chapa.
9. Physical, online, and hybrid event formats.
10. Empty event directory.
11. Search with no results.
12. Loading and error states.

Changing the selected state should update the event list or detail view.

Use realistic but clearly illustrative sample event information.

## 8. Responsive behavior

### Desktop
- Full Administration Portal sidebar.
- Summary cards in a horizontal grid.
- Searchable and filterable event table.
- Event details side drawer.

### Tablet
- Collapsible Administration Portal navigation.
- Responsive summary cards.
- Table with sensible column prioritization.
- Detail panel adapted to available width.

### Mobile
- Compact Administration Portal navigation.
- Stacked summary cards.
- Event cards instead of a forced wide table.
- Full-screen event details.
- Clear event and registration status badges.
- Touch-friendly filters and actions.

## 9. Visual requirements

- Professional platform administration interface.
- Clear distinction between event status and registration status.
- Make hosting organization identity easy to recognize.
- Keep financial information read-only.
- Use consistent status badges, cards, and spacing.
- Avoid excessive charts and decorative elements.
- Maintain consistency with ADM-001 through ADM-004.
- Ensure accessible contrast and keyboard navigation.

## 10. Final output

Create:

- **@ADM-005: Events Management (Desktop)**
- **@ADM-005: Events Management (Tablet)**
- **@ADM-005: Events Management (Mobile)**

All three frames must represent the same events workspace and consistent sample data, adapted to their viewport sizes.

Preserve all approved EthioConnect requirements and business rules. Do not redesign the Administration Portal shell or introduce unapproved event-management actions.