# Evolutionary Architecture

**Constraint:** Systems change. Requirements evolve, platforms shift, team size grows. An architecture that cannot be changed incrementally will be replaced in a risky big-bang rewrite — or will ossify and become the legacy you're migrating away from.
**Business Benefit:** New features can be added without rewrites. Platform migrations happen in parallel with ongoing development. Rollback is possible at every phase.
**Impact:** No big-bang cutover for changes that affect more than one layer. All schema and API changes follow expand/contract. Strangler fig is the default replacement pattern.
**Pain Point:** A six-month "migration branch" that conflicts with main on every merge; a schema change that requires downtime because the old and new app versions are incompatible; a "temporary compatibility shim" that is still running in production five years later.

---

## Strangler Fig Pattern

The default pattern for replacing an existing component, service, or subsystem.

**Name origin:** The strangler fig vine grows around an existing tree, gradually replacing it while the original tree is still standing and functional.

**How it works:**
1. Add the new component alongside the old one (both exist simultaneously)
2. Route a subset of traffic or functionality to the new component
3. Expand the new component's scope incrementally
4. Decommission the old component once the new one covers 100% of its responsibilities

```
Phase 1: Old System handles everything
Phase 2: New System handles Feature A; Old handles B, C, D
Phase 3: New System handles A, B, C; Old handles D
Phase 4: New System handles everything; Old System decommissioned
```

**Rules:**
- The old and new systems must be able to run in parallel — never require a simultaneous cutover
- Define a clear routing boundary (feature flag, URL prefix, request header, user segment)
- Measure both systems in production — latency, error rate, business metrics
- Set a decommission date for the old system before beginning Phase 2

---

## Anti-Corruption Layer (ACL)

When integrating with an external system, a legacy system, or a third-party API, never let that system's data model leak into your domain model.

**Without ACL:** External data shapes propagate through your codebase. When the external API changes, the blast radius is your entire application.

**With ACL:** A translation layer converts between your domain model and the external representation.

```
Your Domain → ACL (translate) → External System
Your Domain ← ACL (translate) ← External System
```

```python
# External API returns: {"usr_id": 123, "usr_nm": "Alice", "acct_type": 2}
# Your domain model: User(id=123, name="Alice", account_type=AccountType.PREMIUM)

class ExternalUserACL:
    @staticmethod
    def to_domain(external: dict) -> User:
        return User(
            id=external["usr_id"],
            name=external["usr_nm"],
            account_type=AccountType(external["acct_type"]),
        )

    @staticmethod
    def from_domain(user: User) -> dict:
        return {
            "usr_id": user.id,
            "usr_nm": user.name,
            "acct_type": user.account_type.value,
        }
```

**ACL placement:** In the infrastructure layer — never in the service layer or domain. See `principles/04-layered-backend.md`.

**When to write an ACL:**
- Integrating with any external API (third-party or internal service owned by another team)
- Wrapping a legacy system you intend to eventually replace (Strangler Fig + ACL)
- When an external data model has names, types, or structures that don't match your domain

---

## Expand/Contract Pattern

The required approach for all schema changes and breaking API changes that must remain backward-compatible with a previous version of the application.

**Why:** Deployments are not atomic. During a rolling deploy, the N-1 app version is still running alongside the N version. A destructive schema change breaks the N-1 version.

### For Database Schema Changes

**Phase 1 — Expand:** Add the new column/table. Make it nullable or give it a default. The old code still works.
```sql
ALTER TABLE orders ADD COLUMN shipping_method VARCHAR(50) NULL;
```

**Phase 2 — Migrate:** Backfill existing rows. Dual-write in application code (write to both old and new). This phase can run for days or weeks.
```python
# Dual-write during migration window
order.legacy_shipping = "standard"   # old field still written
order.shipping_method = ShippingMethod.STANDARD  # new field also written
```

**Phase 3 — Contract:** Once all app instances use only the new column and backfill is complete, drop the old column.
```sql
ALTER TABLE orders DROP COLUMN legacy_shipping;
```

**Rules:**
- Never do Phase 3 in the same deployment as Phase 1
- Verify 100% of rows have a non-null value in the new column before Phase 3
- Phase 3 requires an ADR comment or migration note documenting the cutover date

### For API Contract Changes

**Phase 1 — Expand:** Add new fields or a new endpoint. Keep the old ones working.
```json
// Old response: {"price": 9.99}
// New response: {"price": 9.99, "price_cents": 999}  ← both present
```

**Phase 2 — Migrate:** Update all consumers to use the new field. Coordinate with client teams.

**Phase 3 — Contract:** Deprecate and remove the old field after the migration window.

---

## Fitness Functions

Automated checks that enforce architectural properties over time. Run in CI on every PR.

**What they are:** Any automated test, lint rule, or analysis script that verifies an architectural constraint.

**Standard fitness functions (apply to all services):**

| Property | Fitness Function |
|----------|-----------------|
| No direct cross-service DB access | `select count(*) from service_b_table` in service_a tests → must return 0 |
| No business logic in infrastructure layer | `import-linter` rule: `infrastructure` must not import from `services` |
| API versioned | CI check: all routes must begin with `/v{N}/` |
| No secrets in source | `gitleaks` scan on every push |
| File size | pre-commit hook warns on files that grew past 300 lines |
| Dependencies audited | `npm audit --audit-level=high` / `pip-audit` pass required |

**Writing custom fitness functions:**

```python
# Example: verify no service imports from another service's internal modules
def test_no_cross_service_imports():
    violations = []
    for py_file in glob("services/order_service/**/*.py"):
        source = open(py_file).read()
        if "from services.user_service.internal" in source:
            violations.append(py_file)
    assert violations == [], f"Cross-service internal imports found: {violations}"
```

---

## Migration Mode

When a team is executing an active platform migration (e.g., migrating from a monolith to microservices, or from one framework to another), certain agent defaults change.

**How to activate:** In `.archrc` in the repository root:
```yaml
migration_mode: true
migration_freeze_paths:
  - "legacy/"
  - "services/order-service-v1/"
```

**What changes when migration_mode is active:**

| Default Behavior | Migration Mode Behavior |
|-----------------|------------------------|
| Silent refactoring allowed within a file | Suppressed in freeze paths — flag instead |
| Nesting flattening within same file | Ask before modifying freeze-path files |
| Extract function within same file | Suppressed in freeze paths |

**Why:** During a migration, code in the legacy system should change as little as possible. Each change creates a merge conflict risk and makes the strangler fig routing more complex. The ACL absorbs all changes at the boundary; the old system is left stable.

**Turn off migration mode:** Once Phase 4 (decommission) is complete, remove the `migration_mode` flag and delete the freeze paths from `.archrc`.

---

## Agent Rules

- When asked to replace or rewrite a component → default to strangler-fig; never propose a big-bang replacement
- When integrating with an external API or legacy system → add or verify an ACL exists in the infrastructure layer
- When making a database schema change → follow expand/contract; never drop a column in the same migration that adds its replacement
- When making a breaking API change → flag as an ADR trigger (API contract change); use expand/contract with a versioned endpoint
- When `migration_mode: true` is in `.archrc` → do not silently refactor files in freeze paths; flag modifications for human review
- When writing a new service → note that fitness functions (import checks, route versioning) should be added to CI
