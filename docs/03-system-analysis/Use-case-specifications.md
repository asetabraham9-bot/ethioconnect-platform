# Use Case Specifications

**Project:** EthioConnect  
**Document ID:** EC-USPEC-001  
**Version:** 0.1  
**Status:** Initial Draft  
**Location:** `docs/03-system-analysis/use-case-specifications.md`

---

## 1. Purpose

This document describes how users and external systems interact with EthioConnect to achieve specific goals.

It expands the use cases identified in `use-case-diagram.md` into structured specifications, including:

- Primary and supporting actors
- Preconditions and postconditions
- Main success flows
- Alternative and exception flows
- Related business rules and requirements

These specifications guide subsequent activity diagrams, process flows, database design, API design, and implementation.

## 2. Use Case Specification Template

Each detailed use case follows this structure:

| Field | Description |
|---|---|
| Use Case ID | Unique identifier |
| Use Case Name | Name of the interaction |
| Primary Actor | User or system initiating the interaction |
| Supporting Actors | Other users or external systems involved |
| Goal | Expected outcome |
| Trigger | Event that starts the use case |
| Preconditions | Conditions required before execution |
| Postconditions | System state after execution |
| Main Success Flow | Normal sequence of interactions |
| Alternative Flows | Valid variations of the normal flow |
| Exception Flows | Errors or unsuccessful outcomes |
| Related Rules | Applicable business rules and requirements |

---

## 3. Visitor and Participant Use Cases

### UC-001: Browse Events and Training Programs

**Primary Actor:** Visitor, Participant  
**Supporting Actors:** EthioConnect System

**Goal:** Discover publicly available events and training programs.

**Trigger:** User opens the public events page.

**Preconditions:**
- The platform is accessible.
- Publicly visible events exist.

**Postconditions:**
- The user can view available public events.
- No registration or account is required to browse.

**Main Success Flow:**
1. User opens the events page.
2. System retrieves published events available for public viewing.
3. System displays event summaries.
4. User browses the available events.
5. User selects an event to view its details.

**Alternative Flows:**
- A1: No events are available. The system displays an appropriate empty-state message.
- A2: User applies search or filter criteria. The system displays matching events.

**Exception Flows:**
- E1: Event retrieval fails. The system displays an error message and provides a retry option.

**Related Rules:** Public browsing does not require authentication. Unpublished events are not publicly visible.

### UC-002: Search and Filter Events

**Primary Actor:** Visitor, Participant  
**Supporting Actors:** EthioConnect System

**Goal:** Find relevant events using search terms and filters.

**Trigger:** User enters a search term or selects filter criteria.

**Preconditions:**
- The public event discovery page is accessible.

**Postconditions:**
- Matching events are displayed, or an empty result is shown.

**Main Success Flow:**
1. User opens the event discovery page.
2. User enters a keyword or selects available filters.
3. System validates the search criteria.
4. System retrieves matching public events.
5. System displays the results.

**Alternative Flows:**
- A1: User combines multiple filters.
- A2: User removes filters or clears the search.
- A3: No matching events exist. The system displays an empty-state message.

**Exception Flows:**
- E1: Search service or database operation fails. The system informs the user.

**Related Rules:** Available filters may include event type, location, date, organization, format, and price.

### UC-003: View Event Details

**Primary Actor:** Visitor, Participant  
**Supporting Actors:** EthioConnect System

**Goal:** View complete information about a published event.

**Trigger:** User selects an event from the discovery page.

**Preconditions:**
- The event exists.
- The event is publicly accessible.

**Postconditions:**
- Event information is displayed.
- The user can decide whether to register.

**Main Success Flow:**
1. User selects an event.
2. System retrieves the event details.
3. System displays its description, objectives, schedule, format, location, organization, price, capacity status, and registration information.
4. User reviews the information.
5. User chooses whether to proceed with registration.

**Alternative Flows:**
- A1: Registration has not opened. The system displays the opening information.
- A2: Registration is closed or capacity is full. The system indicates that registration is unavailable.
- A3: The event has been cancelled. The system displays its cancellation status.

**Exception Flows:**
- E1: The event does not exist or is no longer publicly available. The system displays an appropriate message.

---

### UC-004: Create Participant Account

**Primary Actor:** Visitor  
**Supporting Actors:** EthioConnect System

**Goal:** Create an individual participant account.

**Trigger:** Visitor selects the participant registration option.

**Preconditions:**
- Visitor is not already authenticated.
- Registration is available.

**Postconditions:**
- A participant account is created successfully, or the visitor receives an explanation of why registration failed.

**Main Success Flow:**
1. Visitor opens the participant registration page.
2. System displays the registration form.
3. Visitor provides the required information.
4. Visitor submits the form.
5. System validates the submitted information.
6. System checks for an existing account using the supplied email.
7. System securely processes the password.
8. System creates the participant account.
9. System establishes the appropriate authenticated session or directs the participant to sign in.

**Alternative Flows:**
- A1: Visitor uses Google or GitHub authentication. The system follows UC-005.
- A2: Visitor submits an email already associated with an account. The system asks the visitor to sign in or use the appropriate account recovery process.

**Exception Flows:**
- E1: Required information is missing or invalid. The system displays field-specific validation errors.
- E2: Password does not satisfy security requirements. The system requests a valid password.
- E3: Account creation fails. The system does not create a partially completed account.

**Related Rules:** Participant accounts are individual. Participants cannot register multiple people through one account.

**Open Decision:** Final participant profile fields and the exact account activation policy must be confirmed in the authentication design.

### UC-005: Authenticate User

**Primary Actor:** Visitor  
**Supporting Actors:** EthioConnect System, Google OAuth, GitHub OAuth

