---
name: create-pull-request
description: Create a GitHub pull request for the current branch using the gh CLI, with a title that starts with the linked GitHub issue number and gives a short, descriptive summary of the change. Use whenever the user wants to open, create, raise, or submit a pull request (PR).
---

# Create Pull Request

Open a pull request for the current branch on GitHub using the `gh` CLI.

## Title rules

1. **Start with the linked issue number** in the form `#N`, using the native GitHub issue number from the backlog. Never invent synthetic keys such as `PPO-4`.
2. **Follow it with a short, descriptive summary** of what the change does, written in the imperative mood (for example "Add", "Fix", "Update").
3. Keep the summary to around 50–70 characters. Do not end it with a full stop.

Format:

```
#<issue number> <short descriptive summary>
```

Examples:

- `#12 Add vote reveal button for host`
- `#7 Show voted indicators in participant list`

Avoid vague titles such as `#12 Updates`, `#12 Fix stuff`, or `#12 WIP`.

## Workflow

1. **Check readiness.** Confirm `gh auth status` succeeds and the current branch is not the default branch. If there are uncommitted changes, ask the user whether to commit them first.
2. **Find the linked issue.** Look for the issue number in the user's request, the branch name, or recent commit messages. If no issue number is available, **stop and ask the user for it**. Do not create the PR without one.
3. **Verify the issue exists** with `gh issue view <N>` and use its title and acceptance criteria to inform the summary.
4. **Review the change.** Inspect the diff against the base branch (`git --no-pager diff <base>...HEAD`) so the title and description reflect what actually changed.
5. **Draft the PR.** Write a title that follows the rules above and a description containing:
   - A brief summary of the change.
   - `Closes #N` to link the issue.
   - How the change was verified.
6. **Confirm with the user.** Show the proposed title and description and wait for approval before creating the PR.
7. **Push and create.** Push the branch if it has no upstream, then run `gh pr create --title "<title>" --body "<description>"`.
8. **Report** the PR URL to the user.
