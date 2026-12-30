# Org-wide Agent Instructions

Install from the memento-engineering repository root: `ln -sfn "$PWD/org/AGENTS.md" ../AGENTS.md`

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this directory is

`engineering.memento/` is an **umbrella checkout of the `memento.engineering` org** (GitHub
`memento-engineering`, custom domain `memento.engineering`). It is **not itself a git repo** —
each subdirectory is an independent clone with its own remote, branch, `.beads/` tracker, and
`AGENTS.md`. There is nothing to commit, gitignore, or build at this level. Per-repo instructions
live in each repo's own `AGENTS.md`; **this file is the map between them + the invariants that hold
everywhere.**

## The bet

> **Apps are built in Flutter. Lenny drives and debugs the apps. Lenny files bugs as beads into the
> grid. The grid builds everything.**

The org is a long bet on Dart as a full-stack agentic platform. One substrate engine, two consumers,
a work-graph orchestrator that spawns coding agents, and a debugging harness that drives running
programs over the VM service.

## Repos & where to start

| Dir | Repo / remote | What it is | Read first |
|---|---|---|---|
| `genesis/` | `memento-engineering/genesis` (`main`) | **The substrate.** Framework-agnostic, bare-VM `Component`→`Element` keyed-reconcile engine (Flutter's element model and vocabulary extracted to pure Dart — but `Element` never implements `BuildContext`) + the layers on it (foundation diagnostics below the spine, perception, taxonomy, dialogue/A2UI wire, typesetting/TUI, consent, lint). The old `Seed`/`Branch`/`TreeContext` names survive only as deprecated typedefs — see `genesis/docs/component-element-migration.md`. Published to pub.dev. **Domain-free.** | `genesis/CLAUDE.md`, `genesis/docs/decisions/` |
| `the_grid/` | `memento-engineering/the_grid` (`m3-runtime`) | **The orchestrator.** Dart-native reactive replacement for Gas City (`gc`) over a beads work graph: observe bd mutations → diff → typed events → reconcile → **spawn a `claude` coding agent per ready bead** in a per-bead git worktree. | `the_grid/CLAUDE.md`, `the_grid/docs/PDR.md`, `the_grid/docs/decisions/` |
| `genesis-grid/` | `memento-engineering/genesis` (`main`) | **Not a product — a transient clone of `genesis`** used as the_grid's dogfood *workspace* (currently ~2 commits behind genesis). Its `.grid/worktrees/` hold the unlanded features the_grid's agents built during the live arm. Edit genesis in `genesis/`, never here. | (treat as read-only scratch) |
| `tgdog/` | local only, no remote | **the_grid's own state DB** (a "rig"): session/lifecycle beads land here so the *work source* stays pristine (A37). Its `CLAUDE.md`/`AGENTS.md` are still stock `bd init` stubs. | `tgdog/.beads/` |
| `.github/` | `memento-engineering/.github` (`main`) | Org GitHub Pages site (`index.html`, `CNAME` → memento.engineering, `lenny.svg` mark). | — |

**In-umbrella (relocated 2026-07-10):** `lenny` now lives at
`~/development/engineering.memento/lenny` (org `memento-engineering`; moved out of the old
`com.nicospencer` checkout — its `origin` was always `memento-engineering/lenny`). It is the
**testing/debugging
harness**: a stock "leonard" agent attaches to a running Dart/Flutter VM over `ext.exploration.*`,
perceives it as a tree, and drives it. It consumes genesis via `genesis_perception`, and it is the
debugger half of "lenny debugs the_grid." Its packages are prefixed `leonard_*` (see naming below).

## The dependency arc (the part you only get by reading across repos)

- **genesis is the shared substrate; consumers own their domains.** `lenny` (via `perception`) and
  `the_grid` (as the platform SDK / future render consumer) depend on genesis through
  **sibling-checkout path deps during dev, git refs/tags at stabilization** (genesis ADR-0001 D8).
  The arc is one-directional: genesis never imports a consumer.
- **the_grid uses genesis only at the surface/render edge, not in its engine** (the_grid A30/A31): its
  reactive core stays snapshot-diff + Riverpod + the gc-fidelity codec; genesis adoption is deferred
  to a future the_grid ADR-0005 (reserved, not yet written).
- **Three seams are shared or converging between lenny and the_grid:**
  - **`genesis_tmux`** — a zero-dep tmux client extracted *into genesis* (the_grid A34). `leonard_tmux`
    already depends on it; the_grid's planned `TmuxProvider` will. This is the precedent for how shared
    agent-harnessing primitives get named and homed.
  - **The `ext.exploration.*` VM-service protocol** — lenny defines it (the contract package; **shipped
    on disk as `leonard_contract`, though the_grid docs still call it `exploration_contract`** — confirm
    the name before path-dep'ing); the_grid *hosts* it (`grid_exploration`) so lenny can debug the_grid.
    Constants are currently **hand-duplicated and kept wire-compatible** until the contract is consumed as
    a path dep (`lenny-wisp-9h557`, in review).
  - **The inference/model-provider layer** — **lenny owns this and it's shipped** (`ModelProvider` +
    `DartanticModelProvider` over `dartantic_ai`, backends {SwiftInfer, Anthropic, OpenAI}; ADR-0003).
    the_grid does **not** call LLMs — it shells out to `claude`; its `RuntimeProvider` is process
    *transport*, not inference. If you touch the_grid's parked backend shim (`tg-xqq`): **consume lenny's
    provider / genesis's swift-infer loop (A39) — do not re-implement the swift-infer wire a third time.**

## Org-wide invariants (hold in every repo)

- **The decision register rule.** Every repo keeps `docs/decisions/` — the one decision register,
  spec-1 front matter, one file per decision. Record a placement, naming, seam, policy, or human
  ruling there **with the `decide` skill** the moment it is made, autonomous calls and human
  rulings alike — authorship lives in `decision-makers`, not in whether a record exists. The
  register is maintained only through its verbs (`lunar decisions index|search|lint|obsolete|
  update|vacate`, or the equivalent CLI in a repo without lunar composed): `obsolete` retires a
  decision entirely, `update` records an amendment while the target stays in force, `vacate`
  withdraws one after its successor lands. **Never hand-edit an entry's cached front matter**
  (`obsoleted-by`, `updated-by`, `status`) — those fields are written by the verb that earns them.
  The legacy per-repo "AI decision register" documents this rule used to describe are retired
  (2026-09-13, `org-2ra`): the register is the only decision system now, in every repo.
- **The "memento house set" (genesis ADR-0001 D7).** Dart `^3.11`, pub workspace + **melos** (scripts:
  `bootstrap`/`test`/`analyze`/`format`); **freezed** sealed unions + `json_serializable`; **exhaustive
  `switch` expressions** as house style; **Fakes, not mocks**; pure logic tested before IO is wired;
  doc comments on public API; no `print` in lib code; shared lints (`strict-casts`/`-inference`/
  `-raw-types`, `prefer_single_quotes`, `unawaited_futures`, `avoid_print`). Riverpod is a *consumer*
  choice — genesis's `tree` core is its own owner/sink (per-repo AGENTS.md gives the exact Riverpod
  flavor; they differ).
