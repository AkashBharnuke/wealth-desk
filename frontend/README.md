# frontend/ — Web application

Angular + TypeScript single-page application for WealthDesk.

**Current state: empty.** Phase 0 is documentation and Git initialization only.
No source, no `package.json`, no dependencies (`CLAUDE.md` §8).

---

## Responsibilities

Per `../docs/architecture/system-architecture.md` §3:

| Concern | This application does | The backend does |
|---|---|---|
| Authentication | Collects credentials, holds the access token in memory, triggers refresh | Verifies, issues, rotates |
| Authorization | Hides unusable UI — **UX only** | **Sole enforcement** |
| Validation | Immediate feedback — UX only | **Authoritative** |
| Business rules | None | All |
| Money | Display formatting only | All arithmetic |

### The governing rule

**The frontend is never a security or correctness boundary.**

Route guards exist so users are not shown views that would fail, not to prevent
access (`FR-54`, `AC-54.1`). Every guard has a corresponding backend check, and
the backend check is the real one.

Monetary values are display-only for a concrete reason: browser JavaScript has
only IEEE-754 doubles, so any client-side total reintroduces `R-3` even when
the backend is exact. Money and quantity arrive as **JSON strings** and must
not be converted to numbers or used in arithmetic
(`../docs/architecture/api/api-contracts.md` §2).

---

## Planned structure (Proposed)

```text
src/app/
├── core/       interceptors, guards, auth service, API clients, models
├── shared/     presentational reusable components
└── features/   auth · admin · advisor · client · portfolio
```

---

## The two hard parts

Most of this application is ordinary CRUD views. Two pieces carry real
complexity and deserve attention before they are written.

### 1. HTTP interceptor with single-flight refresh

The access token is short-lived, so expiry during normal use is routine, not
exceptional. On a 401 the interceptor must refresh and retry — but concurrent
requests must **not** each start their own refresh.

Why this matters: with strict refresh-token rotation, a second simultaneous
refresh presents an already-rotated token, which the backend may correctly
interpret as theft and respond to by revoking the whole token family. The user
is then signed out by entirely legitimate behavior. This is `R-6`: random
sign-outs, difficult to reproduce.

The shape is a shared in-flight refresh — the first 401 starts it, concurrent
requests subscribe to the same result rather than triggering their own.

Note the limit: this coordinates requests **within one tab only**. Separate
tabs do not share the in-memory promise, so backend tolerance is still required
(`SEC-5`). Frontend coordination is an optimization; the backend provides the
correctness guarantee. Verified by `AC-8.1`.

### 2. Application bootstrap

Under the recommended `SEC-1`, the access token lives in memory only. A page
reload therefore starts **unauthenticated** and must silently refresh before
the first protected call.

This needs a defined readiness state, and how the UI behaves during it is a
product decision pending project-owner input
(`../docs/architecture/system-architecture.md` §9):

| Option | Experience | Cost |
|---|---|---|
| Block rendering until refresh resolves | No flicker | A splash on every reload |
| Render immediately, guards await readiness | Fast first paint | Login page can flash |
| Render a shell, swap in authenticated view | Perceived speed | Most moving parts |

---

## Blocked decisions

| ID | Decision |
|---|---|
| `ARCH-1` | Angular version — **must be pinned**; the discovery version banner was truncated |
| `ARCH-3` | Install model |
| `SEC-1` | Token storage — determines the whole auth layer |
| `SEC-5` | Concurrent refresh mechanism |
| — | Bootstrap behavior (§2 above) |

No dependency, including a UI component library, may be added without stated
reasoning and approval (`CLAUDE.md` §3).

---

## Known environment constraints

| Risk | Consequence here |
|---|---|
| `R-8` | Hot reload inside Docker on Windows is unreliable — filesystem events do not propagate. Run the dev server on the host, or enable polling. |
| `R-1` | The repository path contains spaces. Quote paths in any script. |

---

## Related documents

| Document | Purpose |
|---|---|
| `../CLAUDE.md` | Binding engineering rules |
| `../docs/architecture/system-architecture.md` | Design, §6 frontend, §9 bootstrap |
| `../docs/architecture/api/api-contracts.md` | Contracts to consume; §2 money as strings |
| `../docs/architecture/security/authentication-and-authorization.md` | Auth design |
| `../docs/product/user-roles-and-journeys.md` | Journeys to support |
