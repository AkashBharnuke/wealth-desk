# Architecture Decision Records — WealthDesk

**Owner:** `docs/architecture/`. Records of significant technical decisions,
with the reasoning and trade-offs behind them.

**Current state: no ADRs exist.** Nothing has been approved yet. Every
architectural and security question is still open in
`../../specs/project-specification.md`.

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

## 6. Decisions awaiting an ADR

Each resolution below should be recorded here **before** the code that depends
on it is written.

### Blocking Phase 1

| Pending | Decision |
|---|---|
| `ARCH-1` | Component versions — PostgreSQL 15 or 17, Node 22 or 24 |
| `ARCH-2` | Backend language — TypeScript or JavaScript |
| `ARCH-3` | Repository install model — workspaces or independent |
| `ARCH-9` | Nginx in development |

### Schema-determining — decide before the migration exists

| Pending | Why it is structural |
|---|---|
| `OQ-1` | Client as user or record — changes every ownership predicate |
| `OQ-6` | Cost basis — average cost and FIFO are different schemas |
| `OQ-12` | Holdings derived or stored |
| `SEC-3` | Token storage format |
| `SEC-4` | Reuse response — family revocation requires a lineage column |
| `ARCH-7` | Numeric precision and scale |
| `ARCH-11` | Identifier type |
| `ARCH-15` | Derived holdings alongside a constrained position row |

### Security

`SEC-1`, `SEC-2`, `SEC-5`, `SEC-6`, `SEC-9`, `SEC-10` — each shapes code that
is expensive to restructure afterward.

Full text and alternatives: `../../specs/project-specification.md`.
