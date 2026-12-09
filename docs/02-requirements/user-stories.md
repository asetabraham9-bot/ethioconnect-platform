# EthioConnect User Stories

**Document ID:** EC-US-001  
**Version:** 0.1  
**Status:** Initial Draft  
**Parent Document:** EC-SRS-001

## 1. Purpose

This document defines the functional needs of EthioConnect from the perspectives of its users and stakeholders.

Each user story follows this format:

> As a [user role], I want [functionality], so that [benefit].

## 2. Priority Definitions

| Priority | Meaning |
|---|---|
| P0 | Essential for the platform's core operation |
| P1 | Important for the complete demonstration |
| P2 | Useful but can be implemented later |

## 3. Visitor User Stories

| ID | User story | Priority |
|---|---|---|
| US-VIS-001 | As a visitor, I want to browse public events without creating an account so that I can explore available opportunities. | P0 |
| US-VIS-002 | As a visitor, I want to search and filter events by category, location, date, organization, and price so that I can find relevant opportunities. | P0 |
| US-VIS-003 | As a visitor, I want to view event details so that I can understand an opportunity before registering. | P0 |
| US-VIS-004 | As a visitor, I want to view organization information associated with an event so that I can understand who is organizing it. | P1 |

## 4. Participant User Stories

### 4.1 Account Management

| ID | User story | Priority |
|---|---|---|
| US-PAR-001 | As a participant, I want to register using email and password so that I can access platform features. | P0 |
| US-PAR-002 | As a participant, I want to sign in using Google so that I can access my account conveniently. | P1 |
| US-PAR-003 | As a participant, I want to sign in using GitHub so that I can access my account conveniently. | P1 |
| US-PAR-004 | As a participant, I want to manage my profile so that my account information remains accurate. | P1 |

### 4.2 Event Registration

| ID | User story | Priority |
|---|---|---|
| US-PAR-005 | As a participant, I want to register for an event individually so that I can participate in it. | P0 |
| US-PAR-006 | As a participant, I want to answer organization-defined registration questions so that I can provide the required information. | P0 |
| US-PAR-007 | As a participant, I want to receive registration confirmation so that I know my registration status. | P0 |
| US-PAR-008 | As a participant, I want to view my registration history so that I can track my participation. | P1 |
| US-PAR-009 | As a participant, I want to request registration cancellation so that I can withdraw when necessary. | P1 |
| US-PAR-010 | As a participant, I want to know when an event is fully booked so that I do not attempt an unavailable registration. | P0 |

### 4.3 Payments

| ID | User story | Priority |
|---|---|---|
| US-PAR-011 | As a participant, I want to pay for an event through Chapa so that I can complete paid registration. | P0 |
| US-PAR-012 | As a participant, I want to know whether my payment succeeded or failed so that I understand my registration status. | P0 |
| US-PAR-013 | As a participant, I want to retry an eligible failed payment so that I can complete my registration. | P1 |
| US-PAR-014 | As a participant, I want to view my payment history so that I can track my transactions. | P1 |

### 4.4 Notifications and AI

| ID | User story | Priority |
|---|---|---|
| US-PAR-015 | As a participant, I want to receive in-app notifications so that I stay informed about my registrations and events. | P0 |
| US-PAR-016 | As a participant, I want to receive event announcements in real time so that I do not miss important updates. | P1 |
| US-PAR-017 | As a participant, I want to use AI-assisted event discovery so that I can find opportunities matching my interests. | P1 |
| US-PAR-018 | As a participant, I want to ask questions through an AI FAQ assistant so that I can obtain information about the platform and events. | P1 |

## 5. Organization Owner User Stories

### 5.1 Organization Registration and Verification

| ID | User story | Priority |
|---|---|---|
| US-ORG-001 | As an organization owner, I want to register my organization so that it can use EthioConnect. | P0 |
| US-ORG-002 | As an organization owner, I want to select my organization category so that the appropriate verification requirements can be applied. | P0 |
| US-ORG-003 | As an organization owner, I want to upload required verification documents so that my organization can be reviewed. | P0 |
| US-ORG-004 | As an organization owner, I want to view my verification status so that I understand the application's progress. | P0 |
| US-ORG-005 | As an organization owner, I want to correct and resubmit my returned application so that I can complete verification without starting over. | P0 |
| US-ORG-006 | As an organization owner, I want to manage my organization profile so that participants can see accurate organizational information. | P1 |

### 5.2 Staff Management

| ID | User story | Priority |
|---|---|---|
| US-ORG-007 | As an organization owner, I want to invite staff members so that multiple people can manage organizational activities. | P1 |
| US-ORG-008 | As an organization owner, I want to assign predefined roles to staff so that their access matches their responsibilities. | P1 |
| US-ORG-009 | As an organization owner, I want to manage staff access so that I can control who participates in organizational operations. | P1 |

