# Exploratory QA Session Template

Use this template for manual QA sessions. Fill in each section. Attach the completed session to the PR or ticket.

---

## Session Header

| Field | Value |
|-------|-------|
| **Tester** | |
| **Date** | |
| **Build / Branch** | |
| **Environment** | staging / UAT / prod-mirror |
| **Feature / Ticket** | |
| **Time spent** | |

---

## Scope

**What is being tested:**
> Brief description of the feature or change.

**What is NOT in scope:**
> Flows that are covered by E2E tests and were verified automatically. List them so reviewers know coverage was considered.

**Entry points:**
> List all starting points for this feature (URL, API endpoint, deep link, etc.)

---

## Test Checklist

### Happy Path
- [ ] Core user journey completed end-to-end
- [ ] Expected outcome visible to the user (confirmation, updated state, email)
- [ ] Data persisted correctly (verify in DB or admin panel if accessible)
- [ ] Relevant downstream effects occurred (email sent, inventory updated, audit log written)

### Error States
- [ ] Invalid / missing required input → correct validation message shown
- [ ] Network failure (throttle to slow 3G in DevTools) → error state shown, no data loss
- [ ] Unauthorized access attempt → 403 / redirect to login, no sensitive data exposed
- [ ] Duplicate submission (double-click, back button re-submit) → handled gracefully
- [ ] Empty state (no data to display) → empty state UI shown, not blank or broken

### Edge Cases (list specific to this feature)
- [ ] Boundary value: _(e.g., order with 0 items, max allowed quantity)_
- [ ] Long input: _(e.g., 500-character name field)_
- [ ] Special characters: _(e.g., `<script>`, `"`, `'`, emoji in text fields)_
- [ ] Concurrent actions: _(e.g., two users editing the same record simultaneously)_
- [ ] Stale session: _(e.g., logged out in another tab, then try to complete an action)_

### Accessibility Basics
- [ ] All interactive elements reachable via Tab key
- [ ] Visible focus indicator on all focused elements
- [ ] Form inputs have visible labels (not placeholder-only)
- [ ] Error messages are associated with the relevant input
- [ ] No content relies solely on color to convey meaning
- [ ] Screen reader test: _(VoiceOver / NVDA — announce key actions correctly)_

### Cross-Device / Cross-Browser Smoke
- [ ] Chrome desktop — latest
- [ ] Safari mobile (iPhone) — latest iOS
- [ ] _(Add others relevant to your user base)_

---

## Findings

### Bugs Found

| # | Severity | Description | Steps to Reproduce | Expected | Actual | Ticket |
|---|----------|-------------|-------------------|----------|--------|--------|
| 1 | Critical / High / Medium / Low | | | | | |

**Severity guide:**
- **Critical** — core flow broken; blocks release
- **High** — significant user impact; should fix before release
- **Medium** — noticeable issue; fix in next sprint
- **Low** — minor cosmetic or edge case; backlog

### Observations (not bugs, but worth noting)

> UX concerns, performance observations, copy/text issues, accessibility improvements to consider.

---

## Sign-Off

| Result | Notes |
|--------|-------|
| ☐ **Pass** — ready to merge | |
| ☐ **Pass with conditions** — merge after specific items resolved | |
| ☐ **Fail** — critical bugs must be fixed first | |

**Tester signature:** ___________________________

**Date:** ___________________________

---

## Attachments

- Screenshots: _(link or paste)_
- Screen recordings: _(link)_
- Network logs / HAR file: _(link if relevant)_
