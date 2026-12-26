# 03 — Complete Database Schema, Migrations, Triggers & Lucid Models

All migrations live in `apps/backend/database/migrations/` with deterministic chronological prefixes. Product DDL targets **SQLite 3** through `better-sqlite3` in the single-process deployment. Enable foreign keys on every connection.

---

## 1. Migration helpers and database invariants

All product IDs are application-generated UUIDs. Explicit `NOT NULL` is required on
text primary keys because SQLite permits null values in a non-integer primary key.
Use the owning migration's schema builder. The Knex schema builder has no `db`.

```ts
import type { BaseSchema } from '@adonisjs/lucid/schema'

type SchemaBuilder = BaseSchema['schema']
type TableBuilder = Parameters<Parameters<SchemaBuilder['createTable']>[1]>[0]

export function metadata(table: TableBuilder) {
  table.string('id', 128).notNullable().primary()
  table.string('created_at', 32).notNullable()
  table.string('updated_at', 32).notNullable()
  table.integer('version').notNullable().defaultTo(1)
  table.check('version >= 1 AND version <= 2147483647')
}

export function scoped(table: TableBuilder) {
  metadata(table)
  table.string('company_id', 128).notNullable().references('id')
    .inTable('companies').onDelete('RESTRICT')
  table.index(['company_id'])
}

type Reference = readonly [column: string, target: string, targetScopeColumn?: string]

// Names are static migration identifiers, never request input.
export function guardCompany(
  schema: SchemaBuilder,
  table: string,
  references: ReadonlyArray<Reference> = [],
  immutable: readonly string[] = []
) {
  for (const [column, target, scope = 'company_id'] of references) {
    for (const op of ['INSERT', 'UPDATE'] as const) {
      const changed = op === 'UPDATE' ? `NEW.${column} IS NOT OLD.${column} AND ` : ''
      schema.raw(
        `CREATE TRIGGER ${table}_${column}_${op.toLowerCase()} BEFORE ${op} ON ${table} ` +
        `WHEN ${changed}NEW.${column} IS NOT NULL AND NOT EXISTS ` +
        `(SELECT 1 FROM ${target} WHERE id = NEW.${column} AND ${scope} = NEW.company_id) ` +
        `BEGIN SELECT RAISE(ABORT, 'cross-company reference'); END`
      )
    }
  }
  const changed = ['company_id', ...immutable]
    .map((column) => `NEW.${column} IS NOT OLD.${column}`).join(' OR ')
  schema.raw(
    `CREATE TRIGGER ${table}_scope_immutable BEFORE UPDATE ON ${table} WHEN ${changed} ` +
    `BEGIN SELECT RAISE(ABORT, 'immutable scope or parent'); END`
  )
}

export function dropCompanyGuards(schema: SchemaBuilder, table: string,
  references: ReadonlyArray<Reference> = []) {
  for (const [column] of references) {
    schema.raw(`DROP TRIGGER ${table}_${column}_insert`)
    schema.raw(`DROP TRIGGER ${table}_${column}_update`)
  }
  schema.raw(`DROP TRIGGER ${table}_scope_immutable`)
}
```

Add the primary key `id` to the immutable list for each table with that key.
The `immutable` list also includes parent IDs where specified below. Create guards
after the table and drop them before dropping the table on rollback. Use the same
reference list for installation and removal. Run DDL in the migration transaction. The package-owned tables retain their published definitions.

## 2. Migration order and table definitions

Use a single migrations directory and unique, increasing numeric prefixes on a
fresh installation. Publish the exact pinned package stubs before running migrations,
then assign the prefixes below without changing the published bodies. Preserve
filenames once applied. The Account Kit manifest is the pinned
`src/setup/migration_definitions.ts` order. Its generated migrations assume an
existing users table. Configure Account Kit with user-id-type string, and Access Control with string scope and user key types. Package user and scope columns use string(254); use string(254) for users.id and string(128) for company IDs. Preserve the generated package suffixes, including _account_kit_. Do not run package configure again over these files.

