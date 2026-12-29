# Filing for a grid station

Read this when the repository's beads are built by a grid station (lunar runs
one over the organization's repositories). The station reviews each bead before
it builds it, and holds any bead a finding holds.

## What the station adds

- **A validation plan, in metadata.** One shell command, run from the repository
  root by the station's validation and by its code review. It may run the
  repository's whole gate; that is its job.
  ```bash
  --metadata '{"validation_plan":"dart pub get --offline && tool/gate.sh"}'
  ```
  For one package in a workspace: `dart pub get && dart analyze && cd packages/<pkg> && dart test`.
  It runs under `sh -c` (bash 3.2 on macOS): avoid `<(…)`, and `#` inside `$(…)`.
  Before filing, run it as the station will: `sh -c "$plan"` from the worktree
  root, not in zsh and not one clause at a time.
- **Intake.** Before any model reads the bead, a deterministic check holds it
  unless it has a type the station builds, a description, acceptance criteria and
  a validation plan. Lint with `scripts/lint-bead.sh --grid`.
- **Merging.** The station merges its own work once the checks pass, and no check
  sees whether it looks right. Work whose design the owner has to approve is
  blocked by a `design` bead, which no station builds: see design-beads.md.
- **Approval.** The station builds a bead once it is approved: after its
  readiness review passes, the station stamps it itself. A bead filed open while
  the station runs can be picked up within minutes; file it deferred if it must
  wait.

## Filing from your own clone

A design session usually runs in a person's own clone. The station works in a
clone of its own and never reads or moves yours
(grid#a-substation-is-the-stations-own-clone-of-its-repository-and-a-persons-checkout-is-never-touched).

- **File where you are.** Both clones resolve to one bead store, so a bead filed
  with bd in your clone is in the station's store at once. There is nothing to
  push or sync, and nothing to file in the station's clone.
- **The station builds from `origin/main`.** It sees no uncommitted file, no
  unpushed commit and no branch of yours. A decision entry or
  code that the bead cites must be on `origin/main` before the bead is opened;
  until then keep the bead deferred, or put what it needs in the bead's own text.
  An approved design is never on `main`: it is under its tag, and the bead's own
  text carries what it needs from it (design-beads.md).
- **Read the code the station will read.** `git fetch`, and take every
  `path:line` from `origin/main`. Your clone may be behind.
- **A session with the owner designs, and the station builds.** The session
  prototypes and hands over; the station implements or finishes, unless the owner
  says the session builds it.
- **Opening a bead starts work.** While a design is being discussed, file its
  beads deferred, with the `draft` label and no date. Open them when the person
  says the design is settled, a blocker's dependency edge wired first.
- **A store that does not answer is not an empty store.** A repository's store
  may be served from another machine. If bd cannot reach it, or lists no beads
  where there should be some, say so and stop. Never run `bd init` to get past it.

## Writing the plan

- **Cover the consumers, not only the edited packages.** A change to a public
  API breaks the packages that call it, and a plan scoped to the edited packages
  stays green. Run each affected package's analyzer and whole test suite; where
  CI runs the analyzer at the repository root, run it there too. Narrow to named
  test files only when a whole suite will not fit, and say in the bead which
  suite was dropped.
- **Compare diffs three-dot:** `origin/main...HEAD`. A diff against `HEAD` is
  empty once the builder commits.
- **No exact file-set legs.** A leg asserting the diff equals a listed set of
  files fails whenever the build must touch one more test. Fence the negative
  space instead: nothing changed outside the named directories.
- **Anchor absence checks.** `! rg 'package:x/'` also matches a test that lists
  that string in its ban list; match the import line instead.
- **No branch commit SHAs.** The org squash-merges, so a commit on a
  dependency's branch never reaches main. Assert content (`test -f <path>`), or a
  commit already on main.
- **Do not grep accepted decision prose.** A builder may rightly record a new
  entry instead of editing an accepted one, and the grep then fails with no
  output. A failing plan with an empty log is a failing grep or test leg, not a
  crash.

## Rules the station enforces

- **Never put the gate in acceptance criteria.** "`tool/gate.sh` passes" becomes
  a build step that runs the whole gate, which the station forbids (the plan
  slot is the host's: one validation at a time). The gate goes in the validation
  plan only.
- **One change per bead.** The readiness review holds a bead that bundles
  independent changes.
- **Cite the decisions.** The spec review checks every touched path against the
  register and sends back a plan that misses a governing entry.

## Reading a hold

A held bead carries its reason in two places:
- its notes, when the refiner seat left it for the owner;
- the station's lane results, at `<station home>/attempts/<attempt>/<step path>/<incarnation>/result.json`,
  beside the lane's brief, `out.log` and `err.log` (find them with
  `grep -l <bead-id> -r attempts --include=result.json`). The station's records,
  its log and `status` cut a long rationale, ending it with `…[cut from N code
  points]`; `result.json` holds it whole.

A lane returns findings, each with a severity (BLOCKER, MAJOR, MINOR or NIT), a
place and a receipt, and a rationale; never a letter grade
(grid#no-lane-schema-record-or-line-carries-a-letter-grade). In readiness, the
intake is deterministic: it holds a bead with no type the station builds, no
description, no acceptance criteria or no validation plan. The critic holds a
bead on a BLOCKER or MAJOR (a load-bearing call left open, two changes in one, a
contradicted register entry), and a MINOR holds it for one round.

- Read the rationale for the divergence it names. "Two agents would differ on X"
  means decide X, in the design.
- A split: create the second bead first, rewrite the first to cover only its
  half, cross-reference the new id, and wire the dependency if one must land
  first. The two beads' acceptance criteria together must equal the original's.
- An edit to the description, design, acceptance or validation plan admits the
  bead again. Notes, labels and priority do not.
- When the two critics disagree, the hold binds. Fix it, or ask the owner whether
  the hold is wrong.
