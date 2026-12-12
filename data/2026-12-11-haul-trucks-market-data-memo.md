---
type: market-data-memo
scenario: haul-trucks
engagement: fx-hedging
capability: fx-hedging
as_of: 2026-12-11
retrieved: 2026-12-11 22:20 HST (2026-12-12 08:20 UTC)
workbook: capabilities/fx-hedging/model.xlsx
spec: capabilities/fx-hedging/spec.md (v0.4)
llm_used: "Claude Opus 5.5 (Anthropic): retrieved and tabulated the data; see prompt-log.md"
---

# Market-Data Memo: Haul-Truck EUR Receivable (Scenario 35)

**Author:** Landon Momohara · **Population date:** Friday 2026-12-11 · **Version:** 1.0

Every live input to the hedge model, with its value, source, timestamp and any proxy or computation, so that an auditor can re-pull each number. Values entered in the workbook are exactly as shown in the "Entered" column.

## 1. Inputs

| Name | Entered | Unit | Source | Observation timestamp | Proxy / computation |
|---|--:|---|---|---|---|
| `FC_AMT` | 18,000,000 | EUR | Scenario 35 | n/a | Fixed by scenario |
| `T_DAYS` | 365 | Days | Scenario 35 | n/a | Fixed by scenario |
| `S0_in` | 1.0820 | USD per EUR | ECB euro foreign exchange reference rate, USD (series `EXR.D.USD.EUR.SP00.A`), ECB Data Portal | 2026-12-11, fixed 14:15 CET, published about 16:00 CET (portal shows "last updated 11 Dec 2026 15:56 CET") | None. This is an official daily fixing, not a 5 p.m. New York close (see §3) |
| `R_USD` | 0.0447 | Annual, ACT/360 | Federal Reserve H.15 Selected Interest Rates, Treasury bills (secondary market), 1-year, discount basis (FRED `DTB1YR`) | 2026-12-10 (H.15 release dated 2026-12-11) | **Prior-day proxy.** H.15 posts each day's rate the next business day, so the 2026-12-11 value is not out until Monday 2026-12-14. Used as published on a discount basis, per spec §4 |
| `R_FC` | 0.03281 | Annual, ACT/360 | 12-month Euribor (administrator: EMMI), via euribor-rates.eu | 2026-12-10 fixing | **Prior-day proxy.** EMMI requires free sources to delay publication by 24 hours, so 10 Dec was the latest public fixing at retrieval |
| `F0_in` | 1.1807 | USD per EUR | Bank forward quote, Scenario 35 | As quoted in the scenario | **Kept, not replaced**, per the Stage 4 rules. Requote requested from the instructor (§4) |
| `K_PUT` | 1.0820 | USD per EUR | Set at the money | 2026-12-11 | Typed equal to `S0_in` (spec §2) |
| `K_CALL` | 1.0820 | USD per EUR | Set at the money | 2026-12-11 | Typed equal to `S0_in` (spec §2) |
| `PREM_PUT` | 0.0245 | USD per EUR | Scenario 35 | n/a | **Assumption:** kept at the scenario value, not repriced to the new spot or volatility |
| `PREM_CALL` | 0.0448 | USD per EUR | Scenario 35 | n/a | **Assumption:** kept at the scenario value, not repriced |

**Rate choices (one-line rationale each).**
`R_USD`: the 1-year T-bill matches the 365-day tenor and is the Fed's own published risk-free benchmark, as committed in spec §2.
`R_FC`: 12-month Euribor matches the tenor and is the standard euro interbank lending rate, the closest free proxy for what a corporate borrowing euros would pay before its credit spread.

**Premium assumption.** The two option premiums are the scenario's figures, kept as instructed. The euro has fallen from 1.1165 to 1.0820 since the scenario was written, so an at-the-money put struck at today's spot would price differently in a live market. The model does not price options (spec §4).

## 2. Source URLs (re-pull)

- ECB Data Portal, US dollar reference rate: https://data.ecb.europa.eu/data/concepts/united-states-dollar
- ECB USD reference-rate chart (December 2026 calendar): https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/eurofxref-graph-usd.en.html
- Federal Reserve H.15, release of 2026-12-11: https://www.federalreserve.gov/releases/h15/
- FRED `DTB1YR`: https://fred.stlouisfed.org/series/DTB1YR
- 12-month Euribor daily fixings: https://www.euribor-rates.eu/en/current-euribor-rates/4/euribor-rate-12-months/

## 3. Data notes

