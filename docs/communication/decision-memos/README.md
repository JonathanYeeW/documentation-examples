# Decision Memos

A decision memo puts one or more proposed changes in front of the person who decides them, to be read and decided in one pass. Each change carries a recommendation, and the reader answers per change: approve or disapprove.

The reader skims. Most of the time they read only each change's opening block, the rule today, the rule it would become, and the pick, and decide from that. Everything below that block is there for the change they want to look into first. So the opening block has to stand alone, and the rest has to hold enough that a question the reader would have asked in conversation is already answered.

## When to Write One

**Write one when someone has to approve or disapprove proposals they didn't draft,** and would otherwise be walked through them one at a time.

- **Not meeting notes.** A meeting note records what was decided. A decision memo comes before the decision and asks for it.
- **Not a plan.** A plan orders a body of work. A decision memo asks whether each change should happen at all, and orders nothing.
- **Not a PR description.** A PR description says what a change already did. A decision memo's changes haven't been made.
- **Not a walk memo or a final review memo.** Those are read at a plan walk and a final review, about one body of work, however many questions it has. They borrow this type's change block. See [`../walk-memos/`](../walk-memos/) and [`../final-review-memos/`](../final-review-memos/).
- **Not a reading summary.** That one records what a reader took from a batch of reading. A change the reading turns up, put to them to decide, comes here, beside it. See [`../reading-summaries/`](../reading-summaries/).

## The Frame

```
Title           Decision Memo — <subject>, <date>

Summary         Prose, one paragraph. What the memo asks the reader to decide,
                and that nothing changes until they answer.

At a Glance     A table: #, Change, Pick. Nothing else.

N. <Change>     One section per change, titled as the change.
  The change      Today · Would be · Recommend. Bullets, each with its bold label.
  What happened   The real case that led to it.
  What it costs you   The cost to the reader if nothing changes.
  Why ...         Only when it applies: why the current rule exists, when the change
                  relaxes or removes something it requires, or is disapproved; or why
                  it was missed, when a rule was there and wasn't followed or no
                  longer fit.

References      Footnotes: identifiers, sources, and the exact wording of each change.
```

## Conventions

### Each Section Is Its Own Thing

- **No section repeats another.** The Summary says what the memo is for, At a Glance is the decision on one screen, and each change is its own case.
- **No metadata line.** For, From and Date add nothing the title and the Summary don't already say.
- **No instructions on how to answer, no count of what was set aside, and no list of what was already handled.** Those belong in the message that hands the reader the memo. The memo holds only what is up for decision.

### The Change

- **It stands alone.** A reader who reads nothing else in the section can decide from it.
- **Today and Would be are plain statements of the rule,** before and after. Never a literal diff of the wording. The exact wording goes in the change's footnote, so the reader can check what lands.
- **Recommend is the last bullet,** and its value is Approve or Disapprove. A memo that recommends approving everything has to have checked each change. Disapprove is a real pick, and its reasoning goes under Why the current rule exists.
- **One cause per change.** Two problems that share a fix are two changes. A second cause tucked into one change gets less explanation than the first, and it's approved without a question.

### What Happened

- **A real case, not a description of a kind of case.** What happened, where, and how often.
- **A chain of events is a summary bullet with plain sub-bullets.** The summary bullet states the outcome. Each sub-bullet is one step, written as a plain sentence. A fact that isn't part of a sequence stays a flat bullet.
- **What it costs is the cost to the reader,** not a description of how the system works.

### Writing for a Skimmer

- **Facts go in bullets.** The Summary is the only prose.
- **Bold marks labels only:** the section labels and Today, Would be and Recommend. Never the content under them.
- **A term gets a plain gloss the first time it appears in a change's sections,** in a clause, as in "the dispense nozzle, the tip every spread comes out of". A term the reader has to look up stops the read.
- **The reader is "you".**

### References

- **Identifiers never appear in the text.** Ticket and incident numbers, machine and file names, step numbers and dates of individual reports go in footnotes, gathered under References at the end.
- **Each change's footnote holds its exact wording:** the step it lands in, the line it replaces and the line that replaces it.
- **Footnotes are numbered in the order they first appear.**

## Examples

| File | What It Covers |
|---|---|
| [`dm_end-of-shift-cleaning.md`](dm_end-of-shift-cleaning.md) | Four changes to a cleaning procedure, from operators' incident notes. Shows both kinds of Why, a chain of events as sub-bullets beside a flat What happened, a gloss at first use, and a change recommended for disapproval |
