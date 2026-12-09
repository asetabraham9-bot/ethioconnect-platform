# Prompt: ADM-006 Platform Settings

Design **ADM-006: Platform Settings** for EthioConnect across Desktop, Tablet, and Mobile.

## 1. Product and design context

Continue the existing EthioConnect project.

Reuse:
- Approved EthioConnect design system.
- Light-mode color palette and Inter typography.
- Existing form controls, cards, navigation, status badges, and modal components.
- Administration Portal shell established in ADM-001.

Set **Platform Settings** as the active navigation item.

All platform administrators have equal privileges. Do not introduce additional administrator roles.

This workspace provides a controlled overview of platform-wide configuration. Keep settings focused on currently approved product decisions and avoid inventing complex administration capabilities.

## 2. Page header

Title: **Platform Settings**

Description: Manage essential platform-wide configuration and review integration readiness.

Display a compact information banner:

"Changes to platform configuration may affect the entire EthioConnect platform. Review settings carefully before saving."

Include a visible indication of whether the displayed configuration is illustrative or active.

## 3. Settings navigation

Organize the workspace into the following sections:

1. General Settings
2. Regional Settings
3. Registration & Events
4. Payment Configuration
5. File Storage
6. AI Features
7. Integration Status

Use tabs, a left-side settings menu, or another clear navigation pattern appropriate to each viewport.

## 4. General Settings

Display editable general platform information:

- Platform name: EthioConnect.
- Platform description.
- Platform logo preview.
- Public platform URL.
- Platform contact email.

Use clearly labeled fields and an explicit Save Changes action.

The public platform URL and contact email should be presented as configuration values, not assumed to be operational or verified.

Do not introduce user-management or administrator-role settings here.

## 5. Regional Settings

Display the approved regional defaults:

- Default currency: ETB (Ethiopian Birr).
- Default timezone: Africa/Addis_Ababa (EAT).
- Date display format.
- Time display format.

ETB and Africa/Addis_Ababa should be shown as the initial platform defaults.

Do not introduce multi-currency payment support.

## 6. Registration and Event Defaults

Display platform-level defaults and policies:

- Initial payment currency: ETB.
- Supported event formats: Physical, Online, Hybrid.
- Supported event categories: Training, Workshop, Conference, Seminar, Other.
- Registration reservation duration: fixed by platform policy.
- Registration capacity enforcement: enabled.
- Individual participant registration: enabled.
- Organization verification required before event publication: enabled.
- QR ticket generation for confirmed registrations: enabled.
- Event-level attendance check-in: enabled.

Distinguish fixed platform rules from configurable defaults.

Do not make approved business rules appear freely editable. For fixed rules, use read-only values with a "Platform policy" label.

Do not add refund settings, custom permission configuration, or new registration workflows.

## 7. Payment Configuration

Create a dedicated payment integration card for **Chapa**.

Display:
- Provider: Chapa.
- Initial currency: ETB.
- Integration status: Not configured / Configuration required, if no verified connection exists.
- Supported payment methods: dependent on the connected Chapa merchant account.
- Server-side payment verification: Required.
- Webhook verification: Required.
- Idempotent payment event processing: Required.

Include masked credential placeholders only, such as:
- Secret key: Not configured.
- Webhook secret: Not configured.

Never display real credentials or request the user to enter secrets into a visible preview.

Provide a read-only integration status and a clearly labeled "Configuration managed securely by the deployment environment" notice.

Do not implement:
- Manual payment confirmation.
- Refund controls.
- Direct payment status editing.
- A simulated live payment connection.

## 8. File Storage Configuration

Create a Cloudinary integration card.

Display:
- Provider: Cloudinary.
- Integration status: Not configured / Configuration required, if no verified connection exists.
- Public media storage: Organization logos and published event images.
- Private document storage: Organization verification documents.
- Upload authorization: Server-side.
- Database storage: File metadata and Cloudinary identifiers, not file binaries.

Show the provisional upload limits:

- Organization logos and event images: 5 MB.
- Verification documents: 10 MB.

Show supported formats:

- Images: JPG, JPEG, PNG, WebP.
- Verification documents: PDF, JPG, JPEG, PNG.
- SVG: Not supported initially.

Label these limits as provisional implementation defaults, not final deployment guarantees.

Do not expose API secrets or create an unrestricted file-management interface.

## 9. AI Features

Create a platform AI configuration overview with three approved features:

1. Event Description Assistant
2. Event Discovery Assistant
3. Platform and Event FAQ Assistant

For each feature, display:
- Feature name.
- Purpose.
- Enabled / Disabled preview state.
- Configuration status.
- Usage and cost-control notice.

Important policies:

- AI-generated event descriptions require human review before publication.
- Event discovery must retrieve actual published events.
- FAQ answers must use approved platform documentation and event information.
- AI must not invent event availability, registration status, or payment status.
- AI must not expose private participant or organization data.

The AI provider and model have not yet been selected. Display:

"AI provider configuration pending."

Do not invent API keys, provider names, model names, or actual usage statistics.

## 10. Integration Status

Provide a concise integration overview with cards for:

- Neon PostgreSQL
- Cloudinary
- Chapa
- Resend
- Socket.IO
- AI Provider

Display an illustrative status for each:

- Database: Configuration managed by deployment environment.
- Cloudinary: Configuration pending.
- Chapa: Configuration pending.
- Resend: Deferred, sending domain not yet verified.
- Socket.IO: Integration planned for real-time notifications and dashboard updates.
- AI Provider: Provider selection pending.

Use clear statuses such as Configured, Pending, Deferred, and Planned.

Do not claim that an integration is connected or operational unless verified.

Do not display connection strings, secrets, access tokens, or private configuration values.

## 11. Saving and interaction behavior

Include:
- Save Changes for editable general settings.
- Reset Unsaved Changes.
- Unsaved-changes confirmation dialog.
- Success and validation feedback states.
- Read-only indicators for fixed business rules.
- Confirmation before changing editable platform-wide values.

Use realistic preview interactions, but do not imply that changes have actually been saved to a backend.

## 12. Responsive behavior

### Desktop
- Full Administration Portal sidebar.
- Settings navigation on the left.
- Main settings content on the right.
- Integration cards arranged in a balanced grid.

### Tablet
- Collapsible Administration Portal navigation.
- Compact settings navigation.
- Responsive form and integration layouts.

### Mobile
- Compact Administration Portal navigation.
- Settings sections displayed as stacked cards or accessible tabs.
- Full-width form fields and save actions.
- Integration cards stacked vertically.
- Touch-friendly controls and dialogs.

## 13. Visual and accessibility requirements

- Professional, clean platform administration interface.
- Consistent with ADM-001 through ADM-005.
- Clear distinction between editable configuration, fixed platform policies, and integration status.
- Use restrained status badges and helpful descriptions.
- Keep security-sensitive information masked or absent.
- Maintain accessible contrast, keyboard navigation, and clear form labels.
- Avoid excessive charts and decorative elements.

## 14. Final output

Create:

- **@ADM-006: Platform Settings (Desktop)**
- **@ADM-006: Platform Settings (Tablet)**
- **@ADM-006: Platform Settings (Mobile)**

All three frames must represent the same settings workspace and configuration, adapted to their viewport sizes.

Preserve the approved EthioConnect product requirements. Do not introduce unapproved platform capabilities, expose credentials, or imply integrations are operational without verification.