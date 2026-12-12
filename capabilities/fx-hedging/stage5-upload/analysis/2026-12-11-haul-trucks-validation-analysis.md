---
type: analysis
title: "Stage 5 Validation: Independent LLM Run vs Workbook"
scenario: haul-trucks
engagement: fx-hedging
capability: fx-hedging
date: 2026-12-11
status: draft
llm_used: "Claude Opus 5.5 (Anthropic): Part 1 run; scaffolded tables (see prompt-log.md)"
---

# Stage 5 Validation: Independent LLM Run vs Workbook (haul-trucks)

**Author:** Landon Momohara · **Date:** 2026-12-11
**Workbook:** `capabilities/fx-hedging/model.xlsx` (Stage 4, live data as of 2026-12-11)
**LLM run:** fresh session given only `spec.md` v0.4 and the Stage 4 market-data memo; raw output in [2026-12-11-haul-trucks-llm-raw-output.md](2026-12-11-haul-trucks-llm-raw-output.md)

## 1. Comparison table: LLM vs workbook

USD at settlement. S_T points: −5%, spot, +5%.

| Strategy | S_T | LLM | Workbook | Difference | Diagnosis |
|---|--:|--:|--:|--:|---|
| Unhedged | 1.0279 | 18,502,200 | 18,502,200 | 0 | Match |
| Unhedged | 1.0820 | 19,476,000 | 19,476,000 | 0 | Match |
| Unhedged | 1.1361 | 20,449,800 | 20,449,800 | 0 | Match |
| Forward | 1.0279 | 21,252,600 | 21,252,600 | 0 | Match |
| Forward | 1.0820 | 21,252,600 | 21,252,600 | 0 | Match |
| Forward | 1.1361 | 21,252,600 | 21,252,600 | 0 | Match |
| Money market | 1.0279 | 19,703,227 | 19,703,227 | 0 | Match |
| Money market | 1.0820 | 19,703,227 | 19,703,227 | 0 | Match |
| Money market | 1.1361 | 19,703,227 | 19,703,227 | 0 | Match |
| Put | 1.0279 | 19,015,014 | 19,015,014 | 0 | Match |
| Put | 1.0820 | 19,015,014 | 19,015,014 | 0 | Match |
| Put | 1.1361 | 19,988,814 | 19,988,814 | 0 | Match |
| Call payoff (info) | 1.0279 | −842,947 | −842,947 | 0 | Match |
| Call payoff (info) | 1.0820 | −842,947 | −842,947 | 0 | Match |
| Call payoff (info) | 1.1361 | 130,853 | 130,853 | 0 | Match |

Derived outputs also matched: `F_IMPLIED` 1.094624, `PARITY_GAP` +7.86%, `FV_PREM_PUT` 460,986, `BE_PUT_FWD` 1.2063, `BE_PUT_MM` 1.1202, and the winner label (Forward) in all 11 rows.

### Non-numeric discrepancies

| # | What the LLM did | Diagnosis (LLM error / workbook error / spec ambiguity) |
|---|---|---|
| 1 | Described the arbitrage on the off-market quote in the wrong direction ("borrow euros, sell them spot, invest in dollars and sell dollars forward"). With a forward above parity, the profitable trade is the reverse: borrow USD, buy EUR spot, invest in EUR, sell EUR forward at 1.1807. | <!-- EDIT --> |
| 2 | Stated the 1.1807 quote "was set when spot was 1.1165." Neither document says when or how the quote was set. | <!-- EDIT --> |
| 3 | Added a "Best if F0 at parity" column and a parity-priced recommendation path. The spec has no rule for what the model or the recommendation should do when `F0_in` fails V2. | <!-- EDIT --> |
| 4 | Flagged that spec §1 still quotes placeholder sensitivity figures ($201,000 per 1%, about $1.0M per 5%) instead of the live $194,760 and $973,800. | <!-- EDIT --> |
| 5 | Read and repeated the memo's own §5 re-run results ("all of them match the memo's §5 to the dollar"), so the run could check its own numbers against the workbook's output. | <!-- EDIT --> |

## 2. Hand-verification table

Recompute with a calculator, using named-range notation, and show every intermediate number. Inputs: `FC_AMT` 18,000,000 · `S0_in` 1.0820 · `F0_in` 1.1807 · `R_USD` 0.0447 · `R_FC` 0.03281 · `T_DAYS` 365 · `K_PUT` 1.0820 · `PREM_PUT` 0.0245.

| # | Outcome | Formula | Your arithmetic (intermediate steps) | Result | Workbook | Reconciled? |
|---|---|---|---|--:|--:|---|
| H1 | Forward proceeds | `FC_AMT × F0_in` | <!-- EDIT --> | | 21,252,600 | |
| H2a | MM step 1: borrow EUR | `FC_AMT / (1 + R_FC × T_DAYS/360)` | <!-- EDIT --> | | 17,420,495 EUR | |
| H2b | MM step 2: convert at spot | `BORROW_FC × S0_in` | <!-- EDIT --> | | 18,848,976 | |
| H2c | MM step 3: invest in USD | `USD_NOW × (1 + R_USD × T_DAYS/360)` | <!-- EDIT --> | | 19,703,227 | |
| H3 | Put at S_T = <!-- choose, e.g. 1.0279 --> | `FC_AMT × MAX(S_T, K_PUT) − PREM_PUT × FC_AMT × (1 + R_USD × T_DAYS/360)` | <!-- EDIT --> | | <!-- 19,015,014 at or below 1.0820 --> | |

## 3. Spec retrospective

<!-- EDIT: ½–1 page in your own words. Cover what the LLM got wrong or had to guess, what each item says about the spec, and what spec v2 would do differently. "The spec was perfect" is not accepted. -->

### What the LLM got wrong or had to guess

### What that reveals about the spec

### What spec v2 would do differently

## Appendix

- Raw LLM output: [2026-12-11-haul-trucks-llm-raw-output.md](2026-12-11-haul-trucks-llm-raw-output.md)
- Workbook: [model.xlsx](../capabilities/fx-hedging/model.xlsx) · Spec: [spec.md](../capabilities/fx-hedging/spec.md) · Market data: [memo](../data/2026-12-11-haul-trucks-market-data-memo.md)
