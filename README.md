# WealthDesk

A full-stack wealth management application supporting administrators, advisors
and clients — covering authentication, client management, investment accounts,
BUY/SELL transactions, holdings and portfolio valuation.

Built as a learning-oriented but production-minded project: the objective is to
practise joining an engineering team and building a new application from
scratch, including the requirements and architecture work that precedes code.

> **Status: Phase 0 — OPEN, on hold, awaiting owner review.** Closure has
> **not** been approved and Phase 1 planning has **not** begun. No application
> code exists. The specification is deliberately incomplete where decisions have
> not been made: open questions are recorded as open rather than filled in with
> plausible guesses, because resolving them properly is part of the exercise.

---

## Current state

| Area | State |
|---|---|
| Documentation | Reconciled with approved decisions; Phase 0 **not closed** |
| Git repository | Initialized, history preserved |
| `frontend/` | Empty — placeholder README only |
| `backend/` | Empty — placeholder README only |
| `infra/` | Empty — placeholder README only |
| Application code | **None** |

**Phase 0 remains open, on hold for owner review.** The stack, backend
architecture, logging, authentication model, SELL concurrency design and Git
strategy are approved, and the Phase 1 roadmap now includes Docker multi-stage
builds and image optimization. Phase 1 has not been planned or started.

The project runs as **four phases, executed strictly one at a time**. See the
[implementation plan](docs/architecture/implementation-plan.md).

---

## Technology stack

| Layer | Technology | Version |
|---|---|---|
| Frontend | Angular + TypeScript | `^22.3.0` |
| Backend runtime | Node.js 24 LTS | `>=24.15.0 <25` |
| Backend framework | Express.js — **JavaScript** | `^5.3.0` |
| Database | PostgreSQL | `17` |
| Database access | `pg`, raw parameterized SQL, **no ORM** | `^8.23.1` |
| Validation | Zod | `^4.6.7` |
| Logging | Pino + `pino-http` | `^10.4.0` / `^11.0.0` |
| Authentication | JWT access tokens + opaque refresh tokens | — |
| Reverse proxy | Nginx | — |
| Infrastructure | Docker + Docker Compose | — |

Versions are **approved and verified** against the npm registry (`ARCH-1`).
Monorepo with **independent npm projects** in `frontend/` and `backend/` — no
workspaces (`ARCH-3`).

**Out of scope:** real brokerage integration, actual financial transactions,
real market data. Prices are mock data.

---

## Repository layout

