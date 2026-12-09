# Business Process Flows

**Project:** EthioConnect  
**Document ID:** EC-PF-001  
**Version:** 0.1  
**Status:** Initial Draft  
**Location:** `docs/03-system-analysis/process-flows.md`

---

## 1. Purpose

This document describes the end-to-end business processes of EthioConnect.

While the use-case specifications describe individual interactions and activity diagrams show workflow logic, this document connects related activities into complete business processes.

It defines:

- Process participants and responsibilities.
- Process entry and exit conditions.
- Major business stages.
- Interactions between users and the platform.
- External service dependencies.
- Important business rules and exceptions.

These process flows will guide system architecture, database design, API development, and implementation planning.

## 2. Process Diagram Conventions

| Color | Meaning |
|---|---|
| Blue | Visitor, participant, or organization action |
| Purple | EthioConnect system processing |
| Orange | External service or integration |
| Green | Successful process outcome |
| Red | Failed, rejected, or blocked outcome |
| Yellow | Decision or conditional branch |

All diagrams use top-to-bottom flow where practical.

---

## 3. Process PF-001: Organization Onboarding and Verification

**Objective:** Allow an eligible organization to register, submit verification evidence, and become authorized to publish events.

**Participants:**
- Organization representative
- EthioConnect system
- Platform administrator
- Cloudinary (supporting document storage where applicable)

**Entry condition:** An organization representative wants to join EthioConnect.

**Exit condition:** The organization is approved, rejected, or has an application awaiting correction or review.

```mermaid
flowchart TD
    A(["Organization wants to join"]) --> B["Open organization registration"]
    B --> C["Submit organization information"]
    C --> D{"Information valid?"}

    D -->|No| E["Correct registration information"]
    E --> C

    D -->|Yes| F["Create organization account"]
    F --> G["Access organization dashboard"]
    G --> H["Complete organization profile"]
    H --> I["Select organization category"]
    I --> J["Load category-specific requirements"]
    J --> K["Provide verification information"]
    K --> L["Upload supporting documents"]

    L --> M{"Submission complete?"}
    M -->|No| N["Identify missing information"]
    N --> K

    M -->|Yes| O["Submit verification application"]
    O --> P["Store application and document references"]
    P --> Q["Set status: Pending Review"]
    Q --> R["Administrator reviews application"]

    R --> S{"Administrative decision"}

    S -->|Approve| T["Mark organization verified"]
    T --> U["Notify organization"]
    U --> V(["Organization approved"])

    S -->|Reject| W["Record rejection reason"]
    W --> X["Notify organization"]
    X --> Y(["Application rejected"])

    S -->|Return for correction| Z["Record correction instructions"]
    Z --> AA["Notify organization"]
    AA --> AB["Organization edits existing application"]
    AB --> AC["Resubmit same application"]
    AC --> AD["Retain application history"]
    AD --> Q

    classDef actor fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef system fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    classDef decision fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef success fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef failure fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D

    class B,C,E,H,I,K,L,AB,AC actor
    class F,G,J,N,O,P,Q,R,T,U,W,X,Z,AA,AD system
    class D,M,S decision
    class V success
    class Y failure
```

**Business rules:**
- Organization registration does not automatically grant verification.
- Verification requirements depend on organization category.
- Only authorized administrators can approve, reject, or return applications.
- Correction requests update the existing application.
- Unverified organizations may manage drafts but cannot publish events.

---

## 4. Process PF-002: Event Creation and Publication

**Objective:** Allow an authorized user of a verified organization to create an event, configure registration, and publish it.

**Participants:**
- Organization owner or authorized staff
- EthioConnect system

**Entry condition:** Organization user wants to publish a training program or event.

**Exit condition:** Event is published, or remains an unpublished draft requiring further action.

