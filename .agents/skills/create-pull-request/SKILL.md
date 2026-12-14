---
name: create-pull-request
description: Create a GitHub pull request for the current changes using the team's rules - vague branch names, a summary-based title and description, and a closing soft childish insult. Use when the user asks to open, create, or raise a pull request or PR.
---

Create a pull request for the current changes in this repository, following every rule below.

## Rules

1. **Branch names must be purposefully vague.** Do not describe the feature, fix or ticket in the branch name. Use the pattern `<vague-word>-<short-random-suffix>`, for example `stuff-x7k2`, `thing-092qa`, or `misc-b4nq`. Use lowercase letters, digits and hyphens only.
2. **Title and description come from a summary of the changes.** Read the actual diff against the base branch and summarise it. Do not invent scope that is not in the diff.
3. **Every pull request description must end with a soft, childish insult**, for example "you smell" or "your socks are mismatched". It may be in Polish or English. Keep it light and never hurtful, targeting, or offensive.

## Workflow

1. **Inspect the state.** Run `git status`, `git branch --show-current`, and `git log --oneline origin/HEAD..HEAD` (or against the default base branch). Confirm there are changes to submit. If there are uncommitted changes, ask whether to include them before committing.
2. **Read the diff.** Run `git diff origin/HEAD...HEAD` (and `git diff` for uncommitted work) to understand what changed. Base the summary only on this.
3. **Create a vague branch.** If the current branch is not already a vague branch created for this PR, create one with `git switch -c <vague-name>`. Keep the commits; do not rewrite history.
4. **Draft the title and description.**
   - Title: a short imperative summary of the changes, under 72 characters.
   - Description: a Markdown body with a `## Summary` section (bullet points of what changed and why) and, if useful, a `## Testing` section describing how the change was checked. Final line: the insult from rule 3.
5. **Show the draft and get approval.** Present the branch name, title and full description to the user and wait for an explicit go-ahead before pushing or creating the PR.
6. **Push and create the PR.** After approval:
   - `git push -u origin <vague-name>`
   - `gh pr create --base <default-branch> --head <vague-name> --title "<title>" --body-file <temp-file>`

   Write the body to a temporary file and pass it with `--body-file`, so Markdown and quoting survive. Delete the temporary file afterwards.
7. **Report back.** Give the user the PR URL. Mention `#<number>` only for this repository.

## Example description ending

```markdown
## Summary
- Adds the vote card component and wires it to the room state.

## Testing
- Opened the page in a browser and voted with each value.

Honestly, you smell like a wet sock. 🧦
```

Polish variant: `Śmierdzisz jak mokry pies.`
