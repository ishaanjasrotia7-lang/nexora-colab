# Task Queue

This is the shared starting queue. A1 maintains it. Keep one accountable owner per task.

| ID | Task | Owner | Status | Expected result |
|---|---|---|---|---|
| HUB-001 | Verify each of the four GPT sessions can access this hub and the main app repository | A1, with owner | In progress | Each session independently confirms GitHub read access; engineering session confirms write access where required |
| HUB-002 | Review current NEXORA app and identify the next smallest high-value task | A2 research, A3 engineering | Planned | Evidence-based task proposal with affected files and acceptance checks |
| HUB-003 | Implement the approved app task on a scoped branch | A3 | Blocked by HUB-002 and owner approval | Focused PR with tests and changed-file summary |
| HUB-004 | Independently verify the implementation | A4 | Planned | QA result with pass/fail evidence |
| HUB-005 | Owner decision on merge and practical device test | Project owner | Planned | Explicit merge/release decision and practical test notes |

## Status definitions

- **Planned:** not started.
- **In progress:** owner is actively working.
- **Review:** awaiting review.
- **Verified:** acceptance checks passed; owner approval may still be pending.
- **Done:** owner-approved completion.
- **Blocked:** cannot proceed; blocker and next action must be recorded.

Do not mark HUB-001 complete until all four GPT sessions have independently confirmed access. The current ChatGPT connection has verified access to both repositories; that does not prove the other three sessions are connected.
