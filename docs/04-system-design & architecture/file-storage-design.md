# EC-AD-006: File Storage and Upload Integration Design

**Project:** EthioConnect  
**Document:** File Storage and Upload Integration Design  
**Document ID:** EC-AD-006  
**Version:** 0.1  
**Status:** Initial Design  
**Parent Document:** `architecture.md`

**Related Documents:**
- `requirements-resolution.md`
- `functional-requirements.md`
- `non-functional-requirements.md`
- `database-logical-erd.md`
- `database-dictionary.md`
- `authentication-design.md`
- `authorization-design.md`
- `payment-integration-design.md`
- `ai-integration-design.md`
- `websocket-design.md`

---

## 1. Purpose

This document defines how EthioConnect stores, manages, validates, and retrieves uploaded files using Cloudinary.

The integration must support:

- Organization logos.
- Organization verification documents.
- Event cover images.
- Event gallery images.
- Other approved public event media.

The design prioritizes secure uploads, controlled access, efficient media delivery, and protection of private organizational documents.

## 2. Scope

### 2.1 Included

- Cloudinary integration.
- Image and document uploads.
- File validation.
- Public and private storage classification.
- Upload authorization.
- Secure file access.
- File metadata persistence.
- File replacement and deletion.
- Upload failure handling.
- Storage usage controls.
- Security testing.

### 2.2 Excluded from Initial Release

- General-purpose cloud file management.
- Collaborative document editing.
- Video streaming.
- Large-scale document processing.
- Automatic document authenticity verification.
- AI-based verification document approval.
- User-generated file sharing outside platform workflows.

## 3. Technology Selection

**Selected provider:** Cloudinary

Cloudinary will handle file storage, media delivery, and supported image transformations.

PostgreSQL will store file metadata and Cloudinary identifiers, not the actual file binaries.

### 3.1 Storage Categories

Files are divided into two security categories.

| Category | Examples | Access |
|---|---|---|
| Public media | Organization logos, event cover images, event gallery images | Publicly accessible |
| Private documents | Organization verification certificates and supporting documents | Authorized access only |

The system must never treat a private verification document as public media.

### 3.2 Storage Organization

Use separate Cloudinary folders or equivalent organizational paths.

Example:

```text
ethioconnect/
├── public/
│   ├── organizations/
│   │   └── {organizationId}/
│   │       └── logo/
│   └── events/
│       └── {eventId}/
│           ├── cover/
│           └── gallery/
│
└── private/
    └── verification/
        └── {organizationId}/
            └── {applicationId}/
```

Folder paths organize assets but do not independently enforce access control. Private delivery must use Cloudinary's appropriate authenticated or private asset-delivery mechanisms.

## 4. High-Level Architecture

```mermaid id="z8q6tn"
flowchart TD
    A["User"] --> B["React Frontend"]
    B --> C["File Upload API"]
    C --> D["Authentication"]
    D --> E["Authorization and Validation"]
    E --> F["Upload Service"]
    F --> G["Cloudinary Adapter"]
    G --> H["Cloudinary Storage"]
    F --> I[("PostgreSQL")]
    I --> J["File Metadata"]
    B --> K["Authorized File Access API"]
    K --> D
    K --> E
    E --> G
    G --> H
```

### 4.1 Responsibilities

**React frontend**
- Select files.
- Display file previews where appropriate.
- Submit uploads.
- Show upload progress.
- Display permitted media.

**Upload API**
- Authenticate requests.
- Validate file ownership and authorization.
- Apply file-type and size restrictions.
- Coordinate upload operations.

**Upload Service**
- Enforce file business rules.
- Generate secure upload identifiers.
- Communicate with Cloudinary.
- Persist metadata.
- Handle replacements and deletion.

**Cloudinary Adapter**
- Encapsulate Cloudinary SDK operations.
- Upload assets.
- Retrieve permitted delivery information.
- Delete assets.
- Generate secure access URLs where required.

