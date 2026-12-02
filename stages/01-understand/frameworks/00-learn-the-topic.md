# Learn the topic

**What:** before the interview fills in the brief, the user learns the topic from real sources. The agent coaches. It writes research prompts, the user runs them, and together they check what the sources say against what the AI said.

**Why:** two reasons.
1. **The analyst must own the knowledge.** If the AI supplies the answers, the analyst can't defend them to a CFO and doesn't grow.
2. **AI is often wrong on finance topics, and sounds sure when it is.** More trust in AI goes with less critical thinking. See `docs/evidence.md`, section 6.

**When:**

| Situation | Depth |
|---|---|
| The topic is new to the user, or it is a Deep dive, Business case or Model | Full: 3 to 6 research prompts |
| The topic is familiar, but some terms or methods are unclear | Light: 1 or 2 prompts on the unclear parts |
| The topic is well known (for example, a routine variance) | Skip. Record "Research skipped: familiar topic" |

Ask the user which one fits. Do not assume.

**Fills:** output section 16 (Research), plus files in the project's `01-understand/research/` folder.

## How

1. **Ask what they already know.** "How well do you know [topic]? New, some, or well?" Show the depth table above.
2. **Write the research questions.** Cover:
   - **Foundations:** what it is, why it matters, the core terms.
   - **Methods:** standard formulas, variants, how practitioners do it.
   - **Pitfalls:** common mistakes and debates.
   - **Benchmarks:** what good looks like, with sources and dates.
   - **Operating it:** for anything recurring, how it is run and governed.
   - **Specific choices:** one question for each method choice already raised in the request.
3. **Turn each question into a ready-to-paste prompt.** Use the template below. Save the prompts to `01-understand/research/00-research-prompts.md` in the project.
4. **The user runs the prompts** in a research tool (Perplexity, Gemini Deep Research, Claude research, ChatGPT deep research). The agent does not run them for the user unless asked.
5. **The user brings back the findings.** Save each one in `01-understand/research/` as `01-[topic].md`, `02-[topic].md`, and so on.
6. **Review together.** For each finding:
   - Do the sources look primary and credible?
   - Do the sources agree with each other?
   - Does it support or contradict anything the AI said earlier?
7. **Write section 16 of the brief:** the key learnings, the open debates, and the verify list with each claim marked Verified, Contradicted or Unverified.

## Rules

- **Mark every AI suggestion as "AI view, verify"** until a source backs it. This applies to the whole stage, not only this step.
- **Keep a verify list.** Each time the agent suggests a method, benchmark or threshold, add it to the list.
- **No company data in research prompts.** Describe the company generically: "a B2B SaaS company with about X customers".
- **The user decides.** When sources disagree, lay out the options and give a pick with a why. The user chooses.

## Prompt template

```
I am an FP&A analyst working on [topic] for [generic company description].

Research question: [question]

Please cover:
- [point 1]
- [point 2]
- [point 3]

Rules:
- Cite primary sources (official bodies, research, operator or investor publications). Give dates.
- Separate facts from opinions.
- Note where sources disagree.
- Say "unknown" rather than guess.
```

## Example research questions by request type

| Type | Example questions |
|---|---|
| Model / metrics | What are the standard metrics and formulas? Which variants exist? What do practitioners get wrong? |
| Variance | What are the usual drivers for this cost or revenue line in this industry? |
| Forecast | Which forecasting methods fit this line, and what accuracy is normal? |
| Business case | How is this type of investment usually evaluated? What benchmarks exist for payback? |
| Deep dive | Market size and growth, main players, recent moves, and the debates in the industry. |

## Source

- Dell'Acqua et al. (2023): AI users were 19 points less likely to be correct on a task outside AI's frontier.
- Lee et al. (CHI 2025): more trust in AI went with less critical thinking.
- ICAEW Generative AI Guide: review AI output with professional scepticism, and never treat AI as an authoritative source.
