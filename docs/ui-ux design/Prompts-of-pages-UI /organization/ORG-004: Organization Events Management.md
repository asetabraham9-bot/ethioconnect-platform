# Prompt: ORG-004: Organization Events Management

Design **ORG-004: Organization Events Management** for EthioConnect, reusing the established Organization Portal shell and design system from ORG-001, ORG-002, and ORG-003.

Generate three responsive frames:
- **@ORG-004: Organization Events Management (Desktop)**
- **@ORG-004: Organization Events Management (Tablet)**
- **@ORG-004: Organization Events Management (Mobile)**

## 1. Page purpose

Create the central workspace where authorized organization members can view, search, filter, and manage their organization's events and programs.

The page must support:
- Viewing all organization events.
- Managing unpublished drafts.
- Monitoring publication and registration statuses.
- Accessing event creation.
- Performing permitted event actions according to role.
- Clearly communicating verification restrictions.

This page is the event listing and management workspace. Keep the detailed event creation and editing form for the dedicated next design.

## 2. Shared Organization Portal shell

Reuse the exact Organization Portal shell:
- Organization identity and switcher.
- Role-filtered sidebar.
- Current member profile photo, name, and organization role.
- Responsive desktop, tablet, and mobile navigation.
- Established EthioConnect typography, colors, components, spacing, and status styles.

Page title: **Events**

Description: "Create, organize, and manage your organization's events and programs."

Include a prominent **Create Event** action.

## 3. Event summary cards

Display four compact summary cards:
- Total Events
- Published Events
- Registration Open
- Drafts

Use illustrative values only. Ensure summary values are consistent with the event list in each preview state.

Do not introduce financial or attendance metrics on this page.

## 4. Event filters and search

Provide:
- Search by event title.
- Status filter.
- Event type filter.
- Event format filter.
- Date range filter.
- Sorting by newest, oldest, and upcoming date.
- Clear Filters action.

Event types:
- Training
- Workshop
- Conference
- Seminar
- Other

Event formats:
- Physical
- Online
- Hybrid

Event statuses:
- Draft
- Published
- Registration Open
- Registration Closed
- Completed
- Cancelled

Use clear filter chips or dropdowns and show the active filters.

## 5. Event listing

Use a polished, responsive table on desktop and structured event cards on smaller screens.

Each event item should display:
- Event thumbnail or image placeholder.
- Event title.
- Event type.
- Event format.
- Event date and time in East Africa Time (EAT).
- Venue or online/hybrid indicator.
- Registration capacity, where applicable.
- Registration count, where appropriate.
- Event status.
- Last updated information.
- Contextual action menu.

For capacity, distinguish:
- Limited capacity.
- Unlimited capacity.

Do not display invented registration or attendance figures as real data. Use clearly illustrative values in preview states.

## 6. Event actions

Show actions according to event status and the member's permissions.

**Draft**
- Edit
- Preview
- Publish, when eligible
- Delete, with confirmation

**Published / Registration Open**
- View
- Edit permitted event information
- Manage Registrations
- View Public Event
- Close Registration, when permitted
- Cancel Event

**Registration Closed**
- View
- Edit permitted information
- Manage Registrations
- View Public Event
- Cancel Event

**Completed**
- View
- View Registrations
- View Attendance

**Cancelled**
- View
- View cancellation details

Use confirmation dialogs for destructive or consequential actions. Cancellation must require a reason.

Do not show actions that the current role is not authorized to perform.

## 7. Event creation entry point

The Create Event button should navigate to the dedicated event creation experience.

Include a clear empty-state action for creating the first event.

For this page, show the entry point and any verification restrictions. Do not attempt to fit the complete multi-section event creation form into the listing page.

## 8. Organization verification restrictions

Use the organization's verification status to control event actions.

**Verified**
- Authorized members can create and manage events according to their role.
- Eligible drafts can be published.
- Registration actions are available subject to event rules.

**Not Submitted**
- Authorized members can create, edit, and save unpublished drafts.
- Publishing is restricted.
- Display a clear verification banner and link to ORG-003.

**Pending Verification**
- Draft management remains available.
- Publishing remains restricted.
- Display a pending-review notice and link to the verification status.

**Requires Correction**
- Draft management remains available.
- Publishing remains restricted until verification is approved.
- Show a correction notice and link to ORG-003.

Never imply that saving a draft publishes it or opens registration.

## 9. Role-based permissions

Respect the five organization roles:

- **Owner:** Full event oversight and management.
- **Administrator:** Manage organization events and authorized operations.
- **Event Manager:** Create, edit, publish eligible events, and manage event operations.
- **Finance Manager:** Read-only event overview, with access to relevant financial information through the Finance area.
- **Participant Coordinator:** View events and manage participant-related operations where authorized.

For read-only or restricted roles:
- Hide unauthorized actions.
- Display a clear explanation when an action is unavailable.
- Never imply that role permissions can be bypassed.

Include an interactive role previewer for all five roles.

## 10. Interactive preview states

Create an interactive previewer with these scenarios:

1. Verified organization with several events across different statuses.
2. New organization with no events and a Create Event empty state.
3. Unverified organization with saved drafts and publishing restrictions.
4. Pending verification organization with a restricted publishing action.
5. Requires Correction organization with a verification reminder.
6. Role-based event actions across all five organization roles.
7. Search, filtering, sorting, and empty search results.
8. Loading and error states.

Demonstrate:
- Switching event statuses.
- Searching and filtering.
- Opening event action menus.
- Viewing event details.
- Delete and cancellation confirmation dialogs.
- Create Event navigation.
- Verification restriction feedback.
- Role-specific action visibility.

## 11. Responsive requirements

**Desktop**
- Persistent Organization Portal sidebar.
- Main content with summary cards, filters, and a readable event table.
- Keep the Create Event action prominent.

**Tablet**
- Adapt summary cards to a compact grid.
- Use responsive filters.
- Reduce table columns or switch to structured event cards where necessary.

**Mobile**
- Single-column summary cards or compact horizontal summary layout.
- Event cards instead of a dense table.
- Filters accessible through a compact filter panel or drawer.
- Contextual actions accessible without horizontal scrolling.
- Touch-friendly controls and readable status labels.

## 12. Design quality and constraints

- Match ORG-001, ORG-002, and ORG-003.
- Use consistent status badges and accessible colors.
- Provide loading, empty, error, and success feedback.
- Keep event statuses distinct from registration statuses.
- Use EAT for event dates and times.
- Avoid unnecessary charts and decorative metrics.
- Do not invent real organizations, events, or operational data.
- Do not generate React code or backend implementation.

The final result should be a polished event-management workspace that clearly communicates what an organization can manage, what actions are available to each role, and how verification status affects publishing.