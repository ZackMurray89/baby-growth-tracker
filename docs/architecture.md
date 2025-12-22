# Architecture Overview

This document describes the high‑level architecture of the Baby Growth
Tracker project.

The primary goals of the architecture are:

- Data privacy and safety
- Long‑term maintainability
- Clear separation of concerns
- Minimal vendor lock‑in
- Ease of future expansion (mobile, admin, analytics)

---

## Monorepo Structure

The project is organized as a monorepo using pnpm workspaces and Turborepo.

### apps/

Application layer. These contain framework‑specific code and minimal
business logic.

- web/ — Main Next.js web application
- api/ — Express.js HTTP API
- admin/ — Administrative dashboard (future)

### packages/

Shared, framework‑agnostic code.

- db/ — Database schema, migrations, and queries (Drizzle + Postgres)
- auth/ — Authentication and authorization logic
- ui/ — Reusable UI components and design primitives
- config/ — Shared configuration (TypeScript, linting, etc.)
- utils/ — General utility functions

### internal/

Non‑shippable internal tooling.

- docker/ — Dockerfiles and local containers
- scripts/ — Helper scripts for development and maintenance

---

## Backend Architecture

The backend follows a layered approach:

- HTTP Layer (apps/api)
- Business Logic (packages/\*)
- Persistence Layer (packages/db)

The API should remain thin and delegate logic to shared packages.

---

## Frontend Architecture

The web application is built using Next.js and consumes the API via HTTP.

UI components are shared via `packages/ui` where appropriate.

---

## Data & Storage

- Primary database: PostgreSQL (Neon)
- ORM / query builder: Drizzle
- Media storage: Object storage (e.g. S3 or compatible)
- Sensitive data is never stored in client‑side storage

---

## Security Considerations

- Least‑privilege access patterns
- No direct database access from clients
- All secrets managed via environment variables
- Security scanning via GitHub Actions

---

## Future Considerations

- Mobile applications
- Offline support
- Data export and portability
- Regional data residency
