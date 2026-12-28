# Final Review Memos

A final review memo is what the person who gives the go reads at the final review, the meeting where they decide whether finished, proven work merges. It's written for them by whoever ran the work, once the proof is done. It says what changed and how each change was proven, what isn't proven and where it will be, the calls made since the walk, the checks only they can run, the small problems found along the way, and what the go does, so they can give it without reading the code or the plan.

Like a walk memo, it's for a reader switching in from other work, who may not have thought about this work since the plan walk. It builds their picture again, fast, before asking for anything.

## When to Write One

**Write one for every final review.** Its reader is the one person who gives the go.

- **Not a PR description.** A PR description says what a change did, for anyone who knows the product, and stays on the PR for whoever reads it later. A final review memo is for one reader, once, at the go, and holds what a PR description leaves out: how each change was proven, what isn't proven, the checks only they can run, and the small problems still to decide. See [`../../engineering/pr-descriptions/`](../../engineering/pr-descriptions/).
- **Not a walk memo.** A walk memo comes before anything is built and asks for approval, showing each change as Current and New, or several small fixes grouped. A final review memo comes after the proof and asks for the go: the changes were walked already, so each is a sentence and its proof. See [`../walk-memos/`](../walk-memos/).
- **Not release notes.** Release notes list what went out, after it went out. See [`../../engineering/release-notes/`](../../engineering/release-notes/).

## Conventions

### Structure

| Section | Holds |
|---|---|
| Title | `Final Review Memo — <ticket>: <subject>`, the subject as the walk memo had it |
| Title block | `Ticket`, `PR` and `Lands as`, on one line. Work that lands as several PRs lists them under `PRs`, in the order they merge |
| `## Context` | `Where this sits`, then `Terms` |
| `## Summary` | The problem, what the work does about it, then anything that differs from the walk |
| `## What Changed` | Each change, with its proof. Work that lands as several PRs has a `### <repository> (#N)` section per PR, in merge order |
| `## What Isn't Proven` | Each thing not proven, why, and where it'll be checked |
| `## The Calls I Made Since the Walk` | The calls standing, then a line each for the ones the reader would have no view on, under "These stand unless you change one." Left out with neither |
| `## Checks Only You Can Run` | Each, with how |
| `## Small Problems Found` | Each, with fix now, a ticket, or drop it |
| `## The Go` | What the go does, and how it's undone |
| `## What Worked, and What Didn't` | What the reader said didn't work, in their words. Always last |

### Context

**Context comes first,** as [`../walk-memos/README.md`](../walk-memos/README.md) Context says. Where this sits adds one bullet on what the go does, and, for work that lands as several PRs, one naming each repository and what it is. Terms follow the walk memo's rule, and always include what counts as proven here.

### Summary

**The Summary opens with the problem and what the work does about it,** a short paragraph each in plain words, under the labels **The problem.** and **What this does about it.**, so a reader coming back cold has the picture before any detail. It doesn't say whether the work is ready: a memo is written only once the proof is done. Then, under **What's different from what you approved:**, anything that differs, since that's what they'd most want to catch: a call changed, a change dropped, something not proven, a rule added. The changes themselves are in What Changed, under the names the walk memo gave them, not listed here.

### What Changed

**Each change is a sentence on what it does now and its proof.** Not a Current and New block: the reader saw each change at the walk.

**With several PRs,** each PR is a `### <repository> (#N)` section, in the order they merge, holding its changes by their walk memo names. A change that spans two PRs sits under the first to merge, and the other's section names it in a line.

- **A proof is what was run or read, on the final version, and what it showed,** with the figures. "Tested" isn't a proof.
- **A change that differs from what was walked says so first,** before its proof.

### What Isn't Proven

**Each line is what isn't proven, why it can't be yet, and where and when it will be.** Nothing proven goes here, and nothing here is hidden in a proof. With nothing unproven, the section says "Nothing."

### Calls

**Each call opens with the change block,** Today, Would be and Recommend, as [`../decision-memos/README.md`](../decision-memos/README.md) The Change says, with a sentence of why on Recommend and no exact wording, as [`../walk-memos/README.md`](../walk-memos/README.md) Questions and Calls says. They sit under "These stand unless you change one." Only calls made since the walk: the walk memo's are already decided. One the reader would have no view on, such as a ruling on a review finding, is a line after them. A call that changes what the reader approved is one, with Today as what they approved.

### Checks Only You Can Run

**Each is something the proof can't judge for the reader,** such as wording, taste or a device only they have, with how to run it: where to go, what to do, what to look for, and what the proof already showed so they don't repeat it.

### Small Problems Found

**Each is a problem found along the way that the work didn't set out to fix,** with **Recommend:** fix now, a ticket, or drop it, and why. That's not the change block, so Approve and Disapprove aren't its values. Fix now is for one that's small enough to fix in this pull request. It's made only once the reader says yes, and the proof is run again on the version with the fix, and the memo's proofs updated from it, before the go. A problem that breaks something the work promised isn't small: it's in What Isn't Proven, or the work isn't ready.

### The Go

**What the go does, in the reader's words:** what merges, when and where it reaches people, and how it's undone if it goes wrong, including anything that can't be. With several PRs, it names each repository and the order they merge.

### What Worked, and What Didn't

**As a walk memo's,** as [`../walk-memos/README.md`](../walk-memos/README.md) What Worked, and What Didn't says, with final review memos in place of walk memos.

### Writing Style

**As a walk memo's:** product language, the reader is "you", bold marks labels only, and no footnotes. Here the labels are also the Summary's three, each change's name under What Changed, Proof, and the title of each thing not proven, each check and each small problem, with its Recommend. Unlike product language elsewhere, what was run and what it showed stays in, since it's the proof, and so do the small problems found.

## Examples

| File | What It Covers |
|---|---|
| [`frm_warm-the-peanut-butter.md`](frm_warm-the-peanut-butter.md) | The final review of the walk memo's example. Three changes proven on a test machine, one thing not proven until the floor, a call changed since the walk and named in the Summary, two checks only the reader can run, and small problems with each of fix now and a ticket |
