# Build plan

**What:** decide what to build to answer the key question, before touching the data. This is the most important step in stage 02.

**When:** every project. For S it can be three lines.

**Fills:** `build.md` section 1.

## How

### 1. Name the deliverable type

| Type | Looks like | Example request |
|---|---|---|
| **Number** | One figure or a short table, tied to its source | "What was Q3 NRR?" |
| **Breakdown** | What changed and why, or what something is made of | "Why did sales increase this month?" |
| **Model** | A reusable workbook: inputs, calculations, outputs, checks | "Build a forecast model for next year." |
| **Business case** | A recommendation with financials and risks | "Should we hire 3 more reps?" |
| **Research synthesis** | Findings from outside sources, tied to a recommendation | "What are competitors doing on pricing?" |

### 2. Map the issue tree to analyses

For each branch of the issue tree in the brief, in rank order:
- **What to calculate or compare:** for example, "sales by product, this month vs. last month".
- **Data it uses:** from the data check in the brief.
- **What would answer the branch:** for example, "if one product explains more than half of the change, that is the driver".

Drop branches that can't change the answer. Note them as "not analysed: low impact".

### 3. Pick the tool

| Tool | Use when |
|---|---|
| Excel | Most work. Data under about 1 million rows. The user or the requester needs to see the logic |
| SQL | The data lives in a database, or is too large for Excel. Aggregate first, then analyse in Excel |
| Python | The work will repeat (a monthly refresh), or needs joins and cleaning that are hard in Excel |
| BI tool | The output is a dashboard that others will use themselves |

State the choice and why in one line.

### 4. Pick frameworks from the toolbox

Use the toolbox table in `STAGE.md`. Many requests need none, or only one. Never add a framework just because it exists.

## Examples

**"Why did sales increase this month?" (M, Breakdown)**

| Branch | Analysis | Data | Tool | Framework |
|---|---|---|---|---|
| Which products? | Sales by product, this month vs. last month and budget | Sales by product, monthly | Excel | Driver analysis |
| Price or volume? | Units and average price, by product | Units and revenue by product | Excel | Driver analysis |
| One-off? | Top 10 deals this month vs. a typical month | Deal list | Excel | none |

**"Send me last month's revenue" (S, Number)**
- **Analysis:** total revenue for the month from the GL.
- **Check:** tie it to the close report.
- **Tool:** Excel.
- **Framework:** none.

**"Build a forecast model for next year" (L, Model)**
- **Frameworks:**
  - metric specification
  - forecast methods
  - sensitivity and scenarios
  - data preparation
- **Layout:** full sheet order per `style/spreadsheets.md`.
- **Review point:** with the requester after the inputs sheet is built.

## Watch for

- **Building more than asked.** Extra analysis takes time and adds error risk. Build what the key question needs.
- **A tool the requester can't open.** If they need to check the logic themselves, use Excel.
- **A model when a number would do.** For a one-time question, a simple analysis beats a reusable model.

## Source

- McKinsey 7-step problem solving: build the work plan from the prioritised issue tree.
- CRISP-DM: plan the modelling approach from the business objectives.
- These are practice guides; no outcome tests were found.
