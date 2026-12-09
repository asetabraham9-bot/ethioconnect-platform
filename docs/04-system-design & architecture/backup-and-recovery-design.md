# EC-AD-007: Backup and Recovery Design

**Project:** EthioConnect  
**Document:** Backup and Recovery Design  
**Document ID:** EC-AD-007  
**Version:** 0.1  
**Status:** Proposed  
**Category:** System Design  

---

## 1. Purpose

This document defines the backup, data recovery, and disaster recovery strategy for EthioConnect.

The goal is to protect critical platform data against accidental deletion, database corruption, application errors, infrastructure failures, and security incidents.

The strategy prioritizes data integrity, affordable infrastructure, and a recovery process that can be tested and maintained by a small development team.

## 2. Scope

The backup and recovery strategy covers:

- PostgreSQL database hosted on Neon.
- Database schema, relationships, indexes, and constraints.
- User accounts and organization information.
- Verification applications and documents' metadata.
- Events, registrations, payments, tickets, and attendance.
- Notifications and announcements.
- AI usage records and operational data.
- Cloudinary file-storage metadata and recovery references.
- Deployment configuration and environment-variable documentation.

It does not treat temporary application logs, cached data, or active WebSocket connections as primary backup data.

## 3. Data Protection Strategy

### 3.1 PostgreSQL Database

Neon PostgreSQL is the primary persistent data store.

The initial strategy will use:

1. Neon's managed backup and restore capabilities.
2. Point-in-time recovery (PITR), subject to the selected Neon plan.
3. Periodic logical database exports.
4. Secure storage of selected backup exports outside the primary database environment.

Neon's native recovery features should be preferred for restoring a database to a specific point in time when supported.

Logical exports provide an additional recovery option and portability between PostgreSQL environments.

### 3.2 File Storage

Cloudinary stores uploaded files, including:

- Organization logos.
- Event cover images and gallery images.
- Organization verification documents.

PostgreSQL stores file metadata and Cloudinary references, not the actual file binaries.

The recovery strategy will preserve:

- Cloudinary public IDs.
- Resource types and formats.
- File categories and ownership references.
- Access-control information for private files.
- Relevant upload timestamps and metadata.

Cloudinary's own asset-management and recovery capabilities must be evaluated before production.

A database backup alone does not guarantee that the referenced Cloudinary files still exist.

### 3.3 Source Code and Configuration

GitHub is the primary source-code recovery mechanism.

The following must be maintained:

- Application source code.
- Prisma schema and migrations.
- Environment-variable templates.
- Deployment configuration.
- Architecture and operational documentation.
- Database recovery procedures.

Actual secrets, API keys, database credentials, and OAuth client secrets must never be committed to GitHub.

## 4. Backup Schedule

The following schedule is a proposed initial operational policy. Actual automated backup availability and retention depend on the selected hosting plans.

| Data / Resource | Backup Strategy | Proposed Frequency |
|---|---|---|
| PostgreSQL | Managed backup / PITR | Provider-supported |
| PostgreSQL logical export | Encrypted export | Weekly |
| Critical database export | Additional export | Before major migrations |
| GitHub source code | Git history and remote repository | Every approved commit |
| Prisma migrations | Version-controlled | Every schema change |
| Environment configuration | Secure secrets manager / protected records | After configuration changes |
| Cloudinary assets | Provider capabilities and recovery assessment | Periodic review |

Before major database migrations or destructive maintenance, create a recoverable database backup or snapshot.

## 5. Backup Retention

The following retention periods are proposed and must be confirmed against hosting costs and operational needs.

| Backup Type | Proposed Retention |
|---|---|
| Managed database recovery history | According to provider plan |
| Weekly logical exports | 4 weeks |
| Monthly recovery exports | 3 months |
| Pre-migration backups | Until migration is verified and rollback is no longer required |

Backups must be deleted securely when their approved retention period expires.

Retention policies must also consider privacy obligations and applicable Ethiopian legal requirements.

## 6. Backup Security

All backup files must be protected against unauthorized access.

Security requirements:

- Encrypt database exports before external storage.
- Restrict backup access to authorized maintainers.
- Never store database exports in public GitHub repositories.
- Keep encryption keys separate from backup files.
- Use secure credentials for backup automation.
- Avoid including unnecessary personal information in operational exports.
- Record backup creation time, database environment, and backup status.
- Protect backup storage against accidental deletion.

Production backups must not be accessible through public application URLs.

## 7. Recovery Scenarios

### 7.1 Accidental Data Modification or Deletion

If important records are accidentally modified or deleted:

1. Stop the affected operation if it is still running.
2. Identify the affected tables and records.
3. Determine the approximate time of the incident.
4. Evaluate whether individual records can be recovered safely.
5. Use PITR or a separate restored database when necessary.
6. Validate recovered data before applying it to production.

Avoid restoring the entire production database when a smaller, verified recovery is possible.

### 7.2 Database Corruption or Failure

If the primary database becomes unavailable or corrupted:

1. Confirm the failure and identify its scope.
2. Prevent further application writes where necessary.
3. Select the latest valid recovery point.
4. Restore into a separate database environment.
5. Validate schema, relationships, and critical records.
6. Verify payment and registration consistency.
7. Redirect the application to the recovered database after approval.

### 7.3 Failed Database Migration

If a deployment introduces a destructive schema or migration problem:

1. Stop additional deployments.
2. Inspect migration logs and database state.
3. Determine whether a forward-fix or rollback is safer.
4. Restore a pre-migration backup if necessary.
5. Verify application compatibility with the recovered schema.
6. Resume normal operations after validation.

Database migrations must not assume that reversing SQL changes automatically restores deleted data.

### 7.4 Cloudinary File Loss

