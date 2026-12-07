# infra/ — Infrastructure

Owns **all** infrastructure implementation configuration for WealthDesk.

**Current state: empty.** Phase 0 is documentation and Git initialization only.
No Docker, Nginx, or database configuration exists yet, and none may be created
until Phase 0 is approved (`CLAUDE.md` §8).

---

## Ownership

Per `CON-10`, this directory will own:

| Artifact | Note |
|---|---|
| Docker Compose configuration | Development and production |
| Dockerfiles, or references to service-specific ones | See "Dockerfile placement" below |
| Nginx configuration | Reverse proxy, routing, TLS, rate limiting (`SEC-8`) |
| Database container configuration | Image version, volume, initialization |
| Infrastructure environment templates | Where service-specific, beyond root `.env.example` |
| Deployment and local infrastructure instructions | Local setup runbook |

**Docker Compose and Nginx configuration must never live in the repository
root.** Keeping it here means the root stays readable and infrastructure has a
single owner.

### Dockerfile placement — open

Two conventions, both defensible:

- **Dockerfiles here**, referencing a build context of `../backend`. Keeps all
  infrastructure in one place; the build context path is less obvious.
- **Dockerfiles beside their service** (`backend/Dockerfile`), referenced from
  Compose here. Conventional and keeps a service buildable standalone;
  distributes infrastructure files.

Recommendation: Dockerfiles beside their service, Compose and Nginx here. It is
the convention most tooling expects, and `CON-10` constrains Compose and Nginx
specifically.

A practical argument for Dockerfiles beside their service: each needs its own
`.dockerignore` (`NFR-52`), and `.dockerignore` is resolved relative to the
**build context**, not the Dockerfile. Keeping each Dockerfile with the project
it builds keeps the context narrow and the ignore file obvious.

### Container images — multi-stage from the start

Owner decision: image optimization is **initial Phase 1 scope**, not later
work.

Requirements: `../docs/specs/non-functional-requirements.md` §7b
(`NFR-48`–`NFR-55`).
Design and rationale: `../docs/architecture/system-architecture.md` §7.1.
Phase 1 scope: `../docs/architecture/implementation-plan.md`.

| Service | Build stage | Runtime stage | Key point |
|---|---|---|---|
| `frontend` | `node:24-alpine` — `npm ci`, `ng build` | **`nginx:alpine`** serving `dist/` | **No Node in the runtime image.** Angular compiles to static files the browser executes; Node is build-time only |
| `backend` | `node:24-alpine` — dependencies | `node:24-alpine` — **production dependencies only** | Node is genuinely needed at runtime; dev dependencies, tests and build artifacts are not |

Binding points for whoever writes these:

- **Do not `COPY --from=build node_modules`.** If a dependency compiles native
  bindings they are built against the build stage and may not load in the
  runtime stage — a failure that passes every build check. Install production
  dependencies in the runtime stage instead.
- **Non-root user** where practical (`NFR-53`).
- **Never** a secret in a layer or a build argument (`NFR-54`). A layer is
  immutable: deleting a file later does not remove it from the image, and
  `docker image history` exposes build args. Secrets arrive at **runtime** via
  environment configuration (`CON-7`, `SEC-12`).
- **Pinned base image tags** and lockfile installs for reproducibility
  (`NFR-55`), consistent with the no-`:latest` rule below.
- Evaluate **security, compatibility and size together**. Size is the least
  important of the three.

Verification in Phase 1: build both images, inspect sizes and layers, confirm
the runtime images work without build-stage dependencies, verify startup and
health checks, and document the optimization choices.

`docker image history` and `docker image inspect` are sufficient for this. No
additional image-analysis tooling unless it earns the complexity (`CON-9`).

**Nothing is created during Phase 0** — no Dockerfiles, no `.dockerignore`, no
Compose configuration.

---

## Planned services (Proposed)

Design and rationale: `../docs/architecture/system-architecture.md` §7.

| Service | Role | Published |
|---|---|---|
| `nginx` | Reverse proxy, TLS, static assets, rate limiting | **Only published port** |
| `backend` | Express API | Internal only |
| `frontend` | Build-time in production; dev server in development | Internal / host |
| `db` | PostgreSQL **17** with a named volume | Internal; host port for tooling convenience only |

Backend and database are not published publicly. Narrowing the public surface
to one port is the cheapest available security win, and it is what makes the
same-origin arrangement the auth design depends on (`SEC-1`).

---

## Relevant decisions

### Approved

| ID | Decision | Impact here |
|---|---|---|
| `ARCH-1` | **PostgreSQL 17**, **Node 24 LTS (`>=24.15.0`)** | Pin image tags: `postgres:17-alpine`, `node:24-alpine`. **Confirm the Node image resolves at or above 24.15.0** — Angular 22 rejects 24.0–24.14. Never `:latest`. |
| `ARCH-3` | Independent npm projects | Each service builds with its own lockfile; no workspace hoisting to account for in layer caching |
| `ARCH-18` | Centralized Pino logging | Containers log structured JSON to **stdout**; the runtime collects it. No log files inside containers (`NFR-46`). |
| `NFR-48`–`NFR-55` | **Multi-stage builds and image optimization in Phase 1** | Separate build/runtime stages; frontend runtime is Nginx-only; backend runtime carries production dependencies only; non-root; no secrets in layers |
| `SEC-1` | Refresh token in a `Secure` HttpOnly cookie | Reinforces the single-origin Nginx arrangement, and makes local HTTPS a real question — see `NFR-11` |

### Still open

| ID | Decision | Impact here |
|---|---|---|
| `ARCH-9` | Nginx in development | Whether the dev server sits behind the proxy |
| `SEC-8` | Rate limiting scope | Nginx limit zones |
| `SEC-12` | Development secret management | How `.env` reaches containers |
| `NFR-11` | HTTPS in development | **Now consequential:** the approved `SEC-1` puts the refresh token in a `Secure` cookie, which browsers send only over HTTPS. Development needs local TLS or an explicit documented exception. |

---

## Known environment constraints

| Risk | Constraint | Consequence here |
|---|---|---|
| `R-1` | The repository path contains spaces | Quote every bind-mount path. If mounts misbehave, relocate the repository. |
| `R-2` | Host `psql` is 15.17 versus the approved PostgreSQL 17 server | **Resolved by convention:** run all administration and migration commands with the container's own 17 client — `docker compose exec db psql -U wealthdesk -d wealthdesk`. A host client upgrade is optional convenience. The approved server version is 17 regardless. |
| `R-14` | Host toolchain is Angular CLI 17.3.17 on Node 22.19.0, reported unsupported | Phase 1 begins by upgrading the host, before any scaffolding. Container images are unaffected, but local `ng` and `npm` work needs the upgrade. |
| `R-8` | Angular hot reload inside Docker on Windows | Filesystem events do not propagate reliably. Run the dev server on the host, or enable polling. |
| `R-7` | Cookie and origin mismatch between environments | Keep Nginx in front in both environments so origins match (`ARCH-9`). |

### On pinning image versions

Never `postgres:latest`. A silent major-version bump on a `docker compose pull`
can make an existing data volume unreadable, and the failure appears as a
container that will not start with an unhelpful message. Pin the major at
minimum.

---

## Related documents

| Document | Purpose |
|---|---|
| `../docs/architecture/system-architecture.md` | §7 infrastructure design, §8 logging |
| `../docs/architecture/implementation-plan.md` | Four-phase roadmap; the container stack is Phase 1 |
| `../docs/specs/project-specification.md` | `ARCH-n`, `R-n` |
| `../.env.example` | Shared environment variables and ownership |
