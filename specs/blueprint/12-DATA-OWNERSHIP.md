# 12 — Company data, previews and recovery

[04](./04-API-CONTRACTS-AND-ERRORS.md) defines the HTTP surface. [03](./03-DATABASE-SCHEMA.md) defines storage. Use JSON for inspection and portability. Recover the installation from a verified SQLite backup and separately protected configuration and secrets. There is no JSON write path.

## 1. CompanyExportV1

Read all rows in a single consistent company snapshot. Emit UTF-8 JSON with exactly these top-level keys, in camel case. The names below are the file contract. Never serialise a model object, joined display DTO or a whole table by default.

- `format: "timelens-beta"`, `schemaVersion: 1`, `exportedAt` (UTC), `companyId`, `revision`, `isComplete`, `company`, the eleven arrays below.
- `company` contains `name, color, timezone, currencyCode, weekStartsOn, workingDays, dateStyle, timeFormat, billingRoundingMinutes, billingRoundingMode, approvalRequired, language`.
- Each product row except `memberships` additionally has `id, createdAt, updatedAt, version`. Use the root company ID for all rows, never one supplied in a child. Include every listed key, using JSON null where 03 permits it, booleans for flags and safe integers for money, durations, counters and membership IDs. Use canonical dates and timestamps. Order arrays by ID, memberships by membership ID.

| Array | Allowed fields in addition to row metadata |
| --- | --- |
| `memberships` | `membershipId, userId` only. Include inactive and anonymised identities. No display names, email, roles, credential or access data. |
| `memberProfiles` | `membershipId, employmentType, weeklyCapacityMinutes, defaultBillableRateMinor, defaultCostRateMinor`. Anonymisation markers remain server-owned. |
| `clients` | `name, codeName, isPrivate, notes, deletedAt` |
| `taskTypes` | `name, isBillableDefault, isCommonDefault, deletedAt` |
| `projects` | `clientId, name, code, codeName, isPrivate, color, assignmentMode, billingModel, hourlyRateMinor, budgetType, budgetMinutes, budgetFeeMinor, budgetIncludesNonBillable, entryHistoryLocked, startsOn, endsOn, notes, deletedAt` |
| `projectTasks` | `projectId, taskTypeId, isBillable, isActive` |
| `projectAssignments` | `projectId, membershipId, hourlyRateMinor` |
| `timesheetWeeks` | `membershipId, weekStartDate, status, submittedAt, reviewedByMembershipId, reviewedAt, returnNote` |
| `timeEntries` | `membershipId, projectId, projectTaskId, spentDate, durationMinutes, timerStartedAt, notes, billingModel, isBillable, billableRateMinor, costRateMinor, billingBatchId, billedMinutes, deletedAt` |
| `billingBatches` | `reference, clientId, periodStart, periodEnd, currencyCode, roundingMinutes, roundingMode, approvalRequired, entryCount, totalRawMinutes, totalBilledMinutes, totalAmountMinor, status, notes, createdByMembershipId, voidedAt, voidedByMembershipId, voidReason` |
| `billingBatchLines` | `billingBatchId, timeEntryId, membershipId, clientId, projectId, projectTaskId, spentDate, rawMinutes, billedMinutes, billableRateMinor, amountMinor` |

An owner download has `isComplete: true` for this allowlist. Include archived records, deleted time, suspended identities and voided batch history. For admins set `isComplete: false`, substitute the authorised code name for each private name, omit private codes and code names, and omit notes, return notes, batch references and void reasons throughout. These omissions override the table’s required keys. Neither role receives account records, audit rows, credentials, dismissals, receipts, confirmation material or storage paths.

Limit the sum of all eleven arrays to 100,000 rows and each batch to 5,000 lines. Refuse larger results with `422 E_VALIDATION_ERROR`. Build the authorised download into a private, bounded temporary file before sending headers. Close the snapshot before streaming. Remove the file on failure, cancellation and completion. Use a dated attachment name, `Cache-Control: no-store` and an audit record with only actor, action, scope, revision and counts. Explain that downloaded data is sensitive. The 1 MiB request limit in 04 is independent of the download.

## 2. Confirming a billing selection

1. An admin or owner selects 1–5,000 unique entry IDs. Read the complete set inside one scoped snapshot in chunks of at most 200 bind parameters. Resolve archived parents for historical references. Refuse an inaccessible or missing selection without disclosing foreign IDs. Apply 04 eligibility before showing a preview. Calculate each line with 02, then sum the lines.
2. Return the ordered IDs, totals and settings in 09 §3.5. Compute `previewHash` as lowercase hex SHA-256 of compact UTF-8 JSON for the following fixed-order array. Use canonical IDs and dates, booleans, safe integers and explicit nulls. Sort rows by entry ID in ascending ASCII order.

```text
["billing-v1", companyId, currencyCode, roundingMinutes, roundingMode, approvalRequired,
 [[timeEntryId, version, membershipId, clientId, projectId, projectTaskId, spentDate,
   billingModel, isBillable, rawMinutes, billableRateMinor, billedMinutes, amountMinor,
   approvedWhenRequired], ...]]
```

   Set `approvedWhenRequired` to true for an approved week when required and null when approval is disabled. Preview only eligible stopped, live, unbilled time. A change to an unrelated entry, label or company revision does not alter this comparison.
