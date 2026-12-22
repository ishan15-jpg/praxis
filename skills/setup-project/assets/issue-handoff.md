# Issue handoff

After opening the PR, use the latest shared `PROJECT_STATE.md` linked in `AGENTS.md`. Update the assigned issue by number or append it if missing. Preserve other entries. Verify visibility outside the issue worktree before local cleanup.

PR creation ends the assignment. Entries can remain active while the PR is open or work remains. Track updates via the issue and PR links.

## Example entry

Use actual details and the fields below. Record status at handoff. Cover passed, failed, pending, or blocked checks with details or links. Use ?None? when no work remains.

### Issue #42 ? Add migration rollback coverage

- **Recorded** 2026-12-18 at 09:30 UTC
- **Issue** [#42](https://github.com/example-org/example-repo/issues/42)
- **PR** [#87](https://github.com/example-org/example-repo/pull/87) open, awaiting review
- **Changes** Added migration rollback coverage.
- **Checks** Unit tests passed. PostgreSQL integration [failed](https://github.com/example-org/example-repo/actions/runs/123456789) with a stale index. Build pending.
- **Unresolved work** Fix rollback to remove the index and rerun integration tests.
