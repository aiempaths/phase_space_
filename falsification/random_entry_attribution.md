# Random-Entry Attribution Report — is the backtest P&L in the entries, or in the scaffold?

_Generated 2026-07-15 21:10 (runtime 66s). Offline experiment: the private backtest harness (its window runner and exit simulator) imported read-only and unmodified; writes only under random_entry/. Master seed 20260716; replicates 200/stochastic arm. Pre-registered in a locked document approved before this code existed, including both judgment calls (private development repo; SHA-256 commitment in preregistration_hashes.md). Data file dates: BTC.csv 2026-07-14 08:00; SOL.csv 2026-07-14 08:00; GOLD.csv 2026-07-14 08:00; SPY.csv 2026-07-14 08:00. Command: `python random_entry\run_random_entry_null.py --seed 20260716 --replicates 200`_

## Stage 0 — harness correctness (abort-on-failure self-tests)

- REAL reproduction: the harness's exit call reproduces the production backtest's trade list exactly, field for field (272 trades across 4 assets)
- oracle transmission: forward-looking direction at the same bars pools +1527.6% vs REAL +456.8% — the scaffold transmits genuine direction skill into P&L, so a null verdict is a property of the entries, not a dead harness
- seed determinism: identical seeds reproduce identical coin directions and identical N-TIME bar draws
- N-TIME dedup: pairwise gap >= production gap verified on a constructed admissible set

Arm definitions (public summary — full definitions in the private
pre-registration): REAL = the production backtest's own trades,
reproduced exactly. N-COIN = coin-flip direction at the same entry bars.
N-TIME = entries at random volatility-admissible bars with production
spacing, coin-flip direction. N-PERS / N-ANTI = direction continues /
reverses the prior move over the trade's own horizon. N-TREND = direction
follows the moving-average trend. N-LONG = always long. Every arm uses
the production exit engine and pays production costs.

## Rule 1 — direction skill: REAL vs coin-flip at the same bars

**REAL pooled total: +456.8%. N-COIN distribution (200 replicates): mean -92.4%, 5th–95th pct -318.2%–+132.0%. Empirical P(N-COIN ≥ REAL) = 0.000.**

**Verdict (pre-registered rule): the direction call is NOMINATED as adding P&L beyond chance, given the scaffold. Tuned history — necessary, never sufficient.**

## Rule 2 — trivial-rule doctrine on P&L (deterministic arms, same bars)

| Arm | Pooled total | REAL beats it |
|---|---|---|
| **REAL** | +456.8% | — |
| N-PERS | +156.0% | yes |
| N-ANTI | -331.6% | yes |
| N-TREND | +411.8% | yes |
| N-LONG | +575.1% | **NO** |

**Verdict (pre-registered rule): REAL loses to N-LONG. That trivial rule suffices to match the P&L at these bars; no entry-skill claim survives.**

## Rule 3 — scaffold free lunch: random timing + random direction

**N-TIME distribution (200 replicates): mean -63.8%, 5th–95th pct -272.6%–+158.1%; 34% of replicates are net-positive. Empirical P(N-TIME ≥ REAL) = 0.000.**

Dartboard entries lose money net of costs on this history; the scaffold alone manufactures nothing here.

**Verdict (pre-registered rule): the full entry process (timing + direction) is distinguished from darts.**

## Per-asset detail

