# 10 — AdonisJS package decisions

Use the twelve planned runtime packages in [01](./01-MONOREPO-AND-OSS-PACKAGES.md), plus Code Conventions for development. The package owns its persistence and lifecycle rules. TimeLens owns the business decisions and checks them using the package’s supported transaction interface. Verify a clean install from the exact artefacts before relying on the examples in another repository.

The [CapacityLens backend manifest](https://github.com/Kevinjohn/capacitylens/blob/8240a1739ec6586b9bbb59f633d4c3104e1e44d5/apps/backend/package.json#L81-L93) shares eleven runtime assets with TimeLens. All eleven release URLs match. Only Lucid Soft Delete is additional here. Scoped Models is subject to the 0.2 integration decision in section 3. These are published prerelease assets. The digests below come from release metadata. Compare the downloaded bytes before locking, then verify the lockfile, built exports and consumer on a clean install.

| Release | Published asset | SHA-256 |
| --- | --- | --- |
| [v0.12.0](https://github.com/Kevinjohn/oss-adonisjs-access-control/releases/tag/v0.12.0) | `kevinjohn-adonisjs-access-control-0.12.0.tgz` | `883530e063358322a6e3bf14a75db2ba5961e764e04688922739ebce12541a80` |
| [v0.13.0](https://github.com/Kevinjohn/oss-adonisjs-account-admission/releases/tag/v0.13.0) | `kevinjohn-adonisjs-account-admission-0.13.0.tgz` | `2afd208ec05891655af83d434fa58978380880d8a8dcd7f7c2b2d7d7b9f52bff` |
| [v0.19.0](https://github.com/Kevinjohn/oss-adonisjs-account-kit/releases/tag/v0.19.0) | `kevinjohn-adonisjs-account-kit-0.19.0.tgz` | `6ef59efcf119941ed92c224e1c78455d4a40f046313ef8aa1c357fa27ebc739f` |
| [v0.14.0](https://github.com/Kevinjohn/oss-adonisjs-confirm-action-with-password/releases/tag/v0.14.0) | `kevinjohn-adonisjs-confirm-action-with-password-0.14.0.tgz` | `9a718ac0af30464ac40a28acaf2ddae7454c41f5d47de818cd03553c88be6bb7` |
| [v0.12.0](https://github.com/Kevinjohn/oss-adonisjs-duplicate-request-guard/releases/tag/v0.12.0) | `kevinjohn-adonisjs-request-deduplication-0.12.0.tgz` | `54430e294bd1599b09efbf34b775e0c339697ef9e902e3a0b0a9f0c7e21fc867` |
| [v0.8.1](https://github.com/Kevinjohn/oss-adonisjs-lucid-checked-columns/releases/tag/v0.8.1) | `kevinjohn-adonisjs-lucid-checked-columns-0.8.1.tgz` | `1474569a4d67dc470e4c9a686bb9e5f3703cd07ddc85f81333a7d74e6d49b8e2` |
| [v0.1.4](https://github.com/Kevinjohn/oss-adonisjs-lucid-scoped-models/releases/tag/v0.1.4) | `kevinjohn-adonisjs-lucid-scoped-models-0.1.4.tgz` | `6dc8a16e9d3270b27c45addf32e399fbe0d2c36ec77d4a347f470aeced5b50c0` |
| [v0.15.3](https://github.com/Kevinjohn/oss-adonisjs-masquerade/releases/tag/v0.15.3) | `kevinjohn-adonisjs-masquerade-0.15.3.tgz` | `4e195c1ba1f8ebc88e40fe002d8eef1c84effa31f6a53b5faa26b8d3cd5e9805` |
| [v0.10.0](https://github.com/Kevinjohn/oss-adonisjs-origin-guard/releases/tag/v0.10.0) | `kevinjohn-adonisjs-origin-guard-0.10.0.tgz` | `624de2aaf2da0ecf759e53a87fe1c78f28141aea0a4689cf69fec84558312d3f` |
| [v0.11.7](https://github.com/Kevinjohn/oss-adonisjs-sqlite-backup/releases/tag/v0.11.7) | `kevinjohn-adonisjs-sqlite-backup-0.11.7.tgz` | `d0d899fb865faaa2e4cc801dcfe8144f09724088832ec7e798ad505bd152e517` |
| [v0.2.7](https://github.com/Kevinjohn/oss-adonisjs-audit-log/releases/tag/v0.2.7) | `kevinjohn-adonisjs-audit-log-0.2.7.tgz` | `400a5ad6f748ae4cf881c2296b49eed35026cf5be0b03f0643ebfd6a848c3677` |
| [v0.9.9](https://github.com/Kevinjohn/oss-adonisjs-lucid-soft-delete/releases/tag/v0.9.9) | `kevinjohn-adonisjs-lucid-soft-delete-0.9.9.tgz` | `ac60cf996b3b10804d03956628c203d214df1aa4aa56ba4ed871d1ad0be16c47` |

### Account package upgrade order

Use Account Kit 0.19.0 with Access Control 0.12.0, Account Admission 0.13.0, Confirm Action with Password 0.14.0 and Masquerade 0.15.3. All four declare that exact Kit version. Masquerade’s Kit integration is optional upstream and enabled here. Keep one resolved Kit instance in each app. Do not mix peer generations or relax pnpm’s settings to force an install.

The 1 January releases complete the five-package set. Starter Examples 0.27.0 shows Admission in the [API app](https://github.com/Kevinjohn/oss-adonisjs-starter-examples/blob/v0.27.0/apps/api/package.json) and password confirmation in the [Hypermedia app](https://github.com/Kevinjohn/oss-adonisjs-starter-examples/blob/v0.27.0/apps/hypermedia/package.json). Neither manifest establishes the full TimeLens combination. CapacityLens [PR #3017](https://github.com/Kevinjohn/capacitylens/pull/3017) merged all five together with Origin Guard 0.10.0 and Request Deduplication 0.12.0. It retained the application’s delivery and exception handling.

1. **CapacityLens.** The versions and lockfile are in place. Use the [open issues below](#4-reuse-in-capacitylens) to track application adoption. No repeat version bump, peer relaxation or new release is needed.
2. **TimeLens 0.2.** Install the five together. Verify public exports, one Kit instance, peer resolution, provider boot and real invitation transactions. Use Kit’s manual API directly without SMTP. Keep the single application banner with `bar: false` when viewing lands. Verify later workflows at first use.
3. **TimeLens HTTP checks.** Verify the package responses under 04 and 06 through each installed route. Keep the explicit conflict mapping. A failing contract stops the affected feature. Each app owns its lockfile and tests.

## 1. Lucid Soft Delete in product workflows

Use [Lucid Soft Delete v0.9.9](https://github.com/Kevinjohn/oss-adonisjs-lucid-soft-delete/tree/v0.9.9) for four models. Register its provider once. Use the UTC storage mapping in [03](./03-DATABASE-SCHEMA.md) and the model’s Luxon `deletedAt`. A second flag or an independent filter can make a restored row disappear from only some queries.

| Model | Ordinary read | Archived read and recovery |
| --- | --- | --- |
| `Client` | Active choices for authorised projects | Archive only after active projects are archived. Restore the client before any child project. |
| `Project` | Active, assigned or all-member choices | Check running timers in the write transaction. Keep historical work, approvals, budget history and eligible unbilled entries visible through archived parents. |
| `TaskType` | Active types for new work | Preserve existing `ProjectTask` IDs. Reactivating a type does not reactivate an independently disabled project task. |
| `TimeEntry` | Exclude deleted entries from time, totals, approvals, timers and billing candidates | Stop and normalise a running entry inside the same transaction before delete. Undo checks the tombstone version, authority, assignment, active references and week lock. Restore a stopped entry only. |

Use an ordinary scoped model query to archive, and a scoped `onlyTrashed()` lookup to restore. For both, bind the actual transaction, compare the expected version under lock and apply the versioned update from 03. Call the lifecycle on the full scoped model only, with `deletedAt` loaded. A failed hook or stale version rolls back the entire change, including the timer stop. Expose a tombstone ID and version for Undo. Do not retry by looking up only a primary key.

Use `withTrashed()` on **each historical parent** that may have been archived. Scope joins to the selected company. Do not apply that opt-in to time totals. Use an explicit deleted predicate for raw queries, which bypass Lucid hooks. Include deleted entry rows only for recovery, authorised export and explicit integrity checks. An issued line joins its own frozen references even if the source entry has since been deleted or moved.

The [pinned mixin](https://github.com/Kevinjohn/oss-adonisjs-lucid-soft-delete/blob/v0.9.9/src/mixin.ts) distinguishes instance `delete()` from builder `delete()` and `del()`, which can physically delete rows. Exclude bulk deletion, bulk restoration and force deletion from interactive routes. Use Access Control suspension for memberships, `isActive` for project tasks, state transitions for weeks and void for billing batches. None of those operations is recoverable row deletion.

**Evidence in 0.2–0.5 and 1.1** — at 0.2 use a test-only generated model on SQLite. Retest the installed mixin and provider on the actual catalogue models at 0.4 and TimeEntry at 0.5, then on running timers at 1.1. Read through ordinary queries, relations, pagination and counts. Check cross-company restore, duplicate restore, stale version, failed hook rollback, UTC round trip and delete → restore → delete. At 3.2 and 3.4 exercise archived parents through reporting, billing handoff, void, re-bill and a role-projected export.

## 2. Further reuse within the pinned set

| Package | Use in TimeLens | Product responsibility and evidence |
| --- | --- | --- |
| Account Kit | Credential, verification, invitation, recovery and registered session lifecycle | Check live credentials before writes, revoke sessions on access loss, and refuse account deletion that would orphan protected history. |
| Account Admission | Operator bootstrap, invitation evidence, applications, approval decisions and listing | Limit setup to the sole eligible operator-invited identity and recheck inviter authority at acceptance. At 1.4 require the 0.13.0 approval callback for the grant. Prove rollback and explicit recovery of existing approvals per 09. |
| Access Control | Membership operations, role and permission checks and ownership transfer | Keep durable membership IDs, business permissions and same-company constraints. Use the shared SQLite transaction in 09. Verify identity-wide authority before administrative revocation. |
| Masquerade | Managed guard, control store, observed context, expiry and read-only route enforcement | Recheck actor and target. Test idle, expired, missing and stale contexts, sensitive reads and recovery after access loss. |
| Origin Guard | Validate allowed origins and same-origin fetch metadata on unsafe requests | Use the shared origin policy in 01 for CSRF protection. Exercise signed-out and authenticated writes, reverse proxy, missing-origin and refused-origin cases through the real request stack. |
| Confirm Action with Password | Check the current password and bind intent to the verified session | Consume the package proof in the caller’s real account context as in 09. Reject wrong scope, expired or reused confirmations. |
| [Request Deduplication](https://github.com/Kevinjohn/oss-adonisjs-duplicate-request-guard/tree/v0.12.0) | Reserve, hash, persist, replay and prune request receipts | Follow the [CapacityLens operation service](https://github.com/Kevinjohn/capacitylens/blob/8240a1739ec6586b9bbb59f633d4c3104e1e44d5/apps/backend/app/services/account_operation_service.ts#L51-L62). Select the actions in 04 §1.1, supply stable keys, check access and retain the replay flag through commit. |
| Audit Log | Adapt membership and account events and use the package’s scoped cursor listing | Keep account-wide post-commit evidence separate from company-scoped transactional product events. Project identities on read. |
| Lucid Checked Columns | Use `isoDateColumn` for work and week dates, `isoTimestampColumn` for canonical UTC text and `jsonColumn` for working days | Enforce nonempty distinct weekdays and business date order separately. Test malformed stored rows as well as requests. Keep the mixin’s own DateTime mapping for soft deletion. |
| SQLite Backup | Online backup, verification and preparation of a separate restore target | Use file-backed SQLite only. Cover upgrades, private paths, retention and restore rehearsal. Never copy a live database file in isolation. |

Use [Code Conventions](https://github.com/Kevinjohn/oss-adonisjs-code-conventions/tree/a86780b2d60e16f902fb3891c608e07de869cb39) for the actual dictionary and departures checks. Consult [Starter Examples](https://github.com/Kevinjohn/oss-adonisjs-starter-examples) for a small consumer of checked columns and model composition. Treat the pinned source and the TimeLens acceptance tests as authoritative for compatibility. Neither repository is a production application dependency.

### Transaction compatibility

The [pinned Access Control guide](https://github.com/Kevinjohn/oss-adonisjs-access-control/blob/v0.12.0/docs/guide/memberships.md#L205-L213) supports membership writes inside Account Kit’s `withCurrent` for one SQLite file, one application process, one pooled connection and one resolved copy of Account Kit. The [CapacityLens transfer service](https://github.com/Kevinjohn/capacitylens/blob/8240a1739ec6586b9bbb59f633d4c3104e1e44d5/apps/backend/app/services/membership/ownership_transfer_service.ts#L111-L132) consumes the password confirmation directly. Carry this through the real transfer and anonymisation tests. Fail the write if the package context or shared transaction is unavailable. Reassess interoperability at the package boundary if the deployment model changes. Keep the application free of a second grant store.

## 3. Decisions at the first consumer

Use the [COE execution order](../LENS-COE-PLAN.md#execution-order) for upstream ownership and sequencing. No upstream work blocks 0.1. Treat these as first-install targets. Accept a pin only with a published asset, verified integrity and peers, and passing installed consumer checks. See [remaining deferrals](../LENS-COE-PLAN.md#deferred-and-unchanged-repositories).

| Consumer | Use now | Evidence or reason to wait |
| --- | --- | --- |
| 0.2 · company scope | Start with [Scoped Models 0.1.4](https://github.com/Kevinjohn/oss-adonisjs-lucid-scoped-models/releases/tag/v0.1.4) and real Soft Delete 0.9.9. | CapacityLens removed its patch. The Scoped Models tests use a stand-in for Soft Delete. Prove both installed mixins in 03. If scope enforcement fails, remove Scoped Models and qualify the single strengthened local guard. Block affected operations if isolation or lifecycle guarantees fail. |
| 0.2 · no-mail invitations | With [Kit 0.19.0](https://github.com/Kevinjohn/oss-adonisjs-account-kit/blob/v0.19.0/docs/guide/account-operations.md#L112-L138) pass `{ deliver: 'manual' }` to send and resend as a server-selected second argument. Map `url` to `invitationLink` only on authorised success. | Test suppressed mail, rotation, concurrency, lost responses and committed failures. No callback capture or secret in list output. Keep ordinary mail and operator print separate. |
| 0.2 · checked storage | Use Checked Columns 0.8.1 for supported values. Keep the 03 mapping for strict flags. | The released boolean helper accepts null and native boolean reads. These fields require integer 0 or 1 on read. No package change needed. |
| 0.2 · proxy policy | Use Origin Guard 0.10.0 `parseProxyTrust` and `createTrustProxy` under 01’s policy. | CapacityLens already uses the helpers. Refuse `private`, keep trust off by default and verify explicit and IPv4-mapped peers. No direct proxy dependency. |
| 1.4 · admission list | Use `admission.list`. It already batches account reads through Kit’s `users.findByIds`. Preserve the supplied transaction, visibility, order and continuation cursor through filtered pages. | Leave separate `evaluateUsers` and `listForUsers` calls for a measured cost on a real page. A fallback adapter may still query per user. No parallel cache or generic batching layer. |
| 1.4 · viewing maintenance | Use [configured runtime pruning](https://github.com/Kevinjohn/oss-adonisjs-masquerade/blob/v0.15.3/docs/guide/operations.md#prune-from-application-code) within 09’s maintenance loop. | The pinned version supports it. Test retention, incomplete passes, failure and shutdown. No new scheduler or upstream release. |
| 1.4 · audit CSV, then 3.1 and 3.2 | Use one local server writer across all three downloads. Keep company export as JSON. | [Simple Spreadsheet 0.2.4](https://github.com/Kevinjohn/oss-adonisjs-simple-spreadsheet/blob/v0.2.4/src/csv_driver.ts#L30-L50) stringifies numbers before escaping. Only reconsider a writer that preserves numeric `-12` and escapes text as `'-12` in the same fixture, with `bom: false`, formula protection, exact bytes and cancellation. |
| Deferred · uploads | Keep [Upload Guard 0.1.4](https://github.com/Kevinjohn/oss-adonisjs-upload-guard/releases/tag/v0.1.4) and workbook parsing in CapacityLens. | No beta upload or staging workflow. |

Request Deduplication already owns receipts, Confirm Action already provides password proofs, and SQLite Backup already prepares restore targets. Use their installed APIs. Send a reproducible generic failure to its owning repository before proposing a new abstraction.

## 4. Reuse in CapacityLens

The [COE sequence](../LENS-COE-PLAN.md#cross-repository-sequence) records the smallest CapacityLens changes and when to stop. Use the following distinctions when adapting its code. The order expresses priority. TimeLens can proceed while all three issues are open.

1. [#3021 · Authority](https://github.com/Kevinjohn/capacitylens/issues/3021) checks suspension and account-wide sign-out. Apply the identity predicate in TimeLens’s own transaction at 1.4 and 3.4, including anonymisation. Test both authorised and refused outcomes.
2. [#3022 · Invitations](https://github.com/Kevinjohn/capacitylens/issues/3022) replaces CapacityLens’s callback capture while retaining its `inviteUrl` field. TimeLens uses `invitationLink` as defined in 04 and 11. Carry over the recovery cases without importing the capture service.
3. [#3023 · HTTP responses](https://github.com/Kevinjohn/capacitylens/issues/3023) compares package rendering with CapacityLens’s status, headers, body and reporting. Preserve each application’s mappings. In particular CapacityLens translates invalid operation payloads to 422 while TimeLens keeps 04’s 400 for `E_INVALID_COMMAND_VALUE`.

CapacityLens already uses Core Body Parser and pnpm 11.29.1. TimeLens retains one 1 MiB JSON limit. Adapt the small Node, lane and process helpers locally in 0.1 with product-specific entries and ports. No toolkit release or sibling checkout is required.

CapacityLens [#3016](https://github.com/Kevinjohn/capacitylens/pull/3016) adopted Audit Log 0.2.7. Reuse its [caller transaction pattern](https://github.com/Kevinjohn/capacitylens/blob/8240a1739ec6586b9bbb59f633d4c3104e1e44d5/apps/backend/app/services/audit_service.ts#L4-L33). Keep its historical conversion, event names and archive behaviour in CapacityLens. TimeLens verifies its own projections, rollback, privacy and retention.
