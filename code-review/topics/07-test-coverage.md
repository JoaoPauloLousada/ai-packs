# 07 — Test Coverage

**Default: BLOCKING**

Check that the diff includes tests for the new behavior it introduces. Coverage is measured against **new behavior**, not an absolute percentage.

## When this topic applies

The topic applies whenever the diff includes production code changes.

The topic is SKIPPED for diffs that are:
- Documentation-only.
- Pure config / dependency / formatting changes with no behavior change.
- Code generation outputs whose generator already has tests.

## What to check

### Coverage of new behavior

- Every new function / method has at least one test exercising its happy path.
- Every new branch (`if`, `else`, `switch case`, early return, error path) is covered by at least one assertion.
- Every new failure mode the code introduces (validation, business rule, error return) has a test asserting that failure.

### Test level

- Tests are at the **right level**: business logic gets unit/integration tests near where it lives, not only via end-to-end tests that exercise it incidentally.
- New data-access code is exercised through a test that talks to a real (or test-grade) database, not through mocks (unless the project's convention is otherwise).
- New HTTP/queue handlers have at least one boundary-level test that goes through the framework's request/response pipeline.

### Modified behavior

- When a function's behavior changes, existing tests of that function are updated or new tests are added — old tests passing unchanged with new behavior is a smell.
- Tests that were deleted in the diff are accounted for: either the behavior they covered also went away, or replacement tests exist.

### Test placement

- Tests for new code live in the project's standard test location (per project layout — discover, don't assume).
- New test files follow the project's naming convention.

## Parameters

| Key | Meaning |
|---|---|
| `require-tests-for` | List of categories that must be covered: defaults to `[new-functions, new-branches, new-failure-modes]`. Some projects also require `[bug-fix-regressions]` (every bug fix ships with a test reproducing the bug). |
| `coverage-tool` | Optional command to produce a coverage report (`npm run coverage`, `pytest --cov`). If set, the agent runs it and uses the diff-coverage to assist — but the gate remains "new behavior is tested", not "%". |
| `allow-test-skip-rationale` | If true, the diff may skip the test requirement when an author-provided rationale is present in the PR body (e.g. "tested manually because: ..."). |

## How to perform the check

1. List production-code files changed in the diff.
2. List test files added or changed in the diff.
3. For each production change, look for at least one test exercising the new behavior.
4. If `coverage-tool` is configured, run it and check diff-coverage as a secondary signal — not the primary gate.

## What counts as a finding

- A new public function with no test → **BLOCKING**.
- A new failure mode (validation, error return) not asserted in a test → **BLOCKING**.
- A modified function whose behavior changed but whose tests didn't → **BLOCKING**.
- Tests deleted without explanation → **WARNING**.
- Tests added but at the wrong level (e.g., only an e2e test for what should be unit-tested) → **WARNING**.

## False positives to avoid

- A trivial new function whose behavior is exercised entirely through callers that *are* tested → not a finding if the caller's tests assert the relevant behavior.
- Test coverage tools producing low % numbers on uncovered "happy-path-only" infrastructure code — this topic is about coverage of *new behavior*, not raw %.
