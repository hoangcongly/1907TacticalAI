# Walk-Forward ML Cross-Sectional Ranker Study

Evaluates whether walk-forward machine learning rankers trained on the full point-in-time
Binance USDT perpetual universe (**907 symbols**, **26 signals**, **594 out-of-sample 72h
periods** from `2021-10-22` to `2026-09-10`) outperform the adaptive signal combiner.

Reproduced via `scripts/download_vision_history.py` followed by `scripts/ml_ranker_study.py`.
Raw output: [`artifacts/ml_ranker_study.json`](../artifacts/ml_ranker_study.json).

## Protocol

- **Universe & eligibility**: All Binance USDT perpetual contracts ever listed (including 57
  delisted symbols), filtered causally at each rebalance using point-in-time rolling liquidity
  (`>= $20M/day`) and terminal-close delisting accounting (`src/aegis/research/survivorship.py`).
- **Features & target**: Cross-sectional percentile ranks (`[-0.5, 0.5]`) of all 26 V3 signals
  at each 72h rebalance mark. Labels are within-period forward return percentiles (`[0, 1]`).
- **Purged walk-forward schedule**: `train_periods = 400`, `min_train_periods = 150`,
  `retrain_every = 30`, `purge = 2` (models predicting period `t` never observe labels from
  `>= t - 2`). Hyperparameters were fixed before running (`RankModelSpec`); no tuning was
  performed on evaluation periods.
- **Candidates**:
  1. `combiner` — existing adaptive signal combiner (baseline)
  2. `ridge` — Ridge regression (`alpha = 10.0`)
  3. `lambdarank` — LightGBM `LGBMRanker` (`objective="lambdarank"`)
  4. `mlp` — 2-layer MLP regressor (`(32, 16)`, `alpha = 1e-2`)
  5. `blend` — 50/50 cross-sectional rank average of `combiner` and `lambdarank`

## Results (594 Out-of-Sample Periods, Net of Measured Costs)

### Out-of-Sample Rank IC (All Eligible Symbols)

| Model | Mean Rank IC | t-stat | Share Positive |
|---|---:|---:|---:|
| `combiner` (baseline) | -0.0079 | -1.39 | 47.8% |
| **`ridge`** | **+0.1149** | **17.77** | **76.8%** |
| **`lambdarank`** | **+0.1105** | **16.52** | **74.6%** |
| **`mlp`** | **+0.0872** | **16.35** | **77.8%** |
| `blend` (`combiner` + `lambdarank`) | +0.0664 | 10.78 | 68.9% |

### Net-of-Cost Portfolio Performance

**12-position portfolio (`n12`)**

| Model | Sharpe (all 594) | Sharpe (since 2023-11) | Sharpe (since 2025-02) | Ann. Return | Ann. Vol | Max DD | Corr vs Combiner |
|---|---:|---:|---:|---:|---:|---:|---:|
| `combiner` | 1.120 | 1.100 | 1.182 | 53.5% | 47.8% | -37.3% | 1.000 |
| `ridge` | 0.207 | 0.165 | -0.024 | 12.5% | 60.4% | -77.7% | -0.018 |
| `lambdarank` | 0.202 | -0.152 | 0.055 | 9.6% | 47.5% | -74.5% | -0.005 |
| `mlp` | 0.339 | 0.605 | 1.113 | 16.5% | 48.7% | -65.5% | -0.114 |
| **`blend`** | **1.121** | **1.204** | **1.337** | **41.7%** | **37.3%** | **-36.1%** | **0.425** |

**50-position equal-weight portfolio (`n50_equal`)**

| Model | Sharpe (all 594) | Sharpe (since 2023-11) | Sharpe (since 2025-02) | Ann. Return | Ann. Vol | Max DD | Corr vs Combiner |
|---|---:|---:|---:|---:|---:|---:|---:|
| `combiner` | 1.000 | 1.087 | 0.877 | 20.6% | 20.6% | -19.0% | 1.000 |
| `ridge` | 0.050 | -0.197 | -0.453 | 1.4% | 27.3% | -43.2% | -0.118 |
| `lambdarank` | 0.311 | 0.217 | 0.111 | 8.2% | 26.2% | -33.7% | -0.105 |
| `mlp` | 0.064 | -0.072 | -0.189 | 1.7% | 25.7% | -45.1% | -0.125 |
| **`blend`** | **1.143** | **1.196** | **1.238** | **22.9%** | **20.1%** | **-16.3%** | **0.529** |

### Statistical Significance & Deflated Sharpe Ratio

| Portfolio | Best Candidate | ΔSharpe vs Combiner (all 594) | 95% Block-Bootstrap CI | DSR (5 trials) | Promotion Gate (`>= 0.95`) |
|---|---|---:|---|---:|---|
| `n12` | `blend` | +0.000 | `[-0.955, +1.025]` | 0.855 | **Not approved** |
| `n50_equal` | `blend` | +0.143 | `[-0.680, +0.963]` | 0.872 | **Not approved** |

## Findings

1. **Global Rank IC does not translate into tail-portfolio Sharpe.** All three standalone ML
   rankers achieve strongly positive cross-sectional Rank IC (`+0.087` to `+0.115`, `t > 16`),
   yet lose heavily to the baseline combiner in net-of-cost Sharpe (`0.05–0.34` vs `1.00–1.12`).
   Global rank/MSE objectives optimize ordering across the full universe body, while long/short
   portfolios only trade extreme decile tails where non-monotonic payoffs and turnover dominate
   (consistent with the IC-vs-decile inversion documented in `docs/upgrade_v3_report.md`).
2. **Standalone ML rankers are uncorrelated with the combiner (`r = -0.12` to `-0.01`).**
   Blending `combiner` and `lambdarank` (50/50) reduces volatility (`47.8% -> 37.3%` on `n12`),
   reduces maximum drawdown (`-19.0% -> -16.3%` on `n50_equal`), and raises Sharpe across every
   sub-period (`1.000 -> 1.143` overall and `0.877 -> 1.238` since `2025-02` on `n50_equal`).
3. **Promotion gate fails closed.** Neither portfolio clears the `DSR >= 0.95` threshold across
   5 trials (`0.855` and `0.872`), and the bootstrap 95% confidence intervals on ΔSharpe span
   zero. No live strategy configuration is changed.

## Limits

- Features are restricted to the existing 26 price/volume/funding signals without turnover-aware
  loss penalties or tail-weighted sample weighting.
- `blend` uses a fixed 50/50 weight and shares the same historical window as prior studies; it
  requires an untouched future out-of-sample window before live promotion.