### Identity and package migrations

| Prefix | Migration |
| --- | --- |
| 001 | Create companies, as below |
| 002 | Create users with string UUID primary key, full_name, unique email(254), password, created_at and updated_at |
| 003–014 | Account Kit in order, as listed below |
| 015 | AdonisJS session table for database-backed sessions |
| 016 | AdonisJS limiter rate limits table |
| 017 | Account Admission create_account_admissions |
| 018 | Access Control access_control_create_memberships, scope table companies, user table users, integer increments ID |
| 019–020 | Masquerade create_masquerade_modes then create_masquerade_events |
| 021 | Confirm Action with Password create_password_confirmations_table |
| 022 | Request Deduplication create_request_receipts_table, retaining both full unique indexes |
| 023 | Audit Log create_audit_events_table |

Account Kit 003–014 in order

1. add_account_columns_to_users
2. create_password_reset_tokens
3. create_email_verification_tokens
4. create_account_invitations
5. create_account_transaction_lock
6. create_social_identities
7. create_social_transactions
8. create_social_sensitive_proofs
9. create_social_handoff_codes
10. create_login_link_tokens
11. create_account_sessions
12. add_scope_to_account_invitations

Use each package's pinned configure/publish mechanism and migration templates.
Account Kit's add-account-columns migration makes password nullable and requires
SQLite 3.53 or newer. Verify the bundled better-sqlite3 version at installation.
Do not hand-copy package DDL or replace its integer membership ID with a UUID.

After package migrations, add company revisions and membership protection in 024.
TimeLens uses operator decisions only for the initial owner. Add a unique
SQLite index on `account_admissions(approval_actor_kind) WHERE approval_actor_kind = 'operator'`
in 024. The package keeps that value when a waiting approval attaches to the
new user. A second operator decision must fail without leaving a second usable
invitation. Cancellation before acceptance releases the slot. Remove the index
on rollback. Test against the actual 017 template and bootstrap transaction.
The operator runs `timelens:bootstrap-owner` through the package bootstrap flow.
The first-company transaction admits only the sole verified, admitted identity
with the matching live bootstrap approval. Recheck that no company exists and
create its owner membership and profile together. Seed the common task types
from the setup defaults in the same transaction. The company singleton constraint prevents a
second company even through an alternate creation path. Credential confirmation
uses the package confirmation flow for sensitive actions.

Disable physical account and membership deletion in application routes. Enforce
durable membership identity with SQLite triggers rejecting DELETE and changes
to id, scope_id or user_id. Suspension and member scrubbing retain membership
and financial references. Company deletion is outside the product lifecycle.

### Product migrations

#### `001_create_companies_table.ts` (`companies`)

- `metadata(table)`
- `installation_slot`: integer NOT NULL UNIQUE DEFAULT 1, CHECK (installation_slot = 1).
- `name`: `string(120).notNullable()`
- `color`: `string(32).notNullable()`
- `timezone`: `string(64).notNullable().defaultTo('Europe/London')`
- `currency_code`: `string(3).notNullable().defaultTo('GBP')`
- `week_starts_on`: `integer().notNullable().defaultTo(1)` — CHECK (week_starts_on IN (0,1))
- `working_days`: `text().notNullable().defaultTo('[1,2,3,4,5]')` (validated JSON array)
- `date_style`: `string(32).notNullable().defaultTo('day-month')` — CHECK (date_style IN ('day-month','day-ordinal-month','month-day','month-day-ordinal'))
- `time_format`: `string(16).notNullable().defaultTo('clock')` — CHECK (time_format IN ('clock','decimal'))
- `billing_rounding_minutes`: `integer().notNullable().defaultTo(1)` — CHECK (billing_rounding_minutes IN (1,6,15,30))
- `billing_rounding_mode`: `string(16).notNullable().defaultTo('up')` — CHECK (billing_rounding_mode IN ('up','nearest'))
- `approval_required`: integer NOT NULL DEFAULT 1, CHECK (approval_required IN (0,1))
- `language`: `string(16).notNullable().defaultTo('en')`
- Timezone, currency and week start are fixed at setup. Reject changes to these
  fields, id and installation_slot with an update trigger.

