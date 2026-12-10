# {{PROJECT_NAME}}

{{DESCRIPTION}}

Status: in development.

## How it is built

Spec-driven development with AI agents. Every feature starts as an intent,
then a spec and a plan, each approved before any code is written. They live
in `docs/specs/`. Agent rules are in `AGENTS.md`.

## Stack

Python {{PYTHON_VERSION}}, uv, pytest, ruff.

## Run locally

```bash
make install
cp .env.example .env    # then fill in your own values
make test
make dev
```

Run `make help` to see every command.
