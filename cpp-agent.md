# AGENTS.md

## Purpose
This project is a C++ application focused on correctness, explicit ownership, maintainable abstractions, and predictable module boundaries.

The goal is to keep the codebase readable, testable, efficient, and safe for humans and LLMs to extend without introducing hidden behavior, fragile lifetime bugs, or unnecessary complexity.

Agents should preserve clarity, RAII-based resource management, strong type usage, and low-surprise design.

---

## Stack
- C++20 unless the project specifies another standard
- standard library first
- CMake or another explicit build system
- PostgreSQL for relational persistence when a database is used

Possible tooling depending on the project:
- `g++` or `clang++`
- `cmake`
- `ctest`
- `clang-tidy`
- `cppcheck`
- `asan` / `ubsan`
- `gdb` or `lldb`
- test frameworks such as Catch2 or GoogleTest

---

## Architecture
Typical structure:

src/
    main.cpp
    app/
    domain/
    services/
    repositories/
    io/
    db/
    net/
    util/

include/
    app/
    domain/
    services/
    repositories/
    io/
    db/
    net/
    util/

tests/

Common responsibilities:

- `main.cpp`: startup and wiring only
- `domain/`: core types, invariants, and business rules
- `services/`: orchestration and application logic
- `repositories/`: persistence abstractions and implementations
- `io/`: file I/O, parsing, serialization
- `db/`: database integration
- `net/`: networking
- `util/`: small shared helpers

Keep these layers separated.  
Do not place unrelated responsibilities into one large file or class.

---

## Hard Rules
- Keep `main.cpp` thin.
- Prefer RAII for resource management.
- Do not use raw `new` and `delete` in normal application code unless there is a strong, explicit reason.
- Do not leak resources.
- Do not use dangling references or pointers.
- Do not return references to temporaries or local variables.
- Do not ignore error handling strategy.
- Do not place business logic directly in HTTP, CLI, GUI, or DB glue layers.
- Do not weaken types just to make code compile.
- Do not add dependencies unless necessary.
- Do not change public interfaces, file formats, schemas, or environment variable names unless explicitly instructed.
- PostgreSQL must be used for relational persistence when a relational database is required.

---

## Preferred Patterns
- Prefer small, focused classes and functions.
- Prefer value semantics unless shared ownership is truly required.
- Prefer `std::unique_ptr` over `std::shared_ptr` by default.
- Prefer `std::optional` when absence is a valid non-error state.
- Prefer `std::variant` or enums over stringly typed branching.
- Prefer `const` correctness.
- Prefer explicit constructors when implicit conversion would be risky.
- Prefer RAII wrappers for files, sockets, locks, DB handles, and other resources.
- Prefer standard library containers and algorithms before custom structures.
- Prefer clear interfaces and composition over deep inheritance hierarchies.
- Prefer narrow, intention-revealing APIs.

---

## Avoid
- giant god classes
- hidden ownership
- broad mutable global state
- raw owning pointers
- manual memory management when RAII would solve it
- overusing inheritance where composition is simpler
- deeply nested control flow when helpers or early returns improve clarity
- stringly typed state and flags
- exposing internal implementation details without reason
- unnecessary template complexity for simple code paths

---

## Ownership and Lifetime
- Every resource must have a clear owner.
- Prefer automatic storage duration when practical.
- Use `std::unique_ptr` for exclusive ownership.
- Use `std::shared_ptr` only when shared lifetime is truly required and justified.
- Use raw pointers or references for non-owning access when lifetime is already controlled elsewhere.
- Document ownership transfer in APIs when it is not obvious.
- Avoid storing references with unclear lifetime guarantees.
- Be careful when returning views, spans, iterators, and references.

---

## Error Handling
- Use a consistent project-wide error handling strategy.
- For recoverable errors, prefer explicit result handling rather than hidden failure.
- Use exceptions only if the project already uses them consistently and intentionally.
- If exceptions are used, keep them for exceptional cases and maintain strong exception safety where practical.
- If exceptions are not used, return explicit status/result types consistently.
- Do not silently swallow errors.
- Add context when propagating failures if it improves debugging.
- Validate external input at boundaries.

Examples:
- status enums plus output values
- result-like structs
- exceptions with clear domain-specific meaning where the project convention allows them

---

## Class Design
- Keep classes focused on one responsibility.
- Prefer simple aggregates for plain data.
- Use classes to enforce invariants when behavior and validation belong together.
- Keep public interfaces small.
- Minimize mutable state.
- Prefer non-member helper functions when they better express a stateless operation.
- Avoid large inheritance trees unless the design clearly requires polymorphism.
- Use virtual functions only where runtime polymorphism is actually needed.

---

## Header and API Design
- Keep headers minimal and stable.
- Prefer forward declarations when they reduce coupling appropriately.
- Avoid unnecessary includes in headers.
- Separate interface from implementation when useful.
- Document ownership, mutability, threading, and lifetime expectations where needed.
- Use include guards or `#pragma once` according to project convention.
- Avoid exposing implementation-heavy details in public headers unless required.

