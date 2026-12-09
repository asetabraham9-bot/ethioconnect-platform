# Prompt: ORG-010 Organization Finance & Payments

Design **ORG-010: Organization Finance & Payments** for EthioConnect across **Desktop, Tablet, and Mobile**.

## 1. Product and design context

Continue the existing EthioConnect project. Reuse the established **Organization Portal shell**, approved light-mode design system, Inter typography, colors, reusable components, status badges, and responsive behavior.

Keep the organization switcher, profile controls, sidebar/navigation structure, and page styling consistent with ORG-001 through ORG-009.

Set **Finance** as the active navigation item.

This is an organization finance workspace for reviewing event-related payment activity. It must communicate financial information clearly while respecting server-controlled payment verification.

## 2. Access and role permissions

Support the five existing organization roles:

- **Owner:** Full organization finance visibility.
- **Administrator:** Organization finance visibility.
- **Finance Manager:** Primary finance workspace access, including transaction review and reconciliation visibility.
- **Event Manager:** No financial management actions.
- **Participant Coordinator:** No financial management actions.

Include an interactive role previewer. When a restricted role is selected, show a clear access-restricted state rather than exposing financial records.

Do not introduce new roles or custom permissions.

## 3. Page structure

### A. Page header

- Title: **Finance & Payments**
- Short description: Review event payments and monitor transaction verification.
- Organization context from the existing organization switcher.
- Clear currency indicator: **ETB**.
- A last-updated indicator using an illustrative timestamp.

### B. Finance summary cards

Create four summary cards:

1. **Successful Payments:** Total amount from verified successful payments only.
2. **Pending Payments:** Amount currently awaiting payment verification or completion.
3. **Failed Payments:** Count of failed transactions.
4. **Total Transactions:** Number of payment transactions across the selected filters.

Use clearly illustrative figures and label them as sample data. Never include pending or failed payments in successful revenue.

### C. Revenue overview

Add a clean, readable revenue visualization showing successful payment totals over time.

Include:
- Date-range filter.
- Event filter.
- ETB formatting.
- Empty state when no verified payments exist.
- A clear distinction between successful revenue and pending payment amounts.

Use sample data only for the design preview. Do not imply that the organization has actual revenue.

### D. Transaction management

Create a searchable, filterable transaction table.

Suggested columns:
- Participant
- Event
- Amount (ETB)
- Payment Reference
- Payment Provider
- Payment Status
- Transaction Date
- Verification Date
- Action

Provide:
- Search by participant name, event name, or payment reference.
- Filter by event.
- Filter by payment status.
- Filter by date range.
- Sorting by date and amount.
- Pagination or a responsive load-more pattern.

Payment status must be visually distinct:

- **Successful:** Confirmed through server-side provider verification.
- **Pending:** Awaiting payment completion or verification.
- **Failed:** Payment failed.
- **Expired:** Payment reservation or checkout expired without a confirmed payment.

Use appropriate status badges and accessible colors.

### E. Transaction details

Selecting a transaction opens a detail drawer on desktop/tablet or a suitable full-screen detail view on mobile.

Display:
- Participant and event information.
- Amount and currency.
- Payment reference.
- Provider.
- Transaction creation time.
- Payment verification time, when available.
- Current payment status.
- Relevant verification or failure information when available.

Make it clear that payment status is controlled by the platform's server-side verification process.

Do not expose provider secrets, credentials, or sensitive payment information.

### F. Payment reconciliation

Include a reconciliation section that helps finance staff understand payment states.

Show categories such as:
- Verified successful transactions.
- Pending verification.
- Failed or expired transactions.
- Transactions requiring platform-side reconciliation.

Provide clear explanatory text for each category.

**Important:** Reconciliation is visibility and review, not a manual payment approval system. Organization staff must never be able to mark a transaction as paid or change its amount or verification result.

### G. Export and reporting

Include a restrained **Export Transactions** action as a visual preview of a future report-export capability.

Do not imply that an actual export has been generated or that a file exists.

## 4. Non-negotiable business rules

- EthioConnect uses **Chapa** as the selected payment integration.
- Initial payment currency is **ETB**.
- Actual payment methods depend on the organization's configured and enabled Chapa merchant account. Do not promise that every payment method is available.
- Payment success requires server-side verification.
- A browser redirect or participant-provided screenshot is never sufficient proof of payment.
- Verify the amount and currency against the expected transaction.
- Payment webhook processing must be authenticated and idempotent.
- Pending transactions are not successful revenue.
- Failed and expired transactions do not count as confirmed paid registrations.
- Organization finance users cannot manually mark payments as successful, modify transaction amounts, or override provider verification.
- Refunds are not supported in the initial version. Do not create refund actions or imply that refunds are available.
- Use ETB for monetary values and East Africa Time (EAT) for displayed timestamps.
- Do not invent real financial records or claim that sample figures are actual organization revenue.

## 5. Responsive behavior

Generate all three frames:

### Desktop
- Full Organization Portal sidebar.
- Summary cards in a horizontal grid.
- Revenue overview and transaction table with comfortable spacing.
- Transaction detail drawer.

### Tablet
- Existing collapsible Organization Portal navigation.
- Responsive summary cards.
- Revenue visualization adapted to available width.
- Transaction table with sensible column prioritization or a structured card alternative.

### Mobile
- Preserve the established mobile Organization Portal navigation.
- Stack summary cards and filters.
- Use a readable transaction list/card layout instead of forcing a wide desktop table.
- Provide an accessible full-screen transaction detail view.
- Ensure buttons, filters, and touch targets remain usable.

## 6. Interactive preview states

Include a compact interactive previewer for these scenarios:

1. Finance workspace with sample transactions.
2. No transactions available.
3. Pending payment verification.
4. Failed and expired transactions.
5. Transaction details open.
6. Reconciliation requiring platform-side review.
7. Restricted access for Event Manager and Participant Coordinator.

Changing the selected state or role should visibly update the relevant interface.

## 7. Visual quality requirements

- Maintain the existing EthioConnect Organization Portal design language.
- Use a professional, trustworthy financial dashboard aesthetic.
- Prioritize readable monetary values and clear payment statuses.
- Use restrained charts, borders, shadows, and spacing.
- Avoid excessive colors, decorative illustrations, or unnecessary dashboard widgets.
- Use Lucide-style icons consistent with the existing system.
- Ensure accessibility, contrast, and responsive usability.

## 8. Final output

Create:
- **@ORG-010: Organization Finance & Payments (Desktop)**
- **@ORG-010: Organization Finance & Payments (Tablet)**
- **@ORG-010: Organization Finance & Payments (Mobile)**

The three frames must represent the same finance workspace and consistent sample data, with responsive adaptations rather than three unrelated designs.

Preserve all approved EthioConnect business rules and existing Organization Portal components. Do not redesign the shared application shell.