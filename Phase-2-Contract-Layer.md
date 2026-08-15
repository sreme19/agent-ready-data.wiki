# Phase 2: The Contract Layer

**Goal:** build the free, minimum-viable version of Unity Catalog / Lake Formation — enough that an agent-facing tool can ask "is this safe to cite?" and get a real answer, live.

**Code:** `transform/` (a dbt-duckdb project), `catalog/`

## dbt reads the Iceberg lakehouse directly

No export step, no materialization hop. `transform/profiles.yml` attaches the same Iceberg REST catalog Phase 1 wrote to, straight into DuckDB, read-only:

```yaml
attach:
  - path: "warehouse"
    type: iceberg
    alias: lake
    read_only: true
    options:
      endpoint: "http://localhost:8181"
      authorization_type: "none"
```

`{{ source('lake', 'dnc_complaints') }}` in a dbt model resolves straight to the exact table Phase 1 landed. (`authorization_type: "none"` is required and non-obvious — DuckDB's iceberg extension defaults to expecting OAuth2 even against a REST fixture with no real auth; see [Bugs & Gotchas](Bugs-and-Gotchas).)

## Enforced contracts on staging

`transform/models/staging/stg_dnc_complaints.sql` and `stg_campaign_attempts.sql` declare explicit column types in `_staging.yml` with `+contract: enforced: true` set project-wide for the staging layer (`dbt_project.yml`). If the Iceberg schema drifts — a column renamed, retyped, or dropped upstream — the **build fails at this boundary**, not three hops downstream in some analyst's query.

`stg_dnc_complaints` also computes `lag_hours` and `is_late_arrival` (>24h) directly from `violation_at`/`observed_at` — operationalizing the Phase 1 finding that late arrival is the *norm* for this feed, not the exception.

## Freshness: the mundane half of the contract

`_sources.yml` declares a freshness contract on `lake.dnc_complaints`, grounded in the feed's *real* cadence (one file per business day, ~noon Eastern) rather than guessed:

```yaml
freshness:
  warn_after: { count: 48, period: hour }
  error_after: { count: 96, period: hour }
```

`dbt source freshness` answers a different, narrower question than the mart below: *is the table loaded at all*, independent of any single partition's revision history. Run for real against data fetched through 2026-08-12 and checked days later, it genuinely returns WARN — not staged, just what happens when you check freshness a couple of days after the last fetch.

## `mart_violation_volatility` — the Phase 1 finding, as a dbt model

Per violation date: how many separate deliveries (`revision_count`, via `count(distinct source_file)`) have touched it, and whether it's young enough to still plausibly be moving (`likely_still_settling`, computed against `age_hours < {{ var('p95_lag_hours') }}` — that var is `292`, the measured p95 lag from [Findings](Findings), not a hardcoded guess baked in twice).

## `mart_campaign_reach` — deliberately unjoined

This mart summarizes the Bank Marketing side (attempts/subscriptions by month and channel) but is **never joined** to the DNC complaints side. The two sources share no real key — different country, no phone numbers in the bank data, no area codes. Fabricating a join to make the demo look more connected than the data actually is would be exactly the kind of confident-looking wrongness this whole project argues against. The comment in `mart_campaign_reach.sql` says this explicitly, on purpose, for anyone tempted to "improve" it later.

## `catalog/build_catalog.py` — compiling dbt's own artifacts

dbt already writes almost everything an agent would need — to `target/manifest.json`, `target/run_results.json`, `target/sources.json` — but those are files meant for dbt's own tooling, not a runtime response. This script flattens all three, plus the Iceberg delivery log from Phase 1b, into five tables inside `catalog/warehouse.duckdb`, schema `governance`:

| Table | Source | What it answers |
|---|---|---|
| `column_contract` | manifest.json | which columns are contracted, their types, their tests |
| `freshness_state` | sources.json | last freshness verdict per source, with the threshold used |
| `test_results` | run_results.json | last build's pass/fail per test |
| `lineage_edge` | manifest.json's DAG | source → staging → mart, as parent/child pairs |
| `delivery_summary` | delivery_log.json | how many FTC deliveries are recorded, first/last date |

Regenerating is `dbt build && dbt source freshness` followed by this script — there is no daemon watching for drift; freshness is only as current as the last time someone (or a scheduler) ran that pair.

## `catalog/ask.py` — the same question, answered honestly

`off(violation_date)` is what an agent gets from raw warehouse access today: a bare number. `on(violation_date)` runs the identical lookup, then joins the compiled governance tables live:

```json
// off()
{ "violation_date": "2026-06-30", "complaint_count": 8975 }

// on()
{
  "violation_date": "2026-06-30",
  "complaint_count": 8975,
  "as_of": {
    "revision_count": 32,
    "was_revised": true,
    "source_freshness_status": "warn"
  },
  "warnings": [
    "this partition has already been revised by 32 separate deliveries since it first appeared",
    "the underlying source itself is WARN on freshness -- today's own delivery may not be landed yet"
  ]
}
```

Same number, both times. Only one version of the response knows what it's saying.

## `catalog/mcp_server.py` and the two-server design

`.mcp.json` wires **two** MCP servers, deliberately asymmetric:

- **`kafka`** — the official `confluentinc/mcp-confluent`, pointed at local Redpanda. Raw admin access here is fine: topic create/produce/consume/lag has no concept of a "stale partition" to misuse.
- **`governance`** — this repo's own server, exposing exactly **one** tool, `ask_violation_count`, wrapping `catalog/ask.py`'s `on()`. It deliberately does **not** expose a generic SQL tool over the lakehouse. Handing an agent raw query access to Iceberg is the exact failure mode this project exists to prevent — it can read a column without any way to know that column was revised last night.

Verified via the MCP SDK's own in-process `list_tools()`/`call_tool()` dispatch (real tool registration and routing, not just calling the underlying Python function directly) — see [Bugs & Gotchas](Bugs-and-Gotchas) for what was and wasn't exercised this way.

## Run it

```bash
make phase2                 # land (incremental) + land-attempts + dbt build + freshness + catalog
make ask DAY=2026-06-30      # off() vs on(), side by side
make mcp                     # run the governance MCP server (stdio)
```

**Next:** [Phase 3](Phase-3-Retrieval) puts this behind real retrieval instead of one hand-picked date.
