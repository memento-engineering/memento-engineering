---
status: accepted
date: 2026-09-09
decision-makers:
  - "nico"
  - "governor"
consulted: []
informed: []
register:
  spec: 1
  slug: "a-device-wired-to-the-stations-host-is-the-stations-to-drive"
  surfaces:
    - "roster:AGENTS.md"
    - "roster:CLAUDE.md"
  obsoletes: []
  updates: []
  obsoleted-by: null
  updated-by: []
  bead: null
  legacy-id: null
---

# A device wired to the station's host is the station's to drive

## Context and Problem Statement

A device pass, such as a Bluetooth proof between an iPad and a Mac, can run
where the station's agent lane can reach the devices. The iPad and the Mac wired
to the station's host are reachable: the agent lane drives them through Leonard.

On 2026-09-09 the governor filed a device pass for those two devices in the
shape kept for hardware the station cannot reach, in which the station prepares
the commands and the owner runs them. Nico's answer: "What? Why am I involved?"

## Decision Outcome

**D1 (Nico's ruling).** A device pass on the station's host, or on a device
wired to it, is the station's to run. The owner is not asked to run it.

**D2 (the governor's application of D1, recorded 2026-12-21).** Such a pass runs
in the round's agent lane, which attaches its log; the governor reruns it at
harvest when needed and records the verdict. The only human touch a bead may
name is a one-time operating-system permission prompt, named explicitly. A bead
that hands a device pass to an operator is filed only for a device the host
cannot reach, such as a spare Android phone or a BlueZ machine. The owner may
amend D2 without touching D1.

### Consequences

* Good, because "the station is the harness" holds for the devices it can reach.
* Bad, because a test reference that describes a manual device level for these
  devices now contradicts this entry and needs bringing in line.
