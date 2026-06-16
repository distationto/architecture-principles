# Architecture Principles for AI Coding Agents

A repository of rules, skills, and hooks that make AI coding agents (Claude Code, Cursor, GitHub Copilot, and others) follow consistent architectural principles — automatically, without interrupting developers.

## Philosophy

**Convention Over Interruption.** Agents apply conventions silently and keep moving. They escalate only when a genuine architectural dilemma arises that the principles cannot resolve alone.

See [AGENTS.md](AGENTS.md) for the behavioral contract every agent reads on every task.

---

## Wiring Guide

### Claude Code
Copy or symlink `.claude/CLAUDE.md` into your project root's `.claude/` directory.
Claude Code will automatically load it on every session in that project.

### Cursor
Copy `.cursor/rules/` into your project. Rules tagged `alwaysApply: true` load automatically.
Rules tagged `alwaysApply: false` are loaded by the agent when relevant.

### GitHub Copilot / other agents
Point your agent at `AGENTS.md` as its system instruction file.
Most agents that support a project-level instruction file accept this format.

### Universal (all agents)
Add to your project root:
```
AGENTS.md         ← behavioral contract
principles/       ← reference documentation (loaded on demand)
```

---

## Repository Structure

```
├── AGENTS.md                    # ~50-line behavioral contract (Tier 1)
├── MIGRATION.md                 # Adoption path for existing codebases
├── principles/                  # 15 reference documents (Tier 2)
├── qa/                          # QA flow registry and session templates
├── skills/                      # Agent skill scripts (invoked explicitly)
├── hooks/
│   ├── ai-agent/                # Post-task review and escalation format
│   └── git/                     # Pre-commit hook + exclusion list
├── .claude/CLAUDE.md            # Claude Code behavioral overrides
├── .cursor/rules/               # Cursor-specific scoped rules
└── .github/PULL_REQUEST_TEMPLATE.md
```

---

## Principles at a Glance

### Tier 1 — Always Active (in AGENTS.md)
| # | Principle | One-line summary |
|---|-----------|-----------------|
| 1 | Evolutionary Architecture | Strangler-fig for rewrites; expand/contract for all schema/API changes |
| 2 | Observability | Structured logs + correlation IDs; /health /ready endpoints; metrics |
| 3 | Backend-Owned Business Logic | Domain logic on server; client owns optimistic state and UX feedback |
| 4 | Error Handling | Structured error types; retry with backoff; circuit breaker; no stack traces to clients |
| 5 | API-First Design | Contract before implementation; versioned; additive-only during migrations |
| 6 | Code & File Hygiene | Function cohesion over line count; file ≤ 300 lines (flag, not auto-split) |
| 7 | Security Gate | 8-point checklist before every merge |

### Tier 2 — Reference (in principles/, loaded on demand)
SOLID · Clean Architecture · DDD (conditional) · Layered Backend Pattern · File Size Rules ·
Validation & Data Integrity · Testing Strategy · Security Checklist · ADR Template ·
Observability Spec · Error Handling Spec · Evolutionary Architecture Patterns ·
Legacy Adoption Tiers · Frontend Architecture

---

## 30-Minute Onboarding

1. Read `AGENTS.md` (5 min) — understand what the agent does silently vs. when it stops
2. Skim `principles/05-file-size-rules.md` (5 min) — understand the two-tier size system
3. Skim `principles/09-security-checklist.md` (5 min) — understand the merge gate
4. Read `qa/critical-flows.md` (5 min) — fill in your project's critical flows
5. Wire the agent config for your tool (5 min) — see Wiring Guide above
6. Run your first task and observe the agent's post-task flag output (5 min)

**Quick reference card:** Tier 1 has 7 principles. The agent applies them without asking.
It only stops for: conflicts between valid approaches that are hard to reverse and the principles don't resolve.

---

## Contributing

Principles evolve. To propose a change:
1. Open a PR modifying the relevant `principles/` file
2. Add an entry to `principles/10-adr-template.md` explaining the change (Context, Decision, Alternatives)
3. Tag it `principles-change` for review

Review cadence: quarterly. Stale principles are removed; missing principles are filed as issues.
