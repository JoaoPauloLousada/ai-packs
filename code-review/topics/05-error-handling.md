# 05 — Error Handling

**Default: BLOCKING**

Check that errors are caught at the right layer, communicated appropriately, and don't leave the system in an inconsistent state.

## When this topic applies

Always.

## What to check

### Silent failures

- `catch { }` / `except: pass` / `if err != nil { }` with no logging, no re-raise, no state change.
- `try` blocks that swallow specific exceptions then continue with a stale value.
- `Promise.catch(() => {})` / `.catch(() => null)`.
- Return values discarded when they encode failure (`Result`, error code returns).

### Right-layer principle

- Errors caught **too early** — inside a helper that should propagate, hiding failure from the caller who needs to decide.
- Errors caught **too late** — at the top-level handler when the inner code could have produced a more specific response.
- A specific error type caught with a generic catch (`catch (Exception)`) when only a narrow class was expected.

### Expected vs unexpected

- Are **expected business failures** (insufficient funds, not found, conflict) modeled distinctly from **unexpected errors** (DB down, bug)?
- Are expected failures returned as values (Result / discriminated union) or via dedicated typed exceptions, consistently with the project's `error-style` parameter?
- Do unexpected errors propagate to a single top-level handler, instead of being caught and logged at every layer?

### Resources

- File handles, DB connections, locks, sockets — released on **all** error paths.
- `try/finally`, `with`, `using`, `defer` used appropriately.
- Locks/transactions not held across error returns.

### Error messages

- Messages help the operator understand *what failed* and *which resource* was involved.
- Messages do NOT leak: passwords, tokens, internal paths, full SQL strings, PII.
- Stack traces are not returned to clients on the public surface.

### Re-throwing and wrapping

- When an exception is caught and re-thrown wrapped, the original cause is preserved (not dropped).
- The wrap adds context, not just renames the type.

### Async-specific

- Unhandled promise rejections / dropped awaits.
- `Promise.all` used when one failure should abort all; `Promise.allSettled` when partial success is OK.
- Cancellation / `AbortSignal` honored on long-running operations.

## Parameters

| Key | Meaning |
|---|---|
| `error-style` | `exceptions` / `result-type` / `mixed`. The convention the project uses for expected failures. Defines what "consistent with the project" means in this review. |
| `allowed-silent-catches` | Optional list of patterns where silent catches are acceptable (e.g. cleanup code in a shutdown path). |

## How to perform the check

1. Walk each `try/catch` (or equivalent) in the diff.
2. For each: confirm the handler does *something* meaningful — log, re-raise, change state, return a typed failure.
3. Walk each function that returns a `Result`-like value or throws: confirm callers handle both success and failure.
4. Walk each resource acquisition (file open, DB transaction, lock): confirm release on every path.

## What counts as a finding

- Silent catch with no remediation → **BLOCKING**.
- Resource not released on an error path → **BLOCKING**.
- Sensitive data in an error message → **BLOCKING** (also pairs with **03-security**).
- Mixing error styles in a project that prefers one → **WARNING**.
- Wrap that loses the original cause → **WARNING**.

## False positives to avoid

- A `catch` that intentionally swallows a known no-op exception (e.g., "file doesn't exist, that's fine, continue") — usually has a comment explaining; if so, not a finding.
- Top-level handlers that catch broadly and translate to a 500 are appropriate at the boundary, not in inner code.
