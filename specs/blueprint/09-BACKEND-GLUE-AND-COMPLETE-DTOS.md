# 09 — Backend Package Glue, DTOs and CapacityLens Port Manifest

## 1. CapacityLens port manifest

Use the local CapacityLens checkout `../floaty-v1` at
`1a4548051d378f472db9a9cc09db048061b680c4`. Record the source commit with each
port and trace its imports before adapting it. Preserve TimeLens routes,
permissions, data and tests. The reference supplies working patterns, and the
requirements in 01–06 remain authoritative. Use pnpm for package operations.
The native release uses SQLite in a single application process.

### Tooling and scripts

- Port `packages/tooling/{package.json,ports.mjs,ports.d.mts,ports.test.mjs,devProcesses.mjs,devProcesses.d.mts,devProcesses.test.mjs}`.
  Export the typed modules from `@timelens/tooling`. Add the E2E mailbox
  and its tests with the public registration journey in 1.4.
- Port `scripts/dev/{with-lane.mjs,lanes.mjs,laneClaims.mjs,parsePort.mjs,parsePort.d.mts,disposableDemoStorage.mjs,dev-fullstack.mjs,dev-demo.mjs}`
  and their tests. Port `apps/backend/bin/{node_version.ts,unsettled_start.ts}`
  with the backend entry points. Preserve process cleanup and lane ownership.
  Adapt demo launchers to the TimeLens seed commands when they land.
- Port `scripts/ci/{run-gate.mjs,gateCommands.mjs,pre-push.mjs,check-changed.mjs,select-validation.mjs}`,
  `scripts/shared/{childProcess.mjs,childProcess.d.mts}` and the relevant
  tests. Start CI with the checks available in 0.1 and extend the gate as
  workspaces land. Keep changed-path selection aligned with active checks.
- Port `scripts/build/{sync-adonisjs-public.mjs,check-bundle-budget.mjs,bundleBudget.mjs}`
  and the budget tests and declarations. Enforce the 06 limits on entry JS
  and all initial linked stylesheets. Fail on missing built assets.
- Port `scripts/maintenance/{check-ui-primitives.mjs,ui-registry.mjs,check-dco.mjs,check-dco.test.mjs}`.
  Start `dco-ratifications.json` with `{}`. Update primitive hashes after
  adapting and reviewing the source. Use the pinned shadcn CLI and frontend
  working directory. Verify the checker detects a changed primitive.
- Port `scripts/docs/{generate-story-tables.mjs,check-docs-navigation.mjs}` and
  tests with the docs scaffold in 1.3. Adapt story markers and navigation.
  In 0.5 port the minimal E2E server and server-scope helpers, run a
  Chromium smoke journey and test their isolation. Adapt
  `apps/backend/scripts/e2e_server.mjs` to TimeLens databases and routes.
  Add the E2E preset, run mode, worker helpers and remaining browser matrix
  with their tests in 4.1.

### Backend and UI

- Adapt `apps/backend/app/middleware/{request_logging,security_headers,force_json_response,container_bindings,session,account_gate,auth,company_scope}_middleware.ts`,
  the exception handler, logging safety and account operation service.
  Use the core body parser in 01 and one 1 MiB JSON body limit.
- Adapt `apps/backend/app/services/auth/{current_actor_service,authorization_service,masquerade_authority_service,masquerade_control_service,masquerade_mode_service,password_sign_in_service,session_service,user_projection,managed_guard,password_confirmation_service}.ts`
  and `app/services/account_kit/{account_users,admission_rule_service,account_request_service}.ts`,
  plus the invitation link capture service. Use TimeLens permissions and
  membership profiles. Remove planning-specific projections and effects.
- Adapt `apps/backend/providers/{package_callbacks,account_gate,request_sign_in,backup,maintenance,api}_provider.ts`.
  Create the company events provider using the process-singleton and shutdown
  pattern in `planning_events_provider.ts`. Close streams on shutdown.
  Port the exceptions actually imported by the adapted files, including
  identity authorization, membership lost, sign-in required, invalid credentials,
  validation refusal, idempotency conflict and account Kit failure. Use the
  04 error envelope.
- Port `apps/frontend/src/components/ui/*` and
  `components/{MasqueradeBanner,CommandPalette}.tsx`,
  `lib/{cn,theme,shortcutFilters,displayPrefs}.ts`, `hooks/useIsMobile.ts`
  and `i18n/{index.ts,i18n.test.tsx}` with focused tests. Use
  `apps/frontend/project.inlang/settings.json` and
  `apps/frontend/messages/en.json` for English-only Paraglide. Compile
  messages and generate the backend client registry before frontend checks.
  Adapt navigation and command targets to 05 and 08.
