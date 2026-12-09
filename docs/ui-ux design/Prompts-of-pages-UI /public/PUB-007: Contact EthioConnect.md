# PUB-007: EthioConnect Contact Page

Design the **Contact EthioConnect** public information page.

## 1. Design Context

Use the existing:
- @EthioConnect — Design System
- @PUB-001: Public Homepage
- @PUB-002: Public Event Discovery
- @PUB-003: Public Event Details
- @PUB-004: Public Organization Directory
- @PUB-005: Public Organization Profile
- @PUB-006: About EthioConnect

Reuse the exact public header, footer, typography, colors, buttons, form controls, cards, spacing, and component styles.

The Contact navigation item should appear active.

Do not redesign the shared visual language.

## 2. Page Objective

Provide visitors with a clear way to submit general inquiries about EthioConnect.

The page should communicate how to contact the platform without inventing email addresses, telephone numbers, office locations, or support channels.

## 3. Page Structure

### A. Public Header

Reuse the existing public header.

Highlight Contact as the active navigation item.

### B. Page Introduction

Heading:

**Get in Touch**

Supporting text:

Have a question about EthioConnect? Send us a message and tell us how we can help.

Use a welcoming but professional layout.

### C. Contact Form

Create a clean contact form card with these fields:

- Full Name (required)
- Email Address (required)
- Subject (required)
- Inquiry Type (required dropdown):
  - General Inquiry
  - Participant Support
  - Organization Support
  - Partnership Inquiry
  - Technical Issue
  - Other
- Message (required multiline textarea)

Primary action: **Send Message**

Include:
- Required-field indicators.
- Appropriate labels and placeholders.
- Clear validation error states.
- Disabled/loading submission state.
- Submission success feedback.
- Submission failure feedback.
- Helpful validation messages.

The form should feel accessible and easy to complete.

### D. Contact Information

Create a secondary section titled:

**Other Ways to Connect**

Display only channels that are actually provided or configured.

For the design preview, use clearly marked placeholders such as:
- Official Email: [Official email to be configured]
- Website: EthioConnect public website (domain to be configured)

Do not invent actual email addresses, telephone numbers, social media accounts, or physical office addresses.

Do not present placeholders as active contact channels.

### E. Frequently Asked Questions

Add a compact section titled:

**Common Questions**

Include three illustrative questions with short answers:

1. How can I discover events?
   Browse published opportunities through the Explore Events page.

2. How can my organization publish events?
   Register an organization, complete its profile, and submit it for verification. Event publishing becomes available after verification and the required permissions.

3. Do I need an account to browse events?
   No. Visitors can browse public events and organization profiles without signing in. Participant authentication is required to register.

Include a link to Explore Events and relevant registration entry points where appropriate.

### F. Footer

Reuse the exact public footer.

## 4. Responsive Requirements

Generate desktop, tablet, and mobile frames.

**Desktop (1440px):**
- Balanced two-column composition.
- Contact form as the main content.
- Secondary contact information and FAQs in a complementary column or lower section.
- Comfortable form width.

**Tablet (768px):**
- Adapt the form and supporting content to a balanced layout.
- Avoid narrow input fields.
- Keep the page visually organized.

**Mobile (375px):**
- Single-column layout.
- Full-width form fields.
- Comfortable spacing between fields.
- Full-width or appropriately sized submit button.
- FAQs stacked vertically.
- No horizontal overflow.

## 5. Interaction and UX Details

Show visual states for:
- Empty form.
- Invalid form.
- Submitting.
- Successful submission.
- Failed submission.

Use consistent focus, hover, disabled, and error states.

Make labels, validation messages, and form controls accessible.

## 6. Product Rules and Constraints

- This is a public contact interface, not an authenticated dashboard.
- Do not invent active contact details or imply that a placeholder is operational.
- Do not add live chat, ticket tracking, file attachments, or support-agent availability unless explicitly approved.
- Do not promise a response time or service-level agreement.
- Do not display private user information.
- Use illustrative content only.
- Form submission must not falsely imply a message was sent when no backend service is connected. Treat the screen as a design prototype with clearly defined submission states.

## 7. Deliverables

Create responsive **PUB-007: Contact EthioConnect** screens for desktop, tablet, and mobile.

Include empty, validation, submitting, success, and failure state variations.

Reuse the established EthioConnect public design system.

Do not generate PUB-008 or any authentication screens yet.