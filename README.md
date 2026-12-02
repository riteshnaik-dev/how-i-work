# How I Work

An AI-run framework for FP&A analysts, senior FP&A analysts and business researchers. It takes any request from "can you look at this?" to a finished, checked deliverable, through the same 5 stages every time.

The repo is the **framework**: instructions, frameworks, templates and lessons. Each request becomes a **project** in a separate folder outside the repo, holding only the outputs.

## How it works

```
You:    "start project"  + paste the request
Agent:  creates the project folder, runs stage 01
        gives you research prompts so you learn the topic from real sources
        asks you questions one at a time, applies the right frameworks
        writes 01-understand.md, asks you to approve
You:    "approve"
Agent:  moves to stage 02 and reads the 01 output first ... and so on to 05
```

| # | Stage | Output |
|---|---|---|
| 01 | Understand: the real question, decision, scope, size | `01-understand.md` |
| 02 | Build: data, analysis, models | `02-build.md` + working files |
| 03 | Check: tie-outs, tests, review | `03-check.md` |
| 04 | Deliver: answer first, for the audience | `04-deliver.md` + final files |
| 05 | Learn: lessons back into the framework | `05-learn.md` |

Every project is sized **S** (quick), **M** (standard) or **L** (high stakes). The size controls how much of each stage runs.

## Use it yourself

Anyone can use this framework. The repo is read-only for everyone except the owner. To use it:

- **With an AI coding agent:** clone it (steps below) and say "start project". Your config, company context and projects stay on your machine.
- **In a chat app:** point the AI at this repo's `AGENTS.md` or upload it, then say "start project".
- **To adapt it:** fork it and make the fork your own. Pull requests are not accepted here.

## Setup

1. Clone the repo to a normal local folder. Do not put it in Google Drive, OneDrive or Dropbox, because sync tools can corrupt git.
2. Open it with your AI agent. With Claude Code, run `claude` inside the folder.
3. Say "start project". On first run, the agent asks where your projects folder is and creates `config.local.md`.

## Project folder (outside the repo)

```
<projects_root>/
  _workspace/                company context, glossary, time log, repeat requests
  2026-12-03-short-name/
    PROJECT.md               size, status, stage table, decisions
    research/                research prompts you ran, and the findings you brought back
    01-understand.md
    02-build.md   + files
    03-check.md
    04-deliver.md + files
    05-learn.md
```

## Using other agents

All the real content lives in plain Markdown under `stages/`, and `AGENTS.md` is the entry point.
- **Claude Code:** reads `CLAUDE.md`, which loads `AGENTS.md`. Skills are in `.claude/skills/`.
- **Codex, Cursor, Gemini CLI and others:** most read `AGENTS.md` directly. If one does not, point it at `AGENTS.md` in your first message.
- **Chat apps (Claude.ai, ChatGPT, Gemini):** upload `AGENTS.md` and the stage folder you need, then say "start project".

## Privacy

- No company names, people, figures or documents go into this repo.
- Company context lives in `<projects_root>/_workspace/`.
- Lessons from stage 05 are made generic before they are written back to `stages/*/notes.md`.

## Status

| Stage | Status |
|---|---|
| 01 Understand | v1, ready to test |
| 02 Build | draft |
| 03 Check | draft |
| 04 Deliver | draft |
| 05 Learn | draft |
