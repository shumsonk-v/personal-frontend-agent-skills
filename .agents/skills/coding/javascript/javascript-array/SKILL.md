---
name: javascript-array
description: A guide for writing performant JavaScript when creating, reading, updating, or copying array. Use when writing or reviewing JS/TS code that involves array creation in loops or performance-sensitive data structures.
---

# 🚀 JavaScript Array Guide

**⚠️ STRICT ADHERENCE REQUIRED:** You **must** follow these guidelines when implementing or working with any JavaScript or TypeScript array logic within the codebase. Do not use alternative approaches unless explicitly directed by a user request overriding this skill.

## 🎯 When to Use This Skill
Use this guide whenever you are reading, writing, or refactoring code that manipulates arrays (`Array<T>` in TypeScript).

### General Usage Directives
- **General Process Arrays:** For iteration over general processing arrays, prioritize the `for...of` loop syntax for cleaner readability. Always ensure robust error handling to prevent potential infinite loop scenarios.
- **Large Datasets:** When dealing with very large datasets where performance is critical, revert to traditional `for` or `while` loops. Ensure meticulous checking for all possible conditions that could lead to an infinite loop.
- **Small-to-Medium Functional Code:** For smaller arrays or when implementing functional paradigms (like transformations), prioritize using native array methods such as `.map()` or `.filter()`.
- **Array Method Chaining:** Avoid extensive array method chaining unless the array size is confirmed to be very small and optimizing for conciseness outweighs immediate readability concerns.

### Performance & Mutability Directives
- **Adding/Removing Items:** Always prioritize using `push()` and `pop()` for adding or removing elements at the end of an array, respectively.
- **Inefficient Operations (Avoid):** Never use `shift()` or `unshift()` operations due to their performance implications ($\mathcal{O}(n)$ complexity).
- **Lookup Optimization:** If an array is intended to be frequently queried using methods like `.includes()` or `.indexOf()`, consider restructuring the data source from an Array to a JavaScript `Set` for $\mathcal{O}(1)$ average time complexity lookups.

### Search & Variable Directives
- **Finding Single Items:** When you need to locate if *any* item meets a condition, use either `.find()` or `.some()`. **NEVER** use `.filter()` for this purpose, as it returns an array of all matches instead of indicating existence or finding the first match.
- **Variable Typing:** When declaring and assigning variables that hold arrays, always follow the guidelines specified in the [`typescript-variables`](#) skill documentation (Assuming a cross-reference to another skill).

