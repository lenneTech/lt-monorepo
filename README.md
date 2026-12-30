# lenne.Tech Monorepo

In this readme you find all information about functionality and usage of this project. It is clustered in the following sections:

## 📑 Content Table

- About the project
- Links to running systems
- Prerequisites
- Quick start for contributors
- Environment Variables
- Checks & CI
- Tech-Stack
- How to create a new db-collection
- Deployment

## 🌐 About the project

write here about the project

## 🔗 Links to running systems

The following systems are currently running:

- Dev
- Test
- Production

## ⚙️ Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/en)
- [pnpm](https://pnpm.io/) (package manager)
- [MongoDB](https://www.mongodb.com/docs/manual/)
- [Docker](https://docs.docker.com/) (optional, but recommended for deployment)

## 🚀 Quick start for contributors

> Development system must have node installed + mongo installed and running

The project is created as a monorepo. The repository is divided in two separate sections:

- app
- api

The following steps are necessary to install everything correctly:

```bash
# Clone repository
git clone <repository-url>

# Switch to project-folder
cd <project-folder>

# Install dependencies for app and api
pnpm run init

# Create environment variables (only if missing: `lt fullstack init` already
# created .env with project-specific values, and a copy would overwrite them)
cd projects/app
[ -f .env ] || cp .env.example .env

# Start project (classic ports: API http://localhost:3000, App http://localhost:3001)
cd ../../
pnpm run start
```

Both ways of starting are equivalent for a single project. `pnpm run start` uses the
classic ports above. `pnpm run dev` (`lt dev up`) serves the project under its own
HTTPS URLs instead (`https://<project>.localhost`, `https://api.<project>.localhost`);
use it when several lt projects run on the same machine, where the classic ports
would collide.

## 🛠️ Environment Variables

<!-- lt:frontend nuxt -->
You need to set up the following environment variables in the `.env` file:

Note the `NUXT_` / `NUXT_PUBLIC_` prefixes on the app variables. Nitro maps only
prefixed variables onto `runtimeConfig`, so an unprefixed `SITE_URL` reaches nothing.

| Variable                     | Description                                                        | Default (.env.example)  |
| ---------------------------- | ------------------------------------------------------------------ | ----------------------- |
| `NUXT_PUBLIC_SITE_URL`       | Public origin of the frontend application. **Required in production** — see below. | `http://localhost:3001` |
| `NODE_ENV`                   | Specifies the environment in which the application is running.     | `development`           |
| `NUXT_API_URL`               | Base URL of the backend API, server-side (SSR + dev proxy target). | `http://localhost:3000` |
| `NUXT_PUBLIC_API_URL`        | Base URL of the backend API, client-side.                          | `http://localhost:3000` |
| `NUXT_PUBLIC_APP_ENV`        | Deployment environment label (`local`, `development`, `production`). | `local`                 |
| `NUXT_PUBLIC_WEB_PUSH_KEY`   | The public key used for Web Push notifications.                    | (empty)                 |
| `NUXT_PUBLIC_STORAGE_PREFIX` | Prefix used for local storage keys (namespaces parallel projects). | `fc-dev`                |
| `API_SCHEMA`                 | The path to the GraphQL schema file.                               | `../api/schema.gql`     |
| `GENERATE_TYPES`             | Determines whether or not types should be automatically generated. | `0`                     |

**`NUXT_PUBLIC_SITE_URL` must be set on every deployed stage.** It is the public origin
of the app itself and feeds two consumers: the SEO site config (canonical URLs, OG
tags, sitemap) and — since the 2.18.0 starter — `runtimeConfig.public.siteUrl`, which
builds the absolute redirect URLs that go into password-reset and e-mail-verification
mails.

Left unset in production, the SEO half falls back to the request's `X-Forwarded-Host`
and the auth half falls back to whichever origin the browser is on. That is correct for
a single-origin deployment and wrong behind a proxy or vanity domain, where users then
receive reset links pointing at the internal host — a failure that only surfaces in
their inbox. Use the `NUXT_PUBLIC_` form, not `NUXT_SITE_URL`: both reach the SEO
config, but only the public form also populates the auth redirect origin.
<!-- /lt:frontend -->
<!-- lt:frontend angular -->
You need to set up the following environment variables in `projects/app/.env`
(`lt fullstack init` creates it from `.env.example`; under `lt dev up` the CLI sets
them for you):

Note the `NG_` / `NG_PUBLIC_` prefixes on the app variables. The SSR server reads
every `NG_*` value at request time and hands the public ones to the browser; nothing
is baked into the bundle. The built server (`node .output/server/index.mjs`) does not
read `.env`, and neither does `pnpm run generate-types`: it takes `NG_API_URL` from the
shell or from `lt dev up`.

| Variable                   | Description                                                                                          | Default (.env.example)  |
| -------------------------- | ---------------------------------------------------------------------------------------------------- | ----------------------- |
| `NG_PUBLIC_SITE_URL`       | Public origin of the frontend application. **Required in production** — see below.                   | `http://localhost:3001` |
| `NODE_ENV`                 | Specifies the environment in which the application is running.                                       | `development`           |
| `NG_API_URL`               | Base URL of the backend API, server-side (SSR + dev proxy target).                                   | `http://localhost:3000` |
| `NG_PUBLIC_API_URL`        | Base URL of the backend API, client-side.                                                            | `http://localhost:3000` |
| `NG_PUBLIC_APP_ENV`        | Deployment stage label (`local`, `develop`, `test`, `production`); anything but `production` is noindex. | `local`                 |
| `NG_PUBLIC_STORAGE_PREFIX` | Prefix used for local storage keys (namespaces parallel projects); `lt dev up` sets the project slug. | `my-project-local`      |
| `NG_PUBLIC_COOKIE_PREFIX`  | Must match the backend's `COOKIE_PREFIX` when that is set.                                           | (empty)                 |
| `NG_PUBLIC_API_PROXY`      | `true` routes browser API calls through the dev server (classic ports); `lt dev up` exports `false`. | `true`                  |

**`NG_PUBLIC_SITE_URL` must be set on every deployed stage.** It is the public origin
of the app itself and feeds the canonical and sitemap URLs, the host the SSR engine
accepts besides localhost (Angular answers 400 to any other `Host` header), and the
origin of the absolute redirect URLs in password-reset and e-mail-verification mails.
<!-- /lt:frontend -->

These reach the containers as **runtime** environment (TurboOps stage variables /
Swarm), not as build args — one image serves every stage.

## ✅ Checks & CI

```bash
pnpm run check       # the gate: install, audit, guards, script tests, then each sub-project's own check
pnpm run check:fix   # same, but auto-fixes format + lint
pnpm run clean       # drop the sub-projects' build dirs
```

`pnpm run check` is the single source of truth for "is this runnable". A non-zero
exit means it failed — there is no partial-success state.

**`check:peers`** (`pnpm peers check`, a pnpm 11 builtin) runs right after the
audit. It reads the lockfile and exits non-zero on unmet or missing peer
dependencies, which is a different question from the one `pnpm audit` asks: the
audit asks whether the tree contains a known advisory, this asks whether the tree
is internally consistent with what its packages declare they need. It earns its
place here because `pnpm-workspace.yaml` sets `autoInstallPeers: true` — pnpm
fills a missing peer silently, and an unsatisfiable constraint would otherwise
surface only at runtime, possibly resolved differently on the next install. When
it reds, declare the peer as a direct dependency of the package that needs it, or
pin it via `overrides:` in `pnpm-workspace.yaml`. Do not drop the step. It is
distinct from `check:workspace`, which asserts that api and app agree on the
*same* versions of the wire-critical packages; this one asserts every declared
peer is satisfied at all.

<!-- lt:frontend nuxt -->
**Why there is a `.nuxt-check/` directory.** Nuxt writes its generated types,
including `tsconfig.json`, into its build dir. With one shared `.nuxt/`, a check
running next to a parked `nuxt dev` rewrote that file underneath the dev server,
which then type-checked without the `~`/`#` aliases and failed on code that was
perfectly fine — it looks exactly like a real type error. So the check chain pins
`NUXT_BUILD_DIR=.nuxt-check` on everything it runs. The directory is disposable
(gitignored, excluded from the Docker context, removed by `pnpm run clean`).
`init` / `reinit` deliberately stay **unpinned** — they are what keeps the IDE's
`.nuxt/` supplied. On a fresh clone where you only ever ran `check`, run
`pnpm run init` (or start the dev server) once to populate it.
<!-- /lt:frontend -->

**Accepting a security advisory.** The CI `audit` job is **blocking** in both
pipelines: a red audit means an advisory nobody has assessed yet. There is no
blanket escape hatch — `allow_failure` / `continue-on-error` would suppress every
future advisory too, which is the opposite of what an audit gate is for.

Fix it first: raise the vulnerable transitive dependency via `overrides:` in
`pnpm-workspace.yaml`. Only when that provably cannot work, add one entry to
`auditConfig.ignoreGhsas` in the same file, with all four of:

1. the advisory ID,
2. why it is there — either the dependency cannot be fixed, **or** the code *is*
   fixed and the advisory is a false positive (an upstream range that was never
   narrowed). Those are different claims; do not blur them.
3. why the residual risk is acceptable,
4. the date you verified it.

> Since lt CLI 1.42.0 (2026-07-31) `auditConfig` **is** hoisted into projects
> generated by `lt fullstack init`, so a suppression written here applies to every
> package in the generated workspace — not just the one that justified it. That
> makes a *stale* entry worse than no entry, because it silently covers advisories
> nobody assessed. Delete an entry as soon as its advisory is fixed or its upstream
> range narrowed, and re-verify by stripping the block and re-running `pnpm audit`.

**CI pipelines.** GitLab (`.gitlab-ci.yml`) and GitHub Actions
(`.github/workflows/test.yml`) are meant to stay equivalent — `deploy.yml` gates
its deploy on the GitHub one. Both build once and run the E2E suite in two shards
against the built server. `scripts/check-ci-consistency.mjs` (part of `check`)
asserts the wiring that would otherwise fail *silently green*: sharding without
`--shard`, a `$CI_NODE_INDEX`-gated step in a non-parallel job, a non-blocking
audit job, a missing build-artifact dependency, or `start:e2e:dist` without
`migrate:up` before it. It asserts one further rule that fails *loudly but names
the wrong culprit*: every GitLab job declaring a `mongo` service must set
`FF_NETWORK_PER_BUILD: "true"`. Without it the runner leaves the service on the
shared default bridge in the deprecated `--link` mode — an unauthenticated
`mongo:7` is then reachable from every container on that host, and a lost alias
surfaces as `getaddrinfo ENOTFOUND mongo` behind MongoDB's 30 s server-selection
timeout, once per call. The rule is GitLab-only by design: GitHub gives every job
its own ephemeral runner and its own service containers.

It also asserts that every script the pipelines call is one the target package
really defines. The target is resolved from a `cd`, from `-C`/`--dir`, or from
`pnpm --filter=<package-name>` via the `packages:` globs in
`pnpm-workspace.yaml`. A `--filter` that names a package the workspace does not
define is reported as a failure: pnpm matches nothing and **exits 0**, so the
step silently does not run — that is how a stale image once shipped. `pnpm -r`
and the set-valued filter forms (`api...`, `[origin/main]`, `!api`) have no
single target and are listed as *skipped* rather than passed, which in this
template is their normal state until `lt fullstack init` fills `projects/`.

A further rule spans two repositories, which is why nothing caught it for a
while. The E2E helpers refuse to reset test data against a database that is not
on loopback unless `E2E_ALLOW_REMOTE_DB=true` — a guard against a stray run
emptying a real one. The `FF_NETWORK_PER_BUILD` rule above, however, *requires*
addressing the mongo service by its alias, and an alias is not loopback: obeying
one rule is what trips the other. The URI lives in the CI file, the guard lives
in the app's test helpers, and neither side can see the whole picture. Both
`app:test` jobs therefore set the flag, job-scoped, and the checker asserts both
directions — a Playwright job on a non-loopback database must carry the flag, and
a job carrying it must point at a service container it declares. Unlike the
`mongo` rule this one applies to **both** pipelines: the GitHub job runs inside a
`container:`, where a service is reachable only by alias, so it has the identical
problem rather than the absence of it.

For the residual case — a service that dies *during* a run — both `app:test` jobs
wrap Playwright in `scripts/mongo-watchdog.sh`. It polls the service alongside the
run and aborts with an explicit infrastructure diagnosis instead of letting every
remaining test wait out its timeout. Its contract (a failing run keeps its own
exit code; a vanished service aborts fast) is pinned by
`scripts/mongo-watchdog.test.mjs`.

## 🧰 Tech-Stack

This project build with modern frameworks to get a sustainable and fast experience. Following technologies, frameworks and libraries are used:

- Frontend:
<!-- lt:frontend nuxt -->
  - [Vue.js](https://vuejs.org/guide/introduction.html)
  - [NUXT](https://nuxt.com/docs/getting-started/introduction)
  - [TailwindCSS](https://tailwindcss.com/docs/installation)
<!-- /lt:frontend -->
<!-- lt:frontend angular -->
  - [Angular](https://angular.dev/overview)
  - [@lenne.tech/ng-base](https://github.com/lenneTech/ng-base) with [Spartan UI](https://www.spartan.ng)
  - [TailwindCSS](https://tailwindcss.com/docs/installation)
<!-- /lt:frontend -->

- Backend:
  - [Nest.js](https://docs.nestjs.com/)

- Database:
  - [MongoDB](https://www.mongodb.com/docs/manual/)

- Other:
  - [Docker](https://docs.docker.com/)

## 📂 How to create a new db-collection

> The instructions are based on the usage of [lt cli](https://www.npmjs.com/package/@lenne.tech/cli)

If you want to create a new feature with new values inside the database (for example a whole new collection), you need to follow a few steps:

1. Switch to the api folder:

```bash
cd projects/api
```

2. Create a new server module via lt cli:

```bash
# Type lt and switch to server and then module
lt

# Or type the following to get there in one step
lt server module
```

3. Follow the instructions to create the new module.

4. When you submit your creation, there will be a new folder inside your api with a few files, which are necessary for all operations, you want to do with that new collection.

5. To be able to see and use those changes inside your app, you have to generate those types. Therefore we first switch to our app:

```bash
cd projects/app
```

6. Now just type the following command:

```bash
pnpm run generate-types
```

7. The updated types are generated and are ready to be used inside your app.

## 🚢 Deployment

To deploy the project and use new features, you need to follow these steps:

1. Push or merge changes in the dev-branch
   > The changes automatically get deployed on the dev system
2. Push or merge changes in the test-branch
   > The changes automatically get deployed on the test system
3. Push or merge changes in the main-branch
   > The changes automatically get deployed on the production system

Deployments run on TurboOps; `lt deployment create` prints the setup. As long as neither `TURBOOPS_PROJECT` nor `TURBOOPS_TOKEN` is set as a CI/CD variable, the pipelines skip the TurboOps build and deploy jobs, so a project that does not deploy to TurboOps (yet) keeps green pipelines. GitLab passes protected variables only to protected branches: if you protect the two variables, protect `dev` as well, or its deploy jobs do not appear.

MongoDB runs with a login only: set `MONGO_INITDB_ROOT_USERNAME` and `MONGO_INITDB_ROOT_PASSWORD` on the `mongo` service of each stage, and the same user and password in the API's `NSC__MONGOOSE__URI` (`mongodb://<user>:<password>@<stack>_mongo:27017/<db>?authSource=admin`). Without them the deploy stops before anything reaches the server. Set every variable on the service that reads it rather than on the stage, because TurboOps hands stage variables to every service. A stage whose database already holds data needs the user created there first: see `migration-guides/3.21.0.md`.

New deployments keep the old database. Make sure that your system might not work properly with the new features and an old db-instance

### Build identity / drift detection

App and API are deployed together but versioned independently. To tell at a glance which build is live — and whether the two containers match after a rollout — every deployment bakes the git commit SHA into both images via the `APP_VERSION_COMMIT` build arg (fed from the CI commit SHA, see `docker-compose.yml` + `.gitlab-ci.yml`):

- The **API** reports it at `GET /meta` and in the `/health-check` build indicator.
- The **App** shows + compares both builds under **`/app/admin/system`** and warns when the App and API commits differ (a sign of a partial / stale rollout).

Version numbers are per-component and may legitimately differ; only the commit is compared. Local builds without CI report `unknown` and never trigger the warning.

Both images also get the build number (`APP_VERSION_BUILD`, the CI pipeline counter). `GET /meta`, `/health-check` and `/app/admin/system` then show the version as `<Major>.<Minor>.<Build>`: Major.Minor raised by hand, for the API in `projects/api/src/meta.json` (not its `package.json`), for the App in `projects/app/package.json`, and the build number in the patch position. It needs no release commit, tag or token, and a promotion carries it along with the image.
