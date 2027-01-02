# 01 — Monorepo, Tooling & Exact `oss-adonisjs-*` Configuration Blueprint

Use the manifests and code below as the final configuration. Activate scripts and files at the phases specified in 07. Preserve provider and middleware order, package versions, and config keys. Use 09 to locate reference implementations and the [Lens COE plan](../LENS-COE-PLAN.md) to decide what to adapt, share or keep local.

---

## 1. Exact Workspace Manifests

### 1.1 `.nvmrc`
```text
24.21.0
```

Use Node 24.21.0 for development, CI and both native release architectures. Enforce `>=24.11.1` at install and native entry points. Reverify the maintained patch before release and record the actual version in each archive. Use the root `packageManager` pin throughout.

### 1.2 `pnpm-workspace.yaml`
```yaml
packages:
  - apps/*
  - packages/*

engineStrict: true
injectWorkspacePackages: true
syncInjectedDepsAfterScripts:
  - build
autoInstallPeers: false
resolvePeersFromWorkspaceRoot: false
dedupePeerDependents: false
overrides:
  test-exclude>glob: ^15.0.0
  test-exclude>minimatch: ^11.0.8
  astro>svgo: '-'
allowBuilds:
  '@swc/core': true
  better-sqlite3: true
  esbuild: true
  simple-git-hooks: false
  tree-sitter-bash: false
minimumReleaseAgeExclude:
  - '@kevinjohn/*'
```

