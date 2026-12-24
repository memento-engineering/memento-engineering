---
status: accepted
date: 2026-12-24
decision-makers:
  - "nico"
consulted: []
informed:
  - "governor"
register:
  spec: 1
  slug: "a-repository-has-one-agent-instruction-file-and-it-is-agents-md"
  surfaces:
    - "AGENTS.md"
    - "roster:AGENTS.md"
    - "roster:CLAUDE.md"
  obsoletes:
    - "agent-instructions-have-one-source"
  updates: []
  obsoleted-by: null
  updated-by: []
  bead: null
  legacy-id: null
---

# A repository has one agent instruction file, and it is AGENTS.md

Without this entry a later change would add a `CLAUDE.md`, or another vendor's instruction file, beside `AGENTS.md`, or remove the `CLAUDE.md` files in an order that leaves agents without instructions.

## Context and Problem Statement

`agent-instructions-have-one-source` made `AGENTS.md` the one source of agent
instructions and kept a `CLAUDE.md` that imports it. Its reason was that Claude
Code read only `CLAUDE.md`. That is no longer true: from 2.1.277 Claude Code
reads `AGENTS.md` by itself. It was tried here on 2026-12-24 with 2.1.358, and a
repository with only an `AGENTS.md` had its instructions loaded.

A second file is one more place for content to grow. On 2026-12-24 one roster
repository still held a `CLAUDE.md` and an `AGENTS.md` that said different
things.

Nico ruled on 2026-12-24: "all of our repos should be using AGENTS.md and
should remove CLAUDE.md".

## Decision Outcome

1. **`AGENTS.md` is the only agent instruction file in a repository.** It is an
   open format that many agents read, as `memento-engineering#where-an-open-standard-does-the-job-we-use-it`
   asks for.
2. **No repository holds a `CLAUDE.md`,** or another vendor's instruction file,
   as an import, a symlink or a copy. What a removed file said that is still
   true moves into `AGENTS.md`.
3. **A generated block goes into `AGENTS.md`, once.** A tool that writes its
   block again replaces the one that is there.
4. **A `CLAUDE.md` in a folder goes before those in the repositories below
   it.** Claude Code reads no `AGENTS.md` while a `CLAUDE.md` stands in the
   working directory or in any folder above it, so the other order leaves an
   agent without its repository's instructions.

### Consequences

* Good, because there is one file to read, edit and review, for every agent.
* Good, because two files can no longer disagree.
* Bad, because a Claude Code older than 2.1.277 finds no instructions.
* Bad, because once no `CLAUDE.md` is left, Claude Code also reads each
  `AGENTS.md` in the folders above a repository. A station whose worktrees lie
  under its home has to keep the home's instructions from its builders.
* Neutral, because the audience rule of
  `memento-engineering#maintainer-and-user-docs-are-separate` stands, and
  `AGENTS.md` stays a maintainer document.
