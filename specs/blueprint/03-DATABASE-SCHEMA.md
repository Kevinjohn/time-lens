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
`InstallationCompanyService` owns company discovery and is the only production
creation path. The authenticated setup endpoint requires the sole verified,
admitted identity with matching live operator approval and owner invitation
evidence. Inside the package transaction, acquire the writer lock described
below, then re-read the company and membership tables and that evidence.
Require no company and no membership before inserting the company, owner
membership, profile, revision and common task types together. Recheck current
authority inside the transaction. A second setup after one company exists
returns `409 E_COMPANY_ALREADY_INITIALIZED`. Discovery or setup with multiple
companies returns `409 E_MULTIPLE_COMPANIES`. Refuse an inconsistent
installation with memberships but no company. Keep the package's writer-lock
singleton row and the partial operator-approval index.

Disable physical account and membership deletion in application routes. Enforce
durable membership identity with SQLite triggers rejecting DELETE and changes
to id, scope_id or user_id. Suspension and member scrubbing retain membership
and financial references. Company deletion is outside the product lifecycle.

### Product migrations

#### `001_create_companies_table.ts` (`companies`)

- `metadata(table)`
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
  fields and id with an update trigger. The service enforces the installation's
  single-company policy under the writer lock. The schema supports scoped
  references and multi-company isolation tests.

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

Serialize company mutations in one SQLite write transaction. Use the shared
package transaction and its writer-lock row as described in 01 and 09. Acquire
the write lock before reading mutable company state and recheck current authority,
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
updated_at on affected mutable rows, and remove only the scrubbed actor’s
receipts in this company under the rule in 12 §3. Revoke access
and credentials through the owning package flows. Keep immutable financial
snapshots intact.

For isolation tests, insert two companies and their children into the normally
migrated test database below the installation discovery boundary. Exercise real
foreign keys, triggers, scoped model reads and writes with those fixtures.
Run the normal application journey with one company. Never disable a production
constraint to make a test pass. Test an inconsistent membership count at the
service boundary if the foreign key prevents that state in the database.

## 3. Generated Lucid schemas and model boundaries

Enable Lucid schema generation in the database configuration with
`schemaGeneration: { enabled: true, rulesPaths: ['./database/schema_rules.js'] }`. Generate and commit
`database/schema.ts` from the migrated development database using
`node ace schema:generate`. Never edit the generated classes. Run generation
after each migration change and check the diff. For installed databases use
`app:upgrade` as in 06. It runs migrations without regenerating the schema.

Use `database/schema_rules.ts` to describe product column types. The following
shows the pattern for projects. Apply it to every product table, including
nullable timestamps, calendar dates and integer flags. Leave package tables'
rules compatible with their owning adapters.

```ts
import type { SchemaRules } from '@adonisjs/lucid/types/schema_generator'

const instant = { tsType: 'string', decorators: [{ name: '@column' }] }
const flag = { tsType: 'boolean', decorators: [{ name: '@column' }] }
const deletedAt = {
  tsType: "import('luxon').DateTime",
  decorators: [{ name: '@column' }],
}

export default {
  tables: {
    projects: {
      columns: {
        created_at: instant,
        updated_at: instant,
        deleted_at: deletedAt,
        is_private: flag,
        budget_includes_non_billable: flag,
        entry_history_locked: flag,
      },
    },
  },
} satisfies SchemaRules
```

Store `created_at`, `updated_at` and every product instant as canonical UTC
ISO text with millisecond precision. Use `isoDateColumn` for calendar dates,
`isoTimestampColumn` for text instants and `jsonColumn` with a weekday-array
predicate for working days. Check distinct, nonempty weekdays separately.
Validate the corresponding generated types and install the checked column
options on the model. The rules describe generated types and decorators, and
the model supplies runtime checks. Apply the boolean rule to company
`approval_required`, task type defaults, client privacy, project flags,
project-task flags, entry billability and batch `approval_required`. Use a
checked safe-integer mapping for monetary columns whose driver representation
can be bigint. Validate raw query results separately.

