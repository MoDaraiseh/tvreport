---
name: check-weekly-run
description: Find out why a scheduled tvreport report did or did not go out — skipped outside the window, delayed, missed, already sent, missing SMTP settings, a data-quality abort — from the GitHub Actions runs and history.db, and report it without guessing. Use when the user asks whether this week's report was sent, why a run failed, or why no email arrived.
---

# Check a weekly run

1. List the recent runs of the report workflow:
   ```bash
   gh run list --workflow weekly-report.yml --limit 20
   ```
   Most triggers end green at the time-window gate within seconds; look for runs that went past
   it (longer duration) and for failures.
2. Read the failing or relevant run's log:
   ```bash
   gh run view <id> --log | grep -iE "window|delayed|missed|already|missing SMTP|abort|error" | head -50
   ```
3. Classify what happened:
   - *Outside the window*: ended at the gate; expected for most triggers.
   - *Already sent*: `history.db` has this date and run type; later triggers skip.
   - *Delayed*: GitHub delivered the trigger after the window but before the catch-up cutoff; a
     `[DELAYED]` report was built.
   - *Missed*: after the catch-up cutoff with no report; the first such run fails and alerts once.
   - *Missing SMTP settings*: secrets not set (`SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`,
     `SMTP_PASSWORD`, `REPORT_TO`); the report was not sent or recorded.
   - *Data-quality abort*: `quality.py` stopped the run (universe size, staleness, bad rows).
     Treat as a finding; see the `refresh-fixtures` skill.
4. Cross-check `data/history.db` on `main` (`git pull` first; the workflow commits it) and
   `reports/` for the date.
5. Report the run ids, times in New York time, and what happened, in plain words. If the README
   "Status" line is now out of date, offer to update it with the date and these facts.

Never print secret values, and do not re-run the workflow with `dry_run = false` without the
user's go-ahead: it sends a real email and records the report.
