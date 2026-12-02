# Stage 01: Understand

**Status:** v2

**Goal:** turn a raw request into a confirmed brief. The user learns the topic from real sources along the way. The brief covers the real question, the decision it serves, scope and definitions, what data exists, size, time box, and a first view of the answer. No data analysis happens in this stage.

**Why it matters:** the most common way analysis fails is answering the wrong question. Unclear requirements are a top cause of failed projects. Evidence: `docs/evidence.md`, section 1.

**Output:** in the project's `01-understand/` folder:
- `research/research-prompts.md`
- `research/[topic].md`: the user's findings, one file per prompt
- `brief.md`: the working brief, built from `output-template.md`
- `project-charter.docx`: the professional record of what was agreed, built from `charter-template.md` and formatted per `style/`. It becomes part of the final packet.

**Three phases.** Record the current phase in `PROJECT.md` after every step, so any agent can resume.

| Phase | Steps | Ends with |
|---|---|---|
| **A. The request** | A0 to A4 | Basics agreed |
| **B. Research** | B1 to B4 | The user goes off to research. The session pauses. |
| **C. The brief** | C1 to C9 | `brief.md` approved and Project Charter created |

---

# Phase A. The request

## A0. Prepare

Read:
- `notes.md` in this folder
- `PROJECT.md`
- from `_workspace/`:
  - `company-context.md`
  - `glossary.md`
  - `repeat-requests.md`
  - `time-log.md`

## A1. Capture the request (S, M, L)

1. **Ask:** "What is the request?"
2. **Original or summary?** If the user gives a summary, ask once: "Is there an original message (email, chat)? If so, please paste it. Exact words like 'own' vs. 'support' change the scope." If there is none, record "Summary by user".
3. **Save it word for word** in section 1 of `brief.md`. Do not reword it.
4. **Context.** Ask who asked (role is enough), how it came in, and when.
5. **Repeat check.** If it looks like an entry in `repeat-requests.md`, ask: "This looks like a repeat of [X]. Reuse that project as a starting point?"

## A2. Decision basics (S, M, L)

Use `frameworks/decision-framing.md`. These need no topic knowledge:
1. What decision will this help someone make?
2. Who makes it?
3. When is it needed? If it is ongoing, ask for both the first date and how often it refreshes.
4. What form should the answer take: just the number, the number plus why, or a recommendation? This sets how much to build.

The remaining decision-framing questions (what changes based on the answer, precision) can wait for phase C.

## A3. Type and size (S, M, L)

Show both guides below, then propose a type and a size, each with a one-line reason. The user confirms. A request can have a main type plus a second type.

**Request types**

| Type | Typical ask |
|---|---|
| **Variance** | "Why are we over or under budget, forecast or last year?" |
| **Forecast / plan** | "What will Q4 look like?" "Build next year's budget for X." |
| **Data pull** | "Can you send me the number for X?" |
| **Business case** | "Should we invest in X?" "What is the ROI of Y?" |
| **Model** | "Build or fix a model for X." |
| **Deep dive** | "Help us understand the market, competitor, customer or trend X." |
| **Exec pack** | "Prepare the board or leadership slides for X." |
| **Recurring report** | A monthly or weekly report, or a change to one. |
| **New function or process** | "Take ownership of X." "Set up a process for Y." Something the user will run on an ongoing basis. |

**Sizes:** show the size guide from `AGENTS.md`. If unsure, pick the bigger size.

**If the size is S:** switch to `stages/fast-path.md` now. It covers the rest of all 5 stages with 3 stops.

## A4. Close phase A

Show a 3-line summary: the request, the decision, the type and size. Ask: "Are these basics right?" Then go to phase B.

---

# Phase B. Research

Follow `frameworks/learn-the-topic.md`.

## B1. Agree the depth

Ask: "How well do you know this topic: new, some, or well?" Show the depth table from the framework file. Agree on full, light or skip.
- **Skip:** record the reason in section 16 of the brief and go to phase C.

## B2. Write the prompts

Write the research questions, then turn each into a ready-to-paste prompt using the framework's template. Save them to `01-understand/research/research-prompts.md`, including:
- a verify list of every "AI view, verify" claim made so far
- the file name each finding should be saved as, named by topic

## B3. Hand over to the user

Tell the user, in this format:

> **Your research step**
> 1. Run each prompt in your research tool (one prompt per session).
> 2. Save each result in `[project]/01-understand/research/` named by topic, for example `cost-allocation.md`. Include the sources the tool gave.
> 3. Get back to me once the research is done. Say "research is done" or "continue [project name]".

## B4. Pause

Set `PROJECT.md` to: stage 01, phase B, **Waiting on research**. End the session here. Do not continue to phase C until the user comes back.

---

# Phase C. The brief

## C1. Review the research

1. Read every file in `01-understand/research/`. If any planned file is missing, ask whether to wait or go on without it.
2. Walk the user through the findings, briefly:
   - **Key learnings**, with sources.
   - **Where sources disagree.**
   - **The verify list.** Mark each claim Verified, Contradicted or Unverified.
   - **Gaps.** If there are major gaps, offer one or two more prompts.
3. Ask: "Anything in the research that changes how you see the request?"
4. Write section 16 of the brief.

## C2. Data check (S, M, L)

