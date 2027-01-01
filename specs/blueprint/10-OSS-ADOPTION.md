# 10 — AdonisJS package decisions

Use the eleven pinned runtime packages in [01](./01-MONOREPO-AND-OSS-PACKAGES.md), plus Code Conventions for development. The package owns its persistence and lifecycle rules. TimeLens owns the business decisions and checks them using the package’s supported transaction interface. Verify a clean install from the exact artefacts before relying on the examples in another repository.

The [CapacityLens backend manifest](https://github.com/Kevinjohn/capacitylens/blob/6ee2980d98d4fbc591a3d4ae8826cc145ac2c34c/apps/backend/package.json#L83-L94) shares nine exact release URLs with the TimeLens baseline. The last two rows below are TimeLens additions. Section 3 records the decisions for other CapacityLens packages. These are published prerelease assets. The digests below come from release metadata. Compare the downloaded bytes before locking, then verify the lockfile, built exports and consumer on a clean install.

| Release | Published asset | SHA-256 |
| --- | --- | --- |
| [v0.11.1](https://github.com/Kevinjohn/oss-adonisjs-access-control/releases/tag/v0.11.1) | `kevinjohn-adonisjs-access-control-0.11.1.tgz` | `fddc20402f873c3ac3d2b477675346c06520e33c8eecbfda9f02f4daeb25ac59` |
| [v0.12.0](https://github.com/Kevinjohn/oss-adonisjs-account-admission/releases/tag/v0.12.0) | `kevinjohn-adonisjs-account-admission-0.12.0.tgz` | `fdda1e8c79dc2fd99321d7301992fd2bc80e2d524396a6a823506afb1c1c03c8` |
| [v0.18.1](https://github.com/Kevinjohn/oss-adonisjs-account-kit/releases/tag/v0.18.1) | `kevinjohn-adonisjs-account-kit-0.18.1.tgz` | `ccb3d6ac97bf066a961afbccfb3c8876fa93e8ab6668878e0c60e9a38b5929ba` |
| [v0.13.5](https://github.com/Kevinjohn/oss-adonisjs-confirm-action-with-password/releases/tag/v0.13.5) | `kevinjohn-adonisjs-confirm-action-with-password-0.13.5.tgz` | `ff8622ec610da83803d75e40f048bca427b855640c2c5a6b6e05b9ddaba3fc6d` |
| [v0.11.5](https://github.com/Kevinjohn/oss-adonisjs-duplicate-request-guard/releases/tag/v0.11.5) | `kevinjohn-adonisjs-request-deduplication-0.11.5.tgz` | `a5d88a420f334a82fa8788d771403929c961c89a53f2c4a6dc9fc494dd8ed762` |
| [v0.7.7](https://github.com/Kevinjohn/oss-adonisjs-lucid-checked-columns/releases/tag/v0.7.7) | `kevinjohn-adonisjs-lucid-checked-columns-0.7.7.tgz` | `3ed55beb35e6a4e31921bf99386bd274f35891d8b7c19aae0348330710a6cdce` |
| [v0.14.0](https://github.com/Kevinjohn/oss-adonisjs-masquerade/releases/tag/v0.14.0) | `kevinjohn-adonisjs-masquerade-0.14.0.tgz` | `458ddf5c3a8a1586c545a9af9bce1d32bf0daee5432e57774a17a09e17cc83b7` |
| [v0.8.6](https://github.com/Kevinjohn/oss-adonisjs-origin-guard/releases/tag/v0.8.6) | `kevinjohn-adonisjs-origin-guard-0.8.6.tgz` | `9e2ecff543fd1d00bb7edc2b9b4488bbe226fce3ec6a847b0520b2b08d5387d2` |
| [v0.11.5](https://github.com/Kevinjohn/oss-adonisjs-sqlite-backup/releases/tag/v0.11.5) | `kevinjohn-adonisjs-sqlite-backup-0.11.5.tgz` | `e91418e9f2368ff8454fc5668f9c490d59451525a83d2143f7f4867b05aafbd7` |
| [v0.2.6](https://github.com/Kevinjohn/oss-adonisjs-audit-log/releases/tag/v0.2.6) | `kevinjohn-adonisjs-audit-log-0.2.6.tgz` | `d7b823d757d093d4da9bdcf0452fe0ddde88f449f8d8cb219c6ad373f2ef2927` |
| [v0.9.7](https://github.com/Kevinjohn/oss-adonisjs-lucid-soft-delete/releases/tag/v0.9.7) | `kevinjohn-adonisjs-lucid-soft-delete-0.9.7.tgz` | `a0ae5d00381ce0203c66444097e285831ca7a3c785da1e887ee79b7ac7e2a8f3` |

### Account package upgrade order

Use Account Kit 0.18.1 with Access Control 0.11.1, Account Admission 0.12.0, Confirm Action with Password 0.13.5 and Masquerade 0.14.0. All four declare the exact Kit peer. Keep one resolved Kit instance in each app. Do not mix peer generations or relax pnpm’s settings to force an install.

This sequence applies only to a justified Kit upgrade. Prefer an already needed release for manual delivery. No Kit upgrade is scheduled for the first TimeLens invitation.

1. For manual delivery, test rotation, transaction rollback, notification failure and concurrent calls. Combine only compatible changes already ready for release. Keep speculative batch work out.
2. Publish Kit, then test and release compatible versions of its four consumers against that artefact. Check each tarball’s public exports and exact peers. Upgrade all five pins, digests and the lockfile together in a consuming application. Exercise sign-in, invitation, admission, confirmation and viewing, including the single application banner with `bar: false`.
3. Where CapacityLens has a real consumer, prove the new shared feature there first. TimeLens can choose the same set at its next real consumer. Remove superseded glue and tests for the retired implementation while retaining the outcome tests. Roll back the complete dependency set if the installed boundary fails. Neither application needs the other checkout to install or run.

## 1. Lucid Soft Delete in product workflows

Use [Lucid Soft Delete v0.9.7](https://github.com/Kevinjohn/oss-adonisjs-lucid-soft-delete/tree/v0.9.7) for four models. Register its provider once. Use the UTC storage mapping in [03](./03-DATABASE-SCHEMA.md) and the model’s Luxon `deletedAt`. A second flag or an independent filter can make a restored row disappear from only some queries.

| Model | Ordinary read | Archived read and recovery |
| --- | --- | --- |
| `Client` | Active choices for authorised projects | Archive only after active projects are archived. Restore the client before any child project. |
| `Project` | Active, assigned or all-member choices | Check running timers in the write transaction. Keep historical work, approvals, budget history and eligible unbilled entries visible through archived parents. |
| `TaskType` | Active types for new work | Preserve existing `ProjectTask` IDs. Reactivating a type does not reactivate an independently disabled project task. |
| `TimeEntry` | Exclude deleted entries from time, totals, approvals, timers and billing candidates | Stop and normalise a running entry inside the same transaction before delete. Undo checks the tombstone version, authority, assignment, active references and week lock. Restore a stopped entry only. |

Use an ordinary scoped model query to archive, and a scoped `onlyTrashed()` lookup to restore. For both, bind the actual transaction, compare the expected version under lock and apply the versioned update from 03. Call the lifecycle on the full scoped model only, with `deletedAt` loaded. A failed hook or stale version rolls back the entire change, including the timer stop. Expose a tombstone ID and version for Undo. Do not retry by looking up only a primary key.

Use `withTrashed()` on **each historical parent** that may have been archived. Scope joins to the selected company. Do not apply that opt-in to time totals. Use an explicit deleted predicate for raw queries, which bypass Lucid hooks. Include deleted entry rows only for recovery, authorised export and explicit integrity checks. An issued line joins its own frozen references even if the source entry has since been deleted or moved.

The [pinned mixin](https://github.com/Kevinjohn/oss-adonisjs-lucid-soft-delete/blob/v0.9.7/src/mixin.ts) distinguishes instance `delete()` from builder `delete()` and `del()`, which can physically delete rows. Exclude bulk deletion, bulk restoration and force deletion from interactive routes. Use Access Control suspension for memberships, `isActive` for project tasks, state transitions for weeks and void for billing batches. None of those operations is recoverable row deletion.

**Evidence in 0.2–0.5 and 1.1** — at 0.2 use a test-only generated model on SQLite. Retest the installed mixin and provider on the actual catalogue models at 0.4 and TimeEntry at 0.5, then on running timers at 1.1. Read through ordinary queries, relations, pagination and counts. Check cross-company restore, duplicate restore, stale version, failed hook rollback, UTC round trip and delete → restore → delete. At 3.2 and 3.4 exercise archived parents through reporting, billing handoff, void, re-bill and a role-projected export.

## 2. Further reuse within the pinned set

| Package | Use in TimeLens | Product responsibility and evidence |
| --- | --- | --- |
| Account Kit | Credential, verification, invitation, recovery and registered session lifecycle | Check live credentials before writes, revoke sessions on access loss, and refuse account deletion that would orphan protected history. |
| Account Admission | Operator bootstrap, invitation evidence, applications, approval decisions and listing | Limit setup to the sole eligible operator-invited identity and recheck inviter authority at acceptance. At 1.4 require the 0.12.0 approval callback for the grant. Prove rollback and explicit recovery of existing approvals per 09. |
| Access Control | Membership operations, role and permission checks and ownership transfer | Keep durable membership IDs, business permissions and same-company constraints. Use the shared SQLite transaction in 09. Verify identity-wide authority before administrative revocation. |
| Masquerade | Managed guard, control store, observed context, expiry and read-only route enforcement | Recheck actor and target. Test idle, expired, missing and stale contexts, sensitive reads and recovery after access loss. |
| Origin Guard | Validate allowed origins and same-origin fetch metadata on unsafe requests | Use the shared origin policy in 01 for CSRF protection. Exercise signed-out and authenticated writes, reverse proxy, missing-origin and refused-origin cases through the real request stack. |
| Confirm Action with Password | Check the current password and bind intent to the verified session | Consume the package proof in the caller’s real account context as in 09. Reject wrong scope, expired or reused confirmations. |
| [Request Deduplication](https://github.com/Kevinjohn/oss-adonisjs-duplicate-request-guard/tree/v0.11.5) | Reserve, hash, persist, replay and prune request receipts | Follow the [CapacityLens operation service](https://github.com/Kevinjohn/capacitylens/blob/6ee2980d98d4fbc591a3d4ae8826cc145ac2c34c/apps/backend/app/services/account_operation_service.ts#L51-L62). Select the actions in 04 §1.1, supply stable keys, check access and retain the replay flag through commit. |
| Audit Log | Adapt membership and account events and use the package’s scoped cursor listing | Keep account-wide post-commit evidence separate from company-scoped transactional product events. Project identities on read. |
| Lucid Checked Columns | Use `isoDateColumn` for work and week dates, `isoTimestampColumn` for canonical UTC text and `jsonColumn` for working days | Enforce nonempty distinct weekdays and business date order separately. Test malformed stored rows as well as requests. Keep the mixin’s own DateTime mapping for soft deletion. |
| SQLite Backup | Online backup, verification and preparation of a separate restore target | Use file-backed SQLite only. Cover upgrades, private paths, retention and restore rehearsal. Never copy a live database file in isolation. |

Use [Code Conventions](https://github.com/Kevinjohn/oss-adonisjs-code-conventions/tree/a86780b2d60e16f902fb3891c608e07de869cb39) for the actual dictionary and departures checks. Consult [Starter Examples](https://github.com/Kevinjohn/oss-adonisjs-starter-examples) for a small consumer of checked columns and model composition. Treat the pinned source and the TimeLens acceptance tests as authoritative for compatibility. Neither repository is a production application dependency.

### Transaction compatibility

The [pinned Access Control guide](https://github.com/Kevinjohn/oss-adonisjs-access-control/blob/v0.11.1/docs/guide/memberships.md#L180-L188) supports membership writes inside Account Kit’s `withCurrent` for one SQLite file, one application process, one pooled connection and one resolved copy of Account Kit. The [CapacityLens transfer service](https://github.com/Kevinjohn/capacitylens/blob/6ee2980d98d4fbc591a3d4ae8826cc145ac2c34c/apps/backend/app/services/membership/ownership_transfer_service.ts#L111-L132) consumes the password confirmation directly. Carry this through the real transfer and anonymisation tests. Fail the write if the package context or shared transaction is unavailable. Reassess interoperability at the package boundary if the deployment model changes. Keep the application free of a second grant store.

## 3. Decisions at the first consumer

Use the [COE execution order](../LENS-COE-PLAN.md#execution-order) for upstream ownership and sequencing. No upstream work blocks 0.1. Change a pin only after release, integrity and peer verification and a passing consumer. An issue proposal is not a public API.

| First use | Adopt when proven | Current implementation and reason |
| --- | --- | --- |
| 0.2 · company scope | [v0.1.2](https://github.com/Kevinjohn/oss-adonisjs-lucid-scoped-models/releases/tag/v0.1.2) is patched in the CapacityLens reference and absent from the TimeLens baseline. Adopt only a release that passes the persisted instance-write regression and real Soft Delete composition, then passes in CapacityLens with its patch removed. Use the released Soft Delete mixin unchanged. | If the evidence is absent at 0.2, use one strengthened local `withCompanyScope`. Run the positive and refusal cases in 03. Never carry the CapacityLens patch or run both guards. |
| 0.2 · no-mail invitations | [Kit #1320](https://github.com/Kevinjohn/oss-adonisjs-account-kit/issues/1320) is the next candidate only if justified. After manual send and resend return the link once to the authorised caller, verify suppressed delivery, rotation and uncertain outcomes. CapacityLens removes capture first. TimeLens removes its glue on adoption. | With Kit 0.18.1 the application captures the link per request. Test isolation and preserve the HTTP and terminal-only operator flows. Adoption costs an exact five-package upgrade with peers, digests and lockfile together. Keep the current set until that cost is justified. |
| 0.2 · checked storage | [Checked Columns #162](https://github.com/Kevinjohn/oss-adonisjs-lucid-checked-columns/issues/162) can remove duplicated conversion if a release proves nullable behaviour and TimeLens verifies non-null flags in 03. | Retain the local scalar conversion until the installed public API preserves the stored values. |
| 0.2 · proxy policy | Consider [Origin Guard #146](https://github.com/Kevinjohn/oss-adonisjs-origin-guard/issues/146) only when the released parser covers loopback, bounded CIDRs, IPv4-mapped addresses and refusal tests. Trusted-peer policy remains local. | Keep the local proxy helper and bounded policy in 01. Remove direct proxy dependencies together only when no imports remain. Shared parsing has no immediate delivery need. |
| Measured list cost · 0.4–1.4 | Require a release of [Kit #1319](https://github.com/Kevinjohn/oss-adonisjs-account-kit/issues/1319) before adopting the batch user lookup in [Admission #119](https://github.com/Kevinjohn/oss-adonisjs-account-admission/issues/119). [Access Control #299](https://github.com/Kevinjohn/oss-adonisjs-access-control/issues/299) is independent. Require fewer queries with unchanged visibility, order, cursors and transaction context. | Use supported per-user calls for bounded pages. Avoid duplicate policy checks and nested transactions. Defer batches until a real caller demonstrates the cost. |
| 1.4 · viewing maintenance | Consider [Masquerade #671](https://github.com/Kevinjohn/oss-adonisjs-masquerade/issues/671) only if command invocation causes a maintenance problem and a supported release preserves configured retention and failure reporting. | Use the supported `masquerade:prune` command in the existing maintenance lifecycle. A second scheduler is unnecessary. |
| 1.4 · audit CSV, then 3.1 and 3.2 | Revisit [Simple Spreadsheet 0.2.1](https://github.com/Kevinjohn/oss-adonisjs-simple-spreadsheet/releases/tag/v0.2.1) only when export is needed. Its [CSV driver](https://github.com/Kevinjohn/oss-adonisjs-simple-spreadsheet/blob/v0.2.1/src/csv_driver.ts#L25-L50) stringifies numbers before escaping. Require numeric `-12` and text `'-12` in the same fixture, `bom: false`, formula protection, exact bytes and cancellation. | Use one local server writer across all three downloads while that distinction is unsupported. Keep company export as JSON. |
| Deferred · uploads | [Upload Guard 0.1.2](https://github.com/Kevinjohn/oss-adonisjs-upload-guard/releases/tag/v0.1.2) and workbook parsing serve CapacityLens intake. | No beta upload, staging area or workbook dependency. |

Request Deduplication already owns receipts, Confirm Action already provides password proofs, and SQLite Backup already prepares restore targets. Use their installed APIs. Send a reproducible generic failure to its owning repository before proposing a new abstraction.

## 4. Reuse in CapacityLens

CapacityLens corrects its Body Parser peer separately from its pnpm upgrade. Its independent authority check starts with a regression case for a locally manageable member who outranks the actor elsewhere. Change only a failing command. TimeLens uses Adonis Core directly and retains one 1 MiB JSON limit. Adapt the small Node, lane and process helpers locally in 0.1, with product-specific entries and ports. No toolkit release or sibling checkout is required. Follow the [COE sequence](../LENS-COE-PLAN.md#execution-order) for the CapacityLens checks.

A separate CapacityLens decision can use the TimeLens consumer evidence for Audit Log. Compare the existing [transactional audit writer](https://github.com/Kevinjohn/capacitylens/blob/6ee2980d98d4fbc591a3d4ae8826cc145ac2c34c/apps/backend/app/services/audit_service.ts#L5-L35) with the package’s event fields, scopes, retention, privacy and rollback behaviour. Preserve historical queries and existing event meanings. Its archive workflow also hides dependent bookings. A lifecycle change there would need independent evidence for recovery of children. Neither migration belongs to the TimeLens release.
