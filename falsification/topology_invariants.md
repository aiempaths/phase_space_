# Topology Invariants Battery — do genuine topological invariants of the embedded trajectory predict anything?

_Generated 2026-07-12 18:55 (runtime 137s). Offline experiment: the private system's math core, its backtest harness and rigor_toolkit imported read-only and unmodified; writes only under topology/. Master seed 20260712; replicates 200. Command: `python topology\run_topology_battery.py --seed 20260712 --replicates 200`_

## Question and pre-registration

The IBIS matcher's features are metric statistics of the delay-embedded trajectory. Its design inspiration was topological — winding numbers, invariants of the global loop. This battery makes the inspiration literal: 8 genuine topological invariants (winding numbers in two embedding planes, continuous net winding, H1 persistent-homology loop statistics, H0 cluster gap) are computed on the SAME trajectories and asked the SAME question: do they beat a matched-condition null and every trivial baseline?

All parameters were fixed before the first run and none is tuned: k=5 analogs, min archive 30, a label look-forward equal to the production value (withheld), the 8-invariant set defined in the battery script, surrogate stride 5, structure alpha 0.01 (Bonferroni/8), prediction alpha 0.05. The first run of this battery is the unbiased one; any re-run after adjusting a parameter is tuning and must be labeled as such.

## Stage 0 — invariant correctness (exact self-tests)

- square: one H1 pair, birth=1, death=sqrt(2) exactly
- circle winding: x1 -> 1, x2 -> 2, reversed -> -1
- circle H1: one dominant loop (persistence 1.471), no spurious
- collinear: H1 empty (all cycles die at birth)
- two clusters: largest MST edge = 97.8 (true gap ~100)
- invariant_vector: circle h1_max 1.47 > 3x noise 0.00; circle nu=1
- scale invariance: cloud x 10^4 gives identical invariants

## Stage 1 — structure: real trajectories vs time-shuffled surrogates

Each sampled test-half window is embedded twice: as-is, and with its log-returns randomly permuted (identical marginal distribution, temporal structure destroyed). 796 real vs 796 surrogate windows pooled across assets. An invariant that cannot separate these carries no dynamical information at all. Significance: two-sided Mann-Whitney, Bonferroni-corrected (p < 0.00125).

| Invariant | AUC (real vs shuffled) | p | significant |
|---|---|---|---|
| nu_01 | 0.491 | 0.5377 | no |
| nu_12 | 0.499 | 0.9249 | no |
| wind_01 | 0.489 | 0.4450 | no |
| wind_12 | 0.498 | 0.8884 | no |
| h1_max | 0.492 | 0.5939 | no |
| h1_total | 0.492 | 0.5748 | no |
| h1_count | 0.512 | 0.2088 | no |
| h0_max_gap | 0.529 | 0.0439 | no |

- BTC: significant invariants: none
- SOL: significant invariants: none
- GOLD: significant invariants: h1_max
- SPY: significant invariants: none

**Stage 1 verdict (computed): NO invariant distinguishes real trajectories from time-shuffled surrogates. The topological invariants carry no detectable dynamical information on this data; a Stage 2 pass would be uninterpretable and a Stage 2 fail is expected.**

## Stage 2 — prediction: kNN analog matching in invariant space

Walk-forward replay on the production split (warm first half, fixed-length windows — production window length withheld — per-asset divergence gate). At each admissible bar the matcher picks the k=5 nearest archive analogs (z-scored features, Euclidean) within the same regime-tier pool that production conditions on, then applies the production vote arithmetic. The matched null re-picks k analogs at random from that pool (drawdown-refined where possible) at the same bar.

### Arm: topology — 8 topological invariants (winding numbers, H1/H0 persistence)

**Pooled: 560/1099 (51.0%) at the hold horizon. Null distribution over 200 redraws: mean 50.1%, 5th–95th pct 49.2–51.2%. Empirical P(null ≥ real) = 0.095. beats_all_baselines (pooled) = **False**.**

