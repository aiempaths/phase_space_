# Feature-Map Null Report — is the handcrafted feature map better than a random projection, and is it secretly a two-statistic matcher?

_Generated 2026-07-15 19:54 (runtime 1259s). Offline experiment: the private system's math core, its backtest harness, rigor_toolkit and the topology battery harness imported read-only and unmodified; writes only under feature_null/. Master seed 20260715; projections 200. Pre-registered in a locked document written before this code existed (private development repo; SHA-256 commitment in preregistration_hashes.md). Command: `python feature_null\run_feature_null.py --seed 20260715 --projections 200`_

## Stage 0 — harness correctness (abort-on-failure self-tests)

- projection: W spans raw-trajectory dim × feature dim (values withheld), deterministic per seed, distinct across seeds
- a real production-length window's trajectory flattens to the expected raw dimension (value withheld; an early draft guessed it wrong and was corrected before locking)
- mask: the two retained summary statistics verified index-by-index against scipy; every other component zeroed (feature names and indices withheld in this copy)
- planted persistent signal certified: 106/138 (77%), binomial p = 9.3e-11 — the machinery can detect real structure, not only refuse fake edges

## Rule A — production features vs 200 frozen random projections (ungated kNN, verdict-bearing)

**Real arm (the production feature map) pooled: 356/711 (50.1%) at the hold horizon. Random-projection distribution over 200 frozen W draws: mean 49.9%, 5th–95th pct 48.8–51.0%. Empirical P(randproj ≥ real) = 0.420.**

**Verdict (pre-registered rule): the handcrafted feature map is NOT distinguished from generic random projection (P = 0.420 ≥ 0.05). Detection floor, stated as required: only a true pooled rate ≥ 51.0% (≈ +1.1 pp over the projection mean) would have reached P < 0.05 at this sample. Any true advantage smaller than that is invisible here; "zero value" is not claimed.**

Real arm, full battery treatment (matched-condition null + trivial baselines — context, not the Rule A statistic):

| Stream / baseline | Correct | Rate |
|---|---|---|
| **Real (production-feature kNN)** | 356/711 | 50.1% |
| matched-condition-null (PRIMARY) | 363/711 | 51.1% |
| always-majority-outcome (in-sample) | 434/711 | 61.0% |
| persistence | 376/711 | 52.9% |
| anti-persistence | 335/711 | 47.1% |

- beats_all_baselines (pooled) = **False**; matched-null empirical P(null ≥ real) = 0.540 (battery-style, 200 redraws)
- One-sided binomial p (real vs coin flip, pooled): 0.5000
- The published battery's stat-features arm (2026-07-12 data) was 355/709 (50.1%); differences here reflect ~3 added bars of data since, not protocol change.

Per-asset: real arm vs its own projection distribution:

| Asset | Real | Randproj mean | Randproj 5–95 pct | P(randproj ≥ real) |
|---|---|---|---|---|
| BTC | 109/216 (50.5%) | 49.8% | 48.1–51.7% | 0.265 |
| SOL | 132/272 (48.5%) | 50.0% | 48.0–51.8% | 0.875 |
| GOLD | 67/131 (51.1%) | 49.8% | 47.4–52.3% | 0.170 |
| SPY | 48/92 (52.2%) | 50.2% | 48.2–52.3% | 0.080 |

## Rule B — selection overlap: full feature map vs two-statistic mask (production-parity gate)

| Asset | Bars | Mean Jaccard | Median | Identical sets | Vote pairs | Direction agreement | mean &#124;Δ mean-sim&#124; |
|---|---|---|---|---|---|---|---|
| BTC | 1007 | 0.858 | 0.940 | 3.7% | 646 | 99.4% | 0.0469 |
| SOL | 1117 | 0.907 | 0.944 | 0.8% | 559 | 99.5% | 0.0383 |
| GOLD | 689 | 0.904 | 0.949 | 12.3% | 357 | 99.4% | 0.0374 |
| SPY | 536 | 0.917 | 0.951 | 9.3% | 434 | 99.8% | 0.0403 |

**Pooled mean Jaccard (bar-weighted): 0.893. Pre-registered threshold: ≥ 0.9.**

**Verdict (pre-registered rule): NOT confirmed — the low-variance components contribute materially to selection; the 2026-07-15 variance measurement overstated the collapse at selection level.**

## Battery verdict (computed, not editorial)

- Stage 0 correctness: **pass** (4 self-tests, including planted-signal certification).
- Rule A (feature-map value): **NOT DISTINGUISHED from random projection** (empirical P = 0.420, threshold 0.05).
- Rule B (dimensional collapse): **not confirmed** (pooled mean Jaccard 0.893, threshold 0.9).

## Design details

- Rule A protocol is the topology battery's Stage-2 walk imported unmodified (k=5 z-scored-Euclidean kNN within production regime-tier pools, pending→resolve archive protocol, production vote arithmetic, no similarity gate). The gate is excluded from Rule A by pre-registered decision (project author, 2026-07-15): it is calibrated to the production feature distribution and would mechanically starve near-orthogonal projected features — a gated comparison confounds emission rate with feature quality.
- Each projection seed changes which bars emit and which episodes resolve; the per-seed statistic is that walk's own pooled hit rate, the same convention the battery uses for its abstaining nulls.
- Rule B applies the production gate to both arms; parity is valid there because masked vectors are the dominant components of the originals (mean |Δ mean-sim| is reported as the check).
- The production divergence gate, warm split, holds, and regime logic are identical in all arms.

## Limitations, stated plainly

- Same historical window the production parameters were tuned on. A Rule A pass nominates; only live out-of-sample episodes count toward an edge claim.
- Rule A's detection floor at this sample: effects smaller than ≈ +1.1 pp over the projection mean are undetectable. A null Rule A result is an upper bound, not a proof of zero.
- Rule B is descriptive mechanism analysis (no null distribution); its threshold is a pre-registered reading key, not a significance test.
- Random projections of the raw trajectory preserve inner products approximately (Johnson–Lindenstrauss); they are a null for the *feature engineering*, not for the embedding itself.
