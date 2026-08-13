---
name: react-hooks
description: Guide for using React hook with TypeScript. Use whenever implementing, editing, or reviewing a TypeScript React hook. Strictly follow this guide for TypeScript React hook work; do not follow any other approach unless explicitly told otherwise by the user. This skill applies to .ts or .tsx files under project source code folder (src for general single repo or other directory specified in AGENTS.md)
---

# React hook implementation

Strictly follow this guide when working with React hook implementation. Do not follow any other approach unless explicitly told by user.

## Instructions

### General
- Make sure the hook is imported in the top import section of the file
- Enforce zero linting or code formatter warning when importing hook and its usage
- Make sure `useState` and `useRef` always come with proper type in generic, see below for example
- **DO NOT** add any comment inside hook function. Any comment outside is fine.
- **Avoid** using `useLayoutEffect` without explicit approval.

### States
- If `useState` has no conditional type with `undefined` (i.e. `<string | undefined>`), always add a default value if no initial value was explicitly specified, see below for example
- `useState` initial value can be either value, variable, function assignment or undefined
- When creating `useState`, always use `[variable, setVariable]` pattern for naming convention by always add `set` prefix in front of the name of the second member of `useState` array and enforce `camelCase` naming convention for both members.

### Ref
- When using `useRef`, always add initial value. Set it to `null` if no value is applicable
- When using `useRef`, always use the name suffix as `Ref`. If no case was explicitly specified by linter or code formatter rules, use `camelCase` as default convention. See below for example

### Memo
- Always use `useMemo` with an expensive operation i.e. array population or manipulation. Skip it if there is only cheap task inside.

### Context
- When working with importing context to use inside component, always use `use` hook if the project targets React 19. Otherwise, use `useContext` instead.

### React 19+
- If the project targets React 19 or later, suggest `useFormState` if this project is not using any other form library such as React Hook Form.
- If the project targets React 19 or later, prioritize `useEffectEvent` over `useEffect` when it's the better choice.
- If the project targets React 19 or later, introduce `useTransition` if component needs to update some state with non-blocking UI process
- If the project targets React 19 or later, introduce `useOptimistic` implementation if working with a list that needs to be optimistically updated after some task has been done
- If the project targets React 19 or later, introduce `useId` when random id is needed for a component key or anywhere in a component

## Example
```
// GOOD
const [message, setMessage] = useState<string>('');
const [count, setCount] = useState<number | undefined>();

const inputRef = useRef<HTMLInputElement>(null);
const countRef = useRef<number>(0);


// BAD
const [message, setMessage] = useState<string>();   // no initial value
const countRef = useRef<number>();    // no initial value
const dropdownRef = useRef(null);   // no type
```