### Scoped models

Keep `app/services/models/scoped_model.ts` as the single `withCompanyScope` wrapper on member profiles, catalogues, assignments, weeks, entries, batches and lines. Preserve application-assigned UUIDs (`selfAssignPrimaryKey = true`), generated columns and caller transactions. At 0.2 select exactly one implementation against the [scope and deletion checks](../LENS-COE-PLAN.md#qualify-scope-and-deletion-together). Proceed locally if the package evidence is unavailable.

- Prefer the [CapacityLens wrapper](https://github.com/Kevinjohn/capacitylens/blob/6ee2980d98d4fbc591a3d4ae8826cc145ac2c34c/apps/backend/app/services/models/scoped_model.ts) on a release that passes the persisted instance-write regression without a patch. Require the unpatched CapacityLens consumer and real Soft Delete composition tests. Use `withScopeColumn({ column: 'company_id', allowUnscoped: false })`, `Model.forScope(companyId)` or `query().withScopes((scopes) => scopes.applyScope(companyId))`.
- Otherwise start from [the earlier local implementation](https://github.com/Kevinjohn/capacitylens/blob/1848256fff9e7885d0ca5f4e277fc465d8cdfe06/apps/backend/app/services/models/scoped_model.ts). Use `Model.query().withScopes((scopes) => scopes.forCompany(companyId))`. Strengthen its query tracking and find, fetch, save and delete checks. Deny unsupported shortcuts at the model or builder boundary, including unscoped `pojo()`, quiet writes and bulk mutations. A convention alone cannot enforce refusal. Keep the application free of the CapacityLens patch and remove local enforcement if the package takes over.

Use `InstallationCompanyService` for company discovery and creation. Set
`selfAssignPrimaryKey = true` for Company and query settings by authorised
company ID. Use explicit company-scoped queries for `company_revisions`
(keyed by `company_id`) and dismissals (composite keys). Keep package records
behind their owning APIs.

Require a nonblank authorised scope. Reject a changed stored company. Group disjunctions inside the company predicate and check both selected and untouched rows. Test clones, aliases, plain-object reads, counts, pagination, relations, preloads and bulk writes. Require scoped instance updates and deletes to bind the primary key and persisted company once each. Verify generated SQL and affected rows. Use a disposable test-only generated model with both mixins in 0.2. Repeat on the real catalogue models in 0.4 and entries in 0.5. Do not bring product migrations forward.

Use scoped lookups for mutations. Apply explicit predicates to raw SQL and every join, including membership `scope_id`. Retain the immutable company and parent references, composite keys and triggers in §1. Fail closed on any path where the selected guard cannot preserve the scope.

Unless a qualified [Checked Columns #162](https://github.com/Kevinjohn/oss-adonisjs-lucid-checked-columns/issues/162) replaces the conversion under 10, adapt [CapacityLens’s `booleanColumn`](https://github.com/Kevinjohn/capacitylens/blob/6ee2980d98d4fbc591a3d4ae8826cc145ac2c34c/apps/backend/app/services/models/scalar_column.ts)
in `app/services/models/scalar_column.ts`. For non-nullable flags, accept
only booleans on write and integer 0 or 1 on read. Reject malformed values,
including null, with the table and column name. Keep the database CHECK too.

### Archive lifecycle and version checks

Register the Soft Delete provider once. Compose the installed
`withSoftDeletes` mixin on Client, TaskType, Project and TimeEntry only.
The mixin uses a Luxon `deletedAt` and instance delete/restore. Supply the
UTC mapping on each model so the mixin's local DateTime becomes canonical
UTC text. The `app/models/project.ts` example assumes the illustrated mixin order passes the installed compatibility checks. Use only a verified order throughout.

```ts
import { compose } from '@adonisjs/core/helpers'
import { column } from '@adonisjs/lucid/orm'
import { isIsoTimestamp, isoDateColumn, isoTimestampColumn }
  from '@kevinjohn/adonisjs-lucid-checked-columns'
import { withSoftDeletes } from '@kevinjohn/adonisjs-lucid-soft-delete'
import { DateTime } from 'luxon'
import { ProjectSchema } from '#database/schema'
import { booleanColumn } from '#services/models/scalar_column'
import { withCompanyScope } from '#services/models/scoped_model'

export default class Project extends compose(ProjectSchema, withCompanyScope, withSoftDeletes) {
  @column(booleanColumn('projects', 'is_private')) declare isPrivate: boolean
  @column(booleanColumn('projects', 'budget_includes_non_billable'))
  declare budgetIncludesNonBillable: boolean
  @column(booleanColumn('projects', 'entry_history_locked')) declare entryHistoryLocked: boolean
  @column(isoDateColumn('projects', 'starts_on')) declare startsOn: string | null
  @column(isoDateColumn('projects', 'ends_on')) declare endsOn: string | null
  @column(isoTimestampColumn('projects', 'created_at')) declare createdAt: string
  @column(isoTimestampColumn('projects', 'updated_at')) declare updatedAt: string

  @column.dateTime({
    prepare: (value: DateTime | null) => {
      if (value === null) return null
      const iso = value.toUTC().toISO()
      if (!isIsoTimestamp(iso)) throw new Error('Invalid projects.deleted_at')
      return iso
    },
    consume: (value: unknown) => {
      if (value === null) return null
      if (!isIsoTimestamp(value)) throw new Error('Invalid projects.deleted_at')
      return DateTime.fromISO(value, { zone: 'utc' })
    },
  })
  declare deletedAt: DateTime | null
}
```

Apply the checked mappings to their corresponding product fields. Assign UUIDs,
`created_at` and `updated_at` on creation and advance `updated_at` on each successful change. Query-builder writes bypass
model hooks and column conversions, so the mutation service validates values,
sets `updated_at` and increments `version` explicitly.

For archive, fetch an ordinary scoped instance in the write transaction.
For restore, use a scoped `onlyTrashed()` lookup. Compare the expected version
under the writer lock and reserve the next version with a conditional update
on company, ID and expected version. Set `updated_at` in the same statement.
Require one affected row, then re-read the full model with the same scope,
visibility and transaction. Require loaded `id`, `companyId`, `version` and
`deletedAt`, including an explicit null for an active row. Refuse partial
instances before invoking `delete()` or `restore()`. When `deletedAt` is
missing, v0.9.7 can query by primary key alone before the delete hook runs.
Bind the instance with `useTransaction(trx)` before invoking the lifecycle.
A failed hook or write rolls back the version reservation
and all accompanying changes. Advance the version once and verify the resulting
state. Stop a running timer before deleting it. Exclude bulk deletion, bulk
restoration and force deletion from interactive routes.

Ordinary catalogue and time queries exclude archived rows. Historical reports,
billing and detail queries use `withTrashed()` on each required archived parent
or scoped SQL joins with explicit visibility predicates. An issued line joins
its own frozen references. Include deleted entries only for recovery, authorised
export and explicit integrity checks.

### Acceptance evidence

- From 0.2, generate schemas from real migrations and verify regeneration,
  strict column round trips, malformed persisted values, and checked boolean
  writes and reads. Use two companies and children in the normally migrated
  database to test unscoped refusal, scoped reads, cross-company references and
  write guards. Exercise the installation service separately for concurrent
  setup, an existing company, inconsistent membership count and multiple companies.
- Test the installed mixin when each model lands in 0.2, 0.4 and 0.5. Cover ordinary
  reads, relations, pagination and counts. Add timer and budget cases in 1.1 and 2.1. Check cross-company and stale
  restoration, hook failure rollback, canonical UTC storage and repeated
  archive/restore. Verify the conditional update advances the version once.
  Pass a projection missing `deletedAt` to each lifecycle path and verify
  refusal before any primary-key-only lookup, with no committed changes.
- At 3.2 and 3.4, exercise archived parents through reporting, billing, void,
  re-bill and role-projected export. Verify historical references remain
  resolvable and deleted time stays excluded from ordinary totals.
