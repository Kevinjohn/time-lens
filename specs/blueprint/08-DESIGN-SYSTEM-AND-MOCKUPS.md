# 08 — Visual Design System, Theme Tokens, Swatches & Paraglide Copy

TimeLens inherits **CapacityLens's exact visual DNA** — dark navy sidebar chrome, cool slate toolbars, crisp white surfaces on soft grey canvas, 13px desktop typography, light & dark themes (`[data-theme="dark"]`), and the exact 52-swatch `PRESET_COLORS` palette — while adopting a distinct **TimeLens Terracotta (`#c2410c` / `#9a3412`)** brand accent so agencies running CapacityLens (Blue) and TimeLens side-by-side in adjacent browser tabs distinguish them instantly.

---

## 1. Verbatim `apps/frontend/src/index.css` Token Blueprint

```css
@import 'tailwindcss';

/* Key dark utilities off CapacityLens/TimeLens `[data-theme="dark"]` on <html>. */
@custom-variant dark (&:is([data-theme="dark"] *));

@theme {
  --color-canvas: var(--c-base);
  --color-surface: var(--c-surface);
  --color-elevated: var(--c-elevated);
  --color-line: var(--c-line);
  --color-line-soft: var(--c-line-soft);
  --color-line-faint: var(--c-line-faint);
  --color-switch-track: var(--c-switch-track);
  --color-switch-thumb: var(--c-switch-thumb);
  --color-weekend: var(--c-weekend);
  --color-chrome-toolbar: var(--chrome-toolbar);
  --color-chrome-toolbar-border: var(--chrome-toolbar-border);
  --color-chrome-filterbar: var(--chrome-filterbar);
  --color-chrome-filterbar-border: var(--chrome-filterbar-border);
  --color-ink: var(--c-ink);
  --color-faint: var(--c-faint);
  --color-brand: var(--c-brand);
  --color-brand-strong: var(--c-brand-strong);
  --color-brand-soft: var(--c-brand-soft);
  --color-brand-soft-ink: var(--c-brand-soft-ink);
  --color-danger: var(--c-danger);
  --color-danger-soft: var(--c-danger-soft);
  --color-danger-soft-hover: var(--c-danger-soft-hover);
  --color-danger-soft-ink: var(--c-danger-soft-ink);
  --color-warn: var(--c-warn);
  --color-warn-soft: var(--c-warn-soft);
  --color-warn-soft-ink: var(--c-warn-soft-ink);
  --color-ok: var(--c-ok);
  --color-ok-strong: var(--c-ok-strong);
  --color-ok-strong-hover: var(--c-ok-strong-hover);
  --color-ok-strong-ink: var(--c-ok-strong-ink);
  --color-ok-soft: var(--c-ok-soft);
  --color-ok-soft-ink: var(--c-ok-soft-ink);

  /* Desktop density: 13px body/controls with 20px leading; 11px micro labels. */
  --text-2xs: 0.6875rem;
  --text-2xs--line-height: 1rem;
  --text-sm: 0.8125rem;
  --text-sm--line-height: 1.25rem;

  --radius-md: 0.5rem;
  --radius-lg: 0.75rem;
  --shadow-pop: 0 10px 30px -10px rgb(0 0 0 / 0.3);

  /* Named layer tiers (exact parity with CapacityLens) */
  --z-index-sticky: 40;
  --z-index-dialog: 55;
  --z-index-popover: 60;
  --z-index-tooltip: 65;
  --z-index-skip-link: 70;
  --z-index-toast: 75;
}

:root {
  --c-base: #f4f5f8;
  --c-surface: #ffffff;
  --c-elevated: #ffffff;
  --c-line: #e6e8ee;
  --c-line-soft: #eef0f5;
  --c-line-faint: #ebedf2;
  --c-control-border: #737d8c;
  --c-switch-track: #858d9b;
  --c-switch-thumb: var(--c-base);
  --c-weekend: color-mix(in oklab, var(--c-ink) 8%, var(--c-surface));
  --c-ink: #1c2230;
  --c-muted: #5b6472;
  --c-faint: #636c7c;

  /* Verify each foreground and background pairing for the intended text size. */
  --c-brand: #c2410c;
  --c-brand-strong: #9a3412;
  --c-brand-soft: color-mix(in oklab, var(--c-brand) 12%, white);
  --c-brand-soft-ink: #9a3412;

  --c-focus-ink: #1c2230;
  --c-focus-halo: #ffffff;

  --c-danger: #e11d48;
  --c-danger-soft: color-mix(in oklab, var(--c-danger) 13%, white);
  --c-danger-soft-hover: #f8d5de;
  --c-danger-soft-ink: #be123c;

  --c-warn: #d97706;
  --c-warn-soft: color-mix(in oklab, var(--c-warn) 14%, white);
  --c-warn-soft-ink: #92400e;

  --c-ok: #047857;
  --c-ok-strong: #047857;
  --c-ok-strong-hover: #065f46;
  --c-ok-strong-ink: #ffffff;
  --c-ok-soft: color-mix(in oklab, var(--c-ok) 13%, white);
  --c-ok-soft-ink: #065f46;

  /* Chrome depth: dark navy sidebar -> slate toolbar -> filterbar -> white surface */
  --chrome-sidebar: #192434;
  --chrome-sidebar-border: #354356;
  --chrome-sidebar-ink: #f1f5fb;
  --chrome-sidebar-muted-ink: #b9c6d6;
  --chrome-toolbar: #e4e9f1;
  --chrome-toolbar-border: #c3cddb;
  --chrome-filterbar: #f0f3f8;
  --chrome-filterbar-border: #d5dde8;
  --chrome-control: #ffffff;
  --chrome-control-border: #bec9d8;
  --chrome-control-hover: #f6f8fc;

  color-scheme: light;

  /* ShadCN / Base UI semantic bridge */
  --background: var(--c-base);
  --foreground: var(--c-ink);
  --card: var(--c-surface);
  --card-foreground: var(--c-ink);
  --popover: var(--c-elevated);
  --popover-foreground: var(--c-ink);
  --primary: var(--c-brand-strong);
  --primary-foreground: #ffffff;
  --secondary: var(--c-base);
  --secondary-foreground: var(--c-ink);
  --muted: var(--c-base);
  --muted-foreground: var(--c-muted);
  --accent: var(--c-base);
  --accent-foreground: var(--c-ink);
  --destructive: var(--c-danger);
  --destructive-foreground: #ffffff;
  --border: var(--c-line);
  --input: var(--c-control-border);
  --ring: var(--c-brand);
  --radius: 0.625rem;
  --sidebar: var(--chrome-sidebar);
  --sidebar-foreground: var(--chrome-sidebar-ink);
  --sidebar-primary: var(--c-brand-soft);
  --sidebar-primary-foreground: var(--c-brand-soft-ink);
  --sidebar-accent: color-mix(in oklab, var(--chrome-sidebar) 88%, white);
  --sidebar-accent-foreground: var(--c-focus-halo);
  --sidebar-border: var(--chrome-sidebar-border);
  --sidebar-ring: var(--c-brand);
}

:root[data-theme='dark'] {
  --c-base: #0e1016;
  --c-surface: #161922;
  --c-elevated: #1d212c;
  --c-line: #2a2f3c;
  --c-line-soft: var(--c-line);
  --c-line-faint: #20242f;
  --c-control-border: #778196;
  --c-switch-track: #778196;
  --c-switch-thumb: var(--c-ink);
  --c-weekend: color-mix(in oklab, var(--c-ink) 7%, var(--c-surface));
  --c-ink: #e7eaf0;
  --c-muted: #a3acbd;
  --c-faint: #8b93a3;
  --c-brand: #fb923c;
  --c-brand-strong: #c2410c;
  --c-brand-soft: color-mix(in oklab, var(--c-brand) 22%, #0e1016);
  --c-brand-soft-ink: #fed7aa;
  --c-danger: #fb7185;
  --destructive-foreground: #1c2230;
  --c-danger-soft: color-mix(in oklab, var(--c-danger) 22%, #0e1016);
  --c-danger-soft-hover: #49252e;
  --c-danger-soft-ink: #fda4af;
  --c-warn: #fbbf24;
  --c-warn-soft: color-mix(in oklab, var(--c-warn) 22%, #0e1016);
  --c-warn-soft-ink: #fde68a;
  --c-ok: #34d399;
  --c-ok-strong: #047857;
  --c-ok-strong-hover: #065f46;
  --c-ok-strong-ink: #ffffff;
  --c-ok-soft: color-mix(in oklab, var(--c-ok) 22%, #0e1016);
  --c-ok-soft-ink: #6ee7b7;
  --chrome-sidebar: #0b1019;
  --chrome-sidebar-border: #293444;
  --chrome-sidebar-ink: #f5f5f5;
  --chrome-sidebar-muted-ink: #bbbbbb;
  --chrome-toolbar: #171d28;
  --chrome-toolbar-border: #303030;
  --chrome-filterbar: #212631;
  --chrome-filterbar-border: #3a3a3a;
  --chrome-control: #141414;
  --chrome-control-border: #3f3f3f;
  --chrome-control-hover: #1f1f1f;
  --shadow-pop: 0 16px 40px -12px rgb(0 0 0 / 0.6);
  color-scheme: dark;
}
```