| Stream / baseline | Correct | Rate |
|---|---|---|
| **Real (topology kNN)** | 560/1099 | 51.0% |
| matched-condition-null (PRIMARY) | 521/1099 | 47.4% |
| always-majority-outcome (in-sample) | 656/1099 | 59.7% |
| persistence | 604/1099 | 55.0% |
| anti-persistence | 495/1099 | 45.0% |
| Null stream graded standalone (voted bars only) | 654/1276 | 51.3% |

- One-sided binomial p (real vs coin flip, pooled): 0.2732

#### BTC (hold=20 bars)

- Real: **Resolved episodes: 350 — 176 correct (50%). One-sided binomial vs coin flip: p = 0.479.**
- Null (single draw): Resolved episodes: 388 — 200 correct (52%). One-sided binomial vs coin flip: p = 0.288.
- Emissions: 977 | null voted: 921 | null abstained: 56 | dd fallbacks: 30
- Bars scored: 1015 | below div floor: 176 | vote abstained (FLAT): 38 | archive/pool too small: 0/0

| Baseline (same resolved episodes) | Correct | Rate |
|---|---|---|
| **Real** | 176/350 | 50.3% |
| matched-condition-null (PRIMARY) | 170/350 | 48.6% |
| always-majority-outcome (in-sample) | 203/350 | 58.0% |
| persistence | 178/350 | 50.9% |
| anti-persistence | 172/350 | 49.1% |

- beats_all_baselines(): **False**
- Null replicates (200): mean 50.1%, 5th–95th pct 48.4–51.9%; empirical P(null ≥ real) = 0.440

#### SOL (hold=10 bars)

- Real: **Resolved episodes: 424 — 215 correct (51%). One-sided binomial vs coin flip: p = 0.404.**
- Null (single draw): Resolved episodes: 502 — 262 correct (52%). One-sided binomial vs coin flip: p = 0.174.
- Emissions: 1094 | null voted: 1062 | null abstained: 32 | dd fallbacks: 3
- Bars scored: 1115 | below div floor: 26 | vote abstained (FLAT): 21 | archive/pool too small: 0/0

| Baseline (same resolved episodes) | Correct | Rate |
|---|---|---|
| **Real** | 215/424 | 50.7% |
| matched-condition-null (PRIMARY) | 203/424 | 47.9% |
| always-majority-outcome (in-sample) | 226/424 | 53.3% |
| persistence | 210/424 | 49.5% |
| anti-persistence | 214/424 | 50.5% |

- beats_all_baselines(): **False**
- Null replicates (200): mean 50.0%, 5th–95th pct 48.2–51.7%; empirical P(null ≥ real) = 0.230

#### GOLD (hold=20 bars)

- Real: **Resolved episodes: 186 — 96 correct (52%). One-sided binomial vs coin flip: p = 0.357.**
- Null (single draw): Resolved episodes: 227 — 107 correct (47%). One-sided binomial vs coin flip: p = 0.824.
- Emissions: 633 | null voted: 549 | null abstained: 84 | dd fallbacks: 18
- Bars scored: 696 | below div floor: 123 | vote abstained (FLAT): 63 | archive/pool too small: 0/0

| Baseline (same resolved episodes) | Correct | Rate |
|---|---|---|
| **Real** | 96/186 | 51.6% |
| matched-condition-null (PRIMARY) | 75/186 | 40.3% |
| always-majority-outcome (in-sample) | 127/186 | 68.3% |
| persistence | 130/186 | 69.9% |
| anti-persistence | 56/186 | 30.1% |

- beats_all_baselines(): **False**
- Null replicates (200): mean 49.9%, 5th–95th pct 47.2–53.1%; empirical P(null ≥ real) = 0.200

#### SPY (hold=20 bars)

- Real: **Resolved episodes: 139 — 73 correct (53%). One-sided binomial vs coin flip: p = 0.305.**
- Null (single draw): Resolved episodes: 159 — 85 correct (53%). One-sided binomial vs coin flip: p = 0.214.
- Emissions: 490 | null voted: 440 | null abstained: 50 | dd fallbacks: 12
- Bars scored: 538 | below div floor: 280 | vote abstained (FLAT): 48 | archive/pool too small: 0/0

