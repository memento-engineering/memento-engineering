---
status: accepted
date: 2026-08-08
decision-makers:
  - "nico"
  - "governor"
consulted: []
informed: []
register:
  spec: 1
  slug: "container-workloads-on-macos-hosts-run-on-apples-runtime-never-on-docker"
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

# Container workloads on the org's macOS hosts run on Apple's runtime, never on Docker

## Context and Problem Statement

The org's macOS hosts also run the station, its agents and the owner's own
work. Docker Desktop's daemon held a large share of their memory
and CPU whether or not a container ran. Apple's `container` CLI runs OCI images
as light virtual machines and pulls the same images.

Nico, 2026-08-08, in conversation with the governor: stop using Docker and use
Apple containers, because Docker "eats too many resources". The first workloads
were a single-node Elasticsearch and a Kibana for observability.

## Decision Outcome

**D1 (Nico's ruling).** A containerized service the org runs on its macOS hosts
runs under Apple's `container` CLI. Docker is not started for new work.

**D2 (the governor's application of D1, recorded 2026-12-21).** A container runs
with its memory and CPU capped (`--memory`, `--cpus`), and is reached at its own
address as `container ls` lists it, not assumed published on localhost. The
owner may amend D2 without touching D1.

This entry does not rule the owner's Linux machine, where Apple's runtime does not
exist. grid's register rules the containers it runs there, on rootless podman
(grid#linux-ci-jobs-run-in-a-fresh-container-on-the-owners-linux-machine).

### Consequences

* Good, because the hosts keep their memory for agents and builds.
* Bad, because a tool that expects a Docker socket or `docker compose` does not
  work without a shim, so such a tool needs its own ruling before it is adopted.
