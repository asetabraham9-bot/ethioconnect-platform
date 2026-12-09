# Prompt: ORG-011 Organization Staff & Members Management

Design **ORG-011: Organization Staff & Members Management** for EthioConnect across **Desktop, Tablet, and Mobile**.

## 1. Product and design context

Continue the existing EthioConnect project. Reuse the established **Organization Portal shell**, approved light-mode design system, Inter typography, color palette, reusable components, navigation, and responsive behavior.

Maintain visual consistency with ORG-001 through ORG-010.

Set **Staff & Members** as the active navigation item.

This workspace allows authorized organization administrators to manage staff membership and assign the five predefined organization roles.

## 2. Organization membership and role rules

EthioConnect supports five fixed organization roles:

1. **Owner**
   - Single owner of the organization.
   - Has full organization-level authority.
2. **Administrator**
   - Manages organization operations and staff membership.
3. **Event Manager**
   - Manages events, registrations, attendance, and announcements.
4. **Finance Manager**
   - Accesses organization finance and payment information.
5. **Participant Coordinator**
   - Manages participant and registration coordination.

Important rules:

- Each organization has exactly one owner.
- A user may belong to multiple organizations, with a separate role in each organization.
- Roles are assigned per organization membership, not globally to the user's account.
- Do not introduce custom roles or custom permissions.
- Only the Owner and Administrator can manage staff membership.
- Do not allow an Administrator to assign or transfer the Owner role.
- Never allow the organization to end up without an Owner.
- Do not imply that changing a role affects the user's membership in other organizations.

## 3. Page structure

### A. Page header

- Title: **Staff & Members**
- Description: Manage organization access, invitations, and staff responsibilities.
- Existing organization switcher and profile controls.
- Primary action: **Invite Member**.

Show a small informational notice explaining that each staff member receives a fixed role within this organization.

### B. Membership summary cards

Create four summary cards:

1. **Total Members**
2. **Active Members**
3. **Pending Invitations**
4. **Available Roles**

Use clearly illustrative sample data. Do not imply that the figures represent real organization membership.

### C. Members list

Create a searchable and filterable members table.

Suggested columns:

- Member
- Email
- Organization Role
- Membership Status
- Date Added
- Last Active
- Actions

Provide:
- Search by member name or email.
- Filter by role.
- Filter by membership status.
- Sorting by name and date added.
- Pagination or load-more behavior.

Use clear role badges and accessible status indicators.

Include the Owner as a distinct member with a visible **Owner** badge. Do not display an action that allows an Administrator to modify or remove the Owner.

### D. Invite Member workflow

The **Invite Member** action opens a well-designed modal or side drawer.

Include:
- Email address.
- Role selection.
- Short explanation of the selected role's responsibilities.
- Invitation review step.
- Send Invitation button.

Available roles for invitations:
- Administrator
- Event Manager
- Finance Manager
- Participant Coordinator

The Owner role must not be available in the invitation role selector.

Show:
- Required-field validation.
- Invalid email feedback.
- Existing-member feedback.
- Pending-invitation feedback.
- Sending state.
- Invitation sent confirmation.
- Invitation failure and retry state.

Do not invent a guaranteed invitation-delivery channel or imply that email delivery is currently active. Present invitation delivery as a future-ready workflow if necessary.

### E. Pending invitations

Include a section or tab for pending invitations.

Display:
- Invited email.
- Assigned role.
- Invitation date.
- Invitation status.
- Available management action.

Provide an illustrative **Cancel Invitation** action with a confirmation dialog.

Do not invent invitation expiration rules or claim that invitations have been delivered or accepted unless represented as sample preview states.

### F. Member details

Selecting a member opens a detail drawer on desktop/tablet or a full-screen detail view on mobile.

Display:
- Profile photo or initials fallback.
- Name and email.
- Organization-specific role.
- Membership status.
- Date joined.
- Available management actions based on the current user's role.

Keep this focused on organization membership. Do not expose private information from other organizations.

### G. Change member role

Authorized Owner or Administrator users can initiate a role change for eligible members.

Include:
- Current role.
- New role selector.
- Brief permission summary for the proposed role.
- Review-before-confirmation step.
- Clear success and failure feedback.

Rules:
- Only the five predefined roles are valid.
- Do not assign the Owner role through ordinary role editing.
- An Administrator cannot change the Owner's role.
- Changes apply only to the selected organization's membership.
- Show a confirmation before applying a role change.

### H. Remove member

Provide a **Remove Member** action for eligible memberships.

Before removal:
- Show the member's identity and current role.
- Explain that the user will lose access to this organization's workspace.
- Require explicit confirmation.
- Show success and failure feedback.

Do not delete the user's EthioConnect account or remove their membership in other organizations.

Protect the single-owner rule. Never allow removal of the Owner through the ordinary member-removal workflow.

## 4. Role-based access behavior

Include an interactive role previewer for all five organization roles.

Expected behavior:

- **Owner:** Full membership management.
- **Administrator:** Can invite, update eligible member roles, and remove eligible members. Cannot assign, modify, or remove the Owner.
- **Event Manager:** Read-only or access-restricted membership workspace.
- **Finance Manager:** Read-only or access-restricted membership workspace.
- **Participant Coordinator:** Read-only or access-restricted membership workspace.

The previewer must update visible actions and restrictions when the selected role changes.

Do not create additional organization roles.

## 5. Empty, loading, and error states

Design the following states:

- No members beyond the Owner.
- No pending invitations.
- Search returns no members.
- Member list loading.
- Invitation submission in progress.
- Invitation failed.
- Invitation cancelled.
- Role update successful or failed.
- Member removal successful or failed.
- Restricted access for unauthorized roles.

Keep empty states helpful and concise, with a relevant action when permitted.

## 6. Responsive behavior

Generate all three frames.

### Desktop
- Full Organization Portal sidebar.
- Summary cards in a horizontal layout.
- Search and filters above the members table.
- Member details and role-editing drawers.
- Clear separation between active members and pending invitations.

### Tablet
- Existing collapsible Organization Portal navigation.
- Responsive summary cards.
- Table with sensible column prioritization.
- Drawers adapted to the available width.

### Mobile
- Preserve the established mobile Organization Portal navigation.
- Stack summary cards.
- Use member cards instead of forcing a wide table.
- Keep role and status badges visible.
- Use full-screen member details and invitation forms.
- Ensure actions are accessible and touch-friendly.

## 7. Visual and interaction requirements

- Reuse the existing Organization Portal design system.
- Maintain a professional, clean membership-management interface.
- Use Lucide-style icons consistent with the existing pages.
- Distinguish the Owner role clearly without excessive decoration.
- Use confirmation dialogs for consequential actions.
- Keep permission explanations concise and understandable.
- Provide accessible labels, focus states, and keyboard navigation.
- Maintain consistent spacing, typography, and status colors.

## 8. Final output

Create:

- **@ORG-011: Organization Staff & Members Management (Desktop)**
- **@ORG-011: Organization Staff & Members Management (Tablet)**
- **@ORG-011: Organization Staff & Members Management (Mobile)**

All three frames must represent the same membership workspace with consistent sample data and responsive adaptations.

Preserve all approved EthioConnect business rules. Do not redesign the shared Organization Portal shell or introduce unapproved roles and permissions.