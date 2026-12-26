---
name: sprint-planning
description: Select one sprint outcome, reuse or file an approved GitHub issue, or plan dependent work across multiple PRs.
---

# Plan the next deliverable

Read applicable project instructions, relevant requirements or defect evidence, and current commitments. Check the roadmap and shared state when available. Inspect related issues and PRs for existing work, dependencies, and carryover. Agree on one observable goal within capacity. Keep later items coarse and rank deferred slices. Route material product changes to [problem planning](../problem-planning/SKILL.md) and consequential design or tool decisions to [technical discussion](../technical-discussion/SKILL.md).

Choose the path based on the deliverable and existing commitments. Resume a coordinated plan with the detailed workflow even when only one issue remains.

When filing issues on either path, keep each approved prerequisite and its start condition in the dependent issue body. For every prerequisite represented by a GitHub issue, also set and verify the native **Blocked by** relationship using the [dependency filing steps](references/task-and-issue-reference.md#record-github-dependencies).

## Existing ready issue

Confirm its repository, scope, observable criteria, prerequisites, ownership, and any human action. Reuse the issue and report its readiness for [implementation](../implement-issue/SKILL.md). Clarify missing behavior with the developer. Check linked PRs before scheduling completed or active work.

## One reviewable PR

Use the GitHub issue as the sprint record. Honor an existing roadmap commitment or project requirement to track the sprint there. Keep any roadmap entry short and link the issue. Use a checklist for implementation steps. Separate feature files and a task classifier are optional for this path.

Draft the outcome, scope and exclusions, observable acceptance criteria, checks, prerequisites, and any human action and its timing. Confirm the target repository and its issue conventions, including applicable triage metadata. Search existing open and closed issues for the same work. Present the exact proposed issue, repository, and metadata for one approval before filing. Reuse a confirmed match. After an uncertain filing result, reconcile on GitHub before retrying. If the match remains uncertain, report it. Verify the issue link and metadata, then hand the issue to the developer for implementation.

## Coordinated work across PRs

Choose this path for independently deliverable outcomes or prerequisites that need separate PRs. Agree on the goal, milestones, completion evidence, dependencies, and deferred items. Verify past outcomes and carryover using actual issue and PR state. Save the approved roadmap using the [roadmap template](references/roadmap-template.md), preserving existing paths and unrelated plans. Default to `docs/ROADMAP.md` for a new roadmap.

Follow the [coordinated planning guide](references/coordinated-planning.md) in this session to resume or prepare the spec, agree on boundaries, classify tasks, and file approved issues. Report ready issues, dependencies, and blockers. Stop at the issue handoff.
