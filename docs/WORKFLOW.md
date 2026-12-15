# Collaboration Workflow

## Before starting a task

Every account must:
1. Confirm the active GitHub account/connection can access this repository.
2. Read the root README, this workflow, the decision log, and task queue.
3. Check for an existing issue, branch, or pull request covering the same work.
4. Confirm task owner, expected output, scope, and acceptance checks.

## Task lifecycle

`Planned → Assigned → In progress → Review → Verified → Owner approved → Done`

Use `Blocked` when progress depends on missing access, information, or a decision. Do not skip review or verification.

## Role handoffs

### A1 — Coordinator
- Maintains the task queue and priorities.
- Assigns exactly one accountable owner per task.
- Checks dependencies and duplicate work.
- Summarizes decisions for the human project owner.
- Does not mark code complete without evidence.

### A2 — Research
- States the question and constraints.
- Uses credible sources and records links and dates where relevant.
- Separates verified facts from assumptions.
- Hands recommendations to A1; does not silently expand implementation scope.

### A3 — Engineering
- Confirms the target repository and branch.
- Reads the current implementation before changing it.
- Implements only the approved task scope.
- Reports files changed, rationale, test commands, results, and known limitations.
- Opens a pull request rather than claiming a change is integrated.

### A4 — QA / Verification
- Reviews the pull request diff against acceptance checks.
- Tests changed behavior and relevant regressions where possible.
- Records reproducible steps and exact pass/fail results.
- Requests fixes when evidence is insufficient.
- Does not approve its own implementation as independent QA.

## Git and change safety

- Prefer a dedicated branch such as `task/<short-name>`.
- Never force-push or overwrite another contributor's branch without explicit owner approval.
- Fetch/read the latest target file before updating it.
- Keep one logical change per pull request.
- Include screenshots or logs only when safe and useful; redact personal data and secrets.
- Do not merge or release without explicit project-owner approval.

## Cross-account coordination limits

GitHub provides shared durable records, not a live inter-session chat bus. Each GPT account must independently connect GitHub and confirm access. Accounts should leave handoffs in issues, task files, or pull requests. No account should assume another account has seen a message until there is a recorded response.

## Completion checklist

- [ ] Acceptance checks met
- [ ] Changed files listed
- [ ] Tests run and results recorded
- [ ] QA review completed by A4
- [ ] Known limitations documented
- [ ] Human owner approved integration
- [ ] Task queue and decision log updated
