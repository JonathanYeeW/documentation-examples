# Spread Measurement

**Created:** 2026-04-14
**Updated:** 2026-07-02
**Applies to:** any code that stores, calculates or shows an amount of spread, in any repo
**Context:** Which unit an amount of spread is in, when it's rounded, and how a screen shows it. Read before writing or reviewing code that handles an amount. The temperature a spread is applied at is in `tempering.md`.

## Summary

An amount of spread is stored and calculated in grams. It's converted to another unit and rounded only when a screen shows it, so every total and every machine works from the exact amount.

## At a Glance

```
Coming in                       Inside                  Going out

supplier's ounces ─────┐                              ┌─▶ machine: grams, unrounded
                       ├─▶ grams, unrounded ──────────┤
operator's tablespoons ┘   stored, added up, sent     └─▶ screen: converted, then rounded
          │                                                  │
          └─ converted where it enters                       └─ the only rounding there is
```

## The Stored Unit

- **Every amount is stored in grams.** A tablespoon of jelly weighs more than a tablespoon of peanut butter, so amounts in tablespoons can't be added up or compared across spreads.
  - **Exception: a delivery record also keeps the supplier's own figure, in ounces, beside the grams.** A disputed delivery is checked against the supplier's invoice, which is in ounces. Nothing is calculated from that figure.
- **An amount from outside is converted where it enters.** A supplier's ounces are converted by the code that receives the delivery, and an operator's tablespoons by the interface they're typed into. Code past that point never has to ask which unit it was given.
- **An amount's name ends in its unit,** as in `spreadGrams` or `deliveredOunces`. Both are plain numbers, so the name is the only thing that shows a mix-up.

## Rounding

- **An amount is rounded once, when it's shown.** Each earlier rounding adds its own error, and the errors add up with the size of the order. A total on a screen can therefore differ from the sum of the amounts shown above it, and that's correct.
- **A rounded amount is never saved or sent to a machine.** It would replace the exact amount, and every later total would carry the error. Saving a form leaves an amount nobody edited as it was.
- **Grams round to the nearest whole gram, and tablespoons to the nearest half.** An operator can't measure anything finer by hand.

```ts
// Yes: three applications of 10.4 g are 31.2 g, shown as "31 g"
const totalGrams = applications.reduce((sum, a) => sum + a.spreadGrams, 0);
return `${Math.round(totalGrams)} g`;

// No: each one is rounded to 10 first, so the same order shows "30 g"
const totalGrams = applications.reduce((sum, a) => sum + Math.round(a.spreadGrams), 0);
return `${totalGrams} g`;
```

## Display

- **The interface converts for display, not the server.** Each operator picks the unit they see, and the server doesn't know which.
- **A conversion to or from tablespoons uses that spread's own weight per tablespoon,** kept with its entry in the spread registry. Spreads differ, so one figure for all of them is wrong for most.
- **An amount on a screen always shows its unit.** A bare "2" could be grams or tablespoons.

## When It Goes Wrong

None of these raises an error, because a wrong amount is still a valid number.

| Symptom | What it means |
|---|---|
| A delivery shows about 28 times less spread than arrived | Ounces were saved as grams, without converting (an ounce is 28.35 g) |
| An order's total is further from what the machine dispensed the more sandwiches it has | Amounts were rounded before they were added up |
| Tablespoons look right for peanut butter and wrong for jelly | One weight per tablespoon is used for every spread |
| An amount changes when someone saves a form without editing it | The rounded amount on the screen was saved over the exact one |
