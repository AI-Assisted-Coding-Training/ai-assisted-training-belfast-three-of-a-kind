---
name: create-pull-request
description: Create a pull request for a ticketed change, including preparing a correctly named branch and pull request title. Use when the user asks to create or open a pull request.
---

# Create a Pull Request

## Naming

- Branch: `toak/<number>/<description>`, where `<number>` is the ticket number and `<description>` is a short, dash-separated description of the work. For example: `toak/123/add-voting-cards`.
- Pull request title: `[<number>] - <description>`, using the same ticket number and description as the branch. Spaces may replace the dashes in the description: `[123] - add voting cards`.
- Obtain the ticket number from the request or unambiguous change context. Ask the user if it is unclear; never invent one.

## Workflow

1. Inspect the current branch, worktree, relevant changes and commits, remote, and intended base branch. Preserve unrelated work and do not stage or commit it. Ask if the intended changes or base are unclear.
2. Choose a short description of the change and prepare a branch following the naming rules. If the current branch is already correctly named, use it. From the intended base branch, create the new branch while preserving uncommitted changes. If work is already on an incorrectly named feature branch, ask before renaming it or moving its work.
3. Run appropriate checks for the changes. Commit the intended changes if needed, following repository commit conventions, and push the branch without force-pushing. Surface failures rather than claiming success.
4. Check for an existing pull request for the branch. If none exists, create one against the intended base using the required title and a concise, accurate summary and validation results. Do not invent test results. If a pull request already exists, report it rather than creating a duplicate.
5. Report the pull request link and any checks not run.
