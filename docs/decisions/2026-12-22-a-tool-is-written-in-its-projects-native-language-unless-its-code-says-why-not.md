---
status: accepted
date: 2026-12-22
decision-makers:
  - "nico"
consulted: []
informed:
  - "governor"
register:
  spec: 1
  slug: "a-tool-is-written-in-its-projects-native-language-unless-its-code-says-why-not"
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

# A tool is written in its project's native language unless its code says why not

## Context and Problem Statement

Agents reach for Python, or whatever scripting language is at hand, when they
need a tool. Each one is a further toolchain for every machine and every reader.

On 2026-08-08 Nico ruled that the org's tools are written in Dart unless there is
a legitimate reason, documented in the code. On 2026-12-22 Nico widened the ruling,
as the org may come to hold projects in other languages: "i think it should be
something like unless otherwise stated or using the native language of the
project", and "the goal is minimize context switching".

## Decision Outcome

**D1 (Nico's ruling).** A tool is written in the native language of the project it
belongs to. For most of the org's projects today that is Dart.

**D2 (Nico's ruling).** A tool in another language says in its own code why the
project's language cannot do the job. For example, a transport written as a shell
script because macOS grants local-network access per binary, and the Dart VM lacks
the grant.

**D3 (the governor's application of D1).** A short shell script that only runs other
programs, such as a build or CI step, is no tool in this sense. Once it parses,
decides or keeps state, it is one. The owner may amend D3 without touching D1 or D2.

### Consequences

* Good, because whoever reads a project reads its tools without changing language.
* Bad, because a script is sometimes quicker to write in another language.
* Scripts that predate this entry are not rewritten for it.
