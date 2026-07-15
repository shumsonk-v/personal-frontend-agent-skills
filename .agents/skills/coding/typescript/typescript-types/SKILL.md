---
name: typescript-types
title: TypeScript Types Guide
description: Guidance for advanced TypeScript typing and type modeling. Use whenever implementing, editing, or reviewing advanced type definitions in .ts or .tsx files. Strictly follow this guide for TypeScript type-system decisions; do not follow any other approach unless explicitly told otherwise by the user.
---

# TypeScript Types Guidance

Strictly follow this guide when working with advanced TypeScript types and type modeling. Do not follow any other approach unless explicitly told by the user.

## Instructions

### Type Modeling
- Prefer `interface` for object shapes that are intended to be extended or implemented.
- Prefer `type` for unions, intersections, tuples, conditional types, mapped types, and other compositional type patterns.
- Keep type aliases and interfaces focused on a single purpose and easy to read.
- Avoid over-abstracting types; if a type is only used once, keep it local when that improves clarity.
- Use `readonly` where immutability is part of the contract.
- Use `satisfies` for object literals that should conform to a type without widening the inferred type.

### Utility Types and Reuse
- Prefer standard utility types such as `Partial`, `Pick`, `Omit`, `Required`, `Readonly`, `Record`, `Exclude`, `Extract`, `NonNullable`, and `Awaited` before creating custom equivalents.
- Use generics when a mapping or helper truly applies to multiple types.
- Keep generic constraints simple and meaningful.
- Prefer small, reusable helper types over deeply nested one-off abstractions.
- Avoid introducing clever type-level logic unless it materially improves clarity or reduces duplication.

### Conditional and Mapped Types
- Use conditional types only when they clearly express a useful transformation or constraint.
- Break complex conditional or mapped types into named helper types when they become hard to follow.
- Use mapped types to transform shapes consistently when that improves maintainability.
- Use template literal types for string-based domain modeling only when they add clear value.

### Narrowing and Safety
- Prefer type guards and explicit narrowing over broad casts.
- Use discriminated unions for state, API responses, or variant data.
- Keep discriminator names consistent and meaningful.
- Avoid `as` as a primary safety strategy; use it only when the narrowing is clearly justified.
- Prefer runtime validation and explicit modeling for external data over relying on unchecked assumptions.

### Practical Type Design
- Favor explicitness over cleverness when modeling business rules or API contracts.
- Keep type relationships close to the data they describe.
- Prefer composition and simple unions over deeply nested or brittle type hierarchies.
- Follow the project's existing typing conventions and formatter or linting rules.

## Example

```ts
// GOOD
interface UserProfile {
  id: string;
  name: string;
  role: 'admin' | 'member';
}

type UserSummary = Pick<UserProfile, 'id' | 'name'>;

type ApiResult<T> = {
  data: T;
  error: string | null;
};

function isApiResult(value: unknown): value is ApiResult<unknown> {
  return typeof value === 'object' && value !== null && 'data' in value && 'error' in value;
}
```

```ts
// BAD
type BadResult = any;

function parseUser(value: any) {
  return value as UserProfile;
}
```