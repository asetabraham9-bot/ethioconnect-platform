# EC-AD-003: Payment Integration Design

**Project:** EthioConnect  
**Document:** Payment Integration Design  
**Document ID:** EC-AD-003  
**Version:** 0.1  
**Status:** Initial Design  
**Parent Document:** `architecture.md`  
**Related Documents:**
- `requirements-resolution.md`
- `database-erd.md`
- `database-logical-erd.md`
- `database-dictionary.md`
- `database-constraints-and-indexes.md`
- `database-state-transitions.md`
- `authentication-design.md`
- `authorization-design.md`

---

## 1. Purpose

This document defines how EthioConnect integrates with Chapa to process paid event and training registrations.

It establishes the payment architecture, transaction lifecycle, seat reservation behavior, payment verification, webhook handling, failure recovery, security requirements, and testing strategy.

The integration must ensure that:

- Participants can securely pay for events and training programs.
- Organizations can monitor payment and registration statuses.
- A registration is confirmed only after successful server-side payment verification.
- Event capacity is protected against concurrent registration attempts.
- Duplicate or delayed payment notifications cannot create duplicate confirmations.
- Payment records remain available for financial tracking and reconciliation.

## 2. Scope

### 2.1 Included

- Chapa hosted checkout integration.
- ETB as the initial payment currency.
- Paid event and training registration.
- Temporary seat reservations.
- Payment initialization and verification.
- Webhook authentication and processing.
- Payment retries.
- Payment failure and expiration handling.
- Late payment reconciliation.
- Organization financial reporting.
- Payment notifications.
- Secure payment records and transaction references.

### 2.2 Excluded from Initial Release

- Participant refunds.
- Organization payouts and revenue distribution.
- Multiple payment gateway providers.
- Subscription billing.
- Recurring payments.
- Automatic organization revenue settlements.
- Complex financial accounting and taxation.

The payment architecture should allow another provider to be introduced later without rewriting the registration business logic.

## 3. Payment Provider

**Selected provider:** Chapa

**Integration approach:** Server-to-server API integration with Chapa hosted checkout.

The backend communicates with Chapa using private API credentials. Participants are redirected to Chapa's hosted checkout to complete payment.

The React frontend must never receive or store Chapa's private API key.

### 3.1 API Version

Use Chapa API v2 as the initial integration target, subject to merchant-account access and sandbox validation.

Relevant endpoints:

| Operation | Method | Endpoint |
|---|---|---|
| Initialize hosted payment | POST | `/v2/payments/hosted` |
| Verify payment | GET | `/v2/payments/{paymentReference}/verify` |

Base URL:

`https://api.chapa.global`

The exact initialization request and response fields must be confirmed against the merchant account's current API documentation during implementation.

### 3.2 Payment Environment

Two environments are required:

- **Test:** Development and integration testing.
- **Live:** Real transactions after production approval.

Test and live credentials must never be mixed.

### 3.3 Currency and Amount

Initial currency: `ETB`.

EthioConnect stores monetary amounts using PostgreSQL `NUMERIC(12,2)`.

The provider integration must convert the stored decimal amount into the integer minor-unit representation expected by the Chapa API.

For example, under the documented v2 convention:

- 100 ETB = 10,000 minor units.
- 250 ETB = 25,000 minor units.

The conversion must use decimal-safe arithmetic, not JavaScript floating-point calculations.

The backend must independently compare the verified provider amount and currency with the original payment attempt.

## 4. High-Level Architecture

The payment integration follows the modular monolith architecture.

```mermaid
flowchart TD
    A["Participant"] --> B["React Frontend"]
    B --> C["Registration API"]
    C --> D["Registration Service"]
    D --> E["Capacity and Reservation Service"]
    D --> F["Payment Service"]
    F --> G["Payment Repository"]
    G --> H[("PostgreSQL")]
    F --> I["Chapa API"]
    I --> J["Hosted Checkout"]
    J --> A

    I --> K["Chapa Webhook"]
    K --> L["Webhook Controller"]
    L --> M["Signature Verification"]
    M --> N["Webhook Processing Service"]
    N --> F
    F --> O["Payment Verification"]
    O --> I
    F --> D
    D --> H
```

