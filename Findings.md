# Findings

Every number below is reproducible from the commands shown, against the actual FTC/UCI data this repo downloads. None of it is synthetic or staged — see [Bugs & Gotchas](Bugs-and-Gotchas) for cases where a first attempt produced a *wrong* or misleading number and how that got caught.

## 1. Event time vs. processing time: the core finding

Reproduce: `make fetch && make probe`

The FTC's daily complaint feed carries two clocks — `Violation_Date` (when the unwanted call happened, i.e. event time) and `Created_Date` (when the complaint was filed, i.e. processing time). Measured over a 45-day fetch window (32 files, 348,293 rows):

```
-- lag (Created_Date - Violation_Date), in hours
  p50                          4.6
  p90                        137.0
  p95                        292.4   (12 days)
  p99                      1,412.7   (59 days)

-- how many distinct violation dates arrive in ONE daily file
  median                       108
  max                          201

-- the retroactive-revision problem
  violation dates seen            634
  ...touched by >1 daily file     327
  within our fetch window         44 of 61 (72%)
```

**72% of violation dates in the fetch window received rows from more than one delivery.** One date, `2026-07-01`, was still receiving new rows across **31 separate files**.

## 2. One violation date's count, followed across every real delivery

Reproduce: `make demo` (runs `land/replay_incremental.py` then `scripts/show_revision.py`)

Landing each FTC file as its own Iceberg snapshot turns "what did this table say last Tuesday?" into an answerable query. For violation date 2026-06-30:

```
as of delivery        count    change
------------------------------------------------------------
2026-06-30                13               <- first seen (day not over)
2026-07-01             6,395   +6,382     <- first FULL day's answer
2026-07-02             7,561   +1,166
2026-07-03             7,958     +397
2026-07-06             8,186     +228
  ...  (24 more revisions)  ...
2026-08-12             8,975       +2     <- last delivery we hold

first full answer   6,395   (as of 2026-07-01)
final answer         8,975   (as of 2026-08-12)
understated by       2,580   (29% of the truth arrived after the first full answer)
revisions            30 later deliveries changed this number
still moving at      2026-08-12   (43 days after the violation date, and still climbing)
```

**The count for June 30's complaints was still moving 43 days later**, in the last delivery this repo holds — there is no point in the fetch window where it stabilizes. Every one of those 31 numbers was correct when it was written. Nothing failed between any of them.

## 3. The undeclared-timezone finding (the subtler one)

Reproduce: `make fetch && make probe` (see the anomaly breakdown), or `.venv/bin/python scripts/verify.py` after `make land`

4.45% of rows (15,501 out of 348,293) have a violation timestamp *after* the timestamp of the complaint reporting it — which looks impossible. The distribution of that "negative lag" is the tell:

```
anomaly classification
  (clean)                           332,792
  tz_skew_suspected                  15,476
  implausible_violation_date             25
```

Median negative lag: **2.8 hours**. 92% fall within 6 hours. That is not corruption — it's a **timezone**. `Violation_Date` is recorded in the consumer's local time; `Created_Date` is Eastern; **neither column declares a zone or carries a UTC offset**. This is more dangerous than a stale value, because the column isn't broken, it's *underspecified*: a calling-window compliance check taken at face value can be off by up to six hours, which under TCPA is the difference between a legal 8pm call and an illegal 2am one.

Only **25 rows** are genuinely broken (a mistyped year producing an impossible date). The furthest violation date in the corpus is **2926-08-06**.

## 4. dbt contracts and freshness, run for real

Reproduce: `make phase2`, then inspect `transform/target/sources.json` and `transform/target/run_results.json`

- 24/24 dbt tests pass, including contract enforcement on both staging models (`stg_dnc_complaints`, `stg_campaign_attempts`) — an Iceberg schema drift here fails the *build*, not a query three hops downstream.
- `dbt source freshness` against `lake.dnc_complaints`, run for real against data fetched through 2026-08-12 and checked on 2026-08-14/15, returns a genuine **WARN** (past the 48-hour threshold). This isn't staged — it's genuinely more than 2 days since the last file landed at the time this was checked.

## 5. The retrieval proof: an unstaged question surfaces a real drop

Reproduce: `make phase3 && make retrieve`

Asking *"Is the DNC complaint count for 2026-06-30 solid, or could it still change?"* — an ordinary question, not engineered to hit a specific document — RRF fusion (vector + keyword + graph) returns 6 documents. With the trust layer **on**, `FILTER`:

- **Drops** `2026-07-30` outright: this real partition carries 2 of the corpus's 25 genuinely-corrupt rows (from Finding 3 above), and FILTER catches it via a live lookup, not a hardcoded rule about that specific date.
- **Annotates** four other violation-date documents with their real revision counts (30, 14, 2, and 13 separate deliveries respectively).
- **Annotates** a governance note because its source table (`lake.dnc_complaints`) is itself WARN on freshness (Finding 4).

Nothing about the retrieval or ranking changes between trust-layer-off and trust-layer-on — only what `FILTER` does with what came back.

## 6. A real, disclosed weakness: Postgres tokenization of ISO dates

Postgres's default text-search tokenizer splits `2026-06-30` into lexemes like `-06` and `-30` (the hyphen sticks to the lexeme). A query written as "June 30" or even the literal string "2026-06-30" doesn't reliably reproduce those exact tokens, so the keyword-search lane is measurably weak at finding a specific ISO-formatted date in this corpus. This is not hidden — it's the concrete argument for fusing three retrieval lanes (vector, keyword, graph) rather than trusting any single one. See [Bugs & Gotchas](Bugs-and-Gotchas) for how this was found and the AND→OR semantics fix it prompted.

## 7. Scale of the retrieval corpus

721 documents, built entirely from the marts and governance catalog — not the 348k raw rows:

| Document type | Count | Source |
|---|---|---|
| `violation_summary` | 634 | one per violation date in `mart_violation_volatility`, auto-generated prose |
| `campaign_summary` | 50 | one per (month, channel) in `mart_campaign_reach` |
| `column_contract` | 33 | one per contracted/documented column in `governance.column_contract` |
| `governance_note` | 4 | hand-written runbook-style paragraphs on known failure modes |

Embedded with `fastembed`'s `BAAI/bge-small-en-v1.5` (dim 384), indexed into Postgres/pgvector with an HNSW index and a generated `tsvector` column, all on a laptop, in well under a minute.
