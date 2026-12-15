# NEXORA Collaboration Hub

Shared coordination workspace for the four participating GPT accounts, with the project owner supervising and approving decisions.

## Repositories

- **`nexora-colab`** — shared coordination, decisions, task queue, reviews, and release records.
- **`nexora-ai`** — the main NEXORA application source code.

Keep these responsibilities separate. Do not move or rewrite application code into this hub.

## Four-account team

| ID | Role | Responsibility |
|---|---|---|
| A1 | Coordinator | Maintains priorities, assigns owners, resolves conflicts, and prepares decisions for the project owner. |
| A2 | Research | Investigates options, verifies claims, and records concise findings with sources. |
| A3 | Engineering | Inspects the current app, implements approved scoped changes, and reports changed files and test results. |
| A4 | QA / Verification | Reproduces issues, reviews changes independently, and records pass/fail evidence. |

There are **four GPT roles only**. The project owner is the human supervisor and final approver, not a fifth GPT role. Roles may be reassigned by the owner.

## Working protocol

1. Read this README, `docs/WORKFLOW.md`, `docs/DECISIONS.md`, and `tasks/QUEUE.md` before starting work.
2. Every task has one accountable owner, a clear outcome, scope, and acceptance checks.
3. Research and proposals are not implementation approval.
4. Engineering must inspect the current files and relevant project history before editing.
5. Work on a feature branch where practical. Keep changes small and focused.
6. Submit changes as a pull request with test evidence. Do not silently overwrite another contributor's work.
7. QA reviews the actual diff and runs relevant checks independently.
8. The project owner approves integration and release decisions.
9. Update the task queue and decision log when status or scope changes.
10. If blocked, record the exact blocker and the next action. Never claim unverified work is complete.

## Communication model

GitHub is the shared asynchronous handoff point:
- Issues or task records communicate assignments and blockers.
- Pull requests communicate proposed code changes and review requests.
- The decision log records durable project decisions.
- The task queue shows current status.

A shared repository does **not** automatically make separate ChatGPT sessions message one another or execute continuously. Each account must have its own GitHub connection and repository permission in its own session, then read and update these shared records. No autonomous cross-account messaging is assumed.

## Project priorities

1. Complete the existing NEXORA app and test it in practical use.
2. Prefer small, verifiable improvements over broad rewrites.
3. Keep experimental work separate from stable app code.
4. Do not publish, distribute, or integrate publicly unless the owner explicitly approves it.

## Security

Never commit passwords, API keys, access tokens, private credentials, or personal data. Use approved secret-management mechanisms for any future integrations.

## Getting started

A1 checks the queue and assigns a task. A2 researches when needed. A3 implements only approved scope. A4 verifies the result. The owner reviews the evidence and decides whether to merge or release.

See [Workflow](docs/WORKFLOW.md), [Decision Log](docs/DECISIONS.md), [Task Queue](tasks/QUEUE.md), [Task Template](templates/TASK_TEMPLATE.md), and [Four-Account Onboarding](docs/ACCOUNT_ONBOARDING.md).
