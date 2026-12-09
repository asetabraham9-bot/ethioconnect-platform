# EC-UX-003: Information Architecture

**Project:** EthioConnect  
**Document ID:** EC-UX-003  
**Version:** 0.1  
**Status:** Proposed  
**Location:** `docs/ui-ux/information-architecture.md`

---

## 1. Purpose

Define the information structure, page hierarchy, navigation systems, and user journeys of EthioConnect.

This document serves as the reference for:

- Organizing application pages.
- Designing navigation menus.
- Defining dashboard structures.
- Preparing Google Stitch screen-generation prompts.
- Maintaining consistent user experiences across different roles.

## 2. Application Structure

EthioConnect is organized into five main interface areas:

| Area | Primary Users | Purpose |
|---|---|---|
| Public | Visitors | Discover events and organizations |
| Authentication | Visitors and users | Register, log in, and recover access |
| Participant | Participants | Manage registrations, payments, tickets, and profile |
| Organization | Organization staff | Manage organizations, events, participants, and operations |
| Administration | Platform administrators | Manage platform operations and organization verification |

Each area shares the same design system and brand identity.

## 3. Global Navigation

### 3.1 Public Navigation

**Header navigation:**

- Home
- Explore Events
- Organizations
- About
- Log In
- Get Started

**Footer navigation:**

- Home
- Explore Events
- Organizations
- About
- Contact
- Terms of Service
- Privacy Policy

Footer destinations such as Contact and legal pages are informational interface pages. Their final content will be established separately.

### 3.2 Authenticated Navigation

Authenticated users receive navigation appropriate to their role and permissions.

The interface must not display actions that the current user is not authorized to perform.

Users who belong to multiple organizations need an organization switcher to select the organization they are currently managing.

## 4. Public Interface Structure

### 4.1 Home

Route: `/`

Purpose:
- Introduce EthioConnect.
- Explain the platform's value.
- Highlight published and discoverable events.
- Encourage participants to explore opportunities.
- Direct organizations to registration.

Main sections:
1. Header and hero section.
2. Featured events.
3. Upcoming events.
4. Participating organizations.
5. Platform benefits.
6. Organization participation call to action.
7. Footer.

### 4.2 Explore Events

Route: `/events`

Purpose:
- Allow visitors to discover published events.

Features:
- Event search.
- Category filters.
- Location filters.
- Date filters.
- Price filters.
- Event format filters.
- Event cards.
- Pagination or progressive loading.

### 4.3 Event Details

Route: `/events/:eventId`

Purpose:
- Present complete public event information.

Sections:
- Event cover image.
- Event title and description.
- Organizing organization.
- Date and schedule.
- Venue or online format.
- Price and availability.
- Objectives and agenda.
- Registration information.
- Registration action.

Registration requires participant authentication.

### 4.4 Organizations Directory

Route: `/organizations`

Purpose:
- Allow visitors to browse verified organizations.

Features:
- Organization search.
- Category filters.
- Organization cards.
- Public organization information.

Only verified organizations should appear in the public directory.

### 4.5 Organization Public Profile

Route: `/organizations/:organizationSlug`

Purpose:
- Display public information about a verified organization.

Sections:
- Organization logo and name.
- Category and description.
- Contact or website information where publicly available.
- Published events.
- Organization verification indicator.

## 5. Authentication Interface

| Page | Route | Purpose |
|---|---|---|
| Login | `/login` | Authenticate existing users |
| Participant registration | `/register` | Create participant account |
| Organization registration | `/register/organization` | Begin organization onboarding |
| Forgot password | `/forgot-password` | Request password recovery |
| Reset password | `/reset-password` | Complete password recovery |
| OAuth callback | `/auth/callback` | Complete social authentication |

Google and GitHub authentication should be integrated into the login and registration experience.

Participant and organization registration must remain clearly distinguishable.

Email verification and recovery interfaces should be designed with future readiness in mind, even though actual email delivery is postponed initially.

## 6. Participant Dashboard

Base route: `/participant`

### 6.1 Sidebar Navigation

1. Overview
2. Discover Events
3. My Registrations
4. My Tickets
5. Notifications
6. My Profile
7. Account Settings

### 6.2 Page Inventory

