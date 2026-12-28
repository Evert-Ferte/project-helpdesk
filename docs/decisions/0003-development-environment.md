# 0003: Development environment

- Status: accepted
- Date: 2026-12-28

## Context
Development happens on two Windows 11 PCs: one at work (32 GB RAM) and one at home (16 GB RAM). Docker is not installed yet. "Production" is an old Linux laptop with 8 GB RAM. We need to decide where code is edited and where containers run during development.

Working on two machines means the setup must be reproducible from the repository alone: pinned tool versions, everything defined in Compose, a `.env.example`, and seed data created by scripts rather than copied between machines.

## Options
1. **Windows with Docker Desktop (WSL2 backend)**: everything runs locally and the laptop is only a deployment target from phase 3.
   - Pros: fast feedback, and dev and prod stay separate, as in a real company.
   - Cons: Docker Desktop uses RAM on the PC. File watching across the Windows/WSL boundary is slow unless the code lives inside the WSL filesystem.
2. **Windows with WSL2 and Docker Engine inside WSL (no Docker Desktop)**: same idea, lighter, and the same Linux commands as on the laptop.
   - Cons: a bit more setup. The code should live in the WSL filesystem (`~/projects/...`).
3. **VS Code Remote-SSH to the laptop**: edit on Windows, but code and containers live on the laptop.
   - Pros: a single Linux environment.
   - Cons: dev and "production" share the same 8 GB, and the separation between dev and prod is lost.

### Sub-question: where do the apps run during development?
- **A. Apps on the host, infrastructure in Docker**: Node runs the API and Angular directly on Windows, with fast hot reload. Docker runs only PostgreSQL (and Keycloak later). The full containerised stack is still built and tested in CI and on the laptop.
- **B. Everything in Docker**: closest to production, but hot reload through bind mounts from `C:\` is slow, and debugging is more awkward.

## Decision
Option 1 (Docker Desktop with the WSL2 backend) on both PCs, combined with sub-option A. The repository stays at `C:\projects\...`. Also:
- Pin the Node version (`.nvmrc` and `engines` in `package.json`) so both PCs match.
- Limit WSL2 memory in `%UserProfile%\.wslconfig` (for example `memory=8GB`) so Docker cannot use all the RAM on the 16 GB PC.
- Add `compose.full.yaml` (or a profile) to run the whole stack in containers when needed.

## Answered questions
- RAM: 32 GB (work PC) and 16 GB (home PC). Both are enough for Docker Desktop.
- Docker Desktop's licence is fine for this use.
