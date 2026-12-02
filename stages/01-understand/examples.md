# Stage 01 examples

These examples use a made-up mid-size B2B software company. Copy the style, not the facts.

---

## Example A: Variance, size M (full brief)

# 01 Understand: q3-marketing-overspend

**Status:** Confirmed by requester on 2026-10-08
**Size:** M
**Type:** Variance

## 1. Request (word for word)

> "Hey, marketing looks way over for Q3. Can you dig in before Friday?"

- **From:** VP Finance
- **Channel:** chat
- **Received:** 2026-10-07

## 2. One-line summary

The VP Finance needs the drivers of the Q3 marketing overspend to decide whether to cut Q4 marketing spend, by the Friday leadership review.

## 3. Classification

- **Type:** Variance. The ask is to explain actual vs. budget.
- **Size:** M. It goes to leadership, but the decision is not final and the scope is one department.
- **Repeat request?** No.

## 4. Decision

| Item | Answer | Tag |
|---|---|---|
| Decision this supports | Cut or reallocate Q4 marketing spend | [C] |
| Decision owner | CFO, with the CMO | [C] |
| Needed by | Friday 10 Oct, 9am | [C] |
| What changes based on the answer | One-off overspend: no cut. Ongoing: Q4 cut of about the run-rate gap. | [A] |
| Precision needed | Nearest $10K | [C] |

## 5. Key question

- **Situation:** the Q3 marketing budget was $4.0M (budget v2).
- **Complication:** actuals are tracking about $0.5M over, and Q4 plans are being set now.
- **Key question:** What drove the Q3 marketing overspend, and how much of it will continue into Q4?

## 6. Scope and definitions

| Item | Answer | Tag |
|---|---|---|
| In scope | Marketing department, all cost accounts | [C] |
| Out of scope | Sales commissions, headcount planning | [C] |
| Period(s) | Q3 2026 actuals, July to Sept | [C] |
| Entities | All regions | [C] |
| Comparison basis | Budget v2 (not the Q2 reforecast) | [C] |
| Key metrics | Total marketing opex, management view, before allocations | [C] |
| Currency / units | USD, $K | [C] |
| Materiality threshold | Explain lines over $25K or 10% | [A] |
| Must-use sources | GL actuals after Q3 close, budget v2 file | [C] |

## 7. Output

| Item | Answer | Tag |
|---|---|---|
| Format | One-page summary plus Excel backup | [C] |
| Audience | CFO, CMO | [C] |
| Length | One page, 3 to 5 drivers | [C] |

## 8. Issue tree and hypotheses

**Branches:**
1. Volume: more campaigns or events than planned
2. Rate: higher agency or media rates
3. Timing: Q4 spend pulled into Q3 (ranked high)
4. One-off: the trade show not in budget v2 (ranked high)
5. Coding: costs booked to marketing in error

**Expected answer:** most of the gap is the unbudgeted trade show (about $250K) plus Q4 media pulled forward. Little of it continues into Q4.

**Competing explanations:**

| Explanation | Data that would tell it apart |
|---|---|
| Agency rates went up for good | Rate per hour or per campaign vs. the contract, by month |
| Costs miscoded from Sales | GL detail by vendor and cost centre |

## 9. First view of data needed

| Data | Likely source / owner | Status |
|---|---|---|
| GL detail, Q3, marketing cost centres | ERP / accounting | After close on 6 Oct |
| Budget v2 by account and month | FP&A planning file | Available |
| Campaign calendar | Marketing ops | Requested |

## 12. Time box and check-ins

- **Time box:** 6 hours. Basis: gut of 4 hours x 1.5, with no history yet.
- **Escalation rule:** if a data problem appears or work runs 25% over the time box, tell the requester the same day.

## 13. Open questions

| Question | Who answers | Due |
|---|---|---|
| Was the trade show approved outside the budget? | Marketing ops | Wed |

## 14. Read-back

**Message sent:**

> To make sure I get this right:
> - Purpose: help decide whether to cut Q4 marketing spend.
> - Output: one-page summary of the main drivers, plus the Excel backup.
> - Scope: Q3 actuals vs. budget v2, all regions, management view.
> - Deadline: Thursday 5pm, ahead of Friday's review.
> - Assumptions: I'll explain lines over $25K or 10%.
>
> Let me know if anything is off.

**Reply:** "Yes, and please show what continues into Q4." This was added to the key question.

## 15. Hand-off to 02 Build

1. Pull Q3 GL detail for the marketing cost centres. Tie the total to the close.
2. Build the variance bridge: budget v2 to actual, by the branches above.
3. Check the trade show approval and the media timing first. These are the top-ranked branches.
4. Split each driver into one-off vs. continuing for the Q4 view.

---

## Example B: Data pull, size S (short brief)

**Request:** "What was our net revenue retention last quarter? Need it for a slide."

| Item | Answer | Tag |
|---|---|---|
| Decision | None. Inform: the board slide on customer health | [C] |
| Needed by | Today, 3pm | [C] |
| Period | Q3 2026 | [C] |
| Definition | NRR, trailing 12 months, ARR basis, as in `glossary.md` | [C] |
| Format | One number plus a one-line footnote | [C] |
| Time box | 1 hour | [A] |

**Read-back:**

> Quick check: you need Q3 NRR on a trailing 12-month ARR basis, same definition as last board pack, by 3pm, for the customer health slide. I'll send the number with a footnote. Right?

---

## Example C: Deep dive, size L (key parts only)

**Request:** "Leadership wants to understand if we should move to usage-based pricing. Can you lead the research?"

- **Key question:** Is usage-based pricing driving our lower win rate, and what would a switch mean for revenue and margin over the next 2 years?
- **Branches:**
  - market: who uses which model, and the trend
  - customers: what buyers prefer, from win/loss data
  - competitors: pricing moves and their results
  - us: revenue and margin impact under 2 or 3 pricing scenarios
  - risks: migration, revenue volatility
- **Frameworks for stage 02:** competitor benchmarking, pricing scenario model, SWOT on the switch.
- **Stakeholders:**
  - decides: CEO and CFO
  - uses: CRO, CPO
  - provides data: RevOps, Product analytics
  - reviews: Head of FP&A
  - affected: Sales compensation
- **Pre-mortem, top 3:**
  1. Win/loss data is too thin. Prevention: agree 15 customer interviews early.
  2. Sales pushback. Prevention: CRO check-in at the midpoint.
  3. The model is seen as a sales pitch for one option. Prevention: show do-nothing and hybrid scenarios too.
- **Check-ins:** after research (week 2), draft (week 4).
