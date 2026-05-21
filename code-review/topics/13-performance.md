# 13 — Performance

**Default: ADVISORY (BLOCKING when input is unbounded)**

Check that the diff doesn't introduce predictable performance problems: N+1 queries, unbounded loops/queries, sync blocking in async paths, inefficient algorithms over large inputs.

## When this topic applies

Whenever the diff introduces production code. SKIPPED otherwise.

## What to check

### N+1 queries

- A loop over a result set that issues a query per row — flag and suggest a batched fetch or a join.
- ORM lazy-loading triggered inside a loop.
- A function that accepts a list of IDs and issues one query per ID instead of one `WHERE id IN (...)`.

### Unbounded operations

- Database queries with **no `LIMIT`** when the result set is user-driven, time-range-driven, or otherwise unbounded.
- Pagination missing on endpoints that return lists.
- `SELECT *` over a large table when only a few columns are used.
- Loops over collections with no upper bound (read from disk/network without size cap).
- Accumulating into a list/string in a loop with no bound (memory growth).

### Algorithmic complexity

- Nested loops over user-supplied collections: `O(n*m)` when `n` and `m` can both be large.
- Linear search inside a hot loop where a map/set lookup would be `O(1)`.
- Sorting / de-duping repeated inside a loop instead of once.
- Recomputation of values that could be cached within a request scope.

### Sync blocking in async paths

- A synchronous blocking call (`time.sleep`, blocking IO, CPU-heavy operation) in an `async` function on a single-threaded event loop.
- Awaiting promises sequentially when they could run in parallel (or vice versa — flag mass-parallel when ordering is required).
- Holding the event loop with large JSON parses / regex / encryption — flag and suggest worker thread or batching.

### Database specifics

- New query without an index supporting it — confirm by checking the schema or asking the user.
- Full-table scans triggered by `LIKE '%foo%'`, `NOT IN`, or function-on-column predicates.
- `COUNT(*)` over large tables in user-facing paths.
- Long-running transactions that hold locks (also flags **06-concurrency**).

### Allocation / IO in hot paths

- New allocations per request in code that's known to be high-QPS — flag and ask if reuse is appropriate.
- File / network IO inside a function whose callers don't expect it.

## Parameters

| Key | Meaning |
|---|---|
| `unbounded-considered-blocking` | `true` to elevate findings on unbounded queries/loops to BLOCKING. |
| `expected-input-bounds` | Optional per-module hint: "in `module X`, input collections are typically ≤ N." Helps the agent decide whether `O(n²)` is OK. |
| `prod-critical-paths` | Optional glob list; findings on these paths are elevated. |

## How to perform the check

1. For each new query or DB operation: check for `LIMIT`, index support, batch shape.
2. For each loop: check for inner queries, unbounded sources, and accumulator growth.
3. For each `async` function: check for sync blocking calls.
4. For each new endpoint returning a list: check for pagination.

If the project has a profiling or query-analysis tool integrated into CI, surface its output here.

## What counts as a finding

- **N+1 in a path that handles user-supplied input** → WARNING (BLOCKING if `unbounded-considered-blocking`).
- **Unbounded query** on a table that grows over time → WARNING (BLOCKING if elevated).
- **Sync blocking call in async path** → WARNING (BLOCKING for prod-critical).
- **Missing pagination** on a list endpoint → WARNING (BLOCKING if elevated).

## False positives to avoid

- A "loop with query inside" over a known small fixed set (e.g., 5 enum values) is fine.
- `O(n²)` over a collection that the type system / schema bounds to a small size.
- Sync IO in an init path that runs once at startup.
- A `SELECT *` on a narrow lookup table.
