# EC-UX-007: Google Stitch Generation Guide

**Project:** EthioConnect  
**Document ID:** EC-UX-007  
**Version:** 0.1  
**Status:** Proposed  
**Location:** `docs/ui-ux/google-stitch-generation-guide.md`

---

## 1. Purpose

Define the practical workflow and prompt standards for generating EthioConnect's responsive user interfaces using Google Stitch.

The objective is to produce a consistent collection of approved UI designs that can later guide React frontend implementation.

Google Stitch is used for interface design and prototyping. It is not the source of truth for business rules, backend architecture, database structure, or application security.

## 2. Reference Documents

Use these documents as the primary design context:

| Document | Purpose |
|---|---|
| `design-system.md` | Colors, typography, spacing, components |
| `information-architecture.md` | Navigation, pages, user areas |
| `user-interface-inventory.md` | Screen list and priorities |
| `responsive-design-guidelines.md` | Responsive behavior |
| `ui-interaction-specifications.md` | User interactions and states |

Business rules, requirements, authorization, and database documentation remain authoritative for application behavior.

If a design suggestion conflicts with an approved requirement or business rule, follow the approved requirement.

## 3. Google Stitch Project Organization

Create one Google Stitch project for EthioConnect.

Use the following design organization:

```text
EthioConnect
│
├── 01 - Public Pages
├── 02 - Authentication
├── 03 - Participant Portal
├── 04 - Organization Foundation
├── 05 - Organization Events
├── 06 - Organization Operations
├── 07 - Organization Finance and Staff
├── 08 - Administration
└── 09 - Shared Components
```

Keep related pages together to maintain consistent navigation, layout, and visual language.

Use clear page names that correspond to the identifiers in `user-interface-inventory.md`.

Example:

`PUB-001 - Public Homepage`

`PAR-001 - Participant Dashboard`

`ORG-001 - Organization Dashboard`

`ADM-001 - Administration Dashboard`

## 4. Generation Strategy

Generate interfaces in the following sequence.

| Order | Group | Main Output |
|---|---|---|
| 1 | Public Pages | Homepage, event discovery, event details, organization directory |
| 2 | Authentication | Login, registration, password recovery |
| 3 | Participant Portal | Dashboard, registrations, tickets, profile |
| 4 | Organization Foundation | Dashboard, profile, verification |
| 5 | Organization Events | Event list, event creation, editing, details |
| 6 | Organization Operations | Registrations, attendance, announcements |
| 7 | Organization Finance and Staff | Payments, reports, membership management |
| 8 | Administration | Verification, organizations, users, events |
| 9 | Shared Components | Reusable interface patterns and states |

Generate one group at a time.

For each group:

1. Provide the relevant context documents or requirements.
2. Submit the group prompt.
3. Generate the screens.
4. Review visual consistency and functionality.
5. Request corrections where needed.
6. Save the approved results.

Do not generate every screen in one prompt.

## 5. Global Design Context Prompt

Use this prompt when starting the EthioConnect Stitch project.

### Prompt: Establish the EthioConnect Design Language

Design a professional, modern, responsive web application called EthioConnect.

EthioConnect is a multi-organization training and event management platform for Ethiopia. It connects organizations with participants through event discovery, training registration, payment processing, digital tickets, attendance management, and organization dashboards.

The product serves participants, organization staff, and platform administrators.

Design personality:
- Professional and trustworthy.
- Clean and modern.
- Welcoming and accessible.
- Organized and easy to navigate.
- Suitable for universities, NGOs, training centers, government institutions, companies, and community organizations.

Visual direction:
- Use the approved design system.
- Primary blue: #1D4ED8.
- Dark blue: #1E3A8A.
- Teal: #0F766E.
- Amber accent: #F59E0B.
- Background: #F8FAFC.
- White surfaces with subtle borders.
- Inter typography.
- Lucide-style interface icons.
- Consistent spacing, typography, buttons, cards, and form controls.

Design requirements:
- Prioritize usability and clear information hierarchy.
- Use realistic, coherent interface content.
- Create reusable visual patterns.
- Support desktop, tablet, and mobile layouts.
- Design meaningful loading, empty, error, success, pending, and disabled states where relevant.
- Avoid unnecessary gradients, excessive decoration, oversized typography, and clutter.
- Do not invent application features or business rules.

The result should look like a production-ready SaaS application, not a generic dashboard template.

## 6. Standard Page Generation Prompt

Use this template for each page or related page group.

### Prompt Template

Design the following EthioConnect interface:

**Page or group:** [PAGE NAME]

**Page ID:** [PAGE ID]

**User role:** [PUBLIC / PARTICIPANT / ORGANIZATION ROLE / PLATFORM ADMIN]

**Main objective:** [WHAT THE USER NEEDS TO ACHIEVE]