```mermaid
flowchart TD
    A(["Organization wants to create an event"]) --> B["Open organization dashboard"]
    B --> C["Create event draft"]
    C --> D["Enter event details"]
    D --> E["Configure event type and format"]
    E --> F["Set schedule and location"]
    F --> G["Configure registration period"]
    G --> H["Set capacity and pricing"]
    H --> I["Add eligibility rules and custom questions"]
    I --> J["Save draft"]
    J --> K{"Draft information valid?"}

    K -->|No| L["Display validation feedback"]
    L --> D

    K -->|Yes| M["Store unpublished event"]
    M --> N["Request publication"]
    N --> O["Check organization verification and status"]

    O --> P{"Organization verified and active?"}

    P -->|No| Q["Block publication"]
    Q --> R(["Draft remains unpublished"])

    P -->|Yes| S["Check publishing permission"]
    S --> T{"User authorized?"}

    T -->|No| U["Reject publication request"]
    U --> R

    T -->|Yes| V["Validate publication requirements"]
    V --> W{"All requirements satisfied?"}

    W -->|No| X["Request event corrections"]
    X --> D

    W -->|Yes| Y["Publish event"]
    Y --> Z["Display event publicly"]
    Z --> AA["Apply configured registration schedule"]
    AA --> AB(["Event published"])

    classDef actor fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef system fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    classDef decision fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef success fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef failure fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D

    class B,C,D,E,F,G,H,I,J,N actor
    class M,O,Q,S,U,V,X,Y,Z,AA system
    class K,P,T,W decision
    class AB success
    class R failure
```

**Business rules:**
- Unverified organizations can create and save drafts.
- Suspended organizations cannot publish.
- Publication requires appropriate user permissions.
- Publishing an event and opening registration are separate operations.
- Registration availability follows the configured schedule and capacity.

---

## 5. Process PF-003: Participant Discovery and Registration

**Objective:** Enable participants to discover events and complete individual registrations.

**Participants:**
- Visitor
- Participant
- EthioConnect system
- Chapa payment gateway for paid events

**Entry condition:** A visitor wants to participate in an available event.

**Exit condition:** Registration is confirmed, remains pending under an approved workflow, or fails.

```mermaid
flowchart TD
    A(["Visitor enters EthioConnect"]) --> B["Browse published events"]
    B --> C["Search or filter events"]
    C --> D["Select an event"]
    D --> E["Review event details"]
    E --> F["Select Register"]
    F --> G{"Authenticated?"}

    G -->|No| H["Sign in or create participant account"]
    H --> I{"Authentication successful?"}
    I -->|No| J["Display authentication error"]
    J --> H
    I -->|Yes| K["Continue registration"]

    G -->|Yes| K
    K --> L["Check event availability"]
    L --> M{"Registration open?"}

    M -->|No| N["Display registration unavailable"]
    N --> O(["Process ended"])

    M -->|Yes| P["Check eligibility and capacity"]
    P --> Q{"Eligible and capacity available?"}

    Q -->|No| R["Display reason"]
    R --> O

    Q -->|Yes| S["Complete registration form"]
    S --> T["Answer custom questions"]
    T --> U["Validate submitted information"]
    U --> V{"Information valid?"}

    V -->|No| W["Display validation errors"]
    W --> S

    V -->|Yes| X{"Free or paid event?"}

    X -->|Free| Y["Apply free-event registration policy"]
    Y --> Z{"Approved under policy?"}
    Z -->|No| AA["Record applicable pending or rejected status"]
    AA --> O
    Z -->|Yes| AB["Confirm free registration"]

    X -->|Paid| AC["Create pending registration and payment"]
    AC --> AD["Start Chapa checkout"]
    AD --> AE{"Checkout started?"}

    AE -->|No| AF["Record payment initiation failure"]
    AF --> O

    AE -->|Yes| AG["Participant completes payment"]
    AG --> AH["Backend verifies payment"]
    AH --> AI{"Payment verified?"}

    AI -->|No| AJ["Keep registration unconfirmed"]
    AJ --> AK{"Retry permitted?"}
    AK -->|Yes| AD
    AK -->|No| O

    AI -->|Yes| AL["Confirm paid registration"]

    AB --> AM["Update confirmed registration count"]
    AL --> AM
    AM --> AN{"Capacity reached?"}

    AN -->|Yes| AO["Close registration automatically"]
    AN -->|No| AP["Keep registration open"]

    AO --> AQ["Create confirmation notification"]
    AP --> AQ
    AQ --> AR(["Participant registration confirmed"])

    classDef actor fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef system fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    classDef external fill:#FFEDD5,stroke:#EA580C,color:#9A3412
    classDef decision fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef success fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef failure fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D

    class A,B,C,D,E,F,H,K,S,T,W,AG actor
    class L,P,U,AB,AC,AH,AJ,AL,AM,AO,AP,AQ system
    class AD external
    class G,I,M,Q,V,X,Z,AE,AI,AK,AN decision
    class AR success
    class J,N,O,R,AA,AF failure
```

