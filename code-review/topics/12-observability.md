# 12 — Observability

**Default: ADVISORY (BLOCKING for prod-critical paths)**

Check that the diff produces useful logs/metrics/traces without leaking sensitive data or generating noise.

## When this topic applies

Whenever the diff introduces production code. SKIPPED for doc/config-only diffs unless the config changes log levels or routing.

## What to check

### Log levels

- Errors and unexpected failures logged at `error`/`warn` — not silently dropped.
- Expected business outcomes logged at `info` — not `warn` or `error`.
- Debug noise logged at `debug` — not `info`.
- No log-spam inside hot loops.

### Structure

- Logs are **structured** (key-value fields), not interpolated strings.
- Operation name, correlation/trace ID, and key resource IDs included on entry and outcome logs.
- A consistent shape across operations — easier to query.

### Correlation / trace propagation

- The correlation/trace ID present at the entry of a request/handler is **propagated** to:
  - Downstream service calls (HTTP, RPC, queue publish).
  - Log lines emitted by the operation.
  - Span attributes in tracing.
- New code does NOT generate a new correlation ID when one is already in context.

### Errors logged once

- Each error logged at **one** layer — typically the boundary that translates the error into a response.
- Inner code propagates errors without log-then-rethrow chains. If wrapping with context, log only at the top.

### Sensitive data

Cross-cuts **03-security**. In observability context specifically:

- No PII logged: full names, emails, phone numbers, addresses, government IDs, payment data.
- No secrets logged: tokens, passwords, signing keys, session cookies.
- No full request bodies logged on routes that accept user data.
- No full DB rows logged — log the resource ID and the specific fields involved.
- Use IDs, not contents.

### Metrics and traces (when project uses them)

- New code paths emit a metric / span if neighboring code does — consistency with the project's convention.
- Span attributes follow the same "no PII" rule as logs.
- Span errors reserved for unexpected failures; business outcomes recorded as span events with a reason code.

## Parameters

| Key | Meaning |
|---|---|
| `logger-pii-fields` | Field names treated as PII for this project (e.g. `[email, phone, fullName, address, taxId]`). |
| `log-levels-used` | The set of levels the project uses (e.g. `[debug, info, warn, error]`). Flag log calls with levels outside this set. |
| `metrics-convention` | Optional: how new code paths should emit metrics (`prometheus`, `statsd`, etc., or `none`). |
| `tracing-convention` | Optional: tracing system in use (`opentelemetry`, `datadog`, `none`). |

Ask once, persist.

## How to perform the check

1. For each log call in the diff:
   - Confirm level is appropriate to what's being logged.
   - Confirm structure (no f-string interpolation of values that belong in fields).
   - Confirm correlation/trace ID is included where the project's convention requires it.
   - Confirm no PII fields are passed as log values.
2. For each error path: confirm it is logged **once**, at the right layer.
3. For each new operation: confirm a metric/span is emitted if the project's convention requires it.

## What counts as a finding

- **PII or secrets in a log call** → BLOCKING (cross-cuts **03-security**).
- **Error logged at multiple layers** → WARNING.
- **Operation with no entry/outcome log** in a project where the convention requires it → WARNING.
- **Missing correlation ID propagation** to a downstream call → WARNING.
- **Log level mismatch** (e.g., expected business failure at `error`) → WARNING.

## False positives to avoid

- A log line in a script/CLI tool that doesn't need correlation IDs — confirm the project's convention.
- A "debug body dump" in code clearly behind a feature flag for diagnostics — surface as INFO, not BLOCKING.
- Tracing missing from internal helpers when the project only instruments boundaries.
