---
name: typescript-language
description: Guide for general TypeScript language best practices. Use whenever implementing, editing, or reviewing TypeScript code in .ts or .tsx files. Strictly follow this guide for general TypeScript language decisions; do not follow any other approach unless explicitly told otherwise by the user. This skill applies to .ts/.tsx source files under the project source code folder (src for a general single-repo setup or another directory specified in AGENTS.md).
---

# TypeScript Language Guidance

Strictly follow this guide for general TypeScript implementation and maintenance. Do not follow any other approach unless explicitly told by the user.

## Instructions

### General TypeScript Principles
- Prefer explicit, readable TypeScript over clever shorthand.
- Favor `Array<T>` over `T[]` when the intent is clearer.
- Keep type aliases and interfaces concise and focused on a single shape or purpose.
- Prefer composition over deeply nested or overly abstract types.
- Avoid `any` and use `unknown` when the value is genuinely untyped.
- **DO NOT** add any logger with console at any part of generated code.

### Types and Modeling
- Use `interface` for object shapes that are intended to be extended or implemented.
- Use `type` for unions, intersections, tuples, utility types, and complex combinations.
- Use discriminated unions for state, API responses, and branching logic.
- Use `readonly` where immutability is part of the contract.
- Prefer literal types and template literal types when they improve clarity and safety.
- Use `satisfies` for object literals that should match a type without widening.
- Avoid unnecessary type assertions; prefer narrowing, guards, or explicit modeling.

### Generics and Reusability
- Use generics when a function or component truly works across multiple types.
- Keep generic constraints simple and meaningful.
- Prefer reusable utility types from the standard library over custom one-off abstractions where practical.
- Avoid over-generic code that becomes hard to read; choose a concrete type when it is clearer.

### Guards, Narrowing, and Validation
- Use type guards for runtime narrowing instead of broad casts.
- Prefer `in`, `instanceof`, or custom predicate functions for safe narrowing.
- When validating external data, model it explicitly and narrow before using it.
- Do not rely on `as` as a primary strategy for safety.

### Async and Error Handling
- Use typed async functions and return values consistently.
- Handle errors explicitly; avoid swallowing failures silently but do not add any logger. Just comment and let user handle how the error should be handled.
- Prefer Promise-based flows that are easy to follow and test.
- Keep async code focused on one job rather than mixing unrelated side effects.

### Linting and Consistency
- Follow the project's linting and formatter rules before personal preference.
- Keep code style consistent with the surrounding codebase.
- Prefer project conventions over introducing new patterns unless they are clearly better.


## Example

```ts
// GOOD
type Status = 'idle' | 'loading' | 'success' | 'error';

type ApiResult<T> = {
  data: T;
  status: Status;
};

function isApiResult(value: unknown): value is ApiResult<unknown> {
  return typeof value === 'object' && value !== null && 'data' in value && 'status' in value;
}

function getItems<T>(items: T[]): T[] {
  return items.filter(Boolean);
}
```

```ts
// BAD
function processValue(value: any) {
  return value as string;
}
```

