# Authorization Design

**Project:** EthioConnect  
**Document ID:** EC-AD-002  
**Version:** 0.1  
**Status:** Initial Design  
**Location:** `docs/04-system-design/authorization-design.md`

**Related Documents:**
- `architecture.md`
- `authentication-design.md`
- `database-erd.md`
- `database-dictionary.md`
- `requirements-resolution.md`
- `functional-requirements.md`
- `business-rules.md`

---

## 1. Purpose

This document defines how EthioConnect controls access to platform features, organization resources, participant information, financial records, and administrative operations.

It establishes:

- Platform-level permissions.
- Organization-specific roles and permissions.
- Participant permissions.
- Resource ownership and organization isolation.
- Backend authorization architecture.
- Sensitive-data access rules.
- Permission enforcement and testing requirements.

Authentication determines who a user is. Authorization determines which resources and operations that user may access.

## 2. Authorization Principles

EthioConnect follows these principles:

1. **Deny by default:** Access is denied unless explicitly permitted.
2. **Least privilege:** Users receive only the permissions required for their responsibilities.
3. **Server-side enforcement:** The backend makes every authorization decision.
4. **Organization isolation:** Membership in one organization grants no access to another organization.
5. **Resource ownership:** Access to a resource requires the appropriate relationship to that resource.
6. **Role separation:** Organization roles have distinct responsibilities.
7. **Explicit permissions:** Every protected operation must have a defined permission.
8. **Current membership:** Removed or suspended memberships cannot authorize new operations.
9. **Sensitive-data protection:** Verification documents and financial information receive additional restrictions.
10. **Consistent enforcement:** Authorization is checked on every protected request.

These principles follow OWASP authorization guidance, including least privilege, deny-by-default, object-level access checks, and server-side enforcement.

Reference: [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html).

## 3. Authorization Model

### 3.1 Selected approach

EthioConnect uses a combination of:

- Role-Based Access Control (RBAC).
- Resource ownership checks.
- Organization membership checks.
- Resource-specific business rules.

RBAC determines which actions a role may perform. Resource ownership and membership determine which particular records the user may access.

This is more appropriate than checking roles alone because a user may belong to multiple organizations with different roles.

### 3.2 Authorization layers

| Layer | Responsibility |
|---|---|
| Authentication | Identify the current user |
| Platform authorization | Check platform administrator privileges |
| Organization authorization | Check active organization membership and role |
| Resource authorization | Verify ownership and resource relationships |
| Business-rule authorization | Verify that the action is valid in the current business state |

### 3.3 Authorization decision

A protected operation is permitted only when all applicable checks succeed.

Conceptually:

```text
ALLOW =
    authenticated user
    AND active account
    AND required platform permission (if applicable)
    AND active organization membership (if applicable)
    AND required role permission
    AND resource ownership/access
    AND business-rule conditions
```

Not every request requires an organization membership. Public resources and participant-owned resources have their own access rules.

## 4. User Categories

EthioConnect has the following access categories:

| Category | Description |
|---|---|
| Public visitor | Unauthenticated person browsing public content |
| Participant | Authenticated user registering for and participating in events |
| Organization Owner | User with ownership of an organization |
| Organization Administrator | User managing organization operations |
| Event Manager | User managing events and registrations within assigned responsibilities |
| Finance Manager | User handling organization financial operations |
| Participant Coordinator | User handling participant registration and attendance |
| Platform Administrator | Authorized platform-level administrator |

A single user account may act as a participant and also hold memberships in multiple organizations.

The user's organization role must be evaluated separately for each organization.

## 5. Platform-Level Authorization

### 5.1 Platform administrator

The platform administrator has platform-level authority independent of organization membership.

The initial platform design contains one administrator role. All platform administrators have the same permissions.

### 5.2 Platform administrator permissions

Platform administrators can:

