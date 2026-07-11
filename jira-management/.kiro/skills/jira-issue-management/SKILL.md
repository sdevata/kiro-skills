---
name: jira-issue-management
description: Guide for managing Jira issues. Use when creating, updating, searching, or transitioning Jira issues, epics, stories, tasks, and bugs.
---

# Jira Issue Management

## Purpose

Provide AI agents with structured guidance for managing Jira issues — creating, searching, updating, transitioning, and linking work items. This skill ensures consistent issue management across automated pipelines and manual agent interactions.

---

## CLI Tool Configuration

Configure your Jira CLI tool for automated operations:

```yaml
# Configuration (customize per project)
tool: <acli | jira-cli | atlas-cli | curl>
tool_path: <e.g., /opt/homebrew/bin/acli>
project_key: <YOUR_PROJECT_KEY>
board_id: <your board ID or "auto-detect">
jira_domain: <your-domain.atlassian.net>
```

### Common CLI Commands

```bash
# Create a story
<TOOL> jira workitem create --project "<PROJECT_KEY>" --type "Story" \
  --summary "User can view profile" \
  --description "As a user, I want to view my profile"

# Create a bug
<TOOL> jira workitem create --project "<PROJECT_KEY>" --type "Bug" \
  --summary "Login fails with 500" \
  --description "Steps to reproduce..."

# Search issues
<TOOL> jira workitem search --project "<PROJECT_KEY>" --query "status = 'To Do'"

# View a specific issue
<TOOL> jira workitem view <PROJECT_KEY>-123

# Transition an issue
<TOOL> jira workitem transition <PROJECT_KEY>-123 --status "In Progress"

# Add a comment
<TOOL> jira workitem comment create <PROJECT_KEY>-123 --body "Started implementation"

# Edit an issue
<TOOL> jira workitem edit <PROJECT_KEY>-123 --summary "New summary"

# Assign an issue
<TOOL> jira workitem assign --key "<PROJECT_KEY>-123" --assignee "@me" --yes

# List sprints
<TOOL> jira board list-sprints --id <BOARD_ID> --state active --json
```

### Best Practices for CLI Usage

- Always use `--json` flag for programmatic output when parsing results
- Pipe JSON output to `jq` for processing:
  ```bash
  <TOOL> jira workitem search --project "<PROJECT_KEY>" --query "status = 'To Do'" --json | jq '.[].key'
  ```
- For long descriptions, use `--description-file` to read from a markdown file
- Always verify ticket exists before attempting transitions or updates

---

## Issue Types

| Type | Purpose | Use when |
|------|---------|----------|
| **Epic** | Large feature or initiative containing multiple stories | Multi-sprint feature work |
| **Story** | User-facing functionality deliverable in a sprint | End-user value delivery |
| **Task** | Technical work item not directly user-facing | Infra, tooling, refactoring |
| **Bug** | Defect in existing functionality | Something is broken |
| **Sub-task** | Breakdown of a story or task | Splitting work within a story |

---

## Required and Optional Fields

### Required Fields (typical)

| Field | Description | Example |
|-------|-------------|---------|
| `project` | Project key | `MYPROJECT` |
| `issuetype` | Issue type | `Story`, `Bug`, `Task` |
| `summary` | Concise title (under 80 chars) | `User can reset password via email` |
| `description` | Detailed context | Acceptance criteria, repro steps |

### Optional Fields

| Field | Description |
|-------|-------------|
| `priority` | Highest, High, Medium, Low, Lowest |
| `assignee` | Username or account ID |
| `labels` | Categorization tags (comma-separated) |
| `components` | Project components affected |
| `fixVersion` | Target release version |
| `sprint` | Sprint name or ID |
| `storyPoints` | Effort estimate |
| `epic` | Parent epic link |

---

## Writing Good Issues

### Summaries

| Type | Pattern | Example |
|------|---------|---------|
| Task | Start with a verb | "Implement user authentication" |
| Story | Describe the outcome | "User can reset password via email" |
| Bug | Be specific about failure | "Login fails with 500 when email contains '+'" |

### Description Templates

**Story:**
```markdown
As a [role], I want [capability] so that [benefit].

## Acceptance Criteria
- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Criterion 3

## Technical Notes
- Implementation approach or constraints
```

