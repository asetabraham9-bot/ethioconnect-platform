# Prompt: ORG-005: Create / Edit Event

Design **ORG-005: Create / Edit Event** for EthioConnect, reusing the established Organization Portal shell and design system from ORG-001 through ORG-004.

Generate three responsive frames:
- **@ORG-005: Create / Edit Event (Desktop)**
- **@ORG-005: Create / Edit Event (Tablet)**
- **@ORG-005: Create / Edit Event (Mobile)**

## 1. Page purpose

Allow authorized organization members to create, edit, save, preview, and publish events and programs.

Support:
- Training
- Workshop
- Conference
- Seminar
- Other

Support all event formats:
- Physical
- Online
- Hybrid

This design must cover the complete event-authoring experience, including event details, schedule, location, capacity, registration settings, pricing, custom registration questions, and publishing validation.

## 2. Shared Organization Portal shell

Reuse the Organization Portal shell:
- Organization identity and switcher.
- Role-filtered sidebar.
- Current member profile and organization role.
- Responsive desktop, tablet, and mobile navigation.
- Established EthioConnect design system.

Page heading:
- Create Event or Edit Event, depending on mode.
- Breadcrumb: Events / Create Event or Events / Event Title.
- Draft status indicator when editing a draft.
- Save Draft action.
- Preview action.
- Publish Event action when eligible.

Do not show Publish as an available action for an unverified organization.

## 3. Authoring layout

Use a guided multi-section form with a clear progress/navigation sidebar or section navigation.

Recommended sections:

1. Basic Information
2. Event Details
3. Schedule and Location
4. Capacity and Registration
5. Pricing and Payment
6. Registration Questions
7. Review and Publish

Users should be able to navigate between sections without losing entered information.

Show completion indicators and validation errors at section level.

Avoid making the form look like a rigid wizard that prevents users from returning to earlier sections.

## 4. Basic Information

Fields:
- Event Title (required)
- Event Type (required)
- Short Description
- Event Cover Image
- Additional Event Images (optional)

Description:
- Rich, readable text editor or structured multiline input.
- Character guidance.
- Clear required-field validation.

Image uploads:
- Preview uploaded images.
- Replace/remove controls.
- Upload progress and retry states.
- JPG, JPEG, PNG, WebP.
- Maximum 5 MB per image.
- No SVG.

Do not use fabricated event logos or official branding.

## 5. Event Details

Fields:
- Full Description (required)
- Objectives
- Agenda
- Target Audience / Eligibility
- Additional Information

Agenda should support multiple entries with:
- Session or activity title
- Description
- Start time
- End time

Agenda entries are informational schedule items. Attendance is still tracked once per event, not per session.

## 6. Schedule and Location

### Schedule

Fields:
- Event Start Date
- Event End Date
- Start Time
- End Time
- Registration Opening Date and Time
- Registration Closing Date and Time

Display event dates and times in **East Africa Time (EAT)**.

Validation should communicate:
- End date/time must follow start date/time.
- Registration opening must precede registration closing.
- Registration must close no later than the event start.
- Dates must be valid and clearly displayed.

### Location and format

For **Physical**:
- Venue Name
- Country
- City
- Street Address
- Optional location/map link

For **Online**:
- Online meeting/platform details
- Meeting URL or access instructions

For **Hybrid**:
- Physical venue information
- Online participation details

Clearly show that location fields change based on the selected format.

Do not invent venue addresses or meeting URLs.

## 7. Capacity and Registration

Fields:
- Registration Capacity: Limited or Unlimited

For Limited:
- Maximum Participants (required, positive integer)

For Unlimited:
- Explain that no fixed participant quota is configured.

Registration mode for free events:

**Automatic Approval**
- Valid registrations are confirmed automatically after platform checks, subject to availability.

**Manual Approval**
- Registrations are requests awaiting organization approval.
- Capacity is consumed only when a request is approved.

Do not show the free-event approval selector as an alternative for paid events.

Display concise explanatory text so organizations understand the capacity behavior.

## 8. Pricing and Payment

Fields:
- Event Price: Free or Paid

For Free:
- Display zero-cost registration information.
- Allow selection of Automatic Approval or Manual Approval.

For Paid:
- Event Price in ETB.
- Clearly show the ETB currency.
- Explain that payment is processed through Chapa.
- Display payment methods as provider-configured examples only, not guaranteed options.
- Do not allow organization members to manually mark payments as successful.

