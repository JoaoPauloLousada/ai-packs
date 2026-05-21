# Review Protocol

The protocol defines **how** a review runs: the sequential flow, what a topic's outcome means, how findings are formatted, and what the final report looks like.

## Identifying the diff

Before any topic runs, the agent MUST know exactly what code is under review:

- A pull request (URL or number): fetch via `gh pr view <n>` / `gh pr diff <n>` or equivalent.
- A local branch vs a base branch: `git diff <base>...HEAD`.
- The working tree (uncommitted changes): `git diff` plus `git status` for untracked files.
- A specific commit range: `git diff <a>..<b>`.

If the scope is ambiguous, **ASK the user** before starting. Do not assume.

## Sequential flow

For each topic, in numeric order from `topics/`:

1. **Applicability** — determine whether the topic applies to this diff (some topics apply only when the diff touches certain code, e.g., Concurrency, Backwards compatibility). If not applicable, mark the topic SKIPPED and continue.
2. **Parameters** — read parameters for this topic via the protocol in [parameters.md](parameters.md). If a parameter is missing, ask the user and offer to persist the answer.
3. **Check** — perform the checks listed in the topic file against the diff.
4. **Collect findings** — every issue found becomes a finding (format below).
5. **Decide outcome** (see next section).
6. **Branch** — depends on the **flow mode** (see [parameters.md](parameters.md) `flow`):
   - In **`stop` mode** (default for local): if outcome is **BLOCKED**, STOP the review and produce the final report. Otherwise, continue to the next topic.
   - In **`continue` mode** (default for CI): always continue to the next topic, regardless of outcome. The blocking findings are still recorded; the final report's overall outcome will be BLOCKED if any topic was BLOCKED.

## Topic outcomes

| Outcome | Meaning |
|---|---|
| **PASSED** | No findings. |
| **ADVISORY** | Findings present, but the topic's effective blocking setting is ADVISORY. Findings included in the final report; review continues. |
| **BLOCKED** | Findings present AND the topic's effective blocking setting is BLOCKING. Review stops. |
| **SKIPPED** | Topic does not apply to this diff (per its own applicability rules). |

The "effective blocking setting" is the topic's default unless the parameters file overrides it. See [parameters.md](parameters.md).

## Finding format

Every finding MUST include these fields:

```
file: <path/to/file>
line: <n>            # or lines: <a>-<b>
severity: BLOCKING | WARNING | INFO
rule: <topic-id> / <specific-check>
message: <one-line description of the issue>
fix: <one-line suggested remediation>
```

- **BLOCKING** is reserved for findings from a BLOCKING topic (or a topic forced to BLOCKING for this project).
- **WARNING** is the default for findings from ADVISORY topics.
- **INFO** is for purely informational notes (e.g., "this file grew by 40%").

Findings MUST cite a precise location. If a finding is "this method is too long", point to the method's start line. If it spans, use `lines:`.

## Final report

At the end of every review — whether completed or stopped at a blocking topic — emit a single structured report. The report shape is the same in both flow modes; only the contents of "Not run" differ:

- **`stop` mode**: topics after the BLOCKED one appear under "Not run".
- **`continue` mode**: every topic ran; "Not run" is empty (omit the section).



```
# Review Report

Diff: <scope description, e.g. "PR #234: feat/orders-checkout">
Files changed: <N>
Outcome: PASSED | BLOCKED at <topic-id> | COMPLETED WITH ADVISORIES

## 01-quality-commands — PASSED
## 02-diff-scope — ADVISORY (2 findings)
  - <file:line> [WARNING] <rule>: <message>
  - ...
## 03-security — BLOCKED (1 finding)
  - <file:line> [BLOCKING] <rule>: <message>
  - Fix: <one-line suggested fix>

## Skipped
- 06-concurrency (no shared state in diff)
- 15-backwards-compatibility (no public surface changes)

## Not run (review stopped at 03-security)
- 04-correctness
- 05-error-handling
- ...
```

The structure is mandatory; the formatting can adapt to the project's preferred report style (Markdown, JSON, plain text) — confirm via parameters.

## Flow mode resolution

Before starting the review, the agent MUST establish the flow mode:

1. **Explicit user instruction** for this run (e.g. "run in CI mode") — wins over everything else.
2. **`CI=true` environment variable** → use `flow.modes.ci` from the parameters file.
3. **`flow.default`** from the parameters file.

If the parameters file has no `flow` section, ask the user once and persist their choice (see [parameters.md](parameters.md)).

The chosen mode is stated in the final report so the reader knows whether "all topics ran" or "review stopped early".

## Running a single topic

The agent SHOULD accept "review only topic X" requests. When running a single topic:

- Skip applicability and run the topic regardless (the user asked for it explicitly).
- Still gather and persist parameters per [parameters.md](parameters.md).
- Produce a one-topic report; do not pretend the other topics passed.

## Resuming a stopped review

If a review stopped at a BLOCKING topic and the author has pushed fixes, the agent SHOULD by default **re-run from topic 01**. Earlier-passing topics may regress with the new commits.

If the user explicitly requests "resume from topic N", run from N onward — but include a one-line note in the report: "Earlier topics not re-run; their results are stale."

## Things the reviewer agent MUST NOT do

- **Do not edit code as part of the review.** Suggest fixes; let the author apply them. The agent only edits if the user explicitly asks for a follow-up "now apply the fixes" step.
- **Do not lower a topic's severity to make the review pass.** If a topic is BLOCKING and has findings, the review is BLOCKED. The user may change the parameter file to demote it — but the agent does not do this unilaterally.
- **Do not skip a topic that applies.** If a topic applies and the agent can't perform the check (missing tool, missing parameter, etc.), surface the gap and ask — don't silently mark PASSED.
- **Do not invent findings.** Every finding cites a real file and line in the diff. No "consider whether..." vague advice in the findings list; that belongs in a separate suggestions section if at all.