### 4.1 Backend Modules

Recommended structure:

```text
server/src/modules/
├── registrations/
│   ├── registration.routes.js
│   ├── registration.controller.js
│   ├── registration.service.js
│   └── registration.repository.js
│
├── payments/
│   ├── payment.routes.js
│   ├── payment.controller.js
│   ├── payment.service.js
│   ├── payment.repository.js
│   ├── payment-verification.service.js
│   └── payment-reconciliation.service.js
│
└── webhooks/
    ├── webhook.routes.js
    ├── webhook.controller.js
    └── webhook.service.js

server/src/integrations/
└── chapa/
    ├── chapa.client.js
    ├── chapa.adapter.js
    ├── chapa.mapper.js
    └── chapa.config.js
```

Responsibilities:

- **Payment Service:** Coordinates payment operations and business rules.
- **Chapa Adapter:** Communicates with Chapa APIs and translates provider responses.
- **Payment Repository:** Reads and writes payment records.
- **Webhook Service:** Authenticates, records, and processes incoming notifications.
- **Verification Service:** Independently verifies provider transactions.
- **Reconciliation Service:** Resolves incomplete, delayed, and inconsistent payment states.

The registration module remains responsible for registration status and capacity allocation. The payment module must not independently confirm registrations.

## 5. Core Payment Entities

The integration uses the existing database entities:

- `EVENT`
- `EVENT_REGISTRATION`
- `SEAT_RESERVATION`
- `PAYMENT_ATTEMPT`
- `PAYMENT_WEBHOOK_EVENT`
- `NOTIFICATION`
- `USER`
- `ORGANIZATION`

### 5.1 Payment Attempt

Each payment attempt represents one attempt by a participant to pay for a registration.

A registration may have multiple payment attempts when previous attempts fail or expire.

Important fields:

| Field | Purpose |
|---|---|
| `id` | Internal payment attempt ID |
| `registration_id` | Associated registration |
| `provider` | CHAPA |
| `provider_reference` | Chapa or merchant reference |
| `provider_transaction_id` | Provider transaction identifier |
| `amount` | Expected payment amount |
| `currency` | Expected currency |
| `status` | Internal payment state |
| `verified_at` | Successful verification timestamp |
| `failure_reason` | Safe failure description |
| `created_at` | Creation timestamp |
| `updated_at` | Last update timestamp |

Recommended additional fields:

- `idempotency_key`
- `checkout_url`, if needed for payment resumption
- `initialization_response_metadata`, restricted to non-secret diagnostic data
- `provider_payment_method`, when available

Never store private API keys or other authentication secrets in payment records.

### 5.2 Payment Webhook Event

Each incoming webhook must be recorded before business processing.

Important fields:

| Field | Purpose |
|---|---|
| `id` | Internal webhook event ID |
| `provider` | CHAPA |
| `provider_event_id` | Provider event identifier, when available |
| `payment_attempt_id` | Associated payment attempt, nullable for unmatched events |
| `event_type` | Provider event type |
| `payload` | Original event data |
| `signature_verified` | Whether authentication succeeded |
| `processing_status` | Processing state |
| `received_at` | Arrival timestamp |
| `processed_at` | Completion timestamp |

Recommended processing states:

- RECEIVED
- PROCESSING
- PROCESSED
- DUPLICATE
- FAILED
- REQUIRES_RECONCILIATION

If Chapa does not supply a stable event ID, generate an internal deduplication fingerprint from stable provider event attributes. Do not assume that every webhook delivery has a unique provider event ID.

## 6. Payment Lifecycle

### 6.1 Paid Registration Flow

