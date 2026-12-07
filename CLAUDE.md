# CLAUDE.md — WealthDesk Engineering Contract

Operating instructions for AI agents and human contributors working in this
repository. Read this before any task.

**Project phase:** Phase 0 — foundation and decisions. **OPEN: on hold,
awaiting owner review. Closure has NOT been approved.** Documentation and
repository only. No application code exists yet, and none may be added until
Phase 0 is formally closed by the owner. Phase 1 planning has **not** begun.

**Roadmap:** four phases, executed strictly one at a time. See
`docs/architecture/implementation-plan.md` and §4.8a below.

---

## 1. Collaboration protocol

| Role | Responsibility |
|---|---|
| Project owner (human) | Reviews and approves requirements and implementation decisions. Sole authority to resolve open questions. |
| Engineering architect | Proposes specifications and architecture. |
| Implementation engineer (AI) | Executes approved tasks only. |

For every implementation task, in this order:

1. State which files will be created or modified.
2. Explain the implementation approach.
3. Execute the task.
4. Run appropriate tests.
5. Report what changed.
6. Report test results.
7. Identify unresolved issues and technical debt.

**Never claim tests passed unless they were actually executed successfully.**
Report the command run and its real output. A test that was not run is reported
as "not run", never as passing.

---

## 2. Specification-driven development

The approved specification is the source of truth.

**Never assume an unspecified business requirement is approved.** When
ambiguity is found:

1. Identify the ambiguity.
2. Explain its technical implications.
3. Suggest reasonable alternatives.
4. Ask for clarification.

Do not silently make significant architectural or business decisions.

Every document separates three states, and they are never blended:

- **Confirmed** — approved by the project owner. Safe to build against.
- **Proposed** — a recommendation awaiting approval. Not yet buildable.
- **Unresolved** — an open question. Blocks any work that depends on it.

If a task requires an Unresolved item, stop and ask. Do not guess and proceed.

---

## 3. Technology stack

Owner-approved. Do not substitute, bump a major version, or add to this list
without an ADR.

| Layer | Technology | Pin |
|---|---|---|
| Frontend | Angular + TypeScript | `^22.3.0` |
| Backend runtime | Node.js 24 LTS | `>=24.15.0 <25` |
| Backend framework | Express.js — **JavaScript, not TypeScript** | `^5.3.0` |
| Database | PostgreSQL | `17` |
| DB access | `pg`, raw parameterized SQL | `^8.23.1` |
| Validation | Zod | `^4.6.7` |
| Logging | Pino + `pino-http` | `^10.4.0` / `^11.0.0` |
| Auth | JWT access tokens + opaque refresh tokens | — |
| Reverse proxy | Nginx | — |
| Infrastructure | Docker + Docker Compose | — |

### Binding stack rules

- **No ORM.** Raw parameterized SQL via `pg`. Not Prisma, Sequelize, TypeORM,
  Knex, or a query builder.
- **No NestJS** or any alternative backend framework. Express only.
- **Backend is JavaScript.** Do not add TypeScript to `backend/`.
- **No npm workspaces.** `frontend/` and `backend/` are independent npm
  projects with separate `package.json` files and separate lockfiles.
- **Angular 22 declares `node: ^22.22.3 || ^24.15.0 || >=26.0.0`.** On the 24
  line, 24.0–24.14 is rejected by that caret. Pin `>=24.15.0` in `engines`.
- **PostgreSQL administration runs inside the container.** The host `psql` is
  15.17 and cannot `pg_dump` a 17 server. Use `docker compose exec db psql`.
  The approved server version is 17 regardless of the host client.

Out of scope, explicitly: real brokerage integration, actual financial
transactions, real market data.

**Do not introduce additional frameworks, ORMs, or infrastructure components
without explaining the reason and obtaining approval.** This includes test
frameworks and any further library.

---

## 3a. Approved architecture decisions

Confirmed — build against these. Full text:
`docs/specs/project-specification.md` §4.0.