| Asset | Arm | n | Total | EV/trade | WR | PF | MaxDD |
|---|---|---|---|---|---|---|---|
| BTC | REAL | 60 | +26.3% | +0.44% | 53.3% | 0.98x | 67.0% |
| BTC | N-PERS | 60 | -15.1% | -0.25% | 41.7% | 1.31x | 46.6% |
| BTC | N-ANTI | 60 | -56.5% | -0.94% | 46.7% | 0.89x | 79.6% |
| BTC | N-TREND | 60 | -15.1% | -0.25% | 35.0% | 1.74x | 66.8% |
| BTC | N-LONG | 60 | +106.4% | +1.77% | 50.0% | 1.60x | 49.2% |
| BTC | N-COIN (mean of reps) | 60 | -41.6% | -0.69% | 43.3% | — | 69.1% |
| BTC | N-TIME (mean of reps) | 56 | -29.7% | -0.53% | 45.1% | — | 65.6% |
| SOL | REAL | 57 | +283.6% | +4.98% | 56.1% | 1.75x | 43.1% |
| SOL | N-PERS | 57 | +31.2% | +0.55% | 43.9% | 1.40x | 80.3% |
| SOL | N-ANTI | 57 | -74.0% | -1.30% | 42.1% | 1.09x | 87.3% |
| SOL | N-TREND | 57 | +277.6% | +4.87% | 54.4% | 1.84x | 43.1% |
| SOL | N-LONG | 57 | +283.6% | +4.98% | 56.1% | 1.75x | 43.1% |
| SOL | N-COIN (mean of reps) | 57 | -23.5% | -0.41% | 43.1% | — | 75.9% |
| SOL | N-TIME (mean of reps) | 57 | -14.7% | -0.26% | 45.2% | — | 71.8% |
| GOLD | REAL | 74 | +88.4% | +1.19% | 59.5% | 1.20x | 51.2% |
| GOLD | N-PERS | 74 | +67.1% | +0.91% | 56.8% | 1.17x | 33.8% |
| GOLD | N-ANTI | 74 | -92.1% | -1.25% | 40.5% | 0.76x | 66.5% |
| GOLD | N-TREND | 74 | +85.0% | +1.15% | 59.5% | 1.18x | 51.2% |
| GOLD | N-LONG | 74 | +92.5% | +1.25% | 60.8% | 1.17x | 51.2% |
| GOLD | N-COIN (mean of reps) | 74 | -12.9% | -0.17% | 48.7% | — | 40.8% |
| GOLD | N-TIME (mean of reps) | 74 | -11.6% | -0.16% | 46.4% | — | 40.3% |
| SPY | REAL | 81 | +58.5% | +0.72% | 69.1% | 0.67x | 53.6% |
| SPY | N-PERS | 81 | +72.9% | +0.90% | 66.7% | 0.90x | 22.5% |
| SPY | N-ANTI | 81 | -109.0% | -1.35% | 29.6% | 1.12x | 69.6% |
| SPY | N-TREND | 81 | +64.2% | +0.79% | 69.1% | 0.69x | 50.9% |
| SPY | N-LONG | 81 | +92.5% | +1.14% | 72.8% | 0.71x | 41.5% |
| SPY | N-COIN (mean of reps) | 81 | -14.4% | -0.18% | 48.7% | — | 38.2% |
| SPY | N-TIME (mean of reps) | 77 | -7.9% | -0.10% | 48.5% | — | 37.2% |

- N-TIME shortfalls (replicates that could not seat the full trade count under the dedup gap): {'BTC': 198, 'SPY': 184}

## Battery verdict (computed, not editorial)

- Stage 0 correctness: **pass** (4 self-tests incl. exact REAL reproduction and oracle transmission +1527.6%).
- Rule 1 (direction vs coin flip, same bars): **PASS** (P = 0.000).
- Rule 2 (beats every deterministic naive rule): **FAIL** (lost to N-LONG).
- Rule 3 (timing+direction vs darts): **PASS** (P = 0.000).

**Per the pre-registered interpretation key: the backtest P&L is not attributable to prediction at the failed layer(s); the scaffold and the market explain the backtest to within the stated floors.**

## Design details

- Exits, stops, breakeven locks, targets, temporal expiry and costs come from the production exit simulator, called with the identical per-asset arguments the production backtest uses; the REAL arm's trades are the production backtest's own output, reproduced exactly in Stage 0.
- Direction-dependent trade filters (F1 ATH / F3 SOL long-only / F4 MA gate) are NOT re-applied to replaced directions — approved judgment call: a no-opinion process has no direction filters. Null arms may therefore hold trades production would forbid.
- The divergence gate is assigned to the scaffold (approved judgment call): N-TIME samples only vol-gated bars, so the nulls inherit production's volatility timing.
- Pooled totals are sums of per-trade percentages (the headline's own arithmetic), not compounded portfolio returns; overlapping trades are permitted exactly as in the production backtest.
- The ORACLE arm is a Stage 0 correctness device only; it appears in no verdict.

## Limitations, stated plainly

- Same historical window production parameters were tuned on. A pass nominates; only live out-of-sample episodes count toward an edge claim.
- Rule 1 detection floor at this sample: REAL pooled totals below +132.0% are indistinguishable from coin-flip variation. A null result is an upper bound, not a proof of zero.
- Rule 2 arms are single deterministic numbers; they carry no sampling distribution and are read under the standing beat-every-trivial-rule doctrine, not as significance tests.
- The CSVs' final row is a live partial bar; totals wiggle after data rebuilds (file dates recorded above).
