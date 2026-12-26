# 06 — Testing, Demo Data, Native Operations and CI

## 1. Evidence and assertion rules

Run the checks for the behaviour introduced in each PR. Use the supported Node and pnpm versions from Doc 01 and the committed pnpm lockfile. A passing helper test establishes the helper contract. Exercise the HTTP, database, browser or installed-package boundary when claiming that boundary works.

- For each HTTP refusal, assert the exact status and `errors[0].code` from Doc 04. For a refused mutation, re-query affected rows, revisions, receipts and audit rows before and after to prove no partial product change. Assert any explicitly specified security bookkeeping separately. Test pure functions with input/output assertions.
- Test role projections on actual serialized responses and exports. Assert absent properties, including nested objects, and absence of private names in serialized bytes. Members receive no rates or budget values. Managers receive permitted billable values and no cost or margin. Admins receive cost and margin but receive private names as code names. Owners receive permitted real names. Test both allowed and denied fields for every role and relevant route.
- Force a failure after a mutation has made transactional changes. Assert rollback of product rows, revision, receipt, consumed proof and audit events, and no published update. On success assert the expected action-specific audit events and actor/effective actor. Ordinary member writes need no audit event unless specified. Suspension with a running timer includes the auto-stop event.
- Freeze server time through `TIMELENS_FIXED_TODAY` and `TIMELENS_FIXED_NOW` in test/development only. Use explicit timestamps for elapsed-time cases and a seeded PRNG (`SEED = 20261225`) for generated sequences. Control clocks and pending responses directly. Avoid sleeps as synchronization.
- Cover independent flags and boundaries, including approval required on/off, previously locked weeks after disabling approval, disabled tasks, suspended memberships, unassigned projects, private names, expired/reused proofs, absent SMTP and masquerade. Assert both permitted and refused cases.
- Enforce optimistic write versions and test stale writes, duplicate retries, lost responses and identity changes. Pending or failed writes remain visible and recoverable. A retry of the same intent uses the same deduplication keys; a new intent gets new keys.

## 2. Database and service checks

Exercise the eleven pinned package integrations in a clean install, including Masquerade, operator bootstrap, optional registration and provisioning. Verify the supported transaction interfaces against the actual installed packages. Run the backend suite against SQLite. Use temporary file-backed databases for integration and concurrency tests. Enable foreign keys and verify company-scoped references and integrity constraints through the real database. Isolate databases per worker and fail CI on required suites being skipped. SQLite is the supported deployment database.

### 2.1 Controlled concurrency

First exercise concurrent HTTP requests on the supported single process and single pooled connection, including cross-user membership, confirmation and rollback. For additional SQLite contention tests use independently connected workers against the same temporary file. These stress tests do not establish support for multi-process deployment. The synchronous driver and single-connection pool can serialize requests within one process. `Promise.all` alone does not establish contention. Use test-only barriers at relevant read/lock/write boundaries and release competing requests deliberately. Coordinate before the SQLite writer lock, never at a barrier requiring two simultaneous writers. Bound waits and clean up workers and databases on failure.

