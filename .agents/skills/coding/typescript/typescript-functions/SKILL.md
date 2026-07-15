---
name: typescript-functions
description: Guide for using TypeScript function. Use whenever implementing, editing, or reviewing a TypeScript function. Strictly follow this guide for TypeScript function work; do not follow any other approach unless explicitly told otherwise by the user. This skill applies to .ts or .tsx files under project source code folder (src for general single repo or other directory specified in AGENTS.md)
---

# Typescript Functions
Strictly follow this guide when creating or updating TypeScript functions. Do not follow any other approach unless explicitly told by the user.

## Instructions

### Naming and Responsibility
- Use `camelCase` for function names.
- Keep names short, descriptive, and under 30 characters unless the user explicitly approves a longer name.
- Keep each function focused on one responsibility.
- Prefer pure functions for shared logic when they do not depend on external state or side effects.
- Do not extract a standalone helper for trivial one-line logic unless it improves clarity or is reused.

### Structure and Readability
- Keep functions compact and easy to scan; prefer them to stay under 20 lines when practical.
- Prefer early returns over deeply nested conditionals.
- Avoid unnecessary complexity, clever abstractions, or over-engineering.
- Do not add comments to every line or block inside a function unless the user explicitly requests them.
- Avoid creating inline functions for props, callbacks, or event handlers when a named function would be clearer.

### Types and Signatures
- Add an explicit return type when the function returns a value; otherwise use `void` or `Promise<void>`.
- Add explicit types for function arguments, especially for public or shared helpers.
- If there are more than three arguments, consolidate them into a single options object.
- Export the function when it is intended to be reused by other modules.
- Ask the user to confirm whether arguments are required or optional when that decision affects correctness or API design.
- Prefer inference for obvious local values, but be explicit for public APIs, complex return values, and callback signatures.
- Avoid `any` unless the user explicitly allows it.

### Side Effects and Async
- Keep side effects minimal and obvious.
- Handle errors clearly in async code; do not silently swallow failures.
- Prefer simple, predictable async flows over overly nested promise chains.
- Keep data fetching, transformation, and UI logic separate unless the function is intentionally small and localized.

### Performance and Reuse
- Favor readable, maintainable logic before micro-optimizations.
- Avoid unnecessary recomputation, repeated work, or redundant object creation in hot paths.
- Use memoization or other optimization only when it is clearly justified by measurable cost or repeated expensive work.
- Prefer a function declaration over a lambda for standalone functions when practical.
- For React hooks, keep the logic focused and avoid mixing unrelated concerns.

### Promise Functions
- When user mention async or promise function, prioritize normal async/await approach unless explicitly told otherwise by user. See example below.
- If no return type specifically told, use `Promise<void>` as return type.
- When user mention about async function with return type as T or null, use approach `Promise<T | null>` for function's return type
- When user mention about generic async function, create a Typescript generic function and handle return type casting properly
- When user mention about generic async function with return type as T or null, handle return type as `Promise<T | null>` for function's return type


## Example
```ts
// GOOD
async function getText(): Promise<string | null> {
  // do something
}

function populateProvinces(): Map<string, string> {
  // do something
}

// React hook function example
function useReactHook() {
  const [isLoading, setIsLoading] = useState<boolean>(false);

  return {
    isLoading,
  };
}


// Async/promise function (by default)
async function promiseFunc(): Promise<void> {
  try {
    // return with proper type if applicable
  } catch (e) {
    // return with proper type if applicable
  }
}

// If user explicitly tell that they need promise style
async function promiseFunc(): Promise<void> {
  return new Promise((resolve, reject) => {
    try {
      // resolve with proper type when success
    } catch (e) {
      // reject with proper type or reject(e);
    }
  });
}
```

```ts
// BAD

// Bad naming and no return type
async function GetText() {
  // do something
}

// Bad naming and too long function
function getUserProductsByUserHashId() {
  // 60 lines of code
}
```