**Goal:** Authenticate an existing user securely.

**Trigger:** User selects a login option.

**Preconditions:**
- User has an existing account or chooses an enabled social login provider.

**Postconditions:**
- User is authenticated and receives access according to their account and assigned permissions, or authentication is rejected.

**Main Success Flow:**
1. User opens the login page.
2. User chooses email/password, Google, or GitHub authentication.
3. System processes the selected authentication method.
4. For email/password, the system validates credentials.
5. For OAuth, the system redirects the user to the selected provider.
6. Provider authenticates the user and returns the authorization response.
7. System validates the OAuth response.
8. System identifies the corresponding account or performs the approved account-linking process.
9. System establishes a secure authenticated session.
10. System directs the user to the appropriate application area.

**Alternative Flows:**
- A1: User selects Google authentication.
- A2: User selects GitHub authentication.
- A3: User has an existing account linked to the selected provider. The system authenticates the existing account.
- A4: A valid provider identity is new. The system follows the approved account creation and linking rules.

**Exception Flows:**
- E1: Invalid email/password. Authentication is rejected.
- E2: User cancels OAuth authorization. The system returns the user to the login page.
- E3: OAuth provider is unavailable. The system displays an appropriate error.
- E4: Provider email conflicts with an existing account. The system does not automatically merge accounts without the required secure linking process.

**Related Rules:** One user account may support multiple linked authentication methods. Email verification is designed for future activation when a verified sending domain is available.

### UC-006: Manage Participant Profile

**Primary Actor:** Participant  
**Supporting Actors:** EthioConnect System

**Goal:** View and update personal profile information.

**Trigger:** Participant opens the profile page.

**Preconditions:**
- Participant is authenticated.

**Postconditions:**
- Valid profile changes are saved.

**Main Success Flow:**
1. Participant opens the profile page.
2. System retrieves the participant's profile.
3. System displays the current information.
4. Participant updates editable fields.
5. Participant submits the changes.
6. System validates the submitted information.
7. System saves the changes.
8. System confirms successful updating.

**Alternative Flows:**
- A1: Participant makes no changes and leaves the page.
- A2: Participant updates only selected fields.

**Exception Flows:**
- E1: Invalid profile information is submitted. The system displays validation errors.
- E2: The update fails. Existing profile information remains unchanged.

---

## 4. Event Registration and Payment Use Cases

### UC-007: Register for an Event

**Primary Actor:** Participant  
**Supporting Actors:** EthioConnect System, Organization

**Goal:** Submit an individual registration for an available event.

**Trigger:** Participant selects the registration option on an event page.

**Preconditions:**
- Participant is authenticated.
- Event is published and available for registration.
- Registration period is open.
- Event capacity rules permit a new registration.

**Postconditions:**
- A registration record is created.
- Its status reflects the applicable registration and payment workflow.
- Confirmed registrations are counted toward event capacity.

**Main Success Flow:**
1. Participant opens an event.
2. Participant selects Register.
3. System checks event availability and registration eligibility.
4. System checks registration capacity.
5. System checks whether the participant already has an applicable registration.
6. System displays the event registration form.
7. Participant answers required event-specific questions.
8. Participant submits the registration.
9. System validates the submitted answers.
10. System determines whether the event is free or paid.
11. For a free event, the system follows the configured free-registration approval workflow.
12. For a paid event, the system continues with UC-008.
13. System displays the resulting registration status.

**Alternative Flows:**
- A1: Event has custom registration questions. The participant completes the additional fields.
- A2: Event is free. The system follows the approved free-registration workflow.
- A3: Event capacity is full. Registration is rejected.
- A4: Participant already has an applicable registration. The system prevents an unintended duplicate.

**Exception Flows:**
- E1: Registration period has closed. The system rejects the registration.
- E2: Participant does not meet event eligibility requirements. The system explains the restriction.
- E3: Event becomes unavailable during submission. The system rejects the registration.
- E4: Concurrent registrations consume the remaining capacity. The system rechecks capacity and rejects excess registrations.

**Related Rules:** Participants register individually. Organizations may define custom registration questions. Capacity must never be exceeded.

**Open Decision:** The exact approval workflow for free events remains TBD.

### UC-008: Process Paid Event Registration

**Primary Actor:** Participant  
**Supporting Actors:** EthioConnect System, Chapa Payment Gateway

**Goal:** Complete payment and obtain a confirmed paid-event registration.

**Trigger:** Participant submits a valid registration for a paid event.

**Preconditions:**
- Participant is authenticated.
- Event registration is open.
- Event is paid.
- Registration eligibility and capacity checks have passed.

**Postconditions:**
- Successful payment is verified by the backend.
- Registration becomes confirmed only after successful payment verification.
- Failed or unverified payments do not count as confirmed registrations.

**Main Success Flow:**
1. Participant submits the event registration.
2. System validates registration information.
3. System checks event availability and capacity.
4. System creates the appropriate pending registration/payment record.
5. System initiates a payment request through Chapa.
6. Chapa returns the checkout information.
7. System provides the checkout destination to the participant.
8. Participant completes the payment through Chapa.
9. Chapa sends the payment result through its supported notification mechanism.
10. Backend validates the payment notification and verifies the transaction with Chapa as required.
11. Backend checks the transaction reference, expected amount, currency, and payment status.
12. System processes the verified result safely and idempotently.
13. If payment is successful, the system confirms the registration.
14. System updates the event's confirmed registration count.
15. System creates a participant notification.
16. Participant receives the registration confirmation in the application.

