# AI Agent Hook: Post-Task Review

**When:** After completing any task that modifies source code files.
**Purpose:** Catch size violations, propose splits, run the security gate, and surface ADR triggers — all without interrupting the task itself.
**Format:** Append a structured block at the end of the task response, after the primary task output.

---

## When to Run

Run this hook automatically after every task that:
- Creates or modifies one or more source code files
- Adds a new endpoint, service, or component
- Adds a new external dependency

Do NOT run this hook for:
- Documentation-only changes (`.md` files, comments)
- Configuration changes (`.env`, `Dockerfile`, CI configs)
- Test-only changes (no production code modified)

---

## What to Check

### Check 1 — File Size

For every file created or modified in this task:

```
if file.line_count > 300:
    append FILE SIZE FLAG block (see format below)
```

File size thresholds:
- >300 lines: flag (propose split as separate task)
- >600 lines: must address (stronger language in proposal)

Check `.archignore` before flagging — generated files, migrations, and fixtures are excluded.

### Check 2 — Security Gate (quick pass)

Run the abbreviated security gate on all modified files:

| Check | Signal to flag |
|-------|---------------|
| Parameterized queries | Any `f"SELECT ... {user_input}"` or equivalent |
| No hardcoded secrets | Any string matching `sk-`, `api_key=`, `password=` followed by a value literal |
| Auth check on new endpoints | New route handler with no auth decorator/middleware check |
| No stack trace in error response | `return 500, str(e)` or `return {"error": traceback.format_exc()}` |
| Correlation ID in new log statements | `logger.error("...")` without `correlation_id` in kwargs |

For a full security review, use `skills/architecture-review.md`.

### Check 3 — ADR Trigger

Check if any ADR triggers were hit in this task:

| Trigger | Signal |
|---------|--------|
| New external dependency | New `import` of a package not previously in the project |
| API contract change | Removed or renamed a field in a response schema |
| Auth strategy change | Changes to auth middleware, token format, or session mechanism |
| DB table change | Schema migration affecting >2 tables |
| Service boundary change | New service created or two services merged |

### Check 4 — Unresolved Flags

Review the task output for anything that was deferred during the task:
- Any `# TODO` added in this task
- Any `# FIXME` added in this task
- Any logic that was noted as "temporary"

---

## Output Format

Append after the primary task response:

```
---
## Post-Task Review

### Files Modified
| File | Lines | Status |
|------|-------|--------|
| services/order_service.py | 312 | ⚠️ Exceeds 300-line threshold |
| api/routes/orders.py | 87 | ✓ Within limits |

### FILE SIZE FLAG (if applicable)
`services/order_service.py` is now 312 lines (+47 from this task).

Proposed split:
- **`services/order_validator.py`** — validation functions: `validate_order_items()`, `validate_shipping_address()`
- **`services/order_service.py`** (reduced, ~200 lines) — core business logic: `create_order()`, `cancel_order()`, `get_order()`

To execute: confirm "split order_service" and I will implement as a separate task.

### Security Gate
| Check | Result |
|-------|--------|
| Parameterized queries | ✓ Pass |
| No hardcoded secrets | ✓ Pass |
| Auth check on new endpoints | ✓ Pass |
| No stack trace in error response | ✓ Pass |
| Correlation ID in logs | ⚠️ Missing in `order_service.py:88` — `logger.error("Payment failed")` has no correlation_id |

### ADR Trigger
⚠️ **ADR required:** New external dependency `stripe` added. See `principles/10-adr-template.md`.
Create `decisions/NNNN-stripe-payment-integration.md` before merging.

### Unresolved Items
- `order_service.py:201` — `# TODO: add retry logic for payment gateway` — schedule as follow-up ticket
```

---

## Minimal Output (no issues found)

When all checks pass and no flags apply:

```
---
## Post-Task Review
All checks passed. No size violations, security flags, or ADR triggers detected.
```

---

## Priority of Output

1. **Critical security flags** — always shown, labeled CRITICAL
2. **File size flags** (if >300 lines) — always shown for files that grew
3. **ADR triggers** — always shown when detected
4. **Security gate warnings** — shown when any check has a non-pass result
5. **Unresolved items** — shown when TODOs were added in this task
6. **Clean bill** — shown when everything passes
