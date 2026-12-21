---
status: accepted
date: 2026-08-08
decision-makers:
  - "nico"
consulted: []
informed:
  - "governor"
register:
  spec: 1
  slug: "the-orgs-tools-are-written-in-dart-unless-the-code-says-why-not"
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

# The org's tools are written in Dart unless the code says why not

## Context and Problem Statement

The org's code is Dart: the station, its packages, the house lints and the
tools around them. A tool written in another language is one more toolchain for
every machine and every agent that builds or reads it.

Nico, 2026-08-08, in conversation with the governor, in the same session that
moved containers off Docker: tools are written in Dart unless there is a
legitimate reason, and the reason is documented in the code.

## Decision Outcome

**D1 (Nico's ruling).** A tool the org writes is written in Dart.

**D2 (Nico's ruling).** A tool in another language documents, in its own code,
why Dart cannot do the job. For example, a transport written as a shell script
because macOS grants local-network access per binary, and the Dart VM lacks the
grant.

### Consequences

* Good, because one toolchain builds, lints and tests everything the org writes.
* Bad, because a small shell script is sometimes quicker to write; it now owes a
  stated reason.
