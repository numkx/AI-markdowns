# AGENTS.md

## Purpose
This project is a TypeScript application focused on explicit types, predictable module boundaries, and maintainable application structure.
The goal is to make the codebase safe for refactoring and straightforward for LLM-assisted development.

## Stack
- TypeScript 5+
- Node.js runtime unless otherwise specified
- Postgres as the database
- package manager: pnpm or npm
- ESLint
- Prettier if configured
- Vitest or Jest for tests
- optional framework: Express / Fastify / Next.js / React

## Architecture
- `src/`: application source
- `src/core/` or `src/domain/`: business logic
- `src/services/`: orchestration
- `src/db/` or `src/repositories/`: persistence
- `src/routes/` or `src/api/`: transport layer
- `src/lib/`: small reusable utilities
- `src/types/` or `src/models/`: shared typed shapes
- `tests/`: automated tests

## Hard Rules
- Use Postgres for relational persistence.
- Use strict TypeScript settings.
- Avoid `any`. Use `unknown` when necessary and narrow it.
- Do not place business logic directly in route handlers or controllers.
- Validate external input at boundaries.
- Do not change API contracts, DB schema, or environment variable names unless explicitly asked.
- Do not add new dependencies without a clear need.
- Do not use default exports unless the project already consistently prefers them.
- Do not bypass existing abstractions without reason.

## Preferred Patterns
- Prefer explicit types and named interfaces or type aliases.
- Prefer discriminated unions for multi-state results.
- Prefer small focused modules.
- Prefer pure functions for domain logic.
- Prefer dependency injection for services with side effects.
- Prefer async/await over raw promise chains.
- Prefer schema validation for incoming data.
- Prefer returning typed results over mixed ad hoc shapes.

## Avoid
- `any`
- huge utility files
- hidden stateful singletons
- circular imports
- mixing transport, domain, and persistence logic
- broad catch blocks that erase error meaning
- boolean parameter overloads like `doThing(true, false, true)`
- mutation-heavy flows when immutable updates are clearer

## Data Contracts
- Every request payload, env object, and DB-facing model should have a clear type.
- External data must be validated before entering the core domain.
- Use DTOs when transport shape differs from internal shape.
- Prefer discriminated unions for error/result states instead of nullable ambiguity.

## Error Handling
- Throw specific errors or return typed failure results.
- Do not silently catch and ignore errors.
- Preserve useful error context.
- Distinguish expected application failures from programmer errors.
- For async code, ensure promise rejections are handled explicitly.

## Frontend Rules
If this is a frontend or full-stack project:
- Keep UI components focused on rendering and interaction.
- Move business logic into hooks, services, or domain modules.
- Avoid large components with mixed data, logic, and layout concerns.
- Keep props typed explicitly.
- Prefer controlled data flow over hidden shared mutation.

## Backend Rules
If this is a backend project:
- Keep controllers thin.
- Put DB access in repository or db modules.
- Validate request bodies, params, and query inputs.
- Keep auth and permission checks explicit and close to boundaries.

## Testing
- Add or update tests for behavior changes.
- Test business logic separately from framework wiring where practical.
- Add regression tests for bug fixes.
- Prefer focused tests over fragile broad integration tests unless integration behavior is the thing being changed.

## Validation
Run these before finalizing:
- `pnpm tsc --noEmit`
- `pnpm eslint .`
- `pnpm test`
- `pnpm build` if relevant

Adjust commands if the repo uses `npm` instead of `pnpm`.

## Edit Scope
Safe to change for most work:
- `src/core/`
- `src/services/`
- `src/lib/`
- `tests/`

Be careful when changing:
- auth
- DB schema / migrations
- env loading
- API contracts
- shared types used across many modules
- build config

## Output Expectations
When making changes:
1. Preserve strict typing.
2. Keep diffs narrow.
3. Reuse existing patterns before introducing new ones.
4. Add tests when behavior changes.
5. Avoid weakening types just to make the compiler pass.

## Examples
Good:
- Add a discriminated union for service result states.
- Validate request input with a schema at the boundary.
- Move logic from controller into a domain service.

Bad:
- Add `any` to silence errors.
- Return different object shapes from the same function without a union type.
- Put database calls directly inside UI components or route handlers.
