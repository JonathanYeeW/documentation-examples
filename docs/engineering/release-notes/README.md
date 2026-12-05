# Release Notes

Release notes are the record of what went out in one tagged release, and in which part of the product: the app, the server, the CLI, the MCP server. They're posted as the GitHub release for the tag, and read later by an engineer on the team, or an AI, tracing what shipped where: "which release fixed the jelly on large loaves", "what went out to the CLI since 1.3".

They're complete rather than selected. A change a customer never sees, like an SDK move or a new test suite, is in them, because a reader tracing a part needs every change to it. What's new for the people using the product is a different document, written from these.

## When to Write One

**Every tagged release gets one**, posted once its parts have gone out.

- **Not a PR description.** A PR description explains one change set, with its context and decisions. Release notes give each PR a line or two and link to it for the rest. See [`../pr-descriptions/`](../pr-descriptions/).
- **Not What's new.** What's new is written for the people using the product, and leaves out what they'd never see. Release notes are written for the team, and leave nothing out.

## Conventions

### Structure

| Section | Holds |
|---|---|
| Title | The version alone, exactly as tagged: `1.5.0`. Set on the release rather than in the body, which starts at What to know. GitHub's list of releases then reads as the list of versions, and what a release holds is in its body |
| `## What to know` | One paragraph, only what a reader needs even if they skip the parts below: a change to how the product is built or run, to how releases work, or something a person using it hits once. Left out when nothing qualifies, never written as "None" |
| `## <Part>` | One section per part that changed, in a fixed order. A part with no changes is left out |
| `## Docs & process` | Documentation and procedure changes |
| `## What went out` | A row for every part that could ship, with its build or deploy |

GitHub's generated list of pull requests goes under the body (`gh release create --generate-notes`), so the notes don't list them again.

### Bullets

- **One level, each starting with its type**: Feature, Fix, Chore, Test, in that order, taken from the PR title's conventional-commit prefix. Docs & process bullets carry no type.
- **One or two sentences, ending with the PR number.** The PR holds the rest.
- **Product language for whoever the change is for.** A feature is written for the customer or the operator who meets it, and a chore or a test for the engineer. No function, file or test names. A command or a doc path an engineer would use is fine.
- **A term with two meanings is defined in place**, in the bullet that first needs it.
- **A PR that changed several parts is listed under each**, saying what it did in that part.
- **Anything in What to know also appears in its part**, so a reader going part by part misses nothing.

### What Went Out

- **Every part that ships has a row, every time.** An unchanged one reads "Not released", so a missing row means something wasn't recorded, not that nothing changed. A part that never ships, like a tool run from a developer's own checkout, has no row; its changes are still in its section above.
- **Posted once, complete.** The notes are written before the release goes out and posted after every part has, with each build in What went out, and aren't edited afterwards. The table is where a build number is looked up.
- **Part names stay the same from release to release**, so a search across releases finds every change to one part.

## Examples

| File | What It Covers |
|---|---|
| `rln_spread-choice-and-availability.md` | A release across three parts of the `pbj` monorepo, plus docs. Customer and operator features, fixes, a chore and tests in one part; a server change shared by two PRs; What to know with an SDK move and a migration; an unchanged part in What went out as "Not released" |
