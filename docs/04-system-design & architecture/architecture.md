# EthioConnect System Architecture

**Document ID:** EC-ARCH-001  
**Version:** 0.1  
**Status:** Initial Draft  
**Project:** EthioConnect  
**File:** `docs/04-system-design/architecture.md`

---

## 1. Purpose

This document defines the high-level technical architecture of EthioConnect. It describes the system's major components, their responsibilities, communication patterns, deployment environment, integration boundaries, and security considerations.

It serves as the architectural foundation for detailed system design and implementation.

## 2. Architectural Vision

EthioConnect will use a **modular monolithic architecture**.

The application will have a single backend deployment containing logically separated business modules. Each module will own its responsibilities and expose well-defined interfaces to other modules.

This approach is selected because it:

- Keeps development and deployment manageable for a small development team.
- Supports clear separation of business responsibilities.
- Reduces infrastructure and operational complexity.
- Makes testing and maintenance easier.
- Allows individual modules to evolve without prematurely introducing microservices.

### 2.1 Architecture principles

| Principle | Architectural approach |
|---|---|
| Modularity | Separate the backend into business modules |
| Separation of concerns | Keep routes, controllers, services, and repositories distinct |
| Security by design | Enforce authentication and authorization on the server |
| Data integrity | Use PostgreSQL transactions and database constraints |
| Maintainability | Keep modules focused and interfaces explicit |
| Scalability | Optimize and scale the monolith before considering service separation |
| Integration isolation | Communicate with external providers through dedicated adapters |
| Testability | Design modules and integrations to support automated testing |
| Cost awareness | Prefer managed services and affordable infrastructure |

## 3. High-Level System Architecture

The system consists of five major areas:

1. **Presentation layer:** React-based web application.
2. **Application layer:** Node.js and Express backend.
3. **Data layer:** Neon PostgreSQL accessed through Prisma.
4. **Integration layer:** Payment, OAuth, AI, media storage, and email services.
5. **Infrastructure layer:** Hosting, deployment, and operational services.

### 3.1 Logical architecture diagram

```mermaid
flowchart TB
    USER["Users<br/>Visitors · Participants<br/>Organization Staff · Admins"]

    subgraph PRESENTATION["PRESENTATION LAYER"]
        WEB["React Web Application"]
        PUBLIC["Public Pages"]
        PARTICIPANT["Participant Area"]
        ORG["Organization Dashboard"]
        ADMIN["Admin Dashboard"]
        WEB --> PUBLIC
        WEB --> PARTICIPANT
        WEB --> ORG
        WEB --> ADMIN
    end

    subgraph APPLICATION["APPLICATION LAYER · EXPRESS MODULAR MONOLITH"]
        API["REST API"]
        MW["Middleware<br/>Authentication · Authorization<br/>Validation · Rate Limiting"]
        MODULES["Business Modules<br/>Identity · Organizations · Events<br/>Registrations · Payments<br/>Notifications · AI · Media · Administration"]
        WS["WebSocket Server"]
        API --> MW --> MODULES
        MODULES <--> WS
    end

    subgraph DATA["DATA LAYER"]
        PRISMA["Prisma ORM"]
        DB[("Neon PostgreSQL")]
        PRISMA <--> DB
    end

    subgraph EXTERNAL["EXTERNAL SERVICES"]
        CHAPA["Chapa Payments"]
        CLOUD["Cloudinary"]
        OAUTH["Google / GitHub OAuth"]
        AI["External AI Provider"]
        EMAIL["Resend<br/>Future Email Delivery"]
    end

    USER --> WEB
    WEB <-->|HTTPS / JSON| API
    WEB <-->|Authenticated WebSocket| WS
    MODULES <--> PRISMA
    MODULES <--> CHAPA
    MODULES <--> CLOUD
    MODULES <--> OAUTH
    MODULES <--> AI
    MODULES -.-> EMAIL

    classDef user fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef frontend fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef backend fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef data fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef external fill:#f3e8ff,stroke:#9333ea,color:#581c87

    class USER user
    class WEB,PUBLIC,PARTICIPANT,ORG,ADMIN frontend
    class API,MW,MODULES,WS backend
    class PRISMA,DB data
    class CHAPA,CLOUD,OAUTH,AI,EMAIL external
```