**Business rules:**
- Visitors can browse without an account.
- Authentication is mandatory before registration.
- Participants register individually.
- Event-specific questions are validated.
- Paid registrations are confirmed only after successful backend payment verification.
- Confirmed capacity must never be exceeded.

---

## 6. Process PF-004: Chapa Payment Processing

**Objective:** Process paid registrations safely and consistently through Chapa.

**Participants:**
- Participant
- EthioConnect backend
- Chapa payment gateway
- EthioConnect database

**Entry condition:** A participant submits a valid registration for a paid event.

**Exit condition:** Payment is verified and registration confirmed, or the transaction remains unsuccessful or pending.

```mermaid
flowchart TD
    A(["Paid registration submitted"]) --> B["Validate participant and event"]
    B --> C["Check registration eligibility"]
    C --> D["Check event capacity"]
    D --> E{"Can proceed?"}

    E -->|No| F["Reject registration"]
    F --> G(["Payment not initiated"])

    E -->|Yes| H["Create pending payment record"]
    H --> I["Generate unique transaction reference"]
    I --> J["Request checkout from Chapa"]
    J --> K{"Chapa accepts request?"}

    K -->|No| L["Record initiation failure"]
    L --> G

    K -->|Yes| M["Provide checkout destination"]
    M --> N["Participant completes payment"]
    N --> O["Receive payment notification"]
    O --> P["Validate webhook authenticity"]
    P --> Q{"Authentic notification?"}

    Q -->|No| R["Reject notification"]
    R --> S(["No payment confirmation"])

    Q -->|Yes| T["Retrieve and verify transaction"]
    T --> U["Compare reference, amount and currency"]
    U --> V{"Payment valid and successful?"}

    V -->|No| W["Record failed or unverified payment"]
    W --> X["Keep registration unconfirmed"]
    X --> Y(["Payment unsuccessful or pending"])

    V -->|Yes| Z["Begin safe database transaction"]
    Z --> AA["Check payment idempotency"]
    AA --> AB{"Already processed?"}

    AB -->|Yes| AC["Return existing transaction result"]
    AC --> AD(["No duplicate confirmation"])

    AB -->|No| AE["Recheck applicable capacity policy"]
    AE --> AF{"Registration can be confirmed?"}

    AF -->|No| AG["Apply approved exception and reconciliation policy"]
    AG --> AH(["Requires operational handling"])

    AF -->|Yes| AI["Mark payment verified"]
    AI --> AJ["Confirm registration"]
    AJ --> AK["Update capacity count"]
    AK --> AL["Commit database transaction"]
    AL --> AM["Create notification"]
    AM --> AN(["Payment and registration confirmed"])

    classDef system fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    classDef actor fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef external fill:#FFEDD5,stroke:#EA580C,color:#9A3412
    classDef decision fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef success fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef failure fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D

    class A,N actor
    class B,C,D,H,I,L,P,R,T,U,W,X,Z,AA,AC,AE,AG,AI,AJ,AK,AL,AM system
    class J,M,O external
    class E,K,Q,V,AB,AF decision
    class AN success
    class G,S,Y,AD,AH failure
```

**Business rules:**
- Chapa checkout initiation does not mean payment success.
- Payment verification must happen on the backend.
- Transaction reference, amount, and currency must match.
- Webhook authenticity must be validated.
- Duplicate notifications must not cause duplicate payment processing.
- Database updates must preserve payment and registration consistency.
- Ambiguous payment and capacity conflicts require a defined reconciliation policy.

**Important unresolved issue:** The exact pending-payment capacity reservation and expiry policy must be decided before finalizing the database and transaction implementation.

---

## 7. Process PF-005: Event Cancellation and Participant Communication

**Objective:** Ensure participants receive accurate information when an organization cancels an event or changes its schedule.

**Participants:**
- Authorized organization user
- EthioConnect system
- Registered participants
- WebSocket notification service

**Entry condition:** An authorized organization user needs to cancel an event or change its schedule.

**Exit condition:** Event information is updated and affected participants are notified.

