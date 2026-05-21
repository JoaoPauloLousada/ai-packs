# Tooling: Use What the Project Already Has

Transaction Scripts are deliberately thin — most of a script's lines are calls into the project's existing tools for validation, DB access, HTTP handling, logging, error types, ID generation, and similar concerns. **This pack does NOT prescribe specific tools for those concerns. The agent MUST adopt whatever the project already uses.**

This is especially important in brownfield projects where conventions are already set. Introducing a new library inside a single script fragments the codebase and undermines the consistency this pack exists to provide.

## The rule

Before writing code for any concern, follow this protocol:

1. **Scan** the project — especially the target module and its neighbors — for existing tools used for the concern in question.
2. **If a single tool is clearly in use**: confirm with the user that the same tool should be used here. Do not silently adopt — confirm.
3. **If multiple competing tools are in use** across the project: surface the options, note any pattern you spotted, and ask which one applies in this module.
4. **If no tool is in use for that concern**: ask the user which tool to use. Do NOT pick one yourself, and do NOT default to a "popular" choice.

The agent MUST NOT introduce a new library or framework for any of these concerns without explicit user confirmation, even if a widely-used default exists.

## Concerns to check

When writing or editing a transaction script, the following concerns commonly need a tool. Check each one against the project before writing the code:

- **Input validation**: Zod, Joi, Yup, Valibot, class-validator, Pydantic, FluentValidation, etc.
- **HTTP request parsing / handler shape**: Express, Fastify, NestJS, Koa, FastAPI, Flask, ASP.NET controllers, etc.
- **Database access**: raw SQL via driver, Knex, Prisma, Drizzle, TypeORM, MikroORM, SQLAlchemy, Dapper, Entity Framework, etc.
- **Transaction management**: usually part of the DB library, but sometimes wrapped. Confirm how transactions are opened, committed, and rolled back in this project.
- **Result / error types**: thrown exceptions, custom error classes, `Result` / `Either` types (neverthrow, fp-ts), discriminated unions, etc.
- **Logging**: pino, winston, bunyan, structlog, the standard logger, etc.
- **ID generation**: UUIDv4, UUIDv7, ULID, cuid, DB-generated.
- **Time / clock**: native date types, Luxon, day.js, a clock abstraction.

If a concern is needed for a script but isn't on this list, apply the same rule: scan, confirm, or ask.

## How to phrase the confirmation

When an existing tool is found, ask briefly and proceed if confirmed:

> I see this project uses **Zod** for input validation in [path/to/example]. Should I use Zod for the validation in `placeOrder`?

When no tool is in use:

> I don't see an existing validation library in this module or its neighbors. What should I use for input validation in `placeOrder`?

Keep these confirmations concise — one concern per question, with a pointer to where the tool was seen in use.

## What "in use" means

A tool counts as "in use" when it's:

- Listed in the project's dependency manifest **and**
- Actually used in production code paths (not just in tests, demos, or vendored examples).

A tool that appears only in `devDependencies` or in commented-out code does NOT count as in use — treat it as absent and ask.
