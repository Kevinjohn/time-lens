# 02 — Pure Domain Math, State Machines & Pinned Edge-Case Rulings

All code in this file lives in `packages/shared/src/domain/` and `packages/shared/src/lib/` with **ZERO** AdonisJS, Lucid, React, or Node-only imports. Every function MUST be pure and deterministic.

---

## 1. Access Control & Approval Authority (`packages/shared/src/domain/access.ts`)

```ts
export const accessRoles = ['member', 'manager', 'admin', 'owner'] as const
export type Role = (typeof accessRoles)[number]

export const accessPermissions = {
  time: { trackOwn: 'member', readTeam: 'manager', manageTeam: 'admin' },
  timesheets: { submitOwn: 'member', approve: 'manager', unlock: 'admin' },
  projects: { readAssigned: 'member', manage: 'manager' },
  budgets: { readHours: 'manager', readMoney: 'manager', readCostMargin: 'admin' },
  billing: { manage: 'admin' },
  reports: { readTime: 'manager' },
  auditLog: { read: 'admin' },
  members: { list: 'admin', manage: 'admin' },
  invitations: { manage: 'admin' },
  masquerade: { use: 'admin' },
  people: { anonymise: 'admin' },
  ownership: { transfer: 'owner' },
  company: { settings: 'admin' },
} as const satisfies Record<string, Record<string, Role>>

export type PermissionKey = {
  [R in keyof typeof accessPermissions]: `${R}:${keyof (typeof accessPermissions)[R] & string}`
}[keyof typeof accessPermissions]

export interface AccessGrant {
  role: Role
  permissions: PermissionKey[]
  canSeeBillableRates: boolean
  canSeeCostRates: boolean
  canSeePrivateNames: boolean
  canApproveTimesheets: boolean
  canManageBilling: boolean
  canViewAuditLog: boolean
  isMasquerading: boolean
}

export function can(role: Role, key: PermissionKey): boolean {
  const parts = key.split(':')
  if (parts.length !== 2) return false
  const [resource = '', action = ''] = parts
  if (!Object.hasOwn(accessPermissions, resource)) return false
  const actions: Record<string, Role | undefined> =
    accessPermissions[resource as keyof typeof accessPermissions]
  const lowest = Object.hasOwn(actions, action) ? actions[action] : undefined
  return lowest !== undefined && accessRoles.indexOf(role) >= accessRoles.indexOf(lowest)
}

export function isOwnerOrAdmin(role: Role | null | undefined): boolean {
  return role === 'owner' || role === 'admin'
}

export function canSeeBillableRates(role: Role): boolean {
  return role === 'manager' || role === 'admin' || role === 'owner'
}

export function canSeeCostRates(role: Role): boolean {
  return isOwnerOrAdmin(role)
}

export function canSeePrivateNames(role: Role): boolean {
  return role === 'owner'
}

export function canMasqueradeAs(actorRole: Role, targetRole: Role): boolean {
  const targetRank = accessRoles.indexOf(targetRole)
  return (
    can(actorRole, 'masquerade:use') &&
    targetRank >= 0 &&
    targetRank <= accessRoles.indexOf(actorRole)
  )
}

export function canReceiveOwnership(role: string, status: string): boolean {
  return role === 'admin' && status === 'active'
}

/**
 * Timesheet approval authority:
 * - `member` can NEVER approve or return any week.
 * - `manager` can approve or return ONLY a `member`'s week (never self, never another manager/admin/owner).
 * - `admin` and `owner` can approve or return ANY member's week (including their own).
 */
export function canApproveTimesheetFor(
  actorRole: Role,
  actorMembershipId: number,
  targetRole: Role,
  targetMembershipId: number
): boolean {
  // Require an active reviewer, a subject in the same company and no masquerade.
  if (isOwnerOrAdmin(actorRole)) return true
  if (actorRole === 'manager') {
    return actorMembershipId !== targetMembershipId && targetRole === 'member'
  }
  return false
}
```

