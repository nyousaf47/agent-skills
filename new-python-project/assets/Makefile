.PHONY: help install dev test lint format check

help:     ## Show these commands
	@grep -E '^[a-z]+:.*##' Makefile | sed 's/:.*## /\t/'

install:  ## Install dependencies
	uv sync

dev:      ## Start the app (change this line to match your entry point)
	uv run {{PROJECT_NAME}}

test:     ## Run the tests (no key or network needed)
	uv run pytest

lint:     ## Check code style
	uv run ruff check
	uv run ruff format --check

format:   ## Fix code style
	uv run ruff check --fix
	uv run ruff format

check: lint test  ## Everything that must pass before a commit
