# PUB-003: EthioConnect Public Event Details

Design the **Public Event Details page** for EthioConnect.

## 1. Design Context

Use the existing:
- @EthioConnect — Design System
- @PUB-001: Public Homepage
- @PUB-002: Public Event Discovery

Reuse established colors, typography, header, footer, buttons, cards, badges, spacing, and responsive patterns.

Do not redesign the shared visual language.

## 2. Page Objective

Help visitors understand an event before deciding whether to register.

The page must present event information, hosting organization details, schedule, venue or online access information, pricing, and registration availability.

Visitors can browse event details without signing in. Registration requires participant authentication.

## 3. Page Structure

### A. Public Header

Reuse the exact public header from PUB-001 and PUB-002.

### B. Breadcrumb Navigation

Show a simple breadcrumb:

Home / Explore Events / Event Title

### C. Event Hero Section

Include:
- Wide event cover image.
- Event category badge.
- Event title.
- Short event summary.
- Verified organization name and logo.
- Event format badge: Physical, Online, or Hybrid.
- Publication or upcoming status where appropriate.

Use a polished, readable layout with strong visual hierarchy.

### D. Event Information and Registration Panel

Use a two-column desktop layout.

**Main content column:**

#### Event Overview
- Full event description with readable paragraphs.
- Learning objectives or expected outcomes.
- Target audience.
- Prerequisites, if provided.

#### Event Schedule
- Start date and end date.
- Daily schedule or agenda when available.
- Time zone clearly identified as East Africa Time (EAT, UTC+3).

#### Location and Format
- Physical: venue name, city, and address.
- Online: indicate that access instructions are provided to confirmed participants.
- Hybrid: display both physical venue and online participation information appropriately.

Never expose private meeting links publicly.

#### Hosting Organization
- Organization logo and name.
- Verified indicator.
- Organization category and public description.
- View Organization Profile action.

#### Additional Information
- Contact or public inquiry information, if published.
- Event policies and cancellation information, if configured.
- Registration closing date, if applicable.

**Right sidebar: Registration Summary Card**

Show:
- Event date.
- Event format and location.
- Registration deadline.
- Available price: Free or ETB amount.
- Registration status.
- Primary action: **Register for Event**.

The card should remain visible while scrolling on desktop where appropriate, but must not obscure content.

### E. Registration Status Variations

Include visual variations for these scenarios:

1. **Registration Open:** Show Register for Event.
2. **Registration Not Yet Open:** Show a clear opening date and disabled registration action.
3. **Registration Closed:** Show registration closed and remove the registration action.
4. **Event Full:** Show a clearly communicated full-capacity status and disabled registration action.
5. **Event Cancelled:** Show a prominent cancellation notice and explain that registration is unavailable.

Do not invent a waitlist feature.

These should be component/state variations, not five separate full pages.

### F. Related Events

Display a section titled **You May Also Be Interested In** with three illustrative event cards.

Reuse the event card design established in PUB-001/PUB-002.

### G. Footer

Reuse the exact public footer.

## 4. Responsive Requirements

Generate desktop, tablet, and mobile frames.

**Desktop (1440px):**
- Wide event hero.
- Main content and registration sidebar.
- Sticky registration summary where appropriate.
- Related events in a three-column grid.

**Tablet (768px):**
- Adapt the content and registration summary to a balanced layout.
- Avoid narrow text columns.
- Keep important registration information visible.

**Mobile (375px):**
- Single-column layout.
- Event hero image scales naturally.
- Registration summary appears near the top after the event introduction.
- Keep the Register for Event action easy to reach.
- Avoid a sidebar that consumes too much screen width.
- Related events use a mobile-friendly layout.

Ensure no horizontal overflow.

## 5. Visual and Interaction Details

- Clear content hierarchy and readable long-form descriptions.
- Consistent badges for category, format, and status.
- Distinguishable primary and secondary actions.
- Accessible focus and hover states.
- Appropriate loading, unavailable, and error feedback variations where useful.
- Do not overcrowd the registration card.

## 6. Product Rules and Constraints

- Only publicly published events from verified organizations are accessible through public event discovery.
- Visitors may view event details without authentication.
- Selecting Register for Event begins the participant authentication/registration journey.
- Do not collect registration answers directly on this public details page.
- Do not claim that payment is successful based on a browser redirect.
- Paid registration must be verified by the backend before confirmation.
- Display prices in ETB.
- Do not promise refunds. The initial platform scope does not support refunds.
- Do not expose private online meeting links, private contact information, or internal organization data.
- Use illustrative event and organization content only. Do not present placeholders as real published opportunities.
- Do not invent registration availability or remaining-seat counts.

## 7. Deliverables

Create responsive **PUB-003: Public Event Details** screens for desktop, tablet, and mobile.

Include the registration status variations as reusable component/state variations.

Use the established EthioConnect design system and existing public components.

