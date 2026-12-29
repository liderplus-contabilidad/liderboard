---
paths:
  - "lib/cash-flow/**"
  - "components/cash-flow/**"
  - "app/*/cash-flow/**"
---

**Cuentas por Pagar** · `/cash-flow` (Resumen · Cartera · Cheques · Flujo · Cargas cash) · `lib/cash-flow/` ·
its own Dexie base `liderboard-cash-flow` v4 (v1–v2 retire a lost prototype, v4 adds `cashEntries`) partitioned by `clientId`; its own list of EMPRESAS (like
Rol de Pagos), each declaring CENTERS (HA · HC · HK, optional) and BANK ACCOUNTS (banco · número ·
sobregiro · centro) in «Configurar».

- **The FECHA DE CORTE is one control of the bar, read by the four dated tabs** (Cargas cash is a live list) (`asOf` in the provider,
  today by default, chip «Al dd/mm/aaaa» otherwise). Nothing ages, sums or captures at any other date.
- **ONE table for what is owed** (`payables`): a Contífico/Dingoo document and a manual obligation
  (SRI, IESS, arriendo, sueldos…) are the same row with a different `source`. `identity.ts` composes
  a document's id from what the file says, so a reload upserts and KEEPS the mark and the four
  working columns; `cut.ts` (`mergeCut`) settles what the same `source` stopped bringing and never
  deletes — a flow of two weeks ago still reads it.
- **The aging is a function** (`aging.ts`: `agingOf(dueOn, asOf)`), never a stored column: the
  buckets Contífico writes are true only on the day of the download, so they are discarded at the
  door and the grid, Resumen and the flow all ask this one definition.
- **The mark of payment lives in the DOCUMENT** (`priority` urgente · pendiente · sin marcar, `payOn`,
  `payFromAccountId`), never in a flow, and what a marked document contributes is `markedAmount` =
  `approved ?? balance` (`derive.ts`). «Marcar pagado» settles by hand. **`cash` is a LABEL beside
  the priority, never a value of it** (the `PROVEEDOR` sheets write «CASH» in one column and «OK» in
  another): a document is urgent AND cash at once, the flow reads nothing of it, and it only decides
  what «Cargas cash» lists. It survives a reload (`cut.ts`) and travels in the cartera Excel's
  «Cash» column, which `liderplus.ts` reads as OPTIONAL.
- **A check has a STEP and a VOIDED flag** (`made → signed → delivered → cashed`; `voided`
  orthogonal) and stores `cashedOn`: `checks.ts` (`outstandingChecks` at a date) is the one definition
  of «girados y no cobrados», counted whatever the step. A bank label the empresa's accounts do not
  match is «sin cuenta»: visible, assignable in bulk, in no sum.
- **A flow stores only its captures** (`flows`, unique per empresa and date: balances per account and
  the incomes, one bank column per label). `flow.ts` (`deriveFlow`) derives disponible, no cobrados, urgente,
  pendiente, saldo final, faltante and the LOANS between centers (a document of HC paid from an
  account of HA) — what `CARGAS CASH` used to be typed as. Resumen, the report and the Excel read this
  same `DerivedFlow`. The flow also stores its CELL NOTES (`notes`, Excel-style comments on each
  account's saldo and sobregiro, and on the five working cells of «Pagos marcados»): `cell-notes.ts` is the one place a cell's key is composed,
  `components/ui/cell-note.tsx` draws the corner and its portal panel, the Excel de flujo writes
  them as `cell.note`, the printed report ignores them, and «Copiar del …» never brings them.
- **Flujo is the WORKING sheet** (the book's `FJ dd-mm-aaaa`): «Pagos marcados» is edited in place
  —estado · cuenta · urgente/pendiente · fecha de pago · quitar— and every cell writes ONE field of
  the DOCUMENT (`priority` · `payFromAccountId` · `approved` · `payOn`) through `db.ts`; it is a
  second surface for the same mark Cuentas por pagar writes, never a copy. `approvedFromTyped` is
  the one reading of a typed amount (`< saldo` partial · `= saldo` whole, stored `null` · `> saldo`
  clamped). The flow is fed from there too: «Agregar de la cartera» (`flow-cartera-picker.tsx`,
  marks urgente; its `CarteraPicker` is also what a check's «Documentos que paga» opens) and
  «Agregar obligación» (`markAs`). Cuentas por pagar's bulk bar has «Pagar desde».
- **The matrix is the flow's other shape** (`matrix.ts`, COMISERSA's `FLUJO MATRIZ`): one row per
  account, one column per BENEFICIARIO with marked documents (by marked total desc), cell = Σ urgente
  - pendiente paid from that account. DERIVED, never stored, READ-ONLY (a cell can add several
    documents and a document has one account). «Ver como» lista · matriz in the «Flujo de bancos»
    header, drawn only with something marked; the report and the Excel de flujo print it ALWAYS.
- Uploads are by label with a registry (`upload/registry.ts`: `contifico` · `dingoo`, first match
  over EVERY sheet, plus the module's OWN `liderplus.ts`, which is how «Exportar · Cartera» comes back
  as it left — marks included, REPLACING the cartera instead of merging as a cut; the check register
  is `checks-log.ts`, a separate load). Both uploads PROPOSE what the file already knows: the
  register its banks (`bank-labels.ts` → `createAccountsForBanks`), the cartera its centers
  (`center-labels.ts` → `createCentersForLabels`), pre-checked, created before the rows are written. **«Cargas cash»** (`cash-entries.ts`) is the book's sheet of
  three matrices with ONE set of columns — a center each, a LOAN column per (de → a) pair some row
  of that section uses, «Sin centro» only when PROVEEDORES needs it: MOVIMIENTO INICIAL and VARIOS
  are hand-written rows (`cashEntries`, a monto per center + optional loan, edited in line, a live
  list the cut date does not touch) and PROVEEDORES is DERIVED from the open documents carrying the
  `cash` label, one row per supplier. The sheet LOADS too (`upload/cash-entries.ts`, blocks by
  TITLE, columns by label resolved at the door by `cashColumnRole`, each block REPLACING its
  section whole — the same shape the export writes, so it round-trips). The four Excels
  (`export/`) and the printed flow
  (`report.ts` → `ReportTable`) are the module's outputs, all through `cash-flow-export-actions.tsx`;
  Resumen has none. **A check prints two PDFs** from its panel (`check-print/`, the payslip's three
  layers: `words.ts` · `layout.ts` / `voucher.ts` + `voucher-layout.ts` → `PrintPage` → `render.ts`,
  the only `pdf-lib`): the CHECK on the account's form (`BankAccount.checkLayout`, mm, default
  measured from the firm's real checks, «Imprimir prueba» with guides) and the COMPROBANTE DE EGRESO
  (A4: the entry's STANDARD codes `STANDARD_LEDGER`, and `Check.payments` — a SNAPSHOT of each
  document paid, so a reprint never changes). The comprobante opens first in `VoucherFormModal`,
  the paper's shape with every text an input: what is missing is completed THERE and kept — the
  letterhead on the empresa (`CashFlowClient.letterhead`, lines as typed), the beneficiary's id and
  address on the check, which `knownPayeeDetails` brings to every later check to them (derived from
  the other checks and the cartera, never a directory of its own). `money` (`derive.ts`) is the module's amount,
  always with cents.
