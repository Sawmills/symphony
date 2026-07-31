READ ${CODE_ROOT:-$HOME/Code}/agent-scripts/AGENTS.md BEFORE ANYTHING (skip if missing). If missing, also try: $HOME/repos/agent-scripts/AGENTS.md

# AGENTS.md

## Project

- Symphony turns project work into isolated, autonomous implementation runs.
- Treat this repository as an engineering preview for trusted environments.
- The project uses the Apache License 2.0.
- `SPEC.md` defines the implementation specification.

## Map

- `README.md` describes the project and points to the reference implementation.
- `SPEC.md` contains the Symphony specification.
- `elixir/` contains the experimental Elixir reference implementation.
- `elixir/README.md` contains setup and run instructions.
- `elixir/WORKFLOW.md` is the existing workflow runbook.
- `elixir/lib/` contains application code.
- `elixir/config/` contains configuration.
- `elixir/priv/static/` contains dashboard assets.
- `elixir/test/` contains tests, fixtures, and test support.
- `elixir/docs/` contains logging and token accounting documentation.
- Read `elixir/AGENTS.md` before work in `elixir/`.

## Commands

- Run commands for the reference implementation from `elixir/`.
- Run the CI verification command with `make all`.

## Rules

- Keep behavior aligned with `SPEC.md`.
- Follow `elixir/WORKFLOW.md` for task workflows.
- Preserve the trusted-environment warning for the engineering preview.
- Keep changes to the Elixir implementation under `elixir/`.
- Update documentation when logging or token accounting behavior changes.
