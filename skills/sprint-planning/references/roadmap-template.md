# Roadmap template

Use the structure below for a new `docs/ROADMAP.md`. Adapt it to an existing roadmap's structure and preserve material outside the agreed update. Replace bracketed prompts and sample rows. Include optional sections and dates only where they convey actual decisions or outcomes. Use links relative to the roadmap for repository documents and direct links for remote issues or PRs.

```markdown
# Roadmap

## Delivery direction

[Summarize the outcomes the project is working toward. Link the relevant approved requirements and capture any rationale that explains the delivery order.]

## Current sprint

- **Sprint** [Name or number and agreed dates if applicable]
- **Goal** [One observable outcome the sprint aims to achieve]
- **Goal evidence** [The demo, acceptance check, or other observable result that will show whether the goal was met]

### Milestones

| Milestone | Completion evidence | Prerequisites |
| --- | --- | --- |
| [Checkpoint in delivery order] | [Observable evidence and any required review, merge, or acceptance] | [Earlier milestone, dependency, or decision] |

### Committed work

| Feature or bug fix | Contribution to the sprint goal | Scope reference | Prerequisites |
| --- | --- | --- | --- |
| [One feature, feature slice, or bug fix agreed for this sprint] | [Outcome it enables] | [Link to the PRD section, feature spec, issue, or defect report] | [Dependency or decision if applicable] |

### Dependencies and decisions

- [Dependency or unresolved decision, what it affects, and the next action if agreed. Link the relevant ADR, issue, or project state entry.]

## Next and deferred

| Candidate or milestone | Reason or condition for revisiting |
| --- | --- |
| [Future outcome, remaining feature slice, deferred feature, or deferred bug fix] | [Why this follows the current scope or what needs to change first] |

## Previous sprint outcomes

- **[Sprint]** [What was delivered against its goal, what carried over, and why. Link supporting evidence or state where it helps.]
```

Use exactly one row under Committed work. List milestones for that item in dependency order and describe each as a checkpoint with evidence. Keep future candidates under Next and deferred. For a sliced feature, list each remaining slice there from highest to lowest agreed priority and identify its parent feature. Keep issue-level tasks and live status in their existing sources and link to them when they inform a roadmap decision.
