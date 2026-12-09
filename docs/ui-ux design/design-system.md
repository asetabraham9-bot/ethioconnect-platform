# EC-UX-002: Design System

**Project:** EthioConnect  
**Document ID:** EC-UX-002  
**Version:** 0.1  
**Status:** Proposed  
**Location:** `docs/ui-ux/design-system.md`

---

## 1. Purpose

Define a consistent visual language and reusable UI standards for all EthioConnect interfaces.

This document guides:

- Google Stitch responsive UI generation.
- Design consistency across application pages.
- Reusable React component development.
- Tailwind CSS implementation.
- Future UI improvements and maintenance.

All generated screens must follow this design system unless an approved design decision updates it.

## 2. Brand and Visual Identity

**Product name:** EthioConnect

**Design personality:**
- Professional
- Modern
- Trustworthy
- Accessible
- Welcoming
- Simple and practical

**Visual direction:** A clean, contemporary SaaS platform with a strong professional identity.

Avoid:
- Excessive gradients.
- Decorative animations.
- Unnecessary illustrations.
- Overloaded dashboard layouts.
- Excessive card usage.
- Inconsistent colors and typography.
- Unnecessary Ethiopian flag-inspired decoration.

The interface should look credible to universities, NGOs, government institutions, training centers, businesses, and individual participants.

## 3. Color System

The following is the proposed initial palette. Google Stitch should use these values consistently during the first design generation. We may refine them after reviewing the generated screens.

### 3.1 Brand Colors

| Token | Hex | Usage |
|---|---|---|
| Primary | `#1D4ED8` | Primary buttons, links, active navigation |
| Primary Dark | `#1E3A8A` | Hover states, strong emphasis |
| Primary Light | `#DBEAFE` | Selected backgrounds, subtle highlights |
| Secondary | `#0F766E` | Secondary actions and supporting accents |
| Accent | `#F59E0B` | Important highlights and attention indicators |

### 3.2 Neutral Colors

| Token | Hex | Usage |
|---|---|---|
| Background | `#F8FAFC` | Application background |
| Surface | `#FFFFFF` | Cards, forms, dialogs |
| Surface Muted | `#F1F5F9` | Secondary sections |
| Border | `#E2E8F0` | Dividers and component borders |
| Text Primary | `#0F172A` | Headings and primary content |
| Text Secondary | `#475569` | Supporting text |
| Text Muted | `#64748B` | Metadata and hints |

### 3.3 Semantic Colors

| Meaning | Color | Usage |
|---|---|---|
| Success | `#15803D` | Successful operations and confirmed states |
| Warning | `#D97706` | Pending actions and warnings |
| Error | `#DC2626` | Failed operations and validation errors |
| Information | `#2563EB` | Informational messages |

Semantic colors must be accompanied by meaningful text or icons, not color alone.

### 3.4 Color Usage Rules

- Primary blue identifies the most important action.
- Teal supports secondary emphasis.
- Amber is reserved for limited highlights.
- Neutral colors dominate the interface.
- Semantic colors communicate application status.
- Avoid using multiple strong accent colors in one component.

## 4. Typography

**Preferred font:** Inter.

Use a clean sans-serif typeface with consistent font weights and readable line spacing.

### 4.1 Type Scale

| Element | Desktop Size | Weight |
|---|---:|---|
| Page heading | 28-32 px | 700 |
| Section heading | 20-24 px | 600 |
| Card heading | 16-18 px | 600 |
| Body text | 14-16 px | 400 |
| Supporting text | 13-14 px | 400 |
| Labels | 13-14 px | 500 |
| Small metadata | 12 px minimum | 400 |

Mobile headings should adapt to smaller screens without unnecessary wrapping.

### 4.2 Typography Rules

- Use sentence case for headings and buttons.
- Avoid excessive uppercase text.
- Keep paragraphs short.
- Maintain readable contrast.
- Use consistent font weights.
- Do not use multiple unrelated font families.

## 5. Spacing System

Use a consistent 4-pixel base spacing scale.

| Token | Value |
|---|---:|
| 1 | 4 px |
| 2 | 8 px |
| 3 | 12 px |
| 4 | 16 px |
| 5 | 20 px |
| 6 | 24 px |
| 8 | 32 px |
| 10 | 40 px |
| 12 | 48 px |
| 16 | 64 px |

### Spacing Rules

- Maintain consistent page padding.
- Separate unrelated content clearly.
- Use larger spacing between major sections.
- Avoid cramped forms and dashboard cards.
- Keep repeated components aligned.

## 6. Layout and Containers

### 6.1 Public Pages

- Shared public header.
- Main content with controlled maximum width.
- Clear navigation and calls to action.
- Footer with useful navigation and platform information.
- Responsive navigation on smaller screens.

### 6.2 Authenticated Dashboards

Desktop:
- Sidebar navigation.
- Main content area.
- Compact top header.
- Optional contextual actions and breadcrumbs.

Mobile:
- Compact header.
- Mobile-friendly navigation.
- Single-column content.
- Accessible navigation drawer or bottom navigation where appropriate.

### 6.3 Content Width

Use a maximum content width around 1440 px for wide application layouts.

Forms and long-form content should use narrower readable containers.

Avoid stretching text-heavy content across the entire desktop screen.

## 7. Border Radius and Shadows

### Border Radius

| Component | Radius |
|---|---:|
| Small controls | 6 px |
| Buttons and inputs | 8 px |
| Cards | 12 px |
| Dialogs | 16 px |
| Large panels | 16 px |

### Shadows

