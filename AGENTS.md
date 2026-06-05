# Documentation project instructions

## About this project

- This is the **nanocap** documentation site, built on [Mintlify](https://mintlify.com).
- Pages are MDX files with YAML frontmatter; navigation lives in `docs.json`.
- The product source lives one level up: the `nanocap/` Cargo workspace and the
  four end-to-end showcases (`nanocap-e2e-docker`, `nanocap-e2e-cdc`,
  `nanocap-e2e-risk`, `nanocap-e2e-mnist`). A sibling `flink-e2e-cdc/` runs the
  same CDC experiment on real Flink/Kafka/Iceberg for the Flink-vs-nanocap
  comparison (see `outputs/e2e-cdc-benchmark.md`).
- For Mintlify product knowledge (components, configuration, writing standards),
  install the Mintlify skill: `npx skills add https://mintlify.com/docs`.

## Terminology

- **Job** — a typed dataflow graph built with the `nanocap-api` DSL.
- **Operator** — a node in the graph (source, map, filter, key_by, aggregate, sink).
- **Coordinator** — the control-plane process; **worker daemon** — runs the
  dataflow per shard; **driver** — submits the job.
- **Control plane** (HTTP/JSON) vs. **data plane** (NNG + Cap'n Proto).
- Prefer "worker daemon" over "node" when referring to the process; "node" is
  the membership/registry term.

## Style preferences

- Active voice and second person ("you").
- Sentence case for headings; one idea per sentence.
- Code formatting for file names, commands, paths, crate names, and symbols.
- Bold for the rare UI element.

## Content boundaries — grounded, not aspirational

- **Document only what the showcases prove.** Every API in the guides is
  exercised by a passing end-to-end test. Before documenting a capability, check
  it against `nanocap/crates/nanocap-showcase-*` and the `nanocap-e2e-*`
  harnesses.
- **Tutorials are build-from-scratch.** Each tutorial constructs a showcase from
  an empty crate and marks "what you write vs. what the runtime manages."
  `tutorials/cdc-etl.mdx` is the fullest example of this arc. The `Concepts`
  section is the per-concept reference (Coordinator, Worker daemon, Job,
  Operators & state, the two planes).
- **Mark designed-but-unwired capabilities explicitly.** Event-time watermarks,
  checkpoint recovery, and multi-host clustering are designed and have plugin
  crates but are not exercised by the showcases. Each tutorial has a "Scope"
  section that states what it proves and what it doesn't — keep those honest.
- Don't document internal design docs (`../docs/nanocap/`) as user-facing
  product; they overstate maturity. Use them for background, verify against code.
