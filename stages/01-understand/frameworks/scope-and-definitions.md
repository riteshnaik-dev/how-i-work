# Scope and definitions

**What:** agree what is in and out, and what each key word means, before any data is pulled.

**When:** every project.
- **S (light):** period, metric definition and format only.
- **M, L:** the full table.

**Fills:** output sections 6 and 7.

## Questions to ask

Check `_workspace/glossary.md` first. Ask only about what is not already defined there.

1. **Period.** "Which period? Month, quarter, YTD, trailing 12 months?"
2. **Comparison.** "Compared with what? Budget (which version?), latest forecast, prior year?"
3. **Entities.** "All of the company, or specific segments, regions or products?"
4. **Metric definitions.** "When you say [revenue / headcount / churn / margin], do you mean [definition A] or [definition B]?"
5. **Basis.** "GAAP view or management view? Before or after allocations?"
6. **Materiality.** "Below what size should I not explain a variance? For example, under $25K or 5%."
7. **Must-use.** "Any sources, assumptions or scenarios I must use, or must avoid?"
8. **Out of scope.** "Anything you do not want me to cover?"
9. **Format and audience.** "What format do you want back, and who will see it?"

## Words that often mean different things

| Word | Common meanings to check |
|---|---|
| Revenue | Bookings, billings, recognised revenue, ARR |
| Headcount | Employees only, or including contractors? Point in time or average? FTE or heads? |
| Churn | Logo or revenue? Gross or net? Monthly or annual? |
| Margin | Gross, contribution, EBITDA? Before or after allocations? |
| Customer | Account, logo, billing entity, user |
| Budget | Original, revised, latest forecast |

When a definition is agreed, offer to add it to `_workspace/glossary.md`.

## Data check: build only what the data supports

Before agreeing scope, check that the data exists at the level needed. Scope that the data can't support turns into rework later.

1. **List the data** each metric or analysis in scope needs. Note the level (for example, by account, by product, monthly) and the source.
2. **Ask about each one:** "Do you have [data] at [level]? Yes, no, or not sure?" Several quick ones can go in one question.
3. **For each "no":**
   - Is there a proxy? (for example, a total spread by another driver)
   - If yes, record the proxy as an Assumed method. Label it "AI view, verify" unless the research backs it.
   - If not, move the item to the **gap list**: what is missing, and who could provide it.
4. **For each "not sure":** make it an open question with an owner.
5. **Mapping outside the source.** Ask whether any level (product, sub-group) is mapped outside the source data, for example by account ID. Record the mapping file and its owner.

**Watch for**
- **Similar-looking measures.** Recognized revenue, ARR and bookings answer different questions. Confirm which one exists at which level before choosing metrics.
- **Allocation drivers.** If costs must be spread, the driver is a method choice. Different cost types may need different drivers. Make it a research question rather than assuming.

## Source

- PMI Pulse (2014): poor requirements management was the main cause in 47% of failed projects.
- NaPiRE (2017): incomplete or hidden requirements were the most common problem.
- AFP: agree metric definitions (calculation, source, owner, frequency).
