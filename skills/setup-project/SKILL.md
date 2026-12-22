---
name: setup-project
description: Run with `new project` to scaffold a repository or `existing project` to add missing scaffold files.
---

# Set up a project

Use the invocation argument as the setup mode. If it is missing or invalid, ask for `new project` or `existing project` before writing. Use the specified repository root, or the Git root when inside a repository, or the current workspace root otherwise.

## `/setup-project new project`

Create the scaffold directly. Create parent directories as needed and skip any file that already exists.

- Create an empty `.agents/PROJECT_STATE.md`.
- Copy every instruction file from [assets/](assets/) to `.agents/instructions/`, including `issue-handoff.md`.
- Create root `AGENTS.md` from the [reference](references/agents-reference.md).
- Create root `README.md` with `Initial Commit` as its only line.

## `/setup-project existing project`

- Check `.agents/PROJECT_STATE.md` and each destination for the bundled instruction files. Create only missing files using the same empty state file and bundled instructions as above. If `AGENTS.md` links to an existing shared state file, use that file for the state check.
- Create root `AGENTS.md` from the reference if missing. Otherwise, add only missing links to shared state and the instruction files. Keep existing routes and content.

Report the files created and any links added, then stop. Limit work to the selected checklist.
