---
status: accepted
date: 2026-12-24
decision-makers:
  - "Nico Spencer"
consulted: []
informed: []
register:
  spec: 1
  slug: "spend-never-goes-into-a-repository"
  surfaces:
    - "docs/design/text-for-people.md"
    - "roster:AGENTS.md"
    - "roster:docs/**"
  obsoletes: []
  updates: []
  obsoleted-by: null
  updated-by: []
  bead: "org-a0x"
  legacy-id: null
---

# Spend never goes into a repository

Without this entry a later change would write what our work costs into a commit, a pull request, a comment or a document.

## Context and Problem Statement

A station knows what each piece of work costs, and text about the work is
written by agents that may have seen those figures. A repository keeps what is
written into it, and a public one shows it to everyone.

Nico ruled on 2026-12-24: "do not leak spend in public repositories or really
any repo. the dashboard will show us that."

## Decision Outcome

**What our own work costs never goes into a repository, public or private.** No
amount of money and no count of tokens spent is written in a file, a commit
message, a pull request, an issue or a comment.

1. The dashboard shows spend. A text that needs to point to it says so, without
   the figure.
2. An agent that writes text for people is not given spend figures.
3. This is about our own spend. A product may still handle prices and token
   counts, and its documentation may explain them. The size of a prompt or a
   context, as a fact about a design, is not spend.

What is already in a repository is not rewritten for this entry alone.

### Consequences

* Good, because nobody has to judge whether one figure is safe to publish.
* Bad, because a decision made on cost can record only that cost was the reason.
* Bad, because figures written before this entry stay in git history.