**PostgreSQL**
- Store asset metadata.
- Associate files with organizations, events, or verification applications.
- Maintain file status and ownership references.

## 5. File Categories and Rules

### 5.1 Organization Logos

- Public media.
- Associated with one organization.
- Only authorized organization members can upload or replace the logo.
- Uploaded files must pass validation.
- Old logo assets should be deleted after successful replacement, subject to safe cleanup.

### 5.2 Event Cover Images

- Public media.
- Associated with an event.
- Upload restricted to authorized event-management members.
- Images may be displayed in event cards and public event pages.
- Images must be optimized for web delivery.

### 5.3 Event Gallery Images

- Public media.
- Associated with an event.
- Upload restricted to authorized event-management members.
- Multiple images may be associated with an event.
- Organization members must be able to remove images they are authorized to manage.

### 5.4 Organization Verification Documents

- Private documents.
- Associated with an organization and verification application.
- Only the relevant organization members and authorized platform administrators may access them.
- Must not be delivered through publicly accessible URLs.
- Must not be embedded in public organization profiles.
- Access must be checked by the backend.

## 6. Upload Security

### 6.1 Server-Side Upload Strategy

For the initial release, use a server-mediated upload strategy.

```mermaid id="4t3wqj"
sequenceDiagram
    actor U as User
    participant F as Frontend
    participant A as Express API
    participant V as Validation Service
    participant C as Cloudinary
    participant D as PostgreSQL

    U->>F: Select file
    F->>A: Submit multipart upload
    A->>V: Validate authorization and file
    V-->>A: Validation successful
    A->>C: Upload file
    C-->>A: Asset metadata
    A->>D: Save file metadata
    D-->>A: Metadata saved
    A-->>F: Upload success
    F-->>U: Display uploaded file
```

The server-mediated approach is selected because it provides centralized authorization, file validation, and control over private document handling.

A direct-to-Cloudinary upload strategy may be considered later for larger files, provided secure signed uploads and server-side verification are implemented.

### 6.2 Validation Requirements

The backend must validate:

1. File extension.
2. MIME type.
3. Actual file signature or file content where supported.
4. Maximum file size.
5. Allowed file category.
6. User authorization.
7. Target organization or event ownership.
8. File count limits where applicable.

Never trust a filename or client-provided MIME type alone.

### 6.3 Initial File Policy

Provisional upload limits:

| File category | Allowed formats | Maximum size |
|---|---|---:|
| Organization logo | JPG, JPEG, PNG, WebP | 5 MB |
| Event cover image | JPG, JPEG, PNG, WebP | 5 MB |
| Event gallery image | JPG, JPEG, PNG, WebP | 5 MB |
| Verification documents | PDF, JPG, JPEG, PNG | 10 MB |

These are initial application limits, subject to deployment and provider testing.

SVG uploads are excluded initially because SVG files may contain active or unsafe content.

Executable files, scripts, archives, and unsupported document types must be rejected.

### 6.4 File Naming

Do not rely on original filenames for storage identifiers.

Use generated identifiers for uploaded assets.

Original filenames may be stored as display metadata when necessary, after sanitization.

Avoid placing personal information in Cloudinary public IDs or folder names.

## 7. Public and Private Asset Delivery

### 7.1 Public Assets

Public assets include:

- Organization logos.
- Published event cover images.
- Published event gallery images.

Public assets may use Cloudinary's normal delivery URLs.

The backend must ensure that only approved public assets are associated with publicly visible records.

### 7.2 Private Verification Documents

Verification documents require restricted delivery.

Recommended approach:

- Store verification documents using Cloudinary's private or authenticated delivery type.
- Store the Cloudinary public ID and asset metadata in PostgreSQL.
- Do not expose permanent public delivery URLs.
- Provide an authenticated backend endpoint for access.
- Validate the requesting user's authorization.
- Generate an appropriate temporary secure delivery URL or securely proxy the document.
- Keep access credentials on the backend.