---

## 2. Swatch Palette (`packages/shared/src/lib/color.ts`)

Use this pinned palette from CapacityLens `packages/shared/src/lib/color.ts`
at commit `6ee2980d98d4fbc591a3d4ae8826cc145ac2c34c`. TimeLens uses
`FALLBACK_PRESET_COLOR = '#e65621'` for new companies and projects.
Persisted colours must pass `isPresetColor`. The neutral colour is a display
fallback only and is not a selectable swatch.

```ts
export const NEUTRAL_COLOR = '#9ca3af'
export const PRESET_COLORS = Object.freeze([
  '#f5bcbc',
  '#f7caba',
  '#f9d9b8',
  '#f9e6b8',
  '#f9f1b8',
  '#d9f2c0',
  '#c2f0d1',
  '#c0edf2',
  '#bed4f4',
  '#ccc0f2',
  '#e0c2f0',
  '#f4bedd',
  '#d8b397',
  '#eb7272',
  '#ef906e',
  '#f3ae6a',
  '#f3ca6a',
  '#f3e16a',
  '#aee37a',
  '#7edf9e',
  '#7adae3',
  '#76a5e7',
  '#947ae3',
  '#be7edf',
  '#e776b8',
  '#c38c61',
  '#e02727',
  '#e65621',
  '#ed841b',
  '#edae1b',
  '#edd11b',
  '#84d434',
  '#3ace6b',
  '#34c7d4',
  '#2d75da',
  '#5c34d4',
  '#9c3ace',
  '#da2d92',
  '#9e663c',
  '#9c1616',
  '#a13812',
  '#a5590d',
  '#a5780d',
  '#a5910d',
  '#59931f',
  '#248f47',
  '#1f8a93',
  '#1b4f98',
  '#3c1f93',
  '#6b248f',
  '#981b64',
  '#684327',
] as const)
const PRESET_COLOR_SET = new Set<string>(PRESET_COLORS)
export const FALLBACK_PRESET_COLOR = '#e65621'

export function isPresetColor(value: unknown): value is string {
  return typeof value === 'string' && PRESET_COLOR_SET.has(value.trim().toLowerCase())
}
```