If an uploaded file becomes unavailable:

1. Identify the affected asset using its database metadata.
2. Check Cloudinary asset availability.
3. Attempt recovery using provider-supported capabilities.
4. Re-upload a verified original if available.
5. Update the corresponding file metadata.
6. Verify private-file access permissions.

Missing verification documents must not be replaced with unrelated files or made publicly accessible.

## 8. Recovery Validation

A restored database must pass the following checks before production use:

- Database connection succeeds.
- Prisma schema and database structure are compatible.
- Required tables and indexes exist.
- Foreign-key relationships remain valid.
- User and organization records are accessible.
- Organization memberships and roles remain correct.
- Event and registration records are consistent.
- Payment attempts and transaction references are preserved.
- QR tickets remain associated with the correct registrations.
- Attendance records remain valid.
- Notifications and announcements are accessible.
- Cloudinary references are checked for availability.
- Authentication and authorization work correctly.

Payment records require particular care. A recovery operation must not accidentally create duplicate successful payments or confirmations.

After restoration, reconcile payment records against Chapa transaction references and available provider records before resuming payment processing.

## 9. Recovery Objectives

Two recovery objectives will guide the initial operational design.

**Recovery Point Objective (RPO):** The maximum acceptable amount of data loss measured in time.

**Recovery Time Objective (RTO):** The maximum acceptable time to restore service after a failure.

Proposed initial targets:

| Objective | Proposed Target |
|---|---|
| RPO | 24 hours maximum for the initial demonstration |
| RTO | 8 hours maximum for the initial demonstration |

These are planning targets, not guaranteed provider capabilities.

The final objectives must be validated against the selected Neon plan, backup automation, deployment environment, and recovery-test results.

For payment and registration data, application-level transaction integrity and provider reconciliation remain mandatory even when the recovery objectives are met.

## 10. Backup Automation

Backup operations should be automated wherever supported.

A scheduled backup process should:

1. Connect using a restricted database credential.
2. Generate a logical database export.
3. Encrypt the export.
4. Upload it to approved protected storage.
5. Record backup metadata.
6. Verify that the uploaded backup is readable.
7. Report success or failure.
8. Apply retention rules.

Backup automation must not depend on a developer's personal computer being powered on.

A failed backup must generate an operational alert.

## 11. Recovery Testing

Backups are not considered reliable until restoration has been tested.

The team should periodically:

- Restore a backup into a separate test database.
- Validate database structure and relationships.
- Run Prisma migration compatibility checks.
- Test authentication and organization access.
- Verify registration and payment consistency.
- Check representative Cloudinary asset references.
- Record recovery duration and identified problems.

### Recovery Test Cases

| Test ID | Scenario | Expected Result |
|---|---|---|
| REC-001 | Restore a logical database export | Database restores successfully |
| REC-002 | Restore to a previous point in time | Database reflects the selected recovery point |
| REC-003 | Recover from a failed migration | Application returns to a compatible database state |
| REC-004 | Validate restored payment records | Payment references and registration states remain consistent |
| REC-005 | Validate restored QR tickets | Tickets remain linked to their original registrations |
| REC-006 | Verify Cloudinary references | Available files remain accessible under correct permissions |
| REC-007 | Simulate backup failure | Operational alert is generated |
| REC-008 | Restore into an isolated environment | Recovery can be tested without modifying production |

Recovery tests must not use destructive operations against the live production database.

## 12. Monitoring and Alerts

The system should monitor:

- Last successful backup timestamp.
- Backup job failures.
- Backup storage availability.
- Backup file integrity.
- Database availability.
- Database storage usage.
- Recovery-test results.
- Unexpected database restoration or migration failures.

Alerts should be sent to authorized maintainers through the selected operational monitoring mechanism.

## 13. Operational Responsibilities

| Responsibility | Owner |
|---|---|
| Configure database backup capabilities | Technical maintainer |
| Maintain backup automation | Backend / DevOps maintainer |
| Protect backup credentials and encryption keys | Authorized technical maintainer |
| Monitor backup failures | Technical maintainer |
| Execute recovery procedures | Authorized technical maintainer |
| Validate restored application data | Development team |
| Approve production recovery | Project owner / authorized maintainer |
| Review retention policy | Project owner and technical maintainer |

## 14. Implementation Considerations

During implementation:

- Verify Neon's current backup, restore, and PITR capabilities for the selected plan.
- Select secure external storage for logical exports.
- Implement backup automation outside the application request lifecycle.
- Use restricted database credentials.
- Document restore commands and required environment variables.
- Keep Prisma migrations in Git.
- Test restoration before production deployment.
- Document recovery procedures in the project repository.

Suggested operational documentation:

```text
docs/
└── 08-maintenance/
    ├── backup-procedure.md
    ├── database-recovery-procedure.md
    ├── disaster-recovery-runbook.md
    └── recovery-test-records.md
```

## 15. Open Decisions

The following decisions remain pending:

1. Final backup retention periods.
2. External backup storage provider.
3. Encryption and key-management approach.
4. Backup automation schedule and execution environment.
5. Final RPO and RTO after hosting-plan evaluation.
6. Cloudinary asset recovery and retention strategy.
7. Recovery approval and incident communication procedure.
8. Production data retention requirements under applicable regulations.

These decisions should be finalized before production launch.

## 16. Acceptance Criteria

The backup and recovery design is ready for implementation when:

- Database backup capabilities have been confirmed.
- A secure backup destination has been selected.
- Backup and retention policies have been approved.
- Backup automation has been designed.
- Recovery procedures have been documented.
- Restoration has been tested successfully.
- Payment and registration consistency checks are defined.
- Authorized maintainers understand their recovery responsibilities.

---

**End of Document EC-AD-007**