Proposed endpoint:

`GET /api/organizations/:organizationId/verification-documents/:documentId`

The backend must verify that the requester is either:

- An authorized member of the relevant organization, or
- An authorized platform administrator.

A user from another organization must not access the document even if the document ID is known.

### 7.3 Private Asset Access Flow

```mermaid id="x1g43d"
sequenceDiagram
    actor U as Authorized User
    participant F as Frontend
    participant A as Express API
    participant Z as Authorization Service
    participant C as Cloudinary

    U->>F: Request verification document
    F->>A: Request document by ID
    A->>Z: Check membership and permissions
    Z-->>A: Access decision
    A->>C: Request secure asset access
    C-->>A: Secure delivery response
    A-->>F: Authorized document response
    F-->>U: Display or download document
```

The exact delivery mechanism must be tested against Cloudinary's selected account and asset-delivery configuration.

## 8. Database Design

The existing `VERIFICATION_DOCUMENT` entity represents private verification files.

Additional file metadata should be associated with event media and organization logos.

### 8.1 Recommended Entity: FILE_ASSET

A centralized `FILE_ASSET` entity is recommended for reusable file metadata.

Proposed fields:

| Field | Type | Purpose |
|---|---|---|
| `id` | UUID | Internal file identifier |
| `provider` | VARCHAR | CLOUDINARY |
| `public_id` | VARCHAR | Cloudinary asset identifier |
| `asset_id` | VARCHAR | Cloudinary asset ID |
| `resource_type` | VARCHAR | IMAGE or RAW |
| `delivery_type` | VARCHAR | UPLOAD, PRIVATE, AUTHENTICATED |
| `original_filename` | VARCHAR | Sanitized original filename |
| `format` | VARCHAR | File format |
| `mime_type` | VARCHAR | Verified content type |
| `file_size_bytes` | BIGINT | File size |
| `access_level` | VARCHAR | PUBLIC or PRIVATE |
| `status` | VARCHAR | ACTIVE, PENDING, DELETED, FAILED |
| `uploaded_by_id` | UUID | Uploading user |
| `created_at` | TIMESTAMPTZ | Creation time |
| `updated_at` | TIMESTAMPTZ | Last update |

Additional metadata may include:

- Width and height for images.
- Resource version.
- Checksum where available.
- Upload completion timestamp.

### 8.2 Entity Relationships

Recommended relationships:

- ORGANIZATION → FILE_ASSET: organization logo reference.
- EVENT → FILE_ASSET: event cover image reference.
- EVENT_MEDIA → FILE_ASSET: gallery image reference.
- VERIFICATION_DOCUMENT → FILE_ASSET: private document reference.
- USER → FILE_ASSET: uploader reference.

This approach separates provider-specific file storage details from business entities.

### 8.3 Design Considerations

- Cloudinary public IDs must be unique within the provider's asset namespace.
- Deleting an event must not automatically delete historical verification documents.
- File references must not be silently broken.
- Private assets must remain private regardless of frontend visibility.
- Metadata must be retained or safely cleaned according to the associated business record's lifecycle.

If the existing `EVENT_MEDIA` or `VERIFICATION_DOCUMENT` tables already contain the required provider fields, avoid duplicating those fields unnecessarily. The final logical ERD should establish one consistent metadata ownership approach.

## 9. File Upload API Design

