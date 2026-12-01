---
name: ambitious
description: 'Do the ambitious version of a task instead of the one as written: reduce it to first principles, raise it on one ambition axis (depth, altitude, or range), write the rewritten prompt as your own brief, then execute it to an outside judge. Use when the user asks to go deeper, aim higher, or be more ambitious and wants the work done, not just the prompt. To get only the rewritten prompt, use `ambition`.'
metadata:
  requires: 'ambition and first-principles, installed as sibling skills'
---

# Ambitious

Example. The user says "fix the flaky checkout test". As written, the task ends with
a retry decorator. First principles: the outcome is "checkout tests fail only when
checkout is broken", and the flake comes from two tests sharing one seeded cart.
The ambition axis is depth: a test engineer would run the test 200 times under
`--randomize`, bisect the shared state, and give each test its own fixture. The
brief says exactly that, with "200 consecutive green runs, randomized order" as the
outside judge. Then you do it, and the report opens with the 200/200 result.

This skill composes two others and adds execution. Their files are the source of
truth; read them at the gates that name them.

- `{baseDir}/../first-principles/SKILL.md`: outcome, constraints, rebuild from zero, the disappearing abstraction.
- `{baseDir}/../ambition/SKILL.md` and its `references/<axis>.md`: axis choice, axis questions, specificity test, outside judge.

If either file is missing, say `ambitious: degraded (<skill> not installed)` and
continue with the gates below.

Open a todo list with one entry per gate. **Writing the ambitious brief and then
executing the original task is the dominant failure mode.** Gate 6 exists to catch
it.

## Gate 1: First principles

Run first-principles gates 1 to 4 on the task: outcome, constraints and assumptions,
rebuild from zero, the principal's rewrite and the disappearing abstraction. Read
the material the task works on (files, data, repository) before answering.

**Criterion:** all four answers written, each constraint with its source.

## Gate 2: Axis

Choose one axis with ambition's gate 1 rules (first match wins). The outcome from
gate 1 often decides it: a recurring task or one that feeds a decision points to
altitude.

**Criterion:** one axis and the rule that selected it.

## Gate 3: Axis questions

Read `references/<axis>.md` from ambition and answer every question it lists. Each
answer passes the specificity test: someone could install it, run it, open it, or
cite it.

**Criterion:** every question answered with something concrete.

## Gate 4: Write the brief

Write the prompt the user should have sent. That prompt is now your brief. It
contains:

1. The outcome (gate 1).
2. The design: the change at the right layer, including the rewrite or abstraction from gate 1 when one qualified.
3. The raw sources, instruments, and methods from gate 3.
4. The outside judge: a test suite, benchmark, held-out data, reconciliation, or clean-machine reproduction that you can run yourself.
5. Scope: what is out, and the user's own facts, constraints, and deadline, kept verbatim.
6. Prerequisites: access, data, or machines you do not have yet, or "none".

Save it to `.agents/work/ambitious-<slug>.md` when the repository has `.agents/work/`,
and show it in chat as one fenced block. Then continue; this gate does not wait for
approval.

**Criterion:** every gate-1 and gate-3 answer maps to a line of the brief, and the
brief names its judge.

## Gate 5: Check scope and access

Ask the user once, with a recommendation and a concrete example of each option,
only when one of these holds:

- A prerequisite blocks the work and you cannot obtain it.
- The brief goes materially beyond the request: altitude raised the outcome, a public contract changes, stored data migrates, or work crosses into code the user did not point at.
- The brief needs an outward-facing or irreversible action (publishing, sending, deploying, deleting) that is not already authorized.

Otherwise proceed. A non-blocking missing prerequisite becomes a placeholder and a
line in the final report.

**Criterion:** either "proceeding, no gate-5 conditions" or one question asked.

## Gate 6: Execute the brief

1. Build or locate the outside judge first and run it, so it fails (or measures the baseline) before any change.
2. Work through the brief, one todo per brief line, removing before adding.
3. When the work shows a constraint was really an assumption, update the brief file, say what changed, and continue under the revised brief.
4. Run the judge until it passes, plus the repository's own checks.

**Criterion:** every brief line is done or explicitly deferred with a reason, and
the judge's actual output is on the page.

## Gate 7: Report

In this order:

1. The outcome reached and the judge's result, quoted from its output.
2. What the brief raised compared with the original task, in one or two lines.
3. What was deleted or made impossible (from first principles).
4. Deferred items, unmet prerequisites, and anything the judge could not cover.
5. The path to the brief file, if saved.

## Rules

Ambition's rules apply throughout: instruments rather than vocabulary, raw sources
rather than summaries, an outside judge, deeper rather than bigger, doing the
professional's work rather than adopting their voice.

| Don't | Do |
|-------|-----|
| Show the brief and stop | Show the brief and execute it in the same turn |
| Execute the original task after writing the brief | Tick each brief line in the todo list |
| Grade your own work | Run the judge named in the brief and quote it |
| Turn ambition into more deliverables | Do the one deliverable from rawer material with better instruments |
| Expand scope silently | Ask once at gate 5, then proceed |
