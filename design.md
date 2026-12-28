# Helpdesk: design

A small helpdesk system, like a mini Jira Service Desk, built the way a simple enterprise product would be. It is a learning project: everything here should be explainable in a job interview.

Status: **draft**. Points marked *(proposal)* are not decided yet.

## Users and roles

| Role | Who | Can do |
|---|---|---|
| Customer | Someone who needs help | Create tickets, see and comment on **only their own** tickets, confirm or reopen a resolved ticket |
| Agent | Support staff | See all tickets, comment, change status and priority, assign tickets to themselves |
| Admin | Team lead or operator | Everything an agent can do, plus manage teams and roles (phase 2 and later) |

One person has exactly one role. *(proposal; multiple roles can come later through Keycloak.)*

## Concepts

- **Ticket**: title, description, status, priority, customer (owner), assigned agent (optional), created and updated time.
- **Comment**: text, author, time. It belongs to one ticket. Comments cannot be edited or deleted, so the conversation stays trustworthy. *(proposal)*
- **User**: id, display name, email, role. In phase 1 users are seeded. From phase 2 Keycloak is the source of identity, and the app keeps only a local copy linked by the Keycloak subject id.

### Ticket statuses

Five fixed statuses. The API enforces which changes are allowed. The UI only shows the allowed options, but the API is what actually prevents the rest.

```
New ──► In progress ──► Resolved ──► Closed
 │          ▲  │            │
 │          │  ▼            │ (customer reopens)
 │   Waiting on customer    │
 │          ▲               │
 │          └───────────────┘ → In progress
 └──────────────────────────────► Closed (duplicate / spam)
```

| From | To | Who |
|---|---|---|
| New | In progress | Agent |
| New | Closed | Agent (duplicate or spam) |
| In progress | Waiting on customer | Agent |
| Waiting on customer | In progress | Agent, **or automatically** when the customer adds a comment |
| In progress | Resolved | Agent |
| Resolved | Closed | Customer (confirms) or agent |
| Resolved | In progress | Customer (reopens) |
| Closed | (none) | Final state |

### Priority *(proposal)*

Low, Normal (default), High, Urgent. Only agents can change it. Customers don't choose a priority, because in practice everyone would pick "Urgent".

## Phase 1 scope: core tickets

### In scope

**Customer**
- Create a ticket (title and description, validated).
- List their own tickets, newest first, with a status filter.
- View one ticket with its comments.
- Add a comment.
- Confirm (close) or reopen a resolved ticket.

**Agent**
- List all tickets, with a status filter, plus a filter for "assigned to me" or "unassigned".
- View any ticket, add comments, change status (following the rules above) and change priority.
- Assign a ticket to themselves or unassign it.

**Admin**: in phase 1 an admin behaves like an agent.

**Engineering**
- Database migrations from the very first table.
- An OpenAPI contract for every endpoint, plus request validation (Fastify JSON schema).
- Dev-only identity: seeded users, and the API reads an `X-Dev-User` header. The UI has a user switcher. See [decision 0002](docs/decisions/0002-phase-1-dev-identity.md).
- Unit tests (Vitest), API and database integration tests (Testcontainers), and one end-to-end happy path (Playwright).
- Ownership tests from day one: a customer gets `404` for another customer's ticket.
- List endpoints accept a simple `limit` (maximum 100). Proper pagination comes in phase 5, together with measurements.

### Out of scope for phase 1

| Item | When |
|---|---|
| Real login, Keycloak, roles from tokens | Phase 2 |
| Teams and admin screens | Phase 2 |
| Internal notes (agent-only comments) | Phase 2 (a good authorisation test) |
| Audit trail | Phase 2 |
| Attachments | Backlog |
| Email notifications, real-time updates, multiple organisations | Backlog |
| Full-text search | Phase 5 or backlog |

### Done when
The main flow works end to end: a customer creates a ticket, an agent picks it up, they exchange comments, the agent resolves it and the customer closes it. Failing tests block a merge.

## Non-functional requirements

- **Security**: the API never trusts the client. Every query that reads tickets is filtered by the current user. No secrets in Git. The dev identity header is turned off outside development, and a test proves it.
- **Accessibility**: keyboard navigation, labelled form fields, sufficient contrast. Target WCAG 2.2 AA for the main flow.
- **Resources**: the whole stack must fit on an 8 GB laptop. Every container has a memory limit.
- **Observability**: structured JSON logs from the start (Fastify's built-in logger, pino). Metrics and dashboards come in phase 4.

## Architecture (first version)

```
Browser ──► Angular (static files) ──► Fastify API ──► PostgreSQL
                                          │
                                (phase 2) └──► Keycloak (same Postgres server, own DB and user)
```

The repository is an npm workspaces monorepo ([decision 0001](docs/decisions/0001-npm-workspaces-monorepo.md)):

```
apps/web        Angular
apps/api        Fastify
packages/       shared code, such as types generated from OpenAPI
docs/decisions  short decision records
```

## Open questions

1. **Ticket ID format.** *(proposal: an internal `bigint` identity key, shown to users as `HD-123`. A UUID is the alternative; we compare them when we create the first migration.)*
2. **Traefik or Caddy.** Not needed until phase 3.
3. **UI language.** *(proposal: English only, no internationalisation in phase 1.)*
