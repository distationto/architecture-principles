# Clean Architecture

**Constraint:** Business rules must not depend on frameworks, databases, UIs, or external services — or every infrastructure change forces a business logic rewrite.
**Business Benefit:** Infrastructure can be swapped (database vendor, cloud provider, UI framework) without touching business rules. Business rules can be tested without any external system.
**Impact:** Dependencies always point inward; the business core is the most stable layer.
**Pain Point:** A domain class that imports from a database driver; a test that requires a running database to test a business rule; a service that breaks when a UI library is upgraded.

---

## Dependency Rule

Source code dependencies must **always point inward** — toward higher-level policy, never toward lower-level detail.

```
Outer (Infrastructure, Frameworks, UI, Drivers)
  ↓ depends on
Interface Adapters (Controllers, Presenters, Gateways)
  ↓ depends on
Application Layer (Use Cases, Application Services)
  ↓ depends on
Domain (Entities, Domain Services, Interfaces)
  ← nothing in Domain imports from outer layers
```

**What this means in practice:**
- Domain entities never import HTTP, ORM, or framework types
- Application services depend on repository interfaces, not concrete implementations
- Controllers depend on use cases; use cases do not know about HTTP
- The database schema is an implementation detail of the repository layer

---

## Hierarchy vs. Layered Backend Pattern

**Default for most teams:** Layered Backend Pattern (`principles/04-layered-backend.md`) — simpler, maps directly to code structure.

**Use Clean Architecture when:** the system needs to swap infrastructure layers, has complex business logic requiring full testability without infrastructure, or has multiple delivery mechanisms (HTTP + CLI + queue consumer) sharing the same business rules.

**They compose, not compete:**
- Layered Pattern defines the folder structure (`routers/` → `services/` → `repositories/` → `deps/`)
- Clean Architecture defines the dependency rule (inner layers must never know about outer layers)
- Apply both: the layered pattern is the implementation; the dependency rule is the invariant

---

## Testing Benefit

When the dependency rule is followed, business logic tests require no database, no HTTP server, no external services:

```
// Test domain rule with pure functions:
result = calculateOrderTotal(items, discountCode)
assert result == expectedTotal

// No database setup. No mock HTTP. No Docker.
```

This is the primary operational benefit of Clean Architecture — fast, reliable, isolated tests for the most important code.

---

## Enforcement

The dependency rule can be checked automatically. See `principles/13-evolutionary-architecture.md` for fitness function guidance, and use `dependency-cruiser` (Node/TS) or `import-linter` (Python) to encode forbidden import paths as CI checks:

```
# Forbidden: domain layer imports from infrastructure
domain/** → infrastructure/**  # NOT ALLOWED
routers/** → models/**          # NOT ALLOWED (must go through services)
services/** → routers/**        # NOT ALLOWED
```
