# Data Sources

Both datasets are auth-free — no Kaggle account, no API key — which matters beyond convenience: anyone cloning this repo can run it without a token, and there's nothing to leak in CI.

## FTC Do-Not-Call complaint data

- **URL pattern:** `https://www.ftc.gov/sites/default/files/DNC_Complaint_Numbers_YYYY-MM-DD.csv`
- **License:** public domain (U.S. federal government data)
- **Cadence:** one file per business day, roughly noon Eastern. Weekend/holiday complaints fold into the next business day's file.
- **Size:** ~1 MB and ~10,000 rows per file
- **Columns:** `Company_Phone_Number, Created_Date, Violation_Date, Consumer_City, Consumer_State, Consumer_Area_Code, Subject, Recorded_Message_Or_Robocall`
- **Verified reachable** back to at least 2022-07-21.

### Known traps

- **`ftc.gov/developer/*` documentation pages 403 on unrecognized user agents** (bot protection). The data files themselves are not gated the same way — a normal browser-shaped `User-Agent` header is enough.
- **A "no file today" response is a Drupal 404 HTML page, not a bare HTTP 404 status.** `ingest/sources/ftc_dnc.py` checks the response body for HTML markers rather than trusting the status code alone.
- **There's also a JSON API** at `https://api.ftc.gov/v0/dnc-complaints` that accepts the literal string `DEMO_KEY` and holds more history than the daily CSVs. Its `DEMO_KEY` responses appeared to have **shifted field labels** in testing (dates showing up in `company-phone-number`, a company name in `consumer-city`) — this repo uses the CSVs, which were clean, and flags the API as needing re-verification before anyone relies on it.
- **`Violation_Date` and `Created_Date` don't declare a timezone.** See [Findings](Findings) #3 — this is the source of the "undeclared timezone" finding, arguably the most important trap in the whole feed.

## UCI Bank Marketing

- **URL:** `https://archive.ics.uci.edu/static/public/222/bank+marketing.zip` (nested zips — the file wanted is `bank-additional/bank-additional-full.csv` inside `bank-additional.zip`)
- **License:** CC BY 4.0
- **Citation:** Moro, S., Rita, P., & Cortez, P. (2014). Bank Marketing. UCI Machine Learning Repository. [DOI 10.24432/C5K306](https://doi.org/10.24432/C5K306)
- **Rows:** 41,188 real telemarketing contact attempts, documented campaign span May 2008 – November 2010
- **Same underlying data** as the various "Bank Marketing" datasets listed on Kaggle, but reachable with no account.

### Known traps

- **No year, no day-of-month in the source.** Only `month` ("may") and `day_of_week` ("mon") labels. Timestamps are reconstructed — see [Phase 1](Phase-1-Ingest-and-Landing) for how, and why time-of-day specifically is synthetic and should never be used for a compliance/calling-window check.
- **No shared key with the FTC feed.** Different country, no phone numbers in the bank data, no US area codes. `mart_campaign_reach` is deliberately never joined to the DNC complaints side for exactly this reason — see [Phase 2](Phase-2-Contract-Layer).

## Why these two specifically

The FTC feed is the harder and more realistic of the two: it's a genuinely late-arriving, retroactively-revised event stream with a data-quality problem baked in (the timezone finding), which is the hardest and most honest thing to build a "can an agent tell this is stale" demo against. Bank Marketing supplies the second, structurally different data-quality problem — reconstructed rather than late-arriving data — so the project demonstrates two distinct kinds of "the data isn't what it looks like," not the same one twice.
