# Data Access

Transaction Scripts do not own a domain model, but they still need a disciplined way to talk to the database. Pick **one** of the three patterns below and use it consistently across the module.

Whichever pattern is chosen, **implement it using the database tooling the project already uses** (the project's driver, query builder, or ORM). Do not introduce a new DB library. See [tooling.md](tooling.md) for the rule on picking project tools.

## The three patterns

### Row Data Gateway

One object instance per row in a table. The object exposes getters/setters for the columns plus `insert`, `update`, `delete`. No business logic — just a typed handle on a row.

Use when:

- The codebase prefers working with row-shaped objects.
- Operations are mostly single-row reads and writes.
- You want strong typing per table without ORM machinery.

```
class CustomerRow:
    id: int
    email: str
    tier: str
    active: bool

    @staticmethod
    def findById(tx, id) -> CustomerRow: ...
    def update(tx) -> None: ...
    def insert(tx) -> int: ...
```

A script uses it like:

```
customer = CustomerRow.findById(tx, request.customerId)
customer.tier = "GOLD"
customer.update(tx)
```

### Table Data Gateway

One object (often static/module-level) per table. Methods take primitive arguments and return record sets (lists of dicts/tuples), not row objects.

Use when:

- Scripts mostly operate on sets of rows (bulk reads, batch updates).
- You prefer SQL-shaped APIs over object-shaped ones.
- You want to keep the data layer thin and explicit.

```
module CustomersGateway:
    def findById(tx, id) -> dict: ...
    def findActiveByTier(tx, tier) -> list[dict]: ...
    def insert(tx, row: dict) -> int: ...
    def updateTier(tx, id, tier) -> None: ...
```

A script uses it like:

```
customer = CustomersGateway.findById(tx, request.customerId)
if customer["tier"] != "GOLD":
    CustomersGateway.updateTier(tx, customer["id"], "GOLD")
```

### Table Module

One class per table that holds methods operating on a record set passed in. The class is **not** an instance per row — it's a per-table service that takes the data as an argument.

Use when:

- Logic naturally groups by table ("everything you can do with orders").
- Operations frequently work on sets and want to share intermediate computation.
- The language/framework encourages this style (e.g. ADO.NET DataSets historically).

```
class OrdersTable:
    def __init__(self, rows): self.rows = rows
    def totalRevenue(self) -> Decimal: ...
    def applyDiscount(self, pct) -> None: ...
    @staticmethod
    def loadForCustomer(tx, customerId) -> OrdersTable: ...
```

## Choosing one

- Most modern Transaction Script modules use **Table Data Gateway** because it composes well with SQL and is the lightest to maintain.
- Use **Row Data Gateway** if the team strongly prefers typed row objects.
- Use **Table Module** only if the module already follows it; otherwise it's usually overkill.

**MUST**: Pick one pattern per module and stick to it. Mixing patterns within the same Transaction Script module makes scripts inconsistent and harder to read. Different modules in the same codebase MAY pick different patterns — but each module must be internally consistent.

## Rules for the data-access layer

The data-access layer MUST:

- Accept an explicit transaction/connection handle as an argument. Scripts own the transaction; gateways do not open or commit it.
- Return plain data (rows, dicts, primitives) or simple row objects — never partial domain objects with behavior.
- Contain no business rules. "Is this customer eligible for a discount?" belongs in the script, not the gateway.

The data-access layer SHOULD:

- Expose one function per query the codebase actually needs. Do not build a generic query builder — keep the API narrow and named for intent (`findActiveByTier`, not `find(filter)`).
- Group functions by table/aggregate in a predictable file layout (e.g. `data/customers.ts`, `data/orders.ts`).

The data-access layer MUST NOT:

- Call another gateway to "enrich" results. Joins belong in SQL; orchestration belongs in the script.
- Cache results across transactions unless caching is explicitly part of the architecture.

## Putting it together

A typical script + gateway flow:

```
function cancelReservation(request):
    assertValid(request)
    with db.transaction() as tx:
        reservation = ReservationsGateway.findById(tx, request.reservationId)
        if reservation is None:
            return { ok: false, reason: "NOT_FOUND" }
        if reservation["status"] == "CANCELLED":
            return { ok: false, reason: "ALREADY_CANCELLED" }
        if reservation["startsAt"] < now():
            return { ok: false, reason: "PAST_RESERVATION" }

        ReservationsGateway.updateStatus(tx, reservation["id"], "CANCELLED")
        InventoryGateway.incrementAvailability(tx, reservation["resourceId"])

    return { ok: true }
```

The script reads as a procedure; the gateways are mechanical data access.
