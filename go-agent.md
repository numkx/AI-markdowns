# AGENTS.md

## Purpose
This project is a Go application designed for clarity, explicit error handling, and maintainable package boundaries.
The goal is to keep code idiomatic, testable, and easy for humans and LLMs to extend safely.

## Stack
- Go 1.22+
- Postgres as the database
- standard library first
- `go test` for tests
- `go fmt` / `gofmt`
- `go vet`
- optional: `golangci-lint`
- optional: `sqlc`, `pgx`, or `database/sql`

## Architecture
- `cmd/`: entrypoints
- `internal/`: private application code
- `internal/core/` or `internal/domain/`: domain logic
- `internal/service/`: orchestration logic
- `internal/store/` or `internal/repository/`: data access
- `internal/http/`: HTTP transport layer
- `pkg/`: only if code is intended for external reuse
- `migrations/`: database migrations
- `tests/` or package-local `_test.go` files: tests

## Hard Rules
- Use Postgres for relational persistence.
- Keep `cmd/` thin.
- Do not place business logic in HTTP handlers.
- Always check returned errors.
- Do not panic for expected runtime failures.
- Do not introduce package cycles.
- Prefer standard library packages unless there is a clear reason not to.
- Do not change DB schema, wire formats, or public interfaces unless explicitly asked.
- Do not add concurrency unless it is needed and justified.

## Preferred Patterns
- Return explicit values and `error`.
- Keep interfaces small and define them where they are consumed.
- Accept `context.Context` for request-scoped or external operations.
- Prefer constructors like `NewService(...)`.
- Keep structs focused and cohesive.
- Prefer composition over inheritance-style patterns.
- Keep package responsibilities narrow and explicit.
- Use table-driven tests when it improves coverage and clarity.

## Avoid
- God packages
- Large files with multiple unrelated responsibilities
- Exporting symbols unnecessarily
- Global mutable state
- Hidden init-time behavior
- Swallowing errors
- Overusing interfaces where concrete types are enough
- Unnecessary abstraction for tiny code paths

## Data Contracts
- Validate external input at boundaries.
- Keep transport models separate from database models when helpful.
- Keep domain rules in domain/service packages, not in handlers.
- Be explicit about nullable fields and zero-value behavior.
- Do not pass `map[string]any` through core flows when a struct should exist.

## Error Handling
- Wrap errors with context using `fmt.Errorf("...: %w", err)`.
- Return early on failure.
- Use sentinel errors sparingly and only when they support meaningful branching.
- Do not log and return the same error multiple times unless there is a clear boundary reason.
- Avoid panic except for truly unrecoverable startup conditions.

## Concurrency
- Prefer simple sequential code unless concurrency materially helps.
- When using goroutines, define ownership and shutdown behavior clearly.
- Avoid shared mutable state where channels or clearer ownership can be used.
- Ensure context cancellation is respected for request-bound work.

## Testing
- Add or update `_test.go` files for behavior changes.
- Prefer package-local tests close to the code under test.
- Use table-driven tests for pure logic where appropriate.
- Add regression coverage for bug fixes.
- Mock sparingly; prefer small real collaborators when practical.

## Validation
Run these before finalizing:
- `gofmt -w .`
- `go test ./...`
- `go vet ./...`
- `golangci-lint run` if configured

## Edit Scope
Safe to change for most tasks:
- `internal/domain/`
- `internal/service/`
- `internal/http/`
- tests

Be careful when changing:
- `cmd/`
- migrations
- auth
- concurrency-heavy code
- public exported APIs
- deployment config

## Output Expectations
When making changes:
1. Keep package boundaries intact.
2. Keep entrypoints thin.
3. Prefer minimal diffs.
4. Add tests for changed behavior.
5. Use idiomatic Go, not patterns imported from other languages.

## Examples
Good:
- Add a service method and call it from an HTTP handler.
- Introduce a small repository method for a new query.
- Add a typed request/response struct.

Bad:
- Put SQL directly in handlers.
- Ignore returned errors.
- Add broad interfaces before they are needed.
- Put unrelated utilities into a shared misc package.
