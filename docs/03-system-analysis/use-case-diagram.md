# EthioConnect Use-Case Diagram

**Document ID:** EC-UC-001  
**Version:** 0.1  
**Status:** Initial Draft  
**Phase:** System Analysis  
**Project:** EthioConnect

## 1. Purpose

This document defines the system-level UML use-case model for EthioConnect.

It identifies the external actors, their interactions with the platform, and the major functional capabilities provided by the system.

## 2. System Boundary

The system boundary represents the functionalities implemented and controlled by EthioConnect.

External services such as Chapa, Google, GitHub, Cloudinary, and the AI provider interact with the platform but are not part of its internal application boundary.

## 3. Actors

| Actor ID | Actor | Description |
|---|---|---|
| ACT-001 | Visitor | Browses publicly available events. |
| ACT-002 | Participant | Authenticated user who registers for events. |
| ACT-003 | Organization Owner | Registers and manages an organization. |
| ACT-004 | Organization Staff | Performs authorized organizational activities. |
| ACT-005 | Platform Administrator | Manages organization verification, users, and event moderation. |
| ACT-006 | Chapa | External payment service. |
| ACT-007 | Google | External identity provider. |
| ACT-008 | GitHub | External identity provider. |
| ACT-009 | AI Provider | External AI service. |

Cloudinary, hosting infrastructure, and the future email provider are supporting integrations rather than primary business actors in this system-level diagram.

## 4. Main Use Cases

### 4.1 Visitor Use Cases

| ID | Use Case | Actor |
|---|---|---|
| UC-001 | Browse Public Events | Visitor |
| UC-002 | Search and Filter Events | Visitor |
| UC-003 | View Event Details | Visitor |

### 4.2 Participant Use Cases

| ID | Use Case | Actor |
|---|---|---|
| UC-004 | Register Participant Account | Visitor |
| UC-005 | Authenticate | Participant |
| UC-006 | Manage Participant Profile | Participant |
| UC-007 | Register for Event | Participant |
| UC-008 | Complete Event Payment | Participant, Chapa |
| UC-009 | View Registration History | Participant |
| UC-010 | Request Registration Cancellation | Participant |
| UC-011 | View Notifications | Participant |
| UC-012 | Receive Event Announcements | Participant |
| UC-013 | Discover Events Using AI | Participant, AI Provider |
| UC-014 | Ask AI FAQ Questions | Participant, AI Provider |

### 4.3 Organization Use Cases

| ID | Use Case | Actor |
|---|---|---|
| UC-015 | Register Organization | Organization Owner |
| UC-016 | Manage Organization Profile | Organization Owner |
| UC-017 | Submit Verification Application | Organization Owner |
| UC-018 | View Verification Status | Organization Owner |
| UC-019 | Correct and Resubmit Application | Organization Owner |
| UC-020 | Invite Organization Staff | Organization Owner |
| UC-021 | Assign Staff Roles | Organization Owner |
| UC-022 | Create and Manage Event Drafts | Organization Owner, Organization Staff |
| UC-023 | Publish Event | Organization Owner, Authorized Staff |
| UC-024 | Configure Event Registration | Organization Owner, Authorized Staff |
| UC-025 | Manage Event Participants | Organization Owner, Authorized Staff |
| UC-026 | Record Attendance | Organization Owner, Authorized Staff |
| UC-027 | Close Event Registration | Organization Owner, Authorized Staff |
| UC-028 | Cancel Event | Organization Owner, Authorized Staff |
| UC-029 | Generate Event Description Using AI | Organization Owner, AI Provider |
| UC-030 | Send Participant Announcements | Organization Owner, Authorized Staff |
| UC-031 | Monitor Organization Dashboard | Organization Owner, Authorized Staff |

### 4.4 Platform Administration Use Cases

| ID | Use Case | Actor |
|---|---|---|
| UC-032 | Review Organization Applications | Platform Administrator |
| UC-033 | Approve Organization | Platform Administrator |
| UC-034 | Reject Organization Application | Platform Administrator |
| UC-035 | Return Application for Correction | Platform Administrator |
| UC-036 | Suspend or Reactivate Organization | Platform Administrator |
| UC-037 | Manage User Accounts | Platform Administrator |
| UC-038 | Moderate Published Events | Platform Administrator |

### 4.5 External Integration Use Cases

| ID | Use Case | Actor |
|---|---|---|
| UC-039 | Authenticate Through Google | Participant, Google |
| UC-040 | Authenticate Through GitHub | Participant, GitHub |
| UC-041 | Process and Verify Payment | Chapa |
| UC-042 | Generate AI-Assisted Content | AI Provider |
| UC-043 | Provide AI-Based Event Recommendations | AI Provider |
| UC-044 | Answer Platform Questions | AI Provider |

