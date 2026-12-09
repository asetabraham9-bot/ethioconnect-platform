# AUTH-002: EthioConnect Participant Registration

Design the responsive **Participant Registration page** for EthioConnect.

## 1. Design Context

Use the existing:
- @EthioConnect — Design System
- @AUTH-001: Login
- Existing public and authentication components.

Maintain the established brand identity, typography, colors, form controls, buttons, spacing, and feedback patterns.

Reuse the simplified authentication header from AUTH-001.

Do not create a new visual identity.

## 2. Page Objective

Allow an individual to create a standard EthioConnect user account to discover events, register for opportunities, manage tickets, and receive platform notifications.

This is individual participant registration, not organization registration.

## 3. Page Structure

### A. Authentication Header

Reuse the simplified authentication header:
- EthioConnect logo.
- Back to Home link.
- Sign In link.

### B. Registration Layout

Use a balanced two-column desktop layout.

**Left branding panel:**

Heading:

**Join EthioConnect**

Supporting text:

Create your account and start discovering learning opportunities, training programs, workshops, and events across Ethiopia.

Include three benefit points:
- Explore opportunities from verified organizations.
- Manage your event registrations and tickets.
- Stay informed about important event updates.

Use a relevant, professional community or learning visual.

**Right registration panel:**

Heading: **Create Participant Account**

Supporting text: Enter your details to get started.

### C. Registration Form

Include the following fields:

1. Full Name
   - Required.
   - Placeholder: Enter your full name.

2. Email Address
   - Required.
   - Placeholder: Enter your email address.

3. Password
   - Required.
   - Password visibility toggle.
   - Clear password guidance.

4. Confirm Password
   - Required.
   - Password visibility toggle.
   - Must match Password.

5. Terms of Service agreement
   - Required checkbox.
   - Text: I agree to the Terms of Service and Privacy Policy.
   - Terms of Service and Privacy Policy must be clickable links to PUB-008 and PUB-009.

Primary action: **Create Account**

### D. OAuth Registration

Include a divider:

**Or continue with**

Provide:
- Continue with Google.
- Continue with GitHub.

OAuth registration must follow the same single-account architecture as local registration.

### E. Existing Account Link

Display:

Already have an account? **Sign In**

Link to AUTH-001.

## 4. Form Validation and Feedback States

Include reusable visual variations for:

- Empty registration form.
- Required-field validation.
- Invalid email format.
- Password too short or invalid.
- Password mismatch.
- Terms agreement missing.
- Submitting/loading.
- Successful account creation.
- Email already registered.
- Registration failure.

Provide clear, user-friendly messages.

Do not expose internal database or authentication implementation details.

## 5. Responsive Requirements

Generate desktop, tablet, and mobile frames.

**Desktop (1440px):**
- Branding panel on the left.
- Registration form on the right.
- Comfortable form width.
- Clear spacing between form fields.

**Tablet (768px):**
- Adapt to compact two-column or stacked composition.
- Keep all form fields readable.
- Avoid excessive vertical or horizontal density.

**Mobile (375px):**
- Single-column layout.
- Registration form receives priority.
- Compact branding panel.
- Full-width fields and primary button.
- OAuth buttons remain easy to tap.
- Terms agreement wraps naturally.
- No horizontal overflow.

## 6. Interaction and UX Details

- Password visibility controls work visually.
- Password guidance appears near the password field.
- Confirm Password displays a clear mismatch state.
- Terms checkbox is clearly required.
- Submit button shows loading and disabled states.
- Error feedback appears near the relevant fields.
- Success feedback is clear.
- Sign In links to AUTH-001.
- Legal links open PUB-008 and PUB-009.

## 7. Product and Authentication Constraints

- Participant registration creates one standard EthioConnect user account.
- Do not add a separate participant account type or role-selection screen.
- Organization registration is a separate registration journey handled by AUTH-003.
- Do not add phone-number registration or OTP authentication.
- Email verification is not currently active because the platform does not yet have a verified sending domain.
- Do not display a mandatory email verification step.
- Keep the architecture future-ready for email verification without presenting it as an active feature.
- Do not invent profile fields such as date of birth, gender, national ID, or physical address.
- Google and GitHub are supported OAuth providers.
- Do not imply successful account creation when the backend has not confirmed it.

## 8. Deliverables

Create responsive **AUTH-002: Participant Registration** screens for desktop, tablet, and mobile.

Include reusable validation, loading, and success state variations.

Reuse the established EthioConnect authentication design system.

Do not generate AUTH-003 or any other page yet.