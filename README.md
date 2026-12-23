# Praxis

Praxis bundles eight software development skills for Codex and Claude Code. Use them to set up a repository for coding agents, turn an idea into approved requirements and architecture decisions, plan a sprint or feature, and take GitHub issues through implementation and independent verification.

## Install Praxis

Install Praxis directly from GitHub for Codex or Claude Code. The commands below use the [`v0.1.2` tag](https://github.com/ishan15-jpg/praxis/tree/v0.1.2).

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

## Recommended Workflow

For a new project, start at the top. For an existing project, [choose a starting point](#how-to-follow-the-workflow) based on what the team has already approved. The dashed arrows show how to discuss a technology choice and return to the same design phase.

> [!NOTE]
> The diagram uses `sprint-planning`, the name in `v0.1.2`. If you still use [`v0.1.0`](https://github.com/ishan15-jpg/praxis/tree/v0.1.0), invoke `sprint-planning-condensed` for the same step.

```mermaid
flowchart TD
    A["<b>1. setup-project</b><br/>Set up a new project or add missing<br/>files and links to an existing one."]

    B["<b>2. problem-planning</b><br/>Define the problem, requirements and<br/>scope in docs/PRD.md."]

    C["<b>3. technical-discussion</b><br/>Review high-level and low-level design,<br/>failure scenarios and operations.<br/>Approve the architecture handoff."]

    D["<b>4. technology-discussion</b><br/>Select languages, frameworks and databases.<br/>Document choices in docs/TECH_STACK.md."]

    E["<b>5. sprint-planning</b><br/>Commit to one feature, fix or slice.<br/>Set a goal and checkable milestones."]

    F["<b>6. feature-planning</b><br/>Approve the spec, classify tasks and<br/>file approved GitHub issues."]

    G["<b>7. implement-issue</b><br/>Write tests, implement the issue and<br/>commit the candidate for verification."]

    H["<b>8. verify-issue</b><br/>Independently review the implementation<br/>against requirements and quality checks."]

    I{"Verification<br/>verdict"}

    J["<b>implement-issue resumes</b><br/>Confirm publishing permissions and commits,<br/>open the PR and complete the handoff."]

    K["<b>Resolve the blocker</b><br/>Address the missing prerequisite,<br/>then retry independent verification."]

    subgraph S1["Project Setup"]
        A
    end

    subgraph S2["Requirements and Design"]
        B --> C
        C -.->|Tool choice needed| D
        D -.->|Resume design| C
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
    C -->|Handoff approved| E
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

#### Choose a setup mode

| Argument | What changes |
| --- | --- |
| `new project` | Creates `AGENTS.md`, `.agents/PROJECT_STATE.md`, bundled instructions in `.agents/instructions/` and a starter `README.md`. Skips files that already exist. |
| `existing project` | Adds missing state and instruction files. Creates `AGENTS.md` if absent or adds only missing links, preserving existing routes and content. |

If you omit the mode or supply an invalid one, Praxis asks you to choose before writing files. Setup stops after reporting its changes.

#### Define the product and design

Use `problem-planning` for a new idea or a change in scope. Once you approve the product requirements in `docs/PRD.md`, start `technical-discussion`. The agent frames each decision, compares alternatives against your requirements, asks you to choose and records your decision.

1. **High-level design** — Agree on system boundaries, component responsibilities, data ownership and main user flows.
2. **Low-level design** — Define modules, interfaces, data models, validation and error behavior.
3. **Failure and operations review** — Walk through failures, recovery and how to verify the system's behavior.
4. **Architecture handoff** — Check the design against the PRD, review open questions and explicitly approve the handoff separately from individual decisions.

When a tool choice affects the design, the agent follows `technology-discussion` in the same conversation and then resumes the current phase. You can also invoke it independently. For example, use `technical-discussion` to decide which component owns the data and `technology-discussion` to compare databases for its access patterns.

#### Plan and deliver work

Configure GitHub access for the target repository before working with issues or pull requests.

- **Starting a sprint?** Use `sprint-planning` to commit to one feature, bug fix or demonstrable slice. Agree on how to verify each milestone and defer the remaining work.
- **Ready to break down a commitment?** Use `feature-planning`. Approve the spec first. A separate agent classifies each task as **Agent-only**, **Human approval** or **Minimal human intervention**. Review and approve the task plan and proposed issues, including their triage categories, before filing.
- **Already have a ready issue?** Ask Praxis to “Run `implement-issue` for #42” or “Use `implement-issue` to coordinate ready issues for the active feature.” The coordinator checks dependencies and ownership before assigning independent work in parallel.

Existing roadmaps stay at their documented location. New roadmaps default to `docs/ROADMAP.md`. When you resume an active feature from the old root-level `feature/` directory, feature planning carries its IDs, issue links and handoff into `docs/feature/` after spec approval. The original files remain in place.

> [!IMPORTANT]
> An independent agent must run `verify-issue` before PR submission. If the implementer cannot delegate, give the [verification handoff](skills/verify-issue/references/verification-handoff.md) completed by the implementer to a separate agent session. A **Pass** applies only to the exact candidate and base commits checked. If either changes, repeat verification. Publishing and merging still follow repository permissions.

## Skills

| Skill | What it does |
| --- | --- |
| [`setup-project`](skills/setup-project/SKILL.md) | Set up agent instructions and shared state using `new project` or `existing project`. |
| [`problem-planning`](skills/problem-planning/SKILL.md) | Save approved requirements, user stories and acceptance criteria in `docs/PRD.md`. |
| [`technical-discussion`](skills/technical-discussion/SKILL.md) | Record the design in `docs/ARCHITECTURE.md` and consequential decisions in architecture decision records (ADRs) under `docs/adr/`. |
| [`technology-discussion`](skills/technology-discussion/SKILL.md) | Compare tools, capture choices in `docs/TECH_STACK.md` and link relevant ADRs. |
| [`sprint-planning`](skills/sprint-planning/SKILL.md) | Save the approved goal, commitment, milestones and deferred work in the roadmap, defaulting to `docs/ROADMAP.md`. |
| [`feature-planning`](skills/feature-planning/SKILL.md) | Save `SPEC.md` and `TASK.md` in `docs/feature/`, file approved issues and report dependencies. |
| [`implement-issue`](skills/implement-issue/SKILL.md) | Implement one issue per branch, worktree and PR. Record the handoff in shared project state. |
| [`verify-issue`](skills/verify-issue/SKILL.md) | Check the diff, acceptance criteria and regressions in isolation. Return **Pass**, **Fail** or **Blocked** with evidence. |

## Support and privacy

Report problems or ask questions in [GitHub Issues](https://github.com/ishan15-jpg/praxis/issues). See the [privacy policy](PRIVACY.md) for how Praxis uses project data.

## License

Praxis is released under the [MIT License](LICENSE).