- For native packaging in 4.2, adapt
  `scripts/release/build-release-archive.mjs`, `packaging/release/*` and
  `.github/workflows/{codeql,scorecard,security,release-tarballs}.yml`.
  Stage the compiled backend and production dependencies as in 06. Build
  `better-sqlite3` for each supported native architecture and test the archive.

## 2. Backend auth and package glue

### 2.1 `apps/backend/providers/package_callbacks_provider.ts`

- In `register()` bind the singleton `timelens.invitation_link_capture` and
  lazy `timelens.admission_rules`, `timelens.masquerade_authority` and
  `timelens.password_confirmation_rules`. The capture uses AsyncLocalStorage
  to isolate concurrent requests.
- In `boot()` register factories with `AccountKitCallbackConfiguration` and
  `MasqueradeCallbackRegistration`. Resolve Kit-dependent services only when
  their callbacks run. Resolving them during Kit construction can deadlock
  the container.
- Return the Lucid `users` adapter, `authorize` callbacks from
  `accessControlKitCallbacks({ admission: 'required', onInvitationAccepted })`,
  and registration field mapping. Validate the display name. Do not duplicate
  these fields in `config/account_kit.ts`.
- Compose `withInvitationEvidence` around the Access Control invitation
  callback. For a company invitation, resolve the inviter in `trx` and check
  `authorize.manageInvitation` again. Refuse an unauthorised inviter before
  granting membership. Require `admission.eligibleDomain(invitation.email)`
  for both scopes and recheck admission after recording evidence. Use
  `{ approve: true }` for an authorised inviter. Refuse an unavailable or
  unapproved invitation before calling the membership callback.
  An operator invitation has null scope and inviter. The package attaches the
  matching waiting approval through `withInvitationEvidence`. In its continuation
  require null scope and inviter together, owner role, no company and the just
  attached operator approval for this exact user, invitation ID and address.
  Throw on a cancelled, mismatched or late invitation to roll back account
  creation. Return before granting any membership on this unscoped branch.
  Only the later authenticated setup transaction can call
  `memberships.createFirstMember({ scopeId: companyId, userId, trx })`.
  At that setup commit remove any leftover cancelled operator invitations
  (unscoped `scope = ''`, null inviter, owner role and no matching waiting
  approval). Kit can consume all live invitations for one address together.
  A cancelled owner link must neither authorise setup nor break a later
  ordinary invitation to that address. Verify this against the pinned schema.
- For host-issued invitation writes bind the real issuer’s current sign-in
  and route scope to the request. Allow the initial permission preflight
  without a transaction. In the transactional authorisation callback
  recheck that sign-in through `currentInTransaction` and compare the
  actual invitation scope with the route. Do not query the root connection
  from that callback. During acceptance check the original inviter’s current
  authority independently of the accepting user’s session.
- After Access Control creates a company membership, create the TimeLens
  profile in the same `trx`. Set employment type to permanent, weekly
  capacity to 2,400 minutes and the default billable and cost rates to zero.
  Use the membership audit hook and advance the company revision in that
  transaction. Publish a revision notification after commit. Failure rolls back
  acceptance, membership and profile together.
- Disable account deletion and omit its route. Register an
  `onAccountDeletingTransaction` callback that refuses unconditionally.
  Do not call Access Control's deletion callback, which removes memberships.
  Keep durable membership foreign keys restrictive.
- Register `onCredentialsChangedTransaction` to record safe credential-change
  audit events using the supplied transaction. Exclude `sign_out_everywhere`
  when the product already records the acting administrator. Keep the
  package's credential revision and session revocation behaviour. Never
  record passwords, tokens or credential hashes. On email change
  refuse a pre-setup change or ineligible new domain so the transaction rolls back. For an eligible
  member advance the profile version and company revision in
  the supplied transaction. Publish the refresh hint only after commit.
- Register the Masquerade native adapter using `accountKitAuthority`, the shared
  session user provider and the managed web guard. Require an admitted
  operator with active company permission and an active target whose role
  does not exceed the operator's. Deny edit access. Recheck both identities
  in the exact route company on each request. The request sign-in provider
  exposes the raw web and effective guards.

