# Praxis

Praxis bundles eight software development skills for Codex and Claude Code. Use them to set up a repository for coding agents, turn an idea into approved requirements and architecture decisions, plan a sprint or feature, and take GitHub issues through implementation and independent verification.

## Load the plugin

**Claude Code.** From your project directory, start Claude Code with the path to your Praxis checkout.

```sh
claude --plugin-dir /path/to/ishan-skills
```

For example, use `/praxis:setup-project` to set up project conventions.

**Codex.** Add the Praxis checkout to a local marketplace that you use with Codex. Point the catalog entry at this repository's plugin root and use `praxis` as the plugin name. Install Praxis from that marketplace, then ask Codex to use one of the skills below. See the [Codex local marketplace setup guide](https://developers.openai.com/plugins/build/plugins#install-a-local-plugin-manually).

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

## License

Praxis is released under the [MIT License](LICENSE).
