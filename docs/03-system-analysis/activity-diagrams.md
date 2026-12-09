# Activity Diagrams

**Project:** EthioConnect  
**Document ID:** EC-AD-001  
**Version:** 0.1  
**Status:** Initial Draft  
**Location:** `docs/03-system-analysis/activity-diagrams.md`

---

## 1. Purpose

This document visually describes the major business workflows of EthioConnect using Mermaid activity-style flowcharts.

The diagrams illustrate:

- Workflow sequence and responsibilities.
- Decision points and alternative paths.
- Successful and unsuccessful outcomes.
- Interactions between users, the platform, and external services.

These diagrams support system analysis, architecture design, API planning, database design, and implementation.

## 2. Diagram Conventions

| Visual | Meaning |
|---|---|
| Rounded node | Start or end |
| Rectangle | Activity or operation |
| Diamond | Decision |
| Blue node | User or organization action |
| Purple node | System processing |
| Orange node | External service |
| Green node | Successful outcome |
| Red node | Failure or rejected outcome |

---

## 3. Organization Registration and Verification

**Related Use Cases:** UC-015, UC-016, UC-017, UC-018, UC-019, UC-032, UC-033, UC-034, UC-035

This workflow illustrates organization onboarding, evidence submission, administrator review, approval, rejection, and correction.

```mermaid
flowchart TD
    A(["Start"]) --> B["Organization representative opens registration"]
    B --> C["Submit organization information"]
    C --> D{"Information valid?"}

    D -->|No| E["Display validation errors"]
    E --> C

    D -->|Yes| F["Create organization account"]
    F --> G["Open organization dashboard"]
    G --> H["Complete organization profile"]
    H --> I["Select organization category"]
    I --> J["Display category-specific requirements"]
    J --> K["Upload verification documents"]
    K --> L{"Required information complete?"}

    L -->|No| M["Display missing information"]
    M --> K

    L -->|Yes| N["Submit verification application"]
    N --> O["Set status: Pending Review"]
    O --> P["Administrator reviews application"]
    P --> Q{"Review decision"}

    Q -->|Approve| R["Set organization as Verified"]
    R --> S["Notify organization"]
    S --> T(["Verification Approved"])

    Q -->|Reject| U["Record rejection reason"]
    U --> V["Notify organization"]
    V --> W(["Verification Rejected"])

    Q -->|Return for correction| X["Record correction instructions"]
    X --> Y["Notify organization"]
    Y --> Z["Organization edits existing application"]
    Z --> AA["Resubmit same application"]
    AA --> AB["Retain application history"]
    AB --> O

    classDef user fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A,stroke-width:1.5px
    classDef system fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95,stroke-width:1.5px
    classDef decision fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef success fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef failure fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px

    class B,C,H,I,K,N,Z,AA user
    class F,G,J,M,O,P,S,U,V,X,Y,AB system
    class D,L,Q decision
    class R,T success
    class W failure
```

**Important business constraints:**
- Every organization must complete verification before publishing events.
- Verification requirements depend on organization category.
- Corrections update the existing application, not a new application.
- Application revision and correction history must be retained.
- Only authorized administrators can make verification decisions.

---

## 4. Event Creation and Publication

**Related Use Cases:** UC-022, UC-023, UC-024, UC-026

This workflow shows how an organization creates an event, configures registration, and publishes it.

```mermaid
flowchart TD
    A(["Start"]) --> B["Organization user opens dashboard"]
    B --> C["Create event"]
    C --> D["Enter event details"]
    D --> E["Configure event type and format"]
    E --> F["Set schedule and location"]
    F --> G["Configure registration settings"]
    G --> H["Set capacity and price"]
    H --> I["Add custom registration questions"]
    I --> J["Save event draft"]
    J --> K{"Draft valid?"}

    K -->|No| L["Display validation errors"]
    L --> D

    K -->|Yes| M["Save unpublished draft"]
    M --> N["User selects Publish"]
    N --> O["Check organization status"]
    O --> P{"Verified and active?"}

    P -->|No| Q["Reject publication"]
    Q --> R(["Draft remains unpublished"])

    P -->|Yes| S["Check publishing permission"]
    S --> T{"Authorized?"}

    T -->|No| U["Display permission error"]
    U --> R

    T -->|Yes| V["Validate publication requirements"]
    V --> W{"Requirements satisfied?"}

    W -->|No| X["Display required corrections"]
    X --> D

    W -->|Yes| Y["Publish event"]
    Y --> Z["Make event publicly visible"]
    Z --> AA{"Registration opening reached?"}

    AA -->|No| AB["Keep registration scheduled"]
    AA -->|Yes| AC["Open event registration"]

    AB --> AD(["Event Published"])
    AC --> AD

    classDef user fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A,stroke-width:1.5px
    classDef system fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95,stroke-width:1.5px
    classDef decision fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef success fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef failure fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px

    class B,C,D,E,F,G,H,I,J,N user
    class M,O,S,V,Y,Z,AB,AC system
    class K,P,T,W,AA decision
    class AD success
    class Q,R,U,X failure
```

