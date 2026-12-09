# PUB-002: EthioConnect Public Event Discovery

Design the **Public Event Discovery page** for EthioConnect.

## 1. Design Context
Use the existing **@EthioConnect — Design System** and the established visual patterns from **@PUB-001: Public Homepage**.

Maintain the same:
- Header and navigation
- Typography and color palette
- Button styles and form controls
- Card design and spacing
- Border radius, shadows, and icon style
- Footer
- Responsive behavior

Do not create a new visual language or redesign shared components.

## 2. Page Objective
Allow visitors to discover, search, filter, and explore publicly published events and training opportunities offered by verified organizations.

The page must make event discovery straightforward, with clear filters and readable event cards.

## 3. Page Structure

### A. Public Header
Reuse the exact public header from PUB-001.

### B. Page Introduction
Include:
- Heading: **Explore Opportunities**
- Supporting text: Discover training programs, workshops, conferences, and events from organizations across Ethiopia.
- Search input with placeholder: "Search events, topics, or organizations..."
- Search icon and clear-search control.

### C. Event Categories
Provide selectable category filters:
- All
- Training
- Workshop
- Conference
- Seminar
- Other Events

Use compact category chips or tabs consistent with the design system.

### D. Event Discovery Layout

Create a two-column desktop layout:

**Left sidebar: Filters**
- Event category
- Event format: Physical, Online, Hybrid
- Location: Search/select location
- Price: Free, Paid
- Date: Upcoming, This week, This month
- Clear all filters action

Filters should be visually grouped and easy to use.

**Main content area:**
- Results heading: "Discover Events"
- Dynamic-looking result count (use illustrative sample data)
- Sort control: Most Relevant, Newest, Upcoming
- Responsive event card grid.

### E. Event Cards

Create realistic illustrative event cards with:
- Event cover image
- Event title
- Verified organization name with verification indicator
- Category badge
- Date and time
- Location or Online indicator
- Price in ETB or Free label
- Short description
- View Details action

Use varied sample events representing Ethiopian opportunities. All events and organizations must be clearly treated as illustrative placeholders, not real published listings.

Show a mix of physical, online, and hybrid events, and free and paid opportunities.

### F. Results States
Design the following relevant states:
- Default results with multiple event cards.
- No-results state with a helpful message and Clear Filters action.
- Loading state using card skeletons.

These can be presented as separate visual states or component variations, not necessarily as separate full pages.

### G. Pagination
Include a clean pagination component with:
- Previous
- Page numbers
- Next

Use a sensible desktop layout and compact mobile presentation.

### H. Footer
Reuse the footer from PUB-001.

## 4. Responsive Requirements

Generate desktop, tablet, and mobile layouts.

**Desktop (1440px):**
- Search area at the top.
- Filter sidebar on the left.
- Event results on the right.
- Three-column event card grid where space permits.

**Tablet (768px):**
- Filters become a collapsible panel or filter drawer.
- Event cards use two columns where space permits.

**Mobile (375px):**
- Single-column event cards.
- Search input spans full width.
- Filters accessible through a prominent Filter button and mobile drawer/bottom sheet.
- Category chips horizontally scrollable.
- Pagination remains compact and usable.

Ensure no horizontal page overflow.

## 5. Interaction and UX Details
- Search and filters should appear interactive.
- Selected filters must have clear visual states.
- Display active filters as removable chips when appropriate.
- Provide a visible Clear All action.
- Use consistent hover, focus, disabled, and selected states.
- Maintain readable spacing and accessible contrast.

## 6. Design Constraints
- This is a public page. Visitors do not need to sign in to browse events.
- Only published events from verified organizations appear in public discovery.
- Do not display private organization information or verification documents.
- Do not imply that visitors can register directly from an event card. Registration begins on the event details page and requires participant authentication.
- Do not invent real organizations, events, or availability. Use clearly illustrative placeholder content.
- Do not add features outside the approved EthioConnect product scope.

## 7. Deliverables
Create the responsive **PUB-002: Public Event Discovery** screen using the existing EthioConnect design system.

Include desktop, tablet, and mobile frames, plus the relevant loading and empty-state variations.

Do not generate PUB-003 or any other page yet.