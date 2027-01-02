# 07 — Delivery sequence for the first beta

The first five changes end with a colleague recording time on a real project. Add further workflows to that working installation. The 21 PRs below are review boundaries. Follow their dependencies, including the first consumer of each migration, route and check. Independent checks and preparation can run in parallel. Milestone versions label candidates and confer no publication authority.

## Starting decisions and parallel work

**Start 0.1 independently.** CapacityLens [#3017](https://github.com/Kevinjohn/capacitylens/pull/3017) merged the seven package updates. Follow the [COE sequence](../LENS-COE-PLAN.md#cross-repository-sequence) for its open authority, invitation and HTTP checks. Reuse relevant evidence without waiting for issue closure. TimeLens must prove its own installed behaviour, including real Soft Delete composition at 0.2.

| When | Smallest TimeLens decision |
| --- | --- |
| Before 0.1 | Use the [recorded inputs](../LENS-COE-PLAN.md#before-starting-timelens) and the pinned source in 09. Recheck relevant drift only. |
| 0.1 | Adapt the needed helpers locally. Prove a backend-free build without a tooling release or sibling checkout. |
| 0.2–0.3 | Use Core Body Parser and the published account set. Use [10](./10-OSS-ADOPTION.md) to select one scope guard and use Kit’s manual delivery without SMTP. Require isolation and a real Soft Delete lifecycle before accepting persistence. Use Origin Guard for proxy parsing and matching. Retain strict local conversion for non-null flags. |
| 0.4–0.5 | Verify the selected guard on the actual models and finish the saved-time journey. Reconsider shared code only against real maintenance cost. |
| 1.1–1.4 | Use Admission’s existing batched list. Require measured query cost before adding other bulk reads. Use Masquerade’s configured runtime in the maintenance loop. Prove transactional approval and one CSV writer at the first audit download. |
| 2.1–4.4 | Reuse the writer and verify accounting, privacy, journeys, archives and documentation. No CapacityLens migration, shared platform, intake work or package 1.0 release is required. |

## How to execute a change

- Give each assignment one observable result, the affected modules, exclusions and evidence that ends it. Split a large review boundary into smaller tasks where useful, keeping a transaction and its failure cases together. For 0.2, establish boot and migration, verify isolation, then prove sole owner, first company and colleague admission with their interruption cases. Keep the complete checks below.
- Implement one supported path. Stop when the consumer succeeds and relevant refusals and recovery work. Report unrelated findings separately. An optional package release alone creates no adoption task.
- Start from the agreed base with the Node baseline and pnpm pin in [01](./01-MONOREPO-AND-OSS-PACKAGES.md) and `COREPACK_ENABLE_DOWNLOAD_PROMPT=0`. Use a focused branch, for example `feat/pr-0-5-day-entries`. Keep the worktree and unrelated changes intact.
- Read [00](./00-INDEX-AND-RULES.md) and the owning references. Pair 04 with 11 for every route, 05 with 08 for UI and 06 with each change’s evidence. Follow the [COE execution order](../LENS-COE-PLAN.md#execution-order) and consult the CapacityLens source inventory in 09 §1 when porting. Verify package use against 10.
- Run `pnpm install` and review the lockfile when dependencies change. Check `pnpm peers check --lockfile-only` against the strict workspace settings. Verify reproducibility with `pnpm install --frozen-lockfile` in a clean checkout. Use the available checks below and the relevant consumer tests. Treat missing required suites and skipped journeys as missing evidence.
- Use signed-off commits, a reviewed pull request and the tested commit ID. Report unresolved risks and any discrepancy with the target. Obtain explicit consent before merging. Do not tag or publish a milestone as part of implementation.

### Checks as the workspace grows

| From | Checks to activate and retain |
| --- | --- |
| 0.1 | `pnpm run policy:terminology`, `pnpm run policy:conventions`, `pnpm run policy:dco:test`, `pnpm run format:check`, `pnpm run lint`, `pnpm run typecheck`, `node --test packages/tooling/*.test.mjs`, `pnpm run paraglide:compile`, `pnpm --filter @timelens/shared build` and `pnpm --filter @timelens/shared test`. Compile i18n before shared and build both before checking consumers. |
| 0.2 | Migrate a disposable database, run `pnpm --dir apps/backend exec node ace schema:generate` and check the committed schema matches. Run `pnpm --dir apps/backend codegen`, then `pnpm --dir apps/backend typecheck:client`, `pnpm --dir apps/backend test` and `pnpm --dir apps/backend build`. Keep the registry generation and consumer checks on route changes. Add `pnpm run check:deps` and SQLite CI. |
| 0.3 | `pnpm run build` from a clean checkout includes translated frontend, registry checks, production asset sync, server build and bundle budgets. Run frontend tests, `pnpm run check:ui`, `pnpm run check:push` and the applicable static and app gates after generation. |
| 0.5 | Add `pnpm run e2e:journey --list` and real Chromium journeys on isolated storage. Extend the expected list with each feature. |
| 1.3 | Add `pnpm run docs:build` and navigation checks. Keep `pnpm run gate:static` and `pnpm run gate` aligned with the active workspaces. |
| 4.1–4.4 | Add the browser matrix, then `pnpm run packaging:release:test`, then `pnpm run docs:stories:check`. Run `pnpm run gate:all` when all its inputs exist. |

01 shows the final manifests. Enable commands, paths, CI jobs and hooks when their inputs exist. Use the validation and fallback rules in 06 §5.3. No phase depends on a later migration, a fabricated response, a dormant command or tests for a future screen.

## Milestone 0 — First saved time · 0.1.0-alpha.1

### PR 0.1 — Workspace, checks and shared essentials

- Establish licensing, README, Node pin, workspace, root, tooling, i18n and shared manifests, TypeScript, Turbo, formatting, lint and the tooling helpers. Copy the two marked seeds from 00. Start with an empty list of checker exceptions and `scripts/maintenance/dco-ratifications.json` containing `{}`. Start the applicable validation, static analysis and DCO range checks.
- Keep the Node assertion, port and process helpers in `packages/tooling` with testable claim ownership. Supply local paths, command names, environment keys and non-overlapping ranges from the launchers. Exercise a clean checkout without backend imports, concurrent lanes and failure cleanup.
- Create the English catalogue with the first loading and no-script messages. Check typed message and locale exports. Derive the supported company language from the generated runtime. Build the shared role and permission helpers and date conventions in 02. Add other pure calculations with their first consumers. Verify the convention checker, a rejected compound and a missing sign-off on isolated fixtures. Do not create a shared HTTP interface library.

### PR 0.2 — Trusted setup, sign-in and invitation API

- Use 01, 03, 04 §4 and 09 §2. Add the backend, boot entries, providers and package migrations, `001–027` inclusive. Verify the twelve planned artefacts in 10 including the Scoped Models candidate, bundled SQLite version and backup path. Check the resolved dependency graph and boot the installed providers with the composed models in 03. Confirm one runtime instance each of Account Kit, Lucid and Lucid Soft Delete. Enable generated schemas, strict columns and company-scoped models. Port the HTTP server wiring and migration checks from 09. Activate the scoped TST-15 entry and tracked test environment. Check public readiness without creating a session and fail-closed production boot.
- Choose the implementation in 03 against the 06 test-only generated model. Test unpatched Scoped Models 0.1.4 first. Remove its pin if the local guard is necessary. Require clean peers and a real composed lifecycle. Use Kit 0.19.0 manual send and resend only when SMTP is unconfigured. Verify lost-link recovery, rotation, secrecy and simultaneous issuers with no SMTP.
- Deliver operator bootstrap, the guarded no-mail reset command, the first-company transaction through `InstallationCompanyService` with five common tasks, real sessions, Origin Guard, account gates, scoped membership, invitations, audit recording and revision writes. Keep public applications disabled until 1.4.
- Exercise competing operators, interrupted and repeated setup, no-mail links, revoked inviter authority, rollback, scoped foreign keys and package session revocation. Use two companies below the installation boundary to verify scoped and unscoped queries. Test `app:upgrade` on fresh and older files, startup refusal on pending migrations and a separate restore target. Exercise actual HTTP requests, including request IDs, body-only credentials, origin refusals and stateless readiness.

### PR 0.3 — Shell, account and invitation UI

- Build the SPA, generated API access, browser and server rendering of the shared English messages, theme, primitive registry, navigation and identity reset. Deliver the operator link, sign-in, setup, account recovery and invitation screens. Hide unimplemented destinations. Start the full-stack launcher, build and UI checks from 01 and 09.
- Check keyboard and narrow layouts, link cleanup, re-entry after interrupted setup, identity changes during requests and the production backend serving built assets. Check the shared shell breakpoints and theme defaults, record initial JS and CSS sizes and verify the entry limits. Prove a locally modified primitive fails its check.

### PR 0.4 — Create a real project

- Add `028–031`, catalogue API and UI, client, task type, project, project tasks, assignments and `member-options?purpose=assignment`. Copy the common tasks and support active, assigned and archived views. Validate model and budget pairs and rate settings with 02. Keep project usage out of the response until time exists.
- Exercise owner and manager projections, assignment filtering, historical identifiers, stale edits, cross-scope references and installed soft deletion of the three catalogue models. Create a client and project using the running UI.

### PR 0.5 — Day entries and recovery

- Add `032–033` for weeks and entries. Implement the Day editor, manual duration parsing, rates and snapshots, history latch, versioned edit, delete, Undo and Deleted entries. Use Request Deduplication for creation and enable its connection check, maintenance provider and receipt tests in 01 and 06. Omit timers and billing actions until their owning PRs. Keep the existing schema free of batch references until 3.2.
- Introduce the isolated browser server, Chromium config and first journey files. Starting from a fresh database, accept the operator link, create a company and an `all_members` project with an active task, invite a colleague, accept in a second context and log `1:30`. Verify an unassigned `assigned_only` project is unavailable. Reload and verify 90 confirmed minutes. Edit, delete and restore the row. Check a lost acknowledgement and a marked retry in the browser as well as `idempotency_concurrency.spec.ts`. Exercise missing keys and a retry after deletion. Verify the launcher leaves an unrelated database intact.

## Milestone 1 — Tracking and team access · 0.1.0-alpha.2

### PR 1.1 — Persistent timer

- Add start, resume, switch and stop across Day and the shell. Use the single-running index, server clock, linked entry versions, stop normalisation and paired receipts. Integrate with archive, assignment loss, suspension and deletion.
- Run `timer_concurrency.spec.ts`, `timer_invariants.spec.ts` and the timer journey. Check overnight cap, stale stop, rollback, reload and a second member’s independent timer.

### PR 1.2 — Week Grid and cross-tab refresh

- Deliver the grid, shortcuts, multi-entry popovers, copied blank rows, cell drafts and confirmed totals. Add authenticated revision events, connection cleanup, focus and fallback refetch as in 04–05.
- Exercise week and draft stability during resize, Sunday start, duplicate submission, distinct zero inputs, sibling success and failure, multiple Undos, identity switch and reconnect. Verify real cross-tab timer and entry updates through a local instance of the supported proxy. Test the installed proxy configuration in 4.2. A change to another person’s time must leave a pending draft intact.

### PR 1.3 — Tracking demo and documentation foundation

- Add `demo:prepare`, `demo:seed` and the isolated `pnpm run dev:demo` launcher. Use the tracking subset of 06 §4, with no future approval or billing history. Verify arithmetic, repeatability, the advancing clock and refusal of operator storage.
- Add the Starlight scaffold under `specs/docs`, its root dependencies and scripts, an introduction, screenshot zoom and navigation checks. Enable the docs CI checks. PR builds cannot deploy.

### PR 1.4 — Account administration and support

- Add the isolated test mailbox, optional registration and live eligibility checks first. Implement explicit applications and the single approval transaction in 09. Recover existing missing grants separately. Complete membership and profile management, credential changes, settings, invitations, ownership transfer and direct password confirmation. Then add View as member, pruning, diagnostics, dismissals, orientation and audit list/CSV.
- Exercise `ownership_concurrency.spec.ts`, `masquerade_concurrency.spec.ts` and `access_invariants.spec.ts`. Verify sole ownership, expired and reused proofs, persistent guidance after interrupted sign-out or transfer, permission loss, approval interruptions, sensitive reads and recovery from viewing. Require full grant rollback, inert bootstrap, identity-wide revocation checks and the 06 recovery cases. Qualify one server writer against 02 and 10 before the first audit download. Use the local encoder until a published writer preserves both numeric and text fixtures.

## Milestone 2 — Budget visibility and review · 0.1.0-alpha.3

### PR 2.1 — Budget calculations and project reads

Extend project detail with total budget burn, breakdowns, recent time and private profitability. Use 02 and 09 §3. Test exact boundaries, mixed historical snapshots, zero rates, fixed-fee protection, integer bounds, assignment overrides and absent cost-derived fields. Hide unbilled values until approval eligibility exists at 2.3. Apply active batch links from 3.2.

### PR 2.2 — Project detail and budget UI

Add budget bars, textual statuses, task and person breakdowns, recent entries and assignment editing. Verify projections in HTTP and DOM, archived labels, complete paged replacements, responsive layout and fixed-fee display. Check that changing rates leaves historical time intact.

### PR 2.3 — Review and locking API

Add submit, withdraw, approve, return and reasoned unlock plus review lists. Integrate approval policy with entry and timer writes and unbilled eligibility, then expose the eligible unbilled values in project summaries. Exercise `timesheet_race.spec.ts` and `timesheet_invariants.spec.ts` with moves, edited weeks, disabled approval, role changes and suspended subjects. Extend billed-week cases at 3.2.

### PR 2.4 — Approvals UI

Add submission and withdrawal, returned notes, lock explanations, pending badge, review drawer and unsubmitted and approved lists. Test a changed week while reviewing, disabled approval with outstanding work, self-review rules, refusal and resubmission, keyboard navigation and focus return.

## Milestone 3 — Reporting, accounting and privacy · 0.1.0-alpha.4

### PR 3.1 — Time report and CSV

Add the time report API, filters, `member-options?purpose=report` and CSV. Add billed filters with 3.2. Verify authorised totals, day and date boundaries, private projections, formula fixtures and cancellation. Reuse the writer chosen at 1.4. Requalify under 10 §3 only when the writer changes.

### PR 3.2 — Billing batches and void

- Add `034–035`, including the entry links and immutable lines in 03. Add unbilled reads, billing filters, preview, issue, list, detail, CSV and confirmed void. Apply 12 §2 to eligibility, comparison, receipts and reissue. Integrate entry and approved-week locks. Reuse the same CSV writer and test frozen amounts with current labels.
- Run `billing_batch_concurrency.spec.ts`, `billing_invariants.spec.ts` and the billed-week tests. Check overlapping selections, changed settings, unrelated timers, 5,000 IDs, proof rollback, archived references and the void and reissue totals in 09.

### PR 3.3 — Reporting and billing UI

Deliver time filters and groups, explicit unbilled selections, preview, confirmation, batch list and detail, printable breakdown, CSV and void. Check multi-page selection, refusal after demotion, changed totals, stale selections, historical labels and print output.

### PR 3.4 — Company download, member privacy and complete demo

Implement sections 1, 3 and 4 of 12 and the corresponding Team and Settings screens. Deliver the offline restore invalidation command. Verify role-specific JSON, irreversible member scrubbing, cleanup and restore rehearsals. Extend the demo to the full 06 data, including approvals, archived work and batch history. Check all seed totals and role-specific journeys.

## Milestone 4 — Beta readiness · 0.1.0-beta

### PR 4.1 — Browser and accessibility matrix

Expand the existing journeys into the three-engine suite and Axe checks in 06. Add the remaining presets, tests, workflow and optional Chromium coverage report in 09. Compare `pnpm run e2e:journey --list` and `pnpm run e2e --list --grep @journey` with actual execution. Check keyboard, responsive and recovery paths manually.

### PR 4.2 — Native Linux archives

Add packaging, archive builder, service and reverse proxy examples, release tests and a non-publishing manual workflow. Use the native staging and link checks in 06. Validate extracted archives on both architectures without a checkout and verify loopback binding behind the supplied proxy. Rehearse setup, upgrade, backup, recovery, permissions, shutdown, restart and checksums as in 06.

### PR 4.3 — Operator and product documentation

Complete installation, configuration, backup, recovery, monitoring, upgrade, comparison, roles, demo and testing guides. Verify each claim and screenshot on the actual journey, regenerate coverage tables and run the complete gate. Keep any missing evidence visible.

### PR 4.4 — Release candidate and handoff

Align the root and product manifests, lockfile and docs on `0.1.0-beta`. Validate the exact candidate with `pnpm run gate:all`, `pnpm run check:deps` and the native release rehearsals. Hand over the reviewed PR, commit, test and accessibility evidence, unresolved risks, rollback instructions, artefacts and checksums. **Stop before merging, tagging or publishing.**
