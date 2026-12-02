# Stage 02: Build

**Status:** v1

**Goal:** do the work that answers the key question from stage 01. The process is the same for every request. What gets built depends on the request: a single number, a breakdown, a model, a business case or a research synthesis.

**Why it matters:**
- Flawed data silently corrupts the answer.
- Honest analysts can reach different results from the same data, depending on the choices they make.

So this stage checks the data before analysing it, and records every choice. Evidence: `docs/evidence.md`, section 3.

**Input:**
- `01-understand/brief.md`, especially:
  - the key question (5)
  - scope (6)
  - the issue tree (8)
  - the data check (9)
  - the hand-off (15)
- The research in `01-understand/research/`.

**Output** in the project's `02-build/` folder:

| Item | What it holds |
|---|---|
| `research/` | Method prompts and the user's findings, if phase B runs |
| `data/raw/` | Extracts exactly as pulled. Never edited |
| `scripts/` | SQL or Python used, if any |
| Workbook(s) | The analysis, per `style/spreadsheets.md` |
| `build.md` | From `output-template.md` |

**Five phases.** Record the current phase in `PROJECT.md` after every step.

| Phase | Steps | Ends with |
|---|---|---|
| **A. Decide what to build** | A0 to A3 | Build plan approved |
| **B. Learn the method** | B1 to B3 | Skipped, or a pause while the user researches |
| **C. Get and check the data** | C1 to C5 | Data gate passed |
| **D. Analyse** | D1 to D5 | Findings, each with evidence |
| **E. Write up** | E1 to E4 | `build.md` approved |

**Size guide**

| | S | M | L |
|---|---|---|---|
| A. Plan | A few lines | Full build plan | Full build plan, plus file layout and a review point |
| B. Method | Usually skip | Light, if the method is new | Full, if the method is new |
| C. Data | Tie to one trusted total | Data log, checks, tie-out | Full data log, quality note, mapping coverage |
| D. Analyse | The simplest view that answers it | Down the issue tree, test the expected answer | Plus competing explanations, sensitivity and scenarios |
| E. Write up | Short `build.md` | Full `build.md` | Full `build.md` plus the risk list for stage 03 |

---

# Phase A. Decide what to build

## A0. Prepare

Read:
- `notes.md` in this folder
- `PROJECT.md`
- `01-understand/brief.md` and the project charter
- `01-understand/research/`
- `_workspace/glossary.md`

## A1. Decide what to build (S, M, L)

This is the key step. Follow `frameworks/build-plan.md`.

1. **Name the deliverable type.** It is one of:
   - **a number**: a figure, tied to its source
   - **a breakdown**: why something changed, or what makes it up
   - **a model**: a reusable workbook with inputs, calculations and outputs
   - **a business case**: a recommendation on an investment or option
   - **a research synthesis**: findings from outside sources
2. **Map each issue-tree branch to an analysis,** in rank order: what to calculate or compare, and which data it uses.
3. **Pick the tool:**
   - Excel for most work.
   - SQL when the data is large or lives in a database.
   - Python when the work repeats or is heavy.
   - Say why in one line.
4. **Pick frameworks from the toolbox** using the table below. Many requests need none, or only one.

### Toolbox

| Framework | File | Use when |
|---|---|---|
| Learn the method | `frameworks/learn-the-method.md` | The user has not done this kind of analysis before |
| Build plan | `frameworks/build-plan.md` | Always |
| Data log and quality | `frameworks/data-log-and-quality.md` | Always (light for S) |
| Data preparation | `frameworks/data-preparation.md` | Data needs cleaning, joining or mapping |
| Driver analysis | `frameworks/driver-analysis.md` | "Why did X change?" "What drives X?" Includes the variance bridge, used only when a variance is the question |
| Metric specification | `frameworks/metric-specification.md` | Defining or building metrics: models, new functions, recurring reports |
| Forecast methods | `frameworks/forecast-methods.md` | A forecast, budget or plan |
| Business case | `frameworks/business-case.md` | "Should we invest in X?" |
| Sensitivity and scenarios | `frameworks/sensitivity-and-scenarios.md` | Results depend on uncertain assumptions (M, L) |
| Deep-dive research | `frameworks/deep-dive-research.md` | The answer needs outside research: market, competitors, customers |

## A2. File layout (M, L)

Propose the workbook or file structure per `style/spreadsheets.md`. For a small analysis, the minimum is:
- Cover
- Data (raw)
- Analysis
- Checks

## A3. Approve the plan

Show the build plan in a short table:

| Branch | Analysis | Data | Tool | Framework |
|---|---|---|---|---|

Ask: "Is this the right build?" Save it in section 1 of `build.md`.

---

# Phase B. Learn the method

Follow `frameworks/learn-the-method.md`. It works like stage 01's Learn the topic, but focuses on **how** to do the analysis.

## B1. Agree the depth

Ask: "Have you done this kind of analysis before?" Then agree full, light or skip. Skip is common for familiar work. Record the reason.

## B2. Write the prompts

