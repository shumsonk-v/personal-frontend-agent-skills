---
name: javascript-language
description: A guide for writing performant JavaScript. Use when writing or reviewing JS/TS code that involves array/object creation in loops or performance-sensitive data structures.
---

# 🚀 JavaScript Array Guide

**⚠️ STRICT ADHERENCE REQUIRED:** You **must** follow these guidelines when implementing or working with any JavaScript or TypeScript array logic within the codebase. Do not use alternative approaches unless explicitly directed by a user request overriding this skill.

## 🎯 When to Use This Skill
Use this guide whenever you are reading, writing, or refactoring code that manipulates arrays (`Array<T>` in TypeScript).

### General Usage Directives
- **General-purpose arrays:** For typical iteration prefer `for...of` for readability; ensure loops have clear termination conditions.
- **Large datasets:** For very large datasets where performance matters, prefer traditional `for` or `while` loops and make termination explicit.
- **Small-to-medium functional code:** For smaller arrays or functional transforms, favor native methods like `.map()` and `.filter()`.
- **Array method chaining:** Avoid long chains of methods unless the array is small and conciseness outweighs readability.

### Performance & Mutability Directives
- **Adding/removing items:** Prefer `push()` and `pop()` for end operations.
- **Inefficient operations (avoid):** Avoid `shift()`/`unshift()` due to their $\mathcal{O}(n)$ cost.
- **Lookup optimization:** If an array is frequently queried with `.includes()` or `.indexOf()`, consider using a `Set` for $\mathcal{O}(1)$ average lookups.

### Search & Variable Directives
- **Finding single items:** Use `.find()` or `.some()` to test existence or obtain the first matching element. **NEVER** use `.filter()` for existence checks since it returns all matches.
- **Variable typing:** When declaring variables that hold arrays, follow the guidelines in the [`typescript-variables`](#) skill documentation.


# 🚀 JavaScript Object Performance

Practical, engine-aware practices for keeping object-heavy JavaScript fast. Organized into four buckets: shape stability, data structure choice, allocation/GC pressure, and measurement discipline.

## 1. Object shape & hidden classes

JavaScript engines (e.g. V8) create "hidden classes" (shapes) from property names and the order they are added. Objects that share a shape follow optimized code paths; objects that diverge may deoptimize into slower, dictionary-mode storage.

- **Initialize all properties in the constructor in a consistent order.** Avoid conditionally adding properties later.
- **Don't add properties after creation.** New properties post-construction force a shape transition.
- **Avoid `delete obj.prop`.** Deleting properties can push objects into dictionary mode; set a property to `null`/`undefined` instead to keep shape stable.
- **Use classes or factory functions with a consistent property set** rather than ad-hoc object literals with varying keys.

## 2. Property access patterns

- **Prefer dot notation over bracket notation** when the key is known statically — engines optimize dot access better than dynamic string lookups.
- **Avoid `for...in` in performance-sensitive loops** — it iterates the prototype chain. Use `Object.keys()`, `Object.values()`, `Object.entries()`, or a `Map`/array when order and speed matter.
- **Cache repeated deep property lookups** (e.g. `obj.a.b.c`) into a local variable rather than re-traversing the chain.

## 3. Choosing the right data structure

- **Use `Map` instead of plain objects** for dictionaries with frequent additions/deletions or non-string keys — `Map` is optimized for this; plain objects are optimized for fixed shapes.
- **Use `Set`** for uniqueness checks instead of objects-as-hashmaps (`{[key]: true}`).
- **Use arrays** for ordered, homogeneous collections instead of objects with numeric-like keys.
- **Use `Object.create(null)`** for pure dictionaries when you don't need prototype methods — avoids prototype pollution and chain lookups.
- **Be cautious with `Object.freeze`/`Object.seal` in hot paths** — they can inhibit some optimizations. Benchmark before relying on them in performance-critical code.

## 4. Object creation & allocation (GC pressure)

- **Avoid allocating objects inside hot loops** (animation frames, tight `.map()`/`.filter()` chains) — allocations increase GC pressure.
- **Reuse or pool objects** in real-time or performance-critical code (game loops, streaming) rather than allocating each cycle.
- **Prefer object literals over `new Object()`** — literals are faster and clearer.

## 5. Copying & merging

- **Use spread (`{...obj}`) or `Object.assign()` for shallow copies.** Benchmark for very large objects or hot paths.
- **Use `structuredClone()` instead of `JSON.parse(JSON.stringify(obj))`** for deep clones — it's native, faster, and preserves values (notably better for `Date`, `undefined`, and functions where applicable).
- **Avoid spreading inside loops/reducers** (e.g. `{...acc, [key]: val}` inside `.reduce()`) — each spread copies the whole object, making the operation O(n²). Mutate a single accumulator when safe.

## 6. Comparison & equality

- **Avoid deep equality via `JSON.stringify` comparisons** in hot paths — slow and order-dependent.
- **Prefer shallow comparison or reference equality** where possible; structure state so reference equality works naturally (common in React/Redux-style immutable update patterns).

## 7. Measurement discipline

- **Don't optimize blindly — benchmark first.** Use `performance.now()`/`console.time`, or a tool like Benchmark.js, and profile with Chrome DevTools' Performance/Memory tabs.
- **Reserve these micro-optimizations for genuinely hot code** — loops running thousands+ times, real-time rendering, high-frequency data processing. Elsewhere, prioritize clarity over shape/allocation tricks.