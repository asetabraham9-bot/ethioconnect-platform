# EthioConnect Stakeholder Analysis

**Document ID:** EC-SA-001  
**Version:** 0.1  
**Status:** Initial Draft  
**Phase:** System Analysis  
**Project:** EthioConnect

## 1. Purpose

This document identifies the individuals, groups, and external services that influence, use, support, or are affected by EthioConnect.

It defines their interests, responsibilities, expectations, and influence on the project.

## 2. Stakeholder Identification

### 2.1 Primary Stakeholders

| ID | Stakeholder | Description | Main Interest |
|---|---|---|---|
| SH-001 | Visitors | People exploring public events without an account. | Discover available opportunities easily. |
| SH-002 | Participants | Registered users who attend training programs and events. | Discover, register, pay, and receive event updates. |
| SH-003 | Organization Owners | People responsible for registering and managing organizations. | Establish an organizational presence and manage activities. |
| SH-004 | Organization Staff | Invited employees or representatives of an organization. | Perform assigned organizational tasks. |
| SH-005 | Platform Administrators | Authorized personnel responsible for managing the platform. | Maintain platform integrity and manage users, organizations, and content. |

### 2.2 External Stakeholders

| ID | Stakeholder | Description | Main Interest |
|---|---|---|---|
| SH-006 | Payment Provider | Chapa and its supported payment services. | Process and report payment transactions reliably. |
| SH-007 | Identity Providers | Google and GitHub authentication services. | Provide secure external authentication. |
| SH-008 | AI Provider | External AI service selected for platform AI features. | Provide AI capabilities through its API. |
| SH-009 | Cloudinary | External media storage and delivery service. | Store and deliver uploaded media. |
| SH-010 | Hosting Providers | Vercel, Render, and Neon. | Host and operate the frontend, backend, and database. |
| SH-011 | Email Provider | Resend, planned for future email functionality. | Deliver application emails when email sending is enabled. |

### 2.3 Project and Development Stakeholders

| ID | Stakeholder | Description | Main Interest |
|---|---|---|---|
| SH-012 | Project Owner | Person responsible for project direction and final decisions. | Deliver a useful, demonstrable, maintainable platform. |
| SH-013 | Development Team | Developers responsible for implementation, testing, and maintenance. | Build reliable software that satisfies approved requirements. |
| SH-014 | Technical Reviewers | People reviewing architecture, implementation, security, and quality. | Ensure technical quality and engineering standards. |

## 3. Stakeholder Expectations and Responsibilities

### 3.1 Visitors

**Expectations**
- Access public event listings without registration.
- Search and filter available opportunities.
- View accurate event and organization information.
- Navigate a responsive and understandable interface.

**Responsibilities**
- Use publicly available information appropriately.
- Authenticate before accessing participant-only features.

### 3.2 Participants

**Expectations**
- Create and manage accounts.
- Discover relevant events and training opportunities.
- Register individually.
- Complete paid registrations securely.
- Receive registration, payment, and event notifications.
- Access registration history and cancellation requests.
- Use AI-assisted discovery and FAQ features.

**Responsibilities**
- Provide accurate registration information.
- Follow event requirements.
- Complete required payments.
- Respect platform policies.

### 3.3 Organization Owners

**Expectations**
- Register their organizations.
- Submit category-specific verification evidence.
- Track verification applications.
- Correct and resubmit returned applications.
- Manage organization profiles and staff.
- Create, publish, and manage events after approval.
- Configure event capacity, registration periods, questions, and prices.
- Communicate with registered participants.
- Monitor registrations and payment activity.

**Responsibilities**
- Provide legitimate organizational information.
- Submit appropriate verification evidence.
- Publish accurate event information.
- Respect participant privacy.
- Manage staff access responsibly.
- Handle event updates and cancellations appropriately.

### 3.4 Organization Staff

**Expectations**
- Access organizational functions assigned to their roles.
- Manage authorized event activities.
- View relevant participant and operational information.
- Receive relevant organizational notifications.

**Responsibilities**
- Perform only authorized activities.
- Protect participant and organizational information.
- Follow organizational policies.

### 3.5 Platform Administrators

**Expectations**
- Review organization verification applications.
- Approve, reject, or return applications for correction.
- Suspend and reactivate organizations and users.
- Review and moderate published events.
- Access administrative information according to their authorization.

**Responsibilities**
- Apply verification requirements consistently.
- Protect private user and organizational information.
- Exercise administrative permissions responsibly.
- Provide clear reasons when rejecting or returning applications.

