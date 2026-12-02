# Spreadsheet review

**What:** a structured look at the workbook, in layers, from the big picture down to single cells.

**When:** M (structural layer). L (all four layers on high-risk areas).

**Fills:** `check.md` section 3.

## Four layers

| Layer | Look for |
|---|---|
| **Structural** | Sheet order and flow (Inputs, Calcs, Outputs, Checks); inputs in one place; consistent formulas across a row; no hard-codes in formulas; no links to other files |
| **Data** | Data matches the extract in `02-build/data/raw/`; dates and periods right; no stray rows |
| **Analytical** | The logic answers the question; the method matches `build.md` |
| **Detailed** | Cell-by-cell on the high-risk areas: ranges complete, signs right, anchors ($) right |

## Hidden content

Check before anything leaves your hands:
- hidden rows, columns and sheets
- very hidden sheets (VBA editor or Inspect Document)
- external links (Data > Edit Links)
- named ranges that point nowhere
- comments and notes
- pivot caches holding old or extra data
- data beyond the used area (Ctrl+End)

## Red flags

- `IFERROR(..., 0)` or `IFERROR(..., "")` hiding real errors
- a formula that breaks the pattern of its row
- numbers typed over formulas
- a check cell that always shows zero, whatever happens

## Tools

- Excel: Inquire add-in (if available), Show Formulas (Ctrl+`), Trace Precedents, Go To Special (constants, formulas).
- Python: compare totals against the raw extract.

## Source

- ICAEW Financial Modelling Code (2022) and the 20 Principles.
- FAST Standard.
- Panko (1999), spreadsheet error research.