```mermaid
sequenceDiagram
    actor P as Participant
    participant F as Frontend
    participant R as Registration Service
    participant D as Database
    participant C as Chapa

    P->>F: Select paid event and register
    F->>R: Submit registration
    R->>D: Validate event and capacity
    R->>D: Create registration and seat reservation
    R->>D: Create payment attempt
    D-->>R: Transaction committed
    R->>C: Initialize hosted payment
    C-->>R: Checkout URL and reference
    R-->>F: Return checkout URL
    F->>P: Redirect to Chapa
    P->>C: Complete payment
    C-->>P: Redirect to return URL
    C->>R: Send webhook notification
    R->>C: Verify payment server-side
    C-->>R: Verified payment details
    R->>D: Confirm payment and registration
    R->>D: Consume seat reservation
    R->>D: Create QR ticket
    R->>D: Create notification
```

### 6.2 Step-by-Step Processing

1. Participant selects an event with a paid registration option.
2. Backend verifies that the event is published and registration is open.
3. Backend validates participant eligibility and registration questions.
4. Backend checks available capacity.
5. Backend creates a registration with `PENDING_PAYMENT`.
6. Backend creates an active temporary seat reservation.
7. Backend creates a payment attempt with `INITIATED` status.
8. Database transaction commits.
9. Payment service initializes checkout with Chapa.
10. Chapa returns a hosted checkout URL and payment reference.
11. Backend stores the provider reference and returns the checkout URL.
12. Participant completes or abandons payment on Chapa.
13. Backend receives a webhook or the participant returns to EthioConnect.
14. Backend independently verifies the payment.
15. Backend validates payment status, amount, currency, and merchant reference.
16. Backend confirms the payment and registration in a database transaction.
17. Backend consumes the reservation and creates one QR ticket.
18. Backend generates an in-app notification.

A participant must not be shown as confirmed merely because the browser returned from checkout.

### 6.3 Initialization Failure

If payment initialization fails:

- Do not mark the registration as confirmed.
- Record the initialization failure.
- Release the active seat reservation when it is safe to establish that no checkout transaction was created.
- Mark the payment attempt appropriately.
- Allow another attempt if registration remains open and the participant is eligible.

If the initialization request times out and the provider may have created a transaction, treat the outcome as uncertain. Reconcile using the same merchant reference or provider lookup where supported before creating another attempt.

## 7. Seat Reservation and Capacity Management

### 7.1 Reservation Rules

Paid registration reserves capacity when checkout begins.

The reservation duration is:

- Fixed by the platform.
- Controlled by platform configuration.
- Not configurable by individual organizations.
- Established after Chapa integration and checkout testing.

### 7.2 Capacity Calculation

For a limited-capacity event:

`Available capacity = Event capacity - Confirmed registrations - Active paid reservations`

Pending free registrations requiring manual approval do not consume capacity.

When an administrator or authorized organization member approves a manual free registration, the backend must recheck capacity and allocate the place transactionally.

### 7.3 Reservation State

```mermaid
stateDiagram-v2
    [*] --> ACTIVE
    ACTIVE --> CONSUMED: Payment verified
    ACTIVE --> EXPIRED: Reservation deadline reached
    ACTIVE --> RELEASED: Payment definitively failed or cancelled
    CONSUMED --> [*]
    EXPIRED --> [*]
    RELEASED --> [*]
```

### 7.4 Reservation Expiration

A scheduled backend process must identify expired active reservations.

For each expired reservation:

1. Lock or transactionally recheck the reservation.
2. Confirm that it has not already been consumed.
3. Mark it `EXPIRED`.
4. Update the associated registration to `EXPIRED` when appropriate.
5. Update the related payment attempt if its outcome is known.
6. Release the reserved capacity.
7. Make the registration eligible for a new attempt only if event rules permit it.

A delayed successful payment must not automatically exceed event capacity.

### 7.5 Concurrency Protection

Capacity checks and reservation creation must occur inside a PostgreSQL transaction using appropriate row-level locking or an equivalent concurrency-safe strategy.

Two simultaneous registration requests must not reserve the same final available place.

The conversion of an active reservation into a confirmed registration must be atomic. Capacity must never be counted twice during this transition.

## 8. Payment Verification

### 8.1 Verification Rule

EthioConnect must verify every payment server-side before confirming a registration.

Verification is required when:

- A participant returns from Chapa checkout.
- A successful webhook arrives.
- A payment is being reconciled.
- An administrator investigates a disputed payment.

### 8.2 Required Validation

The backend must validate:

1. Provider transaction status is successful.
2. Provider reference belongs to the expected payment attempt.
3. Merchant reference matches the stored reference.
4. Verified amount equals the expected amount.
5. Verified currency equals the expected currency.
6. Transaction belongs to the configured merchant environment.
7. Payment attempt has not already been fulfilled.
8. Associated registration and event remain eligible for confirmation.

A successful API operation does not necessarily mean the payment itself succeeded. The provider's actual transaction status must be checked.

### 8.3 Verification Outcomes

| Provider result | EthioConnect action |
|---|---|
| SUCCESS | Validate details and confirm transaction |
| PENDING | Keep payment pending and await another notification or verification |
| FAILED | Record failure |
| CANCELLED | Record cancellation |
| INCOMPLETE | Keep unconfirmed and apply retry/reconciliation rules |
| Unknown or inconsistent | Mark for reconciliation |

The backend must not treat an unrecognized status as successful.

## 9. Webhook Integration

### 9.1 Webhook Endpoint

Proposed endpoint:

`POST /api/webhooks/chapa`

The endpoint is publicly reachable over HTTPS because Chapa must send notifications to it.

It must not require a participant access token.

### 9.2 Webhook Authentication

Use Chapa's configured webhook signature authentication.

For API v2 signature verification:

- Read the exact raw HTTP request body.
- Calculate HMAC-SHA256 using the configured webhook secret.
- Compare the calculated digest with `x-chapa-signature`.
- Use a constant-time comparison.
- Reject missing or invalid signatures.
- Verify the signature before processing event data.

Do not reconstruct the JSON body using `JSON.stringify(req.body)` for signature validation. The original request bytes must be preserved.

Express must configure the webhook route so that raw-body access is available before ordinary JSON parsing changes the request representation.

### 9.3 Webhook Processing

```mermaid
flowchart TD
    A["Receive Chapa webhook"] --> B["Read raw request body"]
    B --> C{"Valid signature?"}
    C -->|No| D["Reject request"]
    C -->|Yes| E["Parse event"]
    E --> F["Record webhook event"]
    F --> G{"Already processed?"}
    G -->|Yes| H["Acknowledge duplicate"]
    G -->|No| I["Locate payment attempt"]
    I --> J{"Payment attempt found?"}
    J -->|No| K["Mark for reconciliation"]
    J -->|Yes| L["Request provider verification"]
    L --> M{"Verified details match?"}
    M -->|No| N["Reject fulfillment and reconcile"]
    M -->|Yes| O["Update payment and registration transactionally"]
    O --> P["Create ticket and notification"]
    P --> Q["Mark webhook processed"]
```

### 9.4 Idempotency

Webhook delivery can occur more than once.

The system must guarantee that processing the same payment event repeatedly produces the same final business outcome.

Controls:

- Unique provider event identifier where available.
- Internal webhook fingerprint when no stable event ID is supplied.
- Unique provider-scoped transaction references.
- Unique QR ticket per registration.
- Unique attendance record per ticket.
- Transactional state checks before confirmation.
- Duplicate processing must not create another ticket or notification.

### 9.5 Acknowledgement

The webhook endpoint should:

1. Authenticate the request.
2. Persist the event or enqueue durable processing.
3. Return an appropriate acknowledgement.
4. Process the business operation safely and idempotently.

If durable storage fails, the endpoint must not falsely acknowledge successful processing.

Long-running provider verification should be handled by a durable background-processing mechanism where appropriate.

## 10. Late and Out-of-Order Payments

A payment may succeed at Chapa after the EthioConnect reservation has expired.

The system must not automatically exceed event capacity.

### 10.1 Late Payment Handling

When a late payment is verified:

1. Confirm that the transaction is genuine.
2. Compare the provider payment details with the original payment attempt.
3. Check whether the event still has available capacity.
4. If capacity is available, transactionally confirm the registration and allocate the place.
5. If capacity is unavailable, mark the payment for manual reconciliation.
6. Notify the appropriate finance or organization administrator.
7. Preserve the payment and registration history.