- View platform operational information.
- Review organization verification applications.
- Approve organization verification.
- Reject organization verification with a reason.
- Return applications for correction.
- Review verification history and supporting documents.
- Suspend and reactivate organizations.
- Suspend and reactivate user accounts.
- Moderate published events.
- Review platform-level operational problems.
- Access information necessary for authorized platform administration.

Platform administrators cannot:

- Use administrative privileges to impersonate participants.
- Modify or falsify payment-provider verification results.
- Bypass payment verification requirements.
- Access unnecessary private user information.
- Delete financial or registration history to conceal activity.

Administrative actions must be authorized, attributable, and recorded through appropriate operational records.

### 5.3 Organization administrators versus platform administrators

An Organization Administrator manages one organization.

A Platform Administrator manages platform-level operations.

These roles are independent. An Organization Administrator must never receive platform-level permissions simply because of their organization role.

## 6. Organization Roles

The five predefined organization roles are:

1. Organization Owner
2. Organization Administrator
3. Event Manager
4. Finance Manager
5. Participant Coordinator

Custom organization roles and custom permissions are excluded from the initial release.

### 6.1 Organization Owner

The Organization Owner is the primary accountable user for an organization.

Permissions:

- Manage organization profile.
- View organization verification status.
- Submit and update verification information.
- Manage organization events.
- Manage organization staff and memberships.
- Assign permitted organization roles.
- View organization registrations and participants.
- View organization financial information.
- Manage organization announcements.
- Access organization reports.
- Manage organization settings.
- Initiate ownership transfer when that workflow is implemented.

Restrictions:

- Cannot approve the organization's own verification application.
- Cannot access another organization's private information without separate authorization.
- Cannot bypass platform-level restrictions.
- Cannot alter verified payment-provider results.

Ownership transfer rules must ensure that an organization always has exactly one active owner.

### 6.2 Organization Administrator

The Organization Administrator manages routine organization operations.

Permissions:

- Update organization profile.
- Manage organization events.
- Manage event managers and participant coordinators where permitted.
- Review event registrations.
- Manage announcements.
- View organization operational reports.
- View verification status and correction feedback.
- Update permitted organization information.

Restrictions:

- Cannot transfer organization ownership.
- Cannot assign the OWNER role.
- Cannot remove or suspend the current owner.
- Cannot approve the organization's own verification.
- Cannot access platform administration functions.
- Cannot perform restricted financial operations unless separately authorized by an explicit policy.

### 6.3 Event Manager

The Event Manager manages assigned organization events.

Permissions:

- Create event drafts.
- Edit permitted event information.
- Publish events when organization verification and event rules allow.
- Open and close registrations.
- Configure event registration questions.
- View event registration lists.
- Approve or reject free manual-approval registrations.
- Cancel events when authorized.
- Manage event sessions and event media.
- Create event announcements.
- View event attendance.
- Access event operational reports.

Restrictions:

- Cannot manage organization ownership.
- Cannot change organization-wide verification status.
- Cannot access payment-provider secrets.
- Cannot modify verified payment amounts or transaction results.
- Cannot access unrelated organization financial records.
- Cannot access events belonging to other organizations.

### 6.4 Finance Manager

The Finance Manager handles organization financial operations.

Permissions:

- View payment records for their organization.
- View payment attempts and transaction references.
- View payment status and reconciliation information.
- View financial reports.
- Review payment-related registration information.
- Access permitted financial summaries.

Restrictions:

- Cannot modify verified payment-provider results manually.
- Cannot mark a payment successful without server-side verification.
- Cannot alter payment amounts after checkout initialization.
- Cannot access another organization's financial records.
- Cannot approve organization verification.
- Cannot manage platform-wide financial configuration.
- Cannot initiate refunds in the initial release because refunds are excluded.

### 6.5 Participant Coordinator

The Participant Coordinator manages participant-facing operational activities.

Permissions:

