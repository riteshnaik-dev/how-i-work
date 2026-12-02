# Lesson writing

**What:** turn what happened into a short, generic lesson that improves the framework, with no company data.

**When:** step C1.

**Fills:** `learn.md` section 5 and `stages/<stage>/notes.md`.

## Format

`- [YYYY-MM-DD] [lesson]. [What to do now.]`

> Example: - [2026-10-12] Mappings added after the fact take longer than expected. In the data check, ask who owns each mapping and when it was last updated.

## Pick the right home

| The lesson is about | Write it to |
|---|---|
| Framing, scope, the data check | `stages/01-understand/notes.md` |
| Data, methods, analysis | `stages/02-build/notes.md` |
| Checking | `stages/03-check/notes.md` |
| Writing, format, sign-off | `stages/04-deliver/notes.md` |
| Debriefs, logs | `stages/05-learn/notes.md` |
| This company only | `_workspace/company-context.md` (never the repo) |

## Scrub before showing the user

Remove:
- company, product, client and system names that point to the company
- people's names and job titles that identify someone
- figures, dates of company events, project names

Then ask: could a stranger tell which company this came from? If yes, rewrite.

## Good lessons

- **Specific:** names the step and the action.
- **Short:** one or two sentences.
- **New:** not already in the notes. If it is, it is a sign the lesson should move into `STAGE.md` (see `framework-review.md`).

| Weak | Strong |
|---|---|
| "Communicate better." | "Agree the storyline before building files. Show it in 5 to 7 lines and wait for a yes." |
| "Data was a problem." | "Tie the extract to a trusted total before analysing." |

## Rules

- **The user approves the exact text** before anything is written to the repo.
- **If the user cannot write to the repo,** save it to `_workspace/framework-lessons.md`.

## Source

- Practice. US Army AAR guidance: lessons must lead to action.
