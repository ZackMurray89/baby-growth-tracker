# Baby Growth Tracker

Baby Growth Tracker is an open source application for tracking a child’s
growth, health measurements, and important memories over time.

The project focuses on privacy, long‑term data ownership, and flexibility,
allowing families to track both standard and custom medical or developmental
data without vendor lock‑in.

This project is currently in active development.

---

## Features (Planned & In Progress)

- Track growth metrics (weight, height, head circumference, etc.)
- Support custom user‑defined measurement fields
- Store photos and videos securely
- Journal entries for milestones and notes
- Multiple children per account
- Data export and portability
- Privacy‑first design

---

## Project Structure

This repository is organized as a monorepo.

```text
apps/
  web/     Next.js web application
  api/     Express.js backend API
  admin/   Administrative dashboard (future)

packages/
  db/      Database schema and migrations (Drizzle)
  auth/    Authentication and authorization logic
  ui/      Shared UI components
  config/  Shared configuration
  utils/   Utility functions

internal/
  docker/  Docker and local infrastructure
  scripts/ Helper scripts
```