### Complete Server-Side Field Projection Table (Enforced in Transformers/Services)

| Entity.Field | `member` | `manager` | `admin` | `owner` |
| --- | --- | --- | --- | --- |
| `Client.name` (when `isPrivate === true`) | `codeName` | `codeName` | `codeName` | real `name` |
| `Client.codeName` and `Project.codeName` (private records) | **omitted** | **omitted** | **omitted** | `codeName` |
| `Project.name` (when `isPrivate === true`) | `codeName` | `codeName` | `codeName` | real `name` |
| Private `Client.notes`, private `Project.code` and private `Project.notes` | **omitted** | **omitted** | **omitted** | real value |
| `Project.hourlyRateMinor`, `budgetFeeMinor`, `billingModel` | **omitted** | included | included | included |
| `ProjectAssignment.hourlyRateMinor` | **omitted** | included | included | included |
| `MemberProfile.defaultBillableRateMinor` | **omitted** | included | included | included |
| `MemberProfile.defaultCostRateMinor` | **omitted** | **omitted** | included | included |
| `TimeEntry.billableRateMinor` | **omitted** | included | included | included |
| `TimeEntry.costRateMinor` | **omitted** | **omitted** | included | included |
| `TimeEntry.isBillable` | included | included | included | included |
| `BudgetSummary` hours & billable fee fields | **omitted** | included | included | included |
| `BudgetSummary` `internalCostMinor`, `grossMarginMinor` | **omitted** | **omitted** | included | included |
| Fixed-fee budget spent, percent, burn status, and over-budget anomalies | **omitted** | **omitted** | included | included |

For fixed-fee projects, spent and burn depend on internal cost. Omit those fields and
all derived indicators for non-admins, including in reports, exports, filters, sorting,
anomalies and nested projections. Hours and the agreed fee remain visible to managers
where the normal projection permits them. Do not send placeholders that disclose the
underlying value. Managers may see time and T&M billable value, never cost rates,
cost-derived values or margins. Fixed-fee revenue has no per-person allocation, so
per-person margin and revenue are unavailable for fixed-fee work; omit them rather
than treating its revenue as zero. Show profitability only on the whole project summary.

All role decisions require an active membership in the selected company. The server
uses the effective actor for projections and enforces the real actor's read-only
masquerade restrictions before handling routes. Never use a client-supplied role.
Owner-only operations require the current active owner; ownership transfer requires
an active, verified and currently admitted admin target and retains exactly one active owner. The role and status helper alone cannot establish identity eligibility. Suspend and anonymise
memberships without deleting financial identities. Bootstrap the initial owner
through the privileged first-company transaction.

---

## 2. Duration Parsing, Formatting & Timer Math (`packages/shared/src/domain/duration.ts`)

