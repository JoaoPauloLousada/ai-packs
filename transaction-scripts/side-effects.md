# Side Effects and Orchestration

Most transaction scripts do more than read and write the database. They publish events, send emails, enqueue jobs, call third-party APIs. These side effects are the highest-risk part of a script — they cross transaction boundaries, can fail independently of the DB, and may execute multiple times under retry.

## Core constraint (recap from core.md)

The DB transaction is the script's atomic unit. **Side effects happen outside it.** Concretely:

- A script MUST NOT hold a database transaction open across an external call unless that call is idempotent AND the strategy is explicitly approved.
- A script MUST NOT call another transaction script.
- A script MUST NOT catch external-call failures and pretend they succeeded.

## Patterns for side effects

Pick the pattern that matches the script's atomicity requirement. **Use the project's existing pattern if one is established** — apply the [tooling.md](tooling.md) protocol before introducing a new one.

### Outbox (default for must-deliver effects)

Inside the transaction, write a row to an `outbox` table describing the intended side effect. A separate worker drains the outbox and performs the actual effect (HTTP call, event publish, email send). The DB write and the outbox write commit together — atomicity guaranteed.

Use when:
- The effect MUST happen if and only if the DB writes succeed.
- The effect is asynchronous and the caller doesn't need to wait for it.

```
with db.transaction() as tx:
    orderId = OrdersGateway.insert(tx, ...)
    OutboxGateway.insert(tx, {
        type: "OrderPlaced",
        payload: { orderId, customerId, total },
    })
# worker picks up the outbox row later and publishes the event
```

### Post-commit hook (best-effort effects)

Perform the effect *after* the transaction commits successfully. Acceptable when:
- A failed effect is recoverable manually or via a re-run.
- Strict atomicity is not required (e.g. a non-critical notification).

```
with db.transaction() as tx:
    orderId = OrdersGateway.insert(tx, ...)
# transaction committed; now make the external call
notifier.send(orderId)
```

The agent MUST surface the partial-completion risk to the user when proposing this pattern: "If the notification fails after the order is created, the order exists but the user is not notified — is that acceptable?"

### Synchronous external call inside the transaction (avoid)

Calling an external service *inside* the transaction blocks the DB connection on network latency, holds locks, and couples DB availability to the external service. Avoid unless:
- The call is fast (single-digit milliseconds).
- The call is idempotent.
- The transaction strategy explicitly allows it.

If forced into this pattern, surface the tradeoff to the user explicitly and document why.

## Idempotency

If a script may run more than once with the same input (HTTP retries, queue redelivery, user double-click), it MUST be **idempotent** — the second run produces the same result as the first, without double-applying effects.

Patterns:

- **Idempotency key at the boundary**: the caller supplies a key; inside the transaction, the script checks an `idempotency_keys` table and short-circuits if the key has been seen.
- **Unique constraints on natural keys** (e.g. `(customer_id, external_order_ref) UNIQUE`): rely on the constraint to reject duplicates; catch the constraint violation as an expected business failure.
- **Conditional writes**: `UPDATE ... WHERE status = 'PENDING'` — the script's write succeeds only if the row is still in the expected state.

Choose the right pattern for the specific operation; do NOT invent a project-wide idempotency framework unless the user asks for one.

## Concurrency

When two requests race for the same row (cancel + edit, two simultaneous purchases of the last item):

- Use the project's established locking strategy — optimistic with a `version` column, pessimistic with `SELECT ... FOR UPDATE`, advisory locks, etc. Apply the [tooling.md](tooling.md) protocol to find what's already used.
- Treat the conflict as an **expected business failure**, not an unexpected exception. Return a structured result the caller can act on.

## What scripts MUST NOT do

- **Fire-and-forget without persistence.** A script that calls an external service in the background with no outbox, no retry, and no audit record is silently lossy.
- **Make external calls in the middle of the transaction "for convenience."** It looks atomic; it isn't, and it holds DB resources hostage.
- **Swallow side-effect failures.** If a side effect failed, that's part of the script's outcome and must be reflected in the response, the persisted state, or both.
