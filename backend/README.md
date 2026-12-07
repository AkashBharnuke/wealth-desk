# backend/ — API

Node.js + Express REST API for WealthDesk, with raw parameterized SQL against
PostgreSQL via `pg`.

**Current state: empty.** Phase 0 is documentation only. No source, no
`package.json`, no dependencies, no migrations, no directories beyond this file
(`CLAUDE.md` §8).

Nothing here is runnable yet. The commands in §9 are the **intended** commands
and do not work until Phase 1 creates the project.

---

## 1. Technology stack (approved)

| Concern | Technology | Pin |
|---|---|---|
| Runtime | Node.js 24 LTS | `>=24.15.0 <25` |
| Framework | Express.js | `^5.3.0` |
| Language | **JavaScript** — not TypeScript | — |
| Database | PostgreSQL | `17` |
| Database access | `pg`, raw parameterized SQL | `^8.23.1` |
| Validation | Zod | `^4.6.7` |
| Logging | Pino + `pino-http` | `^10.4.0` / `^11.0.0` |

Binding constraints:

- **No ORM** and no query builder. Not Prisma, Sequelize, TypeORM, Knex.
- **No NestJS** or any alternative framework.
- **No TypeScript** in this project.
- **Independent npm project.** No workspaces; `backend/package.json` and
  `backend/package-lock.json` are its own.
- Pin `engines` to `>=24.15.0`. The frontend's Angular 22 requires it, and
  keeping both projects on one runtime version avoids a second toolchain.

Rationale and verified compatibility: `../docs/specs/project-specification.md`
§4.0.

---

## 2. Responsibilities

Per `../docs/architecture/system-architecture.md` §3, this service is the
**sole** enforcement point for:

| Concern | Why it cannot live in the frontend |
|---|---|
| Authorization (`CON-4`, `FR-53`) | Anything the browser enforces, an attacker skips with `curl` |
| Input validation (`FR-50`) | Client-side validation is a UX convenience, not a boundary |
| Business rules (`BR-*`) | The only place rules can be guaranteed to apply |
| Monetary arithmetic (`BR-22`) | Browser JavaScript has only IEEE-754 doubles — `R-3` |
| Data integrity (`CON-5`) | Application checks plus database constraints |

A further consequence of the JavaScript decision (`ARCH-2`): there is **no
compile-time contract** between this API and the Angular client (`R-15`). The
contract is held by `../docs/architecture/api/api-contracts.md`, Zod schemas at
the boundary, and integration tests. A response-shape change that is not
reflected in all three breaks the client silently.

---

## 3. Intended folder structure

Target architecture. **Not created in Phase 0.**

```text
backend/
├── src/
│   ├── config/
│   │   ├── env.js                         env parsing + validation, fail fast
│   │   ├── database.js                    pg Pool configuration
│   │   └── logger.js                      Pino initialization + redaction
│   │
│   ├── routes/
│   │   ├── index.js                       router assembly
│   │   ├── auth.routes.js
│   │   ├── users.routes.js
│   │   ├── clients.routes.js
│   │   └── ...
│   │
│   ├── controllers/
│   │   ├── auth.controller.js
│   │   └── ...
│   │
│   ├── services/
│   │   ├── auth.service.js
│   │   └── ...
│   │
│   ├── repositories/                      ALL SQL lives here
│   │   ├── auth.repository.js
│   │   └── ...
│   │
│   ├── models/                            domain shapes + mappers, no ORM
│   │   ├── auth/
│   │   ├── users/
│   │   └── clients/
│   │
│   ├── middlewares/
│   │   ├── authenticate.middleware.js
│   │   ├── authorize.middleware.js
│   │   ├── validate.middleware.js
│   │   ├── request-context.middleware.js
│   │   └── error-handler.middleware.js
│   │
│   ├── validators/                        Zod schemas
│   │   ├── auth.validator.js
│   │   └── ...
│   │
│   ├── utils/
│   │   ├── errors.js
│   │   ├── responses.js
│   │   └── ...
│   │
│   ├── constants/                         roles, statuses, error codes
│   │
│   ├── app.js                             Express assembly, no listen()
│   └── server.js                          HTTP listener only
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── helpers/
│
└── README.md
```

