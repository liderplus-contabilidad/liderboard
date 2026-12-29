# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

**This file is the MAP and the INVARIANTS.** The extensive _why_ — what was tried first, what was
rejected and the measurements behind each decision — lives in `docs/architecture.md`, which is not
loaded into context: read it when you need to know why something is the way it is. Most of that
reasoning also lives in the docstring of the file that applies it, which is where it binds.

## What this is

`liderboard` — the **LiderPlus** financial dashboard, a web app for an accounting
firm. UI copy is in **Spanish**; code (identifiers, route slugs) is in **English**.
Desktop only — no responsive/mobile layer.

## Commands

**pnpm** only (pinned via `packageManager`); scripts are in `package.json`. `pnpm build` is also the
type-check. CI gates on `lint`, `fmt:check`, `build` and `test`.

## Toolchain gotchas

- **Linting/formatting is oxc, not ESLint/Prettier.** `pnpm lint` runs `oxlint` (config
  `.oxlintrc.json`, only `correctness` errors); `pnpm fmt` runs `oxfmt`. eslint/prettier are not
  installed. oxlint enforces `next/no-assign-module-variable`: never name a local `module` (use `mod`).
- **Tailwind CSS v4, CSS-first.** No `tailwind.config.js`; the theme is `app/globals.css`'s
  `@theme { … }` block.
- **Vitest covers ONLY the pure layer** (`lib/**/*.test.ts`) — no jsdom, no component tests. Config
  in `vitest.config.ts`. TypeScript is `strict`; `@/*` maps to the repo root.
- **ECharts measures text on a canvas, where a CSS variable cannot resolve** — a font stack written
  as `var(--font-ibm-plex-sans)` is measured against a narrower fallback and every width-capped axis
  label truncates wrong. `components/ui/chart.tsx` reads the generated family off `:root` and
  substitutes it before `setOption`; keep any new text sizing on that path.
- **Every tooltip carries `confine: true`**, set once in each module's `TOOLTIP_CHROME` and never
  per tooltip: `ChartCard` is `overflow-hidden` (it needs to be), so an unconfined tooltip is CUT by
  the card on the last bars.

## Code conventions

- **Prefer reusable functions.** Anything general-purpose (formatters, constants, pure utils) goes in
  `lib/` and is imported via `@/*`. Amounts through `lib/format.ts` (`formatCurrency` = Ecuador USD),
  month labels via `lib/date.ts`. Only helpers tied to one module's domain stay in that module.
- **Reuse primitives + tokens first.** `components/ui/*` and the `@theme` tokens before ad-hoc markup
  or a hardcoded hex.
- **Prop-driven components** with a sensible empty state. **Small client boundary**: Server
  Components by default, `"use client"` only where local state/interactivity needs it.
- **Optimize for performance by default**: `React.memo` on list/row components with stable keys and
  `useCallback`, `useMemo` for expensive derivations, CSS (`content-visibility`) over JS. Heavier
  tooling (row virtualization) only when data volumes justify it.
- **Match the surrounding code** — naming, style, comment density (comments explain the _why_). UI
  copy in Spanish, identifiers/slugs in English.

## Architecture

Next.js **App Router**. `app/(dashboard)/layout.tsx` renders the persistent shell (sidebar + header +
`<main>`) and mounts each module's DATA PROVIDER — a provider lives there because the HEADER reads
from the same state the panel does (`ActiveClient` shows PyG's cliente and Ocupaciones' hotel). The
open TAB lives there too (`module-tab-state.tsx`): the header paints title · tabs · export · selector
in ONE row (export + selector are one right-hand group that WRAPS under the tabs when the row runs
short — a 1366 px laptop with the sidebar open — rather than leaving the screen), the page paints
toolbar · notice · panel, and `module-views.tsx` is the one registry both read. Layout persistence
is also why the sidebar's collapse state needs no store.

**Module registry is the single source of truth.** `lib/modules.ts` (`MODULES`, `DEFAULT_MODULE`,
`findModuleBySlug`, `findSubmoduleBySlug`) drives both the sidebar nav and the header title.
**To add a module:** one entry + `app/(dashboard)/<slug>/page.tsx`. Nesting is ONE
level (`children`), rendered indented and visible by default — the sidebar stores what is COLLAPSED,
so a new module with children is born visible. A module with no real page gets NO entry.

### The shape every module repeats

Learn it once and four modules read the same way:

- **Pure layer in `lib/<module>/`** — parse · derive · filters · charts · export · db. It is what
  Vitest covers and where any logic worth testing belongs; components are mount-only. If a component
  grows logic worth testing, that logic belongs in `lib/`.
- **`db.ts` is the ONLY door to the Dexie tables.** Not tidiness: with several entities sharing a
  table, an unbounded query mixes two companies in SILENCE and nothing downstream can tell.
- **Parsed ≠ stored.** The parser produces data that belongs to nobody (`ParsedDataset`,
  `OccupancyDataset`, `ParsedSalesMonth`); `db.ts` STAMPS the owner at the door, because which entity
  a file belongs to is decided by which one is OPEN, never by the file.
