# phase_space

A validation-rigor toolkit and three worked examples of it refusing to
certify a model — two on foreign domains, one aimed at the origin
system's own central idea — published as a showcase of honest grading
machinery, not of a predictive edge.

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
- **`falsification/`** — the origin system's central design idea put on
  trial by the same machinery: genuine topological invariants (winding
  numbers via the argument principle, persistent homology) computed on
  its embedded market trajectories, with every parameter pre-registered
  and the first run published as-is. Verdict: the invariants cannot
  distinguish real market trajectories from time-shuffled surrogates,
  and their predictions lose to a state-matched random null and to
  trivial baselines. The system's own "shape" hypothesis, falsified in
  public.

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
