# 08 — Test Quality

**Default: ADVISORY**

Check that the tests added or modified are meaningful, focused, and not flaky-by-design.

## When this topic applies

Whenever the diff adds or modifies test files. SKIPPED otherwise.

## What to check

### Meaningful assertions

- Every test makes **at least one assertion** about *what* the code did, not just that it ran.
- "Does not throw" is acceptable only when the absence of throwing IS the behavior under test (e.g., serialization round-trip).
- Tests assert on **observable outcomes** (return value, DB state, emitted event, response body), not on incidental implementation (which functions got called, in what order, on what mock).

### Single behavior per test

- A test exercises **one** behavior. Multiple-assertion tests are fine if all assertions describe the same behavior; bad if they describe several.
- Test names describe the behavior asserted: `placeOrder_appliesGoldDiscount`, not `test1` or `placeOrder_works`.

### Mocking discipline

- Real dependencies preferred to mocks at the test level the project uses.
- Mocks at the right boundary: external services (HTTP, third-party APIs) — yes. Internal collaborators that are cheap to instantiate — no.
- No mocks of the database when the project's convention is integration testing with a real DB.
- Mocks that "always succeed" do not assert anything useful.

### Flaky patterns

- `sleep(N)` to wait for asynchronous work — instead, await/poll on the actual condition.
- Time-of-day or timezone assumptions without freezing the clock.
- Order-dependent assertions on unordered collections (`Set`, `dict`, unspecified iteration order).
- Tests that depend on previous tests' state (shared fixtures with mutable data, ordering).
- Race conditions in setup or teardown.
- Network calls to real external services.

### Disabled or skipped tests

- `it.skip` / `xit` / `@pytest.mark.skip` / `@Disabled` / `[Ignore]` — every skip MUST have an explanation and an expected unblock condition.
- Skips added in the same diff as the feature being tested → **WARNING** (likely incomplete work).

### Test data

- Test data uses factories or builders with defaults, not large copy-pasted fixture blobs.
- Tests set up only what they need; setup that touches unrelated tables is a smell.

### Negative-path tests

- For every happy-path test on a function with branches, there is at least one test on a failure branch.

## Parameters

| Key | Meaning |
|---|---|
| `flaky-patterns` | Optional project-specific patterns to flag (e.g., `["sleep(", "setTimeout(.*test"]`). |
| `mock-policy` | `prefer-real`, `prefer-mock`, or `mixed`. The project's convention. |

## How to perform the check

1. For each test file in the diff, read each test case.
2. Check it has at least one assertion that describes observable behavior.
3. Look for the flaky patterns listed above.
4. Cross-check against `mock-policy` to flag mocks that violate the convention.

## What counts as a finding

All findings here are **WARNING** unless the project has elevated the topic to BLOCKING in parameters:

- A test with no meaningful assertion → WARNING.
- A test using `sleep` or fixed-time waits → WARNING.
- A mock at a layer the project doesn't mock → WARNING.
- A `skip` without rationale → WARNING.

## False positives to avoid

- A "smoke test" that legitimately only checks "the system starts and responds to /healthz" — single weak assertion is appropriate.
- A test that mocks an external paid API is fine even with `prefer-real` policy if the project's convention is to mock paid APIs.
