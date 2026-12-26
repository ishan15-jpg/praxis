# AGENTS.md

## Universal rules

- Before acting, read the applicable repository and directory instructions using the routes below. Inspect affected code, tests, and configuration before editing. Stay within scope and preserve unrelated changes.
- Resolve material conflicts before proceeding and record assumptions that affect the result. Respect approvals, access controls, and repository protections. Keep credentials and private data out of code, commits, logs, and issue or PR text.
- Run applicable checks and report what passed, failed, or could not run.
- Use the [Repository structure](#repository-structure) section to identify the directories, entry points, tests, and configuration relevant to the task. Verify the paths in the current checkout and inspect the repository directly if the section is empty or incomplete. Leave the section for the developer to populate and maintain manually.
- Assign one agent per issue and one issue per agent per task. The assigned agent owns the branch, worktree, commits, and PR. Give each agent the issue, context, required reading, expected output, and approval boundaries. Coordinate dependencies and merge order.
- Push the issue branch to the configured GitHub remote and open its PR. Opening the PR ends the assignment. Use the repository's follow-up process for review, merge, and post-PR changes.
- After opening the PR, use the issue handoff guide to update only the assigned issue's entry in the shared `PROJECT_STATE.md`. Verify that the update is visible outside the issue worktree before local cleanup. Follow the Git conventions, preserve the remote PR branch, and report the PR URL and cleanup status. If PR creation or the shared update is blocked, keep the local branch and worktree and report the blocker.

## Project context

Keep all project document links below when scaffolding `AGENTS.md`. Create an empty `.agents/PROJECT_STATE.md` if the project has no state file. If the project already has a `PROJECT_STATE.md`, preserve it in place and link to its existing path.

For a new project, leave the other linked planning documents uncreated until their respective workflows produce them. For an existing project, link to those documents in place and preserve their contents during scaffolding.

For a standalone issue, read the GitHub issue for scope, acceptance criteria, and human gates. Use the feature files below for coordinated work. A technology choice may be documented in the architecture or its linked ADR.

Read the sources that exist and apply to the work. If a decision depends on information in a missing or empty document, surface that gap before making the decision.

| When | Read |
| --- | --- |
| Confirming the problem, intended users, scope, or acceptance criteria | [PRD.md](docs/PRD.md) |
| Changing a component boundary, integration, or data flow | [ARCHITECTURE.md](docs/ARCHITECTURE.md) |
| Choosing or changing dependencies, tools, or runtimes | [TECH_STACK.md](docs/TECH_STACK.md) |
| Revisiting an architectural decision | The relevant record under [adr/](docs/adr/) |
| Checking priorities, milestones, or delivery order | [ROADMAP.md](docs/ROADMAP.md) |
| Checking current project status, active work, or blockers, and recording the PR handoff before cleanup | [PROJECT_STATE.md](.agents/PROJECT_STATE.md) |
| Confirming the active feature's behavior and acceptance criteria | [docs/feature/SPEC.md](docs/feature/SPEC.md) |
| Planning, classifying, or picking up an active feature issue | [docs/feature/TASK.md](docs/feature/TASK.md) |
| Resuming the active feature or handing off work | [docs/feature/HANDOFF.md](docs/feature/HANDOFF.md) |

## Repository structure

Repository structure of the project, managed by the developer
```md
project-repo/
```

## Required instruction routes

Read each applicable instruction file before taking the corresponding action.

| Before | Follow |
| --- | --- |
| Creating, moving, renaming, or deleting files or directories | [File naming conventions](.agents/instructions/file-naming.md) |
| Writing or modifying implementation code or tests | [Coding conventions](.agents/instructions/coding-conventions.md) |
| Coordinating issues, creating branches or worktrees, committing, pushing, opening a PR, or cleaning up local work | [Git and GitHub conventions](.agents/instructions/git-conventions.md) |
| Adding or updating an issue handoff entry in `PROJECT_STATE.md` | [Issue handoff guide](.agents/instructions/issue-handoff.md) |

## Project commands and GitHub settings

<!-- Fill in verified values when creating or updating this file. Omit commands that do not apply. -->

- Setup: `<command>`
- Development server: `<command>`
- Tests: `<command>`
- Lint, format check, and type check: `<commands>`
- Build: `<command>`
- GitHub repository and Git remote: `<owner/repo>` and `<remote>`
- Default base branch and worktree location: `<branch>` and `<path>`

Include any working directory, prerequisite, or environment variable name required to run a command.
