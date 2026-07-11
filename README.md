# Kiro Skills Collection

A curated collection of [Kiro](https://kiro.dev) skills for AI-assisted software engineering workflows. Each skill provides structured instructions that guide Kiro agents through complex, repeatable tasks.

## Skills

| Skill | Description |
|-------|-------------|
| [aws-security-posture](./aws-security-posture/) | Assess AWS infrastructure security by reviewing CDK or Terraform files. Reports vulnerabilities with severity ratings and actionable fixes. |
| [codebase-documentation](./codebase-documentation/) | Reverse-engineer a repository into professional technical documentation with C4 diagrams, API docs, database schemas, and security analysis. |
| [loop-engineering](./loop-engineering/) | Automated development pipeline that chains Implement, Test, Review, and Fix in a self-correcting loop using subagents. |
| [jira-management](./jira-management/) | Structured Jira issue management — creation, transitions, sprint operations, and pipeline integration. |
| [harness-engineering](./harness-engineering/) | Controls agent behavior before execution — managing context loading, token budgets, task routing, and approval gates. |

## How Skills Work

A Kiro skill is a markdown file (`SKILL.md`) placed in `.kiro/skills/<skill-name>/` that provides domain-specific instructions to the Kiro agent. When activated, the skill guides the agent's behavior for a particular task type.

```
.kiro/
  skills/
    <skill-name>/
      SKILL.md
```

## Installation

### Global (available in all projects)

```bash
cp -r <skill-name>/.kiro/skills/<skill-name> ~/.kiro/skills/
```

### Workspace-level (available in one project)

```bash
cp -r <skill-name>/.kiro/skills/<skill-name> <your-project>/.kiro/skills/
```

### Install all skills globally

```bash
for skill in aws-security-posture codebase-documentation loop-engineering jira-management harness-engineering; do
  cp -r "$skill/.kiro/skills/"* ~/.kiro/skills/
done
```

## Skill Relationships

The skills are designed to work independently or together:

```
                    ┌─────────────────────┐
                    │  harness-engineering │  ← Control plane: budgets, routing, gates
                    └──────────┬──────────┘
                               │
                    ┌──────────▼──────────┐
                    │  loop-engineering    │  ← Execution plane: implement/test/review
                    └──┬───────────────┬──┘
                       │               │
          ┌────────────▼───┐    ┌──────▼─────────────┐
          │ jira-management │    │ aws-security-posture│
          └────────────────┘    └────────────────────┘
          task-setup/close       security gate in review

                    ┌─────────────────────────┐
                    │  codebase-documentation  │  ← Standalone or post-implementation
                    └─────────────────────────┘
```

- **harness-engineering** provides the Harness Decision Record (HDR) that controls how loop-engineering executes each stage.
- **loop-engineering** uses jira-management for task-setup/task-close stages and can invoke aws-security-posture as a review gate.
- **jira-management** handles ticket lifecycle automation for any pipeline.
- **aws-security-posture** can run standalone or as a CI/CD gate within a pipeline.
- **codebase-documentation** operates independently to document any codebase on demand.

## Contributing

To add a new skill:

1. Create a directory at the repo root: `<skill-name>/`
2. Add the skill file at `<skill-name>/.kiro/skills/<skill-name>/SKILL.md`
3. Include a `README.md` at `<skill-name>/README.md`
4. Add an entry to the table in this README

### Skill Structure Convention

```
<skill-name>/
  .kiro/
    skills/
      <skill-name>/
        SKILL.md          # The skill definition (required)
  README.md               # Usage documentation (required)
  LICENSE                  # License file (optional)
  examples/               # Configuration examples (optional)
```

## License

Individual skills may have their own licenses. See each skill directory for details.