Migration file location follows `ARCH-4` (open).

---

## 4. Layer responsibilities

Layered MVC-style, adapted for REST. Full rationale, including why this was
chosen over feature slices: `../docs/architecture/system-architecture.md` §4.

| Layer | Owns | Must not |
|---|---|---|
| `routes/` | Endpoint definitions; wiring to controllers and middleware | Business logic, SQL |
| `controllers/` | HTTP request/response concerns; read validated input, call a service, shape the response | Database queries, substantial business rules |
| `services/` | Application workflows, business rules, repository coordination, **transaction boundaries** | SQL; any dependency on `req`/`res` |
| `repositories/` | **All PostgreSQL queries**, parameterized; resource-scoped `WHERE` conditions; accept an explicit client | Business rules; Express |
| `models/` | Domain representations and mapping functions | Fake ORM entities; duplicated validation schemas |
| `validators/` | Zod schemas for body, params and query | Rules requiring database state |
| `middlewares/` | Authentication, authorization, validation integration, request context, centralized error handling | Feature-specific business logic |
| `utils/` | Reusable cross-cutting helpers | Feature business logic — not a dumping ground |
| `config/` | Environment, pool and logger configuration; startup validation | Feature code |
| `constants/` | Role names, status values, error codes | Magic strings scattered elsewhere |

### `models/` without an ORM

There is no ORM, so this layer must not imitate one. No active-record classes,
no `save()` methods, no lazy-loading proxies.

Its job is to keep three shapes distinct, because conflating them is a common
source of bugs:

| Shape | What it is | Example difference |
|---|---|---|
| **Database record** | A row as `pg` returns it | `snake_case`; `NUMERIC` arrives as a **string** (`R-4`) |
| **Domain model** | What business logic reasons about | Derived fields; no transport concerns |
| **API payload** | What crosses the HTTP boundary | Internal fields removed — never leak a password hash |

The API payload mapper is the highest-value piece: it is the single place that
decides what is never serialized, which is far easier to review than hoping no
handler spreads a full database record into a response.

---

## 5. Dependency boundaries

```text
Routes
  ↓
Middleware
  ↓
Controllers
  ↓
Services
  ↓
Repositories
  ↓
PostgreSQL
```

| Rule | Reason |
|---|---|
| Controllers may depend on services | Normal direction |
| Services may depend on repositories | Normal direction |
| Routes may reference controllers and middleware | Wiring only |
| Repositories must not depend on controllers or Express | Keeps data access testable without HTTP |
| Services must not depend on `req`/`res` | A service must be callable from a test or a script, not only a route |
| Utils must not import feature business logic | Otherwise `utils/` becomes a second service layer with no boundaries |
| SQL must not appear in controllers or services | §6 |
| Transaction clients are passed explicitly | §7 |
| No circular dependencies | — |

**These are boundaries, not a mandate for abstractions.** No interface with one
implementation, no DI container, no repository base class. Modules import what
they need directly (`CON-9`).

---

## 6. SQL ownership

**Only `repositories/` contains SQL.** Not controllers, not services, not
utils, not models.

Two reasons this is a hard rule:

1. **Authorization lives in `WHERE` clauses.** Resource ownership is enforced
   as part of the query, not as a post-fetch check
   (`../docs/architecture/system-architecture.md` §5). That only works if every
   query is in one reviewable place.
2. **It is mechanically checkable.** `grep -rn "SELECT\|INSERT\|UPDATE\|DELETE"
   src/ --exclude-dir=repositories` returning a hit is a defect. A convention
   like "SQL belongs in the repository file of each module" relies on memory
   instead.

Also binding:

- **All** SQL is parameterized (`$1`, `$2`). String concatenation or template
  interpolation of values into SQL is forbidden without exception (`CON-3`).
