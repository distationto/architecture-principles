# Skill: Code Smell Detector

**Trigger:** User asks for a smell check, asks "what's wrong with this code", or asks agent to review before a refactor.
**Scope:** Detect and classify violations in a file or module. No fixes applied during this skill — findings only.
**Output:** Classified smell report with severity and recommended next action for each finding.

---

## Smell Catalogue

Run all applicable categories for the code being reviewed.

### Category 1 — Structural Smells

| Smell | Signal | Severity |
|-------|--------|----------|
| **God Function** | Function does more than one thing; cannot be named with one verb-noun pair | High |
| **God File / God Class** | File >300 lines; class with >10 methods across multiple responsibilities | High |
| **Deep Nesting** | Nesting depth >3 (if/for/try blocks stacked) | Medium |
| **Long Parameter List** | Function with >4 parameters | Medium |
| **Feature Envy** | Function uses data/methods from another module more than its own | Medium |
| **Data Clump** | Same 3+ parameters always passed together (should be a struct/object) | Low |
| **Primitive Obsession** | `user_id: str` passed everywhere instead of `UserId` value object | Low |
| **Dead Code** | Unreachable code, commented-out code blocks, unused imports | Low |

### Category 2 — Error Handling Smells

| Smell | Signal | Severity |
|-------|--------|----------|
| **Silent Catch** | `except: pass` or `catch (e) {}` with no log or re-raise | Critical |
| **Exception Swallowing** | Catch logs the error but continues as if nothing happened when it should abort | High |
| **Bare Exception** | `except Exception` or `catch (Error)` when a specific error type should be caught | Medium |
| **Missing Timeout** | External call (HTTP, DB, queue) with no timeout set | High |
| **Error Detail Leak** | Error response includes stack trace, SQL, or internal path | Critical |
| **No Correlation ID** | Error logged without correlation_id in context | Medium |

### Category 3 — Security Smells

| Smell | Signal | Severity |
|-------|--------|----------|
| **SQL Injection Risk** | User input concatenated into SQL string | Critical |
| **Hardcoded Secret** | API key, password, token literal in source code | Critical |
| **Missing Auth Check** | Endpoint modifies data without verifying session/token | Critical |
| **Frontend-Only Auth** | Permission check only in client code with no server enforcement | High |
| **Wildcard CORS** | `Access-Control-Allow-Origin: *` with credentials | High |
| **Missing Rate Limit** | Auth endpoint or public write endpoint without rate limiting | High |
| **Token in localStorage** | Auth or refresh token stored in `localStorage` | High |
| **XSS Vector** | `dangerouslySetInnerHTML`, `v-html`, `innerHTML` with unsanitized content | Critical |

### Category 4 — Observability Smells

| Smell | Signal | Severity |
|-------|--------|----------|
| **Free-text Log** | `print("error")` or `console.log("something happened")` | Medium |
| **PII in Log** | Email, name, phone, SSN, token logged directly | High |
| **Missing Correlation ID** | Log statement without correlation_id | Medium |
| **Always-200 Health** | `/health` endpoint returns 200 regardless of DB state | High |
| **No Health Endpoint** | Service has no `/health` or `/ready` endpoint | Medium |

### Category 5 — Architecture Smells

| Smell | Signal | Severity |
|-------|--------|----------|
| **Layer Violation** | Route handler imports DB model directly (skips service layer) | High |
| **Cross-Service DB Access** | Service A queries Service B's tables directly | High |
| **Circular Dependency** | Module A imports B, B imports A | High |
| **Business Logic in Frontend** | See `skills/detect-business-logic-leak.md` for full list | High |
| **Domain Logic in Infrastructure** | Business rules inside a repository or DB migration | Medium |
| **Missing ACL** | External API response used directly in domain model without translation | Medium |

### Category 6 — Testing Smells

| Smell | Signal | Severity |
|-------|--------|----------|
| **No Tests on High-Risk Code** | Auth, payments, or data migration with zero test coverage | Critical |
| **Test That Only Tests Mocks** | Test passes even when production logic is wrong because mocks are too permissive | High |
| **Happy-Path-Only Tests** | No tests for error states, edge cases, or boundary values | Medium |
| **Deleted Test** | A test was removed without explanation | High |
| **Disabled Test** | `.skip` or `@pytest.mark.skip` with no expiry date or reason | Medium |

---

## Output Format

```
## Code Smell Report: [file or module]

### Summary
[N smells detected: X critical, Y high, Z medium, W low]

### Findings

| # | Smell | Category | Location | Severity | Recommended Action |
|---|-------|----------|----------|----------|--------------------|
| 1 | Silent Catch | Error Handling | orders.py:88 | CRITICAL | Add `logger.error(e, correlation_id=ctx.id); raise` |
| 2 | SQL Injection Risk | Security | search.py:44 | CRITICAL | Replace string concat with parameterized query |
| 3 | God Function | Structural | orders.py:22 | HIGH | `process_order` has 4 responsibilities; split (use refactor-bloated-file skill) |
| 4 | Free-text Log | Observability | orders.py:71 | MEDIUM | Replace `print()` with structured logger |
| 5 | Data Clump | Structural | orders.py:55 | LOW | `(user_id, order_id, session_id)` always passed together — consider `RequestContext` |

### Critical Findings (detail)

**#1 — Silent Catch at orders.py:88**
```python
# Current (wrong):
try:
    db.commit()
except Exception:
    pass
```
```python
# Corrected:
try:
    db.commit()
except DatabaseError as e:
    logger.error("DB commit failed", extra={"correlation_id": ctx.id, "error": str(e)})
    raise InfrastructureError("Order persistence failed") from e
```

### Recommended Priority
1. Fix CRITICAL findings immediately (block merge if in a PR)
2. HIGH findings: schedule for this sprint
3. MEDIUM/LOW: add to backlog

### No autonomous fixes will be applied.
To fix any finding: confirm item number(s) and I will implement.
```

---

## Agent Rules

1. Run all applicable categories — do not skip categories because the file "looks fine"
2. Report ALL findings, even if they seem obvious
3. For Critical findings: always include the corrected code snippet in the detail section
4. Never apply fixes during this skill — findings only, wait for explicit instruction
5. If findings include a file-size smell (God File): append a split proposal using the `refactor-bloated-file` skill format
