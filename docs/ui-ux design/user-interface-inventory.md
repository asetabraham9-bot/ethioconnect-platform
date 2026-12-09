# EC-UX-004: User Interface Inventory

**Project:** EthioConnect  
**Document ID:** EC-UX-004  
**Version:** 0.1  
**Status:** Proposed  
**Location:** `docs/ui-ux/user-interface-inventory.md`

---

## 1. Purpose

This document identifies and organizes all user interface pages required for EthioConnect.

It serves as the master checklist for:

- Google Stitch screen generation.
- Responsive page design.
- UI coverage tracking.
- Design review and approval.
- React frontend implementation.

Every page must be consistent with the approved requirements, information architecture, authorization rules, and design system.

## 2. Design Priorities

| Priority | Meaning |
|---|---|
| P0 | Essential for the complete demonstration and primary workflows |
| P1 | Important supporting functionality |
| P2 | Secondary or future-ready interface |

Priority indicates design and implementation importance, not permission to invent or exclude approved functionality.

## 3. Public Interface

| ID | Page | Route | Priority |
|---|---|---|---|
| PUB-001 | Home | `/` | P0 |
| PUB-002 | Explore Events | `/events` | P0 |
| PUB-003 | Event Details | `/events/:eventId` | P0 |
| PUB-004 | Organizations Directory | `/organizations` | P0 |
| PUB-005 | Organization Public Profile | `/organizations/:organizationSlug` | P1 |
| PUB-006 | About | `/about` | P1 |
| PUB-007 | Contact | `/contact` | P1 |
| PUB-008 | Terms of Service | `/terms` | P1 |
| PUB-009 | Privacy Policy | `/privacy` | P1 |

## 4. Authentication Interface

| ID | Page | Route | Priority |
|---|---|---|---|
| AUTH-001 | Login | `/login` | P0 |
| AUTH-002 | Participant Registration | `/register` | P0 |
| AUTH-003 | Organization Registration | `/register/organization` | P0 |
| AUTH-004 | Forgot Password | `/forgot-password` | P1 |
| AUTH-005 | Reset Password | `/reset-password` | P1 |
| AUTH-006 | OAuth Callback / Processing | `/auth/callback` | P1 |

Google and GitHub login options must be represented in the authentication design.

Email verification and password recovery interfaces should remain future-ready. Actual email delivery is postponed initially.

## 5. Participant Interface

### 5.1 Dashboard and Discovery

| ID | Page | Route | Priority |
|---|---|---|---|
| PAR-001 | Participant Overview | `/participant` | P0 |
| PAR-002 | Discover Events | `/participant/events` | P0 |
| PAR-003 | Event Details | `/participant/events/:eventId` | P0 |

### 5.2 Registration and Tickets

| ID | Page | Route | Priority |
|---|---|---|---|
| PAR-004 | My Registrations | `/participant/registrations` | P0 |
| PAR-005 | Registration Details | `/participant/registrations/:id` | P0 |
| PAR-006 | Event Registration Form | `/participant/events/:eventId/register` | P0 |
| PAR-007 | Payment Checkout / Redirect State | `/participant/registrations/:id/payment` | P0 |
| PAR-008 | Payment Result | `/participant/registrations/:id/payment-result` | P0 |
| PAR-009 | My Tickets | `/participant/tickets` | P0 |
| PAR-010 | Ticket Details / QR Code | `/participant/tickets/:id` | P0 |

### 5.3 Profile and Notifications

| ID | Page | Route | Priority |
|---|---|---|---|
| PAR-011 | Notifications | `/participant/notifications` | P0 |
| PAR-012 | Participant Profile | `/participant/profile` | P0 |
| PAR-013 | Account Settings | `/participant/settings` | P1 |
| PAR-014 | Account Deletion Request | `/participant/settings/delete-account` | P1 |

## 6. Organization Interface

### 6.1 Organization Dashboard

| ID | Page | Route | Priority |
|---|---|---|---|
| ORG-001 | Organization Overview | `/organization` | P0 |
| ORG-002 | Organization Switcher | Shared component | P0 |
| ORG-003 | Organization Profile | `/organization/profile` | P0 |
| ORG-004 | Organization Settings | `/organization/settings` | P1 |

### 6.2 Verification Management

