# rigor_toolkit

Honest grading machinery for timestamped predictions. You bring a model —
any model: weather, sports, ad click-through, load forecasting, trading —
that emits `(timestamp, predicted label[, confidence])`. The toolkit turns
that stream into **one computed verdict** the same way for everyone:

1. **Episode dedup** — overlapping same-direction predictions collapse into
   independent episodes. The episode count is the sample size; the signal
   count is not, and inflating n with correlated signals is the most common
   way evaluations lie to their authors.
2. **Resolution at horizon** — each episode is graded against ground truth
   looked up by *your* resolver at a fixed horizon. Unresolved episodes
   never count as correct. Resolved-but-tied outcomes (e.g. zero move)
   stay in the sample and credit no rule.
3. **Explicit baselines** — a registry of named trivial rules you *select
   and justify*; nothing is auto-picked, and the verdict records the
   rationale next to the number.
4. **Binomial power math** — exact one-sided p-value, plus the resolved-n
   required before a 70%/65%/60% (configurable) claim is even testable.
5. **One verdict object** — computed once; every consumer (report,
   dashboard, narrator, public disclosure) quotes it and none re-derives.
6. **A narrator that can't lie by construction** — optional plain-language
   output that phrases the precomputed numbers only. The deterministic
   `render_plain` has no dependencies; `LLMNarrator` wraps any completion
   callable you hand it and degrades to `None` on failure.

Zero runtime dependencies. `pip install -e .` and go.

```python
from rigor_toolkit import Evaluator, Baseline, Prediction, Outcome, UNRESOLVED

preds = [Prediction(ts=t, label="UP", confidence=0.8), ...]

def resolver(ep):                       # your domain's ground truth
    truth = lookup(ep.prediction.ts, horizon=10)
    if truth is None:
        return UNRESOLVED
    return Outcome(True, truth)         # Outcome(True, None) = tie

ev = Evaluator(resolver, baselines=[
    Baseline.persistence(my_last_move_label,
                         rationale="momentum is the obvious null here"),
    Baseline.always_majority(),
])
verdict = ev.grade(preds, horizon=10)
print(verdict.headline)                 # computed sentence — quote it
print(verdict.beats_all_baselines())    # the only question that matters
```

Correlated streams (several markets on one underlying event) get a second
dedup layer: set `series` and `group` on each `Prediction` and pass
`group_horizon=` to `grade()` — same-direction episodes on strikes of one
event collapse into one bet.

## Why baseline selection is the load-bearing decision

This toolkit was extracted from a live trading system's evidence
machinery after two cross-domain tests proved the same lesson from
opposite directions:

**The Wikipedia trap (false positive avoided).** The system's matcher was
pointed at a year of hourly Wikipedia pageview traffic and scored **71.6%**
directional accuracy over 345 resolved episodes — crushing the
pre-specified persistence baseline (27.0%). Graded against that one
baseline, it "worked." But the series has a ~24h cycle and the horizon sat
near the cycle's reversal, so the honest nulls were anti-persistence
(73.0%) and seasonal-naive (**92.5%**). The matcher had merely
rediscovered the diurnal cycle. A weaker baseline set publishes a false
positive; the full set publishes "no signal above naive baselines."

**The Kalshi null (hard baseline honored).** The same machinery was
pointed at prediction-market price series, where the market's own current
price is the sharpest number available. The primary baseline was therefore
the market-favorite direction — not a coin flip, not always-UP. Result:
model 48.3%, market price 47.0%, in-sample majority 49.7% over 149
episodes (p = 0.688). Everything clusters at 50%, exactly as martingale
prices predict, and the verdict says so plainly. Against a soft baseline
the same numbers could have been spun as "beats the market."

Hence the design: baselines are **pluggable, named, and chosen by you,
with a written rationale** — including `Baseline.reference_estimate()`
for domains that carry their own efficient estimate (market price,
bookmaker line, consensus forecast), which in such domains is the primary
baseline. `Verdict.beats_all_baselines()` is strict: lose one column,
no claim. If you can rationalize omitting the strongest trivial rule in
your domain, this toolkit cannot help you; if you include it, the toolkit
will refuse to certify what isn't there.

## Plugging in your own model

The toolkit never sees your model — only its output stream. It makes no
assumption about how predictions were produced (verified by grading a
literal coin flip; see `examples/coinflip_smoke.py`).

1. Emit `Prediction(ts, label, confidence, series=..., group=...)` per
   forecast. `ts` can be a datetime or a bar index; `horizon` must be
   addable to it (a `timedelta` or an int, respectively).
2. Write a resolver: episode in, `Outcome` out. Return `UNRESOLVED`
   until ground truth exists.
3. Choose baselines and write one line of justification each. At minimum:
   `always_majority()` plus your domain's strongest trivial rule.
4. `ev.grade(...)` and quote `verdict.headline`. If you need prose,
   `render_plain(verdict)` or `LLMNarrator(your_llm_fn).narrate(verdict)`
   — both only phrase what was computed.

## Provenance and verification

Extracted from a working system's evidence machinery and cross-domain
test harnesses, not rewritten from memory. The extraction is verified by
replay scripts kept in the private development repo (they re-run the
origin model to regenerate its prediction stream, so they cannot ship
here): both published cross-domain tests were re-graded entirely through
this package with exact equality on every published figure (346/345/247
and the four baseline counts; 149/149/72 and the four baseline counts).
`examples/coinflip_smoke.py` (included here) is the no-model-assumptions
smoke test; the toolkit and the smoke test are fully standalone.

## What this toolkit refuses to contain

No prediction model. No auto-selected baselines. No position sizing,
account simulation, price feeds, or publishing mechanics. No narrator
that computes. Those omissions are the point.
