# Prompt: ADM-001 Administration Dashboard

Design **ADM-001: Administration Dashboard** for EthioConnect across Desktop, Tablet, and Mobile.

## 1. Product and design context

Continue the existing EthioConnect project.

Reuse the approved EthioConnect design system:
- Light-mode visual language.
- Inter typography.
- Existing color palette, spacing, borders, shadows, and status badges.
- Consistent Lucide-style icons.
- Accessible, responsive components.

Establish a dedicated **Administration Portal shell**. This is a separate platform-level workspace, not the Organization Portal.

The administration dashboard is accessible only to authenticated platform administrators.

All platform administrators have the same privileges. Do not introduce Super Admin, Moderator, or additional administrator roles.

## 2. Administration Portal shell

### Desktop
- Sidebar navigation.
- EthioConnect administration identity.
- Dashboard navigation item active.
- Header with page title, notifications, and administrator profile menu.
- Main content area with responsive dashboard layout.

### Tablet
- Collapsible navigation.
- Compact header.
- Responsive dashboard cards and content sections.

### Mobile
- Compact header.
- Mobile-friendly navigation using a drawer or bottom navigation.
- Stacked dashboard sections.
- Touch-friendly controls.

Use the same shell consistently for future ADM pages.

## 3. Navigation structure

Include these administration navigation items:

- Dashboard
- Organization Verification
- Organizations
- Users
- Events
- Platform Settings

Do not add Reports, Audit Logs, or separate administrator-role management.

## 4. Dashboard page structure

### A. Page header

- Title: **Administration Dashboard**
- Description: Monitor platform activity and manage organization verification.
- Current date displayed as an illustrative interface value.
- Administrator profile menu.

### B. Summary cards

Create five summary cards:

1. **Total Organizations**
2. **Pending Verifications**
3. **Verified Organizations**
4. **Total Participants**
5. **Published Events**

Use clearly illustrative sample data. Do not imply that these are actual platform metrics.

Each card should have:
- A relevant icon.
- Clearly formatted value.
- Short explanatory label.
- Optional subtle trend indicator only if clearly identified as illustrative.

### C. Pending Organization Verifications

Create a prominent section showing recent organization verification applications awaiting review.

Each row or card should display:
- Organization name.
- Organization category.
- Submission date.
- Application status.
- Action to open the application.

Include a **View All Applications** link to the Organization Verification page.

Show a clear empty state when there are no pending applications.

### D. Recent Platform Activity

Show a compact activity overview containing illustrative entries such as:
- New organization registration.
- Organization verification application submitted.
- Organization verification approved.
- New event published.
- New participant registration.

Use relative timestamps as sample interface content.

Do not introduce an audit-log management feature. This is only a dashboard overview of recent platform activity.

### E. Platform overview

Include a compact section displaying:
- Organization verification status distribution.
- Organization category distribution.

Use simple, restrained visualizations.

Do not invent detailed analytics or reporting features beyond these dashboard summaries.

### F. Quick actions

Provide navigation shortcuts:
- Review Pending Verifications.
- View Organizations.
- View Users.
- Manage Events.

These actions navigate to their corresponding administration pages.

## 5. Verification and platform rules

Preserve these existing rules:

- Organizations register themselves.
- Newly registered organizations require platform administrator verification before publishing events or collecting payments.
- An organization with missing or incorrect verification information is returned for correction.
- The organization corrects and resubmits the same application.
- Verification history is preserved.
- Only platform administrators approve, reject, or return organization verification applications.
- Platform administrators have equal privileges.

Do not create organization approval controls outside the verification workflow.

## 6. Interactive preview states

Include a compact dashboard previewer with these states:

1. Dashboard with illustrative sample data.
2. Pending verification applications available.
3. No pending verification applications.
4. Empty platform activity.
5. Dashboard loading state.
6. Dashboard data-loading failure.

Changing the selected state should visibly update the dashboard.

## 7. Visual requirements

- Professional platform administration dashboard.
- Clear distinction between platform-level and organization-level navigation.
- Prioritize pending verification applications.
- Use consistent cards, tables, badges, and spacing.
- Avoid excessive charts or decorative elements.
- Maintain accessible color contrast and keyboard-friendly controls.
- Use realistic but explicitly illustrative sample content.

## 8. Final output

Create:

- **@ADM-001: Administration Dashboard (Desktop)**
- **@ADM-001: Administration Dashboard (Tablet)**
- **@ADM-001: Administration Dashboard (Mobile)**

All three frames must represent the same dashboard and sample data, adapted to their viewport sizes.

Preserve the established EthioConnect design system and approved business rules. Future administration pages must reuse the Administration Portal shell established here.