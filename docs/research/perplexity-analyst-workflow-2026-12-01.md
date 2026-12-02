# From First Request to Finished Deliverable: A Source-Based Analyst Workflow

## Summary

Nineteen published frameworks and standards were compared across data analytics, management consulting, business analysis, government analysis, and finance. They disagree on names and step counts, from 4 to 12 steps. They agree on a shared order of work: understand the question, agree the scope, get and check data, analyse, check the work, explain the answer, and hand over.

The workflow below has 13 steps. The step list is an interpretation built from these sources. No single source publishes it. No study was found that compares these frameworks against each other. No study was found that tests the full workflow on finance or business analysts. The strongest evidence is about where analysis fails, and it points mostly to the start (wrong question, unclear requirements) and the end (unchecked work, undocumented work).

Every claim is tied to a source with a link. Labels in the text:
- **Fact** means a source says it.
- **Interpretation** means a judgement by the report author.

No earlier list of steps was pasted into the request, so there is no comparison section at the end. Paste a list and it can be checked against this one.

## Method and limits

- Search and page-reading tools worked, so this is not a from-memory answer.
- Sources were chosen from original framework documents, professional bodies, government guidance, peer-reviewed studies, and well-known practitioner material.
- Some pages could not be read in full or came from a secondary host. These are flagged in the section on weak evidence.
- Not opened (so not relied on): the Conn and McLean book, Minto's book itself, the Standish CHAOS reports, Kimball's 1957 paper, and Cleveland and McGill's 1984 chart study. Items from memory are not used as evidence.

---

## 1. Frameworks compared

### Data analytics and statistics

