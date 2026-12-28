---
name: liquibase-migration
description: Create or review a PostgreSQL schema change for cart or cart-item data managed by this service's Liquibase changelogs.
---

# Cart Liquibase workflow

1. Read the master changelog and adjacent cart changesets for identifier, ordering, relationship, constraint, and rollback conventions.
2. Add a new uniquely identified changeset; never edit or reuse a potentially applied changeset.
3. Check entity ownership, foreign keys, quantity constraints, uniqueness, and indexes against current repository queries and existing data.
4. Provide a safe rollback where practical; identify data-loss or irreversible operations.
5. Update related persistence tests and verify migration behavior. Run targeted tests and `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`).