- **`NUMERIC` stays a string.** `pg` returns it as a JavaScript string
  deliberately, because a double cannot represent every decimal exactly. Do
  **not** `parseFloat` it — that reintroduces the bug `NUMERIC` prevents
  (`R-4`). Monetary arithmetic happens in SQL.

---

## 7. Transactions and concurrency

Services define transaction boundaries; repositories execute within them.

The mechanism is an **explicitly passed client**: a repository function takes a
database client as a parameter rather than reaching for the pool. A service
opening a transaction acquires one client, passes it to every repository call,
then commits or rolls back.

**Why this is a rule rather than a style preference.** If a repository grabs
its own connection from the pool while running inside a transaction, it gets a
*different* connection. A `SELECT ... FOR UPDATE` lock would then be held on
one connection while the `INSERT` happens on another — the lock protects
nothing. The transaction still commits, every single-threaded test still passes,
and the system oversells in production.

Binding concurrency rules:

- **A transaction gives atomicity, not mutual exclusion.** Under READ
  COMMITTED, two transactions can both read the same position, both validate,
  and both commit (`R-5`).
- Holdings are **derived from the transaction ledger** (`ARCH-15`). Never
  introduce a stored holdings table.
- A `CHECK` constraint cannot enforce the no-oversell rule — it is row-level
  and cannot aggregate across rows. A trigger does not help either; it runs in
  the same snapshot and reproduces the race. Full explanation:
  `../docs/architecture/database/database-design.md` §3.2.3.
- SELL flow (`ARCH-20`, approved): `BEGIN` → **lock the parent investment
  account row** (`SELECT ... FOR UPDATE`) → derive position from the ledger →
  validate → insert → `COMMIT`; `ROLLBACK` on failure. The lock comes
  **before** the read.
- **Advisory locks are rejected.** A hashed key can collide or diverge between
  call sites and still succeed, silently disabling mutual exclusion.
- Account-level locking serializes every transaction in that account,
  **including different securities** — an accepted MVP trade-off (`R-16`).
- **`SEC-5` (backend concurrent-refresh tolerance) is still open** and is
  needed in Phase 1.

---

## 8. Logging conventions

Centralized Pino. Full design:
`../docs/architecture/system-architecture.md` §8.

- The logger is initialized once in `config/logger.js` and imported where
  needed.
- **No `console.log()` in application code.** Scattered console calls are
  unstructured, unredacted, unleveled and uncorrelated — they bypass every
  guarantee here. The only exception is a startup failure that prevents logger
  initialization.
- Every request carries a correlation ID: generated, or validated from an
  inbound header, attached to a child logger, and returned in a response header
  (`FR-56`, `FR-58`).
- **Never log** passwords, access tokens, refresh tokens, cookies,
  `Authorization` headers, secret environment variables, or unnecessary
  personal data (`FR-57`). Configure Pino `redact` **before the first log
  call**, not after a leak is noticed (`R-18`).
- **Never log a whole request, response or error object.** Redaction is a
  denylist and covers only the fields it knows about; a database error can
  carry the failing statement and its parameter values. Log named fields.
- Development output is pretty-printed; production output is structured JSON to
  stdout. Pretty-printing must not be enabled in production.
- Logs are not an audit trail. `SEC-11` is a separate unresolved decision.

---

## 9. Testing approach

Tests live in `tests/` under `unit/`, `integration/` and `helpers/`. Framework
pending `ARCH-6` (recommended: `node:test` plus Supertest).

`app.js` must never call `listen()` — integration tests import the Express app
and drive it in-process. Merging `app.js` and `server.js` would force every test
to bind a real socket, which makes tests slow and flaky under parallelism.