```mermaid
flowchart TD
    A(["Organization needs to change event"]) --> B["Open event management"]
    B --> C["Select event"]
    C --> D{"Select action"}

    D -->|Schedule change| E["Update event schedule"]
    D -->|Cancellation| F["Enter cancellation reason"]

    E --> G["Validate updated event information"]
    F --> H["Validate cancellation information"]

    G --> I{"Valid and authorized?"}
    H --> I

    I -->|No| J["Reject operation and display feedback"]
    J --> K(["Event unchanged"])

    I -->|Yes| L["Save event change"]
    L --> M["Identify affected participants"]
    M --> N["Create in-app notifications"]
    N --> O["Persist notifications"]
    O --> P{"Participant connected?"}

    P -->|Yes| Q["Deliver through WebSocket"]
    P -->|No| R["Keep notification for later retrieval"]

    Q --> S["Participant receives update"]
    R --> S
    S --> T["Participant views updated event information"]
    T --> U(["Communication completed"])

    classDef actor fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef system fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    classDef decision fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef success fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef failure fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D

    class B,C,E,F actor
    class G,H,J,L,M,N,O,Q,R,S,T system
    class D,I,P decision
    class U success
    class K failure
```

**Business rules:**
- Only authorized organization users can modify or cancel their events.
- Cancellation must have a recorded reason.
- Affected registered participants must be notified.
- Notifications must remain available to offline participants.
- Refunds for cancelled events are excluded from the initial scope.

---

## 8. Process PF-006: AI-Assisted Event Description

**Objective:** Help organizations prepare event descriptions using AI while keeping humans responsible for final content.

**Participants:**
- Organization user
- EthioConnect backend
- External AI provider

**Entry condition:** Organization user requests AI writing assistance.

**Exit condition:** A user-reviewed description is saved or the user continues manually.

```mermaid
flowchart TD
    A(["Organization opens event editor"]) --> B["Request AI assistance"]
    B --> C["Provide event information"]
    C --> D["Validate user request"]
    D --> E{"Request valid?"}

    E -->|No| F["Display validation feedback"]
    F --> C

    E -->|Yes| G["Prepare approved event context"]
    G --> H["Send request to AI provider"]
    H --> I{"Provider available?"}

    I -->|No| J["Display service unavailable"]
    J --> K["Continue manual editing"]
    K --> L(["Save manually"])

    I -->|Yes| M["Generate suggested description"]
    M --> N["Display generated draft"]
    N --> O["User reviews generated content"]
    O --> P{"Satisfied with suggestion?"}

    P -->|No| Q["Edit manually or request revision"]
    Q --> R{"Generate another version?"}
    R -->|Yes| H
    R -->|No| L

    P -->|Yes| S["Approve final text"]
    S --> T["Save event description"]
    T --> U(["Description saved"])

    classDef actor fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef system fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    classDef external fill:#FFEDD5,stroke:#EA580C,color:#9A3412
    classDef decision fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef success fill:#DCFCE7,stroke:#16A34A,color:#14532D

    class A,B,C,F,K,N,O,Q,S actor
    class D,G,J,M,T system
    class H external
    class E,I,P,R decision
    class L,U success
```

**Business rules:**
- AI output is never published automatically.
- User review is mandatory.
- The system must supply actual event information as context.
- AI must not invent event details.
- Manual editing remains available if the AI service is unavailable.

---

## 9. Process PF-007: Organization Staff Management

**Objective:** Allow an organization owner or authorized administrator to invite staff and assign predefined roles.

**Participants:**
- Organization owner
- Organization staff member
- EthioConnect system

**Entry condition:** Organization owner wants to add another user to the organization.

**Exit condition:** Staff membership is established with the assigned permissions, or the invitation is not completed.

```mermaid
flowchart TD
    A(["Owner opens organization settings"]) --> B["Open staff management"]
    B --> C["Enter staff member information"]
    C --> D["Select predefined role"]
    D --> E["Validate invitation and owner permission"]
    E --> F{"Valid and authorized?"}

    F -->|No| G["Display validation or permission error"]
    G --> C

    F -->|Yes| H["Create staff invitation"]
    H --> I["Notify invited user"]
    I --> J["Invited user accepts invitation"]
    J --> K{"Acceptance valid?"}

    K -->|No| L["Keep invitation pending or mark expired"]
    L --> M(["Membership not activated"])

    K -->|Yes| N["Create organization membership"]
    N --> O["Assign selected role"]
    O --> P["Activate staff access"]
    P --> Q(["Staff member can access permitted features"])

    classDef actor fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef system fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    classDef decision fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef success fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef failure fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D

    class A,B,C,D,J actor
    class E,G,H,I,L,N,O,P system
    class F,K decision
    class Q success
    class M failure
```

