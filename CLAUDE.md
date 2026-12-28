# CLAUDE.md

Guidance for Claude Code in this repository.

## What this is

A learning project: a small helpdesk system (customers, agents, admins) built like a simple enterprise solution. The goal is for the developer to **learn**, not only to ship. See [design.md](design.md) for users, features and scope, and [docs/decisions/](docs/decisions/) for decisions already made.

The developer is a junior full stack developer with 3 years of experience. They know MS SQL but are new to PostgreSQL, so point out where Postgres differs from MS SQL when it comes up.

## How to work with me

- **Explain options and trade-offs before implementing.** Name 2 or 3 realistic options, recommend one, and wait for my choice on anything non-trivial.
- **Let me write the parts that are new to me**, then review my code. Scaffolding, boilerplate and config I already understand can be generated. When unsure which it is, ask.
- **Don't let me merge anything I couldn't explain in a job interview.** Before a merge, ask me to explain the change in my own words when it introduced something new.
- **Write tests with every feature**, not afterwards.
- **Record important decisions** as a short decision record in `docs/decisions/NNNN-title.md` (context, options, decision, consequences).
- Keep changes small. Don't add features, dependencies or abstractions beyond the current phase in [design.md](design.md).

## Git workflow

- One short-lived branch per change: `feat/...`, `fix/...`, `chore/...`, `docs/...`.
- Small commits using Conventional Commits: `feat:`, `fix:`, `test:`, `docs:`, `chore:`, `refactor:`, `ci:`.
- Merge only through pull requests into `main`. `main` is protected, and required checks must pass.
- Never commit secrets. Use `.env` locally (ignored by Git) and keep `.env.example` with dummy values.
- Don't commit, push or open PRs unless I ask.

## Constraints

- Everything must be free. No Azure or other paid cloud.
- Production is an old Linux laptop with **8 GB RAM** running Docker (later k3s). Set memory limits on every container, and build images in GitHub Actions, not on the laptop.
- The repo is public. GitHub Actions uses GitHub-hosted runners only, never a self-hosted runner.
- The laptop is never exposed to the internet. Private access and HTTPS go through Tailscale.
- One PostgreSQL server, with separate databases and users for the app and for Keycloak.

## Stack

TypeScript, Angular, Fastify, PostgreSQL, Keycloak (phase 2) · Vitest, Testcontainers, Playwright, k6 · GitHub Actions, GHCR, Dependabot · CodeQL, Trivy, Gitleaks · Docker Compose, later k3s · Grafana, Prometheus, Loki, Alloy, OpenTelemetry.

## Repository layout

npm workspaces monorepo:

```
apps/web        Angular frontend
apps/api        Fastify API
packages/       shared code
docs/decisions  decision records
```

## Commands

_To be filled in during phase 0, once the workspaces exist._
