# Feature tasks and GitHub issues

Record the feature ID and a link to its approved spec at the top of `TASK.md`. Include enough information in each entry for an agent to tell what it can start, what it can change, and what proof is needed.

```markdown
## [Task ID] [Outcome]

- **Spec criteria** [Acceptance criterion IDs from the linked spec]
- **Scope** [Deliverable and its boundaries]
- **Checks** [Evidence required to verify the outcome]
- **Prerequisites** [Task IDs or issue links and the condition for starting, if any]
- **Shared work** [Expected overlap, owning task, and required merge order, if any]
- **Classification** [Agent-only, Human approval, or Minimal human intervention]
- **Human action** [Task-specific decision or action, timing, and independent work allowed while waiting, if applicable]
- **Issue** [Pending or verified GitHub issue link]
```

Check that every approved acceptance criterion is accounted for, the dependency graph has no cycles, and overlapping work has an owner. One task can cover several criteria if they form one reviewable outcome. Keep each task ID unique within its feature and stable across reorderings and wording changes. Apply publishing and merging permissions through the repository's Git conventions for every issue. The human-action field records gates specific to the task.

## File or resume approved issues

- Prepare each issue from the task entry. Include scope, applicable acceptance criteria and checks, prerequisites, shared work, classification, and any human action. Capture the criteria in the issue body so they remain available when the active spec is replaced. Link a specific revision of the spec when available. Include a stable feature-and-task key in the body, such as `Feature task: csv-export/T02`. Use that key to reconcile retries even if the title changes. In dependency references, link known issues and retain task keys where links are pending.
- File prerequisites before dependent issues where practical. Before creating an issue, verify any recorded link and search the target repository for that task key, including closed issues. Reuse a confirmed matching issue. If a match is ambiguous or conflicts with the approved task, pause that task and report the conflict rather than creating a duplicate or changing an existing issue.
- Record each confirmed issue link in the task plan as soon as it is available. After an uncertain response, check GitHub for the exact key before retrying. If the result remains uncertain, leave the task pending. On resume, reconcile saved links and previously approved tasks before creating any missing issues. Report what was filed or recovered and what still needs attention.
