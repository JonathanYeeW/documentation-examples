<p align="center">
  <img src="assets/brand.png" alt="PB&J Machine Co." width="400" />
</p>

# PB&J Machine Company

A collection of example documents for a fictional software company — all written about the same product, across every layer of company documentation.

**Version:** 1.2.0

## Why This Exists

Most documentation guides tell you *what* to write. They don't show you. This repo is the "show you" part.

Every example is set in the same fictional company: a team building the software interface for a magic peanut butter and jelly sandwich machine. The subject matter is intentionally simple — you already know how a PB&J works. That way the focus stays on the writing, not the domain.

<p align="center">
  <img src="assets/pbj+machine.png" alt="The PB&J Machine" width="600" />
</p>

Each document demonstrates a different document type you'd find in a real software company: product visions, feature specs, technical explorations, and more. Same company, same product, different purposes and audiences.

## Naming Convention

Files follow the pattern `{prefix}_{descriptive-name}.md`.

The prefix is a short identifier for the document type. The suffix describes the specific topic. You can tell what kind of document you're looking at without opening it.

**Recognized document types:**

| Prefix | What It Is |
|---|---|
| `pv` | Product vision — why the company exists and where it's going |
| `qp` | Quarter plan — goal, requirements, stretch goals, and phased work order for a single quarter |
| `fsp` | Feature spec — the shape of one piece of work: function signatures, inputs and outputs, error handling, and edge cases. Zooms into how a single step gets built. Reach for one when the shape needs settling before code exists |
| `cpf` | Core product flow — the critical path through a system at any altitude |
| `exp` | Exploration — engineering investigation into a problem space |
| `wiki` | Wiki article — how a concept the product has works, and the decisions that shape it, in product language for a reader starting cold; no filenames |
| `pm` | Postmortem — what went wrong, why, and what we're doing about it |
| `tkt` | Ticket — scoped unit of work with acceptance criteria and implementation context |
| `sop` | Standard operating procedure — step-by-step procedure for an LLM to follow |
| `plg` | Plugin — an extension loaded at a fixed point in a session, either a standing constraint held for the whole session or a conditional procedure run when its trigger is met |
| `rdm-repo` | Repo README — entry point for a codebase; what it does, how to run it, how to contribute |
| `rdm-project` | Project README — LLM orientation doc for a project; what it is, where things live, current state |
| `rdm-wiki` | Wiki README — the front door of a documentation directory; what it governs, an index of its children, and the shared rules that belong to none of them |
| `ctb` | Contributing — architecture overview, dev setup, and testing guidelines for contributors. Applies to a documentation collection as well as a codebase |
| `prd` | PR description — what changed for the user and why, anchored in the customer journey, for anyone who knows the product |
| `rln` | Release notes — what went out in one tagged release, in which part, for the team or an AI tracing what shipped where. Complete, not selected |
| `plan` | Implementation plan — the sequence and scope of a body of work: what's being built, in what order, what's in and out, and where it currently stands. Answers *what happens and in what order*, not *how each piece is shaped*. The default document for any multi-step work |
| `nb` | Notebook — the record kept while executing a hands-on operation, written entry by entry as the work happens. Verbatim commands and output, retained failures, and a register of what now exists. Read afterward to reproduce a step or to extract a standard from what was settled |
| `std` | Coding standard — the rules for one concern in code, each with its reason, in every repo it applies to. Read as reference, in any order |
| `mtg` | Meeting notes — the record of one meeting, written from its transcript. What was discussed, decided, and left open, chaptered by thread, claiming no more than the recording supports |
| `dm` | Decision memo — proposed changes put to the person who decides them, each with the rule today, the rule it would become, and a recommendation, decided in one read. Identifiers and exact wording go in footnotes |
| `wm` | Walk memo — what the person approving a plan reads at the plan walk instead of the plan: context and terms, the problem, each change as current and new, or several small fixes grouped, with where it lands, their questions and the calls made for them. Ends with what didn't work for them, in their words |
| `frm` | Final review memo — what the person giving the go reads at the final review: what changed with its proof, what isn't proven, the calls since the walk, the checks only they can run, small problems found, and what the go does. Ends with what didn't work for them, in their words |
| `rs` | Reading summary — what's left after a batch of articles, posts or videos is read and talked through: one chapter per thing read, each with what it is and why it was read, what it says, and the reader's takeaway, in their words where they're quotable. Footnotes for sources, no outcomes list. Ends with what didn't work for them, in their words |
| `sa` | Self-assessment — quarterly or annual reflection on what happened, how the individual showed up, what they learned, and where they are heading. Written as a narrative rather than a list of accomplishments. |
| `cs` | Case study — one person's problem, how the product helped, and how it turned out, for a reader who doesn't use the product yet |
| `kb` | Knowledge base — how to do one setup task or configure one tool, for a developer doing it for the first time |
| `ws` | Writing style — how to write for one kind of reader, read before writing a document that uses it. Lives in `writing-styles/`, outside `docs/` |

