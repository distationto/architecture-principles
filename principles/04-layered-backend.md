# Layered Backend Pattern

**Constraint:** When HTTP concerns, business rules, and data access are mixed in the same function, every change risks breaking all three simultaneously.
**Business Benefit:** Each layer can be tested, replaced, or scaled independently. Onboarding is fast because the code location of any logic is predictable.
**Impact:** New code goes into exactly one layer. Code review focuses on whether logic is in the right place.
**Pain Point:** A router handler that runs a database query and formats the response; a service function that builds an HTTP response object; a repository that contains pricing calculations.

---

## Layer Definitions

This pattern is language-agnostic. Adapt folder names to your stack's conventions.

```
Request
  ↓
Entrypoint (routers / controllers / handlers / consumers)
  ↓
Service (application services / use cases)
  ↓
Repository (data access / persistence)
  ↓
Infrastructure (external APIs, email, file storage, message queues)
  ↑
Dependency Injection / DI Container (deps / providers / container)
```

### Entrypoint Layer
**Folder:** `routers/`, `controllers/`, `handlers/`, `consumers/`
**Responsibility:** Parse the incoming request; validate the shape (not the business rules); call a service; return the response.
**Must NOT contain:** business calculations, database calls, external API calls, complex conditionals.
**Size signal:** if an entrypoint function exceeds ~15 lines, it is doing too much.

```
// Correct
def create_order(request):
    data = OrderCreateSchema.parse(request.body)
    order = order_service.create(data)
    return OrderResponse.from_domain(order)

// Violation — business logic in handler
def create_order(request):
    if request.user.balance < request.body.total:
        raise InsufficientFundsError()
    ...
```

### Service Layer
**Folder:** `services/`, `use_cases/`, `application/`
**Responsibility:** All business logic. Orchestrates repository calls, enforces domain rules, publishes events, calls infrastructure.
**Must NOT contain:** HTTP request/response objects, SQL queries, ORM calls (delegates to repository), framework-specific types.

```
// Correct
class OrderService:
    def create(self, data: OrderCreateData) -> Order:
        self._validate_business_rules(data)
        order = Order.create(data)
        self.order_repo.save(order)
        self.event_bus.publish(OrderCreated(order.id))
        return order
```

### Repository Layer
**Folder:** `repositories/`, `models/`, `db/`
**Responsibility:** Data access only. Translates between domain objects and persistence format. No business rules.
**Must NOT contain:** business calculations, HTTP types, service calls.

```
// Correct
class OrderRepository:
    def save(self, order: Order) -> None: ...
    def find_by_id(self, id: OrderId) -> Order | None: ...
    def find_active_by_user(self, user_id: UserId) -> list[Order]: ...
```

### Infrastructure Layer
**Folder:** `infra/`, `integrations/`, `external/`
**Responsibility:** External systems. Email sending, S3 uploads, payment gateway calls, message queue publishing. Always behind an interface that the service layer depends on.

### Dependency Injection
**Folder:** `deps/`, `providers/`, `container/`, `wire.py`
**Responsibility:** Wire concrete implementations to interfaces. Services receive their dependencies injected, never construct them directly.

---

## Forbidden Import Patterns

| From | To | Verdict |
|------|----|---------|
| routers/ | repositories/ | ❌ Must go through services/ |
| routers/ | infrastructure/ | ❌ Must go through services/ |
| services/ | routers/ | ❌ Services are delivery-agnostic |
| repositories/ | services/ | ❌ Repositories don't call services |
| domain/ | infrastructure/ | ❌ Dependency rule violation |

Enforce with `dependency-cruiser` or `import-linter` in CI.

---

## Adapting to Non-HTTP Entrypoints

The pattern generalizes beyond HTTP:

| Entrypoint type | Folder convention |
|----------------|-------------------|
| HTTP handler | `routers/` or `controllers/` |
| Background job | `jobs/` or `workers/` |
| CLI command | `commands/` or `cli/` |
| Queue consumer | `consumers/` or `subscribers/` |
| WebSocket handler | `ws_handlers/` or `sockets/` |

All of these call into `services/` — the service layer doesn't know which entrypoint invoked it.

---

## Agent Rules

- If adding logic to a handler/router → move it to a service first, then call the service
- If a service function imports from a router or controller → this is a direction violation; extract the shared logic to a domain service or utility
- If a repository function contains a business rule (pricing, eligibility, status machine) → move it to a service
- Thin handlers: if the handler function body exceeds ~15 lines, it is likely doing too much
