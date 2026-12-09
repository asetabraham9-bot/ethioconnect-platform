# EC-UX-005: Responsive Design Guidelines

**Project:** EthioConnect  
**Document ID:** EC-UX-005  
**Version:** 0.1  
**Status:** Proposed  
**Location:** `docs/ui-ux/responsive-design-guidelines.md`

---

## 1. Purpose

Define responsive layout standards for all EthioConnect interfaces.

The objective is to provide a consistent, accessible, and usable experience across smartphones, tablets, laptops, and desktop computers.

These guidelines will be used by:

- Google Stitch for responsive UI generation.
- Designers reviewing responsive layouts.
- AI coding assistants implementing React components.
- Developers validating responsive behavior.

## 2. Responsive Design Principles

1. Mobile-first thinking: prioritize essential content and actions on small screens.
2. Content adaptation: reorganize layouts instead of merely shrinking them.
3. Consistency: maintain the same design language across all devices.
4. Accessibility: support keyboard, touch, and pointer interactions.
5. Performance: avoid unnecessarily large images and heavy visual effects.
6. Usability: keep important actions easy to access.
7. Progressive enhancement: provide a functional experience even when space is limited.

## 3. Viewport Categories

Use these initial viewport categories for design and testing.

| Device | Width | Layout Strategy |
|---|---:|---|
| Small mobile | 320-374 px | Compact single-column |
| Standard mobile | 375-767 px | Single-column and mobile navigation |
| Tablet | 768-1023 px | Adaptive layouts and collapsible navigation |
| Desktop | 1024-1439 px | Full dashboard and multi-column layouts |
| Large desktop | 1440 px+ | Wider content with controlled maximum width |

These are design targets. Exact CSS breakpoints will be defined during implementation.

## 4. Global Layout Behavior

### 4.1 Public Pages

**Desktop:**
- Horizontal navigation header.
- Main content centered within a maximum-width container.
- Multi-column event and organization grids.
- Footer arranged in multiple columns.

**Tablet:**
- Compact header.
- Two-column content grids where suitable.
- Reduced section spacing.

**Mobile:**
- Compact header with accessible menu.
- Single-column content.
- Full-width or appropriately sized primary actions.
- Stacked footer sections.
- Readable typography and comfortable spacing.

### 4.2 Authenticated Dashboards

**Desktop:**
- Persistent or collapsible sidebar.
- Top header.
- Main content region.
- Contextual page actions.

**Tablet:**
- Collapsible sidebar.
- Reduced content margins.
- Adaptive statistics and card grids.

**Mobile:**
- Compact top header.
- Navigation drawer or suitable mobile navigation.
- Single-column dashboard content.
- Contextual actions accessible without horizontal scrolling.

## 5. Navigation Responsiveness

### Public Navigation

| Device | Behavior |
|---|---|
| Desktop | Full horizontal navigation |
| Tablet | Condensed navigation or menu |
| Mobile | Compact menu with accessible navigation drawer |

### Dashboard Navigation

| Device | Behavior |
|---|---|
| Desktop | Persistent or collapsible sidebar |
| Tablet | Collapsible sidebar |
| Mobile | Navigation drawer or role-appropriate compact navigation |

Navigation requirements:

- Current page must be visually identifiable.
- Active organization must remain clear.
- User account actions must remain accessible.
- Menus must support keyboard and touch interaction.
- Navigation must not cover essential content.

## 6. Responsive Dashboard Components

### 6.1 Statistics Cards

Desktop:
- Three or four cards per row when space allows.

Tablet:
- Two cards per row.

Mobile:
- One or two cards per row depending on readability.

### 6.2 Event Cards

Desktop:
- Two or three columns depending on available space.

Tablet:
- Two columns where practical.

Mobile:
- Single-column cards with readable event details.

Images must preserve appropriate aspect ratios and must not dominate the mobile viewport.

### 6.3 Organization Cards

Desktop:
- Multi-column grid.

Tablet:
- Two-column grid where appropriate.

Mobile:
- Single-column cards.

Important organization identity, verification status, and relevant actions must remain visible.

### 6.4 Data Tables

Desktop:
- Full table layout with visible columns.

Tablet:
- Reduced columns or horizontal scrolling within a contained table region.

Mobile:
- Prefer stacked record cards for complex operational tables.
- Use horizontal scrolling only when preserving table structure is important.
- Keep essential actions accessible.
- Never cause the entire page to overflow horizontally.

### 6.5 Forms

Desktop:
- Two-column form layout when fields are logically related.

Tablet:
- One or two columns depending on available width.

Mobile:
- Single-column form layout.

Requirements:

- Labels remain visible.
- Inputs use comfortable touch targets.
- Validation messages appear near relevant fields.
- Primary actions remain easy to locate.
- Long forms use clear sections.
- Avoid unnecessary side-by-side fields on mobile.

### 6.6 Dialogs and Drawers

Desktop:
- Centered dialogs with appropriate maximum width.

Tablet:
- Responsive dialogs.

Mobile:
- Near-full-width dialogs or full-screen presentation for complex tasks.
- Important actions remain visible.
- Content must scroll independently when necessary.

## 7. Responsive Event Registration

The event registration experience must remain simple on every device.

