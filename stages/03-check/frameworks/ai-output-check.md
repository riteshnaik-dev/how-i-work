# AI output check

**What:** check everything AI produced, and use a fresh AI session as a critic.

**When:** every project (checking AI items). M and L (critic pass).

**Fills:** `check.md` section 4.

## 1. Check every AI-touched item

| Item | How to check |
|---|---|
| **Formula** | Test it on a small case where you know the answer |
| **SQL / Python** | Check row counts and totals against the source; read the joins and filters |
| **Citation** | Open the source. Confirm it exists, says what is claimed, and has the right date |
| **Quote** | Find the exact words in the source |
| **Number from outside** | Trace it to a primary source |
| **Text** | Every claim matches a finding with evidence |

Anything labelled "AI view, verify" that is still unverified is either checked now or removed.

## 2. Critic pass (M, L)

**Set-up:**
- Use a **fresh session** with no memory of the build.
- Give it the brief, the findings and the files (no company data that is not allowed in that tool).

**Prompt (copy and fill):**

```
You are a sceptical senior FP&A reviewer. The question was: [key question].
Here are the findings and the workbook/scripts.
1. List any calculation, logic or data errors you can find, with the location.
2. List claims that the evidence does not support.
3. List other explanations that were not tested.
4. List anything a CFO would challenge first.
Be specific. Do not praise. If you are unsure, say so.
```

**After:**
- Treat every point as a **lead, not a finding.** Check each one yourself.
- Log real issues in `check.md` section 6. Note how many leads were real.

## Rules

- **AI is never the only check, and never the final one.**
- **Outside AI's strengths, people with AI do worse** when they trust it blindly (Dell'Acqua et al. 2023).

## Source

- Dell'Acqua et al. (2023), Harvard Business School working paper 24-013.
- Deloitte Australia report (2025): AI-made citations reached a government report.
