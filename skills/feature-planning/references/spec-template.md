# Feature spec template

Use this structure for the active feature or adapt the project's existing spec format. Keep the feature identifier stable across revisions and use the same identifier in its task plan and issue records. Reuse a stable roadmap or project identifier when one exists.

```markdown
# [Feature name]

- **Feature ID** [Stable identifier for this feature or sprint slice]
- **Sprint goal** [Link to the roadmap commitment and state how this feature supports it]
- **Requirements** [Links to relevant approved PRD requirements]

## Behavior

[Describe who uses the feature, what they do, the expected result, and the meaningful edge cases. Note affected existing behavior.]

## Scope and constraints

- **Included** [Approved behavior]
- **Excluded** [Related behavior deferred or outside the sprint slice]
- **Constraints** [Applicable decisions with links to architecture, ADRs, or stack details]

## Acceptance criteria

- [ ] **AC1** [Observable result under stated conditions]

## Open questions

- [Unresolved question, affected scope, and what would resolve it]
```

Add only relevant constraints and unresolved questions. Label any criteria affected by open decisions as blocked until those decisions are settled.
