# Prompt: PAR-004: My Tickets

Design **PAR-004: My Tickets** for EthioConnect, reusing the established Participant Portal shell from PAR-001 through PAR-003.

## 1. Page Purpose

Give participants a central place to access their confirmed event tickets, view QR codes, and understand their event attendance status.

This page displays tickets, not all registration records. Pending, rejected, and cancelled registrations must not receive active tickets.

## 2. Responsive Frames

Create:

- PAR-004: My Tickets (Desktop)
- PAR-004: My Tickets (Tablet)
- PAR-004: My Tickets (Mobile)

Preserve the existing portal shell:

- Desktop: persistent left sidebar.
- Tablet: collapsible top navigation.
- Mobile: established five-tab bottom navigation.
- Preserve the circular participant profile photo in the sidebar and header.
- Keep notifications and account menu consistent.
- My Tickets is accessible through the existing participant navigation. Do not add an unnecessary sixth mobile navigation tab.

## 3. Page Header

**Title:** My Tickets

**Supporting text:** Access your confirmed event tickets and get ready to attend.

Include a search field:

"Search tickets by event or organization..."

## 4. Ticket Filters

Provide clear tabs or filters:

- All Tickets
- Upcoming
- Past Events
- Attended

Allow sorting by:

- Upcoming first
- Most recent

Show the active filter clearly.

## 5. Ticket Summary

Display three compact summary cards:

1. Total Confirmed Tickets
2. Upcoming Events
3. Events Attended

Use clearly illustrative participant-level values.

Do not count pending or cancelled registrations as tickets.

## 6. Ticket Cards

Display tickets in a responsive card layout.

Each ticket card must include:

- Event cover image or thumbnail.
- Event title.
- Hosting organization and verified indicator.
- Event date and time in EAT.
- Event format: Physical, Online, or Hybrid.
- Venue or online attendance information when available and appropriate.
- Registration reference.
- Ticket status.
- **View Ticket** action.

Use distinct status treatments:

- Valid
- Attended
- Expired

Do not show a ticket as valid after its event attendance window has ended. Preserve it in ticket history.

## 7. Ticket Detail View

When a participant selects **View Ticket**, open a polished ticket detail page, drawer, or modal.

Include:

### Event Information
- Event title.
- Organization name.
- Event date and time in EAT.
- Event format.
- Venue or online access instructions, when applicable.

### Participant Information
- Participant's name.
- Registration reference.
- Ticket status.

### QR Ticket
- A prominent QR-code placeholder.
- A short instruction: "Present this QR code at event check-in."
- A clear warning not to share the ticket publicly.

The QR code must be represented as a prototype placeholder, not a working or scannable ticket.

Provide a **Download Ticket** or **Print Ticket** affordance as an illustrative prototype action. Do not claim a real file was generated.

## 8. Ticket States

Provide an interactive previewer covering these six states:

1. **Upcoming Valid Tickets:** Multiple confirmed tickets for future events.
2. **Ticket Detail:** One selected ticket with event information and a prominent QR placeholder.
3. **Attended:** Previously attended events with a clear checked-in status.
4. **Past / Expired:** Historical tickets that are no longer valid for entry.
5. **No Tickets:** Empty state explaining that tickets become available after registration confirmation, with an Explore Events action.
6. **Loading / Error:** Demonstrate skeleton cards and a recoverable error state with Retry.

## 9. Business and Security Rules

- Only confirmed registrations receive QR tickets.
- One QR ticket belongs to one confirmed registration.
- Pending approval and pending payment registrations must not appear as valid tickets.
- Cancelled and rejected registrations do not have active tickets.
- A ticket is associated with its participant and event.
- Attendance is recorded once for the whole event, not separately per session.
- Prevent duplicate check-in.
- Attended and expired tickets remain available as historical records.
- Never expose another participant's ticket or personal information.
- QR codes must be securely generated and validated by the backend in the real implementation.
- Never expose private ticket tokens or sensitive identifiers in the visible UI.
- Do not imply that a placeholder QR code is scannable or that a sample ticket is valid.

## 10. Visual and Responsive Requirements

- Reuse the approved EthioConnect light-mode design system.
- Preserve the existing Participant Portal shell and circular profile photo.
- Use approved typography, colors, spacing, cards, buttons, and status badges.
- Make QR codes prominent in the ticket detail view.
- Keep event information readable and ticket actions easy to locate.
- Desktop may use a multi-column card grid.
- Tablet should adapt card widths without crowding.
- Mobile should use a clean single-column layout with comfortable spacing.
- Ensure keyboard accessibility, visible focus states, readable contrast, and touch-friendly controls.
- Avoid unnecessary decorative elements or a new design system.

## 11. Prototype Behavior

Make the six ticket states selectable through an interactive previewer.

Demonstrate:

- Ticket search and filtering.
- Ticket detail opening and closing.
- QR placeholder presentation.
- Ticket status changes between valid, attended, and expired sample states.
- Download/print affordances.
- Empty, loading, and error states.

All ticket data is illustrative. Do not generate real QR tickets, connect to a backend, or claim actual event attendance.

## 12. Naming and Organization

Place this page in the existing EthioConnect Participant Portal group.

Reuse shared components from PAR-001 through PAR-003. Preserve the existing portal shell, navigation, and circular participant profile photo.