3. For issue, authenticate and resolve any authorised receipt replay first. For fresh work, load the selected rows under the SQLite write lock, recheck access, eligibility and settings, then recalculate and compare the hash. Treat a formerly eligible selection that has become ineligible, including overlapping issuance, as `409 E_CONFLICT_STALE_RECORD`. A new preview of already billed time returns `409 E_BILLING_ENTRY_ALREADY_BILLED`. Keep missing or inaccessible references scoped. Require a fresh preview after a mismatch. A matching hash confers no authority.
4. Bind the validated reference, notes, selection and hash to the receipt. Write a new batch, frozen lines, entry links, affected entry and week versions, audit, revision and receipt in that transaction. Derive dates and client from the rows. A confirmed void clears active links, advances versions and preserves the original lines. Reissuing uses current settings and eligible snapshots. No preview row, bearer token or expiry is needed.

## 3. Member anonymisation

Show offboarding counts and explain which historical records remain before confirmation. Require current authority over the target identity, a nonempty reason, the member version and the package proof in 09. Reject self, owner, already anonymised and out-of-scope targets. Use the single Account Kit transaction in 09. Apply these steps before commit.

- Call `memberships.assertCanAdministerIdentity({ actorId, targetId, trx })` across all memberships. Stop and normalise a running timer, suspend active membership through Access Control and set the profile’s permanent `anonymised_at`. A previously suspended member can still be scrubbed. Preserve account, membership and financial IDs. Never delete the membership or make it restorable.
- Replace the name with “Anonymised member” and the address with a unique random address under `.invalid`. Disable credentials, clear pending addresses, verification, registration, recovery material and linked sign-ins. Revoke all sessions through `accountKit.authentication.sessions.revokeAllForUser({ userId, trx })`. Refuse the marked identity on sign-in, invitation, admission, provisioning, restore and viewing paths. Do not start a separate admission decision transaction.
- For that account only, replace any non-null `account_admissions.invited_email` with the surrogate address while preserving the original decision and invitation ID. Remove pending `account_invitations` in the exact company scope for the old or pending normalised address or the target inviter. Check these narrow privacy operations against the pinned schemas. Do not touch the operator’s unscoped invitation. Ordinary resends and revocations use the package lifecycle. Recheck the marker and inviter authority during acceptance.
- Clear notes on all the subject’s entries, including deleted and billed rows. Replace return notes authored by that reviewer and required void reasons authored by that member with `[redacted]`. Clear notes on batches they created. Retain the accounting reference, immutable lines, hours, costs, rates, employment category and capacity. Advance member, affected entry, week and batch versions and timestamps. Do not alter historical approval or billing decisions.
- Use current projected identity labels for history and redact any stored identity snapshots. Store only safe IDs, dates and counts in the privacy event. Remove the target actor’s receipts in this company using the package’s exact operation/actor tuple. Preserve other actors’ minimal receipts, including the administering actor’s anonymisation result. Losing another actor’s receipt could repeat a committed creation. Never persist free text in a receipt. Preserve the proof, revision and all rows on rollback.
- After commit publish the new revision, close affected streams and clear affected identity caches. Document limits explicitly. Live scrubbing cannot recall a download, erase arbitrary mentions in unrelated records or update an older backup.

## 4. Recovery and acceptance

1. Use 06 to stop the service, preserve the current files, verify a selected bundle and prepare a separate target. Check integrity, migrations, company, accounts, weeks, batch totals and active links. Keep the target isolated from public traffic, outbound mail and automated jobs. Use a private test mailbox for any necessary verification links.
2. On the stopped target run the operator-only recovery step `node ace timelens:invalidate-restored-access --target <new-path>`. Require a separate, verified restore target and an explicit live database path for comparison. Refuse the live path. Use the pinned session, invitation, recovery, confirmation and mode stores to invalidate **all** restored sessions, outstanding links, pending email changes, proofs and viewing modes. Preserve the audit trail and historical receipts. Report counts only. This command cannot grant access or set passwords.
3. Reconcile ownership, roles, suspensions, admissions, verified addresses, password changes and anonymisations since the backup against the preserved state or trusted operator records. Use an isolated, operator-accessible instance of the restored service and the normal authorised account, transfer and scrub flows. Verify the administrator out of band and recover through the guarded reset link in 01. Require verified credential resets for changed or uncertain accounts, or suspend them. Never treat a historical address, password or owner role as proof of current authority. If the correct owner or privacy state cannot be established or reapplied, keep the target offline.
4. Stop the isolated instance, run the invalidation step again and verify the resulting access state and integrity. Switch the stopped service to the verified database with its own matching sidecars. Require fresh sign-in and reconciliation of uncertain work against the restored state before retrying. Keep the prior file for rollback under the same access and retention policy.

- Assert the exact owner and admin keys and bytes on a fixture with private labels, deleted time, archived parents, suspended members, void and reissue. Exercise the last allowed row and one over, a concurrent edit, interrupted download and cleanup.
- Run the arithmetic examples in 09 and the overlapping-selection races in 06. Change a selected row, approvals, rounding and credentials independently. Start an unrelated timer between preview and issue. Check stale refusals, permitted issue and lost-response replay.
- Race scrubbing with invitation acceptance, resend and a pending edit. Inject failure after revocation and check rollback. Test old sessions, viewing, token links, recovery and restoration. Verify other actors’ receipts still prevent duplicate work. Rehearse a separate-file restore from a backup predating a scrub, password change, email change and transfer. Prove the old password and links fail, the scrubbed identity stays inaccessible and only the correct owner retains ownership.
