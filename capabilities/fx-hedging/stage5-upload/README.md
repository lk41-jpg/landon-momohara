# Landon Momohara

<!-- BIO: write your own 200–400 words here. AI may review it, never draft it. -->

## Engagements

| Engagement | Capability | Brief | Decision |
|---|---|---|---|
| Scenario 35, `haul-trucks`: hedging a EUR 18M receivable | [FX hedging](capabilities/fx-hedging/) | [Brief](docs/briefs/2026-10-30-haul-trucks-hedge-brief.md) | [Decision memo](docs/decisions/2026-12-11-haul-trucks-hedge-decision-memo.md) |

## Project: FX Transaction Hedging (FIN 321, Scenario 35 `haul-trucks`)

A U.S. haul-truck manufacturer is owed EUR 18,000,000 by a Portuguese copper miner in 365 days. The project sizes the currency risk and compares a forward, a money-market hedge and a put option, from a written spec through a live-data workbook to a CFO recommendation.

| Stage | Artifact |
|---|---|
| 1 · Brief | [2026-10-30-haul-trucks-hedge-brief.md](docs/briefs/2026-10-30-haul-trucks-hedge-brief.md) |
| 2 · Model specification | [spec.md](capabilities/fx-hedging/spec.md) |
| 3 · AI-assisted build | [model.xlsx](capabilities/fx-hedging/model.xlsx) · [build audit](capabilities/fx-hedging/2026-11-13-haul-trucks-build-audit-analysis.md) · [named-ranges sheet](capabilities/fx-hedging/fx-hedging-named-ranges.xlsx) |
| 4 · Live market data | [2026-12-11-haul-trucks-market-data-memo.md](data/2026-12-11-haul-trucks-market-data-memo.md) |
| 5 · Validation and decision | [validation analysis](analysis/2026-12-11-haul-trucks-validation-analysis.md) · [raw LLM output](analysis/2026-12-11-haul-trucks-llm-raw-output.md) · [decision memo](docs/decisions/2026-12-11-haul-trucks-hedge-decision-memo.md) |

AI use across every stage is logged in [prompt-log.md](prompt-log.md). Conventions for AI in this repo: [AGENTS.md](AGENTS.md). Resume: [RESUME.md](RESUME.md).