Desktop:
- Event information and registration form may appear in separate columns.

Tablet:
- Reduced two-column layout or stacked sections.

Mobile:
- Event summary followed by registration form.
- One field per row.
- Clear required-field indicators.
- Custom registration questions displayed in a readable sequence.
- Payment action prominently displayed when applicable.

Users must be able to review their registration information before submission.

## 8. Responsive Payment Experience

Payment-related interfaces must prioritize clarity and trust.

Requirements:

- Display event and payment summary clearly.
- Show the amount and currency prominently.
- Distinguish processing, success, failure, and reconciliation states.
- Prevent repeated submission while processing.
- Keep payment status messages readable on mobile.
- Provide an accessible route back to registration details.

The interface must reflect backend-verified payment results.

## 9. Responsive QR Ticket and Attendance

### Participant Ticket

Desktop:
- Ticket presented as a centered card or panel.

Mobile:
- QR code displayed at a comfortably readable size.
- Essential event details visible without excessive scrolling.
- Ticket status clearly identified.

### Organization Check-in

Desktop:
- Dedicated check-in interface with scan and participant information areas.

Tablet:
- Adaptive scan and result layout.

Mobile:
- Scan interface prioritized.
- Clear check-in result feedback.
- Participant identity and event information displayed appropriately.

Duplicate check-ins must communicate that attendance has already been recorded.

## 10. Responsive Organization Dashboard

Organization dashboards must accommodate different operational roles without overwhelming smaller screens.

Requirements:

- Organization switcher accessible on every supported viewport.
- Role-specific navigation.
- Event management actions remain accessible.
- Registration and participant lists adapt to smaller screens.
- Finance information remains readable.
- Membership management forms remain usable.
- Verification document previews support appropriate mobile viewing.

## 11. Responsive Administration Dashboard

Administration screens must prioritize accurate information and safe operations.

Requirements:

- Verification application information remains structured.
- Documents can be opened and reviewed on smaller screens.
- Approval and correction actions remain clear.
- Organization and user records adapt to mobile.
- Suspension and moderation actions require accessible confirmation.
- Important status information must not be hidden in mobile layouts.

## 12. Responsive AI Interface

The approved AI features must adapt to available space.

- Event description assistant: integrate with the event editing workflow.
- Event discovery assistant: accessible from the discovery experience.
- FAQ assistant: compact panel or mobile-friendly conversation interface.

AI responses must not obscure essential page content.

## 13. Responsive Notification Interface

Desktop:
- Notification dropdown or dedicated notification page.

Tablet:
- Adaptive dropdown or notification panel.

Mobile:
- Dedicated notification page or full-screen panel.

Notification messages must remain readable and provide access to the related event or registration.

## 14. Touch and Interaction Requirements

- Interactive controls should generally provide a touch target of at least 44 × 44 CSS pixels.
- Maintain sufficient spacing between adjacent actions.
- Do not rely on hover interactions.
- Provide visible pressed and focus states.
- Avoid tiny icon-only controls.
- Support keyboard navigation.
- Keep important actions reachable without excessive scrolling.

WCAG 2.2 AA target requirements must also be considered during implementation.

## 15. Responsive Image and Media Rules

- Use appropriate image aspect ratios.
- Preserve important image content when cropping.
- Optimize images for smaller screens.
- Avoid unnecessarily large background images.
- Maintain readable text over images.
- Provide alternative text for meaningful images.
- Do not use decorative imagery that interferes with content.

## 16. Responsive Testing Viewports

The following viewport sizes should be included in design and implementation reviews.

| Test ID | Width | Height | Purpose |
|---|---:|---:|---|
| RWD-001 | 320 px | 640 px | Small mobile |
| RWD-002 | 375 px | 812 px | Standard mobile |
| RWD-003 | 390 px | 844 px | Modern smartphone |
| RWD-004 | 768 px | 1024 px | Tablet portrait |
| RWD-005 | 1024 px | 768 px | Tablet landscape |
| RWD-006 | 1366 px | 768 px | Standard laptop |
| RWD-007 | 1440 px | 900 px | Desktop |
| RWD-008 | 1920 px | 1080 px | Large desktop |

These are representative test viewports, not an exhaustive device list.

## 17. Google Stitch Generation Requirements

Every responsive UI generation prompt must specify:

1. Target page and user role.
2. Required content and actions.
3. Reference to `design-system.md`.
4. Reference to `information-architecture.md`.
5. Desktop layout requirements.
6. Tablet layout requirements.
7. Mobile layout requirements.
8. Important loading, empty, error, and success states.
9. Navigation behavior.
10. Restrictions against inventing unsupported functionality.

Stitch should preserve the same visual identity and content hierarchy across device variations.

## 18. Acceptance Criteria

Responsive designs are acceptable when:

- All major content is accessible on supported screen sizes.
- No unintended page-level horizontal scrolling exists.
- Navigation adapts appropriately.
- Forms remain usable.
- Tables have appropriate mobile behavior.
- Primary actions remain accessible.
- QR tickets and payment states remain clear.
- Dashboard layouts remain readable.
- Touch targets are sufficiently large.
- Designs follow the approved design system.

---

**End of Document EC-UX-005**