- **Terminology — non-negotiable:**
  - **"extension," never "plugin"** (genesis A21, the_grid A33) in memento code, docs, and names. The
    seam word is *extension* (the wire key is `extensions`). "Plugin" is reserved for third-party
    artifacts named that way by their own ecosystems (e.g. Flutter platform plugins). *(There is still
    residue — see ORG-REVIEW.md — do not add more.)*
  - **Persona vs package prefix.** The product/persona name is short and human; the pub package prefix
    is the formal name. `lenny` (persona) → `leonard_*` (packages). `genesis` (persona/repo) →
    `genesis_*` (pub names) but **unprefixed types** (`Component`/`Element`/`Perception`, never `Genesis*`).
    Don't expect a `lenny_*` or `Genesis*` symbol to exist.
  - **Package names are human faculties/crafts/achievements, never agent-nouns** (`typesetting`, not
    `etcher`). genesis is domain-free: `City`/`Rig`/`Agent`/`Order` are the_grid domain nouns and stay
    in the_grid.
- **Beads (`bd`) for all task tracking — and coexistence safety.** Each repo tracks work in a local
  Dolt-backed `.beads/` DB. `BD_JSON_ENVELOPE=1`; mutations via the **bd CLI only**, `--actor <name>`,
  **never SQL writes, never touch `.beads/hooks/`**. **Never call `bd show` from a re-query/controller
  path** (it writes `.beads/last-touched` and self-triggers the watcher). Crucially, **a live Gas City
  (`gc`) still runs and assumes a single writer per bead** — any experiment against live convergence
  traffic is strictly read-only; never reconcile or mutate beads gc owns.
- **A broken main takes only its fix.** Before you land anything, see that the required checks pass on
  main's newest commit. While one fails, nothing lands but the change that mends it, and that change
  goes first (`memento-engineering#nothing-lands-on-a-broken-main-but-its-fix`).
- **Landing a pull request by hand.** Read a repository's required checks, and whether it queues,
  from its rulesets (`gh api repos/<owner>/<repo>/rulesets`), never from memory: some of the org's
  repositories have a merge queue and some do not. `gh pr merge N --squash --auto` serves both. With
  no queue it merges as soon as the required checks are green. With one it enqueues, which is not
  merged: `autoMergeRequest` reads null once the pull request is in the queue, so read
  `mergeQueueEntry { state position }` through GraphQL, and take the merge commit only once the pull
  request reads MERGED. A failed `merge_group` run dequeues the pull request silently while its own
  checks stay green: find it with `gh run list --event merge_group`. A published branch that falls
  behind main takes main by a merge, never a rebase, so that its push is a fast-forward.

## Working with the owner

How the owner (Nico) works with agents. Each rule is a correction he gave more than once.

