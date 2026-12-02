# Tie-outs and recompute

**What:** prove the numbers match their source, and get the key numbers a second way.

**When:** every project (tie-outs). M and L (recompute).

**Fills:** `check.md` section 2.

## Tie-outs

| Tie | Example |
|---|---|
| **Output to source** | Revenue total = GL total for the same period and entity |
| **Output to trusted figure** | Matches the reported close number or the board pack |
| **Subtotals add up** | Sum of products = total; sum of months = year |
| **Row counts** | Rows in = rows out, after joins and filters (explain any gap) |
| **Across files** | The same number in the summary, tables, charts and workbook |
| **Prior period** | Last month's number has not changed, or the change is explained |

**Record:** the number, what it tied to, and the difference. Write a check formula that shows the difference, for example `=ROUND(A-B,0)`, and link it to the Checks sheet (`style/spreadsheets.md`). A difference you cannot explain is an issue, even if it is small.

## Recompute by a second method (M, L)

Get the 3 to 5 key numbers again, by a different route:
- **Different tool:** a SQL or pivot total vs. the formula total.
- **Different path:** top-down vs. bottom-up; total minus parts vs. sum of parts.
- **Different person:** someone rebuilds one key number from the raw data.

If the two answers differ, find out why before going on.

## Rules

- **AI writes the check formula or query. The user runs it.** AI is never the source of a number.
- **Do not round before tying.** Round only for display.

## Source

- ICAEW Financial Modelling Code (2022): checks and reconciliations.
- FAST Standard: checks sheet and master check.
