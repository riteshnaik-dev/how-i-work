# Stage 02: Build

**Status:** draft. Not fully built. The agent may run it in basic mode by following the Goal, the steps and `output-template.md`.

**Goal:** get the data, check it is fit for use, and do the analysis that answers the key question from stage 01.

**Input:** `01-understand/brief.md` (especially sections 8, 9 and 15) and the research in `01-understand/research/`.

**Output:** `02-build/build.md` plus working files (Excel, SQL, Python) in `02-build/`.

## Basic-mode steps

1. **Collect.** Get the data listed in the brief. Record source, owner, extract date and filters for each.
2. **Inspect.** Run these checks:
   - Row counts.
   - Blanks and duplicates.
   - Ranges and outliers.
   - Tie the totals to a trusted figure, such as the GL close or a published report.
   - If the data breaks the scope, stop and loop back to stage 01.
3. **Prepare.** Clean and join the data in a separate step or file. Keep the raw extract untouched. Log every exclusion and adjustment.
4. **Analyse.**
   - Start simple: totals, comparisons, a bridge.
   - Work down the issue tree in rank order.
   - Test the expected answer and the competing explanations.
5. **Record choices.** List every analytic choice and assumption.

## Style

Working files follow `style/spreadsheets.md`: Arial, data in Arial 10, the standard sheet order, colour coding, number formats and a Checks sheet.

## AI rule for this stage

AI writes formulas, SQL and Python. The user runs them. AI never types a result as a number without a rerunnable source.

## Frameworks planned (to build)

| Area | Frameworks |
|---|---|
| Data | Source log, data quality checks, reconciliation to trusted totals |
| Variance | Variance bridge, price-volume-mix, one-off vs. continuing |
| Forecast | Run-rate plus known changes, driver-based forecast, seasonality |
| Business case | NPV / IRR / payback, scenarios, sensitivity |
| Model | Inputs-calcs-outputs layout, check sheet (FAST and ICAEW principles) |
| Deep dive | Desk research plan, competitor benchmarking, SWOT, Porter's five forces, PESTEL, customer interviews |
