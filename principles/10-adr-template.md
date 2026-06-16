# Architecture Decision Record (ADR)

Use this template when an ADR trigger condition is met (see `AGENTS.md` → ADR TRIGGERS).
Save as `decisions/NNNN-short-title.md` in your project.

---

## ADR Template

```markdown
# ADR-NNNN: [Short Title]

**Date:** YYYY-MM-DD
**Status:** Proposed | Accepted | Superseded by ADR-XXXX | Deprecated

---

## Context

[What is the situation that requires a decision? What constraints exist?
What prompted this decision now — a new requirement, a discovered problem, a scaling concern?]

## Decision

[What was decided? State it clearly and without ambiguity.
"We will use X" or "We will not do Y because Z."]

## Alternatives Considered

### Option A — [name]
- What: [description]
- Pros: [list]
- Cons: [list]

### Option B — [name]
- What: [description]
- Pros: [list]
- Cons: [list]

### Option C — [name, or "Status Quo / Do Nothing"]
- What: [description]
- Pros: [list]
- Cons: [list]

## Impact

### Backend Impact
[Changes to services, repositories, APIs, background jobs. New endpoints? Changed contracts?]

### Database & Migrations
[Schema changes required? Which tables affected? Is this backward-compatible with N-1 app version?
Expand/contract plan if not immediately backward-compatible.]

### Frontend Impact
[UI changes, new API consumption, state management changes, build changes.]

### Security & Privacy
[New attack surface? PII involved? Auth changes? Rate limiting needed?]

## Test Plan

[How will this decision be validated?
Which E2E flows need to be verified?
Is this high-risk code requiring TDD?
What does manual QA need to check?]

## Migration Path (if applicable)

[Phase: strangling / cutover / cleanup]
[Rollback trigger: what observable signal initiates rollback?]
[Parallel run strategy: how are old and new outputs compared?]
[Data migration validation: row counts, checksums, business-rule spot checks.]

## Open Questions

- [ ] [Question that needs resolution before implementation]
- [ ] [Dependency on another team or decision]

## References

- [Link to ticket, PRD, related ADR, external documentation]
```

---

## ADR Triggers (from `AGENTS.md`)

Write an ADR when:
1. **New external dependency** introduced (library, service, infrastructure)
2. **Data model change** affecting more than 2 tables
3. **API contract change** — breaking change or new API version
4. **Auth strategy changed** — new provider, new token format, new session mechanism
5. **Service boundary** created or dissolved — a module becomes a separate service, or two services merge
6. **New architectural layer** introduced — new abstraction level that other code will depend on
7. **Existing ADR overturned** — a previous decision is reversed or modified

Do NOT write ADR for:
- Adding a function or method
- Refactoring within a single module
- Library version upgrade with no API change
- Configuration changes (unless they affect security or data contracts)
- Style and formatting changes

---

## Naming Convention

```
decisions/
  0001-use-postgresql-as-primary-database.md
  0002-api-versioning-strategy.md
  0003-switch-from-rest-to-graphql.md     ← supersedes 0002
```

Number sequentially. Do not reuse numbers. Superseded ADRs stay in the directory with updated status.
