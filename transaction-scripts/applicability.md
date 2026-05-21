# Applicability: When This Pack Applies

A codebase may contain multiple modules, each governed by a different pack. Before editing code, the agent MUST establish which pack applies to the module being edited. **The rules in this pack apply only inside modules governed by Transaction Scripts.**

## How to identify the pack governing a module

Check signals in this order. Stop at the first definitive signal:

1. **Explicit marker file** at the module root (e.g. `.aipack`, `aipack.json`, `AIPACK.md`, or similar). The project may declare which pack(s) govern a module in a dedicated file. Look for one before anything else.
2. **Module-level instruction files** at the module root (`README.md`, `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`). A statement like "this module follows the Transaction Scripts pattern" is authoritative.
3. **Repo-level config**, if the project keeps a single mapping of paths → packs.
4. **User instruction** in the current conversation.

If none of these are present, **ASK the user** before doing the work:

> I don't see a marker indicating which pack governs `<module>`. Should I treat it as a Transaction Scripts module, or another style?

## Caching for the session

Once a module's pack is established, the agent SHOULD remember it for the rest of the session and not re-ask on every edit within the same module. If the session touches multiple modules, identify each one the first time it is edited.

## Crossing module boundaries

This pack governs work **inside** a module. When a script in a Transaction Script module needs to coordinate with another module:

- Call only the **public surface** the other module exposes (its entry-point functions, its events, its queue contracts).
- Do not import the other module's internals (gateways, validators, helpers) regardless of which pack that module follows.
- If the other module is governed by a different pack, follow its conventions when reading or extending its public surface — not the rules in this pack.

## What NOT to do

- **Do NOT infer the pack from code style alone.** A module that "looks procedural" may be in transition, a refactor target, or an outlier. Inference is acceptable only when explicit signals are absent AND the user has confirmed inference is acceptable.
- **Do NOT silently apply this pack** to a module without a clear marker. The user's mental model of which modules use which pack is more accurate than what's visible in code.
- **Do NOT mix patterns from this pack into modules governed by other packs**, even if the change "would be simpler" that way. Each module's pack is the source of truth for code inside it.
