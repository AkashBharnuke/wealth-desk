# API Contracts — WealthDesk

**Owner:** `docs/architecture/`. Transport-level contracts.

**Status: Proposed.** No endpoint is implemented. Resource paths depend on
`OQ-1`, which determines whether a client is a user or a record. Endpoints are
therefore listed as **intent**, and are not frozen.

Behavior these contracts serve is in
`../../specs/functional-specification.md`. Contracts here must not contradict
an approved `BR-n`.

---

## 1. Conventions (Proposed)

| Aspect | Decision | Reason |
|---|---|---|
| Base path | `/api` | Nginx routes `/api` to the backend, everything else to the SPA |
| Versioning | None initially | One known client, deployed together. Adding `/v1` now is speculative (`CON-9`). Revisit when an external consumer exists. |
| Format | JSON request and response | — |
| Naming | `snake_case` in JSON | Matches PostgreSQL column names, removing a mapping layer and its bugs |
| Identifiers | Opaque strings, type undecided | `ARCH-11`. UUID avoids enumeration; `BIGSERIAL` is simpler and faster to index |
| Timestamps | RFC 3339, UTC, e.g. `2026-12-07T10:30:00Z` | `NFR-16` |
| Money and quantity | **JSON strings**, e.g. `"1234.5600"` | See §2 — this is the single most important convention here |
| Collections | Always an envelope, never a bare array | Allows pagination metadata without a breaking change |
| Auth | `Authorization: Bearer <access token>` | — |

### Why `snake_case`

The API mirrors database column naming. `camelCase` in JSON requires a mapping
layer in every repository method, and the usual outcome is that one field is
missed and silently returns `undefined`.

---

## 2. Monetary representation — binding (Proposed)

**Money and quantity values cross the API as JSON strings, never as JSON
numbers.**

This is not stylistic. It follows `R-4` and `CON-2`:

- `pg` returns `NUMERIC` as a JavaScript string **deliberately**, because an
  IEEE-754 double cannot represent every decimal value exactly.
- Emitting them as JSON numbers forces that conversion at the boundary, which
  reintroduces exactly the error `NUMERIC` was chosen to prevent.
- `JSON.parse` in the browser produces a double, so a number on the wire is
  already lossy before any frontend code runs.

```json
{ "quantity": "10.000000", "unit_price": "125.5000", "total": "1255.0000" }
```

Consequences, all deliberate:

1. Frontend code must not perform arithmetic on these values. Totals and
   derived figures are computed server-side (`system-architecture.md` §3).
2. Trailing zeros are preserved as PostgreSQL returns them. Scale is
   meaningful; `"125.50"` and `"125.5000"` carry different precision claims.
3. Display formatting is a frontend concern; the value is not.

Pending `ARCH-7` for exact precision and scale.

---

## 3. Error contract (Proposed)

**One shape for every error** (`CON-8`, `FR-51`, `AC-51.1`):

```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Request validation failed.",
    "details": [
      { "field": "quantity", "issue": "must be greater than zero" }
    ]
  }
}
```

| Field | Required | Purpose |
|---|---|---|
| `code` | Yes | Stable machine-readable identifier. Clients branch on this, never on `message`. |
| `message` | Yes | Human-readable summary, safe to display. |
| `details` | No | Per-field validation issues. Omitted when not applicable. |

**Never present:** stack traces, SQL text, file paths, dependency versions
(`FR-52`, `NFR-10`, `AC-52.1`).

### Status codes and codes (Proposed)

| Status | `code` | Used when |
|---|---|---|
| 400 | `VALIDATION_FAILED` | Malformed or invalid input (`FR-50`) |
| 401 | `AUTHENTICATION_REQUIRED` | Missing or malformed credentials |
| 401 | `ACCESS_TOKEN_EXPIRED` | Access token expired — **client should refresh** |
| 401 | `REFRESH_TOKEN_INVALID` | Refresh token expired, revoked or reused — **client must re-authenticate** |
| 403 | `FORBIDDEN` | Authenticated, role lacks the capability |
| 404 | `NOT_FOUND` | Resource absent, **or** not visible to the caller |
| 409 | `CONFLICT` | Uniqueness or state conflict |
| 422 | `BUSINESS_RULE_VIOLATION` | Well-formed but rejected by a `BR-n`, e.g. overselling |
| 429 | `RATE_LIMITED` | Too many attempts (`SEC-8`) |
| 500 | `INTERNAL_ERROR` | Unexpected failure. Generic message only. |

### Two deliberate design points

**`ACCESS_TOKEN_EXPIRED` is distinct from `REFRESH_TOKEN_INVALID`** (`FR-7`,
`AC-7.1`, `AC-7.2`). Without this split, the frontend interceptor cannot tell
"refresh and retry" from "give up and prompt for sign-in," and the usual result
is an infinite refresh loop.

