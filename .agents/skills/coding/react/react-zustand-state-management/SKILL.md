---
name: react-zustand-state-management
description: Guide for implementing and reviewing Zustand state management in TypeScript React apps. Use whenever adding or editing Zustand stores, selectors, middleware, persistence, or store-backed components. Follow this guide strictly for Zustand work; do not follow any other approach unless explicitly told otherwise by the user. Applies to .ts and .tsx files under the project source code folder (src for general single repo or other directory specified in AGENTS.md).
---

# React Zustand State Management

Strictly follow this guide for Zustand implementation. Do not follow any other approach unless explicitly told by the user.

## Instructions

### Core Principles

- Prefer Zustand for shared, cross-component, or cross-route state that is not purely local to a single component.
- Keep state local in React when it is only used by one component and does not need to be shared or persisted.
- Use one store per domain or feature (for example auth, cart, user profile, ui preferences) rather than one giant global store.
- Keep stores focused, predictable, and easy to test. A store should own one business concern.
- Prefer named exports and explicit types; avoid default exports.

### Store Structure

- Place stores under `src/stores/` or `src/lib/stores/` unless the project already uses a different convention in folder structure skill.
- Create a dedicated file per domain, such as `auth.store.ts` or `cart.store.ts`.
- Export the store hook, the store type, and any related selectors from the same file.
- Keep the store definition small and readable; extract helpers or selectors into separate utility functions when they become complex.
- Use `create<T>()` with explicit state and action types.

### State & Types

- Always define the state shape with TypeScript interfaces or types.
- Prefer discriminated unions or narrow types for async state (idle, loading, success, error) instead of loose booleans.
- Use type for unions and interface for object shapes when both are appropriate; be consistent with existing project conventions.
- Model state as immutable data. Update state via actions that return new values rather than mutating objects in place.
- If the project already uses Zustand middleware such as devtools, persist, or immer, follow that existing pattern; otherwise introduce middleware only when it clearly improves clarity or reliability.
- Use set inside actions to update partial slices; prefer functional updates when the new state depends on the previous state.

### Actions

- Keep actions simple and predictable. An action should either update state or trigger an async workflow; avoid mixing unrelated concerns inside one action.
- Name actions as verbs such as setUser, clearError, fetchProducts, or toggleSidebar.
- For async flows, separate concerns into start, success, error, and reset actions or equivalent.
- Use `async/await` inside actions when needed, but keep the business logic in a service layer if the project already has one.
- Handle loading and error states explicitly in the store; do not silently swallow failures.
- Do not call fetch directly from components; route data fetching through the store action and a service/helper layer.

### Selectors & Derived State

- Prefer selectors over reading the entire store in components.
- Use selectors to derive values such as counts, filtered lists, or computed booleans.
- Keep selectors small and composable. If a selector becomes too complex, extract it into a helper function.
- In React components, use `useStore((state) => state.someValue)` or equivalent to subscribe only to the pieces the component actually needs.
- When a component needs multiple values, prefer a single selector returning a small object or use a shallow comparer where appropriate.
- Avoid selecting the whole store unless the component truly needs the entire state tree.

### Performance

- Avoid re-rendering components unnecessarily by selecting only the values they need.
- If a component subscribes to many values, use a memoized selector or shallow-comparison pattern when the project already uses it.
- Keep store state normalized where possible; avoid storing large derived data in state if it can be computed from existing state.
- Refrain from putting unstable values such as new object literals or arrays into state unless necessary.
- When the store is used with React, ensure components subscribe to the smallest possible slice of state.

### Persistence & Middleware

- Use persistence only for state that is safe and useful to restore across reloads, such as UI preferences or lightweight auth/session data.
- Do not persist sensitive data or large, non-serializable payloads.
- If persistence is needed, add versioning and a safe migration strategy.
- Use createJSONStorage or the project’s existing storage abstraction rather than directly touching browser storage from the store.
- If SSR or hydration is involved, initialize persisted state carefully and avoid reading browser storage during server render.
- Keep middleware minimal. Introduce devtools, persist, or immer only when the project already benefits from them.

### Async Data & Server State

- For data-fetching workflows, keep the store responsible for local state transitions while the service layer handles network logic.
- Use explicit statuses such as isLoading, isError, hasLoaded, or status: `'idle' | 'loading' | 'success' | 'error'`.
- Avoid duplicating server state in multiple stores. If the app already uses React Query or similar, keep Zustand for client-only or cross-cutting state rather than duplicating remote query state.
- Reset error and loading state when a request starts or completes.

### Testing

- Test store actions and selectors directly whenever possible.
- Cover loading, success, error, and reset flows.
- Verify that selectors return the expected derived values and that actions update state correctly.
- Prefer integration tests with real store usage rather than mock-only tests.

### Anti-Patterns to Avoid

- Do not use Zustand for every piece of local UI state; local useState is still the right choice for component-local concerns.
- Do not mutate state in place inside actions.
- Do not store derived data that can be computed from existing state.
- Do not create one massive store for all app state.
- Do not overuse persistence, middleware, or subscriptions when simpler state management is sufficient.
- Do not use console.log in committed code; use the project logger or remove debug statements.

## Example

```ts
import { create } from 'zustand';
import { devtools } from 'zustand/middleware';

type TodoStatus = 'idle' | 'loading' | 'success' | 'error';

type Todo = {
  id: string;
  title: string;
  completed: boolean;
};

type TodoState = {
  todos: Todo[];
  status: TodoStatus;
  error: string | null;
};

type TodoActions = {
  setTodos: (todos: Todo[]) => void;
  addTodo: (title: string) => void;
  toggleTodo: (id: string) => void;
  fetchTodos: () => Promise<void>;
  clearError: () => void;
};

type TodoStore = TodoState & TodoActions;

export const useTodoStore = create<TodoStore>()(
  devtools((set, get) => ({
    todos: [],
    status: 'idle',
    error: null,

    setTodos: (todos) => set({ todos }),
    addTodo: (title) =>
      set((state) => ({
        todos: [
          ...state.todos,
          {
            id: crypto.randomUUID(),
            title,
            completed: false,
          },
        ],
      })),

    toggleTodo: (id) =>
      set((state) => ({
        todos: state.todos.map((todo) =>
          todo.id === id ? { ...todo, completed: !todo.completed } : todo,
        ),
      })),

    fetchTodos: async () => {
      set({ status: 'loading', error: null });

      try {
        const todos = await Promise.resolve([]);
        set({ todos, status: 'success' });
      } catch (error) {
        set({
          status: 'error',
          error: error instanceof Error ? error.message : 'Unknown error',
        });
      }
    },

    clearError: () => set({ error: null }),
  })),
);
```

## Selector Example

```ts
export const useTodoCount = () =>
  useTodoStore((state) => state.todos.filter((todo) => !todo.completed).length);
```

## Guidance for Agents

- When implementing Zustand, inspect the existing project structure first and follow local conventions.
- Prefer minimal, domain-oriented stores over generic abstractions.
- Keep the implementation easy to reason about and easy to remove if the app later switches to another approach.
- If the codebase already uses a particular middleware or store pattern, adapt to that convention instead of introducing a new one.
- If persistence or hydration is involved, explicitly consider SSR safety and data serialization.
- If a change would make the store too large or too coupled, refactor into a separate store or helper module.
- **DO NOT** add any comment inside function. Any comment outside is fine.