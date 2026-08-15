# Phase 3: Retrieval

**Goal:** put Phase 2's governance layer behind real free-text retrieval, so `FILTER` operates on whatever an ordinary question surfaces — not one hand-picked lookup.

**Code:** `retrieval/`

## The corpus: what a real RAG system over a governed warehouse would index

`retrieval/build_index.py` builds 721 documents — **not** the 348k raw complaint rows:

| Type | Count | How it's built |
|---|---|---|
| `violation_summary` | 634 | one per violation date in `mart_violation_volatility`, auto-generated prose ("On 2026-06-30, the FTC Do-Not-Call registry recorded 8,975 complaints...") |
| `campaign_summary` | 50 | one per (month, channel) in `mart_campaign_reach` |
| `column_contract` | 33 | one per contracted/documented column, pulled from `governance.column_contract` |
| `governance_note` | 4 | hand-written runbook paragraphs — the timezone finding, the reconstructed-timestamp caveat, the retroactive-revision explanation, the freshness contract |

**Trust state is never baked into a document's text.** `violation_summary` documents describe *facts* (row count, whether the date has been revised, how many rows show timezone skew) but never a *verdict* about whether to trust them right now. That verdict is computed live at assembly time — see below — specifically so a document indexed once stays retrievable and factually correct even after tomorrow's delivery changes whether it's safe to cite unqualified. Re-indexing is never required just because freshness changed.

## Three retrieval lanes, fused by RRF

`retrieval/search.py`:

- **`vector_search`** — pgvector cosine distance over `fastembed`'s `BAAI/bge-small-en-v1.5` embeddings (CPU, no API key, dim 384).
- **`keyword_search`** — Postgres `tsvector`/`ts_rank`. This repo's BM25-shaped lane; Postgres's ranking isn't literally BM25, but it plays the same role — exact-term recall that embeddings can miss.
- **`graph_search`** — a recursive CTE over `governance.lineage_edge`. `lineage_edge` nodes are **tables**, not columns, so a query mentioning a column name ("is `violation_at` reliable?") first resolves to its owning table via `governance.column_contract`, *then* expands through lineage. Results are deliberately restricted to `column_contract`/`governance_note` documents about related tables — **not** an arbitrary slice of a mart's hundreds of per-date rows, which would flood the fused ranking with unranked noise (this was a real bug caught during development; see [Bugs & Gotchas](Bugs-and-Gotchas)).

`rrf_fuse()` combines the three ranked lists: a document's score is the sum of `1/(K+rank)` across every list it appears in (`K=60`, the standard damping constant), so something that shows up reasonably in *all three* lanes can outrank something that's rank-1 in only one — a real, intentional property of RRF, not a tuning artifact.

## A real, disclosed weakness in the keyword lane

Postgres's default tokenizer splits `2026-06-30` into lexemes like `-06` and `-30` (the hyphen sticks to the lexeme). A natural-language query — "June 30" or even the literal string "2026-06-30" — doesn't reliably reproduce those tokens, so `keyword_search` is measurably weak at finding a specific ISO-formatted date in this corpus. This is documented in the code and in [Findings](Findings) rather than hidden, because it's the actual, concrete argument for fusing three lanes instead of trusting one — vector search's semantic match picks up most of the slack.

## `retrieval/assemble.py` — the diagram's last box, literally

Four named steps, matching the reference diagram's `ASSEMBLE WINDOW` box:

1. **COMPRESS** — truncate each document to a character budget, breaking on a sentence boundary where possible.
2. **ISOLATE** — every document stays its own attributed block (`[doc_type | ref: ...]`), never blended into unattributed prose a model could cite without a traceable source.
3. **TRIM** — drop past a total-window character budget once compressed and isolated.
4. **FILTER** — the load-bearing step. For each surviving document, a **live** lookup against `catalog/warehouse.duckdb`:
   - `violation_summary` docs: check `mart_violation_volatility` for `implausible_rows` (→ **drop**, data-entry corruption, don't cite this count at all) or `likely_still_settling`/`was_revised` (→ **annotate** with a trust-warning line).
   - Any document tagged with a source table: check `governance.freshness_state` — ERROR → **drop**, WARN → **annotate**.

`trust_layer=False` skips step 4 entirely — COMPRESS/ISOLATE/TRIM still run, so what's being compared against `trust_layer=True` is FILTER *alone*, not the whole pipeline.

## The proof, unstaged

```bash
make phase3
make retrieve Q="Is the DNC complaint count for 2026-06-30 solid, or could it still change?"
```

RRF fusion returns 6 documents. With the trust layer off, all six read as flat, equally confident prose. With it on:

```
[violation_summary | ref: 2026-06-27]  [TRUST WARNING: already revised by 30 separate deliveries]
[violation_summary | ref: 2026-04-02]  [TRUST WARNING: already revised by 14 separate deliveries]
[violation_summary | ref: 2020-07-30]  [TRUST WARNING: already revised by 2 separate deliveries]
[violation_summary | ref: 2026-05-16]  [TRUST WARNING: already revised by 13 separate deliveries]
[governance_note | ref: lake.dnc_complaints.anomaly]  [TRUST WARNING: source WARN on freshness]

  DROPPED: DNC complaints on 2026-07-30 -- contains 2 row(s) with a provably
  impossible violation date (data-entry corruption) -- do not cite this count
```

**That drop was not engineered into the demo.** `2026-07-30` is a real partition carrying 2 of the corpus's 25 genuinely-corrupt rows (see [Findings](Findings) #3). An ordinary question about a nearby date pulled it into the RRF fusion window organically, and `FILTER` caught it using the exact same live lookup [Phase 2](Phase-2-Contract-Layer)'s `catalog/ask.py` uses for one hand-picked date. This is what "the FILTER step drops context whose backing table has breached its freshness contract" looks like when it isn't a slide.

## `retrieval/ask_agent.py`

Runs a question through the full pipeline twice and prints both assembled context windows side by side — the single entry point that demonstrates everything above end to end.

**See also:** [Phase 2](Phase-2-Contract-Layer) for the governance tables FILTER reads · [Findings](Findings) for the full numeric picture · [Bugs & Gotchas](Bugs-and-Gotchas) for the graph-scoping and tokenizer issues found while building this.
