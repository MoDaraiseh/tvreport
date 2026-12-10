---
name: verify
description: Run the full local validation for tvreport exactly as CI does (ruff lint, ruff format check, strict mypy over src/tests/scripts, offline pytest with warnings as errors) and report the results. Use after any code, config, template or docs change in this repo, before committing, or when asked to check, validate or test the project.
---

# Verify a change

Run from the repo root with the virtual environment active, in this order, and stop to fix the
first failure before moving on.

1. Lint: `ruff check .` (`ruff check --fix .` fixes most issues). The vendored
   `src/tvreport/_vendor/tradingview_screener` is excluded on purpose.
2. Format: `ruff format --check .` (`ruff format .` to apply).
3. Types: `mypy` (strict; configured in pyproject.toml for src, tests and scripts).
4. Tests: `pytest -q`. All network access is mocked with the recorded fixtures, and warnings are
   errors, so a new deprecation warning fails the run.

Common failures and what they mean:

- `test_sample_report_is_labelled_and_current`: a template or formatting change altered the
  sample. Run `python -m scripts.make_sample_report`, look at the diff in
  `docs/sample-report.html`, and commit it with the change.
- `test_schedule.py` workflow tests: the YAML gate, cron lines and `config.yaml` windows must
  agree; see the `schedule-change` skill.

Report: each command, pass/fail, the test count, and for failures the first error with its file
and line. Say plainly when everything passed.

## What this does not check

Live TradingView data (`refresh-fixtures` skill), real SMTP delivery (`python -m tvreport
test-email`, or the workflow's `test_email` run type), and GitHub's actual trigger timing
(`check-weekly-run` skill).

## After pushing

```bash
id=$(gh run list --workflow ci.yml --limit 1 --json databaseId -q '.[0].databaseId')
gh run watch "$id" --exit-status
```