**Important business constraints:**
- Unverified organizations can create and save drafts.
- Only verified and active organizations can publish events.
- Only authorized organization users can publish.
- Publication and registration opening are separate lifecycle events.
- Event registration must follow the configured opening and closing dates.

---

## 5. Participant Registration and Payment

**Related Use Cases:** UC-001, UC-003, UC-005, UC-007, UC-008, UC-009

This is one of the most critical workflows. It separates free and paid registration and ensures that a paid registration is confirmed only after backend payment verification.

```mermaid
flowchart TD
    A(["Start"]) --> B["Participant browses events"]
    B --> C["Select event"]
    C --> D["View event details"]
    D --> E["Select Register"]
    E --> F{"Authenticated?"}

    F -->|No| G["Sign in or create account"]
    G --> H{"Authentication successful?"}
    H -->|No| I["Display authentication error"]
    I --> G
    H -->|Yes| J["Continue registration"]

    F -->|Yes| J
    J --> K["Check event availability"]
    K --> L{"Registration open?"}

    L -->|No| M["Display registration unavailable"]
    M --> N(["Registration Not Completed"])

    L -->|Yes| O["Check eligibility and capacity"]
    O --> P{"Eligible and capacity available?"}

    P -->|No| Q["Display reason for rejection"]
    Q --> N

    P -->|Yes| R["Display registration form"]
    R --> S["Complete required and custom questions"]
    S --> T["Validate registration information"]
    T --> U{"Information valid?"}

    U -->|No| V["Display validation errors"]
    V --> S

    U -->|Yes| W{"Free or paid event?"}

    W -->|Free| X["Apply free-event approval workflow"]
    X --> Y{"Free registration approved?"}
    Y -->|No| Z["Record pending or rejected status"]
    Z --> N
    Y -->|Yes| AA["Confirm free registration"]

    W -->|Paid| AB["Create pending registration and payment"]
    AB --> AC["Initiate Chapa checkout"]
    AC --> AD{"Checkout initiated?"}

    AD -->|No| AE["Record initiation failure"]
    AE --> AF(["Payment Not Completed"])

    AD -->|Yes| AG["Participant completes payment"]
    AG --> AH["Receive payment result"]
    AH --> AI["Backend verifies transaction with Chapa"]
    AI --> AJ{"Payment valid and successful?"}

    AJ -->|No| AK["Keep registration unconfirmed"]
    AK --> AL{"Retry permitted and registration eligible?"}
    AL -->|Yes| AC
    AL -->|No| AF

    AJ -->|Yes| AM["Process payment idempotently"]
    AM --> AN["Confirm registration"]
    AN --> AO["Update confirmed capacity count"]
    AO --> AP{"Capacity reached?"}

    AP -->|Yes| AQ["Close event registration"]
    AP -->|No| AR["Keep registration open"]

    AQ --> AS["Create confirmation notification"]
    AR --> AS
    AA --> AS

    AS --> AT["Display registration confirmation"]
    AT --> AU(["Registration Confirmed"])

    classDef user fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A,stroke-width:1.5px
    classDef system fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95,stroke-width:1.5px
    classDef external fill:#FFEDD5,stroke:#EA580C,color:#9A3412,stroke-width:1.5px
    classDef decision fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef success fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef failure fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px

    class B,C,D,E,G,J,R,S,AG user
    class K,O,T,V,X,AB,AI,AK,AM,AN,AO,AQ,AR,AS,AT system
    class AC,AH external
    class F,H,L,P,U,W,Y,AD,AJ,AL,AP decision
    class AU success
    class I,M,N,Q,Z,AE,AF failure
```

**Important business constraints:**
- Authentication is required before registration.
- Registration eligibility and capacity must be checked server-side.
- Custom registration questions must be validated.
- A successful redirect from Chapa is not proof of payment.
- Backend payment verification is mandatory.
- Failed or unverified payments do not count as confirmed registrations.
- Duplicate payment notifications must not cause duplicate confirmations.
- Capacity updates must be concurrency-safe.

**Design note:** The pending-payment capacity reservation and expiry policy is not finalized. The diagram shows the logical payment process, not a finalized reservation implementation.

---

## 6. Real-Time Notification Delivery

**Related Use Cases:** UC-044, UC-045, UC-046

This workflow shows how the system stores notifications and delivers them through WebSockets when users are connected.