1. **`timer_concurrency.spec.ts`** — Start on two different projects for the same member. Both requests succeed in a valid serial order, exactly one active timer remains, and the stopped entry reflects elapsed time and cap rules. Verify another member's timer is unaffected. A stale stop must not stop a replacement timer.
2. **`idempotency_concurrency.spec.ts`** — Concurrent identical requests with the same operation ID and key create exactly one row and return the committed result. With a different payload, hold the first request as the winner and assert the second gets `409 E_IDEMPOTENCY_CONFLICT`. Check the stored canonical payload hash and bounded receipt. Test rollback followed by retry and replay after access is revoked.
3. **`timesheet_race.spec.ts`** — Race a member edit against submission of the same draft week. If the edit wins, the submitted expected week version is stale. If submission wins, the edit is refused because the week is locked. Race an edit against approval of a submitted week and require the edit to be refused. Check the reviewed week version and entries. Also exercise create, restore and date moves across locked weeks.
4. **`billing_batch_concurrency.spec.ts`** — Use distinct references and separately obtained previews for overlapping eligible entries. Exactly one create returns 201; the other rejects its stale preview with `409 E_CONFLICT_STALE_RECORD`. A fresh preview of the already billed entry returns `409 E_BILLING_ENTRY_ALREADY_BILLED`. Check entry locks, immutable line snapshots, totals, audit events and absence of orphan batches.
5. **`password_confirm_concurrency.spec.ts`** — Race sensitive requests using the same package confirmation and distinct deduplication keys. Require one valid transition, one refusal and exactly one consumed confirmation. A version check may reject the second request first, so also test consumption at the real transactional boundary. Verify rollback, matching receipt replay, expiry, changed credentials and rejection for a different actor, session or intent.
6. **`ownership_concurrency.spec.ts`** — Race transfer with role demotion using independently authorized requests. Assert exactly one active owner after every committed outcome and no partial transfer or unauthorised demotion. Separately revoke admission while leaving the nominee an active admin. Repeat with an unverified target. Assert refusal with the original owner, versions and proof intact.
7. **`masquerade_concurrency.spec.ts`** — Control transition into read-only viewing while a protected write is pending. Stage requests both before and after the package admission point in 09. Verify stale requests fail and an already admitted result cannot contaminate the next identity. Use two distinct sessions. Check account-wide viewing and stream closure, single-session sign-out, stale idle headers on raw account writes, stale stop after a new start and stop recovery with current context after membership loss. Independently test matching stop after expiry, start against a lapsed row and blocked invitation management on the raw guard.

Exercise these interleavings under the owning suite, asserting surviving state and effects for each serial order.

- Send a direct sign-up request before setup with mail and registration enabled. Check refusal without creating an identity or sending mail. After setup, verify the optional public registration flow uses full name and email, then the address holder sets their password on verification. A new applicant gets no company access. Verify an applicant is absent from the pending list until the real request POST, listed once after duplicate requests and absent again after a decision. Refuse an unrequested ID and stale approval after decline. Check approval, explicit provisioning POST, concurrent provisioning and suspension.
- Race two bootstrap commands for different addresses, two setup requests for the accepted identity, invitation acceptance with loss of inviter authority, interrupted provisioning, demotion and suspension with an outstanding request. Revoke a session while SSE is open. Verify recovery after a lost, expired, cancelled or consumed operator invitation. Reject disallowed domains before operator issuance, at acceptance after a policy change and on setup. Reinstate the allowed domain to recover the accepted identity. Refuse pre-setup address changes and change the domain policy between an owner’s email-change request and confirmation. Verify the earlier admitted address still works. Without mail, reset the accepted operator before setup and the sole owner afterwards. Refuse cancelled, suspended and anonymised targets and replay of the consumed link. Cancel a waiting operator approval, set up a different owner, then invite the original address as a member. Only the new company link may succeed. Exercise package invitation matching on email activation as well as direct acceptance.
- Pause an issuer after the invitation preflight and revoke that issuer’s session before the package’s transactional authorisation callback. Assert `401 E_ACCOUNT_KIT_INVALID_SESSION`, no pending invitation, no captured link and no mail. Repeat without revocation and require exactly one invitation.
- Race timer start against archive, switching against a stale stop, deletion of a zero-minute timer against a second stop, and a move or restore against submission of either week. Verify stale versions cannot apply to a rebuilt week. Week start, timezone and currency are fixed at setup.
- Race preview with rounding and approval settings, issue with unlock, and void with issue. Exercise changed credentials, sign-out, rollback and lost acknowledgement where applicable. Verify anonymisation of a member preserves financial history and revokes access, with owner protection.
- Verify `X-CSRF-Token` acquisition, missing, stale and cross-session values, alongside valid and invalid origin and masquerade contexts. Exercise missing and empty Origin with same-origin, foreign and absent fetch metadata, plus literal null Origin with a valid token. Assert one independent refusal per boundary.

### 2.2 Deterministic state sequences

Check invariants after every step and print the seed and step on failure. Run both valid and intentionally refused transitions.

