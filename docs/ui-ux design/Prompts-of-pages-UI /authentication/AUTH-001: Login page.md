# AUTH-001: EthioConnect Login Page

Design the responsive **Login page** for EthioConnect.

## 1. Design Context

Use the existing:
- @EthioConnect — Design System
- @PUB-001: Public Homepage
- @PUB-007: Contact EthioConnect
- Existing EthioConnect visual language and reusable components.

Authentication pages should retain the same brand identity while using a focused, distraction-free authentication layout.

Do not create a separate visual identity.

## 2. Page Objective

Allow existing EthioConnect users to securely sign in using:

1. Email and password.
2. Google OAuth.
3. GitHub OAuth.

One account can access different areas of the platform according to its assigned roles and permissions.

## 3. Page Structure

### A. Authentication Header

Create a simplified authentication header containing:
- EthioConnect logo.
- Back to Home link.
- Minimal navigation.

Do not use the full public navigation menu.

### B. Login Layout

Create a professional two-column desktop layout.

**Left visual/content panel:**
- EthioConnect branding.
- Heading: **Welcome Back to EthioConnect**
- Supporting text: Sign in to discover opportunities, manage your registrations, or continue managing your organization.
- Relevant visual representing learning, collaboration, or community.
- Three concise benefit points:
  - Discover opportunities.
  - Manage your participation.
  - Connect with organizations.

**Right authentication panel:**

Heading: **Sign In**

Supporting text: Enter your account details to continue.

Include:

1. Email Address
   - Label: Email Address
   - Placeholder: Enter your email address
   - Required.

2. Password
   - Label: Password
   - Placeholder: Enter your password
   - Required.
   - Show/hide password control.

3. Remember Me checkbox.

4. Forgot Password? link.

5. Primary button: **Sign In**

6. Divider: Or continue with

7. Google OAuth button with recognizable Google icon.

8. GitHub OAuth button with recognizable GitHub icon.

9. Registration link:
   Don't have an account? Create one.

### C. Authentication Feedback States

Create reusable visual variations for:

- Default login form.
- Empty required fields.
- Invalid email format.
- Incorrect credentials.
- Account temporarily restricted or unavailable.
- Submitting/loading.
- Successful authentication feedback.

Do not expose sensitive internal authentication or account-security details in error messages.

### D. Additional Navigation

Include:
- Back to Home.
- Create Participant Account.
- Register an Organization.

Keep the two registration entry points visually distinct where appropriate.

## 4. Responsive Requirements

Generate desktop, tablet, and mobile frames.

**Desktop (1440px):**
- Balanced two-column composition.
- Branding/content panel on the left.
- Login card on the right.
- Comfortable form width and spacing.

**Tablet (768px):**
- Adapt to a compact two-column or stacked layout.
- Maintain readable content and comfortable form dimensions.
- Avoid overcrowding.

**Mobile (375px):**
- Single-column layout.
- Authentication form receives visual priority.
- Branding content becomes compact.
- Full-width input fields and primary action.
- OAuth buttons remain easy to tap.
- Avoid horizontal overflow.

## 5. Interaction and UX Details

- Email and password fields have visible focus states.
- Password visibility toggle is accessible.
- Remember Me is a functional-looking checkbox.
- Forgot Password links to AUTH-004.
- Create account links to AUTH-002.
- Organization registration links to AUTH-003.
- OAuth buttons clearly identify their providers.
- Submit button has loading and disabled states.
- Error messages appear near the relevant fields or form.
- Maintain accessible labels, contrast, and keyboard navigation.

## 6. Product and Authentication Constraints

- EthioConnect uses one user account, not separate participant and organization login systems.
- Organization membership and assigned roles determine organization-dashboard permissions.
- Platform administration access is permission-controlled.
- Do not add role selection to the login form.
- Do not add separate login forms for participants, organization staff, and administrators.
- Do not add phone-number authentication or OTP login.
- Do not imply that email verification is currently active.
- Do not invent authentication features outside the approved scope.
- Google and GitHub are OAuth providers, not separate account types.
- Do not expose internal security details in the interface.

## 7. Deliverables

Create responsive **AUTH-001: Login** screens for desktop, tablet, and mobile.

Include reusable form feedback states.

Maintain consistency with the existing EthioConnect design system.

Do not generate AUTH-002 or any other authentication page yet.