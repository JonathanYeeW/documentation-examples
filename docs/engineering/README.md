# Engineering

Documents that describe how we build things — architecture, implementation decisions, and the technical context an engineer needs to contribute effectively. These are the deepest-altitude documents in the company. They assume technical fluency and prioritize precision over accessibility.

## Audience

Engineers. A new engineer joining the team should be able to read the engineering docs and understand how the system works, why it was built that way, and where to make changes without breaking things.

PR descriptions are the exception. They are written for anyone who knows the product, so they use the product's language rather than the code's. See [`pr-descriptions/`](pr-descriptions/).

## Organization

Engineering examples are organized into seven subcategories:

| Subcategory | What It Covers |
|---|---|
| **[tickets/](tickets/)** | Scoped units of work — what needs to be built or fixed, and why |
| **[plans/](plans/)** | The sequence and scope of a multi-phase body of work, and where it currently stands |
| **[pr-descriptions/](pr-descriptions/)** | What a change set does for the user and why, written for anyone who knows the product |
| **[release-notes/](release-notes/)** | What went out in a tagged release, part by part, for the team tracing what shipped where |
| **[explorations/](explorations/)** | Technical investigations before committing to a solution |
| **[notebooks/](notebooks/)** | Records of hands-on operations — what was run, what came back, and what it settled |
| **[coding-standards/](coding-standards/)** | The rules for one concern in code, in every repo they apply to |

READMEs that live inside codebases are in [`readmes/repos/`](../readmes/repos/), and contributing guides are in [`readmes/contributing/`](../readmes/contributing/).

## Document Types

| Document | Purpose | Subcategory | Status |
|---|---|---|---|
| Ticket | A scoped unit of work — what a person can't do today, and what the product should do once it's resolved. Describes behavior, not the build. Titles follow conventional commit prefix pattern (`feat:`, `bug:`, `refactor:`, `build:`, etc.), all lowercase. | `tickets/` | ✅ `tkt_keep-the-spread-when-changing-bread.md`, `tkt_mark-a-spread-as-out.md`, `tkt_order-without-the-spread-list.md` |
| PR Description | What changed for the user and why, anchored in the customer journey, so anyone who knows the product can explain and defend the change without reading the code. | `pr-descriptions/` | ✅ `prd_artisan-spread-selection.md`, `prd_jelly-follows-bread-size.md`, `prd_restock-from-the-operator-screen.md` |
| Release Notes | What went out in one tagged release, part by part, with every change to each part. Written for the team, or an AI, tracing what shipped where. Posted as the GitHub release for the tag. | `release-notes/` | ✅ `rln_spread-choice-and-availability.md` |
| Exploration | Engineering investigation into a problem space — what's happening, why, and what the options are, before committing to a solution. | `explorations/` | ✅ `exp_spread-selection-reset.md` |
| Technical Design Doc (TDD) | Detailed technical plan for a complex system change — problem framing, approach, alternatives considered, and implementation design. | `explorations/` | — |
| Notebook | The record of one hands-on operation — provisioning, a migration, a live configuration change — written entry by entry as it happens. Typed entries (action, observation, decision, file), verbatim output, failures retained, and a resource register of what exists now. Covers one operation with a clear start and end, not one ticket and not one phase. | `notebooks/` | ✅ `nb_order-service-provisioning.md`, `nb_spread-registry-backfill.md` |
| Coding Standard | The rules for one concern in code, each with its reason, in every repo they apply to. Read as reference before writing or reviewing code, in any order. | `coding-standards/` | ✅ `std_spread-measurement.md` |
| Implementation Plan | The sequence and scope of a body of work — what's being built, in what order, what's in and out, and where it currently stands. Answers *what happens and in what order*, not *how each piece is shaped*. | `plans/` | ✅ `plan_spread-nutritional-backfill.md`, `plan_spread-registry-database-migration.md` |
