# Code Design Principles

**Constraint:** Code that mixes multiple concerns, duplicates logic, or has no clear responsibility boundary becomes exponentially harder to change safely.
**Business Benefit:** Reduces the cost of every future feature and bug fix; makes onboarding faster.
**Impact:** Every module, class, and function has a name that accurately describes its single purpose.
**Pain Point:** A function whose name contains "and" or "or"; a class that imports from 5+ unrelated modules; the same business rule expressed in three different files.

---

## SOLID

### S — Single Responsibility Principle
A module has ONE reason to change. One stakeholder, one concern, one job.

```
// Violation: UserService sends emails AND persists users AND logs audit events
// Fix: UserRepository (persist), EmailSender (notify), AuditLogger (log)
```

**Agent rule:** If adding a new feature requires changing a module that already handles something unrelated → extract first, then add.

### O — Open/Closed Principle (restated)
Prefer extension over modification for **stable, tested code with multiple callers**.
Modifications are always permitted for: bug fixes, security patches, threshold-based cleanup, and code with a single caller.

```
// Prefer: add a new PaymentProcessor implementation
// Over: edit the existing PaymentProcessor to add a new payment type
// Exception: fix a security bug in the existing PaymentProcessor → modify directly
```

**Agent rule:** "Never modify working code" is WRONG. The principle is about protecting stable interfaces, not freezing all code.

### L — Liskov Substitution Principle
Any subtype must be substitutable for its parent type without breaking the program.

```
// Violation: ReadOnlyFile extends File but throws on write() — callers of File break
// Fix: separate ReadableFile and WritableFile interfaces; compose instead of inherit
```

**Agent rule:** If a subclass overrides a method to throw an exception or return a different type → flag the inheritance hierarchy.

### I — Interface Segregation Principle
Many small, focused interfaces over one large general-purpose interface.

```
// Violation: interface DataStore { read(); write(); delete(); subscribe(); aggregate(); }
// Fix: interface Reader { read(); } + interface Writer { write(); delete(); } + ...
```

**Agent rule:** If a class implementing an interface leaves more than one method unimplemented (throws NotImplemented) → split the interface.

### D — Dependency Inversion Principle
High-level modules depend on abstractions, not concrete implementations. Abstractions do not depend on details.

```
// Violation: OrderService imports PostgresRepository directly
// Fix: OrderService depends on IOrderRepository interface; PostgresRepository implements it
```

**Agent rule:** If a service layer file directly imports an infrastructure file (DB driver, HTTP client, filesystem) → introduce an interface/abstraction layer.

---

## DRY — Don't Repeat Yourself (Rule of Three)

**Abstract on the THIRD occurrence, not the second.**

- First occurrence: write it inline.
- Second occurrence: duplicate it (the pattern may change).
- Third occurrence: extract it into a named, shared utility.

```
// Two identical date-format calls → leave them
// Three identical date-format calls → extract formatDisplayDate(date)
```

**Why Rule of Three:** Abstracting on the second occurrence produces premature abstractions with the wrong interface. The third occurrence reveals the real generalization.

**Agent rule:** Abstract only when you see the 3rd duplication within the same module. Cross-module abstraction requires an ADR if it creates a new shared dependency.

---

## Separation of Concerns

Each module, layer, or file addresses ONE concern. Concerns are separated by abstraction boundaries, not just file names.

Concerns in a web system:
- HTTP transport (routing, request parsing, response serialization)
- Business logic (domain rules, validations, calculations)
- Data access (queries, mutations, transactions)
- Infrastructure (email, file storage, external APIs)
- Presentation (formatting, localization, rendering)

**Agent rule:** If a function both queries the database AND formats a response for the user → split into a repository call and a presenter/formatter. See `principles/04-layered-backend.md`.
