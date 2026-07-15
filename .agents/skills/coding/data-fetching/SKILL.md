---
name: data-fetching
description: Guidance for data fetching implementation. Use whenever implementing, editing, or reviewing remote data fetching function for .ts or .tsx files. Strictly follow this guide for data fetching function implementation; do not follow any other approach unless explicitly told otherwise by the user.
---

# Typescript Variables
Strictly follow this guide when implementing, editing, or reviewing remote data fetching function. Do not follow any other approach unless explicitly told by the user.

## Instructions

### Approaches
- When fetching any data on server side code such as server function or server action, use only normal fetch. **DO NOT** use fetching library e.g. SWR or Tanstack Query.
- When fetching any data on client side code or component, always use fetching library e.g. SWR or Tanstack Query unless explicitly told otherwise by the user.
- For other guidelines, follow relevant skills in `.agents/skills`