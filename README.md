# phase_space

A validation-rigor toolkit and five worked examples of it grading a
model without mercy — two foreign-domain tests and three pre-registered
self-falsification batteries aimed at the origin system's own design —
published as a showcase of honest grading machinery, not of a
predictive edge.

## What's here

- **`rigor_toolkit/`** — an installable, zero-dependency Python package
  for grading any timestamped prediction stream: episode dedup,
  resolution-at-horizon scoring, an explicit named-baseline registry,
  exact binomial power math, and a single computed verdict object that
  every consumer quotes and none re-derives. See its README for the API
  and for why baseline selection is the load-bearing design decision.
- **`cross_domain/`** — two full test reports produced by the same
  machinery, both honest negatives:
  - *Wikipedia pageviews*: the model scored 71.6% and still failed,
    because the honest null (seasonal-naive) scored 92.5% — the
    false-positive trap this toolkit exists to prevent.
  - *Kalshi prediction markets*: graded against the hardest legitimate
    baseline in that domain — the market's own price — and reported a
    plain null (48.3% vs 47.0%, p = 0.688, n = 149).
- **`falsification/`** — the origin system's own design put on trial by
  the same machinery, one pre-registered battery at a time, every first
  run published as-is:
  - *Topological invariants*: genuine winding numbers (argument
    principle) and persistent homology on the embedded market
    trajectories. Verdict: cannot distinguish real trajectories from
    time-shuffled surrogates; predictions lose to a state-matched
    random null and to trivial baselines. The "shape" hypothesis,
    falsified in public.
  - *Feature-map null*: the engine's hand-crafted pattern features vs
    200 frozen random projections of the same trajectories under one
    protocol. Verdict: not distinguished (P = 0.42, detection floor
    stated). A masking dissection alongside shows two summary
    statistics reproduce the full engine's trading votes more than 99%
    of the time.
  - *Random-entry attribution*: the backtest's P&L decomposed with the
    production exit engine held fixed. The system's entries beat every
    one of 200 coin-flip redraws at the same bars, and dartboard
    entries lose money — but always-long at the same bars out-earns
    the system, so under the standing beat-every-trivial-rule doctrine
    no entry-skill claim survives. One genuine positive, immediately
    retired by a stronger null.
  - `preregistration_hashes.md` — SHA-256 commitments to the private
    pre-registration documents, so their existence and content can be
    proven later without disclosing methodology.

Model parameter values are withheld from these public copies; the
grading machinery, method descriptions, and every result number are
complete.

## Related

These two cross-domain tests were run against a live trading system's
prediction core. That system publishes pre-outcome receipts, account
state, and an auto-generated evidence report (same verdict discipline
as this toolkit) at
[aiempaths/ibis-ledger](https://github.com/aiempaths/ibis-ledger).
Paper trading only; no claim of edge is made there either — the ledger
says so itself, in computed numbers.

## Install

```
pip install -e rigor_toolkit
python rigor_toolkit/examples/coinflip_smoke.py
```

The smoke test is the point, not a demo: it hands the toolkit a literal
seeded coin flip and shows it refusing to certify one — ~50% hit rate,
p far from significance, beaten by the in-sample majority baseline. A
grading harness that can't say "no" to a coin flip can't be trusted to
say "yes" to anything.

## Contact

Telegram: [@agentics](https://t.me/agentics)

## License

MIT — see [LICENSE](LICENSE).
