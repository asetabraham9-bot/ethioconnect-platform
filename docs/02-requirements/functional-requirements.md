# EthioConnect Functional Requirements

**Document ID:** EC-FR-001  
**Version:** 0.1  
**Status:** Initial Draft  
**Parent Document:** EC-SRS-001

## 1. Purpose

This document specifies the functional behavior of EthioConnect. It translates the high-level requirements in the SRS into identifiable, testable system requirements.

## 2. User and Access Management

| ID | Functional requirement |
|---|---|
| FR-001 | Users can register using email and password. |
| FR-002 | Users can sign in using email and password. |
| FR-003 | Users can authenticate using Google OAuth. |
| FR-004 | Users can authenticate using GitHub OAuth. |
| FR-005 | Users can log out securely. |
| FR-006 | Users can manage their profiles. |
| FR-007 | The system enforces role-based access control. |
| FR-008 | The system prevents unauthorized access to protected resources. |
| FR-009 | The system supports future email verification. |

## 3. Organization Management

| ID | Functional requirement |
|---|---|
| FR-010 | Organizations can submit registration applications. |
| FR-011 | Organizations select a supported organization category. |
| FR-012 | Organizations can create and update their profiles. |
| FR-013 | Organizations can upload logos and verification documents. |
| FR-014 | Organizations submit evidence according to their category. |
| FR-015 | Organizations can view their verification status. |
| FR-016 | Administrators can review verification applications. |
| FR-017 | Administrators can approve or reject applications. |
| FR-018 | Administrators can return applications for correction. |
| FR-019 | Organizations can edit and resubmit returned applications. |
| FR-020 | The system retains verification application history. |
| FR-021 | Unverified organizations can manage profiles and unpublished event drafts. |
| FR-022 | Unverified organizations cannot publish events or accept registrations. |
| FR-023 | Administrators can suspend and reactivate organizations. |

## 4. Organization Staff Management

| ID | Functional requirement |
|---|---|
| FR-024 | An organization can have multiple staff accounts. |
| FR-025 | Authorized organization administrators can invite staff. |
| FR-026 | Organization administrators assign predefined roles to staff. |
| FR-027 | The system restricts staff actions according to assigned permissions. |
| FR-028 | The system does not support custom permission creation in the initial release. |

## 5. Event and Training Management

| ID | Functional requirement |
|---|---|
| FR-029 | Approved organizations can create events and training programs. |
| FR-030 | The system supports training, workshops, conferences, seminars, and other event types. |
| FR-031 | Events support physical, online, and hybrid delivery. |
| FR-032 | Organizations can provide event descriptions, objectives, agendas, schedules, venues, and images. |
| FR-033 | Organizations can save and edit unpublished drafts. |
| FR-034 | Organizations can publish eligible events. |
| FR-035 | Organizations can configure participant quotas. |
| FR-036 | Organizations can configure registration opening and closing dates. |
| FR-037 | Organizations can define participant eligibility requirements. |
| FR-038 | Organizations can configure free or paid registration. |
| FR-039 | Organizations can cancel events and provide a cancellation reason. |
| FR-040 | Organizations can manage event participants. |
| FR-041 | Organizations can record participant attendance. |
| FR-042 | The system automatically closes registration when the participant quota is reached. |
| FR-043 | Organizations can manually close registration. |
| FR-044 | Participants can search and filter available events. |

## 6. Participant Registration

| ID | Functional requirement |
|---|---|
| FR-045 | Visitors can browse public events without authentication. |
| FR-046 | Participants must authenticate before registering. |
| FR-047 | Participants can register only themselves. |
| FR-048 | Organizations can configure additional registration questions. |
| FR-049 | The system validates registration submissions. |
| FR-050 | Participants can view registration history. |
| FR-051 | Participants can request registration cancellation. |
| FR-052 | The system prevents duplicate active registrations. |
| FR-053 | The system checks event capacity before accepting registration. |
| FR-054 | The system prevents registrations from exceeding event capacity. |

## 7. Payment Management

| ID | Functional requirement |
|---|---|
| FR-055 | Participants can initiate payments for paid events through Chapa. |
| FR-056 | The backend initializes payment transactions. |
| FR-057 | The backend verifies payment status independently. |
| FR-058 | The system validates payment amount and currency. |
| FR-059 | The system confirms paid registrations only after successful verification. |
| FR-060 | Failed or unverified payments do not count as confirmed registrations. |
| FR-061 | Participants can retry eligible failed payments. |
| FR-062 | The system handles duplicate payment notifications safely. |
| FR-063 | The system prevents concurrent registrations from exceeding event capacity. |
| FR-064 | Participants can view payment status and transaction history. |
| FR-065 | Refund processing is excluded from the initial release. |

## 8. File Management

| ID | Functional requirement |
|---|---|
| FR-066 | Users with appropriate permissions can upload supported files and images. |
| FR-067 | The system stores uploaded files through Cloudinary. |
| FR-068 | The backend validates upload authorization and file restrictions. |
| FR-069 | The system stores relevant file references and metadata. |
| FR-070 | Private storage credentials remain on the backend. |

## 9. Notifications and Communication

| ID | Functional requirement |
|---|---|
| FR-071 | Users can receive in-app notifications. |
| FR-072 | Participants receive registration notifications. |
| FR-073 | Participants receive payment status notifications. |
| FR-074 | Participants receive event cancellation and schedule-change notifications. |
| FR-075 | Users receive relevant registration opening and closing notifications. |
| FR-076 | Organizations receive verification status notifications. |
| FR-077 | Organizations can send announcements to registered participants. |
| FR-078 | WebSockets deliver real-time notifications. |
| FR-079 | Organization dashboards update when registrations are confirmed. |
| FR-080 | Organization dashboards update when payment status changes. |
| FR-081 | Actual email delivery is postponed. |

## 10. AI-Powered Features

| ID | Functional requirement |
|---|---|
| FR-082 | Organizations can use AI to generate event description drafts. |
| FR-083 | Organizations can edit AI-generated descriptions before publication. |
| FR-084 | Participants can use AI-assisted event discovery. |
| FR-085 | Participants can use an AI FAQ assistant. |
| FR-086 | The FAQ assistant uses approved platform and event information. |
| FR-087 | AI must not fabricate event details, payment status, or registration availability. |

## 11. Platform Administration

| ID | Functional requirement |
|---|---|
| FR-088 | Administrators can review organization verification applications. |
| FR-089 | Administrators can manage user accounts. |
| FR-090 | Administrators can suspend and reactivate users. |
| FR-091 | Administrators can review published events. |
| FR-092 | Administrators can hide or remove inappropriate events. |
| FR-093 | Administrators can suspend and reactivate organizations. |

## 12. Outstanding Functional Details

The following must be resolved before final system design:

1. Exact organization staff roles and permission matrix.
2. Exact administrator access model.
3. Free-event registration approval behavior.
4. Pending payment reservation duration and expiration behavior.
5. Participant cancellation and quota-release rules.
6. Attendance recording method.
7. Detailed verification requirements per organization category.
8. AI provider and model selection.
9. Detailed notification preferences and delivery rules.

## 13. Acceptance and Traceability

Every functional requirement must eventually map to:
- One or more user stories.
- At least one acceptance criterion.
- Relevant API endpoints.
- Relevant implementation modules.
- Appropriate automated or manual tests.

**Document status:** Initial Draft.