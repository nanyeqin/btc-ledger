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

One buy per asset, 40% of total holdings. A buy fills at the next candle's
open with a 0.3% fee, so the entry bar is set high on purpose: in a flat or
choppy market the bot mostly sits in cash.

## Investment strategy (how the money is managed, not just when to trade)

- **Trend only, no prediction:** the bot never bets on a reversal or a
  price level. It only buys an alt/BTC uptrend that is already under way
  (fast EMA above slow EMA, slow EMA rising) and sells when the trend
  turns. In the practice window the first half was flat (alts vs BTC
  roughly 0%) and the second half rallied ~9%; the bot lost a little
  in the flat half and made its money in the rally.
- **Position sizing:** 40% of total holdings per asset, at most 3 positions
  (so at most ~90% invested, at least ~10% cash). 40% beat 30% (+0.005 BTC
  on practice) and 50% (worse: drawdown rose faster than final BTC).
  Sizing is fixed, not scaled by signal strength — signal-strength sizing
  was tested and changed nothing, because entries only fire on strong
  signals anyway.
- **Diversification, capped:** ETH, SOL and RAY are correlated (all vs BTC),
  so the cap of 3 positions is really a cap on one correlated bet, not
  three independent ones. The bot never doubles down on one asset:
  no pyramiding, no second buy while held.
- **Risk first, because the score punishes drawdown:** score is
  final BTC × (1 − worst drawdown). A 5% trailing stop, a 2% equity
  drawdown halt (sell everything, no new buys for 6 hours), and no
  new buys in the last 4 hours (a late fill plus the closing-sale fee
  would eat any gain). A 6% take-profit was tested and made things
  worse — it cut the rallies the bot exists to ride.
- **What was tried and rejected:** tighter/looser stops, profit targets,
  breakout filters, trend-strength sizing, pyramiding, gap-widening and
  fast-rising entry filters. All neutral or worse on the practice window
  and on both halves separately, so none was added.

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

Score 1.0421 BTC, final 1.0623 BTC, worst drawdown 1.90%, 5 trades,
deterministic across repeated runs. Walk-forward check: first half
(flat market) 0.9893, second half (alt rally) 1.0437 — the loss in
flat conditions is small and bounded, the gain comes from the rally.
For comparison the kit's momentum baseline scores 0.6209 on the same
window and hold scores 1.0000 without trading (which takes no prize).
