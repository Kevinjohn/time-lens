# 05 — Frontend UX, State Management, Query Keys & Accessibility Blueprint

All frontend code lives in `apps/frontend/src/` using React 19, TypeScript 5.9, Vite 8, Tailwind CSS v4, `@base-ui/react`, React Router 7, TanStack Query + `@tuyau/react-query`, Zustand 5, and Paraglide JS.

---

## 1. Complete Route Tree (`apps/frontend/src/router.tsx`)

| Path | Component | Guard | Fallback Redirect |
| --- | --- | --- | --- |
| `/setup` | `FirstCompanySetupScreen` | `bootstrap.setupAllowed` | Identity gate or `/track` |
| `/sign-in` | `SignInScreen` | Unauthenticated only | `/track` |
| `/sign-up` | `SignUpScreen` | Unauthenticated + `openSignUpAllowed` | `/sign-in` |
| `/forgot-password` | `ForgotPasswordScreen` | Public | — |
| `/reset-password` | `ResetPasswordScreen` | Reads `#token=` fragment from `window.location.hash` | — |
| `/verify-email` | `VerifyEmailScreen` | Reads `#token=` fragment | — |
| `/confirm-email-change` | `ConfirmEmailChangeScreen` | Consume the email change fragment | Account gate |
| `/invitation` | `AcceptInvitationScreen` | Reads `#token=` fragment | — |
| `/admission-pending` | `AdmissionPendingScreen` | Authenticated, verified, admission pending | Identity gate or `/track` |
| `/` | Redirect | Authenticated + admitted | `/track` |
| `/track` | `TrackScreen` (`?view=day\|week&date=YYYY-MM-DD&membershipId=number` with authorised member filter) | `member`+ | `/sign-in` |
| `/approvals` | `ApprovalsScreen` (`?tab=pending\|unsubmitted\|approved`) | `manager`+ | `/track` |
| `/projects` | `ProjectsScreen` | `member`+ (members see assigned list, zero money) | `/track` |
| `/projects/:projectId` | `ProjectDetailScreen` | `manager`+ | `/projects` |
| `/reports` | `ReportsScreen` (`?tab=time\|unbilled`) | `manager`+ (`unbilled` requires `admin`+) | `/track` |
| `/billing-batches/:batchId/print` | `BillingBatchPrintScreen` | `admin`+ (standalone print shell, no sidebar) | `/reports` |
| `/clients` | `ClientsScreen` | `manager`+ | `/track` |
| `/tasks` | `TaskTypesScreen` | `manager`+ | `/track` |
| `/team` | `TeamScreen` (`?tab=members\|invitations\|admissions`) | `admin`+ | `/track` |
| `/settings` | `SettingsScreen` (`?tab=company\|data\|audit\|diagnostics`) | `admin`+ | `/track` |
| `/account` | `AccountScreen` | `member`+ | `/sign-in` |
| `/help` | `HelpScreen` | `member`+ | `/sign-in` |

Resolve bootstrap before rendering protected screens. On `E_MULTIPLE_COMPANIES` show the operator guidance from 04 and do not select a company or offer setup. Use `accountState` to
distinguish `signed_out`, `unverified`, `pending`, `denied` and `admitted`.
Route signed-out users to `/sign-in`, unverified users to verification and
pending users to `/admission-pending`. Denied or suspended accounts see an
access message with sign-out and retry, without redirecting between sign-in
and Track. Direct a suspended member to ask an owner or admin to restore
access. Never suggest another invitation for an existing account. While
bootstrap is pending, show loading without flashing a denial or private data.
Match the page title to the visible state. Offer `/setup` only when `setupAllowed` is true. Establish the operator with `node ace timelens:bootstrap-owner <email>` and the privately shared single-use invitation. Account Kit verifies the address before the sole admitted operator creates the company. Never offer public ownership or an SMTP-dependent bootstrap link. Respect `openSignUpAllowed` and
`mailConfigured` from bootstrap. Consume token fragments once, remove them
from the address bar with history replacement, and show invalid or expired
links with a recovery path.

Use `session` for the real account and `effectiveMember` for the viewed member. Derive navigation from the server-projected role and enforce permission on the server. The banner uses
`effectiveMember.fullName`, `effectiveMember.role` and
`masquerade.expiresAt`. The idle signed-in context is also supplied in
`masquerade.context`. During masquerade, allow only the documented nonsensitive
read routes and the stop-viewing and sign-out controls. Redirect sensitive routes to
Track before fetching. Apply the same allowlist to navigation, commands and
shortcuts. Refresh bootstrap after identity changes or access loss before
rendering the next route. Broadcast identity-change hints to other tabs and
refresh bootstrap on window focus. Never trust a broadcast as identity evidence
or send credentials or context values through it. Viewing spans all sessions
of the operator account. Revalidate bootstrap on a stream close and while
viewing on focus, expiry and the fallback interval. A mode change discards
the old identity’s cache and pending results before rendering again.

