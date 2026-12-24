---
status: accepted
date: 2026-12-24
decision-makers:
  - "Nico Spencer"
consulted: []
informed: []
register:
  spec: 1
  slug: "text-for-people-follows-one-set-of-house-rules-and-the-wordsmith-writes-it"
  surfaces:
    - "docs/design/text-for-people.md"
    - "roster:AGENTS.md"
  obsoletes: []
  updates: []
  obsoleted-by: null
  updated-by: []
  bead: "org-1xw"
  legacy-id: null
---

# Text for people follows one set of house rules, and the wordsmith writes it for a station

Without this entry a later change would post a station's own record as a pull request's text, or give a repository or a session writing rules of its own.

## Context and Problem Statement

A station's pull requests carried an engine's record: a bead id, a commit id and
one line for each review. They never said what changed or why. Commit messages,
issues and comments had no common voice, and each session wrote its own way.

Nico ruled on 2026-12-24 that everything a person reads first must be human
readable, and approved the design in `docs/design/text-for-people.md`.

## Decision Outcome

**Text for people is written for its reader, to one set of house rules.** That
covers pull requests, issues, comments, commit messages, release notes and
replies to contributors.

1. **One skill holds the house rules.** The voice follows the Apple Style Guide.
   Every other copy names the commit it was taken from and is never edited.
2. **The wordsmith writes for a station.** It is a seat like the others, on a
   cheap model, and did none of the work it describes. A session writes its own
   text, with the skill.
3. **A pull request's title and description are about the change.** They are
   brief, because they become the commit's message. Code writes the git
   trailers, except the one for a breaking change.
4. **The process goes in a comment,** after each round of review. It is written
   for a person. The data stays in beads, and no agent reads the comment as
   input.
5. **The wordsmith never blocks a landing.** After two failed tries the change
   lands without its text.
6. **A text under the owner's own name is shown to the owner first.** A station
   posts from its own app without asking. The owner's command to evaluate an
   outside comment is also the approval of the reply to it.

What is already posted is not rewritten for this entry.

### Consequences

* Good, because `git log` and a pull request say what changed and why.
* Good, because a change of voice or rule is made in one place.
* Bad, because each landing costs one more small model run.
* Bad, because no check can tell whether a text reads well. The owner's trial
  and a reader's complaint are the only tests of that.
* Bad, because a change that lands without the wordsmith's text keeps a bare
  commit message for good.