| ID | Decision |
|---|---|
| `ARCH-1` | Versions above |
| `ARCH-2` | JavaScript backend; no NestJS; no ORM |
| `ARCH-3` | Monorepo, independent npm projects, no workspaces |
| `ARCH-15` | Holdings derived from the transaction ledger; no stored holdings table (conditions apply) |
| `ARCH-17` | Zod for request validation |
| `ARCH-18` | Centralized Pino logging with correlation IDs |
| `ARCH-19` | Angular `isReady` authentication bootstrap |
| `ARCH-20` | **SELL locking — parent investment account row lock.** Advisory locks rejected |
| `ARCH-21` | **Git strategy — `dev` active, `main` stable baseline.** See §7 |
| `SEC-1` | **Access token in Angular memory; refresh token in HttpOnly cookie** |
| `SEC-3` | Refresh tokens stored **hashed** server-side (closed by `SEC-1`) |
| `SEC-4` | **Token-family lineage**; reuse revokes the family (closed by `SEC-1`) |

### Token handling — binding (`SEC-1`, `SEC-3`, `SEC-4`)

- Access token in Angular **memory only**. Never `localStorage`,
  `sessionStorage`, or a script-readable cookie.
- Refresh token delivered via **HttpOnly** cookie; `Secure` in production;
  CSRF defense and Origin validation per the security specification.
- Refresh tokens stored **hashed** server-side, never in plaintext.
- **Rotation** on every use; the presented token is invalidated.
- **Family lineage** column on the refresh-token table from the moment it is
  created — reuse of a rotated token revokes the whole family. Adding the
  column later means migrating live sessions.
- Bootstrap lifecycle per `ARCH-19`: distinct pending / authenticated /
  unauthenticated states; protected routes wait for initialization.

### SELL concurrency — binding (`ARCH-20`)

```text
BEGIN -> lock parent account row -> derive from ledger -> validate
      -> INSERT -> COMMIT   (ROLLBACK on failure)
```

- Same explicit `pg` client for every step, one transaction.
- Lock **before** the ledger read. Never after.
- **No advisory locks.** A hashed key can collide or diverge between call
  sites and still succeed, silently disabling mutual exclusion.
- Account-level locking serializes all transactions in that account, including
  different securities. Accepted MVP trade-off (`R-16`).
- Requires a genuine parallel integration test (`AC-40.1`).

**`SEC-5` (backend concurrent-refresh tolerance) remains open** and is needed
in Phase 1. Frontend single-flight cannot coordinate across browser tabs, so
the backend mechanism is still undecided.

---

## 4. Binding engineering rules

These are not style preferences. A change that violates one is rejected in
review regardless of whether it works.

### 4.1 Money and quantities

- **Never** use floating-point types for monetary values — not PostgreSQL
  `REAL` / `DOUBLE PRECISION`, not JavaScript `number` arithmetic.
- Monetary columns: `NUMERIC`. Quantity columns: `NUMERIC`. Exact precision and
  scale are pending `ARCH-7`.
- `pg` returns `NUMERIC` as a **JavaScript string**, deliberately — a float
  cannot represent every decimal value exactly. Do **not** `parseFloat` it.
  That reintroduces the bug the type was chosen to prevent.
- Monetary arithmetic happens in SQL, or in an approved decimal library.
  Never in JavaScript floats.

### 4.1a Backend layering — layered MVC

Approved structure. Full detail:
`docs/architecture/system-architecture.md` §4.

```text
Routes -> Middleware -> Controllers -> Services -> Repositories -> PostgreSQL
```

| Layer | Owns | Must not |
|---|---|---|
| `routes/` | Endpoint definitions, middleware wiring | Logic, SQL |
| `controllers/` | HTTP concerns; call a service, shape the response | SQL, substantial business rules |
| `services/` | Business rules, workflows, **transaction boundaries** | SQL, any `req`/`res` dependency |
| `repositories/` | **All SQL**, parameterized, resource-scoped | Business rules, Express |
| `models/` | Domain shapes and mappers — **no fake ORM entities** | Validation schemas |
| `validators/` | Zod schemas for body, params, query | Rules needing database state |
| `middlewares/` | Auth, authorization, validation, request context, error handling | Feature business logic |
| `utils/` | Cross-cutting helpers | Feature business logic |
| `config/` | Env, pool, logger, startup validation | Feature code |
| `constants/` | Roles, statuses, error codes | Magic strings elsewhere |

Rules:

- `app.js` configures Express and **never** calls `listen()`; `server.js`
  starts the listener. Tests import the app without binding a port.
- Repositories accept an explicitly passed database client so a service can
  scope them to one transaction. **A repository must never reach for the pool
  itself when running inside a transaction** — it would obtain a different
  connection, silently breaking any lock the transaction holds.