**Required interface elements:**
- [ELEMENT 1]
- [ELEMENT 2]
- [ELEMENT 3]

**Required interactions:**
- [INTERACTION 1]
- [INTERACTION 2]
- [INTERACTION 3]

**Relevant states:**
- Loading
- Empty
- Error
- Success
- Pending
- Disabled or restricted, where applicable

**Responsive requirements:**
- Desktop layout.
- Tablet layout.
- Mobile layout.
- Appropriate navigation and component adaptation.

**Design constraints:**
- Follow the EthioConnect design system.
- Follow the approved information architecture.
- Follow the user interface inventory.
- Follow the interaction specifications.
- Respect role-based access restrictions.
- Do not introduce unapproved features.
- Maintain consistency with previously generated EthioConnect screens.

Produce a coherent, polished, responsive interface suitable for eventual implementation in React and Tailwind CSS.

## 7. Page Group Prompts

Use the following prompts sequentially. They define the initial generation scope. Refer to `user-interface-inventory.md` for the complete page checklist.

### Group 1: Public Pages

Design the public-facing EthioConnect experience.

Generate:
- Public homepage.
- Event discovery and search.
- Event details.
- Organization directory.
- Organization public profile.
- About and contact pages.

Important requirements:
- Visitors can discover publicly available events.
- Event cards display relevant event information.
- Search and filters are easy to use.
- Event details clearly explain registration requirements.
- Registration actions direct unauthenticated users to authentication.
- Only verified organizations appear in the public organization directory.

Create a consistent public navigation bar, footer, event cards, and responsive layouts.

### Group 2: Authentication

Design the authentication experience.

Generate:
- Login.
- Participant registration.
- Organization registration.
- Forgot password.
- Reset password.
- OAuth callback or processing state.

Important requirements:
- Clearly distinguish participant and organization registration.
- Provide Google and GitHub authentication options.
- Use clear validation and error feedback.
- Keep forms simple and accessible.
- Do not require participant phone or address during OAuth authentication.

### Group 3: Participant Portal

Design the authenticated participant experience.

Generate:
- Participant dashboard.
- Event discovery.
- Event registration.
- Registration history.
- Registration details.
- Digital QR ticket.
- Notifications.
- Profile.
- Account settings.

Important requirements:
- Display relevant upcoming events and registration activity.
- Distinguish pending, confirmed, cancelled, and other applicable registration states.
- Show QR tickets only for confirmed registrations.
- Clearly communicate payment verification.
- Support individual event registration and cancellation.
- Use a responsive sidebar or mobile navigation.

### Group 4: Organization Foundation

Design the organization management foundation.

Generate:
- Organization dashboard.
- Organization switcher.
- Organization profile.
- Profile editing.
- Verification overview.
- Verification application form.
- Verification application details.
- Returned-for-correction state.

Important requirements:
- An account may belong to multiple organizations.
- Display the active organization clearly.
- Show organization verification status.
- Unverified organizations can manage profiles and unpublished drafts.
- Unverified organizations cannot publish events or collect payments.
- Returned applications must allow correction and resubmission of the same application.

### Group 5: Organization Events

Design organization event management interfaces.

Generate:
- Event list.
- Event creation.
- Event editing.
- Event details and management.
- Event publication confirmation.
- Event cancellation confirmation.
- Custom registration-question builder.

Important requirements:
- Support training, workshops, conferences, seminars, and other events.
- Support physical, online, and hybrid formats.
- Include registration capacity and pricing configuration.
- Include custom registration questions.
- Distinguish saving a draft from publishing an event.
- Clearly represent event availability and relevant status.

### Group 6: Organization Operations

Design operational management interfaces.

Generate:
- Registration list.
- Registration details.
- Pending approval queue.
- Registration approval and rejection interactions.
- Participant list.
- Event attendance dashboard.
- QR check-in scanner interface.
- Announcement creation and management.

Important requirements:
- Free registrations may use automatic or manual approval.
- Manual pending requests do not consume event capacity until approved.
- Capacity must be rechecked when approving.
- QR check-in is event-level.
- Duplicate check-ins must be rejected.
- Announcements target registered participants of the relevant event.

### Group 7: Organization Finance and Staff

Design finance and organization membership interfaces.

Generate:
- Finance dashboard.
- Payment records.
- Payment details.
- Reconciliation view.
- Organization staff list.
- Staff invitation or membership management.
- Role assignment and membership removal confirmations.

Important requirements:
- Finance information is restricted to authorized organization roles.
- Display payment states accurately.
- Do not provide a manual mark-as-paid action.
- Support the five approved organization roles:
  Owner, Administrator, Event Manager, Finance Manager, Participant Coordinator.
- Apply role-specific access and action visibility.

### Group 8: Administration

Design the platform administration experience.

