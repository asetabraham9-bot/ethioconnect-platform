# Prompt: PAR-006: Participant Profile

Design **PAR-006: Participant Profile** for EthioConnect, reusing the established Participant Portal shell from PAR-001 through PAR-005.

## 1. Page Purpose

Allow an authenticated participant to view and update their personal account profile.

The page should make it easy to manage basic personal information, profile photo, and account details without exposing sensitive authentication information.

## 2. Responsive Frames

Create:

- PAR-006: Participant Profile (Desktop)
- PAR-006: Participant Profile (Tablet)
- PAR-006: Participant Profile (Mobile)

Preserve the existing Participant Portal shell:

- Desktop: persistent left sidebar.
- Tablet: collapsible top navigation.
- Mobile: established five-tab bottom navigation.
- Preserve the circular participant profile photo in the sidebar and header.
- Keep notifications and account menu consistent.
- Mark Profile as active in the relevant navigation context.

## 3. Page Header

**Title:** My Profile

**Supporting text:** Manage your personal information and how it appears on EthioConnect.

Include an **Edit Profile** action or a clear editable form layout.

## 4. Profile Overview

Create a profile summary area containing:

- Circular profile photo.
- Participant's full name.
- Account email address.
- Account type: Participant.
- Account creation date as optional illustrative information.

Provide a **Change Photo** action.

### Profile Photo Interaction

Show a simple photo update interface with:

- Image preview.
- Upload or replace action.
- Remove photo action when a custom photo exists.
- Upload progress and error feedback.

Use a realistic placeholder avatar. Do not require the participant to upload a photo.

## 5. Personal Information

Include these editable fields:

1. Full Name
2. Email Address
3. Phone Number (optional)
4. Country
5. City or Region

Use Ethiopia as the default country in the illustrative profile.

Provide:

- Edit
- Save Changes
- Cancel

The email address should be clearly identified as the account login email.

Do not invent additional required personal information or demographic fields.

## 6. Account Information

Include a compact read-only account information section:

- Account Type: Participant
- Account Status
- Account Email
- Account Created date, if available

Do not show passwords, password hashes, OAuth tokens, internal IDs, or private authentication details.

Include a clear link to password management through the existing authentication flow where appropriate.

## 7. Required Interface States

Create an interactive previewer covering these six states:

1. **Profile Overview:** Display the participant's profile photo and saved personal information.
2. **Edit Profile:** Editable personal information form with Save Changes and Cancel.
3. **Validation Error:** Required name missing, invalid email format, or invalid phone format. Show inline guidance.
4. **Saving:** Display a saving indicator and prevent repeated submissions.
5. **Saved Successfully:** Show clear confirmation after a successful illustrative save.
6. **Photo Update:** Demonstrate image selection preview, upload progress, success, and failure feedback.

## 8. Business and Security Rules

- This page is for the authenticated participant's own account.
- Participants cannot edit another user's profile.
- Full name is required.
- Email is the account login identifier and must follow secure account-update rules.
- Email verification is not currently active because the platform does not yet have a verified sending domain.
- Do not claim that an email change has been verified.
- Phone number is optional.
- Do not request unnecessary sensitive personal information.
- Profile photo uploads use the established Cloudinary integration through authorized server-side handling.
- Do not expose Cloudinary secrets or internal storage credentials.
- Do not display private organization verification documents or organization management information here.

## 9. Visual and Responsive Requirements

- Reuse the approved EthioConnect light-mode design system.
- Preserve the existing Participant Portal shell and circular participant profile photo.
- Use approved Inter typography, colors, spacing, cards, form controls, and buttons.
- Keep the profile summary visually distinct from editable personal information.
- Use a clear form hierarchy and accessible labels.
- Desktop may use a two-column profile overview and form layout where appropriate.
- Tablet should adapt the layout without crowding.
- Mobile should use a single-column form with full-width primary actions.
- Ensure keyboard accessibility, visible focus indicators, readable contrast, and touch-friendly controls.
- Avoid unnecessary decorative sections or a new design system.

## 10. Prototype Behavior

Make the six preview states selectable through an interactive previewer.

Demonstrate:

- Edit and cancel actions.
- Personal information validation.
- Save loading and success feedback.
- Profile photo selection preview.
- Photo upload progress and error feedback.

All profile data is illustrative. Do not connect to a backend or claim that changes have actually been saved or uploaded.

## 11. Naming and Organization

Place the page in the existing EthioConnect Participant Portal group.

Reuse the existing dashboard shell, profile photo component, navigation, and shared form components. Preserve consistency across all participant screens.