# EthioConnect

A multi-organization event and training management platform connecting Ethiopian institutions, organizations, and participants.

## Overview

EthioConnect enables organizations to publish and manage training programs, workshops, conferences, seminars, and other events. Participants can discover opportunities, register for events, make payments, receive notifications, and access their tickets.

The platform supports organization verification, role-based access control, event registration management, payment verification, QR-based attendance, and AI-assisted discovery.

## Project Status

**Current stage:** Project documentation completed. Implementation preparation in progress.

## Planned Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React, JavaScript, Tailwind CSS |
| Backend | Node.js, Express |
| Database | PostgreSQL (Neon) |
| ORM | Prisma |
| Authentication | Local authentication, Google OAuth, GitHub OAuth |
| File storage | Cloudinary |
| Payments | Chapa |
| Real-time communication | Socket.IO |
| Testing | Vitest, Supertest, React Testing Library, Playwright |
| Frontend hosting | Vercel |
| Backend hosting | Render |

## Core Features

- Organization registration and verification.
- Organization-specific staff roles and permissions.
- Event creation, publication, and management.
- Public event discovery.
- Participant registration and management.
- Free and paid event registration.
- Payment verification.
- QR-based event attendance.
- In-app notifications and real-time updates.
- AI-assisted event descriptions, discovery, and FAQs.
- Platform administration.

## Project Structure

```text
ethioconnect/
├── backend/
├── frontend/
├── docs/
├── .gitignore
└── README.md
```

## Documentation

Project documentation is maintained in the `docs/` directory, covering:

- Project initiation.
- Requirements engineering.
- System analysis.
- System design and architecture.
- API documentation.
- UI/UX design.
- Testing strategy and acceptance criteria.

## Development Approach

EthioConnect follows an incremental, specification-driven development process:

**Specification → Plan → Implement → Review → Test → Approve → Commit**

Implementation tasks are developed and verified individually.

## License

MIT License, subject to the final repository license decision.