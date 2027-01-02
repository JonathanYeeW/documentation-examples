# PR Descriptions

A PR description lets anyone who knows the product understand, by skimming, what changed for the user and why, without reading the code. The test is the whiteboard: after reading it, someone who wasn't there can explain the change and defend its decisions.

It sits on top of the diff, and the diff already says how. The description says what the user can do now that they couldn't before, and what they'll see.

The procedure for writing one — the questions, the draft, the cold read, the post — is [`procedures/sop_pr-description.md`](../../../procedures/sop_pr-description.md).

## When to Write One

**Every PR gets one.** Its reader is anyone at the company who knows the product: an engineer reviewing it, a product person, or someone reading it months later. Written for the least technical of them, it still works for the rest.

- **Not release notes.** Release notes give every PR in a release a line or two, part by part. A PR description explains one change set in full. See [`../release-notes/`](../release-notes/).
- **Not a ticket.** A ticket describes a problem before anyone has solved it. A PR description describes what the solution does.
- **Not a plan.** A plan orders work that hasn't happened. A PR description reports work that has.

## Conventions

### Structure

| Section | Holds |
|---|---|
| Title | `[TICKET-ID] type: summary`, conventional commit prefix, all lowercase. A PR covering several tickets drops the ID and is `type: summary`. So does a PR on a repository whose owner keeps ticket IDs out of its branches, commits, and PR titles and descriptions, such as a public one whose tickets are private, or a private one whose shared files name none of its owner's private work. Which repositories those are is the owner's to say, not the writer's guess. Where the writer can't tell, the title and title block are as on any other repository. The first heading repeats the title exactly |
| Title block | `Ticket` and `PR` on one line. A PR covering several tickets lists them all under `Tickets`. A PR on a repository that keeps ticket IDs out, as the Title row says, has no `Ticket` or `Tickets`, as in `**PR:** #53`. A stacked PR adds `Stack` to the line: its place and the PR it's based on, as in `**Ticket:** ENG-340 · **PR:** #53 · **Stack:** 2 of 3, on #52`, so a reviewer knows the diff starts where that PR ends. On a repository that keeps ticket IDs out, the line is `**PR:** #53 · **Stack:** 2 of 3, on #52` |
| `## Context` | Where this sits in the customer journey, then a term bank |
| `## Summary` | The problem as the user meets it, then a numbered list of the changes. A PR with one change has no list |
| `## Change N: <name>` | One section per change in the Summary, in the same order and under the same name. A PR with one change has one section, `## Change: <name>`, unnumbered |

Nothing else. A section that doesn't fit one of these belongs in the ticket workspace.

### Context

**Context comes before any change.** It is what the reader needs in their head to follow the rest, and nothing about the changes themselves.

- **Where this sits in the journey** is a bolded label and a few bullets: the screen, what the user is doing there, and how they got there. Every other section is read against it.
- **Terms** is a bolded label and a bullet per term, each a bold word and a one-line definition. A term earns a place when the description uses it in a way a product reader could misread, most often a word with two meanings. When two terms are easy to confuse, one example sentence saying they differ is worth more than a longer definition.
- **A screen is named as it's capitalised on screen**, everywhere in the description: "the Pick a spread screen", "Order Review". Lowercased inside a sentence, a screen whose name is a phrase reads as an action, and the reader has to stop to tell which it is.

### Summary

**The Summary opens with the problem, not the product.** One or two sentences on what a user couldn't do, or had to do the long way, as they'd describe it: "at the machine, every sandwich comes with peanut butter."

Then, when there's more than one change, `This PR makes N changes:` and a numbered list. Each item is a bolded name for what the user can now do, a dash, and one sentence with the user as its subject.

**A PR with one change has no list.** The Summary ends with the problem, and the description goes straight to the one Change section, titled `Change: <name>` with no number. A numbered list of one, or a `Change 1` with no `Change 2`, sends the reader looking for a second item.

**A PR that changes no product behaviour says so in its first Summary sentence**: a refactor, a migration, test coverage, comments, dead code, a rename. The problem it solves for the engineer follows. Where this sits in the journey is then one bullet, on where the code sits; Terms stay when a term needs one. The user in the current and new block is the engineer the change is for: the one reading the code for a refactor, the one running the suite for a test PR.

### Changes

**One section per numbered item**, titled `Change N: <the name from the Summary>`. A PR with one change has one section, `Change: <name>`, which names itself.

- **An opener of one or two sentences**, with the user as the subject, saying what they can do now.
- **A current and new block**: one fenced block, `Current:` and then `New:`, each a sequence of single actions starting from the same situation. Mark the line that's new with `← new`. The two blocks should differ only where the change is.
- **Bullets for what a reader would ask.** Each answers a question a product reader would actually raise: what happens when it collides with something already there, what the user sees at the edges, what stays the same. A bullet that answers a question nobody would ask comes out.

### Writing style

**A PR description can be written in any style in [`writing-styles/`](../../../writing-styles/)**, or in none. The procedure asks which. The conventions above hold either way; a style changes the wording, not the structure or what stays out.

### What stays out

**Anything a product reader wouldn't ask about.** The diff and the file list show an engineer where to look.

- Function, file and test names. The exception is a product whose user works in the files themselves, like a folder of documents: when the change is a file layout the user sees, its paths are what the user sees, and they belong in the current and new block.
- How it was tested. The checks run on the PR, and the reader can't act on them.
- Smaller changes that ride along on the branch. Whoever reads the code will find them.
- Dependencies on other tickets. They go on the ticket they affect.
- Screenshots, unless the author adds them.

## Examples

| File | What It Covers |
|---|---|
| [`prd_artisan-spread-selection.md`](prd_artisan-spread-selection.md) | Two changes to one flow, each with its own current and new block. Change 2's current block has no spread step at all, since Change 1 adds it, so "current" is the failure a user hits today |
| [`prd_jelly-follows-bread-size.md`](prd_jelly-follows-bread-size.md) | A fix with one change and nothing different on screen. The only visible difference is the sandwich, so the blocks show the outcome rather than a new step, and the Summary names the incident it closes. With one change, the Summary has no list and the one section is `Change:` with no number |
| [`prd_restock-from-the-operator-screen.md`](prd_restock-from-the-operator-screen.md) | A change for someone who isn't the customer. The journey is an operator's shift, and the term bank says who an operator is before anything else, because a reader would assume "user" means customer |

All three are PRs on the product's own repository, whose owner doesn't keep ticket IDs out, so each carries its ticket ID.