A payment must never be discarded simply because its reservation expired.

### 10.2 Out-of-Order Notifications

Webhook notifications may arrive after a participant has returned to the application or after another verification request has already processed the payment.

The system must:

- Verify the current provider transaction state.
- Avoid relying on webhook arrival order.
- Reject invalid state regressions.
- Prevent duplicate confirmations.
- Preserve webhook processing history.

### 10.3 Payment Reconciliation

Reconciliation is required when:

- Provider payment succeeds but local registration remains unconfirmed.
- Provider reference cannot be matched.
- Payment amount or currency differs.
- Reservation expired before successful payment was reported.
- Provider verification is temporarily unavailable.
- Duplicate or conflicting payment notifications arrive.
- Initialization outcome is uncertain.

Reconciliation must be traceable through payment records and webhook processing records. It must not require a general-purpose audit-log module.

## 11. Payment Retry

Participants may retry payment when:

- The previous payment attempt definitively failed, expired, or was cancelled.
- The event registration remains open.
- Capacity is available.
- The participant is still eligible.
- No unresolved successful payment exists for the registration.

Each new attempt receives its own payment attempt record and unique merchant reference.

The backend must not allow concurrent active payment attempts to create conflicting reservations for the same registration.

A pending or uncertain attempt must be reconciled before a replacement checkout is initiated.

## 12. Event Cancellation and Participant Cancellation

### 12.1 Participant Cancellation

The approved participant cancellation policy is:

- Cancellation is immediate when permitted by the event's configured deadline.
- Capacity is released after successful cancellation.
- Re-registration is permitted while registration remains open and capacity is available.
- No refunds are processed in the initial release.

Historical payment records must remain accessible.

### 12.2 Organization Event Cancellation

When an organization cancels an event:

- New registrations are blocked immediately.
- Existing participants receive in-app notifications.
- Existing registration and payment records remain accessible.
- Active reservations are released or reconciled safely.
- No refunds are automatically processed in the initial release.

The system must clearly communicate the no-refund policy before payment.

## 13. Payment and Registration State Coordination

Payment and registration have separate lifecycles.

### 13.1 Payment Attempt States

Recommended internal states:

- INITIATED
- PENDING
- SUCCESS
- FAILED
- EXPIRED
- RECONCILIATION_REQUIRED

### 13.2 Registration States Relevant to Paid Events

- PENDING_PAYMENT
- CONFIRMED
- EXPIRED
- CANCELLED

### 13.3 Coordination Rules

| Payment state | Registration outcome |
|---|---|
| INITIATED | PENDING_PAYMENT |
| PENDING | PENDING_PAYMENT |
| SUCCESS and verified | CONFIRMED, if capacity rules permit |
| FAILED | Remains unconfirmed; retry may be allowed |
| EXPIRED | EXPIRED when reservation also expires |
| RECONCILIATION_REQUIRED | Remains unconfirmed pending resolution |

A successful payment attempt does not automatically guarantee registration confirmation. Capacity and eligibility must still be checked.

## 14. Notifications

The payment module must generate persisted in-app notifications for relevant events.

| Event | Recipient |
|---|---|
| Payment successfully verified | Participant |
| Payment failed | Participant |
| Payment requires reconciliation | Authorized finance personnel |
| Registration confirmed | Participant |
| Payment reconciliation resolved | Relevant participant and authorized organization personnel |

Notifications are stored in PostgreSQL and delivered in real time through Socket.IO.

Notification delivery failure must not roll back an already verified payment or confirmed registration.

## 15. Security Requirements

### 15.1 Secret Management

The following values must be stored in backend environment variables:

```env
CHAPA_API_BASE_URL=
CHAPA_SECRET_KEY=
CHAPA_WEBHOOK_SECRET=
CHAPA_RETURN_URL=
CHAPA_CALLBACK_URL=
CHAPA_ENVIRONMENT=
```

Rules:

- Never commit credentials to Git.
- Never expose private keys to React.
- Never include secrets in logs.
- Use separate credentials for test and production.
- Rotate compromised credentials immediately.

### 15.2 API Security

- Require authentication for participant payment operations.
- Verify registration ownership before exposing payment details.
- Enforce organization-specific finance permissions.
- Validate all amounts on the server.
- Never accept client-submitted prices as authoritative.
- Use rate limiting for payment initialization and verification endpoints.
- Use HTTPS for production API and webhook traffic.

### 15.3 Payment Integrity

- Verify payment status directly with Chapa.
- Compare amount and currency.
- Validate merchant references.
- Authenticate webhook notifications.
- Enforce idempotent processing.
- Protect against duplicate and concurrent payment operations.
- Never confirm registration from frontend redirect parameters alone.

### 15.4 Financial Data Access

- Participants can view only their own payment history.
- Finance Managers can access payment information for their organization.
- Organization Owners and Administrators receive financial access according to the approved authorization policy.
- Event Managers and Participant Coordinators must not access restricted payment details.
- Platform administrators retain platform operational access according to the authorization design.

## 16. API Design

Proposed application endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/registrations/:registrationId/payments` | Initialize payment |
| GET | `/api/registrations/:registrationId/payments` | List payment attempts for an authorized registration |
| GET | `/api/payments/:paymentId` | Retrieve authorized payment details |
| POST | `/api/payments/:paymentId/verify` | Request server-side verification |
| POST | `/api/webhooks/chapa` | Receive Chapa webhook |
| GET | `/api/organizations/:organizationId/payments` | Organization payment listing |
| GET | `/api/organizations/:organizationId/financial-reports` | Financial reporting |

These are proposed application routes, not Chapa provider endpoints.

### 16.1 API Response Principles

- Return internal payment IDs, not secret credentials.
- Return checkout URLs only to the authorized participant.
- Do not expose raw webhook payloads through ordinary participant endpoints.
- Return clear payment states.
- Use appropriate HTTP status codes.
- Do not expose provider authentication errors or sensitive internal details.

## 17. Background Processing

The following operations require reliable background processing:

1. Expire active seat reservations.
2. Reconcile uncertain payment initialization requests.
3. Retry temporary provider verification failures.
4. Process persisted webhook events.
5. Identify payments requiring manual reconciliation.
6. Maintain payment and registration consistency.

The initial deployment may use scheduled backend jobs and database-backed processing.

The implementation must ensure that repeated job execution is safe and idempotent.

## 18. Error Handling

| Scenario | Expected behavior |
|---|---|
| Invalid participant registration | Reject before payment initialization |
| Event registration closed | Reject payment initialization |
| No available capacity | Reject reservation |
| Chapa initialization rejected | Record failure and release reservation when safe |
| Initialization request times out | Reconcile uncertain provider outcome |
| Participant abandons checkout | Keep pending until resolved or reservation expires |
| Payment fails | Record failure and allow eligible retry |
| Verification API unavailable | Keep payment pending and retry |
| Invalid webhook signature | Reject request |
| Duplicate webhook | Acknowledge without repeating business operations |
| Unknown provider reference | Store and flag for reconciliation |
| Amount mismatch | Do not confirm registration |
| Currency mismatch | Do not confirm registration |
| Late successful payment | Reconcile without exceeding capacity |
| Duplicate successful payment | Prevent duplicate fulfillment |

## 19. Testing Strategy

### 19.1 Unit Tests

Test:

- Amount conversion.
- Merchant reference generation.
- Payment status mapping.
- Reservation expiration.
- Payment state transitions.
- Webhook signature verification.
- Idempotency fingerprint generation.
- Payment eligibility rules.

### 19.2 Integration Tests

Test:

- Payment attempt creation.
- Chapa initialization through a mocked provider adapter.
- Payment verification.
- Reservation consumption.
- Reservation expiration.
- Registration confirmation.
- Duplicate webhook processing.
- Payment retry.
- Reconciliation workflows.
- Notification persistence.

### 19.3 API Tests

Test:

- Authenticated payment initialization.
- Unauthorized payment access.
- Participant ownership checks.
- Payment verification endpoint.
- Invalid webhook signatures.
- Valid webhook processing.
- Duplicate and delayed webhook requests.
- Organization finance permissions.

### 19.4 Critical Acceptance Tests

| ID | Acceptance criterion |
|---|---|
| PAY-001 | A valid paid registration creates a payment attempt and active reservation. |
| PAY-002 | A participant is redirected to the Chapa hosted checkout. |
| PAY-003 | Frontend redirect alone never confirms a payment. |
| PAY-004 | A verified successful payment confirms the registration when capacity permits. |
| PAY-005 | A successful payment creates exactly one QR ticket. |
| PAY-006 | Duplicate webhook events do not duplicate confirmation or ticket creation. |
| PAY-007 | An invalid webhook signature is rejected. |
| PAY-008 | An expired reservation releases capacity. |
| PAY-009 | A late successful payment cannot exceed event capacity. |
| PAY-010 | Payment amount and currency mismatches prevent confirmation. |
| PAY-011 | A participant cannot view another participant's payment details. |
| PAY-012 | Finance access is restricted to authorized organization members. |
| PAY-013 | A failed payment can be retried when event rules permit. |
| PAY-014 | An uncertain initialization outcome is reconciled before another attempt. |
| PAY-015 | Payment history remains available after registration cancellation. |

## 20. Implementation Dependencies

Before implementation begins, the following must be established:

1. Chapa merchant account and test credentials.
2. Access to the selected API version.
3. Verified initialization and verification request/response schemas.
4. Webhook configuration and signature validation.
5. Hosted checkout behavior in the test environment.
6. Supported payment methods available to the merchant account.
7. Reservation duration based on real checkout testing.
8. Reliable background-job strategy.
9. Production webhook URL and HTTPS configuration.
10. Provider-specific handling for delayed and uncertain transactions.

Do not assume that every payment method displayed in Chapa documentation is enabled for the EthioConnect merchant account. Verify availability during integration testing.

## 21. Database Design Implications

The existing logical ERD and database dictionary already contain the main payment entities.

The following refinements should be incorporated before database implementation:

- Add an idempotency key to payment attempts.
- Define provider-scoped uniqueness for provider references and transaction identifiers.
- Add webhook signature verification and processing metadata.
- Define a safe webhook deduplication strategy when the provider does not supply an event ID.
- Preserve unmatched webhook events for reconciliation.
- Store only necessary provider metadata.
- Define how payment initialization timeouts are represented.
- Ensure one active reservation per registration.
- Ensure one QR ticket per confirmed registration.
- Define how payment success and reservation consumption are committed atomically.

Payment and registration updates must use database transactions so that partial fulfillment cannot occur.

## 22. Open Decisions

The following details remain subject to implementation testing or a later business decision:

| ID | Open decision | Resolution approach |
|---|---|---|
| PD-001 | Exact reservation duration | Establish through checkout testing |
| PD-002 | Chapa API initialization schema | Confirm against active merchant API documentation |
| PD-003 | Enabled payment methods | Verify in merchant account |
| PD-004 | Handling of ambiguous initialization timeouts | Validate provider lookup and retry behavior |
| PD-005 | Late-payment reconciliation workflow | Define authorized manual resolution actions |
| PD-006 | Webhook event identifier availability | Confirm payload and implement safe fallback deduplication |
| PD-007 | Production transaction and webhook limits | Confirm with provider before launch |

No refund capability is included in the initial release.

## 23. References

1. Chapa v2 Quick Start: https://docs.chapa.global/docs/v2/getting-started
2. Chapa v2 Payment Verification: https://docs.chapa.global/docs/v2/integrations/verify-payment
3. Chapa v2 Webhook Overview: https://docs.chapa.global/docs/v2/integrations/webhooks
4. Chapa v2 Security Guide: https://docs.chapa.global/docs/v2/security/security-guide
5. Chapa API Migration Guide: https://docs.chapa.global/docs/v2/migration

---

**End of Document**

**Next document:** `ai-integration-design.md`