**Registration and provisioning.** Open registration is opt-in and available
only after setup with mail configured. Accept email and full name. With
`emailVerification: { completionMode: 'set-password' }`, call
`accountKit.registration.register({ email, registrationData: { name } }, admit)`.
The admission callback rechecks the live setup and sign-up policy in the
supplied transaction. The new identity has no password and no session.
The address holder sets their chosen password by completing email verification
with `emailVerification.complete({ token, password })`. Invitation acceptance
takes token, password and `registrationData: { name }` through
`invitations.accept`. Never accept a password from the public sign-up form.
Keep password reset enabled for expired activation links, as described in the
pinned Account Kit registration guide.

**Asking to join.** A verified, signed-in, domain-eligible applicant without
a membership or decision calls `POST /account/request-admission`. Pass the
real web guard’s current sign-in to `admission.request(current)` outside any
open transaction. The package records `requestedAt` once. Only those
requests appear in `admission.list({ status: 'pending', limit: 25, ... })`.
Follow `nextCursor` to null even after short pages. GET bootstrap reads the
record and never requests admission. Invitation recipients bypass this step.

**Deciding a request.** For lists and explicit decisions pass the real actor ID,
`credential: 'live'` and a `current({ trx })` callback that verifies
`accountKit.authentication.currentInTransaction(current, trx)`, returns the
verified actor ID and refuses revoked or inactive credentials. For an explicit
decision, check current approver authority before looking up the subject. In
that callback, with the package’s subject lock held, require a verified,
domain-eligible applicant with a requested, undecided, non-invitation record
and no membership. Use `admission.record(userId, trx)`. Never convert a
decline into an approval through a stale button. Keep this explicit-request
condition out of the shared inviter approval callback. The shared
`authorize.decide` and `authorize.list` still enforce actor permissions.
Use `approve` or `reject` with the package transaction owner.

Account Admission owns approval. After approval commits, a fresh Kit transaction
rechecks the verified applicant's live approved non-operator record, company
and admission policy. Grant exactly the member role through
`memberships.grant({ scopeId, userId, role: 'member', trx })`, create the
default profile and advance the revision together. The membership hook records the grant.
Return an existing active membership unchanged. Never restore a suspended or
anonymised membership. Invited accounts already have their membership on
acceptance.

Return the approval and provisioning result in 04. Return 202 only when
approval committed and provisioning awaits verification or a known retryable
condition. Preserve unexpected errors and expose the committed decision on
reload. Retry provisioning on the next verified sign-in or explicit
`POST /account/provision-membership`. GET remains read-only. Concurrent
retries converge under the SQLite writer lock and unique membership and profile
keys. A completed grant returns current access without repeating effects.
Exercise failure after approval commit, read-only status checks and
simultaneous sign-in and retry.

### 2.2 `apps/backend/app/services/auth/current_actor_service.ts`

- Use `withActor(signIn, async ({ trx, actor, kitContext }) => { ... })` for
  product operations. Read `signIn.session.current()` and authenticate the
  effective guard before opening `accountKit.authentication.withCurrent`.
  The method owns the transaction and verifies the session and credential
  revision. Pass its `trx` to every query and package operation.
- Use this same real Kit context for cross-user ownership transfer and
  anonymisation. Call Access Control's membership methods with that `trx`,
  and consume any password confirmation with `kitContext` in the same
  transaction. Follow the SQLite pattern in CapacityLens
  `app/services/membership/ownership_transfer_service.ts`. The Account Kit
  transaction manager holds the SQLite writer lock and retries eligible busy
  failures. Keep the transaction callback database-only. Never open a nested
  Kit transaction.
- Require verified email and current admission except on explicitly limited
  onboarding and account routes. Keep signed-in actor and effective
  masquerade identity separate. Reject a context whose actor ID differs from
  the verified account ID. Resolve the effective user's active membership
  in the requested company within `trx`. Recheck permissions and project
  access on each operation.
- For deduplicated writes, `authorizeAccess` checks current receipt visibility.
  A former owner may now be an admin after a transfer. Keep the receipt
  bounded to IDs and versions. Reproject the current permitted member data
  for the response and refresh bootstrap after a transfer. Fresh execution
  checks permissions, target eligibility and expected versions before
  consuming proof and writing. A replay never changes membership, consumes
  proof or emits an event.
- For transfer, count active owners and require exactly one. Verify the
  nominee's active admin role, confirmed email and `admission.isAdmitted(targetUserId, trx)`
  before proof consumption, following the CapacityLens transfer service.
  A membership alone does not establish access to the application.
