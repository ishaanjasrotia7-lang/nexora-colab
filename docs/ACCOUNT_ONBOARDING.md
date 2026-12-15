# Four-Account Onboarding

Use this once in each of the four GPT sessions. Each session must independently verify its own GitHub connection; one session's successful connection does not prove the others are connected.

## Repository links

- Collaboration hub: https://github.com/ishaanjasrotia7-lang/nexora-colab
- Main app: https://github.com/ishaanjasrotia7-lang/nexora-ai

## Account setup

Assign exactly one role to each GPT session:
- A1 — Coordinator
- A2 — Research
- A3 — Engineering
- A4 — QA / Verification

The human project owner supervises and retains final approval.

## Copy/paste onboarding prompt

> You are joining the four-account NEXORA collaboration team. Your assigned role is **[A1/A2/A3/A4]**.
>
> First, connect to GitHub in this ChatGPT session and open both repositories:
> - https://github.com/ishaanjasrotia7-lang/nexora-colab
> - https://github.com/ishaanjasrotia7-lang/nexora-ai
>
> Read the collaboration hub README, docs/WORKFLOW.md, docs/DECISIONS.md, tasks/QUEUE.md, and docs/ACCOUNT_ONBOARDING.md. Then inspect the main app README.
>
> Do not modify files yet. Report:
> 1. Whether you can read the collaboration hub.
> 2. Whether you can read the main app repository.
> 3. Whether your session can create a branch or propose a change, if your role requires it.
> 4. Your assigned role and the rules you will follow.
>
> Do not claim access you have not tested. Do not assume other GPT sessions can see your messages. Use GitHub issues, task records, and pull requests for durable handoffs. Wait for the project owner's task assignment before making changes.

## Connection checklist

| GPT role | Hub read | App read | Required write ability | Confirmed by |
|---|---|---|---|---|
| A1 Coordinator | Pending | Pending | Hub task/decision updates as assigned | Pending |
| A2 Research | Pending | Pending | Hub research notes as assigned | Pending |
| A3 Engineering | Pending | Pending | App branch / pull request | Pending |
| A4 QA / Verification | Pending | Pending | Hub QA report / review comments | Pending |

A1 updates this table only after receiving a direct confirmation from each session. Never mark a session connected based only on the owner's statement or another session's access.

## Important limitation

The GitHub connector is scoped to the ChatGPT session in which it is connected. This hub enables shared asynchronous coordination; it does not create automatic session-to-session messaging, background execution, or automatic task dispatch.
