---
name: code-review
description: Consolidated review guidance for assessing TypeScript, React, and general frontend code changes. Use this skill as the primary review checklist for pull requests, merge requests, or code diffs. Strictly follow this guide for code review work; do not follow any other approach unless explicitly told otherwise by the user.
---

# Code Review Guidance

Strictly follow this guide when performing code review. Treat this as the single source of truth for review decisions and use the more specific implementation skills as supporting references for the relevant areas.

## Instructions

### Review Scope
- Use this skill when reviewing changes in TypeScript, React, or general frontend code.
- Review the relevant implementation skill alongside this guide when the change touches a specific area such as functions, variables, React components, hooks, or advanced TypeScript types.
- Apply the project-level conventions in AGENTS.md as part of the review, especially for structure, naming, and styling expectations.

### Review Priorities
- Prioritize correctness, clarity, maintainability, and scalability over stylistic preference.
- Check whether the change solves the intended problem without introducing regressions.
- Prefer simple, readable solutions over clever abstractions that are harder to maintain.
- Flag code that is overly complex, duplicated, or difficult to reason about.

### TypeScript and React Checks
- For TypeScript logic, verify naming, typing, return values, and function structure against the relevant TypeScript skills.
- For React work, verify component structure, prop typing, hook usage, and separation of concerns against the React component and hook guidance.
- For advanced typing work, verify type safety, generic usage, and modeling decisions against the TypeScript types guidance.
- Ensure the code follows the project's linting, formatting, and TypeScript rules rather than personal preference.

### Maintainability and Clean Code
- Look for clear naming, focused responsibilities, and minimal side effects.
- Flag unnecessary helper extraction, deeply nested logic, duplicated code, or overly broad functions.
- Encourage extraction when a block becomes hard to follow, repeated, or responsible for multiple concerns.
- Prefer predictable behavior and straightforward control flow over premature optimization.

### Review Comments and Actions
- When a change should be improved, leave a specific review comment that explains the issue and suggests a concrete improvement.
- Keep comments actionable, concise, and focused on the code rather than the author personally.
- If the change is acceptable, leave a short approval comment such as: "LGTM (checked with agent skill: 'code-review')".

### Boundaries
- Do not modify files in the current branch, pull request, or merge request unless the user explicitly authorizes it.
- If the user wants edits made, ask for permission first and then apply the change directly.
- If the change is outside the scope of the review request, note that clearly instead of making assumptions.

## Example Review Comment
- "This helper is doing two jobs and would be easier to maintain if the parsing logic were extracted into a separate function."
- "The prop typing here is too loose for a shared component; consider making the contract explicit and reusable."
- "This async flow is hard to follow because the error handling is mixed with the data transformation. Consider separating those concerns."
