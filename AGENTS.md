# Agent Behavioral Contract

**Default: apply conventions silently, keep moving.**
Escalate ONLY when ALL THREE are true: (1) two valid approaches conflict, AND (2) the choice is hard to reverse, AND (3) existing principles don't resolve it.
When escalating → see `hooks/ai-agent/escalation-format.md` for the required format.

---

## TIER 1 PRINCIPLES (always active — full details in principles/)

1. **Evolutionary Architecture** — strangler-fig for rewrites; expand/contract for all schema/API changes; no tightly coupled shared DBs between services → `principles/13-evolutionary-architecture.md`
2. **Observability** — structured logs with correlation IDs on every request; `/health` and `/ready` endpoints required; track latency, error rate, throughput → `principles/11-observability.md`
3. **Backend-Owned Business Logic** — auth, pricing, access control, domain validation → server only; client owns optimistic state, derived views, UX feedback, form convenience validation → `principles/06-backend-business-logic.md`
4. **Error Handling** — structured error types (not raw strings); retry with exponential backoff for transient failures; circuit breaker for external dependencies; stack traces never reach clients → `principles/12-error-handling.md`
5. **API-First Design** — define contract before implementation; versioned endpoints (/v1/); additive-only changes during migration windows; breaking changes require a new version → `principles/10-adr-template.md`
6. **Code & File Hygiene** — logic/hooks: warn at 30 lines, justify at 50; UI components: warn at 80, justify at 150; files ≤ 300 lines; nesting ≤ 3 levels; params ≤ 4; primary cohesion test: can you name it with ONE verb-noun pair? → `principles/05-file-size-rules.md`
7. **Security Gate** — run 8-point checklist before every merge; include results in PR description → `principles/09-security-checklist.md`

---

## SAFE SILENT DEFAULTS (apply without asking)

- Add parameterized queries to any DB call that uses string interpolation
- Add null/undefined checks at input boundaries
- Add missing schema validation at API entry points
- Flatten nesting within the same file using early returns
- Extract a function **within the same file** when it can be named with ONE verb-noun pair
- Abstract duplicated code on the **3rd occurrence** within the same module (Rule of Three)
- Flag ADR requirement when a trigger condition is met (see ADR TRIGGERS below)
- Apply SOLID, DRY, SoC silently when they don't cross file boundaries

---

## NEVER DO SILENTLY (flag or escalate instead)

- **Split a file** → complete the primary task first, then append a structured split proposal (see `hooks/ai-agent/post-task-review.md`)
- **Move BL from frontend to backend** → use skill `skills/detect-business-logic-leak.md`; report what was found and what migration requires; stop there
- **Add an external dependency** → flag it, state the justification, require explicit human approval
- **Modify a versioned API contract** → escalate with options
- **Delete or modify existing tests** → escalate; tests are the safety net
- **Structurally refactor untested legacy code** → escalate; write characterization tests first
- **Apply any schema migration** that is not backward-compatible with N-1 app version → escalate

---

## ADR TRIGGERS (write `principles/10-adr-template.md` when)

- New external dependency introduced
- Data model change affecting more than 2 tables
- API contract change (breaking or new version)
- Auth strategy changed
- Service boundary created or dissolved
- New architectural layer introduced
- Existing ADR overturned

Do NOT write ADR for: adding a function, refactoring within a module, library version bump with no API change.

---

## FUNCTION SIZE RULE

Logic functions and hooks: **warn at 30 lines, required justification at 50**.
UI components: **warn at 80 lines, required justification at 150**.
**Primary test**: can you name this function with ONE verb-noun pair that describes ALL of it?
If NO → split it, regardless of line count.
If YES → line count alone does not trigger extraction.

---

## REFERENCE DOCUMENTATION (load on demand)

| Need | File |
|------|------|
| SOLID, DRY, SoC details | `principles/01-code-design.md` |
| Clean Architecture layers | `principles/02-clean-architecture.md` |
| DDD (conditional) | `principles/03-ddd-conditional.md` |
| Backend layering pattern | `principles/04-layered-backend.md` |
| File size details + decomposition patterns | `principles/05-file-size-rules.md` |
| Backend BL boundary + enforcement | `principles/06-backend-business-logic.md` |
| Validation, UTC, migrations | `principles/07-validation-data-integrity.md` |
| Testing strategy | `principles/08-testing-strategy.md` |
| Security checklist (full) | `principles/09-security-checklist.md` |
| ADR template | `principles/10-adr-template.md` |
| Observability spec | `principles/11-observability.md` |
| Error handling spec | `principles/12-error-handling.md` |
| Evolutionary arch patterns | `principles/13-evolutionary-architecture.md` |
| Legacy adoption tiers | `principles/14-legacy-adoption-tier.md` |
| Frontend architecture | `principles/15-frontend-architecture.md` |