- **Identity is DERIVED, never stored** (`deriveWorkspaceIdentity`, `deriveHotelIdentity`,
  `sales/identity.ts`) — which makes «an empty entity has no identity» free, so a first upload can
  never clash. The user's LABEL is never compared against a file: «Manor Galápagos» is what the
  workbook calls `CULTURA MANOR`. A contradicting file opens a THREE-exit dialog (load it where it
  belongs · create that entity · replace only the ACTIVE one), never a silent replacement.
- **Coverage: `null` ≠ `0`.** A period never loaded reads `null` through the whole engine; a loaded
  period that sold nothing is a real zero. Axes, notes, totals and every «hide empty» control depend
  on that distinction being kept.
- **Filter marks** (`lib/*/filters.ts`): none marked = ALL, kept in UNIVERSE order (not click order),
  pruned on READ (`sanitizeFilters`), never in an effect; an orphan mark counts as none. The one
  declared exception is «Año» in Ventas, Costo de personal AND PyG, which resolves to the MOST
  RECENT year: a screen that speaks in columns per year cannot open on every year at once. There
  the trigger always names what is on screen (`yearMarkLabel`), «Todos los años» MARKS them all, and
  the year is not chipped. In PyG the resolution is `resolveVisibleYears` → `visibleYears`, never
  `sanitizeFilters`, whose same-object return is what keeps an edit from re-rendering Datos.
- **«Exactly one marked»** is the recurring figure (`resolveActiveCenterId`, and the copies of it every module grew):
  exactly one marked = that entity, editable; none or several = the aggregate, read-only. It is why
  no module needs a «Consolidado / Por X» tab.
- **Nothing derived is persisted** — consolidados, payroll totals, the journal entry, the ficha. A
  stored copy goes stale at the next adjustment and the screen would contradict the data.
