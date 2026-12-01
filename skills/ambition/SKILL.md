---
name: ambition
description: 'Rewrite a task or prompt into its ambitious version on one axis: depth (what a top professional would do, from raw material, with real instruments and an outside judge), altitude (the goal beyond the goal), or range (methods from other fields). Use when the user asks to go deeper, aim higher, be more ambitious, or bring in other fields, or wants a prompt rewritten so the work is expert-grade instead of the obvious version. To have the rewrite executed as well, use `ambitious`.'
metadata:
  trigger: Asked to go deeper, aim higher, be more ambitious, bring in other fields, or rewrite a prompt for expert-grade work
  source: 'https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/ (Felix Rieseberg, "How to be more ambitious: A tutorial for humans with models", 13 October 2026)'
---

# Ambition

A task as written is the user's best guess at how to get what they want. This skill
finds the more ambitious task behind it and rewrites the prompt to ask for exactly
that. The deliverable is the rewritten prompt, with the reasoning that produced it.

## The three axes

Each run works one axis. Speed (the same work, faster) needs no rewrite and is not
an axis here.

| Axis | The question | Reference |
|------|--------------|-----------|
| **Depth** | How would the best professional in this field do this exact task? | [references/depth.md](references/depth.md) |
| **Altitude** | What should be true after this task is done, and can the model own that instead? | [references/altitude.md](references/altitude.md) |
| **Range** | Which other fields would do this better, and what would they actually do? | [references/range.md](references/range.md) |

## The gates

Work these in order. **Compressing gate 2 into gate 3, writing the rewrite without
the answers on the page first, is the dominant failure mode.** A rewrite written that
way keeps the original task and dresses it in expert vocabulary.

### Gate 1: Pick one axis

First match wins:

1. The user named it: "deeper", "like an expert would" → depth; "the real goal",
   "higher level", "what is this for" → altitude; "other fields", "fresh angle",
   "who else" → range.
2. The task serves an outcome beyond itself: it recurs, it feeds a decision, or
   people will hold a meeting about its result → **altitude**.
3. The work persuades, teaches, or creates, and its own field's methods are the
   obvious ones → **range**.
4. Otherwise → **depth**. It keeps the task and raises the quality, so it is the
   safe default.

If the user asks for several axes, run the gates once per axis and deliver one
rewrite each. Merged axes make the task bigger, which is the opposite of the point.

**Criterion:** one axis named, with the rule that selected it.

### Gate 2: Answer the axis questions in writing

Read the axis reference and answer every question it lists. Each answer passes the
**specificity test** below. When the user attached or named the material the task
works on (a file, a dataset, a repository), inspect it before answering. Anything
else the rewrite needs goes in a bracketed placeholder and under Prerequisites.

**Criterion:** every question has a written answer, and every answer names something
concrete.

### Gate 3: Rewrite the prompt

Turn the answers into the prompt the user should have sent. Every answer from gate 2
appears in the rewrite as something the prompt asks for: a source to start from, an
instrument to use, a check to pass. Keep the user's own facts, constraints and
deadline.

**Criterion:** each gate-2 answer maps to a line of the rewrite, and the rewrite
names its outside judge.

### Gate 4: Deliver

In this order:

1. The gate-2 answers, short, one per question.
2. The rewritten prompt in one fenced block, ready to paste.
3. **Prerequisites:** the access, data, accounts, or machines the rewrite needs that
   the model does not have yet. Write "none" if there are none.

Run the rewrite yourself only when the user asked for the task to be done, not just
the prompt. Then the rewrite is your brief.

**Criterion:** all three parts present; the prompt block stands alone without the
answers above it.

## Rules for every axis

- **Specificity test.** A method, tool, source or check passes if someone could
  install it, run it, open it, or cite it. "Statistical analysis" fails; "Kaplan-Meier
  retention curves per signup cohort, in DuckDB over the raw events table" passes.
  "Industry best practices" fails; "the SEC 10-K's segment note" passes.
- **Instruments, not vocabulary.** Asked to act like a professional, a model switches
  its vocabulary and keeps its methods. The rewrite asks for the professional's
  artifacts (a database, a fitted model, a reproduction, a reconciliation), never
  their tone.
- **Outside judge.** Something other than the model or the user shows the result is
  right: a test suite, a held-out dataset, a benchmark, a reconciliation against the
  source of record, a backtest, a reproduction on a clean machine. Prefer one the
  model can run itself, so feedback is immediate. "Review your own work" and "I will
  check it" both fail.
- **Deeper, not bigger.** Depth and range keep the user's outcome and raise how well
  it is reached. Altitude raises the outcome itself, to exactly one outcome. More
  deliverables is scope, not ambition.
- **Do, not play.** When the rewrite borrows a professional, it asks for what they do
  (a short seller builds a bear case from filings and channel checks), never for
  writing in their voice.

## Don't / Do

| Don't | Do |
|-------|-----|
| "Act as a world-class data scientist" | "Load the events table into DuckDB and fit a survival model" |
| Start from the summary the user pasted | Name the raw source behind it and ask for that |
| "Double-check your work" | Name the test, dataset, or reconciliation that checks it |
| Add three more deliverables | Do the one deliverable from rawer material with better instruments |
| Accept "impossible" from the model | Set the hard target and tell the model it is reachable |
| Leave missing access implicit | List it under Prerequisites |