**Rule: the goal is set only after we know what data exists.** The research shows what data this kind of work needs. This step finds out what the user has.

Follow the "Data check" section of `frameworks/scope-and-definitions.md`:
1. List the data the research says is needed. For each item, note the level (for example, by account, by product, monthly) and the likely source.
2. Ask: yes, no or not sure for each one. Several can go in one question.
3. For each "no": find a proxy (marked "AI view, verify") or put it on the gap list.
4. Record any mappings kept outside the source data, and who owns them.
5. Fill section 9 of the brief.

This step checks that the data **exists**. Whether the data is **good** (complete, ties to trusted totals) is checked in stage 02.

## C3. Interview with the frameworks

Work through the frameworks the table selects, in order. Each file lists the questions. Use the research and the data check to inform your guesses, and cite them. The key question and scope must stay within what the data check says is possible.

| # | Framework | File | S | M | L | Always for type |
|---|---|---|---|---|---|---|
| 1 | Decision framing (the rest) | `frameworks/decision-framing.md` | yes | yes | yes | all |
| 2 | Key question (SCQA) | `frameworks/key-question-scqa.md` | | yes | yes | Deep dive, Business case, Exec pack, New function |
| 3 | Scope and definitions | `frameworks/scope-and-definitions.md` | light | yes | yes | all |
| 4 | Issue tree and hypotheses | `frameworks/issue-tree-hypotheses.md` | | yes | yes | Variance, Deep dive, Business case |
| 5 | Stakeholder map | `frameworks/stakeholder-map.md` | | | yes | Business case, Exec pack, New function |
| 6 | Pre-mortem | `frameworks/pre-mortem.md` | | optional | yes | New function |
| 7 | Time box | `frameworks/time-box.md` | yes | yes | yes | all |

"light" means ask only for period, metric definition and format, plus the threshold for Variance requests.

If a framework turns up a need for data that the data check didn't cover, go back to C2 for that item.

**Coach, don't just answer.** When you suggest a method, benchmark or threshold the research does not cover, label it "AI view, verify", add it to the verify list, and offer a prompt to check it.

## C4. Draft the brief

- Fill `output-template.md` and save it as `01-understand/brief.md`.
- Mark every item **Confirmed**, **Assumed** or **Open**.
- For S, sections marked M or L can say "n/a (size S)".

## C5. Read-back to the requester

- Draft the read-back using `frameworks/read-back.md`. The user sends it. You never send messages.
- Set the brief status to **Awaiting requester confirmation**. When the user reports the reply, update the brief.
- **Exception:** for S, the user may skip the read-back if they own the question or the ask is already clear. Record why.

## C6. Exit checklist

Confirm each line. List any gaps to the user.

**All sizes**
- [ ] The decision, the decision owner and the deadline (or refresh cycle) are known.
- [ ] Type and size are agreed.
- [ ] Research is done, or skipped with a reason.
- [ ] Every "AI view, verify" item is marked Verified, Contradicted or Unverified.
- [ ] Key definitions and the period are clear.
- [ ] Data availability is checked. Anything without data is on the gap list, not in scope.
- [ ] A time box is set.
- [ ] The read-back is confirmed, or skipped with a reason (S only).

**M and L add**
- [ ] The key question is one sentence.
- [ ] The issue tree has its main branches, plus the expected answer and at least one competing explanation.
- [ ] The first data needs are listed for stage 02.
- [ ] Open questions have an owner.

**L adds**
- [ ] Stakeholders are mapped, including a named reviewer.
- [ ] Pre-mortem done: top 3 risks, each with a prevention step.
- [ ] Check-in dates are agreed.

## C7. Gate

1. Show a 5-line summary:
   - one-line ask
   - decision
   - size and time box
   - expected answer
   - open items
2. Ask: "Approve stage 01?"

## C8. Project Charter

After approval:
1. Build `01-understand/project-charter.docx` from `charter-template.md`, using only the approved `brief.md`.
2. Format it per `style/documents.md` and `style/writing.md`. If `_workspace/brand.md` exists, it overrides the style defaults.
3. Show the user a summary and ask: "Is the charter ready to share?"
4. For S, offer it only if the result will be presented.

If the agent cannot create .docx files, save the charter as `project-charter.md` and tell the user to paste it into the Word template.

## C9. Hand-off

On approval:
- Update `PROJECT.md`.
- Add a row to `_workspace/time-log.md` with the estimate.
- If this is a repeat request, update `_workspace/repeat-requests.md`.
- Tell the user the next stage is 02 Build, which starts from section 15 of the brief.

---

## Do not, in this stage

- Do not answer the request or analyse data. That is stage 02.
- Do not lecture on the topic. Give research prompts.
- Do not present AI knowledge as fact. Label it "AI view, verify" until a source backs it.
- Do not invent definitions. Ask, or mark them Assumed.
- Do not put a metric or analysis in scope if its data does not exist. Put it on the gap list.
- Do not let a named output ("build a dashboard") replace the question behind it.

## AI vs. human in this stage

| AI does well | Human owns |
|---|---|
| Spotting what is vague in the request | Choosing the real question |
| Writing research prompts | Running the research and judging the sources |
| Drafting questions, the issue tree and the read-back | Knowing what the requester really needs |
| Suggesting competing explanations and risks | Judging which risks matter |
