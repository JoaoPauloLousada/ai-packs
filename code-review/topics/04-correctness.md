# 04 — Correctness

**Default: BLOCKING**

Check that the code does what it claims. Reviewing for "the obvious bug staring you in the face" — not theoretical issues.

## When this topic applies

Always.

## What to check

### Logic matches description

- The diff implements what its stated purpose describes (cross-references **02-diff-scope**, but here the focus is on the *logic*, not the *scope*).
- Branches that "feel like they should exist" given the description are present.

### Edge cases

- **Null / undefined / None**: every external input is checked or the type system guarantees non-null.
- **Empty collections**: `[]` / `{}` / `""` behave correctly.
- **Zero, negative numbers, max/min values**: arithmetic doesn't assume positivity.
- **Boundary conditions**: first / last element, single-element collection, `length == 0` and `length == 1`.
- **Unicode and non-ASCII** strings where length and indexing matter.
- **Time zones and DST** for date math; confirm whether the code treats times as UTC consistently.

### Loops and conditions

- Off-by-one (`<` vs `<=`, `i + 1` vs `i`).
- Inverted conditions (`if (x)` where `if (!x)` was intended).
- `=` vs `==` vs `===`; `&` vs `&&`, `|` vs `||`.
- Loop bounds that depend on a value mutated inside the loop.

### State transitions

- Functions that mutate inputs unexpectedly.
- Operations that should be atomic but aren't (pairs with **06-concurrency**).
- State machines: forbidden transitions, missing transitions, terminal-state handling.

### Numeric

- Integer overflow on narrow types.
- Float comparison with `==` instead of an epsilon-aware comparison.
- Currency / money math in floats (should typically be fixed-point).

### Returns and side effects

- A function whose return value is documented (or named) as one thing but actually returns another.
- A "fire and forget" call where the return value indicates failure but isn't awaited or checked.
- `async` functions returned without `await` — silent dropped promises.

## Parameters

| Key | Meaning |
|---|---|
| `description-source` | Where the stated purpose lives (`pr-body`, `commit-message`, `user-input`). Optional. |

No thresholds; correctness findings are qualitative.

## How to perform the check

1. Read the stated purpose so you know what the code is *supposed* to do.
2. For each non-trivial function or block in the diff:
   - Trace inputs through the code.
   - At each branch, ask "what if the input is null/empty/zero/negative/at-boundary?"
   - At each loop, check bounds and termination.
   - At each return, confirm the value matches what callers expect.
3. Look at callers of changed functions — does the change preserve the contract callers depend on?

## What counts as a finding

- Any plausible scenario where the code produces wrong output, an exception under valid input, or a state corruption → **BLOCKING**.
- Code that *might* be wrong but the reviewer can't confirm without runtime check → **WARNING** with a question for the author.
- Style-level "this feels off" without a concrete failure mode → do **not** raise as a correctness finding (belongs in **11-readability**).

## False positives to avoid

- Code that handles an edge case in a *different* layer (e.g., validation upstream) is not a finding — verify the upstream check exists.
- An "uninitialized variable" finding when the language guarantees default initialization.
