---
paths:
  - "lib/profit-loss/**"
  - "components/profit-loss/**"
  - "app/*/profit-loss/**"
---

**PyG — Estado de resultados** · `/profit-loss` (Datos · Gráficos · Análisis) · `lib/profit-loss/` ·
Dexie `liderboard-pyg` v7 partitioned by `clientId` (`clients`, `datasets`, `edits`, `meta`, `active`).

- Identity is `(sistema, empresa, modo)` — the YEAR deliberately is not: another year is more of the
  same workspace and merges in without asking.
- **A dataset is a center-YEAR.** `WorkspaceMeta.loadedMonthsByYear` is the declared coverage, keyed
  by year. Cost centers load one file = one month = every center; estado único declares its own
  period inside the file.
- **Uploads are a strategy registry** (`upload/registry.ts`, first-match-wins): `monthly-centers`,
  `monthly-single`, `microplus`, `dingoo`, `app-workbook`. Each owns its sheet shape, account-code
  convention and SIGN rule (MicroPlus negates root 5, Dingoo negates root 4) — adding a system is one
  entry, no core change. `writesOwnFormat` gates the «un mes en crudo» download.
- **Consolidado ENTRE CLIENTES** (`consolidate.ts`, sentinel `CONSOLIDATED_CLIENT_ID`):
  derived and never stored, read-only; `assertRealClient` rejects every write against the sentinel;
  `consolidatedContributions()` is the ONE read without `clientId`. Cross-client center ids compose
  as `<clientId>::<centerId>` and ARE view ids, so no new `PygFilters` field exists for them.
- **The filter bar is the module's only selection surface** (`pyg-toolbar.tsx`, three tramos: what it
  narrows · time · «Predeterminados»), reflected by chips and read identically by the three tabs.
  `PygFilters` is flat (`codes`/`centerIds`/`years`/`periods`/`preset`) and the comparison axis is
  never declared — marking several accounts and/or centers IS the comparison.
- **Datos speaks in COLUMNS, not months** (`DatosGrid.columns` carry their own `year`; a year's Total
  is a column like any other), which is why it opens on the most recent year and not on all of them.
  Hiding empty rows and empty columns is judged against the SAME table (`filter.ts`,
  `datos-columns.ts`): a row survives on a cell that also saves its column. Gráficos and Análisis
  read ONE year (`chartYear`, the most recent visible); with several on screen they say so in the
  module's notice slot (`pyg-chart-year-notice.tsx`).
- **Charts**: `analytics/` is the pure engine; `charts/sources.ts` → `selection.ts` (`PygFilters` →
  `SeriesQuery`) → `option.ts` → `presets.ts`. Queries cap at `CHART_MAX_SERIES` (8) and the engine
  reports what it truncated. `preset-views.ts` is the catalogue behind «Predeterminados» (Ventas,
  Costos y gastos): adding one is an entry there plus a branch in `cards.ts`.
- **Segmentar gastos** (`segment.ts`) copies subtree **5.2** as root **6**, one-way; `twinWriteFor`
  anchors the twin to what the FILE brought (`original − valor`), so the pair always sums the loaded
  amount. `rootSign` is the one sign definition (4 adds, 5 and 6 subtract).
- **The printable report** (`pyg-report-preview.tsx`) prints one statement table per VIEW and per
  YEAR — the paper equivalent of «Excel completo» — walking the provider's same `views`.
  `lib/report/page-fit.ts` is the only rule of what fits (vertical → landscape, 10.5 → 8.5 px).
- Account **ficha**: `charts/account-detail.ts`, one analytics query per account, mounted on
  `SidePanel`.
