# 01 — Quality Commands

**Default: BLOCKING**

Run the project's quality commands. If any break **because of the changes in this diff**, the review is BLOCKED.

## When this topic applies

Always.

## What to check

- **Linter** passes on changed files (or the configured scope).
- **Type-checker / compiler** passes.
- **Test suite** passes — at minimum the tests relevant to changed files.
- **Build** succeeds.
- **Formatter** check passes (where the project enforces one).

## Parameters

| Key | Meaning |
|---|---|
| `commands` | List of shell commands to run, in order. Discover from `package.json` scripts, `Makefile`, `pyproject.toml`, `.github/workflows/*`, `README.md`, `CONTRIBUTING.md`. CI's command list is authoritative when sources disagree. |
| `scope` | `full` (default) or `changed-files-only`. Use the latter only if the project has a scoped equivalent that is genuinely faster and equivalent. |

If `commands` is missing from the parameters file, ask the user and persist per [parameters.md](../parameters.md).

## How to perform the check

1. Read `commands` from the parameters file.
2. Run each command. Capture exit code, stdout, stderr.
3. For each failure, identify whether the failing file/test/symbol is part of the current diff (`git diff --name-only <base>...HEAD`).

## What counts as a finding

| Situation | Severity |
|---|---|
| Command fails AND the failing file/test/symbol is in the diff | **BLOCKING** |
| Command fails BUT the failure is pre-existing (file not in diff) | **WARNING** — do not block; report the pre-existing failure |
| Command not present on the system but listed in parameters | **WARNING** — surface and ask the user |

## False positives to avoid

- A test that was already flaky on the base branch — confirm by running on the base before blaming the diff.
- A failure that depends on environment (missing env var, missing service) — flag this as an environment issue, not a code issue.

## Finding shape

```
file: src/lib/calc.ts
line: 14
severity: BLOCKING
rule: 01-quality-commands / lint
message: 'no-unused-vars' — 'tmp' declared but never used
fix: Remove the unused variable or use it.
```
