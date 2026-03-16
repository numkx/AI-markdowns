# AGENTS.md

## Purpose
This document describes how the SOLID principles should guide design decisions in this project.

SOLID principles are **guidelines**, not rigid rules.  
They help produce maintainable, understandable, and extensible software.

Agents should apply these principles thoughtfully and pragmatically.  
Breaking a principle is acceptable when it improves clarity, simplicity, or performance.

---

## General Philosophy

SOLID principles are tools for reasoning about design, not strict constraints.

Use them to guide decisions, not to force unnecessary abstractions.

Prefer:

- simple solutions
- readable code
- clear responsibilities
- predictable behavior

Avoid:

- unnecessary abstractions
- premature generalization
- over-engineering

If following a SOLID rule makes the code **more complex without clear benefit**, it is acceptable to deviate.

---

# Single Responsibility Principle (SRP)

## Guideline

A module, class, or function should generally have **one primary reason to change**.

This encourages:

- focused code
- easier testing
- clearer structure

## Preferred Pattern

Separate distinct responsibilities into different components.

Example separation:

- parsing logic
- business rules
- persistence logic
- UI or HTTP logic

## Acceptable Exceptions

Breaking SRP can be acceptable when:

- splitting the code would introduce unnecessary complexity
- the responsibility is tightly coupled and unlikely to change independently
- the module is intentionally small and cohesive

Example:

A small utility function performing two related tasks may remain in one place if splitting it reduces clarity.

---

# Open/Closed Principle (OCP)

## Guideline

Code should ideally be **open for extension but closed for modification**.

This usually means:

- extending behavior without modifying stable code
- using composition or polymorphism when appropriate

## Preferred Pattern

Add new behavior through:

- new modules
- new implementations
- configuration
- strategy objects
- extension points

## Acceptable Exceptions

Breaking OCP is acceptable when:

- the code is still evolving
- the abstraction would add complexity
- the extension mechanism is not yet justified

Prefer modifying simple code rather than building a large abstraction prematurely.

---

# Liskov Substitution Principle (LSP)

## Guideline

Subtypes should be usable wherever their base type is expected **without breaking correctness**.

This means:

- subclasses must respect the expectations of the base type
- behavior should remain logically consistent

## Preferred Pattern

Ensure derived types:

- follow the same invariants
- do not violate assumptions of callers
- behave predictably

## Acceptable Exceptions

Breaking strict LSP can be acceptable when:

- inheritance is used primarily for code reuse rather than behavioral substitution
- the hierarchy is internal and well-understood
- the alternative would require unnecessary complexity

When this happens, document the expectations clearly.

---

# Interface Segregation Principle (ISP)

## Guideline

Clients should not be forced to depend on interfaces they do not use.

Prefer smaller, focused interfaces rather than large general-purpose ones.

## Preferred Pattern

Create interfaces that:

- group related behavior
- reflect how the interface is actually used

Example:

Instead of one large interface:

Storage

Prefer:

ReadableStorage  
WritableStorage  
DeletableStorage  

## Acceptable Exceptions

Breaking ISP may be acceptable when:

- the interface is stable and simple
- splitting it would introduce unnecessary complexity
- the cost of abstraction outweighs the benefit

Avoid fragmenting interfaces too aggressively.

---

# Dependency Inversion Principle (DIP)

## Guideline

High-level modules should not depend directly on low-level details.

Instead, both should depend on **abstractions or stable contracts**.

## Preferred Pattern

Separate:

- domain logic
- infrastructure code

Example separation:

- services depend on repository interfaces
- repositories implement database logic

## Acceptable Exceptions

Breaking DIP is acceptable when:

- the project is small
- the abstraction adds little value
- the dependency is unlikely to change
- introducing an interface would create unnecessary indirection

Avoid creating abstractions solely to satisfy the principle.

---

# Applying SOLID Pragmatically

When deciding whether to apply or relax a SOLID principle, consider:

1. readability  
2. maintainability  
3. complexity  
4. likelihood of change  

Prefer the design that improves these properties.

---

## Signs SOLID is Being Used Well

- code is easy to understand
- modules are cohesive
- dependencies are clear
- behavior is predictable
- extensions do not require large rewrites

---

## Signs SOLID is Being Misapplied

- many tiny classes with unclear purpose
- excessive indirection
- complicated inheritance hierarchies
- abstractions with only one implementation
- interfaces created before they are needed

---

## Preferred Design Approach

When adding new functionality:

1. start with simple code
2. keep responsibilities clear
3. refactor when patterns emerge
4. introduce abstractions only when they simplify the design
5. avoid premature architectural complexity

---

## Output Expectations

When proposing design changes:

- apply SOLID principles thoughtfully
- explain when a principle influenced the design
- explain when intentionally deviating from a principle
- prefer clarity over theoretical purity
- keep designs practical and maintainable
