# backend/ — API

Node.js + Express REST API for WealthDesk, with direct SQL against PostgreSQL
via `pg`.

**Current state: empty.** Phase 0 is documentation and Git initialization only.
No source, no `package.json`, no dependencies, no migrations
(`CLAUDE.md` §8).

---

## Responsibilities

Per `../docs/architecture/system-architecture.md` §3, this service is the
**sole** enforcement point for:

| Concern | Why it cannot live in the frontend |
|---|---|
| Authorization (`CON-4`, `FR-53`) | Anything the browser enforces, an attacker skips with `curl` |
| Input validation (`FR-50`) | Client-side validation is a UX convenience, not a boundary |
| Business rules (`BR-*`) | The only place rules can be guaranteed to apply |
| Monetary arithmetic (`BR-22`) | Browser JavaScript has only IEEE-754 doubles — see `R-3` |
| Data integrity (`CON-5`) | Application checks plus database constraints |

---

## Planned structure (Proposed)

Feature-sliced. Rationale: `../docs/architecture/system-architecture.md` §4.

```text
src/
├── server.js       bootstrap + listen() only
├── app.js          Express assembly, no listen()
├── config/         env parsing + validation, fail fast (NFR-7)
├── db/
│   ├── pool.js     pg Pool (NFR-25)
│   └── migrations/ NNNN_name.sql, forward-only (ARCH-4)
├── middleware/     auth, rbac, validate, error handler
├── modules/        auth · users · clients · securities ·
│                   accounts · transactions · portfolio
└── lib/            errors, money helpers, logger
```

File extensions depend on `ARCH-2` (TypeScript or JavaScript).

### Module layering — binding

Each module contains `routes`, `controller`, `service`, `repository`:

| File | Responsibility | Must not |
|---|---|---|
| `routes` | Path to handler, attach middleware | Contain logic |
| `controller` | Parse request, call service, shape response | Contain business rules or SQL |
| `service` | Business rules, transactions, orchestration | Write SQL or touch HTTP |
| `repository` | **All SQL** | Contain business rules |

**Only `repository` contains SQL** (`NFR-31`). A service that builds a query
has leaked the layering, and authorization becomes untestable in isolation.

---

## Non-negotiable rules

Full text: `../CLAUDE.md` §4. The ones most easily violated here:

1. **Parameterized SQL always.** No string concatenation or template
   interpolation of values into SQL, without exception (`CON-3`).
2. **`NUMERIC` stays a string.** `pg` returns it as a JavaScript string
   deliberately. Do **not** `parseFloat` it — that reintroduces the exact bug
   `NUMERIC` prevents (`R-4`). Arithmetic happens in SQL.
3. **Ownership in the `WHERE` clause.** Resource scoping is part of the query,
   not a check after the fetch. A forgotten middleware check fails open; a
   scoped query cannot return a forbidden row (`system-architecture.md` §5).
4. **Atomicity is not mutual exclusion.** A transaction does not prevent two
   concurrent SELLs from both reading the same position and overselling.
   Requires explicit locking or a constraint (`R-5`, `AC-40.1`).
5. **Fail fast on configuration.** The process must refuse to start with
   missing security configuration rather than running insecurely (`NFR-7`).

---

## Blocked decisions

| ID | Decision |
|---|---|
| `ARCH-1` | Node and Express versions |
| `ARCH-2` | TypeScript or JavaScript |
| `ARCH-3` | Install model |
| `ARCH-4` | Migration runner |
| `ARCH-5` | Validation library — requires approval (`CLAUDE.md` §3) |
| `ARCH-6` | Test framework and integration strategy |
| `ARCH-7` | Numeric precision and scale |
| `ARCH-10` | Logging |
| `SEC-1`–`SEC-12` | Full auth design |

No dependency may be added without stated reasoning and approval.

---

## Related documents

| Document | Purpose |
|---|---|
| `../CLAUDE.md` | Binding engineering rules |
| `../docs/architecture/system-architecture.md` | Design and rationale |
| `../docs/architecture/api/api-contracts.md` | Endpoint and error contracts |
| `../docs/architecture/database/database-design.md` | Schema design |
| `../docs/architecture/security/authentication-and-authorization.md` | Auth design |
| `../docs/specs/functional-specification.md` | `FR-n`, `BR-n` to implement |
| `../docs/specs/acceptance-criteria.md` | `AC-n.m` to verify against |
