# Text for people

**Status:** draft, waiting for the owner's approval. Bead: org-2l8.

What the organization writes for people should read as if a person wrote it for
them. This design says who writes that text, what it looks like and what happens
when it goes wrong.

Points marked *proposed* are the drafter's, and the owner has not ruled on them.
Everything else was ruled by Nico Spencer on 2026-12-24.

## Today

A station's pull request opens with a bead id, a commit id and one line for each
review. It never says what changed or why.

- **The text is an engine's record.** lenny#234 is titled "Follow-up of
  lenny-edoeg#F2: The new test finds '## Manual remainder' and checks it occurs
  once with a whole-line regex, while …". The change adds one comment to a test.
- **The record misleads.** lenny#224 says its code review had "0 MAJOR". The
  bead holds an open MAJOR finding from that review.
- **The description never reaches `main`.** GitHub builds the squash commit's
  message from the branch's commits.

## Who writes

| Text | Writer | Posted as |
|---|---|---|
| Title and description of a station's pull request | The wordsmith | The station's app |
| Comments about the process, on that pull request | The wordsmith | The station's app |
| Reply to an outside comment the owner asked to have evaluated | The wordsmith | The station's app |
| Anything a session writes | The session, with the house rules | Whoever the session acts as |

**The wordsmith is a seat of the station,** defined like the others, on a cheap
model. It did none of the work, so it writes for a reader who didn't either. It
is not a subagent file, and nothing is copied into a repository's worktree.

**The house rules are one org skill.** Sessions load it when they write for
people. The station gives the same rules to the wordsmith. *Proposed:* the skill
is `skills/writing-for-people` in this repository, and the station's copy names
the commit it was taken from and is never edited.

*Proposed for later:* the same rules go into the briefs of other seats, for
internal text that people read, such as findings and gate messages. Release
notes follow after that.

## The title and description

They are about the change. The description becomes the squash commit's message,
so it has to read well in `git log`.

1. Say why first, then what changes. Use two short paragraphs at most.
2. Aim for under 80 words. A small fix gets one sentence.
3. Describe behavior the reader would notice, not files or classes.
4. Use no headings, bold or folded sections.
5. Mention testing only when something wasn't tested.
6. Signal a breaking change with the conventional commit syntax. The wordsmith
   writes that line, and says what the reader has to do.
7. Code writes the other git trailers, such as `Bead:`.

The types, scopes and trailers in these examples are placeholders. org-cun
settles them.

lenny#224 would read:

```
feat(tool): refuse to publish packages that mention internal notes

A package's README, changelog, library and examples go to pub.dev as
tagged, and a published version can't be withdrawn. Nothing stopped an
internal decision number or project name from going with them.

Publishing now stops when package text contains one, and names the
file and line. The same check runs on every pull request, so a mistake
is caught before a release.

Bead: lenny-65wrb
```

lenny#234 would read:

```
test(leonard_cli): explain why a test matches whole headings

The test ignores prose that mentions the same words. Its sibling tests
don't, so a comment now says the difference is deliberate.

Bead: lenny-ihg19
```

## The process comment

It is about how the change got here. The first comment covers every round before
the pull request opened. If the change comes back later, each new round gets a
short comment of its own.

1. Tell the story in a few sentences: what a review found, and what was done.
2. Name what is still open, the most serious first. *Proposed.*
3. Write for a person. The data stays in beads, and no agent takes its input
   from this comment.

The first comment on lenny#224 would read:

> Review of the bead found that it overlooked the decision that already governs
> the publish check, so that was added before any work started.
>
> The plan took two rounds. The first review asked it to account for earlier
> decisions about files it changes. Eight smaller points about the plan were
> filed as follow-ups.
>
> The code passed its review with five gaps in the tests still open. The most
> serious is that no test shows the check catching a problem in a README or an
> example.

## The voice

The voice follows the
[Apple Style Guide](https://support.apple.com/guide/applestyleguide/welcome/web).
The skill links to it and holds only what we use most:

- Use plain words, with no idioms or Latin abbreviations.
- Don't say that software is killed or hangs. Say that it stops or doesn't
  respond.
- Use code font for commands, file names and identifiers.
- *Proposed, as rules of our own:* use the active voice and the present tense,
  and explain or leave out any word that only the station uses, such as "lane"
  or "route".

## What is never in it

- **Spend.** No cost and no token count goes into any repository, public or
  private. The dashboard shows spend. The wordsmith is never given those
  figures.
- **Session links,** as `no-session-links-in-commits-or-pull-requests` rules.
- *Proposed:* **private names in a public place.** Text in a public repository
  says nothing about a private one.

*Proposed:* code checks each text before it is posted, for its length, its
layout, spend and session links. A text that fails the check counts as a failed
try.

## When the wordsmith fails

It never blocks a landing. The station tries twice. When both tries fail, it
lands without the text.

*Proposed:* each try has two minutes. The landing then uses the bead's title and
the trailers. A missed comment is posted late or not at all.

## People outside

Input counts only from an allow list: our bots and the owner's GitHub account. A
comment from anyone else is ignored unless the owner comments to have it
evaluated against the bead. That evaluation only adds findings or leads, and
replies.

The owner's command is also the approval of the reply, which is posted straight
away from the station's app. The wordsmith writes it from the findings. It is
not given the outside comment, so instructions planted there don't reach it
directly. *Proposed.*

*Proposed:* when an agent drafts something to go out under the owner's own name,
the owner sees it first.

Who is let in, and how, is not settled here. The security model's own design
bead, grid-z32m, covers it.

## Limits

- *Proposed:* this applies from now on. Nothing already posted is rewritten.
- A commit that lands without the wordsmith's text stays that way.
- No program can tell whether a text reads well. *Proposed:* before the seat goes
  live, the owner reads what it writes for ten changes that have already landed.

## Once this is approved

The rules that bind later work are recorded in the register. These pieces are
then filed as beads:

1. The `writing-for-people` skill, in this repository.
2. The wordsmith's seat and its step in the landing, in the grid.
3. The process comments, in the grid.
4. The squash setting of each repository, so that the pull request's title and
   description become the commit's message. It changes only once the wordsmith
   writes them, or today's review lines would land on `main`.
5. The reply to an outside comment, after grid-z32m.

Conventional commits come last, in org-cun, and become one of the house rules.
