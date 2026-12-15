---
name: parallel-tickets
description: Run the implement-ticket workflow for multiple named GitHub tickets in parallel, each in its own worktree and agent session. Use when the user asks to implement or work on several tickets concurrently in separate worktrees.
---

# Parallel Tickets

Start one independent implementation workflow per ticket without changing the current checkout. Each workflow must follow `implement-ticket`, including all of its review gates.

## 1. Resolve the tickets

- Accept issue numbers or titles. Use the repository in `.backlog/config.json`, or infer it from the origin remote.
- Resolve each title to a GitHub issue using read-only `gh` queries. Confirm the full title and issue number; do not guess if the title is ambiguous or missing. Ask the user to identify the intended issue before launching it.
- Deduplicate issues by number. Do not silently expand an Epic into Stories: the implementation workflow must ask which Story to implement.
- Identify the current repository root and committed `HEAD` SHA. Each new worktree must start from that same commit; uncommitted or untracked changes in the current checkout are not included. If those changes are needed for the tickets, stop and ask how to proceed.

## 2. Launch isolated workflows

- Discover the session creation tool if necessary. For each resolved issue, call `create_session` with the current repository root as `workspace`, `worktree: true`, a distinct title containing the issue number, and an initial prompt like:

  > Work on issue #12 in this repository. Before making changes, verify that this session has its own Git worktree and branch, separate from the initiating checkout and all other ticket sessions, and that its HEAD is `<recorded SHA>`. If isolation or the base commit is wrong, stop and report it. Invoke the `implement-ticket` skill and follow it completely for this issue. Present each plan, implementation review, and PR draft in full in this session and stop at each gate. The coordinating session will collect reviews and relay the user's explicit approval for this specific ticket and gate; never treat the batch request as approval. Report any questions or blockers and wait.

  Replace the issue number and SHA with the actual values, and include the initiating checkout path so the child can verify isolation. Each child should report its worktree path and branch with its plan. Do not set `relationship: independent`: these sessions are part of the current task.
- Start the sessions without waiting for one ticket to finish before launching the next. Use parallel tool calls where supported. Do not implement tickets in the parent checkout or send multiple tickets to one session.
- If session creation or worktree isolation is unavailable or fails, report the affected issues and errors; do not claim they started or substitute shared-checkout agents. Do not remove or reuse existing worktrees or branches automatically.

## 3. Collect and approve each review round

- Keep a mapping of issue number, session link, current gate and review content. Report session links and failed or unresolved issues to the user. Discover `list_sessions`, `get_session_context` and `send_message` if needed.
- Collect all launched sessions at the same gate before presenting that round: first plans, then implementation reviews, then PR drafts. Read each complete response, including all pages of a truncated response. Present every ticket's full review content together, clearly labelled by issue and gate. For PRs, include each branch, title, full description and a plain-English summary of the GitHub writes.
- Ask for one explicit **approve** reply for the listed tickets at that gate, or ticket-specific changes. For example, “Reply **approve** to approve the plans for #12 and #13, or tell me what to change.” Stop and wait. Approval applies only to the listed tickets and the displayed gate, never to later gates.
- After approval, use `send_message` to relay it separately to each approved session, stating that the user approved this ticket and gate in the coordinating chat and quoting their reply. Do not send approval to a session that was not included, has moved on, or whose review changed since it was presented. If the user approves only a subset, relay only that subset; clarify ambiguous replies. Recollect and re-present changed reviews before seeking fresh approval.
- Once the approved sessions advance, repeat the collection and approval process for the next gate. Do not combine plan, implementation and PR approvals into one advance approval. Preserve every additional approval required by `implement-ticket`, `create-pull-request` and the GitHub write rules.
- If a session is blocked, fails, needs clarification, or is taking longer, report its status and questions rather than waiting indefinitely. Ask the user whether to resolve it or proceed with a clearly identified ready subset; never silently exclude it. If asynchronous session notifications are unavailable, return the status and ask the user to request a progress check; do not busy-poll or claim the batch is ready.
- If session context or approval delivery is unavailable, report the limitation and keep affected sessions paused. Do not launch duplicates or invent an approval.
