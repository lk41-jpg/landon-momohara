# FX Hedging

Hedging a foreign-currency transaction exposure: sizing the risk, then comparing a forward, a money-market hedge and an option hedge across a range of settlement spots, in a workbook built from a written specification and repopulated with live market data.

| File | What it is |
|---|---|
| `spec.md` | Technical specification: named-range contract, tab architecture, calculation flow, sensitivity plan, validation rules |
| `model.xlsx` | The workbook built from `spec.md` (Stage 3), repopulated with live data as of 2026-12-11 (Stage 4) |
| `fx-hedging-named-ranges.xlsx` | Stage 2 working sheet used to check placeholder values |
| `2026-11-13-haul-trucks-build-audit-analysis.md` | Stage 3 build audit |

AI use for this capability is logged in the repo-level [prompt-log.md](../../prompt-log.md).

## Engagements

| Date | Engagement | Exposure | Artifacts |
|---|---|---|---|
| 2026-11-06 | Scenario 35, `haul-trucks`: U.S. haul-truck manufacturer, Portuguese copper miner | EUR 18,000,000 receivable, 365 days | [Brief](../../docs/briefs/2026-10-30-haul-trucks-hedge-brief.md) · [Spec](spec.md) · [Model](model.xlsx) · [Market data](../../data/2026-12-11-haul-trucks-market-data-memo.md) · [Validation](../../analysis/2026-12-11-haul-trucks-validation-analysis.md) · [Decision](../../docs/decisions/2026-12-11-haul-trucks-hedge-decision-memo.md) |
