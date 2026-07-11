# 🎫 Jira Issue Management — Kiro Skill

A [Kiro CLI](https://kiro.dev) skill that provides AI agents with structured guidance for managing Jira issues — creating, searching, updating, transitioning, and linking work items consistently.

```
Create → Assign → Sprint → Transition → Comment → Close
```

## Why This Skill?

Without structured Jira guidance, AI agents:
- Create issues with vague summaries and missing fields
- Don't follow your project's workflow statuses
- Miss linking related issues for traceability
- Forget to add comments when transitioning
- Can't automate sprint management operations

This skill ensures every Jira operation follows your project's conventions.

## Features

- **Issue creation templates**: Stories, bugs, tasks with proper formatting
- **Transition workflows**: Standard and custom status flows
- **JQL quick reference**: Common queries for search operations
- **Sprint management**: Assign, move to sprint, track velocity
- **Bulk operations**: Safe patterns for mass updates
- **Automation patterns**: Post-deploy updates, bug creation, sprint setup
- **Pipeline integration**: Works as task-setup/task-close in loop engineering pipelines
- **REST API fallbacks**: For operations CLI doesn't cover

## Quick Start

### 1. Install the skill

```bash
# Clone this repo
git clone https://github.com/sdevata/kiro-skill-jira-management.git

# Copy into your project
cp -r kiro-skill-jira-management/.kiro/skills/jira-issue-management \
      your-project/.kiro/skills/
```

### 2. Configure for your project

Edit the SKILL.md CLI configuration section:

```yaml
tool: acli                              # or jira-cli, atlas-cli, curl
tool_path: /opt/homebrew/bin/acli       # path to your CLI
project_key: MYPROJECT                  # your Jira project key
board_id: 42                            # your board ID
jira_domain: your-team.atlassian.net    # your instance
```

### 3. Use it

The agent automatically uses this skill when you mention Jira operations:

```
> create a story for user authentication
> move MYPROJECT-42 to In Progress
> find all unassigned bugs in the current sprint
> close MYPROJECT-99 with a summary of what was done
```

## What It Covers

### Issue Lifecycle

| Operation | What the agent does |
|-----------|-------------------|
| **Create** | Proper type, formatted summary, structured description |
| **Assign** | Assign to user, move to active sprint |
| **Transition** | Change status with explanatory comment |
| **Comment** | Add context (commits, blockers, progress) |
| **Link** | Connect related/blocking/caused-by issues |
| **Close** | Resolution comment, verification summary |
| **Bug from failure** | Auto-create linked bug on verification failure |

### Templates Included

- **Story**: As a [role], I want [capability]... with acceptance criteria
- **Bug**: Steps to reproduce, expected/actual, environment
- **Task**: Objective, approach, done-when checklist

### JQL Patterns

```sql
-- My open work
assignee = currentUser() AND status != Done

-- Current sprint bugs
sprint in openSprints() AND issuetype = Bug

-- Unestimated stories
storyPoints is EMPTY AND issuetype = Story

-- Recently updated
updated >= -7d ORDER BY updated DESC
```

## Pipeline Integration

This skill powers the `task-setup` and `task-close` stages in the [loop-engineering-pipeline](https://github.com/sdevata/kiro-skill-loop-engineering):

```
┌──────────────┐                                            ┌──────────────┐
│  task-setup  │  ← Assign, sprint, "In Progress"          │  task-close  │  ← "Done" or create Bug
└──────────────┘                                            └──────────────┘
       │                                                           ▲
       ▼                                                           │
   implement → test → review → deploy → verify ────────────────────┘
```

### Automated Workflow

1. **task-setup**: Assigns ticket → moves to sprint → transitions to "In Progress" → adds start comment
2. **deploy**: Adds commit URL as comment
3. **task-close (success)**: Transitions to "Done" → adds verification summary
4. **task-close (failure)**: Creates linked Bug → transitions original back to "In Progress"

## Companion Skills

| Skill | Relationship |
|-------|-------------|
| [kiro-skill-loop-engineering](https://github.com/sdevata/kiro-skill-loop-engineering) | Jira provides task-setup and task-close stages |
| [kiro-skill-harness-engineering](https://github.com/sdevata/kiro-skill-harness-engineering) | HDR can reference Jira ticket for ORD extraction |

## Examples

- [`examples/cloud-project.md`](./examples/cloud-project.md) — AWS-deployed project with CodePipeline integration
- [`examples/github-flow.md`](./examples/github-flow.md) — GitHub-based workflow with PR references
- [`examples/scaled-agile.md`](./examples/scaled-agile.md) — SAFe/scaled project with epics, features, stories

## Configuration Checklist

- [ ] CLI tool and path configured
- [ ] Project key set
- [ ] Board ID identified
- [ ] Jira domain URL
- [ ] Authentication method (API token, OAuth, CLI config)
- [ ] Workflow statuses mapped (your project's To Do → Done flow)
- [ ] Issue types confirmed (available in your project)
- [ ] Custom fields documented (if any)

## License

MIT — see [LICENSE](./LICENSE)
