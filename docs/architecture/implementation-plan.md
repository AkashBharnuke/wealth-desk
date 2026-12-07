# Implementation Plan — WealthDesk

**Owner:** `docs/architecture/`. Phased delivery sequence with the blockers for
each phase.

Every phase ends in something runnable and verifiable. A phase does not start
until its listed blockers are resolved, per `R-10`.

---

## Phase status

| Phase | Deliverable | Blockers | Status |
|---|---|---|---|
| **0** | Repository, documentation, Git initialization | — | **Complete, awaiting review** |
| **1** | Container stack with a health endpoint | `ARCH-1`, `ARCH-2`, `ARCH-3`, `ARCH-9` | Blocked |
| **2** | Migration runner, users table, administrator bootstrap | `ARCH-4`, `OQ-5`, `OQ-17`, `OQ-18`, `ARCH-7` | Blocked |
| **3** | Authentication backend | `SEC-1`–`SEC-8`, `SEC-10`, `OQ-4` | Blocked |
| **4** | Authorization | `SEC-9`, `OQ-1` | Blocked |
| **5** | Angular shell and session handling | `SEC-1`, `SEC-5`, bootstrap decision | Blocked |
| **6** | Users and clients | `OQ-1`, `OQ-2`, `OQ-3`, `OQ-21`, `OQ-22` | Blocked |
| **7** | Securities and mock prices | `OQ-13`, `OQ-14` | Blocked |
| **8** | Investment accounts | `OQ-10`, `OQ-11` | Blocked |
| **9** | Transactions | `OQ-6`–`OQ-9`, `OQ-19`, `ARCH-8` | Blocked |
| **10** | Holdings and portfolio | `OQ-6`, `OQ-12`, `OQ-15` | Blocked |
| **11** | Role-specific frontend features | Phases 6–10 | Blocked |
| **12** | Production container build | `ARCH-9` | Blocked |

---

## Sequencing rationale

Two ordering choices carry most of the risk reduction:

**Authentication and authorization before any CRUD (Phases 3–4 before 6).**
Every endpoint afterward depends on the authorization primitive. Retrofitting
ownership scoping into existing endpoints is precisely how access-control bugs
are born — someone adds a route, the scoping is applied to the obvious queries,
and route #7 is missed. Building the primitive first means every later
repository method is written against it from the start.

**Infrastructure before logic (Phase 1 before 2).** Docker networking,
proxy paths and environment plumbing fail in confusing ways. Diagnosing them
against a stub that returns a fixed response is straightforward; diagnosing
them against a half-built API means not knowing which layer is broken.

**Vertical slices after the foundation (Phases 6–10).** Each is a complete
feature from database to API, so each is independently demonstrable and
testable rather than leaving a half-wired stack.

---

## Phase detail

### Phase 0 — Repository and documentation ✅

**Delivers:** Directory structure, `CLAUDE.md`, `README.md`, `.gitignore`,
`.editorconfig`, `.env.example`, full `docs/` tree, Git repository with an
initial commit.

**Explicitly excludes:** application source, `package.json`, dependencies,
Dockerfiles, Compose configuration, Nginx configuration, SQL migrations, any
API or authentication code.

**Verification:** structure matches the approved amendment; cross-references
resolve; no secrets tracked; Git history clean.

### Phase 1 — Container stack with health endpoint

**Delivers:** `infra/` Compose configuration for PostgreSQL, Nginx and a
minimal backend; one reachable health endpoint proving the full request path
browser → Nginx → backend → database.

**Why first:** proves networking, proxy routing and environment plumbing
before any logic exists to confuse the diagnosis.

**Verification:** health endpoint reachable through Nginx only; the backend
port is not publicly published; the backend reports database reachability
(`NFR-23`, `NFR-24`).

### Phase 2 — Migrations and users table

**Delivers:** migration runner (`ARCH-4`), `users` table with constraints,
administrator bootstrap (`OQ-5`).

**Why here:** nothing can be authenticated against an empty database, and
`OQ-5` must be answered or the system is unusable after a fresh migration.

**Verification:** migrations apply to an empty database and are idempotent;
`AC-15.2` uniqueness is enforced by constraint; `AC-14.1` bootstrap works.

### Phase 3 — Authentication backend

**Delivers:** sign-in, sign-out, refresh with rotation, reuse detection,
password hashing, expiry handling, deactivation enforcement.

