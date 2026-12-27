# Walk Memo — PBJ-463: warm the peanut butter before the first order

**Ticket:** PBJ-463 · **Lands as:** the machine's 4.2 update · **Size:** 3

## Context

**Where this sits**

- Each machine opens for orders at a time its operator sets, usually 7:00, and runs until close.
- Overnight the machine room cools, and so do the spread tubs inside the machine.
- Customers order on the order screen. Operators look after the machine from the operator screen on its back, which customers never see.
- This is the plan walk: you approve the plan before anything is built. You'll meet the work again at the final review, to give the go.

**Terms**

- **Operator:** the person looking after a machine during a shift. Not a customer.
- **Spread tub:** the container each spread is dispensed from, inside the machine.
- **Out today:** a spread whose tub has run empty. Customers see it but can't pick it.
- **Warm-up:** new with this ticket. The machine heats its peanut butter tubs before it opens.
- **Soft enough:** warm enough to spread without tearing the bread. For peanut butter that's about 24°C at the tub.
- **Plan:** the build's working document. The engineers read it at every step. It's long and written for them, and you don't need to read it.

## Summary

On cold mornings, the first sandwiches of the day come out torn. Peanut butter straight from a cold night is too stiff, and the spreader drags the bread with it. Last month operators threw out about one in five sandwiches made before 8:00 on the six coldest days, and customers waited for remakes. This ticket makes three changes:

1. **Warm before opening.** The machine warms its peanut butter before the opening time, so the first sandwich spreads like the hundredth.
2. **Customers see when it's ready.** If someone orders during warm-up, the order screen says when peanut butter will be ready instead of hiding it.
3. **Operators can see it and stop it.** The operator screen shows the warm-up, and an operator can end it early on a warm morning.

## Change 1: Warm before opening

The machine starts warming its peanut butter tubs 20 minutes before the opening time, and peanut butter is ready when the doors open.

```
Current:

  A cold morning; the machine opens at 7:00
  → The first order asks for peanut butter
  → The spread comes out stiff and tears the bread
  → The operator throws it out and remakes it

New:

  A cold morning; the machine opens at 7:00
  → At 6:40 the machine warms its peanut butter tubs           ← new
  → By 7:00 they're soft enough
  → The first order spreads cleanly
```

- Only peanut butter warms. Jelly is fine cold, and almond and sunflower butter are your question below.
- A tub that's already soft enough when warm-up would start is left alone, so a warm morning costs nothing.
- It lands in the machine's opening schedule, beside the opening time operators already set, because that's where an operator looks when the machine isn't doing what they expect at the start of the day.

## Change 2: Customers see when it's ready

A customer who orders during warm-up sees when peanut butter will be ready, and can pick another spread or wait.

```
Current:

  A cold morning; a customer orders at 6:50
  → The order screen shows "Opens at 7:00"

New:

  A cold morning; a customer orders at 6:50
  → The order screen shows "Opens at 7:00"
  → Peanut butter shows "Warming up · ready at 7:00"           ← new
  → They pick it, and the order starts at 7:00, or they pick another spread now
```

- A machine that opens early for a cafeteria rush shows the same thing, with its own ready time.
- If warm-up runs long, the ready time moves forward a minute at a time. It never shows a time that's already passed.
- It lands on the spread step of ordering, where a customer already sees a spread that's Out today, because that's where they'd notice one missing.

## Change 3: Operators can see it and stop it

An operator sees the warm-up on the operator screen, and can end it early.

```
Current:

  A cold morning; the operator arrives at 6:45
  → Operator screen → Spreads shows every tub as Ready

New:

  A cold morning; the operator arrives at 6:45
  → Operator screen → Spreads shows "Peanut butter · Warming, 12 min left"   ← new
  → On a warm morning, they tap Ready now and it ends            ← new
```

- Ready now is there for the operator who can see the spread is fine. It's never needed for the machine to open.
- It lands on the Spreads screen, next to the tub levels, because that's where an operator checks a spread before opening.

## Your Questions

**Should almond and sunflower butter warm too?**

- **Today:** nothing warms.
- **Would be:** peanut butter only, for now. Almond and sunflower butter tore on two of the six cold mornings, against all six for peanut butter.
- **Recommend:** Approve. Adding a spread later is one setting, once we've seen a cold month with peanut butter alone.
- **Answered at the walk:** "Peanut butter only is fine, let's see February."

**Is 20 minutes long enough?**

- **Today:** no warm-up.
- **Would be:** 20 minutes, which got a tub from 12°C to soft enough in the test kitchen.
- **Recommend:** Approve, with the length as a setting, so a colder machine room can be given more without a new update.

## The Calls I Made for You

These stand unless you change one.

1. **Warm-up uses the machine's own heater, not a new part.**
   - **Today:** the heater warms the toaster only.
   - **Would be:** it also warms the peanut butter tubs before opening, while the toaster is idle.
   - **Recommend:** Approve. A new heater would mean a visit to every machine; the existing one is idle at that hour.
2. **A machine that loses power during warm-up starts it again.**
   - **Today:** nothing restarts after a power cut but the toaster.
   - **Would be:** warm-up starts over from the beginning when power comes back.
   - **Recommend:** Approve. Restarting is simpler than picking up partway, and costs at most 20 minutes on a morning that's already gone wrong.
3. **Customers can order peanut butter during warm-up.**
   - **Today:** a spread that isn't ready is hidden.
   - **Would be:** it shows with its ready time and can be picked.
   - **Recommend:** Approve. Hiding it looks like the machine has run out, which is a different problem.

Settled before the walk, not asked again: peanut butter is the spread that tears, and the fix is warmth, not a slower spreader.

## What Worked, and What Didn't

The head of operations, at the walk, 3/18, reading it herself and saying what didn't work as she went. Nothing is asked; what she says is written here, and silence means it worked:

- "What's 'at temperature'? Say what it means for the bread." The term became **Soft enough**, defined by what it does.
- Change 3 started from a different morning than the others, so she couldn't compare the blocks. All three now start from the same cold morning.
- Everything else, nothing raised.
