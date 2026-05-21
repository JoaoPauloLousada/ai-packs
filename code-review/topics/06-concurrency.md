# 06 — Concurrency

**Default: BLOCKING when applicable**

Check for race conditions, missing synchronization, and idempotency issues introduced by the diff.

## When this topic applies

This topic applies when **any** of the following is true for the diff:

- Code runs in a multi-threaded, multi-process, or async/concurrent context.
- The diff introduces or modifies shared mutable state (in-memory caches, singletons, class-level state, global counters).
- The diff touches operations on shared external resources (DB rows, files, queues, distributed locks).
- The diff modifies request/job handlers that can run in parallel.

If none of these apply, mark the topic SKIPPED with a one-line reason.

## What to check

### Shared mutable state

- A shared variable read **and** written without explicit synchronization (lock, atomic, channel, single-writer guarantee).
- A "read-modify-write" pattern on shared state that is not atomic.
- Lazy initialization (`if state is None: state = build()`) without a guard — multiple callers can build twice.

### TOCTOU

- Check-then-act outside the protecting boundary:
  - "Does the resource exist? If yes, read it." — between check and read, the resource may have changed.
  - "Is the user allowed? If yes, perform action." — authorization must be inside the transaction/lock with the read whose result drove it.
- Idempotency checks that happen before the transaction — should happen inside.

### Locking

- Lock taken but not released on every code path (pairs with **05-error-handling**).
- Lock taken in inconsistent order across call sites — deadlock potential.
- Lock held across blocking operations (network, sleep, IO) — high latency, deadlock risk.
- Different locks protecting overlapping invariants (one path uses lock A, another uses lock B for the same data).

### Database concurrency

- Optimistic locking expected but the `version` / `updated_at` column not checked on update.
- Pessimistic locking (`SELECT ... FOR UPDATE`) missing on rows whose update depends on a read.
- Long-running transactions that hold locks during external calls (pairs with **14-reliability**).
- `UPDATE ... WHERE status = 'expected'` pattern not used where it would prevent races.

### Idempotency

- An operation that can be retried (HTTP, queue redelivery, user double-click) has no idempotency guard — no idempotency key, no unique constraint, no conditional write. Side effects can double-apply.

### Async / await

- `await` missing on an async call whose result or side effect must complete.
- `Promise.all` used where one rejection silently cancels others' effects (not just results).
- Fire-and-forget background tasks with no error path.

## Parameters

| Key | Meaning |
|---|---|
| `runtime-model` | `multi-threaded` / `single-threaded-async` / `single-threaded` / `multi-process` / `distributed`. Determines which checks apply. |
| `locking-strategy` | Project's standard for DB concurrency: `optimistic-with-version`, `pessimistic-select-for-update`, `advisory-locks`, etc. |

## How to perform the check

1. Identify shared state touched by the diff (instance variables on long-lived objects, module-level state, DB rows, files, caches).
2. For each, trace whether reads and writes are protected appropriately for the runtime model.
3. Identify operations that can be retried — confirm an idempotency mechanism exists.
4. Look at every lock / transaction acquisition for ordering and release.

## What counts as a finding

- Shared state mutated without synchronization → **BLOCKING**.
- TOCTOU pattern → **BLOCKING**.
- Retryable operation without idempotency guard → **BLOCKING**.
- Lock not released on an error path → **BLOCKING** (cross-cuts **05-error-handling**).
- Lock held across blocking call → **WARNING**.

## False positives to avoid

- Code in a single-threaded synchronous context (e.g., a CLI script) does not have concurrency issues even if it looks like it would in a server.
- Per-request local state in a stateless handler is not shared.
- A "read then write" pattern protected by a DB unique constraint or by `INSERT ... ON CONFLICT` is fine — the DB enforces it.
