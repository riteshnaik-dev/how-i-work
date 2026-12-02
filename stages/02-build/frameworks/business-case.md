# Business case

**What:** evaluate whether an investment or option is worth doing, with financials, risks and alternatives.

**When:** "Should we invest in X?", "What is the ROI of Y?", "Which option is better?"

**Fills:** `build.md` sections 5 and 7.

## Structure

1. **Options:** always include "do nothing" as the baseline, plus 1 to 3 real alternatives.
2. **Incremental cash flows:** only what changes because of the decision, compared with doing nothing.
   - **Benefits:** revenue, savings, avoided costs.
   - **Costs:** one-time (implementation) and ongoing (run costs, people).
   - **Timing:** when each starts, including the ramp-up.
   - **Exclude sunk costs:** money already spent doesn't count.
3. **Measures:**

| Measure | Formula / meaning | Note |
|---|---|---|
| **NPV** | Present value of incremental cash flows, at the discount rate | The main measure. Positive = creates value |
| **IRR** | The discount rate where NPV = 0 | Easy to compare. Can mislead with unusual cash flows |
| **Payback** | Months or years until cumulative cash flow turns positive | Simple, but ignores everything after payback |
| **ROI** | (Total benefit − total cost) / total cost | Common, but ignores timing |

4. **Discount rate:** use the rate finance sets (the hurdle rate or WACC). Ask for it. Don't assume it.
5. **Horizon:** state it (for example, 3 or 5 years) and why.
6. **Risks and sensitivity:** run `sensitivity-and-scenarios.md` on the biggest assumptions. Show the break-even: how wrong can the key assumption be before NPV turns negative?
7. **Non-financial factors:** strategic fit, risk and capacity, listed separately.

## Watch for

- **Optimism bias:** benefits too high, costs and timelines too low. Compare with past similar projects where possible.
- **Double counting** benefits across options.
- **Costs left out:** training, support, licences, the internal time of the people involved.

## Source

- Standard corporate finance (NPV as the primary rule).
- GAO Cost Estimating Guide (2020): sensitivity, risk and uncertainty analysis.
- Flyvbjerg (2006): reference-class forecasting against optimism bias.
