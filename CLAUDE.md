# CLAUDE.md — tvreport

Never add Co-Authored-By trailers, 'Generated with Claude Code' lines, or session links to commits, PR descriptions or tags.

A rule-based US stock market report built twice a week from TradingView scanner data: Monday
"Week Ahead" (pre-market) and Friday "Week in Review" (after the close), with a market overview,
BUY / HOLD / SELL lists and performance against the S&P 500. GitHub Actions builds it, emails it
over SMTP and commits the report and `data/history.db`. Deterministic, no LLM calls.

## Rules that always apply

- Scoring and classification are documented formula by formula in METHODOLOGY.md. A change to
  the code changes the doc in the same commit, and the other way round.
- Every factual claim about TradingView's data (fields, units, timing) was verified live with
  `scripts/discover_fields.py`; write new ones down only after doing the same, with the date.
- Never print, log or commit secrets (SMTP settings, `HOLDINGS_YAML`). Personal holdings stay out
  of the repo (`holdings.yaml` is git-ignored).
- Not financial advice: keep that wording in the README and the reports.
- Do not edit `src/tvreport/_vendor/tradingview_screener/` (vendored exactly as published; see
  its README and hashes).
- Commit in small, focused steps, authored as the repository owner. Push only when asked.

## Commands (repo root, with `.venv` active)

```bash
pip install -r requirements-dev.txt && pip install --no-deps -e .   # once
ruff check . && ruff format --check .        # lint + format
mypy                                         # strict; src, tests, scripts
pytest -q                                    # offline; network mocked with recorded fixtures
python -m tvreport run --type monday --dry-run --force   # build a report now (live data)
python -m tvreport test-email                # [TEST] email through real SMTP settings
python -m scripts.make_sample_report         # rebuild docs/sample-report.html (offline)
python scripts/discover_fields.py            # live field check; refreshes tests/fixtures/
python scripts/check_session_bars.py         # which session the daily/weekly bars belong to
```

## Skills (`.claude/skills/`)

- `verify`: ruff, format, mypy and the offline tests, as CI runs them; before every commit.
- `change-scoring`: change a score, threshold or list rule together with METHODOLOGY.md,
  config validation, tests and the sample report.
- `refresh-fixtures`: re-verify TradingView's fields live and refresh the recorded fixtures.
- `schedule-change`: change the time windows, catch-up cutoffs or the workflow's cron lines.
- `check-weekly-run`: find out why a scheduled report did or did not go out.

## Layout

- `config.yaml`: universe filters, index symbols, weights (sum to 1.0), list sizes and
  thresholds, portfolio thresholds, schedule windows and catch-up, request politeness; validated
  by `src/tvreport/config.py` at startup.
- `src/tvreport/`: `providers/` (`DataProvider` interface, TradingView provider), `quality.py`
  (data gates, universe size, staleness vs the NYSE calendar), `scoring.py`, `classify.py`,
  `portfolio.py`, `weekly.py`, `overview.py`, `performance.py`, `schedule.py` (New York windows,
  holidays, early closes), `history.py` (SQLite idempotency), `report/` (Jinja2 HTML, text and
  Markdown templates), `notify.py` (SMTP), `pipeline.py`, `cli.py`.
- `scripts/`: live discovery and session checks, `make_sample_report`, and the helpers the
  workflow calls (`already_sent.py`, `missed_window.py`, `notify_failure.py`).
- `tests/`: `conftest.py` (`FakeProvider`, recorded fixtures re-dated to a fixed session),
  `workflow_gate.py` (runs the workflow's inline gate exactly as written in the YAML).
- `.github/workflows/weekly-report.yml` (the scheduled job) and `ci.yml`.
- `data/history.db` and `reports/` are committed by the workflow; `docs/sample-report.html` is
  generated and checked by `tests/test_sample_report.py`.

## Conventions

- Python ≥ 3.11 (CI on 3.12), mypy strict, ruff line length 100 with `PL` and `RUF`; warnings are
  errors in pytest.
- All times are decided in `America/New_York` (zoneinfo); "weekly" means the calendar week from
  weekly bars, never `Perf.W`.
- Ties break by market cap (descending), then ticker. No randomness anywhere.