#### `024_create_company_revisions_table.ts` (`company_revisions`)

- `company_id`: string(128) NOT NULL primary key, FK companies RESTRICT.
- `revision`: bigint NOT NULL DEFAULT 1, CHECK (revision BETWEEN 1 AND 9007199254740991).
- `updated_at`: string(32) NOT NULL.
- Advance the revision in the same transaction as product mutations for
  synchronization and events. Reject decreases. It has no authority over billing
  preview validity or authentication.

#### `025_create_dismissals_tables.ts`
- `company_getting_started_dismissals` and `product_orientation_dismissals`
  have NOT NULL company_id FK companies RESTRICT, NOT NULL user_id FK users
  RESTRICT, dismissed_at string(32) NOT NULL, and primary key (company_id,user_id).
- Protect both keys from changes with guardCompany, no references and immutable
  ['user_id']. Validate active membership before writing. Exclude from exports.

#### `026_create_member_profiles_table.ts` (`member_profiles`)
- `scoped(table)`
- `membership_id`: `integer().unsigned().notNullable().unique().references('id').inTable('memberships').onDelete('RESTRICT')` matches Access Control’s `increments('id')` primary key.
- `anonymised_at` string(32) nullable. Permanent marker set on member scrubbing; never clear it.
- `employment_type`: `string(24).notNullable().defaultTo('permanent')` — `CHECK (employment_type IN ('permanent','contractor','freelancer'))`
- `weekly_capacity_minutes`: `integer().notNullable().defaultTo(2400)` — `CHECK (weekly_capacity_minutes >= 0 AND weekly_capacity_minutes <= 10080)`
- `default_billable_rate_minor`: `bigInteger().notNullable().defaultTo(0)` — `CHECK (default_billable_rate_minor >= 0)`
- `default_cost_rate_minor`: `bigInteger().notNullable().defaultTo(0)` — `CHECK (default_cost_rate_minor >= 0)`
- `guardCompany(schema, 'member_profiles', [['membership_id', 'memberships', 'scope_id']], ['id', 'membership_id'])`

Use the profile’s `version` as the member version exposed in 11. In the
same transaction advance it once for a role, status, profile or displayed
identity change. Transfer advances both profiles. Explicit administrative
sign-out also advances the target version so a repeated stale request cannot
revoke a new sign-in. Invitations and registration grants create one profile
at version 1. Do not rely on a version column in the package membership table.

#### `027_create_task_types_table.ts` (`task_types`)
- `scoped(table)`
- `name`: `string(120).notNullable()`
- `is_billable_default`: `integer().notNullable().defaultTo(1)` — `CHECK (is_billable_default IN (0, 1))`
- `is_common_default`: `integer().notNullable().defaultTo(1)` — `CHECK (is_common_default IN (0, 1))`
- `deleted_at`: `string(32).nullable()`
- `index(['company_id', 'deleted_at', 'name'])`
- `guardCompany(schema, 'task_types', [], ['id'])`

#### `028_create_clients_table.ts` (`clients`)
- `scoped(table)`
- `name`: `string(120).notNullable()`
- `code_name`: `string(120).nullable()`
- `is_private`: `integer().notNullable().defaultTo(0)` — `CHECK (is_private IN (0, 1))`
- `notes`: `text().nullable()`
- `deleted_at`: `string(32).nullable()` *(soft delete via `withSoftDeletes`)*
- `CHECK (is_private = 0 OR (code_name IS NOT NULL AND length(trim(code_name)) > 0))`
- `index(['company_id', 'deleted_at', 'name'])`
- `guardCompany(schema, 'clients', [], ['id'])`

