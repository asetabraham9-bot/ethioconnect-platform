# EthioConnect
## Software Requirements Specification (SRS)

**Document ID:** EC-SRS-001  
**Version:** 0.1  
**Status:** Initial Draft  
**Project:** EthioConnect  
**Document Type:** Software Requirements Specification

---

## 1. Introduction

### 1.1 Purpose

This document defines the functional and non-functional requirements for EthioConnect, a multi-organization training and event management platform.

It serves as the primary reference for system analysis, architecture, database design, UI/UX design, implementation, and testing.

### 1.2 Project Overview

EthioConnect enables organizations to publish and manage training programs and events while allowing participants to discover opportunities, register individually, and manage their registrations.

The platform also provides organization verification, payment processing, real-time notifications, and AI-powered assistance.

### 1.3 Problem Statement

Many Ethiopian organizations rely on manual or disconnected processes to advertise training programs, register participants, manage events, communicate updates, and collect payments.

Some organizations also lack the resources to develop and maintain independent digital platforms.

EthioConnect aims to provide a shared, accessible platform for these activities.

### 1.4 Project Objectives

- Provide a centralized platform for training and event discovery.
- Enable organizations to manage their profiles, staff, programs, and events.
- Simplify participant registration and payment.
- Support Ethiopian payment services through Chapa.
- Provide real-time communication and notifications.
- Introduce practical AI-powered assistance.
- Demonstrate secure, maintainable, production-oriented software engineering.

### 1.5 Scope

**Included:**
- Multi-organization management.
- Organization verification.
- Organization staff management with predefined roles.
- Training and event management.
- Individual participant registration.
- Custom registration questions.
- Free and paid registration.
- Chapa payment integration.
- Cloudinary file and image storage.
- Google and GitHub OAuth.
- Email/password authentication.
- In-app notifications and WebSockets.
- AI event description assistant.
- AI event discovery assistant.
- AI FAQ assistant.
- Platform administration and event moderation.
- Automated testing, deployment, and documentation.

**Excluded from initial scope:**
- Native Android and iOS applications.
- Group registration on behalf of other participants.
- QR-code tickets.
- Refund processing for cancelled events.
- User reporting of organizations, events, or content.
- General centralized audit-log functionality.
- Super Admin and Moderator role hierarchy.
- Public directory of verified organizations.
- Custom, individually configurable organization permissions.
- Microservices architecture.

---

## 2. Stakeholders and User Classes

| Stakeholder | Responsibilities |
|---|---|
| Platform Administrator | Manage users, organizations, verification, and event moderation |
| Organization Owner | Manage the organization and its staff |
| Organization Staff | Perform assigned organizational activities |
| Participants | Discover events and register individually |
| Payment Provider | Process payments through Chapa |
| AI Provider | Support AI-powered platform features |
| Platform Operator | Maintain deployment and technical operations |

### 2.1 Organization Categories

The platform should support:
- Universities and colleges.
- Government institutions.
- NGOs and nonprofit organizations.
- Private training centers.
- Private companies and businesses.
- Community-based organizations.
- Professional associations.
- Other legally established organizations.

The category system must be extensible.

---

## 3. Functional Requirements

### 3.1 Authentication and Accounts

- FR-AUTH-001: Users shall register using email and password.
- FR-AUTH-002: Users shall be able to authenticate using Google OAuth.
- FR-AUTH-003: Users shall be able to authenticate using GitHub OAuth.
- FR-AUTH-004: The system shall support secure logout and session management.
- FR-AUTH-005: The system shall support role-based access control.
- FR-AUTH-006: The system shall prevent unauthorized access to protected resources.
- FR-AUTH-007: Email verification shall be supported by the future architecture; actual email sending is postponed.

### 3.2 Organization Management

- FR-ORG-001: Organizations shall be able to submit registration applications.
- FR-ORG-002: Organizations shall select their category.
- FR-ORG-003: Organizations shall maintain their profiles.
- FR-ORG-004: Organizations shall upload logos and verification documents.
- FR-ORG-005: Organizations shall submit category-specific verification evidence.
- FR-ORG-006: Authorized administrators shall review verification applications.
- FR-ORG-007: Administrators shall approve, reject, or return applications for correction.
- FR-ORG-008: Organizations shall edit and resubmit returned applications.
- FR-ORG-009: Organizations shall access their dashboard while unverified.
- FR-ORG-010: Unverified organizations shall be restricted from publishing events and accepting registrations.
- FR-ORG-011: Authorized administrators shall suspend and reactivate organizations.
- FR-ORG-012: Suspended organizations shall not publish events or accept new registrations.

### 3.3 Organization Staff Management

- FR-STAFF-001: Organizations shall support multiple staff accounts.
- FR-STAFF-002: Authorized organization administrators shall invite staff.
- FR-STAFF-003: Staff members shall receive predefined roles.
- FR-STAFF-004: Staff access shall be restricted according to assigned permissions.
- FR-STAFF-005: Custom permission creation shall not be included in the initial scope.

### 3.4 Event and Training Management

