---
name: continue-project
description: Resume an existing How I Work project at its current stage and phase, show status, or move to the next stage after approval. Use when the user says "continue project", "continue [name]", "research is done", "status", "next stage", or "redo [stage]".
---

# Continue project

This skill is a thin wrapper. The full rules live in `AGENTS.md` at the repo root. If anything here conflicts with `AGENTS.md`, `AGENTS.md` wins.

1. Read `AGENTS.md` and `config.local.md`.
2. **Find the project.**
   - If the user gave a path or name, open its `PROJECT.md`.
   - Otherwise, list the most recent project folders in `last_project_location` and ask which one.
3. **Load context.** Read `PROJECT.md` for the current stage and phase. Read every earlier output in the project, including `01-understand/research/`.
4. **Act:**
   - **"Research is done":** resume stage 01, phase C, step C1 (review the research).
   - **"Status":** show the stage table and what is next.
   - **"Continue":** resume the current stage and phase from its `STAGE.md`.
   - **"Next stage":** only if the current stage is Approved.
   - **"Redo":** save the old output as `[file]-v1.md`, then re-run that stage.
5. If the stage's `STAGE.md` says **Status: draft**, tell the user it is not fully built and offer basic mode.