- Publish company revision events after the outer transaction commits, only
  for fresh mutations. Record real and effective identity separately in audit
  events.

**Viewing and route guards.** Use the package control service outside an open
Kit transaction. Its mode belongs to the operator account across all integrated
sessions. A single sign-out leaves the other sessions in their current mode.

- Use only `web_effective` for product business routes. Apply the package
  context middleware, sensitive markers and the scoped authorisation above.
  The effective identity never inherits admin rights from the operator.
- Use raw `web` plus the Account Kit blocker for host account and setup
  routes, including session management, credential changes, invitation
  acceptance and all `C/invitations` reads and writes. These invitation
  routes still check current company membership and issuer permission.
  For signed-in unsafe raw routes explicitly compare `X-Masquerade-Context` with the control
  service’s `status(ctx).contextToken`. Neither the blocker nor effective
  route middleware supplies this freshness check on raw routes.
- Raw bootstrap, control and sign-out bypass the account blocker. Pass the
  observed header as `expectedContext` to both `start` and `stop`.
  Start requires current company permission and `access: 'view'`. Stop
  needs the real sign-in, origin, CSRF and current context only. Keep it
  available without company or target access. Return fresh raw status on
  bootstrap and require a new explicit stop after a context mismatch.
  Raw status may project an expired active row as idle with its existing
  token. A matching stop clears it successfully. A start against that row
  clears it and returns a context conflict. Do not equate elapsed time with
  a mismatched token or bypass effective admission on business requests.
- The package admits a request against its observed mode once. A later
  switch does not undo work already admitted. Recheck live credentials,
  scope, permissions and resource versions in the owning transaction.
  Refuse requests reaching admission with an obsolete context. On a
  mode change close the operator’s streams, reset affected clients on
  revalidation and discard results arriving for the old identity.

### 2.3 `apps/backend/app/services/auth/password_confirmation_service.ts`

```ts
export const PASSWORD_CONFIRMATION_KINDS = [
  'transfer-ownership', 'anonymise-member', 'void-billing-batch',
] as const
export type PasswordConfirmationKind = (typeof PASSWORD_CONFIRMATION_KINDS)[number]

export const PASSWORD_CONFIRMATION_PERMISSIONS = {
  'transfer-ownership': 'ownership:transfer',
  'anonymise-member': 'people:anonymise',
  'void-billing-batch': 'billing:manage',
} as const satisfies Record<PasswordConfirmationKind, PermissionKey>
```

- Reject unknown operations. The package's `authorize` callback checks current
  admission and active membership for the supplied company and permission
  using its supplied transaction. It runs at issuance and consumption.
- Refuse while masquerading before issuance and before spending. The package
  callback cannot inspect request-bound mode, so check the observed effective
  context at both product boundaries.
- Bind `operation`, `scope: companyId` and canonical `intent` to the exact
  target and expected version. Call
  `confirmPassword(currentInput, { password, operation, scope, intent })`
  outside an already open host transaction. Recheck request context and
  access before issuance. The package binds proof to the account, sign-in
  and credential revision.
- Return the package confirmation ID. In fresh mutation
  `authorizeExecute`, call `consume(kitContext, { confirmationId, operation,
  scope, intent })` inside the real `withActor` transaction before writing.
  This applies to cross-user operations as well. A failed write rolls back
  proof consumption. A matching receipt replay never consumes proof again.
  Never log passwords or confirmation IDs.

### 2.4 `apps/backend/app/middleware/company_scope_middleware.ts`

Wrap `@kevinjohn/adonisjs-access-control/middleware` with
`resolveScope: (ctx) => ctx.params.companyId` after effective authentication.
Translate only `E_ACCESS_CONTROL_FORBIDDEN` to `IdentityAuthorizationException`,
or to `MembershipLostException` on tracking routes. Propagate unexpected
failures. The middleware is an early refusal. Every handler still checks live
membership and resource access in its transaction. Derive company scope from
the authorised route, never from a body field.

---

## 3. Composite responses

Use [04](./04-API-CONTRACTS-AND-ERRORS.md) for methods, authorisation, headers, refusals and envelopes, [11](./11-WIRE-TYPES.md) for resource types and [12](./12-DATA-OWNERSHIP.md) for raw product rows. The notation below documents the generated representations in 11. Do not copy it into a parallel type package. `meta` is the offset metadata from 04. Return aggregate totals and revision from the same authorised read snapshot as the page. Use server totals. Keep the relevant week or project version across pages for a combined edit. On change refetch the affected set. Do not assemble report totals from separate pages or invalidate work on an unrelated revision.