### 5.3 Event Management

| ID | User story | Priority |
|---|---|---|
| US-ORG-010 | As an organization owner, I want to create and save event drafts so that I can prepare events before publication. | P0 |
| US-ORG-011 | As an organization owner, I want to publish events after verification so that participants can discover them. | P0 |
| US-ORG-012 | As an organization owner, I want to define event details and delivery formats so that participants understand what the event offers. | P0 |
| US-ORG-013 | As an organization owner, I want to configure participant quotas so that event capacity is controlled. | P0 |
| US-ORG-014 | As an organization owner, I want to define registration periods so that participants register within the intended period. | P0 |
| US-ORG-015 | As an organization owner, I want to configure event-specific registration questions so that I can collect relevant participant information. | P0 |
| US-ORG-016 | As an organization owner, I want to set event prices so that I can offer free or paid opportunities. | P0 |
| US-ORG-017 | As an organization owner, I want to view and manage registered participants so that I can organize event participation. | P0 |
| US-ORG-018 | As an organization owner, I want to record attendance so that I can track event participation. | P1 |
| US-ORG-019 | As an organization owner, I want to close registration manually so that I can control enrollment when necessary. | P1 |
| US-ORG-020 | As an organization owner, I want to cancel an event with a reason so that participants can be informed of changes. | P1 |

### 5.4 AI and Communication

| ID | User story | Priority |
|---|---|---|
| US-ORG-021 | As an organization owner, I want AI assistance when writing event descriptions so that I can prepare professional event information. | P1 |
| US-ORG-022 | As an organization owner, I want to send announcements to registered participants so that I can communicate important information. | P1 |
| US-ORG-023 | As an organization owner, I want my dashboard to update in real time so that I can monitor registration and payment activity. | P1 |

## 6. Organization Staff User Stories

| ID | User story | Priority |
|---|---|---|
| US-STF-001 | As an organization staff member, I want to sign in to my assigned organization account so that I can perform authorized activities. | P1 |
| US-STF-002 | As an organization staff member, I want to access only functions permitted by my assigned role so that organizational responsibilities remain controlled. | P1 |
| US-STF-003 | As an organization staff member, I want to manage assigned event activities so that I can support organization operations. | P1 |
| US-STF-004 | As an organization staff member, I want to view relevant organizational notifications so that I can respond to operational updates. | P1 |

## 7. Platform Administrator User Stories

| ID | User story | Priority |
|---|---|---|
| US-ADM-001 | As a platform administrator, I want to review organization verification applications so that only eligible organizations receive approval. | P0 |
| US-ADM-002 | As a platform administrator, I want to approve, reject, or return verification applications so that I can manage organization eligibility. | P0 |
| US-ADM-003 | As a platform administrator, I want to suspend and reactivate organizations so that platform access can be controlled. | P1 |
| US-ADM-004 | As a platform administrator, I want to manage user accounts so that inappropriate or unauthorized access can be addressed. | P1 |
| US-ADM-005 | As a platform administrator, I want to review published events so that inappropriate content can be moderated. | P1 |
| US-ADM-006 | As a platform administrator, I want to hide or remove inappropriate events so that platform content remains appropriate. | P1 |

## 8. System-Level User Stories

| ID | User story | Priority |
|---|---|---|
| US-SYS-001 | As the system, I want to verify Chapa payments independently so that registrations are confirmed only after successful payment. | P0 |
| US-SYS-002 | As the system, I want to prevent event capacity from being exceeded so that participant quotas remain accurate. | P0 |
| US-SYS-003 | As the system, I want to prevent duplicate active registrations so that participant records remain consistent. | P0 |
| US-SYS-004 | As the system, I want to close registration automatically when capacity is reached so that additional participants cannot register. | P0 |
| US-SYS-005 | As the system, I want to deliver notifications through WebSockets so that relevant updates arrive in real time. | P1 |
| US-SYS-006 | As the system, I want AI FAQ answers to use approved information so that responses remain grounded and reliable. | P1 |

## 9. Out-of-Scope User Stories

The following user stories are intentionally excluded from the initial release:

- Registering multiple participants in one transaction.
- Issuing QR-code tickets.
- Requesting or processing event cancellation refunds.
- Reporting organizations, events, or other users.
- Creating custom staff permissions.
- Browsing a separate public organization directory.

## 10. Traceability

Every user story must eventually map to:
- One or more functional requirements.
- Testable acceptance criteria.
- Relevant use cases.
- Implementation tasks.
- Automated or manual tests.

**Document status:** Initial Draft.