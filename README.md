# Praxis

Praxis bundles eight software development skills for Codex and Claude Code. Use them to set up a repository for coding agents, turn an idea into approved requirements and architecture decisions, plan a sprint or feature, and take GitHub issues through implementation and independent verification.

## Install Praxis

Install Praxis directly from GitHub for Codex or Claude Code. The commands below use the [`v0.1.0` tag](https://github.com/ishan15-jpg/praxis/tree/v0.1.0).

### Codex

#### User scope

Run these commands once to use Praxis across your local projects.

```sh
codex plugin marketplace add ishan15-jpg/praxis --ref v0.1.0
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

Ask Codex to use one of the skills below, for example, “Use the Praxis `setup-project` skill to set up this repository.”

### Claude Code

Register the marketplace once, then choose an install scope.

```sh
claude plugin marketplace add ishan15-jpg/praxis@v0.1.0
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

Use `/praxis:setup-project` to set up project conventions, or select another Praxis skill from the command menu.

## Skills

| Skill | What it does |
| --- | --- |
| `setup-project` | Set up `AGENTS.md`, shared project state, and issue-work conventions in a new or existing repository. |
| `problem-planning` | Define an idea or feature and capture approved requirements in `docs/PRD.md`. |
| `technical-discussion` | Compare architecture options and document decisions and trade-offs. |
| `technology-discussion` | Choose languages, frameworks, and databases, and record the decisions in `docs/TECH_STACK.md` and ADRs as needed. |
| `sprint-planning-condensed` | Agree on a sprint goal and milestones for a feature or bug fix, then record the plan in `ROADMAP.md`. |
| `feature-planning` | Turn an agreed sprint commitment into a spec, reviewable tasks, and approved GitHub issues. |
| `implement-issue` | Implement a GitHub issue through pull request and handoff, or coordinate ready issues for an active feature. |
| `verify-issue` | Independently check an issue's candidate commit before opening a pull request. |

Run the skills from the repository you want to work on. For workflows that read or update GitHub issues and pull requests, configure GitHub access for that repository.

## Support and privacy

Report problems or ask questions in [GitHub Issues](https://github.com/ishan15-jpg/praxis/issues). See the [privacy policy](PRIVACY.md) for how Praxis uses project data.

## License

Praxis is released under the [MIT License](LICENSE).
