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

- For a standalone issue, use its agreed scope, observable criteria, prerequisites, and stated human actions directly. Separate feature files and a classification are optional. For a coordinated task, use its approved classification and plan to identify task-specific gates. Confirm approval before the named task action. Request required human intervention and verify its result before crossing that gate. Continue permitted independent work. Apply repository-wide publishing and merging permissions to every issue, including agent-only issues. Resolve material scope, ownership, prerequisite, or gate conflicts before affected work.

## Implement the issue

Use a dedicated issue branch and worktree from the fetched, verified base. For an explicit stack, branch from the prerequisite and link its PR. If it merges before opening yours, update your branch and PR base to isolate the issue diff. Agree on shared-edit ownership and merge order upfront. If unexpected overlap or a contract change affects another issue, notify the coordinator or affected agents before editing. Continue independent work where possible.

For features and fixes, write tests at the normal entry point for acceptance criteria and edge cases before implementation. Verify expected failures and passing existing behavior. Investigate surprises. If expected failure remains unverified, report why and defer affected implementation. Make the smallest correct change, rerun to green, and repeat for new cases.

Run the focused checks used for implementation and review the diff against the acceptance criteria. Commit the complete candidate with a clean worktree so a verifier can check the exact change.

## Pass independent verification

Fill out the [verification handoff template](../verify-issue/references/verification-handoff.md) and send it to an independent agent that did not implement the issue to run [verify-issue](../verify-issue/SKILL.md). In coordinated mode, send the same handoff through the coordinator if you cannot delegate directly. If neither can delegate, give the developer the completed handoff for a separate agent session and wait for its verdict.

Require a completed [verification result](../verify-issue/references/verification-result.md) from the independent verifier. Proceed only on **Pass** with evidence and confirmed identifiers matching the repository, issue, candidate SHA, and intended base ref and SHA. On **Fail**, use the reproduction evidence to fix the issue and send a refreshed handoff for the full pipeline. On **Blocked**, resolve the named blocker or report what is needed to resume. If a separate verifier or a matching verdict is unavailable, keep the branch and worktree and report the blocker. Implementation checks cannot substitute for the verifier's pass.

## Publish the verified candidate

Apply the repository's publishing permissions before pushing the verified commit or opening a PR. Immediately before opening, confirm the remote head matches the passed candidate and the intended base branch still points to the checked base commit. If either differs, resolve the change and obtain a fresh pass. Open one PR with the issue link, verification evidence, and merge prerequisites. Verify head, base, and URL. Before retrying uncertain creation, look up the exact head and base. Reuse a match. Opening ends the assignment. Use the repository’s follow-up process for authorized review, revisions, retargeting, and merge. Apply the repository's merge permissions before merging.

## Handoff and cleanup

After verifying the PR, follow the handoff guide. Coordinate writes to update only this issue in the latest shared `PROJECT_STATE.md` outside the issue worktree. Verify the update is visible there before Git cleanup. Keep the local branch and worktree if PR creation or handoff is blocked. Preserve the remote PR branch and any local work remaining after a cleanup failure. Report issue, PR URL if known, checks, blockers, and cleanup status.