```ts
export const MAX_ENTRY_MINUTES = 1440
export const LONG_TIMER_WARNING_MINUTES = 720

import { roundRatio, safeNumber } from '../lib/integerMath.js'

/** Parse trimmed clock, decimal-hour or unit input into whole minutes. */
export function parseDurationInput(raw: string): number | null {
  const s = raw.trim().toLowerCase()
  if (s.length === 0 || s.length > 32) return null
  let total: bigint
  const clock = /^(\d{0,2}):([0-5]\d)$/.exec(s)
  const units = /^(?:(\d+)\s*h(?:\s*(\d+)\s*m(?:in)?)?|(\d+)\s*m(?:in)?)$/.exec(s)
  if (clock) {
    total = BigInt(clock[1] || '0') * 60n + BigInt(clock[2]!)
  } else if (units) {
    total = units[3] !== undefined
      ? BigInt(units[3]) : BigInt(units[1]!) * 60n + BigInt(units[2] || '0')
  } else if (/^(?:\d+(?:\.\d+)?|\.\d+)$/.test(s)) {
    const [whole = '', fraction = ''] = s.split('.')
    const denominator = 10n ** BigInt(fraction.length)
    const numerator = BigInt((whole || '0') + fraction) * 60n
    // Reject values above 24 hours even if rounding would bring them back to 1440.
    if (numerator > 1440n * denominator) return null
    total = roundRatio(numerator, denominator)
  } else {
    return null
  }
  return total <= BigInt(MAX_ENTRY_MINUTES) ? safeNumber(total) : null
}

export function formatDuration(minutes: number, format: 'clock' | 'decimal'): string {
  if (!Number.isSafeInteger(minutes) || minutes < 0) throw new RangeError('Invalid minutes')
  const value = BigInt(minutes)
  if (format === 'decimal') {
    const hundredths = roundRatio(value * 100n, 60n)
    return `${hundredths / 100n}.${String(hundredths % 100n).padStart(2, '0')}`
  }
  return `${value / 60n}:${String(value % 60n).padStart(2, '0')}`
}

/** Canonical UTC timestamps are Date#toISOString() values. */
function utcMillis(value: string): number {
  const ms = Date.parse(value)
  if (!Number.isSafeInteger(ms) || new Date(ms).toISOString() !== value) {
    throw new RangeError('Invalid UTC timestamp')
  }
  return ms
}

export function computeElapsedMinutes(startUtcIso: string, stopUtcIso: string): number {
  const diff = BigInt(utcMillis(stopUtcIso)) - BigInt(utcMillis(startUtcIso))
  if (diff < 0n) throw new RangeError('Stop precedes start')
  const rounded = safeNumber(roundRatio(diff, 60_000n))
  return Math.max(1, rounded)
}

export function clampTimerDuration(
  priorMinutes: number,
  elapsedMinutes: number
): { durationMinutes: number; wasCappedAt24Hours: boolean } {
  if (!Number.isSafeInteger(priorMinutes) || priorMinutes < 0 || priorMinutes > MAX_ENTRY_MINUTES ||
      !Number.isSafeInteger(elapsedMinutes) || elapsedMinutes < 1) {
    throw new RangeError('Invalid timer duration')
  }
  const sum = BigInt(priorMinutes) + BigInt(elapsedMinutes)
  return sum > BigInt(MAX_ENTRY_MINUTES)
    ? { durationMinutes: MAX_ENTRY_MINUTES, wasCappedAt24Hours: true }
    : { durationMinutes: safeNumber(sum), wasCappedAt24Hours: false }
}

/** Stop using the actual elapsed milliseconds to detect a cap before rounding. */
export function computeTimerStop(
  priorMinutes: number,
  startUtcIso: string,
  stopUtcIso: string
): { durationMinutes: number; wasCappedAt24Hours: boolean } {
  const elapsed = computeElapsedMinutes(startUtcIso, stopUtcIso)
  const result = clampTimerDuration(priorMinutes, elapsed)
  const actualMs = (BigInt(utcMillis(stopUtcIso)) - BigInt(utcMillis(startUtcIso))) +
    BigInt(priorMinutes) * 60_000n
  return {
    durationMinutes: result.durationMinutes,
    wasCappedAt24Hours: result.wasCappedAt24Hours || actualMs > BigInt(MAX_ENTRY_MINUTES) * 60_000n,
  }
}
```

All public numeric inputs must be validated at the API boundary. Positive decimal
input that rounds to zero is a valid parse result but cannot create or edit a stopped
entry. Only an explicitly cleared cell or literal `"0"` deletes a single entry.
A timer segment rounds to the nearest minute, with a one-minute minimum for each
stop. Invalid or backwards timestamps fail the mutation and leave the timer intact.
Use `computeTimerStop` with server timestamps and add prior stopped minutes exactly once.
The cap notice uses actual elapsed time, including a partial minute above the cap. A stop
locks the membership and target and checks the expected entry ID and version before
changing it. A stale stop must never stop a newer timer. A start locks the membership
and switches the current timer in commit order. Resume validates ownership,
current project access, week and billing locks, and active project, client and task.
Serialise concurrent starts per company and membership, stop the prior timer and
start the new one in the same transaction. Matching retries identify the original operation and refresh current timer state; distinct starts may switch the timer in commit order. Failed starts
leave the prior timer running. Deleting a running entry stops and clamps it before
soft deletion in the same transaction. Restore returns a stopped entry and checks its
week lock. Suspension stops the timer and revokes sessions in the same transaction.

