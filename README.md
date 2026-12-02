# How I Work

An AI-run framework for FP&A analysts, senior FP&A analysts and business researchers. It takes any request from "can you look at this?" to a finished, checked deliverable, through the same 5 stages every time.

The repo is the **framework**: instructions, frameworks, templates and lessons. Each request becomes a **project** in its own folder outside the repo, holding only the outputs.

> **AI agents:** if you were given this repo, read `AGENTS.md` and start a new project with the user.

## How it works

```
You:    paste the repo link (or open it in your agent)
Agent:  "Where should I save this project?"  -> builds the project folders
Agent:  "What is the request?"  -> a few basic questions (decision, who, when, size)
Agent:  gives you research prompts on best practices for this request
        "Save the results in 01-understand/research/ and get back to me."
You:    run the research, save it, come back: "research is done"
Agent:  reviews the research with you, finishes the brief, asks you to approve
Agent:  moves to stage 02 ... and so on to 05
```

| # | Stage | Output in the project |
|---|---|---|
| 01 | Understand: the request, your research, the brief | `brief.md`, `project-charter.docx`, `research/` |
| 02 | Build: data, analysis, models | `02-build/build.md` + working files |
| 03 | Check: tie-outs, tests, review | `03-check/check.md`, `assurance-note.md` |
| 04 | Deliver: answer first, for the audience | `deliver.md` + the PDF packet |
| 05 | Learn: lessons back into the framework | `05-learn/learn.md` |

Every project is sized **S** (quick), **M** (standard) or **L** (high stakes). The size controls how much of each stage runs.

**Size S uses the fast path** (`stages/fast-path.md`): all 5 stages in one file, `quick.md`, with 3 stops for your yes: "Is this the request?", "Ready to send?" and "Close the project?". If the work turns out bigger, it switches to the full stages.

**Coaching, not just answers.** The agent gives you research prompts instead of lecturing, and labels its own suggestions "AI view, verify" until a source backs them. You learn the topic, and you can defend the work.

## One style for everything

The `style/` folder sets how every output looks, so the final packet reads as one piece of work:
- writing, Word documents, Excel, charts and slides
- the packet order: cover, executive summary, Project Charter, findings, what was checked, appendix
- Arial everywhere, and Excel data in Arial 10
- rules based on ICAEW, FAST, IBCS and UK Analysis Function guidance

Your company brand (logo, colours) goes in your local `_workspace/brand.md`.

## Use it yourself

Anyone can use this framework. The repo is read-only for everyone except the owner.

- **Agents that can create files** (Claude Code, Claude Cowork, Codex, Cursor): clone the repo or give the agent its link. The agent builds the project folders for you. Your config, company context and projects stay on your machine.
- **Chat apps** (Claude.ai, ChatGPT, Gemini): paste the link to `AGENTS.md`, or upload it. The interview and prompts work, but you create the folders and save the files yourself.
- **To adapt it:** fork it and make the fork your own. Pull requests are not accepted here.

## Setup (for agents with file access)

1. Clone the repo to a normal local folder. Do not put it in Google Drive, OneDrive or Dropbox, because sync tools can corrupt git.
2. Open it with your agent. With Claude Code, run `claude` inside the folder.
3. Say "start project". The agent asks where to save the project and creates `config.local.md`, which is git-ignored.

## Project folder (outside the repo)

```
<location>/
  _workspace/                     company context, glossary, time log, repeat requests, learning log
  2026-12-03-short-name/
    PROJECT.md                    type, size, current stage and phase, decisions
    01-understand/
      research/                   prompts, plus the findings you saved
      brief.md
    02-build/                     research/, data/raw/, scripts/, workbook, build.md
    03-check/                     check.md, assurance-note.md
    04-deliver/                   deliver.md + final files
    05-learn/                     learn.md
```

## Using other agents

All the real content lives in plain Markdown under `stages/`, and `AGENTS.md` is the entry point.
- **Claude Code:** reads `CLAUDE.md`, which loads `AGENTS.md`. Skills are in `.claude/skills/`.
- **Codex, Cursor, Gemini CLI and others:** most read `AGENTS.md` directly. If one does not, point it at `AGENTS.md` in your first message.

## Privacy

- No company names, people, figures or documents go into this repo.
- Company context lives in your local `_workspace/`.
- Research prompts describe the company generically.
- Lessons from stage 05 are made generic, and you approve them, before they are written back to `stages/*/notes.md`.

## Status

| Stage | Status |
|---|---|
| 01 Understand | v2: request, research, brief |
| 02 Build | v1: build plan, method research, data gate, analysis |
| 03 Check | v1: check plan, verify, validate, review, assurance note |
| 04 Deliver | v1: storyline, draft, packet, send and sign-off |
| 05 Learn | v1: review, capture, improve the framework, close |
