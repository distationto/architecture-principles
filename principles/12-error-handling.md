# Error Handling

**Constraint:** Systems fail. The question is whether they fail visibly, gracefully, and recoverably — or silently, catastrophically, and opaquely.
**Business Benefit:** Users receive useful feedback instead of blank screens. Ops teams get actionable signals. Partial failures don't cascade into full outages.
**Impact:** Every error type is named and handled. Every external call has a timeout and a fallback. Clients never see internal details.
**Pain Point:** `catch (e) {}` that swallows errors silently; a 500 response with a raw stack trace visible to users; a service that hangs indefinitely waiting for an external API that went down.

---

## Error Type Hierarchy

Define a structured error hierarchy for your project. Errors fall into three categories:

### Domain Errors (expected, part of business logic)
Represent invalid states that the user or caller caused. Return 4xx to the client.

```
ValidationError     → 400 Bad Request
AuthenticationError → 401 Unauthorized
AuthorizationError  → 403 Forbidden
NotFoundError       → 404 Not Found
ConflictError       → 409 Conflict (duplicate, stale optimistic lock)
```

### Infrastructure Errors (transient, may be retried)
Represent failures in external systems. Retry with backoff; alert if persistent.

```
DatabaseConnectionError
ExternalAPIError
MessageQueueError
CacheConnectionError
```

### Application Errors (bugs, unexpected states)
Represent code defects. Log with full context; return 500 to the client (with no internal details).

```
InternalError / UnexpectedError
```

---

## Retry with Exponential Backoff

For transient infrastructure errors, retry automatically with exponential backoff and jitter.

```python
import time, random

def with_retry(fn, max_attempts=3, base_delay=0.5):
    for attempt in range(max_attempts):
        try:
            return fn()
        except TransientError as e:
            if attempt == max_attempts - 1:
                raise
            delay = base_delay * (2 ** attempt) + random.uniform(0, 0.1)
            time.sleep(delay)
```

**Rules:**
- Retry only on transient errors (network timeout, 503, connection refused)
- Do NOT retry on domain errors (400, 401, 403, 409) — retrying won't fix them
- Always cap total retry attempts (default: 3)
- Add random jitter to prevent thundering herd
- Log each retry attempt with attempt number and error

---

## Circuit Breaker Pattern

For external dependencies that fail repeatedly, use a circuit breaker to stop hammering a failing service and allow recovery time.

```
CLOSED → OPEN → HALF-OPEN → CLOSED

CLOSED: requests pass through normally
OPEN: all requests fail immediately (no waiting); alert fires
HALF-OPEN: a test request is allowed; if it succeeds → CLOSED; if it fails → OPEN again
```

**When to use:** any external API call, database connection, or message queue operation that could take down your service if it hangs indefinitely.

**Thresholds (starting points):**
- Open after: 5 consecutive failures or 50% failure rate over 60 seconds
- Half-open after: 30 seconds

---

## Client-Safe Error Responses

Clients (browsers, mobile apps, other services) must NEVER receive:
- Stack traces
- SQL query text
- Internal file paths
- Database error messages
- Framework version information
- Environment variable names

**What clients should receive:**
```json
{
  "error": {
    "code": "ORDER_NOT_FOUND",
    "message": "The requested order could not be found.",
    "correlation_id": "req-abc123"
  }
}
```

The `correlation_id` lets support staff and engineers look up the full error in logs without exposing internals to the user.

**Development vs. Production:** detailed errors can be shown in development mode (controlled by environment variable). In production: always sanitized.

---

## Timeout Conventions

Every external call must have an explicit timeout. Never rely on the platform default (often infinite).

| Call type | Recommended default |
|-----------|---------------------|
| Synchronous HTTP to external API | 5–10 seconds |
| Database query | 30 seconds |
| File upload to storage | 60 seconds |
| Background job (total) | Varies — set per job; always finite |
| Health check endpoint | 2 seconds |

---

## Agent Rules

- When writing a try/catch or try/except → never catch a broad exception and swallow it silently; always log with context and correlation_id
- When calling an external API or database → always set an explicit timeout
- When writing an error response → never include stack traces, SQL, or internal paths; always include correlation_id
- When an infrastructure error occurs → check if retry logic is appropriate; add it if the operation is idempotent
- When creating a new error type → place it in the project's error hierarchy; don't use raw strings as error identifiers
