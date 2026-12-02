# Charts

Applies to charts in Excel, Word and slides. Font: **Arial** for all chart text. Size 9 to 10pt in documents and 12 to 14pt on slides.

## Pick the right chart

| Comparing | Use | Avoid |
|---|---|---|
| Over time | Column chart (few periods) or line chart (many periods). Time runs left to right | Horizontal bars for time |
| Across categories (region, product) | Horizontal bar chart, sorted by size | Pie charts with more than 5 slices |
| Plan vs. actual vs. forecast | Columns using IBCS notation (below) | Separate colours per scenario |
| From one total to another (bridge) | Waterfall | Stacked columns |
| Parts of a whole | Stacked bar (4 segments max) or a pie (5 slices max, meaningful whole) | 3D |
| Two measures | Two charts side by side | Dual axes |

(IBCS; Analysis Function, 2022)

## Scenario notation (IBCS)

For plan vs. actual reporting, the scenario is shown by the fill pattern, not by colour:

| Scenario | Code | Look |
|---|---|---|
| Actual | AC | Solid dark grey (#404040) |
| Prior year | PY | Solid light grey (#BFBFBF) |
| Budget / Plan | BU / PL | Outline only: white fill, dark grey border |
| Forecast | FC | Hatched: dark grey stripes |

**Variances:** green (#326405) = good, red (#B30000) = bad, judged by business impact, not by sign. Higher cost is red. Show a + or - sign on every variance.

## Colours for everything else

Use the colour-blind-safe palette from the UK Analysis Function (2021, updated 2026), in this order:

| Order | Colour | Hex |
|---|---|---|
| 1 | Dark blue | #12436D |
| 2 | Turquoise | #28A197 |
| 3 | Dark pink | #801650 |
| 4 | Orange | #F46A25 |
| Extra, only if essential | Dark grey / light purple | #3D3D3D / #A285D1 |

- **No more than 4 colours** in one chart.
- **Highlight one thing:** #12436D for the focus, #BFBFBF grey for the rest.
- **Sequential scales** (light to dark): #ADD1F1, #6BACE6, #2073BC, #12436D, #092135. Use #F2F2F2 for no data.
- **Never rely on colour alone.** Check the chart in greyscale.
- **Brand override:** `_workspace/brand.md` may replace this palette. If it does, check it is still colour-blind safe.

**Conflict and choice:** IBCS uses greys plus green and red, while the Analysis Function uses a colour palette. **We use IBCS for plan vs. actual and variance charts, and the palette for everything else.**

## Titles and labels

- **Headline** states the message: "Q3 marketing overspend is mostly one-off".
- **Subtitle** names the measure, unit and period: "Marketing spend vs. budget, $K, Q3 2026".
- **Label series directly** at the end of the line or bar. Avoid legends where possible.
- **Data labels** on bars and columns are fine. Don't add an axis as well as labels unless needed.
- **Horizontal text only.**
- **Source line** below the chart (8pt): "Source: [dataset], [system or owner], [date of extract]."

## Axes and gridlines

- **Bar and column axes start at zero.** Never break them.
- **Line charts** may start above zero. Mark the break clearly.
- **Gridlines:** light grey (#D9D9D9), about 5 or fewer, or none.
- **No 3D, shadows, gradients or background fills.**
- **Line charts:** at most 4 lines. Don't join lines across missing data.

(Analysis Function, "Data visualisation: charts", 2022)
