---
name: implement-issue
description: Implement a GitHub issue through PR and handoff, or coordinate ready issues for the active feature.
---

# Implement an issue

For one issue, use this workflow. For active-feature dispatch, use the [coordination guide](references/coordinate-feature.md) and apply this workflow per issue.

Each agent reads applicable `AGENTS.md` files and follows their routes. Read and follow Git conventions before Git or GitHub actions and coding conventions before code or test edits. Default to `git-conventions.md` and `coding-conventions.md` in `.agents/instructions/`. Follow naming, state, and handoff routes as applicable. Resolve missing or conflicting guidance before affected actions.

## Verify readiness

- Read the issue, acceptance criteria, and applicable `TASK.md` and `SPEC.md`. Follow plan boundaries. Verify exact prerequisites against the issue, linked PRs, and fetched intended base. A merge prerequisite requires a merged PR and its change on that base.

- Check assignments, branches, worktrees, and PRs before editing. Confirm one owner. Resume your assignment if safe. Preserve others’ work and ownership unless transfer is agreed.

- Confirm approval before its named action. Request required human intervention and verify its result before crossing that gate. Continue permitted independent work. Agent-only tasks follow project rules. Resolve material scope, ownership, prerequisite, or gate conflicts before affected work.

## Implement the issue

Use a dedicated issue branch and worktree from the fetched, verified base. For an explicit stack, branch from the prerequisite and link its PR. If it merges before opening yours, update your branch and PR base to isolate the issue diff. Agree on shared-edit ownership and merge order upfront. If unexpected overlap or a contract change affects another issue, notify the coordinator or affected agents before editing. Continue independent work where possible.

For features and fixes, write tests at the normal entry point for acceptance criteria and edge cases before implementation. Verify expected failures and passing existing behavior. Investigate surprises. If expected failure remains unverified, report why and defer affected implementation. Make the smallest correct change, rerun to green, and repeat for new cases.

Run the focused checks used for implementation and review the diff against the acceptance criteria. Commit the complete candidate with a clean worktree so a verifier can check the exact change.

## Pass independent verification

Assign an independent agent that did not implement the issue to run [verify-issue](../verify-issue/SKILL.md). Provide the repository, issue and acceptance criteria, relevant spec and instruction paths, exact candidate commit, intended base ref and commit, project check commands, and evidence for any prerequisites or approval gates. Let the verifier inspect the candidate and collect its own evidence. In coordinated mode, ask the coordinator to assign the verifier if the implementation agent cannot delegate directly. If neither you nor an available coordinator can delegate, give the developer the same inputs so they can run the verifier in a separate agent session, then wait for its verdict.

Require an explicit **pass** for the exact candidate and intended base. On **fail**, fix the reported issue and resubmit the revised commit for the full pipeline. On **blocked**, resolve the missing prerequisite or report what is needed to resume. If a separate verifier or a matching verdict is unavailable, keep the branch and worktree and report the blocker. Implementation checks cannot substitute for the verifier's pass.

## Publish the verified candidate

With authorization, push the verified commit. Immediately before opening a PR, confirm the remote head matches the passed candidate and the intended base branch still points to the checked base commit. If either differs, resolve the change and obtain a fresh pass. Open one PR with the issue link, verification evidence, and merge prerequisites. Verify head, base, and URL. Before retrying uncertain creation, look up the exact head and base. Reuse a match. Opening ends the assignment. Use the repository’s follow-up process for authorized review, revisions, retargeting, and merge.

## Handoff and cleanup

After verifying the PR, follow the handoff guide. Coordinate writes to update only this issue in the latest shared `PROJECT_STATE.md` outside the issue worktree. Verify the update is visible there before Git cleanup. Keep the local branch and worktree if PR creation or handoff is blocked. Preserve the remote PR branch and any local work remaining after a cleanup failure. Report issue, PR URL if known, checks, blockers, and cleanup status.
