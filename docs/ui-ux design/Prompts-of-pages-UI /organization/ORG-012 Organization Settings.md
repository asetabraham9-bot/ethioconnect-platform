# Prompt: ORG-012 Organization Settings

Design **ORG-012: Organization Settings** for EthioConnect across **Desktop, Tablet, and Mobile**.

## 1. Design context

Continue the existing EthioConnect project. Reuse the established Organization Portal shell, approved light-mode design system, Inter typography, colors, navigation, and reusable components.

Maintain consistency with ORG-001 through ORG-011.

Set **Settings** as the active navigation item.

This page is the central settings overview for an organization. It should provide access to existing organization configuration and clearly distinguish editable organization information from platform-controlled settings.

## 2. Page structure

### A. Page header
- Title: Organization Settings
- Description: Review organization configuration and manage workspace information.
- Existing organization switcher and profile controls.

### B. General organization information
Display a summary of:
- Organization name
- Organization category
- Organization contact email
- Organization location
- Organization verification status

Include an **Edit Organization Profile** action linking to ORG-002.

Do not duplicate the complete organization profile editor here.

### C. Verification settings
Show:
- Current verification status.
- Brief explanation of what the status means.
- Verification application status where applicable.
- A **Manage Verification** action linking to ORG-003.

Preserve the existing verification rules:
- Unverified organizations cannot publish events or collect payments.
- Returned applications are corrected and resubmitted through the existing application.
- Only platform administrators approve or reject verification.

Do not add organization-side verification approval controls.

### D. Workspace defaults
Display platform-controlled defaults as read-only information:

- Currency: ETB
- Timezone: East Africa Time (EAT)
- Payment integration: Chapa
- File storage: Cloudinary

Add a clear **Managed by EthioConnect** label where appropriate.

Do not add controls to change platform-wide currency, timezone, payment provider, or file-storage provider.

### E. Staff and access management
Show:
- Total organization members.
- The five fixed organization roles.
- A brief explanation that roles are organization-specific.
- A **Manage Staff & Members** action linking to ORG-011.

Do not introduce custom roles or permission editing.

### F. Payment configuration
Display a read-only payment configuration overview:
- Payment provider: Chapa
- Currency: ETB
- Verification: Server-side verification required
- Refund policy: Refunds are not supported in the initial version.

Provide a link to ORG-010 Finance & Payments.

Do not display secret credentials, API keys, merchant passwords, or webhook secrets. Do not create editable payment integration credentials or manual payment verification controls.

### G. Settings information and guidance
Include a compact help section explaining:
- Organization profile changes are managed through Organization Profile.
- Verification changes are managed through Organization Verification.
- Membership and roles are managed through Staff & Members.
- Payment activity is reviewed through Finance & Payments.

Use contextual links to the corresponding pages.

## 3. Role-based access

Include an interactive role previewer for all five roles.

- **Owner:** Full access to the organization settings overview and available organization management links.
- **Administrator:** Access to organization settings and relevant management links, subject to existing permissions.
- **Event Manager:** Read-only overview or restricted access to administrative settings.
- **Finance Manager:** Access to payment-related information and Finance & Payments, but not staff management.
- **Participant Coordinator:** Restricted access to administrative settings.

Do not invent new permissions. Keep all actions consistent with the established role model.

## 4. Interaction and states

Include:
- Organization information loading state.
- Settings overview populated with illustrative data.
- Missing or incomplete organization information.
- Verification pending, verified, returned for correction, and rejected states.
- Restricted access state.
- Navigation actions to the relevant management pages.

This is primarily an overview and navigation page. Do not invent unsupported settings toggles, notification preferences, organization deletion, account deactivation, or ownership-transfer workflows.

## 5. Responsive behavior

Generate all three frames.

### Desktop
- Full Organization Portal sidebar.
- Organized settings sections using clear cards or grouped panels.
- Comfortable spacing and readable status indicators.

### Tablet
- Existing collapsible Organization Portal navigation.
- Responsive two-column or single-column settings sections.
- Clear separation between settings categories.

### Mobile
- Existing mobile Organization Portal navigation.
- Single-column settings layout.
- Readable organization information and status indicators.
- Full-width contextual navigation actions.
- Touch-friendly controls.

## 6. Visual requirements

- Maintain the existing Organization Portal design system.
- Use clear section headings and concise descriptions.
- Distinguish editable organization information from read-only platform defaults.
- Use consistent status badges and Lucide-style icons.
- Avoid unnecessary dashboard charts or decorative elements.
- Ensure accessibility, contrast, and responsive usability.

## 7. Final output

Create:

- **@ORG-012: Organization Settings (Desktop)**
- **@ORG-012: Organization Settings (Tablet)**
- **@ORG-012: Organization Settings (Mobile)**

All three frames must represent the same settings workspace with responsive adaptations.

Preserve existing EthioConnect requirements, role boundaries, and business rules. Do not redesign the shared Organization Portal shell or introduce unapproved functionality.