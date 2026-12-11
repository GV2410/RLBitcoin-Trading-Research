# Data dictionary

## Input CSV

The Streamlit app expects a CSV with a closing-price column named Close or close. Other columns may be present, but the current environment primarily consumes closing prices.

| Field | Expected type | Required | Description |
|---|---|---:|---|
| date / timestamp | Date or string | Recommended | Observation date/time; not currently a model feature |
| Close / close | Numeric | Yes | Closing price used by the environment |
| open, high, low | Numeric | No | Optional OHLC fields; not currently used by the policy |
| volume_base, volume_quote, volume | Numeric | No | Optional volume fields; not currently used by the policy |

## Validation expectations

- Closing prices should be numeric, finite, and strictly positive.
- Rows should be sorted chronologically.
- Duplicate timestamps and missing periods should be investigated.
- Currency, provider/exchange, timezone, and sampling interval should be documented.
- Do not assume optional columns are used simply because they exist.

## Model observation

The source environment constructs an observation from a rolling window of closing prices expressed relative to the current price, plus the current Bitcoin position fraction. The observation length is window_size + 1.

## Action and reward

The action is a single continuous value clipped to [0, 1], representing target Bitcoin allocation. Reward is the relative change in portfolio value after rebalancing and applying the configured fee.

## Scope

This is a closing-price-only prototype. It does not currently use technical indicators, news, order-book depth, macroeconomic data, or on-chain data as policy inputs.
