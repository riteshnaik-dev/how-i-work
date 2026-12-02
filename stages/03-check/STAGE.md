# Stage 03: Check

**Status:** v1

**Goal:** make sure the work is right before anyone sees it. Two questions:
- **Verification: did we build it right?** The numbers, formulas and logic are correct.
- **Validation: did we build the right thing?** It answers the key question and serves the decision.

**Why it matters:**
- People make errors in 1% to 5% of formula cells, and builders badly underestimate their own error rates.
- One person checking finds about 63% of errors. A group of three finds about 83% (Panko 1999).
- Automated error flags catch very few real errors.

So checking must be planned, done in a different mode from building, and done by someone else when the stakes are high. Evidence: `docs/evidence.md`, section 3.

**Input:**
- `02-build/build.md`, especially:
  - section 8, the highest-risk items
  - section 7, choices and assumptions
- the workbook and scripts
- `01-understand/brief.md`: the key question, the decision and the success test

**Output** in the project's `03-check/` folder:
- `check.md`, from `output-template.md`
- `assurance-note.md`, from `assurance-note-template.md`. It becomes the "What was checked" section of the final packet.

**Five phases.** Record the current phase in `PROJECT.md` after every step.

| Phase | Steps | Ends with |
|---|---|---|
| **A. Plan the checks** | A0 to A2 | Check plan agreed |
| **B. Verify** | B1 to B4 | Numbers and logic checked |
| **C. Validate** | C1 to C3 | It answers the question, and makes sense |
| **D. Review and fix** | D1 to D3 | Issues fixed and rechecked |
| **E. Write up** | E1 to E4 | `check.md` approved, assurance note ready |

**Size guide.** Effort follows the risk of the decision, not the effort spent building (AQuA Book; ICAEW).

| | S | M | L |
|---|---|---|---|
| A. Plan | Pick 2 or 3 checks | Risk-based plan | Risk-based plan with a named reviewer |
| B. Verify | Tie-out | Tie-out, second-method recompute, stress tests, spreadsheet review (structural) | All of M, plus a detailed spreadsheet review of high-risk areas |
| C. Validate | Sense check | Sense check, self-review in a different mode, AI critic pass | All of M |
| D. Review | Self: check backwards from each output number to its source | Self, plus a quick second pair of eyes on the headline numbers if possible | Independent human reviewer. Recheck after fixes |
| E. Write up | Short `check.md` | Full `check.md` and assurance note | Full, with reviewer sign-off |

If time is short and checks must be cut, say so in the assurance note. Never imply more checking than was done.

---

# Phase A. Plan the checks

## A0. Prepare

Read:
- `notes.md` in this folder
- `PROJECT.md`
- `01-understand/brief.md`
- `02-build/build.md`
- the files listed in it

## A1. Build the check plan (S, M, L)

Follow `frameworks/check-plan.md`:
1. List the risks: start from section 8 of `build.md`, then add any you see.
2. For each risk, pick the check that would catch it.
3. For L, confirm the independent reviewer named in stage 01 and book their time.

## A2. Agree the plan

Show the check plan as a table: risk, check, who, status. Ask: "Is this the right level of checking?"

---

# Phase B. Verify: did we build it right?

## B1. Tie-outs and recompute (S, M, L)

Follow `frameworks/tie-outs-and-recompute.md`:
- totals tie to the source and to the trusted figure
- subtotals add up
- the same number matches everywhere it appears
- the key numbers are recomputed by a different method (M, L)

## B2. Spreadsheet review (M, L)

Follow `frameworks/spreadsheet-review.md`:
- structural review for M
- structural, data, analytical and detailed reviews of high-risk areas for L
- check for hidden rows, sheets, external links and leftover data

## B3. Stress tests (M, L)

Follow `frameworks/stress-tests.md`. Run the delta test, a zero input and an extreme input on the key assumptions, and check the outputs move as they should.

## B4. AI-touched items (S, M, L)

Follow `frameworks/ai-output-check.md`. List everything AI produced or drafted:
- formulas
- scripts
- text
- citations

Check each one. Open every cited source. Confirm every quote exists.

---

# Phase C. Validate: did we build the right thing?

## C1. Sense check (S, M, L)

Follow `frameworks/sense-check.md`:
- Does it answer the key question and serve the decision?
- Do the results make sense against history, budget and benchmarks?
- Were the competing explanations really tested?

## C2. Self-review in a different mode (S, M, L)

Follow `frameworks/self-review.md`. Rereading is not enough. Change mode: take a break, explain it aloud, and check backwards from output to source.

## C3. AI critic pass (M, L)

Follow `frameworks/ai-output-check.md`, section "Critic pass". Use a fresh AI session with no memory of the build, and give it the files. It looks for errors and weak logic. Treat its findings as leads to check. It is never the only check, and never the reviewer of record.

---

# Phase D. Review and fix

## D1. Independent review (L; optional M)

Follow `frameworks/independent-review.md`. Brief the reviewer on:
- the key question
- the high-risk items
- what to look at

They log their findings.

## D2. Fix

Log every issue in section 6 of `check.md`, with:
- **Severity:**
  - **Critical:** changes the answer or the decision.
  - **Major:** changes a number shown to the reader.
  - **Minor:** presentation only.
- **Location.**
- **Fix.**

Fix the issues in the stage 02 files and note them in `build.md`.

**If a critical issue changes the answer:** tell the user right away. Ask whether the requester needs to hear about a change of direction now (bad news early).

## D3. Recheck after fixes

Rerun the checks touched by any fix. Late edits are where new errors slip in. Mark each issue **Fixed and rechecked**.

---

# Phase E. Write up

## E1. Draft `check.md`

Fill `output-template.md` and save it as `03-check/check.md`.

## E2. Assurance note

Fill `assurance-note-template.md` and save it as `03-check/assurance-note.md`. Keep it short and honest:
- what was checked
- by whom
- what was found and fixed
- what was **not** checked

It goes into the final packet.

## E3. Exit checklist

**All sizes**
- [ ] Totals tie to the source and the trusted figure.
- [ ] Every AI-touched item is checked, and every citation is opened.
- [ ] The result answers the key question in the brief.
- [ ] Self-review was done in a different mode, not just a reread.
- [ ] All issues are logged, and the critical and major ones are fixed.
- [ ] The limits are stated.

**M and L add**
- [ ] Key numbers are recomputed by a second method.
- [ ] Stress tests are done on the key assumptions.
- [ ] Structural spreadsheet review is done.
- [ ] The AI critic pass is done, and its leads are checked.
- [ ] The assurance note is written.

**L adds**
- [ ] An independent human reviewer checked the high-risk items, and signed off.
- [ ] Everything changed after the review is rechecked.

## E4. Gate and hand-off

1. Show a 4-line summary:
   - checks done
   - issues found and fixed
   - what is not checked
   - confidence
2. Ask: "Approve stage 03?"
3. On approval, update `PROJECT.md` and go to 04 Deliver.

---

## Do not, in this stage

- Do not count a reread as a check.
- Do not let AI be the only checker, or the final one.
- Do not use IFERROR(..., 0), or delete checks that fail, to make a check sheet go green.
- Do not edit after the checks without rechecking.
- Do not claim more checking than was done.

## AI vs. human in this stage

| AI does well | Human owns |
|---|---|
| Writing check formulas and test scripts | Deciding how much checking the decision needs |
| A critic pass: finding leads and weak logic | Judging whether a lead is a real error |
| Comparing numbers across files | Knowing whether the answer makes business sense |
| Drafting the assurance note | Signing off |
