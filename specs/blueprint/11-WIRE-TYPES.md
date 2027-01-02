# 11 — Wire fields and generated types

04 owns routes and response envelopes. 09 owns composite projections. 02 owns
pure domain types and access rules. This file records the meaning and validation
of fields shared across those boundaries. Define runtime inputs with the backend
Vine validators and outputs with the actual response projections. Generate the
Tuyau registry from the routes and use its types in the frontend. Do not maintain
a second set of handwritten request and response interfaces.

```ts
import type { Route } from '@timelens/backend/registry'

export type CreateProjectBody = Route.Body<'api.projects.store'>
export type ProjectDetail = Exclude<Route.Response<'api.projects.show'>, void>
```

Use the actual generated route names. A response sent directly through the
response object may contribute `void` to the generated type. Narrow successful
responses as needed. Validator input types describe accepted input, while
validated output contains normalized values. Frontend forms construct numbers
and booleans. Server validation remains authoritative.

## Shared conventions

- Issue (201) and resend (200) return `{ invitation }` with `invitationLink`
  present only for authorised manual delivery. Use no-store and never expose
  the raw Kit `url` field.
- Treat the committed invitation responses in 04 as distinct result shapes.
  For issue and resend, `committed: true` has either `emailed: false`
  (add `linkUnavailable: true` only for manual failure), or `delivery: 'unknown'` with no
  `emailed` field. The latter never asserts that delivery failed.
  For acceptance, `accepted: true, signInRequired: true` leads to sign-in.
  None of these 202 responses carries an invitation link. An ordinary
  invitation and a bootstrap invitation lead to different setup states.
- A fresh applicant approval returns `200 { decision: "approved", provisioning: "complete" }`
  only after the decision and grant commit together. The `provisioningPending`
  bootstrap flag describes a pre-existing approved applicant missing a grant.
  Never infer that state from an approval error or a lost response.
  `E_ADMISSION_POST_COMMIT` confirms a saved change with a failed follow-up.
- Only a real signed-in session may receive `masquerade: { context: string, expiresAt: string | null }`
  alongside the bootstrap `E_MULTIPLE_COMPANIES` error. Omit all other bootstrap
  fields. Account-wide stop returns 204. Refresh the current session separately.
- On timer start, switch, stop and start on entry creation, `activeTimer`
  is the current authorised timer or null and `serverNowUtc` is the sample
  time. Keep that live observation distinct from the original operation's
  entry and revision. Never repopulate current state from a saved receipt.

- Product IDs are UUID strings, membership IDs are positive integers and user
  IDs use the account package's native type. Preserve package-native invitation,
  session, admission and opaque audit IDs.
- Dates are validated calendar `YYYY-MM-DD` strings. Timestamps are canonical
  UTC ISO strings. Money is in integer minor units, with the company currency
  fixed at setup. Durations are integer minutes. Check safe integer and storage
  bounds before arithmetic or persistence.
- Stored product resources expose `id, version, createdAt, updatedAt` where
  applicable. Mutations of existing records use `expectedVersion` and advance
  affected versions transactionally. A missing week has null ID and timestamps,
  version 0 and draft status. An empty week cannot be submitted.