Save them to `02-build/research/research-prompts.md`.

## B3. Hand over and pause

Tell the user:

> **Your research step**
> 1. Run each prompt in your research tool.
> 2. Save each result in `[project]/02-build/research/`, named by topic.
> 3. Get back to me once the research is done.

Set `PROJECT.md` to stage 02, phase B, **Waiting on research**. When the user returns, review the findings and the verify list together, then go to phase C.

---

# Phase C. Get and check the data

## C1. Data request list (S, M, L)

From section 9 of the brief and the build plan, list each extract needed: source, filters, period, level and fields.
- If it helps, write the SQL or the report steps for the user to run.
- The user pulls the data. The agent does not access company systems unless the user gives it the files.
- Ask the user to save each extract **unchanged** in `02-build/data/raw/`, named `[source]_[content]_[YYYY-MM-DD].[ext]`.

## C2. Data log (S, M, L)

Record each source in section 2 of `build.md`: system, owner, extract date, filters and row count. Use `frameworks/data-log-and-quality.md`.

## C3. Quality checks (S light, M, L)

Run the checks in `frameworks/data-log-and-quality.md`:
- profile (counts, blanks, duplicates, ranges)
- tie-out to a trusted total
- mapping coverage

The agent may write check formulas or scripts. Save scripts in `02-build/scripts/` so they can be rerun. Record the results in section 3.

## C4. Prepare the data (when needed)

Follow `frameworks/data-preparation.md`. Raw files stay untouched. Every change is logged in section 4.

## C5. Data gate

Ask: **"Is the data fit to answer the key question?"**

| Result | Action |
|---|---|
| **Yes** | Go to phase D. |
| **Yes, with limits** | Record the limits in section 3, then go on. |
| **No** | Stop. Tell the user the same day and draft a message to the requester. If the scope must change, go back to stage 01: update the brief and log the change in `PROJECT.md`. |

---

# Phase D. Analyse

## D1. Simple first (S, M, L)

Start with the simplest view that could answer the question: totals, comparisons against the basis, a basic chart.
- **S:** stop here if the question is answered.
- **M and L:** use this view to check the direction before going deeper.

## D2. Work down the issue tree (M, L)

Take the branches in rank order, using the frameworks chosen in A1. For each one, record in section 5:
- **The finding:** one or two sentences.
- **The evidence:** file, tab and cell range, or script and query.
- **How sure:** high, medium or low, with why.

## D3. Test the expected answer (M, L)

Compare the findings with the expected answer and the competing explanations from the brief. Mark each one **supported**, **ruled out** or **unclear**, with the evidence.

## D4. Sensitivity (M optional, L)

Use `frameworks/sensitivity-and-scenarios.md` for the key assumptions. Show how much the answer moves.

## D5. Choices and time check (S, M, L)

- **Choices.** List every analytic choice and assumption in section 7. Different reasonable choices can change results.
- **Time.** Check time spent against the time box. If it is more than 25% over, tell the user now.

### Rules in this phase

- **AI never types a result as a number.** It writes the formula, SQL or Python. The user runs it, or the agent runs a saved script the user can rerun.
- **No hard-coded numbers in formulas.** See `style/spreadsheets.md`.
- **Label AI suggestions about methods "AI view, verify"** unless the research backs them.

---

# Phase E. Write up

## E1. Draft `build.md`

Fill `output-template.md` and save it as `02-build/build.md`.

## E2. Exit checklist

**All sizes**
- [ ] The build plan was approved.
- [ ] Every data source is logged, with extract date.
- [ ] Totals tie to a trusted figure, or the gap is explained.
- [ ] Raw extracts are untouched in `data/raw/`.
- [ ] Every finding has evidence that can be rerun.
- [ ] The files follow `style/`.

**M and L add**
- [ ] Quality checks are recorded, with the data gate result.
- [ ] The expected answer and competing explanations are marked supported, ruled out or unclear.
- [ ] Analytic choices and assumptions are listed.

**L adds**
- [ ] Sensitivity on key assumptions is done.
- [ ] The highest-risk numbers are listed for stage 03.

## E3. Gate

Show a 4-line summary:
- what was built
- the main finding
- how sure
- the data limits

Ask: "Approve stage 02?"

## E4. Hand-off

On approval, update `PROJECT.md`. Tell the user the next stage is 03 Check, which starts from section 8: the highest-risk items.

---

## Do not, in this stage

- Do not edit raw extracts.
- Do not build what the build plan does not need. Extra analysis is extra risk.
- Do not use a framework because it exists. Use it only if the request needs it.
- Do not change the key question or scope here. Go back to stage 01.
- Do not present a finding without its evidence.

## AI vs. human in this stage

| AI does well | Human owns |
|---|---|
| Drafting the build plan, formulas, SQL, Python | Choosing what to build, and running the code |
| Profiling data and writing check scripts | Judging whether the data is fit |
| Suggesting drivers and explanations | Knowing the business context behind the numbers |
| Laying out workbooks per style | Signing off the findings |
