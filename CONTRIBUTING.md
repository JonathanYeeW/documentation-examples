# Contributing to Documentation Examples

**Created:** 2026-09-07
**Applies to:** Every file in this collection
**Context:** The rules for adding an example, adding a document type, or changing one. Read this before creating a file here.

## Summary

This document covers what someone adding to the collection needs: what an example may reference, where a file goes, what it is named, how a new document type is introduced, how a change gets accepted, and how releases are numbered. What the examples themselves demonstrate, and which to read for a given task, is in [`README.md`](README.md).

## Audience

**Every reader of this collection is a stranger.** Usually an LLM session that has been pointed here and told to write a document of some type, occasionally a person deciding which type they need.

Neither arrives knowing the house style. That is the whole job of this collection — an example is read instead of a style guide, because a worked document communicates altitude, section order, and level of detail in a way a list of rules does not.

## Every Example Is PB&J

The PB&J Machine Company is the fictional setting for every example here: a team building the software for a magic peanut butter and jelly sandwich machine. Its domain is deliberately trivial — sandwiches, spreads, orders, shifts, operators, machines — so a reader's attention stays on the shape of the document rather than the business logic.

No example names a real project, a real repository, a real person, or a real customer. An example citing a real system stops reading as a shape and starts reading as that system's documentation, and the next session then has to judge which parts were general.

**Writing-style examples are the exception.** They live in each style's `examples/` folder, which git ignores, so each person keeps real ones from their own projects and none is published. The PB&J rule covers everything that is.

### The two settings

Examples that need a codebase are anchored to two fictional ones, so paths line up across files rather than each inventing its own.

**`pbj-api`** — a standalone Express backend.

**`pbj`** — a full pnpm monorepo: `packages/types` plus `apps/server`, `apps/mobile`, `apps/mcp-server`, `apps/cli`, and `apps/migrations`.

Neither exists. Read a repo name the way you read `SandwichProvider` — the shape is the point, the name is scaffolding.

## An Example Is the Template

There are no separate template files. The examples are what a new document is written against, and a template beside them is a second description of the same shape that drifts the first time one is edited.

A type with only one example is therefore doing double duty, which is why a type is worth a second example as soon as one exists that differs in a way the first cannot show — a different altitude, a different outcome, a structure the first had no reason to use.

## Naming

Files follow `{prefix}_{descriptive-name}.md`.

The prefix identifies the document type; the suffix describes the subject. A reader can tell what kind of document a file is without opening it. The prefix table in [`README.md`](README.md) is the register of recognized types, and a file whose prefix is not in it is either misnamed or a new type that skipped a step.

## Where a File Goes

`docs/` is organized into categories that mirror the layers of documentation in a software company. Inside a category, **a document type with a type README has its own directory, and one without sits flat in the category's**.

