# Skill: Architecture Review

**Trigger:** User asks for a code review, architecture review, or module evaluation.
**Scope:** Evaluate a module, file, PR diff, or set of files against Tier 1 principles and relevant Tier 2 reference files.
**Output:** Structured report with severity-classified findings and concrete recommendations.

---

## How to Run This Skill

When invoked, the agent:
1. Identifies the scope (single file, module, PR diff)
2. Loads relevant Tier 2 principles based on what the code contains
3. Evaluates against each applicable principle
4. Produces the structured report below

**Do not ask for permission to start.** Begin the review immediately when the skill is triggered.

---

## Review Checklist

### Layer 1 — Code & File Hygiene (`principles/05-file-size-rules.md`)
- [ ] Each function nameable with ONE verb-noun pair?
- [ ] Logic functions: ≤30 lines? (if 30–50: warn; if >50: flag)
- [ ] UI components: ≤80 lines? (if 80–150: warn; if >150: flag)
- [ ] File: ≤300 lines? (if >300: flag for split at end of review)
- [ ] Nesting depth ≤3?
- [ ] Function parameters ≤4?

### Layer 2 — Error Handling (`principles/12-error-handling.md`)
- [ ] No bare catch blocks that swallow exceptions silently?
- [ ] Error responses include correlation_id?
- [ ] No stack traces, SQL, or internal paths in error responses?
- [ ] External calls have explicit timeouts?
- [ ] Transient errors have retry logic (or is retry justifiably absent)?

### Layer 3 — Observability (`principles/11-observability.md`)
- [ ] Log statements are structured (not bare print/console.log)?
- [ ] correlation_id included in log context?
- [ ] No passwords, tokens, or PII in log output?
- [ ] New service/worker has /health and /ready endpoints?

### Layer 4 — Business Logic Placement (`principles/06-backend-business-logic.md`)
- [ ] No auth/access-control logic in frontend files?
- [ ] No pricing, discount, or financial calculations in frontend?
- [ ] No permission filtering on client side only?
- [ ] Domain validation happens server-side (not only client-side)?

### Layer 5 — Security (`principles/09-security-checklist.md`)
- [ ] All queries parameterized (no string interpolation with user input)?
- [ ] No secrets or API keys in source code?
- [ ] Rate limiting on new auth or public write endpoints?
- [ ] New external dependencies: justified, licensed, not vulnerable?

### Layer 6 — Data Integrity (`principles/07-validation-data-integrity.md`)
- [ ] Schema validation at all external boundaries?
- [ ] User input not passed directly as database query operators?
- [ ] Schema changes follow expand/contract?

### Layer 7 — Architecture Layer Violations (`principles/04-layered-backend.md`)
- [ ] No infrastructure imports in domain/service layer?
- [ ] No direct DB access from entrypoint (route handler)?
- [ ] External API calls in infrastructure layer, not service layer?

### ADR Trigger Check (`principles/10-adr-template.md`)
- [ ] Does this change introduce a new external dependency? → ADR required
- [ ] Does this change modify the API contract in a breaking way? → ADR required
- [ ] Does this change affect more than 2 DB tables? → ADR required

---

## Output Format

```
## Architecture Review: [File / Module / PR Title]

### Summary
[1-2 sentence overall assessment]

### Findings

#### CRITICAL (must fix before merge)
| # | Location | Principle | Issue | Recommendation |
|---|----------|-----------|-------|----------------|
| 1 | file.py:42 | Error Handling | Bare except swallows DatabaseError silently | Add logging with correlation_id; re-raise or convert to InfrastructureError |

#### HIGH (should fix before merge)
| # | Location | Principle | Issue | Recommendation |
|---|----------|-----------|-------|----------------|

#### MEDIUM (fix in follow-up ticket)
| # | Location | Principle | Issue | Recommendation |
|---|----------|-----------|-------|----------------|

#### LOW / OBSERVATIONS (backlog or informational)
| # | Location | Principle | Issue | Recommendation |
|---|----------|-----------|-------|----------------|

### ADR Required?
[Yes / No. If yes: which trigger condition applies and what the ADR should address.]

### File Size Flag (if applicable)
[File X is N lines. Proposed split: [Module A — responsibility], [Module B — responsibility]. Confirm to execute as a separate task.]

### Verdict
[ ] APPROVED — no blocking findings
[ ] APPROVED WITH CONDITIONS — fix CRITICAL items listed above
[ ] BLOCKED — critical issues require resolution before merge
```

---

## Severity Guide

| Severity | Definition | Merge policy |
|----------|------------|--------------|
| **Critical** | Security vulnerability, data loss risk, production outage risk | Block merge |
| **High** | Violates a Tier 1 principle; will likely cause a bug or incident | Should fix before merge |
| **Medium** | Violates a Tier 2 principle; technical debt that compounds over time | Fix in next sprint |
| **Low** | Style preference, minor smell, informational observation | Backlog |