- **`timesheet_invariants.spec.ts`** — Exercise create, edit, delete, restore, submit, withdraw, return, approve and unlock across three members. Verify approved weeks have no running timers, billed entries cannot be edited or deleted, and billed weeks remain protected when approval is disabled. Require approval at issue when the setting is enabled.
- **`timer_invariants.spec.ts`** — Exercise start, resume, stop, switch, delete and suspend. At most one timer runs per company/membership; stopped entries have 1–1440 minutes. Suspension stops the timer and revokes sessions transactionally.
- **`billing_invariants.spec.ts`** — Exercise issue, void, re-bill and rounding-setting changes. A locked batch retains immutable financial line snapshots and totals. Sum each line's `computeAmountMinor(billedMinutes, billableRateMinor)` using the pinned rounding rule. Changing current rates, names, rounding or project configuration must not change issued financial values. Labels use current role-projected references. Void releases entries while preserving the original batch and its lines.
- **`access_invariants.spec.ts`** — Exercise the role/route matrix, private name projections, revoked membership and masquerade. Include sensitive reads, write refusals and exports. Assert permitted fields as well as absence of forbidden fields.
- **Budget** — Cover all billing models and `none`, `total_hours` and `total_fee`, values immediately below and at 80%, at 100%, and above 100%. At 100% the status is approaching, and above 100% it is over. Fixed-fee projects use `total_fee`; check raw minutes and reject invalid model/budget pairs. Check person rates with assignment overrides, project rates, fixed fees and non-billable work. Historical snapshots remain unchanged when current rates change.
- **Entry boundaries** — Refuse ordinary edits to a running row for member and admin, and submission of an empty week at version 0. Change the task after a rate increase without changing billability. Verify the new snapshot, then change only the notes and verify the snapshot survives. Test both direct deletion of a running row and UI stop before delete.
- **Offboarding** — Suspend an active member with a submitted week and an unsubmitted week. Verify that only the submission is reviewable and no draft is silently submitted or billed under required approval. Repeat with member anonymisation and check permanent loss of access.
- **Access and export** — Exercise member anonymisation and owner protection, session revocation and failure rollback. Verify owner JSON export is full and admin JSON export is redacted. Test serialized fields and private names at the actual HTTP boundary. Use real first-member and grant events to verify System in the audit list and CSV.

### 2.3 Events, recovery and browser state

Verify revision increments and events only after commit. Rollback, rejected writes and receipt replay produce no event. Confirm company isolation and denial of sensitive event access while masquerading. SSE emits only `revision` with `{ revision }`; recheck authorization on events and heartbeats, and close on access loss.

Exercise two authenticated clients with controlled delivery. Check an update, a duplicate, an out-of-order event, a revision gap, disconnect/reconnect and a write committed during reconnect. Reconcile from authoritative state, with a 30-second fallback and refresh on window focus. An unrelated revision does not invalidate pages or operations. Test relevant resource version conflicts and refetch after an uncertain outcome.

Test a write while a response is pending, then switch identity, suspend the member or start masquerade. Discard stale responses and caches, preserve recoverable user input without exposing the previous identity's data, and prevent replay under the new identity. Exercise conflict, retry and undo failure paths. The inline Week Grid may show a simple in-flight draft per cell with confirmed totals; other writes display confirmed state.

Test paired deduplication headers only for entry creation, timer start/switch/stop, billing issue and void, ownership transfer and member anonymisation. Retry the same intent with the same headers and payload. Other product edits use expectedVersion and refetch authoritative state after uncertainty. Billing preview returns a hash of the ordered selection, versions, eligibility, amounts and relevant settings. Recompute it on issue and test changed selection, versions and settings. There is no stored preview token or expiry.

## 3. Browser journeys and accessibility

Place tests under `e2e/`. Give every required journey a title or tag containing `@journey`. Select Chromium explicitly for the fast preset. Use Playwright list mode to confirm the selected cases and fail if any required journey is missing. Run the full browser matrix on the scheduled, manual and version-tag workflows. Use isolated databases and browser contexts. Seed only the data the journey needs. Freeze time explicitly and advance the test clock where elapsed time matters.

