# Critical Flows Registry

This file is the authoritative list of critical user flows for this project.

**Purpose:** E2E tests are mandatory when changing code on the path of any flow listed here. See `principles/08-testing-strategy.md` for the full testing policy.

**Owner:** Update this file when a new critical flow is added, renamed, or decommissioned. Changes require QA sign-off.

**Format:**
- **Flow name** — identifies the flow across tickets, tests, and PRs
- **Entry point** — where the flow begins (URL, event, job trigger)
- **Success criteria** — observable outcome that confirms the flow worked
- **Owner** — team or person responsible for this flow's tests
- **Last verified** — date E2E test was last run and passed in a production-like environment

---

## Active Critical Flows

> Replace the examples below with your project's actual flows.

### AUTH-001: User Registration
- **Entry point:** `POST /api/v1/auth/register`
- **Success criteria:** User account created; confirmation email sent; user can log in with new credentials
- **Owner:** Backend / Auth team
- **Last verified:** YYYY-MM-DD

### AUTH-002: User Login
- **Entry point:** `POST /api/v1/auth/login`
- **Success criteria:** Valid credentials return a session token; invalid credentials return 401 with error message; brute-force protection activates after 5 failed attempts
- **Owner:** Backend / Auth team
- **Last verified:** YYYY-MM-DD

### AUTH-003: Password Reset
- **Entry point:** `POST /api/v1/auth/password-reset/request`
- **Success criteria:** Reset email sent; reset token is single-use; token expires after 1 hour; new password can be used to log in
- **Owner:** Backend / Auth team
- **Last verified:** YYYY-MM-DD

### ORDER-001: Place Order
- **Entry point:** User clicks "Place Order" on checkout page
- **Success criteria:** Order created in DB; payment authorized; confirmation email sent; inventory decremented; order appears in user's order history
- **Owner:** Commerce team
- **Last verified:** YYYY-MM-DD

### ORDER-002: Order Cancellation
- **Entry point:** User clicks "Cancel Order" within allowed window
- **Success criteria:** Order status changes to "cancelled"; payment refund initiated; inventory restored; cancellation email sent
- **Owner:** Commerce team
- **Last verified:** YYYY-MM-DD

### PAY-001: Payment Processing
- **Entry point:** Payment form submission on checkout
- **Success criteria:** Valid card charges successfully; declined card returns user-friendly error; no payment data stored in application DB (PCI scope)
- **Owner:** Payments team
- **Last verified:** YYYY-MM-DD

### DATA-001: User Data Export (GDPR)
- **Entry point:** User requests data export from account settings
- **Success criteria:** All user PII included in export; export available within 24 hours; download link is authenticated (not publicly accessible)
- **Owner:** Backend / Privacy team
- **Last verified:** YYYY-MM-DD

### DATA-002: Account Deletion
- **Entry point:** User confirms account deletion in settings
- **Success criteria:** User cannot log in after deletion; PII removed or anonymized per retention policy; user's content dissociated from identity
- **Owner:** Backend / Privacy team
- **Last verified:** YYYY-MM-DD

---

## How to Add a New Critical Flow

A flow is critical if a production failure would:
- Prevent users from completing a core business action (sign up, purchase, cancel)
- Result in data loss or incorrect financial transactions
- Violate a legal obligation (GDPR deletion, audit trail)
- Require a hotfix to recover

When adding a new critical flow:
1. Add it to this file with all fields populated
2. Create or update the E2E test that covers it
3. Verify the test passes in a staging environment
4. Get QA sign-off before merging

## Decommissioned Flows

| Flow | Decommissioned | Reason |
|------|---------------|--------|
| _(none yet)_ | | |
