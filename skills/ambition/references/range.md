# Range

Bring fields to the task that it would not get at its surface: more fields than were
ever affordable when each meant hiring someone. The outcome stays the same; the
methods come from elsewhere.

## Questions

1. **Nouns to verbs.** Restate the deliverable as what it does, in verbs. A quarterly
   review is not "a deck": it is "getting busy people to believe a story about cause
   and effect, and to decide under uncertainty, in 30 minutes". (The trick is from
   Tom Kelley and Jonathan Littman, *The Art of Innovation*.) The verbs are what the
   fields get picked for.
2. **The obvious fields.** Name the one or two fields the task plainly belongs to.
   These are the baseline and do not count toward range.
3. **The crew.** The result has to be extraordinary, as if Earth depended on it: who
   would be in the room? Name three to five fields beyond the obvious ones, each
   picked for a verb from question 1 it serves better than the baseline does.
   Include at least one adversary, a red team whose job is to break the result.
4. **What each one does.** For every crew member, the method or artifact they would
   produce, passing the specificity test. "A short seller builds the bear case from
   the filings", never "write like a short seller".
5. **Outside judge.** What, other than the model or the user, shows the combined
   result is right. The adversary's findings count only when they point at something
   checkable.

When the model running the rewrite can use sub-agents, the rewrite can give each
crew member its own and ask for a synthesis that resolves their disagreements, rather
than stapling their outputs together.

## Worked example

Original prompt: *"Make our Q3 business review deck from the attached data."*

1. Get busy leaders to believe a story about cause and effect, and to decide under
   uncertainty, in 30 minutes.
2. Business analysis and slide design.
3. A journalist (believe a story), an editor (in 30 minutes), a short seller and a
   forensic accountant (adversaries: believe it only if it survives attack), a motion
   designer if the review is presented live.
4. The journalist finds the one-sentence story and checks every claim against a named
   source. The editor cuts to what a 30-minute audience can hold: one story, three
   decisions. The short seller writes the bear case against the story from the same
   data. The forensic accountant traces every headline number to its ledger entry and
   flags anything that moved because of an accounting choice rather than the
   business. The motion designer builds the one chart that changes over time.
5. Every headline number reconciles to the ledger; the bear case is answered on the
   slides or the story changes.

Rewrite:

```
Make our Q3 business review. Its job is to get busy leaders to believe a story about cause and effect and decide under uncertainty, in 30 minutes.

1. Find the one-sentence story in the data, the way a journalist would, and source every claim behind it.
2. Trace every headline number to its ledger entry, the way a forensic accountant would. Flag any number that moved because of an accounting choice rather than the business.
3. Write the bear case against the story from the same data, the way a short seller would. The deck answers each point of it, or the story changes.
4. Edit to what fits 30 minutes: one story, three decisions with arguments for and against, nothing else.
5. Build the one chart that should move on screen, and animate it.
```

Prerequisites: ledger access or a general-ledger export alongside the summary data.