### 3.1 Tracking

`GET /track/catalog` returns the following projection. Paginate projects in stable projected client, project and ID order, 200 per page. Return each represented client once per page and only active permitted pairs. Exclude clients without an accessible project. Each project contains at most 100 active tasks. Here `isBillableDefault` is the current project task’s `isBillable` override. Apply that bound at project creation, including automatic common tasks, and on every synchronisation. The tracking catalogue never returns rates, budgets or private codes. When an admin supplies a membership filter, restrict project choices to that member’s active assignments and all-member projects. The shell timer always comes from the effective actor’s own catalogue.

```ts
export interface TrackCatalogResponse {
  clients: Array<{ id: string; name: string }>
  projects: Array<{
    id: string
    clientId: string
    clientName: string
    name: string
    code?: string | null
    color: string
    billingModelIsNonBillable: boolean
    startsOn: string | null
    endsOn: string | null
    tasks: Array<{
      projectTaskId: string
      taskTypeId: string
      name: string
      isBillableDefault: boolean
    }>
  }>
  meta: PageMeta<200>
  activeTimer: Omit<TimeEntryDto, 'billableRateMinor' | 'costRateMinor' | 'billingModel'> | null
  serverNowUtc: string
  companyToday: string
  revision: number
}
```

`GET /time-entries` returns `{ entries: TimeEntryDto[], weeks: TimesheetWeekDto[], activeTimer: TimeEntryDto | null, revision, serverNowUtc, meta }`. Include each intersecting week once with full totals and version, even if its entries span pages. Use a 200-entry page. The active timer belongs to the selected membership and may lie outside the interval. The deleted-only view uses the same keys with tombstones, live week summaries and no contribution from deleted time. Merge by ID, checking the intersecting week versions and page counts. Sort day entries by creation time then ID ascending.

The Week Grid uses the single-entry routes and pending draft rules in 05. A successful cell persists even when a sibling fails. Copying rows reads the whole previous week and the active catalogue, intersects the pairs and pins blank rows locally within the identity and week. It creates no entries.

### 3.2 Projects

`GET /projects/:id` returns `{ project, projectTasks, byTask, byPerson, assignments, recentEntries, taskMeta, personMeta, assignmentMeta, revision }`. Use the whole project history for breakdowns. Order person groups by projected display name then membership ID. For a project with no entries return zero-valued groups for configured tasks, an empty person breakdown and zero totals. Keep task and assignment configuration available even without time. Limit recent entries to the 50 newest by spent date, creation time and ID descending. A project detail response includes the project tasks for the Tasks tab as `projectTasks: ProjectTaskDto[]`, including inactive rows. Page historical task, member and assignment groups independently at 200 rows using `taskPage`, `personPage`, `assignmentPage` and corresponding `taskMeta`, `personMeta`, `assignmentMeta`. Use the same task page for configuration and usage, filling missing usage with zeros. Page task configuration by immutable project task ID and assignments by membership ID to keep page boundaries stable across label changes. Before a replacement, verify complete unique IDs and matching counts across all pages. Never replace a complete assignment set using only one loaded page.

- `byTask[]` carries `projectTaskId, taskTypeId, taskName, isBillable, isActive` and the measures below.
- `byPerson[]` carries `membershipId, memberName, employmentType` and the same measures. Include historic members who have time, regardless of current assignment.
- The measures are `rawMinutes, billableMinutes, billableAmountMinor?, internalCostMinor?`. Omit internal cost below admin and unallocated fixed-fee revenue for every role. No breakdown infers individual shares of a fee.
- `assignments[]` uses `ProjectAssignmentDto` from 11. A null override falls back to the profile rate. The project version guards the full task and assignment sets.

### 3.3 Approvals

Use 25-row management pages for pending, unsubmitted and approved lists. List responses have `data, meta, revision`. Return only permitted members. The server computes action flags with the current role, subject, state, billed links and viewing mode.