**Alternative Flows:**
- A1: Participant returns from checkout before payment is completed. The registration remains unconfirmed.
- A2: Participant payment fails. The system records the failure and displays the payment status.
- A3: Participant retries payment while the event remains open and the registration is still eligible.
- A4: Chapa sends a duplicate notification. The system processes it idempotently without duplicate confirmation.
- A5: Participant closes the checkout page. The system does not assume payment success.

**Exception Flows:**
- E1: Payment notification has invalid authentication or signature. The system rejects it.
- E2: Payment amount or currency does not match the expected transaction. The system does not confirm registration.
- E3: Payment cannot be verified. The registration remains unconfirmed.
- E4: Chapa is temporarily unavailable. The system preserves the transaction state and allows an appropriate retry or reconciliation process.
- E5: Two or more payments compete for remaining event capacity. The system must enforce the capacity policy and prevent overbooking.

**Related Rules:**
- Redirect alone is not proof of payment.
- Payment verification is performed server-side.
- Payment processing must be idempotent.
- Initial currency is ETB.
- Refunds for cancelled events are excluded from the initial scope.

**Open Decisions:**
- How long pending payments reserve event capacity.
- When and how expired pending registrations release capacity.
- Exact payment retry limits and behavior.
- The reconciliation procedure for delayed or ambiguous payment results.

### UC-009: View Registration History

**Primary Actor:** Participant  
**Supporting Actors:** EthioConnect System

**Goal:** View previous and current event registrations.

**Trigger:** Participant opens the registration history page.

**Preconditions:**
- Participant is authenticated.

**Postconditions:**
- The participant sees only their own registration records.

**Main Success Flow:**
1. Participant opens registration history.
2. System retrieves the participant's registrations.
3. System displays event information and registration statuses.
4. Participant selects a registration.
5. System displays its relevant details.

**Alternative Flows:**
- A1: Participant has no registrations. The system displays an empty-state message.
- A2: Participant filters registrations by status or date.

**Exception Flows:**
- E1: Registration history cannot be retrieved. The system displays an error.

### UC-010: Request Event Registration Cancellation

**Primary Actor:** Participant  
**Supporting Actors:** EthioConnect System, Organization

**Goal:** Request cancellation of an existing registration.

**Trigger:** Participant selects the cancellation option.

**Preconditions:**
- Participant is authenticated.
- Participant owns the registration.
- Registration exists.

**Postconditions:**
- The cancellation request or resulting cancellation status is recorded according to the approved cancellation policy.

**Main Success Flow:**
1. Participant opens registration history.
2. Participant selects a registration.
3. Participant selects the cancellation option.
4. System checks the registration and applicable cancellation rules.
5. System records the cancellation request or processes it according to the configured policy.
6. System displays the resulting status.
7. Relevant organization users receive a notification when applicable.

**Alternative Flows:**
- A1: Cancellation is automatically permitted under the configured policy.
- A2: Organization review is required. The request is forwarded for review.

**Exception Flows:**
- E1: Registration is not eligible for cancellation. The system explains why.
- E2: Registration does not belong to the authenticated participant. Access is denied.

**Open Decisions:** Cancellation deadlines, automatic versus organization-approved cancellation, capacity release, and handling of already paid registrations require confirmation. Refunds are excluded from the initial scope.

---

## 5. Organization Management Use Cases

### UC-015: Register Organization Account

**Primary Actor:** Organization Representative  
**Supporting Actors:** EthioConnect System

**Goal:** Create an organization account and begin the organization onboarding process.

**Trigger:** Representative selects organization registration.

**Preconditions:**
- Representative is not authenticated, or has an eligible authenticated account.
- Organization registration is available.

**Postconditions:**
- An organization account and its initial ownership relationship are created.
- Organization verification remains pending until the required process is completed.

**Main Success Flow:**
1. Representative opens organization registration.
2. System displays the registration form.
3. Representative enters organization and account information.
4. Representative selects an organization category.
5. Representative submits the form.
6. System validates the information.
7. System checks for relevant duplicate records.
8. System creates the organization account and owner relationship.
9. System provides access to the organization dashboard.
10. System displays the verification requirements for the selected category.

**Alternative Flows:**
- A1: Representative already has an authenticated personal account and creates an organization using that account, if supported by the approved account model.

**Exception Flows:**
- E1: Required information is invalid or missing. The system displays validation errors.
- E2: A conflicting organization record is detected. The system requests appropriate resolution.
- E3: Organization creation fails. No incomplete organization account is activated.

**Related Rules:** Organization categories include universities, government institutions, NGOs, private companies, training centers, community organizations, professional associations, and other eligible legally established organizations.

### UC-016: Manage Organization Profile

**Primary Actor:** Organization Owner, Authorized Organization Staff  
**Supporting Actors:** EthioConnect System, Cloudinary

**Goal:** Maintain organization information and supporting media.

**Trigger:** Authorized organization user opens organization settings.

**Preconditions:**
- User is authenticated.
- User belongs to the organization.
- User has the required permission.

**Postconditions:**
- Valid profile changes are saved.

**Main Success Flow:**
1. User opens organization settings.
2. System retrieves organization information.
3. User updates permitted profile fields.
4. User optionally uploads or replaces the organization logo or other permitted media.
5. System validates the information and upload authorization.
6. System processes the upload through the approved storage integration.
7. System saves profile information and media metadata.
8. System confirms the update.

**Alternative Flows:**
- A1: User updates profile information without uploading media.
- A2: User uploads a replacement logo.
- A3: User saves changes without changing the verification application.

**Exception Flows:**
- E1: User lacks the required permission. The system denies the operation.
- E2: Uploaded file violates size, format, or security requirements. The system rejects it.
- E3: Storage provider is unavailable. The system reports the upload failure without falsely reporting success.

