# Walk Memos

A walk memo is what the person who approves a plan reads at the plan walk, the meeting where they approve a body of work before anything is built. It's written for them, from the plan, by whoever runs the work, once the plan has been checked. It puts them in the moment, shows each change as they'd meet it and where it lands, and puts in front of them every question that's theirs and every call made for them, so they can approve without reading the plan.

The reader is switching in from other work. The memo's job is to build their picture of what's going on as fast as possible, with the fewest questions they'd have to ask. The plan stays the builders' working document, unchanged.

## When to Write One

**Write one for every plan walk.** Its reader is the one person who approves the plan.

- **Not a plan.** A plan is the builders' document, read at every step, and long. A walk memo is written from it, for the reader, and never in place of it: the plan is still what gets built. What only a builder needs stays in the plan.
- **Not a decision memo.** A decision memo puts separate proposals to a reader to approve or disapprove one by one, as a batch. A walk memo approves one body of work, and its questions and calls borrow the decision memo's change block. A walk with many questions still has a walk memo: it holds them all. See [`../decision-memos/`](../decision-memos/).
- **Not a PR description.** A PR description says what a change already did, for anyone who knows the product, and stays on the PR. A walk memo comes before anything is built, for the one person approving it, and carries their questions and the calls made for them. Its Context, Summary and change sections are modeled on the PR description's, not copied. See [`../../engineering/pr-descriptions/`](../../engineering/pr-descriptions/).
- **Not a final review memo.** That one is read at the end, once the work is proven, to give the go. See [`../final-review-memos/`](../final-review-memos/).

## Conventions

### Structure

| Section | Holds |
|---|---|
| Title | `Walk Memo — <ticket>: <subject>`, the subject in plain words, lowercase after the colon |
| Title block | `Ticket`, `Lands as` (the release or releases it ships in) and `Size` (the work's estimate, in the team's own unit), on one line |
| `## Context` | `Where this sits`, then `Terms` |
| `## Summary` | The problem as the reader meets it, then the changes, numbered |
| `## Change N: <name>` | One section per change in the Summary, in the same order and under the same name. A memo with one change has one section, `## Change: <name>`, and no list |
| `## Your Questions` | Each question that's the reader's to answer, unnumbered, titled as the question in bold. `## Your Question` with one; left out with none |
| `## The Calls I Made for You` | The calls standing, numbered, then one line on what was settled before the walk. Left out with no calls and nothing settled. With no calls, it holds only that line |
| `## What Worked, and What Didn't` | What the reader said didn't work, in their words. Always last |

Nothing else. The phases, the files, the commands and the proof steps are the plan's.

### Context

**Context comes first, before the problem.** A summary that opens on the change, before the reader knows what system they're in, doesn't put them in the moment.

- **Where this sits** is a few bullets on the system the change is in, as if the reader is arriving from other work: what it is, who does what in it, and where this meeting falls.
- **Terms** is a bullet per term, each a bold word and a one-line definition. A term earns a place when the memo uses it in a way the reader could misread, or when it's new with this work. Define a word by what it does for the reader, not by a measurement alone.

### Summary

**The Summary opens with the problem as the reader meets it, and a real case,** with how often or how much. The paragraph ends with `This ticket makes N changes:`, and a numbered list follows, each a bold name and one sentence with the reader, or the person using the product, as its subject. With one change, the paragraph ends on the problem, with no lead-in and no list, and the memo goes straight to `## Change: <name>`.

### Changes

**Each change is a PR description's change section,** as [`../../engineering/pr-descriptions/README.md`](../../engineering/pr-descriptions/README.md) Changes says: an opener, a Current and New block with the new lines marked `← new`, and bullets for what the reader would ask. Every Current and New block in the memo starts from the same situation where it can, so the reader compares them at a glance. A change that gathers several small fixes, none with a flow worth showing, may instead be a bold-labelled paragraph per fix, each ending with where it lands.

### Where It Lands

**Every change says where it lands, in plain words, and why there.** It's the change's last bullet, opening "It lands", not a section of its own, so it's read with the change it belongs to. In a change of grouped fixes, it's each fix's last sentence.

- **The place is named the way the reader would look for it:** a screen, a setting, a document they know. A file is named only when the reader works in the files themselves.
- **Why there is the reason the reader would look there,** or, when it lands somewhere they wouldn't look, the reason it had to. That second kind is the one the walk most needs to show.

### Questions and Calls

**Each question and each call opens with the change block,** Today, Would be and Recommend, as [`../decision-memos/README.md`](../decision-memos/README.md) The Change says. A reader who reads only the block can decide from it. A question that isn't yes or no is put so that Would be is the proposed answer, and a yes-or-no question is asked so that Approve answers yes.

- **Today says plainly what's true now,** including when nothing is: "nothing restarts it", never "n/a".

- **Your Questions holds only what's the reader's to answer.** How to answer goes in the message that hands them the memo, not in the memo.
- **The Calls I Made for You are the writer's own calls in the plan** that the reader would have a view on, each numbered and titled as the call, then its block. They open with "These stand unless you change one." A call the reader changes is reworked in the memo, and in the plan.
- **What was settled before the walk is one line** at the end of the calls, "Settled before the walk, not asked again:", so the reader sees it wasn't missed.

The change block here differs from The Change in three ways:

- **Recommend carries one sentence of why,** on its line, after Approve or Disapprove, since a walk memo has no Why section.
- **A question answered at the walk adds a bullet after Recommend,** **Answered at the walk:**, with the reader's words.
- **The exact wording isn't given,** since there are no footnotes. It's in the plan, or at a final review, the pull request.

### What Worked, and What Didn't

**The last section is the reader's own words on what didn't work for them in this memo.** It's how the next memo is written better for them.

- **Written during the meeting.** The section stays empty until the reader says something, and their words are added as they come. With nothing said by the meeting's end, it reads "Nothing raised", one line for the whole memo.
- **Never asked.** The reader says what doesn't work as they read, and silence means it worked. The memo doesn't tell them so.
- **Reworked at once.** When the reader says something doesn't work, the memo is changed straight away and handed back for a reread, and their words go in this section with what changed.
- **Read before writing the next one.** Before writing a walk memo, the writer reads this section in the three newest walk memos written for the same reader, or as many as there are (never the examples here), and writes the new one to suit, following what they said even where it departs from this type's order, such as "put where it lands first". Where two of them disagree, the newest holds. The memo doesn't say what it changed because of them.

### Writing Style

- **Product language,** as [`../../../writing-styles/product-language/ws_product-language.md`](../../../writing-styles/product-language/ws_product-language.md) describes it: the problem as the reader meets it, each change by what someone can now do, what they see.
- **The reader is "you".** The writer is "I" only in the calls' heading.
- **Bold marks labels only:** the title block's labels, `Where this sits` and `Terms`, each term, the change names in the Summary, each grouped fix's label, each question and call title, and Today, Would be, Recommend and Answered at the walk.
- **No footnotes.** Unlike a decision memo, the ticket is in the title block, and a past case the Summary cites may be named in the text.

## Examples

| File | What It Covers |
|---|---|
| [`wm_warm-the-peanut-butter.md`](wm_warm-the-peanut-butter.md) | Three changes for two kinds of reader on the screen, customer and operator, each block starting from the same cold morning. Two questions, one answered at the walk, three calls standing, and a What Worked section with two things reworked |
