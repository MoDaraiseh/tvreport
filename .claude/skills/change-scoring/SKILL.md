---
name: change-scoring
description: Change how tvreport scores, classifies or ranks stocks (a sub-score formula, a weight, a BUY/HOLD/SELL rule, a threshold, list size, sector cap or portfolio rule) while keeping METHODOLOGY.md, config.yaml validation, tests and the sample report in step. Use when asked to tune the screen, add an indicator, or change why a stock lands in a list.
---

# Change the scoring or classification

The report's credibility rests on the scoring being deterministic and documented exactly.

1. **Find where it lives.** Formulas in `scoring.py`, list rules in `classify.py`, holdings in
   `portfolio.py`, weekly changes in `weekly.py`. Tunable numbers belong in `config.yaml`, not in
   code.
2. **New config keys** get validation in `src/tvreport/config.py` (types, ranges; weights must
   still sum to 1.0) and a test in `tests/test_config.py` for a bad value.
3. **New TradingView fields** must be verified live first (`refresh-fixtures` skill): the scanner
   returns `null` for unknown field names instead of an error.
4. **Tests:** `tests/test_scoring.py` / `test_classify.py` with hand-computed expected values,
   plus the edge cases the rule has (missing fields are skipped, ties by market cap then ticker,
   one list per stock, the per-sector BUY cap).
5. **METHODOLOGY.md:** update the formula table or rule text in the same commit, with the same
   numbers as the code and `config.yaml`.
6. **Sample report:** `python -m scripts.make_sample_report`, then look at the changed lists in
   `docs/sample-report.html` and check they make sense.
7. Run the `verify` skill.

Do not describe a change as an improvement in returns or hit rate unless the history in
`data/history.db` shows it; with few recorded weeks, say there is not enough data yet.
