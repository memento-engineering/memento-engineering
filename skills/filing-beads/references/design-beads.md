# Design beads

Read this when the work needs a design somebody has to approve: how a thing
looks, moves, feels or is laid out, a visual language, an interaction. The rule is
`memento-engineering#work-whose-design-the-owner-approves-waits-on-a-design-bead`.

Most work needs none. Ask: could every check pass and the owner still reject the
result on sight? If yes, it needs a design bead, or an approved design to cite.

## Which type

| The question | Type |
|---|---|
| What should this look like, or how should it behave in the hand? | `design` |
| Which rule must later work follow? | `decision` |
| Is this possible, or what does it cost? | `spike` |
| Build what an approved design shows | `feature` or `task`, blocked by the design |

## Give the store the type, once

`bd types` lists the custom types a store has. `bd config set` replaces the whole
list, so read it first and keep what is there:

```bash
bd config get types.custom
bd config set types.custom "design"             # or "<what was there>,design"
```

## File one

```bash
bd create --actor <you> --type design --priority <0-4> \
  --title "<what will have a design, as a sentence>" \
  --body-file desc.md --acceptance "- [ ] The owner has approved <the artifact>"
bd dep add <build-bead> <design-bead> --actor <you>   # the build waits on it
```

- The description says what is to be designed, what binds it (register entries,
  the design language, sizes, platforms) and what is still open. Questions belong
  here.
- Leave it open while it is wanted. No station builds this type, so it needs no
  deferral. Defer it only when nobody should work on it yet.
- Wire the edge before the build bead is opened. File the build bead with it, or
  later, once the design says what there is to build.

## Work on one

A session with the owner designs and prototypes. A station implements or finishes
the work, unless the owner says the session builds it.

1. Make the branch `design/<bead-id>` in the bead's repository, in a worktree of
   its own, and put the document there with any prototype. It may have forks. Push
   it, and never merge it into `main`.
2. Name it on the bead:
   `bd update <id> --actor <you> --append-notes "Draft: <path> on the branch design/<id>"`.
3. Show it to the owner. Change the file, not the bead, until they approve it.
4. Record each ruling as it is given, in the owner's words, in the document and in
   the bead's notes.

## Approve one

Only the owner approves. When they have said so, in this order:

1. Tag the approved commit and push the tag. The tag has the branch's name, so
   write both in full in every push, fetch and delete:
   `git push origin <commit>:refs/tags/design/<id>`.
2. Write the document's path, the tag and the commit on the design bead.
3. Record in the register every rule of the design that later work must follow.
4. Give each bead that waits on the design what it needs (below), then close the
   design bead with the owner's words:

   ```bash
   bd close <id> --actor <you> --reason "Approved by the owner on <date>: <path> at refs/tags/design/<id>"
   ```

   Closing releases every bead blocked by it, and a station may start on one within
   minutes.
5. Remove the worktree. Once `git ls-remote origin refs/tags/design/<id>` shows the
   approved commit, delete the branch and its forks:
   `git push origin --delete refs/heads/design/<id>`.

- Never close one to tidy up, or because a draft exists. A design nobody wants
  any more: ask the owner, and first cut or close the beads that wait on it.
- An approved design that changes later is a new design bead, not a reopened one.
  It says what it replaces, and each open build bead's edge is moved to it.

**When the session builds and lands the work itself,** it files no build beads. The
design bead stays open until the work is merged, and its close reason names the
approval and the merge.

## What a build bead carries

- One change, blocked by the design bead: `bd dep add <build-bead> <design-bead>`.
  For a design in another repository's store the edge is
  `external:<substation>:<bead-id>`.
- **For now, everything it needs in its own text,** as any other bead, with the tag
  and the path of the design. A station reads `origin/main` and cannot read a
  design yet.
- Once the running station fetches designs (grid-9uhs) and lets such beads in
  (grid-07ud), a build bead can be thin: a title, the change in a sentence or two,
  the section of the design it builds, and the edge. Do not file thin ones before
  that: they are held.

## Work that only needs a look

A change that can be judged only once it runs, such as tuning by eye or a check
on real hardware, is not a design. File it deferred, and say in the description
what the owner has to look at.
