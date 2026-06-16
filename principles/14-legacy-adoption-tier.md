# Legacy Adoption Tier

**Constraint:** Applying full enforcement to a legacy codebase from day one generates hundreds of violations, creates analysis paralysis, and gets the entire framework disabled or ignored.
**Business Benefit:** Teams can adopt architecture principles incrementally without stopping feature delivery. New code is clean from day one; legacy code is improved opportunistically.
**Impact:** Every codebase has a declared compliance tier. Agents behave differently based on the tier — not differently based on their own judgment.
**Pain Point:** A linter enabled on a legacy project that generates 3,000 warnings on day one; a team that disables all automated checks because they're "too noisy"; an agent that refuses to write any code until all pre-existing violations in a file are resolved first.

---

## The Three Compliance Tiers

### Tier 0 — Observe Only

**When to use:** Legacy codebase with widespread existing violations. Team is not yet ready to enforce standards. Used during the Audit phase of adoption.

**Agent behavior:**
- Complete the requested task
- Note observed violations in post-task output (do not fix them)
- Do NOT block on pre-existing violations
- Do NOT auto-refactor code outside the scope of the current change

**What the agent reports:**
```
[TIER 0 OBSERVATION]
File: services/legacy/order_processor.py
- 3 functions exceed 50-line limit (not modified in this task)
- Nesting depth of 5 detected in process_order() (not modified in this task)
- No correlation_id propagation detected
These are logged for tracking. No action taken.
```

**How to declare Tier 0:**
```yaml
# .archrc
compliance_tier: 0
```

---

### Tier 1 — Enforce on Modified Code Only

**When to use:** Active development continues while legacy debt is being reduced. The "Boy Scout Rule" — leave code cleaner than you found it, but only the code you touched.

**Agent behavior:**
- Apply all Tier 1 principles to **any code the agent adds or modifies**
- Do NOT enforce on pre-existing code in the same file that was not part of the change
- Flag (do not fix) pre-existing violations that are adjacent to the change
- Treat structural changes to untested legacy code as an escalation trigger

**Principles enforced on modified code:**
1. Structured error handling (no silent catch blocks in new code)
2. Parameterized queries (no string interpolation in new SQL)
3. Correlation ID in new log statements
4. Function size: apply warn@30/justify@50 to new functions
5. No new hardcoded secrets

**Principles NOT enforced on pre-existing code:**
- Pre-existing function size violations
- Pre-existing nesting depth
- Pre-existing missing health endpoints

**How to declare Tier 1:**
```yaml
# .archrc
compliance_tier: 1
```

This is the **recommended starting point** for any team adopting these principles on an existing codebase.

---

### Tier 2 — Full Enforcement

**When to use:** New greenfield projects, or legacy projects that have completed the four-phase adoption path and have resolved critical violations.

**Agent behavior:**
- Apply all principles to all code, including pre-existing code in files the agent modifies
- File size violations in any touched file → flag end-of-task split proposal
- Pre-existing violations in touched files → report and propose fix (not silently execute)

**How to declare Tier 2:**
```yaml
# .archrc
compliance_tier: 2
```

---

## The Four-Phase Adoption Path

### Phase 1 — Audit (2–4 weeks)

**Goal:** Understand the scope of violations before enforcing anything.

1. Set `.archrc` to `compliance_tier: 0`
2. Run automated scan (file size, nesting depth, import violations, secrets):
   ```bash
   # Example with existing tools
   find . -name "*.py" | xargs wc -l | sort -rn | head -20  # largest files
   grep -r "except:" . --include="*.py" | wc -l             # bare except count
   gitleaks detect --source .                                 # secret scan
   ```
3. Produce a violation inventory: file path, violation type, severity
4. Categorize by risk: **High** (auth, payments, PII) · **Medium** (service layer) · **Low** (utilities, tests)
5. Output: `VIOLATIONS.md` at project root listing the top 20 most critical files

### Phase 2 — Add Tests to High-Risk Code (4–8 weeks)

**Goal:** Get test coverage on the code most likely to break during refactoring.

Before enforcing principles in high-risk files, verify test coverage:
- Auth/session management modules → ≥80% branch coverage
- Payment processing → ≥80% branch coverage
- Data migration scripts → full E2E test or integration test
- Any file the team plans to refactor in Phase 3 → at minimum a smoke test

