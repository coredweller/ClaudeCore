---
description: Scaffold a new Node.js TypeScript REST API with Fastify v5, Zod, Drizzle ORM, Vitest, and a sample endpoint
argument-hint: "[project name]"
allowed-tools: Bash, Read, Write, Edit, Glob, Grep, mcp__context7__resolve-library-id, mcp__context7__query-docs
disable-model-invocation: true
---

# Scaffold TypeScript REST API (Fastify + Zod + Drizzle + Vitest)

**Project name:** $ARGUMENTS (default to "my-api" if not provided)

Delegate to the `typescript-api` skill for all patterns, templates, and reference files. The skill's `reference/` files hold the exact code for every file below. This command only sets the order. If a step here and a reference file disagree, the reference file wins.

## Pre-requisites

1. Read the `typescript-api` skill: `SKILL.md` and every file in the **Reference Files** table. Skip the **Optional Reference Files** (`service-clients.md`, `service-observability.md`); the scaffold needs neither.
2. Use Context7 MCP (`resolve-library-id` then `query-docs`) to verify current Fastify, Zod, and Drizzle APIs before generating code. Key libraries: `fastify/fastify`, `colinhacks/zod`, `drizzle-team/drizzle-orm`.
3. Verify Node.js 24 ESM patterns (`"type": "module"`, `.js` extensions in imports, `import.meta.url`) against Context7. Do NOT generate CommonJS patterns (`require`, `module.exports`, `__dirname`).

> **Naming note:** The scaffold uses `WorkItem` as the sample domain class, matching the skill's templates. When adapting for your own domain, avoid names that shadow Node.js built-ins or common package names.

## Steps

1. **Create the project and pin dependencies.** Run:
   ```bash
   mkdir $ARGUMENTS && cd $ARGUMENTS
   ```
   Create `.npmrc` containing `save-exact=true`. Create `package.json` from `reference/service-config.md`, copying its `type`, `engines`, `scripts`, `dependencies` and `devDependencies` exactly. Set `name` to the project name. Then run `npm install`. Every version is an exact pin, so never add `^` or `~`. Before bumping any pin, read the "Constraints when bumping" note in the same file.

2. **Create TypeScript configuration.** Create `tsconfig.json` (build config, `src/` only, `outDir: dist`) and `tsconfig.test.json` (extends the build config, `rootDir: "."`, includes `test/`, `noEmit: true`), both from `reference/service-config.md`.

3. **Create Vitest configuration.** Create `vitest.config.ts` from `reference/service-config.md`. It needs `clearMocks: true` **and** `restoreMocks: true` (Vitest 4+ needs both), placeholder `env` values for `NODE_ENV` and `DATABASE_URL` so `src/config.ts` doesn't throw on import, and `LOG_LEVEL: 'error'` to keep routine 4xx logs out of test output. No test connects to a database.

4. **Create lint and format configuration.** Create `eslint.config.js` (ESLint 10 flat config via `defineConfig` from `eslint/config`, with `projectService.allowDefaultProject` + `defaultProject: 'tsconfig.test.json'` and the test-scoped `unbound-method` override), `.prettierrc.json`, and `.prettierignore`, all from `reference/service-config.md`. Do NOT use `projectService: true` or `tseslint.config()`, and never create `.eslintrc.*` files.

5. **Configure Claude.**
   - Copy everything from this repository's `.claude` folder that relates to TypeScript/Node or is cross-cutting into the new repository's `.claude` folder:
     - rules: `code-standards.md`, `core-behaviors.md`, `verification-and-reporting.md`, `leverage-patterns.md`
     - agents: `typescript-expert.md`, `code-reviewer.md`, `security-reviewer.md`, `postgresql-database-reviewer.md`, `architect.md`, `sql-expert.md`, `css-expert.md`
     - skills: the `typescript-api` folder
   - Copy `.claude/skills/typescript-api/assets/templates/CLAUDE.md.template` to the new project's root as `CLAUDE.md` and replace `{{PROJECT_NAME}}` with the project name.
   - Leave the rest of the template unchanged. It describes the layout this command generates.

6. **Create the directory structure** from the layout in `reference/service-config.md`:
   ```
   src/domain/
   src/errors/
   src/middleware/
   src/repositories/
   src/services/
   src/routes/
   src/validation-schema/
   src/schema/
   test/unit/
   test/integration/
   migrations/
   ```
   Do not create `src/validation/`. It is only for Shape A manual validation, which the sample routes don't use.