- Use subtle shadows for elevated surfaces.
- Prefer borders over unnecessary shadows.
- Use stronger elevation only for dialogs, dropdowns, and overlays.
- Avoid excessive shadow effects.

## 8. Iconography

**Preferred icon library:** Lucide React.

Rules:

- Use consistent outline icons.
- Standard icon sizes: 16, 18, 20, and 24 px.
- Keep icon stroke weight consistent.
- Use recognizable icons for navigation and actions.
- Add accessible labels to icon-only buttons.
- Do not mix emoji with the professional interface icon system.

## 9. Component Design Standards

All screens should use consistent visual patterns for the following components.

### 9.1 Buttons

Variants:
- Primary
- Secondary
- Outline
- Ghost
- Destructive

Sizes:
- Small
- Medium
- Large

States:
- Default
- Hover
- Focus
- Disabled
- Loading

Use one visually dominant primary action per major section whenever practical.

### 9.2 Form Controls

Components:
- Text input
- Password input
- Textarea
- Select
- Checkbox
- Radio group
- Switch
- Date picker
- File uploader
- Search input

Requirements:
- Persistent visible labels.
- Clear required-field indicators.
- Helpful validation messages.
- Consistent error styling.
- Visible keyboard focus.
- Appropriate touch targets.

### 9.3 Cards

Card types:
- Event card
- Organization card
- Statistic card
- Dashboard summary card
- Information card

Cards should communicate related information without unnecessary decoration.

### 9.4 Data Tables

Use tables for administrative and operational data.

Include:
- Clear column headers.
- Consistent row spacing.
- Status indicators.
- Search and filtering where needed.
- Pagination where needed.
- Responsive alternatives on mobile.

### 9.5 Status Indicators

Use consistent semantic badges for:

- Draft
- Published
- Registration Open
- Registration Closed
- Pending
- Confirmed
- Rejected
- Cancelled
- Completed
- Verified
- Suspended
- Paid
- Failed

Status labels must reflect actual backend states. Do not invent additional business states in the UI.

### 9.6 Feedback Components

Provide consistent designs for:
- Toast notifications.
- Confirmation dialogs.
- Alert messages.
- Empty states.
- Loading skeletons.
- Error states.
- Success states.

Destructive operations require clear confirmation and consequences.

## 10. Responsive Design Standards

Every major page must be designed for three primary viewport categories.

| Device | Target Width | Design Approach |
|---|---:|---|
| Mobile | 320-767 px | Single-column and touch-friendly |
| Tablet | 768-1023 px | Adaptive navigation and layouts |
| Desktop | 1024 px+ | Full dashboard and multi-column layouts |

These are design targets. Exact implementation breakpoints will be finalized in the responsive design guidelines.

Rules:

- No unintended horizontal page scrolling.
- Navigation must adapt to available space.
- Tables must have usable mobile alternatives.
- Buttons and controls must remain touch-friendly.
- Forms must not become excessively wide.
- Important actions must remain accessible.
- Content hierarchy must remain consistent across devices.

## 11. Accessibility Standards

Target WCAG 2.2 AA.

Requirements:

- Sufficient text and interface contrast.
- Visible keyboard focus indicators.
- Semantic headings and page structure.
- Accessible form labels.
- Descriptive button names.
- Keyboard-accessible navigation and dialogs.
- Meaningful error and success messages.
- Do not rely on color alone.
- Respect reduced-motion preferences.
- Provide appropriate alternative text for meaningful images.

## 12. Interaction Standards

Maintain consistent interactions across the platform.

- Buttons provide visible interaction feedback.
- Forms show validation errors near relevant fields.
- Dialogs clearly identify their purpose.
- Destructive actions require confirmation.
- Loading operations prevent accidental duplicate submissions.
- Successful actions provide clear feedback.
- Empty states explain what the user can do next.
- Disabled controls communicate their disabled state.

Payment status must always reflect backend verification, not merely a browser redirect.

## 13. Design Consistency Across User Roles

All roles share the same brand, typography, colors, components, and interaction patterns.

Role-specific differences should primarily appear through:

- Navigation items.
- Dashboard content.
- Available actions.
- Data visibility.
- Permission restrictions.

The following application areas must remain visually consistent:

1. Public interface.
2. Authentication.
3. Participant dashboard.
4. Organization dashboard.
5. Platform administration.

Do not create separate visual identities for each dashboard.

## 14. Google Stitch Generation Rules

Every Stitch generation prompt must:

1. Identify the target page and user role.
2. Reference this design system.
3. Specify the required content and actions.
4. Describe the expected layout.
5. Include the required responsive viewports.
6. Preserve established visual consistency.
7. Avoid inventing unsupported features.
8. Include relevant interface states.

Generated screens should be reviewed before becoming approved design references.

## 15. React and Tailwind Implementation Guidance

The design system will later be translated into reusable React components and Tailwind CSS tokens.

Implementation principles:

- React with JavaScript.
- Tailwind CSS.
- Lucide React icons.
- Reusable shared components.
- Consistent design tokens.
- Responsive utility classes.
- Accessible semantic markup.
- No unnecessary UI dependencies.

The implementation must reproduce approved designs while respecting the existing application architecture.

## 16. Design Approval

This document is initially proposed.

The following require visual validation through Google Stitch:

- Final brand palette.
- Typography appearance.
- Card and button styling.
- Dashboard layout.
- Public-page visual direction.
- Responsive behavior.

Once approved, this document becomes the shared visual reference for all EthioConnect screens.

---

**End of Document EC-UX-002**