| Framework | Origin | Year | Steps (as published) |
|---|---|---|---|
| KDD process | Fayyad, Piatetsky-Shapiro, Smyth, *AI Magazine* | Fall 1996 | 9: understand domain and goal; create target data set; clean and preprocess; reduce and project; match goal to method; explore and select models; mine; interpret patterns; act on knowledge ([Fayyad et al.](https://www.kdnuggets.com/gpspubs/aimag-kdd-overview-1996-Fayyad.pdf)) |
| CRISP-DM | Consortium of DaimlerChrysler, SPSS, NCR, OHRA; EU ESPRIT-funded | Model cited as 1999 | 6 phases: business understanding; data understanding; data preparation; modeling; evaluation; deployment ([Wirth and Hipp](https://www.cs.unibo.it/~danilo.montesi/CBD/Beatriz/10.1.1.198.5133.pdf)) |
| Foundational Methodology for Data Science | John Rollins, IBM | 2015 | 10: business understanding; analytic approach; data requirements; data collection; data understanding; data preparation; modeling; evaluation; deployment; feedback ([IBM](https://www.ibm.com/downloads/cas/WKK9DX51)) |
| Team Data Science Process (TDSP) | Microsoft | Docs page dated 2016-09-12 (repository date) | 5: business understanding; data acquisition and understanding; modeling; deployment; customer acceptance ([Microsoft TDSP](https://github.com/Azure/Microsoft-TDSP/blob/master/Docs/lifecycle-detail.md)) |
| CRISP-ML(Q) | Studer et al. | 2021 | 6: business and data understanding; data preparation; modeling; evaluation; deployment; monitoring and maintenance, with quality assurance in each ([arXiv](https://arxiv.org/html/2003.05155v2)) |
| Data science process model | Wickham and Grolemund, *R for Data Science* | First edition (year not shown on page) | Import; tidy; transform; visualise; model; communicate ([R4DS](https://r4ds.had.co.nz/introduction.html)) |
| INFORMS Analytics Framework (CAP) | INFORMS professional body | Job task analysis done 2024 | 7 domains: business problem framing; analytics problem framing; data; methodology selection; model development; deployment; life-cycle management ([INFORMS CAP blueprint](https://certifiedanalytics.org/cap-pro-blueprint)) |
| IIBA Guide to Business Data Analytics | IIBA professional body | 2020 | 6 domains: identify research questions; source data; analyse data; interpret and report results; use results to influence decisions; guide organisation-level strategy ([IIBA](https://www.iiba.org/globalassets/standards-and-resources/business-data-analytics/files/understanding-the-guide-to-business-data-analytics.pdf)) |
| PPDAC investigative cycle | MacKay and Oldford (1994), adapted by Wild and Pfannkuch, *International Statistical Review* | 1999 | Problem; Plan; Data; Analysis; Conclusions ([Wild and Pfannkuch](https://www.stat.auckland.ac.nz/~iase/publications/isr/99.Wild.Pfannkuch.pdf)) |

### Management consulting and decision science

| Framework | Origin | Year | Steps |
|---|---|---|---|
| Seven-step problem solving | Charles Conn and Hugo Sarrazin, McKinsey Insights podcast | 13 Sep 2019 | 7: define; disaggregate; prioritise; work plan; analyse; synthesise; communicate ([McKinsey](https://www.mckinsey.com/capabilities/strategy-and-corporate-finance/our-insights/how-to-master-the-seven-step-problem-solving-process)) |
| Pyramid Principle | Barbara Minto, developed at McKinsey | 1987 trade edition per the source page | Not a project process. A writing method: answer first, grouped support, SCQA introduction ([BA Strategy Toolkit summary](https://thebastrategytoolkit.com/frameworks/pyramid-principle/)) |
| Decision Quality | Spetzler et al. | Book chapter dated 2016-03-07 | Six elements to check before acting: appropriate frame; creative alternatives; relevant and reliable information; clear values and trade-offs; sound reasoning; commitment to action ([Wiley](https://onlinelibrary.wiley.com/doi/10.1002/9781119176657.ch02)) |

### Business analysis

| Framework | Origin | Year | Steps |
|---|---|---|---|
| BABOK Guide v3 | IIBA | 2015 | 6 knowledge areas, not steps: planning and monitoring; elicitation and collaboration; requirements life cycle; strategy analysis; requirements analysis and design; solution evaluation. The guide says it "does not prescribe a process or an order" ([BABOK v3, copy hosted by a university](https://learn.ztu.edu.ua/pluginfile.php/336274/mod_resource/content/1/BABOK_Guide_v3_Member.pdf)) |

### Government analysis and finance

| Framework | Origin | Year | Steps |
|---|---|---|---|
| The AQuA Book | UK government analysis bodies, after the Macpherson review | 2015; revised 30 Jul 2025 | 4 stages: engagement and scoping; design; analysis; delivery, communication and sign-off ([GOV.UK](https://www.gov.uk/guidance/the-aqua-book), [2015 edition](https://analysisfunction.civilservice.gov.uk/wp-content/uploads/2018/03/Aqua-Book-4.pdf)) |
| Financial statement analysis framework | CFA Institute curriculum | Page dated 2018 (secondary host) | 6: define purpose and context; collect data; process data; analyse and interpret; develop and communicate conclusions; follow up ([IFT summary](https://ift.world/concept1/concept-38-financial-statement-analysis-framework/)) |
| GAO Cost Estimating and Assessment Guide | US Government Accountability Office | March 2020 | 12: define purpose; plan; define program; set structure; ground rules and assumptions; obtain data; point estimate; sensitivity; risk and uncertainty; document; present to management; update ([GAO-20-195G](https://www.gao.gov/assets/gao-20-195g.pdf)) |
| Financial Modelling Code | ICAEW | 2024 imprint | Principles, not steps. Headings: layout; transparency; consistency; clarity; error reduction; calculation. Also covers scoping, documentation, review and testing ([ICAEW](https://www.icaew.com/-/media/corporate/files/technical/technology/excel/financial-modelling-code.ashx)) |
| FAST Standard | FAST Standard Organisation | July 2019 (02c) | Design rules for spreadsheet models. Fact: it does not cover back-up, version control or testing ([FAST](https://fast-standard.org/wp-content/uploads/2019/10/FAST-Standard-02c-July-2019.pdf)) |
| Standards of Practice V (A to C) | CFA Institute | 12th edition, 2024 | Rules, not steps: diligence and reasonable basis; communication; record retention ([Standard V(A)](https://www.cfainstitute.org/standards/professionals/code-ethics-standards/standards-of-practice-v-a), [Handbook](https://www.cfainstitute.org/sites/default/files/-/media/documents/code/code-ethics-standards/standards-practice-handbook-12th-edition.pdf)) |

---

## 2. Where the frameworks agree

Interpretation: the table below is the author's own coding of what each source's published steps cover. "Yes" means a named step or task. "Part" means it is covered only in part or inside another step. A blank means not covered. It is a reading aid, not a measurement.

| Workflow step | KDD | CRISP-DM | IBM | TDSP | INFORMS | McKinsey | BABOK | AQuA | CFA FSA | GAO |
|---|---|---|---|---|---|---|---|---|---|---|
| 1. Frame the question and decision | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| 2. Agree scope, success test, output | Part | Yes | Part | Yes | Yes | Yes | Yes | Yes | Part | Yes |
| 3. Structure the problem, form hypotheses | Part | Part | Yes | | Yes | Yes | | | | Part |
| 4. Plan the work and the checks | | Yes | | Part | Part | Yes | Yes | Yes | Part | Yes |
| 5. Find and collect data | Yes | Yes | Yes | Yes | Yes | | Part | | Yes | Yes |
| 6. Check data quality | Part | Yes | Yes | Yes | Part | Yes | | Part | Part | Yes |
| 7. Prepare the data | Yes | Yes | Yes | Part | Yes | | | | Yes | Yes |
| 8. Analyse | Yes | Yes | Yes | Yes | Yes | Yes | Part | Yes | Yes | Yes |
| 9. Check and test the work | Part | Yes | Yes | Part | Part | Part | Part | Yes | | Yes |
| 10. Interpret and form the answer | Yes | Yes | Yes | Part | Part | Yes | Part | | Yes | Part |
| 11. Document | Part | Yes | | Yes | Yes | | Part | Yes | Part | Yes |
| 12. Communicate | Yes | Yes | Part | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| 13. Sign off, hand over, follow up | Yes | Yes | Yes | Yes | Yes | Part | Yes | Yes | Yes | Yes |

Facts that show the shared pattern:
- Every framework starts with the problem or purpose. KDD's first step is to understand the domain and "identify the goal of the KDD process from the customer's viewpoint" ([Fayyad et al.](https://www.kdnuggets.com/gpspubs/aimag-kdd-overview-1996-Fayyad.pdf)). The CFA framework starts with purpose and context ([IFT summary](https://ift.world/concept1/concept-38-financial-statement-analysis-framework/)). GAO starts with the estimate's purpose ([GAO](https://www.gao.gov/assets/gao-20-195g.pdf)).
- Every framework treats the work as repeating, not one pass. CRISP-DM says "it is never the case that a phase is completely done before the subsequent phase starts" ([Wirth and Hipp](https://www.cs.unibo.it/~danilo.montesi/CBD/Beatriz/10.1.1.198.5133.pdf)). AQuA says stages may "repeat, occur out of order or overlap" ([GOV.UK](https://www.gov.uk/guidance/the-aqua-book)). BABOK says tasks may be done in any order if the inputs exist ([BABOK v3](https://learn.ztu.edu.ua/pluginfile.php/336274/mod_resource/content/1/BABOK_Guide_v3_Member.pdf)).
- Every framework that covers the end of the job includes some form of communication and handover (see row 12 and 13).

---

## 3. Combined workflow

Rating key:
- **Strong evidence** means three or more independent frameworks agree, and a study, audit, inquiry, or survey shows failures when the step is skipped.
- **Some evidence** means frameworks agree, but evidence on failures is indirect or thin.
- **Common practice, little evidence** means the step appears in few frameworks, or mainly in practitioner books, with no test of whether it helps.

Steps repeat. Expect to loop back, especially from steps 6 to 10 back to steps 1 to 4.

### Step 1. Frame the question and the decision

- **What the analyst does.** Find the real need behind the request. Learn who decides, what they will do with the answer, and by when.
- **Questions to ask.** What decision will this support? What would change if the answer were X, or Y? Who else needs to trust it? What has been tried before? How precise and how fast must the answer be?
- **What it is.** Turn the first request into a clear problem statement tied to a decision.
- **Why it matters.** Fact: a 1994 paper in the *Journal of the Royal Statistical Society* argues that too much work "adopts techniques... without considering in depth whether the questions being answered are in fact those which should be asked," and calls the mapping from the client's world to a statistical question "one of the most difficult parts of a statistical analysis," with shared responsibility between client and analyst ([Hand, 1994](https://academic.oup.com/jrsssa/article/157/3/317/7106789)). A 1974 paper defines the "error of the third kind" as solving the wrong problem when one should have solved the right one ([Mitroff and Featheringham](https://onlinelibrary.wiley.com/doi/abs/10.1002/bs.3830190605)). Spetzler's Decision Quality lists the right frame as the first of six requirements ([Wiley, 2016](https://onlinelibrary.wiley.com/doi/10.1002/9781119176657.ch02)). RAND's 2024 interview study of 65 practitioners found the top failure cause was leaders and technical teams misunderstanding or miscommunicating the problem, goals, or success measures ([RAND, 13 Aug 2024](https://www.rand.org/pubs/research_reports/RRA2680-1.html)).
- **What it produces.** A one or two sentence problem statement written as a decision, plus notes on context, constraints, and what is off limits. McKinsey's version: "a concise problem statement that stakeholders agree on," with attention to the action verb ([McKinsey, 2019](https://www.mckinsey.com/capabilities/strategy-and-corporate-finance/our-insights/how-to-master-the-seven-step-problem-solving-process)).
- **Common mistake.** Starting to pull data because the request named a report or a metric. Interpretation: the named output is often a guess at what will help.
- **Sources.** KDD step 1; CRISP-DM business understanding; IBM stage 1; TDSP stage 1; INFORMS domain I; McKinsey step 1; PPDAC "Problem"; AQuA stage 1; CFA step 1; GAO step 1 (links in section 1).
- **Confidence: strong evidence.**

### Step 2. Agree scope, success test, and the output

- **What the analyst does.** Write a short brief and get the requester to confirm it. State what is in and out, what a good answer looks like, the format, the deadline, and who will review it.
- **Questions to ask.** How will we know this worked? What is the output: a number, a recommendation, a model, a deck? What data and assumptions must be used? What can be left out? Who signs off?
- **What it is.** The agreement between requester and analyst, before the work starts.
- **Why it matters.** Fact: the Project Management Institute's 2014 survey found inaccurate requirements management was the primary cause of projects missing goals 47% of the time, and 5.1% of project spending was wasted on poor requirements management ([PMI, Aug 2014](https://www.pmi.org/-/media/pmi/documents/public/pdf/learning/thought-leadership/pulse/requirements-management.pdf)). Fact: the 2015 AQuA Book says there should be "a clear understanding of the requirements and scope between the commissioner and the analyst," that the analyst should check the analysis asked for is what is needed, and that scoping notes should record the original request and later changes ([AQuA Book, Mar 2015](https://analysisfunction.civilservice.gov.uk/wp-content/uploads/2018/03/Aqua-Book-4.pdf)). BABOK includes tasks to prepare for, run, and confirm elicitation results ([BABOK v3](https://learn.ztu.edu.ua/pluginfile.php/336274/mod_resource/content/1/BABOK_Guide_v3_Member.pdf)). CRISP-DM lists business success criteria as a named output ([Wirth and Hipp](https://www.cs.unibo.it/~danilo.montesi/CBD/Beatriz/10.1.1.198.5133.pdf)). TDSP uses a "charter document" that is updated as business needs change ([Microsoft TDSP](https://github.com/Azure/Microsoft-TDSP/blob/master/Docs/lifecycle-detail.md)).
- **What it produces.** A brief or charter: question, scope, success test, output format, deadline, data and assumptions to use, reviewer. Keep a log of changes.
- **Common mistake.** An agreement held only in the analyst's head or in a chat thread. Scope then drifts and no one can say what was asked.
- **Sources.** CRISP-DM; TDSP; AQuA; BABOK; GAO (ground rules and assumptions); PMI; Macpherson review (commissioning and one responsible owner per model).
- **Confidence: strong evidence** for agreeing requirements. Some evidence for a written brief as the specific tool, since the PMI figures come from a survey of project practice, not an experiment.

### Step 3. Break the problem into parts and form first hypotheses

- **What the analyst does.** Split the question into smaller questions. Rank them by impact and by what can be changed. Write down a best first guess at the answer so work can aim at it.
- **Questions to ask.** What would have to be true for this answer to hold? Which parts matter most? What kind of analysis fits the question (describe, compare, forecast, explain)?
- **What it is.** Structure before analysis.
- **Why it matters.** Fact: McKinsey's seven-step process has separate steps to disaggregate and prioritise, and it describes a "one-day answer or the one-hour answer" to start learning early ([McKinsey, 2019](https://www.mckinsey.com/capabilities/strategy-and-corporate-finance/our-insights/how-to-master-the-seven-step-problem-solving-process)). IBM has an "analytic approach" stage that restates the problem in statistical terms ([IBM, 2015](https://www.ibm.com/downloads/cas/WKK9DX51)). INFORMS has a separate domain for framing the business question as an analytics problem ([INFORMS](https://certifiedanalytics.org/cap-pro-blueprint)). PPDAC describes refining an idea into a precise question that data can answer ([Wild and Pfannkuch, 1999](https://www.stat.auckland.ac.nz/~iase/publications/isr/99.Wild.Pfannkuch.pdf)).
- **What it produces.** An issue tree or question list, a priority order, and a first hypothesis or draft answer.
- **Common mistake.** Treating the first hypothesis as the answer, or skipping structure and starting with open exploration.
- **Sources.** McKinsey; IBM; INFORMS; PPDAC; KDD step 5 (match goal to method).
- **Confidence: common practice, little evidence.** Found mainly in consulting practice. No study was found that tests whether hypothesis-first work gives better analysis.

### Step 4. Plan the work and the checks

- **What the analyst does.** List the analyses, data needs, time, and who does what. Decide up front how the work will be checked and how much checking it needs.
- **Questions to ask.** What is the cheapest way to get a useful answer? What is the riskiest part? Who can review it? What are the checkpoints with the requester?
- **What it is.** A plan sized to the stakes.
- **Why it matters.** Fact: AQuA's design stage turns scope into "an analytical plan, including the method and assurance activities" ([GOV.UK, 2025](https://www.gov.uk/guidance/the-aqua-book)). McKinsey says the plan's depth should match the stakes and time, and that a fixed "50-page work plan that stretches out to three months" will go stale as the team learns ([McKinsey, 2019](https://www.mckinsey.com/capabilities/strategy-and-corporate-finance/our-insights/how-to-master-the-seven-step-problem-solving-process)). GAO has a step to document the estimating team and schedule ([GAO, 2020](https://www.gao.gov/assets/gao-20-195g.pdf)). CRISP-DM advises planning iterations; its rough guide is three, with the later two given half and a quarter of the first one's time ([Wirth and Hipp](https://www.cs.unibo.it/~danilo.montesi/CBD/Beatriz/10.1.1.198.5133.pdf)).
- **What it produces.** A short work plan with milestones and a review plan.
- **Common mistake.** A plan with no time for checking and no named reviewer.
- **Sources.** CRISP-DM project plan; McKinsey step 4; AQuA design; GAO step 2; BABOK planning knowledge area.
- **Confidence: some evidence.** The step appears in many frameworks. Evidence that planning itself prevents failure is indirect.

### Step 5. Find and collect the data

- **What the analyst does.** Locate the data, learn what each field means, get access, and record where each number came from.
- **Questions to ask.** Who owns this data? What does each field mean? Does a trusted version already exist? What period and scope does it cover? What data does not exist?
- **What it is.** Gathering inputs and their definitions.
- **Why it matters.** Fact: in a study of 35 analysts at 25 organisations, 17 said locating relevant data was time-consuming, and many cases involved coded fields that needed lookups ([Kandel et al., 2012](https://vis.stanford.edu/files/2012-EnterpriseAnalysisInterviews-VAST.pdf)). RAND's study lists data-driven failures as one of five root causes, including lack of suitable data ([RAND, 2024](https://www.rand.org/pubs/research_reports/RRA2680-1.html)). The TDSP checkpoint after data acquisition is to decide whether to continue, collect more data, or conclude the needed data does not exist ([Microsoft TDSP](https://github.com/Azure/Microsoft-TDSP/blob/master/Docs/lifecycle-detail.md)).
- **What it produces.** A source list (system, owner, extract date), a data dictionary, and a go or no-go decision on data sufficiency.
- **Common mistake.** Using a data extract without knowing its owner, date, or field definitions.
- **Sources.** KDD step 2; CRISP-DM; IBM stages 3 and 4; TDSP; INFORMS domain III; CFA step 2; GAO step 6.
- **Confidence: strong evidence.**

### Step 6. Check the data quality

- **What the analyst does.** Profile the data. Look at counts, ranges, missing values, duplicates, and totals. Reconcile to a known figure.
- **Questions to ask.** Does it tie to a trusted total? What is missing and why? Are there breaks in time or definition? Is the data fit for this question?
- **What it is.** A fit-for-purpose check before any analysis.
- **Why it matters.** Fact: 22 of 35 analysts in the Kandel study reported problems with missing data, and the authors describe profiling as a stage in its own right ([Kandel et al., 2012](https://vis.stanford.edu/files/2012-EnterpriseAnalysisInterviews-VAST.pdf)). CRISP-DM has a "Data Quality Report" output ([Wirth and Hipp](https://www.cs.unibo.it/~danilo.montesi/CBD/Beatriz/10.1.1.198.5133.pdf)). GAO asks the analyst to assess data reliability and applicability and to check drivers, trends, and outliers ([GAO, 2020](https://www.gao.gov/assets/gao-20-195g.pdf)). CFA Standard V(A) says to make reasonable inquiries into data sources and accuracy ([CFA Institute](https://www.cfainstitute.org/standards/professionals/code-ethics-standards/standards-of-practice-v-a)).
- **What it produces.** A short data quality note: tests run, issues found, decisions made.
- **Common mistake.** Treating a system export as correct because it came from a system.
- **Sources.** CRISP-DM; IBM; TDSP; GAO; CFA Standard V(A); Kandel; RAND.
- **Confidence: strong evidence.**

### Step 7. Prepare the data

- **What the analyst does.** Clean, join, reshape, and derive fields. Log each change so it can be repeated.
- **Questions to ask.** Which records are dropped, and why? What rules join the sources? Which choices change the answer?
- **What it is.** Turning raw inputs into an analysis-ready set.
- **Why it matters.** Fact: 23 of 35 analysts in the Kandel study had trouble integrating multiple sources, and 23 had trouble with semi-structured data ([Kandel et al., 2012](https://vis.stanford.edu/files/2012-EnterpriseAnalysisInterviews-VAST.pdf)). CRISP-DM lists "rationale for inclusion/exclusion" and a data cleaning report as outputs ([Wirth and Hipp](https://www.cs.unibo.it/~danilo.montesi/CBD/Beatriz/10.1.1.198.5133.pdf)). The Reinhart and Rogoff case is an example: a re-examination found a spreadsheet coding error that left out five countries, plus selective year exclusion and unusual weighting; the corrected average growth for debt above 90% of GDP was 2.2%, not the −0.1% first reported ([Herndon, Ash, Pollin, Apr 2013](https://peri.umass.edu/publication/does-high-public-debt-consistently-stifle-economic-growth-a-critique-of-reinhart-and-rogoff/)).
- **What it produces.** The prepared data set and a log of every exclusion and transformation.
- **Common mistake.** Manual edits with no record, and quiet exclusion of rows.
- **Sources.** KDD steps 3 and 4; CRISP-DM; IBM; INFORMS; CFA step 3; GAO.
- **Confidence: strong evidence.**

### Step 8. Analyse

- **What the analyst does.** Start with simple summaries and comparisons. Add complexity only when needed. Write down each choice made.
- **Questions to ask.** Does the simple view already answer the question? Are there other reasonable ways to do this? What would change the result?
- **What it is.** The calculations, comparisons, model, or forecast.
- **Why it matters.** Fact: McKinsey says to begin with simple heuristics and explanatory statistics before complex tools, and to test that data "is sound and makes sense" before complex modeling ([McKinsey, 2019](https://www.mckinsey.com/capabilities/strategy-and-corporate-finance/our-insights/how-to-master-the-seven-step-problem-solving-process)). Fact: in a study where 29 teams (61 analysts) analysed the same data on the same question, estimates ranged from an odds ratio of 0.89 to 2.93, 20 teams found a significant effect and 9 did not, and the authors conclude that defensible analytic choices can change results even among honest experts ([Silberzahn et al., 2018](https://journals.sagepub.com/doi/full/10.1177/2515245917747646)).
- **What it produces.** Results plus a list of analytic choices and assumptions.
- **Common mistake.** Reporting one version of the analysis as the only possible one.
- **Sources.** All frameworks (this is the shared core). Silberzahn for the evidence on analytic choices.
- **Confidence: strong evidence** that the step is needed. Some evidence for "start simple," which is mostly practitioner advice.

### Step 9. Check and test the work

- **What the analyst does.** Test the numbers. Recompute a piece by another route. Change key inputs and see if results move as expected. Ask someone else to review.
- **Questions to ask.** Do totals tie? Do results move in the right direction when inputs change? What would break this? Who has not seen it yet?
- **What it is.** Verification of calculations and sense-checking of results.
- **Why it matters.** Fact: a 1998 review of spreadsheet audits reported errors in 94% of 88 spreadsheets across seven studies since 1995, with a combined cell error rate of 5.2% ([Panko, 1998](https://scispace.com/pdf/what-we-know-about-spreadsheet-errors-49f2vzgmsq.pdf)). The same paper reports that individual inspection found 16% to 66% of seeded errors in different experiments, and that in one study individuals found 67% and group review reached 92% ([Panko, 1998](https://scispace.com/pdf/what-we-know-about-spreadsheet-errors-49f2vzgmsq.pdf)). Fact: the US Senate report on the JPMorgan "London Whale" losses found a new risk model run through spreadsheets with manual data entry, calculation errors that lowered the risk figure, and an approval that the bank called "hurried" ([US Senate PSI report, 15 Mar 2013](https://www.hsgac.senate.gov/wp-content/uploads/imo/media/doc/REPORT%20-%20JPMorgan%20Chase%20Whale%20Trades%20(3-26-13).pdf)). Fact: the UK Macpherson review was commissioned after the Intercity West Coast franchise competition and recommends QA of inputs, method, and outputs in proportion to risk ([Macpherson review, Mar 2013](https://assets.publishing.service.gov.uk/media/5a7c7363e5274a5590059f36/review_of_qa_of_govt_analytical_models_final_report_040313.pdf)). ICAEW says to build in checks from the start and size review to the possible impact of errors, with peer review for significant models ([ICAEW, 2024](https://www.icaew.com/-/media/corporate/files/technical/technology/excel/financial-modelling-code.ashx)). GAO includes sensitivity analysis, risk and uncertainty analysis, and comparison with an independent estimate ([GAO, 2020](https://www.gao.gov/assets/gao-20-195g.pdf)).
- **What it produces.** Check results (tie-outs, sensitivity tests), a list of issues fixed, and a note on who reviewed.
- **Common mistake.** Reviewing only your own work, or checking only the final number and not the inputs and logic.
- **Sources.** AQuA; ICAEW; GAO; CRISP-DM evaluation; IBM evaluation; CFA Standard V(A) (test model outputs); Panko; Macpherson; US Senate report.
- **Confidence: strong evidence.**

### Step 10. Interpret and form the answer

- **What the analyst does.** Go back to the original question and success test. State what the results mean for the decision, how sure the answer is, and what would change it.
- **Questions to ask.** Does this answer the question that was asked? What is the "so what"? How wide is the range? What do the numbers not show?
- **What it is.** Turning results into a conclusion and recommendation.
- **Why it matters.** Fact: McKinsey says if the team cannot synthesise and "tell a story," the decision maker cannot find the answer to "What should I do?" ([McKinsey, 2019](https://www.mckinsey.com/capabilities/strategy-and-corporate-finance/our-insights/how-to-master-the-seven-step-problem-solving-process)). CRISP-DM evaluation compares results against the business success criteria set at the start ([Wirth and Hipp](https://www.cs.unibo.it/~danilo.montesi/CBD/Beatriz/10.1.1.198.5133.pdf)). CFA Standard V(B) asks members to distinguish fact from opinion and disclose significant limitations ([CFA Handbook, 2024](https://www.cfainstitute.org/sites/default/files/-/media/documents/code/code-ethics-standards/standards-practice-handbook-12th-edition.pdf)). GAO's "credible" test calls for documented limitations, uncertainty, and bias ([GAO, 2020](https://www.gao.gov/assets/gao-20-195g.pdf)).
- **What it produces.** The answer in one or two sentences, the supporting points, the uncertainty, and the recommended action.
- **Common mistake.** Presenting findings without a recommendation, or a single number with no range.
- **Sources.** KDD step 8; CRISP-DM evaluation; IBM evaluation; CFA step 4; McKinsey step 6; PPDAC "Conclusions"; Spetzler.
- **Confidence: some evidence.**

### Step 11. Document so another person can repeat it

- **What the analyst does.** Record sources, assumptions, method, choices, and checks. Store them with the work.
- **Questions to ask.** Could a stranger rebuild this? Where is the log of changes? Which assumptions did the requester approve?
- **What it is.** Records of how the answer was reached.
- **Why it matters.** Fact: GAO's rule is to document the estimate so someone unfamiliar with it can update or recreate it ([GAO, 2020](https://www.gao.gov/assets/gao-20-195g.pdf)). AQuA calls for traceable records of decisions, assumptions, and QA checks ([AQuA draft lifecycle page](https://best-practice-and-impact.github.io/aqua_book_revision/analytical_lifecycle.html)). CFA Standard V(C) requires "appropriate records to support" analyses and recommendations ([CFA Handbook, 2024](https://www.cfainstitute.org/sites/default/files/-/media/documents/code/code-ethics-standards/standards-practice-handbook-12th-edition.pdf)). ICAEW warns against keeping documentation in a separate file that can detach from the model ([ICAEW, 2024](https://www.icaew.com/-/media/corporate/files/technical/technology/excel/financial-modelling-code.ashx)). In the Kandel study, 17 analysts cited poor documentation of assumptions, and analysts rarely used source control ([Kandel et al., 2012](https://vis.stanford.edu/files/2012-EnterpriseAnalysisInterviews-VAST.pdf)).
- **What it produces.** A method and assumptions note, the data dictionary and change log, the check results, and versioned files.
- **Common mistake.** Leaving documentation to the end, when details are forgotten.
- **Sources.** GAO; AQuA; ICAEW; CFA V(C); TDSP; CRISP-DM; Kandel.
- **Confidence: strong evidence.** Interpretation: write notes as work happens; this step is a final check, not the only time it is done.

### Step 12. Communicate the result

- **What the analyst does.** Give the answer first, then the support. Match format and length to the audience. State limits. Make it easy to check.
- **Questions to ask.** What does this reader need to decide? What do they already know? What will they challenge? What do they need in the appendix?
- **What it is.** The deliverable: memo, deck, model, dashboard, or call.
- **Why it matters.** Fact: *R for Data Science* calls communication "absolutely critical" ([Wickham and Grolemund](https://r4ds.had.co.nz/introduction.html)). Minto's method puts the recommendation first and groups support beneath it ([BA Strategy Toolkit summary](https://thebastrategytoolkit.com/frameworks/pyramid-principle/)). AQuA says to communicate both the insights and the assurance, so the approver can judge if the work was properly checked ([AQuA draft lifecycle page](https://best-practice-and-impact.github.io/aqua_book_revision/analytical_lifecycle.html)). Kandel's study reports 17 of 35 analysts said reports were too static for interactive checking or sensitivity analysis ([Kandel et al., 2012](https://vis.stanford.edu/files/2012-EnterpriseAnalysisInterviews-VAST.pdf)).
- **What it produces.** The deliverable, with the answer first, key assumptions, limits, and a short note on checks done.
- **Common mistake.** Walking through the method in the order the work was done, so the answer arrives last.
- **Sources.** All ten frameworks in the matrix; Minto; R4DS; CFA V(B); AQuA.
- **Confidence: some evidence.** Every framework includes the step. No study was found that tests whether answer-first or any specific format leads to better decisions.

### Step 13. Get sign-off, hand over, and follow up

- **What the analyst does.** Confirm the requester accepts the output. Hand over files and notes. Agree who owns updates. Check later whether the answer held.
- **Questions to ask.** Does the requester agree this answers the question? Who maintains it? When should it be re-checked? What did we learn?
- **What it is.** Formal acceptance and a path for updates.
- **Why it matters.** Fact: AQuA's final stage ends in "sign-off" that confirms the commission was met, records were kept, and assurance was done ([AQuA draft lifecycle page](https://best-practice-and-impact.github.io/aqua_book_revision/analytical_lifecycle.html)). TDSP ends with customer acceptance and handoff to the owner of operations ([Microsoft TDSP](https://github.com/Azure/Microsoft-TDSP/blob/master/Docs/lifecycle-detail.md)). The CFA framework ends with follow-up to check that conclusions are still valid ([IFT summary](https://ift.world/concept1/concept-38-financial-statement-analysis-framework/)). GAO's last step is to update the estimate for actual costs and changes ([GAO, 2020](https://www.gao.gov/assets/gao-20-195g.pdf)). The Macpherson review recommends one senior responsible owner for a model across its life ([Macpherson review, 2013](https://assets.publishing.service.gov.uk/media/5a7c7363e5274a5590059f36/review_of_qa_of_govt_analytical_models_final_report_040313.pdf)).
- **What it produces.** A written acceptance (an email is enough), a handover pack, a named owner, and a review date.
- **Common mistake.** Treating delivery as the end, with no owner for later changes.
- **Sources.** AQuA; TDSP; CRISP-DM deployment and project review; KDD step 9; CFA step 6; GAO steps 11 and 12; IBM feedback; INFORMS.
- **Confidence: some evidence.** Strong agreement in frameworks. Less direct evidence that follow-up prevents failure in small analyses.

### Summary of confidence

| Step | Confidence |
|---|---|
| 1. Frame the question and decision | Strong evidence |
| 2. Agree scope, success test, output | Strong evidence |
| 3. Structure the problem, form hypotheses | Common practice, little evidence |
| 4. Plan the work and the checks | Some evidence |
| 5. Find and collect data | Strong evidence |
| 6. Check data quality | Strong evidence |
| 7. Prepare the data | Strong evidence |
| 8. Analyse | Strong evidence |
| 9. Check and test the work | Strong evidence |
| 10. Interpret and form the answer | Some evidence |
| 11. Document | Strong evidence |
| 12. Communicate | Some evidence |
| 13. Sign off, hand over, follow up | Some evidence |

---

## 4. Evidence on where analysis fails

| Evidence | What it shows | Type and size | Steps it supports |
|---|---|---|---|
| [Hand, 1994](https://academic.oup.com/jrsssa/article/157/3/317/7106789); [Mitroff and Featheringham, 1974](https://onlinelibrary.wiley.com/doi/abs/10.1002/bs.3830190605) | Answering the wrong question is a known and hard problem | Peer-reviewed argument, not a measured rate | 1 |
| [PMI Pulse, Aug 2014](https://www.pmi.org/-/media/pmi/documents/public/pdf/learning/thought-leadership/pulse/requirements-management.pdf) | Poor requirements management was the main cause of missed goals 47% of the time; 5.1% of spend wasted | Industry survey on projects in general | 1, 2 |
| [RAND, Aug 2024](https://www.rand.org/pubs/research_reports/RRA2680-1.html) | Five root causes of AI project failure; top one is misunderstanding or miscommunicating the problem and success measures | 65 interviews; failure defined as perceived failure by the organisation | 1, 2, 5, 6 |
| [Kandel et al., 2012](https://vis.stanford.edu/files/2012-EnterpriseAnalysisInterviews-VAST.pdf) | Pain points in finding, joining, profiling, documenting and sharing data | 35 analysts, 25 organisations | 5, 6, 7, 11, 12 |
| [Panko, 1998](https://scispace.com/pdf/what-we-know-about-spreadsheet-errors-49f2vzgmsq.pdf) | Errors in 94% of 88 audited spreadsheets; group review finds more errors than individuals | Review of audits and experiments | 9 |
| [Herndon, Ash, Pollin, 2013](https://peri.umass.edu/publication/does-high-public-debt-consistently-stifle-economic-growth-a-critique-of-reinhart-and-rogoff/) | A coding error and other choices changed a headline result from −0.1% to 2.2% | One well-known case | 7, 9 |
| [US Senate report, 2013](https://www.hsgac.senate.gov/wp-content/uploads/imo/media/doc/REPORT%20-%20JPMorgan%20Chase%20Whale%20Trades%20(3-26-13).pdf) | A hurried model approval, manual spreadsheet inputs, and calculation errors | One case, official investigation | 9, 11 |
| [Macpherson review, 2013](https://assets.publishing.service.gov.uk/media/5a7c7363e5274a5590059f36/review_of_qa_of_govt_analytical_models_final_report_040313.pdf) | QA varied widely across about 500 business-critical models; the review followed the Intercity West Coast error | Government review | 4, 9, 13 |
| [Silberzahn et al., 2018](https://journals.sagepub.com/doi/full/10.1177/2515245917747646) | Same data, same question, 29 teams: odds ratios from 0.89 to 2.93 | Controlled crowd study | 8, 11 |

Interpretation: failures cluster at the start (wrong question, unclear requirements), in the middle (unchecked data and unchecked logic), and at the end (undocumented work with no owner). This fits the workflow order, but the sources were not designed to map failures onto steps. That mapping is the author's.

---

## 5. Small ad hoc request versus large project

Fact: the sources support scaling effort to the situation.
- AQuA says assurance effort should be "proportionate to the analysis's potential effects, its size and complexity, and the business risks," and that proportionality applies at every stage ([GOV.UK, 2025](https://www.gov.uk/guidance/the-aqua-book)).
- BABOK says practices "must be tailored to the specific conditions" ([BABOK v3](https://learn.ztu.edu.ua/pluginfile.php/336274/mod_resource/content/1/BABOK_Guide_v3_Member.pdf)).
- McKinsey says plan depth should match stakes and time and describes a "one-hour answer" ([McKinsey, 2019](https://www.mckinsey.com/capabilities/strategy-and-corporate-finance/our-insights/how-to-master-the-seven-step-problem-solving-process)).
- Kandel notes not every analysis includes all five workflow stages ([Kandel et al., 2012](https://vis.stanford.edu/files/2012-EnterpriseAnalysisInterviews-VAST.pdf)).
- ICAEW says review and testing should be in proportion to the likelihood and impact of errors ([ICAEW, 2024](https://www.icaew.com/-/media/corporate/files/technical/technology/excel/financial-modelling-code.ashx)).

Interpretation: no source gives a minimum checklist for a small request. The right-hand columns below are the author's reading of how to scale the steps.

| Step | Small ad hoc request (hours) | Large project (weeks or months) |
|---|---|---|
| 1. Frame | One or two clarifying questions. Restate the decision in a line. | Interviews with several stakeholders. Written problem statement approved by the sponsor. |
| 2. Scope | Reply in an email: "I will deliver X by Y using Z. Is that right?" | Formal brief or charter, sign-off, and a change log. |
| 3. Structure | A short list of sub-questions and a first guess. | Issue tree, priority ranking, and hypothesis list. |
| 4. Plan | A few lines. Pick the check you will do. | Work plan, milestones, named reviewer, risk-based review plan. |
| 5. Collect | Use the trusted source. Note its name and date. | Source inventory, data dictionary, access approvals. |
| 6. Quality | Tie to one known total. Scan for blanks and outliers. | Written data quality report and go or no-go decision. |
| 7. Prepare | Keep a short note of any exclusions. | Scripted, versioned preparation with change log. |
| 8. Analyse | The simplest method that answers the question. | Staged analysis, alternatives tested, choices recorded. |
| 9. Check | Self-check against the known total plus a quick second pair of eyes if the stakes are high. | Independent review, sensitivity analysis, uncertainty ranges. |
| 10. Answer | Answer, one caveat, and one next step. | Full synthesis with ranges and options. |
| 11. Document | A short note saved next to the file: source, assumptions, checks. | Full method record, version control, handover pack. |
| 12. Communicate | Two or three lines in the reply, answer first. | Report or deck plus appendix and live walk-through. |
| 13. Sign off | Ask if it answers the question. Save the thread. | Formal acceptance, named owner, review date, lessons learned. |

---

## 6. Disagreements and weak evidence

### Where sources disagree

1. **Number and grain of steps.** AQuA has 4 stages. GAO has 12 steps. Each is correct for its own purpose. Interpretation: the differences come mostly from who the framework is for. Data mining frameworks detail data work. Consulting frameworks detail question framing. Government and finance frameworks detail checking and documentation.
2. **Hypothesis first or data first.** McKinsey describes forming a quick answer and testing it. KDD and CRISP-DM place data exploration before modeling. Fact: in a study of 30 analysts, some said "finding something interesting" is a valid goal, and others rejected it ([Alspaugh et al., 2018](https://escholarship.org/uc/item/04g0z5gn)). No source settles which is better.
3. **How much planning up front.** GAO and CRISP-DM list formal plans. McKinsey warns a fixed long plan "will be outmoded very quickly" ([McKinsey, 2019](https://www.mckinsey.com/capabilities/strategy-and-corporate-finance/our-insights/how-to-master-the-seven-step-problem-solving-process)). Interpretation: both can be true if the plan is sized to the stakes and updated.
4. **Independent review.** AQuA says the analyst and assurer must be independent ([GOV.UK, 2025](https://www.gov.uk/guidance/the-aqua-book)). ICAEW asks for peer review only for models with significant impact ([ICAEW, 2024](https://www.icaew.com/-/media/corporate/files/technical/technology/excel/financial-modelling-code.ashx)). A lone analyst may have no one to ask.
5. **Where the process ends.** CRISP-DM, TDSP, CRISP-ML(Q), IBM and INFORMS continue into deployment, monitoring, or life-cycle management. McKinsey and AQuA end at communication or sign-off. This report ends at delivery plus a follow-up, as the question asked.
6. **Requirements as formal items or as goals.** BABOK works with traced requirements and design options. Analytics frameworks use business goals and success criteria. For a typical finance request, interpretation: a short written brief is the practical middle ground.

### Where evidence is weak

- **No comparison studies.** No study was found that tests one framework against another, or tests the full workflow with business or finance analysts.
- **Origins skew to data mining and machine learning.** KDD, CRISP-DM, IBM, TDSP and CRISP-ML(Q) were built for model-building projects. Finance sources (GAO, CFA, ICAEW) are closer to the target reader but cover estimates, statement analysis, and spreadsheets, not all analyst requests.
- **Failure statistics are broad.** The PMI figures cover projects in general and come from a survey. RAND's definition of failure is "perceived" failure by the organisation, from interviews. The CRISP-ML(Q) paper opens with a claim that 75 to 85 percent of practical ML projects miss sponsors' expectations ([arXiv](https://arxiv.org/html/2003.05155v2)), but the reading did not trace that figure to a primary study, so it is not relied on.
- **Case studies are not rates.** Reinhart-Rogoff and the London Whale show what can go wrong. They do not show how often.
- **Panko's data is old.** The spreadsheet error review is from 1998. The audits it summarises run from the 1980s to 2004 according to the copy read. Current rates were not checked.
- **Hypothesis-first and answer-first methods lack tests.** Both are widely taught. No study found measures their effect.
- **Vendor and consortium links.** SPSS was part of the CRISP-DM consortium. IBM and Microsoft publish their own methods. All are used here as framework documents, not as marketing, and none of the failure evidence relies on vendor claims.
- **Secondary or hosted copies.** The CFA framework steps were read from a test-prep site (IFT), because the CFA Institute page opened did not list them. The Minto summary came from a strategy-toolkit page, not the book. BABOK v3 was read from a university-hosted copy. Panko came from a hosted PDF. Check these against the originals before quoting them in formal work.
- **Dates.** The TDSP date is a repository page date, not a verified release date. The CRISP-DM year (1999) is as cited in a later paper, which gave no publication year for itself on the page read. The R4DS first-edition year was not shown.

### What to check next

1. Confirm the CFA Institute's own text for the financial statement analysis framework.
2. Read Minto's book and the Conn and McLean book directly.
3. Look for field studies of finance and FP&A analysts, since none were found here.
4. Check more recent spreadsheet error studies than 1998.
