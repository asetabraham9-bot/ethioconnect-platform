# EthioConnect Business Rules

**Document ID:** EC-BR-001  
**Version:** 0.1  
**Status:** Initial Draft  
**Project:** EthioConnect

## 1. Purpose

This document defines the business policies and operational rules governing EthioConnect.

These rules guide system behavior, authorization, data validation, implementation, and testing.

## 2. Organization Registration and Verification

### BR-ORG-001: Pending Organization Access Policy

An unverified organization may:
- Access its organization dashboard.
- Create and update its organization profile.
- Upload its logo and verification documents.
- Create, edit, save, and delete unpublished event drafts.
- View its verification application status.
- Respond to administrator correction requests.

An unverified organization may not:
- Publish events or training programs.
- Accept participant registrations.
- Initiate paid registrations or collect event payments.
- Present itself as a verified organization.

### BR-ORG-002: Organization Category Eligibility

The platform shall support registration applications from:
- Universities and colleges.
- Government institutions.
- NGOs and nonprofits.
- Private training centers.
- Private companies and businesses.
- Community-based organizations.
- Professional associations.
- Other legally established organizations.

Selecting a category does not automatically grant verified status.

### BR-ORG-003: Organization Staff Management

- An organization may have multiple staff accounts.
- Authorized organization administrators can invite staff.
- Staff members receive predefined roles.
- Permissions depend on assigned roles.
- Custom permission creation is excluded from the initial scope.

### BR-ORG-004: Category-Specific Verification

- Verification evidence must vary according to organization category.
- Each category may have its own required supporting documents.
- A common organization information baseline should apply where appropriate.
- New categories and their verification requirements must be extensible.
- Administrators determine whether submitted evidence is sufficient.

### BR-ORG-005: Verification Correction Workflow

When an application contains missing or incorrect information:
1. The administrator returns the existing application for correction.
2. The administrator provides a correction explanation.
3. The organization edits the existing application.
4. The organization resubmits the same application.
5. The administrator reviews the updated submission.

The organization must not need to start a new application for ordinary corrections. Previous application revisions and correction history must remain available.

## 3. Organization Administration

### BR-ADMIN-001: Organization Suspension

- Authorized administrators may suspend an organization.
- Suspended organizations cannot publish events.
- Suspended organizations cannot accept new registrations.
- Administrators may reactivate suspended organizations.
- Existing registrations remain available for administrative handling.

### BR-ADMIN-002: User Account Management

- Authorized administrators may view user accounts.
- Authorized administrators may suspend and reactivate user accounts.
- Suspended users cannot access protected platform functionality.

### BR-ADMIN-003: Event Moderation

- Administrators may review published events.
- Administrators may hide or remove inappropriate events.
- Event moderation is restricted to authorized administrators.

### BR-ADMIN-004: Administration Scope

The initial platform does not include:
- User reporting of organizations, events, or content.
- A general centralized audit-log feature.
- A Super Admin and Moderator role hierarchy.
- A public directory of verified organizations.

Organization verification correction history remains supported independently of general audit logging.

## 4. Event Management

### BR-EVENT-001: Event Categories

The system supports:
- Training programs.
- Workshops.
- Conferences.
- Seminars.
- Other events.

### BR-EVENT-002: Event Delivery Formats

Events may be:
- Physical.
- Online.
- Hybrid.

### BR-EVENT-003: Event Publication Eligibility

Only approved and active organizations may publish events.

### BR-EVENT-004: Event Capacity

- Organizations define the maximum participant quota for events with limited capacity.
- The system tracks confirmed registrations.
- Confirmed registrations must never exceed the configured quota.
- The system must prevent concurrent registration attempts from exceeding capacity.

### BR-EVENT-005: Automatic Registration Closure

When the event's confirmed participant quota is reached:
- Registration automatically closes.
- New registration attempts are rejected.
- The event remains available for viewing unless another rule changes its visibility.

### BR-EVENT-006: Manual Registration Closure

Organizations may manually close registration before the scheduled closing date or before reaching the participant quota.

### BR-EVENT-007: Registration Period

Organizations define registration opening and closing dates. Participants may register only while registration is open and the event is otherwise eligible for registration.

### BR-EVENT-008: Event Cancellation

- Organizations may cancel events.
- A cancellation reason must be recorded.
- Registered participants must receive an in-app notification.
- The initial system does not support refunds for cancelled events.

## 5. Participant Registration

### BR-REG-001: Individual Registration

Each participant registers for themselves only.

Group registration or registering another person is excluded.

### BR-REG-002: Public Event Discovery

Visitors may browse publicly available events without creating an account.

