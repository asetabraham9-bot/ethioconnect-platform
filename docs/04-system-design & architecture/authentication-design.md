# Authentication Design

**Project:** EthioConnect  
**Document ID:** EC-AD-001  
**Version:** 0.1  
**Status:** Initial Design  
**Location:** `docs/04-system-design/authentication-design.md`  
**Related Documents:**
- `architecture.md`
- `database-erd.md`
- `database-dictionary.md`
- `requirements-resolution.md`
- `functional-requirements.md`
- `non-functional-requirements.md`

---

## 1. Purpose

This document defines how EthioConnect identifies users, authenticates login attempts, manages sessions, integrates OAuth providers, and protects authentication credentials.

The authentication system supports:

- Local email and password registration.
- Local email and password login.
- Google OAuth.
- GitHub OAuth.
- Secure access-token and refresh-token management.
- Session revocation and logout.
- Password recovery.
- Future email verification.
- Account suspension and deletion enforcement.

Authentication establishes **who the user is**. Authorization determines **what that user is allowed to do** and is documented separately.

## 2. Authentication Architecture

### 2.1 Selected approach

EthioConnect uses token-based authentication with:

- Short-lived JWT access tokens.
- Long-lived, rotating refresh tokens.
- HTTP-only refresh-token cookies.
- Server-side refresh-session records.
- Google and GitHub OAuth.
- Local password authentication.

The backend remains the authority for authentication and session validity.

### 2.2 Authentication request flow

```mermaid
flowchart TD
    A[React Client] --> B[Authentication API]
    B --> C[Authentication Service]
    C --> D{Authentication Method}
    D -->|Email and Password| E[Verify Password]
    D -->|Google OAuth| F[Google Provider]
    D -->|GitHub OAuth| G[GitHub Provider]
    E --> H[User Account]
    F --> H
    G --> H
    H --> I[Create Auth Session]
    I --> J[Issue Access Token]
    I --> K[Set Refresh Cookie]
    J --> A
    K --> A
```

### 2.3 Backend structure

Authentication belongs to a dedicated backend module.

```text
server/src/modules/auth/
├── auth.routes.js
├── auth.controller.js
├── auth.service.js
├── auth.repository.js
├── auth.validation.js
├── auth.constants.js
├── auth.middleware.js
├── strategies/
│   ├── google.strategy.js
│   └── github.strategy.js
└── utils/
    ├── password.js
    ├── token.js
    └── cookie.js
```

Supporting components:

- Centralized error handling.
- Prisma database client.
- Authentication configuration.
- Rate-limiting middleware.
- Security and logging utilities.

Controllers handle HTTP requests. Services enforce authentication rules. Repositories handle database operations.

## 3. User Identity Model

### 3.1 One account per person

A user has one EthioConnect account, even when using multiple authentication methods.

The `users` table is the central identity record.

Authentication methods are connected to that identity:

- Local password credentials.
- Google account.
- GitHub account.

OAuth provider accounts must not become independent EthioConnect user accounts when they belong to an existing user.

### 3.2 OAuth account linking

The `oauth_accounts` table connects external provider identities to users.

Required uniqueness rules:

- One provider identity can belong to only one EthioConnect user.
- A user cannot link the same provider identity twice.
- A user may link multiple supported providers.

Proposed unique constraint:

```sql
UNIQUE (provider, provider_account_id)
```

### 3.3 Duplicate email handling

Email addresses are normalized before comparison.

If a Google or GitHub account returns an email already associated with an existing local account:

1. Do not automatically merge accounts based only on matching email.
2. Require the user to authenticate to the existing account.
3. Allow linking from the authenticated account.
4. Verify the provider identity before completing the link.
5. Prevent one external provider identity from being linked to multiple users.

The OAuth provider's verified-email information must be checked where available.

## 4. Local Authentication

### 4.1 Registration

**Endpoint:** `POST /api/auth/register`

Request fields:

| Field | Required | Description |
|---|---|---|
| Full name | Yes | User's display name |
| Email | Yes | Normalized unique email |
| Password | Yes | Password meeting security policy |

Registration workflow:

1. Validate request fields.
2. Normalize email.
3. Check for an existing account.
4. Validate password policy.
5. Hash the password using a secure password-hashing algorithm.
6. Create the user.
7. Create an authentication session if immediate login is permitted.
8. Return the appropriate authentication response.