- No circular dependencies.
- These boundaries are not a mandate for interfaces or DI containers. Import
  directly; `CON-9` still applies.

### 4.2 SQL and data access

- **All** SQL uses parameterized queries (`$1`, `$2`). String concatenation or
  template interpolation of values into SQL is forbidden without exception.
- **Only `repositories/` contains SQL.** Not controllers, not services, not
  utils. This is mechanically checkable — SQL found elsewhere is a defect.
- No ORM and no query builder.
- Schema changes happen only through migration files. Never by hand against a
  running database.
- Use database constraints (`NOT NULL`, `CHECK`, `UNIQUE`, `FOREIGN KEY`) for
  data integrity. The database is the last line of defense, not the first.
- Operations requiring atomicity run in an explicit transaction.
- A transaction gives atomicity, **not** mutual exclusion. Read-then-write on a
  contended row needs explicit locking (`SELECT ... FOR UPDATE`) or a database
  constraint. See risk `R-5`.

### 4.3 Authorization

- Authorization is enforced on the **backend**. Frontend guards are UX, never
  security.
- Enforce both role permissions and resource-level access.
- Resource ownership is enforced **in the SQL `WHERE` clause**, inside the
  repository — not only in middleware. A forgotten middleware check fails open;
  a `WHERE advisor_id = $1` cannot return another advisor row at all. Prefer
  making the wrong result unrepresentable over remembering to check for it.

### 4.3a Transactions and concurrency

- Services define transaction boundaries; repositories execute inside them via
  an explicitly passed client.
- **A transaction gives atomicity, not mutual exclusion.** Two concurrent
  transactions can both read the same value under READ COMMITTED, both
  validate, and both commit. Read-then-write on contended state needs an
  explicit lock.
- Holdings are **derived from the transaction ledger** (`ARCH-15`). Never
  introduce a stored holdings table.
- A `CHECK` constraint **cannot** enforce the no-oversell rule: it is row-level
  and cannot aggregate across rows. A trigger does not help either — it runs in
  the same snapshot and reproduces the race. See
  `docs/architecture/database/database-design.md` §3.2.3.
- SELL flow: `BEGIN` → acquire lock → derive position → validate → insert →
  `COMMIT`. The lock is acquired **before** the read, not after.
- Concurrency correctness is unproven until integration tests with genuinely
  simultaneous requests pass (`AC-40.1`). A sequential test does not verify it.

### 4.4 Input and errors

- Validate all external input at the trust boundary with **Zod**, in
  `validators/`. Never trust a client-supplied role, ID, or ownership claim.
- API error responses follow one consistent documented shape. See
  `docs/architecture/api/api-contracts.md`.
- Error responses never leak stack traces, SQL text, or internal paths.
- Distinguish 400 `VALIDATION_FAILED` (malformed shape) from 422
  `BUSINESS_RULE_VIOLATION` (well-formed, rejected on state).

### 4.4a Logging

Centralized Pino. Full design:
`docs/architecture/system-architecture.md` §8.

- **No `console.log()` in application code.** Use the centralized logger. The
  only exception is a startup failure that prevents logger initialization.
- Every request carries a correlation ID, generated or validated from an
  inbound header, attached to a child logger, and returned in a response
  header.
- **Never log** passwords, access tokens, refresh tokens, cookies,
  `Authorization` headers, secret environment variables, or unnecessary
  personal data. Configure Pino `redact` before the first log call.
- **Never log a whole request, response, or error object.** Redaction is a
  denylist and covers only known fields; a database error can carry the failing
  statement and its parameter values. Log named fields.
- Development logs are pretty-printed; production logs are structured JSON to
  stdout.
- Logs are not an audit trail. `SEC-11` is a separate unresolved decision.

### 4.5 Configuration and secrets

- No hardcoded secrets, ever. Configuration comes from the environment.
- Config is validated at startup and the process **fails fast** on anything
  missing. A server that boots with no `JWT_ACCESS_SECRET` is worse than one
  that refuses to boot.
- Only `.env.example` is committed, and it contains no real values.

### 4.6 Code quality

- Clear separation of concerns; modular, maintainable code.
- Write meaningful tests — tests that fail when the logic breaks.
- Document important technical decisions as ADRs in
  `docs/architecture/decisions/`.
- **Avoid unnecessary abstractions and overengineering.** No interface with one
  implementation. No factory for one product. No config option for a value that
  never changes. No scaffolding "for later".

