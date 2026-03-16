# AGENTS.md

## Purpose
This document defines how the SOLID principles should guide design decisions in this project.

SOLID principles are **guidelines**, not rigid rules.

They are intended to improve:

- maintainability
- readability
- extensibility
- correctness

Agents should apply these principles pragmatically.  
Breaking a principle is acceptable when it results in simpler, clearer, or more maintainable code.

Avoid applying SOLID mechanically or creating unnecessary abstractions.

---

# General Philosophy

SOLID principles help structure code, but they must be balanced against:

- simplicity
- clarity
- real requirements
- project size

Prefer designs that:

- are easy to understand
- have clear responsibilities
- minimize coupling
- avoid premature abstraction

If following a SOLID rule **increases complexity without benefit**, it is acceptable to deviate.

---

# Single Responsibility Principle (SRP)

## Guideline

A module, class, or function should generally have **one primary reason to change**.

This improves:

- testability
- clarity
- maintainability

---

## Decision Check

Before splitting code:

Ask:

- Are there **multiple unrelated responsibilities**?
- Would changes to one responsibility require touching the others?
- Would splitting make the code easier to understand?

If yes, consider separation.

---

## Design Smells

Signs SRP may be violated:

- a class performing unrelated tasks
- business logic mixed with infrastructure logic
- large functions performing parsing, logic, and persistence
- modules with many unrelated dependencies

---

## Refactor Triggers

Consider refactoring when:

- the file grows difficult to understand
- the module changes frequently for unrelated reasons
- testing one behavior requires mocking many unrelated dependencies

---

## Acceptable Exceptions

Breaking SRP can be acceptable when:

- the code is small and cohesive
- splitting would introduce unnecessary complexity
- responsibilities are tightly coupled
- the code is unlikely to change independently

Prefer simplicity over excessive fragmentation.

---

# Open/Closed Principle (OCP)

## Guideline

Code should ideally be **open for extension but closed for modification**.

New behavior should often be added without rewriting stable code.

---

## Decision Check

Before introducing an abstraction:

Ask:

- Is the behavior likely to vary in the future?
- Are there already multiple implementations?
- Will this code likely grow new variants?

If yes, extension mechanisms may help.

---

## Design Smells

Signs OCP may be violated:

- large `if` or `switch` chains for behavior types
- repeated modification of the same module for new variants
- frequent edits to core logic when adding features

---

## Refactor Triggers

Consider refactoring when:

- the same module changes repeatedly for new behaviors
- the system needs multiple interchangeable strategies
- extension points become necessary

---

## Acceptable Exceptions

Breaking OCP is acceptable when:

- the code is still evolving
- abstraction would add complexity
- there is only one known implementation
- future variation is speculative

Prefer modifying simple code over introducing unnecessary abstraction.

---

# Liskov Substitution Principle (LSP)

## Guideline

Subtypes should behave consistently with their base types.

Code that uses a base type should not break when given a subtype.

---

## Decision Check

Before introducing inheritance:

Ask:

- Does the subtype truly represent the same conceptual entity?
- Will callers expect the same behavior?
- Would composition be clearer?

If the subtype changes expectations, inheritance may be wrong.

---

## Design Smells

Signs LSP may be violated:

- overridden methods throwing unexpected exceptions
- subclass disabling behavior of the base class
- conditional logic checking concrete subtype
- subclasses violating invariants

---

## Refactor Triggers

Consider refactoring when:

- subclasses require special-case logic
- behavior diverges significantly
- callers need type checks

Composition may be preferable to inheritance.

---

## Acceptable Exceptions

Strict LSP may be relaxed when:

- inheritance is used primarily for code reuse
- the hierarchy is internal and controlled
- the design is simple and well understood

Document expectations clearly in these cases.

---

# Interface Segregation Principle (ISP)

## Guideline

Clients should depend only on the functionality they use.

Interfaces should be focused and minimal.

---

## Decision Check

Before splitting an interface:

Ask:

- Do some consumers use only a subset of the interface?
- Are implementations forced to provide unused methods?
- Would smaller interfaces improve clarity?

---

## Design Smells

Signs ISP may be violated:

- large interfaces with many methods
- implementations containing empty methods
- clients depending on unrelated functionality
- multiple responsibilities grouped together

---

## Refactor Triggers

Consider refactoring when:

- implementations only partially support an interface
- many consumers ignore certain methods
- the interface becomes difficult to implement

---

## Acceptable Exceptions

Breaking ISP may be acceptable when:

- the interface is stable and small
- splitting it would increase complexity
- the system has few implementations

Avoid splitting interfaces unnecessarily.

---

# Dependency Inversion Principle (DIP)

## Guideline

High-level logic should not depend directly on low-level implementation details.

Both should depend on stable abstractions.

---

## Decision Check

Before introducing an abstraction:

Ask:

- Is the dependency likely to change?
- Are multiple implementations expected?
- Does the abstraction simplify testing?

If not, direct dependency may be acceptable.

---

## Design Smells

Signs DIP may be violated:

- domain logic importing infrastructure code
- services tightly coupled to specific libraries
- testing requiring heavy infrastructure setup

---

## Refactor Triggers

Consider refactoring when:

- swapping implementations becomes difficult
- testing requires complex mocking
- infrastructure concerns leak into business logic

---

## Acceptable Exceptions

Breaking DIP is acceptable when:

- the project is small
- abstraction adds little value
- the dependency is stable
- the cost of indirection outweighs the benefit

Avoid introducing interfaces solely to satisfy the principle.

---

# Applying SOLID Pragmatically

When evaluating design decisions, prioritize:

1. readability
2. maintainability
3. simplicity
4. correctness

SOLID principles should **support these goals**, not override them.

---

# Signs SOLID is Working Well

- modules have clear responsibilities
- dependencies are explicit
- code is easy to reason about
- new features require minimal changes
- behavior is predictable

---

# Signs SOLID is Being Misapplied

- many tiny classes with unclear purpose
- excessive abstraction
- unnecessary interfaces
- complicated inheritance hierarchies
- difficult navigation between modules
- abstraction layers with only one implementation

---

# Design Approach

When implementing new features:

1. start with simple code
2. keep responsibilities clear
3. observe patterns
4. introduce abstractions only when they simplify the system
5. refactor incrementally

---

# Output Expectations

When proposing design changes:

- apply SOLID principles thoughtfully
- explain when a principle influenced the design
- explain when intentionally deviating from a principle
- avoid unnecessary abstraction
- prefer clarity and maintainability over theoretical purity