### Mandatory duration tests

`"0"→0`, `"0:00"→0`, `":01"→1`, `":45"→45`, `"0:45"→45`, `"1:05"→65`,
`"1:30"→90`, `"24:00"→1440`, `"24:01"→null`, `"1:60"→null`, `"1:5"→null`,
`"1.5"→90`, `".25"→15`, `"1.33"→80`, `"1.025"→62`, `"24.001"→null`,
`"0.001"→0`, `"90m"→90`, `"1h 30m"→90`, `"1h30m"→90`,
`"-1"→null`, `""→null`, `"abc"→null`. Test canonical, invalid and backwards
timestamps, 29/30-second rounding, resumed timers at the cap, 24h plus one second,
and stale stop races.

---

## 3. Billing Rounding & Money Math (`rounding.ts` & `budgetMath.ts`)

All public numbers are non-negative safe integers unless explicitly signed. Validate
limits at the API boundary and before converting database values to numbers. Use
integer arithmetic for products, ratios and rounding. The snippets use BigInt
internally and return safe numbers; reject overflow rather than lose precision.
Place the following helpers in `packages/shared/src/lib/integerMath.ts` and import
them in the domain modules that use them. Store monetary totals as bounded 64-bit
integers with a lossless database adapter.

```ts
export function nonNegativeInteger(value: number): bigint {
  if (!Number.isSafeInteger(value) || value < 0) throw new RangeError('Invalid integer')
  return BigInt(value)
}

export function safeNumber(value: bigint): number {
  if (value < 0n || value > BigInt(Number.MAX_SAFE_INTEGER)) {
    throw new RangeError('Integer outside the safe range')
  }
  return Number(value)
}

export function roundRatio(numerator: bigint, denominator: bigint): bigint {
  if (numerator < 0n || denominator <= 0n) throw new RangeError('Invalid ratio')
  return (numerator + denominator / 2n) / denominator
}
```

```ts
import { nonNegativeInteger, roundRatio, safeNumber } from '../lib/integerMath.js'

export const ROUNDING_INCREMENTS = [1, 6, 15, 30] as const
export type RoundingIncrement = (typeof ROUNDING_INCREMENTS)[number]
export const ROUNDING_MODES = ['up', 'nearest'] as const
export type RoundingMode = (typeof ROUNDING_MODES)[number]

export const SUPPORTED_CURRENCIES = [
  'GBP', 'USD', 'EUR', 'CAD', 'AUD', 'NZD', 'CHF', 'SEK', 'NOK', 'DKK',
] as const
export type CurrencyCode = (typeof SUPPORTED_CURRENCIES)[number]

export function roundBillableMinutes(
  minutes: number,
  increment: RoundingIncrement,
  mode: RoundingMode
): number {
  const value = nonNegativeInteger(minutes)
  if (!ROUNDING_INCREMENTS.includes(increment) || !ROUNDING_MODES.includes(mode)) {
    throw new RangeError('Invalid rounding policy')
  }
  if (value === 0n) return 0
  const step = BigInt(increment)
  const count = mode === 'up' ? (value + step - 1n) / step : roundRatio(value, step)
  // Positive entries have a minimum charge of one increment.
  return safeNumber((count < 1n ? 1n : count) * step)
}

export function computeAmountMinor(minutes: number, rateMinor: number): number {
  return safeNumber(roundRatio(nonNegativeInteger(minutes) * nonNegativeInteger(rateMinor), 60n))
}
```