| ID | Page | Route | Priority |
|---|---|---|---|
| ORG-005 | Verification Status | `/organization/verification` | P0 |
| ORG-006 | Verification Application Form | `/organization/verification/application` | P0 |
| ORG-007 | Verification Correction / Resubmission | `/organization/verification/application` | P0 |
| ORG-008 | Verification Application History | `/organization/verification/history` | P1 |

The correction interface must edit and resubmit the existing application, preserving its history.

### 6.3 Event Management

| ID | Page | Route | Priority |
|---|---|---|---|
| ORG-009 | Events List | `/organization/events` | P0 |
| ORG-010 | Create Event | `/organization/events/new` | P0 |
| ORG-011 | Edit Event | `/organization/events/:id/edit` | P0 |
| ORG-012 | Event Overview | `/organization/events/:id` | P0 |
| ORG-013 | Event Schedule and Sessions | `/organization/events/:id/schedule` | P0 |
| ORG-014 | Registration Questions Builder | `/organization/events/:id/questions` | P0 |
| ORG-015 | Event Media Management | `/organization/events/:id/media` | P1 |
| ORG-016 | Event Publication / Status Confirmation | Event contextual interface | P0 |
| ORG-017 | Event Cancellation Confirmation | Event contextual interface | P0 |

### 6.4 Registration and Participant Management

| ID | Page | Route | Priority |
|---|---|---|---|
| ORG-018 | Registrations List | `/organization/registrations` | P0 |
| ORG-019 | Registration Details | `/organization/registrations/:id` | P0 |
| ORG-020 | Registration Approval / Rejection | Registration contextual interface | P0 |
| ORG-021 | Participants List | `/organization/participants` | P0 |
| ORG-022 | Participant Details | Organization contextual interface | P1 |

### 6.5 Attendance

| ID | Page | Route | Priority |
|---|---|---|---|
| ORG-023 | Attendance Dashboard | `/organization/attendance` | P0 |
| ORG-024 | QR Check-in Interface | `/organization/attendance/check-in` | P0 |
| ORG-025 | Attendance Records | `/organization/attendance/records` | P0 |

Attendance is tracked once per confirmed registration for the whole event, not separately for each session.

### 6.6 Announcements

| ID | Page | Route | Priority |
|---|---|---|---|
| ORG-026 | Announcements List | `/organization/announcements` | P1 |
| ORG-027 | Create Announcement | `/organization/announcements/new` | P1 |
| ORG-028 | Announcement Details | `/organization/announcements/:id` | P1 |

### 6.7 Finance

| ID | Page | Route | Priority |
|---|---|---|---|
| ORG-029 | Finance Overview | `/organization/finance` | P0 |
| ORG-030 | Payment Records | `/organization/finance/payments` | P0 |
| ORG-031 | Payment Details | `/organization/finance/payments/:id` | P0 |
| ORG-032 | Payment Reconciliation | Finance contextual interface | P1 |

Finance interfaces must reflect verified payment information and must not provide unauthorized manual payment confirmation.

### 6.8 Staff and Membership

| ID | Page | Route | Priority |
|---|---|---|---|
| ORG-033 | Organization Members | `/organization/members` | P0 |
| ORG-034 | Member Details | `/organization/members/:id` | P1 |
| ORG-035 | Membership Role Management | Membership contextual interface | P0 |
| ORG-036 | Membership Removal Confirmation | Membership contextual interface | P1 |

Only approved membership roles should be offered.

## 7. Platform Administration Interface

### 7.1 Dashboard and Verification

| ID | Page | Route | Priority |
|---|---|---|---|
| ADM-001 | Admin Overview | `/admin` | P0 |
| ADM-002 | Verification Applications | `/admin/verifications` | P0 |
| ADM-003 | Verification Application Details | `/admin/verifications/:id` | P0 |
| ADM-004 | Verification Approval Confirmation | Application contextual interface | P0 |
| ADM-005 | Return for Correction / Rejection | Application contextual interface | P0 |
| ADM-006 | Verification Document Viewer | Application contextual interface | P0 |

### 7.2 Organization and User Management

| ID | Page | Route | Priority |
|---|---|---|---|
| ADM-007 | Organizations Management | `/admin/organizations` | P0 |
| ADM-008 | Organization Details | `/admin/organizations/:id` | P0 |
| ADM-009 | Organization Suspension / Reactivation | Organization contextual interface | P0 |
| ADM-010 | Users Management | `/admin/users` | P0 |
| ADM-011 | User Details | `/admin/users/:id` | P1 |
| ADM-012 | User Suspension / Reactivation | User contextual interface | P0 |

