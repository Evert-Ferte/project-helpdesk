# 0002: Dev-only identity in phase 1

- Status: accepted
- Date: 2026-12-23

## Context
Keycloak arrives in phase 2, but phase 1 already needs to know who the user is: customers may only see their own tickets.

## Options
1. **Seeded users and a dev header**: a `users` table with seeded customers, agents and an admin. The API reads an `X-Dev-User` header, and the UI has a user switcher.
2. **No users in phase 1**: simplest, but ownership, roles and their tests would all have to be added in phase 2 at once.
3. **Keycloak in phase 1**: realistic, but too many new things at the same time.

## Decision
Option 1. Identity is resolved in a single place (a Fastify hook or plugin) that puts a `currentUser` on the request. All other code uses only `currentUser`.

## Consequences
- In phase 2 only that single place changes: it validates the Keycloak token instead of reading the header. Ownership logic and tests stay the same.
- **Risk:** the header lets anyone become anyone. It must be turned off unless `NODE_ENV=development`, and a test must prove that the header is ignored in production mode.