**Business rules:**
- Organizations can have multiple staff accounts.
- Staff members receive predefined roles.
- Permissions are enforced on the backend.
- Custom permission creation is not included initially.

**Open decision:** Final role names, invitation expiry, and role permission mapping must be confirmed before implementation.

---

## 10. Cross-Process System Responsibilities

The following responsibilities apply across all business processes.

| Responsibility | System behavior |
|---|---|
| Identity management | Authenticate users and manage sessions securely |
| Access control | Enforce role and resource-level permissions |
| Data integrity | Maintain consistent database state |
| Payment processing | Verify transactions and prevent duplicate processing |
| Capacity management | Enforce event registration limits safely |
| File management | Validate uploads and store files securely |
| Notifications | Persist notifications and deliver them in real time where possible |
| AI integration | Ground generated responses in approved information |
| Error handling | Return safe, understandable error messages |
| Operational monitoring | Record relevant system errors without exposing secrets |

## 11. Process Dependencies

The following relationships show how major processes depend on one another.

```mermaid
flowchart TD
    A["Organization Registration"] --> B["Organization Verification"]
    B --> C["Event Creation and Publication"]
    C --> D["Event Discovery"]
    D --> E["Participant Registration"]

    E --> F{"Event type"}
    F -->|Free| G["Free Registration Workflow"]
    F -->|Paid| H["Chapa Payment Processing"]

    G --> I["Confirmed Registration"]
    H --> I

    I --> J["Capacity Management"]
    I --> K["Notification Delivery"]
    I --> L["Organization Dashboard Updates"]

    C --> M["AI Description Assistance"]
    D --> N["AI Event Discovery"]

    K --> O["Participant Communication"]
    L --> O

    classDef process fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    classDef decision fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef outcome fill:#DCFCE7,stroke:#16A34A,color:#14532D

    class A,B,C,D,E,G,H,M,N process
    class F decision
    class I,J,K,L,O outcome
```

## 12. Unresolved Business Decisions

The following decisions must be finalized before the affected processes are implemented.

| ID | Decision | Impacted Processes |
|---|---|---|
| PF-TBD-01 | Free-event approval workflow | PF-003 |
| PF-TBD-02 | Pending-payment capacity reservation duration | PF-003, PF-004 |
| PF-TBD-03 | Expired pending-payment handling | PF-003, PF-004 |
| PF-TBD-04 | Payment retry rules | PF-003, PF-004 |
| PF-TBD-05 | Participant cancellation and capacity release | PF-003, PF-005 |
| PF-TBD-06 | Attendance recording method | Event management |
| PF-TBD-07 | Staff roles and permission matrix | PF-007 and other organization processes |
| PF-TBD-08 | Administrative permission model | PF-001 and moderation |
| PF-TBD-09 | Event capacity changes after registrations exist | PF-002, PF-003 |
| PF-TBD-10 | AI provider, cost limits, and grounding approach | PF-006 and AI discovery |
| PF-TBD-11 | Notification preferences and delivery policies | PF-003, PF-005 |
| PF-TBD-12 | Staff invitation expiry and acceptance rules | PF-007 |

## 13. Next Phase: System Design

The system analysis documents now provide the foundation for system design.

The next phase will define how EthioConnect is structured technically.

Recommended sequence:

1. `architecture.md`
2. Architecture Decision Records (ADRs)
3. `database-erd.md`
4. `database-dictionary.md`
5. `authentication-design.md`
6. `authorization-design.md`
7. `payment-integration-design.md`
8. `websocket-design.md`
9. `ai-integration-design.md`
10. `api-specification.yaml`

Before finalizing the database ERD, we must resolve the business decisions that directly affect data relationships and transaction behavior.

---

## Document Control

| Field | Value |
|---|---|
| Document ID | EC-PF-001 |
| Version | 0.1 |
| Status | Initial Draft |
| Prepared For | EthioConnect |
| Last Updated | December 2026 |
| Next Review | Before system design approval |