### BR-REG-003: Authentication Requirement

Participants must authenticate before submitting a registration.

### BR-REG-004: Custom Registration Questions

Organizations may define additional event-specific questions.

Examples include:
- Education level.
- Institution.
- Professional experience.
- Relevant qualifications.

The system must validate answers according to configured question requirements.

### BR-REG-005: Duplicate Registration Prevention

A participant must not have multiple active registrations for the same event.

### BR-REG-006: Registration Confirmation

A registration is confirmed only when the required registration conditions are satisfied.

For paid events, successful backend payment verification is mandatory.

### BR-REG-007: Registration Cancellation

Participants may request cancellation of their registrations. Exact cancellation eligibility and quota-release behavior remain unresolved.

### BR-REG-008: Registration Confirmation Format

The platform provides ordinary digital registration confirmation and registration history.

QR-code tickets are not issued.

## 6. Payment Management

### BR-PAY-001: Payment Provider

Chapa is the selected payment integration for the initial release.

### BR-PAY-002: Paid Registration Workflow

1. Participant submits registration.
2. System checks event availability and capacity.
3. Participant proceeds to Chapa checkout.
4. Backend verifies the transaction.
5. System confirms registration after successful verification.
6. Confirmed registration updates event capacity.
7. Registration closes automatically when the quota is reached.

### BR-PAY-003: Payment Verification

A browser redirect alone must never be considered proof of payment.

The backend must independently verify payment status with the payment provider.

### BR-PAY-004: Payment Amount and Currency

The backend must verify the transaction amount and currency against the expected event payment.

The initial platform currency is Ethiopian Birr (ETB).

### BR-PAY-005: Failed Payments

Failed or unverified transactions must not result in confirmed registrations.

Eligible participants may retry payment while registration remains available.

### BR-PAY-006: Duplicate Payment Notifications

Duplicate provider notifications must not create duplicate payment processing or registration confirmation.

### BR-PAY-007: Payment Reservation and Expiration

The duration for which pending payments reserve event capacity, and the behavior when payment expires, remain unresolved and require a dedicated decision before implementation.

### BR-PAY-008: Refund Policy

Refund processing for cancelled events is excluded from the initial release.

## 7. File Management

### BR-FILE-001: Storage Provider

Cloudinary is the selected file and image storage provider.

### BR-FILE-002: Upload Authorization

Only authorized users may upload files relevant to their permissions.

### BR-FILE-003: File Security

The backend must validate upload permissions, file types, and file sizes.

### BR-FILE-004: Credential Protection

Private Cloudinary credentials must never be exposed in frontend code.

## 8. Notifications and Communication

### BR-NOT-001: In-App Notifications

The system provides in-app notifications for:
- Registration confirmation.
- Payment success or failure.
- Event cancellation and schedule changes.
- Registration opening and closing.
- Organization verification updates.

### BR-NOT-002: Real-Time Delivery

WebSockets support real-time notification delivery.

### BR-NOT-003: Organization Announcements

Organizations may send announcements to registered participants.

### BR-NOT-004: Dashboard Updates

Organization dashboards receive real-time updates when registrations are confirmed or payment status changes.

### BR-NOT-005: Email Delivery

Actual email notification sending is postponed. The architecture should remain ready for future integration.

## 9. Artificial Intelligence

### BR-AI-001: Event Description Assistant

AI helps organizations prepare event descriptions. Generated content must be reviewed by the organization before publication.

### BR-AI-002: Event Discovery Assistant

AI helps participants discover relevant training programs and events.

### BR-AI-003: FAQ Assistant

AI answers questions using approved platform and event information.

### BR-AI-004: Information Accuracy

AI must not invent:
- Event details.
- Payment status.
- Registration availability.

When reliable information is unavailable, the assistant must communicate that limitation.

## 10. Localization and Currency

### BR-LOC-001: Initial Language

English is the initial interface language.

### BR-LOC-002: Future Localization

The system architecture should support future Amharic localization.

### BR-LOC-003: Currency

Ethiopian Birr (ETB) is the initial currency for event pricing and payments.

## 11. Outstanding Business Decisions

The following rules require further stakeholder clarification:

1. Exact predefined organization staff roles and permissions.
2. Exact administrator access and permission model.
3. Registration approval behavior for free events.
4. Pending payment reservation duration and expiration.
5. Participant cancellation eligibility and quota release.
6. Attendance recording method.
7. Detailed verification evidence requirements by organization category.
8. Exact event lifecycle and transition restrictions.
9. AI provider and usage limitations.
10. Notification timing and delivery preferences.

**Document status:** Initial Draft  
**Next revision:** After requirements validation.