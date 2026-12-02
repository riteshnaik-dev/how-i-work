# Stage 01: Understand

**Status:** v1

**Goal:** turn a raw request into a confirmed brief. The brief covers the real question, the decision it serves, scope and definitions, size, time box, and a first view of the answer. No data work happens in this stage.

**Why it matters:** the most common way analysis fails is answering the wrong question. Unclear requirements are a top cause of failed projects. Ten minutes here saves days later. Evidence: `docs/evidence.md`, section 1.

**Input:**
- The request, word for word.
- Who asked.
- Any attachments.

**Output:** `01-understand.md` in the project folder, built from `output-template.md`.

---

## Step 0. Prepare

Read:
- `notes.md` in this folder
- `PROJECT.md`
- from `<projects_root>/_workspace/`:
  - `company-context.md`
  - `glossary.md`
  - `repeat-requests.md`
  - `time-log.md`

## Step 1. Capture the request (S, M, L)

- Save the request word for word in section 1 of the output. Do not reword it.
- Note who asked (role), how it came in (email, chat, meeting) and the date.
- **Repeat check:** if the request looks like one in `repeat-requests.md`, say so and ask: "This looks like a repeat of [X]. Reuse that project's outputs as a starting point?"

## Step 2. Classify: request type and size (S, M, L)

Propose a type and a size, each with a one-line reason. The user confirms.

**Request types**

| Type | Typical ask |
|---|---|
| **Variance** | "Why are we over or under budget, forecast or last year?" |
| **Forecast / plan** | "What will Q4 look like?" "Build next year's budget for X." |
| **Data pull** | "Can you send me the number for X?" |
| **Business case** | "Should we invest in X?" "What is the ROI of Y?" |
| **Model** | "Build or fix a model for X." |
| **Deep dive** | "Help us understand the market, competitor, customer or trend X." A strategic question that needs outside research. |
| **Exec pack** | "Prepare the board or leadership slides for X." |
| **Recurring report** | A monthly or weekly report, or a change to one. |

**Sizes:** S, M or L, as defined in `AGENTS.md`. If unsure, pick the bigger size.

## Step 3. Interview with the frameworks (S, M, L)

Work through the frameworks this table selects, in this order. Each framework file lists the questions to ask. Follow the interview rules in `AGENTS.md`: one question at a time, and offer a best guess.

| # | Framework | File | S | M | L | Always for type |
|---|---|---|---|---|---|---|
| 1 | Decision framing | `frameworks/01-decision-framing.md` | yes | yes | yes | all |
| 2 | Key question (SCQA) | `frameworks/02-key-question-scqa.md` | | yes | yes | Deep dive, Business case, Exec pack |
| 3 | Scope and definitions | `frameworks/03-scope-and-definitions.md` | light | yes | yes | all |
| 4 | Issue tree and hypotheses | `frameworks/04-issue-tree-hypotheses.md` | | yes | yes | Variance, Deep dive, Business case |
| 5 | Stakeholder map | `frameworks/05-stakeholder-map.md` | | | yes | Business case, Exec pack |
| 6 | Pre-mortem | `frameworks/06-pre-mortem.md` | | optional | yes | |
| 7 | Time box | `frameworks/07-time-box.md` | yes | yes | yes | all |
| 8 | Read-back | `frameworks/08-read-back.md` | yes | yes | yes | all |

"light" means ask only for period, metric definition and format.

## Step 4. Draft the brief (S, M, L)

- Fill `output-template.md` and save it as `01-understand.md` in the project folder.
- Mark every item **Confirmed**, **Assumed** or **Open**.
- For S, sections marked M or L in the template can say "n/a (size S)".

## Step 5. Read-back to the requester (S, M, L)

- Draft the read-back message using `frameworks/08-read-back.md`.
- The user sends it. You do not send messages yourself.
- Set the brief status to **Awaiting requester confirmation**.
- When the user reports the reply, update the brief and set the status to **Confirmed by requester on [date]**.
- **Exception:** for S, the user may skip the read-back if they own the question or the ask is already clear. Record "Read-back skipped: [reason]".

## Step 6. Exit checklist

Confirm each line. List any gaps to the user.

**All sizes**
- [ ] The decision this supports, the decision owner and the deadline are known.
- [ ] Type and size are agreed.
- [ ] Key metric definitions and the period are clear.
- [ ] A time box is set.
- [ ] The read-back is confirmed, or skipped with a reason (S only).

**M and L add**
- [ ] The key question is written as one sentence.
- [ ] The issue tree has the main branches, and the expected answer plus at least one competing explanation are written.
- [ ] The first data needs are listed for stage 02.
- [ ] Open questions have an owner.

**L adds**
- [ ] Stakeholders are mapped, including who reviews the work.
- [ ] Pre-mortem done: top 3 risks, each with a prevention step.
- [ ] Check-in dates are agreed with the requester.

## Step 7. Gate and hand-off

1. Show the user a 5-line summary:
   - one-line ask
   - decision
   - size and time box
   - expected answer
   - open items
2. Ask: "Approve stage 01?"
3. On approval:
   - Update `PROJECT.md`.
   - Add a row to `_workspace/time-log.md` with the estimate. Leave the actual blank.
   - If this is a repeat request, update `_workspace/repeat-requests.md`.
4. Tell the user the next stage is 02 Build, and that it starts from section 15 of the brief.

---

## Do not, in this stage

- Do not answer the request or pull data. That is stage 02.
- Do not invent definitions. Ask, or mark them Assumed.
- Do not let a named output ("build a dashboard") replace the question behind it. Ask what decision it serves.

## AI vs. human in this stage

| AI does well | Human owns |
|---|---|
| Spotting what is vague in the request | Choosing the real question |
| Drafting questions, the issue tree and the read-back | Knowing what the requester really needs |
| Suggesting competing explanations and risks | Judging which risks matter |