### UC-017: Submit Organization Verification Application

**Primary Actor:** Organization Owner or Authorized Representative  
**Supporting Actors:** EthioConnect System, Platform Administrator, Cloudinary

**Goal:** Submit an organization for platform verification.

**Trigger:** Organization representative selects Submit for Verification.

**Preconditions:**
- Organization account exists.
- Required profile information is available.
- Required evidence for the selected organization category is provided.

**Postconditions:**
- Verification application is submitted.
- Application status becomes pending review.
- The organization can view its application status.

**Main Success Flow:**
1. Organization representative opens verification settings.
2. System displays the verification requirements for the organization's category.
3. Representative provides the requested information.
4. Representative uploads the required supporting documents.
5. System validates the submitted information and files.
6. Representative submits the application.
7. System stores the application and its supporting document references.
8. System marks the application as pending review.
9. System makes the application available to authorized administrators.
10. System confirms successful submission.

**Alternative Flows:**
- A1: Representative saves an incomplete application as a draft, if draft saving is enabled.
- A2: Representative updates an application that has been returned for correction and resubmits it under UC-019.

**Exception Flows:**
- E1: Required information or evidence is missing. The system identifies the missing items.
- E2: Invalid or unsafe file is uploaded. The system rejects it.
- E3: Application is already under review. The system prevents an unintended duplicate submission.

**Related Rules:** Verification requirements depend on organization category. Submission does not automatically grant verified status.

### UC-018: View Organization Verification Status

**Primary Actor:** Organization Owner, Authorized Organization Staff  
**Supporting Actors:** EthioConnect System

**Goal:** View the current verification application status and administrator feedback.

**Trigger:** Organization user opens verification status.

**Preconditions:**
- User is authenticated and authorized.
- Organization exists.

**Postconditions:**
- Current status and available feedback are displayed.

**Main Success Flow:**
1. User opens the verification page.
2. System retrieves the organization's application.
3. System displays the current status.
4. System displays administrator feedback or correction instructions, where available.
5. User reviews the information.

**Alternative Flows:**
- A1: No application has been submitted. The system displays the requirements and submission option.
- A2: Application is pending. The system displays the pending status.
- A3: Application is approved. The system displays verified status.
- A4: Application is rejected. The system displays the rejection reason and any permitted next steps.
- A5: Application is returned for correction. The system displays the required corrections.

### UC-019: Correct and Resubmit Verification Application

**Primary Actor:** Organization Owner or Authorized Representative  
**Supporting Actors:** EthioConnect System, Platform Administrator

**Goal:** Correct an existing verification application and submit it again.

**Trigger:** Administrator returns an application for correction.

**Preconditions:**
- An existing application has been returned for correction.
- Organization user is authorized to edit it.

**Postconditions:**
- Corrected application is resubmitted.
- The same application record is retained.
- Application history remains available.

**Main Success Flow:**
1. Organization user receives or views a correction notification.
2. User opens the existing application.
3. System displays administrator feedback.
4. User reviews the requested corrections.
5. User updates the relevant information or supporting documents.
6. User submits the corrected application.
7. System validates the updated information.
8. System saves a new application revision or history entry.
9. System changes the application status to pending review.
10. System makes the updated application available to administrators.
11. System confirms resubmission.

**Alternative Flows:**
- A1: User saves corrections without resubmitting, if draft editing is supported.

**Exception Flows:**
- E1: User attempts to create a replacement application instead of editing the existing one. The system directs the user to the existing application.
- E2: Required corrections remain incomplete. The system prevents resubmission and identifies the missing information.
- E3: User is not authorized to edit the application. The system denies access.

**Related Rules:** Ordinary verification corrections must use the existing application. Application revision and correction history must be retained.

---

## 6. Organization Event Management Use Cases

### UC-022: Create and Manage Event Draft

**Primary Actor:** Organization Owner, Authorized Organization Staff  
**Supporting Actors:** EthioConnect System, Cloudinary

**Goal:** Create and manage an unpublished event draft.

**Trigger:** Authorized organization user selects Create Event.

**Preconditions:**
- User is authenticated.
- User belongs to the organization.
- User has event management permission.

**Postconditions:**
- Event draft is saved.
- Draft is not publicly visible.

**Main Success Flow:**
1. User opens the organization dashboard.
2. User selects Create Event.
3. System displays the event creation form.
4. User enters event information.
5. User selects event type and format.
6. User configures event dates, registration period, capacity, price, and other relevant details.
7. User optionally uploads event images.
8. User saves the draft.
9. System validates the supplied information.
10. System saves the event as a draft.
11. System confirms successful saving.

**Alternative Flows:**
- A1: User edits an existing draft.
- A2: User saves a partially completed draft if required draft fields are satisfied.
- A3: User deletes an unpublished draft, subject to authorization.

**Exception Flows:**
- E1: Invalid event dates or inconsistent registration periods. The system displays validation errors.
- E2: User lacks permission. The system denies the operation.
- E3: File upload fails. The system reports the failure and preserves other valid draft information where possible.

**Related Rules:** Unverified organizations may create, edit, save, and delete unpublished drafts. They cannot publish events.

### UC-023: Publish Event

**Primary Actor:** Organization Owner, Authorized Organization Staff  
**Supporting Actors:** EthioConnect System

**Goal:** Make an eligible organization event publicly available.

**Trigger:** Authorized user selects Publish.

**Preconditions:**
- Event draft exists.
- User has permission to publish.
- Organization is verified and active.
- Required event information is valid.
- Event satisfies publication rules.

**Postconditions:**
- Event becomes publicly visible.
- Its lifecycle status is updated appropriately.