7. **Create `src/config.ts` and `.env.example`** from `reference/service-config.md`.
   - `config.ts` holds the Zod env schema: `NODE_ENV`, `PORT`, `LOG_LEVEL`, `DATABASE_URL`, `DB_POOL_MAX`, `DB_IDLE_TIMEOUT_MS`, `DATABASE_SSL` (using `z.stringbool()`, not `z.coerce.boolean()`).
   - Also add the `fieldMeta` record with `DATABASE_URL` marked `sensitive: true`, and `getProperties()` for redacted logging.
   - `.env.example` lists all seven variables.

8. **Create `src/logger.ts`.** This is the shared Pino instance from `reference/service-app.md`: level from `config.LOG_LEVEL`, `pino-pretty` only in development, using the spread pattern (not `transport: cond ? … : undefined`).

9. **Create `src/db.ts`** from `reference/service-database.md`.
   - It uses a `pg` `Pool` with `initDb()` (returns early on double-init, verifies with `pool.connect()`), `getDb()` (throws if uninitialized), idempotent `closeDb()`, and `checkDb()`.
   - It exports the `Db`, `TX`, and `DbClient` types.
   - There is no module-level `db` export and no `postgres` (postgres.js) dependency.

10. **Create the Drizzle schema and config.**
    - Create `src/schema/work-items.schema.ts` (`uuid().primaryKey().defaultRandom()`, `{ withTimezone: true }` on every timestamp, inferred `WorkItemRow`/`NewWorkItemRow`) and the `src/schema/index.ts` barrel, both from `reference/service-database.md`.
    - Create `drizzle.config.ts` from `reference/service-config.md`. It reads `process.env['DATABASE_URL']` directly and never imports `src/config.ts`.

11. **Create error handling** from `reference/service-errors.md`:
    - `src/errors/`: `ExtendableError.ts`, `codes.ts`, `types.ts`, `domain.ts`, `helpers.ts`
    - `src/middleware/typedErrorMapper.ts`
    - Every error uses the envelope `{ success: false, message, reason_code }`. `registerErrorMapper()` is the only place an error class is mapped to an HTTP status.

12. **Create `src/domain/work-item.ts`** from `reference/service-domain.md`.
    - It defines the `WorkItemId` branded type with `newWorkItemId()` / `workItemIdFrom()`, the readonly `WorkItem` interface, `createWorkItem(title)`, and `reconstituteWorkItem(...)`.
    - Do not create `src/domain/errors.ts`: `Result<T>` is optional, and nothing in the scaffold uses it.

13. **Create the repository.** Create `src/repositories/work-item.repository.interface.ts` from `reference/service-domain.md` and `src/repositories/work-item.repository.ts` from `reference/service-implementation.md`.
    - Every method takes `db: DbClient` first.
    - The repository never calls `getDb()` and never returns Drizzle row types.

14. **Create the service.** Create `src/services/work-item.service.interface.ts` from `reference/service-domain.md` and `src/services/work-item.service.ts` from `reference/service-implementation.md`.
    - Methods throw `NotFoundError` / `DomainValidationError` and never return `Result<T>`.
    - The service calls `getDb()` and passes the handle to the repository.
    - Log at `warn` for expected failures, `info` for mutations, and `debug` for reads.

15. **Create `src/validation-schema/work-items.schema.ts`** from `reference/service-implementation.md`: `WorkItemSchema`, `ListWorkItemsResponseSchema`, `CreateWorkItemSchema`, and `WorkItemIdParamSchema` (using `z.uuid()`).

16. **Create routers** from `reference/service-implementation.md`:
    - `src/routes/work-items.ts`: `createWorkItemsRouter(deps)` returns a `FastifyPluginCallbackZod` (callback style with `done()`, not async).
      - Every route declares `schema.response`.
      - Handlers throw or return a value and never call `reply.status(4xx).send(...)`.
      - Each handler emits one `logFields` summary line.
    - `src/routes/health.ts`: `createHealthRouter(checkDb)` serves `/`, `/live`, `/startup` (no dependency check) and `/ready` (awaits `checkDb()`, 503 when unreachable).

