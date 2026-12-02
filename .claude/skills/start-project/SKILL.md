---
name: start-project
description: Start a new FP&A or business research project with the How I Work 5-stage framework. Use when the user pastes this repo's link, says "start project", "new request" or "new project", or pastes a work request to begin.
---

# Start project

This skill is a thin wrapper. The full rules live in `AGENTS.md` at the repo root. If anything here conflicts with `AGENTS.md`, `AGENTS.md` wins.

1. Read `AGENTS.md`, then follow its **Start project** section:
   1. **Where to save.** Ask where to save the project, offering `last_project_location` from `config.local.md` as the default. Ask for a short project name.
   2. **Scaffold.** Create the project folder with `PROJECT.md` and the stage folders `01-understand/research/`, `02-build/`, `03-check/`, `04-deliver/`, `05-learn/`. Check the workspace.
   3. **Stage 01.** Run `stages/01-understand/STAGE.md`:
      - **Phase A:** "What is the request?", then the basics.
      - **Phase B:** research prompts, then pause with "Get back to me once the research is done."
      - **Phase C:** the brief.
2. Ask one question at a time. Show a guide before asking for any choice.
3. Record the stage and phase in `PROJECT.md` after every step.