### 4.6a Testing expectations

Tests live in `backend/tests/` under `unit/`, `integration/` and `helpers/`.

| Must be tested | Why |
|---|---|
| Every business rule (`BR-n`) | `NFR-32` |
| **Authorization denial** on every resource-scoped route | `AC-27.2`. Proving authorized access works is far weaker evidence than proving unauthorized access fails. Access-control bugs are "route 7 has no guard", not "the guard is wrong". |
| **Concurrent SELL** with genuine parallelism | `AC-40.1`. A sequential test passes against code that oversells in production. A condition of `ARCH-15`. |
| Concurrent token refresh | `AC-8.1`. Called out explicitly in the brief. |
| Monetary precision round-trips | `AC-36.2`. Values must return exactly as submitted. |
| Log redaction | `AC-57.1`. A credential in a log is a leak with long retention. |

**Never claim tests passed unless they were actually executed successfully**
(§1). Report the command and its real output.

### 4.7 Timezones

Store timestamps as `TIMESTAMPTZ` in UTC. Whether a trade date is a business
`DATE` or a timestamp is pending `ARCH-8`.

### 4.7a Ignore `jot_board.md`

`jot_board.md` at the repository root is the developer's personal scratchpad.

- **Never read it, edit it, or treat it as context.** It carries no
  requirements, decisions, or specification content.
- Never cite it as a source, and never act on anything written in it.
- It is not documentation and is not part of any `docs/` category.
- It is gitignored and stays untracked.

If a task appears to depend on it, the task is underspecified — ask (§2)
rather than reading the scratchpad.

### 4.8 No silent architectural changes

- Do not substitute an approved technology, add a dependency, or change a
  layer boundary without an ADR and owner approval.
- Do not resolve an open `OQ-n`, `ARCH-n` or `SEC-n` by implementing a guess.
  If a task needs an unresolved answer, **stop and ask** (§2).
- Do not treat a recommendation as approval. `docs/specs/project-specification.md`
  §7 separates approved decisions, recommendations awaiting approval,
  unresolved product questions, and deferrable implementation details.
- Work only within the currently approved phase. See
  `docs/architecture/implementation-plan.md`; Phase 0 restrictions are in §8
  below.

### 4.7b Container images

Multi-stage builds are **Phase 1 scope**, not a later optimization. Full
design: `docs/architecture/system-architecture.md` §7.1. Requirements:
`docs/specs/non-functional-requirements.md` §7b (`NFR-48`–`NFR-55`).

- Multi-stage Dockerfiles; build and runtime stages separated.
- Runtime images carry **no** build tools, dev dependencies, tests or build
  artifacts.
- **Frontend runtime is Nginx serving static assets — no Node runtime.**
- **Backend runtime is Node 24 with production dependencies only.** Do not
  `COPY --from=build node_modules` — native bindings built in one stage may not
  load in another.
- `.dockerignore` for each build context; copy only what the image needs.
- Run as a **non-root** user where practical.
- **Never** place a secret in an image layer or a build argument. Layers are
  immutable and build args are visible in image history; secrets arrive at
  runtime only.
- Pin base image tags; install from the committed lockfile.
- Evaluate security, compatibility and size **together**. Size is the least
  important.

Verification in Phase 1: build both images, inspect sizes and layers, confirm
runtime images work without build-stage dependencies, verify startup and health
checks, document the choices. No extra image-analysis tooling unless it earns
the complexity (`CON-9`).

### 4.8a Sequential phase execution — mandatory

`docs/architecture/implementation-plan.md` defines **four** phases. Defining
the roadmap does **not** authorize planning or implementing all of them.

```text
Plan -> Review -> Approve -> Implement -> Test -> Review -> Close -> Next Phase
```

- **One phase at a time.** Complete the full lifecycle before starting the
  next.
- A detailed plan for the active phase goes in
  `docs/architecture/plans/phase-N-implementation-plan.md`, created only when
  that phase becomes active. **Do not write plans for future phases.**
- **No implementation before explicit owner approval of the plan.**
- **No phase closure before explicit owner approval.**
- Never pull future-phase functionality into the current phase.
- Never plan, implement, or close multiple phases together.
- Do not mark work complete because the application appears to work manually —
  the acceptance criteria decide.
- If a required planning skill is unavailable, say so and propose an
  alternative. **Never claim to have used a skill that was not available.**

