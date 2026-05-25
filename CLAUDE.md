# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What Nango is

Nango is an open-source platform for building product integrations. It manages OAuth/auth for 800+ APIs, provides a proxy for authenticated API calls, and runs user-authored TypeScript "functions" (syncs, actions, webhooks, on-event handlers) on a managed runtime.

## Commands

### Build

```bash
npm run ts-build              # Full TypeScript project-references build
npm run ts-clean              # Remove all dist/ and tsbuildinfo files
npm run webapp-build          # Build the React dashboard (packages/webapp)
npm run connect-ui:build      # Build the Connect UI widget (packages/connect-ui)
```

### Lint

```bash
npm run lint                  # ESLint across all packages
npm run lint:fix              # Auto-fix ESLint issues
```

### Tests

```bash
npm run test:unit             # Unit tests (*.unit.test.ts) — no Docker needed
npm run test:integration      # Integration tests (*.integration.test.ts) — uses testcontainers (Docker required)
npm run test:cli              # CLI snapshot tests (*.unit.cli-test.ts)

# Run a single package's unit tests
npm run test:unit --dir=packages/server

# Run a single test file
npx vitest run packages/runner/lib/exec.unit.test.ts
```

Integration tests spin up real Postgres, Elasticsearch, Redis, ActiveMQ, and Clickhouse containers via testcontainers. They are slower and require Docker.

### Local development

```bash
cp .env.example .env          # Fill in required vars (NANGO_ENCRYPTION_KEY at minimum)
npm run dev:docker            # Start Postgres, Redis, Elasticsearch, ActiveMQ, Clickhouse
npm run dev:watch             # Compile all TS packages in watch mode (run first)
npm run dev:watch:apps        # Start all services in watch mode (server, webapp, jobs, persist, orchestrator, metering, connect-ui)
# Or headless (no web UIs):
npm run dev:watch:headless
```

Dashboard: http://localhost:3000 · API server: http://localhost:3003

### Database migrations

```bash
npm run create:migration -- <name>    # Create a new Knex migration in packages/database
npm run undo:migration                # Rollback the last migration
```

### Docs

```bash
npm run docs                  # Generate snippets + LLM indexes, then start Mintlify dev server
npm run docs:generate:llms    # Regenerate llms.txt / llms-full.txt / api-catalog.txt only
cd docs && mintlify broken-links   # Validate all internal links (run after any rename/move)
```

## Architecture

### Monorepo layout

The repo is an npm workspaces monorepo under `packages/`. TypeScript project references in `tsconfig.build.json` define the build order. Key packages:

| Package | Role |
|---|---|
| `server` | Main HTTP API server + dashboard asset serving. Entry: `lib/server.ts` |
| `jobs` | Worker that picks up orchestrator tasks and executes them against runners |
| `runner` | Sandboxed Node VM that executes user TypeScript functions |
| `runner-sdk` | SDK base classes (`NangoActionBase`, `NangoSyncBase`) used inside function code |
| `orchestrator` | Task scheduler/dispatcher (HTTP service + DB-backed queue) |
| `scheduler` | Low-level cron/schedule engine backing the orchestrator |
| `fleet` | Manages runner node provisioning (Docker/ECR image lifecycle, supervisor) |
| `persist` | HTTP service that writes records and log messages from runners |
| `webapp` | React dashboard (Vite, React Router, SWR) |
| `connect-ui` | Embeddable OAuth widget served as a standalone Vite app |
| `shared` | Shared business logic (auth, connections, sync config, provider config, encryption) |
| `types` | TypeScript types only — imported as `type *`, not at runtime |
| `database` | Knex singleton + migrations for the main Postgres DB |
| `records` | Record storage (a separate Postgres schema) |
| `logs` | Elasticsearch-backed operation log client |
| `nango-yaml` | Parser for `nango.yaml` (v1 + v2 format) |
| `providers` | `providers.yaml` — the canonical 800+ API definitions |
| `cli` | `nango` CLI: `init`, `deploy`, `dev`, `dryrun`, etc. |
| `node-client` | Published `@nangohq/node` SDK |
| `authz` | RBAC permission definitions |
| `keystore` | Stores customer-scoped API keys |
| `kvstore` | Redis KV abstraction |
| `billing` | Stripe billing integration |
| `webhooks` | Outbound webhook dispatch to customers |
| `metering` | Usage metering service |

### Request routing in `server`

`lib/routes.ts` composes three sub-routers:

- **`/`** — `routes.public.ts`: External-facing customer API (auth flows, proxy, connections, functions, MCP, Connect sessions). Authenticated by secret key, public key, or connect session token.
- **`/api/v1`** — `routes.private.ts`: Dashboard API (session/cookie auth for the webapp).
- **`/internal`** — `routes.internal.ts`: Internal cross-service calls.

Controllers live under `lib/controllers/`. The preferred pattern for new endpoints is `asyncWrapper<EndpointType>()` with Zod validation at the top of the handler.

### Type system

All HTTP endpoint shapes are defined in `packages/types/lib/api.endpoints.ts` as TypeScript types named after their HTTP method + path (e.g. `PostPublicTriggerAction`). Each type has `Path`, `Method`, `Params`, `Querystring`, `Body`, and `Reply` fields. Controllers use `asyncWrapper<TheEndpointType>()` to get typed `req`/`res`.

The `Result<T, E>` pattern (from `@nangohq/utils`) is used pervasively instead of throwing. `Ok(value)` and `Err(error)` construct results; check with `.isOk()` / `.isErr()`.

### Function execution flow

1. A customer deploys TypeScript functions via the CLI (`nango deploy`). The CLI compiles, validates, and POSTs to `server`'s `/functions/deploy` endpoint, which stores the compiled code in the DB.
2. `orchestrator` schedules tasks (sync cadences) or dispatches immediate tasks (actions, webhooks).
3. `jobs` polls the orchestrator, picks up tasks, and calls `runner` over HTTP.
4. `runner` executes the compiled function code in a Node `vm.Script` sandbox, using `NangoActionRunner` or `NangoSyncRunner` (from `packages/runner/lib/sdk/sdk.ts`) as the `nango` context object.
5. The runner SDK calls back to `persist` to write records and logs, and to `server` for proxy calls.

### Provider definitions (`providers.yaml`)

Every supported API is a YAML entry in `packages/providers/providers.yaml`. Fields include `auth_mode` (OAUTH2, API_KEY, BASIC, etc.), `proxy.base_url`, token URLs, `connection_config` (user-supplied fields), and `credentials` (credential field schemas). The schema is validated by `scripts/validation/providers/schema.json`.

### `nango.yaml` / zero-yaml

Customer integration projects can use either a `nango.yaml` manifest (v1/v2, parsed by `packages/nango-yaml`) or the newer zero-yaml format (TypeScript-first, no YAML manifest, parsed by `packages/cli/lib/zeroYaml/`). The CLI handles both.

### Database

Main app data (connections, integrations, sync configs, teams, environments) lives in Postgres via Knex (`packages/database`). Records (synced external data) use a separate schema managed by `packages/records`. Fleet/node state uses yet another schema managed by `packages/fleet`.

Migrations are CJS files in `packages/database/lib/migrations/` named `YYYYMMDDHHmmss_description.cjs`.

### Environment flags

Runtime behavior is controlled by env vars parsed via `parseEnvs()` from `@nangohq/utils`. Many features use `FLAG_*` boolean env vars (e.g. `FLAG_AUTH_ENABLED`, `FLAG_HAS_PLAN`). The helpers `isCloud()`, `isEnterprise()`, `isSelfHosted()` from `@nangohq/utils` gate cloud-only behavior.

## Key conventions

- **ESM throughout**: all packages use `"type": "module"`. Imports must use `.js` extensions (even for `.ts` source files). No `require()`.
- **Strict TypeScript**: `exactOptionalPropertyTypes`, `noUncheckedIndexedAccess`, `noUnusedLocals`, `noImplicitReturns` are all enabled.
- **Zod for validation**: HTTP request bodies and query strings are validated with Zod. Use `zodErrorToHTTP()` from `@nangohq/utils` to format errors.
- **PR titles**: follow Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`, etc.). Docs-only PRs must start with `docs:`.
- **Test file naming**: `*.unit.test.ts` for unit, `*.integration.test.ts` for integration, `*.unit.cli-test.ts` for CLI snapshot tests.

## Docs guidance

The full docs AI guidance lives in `docs/AGENTS.md` (imported by `docs/CLAUDE.md`). Key rules when editing docs:

- Run `mintlify broken-links` from `docs/` after any rename, move, or heading change.
- Run `npm run docs:generate:llms` after changing navigation or provider metadata.
- Never use `{#anchor}` heading-id syntax — use `<a id="..."></a>` on the line above instead.
- Use sentence case for all titles and headings.
- Prefer Nango HTTP APIs over SDK snippets in agent-facing instructions.
