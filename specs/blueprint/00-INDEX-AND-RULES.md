# 00 — TimeLens engineering blueprint

This is the plan for the first self-hosted beta. The documents describe target behaviour. A checked-in example, prototype or passing isolated calculation does not establish that the product implements it.

## 1. Reading guide

Use the [Lens COE plan](../LENS-COE-PLAN.md) for the CapacityLens comparison, reuse decisions and corrections by milestone. Apply its explicit amendments to the owning contracts before building the affected slice. The [four upstream assignments](../LENS-COE-PLAN.md#cross-repository-sequence) are independent of starting 0.1. The [remaining repository decisions](../LENS-COE-PLAN.md#next-only-when-justified) describe when to reconsider reuse. At each first use select one supported implementation and prove the required behaviour.

Start with the assigned change in [07](./07-PR-EXECUTION-RUNBOOKS.md). The first milestone ends with an owner inviting a colleague who can log time on a real project and find the saved entry again after a reload. The runbook gives dependencies and evidence for each change. Use the documents below for their respective contracts. Resolve discrepancies in the owning contract and its consumers in the same change.

| Reference | Authority |
| --- | --- |
| [01 · Workspace and packages](./01-MONOREPO-AND-OSS-PACKAGES.md) | Dependency pins, workspace, boot, configuration, tooling and provider order |
| [02 · Domain](./02-DOMAIN-MATH-AND-STATE-MACHINES.md) | Permission matrix, projections, integer calculations, transitions and cases 1–20 |
| [03 · Storage](./03-DATABASE-SCHEMA.md) | Package migration sources, product constraints, locking keys and Lucid models |
| [04 · API](./04-API-CONTRACTS-AND-ERRORS.md) | Routes, authorisation, HTTP errors, writes, versioning, events, export and recovery |
| [05 · User journeys](./05-FRONTEND-UX-AND-STATE.md) | Navigation, roles, editing, pending saves, identity changes and accessibility |
| [06 · Evidence and operations](./06-TESTING-DEMO-OPS-AND-CI.md) | Tests, deterministic demos, CI, backup and native release checks |
| [07 · Delivery](./07-PR-EXECUTION-RUNBOOKS.md) | Dependency order, file ownership, checks and handoff |
| [08 · Design system](./08-DESIGN-SYSTEM-AND-MOCKUPS.md) | Theme, components, responsive behaviour and copy |
| [09 · Integration](./09-BACKEND-GLUE-AND-COMPLETE-DTOS.md) | CapacityLens port inventory, package callbacks, additional response shapes and cases 21–25 |
| [10 · Package decisions](./10-OSS-ADOPTION.md) | Where the AdonisJS packages own behaviour, integration checks and deferred candidates |
| [11 · Resource types](./11-WIRE-TYPES.md) | Response fields, input bounds and role-dependent omissions |
| [12 · Data ownership](./12-DATA-OWNERSHIP.md) | JSON export, confirmed billing selections, member privacy and backup recovery |
| [Visual prototype](./mockups/timelens-ui-prototype.html) | Five illustrative views cover Day, Week, Projects, Approvals and Reports · Billing. Use 04 and 05 for data and interaction contracts. |

## 2. Engineering rules

- Store durations as integer minutes, including zero only where the lifecycle permits it. Use integer minor units and checked arithmetic for money. Derive dates from the company zone and elapsed time from instants.
- Use `{ errors: [{ code, message }] }` for API errors, with the additional details in 04. Test the exact status, code and effect on persisted state at the HTTP boundary.
- Resolve package services lazily where required by 01 and 09. Pass the owning transaction through every participating operation. Use Request Deduplication for the operations in 04 §1.1. Check the edited record or aggregate version for ordinary updates. A change elsewhere in the company can signal a refresh without vetoing the edit. Publish revision events after commit and recover missed events by refetching authorised state.
- Derive scope, role and membership from the authenticated request. Require `withCompanyScope` on company-owned product models, scope every query including archived relations and enforce same-company references as specified in 03. Project fields on the server before searching, sorting, caching, replaying or exporting.
- Let backend validators and response projections drive the generated HTTP registry. Use 11 to check the contract, including fields a role must never receive. Share domain calculations and genuinely common types.
- Use the locked versions and scripts available at the current stage in 07. Keep new work within the assigned change. In particular, keep the prototype separate from the running product.

## 3. Decision seed

Copy the text between the decision markers into `specs/decisions.md` at PR 0.1. Preserve the final heading exactly for the conventions checker.

<!-- decisions:start -->
# TimeLens decisions

## Product and audience

TimeLens answers “Where did the hours go, and what’s left on the budget?” It is free, self-hosted software under GPL-3.0-or-later, with no paid tiers or seat limits. The primary audience is an agency with roughly 3–20 permanent staff and rotating freelancers, contractors and partners.

[CapacityLens](https://github.com/Kevinjohn/capacitylens) handles forward planning. TimeLens records actual time, reviews weeks, measures budget burn and hands work off to accounting. Each runs independently with its own data. Keep familiar interaction patterns and operator commands where the workflows coincide.

## Architectural choices

Start with CapacityLens’s account, membership, isolation and operator patterns. Keep session reads free of membership writes. Commit a new applicant’s approval and grant together. Keep explicit company boundaries even on a single-company installation so the same checks work across products. Use the AdonisJS packages in real workflows with consumer tests. Introduce a new dependency only where its supported behaviour removes a concrete problem. Keep the two applications independently installable.

## Beta boundaries

- Ship a native, single-process installation behind a local TLS proxy using one SQLite database, WAL and a single connection. Exercise that same configuration in CI, including contention and recovery. Distribute native Linux archives for x64 and arm64.
- One company per installation. An operator provisions the initial verified owner through Account Admission. `InstallationCompanyService` checks the company limit inside the serialised setup transaction. Keep the schema capable of exercising isolation between companies. Public requests cannot claim ownership. Invite by default. Allow public applications only when enabled after setup with configured mail. Retain read-only, time-limited View as member and password confirmation for sensitive actions.
- Set currency, time zone and week start at company creation. Explain the permanent choices before saving. Keep dates in company calendar time and elapsed timers in UTC.
- Offer project and person hourly pricing, fixed fees and non-billable projects. Support total hours and monetary budgets where meaningful. Keep project cost and profitability restricted to admins and owners. Rates on existing time change only through permitted edits that resolve a new snapshot.
- Preserve financial identities, closed weeks and billed history through suspension, anonymisation and voiding. A billing batch hands eligible hours to accounting via CSV and a printable breakdown. Offer a downloadable company JSON export, individual member anonymisation and verified SQLite backup and restore. The download supports inspection and portability. The backup recovers the installation.
- Exclude client invoicing, payments, tax calculations, credit notes, estimates, proposals, ticket boards, surveillance, native apps, two-way integrations, public API keys and webhooks. Task types classify work for reporting and billing.
- Defer recurring budgets, per-task pricing, retroactive rate recalculation and person-level margin analysis. Revisit recurring budgets when an agency needs an automatic period reset. Revisit pricing options against actual contracts and billing examples.
- Keep bulk replacement from JSON, installation-wide anonymisation, additional database engines, multiple companies, expenses, exchange rates and external planning imports outside beta. Any future portable migration must reconcile identities and financial history across installations. Compile English through Paraglide.

## Product rules

- Introduce a setting only when a user needs it to proceed. Keep orientation non-blocking, reopenable through Help and persisted per company and user outside company exports.
- Management lists have 25 rows per page, deterministic server ordering and server search, without page-size controls or interactive sort headers. Audit history uses a cursor. Bounded operational views and downloads follow 04.
- The server owns saved work. Show pending edits in the week grid while keeping calculations tied to confirmed data. Refresh on a revision signal, reconnect, focus or the fallback interval. Keep conflicts and failed edits visible. Do not silently fall back to local persistence.
- Use British English in copy and product terms. Retain platform spellings such as `color`, `serialize` and `authorization` in code.

## AdonisJS framework departures

1. Company-owned product models reject unscoped reads and missing or changed company IDs. Explicitly authorise and scope bulk operations in the caller’s transaction and test unscoped plain-object reads, OR conditions and bulk writes. Use one scope guard and the real Soft Delete lifecycle.
2. Keep canonical UTC timestamps with milliseconds and calendar dates through Lucid Checked Columns. Use checked SQLite flags and the Soft Delete mixin’s UTC-mapped `deletedAt` for archived rows.
3. Origin Guard enforces CSRF protection using the public and allowed origins and same-origin fetch metadata. Disable Shield’s token mechanism and retain its security headers.
4. Middleware checks membership early. Access Control checks live permissions again inside the owning transaction, including package callbacks. Do not duplicate those rules in Bouncer policies.
5. The Node server removes incoming `X-Request-Id` before AdonisJS generates its own correlation ID.
6. Start database groups from a clean migrated database. Use test-wide transactions only for isolated database work. HTTP, Account Kit and contention tests need real top-level transactions and explicit fixture cleanup.
7. Validate credentials and bearer tokens from the request body alone with `requestData` so URL parameters cannot supply them. Use `request.validateUsing` for ordinary requests.
8. Account Kit owns credentials, sign-in and sessions. The user model omits `withAuthFinder` and product code does not invoke `verifyCredentials`.
9. From PR 0.2, `apps/backend/.env.test` uses `SESSION_DRIVER=database`. Account Kit requires a revocable database-backed session store, including in tests. This is the sole exception to TST-15.
10. Wrap session middleware to leave static assets, SPA fallback and readiness stateless while providing the session before authentication and masquerade checks on API routes.
<!-- decisions:end -->

## 4. Terminology seed

Copy only the text between the dictionary markers into `specs/terminology.md`. The checker reads the enforced table and the shared framework dictionary. Review contextual terms manually, including package APIs, accessibility attributes, commands and prose. Check the exemptions in 01 when moving generated or vendored files.

<!-- dictionary:start -->
# TimeLens terminology

| Concept | Code | User-facing wording |
| --- | --- | --- |
| Organisation | `company`, `companyId` | Company |
| Work category | `taskType`, `projectTask` | Task type, Project task |
| Recorded work | `timeEntry`, `timesheetWeek` | Time entry, Timesheet |
| Accounting handoff | `billingBatch` | Billing batch, Void |
| Visibility | `archive`, `restore`, `deletedAt` | Archive, Restore |
| Access | `active`, `suspended` | Suspend, Restore membership |
| Privacy | `anonymise`, `anonymisation` | Anonymise |
| Portability | `companyExport`, `backup` | Export company data, Restore a backup |
| Account | `signIn`, `signOut`, `signUp` | Sign in, Sign out, Create account |
| Read-only support | `masquerade` | View as member |
| Interface | `dialog`, `gettingStarted`, `demo`, `color` | Dialog, Getting started, Demo, Colour |

## Enforced rejections

<!-- terminology:enforced:start -->
| Rejected | Say | Entry |
| --- | --- | --- |
| time log | time entry | Recorded work |
| worklog | time entry | Recorded work |
| timecard | timesheet | Recorded work |
| week sheet | timesheet week | Recorded work |
| invoice draft | billing batch | Accounting handoff |
| bill run | billing batch | Accounting handoff |
| unarchive | restore | Visibility |
| undelete | restore | Visibility |
| unsuspend | restore membership | Access |
| anonymize | anonymise | Privacy |
| anonymization | anonymisation | Privacy |
<!-- terminology:enforced:end -->
<!-- dictionary:end -->
