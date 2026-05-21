# 02 — Diff Scope

**Default: ADVISORY**

Check whether the diff matches its stated purpose and doesn't quietly include unrelated changes that should be in separate PRs.

## When this topic applies

Always.

## What to check

- The diff's changes match the **stated purpose** (PR title, PR description, commit messages).
- No **unrelated changes** are mixed in:
  - Formatting sweeps across files the diff didn't need to touch.
  - Dependency upgrades unrelated to the stated work.
  - Refactors that are not strictly required for the change.
  - Generated files modified by hand.
  - Lockfiles updated without corresponding manifest changes (or vice versa).
- No **scope creep**: features the description doesn't mention.
- No **unintended files**: `.env.local`, `.DS_Store`, IDE files, build artifacts, debug code, `console.log`/`print()` debug statements.

## Parameters

| Key | Meaning |
|---|---|
| `stated-purpose` | The PR description, commit message, or user-supplied statement of what this diff is for. The agent reads it; no persistence needed unless the project keeps a `.code-review.yaml` `stated-purpose-source` (e.g. `pr-body`, `last-commit-message`). |

## How to perform the check

1. Read the stated purpose.
2. Walk the file list of the diff.
3. For each file or hunk, ask: "does this change plausibly relate to the stated purpose?"
4. Flag files that don't fit.

## What counts as a finding

- A file or hunk that doesn't fit the stated purpose → **INFO** finding suggesting a separate PR.
- Debug code (e.g. `console.log("HERE")`, `import pdb; pdb.set_trace()`) → **WARNING**.
- Committed secrets/credentials → escalate to **03-security** rather than logging here.
- Lockfile / manifest mismatch → **WARNING**.

## False positives to avoid

- Formatter-driven whitespace changes on files the diff legitimately touched are fine.
- A genuine "drive-by fix" of a one-line bug, when small and clearly mentioned in the commit, is acceptable — flag only if it adds risk to the review.
