# Crypto micro-cap screener with a pre-registered forward test

An automated screener for crypto micro-caps ($5-150M market cap) that runs on
GitHub Actions twice a week, keeps a paper portfolio, and tests its own
selection rules against a **random-choice control** in a tournament whose rules
were frozen before the data came in.

No real money is involved. The point of the project is measurement: does any
rule pick coins better than chance once you test it honestly?

Author: Oleksandr Simonenko (Applied AI student, Noroff; background in banking
and crypto markets).

## Final result (verdict date 15.11.2026, recomputed 11.12.2026 under the frozen rules)

1,039 paper positions opened, 619 closed. PnL is net of modelled fees, spread
and slippage.

| Track | Rule ("sieve") | Closed | Mean net PnL | Median net PnL | Profitable |
|---|---|---|---|---|---|
| A1 | crowded shorts: funding between -0.01 and -0.0005 | 84 | -4.6% | -9.3% | 35/84 |
| A2 | quiet price + high volume/market cap | 90 | +24.2% | -13.1% | 32/90 |
| A3 | low float (circulating/total <= 0.35) | 90 | +1.5% | -11.4% | 35/90 |
| A4 | old sieve: buyback flag | 90 | -11.4% | -16.7% | 32/90 |
| A5 | already rising (+20..60% in 30 days) | 90 | -6.5% | -16.9% | 31/90 |
| **A7** | **random choice (control)** | 87 | -3.4% | **-8.2%** | 36/87 |
| A0 | main scoring portfolio (separate threshold, not in the rank test) | 59 | -11.2% | -11.4% | 21/59 |

A6 (an observational track, taken out of the test by addendum 1 before the
first position closed) and A8 (no closed positions) are reported but not tested.

Test over 18 blocks (one block = one scan run; this design was fixed on
03.09.2026, before the first position closed): Iman-Davenport F = 0.56,
**p = 0.73** (Friedman chi2 = 2.89, p = 0.72).
Mean ranks: A4 4.11, A5 3.61, A1 3.44, A7 3.39, A2 3.28, A3 3.17.

**Verdict: no sieve beats random selection.** The verdict is the same with
modelled costs halved or doubled. The test states its own limit: with 18
blocks its power against a one-sigma effect is 0.43, below the declared
threshold of 0.50, so "no effect" and "not enough data" cannot be told apart.

Context: every track was positive in the first half of the period (exits
21.09-29.10.2026) and lost between 26% and 42% on average in the second half
(30.10-07.12.2026), when the market fell. A2's positive mean comes from a few
outliers; its median is -13.1%.

Exit rule check on A0: a stop at -30% from the peak beat passive holding
(sign test p = 0.035, n = 33); a stop at -20% did not (p = 0.47).

## How the test is built

- **Pre-registration.** `screener_tournament_rules_v1.md` and
  `tournament_rules_addendum_1.md` fixed the metrics, the winner criterion and
  the statistical test before the first position closed. The rules file is
  hashed (`rules_hash.py`) so any later edit is detectable. The rules stayed
  frozen until the verdict date, 15.11.2026.
- **Control group.** Track A7 buys random coins from the same universe on the
  same days. A rule must beat A7 and the main portfolio A0 by at least
  5 percentage points of mean PnL, with at least 30 closed positions, and lead
  in both halves of the period.
- **Blocked design.** Each run is a block; tracks are ranked inside each block
  and compared with the Friedman / Iman-Davenport test, then Holm-corrected
  pairwise tests against A7 (`stats_core.py`, `verdict_1511.py`).
- **Costs.** Fees, spread and slippage are modelled per venue (`costs.py`,
  `costs.yaml`) before PnL is counted.
- **Provenance.** Every artifact records the code version and inputs that made
  it (`provenance.py`); sanity checks run on every scan (`sanity.py`).

## Pipeline

| Workflow (`ci/workflows/`) | Schedule | What it does |
|---|---|---|
| `screener.yml` | Mon, Thu 06:17 UTC | Universe from CoinGecko -> funding (Binance, Bybit, MEXC) -> revenue (DefiLlama) -> scoring -> paper portfolio -> tournament tracks -> Telegram report |
| `funding.yml` | hourly | Perpetual funding snapshots |
| `metrics.yml`, `auditor.yml` | after scans | Metrics, independent audit of the run |
| `export.yml` | Fri 08:17 UTC | Weekly feed for a downstream DEX system |
| `unlocks.yml`, `autoconfig.yml` | scheduled | Token unlock log, config upkeep |
| `tests.yml` (active here) | on code change | 589 self-tests, forbidden-dependency check |

The production workflows run in a private repository with API secrets.
In this public copy they are reference files only; `tests.yml` is the one
active workflow.

## Engineering notes

- Python 3.12, standard library + `requests` + `PyYAML` only (checked in CI).
- Secrets never enter code or logs: `secrets_guard.py` masks tokens in every
  message, and `tests/test_secrets_leak.py` tests that.
- `python -m unittest discover -s tests -t .` runs the full suite (589 tests).
- Code comments are in Russian (the working language of the project).

## Data in this repository

`tournament.json` (all tracks and closed positions), `positions.json` (main
paper portfolio), `artifacts/` (verdict and metrics of 11.12.2026), `export/`
(weekly feed of 12.12.2026). Personal holdings and private research data are
not included. The code here is the version of 28.10.2026; the data files were
refreshed on 13.12.2026.

## Next step

The scan log (`candidates_log.jsonl`, kept in the private repository: 54,316
rows from 38 runs, 03.08-10.12.2026, 2,180 coins, 16 features) is the dataset
for an ML ranking model. Its target is defined in advance: 60-day return, with
7- and 14-day returns as short labels, validated with purged walk-forward.
The labels are not computed yet.
