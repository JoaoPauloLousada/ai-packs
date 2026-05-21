# 10 — Duplication

**Default: ADVISORY**

Check for duplicated logic introduced by the diff — both **within** the diff and **against existing code** elsewhere in the codebase.

## When this topic applies

Whenever the diff introduces production code. SKIPPED otherwise.

## What to check

### Duplication within the diff

- Multiple new functions/blocks doing the same thing with minor variations.
- Repeated validation, mapping, or formatting logic across several new files.
- A new helper that already exists in the codebase being added again.

### Duplication against existing code

- New code that re-implements a function that already exists elsewhere — flag for reuse.
- New SQL queries that duplicate an existing query in the data layer.
- New constants whose value matches an existing constant.

### Near-duplication

- Two blocks differ only by a literal value or a type — candidate for parameterization.
- Two functions with the same control flow but different variable names — candidate for extraction.

## Parameters

| Key | What it means | Common starting point |
|---|---|---|
| `min-duplicated-lines` | Minimum number of duplicated lines to consider a match | 6 |
| `min-occurrences` | Minimum number of times a block must repeat to be flagged | 3 |
| `ignore-paths` | Optional list of glob patterns to exclude (e.g., `["**/migrations/**", "**/*.test.*"]`) | unset |

Ask the user for these the first time and persist.

If the project has a duplication-detection tool (`jscpd`, `pmd-cpd`, SonarQube), prefer it — apply the [parameters.md](../parameters.md) protocol to discover and persist its command.

## How to perform the check

1. Within the diff: look for repeated structural blocks (same shape, possibly different identifiers).
2. Against the codebase: when an added function/block looks like a natural utility, search the rest of the repo for similar shapes.
3. For each match, surface the duplicate with file/line of all occurrences.

## What counts as a finding

- A block of `min-duplicated-lines` or more repeated `min-occurrences` or more times → **WARNING**.
- A new helper that duplicates an existing function in the codebase → **WARNING** with the existing function's location in the suggested fix.
- Near-duplicates that differ only by a literal or type → **INFO**.

## False positives to avoid

- Boilerplate that the language/framework forces (e.g., reducer cases in some patterns, DTO mappers) — duplication is the lesser evil.
- Tests often "duplicate" setup intentionally for readability — confirm the project's convention before flagging tests.
- Two files that look alike but represent different domain concepts that may diverge — premature extraction is worse than duplication.
