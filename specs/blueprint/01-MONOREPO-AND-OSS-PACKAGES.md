# 01 — Monorepo, Tooling & Exact `oss-adonisjs-*` Configuration Blueprint

Use the manifests and code below as the final configuration. Activate scripts and files at the phases specified in 07. Preserve provider and middleware order, package versions, and config keys. The port manifest in 09 identifies the required supporting files.

---

## 1. Exact Workspace Manifests

### 1.1 `.nvmrc`
```text
24.11.1
```

### 1.2 `pnpm-workspace.yaml`
```yaml
packages:
  - apps/*
  - packages/*
  - specs/docs

engineStrict: true
injectWorkspacePackages: true
syncInjectedDepsAfterScripts:
  - build
autoInstallPeers: false
resolvePeersFromWorkspaceRoot: false
dedupePeerDependents: false
allowBuilds:
  '@swc/core': true
  better-sqlite3: true
  esbuild: true
  simple-git-hooks: false
minimumReleaseAgeExclude:
  - '@kevinjohn/*'
```

The allowlist enables the native SQLite and build tool lifecycle scripts with pnpm 11.
The release-age exception covers the pinned GitHub release assets. The
CapacityLens lockfile records tarballs and integrity values for the nine shared packages. Verify the Audit Log and Lucid Soft Delete artefacts independently.
The release tags in the sibling package repositories define the peer contracts,
including Account Kit 0.17.6 for Access Control, Admission, password confirmation
and Masquerade. Verify all 11 resolved versions and peer compatibility in the
new lockfile before freezing it. Commit the generated
`pnpm-lock.yaml` and use `pnpm install --frozen-lockfile` in CI. The docs workspace owns
its Astro dependencies and scripts. SQLite is the sole database for development, tests and production. Run one application process against the database.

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
  "devEngines": {
    "runtime": {
      "name": "node",
      "version": "^24.11.1",
      "onFail": "download"
    }
  },
  "packageManager": "pnpm@11.29.1",
  "scripts": {
    "prepare": "simple-git-hooks",
    "paraglide:compile": "pnpm --dir apps/frontend paraglide:compile",
    "dev": "node scripts/dev/with-lane.mjs node scripts/dev/dev-fullstack.mjs",
    "dev:web": "node scripts/dev/with-lane.mjs pnpm --dir apps/frontend dev",
    "dev:demo": "node scripts/dev/with-lane.mjs node scripts/dev/dev-demo.mjs",
    "lanes": "node scripts/dev/lanes.mjs",
    "build": "pnpm --filter @timelens/shared build && pnpm --dir apps/backend codegen && pnpm --dir apps/backend typecheck:client && pnpm --dir apps/frontend build && node scripts/build/sync-adonisjs-public.mjs && pnpm --dir apps/backend build && pnpm run check:bundle",
    "check:bundle": "node scripts/build/check-bundle-budget.mjs",
    "check:ui": "node scripts/maintenance/check-ui-primitives.mjs",
    "ui:registry": "node scripts/maintenance/ui-registry.mjs",
    "policy:terminology": "check-terminology",
    "policy:conventions": "check-conventions",
    "policy:dco:test": "node --test scripts/maintenance/check-dco.test.mjs",
    "packaging:release:test": "node --test packaging/release/release-files.test.mjs scripts/release/build-release-archive.test.mjs",
    "check:push": "pnpm run check:ui && pnpm run policy:terminology && pnpm run policy:conventions && pnpm run format:check && pnpm run typecheck && pnpm run lint",
    "check:changed": "node scripts/dev/with-lane.mjs node scripts/ci/check-changed.mjs",
    "lint": "turbo lint && eslint --config eslint.config.js scripts e2e packages/tooling packages/shared/src packages/shared/tests --max-warnings 0 apps/backend/scripts/e2e_server.mjs",
    "lint:staged": "pnpm run paraglide:compile && lint-staged",
    "typecheck": "turbo typecheck && tsc -p e2e/tsconfig.json --noEmit",
    "format": "prettier --write .",
    "format:check": "git ls-files -z --cached --others --exclude-standard | xargs -0 prettier --check --ignore-unknown --no-error-on-unmatched-pattern",
    "test": "node scripts/dev/with-lane.mjs turbo test",
    "e2e": "node scripts/dev/with-lane.mjs playwright test -c e2e/playwright.config.ts",
    "e2e:journey": "node scripts/dev/with-lane.mjs playwright test -c e2e/playwright.config.ts --project chromium --grep @journey",
    "e2e:webkit": "node scripts/dev/with-lane.mjs node scripts/e2e/run-preset.mjs webkit",
    "e2e:firefox": "node scripts/dev/with-lane.mjs node scripts/e2e/run-preset.mjs firefox",
    "docs:dev": "node scripts/dev/with-lane.mjs pnpm --dir specs/docs dev",
    "docs:build": "pnpm --dir specs/docs build && node scripts/docs/check-docs-navigation.mjs",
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
    "@axe-core/playwright": "^4.14.0",
    "@eslint/js": "^10.0.1",
    "@kevinjohn/adonisjs-code-conventions": "github:Kevinjohn/oss-adonisjs-code-conventions#a86780b2d60e16f902fb3891c608e07de869cb39",
    "@playwright/test": "^1.64.1",
    "@types/node": "^24.19.2",
    "@types/react": "^19.3.0",
    "@types/react-dom": "^19.3.0",
    "eslint": "^10.17.0",
    "eslint-plugin-react-hooks": "^7.1.1",
    "eslint-plugin-react-refresh": "^0.5.7",
    "eslint-plugin-unicorn": "64.0.0",
    "globals": "~17.13.0",
    "jsdom": "^29.1.1",
    "lint-staged": "^17.6.0",
    "playwright-core": "^1.64.1",
    "prettier": "^3.10.3",
    "simple-git-hooks": "^2.14.0",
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
workspace's package scripts and tsconfig before invoking it. PR 0.1 establishes the
shared build and exported domain contracts used by the backend. PR 0.2 adds
backend code generation and client type checking before frontend checks land.

The frontend Vite config sets `root` to `apps/frontend` and `build.outDir` to
`../../dist`. Build from the repository root using the script above. The sync script
copies root `dist/` to `apps/backend/public/`. Adonis copies `public/**` into its
production build through `metaFiles`. The bundle checker reads root `dist/index.html`,
measures the entry JavaScript and all initial linked CSS, and enforces the budgets in 06.
The native release contains the built backend and its production dependencies.

Enable Turbo tasks for a named workspace only once that workspace exists. Keep lane variables in the test environment and never cache test runs. The backend link alone does not establish a Turbo dependency. Require the registry and client type check before frontend tasks. Use an explicit development demo start instant and advance by elapsed time as in 06. Fixed values in tests may be stepped manually.

The backend codegen command boots the application in warmup mode. Wire the Ace
entry point to set warmup mode before importing `#start/env`. In warmup only, supply
missing development defaults for `NODE_ENV`, `HOST`, `PORT`, `LOG_LEVEL`, `APP_KEY`
(random 32-byte value) and `APP_URL` (loopback). Preserve explicit values and never
apply these defaults to a running production server. Build verification supplies a
valid HTTPS public origin when exercising production posture.

### 1.5 `apps/backend/package.json` (All 11 `oss-adonisjs-*` Packages Pinned)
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
    "@adonisjs/core": "^7.7.2",
    "@adonisjs/cors": "3.0.0",
    "@adonisjs/limiter": "3.0.1",
    "@adonisjs/lucid": "^22.5.1",
    "@adonisjs/mail": "10.4.1",
    "@adonisjs/session": "8.3.0",
    "@adonisjs/shield": "9.0.0",
    "@adonisjs/static": "2.0.1",
    "@kevinjohn/adonisjs-access-control": "https://github.com/Kevinjohn/oss-adonisjs-access-control/releases/download/v0.10.6/kevinjohn-adonisjs-access-control-0.10.6.tgz",
    "@kevinjohn/adonisjs-account-admission": "https://github.com/Kevinjohn/oss-adonisjs-account-admission/releases/download/v0.10.6/kevinjohn-adonisjs-account-admission-0.10.6.tgz",
    "@kevinjohn/adonisjs-account-kit": "https://github.com/Kevinjohn/oss-adonisjs-account-kit/releases/download/v0.17.6/kevinjohn-adonisjs-account-kit-0.17.6.tgz",
    "@kevinjohn/adonisjs-audit-log": "https://github.com/Kevinjohn/oss-adonisjs-audit-log/releases/download/v0.2.4/kevinjohn-adonisjs-audit-log-0.2.4.tgz",
    "@kevinjohn/adonisjs-confirm-action-with-password": "https://github.com/Kevinjohn/oss-adonisjs-confirm-action-with-password/releases/download/v0.13.3/kevinjohn-adonisjs-confirm-action-with-password-0.13.3.tgz",
    "@kevinjohn/adonisjs-lucid-checked-columns": "https://github.com/Kevinjohn/oss-adonisjs-lucid-checked-columns/releases/download/v0.7.6/kevinjohn-adonisjs-lucid-checked-columns-0.7.6.tgz",
    "@kevinjohn/adonisjs-lucid-soft-delete": "https://github.com/Kevinjohn/oss-adonisjs-lucid-soft-delete/releases/download/v0.9.6/kevinjohn-adonisjs-lucid-soft-delete-0.9.6.tgz",
    "@kevinjohn/adonisjs-masquerade": "https://github.com/Kevinjohn/oss-adonisjs-masquerade/releases/download/v0.13.6/kevinjohn-adonisjs-masquerade-0.13.6.tgz",
    "@kevinjohn/adonisjs-origin-guard": "https://github.com/Kevinjohn/oss-adonisjs-origin-guard/releases/download/v0.8.4/kevinjohn-adonisjs-origin-guard-0.8.4.tgz",
    "@kevinjohn/adonisjs-request-deduplication": "https://github.com/Kevinjohn/oss-adonisjs-duplicate-request-guard/releases/download/v0.11.3/kevinjohn-adonisjs-request-deduplication-0.11.3.tgz",
    "@kevinjohn/adonisjs-sqlite-backup": "https://github.com/Kevinjohn/oss-adonisjs-sqlite-backup/releases/download/v0.11.4/kevinjohn-adonisjs-sqlite-backup-0.11.4.tgz",
    "@timelens/shared": "workspace:*",
    "@tuyau/core": "1.3.0",
    "@vinejs/vine": "4.4.0",
    "better-sqlite3": "^13.2.0",
    "luxon": "^3.7.2",
    "proxy-addr": "^2.0.7",
    "reflect-metadata": "^0.2.2"
  },
  "devDependencies": {
    "@adonisjs/assembler": "^8.6.2",
    "@adonisjs/bodyparser": "11.0.5",
    "@adonisjs/eslint-config": "^3.1.0",
    "@adonisjs/logger": "7.1.1",
    "@adonisjs/prettier-config": "^1.5.0",
    "@adonisjs/tsconfig": "^2.0.0",
    "@japa/api-client": "3.2.1",
    "@japa/assert": "^4.2.0",
    "@japa/plugin-adonisjs": "^5.2.0",
    "@japa/runner": "^5.4.0",
    "@poppinss/ts-exec": "^1.5.2",
    "@timelens/tooling": "workspace:*",
    "@types/luxon": "^3.7.6",
    "@types/node": "^24.19.2",
    "@types/proxy-addr": "^2.0.3",
    "c8": "^12.0.0",
    "eslint": "^10.17.0",
    "hot-hook": "^1.0.0",
    "pino-pretty": "^13.2.0",
    "prettier": "^3.10.3",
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
    "paraglide:compile": "paraglide-js compile --project ./project.inlang --outdir ./src/paraglide --strategy globalVariable baseLocale --output-structure locale-modules",
    "dev": "pnpm run paraglide:compile && vite",
    "build": "pnpm run paraglide:compile && tsc -b tsconfig.build.json && vite build",
    "test": "pnpm run paraglide:compile && vitest run",
    "lint": "pnpm run paraglide:compile && eslint src vite.config.ts --max-warnings 0",
    "typecheck": "pnpm run paraglide:compile && tsc -b tsconfig.app.json tsconfig.node.json",
    "format": "prettier --write ."
  },
  "devDependencies": {
    "@inlang/paraglide-js": "^2.29.3",
    "@inlang/plugin-m-function-matcher": "2.4.3",
    "@inlang/plugin-message-format": "4.5.6",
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

`conventions.config.json` at PR 0.1. Leave `entries` empty until the backend exists. At PR 0.2 set it to `[{"entry":1,"item":"TST-15","path":"apps/backend/.env.test"}]`, referencing decision 1 under the framework departures heading in 00. Commit a test-only `apps/backend/.env.test` containing `SESSION_DRIVER=database`, exempt that file from the environment ignore pattern and keep credentials out of it. Use the same database-backed session configuration in every environment. Reject other session drivers.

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
  For `invitationProvision`, use the singleton `timelens.invitation_link_capture` with
  AsyncLocalStorage. Invitation issuance and rotation run inside its `capture` method,
  returning the link once to the authorised caller. The callback records only into that
  request's active slot. If no slot exists, warn without the URL. Operator bootstrap prints
  its secret link to the trusted terminal and requires no SMTP.
- Register users, authorization and invitation callbacks through the provider in 09.
  Register `onLifecycleNotification` with `fromAccountKitLifecycle` from
  `@kevinjohn/adonisjs-audit-log/adapters`. Dynamically import
  `@kevinjohn/adonisjs-audit-log/services/main` inside the callback, then record the
  mapped account event after commit. This account-wide notification has no company scope. A notification failure is observable and does not roll back the committed account change. Never import the service at config module scope.

### 4.6 Admission, masquerade, origin, password confirmation and backups

- `config/admission.ts` uses `defineConfig(app => ...)`. Parse and trim
  `TIMELENS_ALLOWED_EMAIL_DOMAINS`, lower-case entries and include
  `domains: { allowed: domains }` only when nonempty. Set
  `approval: { required: true, authorize: { decide, list } }`; both callbacks lazily
  resolve `timelens.admission_rules` and delegate to its `admissionAuthorize` methods.
  Use the supplied transaction for membership checks. Only admitted active owners/admins
  may manage eligible other accounts. Listing is allowed only for a company-wide approver.
- First setup is a trusted-operator flow. Run
  `node ace timelens:bootstrap-owner <email>` from the backend. The operator
  shares the printed single-use link privately. Acceptance confirms the email and attaches
  operator approval through `withInvitationEvidence`; it creates no company membership.
  The authenticated setup endpoint requires a verified, currently admitted
  account with operator approval and matching owner invitation evidence.
  In one Account Kit transaction, recheck those facts and the absence of a
  company, insert the company, call `memberships.createFirstMember({ scopeId, userId, trx })`,
  create the profile and seed default task types. The SQLite writer lock and a unique singleton installation key
  make the first claim exclusive. Reject subsequent claims. Setup also fixes
  the company's timezone and week start. No public first-claim endpoint or
  shared bootstrap password exists. Keep bootstrap possible without SMTP.
  The custom command checks for an existing company and uses
  `admission.eligibleDomain(email)` before calling
  `admission.operator.bootstrap({ email, role: 'owner' })`. The package
  atomically replaces the invitation and waiting approval for that email.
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
  and `retention: { days: 365 }`. Define `permissions.canMasquerade` and
  `permissions.canUseRequest` as lazy callbacks resolving
  `timelens.masquerade_authority`, or register the same permissions with the native
  adapter as described in 09. Use read-only access. Recheck both identities and their
  active company memberships on each business request. Mode belongs to the actor account across sessions. Apply the route split and stop recovery in 09 §2.2.
- `config/origin_guard.ts` uses `defineConfig({ publicOrigin: publicOrigin.origin, allowedOrigins: corsOrigins, environment: originEnvironment })`.
  For unsafe requests accept an exact configured public or allowed origin.
  With missing or empty Origin require `Sec-Fetch-Site: same-origin`. Reject
  literal `null` and other origins even when fetch metadata says same-origin.
  Require the Shield token independently for every unsafe browser request.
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

- Enable Shield CSRF for POST, PUT, PATCH and DELETE. Apply session middleware before Shield to the API, including public account routes. Exclude stateless readiness and static files from session and CSRF processing. Keep the remaining security headers on these responses. A fresh `GET /api/v1/bootstrap` returns the current `request.csrfToken` in an uncached JSON response, including when signed out. The browser sends `X-CSRF-Token` on unsafe requests. The session cookie stays HTTP-only. Regenerate the session and CSRF secret across authentication changes and refresh bootstrap before further writes. Map a missing or invalid token to `403 E_BAD_CSRF_TOKEN` without echoing it.
- Serve the SPA and API from the same origin. Allow the configured development origin explicitly if using separate servers. Permit only listed credentialed CORS origins and required request headers. Keep readiness stateless and exclude secrets and links from logs. Origin Guard and the route's authentication, admission and permission checks still apply.

## 5. Transactional request deduplication

Use `requestDeduplicator.executeIn(trx, operation, input)` for entry creation,
timer start/switch/stop, billing issue and void, ownership transfer and member
anonymisation. Other product edits use `expectedVersion` in the update
predicate and refetch after an uncertain response. Package-owned invitation,
admission and account lifecycle operations retain their own transactions.
Never nest Account Kit transactions.

- Use the transaction and real Kit context from `withActor` for all product
  writes, including cross-user operations. The package's SQLite writer lock
  and retry rules protect the transaction. Pass the same `trx` to Access
  Control and product queries. Capture events during the transaction and
  publish revision notifications only after commit, for fresh writes.
- Accept `X-Account-Operation-Id` and `Idempotency-Key` as a pair. Mint two UUIDs
  if neither is supplied; reject a partial pair. Clients retain both and the
  exact payload across retries. Server-minted keys cannot protect a later request.
- Derive actor and scope from verified access. Bind the route operation and
  validated payload, including target IDs and expected versions, to the
  receipt. Billing issue binds the selected facts through `previewHash`.
  Recompute and compare the selected facts inside the transaction. Limit
  selections to 5,000 unique IDs and chunk SQL to at most 200 bind parameters.
  Supply a digest of the sorted validated IDs to the receipt payload along
  with the preview hash, reference and notes. Pass the original IDs to the
  fresh work closure. This keeps both receipt payload and result under the
  package’s 64 KiB defaults even at the 5,000-entry limit.
- `authorizeAccess` checks current membership, role, resource access and
  masquerade restrictions before reservation or replay. Declare exactly one
  replay policy on each package operation. Use `authorizeReplay` to check
  access to the saved result IDs before reprojecting them. For the minimal
  revision-only anonymisation result, use `replayVisibility: 'covered-by-access'`
  only when the current access check is sufficient. `authorizeExecute`
  checks fresh-write conditions and consumes any required password proof
  through the real Kit context in the same transaction. A replay does not
  consume proof or emit an event. Store bounded IDs, versions and outcomes;
  reproject fields using current permissions before returning a result.
- Map `E_DUPLICATE_REQUEST_CONFLICT` to `409 E_IDEMPOTENCY_CONFLICT`,
  `E_DUPLICATE_REQUEST_IN_PROGRESS` to its 409 response, and
  `E_INVALID_COMMAND_VALUE` to `400 E_INVALID_COMMAND_VALUE`. Preserve
  unexpected failures. Never perform network calls or emit SSE in a
  retryable transaction callback.
- Unsafe effective-guard requests carry `X-Masquerade-Context` even when
  idle. After a conflict refresh context and require explicit user retry.
  Normal JSON bodies are limited to 1 MiB.

## 6. Exact `apps/backend/start/env.ts` & `assertProductionPosture()`

| Variable | Type | Default | Production Rule |
| --- | --- | --- | --- |
| `NODE_ENV` | `'development' \| 'production' \| 'test'` | Required | `'production'` |
| `SESSION_DRIVER` | Literal `database` | `database` | Required store, including tests |
| `PORT` | Integer | `8787` | Required |
| `HOST` | Host string | `127.0.0.1` | `0.0.0.0` in the native service |
| `LOG_LEVEL` | Pino level enum | `'info'` | Allowed |
| `APP_KEY` | Secret (`>= 32` chars) | Required | Required |
| `APP_URL` | URL (`tld: false`) | Required | Must start with `https://` |
| `TIMELENS_PUBLIC_URL` | Optional URL | — | Must start with `https://` when set |
| `TIMELENS_DB` | Optional path | `tmp/db.sqlite3` | `/data/timelens.db` in the native service |
| `TIMELENS_DB_CLIENT` | Optional `'sqlite'` | `'sqlite'` | Reject any other value |
| `TIMELENS_BACKUP_DIR` | Optional path | Scheduled backups disabled if empty | Require private writable `/backups` in the native service |
| `TIMELENS_BACKUP_KEEP` | Int `1..10000` | `48` | Allowed |
| `TIMELENS_TRUST_PROXY_HEADERS` | `proxy-addr` spec | `false` by default, list trusted proxy addresses explicitly | Allowed |
| `TIMELENS_CORS_ORIGIN` | Optional CSV origins | Empty | Allowed |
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
