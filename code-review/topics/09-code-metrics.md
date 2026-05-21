# 09 — Code Metrics

**Default: ADVISORY**

Check that new or modified code stays within the project's structural thresholds: function length, cyclomatic complexity, nesting depth, class size, parameter count.

## When this topic applies

Whenever the diff introduces or modifies production code. SKIPPED for doc/config-only diffs.

## What to check

Apply each threshold to **code introduced or modified in the diff** — not to pre-existing code untouched by the diff.

- **Method / function length** in lines.
- **Cyclomatic complexity** of a method or function — number of independent paths.
- **Nesting depth** — `if-inside-if-inside-loop-inside-...`.
- **Class / module size** — number of public methods, total lines.
- **Function parameter count** — high counts often signal a missing object/struct.
- **File size** in lines.

A finding is raised when a measurement exceeds the threshold configured in parameters.

## Parameters

All thresholds live under `topics.09-code-metrics.thresholds` in the parameters file. The agent **MUST NOT invent defaults**. The first time this topic runs, ask the user for each threshold and persist:

| Key | What it means | Common starting point |
|---|---|---|
| `max-method-lines` | Maximum LOC in a single method/function body | 50 |
| `max-cyclomatic-complexity` | Maximum cyclomatic complexity per method | 10 |
| `max-nesting-depth` | Maximum nesting level (`if`, `for`, `while`, `try` inside each other) | 4 |
| `max-class-public-methods` | Maximum public methods per class | 15 |
| `max-class-lines` | Maximum LOC per class | 300 |
| `max-function-parameters` | Maximum positional parameters per function | 5 |
| `max-file-lines` | Maximum LOC per file | 500 |

"Common starting point" is what the agent proposes when asking — the user is expected to accept or override.

## How to perform the check

1. Read thresholds from the parameters file (ask + persist if missing).
2. For each function/method modified or added in the diff:
   - Count LOC of its body (excluding signature, braces, blank lines, and comments — but be consistent with the project's linter if it measures differently).
   - Compute cyclomatic complexity: 1 + count of branches (`if`, `else if`, `case`, `&&`, `||`, `?:`, `catch`, loop conditions).
   - Measure max nesting depth.
   - Count parameters.
3. For each class/module modified or added: count public methods and total lines.
4. For each file added: count lines.

If the project has a tool that already measures these (e.g., `eslint` complexity rules, `radon`, SonarQube), prefer that tool's numbers — surface them and the configured thresholds. Apply the [parameters.md](../parameters.md) protocol to discover such a tool.

## What counts as a finding

- Any single measurement exceeding its threshold → **WARNING** (or BLOCKING if the parameters file elevates this topic).
- A function exceeding *multiple* thresholds simultaneously (e.g., long AND complex AND deeply nested) → still one finding, but note the multiple violations together.

Finding shape:

```
file: src/order/place.ts
lines: 42-128
severity: WARNING
rule: 09-code-metrics / method-length
message: Method 'placeOrder' is 87 lines; threshold is 50.
fix: Split into smaller helpers — extract validation, pricing, persistence.
```

## False positives to avoid

- Long-but-flat data tables, JSON-like literals, switch over many cases that maps cleanly to an enum — large LOC but low cognitive load. The agent MAY note these as borderline but should not stack them on the same priority as deeply branching logic.
- Auto-generated code (mark by header/comment).
- Test files often have looser thresholds — confirm whether the project applies the same thresholds to tests.
