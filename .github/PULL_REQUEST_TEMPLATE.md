## Summary

<!-- What does this PR do? Why? 2-3 bullet points. -->
- 
- 

## Type of Change

- [ ] Bug fix
- [ ] New feature
- [ ] Refactor (no behavior change)
- [ ] Performance improvement
- [ ] Documentation
- [ ] Infrastructure / DevOps

---

## Security Gate

*Run before merging. Automated checks are marked [CI]. Manual items require a tick.*

- [ ] **Auth & Session** — all protected endpoints verify session/token server-side
- [ ] **CORS** — no wildcard origins with credentials; allowed origins list is explicit
- [ ] **SQL / Query Injection** — all queries parameterized [CI: semgrep]
- [ ] **File Uploads** — MIME validated server-side; filename not used as storage path *(or N/A)*
- [ ] **Secrets** — no secrets in source code; env vars only [CI: gitleaks]
- [ ] **Rate Limiting** — new auth or public write endpoints are rate-limited *(or N/A)*
- [ ] **Dependencies** — new dependencies audited [CI: npm audit / pip-audit]
- [ ] **Logging & Privacy** — no PII or secrets in logs; no stack traces in error responses

Automated scan results: <!-- paste CI output link or summary -->

---

## Architecture Checklist

- [ ] **File sizes** — no file grew past 300 lines without a split proposal or justification
- [ ] **Business logic placement** — domain logic, auth, pricing → server only
- [ ] **Error handling** — no silent catch blocks; timeouts on all external calls; correlation_id in errors
- [ ] **Observability** — structured logs with correlation_id; new services have /health and /ready

---

## ADR Required?

- [ ] No ADR trigger applies to this PR
- [ ] ADR required → link: `decisions/NNNN-_____.md` *(create before merging)*

ADR triggers: new external dependency · data model change >2 tables · API contract change · auth strategy change · service boundary change · new architectural layer · overturning an existing ADR

---

## Testing

- [ ] Unit / integration tests updated or added
- [ ] E2E tests updated or confirmed passing *(required if a critical flow was modified — see `qa/critical-flows.md`)*
- [ ] Manual QA completed *(attach exploratory session or describe what was verified)*
- [ ] No existing tests were deleted or disabled

Manual QA notes:
<!-- What was verified manually? Happy path, error states, edge cases tested? -->

---

## Migration / Rollback

*Complete only if this PR includes schema changes, API contract changes, or platform migration steps.*

- [ ] Schema change follows expand/contract pattern
- [ ] New column/table is backward-compatible with N-1 app version
- [ ] Rollback plan documented: <!-- what would trigger a rollback and how to execute -->

---

## Reviewer Notes

<!-- Anything that needs special attention during review, or context about why a tradeoff was made. -->
