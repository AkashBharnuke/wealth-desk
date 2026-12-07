# User Roles and Journeys — WealthDesk

**Owner:** `docs/product/`. Describes roles and user experience from a business
perspective. Permission enforcement design is in
`../architecture/security/authentication-and-authorization.md`.

---

## 1. Roles (Confirmed)

Three initial roles. Whether a user may hold more than one role simultaneously
is `OQ-18`.

### 1.1 Administrator

Operates the platform on behalf of the firm.

| Can | Cannot |
|---|---|
| Manage users | — |
| Assign roles | — |
| Activate and deactivate accounts | — |
| View and manage all clients | — |
| Access all portfolio information | — |

Whether an administrator may **record transactions** is `OQ-19`. The brief
grants "access all portfolio information" (read) and lists transaction
recording only under Advisor. Segregation of duties argues for read-only;
practical administration argues for a correction path.

### 1.2 Advisor

Manages a defined set of assigned clients.

| Can | Cannot |
|---|---|
| Manage assigned clients | Access clients assigned to other advisors |
| Create and manage investment accounts for assigned clients | Manage users or roles |
| Record BUY and SELL transactions | Activate or deactivate accounts |
| View holdings and transaction history for assigned clients | — |

The isolation boundary is the defining property of this role. `PR-15` requires
that an advisor cannot even discover that another advisor clients exist.

### 1.3 Client

Views their own financial position. Read-only throughout.

| Can | Cannot |
|---|---|
| View their own investment accounts | Modify transactions |
| View their own holdings | Manage users |
| View their own transaction history | View any other client data |

Whether a client can update their own profile details is `OQ-20`.

---

## 2. Permission matrix (Proposed)

Derived from the brief. Each cell must be enforced by backend authorization,
never by hiding UI. `—` means no access.

| Capability | Administrator | Advisor | Client |
|---|---|---|---|
| Sign in / out | Yes | Yes | Yes |
| Create user | Yes | — | — |
| Assign role | Yes | — | — |
| Activate / deactivate user | Yes | — | — |
| List all clients | Yes | Assigned only | — |
| Create client | Yes | Assigned to self (`OQ-21`) | — |
| Update client | Yes | Assigned only | — |
| Assign advisor to client | Yes | — | — |
| Manage securities | Yes | `OQ-13` | — |
| Create investment account | Yes | Assigned clients only | — |
| Record BUY / SELL | `OQ-19` | Assigned clients only | — |
| View transaction history | All | Assigned clients only | Own only |
| View holdings and portfolio | All | Assigned clients only | Own only |

---

## 3. User journeys (Proposed)

Narrative experience. Exact behavior and error cases belong to
`../specs/functional-specification.md`.

### J-1 · Administrator onboards an advisor

1. Administrator signs in and opens user management.
2. Creates a user, assigns the Advisor role, sets the account active.
3. The new advisor receives credentials.

Credential delivery is undefined — `OQ-22`. Options: an administrator-set
initial password, or an invitation flow. An invitation flow adds email
delivery, which §4 of `product-overview.md` lists as out of scope unless
approved. The product therefore likely needs the administrator-set password
path, including whether a first-login password change is forced.

### J-2 · Administrator assigns a client to an advisor

1. Administrator opens the client list, which shows all clients.
2. Selects a client and assigns an advisor.
3. The client immediately appears in that advisor client list, and disappears
   from the previous advisor list if reassigned.

Whether the previous advisor retains visibility of history they recorded is
`OQ-3`.

### J-3 · Advisor records a purchase

1. Advisor signs in and sees only assigned clients.
2. Opens a client, selects an investment account.
3. Records a BUY: security, quantity, price, trade date.
4. The transaction appears in history, and holdings update to reflect it.

Whether the advisor must confirm funding (a cash balance) is `OQ-10`.

### J-4 · Advisor records a sale

Same as `J-3`, with SELL. The product expectation is that selling more than is
held is rejected with a clear message rather than silently accepted
(`OQ-8`, `BR` rules to follow in the functional specification).

### J-5 · Client reviews their portfolio

1. Client signs in and lands on their portfolio.
2. Sees accounts, net holdings per security, invested value, current value and
   allocation.
3. Opens transaction history and reads it. No editing controls appear anywhere.

### J-6 · Session continues across tabs

A client has the portfolio open in two tabs. The short-lived access token
expires. Both tabs attempt to continue working. The product expectation is that
the user notices nothing. `SEC-5` covers the mechanism, and this journey is
the reason the brief calls out concurrent refresh explicitly.

### J-7 · Administrator deactivates a user

1. Administrator deactivates the account.
2. The user can no longer sign in.
3. Whether a session already open stops working immediately is `SEC-10`.

---

## 4. Journey-to-requirement traceability

| Journey | Product requirements |
|---|---|
| `J-1` | `PR-7` |
| `J-2` | `PR-9` |
| `J-3` | `PR-12`, `PR-13` |
| `J-4` | `PR-13`, `PR-23` |
| `J-5` | `PR-16`, `PR-19`, `PR-20`, `PR-21` |
| `J-6` | `PR-3`, `PR-4` |
| `J-7` | `PR-6`, `PR-7` |
