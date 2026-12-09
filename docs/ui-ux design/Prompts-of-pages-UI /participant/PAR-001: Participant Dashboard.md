# prompt: PAR-001: Participant Dashboard

Design the **PAR-001: Participant Dashboard** for EthioConnect.

Continue using the established EthioConnect Design System and visual language from the completed Public Website and Authentication groups. This is the main authenticated landing page for individual participants.

## 1. Page Purpose

Help participants quickly understand their activity on EthioConnect and access the most important actions:

- View their registration activity.
- Track upcoming events.
- Access confirmed event tickets.
- Discover events they may want to attend.
- Review recent notifications.

The dashboard must feel welcoming, organized, and useful without overwhelming the participant.

## 2. Responsive Frames

Create three responsive designs:

- PAR-001: Participant Dashboard (Desktop)
- PAR-001: Participant Dashboard (Tablet)
- PAR-001: Participant Dashboard (Mobile)

## 3. Participant Portal Layout

Use the established authenticated dashboard shell.

### Desktop Navigation

Create a persistent left sidebar containing:

- EthioConnect logo
- Overview (active)
- Discover Events
- My Registrations
- My Tickets
- Notifications
- Profile
- Settings

At the bottom, include a participant profile area with an avatar, participant name, and account menu.

### Tablet and Mobile Navigation

Adapt the sidebar into a compact or collapsible navigation pattern on tablet.

On mobile, use a space-efficient navigation pattern with an accessible menu or suitable bottom navigation. Keep the main content readable and easy to navigate.

Include a top header with:

- Page title or greeting
- Notification shortcut with unread indicator
- Participant avatar/account menu

## 4. Dashboard Content

### A. Welcome Section

Display:

**Heading:** Welcome back, [Participant Name]

**Supporting text:** Keep track of your learning opportunities and upcoming events.

Include a prominent **Explore Events** action linking to the event discovery page.

Use a realistic placeholder participant name in the prototype.

### B. Activity Summary

Display four compact summary cards:

1. Total Registrations
2. Upcoming Events
3. Confirmed Tickets
4. Pending Registrations

Use illustrative sample values and make clear that they represent prototype data. Do not imply that these are real platform-wide statistics.

### C. Upcoming Events

Create a section showing the participant's upcoming confirmed registrations.

Each event card should include:

- Event image or visual placeholder
- Event title
- Hosting organization
- Event date and time in East Africa Time (EAT)
- Physical, online, or hybrid format
- Registration status
- View Details action
- View Ticket action when a confirmed ticket exists

Include a clear **View All Registrations** link.

Provide an informative empty state for participants with no upcoming registrations, including an **Explore Events** action.

### D. Recent Activity

Display a compact list of recent participant activity, such as:

- Registration submitted
- Registration approved
- Payment confirmed
- Event registration cancelled

Include timestamps and meaningful status indicators.

Use illustrative activity data only. Do not imply that a payment or registration is genuinely completed.

### E. Recommended Events

Show a small selection of event cards that participants can discover.

Each card should include:

- Event title
- Organization
- Date
- Event format
- Free or paid price in ETB
- View Event action

Use illustrative event data. Clearly treat it as sample content rather than real event availability.

### F. Recent Notifications

Show a small notification preview with:

- Notification title
- Short message
- Timestamp
- Read/unread visual state

Include a **View All Notifications** link.

## 5. Required Dashboard States

Provide an interactive previewer with these six states:

1. **Populated Dashboard:** Example participant with registrations, upcoming events, tickets, notifications, and recent activity.
2. **New Participant:** No registrations or activity yet. Guide the participant toward discovering events.
3. **Pending Registrations:** Show registrations awaiting organization approval or payment verification without falsely showing confirmed tickets.
4. **No Upcoming Events:** Participant has registration history but no upcoming confirmed events.
5. **Loading:** Use skeleton cards and placeholder content while dashboard data loads.
6. **Load Error:** Show a clear error message and Retry action without losing the dashboard navigation.

## 6. Business and Data Rules

- This dashboard is for individual participant accounts only.
- Participants register for events individually.
- Only confirmed registrations receive QR tickets.
- Pending manual-approval registrations must not appear as confirmed tickets.
- Paid registrations are confirmed only after server-side payment verification.
- Cancelled registrations remain available in registration history.
- Participants may register again after cancellation if registration is open and capacity is available.
- Show only information belonging to the authenticated participant.
- Never expose organization-private information or another participant's data.
- Do not invent event availability, payment status, or registration status.
- Use East Africa Time (EAT) for displayed event dates and times.

## 7. Visual and Interaction Requirements

- Reuse the established EthioConnect light-mode design system.
- Use approved Inter typography, colors, spacing, cards, status treatments, buttons, and Lucide-style icons.
- Maintain a clear hierarchy between the welcome section, activity summary, upcoming events, and secondary information.
- Use realistic but clearly illustrative sample content.
- Keep cards consistent and avoid excessive decoration.
- Use responsive grids on desktop and tablet, and a clean single-column flow on mobile.
- Ensure readable contrast, keyboard accessibility, visible focus states, and touch-friendly controls.
- Do not introduce a new design system or unrelated navigation items.

## 8. Prototype Behavior

Make the six dashboard states selectable through an interactive previewer.

Demonstrate navigation affordances, event-card actions, notification links, empty states, loading, and retry behavior.

All content is illustrative. Do not connect to a real backend or imply that sample registrations, payments, tickets, or notifications are genuine.

## 9. Naming and Organization

Place this page in the existing EthioConnect Participant Portal group.

Reuse the established dashboard shell and shared components wherever possible. Do not redesign the public website or authentication pages.