# Stage 03: Check

**Status:** draft. Not fully built. The agent may run it in basic mode by following the Goal, the steps and `output-template.md`.

**Goal:** make sure the work is right (verification) and answers the right question (validation) before anyone sees it.

**Input:** `01-understand/brief.md`, `02-build/build.md` and the working files.

**Output:** `03-check/check.md`: what was checked, by whom, issues found and fixed, and the limits that remain.

## Basic-mode steps

1. **Tie-outs.** Totals tie to source. Subtotals add up. Signs and units are right.
2. **Recompute by a second method.** Rebuild one key number another way.
3. **Sense check.** Compare with prior period, budget and known benchmarks. Do the results move the right way when an input changes?
4. **Change of mode.**
   - Do not just reread.
   - Take a break.
   - Explain the logic out loud or in writing.
   - Check from the output back to the source.
5. **AI critic pass.** In a fresh session, ask an AI to find errors and weak logic. Never use it as the only check.
6. **Verify AI-touched items.** Every AI-produced citation, quote or figure is opened and confirmed to exist.
7. **Hidden content.** Check for hidden rows, hidden sheets, pivot caches and leftover data before sharing.
8. **Second reviewer (L).** A named person reviews the high-risk parts.
9. **Validate.** Does the result answer the key question and the decision from stage 01?

## Frameworks planned (to build)

- ICAEW review types: structural, data, analytical, detailed.
- AQuA verification vs. validation.
- Delta test.
- Checklist for AI output.
