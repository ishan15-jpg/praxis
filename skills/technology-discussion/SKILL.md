---
name: technology-discussion
description: Compare and select implementation tools such as programming languages, frameworks, and databases for a project. Recommend simple, feasible options, capture choices in docs/TECH_STACK.md, and write ADRs for consequential technology choices. System design belongs to technical-discussion.
---

## Set the selection scope

Clarify what the project needs to implement and which technology choices the developer wants to discuss. Read relevant project files, approved requirements, and existing design decisions when available. Use them to identify must-haves, existing tools, deployment constraints, and team experience. Ask about missing criteria only when they could change the comparison.

Compare technologies against the capabilities the project needs. For example, compare database types and products against the project's access patterns, transaction needs, and operating constraints. Leave schemas, component boundaries, service communication, and deployment topology to the agent handling [technical discussion](../technical-discussion/SKILL.md). If a choice depends on an unresolved design question, give a conditional comparison and capture the question and its effect on the choice for that agent. Continue with independent choices.

## Compare viable options

- Start with existing tools or built-in capabilities when they can meet the need. Offer a short list of feasible alternatives with meaningful trade-offs.
- Explain how each option fits the project's requirements, team, and chosen technologies. Compare the effort to implement, integrate, and operate each option. Tie extra dependencies or infrastructure to a concrete requirement.
- Flag options that miss a must-have or conflict with an approved decision. Check current official documentation when compatibility, licensing, pricing, or support affects the choice. If two choices affect each other, compare the feasible combinations.

## Discuss the choice

Summarize the alternatives in chat and recommend the simplest option that meets the stated criteria. Explain what would justify a more complex option. If an uncertainty could change the recommendation, give the developer a focused way to resolve it. Mark an option as selected only after the developer explicitly chooses it. Clarify their rationale or accepted trade-offs if needed.

## Record consequential choices

After the developer explicitly chooses a technology, write an ADR when the choice creates a lasting constraint for implementation or operations, or would be costly to reverse. For example, choosing a document database over a relational database can affect how the project queries data, handles transactions, and migrates later. Record routine or easily reversible choices in the stack summary.

Save the ADR under the repository's `docs/adr/` directory using the existing naming convention or the next available `NNNN-short-title.md`. Create the directory if needed. Record the requirements and constraints that drove the choice, the alternatives considered, why the developer chose the option, the trade-offs they accepted, and any agreed conditions for revisiting it. Link relevant approved requirements and decisions. Reuse an existing ADR if it already records the same choice. If the choice supersedes an earlier ADR, preserve that record and link to it.

## Summarize the technology stack

When the developer wraps up or asks to capture the current discussion, read the bundled [technology stack template](references/tech-stack-reference.md). Use its headings, table columns, and status definitions to create or update `docs/TECH_STACK.md` in the target repository. Create `docs/` if needed.

- For a new document, fill in the implementation outcome and decision criteria, then replace the placeholder rows with one row per technology or tool discussed for each purpose. Add categories as needed and remove unused placeholders.
- For an existing document, read it first. Update matching rows for the same technology and purpose in place, and add rows for newly discussed options. Preserve existing entries, rationale, decision links, and unrelated content.
- Record the developer's rationale and accepted trade-offs for selected options. Link any corresponding ADR from the option's conclusion using a relative path. Capture open choices and any design dependencies that affect them.

Report the path to `docs/TECH_STACK.md`, any technology ADRs written, and open questions for the developer or the architecture agent. If writes are blocked, show the proposed documents in chat and mark the saves as pending. Limit the work to discussion, read-only research, the stack summary, and technology ADRs. Leave `docs/ARCHITECTURE.md` and system design decisions to the architecture workflow.
