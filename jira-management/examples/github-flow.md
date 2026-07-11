# Jira Issue Management — GitHub Flow Integration

Configuration for a project using GitHub PRs with Jira issue tracking.

## CLI Configuration

```yaml
tool: jira-cli  # or acli
tool_path: jira  # assumes installed globally
project_key: WEBAPP
board_id: auto-detect
jira_domain: mycompany.atlassian.net
auth: API token via JIRA_API_TOKEN env var
```

## Workflow Statuses

```yaml
statuses:
  backlog: "Backlog"
  selected: "Selected for Development"
  active: "In Progress"
  review: "In Review"
  done: "Done"
```

## GitHub + Jira Integration Pattern

### Branch Naming

Include Jira key in branch name for automatic linking:

```bash
git checkout -b feature/WEBAPP-123-add-user-auth
```

### PR Title Format

```
feat(auth): implement OAuth2 login [WEBAPP-123]
```

### Automated Transitions via PR Events

| GitHub Event | Jira Action |
|-------------|-------------|
| Branch created with Jira key | Transition to "In Progress" |
| PR opened | Transition to "In Review" + add PR link comment |
| PR merged | Transition to "Done" + add merge comment |
| PR closed (not merged) | Transition back to "Selected for Development" |

### PR-Based Task Setup

```bash
#!/bin/bash
TICKET=$1
BRANCH="feature/${TICKET}-$(echo "$2" | tr ' ' '-' | tr '[:upper:]' '[:lower:]')"

# Create branch
git checkout -b "$BRANCH"

# Transition Jira
jira issue move "$TICKET" "In Progress"
jira issue assign "$TICKET" $(jira me)

# Add comment with branch reference
jira issue comment add "$TICKET" --body "Development started on branch: \`${BRANCH}\`"
```

### PR-Based Task Close

```bash
#!/bin/bash
TICKET=$1
PR_URL=$2

# Add PR link
jira issue comment add "$TICKET" --body "Pull Request: ${PR_URL}"

# Transition to review
jira issue move "$TICKET" "In Review"
```

### Post-Merge Close

```bash
#!/bin/bash
TICKET=$1
MERGE_SHA=$2
PR_NUMBER=$3
REPO="mycompany/webapp"

# Transition to Done
jira issue move "$TICKET" "Done"

# Add completion comment
jira issue comment add "$TICKET" --body "✅ Merged and deployed.
PR: https://github.com/${REPO}/pull/${PR_NUMBER}
Commit: https://github.com/${REPO}/commit/${MERGE_SHA}"
```

## GitHub Actions Integration

```yaml
# .github/workflows/jira-transition.yml
name: Jira Transition on PR
on:
  pull_request:
    types: [opened, closed]

jobs:
  transition:
    runs-on: ubuntu-latest
    steps:
      - name: Extract Jira Key
        id: jira
        run: |
          KEY=$(echo "${{ github.head_ref }}" | grep -oE '[A-Z]+-[0-9]+' | head -1)
          echo "key=$KEY" >> $GITHUB_OUTPUT

      - name: Transition to Review (PR opened)
        if: github.event.action == 'opened' && steps.jira.outputs.key != ''
        run: |
          curl -X POST "https://${{ secrets.JIRA_DOMAIN }}/rest/api/3/issue/${{ steps.jira.outputs.key }}/transitions" \
            -H "Authorization: Basic ${{ secrets.JIRA_AUTH }}" \
            -H "Content-Type: application/json" \
            -d '{"transition": {"id": "31"}}'  # "In Review" transition ID

      - name: Transition to Done (PR merged)
        if: github.event.pull_request.merged == true && steps.jira.outputs.key != ''
        run: |
          curl -X POST "https://${{ secrets.JIRA_DOMAIN }}/rest/api/3/issue/${{ steps.jira.outputs.key }}/transitions" \
            -H "Authorization: Basic ${{ secrets.JIRA_AUTH }}" \
            -H "Content-Type: application/json" \
            -d '{"transition": {"id": "41"}}'  # "Done" transition ID
```

## Common JQL

```sql
-- PRs awaiting review
project = "WEBAPP" AND status = "In Review"

-- Items with no PR yet (stale In Progress)
project = "WEBAPP" AND status = "In Progress" AND updated <= -3d

-- Recently merged (done this sprint)
project = "WEBAPP" AND status = "Done" AND sprint in openSprints()

-- My items across statuses
project = "WEBAPP" AND assignee = currentUser() AND status != "Done" ORDER BY status ASC
```