## Organization

Examples are organized into categories that mirror the layers of documentation in a software company — from highest altitude to most operational. Inside a category, most document types have their own directory, holding a README that describes the type and every example of it. The rest sit flat in the category's directory, described by a row in its README.

READMEs are their own category because they are front-door documents rather than a layer — the thing they front decides the audience.

| Category | What It Covers | Examples |
|---|---|---|
| **[strategic/](docs/strategic/)** | Why we exist, where we're going | `pv_pbj-co.md`, `qp_pbj-co.md` |
| **[product/](docs/product/)** | What we're building and why | `fsp_artisan-spread-selection.md`, `cpf_sandwich-assembly.md`, `cpf_assembly-pipeline.md`, `wiki_order-lifecycle.md`, `wiki_quality-model.md` |
| **[engineering/](docs/engineering/)** | How we build it | See `engineering/` — organized into `tickets/`, `plans/`, `pr-descriptions/`, `release-notes/`, `explorations/`, `notebooks/`, `coding-standards/` |
| **[operations/](docs/operations/)** | How we run it | Postmortems, flat in `operations/` |
| **[communication/](docs/communication/)** | Status, alignment, reflection | See `communication/` — organized into `meeting-notes/`, `decision-memos/`, `walk-memos/`, `final-review-memos/`, `reading-summaries/` |
| **[marketing/](docs/marketing/)** | What the product does and why it matters, for people who don't use it yet | `cs_sandwich-emergency.md` |
| **[people/](docs/people/)** | Personal reflection and performance artifacts | `sa_pbj-co.md` |
| **[llm/](docs/llm/)** | SOPs and plugins — documents that tell an LLM how to act within a defined workflow | See `llm/` — organized into `sops/`, `plugins/` |
| **[readmes/](docs/readmes/)** | Front-door documents, organized by what they front — `repos/`, `contributing/`, `projects/`, `wikis/` | See `readmes/` |
| **[developer/](docs/developer/)** | Setup guides and how-to docs for working in a codebase | `kb_vscode-shell-command.md` |

Each category has its own README describing the audience, purpose, and full list of document types — including the ones that haven't been written yet.

## How to Use These

When you're about to write a document, find the matching example here. Read it to see how that document type works in practice — the structure, the altitude, the level of detail, and how it addresses its audience. Then write yours.

## Using It as a Package

An LLM session uses the collection as a package: a tool it calls by name, used on whatever project the document is for.

- **Words that start it:** `write a [type]`, such as `write a postmortem`. A type with a procedure of its own, such as a plan or a PR description, runs that procedure; any other reads its example and writes. Or a procedure's own trigger, as its Trigger section gives it.
- **The project it reads first:** before writing, a session reads the README of the project the document is for. What only that project needs goes in that project, never in an example here.
- **Suggestions** for how the collection should change wait in its own ledger, `local/ledger.md` at the collection's root, never in the ledger of the setup it's used from. `local/` is ignored here and is its own git repository with no remote. If it's missing, run `git init local` at the collection's root and make `local/ledger.md` with `# Ledger`, a line saying it holds suggestions for this collection, and `## Plugin suggestions`, the heading every ledger keeps. Each suggestion is one line under that heading, saying what happened, what should change, and whether the user corrected it, committed in `local/`. Whoever keeps that install works them in one batch, and sends a change back as a pull request.
- **Versions** are tagged as [`CONTRIBUTING.md`](CONTRIBUTING.md#versions) says.

## Contributing

This is an evolving collection. New examples get added as new document types are written. A type that shows "—" in its category's README has no example yet.

Adding an example, adding a document type, or changing one is governed by [`CONTRIBUTING.md`](CONTRIBUTING.md).