The database must never store plaintext passwords.

**Password hashing:** Argon2id is the preferred algorithm. Its parameters must be configured and reviewed against the deployment environment. Password hashes must be upgradeable when hashing parameters change.

### 4.2 Login

**Endpoint:** `POST /api/auth/login`

Request fields:

- Email.
- Password.

Workflow:

1. Validate request data.
2. Normalize email.
3. Retrieve the user.
4. Reject missing accounts using a generic authentication error.
5. Check account status.
6. Verify the submitted password.
7. Create a new authentication session.
8. Generate a short-lived access token.
9. Generate a refresh token.
10. Store the refresh-token hash.
11. Set the refresh token in an HTTP-only cookie.
12. Return the access token and safe user information.

The API must not reveal whether a particular email address exists.

### 4.3 Password policy

The initial policy should require:

- Minimum password length of 12 characters.
- Maximum supported length documented and enforced consistently.
- No common or compromised passwords where a practical checking mechanism is available.
- No unnecessary mandatory character-combination rules.
- Secure password hashing.
- Rate limiting against repeated login attempts.

Users should be encouraged to use unique passwords.

## 5. Access Token Design

### 5.1 Purpose

The access token authorizes authenticated API requests.

### 5.2 Token characteristics

| Property | Design |
|---|---|
| Format | JWT |
| Lifetime | 10–15 minutes initially |
| Signing | Strong asymmetric signing preferred |
| Issuer | EthioConnect API |
| Audience | EthioConnect API |
| Subject | User UUID |
| Claims | Minimal identity and security claims |

Recommended claims:

- `sub`: User ID.
- `iss`: Token issuer.
- `aud`: Intended API.
- `iat`: Issued time.
- `exp`: Expiration time.
- `jti`: Unique token identifier.

Do not place sensitive personal information, passwords, refresh tokens, or unnecessary organization permissions in JWT claims.

### 5.3 Client storage

The React application should keep the access token in application memory.

Avoid storing authentication tokens in:

- `localStorage`.
- `sessionStorage`.
- Browser-accessible persistent storage.

The refresh token must be stored in an HTTP-only cookie.

### 5.4 Access-token validation

Protected API requests must validate:

1. Token signature.
2. Issuer.
3. Audience.
4. Expiration.
5. Required claims.
6. User account status where required.

A valid JWT does not automatically mean the user account is still active. Account suspension and other security-critical changes must be enforced through appropriate server-side checks.

## 6. Refresh Token and Session Management

### 6.1 Refresh token design

Refresh tokens are opaque, cryptographically random values.

They must:

- Be sufficiently unpredictable.
- Be stored only as secure hashes in the database.
- Rotate after successful use.
- Be revocable.
- Have a defined expiration period.

The initial refresh-token lifetime is proposed as 7 days, subject to security testing and operational review.

### 6.2 Authentication session entity

The existing logical database design should include an `auth_sessions` entity.

Proposed fields:

| Field | Purpose |
|---|---|
| id | Session UUID |
| user_id | Authenticated user |
| refresh_token_hash | Hash of current refresh token |
| token_family_id | Identifies a rotation family |
| expires_at | Session expiration |
| revoked_at | Revocation timestamp |
| last_used_at | Last successful refresh |
| created_at | Session creation time |
| updated_at | Last update time |

Additional metadata such as device description and user-agent information may be stored where useful, without collecting unnecessary personal data.

### 6.3 Refresh workflow

**Endpoint:** `POST /api/auth/refresh`

Workflow:

1. Read refresh token from the HTTP-only cookie.
2. Hash the presented token.
3. Locate the corresponding active session.
4. Check expiry and revocation.
5. Verify user account status.
6. Generate a replacement refresh token.
7. Replace the stored token hash.
8. Generate a new access token.
9. Set the replacement refresh cookie.
10. Return the new access token.

Rotation must be atomic.

### 6.4 Refresh-token reuse detection

If an already-rotated refresh token is presented again:

1. Treat the request as a possible token-reuse incident.
2. Revoke the affected token family.
3. Require the user to authenticate again.
4. Record a security event without logging the raw token.

