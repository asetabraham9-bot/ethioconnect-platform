# Prompt: ADM-003 Organizations Management

Design **ADM-003: Organizations Management** for EthioConnect across Desktop, Tablet, and Mobile.

## 1. Product and design context

Continue the existing EthioConnect project.

Reuse:
- Approved EthioConnect design system.
- Light-mode palette and Inter typography.
- Existing cards, tables, forms, badges, dialogs, and icons.
- Administration Portal shell established in ADM-001.

Set **Organizations** as the active navigation item.

This workspace allows platform administrators to browse and inspect organizations registered on EthioConnect.

All platform administrators have equal privileges. Do not introduce additional administrator roles.

## 2. Page header and summary

Page title: **Organizations**

Description: Browse registered organizations and review their profiles and verification status.

Include four summary cards:

1. Total Organizations
2. Verified Organizations
3. Pending Verification
4. Returned for Correction

Use clearly illustrative sample figures.

## 3. Organizations directory

Create a searchable and filterable organizations table.

Suggested columns:
- Organization
- Organization Category
- Location
- Verification Status
- Registration Date
- Published Events
- Actions

Include:
- Search by organization name or contact email.
- Filter by organization category.
- Filter by verification status.
- Filter by registration date.
- Sorting by organization name and registration date.
- Pagination or load-more behavior.

Organization categories should include:
- Universities and Colleges
- Government Institutions
- NGOs and Nonprofits
- Private Training Centers
- Companies
- Community Organizations
- Associations
- Other legally established organizations

Use realistic but clearly illustrative sample organizations.

Verification status badges:
- Pending Review
- Returned for Correction
- Verified
- Rejected

Include loading, empty, and no-search-results states.

## 4. Organization details

Selecting an organization opens a detailed view or side drawer.

Organize the information into sections:

### A. Organization profile
- Organization logo.
- Organization name.
- Category.
- Description.
- Contact email.
- Contact phone, when available.
- Country, city, and address, when available.
- Public profile status.

### B. Verification information
- Current verification status.
- Application reference.
- Submission date.
- Last review date.
- Verification history summary.

Include a contextual action linking to **ADM-002: Organization Verification Management** for the full application review.

Do not duplicate the full verification decision workflow here.

### C. Organization activity overview
Display illustrative summary information:
- Total events.
- Published events.
- Completed events.
- Total registrations.

Do not invent financial analytics or imply that these are verified real-world metrics.

### D. Organization membership overview
Show:
- Organization owner.
- Total staff members.
- The five fixed organization roles.

Do not expose unnecessary private information about organization members.

### E. Recent organization events
Display a small list of events associated with the organization:
- Event title.
- Event category.
- Event date.
- Event status.

Include a navigation link to ADM-005 Events Management.

## 5. Organization management actions

Keep platform administration actions limited to approved functionality.

Available actions:
- View organization details.
- Open its public profile, when available.
- Navigate to its verification application.
- Navigate to related platform events.

Do not introduce:
- Organization deletion.
- Manual verification-status editing outside ADM-002.
- Organization impersonation.
- Ownership transfer.
- Organization suspension or deactivation.
- Unapproved moderation or account-control workflows.

Do not display destructive actions that have no approved business rule.

## 6. Verification status behavior

Clearly communicate the meaning of each status:

- **Pending Review:** The organization is waiting for platform administrator review.
- **Returned for Correction:** The organization needs to correct its existing application.
- **Verified:** The organization has been approved.
- **Rejected:** The verification application was rejected.

Unverified organizations must not appear as verified or be presented as eligible to publish events and collect payments.

## 7. Interactive preview states

Include an interactive state previewer with:

1. Organizations directory with sample data.
2. Verified organization details.
3. Pending organization details.
4. Returned-for-correction organization details.
5. Rejected organization details.
6. Organization with no published events.
7. Empty directory.
8. Search with no results.
9. Loading and error states.

Changing the selected state should update the directory or detail view.

## 8. Responsive behavior

### Desktop
- Full Administration Portal sidebar.
- Summary cards in a horizontal grid.
- Full organizations table.
- Organization detail side drawer.

### Tablet
- Collapsible navigation.
- Responsive summary cards.
- Table with sensible column prioritization.
- Detail panel adapted to available width.

### Mobile
- Compact Administration Portal navigation.
- Stacked summary cards.
- Organization cards instead of a forced wide table.
- Full-screen organization details.
- Clearly visible verification badges.
- Touch-friendly search and filter controls.

## 9. Visual requirements

- Professional, clean administration interface.
- Clear distinction between organization identity and verification status.
- Readable organization names and category labels.
- Consistent status badges and icons.
- Restrained use of charts and summary elements.
- Accessible contrast and keyboard navigation.
- Reuse the visual language established in ADM-001 and ADM-002.

## 10. Final output

Create:

- **@ADM-003: Organizations Management (Desktop)**
- **@ADM-003: Organizations Management (Tablet)**
- **@ADM-003: Organizations Management (Mobile)**

All three frames must represent the same organizations workspace and consistent sample data, adapted to their viewport sizes.

Preserve all approved EthioConnect requirements and business rules. Do not redesign the Administration Portal shell or introduce unapproved organization-management actions.