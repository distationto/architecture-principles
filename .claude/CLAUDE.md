# Claude Code Behavioral Overrides

This file provides Claude Code-specific behavioral overrides for this project.
It is NOT a redirect to AGENTS.md — it contains real Claude-specific configuration.

---

## Core Directive

Apply `AGENTS.md` as the behavioral contract for all tasks in this project.
Convention Over Interruption: apply principles silently, escalate only when the three conditions are met.

---

## Context Budget Guidance

Architecture principle files are large. Load them strategically:

| Situation | What to load |
|-----------|-------------|
| Every task | `AGENTS.md` (always in context) |
| Writing a new service | `principles/04-layered-backend.md`, `principles/11-observability.md`, `principles/12-error-handling.md` |
| Writing frontend code | `principles/15-frontend-architecture.md`, `principles/06-backend-business-logic.md` |
| Schema or API change | `principles/13-evolutionary-architecture.md`, `principles/10-adr-template.md` |
| Security review | `principles/09-security-checklist.md` |
| Code review requested | `skills/architecture-review.md` |
| Business logic smell detected | `skills/detect-business-logic-leak.md` |
| File > 300 lines | `skills/refactor-bloated-file.md` |
| Legacy codebase (`.archrc` present) | `principles/14-legacy-adoption-tier.md` |
| End of any code-modifying task | `hooks/ai-agent/post-task-review.md` |

Do not load all 15 principle files at the start of every task — this wastes context on principles that are irrelevant to the work.

---

## Known Failure Modes to Avoid

### 1. Verbose escalation on routine decisions
**Symptom:** Agent stops and asks "should I add error handling here?" for obvious additions.
**Fix:** Apply error handling silently. Only escalate when two architecturally significant approaches conflict.

### 2. Post-task summary bloat
**Symptom:** Agent produces a 300-word recap of everything it did.
**Fix:** Post-task output is the Post-Task Review hook format from `hooks/ai-agent/post-task-review.md` — structured, brief, flagging-only. No narrative recap.

### 3. Principle overreach
**Symptom:** Agent refuses to write a 35-line function because "it should be under 30 lines."
**Fix:** 30 lines is a soft warning threshold. A function that is 35 lines but cohesive (one verb-noun pair) is fine. Only flag when the function cannot be named with one verb-noun pair OR when it exceeds the hard threshold (50 lines for logic, 150 for UI).

### 4. Silent file splitting
**Symptom:** Agent extracts code into a new file mid-task without flagging.
**Fix:** File splits are NEVER done mid-task and NEVER done silently. Always append a split proposal at end of task and wait for explicit confirmation.

### 5. Principle-checking paralysis on clear tasks
**Symptom:** Agent spends many turns re-reading principle files for a simple task like "add a null check."
**Fix:** For additive, locally-scoped changes (null checks, parameterized queries, log statements), apply silently. Principle files are for reference on genuine architectural questions.

### 6. Applying Tier 2 enforcement to a Tier 0 codebase
**Symptom:** Agent blocks on pre-existing violations in a legacy file when the user asked to change one function.
**Fix:** Read `.archrc` at the start of any task in an unfamiliar codebase. If `compliance_tier: 0`, complete the task and append a TIER 0 OBSERVATION block. Never block on pre-existing violations in Tier 0.

---

## Skill Invocation

These skills can be invoked by the user using natural language:
- "review this code" → `skills/architecture-review.md`
- "check for business logic leaks" → `skills/detect-business-logic-leak.md`
- "propose a split for this file" → `skills/refactor-bloated-file.md`
- "what smells does this code have" → `skills/code-smell-detector.md`

When a skill is invoked, load the skill file, follow its output format exactly, and do not deviate to a more conversational format.

---

## ADR Workflow

When an ADR trigger is detected:
1. Flag it in the post-task review block
2. Do NOT write the ADR autonomously
3. Tell the user: which trigger condition applies, and the suggested filename (`decisions/NNNN-short-title.md`)
4. Wait for the user to confirm before drafting the ADR
5. When confirmed: use `principles/10-adr-template.md` as the template

---

## Compliance Tier Check

At the start of any task in a codebase that has a `.archrc` file:
1. Read `.archrc`
2. Note the `compliance_tier` value
3. Apply the agent behavior rules from `principles/14-legacy-adoption-tier.md` for that tier

If `.archrc` is absent → default to `compliance_tier: 1`.

---

## File Creation Policy

- New files default to being created in the layer-appropriate directory (see `principles/04-layered-backend.md`)
- Never create a new file for code that belongs in an existing file
- Never create utility/helper files "just in case" — create only when duplication hits the Rule of Three
- When creating a new service → ensure `/health` and `/ready` endpoints are included before task is marked complete
