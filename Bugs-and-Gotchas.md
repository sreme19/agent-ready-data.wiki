# Bugs & Gotchas

An honest log of every real bug hit while building this project, and how it was found and fixed — kept because "we tested it and it worked" is a weaker claim than "here is what broke and what we learned."

## `apache/iceberg-rest-fixture:1.7.1` doesn't exist

**Symptom:** `docker compose up` failed with `failed to resolve reference ... not found`.
**Cause:** that tag was simply never published; the earliest available tag is `1.8.1`.
**Fix:** pinned to `1.9.2` in `docker-compose.yml` after checking Docker Hub's actual tag list.

## DuckDB's Iceberg REST attach defaults to expecting OAuth2

**Symptom:** `ATTACH 'warehouse' (TYPE iceberg, ENDPOINT '...')` failed with `AUTHORIZATION_TYPE is 'oauth2', yet no 'secret' was provided...` — even though the local REST fixture has no real authentication at all.
**Fix:** pass `AUTHORIZATION_TYPE 'none'` explicitly in the attach options. This is used in both the ad hoc verification scripts and `transform/profiles.yml`'s `attach.options`.

## `pgvector`'s `register_vector()` ordering bug

**Symptom:** on a freshly-created (or freshly-nuked) Postgres, `retrieval/build_index.py` failed with `vector type not found in the database`.
**Cause:** `retrieval/db.py`'s `connect()` tried to register the pgvector type *before* `CREATE EXTENSION vector` had ever run — a chicken-and-egg problem, since the original code called `connect()` first and only then ran the schema-creation SQL through that same connection.
**Fix:** split into `ensure_schema()` (its own connection, deliberately **without** `register_vector`, whose only job is to create the extension/schema/table) and `connect()` (assumes the extension already exists). `build_index.py` now calls `ensure_schema()` before the first `connect()`.

## `land/replay_incremental.py` originally nuked the entire stack

**Symptom:** no crash — a correctness/design smell caught by reasoning about the sequence of `make` targets, not by an error message. The original implementation reset for a clean per-file replay by running `docker compose down -v` + `up` + `topics apply`, which wipes **every** volume — including `raw.campaign_attempts` and every dbt/governance artifact already built.
**Fix:** rewrote to drop and recreate **only** the one Iceberg table being replayed (`catalog.drop_table(TABLE_DNC)` + recreate), using pyiceberg's own `drop_table`. This makes `make demo` and `make phase2` safely composable in either order.

## `keyword_search`'s AND semantics zeroed out relevant matches

**Symptom:** a completely reasonable query ("How many DNC complaints were there on June 30, 2026...") returned **zero** keyword-search results, even though several corpus documents are directly about that date.
**Cause:** `plainto_tsquery` ANDs every term together. The query contains "June," which never appears in any document (bodies are written as "On 2026-06-30, the FTC..."), so the AND of all terms — including the always-absent "june" — matched nothing, even though "2026," "complaint," "trust," etc. were all present in the right documents.
**Fix:** switched to an OR-joined `to_tsquery`, built by tokenizing the query in Python and joining terms with `|`. This is a general improvement (a recall-oriented lane feeding RRF fusion should not be hostage to one absent term), not a hack for this specific query.

## Postgres's tokenizer mangles ISO dates

**Symptom:** even with OR semantics fixed, a query using the literal string "2026-06-30" still didn't reliably surface the matching document at the top of keyword results.
**Cause:** Postgres's default English text-search parser tokenizes `2026-06-30` into lexemes like `-06` and `-30` (the hyphen sticks to the lexeme) rather than plain `06`/`30`. A normal query — written with a space, or even copying the literal date string — produces different tokens than what got indexed.
**Resolution:** left visible rather than "fixed" with a workaround, because it's a genuine, disclosed weakness of the keyword lane on this corpus and the honest justification for fusing three retrieval lanes instead of trusting one. Documented in [Phase 3](Phase-3-Retrieval) and [Findings](Findings) #6.

## `graph_search` initially treated columns as lineage nodes

**Symptom:** a query mentioning a column name (e.g. "is `violation_at` reliable?") returned zero graph-search results.
**Cause:** `governance.lineage_edge` nodes are **tables** (`lake.dnc_complaints`, `stg_dnc_complaints`, `mart_violation_volatility`, ...), not columns. The original code tried to `LIKE`-match a column name directly against table-level lineage nodes — a category error that could never succeed.
**Fix:** column-name hits are first resolved to their owning table via `governance.column_contract`, *then* expanded through lineage from that table.

## ...and then `graph_search` flooded RRF with an arbitrary slice of a mart

**Symptom:** after the fix above, a query about `violation_at` correctly resolved through lineage to `mart_violation_volatility` — but then returned an essentially **random** slice of that mart's 634 per-date documents (whichever happened to have the lowest database IDs), diluting the actually-relevant result with noise the RRF fusion then treated as meaningful.
**Cause:** the fix returned *any* document whose `metadata->>'table'` matched a related model, with no further scoping — for a mart with hundreds of rows, "give me some of them" isn't a meaningful graph result.
**Fix:** graph results are deliberately restricted to `column_contract`/`governance_note` documents — the *institutional* knowledge about a related table — never an arbitrary sample of that table's per-date/per-partition summary rows. Finding the right specific date is vector/keyword search's job; graph's distinct contribution is surfacing what's known about a related table even when nothing in that text repeats the query's exact wording.

## The naming inconsistency between `lineage_edge` nodes and hand-written metadata

**Symptom:** `graph_search` returned nothing for a query about `lake.dnc_complaints`, even after the fixes above.
**Cause:** the four hand-written `governance_note` documents in `retrieval/build_index.py` had been given `metadata.table = "raw.dnc_complaints"` (the Iceberg namespace), while `governance.lineage_edge`'s actual node name for that table — set by dbt's own source declaration — is `"lake.dnc_complaints"` (the dbt source alias). Two different names for the same table, only one of which the lineage graph actually contains.
**Fix:** corrected the four hand-written documents' metadata to use the `lake.*` naming, matching what dbt's manifest (and therefore `lineage_edge`) actually produces.

## `LICENSE` + appended dataset attribution broke GitHub's license detector

**Symptom:** after publishing the repo, GitHub reported the license as "Other" instead of "MIT," despite the file starting with the standard MIT text.
**Cause:** a paragraph attributing the FTC/UCI datasets was appended below the MIT boilerplate in the same `LICENSE` file, which is enough to break GitHub's automated license-matching.
**Fix:** kept `LICENSE` as pure, unmodified MIT text; moved the dataset attribution into the README's license section instead, where it also makes the code-vs-data licensing boundary more explicit.
