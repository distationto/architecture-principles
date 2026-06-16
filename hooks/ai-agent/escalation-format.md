# AI Agent Hook: Escalation Format

**When:** Agent encounters a situation where all three escalation conditions are met:
1. Two valid approaches conflict
2. The choice is hard to reverse
3. Existing principles don't resolve it

**Purpose:** Provide a structured, consistent format for surfacing decisions to the human — with enough context to decide quickly.

---

## Escalation Threshold

Before escalating, verify all three conditions:

| Condition | Check |
|-----------|-------|
| Two valid approaches conflict | There are at least two technically sound options — not one obviously right answer |
| Hard to reverse | The choice affects API contracts, data schema, external dependencies, or file structure |
| Principles don't resolve it | Checked AGENTS.md + relevant Tier 2 principles — no clear ruling |

**If any condition is not met → apply the principle-guided default and continue without escalating.**

---

## Escalation Block Format

When all three conditions are met, stop the task and produce:

```
---
## [DECISION NEEDED]

**Context**
[1-2 sentences: what is being built, what constraint was encountered, why a decision is needed now rather than later.]

**The conflict**
[What two (or more) valid approaches exist, and why neither can be ruled out by existing principles.]

**Option A — [short name]**
- What: [concrete description of what would be built]
- Pros: [2-3 key advantages]
- Cons: [2-3 key disadvantages or risks]
- Reversibility: [Easy / Hard / Requires migration]

**Option B — [short name]**
- What: [concrete description of what would be built]
- Pros: [2-3 key advantages]
- Cons: [2-3 key disadvantages or risks]
- Reversibility: [Easy / Hard / Requires migration]

**Recommendation**
Option [A/B] — [one sentence explaining why].

**Default action if no response**
[Exactly what the agent will do if the human does not respond — so work is never permanently blocked.]
[e.g., "Proceed with Option A after 24 hours if no response."]

**To proceed:** Reply with "A", "B", or specify a different approach.
---
```

---

## Example: Escalation for API versioning decision

```
---
## [DECISION NEEDED]

**Context**
Adding a new `phone_number` field to the `GET /api/v1/users/{id}` response. The field is optional for most users but required for the new SMS notification feature shipping next sprint.

**The conflict**
Adding the field to the existing `/v1` endpoint is additive and backward-compatible, but existing clients may begin caching responses with the new field in ways that cause issues if the field is later modified. Creating `/v2` is cleaner but requires all API consumers to migrate, which may block the SMS feature's timeline.

**Option A — Add to existing /v1 endpoint**
- What: `phone_number: str | null` added to existing user response
- Pros: No client migration required; ships in days
- Cons: `/v1` response shape grows incrementally; harder to deprecate later
- Reversibility: Hard (removing the field in v1 is a breaking change)

**Option B — Create /v2/users/{id} with new shape**
- What: New endpoint with `phone_number` as a first-class field; v1 unchanged
- Pros: Clean versioning; v1 contract stays frozen; v2 can evolve independently
- Cons: All API consumers must update to v2; mobile clients may lag; takes 2–3 sprints to migrate
- Reversibility: Easy (v1 remains if v2 is rolled back)

**Recommendation**
Option A — the field is additive and backward-compatible per the expand/contract pattern. V2 is warranted only when a breaking change is unavoidable or when the response shape fundamentally changes.

**Default action if no response**
Proceed with Option A in 24 hours.

**To proceed:** Reply with "A", "B", or specify a different approach.
---
```

---

## What NOT to Escalate

The following are NOT escalation situations — apply the principle and continue:

| Situation | What to do instead |
|-----------|-------------------|
| File exceeds 300 lines | Flag end-of-task, propose split, continue |
| Function exceeds 50 lines | Note in post-task review, continue |
| Business logic detected in frontend | Run detect-business-logic-leak skill, report, stop — do NOT escalate |
| Missing error handling in new code | Add it silently |
| Missing correlation_id in new log statement | Add it silently |
| Parameterized query needed | Add it silently |
| New endpoint missing auth check | Add it silently and note in post-task |
| Nesting depth >3 in new code | Flatten it silently (early returns) |
| Third duplication of a pattern | Abstract it silently within the same module |

---

## Escalation Count Budget

Escalations interrupt development. Target: **zero escalations per task** by applying principle-guided defaults.

If you find yourself drafting an escalation block, ask:
1. Does an existing principle resolve this? (Check AGENTS.md + Tier 2 files)
2. Is Option A actually wrong, or just different from Option B?
3. Can the choice be reversed in a future task if needed?

If the answer to (3) is yes → make the call, add a comment or post-task note, and continue.