---

## Data Contracts
- Use structs or classes for meaningful entities.
- Use enums for finite states.
- Use stronger domain types when plain integers or strings are ambiguous.
- Keep transport, persistence, and domain models separate when helpful.
- Validate external input early.
- Encode invariants in constructors, factory functions, or validation helpers where practical.

Examples:
- `UserId` wrapper type instead of passing raw integers everywhere
- enum class for status values
- validated constructors for constrained fields

---

## Standard Library and Algorithms
- Prefer standard library facilities before custom implementations.
- Use `std::vector`, `std::string`, `std::array`, `std::unordered_map`, `std::map`, and other standard containers appropriately.
- Prefer range-based loops where they improve readability.
- Prefer standard algorithms when they make intent clearer.
- Do not force algorithm usage if a simple loop is clearer.
- Keep performance considerations real, not speculative.

---

## Concurrency
If the project uses concurrency:

- add concurrency only when needed
- define ownership and synchronization clearly
- avoid broad shared mutable state
- use RAII for locks
- keep critical sections small
- document lock ordering if multiple locks exist
- ensure shutdown, cancellation, and cleanup behavior are defined
- avoid data races and hidden thread interactions

Do not introduce concurrency casually.

---

## Database Rules
If this project uses a database:

- PostgreSQL is the required relational database.
- Keep database logic inside dedicated modules such as `db/` or `repositories/`.
- Parameterize queries.
- Keep schema changes in migrations if the project uses them.
- Do not place database logic directly in unrelated application layers.
- Clean up statements, transactions, and result resources through RAII or explicit wrappers.
- Keep domain logic separate from SQL or ORM glue.

---

## I/O and Parsing Rules
If this project reads files, stdin, network data, or external formats:

- validate external input
- separate parsing from business logic
- fail clearly on malformed input
- check stream and file operation states
- avoid assuming trusted input shape
- keep serialization and deserialization rules explicit

---

## Testing
- Add or update tests for behavior changes.
- Prefer unit tests for domain and service logic.
- Add integration tests for DB, I/O, or network boundaries when relevant.
- Add regression tests for bug fixes.
- Test error paths, not just success paths.
- Test boundary conditions and invalid input cases.
- Keep tests focused and readable.

---

## Validation
Run these before finalizing when available:

- configure and build the project
- run tests
- run formatting if configured
- run static analysis if configured
- run sanitizer builds if configured

Typical commands depend on the project.

Examples:
- `cmake -S . -B build`
- `cmake --build build`
- `ctest --test-dir build`
- `clang-tidy`
- `cppcheck`

If the project supports sanitizers, also use the relevant build and test flow.

---

## Edit Scope
Safe to modify for most tasks:

- `src/domain/`
- `src/services/`
- `src/io/`
- `src/repositories/`
- tests

Be cautious when modifying:

- `main.cpp`
- public headers
- ownership boundaries
- shared utility code
- concurrency-heavy code
- database schema or DB integration
- public API contracts
- serialization formats

---

## Output Expectations
When proposing changes:

1. preserve module boundaries
2. keep ownership and lifetime rules clear
3. keep diffs minimal and local
4. add or update tests when behavior changes
5. use idiomatic modern C++
6. avoid unsafe shortcuts and unnecessary abstraction
7. explain non-obvious ownership, lifetime, or exception-safety choices briefly when needed

---

## Task Patterns

### Add a new module
1. define the responsibility clearly
2. add header and implementation files
3. expose a minimal public API
4. keep implementation details internal
5. add tests
6. update build files if needed

### Add a new feature
1. define or update domain types
2. add service logic
3. add repository or I/O integration if needed
4. wire into application flow
5. handle errors consistently
6. add tests
7. run validation

### Fix a bug
1. reproduce the issue
2. identify whether it is logic, lifetime, ownership, parsing, or concurrency related
3. add a regression test if practical
4. make the minimal fix
5. verify error handling and resource safety
6. run validation

### Add database-backed functionality
1. define schema or query change
2. update DB or repository layer only
3. parameterize queries
4. map DB results into explicit domain or data structs
5. ensure resources are cleaned up correctly
6. add tests
7. run validation

---

## Examples

### Good Changes
- replacing a raw owning pointer with `std::unique_ptr`
- introducing an `enum class` instead of string flags
- moving business logic out of a handler and into a service
- adding a small RAII wrapper for a resource
- reducing header coupling with forward declarations where appropriate

### Bad Changes
- adding raw `new` and `delete` without a strong reason
- hiding ownership in ambiguous pointer APIs
- using `std::shared_ptr` everywhere by default
- mixing parsing, I/O, and business logic in one large class
- introducing deep inheritance for a simple problem