## 5. UML Use-Case Diagram

The following diagram illustrates the major actors and their relationships with EthioConnect.

```mermaid
flowchart LR
    Visitor([Visitor])
    Participant([Participant])
    Owner([Organization Owner])
    Staff([Organization Staff])
    Admin([Platform Administrator])

    Chapa([Chapa])
    Google([Google])
    GitHub([GitHub])
    AI([AI Provider])

    subgraph EC["EthioConnect Platform"]
        direction TB

        Browse([Browse Public Events])
        Search([Search and Filter Events])
        Details([View Event Details])

        Register([Register Account])
        Login([Authenticate])
        Profile([Manage Profile])
        Enroll([Register for Event])
        Pay([Complete Payment])
        History([View Registration History])
        Cancel([Request Cancellation])
        Notifications([View Notifications])
        Announcements([Receive Announcements])
        Discovery([AI Event Discovery])
        FAQ([AI FAQ Assistant])

        OrgRegister([Register Organization])
        OrgProfile([Manage Organization Profile])
        Verification([Submit Verification Application])
        Correction([Correct and Resubmit Application])
        StaffManagement([Manage Organization Staff])
        Draft([Create and Manage Event Drafts])
        Publish([Publish Event])
        EventConfig([Configure Event Registration])
        Participants([Manage Participants])
        Attendance([Record Attendance])
        EventControl([Close or Cancel Event])
        Description([AI Event Description Assistant])
        SendAnnouncement([Send Announcements])
        Dashboard([Monitor Organization Dashboard])

        Review([Review Verification Applications])
        Approval([Approve or Reject Application])
        Moderation([Moderate Events])
        UserManagement([Manage User Accounts])
        OrgStatus([Suspend or Reactivate Organization])
    end

    Visitor --> Browse
    Visitor --> Search
    Visitor --> Details
    Visitor --> Register

    Participant --> Login
    Participant --> Profile
    Participant --> Enroll
    Participant --> History
    Participant --> Cancel
    Participant --> Notifications
    Participant --> Discovery
    Participant --> FAQ

    Google --> Login
    GitHub --> Login

    Enroll --> Pay
    Chapa --> Pay

    Participant --> Announcements
    AI --> Discovery
    AI --> FAQ

    Owner --> OrgRegister
    Owner --> OrgProfile
    Owner --> Verification
    Owner --> Correction
    Owner --> StaffManagement
    Owner --> Draft
    Owner --> Publish
    Owner --> EventConfig
    Owner --> Participants
    Owner --> Attendance
    Owner --> EventControl
    Owner --> Description
    Owner --> SendAnnouncement
    Owner --> Dashboard

    Staff --> Draft
    Staff --> Publish
    Staff --> EventConfig
    Staff --> Participants
    Staff --> Attendance
    Staff --> EventControl
    Staff --> SendAnnouncement
    Staff --> Dashboard

    AI --> Description

    Admin --> Review
    Admin --> Approval
    Admin --> Moderation
    Admin --> UserManagement
    Admin --> OrgStatus

    Review --> Approval
    Verification --> Review
    Correction --> Review
```

## 6. Actor Relationships

- A visitor may become a participant by creating an account.
- A participant can authenticate using local credentials, Google, or GitHub.
- An organization owner manages the organization and its staff.
- Organization staff members operate within assigned permissions.
- An organization must be verified before publishing events.
- Participants register for published events.
- Paid registration requires payment processing and independent verification through Chapa.
- Platform administrators control organization verification, account management, and event moderation.
- AI functionality is provided through an external AI service.

## 7. Important Modeling Rules

1. Authentication is required before accessing protected participant and organization functions.
2. Organization verification is a prerequisite for event publication.
3. Event registration depends on publication status, registration dates, availability, and capacity.
4. Paid registration cannot be confirmed using a payment redirect alone.
5. Staff access depends on assigned permissions.
6. AI-generated descriptions require human review before publication.
7. Administrative actions must be restricted to authorized administrators.

## 8. Pending Modeling Decisions

The following decisions will be reflected in detailed use-case specifications after they are finalized:

- Exact organization staff roles and permissions.
- Free-event registration approval workflow.
- Pending payment reservation and expiration behavior.
- Registration cancellation and capacity-release rules.
- Attendance recording method.
- Detailed administrator authorization model.
- AI and WebSocket failure and recovery behavior.

## 9. Approval

| Role | Name | Approval | Date |
|---|---|---|---|
| Project Owner | TBD | Approved | TBD |
| Technical Reviewer | TBD | Approved | TBD |

**Document status:** Initial Draft.