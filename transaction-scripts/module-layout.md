# Module Layout: File and Folder Structure

A Transaction Script module benefits from a predictable file layout. A reader should know where to find scripts, where to find data-access code, and where to find tests, without exploring.

## Defer to the project first

Before proposing any layout, check what the project already uses (the [tooling.md](tooling.md) protocol applies):

1. **If neighboring modules follow a layout convention**, adopt it.
2. **If the module being edited already has a layout**, keep it. Do not refactor file structure as a side effect of adding a new script.
3. **If no convention exists** and the module is new or empty, propose the default below and confirm with the user before creating files.

## Default layout (when proposing)

```
<module>/
  scripts/
    placeOrder.<ext>
    cancelOrder.<ext>
    ...
  data/
    orders.<ext>
    customers.<ext>
    ...
  types/                 # request/response DTOs, shared types
    requests.<ext>
    responses.<ext>
  tests/
    scripts/
      placeOrder.test.<ext>
      ...
    factories/
      orders.<ext>
      customers.<ext>
  index.<ext>            # module's public surface
```

Common variants the agent SHOULD accept without challenge if the project uses them:

- **Co-located tests**: `scripts/placeOrder.<ext>` next to `scripts/placeOrder.test.<ext>`.
- **Feature folders**: `<module>/orders/` containing both `placeOrder.<ext>` and `data.<ext>` per feature.
- **Flat scripts**: `<module>/<operation>.<ext>` with no `scripts/` subdirectory.

## Naming rules

- **Scripts**: one file per operation, named for the operation in verb-phrase form: `placeOrder`, `cancelReservation`, `transferFunds`. Match the script's function name to the file name.
- **Gateways**: one file per table, or per closely-related table group. Named for the table or aggregate: `orders`, `customers`, `inventory`.
- **DTOs / types**: separate file when reused across operations; inline in the script file when used only by that script.
- **Tests**: mirror the script name with a `.test` (or project-equivalent) suffix.

## The module's public surface

The module SHOULD export only the script entry points (and the request/response types those scripts use) from its `index.<ext>` or equivalent. Gateways, validation schemas, and internal helpers are **module-private** — other modules MUST NOT import them.

If another module needs something currently internal, surface it to the user before exporting. Often the right answer is to add a script that wraps the operation rather than expose internals.

## What NOT to do

- **Do not create a new directory per script.** A script is a file, not a subsystem.
- **Do not split a single operation across multiple files** ("validator file + handler file + business-logic file"). The script is one procedure; keep it in one file.
- **Do not place cross-module helpers inside this module's folder.** If a helper is genuinely shared, surface it to the user and decide where it should live.
