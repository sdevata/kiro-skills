# 🔄 Loop Engineering Pipeline — Kiro Skill

A [Kiro CLI](https://kiro.dev) skill that automates the development loop: **Implement → Test → Review → Fix** using AI subagents with automatic feedback loops.

```
┌─────────────┐     ┌──────────┐     ┌──────────────┐
│  implement  │────▶│   test   │────▶│    review    │
└─────────────┘     └──────────┘     └──────────────┘
       ▲                                     │
       │           NEEDS_CHANGES             │
       └─────────────────────────────────────┘
```

The review stage loops back to implement (up to 3 iterations), creating a self-correcting development cycle that produces reviewed, tested code without manual intervention.

## Features

- **7-stage pipeline**: task-setup → implement → test → review → deploy → verify → task-close
- **Self-correcting loop**: Review feeds back to implement automatically
- **Orchestration Decision Record (ORD)**: Structured task classification for context management
- **Multi-task batch mode**: Context compaction between sequential tasks preserves token budget
- **Pipeline variants**: Minimal, PR-based, infrastructure, and full design-phase options
- **Project-agnostic**: Works with any language, framework, or CI/CD system

## Quick Start

### 1. Install the skill

Copy the `.kiro/skills/loop-engineering-pipeline/` directory into your project:

```bash
# Clone this repo
git clone https://github.com/sdevata/kiro-skill-loop-engineering.git

# Copy the skill into your project
cp -r kiro-skill-loop-engineering/.kiro/skills/loop-engineering-pipeline \
      your-project/.kiro/skills/
```

Or add it directly:

```bash
mkdir -p your-project/.kiro/skills/loop-engineering-pipeline
curl -o your-project/.kiro/skills/loop-engineering-pipeline/SKILL.md \
  https://raw.githubusercontent.com/sdevata/kiro-skill-loop-engineering/main/.kiro/skills/loop-engineering-pipeline/SKILL.md
```

### 2. Customize for your project

Edit the stage prompts in `SKILL.md` to include your project-specific context:

- **Project stack** (language, framework, database)
- **Conventions** (architecture patterns, naming, auth)
- **Ticket system** (Jira, Linear, GitHub Issues)
- **CI/CD** (GitHub Actions, GitLab CI, CodePipeline)
- **Verification endpoints** (health checks, base URLs)

See the [`examples/`](./examples/) directory for pre-configured templates.

### 3. Use it

In Kiro CLI, just ask it to implement something:

```
> implement the user registration endpoint
> fix the pagination bug in the /teams API
> refactor the auth middleware to use JWT
```

The pipeline activates automatically for implementation tasks.

## Pipeline Stages

| # | Stage | What it does |
|---|-------|-------------|
| 0 | **task-setup** | Assigns ticket, transitions to "In Progress" |
| 1 | **implement** | Writes code following spec and conventions |
| 2 | **test** | Runs lint, compile, and unit tests |
| 3 | **review** | Reviews for spec compliance, security, quality |
| 4 | **deploy** | Commits, pushes, monitors CI/CD |
| 5 | **verify** | End-to-end verification in deployed environment |
| 6 | **task-close** | Closes ticket or creates bug on failure |

### Loop Behavior

The review → implement loop caps at **3 iterations** by default. If the review still finds Critical/High issues after 3 rounds, the pipeline stops and surfaces the remaining issues to you for manual resolution.

## Orchestration Decision Record (ORD)

Every pipeline run starts with an ORD — a structured classification of the task:

```yaml
Task type:         code
Primary agent:     kiro_default
Token band:        Medium (12K/4K)
Risk level:        LOW
Validation gates:  [build-compiles, tests-pass, lint-clean]
Expected output:   Working API endpoint with tests
Stop condition:    All acceptance criteria met
```

This prevents context overload, enforces quality gates, and gates high-risk deployments behind human approval.

## Batch Mode

For multiple tasks in sequence, the pipeline compacts context between runs:

```
Task 1 → [compact] → Task 2 → [compact] → Task 3
```

Each completed task produces a **Task Completion Summary** (<500 tokens) that carries forward only what the next task needs — file paths modified, patterns established, review lessons learned. Raw implementation details are discarded.

This saves 60-120K tokens across a typical 3-5 task batch.

## Pipeline Variants

| Variant | Stages | Use case |
|---------|--------|----------|
| **Minimal** | implement → test → review → commit | No ticket system, no deploy |
| **PR-based** | task-setup → implement → test → review → create-PR | Pull request workflows |
| **Infrastructure** | plan → review → apply → verify | IaC/Terraform changes |
| **Full + Design** | requirements → design → implement → test → review → deploy → verify → close | Large features |

## Examples

- [`examples/java-spring.md`](./examples/java-spring.md) — Java + Spring Boot + Maven + Jira
- [`examples/node-react.md`](./examples/node-react.md) — Node.js + React + TypeScript + GitHub Issues
- [`examples/python-fastapi.md`](./examples/python-fastapi.md) — Python + FastAPI + pytest + Linear

## Configuration Checklist

Before first use, customize:

- [ ] Project context (language, framework, repo paths)
- [ ] Conventions (architecture, naming, auth, testing)
- [ ] Ticket system (tool, project key, CLI commands)
- [ ] CI/CD (pipeline names, monitoring commands)
- [ ] Verification (health endpoints, base URLs, auth)
- [ ] Risk domains (what's HIGH risk in your project)
- [ ] Review checklist (project-specific quality gates)

## How It Works

1. You describe a task (e.g., "implement user registration")
2. The orchestrating agent produces an ORD
3. The `subagent` tool spawns the pipeline as a DAG of stages
4. Each stage runs as an independent AI agent session
5. The review stage can trigger the loop back to implement
6. Results flow through: deploy → verify → close
7. You get a summary of what was done, committed, and verified

## Requirements

- [Kiro CLI](https://kiro.dev) installed and configured
- A project with build/test commands available
- (Optional) Ticket system CLI (e.g., `acli` for Jira, `gh` for GitHub Issues)
- (Optional) CI/CD pipeline for automated deployment

## License

MIT — see [LICENSE](./LICENSE)
