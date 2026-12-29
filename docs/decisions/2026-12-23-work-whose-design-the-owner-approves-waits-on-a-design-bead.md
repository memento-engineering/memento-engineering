---
status: accepted
date: 2026-12-23
decision-makers:
  - "nico"
consulted: []
informed: []
register:
  spec: 1
  slug: "work-whose-design-the-owner-approves-waits-on-a-design-bead"
  surfaces:
    - "skills/filing-beads/**"
    - "roster:AGENTS.md"
    - "roster:CLAUDE.md"
  obsoletes: []
  updates: []
  obsoleted-by: null
  updated-by:
    - a-design-lives-on-its-own-branch-and-under-a-tag-once-the-owner-approves-it
  bead: null
  legacy-id: null
---

# Work whose design the owner approves waits on a design bead

## Context and Problem Statement

A grid station builds every open bead of a type it drives and merges its own work once the checks pass. No check can tell whether a thing looks or feels right. When expression, the design system, joined a station on 2026-12-23, eight of its open beads were visual work, or needed the owner's eye or their hardware. Each had to be deferred by hand, and nothing in a bead said which work waits for a design.

A `decision` bead does not fit. It records a rule later work must follow; a design shows what one thing should be.

## Decision Outcome

Work whose design the owner has to approve waits on a bead of the type `design`. Nico ruled on 2026-12-23 that the type exists, that it is a linkable artifact and not required of all work, and that every repository follows one protocol for it.

1. A design bead states what is to be designed and what binds it, and links the result: a concept study, a mockup or a section of a document. The design itself is a file in the repository, not text in the bead.
2. Only the owner approves a design, and closing its bead is the approval. An agent may file one, draft the design and link it. It closes one only when the owner has said the design is approved, and the close reason says so.
3. A bead that builds what a design decides is blocked by the design bead. Its own text cites the approved file.
4. Work whose look, feel or shape nobody has to approve needs no design bead.
5. A design that also sets a rule later work must follow has that rule recorded in the register, as any other.
6. `design` is a custom type in bd, set in each store that uses it. No station is given it as a type to build.

The steps are in the `filing-beads` skill, `skills/filing-beads/references/design-beads.md`.

### Consequences

* Good, because a station leaves an open design bead alone, and the work blocked by it, with nobody deferring either by hand.
* Good, because approving a design is one act, and it releases the work that waited on it.
* Bad, because the edge is made by whoever files the work: a visual change filed with no design bead is still built and merged.
* Bad, because bd cannot tell who closes a bead. Rule 2 binds an agent that has read it.
* Bad, because each store has to be given the type once.

### Confirmation

On 2026-12-23, in a scratch store with the type set, bd 1.4.2 left a feature blocked by an open design bead out of `bd ready`, and listed it once that bead was closed. The grid's eligibility refuses a bead of any type outside its `driveableTypes`, which `design` is not in.
