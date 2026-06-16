# Testing Strategy

**Constraint:** Code that cannot be verified to work correctly is a liability. Refactoring without tests is reckless.
**Business Benefit:** Confidence to ship changes quickly; faster bug detection; reduced hotfix cost.
**Impact:** Every critical user flow has an E2E test. High-risk code is written test-first. Manual QA validates what automation cannot.
**Pain Point:** A refactor that breaks an untested integration; a "passing" test suite that misses a production bug because tests only cover happy paths; "works on my machine" bugs from untested edge cases.

---

## Three Testing Modes

### 1. End-to-End Tests (E2E) — for Critical Flows

**Rule:** E2E tests are mandatory when changing a critical user flow. See `qa/critical-flows.md` for the authoritative list of what "critical" means in this project.

E2E tests:
- Run against a real (or realistic) environment
- Test the full stack: UI → API → database → external integrations (stubbed where necessary)
- Are written from the user's perspective: "user logs in, places an order, receives confirmation"
- Must pass before any PR touching the flow can merge

**Tools:** Playwright, Cypress, Selenium (browser-driven); pytest + httpx (API-level E2E); k6/locust for load scenarios.

**On change:** if you modify code on the path of a critical flow, run the relevant E2E test suite and confirm it passes. If the test needs updating due to intentional behavior change, update the test and get QA sign-off.

### 2. TDD — for High-Risk Code

**Rule:** For high-risk code, write the test FIRST, then write the code to make it pass.

**What is high-risk?** Any code where a bug would require a hotfix or cause data loss:
- Authentication and session management
- Payment processing and financial calculations
- Data migration scripts
- PII handling and data deletion
- Authorization rules and access control
- External API contracts that others depend on

**Process:**
1. Write a failing test that describes the expected behavior
2. Write the minimum code to make it pass
3. Refactor with the test as the safety net

This is not a universal mandate for all code — only for the high-risk category.

### 3. Manual QA — for User Journeys and Edge Cases

**Rule:** Manual QA must cover happy path, error states, edge cases, and accessibility basics before a release.

Manual QA responsibilities:
- Verify the user journey end-to-end in a real browser
- Test error states (network failure, validation errors, empty states, permission denied)
- Test edge cases identified in the ticket (boundary values, large datasets, concurrent actions)
- Keyboard navigation and basic screen reader compatibility
- Cross-device/cross-browser smoke (at minimum: Chrome desktop, Safari mobile)

See `qa/exploratory-session-template.md` for session structure.

---

## Regression Policy

- All E2E critical flow tests must pass before merge — broken tests block merge by default
- Existing tests may not be deleted or disabled by agents; doing so requires explicit human approval and an ADR if the behavior is intentionally removed
- When an agent's silent refactor (function extraction, nesting flattening) causes a test failure → stop, report, do not attempt to fix the test autonomously

---

## Coverage as a Signal, Not a Target

Coverage thresholds are useful signals, not goals:
- **High-risk modules** (auth, payments, migrations): target ≥ 80% branch coverage
- **Other modules**: no enforced threshold; focus on behavior coverage, not line coverage
- **Mutation testing** on a quarterly schedule for high-risk modules: a test suite that doesn't catch mutations is giving false confidence

**Do not write tests to hit a number.** Write tests to describe behavior that must not regress.

---

## Agent Rules

- When writing high-risk code (auth, payments, data migration, access control) → write or verify a test exists before completing the task
- When a refactor breaks an existing test → stop, report, escalate; do not modify or delete the test autonomously
- When a critical flow is changed → verify the relevant E2E test still passes, or flag that QA review is needed
- When a new module is created in the service layer → note in post-task output that tests are recommended
