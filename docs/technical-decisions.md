# Technical Decisions

[Back to case study](../README.md)

These summaries describe selected decisions from the project's development history. They are retrospective explanations, not original signed architecture decision records.

## TD-01: Centralize candidate matching

**Context:** Different interfaces could present inconsistent compatibility scores because calculation logic was duplicated.

**Decision:** Centralize the authoritative calculation in the backend and consume its result from the frontend.

**Rationale:** A single source of calculation reduces duplicated business rules and makes changes easier to validate.

**Trade-off:** Clients depend on the backend contract. Changes to calculation inputs and output semantics require coordinated validation.

**Validation focus:** Verify consistent scores across interfaces and prevent duplicate applications.

## TD-02: Enforce authorization for messaging

**Context:** Messaging operates across HTTP and real-time connections, with different ways to access conversation information.

**Decision:** Enforce participant-based access checks across both communication paths and restrict job-specific information according to permissions.

**Rationale:** Authorization needs to hold across transport mechanisms, not merely in the interface.

**Trade-off:** Permission changes and reconnection behavior require additional regression coverage.

**Validation focus:** Authorized participant access, denied access for nonparticipants, conversation switching and reconnection behavior.

## TD-03: Unify project representations

**Context:** Profile projects and their showcased representations needed a consistent lifecycle.

**Decision:** Use a shared project entity and allow optional publication to the feed. Separate removal of a publication from deletion of the project.

**Rationale:** A common model reduces divergent records and clarifies the project lifecycle.

**Trade-off:** Existing data must be migrated carefully, and edits or deletions must preserve the intended relationships.

**Validation focus:** Existing record preservation, consistent editing across views and project survival after publication removal.

## TD-04: Evolve relational persistence

**Context:** The original product used PHP and MySQL. The later architecture uses an Express API and a PostgreSQL database.

**Decision:** Manage the relational model with Prisma and versioned schema migrations.

**Rationale:** Explicit schema evolution supports maintenance and review as features change.

**Trade-off:** Migration compatibility must be validated against the intended environment. Successful application builds alone do not guarantee database compatibility.

**Validation focus:** Migration application, existing data preservation and integration tests using an isolated database.