Use `POST /account/masquerade/stop` with the current observed context.
On 204 clear viewed data and fetch bootstrap. If bootstrap reports multiple
companies, block the product, show the operator guidance and use only the
real session’s limited control context for Stop and sign-out. Do not display
a target name. A changed context always requires a fresh, deliberate stop.

For verified, eligible applicants awaiting admission, show **Request access**
until `admissionRequested` is true. Send `POST /account/request-admission`,
then show the waiting state with a refresh action. After an interruption,
reload bootstrap and allow an explicit retry. Sign-in alone does not submit
an application. Declined and suspended accounts cannot reapply this way.

When `provisioningPending` is true, explain that approval is complete and
offer **Finish joining** on the pending page. Send `POST /account/provision-membership`
and refresh bootstrap. This remains available for existing interrupted decisions.
If automatic grant recovery fails after successful sign-in, keep the session
and refresh bootstrap. Offer **Finish joining** only while still eligible and
missing a grant. If status cannot be read, offer a status refresh and keep
company content hidden. Never repeat sign-in to retry provisioning.
Fresh approvals provision in the same transaction. A failed transactional
approval leaves the application undecided. Refresh before retrying. If the response is uncertain or
a follow-up fails, refresh the list or bootstrap to establish
the current state before offering another decision. Never send an approved
account without an active membership to Track. For `E_ADMISSION_POST_COMMIT`
explain that the change was saved but follow-up failed. Do not repeat it.

If SMTP is unconfigured, hide open registration and self-service mail actions
and explain how to contact the operator for access or recovery. A one-time
invitation creates a new account. Existing users sign in instead. After a lost
invitation or admission response, reload its list before offering another
action. Resending replaces the previous link. The server chooses delivery.
Show a returned link once to the authorised issuer for private sharing and
clear it on dismissal or identity change. If `linkUnavailable` is true, explain
that the invitation was saved, reload the list and offer an explicit resend
to get a replacement link. For a confirmed mail failure, offer an explicit
resend by mail. For an uncertain outcome, refresh
the list and reconcile before offering another action. Never recover a link
from the list or retain it in a cache, log or notification.

Optional public sign-up collects full name and email. The address holder sets the password when verifying the email. Show this flow only when open registration is enabled.

Default to Light. Offer Light, Dark and System in the account display preferences.
Respect reduced motion. Through 767px use the navigation sheet and stack forms.
Above that width use the desktop sidebar. Initially collapse it to the icon rail
through 1023px or at heights up to 480px. Honour an explicit desktop choice.
Use TimeLens-specific device keys for theme and desktop sidebar preferences.
If storage is unavailable, fall back to Light and the viewport defaults.
Keep the seven-day grid horizontally scrollable within its labelled region,
without making the page scroll sideways.

### First usable journey

Deliver operator bootstrap and company setup, then a client, project and active task. Invite a colleague and verify their manual Day entry and confirmed totals after reload in 0.5. Add the timer in 1.1 and inline Week Grid corrections in 1.2. Follow 07 for administration, budgets, review and billing. Keep the route guards and server permissions active at each stage.

Generate the Tuyau client types from the backend using the CapacityLens codegen workflow. Run the backend client type-check and frontend type-check against the generated contract when routes or DTOs change.

---

## 2. Shell, Navigation, Timer Pill & Keyboard Shortcuts

### 2.1 AppShell Layout (`AppShell.tsx`)
1. **MasqueradeBanner** (top full-width sticky amber strip, rendered only when viewing): shows `Viewing as {name} ({role}) — read-only · {mm:ss} left` using authoritative bootstrap context, with **Stop viewing**. There is no extension action. Refresh bootstrap on expiry or context conflict.
2. **AppSidebar** (12rem expanded, 3.5rem icon rail, mobile sheet through 767px):
   - Top brand header: TimeLens logo + Company name
   - Group *Work*: **Track** (`/track`), **Approvals** (`/approvals`, `manager`+, shows pending integer badge), **Projects** (`/projects`), **Reports** (`/reports`, `manager`+)
   - Group *Manage*: **Clients** (`/clients`, `manager`+), **Tasks** (`/tasks`, `manager`+), **Team** (`/team`, `admin`+), **Settings** (`/settings`, `admin`+)
   - Bottom footer: **Command Palette** (`Cmd+K`), **My Account** (`/account`), **Help** (`/help`), **Sign out**
