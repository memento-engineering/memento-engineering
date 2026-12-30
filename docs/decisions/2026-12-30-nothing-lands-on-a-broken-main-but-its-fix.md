---
status: accepted
date: 2026-12-30
decision-makers:
  - "Nico Spencer"
consulted: []
informed: []
register:
  spec: 1
  slug: "nothing-lands-on-a-broken-main-but-its-fix"
  surfaces:
    - "org/AGENTS.md"
    - "roster:AGENTS.md"
  obsoletes: []
  updates: []
  obsoleted-by: null
  updated-by: []
  bead: null
  legacy-id: null
---

# Nothing lands on a broken main but its fix

Without this entry: a later change would land or rework other work while a required check fails on main, and the fix would wait its turn.

## Context and Problem Statement

Two pull requests can each pass their checks and break main together, because each was tested
without the other. It happened in grid on 2026-12-30. For three hours every pull request opened
after it failed the same check, and the work behind them was sent back to be judged and reworked
for a failure that was not its own.

Nobody had said what happens to other work while main is broken, or that the fix may pass it.

## Decision Outcome

**While a required check fails on the newest commit of a repository's main branch, nothing lands
there but the fix.** Everything else waits. Nico Spencer ruled so on 2026-12-30.

**The fix goes first.** It lands before all other waiting work, whatever that work's priority or
place in line.

Work that waits for this reason is not at fault. It is not sent back, reviewed again or counted as
failed for the check that main fails. Once main passes, it takes the new main and is tested again.

This holds for a person, an agent that lands by hand and a station alike. A check that no ruleset
requires does not stop landings.

### Consequences

- Good, because a broken main is mended by one change and not worked around in many.
- Good, because no work is reworked for a failure it did not cause.
- Bad, because finished work waits when main breaks, however unrelated it is.