## 4. Frontend Architecture

### 4.1 Technology

- React
- JavaScript
- Tailwind CSS
- React Router for navigation
- A lightweight HTTP client layer using the Fetch API or an appropriate library if later justified
- Lucide React for interface icons

Additional libraries will be introduced only when they solve a clear requirement.

### 4.2 Frontend responsibilities

The frontend is responsible for:

- Displaying public event and training information.
- Supporting participant registration and account management.
- Providing organization dashboards and management interfaces.
- Providing platform administration interfaces.
- Collecting and validating user input before submission.
- Communicating with backend REST APIs.
- Displaying real-time notifications and updates.
- Providing responsive and accessible interfaces.

The frontend must not be trusted to enforce business permissions, payment verification, or organization ownership.

### 4.3 Proposed frontend organization

```text
client/
├── public/
├── src/
│   ├── app/
│   │   ├── router/
│   │   ├── providers/
│   │   └── layouts/
│   ├── assets/
│   ├── components/
│   │   ├── common/
│   │   ├── forms/
│   │   └── feedback/
│   ├── features/
│   │   ├── auth/
│   │   ├── events/
│   │   ├── registrations/
│   │   ├── participants/
│   │   ├── organizations/
│   │   ├── notifications/
│   │   ├── payments/
│   │   ├── ai/
│   │   └── administration/
│   ├── services/
│   ├── hooks/
│   ├── utils/
│   └── styles/
├── package.json
└── ...
```

This is a proposed organization, not a final implementation structure. Feature modules may contain their own components, hooks, API functions, and validation logic.

## 5. Backend Architecture

### 5.1 Technology

- Node.js
- Express
- JavaScript with ES modules
- Prisma ORM
- PostgreSQL
- REST API
- WebSocket functionality

### 5.2 Backend architectural pattern

The backend will follow:

**Route → Middleware → Controller → Service → Repository → Database**

| Layer | Responsibility |
|---|---|
| Route | Defines API endpoints and connects middleware/controllers |
| Middleware | Authentication, authorization, validation, rate limiting |
| Controller | Handles HTTP requests and responses |
| Service | Implements business rules and application workflows |
| Repository | Handles database access and queries |
| Database | Persists application data |

Controllers should remain thin. Business decisions belong in services, while database operations belong in repositories.

### 5.3 Internal request flow

```mermaid
flowchart TD
    A["HTTP Request"] --> B["Express Router"]
    B --> C["Authentication Middleware"]
    C --> D["Authorization Middleware"]
    D --> E["Request Validation"]
    E --> F["Controller"]
    F --> G["Service"]
    G --> H["Repository"]
    H --> I["Prisma ORM"]
    I --> J[("PostgreSQL")]
    J --> I --> H --> G --> K["Controller Response"]
    K --> L["HTTP Response"]

    G -.-> M["External Service Adapter"]
    M -.-> N["External Provider"]

    classDef request fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef processing fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef storage fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef integration fill:#f3e8ff,stroke:#9333ea,color:#581c87

    class A,B,K,L request
    class C,D,E,F,G,H processing
    class I,J storage
    class M,N integration
```

### 5.4 Proposed backend organization

```text
server/
├── src/
│   ├── config/
│   ├── middleware/
│   ├── modules/
│   │   ├── auth/
│   │   ├── users/
│   │   ├── organizations/
│   │   ├── verification/
│   │   ├── staff/
│   │   ├── events/
│   │   ├── registrations/
│   │   ├── payments/
│   │   ├── notifications/
│   │   ├── media/
│   │   ├── ai/
│   │   └── administration/
│   ├── integrations/
│   │   ├── chapa/
│   │   ├── cloudinary/
│   │   ├── oauth/
│   │   ├── ai-provider/
│   │   └── email/
│   ├── websocket/
│   ├── utils/
│   ├── app.js
│   └── server.js
├── prisma/
├── tests/
├── package.json
└── ...
```