- **A workbook is located BY LABEL, never by coordinate** (`microplus-grid.ts`, `dingoo-grid.ts`,
  `sales/upload/`, payroll's `findPeriod`/`findCompany`). The letterhead once pushed every preamble
  down; by-label reading is what survived it.
- **One definition per figure.** Two places computing the same number drift apart and nothing can say
  which is right: `rootSign`, `shareOf`, `computeLinePayroll`, `letterheadLines`, `monthHasData`,
  `sameToTheCentavo`, `costCenterHeading`, `payer.ts`, `periodRangeLabel`.
- **How wide a bar is and how a figure fits over it are ONE answer each**, not a number per card:
  `lib/charts/bar-fit.ts` (a ceiling derived from the axis' arithmetic) and `lib/charts/label-fit.ts`
  (each series writes its own ROW, and what gives way is the body and then the cents — never the
  figure itself).
- **A control read by ONE card lives in that card's header** (Ocupaciones' «Ver por», Análisis'
  «Base», «Ocultar ceros», «Ver como»); a control read by every card lives in the filter bar, where
  it leaves a chip. In the filter bar a control that means nothing for the open data RENDERS NOTHING
  rather than sitting disabled.
- **On paper there are no controls.** A printed toggle is a button nobody can press, so every report
  prints all shapes and ignores the screen's local switches.

### Modules

Each module's invariants live in `.claude/rules/<name>.md`, which loads when a file of that module is
read. Read it BEFORE planning or adding files there.

| Module                                    | Route                            | Code               | Rule             |
| ----------------------------------------- | -------------------------------- | ------------------ | ---------------- |
| PyG — Estado de resultados                | `/profit-loss`                   | `lib/profit-loss/` | `profit-loss.md` |
| Ocupaciones                               | `/occupancy`                     | `lib/occupancy/`   | `occupancy.md`   |
| Rol de Pagos · Sueldos por Áreas          | `/payroll` · `/payroll/salaries` | `lib/payroll/`     | `payroll.md`     |
| Ventas por servicio (submodule of PyG)    | `/profit-loss/sales`             | `lib/sales/`       | `sales.md`       |
| Reportería de ingresos (submodule of PyG) | `/profit-loss/revenue-report`    | `lib/revenue/`     | `revenue.md`     |
| Cuentas por Pagar                         | `/cash-flow`                     | `lib/cash-flow/`   | `cash-flow.md`   |

- Ventas is what was INVOICED, not what was booked: it enters NO PyG reading.
- PyG's consolidado entre clientes is derived and read-only: `assertRealClient` rejects every write.

### Shared UI

- **`components/ui/export-actions.tsx` is the app's ONE export control** — «Cargar Excel» ·
  «Exportar ▾» · ⓘ; a module writes a thin `*-export-actions.tsx` wrapper, never its own button
  markup and never a report button of its own. «Exportar» is ALWAYS a menu, with one option or
  five (a derived form flipped the control's look the day a module gained its second output), and
  draws nothing with none. An option's `run` returns a promise (an Excel: `busy`, errors and the
  reentrancy guard live in the primitive) or nothing (a PDF: the wrapper mounts the preview with
  its own state). Live gallery of the primitives at `/docs/components`.
- **`side-panel.tsx` vs `modal.tsx`**: the drawer is for a detail read ALONGSIDE what opened it (no
  scrim); the modal interrupts and dims the background, for something read ALONE. `ConfirmDialog`
  predates `modal.tsx` and should be folded into it when touched.
- **`report-layer.tsx`** is every printable report's frame: the portal, the `.report-layer` class
  `@media print` isolates (a CLASS, not an id — that is what allows a third report), Escape, the
  print title and the toolbar. `ReportSheet` is the A4 sheet; `ReportBand` is the paper letterhead
  (client logo left, title centered, center logo right — the same split the Excels use).
- **`report-table.tsx` is the printed table of a report section**, built from the SAME `ChartTable`
  the screen builds. It is NOT `TableTwin`: that one carries screen affordances and a fixed body
  size, and this one takes the type size `statementFit` dictates. `SalesReportTable` is a thin alias.
- **`chart.tsx` is the sole `echarts.init` caller** (partial imports, SVG renderer). `ChartCard`
  pairs an `option` with its table twin, capped to the chart's height, and offers `headerSlot` /
  `footerSlot`, plus `expandable` — «Ampliar», which opens the chart ALONE in a `Modal fill`.
  `expandable` is **off by default** (every module SCREEN asks for it; the reports and the cards
  inside a `Modal`/`SidePanel`, already read alone, do not) and renders nothing when
  the card is collapsed, has no series, or is showing its table twin.
- **The third dimension is a SEPARATE type.** `Chart3DOption` (`grid3D` required, `is3DOption`
  discriminates) never widens `ChartOption`, so «no chart declares two `yAxis`» keeps meaning what it
  means. `chart.tsx` chooses the renderer per INSTANCE —canvas for 3D, SVG for the rest— and loads
  `echarts-gl` through a memoised `import()` on the first 3D mount, never before. `flatOnly()` is the
  door for everything that is not a browser canvas: the printed reports and the Excels throw rather
  than print an empty rectangle.

## Design system

Tokens are defined **once** in `app/globals.css`'s `@theme` block and consumed as Tailwind utilities;
README's "Sistema visual" has the full table.

- **Token or primitive first, always.** Never hardcode a hex or an inline color; never invent a
  spacing/radius scale — reuse what the neighbours use.
- **Palette** (`--color-*`): `brand`/`brand-hover`/`brand-soft`, `canvas` vs `surface` vs
  `surface-header`/`surface-muted`/`surface-sunken`, `border`/`border-soft`/`border-faint`, the ink
  ramp `ink`→`ink-soft`→`muted`→`faint`→`faintest`, and `warning` for cuadre notices.
- **A Datos row's colour says which BLOCK of the statement it is, not how deep.**
  `--color-section-{income,cost,other}` are the accountant's own fills sampled from his workbook, and
  reach level 2 only. `lib/profit-loss/datos-sections.ts` is the one rule of which tone applies, and
  classifies with `rootSign`/`isNonOperationalCode` rather than repeating them.
- **`positive`/`negative` are the SIGN of a value, never a series colour**, and never travel alone:
  always with a `▲`/`▼` glyph and the signed value. `zero` is only the `–` of an empty cell.
- **Type:** IBM Plex Sans; IBM Plex Mono for figures, account codes and editable values. **Every
  number carries `tabular-nums`.** Sizing is fixed px. Micro-labels are
  `uppercase tracking-[0.5px] font-semibold text-faint`.
- **Shape:** radii `13px` card/table/panel · `9px` control/button · `rounded-full` chip/badge. Control
  heights are the three `Button` sizes (`toolbar` 34px · `md` 38px · `sm` h-8), so a bar control is
  `size="toolbar"`, never hand-written markup. Shadows are `rgba(15,23,42,…)`, never pure black.
  Icons from `lucide-react`.

**Charts consume `lib/charts/palette.ts` only** — no option builder writes a hex. **No chart declares
two `yAxis`**, and **the palette never cycles** (a slot past the set falls back to `CHART_NEUTRAL`).
Which set does which job, and the dark STAGE, live in `.claude/rules/charts.md`: read it before
choosing a chart colour.

## Design source

The UI was translated from a Claude Design file, "Dashboard LiderPlus.dc.html"
(claude.ai/design project `1fed77ae-29ff-439e-a0d1-f01e3b3abe5e`).

**Specs live in OpenSpec.** Every non-trivial change is specified in `openspec/` before code:
`openspec/changes/<name>/` holds the in-flight proposal/design/specs/tasks, and
`openspec/specs/<capability>/` holds the current spec a change archives into. Use the OpenSpec skills
(`/opsx:propose`, `/opsx:apply`, `/opsx:archive`) and `openspec validate <name>`. `docs/` is not for
specs: it holds the archived _why_ (`architecture.md`) and the source material the modules were built
against (`docs/payroll/`).
