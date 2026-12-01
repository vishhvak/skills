# Depth

Do the task the way the best professional in its field would, and keep pushing until
that professional could learn something from the result. The task stays the same; its
material, instruments and judge change.

The prompt this axis comes from, as Felix Rieseberg wrote it:

> I want a deeper version of this task, not a bigger one. Before rewriting it: (1) say
> what a top professional in this field would do here that I'm not asking for; (2)
> name the rawest material they would start from instead of what has already been
> digested for me; (3) name the specific methods and tools they would use; (4) say
> what, other than you or me, would show the result is right. Then rewrite my prompt
> to ask for exactly that.

## Questions

Answer all four, then the pushes that fit.

1. **The professional's extra move.** What would a top professional in this field do
   here that the user is not asking for? Name the professional precisely: "a
   retention analyst at a subscription company", never "an expert".
2. **Raw over digested.** Write it as `digested → raw`: what the user handed over,
   then the source it was digested from. "The dashboard's churn rate → the
   subscription events table". If the raw source is out of reach, it goes under
   Prerequisites.
3. **Instruments.** The specific methods and tools, each passing the specificity
   test. You need not wait for the user to know them; name what the field uses.
4. **Outside judge.** What, other than the model or the user, shows the result is
   right. Prefer a check the model can run.

Pushes, included when the task has room for them:

- **Unreasonable target.** Where the task has a number, set the target well past what
  seems reasonable (a page that loads in 10 seconds: ask for 200 ms) and tell the
  model the target is reachable and it should keep going.
- **Challenge a belief.** Name one thing the task takes for granted and ask the model
  to try to reproduce it from the raw material. "We believe churn is an onboarding
  problem. Try to reproduce that from the raw data."
- **New knowledge.** Once the work is inside the raw material, ask for one thing
  nobody knew yet, with proof it holds on data the model has not seen.

## Worked example

Original prompt: *"Make our Q3 business review deck from the attached metrics
spreadsheet. Churn went up, so include a slide on that."*

1. A retention analyst would not report the churn number. They would split it into
   voluntary and involuntary (failed payment) churn, break it down by signup cohort,
   plan and acquisition channel, and say which segment moved.
2. Monthly churn rate in the spreadsheet → the subscription events table (signups,
   upgrades, cancellations, failed charges), product usage logs, cancellation survey
   text, support tickets.
3. DuckDB over the raw events; Kaplan-Meier retention curves per cohort; a Cox
   proportional hazards model on usage features; clustering of cancellation reasons.
4. The rebuilt Q3 churn rate reconciles with the dashboard to within 0.1 point; the
   hazard model, fit through Q2, predicts Q3 cancellations on that held-out quarter.

Rewrite:

```
Build the churn section of our Q3 business review from raw data, not the summary spreadsheet.

1. Load the subscription events table, product usage logs, cancellation survey text and support tickets into DuckDB. Rebuild the Q3 churn rate; it must match the dashboard to within 0.1 point. If it does not, find out why before going on.
2. Split churn into voluntary and involuntary (failed payment). Plot Kaplan-Meier retention curves by signup cohort, plan and acquisition channel, and say which segment moved this quarter.
3. We believe churn is an onboarding problem. Try to reproduce that from the raw data and report whether it holds.
4. Fit a Cox proportional hazards model on usage features. Find the earliest signal of cancellation we do not already track, at least 30 days ahead. Fit on data through Q2, predict Q3 cancellations, and report precision and recall on Q3.
5. Then make the slides: what changed, why, and what we should do about it. Every claim cites the query or chart behind it.
```

Prerequisites: read access to the events database, usage logs, the survey export and
the ticket export.