| Read | Additional fields and row shape |
| --- | --- |
| `/approvals/pending` | `totalPendingCount` across the authorised query. Each row is a `TimesheetWeekDto` with `canApprove`. |
| `/approvals/unsubmitted` | `weekStartDate, weekEndDate` and rows `{ membershipId, memberName, role, loggedMinutes, status }`. Status is `none` for no entries or week, otherwise `draft` or `returned`. Order by member name and ID. Copy names across the whole authorised list. |
| `/approvals/approved` | `TimesheetWeekDto` rows with `canUnlock`. |
| `/approvals/:timesheetWeekId` | `{ week, entries, canApprove, canUnlock, meta, revision }` with 200 entries per page in date, creation time and ID order. Keep the reviewed week version across pages and invalidate the review on change. |

### 3.4 Reports

- `/reports/time` returns `{ from, to, groupBy, currencyCode, groups, totals, meta, revision }`. Each group has `id, name, rawMinutes, billableMinutes, nonBillableMinutes, billedMinutes, billableAmountMinor?, internalCostMinor?`. Order 200 groups per page by projected name and ID. Compute totals across the matching entries. Sum raw work and stored billed minutes separately. Value billable T&M snapshots using 02. Omit the amount for fixed-fee-only work. Only admins and owners receive raw-minute cost. Keep gross margin on the full project summary. Never allocate a contract fee to a date, task or person.
- `/reports/unbilled` returns `{ entries, groups, totals, currencyCode, roundingMinutes, roundingMode, approvalRequired, meta, revision }`. Paginate entries at 200 and group the page by client and project IDs with projected names and entry IDs. Each entry supplies `timeEntryId, version, clientId, projectId, memberName, taskName, spentDate, rawMinutes, billedMinutes, billableRateMinor, amountMinor`. Here billed minutes are a preview. The server supplies whole-filter totals. Group selection covers the displayed IDs only. Label that scope, keep explicit selections across pages and preview the exact unique set of at most 5,000 IDs. Reconcile changed selections through 12.

### 3.5 Billing

- Use `{ entryCount, totalRawMinutes, totalBilledMinutes, totalAmountMinor }` for each totals object. Preview returns `{ timeEntryIds, totals, currencyCode, roundingMinutes, roundingMode, approvalRequired, revision, previewHash }`. Canonical IDs are unique and sorted in ascending ASCII order. See 12 for the exact comparison and replay rules.
- Detail returns `{ batch: BillingBatchDto, companyName, lines, revision }`, at most 5,000 lines. Each line contains `timeEntryId, clientName, projectName, projectCode?, taskName, memberName, spentDate, rawMinutes, billedMinutes, billableRateMinor, amountMinor`. Preserve the CSV order in 04. Use frozen amounts and references with current authorised labels. Omit private codes and never join current entry notes into an old breakdown.
- For example, 16 and 14 minutes at £120/hour with 15-minute rounding up yield 30 and 15 minutes, £60 and £30. Void the £90 batch, edit the first entry to 15 minutes and issue both at one-minute precision. The new batch totals 29 minutes and £58. The old breakdown still totals 45 minutes and £90. With unchanged entries the second issue would instead be 30 minutes and £60.

### 3.6 Password-confirmation targets

Use the following fields in `target`. Bind the real actor, sign-in, company scope and operation through the package. Derive the target again from the mutation on consumption. Use a lowercase hex SHA-256 digest of the trimmed UTF-8 reason. Keep reasons out of proofs, logs and receipts. Return `{ confirmationId, expiresAt }` with expiry in epoch milliseconds.

| Operation | Target fields |
| --- | --- |
| `transfer-ownership` | `targetUserId, expectedVersion, targetExpectedVersion` |
| `anonymise-member` | `targetUserId, expectedVersion, reasonDigest` |
| `void-billing-batch` | `batchId, expectedVersion, reasonDigest` |

## 4. Additional accounting cases

| Case | Decision |
| --- | --- |
| 21 · Archived or deactivated work | Allow duration and note corrections on an existing stopped draft or returned entry with unchanged member, date and project/task pair, current assignment and write permission. Keep the original rates. Creating, reassigning, changing billability, moving, restoring or resuming requires an active eligible pair. An unassigned member retains historical read access. |
| 22 · Fixed fee | Never bill by the hour or round fixed-fee time. Use raw minutes for cost and the agreed fee for its matching project period. |
| 23 · Dates outside the project range | The dates are advisory. Show “Outside project dates” without rejecting an otherwise valid entry. |
| 24 · Capacity changes | Use the current weekly capacity for the week display and anomaly check. Preserve time, financial snapshots and recorded approval decisions. |
| 25 · Billing period and client | Derive the minimum and maximum spent dates and the shared client inside the issue transaction. Store null for the header client when multiple clients are represented. |
