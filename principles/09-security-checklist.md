# Security Checklist

Run this checklist before every merge. Include the results in the PR description.
Automated scanning replaces manual ticking for items marked [AUTO].

---

## The 8-Point Gate

### 1. Auth & Session
- [ ] All protected endpoints verify a valid session/token server-side
- [ ] Token validation happens on the server, not just on the client
- [ ] Session expiry and revocation are handled
- [ ] Password reset tokens are single-use and time-limited
- [ ] JWT/session claims are not the sole source of authorization truth — server re-checks against DB

### 2. CORS
- [ ] No wildcard (`*`) origins when credentials (cookies, Authorization header) are involved
- [ ] Allowed origins list is explicit and minimal
- [ ] Preflight requests return correct headers

### 3. SQL / Query Injection [AUTO]
- [ ] All database queries are parameterized — no string interpolation with user input
- [ ] ORM is used correctly (no raw SQL built from user-controlled values without escaping)
- [ ] NoSQL injection: user input is not used directly as query operators

*Automate with semgrep rule `python.django.security.injection.sql` or equivalent.*

### 4. File Uploads
- [ ] MIME type is validated server-side (not just `Content-Type` header — inspect file bytes)
- [ ] File size limit is enforced before storage or processing
- [ ] User-provided filename is NOT used as the storage path
- [ ] Uploaded content is served with a `Content-Disposition: attachment` header (not inline execution)
- [ ] Temporary files are cleaned up after processing

### 5. Secrets & Configuration [AUTO]
- [ ] No secrets, API keys, or credentials in source code or committed files
- [ ] Secrets are provided via environment variables or a secret manager
- [ ] `.env` files, database dumps, and local config files are in `.gitignore`
- [ ] New environment variables are documented in `.env.example`
- [ ] Production defaults are secure when env vars are missing (fail closed, not open)

*Automate with gitleaks or truffleHog on every push.*

### 6. Rate Limiting
- [ ] Auth endpoints are rate-limited (login, password reset, token refresh)
- [ ] Public write endpoints are rate-limited
- [ ] 429 response includes a `Retry-After` header
- [ ] Rate limit state uses Redis (or equivalent) when multiple app instances run

### 7. Dependencies [AUTO]
- [ ] No new package added for functionality implementable in < 20 lines
- [ ] `npm audit --audit-level=high` or `pip-audit` passes with no critical/high vulnerabilities
- [ ] License of new dependency is compatible with project license
- [ ] Dependency is actively maintained (last release < 12 months)

*Automate dependency audit in CI on every PR.*

### 8. Logging & Privacy
- [ ] Secrets, tokens, passwords, and PII are NOT present in log output
- [ ] Error responses in production do not include stack traces, SQL, or internal file paths
- [ ] Security-relevant events are auditable (login, permission change, data deletion)
- [ ] Logs include a correlation ID for request tracing

---

## Frontend-Specific Security

- [ ] No `dangerouslySetInnerHTML` (React) or `v-html` (Vue) with unsanitized user content
- [ ] Sensitive tokens (auth tokens, refresh tokens) are NOT stored in `localStorage` — use `httpOnly` cookies or in-memory
- [ ] External URLs in `href` or `src` attributes are validated against an allowlist
- [ ] Content Security Policy (CSP) header is enforced at server or CDN level
- [ ] Third-party scripts are reviewed; no untrusted scripts loaded from user-controlled URLs

---

## Migration-Specific Security

- [ ] Migration scripts do not contain hardcoded credentials
- [ ] Temporary migration IAM/DB roles are time-boxed and removed after cutover
- [ ] Legacy endpoints are decommissioned within an agreed timeline post-cutover, or explicitly extended via ADR

---

## PR Template Security Section

Add to `.github/PULL_REQUEST_TEMPLATE.md`:

```markdown
## Security Gate
- [ ] Auth & Session verified
- [ ] CORS explicit (no wildcard + credentials)
- [ ] SQL queries parameterized [CI: semgrep]
- [ ] File upload safety verified
- [ ] Secrets in env vars only [CI: gitleaks]
- [ ] Rate limiting on new endpoints
- [ ] Dependencies audited [CI: npm audit / pip-audit]
- [ ] No PII/secrets in logs

Automated scan results: [paste CI output or link]
```
