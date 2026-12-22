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

## Recommended Workflow

Praxis provides a structured workflow for taking a project from an initial idea to a verified pull request. Each skill builds on the decisions and artifacts produced by the preceding steps.

Follow the workflow below when starting a new project.

> [!NOTE]
> The diagram uses `sprint-planning`, the name on `main`. If you installed the [`v0.1.0` release](https://github.com/ishan15-jpg/praxis/tree/v0.1.0) using the commands above, use `sprint-planning-condensed` for the same step.

```mermaid
flowchart TD
    A["<b>1. setup-project</b><br/>Initialize repository conventions,<br/>agent instructions and shared project state."]

    B["<b>2. problem-planning</b><br/>Define the problem, requirements and<br/>scope in docs/PRD.md."]

    C["<b>3. technical-discussion</b><br/>Evaluate architecture options and<br/>document design decisions and trade-offs."]

    D["<b>4. technology-discussion</b><br/>Select languages, frameworks and databases.<br/>Document choices in docs/TECH_STACK.md."]

    E["<b>5. sprint-planning</b><br/>Define sprint goals, deliverables and<br/>milestones in ROADMAP.md."]

    F["<b>6. feature-planning</b><br/>Break down features into specifications,<br/>reviewable tasks and GitHub issues."]

    G["<b>7. implement-issue</b><br/>Implement an approved GitHub issue,<br/>run checks and prepare a candidate commit."]

    H["<b>8. verify-issue</b><br/>Independently review the implementation<br/>against requirements and quality checks."]

    I{"Verification<br/>verdict"}

    J["<b>Submit Pull Request</b><br/>Open the PR and complete the handoff."]

    K["<b>Resolve the blocker</b><br/>Address the missing prerequisite,<br/>then retry independent verification."]

    subgraph S1["Project Setup"]
        A
    end

    subgraph S2["Requirements and Design"]
        B --> C --> D
    end

    subgraph S3["Planning"]
        E --> F
    end

    subgraph S4["Implementation and Verification"]
        G --> H --> I
        I -->|Fail| G
        I -->|Blocked| K --> H
        I -->|Pass| J
    end

    A --> B
    D --> E
    F --> G

    classDef setup fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef design fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    classDef planning fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef execution fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef decision fill:#FFEDD5,stroke:#EA580C,color:#7C2D12
    classDef complete fill:#CCFBF1,stroke:#0D9488,color:#134E4A

    class A setup
    class B,C,D design
    class E,F planning
    class G,H execution
    class I decision
    class J complete
    class K decision
```

### How to follow the workflow

- **New projects** — Start with `setup-project` and follow the workflow sequentially.
- **Existing projects** — Start from the earliest applicable skill, provided its prerequisites are satisfied.
- **New features** — Revisit `problem-planning` when introducing new requirements or changing existing scope.
- **Subsequent sprints** — Resume from `sprint-planning` and repeat the planning and implementation cycle.
- **Individual issues** — Invoke `implement-issue` directly when an approved, implementation-ready GitHub issue already exists.

> [!IMPORTANT]
> `verify-issue` runs in an independent agent session. The implementing agent must obtain a passing verification verdict for the candidate commit before submitting a pull request. Failed checks require corrections and fresh verification. Blocked checks must be resolved before proceeding.

## Skills

| Skill | What it does |
| --- | --- |
| `setup-project` | Set up `AGENTS.md`, shared project state, and issue-work conventions in a new or existing repository. |
| `problem-planning` | Define an idea or feature and capture approved requirements in `docs/PRD.md`. |
| `technical-discussion` | Compare architecture options and document decisions and trade-offs. |
| `technology-discussion` | Choose languages, frameworks, and databases, and record the decisions in `docs/TECH_STACK.md` and ADRs as needed. |
| `sprint-planning` | Agree on a sprint goal and milestones for a feature or bug fix, then record the plan in `ROADMAP.md`. |
| `feature-planning` | Turn an agreed sprint commitment into a spec, reviewable tasks, and approved GitHub issues. |
| `implement-issue` | Implement a GitHub issue through pull request and handoff, or coordinate ready issues for an active feature. |
| `verify-issue` | Independently check an issue's candidate commit before opening a pull request. |

Run the skills from the repository you want to work on. For workflows that read or update GitHub issues and pull requests, configure GitHub access for that repository.

## Support and privacy

Report problems or ask questions in [GitHub Issues](https://github.com/ishan15-jpg/praxis/issues). See the [privacy policy](PRIVACY.md) for how Praxis uses project data.

## License

Praxis is released under the [MIT License](LICENSE).