**404 covers both absence and invisibility** (`SEC-9`, `AC-27.1`). Returning
403 for another advisor client confirms the resource exists, which is
information disclosure. Pending `SEC-9` approval. This also falls out naturally
from repository-level scoping: a non-matching row and a non-existent row both
return zero rows.

**`BUSINESS_RULE_VIOLATION` (422) is separate from `VALIDATION_FAILED` (400).**
A SELL of 101 units is perfectly well-formed; it is rejected because of state,
not shape. A client can act on that distinction — the first means "fix your
input," the second means "that is not possible right now."

---

## 4. Collection envelope (Proposed)

```json
{
  "data": [ { "id": "…" } ],
  "page": { "limit": 50, "offset": 0, "total": 237 }
}
```

An envelope from the start (`NFR-20`) because adding pagination to a bare array
response is a breaking change, and bounded responses are a correctness property
rather than an optimization.

---

## 5. Endpoint intent (Proposed, not frozen)

Paths are indicative. Final shapes depend on `OQ-1`, `OQ-2`, `OQ-13`, `OQ-19`.

### Authentication

| Method | Path | Purpose | Blocked by |
|---|---|---|---|
| `POST` | `/api/auth/login` | Authenticate, issue tokens | `SEC-1`, `SEC-2` |
| `POST` | `/api/auth/refresh` | Rotate refresh token, issue access token | `SEC-1`, `SEC-4`, `SEC-5` |
| `POST` | `/api/auth/logout` | Revoke the session refresh token | — |
| `POST` | `/api/auth/register` | Self-registration | **`OQ-4`** — may not exist at all |
| `GET` | `/api/auth/me` | Current identity and role | — |

Refresh-token transport is `SEC-1`. Under the recommendation it is an
`httpOnly` cookie scoped to `/api/auth/refresh`, which means it appears in no
request or response body — a property worth preserving in any documentation
example.

### Users

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/users` | List users (administrator) |
| `POST` | `/api/users` | Create user (administrator) |
| `GET` | `/api/users/{id}` | Retrieve user |
| `PATCH` | `/api/users/{id}` | Update profile, role, or status |

Whether role change and activation are the same endpoint as profile update, or
separate sub-resources, is undecided. Separate endpoints make authorization
clearer — "may change a role" is a different capability from "may edit a
name" — at the cost of more routes.

### Clients

| Method | Path | Purpose | Blocked by |
|---|---|---|---|
| `GET` | `/api/clients` | List, scoped to caller | — |
| `POST` | `/api/clients` | Create | `OQ-1`, `OQ-21` |
| `GET` | `/api/clients/{id}` | Retrieve, scoped | `SEC-9` |
| `PATCH` | `/api/clients/{id}` | Update, scoped | `OQ-1` |
| `PUT` | `/api/clients/{id}/advisor` | Assign advisor | `OQ-2` |

### Securities, accounts, transactions, portfolio

| Method | Path | Purpose | Blocked by |
|---|---|---|---|
| `GET` | `/api/securities` | List for selection | — |
| `POST` | `/api/securities` | Create | `OQ-13` |
| `GET` | `/api/clients/{id}/accounts` | Accounts for a client | — |
| `POST` | `/api/clients/{id}/accounts` | Open an account | `OQ-10` |
| `GET` | `/api/accounts/{id}/transactions` | History | — |
| `POST` | `/api/accounts/{id}/transactions` | Record BUY or SELL | `OQ-6`–`OQ-9` |
| `GET` | `/api/accounts/{id}/holdings` | Net holdings, derived from the ledger | `ARCH-15` settled |
| `GET` | `/api/accounts/{id}/portfolio` | Valuation and allocation | `OQ-15` |

Nesting account creation under a client (`/clients/{id}/accounts`) makes the
ownership predicate explicit in the path, which means the repository query has
the client identifier it needs for scoping without a second lookup.

---

## 6. Authorization behavior (Proposed)

Every endpoint above enforces, in order:

1. **Authenticated?** No → 401 `AUTHENTICATION_REQUIRED`.
2. **Role permits the capability?** No → 403 `FORBIDDEN`.
3. **Resource visible to this caller?** No → 404 `NOT_FOUND`.

Step 3 is enforced in the repository `WHERE` clause, not by a post-fetch check
(`system-architecture.md` §5). A post-fetch check means the row was already
loaded, and any code path that forgets the check returns it.

---

## 7. Open decisions owned here

| ID | Decision |
|---|---|
| `ARCH-11` | Identifier type: UUID or `BIGSERIAL`. UUID resists enumeration and allows client-side generation; `BIGSERIAL` is smaller, faster to index, and easier to read in logs. |
| `ARCH-12` | Are role changes and activation separate endpoints from profile update? |
| `ARCH-13` | Default and maximum `limit` for collections. |
| `ARCH-14` | Is `PATCH` partial-update semantics, or is `PUT` used for full replacement? |
