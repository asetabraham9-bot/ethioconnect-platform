# PUB-004: EthioConnect Public Organization Directory

Design the **Public Organization Directory page** for EthioConnect.

## 1. Design Context

Use the existing:
- @EthioConnect — Design System
- @PUB-001: Public Homepage
- @PUB-002: Public Event Discovery
- @PUB-003: Public Event Details

Reuse the established public header, footer, typography, color palette, buttons, cards, badges, form controls, and spacing.

Maintain consistent visual identity. Do not redesign shared components.

## 2. Page Objective

Help visitors discover organizations using EthioConnect to publish training programs, workshops, conferences, and other opportunities.

The directory must build trust by displaying only organizations with verified status.

## 3. Page Structure

### A. Public Header

Reuse the exact public header from previous pages.

### B. Page Introduction

Include:
- Heading: **Discover Organizations**
- Supporting text: Explore verified organizations offering learning opportunities and events across Ethiopia.
- Search input: "Search organizations by name or keyword..."
- Search icon and clear-search action.

### C. Organization Categories

Provide selectable category filters:
- All Organizations
- Universities & Colleges
- Government Institutions
- NGOs & Nonprofits
- Private Training Centers
- Companies
- Community Organizations
- Associations
- Other Organizations

Use horizontally scrollable chips or a responsive category selector.

### D. Directory Layout

Create a clean desktop layout with:

**Filter sidebar:**
- Organization category
- Location (city or region)
- Clear all filters

**Main content area:**
- Heading: "Verified Organizations"
- Illustrative result count
- Sort control: A–Z, Recently Added
- Responsive organization card grid.

### E. Organization Cards

Each card should include:
- Organization logo.
- Organization name.
- Visible verified badge.
- Organization category.
- City/region, when publicly provided.
- Short public description.
- Optional website link, only if published.
- View Organization Profile action.

Use varied illustrative Ethiopian organization examples, such as a university, nonprofit, government institution, private training center, and company.

Clearly treat all sample organizations as placeholders, not real verified directory entries.

### F. Directory States

Include reusable variations for:
- Default results.
- No matching organizations.
- Loading skeletons.
- Search results with active filter chips.

Provide a useful empty-state message and Clear Filters action.

### G. Pagination

Include:
- Previous
- Page numbers
- Next

Use compact pagination on mobile.

### H. Footer

Reuse the exact public footer.

## 4. Responsive Requirements

Generate desktop, tablet, and mobile frames.

**Desktop (1440px):**
- Search near the top.
- Category navigation below the introduction.
- Filter sidebar on the left.
- Three-column organization card grid where space permits.

**Tablet (768px):**
- Filters become a collapsible panel or filter drawer.
- Two-column organization cards where space permits.
- Category selector adapts without overflow.

**Mobile (375px):**
- Search spans full width.
- Categories scroll horizontally or use a compact selector.
- Filters open through a prominent Filter button and mobile drawer/bottom sheet.
- Organization cards use one column.
- Pagination remains compact and usable.

Ensure no horizontal page overflow.

## 5. Interaction and UX Details

- Search input appears interactive.
- Category and location filters have clear selected states.
- Active filters appear as removable chips where appropriate.
- Clear All action is visible.
- Sort control is easy to understand.
- Cards have consistent hover and focus states.
- Verified badges must be distinguishable and accessible.

## 6. Product Rules and Constraints

- Only verified organizations appear in the public organization directory.
- An organization must not appear publicly as verified before platform administration approves its verification application.
- Do not expose organization verification documents, internal staff details, private contact information, or internal dashboard information.
- Display only public organization profile information.
- Do not invent organization ratings, reviews, follower counts, event counts, or popularity metrics.
- Do not imply that organizations can be contacted through a feature that is not part of the approved scope.
- Use illustrative organization content only.

## 7. Deliverables

Create responsive **PUB-004: Public Organization Directory** screens for desktop, tablet, and mobile.

Include reusable loading, empty, and filtered-result state variations.

Use the established EthioConnect design system and public components.

Do not generate PUB-005 or any other page yet.