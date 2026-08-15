# Running Locally

## Prerequisites

- Docker (Docker Desktop or equivalent), with ~4 GB of RAM available for the full stack
- Python 3.11+
- [`uv`](https://github.com/astral-sh/uv)

## Setup

```bash
git clone https://github.com/sreme19/agent-ready-data.git
cd agent-ready-data
cp .env.example .env      # defaults match docker-compose.yml; edit only if you changed ports
make venv                 # creates .venv, installs everything via pyproject.toml
make up                   # starts Redpanda, MinIO, the Iceberg REST catalog, Postgres
```

`make up` waits on health checks before returning, so it's safe to chain into the next step immediately.

## Typical run order

```bash
make fetch          # download source data (DAYS=45 by default)
make topics          # create/reconcile Kafka topics
make produce         # replay both sources into Kafka, preserving event-time skew
make phase2          # incremental land + dbt build/contracts + freshness + governance catalog
make phase3          # build the 721-document retrieval index
make retrieve        # ask a question through hybrid retrieval, trust layer off vs on
```

Or, to see each phase's specific proof:

```bash
make demo                       # Phase 1b: replay-incremental + show-revision
make ask DAY=2026-06-30         # Phase 2: off() vs on() for a specific date
make retrieve Q="your question" # Phase 3: full pipeline on a free-text question
```

## Every `make` target

| Target | What it does |
|---|---|
| `help` | List all targets with descriptions |
| `venv` | Create `.venv`, install via `pyproject.toml` |
| `up` | Start Redpanda, MinIO, Iceberg catalog, Postgres; wait for health checks |
| `down` | Stop containers, **keep** volumes |
| `nuke` | Stop containers **and delete all volumes** (full reset) |
| `clean-data` | Delete downloaded source files under `data/raw/` |
| `fetch` | Download source data (`DAYS=45` by default) |
| `topics` | Reconcile Kafka topics against `ingest/topics.py` |
| `produce` | Replay source files into Kafka |
| `land` | Consume Kafka into Iceberg in large batches (fast, but snapshots are batch boundaries) |
| `land-attempts` | Land campaign attempts into Iceberg |
| `verify` | Inspect the landed table: partitioning, snapshots, integrity |
| `probe` | Measure event-time vs. processing-time skew from the raw files |
| `pipeline` | `fetch → topics → produce → land → verify` |
| `replay-incremental` | Re-land **only** the DNC table, one FTC file per Iceberg snapshot (needed for time travel) |
| `show-revision` | Print a violation date's count at every snapshot (needs `replay-incremental` first) |
| `demo` | `replay-incremental → show-revision` |
| `transform` | Run `dbt build` (staging + marts, contracts enforced) |
| `freshness` | Run `dbt source freshness` |
| `catalog` | Compile dbt artifacts + delivery log into the governance tables |
| `ask` | Compare a raw answer to the trust-wrapped one (`DAY=YYYY-MM-DD`) |
| `mcp` | Run the governance MCP server (stdio) |
| `phase2` | `replay-incremental → land-attempts → transform → catalog` |
| `index` | Build the retrieval corpus (marts + governance → pgvector + tsvector) |
| `retrieve` | Ask a question through the full retrieval pipeline (`Q="..."`) |
| `phase3` | `index` (and points you at `retrieve` next) |
| `logs` | Tail all container logs |
| `ps` | Show container status |

## Service ports

| Service | URL |
|---|---|
| Redpanda Console | http://localhost:8080 |
| MinIO Console | http://localhost:9001 (`minioadmin`/`minioadmin`) |
| Iceberg REST catalog | http://localhost:8181 |
| Postgres | `localhost:5433` (`ard`/`ard`) |
| Kafka (host) | `localhost:19092` |

Ports are intentionally non-default (`19092`, `5433`) to avoid colliding with anything else already running on the host.

## Troubleshooting

- **Docker daemon not running** — `make up` will hang on the health-check wait. Start Docker Desktop first.
- **Full reset needed** — `make nuke` (stops containers, deletes volumes) is the clean-slate option. Re-run the setup sequence from `make up` afterward; `data/raw/` (downloaded CSVs) is untouched by this and doesn't need re-fetching.
- **`replay-incremental` looks like it did nothing** — it only touches `raw.dnc_complaints`. If you nuked the whole stack separately, re-run `produce` first so the Kafka topics have data again before landing.
- **A stale `catalog/warehouse.duckdb`** — this file is regenerated entirely by `make phase2`; delete it and re-run if something looks inconsistent (see the `.gitignore` — it's never committed).
