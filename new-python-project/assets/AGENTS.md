# AGENTS.md

Rules for any AI agent working in this repo. Read `docs/` before changing code.

## Project

{{DESCRIPTION}}

## Stack

Python {{PYTHON_VERSION}}, uv, pytest, ruff. When a plan adds a library, add it
here too.

## Commands

Use the `Makefile`; run `make help` for the full list.

- Install: `make install`
- Run the app: `make dev`
- Test: `make test`
- Fix code style: `make format`
- Before every commit: `make check` (lint, format check and tests must pass)

## Workflow

Every feature, bug or incident gets a folder `docs/specs/NNN-name/`:

1. `intent.md`: what is wanted, why, constraints, in the product owner's own
   words. Status: draft → approved.
2. `spec.md`: requirements, design, acceptance criteria. Status: draft →
   approved.
3. `plan.md`: files, steps, test plan. Status: draft → approved → built →
   tested.
4. Build only from an approved plan. Each step ends with `make check` passing.

A chore (tooling, docs) needs only `plan.md`. Never write code for work that
has no approved plan. The `new-spec` skill walks through these steps.

## Layout

- `src/{{PACKAGE_NAME}}/`: application code
- `tests/`: tests that need no API key or network
- `docs/specs/`: one folder per feature, bug or incident
- `docs/PROJECT_STRUCTURE.md`: every folder and why

## Conventions

- Settings come from one settings module, never from `os.environ` scattered
  in code.
- Clients for outside services are created on first use, not on import, so
  tests need no key.
- Tests replace outside services with fakes; they never call a real one.
- Type hints on every function. Small functions, plain names.

## Security

- Keys live in `.env`, which is git-ignored. Never print, log or commit a key.
- Only made-up data in this repo: no real customer data.