#### `029_create_projects_table.ts` (`projects`)
- `scoped(table)`
- `client_id`: `string(128).notNullable().references('id').inTable('clients').onDelete('RESTRICT')`
- `name`: `string(120).notNullable()`
- `code`: `string(32).nullable()`
- `code_name`: `string(120).nullable()`
- `is_private`: `integer().notNullable().defaultTo(0)` — `CHECK (is_private IN (0, 1))`
- `color`: `string(32).notNullable()`
- `assignment_mode`: `string(24).notNullable().defaultTo('all_members')` — `CHECK (assignment_mode IN ('all_members','assigned_only'))`
- `billing_model`: `string(24).notNullable().defaultTo('project_rate')` — `CHECK (billing_model IN ('non_billable','project_rate','person_rate','fixed_fee'))`
- `hourly_rate_minor`: `bigInteger().nullable()` — `CHECK (hourly_rate_minor IS NULL OR hourly_rate_minor >= 0)`
- `budget_type`: `string(24).notNullable().defaultTo('none')` — `CHECK (budget_type IN ('none','total_hours','total_fee'))`
- `budget_minutes`: `bigInteger().nullable()` — `CHECK (budget_minutes IS NULL OR budget_minutes > 0)`
- `budget_fee_minor`: `bigInteger().nullable()` — `CHECK (budget_fee_minor IS NULL OR budget_fee_minor > 0)`
- `budget_includes_non_billable`: `integer().notNullable().defaultTo(0)` — `CHECK (budget_includes_non_billable IN (0, 1))`
- `entry_history_locked` integer NOT NULL default 0, check in (0,1). Set to 1 when any entry is first created, including a running timer. Never reset after deletion or archival.
- `starts_on`: `string(10).nullable()`
- `ends_on`: `string(10).nullable()`
- `notes`: `text().nullable()`
- `deleted_at`: `string(32).nullable()`
- `CHECK (is_private = 0 OR (code_name IS NOT NULL AND length(trim(code_name)) > 0))`
- `CHECK (starts_on IS NULL OR ends_on IS NULL OR starts_on <= ends_on)`
- For `project_rate` require a non-null `hourly_rate_minor`, including an explicit zero if intended. Other models require null. Check exactly one matching budget ceiling for hours or fee, with both null for none. A fixed_fee project requires total_fee. Its ceiling is contract revenue and has no per-entry allocation. Reject a fee budget for non_billable, and require budget_includes_non_billable for its hours budgets.
- Once entry_history_locked is 1, reject crossing into or out of fixed_fee and changing the budget type or contract amount of a fixed_fee project. Enforce the irreversible latch and these restrictions with SQLite triggers.
- `index(['company_id', 'deleted_at', 'client_id', 'name'])`
- `guardCompany(schema, 'projects', [['client_id', 'clients']], ['id'])`

#### `030_create_project_tasks_table.ts` (`project_tasks`)
- `scoped(table)`
- `project_id`: `string(128).notNullable().references('id').inTable('projects').onDelete('RESTRICT')`
- `task_type_id`: `string(128).notNullable().references('id').inTable('task_types').onDelete('RESTRICT')`
- `is_billable`: `integer().notNullable().defaultTo(1)` — `CHECK (is_billable IN (0, 1))`
- `is_active`: `integer().notNullable().defaultTo(1)` — `CHECK (is_active IN (0, 1))`
- `unique(['project_id', 'task_type_id'])`, plus unique (id,project_id) for composite FKs. Project and task_type IDs are immutable after creation.
- `guardCompany(schema, 'project_tasks', [['project_id', 'projects'], ['task_type_id', 'task_types']], ['id', 'project_id', 'task_type_id'])`

