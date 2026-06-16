# Skill: Detect Business Logic Leak

**Trigger:** User asks to check for business logic in the frontend, or agent detects a suspicious pattern while working on frontend code.
**Scope:** Analyze frontend files for business logic that belongs on the server.
**Output:** A structured report of what was found and what migration would require. NO autonomous code movement.

---

## Critical Rule

**This skill is REPORT-ONLY. Never move code from frontend to backend autonomously.**

The agent detects, describes, and estimates migration cost — then stops. The human decides whether and when to migrate.

Why: moving business logic requires:
- A new backend endpoint (API contract change → ADR trigger)
- Auth and authorization on the new endpoint
- Updating all frontend callers
- E2E test updates

This is not a refactor the agent should do without explicit instruction.

---

## Detection Patterns

When scanning frontend files, flag the following:

### Category A — Server-Side Authority Required (HIGH severity)
These patterns are not just bad practice — they create security or correctness bugs:

| Pattern | Example | Why it's wrong |
|---------|---------|----------------|
| Access control enforcement | `if (user.role === 'admin') showButton()` | Server must re-check on every action; client-only check is bypassable |
| Price / discount calculation | `const total = price * qty * discount` | Prices can be manipulated via browser DevTools |
| Financial eligibility | `if (balance >= amount) showWithdraw()` | Balance could be stale; server must enforce |
| Permission filtering | `items.filter(i => user.canSee(i))` | Server must filter; client receives only authorized data |
| Business rule enforcement | `if (orderAge > 24 * 60) disableCancel()` | Client clock can be manipulated; server owns this rule |

### Category B — Logic That Should Live in the Domain Layer (MEDIUM severity)
These are correctness and maintainability risks — the same rule exists in two places and will diverge:

| Pattern | Example | Why it's wrong |
|---------|---------|----------------|
| Duplicate validation | `if (email.includes('@'))` (same rule on backend) | Rules drift; one side gets updated, the other doesn't |
| Status transition logic | `if (status === 'pending' && paid) setStatus('confirmed')` | Domain state machine belongs in service layer |
| Complex business conditions | `if (tier >= 2 && loyaltyPoints > 500 && !suspended)` | Will diverge from server-side check |
| Data transformation with business meaning | `const vat = price * vatRate[country]` | Tax rates are domain knowledge, not formatting |

### Category C — Convenience Validation (OK to keep, no flag)
These patterns are acceptable on the frontend — they improve UX without replacing server authority:

- Required field check before form submit
- Length/format pre-check (email regex, phone format)
- Matching field validation (password confirm)
- Showing/hiding UI elements based on server-returned permissions (the permission came from server — displaying based on it is fine)

---

## Output Format

When the skill completes, produce this report:

```
## Business Logic Leak Report: [file or module name]

### Summary
[N findings across N categories. Severity breakdown: X critical, Y medium.]

### Findings

#### Category A — Server Authority Required (High)

**Finding 1:** Access control in frontend
- **Location:** `src/features/orders/OrderActions.tsx:47`
- **Code:** `{user.role === 'admin' && <DeleteButton />}`
- **Risk:** Admin check is bypassable via browser DevTools. Server must enforce on every DELETE request.
- **Migration required:**
  - Server: DELETE endpoint must verify `user.role === 'admin'` server-side (already exists? verify.)
  - Frontend: Remove conditional render based on role; show button to all; rely on 403 response to handle unauthorized attempt
  - Estimated effort: LOW (1–2 hours; server likely already enforces; frontend change only)

**Finding 2:** Price calculation on frontend
- **Location:** `src/features/cart/CartSummary.tsx:112–119`
- **Code:** `const total = items.reduce((s, i) => s + i.price * i.qty * discount, 0)`
- **Risk:** `discount` value and `price` can be manipulated. Financial calculation must be server-authoritative.
- **Migration required:**
  - Server: New endpoint `POST /api/v1/cart/calculate` → accepts item list → returns calculated total with breakdown
  - Frontend: Replace calculation with `useQuery` against new endpoint
  - Tests: E2E test for checkout total must be updated
  - Estimated effort: MEDIUM (4–8 hours; requires new endpoint + ADR)
  - **ADR required:** Yes (new API endpoint)

#### Category B — Duplicate Domain Logic (Medium)

**Finding 3:** Status transition logic duplicated
- **Location:** `src/features/orders/useOrderStatus.ts:23`
- **Code:** `if (order.status === 'pending' && order.paid) return 'confirmed'`
- **Risk:** Status machine duplicated from `services/order_service.py`. Will diverge on next update.
- **Migration required:**
  - Server: Verify `OrderService.resolve_status()` covers this case (it should already)
  - Frontend: Remove local calculation; use status field returned directly from API
  - Estimated effort: LOW (1 hour; delete frontend code, rely on server response)

### Not flagged (acceptable frontend logic)
- `src/features/auth/LoginForm.tsx` — email format validation: UX convenience only, server also validates ✓
- `src/components/OrderTable.tsx` — showing edit button based on `order.permissions.canEdit` from server response ✓

### Next Steps
1. [Finding 1] LOW effort — can be done in current sprint
2. [Finding 3] LOW effort — can be done in current sprint
3. [Finding 2] MEDIUM effort, ADR required — schedule as separate task

To proceed with any migration: confirm explicitly which finding(s) to address, and I will implement.
```

---

## Agent Rules for This Skill

1. Run the full detection scan before reporting anything
2. Classify every finding by category (A/B/C) and severity
3. For every Category A/B finding: estimate migration effort and list what it requires
4. For Category C patterns: note that they are acceptable (reassures the reader)
5. Do NOT write migration code unless the user explicitly confirms a specific finding
6. If a finding would require an ADR → call that out explicitly in the finding