Concurrent refresh requests must be handled carefully to avoid accidental session revocation caused by legitimate duplicate requests.

### 6.5 Logout

**Endpoint:** `POST /api/auth/logout`

Workflow:

1. Identify the current session.
2. Revoke the session.
3. Clear the refresh-token cookie.
4. Return a successful logout response.

**Logout all sessions:** `POST /api/auth/logout-all`

This operation revokes all active sessions belonging to the authenticated user.

### 6.6 Session expiration

A session becomes unusable when:

- Its expiration time is reached.
- It is explicitly revoked.
- Its refresh token is invalid.
- The associated account is suspended or anonymized.

Expired session cleanup may run through a scheduled background job.

## 7. Cookie and Browser Security

### 7.1 Refresh cookie

The refresh-token cookie must use:

| Attribute | Initial policy |
|---|---|
| HttpOnly | true |
| Secure | true in production |
| SameSite | None for the current cross-site deployment arrangement |
| Path | Restricted to authentication endpoints where practical |
| Domain | Not unnecessarily broadened |
| Max-Age | Consistent with refresh-session expiration |

The Vercel frontend and Render backend may operate on different sites. Cookie and CORS settings must therefore be tested in the actual deployment environment.

If custom domains are introduced, reassess whether a same-site cookie arrangement is possible.

### 7.2 CORS

The backend must:

- Allow only configured frontend origins.
- Enable credentials for cookie-based requests.
- Reject unauthorized origins.
- Avoid wildcard origins when credentials are enabled.

### 7.3 CSRF protection

Cookie-authenticated endpoints, especially refresh and logout, must have CSRF protection.

Use an appropriate combination of:

- Strict Origin and Referer validation.
- Secure cookie settings.
- CSRF tokens where required.
- Restriction of accepted content types and methods.

CORS alone is not a complete CSRF defense.

### 7.4 XSS protection

- Keep access tokens out of persistent browser storage.
- Never expose refresh tokens to JavaScript.
- Avoid unsafe HTML rendering.
- Apply a suitable Content Security Policy.
- Validate and encode untrusted content.

## 8. Google OAuth

### 8.1 Purpose

Google OAuth allows users to authenticate using an existing Google account.

### 8.2 Workflow

```mermaid
sequenceDiagram
    participant U as User
    participant C as React Client
    participant A as EthioConnect API
    participant G as Google

    U->>C: Select Continue with Google
    C->>A: Start OAuth
    A->>A: Generate and store state
    A->>G: Redirect to Google
    G->>U: Request authorization
    U->>G: Approve
    G->>A: OAuth callback
    A->>A: Validate state
    A->>G: Exchange authorization code
    G->>A: Verified identity information
    A->>A: Find or create/link account
    A->>A: Create session
    A->>C: Secure one-time login handoff
    C->>A: Exchange one-time code
    A->>C: Access token and refresh cookie
```

### 8.3 Security requirements

- Validate OAuth `state`.
- Use the authorization-code flow.
- Use PKCE where supported.
- Validate provider identity and verified-email information.
- Store provider account identifiers.
- Never store provider access tokens unless an actual integration requires them.
- Never expose access or refresh tokens in callback URLs.

The OAuth callback should use a short-lived, single-use authorization code or equivalent secure handoff mechanism. The React application exchanges that code through the backend before receiving its authenticated session.

## 9. GitHub OAuth

GitHub OAuth follows the same security principles as Google OAuth.

The backend must:

- Validate the OAuth state.
- Exchange authorization codes securely.
- Retrieve the authenticated provider identity.
- Handle public and private email visibility.
- Use verified email information where available.
- Avoid trusting an unverified provider email for automatic account linking.
- Associate the provider identity with the correct EthioConnect user.

A missing or private provider email must be handled through an appropriate account-completion or linking flow.

## 10. Email Verification

### 10.1 Current project constraint

Email verification is designed for future activation.

Actual email delivery is postponed until EthioConnect has an appropriate sending domain and production email configuration.

### 10.2 Database readiness

The `users` table should include:

- `email_verified_at`, nullable.

A future verification-token entity or equivalent secure token mechanism must support:

- Hashed token storage.
- Expiration.
- Single-use validation.
- Resend controls.
- Token revocation.

### 10.3 Future workflow

