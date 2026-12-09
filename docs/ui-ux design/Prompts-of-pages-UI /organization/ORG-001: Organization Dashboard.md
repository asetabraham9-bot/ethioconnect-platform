# Prompt: ORG-001: Organization Dashboard

Design **ORG-001: Organization Dashboard** for EthioConnect, establishing the main authenticated workspace for organization members.

Use the established EthioConnect Design System. Create a professional organization workspace that remains visually consistent with the Participant Portal while providing navigation and content appropriate for organization operations.

## 1. Page Purpose

Give organization members a centralized overview of their organization's events, registrations, participants, attendance, and operational activity.

The dashboard must adapt to the signed-in member's organization-specific role and the organization's verification status.

## 2. Responsive Frames

Create:

- ORG-001: Organization Dashboard (Desktop)
- ORG-001: Organization Dashboard (Tablet)
- ORG-001: Organization Dashboard (Mobile)

## 3. Organization Workspace Shell

### Desktop Sidebar

Create a persistent left sidebar containing:

- EthioConnect logo
- Organization logo and organization name
- Organization switcher for users who belong to multiple organizations
- Overview
- Organization Profile
- Verification
- Events
- Registrations
- Participants
- Attendance
- Announcements
- Finance
- Staff and Members
- Settings

At the bottom, include the signed-in user's profile photo, name, organization-specific role, and account menu.

Use appropriate role-based navigation visibility. Do not imply that all roles can access every section.

### Tablet and Mobile Navigation

- Tablet: collapsible sidebar or compact navigation.
- Mobile: responsive top navigation with an accessible menu or drawer.
- Do not overcrowd mobile navigation with every organization link.
- Preserve organization identity, organization switching, and user account access.
- Maintain a clear active navigation state.

## 4. Dashboard Header

Display:

**Title:** Organization Overview

**Supporting text:** Monitor your organization's events and activities.

Include:

- Current organization name.
- Organization verification status.
- Notification shortcut.
- Signed-in member profile photo and role.
- Organization switcher where applicable.

Use a realistic illustrative organization name and logo placeholder.

## 5. Organization Verification Banner

The organization's verification status must be prominent and accurately represented.

Create visual examples for:

- **Not Submitted:** Organization has not submitted a verification application.
- **Pending Verification:** Application submitted and awaiting review.
- **Verified:** Organization approved.
- **Requires Correction:** Application returned for missing or incorrect information.

For unverified organizations, display a clear notice explaining that they can prepare unpublished event drafts and manage their organization profile, but cannot publish events, accept registrations, or collect payments until verified.

For organizations requiring correction, include a **Review and Resubmit** action linking to the verification workflow.

Do not show a verification banner as approved unless the organization is actually verified.

## 6. Dashboard Summary Cards

Display four organization-level summary cards:

1. Total Events
2. Published Events
3. Total Registrations
4. Confirmed Participants

Use clearly illustrative values.

Do not present sample values as real organizational performance.

Do not expose financial figures to members without the Finance Manager or other authorized role permissions.

## 7. Event Overview

Create a section titled **Your Events**.

Display a compact list or table of illustrative events with:

- Event title
- Event category
- Event format
- Event date
- Event status
- Registration count where authorized
- Relevant action

Include event status examples:

- Draft
- Published
- Registration Open
- Registration Closed
- Completed
- Cancelled

Provide:

- **View All Events**
- **Create Event**, visible only to authorized roles and subject to organization verification restrictions.

For unverified organizations, event creation should remain available for unpublished drafts only. Clearly communicate why publishing is unavailable.

## 8. Recent Registration Activity

Display recent registration activity with:

- Participant display name where authorized.
- Event title.
- Registration date.
- Registration status.
- Payment status only where relevant and authorized.

Use illustrative records.

Never show private participant information to unauthorized roles.

## 9. Upcoming Events and Recent Activity

Include:

### Upcoming Events
A compact list of the organization's next scheduled events, displaying title, date/time in EAT, format, and status.

### Recent Activity
Illustrative activity such as:

- New registration received.
- Registration approved.
- Payment verified.
- Event details updated.
- Organization verification status changed.

Do not imply that an event, registration, or payment has actually changed.

## 10. Role-Based Dashboard Experience

The dashboard must respect the five approved organization roles:

1. **Owner**
   - Full organization oversight.
   - Access to organization settings and staff management.
   - Access to all organization operations.

2. **Administrator**
   - Organization administration and operational oversight.
   - Staff management according to approved permissions.

3. **Event Manager**
   - Event management, registrations, attendance, and announcements.
   - No unrestricted finance or ownership controls.

4. **Finance Manager**
   - Financial records, payment status, and reconciliation information.
   - Cannot manually mark a payment as successful or alter payment amounts.

5. **Participant Coordinator**
   - Participant and registration coordination.
   - Attendance operations where authorized.
   - No unrestricted organization settings or finance access.

Create an interactive role previewer demonstrating how dashboard content and navigation visibility adapt to each role.

Do not introduce new roles or custom permissions.

## 11. Required Dashboard States

Provide an interactive previewer covering these six states:

1. **Verified Organization:** Populated dashboard with events, registrations, upcoming events, and role-appropriate information.
2. **Pending Verification:** Verification notice and draft-focused dashboard with publishing restrictions.
3. **Requires Correction:** Prominent correction notice and Review and Resubmit action.
4. **New Organization:** Empty dashboard with onboarding guidance and actions to complete organization information and verification.
5. **Role-Based View:** Demonstrate dashboard differences across Owner, Administrator, Event Manager, Finance Manager, and Participant Coordinator.
6. **Loading / Error:** Skeleton dashboard and recoverable error state with Retry.

## 12. Business and Security Rules

- A user may belong to multiple organizations with different roles in each organization.
- Each organization has exactly one owner.
- Organization members must only access data belonging to their active organization and permitted role.
- All five roles have fixed permissions. No custom permission system.
- Unverified organizations may manage their profile and unpublished event drafts.
- Unverified organizations cannot publish events, accept registrations, or collect payments.
- Organization verification is managed by platform administrators.
- When an application requires correction, the organization edits and resubmits the same application. It does not create a new application.
- Financial information must only be displayed to authorized roles.
- Payment status must reflect verified payment records, never a manual assumption.
- Do not expose private verification documents or unauthorized participant information.

## 13. Visual and Responsive Requirements

- Reuse the approved EthioConnect light-mode design system.
- Use approved Inter typography, colors, spacing, cards, tables, status badges, buttons, and Lucide-style icons.
- Make organization identity clearly visible throughout the workspace.
- Distinguish organization verification status from event and registration statuses.
- Keep dashboard cards consistent and readable.
- Use responsive layouts on desktop and tablet and a clean single-column experience on mobile.
- Ensure tables transform into readable cards or compact lists on mobile.
- Maintain keyboard accessibility, visible focus states, readable contrast, and touch-friendly controls.
- Avoid excessive dashboard charts or invented analytics.
- Do not create a new design system.

## 14. Prototype Behavior

Make the six dashboard states selectable through an interactive previewer.

Demonstrate:

- Organization navigation.
- Organization switching.
- Verification status variations.
- Role switching across all five organization roles.
- Role-dependent navigation and dashboard visibility.
- Event actions and verification restrictions.
- Loading, empty, and error states.

All organization data is illustrative. Do not connect to a backend or imply that sample verification, registration, payment, or event activity is genuine.

## 15. Naming and Organization

Place this page in the existing EthioConnect Organization Portal group.

Establish reusable organization workspace components for future ORG pages.

Preserve the established EthioConnect brand while making the Organization Portal clearly distinct from the Participant Portal.