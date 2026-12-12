---
type: decision
title: "Hedge Decision: EUR 18M Haul-Truck Receivable"
scenario: haul-trucks
engagement: fx-hedging
capability: fx-hedging
date: 2026-12-11
status: draft
llm_used: "Claude Opus 5.5 (Anthropic): structure and figure reference only; text written by the author"
---

# Hedge Decision: EUR 18M Haul-Truck Receivable

**To:** CFO · **From:** Landon Momohara, Treasury Analyst · **Date:** 2026-12-11
**Basis:** live market data as of 2026-12-11 ([market-data memo](../../data/2026-12-11-haul-trucks-market-data-memo.md)), [workbook](../../capabilities/fx-hedging/model.xlsx), [validation](../../analysis/2026-12-11-haul-trucks-validation-analysis.md)

<!-- Length: 2–4 pages. The CFO already has the numbers: cite figures as evidence, don't re-derive them. -->

## A · Exposure summary

<!-- EDIT: 2–3 sentences, a reminder, not a rewind.
Figures you can cite: EUR 18,000,000 receivable from the Portuguese copper miner, due in 365 days (~2027-11-06). Worth USD 19,476,000 at today's spot (1.0820), down from USD 20.1M at the Oct 29 brief (1.1176). Each 1% euro fall costs USD 194,760; a 5% fall costs USD 973,800. -->

## B · Hedge outcomes

<!-- EDIT: key finding per strategy and what it means for the decision.
Figures you can cite (USD at settlement):
- Unhedged: 18,502,200 at −5% · 19,476,000 at spot · 20,449,800 at +5%
- Forward at the bank's 1.1807: 21,252,600 locked
- Money market: borrow EUR 17,420,495, convert to 18,848,976, invest to 19,703,227 locked (= CIP-implied forward 1.0946)
- Put (K 1.0820): premium 441,000 today, 460,986 at settlement; floor 19,015,014; beats MM only above 1.1202; beats unhedged only below 1.0564
- Call: premium 842,947 at settlement; adds upside only; not a hedge for a receivable -->

## C · Sensitivity interpretation

<!-- EDIT: depreciation vs appreciation; certainty, flexibility, cost.
Figures you can cite: with the bank quote, the forward wins all 11 rows of the ±5% grid. At a parity-priced forward (1.0946), a locked hedge beats unhedged whenever S_T < 1.0946 (+1.17%); the put becomes the best hedge only above 1.1202 (+3.5%). Put profit vs unhedged ranges from +512,814 at −5% to −460,986 at spot and above. -->

## D · Recommendation

<!-- EDIT: one strategy or a combination, supported by live-data numbers. Required here:
- Do the bank quote and the CIP-implied forward agree? Bank 1.1807 vs CIP 1.094624
- Gap: +0.0861 USD per EUR, +7.86%; USD 1,549,373 on the receivable
- Your view of what causes it, and whether it changes the recommendation
- Requote status: requested on [date] -->

## E · Executive justification

<!-- EDIT: cash-flow stability, budget certainty, liquidity, optionality, premium cost (accounting optional).
Facts you can cite: forward needs no cash today but uses a bank credit line; MM puts a EUR 17.42M loan on the balance sheet; the put costs USD 441,000 cash today (2.45 cents per euro); the euro has slid from near 1.20 to about 1.08 this year. -->
