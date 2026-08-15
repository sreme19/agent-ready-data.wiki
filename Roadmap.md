# Roadmap

## Built

- **[Phase 1: Ingest & Landing](Phase-1-Ingest-and-Landing)** — Redpanda, Iceberg on MinIO, both data loaders, event-time-preserving replay, the lag probe, real Iceberg time travel via `AT (VERSION => ...)`.
- **[Phase 1b: Time-Travel Proof](Phase-1b-Time-Travel-Proof)** — per-delivery Iceberg snapshots, a real revision-history readout for one violation date.
- **[Phase 2: Contract Layer](Phase-2-Contract-Layer)** — dbt-duckdb reading the lakehouse directly (no materialization hop), enforced contracts on staging, freshness on the source, `mart_violation_volatility` operationalizing the Phase 1 finding, a compiled governance catalog, and two MCP servers with deliberately different trust boundaries.
- **[Phase 3: Retrieval](Phase-3-Retrieval)** — pgvector + Postgres tsvector + a recursive-CTE lineage graph over 721 real documents, fused with reciprocal rank fusion, local embeddings via fastembed. `FILTER` drops or annotates context live, using the exact governance tables Phase 2 built — proven on an unstaged question that surfaced a real data-quality drop and four real revision warnings.

## Deliberately out of scope

These aren't gaps so much as boundaries chosen on purpose, and worth stating so nobody mistakes an omission for an oversight:

- **No fabricated join between the DNC and Bank Marketing sides.** They share no real key. See [Phase 2](Phase-2-Contract-Layer)'s note on `mart_campaign_reach`.
- **No graph database (Neo4j/Neptune).** `governance.lineage_edge` has a handful of nodes; a recursive SQL CTE is the honest tool for that scale, not infrastructure the problem doesn't need. See [Architecture](Architecture).
- **No cloud hosting, no always-on service.** Everything here runs on a laptop via Docker Compose, by design — the whole premise is that this pattern is achievable at $0.

## Phase 4: what's left

- **A second-stage reranker after RRF fusion.** The retrieval reference diagram's `RANK` box has two stages (reciprocal rank fusion, *then* a reranker); this repo built the first and not the second. A cross-encoder reranking pass over the fused top-N would be the natural next step, still runnable locally and for free.
- **A row-grain retrieval corpus.** The current corpus indexes aggregate summaries (one document per violation date, not per row). Testing `FILTER` at row grain — could an agent be handed an individual complaint record with the right trust metadata attached — would stress a different part of the design than the partition-grain proof this repo has today.
- **Wiring the MCP servers into a live external client.** Both `catalog/mcp_server.py` and `.mcp.json`'s Kafka server have been verified via the MCP SDK's own in-process `list_tools()`/`call_tool()` dispatch — real tool registration and routing, not just calling the underlying Python function directly. What hasn't been exercised is the actual stdio wire transport against an external client process (Claude Desktop, Kiro, or similar). That's the natural next verification step before calling agent-driven ingest "proven" end to end.
- **A live model call.** This repo produces exactly the payloads (`catalog/ask.py`'s `on()`, `retrieval/ask_agent.py`'s assembled context windows) that would go into a Claude/GPT call next, but doesn't make that call automatically. Wiring one up would close the loop from "here is the trust-aware context" to "here is the model's answer, informed by it."

See [Bugs & Gotchas](Bugs-and-Gotchas) for the engineering log of what was actually caught and fixed while building the phases above.
