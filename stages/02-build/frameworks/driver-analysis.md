# Driver analysis

**What:** find out why a number changed, or what drives it. This covers questions like "Why did sales increase this month?" and "Why are we over budget?"

**When:** the request asks why something moved, or what makes it up. The variance bridge (section 3) is used only when the question compares against a plan, budget or forecast.

**Fills:** `build.md` sections 5 and 6.

## 1. Set the comparison

Every "why" needs a basis. Confirm it from the brief:
- vs. last period (month, quarter)
- vs. the same period last year (removes seasonality)
- vs. budget or forecast

**Size the change:** the change in $ and %. Is it above the materiality threshold in the brief?

## 2. Drill down by dimension

Split the change by each dimension the data has, one at a time, and see where the change sits:

| Dimension | Ask |
|---|---|
| Product / service | Which products moved most? |
| Customer | A few large customers, or broad-based? |
| Region / division | Concentrated in one place? |
| Channel | New vs. existing customers, direct vs. partner? |
| Time | Spread across the period, or one week or one day? |

**Rule of thumb** (AI view, verify): if one item explains more than half the change, it is the main driver. Then go one level deeper on that item only.

## 3. Split into drivers

For revenue:
- **Volume:** more or fewer units, customers or contracts.
- **Price:** a higher or lower price per unit.
- **Mix:** a shift toward higher- or lower-priced products.
- **One-off:** an unusual deal, credit or correction.
- **Timing:** revenue moved between periods (a deal slip, a billing date).
- **FX:** currency movements, if relevant.

For costs:
- **volume:** more people, campaigns or units
- **rate:** salary, vendor rate
- **timing**
- **one-off**
- **coding:** booked to the wrong account or department

### Price-volume bridge (common convention)

For one product, comparing actual (A) with basis (B):

| Effect | Formula |
|---|---|
| Volume | (Units A − Units B) × Price B |
| Price | (Price A − Price B) × Units A |
| Check | Volume + Price = Revenue A − Revenue B |

With several products, add a **mix** effect: the change caused by a shift in the share of each product at basis prices.

**Method choice:** the order of effects changes the split. Volume first, then price, is the most common convention. State the order used. For a new method, run `learn-the-method.md` first.

## 4. One-off or continuing?

For each driver, decide whether it will repeat next period. This is usually what the decision maker needs. Mark each driver **one-off**, **continuing** or **unclear**.

## 5. Test the explanations

Compare against the expected answer and the competing explanations in the brief. Look for data that would rule each one out, not only data that supports it.

## Output

A short table, largest driver first:

| Driver | $ effect | % of change | One-off / continuing | Evidence |
|---|---|---|---|---|

The drivers must add up to the total change. Show "other" for the remainder.

## Source

- AFP variance analysis guidance (2026): split net variances into price, volume, mix, timing and one-off, because a net figure can hide two large movements.
- IBCS: variance notation.
- Price-volume-mix formulas are common FP&A convention; no single standard sets the order of effects.