- FR-EVENT-001: Approved organizations shall create and manage events.
- FR-EVENT-002: The platform shall support training programs, workshops, conferences, seminars, and other events.
- FR-EVENT-003: Events shall support physical, online, and hybrid formats.
- FR-EVENT-004: Events shall contain relevant information, including title, description, objectives, agenda, schedule, venue or online access information, and images.
- FR-EVENT-005: Organizations shall save unpublished event drafts.
- FR-EVENT-006: Organizations shall publish eligible events.
- FR-EVENT-007: Events shall support limited or unlimited capacity.
- FR-EVENT-008: Organizations shall define registration opening and closing dates.
- FR-EVENT-009: Organizations shall define event eligibility requirements.
- FR-EVENT-010: Events shall support free and paid registration.
- FR-EVENT-011: Organizations shall cancel events and provide a reason.
- FR-EVENT-012: The system shall support event lifecycle management.
- FR-EVENT-013: Organizations shall manage event participants and attendance.
- FR-EVENT-014: Participants shall be able to search and filter events by category, location, date, organization, and price.

### 3.5 Participant Management and Registration

- FR-REG-001: Visitors shall browse publicly available events without an account.
- FR-REG-002: Participants shall authenticate before registering.
- FR-REG-003: Participants shall register individually only.
- FR-REG-004: Organizations shall configure custom registration questions.
- FR-REG-005: The system shall validate submitted registration information.
- FR-REG-006: Participants shall view their registration history.
- FR-REG-007: Participants shall request registration cancellation.
- FR-REG-008: The system shall prevent duplicate active registrations for the same participant and event.
- FR-REG-009: The system shall enforce event registration quotas.
- FR-REG-010: Registration shall close automatically when the participant quota is reached.
- FR-REG-011: Organizations shall be able to close registration manually.

### 3.6 Payment Management

- FR-PAY-001: The system shall support paid event registration through Chapa.
- FR-PAY-002: Participants shall proceed to payment after submitting an eligible paid-event registration.
- FR-PAY-003: The backend shall initialize payment transactions.
- FR-PAY-004: The backend shall independently verify payment status.
- FR-PAY-005: The system shall verify payment amount and currency.
- FR-PAY-006: Unverified or failed payments shall not create confirmed registrations.
- FR-PAY-007: Successful verified payments shall result in registration confirmation.
- FR-PAY-008: The system shall prevent duplicate payment processing.
- FR-PAY-009: The system shall prevent event quotas from being exceeded during concurrent registration attempts.
- FR-PAY-010: Participants shall view payment status and transaction history.
- FR-PAY-011: The initial system shall not support refunds for cancelled events.

### 3.7 File and Image Management

- FR-FILE-001: The system shall support organization logos, event images, and verification documents.
- FR-FILE-002: Cloudinary shall provide external file storage.
- FR-FILE-003: File uploads shall be authorized and validated by the backend.
- FR-FILE-004: Sensitive storage credentials shall not be exposed to the frontend.

### 3.8 Notifications and Communication

- FR-NOT-001: The system shall provide in-app notifications.
- FR-NOT-002: Participants shall receive registration confirmations.
- FR-NOT-003: Participants shall receive payment success or failure notifications.
- FR-NOT-004: Participants shall receive event cancellation and schedule-change notifications.
- FR-NOT-005: Users shall receive relevant registration opening and closing notifications.
- FR-NOT-006: Organizations shall receive verification status updates.
- FR-NOT-007: Organizations shall send announcements to registered participants.
- FR-NOT-008: WebSockets shall support real-time notification delivery.
- FR-NOT-009: The system shall support live organization-dashboard updates.
- FR-NOT-010: Actual email notification delivery is postponed.

### 3.9 Artificial Intelligence

- FR-AI-001: The system shall provide an AI event description assistant.
- FR-AI-002: Organizations shall review AI-generated descriptions before publication.
- FR-AI-003: The system shall provide an AI event discovery assistant.
- FR-AI-004: The system shall provide an AI FAQ assistant.
- FR-AI-005: The FAQ assistant shall use approved platform and event information.
- FR-AI-006: AI responses shall not invent event details, payment status, or registration availability.

### 3.10 Platform Administration

- FR-ADMIN-001: Authorized administrators shall manage organization verification.
- FR-ADMIN-002: Administrators shall manage user accounts.
- FR-ADMIN-003: Administrators shall suspend and reactivate user accounts.
- FR-ADMIN-004: Administrators shall review inappropriate events.
- FR-ADMIN-005: Administrators shall hide or remove inappropriate events.
- FR-ADMIN-006: Administrators shall manage organization suspension and reactivation.
- FR-ADMIN-007: Organization verification correction history shall remain available.

---

## 4. Business Rules