**Main Success Flow:**
1. User opens an event draft.
2. User selects Publish.
3. System verifies organization status.
4. System verifies user authorization.
5. System validates required event information.
6. System checks event dates, registration settings, and capacity configuration.
7. System updates the event publication status.
8. System makes the event publicly accessible.
9. System confirms publication.

**Alternative Flows:**
- A1: User saves changes without publishing. Event remains a draft.

**Exception Flows:**
- E1: Organization is unverified. Publication is rejected.
- E2: Organization is suspended. Publication is rejected.
- E3: User lacks publishing permission. Publication is rejected.
- E4: Required event information is invalid. System identifies the fields requiring correction.

**Related Rules:** Only approved and active organizations can publish events.

### UC-024: Configure Event Registration

**Primary Actor:** Organization Owner, Authorized Organization Staff  
**Supporting Actors:** EthioConnect System

**Goal:** Configure how participants register for an event.

**Trigger:** Authorized user opens event registration settings.

**Preconditions:**
- Event exists.
- User has event management permission.

**Postconditions:**
- Valid registration settings are saved.

**Main Success Flow:**
1. User opens event registration settings.
2. System displays current configuration.
3. User sets registration opening and closing dates.
4. User configures participant capacity.
5. User selects free or paid registration.
6. For paid registration, user sets the event price.
7. User configures available eligibility conditions.
8. User adds custom registration questions where needed.
9. User saves the configuration.
10. System validates the settings.
11. System saves the configuration.
12. System confirms the update.

**Alternative Flows:**
- A1: User changes registration dates.
- A2: User updates the capacity limit, subject to existing registration constraints.
- A3: User adds, edits, or removes custom questions where permitted.

**Exception Flows:**
- E1: Registration dates are inconsistent with event dates. The system rejects the configuration.
- E2: Capacity is set below the number of registrations already counted under the applicable capacity policy. The system applies the approved capacity-change policy.
- E3: Paid registration is configured without a valid price. The system rejects the configuration.

**Open Decisions:** Rules for changing capacity after registrations exist, and exact free-event approval behavior, remain TBD.

### UC-025: Manage Event Participants

**Primary Actor:** Organization Owner, Authorized Organization Staff  
**Supporting Actors:** EthioConnect System

**Goal:** View and manage participants registered for an organization's event.

**Trigger:** Authorized user opens the event participant management page.

**Preconditions:**
- User has the required event management permission.
- Event belongs to the user's organization.

**Postconditions:**
- Authorized participant information is displayed or updated according to permitted actions.

**Main Success Flow:**
1. User opens the organization dashboard.
2. User selects an event.
3. User opens participant management.
4. System retrieves the event's registration records.
5. System displays participant information and registration statuses.
6. User reviews or filters the records.
7. User performs an available authorized action.
8. System validates and saves permitted changes.

**Alternative Flows:**
- A1: User filters participants by registration or payment status.
- A2: User views an individual registration.
- A3: User sends an announcement to registered participants through UC-046.

**Exception Flows:**
- E1: User attempts to access an event belonging to another organization. Access is denied.
- E2: User lacks the required permission. The operation is rejected.

**Open Decision:** Detailed attendance recording methods and participant-management permissions remain TBD.

### UC-026: Close Event Registration

**Primary Actor:** Organization Owner, Authorized Organization Staff  
**Supporting Actors:** EthioConnect System

**Goal:** Close registration manually or automatically when registration conditions require it.

**Trigger:** Authorized organization user closes registration, the registration deadline passes, or the event capacity is reached.

**Preconditions:**
- Event registration exists.
- Event has registration settings.

**Postconditions:**
- Registration status becomes closed when the applicable closure condition is met.
- New registrations are rejected.

**Main Success Flow:**
1. System detects a valid closure condition or receives an authorized manual closure request.
2. System validates the closure condition.
3. System updates the registration status to closed.
4. System prevents new registrations.
5. System informs relevant users where notification rules apply.

**Alternative Flows:**
- A1: Organization manually closes registration before the deadline.
- A2: Registration closes automatically when the capacity limit is reached.
- A3: Registration closes automatically when the closing date passes.

**Exception Flows:**
- E1: Unauthorized user attempts manual closure. The system rejects the action.
- E2: Closure operation fails. The system reports the failure and maintains a consistent registration state.

---

## 7. Platform Administration Use Cases

### UC-032: Review Organization Verification Application

**Primary Actor:** Authorized Platform Administrator  
**Supporting Actors:** EthioConnect System, Organization Representative

**Goal:** Examine an organization's verification application and supporting evidence.

**Trigger:** Administrator opens the verification review queue.

**Preconditions:**
- Administrator is authenticated and authorized.
- A submitted verification application exists.

**Postconditions:**
- Application is reviewed and an administrative decision is recorded, or it remains pending.

**Main Success Flow:**
1. Administrator opens the verification queue.
2. System displays applications awaiting review.
3. Administrator selects an application.
4. System displays organization information and submitted evidence.
5. Administrator reviews the category-specific requirements.
6. Administrator evaluates the application.
7. Administrator selects an available decision:
   - Approve.
   - Reject.
   - Return for correction.
8. System processes the selected decision through the corresponding use case.

**Alternative Flows:**
- A1: Administrator saves the review without making a final decision, if supported.
- A2: Administrator requests additional information using the correction workflow.

**Exception Flows:**
- E1: Application evidence is unavailable. The system reports the issue.
- E2: Administrator lacks verification permission. Access is denied.

### UC-033: Approve Organization Verification

**Primary Actor:** Authorized Platform Administrator  
**Supporting Actors:** EthioConnect System, Organization Representative

**Goal:** Approve a valid organization verification application.