- **A question to the owner carries the full context.** A ratification or interview question gives
  the concrete types and values involved, the default and what names it, what the change means for
  his own station, what it does not cover, and the alternative that follows if he says no. List an
  entry's rules in plain words rather than summing them in a line; a thin question gets "I need
  you to start providing more information". Batch related entries into one question.
- **A ruling given in chat is executed by the agent.** When the owner says approve, ratify or
  unregister, the agent runs the command, writes the stamp and sets the status. It hands back only
  what it cannot do (a sudo prompt, a keychain or browser login) or a decision not yet made. Never
  hand him a command he has already ruled on.
- **Delegated agents are sized by seat, never by the session's model.** Set `model:` on every
  delegated agent. Mechanical fan-out and scans take the smaller tiers; judging and adversarial
  review take the middle tier; only a single hardest design call or the final synthesis warrants the
  flagship. The owner naming a model is a preference for one seat, not for the fleet. State the
  tiering in the launch message so he can redirect before the run spends.
- **A delegated agent names its own model.** A prompt that asks for a `Co-Authored-By` trailer says
  "naming your model", never a literal model name: copying the orchestrator's model into a
  subagent's commit misattributes it.
- **Vocabulary.** Say refine, refinement or triage for backlog work, never "groom". Say approve,
  approved or approval for the human gate on a deferred bead, never "bless". Say "decisions
  register" or "register" for `docs/decisions/`.
- **A ruling on how the owner works is not a station feature.** When the owner says how they work
  or what they may use, ask whether they want the station to do it automatically before filing a
  bead that does. On 2026-12-06 the owner had an always-on adversary lane removed that had been
  built from a remark about using such models adversarially: "I'll employ it when I feel like it."
- **Search before asserting absence.** Before telling the owner that a capability, convention, tool
  or library does not exist, search for it: the roster's bead stores (closed beads too), the
  registers, pub.dev's search API, and the web for language and framework conventions. Search by
  single distinctive tokens from several angles, and trust an empty result only once the search is
  shown to work: a wrong flag or a capped result reads exactly like no prior art. When something
  really is missing, say what was searched so the claim can be checked.
- **A failure is diagnosed by replaying it, not by a plausible cause.** When a launch, discovery or
  connection fails and the code runs a chain of probes (a resolver, a lookup, an HTTP probe), run
  that chain by hand one step at a time and report the first link that fails. Only then name an
  environmental cause such as an operating-system permission, a locked device or the network. An
  errno in a log plus a likely story is not a diagnosis.
- **The zsh traps.** Never name a zsh variable `path`: it is tied to `PATH`, and assigning it in a
  loop makes every later command unresolvable. zsh does not word-split an unquoted variable, so
  `set -- $var` yields one argument; pass explicit arguments to a function, or split with `${=var}`
  or `read -r a b <<<"$var"`.

## Working glossary — NOT yet ratified (the conflicts are real)

These words mean **different things in different repos**. Until Nico locks them in (this is itself a
decision worth recording in the register when it lands; see ORG-REVIEW.md for the proposed
resolution), assume nothing and check which repo you're in:

| Term | In lenny | In the_grid | Note |
|---|---|---|---|
| **agent** | the LLM **brain/driver** that attaches to a running VM and drives it (client; `leonard_agent`, never spawns a process) | an external **`claude` subprocess** the_grid spawns & supervises per bead (`grid_runtime`) | **Hard conflict — opposite roles.** |
| **host** | the server surface *inside the target* that registers `ext.exploration.*` (`leonard_flutter`/`leonard_host`) | same idea: `grid_exploration`'s `GridExplorationHost` (so lenny can debug the_grid) | Consistent — the cleanest shared term. |
| **orchestrator** | — (single-target harness) | the whole system: observes a work graph, spawns/supervises many agents | the_grid-only. |
| **session** | one ephemeral drive-loop instance (`LeonardSession`, in-memory) | a durable, crash-tracked **lifecycle bead** for a supervised subprocess | **Conflict.** |
| **rig** | — | an ownership partition of the work graph (id-prefix + `metadata.rig`); also a registered root checkout. Dogfood rig = `tgdog` | the_grid/gc domain noun. |
| **workspace** | — | a `.beads/` root the controller reads (`--workspace`) vs writes (`--state-workspace`) | distinct from a per-bead *worktree*. |
| **extension** | a namespaced unit of tools + observation + lifecycle under `ext.exploration.<ns>.*` | same | the org standard (replaces "plugin"). |

**`genesis_agent`? No.** It violates the naming rule (agent-noun) and the domain-free rule, and there
is no single seam under it ("agent" is two opposite things). The real shared seams are
`exploration_contract` (protocol) and `genesis_tmux` (process control). See ORG-REVIEW.md §overlap.

## Tech-debt review in progress

A thorough, read-only org review (redundancy, complexity, doc-drift, the lenny↔the_grid orchestration
overlap, the glossary, community-research inventory) plus a **drafted, ready-to-file bead backlog**
lives in **`ORG-REVIEW.md`** at this level. Findings were not filed as beads or acted on — Nico blesses
the backlog first.
