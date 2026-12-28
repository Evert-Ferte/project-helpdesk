# Helpdesk learning project: handoff

This summarises an earlier planning conversation. Please continue from here.

## About me
- Junior web/full stack developer with 3 years of experience.
- Familiar with MS SQL, new to PostgreSQL.
- I will use Claude Code for this project.
- The goal is to **learn**, not just to ship.

## What I want to learn
DevOps, full stack, security, data logging, maintenance, design, performance, automated testing before deployment, performance testing, Docker, Kubernetes, Grafana (monitoring and alerting), Git, GitHub, Dependabot, Angular, Fastify, Keycloak, identity management as a separate service, and databases.

## The project
A small helpdesk system (a mini Jira Service Desk), built like a simple enterprise solution.
- **Customers** submit tickets and follow their own.
- **Agents** handle tickets.
- **Admins** manage teams and roles.

## Constraints
- Must be free. **Azure is skipped.**
- Runs in Docker on an old laptop with Linux server and **8 GB RAM**.
- Public GitHub repo (free Actions runners and CodeQL). Never commit secrets.
- Do not expose the laptop to the internet. Use Tailscale for private access and HTTPS.
- No self-hosted GitHub runner on the public repo.

## Stack
| Area | Choice |
|---|---|
| App | TypeScript, Angular, Fastify, PostgreSQL, Keycloak |
| Testing | Vitest, Testcontainers, Playwright, k6 |
| CI/CD | GitHub Actions, GitHub Container Registry, Dependabot |
| Security scanning | CodeQL, Trivy, Gitleaks |
| Running | Docker Compose first, later k3s |
| Monitoring | Grafana, Prometheus, Loki, Alloy, OpenTelemetry |
| Reverse proxy | Traefik or Caddy (not yet decided) |

Also in scope: OpenAPI contracts, database migrations, secrets management, backups with restore tests, accessibility, and short decision records.

## Fitting into 8 GB
Estimated use without k3s is 3–4.5 GB; k3s may add about 1 GB. Measure with `docker stats`.
- Build images in GitHub Actions, not on the laptop.
- Set memory limits on every container.
- One PostgreSQL server, with separate databases and users for the app and Keycloak.
- Run k6 from another computer.
- Replace Compose with k3s later; don't run the full app in both.
- No tracing storage at first. Keep logs and metrics for 1–2 weeks.

## Plan
Times assume a few evenings a week and are rough.

| Phase | Work | Done when | Time |
|---|---|---|---|
| 0. Foundation | Git, GitHub repo, structure, linting, `CLAUDE.md`, `design.md`, Dependabot, empty Angular, Fastify and PostgreSQL containers | One command starts everything; Actions checks every PR | 1–2 weeks |
| 1. Core tickets | Create, list, view, comment, change status; migrations, validation, OpenAPI, tests | Main flow works; failing tests block a merge | 4–6 weeks |
| 2. Identity and security | Keycloak login, three roles, API permissions, audit trail, scanning | Tests prove one customer can't read another's tickets | 4–5 weeks |
| 3. Deployment and maintenance | Images to registry, automatic deploy, HTTPS, secrets, nightly backups, rollback | A merge reaches the laptop without manual copying; a backup is restored | 3–4 weeks |
| 4. Monitoring | Structured logs, metrics, dashboards, alerts | Stopping the database triggers an alert and logs show the cause | 3–4 weeks |
| 5. Performance | 100,000 tickets, k6, queries, indexes, pagination | Before and after numbers exist | 2–3 weeks |
| 6. Kubernetes | k3s, health checks, resource limits, rolling updates | A release causes no downtime | 5–7 weeks |

**Backlog, not now:** email notifications, real-time updates, multiple organisations, microservices.

## Git workflow
- First step: `git init` and a `.gitignore`, before any project code.
- Short-lived branch per change, small commits (`feat:`, `fix:` and so on).
- Merge through pull requests. Protect `main`; require checks once they exist.

## How Claude should work with me
Please include these rules in `CLAUDE.md`:
- Explain the options and trade-offs before implementing.
- Let me write the parts that are new to me; review my code.
- Don't let me merge anything I couldn't explain in a job interview.
- Follow the Git workflow above.
- Write tests along with each feature, and record important decisions.

## Next step
Start phase 0: help me write `design.md` (users, features, phase 1 scope) and `CLAUDE.md`. Ask me about anything that is still open.