#### `031_create_project_assignments_table.ts` (`project_assignments`)
- `scoped(table)`
- `project_id`: `string(128).notNullable().references('id').inTable('projects').onDelete('RESTRICT')`
- `membership_id`: `integer().unsigned().notNullable().references('id').inTable('memberships').onDelete('RESTRICT')`
- `hourly_rate_minor`: `bigInteger().nullable()` — person-rate assignment override, CHECK 0–100000000 when nonnull.
- `unique(['project_id', 'membership_id'])`
- `index(['company_id', 'membership_id'])`
- `guardCompany(schema, 'project_assignments', [['project_id', 'projects'], ['membership_id', 'memberships', 'scope_id']], ['id', 'project_id', 'membership_id'])`

#### `032_create_timesheet_weeks_table.ts` (`timesheet_weeks`)
- `scoped(table)`
- `membership_id`: `integer().unsigned().notNullable().references('id').inTable('memberships').onDelete('RESTRICT')`
- `week_start_date`: `string(10).notNullable()`
- `status`: `string(16).notNullable().defaultTo('draft')` — `CHECK (status IN ('draft','submitted','returned','approved'))`
- `submitted_at`: `string(32).nullable()`
- `reviewed_by_membership_id`: `integer().unsigned().nullable().references('id').inTable('memberships').onDelete('RESTRICT')`
- `reviewed_at`: `string(32).nullable()`
- `return_note`: `text().nullable()`
- `unique(['company_id', 'membership_id', 'week_start_date'])`
- `index(['company_id', 'status', 'week_start_date'])`
- `guardCompany(schema, 'timesheet_weeks', [['membership_id', 'memberships', 'scope_id'], ['reviewed_by_membership_id', 'memberships', 'scope_id']], ['id', 'membership_id', 'week_start_date'])`

#### `033_create_time_entries_table.ts` (`time_entries`)
- `scoped(table)`
- `membership_id`: `integer().unsigned().notNullable().references('id').inTable('memberships').onDelete('RESTRICT')`
- `project_id`: `string(128).notNullable().references('id').inTable('projects').onDelete('RESTRICT')`
- `project_task_id`: `string(128).notNullable().references('id').inTable('project_tasks').onDelete('RESTRICT')`
- `spent_date`: `string(10).notNullable()`
- `duration_minutes`: `integer().notNullable().defaultTo(0)` — `CHECK (duration_minutes >= 0 AND duration_minutes <= 1440)`
- `timer_started_at`: `string(32).nullable()`
- `notes`: `text().nullable()`
- `billing_model` string(24) NOT NULL, snapshot of the project model, check in ('non_billable','project_rate','person_rate','fixed_fee').
- `is_billable`: `integer().notNullable().defaultTo(1)` — `CHECK (is_billable IN (0, 1))`
- `billable_rate_minor`: `bigInteger().notNullable().defaultTo(0)` — `CHECK (billable_rate_minor >= 0)`
- `cost_rate_minor`: `bigInteger().notNullable().defaultTo(0)` — `CHECK (cost_rate_minor >= 0)`
- `deleted_at`: `string(32).nullable()`
- Add composite FK (project_task_id,project_id) REFERENCES project_tasks(id,project_id) RESTRICT.
- Check deleted_at IS NULL OR timer_started_at IS NULL.
- Check non_billable implies is_billable = 0, and non-billable or fixed_fee entries have zero billable_rate_minor.
- `CHECK (timer_started_at IS NOT NULL OR duration_minutes > 0)`
- **SQLite partial unique index:**
  ```sql
  CREATE UNIQUE INDEX idx_time_entries_single_running_timer
  ON time_entries (company_id, membership_id)
  WHERE timer_started_at IS NOT NULL AND deleted_at IS NULL
  ```
- Guard id, company_id and membership_id as immutable, using these references with `guardCompany` `[['membership_id', 'memberships', 'scope_id'], ['project_id', 'projects'], ['project_task_id', 'project_tasks']]`
- The composite foreign key above enforces the project/task match. Billing eligibility uses the entry's billing_model snapshot. Resolve snapshots on creation or an actual change to project, task or billable flag for eligible unlocked, unbilled entries. Existing entries retain their rates when configuration changes.

---

