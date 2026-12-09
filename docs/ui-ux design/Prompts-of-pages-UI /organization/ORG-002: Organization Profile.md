# Prompt: ORG-002: Organization Profile

Design **ORG-002: Organization Profile** for EthioConnect, continuing the established Organization Portal design system and reusing the exact shell from ORG-001.

Generate three responsive frames:
- **@ORG-002: Organization Profile (Desktop)**
- **@ORG-002: Organization Profile (Tablet)**
- **@ORG-002: Organization Profile (Mobile)**

## 1. Page purpose

Allow authorized organization members to view and manage their organization's profile information. This information supports organization identity within EthioConnect and contributes to the public organization profile.

The page must clearly distinguish:
- Internal organization information
- Publicly visible organization information
- Verification status and verification-only information

Do not treat profile completion as organization verification.

## 2. Shared Organization Portal shell

Reuse ORG-001:
- Organization logo and name
- Organization switcher
- Role-filtered sidebar/navigation
- Current user's profile photo, name, and organization role
- Responsive desktop, tablet, and mobile navigation
- Consistent typography, spacing, colors, cards, form controls, buttons, and status badges

Keep the current organization context visible.

## 3. Page header

Title: **Organization Profile**

Description: "Manage your organization's identity and information."

Include:
- Verification status badge
- Last saved information
- Save Changes button
- Clear unsaved-changes indicator when applicable

Display a contextual verification banner:
- Not Submitted: "Complete your organization information before submitting verification."
- Pending Verification: "Your verification application is awaiting review."
- Requires Correction: "Review the administrator's feedback and update the required information."
- Verified: "Your organization is verified."

Do not imply that saving the profile automatically submits or approves verification.

## 4. Profile sections

Organize the page into clearly separated cards or tabs.

### A. Organization Identity

Fields:
- Organization Name
- Organization Logo
- Organization Category
- Short Description
- Organization Website (optional)

Organization categories:
- University / College
- Government Institution
- NGO / Nonprofit
- Private Training Center
- Company
- Community Organization
- Association
- Other Legally Established Organization

Logo upload:
- Display current logo or a polished empty placeholder
- Upload and replace controls
- Image preview
- Upload progress and error states
- JPG, JPEG, PNG, and WebP formats
- Maximum file size: 5 MB

### B. Contact Information

Fields:
- Official Email
- Phone Number
- Country
- City / Region
- Street Address (optional)

Clearly distinguish the organization's contact details from the signed-in member's personal account details.

### C. About the Organization

Fields:
- Full Organization Description
- Mission (optional)
- Areas of Focus (optional)

Use readable text areas with character guidance. Do not invent organization information or prepopulate fabricated descriptions.

### D. Public Profile Preview

Include a preview of how the organization may appear in the public directory:
- Organization logo
- Name
- Category
- Location
- Short description
- Verification badge only when verified
- Link-style preview of its published events

Clearly label this as a preview. Unverified organizations must not appear as verified or receive a verified badge.

## 5. Role-based permissions

Respect the five organization roles:

- **Owner:** Full profile management.
- **Administrator:** Manage organization profile information.
- **Event Manager:** Read-only organization profile.
- **Finance Manager:** Read-only organization profile.
- **Participant Coordinator:** Read-only organization profile.

For read-only roles:
- Show the profile information normally.
- Hide or disable editing controls with a clear explanation.
- Do not present a misleading Save Changes action.

Include a role previewer to demonstrate the different permission states.

## 6. Verification workflow connection

Include a compact verification status panel with:
- Current verification status
- Brief explanation of what the status means
- A clear action to navigate to the Organization Verification page (ORG-003)

For the Requires Correction state:
- Display an administrator feedback preview when available.
- Provide a clear action to review the feedback and update the profile if required.

Important rules:
- Profile editing and verification submission are separate actions.
- Saving profile details does not submit a verification application.
- Verification documents must not be uploaded through the general profile form. They belong in ORG-003.
- Only platform administrators can approve, reject, or return verification applications for correction.

## 7. Interaction and preview states

Create an interactive previewer covering:

1. Verified organization with editable profile.
2. Unverified organization that has not submitted verification.
3. Pending verification.
4. Requires correction with administrator feedback.
5. Read-only profile for Event Manager, Finance Manager, and Participant Coordinator.
6. Edit mode with unsaved changes and validation feedback.
7. Saving, success, and save-error states.

Demonstrate:
- Edit and cancel editing
- Logo upload preview
- Field validation
- Unsaved-change warning
- Save confirmation
- Role-based read-only behavior
- Navigation to ORG-003

Use realistic but clearly illustrative organization data. Do not invent real organizations, legal claims, certifications, addresses, or verification results.

## 8. Visual and responsive requirements

Maintain the established EthioConnect light-mode design system, Inter typography, accessible status colors, and restrained professional SaaS visual style.

Desktop:
- Use the established sidebar shell.
- Present profile sections in a balanced main content layout.
- Keep save actions easy to find.

Tablet:
- Preserve readable form widths and clear section hierarchy.
- Adapt multi-column forms to fewer columns.

Mobile:
- Use a single-column form layout.
- Make upload and save controls touch-friendly.
- Prevent horizontal overflow.
- Keep verification status and save feedback visible and understandable.

## 9. Design quality requirements

- Maintain visual consistency with ORG-001.
- Use consistent form labels, helper text, validation, and disabled states.
- Provide clear loading, empty, success, and error feedback.
- Maintain accessible contrast and keyboard-friendly controls.
- Avoid unnecessary decorative charts or invented metrics.
- Do not generate React code or backend implementation.

The result should be a polished, responsive organization profile management experience that can later be implemented using the approved EthioConnect requirements and architecture.