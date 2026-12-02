# Data log and quality checks

**What:** record where every number comes from, and check the data is fit before analysing it.

**When:** every project. S needs only the source line and one tie-out.

**Fills:** `build.md` sections 2 and 3.

## Data log

For each extract, record:

| Field | Example |
|---|---|
| Data | Revenue by product, monthly |
| Source / system | ERP general ledger |
| Owner | Accounting |
| Extract date | 04-Oct-2026 |
| Filters | Period Jan to Sep 2026, entity: all |
| Rows | 12,480 |
| File | `data/raw/erp_revenue-by-product_2026-10-04.csv` |

Rule: a system export is not correct just because it came from a system.

## Quality checks

Run these before any analysis. Record each result.

| Check | How | Fail means |
|---|---|---|
| **Tie-out** | The extract total matches a trusted figure: the close report, the published P&L, or last month's reported number | Wrong filters, missing data, or a timing difference |
| **Row count** | Is it as expected vs. last period? | Missing or duplicated data |
| **Blanks** | Count the blanks in key fields | Unmapped or incomplete records |
| **Duplicates** | Count duplicate keys (for example, the same invoice twice) | Double counting |
| **Ranges** | Min and max of key fields. Any negatives, zeros or very large values? | Errors, or real outliers to explain |
| **Periods** | Are all expected periods present, and only once? | Missing months, or the wrong period |
| **Mapping coverage** | % of rows (and %, by value) that found a match in each mapping table | Unmapped items get dropped silently |
| **Definitions** | Do the fields mean what the brief says? (for example, net vs. gross) | Answering a different question |

## Data quality note

Summarise in 3 to 5 lines:
- the checks run
- the issues found
- what was done about them
- what the data can't support

Then give the data gate result: **Fit**, **Fit with limits**, or **Not fit**.

## AI help

The agent may write the check formulas (COUNTIFS, SUMIFS) or a short Python or SQL profiling script. Save scripts in `02-build/scripts/` so they can be rerun. The result is read from the rerun, not typed by the AI.

## Source

- Kandel et al. (2012): 22 of 35 analysts reported missing-data problems. Profiling is a stage in its own right.
- Sambasivan et al. (2021): 92% of practitioners hit "data cascades" from neglected data quality.
- GAO Cost Estimating Guide (2020): assess data reliability.
- CFA Standard V(A): reasonable inquiry into data sources.
