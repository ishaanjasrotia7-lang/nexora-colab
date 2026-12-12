# NEXORA Collaboration

Private workspace for coordinating work on NEXORA AI across the project accounts.

## Purpose

This repository is the collaboration and planning space. The existing `nexora-ai` repository remains the main application codebase unless the project owner explicitly decides otherwise.

## Project priorities

1. Finish the current NEXORA app and test it in practical use.
2. Keep changes small, clear, and verifiable.
3. Record decisions and tasks here so every participating account works from the same context.
4. Do not publish, distribute, or integrate publicly unless the project owner later approves it.

## Account workflow

- **A1 — Coordinator:** owns priorities, assigns work, resolves conflicts, and approves integration decisions.
- **A2 — Research:** gathers evidence, compares options, and reports findings with sources.
- **A3 — Engineering:** proposes and implements scoped code changes in the main app repository.
- **A4 — QA / Verification:** tests changes, reproduces bugs, and reports pass/fail evidence.
- **A5 — Product, documentation & operations:** maintains requirements, decisions, task records, and release notes.

These assignments are a simple starting arrangement and can be adjusted by the project owner.

## Working rules

- One task should have one clear owner and a defined outcome.
- Check existing project decisions before proposing a change.
- Do not overwrite or replace working code without reviewing the current version.
- Keep experimental work separate from stable app code.
- Engineering changes should be reviewed and tested before being treated as complete.
- Report blockers and uncertainty instead of guessing.
- Never commit passwords, API keys, access tokens, private credentials, or personal data.

## Suggested task record

For each task, record:
- **Title**
- **Owner**
- **Goal / expected result**
- **Relevant files or repository**
- **Status:** Planned / In progress / Review / Done / Blocked
- **Test evidence**
- **Decision or follow-up needed**

## Repository boundaries

- `nexora-colab`: shared planning, documentation, task coordination, and collaboration records.
- `nexora-ai`: existing NEXORA application repository. Keep application code there unless A1 explicitly approves a different structure.

## Current status

This is the initial collaboration workspace. Add project-specific task records and decisions as work begins.
