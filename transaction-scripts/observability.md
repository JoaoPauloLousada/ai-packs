# Observability

Logs and traces produced by a transaction script make it possible to answer "what happened during this operation?" in production. Because a script is one procedure end-to-end, observability lives **at the script boundary** — at entry, at each outcome, and at unexpected errors.

Use the project's existing logger and tracing setup. Apply the [tooling.md](tooling.md) protocol before introducing any new dependency.

## What to log

At minimum, every transaction script SHOULD emit:

1. **Entry** — once, when the script starts.
   Fields: operation name, correlation/trace ID, principal ID (not name or email), key resource IDs from the request.
2. **Outcome** — once, at the end:
   - **Success**: include the resource ID(s) produced or affected and a duration.
   - **Expected business failure**: include the structured reason code (`OUT_OF_STOCK`, `NOT_OWNER`, etc.) and the resource IDs the decision was based on.
3. **Unexpected errors** — usually logged by the framework/middleware that catches them at the boundary. The script SHOULD let them propagate rather than logging them itself; double-logging is noise.

One entry log + one outcome log is the default shape. Resist adding "and now we're doing step N" logs in between — if the script is short enough to read, the middle is not interesting.

## Use structured fields, not interpolated strings

Logs MUST be structured (key-value fields), not pre-formatted strings. Use the logger's structured API.

```
# good
logger.info("placeOrder.start", {
    correlationId, principalId: principal.userId,
    customerId: request.customerId,
})

# bad
logger.info(f"placeOrder for customer={request.customerId} start")
```

Reason: structured logs are queryable; string logs aren't.

## Correlation / trace IDs

A correlation (or trace) ID MUST flow with the request from the boundary through the script. If the project has an established mechanism (request context, async-local storage, OpenTelemetry trace context, an explicit parameter), use it.

Scripts MUST:

- Include the correlation ID in every log line they emit.
- Pass the correlation ID through to side-effect publishers (outbox rows, external HTTP calls) so downstream work is linkable to the originating operation.

Scripts MUST NOT:

- Generate a new correlation ID inside the script when the boundary has already provided one.
- Strip the correlation ID before calling gateways or external services.

## What NOT to log

- **PII / sensitive payloads**: emails, names, addresses, phone numbers, full names, payment details. Log IDs, not contents.
- **Secrets**: tokens, API keys, passwords, session cookies — never, in any form, even at debug level.
- **Full request bodies**: most contain user-supplied text or PII. Log the field IDs the script acted on, not the raw body.
- **Full DB rows**: log row IDs and the specific fields relevant to the outcome. Logging entire rows leaks fields you didn't intend to.
- **Stack traces from inside the script**: let unexpected errors propagate to the boundary, which has the right context and policies for logging them.

If a field's sensitivity is unclear, treat it as sensitive and ask the user.

## What outcomes look like

```
# success
logger.info("placeOrder.success", {
    correlationId, principalId, orderId, durationMs,
})

# business failure
logger.info("placeOrder.rejected", {
    correlationId, principalId,
    reason: "OUT_OF_STOCK",
    itemIds: [...],
})
```

Note: business failures are typically logged at `info` level, not `warn` or `error`. They are expected outcomes of normal operation, not anomalies.

## Tracing (when the project uses it)

If the project uses distributed tracing (OpenTelemetry or equivalent):

- The transaction script SHOULD run inside a span named after the operation (`placeOrder`).
- Span attributes SHOULD include the principal ID and the primary resource IDs — same shape as the entry log, no PII.
- Business-failure outcomes SHOULD be recorded as span events with the reason code, not as span errors. Reserve span error status for unexpected exceptions.

Defer to the project's tracing setup (apply the [tooling.md](tooling.md) protocol). Do not introduce tracing where the project does not already use it.

## What scripts MUST NOT do

- **Log inside loops** over rows the script reads or writes. One outcome log at the end; the row IDs go in a single field.
- **Log the same event twice.** If middleware logs request entry, the script does not need a second entry log; pick one layer and stick to it project-wide.
- **Use logs as a control mechanism** — e.g. "if the user appears in the audit log, skip this." Logs are output, not state.
