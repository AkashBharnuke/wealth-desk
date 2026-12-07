# CLAUDE.md — WealthDesk Engineering Contract

Operating instructions for AI agents and human contributors working in this
repository. Read this before any task.

**Project phase:** Phase 0 — documentation and repository initialization only.
No application code exists yet, and none may be added until Phase 0 is reviewed
and approved.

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

Confirmed by the project brief:

| Layer | Technology |
|---|---|
| Frontend | Angular + TypeScript |
| Backend | Node.js + Express |
| Database | PostgreSQL |
| DB access | `pg` (node-postgres), direct SQL |
| Auth | JWT access tokens + opaque refresh tokens |
| Reverse proxy | Nginx |
| Infrastructure | Docker + Docker Compose |

**Exact versions are UNRESOLVED.** See `docs/specs/project-specification.md`.

Out of scope, explicitly: real brokerage integration, actual financial
transactions, real market data.

**Do not introduce additional frameworks, ORMs, or infrastructure components
without explaining the reason and obtaining approval.** This includes test
frameworks, validation libraries, and loggers.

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

### 4.2 SQL and data access

- **All** SQL uses parameterized queries (`$1`, `$2`). String concatenation or
  template interpolation of values into SQL is forbidden without exception.
- Only the repository layer writes SQL. If a service builds a query, the
  layering has leaked.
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

### 4.4 Input and errors

- Validate all external input at the trust boundary. Never trust a
  client-supplied role, ID, or ownership claim.
- API error responses follow one consistent documented shape. See
  `docs/architecture/api/api-contracts.md`.
- Error responses never leak stack traces, SQL text, or internal paths.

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

### 4.7 Timezones

Store timestamps as `TIMESTAMPTZ` in UTC. Whether a trade date is a business
`DATE` or a timestamp is pending `ARCH-8`.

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
├── CLAUDE.md, README.md, .gitignore, .editorconfig, .env.example
├── frontend/   Angular application (empty in Phase 0)
├── backend/    Express API (empty in Phase 0)
├── infra/      Docker, Nginx, database config (empty in Phase 0)
└── docs/       product/ · specs/ · architecture/
```

Do not add top-level directories without approval.

---

## 7. Git workflow

- `main` is the integration branch and stays working.
- Feature branches: `feat/<scope>`, `fix/<scope>`, `docs/<scope>`,
  `chore/<scope>`.
- Conventional Commits: `type(scope): subject`, imperative mood.
- One logical change per commit. Commit messages explain **why**.
- Never commit secrets, `node_modules/`, or build output.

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
