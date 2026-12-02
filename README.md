## Data problems and what I did about them

| File | Problem | Handling |
|---|---|---|
| 10/06 | Stray spaces and mixed case in `campaign_id` and `region` (`"C101  "`, `" West"`, `CENTRAL`, `east`) | Trimmed all text; uppercased IDs, title-cased regions |
| 10/06 | A fully blank row | Dropped |
| 10/06 | 6 rows with blank `conversions` | Kept as null (see judgment calls) |
| 10/07 | File encoded as UTF-16 instead of UTF-8 | Encoding detected from the byte-order mark |
| 10/08 | 6 exact duplicate rows | Dropped, after cleaning so formatting differences can't hide a duplicate |
| 10/09 on | `spend` renamed to `cost`, `currency` column added, `clicks`/`impressions` order swapped | Columns mapped by name, not position; `cost` renamed to `spend`; currency checked to be USD, then dropped |
| 10/10 | Dates as `MM/DD/YYYY`; impressions with thousands separators (`"17,092"`); cost with `$` | Both date formats accepted; `$` and commas stripped before converting |
| 10/11 | Campaign `C999` is not in `campaigns.csv` | Moved to a quarantine table |

## Judgment calls

- **Blank conversions are null, not 0.** Those rows have real clicks and spend, so zero conversions is unlikely, and filling in 0 would present a guess as data. Sums skip nulls, so 10/06 conversions are understated for C101, C102, C103, C106, C107 and C108, and their channels' `cpa` is slightly overstated.
- **C999 is quarantined, not dropped or published.** Dropping it would silently lose $8,146.62 of spend; publishing it would add a row with no name or channel. If it's a real campaign, adding it to `campaigns.csv` and rerunning brings it into gold.
- **Conflicting duplicates stop the pipeline.** None exist here, but if the same date, campaign and region ever arrives with different numbers, there's no safe way to choose one.
- **Files without a currency column are treated as USD**, since the task states spend is in dollars. Any other currency stops the pipeline rather than being added into dollar totals.
- **Ratios are computed from summed totals**, never by averaging smaller ratios, and a zero denominator gives null instead of infinity.

## What I'd do differently in production

- **Run it as a scheduled Databricks job**, triggered when a new file lands, with bronze, silver and gold as Delta tables. The pipeline is already safe to rerun and picks up new files without code changes, so this is mostly wiring.
- **Process incrementally.** Each run rebuilds everything, which is fine for a week of data. In production I'd process only new or restated dates and overwrite just those dates in gold, so late corrections replace earlier data cleanly.
- **Agree a data contract with the partner** on columns, encoding and date format, and check each file on arrival. File-level problems should stop that file and alert someone; row-level problems should go to quarantine so the rest of the day still publishes.
- **Alert on quarantine and nulls.** C999 and the missing conversions both need someone to follow up with the partner, so they shouldn't only be visible in a notebook.