### Mandatory rounding tests

- `inc=1`: `0→0, 1→1, 14→14`
- `inc=15, up`: `0→0, 1→15, 15→15, 16→30, 30→30, 31→45`
- `inc=15, nearest`: `0→0, 1→15, 7→15, 8→15, 15→15, 22→15, 23→30, 30→30`
- `inc=6, up`: `0→0, 1→6, 6→6, 7→12`
- `inc=6, nearest`: `0→0, 1→6, 2→6, 8→6, 9→12`
- Round amounts half up per entry after rounding minutes. At 1 minor unit/hour,
  two 30-minute entries each cost 1 minor unit and total 2. Never round a group total.

### Budget Summary & Burn Status (`budgetMath.ts`)

```ts
import { nonNegativeInteger } from '../lib/integerMath.js'

export type BudgetType = 'none' | 'total_hours' | 'total_fee'
export type BudgetBurnStatus = 'none' | 'ok' | 'approaching' | 'over'

export function getBudgetBurnStatus(spent: number, ceiling: number | null): BudgetBurnStatus {
  const used = nonNegativeInteger(spent)
  if (ceiling === null) return 'none'
  const limit = nonNegativeInteger(ceiling)
  if (limit === 0n) throw new RangeError('Budget ceiling must be positive')
  if (used > limit) return 'over'
  if (used * 100n >= limit * 80n) return 'approaching'
  return 'ok'
}
```

Choose the following model and budget pairs. `project_rate` and `person_rate`
accept all three types. `non_billable` accepts `none` or `total_hours` and
always includes non-billable time in the hours budget. `fixed_fee` requires
`total_fee`. Validate the complete merged state on create and update.

Total budgets include all non-deleted entries for the project. Exclude running
segments until stopped; their previously stopped minutes remain recorded. Hour
budgets sum raw minutes, filtering out non-billable entries unless
`budgetIncludesNonBillable` is true.

For a T&M fee budget, sum per-entry amounts for billable T&M snapshots. For a fixed
fee budget, sum raw-minute internal cost, excluding non-billable entries unless
`budgetIncludesNonBillable` is true. Fixed-fee projects require a positive
`budgetFeeMinor` representing the agreed contract fee. Never round fixed-fee
minutes. Fixed-fee spend, burn status, percentage and over-budget anomalies are
cost-derived and restricted to admins and owners. Other roles receive no such fields.

For T&M entries, use the stored billed minutes while linked to a batch, otherwise
round raw minutes using the current company policy. Multiply by the entry's
snapshotted rate. Sum the individually rounded amounts. Unbilled values use only
eligible unbilled entries. Internal cost always uses raw minutes and the
snapshotted cost rate, including non-billable entries. Admin/owner non-fixed project
margin is the value of billable T&M snapshots minus all internal cost, even if the
current project model has changed to non-billable. A project with no billable T&M
snapshots has margin equal to negative internal cost. Fixed-fee project margin
is the agreed fee minus all internal cost. Use checked integer sums and signed safe
bounds for margins. A fixed fee has no person-level allocation.
Percent used is the floor of `spent * 100 / ceiling` using integer arithmetic.
Show no percentage for a missing budget.

## 4. Rate Resolution (`packages/shared/src/domain/rateResolution.ts`)