- View registrations for authorized organization events.
- Review participant registration details needed for event administration.
- Review free-event registration requests.
- Approve or reject manual-approval registrations when authorized.
- View confirmed participant lists.
- View event-level attendance.
- Scan and validate QR tickets through authorized check-in interfaces.
- Record participant attendance.
- Create and manage participant announcements where permitted.

Restrictions:

- Cannot access sensitive payment-provider credentials.
- Cannot modify payment records.
- Cannot manage organization ownership.
- Cannot approve organization verification.
- Cannot access unrelated organizations' participant records.
- Cannot modify a participant's account credentials.

## 7. Organization Permission Matrix

Legend:

- **Full:** Full access within the role's authorized scope.
- **Manage:** Create, update, and perform permitted operations.
- **Limited:** Read or perform restricted operations.
- **No:** Not permitted.

| Capability | Owner | Administrator | Event Manager | Finance Manager | Participant Coordinator |
|---|---|---|---|---|---|
| View organization profile | Full | Full | Limited | Limited | Limited |
| Edit organization profile | Full | Manage | No | No | No |
| Submit verification | Full | Manage | No | No | No |
| View verification status | Full | Full | No | No | No |
| Manage organization memberships | Full | Manage* | No | No | No |
| Transfer ownership | Restricted* | No | No | No | No |
| Create event drafts | Full | Full | Full | No | No |
| Edit events | Full | Full | Full | No | No |
| Publish events | Full | Full | Full | No | No |
| Open/close registration | Full | Full | Full | No | No |
| Configure registration questions | Full | Full | Full | No | No |
| Review registrations | Full | Full | Full | Limited | Full |
| Approve/reject registrations | Full | Full | Full | No | Full |
| View participant information | Full | Full | Event-scoped | Payment-related | Event-scoped |
| Manage attendance | Full | Full | Full | No | Full |
| Scan QR tickets | Full | Full | Full | No | Full |
| Manage announcements | Full | Full | Event-scoped | No | Limited |
| View financial records | Full | Restricted | No | Full | No |
| View financial reports | Full | Restricted | No | Full | No |
| Modify verified payment result | No | No | No | No | No |
| View organization reports | Full | Full | Event-scoped | Financial | Attendance/registration |

\* Membership management and ownership transfer are subject to the final staff-invitation and ownership-transfer policies. The matrix is the proposed baseline, not permission to bypass those workflows.

**Important:** A permission shown as Full or Manage never overrides organization verification, event lifecycle, capacity, payment, or other business rules.

## 8. Participant Authorization

### 8.1 Participant permissions

An authenticated participant can:

- View and update their own profile.
- View public organizations and published events.
- Register for eligible events.
- Submit required registration answers.
- View their own registration history.
- View their own payment status.
- Cancel their own registrations when permitted.
- View and use their own QR tickets.
- View their own attendance information.
- View their own notifications.
- Request account deletion.

### 8.2 Participant restrictions

Participants cannot:

- View another participant's private registration information.
- Modify another participant's profile.
- Cancel another participant's registration.
- Use another participant's QR ticket.
- Modify event information.
- Approve their own manual registration.
- Modify payment verification results.
- Access organization financial dashboards.
- Access organization verification documents.

### 8.3 Public visitor permissions

Unauthenticated visitors may:

- Browse public organizations.
- Browse published events.
- Search and filter publicly available events.
- View public event descriptions and schedules.
- View public organization profiles.
- Access registration and login pages.

Unauthenticated visitors cannot register, access private participant information, view restricted verification documents, or access organization dashboards.

## 9. Resource-Level Authorization

Role checks alone are insufficient. The backend must also establish that the requested resource belongs to the correct user or organization.

### 9.1 Organization isolation

For organization-owned resources:

1. Identify the authenticated user.
2. Identify the requested organization.
3. Retrieve the user's active membership for that organization.
4. Check the required role permission.
5. Verify that the requested resource belongs to that organization.
6. Apply the relevant business rules.
7. Permit or deny the operation.

