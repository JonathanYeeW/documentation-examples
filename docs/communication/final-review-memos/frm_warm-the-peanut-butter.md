# Final Review Memo — PBJ-463: warm the peanut butter before the first order

**Ticket:** PBJ-463 · **PR:** #212 · **Lands as:** the machine's 4.2 update

## Context

**Where this sits**

- Each machine opens for orders at a time its operator sets, usually 7:00. Overnight the machine room cools, and so does the peanut butter, which then tears the bread.
- At the plan walk on 3/18 you approved three changes: the machine warms its peanut butter before opening, customers see when it's ready, and operators can see the warm-up and end it.
- They're built and proven. This is the final review: your go merges them, and they reach every machine in Monday's 4.2 update.

**Terms**

- **Warm-up:** the machine heats its peanut butter tubs before it opens.
- **Soft enough:** warm enough to spread without tearing the bread, about 24°C at the tub.
- **Test machine:** the machine in the test kitchen, set up like one on the floor.
- **Proven:** run on the test machine with the final version of the change, and seen to do what the walk said.
- **Not proven:** something the test machine can't show. Each says where it'll be checked instead.

## Summary

Everything you approved at the walk is built, and each change is proven on the test machine. One thing can't be proven until the first cold morning on the floor, and one call changed during the build: warm-up is 25 minutes, not 20. The changes, as approved:

1. **Warm before opening.** Proven.
2. **Customers see when it's ready.** Proven.
3. **Operators can see it and stop it.** Proven.

## What Changed

**1. Warm before opening**

The machine warms its peanut butter tubs before the opening time, and the first sandwich spreads cleanly.

- **Proof:** the test machine was chilled overnight to 11°C, colder than any floor machine last month. Warm-up started at 6:35 and the tubs were soft enough at 6:58. Twenty sandwiches from 7:00 came out whole.
- **Proof:** on a warm morning, with the tubs already soft enough, warm-up didn't start.

**2. Customers see when it's ready**

A customer ordering during warm-up sees "Warming up · ready at 7:00" beside peanut butter, and can pick it or another spread.

- **Proof:** an order placed at 6:50 with peanut butter started at 7:00. An order at 6:50 with almond butter started at 7:00 too, since the machine opens then either way.
- **Proof:** with warm-up held back on purpose, the ready time moved forward a minute at a time and never showed a time already passed.

**3. Operators can see it and stop it**

The Spreads screen shows "Peanut butter · Warming, 12 min left", and Ready now ends it.

- **Proof:** Ready now ended the warm-up at once, and the next order used the tub as it was.

## What Isn't Proven

- **A real cold morning on the floor.** The test machine was chilled, but a floor machine's room cools differently, and the order rush isn't the same. Checked the first morning under 10°C after the update: the operators' remake count before 8:00, against last month's.

## The Calls I Made Since the Walk

These stand unless you change one.

1. **Warm-up is 25 minutes, not 20.**
   - **Today:** you approved 20 minutes, as a setting.
   - **Would be:** 25 minutes by default. At 20, the chilled test machine reached soft enough three minutes after opening.
   - **Recommend:** Approve. It's still a setting, so a warmer room can be given less.

## Checks Only You Can Run

- **Whether "Warming up · ready at 7:00" reads right to a customer.** On the test machine's order screen before 7:00, or in the screenshots on the PR. Wording is yours to judge; the test only shows it appears.
- **Whether warmed peanut butter tastes right.** Order a peanut butter sandwich from the test machine at 7:00 tomorrow; it's chilled overnight again for you. The test shows the bread is whole, not how it tastes.

## Small Problems Found

1. **The handover doesn't say a warm-up was ended early.** The next operator can't tell whether Ready now was used.
   - **Recommend:** a ticket. It's a handover change, outside this work, and nothing breaks without it.
2. **The Spreads screen's timer jumps from 1 min left to Ready.** It never shows 0.
   - **Recommend:** fix now. One line, already in the PR.
3. **The warm-up setting's label says "Preheat".** Everywhere else it's "Warm-up".
   - **Recommend:** fix now. Also in the PR.

## The Go

Your go merges the change. It goes out in Monday's 4.2 update, and every machine warms on its next cold morning. If it misbehaves, setting warm-up to 0 minutes turns it off on any machine, without a new update.

## What Worked, and What Didn't

The head of operations, at the final review, 3/22, reading it herself. Nothing is asked; what she says is written here, and silence means it worked:

- "Put the call that changed in the Summary, I almost missed it." The Summary now says warm-up is 25 minutes, not 20.
- Everything else, nothing raised.