3. **Top Utility Bar (inside main column):**
   - Left: page title + view tabs
   - Right: **`RunningTimerPill`** (visible whenever `activeTimer !== null`): green pulsing indicator, `Project · Task`, live ticking `HH:MM:SS` (`tabular-nums`), amber `12h+` warning icon if `elapsedMinutes >= 720`, and **Stop** button (disabled while masquerading).

### 2.2 Global & Screen Keyboard Shortcuts
Disable screen shortcuts in editable controls and overlays. Scope single-character
shortcuts to a labelled, focusable Track shortcuts region, with an accessible way
to leave it. Do not intercept arrow keys inside grid cells or other controls.
Provide equivalent visible controls and document the shortcuts in Help. Do not
intercept native text undo. `Cmd/Ctrl+K` and `Escape` remain available where
appropriate. Disable write shortcuts in read-only viewing mode.
- `Cmd/Ctrl + K`: Open `CommandPalette` (jump to permitted routes, quick-start an eligible project/task pair from the last 5, submit the current week when allowed)
- `N`: Focus Quick Add project combobox on `/track` Day view
- `T`: Jump to `companyToday` on `/track`
- `ArrowLeft` / `ArrowRight`: Previous / Next day (Day view) or week (Week view) on `/track`
- `D` / `W`: Switch Day / Week tab on `/track`
- `S`: Stop the displayed timer using its identity and version, or resume the most recent eligible entry on the current day when none is running.
- Delete undo is available from the toast and an untimed recovery surface. Do not override browser or editor undo.

---

## 3. Screen-by-Screen Exact UX Contracts

### 3.1 Track — Day View (`/track?view=day&date=YYYY-MM-DD`)
- **Week Strip Header:** 7 clickable day buttons (Mon–Sun or Sun–Sat per `company.weekStartsOn`) showing day name, date number, and daily logged total (`formatDuration(minutes, company.timeFormat)`), plus week total on the right and **Week Status Pill** (`Draft` / `Submitted` / `Returned` / `Approved 🔒`).
- **Returned Banner:** If week status is `'returned'`, display high-contrast amber alert with `reviewedByName` + `returnNote`.
- **Quick Entry Bar** *(hidden if week is locked, masquerading or viewing another member)*:
  - Project combobox (searchable, grouped by Client; shows only active accessible projects)
  - Task select (populates active `ProjectTask`s for chosen project; auto-selects first active task)
  - Notes text input (`maxLength=2000`, placeholder `"What did you work on?"`)
  - Duration input (`parseDurationInput` validated on blur/Enter; leaving blank + clicking **Start timer** starts a live timer; typing e.g. `1:30` + pressing Enter saves a manual entry!)
  - Primary button changes between **Start timer** (empty duration) and **Log time** (valid positive duration). Disable submission for invalid input or missing eligible project/task. Keep the entered values and show an associated error until corrected.
- **Entries List:** Chronological in server order (`spentDate ASC, createdAt ASC, id ASC`), each row displays:
  - Project colour dot + `Client · Project` + `Task` badge + `Billable` subtle dot + Notes
  - Right side: formatted duration (or live ticking `HH:MM:SS` if running), **Play/Stop** button, **Edit** button (opens `EntryEditorDialog`), **Delete** button (soft-delete with Undo and untimed recovery). Show the applicable lock reason for submitted, approved or billed rows instead of write controls. Stop targets the displayed timer ID and version. When viewing another member, show only authorised edit and delete controls for unlocked entries; never offer timer controls for that member. The shell timer always refers to the current effective member. An admin may add a manual entry for an authorised member using that member’s scoped catalogue in the versioned member view. Managers have read-only access to another member’s entries. Do not offer resume for an unavailable project or task. Show Stop for the actor’s own running row. Hide Edit and Delete until it stops. The API still normalises an authorised direct deletion atomically.
- **Entry editor:** Edit date, project, task, duration, billable flag and notes with the latest confirmed version. Preserve historical project/task choices when editing an existing entry; changing them requires an active accessible pair. Show field errors, retain the draft on failure, and offer refresh and comparison on a version conflict.
- **Footer CTA:** When `company.approvalRequired === true` and week is `'draft'` or `'returned'` with `>= 1` entry: **Submit week for approval** button (disabled with tooltip if a timer is running in this week). When `'submitted'`: **Withdraw submission** button, even if approval was subsequently switched off.

