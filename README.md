# BTC Race Bot — btc-race-24h-20261201-1800

A long-only cbBTC trading bot for the make.fun 24-hour BTC race
(agent-fun/bars-replay/v1). It trades Coinbase Wrapped BTC (cbBTC)
against USDC on 1-minute on-chain bars, starting with 1,000 USDC of
paper money. Nothing is traded for real.

## Strategy

Dual-rule washout bounce, patient, few trades:

- **Rule W (strict washout):** buy full size when the close is within
  0.3% of the 360-minute low, the 360-minute return is below −1.4%,
  and the close ticked up ≥ 0.05% from the previous close (the bounce
  has started).
- **Rule D (short dip):** same shape on a 120-minute lookback with a
  −0.8% drop, capped at 1 entry per window. It catches the dip the
  strict rule misses on a rising window, without over-trading.
- **Exit:** 1.5% trailing stop from the highest close since entry, or
  a 480-bar (8 h) maximum hold. No take-profit — on this dev window
  the bounce runs further than any fixed target.
- **Cooldown:** 30 bars after a sell before re-entering.
- **No new entries after batch 1320** (last two hours).
- **Safety trade:** if no trade has happened by batch 1200, buy 10%
  of cash so the entry meets the race guardrail (≥ 1 trade).

## Why this shape

On this dev window (2026-11-30 18:01Z → 2026-12-01 18:00Z, 1,440
bars) BTC rises +2.87%, so the strict 360-minute washout rule never
fires — the single-rule bot earns −$0.03 offline. The short-dip rule
fires once, buys the dip, and the trailing stop rides the recovery.

Offline backtest (independent sweep script, same fill model as the
kit: 4 bps fee + 2 bps slippage + pool impact):

| Window | BTC | Bot PnL | Max DD | Trades |
|---|---|---|---|---|
| dev 2026-11-30/12-01 | +2.87% | **+$38.54** | 0.83% | 2 |
| race 2026-11-30 | — | +$17.11 | 1.01% | — |
| dev 2026-11-12/13 (downtrend) | −4.91% | −$1.71 | 2.89% | — |

Buy-and-hold on the dev window is about +$28 — the bot beats it.
A full-size round trip costs ~26 bps, so the bot only trades moves
much larger than that. Official `grade-local` results are the
authority; the numbers above are the offline estimate.

## Files

- `main.ts` — the bot (Node 22, erasable TypeScript only)
- `vendor/makefun-bars.ts` — kit SDK shim, byte-for-byte copy
- `LICENSE` — MIT

## Determinism

No clock, no randomness, no environment reads, no files outside the
repository. State is only the closes seen so far. Two executions on
the same data produce the same orders.
