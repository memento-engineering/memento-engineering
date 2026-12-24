---
status: accepted
date: 2026-12-23
decision-makers:
  - "nico"
consulted: []
informed: []
register:
  spec: 1
  slug: "a-tool-we-own-carries-its-own-instructions-and-a-skill-only-introduces-it"
  surfaces:
    - "roster:AGENTS.md"
    - "roster:CLAUDE.md"
    - "roster:skills/**/SKILL.md"
    - "roster:packages/*/extension/station_overlay/*/skills/*/SKILL.md"
    - "skills/**"
  obsoletes: []
  updates:
    - "a-station-explains-itself-through-prime-and-bounded-help"
  obsoleted-by: null
  updated-by: []
  bead: null
  legacy-id: null
---

# A tool we own carries its own instructions, and a skill or instruction file only introduces it

## Context and Problem Statement

How to operate, set up or configure a tool is written down in two kinds of place. One ships with the tool: its commands, its parameter list, what it prints, its `doctor`, its manual. The other is prose handed to agents: a skill, `AGENTS.md`, a register entry. The prose is a copy. Nothing fails when the tool changes and the copy does not, and a session pays for a pushed copy whether it needs it or not.

`memento-engineering#a-station-explains-itself-through-prime-and-bounded-help` settled this for a station's `prime` and `--help`, and for the instruction files beside them. It says nothing about our other tools, about `doctor`, error text or manuals, or about what a skill may hold. `memento-engineering#knowledge-lives-in-the-smallest-surface-that-can-enforce-it` says where a lesson lands, not how a tool teaches its use.

On 2026-12-23 Nico ruled on both, after asking why a record existed that only described code: instructions come from the tool first when the interface is ours, a skill or a line of agent instructions introduces the tool, and progressive disclosure is always required.

## Decision Outcome

**A tool we own carries its own operating instructions. A skill or an instruction file only introduces it.**

1. **The tool comes first.** For an interface we own, operational, infrastructure and configuration instructions live in the tool: its commands and parameters, their help, what a run prints, including the next step and the way out of a refusal, its `doctor`, and its manual. When an agent needs an instruction the tool does not give, the tool is changed.
2. **A skill or instruction file introduces.** For such a tool, a skill is thin: when to reach for the tool, and the command that says the rest. In `AGENTS.md` it is one line. Neither restates a parameter, a default, an exit code or a sequence of steps the tool can print.
3. **Longer prose has two uses.** A skill or instruction file may carry more for a tool we do not own, whose interface we cannot change, and for judgement no tool can hold, such as whether a thing is worth recording. A tool may print that judgement itself, as `decisions guide` does.
4. **Every layer discloses progressively.** Each says what it is for, gives what most readers need next, and names where the rest is. This holds for help, output, `doctor`, manuals, skills and instruction files alike. None opens with everything it knows.
5. **The register is not a manual.** An entry holds a rule later work must follow. How to run, install or configure something, and a description of what code does today, are not decisions and are not recorded as such.

This extends `a-station-explains-itself-through-prime-and-bounded-help`, which stays in force for a station's `prime` and `--help`.

Prose that breaks this rule today is not rewritten because of this entry. It moves into its tool when that tool or that prose is next changed.

### Consequences

* Good, because the instruction ships with the behaviour it describes, and one change can correct both.
* Good, because every reader gets the same instruction: a person, an agent with our skills and an agent without them.
* Good, because a session pays for an instruction when it asks for it.
* Bad, because putting an instruction into a tool costs a change and a release, where a line of prose costs a minute.
* Bad, because an agent has to know the tool exists. The one line or thin skill that introduces it has to be there, and has to fire.
* Bad, because no check tells a thin skill from a thick one. A reviewer has to.
