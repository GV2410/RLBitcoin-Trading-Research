# Reinforcement Learning Bitcoin Trading Bot

A collaborative academic research project exploring Bitcoin portfolio allocation using **Proximal Policy Optimization (PPO)** and a **Streamlit** interface.

> **Project provenance:** This repository is a portfolio mirror of the original team project at [stephenbaraik/RL_Bitcoin_Trader](https://github.com/stephenbaraik/RL_Bitcoin_Trader). The original README credits Stephen Baraik and describes a B.Sc. Data Science project. This mirror is maintained under [GV2410](https://github.com/GV2410). It does not imply sole authorship or transfer ownership of the original work. Personal contributions should be described separately and accurately.

## Project overview

The project frames Bitcoin trading as a sequential decision-making problem. A PPO agent observes a rolling window of normalized closing-price movements alongside its current Bitcoin allocation. It selects a target allocation between cash and Bitcoin. The custom environment applies transaction fees and rewards the agent based on the relative change in portfolio value.

The Streamlit interface supports CSV upload, PPO training, model loading and saving, evaluation, and visualisation of portfolio value, price, and position allocation.

## Repository structure

| Path | Description |
|---|---|
| `app.py` | Streamlit UI for dataset upload, training, model operations, evaluation, and charts |
| `rl_bot.py` | Custom Gym environment, PPO training routine, and evaluation metrics |
| `requirements.txt` | Python dependencies from the original project |
| `models/ppo_btc.zip` | Saved PPO model supplied in the original repository |
| `data/btc_sample.csv` | Historical BTC sample data supplied in the original repository |
| `ATTRIBUTION.md` | Project provenance and attribution notes |

Unrelated datasets from the source repository (YouTube trending videos and song metadata) and generated Python bytecode caches are intentionally excluded.

## Methodology

1. Load a CSV containing a `Close` or `close` column.
2. Convert closing prices to numeric values and remove missing or non-positive values in the Streamlit upload path.
3. Construct an observation from a rolling price window, normalised relative to the current price, plus the current portfolio position fraction.
4. Represent the action as a continuous target Bitcoin allocation in the range [0, 1].
5. Rebalance the simulated portfolio and apply a transaction fee.
6. Calculate reward using the relative change in portfolio value.
7. Train a PPO policy using Stable-Baselines3.
8. Evaluate the policy using total return, a Sharpe-style ratio, and maximum drawdown.

## Run locally

Start with Python 3.10 or 3.11 and create an isolated environment.

```bash
python -m venv .venv
```

Activate it:

```bash
# Windows PowerShell
.venv\\Scripts\\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

Install the dependencies and launch the app:

```bash
pip install -r requirements.txt
streamlit run app.py
```

Upload a CSV with a numeric `Close` or `close` column. The sidebar provides controls for training timesteps, observation-window size, transaction fee, and model operations.

## Data and reproducibility notes

The bundled CSV is retained as a source-project artefact. It includes an initial run of zero-valued closing prices before positive BTC prices begin (first positive close row: 561; zero/non-positive rows in the file: 560). The app's upload pipeline filters non-positive values, but the sample should still be checked for provenance, time range, missing observations, and sampling consistency before research use.

For reproducible experiments, document the exact dataset source, download date, date range, sampling frequency, preprocessing choices, random seed, and train/validation/test split. Avoid evaluating on observations used during training.

## Evaluation metrics

The original implementation reports:

- **Total return:** percentage change in simulated portfolio value over the evaluation period.
- **Sharpe-style ratio:** mean per-step portfolio return divided by its standard deviation, annualised in the source code using `sqrt(252)`.
- **Maximum drawdown:** largest peak-to-trough decline in the recorded portfolio-value series.

The annualisation factor depends on observation frequency. A factor of `sqrt(252)` is not suitable for every crypto sampling interval. These prototype backtest metrics do not demonstrate profitability in live markets.

## Known limitations to validate

- The environment uses the older Gym reset/step interface. Confirm compatibility with the installed Stable-Baselines3 and Gym/Gymnasium versions; modern releases generally expect a Gymnasium-compatible interface or a supported compatibility layer.
- End-to-end app execution, saved-model loading, and evaluation have not yet been independently verified in a clean environment.
- The evaluation workflow does not provide a dedicated walk-forward or held-out test pipeline.
- The reward does not explicitly penalise volatility or drawdown beyond their effect on portfolio value.
- Slippage, liquidity constraints, spread, market impact, taxes, and exchange outages are not fully modelled.
- The annualisation factor should be aligned with the actual data frequency.
- The app should be tested with short datasets and edge cases before wider use.

## Suggested next improvements

1. Migrate the environment to Gymnasium and add environment/API tests.
2. Add reproducible train, validation, and test splits with walk-forward evaluation.
3. Compare PPO against baselines such as buy-and-hold and cash-only.
4. Model realistic trading frictions and add risk-aware reporting.
5. Track experiments, random seeds, dataset versions, and hyperparameters.
6. Add continuous integration for dependency checks, linting, imports, and basic environment behaviour.

## Academic and portfolio attribution

This is a collaborative academic project. The original project and its contributors should remain credited when the code or ideas are reused. This repository is intended to organise the work for portfolio presentation; it should not be read as a claim that the current maintainer independently created the original project.

A personal contribution section should be added only after confirming the specific work personally completed, such as literature review, data preparation, environment design, PPO training, evaluation, or Streamlit integration.

## References

- Schulman et al., [Proximal Policy Optimization Algorithms](https://arxiv.org/abs/1707.06347).
- [Stable-Baselines3 documentation](https://stable-baselines3.readthedocs.io/).
- [Gymnasium documentation](https://gymnasium.farama.org/).
- [Original team repository](https://github.com/stephenbaraik/RL_Bitcoin_Trader).

## Disclaimer

This repository is an educational research prototype. It is not investment advice, and its backtest outputs should not be interpreted as forecasts or recommendations to trade Bitcoin.

## Documentation pack

- [Project explained](docs/PROJECT_EXPLAINED.md) — plain-language walkthrough of the problem, PPO, environment, actions, rewards, and app.
- [Case study](docs/CASE_STUDY.md) — hypothetical user scenario explaining portfolio allocation and interpretation of results.
- [Research and validation protocol](docs/RESEARCH_AND_VALIDATION.md) — chronological splits, benchmark design, leakage checks, metrics, and release criteria.
- [Model card](docs/MODEL_CARD.md) — intended use, model provenance, limitations, and responsible-use guidance.
- [Data dictionary](docs/DATA_DICTIONARY.md) — input schema, features, actions, and reward definition.

These documents describe the existing prototype and recommended validation work. The case study is illustrative; it is not a report of actual model performance.