**Blocked on the most security decisions of any phase.** `SEC-1` and `SEC-4` in
particular determine the schema: `SEC-4` family revocation requires a lineage
column on the refresh-token table, so deciding it afterward means a migration.

**Verification:** `AC-1.1`–`AC-1.3`, `AC-3.1`–`AC-3.2`, `AC-4.1`–`AC-4.2`,
`AC-5.1`, `AC-6.1`, `AC-7.1`–`AC-7.2`, `AC-10.1`, `AC-11.1`.
**`AC-8.1` (concurrent refresh) is the critical test** — the brief calls this
scenario out explicitly, and it must be tested with genuine concurrency.

### Phase 4 — Authorization

**Delivers:** role middleware, repository-level ownership scoping, the error
contract for denial.

**Verification:** `AC-f.1`, `AC-f.2`, `AC-27.1`, **`AC-27.2` across every
client-scoped route**, `AC-27.3`, `AC-b.1`. Tests must prove access is
**denied**, which is far stronger evidence than proving authorized access
works.

### Phase 5 — Angular shell

**Delivers:** sign-in view, route guards, HTTP interceptor with single-flight
refresh, application bootstrap and readiness handling.

**Verification:** `AC-54.1`; concurrent-refresh behavior observed in a real
browser with multiple tabs (`J-6`).

### Phase 6 — Users and clients

**Delivers:** user management, client CRUD, advisor assignment.
**Blocked by `OQ-1`**, which determines whether a client is a user or a record,
and therefore how every ownership check in Phase 4 resolves.

**Verification:** `AC-15.1`, `AC-16.1`, `AC-17.1`, `AC-18.1`, `AC-24.1`,
`AC-25.1`, `AC-26.1`, `AC-f.3`.

### Phase 7 — Securities and mock prices

**Delivers:** securities master, mock price source (`OQ-14`).
**Note:** if a price history table is ever wanted, deciding it now is far
cheaper than migrating a single-column price later.

### Phase 8 — Investment accounts

**Delivers:** account CRUD scoped to client access.
**`OQ-10` is a scope gate** — cash tracking adds deposits, withdrawals and
funding validation.

**Verification:** `AC-33`-class access scoping, `AC-49.1`.

### Phase 9 — Transactions

**Delivers:** BUY and SELL recording, validation, atomicity, concurrency
safety, history retrieval.

**The highest-risk phase.** `OQ-6` determines the schema, not just the logic;
`R-5` is a genuine correctness hazard that a naive implementation passes in
testing and fails in production.

**Verification:** `AC-36.1`, `AC-36.2`, `AC-37.1`, `AC-38.1`, `AC-38.2`,
`AC-39.1`, **`AC-40.1` with real concurrency**, `AC-b.2`–`AC-b.4`, `AC-41.1`.

### Phase 10 — Holdings and portfolio

**Delivers:** net holdings, invested value, valuation, allocation.
**Approach:** derive from transactions via a SQL view first (`OQ-12`). Measure
before introducing a maintained table — `R-11` is a real risk but a premature
materialized table is a guaranteed source of drift.

**Verification:** `AC-44.1`, `AC-45.1`, `AC-46.1`, `AC-47.1`, `AC-48.1`.

### Phase 11 — Role-specific frontend

**Delivers:** administrator, advisor and client feature views.

### Phase 12 — Production build

**Delivers:** multi-stage builds, Nginx serving built Angular assets,
production Compose configuration.

---

## Critical path

```text
Phase 0 ─> 1 ─> 2 ─> 3 ─> 4 ─┬─> 5 ──────────────┬─> 11 ─> 12
                             └─> 6 ─> 7 ─> 8 ─> 9 ─> 10 ─┘
```

Phases 5 and 6 can proceed in parallel once Phase 4 is complete.

---

## Decisions needed now

To unblock **Phase 1**, three answers:

1. `ARCH-1` — PostgreSQL 15 or 17? Node 22 or 24?
2. `ARCH-2` — TypeScript or JavaScript backend?
3. `ARCH-3` — npm workspaces or independent installs?

Strongly recommended before **Phase 3**, because each determines a schema
rather than a function: `SEC-1`, `SEC-4`, `OQ-1`, `OQ-6`.

Full text: `../specs/project-specification.md`.