Example:

A user is an Event Manager in Organization A and a Finance Manager in Organization B.

The user may manage authorized events in Organization A and view permitted financial records in Organization B. Neither role grants permissions in the other organization.

### 9.2 Resource ownership rules

| Resource | Access rule |
|---|---|
| User profile | Owner of the account, with limited authorized administrative access |
| OAuth account | Associated authenticated user |
| Authentication session | Associated user |
| Organization | Active organization members according to role |
| Verification application | Relevant organization and authorized platform administrators |
| Verification documents | Relevant organization and authorized platform administrators |
| Event | Authorized members of the owning organization |
| Event session | Authorized members of the event's organization |
| Event media | Authorized members for modification; public users for published public media |
| Registration | Participant who owns it and authorized organization staff |
| Registration answers | Participant who owns the registration and authorized event staff |
| Seat reservation | Relevant registration and authorized backend services |
| Payment attempt | Participant who owns the registration and authorized finance staff |
| Payment webhook event | Authorized backend processing and operational services |
| QR ticket | Participant who owns the registration and authorized event staff |
| Attendance record | Participant for their own attendance; authorized event staff |
| Notification | Intended recipient |
| Event announcement | Authorized members of the owning organization for management; intended audience for reading |
| Account deletion request | Requesting user and authorized processing services |
| AI usage record | Relevant user and authorized operational services |

### 9.3 Preventing IDOR

The backend must never assume that possession of a UUID grants access to a resource.

For example, this request must not return another participant's registration simply because the requester knows its ID:

```http
GET /api/registrations/:registrationId
```

The service must verify that:

- The requester owns the registration, or
- The requester has the appropriate active organization membership and event-level permission.

Resource IDs must be treated as identifiers, not authorization credentials.

## 10. Sensitive Information Authorization

### 10.1 Verification documents

Verification documents are private.

Access is limited to:

- Authorized platform administrators.
- Authorized users belonging to the organization that submitted the documents.

Public visitors and unrelated organizations must never access these documents.

Cloudinary access must use the restricted delivery strategy defined in the file-storage design. A publicly accessible URL must not be used for private verification evidence.

### 10.2 Financial information

Financial information is restricted to:

- The participant associated with the payment.
- Authorized organization Finance Managers.
- Organization Owners.
- Other explicitly authorized operational services.

Payment-provider credentials and webhook secrets are never accessible through normal dashboard APIs.

### 10.3 Participant information

Organization staff may access only the participant information needed to perform their assigned responsibilities.

The application must not expose:

- Password hashes.
- Refresh-token hashes.
- Password-reset tokens.
- OAuth secrets.
- Internal authentication data.
- Unnecessary personal information.

### 10.4 QR tickets

QR ticket validation must happen on the backend.

The scanning interface may display only the information necessary for event check-in.

A QR token must not expose sensitive participant information or allow a user to check in another participant without authorization.

## 11. Authorization Architecture

### 11.1 Request flow

```mermaid
flowchart TD
    A[Incoming API Request] --> B[Authentication Middleware]
    B --> C{Authenticated?}
    C -->|No| D[401 Unauthorized]
    C -->|Yes| E[Account Status Check]
    E --> F{Account Active?}
    F -->|No| G[403 Forbidden]
    F -->|Yes| H[Authorization Middleware]
    H --> I[Check Platform or Organization Permission]
    I --> J{Permission Granted?}
    J -->|No| K[403 Forbidden]
    J -->|Yes| L[Resource Ownership Check]
    L --> M{Resource Access Allowed?}
    M -->|No| N[403 or 404]
    M -->|Yes| O[Service Business Rules]
    O --> P{Operation Valid?}
    P -->|No| Q[Business Error]
    P -->|Yes| R[Controller and Repository]
```

### 11.2 Backend authorization components

Proposed structure:

```text
server/src/
├── middleware/
│   ├── authenticate.js
│   ├── require-platform-role.js
│   ├── require-organization-permission.js
│   └── require-resource-access.js
├── modules/
│   ├── authorization/
│   │   ├── authorization.service.js
│   │   ├── authorization.repository.js
│   │   ├── permissions.js
│   │   ├── policies.js
│   │   └── authorization.errors.js
│   └── ...
```

### 11.3 Authorization service responsibilities

The authorization service should provide reusable operations such as:

- Check platform administrator access.
- Check active organization membership.
- Check organization role permissions.
- Check resource ownership.
- Check participant ownership.
- Check access to private verification documents.
- Check access to financial records.
- Check event-level permissions.

Authorization must be performed close to the protected operation, particularly when the service has the resource and business context required to make the decision.

### 11.4 Permission definitions

Use centralized permission constants instead of scattering role-name comparisons throughout the application.

Illustrative permission names:

```js
export const PERMISSIONS = {
  ORGANIZATION_VIEW: "organization:view",
  ORGANIZATION_UPDATE: "organization:update",
  ORGANIZATION_MEMBERS_MANAGE: "organization:members:manage",

  VERIFICATION_VIEW: "verification:view",
  VERIFICATION_SUBMIT: "verification:submit",

  EVENT_CREATE: "event:create",
  EVENT_UPDATE: "event:update",
  EVENT_PUBLISH: "event:publish",
  EVENT_CANCEL: "event:cancel",

  REGISTRATION_VIEW: "registration:view",
  REGISTRATION_REVIEW: "registration:review",

  ATTENDANCE_VIEW: "attendance:view",
  ATTENDANCE_CHECK_IN: "attendance:check-in",

  PAYMENT_VIEW: "payment:view",
  FINANCIAL_REPORT_VIEW: "financial-report:view",
};
```

The final permission catalogue must be complete before implementation. These names are illustrative initial definitions.

## 12. API Authorization Policy

Every API endpoint must be classified as one of the following:

| Access type | Requirement |
|---|---|
| Public | No authentication required |
| Authenticated | Valid authenticated user |
| Participant-owned | Authenticated user owns the requested resource |
| Organization-scoped | Active membership in the relevant organization |
| Role-restricted | Active membership with a permitted role |
| Platform-admin-only | Authorized platform administrator |
| Internal-service-only | Trusted backend service identity |

Examples:

| Endpoint | Access requirement |
|---|---|
| `GET /api/events` | Public |
| `GET /api/events/:id` | Public if event is published |
| `POST /api/events` | Authorized organization role |
| `PATCH /api/events/:id` | Resource's organization and permitted role |
| `POST /api/events/:id/register` | Authenticated participant |
| `GET /api/registrations/:id` | Registration owner or authorized organization staff |
| `POST /api/registrations/:id/cancel` | Registration owner and cancellation policy |
| `GET /api/organizations/:id/finance` | Owner or Finance Manager |
| `POST /api/organizations/:id/verification` | Authorized organization member |
| `POST /api/admin/organizations/:id/approve` | Platform administrator |
| `POST /api/events/:id/check-in` | Authorized event check-in staff |
| `GET /api/notifications` | Authenticated recipient |
| `GET /api/users/me` | Authenticated user |

The route list is illustrative and must be reconciled with the final API specification.

## 13. Organization Membership Changes

### 13.1 Membership assignment

A user's organization permissions come from the membership record.

The application must verify:

- The membership belongs to the requested organization.
- The membership belongs to the authenticated user.
- The membership is active.
- The role grants the requested permission.

A role in another organization must never be reused as authorization for the current organization.

### 13.2 Role changes

Role changes must be performed by an authorized organization actor.

The backend must:

1. Authenticate the requesting user.
2. Verify authority to manage the membership.
3. Confirm the target membership belongs to the same organization.
4. Validate the new role.
5. Prevent unauthorized OWNER assignment.
6. Preserve the one-owner invariant.
7. Update the membership transactionally.

