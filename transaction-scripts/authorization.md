# Authorization

Authorization (authZ) decides whether a given principal is allowed to perform the operation. In a Transaction Script, authZ is part of the script's responsibility — but **where** the checks happen matters.

## Authentication is not the script's job

Authentication (authN) — proving who the caller is — happens at the boundary (HTTP middleware, queue consumer, RPC handler). By the time a script runs, the caller has been authenticated and the script receives a trusted **principal** (user ID, service identity, claims).

Scripts MUST:

- Receive the principal as an explicit input — not read it from a global or thread-local. Make the dependency visible.
- Trust the principal. Do not re-verify the token, re-check the password, etc.
- NEVER accept caller-supplied identity claims from the request body (e.g. `request.userId`) as the principal. Use the server-verified principal that the boundary attached.

## Where authorization checks go

Split authZ into two kinds:

### Coarse-grained checks (role / permission)

Checks that depend only on the principal — not on data — go **before the transaction**:

- Role membership: "is this principal an admin?"
- Feature permission: "does this principal have the `place_order` permission?"

These checks fail fast without consuming a transaction.

### Fine-grained checks (ownership / resource state)

Checks that depend on data read from the database go **inside the transaction**, **after** the relevant read:

- Ownership: "is this principal the customer who owns this reservation?"
- Resource state: "is the principal allowed to cancel an order that is already shipped?"
- Membership of a relation: "is this principal a member of the team this resource belongs to?"

These checks MUST happen inside the transaction to avoid TOCTOU: if the check happens before the transaction and the relationship changes (ownership transfer, team removal), the script could act on stale authorization.

## AuthZ failures are not business failures

Return a distinct outcome for authZ failures. Do not collapse them into the same channel as business failures like `OUT_OF_STOCK`. Boundaries typically map authZ failures to HTTP 403 / equivalent; business failures map to 4xx with operation-specific codes.

Use whichever convention the project already follows (apply the [tooling.md](tooling.md) protocol). Common shapes:

- Throw a typed error: `throw new ForbiddenError("not the owner")`.
- Return a discriminated result with a distinct kind: `{ ok: false, kind: "forbidden", reason: "NOT_OWNER" }`.

## Example shape (pseudocode)

```
function cancelReservation(principal, request):
    assertValid(request)

    # Coarse-grained: role check before the transaction
    if not principal.hasPermission("cancel_reservation"):
        return forbidden("MISSING_PERMISSION")

    with db.transaction() as tx:
        reservation = ReservationsGateway.findById(tx, request.reservationId)
        if reservation is None:
            return { ok: false, reason: "NOT_FOUND" }

        # Fine-grained: ownership check inside the transaction
        if reservation.ownerId != principal.userId:
            return forbidden("NOT_OWNER")

        # Resource-state-dependent authZ
        if reservation.status == "COMPLETED" and not principal.hasPermission("cancel_completed"):
            return forbidden("CANNOT_CANCEL_COMPLETED")

        # ... business rules and writes
```

## What scripts MUST NOT do

- **Do not perform authentication inside the script.** Token validation, session lookup, password verification — all belong at the boundary.
- **Do not skip ownership checks because the caller "already came through the right route."** Defense in depth: routes change, internal callers proliferate. The script owns its authZ.
- **Do not leak authZ-relevant data through error messages.** `"reservation 1234 belongs to user 7"` is an information leak. Return a generic `NOT_OWNER` reason; logs (with their stricter access controls) can record the full detail.
- **Do not perform fine-grained authZ before the transaction** unless the relationship is provably immutable for the duration of the operation. When in doubt, put it inside the transaction.
