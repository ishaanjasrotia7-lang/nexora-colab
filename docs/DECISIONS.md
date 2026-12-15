# Decision Log

Record durable decisions here. New entries should include date, decision, reason, and approver.

## D-001 — Separate collaboration and application repositories
- **Date:** 2026-12-15
- **Decision:** `nexora-colab` is the shared coordination repository; `nexora-ai` remains the main application repository.
- **Reason:** Keep planning and coordination separate from working application code.
- **Approver:** Project owner.

## D-002 — Four GPT roles
- **Date:** 2026-12-15
- **Decision:** The team has four GPT roles only: A1 Coordinator, A2 Research, A3 Engineering, and A4 QA / Verification. The human project owner supervises and gives final approval; the owner is not a fifth GPT role.
- **Reason:** Match the owner's four-account setup.
- **Approver:** Project owner.

## D-003 — Human-supervised integration
- **Date:** 2026-12-15
- **Decision:** GPT accounts may research, propose, implement scoped changes, and review evidence. The project owner retains final approval for integration and release.
- **Reason:** Maintain oversight and prevent unreviewed changes.
- **Approver:** Project owner.

## D-004 — GitHub is the asynchronous shared handoff
- **Date:** 2026-12-15
- **Decision:** Use task records, issues, pull requests, and this decision log for cross-account coordination. Do not assume separate GPT sessions can directly message or trigger one another.
- **Reason:** Use a durable workflow that works across separate sessions.
- **Approver:** Project owner.

## D-005 — NEXORA delivery priority
- **Date:** 2026-12-15
- **Decision:** Finish and practically test the current NEXORA app before considering public distribution or wider integrations.
- **Reason:** Preserve the existing project priority.
- **Approver:** Project owner.
