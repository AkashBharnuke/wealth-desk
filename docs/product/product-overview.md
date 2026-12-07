# Product Overview — WealthDesk

**Owner:** `docs/product/` — business and user perspective. No implementation
detail. Technical design lives in `docs/architecture/`.

**Status key:** Confirmed = approved by project owner · Proposed = awaiting
approval · Unresolved = open question, blocks dependent work.

---

## 1. Purpose (Confirmed)

WealthDesk is a wealth management application inspired by investment portfolio
and advisory systems. It lets advisory firms record client investment accounts,
capture buy and sell activity, and present portfolio positions and valuations
to advisors and their clients.

### Project intent (Confirmed)

WealthDesk is a learning-oriented but production-minded application. Its
purpose is to simulate joining an engineering team and building a new
application from scratch, exercising:

project initialization and repository structure · requirements-driven
development · frontend and backend architecture · authentication and
authorization · database design and SQL · API development and integration ·
testing and debugging · Git workflows · Docker, Nginx and local deployment ·
production-oriented engineering decisions

It is explicitly **not** a throwaway demo or a generated portfolio project.
This intent is why the documentation separates Confirmed, Proposed and
Unresolved rather than filling gaps with plausible guesses: practising the
discipline is part of the objective.

---

## 2. Problem being solved (Proposed)

> **Proposed.** Derived from the domain, not stated in the brief. Needs
> confirmation, because it determines which outcomes matter and therefore
> which requirements are worth building.

Small advisory practices commonly track client holdings in spreadsheets, which
creates four problems:

1. **No access control.** A spreadsheet cannot stop one advisor from seeing
   another client portfolio, and cannot safely be shared with clients at all.
2. **No reliable history.** Edited cells overwrite the past, so there is no
   dependable record of what was transacted and when.
3. **Manual, error-prone valuation.** Positions and portfolio value are
   recomputed by hand, and arithmetic mistakes are silent.
4. **No client self-service.** Clients must ask their advisor for a statement
   rather than viewing their own holdings.

WealthDesk addresses these with role-scoped access, an append-oriented
transaction record, derived holdings, and a client-facing read-only view.

---

## 3. Target users (Confirmed)

Three initial user types, detailed in `user-roles-and-journeys.md`:

| User | Context |
|---|---|
| Administrator | Operates the platform for the firm. Manages users, roles, account status, and has access to all clients and portfolios. |
| Advisor | Manages a set of assigned clients, their investment accounts and transactions. Cannot reach clients assigned to other advisors. |
| Client | Views their own accounts, holdings and transaction history. Read-only. |

---

## 4. Product scope (Confirmed)

### In scope

| Area | Capability |
|---|---|
| Authentication | Registration where permitted, login, logout, password hashing, short-lived access tokens, opaque refresh tokens with rotation and revocation, expiration handling, protected APIs and routes, user activation and deactivation, concurrent-refresh handling |
| User management | User profiles, roles and permissions, account status, advisor assignments |
| Client management | Create and update clients, assign advisors, list and retrieve clients, access isolation |
| Investment management | Securities, investment accounts, BUY and SELL transactions, transaction history, holdings calculation |
| Portfolio | Net holdings, invested value, valuation using mock prices, allocation |

### Explicitly out of scope (Confirmed)

- Real brokerage integration.
- Actual financial transactions or money movement.
- Real market data feeds. Prices are mock data.

### Out of scope unless approved (Proposed)

Not in the brief, and each is a material scope increase. Listed so they are
rejected deliberately rather than assumed:

- Cash balances, deposits and withdrawals (see `OQ-10`).
- Multi-currency portfolios and FX conversion (`OQ-11`).
- Tax reporting, realized gain/loss statements, cost-basis tax lots beyond
  what `OQ-6` settles.
- Performance analytics over time (returns, benchmarks, time-weighted return).
- Document storage, statements, PDF generation.
- Notifications and email delivery.
- Mobile applications.
- Multi-tenancy across separate advisory firms.

---

## 5. Business workflows (Proposed)

Narrative only. Precise rules live in
`docs/specs/functional-specification.md`.

### W-1 · Onboarding a client

An administrator creates the advisor user. The advisor is assigned clients, or
creates a client record. Whether a client record can exist before the client
has login credentials is `OQ-1` — the single highest-impact open question,
because it changes how every ownership check resolves.

### W-2 · Opening an investment account

An advisor opens one or more investment accounts for an assigned client. An
account is the container that holds transactions and therefore positions.

### W-3 · Recording activity

An advisor records a BUY or SELL against an account, naming the security,
quantity, price and trade date. Whether a recorded transaction may later be
edited or deleted is `OQ-9`; financial systems normally forbid it and use
reversing entries instead.

### W-4 · Reviewing a portfolio

Advisor and client both open a portfolio view showing net holdings, invested
value, current valuation against mock prices, and allocation. The exact
formulas are `OQ-15`, because small definitional differences change the
numbers shown to users.

### W-5 · Offboarding

An administrator deactivates a user. Whether existing sessions end immediately
or expire naturally is `SEC-10`, and it carries a real architectural cost
either way.

---

## 6. Product requirements

See `requirements.md` for numbered product requirements (`PR-n`), each of which
traces forward to functional requirements and acceptance criteria.

## 7. Related documents

| Document | Purpose |
|---|---|
| `requirements.md` | Numbered product requirements |
| `user-roles-and-journeys.md` | Roles, responsibilities, journeys |
| `../specs/project-specification.md` | Open questions, decisions, risks |
| `../specs/functional-specification.md` | Precise functional behavior |
| `../architecture/system-architecture.md` | Technical design |