| Baseline (same resolved episodes) | Correct | Rate |
|---|---|---|
| **Real** | 73/139 | 52.5% |
| matched-condition-null (PRIMARY) | 73/139 | 52.5% |
| always-majority-outcome (in-sample) | 100/139 | 71.9% |
| persistence | 86/139 | 61.9% |
| anti-persistence | 53/139 | 38.1% |

- beats_all_baselines(): **False**
- Null replicates (200): mean 51.1%, 5th–95th pct 48.7–53.2%; empirical P(null ≥ real) = 0.135

### Arm: stat-features — the production matcher's statistical shape features, dimensionality withheld (reference arm)

**Pooled: 355/709 (50.1%) at the hold horizon. Null distribution over 200 redraws: mean 50.1%, 5th–95th pct 49.0–51.3%. Empirical P(null ≥ real) = 0.510. beats_all_baselines (pooled) = **False**.**

| Stream / baseline | Correct | Rate |
|---|---|---|
| **Real (stat-features kNN)** | 355/709 | 50.1% |
| matched-condition-null (PRIMARY) | 337/709 | 47.5% |
| always-majority-outcome (in-sample) | 435/709 | 61.4% |
| persistence | 376/709 | 53.0% |
| anti-persistence | 333/709 | 47.0% |
| Null stream graded standalone (voted bars only) | 652/1283 | 50.8% |

- One-sided binomial p (real vs coin flip, pooled): 0.5000

#### BTC (hold=20 bars)

- Real: **Resolved episodes: 214 — 108 correct (50%). One-sided binomial vs coin flip: p = 0.473.**
- Null (single draw): Resolved episodes: 410 — 212 correct (52%). One-sided binomial vs coin flip: p = 0.260.
- Emissions: 983 | null voted: 940 | null abstained: 43 | dd fallbacks: 30
- Bars scored: 1015 | below div floor: 176 | vote abstained (FLAT): 32 | archive/pool too small: 0/0

| Baseline (same resolved episodes) | Correct | Rate |
|---|---|---|
| **Real** | 108/214 | 50.5% |
| matched-condition-null (PRIMARY) | 102/214 | 47.7% |
| always-majority-outcome (in-sample) | 126/214 | 58.9% |
| persistence | 103/214 | 48.1% |
| anti-persistence | 111/214 | 51.9% |

- beats_all_baselines(): **False**
- Null replicates (200): mean 50.1%, 5th–95th pct 48.2–52.1%; empirical P(null ≥ real) = 0.410

#### SOL (hold=10 bars)

- Real: **Resolved episodes: 272 — 132 correct (49%). One-sided binomial vs coin flip: p = 0.707.**
- Null (single draw): Resolved episodes: 490 — 247 correct (50%). One-sided binomial vs coin flip: p = 0.446.
- Emissions: 1102 | null voted: 1079 | null abstained: 23 | dd fallbacks: 3
- Bars scored: 1115 | below div floor: 26 | vote abstained (FLAT): 13 | archive/pool too small: 0/0

| Baseline (same resolved episodes) | Correct | Rate |
|---|---|---|
| **Real** | 132/272 | 48.5% |
| matched-condition-null (PRIMARY) | 131/272 | 48.2% |
| always-majority-outcome (in-sample) | 151/272 | 55.5% |
| persistence | 140/272 | 51.5% |
| anti-persistence | 132/272 | 48.5% |

- beats_all_baselines(): **False**
- Null replicates (200): mean 49.9%, 5th–95th pct 48.0–51.8%; empirical P(null ≥ real) = 0.855

#### GOLD (hold=20 bars)

- Real: **Resolved episodes: 131 — 67 correct (51%). One-sided binomial vs coin flip: p = 0.431.**
- Null (single draw): Resolved episodes: 227 — 116 correct (51%). One-sided binomial vs coin flip: p = 0.395.
- Emissions: 650 | null voted: 568 | null abstained: 82 | dd fallbacks: 16
- Bars scored: 696 | below div floor: 123 | vote abstained (FLAT): 46 | archive/pool too small: 0/0