| Page | Route | Main Purpose |
|---|---|---|
| Overview | `/participant` | Registration and activity summary |
| Discover Events | `/participant/events` | Explore available events |
| Registration Details | `/participant/registrations/:id` | View registration status and details |
| My Registrations | `/participant/registrations` | View registration history |
| My Tickets | `/participant/tickets` | Access confirmed registration QR tickets |
| Ticket Details | `/participant/tickets/:id` | Display event ticket and QR code |
| Notifications | `/participant/notifications` | View persisted notifications |
| Profile | `/participant/profile` | Manage personal information |
| Account Settings | `/participant/settings` | Manage account settings |
| Delete Account | `/participant/settings/delete-account` | Submit account deletion request |

### 6.3 Participant Overview

Suggested dashboard sections:

- Welcome message.
- Upcoming registrations.
- Registration status summary.
- Upcoming events.
- Recent notifications.
- Quick access to tickets.

Only information relevant to the participant should appear.

## 7. Organization Dashboard

Base route: `/organization`

Organization users may belong to multiple organizations and have different roles in each organization.

The selected organization determines the data and available operations.

### 7.1 Shared Dashboard Layout

**Top navigation:**
- Organization switcher.
- Notifications.
- User profile menu.

**Sidebar navigation:**
1. Overview
2. Organization Profile
3. Verification
4. Events & Programs
5. Registrations
6. Participants
7. Attendance
8. Announcements
9. Finance
10. Staff & Members
11. Organization Settings

Navigation items must be filtered according to the active membership role.

### 7.2 Organization Pages

| Page | Route | Main Purpose |
|---|---|---|
| Overview | `/organization` | Organization activity summary |
| Organization Profile | `/organization/profile` | View and edit organization information |
| Verification Status | `/organization/verification` | View application and review status |
| Verification Submission | `/organization/verification/application` | Submit or update verification information |
| Events List | `/organization/events` | Manage organization events |
| Create Event | `/organization/events/new` | Create an event draft |
| Edit Event | `/organization/events/:id/edit` | Edit an existing event |
| Event Details | `/organization/events/:id` | Manage a specific event |
| Registrations | `/organization/registrations` | Review registrations |
| Registration Details | `/organization/registrations/:id` | View individual registration information |
| Participants | `/organization/participants` | Browse event participants |
| Attendance | `/organization/attendance` | Manage event check-in |
| Announcements | `/organization/announcements` | Publish participant announcements |
| Finance | `/organization/finance` | View payment and financial information |
| Payment Details | `/organization/finance/:id` | View payment attempt information |
| Members | `/organization/members` | Manage organization membership |
| Member Details | `/organization/members/:id` | View membership information |
| Settings | `/organization/settings` | Manage organization settings |

### 7.3 Event Management Subpages

A selected event should provide contextual navigation:

- Overview
- Event Information
- Schedule and Sessions
- Registration Questions
- Registrations
- Participants
- Attendance
- Announcements
- Event Media

Only actions permitted by the current staff role should be displayed.

### 7.4 Role-Based Dashboard Visibility

| Navigation / Capability | Owner | Admin | Event Manager | Finance Manager | Participant Coordinator |
|---|---|---|---|---|---|
| Overview | Yes | Yes | Yes | Yes | Yes |
| Organization Profile | Yes | Yes | No | No | No |
| Verification | Yes | Yes | No | No | No |
| Events Management | Yes | Yes | Yes | No | No |
| Registrations | Yes | Yes | Yes | Limited | Yes |
| Participants | Yes | Yes | Yes | No | Yes |
| Attendance | Yes | Yes | Yes | No | Yes |
| Announcements | Yes | Yes | Yes | No | No |
| Finance | Yes | Yes | No | Yes | No |
| Staff Management | Yes | Yes | No | No | No |
| Organization Settings | Yes | Yes | No | No | No |

The table defines navigation visibility at a high level. Actual access must follow the authorization design and server-side permission checks.

## 8. Platform Administration

Base route: `/admin`

### 8.1 Administration Navigation

1. Overview
2. Verification Applications
3. Organizations
4. Users
5. Events
6. Platform Settings

### 8.2 Administration Pages

| Page | Route | Main Purpose |
|---|---|---|
| Admin Overview | `/admin` | Platform activity summary |
| Verification Applications | `/admin/verifications` | Review organization applications |
| Verification Details | `/admin/verifications/:id` | Review evidence and application history |
| Organizations | `/admin/organizations` | Manage organization records and statuses |
| Organization Details | `/admin/organizations/:id` | Inspect organization information |
| Users | `/admin/users` | Manage platform user accounts |
| User Details | `/admin/users/:id` | Review user account information |
| Events | `/admin/events` | Review and moderate platform events |
| Event Details | `/admin/events/:id` | Inspect event information |
| Platform Settings | `/admin/settings` | Manage available platform configuration |

