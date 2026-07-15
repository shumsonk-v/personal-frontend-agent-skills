# AGENTS.md

> NOTE! This is per-project instructions. Be sure to check everything here and update stack as you see fit

Instructions for AI coding agents working in this repo (Codex, Cursor,
Copilot, Claude Code, Gemini CLI, etc. all read this file).

## Project overview
- Frontend app built with [e.g. Next.js, Tanstack Start, React + TypeScript (Vite)]
- State management: [e.g. Zustand, Redux]
- Styling: [e.g. Tailwind, CSS Modules, CSS-in-JS]

## Dev environment
- Install: `pnpm install`
- Dev server: `pnpm dev`
- Build: `pnpm build`
- Test: `pnpm test`
- Lint: `pnpm lint`

Run lint and test before considering a task done. Fix failures yourself rather than reporting them back unresolved.

## Code style (only what differs from defaults/linters)
- Strictly follow guidelines in `.agents/skills/coding`
- Make sure no code formatter warning before finishing task

## Architecture rules
- Prioritize placing architectural tasks with skills in `.agents/skills/architecture` per framework. `tanstack` for Tanstack Start and `nextjs` for Next.js.

## Boundaries
- When working with Tanstack Start, **DO NOT** modify `routeTree.gen.ts` file — they're auto-generated.
- Don't add new dependencies without flagging it first.
- Ask before installing any dependency.
- Ask before changing anything under `src/config/`, `public`.
- Do not expose raw internal error messages to the client.
- Do not use client-side state for sensitive authorization checks.
- Do not write hardcoded secrets or API keys.
- When any coding skill conflicts with code linting or formatter rule, ask user first before continue.

## Code Reviewing
Strictly follow guidelines in `.agents/skills/coding/code-review` for code reviewing principle and approach

## Skills
See `.agents/skills/` for task-specific workflows (e.g. TypeScript review practices). Agents that support the Agent Skills spec will pick these up automatically when relevant.
