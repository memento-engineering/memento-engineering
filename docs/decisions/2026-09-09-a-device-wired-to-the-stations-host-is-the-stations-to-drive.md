---
status: accepted
date: 2026-09-09
decision-makers:
  - "nico"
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
to the station's host are reachable from there.

On 2026-09-09 the governor filed a device pass for those two devices in the
shape kept for hardware the station cannot reach, in which the station prepares
the commands and the owner runs them. Nico's answer: "What? Why am I involved?"

## Decision Outcome

**D1.** A device pass on the station's host, or on a device
wired to it, is the station's to run. The owner is not asked to run it.

### Consequences

* Good, because "the station is the harness" holds for the devices it can reach.
* Bad, because a test reference that describes a manual device level for these
  devices now contradicts this entry and needs bringing in line.