#### `034_create_billing_batches_table.ts` (`billing_batches`)
- `scoped(table)`
- `reference`: `string(64).notNullable()`
- `client_id`: `string(128).nullable().references('id').inTable('clients').onDelete('RESTRICT')`
- `period_start`: `string(10).notNullable()`
- `period_end`: `string(10).notNullable()`
- `currency_code`: `string(3).notNullable()`
- `rounding_minutes`: `integer().notNullable()` — `CHECK (rounding_minutes IN (1, 6, 15, 30))`
- `rounding_mode`: `string(16).notNullable()` — `CHECK (rounding_mode IN ('up','nearest'))`
- `entry_count`: `integer().notNullable()` — check 1–5000
- `total_raw_minutes`: `bigInteger().notNullable()` — `CHECK (total_raw_minutes >= 0)`
- `total_billed_minutes`: `bigInteger().notNullable()` — `CHECK (total_billed_minutes >= 0)`
- `total_amount_minor`: `bigInteger().notNullable()` — `CHECK (total_amount_minor >= 0)`
- `approval_required` integer NOT NULL check in (0,1), snapshotted at creation.
- `status`: `string(16).notNullable().defaultTo('locked')` — `CHECK (status IN ('locked','voided'))`
- `notes`: `text().nullable()`
- Check locked means all void fields null and voided means all nonnull.
- `created_by_membership_id`: `integer().unsigned().notNullable().references('id').inTable('memberships').onDelete('RESTRICT')`
- `voided_at`: `string(32).nullable()`
- `voided_by_membership_id`: `integer().unsigned().nullable().references('id').inTable('memberships').onDelete('RESTRICT')`
- `void_reason`: `text().nullable()`
- `CHECK (period_start <= period_end)`
- `unique(['company_id', 'reference'])`
- `index(['company_id', 'status', 'created_at'])`
- `guardCompany(schema, 'billing_batches', [['client_id', 'clients'], ['created_by_membership_id', 'memberships', 'scope_id'], ['voided_by_membership_id', 'memberships', 'scope_id']], ['id'])`

#### `035_add_billing_links_and_create_billing_batch_lines.ts`

- Add nullable `billing_batch_id` FK billing_batches RESTRICT and nullable
  `billed_minutes` to time_entries. Check that both are null or both present,
  with billed_minutes in 1–1440, timer_started_at null and deleted_at null.
- Index (company_id,billing_batch_id). Add INSERT and UPDATE guards for the
  batch reference, requiring the referenced batch to belong to the same company
  and be locked. Install these after the columns exist.
- Create the lines table and its guards below. On rollback drop line guards and
  lines first, then the entry batch guards and index. Remove billed_minutes
  before billing_batch_id using SQLite's supported column removal, or rebuild
  time_entries with its original constraints and indexes inside the migration
  transaction. Reject rollback while any billing batches or lines exist, including voided ones.

Create `billing_batch_lines` in migration 035.

- `scoped(table)`
- `billing_batch_id` and `time_entry_id` string(128) NOT NULL FK billing_batches
  and time_entries RESTRICT.
- `membership_id` integer NOT NULL FK memberships RESTRICT.
- `client_id`, `project_id` and `project_task_id` string(128) NOT NULL FK
  clients, projects and project_tasks RESTRICT. Add composite FK
  (project_task_id,project_id) REFERENCES project_tasks(id,project_id) RESTRICT.
- `spent_date` string(10) NOT NULL, `raw_minutes` integer NOT NULL check 1–1440,
  `billed_minutes` integer NOT NULL check 1–1440,
  `billable_rate_minor` bigint NOT NULL check 0–100000000,
  `amount_minor` bigint NOT NULL check 0–9007199254740991.
- Unique (billing_batch_id,time_entry_id); index (company_id,billing_batch_id,id)
  and (company_id,time_entry_id).
