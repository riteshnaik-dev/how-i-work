# Stage 02 examples

These examples use a made-up mid-size B2B software company. Copy the style, not the facts.

---

## Example A: "Why did sales increase this month?" (size M, Breakdown)

# 02 Build: sept-sales-increase

**Status:** Approved on 2026-10-06
**Deliverable type:** Breakdown

## 1. Build plan

| Branch | Analysis | Data | Tool | Framework |
|---|---|---|---|---|
| Which products? | Sales by product, Sep vs. Aug and vs. budget | Revenue by product, monthly | Excel | Driver analysis |
| Price or volume? | Units and average price by product | Units and revenue by product | Excel | Driver analysis |
| One-off? | Top 10 deals in Sep vs. the monthly average | Deal list from CRM | Excel | none |

**Tool choice and why:** Excel. The data is small, and the requester wants to see the logic.
**Files:** `2026-10-06_sept-sales-increase_analysis_v1.0.xlsx`, with sheets Cover, Data, Analysis, Checks.

## 2. Data sources

| Data | Source | Owner | Extract date | Filters | Rows | File |
|---|---|---|---|---|---|---|
| Revenue by product | ERP GL | Accounting | 04-Oct-2026 | Jul to Sep 2026 | 1,240 | `erp_revenue-by-product_2026-10-04.csv` |
| Deals closed | CRM | Sales ops | 04-Oct-2026 | Closed won, Aug to Sep | 312 | `crm_deals_2026-10-04.csv` |

## 3. Data quality

| Check | Result | Action |
|---|---|---|
| Tie-out to close report | Sep total matches to $0 | none |
| Duplicates | 2 duplicate invoice lines ($4K) | Flagged; immaterial, kept as is and noted |
| Mapping coverage | 100% of rows mapped to a product | none |

**Data gate:** Fit

## 5. Findings

### Which products?
- **Finding:** Product B explains $310K of the $420K increase vs. August (74%).
- **Evidence:** Analysis tab, B5:F12.
- **How sure:** High. It ties to the GL.

### Price or volume?
- **Finding:** For Product B, about $260K is volume (more seats) and $50K is price (a list price rise from 1 Sep).
- **Evidence:** Analysis tab, H5:L12 (volume first, then price).
- **How sure:** Medium. The split depends on the order of effects.

### One-off?
- **Finding:** One deal ($180K) is a multi-year prepayment recognised in September. It is not expected to repeat.
- **Evidence:** Deals tab, row 14.
- **How sure:** High.

## 6. Expected answer vs. what the data shows

| Explanation | Result | Evidence |
|---|---|---|
| Expected: the price rise drove it | Ruled out as the main driver (only $50K) | H5:L12 |
| Competing: one large deal | Supported, $180K one-off | Deals row 14 |

## 8. Hand-off to 03 Check

| Item | Why it is risky | Where |
|---|---|---|
| The price/volume split | Depends on method order | Analysis H5:L12 |
| One-off classification | A judgement call | Deals row 14 |

---

## Example B: "What was Q3 NRR?" (size S, Number)

- **Build plan:**
  - NRR, trailing 12 months, from the ARR snapshots.
  - Definition from the glossary.
  - Tool: Excel.
  - Framework: none.
- **Data:** ARR snapshot by account, Sep 2025 and Sep 2026 (`billing_arr-snapshot_2026-10-02.csv`).
- **Check:** the starting ARR ties to last year's reported figure.
- **Finding:** NRR from the formula in Analysis!C8, checked against the prior quarter's trend.
- **Hand-off:** recheck the churn classification for 3 accounts that moved to a new parent.