17. **Create `src/app.ts`** from `reference/service-app.md`.
    - `loadApp(deps)` uses `Fastify({ loggerInstance: logger })`. Do not use `logger:`; that throws in Fastify v5.
    - Register in the fixed order from that file:
      1. type provider compilers
      2. `enforceRouteSchemas(app)`
      3. `@fastify/sensible`
      4. `setNotFoundHandler`
      5. `registerErrorMapper(app)`
      6. dependency construction
      7. `createWorkItemsRouter` under `{ prefix: '/api/v1' }`
      8. `createHealthRouter(checkDb)` last, unprefixed
    - Do no resource access here.

18. **Create `src/server.ts`** from `reference/service-lifecycle.md`. It is the only entry point.
    - Run `loadApp()` → `initDb()` → `migrate()` (from `drizzle-orm/node-postgres/migrator`) → `listen()` inside `start()`. On any startup failure, `start().catch(...)` logs one `fatal` line, calls `closeDb()`, and exits 1.
    - Handle SIGTERM/SIGINT with a `shuttingDown` guard, `closeIdleConnections()`, `server.close()`, then `closeDb()`.
    - Start an unref'd 10 s force-exit timer when shutdown begins.

19. **Generate the first migration.** `drizzle.config.ts` throws without `DATABASE_URL`, but `drizzle-kit generate` never connects, so a placeholder is enough:
    ```bash
    DATABASE_URL=postgres://unused:unused@localhost:5432/unused npm run db:generate
    ```
    Verify `migrations/` contains a `.sql` file for the `work_items` table.

20. **Add `.gitignore`.** Cover: `node_modules/`, `dist/`, `coverage/`, `.env`, `*.local`, `.DS_Store`, `*.log`.

21. **Add Docker support.** Create `Dockerfile` and `docker-compose.yml` from `reference/service-config.md`.
    - The Dockerfile has two stages: build (type-check + compile) and runtime (`npm ci --omit=dev`, copies `migrations/`, runs as `USER node`).
    - Compose runs the app and `postgres:17-alpine` with health checks, and starts the app only after `depends_on: db: condition: service_healthy`.

22. **Write unit tests** from `reference/service-tests.md`:
    - `test/unit/work-item.service.test.ts`:
      - `listAll` returns the repository result
      - `getById` resolves when found and rejects with `NotFoundError` when missing
      - `create` returns the item with a trimmed title
      - `create` rejects blank or whitespace titles with `DomainValidationError` (`it.each`)
      - `delete` resolves when deleted and rejects with `NotFoundError` when missing
      - Assert with `.resolves` / `.rejects.toThrow(...)`, never `result.ok`.
    - `test/unit/work-items.router.test.ts`: router calls the service with parsed input.
    - `test/unit/health.router.test.ts`: the reference's second block in the same section, with its own imports, so it needs its own file. `/`, `/live`, `/startup` never call `checkDb`; `/ready` returns 200 or 503.
    - Never use `as any`.

23. **Write integration tests** in `test/integration/work-items.routes.test.ts` from `reference/service-tests.md`.
    - Use `loadApp({ service: stub })` and `app.inject()`, with no TCP port and no database. Call `app.close()` in `afterAll`.
    - `POST /api/v1/workitems`:
      - 201 for a valid title
      - 400 envelope with `validation_errors` for invalid bodies
      - 400 for malformed JSON
    - `GET /api/v1/workitems/:id`: 200 when found, 404 for an unknown ID.
    - `DELETE /api/v1/workitems/:id`: 204 when deleted, 404 when missing.
    - `enforceRouteSchemas`:
      - fails `ready()` for routes without `schema.response`, including routes in prefixed callback plugins
      - passes routes that declare one
      - exempts only the health probes

24. **Verify.** First run `npm run format` once: several reference templates use aligned comments that the project's own Prettier config rewrites, so a verbatim copy fails `format:check`. Then run `npm run typecheck` (zero errors), `npm run lint` (zero warnings), `npm run format:check`, and `npm test` (all green). Fix any issues before reporting done.

25. **Print a summary.**
    - List all created files, each with a one-line description.
    - Print `npm run dev` to start (port 3000).
    - List the endpoints:
      - `GET/POST /api/v1/workitems`
      - `GET/DELETE /api/v1/workitems/:id`
      - `GET /`, `/live`, `/ready`, `/startup`
    - Note next steps:
      - copy `.env.example` to `.env`, then run `npm run db:migrate` before first use
      - add JWT auth via `@fastify/jwt` as a scoped `preHandler`, never per-handler
      - add rate limiting via `@fastify/rate-limit`
      - serve OpenAPI docs via `@fastify/swagger`