```text
wealth-desk-lab/
├── CLAUDE.md          Engineering contract — binding rules
├── README.md          This file
├── .env.example       Shared environment variables and ownership
├── jot_board.md       Developer scratchpad — untracked, ignored by agents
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
| [Database design](docs/architecture/database/database-design.md) | Schema rules; ledger-derived holdings and SELL concurrency |
| [Authentication and authorization](docs/architecture/security/authentication-and-authorization.md) | Token design, rotation, authorization layers |
| [Decision records](docs/architecture/decisions/README.md) | ADR process, approved-decision registry, pending decisions |

### Implementation

| Document | Purpose |
|---|---|
| [frontend/README.md](frontend/README.md) | Angular responsibilities, interceptor and `isReady` bootstrap |
| [backend/README.md](backend/README.md) | Layered structure, SQL ownership, logging, testing |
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

## Approved decisions

| ID | Decision |
|---|---|
| `ARCH-1` | Node 24 LTS (`>=24.15.0`), PostgreSQL 17, Express 5, Angular 22, `pg` 8 |
| `ARCH-2` | **JavaScript** backend; no NestJS; **no ORM** |
| `ARCH-3` | Monorepo, independent npm projects, **no workspaces** |
| `ARCH-15` | Holdings **derived from the transaction ledger**; no stored holdings table (conditions apply) |
| `ARCH-17` | **Zod** for request validation |
| `ARCH-18` | Centralized **Pino** logging with correlation IDs |
| `ARCH-19` | Angular **`isReady`** authentication bootstrap |
| `ARCH-20` | SELL locking — **parent investment account row lock**; advisory locks rejected |
| `ARCH-21` | Git strategy — **`dev` active branch**, `main` stable baseline |
| `SEC-1` | **Access token in Angular memory; refresh token in HttpOnly cookie** |
| `SEC-3` | Refresh tokens stored **hashed** server-side (closed by `SEC-1`) |
| `SEC-4` | **Token-family lineage**; reuse revokes the family (closed by `SEC-1`) |

## Decisions needed

### Immediate — environment, not a decision

The host has Angular CLI 17.3.17 on Node 22.19.0, which the Angular CLI itself
reports as unsupported. Angular 22 requires Node `^24.15.0`, so Node
24.0–24.14 is also rejected. Installed Node 22.19.0 also fails the `^22.22.3`
branch, so neither line is satisfied as installed. **Phase 1 begins by
upgrading the host** before any scaffolding (`R-14`).

### Next, in the order the phases reach them

| Phase | Needed |
|---|---|
| **1** | `ARCH-4`, `ARCH-6`, `ARCH-7`, `ARCH-9`, `ARCH-11`, `ARCH-16`, `SEC-2`, **`SEC-5`**, `SEC-6`, `SEC-7`, `SEC-8`, `SEC-10`, `SEC-12`, `OQ-4`, `OQ-5`, `OQ-17`, `OQ-18` |
| **2** | **`OQ-1`**, `OQ-2`, `OQ-3`, `OQ-10`, `OQ-11`, `OQ-13`, `OQ-14`, `OQ-20`, `OQ-21`, `OQ-22`, `SEC-9`, `SEC-11` |
| **3** | **`OQ-6`**, `OQ-7`, `OQ-8`, `OQ-9`, `OQ-15`, `OQ-19`, `ARCH-8` |

Phase 1 carries most of them because it owns authentication, the database
foundation and the container stack. They are resolved during Phase 1 planning,
not discovered mid-implementation.

### Worth deciding early despite a later deadline

| ID | Why |
|---|---|
| `SEC-1` | **Already presupposed by the approved `ARCH-19`** — the `isReady` gate exists because the access token is memory-only. Confirm it explicitly rather than inheriting it. |
| `SEC-5` | **Unresolved remainder of the approved `SEC-1`**, deferred to Phase 1 planning by owner decision. Concurrent refresh must not storm, but frontend single-flight cannot coordinate across browser tabs. Phase 1 planning must present both options with security, complexity and recovery implications for explicit approval. |
| `OQ-1` | Determines whether a client is a user or a record, and therefore every ownership predicate. |
| `OQ-6` | Average cost and FIFO are **different schemas**, not different code. |
| `OQ-18`, `OQ-17`, `ARCH-7`, `ARCH-11` | Column types and table shape for Phase 1. |

Full text, implications and alternatives:
[project specification](docs/specs/project-specification.md) §7.

---

## Development

Not yet runnable. There is nothing to install or start.

Local setup instructions will live in [infra/README.md](infra/README.md) once
Phase 1 delivers the container stack.

### Engineering rules

[`CLAUDE.md`](CLAUDE.md) is the binding engineering contract. The rules most
easily violated:

- **Parameterized SQL always.** No exceptions.
- **SQL only in `repositories/`.** Not controllers, not services, not utils.
- **`NUMERIC` stays a string** across the API. `pg` returns it as a string
  deliberately; `parseFloat` reintroduces the bug the type prevents.
- **Ownership in the `WHERE` clause**, not a post-fetch check.
- **A transaction gives atomicity, not mutual exclusion.** Contended
  read-then-write needs an explicit lock.
- **Transaction clients are passed explicitly.** A repository that grabs its
  own connection inside a transaction silently breaks the lock.
- **No `console.log()`.** Use the centralized Pino logger; never log
  credentials, tokens, cookies, or whole request/error objects.
- **No new dependency without stated reasoning and approval.**

`jot_board.md` at the root is the developer's personal scratchpad: untracked,
and ignored entirely by the engineering contract.

---

## License

Not yet specified.
