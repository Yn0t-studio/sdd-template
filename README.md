# sdd-template

Template repository for Spec-Driven Development (SDD) with [Vibe Code](https://docs.mistral.ai/vibe/code). Machine-agnostic: everything lives in the repo, so anyone who clones it gets the same workflow.

## Use this template

1. Click **Use this template → Create a new repository** above, or clone without history: `git clone --depth 1 https://github.com/Yn0t-studio/sdd-template myproject && rm -rf myproject/.git`
2. Open the new repo as a coding session in [Vibe Code](https://docs.mistral.ai/vibe/code) (Desktop, CLI, VS Code extension or Code Web).
3. Start your first feature: `/spec <one-liner>`, then `/plan`, `/tasks`, implement, `/spec-review`.

## The workflow

| Phase | Command | Output |
|---|---|---|
| Specify | `/spec <idea>` | `specs/NNN-feature/spec.md` |
| Plan | `/plan` | `specs/NNN-feature/plan.md` |
| Tasks | `/tasks` | `specs/NNN-feature/tasks.md` |
| Implement | "work through tasks.md" | code, one task at a time |
| Review | `/spec-review NNN` | acceptance-criteria report |

Specs are the single source of truth: no code before an agreed spec, and scope changes go back to the spec first. The rules live in `AGENTS.md` and are advisory, not enforced.

## Layout

```text
sdd-template/
├── AGENTS.md              # workflow rules the agent follows
├── specs/
│   └── _templates/        # spec / plan / tasks templates
└── .vibe/skills/          # /spec, /plan, /tasks, /spec-review skills
```

Skills follow the open [Agent Skills](https://agentskills.io) specification, so other agents can load them too (Vibe also reads `.agents/skills/` if you prefer that location).

## Keeping this template fresh

Evolve it like any repo: branch, PR, merge. Existing projects can add it as a remote and pull or cherry-pick updates.
