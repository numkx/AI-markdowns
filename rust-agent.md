# AGENTS.md

## Purpose
This project is a Rust application focused on correctness, explicit types, predictable ownership, and maintainable module boundaries.

The goal is to keep the codebase safe to refactor, easy to test, and straightforward for humans and LLMs to extend without introducing hidden behavior.

---

## Stack
- Rust stable
- Cargo for build and dependency management
- `cargo test` for tests
- `cargo fmt` for formatting
- `cargo clippy` for linting
- PostgreSQL for relational persistence when a database is used

Possible libraries depending on the project:
- web: `axum`, `actix-web`, `warp`
- database: `sqlx`, `tokio-postgres`, `diesel`
- serialization: `serde`
- async runtime: `tokio`
- error handling: `thiserror`, `anyhow`

---

## Architecture
Typical structure:

src/
    main.rs
    lib.rs
    config.rs
    domain/
    services/
    repositories/
    http/
    db/
    errors.rs

Common responsibilities:

- `main.rs`: startup and wiring only
- `lib.rs`: shared crate exports
- `config.rs`: configuration loading and validation
- `domain/`: core business types and rules
- `services/`: orchestration and application logic
- `repositories/`: persistence abstractions and implementations
- `http/`: handlers, routing, request/response mapping
- `db/`: SQL, database clients, migrations integration
- `errors.rs`: shared error types

Keep these layers separated.

---

## Hard Rules
- Keep `main.rs` thin.
- Do not place business logic directly in HTTP handlers.
- Prefer explicit types over loosely structured data.
- Do not use `unwrap()` or `expect()` in normal runtime paths.
- Panics are only acceptable for truly unrecoverable startup or invariant violations.
- Validate all external input at boundaries.
- Do not weaken type safety to make code compile.
- Do not introduce unnecessary `clone()` calls without reason.
- Do not add dependencies unless necessary.
- Do not change API contracts, schemas, or environment variable names unless explicitly instructed.
- PostgreSQL must be used for relational persistence when a relational database is required.

---

## Preferred Patterns
- Prefer small, focused modules.
- Prefer structs and enums over ad hoc tuples for meaningful data.
- Prefer explicit error types for expected failures.
- Prefer `Result<T, E>` for fallible operations.
- Prefer `Option<T>` only when absence is a valid non-error state.
- Prefer borrowing over cloning when practical.
- Prefer `&str` over `String` for borrowed inputs.
- Prefer domain types over passing raw strings and integers everywhere.
- Prefer constructor functions like `new(...)` when invariants need enforcement.
- Keep async boundaries explicit and justified.

---

## Avoid
- large god modules
- business logic in handlers
- unnecessary `pub`
- broad shared mutable state
- hidden side effects during module initialization
- `unwrap()` in request handling, parsing, database, or file I/O flows
- excessive cloning to bypass ownership thinking
- stringly typed logic when enums or structs should exist
- deeply nested match/if chains when smaller helper functions would clarify intent

---

## Data Contracts
- Validate external input at the boundary.
- Keep transport types separate from domain types when helpful.
- Keep database row models separate from public API response models when needed.
- Use structs for meaningful entities.
- Use enums for finite state and branching logic.
- Encode invariants in types whenever practical.

Examples:
- use `UserId` newtypes for important identifiers
- use enums for status fields
- use validated constructors for constrained values

---

## Error Handling
- Return `Result<T, E>` for fallible operations.
- Use specific error enums for domain or service failures.
- Use `thiserror` for structured application errors where appropriate.
- Use `anyhow` sparingly, typically at application boundaries or internal tools.
- Add context to propagated errors when it improves debugging.
- Do not swallow errors silently.
- Do not log and return the same error repeatedly at multiple layers unless there is a clear boundary reason.

---

## Ownership and Borrowing
- Prefer borrowing first, cloning second.
- Clone only when ownership transfer or isolation is actually needed.
- Pass references for read-only operations.
- Use owned values when the function must store, transform, or return ownership.
- Keep lifetimes simple by structuring code clearly rather than over-optimizing prematurely.

---

## Async and Concurrency
- Use async only where I/O or concurrency benefits are real.
- Keep async boundaries explicit.
- Avoid blocking operations inside async code.
- Use `tokio::spawn` only when task ownership, cancellation, and error handling are clear.
- Avoid shared mutable state unless synchronization is well justified.
- Prefer message passing or scoped ownership over broad shared locks.

---

## Database Rules
If this project uses a database:

- PostgreSQL is the required relational database.
- Use migrations for schema changes.
- Keep SQL or query code inside `db/` or `repositories/`.
- Do not place database logic directly in HTTP handlers.
- Parameterize queries.
- Add indexes deliberately.
- Keep schema changes backward compatible when possible.

---

## HTTP / API Rules
If this project exposes an API:

- Keep handlers thin.
- Validate request bodies, params, and query values at the boundary.
- Map transport models to domain/service models explicitly.
- Return consistent response shapes.
- Do not leak internal error details in public responses.
- Perform authentication before protected work.
- Perform authorization before privileged work.

---

## Testing
- Add or update tests for behavior changes.
- Prefer unit tests for core/domain logic.
- Add integration tests for repository, HTTP, or end-to-end flows when relevant.
- Add regression tests for bug fixes.
- Keep tests close to the code when practical.
- Use table-driven or case-driven patterns when they improve coverage and clarity.

---

## Validation
Run these before finalizing:

- `cargo fmt --check`
- `cargo clippy --all-targets --all-features -- -D warnings`
- `cargo test`

If the project uses SQLx offline checks or migrations, also run the relevant project commands.

---

## Edit Scope
Safe to modify for most tasks:

- `src/domain/`
- `src/services/`
- `src/http/`
- `src/repositories/`
- tests

Be cautious when modifying:

- `main.rs`
- config loading
- auth logic
- shared error types
- database schema and migrations
- public API contracts
- concurrency-heavy code

---

## Output Expectations
When proposing changes:

1. preserve module boundaries
2. keep startup code thin
3. keep diffs minimal and local
4. add or update tests when behavior changes
5. use idiomatic Rust rather than patterns copied directly from other languages
6. do not weaken ownership or type safety just to satisfy the compiler

---

## Task Patterns

### Add a new domain feature
1. define or update domain types
2. add service logic
3. add repository support if persistence is needed
4. add HTTP wiring if externally exposed
5. add tests
6. run validation

### Add a new API endpoint
1. define request and response types
2. validate input at the boundary
3. add handler
4. call service logic
5. map service result to response
6. add tests for success and failure cases

### Add database-backed functionality
1. add migration
2. update repository/db layer
3. update service logic
4. keep handlers thin
5. add tests
6. run validation

### Fix a bug
1. reproduce the issue
2. add a failing test if practical
3. make the minimal fix
4. verify no unrelated behavior changed
5. run validation

---

## Examples

### Good Changes
- add a domain enum instead of using raw strings
- move logic from an HTTP handler into a service
- replace an `unwrap()` in a runtime path with proper error handling
- add a repository method instead of embedding query logic in multiple places
- introduce a small newtype for an important identifier

### Bad Changes
- adding `unwrap()` to silence compiler friction
- putting business logic directly in route handlers
- cloning values repeatedly without reason
- exposing internal structs directly as public API responses
- using loosely typed maps where structs or enums should exist
