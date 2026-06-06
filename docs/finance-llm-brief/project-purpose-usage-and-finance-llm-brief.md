# Project Brief For Finance-Focused LLMs

## Project Purpose

This repository is built to simulate sell, stop-loss, and re-entry decisions on securities with strong emphasis on tax impact and comparison against simple `sell today` or `hold` decisions.

Today, the project has two main parts:

1. `single-position model`
Analyzes one equity position with:
- current gross value
- taxable unrealized gain
- after-tax liquidation value
- candidate stop-loss levels
- bear market and recovery scenarios
- `stop + re-entry` vs `hold` comparison
- probability-weighted scenario ranking

2. `portfolio / real-data model`
Extends the analysis to a multi-security portfolio starting from:
- Deutsche Bank PDF reports
- holdings with average cost / tax cost basis
- transactions
- current prices
- FIFO lot simulation
- stop-loss summary for real positions

## What It Is Not

- It is not financial advice.
- It is not a live trading engine.
- It is not a realistic path-dependent market model.
- It does not yet model full real-world German, Italian, or broader European tax complexity well.
- It does not estimate market probabilities from historical data; probabilities are user-defined assumptions.

## Core Architecture

Key files:

- `src/tax_risk_sim.py`
  Core single-position model. Contains formulas for taxation, sell-today baseline, stop-loss benchmark, bear/recovery scenarios, stop/re-entry vs hold comparison, and probability-weighted expected value.
- `src/inputs.py`
  Canonical inputs for notebooks `01`–`04`.
- `src/portfolio_sim.py`
  Multi-security portfolio engine with schema validation, FX conversion, FIFO lots, holdings reconciliation, snapshot simulation, and live pricing.
- `src/pdf_parser.py`
  Parser for Deutsche Bank `Vermögensanlage-Report` PDFs.
- `scripts/portfolio_snapshot.py`
  PDF → lots → prices → portfolio report pipeline.
- `scripts/stop_loss_real_portfolio.py`
  PDF → prices → stop-loss analysis for real positions.

Active notebooks:

- `notebooks/01_tax_baseline.ipynb`
  `sell today` baseline and sensitivity analysis.
- `notebooks/02_stop_loss_benchmark.ipynb`
  Candidate stop levels and required recovery.
- `notebooks/03_bear_recovery_scenarios.ipynb`
  Construction of bear/recovery scenarios.
- `notebooks/04_stop_reentry_vs_hold.ipynb`
  Heatmap of `stop + re-entry` advantage/disadvantage vs `hold`.
- `notebooks/05_probability_weighted_ranking.ipynb`
  Ranking with explicit probabilities.
- `notebooks/06_portfolio_transaction_simulation.ipynb`
  Multi-security portfolio simulation.
- `notebooks/07_real_portfolio_stop_loss.ipynb`
  Real-world case from a Deutsche Bank PDF.

## Current Financial Logic

### 1. Baseline: sell today

Base formulas:

- `taxable_gain_at_sale = max((price - basis) * shares, 0)`
- `tax_due_at_sale = taxable_gain_at_sale * tax_rate`
- `after_tax_liquidation_value = gross_value - tax_due`

This baseline is still anchor for almost everything:
- comparison vs immediate sale
- stop-loss benchmark
- bear/recovery scenarios
- probability-weighted expected value

### 2. Stop-loss benchmark

For each stop level:

- calculate `stop_price`
- calculate after-tax value if sale happens at that price
- measure after-tax loss vs `sell today`
- measure recovery required from stop price to get back to `sell today` equivalence

Implicit question:
`How much does the stock need to recover, after being stopped out, for the decision to be no worse than selling today?`

### 3. Bear + recovery scenarios

Each bear scenario has:

- `drawdown`
- `recovery_return_from_low`
- `recovery_probability`

In current model:

- deeper drawdown → higher assumed recovery
- deeper drawdown → lower probability of that recovery

This is scenario modeling, not calibrated statistical forecasting.

### 4. Stop + re-entry vs hold

For each `stop level × bear scenario` combination:

- check whether stop triggers
- assume re-entry above the low by a fixed percentage (`reentry_slippage_from_bear_low`)
- apply transaction costs
- handle integer-share rounding if fractional shares are not allowed
- keep leftover cash out of the market
- compare final after-tax value against `hold until recovery`

