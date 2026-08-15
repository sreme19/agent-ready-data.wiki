# Phase 1: Ingest & Landing

**Goal:** stream two real datasets through Kafka into an Iceberg lakehouse, partitioned so that the retroactive-revision problem (see [Findings](Findings)) is actually visible in the table, not flattened away by an implementation shortcut.

**Code:** `docker-compose.yml`, `ingest/`, `land/`, `scripts/probe_lag.py`, `scripts/verify.py`

## The stack

```
docker-compose.yml services:
  redpanda          Kafka-API broker (BSL, free for dev)      :19092 (host)
  redpanda-console  web UI                                    :8080
  minio             S3-compatible object store                :9000 / :9001
  minio-init        one-shot: creates the `warehouse` bucket
  iceberg-rest      Iceberg REST catalog (apache/iceberg-rest-fixture) :8181
  postgres          pgvector/pgvector:pg16 (used from Phase 3) :5433 (host)
```

Ports are deliberately non-default (`19092` for Kafka, `5433` for Postgres) to avoid colliding with anything else already running on the host. See [Running Locally](Running-Locally) for the full port table.

## The two data sources

### `ingest/sources/ftc_dnc.py`

Downloads `https://www.ftc.gov/sites/default/files/DNC_Complaint_Numbers_YYYY-MM-DD.csv` — no API key, no account. Two things this loader has to handle correctly:

1. **Files exist for business days only.** Weekend/holiday complaints fold into the next business day's file. The loader checks the response for an HTML body (the FTC returns a Drupal 404 *page*, not a bare 404, for dates that don't exist) rather than trusting the status code, and treats "no file" as a normal, expected outcome — not an error.
2. **Schema drift detection.** `EXPECTED_COLUMNS` is checked against the real header on every fetch; a mismatch raises `SchemaDriftError` immediately rather than silently parsing garbage into the wrong fields.

### `ingest/sources/bank_marketing.py`

Downloads UCI Bank Marketing (nested zips, real telemarketing attempts). The interesting problem here is **honest timestamp reconstruction**: the source has `month` and `day_of_week` labels but no year and no day-of-month. Because the file is date-ordered over a documented campaign span (2008-05 to 2010-11), month/year can be reconstructed defensibly by advancing on each label change; day-of-month is a defensible guess (walking matching weekdays within the month); time-of-day is **entirely synthetic** and carries no source information.

Every row gets a `derivation_note` field that travels all the way into the warehouse and into the retrieval corpus (see [Phase 3](Phase-3-Retrieval)), specifically so nothing downstream can cite this table's timing without also seeing the caveat. Compliance/calling-window checks in this project always use the FTC feed instead, which has real clocks.

## `ingest/topics.py` — declarative topic management

Topics are declared as data (`TOPICS: list[TopicSpec]`), not created ad hoc. `python -m ingest.topics apply` is idempotent — it diffs against what the cluster already has and only creates what's missing. Three topics:

- `dnc.complaints.raw` (6 partitions, keyed by phone number)
- `campaign.attempts.raw` (3 partitions, keyed by attempt sequence)
- `dnc.complaints.quarantine` (1 partition) — rows that fail parsing go here, never silently dropped

Retention is 7 days, which is deliberately shorter than the feed's own p95 arrival lag (292 hours / 12 days, see [Findings](Findings)). That's not a config target left un-tuned — it's a documented reminder that **the broker is transport, not a record**. Iceberg is the record. Treating a Kafka topic as a durable source of truth for a feed with this much lateness is how you lose late-arriving data.

## `ingest/produce.py` — preserving event-time skew on purpose

This is the file where it would have been easy to accidentally erase the entire point of the project. The naive approach — stamp every message with "now" — makes event time and processing time identical and the demo has nothing left to show.

Instead, `replay_dnc()`:
1. Reads every downloaded FTC file's rows.
2. Sorts them **globally by `Created_Date`** (processing time) across all files — reproducing the order the FTC actually delivered them in.
3. Publishes each message with its **Kafka timestamp set to `Violation_Date`** (event time) and `observed_at` (processing time) carried in the payload.
4. Classifies anomalies inline: `tz_skew_suspected` for negative lag ≤24h (see [Findings](Findings) #3), `implausible_violation_date` for anything worse.

Nothing is dropped silently. `source_file` provenance travels with every message specifically so a later question — "which delivery introduced this row?" — is answerable.

## `land/consume_to_iceberg.py` — the one decision that matters

`raw.dnc_complaints` is partitioned by **`day(violation_at)`** — event time — not by the file that delivered the row and not by ingest time.

That's the difference between a table that can answer *"how many violations happened on 1 August?"* and one that can only answer *"how many rows did we receive on 1 August?"* Those two questions look identical on a dashboard and diverge on 72% of days in this feed (see [Findings](Findings) #1).

Because rows for a given violation date keep arriving for weeks, partitions get **rewritten**, not appended to. Iceberg makes that safe and auditable: every rewrite is a new snapshot. Field IDs in the Iceberg schema are explicit and never reused, which is what lets the table evolve without breaking readers.

`land/land_attempts.py` does the equivalent for the Bank Marketing side (`raw.campaign_attempts`, partitioned by `day(contact_date)`) — a much simpler case since that source has no delivery-lateness problem, just the reconstructed-timestamp caveat described above.

## Verification

- `scripts/probe_lag.py` — measures the lag distribution and revision spread directly from the downloaded CSVs, independent of anything landed. Every number in [Findings](Findings) #1 comes from here.
- `scripts/verify.py` — inspects the landed Iceberg table: partition spec, snapshot count, per-source-file breakdown, and an integrity check for future-dated/pre-2000 rows.

Verified end-to-end from a fully nuked stack (`docker compose down -v`, no cached state): 348,293 DNC rows + 41,188 campaign attempts land as ~20 MiB of zstd-compressed Parquet across ~2,600 objects in MinIO.

**Next:** [Phase 1b](Phase-1b-Time-Travel-Proof) turns this landed table into a queryable history — the actual proof that a partition's answer changes over time.
