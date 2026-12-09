# Prompt: AUTH-005: Reset Password

Design the **AUTH-005: Reset Password** page for EthioConnect, continuing the established EthioConnect authentication design system and the visual language used in AUTH-001 Login, AUTH-002 Participant Registration, AUTH-003 Organization Registration, and AUTH-004 Forgot Password.

## 1. Page Purpose

Allow a user who has opened a valid password-reset link to securely create a new password for their existing EthioConnect account.

This is a focused authentication page. Keep the interface simple, trustworthy, accessible, and consistent with the existing authentication screens.

## 2. Main Layout

Create three responsive designs:

- Desktop
- Tablet
- Mobile

Use the established authentication header with the EthioConnect logo and a **Back to Sign In** link.

Center a compact password-reset card in the page.

### Card Content

**Heading:** Create a New Password

**Supporting text:** Choose a strong password to secure your EthioConnect account.

Fields:

1. New Password
   - Password input
   - Show/hide password control
   - Clear password requirements guidance
2. Confirm New Password
   - Password input
   - Show/hide password control
   - Immediate visual feedback when passwords match or do not match

Primary button: **Reset Password**

Secondary link: **Back to Sign In**

## 3. Password Requirements

Display a concise password requirements checklist near the password field.

Use these provisional requirements consistently:

- At least 8 characters
- At least one uppercase letter
- At least one lowercase letter
- At least one number

Show each requirement as unmet or satisfied as the user types. Do not expose the actual password in any helper text or feedback.

## 4. Required Interface States

Provide an interactive previewer covering these six states:

1. **Default:** Both fields empty; reset button disabled until the form is valid.
2. **Password Entry:** Password requirements update dynamically as the user types.
3. **Validation Error:** Password requirements are unmet, passwords do not match, or required fields are missing. Show clear inline messages.
4. **Submitting:** Show a loading indicator and prevent repeated submissions.
5. **Success:** Display a confirmation message: "Your password has been reset successfully." Include a prominent **Sign In** action.
6. **Invalid or Expired Link:** Explain that the reset link is invalid, expired, or already used. Provide a **Request a New Reset Link** action linking to AUTH-004 Forgot Password.

## 5. Security and Product Rules

- This page is accessible only through a valid password-reset link.
- Never display or request the user's existing password.
- Never reveal whether an email address belongs to an existing account.
- Do not claim that a password has been changed before a successful reset operation.
- Do not display or expose reset tokens in the UI.
- Do not automatically sign the user in after resetting the password.
- After success, direct the user to the normal login page.
- Keep the page ready for future backend integration.
- Password reset email delivery is not currently active because EthioConnect does not yet have a verified sending domain. Treat the page as a UI prototype and do not imply that real reset links are currently being delivered.

## 6. Visual and Responsive Requirements

- Preserve the established EthioConnect light-mode design system.
- Use the approved Inter typography, color palette, form controls, buttons, border styles, spacing, and status treatments.
- Maintain visual consistency with AUTH-001 through AUTH-004.
- Keep the card compact and focused, without unnecessary illustrations or decorative sections.
- On mobile, use a single-column layout with comfortable spacing and full-width primary action.
- Ensure keyboard accessibility, visible focus indicators, readable validation messages, and touch-friendly controls.
- Do not introduce new visual styles or components unnecessarily.

## 7. Prototype Behavior

Make the state previewer interactive so each of the six states can be inspected.

Demonstrate password requirement feedback, password confirmation matching, validation errors, submission loading, success, and invalid/expired link behavior.

All interactions are illustrative. Do not connect to a real authentication service or claim that a password has actually been changed.

## 8. Naming

Name the generated frames:

- AUTH-005: Reset Password (Desktop)
- AUTH-005: Reset Password (Tablet)
- AUTH-005: Reset Password (Mobile)

Place the page in the existing EthioConnect Authentication group and reuse the established design system.