---
name: react-components
description: Guide for building React components with TypeScript. Use whenever implementing, editing, or reviewing a TypeScript React component, including function vs ref-forwarding component structure, props typing, hook usage (useCallback, useEffect, Suspense, Activity), custom hook extraction, and component-splitting judgment. Strictly follow this guide for TypeScript React component work; do not follow any other approach unless explicitly told otherwise by the user. This skill applies to .tsx files under project source code folder (src for general single repo or other directory specified in AGENTS.md)
---

# React Component Orchestration

Strictly follow this guide when working with TypeScript React component implementation. Do not follow any other approach unless explicitly told by user.

## Instructions

### Component Structure

- Prioritize using `function` for component orchestration, see example below
- Avoid using `React.FC` style
- Only use `lambda function` for component wrapped in `memo`
- Add component `displayName` only where inference breaks: components wrapped in `memo()`, or built via a factory/HOC. Named function/const components already get a usable name from static analysis — don't add `displayName` to those.
- Prefer extracting logic into a custom hook over splitting a component into separate "presentational" and "container" files. Reach for the presentational/container split only if the user's codebase already follows that convention.
- Split a component when it's doing more than one job (e.g. data-fetching + layout + interaction), not based on a fixed nesting-depth count. Use judgment over a hard numeric ceiling.
- **DO NOT** add any comment inside component function. Any comment outside is fine.

### Ref Handling

- If the project targets React 19 or later, accept `ref` as a regular prop on the function component instead of using `forwardRef`.
- If the project targets React 18 or earlier, use `forwardRef`, enforce its generic typing, and default the `ref` type to the top-level element inside unless explicitly told otherwise by the user.
- Ask the user which React version the project targets before choosing between the two approaches above, if it isn't already clear from the codebase.

### Props & Typing

- Always declare type of props separately, see example below
- If another component's prop type is needed for reference, use the built-in `React.ComponentProps<typeof Component>` for type inference.
- Only fall back to a custom `GetComponentProps` utility (see example below) when the built-in doesn't cleanly unwrap a `memo`/`forwardRef`-wrapped component's props, and leave a comment explaining why the custom utility was needed.
- If a custom type-infer utility is needed, create a separate TypeScript file called `utilities.ts` in `src/types/`

### Hooks

- Before using any React hook, take a look in `react-hooks` skill first for the hook guidelines
- Assume the React Compiler is present unless told otherwise by the user; if so, skip manual `useCallback`/`useMemo` entirely.
- If the React Compiler is not present, memoize an event handler with `useCallback` only when it is passed to a `memo`-wrapped child, or used as a dependency elsewhere (e.g. in another hook's dependency array). This single test replaces a longer checklist — if neither applies, don't use `useCallback`.
- Use minimum-to-no `useEffect`. Prefer deriving values during render or handling logic in event handlers; reach for `useEffect` only for genuine synchronization with an external system.
- If implementing a component with `Suspense`, a plain/static fallback (e.g. a spinner or skeleton) is fine as-is — memoize it only if it turns out to be expensive to render.
- If this project is using React 19 or later, introduce `<Activity>` when a component needs to be hidden but should retain its state while hidden.

### Linting & Formatting

- Enforce linting or code formatter rules if applicable and avoid warning or error if possible. If the result is unavoidably conflict with rules, put a linting suppression comment along with the reason why you have to do that way.

## Example

```
// GOOD

/* For general component */
type MyComponentProps = {
  value: string;
};

function MyComponent({ value }: MyComponentProps) {
  return <div>{value}</div>;
}


/* memo component example */
type MyComponentProps = {
  value: string;
};

const MyComponent = memo(({ value }: MyComponentProps) => {
  return <div>{value}</div>;
});

MyComponent.displayName = 'MyComponent';


/* ref-as-prop example (React 19+) */
type MyRefComponentProps = {
  value: string;
  ref?: React.Ref<HTMLDivElement>;
};

function MyRefComponent({ value, ref }: MyRefComponentProps) {
  return <div ref={ref}>{value}</div>;
}


/* forwardRef example (React 18 and earlier) */
type MyRefComponentProps = {
  value: string;
};

const MyRefComponent = forwardRef<HTMLDivElement, MyRefComponentProps>((props, ref) => {
  const { value } = props;
  return <div ref={ref}>{value}</div>;
});

MyRefComponent.displayName = 'MyRefComponent';


/* custom hook extraction example, in place of presentational/container split */
function useUserList(data: User[]) {
  // derived state, handlers, etc. live here
  return { data };
}

type UserListProps = {
  data: User[];
};

function UserList({ data }: UserListProps) {
  const { data: users } = useUserList(data);
  return (
    <ul>
      {users.map((user) => <li key={user.id}>{user.name}</li>)}
    </ul>
  );
}
```

## Component Props Infer Helper

Prefer the built-in `React.ComponentProps<typeof Component>` first. Only use this custom utility when the built-in doesn't cleanly unwrap a `memo`/`forwardRef`-wrapped component's props:

```
export type GetComponentProps<T> = T extends React.FC<infer P> | React.ComponentType<infer P> ? P : never;
```
