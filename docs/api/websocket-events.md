# EthioConnect WebSocket Events Specification

**File:** `docs/api/websocket-events.md`  
**Technology:** Socket.IO  
**Transport:** WebSocket with HTTP long-polling fallback  
**Authentication:** Authenticated application session  
**Status:** Initial specification

## 1. Purpose

EthioConnect uses Socket.IO for three approved real-time capabilities:

1. Deliver persisted in-app notifications.
2. Deliver organization announcements to relevant registered participants.
3. Update organization dashboards when registrations are confirmed or payment statuses change.

Socket.IO supplements the REST API. It does not replace database persistence or server-side business logic.

## 2. Connection Configuration

Proposed client connection:

`/socket.io`

The connection must use the application's authenticated session.

### Authentication requirements

- Only authenticated users may establish an authenticated application connection.
- The server validates the session during connection.
- Never trust a user ID or organization ID supplied by the client as proof of authorization.
- Reject expired, invalid, or revoked sessions.
- Do not expose session credentials in application logs.

### Connection lifecycle

The client must handle:

- Successful connection.
- Authentication failure.
- Disconnection.
- Automatic reconnection.
- Reconnection exhaustion.
- Notification synchronization after reconnecting.

## 3. Room Architecture

The server controls room membership.

### User room

Naming convention:

`user:{userId}`

Purpose:
- Deliver personal notifications.
- Deliver user-specific account updates.

Only the authenticated user's server-validated identity may join this room.

### Organization room

Naming convention:

`organization:{organizationId}`

Purpose:
- Registration dashboard updates.
- Payment status updates.
- Organization-level real-time activity.

Membership requires an active organization membership and appropriate authorization.

### Event participant room

Naming convention:

`event:{eventId}:participants`

Purpose:
- Deliver announcements to relevant registered participants.

Only eligible participants associated with the event may join.

The server must verify eligibility before joining a room. Room names are not authorization credentials.

## 4. Server-to-Client Events

### 4.1 `notification:new`

Purpose: Deliver a newly persisted in-app notification.

Example payload:

`{ notificationId, type, title, message, createdAt }`

Requirements:
- Persist the notification before emitting the event.
- Deliver only to the intended user.
- Include the notification identifier for REST retrieval.
- Do not expose private information belonging to another user.

### 4.2 `announcement:new`

Purpose: Deliver a new organization announcement to relevant event participants.

Example payload:

`{ announcementId, organizationId, eventId, title, message, createdAt }`

Requirements:
- Announcement must be persisted.
- Delivery is restricted to eligible participants.
- The server determines recipients.
- Do not accept recipient lists from untrusted clients.

### 4.3 `registration:updated`

Purpose: Update an organization dashboard after a registration state changes.

Example payload:

`{ eventId, registrationId, registrationStatus, confirmedCount, updatedAt }`

Requirements:
- Emit only after a successful database transaction.
- Restrict delivery to authorized organization members.
- Do not expose private registration answers.

### 4.4 `payment:updated`

Purpose: Notify an organization dashboard of a payment status change.

Example payload:

`{ eventId, registrationId, paymentId, paymentStatus, updatedAt }`

Requirements:
- Payment status must come from trusted server-side processing.
- Emit only after payment state has been safely persisted.
- Never interpret a client-side redirect as payment confirmation.
- Never include provider secrets or sensitive payment credentials.

## 5. Client-to-Server Events

Clients must not be allowed to broadcast trusted business events directly.

The initial implementation does not require client-originated registration, payment, attendance, or announcement events through Socket.IO.

Use REST endpoints for these operations.

The server may emit real-time updates after the corresponding REST operation or trusted background processing succeeds.

## 6. Notification Synchronization

Socket.IO delivery is not the source of truth.

After connection or reconnection, the client retrieves persisted notifications through:

`GET /api/v1/notifications`

Requirements:
- Notifications remain available if the client was offline.
- Duplicate delivery must not create duplicate notification records.
- Clients should use notification IDs to avoid displaying duplicates.
- Read status is updated through REST endpoints.
- Reconnection must not trigger duplicate business operations.

## 7. Authorization and Tenant Isolation

The server must enforce:

- User-room isolation.
- Organization membership validation.
- Organization role permissions.
- Event participant eligibility.
- Platform administrator authorization where relevant.
- Revocation of access after membership removal or session invalidation.

Never allow a client to join arbitrary rooms by supplying room identifiers.

Finance-sensitive information must only be delivered to authorized organization members.

Participant private answers, verification documents, passwords, tokens, and secrets must never be broadcast.

## 8. Reliability and Error Handling

The implementation must support:

- Automatic reconnection.
- Connection timeouts.
- Authentication failure handling.
- Room membership revalidation.
- Duplicate event handling.
- REST-based synchronization after reconnection.
- Structured server-side logging without sensitive payloads.

Real-time events should be emitted only after successful persistence of the underlying state change.

For critical payment and registration operations, database transactions and idempotent processing take priority over real-time delivery.

## 9. Security Requirements

- Authenticate every connection.
- Validate authorization on the server.
- Enforce organization and event boundaries.
- Validate incoming payloads.
- Apply connection and event rate limits where appropriate.
- Avoid exposing private data.
- Use HTTPS/WSS in production.
- Restrict allowed origins.
- Never trust client-supplied business status values.

## 10. Implementation Acceptance Criteria

- [ ] Authenticated users can connect.
- [ ] Invalid sessions are rejected.
- [ ] Users receive only their own notifications.
- [ ] Authorized organization members receive organization updates.
- [ ] Eligible participants receive event announcements.
- [ ] Registration updates are emitted after successful persistence.
- [ ] Payment updates are emitted only after trusted server-side processing.
- [ ] Reconnection synchronizes missed notifications through REST.
- [ ] Duplicate messages do not create duplicate persisted records.
- [ ] Organization room access respects membership and role boundaries.
- [ ] Private information is not exposed through event payloads.

## 11. Related Documentation

- `docs/api/openapi.yaml`
- `docs/architecture/`
- `docs/database/`
- `docs/authorization-design.md`
- `docs/payment-integration-design.md`
- `docs/websocket-design.md`
- `docs/business-rules.md`

This specification is the implementation contract for EthioConnect's real-time communication layer.