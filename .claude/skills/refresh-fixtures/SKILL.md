---
name: refresh-fixtures
description: Re-verify TradingView's scanner fields, units and index symbols live with scripts/discover_fields.py and refresh the recorded test fixtures, then bring tests, the sample report and METHODOLOGY.md's verified-on facts in line. Use when TradingView's data may have changed, a new field is needed, a run fails a data-quality gate, or the fixtures are old.
---

# Refresh the recorded fixtures

`scripts/discover_fields.py` queries the live scanner for AAPL, MSFT, NVDA, JPM and XOM, flags
any field that comes back null for every sample, checks units from the data, and rewrites
`tests/fixtures/discover_stocks.json`, `universe.json` and `indices.json`.

1. Run it during or after a US session, from a network that can reach scanner.tradingview.com:
   `python scripts/discover_fields.py`. Keep the full output.
2. Read the output before anything else: a field that is now null everywhere, a unit check that
   fails, or a universe size outside `config.yaml`'s min/max is a real finding. Stop and report
   it rather than adjusting tests around it.
3. `pytest -q`. Tests re-date the fixtures to a fixed session (`tests/conftest.py`); failures
   that only reflect new market values mean an expected value needs recomputing by hand, not
   loosening.
4. `python -m scripts.make_sample_report` and review the diff of `docs/sample-report.html`. Its
   docstring and METHODOLOGY.md name the session the fixtures were recorded in: update both
   dates.
5. METHODOLOGY.md "Data source": update the "verified live on" date and any fact that changed.
6. For bar timing questions (Monday pre-market, weekly bars) also run
   `python scripts/check_session_bars.py` and record what it showed.
7. Run the `verify` skill.

If this environment cannot reach TradingView, ask the user to run steps 1 and 6 and paste the
output; never hand-edit fixture JSON to look like live data.
