# EthioConnect Glossary

**Document ID:** EC-GL-001  
**Version:** 0.1  
**Status:** Initial Draft  
**Parent Document:** EC-SRS-001

## 1. Purpose

This document defines important terms, abbreviations, and concepts used throughout the EthioConnect project.

All project documentation, source code, API responses, and database design should use these definitions consistently.

## 2. General Platform Terminology

| Term | Definition |
|---|---|
| EthioConnect | A multi-organization training and event management platform connecting organizations with participants. |
| Platform | The complete EthioConnect application and its supporting services. |
| User | Any person who has an account and interacts with the platform. |
| Visitor | A person who accesses publicly available platform information without necessarily having an account. |
| Participant | An authenticated user who discovers and registers for events or training programs. |
| Organization | An institution, company, association, or other eligible entity that uses the platform to publish and manage opportunities. |
| Organization Owner | The user responsible for managing an organization's account and staff. |
| Organization Staff | A user invited to perform authorized organizational activities. |
| Platform Administrator | An authorized user responsible for platform-level management and moderation. |
| External Provider | A third-party service integrated with EthioConnect, such as Chapa, Cloudinary, Google, GitHub, or an AI provider. |

## 3. Organization and Verification Terminology

| Term | Definition |
|---|---|
| Organization Category | The classification of an organization, such as university, government institution, NGO, private company, or training center. |
| Organization Profile | The information describing an organization, including its name, description, category, contact details, and logo. |
| Organization Verification | The administrative process used to review an organization's identity and supporting evidence. |
| Verification Application | The submitted organization information and supporting documents awaiting administrative review. |
| Unverified Organization | An organization that has not yet received approval to publish opportunities. |
| Verified Organization | An organization whose verification application has been approved. |
| Verification Evidence | Documents or information submitted to support an organization's eligibility. |
| Correction Request | An administrator's request for an organization to correct missing or incorrect application information. |
| Application Resubmission | The submission of a corrected existing verification application for another review. |
| Application History | The retained record of application submissions, corrections, and status changes. |
| Organization Suspension | A restriction preventing an organization from performing specified platform activities, including publishing new events and accepting new registrations. |
| Organization Reactivation | The restoration of an organization's permitted activities after suspension. |
| Staff Invitation | A request from an organization to allow another user to join its staff. |
| Predefined Role | A predefined collection of permissions assigned to an organization staff member. |
| Role-Based Access Control (RBAC) | An authorization approach in which access is granted according to assigned roles and permissions. |

## 4. Event and Training Terminology

| Term | Definition |
|---|---|
| Event | A scheduled activity published by an organization for participants. |
| Training Program | An organized learning activity offered by an organization. |
| Workshop | A practical learning or collaborative activity. |
| Conference | An organized gathering involving presentations, discussions, or professional sessions. |
| Seminar | An organized session focused on presenting and discussing a particular subject. |
| Event Category | The classification of an event or training opportunity. |
| Event Format | The delivery method of an event: physical, online, or hybrid. |
| Physical Event | An event that takes place at a physical venue. |
| Online Event | An event conducted through an online platform. |
| Hybrid Event | An event offering both physical and online participation. |
| Event Draft | An unpublished event saved for later editing or publication. |
| Published Event | An event made publicly available to eligible visitors. |
| Event Lifecycle | The sequence of statuses through which an event progresses. |
| Registration Period | The period during which participants are allowed to register for an event. |
| Registration Quota | The maximum number of confirmed participants permitted for an event. |
| Unlimited Capacity | An event configuration without a fixed participant quota. |
| Registration Closure | The state in which an event no longer accepts new registrations. |
| Event Cancellation | The termination of a planned or published event. |
| Event Moderation | Administrative review and control of published event content. |
| Attendance | The recorded participation of a registered participant in an event. |

## 5. Registration and Participant Terminology

