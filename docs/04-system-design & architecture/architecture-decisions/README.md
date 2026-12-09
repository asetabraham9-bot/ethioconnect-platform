# EthioConnect Architecture Decision Register

**Document ID:** EC-ADR-001  
**Version:** 0.1  
**Status:** Initial Draft  
**Project:** EthioConnect  
**File:** `docs/04-system-design/architecture-decisions/README.md`

---

## 1. Purpose

This document records important architectural decisions made during EthioConnect's design.

Each Architecture Decision Record (ADR) documents:

- The context behind a decision.
- The decision itself.
- Alternatives considered.
- Reasons for choosing the selected approach.
- Consequences and implementation considerations.

Decisions should be revisited when requirements, technical constraints, or project circumstances materially change.

## 2. Decision Status

| Status | Meaning |
|---|---|
| Accepted | Confirmed architectural direction |
| Proposed | Recommended, awaiting confirmation |
| Pending | Requires further investigation or a business decision |
| Superseded | Replaced by a later decision |

## 3. Architecture Decision Records

### ADR-001: Use a Modular Monolithic Architecture

<badge color="success">Accepted</badge>

**Date:** 2026-12-06

**Context**

EthioConnect needs multiple interconnected business capabilities, including authentication, organizations, events, registrations, payments, notifications, and AI.

A microservices architecture would introduce additional deployment, communication, monitoring, and infrastructure complexity.

**Decision**

Use a modular monolithic backend.

All initial backend business modules will run within one deployable Node.js/Express application while maintaining clear internal boundaries.

**Alternatives considered**

| Alternative | Reason not selected |
|---|---|
| Microservices | Excessive initial infrastructure and operational complexity |
| Traditional monolith without modules | Poor separation of business responsibilities |
| Serverless functions for every module | Unnecessary fragmentation for the initial application |

**Consequences**

- One backend application is easier to deploy and maintain.
- Modules can be developed and tested independently.
- Shared database transactions are straightforward.
- Module boundaries must be respected to avoid tight coupling.
- Microservices may be considered later if measurable requirements justify them.

---

### ADR-002: Use Layered Backend Architecture

<badge color="success">Accepted</badge>

**Date:** 2026-12-06

**Context**

The backend needs predictable code organization and clear separation between HTTP handling, business logic, and database access.

**Decision**

Use the following backend request flow:

`Route → Middleware → Controller → Service → Repository → Database`

**Responsibilities**

| Layer | Responsibility |
|---|---|
| Route | Defines endpoints |
| Middleware | Authentication, authorization, validation and request processing |
| Controller | Handles HTTP requests and responses |
| Service | Implements business rules |
| Repository | Performs database operations |
| Database | Stores persistent application data |

**Alternatives considered**

- Putting business logic directly inside route handlers.
- Combining controllers and services.
- Allowing controllers to execute database queries directly.

**Consequences**

- Business logic becomes easier to test.
- Database implementation can evolve with less impact on controllers.
- The architecture introduces some additional files and structure.
- Avoid creating unnecessary abstractions for simple operations.

---

### ADR-003: Use React and Express with REST API Communication

<badge color="success">Accepted</badge>

**Date:** 2026-12-06

**Context**

EthioConnect needs a responsive web interface and a backend that can serve different user experiences while keeping business rules centralized.

**Decision**

Use:

- React and JavaScript for the frontend.
- Tailwind CSS for styling.
- Node.js and Express for the backend.
- REST APIs using JSON for normal client-server communication.

The frontend and backend will be separate applications within the same Git repository.

**Alternatives considered**

- Server-rendered application with tightly coupled frontend and backend.
- A single frontend framework handling both presentation and backend business operations.
- GraphQL as the initial API communication approach.

**Consequences**

- Frontend and backend can be developed independently.
- Backend APIs can support future clients.
- Business rules remain centralized.
- API contracts must be documented and tested.
- Frontend deployment can be independent of backend deployment.

**Proposed API prefix**

`/api/v1`

This prefix is recommended for the initial API version. Its final adoption will be reflected in the API specification.

---

### ADR-004: Use PostgreSQL with Prisma ORM

<badge color="success">Accepted</badge>

**Date:** 2026-12-06

**Context**

EthioConnect manages interconnected data, including users, organizations, events, registrations, and payments.

These relationships require reliable relational data management and transaction support.

**Decision**

Use:

- Neon PostgreSQL as the managed relational database.
- Prisma as the ORM and database access layer.

**Alternatives considered**

| Alternative | Reason not selected |
|---|---|
| MongoDB | Relational consistency and transaction requirements favor PostgreSQL |
| Raw SQL for all operations | Prisma provides a structured database access layer |
| Self-hosted PostgreSQL | Adds infrastructure maintenance and hosting costs |

**Consequences**

- Relational constraints help protect data integrity.
- Transactions support critical workflows.
- Prisma migrations will manage schema changes.
- Database connection pooling must be configured appropriately.
- Complex queries may use carefully reviewed SQL when necessary.

**Important boundary**

This decision does not finalize database entities, relationships, or field definitions. Those belong in the ERD and database dictionary.

---

### ADR-005: Isolate External Providers Behind Integration Adapters

<badge color="success">Accepted</badge>

**Date:** 2026-12-06

**Context**

EthioConnect depends on several external services, including Chapa, Cloudinary, Google OAuth, GitHub OAuth, and an AI provider.

Directly coupling business modules to provider-specific implementations would make testing, maintenance, and future provider replacement harder.

**Decision**

Create dedicated integration adapters within the backend.

Examples:

- `integrations/chapa/`
- `integrations/cloudinary/`
- `integrations/oauth/`
- `integrations/ai-provider/`
- `integrations/email/`

Business modules will communicate with these adapters through controlled interfaces.

**Alternatives considered**

- Calling external APIs directly from controllers.
- Embedding provider-specific logic throughout business services.
- Building a separate microservice for every integration.

**Consequences**

- Provider-specific code remains isolated.
- External integrations can be tested independently.
- Provider changes have less impact on business modules.
- Each adapter must handle timeouts, errors, and provider responses safely.

---

### ADR-006: Run Initial WebSocket Functionality Within the Backend Deployment

<badge color="success">Accepted</badge>

**Date:** 2026-12-06

**Context**

EthioConnect requires real-time notifications, participant announcements, and organization dashboard updates.

A separate real-time service would introduce additional deployment and infrastructure requirements.

**Decision**

Initially host the WebSocket server within the Express backend deployment.

REST APIs will handle ordinary operations, while WebSockets will deliver live updates.

**Alternatives considered**

- Polling the backend repeatedly.
- Server-Sent Events.
- A separate WebSocket microservice.
- A managed real-time messaging platform.

**Consequences**

- One backend deployment handles REST and WebSocket communication.
- Authentication and authorization must apply to WebSocket connections.
- Important notifications must be persisted in the database.
- Reconnection must allow clients to retrieve missed notifications.
- Deployment infrastructure must support persistent WebSocket connections.
- Multiple backend instances may eventually require shared messaging or a compatible coordination mechanism.

---

### ADR-007: Use Managed Hosting Services for the Initial Deployment

<badge color="success">Accepted</badge>

**Date:** 2026-12-06

**Context**

The project has a limited infrastructure budget and does not initially have a dedicated server or domain.

**Decision**

Use the following planned deployment providers:

| Component | Provider |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| PostgreSQL | Neon |
| Media storage | Cloudinary |

External providers will handle payment, OAuth, AI, and future email delivery.

**Alternatives considered**

- Self-hosting all infrastructure.
- Renting and maintaining a dedicated server.
- Deploying all components to one provider.

**Consequences**

- Less infrastructure administration.
- Independent frontend and backend deployments.
- Dependence on external provider availability and pricing.
- Provider limits and free-tier restrictions must be monitored.
- Production deployment settings must be verified before launch.

This decision identifies the initial hosting direction, not a guarantee that every provider's free tier will satisfy production requirements.

---

### ADR-008: Postpone Actual Email Delivery but Keep the Architecture Ready

<badge color="success">Accepted</badge>

**Date:** 2026-12-06

**Context**

EthioConnect may eventually need email verification and transactional email notifications. However, the project does not currently have a verified sending domain.

**Decision**

Design the authentication and notification architecture to support future email delivery through Resend, but postpone actual email sending.

Email-dependent functionality must not be falsely presented as operational before the provider is configured and tested.

**Alternatives considered**

- Implement email delivery immediately without a verified sending domain.
- Remove email-related architecture entirely.
- Use another unverified email provider.

**Consequences**

- The system can be extended later without redesigning core modules.
- Email delivery will not block initial development.
- Email-dependent requirements must be clearly identified.
- Future implementation will require domain verification, provider credentials, and delivery testing.

---

## 4. Pending Architecture Decisions

The following decisions require additional requirements analysis or technical investigation.

| ID | Decision area | What must be resolved |
|---|---|---|
| ADR-009 | Authentication strategy | Exact session/token approach, refresh and cookie policies |
| ADR-010 | Authorization model | Organization roles, permissions and administrator access |
| ADR-011 | Registration capacity | Seat reservation during pending payments and expiry behavior |
| ADR-012 | Payment reliability | Webhook reconciliation, retry and failure handling |
| ADR-013 | AI provider | Provider, model, cost controls and grounding approach |
| ADR-014 | WebSocket authorization | Connection authentication, rooms, event access and reconnection |
| ADR-015 | File access | Public and private media access policies |
| ADR-016 | Privacy and recovery | Data retention, account deletion, backups and recovery objectives |

These are not approved implementation decisions. They will be addressed in the relevant detailed design documents.

## 5. Decision Review Rules

1. Every major architectural change should have a documented reason.
2. Accepted decisions should not be changed silently.
3. A superseded decision should link to its replacement.
4. Security-sensitive decisions must be reviewed before implementation.
5. Business rules take priority over technical convenience.
6. Implementation tools and AI assistants must follow accepted decisions unless the project owner approves a change.

## 6. Current Decision Summary

| Architecture area | Current direction | Status |
|---|---|---|
| Overall architecture | Modular monolith | Accepted |
| Backend structure | Layered architecture | Accepted |
| Frontend | React + JavaScript + Tailwind | Accepted |
| Backend | Node.js + Express | Accepted |
| Database | Neon PostgreSQL + Prisma | Accepted |
| API communication | REST + JSON | Accepted |
| External services | Integration adapters | Accepted |
| Real-time communication | WebSockets within backend | Accepted |
| Hosting | Vercel + Render + Neon + Cloudinary | Accepted |
| Email delivery | Postponed, future-ready | Accepted |
| API version prefix | `/api/v1` | Proposed |
| Authentication details | To be designed | Pending |
| Database schema | To be designed | Pending |

---

**Document Control**

| Field | Value |
|---|---|
| Document ID | EC-ADR-001 |
| Version | 0.1 |
| Status | Initial Draft |
| Owner | EthioConnect Project |
| Location | `docs/04-system-design/architecture-decisions/README.md` |
| Next review | During detailed system design |
