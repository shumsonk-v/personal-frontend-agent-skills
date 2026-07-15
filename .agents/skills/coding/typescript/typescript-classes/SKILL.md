---
name: typescript-classes
description: Guidance for using TypeScript classes and object-oriented design. Use whenever implementing, editing, or reviewing class-based TypeScript code in .ts files. Strictly follow this guide for class design decisions; do not follow any other approach unless explicitly told otherwise by the user.
---

# TypeScript Classes Guidance

Strictly follow this guide when creating or updating TypeScript classes. Do not follow any other approach unless explicitly told by the user.

## Instructions

### When to Use Classes
- Prefer classes when modeling entities with clear state, lifecycle, or behavior.
- Use classes for encapsulation, shared behavior, and structured domain logic.
- Prefer plain functions or data objects when a simple operation or stateless utility is sufficient.
- Avoid forcing OOP for small or purely procedural logic.

### Design Principles
- Keep classes focused on a single responsibility.
- Favor small, composable classes over large, god classes.
- Prefer composition over inheritance when a relationship is behavioral rather than strictly hierarchical.
- Use inheritance only when it expresses a genuine "is-a" relationship and adds clear value.
- Preserve encapsulation by keeping internal state private and exposing narrow, intentional APIs.

### SOLID and Maintainability
- Follow SRP by keeping each class focused on one reason to change.
- Follow OCP by designing extensions through interfaces, abstractions, or composition rather than modifying existing behavior in place.
- Follow LSP by ensuring subclasses honor the contracts of their base types.
- Follow ISP by exposing small, role-specific interfaces rather than large, broad ones.
- Follow DIP by depending on abstractions rather than concrete implementations where it improves flexibility and testability.
- Favor clear abstractions over premature complexity.

### Clean Code and Readability
- Use meaningful class and method names that describe behavior.
- Keep methods short and easy to scan; prefer a small number of focused methods over long procedural ones.
- Prefer early returns and explicit branching over deeply nested logic.
- Avoid unnecessary comments; let code structure and names convey intent.
- Avoid over-engineering; choose the simplest design that supports current and foreseeable needs.

### TypeScript-Specific Class Practices
- Use explicit visibility modifiers when they improve clarity: `public`, `private`, `protected`.
- Use `readonly` for values that should not change after initialization.
- Prefer constructor injection for collaborators that a class depends on.
- Keep constructor logic lightweight and avoid hidden side effects.
- Prefer `abstract` classes or interfaces when you need shared contracts across implementations.
- Use `implements` for explicit contracts and `extends` only when inheritance is justified.

### Scalability and Extensibility
- Design classes so they can evolve without forcing wide rewrites.
- Encapsulate behavior that is likely to change behind well-named methods.
- Separate domain logic from infrastructure or framework-specific concerns when practical.
- Keep public APIs stable and intentional; avoid exposing internal state unnecessarily.
- If a class becomes too large or too coupled, split it into smaller collaborators.

### Avoid
- Avoid "utility" classes that only hold static methods unless they clearly represent a domain service.
- Avoid deep inheritance trees or fragile base classes.
- Avoid overusing getters and setters for simple properties.
- Avoid classes that hide business rules behind unclear state transitions.
- Avoid `any` or weak typing inside class members.

## Example

```ts
// GOOD
interface PaymentGateway {
  charge(amount: number): Promise<void>;
}

class CheckoutService {
  constructor(private readonly gateway: PaymentGateway) {}

  async completePurchase(amount: number): Promise<void> {
    if (amount <= 0) {
      throw new Error('Amount must be greater than zero.');
    }

    await this.gateway.charge(amount);
  }
}
```

```ts
// BAD
class OrderManager {
  private data: any;

  constructor() {
    this.data = {};
  }

  doStuff() {
    // many responsibilities, deep nesting, unclear state handling
  }
}
```
