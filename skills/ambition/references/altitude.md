# Altitude

Rise from the task to the outcome it serves, and hand the model the outcome. A task
is the user's guess at a step toward something; altitude asks for the something.
"Fix this crash" becomes "keep the app crash-free".

Altitude fits work pursued for an outcome: it recurs, it feeds a decision, people
will meet about it. It fits creative work poorly; if the task is a creative piece,
go back to gate 1 and choose depth or range.

## Questions

1. **The goal beyond the goal.** Ask "and then what?" of the task until the answer is
   an outcome someone could measure, not an artifact. Stop at the first outcome that
   is still within the user's reach: "keep the app crash-free" is in reach, "go make
   money" is too high for today's models.
2. **The decisions.** Which decisions or actions does that outcome turn on? Name the
   most urgent few, each with the arguments for and against.
3. **A better mechanism.** The current task is one mechanism for reaching the
   outcome. Design a better one, then name how to prove it from the user's own
   history (a backtest: would it have caught past problems sooner?) and how to run it
   beside the current one for a period.
4. **What owning it takes.** What must the model be able to reach to pursue the
   outcome without the user feeding it task after task: data feeds, maps between
   systems, machines to reproduce on, permissions. These are the Prerequisites, and
   usually the real work of an altitude rewrite.

The outside judge on this axis is the outcome's own measure (crash-free session
rate, problems caught per quarter) plus the backtest from question 3.

## Rungs

Altitude climbs in rungs. The rewrite asks for the highest rung the Prerequisites
support today and names the next one. The business-review example from the source
post, one rung per row:

| Rung | The prompt asks |
|------|-----------------|
| Understand | "Here is all the data I can get. Tell me what changed this quarter, why, and what we should do about it." |
| Decide | "Work out which three decisions are most urgent given everything you've learned, and draft directions with arguments for and against." |
| Redesign | "The review exists so leadership catches problems early and moves money and people to the right places. Design a better way to do that than a quarterly deck, show from our own history that it would have caught things sooner, and run it beside the current one for a quarter." |

## Worked example

Original prompt: *"Fix this crash in the Windows build: [stack trace]."*

1. This crash stops → users stop hitting crashes → the app stays crash-free on every
   platform across releases. Measure: crash-free session rate per platform and
   release.
2. Which crash signatures to fix first, ranked by users affected; whether a release
   waits on a fix.
3. A standing loop instead of one fix per request: pull new crash reports daily,
   group them by signature, map each app version to its git commit, reproduce on the
   matching OS, fix with a regression test, and confirm the signature disappears in
   the next release. Backtest: run the ranking over the last three releases' reports
   and check it would have surfaced the crashes users reported.
4. Crash-reporter API access, a version-to-commit map, and Windows, macOS and Linux
   machines the model can run builds on.

Rewrite:

```
Your job is to keep the app crash-free on Windows, macOS and Linux, starting with the crash below, then continuing on your own.

1. Fix this crash: [stack trace]. Reproduce it on Windows from the matching commit first, add a regression test that fails before the fix and passes after.
2. Pull crash reports from [crash reporter] daily. Group them by signature, map each app version to its git commit, and rank signatures by users affected.
3. Work the ranking from the top: reproduce on the matching OS, fix with a regression test, and confirm the signature is gone from the next release's reports.
4. Before relying on the ranking, backtest it on the last three releases' reports: it should have surfaced the crashes users reported.
5. Report weekly: crash-free session rate per platform and release, what you fixed, and anything you could not reproduce.
```

Prerequisites: crash-reporter API access, a version-to-commit map (or release tags),
and build machines for all three platforms. Next rung once this runs: let the model
decide whether a release ships based on the crash data.
