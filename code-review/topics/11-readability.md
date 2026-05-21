# 11 — Readability

**Default: ADVISORY**

Check that the diff's code is readable: names communicate intent, comments explain WHY (not WHAT), magic numbers are named, and the structure makes the code easy to follow.

## When this topic applies

Whenever the diff introduces production code. SKIPPED otherwise.

## What to check

### Naming

- Names communicate **intent**, not type: `customerEmail`, not `string1`; `isActive`, not `flag`.
- No misleading names: `getUser` that creates a user, `cache` that doesn't cache, `count` that returns a list.
- No unhelpful abbreviations: `usr` (use `user`), `cstmr`, `mgr`, `proc`. Domain-standard abbreviations (`url`, `http`, `id`) are fine.
- Single-letter names only in tight scopes (loop indices) — not as function-wide variables.
- Verb phrases for functions (`calculateTotal`, `placeOrder`), noun phrases for variables/classes (`order`, `Customer`).
- Boolean names read as predicates: `isActive`, `hasPermission`, `canCancel`.

### Magic numbers and strings

- Numeric literals other than `0`, `1`, `-1` should be named constants (or have a clear context, e.g., `2 * radius` in a geometry function).
- Repeated string literals (config keys, status codes, table names) should be named constants.

### Comments

- Comments explain **why**, not **what**. The code already says what.
- No comments restating the function/variable name (`// gets the user` above `function getUser()`).
- No commented-out code in the diff — delete or use version control history.
- No TODO / FIXME / XXX without an associated ticket reference or owner. If the project allows ad-hoc TODOs, surface them as INFO.
- Comments are accurate to the code they sit above. A finding when the diff's code contradicts a comment that was left in place.

### Structure

- Functions ordered logically (entry point near the top OR consistent with the file's existing pattern).
- Code at one level of abstraction per function — a function shouldn't mix high-level orchestration with low-level byte-pushing.
- Early returns to avoid deep nesting; nested-`if` pyramids flagged.
- Variables declared close to first use, not all at the top of a long function.

### Consistency with the project

- Follow the project's existing naming convention (`camelCase` / `snake_case` / `PascalCase`) — not the agent's preference.
- Follow the project's existing file/folder organization.

## Parameters

| Key | Meaning |
|---|---|
| `naming-convention` | `project-default` (infer from the file's neighbors) OR a specific convention. |
| `magic-number-allowlist` | Numbers permitted without naming (defaults to `[-1, 0, 1, 2]`). |
| `comment-todo-policy` | `must-have-owner-or-ticket` / `info-only` / `allowed`. |

Ask the user the first time and persist.

## How to perform the check

1. For each new/modified function: check name, parameter names, local-variable names against the rules.
2. For each new comment: classify as WHY/WHAT/restatement.
3. For each numeric or string literal that isn't trivially obvious: check whether it should be named.
4. For each function: estimate nesting depth (cross-cuts **09-code-metrics**) and abstraction-level consistency.

## What counts as a finding

All **WARNING** unless the project elevates this topic. Examples:

```
file: src/order/place.ts
line: 14
severity: WARNING
rule: 11-readability / misleading-name
message: Function 'getOrder' creates a new order; name suggests retrieval.
fix: Rename to 'createOrder' or 'placeOrder'.
```

```
file: src/checkout/discount.ts
line: 42
severity: WARNING
rule: 11-readability / magic-number
message: Discount cap of 0.30 has no name; meaning unclear from context.
fix: Extract `const MAX_DISCOUNT_FRACTION = 0.30;`.
```

## False positives to avoid

- A "magic number" like `7` for "days in a week" — context obvious from variable names like `daysUntilExpiry = 7`. Don't flag.
- Long but well-named functions are readable; length alone is **09-code-metrics**, not readability.
- Conventional one-letter names (`i`, `j`, `e`, `_`) in idiomatic positions.