A typical business module may contain:

```text
events/
├── event.routes.js
├── event.controller.js
├── event.service.js
├── event.repository.js
├── event.validation.js
└── event.constants.js
```

The exact files will depend on module complexity. Small modules should not be split into unnecessary files.

### 5.5 Module responsibilities

| Module | Main responsibility |
|---|---|
| Auth | Registration, login, logout, OAuth, session management |
| Users | Participant and user profile management |
| Organizations | Organization profiles and lifecycle |
| Verification | Applications, evidence, review, correction and resubmission |
| Staff | Organization staff invitations, membership and predefined roles |
| Events | Event creation, editing, publishing, closure and cancellation |
| Registrations | Participant enrollment, eligibility and capacity |
| Payments | Chapa checkout, payment verification and webhook processing |
| Notifications | In-app notifications and announcements |
| Media | Secure file upload and Cloudinary integration |
| AI | AI-powered event descriptions, discovery and FAQ assistance |
| Administration | Platform-level organization, user and event management |

Modules may communicate through clearly defined service interfaces. Direct database access across module boundaries should be avoided where it creates tight coupling.

## 6. Database Architecture

### 6.1 Database technology

**Neon PostgreSQL** will be the primary relational database.

**Prisma** will provide:

- Database access through a generated client.
- Schema management and migrations.
- Type-safe query interfaces where supported.
- Relationship and transaction management.

### 6.2 Database design principles

The database design will follow these principles:

1. Use relational modeling for connected business data.
2. Apply appropriate primary and foreign keys.
3. Use database constraints to protect data integrity.
4. Use indexes for frequently queried fields.
5. Store timestamps consistently in UTC.
6. Use appropriate decimal precision for monetary values.
7. Use database transactions for multi-step operations.
8. Design for concurrent registration and payment workflows.
9. Keep sensitive credentials and secrets out of ordinary application records.
10. Scope organization-owned resources by their owning organization.

### 6.3 Multi-organization data isolation

EthioConnect is a multi-organization platform. Every organization-owned resource must be associated with the correct organization.

The backend must verify organization membership and permissions before allowing access to organization resources.

**Important:** A client-provided `organizationId` is not proof of authorization. The backend must independently verify the authenticated user's access.

The detailed membership model, including whether one user can belong to multiple organizations, will be finalized during requirements resolution and database design.

### 6.4 Database design boundary

This document does not define final database entities or relationships.

The ERD and database dictionary will be prepared after unresolved business rules, particularly registration capacity and pending payment reservations, have been settled.

## 7. External Integration Architecture

External services will be isolated behind integration adapters. Business modules should not depend directly on provider-specific implementation details.

### 7.1 Authentication and OAuth

Supported authentication methods:

- Email and password.
- Google OAuth.
- GitHub OAuth.

The backend will manage authentication, account linking, and authorization.

OAuth provider credentials must remain on the server. Duplicate email handling and account-linking security must be addressed in the authentication design.

Email verification is future-ready, but actual email delivery is postponed until a verified sending domain is available.

### 7.2 Chapa payment integration

Chapa will handle payment checkout and payment-related provider communication.

The payment module will:

1. Create a payment request through the backend.
2. Receive the provider checkout information.
3. Allow the participant to complete checkout.
4. Process the provider callback or webhook.
5. Verify payment status server-side.
6. Compare the verified amount and currency with the expected values.
7. Handle duplicate webhook events safely.
8. Update registration status only after successful verification.

**Security rule:** A browser redirect or frontend success message must never be treated as proof of payment.

Capacity reservation and pending-payment expiry policies remain unresolved and must be settled before implementing the registration/payment workflow.

