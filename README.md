# WealthDesk

A full-stack wealth management application supporting administrators, advisors
and clients — covering authentication, client management, investment accounts,
BUY/SELL transactions, holdings and portfolio valuation.

Built as a learning-oriented but production-minded project: the objective is to
practise joining an engineering team and building a new application from
scratch, including the requirements and architecture work that precedes code.

> **Status: Phase 0 — documentation and repository initialization.**
> No application code exists yet. The specification is deliberately incomplete:
> open questions are recorded as open rather than filled in with plausible
> guesses, because resolving them properly is part of the exercise.

---

## Current state

| Area | State |
|---|---|
| Documentation | Complete for Phase 0 |
| Git repository | Initialized, initial commit made |
| `frontend/` | Empty — placeholder README only |
| `backend/` | Empty — placeholder README only |
| `infra/` | Empty — placeholder README only |
| Application code | **None** |

Phase 1 is blocked on three decisions — see [Decisions needed](#decisions-needed).

---

## Technology stack

| Layer | Technology |
|---|---|
| Frontend | Angular + TypeScript |
| Backend | Node.js + Express |
| Database | PostgreSQL |
| Database access | `pg` (node-postgres), direct SQL |
| Authentication | JWT access tokens + opaque refresh tokens |
| Reverse proxy | Nginx |
| Infrastructure | Docker + Docker Compose |

Versions are not yet pinned (`ARCH-1`).

**Out of scope:** real brokerage integration, actual financial transactions,
real market data. Prices are mock data.

---

## Repository layout

```text
wealth-desk-lab/
├── CLAUDE.md          Engineering contract — binding rules
├── README.md          This file
├── .env.example       Shared environment variables and ownership
│
├── frontend/          Angular application
├── backend/           Express API
├── infra/             Docker, Nginx, database configuration
│
└── docs/
    ├── product/       What and why
    ├── specs/         What the system must satisfy
    └── architecture/  How it is designed
```

### Documentation ownership

Each category is a single source of truth. Content is not duplicated across
them; documents cross-reference by stable ID instead.

| Directory | Owns |
|---|---|
| `docs/product/` | Vision, problem, users, roles, journeys, scope |
| `docs/specs/` | Requirements, business rules, constraints, acceptance criteria |
| `docs/architecture/` | System design, API, database, security, infrastructure, plan, ADRs |

---

## Documentation index

### Product — what and why

| Document | Purpose |
|---|---|
| [Product overview](docs/product/product-overview.md) | Purpose, problem, users, scope |
| [Requirements](docs/product/requirements.md) | Numbered product requirements (`PR-n`) |
| [Roles and journeys](docs/product/user-roles-and-journeys.md) | Roles, permission matrix, user journeys |

### Specifications — what must be satisfied

| Document | Purpose |
|---|---|
| [Project specification](docs/specs/project-specification.md) | **Open questions, decisions and risks — the source of truth for all of them** |
| [Functional specification](docs/specs/functional-specification.md) | Functional requirements (`FR-n`), business rules (`BR-n`) |
| [Non-functional requirements](docs/specs/non-functional-requirements.md) | Quality attributes (`NFR-n`) |
| [Acceptance criteria](docs/specs/acceptance-criteria.md) | Verification conditions (`AC-n.m`) |

### Architecture — how it is designed

| Document | Purpose |
|---|---|
| [System architecture](docs/architecture/system-architecture.md) | Components, responsibilities, structure, trade-offs |
| [Implementation plan](docs/architecture/implementation-plan.md) | Phases and their blockers |
| [API contracts](docs/architecture/api/api-contracts.md) | Endpoints, error contract, money representation |
| [Database design](docs/architecture/database/database-design.md) | Schema rules and blocked decisions |
| [Authentication and authorization](docs/architecture/security/authentication-and-authorization.md) | Token design, rotation, authorization layers |
| [Decision records](docs/architecture/decisions/README.md) | ADR process and pending decisions |

### Implementation

| Document | Purpose |
|---|---|
| [frontend/README.md](frontend/README.md) | Angular responsibilities and the two hard parts |
| [backend/README.md](backend/README.md) | API structure and non-negotiable rules |
| [infra/README.md](infra/README.md) | Infrastructure ownership and constraints |

---

## How to read this specification

Every document separates three states, and never blends them:

| Status | Meaning |
|---|---|
| **Confirmed** | Approved. Safe to build against. |
| **Proposed** | A recommendation awaiting approval. Not yet buildable. |
| **Unresolved** | An open question. Blocks dependent work. |

Cross-references use stable IDs so they survive rewording:

`PR-n` product requirement · `FR-n` functional · `BR-n` business rule ·
`NFR-n` non-functional · `AC-n.m` acceptance criterion · `OQ-n` open product
question · `ARCH-n` architecture decision · `SEC-n` security decision ·
`R-n` risk · `CON-n` constraint · `ADR-nnn` decision record

Traceability runs `PR-n` → `FR-n` → `AC-n.m`, with architecture documents
explaining how each is satisfied.

---

## Decisions needed

Phase 1 cannot start until these three are answered:

| ID | Question |
|---|---|
| `ARCH-1` | PostgreSQL 15 (matches the host `psql` 15.17) or 17 (current)? Node 22 (installed) or 24 LTS? |
| `ARCH-2` | TypeScript or JavaScript backend? The brief names TypeScript only for the frontend. |
| `ARCH-3` | npm workspaces monorepo, or independent `backend/`/`frontend/` installs? |

Strongly recommended before Phase 2 and Phase 3, because each determines a
**schema** rather than a function:

| ID | Question |
|---|---|
| `OQ-1` | Is a client a user, or a record about a person? Changes every ownership check. |
| `OQ-6` | Cost basis method — average cost, FIFO or LIFO? Different schemas, not different code. |
| `SEC-1` | Where does the refresh token live? Shapes the entire frontend auth layer. |
| `SEC-4` | Does refresh-token reuse revoke one token or the whole family? Family revocation needs a lineage column. |

Full text, implications and alternatives:
[project specification](docs/specs/project-specification.md).

---

## Development

Not yet runnable. There is nothing to install or start.

Local setup instructions will live in [infra/README.md](infra/README.md) once
Phase 1 delivers the container stack.

### Engineering rules

[`CLAUDE.md`](CLAUDE.md) is the binding engineering contract. The rules most
easily violated:

- **Parameterized SQL always.** No exceptions.
- **`NUMERIC` stays a string** across the API. `pg` returns it as a string
  deliberately; `parseFloat` reintroduces the bug the type prevents.
- **Ownership in the `WHERE` clause**, not a post-fetch check.
- **A transaction gives atomicity, not mutual exclusion.** Contended
  read-then-write needs locking or a constraint.
- **No new dependency without stated reasoning and approval.**

---

## License

Not yet specified.
