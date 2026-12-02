# Metric specification

**What:** define each metric exactly, before building it: formula, source, level, refresh. This stops two people calculating "the same" metric differently.

**When:**
- building a set of metrics (a model, a new function, a recurring report)
- any metric that will be reported more than once

**Fills:** `build.md` section 1 (as part of the plan), plus a Metric Definitions sheet in the workbook.

## Spec table (one row per metric)

| Field | Example |
|---|---|
| Metric | Net revenue retention (NRR) |
| Purpose | Shows whether existing customers grow or shrink |
| Formula | (Starting ARR + expansion − contraction − churn) / Starting ARR |
| Numerator source | ARR snapshot by account, month end |
| Denominator source | Same, 12 months earlier |
| Level | Division, vertical, product type |
| Period | Trailing 12 months, refreshed monthly |
| Unit / format | %, 1 decimal |
| Owner | FP&A |
| Data available? | Yes / Proxy / No (gap) |
| Known caveats | Excludes one-time revenue |
| Definition source | Research file or glossary entry |

## Rules

- **Only metrics with data** (from the brief's data check) get built. Others stay on the gap list, with their spec, ready for when data exists.
- **Cite a source for each formula,** from the research or an agreed glossary. If there is no source, label it "AI view, verify".
- **One definition per metric.** Add agreed definitions to `_workspace/glossary.md`.
- **Mind similar measures.** Revenue, ARR and bookings are not the same. The spec says which one is used, and why.
- **Refresh:** if the metric is recurring, the spec says how it is refreshed and where the inputs come from each month.

## Source

- AFP, Managing Ad Hoc Requests (2026): agree metric definitions (calculation, source, owner, frequency).
- ICAEW Financial Modelling Code: document definitions inside the model.
