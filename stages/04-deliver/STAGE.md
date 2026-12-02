# Stage 04: Deliver

**Status:** v1

**Goal:** turn the checked results into a clear answer the audience can act on, package it in one consistent style, and hand it over.

**Why it matters:**
- Busy readers decide from the first lines. Put the answer first.
- Ranges given as numbers keep trust better than vague words (van der Bles et al. 2020).
- Plain words make the writer seem more capable, not less (Oppenheimer 2006).

Evidence: `docs/evidence.md`, section 4.

**Input:**
- `01-understand/brief.md`: the audience, the decision, the format agreed, the deadline
- `01-understand/project-charter.docx`
- `02-build/build.md` and the workbook
- `03-check/check.md` and `assurance-note.md`

**Output** in the project's `04-deliver/` folder:
- `deliver.md`, from `output-template.md`
- the final files, named per `style/packet.md`:
  - the packet (PDF), for M and L
  - the Excel backup or model
  - slides, if asked for
- old versions in `04-deliver/archive/`

**Four phases.** Record the current phase in `PROJECT.md` after every step.

| Phase | Steps | Ends with |
|---|---|---|
| **A. Plan the message** | A0 to A3 | Storyline agreed |
| **B. Draft** | B1 to B4 | Executive summary and findings drafted |
| **C. Package** | C1 to C3 | Final files built and read |
| **D. Send and sign off** | D1 to D4 | The requester confirms it answers the question |

**Size guide**

| | S | M | L |
|---|---|---|---|
| Format | Email or chat reply, plus the backup file | Short memo or deck, plus the packet (PDF) | Full packet (PDF), deck if asked, model |
| Storyline | The answer plus 2 or 3 points | Agreed with the user before drafting | Agreed with the user, and tested on one stakeholder |
| Final read | Self, with the checklist | Self, plus a cold reader on the summary | Cold reader, plus the reviewer from stage 03 |
| Pre-wire | No | Optional | Yes: key people see it before the meeting |

---

# Phase A. Plan the message

## A0. Prepare

Read:
- `notes.md` in this folder
- `PROJECT.md`
- the brief, the charter, `build.md`, `check.md` and the assurance note

## A1. Audience and format

From the brief, confirm:
- who reads it, and what they already know
- the decision it supports, and when
- the format agreed in stage 01

Follow `frameworks/format-picker.md`. If the format in the brief no longer fits, ask the user before changing it.

## A2. Storyline

Follow `frameworks/storyline.md`:
1. Write the answer to the key question in one or two sentences.
2. Add 3 to 5 supporting points, each backed by a finding in `build.md`.
3. Write the ask: the decision or action needed, from whom, by when.

## A3. Agree the storyline

Show the answer, the points and the ask in 5 to 7 lines. Ask: "Is this the story?"

Do not draft until the user agrees. Changing a storyline is cheap. Changing a finished deck is not.

---

# Phase B. Draft

## B1. Executive summary

Follow `frameworks/executive-summary.md`. Answer first, then the points, the uncertainty and the ask. Half a page at most.

## B2. Findings

For each supporting point:
- a heading or slide title that states the message (`style/slides.md`)
- the table or chart that proves it (`style/charts.md`, `style/documents.md`)
- a short paragraph per `style/writing.md`

For variance work, use the four-part commentary in `style/writing.md`: what happened, why, so what, now what.

## B3. Uncertainty and limits

Follow `frameworks/communicating-uncertainty.md`:
- ranges as numbers
- the key assumptions
- what was not checked, taken from the assurance note

## B4. Next steps

List the decisions needed and the actions, each with an owner and a date.

**Rule for the whole of phase B:** use only numbers checked in stage 03. If a new number is needed, check it first (tie-out and sense check at least) and add it to `check.md`.

---

# Phase C. Package

## C1. Build the files

Follow `frameworks/packet-assembly.md`. Format every file per `style/`. Arial everywhere. Excel data in Arial 10.

If the agent cannot create .docx, .xlsx, .pptx or PDF files, write the content in Markdown with the same structure, and tell the user how to build the file (`style/documents.md`, last section).

## C2. Final read

Follow `frameworks/final-read.md`:
- the same numbers everywhere
- the titles-only test
- plain words, and no AI filler
- hidden content removed
- a cold reader for M and L

## C3. Show the user

Show the files and the result of the final read. Ask: "Ready to send?"

---

# Phase D. Send and sign off

## D1. The message

Draft the cover email or message (`frameworks/format-picker.md`, the email template). **The user sends it.** The AI never sends anything on the user's behalf.

## D2. Pre-wire (L; optional M)

Follow `frameworks/pre-wire-and-sign-off.md`. Key people see the main message before the meeting, so there are no surprises.

## D3. Record the reply

In `deliver.md`, record:
- the date sent, and to whom
- the requester's reply: does it answer the question?
- questions raised, and follow-ups promised
- the decision made, if known

If the reply shows the answer missed the question, note why. This is a key input for stage 05.

## D4. Exit checklist, gate and hand-off

**All sizes**
- [ ] The answer comes first and answers the key question in the brief.
- [ ] Every number was checked in stage 03.
- [ ] Uncertainty is given as numbers, and the limits are stated.
- [ ] The ask is clear: who, what, by when.
- [ ] Files follow `style/` and are named per `style/packet.md`.
- [ ] The user sent it, and the reply is recorded.

**M and L add**
- [ ] The storyline was agreed before drafting.
- [ ] The packet (PDF) is built in the order set by `style/packet.md`.
- [ ] A cold reader understood the summary.

**L adds**
- [ ] Key people were pre-wired.

Then:
1. Show a 3-line summary: what was sent, to whom, and the reply.
2. Ask: "Approve stage 04?"
3. On approval, update `PROJECT.md` and go to 05 Learn.

---

## Do not, in this stage

- Do not add a number that was not checked.
- Do not bury the answer under the method.
- Do not use vague words ("likely", "significant") where a number fits.
- Do not send anything for the user.
- Do not show more than the reader needs. Detail goes to the appendix.

## AI vs. human in this stage

| AI does well | Human owns |
|---|---|
| Drafting the summary, titles and commentary from the findings | The message and what to stress |
| Building files to the style rules | Judging the audience and the politics |
| Checking that numbers match across files | Sending, and talking to people |
| Cutting filler and long sentences | Sign-off |
