# EC-AD-005: WebSocket Integration Design

**Project:** EthioConnect  
**Document:** WebSocket Integration Design  
**Document ID:** EC-AD-005  
**Version:** 0.1  
**Status:** Initial Design  
**Parent Document:** `architecture.md`

**Related Documents:**
- `requirements-resolution.md`
- `functional-requirements.md`
- `non-functional-requirements.md`
- `database-logical-erd.md`
- `database-dictionary.md`
- `authentication-design.md`
- `authorization-design.md`
- `payment-integration-design.md`
- `ai-integration-design.md`

---

## 1. Purpose

This document defines the architecture and implementation requirements for real-time communication in EthioConnect using WebSockets and Socket.IO.

The goal is to provide immediate updates between the backend and connected users without requiring continuous manual page refreshes.

The real-time system must support:

1. Real-time in-app notifications.
2. Immediate delivery of organization event announcements to registered participants.
3. Live organization-dashboard updates when registrations are confirmed or payment statuses change.

The implementation must maintain authentication, authorization, data consistency, and reliable delivery behavior.

## 2. Scope

### 2.1 Included

- Socket.IO server integration.
- Authenticated socket connections.
- User-specific notification delivery.
- Organization-specific dashboard updates.
- Event announcement delivery.
- Authorized Socket.IO rooms.
- Connection and disconnection handling.
- Reconnection behavior.
- Notification persistence.
- Event authorization.
- Real-time event testing.
- Basic connection monitoring.

### 2.2 Excluded from Initial Release

- Audio and video calls.
- Live streaming.
- Real-time collaborative document editing.
- Public chat rooms.
- Direct participant-to-participant messaging.
- Complex presence tracking.
- Typing indicators.
- Distributed multi-region WebSocket infrastructure.

These features may be considered later if business requirements justify them.

## 3. Technology Selection

**Selected technology:** Socket.IO

Socket.IO will provide bidirectional communication between the React frontend and Express backend.

It offers:

- Event-based communication.
- Automatic reconnection support.
- Room-based communication.
- Authentication middleware.
- Acknowledgements.
- Fallback transport mechanisms where supported.

Socket.IO is selected over implementing raw WebSocket communication directly because it provides useful connection-management capabilities for the initial application.

The system will use Socket.IO for live updates, while PostgreSQL remains the persistent source of truth.

## 4. High-Level Architecture

```mermaid
flowchart TD
    A["React Frontend"] --> B["Socket.IO Client"]
    B <--> C["Socket.IO Server"]
    C --> D["Socket Authentication"]
    D --> E["Authorization and Room Management"]
    E --> F["Real-Time Event Dispatcher"]
    F --> G["Notification Module"]
    F --> H["Registration Module"]
    F --> I["Payment Module"]
    F --> J["Event Announcement Module"]
    G --> K[("PostgreSQL")]
    H --> K
    I --> K
    J --> K
    F --> B
```

### 4.1 Responsibilities

**React frontend**
- Establish authenticated socket connections.
- Subscribe to permitted real-time events.
- Display notifications and dashboard updates.
- Handle disconnections and reconnections.
- Synchronize missed updates through HTTP APIs.

**Socket.IO server**
- Accept socket connections.
- Authenticate users.
- Manage authorized rooms.
- Deliver permitted real-time events.
- Handle connection lifecycle events.

**Authorization layer**
- Validate user identity.
- Validate organization membership.
- Validate access to event-specific resources.
- Prevent unauthorized room subscriptions.

**Event dispatcher**
- Receive application events.
- Determine authorized recipients.
- Deliver updates through Socket.IO.

**PostgreSQL**
- Persist notifications and business records.
- Provide authoritative registration and payment state.
- Support synchronization after reconnecting.

## 5. Approved Real-Time Use Cases

### 5.1 Real-Time In-App Notifications

Users receive notifications immediately when relevant platform events occur.

Examples:

- Registration confirmed.
- Payment successful.
- Payment failed.
- Registration approved or rejected.
- Event cancelled.
- Event schedule changed.
- Organization verification approved or returned for correction.
- New event announcement.

Notifications must be stored in the database before or as part of the corresponding business transaction.

Socket.IO delivers the notification to connected users.

If the user is offline, the notification remains available through the notification API.

### 5.2 Organization Event Announcements

Authorized organization members can publish event announcements.

The system delivers announcements to participants registered for the corresponding event.

Examples:

- Event venue changes.
- Schedule updates.
- Important preparation instructions.
- Meeting link updates.
- Event-related reminders.

Rules:

- Only authorized organization members can create announcements.
- Announcements must be associated with an event.
- Recipients must be determined from eligible event registrations.
- Participants must not receive announcements for unrelated events.
- The announcement must be persisted before delivery.
- Offline participants can retrieve the announcement later.

### 5.3 Live Organization Dashboard Updates

Organization dashboards receive immediate updates when important business events occur.

Initial dashboard events:

| Event | Dashboard update |
|---|---|
| Registration confirmed | Update participant and registration counts |
| Registration cancelled | Update registration counts |
| Registration approved | Update registration counts |
| Payment successful | Update payment summary |
| Payment status changed | Refresh relevant payment information |
| Event announcement published | Update announcement information |
| Attendance recorded | Update attendance summary |

The frontend should refresh the relevant data from the API rather than trusting socket payloads as authoritative financial or registration records.

## 6. Socket Connection Lifecycle

### 6.1 Connection Flow

```mermaid
sequenceDiagram
    actor U as User
    participant F as React Frontend
    participant S as Socket.IO Server
    participant A as Authentication Middleware
    participant D as Database

    U->>F: Sign in
    F->>S: Establish socket connection
    S->>A: Validate access token
    A->>D: Check user and account status
    D-->>A: Account information
    A-->>S: Authentication result
    S->>S: Join authorized user room
    S-->>F: Connection established
    S-->>F: Deliver authorized real-time events
```

### 6.2 Authentication

Socket connections must be authenticated.

The frontend provides a short-lived access token during the Socket.IO handshake using the Socket.IO authentication payload.

Example:

```javascript
const socket = io(API_URL, {
  auth: {
    token: accessToken,
  },
});
```

The backend must:

1. Extract the access token.
2. Verify its signature and expiration.
3. Identify the user.
4. Confirm the user account is active.
5. Attach authenticated user information to the socket.
6. Establish authorized room membership.

Never accept a user ID supplied by the client as proof of identity.

### 6.3 Token Expiration

Access tokens are short-lived.

If a token expires while the socket is connected:

- The backend must not allow further privileged operations using the expired identity.
- The frontend must refresh authentication through the existing HTTP refresh-token flow.
- The frontend should reconnect with a new access token.
- If refresh fails, the user must be signed out and the socket disconnected.

Refresh tokens must not be sent through Socket.IO events or exposed in socket payloads.

### 6.4 Connection Termination

Connections must be terminated when:

- Authentication fails.
- The user account is suspended or deactivated.
- The session is revoked.
- The user logs out.
- The connection becomes invalid under security policy.

Socket authorization must not rely only on the identity established at initial connection. Sensitive room access must be revalidated when membership or account permissions change.

## 7. Room Architecture

Socket.IO rooms provide controlled message delivery.

Recommended room naming conventions:

| Room | Purpose |
|---|---|
| `user:{userId}` | User-specific notifications |
| `organization:{organizationId}` | Authorized organization dashboard updates |
| `event:{eventId}` | Authorized event-related updates |

### 7.1 User Rooms

Every authenticated user may join their own user room.

Example:

```javascript
socket.join(`user:${userId}`);
```

A user must never be allowed to join another user's private room by submitting an arbitrary user ID.

### 7.2 Organization Rooms

Organization rooms are restricted to users with an active membership in the relevant organization.

The backend checks membership before joining.

Membership role and account status must be validated.

A participant who is not an organization member must not access organization dashboard updates.

### 7.3 Event Rooms

Event rooms are restricted according to event access rules.

Participants may receive event announcements only if their registration qualifies for delivery under the platform's announcement policy.

Authorized organization members may access event updates according to their event-management permissions.

A client cannot join an event room simply by knowing the event ID.

### 7.4 Room Security

- Room membership is established server-side.
- The client cannot assign its own room membership.
- Organization isolation must be enforced.
- Membership removal must revoke relevant room access.
- Sensitive payment data must never be broadcast to event participants.
- Socket events must not expose private database fields.

## 8. Event Naming Convention

Use a consistent event naming convention.

Recommended format:

`resource.action`

Examples:

| Socket event | Purpose |
|---|---|
| `notification.created` | New user notification |
| `event.announcement.created` | New event announcement |
| `registration.confirmed` | Registration confirmed |
| `registration.cancelled` | Registration cancelled |
| `payment.status.updated` | Payment state changed |
| `attendance.recorded` | Participant checked in |
| `organization.verification.updated` | Verification status changed |
| `event.schedule.updated` | Event schedule changed |

The same event may be delivered to different authorized rooms with appropriately restricted payloads.

## 9. Event Payload Design