Important point:
if re-entry happens, the new tax cost basis becomes `reentry_price`.

### 5. Probability-weighted scenarios

`build_probability_weighted_scenarios()`:

- requires probabilities summing to `1.0`
- calculates future price for each scenario
- calculates after-tax value for each scenario
- calculates weighted expected value
- compares expected `hold` value against `sell today`

## Current Canonical Assumptions

Canonical inputs for notebooks `01`–`04`, from `src/inputs.py`:

- `shares = 35`
- `current_price = 350.0`
- `cost_basis_per_share = 124.0`
- `capital_gains_tax_rate = 0.26`
- `reentry_slippage_from_bear_low = 0.05`
- `transaction_cost_rate = 0.00`
- `allow_fractional_reentry_shares = False`

Candidate stop levels:

- `5%, 10%, 15%, 20%, 25%, 30%, 40%, 50%`

Bear drawdown range:

- from `-5%` to `-60%` in `-1%` steps

Bear recovery formula:

- `bear_recovery_multiplier = 1.50`
- `bear_min_recovery_return = 0.10`
- `bear_max_recovery_return = 1.50`
- `bear_base_recovery_probability = 0.70`
- `bear_min_recovery_probability = 0.10`

Important note:
`notebooks/05_probability_weighted_ranking.ipynb` intentionally uses a separate assumption set:

- `shares = 350`
- `current_price = 350.0`
- `cost_basis_per_share = 123.0`
- probabilities `Bear/Base/Bull = 45% / 15% / 40%`

## Practical Repository Usage

### Environment

The repo runs in Docker with Jupyter.

Initial setup:

```bash
./setup.sh
```

Start:

```bash
docker compose build
docker compose up
```

Jupyter:

```text
http://localhost:8888/lab
```

### Typical workflow: single-position analysis

1. Edit `src/inputs.py`
2. Open notebooks `01`–`05`
3. Verify tax baseline
4. Study the stop benchmark
5. Study bear/recovery scenarios
6. Inspect `stop + re-entry` vs `hold` heatmap
7. Build probability-weighted ranking if needed

### Typical workflow: real portfolio

1. Save Deutsche Bank PDF under `data/private/`
2. Prepare `data/private/ticker_map.json`
3. Run parser or snapshot workflow

Parse PDF:

```bash
python scripts/parse_db_pdf.py \
  --input data/private/report.pdf \
  --output-dir data/private/parsed
```

Portfolio snapshot:

```bash
python scripts/portfolio_snapshot.py \
  --pdf data/private/report.pdf \
  --ticker-map data/private/ticker_map.json \
  --tax-rate 0.26375
```

Stop-loss analysis on real portfolio:

```bash
python scripts/stop_loss_real_portfolio.py \
  --pdf data/private/report.pdf \
  --ticker-map data/private/ticker_map.json \
  --tax-rate 0.26375
```

## Minimum Information To Give A Finance LLM

If you want a good discussion with an LLM, always provide at least these blocks.

### 1. Decision objective

Examples:

- `Evaluate whether selling today makes sense vs holding`
- `Find fiscally sensible stop-loss levels`
- `Understand whether stop + re-entry beats hold in bear markets`
- `Evaluate expected value under discrete scenarios`
- `Check whether tax model is conceptually correct for jurisdiction X`

### 2. Position or portfolio data

For a single position:

- number of shares
- current price
- tax cost basis per share
- tax rate
- transaction costs
- whether fractional shares are allowed
- expected re-entry slippage

For a portfolio:

- list of ISINs/tickers
- quantities
- tax cost basis
- currency
- tax jurisdiction
- relevant transaction history
- desired lot method if different from FIFO

### 3. Model type

State clearly that current model is:

- endpoint-based
- scenario-based
- not path-based
- built with flat tax rates
- driven by input probabilities, not estimated probabilities

### 4. Critical question to validate

Examples:

- `Are the tax formulas correct for realized capital gains but incomplete for losses?`
- `Is the stop + re-entry vs hold comparison conceptually correct if tax basis resets at re-entry?`
- `Should recovery probabilities be independent from drawdown or calibrated from history?`
- `Which part of the model creates the largest bias: tax drag, slippage, costs, or recovery assumptions?`

## Discussion Points For A Finance LLM

### Assumption quality

