# AGENTS.md

## Purpose
This project is a Python application focused on explicit types, predictable data flow, and low-surprise code.
The goal is to keep business logic easy to test, easy to refactor, and easy for both humans and LLMs to understand.

## Stack
- Python 3.12+
- Postgres as the database
- pytest for tests
- Ruff for linting and formatting
- Pyright or mypy for type checking
- Pydantic or dataclasses for structured data
- uv or pip for package management

## Architecture
- `app/` or `src/`: application code
- `core/`: pure domain logic and business rules
- `services/`: orchestration logic
- `models/`: typed data models
- `db/` or `repositories/`: database access
- `api/` or `routes/`: HTTP handlers / endpoints
- `tests/`: automated tests

## Hard Rules
- Use Postgres for all persistent relational storage.
- Public functions must include type hints for parameters and return values.
- Prefer structured models over raw `dict[str, Any]`.
- Do not introduce hidden global state.
- Do not perform database access directly inside route handlers unless the project already explicitly does this.
- Do not mix business logic with HTTP or CLI glue code.
- Do not use broad `except Exception:` unless re-raising with meaningful context.
- Do not use bare `except:`.
- Do not add new dependencies unless necessary.
- Do not modify environment variable names, schemas, or external API contracts unless explicitly asked.

## Preferred Patterns
- Prefer small, single-purpose functions.
- Prefer explicit intermediate variables over dense one-liners.
- Prefer pure functions in `core/` where possible.
- Prefer dependency injection over hard-coded singletons.
- Prefer Pydantic models or dataclasses for validated data flow.
- Prefer explicit return types over returning mixed shapes.
- Prefer `pathlib.Path` over manual string path handling.
- Prefer SQL parameterization; never build SQL with string concatenation.

## Avoid
- Raw untyped dictionaries crossing multiple layers
- Hidden mutation of input parameters
- Import-time side effects
- Circular imports
- Functions that return different shapes depending on branch
- Catching exceptions and silently ignoring them
- Large route handlers with embedded business logic
- Magic constants without naming or explanation

## Data Contracts
- Every external input should be validated at the boundary.
- Internal domain objects should have stable, typed fields.
- Database row shape must not leak directly into unrelated layers.
- If a function can fail in an expected way, prefer an explicit result shape or a documented exception contract.

## Side Effects
- `core/` should remain pure where practical.
- File I/O belongs in infrastructure helpers.
- Database access belongs in repository / db layers.
- HTTP requests to external systems belong in gateway / client modules.
- Time, randomness, and environment access should be isolated when practical.

## Error Handling
- Validate inputs early.
- Raise specific exceptions, not generic ones.
- Include useful context when re-raising.
- Do not suppress errors unless there is an explicit reason.
- Recoverable failures should be returned or surfaced consistently.

## Testing
- Add or update tests for behavior changes.
- Test pure business logic before integration behavior where possible.
- Prefer focused unit tests over oversized end-to-end tests for small logic changes.
- Add regression tests for bug fixes.

## Validation
Run these before finalizing:
- `ruff check .`
- `ruff format --check .`
- `pytest`
- `pyright`
- project-specific migration or startup validation if relevant

## Edit Scope
Safe to change for normal feature work:
- `core/`
- `services/`
- `models/`
- `tests/`

Be careful when changing:
- database schema / migrations
- auth logic
- environment loading
- deployment config
- API contracts

## Output Expectations
When making changes:
1. Preserve existing architecture.
2. Explain tradeoffs briefly if a design choice is non-obvious.
3. Keep diffs minimal and local.
4. Do not rewrite unrelated files.
5. Include tests when behavior changes.

## Examples
Good:
- Add a typed model for request parsing.
- Move calculation logic from route handler into `core/`.
- Add a repository method instead of inline SQL in multiple places.

Bad:
- Add new logic directly in `main.py`.
- Pass raw database rows through the whole app.
- Return `None`, `False`, or a string message interchangeably from one function.