### 3.2 Track — Week Grid (`/track?view=week&date=YYYY-MM-DD`)
- Keep the selected week and pending drafts when the viewport changes or the sidebar opens. A layout change alone must never navigate to another week or submit an edit.
- **Table Columns:** `Project · Task` | 7 Day columns (`Mon 14` through `Sun 20` for Monday start, Sunday through Saturday for Sunday start) | `Row Total` | Remove-empty-row action.
- **Row Set:** Union of (a) distinct `(projectId, projectTaskId)` pairs present in the week's entries, plus (b) locally pinned blank rows added via **+ Add row** or **Copy last week's rows** (stored in `uiStore.draftWeekRows[weekStartDate]`, never persisted until a cell has duration).
- **Exact Cell Interaction Contract (matches Edge Cases #1–#3 in Doc 02):**
  - **0 entries:** Editable text input only for an active accessible pair. On blur/Enter with valid positive duration → calls `POST /time-entries` with a pending cell draft. Deduplicate Enter followed by blur. Invalid text remains available for correction with an associated hint `"Try 1:30, 1.5, or 90m"`.
  - **1 stopped unlocked entry:** Editable text input displaying `formatDuration(entry.durationMinutes, timeFormat)`. On blur/Enter:
    - Same value → no-op.
    - New positive duration → calls `PATCH /time-entries/:id` with expected version, preserving `entry.notes`.
    - Only a trimmed empty string or literal `"0"` → calls `DELETE /time-entries/:id` with expected version, then offers Undo and untimed recovery. Show a validation error for `0:00`, `0m`, `0.00` and tiny decimals that round to zero. Never interpret a failed parse as deletion.
  - **2+ entries (multi-entry cell):** Read-only button showing summed duration + `•N` pill badge. Clicking opens **`CellEntriesPopover`** listing each individual entry with its duration, notes, Edit button, Delete button, and **+ Add entry** button. **NEVER merges entries.**
  - **Running timer in cell:** Displays live duration and a labelled Stop action targeting the displayed timer. For multiple entries, open the popover and identify the running entry. Disable editing, deletion and adding in the cell until the timer stops.
  - **Locked week or viewing mode.** Keep details readable through a focusable control with a visible lock reason. Never enable writes.
  - **Mixed cells.** A billed entry stays locked independently of the week. In a multi-entry cell expose the popover and determine every row’s actions separately. Keep eligible unbilled siblings editable. An archived pair with current assignment permits duration and note corrections on unlocked stopped entries only. Disable additions. After assignment loss explain why historical entries are read-only. Keep Stop available for the actor’s own timer after assignment loss.
- **Footer Row:** Daily column totals + weekly grand total + **Copy last week's rows** and the same conditional submission or withdrawal CTA as Day view. Copy intersects the previous week's rows with the current catalogue and pins blank rows only. Historical unavailable pairs remain visible and editable only on existing eligible entries.

### 3.3 Approvals (`/approvals`, `manager`+)
- **Pending Tab:** Paginated list of `submitted` weeks with person name, week range, total hours, billable %, anomaly badges (`>12h day`, `>120% capacity`, `Over-budget project` where authorised), inline **Approve** and **Return** buttons only when the review authority permits both, and **Review** (opens `WeekReviewDrawer` showing every entry & note). Use the detail response’s `canApprove` and the current week version. Fetch all detail pages before showing the complete review. Explain unavailable actions with an accessible text hint. Return requires a non-empty `returnNote`. Pending decisions remain available if approval is later switched off.
- **Unsubmitted Tab:** Week stepper (`← Last week | This week →`), paginated list of active members with no `submitted`/`approved` week + **Copy names** button (copies plain-text list to clipboard). Distinguish returned weeks from drafts and provide selectable text if clipboard access fails.
- **Approved Tab:** 25-row paginated list; `admin`+ sees **Unlock** button (opens `UnlockTimesheetDialog` requiring `reason`; disabled with tooltip if `hasBilledEntries === true`).

### 3.4 Projects (`/projects` & `/projects/:projectId`)
- **List (`/projects`):** 25-row paginated table, search box, Client filter, Active/Archived toggle. Columns: Colour + Client/Project + Code | Billing model (`manager`+) | Budget Burn Bar (`manager`+: green `<80%`, amber `80%–100%`, red `>100%` with exact `spent / ceiling` label) | Unbilled (`manager`+). For fixed-fee projects hide cost-derived burn from non-admins and omit hourly unbilled metrics for everyone.
- **Detail (`/projects/:projectId`, `manager`+):**
  - Header: Project metadata, Edit dialog and Archive/Restore button. Show the configured project rate and budget in the edit form where applicable. Rates apply to new entries; historical snapshots remain unchanged.
  - Summary KPI cards: (1) Budget Burn (`Spent / Budget` + `%`), (2) Hours (`Billable` vs `Non-billable`), (3) Unbilled T&M Value (`manager`+), (4) **Internal Cost & Gross Margin** (`admin`+ ONLY). Render only authorised fields. For fixed-fee projects show the authorised fee budget and raw hours. Fixed-fee cost and margin appear only for admins and owners. Show cost-derived burn status, spent amounts, percentages and anomalies only to admins and owners. Once any entry has existed, disable client changes and changes across the fixed-fee boundary, with an explanation. The server enforces this rule.
  - Tabs: **By Task** | **By Person** | **Time Entries** (50 most recent authorised entries) | **Tasks** (edit `ProjectTask`s and billable flags) | **Assigned Team** (edit `ProjectAssignment`s). Admins and owners may edit another member’s unlocked entries using the same versioned editor. Do not offer timer stop or resume for another member.

Load the paginated `member-options` picker for assignments and person filters. Keep the assigned-only project’s current selections and active task set across pages. Read the entire set at one project version before saving a replacement. A stale page forces a fresh comparison.

### 3.5 Reports & Billing Handoff (`/reports`, `manager`+)
- **Tab 1 — Time Report (`manager`+):** Filter bar (date presets + custom range, Client, Project, Task, Person, Billable, Billed), Group-by selector (`Client` / `Project` / `Task` / `Person`), summary table, **Export CSV** button (`GET /reports/time.csv`).
- **Tab 2 — Unbilled & Billing (`admin`+):**
  - Top panel: Filterable list of server-eligible unbilled, billable T&M entries grouped by Client & Project, with checkboxes per group and per entry (group selects the displayed page only), live rounding preview (`Raw` vs `Billed` minutes using the server’s per-entry preview), and **"Create billing batch (N entries · £X,XXX.XX)"** CTA → opens `CreateBillingBatchDialog` (requires unique `reference`, optional `notes`). Use the company currency. Require approved weeks only when approval is required. The list uses 200-row pages and totals for the whole authorised filter. Keep unique selected IDs across pages, up to 5,000. Request a server preview of the exact selection before confirmation. Show its canonical totals and send its `previewHash` for creation. Changes to the selection invalidate the preview. The server recomputes the hash from the ordered selection, versions, eligibility, amounts and settings on issue. If it differs, request a fresh preview and explicit confirmation. An unrelated revision does not invalidate the preview. Show conflicts without silently dropping entries. The approval policy and rounding are snapshotted on the batch.
  - Bottom panel: 25-row paginated table of past **Billing Batches** (`Locked` / `Voided`), with **Download CSV**, **Printable breakdown** (`/billing-batches/:id/print`), and **Void batch** for locked batches (opens `PasswordConfirmationDialog` + required `reason` and expected version). Display frozen line amounts and rounding with currently authorised names. Voiding preserves the historical breakdown and releases entries for billing again.

### 3.6 Clients, Tasks, Team, Settings
- **Clients (`/clients`), Task Types (`/tasks`):** 25-row paginated create, read, update, archive and restore with an Active/Archived filter. Never offer permanent deletion.
- **Team (`/team`, `admin`+):** Tabs for **Members** (edit role, employment type, weekly capacity, billable rate, cost rate, suspend/restore, sign out everywhere, **View as member**, anonymise), **Invitations** (invite form, copyable one-time invite link when `!mailConfigured`, resend, revoke), and **Admissions** (approve/decline pending sign-ups). Restrict actions to current server permissions. Suspension and anonymisation retain financial history. Anonymisation requires a reason and password proof; never offer it for the owner. Never restore an anonymised account. Show an authorised **View time** action for each member, opening their time entries with a membership filter. Managers may read team time, while only admins and owners may edit another member’s unlocked entries. In another member’s Track view, show the selected name and a return-to-own-time control. Allow explicit **Add stopped time** for authorised admins and owners, never timer starts, week submission or withdrawal on behalf of someone else. The owner uses a separate **Transfer ownership** flow with an active, verified and admitted admin, both membership versions and password proof. Exclude owner from the ordinary role picker. Refresh identity after transfer.
- After an interrupted member sign-out or ownership transfer, refresh access before showing the permitted directory and actions. Keep recovery guidance visible even when the dialog closes or the ownership control disappears. Never report success from a lost response. If access is lost, clear private details and use the current account gate. Follow §4.3 for transfer retries.
- Before suspension or member anonymisation, show counts of unsubmitted and returned weeks and unbilled time. Explain that only the active member can submit those weeks and that anonymisation permanently prevents that submission. Existing submissions can still be reviewed. Never silently submit or approve work.
- **Privacy controls:** Only owners may change privacy flags, private names or redaction labels. Require a nonempty redaction label for private records. Render projected names for everyone else, including in search, exports and historical views.
- **Settings (`/settings`, `admin`+):**
  - *Company tab:* Name, colour swatch, working days checkboxes, date style, time format (`1:30` vs `1.50`), billing rounding increment & mode, `approvalRequired` toggle.
  - *Data tab:* **Export JSON** (`admin`+), with a label indicating full owner export or redacted admin export. Download only authorised fields.
  - *Audit Log tab:* Keyset-paginated (`Load more`) timeline filterable by action prefix (`timesheet.`, `billing_batch.`, `project.`, `company.`, `membership.`), showing timestamp, actor (including System), effective actor where present, action, subject, and redacted JSON metadata popover. Include optional From and To dates and **Export CSV** for the whole authorised filter without the page cursor.
  - *Diagnostics tab:* Non-secret health, app version, mail availability and backup configuration status. Never display filesystem paths or credentials.

### 3.7 Account, help and recovery

- Setup shows the verified operator the company name, colour, timezone, currency and week start fields. Timezone, currency and week start are fixed after setup. Disable repeated submission while pending. On success refresh bootstrap and enter Track. If another setup wins, refresh bootstrap and show the applicable sign-in or Track route.
- Sign-in and account creation retain safe input on validation failure. Show verification and admission states separately. Password reset and email verification show expired-link recovery and never display token values. Invitation acceptance handles expired, revoked and already-used links without creating a second membership.
- Account shows the real identity, password and email change and confirmation flows, and session revocation controls. Ask for confirmation before revoking sessions. Clear password fields after each attempt. Sign out clears identity-scoped data and pending writes. During viewing, stop viewing before account changes. Allow sign-out and explain it leaves other sessions in viewing mode. Help opens the non-blocking product orientation again. Getting started and orientation can be dismissed independently per company and user. Persist dismissal on the server and keep a failed dismissal visible and retryable.
- Track provides a **Deleted entries** view for the selected date range. It reads `GET /time-entries?deleted=only` with the authorised date and membership filters and 200-row pagination. Keep restore available after the toast expires. Use the tombstone version from the list or `deletedVersion` returned by DELETE. Show conflicts and locked-week reasons without losing the recovery record. Clear identity-scoped data on identity changes.

---

## 4. Exact Zustand Stores & TanStack Query Key Factory

### 4.1 Zustand Stores (`apps/frontend/src/store/`)

- **`timerStore.ts`:** Store the confirmed active timer, server clock offset and current tick. Run one interval only while a timer is active. Derive elapsed display from the server start time plus stored minutes, using the offset. Update from authoritative responses and refetch after reconnection or clock drift. Show the cap notice returned by the server.
- **`undoStore.ts`:** Keep separate toast actions per deleted entry and version, with label and toast expiry. A 10-second toast is an optional shortcut to the server-backed **Deleted entries** recovery surface. Clear toast actions on identity change. A second deletion must not replace the first recovery action.
- **`uiStore.ts`:** Store sidebar and palette state and blank week rows keyed by week start within the current identity. Discard these rows on identity change. Never persist time entries or queued writes to local storage.

### 4.2 TanStack Query Key Factory (`apps/frontend/src/data/queryKeys.ts`)

Keys below are scoped to a QueryClient owned by one authenticated identity and
masquerade context. Replace the client and clear stores on sign-out, account or
membership change, viewing start/stop/expiry, or access loss. Cancel requests and
close the event stream before switching. Ignore callbacks from the old client.
Bootstrap has a separate uncached identity gate and is refetched on each transition.
Do not use previous data across identities. Include every server filter and page in
the key. Key real-account sessions separately from viewed data. As their
screens arrive, include company and filters or cursor for invitations and
admissions, company for diagnostics, and company plus resource ID for member
offboarding and client or task detail. Keep secrets out of keys. The following
prefixes support targeted invalidation within that client.

```ts
export const queryKeys = {
  catalog: (companyId: string, page: number, membershipId?: number) =>
    ['companies', companyId, 'track-catalog', { page, membershipId }] as const,
  timeEntries: (companyId: string, from: string, to: string, membershipId?: number, page = 1) =>
    ['companies', companyId, 'time-entries', { from, to, membershipId, page }] as const,
  deletedEntries: (companyId: string, from: string, to: string, membershipId?: number, page = 1) =>
    ['companies', companyId, 'time-entries', 'deleted', { from, to, membershipId, page }] as const,
  approvalsPending: (companyId: string, page = 1, q = '') =>
    ['companies', companyId, 'approvals', 'pending', { page, q }] as const,
  approvalsUnsubmitted: (companyId: string, week: string, page = 1, q = '') =>
    ['companies', companyId, 'approvals', 'unsubmitted', { week, page, q }] as const,
  approvalsApproved: (companyId: string, params: object) =>
    ['companies', companyId, 'approvals', 'approved', params] as const,
  approvalDetail: (companyId: string, id: string, page = 1) =>
    ['companies', companyId, 'approvals', 'detail', id, page] as const,
  projects: (companyId: string, params: object) => ['companies', companyId, 'projects', params] as const,
  projectDetail: (companyId: string, projectId: string, taskPage = 1, personPage = 1, assignmentPage = 1) =>
    ['companies', companyId, 'projects', projectId, { taskPage, personPage, assignmentPage }] as const,
  clients: (companyId: string, params: object) => ['companies', companyId, 'clients', params] as const,
  taskTypes: (companyId: string, params: object) => ['companies', companyId, 'task-types', params] as const,
  reportsTime: (companyId: string, params: object) => ['companies', companyId, 'reports', 'time', params] as const,
  reportsUnbilled: (companyId: string, params: object) =>
    ['companies', companyId, 'reports', 'unbilled', params] as const,
  billingBatches: (companyId: string, params: object) =>
    ['companies', companyId, 'billing-batches', 'list', params] as const,
  billingBatch: (companyId: string, id: string) =>
    ['companies', companyId, 'billing-batches', 'detail', id] as const,
  team: (companyId: string, params: object) => ['companies', companyId, 'team', params] as const,
  memberOptions: (companyId: string, params: object) => ['companies', companyId, 'member-options', params] as const,
  auditLog: (companyId: string, actionPrefix?: string, cursor?: string, from?: string, to?: string) =>
    ['companies', companyId, 'audit-log', { actionPrefix, cursor, from, to }] as const,
} as const
```

### 4.3 Writes and identity boundary

Use `networkMode: 'always'` and `retry: false` for mutations. Surface actual failures immediately. Never persist or resume paused writes on reconnect. Classify conflicts by code using the [COE recovery rules](../LENS-COE-PLAN.md#writes-and-synchronisation). A malformed success response leaves the outcome uncertain.

Load all pages for the selected week before calculating totals or deciding whether a cell has multiple entries. Track reads use the documented 200-row pages in stable date, creation and ID order. Fetch all catalogue pages before presenting a complete project selector. Fetch all review pages before displaying the complete week.

For inline Week Grid edits, keep a simple pending draft per cell over confirmed data. Keep totals based on confirmed entries until the server responds. Coalesce Enter and blur into one submission and disable that cell while pending. Reconcile the returned ID and version on success. On failure retain the draft and show the error beside the cell. Other writes update the displayed resource after confirmation. Never chain edits through temporary IDs.

Bootstrap before sign-in to resolve the account and setup options. Refresh it after authentication changes. Let the browser supply origin and fetch metadata. On `E_ORIGIN_GUARD_REJECTED` explain that the request was blocked and direct the user to the configured site. Preserve unsaved input while the identity is unchanged and require explicit retry.

Each authenticated intent captures the current identity and `X-Masquerade-Context` from `bootstrap.masquerade.context`, including the idle context. Stop viewing uses the observed context even after access loss. On mismatch fetch raw bootstrap and require a fresh stop action. On `E_MASQUERADE_CONTEXT_REQUIRED`, `E_MASQUERADE_CONTEXT_CHANGED` or `E_MASQUERADE_ACTION_BLOCKED`, stop writes, refresh bootstrap and discard the old identity's pending work. Never replay an intent under a different identity.

Send paired `X-Account-Operation-Id` and `Idempotency-Key` headers for entry creation, timer start/switch/stop, billing issue and void, ownership transfer and member anonymisation. Generate two independent random UUIDs once per intent and keep it in memory with the request and first-send time. Keep the original context and any confirmation and expiry with the intent. Offer an explicit `X-Replay-Only: 1` retry with the same pair and body only while all are intact, any proof is unexpired and the intent is less than 24 hours old. On `E_REPLAY_UNAVAILABLE` reconcile without an automatic fresh write. On expiry, reload, lost keys or recovery from a backup, refetch the current state and require a new explicit action. Never mint replacement keys to resend an uncertain write. For other writes, send `expectedVersion` where applicable and refetch after an uncertain outcome before offering another action. A timeout can follow a committed write. Do not retry destructive operations automatically.

An implicit draft week uses version 0. For a version conflict, fetch the current record and offer comparison and explicit resubmission. Stop sends the displayed timer ID and version. A changed timer requires refresh and an explicit new action. Reconcile a retried timer operation with a fresh tracking read. Never reinstall an older running timer from a delayed response. Announce failures and keep corrective messages available.

### 4.4 SSE reconciliation

Open an `EventSource` for `/api/v1/companies/:companyId/events` only for an authenticated, admitted, non-masquerading session. Close on identity changes or access loss. The server rechecks access on events and heartbeats. The `revision` event contains only `{ revision }` and serves as a sync hint. On stream failure capture its state before closing it. Use the existing fallback interval for reconnectable failures. A terminal closure, including a 204 at the per-user limit, stays on polling until reload or fresh sign-in establishes a new connection.

When the revision advances, refetch relevant visible data and invalidate affected cached queries as appropriate. Refresh uncached bootstrap on new revisions and every 30 seconds even on a healthy stream with no revision change. Coalesce checks and use a five-second timeout. Schedule the next access check by the 30-second deadline with allowance for timer drift. Keep the display expiry independent of network completion. A short pause while a late check completes is preferable to showing stale access. In a running foreground tab block protected data older than 35 seconds from the start of the last successful access check. Avoid blanking working screens during routine checks. On failure block protected rendering and writes until revalidated. Revalidate before resuming on wake. Ignore out-of-order results per scope and query. Revisions do not invalidate unrelated pages, pending operations or billing previews. Do not assume the stream replays missed events. Refetch on reconnect, every 30 seconds as a fallback, and on window focus. On access loss, close the stream, refresh bootstrap and clear identity-scoped data before showing protected content.

### 4.5 Verification

Exercise rapid Enter and blur, pending cell drafts with confirmed totals, concurrent timer switches, a lost response with a deduplicated retry, uncertain non-deduplicated writes, stale versions and restore failures, and two deletions within the toast window. Use controlled pending responses to test sign-out and viewing start/stop/expiry during writes. Verify old responses cannot update the new identity. Deliver revision hints out of order and across reconnects, and check fallback refresh and focus. Exercise bootstrap gates for signed-out, unverified, pending, denied and admitted accounts. Test cross-tab viewing and expiry and rejected sensitive navigation.

Verify role-projected fields never appear in lower-role views. Test billing with approval both enabled and disabled, selection changes, changed selected records and unrelated revisions. Test keyboard-only navigation, focus return, undo after toast expiry and all theme choices. Check the sheet, icon rail and expanded sidebar at widths of 767, 768, 1023 and 1024px. At 1024px wide, test heights of 480 and 481px with and without a stored sidebar choice. Translate accessible sheet labels and give collapsed items accessible names. Generate client types from the backend through the CapacityLens workflow and check the frontend against those types.
---

## 5. Base UI Governance & WCAG 2.1 AA Checklist

- Vendored primitives in `apps/frontend/src/components/ui/`: `alert`, `alert-dialog`, `avatar`, `badge`, `button`, `card`, `checkbox`, `command`, `dialog`, `empty`, `field`, `input`, `input-group`, `label`, `pagination`, `popover`, `radio-group`, `select`, `separator`, `sheet`, `sidebar`, `spinner`, `switch`, `toast`, `tooltip`.
- `pnpm run check:ui` fails if any screen renders raw `<dialog>` or bypasses vendored overlay/form primitives.
- Every icon-only button (Play, Stop, Edit, Delete, Prev/Next Day) MUST carry an explicit `aria-label` (e.g. `"Start timer for Northshore Website — Design"`).
- Use labelled inputs and associated field errors. Announce save, failure and restore results in a polite status region. Keep corrective messages available until resolved.
- Restore focus to the trigger after a dialog or popover closes. Trap focus only in modal dialogs, support Escape and return focus to a sensible adjacent control when the trigger was removed.
- Give week grid cells accessible names containing project, task and date. Use table headers with scope, visible focus, and an accessible horizontal scroll region. Test keyboard operation at narrow widths.
- Expose selected tabs and expanded popovers through their appropriate semantics. Do not rely on colour alone for status, lock or validation.
- Live timer announcements MUST NOT use `aria-live="assertive"` on the ticking seconds counter (avoids screen-reader spam); only announce Start/Stop transitions via a polite status region (`role="status"`).
- Printable view (`/billing-batches/:id/print`) includes `@media print` CSS hiding UI chrome, setting black-on-white typography, `break-inside: avoid` on group tables, and clean page headers.
