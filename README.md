# Praxis

Praxis bundles six software development skills for Codex and Claude Code. Use them to set up a repository for coding agents, turn an idea into approved requirements and architecture decisions, plan a sprint or feature, and take GitHub issues through implementation and independent verification.

## Install Praxis

Install Praxis directly from GitHub for Codex or Claude Code. The installation commands below install the published release. The workflow documented here describes this checkout. The commands use the [`v0.1.2` tag](https://github.com/ishan15-jpg/praxis/tree/v0.1.2).

### Codex

#### User scope

Run these commands once to use Praxis across your local projects.

```sh
codex plugin marketplace add ishan15-jpg/praxis --ref v0.1.2
codex plugin add praxis@ishan-praxis
```

#### Project scope

Run the install commands above once to put Praxis in your local Codex plugin cache. In `~/.codex/config.toml`, set the existing Praxis entry to disabled by default.

```toml
[plugins."praxis@ishan-praxis"]
enabled = false
```

In the target repository's `.codex/config.toml`, enable Praxis for that repository.

```toml
[plugins."praxis@ishan-praxis"]
enabled = true
```

Open the repository as a trusted project and start a new Codex session. You can commit the project config so collaborators inherit the setting after they install Praxis on their machines. See [Codex project plugin settings](https://developers.openai.com/plugins/build/plugins#enable-or-disable-a-plugin-for-a-repo).

In the target repository, ask Codex to “Run Praxis `setup-project` with `new project`” or “Run Praxis `setup-project` with `existing project`.”

### Claude Code

Register the marketplace once, then choose an install scope.

```sh
claude plugin marketplace add ishan15-jpg/praxis@v0.1.2
```

#### User scope

Install Praxis for all your local projects.

```sh
claude plugin install praxis@ishan-praxis --scope user
```

#### Project scope

Run this from the target repository's root.

```sh
claude plugin install praxis@ishan-praxis --scope project
```

Commit `.claude/settings.json` to share the project setting. Each collaborator registers the marketplace and runs the project install command in their own checkout. To enable Praxis in just your checkout, use `--scope local` instead. See [Claude Code install scopes](https://code.claude.com/docs/en/plugins/install#choose-an-install-scope).

In the target repository, run `/praxis:setup-project new project` or `/praxis:setup-project existing project`. You can also select a skill from the command menu.

## Update an existing install to `v2.0.0`

The [`v2.0.0` GitHub tag](https://github.com/ishan15-jpg/praxis/tree/v2.0.0) contains six skills. `technical-discussion` includes technology selection, and `sprint-planning` includes feature planning. Both `v0.1.2` and `v2.0.0` declare plugin version `0.1.2`, so check the available skills to confirm the upgrade. The deployment skills are available in [this checkout](#try-the-current-checkout).

### Update Codex

For either scope, open `~/.codex/config.toml` and set `ref = "v2.0.0"` under `[marketplaces.ishan-praxis]`. Keep the existing `source` and `source_type`.

- **User scope:** Keep `enabled = true` under `[plugins."praxis@ishan-praxis"]` in `~/.codex/config.toml`. Run the commands below from any folder.
- **Project scope:** Keep `enabled = false` in `~/.codex/config.toml` and `enabled = true` in the target repository's `.codex/config.toml`. Run the commands below from the root of that trusted project.

```sh
codex plugin marketplace upgrade ishan-praxis
codex plugin list --marketplace ishan-praxis --json
```

Start a new Codex session in the project where Praxis is enabled. The skill picker should list six Praxis skills, including `praxis:sprint-planning` and `praxis:technical-discussion`.

### Update Claude Code

For either scope, open `~/.claude/settings.json` and change `extraKnownMarketplaces.ishan-praxis.source.ref` to `"v2.0.0"`. Then refresh the registered marketplace.

```sh
claude plugin marketplace add ishan15-jpg/praxis@v2.0.0
```

Claude Code's `plugin update` treats the two snapshots as the same version. Reinstall at your existing scope using one of the following command pairs.

**User scope.** Run from any folder.

```sh
claude plugin uninstall praxis@ishan-praxis --scope user --keep-data
claude plugin install praxis@ishan-praxis --scope user
```

**Project scope.** Run from the target repository's root. Each collaborator with a project-scoped install runs this in their own checkout.

```sh
claude plugin uninstall praxis@ishan-praxis --scope project --keep-data
claude plugin install praxis@ishan-praxis --scope project
```

Start a new Claude Code session and check that the command menu includes `/praxis:sprint-planning` and `/praxis:technical-discussion`. Feature planning and technology selection are part of those skills in this snapshot.

## Recommended workflow

For a normal sprint, invoke `sprint-planning` and then `implement-issue`. The implementing agent requests an independent review.

```mermaid
flowchart TD
    A[setup-project] --> B[problem-planning]
    B --> C[technical-discussion]
    B --> D[sprint-planning]
    C --> D
    D --> E[implement-issue]
    R[Existing ready issue] --> E
    E --> F[verify-issue]
    F -->|Fail: revise candidate| E
    F -->|Blocked| H[Resolve blocker]
    H --> F
    F -->|Pass| G[Implementer opens PR and records handoff]
```

| Skill | When to invoke it |
| --- | --- |
| [setup-project](skills/setup-project/SKILL.md) | Run once with `new project` to scaffold a repository or `existing project` to add missing files and routes. |
| [problem-planning](skills/problem-planning/SKILL.md) | Define a product or revise material requirements in the PRD. |
| [technical-discussion](skills/technical-discussion/SKILL.md) | Discuss an architecture decision or a standalone stack choice. Record consequential decisions in ADRs. |
| [sprint-planning](skills/sprint-planning/SKILL.md) | Select one deliverable. Reuse a ready issue, approve one new issue, or prepare a coordinated plan for multiple PRs. |
| [implement-issue](skills/implement-issue/SKILL.md) | Implement a ready issue or coordinate the ready tasks in an active multi-PR plan. |
| [verify-issue](skills/verify-issue/SKILL.md) | Review the exact candidate and base independently. The implementer normally requests this review. You can invoke it in a fresh session for your own change. |

**Existing project.** For a reproducible bug with agreed scope and criteria, ask “Run `implement-issue` for #42.” For a new feature, ask “Use `sprint-planning` to plan filtered CSV export and draft the issue for approval.” Supply GitHub access for the target repository when filing or implementing issues.

**Coordinated work.** The planner preserves active spec and task IDs, issue links, dependencies, and ownership. The implementation coordinator dispatches independently ready tasks. See the [planning guide](skills/sprint-planning/references/coordinated-planning.md) for resuming a legacy plan.

**Review and publication.** Give the [verification handoff](skills/verify-issue/references/verification-handoff.md) to a separate session if direct delegation is unavailable. A changed candidate or base requires a fresh pass. Publishing and merging follow repository permissions. The implementation assignment ends at PR handoff.

## Support and privacy

Report problems or ask questions in [GitHub Issues](https://github.com/ishan15-jpg/praxis/issues). See the [privacy policy](PRIVACY.md) for how Praxis uses project data.

## License

Praxis is released under the [MIT License](LICENSE).
