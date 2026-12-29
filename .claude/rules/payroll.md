---
paths:
  - "lib/payroll/**"
  - "components/payroll/**"
  - "app/*/payroll/**"
---

**Rol de Pagos** · `/payroll` · `lib/payroll/` · Dexie `liderboard-payroll` · a period is cliente + año + mes.

- **The ENGINE is the only source of every figure on screen.** The Excel only uploads: what is stored
  is the employee's ficha plus the month's `PayrollMonthlyCapture`; the rol's twenty columns —
  including the four period totals — are derived on each render. `engine/golden.test.ts` reproduces
  the six employees of March 2026 from the real book with EXACT equality.
- `computeLinePayroll` (`employee-input.ts`) is the ONE composition of ficha + capture → engine.
  A period has NO state; a row's LABEL lives in the month's capture (`row-labels.ts`); bonuses are
  rows of the same class inside `capture.extras`.
- **The journal entry** (`journal.ts`) is one consolidated entry, 25 accounts (the 25th, «Seguro
  Privado», is this app's own — without it the entry does not balance). `sourceColumns` is not
  documentation: `journal-amounts.ts` WALKS it to sum the payroll, so a column without a destination
  does not compile. Account names go verbatim, with the accountant's typos.
- **Payslip PDF** (`payslip/`, `pdf-lib`) and **rol export** (`export/`) are both three layers where
  the drawing one decides nothing: document/grid (pure) → layout (pure) → render. The COLUMN LETTER
  is the export's contract, so what the app does not store keeps its header and comes out empty.
- **Sueldos por Áreas** (`/payroll/salaries`, submodule) reads Rol de Pagos' periods for the active
  client: `salaries/` (identity · filters · grid · chart · report). It is a submodule and not a
  module because it has no data of its own and needs that client selector.