- Guard every reference against its company, using memberships.scope_id for
  membership_id. The references are billing_batch_id to billing_batches,
  time_entry_id to time_entries, membership_id to memberships.scope_id,
  client_id to clients, project_id to projects and project_task_id to
  project_tasks. Make id and company_id immutable. Reject all UPDATE and
  DELETE operations on lines.
- Create lines and update live entry links in the batch transaction. On void,
  clear live links and billed_minutes before marking the batch voided. Preserve
  lines and batch totals for
  print and CSV, even after an entry is edited or re-billed. Lines contain no
  names or notes. Resolve current names and privacy projections from membership,
  client, project and task relations, including archived records. The issue
  transaction checks that each line matches its selected entry and that the
  client matches the project. Do not expose
  live entry notes as historical line notes.

### Additional database guards

Install SQLite BEFORE UPDATE or DELETE triggers as appropriate. Compare nullable
values with `IS NOT`. Drop triggers before dropping their tables on rollback.

- Projects reject a decrease of entry_history_locked. Once set, reject a
  changed client_id, crossing into or out of fixed_fee, and changes to a
  fixed_fee project's budget type or contract amount. Set the latch before
  inserting an entry or moving one to a project in the same transaction. Reject
  entry inserts or project changes unless the target project's latch is set.
- Memberships reject identity changes to id, scope_id and user_id, and DELETE.
  Member profiles reject changes to a nonnull anonymised_at. Company revisions
  reject decreases of revision.
- Billing batches retain reference, client_id, period bounds, currency,
  rounding, approval_required, count, totals, creator and created_at. Allow only
  locked to voided with all void fields populated, or unchanged status and void
  fields. Permit the privacy service to clear notes and replace a required
  void reason with `[redacted]` during member scrubbing. Financial fields
  remain unchanged. Reject DELETE.
- Billing batch lines reject all UPDATE and DELETE operations. Guard all
  references against company scope, using memberships.scope_id for membership_id.
  The composite foreign key also enforces the project/task pair.
- Timesheet draft has no submission or review fields. Submitted has only
  submitted_at. Approved and returned have submission and review instants and
  reviewer, with reviewed_at at or after submitted_at. Only returned has a
  nonempty return_note. Withdrawal or unlock clears obsolete fields and records
  the event in audit.
- Locked batches have all void fields null. Voided batches have all void fields
  present, a nonempty reason and voided_at at or after created_at. Cap
  entry_count at 5,000. Constrain hourly rates to 0–100,000,000 and other
  unsigned monetary values to the safe integer range.

Index foreign keys used for joins or delete checks, including references from
projects to clients, tasks to task types, entries to batches and batch lines to
their referenced records. Use company-prefixed indexes where practical.

### Shared integrity and transaction rules

Validate integer values and safe ranges before persistence and when decoding
SQLite values. Use `typeof(column) = 'integer'` in numeric CHECK constraints
where SQLite affinity alone could admit non-integer values. Compute each line amount with integer rounding, then sum the
amounts. Check each addition and final total. The batch transaction verifies
line count, total minutes and the sum of rounded amounts. Active entry links
must correspond to one line in a locked batch; no voided batch owns a live link.

Serialize company mutations in one SQLite write transaction. Acquire the write
lock before reading mutable company state and recheck current authority,
versions, week status, entry links and archive state. Retry only known transient
busy failures, with bounded retries. Publish SSE after commit. Compare
expectedVersion with the stored version in the UPDATE predicate and increment
version on success. A zero-row update is a conflict. Advance the company revision
for synchronization and events in the same transaction.

Billing preview returns a hash of the selected entry IDs and versions, eligibility
and relevant settings. Recompute and compare the hash inside the issue
transaction, with current authority and eligibility checks. A changed selection
requires a new preview. The company revision does not invalidate an otherwise
unchanged selection.

Member scrubbing retains membership and financial references. Clear personal
notes and identifying text within the defined scope, advance versions and
updated_at on affected mutable rows, and clear affected receipts. Revoke access
and credentials through the owning package flows. Keep immutable financial
snapshots intact.

