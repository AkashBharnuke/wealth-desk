# Architecture Decision Records — WealthDesk

**Owner:** `docs/architecture/`. Records of significant technical decisions,
with the reasoning and trade-offs behind them.

**Current state: twelve decisions are owner-approved and recorded in the
registry below.** Their authoritative text lives in
`../../specs/project-specification.md` §4.0, which single-owns the `ARCH-n`
and `SEC-n` namespaces. Individual ADR files have not yet been written — see
"Pending ADR files".

---

## 1. Purpose

An ADR captures **why** a decision was made, including the options rejected and
what was traded away. Code shows what was decided; it never shows what was
considered and discarded, which is the information a future reader actually
needs when asking "can we change this?"

Per `CLAUDE.md` §4.6, significant technical decisions are documented. This
directory is where.

## 2. When to write one

Write an ADR when a decision:

- Is hard or expensive to reverse (schema shape, token storage, identifier
  type).
- Resolves an `ARCH-n`, `SEC-n`, or `OQ-n` from the project specification.
- Introduces a dependency, framework, or infrastructure component — which
  additionally requires approval per `CLAUDE.md` §3.
- Was contested, or where a reasonable engineer would choose differently.
- Deliberately accepts a known limitation or technical debt.

Do **not** write one for ordinary coding choices, naming, or anything a reader
can see directly in the code. An ADR directory full of trivia is one nobody
reads.

## 3. Lifecycle

```text
Proposed ──> Accepted ──> (later) Superseded by ADR-NNNN
         └─> Rejected
```

An accepted ADR is **never edited** to change its decision. Reversing a
decision means writing a new ADR that supersedes it, and marking the old one
`Superseded`. The history of what was believed and when is the point of the
record.

## 4. Naming

`NNNN-short-kebab-title.md`, zero-padded and sequential:

```text
0001-postgres-version.md
0002-backend-language.md
0003-refresh-token-storage.md
```

Numbers are never reused, including for rejected ADRs.

## 5. Template

```markdown
# ADR-NNNN — <Title>

**Status:** Proposed | Accepted | Rejected | Superseded by ADR-NNNN
**Date:** YYYY-MM-DD
**Resolves:** ARCH-n | SEC-n | OQ-n
**Decided by:** <project owner>

## Context

What forced a decision. Constraints, requirements, and the relevant
specification IDs. Enough that a reader in a year understands the situation
without archaeology.

## Options considered

### Option A — <name>
Description. Pros. Cons.

### Option B — <name>
Description. Pros. Cons.

## Decision

What was chosen, stated plainly.

## Rationale

Why this option over the others. Name the property that decided it.

## Consequences

**Positive:** what this makes easier.

**Negative:** what this makes harder, and what was given up.

**Accepted risks:** known limitations taken on deliberately, with reference to
any `R-n`.

## Revisit when

The concrete condition that should trigger reconsideration — a measurement, a
scale threshold, a new requirement. "Never" is a valid answer; vagueness is
not.
```

## 6. Namespace ownership

**One authoritative owner per namespace.** Duplicate IDs and split ownership
are defects, so this directory does **not** redefine decisions.

| Namespace | Authoritative owner |
|---|---|
| `ARCH-n`, `SEC-n`, `OQ-n`, `R-n`, `CON-n` | `../../specs/project-specification.md` |
| `ADR-nnnn` | This directory |

An ADR file **records** the resolution of an `ARCH-n`/`SEC-n`/`OQ-n` and cites
it in its `Resolves:` field. It does not create a second definition. Where an
approved decision has extended analysis, that analysis lives with the design
(for example `ARCH-15` in `../database/database-design.md` §3.2) and the
specification indexes it.

---

## 7. Approved decisions registry

Approved by the project owner during the Phase 0 reconciliation. Authoritative
text: `../../specs/project-specification.md` §4.0.

| ID | Decision | Status | ADR file |
|---|---|---|---|
| `ARCH-1` | Node 24 LTS (`>=24.15.0`), PostgreSQL 17, Express 5, Angular 22, `pg` 8 | Accepted | Pending |
| `ARCH-2` | Backend in **JavaScript**; no NestJS; no ORM | Accepted | Pending |
| `ARCH-3` | Monorepo with independent npm projects; no workspaces | Accepted | Pending |
| `ARCH-15` | Holdings derived from the transaction ledger; no stored holdings table | **Accepted with conditions** | Pending |
| `ARCH-17` | Zod for request validation (supersedes the open `ARCH-5`) | Accepted | Pending |
| `ARCH-18` | Centralized Pino logging (supersedes the open `ARCH-10`) | Accepted | Pending |
| `ARCH-19` | Angular `isReady` authentication bootstrap | Accepted | Pending |
| `ARCH-20` | **SELL locking — parent investment account row lock**; advisory locks rejected | Accepted | Pending |
| `ARCH-21` | **Git strategy — `dev` active branch, `main` stable baseline** | Accepted | Pending |
| `SEC-1` | **Access token in Angular memory; refresh token in HttpOnly cookie** | Accepted | Pending |
| `SEC-3` | Refresh tokens stored hashed server-side | Accepted — closed by `SEC-1` | Pending |
| `SEC-4` | Token-family lineage; reuse revokes the family | Accepted — closed by `SEC-1` | Pending |

