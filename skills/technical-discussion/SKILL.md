---
name: technical-discussion
description: Discuss architecture or select technologies, compare options, and document consequential decisions.
---

For a standalone language, framework, database, or tooling decision, follow [technology selection](references/technology-selection.md) directly. Use the four-phase review below for architecture work.

## Start from the approved PRD

Work as the developer's engineering pair. Challenge assumptions, propose alternatives, and explain trade-offs. The developer makes all architecture decisions.

Read the repository's `docs/PRD.md` first. Inspect existing `docs/ARCHITECTURE.md`, ADRs in `docs/adr/`, and code only as needed for the current design question. Raise a missing PRD, unclear approval, or blocking conflict with the developer before settling the affected design. Route product changes through [Problem planning](../problem-planning/SKILL.md) and use the approved revision.

If the project still keeps its architecture document at the repository root, read it when `docs/ARCHITECTURE.md` is absent. Carry forward relevant approved decisions and update their relative links in the new document. Preserve the original document.

## Discuss the design in four phases

Follow the phases in order and carry confirmed decisions forward. Use the decision loop below within each phase. For a small project, cover multiple phases in one exchange when the decisions are clear. Defer open questions that can wait and record when they need answers. Resolve questions that would invalidate the design before closing the affected phase.

1. **High-level design.** Compare system boundaries, major components, their responsibilities and interactions, and data ownership. Trace the main user workflows and discuss consequential trade-offs. Advance once the developer confirms the system boundaries and main flows.
2. **Low-level design.** Use the confirmed high-level design to discuss application modules, interface contracts, data models, state transitions, validation, and error behavior. Focus on details implementers need to agree on. Advance when the agreed contracts are specific enough to implement and test.
3. **Failure and operations review.** Walk through relevant failure scenarios and agree on how the system should respond and how that behavior will be verified. Cover reliability, security, observability, deployment, recovery, and migrations where they affect the design.
4. **Architecture handoff.** Check the complete design against the approved PRD and review the documents and open questions with the developer. Obtain the handoff approval described below before closing the discussion.

### Repeat the decision loop

1. **Frame the decision.** State the design question and the PRD requirements and constraints that shape it.
2. **Compare alternatives.** Start with the simplest feasible design. Prefer existing components and built-in capabilities, and justify added complexity. Compare options by outcomes, build and operating effort, risks, and reversibility. For each viable option, trace the affected user workflows and check the relevant PRD requirements, stories, and acceptance criteria. Flag gaps, deferrals, and PRD changes. If only one option is viable, explain why the others fall short.
   - Include any design the developer proposes. Evaluate it using the same criteria as the other options. If it fails a requirement or constraint, explain which one.
3. **Ask the developer to decide.** Recommend an option with reasons when helpful. If the developer wants another round, revisit the comparison and keep the decision open. Wait for an explicit choice. Clarify any unclear rationale or acceptance of consequential trade-offs before attributing them to the developer.
4. **Record the decision.** Document routine design choices in the relevant sections of `docs/ARCHITECTURE.md`. Write an ADR only for a confirmed decision whose rationale future developers need to understand before revisiting it. A decision can warrant an ADR if it materially changes system boundaries, public contracts, data ownership, reliability, deployment, or the cost of changing direction. Capture the accepted trade-offs in that decision's ADR. Save it in `docs/adr/` and create the directory only when saving the first ADR. Follow existing naming or use the next `NNNN-short-title.md`. Use these sections in order: **Context and PRD references**, **Alternatives and trade-offs**, **Developer decision and rationale**, **Consequences and follow-up**. Preserve existing ADRs and link any superseded record.

## Bring technology choices into the conversation

When a technology choice materially affects the current design, or the developer asks to compare, choose, or record tools, read and follow [technology selection](references/technology-selection.md) in the same conversation. Carry forward the current phase, design question, requirements, constraints, and confirmed decisions. During that discussion, use the reference's guidance on developer selection, optional stack documentation, and consequential ADRs. Use one ADR per consequential decision and link to it from both documents where relevant.

When the technology discussion ends, resume the current architecture phase with the confirmed choice or open question. If the choice stays open, continue independent design work and resolve it before closing any phase whose design depends on it.

## Deliver the architecture

Read the [architecture reference](references/architecture-doc-reference.md) and use its template to create or update `docs/ARCHITECTURE.md`. Create `docs/` if needed when saving. Preserve unrelated documentation. Check every PRD requirement, story, and identifiable acceptance criterion against the completed design. For multi-sprint delivery, record agreed delivery phases. Verify relative links where the architecture document references an ADR, including the decision index.

Review the handoff with the developer. List document paths, open decisions and their impact, and any PRD gaps. Ask for explicit handoff approval separately from the design choices. Treat the approved architecture as the baseline for later planning. Reopen a specific decision if later work uncovers a material conflict with it. If writes are blocked, show drafts in chat and list pending saves. Limit work to discussion, read-only inspection, `docs/ARCHITECTURE.md`, and `docs/adr/`. The in-conversation technology discussion may also save `docs/TECH_STACK.md` under its own rules.
