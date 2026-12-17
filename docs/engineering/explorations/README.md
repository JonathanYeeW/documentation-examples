# Explorations

An exploration is the record of an investigation into one problem: what's happening, the evidence for it, and what to do about it. It's written before anything is built, by the person who looked into it, for whoever decides what happens next.

It ends in a finding, not a fix. The reader comes away knowing what was found, how far the investigation got, and what's recommended.

## When to Write One

**Write one when something is wrong or unclear, and nobody can say yet what to build.** Either the cause isn't known, or the approach is still open. When both are settled, a ticket is enough.

- **Not a ticket.** A ticket says what a person can't do today and what the product should do instead. An exploration says why it happens.
- **Not a [plan](../plans/).** A plan takes the approach as settled and orders the work. An exploration is what settles it.
- **Not a [postmortem](../../operations/).** A postmortem covers an incident that's over, with its timeline and what will stop it happening again. An exploration covers a question that's still open.
- **Not a [notebook](../notebooks/).** A notebook records an operation entry by entry, as it runs. An exploration is written up around what was found, not in the order it was found.
- **Not a technical design doc.** A design doc shapes one component, such as its signatures and data model. An exploration stops at what to change, and why.

## Conventions

- **The title block has `Ticket`, `Date`, `Explorer` and `Status`.** Status says how far the investigation got, such as "Complete — root cause identified, fix recommended".
- **Problem comes first, as the people affected see it,** with how many there are and how bad it is. No cause yet.
- **How the thing is meant to work comes before the evidence.** A flow block, then a short section per phase. A reader who doesn't know the normal path can't see where it breaks.
- **Evidence is grouped by where it came from,** such as support tickets, logs and source code. Each group says what it shows, with the numbers and log lines themselves.
- **A pattern that points the wrong way is explained, not left out.** The reader will notice it too.
- **Findings state the cause, who it affects and the fix, in that order.** The fix is a recommendation, at the level of what to change. How to build it is worked out when the ticket is picked up.
- **When the answer is a choice, Findings gives the options,** each with what it costs, and names the one recommended.

## Examples

| File | What It Covers |
|---|---|
| [`exp_spread-selection-reset.md`](exp_spread-selection-reset.md) | A bug traced to its cause. Three kinds of evidence that agree, a pattern in the reports that looks like a faulty spread and isn't, and one recommended fix rather than a choice of several |