1. User registers.
2. System creates the account.
3. System generates a verification token.
4. Email provider sends a verification link.
5. User opens the link.
6. Backend validates the token.
7. Backend updates `email_verified_at`.
8. Token is invalidated.

The initial development environment may use controlled test accounts without live email delivery. Production enforcement and registration policy must be finalized before launch.

## 11. Password Recovery

### 11.1 Forgot password

**Endpoint:** `POST /api/auth/forgot-password`

Workflow:

1. Accept an email address.
2. Return a generic response regardless of whether the account exists.
3. Generate a cryptographically secure reset token when appropriate.
4. Store only its hash.
5. Apply a short expiration period.
6. Send a reset link when email delivery is enabled.

### 11.2 Reset password

**Endpoint:** `POST /api/auth/reset-password`

Workflow:

1. Receive reset token and new password.
2. Hash the presented token.
3. Validate token and expiry.
4. Validate the new password.
5. Hash the new password.
6. Update the user's password.
7. Invalidate the reset token.
8. Revoke existing authentication sessions.
9. Require a fresh login.

### 11.3 Security requirements

- Reset tokens must be single-use.
- Tokens must expire.
- Passwords must never be sent in email.
- Responses must not reveal whether an account exists.
- Repeated reset requests must be rate-limited.

## 12. Account Status Enforcement

Authentication must respect account status.

| Account status | Login | Existing session |
|---|---|---|
| ACTIVE | Allowed | Allowed |
| SUSPENDED | Rejected | Must be revoked or blocked |
| ANONYMIZED | Rejected | Must be revoked |

Suspended users must receive a safe, understandable response without exposing internal administrative information.

Account deletion and anonymization must invalidate all authentication sessions and prevent future login.

## 13. Proposed Authentication API

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Create local account |
| POST | `/api/auth/login` | Authenticate with password |
| POST | `/api/auth/refresh` | Rotate refresh token |
| POST | `/api/auth/logout` | Revoke current session |
| POST | `/api/auth/logout-all` | Revoke all sessions |
| GET | `/api/auth/me` | Retrieve current authenticated user |
| GET | `/api/auth/google` | Start Google OAuth |
| GET | `/api/auth/google/callback` | Handle Google callback |
| GET | `/api/auth/github` | Start GitHub OAuth |
| GET | `/api/auth/github/callback` | Handle GitHub callback |
| POST | `/api/auth/forgot-password` | Request password reset |
| POST | `/api/auth/reset-password` | Reset password |
| POST | `/api/auth/verify-email` | Future email verification |
| POST | `/api/auth/resend-verification` | Future verification resend |

OAuth callback routes are browser navigation endpoints, while the other listed endpoints are API operations.

## 14. Authentication Middleware

Protected API routes must use authentication middleware.

The middleware must:

1. Extract the access token from the Authorization header.
2. Validate the token.
3. Identify the user.
4. Check account status where required.
5. Attach authenticated identity to the request context.
6. Continue to the next middleware or controller.

Authentication middleware must not make authorization decisions based solely on frontend role information.

Organization membership and platform administrator permissions are checked by the authorization layer.

## 15. Environment Configuration

The following secrets and configuration values must be provided through environment variables.

| Variable | Purpose |
|---|---|
| `JWT_ACCESS_SECRET` or signing-key configuration | Access-token signing |
| `JWT_ACCESS_EXPIRES_IN` | Access-token lifetime |
| `JWT_ISSUER` | Token issuer |
| `JWT_AUDIENCE` | Token audience |
| `REFRESH_TOKEN_SECRET` | Additional secret material if used by the selected token design |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID |
| `GOOGLE_CLIENT_SECRET` | Google OAuth secret |
| `GOOGLE_CALLBACK_URL` | Google callback URL |
| `GITHUB_CLIENT_ID` | GitHub OAuth client ID |
| `GITHUB_CLIENT_SECRET` | GitHub OAuth secret |
| `GITHUB_CALLBACK_URL` | GitHub callback URL |
| `CLIENT_URL` | Frontend base URL |
| `COOKIE_SECURE` | Production cookie security |
| `COOKIE_SAME_SITE` | Cookie policy |
| `NODE_ENV` | Environment mode |

Secrets must never be committed to Git or exposed to the React application.

Production signing keys must be generated securely and rotated through a controlled process.

