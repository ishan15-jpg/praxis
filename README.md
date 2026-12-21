# Praxis

Praxis bundles eight software development skills for Codex and Claude Code. Use them to set up a repository for coding agents, turn an idea into approved requirements and architecture decisions, plan a sprint or feature, and take GitHub issues through implementation and independent verification.

## Install Praxis

Install Praxis once per machine for the coding agent you use. Then start a new session in any project you want to work on.

### Codex

```sh
codex plugin marketplace add ishan15-jpg/praxis
codex plugin add praxis@ishan-praxis
```

Ask Codex to use one of the skills below, for example, “Use the Praxis `setup-project` skill to set up this repository.”

### Claude Code

```sh
claude plugin marketplace add ishan15-jpg/praxis
claude plugin install praxis@ishan-praxis --scope user
```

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