1. **`journey-01-setup-and-invite.spec.ts`** — Start with a fresh database and the documented operator bootstrap procedure. Complete `/setup` transactionally, invite a member with SMTP unconfigured, open the copyable link in a second context, accept and reach `/track`. Verify repeated setup and invalid/used invitations are refused.
2. **`journey-02-track-day-and-timer.spec.ts`** — Log `1:30`, start a timer, navigate to `/projects`, reload and verify persistence. Stop from another tab and observe the first tab update through SSE. Delete a draft entry and undo. Exercise a failed save and retry.
3. **`journey-03-week-grid-and-multi-entry.spec.ts`** — Copy last week's rows, enter `1.5`, `:45` and `90m` across days, verify confirmed totals and add a second Monday entry in Day view. Verify both notes in the multi-entry popover without merging. Check keyboard navigation, invalid input and locked cells.
4. **`journey-04-approval-and-locking.spec.ts`** — Submit, return with a note, edit and resubmit, approve, verify locked controls and unlock as Admin with a reason. Verify the audit trail and reject unauthorized approval and unlocking of billed weeks.
5. **`journey-05-budgets-and-role-privacy.spec.ts`** — Inspect API response bytes and DOM for each role. Verify permitted hours and fee bars at thresholds, no cost/margin for Manager, Admin cost/margin and Owner-only private names. Test a fixed-fee project without exposing cost-derived indicators to Manager.
6. **`journey-06-billing-batch-and-void.spec.ts`** — Select approved eligible entries, check the rounding preview, create a batch, download CSV with formula escaping and open the printable view. Void using password confirmation and reason. Verify entries become eligible again and the original snapshot and audit events remain intact.
7. **`journey-07-masquerade-and-export.spec.ts`** — View as a freelancer, verify assigned projects and read-only refusals, then stop viewing. Export as Owner and Admin, checking the full and redacted JSON respectively. Verify no private fields leak in the redacted output.
8. **`journey-08-accessibility-axe.spec.ts`** — Run `@axe-core/playwright` with `wcag2a`, `wcag2aa` and `wcag21aa` on sign-in, day/week track, approvals, projects/detail, reports, clients, tasks, team, settings, account and help. Require zero serious or critical violations. Check keyboard focus, dialog return focus, labels, non-spamming timer announcements and visible persistent recovery instructions manually where automation cannot establish them.

Exercise the optional public registration journey with mail configured and operator enablement. Verify the address holder sets their password on verification and can request access, then verify successful provisioning follows approval. Interrupt provisioning after the decision commits, confirm the account has no company access and recover using the explicit POST. Exercise disabled approval, network failure/recovery, session expiry and reopened product orientation. Test capacity anomalies at zero capacity, exactly 120% and one minute above. A fixture-only pass does not replace a real browser journey against the documented startup configuration.

Exercise the operating envelope with a small interactive company and a larger history. Include 14 active people, 201 accessible projects, multi-page weeks and reviews, 5,000 selected entries, 100,000 export rows and the normal 1 MiB JSON request boundary. Test one over each selection, export and body size limit. Check the 5,000-line batch limit separately. Include a slow reader and cancelled download. Measure query counts, memory, output bytes and elapsed time on a documented runner. Verify stable ordering and totals, no per-row queries, no unbounded response, no connection held for a slow client and a consistent export snapshot during concurrent writes. Report measured results without inventing a time threshold.

### 3.1 Delivery evidence by phase

| Phase | Required evidence |
| --- | --- |
| 0.5 | Real sign-in, setup, account and invitation smoke journeys, plus manual entry creation and recovery against the running server and browser. |
| 1.1 | Timer start, switch and stop with real persistence and assignment integrity. |
| 1.2 | Week Grid editing, multi-entry display, keyboard interaction and cross-tab refresh smoke. |
| 1.3 | Reproducible tracking demo and seed arithmetic. |
| 1.4 | Advanced account, role and masquerade journeys. |
| 2.1–2.2 | Budget calculations, privacy projection and project detail UI. |
| 2.3–2.4 | Review transitions, locking and approval UI. |
| 3.1–3.3 | Reports, CSV, billing preview/issue/void and their UI journeys. |
| 3.4 | Full demo, JSON export projections and verified backup/restore. |
| 4.1 | Expand the complete browser and accessibility matrix. |

Run a critical real journey as soon as its route and UI exist. Focused PR checks select affected suites and their consumers, with a full relevant-suite fallback whenever selection is uncertain. Main uses the Chromium journey preset. The scheduled, manual and version-tag runs cover all engines. Do not claim a later phase passed using fixtures for unavailable functionality.