For negative company-scope tests, exercise the guard migrations on isolated
fixture tables with two synthetic parent scopes and actual child constraints.
Test the production singleton separately against a second company insert.
Against the full application use foreign or absent IDs and verify no unscoped
result or mutation. Never disable a production constraint to make a journey pass.

## 3. Lucid models

Use `@kevinjohn/adonisjs-lucid-checked-columns` for ISO date, UTC timestamp and
JSON string columns. Generate UUIDs and canonical UTC ISO strings on creation in
the shared product model or creation service. Set created_at and updated_at on
insert and updated_at on each successful write. Query-builder writes bypass model
hooks, so the mutation service supplies these values and increments version.

Compose `withSoftDeletes` for Client, TaskType, Project and TimeEntry. Its
deletedAt contract is a Luxon DateTime and instance delete sets DateTime.local().
Declare the dateTime column on the archivable base model before composition,
with prepare/consume functions that convert to and from canonical UTC ISO strings.
The mixin preserves a declared dateTime column. Use instance delete/restore
inside the version-checked mutation transaction; do not use bulk soft-delete
methods, which format timestamps outside the canonical UTC mapping. Ensure the write
increments version and updated_at in the same transaction. Stop a running timer
before deleting it. Historical reports, billing and detail queries must
include archived parents with `withTrashed` or scoped SQL joins. Ordinary
catalogue queries exclude archived rows.

```ts
import { compose } from '@adonisjs/core/helpers'
import { BaseModel, column } from '@adonisjs/lucid/orm'
import { withSoftDeletes } from '@kevinjohn/adonisjs-lucid-soft-delete'
import { isoDateColumn, isoTimestampColumn } from '@kevinjohn/adonisjs-lucid-checked-columns'
import { DateTime } from 'luxon'

class ProductModel extends BaseModel {
  static selfAssignPrimaryKey = true
  @column({ isPrimary: true }) declare id: string
  @column(isoTimestampColumn('product', 'created_at')) declare createdAt: string
  @column(isoTimestampColumn('product', 'updated_at')) declare updatedAt: string
  @column() declare version: number
}

class ArchivableProduct extends ProductModel {
  @column.dateTime({
    prepare: (value: DateTime | null) => value?.toUTC().toISO() ?? null,
    consume: (value: string | null) => value === null ? null : DateTime.fromISO(value, { zone: 'utc' }),
  })
  declare deletedAt: DateTime | null
}

export default class TimeEntry extends compose(ArchivableProduct, withSoftDeletes) {
  static table = 'time_entries'
  @column() declare companyId: string
  @column() declare membershipId: number
  @column() declare projectId: string
  @column() declare projectTaskId: string
  @column(isoDateColumn('time_entries', 'spent_date')) declare spentDate: string
  @column() declare durationMinutes: number
  @column(isoTimestampColumn('time_entries', 'timer_started_at')) declare timerStartedAt: string | null
  @column() declare billingModel: string
  @column() declare notes: string | null
  @column({ consume: (v: number | boolean) => Boolean(v), prepare: (v: boolean) => v ? 1 : 0 })
  declare isBillable: boolean
  @column() declare billableRateMinor: number
  @column() declare costRateMinor: number
  @column() declare billingBatchId: string | null
  @column() declare billedMinutes: number | null
}
```

For an archive or restore the service obtains the scoped instance with the transaction client, reserves the next version with a conditional update and refreshes the instance in the same transaction using the correct visibility mode. For a trashed row, use a fresh scoped `onlyTrashed()` lookup instead of an ordinary refresh. Call the instance lifecycle with that transaction. Failure rolls back both statements. Use a single version advance. Verify the affected row and read the resulting state using the appropriate visibility before returning.

The creation service assigns the UUID and timestamps before saving. Map bigint
columns through checked safe-integer prepare/consume functions in the actual
models. The example's plain numeric columns stand for those shared checked
mappings. Validate timestamp and date strings on raw queries as well as on
model writes.