| Term | Definition |
|---|---|
| Registration | A participant's request or record for joining an event. |
| Individual Registration | A registration submitted for one participant only. |
| Registration Status | The current state of a registration, such as pending, confirmed, failed, or cancelled, according to the approved workflow. |
| Pending Registration | A registration awaiting completion of a required process. |
| Confirmed Registration | A registration accepted according to the event's registration policy. |
| Duplicate Registration | An additional active registration attempt by a participant for the same event. |
| Custom Registration Question | An organization-defined question presented to participants during event registration. |
| Registration Response | An answer submitted by a participant to a custom registration question. |
| Registration History | A participant's record of previous and current event registrations. |
| Cancellation Request | A participant's request to withdraw from an event. |
| Digital Registration Confirmation | An electronic record or notification confirming a registration status. |

## 6. Payment Terminology

| Term | Definition |
|---|---|
| Free Event | An event that does not require participant payment. |
| Paid Event | An event requiring payment to complete registration. |
| Payment | A financial transaction initiated to pay for a paid event. |
| Payment Provider | An external service responsible for processing payments. |
| Chapa | The selected payment gateway for the initial EthioConnect implementation. |
| Checkout | The process through which a participant initiates payment using the payment provider. |
| Payment Verification | The backend process of independently confirming a transaction with the payment provider. |
| Payment Status | The current state of a payment, such as pending, successful, failed, or otherwise unresolved. |
| Webhook | An HTTP notification sent by an external service to an application when a specified event occurs. |
| Webhook Authentication | The process of validating that a webhook request genuinely comes from the expected provider. |
| Idempotency | A property that ensures processing the same operation repeatedly does not create unintended duplicate effects. |
| Payment Retry | A new payment attempt following an eligible failed or incomplete attempt. |
| Payment Reference | An identifier used to associate a payment with its provider transaction and internal registration. |
| Currency | The monetary unit used for a transaction. The initial platform currency is Ethiopian Birr (ETB). |
| Refund | The return of previously collected payment to a participant. Refund processing is excluded from the initial scope. |

## 7. File and Media Terminology

| Term | Definition |
|---|---|
| Media File | An image or other supported file uploaded to the platform. |
| Cloudinary | The selected external cloud service for storing and delivering media files. |
| Upload Authorization | Backend validation that determines whether a user is permitted to upload a file. |
| Public ID | Cloudinary's identifier for a stored media asset. |
| File Metadata | Information about a stored file, such as its URL, public ID, type, and ownership. |

## 8. Notification and Real-Time Terminology

| Term | Definition |
|---|---|
| Notification | A message informing a user about a relevant platform event or status change. |
| In-App Notification | A notification stored and displayed within the EthioConnect application. |
| Announcement | An organization-created message distributed to registered participants of an event. |
| Real-Time Update | Information delivered to connected users shortly after a relevant system change. |
| WebSocket | A communication protocol supporting persistent, two-way communication between a client and server. |
| WebSocket Connection | An active communication connection between a client application and the backend. |
| Reconnection | The process of restoring a WebSocket connection after disconnection. |
| Notification Persistence | Storing notifications so they remain accessible even when a user is offline. |

## 9. Artificial Intelligence Terminology

| Term | Definition |
|---|---|
| Artificial Intelligence (AI) | Technology used to perform tasks that normally require human-like reasoning or language processing. |
| AI Provider | An external service providing AI models or capabilities. |
| AI Event Description Assistant | An AI feature that helps organizations draft event descriptions for human review. |
| AI Event Discovery Assistant | An AI feature that helps participants discover relevant published opportunities. |
| AI FAQ Assistant | An AI feature that answers questions using approved platform and event information. |
| AI-Generated Content | Content produced by an AI model and presented for review or use. |
| Grounded Response | An AI response based on available, approved information rather than unsupported assumptions. |
| AI Usage Limit | A restriction on the number or volume of AI requests permitted. |

## 10. Architecture and Engineering Terminology

