# BTC Ledger bot — strategy

Trend following on alt/BTC 15-minute candles (ETH, SOL, RAY quoted in BTC).
The score is final BTC × (1 − worst drawdown), so a trade must earn more
than it risks in drawdown. The bot only rides a clear trend and gets out
when it turns.

## Entry

A buy when all of these hold for an asset the bot does not already hold:

- fast EMA (12 candles) above slow EMA (24 candles) by at least 0.40%;
- slow EMA higher than 8 steps (2 hours) ago — the trend is actually rising;
- fewer than 3 positions held;
- not inside a drawdown halt, and not in the last 4 hours of the window.

One buy per asset, 30% of total holdings. A buy fills at the next candle's
open with a 0.3% fee, so the entry bar is set high on purpose: in a flat or
choppy market the bot mostly sits in cash.

## Exit

Sell 100% of the position when either happens:

- fast EMA falls back below slow EMA (trend turned), or
- price falls 5% under the highest close since entry (wide trailing stop,
  so normal noise does not shake the bot out of a real trend).

## Drawdown guard

If tracked equity falls 2% under its peak, sell everything and stop new
buys for 6 hours. The peak is re-baselined when the halt triggers: in cash
the equity is flat, so without re-baselining the guard would re-fire on
every line and halt buys forever (this bug cost the first version the whole
second half of the practice window, where alts rallied ~9% vs BTC).

## Ledger

The bot tracks its own ledger exactly as the replay engine does (fills at
the next candle's open, 0.3% fee, positions valued at latest close), so its
equity, peak and balance always match the replay. Prices are compared as
BigInt where the rules need exactness; trend signals use float log-prices,
which never touch money math.

## Practice result (Dec 1–4, 2026, 288 steps)

Score 1.0369 BTC, final 1.0557 BTC, worst drawdown 1.78%, 5 trades,
deterministic across repeated runs. For comparison the kit's momentum
baseline scores 0.6209 on the same window and hold scores 1.0000 without
trading (which takes no prize).