### 7.3 Cloudinary media integration

Cloudinary will store uploaded media, such as:

- Organization logos.
- Organization verification documents.
- Event images.
- Other approved media.

The backend will authorize uploads and enforce file type, size, and ownership restrictions.

The database will store relevant metadata and Cloudinary identifiers or URLs, not file binaries.

Private verification documents must not be treated as publicly accessible media. Their access model will be defined in the media and security designs.

### 7.4 AI integration

An external AI provider will support:

- Event description assistance.
- Event discovery assistance.
- FAQ assistance based on approved platform information.

AI requests will pass through the backend rather than exposing provider credentials in the browser.

The AI module will enforce context boundaries and avoid treating generated output as verified business data.

AI must not invent:

- Event dates or locations.
- Registration availability.
- Payment status.
- Organization verification status.

If the system cannot retrieve reliable information, the assistant must communicate that limitation.

The provider, model, usage limits, and cost controls will be selected in a later design decision.

### 7.5 WebSocket integration

WebSocket functionality will initially run within the backend application deployment.

It will support:

- Real-time in-app notifications.
- Event announcements to registered participants.
- Live organization dashboard updates for registration and payment changes.

WebSocket connections must authenticate users and authorize access to the relevant notification channels or rooms.

Important events must be persisted in the database. WebSocket delivery is a real-time convenience, not the permanent record.

If the client disconnects, it should retrieve missed notifications through the normal API after reconnecting.

### 7.6 Email integration

Resend is the planned email provider.

Actual email delivery is postponed until the project has a verified sending domain and the required configuration.

The architecture should keep email delivery behind an integration interface so it can be enabled later without redesigning core business modules.

## 8. Communication Architecture

### 8.1 REST API

The frontend and backend will communicate over HTTPS using REST APIs.

JSON will be the standard request and response format.

Recommended initial API prefix:

```text
/api/v1
```

This is the proposed versioning convention. It allows future API evolution without immediately breaking existing clients.

### 8.2 API responsibilities

- Validate incoming requests.
- Authenticate protected requests.
- Authorize user actions.
- Execute business workflows.
- Return consistent response structures.
- Handle errors centrally.
- Avoid exposing internal stack traces or sensitive information.

A consistent error response format will be defined in the API specification.

### 8.3 Real-time communication

REST will handle normal application operations. WebSockets will handle live updates.

For example:

- REST creates an event registration.
- The payment module verifies the payment.
- The registration service updates the confirmed registration.
- The notification module persists a notification.
- The WebSocket server delivers the update to authorized connected clients.

This separation prevents WebSocket delivery from becoming the source of truth for business transactions.

## 9. Deployment Architecture

### 9.1 Planned hosting services

| Component | Planned provider | Responsibility |
|---|---|---|
| Frontend | Vercel | React web application |
| Backend | Render | Express API and WebSocket server |
| Database | Neon | PostgreSQL database |
| File storage | Cloudinary | Media and document storage |
| Payments | Chapa | Payment checkout and verification |
| OAuth | Google and GitHub | External identity providers |
| AI | Provider to be selected | AI-powered features |
| Email | Resend, later | Email delivery |

These are planned providers. Their free-tier limits, service availability, pricing, and production suitability must be checked before deployment.

### 9.2 Deployment diagram

