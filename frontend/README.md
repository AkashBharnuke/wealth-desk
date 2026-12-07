# frontend/ — Web application

Angular + TypeScript single-page application for WealthDesk.

**Current state: empty.** Phase 0 is documentation only. No source, no
`package.json`, no dependencies (`CLAUDE.md` §8).

Approved stack: **Angular 22 + TypeScript**, as an independent npm project
(no workspaces), requiring **Node `>=24.15.0`**. The host currently has Angular
CLI 17.3.17 on Node 22.19.0, which the CLI reports as unsupported — a host
upgrade is the first task of Phase 1 (`R-14`).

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

### 2. Application bootstrap — APPROVED (`ARCH-19`)

Under the approved `SEC-1`, the access token lives in Angular memory only. A page reload therefore
starts with **no token** even when the user has a valid session, and the only
evidence of that session is the `httpOnly` refresh cookie, which script cannot
read. So the application cannot know whether it is authenticated until it has
attempted a silent refresh.

**Approved: initialization with an `isReady` state before protected
navigation.** Protected routes wait for initialization rather than reading an
unpopulated auth state.

```text
1. Application starts
2. Authentication initialization begins       -> initializing
3. Silent refresh attempted via the cookie
4. Protected routes WAIT on initialization
5. isReady exposed when initialization settles
6. Success -> authenticated
7. Failure (absent | expired | invalid | revoked | unreachable)
           -> unauthenticated
8. Login experience presented
```

**Three states, not two.** An `isAuthenticated` boolean alone conflates "not
yet known" with "known anonymous", and rendering that conflation **is** the
login-flash bug.

| State | UI |
|---|---|
| `initializing` | Neutral loading. **Never** the login page, **never** protected content. |
| `authenticated` | The requested protected view. |
| `unauthenticated` | Login experience. |

`isReady` means "initialization has settled", not "a user is signed in" — it is
true for both settled states.

Required behavior (`FR-59`–`FR-63`):

| Requirement | Verified by |
|---|---|
| No login flash while restoring a valid session | `AC-59.1` |
| No protected content before initialization settles | `AC-60.1` |
| Never load indefinitely | `AC-61.1` |
| Three states distinguishable | `AC-62.1` |
| All refresh failures resolve identically | `AC-63.1` |
| Bootstrap does not race an early request | `AC-63.2` |

**Termination needs explicit design.** The natural implementation does not
guarantee it: if the refresh request hangs — dead backend, network black hole,
proxy swallowing the request — `initializing` never settles and the user sees a
permanent spinner. A bounded timeout is required, and every failure path
including a network error must resolve to `unauthenticated`. A failed refresh is
not evidence of a valid session, so anonymous is the safe resolution.

**Shares one coordination point with §1.** Bootstrap refresh and
interceptor-driven refresh are the same operation. If startup fires a refresh
while an early protected request fires another, two rotations race — and under
`SEC-4` family revocation the second may be read as theft, signing the user out
during startup. The single-flight mechanism must cover the bootstrap call.

Full lifecycle:
`../docs/architecture/security/authentication-and-authorization.md` §8.

---

## Blocked decisions

### Approved

| ID | Decision |
|---|---|
| `ARCH-1` | **Angular 22** (`^22.3.0`) on **Node `>=24.15.0`** |
| `ARCH-3` | Independent npm project; **no workspaces** |
| `ARCH-19` | `isReady` authentication bootstrap (§2) |

| `SEC-1` | **Access token in Angular memory; refresh token in HttpOnly cookie** |

### Still open

| ID | Decision |
|---|---|
| `SEC-5` | Backend concurrent-refresh tolerance. §1 covers the frontend half only; the approved `SEC-1` requires that concurrent refresh not storm, so this is the unresolved remainder of an approved requirement. Needed in Phase 1. |

No dependency, including a UI component library, may be added without stated
reasoning and approval (`CLAUDE.md` §3).

---

## Container image — Phase 1

The production frontend image is **Nginx serving pre-built static assets**, not
a Node server.

```text
Stage 1 (build)    node:24-alpine   npm ci  ->  ng build (production)
Stage 2 (runtime)  nginx:alpine     dist/   ->  /usr/share/nginx/html
```

The final image contains **no Node runtime**. Angular compiles to static files
that the browser executes, so Node has no runtime role here — including it
would add an interpreter and a package manager, and their vulnerability
surface, to an image whose only job is serving files (`NFR-50`).

Consequences for this project:

- A `.dockerignore` is required, excluding `node_modules`, `.angular`, `dist`,
  `.git` and test output from the build context (`NFR-52`).
- The dev server is a **development** concern only; it never appears in a
  production image.
- Nginx must be configured to serve `index.html` for unknown paths, or deep
  links into Angular routes return 404 on reload — which would also break the
  `isReady` bootstrap flow above, since a reload is its primary trigger.

Requirements: `../docs/specs/non-functional-requirements.md` §7b.
Design: `../docs/architecture/system-architecture.md` §7.1.
**No Dockerfile exists in Phase 0.**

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
| `../docs/architecture/system-architecture.md` | Design, §6 frontend, §10 bootstrap |
| `../docs/architecture/api/api-contracts.md` | Contracts to consume; §2 money as strings |
| `../docs/architecture/security/authentication-and-authorization.md` | Auth design |
| `../docs/product/user-roles-and-journeys.md` | Journeys to support |
