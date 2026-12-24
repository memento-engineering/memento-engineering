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
  slug: "where-an-open-standard-does-the-job-we-use-it"
  surfaces:
    - "roster:AGENTS.md"
  obsoletes: []
  updates: []
  obsoleted-by: null
  updated-by: []
  bead: null
  legacy-id: null
---

# Where an open standard does the job, we use it

Without this entry a later change would take one vendor's format, protocol or schema, or make one of our own, and not say why no open standard does the job.

## Context and Problem Statement

The org builds with agents, forges, trackers and tools from many vendors, and
each brings formats of its own. Several times the org chose the open one:
`AGENTS.md` for agent instructions, JSON Schema for what a command prints,
JSON Patch in the grid's records. Nothing said that this is the rule, so each
choice was argued anew.

Nico asked on 2026-12-24 whether the org did not already have a decision to
always prefer open standards. It had none. Nico then approved this one.

## Decision Outcome

**Where an open standard or a vendor-neutral format does the job, we use it. A
vendor's own format needs a stated reason.**

1. This holds for what we write, store, exchange and publish: file formats,
   protocols, schemas, names and identifiers.
2. The reason is stated where the vendor's format is used: in the code, or in
   the decision that adopts it. "The vendor's tool reads only this" is a
   reason, for as long as it is true.
3. A format of our own is held to the same test. We make one only where no open
   standard does the job, and say so.

### Consequences

* Good, because a tool or a vendor can be replaced without rewriting what we
  have written.
* Good, because people and agents from outside already know the format.
* Bad, because an open standard may lag behind what one vendor offers.
* Neutral, because nothing that exists is rewritten for this entry alone. It
  changes when it is next touched, or when a decision says so.
