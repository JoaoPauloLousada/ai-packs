# Testing

Transaction Scripts are tested **at the script boundary, against a real database**. They are integration tests by nature, and that is the right level — most of a script's value is the interaction between validation, reads, rules, and writes within a transaction.

## What to test

Test each transaction script as a black box:

- **Happy path**: valid input, expected database state before, assert correct response and correct database state after.
- **Expected business failures**: each `return { ok: false, reason: ... }` branch. Assert the response and that no write occurred (transaction rolled back or no-op).
- **Boundary/concurrency cases worth covering**: unique-constraint races, optimistic-lock conflicts, anything where the script's correctness depends on the transaction.

You do NOT need to test:

- The data-access layer in isolation. It has no business rules. It is exercised through the scripts.
- Internal helper functions. If a helper is complex enough to need its own tests, it's probably a pure function — test it as such, but don't mock it out of the script tests.

## Use a real database

Test scripts against a real database engine of the same kind as production (Postgres against Postgres, MySQL against MySQL). Reasons:

- Transaction semantics, constraint behavior, and SQL dialect differences are exactly what scripts depend on. Mocks hide these.
- Scripts are short and their logic is mostly "the right reads and writes happen in the right order" — a mocked DB tests nothing meaningful.

Acceptable variants:

- A disposable container started per test run (Testcontainers, docker-compose).
- A shared local DB with per-test schema/transaction isolation.
- An in-memory engine **only if it's the same engine as production** (rare; SQLite-as-stand-in-for-Postgres is not acceptable).

## Test isolation

Each test MUST start from a known database state and MUST NOT leak state to other tests. Choose one strategy and apply it consistently:

- **Transaction rollback per test**: wrap each test in a transaction that is rolled back at the end. Fast, but breaks if the script under test commits/uses savepoints in incompatible ways.
- **Truncate between tests**: truncate all tables (or a fixed set) between tests. Simple, slower, robust.
- **Per-test schema**: create a fresh schema per test. Strongest isolation, highest overhead.

Default to truncate-between-tests unless performance forces something else.

## Test data setup

- Build test data with small **factory helpers** per table that return inserted rows. Factories SHOULD provide sensible defaults so each test only specifies the fields it cares about.
- Insert fixtures via the same gateways the scripts use. This catches schema/gateway drift.
- Do NOT share large fixture files across the suite. Each test sets up only what it needs — readers should see the relevant state in the test itself.

## What an assertion looks like

A script test asserts on two things:

1. **The response** the script returned.
2. **The database state** after the script ran — query directly with the gateways and check the rows that should have changed.

```
def test_placeOrder_appliesGoldDiscount():
    customer = customersFactory.insert(tier="GOLD")
    item = itemsFactory.insert(price=100, stock=5)

    result = placeOrder({
        customerId: customer.id,
        itemIds: [item.id],
        quantities: [2],
    })

    assert result == { ok: true, orderId: ANY }
    order = OrdersGateway.findById(tx, result.orderId)
    assert order.total == 180   # 2 * 100 * 0.9
    assert order.status == "PLACED"

    updatedItem = ItemsGateway.findById(tx, item.id)
    assert updatedItem.stock == 3
```

## What NOT to do

- **Do not mock the database** to make tests faster. The script's logic *is* the orchestration of DB calls; mocking it out tests nothing.
- **Do not mock gateways** for the same reason. If a gateway is slow or has external dependencies (e.g. it calls a third-party API), that gateway is doing too much — fix the gateway, don't mock around it.
- **Do not assert on internal helper calls or query strings.** Test behavior (response + DB state), not implementation.
- **Do not share test database state across tests** to "save setup time". Flaky tests cost more than fast tests save.

## External side effects

If a script publishes events, sends emails, or calls third-party APIs, those calls are the **one place** to substitute a fake — at the integration boundary, not the DB.

- Inject a fake event publisher / mailer / HTTP client per test.
- Assert that the fake received the expected calls in the expected order.
- Keep the substitution narrow: a single seam at the boundary, not a web of mocks throughout the script.
