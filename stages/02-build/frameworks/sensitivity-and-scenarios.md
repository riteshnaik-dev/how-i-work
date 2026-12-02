# Sensitivity and scenarios

**What:** show how much the answer moves when key assumptions change, so the decision maker knows how firm it is.

**When:** results depend on uncertain assumptions. Optional for M. Expected for L, forecasts and business cases.

**Fills:** `build.md` section 7.

## Sensitivity (one assumption at a time)

1. **List the 3 to 5 assumptions** that matter most.
2. **Move each one** by a realistic range, for example ±10%, or the low and high of history. Hold the others fixed.
3. **Record how much the answer moves.**
4. **Rank them.** A tornado chart shows the biggest swing at the top (`style/charts.md`).

**Delta test:** move one input by 1% and check the output moves in the right direction by a sensible amount. This also catches formula errors.

## Scenarios (several assumptions together)

| Scenario | Meaning |
|---|---|
| **Base** | Most likely, using the agreed assumptions |
| **Downside** | A realistic bad case: assumptions that tend to go wrong together |
| **Upside** | A realistic good case |

**Rules**
- **Keep each scenario coherent:** for example, lower volume often comes with more discounting.
- **Put all scenario inputs on the Inputs sheet** with a selector. No copied workbooks.
- **Name what has to be true** for each scenario.

## Break-even

For a decision, find the value of the key assumption at which the answer flips: NPV = 0, or margin = target. It is often more useful than a range.

## Presenting

Give the answer as a **range with the base case**: "about $2.4M (range $2.0M to $2.9M)". Numeric ranges keep trust better than vague words (van der Bles et al. 2020).

## Source

- GAO Cost Estimating Guide (2020): sensitivity, risk and uncertainty analysis.
- AQuA Book (2025): uncertainty analysis proportionate to the decision.
- van der Bles et al. (2020), PNAS.
