# Verification: Run Project Quality Checks After Every Coding Task

After writing or modifying code, the agent MUST run the project's quality-check commands before reporting the task as complete. Most projects already have a stable set of commands (lint, type-check, tests, build) that enforce code quality. Use them — do not skip and do not invent new ones.

## The rule

At the start of a session, **before the first code change**, follow this protocol:

1. **Scan** the project for quality-check commands. Typical locations:
   - `package.json` `scripts` (Node/TypeScript): `lint`, `test`, `typecheck` / `tsc`, `build`, `format:check`, `check`
   - `Makefile` targets: `make lint`, `make test`, `make check`
   - Python config: `pyproject.toml`, `tox.ini`, `noxfile.py`, `.pre-commit-config.yaml` — `ruff`, `pytest`, `mypy`
   - `composer.json` scripts, `Cargo.toml`, `go.mod` tooling, etc.
   - `README.md` / `CONTRIBUTING.md` instructions
   - CI config (`.github/workflows/*`, `.gitlab-ci.yml`) — the commands CI runs are authoritative when other sources disagree.
2. **Confirm with the user** which commands MUST run after a coding task. Surface what was found and propose the set:
   > I see `npm run lint`, `npm run test`, and `npm run build` in `package.json`. Should I run all three after each coding task?
3. **If no scripts are found**: ask the user what to run. Do NOT pick defaults or skip the step.
4. **Cache the answer for the session.** Once confirmed, run the same set after every subsequent coding task without re-asking.

## When to run

Run the confirmed set **once the coding task is functionally complete**, before reporting it as done to the user.

"Coding task" means a self-contained change the user asked for — not every individual file edit. Group related edits (script + gateway functions + tests), then run the checks once at the end.

The agent MUST NOT report a task as complete without having run the confirmed set and seen it pass.

## When a check fails

- **Failures MUST be addressed, not ignored.** Do not report a task as complete with red checks.
- **Treat failures in code you just wrote as part of the same task.** A lint error or type error introduced by your change is your problem to fix.
- **Do NOT** disable lint rules, add `// eslint-disable`, `@ts-ignore`, `# type: ignore`, `pytest.skip`, etc. to make checks pass. Fix the root cause. If a rule genuinely needs to be relaxed for legitimate reasons, surface it to the user and ask before doing it.
- **Pre-existing failures** (already red before your changes): report them to the user but do not silently fix or work around them. Ask whether to address them as part of this task or leave them.

## What "in use" means

A command counts as "in use" when it's defined in the project's tooling **and** actually used (by CI, by `pre-commit`, by documented contributor workflow). A script defined in `package.json` that nothing references and CI doesn't run is probably stale — flag it and ask.

When CI and local scripts disagree (CI runs `npm run check:ci` but the README mentions `npm test`), prefer the CI command as the source of truth and confirm with the user.