Socket payloads must contain only the information required by the receiving frontend.

Example notification payload:

```json
{
  "id": "notification-uuid",
  "type": "REGISTRATION_CONFIRMED",
  "title": "Registration confirmed",
  "message": "Your registration has been confirmed.",
  "relatedEntityType": "EVENT_REGISTRATION",
  "relatedEntityId": "registration-uuid",
  "createdAt": "2026-12-07T10:00:00.000Z"
}
```

Example organization dashboard update:

```json
{
  "eventId": "event-uuid",
  "updateType": "REGISTRATION_CONFIRMED",
  "occurredAt": "2026-12-07T10:00:00.000Z",
  "version": 12
}
```

Example event announcement:

```json
{
  "id": "announcement-uuid",
  "eventId": "event-uuid",
  "title": "Schedule update",
  "message": "The event schedule has been updated.",
  "createdAt": "2026-12-07T10:00:00.000Z"
}
```

These payloads are illustrative. Production timestamps must be generated by the backend.

Avoid including:

- Access tokens.
- Refresh tokens.
- Passwords.
- Full payment provider responses.
- Private participant data.
- Verification document URLs.
- Unnecessary financial details.

## 10. Event Publishing Architecture

Business modules must not directly emit arbitrary socket messages from controllers.

Instead, they should publish internal application events after successful business operations.

Example:

```text
Registration Service
       |
       v
Database Transaction
       |
       v
Registration Confirmed
       |
       v
Application Event Dispatcher
       |
       +--> Notification Service
       |
       +--> Socket.IO Dispatcher
       |
       +--> Organization Dashboard
```

### 10.1 Transactional Consistency

A real-time notification must not be emitted before its corresponding database transaction commits.

For example, a registration confirmation must first be persisted successfully.

Recommended approach:

- Commit the business transaction.
- Persist the corresponding notification.
- Record an event for delivery.
- Dispatch the event through Socket.IO.

For reliable delivery, use a transactional outbox pattern when necessary.

The outbox record must be committed in the same database transaction as the business change.

A background worker then delivers pending events and marks them as processed.

This prevents important updates from being lost when the application crashes between database commit and socket emission.

### 10.2 Delivery Guarantees

Socket.IO delivery alone is not a durable message queue.

Therefore:

- PostgreSQL remains the source of truth.
- Notifications remain persisted.
- Important application events should use durable delivery records.
- Socket messages are delivery signals, not the only copy of business information.
- Duplicate delivery must be safe.
- Frontend synchronization must recover missed updates.

## 11. Notification Integration

The existing `NOTIFICATION` entity remains responsible for persisted notifications.

When a notification is created:

1. Validate the recipient.
2. Persist the notification.
3. Publish a notification delivery event.
4. Deliver it to `user:{userId}` if connected.
5. Update delivery metadata if delivery tracking is implemented.

Notification read status must be updated through an authenticated HTTP API.

The client must not be able to mark another user's notification as read.

### 11.1 Notification API

Proposed endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/notifications` | Retrieve notifications |
| PATCH | `/api/notifications/:id/read` | Mark one notification as read |
| PATCH | `/api/notifications/read-all` | Mark all notifications as read |

These endpoints remain the authoritative notification operations.

## 12. Reconnection and Missed Events

Network interruptions are expected.

The frontend must automatically attempt reconnection using Socket.IO's supported reconnection behavior.

However, reconnection does not guarantee that every event emitted while disconnected will be received.

### 12.1 Reconnection Flow

```mermaid
flowchart TD
    A["Socket disconnects"] --> B["Automatic reconnection attempts"]
    B --> C{"Connection restored?"}
    C -->|No| D["Continue retry policy"]
    D --> B
    C -->|Yes| E["Authenticate using current access token"]
    E --> F["Join authorized rooms"]
    F --> G["Fetch missed notifications and relevant updates"]
    G --> H["Synchronize current application state"]
    H --> I["Resume real-time updates"]
```

### 12.2 Frontend Responsibilities

After reconnecting:

- Re-establish authentication.
- Restore authorized room subscriptions.
- Fetch unread notifications.
- Refresh relevant dashboard data.
- Avoid displaying duplicate notifications.
- Restore UI state from API responses.

### 12.3 Duplicate Events

Each persisted notification or business event should have a stable identifier.

The frontend should avoid duplicate rendering using event identifiers.

Dashboard updates should trigger data refreshes rather than blindly incrementing totals multiple times.

## 13. Frontend Integration

Recommended structure:

```text
client/src/
├── services/
│   └── socket/
│       ├── socket-client.js
│       ├── socket-events.js
│       └── socket-manager.js
│
├── hooks/
│   ├── use-socket.js
│   ├── use-notifications.js
│   └── use-dashboard-updates.js
│
└── components/
    └── notifications/
        ├── notification-bell.jsx
        ├── notification-list.jsx
        └── notification-item.jsx
