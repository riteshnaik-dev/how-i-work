# Evidence behind the framework

A short summary of the research the stages are built on. Full source reports are in `docs/research/`.

**Strength labels:**
- **Strong:** a meta-analysis, a randomised trial, or many replications.
- **Some:** a few studies, surveys or field data.
- **Practice:** expert doctrine with no outcome test.

Figures were checked against abstracts or summaries. Not every full text was read.

## 1. Understand: framing the request

| Finding | Strength | Source |
|---|---|---|
| Poor requirements management was the main cause in 47% of failed projects | Some (survey) | [PMI Pulse 2014](https://www.pmi.org/-/media/pmi/documents/public/pdf/learning/thought-leadership/pulse/requirements-management.pdf) |
| Incomplete or hidden requirements were the most common problem (48%), and communication flaws the top failure cause | Some (228 firms) | [NaPiRE 2017](https://arxiv.org/html/1707.00144v2) |
| Top root cause of AI project failure: misunderstanding the problem or success measures | Some (65 interviews) | [RAND 2024](https://www.rand.org/pubs/research_reports/RRA2680-1.html) |
| Read-back of critical results reduces errors in spoken orders | Some | [Barenfanger 2004](https://psnet.ahrq.gov/issue/improving-patient-safety-repeating-read-back-telephone-reports-critical-information) |
| People underestimate time: 33.9 days guessed, 55.5 taken | Strong (replicated) | [Buehler, Griffin and Ross 1994](https://bear.warrington.ufl.edu/brenner/mar7588/Papers/buehler-et-al-1994.pdf) |
| If-then plans improve follow-through (d = 0.65) | Strong (94 tests) | [Gollwitzer and Sheeran 2006](https://www.socmot.uni-konstanz.de/publications/implementation-intentions-and-goal-achievement-meta-analysis-effects-and-processes) |
| Imagining failure produces about 30% more reasons | Some | Mitchell, Russo and Pennington 1989 |
| People pick urgent tasks over important ones, even when the urgency is fake | Some | [Zhu, Yang and Hsee 2018](https://hub.jhu.edu/2018/05/31/meeting-deadlines-time-management-behaviors) |
| Status reports skew optimistic; people delay bad news ("mum effect") | Some | [Keil et al. 2014](https://sloanreview.mit.edu/article/the-pitfalls-of-project-status-reporting) |
| A fixed hypothesis can hide unexpected patterns | Some (contested) | Yanai and Lercher 2020; Felin et al. 2021 |
| The full ACH matrix did not improve analysts' judgements | Some | [Dhami, Belton and Mandel 2019](https://strathprints.strath.ac.uk/69049/) |

## 2. FP&A context

| Finding | Strength | Source |
|---|---|---|
| FP&A spends about 47% of time on data collection and validation, and 32% on insight | Some (vendor-sponsored survey) | FP&A Trends Survey 2026 |
| 65% of FP&A staff work at or over capacity; the level of ad hoc work is not sustainable | Some (survey) | AFP 2022 |
| Repeat requests should become standard reports; ask what decision each request serves | Practice | AFP, Managing Ad Hoc Requests (2026) |
| Commentary frame: what happened, what it means, what to do next | Practice | AFP FP&A Guide |

## 3. Build and Check

| Finding | Strength | Source |
|---|---|---|
| 92% of high-stakes AI practitioners hit "data cascades" from neglected data quality | Some | Sambasivan et al. 2021 |
| Same data, 29 teams: results ranged from an odds ratio of 0.89 to 2.93 | Strong | [Silberzahn et al. 2018](https://journals.sagepub.com/doi/full/10.1177/2515245917747646) |
| Single inspectors found 63% of seeded spreadsheet errors; groups of three found 83% | Strong (experiment) | [Panko 1999](https://jmis-web.org/articles/753) |
| 64% of audited operational spreadsheets had confirmed errors | Some | Powell, Baker and Lawson 2008 |
| 24% of Enron spreadsheets with formulas had an Excel error | Some | Hermans and Murphy-Hill 2015 |
| People miss errors in their own work; a break or a change of mode helps | Some | Daneman and Stainton 1993; Sio and Ormerod 2009 |

**Note:** a "92% group review" figure sometimes credited to Panko could not be traced to a source. Do not use it.

## 4. Deliver

| Finding | Strength | Source |
|---|---|---|
| Giving uncertainty as a numeric range barely reduces trust; vague words reduce it more | Strong (5 experiments) | [van der Bles et al. 2020](https://pmc.ncbi.nlm.nih.gov/articles/PMC7149229) |
| Needlessly complex words make writers seem less intelligent | Some | Oppenheimer 2006 |
| Answer-first (BLUF, pyramid) formats | Practice (no controlled tests) | Minto 1987 |

## 5. Learn

| Finding | Strength | Source |
|---|---|---|
| Debriefs improve performance by about 25% (d = 0.67) | Strong (46 samples) | [Tannenbaum and Cerasoli 2013](https://pubmed.ncbi.nlm.nih.gov/23516804/) |
| Comparing what was expected with what happened makes debriefs stronger | Strong | Keiser and Arthur 2021 |
| Habits take about 66 days on average | Some | Lally et al. 2010 |
| Working memory holds about 4 chunks, so keep top-level steps few | Strong | Cowan 2001 |
| A mandated checklist without ownership showed no effect | Strong | Urbach et al. 2014 |

## 6. AI in the work

| Finding | Strength | Source |
|---|---|---|
| Inside AI's frontier: about 40% higher quality. On a task mixing spreadsheet data with business context: 19 points less likely to be correct | Strong (758 consultants) | [Dell'Acqua et al. 2023](https://www.hbs.edu/faculty/Pages/item.aspx?num=64700) |
| Writing tasks: about 40% faster, 18% better | Strong | [Noy and Zhang 2023](https://www.science.org/doi/10.1126/science.adh2586) |
| Experienced developers were 19% slower with AI but believed they were faster | Strong (small) | [METR 2025](https://arxiv.org/abs/2507.09089) |
| The best finance agents score about 68% on analyst tasks | Some (benchmark) | [Vals AI Finance Agent](https://vals.ai/benchmarks/finance_agent) |
| Higher trust in AI goes with less critical thinking | Some (survey) | [Lee et al. CHI 2025](https://www.microsoft.com/en-us/research/publication/the-impact-of-generative-ai-on-critical-thinking/) |
| Prefer simple, fixed workflows with human checkpoints over autonomous agents | Practice | [Anthropic, Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) |
| Review all AI output with professional scepticism; scale review to risk | Practice | [ICAEW Generative AI Guide](https://www.icaew.com/technical/technology/artificial-intelligence/generative-ai-guide/dos-and-donts) |

**What this means for the framework**
- AI drafts, structures and writes code.
- Humans choose the question, own the judgement, and verify every number.
- Each stage ends at a human approval gate.
