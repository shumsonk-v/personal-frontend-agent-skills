---
name: folder-structure
description: Guide for working with folder structure in a Next.js (app router) project. Use whenever creating or reviewing TypeScript or TSX files. Strictly follow this guide for file structure work; do not follow any other approach unless explicitly told otherwise by the user. This skill applies to .ts or .tsx files under the project source code folder (src for general single repo or other directory specified in AGENTS.md).
---

# Next.js Folder Structure

Strictly follow this guide for file structure work; do not follow any other approach unless explicitly told otherwise by the user.

## Project Structure

Use the following structure as the default layout for a Next.js project:

```yaml
public/
  - ...assets...
src/
  constants/
  components/
  libs/
  stores/
  utils/
  app/  
  globals.css
  package.json
  tsconfig.json
  next.config.ts
  postcss.config.mjs
```

## File Placement Rules

### React Components (.tsx)
- Place all components in src/components.
- Separate components by business domain when possible, for example:
  - src/components/features/products/ProductCard.tsx
  - src/components/features/products/ProductActionButton.tsx
- Do not group components by page type unless they are not domain-specific, such as pill or tag components.
- Place shared, non-domain-specific components in src/components/shared, for example:
  - src/components/shared/layout/Header.tsx
  - src/components/shared/action/ContactButton.tsx
  - src/components/shared/providers/AppProvider.tsx
- Place shared layout templates in src/components/shared/templates, for example:
  - src/components/shared/templates/ListContainer.tsx

### React Hooks (.ts, .tsx)
- Place custom React hooks in src/components/shared/hooks.
- Follow the TypeScript and React skills for hook implementation.

### Utilities (general helpers)
- Place general helper files in src/utils.
- Do not place helper functions that call external data sources in this folder.
- Group helpers by responsibility, for example:
  - src/utils/string.ts
  - src/utils/number.ts
  - src/utils/array.ts
- Do not create one function per file.

### Libraries (client/server functions)
- Place client or server action function files in src/libs.
- Only place functions that call external data sources, such as APIs or databases, in this folder.
- Group library functions by area or business domain, for example:
  - src/libs/products/products.ts
  - src/libs/users/users.ts
- Do not create one function per file. Try leverage code-splitting and tree-shakable approach.

### State Management
- Place store and state-management files in src/stores.
- Keep one store and relevant actions per file.

### Constants
- Place constant files in src/constants.
- Group constants by its business domain or feature.
- If any constant cannot be grouped, place it in src/constants/app.ts by default
- **DO NOT** add any function in constant file. If function is needed, use utilities approach instead.
- If constant object or constant array population is required, use utilities approach instead.


## Misc. Instructions
- **DO NOT** modify next.config.ts unless user explicit approval
