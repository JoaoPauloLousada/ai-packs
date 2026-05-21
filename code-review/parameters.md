# Review Parameters

Review topics need parameters: thresholds (max method length, complexity), tool commands (which lint command to run), and conventions (does this project use Result types or exceptions). The agent MUST gather these **once**, **persist them**, and **reuse them on every subsequent review** — without re-asking.

## Where parameters are persisted

The default location is a file at the project root:

```
.code-review.yaml
```

The agent reads from and writes to this file. If the project prefers a different format or path (e.g., `.aipack/review.yaml`, `pyproject.toml` `[tool.code-review]`, `package.json` `codeReview` key), follow what the project uses or ask the user once and persist the choice itself.

**Fallback**: when filesystem persistence is not appropriate (one-off review on someone else's machine, no write access, ephemeral container), persist to agent memory for the session only and surface to the user: "I'll remember these for this session — they won't carry over to the next one."

## Protocol

Before running any topic, follow this protocol for the parameters that topic needs:

1. **Look** for the parameters file at the project root.
2. **If the file exists and has the topic's parameters**: use them. Do not re-ask.
3. **If the file exists but is missing parameters** for the topic about to run: ask the user for the missing parameters only. Then offer to update the file.
4. **If the file does not exist**: ask the user for the parameters required by the topics in this review. Offer to create the file with those values.
5. **If a value looks anomalous** (e.g., `max-method-lines: 10000`): surface it once: "The configured threshold is X — is that intentional?" Do not silently use a value that looks broken.

When asking the user, batch related questions for one topic together — don't ask one parameter, then immediately another. Example:

> For code metrics, I'd like to confirm thresholds. The pack's defaults are:
> - max method lines: 50
> - max cyclomatic complexity: 10
> - max class public methods: 15
> - max nesting depth: 4
> - max function parameters: 5
>
> Accept these, or set your own?

## File schema

The parameters file is a single document. Suggested shape (YAML for readability — adapt to the project's preferred format):

```yaml
version: 1

# Optional global overrides
report-format: markdown    # markdown | json | plain

# Flow control — when a BLOCKING topic has findings, does the review stop or
# continue running the remaining topics? See "Flow modes" below.
flow:
  default: stop             # stop | continue
  modes:
    local: stop             # interactive: stop at first BLOCKED topic
    ci: continue            # CI: run every topic; surface all failures at once

topics:
  01-quality-commands:
    enabled: true
    blocking: true
    commands:
      - npm run lint
      - npm run typecheck
      - npm run test
      - npm run build
    scope: full              # full | changed-files-only

  02-diff-scope:
    enabled: true
    blocking: false

  03-security:
    enabled: true
    blocking: true
    secret-scan-tool: gitleaks          # optional; agent runs manually otherwise

  04-correctness:
    enabled: true
    blocking: true

  05-error-handling:
    enabled: true
    blocking: true
    error-style: exceptions             # exceptions | result-type | mixed

  06-concurrency:
    enabled: true
    blocking: true                       # only applies when topic applicability triggers

  07-test-coverage:
    enabled: true
    blocking: true
    require-tests-for: [new functions, new branches]

  08-test-quality:
    enabled: true
    blocking: false

  09-code-metrics:
    enabled: true
    blocking: false
    thresholds:
      max-method-lines: 50
      max-cyclomatic-complexity: 10
      max-class-public-methods: 15
      max-nesting-depth: 4
      max-function-parameters: 5
      max-file-lines: 500

  10-duplication:
    enabled: true
    blocking: false
    min-duplicated-lines: 6
    min-occurrences: 3

  11-readability:
    enabled: true
    blocking: false
    naming-convention: project-default   # or describe a specific convention

  12-observability:
    enabled: true
    blocking: false                       # set true for prod-critical paths
    logger-conventions:
      pii-fields: [email, phone, fullName, address, taxId]
      log-levels-used: [debug, info, warn, error]

  13-performance:
    enabled: true
    blocking: false                       # set true when input is unbounded
    flag-unbounded-queries: true

  14-reliability:
    enabled: true
    blocking: false                       # set true for external-facing services
    require-timeouts-on-external-calls: true

  15-backwards-compatibility:
    enabled: true
    blocking: true
    public-surfaces:
      - src/api/**
      - migrations/**
      - schemas/**
```

Every topic file lists its parameters under a **Parameters** section so you know what to add.

## Flow modes

`flow` controls how the runner handles a BLOCKING topic that has findings — does it stop the review, or run every remaining topic anyway?

| Mode | Behavior | When to use |
|---|---|---|
| `stop` | Review halts at the first BLOCKED topic. Subsequent topics are listed under "Not run" in the report. | Interactive local use — the developer fixes the first failure and re-runs. |
| `continue` | Every topic runs regardless of earlier outcomes. Final outcome is BLOCKED if any blocking topic produced findings. | CI — one run should surface every failure so the author sees them all at once. |

The `blocking` property of each topic still determines whether a finding **counts** as BLOCKED. Flow mode only affects whether the review **stops** at that point.

### How the agent picks a mode

In this order:

1. **Explicit user instruction** in the current request (`"run in CI mode"`, `--mode ci`, etc.).
2. **`CI=true` environment variable** → use `flow.modes.ci`. Most CI runners set this automatically.
3. **`flow.default`** in the parameters file.

If `flow` is absent from the parameters file, the agent SHOULD ask the user the first time and persist their choice.

### Overriding for a single run

The user can request a one-off override (`"this run, continue through everything"`) without modifying the file. The agent applies the override for that run only.

## Updating the file

- After collecting a missing parameter from the user, ask once: "Save this to `.code-review.yaml` so I don't re-ask next time?"
- After changing a threshold or blocking setting mid-review (with user instruction), update the file with the new value.
- **NEVER overwrite the file silently.** Always confirm before writing.
- When the file exists but the schema version is older than what this pack expects, surface the discrepancy and ask — do not silently migrate.

## What MUST NOT happen

- **Do not invent thresholds.** Different teams have very different tolerances. Industry "defaults" are not consensus. Always confirm with the user before using a value not in the file.
- **Do not infer the project's conventions from a small sample of code.** Confirm with the user. The sample may be the part the team wants to change.
- **Do not use values from the file blindly** if they look wrong. Surface anomalies.
- **Do not write the file without permission.** Confirm first.
