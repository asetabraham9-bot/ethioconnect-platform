# Prompt: ADM-002 Organization Verification Management

Design **ADM-002: Organization Verification Management** for EthioConnect across Desktop, Tablet, and Mobile.

## 1. Product and design context

Continue the existing EthioConnect project.

Reuse:
- Approved EthioConnect design system.
- Light-mode palette and Inter typography.
- Existing buttons, cards, tables, forms, badges, and dialogs.
- The **Administration Portal shell established in ADM-001**.

Set **Organization Verification** as the active navigation item.

This workspace allows platform administrators to review organization verification applications and make verification decisions.

All platform administrators have equal privileges. Do not introduce additional administrator roles.

## 2. Page header and summary

Page title: **Organization Verification**

Description: Review organization applications, verify submitted information, and manage correction requests.

Include four summary cards:

1. Pending Review
2. Returned for Correction
3. Verified
4. Rejected

Use clearly illustrative sample values.

## 3. Verification application list

Create a searchable, filterable application table.

Columns:
- Organization Name
- Organization Category
- Application Reference
- Submission Date
- Application Status
- Last Updated
- Action

Include:
- Search by organization name or application reference.
- Filter by application status.
- Filter by organization category.
- Filter by submission date.
- Sorting by submission date and organization name.
- Pagination or load-more behavior.

Application statuses:
- Pending Review
- Returned for Correction
- Verified
- Rejected

Use accessible, consistent status badges.

Include loading, empty, and no-search-results states.

## 4. Verification application details

Selecting an application opens a detailed review workspace.

Display:

### A. Organization information
- Organization name.
- Organization category.
- Contact email.
- Contact phone, if provided.
- Country, city, and address, if provided.
- Organization description.
- Date registered.

### B. Submitted verification information
- Application reference.
- Submission date.
- Submitted organization information.
- Verification document list.
- Document names, types, and upload dates.
- Document preview area for supported uploaded documents.

Support illustrative document examples appropriate to the organization category.

Do not present category-specific document examples as finalized legal requirements. Actual required evidence depends on the approved verification policy.

Private verification documents must be displayed only to authorized platform administrators.

### C. Verification history

Display an ordered application history showing:
- Application submitted.
- Review started.
- Returned for correction, when applicable.
- Corrected application resubmitted.
- Verification approved or rejected.

Show timestamps and explanatory notes using illustrative data.

Preserve the same application reference when an organization corrects and resubmits an application.

Do not create a new application for every correction cycle.

## 5. Administrator review actions

Provide three primary review outcomes.

### A. Approve organization

Button: **Approve Verification**

Before approval:
- Show organization identity.
- Show a review summary.
- Require explicit confirmation.

After approval:
- Show a success state.
- Update status to Verified.
- Show the approval timestamp.
- Explain that the organization is now eligible to publish events and accept registrations, subject to other platform rules.

### B. Return for correction

Button: **Return for Correction**

Open a dialog or review panel containing:
- Required correction reason.
- Specific missing or incorrect information.
- Clear instructions for the organization.

Require a meaningful explanation before submission.

After submission:
- Set application status to Returned for Correction.
- Preserve the application and its history.
- Show a confirmation state.
- Explain that the organization can update the same application and resubmit it.

### C. Reject application

Button: **Reject Application**

Require:
- Explicit confirmation.
- A mandatory rejection reason.
- Clear explanation that the application has been rejected.

Show the resulting rejected status and retain the application history.

Do not invent an appeal workflow or automatic resubmission rules.

## 6. Verification business rules

Strictly preserve the following:

- Organizations self-register.
- An organization may have one verification application.
- A correction request returns the existing application, not a new application.
- Resubmission preserves the application reference and review history.
- Only platform administrators approve, return, or reject applications.
- Unverified organizations may access their workspace and manage unpublished event drafts.
- Unverified organizations cannot publish events, accept registrations, initiate paid registrations, collect payments, or appear as verified.
- Verified status is granted only after an authorized administrator approves the application.
- Rejected and returned applications must retain their previous review history.
- Do not allow an organization to edit or approve its own verification status.

## 7. Role and access behavior

Platform administrators share the same verification privileges.

Include an access explanation indicating that this workspace is restricted to authenticated platform administrators.

Do not introduce Super Admin, Moderator, or other platform roles.

Organization-side roles must not be given access to this administration workspace.

## 8. Interactive preview states

Include an interactive state previewer for:

1. Pending application.
2. Application returned for correction.
3. Corrected application resubmitted.
4. Verified application.
5. Rejected application.
6. Approval confirmation.
7. Return-for-correction dialog.
8. Rejection confirmation.
9. Empty application list.
10. Loading and error states.

Changing the selected state should update the visible application status, history, and available actions.

Use sample organizations and clearly illustrative document information.

## 9. Responsive behavior

### Desktop
- Full Administration Portal sidebar.
- Summary cards in a horizontal grid.
- Searchable application table.
- Detailed review panel or side drawer.
- Document preview alongside application details where space allows.

### Tablet
- Collapsible Administration Portal navigation.
- Responsive summary cards.
- Table with prioritized columns.
- Application review content adapted to available width.

### Mobile
- Compact Administration Portal navigation.
- Stacked summary cards.
- Application cards instead of a forced wide table.
- Full-screen application details.
- Stacked review actions and confirmation dialogs.
- Accessible document viewing and touch-friendly controls.

## 10. Visual requirements

- Professional, trustworthy administration interface.
- Make pending reviews easy to identify.
- Distinguish verification outcomes clearly.
- Keep sensitive document previews visually separate from public organization information.
- Use clear review instructions and confirmation dialogs.
- Maintain consistency with ADM-001.
- Ensure accessible contrast, keyboard navigation, and responsive layouts.

## 11. Final output

Create:

- **@ADM-002: Organization Verification Management (Desktop)**
- **@ADM-002: Organization Verification Management (Tablet)**
- **@ADM-002: Organization Verification Management (Mobile)**

All three frames must represent the same verification workspace and consistent sample data, adapted to their viewport sizes.

Preserve all approved EthioConnect business rules. Do not redesign the Administration Portal shell or introduce unapproved verification workflows.