| Level | Holds |
|---|---|
| `docs/<category>/` | One category: its README, and the examples of any type that sits flat. The categories are listed in [`README.md`](README.md#organization) |
| `docs/<category>/<type>/` | One document type: a README describing the type, and every example of it |

**A flat type is described by its row in the category's README.** Postmortems are one: the examples are files in `docs/operations/`, beside that category's README. A flat type moves into a directory when it has a rule its examples can't show: someone writes its type README, and its files move in with it. Its row in the category's README then names the directory. Search every document for the type's name, in any capitals, and correct each other line that says where its files are or links to them. Lines that only mention the type stay. A new type starts with a directory.

**Writing styles are the exception.** They live in `writing-styles/`, outside `docs/`, each in its own directory, and belong to no category. No README lists them by filename, so a new one needs no row.

**A type directory is named for the type in plural**, not for the prefix — `notebooks/`, not `nb/`. The prefix is how a file is named; the directory is how a reader finds it. `wiki/` and `contributing/` are the two that aren't plural.

**Placing a file is a claim about which layer it belongs to.** A document that could sit in two categories belongs in the one whose audience it is written for, not the one whose subject it covers.

## What a Type README Holds

The README is the reason a type gets a directory rather than a row in a table. It carries what an example cannot show by being read: when to reach for this type, what separates it from its neighbours, and the conventions that hold across every instance of it.

Four sections, in this order:

| Section | Holds |
|---|---|
| Opening | What this document type is, in one or two paragraphs. No heading — it sits directly under the title |
| When to use one | The condition that makes this type the right choice, and the types it is most often confused with |
| Conventions | The rules that hold for every document of this type — structure, what goes in, what never does |
| Examples | A table naming each example and what it covers that the others do not |

`docs/engineering/notebooks/README.md` is the reference shape.

**The opening states what the type is, not what the directory contains.** A reader who has landed here already knows there are examples below.

**Conventions are rules, not description.** A convention a reader could have inferred from the example does not need stating; one they would get wrong without being told does.

**A type README is not a wiki README**, despite both sitting at the front of a directory. A wiki README fronts a directory of standards it does not own, so it routes and holds nothing — [`docs/readmes/wikis/README.md`](docs/readmes/wikis/README.md) is explicit that a rule lives in the child that proves it. A type README owns the standard for its type; its children are examples, and an example cannot state a rule. That inverts the constraint: here the rules go in the README, because there is nowhere below it for them to live.

**The category README is the wiki README of this collection.** `docs/<category>/README.md` routes to its types, whether they have a directory or sit flat, and describes what each covers. It does not carry the conventions of any type.

## Adding an Example to a Type That Exists

Four steps, in order. An example that is in its directory and missing from an index is one a reader doesn't find.

1. **Write the example**, against the type README if there is one and the examples already there, and get it accepted.
2. **Put it beside the other examples of its type**, in the type's directory, or in the category's when the type sits flat.
3. **Add it to the README beside it.** In a type README, that is a row in the Examples table, saying what it covers that the others do not. For a flat type, it is the filename, added to the type's row in the category's README.
4. **Add it to every other index row that names one of the others.** Some rows in a category's README and in [`README.md`](README.md) list a type's examples by filename, and some don't. Search every README for the filename of an example already there: each row it's in gets the new one too, except its own row in a type README's Examples table. A row that names no files stays as it is.

Then search for the new filename. It should be in every row the old one is in, except in the type README, where each has its own row. If it's missing from one, add it.

## Adding a New Type

Five steps, in order. The order matters — the example is what the other four describe.

1. **Write the example first.** A type with no worked instance is a shape nobody has tested. Write it in PB&J and get it accepted before anything else is created.
2. **Create the type directory** and move the example into it.
3. **Write the type README** against the accepted example.
4. **Add the prefix** to the table in [`README.md`](README.md).
5. **Add the type** to its category's README, filling in its planned row if it has one, and to its category's row in the table in [`README.md`](README.md#organization).

A type that stops at step 1 is an example without a home, and a type that starts at step 3 is a README describing a document nobody has written.

## Amending and Retiring

**When an example changes, the old version does not stay.** Update it in place. Why it changed lives in the session log or the ticket workspace that produced the change.

**A correction that only fixes one example gets made again.** When a review corrects something that would apply to any document of that type, the type README gets the rule and the other examples of that type get the fix. A flat type has no README to hold the rule. If its examples can't show it once they're fixed, this is when the type gets a README, and its directory.

**Retiring a type's only example means replacing it or retiring the type.** A type README with no example beside it describes a document nobody can read.

**Retiring a type means deleting its directory, or its files when it shares one, and removing its rows and every line that points to it.** A type left in place with a note saying it is superseded is a type some session will still read and follow.

## Review and Acceptance

**A change here is accepted by the maintainer, not merged on its own.** These examples are what every future document is written against, so a wrong shape propagates further than a wrong document.

**A substantial rewrite runs [`procedures/sop_document-review.md`](procedures/sop_document-review.md).** It gates on purpose and on the reference example before drafting, and on acceptance before folding corrections back. When the run is itself a change to this collection, such as its batch or the maintainer's own rewrite, its Phase 4 folds an accepted correction into the type; otherwise it writes it to the ledger, as a suggestion for the type it came from.

**Writing a document from scratch has no input document**, so the review SOP's Phase 2 writes a new file rather than editing one, and there is no original to compare against. Every other phase runs unchanged.

## Versions

The README names the current version. The pull request that makes a release changes it, and the merge is tagged `<major>.<minor>.<patch>`, with no `v`. Its GitHub release is titled with the version, and its notes are a line on what changed, not release notes, which are the company's. **Major** renames, moves or removes a file or folder in the repository that a reader may follow by path, such as a type's folder or prefix, a procedure or an example, or renumbers a procedure's phases, so a reader following an old path finds nothing. It's also a major to change where `local/` keeps things, and the release says how to move an install's copy. **Minor** adds an example, a type README or a procedure, or changes what one asks for, and moves nothing. **Patch** fixes what a real use showed wrong or unclear, and changes nothing a document asks for. A batch of suggestions is a minor, or a major if any of its changes is one.

## Commit Messages

Conventional commit prefixes, all lowercase — `feat:`, `bug:`, `refactor:`, `build:`, `docs:`. Changes here are `docs:`.
