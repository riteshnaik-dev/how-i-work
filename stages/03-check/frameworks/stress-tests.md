# Stress tests

**What:** push the inputs and see whether the outputs move the way they should. It finds formula errors that a reread misses.

**When:** M and L, on the 3 to 5 key inputs.

**Fills:** `check.md` section 3.

## Tests

| Test | Do this | Expect |
|---|---|---|
| **Delta** | Move one input by 1% | Output moves in the right direction by a sensible amount |
| **Zero** | Set an input to 0 | No errors; the output drops as logic says |
| **Extreme** | Set an input to 10 times normal, or negative | No silent nonsense; a flag if it is out of range |
| **Sign** | Flip a cost to positive | The result moves the opposite way |
| **Unit** | Check $K vs. $M, months vs. years, % vs. pp | Labels and maths agree |
| **Reset** | Put every input back | The output returns to the base exactly |

## How

1. Save a copy, or note the base inputs first.
2. Change one input at a time.
3. Record the input, the change, the expected move and the actual move.
4. Put everything back. Confirm the base result is unchanged.

## Rules

- **Write what you expect before you change anything.** Otherwise any result looks fine.
- **A surprise is an issue** until it is explained.

## Source

- GAO Cost Estimating Guide (2020): sensitivity analysis.
- ICAEW Financial Modelling Code (2022): model testing.