**Trigger:** Administrator selects Approve.

**Preconditions:**
- Application exists and is under review.
- Administrator has verification approval permission.
- Evidence satisfies the applicable verification requirements.

**Postconditions:**
- Organization verification status becomes approved.
- Organization becomes eligible to publish events, provided it is not suspended and satisfies other publication rules.

**Main Success Flow:**
1. Administrator reviews the application.
2. Administrator selects Approve.
3. System validates the administrator's permission.
4. System validates that the application is eligible for approval.
5. System records the decision and its relevant details.
6. System updates organization verification status to approved.
7. System updates application status.
8. System notifies the organization.
9. System displays the successful result.

**Exception Flows:**
- E1: Administrator lacks permission. Approval is rejected.
- E2: Application is not eligible for approval. The system prevents the decision.
- E3: Update fails. The system preserves a consistent application and organization status.

### UC-034: Reject Organization Verification

**Primary Actor:** Authorized Platform Administrator  
**Supporting Actors:** EthioConnect System, Organization Representative

**Goal:** Reject an organization verification application that does not meet applicable requirements.

**Trigger:** Administrator selects Reject.

**Preconditions:**
- Application is available for review.
- Administrator has rejection permission.

**Postconditions:**
- Application status becomes rejected.
- Organization receives the rejection reason.
- Organization does not receive verified publishing privileges.

**Main Success Flow:**
1. Administrator opens the application.
2. Administrator reviews the evidence.
3. Administrator selects Reject.
4. System requests a rejection reason.
5. Administrator provides the reason.
6. System validates the reason and administrator permission.
7. System records the decision.
8. System updates the application status.
9. System notifies the organization.
10. System displays confirmation.

**Exception Flows:**
- E1: Rejection reason is missing. The system prevents submission.
- E2: Administrator lacks permission. The operation is rejected.

### UC-035: Return Verification Application for Correction

**Primary Actor:** Authorized Platform Administrator  
**Supporting Actors:** EthioConnect System, Organization Representative

**Goal:** Request corrections to an existing verification application.

**Trigger:** Administrator selects Return for Correction.

**Preconditions:**
- Application is available for review.
- Administrator has the required permission.

**Postconditions:**
- Application status becomes correction required.
- Organization receives clear correction instructions.
- Existing application and its history are retained.

**Main Success Flow:**
1. Administrator opens the application.
2. Administrator identifies missing or incorrect information.
3. Administrator selects Return for Correction.
4. System requests correction details.
5. Administrator enters clear instructions.
6. System validates the administrator's permission and correction details.
7. System updates application status.
8. System records the correction request in application history.
9. System notifies the organization.
10. Organization can edit and resubmit the same application through UC-019.

**Exception Flows:**
- E1: Correction instructions are missing. The system rejects the action.
- E2: Application is no longer eligible for correction. The system prevents the operation.

### UC-036: Suspend or Reactivate Organization

**Primary Actor:** Authorized Platform Administrator  
**Supporting Actors:** EthioConnect System, Organization

**Goal:** Suspend or reactivate an organization based on an administrative decision.

**Trigger:** Administrator selects Suspend or Reactivate.

**Preconditions:**
- Organization exists.
- Administrator has the required permission.

**Postconditions:**
- Organization status is updated.
- Its publishing and registration capabilities reflect the new status.

**Main Success Flow:**
1. Administrator opens organization management.
2. Administrator selects an organization.
3. Administrator reviews its current status.
4. Administrator selects Suspend or Reactivate.
5. System validates the administrator's permission.
6. For suspension, system requests a reason.
7. Administrator provides the required information.
8. System updates the organization status.
9. System applies the appropriate restrictions.
10. System notifies the organization.

**Alternative Flows:**
- A1: Administrator reactivates a suspended organization after reviewing the relevant conditions.

**Exception Flows:**
- E1: Administrator lacks permission. The system rejects the operation.
- E2: Organization does not exist. The system reports the issue.

**Related Rules:** Suspended organizations cannot publish events or accept new registrations. Existing registrations remain accessible for administrative handling.

### UC-037: Manage User Accounts

**Primary Actor:** Authorized Platform Administrator  
**Supporting Actors:** EthioConnect System, Participant, Organization User

**Goal:** View and manage platform user accounts.

**Trigger:** Administrator opens user management.

**Preconditions:**
- Administrator is authenticated and authorized.

**Postconditions:**
- Authorized account information is displayed or an account status change is applied.

**Main Success Flow:**
1. Administrator opens user management.
2. System displays available user records.
3. Administrator searches for or selects a user.
4. System displays relevant account information.
5. Administrator chooses an available action.
6. System validates permissions.
7. System applies the permitted action.
8. System confirms the result.

**Alternative Flows:**
- A1: Administrator views an account without changing it.
- A2: Administrator suspends a user.
- A3: Administrator reactivates a suspended user.

**Exception Flows:**
- E1: Administrator lacks the required permission. The operation is rejected.
- E2: User account does not exist. The system displays an appropriate message.

**Open Decision:** Exact administrative permission levels and protection against inappropriate administrator actions remain TBD.

### UC-038: Moderate Event Content

**Primary Actor:** Authorized Platform Administrator  
**Supporting Actors:** EthioConnect System, Organization

**Goal:** Review and moderate published event content that violates platform rules.

**Trigger:** Administrator identifies event content requiring moderation.

**Preconditions:**
- Administrator is authenticated and authorized.
- Event exists.

**Postconditions:**
- Event remains visible or is hidden/removed according to the moderation decision.