### 3.6 External Service Providers

External providers are responsible for their respective services:

- **Chapa:** Payment processing and transaction information.
- **Google and GitHub:** External identity authentication.
- **AI Provider:** AI model and API availability.
- **Cloudinary:** Media storage and delivery.
- **Vercel, Render, and Neon:** Application and database hosting.
- **Resend:** Future email delivery.

EthioConnect remains responsible for validating provider responses, protecting credentials, handling failures, and maintaining its own application data.

## 4. Stakeholder Influence and Interest

| Stakeholder | Influence | Interest | Engagement Approach |
|---|---|---|---|
| Project Owner | High | High | Continuous involvement and approval |
| Platform Administrators | High | High | Requirements consultation and workflow validation |
| Organization Owners | High | High | Regular feedback and demonstrations |
| Participants | Medium | High | Usability feedback and workflow testing |
| Organization Staff | Medium | High | Role and permission validation |
| Visitors | Low | Medium | Public usability testing |
| Payment Provider | High | Medium | Integration documentation and sandbox testing |
| Identity Providers | Medium | Medium | OAuth documentation and integration testing |
| AI Provider | Medium | Medium | API evaluation and cost assessment |
| Cloudinary | Medium | Medium | Upload and delivery integration testing |
| Hosting Providers | High | Medium | Deployment and infrastructure monitoring |
| Email Provider | Low initially | Low initially | Future integration planning |
| Development Team | High | High | Continuous technical collaboration |
| Technical Reviewers | Medium | High | Architecture and code reviews |

## 5. Stakeholder Communication Plan

| Stakeholder | Communication Method | Frequency |
|---|---|---|
| Project Owner | Project reviews and progress updates | Throughout development |
| Administrators | Requirements reviews and demonstrations | At relevant milestones |
| Organization Owners | Interviews, feedback, and demonstrations | During discovery and validation |
| Participants | Usability tests and feedback sessions | During UI and testing phases |
| Organization Staff | Workflow reviews and role testing | During requirements and testing |
| External Providers | Documentation, support channels, and API testing | During integration |
| Development Team | GitHub issues, pull requests, and technical discussions | Throughout development |
| Technical Reviewers | Design reviews and code reviews | At major milestones |

## 6. Stakeholder Risks and Concerns

| ID | Risk or Concern | Affected Stakeholders | Mitigation |
|---|---|---|---|
| SR-001 | Organizations may submit incomplete or inaccurate verification information. | Administrators, organizations | Category-specific requirements and correction workflow. |
| SR-002 | Participants may experience payment failures. | Participants, organizations | Independent verification and clear payment states. |
| SR-003 | Users may access unauthorized organizational information. | Organizations, participants | Backend authorization and organization-level data isolation. |
| SR-004 | External providers may experience service interruptions. | All users | Graceful failure handling and reliable local state management. |
| SR-005 | AI may generate inaccurate information. | Participants, organizations | Ground responses in approved data and require human review where appropriate. |
| SR-006 | Limited hosting resources may affect performance. | All users | Monitor resource usage and optimize the application. |
| SR-007 | Staff permissions may be incorrectly assigned. | Organizations | Predefined roles and backend permission enforcement. |
| SR-008 | Concurrent registrations may exceed event capacity. | Participants, organizations | Database transactions and concurrency controls. |

## 7. Stakeholder Scope Boundaries

The following distinctions apply:

1. Visitors can browse public information without an account.
2. Participants must authenticate before registering.
3. Organizations must be approved before publishing events.
4. Organization staff operate within their assigned permissions.
5. Platform administrators perform platform-level administrative actions.
6. External providers support specific integrations but do not control EthioConnect's internal business rules.
7. A separate public organization directory is not included in the initial scope.
8. General user reporting and centralized audit-log functionality are not included in the initial scope.

## 8. Assumptions and Open Questions

- The initial platform will serve different categories of Ethiopian organizations.
- Organizations will be responsible for the accuracy of their submitted information.
- Payment and authentication services will be subject to provider availability and account configuration.
- Actual email delivery will be enabled in a later stage after the necessary domain and provider setup.
- The exact platform administrator access model remains undecided.
- The exact organization staff roles and permissions remain undecided.
- Formal stakeholder interviews and external organizational validation may refine this document.

## 9. Approval

| Role | Name | Approval | Date |
|---|---|---|---|
| Project Owner | TBD | Pending | TBD |
| Technical Reviewer | TBD | Pending | TBD |

**Document status:** Initial Draft.