# 14 — Reliability

**Default: ADVISORY (BLOCKING for external-facing services)**

Check that the diff handles realistic failure modes: external-call failures, partial successes, resource exhaustion, retries, and resource limits.

## When this topic applies

Whenever the diff introduces production code that:

- Calls an external service (HTTP, RPC, queue, third-party API, DB).
- Accepts input from an external trust boundary (HTTP endpoint, queue handler).
- Performs operations whose partial completion would be problematic.

SKIPPED for diffs that don't touch any of the above.

## What to check

### External calls

- **Timeouts**: every external call has a connect timeout and a read/request timeout. No reliance on framework defaults that may be effectively infinite.
- **Retries with backoff**: transient failures retried with exponential backoff + jitter, with a max retry count. No tight loops retrying a failing service.
- **Idempotency on retry**: cross-cuts **06-concurrency**. Retried operations must be safe to apply twice.
- **Circuit breaker / bulkhead** where the project's convention requires it.

### Partial failure

- An operation that writes to multiple systems (DB + queue, DB + cache, DB + third-party API) handles the case where one succeeds and the other fails.
- The outbox pattern (or equivalent) used when atomicity is required.
- Compensation / rollback logic present where partial states are possible.

### Resource limits

- **Request body size limits** on HTTP endpoints accepting JSON, multipart, etc.
- **File size limits** on uploads.
- **Item count limits** on bulk endpoints (`POST /items` taking an array with no upper bound).
- **Memory limits** implicit in unbounded buffers — accumulating into a list/string from a stream without a cap.

### Failure visibility

- Failures are observable: logged, metric incremented, alert-eligible. Silent failures are unreliable failures.
- Health-checks reflect actual readiness, not just process aliveness, when the project has the convention.

### Graceful degradation

- When an optional dependency is unavailable (cache, analytics), does the main path still work?
- Fallback values used appropriately, not silently masking bugs.

### Cancellation / timeouts upstream

- Long-running operations honor a deadline / `AbortSignal` / `context.Context` from the caller.
- Don't ignore cancellation in the middle of a critical section — handle and clean up.

## Parameters

| Key | Meaning |
|---|---|
| `require-timeouts-on-external-calls` | `true` (default) — every external call MUST have timeouts set. |
| `default-retry-policy` | Project's expected retry policy (e.g., `exponential-backoff-3-attempts-with-jitter`). |
| `external-facing` | `true` to elevate findings to BLOCKING (default for user-facing services). |
| `request-size-limits` | Project-wide limits (e.g., `body: 1MB, upload: 10MB`). |

Ask once, persist.

## How to perform the check

1. For each external call in the diff: confirm timeouts, retries, idempotency.
2. For each operation writing to multiple systems: confirm partial-failure handling.
3. For each new endpoint: confirm body / item-count / file-size limits.
4. For each long-running operation: confirm cancellation respected.

## What counts as a finding

- **External call without a timeout** → BLOCKING when `require-timeouts-on-external-calls` (default).
- **Retry without backoff or with no max attempts** → WARNING (BLOCKING for `external-facing`).
- **Multi-system write with no partial-failure handling** → WARNING (BLOCKING for `external-facing`).
- **No request body size limit on a public endpoint** → WARNING (BLOCKING for `external-facing`).
- **Long-running operation ignoring cancellation** → WARNING.

## False positives to avoid

- An internal call between two services on the same trusted network may still need timeouts, but retry policies can be different.
- A startup-time external call (e.g., loading a config from a config service) is reasonably bounded and may not need retries.
- A read-only cache call with a no-op-on-failure fallback is acceptable graceful degradation.
