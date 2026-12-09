# PUB-005: EthioConnect Public Organization Profile

Design the **Public Organization Profile page** for EthioConnect.

## 1. Design Context

Use the existing:
- @EthioConnect — Design System
- @PUB-001: Public Homepage
- @PUB-002: Public Event Discovery
- @PUB-003: Public Event Details
- @PUB-004: Public Organization Directory

Reuse the established public header, footer, typography, color palette, buttons, cards, badges, and spacing.

Maintain complete visual consistency. Do not redesign shared components.

## 2. Page Objective

Give visitors a detailed public overview of a verified organization and make it easy to discover that organization's published events and training opportunities.

## 3. Page Structure

### A. Public Header and Breadcrumb

Reuse the exact public header.

Breadcrumb:

Home / Organizations / Organization Name

### B. Organization Profile Hero

Create a professional organization identity section containing:
- Organization logo.
- Organization name.
- Visible Verified badge.
- Organization category.
- City and region, if publicly provided.
- Short organization description.
- Public website link, if provided.
- Optional public social links, only when available.

Use a balanced layout with a subtle background or banner.

Do not invent social links or contact details.

### C. About the Organization

Include:
- Section heading: About [Organization Name].
- Full public organization description.
- Mission or focus areas, only if provided.
- Public location information, if available.
- Website link, if available.

Use readable long-form typography and appropriate content width.

### D. Organization Statistics

Do not invent organization statistics or popularity metrics.

If displaying event statistics, use only a clearly illustrative sample value and avoid implying it is live data.

Prefer omitting statistics when there is no reliable data.

### E. Published Events

Create a section titled:

**Opportunities from This Organization**

Include:
- Event search input scoped to this organization.
- Category filter.
- Sort control: Upcoming, Newest.
- Responsive event card grid using the exact reusable card established in PUB-002.
- View Details action on each card.

Display a realistic mixture of training programs, workshops, conferences, and seminars.

Clearly identify sample events as illustrative placeholders.

Only published events belonging to the verified organization should appear.

### F. No Published Events State

Include a reusable empty state:
- Heading: No Published Events Yet.
- Supporting text explaining that this organization has not published any upcoming opportunities.
- Browse Other Organizations action.

### G. Organization Directory Navigation

Include a secondary action:

**Back to Organizations**

This returns visitors to PUB-004.

### H. Footer

Reuse the exact public footer.

## 4. Responsive Requirements

Generate desktop, tablet, and mobile frames.

**Desktop (1440px):**
- Organization identity section with logo, name, verified status, category, and public links.
- Readable About section.
- Three-column published event grid.
- Balanced page width and spacing.

**Tablet (768px):**
- Organization identity adapts to a compact layout.
- Event grid uses two columns where space permits.
- Maintain comfortable text widths.

**Mobile (375px):**
- Organization logo and identity stack vertically.
- Organization name and verified badge remain clearly visible.
- Public links are easy to access.
- About section uses one column.
- Event cards use a single-column layout.
- Avoid horizontal overflow.

## 5. Interaction and UX Details

- Event search appears interactive.
- Category and sort controls show selected states.
- Event cards use consistent hover and focus states.
- Public links should be visually distinguishable.
- Loading and empty states should reuse existing component patterns.
- Keep organization information visually separate from its published opportunities.

## 6. Product Rules and Constraints

- Only verified organizations have public organization profiles accessible through the directory.
- Display only information marked public by the organization.
- Never expose verification documents, private addresses, internal staff lists, financial information, or administrative information.
- Show only published events.
- Do not show unpublished drafts, pending verification information, or internal event management controls.
- Do not invent ratings, reviews, followers, engagement figures, or organization performance metrics.
- Registration begins from an event details page, not directly from the organization profile.
- Use illustrative organization and event data only.

## 7. Deliverables

Create responsive **PUB-005: Public Organization Profile** screens for desktop, tablet, and mobile.

Include the no-published-events variation.

Reuse the existing EthioConnect public components and design system.

Do not generate PUB-006 or any other page yet.