---

## 3. Component Density, Typography & Visual Rules

- **Numbers:** Every duration (`1:30`, `00:47:12`), currency figure (`£21,500.00`), percentage (`86%`), and count MUST use `font-variant-numeric: tabular-nums` (`tabular-nums` in Tailwind).
- **Layout grid:**
  - Use a `12rem` sidebar with a `3.5rem` collapsed icon rail and a navigation sheet through `767px`. Follow 05 for the initial desktop state.
  - Top toolbar: `48px` height (`bg-chrome-toolbar border-b border-chrome-toolbar-border`).
  - Filter / view bar: `44px` height (`bg-chrome-filterbar border-b border-chrome-filterbar-border`).
  - Page container: `max-w-[1200px] mx-auto px-6 py-5` (full-width for Week Grid up to `1360px`).
  - Table row height: `44px` compact desktop rhythm; form inputs: `34px` (`h-[34px] text-sm`).
- **Status badge semantics (never improvise colours):**
  - `Draft` → neutral (`bg-canvas text-muted-foreground border-line`)
  - `Submitted` → brand soft (`bg-brand-soft text-brand-soft-ink`)
  - `Returned` → warn soft (`bg-warn-soft text-warn-soft-ink`)
  - `Approved` / `Running Timer` / `Budget OK (<80%)` → ok soft (`bg-ok-soft text-ok-soft-ink`)
  - `Budget Approaching (80–100%)` / `Timer 12h+` → warn soft (`bg-warn-soft text-warn-soft-ink`)
  - `Budget Over (>100%)` / `Anomaly` / `Voided` → danger soft (`bg-danger-soft text-danger-soft-ink`)