### 8.3 Verification Review Interface

The verification details page should support:

- Organization information.
- Submitted evidence.
- Application status.
- Previous correction and resubmission history.
- Approve application.
- Return application for correction with feedback.
- Reject application with a reason.

Verification documents must remain restricted to authorized users.

### 8.4 Platform Moderation

Administration screens should support the approved platform management operations, including organization and user suspension/reactivation and event moderation.

All platform administrators share the same permission level initially.

## 9. Shared Interface Elements

The following components should be reusable across application areas:

- Public header.
- Dashboard sidebar.
- Mobile navigation.
- User profile menu.
- Organization switcher.
- Notification menu.
- Breadcrumb navigation.
- Search and filter panels.
- Data tables.
- Pagination.
- Confirmation dialogs.
- Toast messages.
- Status indicators.
- Empty states.
- Loading skeletons.
- Error states.

## 10. Navigation and Access Rules

1. Visitors can access public pages without authentication.
2. Participants must authenticate to manage registrations and tickets.
3. Organization dashboards require an active organization membership.
4. Organization operations must respect the active membership role.
5. Platform administration requires platform administrator authorization.
6. Unverified organizations can access permitted onboarding and draft-management pages but cannot publish events.
7. Restricted pages must be protected by backend authorization, not merely hidden navigation.
8. Direct URLs must enforce the same permissions as navigation actions.
9. Switching organizations must update the active organization context.
10. Users without the necessary permission must receive an appropriate access-denied response.

## 11. Important User Journeys

### Journey A: Visitor Registers for an Event

Home → Explore Events → Event Details → Login/Register → Registration → Registration Status → Ticket (after confirmation).

### Journey B: Organization Onboarding

Home → Organization Registration → Organization Dashboard → Complete Profile → Verification Submission → Review Status → Correction or Approval.

### Journey C: Organization Publishes an Event

Organization Dashboard → Events → Create Event → Enter Details → Save Draft → Publish (after verification and permission checks).

### Journey D: Organization Manages Registrations

Organization Dashboard → Events → Select Event → Registrations → Review Registration → Approve or Reject (where manual approval applies).

### Journey E: Participant Attends an Event

Participant Dashboard → My Tickets → Display QR Ticket → Event Check-in → Attendance Confirmation.

### Journey F: Platform Administrator Reviews Verification

Admin Dashboard → Verification Applications → Select Application → Review Information and Documents → Approve, Reject, or Return for Correction.

### Journey G: Finance Manager Reviews Payments

Organization Dashboard → Finance → Payment Records → Payment Details → Review Verified Payment Information.

## 12. Responsive Navigation Behavior

### Desktop

- Public pages use a horizontal header.
- Authenticated dashboards use a persistent or collapsible sidebar.
- Organization switcher and account actions remain accessible in the top header.
- Tables and multi-column layouts are supported.

### Tablet

- Dashboard sidebar can collapse.
- Navigation labels remain accessible.
- Content columns adapt to available width.
- Data tables use responsive alternatives when needed.

### Mobile

- Public navigation uses a compact menu.
- Dashboard navigation uses a drawer or suitable mobile navigation pattern.
- Organization switcher remains accessible.
- Dashboard content uses a single-column layout.
- Tables become readable cards or horizontally scrollable data regions.
- Primary actions remain easy to reach.

## 13. Design and Implementation Notes

Google Stitch must generate pages according to the structures defined in this document.

Each page must:

- Have a clear title and purpose.
- Display only relevant information.
- Respect the user's role and active organization.
- Use the approved design system.
- Support desktop, tablet, and mobile layouts.
- Include important empty, loading, error, and success states.

Routes are proposed frontend navigation paths. They do not replace backend authorization or API design.

## 14. Acceptance Criteria

The information architecture is ready for screen generation when:

- All five application areas are represented.
- All five organization roles have appropriate navigation.
- Public and authenticated page structures are defined.
- Important user journeys are represented.
- Organization switching is accounted for.
- Restricted navigation and direct-route access rules are documented.
- Responsive navigation behavior is defined.

---

**End of Document EC-UX-003**