## 4. Deterministic demo data

Keep shared, browser-safe seed definitions in `packages/shared/src/data/demoSeed.ts` and database writes in backend commands. The tracking demo introduced with the tracking slice contains only available tables and operations. Extend it to the full dataset after billing and export are implemented. Use an isolated disposable SQLite path for `pnpm run dev:demo`; never reset an operator database. Refuse an existing non-demo path. Provision active memberships and approved admissions through the documented setup rules. Use `DemoPassword123!` for the fictional demo accounts and print credentials only in the explicit development demo command.

Start the demo clock at 16 December 2026, 14:30 UTC, then advance it with elapsed real time. The server and browser use the same clock so timers continue to advance and stopping records elapsed time. The test clock can be frozen or advanced explicitly. Fixed-clock settings are refused in production.

- **Company** — Northshore Digital, GBP, Europe/London, Monday week start, Monday–Friday working days, clock format, 15-minute round-up and approval required.
- **Named accounts** — Owner Claire Bennett (`owner@northshore.demo`, permanent, 40h/week, £160 bill / £75 cost per hour); Admin David Okafor (`admin@northshore.demo`, 40h, £145/£65); Manager Hannah Patel (`manager@northshore.demo`, 40h, £130/£55); Member Samir Ali (`member@northshore.demo`, 40h, £115/£48); Freelancer Maya Lindholm (`freelancer@northshore.demo`, 24h, £125/£70). All are members at the product role corresponding to their account description, with freelancers using the member role.
- **Team** — 14 total, comprising 1 Owner, 2 Admins, 2 Managers, 6 permanent Members and 3 freelancers. The remaining accounts are listed below. All are permanent at 40h/week except the two freelancers at 24h/week. Rates are hourly GBP amounts.

  | Name | Email local part at `northshore.demo` | Role | Bill / cost |
  | --- | --- | --- | --- |
  | Aisha Morgan | `aisha` | Admin | £140 / £62 |
  | Leo Foster | `leo` | Manager | £130 / £54 |
  | Evelyn Reed | `evelyn` | Member | £115 / £48 |
  | Noor Shah | `noor` | Member | £115 / £48 |
  | Oliver Hughes | `oliver` | Member | £115 / £48 |
  | Priya Vale | `priya` | Member | £115 / £48 |
  | Sofia Marsh | `sofia` | Member | £115 / £48 |
  | Felix Hart | `felix` | Member, freelancer | £125 / £70 |
  | Iris Cole | `iris` | Member, freelancer | £125 / £70 |

  For assigned-only projects, assign Maya to Phase 1 Discovery and Freelancer Landing Campaign and assign Felix and Iris only to Freelancer Landing Campaign. These three also see all-members projects. Test Maya versus Felix on Phase 1 Discovery.
- **Clients** — Harbourline Retail, Kestrel Energy, Bramble Press, Northshore Internal and private Helios Bio with code name Project Atlas.
- **Task types** — Strategy, Design, Engineering, Project Management, QA, Internal / Admin (non-billable). All are common defaults. Task types and project tasks do not carry hourly rates.
- **Projects** — Storefront Redesign (Harbourline, project rate £120/h, `total_hours` 120h, 54h logged); Grid Telemetry Portal (Kestrel, project rate £125/h, `total_fee` £25,000, £21,500 billable value); Editorial CMS Migration (Bramble, person rate, `total_hours` 80h, 86.5h logged); Product Retainer (Harbourline, project rate £115/h, `total_hours` 60h, 38h in December); Brand Refresh Sprint (Bramble, fixed fee, `total_fee` £12,000); Phase 1 Discovery (Helios Bio, assigned only, project rate £150/h, `total_hours` 40h); Freelancer Landing Campaign (Kestrel, assigned only, person rate, `none`); Studio Operations (Northshore Internal, non-billable, `none`). Use `all_members` for projects without an assigned-only rule.
- **Activity** — One timer for Samir starting 47 minutes before the fixed clock. Two submitted weeks for 7 December, including one day over 12h; one returned week for 7 December with note “Please split the client workshop from the design review.” Three approved weeks across 30 November and 7 December, with eligible unbilled entries. One locked November Harbourline batch `HARB-2026-11`, with immutable lines. Twelve historical audit events with valid actors and actions.