```

### 13.1 Socket Lifecycle

The socket connection should be managed centrally rather than creating separate connections in individual components.

Recommended behavior:

- Connect after authentication is established.
- Disconnect during logout.
- Refresh socket authentication after token renewal.
- Avoid duplicate socket instances.
- Register and clean up event listeners correctly.
- Reconnect after a temporary network interruption.

### 13.2 UI Updates

Examples:

**Notification bell**
- Display unread notification count.
- Show new notifications immediately.
- Allow navigation to the related page.

**Organization dashboard**
- Refresh registration statistics.
- Refresh payment summaries.
- Refresh attendance statistics.

**Event page**
- Display new announcements.
- Reflect relevant event schedule changes.

The frontend must obtain authoritative values from the corresponding HTTP APIs.

## 14. Authorization and Security

### 14.1 Authentication

- Use the existing JWT authentication architecture.
- Validate tokens during the handshake.
- Reject invalid and expired tokens.
- Enforce active account status.
- Never trust client-supplied identity fields.

### 14.2 Authorization

- Validate organization membership before joining organization rooms.
- Validate event access before joining event rooms.
- Revoke room access when permissions change.
- Prevent users from subscribing to arbitrary user rooms.
- Apply the same role permissions used by HTTP endpoints.

### 14.3 Cross-Origin Configuration

Configure Socket.IO CORS to allow only approved frontend origins.

Development and production origins must be configured separately.

Do not use unrestricted origins in production.

### 14.4 Rate Limiting and Abuse Protection

- Limit connection attempts.
- Limit unauthorized handshake attempts.
- Validate incoming socket event payloads.
- Restrict client-to-server event types.
- Apply rate limits to any client-triggered socket operations.
- Monitor abnormal connection patterns.

### 14.5 Sensitive Data

Do not broadcast:

- Passwords or tokens.
- Private payment information.
- Verification documents.
- Sensitive personal data.
- Internal administrative records.

Financial and registration updates should contain only the minimum information required by the receiving dashboard.

## 15. Backend Implementation Structure

Recommended server structure:

```text
server/src/
├── config/
│   └── socket.config.js
│
├── sockets/
│   ├── socket.server.js
│   ├── socket.auth.js
│   ├── socket.authorization.js
│   ├── socket.rooms.js
│   ├── socket.events.js
│   └── socket.dispatcher.js
│
├── modules/
│   ├── notifications/
│   ├── registrations/
│   ├── payments/
│   └── events/
│
└── infrastructure/
    └── events/
        ├── event-bus.js
        └── outbox-processor.js