---

## 4. Reference Mockup Files

The visual reference mockup covers five core views.
- `specs/blueprint/mockups/timelens-ui-prototype.html` (interactive 5-tab visual blueprint: **Track Day View**, **Track Week Grid + `•2` Multi-Entry Popover**, **Projects Budget Burn**, **Approvals**, **Reports · Unbilled & Billing**).

Use the mockup as a visual guide to hierarchy, density, badge semantics and chrome depth. The route and behaviour contracts in Doc 05 take precedence. The reference tabs switch illustrative roles and dates. The mockup demonstrates screen switching and the multi-entry popover, with other controls shown as examples. The billing view belongs to Reports and is restricted to admins and owners. Approvals is available to managers and above.

---

## 5. Paraglide i18n Key Conventions & Exact Empty-State Copy (`packages/i18n/messages/en.json`)

Select empty-state copy by current permissions and viewing mode. Offer creation instructions only when the corresponding action is available. When approvals are disabled, describe eligibility without requiring approval. Show the read-only Track copy during masquerade or when viewing another member.

Use `<domain>_<element>` snake_case keys in this catalogue for all UI strings, including loading and no-script copy. Import typed messages through the frontend i18n module or `@timelens/i18n/messages` for initial HTML on the server. Keep user-facing copy out of `.tsx` literals and follow `specs/terminology.md`.

| Key | Exact British English Copy |
| --- | --- |
| `track_empty_day` | `No time entries for this day. Start a timer or enter a duration above.` |
| `track_empty_week` | `No rows in this week yet. Add a row or copy last week's rows.` |
| `track_submit_week` | `Submit week for approval` |
| `track_withdraw_week` | `Withdraw submission` |
| `track_copy_last_week` | `Copy last week's rows` |
| `track_multi_entry_hint` | `Multiple entries on this day — open to edit individually without merging notes.` |
| `track_undo_deleted` | `Time entry deleted.` *(Action button: `Undo`)* |
| `approvals_empty_pending` | `All caught up — no timesheets are waiting for approval.` |
| `approvals_return_title` | `Return timesheet for changes` |
| `approvals_unlock_title` | `Unlock approved timesheet` |
| `projects_empty_filtered` | `No projects match these filters.` |
| `projects_empty_member` | `No projects are available to you yet.` |
| `projects_empty_manager` | `No active projects yet. Create a client and project to start tracking time.` |
| `track_empty_day_readonly` | `No time entries for this day.` |
| `track_empty_week_readonly` | `No rows in this week yet.` |
| `billing_empty_unbilled` | `No eligible unbilled entries match these filters.` |
| `billing_create_batch` | `Create billing batch` |
| `billing_void_batch` | `Void billing batch` |
| `masquerade_banner` | `Viewing as {name} ({role}) — read-only` |
| `error_network_retry` | `Could not save changes. Check your connection and retry.` |

## 6. Contrast and interaction verification

Use the control border token for input boundaries on light and dark surfaces.
The dark destructive button uses dark foreground ink on the light danger
background. Verify text contrast of at least 4.5:1 for normal text and 3:1
for essential control boundaries and focus indicators against adjacent colours.
Do not rely on colour alone for status, errors or selection.

Set `data-theme` on the root to the resolved light or dark theme. Use Light by default. Follow changes to the device colour preference only when System is selected. Check the actual rendered controls in both themes. Verify keyboard focus,
labelled errors, dialog focus return and the week grid at narrow widths.
Use the accessibility checks in Doc 06 alongside keyboard and screen-reader
journeys. Keep the table horizontally scrollable with an accessible label.
