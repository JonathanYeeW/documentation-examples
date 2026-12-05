## What to know

The app moves to Expo SDK 52, so building it now needs Xcode 16 or later. Run `pnpm --filter migrations migrate` before the server starts: a spread now saves whether it's out, and the server won't start without it.

## PB&J Mobile

- **Feature:** While ordering, a customer picks peanut, almond or sunflower butter after choosing their jelly, and sees which spreads are out before choosing rather than after confirming. (#47)
- **Feature:** Staff mark a spread as out, and back again, from the operator screen. Customers see it as "Out today" and can't pick it. (#49)
- **Feature:** An operator who refills a spread mid-shift marks it Restocked on the operator screen, and customers can pick it straight away. The next operator sees what was restocked in the shift handover. (#55)
- **Fix:** Going back to change the bread keeps the spread the customer already picked, instead of starting a sandwich with none. (#48)
- **Fix:** On sourdough and artisan loaf, the jelly is spread for the size of the slice, instead of about two and a half times too much. (#52)
- **Chore:** Moves to Expo SDK 52. (#54)
- **Test:** The ordering tests choose each spread, and try to pick one that's out. (#47, #49)

## Server

- **Feature:** When the spread list can't be reached, an order is checked against the machine's last copy and goes through, and staff can see which orders were checked that way. (#50)
- **Feature:** A spread saves whether it's out and when it was last restocked, so the operator screen and the CLI read the same answer. (#49, #55)

## CLI

- **Feature:** `pbj spreads` shows which spreads are out, and `pbj spreads restock <spread>` marks one refilled from the terminal. (#56)

## Docs & process

- The operator runbook covers marking a spread as out and restocking it. (#55)
- The postmortem for INC-2301, too much jelly on large loaves, is written up, with the fix it led to. (#53)

## What went out

| Part | |
|---|---|
| Server | Deployed 2026-03-08 |
| PB&J Mobile iPhone | 1.5.0 (212) |
| PB&J Mobile Android | 1.5.0 (212) |
| CLI | 1.5.0 on npm |
| MCP server | Not released |
