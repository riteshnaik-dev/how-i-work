---
name: start-project
description: Start a new FP&A or business research project with the How I Work 5-stage framework. Use when the user says "start project", "new request", "new project", or pastes a work request they want to begin.
---

# Start project

This skill is a thin wrapper. The full rules live in `AGENTS.md` at the repo root. If anything here conflicts with `AGENTS.md`, `AGENTS.md` wins.

1. Read `AGENTS.md`.
2. Run its "First-time setup" check:
   - `config.local.md` exists
   - `<projects_root>/_workspace/` exists
3. Follow the "Start project" section:
   1. Get the request word for word and who asked.
   2. Agree a short project name.
   3. Create `<projects_root>/YYYY-MM-DD-short-name/` with `PROJECT.md` from `templates/project.md`.
4. Run stage 01 by following `stages/01-understand/STAGE.md` step by step.
5. Interview one question at a time and offer a best guess each time.
6. End at the stage gate. Ask the user to approve stage 01 before anything else.
