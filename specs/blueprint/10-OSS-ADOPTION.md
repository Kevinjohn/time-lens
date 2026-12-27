# 10 — AdonisJS package decisions

Use the eleven pinned runtime packages in [01](./01-MONOREPO-AND-OSS-PACKAGES.md), plus Code Conventions for development. The package owns its persistence and lifecycle rules. TimeLens owns the business decisions and checks them using the package’s supported transaction interface. Verify a clean install from the exact artefacts before relying on the examples in another repository.

The [CapacityLens backend manifest](https://github.com/Kevinjohn/capacitylens/blob/1848256fff9e7885d0ca5f4e277fc465d8cdfe06/apps/backend/package.json#L83-L91) pins nine packages at the exact versions in 01. TimeLens adds Lucid Soft Delete and Audit Log. The release listings for both additional packages mark the assets as prereleases. Verify their SHA-256 digests before locking them.

| TimeLens addition | Published asset | SHA-256 |
| --- | --- | --- |
| [Audit Log v0.2.5](https://github.com/Kevinjohn/oss-adonisjs-audit-log/releases/tag/v0.2.5) | `kevinjohn-adonisjs-audit-log-0.2.5.tgz` | `3f4e25f3abd2cb9d8facb3f0ae586f1148f7abdcf807d9fd4a038ba1f7decd7c` |
| [Lucid Soft Delete v0.9.6](https://github.com/Kevinjohn/oss-adonisjs-lucid-soft-delete/releases/tag/v0.9.6) | `kevinjohn-adonisjs-lucid-soft-delete-0.9.6.tgz` | `9a932373b5dca1a0b641813475e4aabb5060c615c8e58fd087e871d3e1a70e4f` |

## 1. Lucid Soft Delete in product workflows

Use [Lucid Soft Delete v0.9.6](https://github.com/Kevinjohn/oss-adonisjs-lucid-soft-delete/tree/v0.9.6) for four models. Register its provider once. Use the UTC storage mapping in [03](./03-DATABASE-SCHEMA.md) and the model’s Luxon `deletedAt`. A second flag or an independent filter can make a restored row disappear from only some queries.

| Model | Ordinary read | Archived read and recovery |
| --- | --- | --- |
| `Client` | Active choices for authorised projects | Archive only after active projects are archived. Restore the client before any child project. |
| `Project` | Active, assigned or all-member choices | Check running timers in the write transaction. Keep historical work, approvals, budget history and eligible unbilled entries visible through archived parents. |
| `TaskType` | Active types for new work | Preserve existing `ProjectTask` IDs. Reactivating a type does not reactivate an independently disabled project task. |
| `TimeEntry` | Exclude deleted entries from time, totals, approvals, timers and billing candidates | Stop and normalise a running entry inside the same transaction before delete. Undo checks the tombstone version, authority, assignment, active references and week lock. Restore a stopped entry only. |

Use an ordinary scoped model query to archive, and a scoped `onlyTrashed()` lookup to restore. For both, bind the actual transaction, compare the expected version under lock and apply the versioned update from 03. Call the lifecycle on the full scoped model only, with `deletedAt` loaded. A failed hook or stale version rolls back the entire change, including the timer stop. Expose a tombstone ID and version for Undo. Do not retry by looking up only a primary key.

Use `withTrashed()` on **each historical parent** that may have been archived. Scope joins to the selected company. Do not apply that opt-in to time totals. Use an explicit deleted predicate for raw queries, which bypass Lucid hooks. Include deleted entry rows only for recovery, authorised export and explicit integrity checks. An issued line joins its own frozen references even if the source entry has since been deleted or moved.

The [pinned mixin](https://github.com/Kevinjohn/oss-adonisjs-lucid-soft-delete/blob/v0.9.6/src/mixin.ts) distinguishes instance `delete()` from builder `delete()` and `del()`, which can physically delete rows. Exclude bulk deletion, bulk restoration and force deletion from interactive routes. Use Access Control suspension for memberships, `isActive` for project tasks, state transitions for weeks and void for billing batches. None of those operations is recoverable row deletion.

**Evidence in 0.2–0.5 and 1.1** — test the installed mixin and provider on SQLite as each model becomes available. Read through ordinary queries, relations, pagination and counts. Check cross-company restore, duplicate restore, stale version, failed hook rollback, UTC round trip and delete → restore → delete. At 3.2 and 3.4 exercise archived parents through reporting, billing handoff, void, re-bill and a role-projected export.

## 2. Further reuse within the pinned set

| Package | Use in TimeLens | Product responsibility and evidence |
| --- | --- | --- |
| Account Kit | Credential, verification, invitation, recovery and registered session lifecycle | Check live credentials before writes, revoke sessions on access loss, and refuse account deletion that would orphan protected history. |
| Account Admission | Operator bootstrap, invitation evidence, applications, approval decisions and listing | Limit setup to the sole eligible operator-invited identity and recheck inviter authority at acceptance. Test the no-mail and interrupted paths. |
| Access Control | Membership operations, role and permission checks and ownership transfer | Keep durable membership IDs, business permissions and same-company constraints. Use the shared SQLite transaction in 09. |
| Masquerade | Managed guard, control store, observed context, expiry and read-only route enforcement | Recheck actor and target. Test idle, expired, missing and stale contexts, sensitive reads and recovery after access loss. |
| Origin Guard | Validate allowed origins and same-origin fetch metadata on unsafe requests | Use the shared origin policy in 01 for CSRF protection. Exercise signed-out and authenticated writes, reverse proxy, missing-origin and refused-origin cases through the real request stack. |
| Confirm Action with Password | Check the current password and bind intent to the verified session | Consume the package proof in the caller’s real account context as in 09. Reject wrong scope, expired or reused confirmations. |
| [Request Deduplication](https://github.com/Kevinjohn/oss-adonisjs-duplicate-request-guard/tree/v0.11.3) | Reserve, hash, persist, replay and prune request receipts | Follow the [CapacityLens operation service](https://github.com/Kevinjohn/capacitylens/blob/1848256fff9e7885d0ca5f4e277fc465d8cdfe06/apps/backend/app/services/account_operation_service.ts#L51-L62). Select the actions in 04 §1.1, supply stable keys, check access and retain the replay flag through commit. |
| Audit Log | Adapt membership and account events and use the package’s scoped cursor listing | Keep account-wide post-commit evidence separate from company-scoped transactional product events. Project identities on read. |
| Lucid Checked Columns | Use `isoDateColumn` for work and week dates, `isoTimestampColumn` for canonical UTC text and `jsonColumn` for working days | Enforce nonempty distinct weekdays and business date order separately. Test malformed stored rows as well as requests. Keep the mixin’s own DateTime mapping for soft deletion. |
| SQLite Backup | Online backup, verification and preparation of a separate restore target | Use file-backed SQLite only. Cover upgrades, private paths, retention and restore rehearsal. Never copy a live database file in isolation. |

Use [Code Conventions](https://github.com/Kevinjohn/oss-adonisjs-code-conventions/tree/a86780b2d60e16f902fb3891c608e07de869cb39) for the actual dictionary and departures checks. Consult [Starter Examples](https://github.com/Kevinjohn/oss-adonisjs-starter-examples) for a small consumer of checked columns and model composition. Treat the pinned source and the TimeLens acceptance tests as authoritative for compatibility. Neither repository is a production application dependency.

### Transaction compatibility

The [pinned Access Control guide](https://github.com/Kevinjohn/oss-adonisjs-access-control/blob/v0.11.0/docs/guide/memberships.md#L180-L188) supports membership writes inside Account Kit’s `withCurrent` for one SQLite file, one application process, one pooled connection and one resolved copy of Account Kit. The [CapacityLens transfer service](https://github.com/Kevinjohn/capacitylens/blob/1848256fff9e7885d0ca5f4e277fc465d8cdfe06/apps/backend/app/services/membership/ownership_transfer_service.ts#L111-L132) consumes the password confirmation directly. Carry this through the real transfer and anonymisation tests. Fail the write if the package context or shared transaction is unavailable. Reassess interoperability at the package boundary if the deployment model changes. Keep the application free of a second grant store.

## 3. Candidates for a later dependency decision

All three candidates have published v0.1.1 prereleases. The eleven-package baseline stays in place. Use the [Lens COE qualification checks](../LENS-COE-PLAN.md#dependencies-and-models) and verify the actual release asset, integrity, peers and installed consumer before changing a pin. Never depend on a sibling checkout.

1. **[Lucid Scoped Models](https://github.com/Kevinjohn/oss-adonisjs-lucid-scoped-models/releases/tag/v0.1.1) · 0.2.** Start with the local `withCompanyScope` pattern from CapacityLens as defined in 03 and installed Soft Delete. Any package adoption comes after 0.5. Compare against [CapacityLens’s existing scoped model](https://github.com/Kevinjohn/capacitylens/blob/1848256fff9e7885d0ca5f4e277fc465d8cdfe06/apps/backend/app/services/models/scoped_model.ts#L12-L45). Keep `withCompanyScope` unless the candidate can replace its enforcement. Exercise the package with real Lucid Soft Delete and the actual generated models. Disable unscoped access. Keep database guards for `company_id` and `scope_id`, raw SQL scoping and role checks.
2. **[Simple Spreadsheet](https://github.com/Kevinjohn/oss-adonisjs-simple-spreadsheet/releases/tag/v0.1.1) · 1.4, 3.1 and 3.2.** Qualify the writer at the first audit CSV. Use one encoder across audit, time report and billing lines, with the same byte and cancellation tests. If the candidate falls short, keep the local encoder. Keep company export as JSON.
3. **[Upload Guard](https://github.com/Kevinjohn/oss-adonisjs-upload-guard/releases/tag/v0.1.1) · deferred.** The beta has no multipart upload or file staging. Revisit only when a real workflow needs it.

## 4. Reuse in CapacityLens

A separate CapacityLens decision can use the TimeLens consumer evidence for Audit Log. Compare the existing [transactional audit writer](https://github.com/Kevinjohn/capacitylens/blob/1848256fff9e7885d0ca5f4e277fc465d8cdfe06/apps/backend/app/services/audit_service.ts#L5-L35) with the package’s event fields, scopes, retention, privacy and rollback behaviour. Preserve historical queries and existing event meanings. Its archive workflow also hides dependent bookings. A lifecycle change there would need independent evidence for recovery of children. Neither migration belongs to the TimeLens release.
