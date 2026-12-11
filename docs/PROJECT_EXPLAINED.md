# Project explained: an RL-based Bitcoin allocation assistant

## 1. The idea in one minute

Imagine a portfolio containing cash and Bitcoin. Each day, an investor decides how much should be allocated to Bitcoin and how much should remain in cash.

A fixed strategy might always hold Bitcoin. Another might buy once and never sell. This project explores a different idea: can a reinforcement-learning agent learn a rule for changing its Bitcoin allocation as prices move?

The agent is trained in a simulated environment using historical closing prices. It is not connected to an exchange and does not place real trades.

## 2. What is reinforcement learning?

Reinforcement learning (RL) is a machine-learning approach in which an agent repeatedly observes a state, chooses an action, receives a reward, and uses experience to improve future decisions.

| RL concept | Meaning in this project |
|---|---|
| Agent | PPO policy being trained |
| Environment | Simulated cash-and-Bitcoin portfolio |
| Observation/state | Recent normalized closing-price window plus current Bitcoin allocation |
| Action | Target fraction of portfolio allocated to Bitcoin, from 0 to 1 |
| Reward | Relative portfolio-value change after simulated rebalancing and fees |
| Episode | One pass through the available price series |

## 3. Why PPO?

Proximal Policy Optimization (PPO) is a policy-gradient algorithm. It updates a policy while constraining updates to avoid excessively large policy changes. The project uses Stable-Baselines3 to implement PPO.

PPO is a research choice, not proof that it is the best algorithm for trading. It should be compared against simpler baselines and alternative models before drawing conclusions.

## 4. How does the trading environment work?

At each step, the environment reads a rolling window of closing prices, converts the window into relative price values scaled against the current price, appends the current portfolio's Bitcoin position fraction, receives a target allocation from the agent, calculates the rebalance and fee, updates cash and holdings, and marks the portfolio to the next price.

### Example action

If the agent outputs 0.70, it requests a target allocation of 70% of portfolio value in Bitcoin and 30% in cash. This is a target allocation, not a buy/sell quantity.

The actual trade depends on the current allocation. If the portfolio is already 65% Bitcoin, the rebalance is smaller than if it is 10% Bitcoin.

## 5. How to use the Streamlit application

1. Install dependencies in a virtual environment.
2. Start the app with streamlit run app.py.
3. Upload a CSV with a numeric Close or close column.
4. Choose training timesteps, window size, and transaction fee.
5. Train the PPO agent or load a compatible saved model.
6. Evaluate the policy and inspect portfolio value, price, and position charts.

The bundled CSV should be reviewed before use. Its initial rows contain non-positive closing prices; the upload path filters those values, but the dataset's provenance and full quality still need validation.

## 6. Understanding the metrics

- Total return: change in portfolio value over the evaluation interval.
- Sharpe-style ratio: average periodic return divided by periodic return volatility, annualised using a frequency assumption.
- Maximum drawdown: largest observed decline from a previous portfolio-value peak.

These metrics answer different questions. A strategy can have a positive total return and still experience a large drawdown. A Sharpe ratio is meaningful only when its return frequency and annualisation factor are appropriate.

## 7. What this project does not do

- It does not forecast Bitcoin prices directly.
- It does not guarantee profits.
- It does not execute live trades.
- It does not fully model liquidity, slippage, spread, market impact, taxes, or exchange outages.
- It does not yet provide a rigorous walk-forward research pipeline.
- It does not establish that PPO outperforms buy-and-hold or other baselines.

## 8. Suggested reading path

1. Start here for the plain-language overview.
2. Read CASE_STUDY.md for a worked hypothetical example.
3. Read RESEARCH_AND_VALIDATION.md to understand how to test the strategy fairly.
4. Read MODEL_CARD.md for intended use, limitations, and risk.
5. Inspect rl_bot.py for the environment and app.py for the interface.

## Key takeaway

The value of this project is the end-to-end research prototype: framing allocation as a sequential decision problem, implementing an RL environment, training a PPO policy, and presenting an evaluation interface. The next professional step is to validate the environment, data, and evaluation methodology rigorously.
