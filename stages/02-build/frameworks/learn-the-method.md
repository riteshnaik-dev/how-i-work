# Learn the method

**What:** the user learns **how** to do the analysis from real sources before building it. It works like `stages/01-understand/frameworks/learn-the-topic.md`, but the focus is method, not topic.

**When:** the user has not done this kind of analysis before, or wants to check they are doing it the standard way. Skip for familiar work, and record why.

**Fills:** `build.md` section 9, and `02-build/research/`.

## Depth

| Situation | Depth |
|---|---|
| New method (for example, a first cohort LTV, a first NPV) | Full: 2 to 4 prompts |
| Known method, unsure of one detail | Light: 1 prompt |
| Done it many times | Skip |

## What to research

- **Standard method:** the steps, formulas and variants.
- **Worked example:** a small numeric example to copy the logic from.
- **How to build it in the tool:** Excel layout, key formulas, or SQL or Python patterns.
- **Pitfalls:** common errors, and how to check the result.
- **Choices:** the method choices that change results, and when each is used.

## Prompt template

```
I am an FP&A analyst. I need to [analysis, for example "build a price-volume-mix bridge"] for [generic description].

Please explain:
- The standard method, step by step, with formulas.
- A small worked example with made-up numbers.
- How to lay it out in Excel (or SQL / Python).
- Common mistakes and how to check the result.
- Method choices that change the result, and when to use each.

Cite sources with dates. Separate facts from opinions. Say "unknown" rather than guess.
```

## Rules

Same as Learn the topic:
- **No company data in prompts.**
- **The user runs the research.**
- **AI suggestions are labelled "AI view, verify"** until a source backs them.
- **The user decides** when sources disagree.
