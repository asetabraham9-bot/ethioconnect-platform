# EthioConnect Development and Implementation Workflow

## 1. Development objective

Implement EthioConnect incrementally using the approved requirements, business rules, database design, API documentation, UI/UX designs, and testing documentation.

The objective is to produce a functional, maintainable, secure, and demonstrable application without unnecessary development overhead.

## 2. Core development principle

Every implementation task follows this lifecycle:

**Specification → Plan → Implement → Review → Test → Approve → Commit**

No implementation task is considered complete merely because the code has been generated.

## 3. Development phases

### Step 1: Repository inspection and baseline

- Inspect the existing project structure.
- Review package manifests and dependencies.
- Check Git status and existing branches.
- Inspect the current Prisma configuration and database setup.
- Identify completed work and reusable code.
- Confirm the frontend/backend workspace structure.
- Identify missing configurations without overwriting existing work.

**Deliverable:** Approved project baseline and implementation roadmap.

### Step 2: Development environment and foundation

Establish and verify:

- Environment variable management and validation.
- Backend application initialization.
- Frontend application initialization or verification.
- Database connection using Neon PostgreSQL.
- Prisma configuration and database connectivity.
- Centralized error handling.
- Request validation.
- Logging.
- Health-check endpoint.
- Basic automated test setup.
- Git ignore rules and development scripts.

**Deliverable:** A running, testable application foundation.

### Step 3: Database implementation

- Translate the approved ERD into Prisma models.
- Configure database relationships and constraints.
- Add required indexes.
- Create and apply migrations.
- Implement development seed data.
- Verify important state transitions and database constraints.

**Deliverable:** A working database foundation.

### Step 4: Backend module implementation

Implement the approved business modules incrementally.

Each module follows:

Route → Controller → Service → Repository → Database

For each module:

1. Review requirements and business rules.
2. Identify API endpoints and authorization requirements.
3. Implement database operations.
4. Implement business logic.
5. Implement request validation.
6. Implement error handling.
7. Add unit and integration tests.
8. Verify endpoints using Postman or Thunder Client.
9. Review and approve the implementation.
10. Commit the completed work.

**Deliverable:** Tested backend modules matching the API contract.

### Step 5: Frontend implementation

- Inspect approved UI designs.
- Establish the shared frontend structure and reusable components.
- Implement responsive layouts.
- Integrate frontend pages with backend APIs.
- Implement authentication and role-based interfaces.
- Add loading, empty, success, and error states.
- Test important user interactions.

**Deliverable:** Functional interfaces connected to backend services.

### Step 6: Real-time and external integrations

Implement and test:

- Cloudinary file storage.
- Chapa payment integration.
- Socket.IO communication.
- Google and GitHub authentication.
- AI assistants using a selected or mocked provider.
- Future-ready email integration.

Each integration must have isolated configuration, error handling, and tests.

**Deliverable:** Working integrations with controlled failure behavior.

### Step 7: System testing and security

- Run automated unit and integration tests.
- Run API tests.
- Run frontend component tests.
- Run critical Playwright journeys.
- Test organization isolation and role permissions.
- Test payment verification and registration capacity.
- Test QR check-in and duplicate prevention.
- Test responsive interfaces.
- Fix critical defects.

**Deliverable:** Verified application against the acceptance criteria.

### Step 8: Deployment and demonstration

- Configure production environment variables.
- Deploy frontend to Vercel.
- Deploy backend to Render.
- Configure Neon PostgreSQL.
- Configure Cloudinary.
- Apply production database migrations.
- Verify production API and frontend.
- Run final smoke tests.
- Prepare demonstration accounts and scenarios.

**Deliverable:** A working public demonstration of EthioConnect.

## 4. Standard implementation task format

Every coding task should include:

1. **Task ID and title**
2. **Objective**
3. **Requirements and business rules**
4. **Files to create or modify**
5. **Implementation instructions**
6. **Security and authorization requirements**
7. **Expected behavior**
8. **Testing requirements**
9. **Acceptance criteria**
10. **Git commit message**

Tasks should be small enough to review and test independently.

## 5. AI-assisted development workflow

Use the tools according to their strengths:

| Tool                     | Responsibility                                                        |
| ------------------------ | --------------------------------------------------------------------- |
| ChatGPT                  | Requirements, architecture, planning, code review, debugging guidance |
| Codex / Antigravity      | Code implementation and refactoring                                   |
| Google Stitch            | UI design references                                                  |
| VS Code / Antigravity    | Development environment                                               |
| Postman / Thunder Client | API verification                                                      |
| Git / GitHub             | Version control and project history                                   |

AI-generated code must be reviewed before approval. Never expose secrets or production credentials in prompts.

## 6. Git workflow

- Use Git feature branches for implementation tasks.
- Keep the main branch stable.
- Commit after each approved, independently tested task.
- Use conventional commit messages.

Examples:

- `chore: initialize backend foundation`
- `feat: implement authentication module`
- `feat: add organization verification`
- `test: add registration capacity tests`
- `fix: prevent duplicate payment processing`
- `docs: update API documentation`

Do not commit environment secrets, generated dependencies, or unnecessary build artifacts.

## 7. Definition of Done

A task is complete when:

- Approved requirements are satisfied.
- Code follows the agreed architecture.
- Authorization and validation are implemented.
- Relevant automated tests pass.
- API behavior matches its documentation.
- No unresolved critical defect remains.
- Changes are reviewed and approved.
- A meaningful Git commit is created.

## 8. Working agreement

- Implement one manageable task at a time.
- Do not skip testing to save time.
- Do not introduce unnecessary dependencies.
- Do not redesign approved requirements during implementation without approval.
- Do not duplicate existing functionality.
- Keep documentation synchronized when implementation decisions change.
- Prefer simple, maintainable solutions over premature complexity.

**Development principle: Build incrementally, verify continuously, and keep the main branch stable.**