```mermaid
flowchart TD
    A(["Start"]) --> B["Business event occurs"]
    B --> C["Identify affected users"]
    C --> D["Validate notification eligibility"]
    D --> E{"Recipients identified?"}

    E -->|No| F["Stop notification process"]
    F --> G(["End"])

    E -->|Yes| H["Create notification records"]
    H --> I["Persist notifications in database"]
    I --> J{"Persistence successful?"}

    J -->|No| K["Record operational failure"]
    K --> L["Apply retry or recovery policy"]
    L --> G

    J -->|Yes| M["Check recipient connection"]
    M --> N{"User connected?"}

    N -->|No| O["Keep notification for later retrieval"]
    O --> P(["Notification Available"])

    N -->|Yes| Q["Send through authorized WebSocket channel"]
    Q --> R{"Delivery successful?"}

    R -->|No| S["Keep persisted notification"]
    S --> T["Client reconnects or refreshes"]
    T --> U["Retrieve unread notifications"]
    U --> P

    R -->|Yes| V["Display notification"]
    V --> W["User opens notification"]
    W --> X["Update read status"]
    X --> P

    classDef system fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95,stroke-width:1.5px
    classDef external fill:#FFEDD5,stroke:#EA580C,color:#9A3412,stroke-width:1.5px
    classDef decision fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef success fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef failure fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px

    class B,C,D,H,I,K,L,M,O,S,T,U,X system
    class Q,V,W external
    class E,J,N,R decision
    class G,P success
    class F failure
```

**Important business constraints:**
- Notifications must be persisted before real-time delivery is attempted.
- WebSocket delivery is not the permanent notification storage mechanism.
- Offline users must be able to retrieve notifications later.
- WebSocket channels must enforce authentication and authorization.
- Reconnection must not create duplicate business notifications.

---

## 7. AI-Assisted Event Description

**Related Use Case:** UC-050

This workflow ensures AI helps organization users prepare content without publishing unreviewed or invented information.

```mermaid
flowchart TD
    A(["Start"]) --> B["Organization user opens event editor"]
    B --> C["Select AI description assistant"]
    C --> D["Provide event details and instructions"]
    D --> E["Validate request"]
    E --> F{"Request valid?"}

    F -->|No| G["Display validation feedback"]
    G --> D

    F -->|Yes| H["Prepare permitted event context"]
    H --> I["Send request to AI provider"]
    I --> J{"AI provider available?"}

    J -->|No| K["Display AI unavailable message"]
    K --> L["Continue with manual editing"]
    L --> M(["Save event manually"])

    J -->|Yes| N["Generate suggested description"]
    N --> O["Display AI-generated draft"]
    O --> P["Organization user reviews content"]
    P --> Q{"Accept suggestion?"}

    Q -->|No| R["Edit manually or request revision"]
    R --> S{"Request another suggestion?"}
    S -->|Yes| I
    S -->|No| M

    Q -->|Yes| T["Edit and approve final content"]
    T --> U["Save event description"]
    U --> V(["Description Saved"])

    classDef user fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A,stroke-width:1.5px
    classDef system fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95,stroke-width:1.5px
    classDef external fill:#FFEDD5,stroke:#EA580C,color:#9A3412,stroke-width:1.5px
    classDef decision fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef success fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px

    class B,C,D,G,L,O,P,R,T user
    class E,H,K,N,U system
    class I external
    class F,J,Q,S decision
    class M,V success
```

**Important business constraints:**
- AI output is a suggestion, not an automatically published event description.
- Organization users must review generated content.
- AI must not invent event dates, prices, venues, or other event information.
- Manual editing remains available when the AI service is unavailable.

---

## 8. Cross-Workflow Design Requirements

The following requirements apply to the implementation of these workflows.

| Area | Required behavior |
|---|---|
| Authentication | Validate identity before protected operations |
| Authorization | Check permissions on the backend |
| Transactions | Preserve consistency when related records change |
| Event capacity | Prevent concurrent registrations from exceeding capacity |
| Payments | Verify transactions with Chapa server-side |
| Idempotency | Prevent duplicate processing of payment notifications |
| Notifications | Persist before attempting WebSocket delivery |
| AI | Ground responses in approved information |
| File uploads | Validate and authorize uploads server-side |
| Errors | Provide clear feedback without exposing sensitive internal details |

## 9. Unresolved Workflow Decisions

These items remain open and must be finalized before implementing their respective workflows.

| ID | Decision | Related Workflow |
|---|---|---|
| AD-TBD-01 | Free-event approval behavior | Participant registration |
| AD-TBD-02 | Pending-payment capacity reservation duration | Paid registration |
| AD-TBD-03 | Pending-payment expiry and capacity release | Paid registration |
| AD-TBD-04 | Payment retry limits | Paid registration |
| AD-TBD-05 | Participant cancellation and capacity release | Registration cancellation |
| AD-TBD-06 | Staff permissions and publishing authority | Organization management |
| AD-TBD-07 | Administrative permission model | Verification and moderation |
| AD-TBD-08 | AI provider, quotas, and grounding implementation | AI assistant |

## 10. Next Steps

The next system analysis document is:

`process-flows.md`

It will describe the end-to-end business processes at a higher level, connecting the workflows across participants, organizations, administrators, and external services.

After completing system analysis, we will proceed to system design, including architecture, database ERD, API specifications, authentication, payment, AI, and WebSocket design.

---

**Document Control**

| Field | Value |
|---|---|
| Document ID | EC-AD-001 |
| Version | 0.1 |
| Status | Initial Draft |
| Prepared For | EthioConnect |
| Last Updated | December 2026 |
| Next Review | During system analysis validation |