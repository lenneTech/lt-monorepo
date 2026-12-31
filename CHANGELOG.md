# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [3.21.2](https://github.com/lenneTech/lt-monorepo/compare/v3.21.1...v3.21.2) (2026-12-31)

### CI/CD

* **deploy:** install the TurboOps CLI at a fixed version ([a6f9958](https://github.com/lenneTech/lt-monorepo/commit/a6f9958352e20af0a337590e0ccc38ace28ccac6))

## [3.21.1](https://github.com/lenneTech/lt-monorepo/compare/v3.21.0...v3.21.1) (2026-12-30)

### Bug Fixes

* **compose:** make a restarted MongoDB reachable within seconds ([1713a62](https://github.com/lenneTech/lt-monorepo/commit/1713a62fa71026d6de81ded3be99352018611354))

## [3.21.0](https://github.com/lenneTech/lt-monorepo/compare/v3.20.2...v3.21.0) (2026-12-30)

### Features

* **compose:** require a login for the MongoDB service ([0874bdb](https://github.com/lenneTech/lt-monorepo/commit/0874bdb676b225011ba932a044c74eb10314db53))

### Build System

* **pnpm:** set the release-age hold-back explicitly ([67f02f5](https://github.com/lenneTech/lt-monorepo/commit/67f02f50db3e7ab390c0699894249cb9e63dd1cf))

## [3.20.2](https://github.com/lenneTech/lt-monorepo/compare/v3.20.1...v3.20.2) (2026-12-29)

### CI/CD

* **github:** pin actions to commits and log in to the registry with the docker CLI ([63afcc7](https://github.com/lenneTech/lt-monorepo/commit/63afcc7074f0a1e300a5f3152c83aff277b8fd09))

### Chores

* **deps:** raise oxlint to 1.100.0 and oxfmt to 0.85.0 ([3eb1b75](https://github.com/lenneTech/lt-monorepo/commit/3eb1b753eba3e2f583371999742c6edd96a1fc67))

## [3.20.1](https://github.com/lenneTech/lt-monorepo/compare/v3.20.0...v3.20.1) (2026-12-28)

### Bug Fixes

* **ci:** run the GitLab lint job on node:24-bookworm ([efa252b](https://github.com/lenneTech/lt-monorepo/commit/efa252ba754e679380c952aa8ea420a8f38923eb))

### Documentation

* **scripts:** reword comments and test titles ([46bb46f](https://github.com/lenneTech/lt-monorepo/commit/46bb46fa1b49e95412d9701a177b02190e89794d))

## [3.20.0](https://github.com/lenneTech/lt-monorepo/compare/v3.19.1...v3.20.0) (2026-12-27)

### Features

* **mongo:** run MongoDB without server-side JavaScript ([d279a22](https://github.com/lenneTech/lt-monorepo/commit/d279a22e3931feae7f2641efb2a76a7a9701e99c))

### Chores

* **deps:** raise oxlint to 1.99.0 and oxfmt to 0.84.0 ([fe799ae](https://github.com/lenneTech/lt-monorepo/commit/fe799ae9035641ddbbac3d94c673fdc1aff91097))

## [3.19.1](https://github.com/lenneTech/lt-monorepo/compare/v3.19.0...v3.19.1) (2026-12-13)

### CI/CD

* move the E2E jobs to the Playwright 1.65.2 image ([14682e1](https://github.com/lenneTech/lt-monorepo/commit/14682e1320e94354d6f03e363f12ac7e25be8d9e))
* let setup-node fetch the newest Node 24 on GitHub runners ([20ec3e7](https://github.com/lenneTech/lt-monorepo/commit/20ec3e7534c00fd114ffebe91e9a98d6fb02a3ce))

### Chores

* **deps:** raise oxlint to 1.97.0, oxfmt to 0.82.0 and pnpm to 11.29.1 ([d6ae780](https://github.com/lenneTech/lt-monorepo/commit/d6ae780ab3377ff544eca13c221707a1ebead386))

## [3.19.0](https://github.com/lenneTech/lt-monorepo/compare/v3.18.11...v3.19.0) (2026-12-06)

### Features

* **ci:** bake the CI pipeline counter into both images as APP_VERSION_BUILD ([5c47985](https://github.com/lenneTech/lt-monorepo/commit/5c47985ab17ce7a05e172203a4d1d4b2eec6174d))

### Chores

* **deps:** raise oxlint to 1.96.0 and oxfmt to 0.81.0 ([952b63c](https://github.com/lenneTech/lt-monorepo/commit/952b63c5d782afc80895a55594535ada1475b7d6))

## [3.18.11](https://github.com/lenneTech/lt-monorepo/compare/v3.18.10...v3.18.11) (2026-12-01)

### Bug Fixes

* **deps:** raise cross-spawn to 7.1.2 for GHSA-ghv9-86vm-4v8m ([1e522c3](https://github.com/lenneTech/lt-monorepo/commit/1e522c3911c359d3c5dd3536711e30901a665080))

## [3.18.10](https://github.com/lenneTech/lt-monorepo/compare/v3.18.9...v3.18.10) (2026-11-30)

### Documentation

* **compose:** state that the deploy compose is MongoDB only ([8e801c6](https://github.com/lenneTech/lt-monorepo/commit/8e801c655bca70ab5ebff264943c583786e796ed))

## [3.18.9](https://github.com/lenneTech/lt-monorepo/compare/v3.18.8...v3.18.9) (2026-11-24)

### Bug Fixes

* **ci:** create the TurboOps jobs only when TurboOps is configured ([ff79bde](https://github.com/lenneTech/lt-monorepo/commit/ff79bde15f8d85ff0631e7e7b4b023d383b70a00))

### Chores

* **deps:** raise oxlint to 1.95.0, oxfmt to 0.80.0 and pnpm to 11.29.0 ([4ffd51b](https://github.com/lenneTech/lt-monorepo/commit/4ffd51bdb924ecbe408cdd19a5bccff784e8eecf))

## [3.18.8](https://github.com/lenneTech/lt-monorepo/compare/v3.18.7...v3.18.8) (2026-11-19)

### Bug Fixes

* **check:** keep a withdrawn advisory's suppression until npm stops listing it ([42dac72](https://github.com/lenneTech/lt-monorepo/commit/42dac7252ef7af8f9be2bcda64add51dddad0801))

### CI/CD

* move the E2E jobs to the Playwright 1.65.1 image ([8ee139c](https://github.com/lenneTech/lt-monorepo/commit/8ee139c839f494cc8e32c58ce1541511e9bed029))

### Chores

* **deps:** raise oxlint to 1.94.0, oxfmt to 0.79.0 and pnpm to 11.28.12 ([7cf39d8](https://github.com/lenneTech/lt-monorepo/commit/7cf39d80dba4258b98d774c6cb24b3b4fa1f3f1e))

## [3.18.7](https://github.com/lenneTech/lt-monorepo/compare/v3.18.6...v3.18.7) (2026-11-11)

### Bug Fixes

* **check:** kill the watchdog's survivors and always settle the step ([a17c276](https://github.com/lenneTech/lt-monorepo/commit/a17c2768b2279da60d08a1a8fc45d76bc7307808))

### CI/CD

* give the E2E jobs an internal API address of their own ([a54cdce](https://github.com/lenneTech/lt-monorepo/commit/a54cdce5f40f44224532d431821fd9bbcd278d5b))

## [3.18.6](https://github.com/lenneTech/lt-monorepo/compare/v3.18.5...v3.18.6) (2026-11-10)

### Bug Fixes

* **check:** name the unified-field-types step in the report ([367e6a1](https://github.com/lenneTech/lt-monorepo/commit/367e6a1c7dc159ad500dd0b5576d87551d2f0719))

### Chores

* **deps:** raise oxlint to 1.93.0, oxfmt to 0.78.0 and pnpm to 11.28.11 ([e0e8cb7](https://github.com/lenneTech/lt-monorepo/commit/e0e8cb714be3780e8c2b1c01f2c5e19170d18dd7))

## [3.18.5](https://github.com/lenneTech/lt-monorepo/compare/v3.18.4...v3.18.5) (2026-11-09)

### CI/CD

* move the E2E jobs to the Playwright 1.65.0 image ([d47ea5c](https://github.com/lenneTech/lt-monorepo/commit/d47ea5c939022cf4efbe461db985e168a70b4176))

### Chores

* **deps:** raise oxlint to 1.92.0 and oxfmt to 0.77.0 ([9e91546](https://github.com/lenneTech/lt-monorepo/commit/9e91546d2a9058bd19af68ad58cb2a71809513ed))

## [3.18.4](https://github.com/lenneTech/lt-monorepo/compare/v3.18.3...v3.18.4) (2026-11-07)

### Bug Fixes

* **ci:** keep the dind daemon of turboops-build off the shared bridge ([c2065ad](https://github.com/lenneTech/lt-monorepo/commit/c2065adf6ef1ed29cb88c7d08390de6dcfcb1f00))

### Documentation

* **migration:** add the 3.18.4 guide ([d260382](https://github.com/lenneTech/lt-monorepo/commit/d26038204a392d920a0128a742fc3cb1844aefa2))

## [3.18.3](https://github.com/lenneTech/lt-monorepo/compare/v3.18.2...v3.18.3) (2026-11-07)

### Bug Fixes

* **check:** show the audit command without the build-dir pin ([7edebdb](https://github.com/lenneTech/lt-monorepo/commit/7edebdbde31fc87792d2c0822f1f73a294746cc8))

### Documentation

* **deploy:** describe the app's commit variable for both frontends ([2b03416](https://github.com/lenneTech/lt-monorepo/commit/2b03416c096532ac220502ba14b29afe4cae7b67))

## [3.18.2](https://github.com/lenneTech/lt-monorepo/compare/v3.18.1...v3.18.2) (2026-11-07)

### Documentation

* **readme:** fix the title typo "Monorepro" ([62f8227](https://github.com/lenneTech/lt-monorepo/commit/62f8227e76506f6c5de5750219bcf1671efc85cd))

## [3.18.1](https://github.com/lenneTech/lt-monorepo/compare/v3.18.0...v3.18.1) (2026-11-07)

### Bug Fixes

* **template:** give each frontend its own README sections ([5b1209b](https://github.com/lenneTech/lt-monorepo/commit/5b1209be37c727724d2ced40eb21df4373a33a22))

## [3.18.0](https://github.com/lenneTech/lt-monorepo/compare/v3.17.3...v3.18.0) (2026-11-06)

### Features

* **template:** accept an Angular app in projects/app ([e9b6de3](https://github.com/lenneTech/lt-monorepo/commit/e9b6de37ce183624e8f7f56c4f665766381f34dd))

## [3.17.3](https://github.com/lenneTech/lt-monorepo/compare/v3.17.2...v3.17.3) (2026-11-04)

### Tests

* **check:** take over the wrapper content tests the lt CLI drops ([1796968](https://github.com/lenneTech/lt-monorepo/commit/179696868c598943691d9f7fe5eea91cf5242948))

## [3.17.2](https://github.com/lenneTech/lt-monorepo/compare/v3.17.1...v3.17.2) (2026-11-04)

### CI/CD

* **test:** skip the project jobs in the template, and run the script tests in CI ([#12](https://github.com/lenneTech/lt-monorepo/pull/12)) ([b910fda](https://github.com/lenneTech/lt-monorepo/commit/b910fdaf071c7a779bbc1b8e182c1999553cc9d1))

## [3.17.1](https://github.com/lenneTech/lt-monorepo/compare/v3.17.0...v3.17.1) (2026-11-04)

### Bug Fixes

* **check-overrides:** report overrides whose parent left the tree or whose fixed target nothing resolves to ([0964623](https://github.com/lenneTech/lt-monorepo/commit/0964623dc95892706a3509a51fea2674783775b3))

### Performance

* **check-overrides:** stop copying the rest of the lockfile for every edge ([65386e6](https://github.com/lenneTech/lt-monorepo/commit/65386e65f7a667994b9d2eee3a89036ca9987d31))

### Chores

* **deps:** raise oxlint to 1.91.0 and oxfmt to 0.76.0 ([b57e601](https://github.com/lenneTech/lt-monorepo/commit/b57e601e95d9ed5f77b5af278d8de0303776fb88))

## [3.17.0](https://github.com/lenneTech/lt-monorepo/compare/v3.16.1...v3.17.0) (2026-11-04)

### Features

* **check-overrides:** read multi-consumer declarations, count only affected edges and look up unnamed fixes in the registry ([78dd5e0](https://github.com/lenneTech/lt-monorepo/commit/78dd5e079a6ea3ed15ce802731873a8b08502315))

### Bug Fixes

* **check:** keep the script name of typecheck steps in the report ([0e54728](https://github.com/lenneTech/lt-monorepo/commit/0e547280d8c6d940ce7e9b46b185db8b5884e0ce))

### Documentation

* **migration:** add the 3.17.0 guide ([7db6d3b](https://github.com/lenneTech/lt-monorepo/commit/7db6d3bf9f92503721e5e896f68888d9e665e9e8))

### Build System

* drop commit-and-tag-version and the release scripts ([575e29b](https://github.com/lenneTech/lt-monorepo/commit/575e29b09bf2a0009b87c373c82197c0851879ed))

### Chores

* **deps:** raise oxlint to 1.90.0, oxfmt to 0.75.0 and pnpm to 11.28.10 ([98f2af6](https://github.com/lenneTech/lt-monorepo/commit/98f2af6c5ad6baa3fca780ec1180d862c8c00f53))
* keep review agents' notes out of the public template ([2348ece](https://github.com/lenneTech/lt-monorepo/commit/2348ece1753a8ca4f1109102609953443e34ec11))

## [3.16.1](https://github.com/lenneTech/lt-monorepo/compare/v3.16.0...v3.16.1) (2026-10-27)

### Documentation

* **pnpm-workspace:** auditConfig comment stays true once the lt CLI hoists sub-project suppressions ([3efaa2b](https://github.com/lenneTech/lt-monorepo/commit/3efaa2be5262bd3875ef9232274b16fd8622bd86))

## [3.16.0](https://github.com/lenneTech/lt-monorepo/compare/v3.15.3...v3.16.0) (2026-10-27)

### Documentation

* **claude:** name the ESM import of a vendored nest-server core ([b58dc6b](https://github.com/lenneTech/lt-monorepo/commit/b58dc6b35f633ba0b267c479935b60ae053be4a1))

### CI/CD

* move the pipelines to Node 24, Playwright 1.64.1 and current actions ([fe65089](https://github.com/lenneTech/lt-monorepo/commit/fe650892efed6ddbe7c4c44fd5d626ecac901d66))

### Chores

* **deps:** raise oxlint to 1.89.0, oxfmt to 0.74.0, commit-and-tag-version to 13.3.0 and pnpm to 11.28.8 ([0a7c9b2](https://github.com/lenneTech/lt-monorepo/commit/0a7c9b2690d92ce4186c283aa22ef04fa17e63a4))

## [3.15.3](https://github.com/lenneTech/lt-monorepo/compare/v3.15.2...v3.15.3) (2026-10-13)

### Bug Fixes

* **check:** read a GitLab job's script items as one shell ([1ca99a7](https://github.com/lenneTech/lt-monorepo/commit/1ca99a767b8df0d9a4a48febee8f79f7ebed1c1c))
* **test:** make the mongo-watchdog suite deterministic and fail fast without bash ([1fd9bd5](https://github.com/lenneTech/lt-monorepo/commit/1fd9bd5c7b986e6d272d324bbe7df793579380b8))

## [3.15.2](https://github.com/lenneTech/lt-monorepo/compare/v3.15.1...v3.15.2) (2026-10-11)

### Bug Fixes

* **lint:** keep the template's scripts free of lint warnings ([7a90590](https://github.com/lenneTech/lt-monorepo/commit/7a9059076293a98497e027c5c26fcf2d56ff2760))

## [3.15.1](https://github.com/lenneTech/lt-monorepo/compare/v3.15.0...v3.15.1) (2026-10-09)

### Bug Fixes

* **scripts:** run the pnpm provisioning probe outside the project ([8adf054](https://github.com/lenneTech/lt-monorepo/commit/8adf054945a06051f8fc65f52d7945da43dacf6a))

### Chores

* **deps:** raise pnpm to 11.28.5 ([d7ec258](https://github.com/lenneTech/lt-monorepo/commit/d7ec258c2043b3bf7134a116346388508a3e4a84))

## [3.15.0](https://github.com/lenneTech/lt-monorepo/compare/v3.14.3...v3.15.0) (2026-10-08)

### Features

* **ci:** type-check app and test code in the lint job ([14ad4b7](https://github.com/lenneTech/lt-monorepo/commit/14ad4b7f63c48f02677fa1c97f349e4907010ab0))

### Chores

* **deps:** raise oxlint to 1.87.0 and oxfmt to 0.72.0, refresh changelog tooling ([8c72b52](https://github.com/lenneTech/lt-monorepo/commit/8c72b52e3d905eaf873d1cad3c8e5f974ea63582))

## [3.14.3](https://github.com/lenneTech/lt-monorepo/compare/v3.14.2...v3.14.3) (2026-10-06)

### Bug Fixes

* **scripts:** check:audit and the pnpm pin proof run on Windows ([1ccae21](https://github.com/lenneTech/lt-monorepo/commit/1ccae21dc628f15aa0f18bdf0ff29c45a4a7d68c))

## [3.14.2](https://github.com/lenneTech/lt-monorepo/compare/v3.14.1...v3.14.2) (2026-10-06)

### Bug Fixes

* **scripts:** sync check-overrides with nest-server 40073c2, follow pnpm_config_registry ([d0d43b9](https://github.com/lenneTech/lt-monorepo/commit/d0d43b9f0c21da6d5c9a83b0eac361ee94365e27))

### Documentation

* **claude:** name useLtAuth/useLtAuthClient instead of the removed useBetterAuth ([a27efe0](https://github.com/lenneTech/lt-monorepo/commit/a27efe033ad3f18eb329c62dab510818b216d447))

## [3.14.1](https://github.com/lenneTech/lt-monorepo/compare/v3.14.0...v3.14.1) (2026-09-28)

### Bug Fixes

* **compose:** give mongo a 60s stop grace period and say what TurboOps ignores ([d62497f](https://github.com/lenneTech/lt-monorepo/commit/d62497fb8c523498d8005048730e527df1bbef26))

### Chores

* **deps:** raise oxlint, oxfmt and commit-and-tag-version to the starters' pins ([e1caf22](https://github.com/lenneTech/lt-monorepo/commit/e1caf22fdb628fb288dce7fd897dc91a31c3b412))

## [3.14.0](https://github.com/lenneTech/lt-monorepo/compare/v3.13.1...v3.14.0) (2026-09-25)

### Bug Fixes

* **check:** refuse non-pids in killTree and guard tests against real signals ([#10](https://github.com/lenneTech/lt-monorepo/issues/10)) ([f45cb2c](https://github.com/lenneTech/lt-monorepo/commit/f45cb2c65f0ecf533e6600950abf20c3a2f2c143))
## [3.13.1](https://github.com/lenneTech/lt-monorepo/compare/v3.13.0...v3.13.1) (2026-09-21)

### Bug Fixes

* **check:** run the check chains through cross-env ([#5](https://github.com/lenneTech/lt-monorepo/issues/5)) ([5977995](https://github.com/lenneTech/lt-monorepo/commit/59779952fe0057252cfa1416c2e7a903316563b3))
* **check:** make the check runner's pin and process kill work on Windows ([#6](https://github.com/lenneTech/lt-monorepo/issues/6)) ([83f9287](https://github.com/lenneTech/lt-monorepo/commit/83f928787f863cb6fefb383b1cae93439a8d3129))
* **prepare:** stop a dev-free install from failing on Windows ([#7](https://github.com/lenneTech/lt-monorepo/issues/7)) ([ee9348a](https://github.com/lenneTech/lt-monorepo/commit/ee9348a2a0ed8f29bef7ceb63ab6fe5e0ddf3366))
* **reinit:** replace rm -rf with a portable removal script ([#8](https://github.com/lenneTech/lt-monorepo/issues/8)) ([80d80f5](https://github.com/lenneTech/lt-monorepo/commit/80d80f5603174bb2a33317d8b78d3fb805e5fae2))
## [3.13.0](https://github.com/lenneTech/lt-monorepo/compare/v3.12.0...v3.13.0) (2026-09-15)

### Bug Fixes

* **check:** drop oxlint --fix-suggestions and version-mark the check wrapper ([#3](https://github.com/lenneTech/lt-monorepo/issues/3)) ([fc82cc9](https://github.com/lenneTech/lt-monorepo/commit/fc82cc93460df123b9527e16f4da205cd92d9751))

### Chores

* normalize line endings for Windows checkouts ([#2](https://github.com/lenneTech/lt-monorepo/issues/2)) ([35ea61b](https://github.com/lenneTech/lt-monorepo/commit/35ea61b33252a4f3e9fd2c28e7291937140c00aa))
## [3.12.0](https://github.com/lenneTech/lt-monorepo/compare/v3.11.0...v3.12.0) (2026-09-04)

### Features

* **check:** stop reporting success for checks that never ran ([d8450a5](https://github.com/lenneTech/lt-monorepo/commit/d8450a5ca0beeb72d65d7af9230a35a91bbe298b))
## [3.11.0](https://github.com/lenneTech/lt-monorepo/compare/v3.10.0...v3.11.0) (2026-09-02)

### Features

* **check:** guard the E2E data-reset permission in both pipelines ([d39f5eb](https://github.com/lenneTech/lt-monorepo/commit/d39f5eb88c2993a5d37a95e49b0cd3d43520415c))
## [3.10.0](https://github.com/lenneTech/lt-monorepo/compare/v3.9.8...v3.10.0) (2026-08-23)

### Features

* **check:** detect wire-critical package splits in the assembled workspace ([2c560c0](https://github.com/lenneTech/lt-monorepo/commit/2c560c0a3712f1a2cb3fd234d796fbfa9dd28434))
## [3.9.8](https://github.com/lenneTech/lt-monorepo/compare/v3.9.7...v3.9.8) (2026-08-23)

### Bug Fixes

* **check:** close gaps in gating, build-dir pinning, audit output and cleanup ([a976ab7](https://github.com/lenneTech/lt-monorepo/commit/a976ab7cdb0777ed14d1843d9d7a651c59b99923))
## [3.9.7](https://github.com/lenneTech/lt-monorepo/compare/v3.9.6...v3.9.7) (2026-08-23)

### Bug Fixes

* **check:** find Dockerfiles anywhere and warn when none were scanned ([2d7c063](https://github.com/lenneTech/lt-monorepo/commit/2d7c0637996ee4ce99ec0abbf3a06bb15d9e53e1))
## [3.9.6](https://github.com/lenneTech/lt-monorepo/compare/v3.9.5...v3.9.6) (2026-08-22)

### Bug Fixes

* **ci:** assert what the script-existence rule means IN THIS repo, not in the template ([03874a4](https://github.com/lenneTech/lt-monorepo/commit/03874a4b863a8d833fcc701dd68f7170f4aa5555))
## [3.9.5](https://github.com/lenneTech/lt-monorepo/compare/v3.9.4...v3.9.5) (2026-08-22)

### Bug Fixes

* **ci:** make the script-existence guard see the calls it claims to check ([44e4a66](https://github.com/lenneTech/lt-monorepo/commit/44e4a665f02e765b02ea70010e0ead7d9ddd5c74))
## [3.9.4](https://github.com/lenneTech/lt-monorepo/compare/v3.9.3...v3.9.4) (2026-08-22)

### Bug Fixes

* **ci:** probe Mongo with node, not a bash-only builtin ([01d000f](https://github.com/lenneTech/lt-monorepo/commit/01d000f290c30634400ab3d007a1b2ad49dab3c1))
## [3.9.3](https://github.com/lenneTech/lt-monorepo/compare/v3.9.2...v3.9.3) (2026-08-22)

### Bug Fixes

* **ci:** raise the Playwright images to v1.62.1 and stop the guard claiming "ok" ([88473dd](https://github.com/lenneTech/lt-monorepo/commit/88473dd9647d1ff2439da0481a9ebeddae268bdf))
## [3.9.2](https://github.com/lenneTech/lt-monorepo/compare/v3.9.1...v3.9.2) (2026-08-22)

### Bug Fixes

* **security:** drop a stale HIGH-advisory suppression that every generated project inherited ([de8bb9b](https://github.com/lenneTech/lt-monorepo/commit/de8bb9b928efee6f1005dcb91c5efd1447f15604))
## [3.9.1](https://github.com/lenneTech/lt-monorepo/compare/v3.9.0...v3.9.1) (2026-08-22)

### Documentation

* correct the app env var names and document the production requirement ([e8cb4ed](https://github.com/lenneTech/lt-monorepo/commit/e8cb4ed49743ecb098ea685ae566ed72d86f2d42))
## [3.9.0](https://github.com/lenneTech/lt-monorepo/compare/v3.8.0...v3.9.0) (2026-08-18)


### Features

* **ci:** test the CI guards and extract the mongo watchdog ([b6859e0](https://github.com/lenneTech/lt-monorepo/commit/b6859e096b6205a739f0c5dd11322ccfc40894c8))

## [3.8.0](https://github.com/lenneTech/lt-monorepo/compare/v3.7.5...v3.8.0) (2026-07-30)


### Features

* **ci:** block on audit findings, build once and run E2E in two shards ([4c3471f](https://github.com/lenneTech/lt-monorepo/commit/4c3471fb8181dfc9b7534fbf0b5955734fa8e8bf))

## [3.7.5](https://github.com/lenneTech/lt-monorepo/compare/v3.7.4...v3.7.5) (2026-07-22)


### Bug Fixes

* **deploy:** bound container memory and cap the crash loop, patch 2 high dev advisories ([324e2ca](https://github.com/lenneTech/lt-monorepo/commit/324e2ca9ac24aedf42c3b163189723399a708999))

## [3.7.4](https://github.com/lenneTech/lt-monorepo/compare/v3.7.3...v3.7.4) (2026-07-18)


### Bug Fixes

* **check:** count node:test output so test:scripts isn't reported as "0 passed" ([5778830](https://github.com/lenneTech/lt-monorepo/commit/577883022fb29ee77e200868b349f66aa827c3dc))

## [3.7.3](https://github.com/lenneTech/lt-monorepo/compare/v3.7.2...v3.7.3) (2026-07-18)


### Bug Fixes

* **check:** serialize CPU-heavy build against API-e2e suite (build⊥test gate) ([0e6a8e7](https://github.com/lenneTech/lt-monorepo/commit/0e6a8e75ffedd320f696b4bf0cb3039582ae6559))

## [3.7.2](https://github.com/lenneTech/lt-monorepo/compare/v3.7.1...v3.7.2) (2026-07-18)


### Bug Fixes

* **check:** guard Dockerfiles against pnpm/corepack pin drift ([addeca4](https://github.com/lenneTech/lt-monorepo/commit/addeca4b3b5ffeefd0a77d3832856fbbaf0a2ca6))

## [3.7.1](https://github.com/lenneTech/lt-monorepo/compare/v3.7.0...v3.7.1) (2026-07-18)


### Bug Fixes

* **ci:** Playwright-Image v1.61.1 + Drift-Guard ins Template ([1d1b1c4](https://github.com/lenneTech/lt-monorepo/commit/1d1b1c422116da5c2030066bd81b6c2a02797ea7))

## [3.7.0](https://github.com/lenneTech/lt-monorepo/compare/v3.6.2...v3.7.0) (2026-07-18)


### Features

* **check:** group the Steps report by project (monorepo/api/app) ([ad6a3ca](https://github.com/lenneTech/lt-monorepo/commit/ad6a3ca2a336dd09b501bf62784cdfd25e8e35a1))


### Bug Fixes

* **check:** run root-only chain steps when workspace members exist ([7f34e35](https://github.com/lenneTech/lt-monorepo/commit/7f34e35d451158a03d495853a426f2b7cd1f034e))

## [3.6.2](https://github.com/lenneTech/lt-monorepo/compare/v3.6.1...v3.6.2) (2026-07-18)


### Chores

* **deps:** bump pnpm pin to 11.14.0, refresh lockfile (audit clean, check green) ([eeef8fd](https://github.com/lenneTech/lt-monorepo/commit/eeef8fd5a1ce35c94735680d54474b4c1cfcacb9))

## [3.6.1](https://github.com/lenneTech/lt-monorepo/compare/v3.6.0...v3.6.1) (2026-07-17)


### Chores

* **deps:** drop fast-xml-parser override now that commit-and-tag-version resolves a safe version on its own ([d8e6c0d](https://github.com/lenneTech/lt-monorepo/commit/d8e6c0d76e41dec7dc518bb2df1deecc7d02f9dc))

## [3.6.0](https://github.com/lenneTech/lt-monorepo/compare/v3.5.2...v3.6.0) (2026-07-17)


### Chores

* **toolchain:** replace corepack with exact packageManager pin as single source of truth for pnpm provisioning ([32b1cd1](https://github.com/lenneTech/lt-monorepo/commit/32b1cd14e0092806d6705818483ab7fc5e71c106))

## [3.6.0](https://github.com/lenneTech/lt-monorepo/compare/v3.5.2...v3.6.0) (2026-07-17)


### Features

* **check:** add `check:workspace` guard asserting the workspace root and its members agree on `packageManager` — the mismatch that broke `lt fullstack init` was invisible to every single repo's own check
* **check:** add `check:pin` contract test asserting the exact pnpm pin, its matching `engines.pnpm` major, and that every CI job derives pnpm from the pin instead of hardcoding a version
* **check:** hoist the workspace install into one run before the fan-out, so parallel project chains no longer race two installs on the same `node_modules`
* **check:** kill wedged test steps via an idle watchdog (no output for 300s, configurable via `--idle-timeout=` / `CHECK_IDLE_TIMEOUT`) and terminate whole process trees instead of orphaning worker forks
* **check:** resolve a member's real chain from `check:raw` when its `check` is the wrapper itself — previously every member was dropped and the monorepo reported as one opaque step with its tests running unseen


### Chores

* **toolchain:** replace corepack with an exact `packageManager` pin as the single source of truth for pnpm provisioning — Node >= 25 no longer ships corepack, so all CI jobs now derive pnpm from the pin
* **toolchain:** bump CI to Node 24 and pnpm 11.13.1, add an `engines` field (`node >= 22`, `pnpm ^11.0.0`)
* **pnpm:** move `shamefullyHoist` and `autoInstallPeers` from `.npmrc` into `pnpm-workspace.yaml` (pnpm 11+ reads its settings there; `.npmrc` keeps auth/registry only) and drop the `onlyBuiltDependencies` duplicate of `allowBuilds`
* ignore `.lt-dev/` session state (ports, PIDs, env bridge, logs)


### Documentation

* **claude:** note that the HMR WebSocket port collision is largely resolved since Nuxt 4.4.8, which picks a free port from `24678–24698` and honors an explicit `vite.server.hmr.port` again

## [3.5.2](https://github.com/lenneTech/lt-monorepo/compare/v3.5.1...v3.5.2) (2026-07-13)


### Refactoring

* **scripts:** remove obsolete prettier detection and auto-fix branch from check.mjs ([7200ab1](https://github.com/lenneTech/lt-monorepo/commit/7200ab16ef99d4471daaa09282ba52af1f8bb589))

## [3.5.1](https://github.com/lenneTech/lt-monorepo/compare/v3.5.0...v3.5.1) (2026-07-12)


### Bug Fixes

* **build:** set APP_DIR=projects/app in docker-compose to fix app image build in monorepo ([08f5c06](https://github.com/lenneTech/lt-monorepo/commit/08f5c060e8bfd03d99ce440bf6d4a71c77e0246b))

## [3.5.0](https://github.com/lenneTech/lt-monorepo/compare/v3.4.0...v3.5.0) (2026-07-12)


### Bug Fixes

* **ci:** force compose upload on turbo deploy and use IPv4 in Docker healthchecks; add non-blocking audit job and frontend unit tests to CI ([b16e22a](https://github.com/lenneTech/lt-monorepo/commit/b16e22aaf14cea19220f10efb54753652f716540))

## [3.4.0](https://github.com/lenneTech/lt-monorepo/compare/v3.3.1...v3.4.0) (2026-07-12)


### Features

* **deploy:** replace generic package stage with TurboOps registry build + CLI deploy across GitLab and GitHub ([f21979f](https://github.com/lenneTech/lt-monorepo/commit/f21979f82cfc8402f39ee4e7718c409661c8b356))

## [3.3.1](https://github.com/lenneTech/lt-monorepo/compare/v3.3.0...v3.3.1) (2026-06-23)


### Chores

* **pnpm:** upgrade to pnpm 11 and move overrides + build allowlist to pnpm-workspace.yaml ([6f5af0a](https://github.com/lenneTech/lt-monorepo/commit/6f5af0a7989612345dd1427e4389c9b89195ba51))

## [3.3.0](https://github.com/lenneTech/lt-monorepo/compare/v3.1.0...v3.3.0) (2026-06-22)

> **Note:** 3.2.0 was never released — the version jumped straight from 3.1.0 to 3.3.0. No tag and no commits exist for it.


### Features

* **check:** add quiet report-driven check wrapper with auto-fix, parallel runs, and step-level metrics ([db13493](https://github.com/lenneTech/lt-monorepo/commit/db13493d553d1ea17c8178effb05af0cc17dea9e))

## [3.1.0](https://github.com/lenneTech/lt-monorepo/compare/v3.0.3...v3.1.0) (2026-06-14)


### Features

* add deployment compose + CI package stage with APP_VERSION_COMMIT for App/API build drift detection ([03ec8f9](https://github.com/lenneTech/lt-monorepo/commit/03ec8f9726371001bd2cd399d457213c124e0c93))

## [3.0.3](https://github.com/lenneTech/lt-monorepo/compare/v3.0.2...v3.0.3) (2026-06-07)


### Documentation

* **claude:** add Framework Mode note explaining npm vs vendor sub-project detection and update flow ([9e5bf7c](https://github.com/lenneTech/lt-monorepo/commit/9e5bf7cd85b1eeef0d6f5d4a8c504221f52e6ce5))

## [3.0.2](https://github.com/lenneTech/lt-monorepo/compare/v3.0.1...v3.0.2) (2026-05-24)


### Documentation

* **claude:** document `lt dev init` (renamed from migrate) + auto-chaining note ([a1e16d6](https://github.com/lenneTech/lt-monorepo/commit/a1e16d6f506060fde9cd1918b6822bbd84474385))

## [3.0.1](https://github.com/lenneTech/lt-monorepo/compare/v3.0.0...v3.0.1) (2026-05-24)


### CI/CD

* add GitHub Actions workflow and align GitLab app:test job to boot the API on :3000 for environment-agnostic Playwright ([6b407e2](https://github.com/lenneTech/lt-monorepo/commit/6b407e20f33fb56ffb61f9959514ec92c84dfcb3))

## [3.0.0](https://github.com/lenneTech/lt-monorepo/compare/v2.1.1...v3.0.0) (2026-05-10)


### Chores

* switch monorepo scripts to lt dev (Caddy-backed HTTPS, per-slug cookie domain) ([3b1380e](https://github.com/lenneTech/lt-monorepo/commit/3b1380e96858d73049808341e5cb2979a3924e7a))

## [2.1.1](https://github.com/lenneTech/lt-monorepo/compare/v2.1.0...v2.1.1) (2026-05-10)


### Chores

* update npm-package-maintainer agent memory with current override state ([5676bab](https://github.com/lenneTech/lt-monorepo/commit/5676bab5117c2bd14a4da81eb36034b08246c1e8))
* **deps:** bump commit-and-tag-version and consolidate security overrides ([22870bb](https://github.com/lenneTech/lt-monorepo/commit/22870bb89ba88ede9be15b85b26f38ed13e0554b))

## [2.1.0](https://github.com/lenneTech/lt-monorepo/compare/v2.0.8...v2.1.0) (2026-05-10)


### Features

* support multi-project local development via lt local up/down/status ([89e4221](https://github.com/lenneTech/lt-monorepo/commit/89e422189f9d1e13c3f46d8b85973a7fa0310416))

## [2.0.8](https://github.com/lenneTech/lt-monorepo/compare/v2.0.7...v2.0.8) (2026-04-17)


### Documentation

* clarify vendor mode as read-only reference with upstream contribution policy ([a994edc](https://github.com/lenneTech/lt-monorepo/commit/a994edc858a7cecbc196c2256ed7d091f88496f6))

## [2.0.7](https://github.com/lenneTech/lt-monorepo/compare/v2.0.6...v2.0.7) (2026-04-11)


### Documentation

* add {{FRAMEWORK_MODE}} placeholder + dual-mode framework source table ([f5f26a0](https://github.com/lenneTech/lt-monorepo/commit/f5f26a0fb0b48708f1e45df531e34b9ea3786664))

## [2.0.6](https://github.com/lenneTech/lt-monorepo/compare/v2.0.5...v2.0.6) (2026-04-07)


### Chores

* improve CLAUDE.md MongoDB performance guidance with use-case-specific methods ([a082596](https://github.com/lenneTech/lt-monorepo/commit/a082596bd2fa713fee196a681e6a9ba3cc5bf269))

## [2.0.5](https://github.com/lenneTech/lt-monorepo/compare/v2.0.4...v2.0.5) (2026-04-07)


### Chores

* fix transitive dependency vulnerabilities and enhance CLAUDE.md MongoDB driver rules ([c781bb4](https://github.com/lenneTech/lt-monorepo/commit/c781bb4554ef06ca53d788cb67fd7802cd246457))

## [2.0.4](https://github.com/lenneTech/lt-monorepo/compare/v2.0.3...v2.0.4) (2026-04-06)


### Chores

* add auth middleware section to CLAUDE.md to prevent direct state mutation ([4af191c](https://github.com/lenneTech/lt-monorepo/commit/4af191c7e4b519369e954601fefeb12d3a47a7aa))

## [2.0.3](https://github.com/lenneTech/lt-monorepo/compare/v2.0.2...v2.0.3) (2026-04-04)


### Chores

* introduce CLAUDE.md for AI-assisted development, bump tooling deps ([7a777f2](https://github.com/lenneTech/lt-monorepo/commit/7a777f2d6f63ffc643ef4d8b61f464c8b49ab1c5))

## [2.0.2](https://github.com/lenneTech/lt-monorepo/compare/v2.0.1...v2.0.2) (2026-03-16)


### Bug Fixes

* **ci:** husky in Docker, native bindings, frozen-lockfile, Playwright image ([f5086c0](https://github.com/lenneTech/lt-monorepo/commit/f5086c0d49c228dd68151e38dcaa1507c0bed90e))

## [2.0.1](https://github.com/lenneTech/lt-monorepo/compare/v2.0.0...v2.0.1) (2026-02-12)


### Bug Fixes

* **ci:** fix pnpm initialization by installing corepack globally before enabling ([7657cf2](https://github.com/lenneTech/lt-monorepo/commit/7657cf26051dd831171579577dff5966fc1015f8))

## [2.0.0](https://github.com/lenneTech/lt-monorepo/compare/v1.1.0...v2.0.0) (2026-02-10)


### Features

* add default pipelines ([cadff1d](https://github.com/lenneTech/lt-monorepo/commit/cadff1d7c591e5719fd3c4e0d6af17a553ba22e6))
* add default pipelines ([e2b6600](https://github.com/lenneTech/lt-monorepo/commit/e2b660087e43d46020838d11cff6dc399d0ea1f9))
* add new readme and update packages ([3a9fdfb](https://github.com/lenneTech/lt-monorepo/commit/3a9fdfb199d4ea96099b6d8daefddf7689489d6c))
* update project configuration and improve README structure ([b470b86](https://github.com/lenneTech/lt-monorepo/commit/b470b86171c4cacbab2fed794b614e5f40124613))
* replace npm and lerna with pnpm workspaces ([2a30394](https://github.com/lenneTech/lt-monorepo/commit/2a30394ac41c515e0cbb1f178403e54e4af0b1e3))

## 1.1.0 (2024-02-19)

### Features

- Add license ([eba22ac](https://github.com/lenneTech/lt-monorepo/commit/eba22ac1bac5c9c0463b2ac98e82af412c9c7640))
- Update packages ([e84da61](https://github.com/lenneTech/lt-monorepo/commit/e84da61a148d74a782bb0da08f429942264b8f27))
- Update packages ([da3e6b6](https://github.com/lenneTech/lt-monorepo/commit/da3e6b666f605891628d49a78e6628666d6ddd5a))
- Update packages ([18f2608](https://github.com/lenneTech/lt-monorepo/commit/18f26080e06b1466bbaad299c2eb94e07e409bec))

### Bug Fixes

- Change README.md ([df2bedd](https://github.com/lenneTech/lt-monorepo/commit/df2beddc6761cc88f888cd7acb9e9e4aa1af5086))
- fix version config file ([23638c7](https://github.com/lenneTech/lt-monorepo/commit/23638c7450ec8436f381791a8c23835d0bfbea1a))
