# agent-ready-data

A local lakehouse built to answer one question: **when an agent reads a column, can it tell that the column was revised last night?**

Today it cannot. A human analyst reading a dashboard applies a reflex the agent does not have — *hang on, is this figure current?* — and that reflex is doing more work than most data platforms admit. This project builds the reference architecture from two companion diagrams (a data pipeline, and a retrieval/context-assembly layer on top of it), on real public data, then measures how badly that missing reflex bites.

Everything runs locally, on Docker. Nothing costs money. See [Running Locally](Running-Locally) to try it yourself.

```bash
make venv && make up && make pipeline
```

## The one-paragraph version

Two real datasets — FTC Do-Not-Call complaints and UCI Bank Marketing telemarketing attempts — stream through Redpanda into an Iceberg lakehouse partitioned by **event time**, not delivery time. dbt reads that lakehouse directly, enforces contracts on it, and checks its freshness. A small governance catalog compiles dbt's own artifacts into tables an agent-facing tool can query live. A hybrid retrieval layer (vector + keyword + graph, fused by RRF) turns those governance facts into `FILTER` logic that drops or annotates context whose backing data has gone stale — live, at assembly time, not baked into anything at index time. The whole thing is provably free to run and every claim in this wiki is reproducible from the commands shown.

## Why this exists

The FTC's daily complaint feed looks, on the surface, like an ordinary streaming source: one file per business day, clean columns, a stable schema. It is actually a near-perfect natural example of the failure mode that makes "agent-ready data" a real problem rather than a slogan:

- **A correct answer becomes a wrong answer with nothing failing.** One violation date's complaint count kept changing for 43+ days after the violation happened, revised across 30 separate deliveries — see [Findings](Findings) and [Phase 1b](Phase-1b-Time-Travel-Proof).
- **A column can be quietly underspecified rather than broken.** 4.45% of rows have a violation timestamp that looks impossible — until you realize it's an undeclared timezone, not corruption.
- **Governance metadata that only a human reads is not governance an agent can use.** [Phase 2](Phase-2-Contract-Layer) turns dbt's own build artifacts into a live-queryable catalog specifically so an agent-facing tool can consult it.
- **Retrieval without that catalog just launders stale data into a model's context window with a fresh coat of prose.** [Phase 3](Phase-3-Retrieval) proves this on an unscripted question that organically surfaced a genuinely corrupt data partition — and correctly dropped it.

## Map of this wiki

| Page | What's in it |
|---|---|
| [Architecture](Architecture) | Both reference diagrams, how they compose, the full stack and its $0 cost breakdown |
| [Findings](Findings) | Every hard number this project produced, in one place, with how to reproduce each one |
| [Phase 1: Ingest & Landing](Phase-1-Ingest-and-Landing) | Redpanda → Iceberg, event-time partitioning, the two data loaders |
| [Phase 1b: Time-Travel Proof](Phase-1b-Time-Travel-Proof) | Per-delivery Iceberg snapshots, replaying the actual revision history of one violation date |
| [Phase 2: Contract Layer](Phase-2-Contract-Layer) | dbt reading Iceberg directly, enforced contracts, freshness, the governance catalog, two MCP servers |
| [Phase 3: Retrieval](Phase-3-Retrieval) | Hybrid retrieval (vector + keyword + graph), RRF fusion, and the `FILTER` step that ties it back to Phase 2 |
| [Data Sources](Data-Sources) | FTC DNC and UCI Bank Marketing in detail: formats, licensing, known traps |
| [Running Locally](Running-Locally) | Prerequisites, every `make` target, service ports, typical run order |
| [Bugs & Gotchas](Bugs-and-Gotchas) | An honest log of every real bug hit while building this, and the fix |
| [Roadmap](Roadmap) | What's built, what's deliberately out of scope, what Phase 4 would add |

## Repo

[github.com/sreme19/agent-ready-data](https://github.com/sreme19/agent-ready-data) — MIT licensed. The datasets are downloaded at runtime (`make fetch`) and are never redistributed in the repo; they carry their own licenses (public domain and CC BY 4.0 respectively — see [Data Sources](Data-Sources)).