| ID | Business rule |
|---|---|
| BR-ORG-001 | Unverified organizations may manage profiles and drafts but cannot publish or accept registrations. |
| BR-ORG-002 | All supported organization categories may apply for registration and verification. |
| BR-ORG-003 | Organizations support multiple staff accounts with predefined roles. |
| BR-ORG-004 | Verification evidence varies by organization category. |
| BR-ORG-005 | Returned verification applications are corrected and resubmitted as the same application. |
| BR-REG-001 | Participants register individually. |
| BR-REG-002 | Organizations may configure custom event registration questions. |
| BR-REG-003 | QR-code tickets are not issued. |
| BR-EVENT-001 | Organizations configure event participant quotas. |
| BR-EVENT-002 | Registration closes automatically when the quota is reached. |
| BR-PAY-001 | The initial scope does not support refunds for cancelled events. |
| BR-PAY-002 | Paid registration is confirmed only after backend payment verification. |
| BR-PAY-003 | Failed or unverified payments do not count as confirmed registrations. |
| BR-NOT-001 | In-app notifications and WebSockets support real-time communication. |
| BR-AI-001 | AI-generated content must be reviewed before publication. |
| BR-AI-002 | AI answers must be grounded in approved information. |

---

## 5. Non-Functional Requirements

### 5.1 Security

- NFR-SEC-001: Passwords shall be securely hashed.
- NFR-SEC-002: Protected resources shall enforce authorization.
- NFR-SEC-003: Inputs shall be validated and sanitized appropriately.
- NFR-SEC-004: Sensitive configuration shall be stored in environment variables or secure provider configuration.
- NFR-SEC-005: Authentication and sensitive endpoints shall implement appropriate rate limiting.
- NFR-SEC-006: Payment verification shall be performed server-side.

### 5.2 Performance

- NFR-PERF-001: Common pages and API operations shall respond efficiently under expected demonstration traffic.
- NFR-PERF-002: Database queries shall be optimized for common access patterns.

### 5.3 Usability and Accessibility

- NFR-USE-001: The interface shall support desktop, tablet, and mobile screens.
- NFR-USE-002: The interface shall follow WCAG 2.2 AA guidelines where practical.
- NFR-USE-003: User workflows shall provide clear validation and error feedback.

### 5.4 Reliability and Data Integrity

- NFR-REL-001: Third-party failures shall be handled gracefully.
- NFR-REL-002: Duplicate registrations and incorrect payment confirmations shall be prevented.
- NFR-REL-003: Critical registration and payment operations shall maintain data consistency.

### 5.5 Maintainability and Scalability

- NFR-MNT-001: The backend shall use a modular monolith architecture.
- NFR-MNT-002: Backend modules shall follow Route → Controller → Service → Repository separation.
- NFR-MNT-003: The project shall include automated tests and technical documentation.
- NFR-SCAL-001: The architecture shall allow future growth without requiring an immediate migration to microservices.

### 5.6 Localization

- NFR-LOC-001: English shall be the initial interface language.
- NFR-LOC-002: The architecture shall allow future Amharic localization.
- NFR-LOC-003: Ethiopian Birr (ETB) shall be the initial event pricing and payment currency.

### 5.7 Monitoring and Recovery

- NFR-MON-001: Application errors and important operational events shall be observable.
- NFR-REC-001: The system shall have a documented database backup and recovery strategy.

---

## 6. Technical Constraints

| Component | Selected technology |
|---|---|
| Frontend | React, JavaScript, Tailwind CSS |
| Backend | Node.js, Express |
| Database | Neon PostgreSQL |
| ORM | Prisma |
| File storage | Cloudinary |
| Authentication | Local authentication, Google OAuth, GitHub OAuth |
| Payments | Chapa |
| Real-time | WebSockets |
| AI | External AI API, provider to be selected |
| UI/UX | Google Stitch |
| Testing | Vitest, Supertest, React Testing Library, Playwright |
| Version control | Git and GitHub |
| Frontend hosting | Vercel |
| Backend hosting | Render |

---

## 7. Assumptions and Dependencies

- Organizations have access to the internet and valid organizational information.
- Chapa account access and payment methods depend on provider approval and availability.
- Google and GitHub OAuth require correctly configured provider applications.
- Cloudinary availability and limits depend on the selected account plan.
- Actual email sending requires an appropriate verified sending domain.
- AI functionality depends on an external AI provider and its availability.
- Hosting free-tier limits may affect availability and performance.

---

## 8. Outstanding Requirements

The following details require clarification before final system design:

1. Exact predefined organization staff roles and their permissions.
2. Exact platform administrator access model.
3. Registration approval behavior for free events and paid events.
4. How long a pending payment reserves event capacity, and how expired reservations release capacity.
5. Exact payment cancellation and retry behavior.
6. Event attendance recording method.
7. Participant cancellation rules and their effect on event capacity.
8. Organization-specific verification document requirements.
9. AI provider, model, and usage limits.
10. WebSocket authorization and connection behavior.
11. Detailed privacy, data retention, and account deletion policies.
12. Detailed performance and availability targets.

These are open questions, not confirmed requirements.

---

## 9. Requirements Approval

This document is an initial requirements draft based on stakeholder discovery.

It must be reviewed and approved before being treated as the final baseline for architecture and implementation.

**Document status:** Initial Draft  
**Next revision:** 0.2, after requirements review and resolution of outstanding questions.