**Main Success Flow:**
1. Administrator opens event management.
2. Administrator selects an event.
3. System displays event details and organization information.
4. Administrator reviews the content.
5. Administrator selects an available moderation action.
6. System validates administrator permissions.
7. System applies the decision.
8. System updates event visibility or status.
9. System notifies the organization when applicable.

**Alternative Flows:**
- A1: Administrator leaves the event unchanged.
- A2: Administrator hides the event from public access.
- A3: Administrator removes an inappropriate event according to the platform policy.

**Exception Flows:**
- E1: Administrator lacks permission. The system rejects the operation.
- E2: Event does not exist or has already been removed. The system reports the current status.

**Related Rules:** A public user-reporting workflow is excluded from the initial scope.

---

## 8. Notification and Communication Use Cases

### UC-044: Receive In-App Notifications

**Primary Actor:** Participant, Organization User  
**Supporting Actors:** EthioConnect System, WebSocket Service

**Goal:** Receive relevant platform notifications.

**Trigger:** A notification-generating event occurs.

**Preconditions:**
- User account exists.
- Notification is relevant to the user.
- The event meets notification rules.

**Postconditions:**
- Notification is stored and made available to the intended user.
- If the user is connected, the system can deliver it in real time.

**Main Success Flow:**
1. A relevant system event occurs.
2. System identifies the intended recipient.
3. System creates and persists a notification.
4. System checks whether the recipient has an active connection.
5. If connected, system sends the notification through the real-time channel.
6. Client receives and displays the notification.
7. User opens the notification.
8. System updates its read status when applicable.

**Alternative Flows:**
- A1: User is offline. The notification remains stored for later retrieval.
- A2: WebSocket delivery fails. The notification remains available through normal application retrieval.
- A3: User views previously received notifications.

**Exception Flows:**
- E1: Notification persistence fails. The system records the operational failure and applies the defined retry or recovery behavior.
- E2: User attempts to access another user's notification. Access is denied.

**Related Rules:** In-app notifications include registration confirmation, payment status, event cancellation or schedule changes, registration opening/closing, and organization verification updates.

### UC-045: Receive Real-Time Organization Dashboard Updates

**Primary Actor:** Organization Owner, Authorized Organization Staff  
**Supporting Actors:** EthioConnect System, WebSocket Service

**Goal:** Receive live updates about organization event activity.

**Trigger:** A relevant event registration or payment status changes.

**Preconditions:**
- User is authenticated.
- User has access to the relevant organization dashboard.
- User is authorized to receive the event information.

**Postconditions:**
- Dashboard displays the latest available information.

**Main Success Flow:**
1. A registration or payment status changes.
2. System persists the state change.
3. System identifies authorized organization dashboard recipients.
4. System sends a real-time update to the relevant authorized channel.
5. Dashboard receives the update.
6. Dashboard refreshes the affected information.

**Alternative Flows:**
- A1: User is offline. Dashboard retrieves current data when the user reconnects or refreshes.
- A2: WebSocket connection is interrupted. Client attempts reconnection and retrieves current data.

**Exception Flows:**
- E1: User is not authorized for the organization channel. The connection or subscription is rejected.
- E2: Real-time delivery fails. Persisted data remains authoritative.

### UC-046: Send Event Announcement

**Primary Actor:** Organization Owner, Authorized Organization Staff  
**Supporting Actors:** EthioConnect System, WebSocket Service, Registered Participants

**Goal:** Send an announcement to participants registered for an event.

**Trigger:** Authorized organization user selects Send Announcement.

**Preconditions:**
- User is authenticated.
- User has announcement permission.
- Event belongs to the user's organization.
- Announcement content is valid.

**Postconditions:**
- Announcement is stored.
- Intended participants can receive it through the supported notification mechanism.

**Main Success Flow:**
1. Organization user opens an event.
2. User selects Announcements.
3. User writes the announcement.
4. System validates the content and permission.
5. System identifies the eligible registered participants.
6. System stores the announcement.
7. System creates the relevant participant notifications.
8. System delivers notifications in real time where possible.
9. System confirms that the announcement was submitted.

**Alternative Flows:**
- A1: Some participants are offline. Notifications remain available for later retrieval.
- A2: Organization user edits the announcement before submission.

**Exception Flows:**
- E1: User lacks permission. The operation is rejected.
- E2: Event does not belong to the user's organization. Access is denied.
- E3: Announcement content is invalid. The system requests correction.

**Open Decision:** Whether announcements can be edited or withdrawn after delivery, and any message length or frequency limits, remain TBD.

---

## 9. AI-Assisted Use Cases

### UC-050: Generate Event Description with AI

**Primary Actor:** Organization Owner, Authorized Organization Staff  
**Supporting Actors:** EthioConnect System, External AI Provider

**Goal:** Help organization users prepare professional event descriptions.

**Trigger:** User selects the AI description assistant.

**Preconditions:**
- User is authenticated.
- User has permission to manage the event.
- AI service is configured and available.

**Postconditions:**
- AI-generated draft content is presented for user review.
- No event description is published automatically.

**Main Success Flow:**
1. User opens event creation or editing.
2. User selects the AI description assistant.
3. User provides event details or instructions.
4. System validates the request.
5. System sends the permitted context to the AI provider.
6. AI provider generates suggested content.
7. System displays the generated description.
8. User reviews and edits the suggestion.
9. User chooses whether to use it.
10. User saves the final event description.

**Alternative Flows:**
- A1: User requests a revised suggestion.
- A2: User rejects the suggestion and writes the description manually.

**Exception Flows:**
- E1: AI provider is unavailable. The system allows manual writing.
- E2: Request exceeds configured limits. The system explains the restriction.
- E3: Generated content contains unsupported event details. The user must review and correct it before saving.

