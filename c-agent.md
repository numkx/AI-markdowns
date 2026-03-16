# AGENTS.md

## Purpose
This project is a C application focused on correctness, explicit memory management, predictable control flow, and maintainable modular structure.

The goal is to keep the codebase readable, testable, portable where practical, and safe for humans and LLMs to modify without introducing hidden behavior or fragile resource bugs.

Agents should preserve clarity, ownership discipline, and low-level correctness.

---

## Stack
- C17 unless the project specifies another standard
- standard library first
- Make, CMake, or another explicit build system
- PostgreSQL for relational persistence when a database is used

Possible tooling depending on the project:
- `gcc` or `clang`
- `make` or `cmake`
- `gdb` or `lldb`
- `valgrind`
- `asan` / `ubsan`
- `clang-tidy`
- `cppcheck`

---

## Architecture
Typical structure:

src/
    main.c
    app/
    core/
    io/
    db/
    net/
    util/

include/
    app/
    core/
    io/
    db/
    net/
    util/

tests/

Common responsibilities:

- `main.c`: startup and high-level wiring only
- `core/`: pure logic and domain rules where practical
- `app/`: orchestration and application flow
- `io/`: file I/O and parsing
- `db/`: database access
- `net/`: networking code
- `util/`: small shared helpers

Keep responsibilities separated.  
Do not place unrelated logic into one large source file.

---

## Hard Rules
- Keep `main.c` thin.
- Do not ignore allocation failures.
- Do not leak memory.
- Do not use freed memory.
- Do not return pointers to stack-allocated data.
- Do not read uninitialized memory.
- Do not perform unchecked buffer writes.
- Do not use unsafe string handling without bounds control.
- Do not hide ownership rules.
- Do not place business logic directly in CLI, HTTP, or DB glue layers.
- Do not add dependencies unless necessary.
- Do not change public headers, binary interfaces, file formats, or schemas unless explicitly instructed.
- PostgreSQL must be used for relational persistence when a relational database is required.

---

## Preferred Patterns
- Prefer small, focused `.c` and `.h` modules.
- Prefer explicit structs for meaningful data.
- Prefer clear ownership rules for every allocated resource.
- Prefer passing buffer length alongside buffer pointers.
- Prefer returning status codes and writing outputs through out-parameters when appropriate.
- Prefer `size_t` for sizes and counts.
- Prefer `const` correctness.
- Prefer early returns for error handling when it improves clarity.
- Prefer one clear cleanup path for functions that allocate multiple resources.
- Prefer wrappers for repeated resource management patterns.

---

## Avoid
- giant source files with unrelated responsibilities
- hidden global mutable state
- unchecked casts
- magic numbers without explanation
- deep nesting when guard clauses would clarify flow
- duplicated cleanup logic across branches
- ad hoc ownership conventions
- unsafe string functions without bounds awareness
- mixing parsing, business logic, and I/O in the same function
- exposing internal struct layout unnecessarily if encapsulation is useful

---

## Memory Management
- Every allocation must have a clear owner.
- Every owned allocation must be freed exactly once.
- Document whether functions transfer ownership, borrow pointers, or return owned memory.
- Prefer stack allocation when safe and practical.
- Use heap allocation only when required by lifetime or size.
- After freeing a pointer, avoid reusing it.
- Be careful with partial initialization and failure cleanup.
- For multi-step allocation flows, centralize cleanup to reduce leaks.

Examples:
- caller allocates and callee fills
- callee allocates and caller frees
- borrowed pointer remains owned by caller

Ownership must be obvious from function design and naming.

---

## Error Handling
- Return explicit status codes.
- Use enums or named constants for important error classes.
- Do not silently ignore failures.
- Propagate errors with useful context where practical.
- Validate inputs at boundaries.
- Check return values from library calls, allocations, file operations, and system calls.
- Use a consistent project-wide convention for success and failure results.

Example patterns:
- `int` return code with output parameters
- result structs with status + value
- project-defined error enums

---

## Header and API Design
- Keep headers minimal and clear.
- Expose only what other modules need.
- Prefer forward declarations when they reduce coupling appropriately.
- Avoid unnecessary macros.
- Use include guards or `#pragma once` if the project standard allows it.
- Keep public APIs stable unless explicitly changing them.
- Document ownership, mutability, and lifetime expectations in headers when not obvious.

