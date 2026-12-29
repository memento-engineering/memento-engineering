---
status: accepted
date: 2026-12-29
decision-makers:
  - "nico"
consulted: []
informed: []
register:
  spec: 1
  slug: "a-design-lives-on-its-own-branch-and-under-a-tag-once-the-owner-approves-it"
  surfaces:
    - "skills/filing-beads/**"
    - "roster:AGENTS.md"
  obsoletes: []
  updates:
    - "work-whose-design-the-owner-approves-waits-on-a-design-bead"
  obsoleted-by: null
  updated-by: []
  bead: "org-3q7"
  legacy-id: null
---

# A design lives on its own branch, and under a tag once the owner approves it

Without this entry: land a design document on main, or keep its branch after the approval, so that the text a build bead cites can still change.

## Context and Problem Statement

memento-engineering#work-whose-design-the-owner-approves-waits-on-a-design-bead calls a design "a file in the repository", and the `filing-beads` skill told a session to land its draft on `main`. The owner ruled otherwise on 2026-12-24, on genesis-l71: "we don't land design documents on main. the bead should document that design branch." Seven designs then lived on branches that nobody closed, and no rule said what became of a branch once its design was approved, or how a bead that builds from it names it.

## Decision Outcome

Nico ruled on the points below on 2026-12-28, and approved the design that holds them on 2026-12-29 (grid-f2j7, at `refs/tags/design/grid-f2j7` of memento-engineering/grid).

1. A design lives on the branch `design/<bead-id>` of the repository whose store holds its bead, with whatever prototypes it needs. It is never landed on `main`.
2. When the owner approves it, the approved commit is tagged `design/<bead-id>`, and the design bead names the document's path and that commit. The branch and its forks are deleted once the remote holds the tag. The tag is not moved afterwards.
3. A bead that builds what the design decides names it by its dependency on the design bead.
4. Where build beads follow, closing the design bead is the approval. Where the design's own session builds and lands the work, the bead stays open until the work has landed, and its close reason names both the approval and the landing.
5. An approved design that changes is a new design bead, which says what it replaces.

This amends rules 1, 2 and 3 of the updated entry: the file is not on `main`, closing is the approval only where build beads follow, and the build bead names the design by its edge and not only by a path in its text. Its rules 4, 5 and 6 stand.

### Consequences

* Good, because the approved text cannot change under the beads that cite it.
* Good, because `main` holds what is built and the register's rules, and no drafts.
* Bad, because a tag and a branch share a name while both exist, so the short name alone means either.
* Bad, because an agent that sees only `main` cannot read a design. Until a station gives it to its agents (grid-9uhs), a build bead has to carry in its own text what it needs.
