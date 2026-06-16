# Domain-Driven Design (Conditional)

**Status: OPT-IN — apply only when the activation threshold is met.**

Default for most teams and projects: use the **Layered Backend Pattern** (`principles/04-layered-backend.md`). DDD earns its cost only at a specific domain complexity threshold.

---

## Activation Threshold

Apply DDD when **ALL** of the following are true:
- More than 3 interacting domain entities with **business invariants** (rules that must always hold, e.g., "an order total must never be negative")
- Multiple developers or teams own different parts of the domain
- The business rules are the primary source of complexity — not the infrastructure

**Do NOT apply DDD for:**
- CRUD-heavy applications where entities are mostly data containers
- Internal admin tools
- Services that are primarily ETL pipelines or proxies
- Small teams (< 4 developers)

---

## Core DDD Concepts (when activated)

### Ubiquitous Language
Use the same terms in code as domain experts use in conversation. If the business says "reservation," the code says `Reservation` — not `Booking`, `Slot`, or `Entry`.

### Bounded Context
A bounded context is an explicit boundary within which a domain model applies. Inside the boundary, terms are consistent. At the boundary, translation happens via an Anti-Corruption Layer.

```
OrderContext: Order, LineItem, Discount
ShippingContext: Shipment, Package, Route
// "Order" means different things in each context — that's correct and expected
```

### Aggregate
A cluster of domain objects treated as a single unit for data changes. Only the aggregate root can be referenced from outside; internal entities are accessed only through the root.

```
// Order is the aggregate root
// LineItem is an internal entity — never accessed directly, only through Order
order.addItem(product, quantity)   // correct
lineItemRepository.save(item)      // wrong — breaks aggregate boundary
```

### Value Objects
Immutable objects defined by their attributes, not identity. Two value objects with the same attributes are equal.

```
money1 = Money(100, "USD")
money2 = Money(100, "USD")
money1 == money2  // true — same value, same meaning
```

### Domain Events
Something that happened in the domain that other parts of the system might care about.

```
OrderPlaced, PaymentFailed, InventoryReserved
// Events are named in past tense
// Published after the aggregate state changes successfully
```

---

## Relationship to ORM Models

DDD aggregates do **not** map 1:1 to ORM models. This is a common mistake that forces ORM complexity into domain logic.

**Pattern:** keep the domain model pure (no ORM annotations); add a separate repository that translates between domain aggregates and persistence models.

```
// Domain
class Order:
    id: OrderId
    items: list[LineItem]
    def add_item(self, product, quantity): ...

// Persistence (separate)
class OrderRecord(Base):  // ORM model
    __tablename__ = "orders"
    ...

// Repository translates
class PostgresOrderRepository:
    def save(self, order: Order): // converts Order → OrderRecord
    def find(self, id: OrderId) -> Order: // converts OrderRecord → Order
```

---

## Agent Rules

- Do not introduce DDD concepts (aggregates, value objects, domain events, bounded contexts) unless the activation threshold is met
- If a project already uses DDD, maintain consistency with existing bounded context boundaries
- Aggregate root rule: never persist an internal entity directly — always go through the aggregate root
- Anti-Corruption Layer: when integrating with legacy or external systems, translate at the boundary — never let legacy types leak into the domain model
