# Coding Standards

A coding standard holds the rules for one concern in code, such as how amounts are measured or what happens when a call fails, in every repo it applies to. It's read as reference: a person or a session about to write or review code opens it, finds the rule that applies, and leaves.

What to copy from the example here is its shape, not its rules. The rules belong to a fictional company, and none of them applies to the code you're working on.

## When to Write One

**Write one when the same decision keeps coming up in code and should be answered the same way each time.** A choice made once, in one place, is a comment or a decision in the ticket.

- **Not an [SOP](../../llm/sops/).** An SOP is steps run in order. If a reader can start in the middle and still get the rule they need, it's a standard.
- **Not a [contributing doc](../../readmes/contributing/).** A contributing doc covers one repo or one collection. A standard holds in every repo its `Applies to` line names. A repo that departs from a standard says so, with the reason, in its own contributing doc.
- **Not a wiki README.** A [wiki README](../../readmes/wikis/) fronts a directory of standards and points to them. The rules live in the standards, apart from the few it shares between them.
- **Not a core product flow.** A [flow](../../product/core-product-flows/) says what happens at each step. A standard says what has to be true wherever it applies.
- **Not a second file for the same concern.** When a standard already covers it, the new rule goes in that one.

## The Frame

```
# <Concern>

Created, Updated      Dates, the same one twice in a new file.
Applies to            Which code the rules govern, such as one language or one kind of data,
                      and in which repos: all of them, or the ones named.
Context               The questions the file answers, and who should open it. If a reader
                      might have wanted another standard instead, names it.

Summary               The main rule, in two or three sentences.

At a Glance           One fenced block showing the whole standard: a diagram, or right and
                      wrong code.                                                (optional)

<One per group>       The rules, as bullets, with a heading for each related group. Code and
                      exceptions sit with the rule they belong to.

When It Goes Wrong    A table: what someone sees, and which broken rule or rules it
                      means.                                                     (optional)
```

## Conventions

### The File

- **A real standard has a plain name,** the fewest words that tell it from the files beside it, such as `measurement.md`. The `std_` prefix belongs to this collection, where it tells document types apart.
- **It goes where the project keeps its standards,** and is listed in that directory's README, or wherever the project points to its standards. The row links the file and names the main things it settles, as in the [wiki README examples](../../readmes/wikis/). A standard that isn't listed isn't found. When a project has no such place, where to put it is a question for whoever owns the project.
- **At a Glance is left out when there's no overall shape to show,** such as a file of three unrelated rules.
- **When It Goes Wrong lists only mistakes that raise no error,** since an error already says what's wrong. It's left out when there are none.

### The Rules

- **A rule is a bullet with a bold lead,** and the sentence after it says why. A rule with no reason gets argued again.
- **A rule says what has to be true, not how to build it,** unless building it another way would break the rule.
- **A number goes in when it's the rule,** such as what an amount is rounded to. One project's own setting, such as a server's address or a key, stays out.
- **An exception goes directly under the rule it bends,** with its own reason. The Summary and the other rules are worded so they don't deny it. It holds wherever the rule does; one repo's departure goes in that repo's contributing doc.
- **Wrong code shows one mistake.** `// Yes` and `// No` do the same job, and differ only in the rule they're about.
- **Every symptom traces to a rule in the file,** and is something a person could see.
- **Only settled rules go in.** An undecided one belongs in the ticket that will decide it.
- **Where a rule came from stays out:** the incident, the pull request, the earlier version. The exception is a directory whose own contributing doc asks each rule to name its source.

### Changing One

- **Code and data that follow the old rule are a ticket,** not part of the change to the standard. Open it before the standard changes, or tell whoever asked for the change that it's needed. When the rule is about stored data, such as its unit, the data and the code that reads it move before the standard changes. The ticket, or what you tell whoever asked, says to change the standard as soon as that's done. If the standard changes any earlier or later, new code misreads the data.
- **Change the rule in place and move `Updated`.** Nothing in the file mentions the old rule. The new one needs its own reason; when the change came without one, ask for it.
- **Follow the change through the whole file.** The same fact is often in the Summary, At a Glance, the code and the symptom table.
- **Then search every document the project keeps, including those in every repo the standard applies to,** for the unit, name or number that changed, and for other ways the rule could be worded. The page that lists the standard, other standards and contributing docs are the likely places. Each one that states the rule changes, and its `Updated` moves. A rule changed in one place and not the other gets followed both ways.
- **A departure and a record stay.** A repo that departs from the standard, or that it doesn't apply to, keeps its own rule, and only what it says about the standard changes. If the two now agree, the departure comes out. A record of something that happened, such as a postmortem, stays as it was.
- **Before changing a rule nobody follows, find out why.** A wrong rule changes. A rule nobody has read needs to be easier to find.
- **Retire a standard by deleting the file, its rows, and every line that points to it or still states its rules.** A standard left in place with a note is still followed. Search as for a change. Where a rule now lives somewhere else, it stays there, and those lines point to it instead. A repo that departed from the standard, or that it didn't apply to, keeps its own rule. Any mention of the standard there comes out, or names the one that replaced it. A record stays as it was.

## Examples

| File | What It Covers |
|---|---|
| [`std_spread-measurement.md`](std_spread-measurement.md) | The unit an amount of spread is stored in, when it's rounded, and how a screen shows it. Has every part: a diagram At a Glance, a right and wrong pair, an exception under the rule it bends, and a table of symptoms for mistakes that raise no error |
