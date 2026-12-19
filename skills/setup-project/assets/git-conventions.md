# Git and GitHub conventions

## Start and coordinate

- Assign one agent per issue and one issue per agent per task. The assigned agent alone implements the issue and owns subtasks, branch, worktree, commits, and PR through PR creation.
- Before branching or publishing, verify repo, remote, base, and working tree status. Fetch the configured remote before branching from the current intended base. Follow branch naming rules, including the issue ID where applicable.
- Use a dedicated branch and worktree per issue. Verify the path is within the configured worktree location and check whether the branch is already checked out. Preserve existing changes and other agents' ownership.
- Check the issue and linked PRs for prerequisites. Start from the intended base after prerequisites merge. For an explicitly requested stack, branch from the prerequisite and link its PR. If it merges before your PR opens, update your branch and intended PR base to isolate your issue's diff. After opening, retarget and reverify through the follow-up process.
- Before editing, share the issue, branch, intended PR base, prerequisites, and overlaps with affected agents. Agree who owns shared changes and which PR lands first. Only that issue's agent makes the shared change. Continue independent work where possible.

## Commit and publish

- Review the staged diff. Group related changes and name commits by what they change. Include generated output only if expected. Exclude secrets and unrelated personal or local files.
- Push to the configured remote. Verify PR head and base and review the full diff before opening. Describe behavior, checks, gaps, prerequisites, merge order, and follow-up. Link the issue. Use a closing reference only if the PR is intended to resolve it.
- Confirm the PR URL and head on GitHub. Opening the PR ends the assignment. Review, fixes, conflict resolution, retargeting, and merge follow the repository's follow-up process. Share the PR link with affected agents so they can track it and update dependent branches.
- If PR creation fails, keep the local branch and worktree and report the blocker. If the result is uncertain, look up the intended head and base before retrying.

## Record the PR handoff

- After opening the PR, read the [issue handoff guide](issue-handoff.md). Update the assigned issue in the latest shared `PROJECT_STATE.md` outside the issue worktree. Preserve other entries and coordinate edits. For tracked state, use the project's permitted method to publish the update before merge.
- Record the observed status and proceed with checks or review pending. Verify the shared entry is visible outside the worktree before local cleanup. If blocked, keep the local branch and worktree and report the blocker with the PR URL.

## Local cleanup

- Verify the branch and path belong to the assigned issue, the worktree is clean, no local-only files or commits need preserving, and the remote PR head matches the local tip.
- From outside the worktree, run `git worktree remove <worktree-path>`, then `git branch -d <issue-branch>`. If Git refuses because the branch is unmerged, use `git branch -D <issue-branch>` only after the checks pass and the worktree is removed. Preserve the remote PR branch.
- If a check or command fails, preserve remaining local work and report what stayed and why. Report the PR URL and cleanup status.
