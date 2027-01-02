# 09 — Backend Package Glue, DTOs and CapacityLens Port Manifest

## 1. CapacityLens port manifest

Use the [Lens COE plan](../LENS-COE-PLAN.md) to interpret this inventory.
For each port, preserve the required behaviour and adapt only what the current
slice consumes. Prefer a qualified package or an existing tested module
where it meets the contract. Keep application policy and fixtures local.

Read [CapacityLens at the pinned revision](https://github.com/Kevinjohn/capacitylens/tree/8240a1739ec6586b9bbb59f633d4c3104e1e44d5)
(`8240a1739ec6586b9bbb59f633d4c3104e1e44d5`). With an existing checkout,
use `git -C ../floaty-v1 show <commit>:<path>`. If the checkout or commit
is absent, use the linked tree or `gh api 'repos/Kevinjohn/capacitylens/contents/<path>?ref=<commit>' -H 'Accept: application/vnd.github.raw+json'`
with the same revision. Leave the other worktree untouched. Record the source commit with
each port and trace its imports before adapting it. Preserve TimeLens routes,
permissions, data and tests. The reference supplies working patterns, and the
requirements in 01–06 remain authoritative. Use pnpm for package operations.
The native release uses SQLite in a single application process.

### Tooling and scripts

- Port `packages/tooling/{package.json,ports.mjs,ports.d.mts,ports.test.mjs,devProcesses.mjs,devProcesses.d.mts,devProcesses.test.mjs}`.
  Export the typed modules from `@timelens/tooling`. Adapt the reference Node assertion from
  `apps/backend/bin/node_version.ts` and its tests in this TimeLens package
  at 0.1. No prior CapacityLens tooling change is needed.
  The 0.1 tools must have no backend dependency. Add the E2E mailbox and
  its tests with the public registration journey in 1.4.
- Port `scripts/dev/{with-lane.mjs,lanes.mjs,laneClaims.mjs,parsePort.mjs,parsePort.d.mts,disposableDemoStorage.mjs,dev-fullstack.mjs,dev-demo.mjs}`
  and their tests. Port `apps/backend/bin/unsettled_start.ts` with the backend
  entry points in 0.2. The server, console and test entry points import
  `@timelens/tooling/nodeVersion` as in 01. Keep this export standalone.
  Keep reusable port parsing and claim mechanics in tooling. Keep lane
  allocations, environment names, launch paths and disposable storage policy
  in TimeLens scripts. Reserve non-overlapping ports for both products and
  concurrent worktrees.
  Preserve process cleanup and lane ownership.
  Adapt demo launchers to the TimeLens seed commands when they land.
- Port `scripts/ci/{run-gate.mjs,gateCommands.mjs,pre-push.mjs,check-changed.mjs,select-validation.mjs}`,
  `scripts/shared/{childProcess.mjs,childProcess.d.mts}` and the relevant
  tests. Start CI with the checks available in 0.1 and extend the gate as
  workspaces land. Adapt `.github/actions/setup/action.yml`, both launchers
  and changed-path tests so a clean install builds i18n before shared, then
  runs backend code generation. Catalogue and Inlang settings changes must
  trigger the affected shared, backend and frontend checks.
- Port `scripts/build/{sync-adonisjs-public.mjs,check-bundle-budget.mjs,bundleBudget.mjs}`
  and the budget tests and declarations. Guard the single module entry at
  3,200,000 raw bytes and 1,000,000 gzip bytes, as in CapacityLens. Fail on
  a missing entry or asset. Record initial JS and CSS sizes on the first
  successful build and after changes to entry imports. See 06 for measurement.
- Port `scripts/maintenance/{check-ui-primitives.mjs,ui-registry.mjs,check-dco.mjs,check-dco.test.mjs}`.
  Start `dco-ratifications.json` with `{}`. Update primitive hashes after
  adapting and reviewing the source. Use the pinned shadcn CLI and frontend
  working directory. Verify the checker detects a changed primitive.
- Port `scripts/docs/{generate-story-tables.mjs,check-docs-navigation.mjs}` and
  tests with the root Starlight scaffold in 1.3. Adapt story markers and navigation.
  Enable `starlight-image-zoom` for documentation screenshots as in the
  CapacityLens Astro config. Preserve alt text and keyboard dismissal.
  In 0.5 port the minimal E2E server and server-scope helpers, run a
  Chromium smoke journey and test their isolation. Adapt
  `apps/backend/scripts/e2e_server.mjs` to TimeLens databases and routes.
  Add the E2E preset, run mode, worker helpers and remaining browser matrix
  with their tests in 4.1. Port `e2e/e2eCoverage.ts` and
  `scripts/e2e/e2eCoveragePaths.mjs` with their integration points and
  tests for opt-in Chromium coverage via `monocart-coverage-reports`.

### Backend and UI

- Adapt `apps/backend/app/middleware/{request_logging,security_headers,force_json_response,container_bindings,session,account_gate,auth,company_scope}_middleware.ts`,
  the exception handler, logging safety and account operation service.
  Use the core body parser in 01 and one 1 MiB JSON body limit.
- Adapt the receipt pruning task, shutdown handling and tests from
  `app/services/storage_maintenance_service.ts`, `providers/maintenance_provider.ts`
  and `tests/functional/storage_maintenance.spec.ts` at 0.5. Use the package
  cutoff in 01 §5. Omit the CapacityLens planning mutation table and job.
- Adapt `config/{app,cors,origin_guard,public_origin,shield}.ts` and `start/env.ts`
  in `apps/backend`. Apply the origin, header and proxy rules from 01, including
  the TimeLens request headers and the narrower set of trusted proxy options.
  Use Origin Guard’s parser and matcher with the 01 policy. Reject `private`.
- Adapt `bin/server.ts` and `start/resource_limits.ts` together. Wire the
  configured Node server into the Ignitor HTTP start path. Strip incoming
  `X-Request-Id` before the framework generates and echoes its own ID. Set
  `maxConnections` to 512 and request and ordinary socket timeouts to 30 seconds.
  Apply the longer idle timeout below only to established streams.
  Rate-limit connection-drop logs to one per minute. Test the actual server
  entry point and request ID handling.
- Adapt `start/startup_checks.ts`, `app/services/schema_integrity_service.ts`,
  `app/services/health/database_readiness_check.ts` and
  `commands/{_operator_command,app_upgrade}.ts`. Enforce the production
  schema check and the command-specific exceptions in 01 §4.1. In particular,
  an empty database requires an upgrade before production can serve traffic.
  Report operator failures without leaking secrets.
- Adapt `app/services/models/scoped_model.ts` and `database/schema_rules.ts` with
  Lucid schema generation enabled. CapacityLens uses Scoped Models 0.1.4
  unpatched. Port the refusal cases from `tests/unit/company_isolation.spec.ts`
  and `tests/functional/model_round_trip.spec.ts`. Test the installed pair
  with Soft Delete 0.9.9 per 03. Keep explicit predicates outside the builder
  and the stricter TimeLens boolean mapping in 03.
- Adapt `app/services/installation_company_service.ts` for installation
  discovery through the caller's transaction. Under the SQLite writer lock,
  setup checks for an existing company and creates the first company and owner
  together. Reject ambiguous discovery with `409 E_MULTIPLE_COMPANIES` and a
  racing second setup with `409 E_COMPANY_ALREADY_INITIALIZED`. Retain unique
  bootstrap operator evidence. Setup uses bootstrap recovery without a product
  receipt.
  Use this service wherever installation identity is required. Keep
  `timelens:bootstrap-owner` and `timelens:reset-link` as the operator commands.
- Adapt `apps/backend/app/services/auth/{current_actor_service,authorization_service,masquerade_authority_service,masquerade_control_service,masquerade_mode_service,password_sign_in_service,session_service,user_projection,managed_guard,password_confirmation_service}.ts`
  and `app/services/account_kit/{account_users,admission_rule_service,account_request_service}.ts`. At 1.4 use
  `app/services/admission/admission_decision_service.ts` and
  `app/services/membership/admission_membership_service.ts` for the approval
  transaction pattern. Use TimeLens permissions and
  membership profiles. Remove planning-specific projections and effects.
- Adapt `apps/backend/providers/{package_callbacks,account_gate,request_sign_in,backup,maintenance,api}_provider.ts`.
  Create the company events provider using the process-singleton and shutdown
  pattern in `planning_events_provider.ts`. Close streams on shutdown.
  Port the exceptions actually imported by the adapted files, including
  identity authorization, membership lost, sign-in required, invalid credentials,
  validation refusal, idempotency conflict and Account Kit failure. Use the
  04 error envelope. For browser hints adapt `app/services/auth/access_grant.ts`
  with TimeLens permissions and the viewing allowlist.
- Port `apps/frontend/src/components/ui/*` and
  `components/{MasqueradeBanner,CommandPalette}.tsx`,
  `lib/{cn,theme,shortcutFilters,displayPrefs}.ts`, `hooks/useIsMobile.ts`
  and `i18n/{index.ts,runtime.ts,i18n.test.tsx}` with focused tests.
  Adapt the tests to the English catalogue and include the compiler fixture
  at `src/test/pseudoLocaleI18n.ts` only for tests that exercise it.
  Adapt navigation and command targets to 05 and 08.
- Port `packages/i18n/{package.json,project.inlang/settings.json}` with the
  TimeLens English catalogue from 08. Compile messages before checking any
  consumer. Adapt `apps/frontend/vite.config.ts` to point Paraglide at the
  workspace project and alias both `@timelens/i18n` subpaths to the live
  `packages/i18n/dist/` modules for development and tests. Verify an edited
  message appears without reinstalling injected workspace dependencies.
  Generate the backend client registry before frontend checks.
- Adapt `apps/frontend/index.html` and the backend’s
  `app/controllers/spa_fallback_controller.ts` to render the English
  document language, loading and no-script copy before React starts.
  Escape inserted text and keep the fallback stateless. Use the same
  generated messages in the browser. Do not add a language selector.
- Keep the light default and use the sheet through 767px. From 768px,
  collapse the 12rem sidebar initially at widths up to 1023px or heights up
  to 480px unless the user has chosen otherwise. Adapt the theme to TimeLens
  terracotta and retain the viewing countdown. The timer counts up. Verify
  desktop, sheet and theme behaviour with the TimeLens routes. Translate the sidebar sheet title and description through Paraglide.
- For native packaging in 4.2, adapt
  `scripts/release/build-release-archive.mjs`, `packaging/release/*` and
  `.github/workflows/{codeql,scorecard,security,release-tarballs}.yml`.
  Stage the compiled backend and production dependencies as in 06 using
  `pnpm --filter @timelens/backend deploy --prod --legacy --no-optional <stage>`.
  Keep `better-sqlite3` in required production dependencies. Adapt the
  archive builder to ship the tooling runtime check as a production dependency.
  Preserve the approved build-script policy, repair backend self-links and
  verify every
  dependency link resolves inside the artifact. Build `better-sqlite3` for each
  supported native architecture and test the extracted archive.

## 2. Backend auth and package glue

### 2.1 `apps/backend/providers/package_callbacks_provider.ts`

- In `register()` bind lazy `timelens.admission_rules`,
  `timelens.masquerade_authority` and `timelens.password_confirmation_rules`.
- In `boot()` register factories with `AccountKitCallbackConfiguration` and
  `MasqueradeCallbackRegistration`. Resolve Kit-dependent services only when
  their callbacks run. Resolving them during Kit construction can deadlock
  the container.
- Return the Lucid `users` adapter, `authorize` callbacks from
  `accessControlKitCallbacks({ admission: 'required', onInvitationAccepted })`,
  and registration field mapping. Validate the display name. Do not duplicate
  these fields in `config/account_kit.ts`.
- Compose `withInvitationEvidence` around the Access Control invitation
  callback. Kit invokes the callback once per matching invitation in ascending
  scope order. Recheck each invitation’s own scope in the supplied transaction.
  A failure rolls back the full acceptance. For a company invitation, require
  the installation company, resolve the inviter in `trx` and check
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
- Pass `scope: companyId` explicitly to Kit’s `invitations.list`, `send`,
  `resend` and `revoke` for company routes. Never omit scope or accept an
  operator invitation ID here. Treat any scope returned by `invitations.inspect`
  as a preview. Acceptance rechecks the locked invitation. For issuer writes
  bind the real issuer’s current sign-in and route scope to the request. Allow the initial permission preflight
  without a transaction. In the transactional authorisation callback
  recheck that sign-in through `currentInTransaction` and compare the
  actual invitation scope with the route. Bind the server-selected operation
  to the existing issuer context. For resend, check the locked recipient with
  `admission.eligibleDomain(invitation.email)` in [both Kit permission reads](https://github.com/Kevinjohn/oss-adonisjs-account-kit/blob/v0.19.0/src/invitation_management.ts#L39-L128)
  through `authorize.manageInvitation` after checking issuer authority. Throw
  the product domain refusal before rotation. Keep revoke available even when
  the address no longer qualifies. Do not query the root connection
  from that callback. During acceptance check the original inviter’s current
  authority independently of the accepting user’s session.
- Use the Kit service calls in 01 for issue and resend after checking company
  authority. Keep manual delivery out of managed endpoints and request input.
  With SMTP unconfigured, project `{ invitation, url }` as the public invitation
  and a one-time `invitationLink`. With configured mail use the normal invitation
  projection alone. Never persist or log the URL or copy it into a list, audit
  event or cache. Keep the required notification callback. No capture service
  or request-local slot is needed. Distinguish 04’s confirmed delivery failure,
  committed manual failure, uncertain mail delivery and unproven outcome.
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
  package's credential revision and session revocation behaviour. Recheck
  current identity authority before each effect in the owning transaction.
  On reset consumption reject suspended or scrubbed identities. Check live
  policy without assuming the token exposes its issuance channel. Never
  record passwords, tokens or credential hashes. On email change
  refuse a pre-setup change or ineligible new domain so the transaction rolls back. For an eligible
  member advance the profile version and company revision in
  the supplied transaction. Publish the refresh hint only after commit.
- Register the Masquerade native adapter using `accountKitAuthority`, the shared
  session user provider and the managed web guard. Set `bar: false` in
  Masquerade configuration because TimeLens renders its own banner. Require
  an admitted operator with active company permission and an active target
  whose role does not exceed the operator's. Deny edit access. Recheck both
  identities in the exact route company on each request. The request
  sign-in provider exposes the raw web and effective guards.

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
requests appear in `admission.list({ scope: companyId, status: 'pending', limit: 25, ... })`.
Admission uses the [Lucid adapter’s batched lookup](https://github.com/Kevinjohn/oss-adonisjs-account-kit/blob/v0.19.0/src/adapters/lucid.ts#L249-L263)
in the supplied transaction. Follow `nextCursor` to null even after short
or empty filtered pages. GET bootstrap reads the record and never requests
admission. Invitation recipients bypass this step.

**Deciding a request.** Pass the authorised route’s `scope: companyId` to
`admission.list`, `approve` and `reject`. Scope supplies policy context.
The decision itself is account-wide. In `list` and `decide` check the
approver’s current authority in that company. In `filterList` use the
supplied transaction to return only eligible pending applicants, preserving
the package’s order and cursor. Include eligible open applicants who have
no membership. Exclude the actor, existing or suspended members, invitation
records and ineligible accounts.

Only if repeated lookups are costly, use `admission.evaluateUsers(ids, trx)`
for decisions or `memberships.listForUsers(ids, { status: 'all', trx })`
for memberships. Missing accounts have no evaluation. An empty membership
array means no memberships. Preserve the intended scope and include suspended
members in the exclusion. Keep locked single-subject checks on writes.

For lists and explicit decisions pass the real actor ID,
`credential: 'live'` and a `current({ trx })` callback that verifies
`accountKit.authentication.currentInTransaction(current, trx)`, returns the
verified actor ID and refuses revoked or inactive credentials.

For an explicit approval or decline only, extend that live `current({ trx })`
callback. The package already holds the actor and subject locks. After
verifying the session, check the actor’s current admission and company
authority before looking up the applicant. Require verified email, an
eligible domain and a requested, undecided, non-invitation record from
`admission.record(userId, trx)`. Require no existing membership using
`memberships.listScopesForUser({ userId, status: 'all', trx })` so suspended
accounts count too. Reject a stale decision. The shared `authorize.decide`
also runs for inviter approval with the invitation’s scope, so keep the
explicit-request condition in the live callback. Leave transaction ownership
to the package.

Account Admission owns approval. At 1.4 use the released set in 10.
The pinned CapacityLens service illustrates the transaction boundary. Use
`onApprovedTransaction({ actor, subject, record, scope, trx })` after the
approval write and before commit. Recheck the live approver, subject
eligibility, domain, admission, sole installation company and intended
membership in the supplied transaction. Grant exactly the member role
through `memberships.grant({ scopeId, userId, role: 'member', trx })`, create
the default permanent profile with 2,400 weekly minutes and zero rates,
record the grant through the membership hook and advance the company revision
together. Keep the callback database-only. Throw on failure so approval,
grant, profile, audit and revision roll back together. Publish once after
commit. Return 200 only after commit. Handle [confirmed post-commit failures](https://github.com/Kevinjohn/oss-adonisjs-account-admission/blob/v0.13.0/src/notifications.ts)
at the operation boundary. Preserve `E_ADMISSION_POST_COMMIT` per 04 and
the committed grant’s revision hint. Reconcile from current state without
repeating the decision. Never emit from a retried transaction attempt.

Recover an existing approved applicant’s missing grant on the next verified sign-in or explicit
`POST /account/provision-membership`. In a fresh Kit transaction recheck the
verified applicant’s `requestedAt`, live approved decision with
`actorKind: 'user'` and non-null `actorId`, absence of an invitation,
current eligibility, sole company and admission policy. Grant and create the profile, audit and revision
together as above. GET remains read-only. Concurrent retries converge under
the SQLite writer lock and unique membership and profile keys. Return an
existing active membership unchanged. Refuse suspended or anonymised
identities, ambiguous companies, operator claims and ineligible accounts.
Never restore access implicitly or grant a default membership to an invited
account. Keep bootstrap and session gate reads inert. Do not repair grants
from read paths or withdraw an approval as a side effect. Do not depend on
an account-level approved-company field. Recheck domain eligibility before
granting and on access even when a membership already exists.

Keep the successful sign-in separate from that recovery transaction. Preserve
its session on a recovery failure. Read current bootstrap as in 04 §4.1 and
report any follow-up failure safely. Never infer a stored grant from a timeout
or retry a password submission.

Exercise callback rollback, interruption after an older two-stage approval,
read-only status checks and simultaneous sign-in and retry. Observe one grant,
profile, audit event and revision advance. Recheck current permissions for
every identity effect, including session revocation, credential changes,
invitation acceptance and recovery. Verify post-commit notification failure
and uncertain responses independently of transaction failure.

### 2.2 `apps/backend/app/services/auth/current_actor_service.ts`

- Use `withActor(signIn, async ({ trx, actor, kitContext }) => { ... })` for
  product operations. Read `signIn.session.current()` and authenticate the
  effective guard before opening `accountKit.authentication.withCurrent`.
  The method owns the transaction and verifies the session and credential
  revision. Pass its `trx` to every query and package operation.
  `admission.withAdmitted` opens `withCurrent` itself. Never nest it here or
  use it for bootstrap or pending applicants.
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
  access on each operation. While viewing, recheck both accounts’ verification,
  domain, admission, active membership in this company and relative rank in
  that same read transaction before projecting any target data. A prior
  middleware check alone cannot establish that snapshot’s authority.
- For deduplicated writes, retain the package’s `{ result, replayed }`
  through commit so only fresh changes publish events. `authorizeAccess`
  checks current receipt visibility. A replay-only attempt on the fresh
  branch refuses and rolls back before spending proof as in 01 and 04.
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
  acceptance and all `/companies/:companyId/invitations` reads and writes. These invitation
  routes still check current company membership and issuer permission and
  refuse management while viewing.
  For signed-in unsafe raw routes explicitly compare `X-Masquerade-Context` with the control
  service’s `status(ctx).contextToken`. Neither the blocker nor effective
  route middleware supplies this freshness check on raw routes.
- Raw bootstrap, control and sign-out bypass the account blocker. Pass the
  observed header as `expectedContext` to both `start` and `stop`.
  Start requires current company permission and `access: 'view'`. Stop
  needs the real sign-in, allowed origin and current context. Keep it
  available without company or target access. Use the raw account stop route
  in 04 outside company discovery. Return 204 on success, then let the client
  fetch bootstrap. Even on ambiguous discovery, project only the permitted
  control fields beside the error for a valid real session. Require a new
  explicit stop after a context mismatch.
  Raw status may project an expired active row as idle with its existing
  token. A matching stop clears it successfully. A start against that row
  clears it and returns a context conflict. Do not equate elapsed time with
  a mismatched token or bypass effective admission on business requests.
- At 1.4 use the configured runtime from `@kevinjohn/adonisjs-masquerade/services/main`.
  Call `runtime.prune()` in the existing maintenance loop. Do not launch Ace
  from that loop. Use one bounded pass at a time. If `retentionDrained` is false,
  let the next pass continue. Report confirmed progress, phase and uncertainty
  on `E_MASQUERADE_PRUNE_PROGRESS`. Preserve failures and allow later passes
  to recover. Stop scheduling and await in-flight work before closing the store.
  Live requests still enforce expiry.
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

**Credential routes and origin protection.** Preserve the TimeLens lifecycle
routes and POST methods in 04 §4. Adapt `app/validators/request_rules.ts`
and pass `requestData(request, request.body())` to credential validators.
Reject reserved body fields and tokens supplied in query strings. Apply
Origin Guard after CORS as the CSRF protection for unsafe
requests. Follow 01 for exact origin and fetch-metadata handling. Keep session
cookies HTTP-only and enforce each route’s authentication and authorisation checks.

Keep raw `web` invitation management under the Account Kit blocker. Test list,
create, resend and revoke with an authorised administrator and one viewing as a member,
including live permission and session changes. Test public link acceptance
independently, including expired and consumed tokens and
cross-origin refusals.

**Company events.** Adapt the process-singleton events service and provider.
Cap streams at 10 per real user and 256 globally. First return 204 at the
per-user limit, leaving existing streams intact. Otherwise return
`503 E_SERVICE_UNAVAILABLE` at the global limit. Subscribe before reading the initial revision and buffer
intervening revisions. Coalesce pending revisions to the highest observed,
serialise checks and recheck closure after each await. Recheck live authorisation for each event and the
25-second revision heartbeat before writing. Suppress stale duplicate change
notifications. Heartbeats may repeat the current revision. Use a 75-second idle timeout on
established streams with a longer proxy timeout. Keep a 20-minute
maximum lifetime and 64 KiB write-buffer limit. Clean up subscriptions, timers and streams on
disconnect, failed authorisation, buffer overflow and shutdown. Close affected
streams on sign-out, suspension and viewing-mode changes. Test caps, cleanup,
initial subscription races and permission revocation during a live stream.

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
