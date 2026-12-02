---
name: continue-project
description: Resume an existing How I Work project at its current stage, show status, or move to the next stage after approval. Use when the user says "continue project", "continue [name]", "status", "next stage", or "redo [stage]".
---

# Continue project

This skill is a thin wrapper. The full rules live in `AGENTS.md` at the repo root. If anything here conflicts with `AGENTS.md`, `AGENTS.md` wins.

1. Read `AGENTS.md` and `config.local.md`.
2. Find the project:
   - If the user named it, open `<projects_root>/<name>/PROJECT.md`.
   - If not, list the 5 most recent projects and ask which one.
3. Read `PROJECT.md` to find the current stage. Read every earlier stage output in the project.
4. Act on what the user asked:
   - **Status:** show the stage table and what is next.
   - **Continue:** resume the current stage from its `STAGE.md`.
   - **Next stage:** only if the current stage is Approved. Start the next stage's `STAGE.md`.
   - **Redo:** save the old output as `[file]-v1.md`, then re-run that stage.
5. If the stage's `STAGE.md` says **Status: draft**, tell the user it is not fully built and offer basic mode.
