# Core Pattern

## Definition

A **Transaction Script** is a single procedure that handles one business operation end-to-end:

1. Receive input.
2. Validate it.
3. Open a transaction.
4. Read what's needed from the database.
5. Apply business rules inline.
6. Write results.
7. Commit.
8. Return a response.

One script per operation. No shared mutable domain objects between scripts.

## When to write a new script

Write a new transaction script when adding a **new business operation** the system can perform. Examples: `placeOrder`, `cancelReservation`, `applyDiscount`, `transferFunds`.

If the new operation is a minor variant of an existing one (e.g. `placeOrderForGuest` vs `placeOrder`), prefer **branching inside the existing script with a clear parameter** over duplicating the script, unless the two paths diverge significantly.

## Structure rules

A transaction script MUST:

- Be a single named procedure (function, method, or handler) corresponding to one business operation.
- Have a name that reads as a verb phrase describing the operation: `placeOrder`, `cancelSubscription`, `refundPayment`.
- Take a single input parameter (a request object/DTO) and return a single output (a response object/DTO or a domain result).
- Own its transaction boundary: the script opens the transaction, commits on success, rolls back on failure.
- Keep all business logic for the operation in one place — inline, top-to-bottom, readable as a procedure.

A transaction script SHOULD:

- Read like a checklist of the operation's steps. A reader should understand what the operation does by scanning the script top-to-bottom.
- Extract **only mechanical helpers** (formatting, hashing, ID generation, query building) into shared utilities. Do NOT extract business rules into shared services — that re-introduces the coupling Transaction Script is trying to avoid.
- Be short enough to read in one screen. If a script grows beyond ~100 lines, consider whether two operations have been conflated and should be split.

A transaction script MUST NOT:

- Call another transaction script. Scripts are leaves, not building blocks. If two scripts need the same SQL or validation, extract a **data-access helper** or a **pure validation function** — not a shared business procedure.
- Leave a transaction open across an external call (HTTP, queue publish, third-party API) unless that call is idempotent and the transaction strategy is explicitly designed for it. For how to handle external calls, see [side-effects.md](side-effects.md).

## Input validation

Validate input **before** opening the transaction. Validation failures MUST NOT consume a transaction.

Use the project's existing validation tool — do not introduce a new one. See [tooling.md](tooling.md) for the rule on picking project tools.

Two layers:

1. **Shape validation**: types, required fields, formats. Fail fast with a clear error.
2. **Business validation that needs the DB**: "does this user exist?", "is this SKU active?". This happens inside the transaction, after reads.

## Transaction boundary

- One script = one transaction. Open at the top, commit at the bottom, roll back on any error.
- Do not commit partway through. If the operation needs partial-progress semantics, model it as two separate operations (two scripts) with explicit state in between.
- Reads that happen *before* the transaction (e.g. authorization lookups) are allowed, but any read whose result drives a write MUST happen inside the transaction to avoid TOCTOU races.

## Error handling

- Distinguish **expected business failures** (insufficient funds, item out of stock) from **unexpected errors** (DB unreachable, bug).
- Expected business failures return a structured result the caller can act on. They are not exceptions.
- Unexpected errors propagate and roll back the transaction. Let them bubble; do not catch-and-swallow.
- Never log-and-continue inside a script. Either the operation succeeded or it didn't.

## Return values

- Return what the caller needs to act on the result: an ID, a status, the created/updated entity's key fields. Do not return raw DB rows.
- For failures, return a discriminated result (`{ ok: false, reason: "..." }`) or throw a typed business error — be consistent across the codebase.

## Example shape (pseudocode)

```
function placeOrder(request):
    # 1. Shape validation (no DB)
    assertValid(request)

    # 2. Transaction
    with db.transaction() as tx:
        # 3. Reads
        customer = tx.customers.findById(request.customerId)
        if not customer.active:
            return { ok: false, reason: "CUSTOMER_INACTIVE" }

        items = tx.catalog.findItems(request.itemIds)
        if any(item.stock < requestedQty for item in items):
            return { ok: false, reason: "OUT_OF_STOCK" }

        # 4. Business rules inline
        total = sum(item.price * qty for item, qty in zip(items, request.quantities))
        if customer.tier == "GOLD":
            total = total * 0.9

        # 5. Writes
        orderId = tx.orders.insert({
            customerId: customer.id,
            total: total,
            status: "PLACED",
        })
        for item, qty in zip(items, request.quantities):
            tx.orderLines.insert({ orderId, itemId: item.id, qty, price: item.price })
            tx.catalog.decrementStock(item.id, qty)

        # 6. Commit happens on `with` exit
    return { ok: true, orderId }
```

The script is procedural, top-to-bottom, and self-contained. A reader sees the whole operation without jumping between files.