Use stable seed IDs and the following allocation recipe. Names refer to the accounts above. For each range, allocate 480 minutes per weekday in ascending date order from the stated start, with a shorter final entry. Use Design unless specified. Resolve rates as for normal writes. Unspecified weeks are draft.

| Project | Member | Start | Minutes | Task |
| --- | --- | --- | ---: | --- |
| Storefront Redesign | Samir | 2 Nov | 2,640 | Design |
| Grid Telemetry Portal | Aisha | 2 Nov | 10,320 | Engineering |
| Editorial CMS Migration | Leo | 2 Nov | 5,190 | Design |
| Product Retainer | Evelyn | 1 Dec | 2,280 | Design |
| Brand Refresh Sprint | Noor | 2 Nov | 600 | Design |
| Phase 1 Discovery | Maya | 2 Nov | 300 | Strategy |
| Freelancer Landing Campaign | Maya | 3 Nov | 300 | Design |

Add a 480-minute Samir Storefront Design entry on 30 November and approve his week starting that date. Issue `HARB-2026-11` for that entry only. Add 60-minute Storefront Design entries on 7 December for Hannah and David and approve their weeks. These two entries remain unbilled. Add Studio Operations / Internal / Admin entries in the week starting 7 December for Priya and Oliver (submitted) and Sofia (returned with the note above). Give Priya 780 minutes on 7 December and Oliver and Sofia 60 minutes each on 8 December. Start Samir's timer on Storefront Design on 16 December at 13:43 UTC. The tracking-only seed uses the applicable rows without week statuses or billing.

For the full demo only, add one archived project, Studio Induction, on Northshore Internal. Use `all_members`, `non_billable` and `none`. Record 60 stopped Internal / Admin minutes for Claire on 3 November, then archive the project on 4 November. Verify eight active projects, one archived project, preserved historical time and no effect on eligible billing.

Seed twelve historical audit events in the full fixture. Use `company.initialized` (Claire, 1 November), `client.created` (Claire, Harbourline, Kestrel and Bramble, 1 November), `project.created` (David, Storefront, Grid, Editorial and Retainer, 2 November), `timesheet.approved` (Hannah for Samir on 7 December, Claire for Hannah and David on 14 December), and `billing_batch.created` (David for HARB-2026-11 on 8 December). Use 09:00 UTC on the stated dates, stable IDs and matching subjects. Write the fixture in one transaction using the same validation and constraints as the owning services. Derive money in integer minor units. Do not generate future entries or put a running timer in a locked week.

At the reference instant the approved, unbilled selection is 120 minutes at £120/hour (£240). The Brand Refresh Sprint fee of £12,000 less Noor’s ten hours at £48/hour gives £11,520 project margin. Seed tests must assert account/role counts, assignments, exact aggregate values, burn statuses, week states, timer, immutable batch lines, audit count and role projections. Run twice on fresh databases and compare normalized output. Test that the demo path cannot overwrite non-demo data and that the full seed is not required by earlier PRs.

## 5. Native packaging and operations

### 5.1 Linux archives

Produce `timelens-<version>-linux-x64.tar.gz`, `timelens-<version>-linux-arm64.tar.gz` and `SHA256SUMS.txt`. Build each archive on its matching architecture with the pinned Node version and pnpm lockfile. Include the built backend, SPA assets in its public directory, production dependencies including architecture-matched `better-sqlite3`, an environment example without secrets, a systemd unit, and nginx/Caddy reverse proxy examples. Include installation, upgrade, backup and restore instructions.

After `pnpm run build`, run `pnpm --filter @timelens/backend deploy --prod <stage>` into an empty directory outside the checkout. Assemble the archive under `apps/backend/build/` with the compiled server, migrations, commands, `ace.js`, runtime manifest, `public/` and staged `node_modules/` including the built shared exports. Verify that every symlink resolves inside the archive. Include `LICENSE.md`, `RELEASE.json` with the version, commit, OS, architecture, Node version and lockfile digest, and `packaging/release/` for operator files. Give the service a read-only release directory with `apps/backend/build/` as its working directory. Start with `node bin/server.js`. Keep configuration, `/data` and `/backups` outside the release. Limit the proxy to the same body sizes as 04, forward the trusted origin and disable buffering for the event stream.