```ts
import { nonNegativeInteger } from '../lib/integerMath.js'

export type BillingModel = 'non_billable' | 'project_rate' | 'person_rate' | 'fixed_fee'

export interface RateResolutionInput {
  billingModel: BillingModel
  projectTaskIsBillable: boolean
  isBillable?: boolean
  projectHourlyRateMinor: number | null
  assignmentHourlyRateMinor: number | null
  memberDefaultBillableRateMinor: number
  memberDefaultCostRateMinor: number
}

export function resolveEntryRates(input: RateResolutionInput): {
  billingModel: BillingModel
  isBillable: boolean
  billableRateMinor: number
  costRateMinor: number
} {
  const costRateMinor = input.memberDefaultCostRateMinor
  nonNegativeInteger(costRateMinor)
  const billingModel = input.billingModel
  if (billingModel === 'non_billable') {
    if (input.isBillable === true) throw new RangeError('Non-billable project')
    return { billingModel, isBillable: false, billableRateMinor: 0, costRateMinor }
  }
  const isBillable = input.isBillable ?? input.projectTaskIsBillable
  if (!isBillable) return { billingModel, isBillable, billableRateMinor: 0, costRateMinor }
  let rate: number
  switch (billingModel) {
    case 'project_rate':
      if (input.projectHourlyRateMinor === null) throw new RangeError('Project rate required')
      rate = input.projectHourlyRateMinor
      break
    case 'person_rate':
      rate = input.assignmentHourlyRateMinor ?? input.memberDefaultBillableRateMinor
      break
    case 'fixed_fee':
      rate = 0
      break
  }
  nonNegativeInteger(rate)
  return { billingModel, isBillable, billableRateMinor: rate, costRateMinor }
}
```

The project task's billable flag defaults from the task type when the project task
is created. An explicit entry override is permitted except on a non-billable
project. Require the project rate on every `project_rate` project. Zero is valid.
Use null for other models. Validate model/ceiling pairing and rates
when saving project settings. Rate snapshots include the billing model, billability,
billable rate and cost rate. Resolve on creation or an actual change of project,
task or billability, using the target member and current configuration. On a
project/task change without an explicit billability override, use the new task
default. Other edits preserve snapshots. Changes to project settings do not rewrite
existing snapshots. Bill from each entry's snapshot, including after a project
changes model or is archived. Once any entry has existed on a project, including
soft-deleted entries, prohibit switching into or out of `fixed_fee`. For a
fixed-fee project, also prohibit changes to its contracted `budgetFeeMinor` after that point. Before the first entry these
settings may be changed together with their required pairing. Once set, changing `clientId` returns
`409 E_PROJECT_HISTORY_LOCKED` to preserve historical client attribution.
T&M and non-billable model changes remain
permitted, with existing entry snapshots unchanged.

Each batch records immutable financial lines with entry IDs, raw and billed
minutes, rate and rounded amount, plus the batch currency, rounding policy and
approval requirement. Labels are live role-projected references and notes are
not copied. The batch total is the sum of its lines. Voiding releases the entries
and their current billed minutes while preserving the original lines and totals.
Rebilling creates new lines from the then-current eligible snapshots. Lock entries and their weeks consistently when creating or
voiding batches, editing entries or unlocking weeks. Reject duplicate entry IDs.
The company currency is immutable after setup. Do not reinterpret existing minor units.

## 5. Timesheet Week State Machine (`packages/shared/src/domain/timesheetLifecycle.ts`)

```ts
export type TimesheetStatus = 'draft' | 'submitted' | 'returned' | 'approved'

export function isWeekLockedForMember(status: TimesheetStatus | undefined): boolean {
  return status === 'submitted' || status === 'approved'
}

export const ALLOWED_TIMESHEET_TRANSITIONS: Record<TimesheetStatus, readonly TimesheetStatus[]> = {
  draft: ['submitted'],
  submitted: ['draft', 'returned', 'approved'],
  returned: ['submitted'],
  approved: ['draft'],
}
```

An absent week is draft. Submission requires an owned, non-empty week without
running timers. Withdrawal is by its member while submitted. Approval and return
require `canApproveTimesheetFor` and a submitted week. Admin/owner unlock requires
a reason and no billed entries. Billed entries remain immutable even when approval
is disabled. The approval setting controls whether new billing requires an
approved week and whether submission is offered. Existing submitted and approved
weeks stay locked when it changes, and outstanding submissions can still be
withdrawn, returned or approved. A batch retains its approval requirement at
creation. Enabling approval does not retrospectively invalidate earlier batches.
A submitted week stays reviewable after the member loses access. A draft or
returned week still needs its active member to submit it. Never fabricate a
submission on suspension or anonymisation.

