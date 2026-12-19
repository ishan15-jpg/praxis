# Coding conventions

## Test-driven development

Follow this sequence for every feature or bug fix.

1. Map issue criteria, expected behavior, and edge cases to focused tests at the normal entry point. Review existing tests. Reproduce bugs with a regression test. Where applicable, cover omitted, empty, invalid, and stored values, partial failures, and duplicate-free retries.
2. Write or update tests before implementation. Run them against current code. Confirm missing or broken behavior fails for the expected reason and existing behavior passes. Investigate unexpected results. If blocked from demonstrating the failure, report it and defer affected implementation.
3. Make the smallest change that passes. Rerun focused tests. For newly discovered cases, write a test and observe the expected failure before implementing.
4. Refactor with tests passing. Verify through the normal entry point, run applicable checks from `AGENTS.md`, and review the diff against issue criteria. Report results and reasons for failed or blocked checks.

## Design and style

- Follow project formatting, lint, and language rules. Match nearby code where tools leave choices open. Use no comments.
- Prefer the simplest change in the component that owns the behavior. Reuse existing components and APIs. Extract shared code for a stable contract. Explain any new component's responsibility and why existing components cannot own it.
- Reuse the pattern for the same responsibility when it fits. Introduce a new pattern only for a concrete unmet requirement and name it in the implementation summary.
- Give functions one responsibility and explicit inputs. Name by action or result, surface meaningful side effects, and follow return and error conventions.
- Use classes for related behavior with shared state, a lifecycle, or a required interface. Initialize valid state and keep unused public surface private.
- Use domain names, predicate booleans, explicit units for ambiguous quantities, and established abbreviations.
- Preserve existing caller behavior. For intentional public contract or format changes, review callers and follow compatibility and migration rules.
- Validate external inputs at boundaries. Handle failures explicitly and retain useful error context without exposing secrets or private data.
