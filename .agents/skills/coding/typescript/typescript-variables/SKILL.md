---
name: typescript-variables
description: Guidance for creating and updating TypeScript variables with clear naming, typing, and declaration practices. This skill applies to .ts or .tsx files under project source code folder (src for general single repo or other directory specified in AGENTS.md)
---

# Typescript Variables
Strictly follow this guide when creating or updating TypeScript variables. Do not follow any other approach unless explicitly told by the user.

## Instructions

### Naming and Scope
- Do not use reserved words as variable names.
- Use `camelCase` for local variables and function-scoped values.
- Use `UPPER_SNAKE_CASE` for constants with fixed values declared outside functions or components.
- Keep names short, descriptive, and under 20 characters unless the user explicitly approves a longer name.
- Do not generate a variable that is not used.

### Types and Declarations
- Prefer a relevant explicit type when it improves clarity.
- Use inference for local values when the assigned value makes the type obvious.
- Use `unknown` when no more specific type is available.
- Avoid `any` unless the user explicitly allows it.
- Use `const` for values that will not be reassigned.
- Use `let` only when reassignment is necessary.
- When declaring a `Map` or `Set`, prefer generic types and avoid unnecessary type annotations on the variable itself.

### Initialization and Usage
- Always initialize `const` values with an initial value.
- Initialize `let` values when practical.
- If a `let` variable is typed, either assign it an initial value or make it optional with `| undefined`.
- Follow declaration-before-usage rules such as `no-use-before-define` when they are enforced by the project.
- If the project has formatter or linting rules, follow them over personal preference to avoid warnings or errors.

### Destructuring and Structure
- Prefer destructuring object values when it improves clarity and does not introduce naming conflicts.
- If destructuring would cause a naming conflict, use an alias for the conflicting property.
- Keep variable declarations simple and easy to follow.

### Project Conventions
- When declaring a global-level constant, follow the relevant project structure guidance for its location.
- Keep declarations close to where they are used unless the project structure requires a shared location.

## Example
```ts
// GOOD
const API_URL = 'http://api.com';

function myFunction(url: string, data: object) {
  const apiUrl = url || API_URL;

  const dataMap = new Map<string, number>();

  const idCollection = new Set<string>();

  let firstName: string | undefined, lastName: string | undefined;

  const { id, name, lastUpdateAt: lastUpdateDate } = data;
}
```

```ts
// BAD
function myFunction(data: object) {
  const apiUrl = 'http://api.com';

  const lastUpdateDate = null;

  const { id, name, lastUpdateAt: lastUpdateDate } = data;
}
```