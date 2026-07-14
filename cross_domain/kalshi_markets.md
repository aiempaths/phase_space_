# Cross-Domain Test Report #2 — IBIS core vs Kalshi prediction-market prices

_Generated 2026-07-10 21:40. Isolated experiment: no trading-system file, config, or report was modified. Verdict/power math imported unmodified from evidence.py; episode rules re-expressed in bar units as documented in the test script, private development repo (two dedup layers, both stricter than the live system's episode join)._

## Why the primary baseline is the market's own price

In prediction markets the current price is widely treated as a well-calibrated probability estimate — the sharpest number available in this domain. Under the martingale view E[price at horizon] = price now, and because prices converge to 0 or 100 at resolution, the market-implied modal direction of drift is simply the side the market already favors. The primary baseline is therefore **market-favorite direction: predict UP iff price > 50c** (ties -> UP; ties are rare at 1c ticks). Beating a coin flip or always-UP proves nothing here; if the system cannot beat the market's own price, the verdict is that it extracts nothing the price does not already contain. That is a legitimate, hard, honestly-reported failure — not a weak test passed by accident, which is what grading only against raw-level persistence would have produced on the Wikipedia series.

## Headline verdict (computed by evidence._verdict, not editorial)

**Resolved episodes: 149 — 72 correct (48%). One-sided binomial vs coin flip: p = 0.688.**

IBIS: 72/149 (48.3%). Baselines on the SAME episode starts (zero-move episodes score for no rule):

| Baseline | Correct | Rate |
|---|---|---|
| market-favorite direction (PRIMARY) | 70/149 | 47.0% |
| always-majority-outcome (always-DOWN, in-sample) | 74/149 | 49.7% |
| persistence (last 10-bar move continues) | 65/149 | 43.6% |
| anti-persistence (reverse last move) | 61/149 | 40.9% |

**IBIS (48.3%) edges the market-favorite baseline (47.0%) but does NOT beat the best trivial rule — always-majority-outcome (always-DOWN, in-sample) at 49.7%. No signal above naive baselines is demonstrated.**

## Data

- Source: Kalshi public market-data API (trade-api/v2), no key
- Category (locked before any result was seen): Kalshi weekly-cadence recurring economic-indicator series (Economics category, >=100 settled markets in the API retention window): KXJOBLESSCLAIMS, KXTSAW, KXAAAGASW, KXJETFUEL, KXUSFLYCAN
- Markets pulled: 805 settled; 252 passed the pre-registered quality rule (>=50 hourly bars, >=25% bars traded)
- Test span (second half of each series' events): 2026-05-23 -> 2026-07-09 (47 days)
- **Retention limitation, stated plainly:** the public API only returns settled markets ~10 weeks back (from 2026-04-27). Older events exist back to mid-2025 but their markets are not retrievable without authentication. This caps the sample; nothing was 'chosen' about this window.

| Series | Underlying | Events | Warm mkts | Test mkts | Vol floor | Archive |
|---|---|---|---|---|---|---|
| KXAAAGASW | US retail gas price | 10 | 89 | 97 | 0.18463 | 5301 |
| KXJETFUEL | Gulf Coast jet fuel | 6 | 6 | 6 | 0.07188 | 318 |
| KXJOBLESSCLAIMS | Initial jobless claims | 9 | 16 | 13 | 0.04521 | 1306 |
| KXTSAW | TSA check-ins (weekly) | 10 | 12 | 10 | 0.11861 | 848 |
| KXUSFLYCAN | US flight cancellations | 3 | 2 | 1 | 0.19935 | 72 |

## Configuration (no tuning; deviations from finance stated)

- bar: 1 hour (Kalshi hourly candlesticks, last-trade close, cents)
- hold: 10
- core matcher constants (window length, similarity threshold, confidence and match minimums, label look-forward, cluster dedup gap): identical to the trading system's frozen financial defaults, applied with no tuning; exact values are withheld from this public copy (they are recorded in the private development repo).
- vol_floor: median warm-event window volatility, per series (structural)
- baseline: market-favorite direction: UP iff price > 50c (PRIMARY)
- hold=10 bars is SOL's default re-used verbatim (same as the Wikipedia test); these markets live ~165 hours and reprice over hours, so a 10h horizon resolves many times per market life.
- label deadzone: the core matcher pins a small relative dead zone (value withheld) — sub-tick at typical prices, so effectively any tick move labels UP/DOWN. Recorded, not changed (changing it would touch live code).
- One scorer per underlying series (mirrors per-asset archives); scorer.pending flushed at every market boundary so no label crosses markets.

## Results

- Blocked: 3512 below vol floor, 804 weak (direction/conf/matches), 3297 cluster-dedup
- Signals: 783
- After within-market overlap collapse: 444
- Independent episodes after cross-strike (same-event) collapse: 149
- Resolved at +10 bars (or settlement if the market closed first): 149 | correct: 72
- Of the resolved episodes, 22 resolved at settlement (horizon past market close) and 23 had zero price move (counted resolved, correct for no rule).
- Per-series episode record (correct/resolved): KXAAAGASW 27/54, KXJETFUEL 14/27, KXJOBLESSCLAIMS 14/27, KXTSAW 15/39, KXUSFLYCAN 2/2 — the sample is not dominated by any single underlying.

## Power context for THIS category

Episode frequency observed: 3.15/day (96/month) — vs crypto's ~3-10/month.
Resolved episodes needed (same thresholds as the trading system): 5 (perfect record), 37 (70%), 67 (65%), 153 (60%).
At this frequency a LIVE trial reaches n=37 in ~12 days and n=153 in ~49 days.

## Limitations, stated plainly

- ~10 weeks of settled markets is all the public API retains; the test half is ~5 weekly events per series. This is a small sample and no amount of strikes-per-event multiplies true independence.
- Opposite-direction episodes on different strikes of one event are kept as separate episodes (they can both be right), but they share an underlying and are not fully independent; the effective sample is somewhat smaller than the episode count.
- Thin order books: bars with no trades carry the previous price, which depresses measured volatility and can make the vol floor block quiet strikes; last-trade prices on illiquid strikes can be stale. A live version should use bid/ask mids.
- Retrospective causal scan, not a live trial: archive warmed on each series' first half of events, signals generated bar-by-bar on the second half with no lookahead — same structure and same caveat as the prior two reports.
- No claim of transferability follows from one category either way.