Run the built backend from each native Linux x64 and arm64 extracted archive without the source tree or development dependencies. The runtime must load native modules, serve the SPA and API, and work under an unprivileged service account with writable data and backup directories. Configure production secrets and HTTPS public origin explicitly. State the supported Node and Linux architecture requirements in the instructions. SQLite is the supported deployment database and the CI integration target.

Use separate local, private directories for the live database and its backups. Production requires a configured, writable backup root. With the service stopped use `node ace db:upgrade --no-schema-generate` for initial migration and subsequent upgrades. On a populated database with pending migrations require the package’s verified pre-migration bundle before applying them. A fresh database or an already current schema needs no such bundle. Stop on failure. After a successful first migration run `node ace timelens:bootstrap-owner <email>` and follow 01 §4.6 for interrupted setup. Use `node ace db:backup create`, `node ace db:backup verify --bundle <name>` and `node ace db:backup restore-prepare --bundle <name> --target <new-path>` for a separate restore rehearsal. Select the matching `--directory` for pre-migration bundles. Apply the checks and cutover in 12. Schedule backups and prune the main and pre-migration directories separately. Surface failed jobs and invalid bundles to the operator.

Smoke-test each architecture's extracted archive against a fresh database and an upgraded database. Run the documented operator package bootstrap and first-company setup with the sole verified admitted first identity, check `/health/ready`, static assets and a signed-in request, and verify graceful termination and restart. Test upgrade backup creation and restoration into a separate database, including WAL-consistent data and permissions. Verify checksums and reject a tampered archive. Release packaging tests cover the actual archive contents as well as helper functions.

### 5.2 Bundle budgets

`scripts/build/check-bundle-budget.mjs` measures the built frontend. Sum the gzip byte sizes of unique JavaScript chunks required by the initial entry, including static imports, against 220,000 bytes. Separately sum unique initial CSS assets against 35,000 bytes. Exclude source maps and genuinely lazy chunks. Fail the build with measured sizes and limits when either budget is exceeded. Test both limits and shared-chunk deduplication with fixture manifests, and check the real production build.

### 5.3 CI workflows

- `validation.yml` runs on PRs, main and version tags. Run static checks, shared tests, backend SQLite tests, frontend tests, Chromium journeys, production build and bundle budgets, and docs build when those components exist. Early milestones run the applicable checks and do not claim future suites passed. Require the complete matrix after the corresponding PRs land.
- `static-analysis.yml` runs `check:push`, DCO policy tests, the actual PR range check `node scripts/maintenance/check-dco.mjs <base-sha> <head-sha>` with full history, and generated story-table checks once story generation is present. `focused-tests.yml` selects changed-path checks and falls back to the full relevant suite when selection is uncertain.
- `e2e.yml` runs Chromium on main and the full Chromium, Firefox and WebKit matrix on schedule, manual dispatch and version tags. Run Axe against isolated databases. Upload failure traces without credentials or private data. Require the expected test list and fail on skipped required journeys.
- `security.yml` runs `pnpm audit --prod --audit-level high` including optional production dependencies and dependency review on PRs. `codeql.yml` scans JavaScript/TypeScript. `scorecard.yml` runs OpenSSF Scorecard with the minimum permissions required.
- `docs.yml` builds Astro Starlight and checks links and navigation. `pages.yml` deploys the built artifact only from the authorized default-branch workflow with the required Pages permissions. PRs build without deploying.
- `release-tarballs.yml` supports a non-publishing manual smoke run. A release requires an explicitly authorized version tag, successful validation of the exact tagged commit, matching package versions, verified native archive smokes and checksums. Verify the tag still resolves to that commit before creating or updating a release. Use read-only permissions for validation and narrowly scoped write permissions only for publication. Never publish from PR code or an untrusted workflow run.

The release handoff reports the validated commit, checks and artifacts. Merging a pull request requires explicit user consent for that merge. Tagging and publication follow the authorized release decision.
