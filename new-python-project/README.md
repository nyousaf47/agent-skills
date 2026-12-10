# new-python-project

Sets up a new Python project with uv, a `src` layout, ruff, pytest, a
`Makefile`, VS Code settings, agent rules (`AGENTS.md`, `CLAUDE.md`) and a
spec-driven workflow. Python is pinned to a tested version; libraries are the
newest at setup.

Workflow step: **1, set up once.** Then use [new-spec](../new-spec/) for each
feature.

## Files

```
new-python-project/
├── SKILL.md        # Required: frontmatter + the steps the agent follows
├── README.md       # This file
└── assets/         # Files copied into the new project
    ├── AGENTS.md, CLAUDE.md, README.md, Makefile
    ├── env.example     # becomes .env.example
    ├── gitignore       # becomes .gitignore
    ├── .vscode/settings.json, extensions.json
    └── tests/test_package.py
```

`gitignore` and `env.example` have no leading dot so they don't affect this
repo; the skill renames them when it copies them.

## Install

Copy this folder, keeping its name, into:

| Tool | Path |
|---|---|
| Claude Code | `.claude/skills/new-python-project/` |
| OpenAI Codex | `.agents/skills/new-python-project/` |

## Use

- Ask: "set up a new Python project". The agent picks the skill from its
  description.
- Or call it by name: `/new-python-project` (Claude Code),
  `$new-python-project` (Codex).

The agent asks for the name, a one-line description, the folder, and whether
the project calls an LLM. It ends with `make check` passing and hands back the
first commit command. It never commits.

## Requirements

uv and git.

## Validate

```bash
skills-ref validate ./new-python-project
```

Format: [Agent Skills specification](https://agentskills.io/specification).
