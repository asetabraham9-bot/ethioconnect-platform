# AUTH-003: EthioConnect Organization Registration

Design the responsive **Organization Registration page** for EthioConnect.

## 1. Design Context

Use the existing:
- @EthioConnect — Design System
- @AUTH-001: Login
- @AUTH-002: Participant Registration
- Existing public and authentication components.

Reuse the simplified authentication header, form controls, buttons, typography, colors, spacing, and feedback patterns.

Maintain the same authentication visual language while adapting the layout for organization registration.

Do not redesign the brand identity.

## 2. Page Objective

Allow an organization representative to create an EthioConnect user account and register a new organization profile.

The organization must subsequently complete its profile and submit a separate verification application.

Creating an organization does not automatically grant verified status or permission to publish events.

## 3. Page Structure

### A. Authentication Header

Reuse the simplified authentication header:
- EthioConnect logo.
- Back to Home link.
- Sign In link.

### B. Registration Introduction

Heading:

**Bring Your Organization to EthioConnect**

Supporting text:

Create an account, establish your organization's profile, and connect your organization with people looking for learning and event opportunities.

Include a short explanation:

After registration, complete your organization profile and submit it for platform verification. Publishing events becomes available after verification and the required permissions.

### C. Registration Layout

Use a balanced desktop layout.

**Left branding/information panel:**

Heading: **Grow Your Organization's Reach**

Show three benefits:
- Establish a public organizational presence.
- Publish training programs and events after verification.
- Manage registrations and participants in one place.

Include a simple visual representing institutional collaboration or organizational growth.

**Right registration panel:**

Heading: **Register Your Organization**

Supporting text: Enter the representative's account details and your organization's basic information.

### D. Registration Form

Divide the form into two clearly labeled sections.

#### Section 1: Account Representative

Fields:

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

#### Section 2: Organization Information

Fields:

5. Organization Name
   - Required.
   - Placeholder: Enter the official organization name.

6. Organization Category
   - Required dropdown.
   - Options:
     - University / College
     - Government Institution
     - NGO / Nonprofit
     - Private Training Center
     - Company
     - Community Organization
     - Association
     - Other Legally Established Organization

7. Country
   - Required.
   - Default: Ethiopia.
   - Allow selection if the platform supports other countries.

8. City / Region
   - Required.
   - Placeholder: Enter city or region.

9. Organization Contact Email
   - Optional.
   - Placeholder: Enter an official organization email.

10. Website
    - Optional.
    - Placeholder: https://example.com

#### Terms Agreement

Required checkbox:

I agree to the Terms of Service and Privacy Policy.

Link to PUB-008 and PUB-009.

Primary action:

**Create Organization Account**

### E. Existing Account Link

Display:

Already have an account? **Sign In**

Link to AUTH-001.

### F. Alternative Registration

Include a subtle secondary link:

Register as an individual participant instead.

Link to AUTH-002.

Do not mix participant and organization registration fields in one form.

## 4. Post-Registration Guidance

Include a clear explanatory panel or visual step indicator:

**What Happens Next?**

1. Create Account
   Register the representative's user account and organization profile.

2. Complete Organization Profile
   Add the required organizational details and supporting information.

3. Submit for Verification
   Submit the organization verification application for administrator review.

4. Await Verification
   Track the application status and respond to correction requests if necessary.

Important: This is a guidance component, not a claim that verification happens immediately.

## 5. Registration Feedback States

Include reusable variations for:

- Empty registration form.
- Required-field validation.
- Invalid email.
- Password mismatch.
- Missing organization name.
- Missing organization category.
- Terms agreement missing.
- Submitting/loading.
- Successful account and organization creation.
- Email already registered.
- Organization registration failure.

Show user-friendly feedback without exposing internal implementation details.

## 6. Responsive Requirements

Generate desktop, tablet, and mobile frames.

**Desktop (1440px):**
- Branding and post-registration information on the left.
- Registration form on the right.
- Clear visual separation between account and organization fields.
- Comfortable form width and spacing.

**Tablet (768px):**
- Adapt to a compact two-column or stacked composition.
- Keep all fields readable.
- Ensure the post-registration steps remain understandable.

**Mobile (375px):**
- Single-column layout.
- Form receives visual priority.
- Compact branding and guidance.
- Full-width fields and primary button.
- Category dropdown and terms agreement fit naturally.
- No horizontal overflow.

## 7. Interaction and UX Details

- Password visibility controls.
- Password mismatch feedback.
- Organization category dropdown with clear selected state.
- Optional fields clearly marked.
- Required fields clearly identified.
- Submit button with loading and disabled states.
- Terms agreement validation.
- Clear success and failure feedback.
- Links to AUTH-001, AUTH-002, PUB-008, and PUB-009.

## 8. Product and Authentication Constraints

- EthioConnect uses one user account architecture.
- The registering representative becomes the organization's initial owner.
- Each organization has exactly one owner.
- A user may belong to multiple organizations with separate organization-specific roles.
- Do not add separate organization login credentials.
- Do not allow the representative to select an organization staff role during registration.
- Do not automatically verify an organization after registration.
- Do not allow an unverified organization to publish events, accept registrations, or collect payments.
- Organization verification is a separate workflow managed by platform administrators.
- A returned verification application is corrected and resubmitted as the same application.
- Do not request verification documents in this initial registration form. They belong to the organization profile and verification workflow.
- Do not add national ID, personal address, date of birth, or unrelated personal fields.
- Email verification is not currently active.
- Do not invent additional authentication providers or registration methods.
- Do not imply that account creation succeeded until confirmed by the backend.

## 9. Deliverables

Create responsive **AUTH-003: Organization Registration** screens for desktop, tablet, and mobile.

Include registration validation and feedback states.

Include the post-registration guidance component.

Reuse the established EthioConnect authentication design system.

Do not generate AUTH-004 or any other page yet.