# Data Model Overview

This document outlines the core data model concepts for the Baby Growth
Tracker project.

The schema is designed to be:

- Flexible (user‑defined fields)
- Auditable (historical records)
- Privacy‑focused
- Easy to evolve over time

---

## Core Concepts

### User

Represents an account holder (parent, guardian, or caregiver).

Responsibilities:

- Authentication
- Ownership of child profiles
- Data access permissions

---

### Child

Represents an individual child being tracked.

A user may have multiple children.
Each child has its own growth data, media, and journal entries.

---

### Measurements

Time‑series data related to growth and health.

Examples:

- Weight
- Height
- Head circumference
- Custom medical fields

Measurements are:

- Associated with a child
- Recorded at a specific point in time
- Immutable once created (updates create new records)

---

### Custom Fields

User‑defined measurement types.

Examples:

- Blood oxygen
- Medication dosage
- Sleep duration

Custom fields are:

- Defined per user or per child
- Stored using flexible schema techniques (e.g. jsonb)
- Typed and validated at the application level

---

### Media

Photos and videos associated with a child.

Media metadata is stored in the database.
Actual files are stored in object storage.

Access is restricted based on ownership and permissions.

---

### Journal Entries

Free‑form text entries associated with a child.

Use cases:

- Milestones
- Doctor visit notes
- Personal memories

Journal entries are timestamped and immutable.

---

## Relationships (High Level)

- User → many Children
- Child → many Measurements
- Child → many Media items
- Child → many Journal Entries
- User → many Custom Field Definitions

---

## Data Privacy

- No unnecessary duplication of sensitive data
- Clear ownership boundaries
- Support for full data export
- No hard deletion without explicit user intent

---

## Schema Evolution

- Migrations are managed via Drizzle
- Backward compatibility is prioritized
- Destructive changes require explicit decisions