| Must be tested | Why |
|---|---|
| Every business rule (`BR-n`) | `NFR-32` |
| **Authorization denial** on every resource-scoped route | `AC-27.2`. Proving authorized access works is far weaker evidence than proving unauthorized access fails. Access-control bugs are "route 7 has no guard", not "the guard is wrong". |
| **Concurrent SELL** with genuine parallelism | `AC-40.1`. A sequential version passes against code that oversells. A condition of `ARCH-15`. |
| **Concurrent token refresh** | `AC-8.1`. Called out explicitly in the brief. |
| Monetary precision round-trips | `AC-36.2`. Values must return exactly as submitted. |
| Log redaction | `AC-57.1`. A credential in a log is a leak with long retention. |
| Startup failure on missing config | `NFR-7`. |

Integration tests use a separate database with each test in a transaction rolled
back at teardown, pending `ARCH-6`.

---

## 10. How the backend will be started

**None of this works yet.** Phase 1 creates `package.json` and the container
configuration. Listed so the intended shape is agreed in advance.

Intended once Phase 1 has created the project:

```text
npm install          # from within backend/
npm run dev          # local development with a watcher
npm start            # production start, runs server.js
npm test             # test suite
```

Intended once the Phase 1 container stack exists, as the normal path:

```text
docker compose up    # from infra/ — the whole stack
```

Database administration runs **inside the container**, because the host `psql`
is 15.17 and cannot work against a PostgreSQL 17 server (`R-2`):

```text
docker compose exec db psql -U wealthdesk -d wealthdesk
```

Configuration comes from the environment and is validated at startup; the
process fails fast rather than running with missing security configuration
(`NFR-7`). Variables and ownership: `../.env.example`.

---

## 11. Container image — Phase 1

Multi-stage build; the runtime stage carries **production dependencies only**.

```text
Stage 1 (build)    node:24-alpine   npm ci                (all dependencies)
Stage 2 (runtime)  node:24-alpine   npm ci --omit=dev     (production only)
                                    COPY src/
```

Unlike the frontend, the backend genuinely needs Node at runtime, so the base
image stays. What is excluded is development dependencies, test files and build
artifacts (`NFR-49`, `NFR-51`).

**Do not `COPY --from=build node_modules`.** If any dependency compiles native
bindings, they are built against the build stage and may fail to load in the
runtime stage — a failure that passes every build check and appears only at
container start. Install production dependencies in the runtime stage instead.

With the approved stack this is low-risk: `pg`, `zod` and `pino` are pure
JavaScript. The one candidate that would compile natively is bcrypt, which is
part of why `SEC-6` (bcrypt vs. Argon2id, still open) interacts with the base
image choice.

Also binding:

- A `.dockerignore` excluding `node_modules`, `.git`, `.env`, `tests/` and
  coverage output (`NFR-52`).
- Run as a **non-root** user where practical (`NFR-53`).
- **Never** a secret in a layer or build argument (`NFR-54`). Configuration
  arrives at runtime and is validated at startup (`NFR-7`).
- Pinned base image tag and `npm ci` against the committed lockfile
  (`NFR-55`).
- The health endpoint must work in the runtime image, since the container
  health check depends on it (`NFR-23`).

Requirements: `../docs/specs/non-functional-requirements.md` §7b.
Design: `../docs/architecture/system-architecture.md` §7.1.
**No Dockerfile exists in Phase 0.**

---

## 12. Related documents

| Document | Purpose |
|---|---|
| `../CLAUDE.md` | Binding engineering rules |
| `../docs/architecture/system-architecture.md` | §4 layers, §5 authorization, §8 logging |
| `../docs/architecture/api/api-contracts.md` | Endpoint and error contracts; money as strings |
| `../docs/architecture/database/database-design.md` | Schema rules; §3.2 concurrency |
| `../docs/architecture/security/authentication-and-authorization.md` | Auth design |
| `../docs/architecture/implementation-plan.md` | Phases and blockers |
| `../docs/specs/functional-specification.md` | `FR-n`, `BR-n` to implement |
| `../docs/specs/acceptance-criteria.md` | `AC-n.m` to verify against |
| `../docs/specs/project-specification.md` | Approved decisions, open questions, risks |
