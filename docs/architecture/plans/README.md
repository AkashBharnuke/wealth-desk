# Detailed implementation plans

Implementation-level detail for **one phase at a time**.

The central roadmap is `../implementation-plan.md` — it owns all four phase
definitions and stays concise. This directory holds the detailed plan for
whichever phase is currently active, so the roadmap does not grow into
something nobody reads.

---

## Current state

**No plans exist yet.** Phase 0 is awaiting closure approval, and Phase 0 is
documentation rather than implementation, so it has no detailed plan.

| Expected file | Created when |
|---|---|
| `phase-1-implementation-plan.md` | Phase 1 becomes active |
| `phase-2-implementation-plan.md` | Phase 2 becomes active |
| `phase-3-implementation-plan.md` | Phase 3 becomes active |

**Plans for future phases are deliberately not written.** Writing all three now
would mean planning against specifications that later phases have not yet
settled — Phase 3 depends on `OQ-6` (cost basis) and `OQ-15` (portfolio
formulas), neither of which is decided. A plan built on guesses is worse than
no plan, because it looks authoritative.

---

## What a phase plan contains

Produced at step 2 of the lifecycle in `../implementation-plan.md`, after
inspecting the specifications, architecture, decision records and the actual
repository state:

- Features and functionality in scope.
- Files and folders to create or modify.
- Backend and frontend responsibilities.
- Database changes and migrations.
- API contracts.
- Validation and error handling.
- Authentication and authorization requirements.
- Logging and observability.
- Testing strategy.
- Dependencies.
- Edge cases and failure scenarios.
- Acceptance criteria.
- Risks and implementation order.

A plan is **reviewed and explicitly approved by the owner before any
implementation begins**.

---

## Related documents

| Document | Purpose |
|---|---|
| `../implementation-plan.md` | Central four-phase roadmap and lifecycle |
| `../../specs/project-specification.md` | Approved decisions, open questions, risks |
| `../../specs/acceptance-criteria.md` | Verification conditions |
| `../decisions/README.md` | Decision register |