### 13.3 Membership removal

After membership removal:

- The user immediately loses that organization's permissions.
- Other organization memberships remain unchanged.
- Existing authentication sessions need not all be revoked.
- Subsequent organization requests must fail authorization.
- The user's historical actions and related business records remain intact.

### 13.4 Ownership transfer

The organization must always have exactly one active owner.

Ownership transfer requires an atomic operation that:

1. Verifies the current owner's authority.
2. Verifies the new owner's eligibility.
3. Changes the new membership to OWNER.
4. Changes or removes the previous owner's ownership role.
5. Preserves exactly one active owner.
6. Commits both changes in one transaction.

The exact transfer workflow, acceptance process, and previous-owner role remain to be finalized.

## 14. Real-Time Authorization

Socket.IO connections and events must follow the same authorization rules as REST API operations.

Requirements:

- Authenticate connections.
- Associate the connection with a verified user identity.
- Join only authorized user and organization rooms.
- Verify organization membership before joining organization-specific rooms.
- Revalidate access when sensitive membership or account changes occur.
- Prevent users from subscribing to arbitrary room identifiers.
- Validate permissions before accepting sensitive client-emitted events.

Recommended room naming conventions:

```text
user:{userId}
organization:{organizationId}
event:{eventId}
```

Room identifiers are routing mechanisms, not security controls. Membership and authorization must be verified server-side.

If a user is removed from an organization or suspended, the server must remove or invalidate the relevant real-time access.

## 15. File and Media Authorization

Authorization applies to stored files as well as API data.

### Public media

Published event images and public organization logos may be publicly accessible.

### Private media

Organization verification documents must remain restricted.

The backend must:

- Verify the requesting user's permissions.
- Generate authorized access where required.
- Avoid exposing unrestricted permanent URLs.
- Validate upload ownership.
- Prevent one organization from modifying another organization's files.
- Validate file types and size restrictions independently of authorization.

Cloudinary storage configuration must enforce the intended public/private separation.

## 16. Authorization Failure Handling

Use consistent HTTP responses:

| Situation | Response |
|---|---|
| No valid authentication | 401 Unauthorized |
| Authenticated but insufficient permission | 403 Forbidden |
| Resource does not exist | 404 Not Found |
| Resource exists but is inaccessible | 403 or privacy-preserving 404 |
| Invalid business-state operation | 409 Conflict or appropriate validation response |

The application must not disclose whether private records exist when doing so could expose sensitive information.

Authorization failures must not reveal:

- Other organizations' names or records.
- Private participant information.
- Verification documents.
- Payment information.
- Internal permission configuration.

The backend must fail closed if required authorization data cannot be retrieved or verified.

## 17. Authorization Testing Strategy

Authorization must be tested independently from successful authentication.

### 17.1 Organization isolation tests

| Test ID | Scenario | Expected result |
|---|---|---|
| AUTHZ-001 | Organization A member accesses Organization A resource | Allowed if role permits |
| AUTHZ-002 | Organization A member accesses Organization B private resource | Denied |
| AUTHZ-003 | User has different roles in two organizations | Each role applies only to its organization |
| AUTHZ-004 | Removed member accesses organization resource | Denied |
| AUTHZ-005 | Suspended member accesses organization resource | Denied |
| AUTHZ-006 | User changes organization ID in request | Access denied unless separately authorized |

### 17.2 Role tests

| Test ID | Scenario | Expected result |
|---|---|---|
| AUTHZ-007 | Event Manager creates event | Allowed |
| AUTHZ-008 | Finance Manager creates event | Denied |
| AUTHZ-009 | Participant Coordinator checks in participant | Allowed |
| AUTHZ-010 | Participant Coordinator modifies payment result | Denied |
| AUTHZ-011 | Finance Manager views authorized financial records | Allowed |
| AUTHZ-012 | Event Manager accesses financial dashboard | Denied |
| AUTHZ-013 | Organization Administrator assigns OWNER role | Denied |
| AUTHZ-014 | Platform Administrator approves verification | Allowed |
| AUTHZ-015 | Organization Administrator approves own verification | Denied |