```mermaid
flowchart TB
    USER["Browser / Mobile Browser"]

    subgraph VERCEL["VERCEL"]
        FRONT["React Application"]
    end

    subgraph RENDER["RENDER"]
        BACK["Express Backend"]
        REST["REST API"]
        SOCKET["WebSocket Server"]
        BACK --> REST
        BACK --> SOCKET
    end

    subgraph MANAGED["MANAGED DATA SERVICES"]
        DB[("Neon PostgreSQL")]
        MEDIA["Cloudinary"]
    end

    subgraph PROVIDERS["EXTERNAL PROVIDERS"]
        PAYMENT["Chapa"]
        IDENTITY["Google / GitHub"]
        AI["AI Provider"]
        EMAIL["Resend · Future"]
    end

    USER --> FRONT
    FRONT -->|"HTTPS API requests"| REST
    FRONT <-->|"WSS connection"| SOCKET

    BACK <--> DB
    BACK <--> MEDIA
    BACK <--> PAYMENT
    BACK <--> IDENTITY
    BACK <--> AI
    BACK -.-> EMAIL

    classDef client fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef server fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef data fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef external fill:#f3e8ff,stroke:#9333ea,color:#581c87

    class USER,FRONT client
    class BACK,REST,SOCKET server
    class DB,MEDIA data
    class PAYMENT,IDENTITY,AI,EMAIL external
```

### 9.3 Deployment considerations

- The frontend will use environment-specific backend API URLs.
- The backend must support persistent WebSocket connections.
- Production deployment must use HTTPS and secure WebSocket connections.
- Database connection settings must be configured securely.
- Provider secrets must be stored in backend environment variables.
- Deployment must account for provider connection limits and free-tier sleeping or resource restrictions.
- Production and development environments must use separate credentials and configurations.
- Payment webhook URLs must point to the deployed backend and be tested independently.

The exact Render service plan and WebSocket support configuration must be verified before production deployment.

## 10. Security Architecture

Security will be applied across all architectural layers.

### 10.1 Authentication

- Hash passwords using an appropriate password-hashing algorithm.
- Use secure session or token handling.
- Protect authentication endpoints against abuse.
- Secure OAuth callback handling.
- Prevent unsafe account linking.
- Keep authentication secrets on the backend.

### 10.2 Authorization

- Enforce role-based permissions on the backend.
- Verify organization membership before accessing organization resources.
- Restrict platform administration operations to authorized administrators.
- Enforce event and registration ownership rules.
- Do not rely on frontend route protection alone.

### 10.3 API security

- Validate and sanitize incoming data appropriately.
- Apply rate limiting to sensitive endpoints.
- Configure CORS for approved frontend origins.
- Use secure HTTP headers.
- Protect against common web vulnerabilities.
- Avoid exposing internal errors and secrets.

### 10.4 File security

- Validate file types and sizes.
- Restrict upload operations to authorized users.
- Verify organization ownership of uploaded documents.
- Protect private verification evidence.
- Avoid exposing storage credentials to the browser.

### 10.5 Payment security

- Verify payment status on the server.
- Validate amount and currency.
- Authenticate provider notifications according to Chapa's supported mechanism.
- Process webhook events idempotently.
- Never confirm registrations based only on frontend redirects.

### 10.6 Operational logging

The application will maintain operational logs for errors, failures, and system behavior.

Logs must not expose passwords, access tokens, provider secrets, or unnecessary personal information.

A general centralized business audit-log feature is not part of the initial scope. Verification application revision and correction history remains supported.

## 11. Error Handling and Reliability

The backend will implement centralized error handling.

Expected error categories include:

- Validation errors.
- Authentication errors.
- Authorization errors.
- Resource-not-found errors.
- Business-rule violations.
- Database errors.
- External provider failures.
- Unexpected internal errors.

The system should fail safely when external providers are unavailable.

Examples:

- A temporary AI outage must not prevent ordinary event browsing.
- A Cloudinary failure must not result in a false upload-success response.
- A Chapa verification failure must not confirm a paid registration.
- A WebSocket disconnection must not erase persisted notifications.

Critical workflows must preserve database consistency even when external services fail.

## 12. Scalability and Performance Strategy

The initial architecture will optimize for a modest production demonstration rather than premature large-scale infrastructure.

Planned strategies:

1. Add indexes to frequently queried database fields.
2. Use pagination for event and participant lists.
3. Avoid unnecessary database queries.
4. Use appropriate database transactions.
5. Control file upload sizes.
6. Limit AI requests and external provider calls.
7. Use efficient WebSocket connection management.
8. Monitor API response times and database performance.
9. Scale hosting resources when actual usage requires it.

