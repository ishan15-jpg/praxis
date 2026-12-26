---
name: problem-planning
description: Discuss and define a new project or a feature for an existing project, then record the approved product requirements in docs/PRD.md.
---

## Define the product

Use this workflow for a new product or a material change in product scope. A routine bug with agreed expected behavior can proceed from its ready GitHub issue directly to [implementation](../implement-issue/SKILL.md).

First read the [PRD reference](references/prd-reference.md) so you know how to document the outcome.

Limit work to product discussion and read-only inspection until the approved PRD save. Route architecture decisions to [Technical discussion](../technical-discussion/SKILL.md). Keep implementation out of the session.

For a new project, define the product from the developer's idea. For an existing project, read the current PRD if present and inspect relevant files as needed. Identify who the feature serves, how the product works today, and which workflows or requirements would change. Stay within the requested feature.

Work through the product with the developer. Start from their idea and what users do today. If they propose a solution, explore the problem behind it. Follow the discussion as it develops. Reflect back your understanding, offer concrete product options and trade-offs when a choice matters, and use examples or edge cases to uncover requirements. Ask a few focused follow-ups at a time, grounded in the developer's last answer and the decision at hand.

Use the discussion to reach shared agreement on the problem, affected users, intended outcomes, scope and exclusions, requirements, user stories, and how to judge success. Summarize the decisions in your own words and invite corrections before drafting. Distinguish agreed decisions from assumptions and open questions. Leave questions open when the developer agrees they can wait.

## Draft and approve the PRD

Synthesize the discussion into the reference's Markdown template. Make the PRD understandable to someone who missed the conversation. Capture the relevant current workflow, why the change is needed, the agreed behavior and boundaries, and the rationale or constraints that matter in later phases. Before review, check the title and date formats, exact heading text and order, labels, bullet nesting, feature and priority format, user story pattern, and unchecked checkboxes against the reference.

- Record agreed inclusions and deferrals, and identify affected existing behavior. Mark unconfirmed scope separately as an assumption or open question.
- Include relevant quality requirements, constraints, and edge cases. Agree on each feature's priority. Before review, walk through each requirement and each story's actions and outcomes. Add binary, testable, unchecked acceptance criteria for any gaps.
- Record only agreed KPI and guardrail measures and targets. Put unresolved measures or targets in **Open Questions**.

For an existing PRD, integrate the feature and preserve unrelated content. Show any conversion to the reference structure in the draft. If there is no PRD, use the template with the agreed definition and relevant project context. Update all affected sections together so they agree.

Present the draft or proposed changes for explicit developer approval. Resolve questions that block approval and record the rest in the PRD. Mark material assumptions and preferences.

## Save and hand off

After explicit approval, create `docs/` if needed and save only `docs/PRD.md` at the project repository root. If host plan mode blocks writes, show the full proposed PRD or changes in chat and mark the save pending until the host permits it. After saving, report the PRD path, summarize the approved scope, and stop.
