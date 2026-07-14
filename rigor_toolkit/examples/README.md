# Examples

`coinflip_smoke.py` — stdlib-only smoke test: grades a literal seeded
coin flip on a synthetic random walk and shows the toolkit refusing to
certify an information-free model. Runs anywhere the package is
installed; no other dependencies.

The two replay-verification scripts (Wikipedia pageviews, Kalshi
prediction markets) live in the private development repo because they
re-run the origin system's model to regenerate its prediction stream.
Their result is summarized in the package README and in `cross_domain/`:
every published figure reproduced exactly through this package.