### Conditions and consequences worth recording in the eventual ADRs

**`ARCH-15` — accepted with conditions.** `ARCH-20` is now approved, which
resolves the locking half. The remaining condition stands: the no-oversell
guarantee lives in application logic holding a lock, **not** in a schema
constraint, so it is unproven until `AC-40.1` passes with genuine parallelism.
An ADR must record this under **Accepted risks** rather than presenting the
decision as fully settled.

**`ARCH-20` — accepted trade-off.** Account-level locking serializes all
transactions within one account, including transactions in *different*
securities. This reduced concurrency is an accepted MVP position (`R-16`), not
an oversight. The ADR should name the upgrade path (advisory locks keyed on
account + security) and the condition for revisiting it (measured lock wait
time), so a future reader does not re-derive the analysis.

**`SEC-1` — closed two other decisions.** The approval text names hashed
server-side storage and token-family lineage, which promoted `SEC-3` and
`SEC-4` from recommendations to requirements. `SEC-4` carries a **schema**
consequence: the refresh-token table needs a lineage column from the moment it
is created in Phase 1. Adding it later means migrating a table holding live
sessions.

**`SEC-1` left `SEC-5` open.** The approval requires that concurrent refresh
not cause storms, but frontend single-flight cannot coordinate across browser
tabs. The backend tolerance mechanism — grace window or atomic single-winner —
remains an open decision needed in Phase 1.

### Closed by supersession

| ID | Superseded by |
|---|---|
| `ARCH-5` (validation library) | `ARCH-17` |
| `ARCH-10` (logging) | `ARCH-18` |
| `OQ-12` (holdings derived or stored) | `ARCH-15` |

IDs are retained, never reused, so existing references stay valid.

---

## 8. Pending ADR files

Twelve decisions are approved but have no ADR file yet. Proposed numbering
when written (one ADR covers the three linked token decisions):

| Proposed | Resolves |
|---|---|
| `0001-component-versions.md` | `ARCH-1` |
| `0002-backend-language-javascript.md` | `ARCH-2` |
| `0003-independent-npm-projects.md` | `ARCH-3` |
| `0004-zod-request-validation.md` | `ARCH-17` |
| `0005-pino-centralized-logging.md` | `ARCH-18` |
| `0006-isready-auth-bootstrap.md` | `ARCH-19` |
| `0007-ledger-derived-holdings.md` | `ARCH-15` |
| `0008-token-storage.md` | `SEC-1`, `SEC-3`, `SEC-4` |
| `0009-sell-account-row-locking.md` | `ARCH-20` |
| `0010-git-branch-strategy.md` | `ARCH-21` |

Writing these is deferred deliberately: the registry above plus §4.0 of the
specification already record each decision, its rationale and its trade-offs,
so creating ten files now would duplicate that content rather than add to it.
They become worthwhile when a decision is **revisited** — an ADR earns its keep
by preserving the reasoning of a choice someone later wants to change.

Two are the strongest candidates for being written early, because both carry
trade-offs a future reader will question: `0009` (why not advisory locks, and
why accept per-account serialization) and `0007` (why no stored holdings table
despite the scan cost).

---

## 9. Decisions still awaiting resolution

### Open architecture

Phase numbers refer to the four-phase roadmap in `../implementation-plan.md`.

| Pending | Decision | Needed by |
|---|---|---|
| `ARCH-4` | Migration runner | Phase 1 |
| `ARCH-6` | Test framework and integration strategy | Phase 1 |
| `ARCH-7` | Numeric precision and scale | Phase 1 |
| `ARCH-9` | Nginx in development | Phase 1 |
| `ARCH-11` | Identifier type | Phase 1 |
| `ARCH-8` | Trade date type | Phase 3 |
| `ARCH-16` | Constraint and index naming | Phase 1 |

### Schema-determining — decide before the migration exists

| Pending | Why it is structural | Needed by |
|---|---|---|
| `OQ-18` | Single `role` column or a join table | Phase 1 |
| `OQ-17` | Soft or hard delete | Phase 1 |
| `ARCH-7`, `ARCH-11` | Column types across every table | Phase 1 |
| **`OQ-1`** | Client as user or record — changes every ownership predicate | Phase 2 |
| `OQ-2` | One advisor per client, or many | Phase 2 |
| **`OQ-6`** | Cost basis — average cost and FIFO are different schemas | Phase 3 |
| `OQ-7` | Fractional shares — quantity column type | Phase 3 |

`SEC-3` and `SEC-4` have moved out of this list — both were closed by the
`SEC-1` approval. `SEC-4`'s lineage column is now a **requirement** for the
refresh-token table created in Phase 1, not an open question.

### Security

Still open: `SEC-2`, `SEC-5`, `SEC-6`, `SEC-7`, `SEC-8`, `SEC-9`, `SEC-10`,
`SEC-11`, `SEC-12`.

`SEC-5` (backend concurrent-refresh tolerance) is the notable one: the approved
`SEC-1` requires that concurrent refresh not cause storms, so this is no longer
an optional hardening step — it is the unresolved remainder of an approved
requirement, needed in Phase 1.

Full text, alternatives and resolution deadlines:
`../../specs/project-specification.md` §7.
