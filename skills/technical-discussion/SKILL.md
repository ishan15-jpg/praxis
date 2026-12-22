---
name: technical-discussion
description: Pair with the developer to compare simple technical solutions for an approved docs/PRD.md and document the developer's architecture decisions and trade-offs.
---

## Start from the approved PRD

Work as the developer's engineering pair. Challenge assumptions, propose alternatives, and explain trade-offs. The developer makes all architecture decisions.

Read the repository's `docs/PRD.md` and inspect relevant code, architecture, and existing ADRs in `docs/adr/` as needed. Raise a missing PRD, unclear approval, or blocking conflict with the developer before settling the affected design. Route product changes through [Problem planning](../problem-planning/SKILL.md) and use the approved revision.

## Repeat the decision loop

1. **Frame the decision.** State the design question and the PRD requirements and constraints that shape it.
2. **Compare alternatives.** Start with the simplest feasible design. Prefer existing components and built-in capabilities, and justify added complexity. Compare options by outcomes, build and operating effort, risks, and reversibility. For each viable option, trace the end-to-end user workflow and check every requirement, story, and acceptance criterion against the PRD's scope and goals. Flag gaps, deferrals, and PRD changes. For multi-sprint delivery, assign requirements and stories to sprints. If only one option is viable, explain why the others fall short.
3. **Ask the developer to decide.** Recommend an option with reasons when helpful. If the developer wants another round, revisit the comparison and keep the decision open. Wait for an explicit choice. Clarify any unclear rationale or acceptance of consequential trade-offs before attributing them to the developer.
4. **Record the decision.** Save one ADR per confirmed decision in the repository's `docs/adr/` directory. Create the directory if it does not exist when saving the first confirmed decision. Follow existing naming or use the next `NNNN-short-title.md`. Use these sections in order: **Context and PRD references**, **Alternatives and trade-offs**, **Developer decision and rationale**, **Consequences and follow-up**. Capture accepted benefits and downsides. Preserve existing ADRs and link any superseded record.

## Deliver the architecture

Read the [architecture reference](references/architecture-doc-reference.md) and use its template for the root `ARCHITECTURE.md`. Preserve unrelated documentation. Check PRD coverage and verify relative ADR links at each decision or accepted trade-off and in the decision index.

Review the handoff with the developer. List document paths, open decisions and their impact, and any PRD gaps. Ask for explicit handoff approval separately from the design choices. If writes are blocked, show drafts in chat and list pending saves. Limit work to discussion, read-only inspection, `ARCHITECTURE.md`, and `docs/adr/`.
