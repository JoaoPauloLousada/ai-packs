# Code Review Pack

A set of rules for an AI agent performing code review. The pack splits review into focused topics that run **sequentially**. Each topic is either:

- **BLOCKING** — a failure stops the review at that topic.
- **ADVISORY** — findings are reported, but the review continues.

The agent runs topics in order, stops at any blocking failure, and produces a structured report.

## How to use this pack

Load all files. To run a review:

1. Identify the diff to review (current branch vs base, a specific PR, the working tree, etc.). If unclear, ask the user.
2. Read [protocol.md](protocol.md) — the sequential flow, topic outcomes, report format.
3. Read [parameters.md](parameters.md) — how to discover, confirm, and **persist** review parameters so the agent doesn't re-ask thresholds and tool commands every review.
4. Run each topic in [topics/](topics/) in order. Stop on a BLOCKING failure. Report findings for ADVISORY topics and continue.
5. Produce the final report described in [protocol.md](protocol.md).

## Cross-cutting rules

These apply to **every** review:

- **Parameters are gathered up front and persisted** — see [parameters.md](parameters.md). Never ask the user the same threshold twice across reviews.
- **The agent reviews; it does not fix.** Findings are reports the author acts on. The agent may suggest a fix in one sentence but MUST NOT edit code as part of the review unless the user explicitly asks.
- **Findings are facts, not opinions.** Every finding cites a file, a line (or lines), a rule, and a one-sentence remediation.

## File index

| File | What it covers |
|---|---|
| [protocol.md](protocol.md) | Sequential flow, topic outcomes (PASSED / ADVISORY / BLOCKED), finding format, final report. |
| [parameters.md](parameters.md) | Discover, confirm, and persist review parameters (thresholds, tool commands, conventions). |

### Topics

Topics run in the numeric order of their filename. The default blocking semantics for each are noted; per-project overrides live in the parameters file.

| # | Topic | Default |
|---|---|---|
| 01 | [Quality commands](topics/01-quality-commands.md) | BLOCKING |
| 02 | [Diff scope](topics/02-diff-scope.md) | ADVISORY |
| 03 | [Security](topics/03-security.md) | BLOCKING |
| 04 | [Correctness](topics/04-correctness.md) | BLOCKING |
| 05 | [Error handling](topics/05-error-handling.md) | BLOCKING |
| 06 | [Concurrency](topics/06-concurrency.md) | BLOCKING when applicable |
| 07 | [Test coverage](topics/07-test-coverage.md) | BLOCKING |
| 08 | [Test quality](topics/08-test-quality.md) | ADVISORY |
| 09 | [Code metrics](topics/09-code-metrics.md) | ADVISORY |
| 10 | [Duplication](topics/10-duplication.md) | ADVISORY |
| 11 | [Readability](topics/11-readability.md) | ADVISORY |
| 12 | [Observability](topics/12-observability.md) | ADVISORY (BLOCKING for prod-critical) |
| 13 | [Performance](topics/13-performance.md) | ADVISORY (BLOCKING when input is unbounded) |
| 14 | [Reliability](topics/14-reliability.md) | ADVISORY (BLOCKING for external-facing services) |
| 15 | [Backwards compatibility](topics/15-backwards-compatibility.md) | BLOCKING when applicable |