**Related Rules:** AI-generated content requires human review. The AI must not invent event details.

### UC-051: Discover Events with AI

**Primary Actor:** Visitor, Participant  
**Supporting Actors:** EthioConnect System, External AI Provider

**Goal:** Help users discover events relevant to their interests.

**Trigger:** User opens the AI event discovery assistant.

**Preconditions:**
- Public event discovery is available.
- AI service is configured and available.

**Postconditions:**
- User receives event discovery suggestions based on available platform information.

**Main Success Flow:**
1. User opens the discovery assistant.
2. System asks for relevant interests or preferences.
3. User provides a description of what they are looking for.
4. System retrieves relevant public event information.
5. System provides permitted event context to the AI provider.
6. AI provider generates suggestions based on the supplied information.
7. System presents the suggestions with links to relevant events.
8. User selects an event to view its details.

**Alternative Flows:**
- A1: User changes their interests or search request.
- A2: No relevant event is found. The system communicates that result.

**Exception Flows:**
- E1: AI provider is unavailable. The user can continue with ordinary search and filters.
- E2: Event information is insufficient. The assistant explains the limitation instead of inventing details.

**Related Rules:** AI discovery must use actual platform event information. It must not invent events, prices, schedules, or availability.

### UC-052: Ask AI Platform FAQ Assistant

**Primary Actor:** Visitor, Participant, Organization User  
**Supporting Actors:** EthioConnect System, External AI Provider

**Goal:** Answer questions about platform usage and approved event information.

**Trigger:** User submits a question to the FAQ assistant.

**Preconditions:**
- AI service is configured and available.
- Approved knowledge sources are available.

**Postconditions:**
- User receives an answer grounded in approved platform information, or an explanation that the answer is unavailable.

**Main Success Flow:**
1. User opens the FAQ assistant.
2. User submits a question.
3. System validates the question.
4. System retrieves relevant approved information.
5. System provides the relevant context to the AI provider.
6. AI provider generates an answer using the supplied context.
7. System displays the response.

**Alternative Flows:**
- A1: User asks a follow-up question.
- A2: User asks about a topic outside the approved knowledge sources. The assistant explains its limitations.

**Exception Flows:**
- E1: AI provider is unavailable. The system displays a service-unavailable message.
- E2: No reliable answer can be generated from available information. The assistant does not guess.

**Related Rules:** The FAQ assistant must not invent payment status, registration availability, event details, or other operational facts.

---

## 10. Cross-Cutting System Rules

The following rules apply across multiple use cases:

1. **Authentication:** Protected operations require an authenticated user.
2. **Authorization:** Every protected action must verify the user's role, organization membership, and relevant permission on the backend.
3. **Organization verification:** Unverified organizations cannot publish events or accept registrations.
4. **Organization suspension:** Suspended organizations cannot publish events or accept new registrations.
5. **Event capacity:** Confirmed registrations must never exceed the permitted capacity.
6. **Payment verification:** Payment success must be verified server-side.
7. **Payment idempotency:** Duplicate payment notifications must not create duplicate confirmations.
8. **Data ownership:** Users must not access or modify records belonging to other users or organizations without authorization.
9. **File security:** Uploads must be validated and authorized server-side.
10. **Notification reliability:** WebSocket delivery is not the permanent storage mechanism for notifications.
11. **AI grounding:** AI responses must be based on approved and available information.
12. **Error handling:** Failed operations must not leave inconsistent or partially committed business data.
13. **Application history:** Organization verification corrections and resubmissions must retain application history.

## 11. Unresolved Decisions

These decisions must be finalized before the affected workflows are implemented.

| ID | Decision | Affected Use Cases |
|---|---|---|
| TBD-UC-01 | Free-event automatic or organization-controlled approval | UC-007 |
| TBD-UC-02 | Pending payment capacity reservation duration | UC-008 |
| TBD-UC-03 | Expiration and release of pending payment reservations | UC-008 |
| TBD-UC-04 | Payment retry limits and exact retry behavior | UC-008 |
| TBD-UC-05 | Participant cancellation rules and capacity release | UC-010 |
| TBD-UC-06 | Attendance recording method | UC-025 |
| TBD-UC-07 | Organization staff role names and permission matrix | UC-016, UC-022 to UC-025, UC-046 |
| TBD-UC-08 | Administrative permission model | UC-032 to UC-038 |
| TBD-UC-09 | Event capacity changes after registrations exist | UC-024 |
| TBD-UC-10 | Notification preferences and delivery rules | UC-044 to UC-046 |
| TBD-UC-11 | AI provider, quotas, cost limits, and grounding approach | UC-050 to UC-052 |
| TBD-UC-12 | Announcement editing, withdrawal, and rate limits | UC-046 |
| TBD-UC-13 | Final participant profile fields and account activation | UC-004, UC-006 |

## 12. Traceability and Next Steps

These specifications will be used to develop:

1. `activity-diagrams.md`: Visual representation of important workflows and decision points.
2. `process-flows.md`: End-to-end business processes, including registration, verification, payment, and event publication.
3. `architecture.md`: Mapping of system responsibilities and integrations.
4. `database-erd.md`: Data model derived from confirmed requirements and workflows.
5. `api-specification.yaml`: Backend endpoints and expected request/response behavior.

**Important:** This document describes expected system behavior. It does not define database tables, API routes, or implementation code. Those will be designed after the remaining business decisions are resolved.

---

**Document Control**

| Field | Value |
|---|---|
| Document ID | EC-USPEC-001 |
| Version | 0.1 |
| Status | Initial Draft |
| Prepared For | EthioConnect |
| Last Updated | December 2026 |
| Next Review | During system analysis and requirements validation |