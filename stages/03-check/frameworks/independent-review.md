# Independent review

**What:** another person checks the high-risk parts. It is the strongest single check.

**When:** required for L. Optional for M (a quick look at the headline numbers).

**Fills:** `check.md` section 7.

## Pick the reviewer

- Someone who did not build it.
- Knows the subject well enough to challenge it.
- Named in stage 01 (stakeholder map) so their time is booked.

## Brief the reviewer (copy and fill)

```
Question: [key question]
Decision it supports: [decision]
Files: [workbook, build.md, findings]
Please focus on: [the 3 to 5 high-risk items from the check plan]
Time: [about X hours], by [date]
Log each issue: what, where, how serious (Critical / Major / Minor).
```

## After the review

1. Put their issues into `check.md` section 6.
2. Fix them (stage 02 files), then recheck everything the fixes touched.
3. Show the reviewer the fixes for the critical and major issues.
4. Record the sign-off: role, scope and date.

## Rules

- **Make it easy to review:** a clear ReadMe sheet and a short brief.
- **The builder is not the reviewer of record,** and neither is AI.

## Source

- Panko (1999): one inspector finds about 63% of errors; a group of three finds about 83%.
- AQuA Book (2025): independent review for business-critical models.