Serialise all changes affecting a week against submission, approval, billing and
unlock, including creation into an absent week and moves between weeks. Acquire the SQLite writer lock before checking or creating weeks. Check the old and new week locks and the entry
version inside the transaction. Week start, timezone and currency are fixed at setup.

Week keys are derived from the fixed week start and the entry's calendar date.

## 6. Pinned Edge-Case Rulings

| # | Edge Case | Exact Behaviour |
| --- | --- | --- |
| 1 | **Week Grid cell with 2+ entries on same `(project, task, date)`** | Cell sums all entries for display and shows a count pill (`•2`). Inline text input is **disabled** on multi-entry cells; clicking opens a **Cell Entries Popover** listing each individual entry (duration + notes + edit/delete + "+ Add another entry"). **NEVER silently merge or destroy notes.** |
| 2 | **Week Grid single-entry cell cleared (`""` or `"0"`)** | Soft-deletes that single entry if unlocked, unbilled and not running. Offer a 10-second Undo toast and an untimed Deleted entries recovery surface. Restore with the tombstone version and current authorisation. Other zero-valued inputs are invalid and never delete. |
| 3 | **Week Grid edit on a running timer cell** | Cell shows pulsing timer badge and is read-only until stopped (click Stop inside the cell or header pill first). |
| 4 | **Changing `Project.billingModel` when entries already exist** | Allowed for `manager`+ subject to the fixed-fee guard in section 4 (`409 E_PROJECT_FIXED_FEE_HISTORY_LOCKED`). Existing entries keep their snapshotted `billingModel`, `billableRateMinor`, `costRateMinor` and `isBillable`. New entries immediately follow the new `billingModel`. |
| 5 | **Archiving (`DELETE`) a `Client` that has active `Projects`** | **Refused** with `409 E_CLIENT_HAS_ACTIVE_PROJECTS`. User must archive the client's active projects first (explicit, prevents accidental mass-archival). |
| 6 | **Archiving (`DELETE`) a `Project` that has a running timer** | **Refused** with `409 E_PROJECT_HAS_RUNNING_TIMER` (stop active timers first so no orphaned running timer exists on an archived project). |
| 7 | **Archiving a `Project` that has historical / unbilled entries** | **Allowed.** Sets `projects.deleted_at = now`. Blocks new entries and timers (`409 E_PROJECT_ARCHIVED`). Historical entries, approvals, reports, budgets and batches remain available. Eligible historical T&M entries can still be billed. |
| 8 | **Restoring (`POST /restore`) a `Project` whose `Client` is archived** | **Refused** with `409 E_CLIENT_ARCHIVED` (restore the client first). |
| 9 | **Switching `Project.assignmentMode` from `all_members` to `assigned_only` or removing a member's assignment** | Historical entries remain visible to that member in their own past weeks and to managers in reports. Member can no longer create new entries or start or resume timers on that project (`403 E_PROJECT_NOT_ASSIGNED`). |
| 10 | **Suspending a `Member` who has a running timer** | Inside the suspend transaction, automatically stop their running timer first (clamped to 24h), write an `audit_events` row (`timer.auto_stopped_on_suspend`), then suspend membership and revoke sessions. |
| 11 | **Anonymising a `Member` (`POST /members/:userId/anonymise`)** | Requires `admin`+ and **password confirmation proof**. Refuse the company owner with `409 E_OWNER_CANNOT_BE_ANONYMISED`. In one transaction stop and clamp any running timer, suspend access, scrub identifying names, email, personal notes and identifying audit or receipt projections, and revoke sessions and invitations. Recheck global account scope before changing an account. Retain the membership, hours, rates, project links and batch history. An anonymised identity cannot be restored. |
| 12 | **Restoring a soft-deleted `TimeEntry` after its week was submitted/approved** | **Refused** with `409 E_TIMESHEET_WEEK_LOCKED`. |
| 13 | **Editing `spentDate` of an unlocked entry into a `submitted` or `approved` week** | Server validates BOTH the old `spentDate`'s week AND the new `spentDate`'s week; if either is locked, refuse with `409 E_TIMESHEET_WEEK_LOCKED`. |
| 14 | **DST transitions & timezones** | `spent_date` and `week_start_date` are pure calendar `YYYY-MM-DD` strings (never shifted by timezone). `companyToday` is computed as `DateTime.now().setZone(company.timezone).toISODate()` (or `TIMELENS_FIXED_TODAY` in dev/test). `timer_started_at` is always UTC ISO-8601 (`Date#toISOString()`). |
| 15 | **Overnight timer running > 12h / > 24h** | Running timer `>= 12h` displays amber warning badge in `RunningTimerPill`. Stopping with total actual time `> 24h` caps the entry at `1440` minutes (`wasCappedAt24Hours: true`) and displays an inline review notice. |
| 16 | **Concurrent timer starts (2 tabs or double-click)** | Serialised by DB transaction + partial unique index `idx_time_entries_single_running_timer` + `request-deduplication`. Distinct starts switch in commit order, leaving exactly one running timer. A matching retry identifies the committed operation without switching again. Refresh current timer state. |
| 17 | **Sending a fixed setup field to `PATCH /settings`** | Reject `weekStartsOn`, `timezone` or `currencyCode` with `422 E_VALIDATION_ERROR`, even before the first entry. |
| 18 | **Admin editing another member's unlocked entry** | Allowed for `admin`/`owner` on draft/returned unbilled entries; writes transactional `audit_events` (`time_entry.admin_updated` / `time_entry.admin_deleted`) with `actorId` and `subject: { type: 'time_entry', id }`. |
| 19 | **CSV formula injection** | Use the text and typed-number rules below at the server’s single CSV writer. |
| 20 | **Read-only masquerade on Track / Timer / Approvals** | The server blocks product mutations and sensitive reads while masquerading with `403 E_MASQUERADE_ACTION_BLOCKED` and `blockedBy` of `view_only`, `sensitive` or `mutation_not_allowed`. Sensitive routes include events, approvals, reports, billing, audit, members, invitations, admissions and diagnostics. Control stop remains available to the real session. Frontend disables write controls while `accessGrant.isMasquerading === true`. |

### CSV cell formatting

Choose the writer once at the first audit download in 1.4, using [10](./10-OSS-ADOPTION.md) and [04 §8](./04-API-CONTRACTS-AND-ERRORS.md#8-audit-and-csv). Reuse it for reports and billing. The server projects and types the authorised columns first. A text field remains text even if it resembles a number. Only already validated numeric fields can bypass text escaping. Never infer the type by parsing user input.

| Fixture | Required CSV field before row assembly |
| --- | --- |
| Validated numeric `-12` | `-12` |
| Text `-12` or `=1+1` | `'-12` or `'=1+1` |
| Text starting with tab, CR or LF, or a formula marker after whitespace, control or format characters | Prefix one apostrophe to the original text, then apply CSV quoting. Include `= + - @` and `＝ ＋ － ＠`. |
| Text `Zoë, "李"` | `"Zoë, ""李"""` |
| Ordinary text, including an existing protective apostrophe | Keep it unchanged except for necessary CSV quoting. |

Use commas and CRLF, UTF-8 without a BOM and the exact headers from 04. Check multiline fields and the first header byte. Verify `Zoë` and `李` survive a UTF-8 reader. If a candidate writer fails a fixture, use one local server encoder. Never pre-escape a value and then send it through another formula handler.
