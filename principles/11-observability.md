# Observability

**Constraint:** A system you cannot observe in production is one you cannot operate safely. Without structured logs, metrics, and health signals, incidents take hours to diagnose instead of minutes.
**Business Benefit:** Reduced mean time to detection (MTTD) and mean time to resolution (MTTR). SLA compliance. Confidence to deploy on Fridays.
**Impact:** Every service is instrumented before it ships. "You must be able to answer 'what is broken and why' within 5 minutes" is the standard.
**Pain Point:** `print("error occurred")` in a production log; a health endpoint that always returns 200 regardless of DB connectivity; no way to correlate a user's complaint to a specific request.

---

## Structured Logging

### Log format
All logs must be structured (JSON or equivalent machine-parseable format) — not free-text strings.

```json
{
  "timestamp": "2024-01-15T14:30:00.123Z",
  "level": "error",
  "correlation_id": "req-abc123",
  "user_id": "usr-456",
  "service": "order-service",
  "message": "Payment gateway timeout",
  "context": {
    "gateway": "stripe",
    "timeout_ms": 5000,
    "order_id": "ord-789"
  }
}
```

### Correlation ID
Every inbound request gets a correlation ID. It is:
- Generated at the entrypoint (HTTP handler, queue consumer, job runner)
- Propagated to all downstream calls (internal service calls, DB queries, external APIs)
- Included in every log line for the duration of the request
- Returned to the caller as a response header (`X-Correlation-ID` or `X-Request-ID`)

```python
# Entrypoint middleware
import uuid
correlation_id = request.headers.get("X-Request-ID") or str(uuid.uuid4())
request.state.correlation_id = correlation_id
response.headers["X-Correlation-ID"] = correlation_id
```

### Log Levels
| Level | When to use |
|-------|-------------|
| `DEBUG` | Detailed diagnostic info — development only, not in production by default |
| `INFO` | Normal operation events (request received, order created, job completed) |
| `WARNING` | Unexpected but handled conditions (retry attempt, deprecated API usage) |
| `ERROR` | Failures that require attention but don't stop the service |
| `CRITICAL` | Service is unable to function; requires immediate action |

### What NOT to log
- Passwords, tokens, API keys, session IDs (even hashed)
- Full request/response bodies containing PII
- Credit card numbers, SSNs, or any regulated data
- Stack traces in user-facing responses (log them server-side only)

---

## Health Endpoints

Every service exposes at minimum two health endpoints — without rate limiting (monitoring systems must not be blocked):

### `/health` — Liveness
Returns 200 if the process is running and not in a fatal state.
Used by load balancers and orchestrators to decide whether to restart the instance.

```json
{ "status": "ok" }
```

### `/ready` — Readiness
Returns 200 only when the service can handle traffic:
- Database connection is established
- Required external dependencies are reachable
- Startup migrations have completed
- Caches are warm (if required)

```json
{
  "status": "ready",
  "checks": {
    "database": "ok",
    "redis": "ok",
    "migrations": "ok"
  }
}
```

Returns 503 if any check fails — this removes the instance from the load balancer pool without killing it.

---

## Metrics

Expose at minimum these four signals (the "Four Golden Signals"):

| Signal | What to measure |
|--------|----------------|
| **Latency** | p50, p95, p99 response time per endpoint |
| **Error rate** | % of requests returning 4xx/5xx per endpoint |
| **Throughput** | Requests per second / jobs per minute |
| **Saturation** | CPU, memory, DB connection pool utilization |

Expose via Prometheus metrics endpoint (`/metrics`) or push to your observability platform.

**Alert thresholds (starting points — tune to your SLAs):**
- Error rate > 1% for 5 minutes → warning
- p99 latency > 2× baseline for 5 minutes → warning
- DB connection pool > 80% utilized → warning

---

## Agent Rules

- When adding a new service or worker → include `/health` and `/ready` endpoints before completing the task
- When adding a new log statement → use structured format, include correlation_id from context
- Never log passwords, tokens, or PII — use a placeholder: `"token": "[REDACTED]"`
- When adding error handling → log the error with correlation_id and context before returning the error response
- When creating a new API endpoint → add it to the metrics instrumentation (middleware usually handles this automatically — verify it does)
