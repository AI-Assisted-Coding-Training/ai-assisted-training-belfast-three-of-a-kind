---
name: implement-ticket
description: Fetch a GitHub ticket the user names, plan its implementation, get the plan approved, implement it, get the result approved, then hand off to the create-pull-request skill. Use when the user asks to implement, build, pick up, or work on a ticket, issue, or story (for example "implement #12" or "work on story #7").
---

Take one ticket from the backlog to a pull request, stopping for the user's review at each gate below.

## Rules

1. **Never skip a gate.** There are two review gates: the **plan** and the **implementation**. Do not write code before the plan is approved, and do not start the PR before the implementation is approved.
2. **Ask questions and gates directly in chat**, not through question tools. Stop and wait for the user's reply.
3. **The ticket is the source of truth for scope.** Do not add features that are not in the ticket or its acceptance criteria. If the ticket is unclear or contradicts [AGENTS.md](../../../AGENTS.md) or [docs/api-contract.md](../../../docs/api-contract.md), raise it in the plan and ask.
4. **Follow the architecture rules in AGENTS.md** (single HTML file, no frameworks or tooling, intentionally bad voting UI, contract-compliant messages). Never change the backend or the API contract.
5. **Read-only on GitHub until the PR.** Do not edit, comment on, or close the ticket.

## Workflow

### 1. Fetch the ticket

- If the user did not name a ticket, ask for the issue number.
- Read the repository from `.backlog/config.json` (or `git remote get-url origin`).
- Fetch it: `gh issue view <N> --repo <OWNER/REPO> --json number,title,body,url,state,labels`.
- If it is an Epic or has sub-issues, list them and ask which Story to implement — implement one Story at a time.
- If it is closed, confirm the user still wants to implement it.

### 2. Understand the context

- Read `AGENTS.md`, the relevant parts of `docs/api-contract.md`, and the current app source (for example `site/index.html`).
- Check the working tree with `git status`. If there are uncommitted changes, ask how to handle them before starting.

### 3. Plan and present it (Gate 1)

Present the plan in chat using this shape:

```markdown
## Plan for #<N> — <title>

**Goal:** <one sentence>

**Acceptance criteria → approach**
- <criterion> → <how it will be met>

**Changes**
- `<file>` — <what changes>

**Contract messages used:** <message types, or "none">

**How I'll verify:** <browser checks / steps>

**Open questions / risks:** <list, or "none">
```

End with: "Reply **approve** to implement, or tell me what to change." Stop and wait. Revise and re-present the plan until the user approves it.

### 4. Implement

- Make only the changes in the approved plan. If something forces a deviation, stop and explain before continuing.
- Verify the result by opening the HTML file in a browser (browser tools or the `record-video` skill for UI behaviour). Check every acceptance criterion. If the backend is needed, check `GET https://planning-poker-backend-ymq7.onrender.com/health` first and allow for a slow wake-up.

### 5. Present the implementation (Gate 2)

Summarise in chat:

- Files changed and what each change does.
- Each acceptance criterion with ✅ / ❌ and how it was verified.
- Any deviation from the plan, known limitations, or follow-ups.

End with: "Reply **approve** to raise a pull request, or tell me what to change." Stop and wait. Apply any requested changes, re-verify, and present again until the user approves.

### 6. Raise the pull request

- After approval, follow the **create-pull-request** skill (`.agents/skills/create-pull-request/SKILL.md`) exactly, including its own approval step.
- Commit the changes before handing off, with a message summarising the change and referencing the ticket (for example `Implement basic voting round (#12)`).
- Add `Closes #<N>` to the PR description's Summary section so the ticket links to the PR.
- Report the PR URL back to the user.
