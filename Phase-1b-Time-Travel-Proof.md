# Phase 1b: Time-Travel Proof

**Goal:** turn "a partition can be revised after the fact" from a claim into a query you can run.

**Code:** `land/replay_incremental.py`, `scripts/show_revision.py`

## The problem with the Phase 1 default landing

`make land` (Phase 1's basic path) consumes the whole Kafka topic and appends to Iceberg in large batches. That's the right shape for throughput, but the wrong shape for this specific proof: the resulting Iceberg snapshots are **batch boundaries**, not **delivery boundaries** — so "what did this table say the day after the June 30 file arrived?" has no honest answer; every snapshot describes roughly the same instant.

## `land/replay_incremental.py` — one FTC file, one snapshot

This module re-lands `raw.dnc_complaints` from scratch, chronologically **by delivery date**, committing exactly one Iceberg `append()` per FTC file. The result is a snapshot history that mirrors what an operator would actually have seen in production:

```
snapshot 1  <- after 2026-06-30's file arrived
snapshot 2  <- after 2026-07-01's file arrived
...
snapshot 32 <- after 2026-08-12's file arrived
```

It resets **only** the one Iceberg table it's replaying — `catalog.drop_table()` + recreate — not the whole docker-compose stack. (An earlier version of this file nuked everything via `docker compose down -v`, which silently wiped `raw.campaign_attempts` and every dbt/governance artifact built on top of it every time the demo ran. See [Bugs & Gotchas](Bugs-and-Gotchas).)

The snapshot → delivery-date mapping is written to `catalog/delivery_log.json`, because Iceberg records *when* a commit happened but not *which upstream file caused it*. That link is exactly what `catalog/build_catalog.py` needs in Phase 2 to populate `governance.delivery_summary`.

## `scripts/show_revision.py` — reading the same partition at every snapshot

For a chosen violation date, this script reads the row count **at every recorded snapshot, in delivery order** — i.e., exactly what an analyst querying on each successive day would have seen:

```
as of delivery        count    change
------------------------------------------------------------
2026-06-30                13               <- first seen (day not over)
2026-07-01             6,395   +6,382     <- first FULL day's answer
2026-07-02             7,561   +1,166
...
2026-08-12             8,975       +2     <- last delivery we hold
```

Two honesty checks are built into this script rather than left to the reader to notice:

1. **The same-day partial is flagged, not silently included as the "first" answer.** On the violation date itself, the day hasn't finished, so only a handful of same-day complaints exist — quoting that as the baseline would inflate the "how much changed" number for free. The script explicitly separates `same-day partial` from `first full answer` (the first delivery strictly after the violation date).
2. **Target-date selection excludes dates before the earliest delivery held.** A violation date whose earliest reports predate the fetch window would show 100%-understated by construction, not because of anything real about the feed — `pick_target()` filters those out.

The script ends by printing the exact payload an agent-facing tool would need in order to know the number it's about to cite might be stale:

```json
{
  "value": 8975,
  "as_of_snapshot": 4789338848309188644,
  "as_of_delivery": "2026-08-12",
  "revision_count": 30,
  "revised_after_first_answer": 2580,
  "warning": "this partition has been revised by later deliveries and may be revised again; p95 arrival lag for this feed is 292h (12 days)"
}
```

That payload's shape is exactly what [Phase 2](Phase-2-Contract-Layer)'s `catalog/ask.py` and [Phase 3](Phase-3-Retrieval)'s `retrieval/assemble.py` both implement for real, live, at query time — this script is the proof-of-concept that motivated their design.

## Run it

```bash
make demo   # replay-incremental + show-revision, in one step
```

**Next:** [Phase 2](Phase-2-Contract-Layer) builds the governance layer this proof motivates — so the "as-of" payload above isn't a one-off script's output but a live property of every warehouse response.
