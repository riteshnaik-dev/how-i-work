# Check plan

**What:** decide which checks to run, based on where errors are most likely and what they would cost.

**When:** the start of every stage 03 (step A1).

**Fills:** `check.md` section 1.

## How

1. **Start from the risk list** in `build.md` section 8.
2. **Add the usual risk spots:**
   - joins and lookups (rows lost or doubled)
   - mappings added after the fact
   - sign conventions
   - units ($K vs. $M, % vs. pp)
   - hard-coded numbers inside formulas
   - anything changed late
   - anything AI wrote
3. **Score each risk:**
   - How likely is an error here? High / Medium / Low.
   - If it is wrong, does it change the decision? Yes / No.
4. **Pick a check** for every risk that is high, or that could change the decision. Use the table below.
5. **Fit the plan to the size** (see the size guide in `STAGE.md`). Note what you chose not to check, and why.

| Risk | Check that catches it | Framework |
|---|---|---|
| Totals wrong, rows lost | Tie-out to source | `tie-outs-and-recompute.md` |
| Formula logic wrong | Recompute by a second method | `tie-outs-and-recompute.md` |
| Structure messy, hidden content | Spreadsheet review | `spreadsheet-review.md` |
| Model does not respond correctly | Delta, zero, extreme tests | `stress-tests.md` |
| Answer odd, or the wrong question answered | Sense check | `sense-check.md` |
| AI made something up | Open every source, test every formula | `ai-output-check.md` |
| Builder blind to own errors | Change of mode, independent reviewer | `self-review.md`, `independent-review.md` |

## Rules

- **Effort follows the decision,** not the hours spent building.
- **Write the plan down before checking.** Checks chosen after the fact tend to be the ones that pass.

## Source

- AQuA Book (HM Treasury, 2025): assurance proportionate to risk and use.
- ICAEW Financial Modelling Code (2022): model review.
