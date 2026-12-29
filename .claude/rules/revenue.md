---
paths:
  - "lib/revenue/**"
  - "components/profit-loss/revenue/**"
  - "app/*/profit-loss/revenue-report/**"
---

**Reportería de ingresos** · `/profit-loss/revenue-report` (submodule of PyG) · `lib/revenue/` · its
own Dexie base `liderboard-revenue` v1, partitioned by PyG's `clientId`.

- **The revenue IS the raíz 4 of the estado de resultados**, derived on every render. What is stored
  is only what no chart of accounts holds — `cardRevenue`, `cardFees`, `adSpend` — plus
  `manualRevenue`, the FALLBACK for the years that predate the workspace.
  `resolveMonthlyRevenue` (`derive.ts`) is the ONE place the two meet, and it reads the stored value
  only where PyG has nothing, never over it.
- **Four corrections over the workbook it replaces, and all four are the same defect** — a quotient
  whose two terms cover different spans: the average divides by the LOADED months and not by twelve
  (`derive.ts`); a percentage is computed only over the months where BOTH terms exist (`ratio.ts`);
  a growth is measured over the span the two years SHARE (`growth.ts`); and «Mes» narrows every
  marked year at once, so seven months can never be measured against twelve (`filters.ts`).
- `ratio.ts` and `growth.ts` are THE definitions of a share and of a variation — the cards, the table
  twins, the capture drawer and the report all ask them. A builder that divided would be the second
  definition.
- **The comparativo stands on the stage** (`CHART_TRAJECTORY_GROUND`), with one year or several: the
  house rule below, and the skyline —the same reading's other shape— already stands on
  `CHART_STAGE`. The years wear `stageColor`'s slot, as in the 3D box, so the growth card (on
  white) keeps the light slot. A year is ALWAYS a line — one year or several — and only a lone
  year writes its figure over each point (`directLabel`); comparing, none does.
- **The bar is Año · Mes and nothing else.** The reading is one account and it is of the COMPANY, so
  every center is summed and no «Centro de costo» is offered. `years` follows the house rule (no mark
  = ALL), which is the declared exception of Ventas, Costo de personal and PyG inverted on purpose:
  there several years are summed or laid side by side, here each year is a series and the
  comparison IS the reading.
- **`availability.ts` is the one place that says who can CAPTURE** (MicroPlus, never the
  consolidado), and it is not a lock on the reading: comparativo and crecimiento read the raíz 4,
  which every chart of accounts declares. Where it returns `false` the three «vs» cards and
  «Registrar datos» are NOT DRAWN — never disabled.
- `cards/` is one file per reading (`comparison` · `annual` · `growth` · `ratio` · `skyline`), with
  `chrome.ts` for what they share and `index.ts` as the only door. `paste.ts` is what a block copied
  out of Excel means; `year-input.ts` is what counts as a typed year. **The bar has NO Excel** —
  what leaves the module is the printed report. The module's one Excel is the CAPTURE's own,
  `capture-workbook.ts`, mounted inside the drawer: one flat sheet `Año · Mes · …` for every year of
  the drawer, located by label, and loading it back REPLACES each year it names whole
  (`replaceExternalYears`, one transaction) — never a «Ventas» the estado de resultados answers.
  The builder's input is the parser's output, so the round-trip test is a structural equality.
