# Prompt: PAR-002: Participant Event Discovery

Design **PAR-002: Participant Event Discovery** for EthioConnect, reusing the approved Participant Portal shell established in PAR-001.

This page belongs to the authenticated Participant Portal. It is not a redesign of the public event discovery page.

## 1. Page Purpose

Allow authenticated participants to discover relevant training programs, workshops, conferences, seminars, and other events published by verified organizations.

Participants should be able to search, filter, compare, and open event details before deciding whether to register.

## 2. Responsive Frames

Create three responsive designs:

- PAR-002: Event Discovery (Desktop)
- PAR-002: Event Discovery (Tablet)
- PAR-002: Event Discovery (Mobile)

Preserve the PAR-001 navigation behavior:

- Desktop: persistent left sidebar.
- Tablet: collapsible top navigation.
- Mobile: established five-tab bottom navigation.
- Keep the page header, notification shortcut, and participant account menu consistent.

Mark **Discover Events** as the active navigation item.

## 3. Page Header

**Title:** Discover Events

**Supporting text:** Explore learning opportunities, training programs, and events from organizations across Ethiopia.

Include:

- Search input with placeholder: "Search events by title, topic, or organization..."
- Search action or responsive search behavior.
- A clear-filter action when filters are active.

## 4. Discovery Filters

Provide an accessible filter area on desktop and a collapsible filter panel or drawer on smaller screens.

Include:

### Event Category
- Training
- Workshop
- Conference
- Seminar
- Other

### Event Format
- Physical
- Online
- Hybrid

### Price
- All
- Free
- Paid

### Location
- Country
- City or region

Use Ethiopia as the default country for illustrative content, without preventing future international events.

### Event Date
- Upcoming
- This week
- This month
- Custom date range

### Registration Status
- Registration Open
- Opening Soon

Do not show cancelled, unpublished, draft, or registration-closed events as available opportunities.

Include **Apply Filters** and **Clear All** actions where appropriate.

## 5. Results Area

Display:

- Results heading and illustrative result count.
- Sort control: Relevance, Soonest, Latest.
- Responsive event-card grid.

Each event card should contain:

- Event cover image or visual placeholder.
- Event title.
- Hosting organization name and verified indicator.
- Short description.
- Category.
- Event date and time in East Africa Time (EAT).
- Physical, online, or hybrid format.
- Location when applicable.
- Free or paid price in ETB.
- Registration status.
- **View Details** action.

Show a **Register** action only when registration is open and the event is eligible for registration.

Use realistic but clearly illustrative event examples from Ethiopian universities, training centers, NGOs, and other organizations. Do not use real organization logos or imply that sample events are actually published.

## 6. Pagination and Result Navigation

Provide a compact pagination component with:

- Previous
- Page numbers
- Next

On mobile, use a simpler pagination pattern or a Load More action if it fits the established design.

Ensure that the layout can accommodate many results without becoming visually crowded.

## 7. Required Interface States

Create an interactive previewer covering these six states:

1. **Default Results:** Multiple illustrative events displayed with search, filters, sorting, and pagination.
2. **Search Results:** Search term entered and matching illustrative events displayed.
3. **Filtered Results:** Multiple filters applied, with active filter indicators and a way to remove them.
4. **No Results:** Friendly empty state explaining that no events match the current search or filters. Include a Clear Filters action.
5. **Loading:** Skeleton event cards and loading indicators while results are retrieved.
6. **Load Error:** Clear error message and Retry action while preserving the user's search and filter selections.

## 8. Business and Data Rules

- Only published events from verified organizations are discoverable.
- Only events with an eligible registration state should appear as registration opportunities.
- Draft, unpublished, cancelled, and registration-closed events must not appear as open opportunities.
- Registration availability and capacity must come from actual event data, never illustrative assumptions.
- Participants must be authenticated to register.
- Participants register individually.
- Free events may use automatic confirmation or manual approval.
- Paid events require the established payment process and server-side verification.
- A registration action must lead into the event registration workflow, not falsely confirm registration.
- Never imply that a participant has registered or paid simply by opening an event.
- Display event dates and times in EAT.
- Sample events and result counts are prototype data only.

## 9. Visual and Interaction Requirements

- Reuse the approved EthioConnect light-mode design system.
- Preserve the exact Participant Portal shell and navigation patterns from PAR-001.
- Use approved Inter typography, colors, spacing, cards, buttons, status indicators, and Lucide-style icons.
- Maintain a strong visual hierarchy between search, filters, results, and event cards.
- Keep event cards consistent in height and content alignment where practical.
- Use responsive grids on desktop and tablet and a readable single-column layout on mobile.
- Keep filters easy to access without consuming excessive mobile screen space.
- Ensure keyboard accessibility, visible focus indicators, readable contrast, and touch-friendly controls.
- Avoid unnecessary decorative elements or new design patterns.

## 10. Prototype Behavior

Make the six preview states selectable through an interactive previewer.

Demonstrate:

- Search input behavior.
- Filter selection and removal.
- Sorting interaction.
- Pagination or Load More interaction.
- Event detail navigation affordances.
- Empty, loading, and error states.

All event data is illustrative. Do not connect to a real backend or claim that actual event availability has been checked.

## 11. Naming and Organization

Place the page in the existing EthioConnect Participant Portal group.

Reuse the PAR-001 dashboard shell and established shared components. Do not redesign the Public Website, Authentication group, or Participant Portal navigation.