| Baseline (same resolved episodes) | Correct | Rate |
|---|---|---|
| **Real** | 67/131 | 51.1% |
| matched-condition-null (PRIMARY) | 61/131 | 46.6% |
| always-majority-outcome (in-sample) | 87/131 | 66.4% |
| persistence | 83/131 | 63.4% |
| anti-persistence | 48/131 | 36.6% |

- beats_all_baselines(): **False**
- Null replicates (200): mean 49.7%, 5th–95th pct 46.7–52.7%; empirical P(null ≥ real) = 0.205

#### SPY (hold=20 bars)

- Real: **Resolved episodes: 92 — 48 correct (52%). One-sided binomial vs coin flip: p = 0.377.**
- Null (single draw): Resolved episodes: 156 — 77 correct (49%). One-sided binomial vs coin flip: p = 0.595.
- Emissions: 509 | null voted: 448 | null abstained: 61 | dd fallbacks: 12
- Bars scored: 538 | below div floor: 280 | vote abstained (FLAT): 29 | archive/pool too small: 0/0

| Baseline (same resolved episodes) | Correct | Rate |
|---|---|---|
| **Real** | 48/92 | 52.2% |
| matched-condition-null (PRIMARY) | 43/92 | 46.7% |
| always-majority-outcome (in-sample) | 71/92 | 77.2% |
| persistence | 50/92 | 54.3% |
| anti-persistence | 42/92 | 45.7% |

- beats_all_baselines(): **False**
- Null replicates (200): mean 51.1%, 5th–95th pct 48.9–53.4%; empirical P(null ≥ real) = 0.220

## Battery verdict (computed, not editorial)

- Stage 0 correctness: **pass** (7 exact self-tests).
- Stage 1 structure: **FAIL** (0/8 invariants separate real from shuffled).
- Stage 2 prediction: **FAIL** (requires beats_all_baselines AND empirical P(null ≥ real) < 0.05; got beats_all=False, P=0.095).
- Head-to-head under the identical protocol: topology 51.0% vs production stat features 50.1% (560/1099 (51.0%) vs 355/709 (50.1%)).

**The topological invariants did NOT earn a place: they do not beat matched market state (and/or every trivial baseline) on this sample. Under the standing IBIS rule the honest statement is that no predictive information beyond coarse market state was demonstrated. This mirrors the geometry-null control finding for the production statistical features — the negative is informative, and it is reported as such.**

## Design details and exclusions

- The winding number here is the discrete argument-principle integral — (1/2pi) times the closed-loop total of d(theta) around the trajectory centroid in an embedding plane — i.e. the literal computation of nu = (1/2pi*i) closed-integral d/dt ln det psi dt for a planar projection. H1 pairs come from Vietoris-Rips boundary reduction over Z/2 (self-tested against exact answers).
- Clouds are centered and scaled to unit RMS radius before homology, so invariants describe shape, not volatility — volatility is already in the regime tuple both arms condition on.
- Archive protocol mirrors the production matcher's archive rule (entries resolve after its label look-forward; value withheld): no entry is matchable before its own forward outcome resolved. No look-ahead.
- Trade gates (F1 ATH / F3 SOL / F4 MA / F5 dedup) excluded — downstream validated layer, not the claim under test; identical exclusion to the geometry-null control experiment (private repo). rigor_toolkit episode dedup applies to all streams identically.
- There is no similarity/confidence gate in either arm (kNN always returns k analogs); the consensus rule is the only vote filter. This differs from production (which gates on mean similarity; threshold withheld) and is stated, not hidden: adding a gate post hoc would be tuning.
- The stat-features reference arm exists so 'topology vs the existing geometry' is compared under ONE protocol; its numbers here are NOT the production engine's (different selection rule, no confidence gate) — the geometry-null control (private repo) grades the production engine itself.

## Limitations, stated plainly

- Same historical window the production system's parameters were chosen on. A pass would be necessary, never sufficient; live out-of-sample episodes remain the only evidence that counts toward an edge claim.
- Clouds of a few dozen points are small for persistent homology; small loops may be noise-dominated. The structure stage exists precisely to measure whether the invariants see anything at that sample size.
- Winding numbers on near-Gaussian clouds concentrate on 0; their information content is expected to be sparse. That is the honest cost of demanding integer invariants.