---

## String and Buffer Safety
- Always track buffer capacity.
- Prefer bounded operations.
- Avoid unchecked `strcpy`, `sprintf`, and similar unsafe patterns.
- Use `snprintf` and size-aware operations where appropriate.
- Validate external string lengths before copying or concatenating.
- Be careful with null termination.
- Treat all external input as untrusted.

---

## Data Contracts
- Use structs for meaningful entities instead of loose parameter lists when practical.
- Keep parsing/serialization boundaries explicit.
- Validate external input early.
- Keep internal representations consistent.
- Do not pass ambiguous pointer pairs without documenting expected length, ownership, and mutability.
- Encode invariants in constructors or validation functions where possible.

---

## Concurrency
If the project uses threads:

- add concurrency only when needed
- define ownership and synchronization clearly
- avoid broad shared mutable state
- protect shared data consistently
- document lock ordering if multiple locks exist
- keep critical sections small
- ensure shutdown and cleanup behavior is defined

Do not introduce concurrency casually.

---

## Database Rules
If this project uses a database:

- PostgreSQL is the required relational database.
- Keep DB access inside dedicated modules.
- Parameterize queries.
- Keep schema changes in migrations if the project uses them.
- Do not place database logic directly in unrelated application layers.
- Check all database return codes.
- Clean up DB handles, statements, and result resources correctly.

---

## CLI / I/O Rules
If this project reads files, stdin, or network input:

- validate all external input
- check read/write return values
- handle short reads/writes where relevant
- keep parsing separate from business logic
- fail clearly on malformed input
- avoid assuming trusted input shape

---

## Testing
- Add or update tests for behavior changes.
- Prefer focused tests for core logic.
- Add regression tests for bug fixes.
- Test error paths, not just success paths.
- Test boundary conditions for sizes, null inputs, empty inputs, and malformed data.
- Use sanitizers and memory tools where available.

---

## Validation
Run these before finalizing when available:

- build the project
- run tests
- run formatting or lint tools if configured
- run sanitizer builds if configured
- run memory checks if configured

Typical commands depend on the project.

Examples:
- `make`
- `make test`
- `cmake --build build`
- `ctest`
- `clang-tidy`
- `cppcheck`
- AddressSanitizer / UndefinedBehaviorSanitizer builds
- `valgrind`

---

## Edit Scope
Safe to modify for most tasks:

- `src/core/`
- `src/app/`
- `src/io/`
- tests

Be cautious when modifying:

- public headers
- memory ownership boundaries
- shared utility code
- concurrency-heavy code
- build system files
- database schema or integration code
- parsing and serialization formats

---

## Output Expectations
When proposing changes:

1. preserve module boundaries
2. keep ownership and lifetime rules clear
3. keep diffs minimal and local
4. add or update tests when behavior changes
5. avoid unsafe shortcuts
6. explain non-obvious memory or resource management decisions briefly when needed

---

## Task Patterns

### Add a new module
1. define responsibility clearly
2. create `.h` and `.c` files
3. expose a minimal public API
4. keep implementation details internal where possible
5. add tests
6. update build files if needed

### Add a new feature
1. define data structures
2. add core logic
3. wire into app flow
4. add I/O or DB integration if needed
5. handle all error paths
6. add tests
7. run validation

### Fix a bug
1. reproduce the bug
2. identify whether it is logic, memory, bounds, parsing, or cleanup related
3. add a regression test if practical
4. make the minimal fix
5. verify cleanup and error paths
6. run validation tools

### Add database-backed functionality
1. define schema or query change
2. update DB module only
3. keep query handling parameterized
4. map DB results into explicit structs
5. clean up DB resources correctly
6. add tests
7. run validation

---

## Examples

### Good Changes
- replacing repeated cleanup branches with one clear cleanup block
- adding explicit length parameters to buffer-handling functions
- moving parsing logic out of `main.c` into a dedicated module
- introducing a struct for related function parameters
- checking all allocation and I/O return values

### Bad Changes
- adding unchecked `strcpy` or `sprintf`
- using `malloc` without a clear free path
- returning pointers to local stack memory
- mixing file I/O, parsing, and business logic in one large function
- ignoring error returns from system or library calls
