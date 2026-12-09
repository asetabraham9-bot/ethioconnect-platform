# Prompt: PAR-007: Participant Settings

Design **PAR-007: Participant Settings** for EthioConnect, reusing the established Participant Portal shell from PAR-001 through PAR-006.

## 1. Page Purpose

Give participants a centralized place to review account security, manage password access, and access important account-level controls.

Keep this page focused on account settings. Personal information and profile photo editing remain in PAR-006: Participant Profile.

## 2. Responsive Frames

Create:

- PAR-007: Participant Settings (Desktop)
- PAR-007: Participant Settings (Tablet)
- PAR-007: Participant Settings (Mobile)

Preserve the established Participant Portal shell:

- Desktop: persistent left sidebar.
- Tablet: collapsible top navigation.
- Mobile: existing five-tab bottom navigation.
- Preserve the circular participant profile photo in the sidebar and header.
- Keep notification shortcut and account menu consistent.
- Mark Settings as active in the appropriate navigation context.

## 3. Page Header

**Title:** Account Settings

**Supporting text:** Manage your account security and important account controls.

Use a clean settings layout with clearly separated sections.

## 4. Security Settings

Create a prominent **Password and Security** section.

Include:

### Change Password
Provide a clear action to change the account password.

Show a form or modal with:

- Current Password
- New Password
- Confirm New Password
- Show/hide password controls
- Password requirements checklist
- Save Password action

Use the established password requirements:

- At least 8 characters.
- At least one uppercase letter.
- At least one lowercase letter.
- At least one number.

Provide clear validation for incorrect current password, unmet requirements, and mismatched confirmation.

### Forgot Password
Include a link to the existing AUTH-004 Forgot Password flow for users who cannot access their current password.

### Account Security Information
Display concise, non-sensitive information:

- Account email.
- Account type: Participant.
- Authentication method where available, such as password or linked Google/GitHub account.

Never display passwords, password hashes, access tokens, or OAuth secrets.

Do not invent advanced security features such as two-factor authentication or device/session management.

## 5. Connected Accounts

Provide a **Connected Accounts** section showing supported authentication providers:

- Google
- GitHub

For each provider, show whether it is connected, using illustrative prototype data.

Use clear connection status indicators.

Do not imply that users can disconnect their only working authentication method. Do not allow removal of the final usable sign-in method.

Do not invent account-linking capabilities beyond the approved Google/GitHub authentication support.

## 6. Account Management

Create a separate **Account Management** section.

Include:

### Delete Account
Provide a clearly separated, restrained but visible **Delete Account** action.

When selected, open a confirmation dialog explaining that account deletion is consequential and requires explicit confirmation.

The dialog should include:

- Clear explanation of the action.
- Warning that account access will be removed.
- A confirmation step requiring the participant to explicitly confirm.
- Cancel and Delete Account actions.

Do not imply that deleting an account automatically deletes historical event, payment, or financial records that must be retained.

Do not invent a detailed data-retention policy.

## 7. Required Interface States

Provide an interactive previewer covering these six states:

1. **Default Settings:** Security, connected accounts, and account management sections.
2. **Change Password:** Password form with requirements checklist and visibility controls.
3. **Validation Error:** Incorrect current password, weak new password, or mismatched confirmation.
4. **Saving:** Loading state during password update.
5. **Connected Accounts:** Demonstrate Google and GitHub connected/unconnected illustrative states.
6. **Delete Account Confirmation:** Explicit confirmation dialog with Cancel and Delete actions.

## 8. Business and Security Rules

- Settings apply only to the authenticated participant's own account.
- Personal profile information remains managed in PAR-006.
- Password changes must be securely processed by the backend.
- Never expose password hashes or authentication tokens.
- Google and GitHub are supported authentication providers.
- Do not allow a participant to remove their only usable authentication method.
- Do not introduce notification preference settings; these are not part of the initial approved scope.
- Email verification and email delivery are not currently active because a verified sending domain is unavailable.
- Account deletion must require explicit confirmation and secure backend handling.
- Preserve historical financial and registration records according to applicable retention requirements.
- Do not claim any security or account changes have succeeded in the prototype.

## 9. Visual and Responsive Requirements

- Reuse the approved EthioConnect light-mode design system.
- Preserve the Participant Portal shell, navigation, and circular profile photo.
- Use approved Inter typography, colors, spacing, cards, form controls, and buttons.
- Separate security, connected accounts, and account management into clearly organized sections.
- Use restrained warning styling for account deletion.
- Desktop may use a two-column settings layout where appropriate.
- Tablet should maintain clear section hierarchy.
- Mobile should use a single-column layout with full-width primary actions.
- Ensure keyboard accessibility, visible focus states, readable contrast, and touch-friendly controls.
- Avoid unnecessary settings or a new design system.

## 10. Prototype Behavior

Make all six preview states selectable through an interactive previewer.

Demonstrate:

- Change password form.
- Password requirement feedback.
- Password validation.
- Connected account status.
- Account deletion confirmation and cancellation.
- Loading and success/error feedback where appropriate.

All data and interactions are illustrative. Do not connect to a backend or claim that passwords, connected accounts, or account deletion have actually changed.

## 11. Naming and Organization

Place this page in the existing EthioConnect Participant Portal group.

Reuse the established Participant Portal shell and shared components. Maintain visual consistency across PAR-001 through PAR-006.