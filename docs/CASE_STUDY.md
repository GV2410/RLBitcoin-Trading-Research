# Case study: learning a Bitcoin allocation policy

> Important: This is an illustrative, hypothetical walkthrough. The numbers below are not results produced by the saved PPO model, are not historical performance claims, and are not investment advice.

## Business question

A research analyst wants to investigate whether a model can adjust Bitcoin exposure over time rather than following a fixed allocation.

**Research question:** Can a PPO agent learn a dynamic allocation policy that performs competitively with simple benchmark strategies after transaction costs, on data it has not seen during training?

It is a research question. It is not assumed that the RL policy will outperform.

## Scenario

Suppose a researcher starts with a simulated portfolio worth ₹100,000. The portfolio can hold cash and Bitcoin. At each observation, the agent selects a target Bitcoin allocation between 0% and 100%.

For explanation only, imagine the agent chooses a target allocation of 60%.

| Portfolio item | Illustrative value |
|---|---:|
| Starting portfolio value | ₹100,000 |
| Target Bitcoin allocation | 60% |
| Target Bitcoin exposure | ₹60,000 |
| Target cash allocation | 40% |
| Target cash balance | ₹40,000 |

If current Bitcoin exposure is ₹45,000, the simulated environment rebalances toward ₹60,000, subject to the configured transaction fee. If current exposure were already ₹70,000, it would reduce exposure instead.

The agent does not choose a rupee amount directly. It outputs a target portfolio fraction.

## How the learning loop works

1. Observe: the environment supplies recent relative price movements and current position fraction.
2. Act: PPO proposes a target allocation.
3. Simulate trade: the environment calculates the rebalance and fee.
4. Mark to market: holdings are valued using the next available closing price.
5. Reward: the environment calculates the relative change in portfolio value.
6. Repeat: the agent experiences many steps during training and updates its policy.

## How should a researcher decide whether it worked?

A single final portfolio value is not enough. The policy should be evaluated on a chronological holdout period and compared with:

- Cash-only: remain in cash throughout the test period.
- Buy-and-hold: buy Bitcoin at the start of the test period and hold it.
- Fixed allocation: maintain a pre-defined Bitcoin/cash mix, rebalanced on a stated schedule.

All strategies must use the same test dates, starting capital, price series, and comparable fee assumptions. Report total return, annualised volatility, Sharpe ratio with a frequency-appropriate annualisation factor, maximum drawdown, turnover, and total simulated fees.

## Example interpretation (not actual results)

Imagine a future experiment where PPO produces a higher total return than cash-only but a lower return than buy-and-hold, while also experiencing a smaller maximum drawdown than buy-and-hold.

A careful interpretation would be:

- PPO may have offered a different risk/return profile in that test period.
- It did not outperform every benchmark.
- The result may depend on the selected market regime and hyperparameters.
- Further walk-forward testing and robustness checks are required.
- This single experiment is not evidence of a reliable live-trading edge.

Do not write “PPO beats the market” unless a robust, reproducible evaluation supports that claim—and even then, specify datasets, period, baselines, and uncertainty.

## Risks and real-world considerations

Historical price-only observations omit important market information. A live trading system would also need to consider liquidity, bid/ask spreads, slippage, market impact, order failures, exchange outages, taxes, security, monitoring, and risk limits. The current prototype does not address these requirements comprehensively.

## Case-study conclusion

This project demonstrates how a sequential portfolio-allocation problem can be modelled with reinforcement learning. Its strongest portfolio story is the research workflow and critical evaluation framework—not an unsupported claim of profitability.
