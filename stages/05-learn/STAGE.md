# Stage 05: Learn

**Status:** v1

**Goal:** close the project, learn from it, and feed the lessons back. Every project should make the next one faster and better, and make the user more expert.

**Why it matters:**
- Teams that debrief perform about 25% better (Tannenbaum and Cerasoli 2013).
- Debriefs work best when they compare what was expected with what happened (Keiser and Arthur 2021).
- Without a time log, estimates stay guesses. People plan too optimistically (Buehler et al. 1994).

Evidence: `docs/evidence.md`, section 5.

**Input:**
- `01-understand/brief.md`: the expected answer, the time box, the success test
- `02-build/build.md`: expected vs. actual findings (section 6)
- `03-check/check.md`: the issue log
- `04-deliver/deliver.md`: the reply, the follow-ups and the notes for stage 05
- `PROJECT.md`

**Output:**
- `05-learn/learn.md`, from `output-template.md`
- updates to `_workspace/` files: time log, repeat requests, company context, glossary, learning log
- generic lessons in the repo's `stages/*/notes.md`, only after the user says yes to each one

**Four phases.** Record the current phase in `PROJECT.md` after every step.

| Phase | Steps | Ends with |
|---|---|---|
| **A. Review** | A0 to A3 | After-action review done |
| **B. Capture** | B1 to B4 | Logs and workspace updated |
| **C. Improve the framework** | C1 to C3 | Lessons approved and written back |
| **D. Close** | D1 to D3 | Project marked Closed |

**Size guide**

| | S | M | L |
|---|---|---|---|
| Time | About 5 minutes | About 15 minutes | 30 to 45 minutes |
| Review | The 4 questions, short answers | The 4 questions plus expected vs. actual | All of M, plus feedback from the requester and the reviewer |
| Lessons | 0 or 1 | 1 to 3 | Up to 5 |
| Learning log | One line | Yes | Yes, with research prompts for next time |

---

# Phase A. Review

## A0. Prepare

Read:
- `notes.md` in this folder
- the input files above

## A1. Gather the facts

Pull, without judging yet:
- the expected answer and the time box (brief)
- what the data showed (`build.md` section 6)
- the issues found in stage 03, by severity
- the actual hours (ask the user)
- the requester's reply (`deliver.md` section 8)

## A2. After-action review

Follow `frameworks/after-action-review.md` and `frameworks/expected-vs-actual.md`. Ask the user the questions **one at a time:**
1. What did we expect?
2. What happened?
3. Why was there a difference?
4. What do we keep, and what do we change?

Focus on what to do differently, not on blame.

## A3. What I learned

Follow `frameworks/learning-log.md`. Ask the user:
- What do you understand now that you did not before?
- What would you still struggle to explain?

For the second answer, give 1 or 2 research prompts for later.

---

# Phase B. Capture

## B1. Time log

Add the actual hours to the row in `_workspace/time-log.md`. Note why it ran over or under.

## B2. Repeat requests

Follow `frameworks/repeat-requests.md`. Update `_workspace/repeat-requests.md`. On the third time, propose a standard report, template or self-service view.

## B3. Company knowledge

Company-specific lessons stay out of the repo. Add them to `_workspace/`:
- `company-context.md`: systems, data quirks, stakeholder preferences
- `glossary.md`: any metric definition agreed in this project

Show each addition and ask before writing.

## B4. Learning log

Add the A3 answers to `_workspace/learning-log.md`.

---

# Phase C. Improve the framework

## C1. Draft generic lessons

Follow `frameworks/lesson-writing.md`. Turn each "change" from the review into a lesson for the right stage. Remove company names, people, figures and anything that could identify the company.

## C2. Get a yes on each lesson

Show each lesson exactly as it will be written, and the file it goes to. Write it only after the user says yes. The repo may be public.

- **If the user owns the repo:** add the lesson to `stages/<stage>/notes.md`. Commit and push it as the user's git setup allows.
- **If the user cannot write to the repo** (they are using someone else's link): save the lesson to `_workspace/framework-lessons.md` instead.

## C3. Examples and bigger changes

- If something worked well (a read-back, a prompt, a summary), offer a generic version for that stage's `examples.md`.
- If a lesson means a step in a `STAGE.md` should change, propose the change as its own item. Do not edit a `STAGE.md` without a yes.

---

# Phase D. Close

## D1. Tidy the project folder

- Final files are in `04-deliver/`. Drafts and old versions are in `archive/` subfolders.
- Raw data stays in `02-build/data/raw/`, unchanged.
- Nothing personal or confidential is left outside the project folder.

## D2. Exit checklist

**All sizes**
- [ ] The after-action review is done, with expected vs. actual.
- [ ] Actual hours are in the time log.
- [ ] The repeat-request log is updated.
- [ ] Each lesson was approved by the user before it was written.
- [ ] No company data went into the repo.

**M and L add**
- [ ] The learning log is updated.
- [ ] Company context and glossary are updated, where needed.

**L adds**
- [ ] Feedback from the requester and the reviewer is included.

## D3. Gate and close

1. Show a 3-line summary: the main lesson, hours vs. estimate, and what was written where.
2. Ask: "Close the project?"
3. On a yes, set `PROJECT.md` to **Closed** with the date.

---

## Every month (optional)

Follow `frameworks/framework-review.md`: look across the closed projects and the notes files, promote lessons that keep repeating into the `STAGE.md` steps, and prune the rest.

---

## Do not, in this stage

- Do not skip it because the project went well. Success has lessons too.
- Do not write any lesson to the repo without the user's yes on the exact text.
- Do not put company names, people or figures in the repo.
- Do not turn the review into blame.

## AI vs. human in this stage

| AI does well | Human owns |
|---|---|
| Pulling expected vs. actual from the files | Saying why things happened |
| Drafting generic lessons and scrubbing company detail | Approving every lesson |
| Spotting repeats across the logs | Deciding what to standardise |
| Writing research prompts for gaps | Doing the learning |
