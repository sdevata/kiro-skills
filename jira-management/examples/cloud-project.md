# Jira Issue Management — Cloud Project (AWS + CodePipeline)

Configuration for a project deployed to AWS with CodePipeline CI/CD.

## CLI Configuration

```yaml
tool: acli
tool_path: /opt/homebrew/bin/acli
project_key: MYAPP
board_id: 7
jira_domain: myteam.atlassian.net
auth: ~/.config/acli/credentials.yaml  # email + API token
```

## Workflow Statuses

```yaml
statuses:
  backlog: "Backlog"
  ready: "To Do"
  active: "In Progress"
  review: "In Review"
  done: "Done"
  blocked: "Blocked"
```

## Automation: Pipeline Task Setup

```bash
#!/bin/bash
# task-setup.sh — Run before development starts
TICKET=$1

# Assign to me
acli jira workitem assign --key "$TICKET" --assignee "@me" --yes

# Find active sprint
BOARD_ID=7
SPRINT_ID=$(acli jira board list-sprints --id $BOARD_ID --state active --json | jq '.[0].id')

# Move to active sprint (Agile REST API)
JIRA_DOMAIN=$(cat ~/.config/acli/config.yaml | grep url | awk '{print $2}')
JIRA_TOKEN=$(cat ~/.config/acli/credentials.yaml | grep token | awk '{print $2}')
JIRA_EMAIL=$(cat ~/.config/acli/credentials.yaml | grep email | awk '{print $2}')

curl -s -X POST "${JIRA_DOMAIN}/rest/agile/1.0/sprint/${SPRINT_ID}/issue" \
  -H "Authorization: Basic $(echo -n "${JIRA_EMAIL}:${JIRA_TOKEN}" | base64)" \
  -H "Content-Type: application/json" \
  -d "{\"issues\": [\"$TICKET\"]}"

# Transition to In Progress
acli jira workitem transition "$TICKET" --status "In Progress"

# Add start comment
acli jira workitem comment create "$TICKET" --body "Development started via automated pipeline"
```

## Automation: Pipeline Task Close (Success)

```bash
#!/bin/bash
# task-close-success.sh — Run after successful verification
TICKET=$1
COMMIT_SHA=$2
REPO_URL=$3
PIPELINE_ID=$4

# Transition to Done
acli jira workitem transition "$TICKET" --status "Done"

# Add completion comment
acli jira workitem comment create "$TICKET" --body "✅ Implementation complete and verified.

Commit: ${REPO_URL}/commit/${COMMIT_SHA}
Pipeline: ${PIPELINE_ID}
Verification: All acceptance criteria confirmed passing."
```

## Automation: Pipeline Task Close (Failure)

```bash
#!/bin/bash
# task-close-failure.sh — Run when verification fails
TICKET=$1
COMMIT_SHA=$2
REPO_URL=$3
FAILURE_DESC=$4

# Create bug
BUG_KEY=$(acli jira workitem create \
  --project "MYAPP" \
  --type "Bug" \
  --summary "Defect: ${FAILURE_DESC}" \
  --description "Found during post-deployment verification of ${TICKET}.
  
Commit: ${REPO_URL}/commit/${COMMIT_SHA}
Related story: ${TICKET}" \
  --label "post-deploy-defect" \
  --json | jq -r '.key')

# Link bug to original
acli jira workitem link --from "$BUG_KEY" --to "$TICKET" --type "is caused by"

# Move original back
acli jira workitem transition "$TICKET" --status "In Progress"
acli jira workitem comment create "$TICKET" --body "⚠️ Verification failed. Bug created: ${BUG_KEY}
Issue: ${FAILURE_DESC}"

# Assign bug
acli jira workitem assign --key "$BUG_KEY" --assignee "@me" --yes
```

## Common JQL for This Project

```sql
-- My active work
assignee = currentUser() AND project = "MYAPP" AND status = "In Progress"

-- Current sprint overview
sprint in openSprints() AND project = "MYAPP" ORDER BY priority DESC

-- Post-deploy bugs
project = "MYAPP" AND labels = "post-deploy-defect" AND status != "Done"

-- Unestimated items in backlog
project = "MYAPP" AND storyPoints is EMPTY AND status = "Backlog" AND issuetype = Story

-- Blocked items
project = "MYAPP" AND status = "Blocked"
```

## CodePipeline Integration Notes

- Commit SHA is captured after `git push` and included in Jira comments
- Pipeline execution ID from `aws codepipeline list-pipeline-executions` is referenced
- Deploy failures trigger bug creation with pipeline error details
- Pipeline success triggers ticket transition to Done