**Bug:**
```markdown
## Steps to Reproduce
1. Step 1
2. Step 2
3. Step 3

## Expected Behavior
What should happen

## Actual Behavior
What happens instead

## Environment
- Browser/OS/version
- API version / deployment
- Relevant config
```

**Task:**
```markdown
## Objective
What needs to be done and why

## Approach
- Step 1
- Step 2

## Done When
- [ ] Deliverable 1
- [ ] Deliverable 2
```

---

## Issue Transitions

### Standard Workflow

```
To Do → In Progress → In Review → Done
                  ↘ Blocked (with blocker comment)
```

### Transition Rules

- Always add a comment when transitioning to explain the status change
- Move to `Blocked` with a comment explaining what's blocking and linking the blocker issue
- When closing, add a resolution comment summarizing what was done
- Don't reopen closed issues — create new ones referencing the original

### Pipeline Integration

When used with the loop-engineering-pipeline skill:

| Pipeline Stage | Jira Action |
|----------------|-------------|
| **task-setup** | Assign → move to sprint → transition to "In Progress" → add start comment |
| **deploy** | Add commit URL as comment |
| **verify (pass)** | Transition to "Done" → add verification summary comment |
| **verify (fail)** | Create linked Bug → transition original back to "In Progress" |

---

## Issue Linking

| Link Type | Meaning | Use when |
|-----------|---------|----------|
| `blocks` | This issue blocks another | Dependency chain |
| `is blocked by` | This is blocked by another | Waiting on prerequisite |
| `relates to` | Related but not dependent | Context/awareness |
| `is part of` | Child of epic or parent | Hierarchy |
| `duplicates` | Duplicate of another | Closing as dup |
| `is caused by` | Bug caused by a story/task | Post-deploy defects |

---

## JQL Quick Reference

### Common Queries

```sql
-- Open issues assigned to me
assignee = currentUser() AND status != Done

-- Sprint backlog
sprint = "Sprint 1" AND status = "To Do"

-- Unresolved bugs
issuetype = Bug AND resolution = Unresolved

-- Epic's children
"Epic Link" = PROJ-123

-- Recently updated
updated >= -7d ORDER BY updated DESC

-- High priority unassigned
priority in (Highest, High) AND assignee is EMPTY

-- Current sprint items
sprint in openSprints() AND project = "<PROJECT_KEY>"

-- Items without estimates
project = "<PROJECT_KEY>" AND storyPoints is EMPTY AND issuetype = Story
```

### Useful Operators

| Operator | Purpose | Example |
|----------|---------|---------|
| `=`, `!=` | Exact match | `status = "Done"` |
| `in`, `not in` | Multiple values | `priority in (High, Highest)` |
| `~` | Contains text | `summary ~ "authentication"` |
| `>=`, `<=` | Date/number comparison | `updated >= -7d` |
| `is EMPTY` | Null check | `assignee is EMPTY` |
| `was`, `changed` | Historical state | `status was "In Progress"` |

---

## Sprint Management

### Finding the Active Sprint

```bash
# Find board ID
<TOOL> jira board search --json | jq '.[] | select(.name | contains("<PROJECT_KEY>")) | .id'

# List active sprints
<TOOL> jira board list-sprints --id <BOARD_ID> --state active --json

# Move issue to sprint
curl -s -X POST "https://<DOMAIN>/rest/agile/1.0/sprint/<SPRINT_ID>/issue" \
  -H "Authorization: Basic <AUTH>" \
  -H "Content-Type: application/json" \
  -d '{"issues": ["<PROJECT_KEY>-123"]}'
```

### Sprint Workflow

1. **Sprint Planning**: Move prioritized stories from backlog to sprint
2. **Daily**: Update issue status, add blocker comments
3. **Sprint Close**: Transition completed work to Done, move incomplete to next sprint

---

## Bulk Operations

### When to Use
- Reassigning issues during team changes
- Moving issues between sprints
- Updating labels or components across multiple issues
- Closing stale issues

### Safety Rules
- Always preview bulk changes before applying
- Confirm the JQL filter returns ONLY intended issues
- Avoid bulk-deleting — close or archive instead
- Log bulk operations with a comment explaining why

