# Spreadsheets (Excel)

Applies to every workbook: models, data extracts, backups and analysis files.

## Fonts (hard rule)

All **Arial**. Set Arial in the workbook theme fonts (Page Layout > Fonts), not just cell by cell.

| Element | Size | Style |
|---|---|---|
| **Data cells** | **10pt** | Regular. Always. |
| Column headers | 10pt | Bold |
| Section headers (row blocks) | 12pt | Bold |
| Sheet title (cell A1) | 16pt | Bold |
| Sheet subtitle (A2: purpose, scale, currency) | 10pt | Italic |

## Sheet order

Separate sheets by job (FAST Standard; ICAEW Principle 9). Flow runs from inputs to calculations to outputs.

| Order | Sheet | Holds |
|---|---|---|
| 1 | **Cover** | Title, purpose, owner, version, date, status (Draft / Final), contents |
| 2 | **ReadMe** | How to use it, sign convention, colour legend, units, sources, change log |
| 3 | **Inputs** | All assumptions and hard-coded inputs, each entered once |
| 4 | **Data** | Raw extracts, untouched. One sheet per source if needed |
| 5 | **Calcs** | Workings. More than one sheet if needed (Calc_Revenue, Calc_Costs) |
| 6 | **Outputs** | Tables and charts for the deliverable |
| 7 | **Checks** | All checks and one master check |

For a small file (size S), Cover plus Data plus one Analysis sheet is enough. Keep the raw data separate from the analysis.

**Sheet tab colours** (convention): no colour for Cover and ReadMe, yellow for Inputs, grey for Data, none for Calcs, blue for Outputs, red for Checks.

## Sheet layout

- **A1:** sheet title (16pt bold). **A2:** purpose, scale and currency, for example "USD $K, actuals Jan to Sep, forecast Oct to Dec".
- **Labels** in column B. **Units** in column C. **Timeline** from column E onward.
- **Same column = same period** on every sheet. One period per column. Actuals on the left, forecasts on the right. Label each column "Act" or "Fcst".
- **Freeze panes** below the header rows and to the right of the labels.
- **Gridlines off** on Cover, ReadMe and Outputs. On elsewhere.
- **Group rows and columns.** Never hide them.
- **No merged cells.** Use Center Across Selection.
- **Save with each sheet at A1 and 100% zoom,** with the Cover sheet active.

## Colour coding (font colour)

This is a banking and modelling convention. No standard sets the exact colours.

| Cell holds | Font colour | Fill |
|---|---|---|
| Hard-coded input | **Blue (#0000FF)** | Pale yellow (#FFF2CC) |
| Formula | Black (#000000) | None |
| Link to another sheet | Green (#008000) | None |
| Link to another file | Red (#C00000) | None. Avoid external links where possible |
| Check result | Black | Green when OK, red when it fails (conditional formatting) |

**Conflict and choice:** some teams use blue font only, with no fill. **We use blue font plus a pale yellow fill,** so inputs stand out when printed. Put the legend on the ReadMe. A blue formula does not become an input, so colour is not a substitute for structure (ICAEW).

## Number formats

| Use | Format string | Shows |
|---|---|---|
| Amounts, no decimals | `#,##0_);(#,##0);"-"_)` | 1,250 / (1,250) / - |
| Amounts, 1 decimal | `#,##0.0_);(#,##0.0);"-"_)` | 1,250.5 |
| Percent | `0.0%_);(0.0%);"-"_)` | 12.5% / (3.0%) |
| Percentage points | `+0.0" pp";-0.0" pp";"-"` | +2.0 pp |
| Multiples | `0.0"x"` | 3.2x (keeps the cell numeric) |
| Dates in timeline headers | `mmm-yy` | Sep-26 |
| Dates elsewhere | `dd-mmm-yyyy` | 04-Jun-2026 |

- **Negatives in parentheses,** not red. Red is reserved for bad variances and failed checks (IBCS).
- **Units** in the units column or the header: "$K", "%", "#".
- **Same decimals within a row or column.** No spurious precision (ICAEW).

## Sign convention

**Conflict and choice:** some models enter costs as negative numbers, while FAST uses "positive as normal". **We use positive as normal:** revenue and costs are both positive numbers, and the formula decides whether to add or subtract. Variances are signed by impact:

- **favourable:** positive
- **unfavourable:** negative, in parentheses

State the convention on the ReadMe.

## Formulas (ICAEW 20 Principles, 2024)

- **One formula per row,** the same across the whole time series.
- **No hard-coded numbers inside formulas.** Put them in an input cell.
- **Calculate once, reference it.** No repeated calculations.
- **Keep formulas short.** Split long ones into helper rows.
- **No IFERROR(..., 0)** that hides broken references. Trap only the specific error you expect.
- **AI-written formulas** are allowed, but the user runs and checks them. AI never types results as numbers (see `AGENTS.md`).

## Checks sheet

- **One row per check:**
  - totals tie to the source
  - subtotals add up
  - no #N/A or #REF!
  - mapping covers 100% of rows
- **Each check** returns 0 when OK, or TRUE and FALSE.
- **A master check** at the top sums all checks. Link it to the Cover sheet so its status shows there.
- **Conditional formatting:** green when OK, red when it fails.

## Version control (ICAEW Principle 19)

- **File name:** see `packet.md`.
- **Change log** on the ReadMe: date, version, change, by.
- **Old versions** go to an `archive/` subfolder. Don't overwrite them.
