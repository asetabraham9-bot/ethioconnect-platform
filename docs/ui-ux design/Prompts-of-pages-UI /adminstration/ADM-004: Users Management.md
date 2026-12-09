# Prompt: ADM-004 Users Management

Design **ADM-004: Users Management** for EthioConnect across Desktop, Tablet, and Mobile.

## 1. Product and design context

Continue the existing EthioConnect project.

Reuse:
- Approved EthioConnect design system.
- Light-mode palette and Inter typography.
- Existing cards, tables, badges, dialogs, and navigation components.
- Administration Portal shell established in ADM-001.

Set **Users** as the active navigation item.

This workspace allows platform administrators to browse and inspect registered user accounts across EthioConnect.

All platform administrators have equal privileges. Do not introduce additional administrator roles.

## 2. Page header and summary

Page title: **Users Management**

Description: Browse registered accounts and review their platform participation and organization memberships.

Include four summary cards:

1. Total Users
2. Participant Accounts
3. Organization Owners
4. Recently Registered Users

Use clearly illustrative sample values. Avoid presenting sample figures as actual platform analytics.

## 3. Users directory

Create a searchable and filterable user table.

Suggested columns:
- User
- Email
- Account Type
- Organization Memberships
- Registration Date
- Last Activity
- Actions

Include:
- Search by name or email.
- Filter by account type.
- Filter by registration date.
- Sorting by name and registration date.
- Pagination or load-more behavior.

Account types should distinguish:
- Participant
- Organization Owner
- Organization Staff

Important:
- A single user may belong to multiple organizations.
- Organization roles belong to individual organization memberships.
- A user who belongs to multiple organizations may have different roles in each.
- Do not treat organization membership roles as global user account types.
- Do not display platform administrator privileges as a selectable organization role.

## 4. User details

Selecting a user opens a detail drawer on desktop/tablet or a full-screen detail view on mobile.

Organize the details into sections.

### A. Account information
- Profile photo or initials fallback.
- Full name.
- Email address.
- Optional phone number.
- Account creation date.
- Last activity, if available.

Do not invent account information.

### B. Authentication information

Show a concise account authentication overview:
- Traditional email/password authentication, when configured.
- Google account connection, when linked.
- GitHub account connection, when linked.
- Email verification status.

Remember that actual email verification and delivery are postponed until a verified sending domain is available.

Do not expose password hashes, OAuth access tokens, refresh tokens, secrets, or authentication credentials.

### C. Organization memberships

If the user belongs to organizations, show a membership list containing:
- Organization name.
- Organization category.
- Membership-specific role.
- Membership status.
- Date joined.

A user may have multiple memberships.

Use the five approved organization roles:
- Owner
- Administrator
- Event Manager
- Finance Manager
- Participant Coordinator

Clearly label roles as organization-specific.

Do not allow platform administrators to edit membership roles through this page.

### D. Participant activity

When applicable, show a compact overview:
- Total registrations.
- Confirmed registrations.
- Upcoming confirmed events.
- Recent registrations.

Do not expose unnecessary private registration answers or payment details.

### E. Recent account activity

Display a concise illustrative activity timeline:
- Account created.
- Organization membership established.
- Event registration submitted.
- Profile updated.

Do not introduce an audit-log management feature.

## 5. User management actions

Keep the page focused on account inspection.

Supported actions:
- View user details.
- Navigate to an associated organization.
- Open relevant public profiles where available.

Do not introduce:
- Account suspension.
- Account deletion by platform administrators.
- Password reset on behalf of users.
- Account impersonation.
- Authentication credential editing.
- Manual email verification.
- Editing user organization roles.

These operations are not part of the approved administration scope.

## 6. Privacy and access boundaries

- Restrict this workspace to authenticated platform administrators.
- Show only information necessary for platform administration.
- Never display passwords, authentication tokens, private OAuth credentials, or sensitive payment information.
- Do not expose private organization verification documents through user details.
- Keep participant registration answers and personal information out of the general user directory.
- Organization membership information must not reveal unrelated private information from other users.

## 7. Interactive preview states

Include an interactive previewer with:

1. User directory with sample data.
2. Participant account details.
3. Organization owner account details.
4. Organization staff account with multiple memberships.
5. User linked to Google and GitHub.
6. User with email not yet verified.
7. User with no organization memberships.
8. Empty user directory.
9. Search with no results.
10. Loading and error states.

Changing the selected state should update the visible directory or user detail view.

## 8. Responsive behavior

### Desktop
- Full Administration Portal sidebar.
- Summary cards in a horizontal grid.
- Searchable user table.
- Detail side drawer.
- Membership information displayed in a readable structured layout.

### Tablet
- Collapsible navigation.
- Responsive summary cards.
- Table with prioritized columns.
- Detail panel adapted to available width.

### Mobile
- Compact Administration Portal navigation.
- Stacked summary cards.
- User cards instead of forcing a wide table.
- Full-screen user details.
- Organization memberships displayed as compact cards.
- Touch-friendly search and filter controls.

## 9. Visual requirements

- Professional, clean administration interface.
- Clear user identity and account type.
- Distinguish global account information from organization-specific memberships.
- Use consistent role and status badges.
- Avoid unnecessary charts and excessive information density.
- Use accessible contrast and keyboard navigation.
- Maintain visual consistency with ADM-001 through ADM-003.

## 10. Final output

Create:

- **@ADM-004: Users Management (Desktop)**
- **@ADM-004: Users Management (Tablet)**
- **@ADM-004: Users Management (Mobile)**

All three frames must represent the same users workspace and consistent sample data, adapted to their viewport sizes.

Preserve all approved EthioConnect requirements and privacy boundaries. Do not redesign the Administration Portal shell or introduce unapproved account-management functionality.