```

### 15.1 Socket Server Initialization

Socket.IO should be attached to the existing HTTP server used by Express.

The application should not create unrelated HTTP servers for different modules.

### 15.2 Separation of Responsibilities

- Socket handlers manage connections and permitted client socket actions.
- Services manage business rules.
- Repositories manage persistence.
- The event dispatcher handles real-time delivery.
- Authorization middleware manages access control.

Business logic must not be duplicated inside socket event handlers.

## 16. Reliability and Scaling

### 16.1 Initial Deployment

The initial EthioConnect deployment may use one backend instance if supported by the hosting environment and its connection limits.

The design must still account for:

- Backend restarts.
- Temporary disconnections.
- Reconnection.
- Missed event recovery.
- Durable notification storage.

### 16.2 Future Horizontal Scaling

If multiple backend instances are introduced, Socket.IO room delivery must work across instances.

A shared adapter, such as the Socket.IO Redis adapter, may be introduced when justified by the deployment architecture.

A shared adapter does not replace durable event persistence.

### 16.3 Monitoring

Monitor:

- Active socket connections.
- Connection and disconnection rates.
- Authentication failures.
- Reconnection rates.
- Event dispatch failures.
- Outbox processing delays.
- Notification delivery failures.
- Socket server errors.

Do not log access tokens or sensitive event payloads.

## 17. Error Handling

| Scenario | Expected behavior |
|---|---|
| Invalid access token | Reject connection |
| Expired access token | Require token refresh and reconnection |
| Suspended user | Reject or disconnect connection |
| Removed organization membership | Revoke organization room access |
| Unauthorized event subscription | Reject subscription |
| Temporary network failure | Attempt reconnection |
| Duplicate notification event | Avoid duplicate UI rendering |
| Backend restart | Reconnect and synchronize from APIs |
| Socket delivery failure | Keep persisted notification available |
| Outbox processing failure | Retry safely |
| Invalid socket payload | Reject event and record safe error |

## 18. Testing Strategy

### 18.1 Unit Tests

Test:

- Room naming.
- Token validation.
- Room authorization.
- Event payload validation.
- Event recipient selection.
- Notification event mapping.
- Duplicate event handling.

### 18.2 Integration Tests

Test:

- Authenticated socket connections.
- Rejected unauthenticated connections.
- User room delivery.
- Organization room authorization.
- Event room authorization.
- Notification delivery.
- Announcement delivery.
- Dashboard event delivery.
- Reconnection synchronization.
- Membership removal and access revocation.

### 18.3 Security Tests

Test:

- Unauthorized room joining.
- Cross-organization data access.
- Expired access token handling.
- Suspended user disconnection.
- Malformed socket payloads.
- Unauthorized event subscription.
- Excessive connection attempts.

### 18.4 Acceptance Tests

| ID | Acceptance criterion |
|---|---|
| WS-001 | Authenticated users can establish socket connections. |
| WS-002 | Unauthenticated users cannot access protected socket events. |
| WS-003 | Users receive their own notifications in real time. |
| WS-004 | Offline users can retrieve persisted notifications later. |
| WS-005 | Registered participants receive relevant event announcements. |
| WS-006 | Unauthorized users cannot subscribe to organization rooms. |
| WS-007 | Organization dashboards receive registration updates. |
| WS-008 | Organization dashboards receive payment status updates. |
| WS-009 | Duplicate events do not create duplicate UI updates. |
| WS-010 | Reconnected clients synchronize missed information. |
| WS-011 | Removed organization members lose access to protected rooms. |
| WS-012 | Socket delivery failures do not destroy persisted business data. |
| WS-013 | Socket payloads do not expose sensitive information. |

## 19. Database Design Implications

The existing database entities include:

- `NOTIFICATION`
- `EVENT_ANNOUNCEMENT`
- `EVENT_REGISTRATION`
- `PAYMENT_ATTEMPT`

Recommended additional infrastructure:

**Outbox Event Record**

A transactional outbox is recommended for reliable event dispatch.

Possible fields:

| Field | Purpose |
|---|---|
| `id` | Outbox record identifier |
| `event_type` | Application event type |
| `aggregate_type` | Related resource type |
| `aggregate_id` | Related resource identifier |
| `payload` | Minimal event payload |
| `status` | PENDING, PROCESSING, PROCESSED, FAILED |
| `attempt_count` | Delivery attempts |
| `created_at` | Creation timestamp |
| `processed_at` | Completion timestamp |

This entity is an infrastructure addition, not a general audit-log module.

The outbox should be added to the logical ERD and database dictionary before implementation if the transactional outbox approach is adopted.

## 20. Implementation Dependencies

Before implementation:

1. Complete authentication middleware integration.
2. Confirm access-token availability to the socket client.
3. Implement socket authentication.
4. Implement room authorization.
5. Define application event contracts.
6. Integrate the notification module.
7. Integrate registration and payment events.
8. Implement event announcement delivery.
9. Implement reconnection synchronization.
10. Configure production CORS and connection settings.
11. Establish monitoring and failure handling.
12. Decide whether the transactional outbox is required for the initial deployment.

## 21. Open Decisions

| ID | Decision | Resolution approach |
|---|---|---|
| WS-D01 | Transactional outbox | Recommended for reliable business-event delivery |
| WS-D02 | Socket connection limits | Establish through deployment testing |
| WS-D03 | Reconnection retry configuration | Set during frontend implementation |
| WS-D04 | Multi-instance deployment | Introduce shared adapter if scaling requires it |
| WS-D05 | Outbox retry and dead-letter policy | Define during infrastructure implementation |
| WS-D06 | Event announcement recipient policy | Align with eligible registration states |

---

## 22. References

1. Socket.IO Documentation: https://socket.io/docs/v4/
2. Socket.IO Server API: https://socket.io/docs/v4/server-api/
3. Socket.IO Rooms: https://socket.io/docs/v4/rooms/
4. Socket.IO Middleware: https://socket.io/docs/v4/middlewares/
5. Socket.IO Redis Adapter: https://socket.io/docs/v4/redis-adapter/
6. EthioConnect Authentication Design.
7. EthioConnect Authorization Design.

---

**End of Document**

**Next document:** `file-storage-design.md`