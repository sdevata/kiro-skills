# Jira Issue Management — Scaled Agile (SAFe) Project

Configuration for a larger project using SAFe-style hierarchy: Initiatives → Epics → Features → Stories.

## CLI Configuration

```yaml
tool: acli
tool_path: /opt/homebrew/bin/acli
project_key: PLATFORM
board_id: 15
jira_domain: enterprise.atlassian.net
auth: OAuth 2.0 (managed by acli config)
```

## Issue Hierarchy

```
Initiative (Strategic theme)
  └── Epic (Program-level feature, multi-PI)
       └── Feature (Team-level capability, fits in one PI)
            └── Story (Sprint-deliverable user value)
                 └── Sub-task (Developer work breakdown)
```

## Workflow Statuses (per level)

```yaml
epic_statuses:
  - Funnel
  - Analyzing
  - Ready
  - Implementing
  - Done

feature_statuses:
  - New
  - Refinement
  - Ready
  - In Progress
  - Done

story_statuses:
  - Backlog
  - Ready for Dev
  - In Progress
  - In Review
  - Done
  - Blocked
```

## Creating Issues at Each Level

### Epic

```bash
acli jira workitem create --project "PLATFORM" --type "Epic" \
  --summary "Multi-tenant Organization Management" \
  --description "## Business Objective
Enable platform customers to manage their organizations with full CRUD, member management, and role-based access.

## Success Metrics
- Organizations can be created in < 30 seconds
- 99.9% uptime on org management APIs
- Support 10,000 orgs with < 200ms response time

## Scope
- Organization CRUD
- Member invitation and removal
- Role and permission management
- Billing association

## Out of Scope
- SSO/SAML (separate epic)
- Organization analytics (Phase 2)" \
  --label "platform-core"
```

### Feature (child of Epic)

```bash
acli jira workitem create --project "PLATFORM" --type "Feature" \
  --summary "Organization CRUD API and UI" \
  --description "## Description
Implement create, read, update, and soft-delete for organizations.

## Acceptance Criteria
- [ ] POST /api/orgs creates an organization
- [ ] GET /api/orgs lists orgs for authenticated user
- [ ] PATCH /api/orgs/{id} updates org fields
- [ ] DELETE /api/orgs/{id} soft-deletes
- [ ] UI: Org settings page with edit form
- [ ] UI: Org list with search and pagination

## Dependencies
- Auth service must support org-scoped tokens (PLATFORM-89)

## Estimated Size: 8 story points (team capacity: 3 sprints)" \
  --epic "PLATFORM-100"
```

### Story (child of Feature)

```bash
acli jira workitem create --project "PLATFORM" --type "Story" \
  --summary "User can create a new organization" \
  --description "As a platform user, I want to create a new organization so that I can manage my team.

## Acceptance Criteria
- [ ] POST /api/orgs with name, slug returns 201
- [ ] Slug is auto-generated if not provided
- [ ] Duplicate slug returns 409
- [ ] Creator is automatically assigned OWNER role
- [ ] Org creation triggers welcome email

## Technical Notes
- Use OrganizationService.create()
- Validate slug format: ^[a-z0-9-]{3,50}$
- Emit OrgCreatedEvent for async processing" \
  --epic "PLATFORM-100" \
  --label "backend,api"
```

## PI Planning Queries

```sql
-- All features in current PI
project = "PLATFORM" AND issuetype = Feature AND fixVersion = "PI-2025.3"

-- Epics without features (need breakdown)
project = "PLATFORM" AND issuetype = Epic AND status = "Analyzing"
  AND NOT issuekey in linkedIssuesOf("issuetype = Feature")

-- Features at risk (in progress but no stories done)
project = "PLATFORM" AND issuetype = Feature AND status = "In Progress"
  AND NOT issuekey in linkedIssuesOf("issuetype = Story AND status = Done")

-- Cross-team dependencies
project = "PLATFORM" AND issuetype in (Feature, Story)
  AND issuekey in linkedIssuesOf("type = 'is blocked by'")
  AND status != Done

-- Velocity tracking: stories done per sprint
project = "PLATFORM" AND issuetype = Story AND status = Done
  AND sprint = "Sprint 24" ORDER BY resolutiondate ASC
```

## Capacity Planning

### Story Point Budget per Sprint

```bash
# Get team velocity (stories completed in last 3 sprints)
acli jira workitem search --project "PLATFORM" \
  --query "issuetype = Story AND status = Done AND sprint in closedSprints() AND updated >= -6w" \
  --json | jq '[.[].fields.storyPoints // 0] | add / 3'
```

### Sprint Loading

```bash
# Check current sprint load vs capacity
SPRINT_POINTS=$(acli jira workitem search --project "PLATFORM" \
  --query "sprint in openSprints() AND issuetype = Story" \
  --json | jq '[.[].fields.storyPoints // 0] | add')

echo "Current sprint load: ${SPRINT_POINTS} points"
```

## Reporting

### Feature Progress Report

```bash
# For each feature, show story completion percentage
acli jira workitem search --project "PLATFORM" \
  --query "issuetype = Feature AND status = 'In Progress'" \
  --json | jq -r '.[] | .key + " " + .fields.summary'

# Then for each feature:
FEATURE_KEY="PLATFORM-101"
TOTAL=$(acli jira workitem search --project "PLATFORM" \
  --query "'Epic Link' = ${FEATURE_KEY} AND issuetype = Story" --json | jq 'length')
DONE=$(acli jira workitem search --project "PLATFORM" \
  --query "'Epic Link' = ${FEATURE_KEY} AND issuetype = Story AND status = Done" --json | jq 'length')
echo "${FEATURE_KEY}: ${DONE}/${TOTAL} stories done"
```

## Labels Convention

```yaml
labels:
  # Team ownership
  - backend
  - frontend
  - platform
  - infra
  - data

  # Priority/urgency
  - quick-win
  - tech-debt
  - security

  # Pipeline automation
  - post-deploy-defect
  - automated
  - needs-design

  # PI tracking
  - pi-2025-3
  - carry-over
```

## Tips for Scaled Projects

1. **Keep epics small enough to close in 1-2 PIs** — split if scope creeps
2. **Features should fit in one PI** — if not, break into smaller features
3. **Stories must be sprint-completable** — split if > 8 points
4. **Link dependencies explicitly** — don't rely on implicit understanding
5. **Update feature status weekly** — based on child story progress
6. **Use labels for cross-cutting concerns** — not just issue type hierarchy
7. **Automate repetitive transitions** — post-deploy, sprint-close, PI-planning
