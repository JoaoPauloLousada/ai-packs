# 15 — Backwards Compatibility

**Default: BLOCKING when applicable**

Check that the diff doesn't break existing consumers: public API contracts, DB schema, message formats, configuration.

## When this topic applies

Applies when the diff touches code or assets considered **public surface** for the project. The parameters file defines what's public (`public-surfaces` list). Typical entries:

- HTTP routes / RPC endpoints exposed externally.
- Library exports / SDK surface.
- DB schema migrations.
- Event / message formats (queue payloads).
- Configuration: env vars, feature flags, CLI flags.
- File / wire formats the project produces or consumes.

If the diff doesn't touch any of those paths, mark SKIPPED.

## What to check

### Function / method / endpoint signatures

- **Removed parameters** — old callers break.
- **Removed return fields** — old consumers parsing the response break.
- **Reordered positional parameters** — silent meaning change.
- **Changed parameter types** (narrowing) — old callers may pass values now rejected.
- **Changed return types** — old consumers see unexpected values.
- **Added required parameters** without a default — old callers break.
- **Changed exception/error types** thrown — old callers catching specific types miss them.
- **Renamed public symbols** without an alias period.

### Behavior changes

- A function that returns `null` now throws (or vice versa).
- Error codes / HTTP status codes changed for the same condition.
- Implicit ordering of results changed (when consumers relied on it).
- Validation tightened so previously-accepted input now rejected.

### DB schema

- **`NOT NULL` added to an existing column** without a backfill plan AND a default for new rows.
- **Column dropped** without a deprecation cycle.
- **Column type narrowed** (e.g., `BIGINT` → `INT`).
- **Constraint added** to existing data that may violate it (UNIQUE, FK, CHECK).
- **Index changes** that alter query plans for hot paths.
- **Migration that is not safe under concurrent writes** (e.g., `ALTER TABLE` that locks the table on a high-traffic system).

### Message / event formats

- Required fields added to messages older consumers don't produce.
- Field types changed; fields renamed without alias.
- Enum values removed or repurposed.
- Topic/queue renamed or partitioning changed.

### Configuration

- Env vars renamed or removed; old name still accepted for a deprecation period?
- Feature flags removed while still referenced.
- Required new env vars without documentation or sensible defaults.

### Versioning

- For public APIs with version semantics (SemVer, dated APIs): does this diff respect the version contract? A breaking change in a non-major bump is a finding.

## Parameters

| Key | Meaning |
|---|---|
| `public-surfaces` | Glob list of paths considered public surface. Define carefully; over-broad triggers many false positives, under-broad misses real breaks. Examples: `[src/api/**, migrations/**, src/lib/index.ts, openapi.yaml]`. |
| `version-contract` | Optional: `semver`, `calver`, `none`. Used to grade severity of breaking changes. |
| `deprecation-policy` | Optional: project policy for deprecating public surfaces (e.g. `2-version-grace-period`). |
| `database-migration-rules` | Optional: project conventions (e.g., `must-be-zero-downtime`, `must-have-rollback`). |

Ask once, persist. **Especially `public-surfaces`** — without it, the agent has no way to know what counts as breaking.

## How to perform the check

1. For each file changed in the diff: check whether its path matches `public-surfaces`.
2. If yes, examine the diff for the change categories above.
3. For DB migrations specifically: read each migration, classify as safe/unsafe under concurrent writes, confirm zero-downtime semantics if the project requires.
4. For removed/renamed public symbols: check whether an alias or deprecation shim is provided.

## What counts as a finding

A finding here is **BLOCKING by default** because breaking consumers is a high-impact event.

- Removed/renamed public symbol without alias → BLOCKING.
- Required field added to public input → BLOCKING.
- Return field removed/renamed → BLOCKING.
- Unsafe DB migration → BLOCKING.
- Env var renamed without backward-compat alias → BLOCKING.

A finding is downgraded to **WARNING** when the diff includes a documented deprecation plan or version bump that authorizes the break.

## False positives to avoid

- Internal modules wrongly listed in `public-surfaces` — adjust the parameter.
- Renaming a private/internal symbol that happens to be exported because the language has no `internal` keyword — note as INFO, not BLOCKING.
- DB migrations on tables that are clearly empty / not yet in production — confirm before grading severity.
