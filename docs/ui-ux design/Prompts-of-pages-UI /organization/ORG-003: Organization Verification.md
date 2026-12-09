# Prompt: ORG-003: Organization Verification

Design **ORG-003: Organization Verification** for EthioConnect, reusing the established Organization Portal shell and design system from ORG-001 and ORG-002.

Generate three responsive frames:
- **@ORG-003: Organization Verification (Desktop)**
- **@ORG-003: Organization Verification (Tablet)**
- **@ORG-003: Organization Verification (Mobile)**

## 1. Page purpose

Allow an organization to submit its verification application, upload supporting documents, monitor its review status, and correct and resubmit an existing application when requested by a platform administrator.

This is an organization verification workflow, not an organization profile editor.

## 2. Shared portal shell

Reuse the exact Organization Portal shell:
- Organization switcher and identity
- Role-filtered navigation
- Current user's profile photo and organization role
- Responsive sidebar, tablet navigation, and mobile navigation
- Established EthioConnect light-mode design system

Page title: **Organization Verification**

Description: "Submit your organization's information and supporting documents for platform verification."

## 3. Verification status overview

Create a prominent status panel with four distinct states:

**Not Submitted**
- Explain that the organization has not submitted an application.
- Show a primary action: Start Verification.

**Pending Verification**
- Explain that the application has been submitted and is awaiting administrator review.
- Show submission date and application reference placeholder.
- Display submitted documents as read-only.
- Do not offer a new application submission.

**Requires Correction**
- Explain that the administrator needs additional or corrected information.
- Show administrator feedback clearly.
- Identify the affected information or document where available.
- Provide the action: Edit and Resubmit Application.

**Verified**
- Display a clear Verified status.
- Show approval date and verification confirmation.
- Explain that the organization can now use verified-organization capabilities.
- Submitted application history remains accessible in read-only form.

Do not invent actual reference numbers, approval dates, or administrator identities.

## 4. Verification application form

For a new application, organize the form into clear sections.

### A. Organization Information

Display relevant information from ORG-002:
- Organization Name
- Organization Category
- Official Email
- Phone Number
- Country
- City / Region
- Website, if available

Allow authorized users to review this information and navigate to ORG-002 to update profile details.

Avoid duplicating the full profile editor.

### B. Verification Documents

Create a document upload section that adapts to the organization's category.

Show document requirements as configurable examples, not fixed legal requirements:

- University / College: institutional recognition or registration evidence.
- Government Institution: official establishment or authorization evidence.
- NGO / Nonprofit: registration or legal recognition evidence.
- Private Training Center: business or training-center registration evidence.
- Company: business registration evidence.
- Community Organization / Association: applicable registration or establishment evidence.
- Other: relevant legal establishment evidence.

Important:
- Actual required documents may vary by organization category and platform verification policy.
- Clearly label the examples as illustrative.
- Do not invent legal requirements or imply that every organization must submit every listed document.
- Use a configurable requirements list with clear required/optional indicators.

Each document upload item should include:
- Document name
- Requirement description
- Required or optional indicator
- Upload control
- Accepted file types
- File size guidance
- Uploaded filename
- Upload progress
- Replace/remove controls where permitted
- Upload error and retry states

File constraints:
- PDF, JPG, JPEG, PNG
- Maximum 10 MB per document
- No SVG

Use realistic empty upload placeholders. Do not use fabricated official documents.

## 5. Application submission

Include a review-before-submit section:
- Organization information summary
- Required document checklist
- Missing-document warnings
- Declaration checkbox confirming the information is accurate and authorized for submission
- Submit Verification Application button

Before submission, display a confirmation dialog explaining that the application will be sent for administrator review.

After successful submission:
- Show a clear success state.
- Update status to Pending Verification.
- Show a submission confirmation and date placeholder.
- Make submitted information and documents read-only while pending.

Do not imply that submission means approval.

## 6. Correction and resubmission workflow

This workflow is essential.

When an administrator returns an application for correction:
- Preserve the existing application.
- Show the administrator's feedback.
- Show which fields or documents need correction.
- Allow the organization to edit the existing application.
- Allow replacement or addition of required documents.
- Keep unaffected submitted information intact.
- Provide a review-before-resubmit step.
- Provide a Resubmit Application action.

The organization must resubmit the same application, not create a new one.

Preserve the previous submission and correction history in a timeline:
- Application submitted
- Returned for correction
- Corrections made
- Application resubmitted
- Final verification decision

Use illustrative timeline entries without inventing actual dates or administrator identities.

## 7. Role-based access

Only these roles may manage the verification application:
- Owner
- Administrator

Other organization roles:
- Event Manager
- Finance Manager
- Participant Coordinator

These roles may view the verification status but cannot edit, upload documents, submit, or resubmit applications.

Display a clear read-only explanation when access is restricted.

Platform administrators review applications through the separate Administration Portal. Do not add administrator approval controls to this organization page.

## 8. Verification restrictions

Make the organization's capabilities clear for each status.

- Not Submitted: profile management and unpublished drafts are available, but event publication, registration acceptance, and payment collection remain restricted.
- Pending Verification: same restrictions continue while review is in progress.
- Requires Correction: the organization can correct and resubmit the existing application, but publishing and payment-related restrictions remain.
- Verified: the organization may use capabilities permitted by its role and other platform rules.

Do not imply that verification overrides event-specific rules or role permissions.

## 9. Interactive preview states

Create a state previewer covering:

1. Not Submitted, empty application.
2. Application form with uploaded document previews.
3. Missing required document and validation errors.
4. Pending Verification, read-only application.
5. Requires Correction, with administrator feedback and editable existing application.
6. Resubmission confirmation and success.
7. Verified, approved application in read-only mode.
8. Restricted read-only view for non-authorized organization roles.

Demonstrate the transitions between states and role permissions.

## 10. Responsive requirements

**Desktop**
- Reuse the Organization Portal sidebar.
- Use a clear main content area with a status summary and structured application sections.
- Keep submission actions visible without crowding the page.

**Tablet**
- Adapt the layout to fewer columns.
- Preserve readable document upload cards and status panels.

**Mobile**
- Use a single-column layout.
- Make document upload, replacement, and submission controls touch-friendly.
- Keep administrator feedback readable.
- Avoid horizontal scrolling.
- Ensure confirmation dialogs fit the viewport.

## 11. Design quality and constraints

- Match ORG-001 and ORG-002 visual language.
- Use accessible status colors and clear labels.
- Provide loading, uploading, upload failure, validation, success, pending, and restricted states.
- Make the correction workflow visually distinct from initial submission.
- Do not fabricate legal requirements, real verification records, or administrator identities.
- Do not generate React code or backend implementation.

The final design should communicate one central rule clearly: an organization submits one verification application, and if corrections are requested, it edits and resubmits that same application while preserving its history.