Use the [CapacityLens lockfile](https://github.com/Kevinjohn/capacitylens/blob/8240a1739ec6586b9bbb59f633d4c3104e1e44d5/pnpm-lock.yaml) and all six manifests at the revision in 09 as the starting dependency profile. Match each workspace’s direct runtime and development dependencies, including the workspace links under `@timelens`. Preserve TimeLens’s own version, scripts and exports. Lucid Soft Delete is the only additional backend package.

CapacityLens has 122 direct declarations across six manifests. TimeLens plans 121. After workspace renaming, all 120 common names have the same version or reference. Of these, 119 also keep the same dependency section. The backend loads `@timelens/tooling` at startup, so keep it in production. Omit Simple Spreadsheet and Upload Guard because there is no intake workflow. Use one local writer for the first audit export per 10.

Use the release URLs already merged in CapacityLens [#3017](https://github.com/Kevinjohn/capacitylens/pull/3017) for the five account packages, Origin Guard and Request Deduplication. Audit Log is also shared following [#3016](https://github.com/Kevinjohn/capacitylens/pull/3016). See [10](./10-OSS-ADOPTION.md#account-package-upgrade-order) for the application work still open in CapacityLens. TimeLens owns its lockfile and verifies each behaviour at first use.

The twelve release assets in 10 include Scoped Models 0.1.4 as the first choice to test at 0.2. CapacityLens uses it unpatched. Accept it only after 03’s real Soft Delete checks. If it fails, remove that dependency and its lock entry and qualify the single local guard instead. Never copy a patch or ship parallel guards.

At each workspace’s first install compare its direct resolutions with the CapacityLens lockfile importer. Verify release digests against downloaded bytes and check all peers, including the exact Account Kit 0.19.0 peer shared by Access Control, Admission, password confirmation and Masquerade. Review differences before committing the generated `pnpm-lock.yaml`. Run `pnpm peers check --lockfile-only` after resolution and in CI alongside `pnpm install --frozen-lockfile`. Revisit the manifests, lockfile, release URLs and consumer tests together on upgrades.

Use Core 7.6.0’s `@adonisjs/core/bodyparser_middleware` and `ReturnType<typeof defineConfig>` from `@adonisjs/core/bodyparser` as in [CapacityLens #3008](https://github.com/Kevinjohn/capacitylens/pull/3008). No direct parser dependency or larger import limit is needed.

Use `@types/node` `~26.6.2` in the backend and `^24.19.2` in the root, frontend and shared package, as in CapacityLens. Keep the Node 24 runtime floor and exercise the backend on it. Newer declarations alone cannot establish runtime compatibility.

The allowlist enables the native SQLite and build tool lifecycle scripts with pnpm 11. The release-age exception covers the pinned GitHub release assets.
Check the actual graph on every dependency change. The two `test-exclude` overrides
travel together for compatible glob and minimatch versions. Apply the Astro exclusion
when docs land in 1.3, where the optional SVG optimiser is unused. Verify the affected
dependency paths and tests before carrying or retiring these overrides.

The root owns Astro and Starlight for `specs/docs`. SQLite is the sole database for
development, tests and production. Run one application process against the database.

### 1.3 `turbo.json`
```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": {
      "dependsOn": [
        "^build"
      ],
      "outputs": [
        "dist/**",
        "build/**",
        ".adonisjs/client/**"
      ]
    },
    "typecheck": {
      "dependsOn": [
        "^build"
      ]
    },
    "lint": {
      "dependsOn": [
        "^build"
      ]
    },
    "test": {
      "dependsOn": [
        "^build"
      ],
      "cache": false,
      "passThroughEnv": [
        "TIMELENS_PORT_LANE",
        "TIMELENS_PORT_LANE_CLAIM",
        "TIMELENS_TEST_SHARE"
      ]
    },
    "@timelens/backend#codegen": {
      "dependsOn": [
        "^build"
      ],
      "cache": false
    },
    "@timelens/backend#typecheck:client": {
      "dependsOn": [
        "@timelens/backend#codegen"
      ],
      "cache": false
    },
    "@timelens/frontend#test": {
      "dependsOn": [
        "^build",
        "@timelens/backend#typecheck:client"
      ],
      "cache": false,
      "passThroughEnv": [
        "TIMELENS_PORT_LANE",
        "TIMELENS_PORT_LANE_CLAIM",
        "TIMELENS_TEST_SHARE"
      ]
    },
    "@timelens/frontend#lint": {
      "dependsOn": [
        "^build",
        "@timelens/backend#typecheck:client"
      ]
    },
    "@timelens/frontend#typecheck": {
      "dependsOn": [
        "^build",
        "@timelens/backend#typecheck:client"
      ]
    }
  }
}
```

### 1.4 Root `package.json` (Exact Dependencies & Scripts)
```json
{
  "name": "timelens",
  "private": true,
  "version": "0.1.0-alpha.0",
  "description": "Self-hosted agency time tracking, weekly approvals, project budgets, and billing handoff — deliberately small.",
  "license": "GPL-3.0-or-later",
  "author": "Kevinjohn Gallagher",
  "repository": {
    "type": "git",
    "url": "git+https://github.com/Kevinjohn/time-lens.git"
  },
  "type": "module",
  "engines": {
    "node": ">=24.11.1"
  },
  "packageManager": "pnpm@11.29.1",
  "scripts": {
    "prepare": "simple-git-hooks",
    "paraglide:compile": "pnpm --filter @timelens/i18n build",
    "dev": "node scripts/dev/with-lane.mjs node scripts/dev/dev-fullstack.mjs",
    "dev:web": "node scripts/dev/with-lane.mjs pnpm --dir apps/frontend dev",
    "dev:demo": "node scripts/dev/with-lane.mjs node scripts/dev/dev-demo.mjs",
    "lanes": "node scripts/dev/lanes.mjs",
    "build": "pnpm --filter @timelens/i18n build && pnpm --filter @timelens/shared build && pnpm --dir apps/backend codegen && pnpm --dir apps/backend typecheck:client && pnpm --dir apps/frontend build && node scripts/build/sync-adonisjs-public.mjs && pnpm --dir apps/backend build && pnpm run check:bundle",
    "check:bundle": "node scripts/build/check-bundle-budget.mjs",
    "check:ui": "node scripts/maintenance/check-ui-primitives.mjs",
    "ui:registry": "node scripts/maintenance/ui-registry.mjs",
    "policy:terminology": "check-terminology",
    "policy:conventions": "check-conventions",
    "policy:dco:test": "node --test scripts/maintenance/check-dco.test.mjs",
    "packaging:release:test": "node --test packaging/release/release-files.test.mjs scripts/release/build-release-archive.test.mjs",
    "check:push": "pnpm run check:ui && pnpm run policy:terminology && pnpm run policy:conventions && pnpm run format:check && pnpm run typecheck && pnpm run lint",
    "check:changed": "node scripts/dev/with-lane.mjs node scripts/ci/check-changed.mjs",
    "lint": "turbo lint && eslint --config eslint.config.js scripts e2e packages/tooling packages/shared/src packages/shared/tests --max-warnings 0 specs/docs/astro.config.mts specs/docs/src apps/backend/scripts/e2e_server.mjs",
    "lint:staged": "pnpm run paraglide:compile && lint-staged",
    "typecheck": "turbo typecheck && tsc -p e2e/tsconfig.json --noEmit",
    "format": "prettier --write .",
    "format:check": "git ls-files -z --cached --others --exclude-standard | xargs -0 prettier --check --ignore-unknown --no-error-on-unmatched-pattern",
    "test": "node scripts/dev/with-lane.mjs turbo test",
    "e2e": "node scripts/dev/with-lane.mjs playwright test -c e2e/playwright.config.ts",
    "e2e:journey": "node scripts/dev/with-lane.mjs playwright test -c e2e/playwright.config.ts --project chromium --grep @journey",
    "e2e:webkit": "node scripts/dev/with-lane.mjs node scripts/e2e/run-preset.mjs webkit",
    "e2e:firefox": "node scripts/dev/with-lane.mjs node scripts/e2e/run-preset.mjs firefox",
    "docs:dev": "ASTRO_TELEMETRY_DISABLED=1 ASTRO_DEV_BACKGROUND=0 node scripts/dev/with-lane.mjs astro dev --root specs/docs",
    "docs:build": "ASTRO_TELEMETRY_DISABLED=1 astro build --root specs/docs && node scripts/docs/check-docs-navigation.mjs",
    "docs:stories": "node scripts/docs/generate-story-tables.mjs",
    "docs:stories:check": "node scripts/docs/generate-story-tables.mjs --check",
    "check:deps": "pnpm audit --prod --audit-level high",
    "gate": "node scripts/dev/with-lane.mjs node scripts/ci/run-gate.mjs app",
    "gate:all": "node scripts/dev/with-lane.mjs node scripts/ci/run-gate.mjs all",
    "gate:static": "node scripts/dev/with-lane.mjs node scripts/ci/run-gate.mjs static"
  },
  "lint-staged": {
    "*.{js,jsx,mjs,cjs,ts,tsx,mts,cts}": "eslint --max-warnings 0 --no-warn-ignored"
  },
  "simple-git-hooks": {
    "pre-commit": "pnpm run lint:staged",
    "pre-push": "node scripts/ci/pre-push.mjs"
  },
  "dependencies": {
    "@timelens/shared": "workspace:*"
  },
  "devDependencies": {
    "@adonisjs/prettier-config": "^1.5.0",
    "@astrojs/markdown-remark": "^7.4.0",
    "@astrojs/starlight": "^0.43.4",
    "@axe-core/playwright": "^4.14.0",
    "@eslint/js": "^10.0.1",
    "@kevinjohn/adonisjs-code-conventions": "github:Kevinjohn/oss-adonisjs-code-conventions#a86780b2d60e16f902fb3891c608e07de869cb39",
    "@playwright/test": "^1.64.1",
    "@types/node": "^24.19.2",
    "@types/react": "^19.3.0",
    "@types/react-dom": "^19.3.0",
    "astro": "^7.5.3",
    "eslint": "~10.16.0",
    "eslint-plugin-react-hooks": "^7.1.1",
    "eslint-plugin-react-refresh": "^0.5.7",
    "eslint-plugin-unicorn": "64.0.0",
    "globals": "~17.13.0",
    "jsdom": "^29.1.1",
    "lint-staged": "^17.6.0",
    "monocart-coverage-reports": "3.3.1",
    "playwright-core": "^1.64.1",
    "prettier": "^3.9.10",
    "simple-git-hooks": "^2.14.0",
    "starlight-image-zoom": "^0.16.3",
    "turbo": "^2.11.10",
    "typescript": "5.9.3",
    "typescript-eslint": "^8.74.0",
    "vitest": "^4.1.12",
    "yaml": "2.9.1"
  },
  "prettier": "@adonisjs/prettier-config"
}
```

#### Phase activation and build paths

The root manifest above describes the completed workspace. At PR 0.1, use a root lint
command targeting the files and directories already present, and typecheck the root
`tsconfig.json` with `tsc --noEmit`. Add the backend, shared, frontend and E2E targets
when their files land. Install hooks only when their referenced scripts exist. Enable
`check:push` and the full gate only once their dependencies are present. Define each
workspace’s package scripts and applicable tsconfig before invoking it. PR 0.1
builds `@timelens/i18n` before `@timelens/shared` and checks both packages’
exports from a clean installation. PR 0.2 adds
backend code generation and client type checking before frontend checks land.

The frontend Vite config sets `root` to `apps/frontend` and `build.outDir` to
`../../dist`. Build from the repository root using the script above. The sync script
copies root `dist/` to `apps/backend/public/`. Adonis copies `public/**` into its
production build through `metaFiles`. The bundle checker reads root `dist/index.html`,
enforces the entry JavaScript limits in 06 and reports the measured initial JS and CSS totals.
The native release contains the built backend and its production dependencies.

Move the Node runtime assertion used by `scripts/dev/with-lane.mjs` and `scripts/ci/check-changed.mjs` from the reference backend to the existing `packages/tooling` workspace in 0.1. Export a standalone ESM module at `@timelens/tooling/nodeVersion` with matching declarations and no imports from the launchers. Root scripts can load the same file by relative path before installation. Reject unsupported versions before claiming resources or running checks. The backend server and console import the workspace export before providers or data access. Check the floor, just below it, a later supported version and malformed versions. Verify the import from the production-only archive.

Enable Turbo tasks for a named workspace only once that workspace exists. Keep lane variables in the test environment and never cache test runs. The backend link alone does not establish a Turbo dependency. Require the registry and client type check before frontend tasks. Use an explicit development demo start instant and advance by elapsed time as in 06. Fixed values in tests may be stepped manually.

The backend codegen command boots the application in warmup mode. Wire the Ace
entry point to set warmup mode before importing `#start/env`. In warmup only, supply
missing development defaults for `NODE_ENV`, `HOST`, `PORT`, `LOG_LEVEL`, `APP_KEY`
(random 32-byte value) and `APP_URL` (loopback). Preserve explicit values and never
apply these defaults to a running production server. Build verification supplies a
valid HTTPS public origin when exercising production posture.

### 1.5 `apps/backend/package.json` (12 planned `oss-adonisjs-*` packages)
```json
{
  "name": "@timelens/backend",
  "version": "0.1.0-alpha.0",
  "private": true,
  "type": "module",
  "license": "GPL-3.0-or-later",
  "exports": {
    "./data": "./.adonisjs/client/data.d.ts",
    "./registry": "./.adonisjs/client/registry/index.ts"
  },
  "scripts": {
    "start": "node bin/server.js",
    "build": "node ace build",
    "dev": "node ace serve --hmr",
    "start:e2e": "node scripts/e2e_server.mjs db",
    "codegen": "node ace codegen",
    "test": "node ace test",
    "coverage:report": "c8 report --all --include='app/**' --exclude='**/*.typecheck.ts' --temp-directory=coverage/tmp --reports-dir=coverage --reporter=text-summary --reporter=lcov",
    "lint": "eslint . --max-warnings 0",
    "format": "prettier --write .",
    "typecheck": "tsc --noEmit",
    "typecheck:client": "tsc -b tsconfig.client.json"
  },
  "imports": {
    "#controllers/*": "./app/controllers/*.js",
    "#exceptions/*": "./app/exceptions/*.js",
    "#models/*": "./app/models/*.js",
    "#services/*": "./app/services/*.js",
    "#listeners/*": "./app/listeners/*.js",
    "#mails/*": "./app/mails/*.js",
    "#events/*": "./app/events/*.js",
    "#generated/*": "./.adonisjs/server/*.js",
    "#generated_client/*": "./.adonisjs/client/*.js",
    "#middleware/*": "./app/middleware/*.js",
    "#transformers/*": "./app/transformers/*.js",
    "#validators/*": "./app/validators/*.js",
    "#providers/*": "./providers/*.js",
    "#commands/*": "./commands/*.js",
    "#database/*": "./database/*.js",
    "#tests/*": "./tests/*.js",
    "#start/*": "./start/*.js",
    "#bin/*": "./bin/*.js",
    "#config/*": "./config/*.js",
    "#scripts/*": "./scripts/*.mjs"
  },
  "dependencies": {
    "@adonisjs/auth": "10.1.0",
    "@adonisjs/bouncer": "4.0.1",
    "@adonisjs/core": "7.6.0",
    "@adonisjs/cors": "3.0.0",
    "@adonisjs/limiter": "3.0.1",
    "@adonisjs/lucid": "22.4.2",
    "@adonisjs/mail": "10.4.1",
    "@adonisjs/session": "8.3.0",
    "@adonisjs/shield": "9.0.0",
    "@adonisjs/static": "2.0.1",
    "@kevinjohn/adonisjs-access-control": "https://github.com/Kevinjohn/oss-adonisjs-access-control/releases/download/v0.12.0/kevinjohn-adonisjs-access-control-0.12.0.tgz",
    "@kevinjohn/adonisjs-account-admission": "https://github.com/Kevinjohn/oss-adonisjs-account-admission/releases/download/v0.13.0/kevinjohn-adonisjs-account-admission-0.13.0.tgz",
    "@kevinjohn/adonisjs-account-kit": "https://github.com/Kevinjohn/oss-adonisjs-account-kit/releases/download/v0.19.0/kevinjohn-adonisjs-account-kit-0.19.0.tgz",
    "@kevinjohn/adonisjs-audit-log": "https://github.com/Kevinjohn/oss-adonisjs-audit-log/releases/download/v0.2.7/kevinjohn-adonisjs-audit-log-0.2.7.tgz",
    "@kevinjohn/adonisjs-confirm-action-with-password": "https://github.com/Kevinjohn/oss-adonisjs-confirm-action-with-password/releases/download/v0.14.0/kevinjohn-adonisjs-confirm-action-with-password-0.14.0.tgz",
    "@kevinjohn/adonisjs-lucid-checked-columns": "https://github.com/Kevinjohn/oss-adonisjs-lucid-checked-columns/releases/download/v0.8.1/kevinjohn-adonisjs-lucid-checked-columns-0.8.1.tgz",
    "@kevinjohn/adonisjs-lucid-scoped-models": "https://github.com/Kevinjohn/oss-adonisjs-lucid-scoped-models/releases/download/v0.1.4/kevinjohn-adonisjs-lucid-scoped-models-0.1.4.tgz",
    "@kevinjohn/adonisjs-lucid-soft-delete": "https://github.com/Kevinjohn/oss-adonisjs-lucid-soft-delete/releases/download/v0.9.9/kevinjohn-adonisjs-lucid-soft-delete-0.9.9.tgz",
    "@kevinjohn/adonisjs-masquerade": "https://github.com/Kevinjohn/oss-adonisjs-masquerade/releases/download/v0.15.3/kevinjohn-adonisjs-masquerade-0.15.3.tgz",
    "@kevinjohn/adonisjs-origin-guard": "https://github.com/Kevinjohn/oss-adonisjs-origin-guard/releases/download/v0.10.0/kevinjohn-adonisjs-origin-guard-0.10.0.tgz",
    "@kevinjohn/adonisjs-request-deduplication": "https://github.com/Kevinjohn/oss-adonisjs-duplicate-request-guard/releases/download/v0.12.0/kevinjohn-adonisjs-request-deduplication-0.12.0.tgz",
    "@kevinjohn/adonisjs-sqlite-backup": "https://github.com/Kevinjohn/oss-adonisjs-sqlite-backup/releases/download/v0.11.7/kevinjohn-adonisjs-sqlite-backup-0.11.7.tgz",
    "@timelens/i18n": "workspace:*",
    "@timelens/shared": "workspace:*",
    "@timelens/tooling": "workspace:*",
    "@tuyau/core": "1.3.0",
    "@vinejs/vine": "4.4.0",
    "better-sqlite3": "13.0.3",
    "luxon": "^3.7.2",
    "reflect-metadata": "^0.2.2"
  },
  "devDependencies": {
    "@adonisjs/assembler": "^8.6.0",
    "@adonisjs/eslint-config": "^3.1.0",
    "@adonisjs/logger": "7.1.1",
    "@adonisjs/prettier-config": "^1.5.0",
    "@adonisjs/tsconfig": "^2.0.0",
    "@japa/api-client": "3.2.1",
    "@japa/assert": "^4.2.0",
    "@japa/plugin-adonisjs": "^5.2.0",
    "@japa/runner": "^5.4.0",
    "@poppinss/ts-exec": "^1.5.2",
    "@types/luxon": "^3.7.6",
    "@types/node": "~26.6.2",
    "c8": "^12.0.0",
    "eslint": "~10.16.0",
    "hot-hook": "^1.0.0",
    "pino-pretty": "^13.2.0",
    "prettier": "^3.9.10",
    "typescript": "5.9.3",
    "youch": "^4.1.1"
  }
}
```

### 1.6 `apps/frontend/package.json`
```json
{
  "name": "@timelens/frontend",
  "version": "0.1.0-alpha.0",
  "private": true,
  "type": "module",
  "dependencies": {
    "@base-ui/react": "^1.9.0",
    "@tanstack/query-core": "5.105.0",
    "@tanstack/react-query": "5.105.0",
    "@timelens/backend": "link:../backend",
    "@timelens/i18n": "workspace:*",
    "@timelens/shared": "workspace:*",
    "@tuyau/core": "1.3.0",
    "@tuyau/react-query": "1.1.1",
    "class-variance-authority": "^0.7.1",
    "clsx": "^2.1.1",
    "driver.js": "^1.10.2",
    "lucide-react": "~1.65.0",
    "react": "^19.3.1",
    "react-dom": "^19.3.1",
    "react-router": "^7.18.5",
    "tailwind-merge": "^3.7.0",
    "zustand": "^5.0.16"
  },
  "scripts": {
    "paraglide:compile": "pnpm --filter @timelens/i18n build",
    "dev": "pnpm run paraglide:compile && vite",
    "build": "pnpm run paraglide:compile && tsc -b tsconfig.build.json && vite build",
    "test": "pnpm run paraglide:compile && vitest run",
    "lint": "pnpm run paraglide:compile && eslint src vite.config.ts --max-warnings 0",
    "typecheck": "pnpm run paraglide:compile && tsc -b tsconfig.app.json tsconfig.node.json",
    "format": "prettier --write ."
  },
  "devDependencies": {
    "@inlang/paraglide-js": "^2.29.3",
    "@tailwindcss/vite": "^4.3.5",
    "@testing-library/dom": "^10.4.2",
    "@testing-library/jest-dom": "~6.9.1",
    "@testing-library/react": "^16.3.3",
    "@testing-library/user-event": "^14.6.9",
    "@types/node": "^24.19.2",
    "@types/react": "^19.3.0",
    "@types/react-dom": "^19.3.0",
    "@vitejs/plugin-react": "~6.1.2",
    "@vitest/coverage-v8": "^4.1.12",
    "jsdom": "^29.1.1",
    "tailwindcss": "^4.3.5",
    "typescript": "5.9.3",
    "vite": "^8.3.8",
    "vitest": "^4.1.12"
  }
}
```

### 1.7 `conventions.config.json` & `terminology.config.json`

`conventions.config.json` at PR 0.1. Leave `entries` empty until the backend exists. At PR 0.2 set it to `[{"entry":9,"item":"TST-15","path":"apps/backend/.env.test"}]`, referencing decision 9 under the framework departures heading in 00. Commit a test-only `apps/backend/.env.test` containing `SESSION_DRIVER=database`, exempt that file from the environment ignore pattern and keep credentials out of it. Use the same database-backed session configuration in every environment. Reject other session drivers.

```json
{
  "departures": {
    "file": "specs/decisions.md",
    "heading": "AdonisJS framework departures",
    "entries": []
  }
}
```

`terminology.config.json`

```json
{
  "dictionary": "specs/terminology.md",
  "textRoots": ["apps/", "packages/", "scripts/", "e2e/", "specs/"],
  "allowedPaths": [
    { "path": "apps/frontend/src/components/ui/", "reason": "vendored Base UI components" },
    { "path": "apps/backend/.adonisjs/", "reason": "generated AdonisJS output" },
    { "path": "specs/docs/public/", "reason": "published assets" },
    { "path": "specs/blueprint/", "reason": "bootstrap architecture blueprint naming rejected synonyms in guardrails" }
  ],
  "allowedPhrases": [
    { "phrase": "aria modal", "reason": "WAI-ARIA attribute aria-modal" },
    { "phrase": "modal dialog", "reason": "WAI-ARIA term for focus-trapping dialog" },
    { "phrase": "non modal", "reason": "WAI-ARIA/Base UI term" }
  ]
}
```

### 1.8 Workspace packages

`packages/i18n/package.json`

```json
{
  "name": "@timelens/i18n",
  "version": "0.1.0-alpha.0",
  "private": true,
  "license": "GPL-3.0-or-later",
  "type": "module",
  "engines": {
    "node": ">=24.11.1"
  },
  "exports": {
    "./runtime": {
      "types": "./dist/runtime.d.ts",
      "default": "./dist/runtime.js"
    },
    "./messages": {
      "types": "./dist/messages.d.ts",
      "default": "./dist/messages.js"
    }
  },
  "files": [
    "dist"
  ],
  "scripts": {
    "build": "paraglide-js compile --project ./project.inlang --outdir ./dist --strategy globalVariable baseLocale --output-structure locale-modules --emit-ts-declarations --no-emit-git-ignore --no-emit-prettier-ignore --no-emit-readme"
  },
  "devDependencies": {
    "@inlang/paraglide-js": "^2.29.3",
    "@inlang/plugin-m-function-matcher": "2.4.3",
    "@inlang/plugin-message-format": "4.5.6",
    "typescript": "5.9.3"
  }
}
```

Keep the English catalogue in `packages/i18n/messages/en.json` and the Inlang project in `packages/i18n/project.inlang`. Use the local plugins from this workspace. Ignore generated `packages/i18n/dist/` in Git, formatting and lint checks. Ship the compiled exports. The frontend keeps the Paraglide Vite plugin. The backend imports messages for the initial HTML, and shared reads `baseLocale` and `locales` from the runtime for the company language contract. The beta ships only `en`.

`packages/shared/package.json` uses the following fields. Add the common TimeLens version and licence and export the domain modules as their consumers land. Use source paths for development and types and compiled `dist/` paths for production.

```json
{
  "name": "@timelens/shared",
  "private": true,
  "type": "module",
  "engines": {
    "node": ">=24.11.1"
  },
  "dependencies": {
    "@timelens/i18n": "workspace:*"
  },
  "devDependencies": {
    "@types/node": "^24.19.2",
    "@vitest/coverage-v8": "^4.1.12",
    "fast-check": "^4.10.2",
    "vite": "^8.3.8",
    "vitest": "^4.1.12"
  },
  "scripts": {
    "build": "tsc -p tsconfig.build.json",
    "test": "vitest run",
    "typecheck": "tsc --noEmit && tsc --noEmit -p tsconfig.test.json"
  }
}
```

`packages/tooling/package.json` is the private ESM workspace `@timelens/tooling`. It has no runtime or development dependencies. Use the typed exports and activation order in 09. The production server loads only the standalone runtime version check. Keep development launchers, tests and the mailbox out of that import chain.

---

## 2. Exact `apps/backend/adonisrc.ts` Blueprint

Wire `bin/test.ts` and `tests/bootstrap.ts` to start the real app and migrate disposable databases for `functional`, `concurrency` and `invariants`. Use isolated databases per suite and worker, sharing one database only within a deliberate contention case. Set up actual sessions and the HTTP server for request tests. Require discovered test counts for each active suite and tear down all handles, even after errors.

```ts
import { indexEntities } from '@adonisjs/core/generators'
import { defineConfig } from '@adonisjs/core/app'
import { defineCommands as defineAdmissionCommands } from '@kevinjohn/adonisjs-account-admission/define_commands'
import { defineCommands as defineAccountKitCommands } from '@kevinjohn/adonisjs-account-kit/define_commands'
import { generateRegistry } from '@tuyau/core/hooks'

export default defineConfig({
  ...(process.env.NODE_ENV === 'development' && import.meta.filename.endsWith('.js')
    ? { directories: { generatedServer: 'tmp/generated' } }
    : {}),

  commands: [
    () => import('@adonisjs/core/commands'),
    () => import('@adonisjs/lucid/commands'),
    () => import('@adonisjs/session/commands'),
    () => import('@kevinjohn/adonisjs-sqlite-backup/commands'),
    () => import('@kevinjohn/adonisjs-audit-log/commands'),
    defineAccountKitCommands({ exclude: ['account-kit:reset-link', 'account-kit:invite'] }),
    defineAdmissionCommands({ exclude: ['admission:revoke', 'admission:bootstrap', 'admission:approve', 'admission:grant-invitation'] }),
    () => import('@kevinjohn/adonisjs-access-control/commands'),
    () => import('@kevinjohn/adonisjs-masquerade/commands'),
  ],

  // EXACT PROVIDER ORDER — DO NOT REORDER.
  // Note: `@kevinjohn/adonisjs-request-deduplication` and `@kevinjohn/adonisjs-lucid-checked-columns`
  // do NOT register service providers; they are imported directly in services and models.
  providers: [
    () => import('@adonisjs/core/providers/app_provider'),
    () => import('@adonisjs/core/providers/hash_provider'),
    { file: () => import('@adonisjs/core/providers/repl_provider'), environment: ['repl', 'test'] },
    () => import('@adonisjs/core/providers/vinejs_provider'),
    () => import('@adonisjs/session/session_provider'),
    () => import('@adonisjs/shield/shield_provider'),
    () => import('@adonisjs/lucid/database_provider'),
    () => import('@kevinjohn/adonisjs-lucid-soft-delete/lucid_soft_delete_provider'),
    () => import('@kevinjohn/adonisjs-audit-log/audit_log_provider'),
    () => import('@adonisjs/cors/cors_provider'),
    () => import('@adonisjs/static/static_provider'),
    () => import('@adonisjs/auth/auth_provider'),
    () => import('#providers/request_sign_in_provider'),
    () => import('@adonisjs/bouncer/bouncer_provider'),
    () => import('@adonisjs/mail/mail_provider'),
    () => import('@adonisjs/limiter/limiter_provider'),
    () => import('#providers/package_callbacks_provider'),
    () => import('@kevinjohn/adonisjs-account-kit/account_kit_provider'),
    () => import('#providers/account_gate_provider'),
    () => import('@kevinjohn/adonisjs-account-admission/admission_provider'),
    () => import('@kevinjohn/adonisjs-masquerade/masquerade_provider'),
    () => import('@kevinjohn/adonisjs-masquerade/account-kit/provider'),
    () => import('@kevinjohn/adonisjs-access-control/access_control_provider'),
    { file: () => import('#providers/maintenance_provider'), environment: ['web'] },
    () => import('#providers/api_provider'),
    () => import('#providers/company_events_provider'),
    () => import('@kevinjohn/adonisjs-sqlite-backup/sqlite_backup_provider'),
    () => import('#providers/backup_provider'),
    () => import('@kevinjohn/adonisjs-confirm-action-with-password/password_confirmations_provider'),
  ],

  preloads: [
    () => import('#start/resource_limits'),
    () => import('#start/routes'),
    () => import('#start/kernel'),
    () => import('#start/validator'),
    () => import('#start/events'),
    { file: () => import('#start/startup_checks'), environment: ['web', 'test'] },
  ],

  tests: {
    suites: [
      { files: ['tests/unit/**/*.spec.{ts,js}'], name: 'unit', timeout: 2000 },
      { files: ['tests/functional/**/*.spec.{ts,js}'], name: 'functional', timeout: 30000 },
      { files: ['tests/concurrency/**/*.spec.{ts,js}'], name: 'concurrency', timeout: 60000 },
      { files: ['tests/invariants/**/*.spec.{ts,js}'], name: 'invariants', timeout: 60000 },
    ],
    forceExit: false,
  },

  metaFiles: [{ pattern: 'public/**', reloadServer: false }],

  hooks: {
    init: [
      indexEntities({ transformers: { enabled: true, withSharedProps: false } }),
      generateRegistry({ validationErrorType: false }),
    ],
  },
})
```

---

## 3. Exact `apps/backend/start/kernel.ts` Blueprint

```ts
import router from '@adonisjs/core/services/router'
import server from '@adonisjs/core/services/server'

server.errorHandler(() => import('#exceptions/handler'))

server.use([
  () => import('#middleware/request_logging_middleware'),
  () => import('#middleware/security_headers_middleware'),
  () => import('@adonisjs/static/static_middleware'),
  () => import('#middleware/force_json_response_middleware'),
  () => import('#middleware/container_bindings_middleware'),
  () => import('@adonisjs/cors/cors_middleware'),
  () => import('@kevinjohn/adonisjs-origin-guard/origin_guard_middleware'),
])

router.use([
  () => import('@adonisjs/core/bodyparser_middleware'),
  () => import('#middleware/session_middleware'),
  () => import('@adonisjs/shield/shield_middleware'),
  () => import('@adonisjs/auth/initialize_auth_middleware'),
  () => import('@kevinjohn/adonisjs-masquerade/masquerade_context_middleware'),
])

export const middleware = router.named({
  auth: () => import('#middleware/auth_middleware'),
  companyScope: () => import('#middleware/company_scope_middleware'),
  masquerade: () => import('@kevinjohn/adonisjs-masquerade/route_marker_middleware'),
  accountKitAccountBlocker: () =>
    import('@kevinjohn/adonisjs-masquerade/account-kit/account_blocker_middleware'),
})
```

---

## 4. Exact `apps/backend/config/*.ts` Blueprints

### 4.1 `config/database.ts`
- Default connection `'sqlite'` (`better-sqlite3`, `pool: { min: 1, max: 1, acquireTimeoutMillis: 5000 }`, `validate: (c) => c.open && !c.inTransaction`, `afterCreate` running `journal_mode = WAL`, `synchronous = NORMAL`, `foreign_keys = ON`, `busy_timeout = 5000`).
- Use the same SQLite configuration in every environment. Reject a non-SQLite
  `TIMELENS_DB_CLIENT` value at startup. Isolate test database files by worker;
  use a shared disposable file only for deliberate contention tests. SQLite is
  supported with one application process and a single connection per process.
  Run the Account Kit `account_transaction_lock` migration and preserve its
  singleton row. Package transactions acquire this writer lock before product
  work and retry eligible SQLite busy failures.
- At 0.2, independently of upstream progress, use
  a disposable generated fixture with real Soft Delete and select one guard
  through `withCompanyScope`. Repeat on the real models at 0.4 and 0.5.
  Apply the choice in 03. Retain database constraints and explicit raw SQL
  scoping with either implementation.
- Use `useNullAsDefault: true` and `migrations: { naturalSort: true, paths: ['database/migrations'], disableRollbacksInProduction: true }`.
  Set `schemaGeneration: { enabled: true, rulesPaths: ['./database/schema_rules.js'] }`.
  Generate and commit the Lucid schema as specified in 03. Keep schema generation
  separate from the Tuyau registry and the installed upgrade command.
- At production web startup verify the shipped migration names against
  `adonis_schema` before serving traffic. Refuse an empty database, missing
  migration records or a build with no migrations. Keep the result for
  `/health/ready` alongside the live connectivity check. Return no paths or
  schema details. Skip the boot check for codegen warmup. Test setup migrates
  disposable databases before exercising this check.
- With the service stopped use `node ace app:upgrade` for first installation
  and subsequent upgrades. It calls `db:upgrade --no-schema-generate`, preserves
  failure status and verifies the recorded migrations on success. Allow upgrade
  and backup preparation to open an older database. Require schema integrity on
  the relevant database before setup, credential recovery or restored-access
  invalidation. In an extracted release invoke `node ace.js` from `apps/backend/build/`.
  See 06 and 12 for recovery order and rollback using verified backups.

### 4.2 `config/auth.ts`
```ts
import { defineConfig } from '@adonisjs/auth'
import type { InferAuthenticators } from '@adonisjs/auth/types'
import { sessionUserProvider } from '@adonisjs/auth/session'
import { accountKitSessionGuard } from '@kevinjohn/adonisjs-account-kit/auth'
import { effectiveSessionGuard } from '@kevinjohn/adonisjs-masquerade/auth'
import type User from '#models/user'

export const sessionUsers = sessionUserProvider({ model: () => import('#models/user') })
const webGuard = accountKitSessionGuard({ provider: sessionUsers })
const effectiveGuard: ReturnType<typeof effectiveSessionGuard<User>> = effectiveSessionGuard(webGuard)

const authConfig = defineConfig({
  default: 'web_effective',
  guards: { web: webGuard, web_effective: effectiveGuard },
})
export default authConfig
declare module '@adonisjs/auth/types' {
  export interface Authenticators extends InferAuthenticators<typeof authConfig> {}
}
```

### 4.3 `config/access_control.ts` (with dynamic Audit Log hook)
```ts
import { defineAccessControl } from '@kevinjohn/adonisjs-access-control'
import { fromAccessControlChange } from '@kevinjohn/adonisjs-audit-log/adapters'
import { accessPermissions, accessRoles } from '@timelens/shared/domain/access'

export default defineAccessControl({
  roles: accessRoles,
  ownerRole: 'owner',
  users: { table: 'users', keyType: 'string' },
  scope: { table: 'companies', keyType: 'string' },
  permissions: accessPermissions,
  onMembershipChanged: async (change, trx) => {
    const { default: auditLog } = await import('@kevinjohn/adonisjs-audit-log/services/main')
    await auditLog.record(fromAccessControlChange(change, { scopeType: 'company' }), { client: trx })
  },
})
```

### 4.4 `config/audit_log.ts`
```ts
import env from '#start/env'
import { defineConfig } from '@kevinjohn/adonisjs-audit-log'

export default defineConfig({
  tableName: 'audit_events',
  redactKeys: ['password', 'token', 'secret', 'cookie', 'authorization'],
  maxMetadataDepth: 5,
  maxMetadataBytes: 16_384,
  defaultRetentionDays: env.get('TIMELENS_AUDIT_RETENTION_DAYS') ?? 365,
})
```

### 4.5 `config/account_kit.ts`

- Enable password reset, email verification, email/password management, registration,
  invitations and session management. Disable Account Kit account deletion and do not
  register its delete-account route. Memberships and audit history are durable.
  Suspending access and anonymising product data are separate authorised operations.
  Preserve user IDs and membership references. The database restricts destructive deletion.
- Set `registration: { availability: timelens.allowOpenSignUp && timelens.mailConfigured ? 'application' : 'closed' }`.
  Before invoking registration on `POST /account/sign-up` check the live
  company row, enabled flag and working mail configuration on the
  server. Fail with `403 E_FORBIDDEN` before any account or token creation if
  any condition is false. Expose no bypass through separate package routes.
  Successful public registration creates an unadmitted, passwordless identity.
  Set `emailVerification: { completionMode: 'set-password' }` and omit the
  password from `registration.register`. Recheck the live setup and sign-up
  policy in its admission callback using the supplied transaction. The
  address holder chooses a password at `emailVerification.complete`.
  Keep password reset enabled for expired activation links. Public registration
  cannot claim the first company.
- Set `authentication: { strategy: 'session', guard: 'web' }`, `expiresIn: { invitation: '7d' }`,
  `sessionManagement: { idleExpiry: '14d', absoluteExpiry: '90d' }` and matching
  database-session cookie age. Use secure, HTTP-only, same-site cookies in production.
  Wrap session config with `protectManagedSessionConfig` and verify the database store.
- Set `passwordPolicy: { minLength: 12, maxLength: 128, rejectCommon: true, rejectAccountEmail: true, contextWords: ['timelens', 'time lens'] }`.
- Pass `limiterSecret: env.get('APP_KEY')`, `limiterNamespace: 'timelens'`, `urls` and
  `notify` to `defineConfig`. Construct URLs using
  `createActionUrls({ backendOrigin: publicOrigin.origin, appFrontendUrl: publicOrigin.origin, destinations: { passwordReset: 'reset-password', emailVerification: 'verify-email', emailChange: 'confirm-email-change', invitation: 'invitation' }, environment })`.
  The default token placement is the URL fragment. Never log tokens or action links.
- Supply all enabled capabilities' required notification callbacks using
  `createMailNotifications`. When mail is unconfigured, skip ordinary mail delivery.
  Keep the required `notify.invitationProvision` callback registered. Only when SMTP
  is unconfigured, call `kit.invitations.send(input, { deliver: 'manual' })` or
  `kit.invitations.resend(input, { deliver: 'manual' })` in the authorised company
  service. Kit skips that callback and returns the link directly. With SMTP omit
  the second argument, including on retry. Keep the choice off the wire.
  Operator bootstrap uses the separate trusted terminal flow below.
- Register users, authorization and invitation callbacks through the provider in 09.
  Register `onLifecycleNotification` with `fromAccountKitLifecycle` from
  `@kevinjohn/adonisjs-audit-log/adapters`. Dynamically import
  `@kevinjohn/adonisjs-audit-log/services/main` inside the callback, then record the
  mapped account event after commit. This account-wide notification has no company scope. A notification failure is observable and does not roll back the committed account change. Never import the service at config module scope.

### 4.6 Admission, masquerade, origin, password confirmation and backups

- `config/admission.ts` uses `defineConfig(app => ...)`. Parse and trim
  `TIMELENS_ALLOWED_EMAIL_DOMAINS`, lower-case entries and include
  `domains: { allowed: domains }` only when nonempty. Set
  `approval: { required: true, authorize: { decide, list, filterList } }`.
  TimeLens requires the optional Admission 0.13.0 `onApprovedTransaction` callback on `approve` for new applicant grants.
  Write the company membership, profile, grant audit and revision with the supplied transaction
  so a failure rolls back the approval.
  Resolve `timelens.admission_rules` lazily and pass the package context,
  including `scope` and `trx`, to its `admissionAuthorize` methods. Only
  admitted active owners/admins in the requested company may manage eligible
  other accounts. Apply the list and decision rules in 09 §2.1.
- First setup is a trusted-operator flow. Run
  `node ace timelens:bootstrap-owner <email>` from the backend. The operator
  shares the printed single-use link privately. Acceptance confirms the email and attaches
  operator approval through `withInvitationEvidence`; it creates no company membership.
  The authenticated setup endpoint requires a verified, currently admitted
  account with operator approval and matching owner invitation evidence.
  Use `InstallationCompanyService` for discovery and the only company creation path.
  Inside the Account Kit transaction, after taking the SQLite writer lock,
  verify the sole identity, operator evidence and absence of companies and
  memberships again. Insert the company, call `memberships.createFirstMember({ scopeId, userId, trx })`,
  create the profile and revision, seed the common task types and record the
  setup event together. Reject subsequent claims and ambiguous installations
  as in 04. Setup fixes the company's currency, time zone and week start. No public first-claim endpoint or
  shared bootstrap password exists. Keep bootstrap possible without SMTP.
  The custom command checks for an existing company and uses
  `admission.eligibleDomain(email)` before calling
  `admission.operator.bootstrap({ email, role: 'owner' })`. The package
  atomically replaces the invitation and waiting approval for that email.
  Print the returned link only to the trusted terminal after Admission confirms
  the matching approval. If the result includes a `fault`, report a committed
  invitation with a failed follow-up and exit nonzero without reissuing.
  On `E_ADMISSION_BOOTSTRAP_APPROVAL_CHANGED`, print no link.
  `withInvitationEvidence` attaches the matching approval on acceptance.
  A lost or expired link can be replaced by rerunning the command for the
  same email before setup. If the account already accepted, direct it to
  sign in and complete setup. `admission.operator.cancelBootstrap({ email })` removes only the
  waiting approval.
  Expose `node ace timelens:bootstrap-owner <email> --cancel` to withdraw
  a still-waiting approval. The underlying link can remain usable in Account
  Kit, so refuse acceptance without a matching approval in 09. To change
  recipient cancel the waiting approval first. The unique operator decision
  in 03 guards concurrent commands even across different addresses. Inspect
  the committed state before repeating an interrupted command. If the
  recipient has already accepted, recover through that account. Recheck
  the domain at acceptance and setup. If configuration changed after
  acceptance, restore the eligible domain before resuming with that identity.
  Before changing a domain allowlist, verify it still admits the sole owner.
  At production startup report a configuration failure to the operator if
  the configured company’s sole owner is excluded. Keep upgrade and recovery
  commands available.
  The package's unrestricted bootstrap, invite, approve and grant commands are
  excluded above. No operator bootstrap is allowed after setup.
- Without mail, a trusted installation operator verifies the account holder
  out of band and runs `node ace timelens:reset-link <email>`. Allow only
  the accepted, eligible operator before setup or an active, verified,
  admitted member after setup. Refuse an unknown, suspended or anonymised
  identity. Use `accountKit.operator.resetLink({ email, deliver: 'print' })`.
  Deliver the single-use link privately and never log it. Keep the unguarded
  package reset command excluded. Recheck account eligibility when consuming a
  reset, without blocking ordinary mail-backed activation of pending applicants.
  A reset changes credentials only and never grants membership or ownership.
- `config/masquerade.ts` uses `store: async () => new LucidControlStore(db.connection())`,
  `durationSeconds: 900`, `maxDurationSeconds: 900`, `contextEnforcement: 'enforce'`
  and `retention: { days: 365 }`. Set `bar: false` to disable the default
  HTML bar because the TimeLens SPA renders its own banner. Define `permissions.canMasquerade` and
  `permissions.canUseRequest` as lazy callbacks resolving
  `timelens.masquerade_authority`, or register the same permissions with the native
  adapter as described in 09. Use read-only access. Recheck both identities and their
  active company memberships on each business request. Mode belongs to the actor account across sessions. Apply the route split and stop recovery in 09 §2.2.
- `config/origin_guard.ts` uses `defineConfig({ publicOrigin: publicOrigin.origin, allowedOrigins: corsOrigins, environment: originEnvironment })`.
  For unsafe requests accept an exact configured public or allowed origin.
  With missing or empty Origin require `Sec-Fetch-Site: same-origin`. Reject
  literal `null` and other origins even when fetch metadata says same-origin.
  Apply this policy to signed-out and signed-in traffic alike. Map the
  package refusal to `403 E_ORIGIN_GUARD_REJECTED` in the common API envelope
  before the package's default response handler runs.
- `config/password_confirmations.ts` uses `defineConfig` with an `authorize` callback
  that lazily resolves `timelens.password_confirmation_rules` and delegates to
  `authorizePasswordConfirmation`. See 09 for scope and intent binding.
- `config/limiter.ts` uses `@adonisjs/limiter` `defineConfig` with
  `default: 'database', stores: { database: stores.database({ tableName: 'rate_limits' }) }`
  and augments `LimitersList` with `InferLimiters<typeof limiterConfig>`. Keep the
  rate-limits migration in 03. The Account Kit resolves this manager.
- `config/backup.ts` uses the SQLite backup package's `defineConfig` with
  `directory: env.get('TIMELENS_BACKUP_DIR')` and
  `keep: env.get('TIMELENS_BACKUP_KEEP') ?? 48` when a directory is configured.

---

### 4.7 Session and browser request security

- Use Origin Guard for CSRF protection. In `config/shield.ts` set `csrf.enabled`
  and `csrf.enableXsrfCookie` to `false`. Preserve Shield's CSP, HSTS, frame
  and content-type protections. Keep security headers on static responses
  and middleware refusals too.
- Serve the SPA and API from one origin. Resolve the public origin from
  `TIMELENS_PUBLIC_URL` or `APP_URL` with the package helpers. Use one parsed
  allowlist for Origin Guard and credentialed CORS. Require HTTPS in production.
  Add lane origins only in development. Allow the application headers
  `Content-Type`, `X-Masquerade-Context`, `X-Account-Operation-Id`,
  `Idempotency-Key`, `X-Replay-Only` and `X-Password-Confirmation` on permitted preflights. Never trust a request's Host
  header to establish the allowed origin.
- Apply session middleware before Shield and authentication on API routes.
  Keep SPA fallback, static files and readiness stateless. Regenerate the
  session at authentication changes. Refresh the uncached bootstrap state
  before further authenticated writes. Check the observed masquerade context
  independently of origin. Keep credentials and action links out of logs.
- For credentials and bearer tokens, pass `{ data: requestData(request, request.body()) }`
  to `request.validateUsing`. Preserve route parameters and headers separately
  and reject collisions with body keys. Refuse attempts to supply a credential
  or token by query string.

## 5. Transactional request deduplication

Use `@kevinjohn/adonisjs-request-deduplication` for the actions in 04 §1.1.
Like CapacityLens, call `requestDeduplicator.executeIn(trx, operation, input)`.
The package owns `request_receipts`, canonical hashing, reservation, conflict
detection and replay. Use its `replayed` flag to distinguish fresh work.
Keep one receipt store. Product version checks protect against stale edits
and billing previews establish which work was reviewed.
Package-owned invitation, admission and account lifecycle operations retain
their own transactions. Never nest Account Kit transactions.

- In `start/startup_checks.ts` call
  `requestDeduplicator.assertSupportedConnection(db.connection())` before
  serving requests. Repeat for a reopened connection. Use the single SQLite
  writer in §4.1. Enable this check with the first protected operation in 0.5.
- Use the transaction and real Kit context from `withActor` for all product
  writes, including cross-user operations. Account Kit’s SQLite writer lock
  and retry rules protect the transaction. Pass the same `trx` to Access
  Control and product queries. Capture events during the transaction and
  publish revision notifications only after commit, for fresh writes.
- Require `X-Account-Operation-Id` and `Idempotency-Key` on protected commands.
  Return 422 if either or both are missing. Map them in that order to
  `requestIdentity: { commandId, requestKey }`. For an explicit retry of an
  uncertain outcome, retain both keys and the exact payload. Add `X-Replay-Only: 1`
  outside the receipt hash. Refuse other flag values. In the fresh branch
  refuse a replay-only request with `409 E_REPLAY_UNAVAILABLE` before proof
  consumption or mutation. Roll back the reservation. See 04 §1.1.
- Keep one typed map in the backend operation service for both `executeIn` and
  the privacy purge in 12. Add names with their first caller. Use `create-entry`
  for entry creation including create-with-start, `start-timer` for start,
  resume and switch, `stop-timer` for stop, `issue-billing-batch` and
  `void-billing-batch` for billing, `transfer-ownership` and `anonymise-member`
  for the two identity operations. Preserve persisted names across upgrades.
  Pass the authenticated `actorId` as the account UUID string,
  authorised `scopeId` and validated `payload` including target IDs and
  expected versions. Pass any proof as opaque `authorization`, separate from
  the payload. Use `parseAuthorization` only on a fresh reservation.
- Billing issue binds the selected facts through `previewHash`.
  Recompute and compare those facts only on fresh execution in the transaction. Limit
  selections to 5,000 unique IDs and chunk SQL to at most 200 bind parameters.
  Supply a digest of the sorted validated IDs to the receipt payload along
  with the preview hash, reference and notes. Pass the original IDs to the
  fresh work closure. This keeps both receipt payload and result under the
  package’s 64 KiB defaults even at the 5,000-entry limit.
- `authorizeAccess` checks current admission, membership, viewing restrictions
  and the authority common to fresh work and replay. Enforce fresh-only role,
  target and assignment preconditions in `authorizeExecute`. Declare exactly one
  replay policy on each package operation. Use `authorizeReplay` to check
  access to the saved result IDs before reprojecting them. For the minimal
  revision-only anonymisation result, use `replayVisibility: 'covered-by-access'`
  only when the current access check is sufficient. `authorizeExecute`
  checks fresh-write conditions and consumes any required password proof
  through the real Kit context in the same transaction. A replay does not
  consume proof or emit an event. Store bounded IDs, versions and outcomes.
  Reproject fields using current permissions before returning a result.
- Map `E_DUPLICATE_REQUEST_CONFLICT` to `409 E_IDEMPOTENCY_CONFLICT`,
  `E_DUPLICATE_REQUEST_IN_PROGRESS` to its 409 response, and
  `E_INVALID_COMMAND_VALUE` to `400 E_INVALID_COMMAND_VALUE`. Preserve
  unexpected failures. Never perform network calls or emit SSE in a
  retryable transaction callback.
- From 0.5, have the web maintenance provider run
  `requestDeduplicator.pruneReceipts(db.connection(), { olderThan })`
  outside request transactions at web startup and hourly. Set `olderThan` to
  24 hours before the pass. The package removes completed receipts updated
  strictly before the cutoff and preserves pending receipts. Report failures
  and retry on the next pass. Avoid overlapping runs and await active work on
  shutdown before closing SQLite. An unmarked command with pruned keys can execute again.
- Unsafe effective-guard requests carry `X-Masquerade-Context` even when
  idle. After a conflict refresh context and require explicit user retry.
  Normal JSON bodies are limited to 1 MiB.

## 6. Exact `apps/backend/start/env.ts` & `assertProductionPosture()`

| Variable | Type | Default | Production Rule |
| --- | --- | --- | --- |
| `NODE_ENV` | `'development' \| 'production' \| 'test'` | Required | `'production'` |
| `SESSION_DRIVER` | Literal `database` | `database` | Required store, including tests |
| `PORT` | Integer | `8787` | Required |
| `HOST` | Host string | `127.0.0.1` | Keep the native service on loopback behind the local TLS proxy |
| `LOG_LEVEL` | Pino level enum | `'info'` | Allowed |
| `APP_KEY` | Secret (`>= 32` chars) | Required | Required |
| `APP_URL` | URL (`tld: false`) | Required | Must start with `https://` |
| `TIMELENS_PUBLIC_URL` | Optional URL | — | Must start with `https://` when set |
| `TIMELENS_DB` | Optional path | `tmp/db.sqlite3` | `/data/timelens.db` in the native service |
| `TIMELENS_DB_CLIENT` | Optional `'sqlite'` | `'sqlite'` | Reject any other value |
| `TIMELENS_BACKUP_DIR` | Optional path | Scheduled backups disabled if empty | Require private writable `/backups` in the native service |
| `TIMELENS_BACKUP_KEEP` | Int `1..10000` | `48` | Allowed |
| `TIMELENS_TRUST_PROXY_HEADERS` | Off, loopback or explicit IP/CIDR list | `0` (off) | `1` (loopback only) in the supplied native service |
| `TIMELENS_CORS_ORIGIN` | Optional CSV origins | Empty | Explicit HTTPS origins only |
| `TIMELENS_RATE_LIMIT` | Int `0..1000000` | `300` | **Must be `1..1000000`** (`0` refused!) |
| `TIMELENS_ALLOW_OPEN_SIGN_UP` | Optional boolean | `false` | Allowed |
| `TIMELENS_ALLOWED_EMAIL_DOMAINS` | Optional CSV | Empty | Allowed |
| `TIMELENS_MAIL_HOST/PORT/USER/PASSWORD/FROM` | Optional SMTP | Unconfigured | Allowed |
| `TIMELENS_AUDIT_RETENTION_DAYS` | Int `30..3650` | `365` | Allowed |
| `TIMELENS_LOG` | Optional `'0' \| '1'` | `'0'` | Allowed |
| `TIMELENS_ALLOW_RESET` | Optional boolean | `false` | **REFUSED in production** |
| `TIMELENS_FIXED_TODAY` | Optional ISO `YYYY-MM-DD` | — | **REFUSED in production** |
| `TIMELENS_FIXED_NOW` | Optional ISO UTC timestamp | — | **REFUSED in production** |
| `TIMELENS_DEV_WEB_ORIGINS` | Optional CSV | — | Ignored outside development |

Use `config/app.ts` to disable method spoofing and enable generated request IDs.
Call `configureNodeServer` on the Node HTTP server created by the Ignitor start
callback. The preload only defines the helper. Apply the limits and request ID
handling in 09 to every HTTP entry point.

Validate `TIMELENS_TRUST_PROXY_HEADERS` before listening. Map unset, empty, `0` and `false` to `off`, and `1` and `true` to `loopback`. Pass other settings to Origin Guard’s `parseProxyTrust(value, key)`. Reject its parsed `private` result, including whitespace variants. Allow only `off`, `loopback` or explicit IP addresses and bounded CIDRs. Use `createTrustProxy(setting)` for AdonisJS `trustProxy`. Reject malformed, wildcard and all-peer ranges. Do not install a second parser.
The local proxy terminates TLS and overwrites forwarded headers. Ignore forwarded
addresses and protocols from untrusted peers. Exercise the native configuration
through the proxy and directly as described in 06.