- Is flat capital gains tax too simplistic?
- Are tax-loss offsets missing?
- Is there no explicit tax-loss harvesting logic?
- Is there no distinction between dividends, interest, and capital gains in the single-position model?
- Is there no multi-period tax timing?

### Market model quality

- Is the recovery function too mechanical?
- Is path dependence missing?
- Is stop-loss whipsaw risk missing?
- Is fixed `% above the low` re-entry too optimistic or too rigid?
- Is there no regime model such as trend / volatility / macro regime?

### Execution model quality

- Transaction costs are often `0.00` in core notebooks
- No dynamic bid/ask spread
- No latency or gap risk
- Whole shares by default
- Leftover cash after re-entry stays idle

### Portfolio model quality

- FIFO is hardcoded in v1
- Corporate actions are only partially supported
- `merger`, `spin_off`, and `option` are unsupported
- Snapshot mode uses statement cost basis, not always full transaction replay
- Live prices depend on Yahoo plus a local ISIN→ticker map

## Known Project Limitations

- Single-position model does not handle full price paths.
- Probabilities are manual assumptions.
- Real-world taxation is simplified to flat tax rates.
- Tax-loss benefit is not explicitly generated in the single-position model.
- No automatic optimizer for stop levels.
- No robust out-of-sample historical backtest.
- No empirical calibration of bear scenarios.
- PDF parser is specific to observed Deutsche Bank report format.

## How To Present The Project To A Finance LLM

Short template:

```text
I am working on a Python/Jupyter repository that simulates stop-loss and re-entry decisions with strong tax awareness.

The base model compares:
1. sell today
2. hold through drawdown and recovery
3. stop-loss triggered, then re-entry near the bear low

The core formulas use:
- current price
- tax cost basis
- flat capital gains tax
- bear drawdown scenarios
- assumed recovery return and recovery probability
- re-entry slippage from the bear low
- transaction costs
- optional whole-share constraint

The current model is scenario-based and endpoint-based, not path-based.
I want a critical review of:
1. financial correctness
2. conceptual tax correctness
3. main sources of model bias
4. priority improvements

Current assumptions:
- shares = 35
- current_price = 350
- cost_basis = 124
- capital_gains_tax_rate = 0.26
- reentry_slippage = 5%
- transaction_cost = 0%
- no fractional re-entry shares
- bear drawdown = -5% to -60%
- recovery multiplier = 1.5x drawdown
- recovery probability declines with drawdown depth
```

## Ready-To-Use Prompts For An LLM

### Prompt 1: conceptual review

```text
Analyze this tax-aware stop-loss simulation model critically. I want to understand whether the comparison between sell today, hold, and stop+re-entry is conceptually correct. Highlight finance errors, modeling errors, overly strong assumptions, and priority improvements.
```

### Prompt 2: tax review

```text
Assume the role of an investment tax expert. This model taxes only realized capital gains with a flat rate and does not explicitly model tax-loss offsets, holding period rules, tax credits, or differences between dividends and capital gains. What conceptual errors do you see? How would you redesign the model to make it more realistic without making it unmanageably complex?
```

### Prompt 3: quantitative review

```text
This model uses discrete bear drawdown scenarios and probabilistic recovery assumptions, but it does not model the price path. Evaluate the pros and cons of this approach versus a path-dependent Monte Carlo framework with whipsaw, gap risk, and stop execution uncertainty. Tell me when the current model is still useful and when it becomes misleading.
```

### Prompt 4: roadmap priorities

```text
If you had to improve this project in 5 steps, in priority order, which interventions would you choose to increase financial validity and decision usefulness? Select only high-value, reasonable-complexity improvements.
```

## Files To Attach Or Reference During Discussion

High priority:

- `README.md`
- `src/tax_risk_sim.py`
- `src/inputs.py`
- `src/portfolio_sim.py`
- `src/pdf_parser.py`

If discussing outputs:

- `notebooks/01_tax_baseline.ipynb`
- `notebooks/04_stop_reentry_vs_hold.ipynb`
- `notebooks/05_probability_weighted_ranking.ipynb`
- `notebooks/07_real_portfolio_stop_loss.ipynb`

## Final Summary

In one sentence:

`This project studies whether selling today, holding, or using stop-loss with re-entry can improve after-tax outcomes, first for a single position and then for a real portfolio extracted from broker PDFs.`
