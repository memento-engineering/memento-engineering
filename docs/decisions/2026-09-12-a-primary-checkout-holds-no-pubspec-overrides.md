---
status: accepted
date: 2026-09-12
decision-makers:
  - "nico"
  - "governor"
consulted: []
informed: []
register:
  spec: 1
  slug: "a-primary-checkout-holds-no-pubspec-overrides"
  surfaces:
    - "roster:AGENTS.md"
    - "roster:CLAUDE.md"
  obsoletes: []
  updates: []
  obsoleted-by: null
  updated-by: []
  bead: null
  legacy-id: null
---

# A primary checkout holds no pubspec_overrides.yaml

## Context and Problem Statement

A `pubspec_overrides.yaml` path-links a package to local checkouts of its
dependencies. In a primary checkout it makes that checkout lie as a control: it
resolves what a clean clone would not, and the station provisions its worktrees
from the primaries. On 2026-09-11 and 2026-09-12 such files were found in three
primaries in turn, and each time the governor asked before removing one.

Nico, 2026-09-12, in conversation with the governor: "this is the second time in
this session I've had to tell you to remove overrides". On 2026-11-12 he ruled
that dev-linking is not revived.

## Decision Outcome

**D1 (Nico's ruling).** A `pubspec_overrides.yaml` in a primary checkout is
removed on sight, without asking.

**D2 (the governor's application of D1, recorded 2026-12-21).** After removing
one, the agent restores a tracked `pubspec.lock` and runs `pub get` to prove
hosted resolution. A repository that does not resolve without the file gets a
bead for its missing constraints; the file is never kept to make resolution
pass. Finding one means sweeping every primary checkout for more. The owner may
amend D2 without touching D1.

### Consequences

* Good, because a primary resolves as a fresh clone does.
* Bad, because the rule binds only an agent that reads it until a check refuses
  the file at the station's mount.
