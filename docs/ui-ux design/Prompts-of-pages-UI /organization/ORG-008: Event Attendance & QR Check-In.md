# Prompt: ORG-008: Event Attendance & QR Check-In

Design **ORG-008: Event Attendance & QR Check-In** for EthioConnect, reusing the established Organization Portal shell and design system from ORG-001 through ORG-007.

Generate three responsive frames:
- **@ORG-008: Event Attendance & QR Check-In (Desktop)**
- **@ORG-008: Event Attendance & QR Check-In (Tablet)**
- **@ORG-008: Event Attendance & QR Check-In (Mobile)**

## 1. Page purpose

Create an event-level attendance workspace where authorized organization members can:
- Select an event.
- Scan a participant's QR ticket.
- Validate ticket and registration eligibility.
- Record attendance exactly once per confirmed registration.
- Search participants and inspect check-in status.
- Monitor attendance progress and review attendance records.

This is a single-event check-in system, not a session-by-session attendance tracker.

## 2. Shared Organization Portal shell

Reuse the exact Organization Portal shell:
- Organization identity and switcher.
- Role-filtered navigation.
- Current member profile photo, name, and role.
- Responsive desktop, tablet, and mobile navigation.
- Existing EthioConnect design system.

Page title: **Attendance & Check-In**

Description: "Validate participant tickets and manage event attendance."

Include an event selector. Require a selected event before enabling check-in.

Display selected event context:
- Event title.
- Event date and time in EAT.
- Venue or event format.
- Event status.

## 3. Attendance summary cards

Display four summary cards:
- Confirmed Participants
- Checked In
- Not Yet Checked In
- Attendance Rate

Use illustrative, internally consistent data.

Calculate attendance rate from checked-in participants divided by confirmed participants. Handle zero confirmed participants without displaying an invalid percentage.

Clearly distinguish registration confirmation from actual attendance.

## 4. QR check-in workspace

Create a prominent check-in panel.

Include:
- QR scanner preview area.
- Camera permission status.
- Start Scanner action.
- Stop Scanner action.
- Manual Ticket Lookup fallback.
- Scanner status and helpful instructions.

The camera preview may be illustrative. Do not claim to perform real camera scanning in Stitch.

Manual lookup may use:
- Ticket reference.
- Registration reference.

Do not allow arbitrary participant-name entry to bypass ticket validation.

## 5. Ticket validation and check-in outcomes

Design distinct feedback states:

**Valid Ticket**
- Display participant name.
- Event title.
- Registration reference.
- Ticket validity.
- Confirm Check-In action.

**Successful Check-In**
- Clear success indicator.
- Participant identity.
- Check-in confirmation.
- Check-in time in EAT.
- Updated attendance summary.

**Already Checked In**
- Warning state.
- Existing check-in time.
- Explain that duplicate check-in is prevented.

**Invalid Ticket**
- Clear error state.
- Explain that the ticket cannot be validated.

**Cancelled Registration**
- Reject check-in.
- Explain that the registration is cancelled.

**Unconfirmed Registration**
- Reject check-in.
- Explain that only confirmed registrations have valid attendance eligibility.

**Wrong Event**
- Reject the ticket for the currently selected event.
- Explain the event mismatch.

**Expired or Otherwise Ineligible Ticket**
- Show a clear rejection reason based on the available ticket state.

Important:
- A valid ticket belongs to one confirmed registration.
- A registration can be checked in only once.
- Duplicate check-in must be prevented by the platform.
- Do not provide a manual override that bypasses validation.
- The QR code is a ticket identifier, not proof that attendance has already been recorded.

## 6. Manual participant lookup

Provide a controlled fallback for situations where camera scanning is unavailable.

Allow staff to search by:
- Ticket reference.
- Registration reference.

After a match:
- Display the corresponding event and participant.
- Validate registration and ticket status.
- Show the same check-in eligibility feedback as QR scanning.

Manual lookup must use the same validation rules as QR scanning. It must not bypass duplicate or eligibility checks.

## 7. Attendance roster

Display a searchable roster for the selected event.

Filters:
- All Confirmed Participants
- Checked In
- Not Yet Checked In

Each roster entry should show:
- Participant name.
- Participant email.
- Registration reference.
- Ticket status.
- Attendance status.
- Check-in time, if checked in.

Use a responsive desktop table and participant cards on smaller screens.

Provide pagination or Load More.

Do not include pending, rejected, cancelled, or expired registrations as eligible attendance records.

## 8. Attendance reporting

Provide a compact attendance summary for the selected event:
- Confirmed participant count.
- Checked-in count.
- Not-yet-checked-in count.
- Attendance percentage.

Include a simple visual progress indicator.

Do not introduce session-level attendance, attendance scoring, or unsupported analytics.

Attendance reports must reflect recorded check-ins rather than inferred participation.

## 9. Role-based permissions

Respect the five organization roles:

- **Owner:** Full attendance oversight and authorized check-in operations.
- **Administrator:** Manage attendance and check-in operations.
- **Event Manager:** Manage event attendance and QR check-in.
- **Finance Manager:** Read-only attendance summary where relevant; no scanning or check-in actions.
- **Participant Coordinator:** Manage participant check-in and attendance operations.

For restricted roles:
- Hide scanner and check-in controls.
- Preserve permitted read-only attendance information.
- Explain restrictions clearly.

Include an interactive role previewer across all five roles.

## 10. Interactive preview states

Create an interactive previewer covering:

1. Event not selected.
2. Selected event with attendance summary.
3. Scanner idle and camera permission not granted.
4. Scanner active with illustrative QR preview.
5. Valid ticket awaiting confirmation.
6. Successful check-in.
7. Already checked-in duplicate ticket.
8. Invalid ticket.
9. Cancelled or unconfirmed registration.
10. Ticket belonging to another event.
11. Manual ticket lookup.
12. Attendance roster filtered to checked-in participants.
13. Attendance roster filtered to not-yet-checked-in participants.
14. Role-based access across all five organization roles.
15. Loading, camera error, and network error states.

Demonstrate:
- Event selection.
- Scanner start/stop.
- Ticket lookup.
- Ticket validation.
- Check-in confirmation.
- Duplicate rejection.
- Attendance summary updates.
- Roster filtering.

Use illustrative data only. The scanner preview must not imply that an actual camera or QR decoder is functioning inside the design prototype.

## 11. Responsive requirements

**Desktop**
- Persistent Organization Portal sidebar.
- Attendance summary cards across the top.
- Prominent scanner workspace.
- Attendance roster beside or below the scanner.
- Clear validation feedback.

**Tablet**
- Compact summary cards.
- Scanner and roster arranged in a readable stacked or two-column layout.
- Preserve prominent check-in feedback.

**Mobile**
- Single-column layout.
- Scanner area optimized for portrait orientation.
- Large Start Scanner and Stop Scanner controls.
- Manual lookup easily accessible.
- Validation feedback immediately visible.
- Participant roster displayed as cards.
- Confirmation actions touch-friendly.
- No horizontal overflow.

## 12. Design quality and constraints

- Match ORG-001 through ORG-007.
- Use clear success, warning, and error states with accessible labels.
- Keep registration, ticket, and attendance statuses distinct.
- Display timestamps in EAT.
- Avoid invented attendance records or operational metrics.
- Do not create a real camera integration in the design.
- Do not add manual check-in overrides.
- Do not introduce session-level attendance.
- Do not generate React code or backend implementation.

The final design should be a reliable event check-in workspace where staff can quickly validate tickets, record one attendance event per confirmed registration, and immediately understand successful, duplicate, and rejected check-in outcomes.