| Term | Definition |
|---|---|
| Frontend | The client-side application through which users interact with EthioConnect. |
| Backend | The server-side application responsible for business logic, authorization, data processing, and integrations. |
| API | Application Programming Interface, a defined mechanism for communication between software components. |
| REST API | An API style commonly using HTTP methods and resource-based endpoints. |
| Modular Monolith | An application architecture organized into logical modules within one deployable application. |
| Route | The backend definition of an API endpoint and its request handling path. |
| Controller | The backend layer responsible for receiving requests and returning responses. |
| Service | The backend layer containing business logic and coordinating operations. |
| Repository | The backend layer responsible for database access and data persistence. |
| ORM | Object-Relational Mapping, a technique for interacting with relational databases through application objects. |
| Prisma | The selected ORM and database toolkit for EthioConnect. |
| PostgreSQL | The relational database management system selected for the platform. |
| Neon | The managed PostgreSQL hosting provider selected for the project. |
| Authentication | The process of establishing a user's identity. |
| Authorization | The process of determining what an authenticated user is permitted to do. |
| OAuth | An authorization framework used by supported external identity providers in the platform's social login integrations. |
| Session | The mechanism used to maintain authenticated access across requests. |
| Validation | The process of checking whether supplied data meets defined requirements. |
| Middleware | Backend software that processes requests before they reach their final handler or response. |
| Transaction | A group of database operations treated as one logical unit of work. |
| Concurrency Control | Techniques used to maintain correct data when multiple operations happen at the same time. |
| Environment Variable | A configuration value supplied to an application through its execution environment. |
| CI/CD | Continuous Integration and Continuous Delivery or Deployment, practices for automating software testing and release. |
| E2E Testing | End-to-end testing that validates complete user workflows across system components. |
| Unit Testing | Testing an individual function or component in isolation. |
| Integration Testing | Testing how multiple application components work together. |

## 11. Security and Operational Terminology

| Term | Definition |
|---|---|
| Password Hashing | Transforming a password into a secure one-way representation before storage. |
| Rate Limiting | Restricting how frequently a client can make requests. |
| Input Sanitization | Processing input to reduce unsafe or unintended content. |
| HTTPS | HTTP communication protected by TLS encryption. |
| Sensitive Information | Information that must be protected against unauthorized access or disclosure, such as credentials and private user data. |
| Operational Logging | Recording application events and errors for debugging and system operation. |
| Audit Log | A structured record of actions performed by users or administrators. A general audit-log feature is excluded from the initial scope. |
| Backup | A copy of data maintained for recovery purposes. |
| Recovery | Restoring application data or services after failure or data loss. |
| Deployment | Making an application available in a target environment. |
| Production Environment | The live environment used by actual platform users. |
| Development Environment | The environment used to build and test application changes. |
| Staging Environment | A pre-production environment used to validate changes before release. |

## 12. Abbreviations

| Abbreviation | Full Form |
|---|---|
| AI | Artificial Intelligence |
| API | Application Programming Interface |
| CI/CD | Continuous Integration / Continuous Delivery or Deployment |
| DB | Database |
| E2E | End-to-End |
| ETB | Ethiopian Birr |
| FR | Functional Requirement |
| HTTP | Hypertext Transfer Protocol |
| HTTPS | Hypertext Transfer Protocol Secure |
| NGO | Non-Governmental Organization |
| NFR | Non-Functional Requirement |
| OAuth | Open Authorization |
| ORM | Object-Relational Mapping |
| RBAC | Role-Based Access Control |
| REST | Representational State Transfer |
| SRS | Software Requirements Specification |
| TLS | Transport Layer Security |
| UI | User Interface |
| UX | User Experience |
| URL | Uniform Resource Locator |
| WS | WebSocket |

## 13. Terminology Governance

1. Use the definitions in this document consistently across project documentation and implementation.
2. Introduce new terms when a new feature or business concept requires them.
3. Update this glossary when approved requirements change the meaning of an existing term.
4. Avoid using different names for the same concept in API endpoints, database fields, and frontend interfaces unless a documented reason exists.
5. Technical names and business terminology should remain distinguishable. For example, a database model name does not automatically define the wording shown to users.

**Document status:** Initial Draft.