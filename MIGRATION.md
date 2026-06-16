# Adoption Path for Existing Codebases

These principles are designed for greenfield projects by default. Applying them to an existing codebase requires a phased approach — otherwise agents will either go on an unsolicited refactoring spree or generate constant violation noise.

---

## Compliance Tiers

### Tier 0 — Legacy (document violations, do not auto-fix)
**When to use:** Files that predate this principles adoption; high-coupling areas; untested modules.

Agent behavior in Tier 0:
- Detects violations and **documents them** (adds a comment or appends to a `VIOLATIONS.md` log)
- Does NOT auto-fix, auto-split, or auto-move anything
- Does NOT block the developer's work
- Reports violation count at end of task

Mark a directory as Tier 0 by adding `.tier0` file in it, or listing paths in `.archrc`:
```
# .archrc
tier0:
  - src/legacy/
  - src/old-api/
  - migrations/
```

### Tier 1 — Active Development (enforce on new and modified code only)
**When to use:** Modules under active development; files touched in the current PR.

Agent behavior in Tier 1:
- Applies all Tier 1 principles to **new code written** and **lines modified** in the current task
- Does NOT enforce on surrounding unchanged code in the same file
- Flags file-size violations at end of task (does not block)
- Runs security gate on the diff, not the whole file

This is the **default tier** for any code not explicitly marked Tier 0 or Tier 2.

### Tier 2 — Greenfield (full enforcement)
**When to use:** New projects; new modules created from scratch; code that has been fully refactored.

Agent behavior in Tier 2:
- Full enforcement of all Tier 1 principles
- File-size violations flagged immediately at end of task with split proposal
- ADR required for all trigger conditions
- Security gate on full module, not just diff

Mark a directory as Tier 2 by adding `.tier2` file in it or listing in `.archrc`.

---

## Phased Adoption Path

### Phase 1 — Audit (Week 1–2)
Run the architecture-review skill on each module:
```
skills/architecture-review.md
```
Output: violation inventory per file with severity (critical / major / minor).
Do NOT fix anything yet. Understand the landscape first.

### Phase 2 — Add Tests to Hotspots (Week 2–4)
For any file that:
- Has cyclomatic complexity > 10, OR
- Has no test coverage, OR
- Has been identified as a violation hotspot in Phase 1

Add characterization tests before touching the code. These tests capture current behavior (even if wrong) so refactoring has a safety net.

**Rule: No structural change to a Tier 0 file without test coverage.**

### Phase 3 — Enforce on New Code (Ongoing)
Mark all existing code as Tier 0. All new files and new modules start at Tier 1.
As modules get refactored and tested, promote them to Tier 1 or Tier 2.

This is the steady state for most teams. The legacy code shrinks gradually; the principles-compliant code grows.

### Phase 4 — Reduce Legacy Violations (Scheduled)
Schedule a quarterly "principles sprint":
- Pick the top 5 Tier 0 violations by frequency
- Add tests, refactor, promote to Tier 1
- Update `.archrc` accordingly

---

## Migration Mode

During an active platform migration (monolith → microservices, Python 2 → 3, legacy DB → new schema), apply these additional rules:

**Silent refactor defaults are suppressed for migration-tagged paths.**
Add to `.archrc`:
```
migration_freeze:
  - src/checkout/        # being strangled — do not auto-split
  - src/user-service/    # parallel-run in progress
```

In migration_freeze paths, agents:
- Do NOT auto-split files
- Do NOT move business logic silently
- Escalate on ANY change to a shared data contract (schema, API, event schema)
- Require rollback plan in any ADR touching these paths

### Required patterns during migration
- **Expand/Contract**: all schema and API changes must be backward-compatible with the N-1 app version
- **Strangler Fig**: wrap legacy behavior behind a new interface; route traffic incrementally; don't rewrite all at once
- **Anti-Corruption Layer**: translate between legacy and new domain models at the boundary; never let legacy types leak into new code

---

## Quick Checklist: Is This Codebase Ready for Tier 1?

- [ ] Core critical flows are covered by at least one E2E test (`qa/critical-flows.md`)
- [ ] High-risk modules (auth, payments, data migration) have unit or integration tests
- [ ] Secrets are in environment variables, not in code
- [ ] Database has migration files (not auto-create in production)
- [ ] At least one health endpoint exists (`/health`)

If fewer than 3 boxes are checked → start at Tier 0 everywhere and run Phase 1 first.
