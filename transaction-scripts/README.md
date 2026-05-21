# Transaction Scripts Pack

A set of rules for AI coding agents writing code in the **Transaction Script** style (Fowler, *Patterns of Enterprise Application Architecture*).

## What this pack is for

Use this pack when adding or editing code in a **module** that organizes business logic as **procedures, one per business operation** — not as a rich domain model. Each script reads input, talks to the database, applies rules inline, writes results, returns a response.

A single codebase MAY mix packs across modules: different modules can follow different packs. The rules in this pack apply **within** a Transaction Script module and do not constrain code in modules governed by other packs. When working in a Transaction Script module, follow these rules; when working in a module governed by a different pack, follow that pack instead.

This style fits modules where:

- The domain is shallow: rules are few, mostly CRUD-ish, and don't share much behavior.
- Operations are independent: a "create order" script doesn't need to reuse logic from "cancel order" beyond shared queries.
- Speed of delivery matters more than long-term modeling investment.

If a module has deep invariants, lots of cross-entity rules, or behavior that needs to be reused across many operations, **Transaction Script is the wrong choice for that module** — use a domain model instead.

## How to use this pack

Load all files in this directory. They are directive — written as rules the agent should follow when adding or modifying code in a module governed by this pack.

**Before** any coding task: confirm this pack actually governs the module being edited — see [applicability.md](applicability.md).

Two cross-cutting rules apply to **every** coding task under this pack:

- **Reuse the project's existing tools** (validation, DB access, logging, etc.) — see [tooling.md](tooling.md).
- **Run the project's quality checks** (lint, tests, type-check, build) after every coding task before reporting it complete — see [verification.md](verification.md).

| File | What it covers |
|---|---|
| [applicability.md](applicability.md) | When this pack applies — identifying a Transaction Script module. |
| [core.md](core.md) | The core pattern: structure, naming, boundaries, error handling. |
| [data-access.md](data-access.md) | How a script talks to the database: Row Data Gateway, Table Data Gateway, Table Module. |
| [authorization.md](authorization.md) | Where authZ checks belong in a script (coarse vs. fine-grained, TOCTOU). |
| [side-effects.md](side-effects.md) | External calls, events, idempotency, concurrency. |
| [observability.md](observability.md) | What to log at the script boundary; what never to log. |
| [module-layout.md](module-layout.md) | File and folder structure within a module. |
| [testing.md](testing.md) | How to test transaction scripts. |
| [tooling.md](tooling.md) | How to pick tools for validation, DB access, logging, etc. — reuse what the project already has. |
| [verification.md](verification.md) | Run the project's quality-check commands after every coding task. |

## Conventions in this pack

- **MUST / SHOULD / MAY** follow RFC 2119 meanings.
- Examples are in language-agnostic pseudocode. Adapt to the project's actual language and libraries.
- Rules describe the *target shape* of code. When editing existing code that doesn't match, follow the surrounding style unless the user asks for refactoring.
