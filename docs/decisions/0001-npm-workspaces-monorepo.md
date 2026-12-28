# 0001: npm workspaces monorepo

- Status: accepted
- Date: 2026-12-23

## Context
The Angular frontend, the Fastify API and shared code (such as types generated from OpenAPI) change together. One repository keeps a feature and its tests in a single pull request.

## Options
1. **npm workspaces**: built into npm and nothing extra to install. Little magic.
2. **pnpm workspaces**: faster installs and stricter dependency handling, but one more tool.
3. **Nx**: generators, caching and dependency graphs. Powerful, but it hides much of what this project wants to teach.

## Decision
npm workspaces, with `apps/web`, `apps/api` and `packages/*`.

## Consequences
- Every piece of build configuration is visible and has to be understood.
- No build caching across packages. That is acceptable at this size.
- We can move to pnpm later without changing the folder layout.
