# Cross-Domain Test Report — IBIS core vs non-financial series

_Generated 2026-07-09 20:11. Isolated experiment: no trading-system file, config, or report was modified. Grading verdict/power math imported unmodified from evidence.py; episode rules re-expressed in bar units as documented in the test script (private development repo)._

## Headline verdict (computed by evidence._verdict, not editorial)

**Resolved episodes: 345 — 247 correct (72%). One-sided binomial vs coin flip: p = 0.000.**

IBIS: 247/345 (71.6%). Naive baselines on the SAME episode starts:

| Baseline | Correct | Rate |
|---|---|---|
| persistence (specified baseline) | 93/345 | 27.0% |
| anti-persistence (reverse last move) | 252/345 | 73.0% |
| seasonal-naive (same as 24h ago) | 319/345 | 92.5% |
| always-UP | 138/345 | 40.0% |

**IBIS (71.6%) does not beat the best trivial rule — seasonal-naive (same as 24h ago) at 92.5%. No signal above naive baselines is demonstrated on this series.** The specified persistence baseline scores far below a coin flip here because the series has a strong ~24h cycle and the 10-bar horizon lands near the cycle's reversal — which makes reversal/seasonal rules the honest null, and the matcher's high raw hit rate is consistent with it having (re)discovered the daily cycle rather than any deeper structure.

## Data

- Source: Wikimedia public pageviews API (real data, not synthetic)
- Series: en.wikipedia.org hourly user pageviews (infrastructure load)
- Range: 2025070100 -> 2026070900 (8953 hourly bars)
- Warm half (archive building): through 2026010312; signals evaluated causally on the second half only

## Configuration (no tuning; deviations from finance stated)

- bar: 1 hour
- hold: 10
- core matcher constants (window length, similarity threshold, confidence and match minimums, label look-forward, cluster dedup gap): identical to the trading system's frozen financial defaults, applied with no tuning; exact values are withheld from this public copy (they are recorded in the private development repo).
- vol_floor: median of warm-half window volatility (structural translation)
- baseline: persistence (last hold-length move direction continues)
- vol_floor value computed from warm half: 0.05677 (per-bar std of log-diffs)

## Results

- Test bars evaluated: 4477
- Blocked: 1731 below vol floor, 70 weak (direction/conf/matches), 2146 cluster-dedup
- Signals: 530
- Independent episodes (overlap-collapsed): 346
- Resolved at +10 bars: 345 | correct: 247
- Always-UP on the same episodes: 138/345
- Persistence on ALL test bars (context): 772/4467 (17.3%)

## Power context for THIS series

Episode frequency observed: 1.85/day (56/month) — vs crypto's ~3-10/month.
Resolved episodes needed (same thresholds as the trading system): 5 (perfect record), 37 (70%), 67 (65%), 153 (60%).
At this frequency a LIVE trial reaches n=37 in ~20 days and n=153 in ~82 days.

## Limitations, stated plainly

- This is a retrospective causal scan on held-out data, not a live trial: archive warmed on the first half, signals generated bar-by-bar on the second half with no lookahead — the same structure as the trading walk-forward, with the same caveat that it is not the same thing as live operation.
- One series, one domain, one year. Hourly pageviews have strong daily/weekly cycles. The specified persistence baseline turned out to be anti-predictive at this horizon (the cycle reverses moves), so the report added anti-persistence and seasonal-naive rules and graded against the best of them — a weaker baseline set would have produced a false positive here.
- A small label dead zone is pinned inside the core matcher (value withheld); the generalized config records but cannot change it without touching live code, which this test refuses to do.
- No claim of transferability follows from one series either way.
