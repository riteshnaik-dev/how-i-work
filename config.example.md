# Local config

The agent creates `config.local.md` from this file on first use. `config.local.md` is git-ignored, so personal paths and preferences stay on your machine.

## Paths

- last_project_location: /absolute/path/where/the/last/project/was/saved
- workspace_root: /absolute/path/to/the/folder/holding/_workspace

Keep both outside this repo. Projects and the workspace hold company data and must not be committed here.

## Defaults

- default_size: M

## Preferences

Anything the agent should know about how you like to work. Examples:

- Use simple words and short answers.
- One question at a time.
- When giving options, give a clear pick and a short why.
- Formatting rules (for example: no em dashes).