### 7.3 Event Moderation and Settings

| ID | Page | Route | Priority |
|---|---|---|---|
| ADM-013 | Events Management | `/admin/events` | P0 |
| ADM-014 | Event Details | `/admin/events/:id` | P0 |
| ADM-015 | Event Moderation Confirmation | Event contextual interface | P0 |
| ADM-016 | Platform Settings | `/admin/settings` | P1 |

All platform administrators share the same initial permission level.

## 8. Shared Components and Interaction Designs

These are reusable design components rather than separate full pages.

| ID | Component | Purpose |
|---|---|---|
| CMP-001 | Public Header | Public navigation |
| CMP-002 | Dashboard Sidebar | Authenticated navigation |
| CMP-003 | Mobile Navigation | Mobile dashboard navigation |
| CMP-004 | Organization Switcher | Switch active organization |
| CMP-005 | User Profile Menu | Account navigation |
| CMP-006 | Notification Menu | Quick notification access |
| CMP-007 | Search and Filters | Search and filter records |
| CMP-008 | Event Card | Display event summaries |
| CMP-009 | Organization Card | Display organization summaries |
| CMP-010 | Statistics Card | Display dashboard metrics |
| CMP-011 | Status Badge | Display business status |
| CMP-012 | Data Table | Display operational records |
| CMP-013 | Pagination | Navigate record collections |
| CMP-014 | Confirmation Dialog | Confirm important operations |
| CMP-015 | File Upload | Upload images and documents |
| CMP-016 | QR Ticket | Display ticket and QR code |
| CMP-017 | Form Validation Feedback | Display input errors |
| CMP-018 | Toast Notification | Display operation feedback |
| CMP-019 | Empty State | Explain missing content |
| CMP-020 | Loading Skeleton | Display loading feedback |
| CMP-021 | Error State | Display failure information |
| CMP-022 | AI Assistant Panel | Support approved AI features |
| CMP-023 | Announcement Composer | Create event announcements |

## 9. Cross-Page State Requirements

The following states must be designed for relevant screens.

| State | Example |
|---|---|
| Loading | Events or registrations being retrieved |
| Empty | No registrations available |
| Error | Failed to retrieve data |
| Success | Event successfully published |
| Pending | Registration awaiting approval |
| Restricted | User lacks permission |
| Disabled | Action unavailable due to business rules |
| Processing | Payment or file upload in progress |
| Expired | Payment reservation or session expired |

Not every state requires a separate full page. Use appropriate inline feedback, dialogs, banners, or component states.

## 10. Responsive Design Deliverables

Every P0 page must have approved designs for:

- Desktop.
- Tablet.
- Mobile.

P1 pages must also be responsive. They may reuse approved layout patterns where the page structure is similar.

P2 or future-ready pages should only be generated when their functionality is approved for the current release.

Responsive designs must preserve the same information and business actions across devices.

## 11. Google Stitch Generation Strategy

To reduce unnecessary generation work, pages should be generated in related screen groups.

| Generation Group | Screens |
|---|---|
| 1. Public | Home, event discovery, event details, organizations |
| 2. Authentication | Login, participant registration, organization registration |
| 3. Participant | Overview, registration, payment, tickets, profile |
| 4. Organization Foundation | Overview, profile, verification |
| 5. Organization Events | Event list, creation, editing, event management |
| 6. Organization Operations | Registrations, participants, attendance, announcements |
| 7. Organization Finance and Staff | Finance, payments, members, roles |
| 8. Administration | Overview, verification, organizations, users, events |
| 9. Shared Components | Navigation, dialogs, tables, forms, notifications |

Each generation group must follow the approved design system and information architecture.

The same page must not be regenerated independently for desktop, tablet, and mobile if Stitch can produce consistent responsive variants from one design.

## 12. Design Tracking

Each page must be tracked using the following status:

- Not Started
- Prompt Prepared
- Generated
- Under Review
- Revision Required
- Approved

The design review document will define the final approval process.

## 13. Acceptance Criteria

The interface inventory is complete when:

- All public pages are identified.
- Authentication pages are identified.
- Participant pages are identified.
- Organization pages cover all five staff roles.
- Administration pages are identified.
- Shared components are listed.
- Important interaction states are covered.
- P0 and P1 pages have responsive design requirements.
- Google Stitch generation groups are defined.

---

**End of Document EC-UX-004**