- Return `{ errors: [{ code, message }] }` on failure. Add `field` and `rule`
  where applicable to validation entries. `E_MASQUERADE_ACTION_BLOCKED` includes
  `blockedBy` (`view_only`, `sensitive` or `mutation_not_allowed`).
  Preserve the [enabled admission requirements](https://github.com/Kevinjohn/oss-adonisjs-account-admission/blob/v0.13.0/src/types.ts#L24-L33)
  in `decision` on the `E_ADMISSION_REQUIRED` entry and `committed: true`
  on the `E_ADMISSION_POST_COMMIT` entry. Keep these inside `errors`, separate
  from the top-level invitation results above.
- Normal revisioned writes return the named result and `revision`.
- Management lists return `{ data, meta, revision }` with 25 rows. Track and
  unbilled lists use 200. Meta contains `total, perPage, currentPage, lastPage,
  firstPage, firstPageUrl, lastPageUrl, nextPageUrl, previousPageUrl`. The last
  page is at least 1. Audit uses `{ data, nextCursor, hasMore }` with 25 rows.
  Preserve allowed filters in pagination URLs.
- Optional projected fields are absent when access is denied. An authorised
  nullable field is present with null when no value exists. Apply 02 before
  serialization, search, ordering, counts, exports and nested labels.

## Resource projections

The names below identify projections in 09. Field lists describe the semantic
contract. The generated registry supplies the frontend types.

| Projection | Fields |
| --- | --- |
| CompanySettingsDto | `id, version, createdAt, updatedAt, name, color, timezone, currencyCode, weekStartsOn, workingDays, dateStyle, timeFormat, billingRoundingMinutes, billingRoundingMode, approvalRequired, language` |
| ClientDto | Resource metadata, `name, codeName?, isPrivate, notes?, activeProjectCount, archivedAt` |
| TaskTypeDto | Resource metadata, `name, isBillableDefault, isCommonDefault, archivedAt` |
| ProjectDto | Resource metadata, `clientId, clientName, name, code?, codeName?, isPrivate, color, assignmentMode, billingModel?, hourlyRateMinor?, budgetType?, budgetMinutes?, budgetFeeMinor?, budgetIncludesNonBillable?, entryHistoryLocked?, startsOn, endsOn, notes?, archivedAt, budgetSummary?` |
| BudgetSummaryDto | `budgetType, budgetMinutes, budgetFeeMinor?, spentMinutes, billableMinutes, nonBillableMinutes, unbilledMinutes?, spentFeeMinor?, unbilledFeeMinor?, internalCostMinor?, grossMarginMinor?, percentUsed?, burnStatus?` |
| ProjectTaskDto | Resource metadata, `projectId, taskTypeId, taskName, taskTypeArchived, isBillable, isActive` |
| ProjectAssignmentDto | Resource metadata, `projectId, membershipId, memberName, role, hourlyRateMinor?` |
| TimeEntryDto | Resource metadata, `membershipId, memberName, projectId, projectName, projectColor, clientId, clientName, projectTaskId, taskName, spentDate, durationMinutes, timerStartedAt, notes, billingModel?, isBillable, billableRateMinor?, costRateMinor?, billingBatchId, billedMinutes, deletedAt, isLocked` |
| TimesheetWeekDto | `id, version, createdAt, updatedAt, membershipId, memberName, memberRole, weekStartDate, weekEndDate, status, totalMinutes, billableMinutes, weeklyCapacityMinutes, hasRunningTimer, hasBilledEntries, anomalies, submittedAt, reviewedByName, reviewedAt, returnNote` |
| BillingBatchDto | Resource metadata, `reference, clientId, clientName, periodStart, periodEnd, currencyCode, roundingMinutes, roundingMode, approvalRequired, entryCount, totalRawMinutes, totalBilledMinutes, totalAmountMinor, status, notes, createdByName, voidedAt, voidedByName, voidReason` |
| MemberDto | `userId, membershipId, fullName, email, role, status, isAnonymised, employmentType, weeklyCapacityMinutes, defaultBillableRateMinor?, defaultCostRateMinor?, version, createdAt, updatedAt` |
| AuditEventDto | `id, createdAt, actor, effectiveActor, action, subject, metadata`. Actor is `{ kind: 'system' }` or `{ kind: 'user', userId, membershipId, name }`. The effective actor is nullable. Render a system actor as System in the UI and CSV. Subject contains `type, id` or is null. Metadata is an action-specific JSON allowlist. |

Nullable fields follow their persisted or computed absence, including archived
timestamps, date bounds, timer start, billing links, review details and batch
void details. For the weekly capacity anomaly require positive capacity and `totalMinutes * 5 > weeklyCapacityMinutes * 6`. Zero capacity disables this comparison. Member email is null after anonymisation. Timesheet anomalies are
`day_over_12h, week_over_120pct, over_budget_project`. Batch status is
`locked | voided`. Membership status is `active | suspended`. Assignment mode
is `all_members | assigned_only`. Employment type is
`permanent | contractor | freelancer`.

Company settings use `weekStartsOn: 0 | 1` for Sunday or Monday and
`workingDays` as ISO weekdays 1–7. Date styles are `day-month`,
`day-ordinal-month`, `month-day` and `month-day-ordinal`. Time format is
`clock | decimal`. Billing rounding uses 1, 6, 15 or 30 minutes and
`up | nearest`. Language is `en`. The supported currency codes, billing
models, budget types and week statuses come from 02.

## Projection rules

- Use the role, permission and rate helpers in 02. The bootstrap access grant
  is derived from the current effective role and viewing state. Members receive
  no rates, budgets, billing models or budget summaries. Tracking catalogue
  responses omit rates and billing model for every role.
- Managers may see billable rates and T&M amounts. Cost rates, cost and margin
  are admin/owner only. For fixed-fee projects, omit cost-derived spend,
  percentage, burn status and anomalies for non-admins. The agreed fee and raw
  hours remain visible to managers. Omit unbilled minutes and fee for fixed-fee
  projects. Never allocate fixed-fee revenue to people or tasks.
- Private records expose their code name as `name` to non-owners. Omit
  `codeName`, private notes and private project code for those viewers.
  Only owners change privacy or private names and labels. Resolve historical
  labels using the current authorised projection.
- Time entries retain billing model, billability and rate snapshots. Billed
  entries remain locked independently of approval settings. Batch lines retain
  immutable amounts and references after void. Labels are current projections
  and notes are never copied. Audit metadata excludes credentials, private
  names and scrubbed personal data.
- Project task and assignment synchronisation compares the project version,
  preserving existing IDs and advancing the project version when rows change.
  The first entry sets the durable project history latch and advances the
  project version. Member versions cover role, status, identity and profile
  changes. Entry changes advance containing week versions, including both
  weeks for a date move.

## Mutation fields

Fields below are input names. An update accepts the editable subset with
`expectedVersion`. The route and validator determine required fields and reject
unknown fields. Merge updates with the current resource before checking
cross-field constraints.

| Operation | Fields and conditions |
| --- | --- |
| Company setup | `name, color, timezone, currencyCode, weekStartsOn` |
| Company settings | `expectedVersion, name?, color?, workingDays?, dateStyle?, timeFormat?, billingRoundingMinutes?, billingRoundingMode?, approvalRequired?`. Timezone, currency and week start are fixed at setup. |
| Client create/update | `name, isPrivate?, codeName?, notes?`; private records require a nonempty code name. |
| Task type create/update | `name, isBillableDefault, isCommonDefault` |
| Project create/update | `clientId, name, code?, isPrivate?, codeName?, color, assignmentMode, billingModel, hourlyRateMinor?, budgetType, budgetMinutes?, budgetFeeMinor?, budgetIncludesNonBillable?, startsOn?, endsOn?, notes?` |
| Project task sync | `expectedVersion, tasks` with `taskTypeId, isBillable, isActive` per row. Accept 1–100 unique task type IDs. |
| Assignment sync | `expectedVersion, assignments` with `membershipId, hourlyRateMinor` per row. Accept 0–5,000 unique active members. A null rate falls back to the member's default billable rate. |
| Member update | `expectedVersion, role?, employmentType?, weeklyCapacityMinutes?, defaultBillableRateMinor?, defaultCostRateMinor?`. Ordinary role changes exclude owner. |
| Time entry create | `membershipId?, projectId, projectTaskId, spentDate, durationMinutes?, startTimer?, isBillable?, notes?`. Another member may only receive stopped time from an authorised admin/owner. |
| Time entry update | `expectedVersion, projectId?, projectTaskId?, spentDate?, durationMinutes?, isBillable?, notes?` |
| Start timer | Either `entryId, expectedVersion` or `projectId, projectTaskId, spentDate?, notes?`. Match exactly one variant. |
| Stop timer | `expectedTimerId, expectedTimerVersion` |
| Return week | `expectedVersion, returnNote` |
| Versioned action | `expectedVersion`; add `reason` where required for unlock, anonymisation or void. Sensitive actions also require the confirmation proof described in 04. |
| Billing preview | `timeEntryIds` with 1–5,000 unique IDs |
| Billing creation | `timeEntryIds, reference, notes?, previewHash`. Compare the hash of selected facts inside the transaction. |
| Ownership transfer | Target user ID and expected versions for both memberships, with password confirmation proof. |

## Validation rules

- Trim names and labels to 1–120 characters, project codes to 1–32 when
  present, notes to at most 2,000, references to 1–64, return notes to 1–1,000
  and reasons to 1–500. Empty optional notes become null. Validate calendar
  dates, IANA timezones and supported colours. Working days are unique ISO
  weekdays 1–7 and must contain at least one day.
- Management lists accept page 1–10,000 and trimmed search of at most 100
  characters. Reject unknown query parameters and duplicate keys. Versions
  are positive integers except the initial week version. Hourly rates are
  0–100,000,000 minor units, weekly capacity is 0–10,080 minutes, and stopped
  entries require 1–1,440 minutes. Budget minutes are 1–2,147,483,647 when
  present. Fee ceilings are positive safe integers.
- Setup seeds Design, Engineering, Strategy, Project Management and
  Internal / Admin task types. Internal / Admin is non-billable; the other
  four are billable. Rates live on projects, assignments and member profiles.
- Project client references must be active and in the same company. Set `hourlyRateMinor` to an integer for `project_rate` and null for other models. Start
  dates cannot follow end dates. `none` requires both ceilings null;
  `total_hours` requires positive minutes and a null fee; `total_fee`
  requires a positive fee and null minutes. Non-billable projects allow
  `none` or `total_hours` and include non-billable time. Fixed-fee projects
  require `total_fee`. Apply 02's fixed-fee history lock and rate precedence.
- An omitted duration is valid when starting a timer. New timers start at
  zero; reject positive duration with `startTimer: true`. Explicit billability
  follows 02. Check current project and task access for changes and starts.
  Reject ordinary PATCH until the timer is stopped. Deletion returns the tombstone version.
- Preview and creation use the same canonical unique selection. The hash
  covers selected eligible facts and relevant settings. Reject stale hashes
  in the create transaction. Batch lines preserve their original financial
  values after void.
