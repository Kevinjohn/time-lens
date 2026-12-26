# 10 — AdonisJS package decisions

Use the eleven pinned runtime packages in [01](./01-MONOREPO-AND-OSS-PACKAGES.md), plus Code Conventions for development. The package owns its persistence and lifecycle rules. TimeLens owns the business decisions and checks them using the package’s supported transaction interface. Verify a clean install from the exact artefacts before relying on the examples in another repository.

The [CapacityLens backend manifest](https://github.com/Kevinjohn/capacitylens/blob/1a4548051d378f472db9a9cc09db048061b680c4/apps/backend/package.json#L82-L90) pins nine packages at the exact versions in 01. TimeLens adds Lucid Soft Delete and Audit Log. Adapt application policy at the boundary, including historical time visibility and irreversible financial references.

## 1. Lucid Soft Delete in product workflows

Use [Lucid Soft Delete v0.9.6](https://github.com/Kevinjohn/oss-adonisjs-lucid-soft-delete/tree/v0.9.6) for four models. Register its provider once. Use the UTC storage mapping in [03](./03-DATABASE-SCHEMA.md) and the model’s Luxon `deletedAt`. A second flag or an independent filter can make a restored row disappear from only some queries.

| Model | Ordinary read | Archived read and recovery |
| --- | --- | --- |
| `Client` | Active choices for authorised projects | Archive only after active projects are archived. Restore the client before any child project. |
| `Project` | Active, assigned or all-member choices | Check running timers in the write transaction. Keep historical work, approvals, budget history and eligible unbilled entries visible through archived parents. |
| `TaskType` | Active types for new work | Preserve existing `ProjectTask` IDs. Reactivating a type does not reactivate an independently disabled project task. |
| `TimeEntry` | Exclude deleted entries from time, totals, approvals, timers and billing candidates | Stop and normalise a running entry inside the same transaction before delete. Undo checks the tombstone version, authority, assignment, active references and week lock. Restore a stopped entry only. |

Use an ordinary scoped model query to archive, and a scoped `onlyTrashed()` lookup to restore. For both, bind the actual transaction, compare the expected version under lock, apply the versioned update from 03 and use the instance lifecycle. A failed hook or stale version rolls back the entire change, including the timer stop. Expose a tombstone ID and version for Undo. Do not retry by looking up only a primary key.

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
| Origin Guard | Validate allowed origins and same-origin fetch metadata on unsafe requests | Keep the session and CSRF controls in 01. Exercise reverse proxy and missing-origin cases through the real request stack. |
| Confirm Action with Password | Check the current password and bind intent to the verified session | Consume the package proof in the caller’s real account context as in 09. Reject wrong scope, expired or reused confirmations. |
| Request Deduplication | Execute in the caller’s transaction and authorise replays | Use only for the actions in 04 §1.1. Bind normalised input and stable request keys. Check current access and suppress duplicate effects. |
| Audit Log | Adapt membership and account events and use the package’s scoped cursor listing | Keep account-wide post-commit evidence separate from company-scoped transactional product events. Project identities on read. |
| Lucid Checked Columns | Use `isoDateColumn` for work and week dates, `isoTimestampColumn` for canonical UTC text and `jsonColumn` for working days | Enforce nonempty distinct weekdays and business date order separately. Test malformed stored rows as well as requests. Keep the mixin’s own DateTime mapping for soft deletion. |
| SQLite Backup | Online backup, verification and preparation of a separate restore target | Use file-backed SQLite only. Cover upgrades, private paths, retention and restore rehearsal. Never copy a live database file in isolation. |

Use [Code Conventions](https://github.com/Kevinjohn/oss-adonisjs-code-conventions/tree/a86780b2d60e16f902fb3891c608e07de869cb39) for the actual dictionary and departures checks. Consult [Starter Examples](https://github.com/Kevinjohn/oss-adonisjs-starter-examples) for a small consumer of checked columns and model composition. Treat the pinned source and the TimeLens acceptance tests as authoritative for compatibility. Neither repository is a production application dependency.

### Transaction compatibility

The [pinned Access Control guide](https://github.com/Kevinjohn/oss-adonisjs-access-control/blob/v0.10.6/docs/guide/memberships.md#L173-L181) supports membership writes inside Account Kit’s `withCurrent` for one SQLite file, one application process, one pooled connection and one resolved copy of Account Kit. The [CapacityLens transfer service](https://github.com/Kevinjohn/capacitylens/blob/1a4548051d378f472db9a9cc09db048061b680c4/apps/backend/app/services/membership/ownership_transfer_service.ts#L111-L132) consumes the password confirmation directly. Carry this through the real transfer and anonymisation tests. Fail the write if the package context or shared transaction is unavailable. Reassess interoperability at the package boundary if the deployment model changes. Keep the application free of a second grant store.

## 3. Candidates for a later dependency decision

At review, the GitHub release and tag lists were empty for all three repositories below. Their source manifests say `0.1.0`. The sample download links alone do not provide installable artefacts. Do not add unpublished tarball URLs, local links or copied package internals to the beta dependency graph. The planned features are deliverable with the contracts above. Recheck availability when reaching the named PR, and record a dependency change only with a verified release and a passing consumer test.

1. **[Simple Spreadsheet](https://github.com/Kevinjohn/oss-adonisjs-simple-spreadsheet/tree/6649353114bee1ec5cd9a671f74e4cfab8b61fab) · 3.1 and 3.2.** Strongest additional fit. One server-side writer can serve time report, billing line and audit CSV. Preserve the audit adapter introduced in 1.4 until all three exports pass the shared fixtures. Evaluate `SimpleSpreadsheetWriter.streamDownload` with fixed headers and `formulaHandling: 'escape'` against the exact UTF-8, quoting, order and formula fixtures in 04. Check cancellation and backpressure. Project fields before handing rows to the writer. Replace the server encoder on adoption and avoid double escaping. Keep the company document as JSON.
2. **[Lucid Scoped Models](https://github.com/Kevinjohn/oss-adonisjs-lucid-scoped-models/tree/e87241b10ca367a3dcb719ad290444ec0216bfa8) · 0.2.** Compare against [CapacityLens’s existing scoped model](https://github.com/Kevinjohn/capacitylens/blob/1a4548051d378f472db9a9cc09db048061b680c4/apps/backend/app/services/models/scoped_model.ts#L12-L45). Use that pattern as the baseline. Require equivalent refusal of missing scopes, blank or changed company IDs and unscoped reads. Test `withScopeColumn` for `company_id` with unscoped access disabled, explicit `forScope` queries, relation preloads, aggregates, aliases and **the installed** Soft Delete mixin in both composition orders. The reviewed integration test uses a stub. Its migration helper assumes a common scope-column name, whereas memberships use `scope_id`. Retain the cross-column guards, composite references, raw SQL scoping and role checks. Adopt only if it removes duplicated enforcement without opening an unscoped path.
3. **[Upload Guard](https://github.com/Kevinjohn/oss-adonisjs-upload-guard/tree/06c8a5defd206ad8c16e57728cc494b126063a64) · revisit if file transport changes.** The beta only downloads company data and has no multipart storage lifecycle. If a staged file workflow is introduced later, assess bounded UTF-8 validation, actor-bound staging, expiry and cleanup then. Keep schema, monetary and identity checks in the product.

## 4. Reuse in CapacityLens

A separate CapacityLens decision can use the TimeLens consumer evidence for Audit Log. Compare the existing [transactional audit writer](https://github.com/Kevinjohn/capacitylens/blob/1a4548051d378f472db9a9cc09db048061b680c4/apps/backend/app/services/audit_service.ts#L5-L35) with the package’s event fields, scopes, retention, privacy and rollback behaviour. Preserve historical queries and existing event meanings. Its archive workflow also hides dependent bookings. A lifecycle change there would need independent evidence for recovery of children. Neither migration belongs to the TimeLens release.
