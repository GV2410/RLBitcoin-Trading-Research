# Model card: PPO Bitcoin allocation policy

## Model identity

- Model family: Proximal Policy Optimization (PPO)
- Library: Stable-Baselines3
- Policy: MLP policy as configured in the source code
- Artifact: models/ppo_btc.zip, copied from the original team repository
- Task: choose a target Bitcoin allocation in a simulated cash/BTC portfolio

## Intended use

Educational demonstration and research into reinforcement-learning-based portfolio allocation. Use to explore environment behaviour and reproducible backtesting only after compatibility and data checks.

## Out-of-scope use

- Live or automated trading.
- Personal investment recommendations or capital allocation decisions.
- Claims of guaranteed returns or predictive accuracy.
- Use as a risk-management or compliance system.

## Inputs and outputs

Inputs: rolling normalized closing-price observations and current Bitcoin position fraction, according to the environment implementation.

Output: continuous target Bitcoin allocation in [0, 1]. This is a simulated portfolio target, not an order instruction.

## Training information

The source repository describes PPO training on historical Bitcoin closing prices. The copied artifact does not provide a complete experiment record. Recover or rerun the exact dataset version, date boundaries, random seed, hyperparameters, package versions, and training/validation split before making performance claims.

## Evaluation status

**Not independently validated in this repository.** The artifact and source code were transferred; this does not establish that the artifact loads in the current environment or generalises to unseen market data.

## Known limitations

- Price-only observations provide a narrow view of the market.
- Financial time series are non-stationary and regime-dependent.
- Historical backtests can be affected by data leakage and overfitting.
- Fees are simplified; slippage, spread, liquidity, market impact, taxes, and execution risk are not comprehensively modelled.
- Risk is not directly controlled by a dedicated risk constraint.
- The source environment uses an older Gym API and needs compatibility testing.
- A saved model without full training provenance is difficult to reproduce.

## Responsible use

The main risk is financial misuse: users may mistake a research prototype or backtest for a reliable trading system. Keep the educational disclaimer visible and do not connect this model to live execution.

## Maintenance

For each release, record code commit, dependency versions, dataset version, training configuration, evaluation dates, benchmark results, and known failures. Revalidate after changes to preprocessing, environment logic, dependencies, or architecture.
