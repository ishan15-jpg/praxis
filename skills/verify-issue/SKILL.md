---
name: verify-issue
description: Independently verify an issue's exact candidate commit before a pull request and return a pass, fail, or blocked verdict to the implementer.
disable-model-invocation: true
allowed-tools: Bash, Read, Write
---

# Verify an issue before PR submission

Run this skill in an independent agent session that did not implement the issue. Start with the repository and issue, applicable spec or acceptance criteria, intended base ref and commit, exact candidate commit, instruction routes, project commands, and evidence for dependency or human gates. Inspect the source artifacts independently. Use the issue and approved scope to form your own expectations.

Follow applicable `AGENTS.md` instructions, including routed Git and coding conventions. Use `.agents/instructions/git-conventions.md` and `.agents/instructions/coding-conventions.md` as defaults when routes are absent. Use a clean, isolated checkout of the exact candidate for execution. Keep temporary checks and their output separate from the delivered change. Leave the candidate, the implementer's worktree, and GitHub records unchanged. Return the verdict to the implementer or delegator for any fixes and PR submission.

## Run the gates in order

Stop at the first required gate that fails or is blocked. Record a reason when a check is genuinely inapplicable. Missing tooling, unavailable evidence, and unresolved flaky results block required checks.

1. **Verify inputs.** Confirm the repository and issue, approved scope, observable criteria, intended base ref and commit, and candidate commit ID. Verify start prerequisites and any human approval or intervention due before verification or PR submission. Resolve conflicts in scope or evidence before continuing. Confirm the isolated checkout matches the candidate before running checks.
2. **Inspect the complete diff.** Review the proposed PR diff against the intended base. Check scope, project conventions, affected behavior, required docs, configuration or migration changes, and accidental or sensitive files. Keep sensitive values out of evidence and reports.
3. **Run fast checks.** Run the applicable project formatting, lint, type, compile, and build commands in the documented environment.
4. **Verify acceptance criteria.** Map every criterion to observable evidence. Inspect test assertions, run focused checks, and cover relevant edge and failure behavior. Use additional isolated checks if existing evidence leaves a gap. For a fix, when practical, demonstrate the regression check fails for the expected reason on the intended base and passes on the candidate. Use an isolated baseline checkout and explain when a meaningful baseline comparison is unavailable.
5. **Verify integration and regressions.** Run the relevant existing suites and exercise the changed behavior through its normal entry point. Choose additional checks based on the change, such as a migration rehearsal or caller compatibility check. Use approved test environments and fixtures.
6. **Return the verdict.** Identify the repository, issue, candidate commit, and intended base ref and commit. Record gates reached, commands or manual checks and their results, and reasons for inapplicable checks. Return exactly one verdict:

   - **Pass** when every applicable required gate passed. Include the observed evidence for each criterion. The result applies to the exact checked candidate and base.
   - **Fail** when a required gate produced an adverse result. Include the failed gate, expected and observed behavior, and the reproduction command or steps.
   - **Blocked** when a required input, approval, environment, or result could not be verified. State what would allow the check to run conclusively.

Run the pipeline again for a changed candidate commit. A fail or blocked verdict leaves PR submission pending.