## 16. Security and Testing Requirements

### 16.1 Authentication security

- Secure password hashing.
- Short-lived access tokens.
- Refresh-token rotation.
- Refresh-token reuse detection.
- Session revocation.
- OAuth state validation.
- Secure OAuth account linking.
- CSRF protection.
- CORS restrictions.
- Rate limiting.
- Generic login and password-recovery errors.
- No sensitive authentication information in logs.
- Account-status enforcement.

### 16.2 Required tests

| Test ID | Scenario | Expected result |
|---|---|---|
| AUTH-001 | Register with valid information | Account created |
| AUTH-002 | Register using existing email | Rejected |
| AUTH-003 | Register with invalid email | Validation error |
| AUTH-004 | Register with weak password | Validation error |
| AUTH-005 | Login with correct password | Authenticated |
| AUTH-006 | Login with incorrect password | Rejected |
| AUTH-007 | Login to suspended account | Rejected |
| AUTH-008 | Access protected route without token | 401 |
| AUTH-009 | Access protected route with expired token | 401 |
| AUTH-010 | Refresh using valid token | New access and refresh tokens |
| AUTH-011 | Reuse rotated refresh token | Token family revoked |
| AUTH-012 | Logout | Current session revoked |
| AUTH-013 | Logout all sessions | All sessions revoked |
| AUTH-014 | Link an existing Google account safely | Linked to correct user |
| AUTH-015 | Link an existing GitHub account safely | Linked to correct user |
| AUTH-016 | OAuth state mismatch | Rejected |
| AUTH-017 | OAuth callback with invalid provider response | Rejected |
| AUTH-018 | Attempt duplicate provider identity | Rejected |
| AUTH-019 | Request password reset for unknown email | Generic response |
| AUTH-020 | Reuse password-reset token | Rejected |
| AUTH-021 | Refresh after account suspension | Rejected |
| AUTH-022 | Use revoked session | Rejected |
| AUTH-023 | Cross-origin unauthorized request | Rejected |
| AUTH-024 | Refresh with missing or invalid cookie | Rejected |

Tests must cover successful flows, invalid inputs, expired credentials, duplicate requests, concurrent refresh operations, and security failures.

## 17. Database Changes Required

The current logical database design requires the following authentication-related additions or clarifications:

| Entity / field | Requirement |
|---|---|
| `users.email_verified_at` | Nullable timestamp |
| `auth_sessions` | Store hashed refresh tokens and session state |
| `auth_sessions.token_family_id` | Support refresh-token reuse detection |
| `auth_sessions.revoked_at` | Support session revocation |
| `oauth_accounts` | Unique provider and provider-account identity |
| Password reset token storage | Future-ready hashed, expiring, single-use tokens |
| Email verification token storage | Future-ready hashed, expiring, single-use tokens |

The authentication schema should be updated in the logical ERD and database dictionary before implementation.

Token records must never contain raw refresh, password-reset, or email-verification tokens.

## 18. Implementation Sequence

Authentication should be implemented incrementally:

1. Finalize authentication-related database entities.
2. Configure secure password hashing.
3. Implement local registration.
4. Implement local login.
5. Implement access-token generation and validation.
6. Implement refresh-session persistence and rotation.
7. Implement logout and session revocation.
8. Implement `/api/auth/me`.
9. Integrate Google OAuth.
10. Integrate GitHub OAuth.
11. Implement safe account linking.
12. Prepare password recovery.
13. Prepare future email verification.
14. Add security tests and API integration tests.
15. Verify cookie, CORS, and OAuth behavior in the deployed environment.

Each implementation task must be tested before moving to the next.

## 19. Final Design Principles

EthioConnect authentication follows these principles:

- One person, one platform account.
- Multiple authentication methods can connect to the same account.
- Passwords and tokens are never stored in plaintext.
- Access tokens are short-lived.
- Refresh tokens are rotated and revocable.
- OAuth identity must be verified.
- Account linking must be explicit and secure.
- Suspended and anonymized users cannot continue authenticating.
- The backend is the source of truth for identity and session validity.
- Email verification is designed now but activated when email infrastructure is ready.

**Document status:** Initial authentication design established. Authentication database additions and deployment-specific cookie settings must be finalized before implementation.