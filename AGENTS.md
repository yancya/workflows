# AGENTS.md

## What this repository is

A central collection of GitHub Actions **reusable workflows** (`workflow_call`), shared across multiple GitHub owners (`yancya`, `yancya-club`, `yancya-house`, `nantyara`).

Reusable workflows in a private repo can only be called from repos under the *same* owner. To let multiple owners call the same workflow, the workflows live in this **public** repo.

## Critical constraint

**This repository must never contain secrets.** It is public by design, so no credentials, tokens, or sensitive config may be committed here. Workflows should only use ambient `github.token` or caller-supplied inputs/secrets, never repository secrets defined in this repo.

## Architecture

- Each file in `.github/workflows/` is a reusable workflow triggered by `on: workflow_call`, with typed `inputs:`.
- Consuming repos add a thin caller workflow in their own `.github/workflows/` referencing `uses: yancya/workflows/.github/workflows/<name>.yml@main` plus the required `permissions:`. Example (from `README.md`):

  ```yaml
  name: Auto-assign new issues
  on:
    issues:
      types: [opened]
  jobs:
    assign:
      uses: yancya/workflows/.github/workflows/auto-assign.yml@main
      permissions:
        issues: write
  ```

- Editing a workflow here and pushing to `main` changes behavior immediately for every caller repo referencing `@main` (no version pinning convention is used). There is no local test, lint, or CI setup; changes are verified by triggering from a caller repo.

## Workflows

See `README.md` for the up-to-date list (`auto-assign.yml`, `add-to-board.yml`, `mark-board-done.yml`).

- `auto-assign.yml` — assigns a configurable user (default `yancya`) to newly opened issues via `gh issue edit --add-assignee`.
- `add-to-board.yml` / `mark-board-done.yml` — manage items on a GitHub ProjectV2 board:
  - Require a caller-supplied `workflow_call` secret `PROJECT_TOKEN` (PAT with `project` scope, because `github.token` cannot write to user-account Projects). Nothing secret is stored in this repository.
  - ProjectV2 node IDs (`PROJECT_ID`, `STATUS_FIELD_ID`, single-select option IDs) are identifiers, not credentials. Keep both files in sync when the board's Status options change.
  - Both files call the GraphQL API directly via `gh api graphql` (do not revert to `gh project` subcommands).