**Rule:** An agent must not refactor untested code in a legacy Tier 0 or Tier 1 codebase. Flag and stop.

### Phase 3 — Enforce on New and Modified Code (ongoing)

**Goal:** Stop the bleeding. No new debt accumulates.

1. Upgrade `.archrc` to `compliance_tier: 1`
2. From this point: all new functions, endpoints, and services follow Tier 1 principles
3. Address violations opportunistically when modifying a file
4. Track violation count weekly — the goal is a declining trend, not elimination by a date

### Phase 4 — Reduce Legacy Violations (ongoing, no deadline)

**Goal:** Shrink the legacy violation surface over time.

Work through `VIOLATIONS.md` from highest-risk to lowest:
- Refactor high-risk files with test coverage first
- Extract bloated functions during feature work, not as standalone tasks
- Upgrade `.archrc` to `compliance_tier: 2` when VIOLATIONS.md has no High or Medium items remaining

---

## Declaring Tier Exceptions

Some files in a Tier 1 or Tier 2 project may need permanent exception:

```yaml
# .archrc
compliance_tier: 1
tier0_paths:
  - "legacy/old_billing/"          # Under active strangler-fig migration
  - "integrations/third-party-sdk/" # Cannot modify (external)
  - "db/migrations/"               # Generated, not authored
```

**When to use a tier exception:**
- Actively being replaced via strangler-fig (see `principles/13-evolutionary-architecture.md`)
- Generated code (ORMs, protocol buffers, OpenAPI clients)
- Third-party code vendored for unavoidable reasons

**When NOT to use a tier exception:**
- "We'll fix it later" — that's what Phase 4 is for
- "It's too hard to refactor" — escalate and get a fix scheduled

---

## `.archrc` Full Reference

```yaml
# .archrc — architecture compliance configuration
compliance_tier: 1          # 0, 1, or 2

migration_mode: false        # true during active platform migrations
migration_freeze_paths:      # paths where agents suppress silent refactors
  - "legacy/"

tier0_paths:                 # paths with permanent Tier 0 exception
  - "db/migrations/"
  - "*.generated.*"

# Thresholds (override project defaults)
thresholds:
  function_lines_warn: 30    # logic/hooks
  function_lines_hard: 50
  component_lines_warn: 80   # UI components
  component_lines_hard: 150
  file_lines_flag: 300
  file_lines_must_address: 600
  nesting_max: 3
  params_max: 4
```

---

## Issueing MIGRATION.md at Project Root

When a codebase begins Phase 1, create `MIGRATION.md` at the project root:

```markdown
# Architecture Compliance Migration

**Current Tier:** 0 (Audit)
**Target Tier:** 1
**Started:** YYYY-MM-DD
**Owner:** [name or team]

## Phase Status
- [x] Phase 1 — Audit complete (VIOLATIONS.md generated YYYY-MM-DD)
- [ ] Phase 2 — Test coverage on high-risk files
- [ ] Phase 3 — compliance_tier: 1 active
- [ ] Phase 4 — Violation reduction in progress

## Top Violations (from VIOLATIONS.md)
| File | Violation | Severity | Owner | Target |
|------|-----------|----------|-------|--------|
| services/billing.py | 847 lines, 0% test coverage | High | TBD | Q3 |
| api/legacy_router.py | 12-level nesting | High | TBD | Q3 |

## Changelog
- YYYY-MM-DD: Audit completed, 47 violations found
```

---

## Agent Rules

- When `.archrc` is not present → treat as `compliance_tier: 1` (default to Boy Scout Rule)
- When `compliance_tier: 0` → complete the task, append a TIER 0 OBSERVATION block, never block on pre-existing violations
- When `compliance_tier: 1` → enforce principles only on added/modified code; flag (do not fix) adjacent pre-existing violations
- When `compliance_tier: 2` → enforce on all code in touched files; propose (do not auto-execute) fixes for pre-existing violations
- When asked to refactor untested legacy code → escalate; do not proceed autonomously in any tier
- When creating a new project → default to `compliance_tier: 2` and do NOT create a VIOLATIONS.md
