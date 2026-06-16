# Validation & Data Integrity

**Constraint:** Data that enters the system without validation, or that is stored inconsistently, causes cascading failures that are expensive to diagnose and fix.
**Business Benefit:** Prevents injection attacks, data corruption, and the class of bugs that only appear in production with real data.
**Impact:** Every input boundary has a schema; every DB query is parameterized; every timestamp is UTC; schema changes go through migrations.
**Pain Point:** A SQL injection from string-interpolated user input; a bug that only reproduces in certain timezones; a production schema that drifted from the codebase because `create_all` was called.

---

## Input Validation

### Schema Validation at Every Boundary
All external inputs — HTTP request bodies, query parameters, headers, message queue payloads, file uploads — are validated against a schema before any processing.

```
// Python (Pydantic)
class CreateOrderRequest(BaseModel):
    user_id: UUID
    items: list[OrderItem]
    discount_code: str | None = None
    
    @validator('items')
    def items_not_empty(cls, v):
        if not v:
            raise ValueError('Order must have at least one item')
        return v

// TypeScript (Zod)
const CreateOrderSchema = z.object({
    userId: z.string().uuid(),
    items: z.array(OrderItemSchema).min(1),
    discountCode: z.string().optional(),
})
```

### Frontend Validation is UX Only
The same rule enforced on the frontend for user convenience MUST also be enforced on the backend. Frontend validation that has no backend counterpart is security theater.

### Field Constraints
Auth fields (tokens, passwords, session IDs) must have explicit max-length constraints to prevent memory exhaustion:
```
password: str = Field(..., max_length=256)
token: str = Field(..., max_length=4096)
```

### Request Size Limits
Enforce at middleware level (before any parsing):
- Default body limit: **2 MB**
- File upload limit: set per-endpoint based on actual requirements
- On violation: **413 Payload Too Large**

### List Endpoint Pagination
All endpoints that return multiple records must have pagination or a bounded limit. Unbounded `SELECT *` queries are a DoS vector and a performance hazard.

```
// Every list endpoint requires pagination params
GET /orders?page=1&per_page=50
GET /orders?cursor=abc123&limit=50
```

---

## Database Integrity

### Parameterized Queries — Always
Never interpolate user input into SQL strings. This applies to every query, regardless of context.

```
// ❌ Injection vulnerability
query = f"SELECT * FROM users WHERE email = '{user_input}'"

// ✅ Parameterized
query = "SELECT * FROM users WHERE email = %s"
cursor.execute(query, (user_input,))
```

**Agent rule:** Any string interpolation or concatenation in a query context → replace with parameterized form immediately (safe silent default).

### ORM as Single Schema Source
ORM models (SQLAlchemy, Prisma, Django ORM, etc.) are the **single authoritative source** of the database schema. The actual database must match these models exactly.

- Never define schema outside the ORM (no raw CREATE TABLE in application startup)
- Never hand-edit the database in production

### Schema Changes Only via Migration Files
All database schema changes — adding columns, creating tables, adding indexes, changing types — go through versioned migration files (Alembic, Flyway, Liquibase, Prisma Migrate, Django migrations).

```
// ✅ Correct
alembic revision --autogenerate -m "add_discount_code_to_orders"
alembic upgrade head

// ❌ Wrong
Base.metadata.create_all(engine)   # never in production
db.execute("ALTER TABLE orders ADD COLUMN discount_code VARCHAR(50)")  # never directly
```

**In production:** always `upgrade head`; never `create_all`, `sync`, or `drop/create`.

### Migration Safety Rules
- Every migration must be **backward-compatible with the previous N-1 application version** (expand/contract pattern)
- Destructive steps (`DROP COLUMN`, `NOT NULL` without default, type changes) require a **separate migration** deployed only after old code is retired
- Test migrations against a production-size dataset before merging

---

## Timezone Handling

### Rule: UTC in storage, IANA timezone on display

| Layer | Format |
|-------|--------|
| Database | UTC (naive or timezone-aware UTC) |
| API responses | ISO 8601 with UTC offset: `2024-01-15T14:30:00Z` |
| Frontend display | Convert to user's IANA timezone (e.g., `Europe/Moscow`) |
| User input | Accept with timezone info; normalize to UTC on server |

```
// Python — store always UTC
from datetime import datetime, timezone
created_at = datetime.now(timezone.utc)

// JavaScript — display in user's timezone
const display = new Intl.DateTimeFormat('en-US', {
    timeZone: user.timezone,  // IANA: "America/New_York"
    dateStyle: 'medium',
    timeStyle: 'short',
}).format(new Date(utcTimestamp))
```

**Never store "local time without timezone" — it is ambiguous and causes bugs in DST transitions and cross-timezone users.**

---

## Agent Rules (silent defaults)

- Any DB query using string interpolation → parameterize it immediately
- Any list endpoint without pagination → add pagination before completing the task
- Any field receiving user input without a max length → add max length constraint
- UTC check: if storing a timestamp without timezone info → flag it; prefer UTC-aware storage
