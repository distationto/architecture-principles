# Backend-Owned Business Logic

**Constraint:** Frontend code is publicly visible; business rules executed there can be bypassed, forked, or exploited. The server is the only trusted enforcement point.
**Business Benefit:** Security, consistency, and auditability of business decisions. A single source of truth for rules that affect data, money, or access.
**Impact:** Any decision that affects stored data, user authorization, pricing, or domain invariants is made on the server.
**Pain Point:** A pricing discount calculated in a React component; an `if (user.role === 'admin')` in a Vue store that controls what data is fetched; a validation rule enforced only in a form that doesn't exist on mobile.

---

## Boundary Definition

### Server Owns (always, no exceptions)
- **Authorization decisions** — which user can see, create, update, or delete which data
- **Access control** — role checks, permission checks, tenant isolation
- **Domain validation** — the real rules (not UX feedback): "a subscription cannot have 0 seats", "a payment amount must be positive"
- **Pricing, discounts, tax calculations** — any number that affects money
- **Data filtering based on user context** — which records a user is allowed to receive
- **Rate limiting and abuse controls**
- **Secret-dependent operations** — anything requiring an API key, signing secret, or private key
- **Audit-trail events** — what happened, when, by whom

### Client Owns (legitimate, and must stay on client)
- **Optimistic updates** — show the user the expected result before server confirms
- **UX convenience validation** — show "email must contain @" before submitting (server re-validates)
- **Client-side derived state** — `totalItems = cart.reduce(...)` for display only
- **Pagination cursor management** — tracking which page the user is on
- **Form state** — controlled inputs, touched/dirty/error state
- **Loading, error, and empty state management**
- **Display formatting** — format a currency number, pluralize a label, convert UTC to local time for display
- **Routing and navigation decisions** based on data already received from the server
- **Client-side cache management** — React Query, SWR, Apollo cache invalidation logic

---

## Enforcement Chain

### 1. Code Review Checklist Item
> "Does any frontend file contain access control logic (`if user.role`), pricing calculations, domain validation rules, or direct filtering of sensitive data?"

If yes → block PR. This logic belongs on the server.

### 2. Folder Convention
```
backend/
  services/     ← business logic lives here
  domain/       ← domain models and rules
  routers/      ← thin handlers only

frontend/
  api/           ← the only folder that talks to the backend
  hooks/         ← data fetching hooks (server state)
  components/    ← UI only; no business rules
  store/         ← client-side UI state only
```

Frontend files in `api/` may make HTTP requests. No other frontend folder imports from `backend/services/` or `backend/domain/`.

### 3. ESLint / Linting Rule
```json
// .eslintrc — example for TS/JS projects
"no-restricted-imports": ["error", {
    "patterns": [{
        "group": ["*/domain/*", "*/services/*"],
        "message": "Domain and service modules are backend-only. Use the api/ layer instead."
    }]
}]
```

### 4. Architecture Fitness Function
Automated test that asserts frontend modules have zero imports from backend domain/service layers.
Run in CI on every PR.

---

## Violation Patterns (what agents must detect and report)

```
// ❌ Access control in frontend
if (user.role === 'admin') { showDeleteButton() }
// → server must control what data is returned; button visibility follows data, not role

// ❌ Pricing in frontend
const total = items.reduce((sum, item) => sum + item.price * item.quantity, 0)
const discounted = total * (1 - user.loyaltyDiscount)
// → server must calculate and return the final price

// ❌ Domain validation only on frontend
if (form.seats < 1) showError("Seats must be at least 1")
// → server must also validate; frontend check is UX convenience only

// ❌ Data filtering in frontend
const myOrders = allOrders.filter(o => o.userId === currentUser.id)
// → server must filter and return only authorized data

// ❌ Duplicated validation schema in both frontend and backend
// If the same rule exists in two places, the backend version is authoritative;
// the frontend version is redundant and will drift
```

---

## What Agents Do

**Detect:** When editing or reviewing frontend files, flag any of the violation patterns above.

**Report using `skills/detect-business-logic-leak.md`:**
- What was found (file, line, pattern type)
- Why it's a boundary violation
- What a migration would require (new API endpoint? auth check? data contract change?)

**Stop.** No autonomous action. The developer decides whether and when to migrate.

**Do NOT:**
- Silently move logic to the backend during the current task
- Create new backend endpoints without explicit request
- Modify API contracts to accommodate the migration
