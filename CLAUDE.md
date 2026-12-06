# {{PROJECT_NAME}} — lenne.Tech Fullstack Monorepo

> **📖 Ecosystem Documentation**
> - **[LT-ECOSYSTEM-GUIDE](https://github.com/lenneTech/cli/blob/main/docs/LT-ECOSYSTEM-GUIDE.md)** — Full reference for `lt` CLI + `lt-dev` Claude-Code plugin (architecture, commands, agents, skills, vendor-mode workflows)
> - **[VENDOR-MODE-WORKFLOW](https://github.com/lenneTech/cli/blob/main/docs/VENDOR-MODE-WORKFLOW.md)** — Step-by-step: npm → vendor conversion, vendor updates, vendor → npm rollback
> - **[CLI Command Reference](https://github.com/lenneTech/cli/blob/main/docs/commands.md)** — All `lt` commands with options
>
<!-- lt:frontend nuxt -->
> **🔧 Framework Mode** — Each sub-project runs in `npm` or `vendor` mode. If `projects/api/src/core/VENDOR.md` (backend) or `projects/app/app/core/VENDOR.md` (frontend) exists, that half is **vendored**: read framework code from the `core/` tree, update it with `/lt-dev:backend:update-nest-server-core` / `/lt-dev:frontend:update-nuxt-extensions-core` (both also raise npm packages to at least the upstream baseline via `/lt-dev:maintenance:maintain`), and send generally-useful core fixes upstream with the matching `contribute-*-core` command. Run `lt fullstack update` to print the right flow for this workspace.
<!-- /lt:frontend -->
<!-- lt:frontend angular -->
> **🔧 Framework Mode** — Each sub-project runs in `npm` or `vendor` mode. If `projects/api/src/core/VENDOR.md` (backend) or `projects/app/src/core/VENDOR.md` (frontend) exists, that half is **vendored**: read framework code from the `core/` tree, update it with `/lt-dev:backend:update-nest-server-core` / `/lt-dev:frontend:update-ng-base-core` (agent `ng-base-core-updater`; both also raise npm packages to at least the upstream baseline via `/lt-dev:maintenance:maintain`), and send generally-useful core fixes upstream with `/lt-dev:backend:contribute-nest-server-core` / `/lt-dev:frontend:contribute-ng-base-core` (agent `ng-base-core-contributor`). Run `lt fullstack update` to print the right flow for this workspace.
<!-- /lt:frontend -->

## Project Structure

```
{{PROJECT_DIR}}/
├── projects/
│   ├── api/    ← NestJS backend (depends on @lenne.tech/nest-server)
<!-- lt:frontend nuxt -->
│   └── app/    ← {{FRONTEND_FRAMEWORK}} frontend (depends on @lenne.tech/nuxt-extensions)
<!-- /lt:frontend -->
<!-- lt:frontend angular -->
│   └── app/    ← {{FRONTEND_FRAMEWORK}} frontend (depends on @lenne.tech/ng-base)
<!-- /lt:frontend -->
├── pnpm-workspace.yaml
└── package.json (workspaces: ["projects/*"])
```

This is a pnpm monorepo created via `lt fullstack init`. The two sub-projects are independent applications that share a workspace.

## Sub-Projects

### Backend: `projects/api/`

- **Framework:** NestJS + `@lenne.tech/nest-server`
- **Framework Mode:** `{{FRAMEWORK_MODE}}` (`npm` = classic npm dependency, `vendor` = framework core copied into `src/core/`)
- **Database:** MongoDB (Mongoose ODM)
- **API Mode:** {{API_MODE}}
- **Auth:** Better Auth (2FA, Passkeys, SSR sessions)
- **URL:** `https://api.{{PROJECT_NAME}}.localhost` (set automatically by `lt dev up`); falls back to `http://localhost:3000` for classic `pnpm start`

```bash
cd projects/api && pnpm start       # Start backend (default port)
cd projects/api && pnpm run test:e2e  # Run API tests
```

### Frontend: `projects/app/`

<!-- lt:frontend nuxt -->
- **Framework:** {{FRONTEND_FRAMEWORK}} + `@lenne.tech/nuxt-extensions`
- **UI:** NuxtUI 4 + TailwindCSS 4
- **API Client:** Generated types (`types.gen.ts`, `sdk.gen.ts`)
- **Auth:** `useLtAuth()` composable (`useLtAuthClient()` for the raw Better Auth client)
<!-- /lt:frontend -->
<!-- lt:frontend angular -->
- **Framework:** {{FRONTEND_FRAMEWORK}} + `@lenne.tech/ng-base` (SSR via `@angular/ssr`, standalone, zoneless)
- **UI:** `@lenne.tech/ng-base/ui` (Spartan UI) + TailwindCSS 4
- **API Client:** Generated from the API's OpenAPI document (`pnpm run generate-types`)
- **Auth:** `LtAuthService` and the route guards from `@lenne.tech/ng-base/auth`
<!-- /lt:frontend -->
- **URL:** `https://{{PROJECT_NAME}}.localhost` (set automatically by `lt dev up`); falls back to `http://localhost:3001` for classic `pnpm dev`

```bash
cd projects/app && pnpm dev           # Start frontend (default port)
cd projects/app && pnpm run generate-types  # Generate API types (API must be running)
cd projects/app && pnpm run test:e2e  # Run Playwright E2E tests
```

## Development

```bash
pnpm install          # Install all dependencies
pnpm run check        # Run checks across all sub-projects
pnpm run check:fix    # Auto-fix across all sub-projects
```

## Build Identity / Drift Detection

App and API are deployed together but versioned independently, so a partial /
stale rollout (one container older than the other) is otherwise hard to spot.
The build commit SHA makes it visible at a glance:

- **API** (`@lenne.tech/nest-server` meta module) reports it via `GET /meta`
  (`commit` field) and the `/health-check` build indicator.
<!-- lt:frontend nuxt -->
- **App** freezes it into the Nuxt bundle (`runtimeConfig.public.appCommit`) and
  shows + compares both under **`/app/admin/system`** — a warning appears when
  the App and API commits differ.
<!-- /lt:frontend -->
<!-- lt:frontend angular -->
- **App** reads it on the SSR server at runtime (build identity from
  `@lenne.tech/ng-base/server`) and shows + compares both under
  **`/app/admin/system`** — a warning appears when the App and API commits differ.
<!-- /lt:frontend -->

The contract (one variable, end to end):

```
CI commit SHA → IMAGE_TAG (.gitlab-ci.yml)
             → APP_VERSION_COMMIT build arg (docker-compose.yml)
             → ENV in each image (Dockerfile)
<!-- lt:frontend nuxt -->
             → GET /meta + runtimeConfig.public.appCommit
<!-- /lt:frontend -->
<!-- lt:frontend angular -->
             → GET /meta + the App's build identity (SSR server)
<!-- /lt:frontend -->
```

Versions (semver) are per-component and may legitimately differ — only the
**commit** is compared for drift. Local builds without CI report `unknown`, which
never triggers the warning. When deploying with a different tool than the bundled
`docker-compose.yml`, just ensure `APP_VERSION_COMMIT` is passed as a build arg
to both images (= the CI commit SHA).

**Build number — the version people read.** Next to the commit, both images get
`APP_VERSION_BUILD` = the project's CI pipeline counter (`BUILD_NUMBER`, from
`CI_PIPELINE_IID` / `github.run_number`; the cluster deploy pipeline passes it too). The
version shown is then `<Major>.<Minor>.<Build>`: Major.Minor of the API from
`projects/api/src/meta.json` (what `GET /meta` and `/health-check` read, not
`projects/api/package.json`), of the App from `projects/app/package.json`, raised
by hand in the MR that brings users something noticeably new (Minor) or breaks what they
knew (Major); bug fixes raise nothing, the build number grows anyway. Nothing is written
back into the repository: no release commit, no tag, no token. A promotion carries the
image and with it the version. Local builds have no build number and show the version
from those two files.

## Local Development (Parallel Projects)

To run this project alongside other lt-projects on the same machine without colliding on `localhost:3000`/`localhost:3001` and without cross-wiring auth cookies:

```bash
pnpm run dev               # Shorthand for `lt dev up`
pnpm run dev:status        # Shows what is running for THIS project
pnpm run dev:down          # Stops the detached processes + removes Caddy block
pnpm run dev:doctor        # Diagnose Caddy / CA / DNS / port issues

# First run in a fresh project — just this, then `lt dev up`:
lt dev init                # Patches legacy hardcoded ports to env-aware variants
                           # Registers project in ~/.lenneTech/projects.json
                           # Injects the URL block into CLAUDE.md files
                           # Auto-runs `lt dev install` first if the machine
                           # isn't set up yet (idempotent, one hop, no recursion)

# (install can also be run explicitly; inside a project it auto-runs init after)
lt dev install             # Verify Caddy + create Caddyfile stub + reminder for `caddy trust`

lt dev status --all        # Lists every registered project + running state
```

`lt dev up` exports the env vars both starters respect:

- API: `PORT`, `BASE_URL`, `APP_URL`, `NSC__MONGOOSE__URI`, `NSC__BASE_URL`, `NSC__APP_URL`, `DATABASE_URL`
<!-- lt:frontend nuxt -->
- App: `PORT`, `NUXT_API_URL`, `NUXT_PUBLIC_API_URL`, `NUXT_PUBLIC_SITE_URL`, `NUXT_PUBLIC_STORAGE_PREFIX`, `NUXT_PUBLIC_API_PROXY=false`
<!-- /lt:frontend -->
<!-- lt:frontend angular -->
- App: `PORT`, `NG_API_URL`, `NG_PUBLIC_API_URL`, `NG_PUBLIC_SITE_URL`, `NG_PUBLIC_STORAGE_PREFIX`, `NG_PUBLIC_API_PROXY=false` (read by the SSR server at request time, never baked into the bundle)
<!-- /lt:frontend -->

Without `lt dev up`, both starters fall back to the classic localhost ports (3000/3001) with the dev-server proxy enabled for same-origin cookies. On a single-project machine that is fine; on a multi-project machine `lt dev up` is mandatory — it prevents the "wrong API answers wrong frontend" class of bugs by serving every project under stable HTTPS URLs (`https://{{PROJECT_NAME}}.localhost`, `https://api.{{PROJECT_NAME}}.localhost`) with a per-slug cookie domain, storage-prefix and database name.

### E2E tests (Playwright)

The App E2E suite is environment-agnostic and runs unchanged in three setups:

- **Classic ports** — API `:3000` + App `:3001` started manually.
- **`lt dev up`** — HTTPS behind Caddy; the `.lt-dev/.env` bridge (auto-loaded by `playwright.config.ts`) feeds the project URLs. Run via `lt dev test`.
- **CI** — GitLab (`.gitlab-ci.yml`) and GitHub Actions (`.github/workflows/test.yml`) both: build once (`build` job → `projects/api/dist` + `projects/app/.output` as an artifact), then run **two shards** that boot the **compiled** API (`start:e2e:dist`, migrations first) on `:3000`, set `PLAYWRIGHT=true` and `E2E_BUILT_SERVER=true`, and let Playwright serve the **built** app server (`projects/app/.output/server/index.mjs`) on `:3001`. The shard reports are merged into one HTML report by a follow-up job.

  Two shards, not more: Playwright splits per test, but a `test.describe.serial` block is atomic — `auth-lifecycle.spec.ts` is one 9-step serial chain and therefore the floor on any split. **Any new stateful spec must use `describe.serial`**, otherwise its steps scatter across shards and the dependent ones skip themselves and report green.

  `scripts/check-ci-consistency.mjs` (part of `pnpm run check`) guards the wiring that would otherwise fail silently green — sharding without `--shard`, a non-blocking audit job, a missing build-artifact dependency, `start:e2e:dist` without `migrate:up`, and a `mongo` service without `FF_NETWORK_PER_BUILD: "true"`. The last one is the odd member of the set: it does not fail green, it fails *loudly with the wrong culprit* — without a per-build network the service stays on the shared default bridge, an unauthenticated `mongo:7` is reachable by every container on that host, and when alias resolution goes the job dies on `getaddrinfo ENOTFOUND mongo` behind MongoDB's 30 s server-selection timeout while the log blames the tests. GitLab-only: GitHub gives every job its own ephemeral runner and service containers. Both `app:test` jobs additionally wrap Playwright in `scripts/mongo-watchdog.sh`, which polls the service during the run and aborts with a named infrastructure error instead of burning the shard's budget (covered by `scripts/mongo-watchdog.test.mjs`).

  It also guards the **E2E data-reset permission**, which is the one rule whose two halves live in different repos. `assertSafeToDelete` (`projects/app/tests/e2e/helpers/auth-backend.ts`) refuses to reset test data unless the database is on loopback or `E2E_ALLOW_REMOTE_DB=true` — a guard against a stray run emptying a real database. But the `FF_NETWORK_PER_BUILD` rule above *requires* addressing the mongo service by its alias, and an alias is not loopback. Following one rule is therefore what breaks the other, and neither repo can see both: the URI is set in the CI file, the guard runs in the app's test helpers. So **both** `app:test` jobs set `E2E_ALLOW_REMOTE_DB` (job-scoped — at pipeline level it would hand a wipe permission to jobs that reset nothing), and the checker asserts two things: that a job running the E2E suite against a non-loopback database has the flag, and that a job carrying the flag points at a service container it actually declares. Only jobs that run Playwright are subjects — `api:test` also has a mongo service and a non-loopback URI, and demanding a delete permission there would be talking someone into granting one they never need.

  It further asserts that **every script a pipeline calls is one the target package actually defines** — `start:e2e:dist` was once referenced by both pipelines while no package defined it, and the ordering rule above happily confirmed that a nonexistent script ran after `migrate:up`. The target is resolved from a `cd`, from `-C`/`--dir`, or from `pnpm --filter=<package-name>` looked up through the `packages:` globs in `pnpm-workspace.yaml`. The reverse direction is the one that has actually cost something here: a `--filter` naming a package the workspace does **not** define is a failure, not a shrug, because pnpm answers it by matching nothing and **exiting 0** — that is how `pnpm --filter app` let `nuxt build` silently never run and shipped an image built from a stale `.output` (the postmortem sits in `.gitlab-ci.yml`'s `turboops-build` header). `pnpm -r` and the set-valued filter forms (`api...`, `[origin/main]`, `!api`, a path) genuinely have no single target and are recorded as **skipped**, never passed quietly — in this template that is their normal state, since `projects/` stays empty until `lt fullstack init` fills it.

  Workspace discovery for all of this lives in one place, `scripts/lib/workspace-packages.mjs`, shared by `check.mjs`, `check-workspace-consistency.mjs` and `check-ci-consistency.mjs`. It used to be copied into all three and the copies had drifted apart; each then resolved nothing under a slightly different but perfectly valid `pnpm-workspace.yaml` and reported that every rule held. It also counts **symlinked** members, which `lt fullstack init --api-link` / `--frontend-link` create and which a plain `Dirent.isDirectory()` filter reports as absent — that alone had made every link-mode workspace look empty to all three guards at once.

  The checker's copy of the loopback pattern is a verbatim mirror of `LOOPBACK_URI` in the app's test helpers, because at the moment it runs in this template `projects/` is empty and there is nothing to import. `scripts/check-ci-consistency.test.mjs` carries a drift detector that reads the sibling starter checkouts (`nuxt-base-starter` and `ng-base-starter`, which keep the helper at the same relative path) and compares each with the mirror; a checkout that is absent reports as *skipped* (never green), and `LT_DRIFT_STRICT=1` turns absence into a hard failure for release runs.

<!-- lt:frontend nuxt -->
Test code reads `NUXT_PUBLIC_API_URL` / `NUXT_PUBLIC_SITE_URL` / `API_URL` with `localhost:3000` / `:3001` fallbacks — **never hardcode ports in specs**. Auth cookies injected into the browser must preserve the `Secure` flag (HTTPS under `lt dev`) and derive their domain from the app host.
<!-- /lt:frontend -->
<!-- lt:frontend angular -->
Test code reads `NG_PUBLIC_API_URL` / `NG_PUBLIC_SITE_URL` / `API_URL` with `localhost:3000` / `:3001` fallbacks — **never hardcode ports in specs**. Auth cookies injected into the browser must preserve the `Secure` flag (HTTPS under `lt dev`) and derive their domain from the app host.
<!-- /lt:frontend -->

<!-- lt:frontend nuxt -->
### Known macOS caveats (`lt dev up`)

Two open issues observed on macOS — **not fixable via template config**, tracked
for an upstream `lt dev` / Nuxt solution:

- **Long `$TMPDIR` → SSR 500.** Nuxt 4.4.7's vite-node socket path exceeds the
  macOS 104-character `sun_path` limit because the default `$TMPDIR`
  (`/var/folders/…/T/`) is long, so the App answers SSR 500 under `lt dev up`.
  Workaround: run with a short `TMPDIR=/tmp`. The proper fix belongs in `lt dev`
  (spawn the App process with a short `TMPDIR` on macOS) — a CLI concern, not a
  template change.
- **HMR WebSocket port collision — largely resolved since Nuxt 4.4.8.** The
  Vite HMR WS default port `24678` used to collide when several `lt dev up`
  projects ran in parallel (Nuxt 4.4.7 also ignored `vite.server.hmr.port`).
  Nuxt 4.4.8's vite-builder now picks a FREE port from the range
  `24678–24698` via `getPort` and honors an explicitly configured
  `vite.server.hmr.port` (`||=`), so up to ~21 parallel instances coexist
  without config. Residual risk: two apps BOOTING at the same instant can race
  `getPort` onto the same port (rare; restart one app). For fully deterministic
  ports, set `vite.server.hmr.port` per instance — it is respected again.
<!-- /lt:frontend -->

## Framework Source Code

Both frameworks ship their source code and documentation. **ALWAYS read
actual source code** before guessing framework behavior.

### Backend Framework: @lenne.tech/nest-server

The backend can consume the framework in one of two modes — the
`Framework Mode` shown above tells you which this project uses:

- **npm mode** — framework source is in
  `projects/api/node_modules/@lenne.tech/nest-server/`, imports use
  bare specifiers (`from '@lenne.tech/nest-server'`). Updated via
  `/lt-dev:backend:update-nest-server`.

- **vendor mode** — framework source is copied directly into
  `projects/api/src/core/**` as first-class project code. No
  `@lenne.tech/nest-server` npm dependency. Imports use relative
  paths: `from '../../../core'` in CommonJS,
  `from '../../../core/index.js'` once `projects/api/package.json`
  has `"type": "module"` (ESM needs the explicit file). Baseline +
  patch log live in
  `projects/api/src/core/VENDOR.md`. Updated via
  `/lt-dev:backend:update-nest-server-core`. Detect via:
  `test -f projects/api/src/core/VENDOR.md`.

  **Vendor Modification Policy:** The vendored core exists so Claude
  Code can read framework internals — it is **not a fork**. Only edit
  `src/core/` for changes that are **generally useful to all
  nest-server consumers** (bugfixes, security fixes, broad
  enhancements). Anything project-specific goes into project code via
  inheritance, extension, or `ICoreModuleOverrides`. Generally-useful
  changes MUST be submitted as a PR to
  `github.com/lenneTech/nest-server` — use
  `/lt-dev:backend:contribute-nest-server-core` to prepare it. The
  <!-- lt:frontend nuxt -->
  same policy applies to `projects/app/app/core/` vs.
  `github.com/lenneTech/nuxt-extensions`
  (`/lt-dev:frontend:contribute-nuxt-extensions-core`).
  <!-- /lt:frontend -->
  <!-- lt:frontend angular -->
  same policy applies to `projects/app/src/core/` vs.
  `github.com/lenneTech/ng-base`
  (`/lt-dev:frontend:contribute-ng-base-core`, agent `ng-base-core-contributor`).
  <!-- /lt:frontend -->

Key files — **path prefix depends on mode**:

- **npm mode:** `projects/api/node_modules/@lenne.tech/nest-server/<path>`
- **vendor mode:** `projects/api/<path>` where `src/core/` replaces
  `src/core/` in the table below (no node_modules prefix)

| File                                                     | Purpose                                              |
|----------------------------------------------------------|------------------------------------------------------|
| `CLAUDE.md` (npm) / `src/core/VENDOR.md` (vendor)        | Framework rules / vendor baseline + patch log        |
| `FRAMEWORK-API.md` (npm only)                            | Compact API reference                                |
| `src/core.module.ts`                                     | CoreModule.forRoot() — module registration           |
| `src/core/common/interfaces/server-options.interface.ts` | ALL config interfaces                                |
| `src/core/common/services/crud.service.ts`               | CrudService base class                               |
| `docs/REQUEST-LIFECYCLE.md` (npm only)                   | Complete request lifecycle                           |

<!-- lt:frontend nuxt -->
### Frontend Framework: @lenne.tech/nuxt-extensions

Key files in `projects/app/node_modules/@lenne.tech/nuxt-extensions/`:

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Composables, components, configuration |
| `dist/runtime/composables/` | Available composables (useLtAuth, useLtTusUpload, etc.) — list this directory rather than grepping the docs for a name |
| `dist/runtime/components/` | Available components |

## Auth Middleware Pattern

When implementing auth middleware in `projects/app/app/middleware/`, follow the read-only pattern from `@lenne.tech/nuxt-extensions`. Never mutate `lt-auth-state` directly — use `useLtAuth()` composable methods.
<!-- /lt:frontend -->
<!-- lt:frontend angular -->
### Frontend Framework: @lenne.tech/ng-base

Entry points: `@lenne.tech/ng-base` plus `/auth`, `/ui`, `/files`, `/share`,
`/ai`, `/sync`, `/server`, `/testing` and `/utils`, each enabled by its own
`provideLt…()` function. Imports always use these specifiers, in both modes.

- **npm mode** — framework source is in
  `projects/app/node_modules/@lenne.tech/ng-base/`.
- **vendor mode** — framework source is copied into `projects/app/src/core/`
  (primary entry `index.ts`, one subfolder per entry point), and tsconfig
  `paths` map `@lenne.tech/ng-base` and `@lenne.tech/ng-base/*` onto it.
  Baseline + patch log live in `projects/app/src/core/VENDOR.md`. Detect via:
  `test -f projects/app/src/core/VENDOR.md`.

## Auth Guard Pattern

Protect route groups with the functional guards from `@lenne.tech/ng-base/auth`
(`ltAuthGuard`, `ltGuestGuard`, `ltRoleGuard`, `ltSystemSetupGuard`). Read auth
state through the `LtAuthService` signals and change it only through its methods —
never write the auth cookies or state directly.
<!-- /lt:frontend -->

## Native MongoDB Driver — Forbidden

`model.collection.*`, `model.db.*`, and `connection.db.collection()` bypass all Mongoose security plugins (Tenant, Audit, RoleGuard, Password).
Use Mongoose Model methods (`insertMany`, `bulkWrite`, `updateMany`, etc.) instead.

**CrudService vs direct Mongoose:** Use CrudService for user-facing APIs (provides authorization + field filtering). Use direct Mongoose (`Model.create()`, `findByIdAndUpdate().lean()`, `findById().lean()`) for system-internal code (processors, crons) where no user context exists. **Never** pass Mongoose SubDocument Arrays through `CrudService.update()` — use `CrudService.pushToArray()` / `pullFromArray()` instead, or `$push`/`$set` via `findByIdAndUpdate()` for combined operations (OOM risk applies in ALL contexts, including controllers). Details: `projects/api/node_modules/@lenne.tech/nest-server/CLAUDE.md`.

Details: `projects/api/node_modules/@lenne.tech/nest-server/CLAUDE.md` → "Native MongoDB Driver" and "CrudService process()".

## Mongoose Index Placement

**Rule:** Single-field indexes live on the property. `Schema.index()` is reserved for compound (multi-field) indexes only.

1. **Single-field indexes** → declare directly on the property via `@Prop({ index: true })` or `@UnifiedField({ mongoose: { index: true } })`. Keeps all property info in one place.

2. **Framework-managed indexes** → do NOT set manually. `tenantId` is automatically indexed by the `mongooseTenantPlugin` in `@lenne.tech/nest-server`. Adding `index: true` on `tenantId` triggers Mongoose `"Duplicate schema index"` warnings.

3. **Compound (multi-field) indexes** → the only valid use of `Schema.index({ field1: 1, field2: 1 })` after `SchemaFactory.createForClass(...)`.

4. **TTL indexes** → inline on the property: `@Prop({ required: true, index: { expireAfterSeconds: 3600 } })`.

5. **`unique: true`** implicitly creates an index — do not re-declare it in `Schema.index()`.

**Why:** Hidden schema-level index calls are easy to miss during review. Keeping them property-local prevents duplicate definitions and Mongoose warnings.

## Rules

1. **Backend tasks** → Use `generating-nest-servers` skill
<!-- lt:frontend nuxt -->
2. **Frontend tasks** → Use `developing-lt-frontend` skill
<!-- /lt:frontend -->
<!-- lt:frontend angular -->
2. **Frontend tasks** → Use `developing-lt-angular-frontend` skill
<!-- /lt:frontend -->
3. **Always read framework source** before guessing — in npm mode from
   `node_modules/@lenne.tech/nest-server/`, in vendor mode directly
   from `projects/api/src/core/**`. Run `lt status` inside
   `projects/api/` to confirm the current mode.
4. **API types must be generated** (`pnpm run generate-types` in `projects/app/`) before frontend work
5. **Backend must be running** under `lt dev up` (URL: `https://api.{{PROJECT_NAME}}.localhost`) — or on `localhost:3000` for classic mode — before frontend development
