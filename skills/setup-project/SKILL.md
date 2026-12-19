---
name: setup-project
description: Scaffold AGENTS.md, shared project state, and issue-work conventions for coding agents in new or existing repositories.
---

# Set up a project

1. Target the requested root, else the Git root or workspace root for a new project. Read existing instructions and relevant docs. Verify bundled sources before writing and preserve them.
2. Apply the [AGENTS.md template](references/agents-reference.md) at the root. Merge into existing instructions, preserving project rules and unrelated content. Resolve conflicts before editing affected sections. Add an empty `## Repository structure` section if absent. Preserve any existing repository structure section and its contents for the developer to maintain. Include the template's navigation guidance in the universal rules.
3. Apply the [convention templates](assets/) for file naming, coding, and Git under `.agents/instructions/`. Reuse existing guides where appropriate and link to their actual paths. Merge overlapping rules.
4. Preserve existing `PROJECT_STATE.md` in place. Check its documented path first. Otherwise create a zero-byte `.agents/PROJECT_STATE.md`. Link the shared file from `AGENTS.md`.
5. Use the [handoff example](references/issue-handoff.md) as `.agents/instructions/issue-handoff.md` or merge it into an existing project-specific guide. Rename an earlier generated `project-state.md` or `project-state-reference.md` in that directory if the destination is free. Require reading the guide before writing state via relative links in `AGENTS.md` and the Git handoff section.
6. Keep every document route. Link existing docs in place and defer missing planning docs. Include only verified or user-supplied commands, prerequisites, working directories, GitHub repo, remote, base branch, and worktree location.
7. Verify instruction and state links, both handoff links, zero-byte new state, and preservation of existing state and planning docs. Check agreement on one agent per issue, completion at PR creation, and shared handoff before cleanup. Check that the naming guide covers file and directory deletion and is required before both.
8. Report created, updated, and preserved files plus unknown settings. Git initialization, remote changes, dependency installation, commits, pushes, and PRs require separate authorization.