Show a note:
"Registration is confirmed only after the platform verifies the payment with the payment provider."

No refunds are supported in the initial product scope. Make this policy visible in the appropriate participant-facing terms/registration information preview, without presenting it as a configurable refund feature.

## 9. Registration Questions

Allow authorized event managers to configure additional participant registration questions.

Question types:
- Short Text
- Long Text
- Single Choice
- Multiple Choice
- Number

Each question supports:
- Question label
- Required / Optional
- Type-specific options where applicable
- Add, edit, remove, and reorder

Show a live participant-form preview.

Important:
- Standard participant identity information is handled by the platform.
- These are additional event-specific questions.
- Submitted registration answers preserve a snapshot of the question configuration at submission time.
- Later edits must not change historical registration answers.

## 10. Review and Publish

Create a final review section summarizing:
- Basic event information
- Event type and format
- Description
- Schedule
- Venue or online details
- Capacity
- Registration mode
- Pricing
- Registration questions
- Public event preview

Show missing information and validation errors with links back to the relevant sections.

Provide actions:
- Save Draft
- Preview Event
- Publish Event

Publishing requires:
- Organization verification status is Verified.
- Required event information is complete and valid.
- Registration settings are valid.
- All required sections pass validation.

For unverified organizations:
- Allow saving drafts.
- Allow editing and previewing drafts.
- Disable publishing.
- Display a verification banner linking to ORG-003.
- Clearly explain that verification is required before publication.

Saving a draft must never automatically publish the event or open registration.

## 11. Editing existing events

Support two primary editing modes:

**Draft editing**
- All applicable event fields can be edited.
- Draft can be saved, previewed, or published when eligible.

**Published event editing**
- Allow editing permitted event information.
- Make consequential changes clear, especially schedule, location, capacity, pricing, and registration settings.
- Show a confirmation step for changes that affect participants.
- Do not silently imply that historical registrations or payment records are rewritten.
- Preserve existing registration and payment history.

Do not invent unsupported rules for changing paid registration prices or reducing capacity below existing confirmed registrations. Present these as validation or review-required situations rather than silently accepting them.

## 12. Role-based permissions

- **Owner:** Full event authoring and management.
- **Administrator:** Full event authoring and management.
- **Event Manager:** Create, edit, save, and publish eligible events.
- **Finance Manager:** Read-only event information, no event authoring.
- **Participant Coordinator:** View event information and manage participant-related operations, no event authoring.

Enforce role permissions in the interface.

## 13. Interactive preview states

Create a previewer demonstrating:

1. New event with empty fields.
2. Completed event details with image previews.
3. Physical, Online, and Hybrid format switching.
4. Limited and Unlimited capacity.
5. Free event with Automatic Approval.
6. Free event with Manual Approval.
7. Paid event with ETB pricing.
8. Custom registration question creation and participant preview.
9. Validation errors and incomplete sections.
10. Saved draft.
11. Verified organization ready to publish.
12. Unverified organization with publishing restricted.
13. Existing published event in edit mode.
14. Save, preview, publish confirmation, and success/error feedback.

Demonstrate how changing event format, capacity, and pricing updates relevant form sections.

## 14. Responsive requirements

**Desktop**
- Reuse persistent organization sidebar.
- Use a two-column authoring layout where appropriate.
- Keep section navigation visible without crowding the form.
- Provide clear primary and secondary actions.

**Tablet**
- Adapt to a narrower form layout.
- Reduce columns and keep section navigation accessible.
- Preserve clear preview and validation feedback.

**Mobile**
- Single-column form.
- Compact section navigation or collapsible sections.
- Keep Save Draft and other primary actions accessible.
- Use mobile-friendly date/time controls and upload areas.
- Prevent horizontal overflow.
- Ensure dialogs and validation messages fit the viewport.

## 15. Design quality and constraints

- Match ORG-001 through ORG-004.
- Use consistent field labels, helper text, validation, and feedback.
- Provide loading, saving, upload, validation, success, and error states.
- Distinguish event status from registration status.
- Use EAT for event schedules and ETB for prices.
- Use realistic illustrative event content only.
- Never invent payment confirmations, venues, or actual event records.
- Do not generate React code or backend implementation.

The final design should feel like a professional event-authoring workspace: structured enough to prevent incomplete publication, flexible enough to support different event formats, and clear about the rules governing registration, capacity, and payment.