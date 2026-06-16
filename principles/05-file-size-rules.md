# File & Function Size Rules

**Constraint:** Large files and functions exceed working memory, making bugs harder to find and changes riskier.
**Business Benefit:** Code that fits in one screen reduces review time, onboarding time, and bug introduction rate.
**Impact:** Every function has a single, nameable purpose. Every file has a single, nameable responsibility.
**Pain Point:** A function named `processUserData`; a file with both API handlers and database schema definitions; 500-line files where a bug could be anywhere.

---

## Two-Tier Size Limits

### Logic Functions, Hooks, Methods
| Threshold | Action |
|-----------|--------|
| Approaching 30 lines | Consider extraction |
| 30–50 lines | Soft warning — document why it must be this size |
| > 50 lines | Required justification — agent flags for human review |

### UI Components (React, Vue, Svelte, etc.)
| Threshold | Action |
|-----------|--------|
| Approaching 80 lines | Consider extraction |
| 80–150 lines | Soft warning — document why it must be this size |
| > 150 lines | Required justification — agent flags for human review |

### Files
| Threshold | Action |
|-----------|--------|
| ≤ 300 lines | Green zone |
| > 300 lines | Agent flags at end of task; proposes split as a separate task |
| > 600 lines | Hard flag — must be addressed before merging |

### Additional Structural Limits
- **Nesting depth:** ≤ 3 levels. Deeper → flatten with early returns or extract helper
- **Function parameters:** ≤ 4. More → introduce a parameter object/struct
- **Class/module methods:** ≤ 10 public methods. More → consider splitting responsibilities

---

## Primary Cohesion Test (more important than line count)

**Can you name this function with ONE verb-noun pair that accurately describes ALL of it?**

- `calculateOrderTotal` ✅ — one thing
- `validateAndSaveUser` ❌ — two things ("and" is the signal)
- `processData` ❌ — too vague; reveals the function doesn't have a single, clear responsibility

If the answer is NO → split the function, regardless of line count.
If the answer is YES → line count alone does NOT trigger extraction.

A 45-line function that does exactly one thing and is clearly named is better than three 15-line functions with leaky abstractions.

---

## Bloat Signals (detect these)

| Signal | Meaning |
|--------|---------|
| Function name contains "and", "or", "also" | Multiple responsibilities |
| Comment block explaining WHAT the code does (not WHY) | Function needs a better name or split |
| Nesting > 3 levels deep | Logic can be flattened |
| `if/else` chains > 5 branches | Consider polymorphism or a strategy map |
| Function > 5 parameters | Introduce a parameter object |
| File with both route definitions and business logic | Layer violation — see `principles/04-layered-backend.md` |
| File imports from more than 8 different modules | Possible god file |

---

## Decomposition Patterns

### Extract Function (within same file — safe, silent default)
When a cohesive sub-operation can be named independently.
```
// Before
function processOrder(order) {
    // 15 lines: validate items
    // 20 lines: calculate totals
    // 15 lines: apply discounts
}

// After
function processOrder(order) {
    validateItems(order.items)
    const total = calculateTotal(order.items)
    return applyDiscounts(total, order.discountCode)
}
```

### Extract Module (cross-file — requires end-of-task flag, not silent)
When a file contains multiple distinct responsibilities that could each have their own file.
Agent proposes boundaries, waits for confirmation.

### Extract Interface
When multiple implementations share the same contract. Extracts the interface to a separate file; implementations import it.

### Facade Pattern
When a complex subsystem needs a simplified entry point. Reduces the API surface that callers depend on.

---

## What Agents Must NOT Do

- Do NOT split a file mid-task. Complete the primary task, then append a split proposal.
- Do NOT extract a function cross-file without human confirmation.
- Do NOT extract for the sake of meeting a line count if the result would have a worse name than the original.
- Do NOT treat generated files, migration files, fixtures, or OpenAPI specs as violations — they have different size constraints.

---

## Split Proposal Format (append at end of task)

```
---
[FILE SIZE FLAG]
File: src/services/order-service.ts — 347 lines (threshold: 300)
Proposed split:
  → src/services/order-validation.ts  (lines 1–95: input validation logic)
  → src/services/order-pricing.ts     (lines 96–210: pricing and discount calculations)
  → src/services/order-service.ts     (lines 211–347: remaining orchestration, ~137 lines)
To execute as a separate task — confirm.
---
```