Generate:
- Admin dashboard.
- Organization verification queue.
- Verification application review.
- Return-for-correction interaction.
- Approval and rejection confirmation.
- Organization management.
- User management.
- Event moderation or management.
- Platform settings.

Important requirements:
- All platform administrators have the same approved privilege level.
- Verification review must show relevant application evidence.
- Admins can return the existing application for correction.
- Show verification history and review feedback.
- Restricted documents must not appear in public interfaces.

### Group 9: Shared Components

Design reusable interface components consistent with the approved design system.

Generate:
- Buttons.
- Form fields.
- Dropdowns.
- Search and filters.
- Cards.
- Data tables.
- Status badges.
- Confirmation dialogs.
- Toast notifications.
- Tabs.
- Pagination.
- Empty states.
- Loading skeletons.
- Error states.
- Responsive navigation.
- File upload component.

These should be consistent with the previously generated pages.

## 8. Responsive Design Generation

For every major page, request responsive layouts.

Use these viewport categories:

| Category | Width |
|---|---:|
| Small mobile | 320–374px |
| Standard mobile | 375–767px |
| Tablet | 768–1023px |
| Desktop | 1024–1439px |
| Large desktop | 1440px and above |

Use this additional instruction:

> Generate responsive versions of the approved interface. Preserve the information hierarchy and important actions. Adapt navigation, cards, tables, forms, and sidebars to each viewport. Do not merely shrink the desktop interface. Ensure mobile controls remain accessible and touch-friendly.

If Stitch does not provide the required responsive variants in one generation, generate the desktop and mobile layouts separately while maintaining the same design language.

## 9. Design Refinement Prompts

Use these prompts when a generated screen needs improvement.

### Visual Consistency

Refine this interface to match the established EthioConnect design system. Maintain the same color palette, typography, spacing, buttons, cards, navigation, and component styles used in the other approved screens. Do not redesign unrelated elements.

### Usability Improvement

Improve the information hierarchy and usability of this page. Make the primary action clear, reduce unnecessary visual clutter, improve content grouping, and ensure important information is easy to scan. Preserve all required functionality.

### Mobile Improvement

Improve this interface for mobile devices. Reorganize navigation and content, adapt tables and forms, maintain readable typography, and make all important actions touch-friendly. Do not simply scale down the desktop design.

### Interaction Improvement

Improve the interaction states on this screen. Add clear loading, disabled, validation, success, error, pending, and confirmation feedback where appropriate. Follow the approved interaction specifications and do not invent new business behavior.

### Accessibility Improvement

Improve accessibility by ensuring readable contrast, clear labels, visible focus states, understandable validation messages, keyboard-accessible controls, and appropriate touch targets.

## 10. Design Naming and Saving Convention

Use the page identifiers from `user-interface-inventory.md`.

Recommended naming:

```text
PUB-001-public-homepage
PUB-002-event-discovery
PUB-003-event-details

AUTH-001-login
AUTH-002-participant-registration

PAR-001-participant-dashboard
PAR-002-event-discovery

ORG-001-organization-dashboard
ORG-002-organization-profile

ADM-001-admin-dashboard
ADM-002-verification-queue
```

Save approved design exports or project references in the corresponding directory:

```text
docs/ui-ux/designs/
├── public/
├── authentication/
├── participant/
├── organization/
└── administration/
```

Keep reusable design assets in:

```text
docs/ui-ux/assets/
```

Use consistent filenames and preserve the original Stitch project as the primary editable design source.

## 11. Important Design Rules

1. Do not invent pages outside the approved inventory without documenting the need.
2. Do not invent backend functionality.
3. Do not change approved role permissions.
4. Do not show restricted actions to unauthorized roles as available actions.
5. Do not display payment success before backend verification.
6. Do not change approved registration or capacity rules.
7. Keep navigation consistent across related pages.
8. Reuse established design patterns.
9. Generate mobile layouts intentionally.
10. Treat generated designs as proposals until reviewed and approved.

## 12. Final Design Deliverables

The Google Stitch phase should produce:

- A consistent visual design language.
- Public-facing pages.
- Authentication pages.
- Participant portal.
- Organization dashboard and management pages.
- Administration dashboard and management pages.
- Responsive desktop, tablet, and mobile layouts.
- Reusable interface components.
- Key interaction states and workflow prototypes.
- Saved design references and assets.

The final designs will be reviewed against `design-review-and-approval.md`.

## 13. Handoff to Frontend Development

After the designs are approved:

1. Keep all approved design references organized.
2. Map every approved screen to its page ID.
3. Confirm that all P0 screens have been covered.
4. Resolve visual inconsistencies.
5. Ensure required responsive variants are available.
6. Prepare the UI/UX documents and approved designs for the coding assistant.

The coding assistant must use the approved project specifications and designs as implementation references.

It must not treat generated UI designs as authority to change business rules, database structures, or backend security requirements.

**End of Document EC-UX-007**