Microservices, message brokers, and separate real-time infrastructure will only be considered when measurable requirements justify them.

## 13. Architecture Constraints and Assumptions

### 13.1 Constraints

- Limited development and hosting budget.
- No dedicated owned server or domain at the beginning.
- Dependence on external provider availability and account approval.
- Free-tier resource and usage limitations.
- Email sending postponed until a verified domain is available.
- Chapa payment methods depend on merchant account configuration.

### 13.2 Assumptions

- The first client will be a responsive web application.
- The backend will initially run as one deployable application.
- PostgreSQL will remain the primary database.
- External services will be accessed through backend integration modules.
- AI functionality will use an external provider.
- The platform will initially use English, with architecture prepared for future Amharic support.

## 14. Known Architectural Risks

| Risk | Mitigation |
|---|---|
| Free-tier hosting restrictions | Monitor limits and prepare an upgrade path |
| Database connection exhaustion | Configure connection pooling appropriately |
| Payment webhook failures | Verify payments and support safe reconciliation |
| Registration capacity race conditions | Use transactional and concurrency-safe operations |
| Unauthorized organization access | Enforce server-side membership and permission checks |
| Private document exposure | Use restricted storage access and authorization |
| AI inaccurate responses | Ground answers in approved platform data |
| WebSocket disconnections | Persist notifications and support reconnection |
| Provider outages | Handle failures gracefully and isolate integrations |
| Scope expansion | Use documented requirements and incremental delivery |

## 15. Architectural Decisions and Future Design Documents

The following detailed documents will extend this architecture:

| Document | Purpose |
|---|---|
| Architecture Decision Records (ADRs) | Record important technical decisions and trade-offs |
| Database ERD | Define entities, relationships and constraints |
| Database Dictionary | Document fields, types and meanings |
| API Specification | Define endpoints, requests, responses and errors |
| Authentication Design | Define login, OAuth, sessions and account linking |
| Authorization Design | Define roles, permissions and access boundaries |
| Payment Integration Design | Define Chapa workflows, webhooks and reconciliation |
| WebSocket Design | Define authentication, rooms and event delivery |
| AI Integration Design | Define grounding, provider usage and safety |
| UI/UX Design | Define user journeys, screens and design system |

## 16. Outstanding Architectural Questions

These questions must be resolved before the affected implementation begins:

1. **Organization membership:** Can one user belong to multiple organizations?
2. **Staff roles:** What are the exact predefined organization roles and permissions?
3. **Administrator access:** What is the initial platform administrator access model?
4. **Pending payment capacity:** When does a paid registration reserve a seat, and how long does that reservation last?
5. **Free registration:** Are free-event registrations automatically confirmed or subject to organization approval?
6. **Cancellation:** What happens to confirmed registrations and available capacity when participants cancel?
7. **Attendance:** What method will organizations use to record attendance?
8. **AI provider:** Which provider and model meet the project's cost and functionality requirements?
9. **Privacy:** What are the data retention and account deletion policies?
10. **Recovery:** What backup frequency, recovery objectives, and retention periods are appropriate?

These questions do not prevent documenting the overall architecture. However, affected modules must not be implemented using unapproved assumptions.

## 17. Conclusion

EthioConnect will begin as a secure, modular, cost-conscious web platform built around React, Express, PostgreSQL, and managed external services.

The modular monolith provides a practical foundation for implementing the platform incrementally while preserving clear boundaries between business responsibilities.

This architecture is the starting point for detailed design, not permission to skip requirements validation. Database entities, API contracts, and integration workflows will be designed from confirmed requirements and business rules.

---

**Document Control**

| Field | Value |
|---|---|
| Document ID | EC-ARCH-001 |
| Version | 0.1 |
| Status | Initial Draft |
| Owner | EthioConnect Project |
| Location | `docs/04-system-design/architecture.md` |
| Next review | After architecture decisions are reviewed |
