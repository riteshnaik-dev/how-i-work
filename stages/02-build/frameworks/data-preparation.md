# Data preparation

**What:** turn raw extracts into an analysis-ready table: clean, join, map and derive fields. Log every step, so anyone can repeat it.

**When:** the data needs cleaning, joining several sources, or mapping (for example, account to product).

**Fills:** `build.md` section 4.

## Rules

1. **Raw stays raw.** Never edit files in `data/raw/`. Work on a copy, or in a separate sheet or script.
2. **Log every step:** what changed, how many rows were affected, and why.
3. **Joins:**
   - State the key, for example the account ID.
   - After each join, check the row count and the total value before and after.
   - A join that adds rows has duplicate keys.
   - A join that drops value has missing keys.
4. **Mapping tables:**
   - Keep them in their own file or sheet, with an owner and a version date.
   - Report coverage: the % of rows and % of value that mapped.
   - Unmapped items go to an "Unmapped" bucket. Never drop them.
5. **Exclusions:** each one is listed with the reason and its value. No silent filters.
6. **Derived fields:** write the formula in the log, for example `Avg price = Revenue / Units`.
7. **Same units and signs:** check currency, scale ($ vs. $K) and sign convention across sources.

## Preparation log format

| Step | What changed | Rows before / after | Value before / after | Why |
|---|---|---|---|---|
| 1 | Removed test accounts | 12,480 / 12,431 | $4.21M / $4.21M | Test accounts flagged in the source |
| 2 | Joined product mapping on account ID | 12,431 / 12,431 | $4.21M / $4.21M | Add product type. Coverage: 98.7% of value |

## Watch for

- **Reinhart and Rogoff (2013):** a spreadsheet range that left out 5 countries, plus selective exclusions, changed a headline result. Every exclusion must be visible.
- **Hand edits:** if a value must be corrected by hand, log it as a step with the reason and the source of the correct value.

## Source

- CRISP-DM data preparation: rationale for inclusion and exclusion, and a cleaning report.
- ICAEW Twenty Principles (2024).
- Herndon, Ash and Pollin (2013).
