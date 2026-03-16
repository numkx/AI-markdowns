# AGENTS.md

## Purpose
This document helps detect common code smells and determine when refactoring may improve code quality.

Code smells are **signals**, not automatic errors.  
Their presence does not guarantee a problem, but they often indicate that code could be simplified, clarified, or better structured.

Agents should use these patterns to guide **thoughtful refactoring**, not mechanical changes.

Avoid refactoring purely for stylistic reasons when the code is already clear and maintainable.

---

# General Philosophy

Refactoring should improve:

- readability
- maintainability
- clarity of responsibility
- predictability of behavior

Refactoring should **not**:

- introduce unnecessary abstraction
- increase cognitive load
- make the code harder to follow

Prefer incremental improvements over large structural rewrites.

---

# God Object / God Class

## Description
A module or class that accumulates too many responsibilities.

## Symptoms

- very large files or classes
- many unrelated methods
- many dependencies
- difficult to understand the purpose of the module
- changes frequently for unrelated reasons

## Decision Check

Ask:

- Does this module handle multiple unrelated concerns?
- Would splitting it clarify the system structure?

## Refactor Options

- split into smaller modules
- extract services
- separate infrastructure from domain logic

## Acceptable Exceptions

A larger module may be acceptable when:

- the logic is still cohesive
- splitting would introduce unnecessary complexity
- the system is small

---

# Feature Envy

## Description
A function or method relies heavily on the internals of another object.

## Symptoms

- many calls to another object's methods
- heavy manipulation of another object's data
- logic seems to belong elsewhere

## Decision Check

Ask:

- Would the code be clearer if moved closer to the data it operates on?

## Refactor Options

- move the method
- extract helper methods
- redesign data ownership

## Acceptable Exceptions

Keeping the logic where it is may be acceptable when:

- moving the code would break architectural boundaries
- the dependency is intentional

---

# Data Clumps

## Description
The same group of variables frequently appear together.

## Symptoms

- repeated parameter lists
- repeated struct or object construction
- similar variable groups passed across many functions

Example group:

name, email, created_at

## Decision Check

Ask:

- Do these values represent a conceptual entity?

## Refactor Options

- introduce a struct or class
- group related data into a single type

## Acceptable Exceptions

Keeping separate parameters may be acceptable when:

- the grouping is temporary
- the values are only used together once or twice

---

# Primitive Obsession

## Description
Using primitive types where richer domain types would be clearer.

## Symptoms

- strings representing structured data
- integers representing identifiers or states
- repeated validation logic

Example:

user_id stored as an integer everywhere  
status stored as a string

## Decision Check

Ask:

- Would a dedicated type clarify meaning and constraints?

## Refactor Options

- introduce domain types
- create enums
- wrap primitives in value objects

## Acceptable Exceptions

Primitive types may remain acceptable when:

- the system is simple
- introducing a type would add unnecessary complexity

---

# Long Function

## Description
A function becomes difficult to understand due to size.

## Symptoms

- many branches
- deep nesting
- multiple conceptual steps

## Decision Check

Ask:

- Can parts of the function be extracted without harming clarity?

## Refactor Options

- extract helper functions
- separate validation, processing, and output
- flatten nested control flow

## Acceptable Exceptions

Longer functions may be acceptable when:

- the logic is still readable
- splitting would obscure the flow of logic

---

# Shotgun Surgery

## Description
A small change requires modifying many files.

## Symptoms

- repeated changes across modules
- scattered logic
- duplicated behavior

## Decision Check

Ask:

- Is related logic spread across multiple places unnecessarily?

## Refactor Options

- centralize shared logic
- introduce a service or utility module
- group related behavior

## Acceptable Exceptions

Sometimes changes affect multiple modules naturally when:

- the feature spans multiple layers
- the architecture intentionally separates concerns

---

# Divergent Change

## Description
A module must change for many unrelated reasons.

## Symptoms

- unrelated feature changes modify the same file
- difficult to predict impact of changes

## Decision Check

Ask:

- Are multiple responsibilities combined here?

## Refactor Options

- split responsibilities
- separate domain logic from infrastructure

---

# Excessive Abstraction

## Description
The codebase contains too many layers or interfaces without real benefit.

## Symptoms

- many interfaces with only one implementation
- deep call chains
- difficult to follow execution flow

## Decision Check

Ask:

- Does this abstraction reduce complexity or increase it?

## Refactor Options

- remove unnecessary abstractions
- collapse layers
- simplify interfaces

## Acceptable Exceptions

Abstractions may still be appropriate when:

- the system is designed for extension
- multiple implementations are expected soon

---

# Duplicate Code

## Description
Similar logic appears in multiple places.

## Symptoms

- repeated algorithms
- copy-pasted logic
- bug fixes requiring multiple edits

## Decision Check

Ask:

- Would a shared helper clarify intent?

## Refactor Options

- extract helper functions
- centralize logic
- reuse components

## Acceptable Exceptions

Duplication may be acceptable when:

- the code paths are expected to diverge
- abstraction would reduce clarity

---

# Refactoring Strategy

When encountering a potential smell:

1. identify the root cause
2. confirm the smell is actually harmful
3. choose the smallest refactor that improves clarity
4. ensure behavior remains unchanged
5. avoid introducing unnecessary abstraction

Prefer **incremental improvements** rather than large structural rewrites.

---

# Signs Refactoring Is Helpful

- the code becomes easier to understand
- responsibilities become clearer
- dependencies become simpler
- tests become easier to write

---

# Signs Refactoring Is Harmful

- new abstractions make the system harder to understand
- code navigation becomes difficult
- complexity increases
- debugging becomes harder

---

# Output Expectations

When proposing refactoring:

- explain which code smell is present
- explain why the smell matters
- describe the proposed change
- keep changes minimal and focused
- avoid introducing unnecessary abstraction
- preserve existing behavior