- **Spot timing.** The ECB rate is a 14:15 CET fixing. EURUSD traded around 1.0775 later on 2026-12-11 (Trading Economics), about 0.4% lower, which is roughly USD 81,000 on the unhedged base value. The ECB fixing was kept because it is a single official print anyone can re-pull, and it is the source committed in spec §2.
- **Mixed dates.** Spot is dated 11 Dec and both rates 10 Dec. Over the past week, daily moves were up to about 2 bp for the T-bill and 4 bp for Euribor. A 4 bp move shifts `F_IMPLIED` by under 0.0005, which cannot close a 7.86% gap. On Monday 2026-12-14, re-pull both rates for 11 Dec and update this table if they differ.
- **T-bill basis.** `DTB1YR` is quoted on a discount basis. Its money-market yield is about 0.2 pp higher (roughly 4.68%), a little more than the 0.1 pp estimate in spec §4. The spec deliberately ignores this; switching would raise `F_IMPLIED` by about 0.002, or 0.2%.

## 4. Parity check: bank quote vs covered interest parity

`F_IMPLIED = S0 × (1 + R_USD × 365/360) / (1 + R_FC × 365/360) = 1.0820 × 1.045321 / 1.033266 = 1.094624`

| Measure | Value |
|---|--:|
| Bank forward `F0_in` | 1.1807 |
| CIP-implied forward `F_IMPLIED` | 1.0946 |
| Gap as a rate | +0.0861 USD per EUR, **+7.86%** (`PARITY_GAP`) |
| Gap in USD on the receivable | **USD 1,549,373** (`USD_FWD` 21,252,600 − `USD_MM` 19,703,227) |
| Tolerance (`PARITY_TOL`) | ±0.5% |
| Status | **V2 FLAG.** Inputs were not changed to make it pass |

The gap is a data issue, not a formula error: `MM_TIE` = 0 (V1 passes), so the money-market leg ties exactly to parity, and only the quoted forward is off. Under the Stage 4 rules the bank quote stays at 1.1807 and a requote has been requested from the instructor. Requote requested on: <!-- EDIT: date you emailed -->

<!-- EDIT (in your own words, 1–2 sentences): what this gap means for the Stage 5 comparison, and what your brief's falsification test ("a live dealer forward that differs from parity by more than about 0.5%") now says about your hypothesis. -->

## 5. Re-run results (workbook, recalculated)

| Output | Stage 4 value |
|---|--:|
| `USD_FWD` | 21,252,600 |
| `BORROW_FC` · `USD_NOW` · `USD_MM` | EUR 17,420,495 · 18,848,976 · 19,703,227 |
| `F_IMPLIED` · `PARITY_GAP` | 1.094624 · +7.86% |
| `FV_PREM_PUT` · `FV_PREM_CALL` | 460,986 · 842,947 |
| `USD_FLOOR_PUT` | 19,015,014 |
| `BE_PUT_FWD` · `BE_PUT_MM` | 1.2063 · 1.1202 |
| No hedge at `S0_in` | 19,476,000 |
| Grid range of `S_T` | 1.0279 to 1.1361, step USD 194,760 |

Checks: V1, V3, V4, V5, V6a–c and V7 PASS; V2 FLAG (above). No formula broke when the live values were entered.

Sensitivity: with the bank's quote, the forward is the winner in all 11 rows, because 1.1807 sits above every `S_T` in the ±5% grid. This is driven by the off-parity quote and should be revisited once the requote arrives.

## 6. Cross-check against the FX Hedging Lab

Live inputs entered in https://adamwstauffer.github.io/ai-lms/fxlab.html on 2026-12-11 (rates as percent: 4.47 and 3.281).

| Output | Lab | Workbook | Match |
|---|--:|--:|---|
| Forward hedge | 21,252,600 | 21,252,600 | Yes |
| MM step 1, borrow (EUR) | 17,420,495 | 17,420,495 | Yes |
| MM step 2, convert | 18,848,976 | 18,848,976 | Yes |
| MM step 3, invest | 19,703,227 | 19,703,227 | Yes |
| Implied forward | 1.0946 | 1.094624 | Yes |
| Parity gap (USD) | −1,549,373 (MM − forward) | +1,549,373 (forward − MM) | Yes (sign convention only) |
| Unhedged grid, 11 rows | 18,502,200 to 20,449,800 | Same | Yes |
| Put hedge at or below `K_PUT` | 19,035,000 | 19,015,014 | **No: differs by USD 19,986** |
| Winner, all rows | Forward | Forward | Yes |

**Resolution of the put difference.** The Lab subtracts the premium as paid today (`0.0245 × 18,000,000` = 441,000). The workbook carries the premium to settlement at `R_USD` (`441,000 × 1.045321` = 460,986), per spec §4, so that every proceeds figure is in settlement-date dollars. The USD 19,986 gap is exactly that year's interest on the premium (`441,000 × 0.045321`), so neither model has an error. The two use different premium-timing conventions, and the workbook keeps its documented choice. The same 19,986 offset appears in every put row.

The Lab labels any parity gap as a likely formula error. That does not apply here: the money-market leg ties to parity exactly (V1), so the gap comes from the quoted forward, as §4 explains.
