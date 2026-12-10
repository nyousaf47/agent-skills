---
name: new-python-project
description: Set up a new Python project with uv, a src layout, ruff, pytest, VS Code settings, agent rules (AGENTS.md, CLAUDE.md) and a spec-driven workflow. Use when the user asks to start, create or scaffold a new Python project, app or service.
license: MIT
compatibility: Needs uv and git. Written for Claude Code and OpenAI Codex.
metadata:
  author: Nadeem Dev.
  version: "1.0"
---

# New Python project

Sets up a new Python project the same way every time. Python is pinned to a
tested version; libraries are the newest at setup. Never pin a library
version from this file: `uv add` fetches the latest.

## 1. Ask first

1. Project name, lowercase with hyphens (for example `order-tracker`)
2. One-line description of what it does and for whom
3. Folder to create it in
4. Does it call an LLM? (keeps or removes the LLM section of `.env.example`)

Do not add an email to `pyproject.toml` unless the user asks: the repo may be
public.

## 2. Create the project

1. Use Python 3.14 (tested). Use a newer version only if the user asks;
   check it is a stable release with `uv python list` (no `a`, `b` or `rc`
   in the version).
2. In the chosen folder: `uv init --package --python <version> <project-name>`.
   This creates the `src/` layout, `pyproject.toml`, `.python-version`, a git
   repo and the newest `uv_build` backend.
3. From the new project folder: `uv add --dev ruff pytest`.
4. Add to `pyproject.toml`, with `py3XX` matching the chosen Python:

   ```toml
   [tool.ruff]
   line-length = 88
   target-version = "py3XX"

   [tool.ruff.lint]
   select = ["E", "F", "I", "UP", "B"]

   [tool.pytest.ini_options]
   testpaths = ["tests"]
   ```

5. Copy everything in `assets/` into the project:
   - `gitignore` becomes `.gitignore` (replace the one `uv init` made)
   - `env.example` becomes `.env.example`
   - `AGENTS.md`, `CLAUDE.md`, `README.md`, `Makefile`, `.vscode/` and
     `tests/test_package.py` keep their names
6. Replace the placeholders in the copied files:
   - `{{PROJECT_NAME}}`: the project name
   - `{{PACKAGE_NAME}}`: the folder name inside `src/` (hyphens become
     underscores)
   - `{{DESCRIPTION}}`: the one-line description
   - `{{PYTHON_VERSION}}`: the chosen Python, for example `3.14`
7. If the project calls no LLM, delete the LLM section from `.env.example`.
8. Tell the user to copy `.env.example` to `.env` and fill in their own keys.
   Never write, print or ask for a key.

## 3. Check

Run from the project folder. All must pass before the hand-back:

- `make check`: lint, format check and the first test must pass
- `make dev`: prints the hello message from `uv init`
- `git status --short`: `.env`, `.venv/` and caches must not appear

## 4. Hand back

- List what was created.
- Give the first commit command; do not run it:

  ```bash
  git add .
  git commit -m "Set up <project-name> project" -m "uv package layout, ruff and pytest, Makefile, VS Code settings, agent rules."
  ```

- Suggest a `develop` branch, and one branch per feature named after its
  spec folder (`feature/001-name`).
- Start the first feature with the `new-spec` skill. It creates
  `docs/specs/001-name/`. The first feature also writes
  `docs/PROJECT_STRUCTURE.md`.
- When the app gets a real entry point (an API, a CLI), update the `dev`
  line in the `Makefile`.

## Rules

- Add a library only when a feature needs it, with `uv add`.
- Never commit, push or add a remote. The user does that.
