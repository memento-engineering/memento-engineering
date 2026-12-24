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

1. Draft the design as a file in the repository, where that repository keeps
   its designs, and land it as a draft on `main`: a station's clone sees nothing else.
2. Link it from the bead, by its path from the repository's root:
   `bd update <id> --append-notes "Draft: docs/concepts/<name>.html"`.
3. Show it to the owner. Change the file, not the bead, until they approve it.

## Approve one

Only the owner approves. When they have said so, close the bead with their word
and the artifact:

```bash
bd close <id> --actor <you> --reason "Approved by the owner on <date>: <path>"
```

Closing releases every bead blocked by it, and a station may start on one within
minutes. So before closing, give each blocked bead the approved file's path, and
rewrite whatever the design changed in its description and acceptance.

- Never close one to tidy up, or because a draft exists. A design nobody wants
  any more: ask the owner, and first cut or close the beads that wait on it.
- A design that also sets a rule for later work gets a register entry too.
- An approved design that changes later is a new design bead, not a reopened one.

## Work that only needs a look

A change that can be judged only once it runs, such as tuning by eye or a check
on real hardware, is not a design. File it deferred, and say in the description
what the owner has to look at.
