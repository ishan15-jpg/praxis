# Verification handoff template

The requester fills this out for each verification request and sends it as the verifier's brief. Use repository-relative paths for project files and identify the local repository separately. Keep the brief to source references and facts needed to reproduce the checks. Leave implementation rationale, self-check results, and secret values out. Mark conditional fields as not applicable when they have no bearing on the issue.

```markdown
## Pre-PR verification request

- **Repository** [GitHub owner/repository and absolute path to an accessible local checkout where both commits can be resolved before the branch is pushed]
- **Issue** [GitHub issue URL and task ID if one exists]
- **Approved scope and acceptance criteria** [For a standalone issue, cite its criteria directly, e.g. #42, acceptance criteria 1–3. For a coordinated task, also cite its task ID and the applicable SPEC.md and TASK.md sections]
- **Candidate commit** [Full commit SHA]
- **Intended PR base** [Base branch or ref and full checked base commit SHA]
- **Instructions** [Applicable AGENTS.md files and routed Git, coding, and verification instructions]
- **Checks and environment** [Documented command references or required commands, working directories, setup prerequisites, and fixtures. Name required environment variables without including values.]
- **Dependencies** [Required condition and evidence for each prerequisite, such as a merged PR on the intended base, or None]
- **Human gates** [Action due before verification or PR submission, its status, and evidence or approval reference, or None]
```

The verifier uses the commit IDs to prepare a clean, isolated checkout and checks the issue, instructions, and evidence directly. If a required input is missing or inaccessible, request it or return **blocked** with the missing item. Refresh the handoff whenever the candidate or intended base changes.
