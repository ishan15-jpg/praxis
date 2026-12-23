# ARCHITECTURE.md reference

Use all six sections below for each handoff. In an existing document, use equivalent sections and preserve unrelated content. Fill them from the approved PRD, confirmed decisions, and existing architecture. Keep unresolved choices in open questions and mark inapplicable sections briefly.

Document routine design choices in the relevant sections. When an ADR exists for a decision or trade-off, summarize its design implication and link to the ADR in the same paragraph, bullet, or table row. Use relative repository links and list each relevant ADR once in the decision index.

---

# Architecture — [System or Feature Name]

## 1. Overview and scope

[Link the PRD. Summarize the outcome, chosen design, constraints, system boundary, capabilities, exclusions, and deferrals. Describe relevant current behavior and what changes.]

## 2. High-level design and flows

[Describe components and external systems, their responsibilities, ownership, and dependencies. Name agreed technologies and modules reused or changed. Trace each main flow from actor or event to outcome, including component actions, data movement and storage, failures, and recovery. Use Mermaid when it clarifies interactions or boundaries.]

## 3. Low-level design, interfaces, and data

[Describe application modules and their responsibilities, boundary contracts, producers, consumers, data exchanged, compatibility, validation, state transitions, and errors. Identify data owners, sources of truth, storage, and relevant retention, deletion, or migration rules.]

## 4. Failure and operations review

[Pair quality targets and constraints with mechanisms and agreed checks. Record relevant failure scenarios, the expected behavior, and how to verify it. Cover deployment, configuration, observability, recovery, rollout, migration or compatibility sequencing, and rollback as relevant.]

## 5. PRD coverage

[Map every requirement, story, and identifiable acceptance criterion to a design element. Explain how the design supports each goal and success measure. State coverage gaps and assign requirements and stories to sprints for multi-sprint delivery.]

| PRD item or acceptance criterion | Design reference and how it meets the item | Delivery phase or gap, if applicable |
| --- | --- | --- |
| [PRD heading, approved ID, or short label] | [Component, flow, or contract and the behavior it provides] | [Agreed phase or unresolved gap] |

## 6. Decisions and open questions

- **Decision index** - [Link each relevant ADR and summarize its design implication. If there are none, state that briefly.]
- **Assumptions and risks** — [State what could change the design, the impact, and agreed checks or mitigations.]
- **Open questions** - [List unresolved choices or gaps, their impact, implementation blockers, and when an answer is needed. State when there are no known blockers.]