---

## REST API Patterns

For direct API access when CLI doesn't support an operation:

```bash
# Create Issue
POST /rest/api/3/issue
Body: { "fields": { "project": {"key": "<KEY>"}, "issuetype": {"name": "Story"}, "summary": "..." } }

# Search (JQL)
POST /rest/api/3/search
Body: { "jql": "project = <KEY> AND status = 'To Do'", "maxResults": 50 }

# Transition Issue
POST /rest/api/3/issue/{issueKey}/transitions
Body: { "transition": { "id": "<TRANSITION_ID>" } }

# Add Comment
POST /rest/api/3/issue/{issueKey}/comment
Body: { "body": { "type": "doc", "version": 1, "content": [{"type": "paragraph", "content": [{"type": "text", "text": "Comment text"}]}] } }

# Update Fields
PUT /rest/api/3/issue/{issueKey}
Body: { "fields": { "summary": "Updated summary", "labels": ["label1", "label2"] } }
```

---

## Automation Patterns

### Post-Deploy Ticket Update

When a deployment succeeds, update the ticket automatically:

```bash
# Add commit reference
<TOOL> jira workitem comment create <KEY> --body "✅ Deployed to dev.
Commit: https://github.com/<org>/<repo>/commit/<SHA>
Pipeline: <PIPELINE_ID>"

# Transition to Done
<TOOL> jira workitem transition <KEY> --status "Done"
```

### Bug Creation on Verification Failure

When post-deploy verification fails:

```bash
# Create linked bug
<TOOL> jira workitem create --project "<PROJECT_KEY>" --type "Bug" \
  --summary "Defect: <what failed>" \
  --description "Found during post-deployment verification of <ORIGINAL_KEY>.
Expected: <expected>
Actual: <actual>
Commit: <URL>" \
  --label "post-deploy-defect"

# Link to original
<TOOL> jira workitem link --from "<BUG_KEY>" --to "<ORIGINAL_KEY>" --type "is caused by"

# Move original back to In Progress
<TOOL> jira workitem transition <ORIGINAL_KEY> --status "In Progress"
<TOOL> jira workitem comment create <ORIGINAL_KEY> --body "⚠️ Verification failed. Bug created: <BUG_KEY>"
```

### Sprint Setup Automation

```bash
# Assign to current user
<TOOL> jira workitem assign --key "<KEY>" --assignee "@me" --yes

# Find active sprint
SPRINT_ID=$(<TOOL> jira board list-sprints --id <BOARD_ID> --state active --json | jq '.[0].id')

# Move to active sprint
curl -s -X POST "https://<DOMAIN>/rest/agile/1.0/sprint/${SPRINT_ID}/issue" \
  -H "Authorization: Basic <AUTH>" \
  -H "Content-Type: application/json" \
  -d "{\"issues\": [\"<KEY>\"]}"

# Transition to In Progress
<TOOL> jira workitem transition <KEY> --status "In Progress"

# Add start comment
<TOOL> jira workitem comment create <KEY> --body "Development started via automated pipeline"
```

---

## Configuration Checklist

Before using this skill, configure:

- [ ] **CLI tool**: Which Jira CLI to use and its path
- [ ] **Project key**: Your Jira project identifier
- [ ] **Board ID**: For sprint operations
- [ ] **Jira domain**: Your Atlassian instance URL
- [ ] **Auth method**: API token, OAuth, or CLI config
- [ ] **Workflow statuses**: Map your project's status names (To Do, In Progress, Done, etc.)
- [ ] **Issue types**: Confirm available types in your project
- [ ] **Custom fields**: Document any project-specific custom fields

---

## Integration with Other Skills

### With loop-engineering-pipeline

The Jira skill provides the `task-setup` and `task-close` stages:
- **task-setup**: Assigns, sprints, transitions to active, adds start comment
- **task-close**: Closes on success, creates bug on failure, adds commit references

### With harness-engineering

The HDR can include a Jira ticket key. When present:
- The harness extracts the ORD from the ticket description (if defined there)
- Validation gates can include "ticket-updated" as a completion gate
- Memory updates reference the ticket for traceability
