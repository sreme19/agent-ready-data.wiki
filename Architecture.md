# Architecture

This project builds two companion reference diagrams as one working system: a data pipeline (ingest → store → transform → serve, with governance running alongside), and a retrieval/context-assembly layer that sits on top of it. They were designed independently but meet at exactly one point — see [Where the two diagrams meet](#where-the-two-diagrams-meet) below.

## Diagram 1: the data pipeline

```
CDC streams · APIs · event buses
         │
         ▼
  INGEST — Kafka / Kinesis
         │
         ▼
  STORE — S3 with Iceberg / Delta Lake        ┐
         │                                     │
         ▼                                     │  GOVERNANCE
  TRANSFORM — Spark · dbt · Airflow            │  Unity Catalog /
         │                                     │  Lake Formation
         ▼                                     │
  SERVE — Snowflake · Databricks · BigQuery ·  │
          Redshift · ClickHouse (Trino for     ┘
          federation across engines)
         │
    ┌────┴────┐
    ▼         ▼
2024:        2026:
Dashboard    Agent
(reads and   (cannot tell a
applies      column is stale)
judgment)
```

*The pipeline is unchanged. What changed is who consumes it.*

## Diagram 2: retrieval / context assembly

```
User query
    │
    ▼
EMBED — embedding model
    │
 ┌──┼──────────────┐
 ▼  ▼              ▼
VECTOR  KEYWORD   GRAPH
pgvector  BM25    Neo4j / Neptune
Qdrant   Hybrid    MCP for external APIs
Pinecone search
 └──┼──────────────┘
    ▼
RANK — reciprocal rank fusion · reranker
    │
    ▼
ASSEMBLE WINDOW
COMPRESS · ISOLATE · TRIM · FILTER
(semantic or ontology layer for grounding)
    │
    ▼
Context window + instruction → Model
```

*The hard part is relevance, not plumbing. Still one model call — the cost is a longer prompt.*

## What this repo actually built, mapped onto both diagrams

| Diagram box | This repo's choice | Cost |
|---|---|---|
| Ingest | **Redpanda** (Kafka-API broker, BSL — free for internal/dev use) | $0 |
| Store | **MinIO** (S3-compatible) + **Apache Iceberg** via a REST catalog | $0 |
| Transform | **dbt-duckdb**, reading the Iceberg lakehouse directly (no materialization hop) | $0 |
| Serve | **DuckDB** over the Iceberg tables | $0 |
| Governance | A compiled catalog (`column_contract`, `freshness_state`, `test_results`, `lineage_edge`, `delivery_summary`) built from dbt's own artifacts — the free, minimum-viable version of Unity Catalog / Lake Formation | $0 |
| Embed | **fastembed**, `BAAI/bge-small-en-v1.5`, CPU-only, no API key | $0 |
| Vector | **pgvector** (cosine distance, HNSW index) inside the Postgres already in the stack | $0 |
| Keyword | Postgres **tsvector** / `ts_rank` (this repo's BM25-shaped lane) | $0 |
| Graph | A **recursive CTE** over `governance.lineage_edge` — not Neo4j/Neptune; that graph has a handful of nodes, so standing up graph infrastructure would solve a problem this project doesn't have | $0 |
| Rank | **Reciprocal rank fusion**, ~20 lines of Python | $0 |
| Assemble window | `retrieval/assemble.py` — literally implements COMPRESS → ISOLATE → TRIM → FILTER as four named steps | $0 |
| Agent control (ingest) | [`confluentinc/mcp-confluent`](https://github.com/confluentinc/mcp-confluent), official, pointed at local Redpanda | $0 |
| Agent control (governed side) | `catalog/mcp_server.py` — a purpose-built MCP server exposing exactly one honest question, not generic SQL | $0 |
| Model | Not called in this repo's automated demos — the payloads this repo produces (`catalog/ask.py`, `retrieval/ask_agent.py`) are literally what would go into a Claude/GPT call next | cents, if you wire one up |

The only real line item anywhere in this stack is a model API call, and this repo doesn't make one automatically — it produces the exact payload that call would receive and lets you inspect it.

## Where the two diagrams meet

Diagram 2's `ASSEMBLE WINDOW` box has a `FILTER` step described only as "semantic or ontology layer for grounding." This repo makes that literal: `FILTER` runs a **live lookup** against the governance tables Diagram 1's `TRANSFORM`/governance layer built (`mart_violation_volatility`, `governance.freshness_state`), and either drops or annotates a retrieved document based on the **current** state of the table it came from.

Concretely: `retrieval/assemble.py`'s `_filter_verdict()` function opens `catalog/warehouse.duckdb` — the same file `catalog/build_catalog.py` (Phase 2) populates from dbt's manifest, test results, and source-freshness output — and asks, for whatever document retrieval just handed it: *is this partition still settling? has it been revised? is its source table's freshness contract in WARN or ERROR?* Nothing about this is baked into the document at index time. See [Phase 3](Phase-3-Retrieval) for the mechanics and a real, unstaged example of it catching a genuinely corrupt data partition.

This is the single sentence the whole project is trying to prove true: **the pipeline diagram's governance layer and the retrieval diagram's context assembly are, at the `FILTER` step, the same code path.**
