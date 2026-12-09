# AUTH-004: EthioConnect Forgot Password

Design the responsive **Forgot Password page** for EthioConnect.

## 1. Design Context

Use the existing:
- @EthioConnect — Design System
- @AUTH-001: Login
- @AUTH-002: Participant Registration
- @AUTH-003: Organization Registration

Reuse the simplified authentication header, typography, colors, buttons, form controls, spacing, and feedback patterns.

Maintain the established authentication visual language.

Do not introduce a new visual identity.

## 2. Page Objective

Provide an interface for users who cannot remember their account password.

The page allows a user to request a password-reset link using their registered email address.

This is a password recovery flow, not a new registration or login flow.

## 3. Page Structure

### A. Authentication Header

Reuse the simplified authentication header:
- EthioConnect logo.
- Back to Home link.
- Sign In link.

### B. Recovery Layout

Create a focused, centered authentication card.

Include a restrained supporting visual or branding element consistent with AUTH-001.

**Heading:**

Forgot Your Password?

**Supporting text:**

Enter the email address associated with your EthioConnect account. If an eligible account exists, password-reset instructions can be sent to that address.

### C. Password Recovery Form

Include:

**Email Address**
- Required.
- Label: Email Address.
- Placeholder: Enter your registered email address.
- Email input validation.
- Email icon where appropriate.

Primary action:

**Send Reset Link**

Secondary action:

**Back to Sign In**

Link to AUTH-001.

### D. Submission Feedback States

Create reusable visual variations for:

1. Default empty form.
2. Invalid email format.
3. Required email missing.
4. Submitting/loading.
5. Request accepted.
6. Request failure.

For the accepted state, display:

**Check Your Email**

If the account is eligible, password-reset instructions will be sent to the provided address. Check your inbox and follow the instructions.

Include:
- A masked email address placeholder.
- Back to Sign In.
- Resend link action with an appropriate cooldown-state preview.

Do not imply an email was actually sent in a design prototype.

### E. Security and Privacy Feedback

Use a neutral, non-revealing response.

The interface must not reveal whether an email address is registered.

Use consistent confirmation wording whether or not an eligible account exists.

Avoid account-enumeration feedback such as "No account found."

## 4. Responsive Requirements

Generate desktop, tablet, and mobile frames.

**Desktop (1440px):**
- Centered recovery card.
- Balanced whitespace.
- Compact supporting brand visual.
- Comfortable form width.

**Tablet (768px):**
- Center the card.
- Preserve readable content and form dimensions.
- Avoid unnecessary side panels.

**Mobile (375px):**
- Single-column layout.
- Card fills available width with comfortable page padding.
- Full-width email field and primary button.
- Clear back-to-login navigation.
- No horizontal overflow.

## 5. Interaction and UX Details

- Email field has clear focus and validation states.
- Send Reset Link button displays loading and disabled states.
- Successful request shows the confirmation state.
- Resend action has a visible cooldown state.
- Back to Sign In returns to AUTH-001.
- Use accessible feedback messages and keyboard-friendly controls.

## 6. Product and Authentication Constraints

- Password recovery uses the registered account email address.
- Do not add phone-number recovery, SMS OTP, or security questions.
- Do not reveal whether an email address belongs to an existing account.
- Do not expose password-reset tokens or internal security information.
- Do not invent email delivery guarantees or response times.
- Email sending is not currently active because EthioConnect does not yet have a verified sending domain.
- Design the interface for the future password-reset workflow, but clearly treat email delivery as unavailable in the current implementation.
- Do not claim that a reset email was actually sent in a prototype.
- Do not introduce new authentication providers.

## 7. Deliverables

Create responsive **AUTH-004: Forgot Password** screens for desktop, tablet, and mobile.

Include:
- Empty form.
- Validation feedback.
- Loading state.
- Request accepted state.
- Failure state.
- Resend cooldown variation.

Reuse the established EthioConnect authentication design system.

Do not generate AUTH-005 or any other page yet.