---

## 5. Documentation ownership

Each category has one source of truth. Do not duplicate content across
categories — cross-reference by stable ID instead.

| Directory | Owns | Contains |
|---|---|---|
| `docs/product/` | **What and why** | Vision, problem, target users, roles, journeys, business workflows, scope |
| `docs/specs/` | **What the system must satisfy** | Project spec, functional requirements, NFRs, business rules, constraints, acceptance criteria |
| `docs/architecture/` | **How it is designed** | System architecture, API contracts, database design, auth architecture, infrastructure, implementation plan, ADRs |

`docs/product/` avoids low-level implementation detail.
`docs/architecture/` explains reasoning and trade-offs, not just conclusions.

Implementation ownership: `frontend/`, `backend/`, `infra/`.

**All** Docker Compose, Dockerfile, Nginx, and database container configuration
lives under `infra/`. Never in the repository root.

### Stable reference IDs

Cross-references use IDs, not heading text, so they survive rewording:

| Prefix | Meaning | Lives in |
|---|---|---|
| `PR-n` | Product requirement | `docs/product/requirements.md` |
| `FR-n` | Functional requirement | `docs/specs/functional-specification.md` |
| `BR-n` | Business rule | `docs/specs/functional-specification.md` |
| `NFR-n` | Non-functional requirement | `docs/specs/non-functional-requirements.md` |
| `AC-n.m` | Acceptance criterion | `docs/specs/acceptance-criteria.md` |
| `OQ-n` | Open product question | `docs/specs/project-specification.md` |
| `ARCH-n` | Open architecture decision | `docs/specs/project-specification.md` |
| `SEC-n` | Open security decision | `docs/specs/project-specification.md` |
| `R-n` | Technical risk | `docs/specs/project-specification.md` |
| `ADR-nnn` | Architecture Decision Record | `docs/architecture/decisions/` |

Traceability chain: `PR-n` → `FR-n` → `AC-n.m`, with architecture documents
explaining how each is satisfied.

---

## 6. Repository layout

```text
wealth-desk-lab/
├── CLAUDE.md, README.md, .gitignore, .gitattributes, .editorconfig,
│   .env.example
├── frontend/   Angular application (empty in Phase 0)
├── backend/    Express API (empty in Phase 0)
├── infra/      Docker, Nginx, database config (empty in Phase 0)
└── docs/       product/ · specs/ · architecture/
```

Do not add top-level directories without approval.

`jot_board.md` may be present at the root. It is the developer's personal
scratchpad — untracked, and **ignored entirely** by this contract. See §4.7a.

---

## 7. Git workflow — `ARCH-21` approved

| Branch | Role |
|---|---|
| **`dev`** | **Active development and integration branch.** Work happens here. |
| `main` | Stable baseline. Preserved; not the working branch. |

### Binding rules

- **Never** rewrite, reset, amend, or force-push existing history. This
  includes `git reset --hard` on a branch with commits, `git rebase` of pushed
  commits, `git commit --amend`, and `push --force` in any form.
- **Inspect the actual repository state before making changes.** Never assume a
  previous report still describes it — branch, working tree and commits may
  have changed between tasks.
- **Never overwrite uncommitted changes.** Check `git status` first; if the
  working tree holds work you did not create, stop and ask.
- **Merges, branch deletion, and other potentially disruptive operations
  require explicit owner approval.** Do not merge `dev` into `main` on your own
  initiative.
- **Do not commit automatically.** Commit only when asked. Do not push.
- Feature branches, when used: `feat/<scope>`, `fix/<scope>`, `docs/<scope>`,
  `chore/<scope>` — branched from `dev`.
- Conventional Commits: `type(scope): subject`, imperative mood.
- One logical change per commit. Commit messages explain **why**.
- Never commit secrets, `node_modules/`, or build output.

### Reporting

When a task touches the repository, report: current branch, working-tree
status, recent commits, local and remote branches, and any divergence between
`main` and `dev`.

---

## 8. Phase 0 restrictions — currently in force

Until Phase 0 is reviewed and approved, **do not**:

- Create application source code.
- Generate `package.json` files.
- Install dependencies.
- Create Dockerfiles.
- Create Docker Compose configuration.
- Create Nginx configuration.
- Create SQL migrations or database tables.
- Implement any API or authentication functionality.

Phase 0 is documentation and Git initialization only.
