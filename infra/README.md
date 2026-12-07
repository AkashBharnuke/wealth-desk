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

---

## Planned services (Proposed)

Design and rationale: `../docs/architecture/system-architecture.md` §7.

| Service | Role | Published |
|---|---|---|
| `nginx` | Reverse proxy, TLS, static assets, rate limiting | **Only published port** |
| `backend` | Express API | Internal only |
| `frontend` | Build-time in production; dev server in development | Internal / host |
| `db` | PostgreSQL with a named volume | Internal; host port for `psql` convenience only |

Backend and database are not published publicly. Narrowing the public surface
to one port is the cheapest available security win, and it is what makes the
same-origin arrangement the auth design depends on (`SEC-1`).

---

## Blocked decisions

| ID | Decision | Impact here |
|---|---|---|
| `ARCH-1` | PostgreSQL and Node versions | Image tags. **Must be pinned**, never `:latest` — see `R-2` |
| `ARCH-9` | Nginx in development | Whether the dev server sits behind the proxy |
| `SEC-8` | Rate limiting scope | Nginx limit zones |
| `SEC-12` | Development secret management | How `.env` reaches containers |
| `NFR-11` | HTTPS in development | Whether local TLS or a documented exception |

---

## Known environment constraints

| Risk | Constraint | Consequence here |
|---|---|---|
| `R-1` | The repository path contains spaces | Quote every bind-mount path. If mounts misbehave, relocate the repository. |
| `R-2` | Host `psql` is 15.17 | Pin the server image version explicitly. `pg_dump` fails across major versions, so either upgrade the host client or run `psql` via `docker compose exec`. |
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
| `../docs/architecture/system-architecture.md` | Infrastructure design and reasoning |
| `../docs/architecture/implementation-plan.md` | Phase 1 and Phase 12 scope |
| `../docs/specs/project-specification.md` | `ARCH-n`, `R-n` |
| `../.env.example` | Shared environment variables and ownership |
