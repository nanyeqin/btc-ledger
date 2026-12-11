[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/nanyeqin/btc-ledger/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/nanyeqin/btc-ledger/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

# btc-ledger

BTC Ledger trading bot for [make.fun](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4): EMA trend following on ETH, SOL and RAY quoted in BTC, on 15-minute candles. Starts with 1 BTC of paper money; the score is final BTC × (1 − worst drawdown).

## Strategy

- Entry: fast EMA (12) above slow EMA (24) by at least 0.40%, slow EMA rising over the last 8 steps, at most 3 positions, 40% of total holdings per asset.
- Exit: fast EMA back below slow EMA, or price 5% under the highest close since entry (trailing stop). Sells 100%.
- Drawdown guard: at a 2% equity drawdown, sell everything and stop new buys for 6 hours.
- No new buys in the last 4 hours of the window.
- Deterministic: no randomness, no clock, no I/O besides stdin/stdout. See `STRATEGY.md` for the full write-up.

## Run

```sh
node main.ts
```

Reads one JSON candle line per asset on stdin, writes exactly one JSON decision (`hold`, `buy` or `sell` with `pct`) per line.

## Practice result (Dec 1–4, 2026, 288 steps)

Score 1.0421 BTC, final 1.0623 BTC, worst drawdown 1.90%, 5 trades, deterministic across repeated runs. The kit's momentum baseline scores 0.6209 on the same window.
