# Deep-dive research

**What:** answer a business question that needs outside information: market, competitors, customers or trends. Then turn the findings into a "so what" for the company.

**When:** Deep dive requests, or any branch of the issue tree that needs outside evidence.

**Fills:** `build.md` sections 5 and 9, and `02-build/research/`.

## How

1. **Research plan.** For each issue-tree branch, write:
   - the question
   - the likely sources
   - what evidence would answer it
2. **Prompts.** Write research prompts, as in `learn-the-method.md`, but aimed at the business question. The user runs them and saves the findings to `02-build/research/`.
3. **Judge the sources:**

| Better | Weaker |
|---|---|
| Company filings, earnings calls, official statistics | Vendor marketing, unsourced blogs |
| Primary research, customer interviews | AI summaries with no source |
| Recent and dated | Undated or old |

4. **Pick an analysis tool,** only if it fits the question:

| Tool | Use when | Caution |
|---|---|---|
| **Competitor benchmarking table** | Comparing offers, prices, features, results | Use like-for-like measures, with sources and dates |
| **SWOT** | Summarising the position for a strategic option | A summary, not an analysis. Every point needs evidence. Weak evidence as a decision tool |
| **Porter's five forces** | How attractive or competitive a market is | Industry level, not company level |
| **PESTEL** | Outside trends (political, economic, social, technology, environmental, legal) that could affect the plan | Keep only the factors that matter for the question |
| **Customer interviews / win-loss** | Why customers buy or leave | 10 to 15 interviews often show the main themes (AI view, verify) |

5. **Synthesise:**
   - **What the evidence says,** with sources.
   - **Where it disagrees.**
   - **What it means for us:** the so-what, tied to the decision in the brief.

## Rules

- **No company data in prompts.**
- **Every claim in the synthesis** has a source and a date, or is labelled as interpretation.
- **AI-produced facts and quotes** are opened and checked before use. Made-up citations are a known AI failure.

## Source

- Deloitte Australia report (2025): AI-made citations reached a government report.
- SWOT, Porter and PESTEL are standard strategy tools (practice; little outcome evidence).
