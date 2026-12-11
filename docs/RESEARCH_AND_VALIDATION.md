# Research and validation protocol

## Research question

Does a PPO-based dynamic Bitcoin allocation policy provide a better risk-adjusted out-of-sample result than simple allocation benchmarks after transaction costs?

Specify the primary metric and null hypothesis before inspecting final test results. Do not choose the metric after seeing which one makes the strategy look strongest.

## Data controls

Record the source/provider and retrieval date, instrument and quote currency, start/end dates, sampling frequency and timezone, duplicate/missing timestamp counts, invalid/non-positive price counts, preprocessing steps, and a file checksum.

Sort chronologically. Do not randomly shuffle time-series observations before splitting. Resolve duplicate timestamps explicitly and investigate gaps rather than silently forward-filling them.

The bundled BTC sample contains an initial run of non-positive closing prices. The upload path filters non-positive values, but that does not replace a documented data audit.

## Chronological split

An illustrative starting design is earliest 60% for training, next 20% for validation and hyperparameter selection, and latest 20% for final holdout testing. Choose boundaries based on the data and research question. Once final test results are inspected, do not tune against that same test interval.

For stronger evidence, use rolling or expanding walk-forward windows. Each fold must train only on information available before its evaluation window.

## Baselines

Compare at minimum:
1. Cash-only: no Bitcoin exposure.
2. Buy-and-hold: one initial Bitcoin purchase, then hold.
3. Fixed allocation: constant Bitcoin target with a stated rebalance schedule.
4. PPO: trained only on training data and selected using validation data.

Use common test dates, initial capital, price series, and comparable fee assumptions. Document benchmark-specific differences.

## Metrics

| Metric | Interpretation |
|---|---|
| Net total return | Portfolio growth after stated costs |
| Annualised return | Compounded growth rate, with method stated |
| Annualised volatility | Dispersion of periodic returns |
| Sharpe ratio | Excess return per unit of volatility; state risk-free rate and frequency |
| Sortino ratio | Return relative to downside deviation |
| Maximum drawdown | Largest peak-to-trough loss |
| Turnover | How much portfolio value is traded |
| Transaction costs | Fees and other modelled execution costs |
| Rebalance count | Frequency of allocation changes |

The existing code uses sqrt(252) in its Sharpe-style calculation. Match annualisation to the actual sampling interval and document it.

## Leakage and implementation checks

- Fit scaling or feature transformations on training data only.
- Ensure the observation at time t contains no future prices.
- Ensure the action at time t cannot use the next price.
- Keep validation/test data out of policy training.
- Do not tune hyperparameters on the final test set.
- Check final observation and episode termination handling.
- Test transaction-fee accounting for buys and sells.
- Confirm cash and holdings remain economically valid.
- Start every strategy with the same initial capital.

## Robustness

Run multiple random seeds and report dispersion, not only the best run. Test sensitivity to training duration, observation-window length, fees, market regime, split boundaries, and alternative data sources. Include stress periods and avoid cherry-picking date ranges.

## Experiment log

Record experiment ID, dataset version and checksum, exact train/validation/test dates, random seed, algorithm and package version, hyperparameters, fee/slippage assumptions, benchmark definitions, gross/net metrics, Git commit SHA, warnings, and deviations.

## Minimum release gate

Do not present the model as validated until dependency compatibility is tested, unit tests cover observations/actions/fees/portfolio value/termination, the dataset audit is complete, chronological splits are implemented, benchmark comparisons are reproducible, metrics use correct frequency assumptions, and results can be reproduced from a documented commit/configuration.

## Reporting language

Prefer: “In the specified holdout period, PPO achieved X under the stated assumptions, compared with Y for buy-and-hold.”

Avoid unsupported claims such as “AI predicts Bitcoin”, “guaranteed returns”, or “market-beating bot”.
