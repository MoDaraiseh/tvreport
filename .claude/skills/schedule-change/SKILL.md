---
name: schedule-change
description: Change when tvreport runs — the Monday/Friday windows, catch-up cutoffs, holiday or early-close handling, or the cron lines and inline time-window gate in weekly-report.yml — without breaking DST coverage or idempotency. Use when editing schedule.py, the schedule section of config.yaml, or .github/workflows/weekly-report.yml.
---

# Change the schedule

Three places must agree, and the tests check that they do:

| Where | What |
|---|---|
| `config.yaml` (schedule) | the windows and `catch_up_until`, in New York time |
| `src/tvreport/schedule.py` | the precise gate: NYSE holidays, early closes, `[DELAYED]`, missed windows |
| `.github/workflows/weekly-report.yml` | UTC cron lines covering both EDT and EST, and the stdlib-only first-step gate (a superset of `schedule.py`) |

## Steps

1. Change `config.yaml` and `schedule.py` first; add cases to `tests/test_schedule.py` for the
   new edges (window start and end, catch-up cutoff, early close, holiday Monday/Friday).
2. Recompute the cron lines for both offsets (EDT = UTC−4, EST = UTC−5), every 15 minutes, and
   update the comment above them. `test_crons_cover_every_window_across_dst` checks every Monday
   and Friday across the DST changes.
3. Update the inline gate step in the workflow. `tests/workflow_gate.py` executes that exact
   script from the YAML, so keep its `python3 - <<'PY'` block intact and standard-library only.
4. Keep the guarantees: a report is recorded only after it was emailed; every later trigger that
   day skips; a missed window fails once and alerts once; the workflow re-enables itself on every
   trigger.
5. README "Schedule" table and the external-trigger cron times, and METHODOLOGY.md if timing
   facts change. Then run the `verify` skill.

Do not push a schedule change during a live window (Monday 06:30–16:00 ET, Friday 16:30–23:59 ET)
without checking with the user: a queued run picks up the newest commit.