Proposed endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/organizations/:organizationId/logo` | Upload or replace organization logo |
| DELETE | `/api/organizations/:organizationId/logo` | Remove organization logo |
| POST | `/api/events/:eventId/media` | Upload event media |
| DELETE | `/api/events/:eventId/media/:mediaId` | Delete event media |
| POST | `/api/organizations/:organizationId/verification-documents` | Upload verification document |
| GET | `/api/organizations/:organizationId/verification-documents` | List authorized verification documents |
| GET | `/api/organizations/:organizationId/verification-documents/:documentId` | Access private document |
| DELETE | `/api/organizations/:organizationId/verification-documents/:documentId` | Remove document when permitted |

All endpoints must apply authentication and resource-level authorization.

The backend must not accept arbitrary Cloudinary public IDs from the frontend as proof of ownership.

## 10. File Replacement and Deletion

### 10.1 Replacement

When a user replaces a logo or event image:

1. Validate the new file.
2. Upload the new asset.
3. Persist its metadata.
4. Update the associated business record.
5. Schedule deletion of the old asset.
6. Confirm the replacement.

The previous asset must not be deleted before the new upload and database update succeed.

### 10.2 Deletion

Deletion must be authorized and coordinated between PostgreSQL and Cloudinary.

Since PostgreSQL and Cloudinary do not share a database transaction:

- Mark the asset as pending deletion.
- Attempt deletion through the provider adapter.
- Update its status after provider confirmation.
- Retry temporary failures.
- Keep enough metadata to identify assets that require cleanup.

A database record must not be treated as successfully deleted from Cloudinary until the provider confirms the operation.

### 10.3 Verification Document Retention

Verification document deletion must respect the verification application lifecycle and applicable retention requirements.

Removing a document from an application must not silently destroy a record required for an ongoing review or historical decision.

The exact retention period remains subject to the privacy and legal retention policy.

## 11. Image Optimization

Cloudinary transformations should be used to improve performance.

Recommended transformations:

- Responsive image sizing.
- Format optimization.
- Quality optimization.
- Thumbnail generation.
- Cropping for event cards.
- Appropriate image dimensions.

Example display purposes:

| Use case | Image presentation |
|---|---|
| Organization logo | Small square or contained image |
| Event card | Landscape thumbnail |
| Event detail page | Larger cover image |
| Event gallery | Responsive image grid |

The frontend should request suitable image sizes rather than downloading original full-resolution assets unnecessarily.

Private documents must not be passed through public transformation URLs.

## 12. Storage Configuration

Backend environment variables:

```env
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
CLOUDINARY_UPLOAD_FOLDER=ethioconnect
```

Rules:

- API secrets remain backend-only.
- Never expose the Cloudinary API secret to React.
- Never commit credentials to Git.
- Use separate configuration for development and production where appropriate.
- Validate that the application is using the intended Cloudinary account.

## 13. Security Requirements

### 13.1 Upload Security

- Validate file contents.
- Restrict allowed file formats.
- Enforce file size limits.
- Generate storage identifiers.
- Authenticate upload requests.
- Authorize access to the target resource.
- Prevent path traversal and unsafe filenames.
- Reject executable or unsupported files.
- Avoid trusting client-supplied asset metadata.

### 13.2 Private Document Security

- Use private or authenticated Cloudinary delivery.
- Restrict access to authorized organization members and platform administrators.
- Generate temporary access URLs where appropriate.
- Avoid permanent public links.
- Never place private document URLs in public API responses.
- Prevent cross-organization document access.

### 13.3 Resource Protection

- Apply upload rate limits.
- Restrict the number of files per operation.
- Enforce total request-size limits.
- Monitor storage usage.
- Protect against repeated failed upload attempts.

### 13.4 Logging

Log operational metadata such as:

- Internal asset ID.
- Uploading user ID.
- Resource category.
- Upload status.
- Provider error category.

Do not log:

- API secrets.
- Private access credentials.
- Sensitive document contents.
- Temporary secure delivery tokens.

## 14. Error Handling

| Scenario | Expected behavior |
|---|---|
| Unsupported file type | Reject upload |
| File exceeds size limit | Reject upload |
| Invalid file content | Reject upload |
| Unauthorized upload | Reject request |
| Organization ownership mismatch | Reject request |
| Cloudinary unavailable | Return temporary upload failure |
| Upload succeeds but database save fails | Attempt safe cleanup or retain for reconciliation |
| Replacement upload fails | Keep existing asset |
| Asset deletion fails | Mark pending deletion and retry |
| Private document access denied | Return forbidden response |
| Missing asset | Return not found |
| Temporary access URL expires | Require a new authorized access request |

## 15. Reliability and Cleanup

The backend should support background cleanup for:

- Incomplete uploads.
- Assets uploaded but not associated with database records.
- Assets pending deletion.
- Orphaned media after failed business operations.

Cleanup jobs must verify asset ownership and association before deleting anything.

A failed cleanup must not affect normal platform operations.

## 16. Testing Strategy

### 16.1 Unit Tests

Test:

- File type validation.
- File size validation.
- Upload authorization.
- Storage path generation.
- Public/private classification.
- Asset metadata mapping.
- Deletion state transitions.

### 16.2 Integration Tests

Test:

- Organization logo upload.
- Event image upload.
- Verification document upload.
- Cloudinary provider adapter.
- Metadata persistence.
- Image replacement.
- Asset deletion.
- Private document access.
- Upload failure cleanup.

### 16.3 Security Tests

Test:

- Unauthorized uploads.
- Cross-organization document access.
- Spoofed MIME types.
- Unsupported file types.
- Oversized files.
- Unsafe filenames.
- Public exposure of private documents.
- Access after membership removal.
- Unauthorized deletion.

### 16.4 Acceptance Tests

| ID | Acceptance criterion |
|---|---|
| FILE-001 | Authorized organization members can upload organization logos. |
| FILE-002 | Authorized event managers can upload event media. |
| FILE-003 | Authorized organizations can upload verification documents. |
| FILE-004 | Unsupported file types are rejected. |
| FILE-005 | Files exceeding configured size limits are rejected. |
| FILE-006 | Public media can be displayed on eligible public pages. |
| FILE-007 | Private verification documents are accessible only to authorized users. |
| FILE-008 | Users cannot access another organization's private documents. |
| FILE-009 | Failed image replacement preserves the existing image. |
| FILE-010 | Failed asset deletion is recorded for retry. |
| FILE-011 | Cloudinary credentials are never exposed to the frontend. |
| FILE-012 | File metadata is stored in PostgreSQL without storing file binaries. |

## 17. Implementation Dependencies

Before implementation:

1. Create and configure the Cloudinary account.
2. Obtain backend credentials.
3. Confirm supported resource and delivery types.
4. Finalize upload size and format limits.
5. Implement the Cloudinary adapter.
6. Implement backend file validation.
7. Implement public media upload and delivery.
8. Implement private verification document access.
9. Finalize file metadata relationships in the logical ERD.
10. Implement cleanup and deletion handling.
11. Test private asset delivery in the deployment environment.

## 18. Open Decisions

| ID | Decision | Resolution |
|---|---|---|
| FS-D01 | Centralized FILE_ASSET entity | Adopt if it avoids duplication across media entities |
| FS-D02 | Exact private delivery mechanism | Verify Cloudinary authenticated/private delivery |
| FS-D03 | Upload limits | Confirm through implementation and hosting tests |
| FS-D04 | Verification document retention | Define before production |
| FS-D05 | Direct signed uploads | Defer unless server-mediated upload becomes a bottleneck |
| FS-D06 | Orphan cleanup schedule | Define during infrastructure implementation |
| FS-D07 | Total storage quotas | Establish according to hosting and provider limits |

---

## 19. References

1. Cloudinary Documentation: https://cloudinary.com/documentation
2. Cloudinary Upload API: https://cloudinary.com/documentation/upload_images
3. Cloudinary Access Control: https://cloudinary.com/documentation/control_access_to_media
4. Cloudinary Image Transformations: https://cloudinary.com/documentation/image_transformations
5. Cloudinary Node.js SDK: https://cloudinary.com/documentation/node_integration

---

**End of Document**

**Next document:** `backup-and-recovery-design.md`