### 17.3 Participant ownership tests

| Test ID | Scenario | Expected result |
|---|---|---|
| AUTHZ-016 | Participant views own registration | Allowed |
| AUTHZ-017 | Participant views another user's registration | Denied |
| AUTHZ-018 | Participant cancels own eligible registration | Allowed |
| AUTHZ-019 | Participant cancels another user's registration | Denied |
| AUTHZ-020 | Participant views own payment status | Allowed |
| AUTHZ-021 | Participant views another user's payment | Denied |
| AUTHZ-022 | Participant accesses another user's QR ticket | Denied |

### 17.4 Sensitive-resource tests

| Test ID | Scenario | Expected result |
|---|---|---|
| AUTHZ-023 | Unrelated organization accesses verification document | Denied |
| AUTHZ-024 | Authorized platform administrator accesses verification document | Allowed |
| AUTHZ-025 | Authorized organization member accesses own verification document | Allowed |
| AUTHZ-026 | Public visitor accesses private verification file | Denied |
| AUTHZ-027 | Unauthorized user accesses finance API | Denied |
| AUTHZ-028 | User subscribes to another organization's Socket.IO room | Denied |
| AUTHZ-029 | Removed member continues using old WebSocket authorization | Denied |
| AUTHZ-030 | Unauthorized user modifies resource ID to another tenant's record | Denied |

### 17.5 General security tests

- Test every protected route for missing authorization middleware.
- Test direct API requests without using the frontend.
- Test manipulated UUIDs and organization IDs.
- Test role changes during active sessions.
- Test revoked and suspended memberships.
- Test unauthorized file access.
- Test unauthorized real-time room subscriptions.
- Test concurrent ownership transfer attempts.
- Test access after account suspension.
- Test authorization failures for safe error handling.

## 18. Database and Architecture Implications

The current logical database design supports the authorization model through:

- `users.platform_role`
- `organization_memberships.organization_id`
- `organization_memberships.user_id`
- `organization_memberships.role`
- `organization_memberships.status`
- Resource ownership foreign keys.
- Event-to-organization relationships.
- Registration-to-participant relationships.
- Payment-to-registration relationships.
- Notification recipient relationships.

Authorization must use these relationships rather than trusting client-supplied role names or organization identifiers.

The backend should retrieve the necessary membership and resource ownership information from the database.

No separate custom-permission table is required for the initial five-role model.

## 19. Implementation Sequence

1. Finalize the organization permission catalogue.
2. Implement authentication middleware integration.
3. Implement platform administrator authorization.
4. Implement organization membership authorization.
5. Implement centralized role-permission definitions.
6. Implement resource ownership checks.
7. Protect organization and event endpoints.
8. Protect registration and participant endpoints.
9. Protect payment and financial endpoints.
10. Protect verification documents and file operations.
11. Apply authorization to Socket.IO connections and rooms.
12. Add automated authorization tests.
13. Perform cross-organization isolation testing.
14. Review all protected API routes before deployment.

## 20. Final Design Decisions

| Decision | Design |
|---|---|
| Authorization model | RBAC + resource ownership + organization scoping |
| Organization roles | Five predefined roles |
| Custom roles | Excluded initially |
| Platform administrator | One role, equal permissions |
| Organization isolation | Strict |
| Participant access | Own account and associated resources |
| Default behavior | Deny |
| Enforcement location | Backend |
| Real-time authorization | Authenticated and room-scoped |
| Private verification files | Restricted |
| Payment modification | No manual success override |
| Ownership | Exactly one active owner per organization |

**Document status:** Initial authorization design established. The permission catalogue is the baseline for backend implementation. Ownership transfer and staff invitation details remain open for later workflow finalization.