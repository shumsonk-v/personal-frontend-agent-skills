---
name: javascript-object
description: A guide for writing performant JavaScript when creating, reading, updating, or copying objects. Use when writing or reviewing JS/TS code that involves object creation in loops, hot paths, dictionaries/maps, deep copying, or performance-sensitive data structures.
---

# JS Object Performance

Practical, engine-aware practices for keeping object-heavy JavaScript fast. Organized into four buckets: shape stability, data structure choice, allocation/GC pressure, and measurement discipline.

## 1. Object shape & hidden classes

Engines (e.g. V8) create "hidden classes" / shapes based on an object's property names and the order they were added. Objects sharing a shape share optimized code paths; objects that diverge force deoptimization into slower, dictionary-mode storage.

- **Initialize all properties in the constructor, in the same order, every time.** Don't conditionally add properties later.
- **Don't add properties after creation.** Adding new props post-construction forces a shape transition.
- **Avoid `delete obj.prop`.** It can push objects into dictionary mode. Set to `null`/`undefined` instead if you need to "clear" a value but keep the shape stable.
- **Use classes or factory functions with a consistent property set** instead of ad-hoc object literals with varying keys across call sites.

## 2. Property access patterns

- **Prefer dot notation over bracket notation** when the key is known statically — easier for engines to optimize than dynamic string lookups.
- **Avoid `for...in` in performance-sensitive loops** — it walks the prototype chain. Use `Object.keys()`, `Object.values()`, `Object.entries()`, or a `Map`/array when order and speed matter.
- **Cache repeated deep property lookups** (e.g. `obj.a.b.c` accessed multiple times) into a local variable instead of re-traversing the chain each time.

## 3. Choosing the right data structure

- **Use `Map` instead of plain objects** for dictionaries with frequent additions/deletions or non-string keys — `Map` is optimized for this; plain objects are optimized for fixed shapes.
- **Use `Set`** for uniqueness checks instead of objects-as-hashmaps (`{[key]: true}`).
- **Use arrays** for ordered, homogeneous collections instead of objects with numeric-like keys.
- **Use `Object.create(null)`** for pure dictionaries when you don't need prototype methods — avoids prototype pollution and chain lookups.
- **Be cautious with `Object.freeze`/`Object.seal` in hot paths** — they can inhibit some optimizations. Benchmark before relying on them in performance-critical code.

## 4. Object creation & allocation (GC pressure)

- **Avoid creating objects inside hot loops** (animation frames, tight `.map()`/`.filter()` chains, per-frame game state) — each allocation adds GC pressure.
- **Reuse or pool objects** in real-time/performance-critical code (game loops, streaming data processing) rather than allocating fresh each cycle.
- **Prefer object literals over `new Object()`** — literals are faster and clearer.

## 5. Copying & merging

- **Use spread (`{...obj}`) or `Object.assign()` for shallow copies** — both are fine for small/medium objects; benchmark for very large objects or hot paths.
- **Use `structuredClone()` instead of `JSON.parse(JSON.stringify(obj))`** for deep clones — native, faster, and doesn't lose functions/`undefined`/`Date` objects the way JSON round-tripping does.
- **Avoid spreading inside loops/reducers** (e.g. `{...acc, [key]: val}` inside `.reduce()`) — each spread copies the whole object, making the operation O(n²). Mutate a single accumulator instead when safe to do so.

## 6. Comparison & equality

- **Avoid deep equality via `JSON.stringify` comparisons** in hot paths — slow and order-dependent.
- **Prefer shallow comparison or reference equality** where possible; structure state so reference equality works naturally (common in React/Redux-style immutable update patterns).

## 7. Measurement discipline

- **Don't optimize blindly — benchmark first.** Use `performance.now()`/`console.time`, or a tool like Benchmark.js, and profile with Chrome DevTools' Performance/Memory tabs.
- **Reserve these micro-optimizations for genuinely hot code** — loops running thousands+ times, real-time rendering, high-frequency data processing. Elsewhere, prioritize clarity over shape/allocation tricks.