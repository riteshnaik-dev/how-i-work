# Stage 03 examples

These examples use a made-up mid-size B2B software company. Copy the style, not the facts. They follow the stage 02 examples.

---

## Example A: "Why did sales increase this month?" (size M)

# 03 Check: sept-sales-increase

**Status:** Approved on 2026-10-07
**Size:** M

## 1. Check plan

| Risk | Check | Who | Status |
|---|---|---|---|
| Totals wrong | Tie-out to the close report | Analyst | Done |
| Price/volume split depends on order | Recompute with price first | Analyst | Done |
| One-off classification is a judgement | Confirm with sales ops | Analyst | Done |
| Product mapping | Tie product totals to the ERP report | Analyst | Done |
| AI-written SUMIFS formulas | Test on one product by hand | Analyst | Done |

## 2. Tie-outs and recompute

| Number | Tied to | Difference | Second method result | OK? |
|---|---|---|---|---|
| Sep revenue total | Close report | $0 | Pivot total, same | Yes |
| Increase vs. Aug ($420K) | Close report, Aug and Sep | $0 | Sum of product changes, same | Yes |
| Product B volume effect ($260K) | n/a | n/a | Price first: $255K | Yes (method note) |

**Cross-file consistency:** one issue: the summary said $410K; the workbook says $420K. Fixed.

## 3. Spreadsheet review and stress tests

| Review / test | What was looked at | Result |
|---|---|---|
| Structural review | Sheet flow, hard-codes | 1 hard-coded price in Analysis!J7, moved to Inputs |
| Hidden rows / sheets / links | Whole workbook | 1 hidden test sheet, deleted |
| Delta test (+1% Product B units) | Volume effect | Moved up $2.6K as expected |

## 4. AI-touched items

| Item | Type | How checked | OK? |
|---|---|---|---|
| SUMIFS by product | Formula | Hand-calculated one product | Yes |
| Draft commentary | Text | Every number matched to the workbook | 1 wrong number, fixed |

**Critic pass:** 07-Oct-2026, fresh session. 7 leads raised, 2 real (the hard-code and the $410K).

## 5. Validation

- **Answers the key question?** Yes: which products, price or volume, and one-off.
- **Sense check:** Product B was already growing for 3 months; the trend supports the volume finding.
- **Competing explanations tested?** Yes, the large-deal explanation was confirmed.
- **Self-review mode:** overnight break, then checked backwards from the summary.

## 6. Issue log

| # | Issue | Severity | Where | Fix | Rechecked? |
|---|---|---|---|---|---|
| 1 | Summary says $410K, workbook $420K | Major | Summary | Corrected to $420K | Yes |
| 2 | Hard-coded price | Minor | Analysis!J7 | Moved to Inputs | Yes |
| 3 | Hidden test sheet | Minor | Sheet "test2" | Deleted | Yes |

## 8. Known limits

- Deal classification relies on CRM notes; contracts were not read.

## 9. Confidence

**High,** because the totals tie to the close report and the main finding holds under a second method.

---

## Example B: "What was Q3 NRR?" (size S)

- **Check plan:** tie-out, sense check, self-review after a break.
- **Tie-out:** starting ARR ties to last year's reported figure.
- **Sense check:** NRR within 2 points of the last 4 quarters.
- **Issue:** 3 accounts that moved to a new parent were counted as churn and new. Reclassified (Major). Rechecked.
- **Limits:** no second method (size S).
- **Confidence:** Medium-high.
