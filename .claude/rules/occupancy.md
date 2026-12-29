---
paths:
  - "lib/occupancy/**"
  - "components/occupancy/**"
  - "app/*/occupancy/**"
---

**Ocupaciones** · `/occupancy` · `lib/occupancy/` · Dexie `liderboard-occupancy` v5, `centerYears` keyed
`[hotelId+centerId+year]`, partitioned by `hotelId`.

- **A record is one HOTEL-SUCURSAL-YEAR** and stores ONLY raw inputs — ADR, ocupación, RevPAR, PAX
  and every total are recomputed; an imported month shows VERBATIM until its first edit.
- `consolidate.ts` sums sucursales as raw inputs, so indicators stay ratios of sums (the one
  definition under which ADR × Ocupación = RevPAR survives the sum).
- **Coverage is SALES, not existence** (`monthHasData` in `derive.ts`): a real workbook already
  carries capacity for months still to come, and reading those as data dragged a hotel's occupancy
  from 56 % to 32 %.
- Gráficos has its own engine (`filters.ts` → `charts/selection.ts` → `analytics/series.ts` →
  `charts/option.ts`). **The YEAR is part of the period, not a series**: a series IS a sucursal, and
  `analytics/scope.ts` (`periodCells`) is the ONE answer to which days of which months a period
  covers. The heatmap is deliberately not an ECharts chart.
