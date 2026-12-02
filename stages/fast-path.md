# Fast path (size S)

**Status:** v1

**What:** a short way through all 5 stages for size S requests: one number or one question, under 2 hours, low risk. The same steps happen, but in one file and with **3 stops** for the user's yes instead of one or more per step.

**When:** stage 01 step A3 confirms size S. Switch here from `01-understand/STAGE.md`.

**Why:** a 2-hour task cannot carry 14 approvals. A framework that is too slow for small work stops being used.

## Project files

S uses one file instead of 5 stage folders:

```
<location>/YYYY-MM-DD-short-name/
  PROJECT.md     set Path: Fast (S)
  quick.md       from templates/quick.md: all 5 stages, one short section each
  data/          raw extract (unchanged) and the workbook
```

When switching to the fast path, remove the empty stage folders `01-understand/` to `05-learn/` made by the scaffold. Remove them only if they are empty. Tell the user in one line.

## The 3 stops

| Stop | After | Ask |
|---|---|---|
| **1** | Understand | "Is this the request?" |
| **2** | Build, check and draft | "Ready to send?" |
| **3** | The reply and a 2-minute review | "Close the project?" |

Questions asked along the way are not stops. Ask them one at a time, as usual.

---

## Part 1. Understand (stage 01, short)

Already done in stage 01 phase A: the request word for word, who asked, the decision, type and size.

Ask only what is still missing, one at a time:
1. **What form should the answer take?** Just the number, the number plus why, or a recommendation.
2. **The definition and period.** Check `_workspace/glossary.md` first. For example: "GAAP revenue, Sep vs. Aug?"
3. **For Variance: the threshold.** "What size of change is worth explaining? For example, ±5% or ±$25K."
4. **Data.** "Do you have [data] at [level]? Yes, no or not sure."
5. **Format.** Usually an email or chat reply.

Research is skipped by default. If the user is new to the topic, offer 1 or 2 research prompts (`stages/01-understand/frameworks/learn-the-topic.md`) and pause.

The read-back is skipped when the ask is clear. Record why.

Fill section 1 of `quick.md`, including a time box (default 2 hours). Add a row to `_workspace/time-log.md` and check `repeat-requests.md`.

**Stop 1:** show section 1 in 5 lines. Ask: "Is this the request?"

## Part 2. Build, check and draft (stages 02, 03 and 04, short)

**Build** (`stages/02-build/STAGE.md`, size S column):
1. Give the plan in 2 or 3 lines: the data, the tool, the view.
2. Ask the user to pull the data and save it unchanged in `data/`.
3. Write the formulas or query. **The user runs them** and shares the results. AI is never the source of a number.

**Check** (`stages/03-check/STAGE.md`, size S column). Do all of these:
- **Tie-out:** the totals match a trusted figure (close report, system total).
- **Sense check:** within the range of recent months, and the direction makes sense.
- **AI items:** each formula tested on one case by hand; any citation opened.
- **Self-review:** check backwards, from each number in the draft to its source cell.

**Draft** (`stages/04-deliver/STAGE.md`, size S column). Write the email per `frameworks/format-picker.md` and `style/writing.md`: the answer first, 2 or 3 points, how sure, and the backup file name.

Fill sections 2 to 4 of `quick.md`.

**Stop 2:** show the result, the checks done and the draft. Ask: "Ready to send?" **The user sends it.**

## Part 3. Reply and learn (stage 05, short)

When the user returns with the reply:
1. Record the reply and any follow-up.
2. Ask 2 questions, one at a time:
   - "Anything that took longer than expected, or surprised you?"
   - "Anything to do differently next time?"
3. Update the logs without asking: actual hours in `time-log.md`, the count in `repeat-requests.md`. On the third repeat, propose a standard report.
4. If there is a generic lesson for the repo, show its exact text in the same message as stop 3.

Fill section 5 of `quick.md`.

**Stop 3:** show the logs updated and any lesson. Ask: "Close the project?" A yes closes it and approves the lesson. If the user wants the lesson changed, change it first.

---

## Switch to the full path (size M)

Stop and propose switching to size M if:
- the data does not tie out, or is missing
- the answer would change a decision bigger than expected
- the requester asks for more than one question's worth
- the work runs more than 25% over the time box

To switch: re-create the stage folders. Move section 1 of `quick.md` into `01-understand/brief.md`, section 2 into `02-build/build.md`, and so on. Then continue with the full stage files at size M.

## Exit checklist

- [ ] The answer form, definition and period were confirmed.
- [ ] The totals tie to a trusted figure.
- [ ] Every number in the email traces to a cell the user ran.
- [ ] The user sent it, and the reply is recorded.
- [ ] Time log and repeat log are updated.
- [ ] No lesson went to the repo without the user's yes.
