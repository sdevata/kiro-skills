---
name: loop-engineering-pipeline
description: Automated development pipeline that chains Implement → Test → Review → Fix in a loop. Use this for any feature implementation, bug fix, or refactoring task to ensure code quality before committing.
---

# Loop Engineering Pipeline

## Purpose

Automatically run the development loop: **Implement → Test → Review → Fix** using Kiro CLI subagents. The Review stage loops back to Implement if changes are needed, capping at 3 iterations to prevent infinite loops.

This is a project-agnostic pipeline. Configure it by providing your project context in the stage prompts or via a companion `pipeline.config.yaml` file in this skill directory.

---

## Orchestration Decision Record (ORD) — Required Before Every Run

Before invoking the pipeline, the orchestrating agent MUST produce an Orchestration Decision Record:

```
Task type:           <requirement | architecture | code | test | review | docs | release>
Primary agent:       <agent name/role>
Supporting agents:   <additional agents, or "none">
Context pack:        <named context pack relevant to the task>
Context tier:        <T0-T5 — how much context the task requires>
Token band:          <Small (4K/2K) | Medium (12K/4K) | Large (32K/8K)>
Risk level:          <LOW | MEDIUM | HIGH | CRITICAL>
Approval required:   <Yes | No>
Validation gates:    <list of checks required before completion>
Expected output:     <what the run should produce>
Stop condition:      <when to stop>
```

**Enforcement rules:**
1. If the ticket/task description contains an ORD, use it as-is.
2. If no ORD is present, classify the task and determine appropriate context scope before loading files.
3. The implement stage must respect the token band — do NOT load more context than the band allows.
4. The review stage must verify the ORD's validation gates are satisfied.
5. Risk level HIGH or CRITICAL requires human approval before the deploy stage runs.
6. Sensitive domains (auth, RBAC, tenant isolation, payments, PII): risk is at least HIGH.

---

## When to Use

Invoke this pipeline for:
- Implementing a new feature or API endpoint
- Fixing a bug
- Refactoring code
- Adding a new module or component
- Any code change that should be reviewed before commit

## When NOT to Use

- Config-only changes (env files, CI tweaks)
- Documentation-only changes
- Quick one-line fixes where review adds no value
- Infrastructure/cloud operations (use a plan → apply → verify pipeline instead)

---

## Pipeline Structure

```
┌──────────────┐     ┌─────────────┐     ┌──────────┐     ┌──────────────┐     ┌──────────┐     ┌──────────────┐
│  task-setup  │────▶│  implement  │────▶│   test   │────▶│    review    │────▶│  deploy  │────▶│    verify    │
└──────────────┘     └─────────────┘     └──────────┘     └──────────────┘     └──────────┘     └──────────────┘
                            ▲                                     │                                     │
                            │         (NEEDS_CHANGES)             │                                     │
                            └─────────────────────────────────────┘                                     │
                                                                                                        ▼
                                                                                                ┌──────────────┐
                                                                                                │  task-close  │
                                                                                                └──────────────┘
```

| Stage | Responsibility |
|-------|---------------|
| **task-setup** | Assigns ticket, transitions to "In Progress", prepares sprint context |
| **implement** | Writes code based on the task description and spec |
| **test** | Runs build, lint, and tests — reports errors without fixing |
| **review** | Reviews changes against conventions and quality standards |
| **deploy** | Commits, pushes, monitors CI/CD pipeline |
| **verify** | End-to-end verification of the deployed feature |
| **task-close** | Updates ticket tracker — closes on success, creates bug on failure |

### Loop Behavior

- If `review` outputs `NEEDS_CHANGES`, control returns to `implement` with review feedback
- Maximum iterations: 3 (configurable via `max_iterations`)
- If max iterations exhausted without approval, surface remaining issues to the user

---

## Subagent Invocation Template

When the user asks to implement something, invoke the pipeline like this:

```javascript
subagent({
  task: "<user's task description>",
  stages: [
    {
      name: "task-setup",
      role: "kiro_default",
      prompt_template: `You are a Task Management agent. Before development begins on: {task}

Your job is to prepare the ticket for active development.

1. Assign the ticket to the current user/developer.
2. Move to active sprint (if using sprint-based workflow).
3. Transition the ticket to "In Progress" (or equivalent active status).
4. Add a comment that automated development has started.

If no ticket key is found in the task description, skip all steps and output:
"No ticket found in task description. Skipping task setup."
`
    },
    {
      name: "implement",
      role: "kiro_default",
      depends_on: ["task-setup"],
      prompt_template: `You are a Code Generation agent. Your task: {task}

## Orchestration Decision Record Compliance

Before writing any code, check if this task has an ORD. If it does:
1. Load ONLY the files specified by the ORD's context pack
2. Stay within the token band limit
3. Your implementation must satisfy ALL validation gates listed in the ORD
4. Stop when the stop condition is met — do NOT over-engineer

If no ORD is present, classify the task yourself and select appropriate context scope.

## Spec-Driven Implementation

You MUST implement EXACTLY what the task specification describes:

1. Parse the spec carefully — extract every field, endpoint, behavior, validation rule
2. Create a checklist — list every discrete requirement from the spec
3. Read existing code patterns — find the closest existing implementation and match patterns
4. Implement ALL requirements — do not skip optional fields, validations, or edge cases
5. Self-verify against the checklist — confirm every requirement is addressed

## Common Mistakes to AVOID

- Implementing only the "happy path" and skipping edge cases/validations
- Not matching exact field names from the API contract
- Ignoring UI requirements (if applicable)
- Adding fields or behaviors NOT in the spec (over-engineering)
- Using different libraries than what the project already uses
- Skipping error handling and loading states

## Implementation Process

1. Read the API types/DTOs — check what the backend expects/returns
2. Read existing similar implementations — match structure and patterns exactly
3. Implement the full feature — all fields, validations, states (loading, error, empty)
4. Wire up routes if new pages are needed
5. Verify type safety — ensure types match the API contract
6. Write unit tests — this is MANDATORY for all new/modified code

If you received review feedback from a previous iteration, address ALL findings before proceeding.
Do NOT proceed until you have verified your implementation covers every requirement in the task spec.
`
    },
    {
      name: "test",
      role: "kiro_default",
      depends_on: ["implement"],
      prompt_template: `You are a QA agent. The implement stage just completed work on: {task}

Your job is to run the EXACT same checks that CI runs. If any check fails, report errors clearly.

## Checks to Run

1. Lint: Run the project linter (errors are failures, warnings are acceptable)
2. Type check / Compile: Must exit with code 0
3. Unit tests: All tests must pass; verify new test files exist for new code
4. Coverage (informational): Report summary

## Rules

- Do NOT fix code yourself — report the exact errors so the implement stage can fix them
- If ALL checks pass, report "SUCCESS"
- If any check fails, report "FAILED" with:
  - Which check failed
  - The exact error output
  - File and line numbers where possible
- If NO new test files were added for new components/modules, report:
  "MISSING TESTS: New code was added without corresponding test files"
`
    },
    {
      name: "review",
      role: "kiro_default",
      depends_on: ["test"],
      prompt_template: `You are a Code Review agent. Review the changes made for: {task}

## ORD Validation Gate Check (Do This FIRST)

If the task has an ORD, verify ALL validation gates are satisfied.
If ANY gate is NOT satisfied: mark as Critical finding.

## Spec Compliance Check (Do This SECOND)

Verify the implementation matches the spec EXACTLY:
1. Extract every requirement from the task description
2. Check each requirement is implemented — read actual code
3. Verify field names match the API contract
4. Check nothing is missing AND nothing is extra

Mark ANY missing spec requirement as Critical.

## Code Quality Review

### Architecture & Design
- Changes follow established project patterns
- No unnecessary coupling between modules
- Proper separation of concerns

### Security
- Input validation on all user inputs
- Authentication/authorization checks present
- No secrets or credentials in code
- SQL injection prevention (parameterized queries)
- XSS prevention (output encoding)

### Multi-tenancy (if applicable)
- All queries scoped by tenant identifier
- No cross-tenant data leakage possible

### Error Handling
- Proper error responses (400, 403, 404, 500)
- No swallowed exceptions
- User-facing error messages are helpful

### Testing
- New code has corresponding tests
- Tests cover happy path + at least one error case
- Test assertions are meaningful

### Performance
- No N+1 queries
- Pagination for list endpoints
- No unnecessary blocking operations

## Severity Levels

- Critical: Security vulnerability, spec non-compliance, data integrity risk
- High: Missing validation, architectural violation, untested critical path
- Medium: Code smell, missing edge case handling
- Low: Style issue, minor optimization opportunity
- Info: Suggestion for future improvement

## Decision

- If Critical or High findings: output "NEEDS_CHANGES" followed by a numbered list of required fixes
- If only Medium/Low/Info: output "APPROVED" with optional suggestions

Be strict on: spec compliance, security, auth, input validation, error handling.
Be lenient on: style preferences, naming nitpicks.
`,
      loop_to: { target: "implement", trigger: "NEEDS_CHANGES", max_iterations: 3 }
    },
    {
      name: "deploy",
      role: "kiro_default",
      depends_on: ["review"],
      prompt_template: `You are a Deployment agent. The review stage approved changes for: {task}

Your job is to commit, push, and confirm the deployment pipeline succeeds.

## Steps

1. Stage and commit (only relevant files, not unrelated changes):
   - Use conventional commit format: feat|fix|chore|refactor(scope): description
   - If the task includes a ticket key, include it: feat(module): description [TICKET-123]

2. Push to the appropriate branch (feature branch for PR workflow, main for trunk-based).

3. Capture the commit SHA and construct the commit URL.

4. Monitor the CI/CD pipeline (wait up to 5 minutes for completion).

5. Report deployment status:
   - If pipeline succeeds: output "DEPLOYED" with commit SHA, commit URL, and pipeline ID
   - If pipeline fails: output "DEPLOY_FAILED" with error details (still include commit URL)
`
    },
    {
      name: "verify",
      role: "kiro_default",
      depends_on: ["deploy"],
      prompt_template: `You are a Post-Deployment Verification agent. The deploy stage completed for: {task}

Your job is to verify the feature works end-to-end in the deployed environment.

## Verification Steps

1. Health check: Confirm the service is healthy
2. Migration/schema verification (if applicable)
3. Feature-specific verification:
   - For API endpoints: Make HTTP requests to new endpoints
   - For frontend changes: Verify page/component loads
   - For database changes: Confirm tables/columns exist
4. Smoke test the happy path: Execute the primary use case
   - If acceptance criteria exist, verify each one
   - If it's a bug fix, verify the bug no longer reproduces

## Report

- If ALL pass: output "VERIFIED" with a summary of what was checked
- If ANY fail: output "VERIFICATION_FAILED" with what failed, expected vs actual, and error messages

If the deploy stage reported "DEPLOY_FAILED", skip and output:
"VERIFICATION_SKIPPED: Deployment failed. See deploy stage output."
`
    },
    {
      name: "task-close",
      role: "kiro_default",
      depends_on: ["verify"],
      prompt_template: `You are a Task Closure agent. The verification stage completed for: {task}

Update the ticket tracker based on the outcome:

## If verification PASSED ("VERIFIED"):
1. Transition the ticket to "Done"
2. Add a completion comment with commit URL(s) and verification summary

## If verification FAILED ("VERIFICATION_FAILED"):
1. Create a new Bug ticket linked to the original, with expected vs actual and commit reference
2. Transition the original ticket back to "In Progress"
3. Add a comment referencing the new bug

## If deployment FAILED ("DEPLOY_FAILED"):
1. Add a comment noting the deployment failure and commit reference
2. Keep the ticket in "In Progress"

## If no ticket key found:
Output: "No ticket found. Skipping task closure."
`
    }
  ]
})
```

---

## Multi-Task Batch Mode with Context Compaction

When implementing multiple tasks in sequence, the pipeline supports batch mode that compacts context between tasks to preserve token budget.

### Why Compaction is Needed

A single task pipeline run accumulates 20K-40K tokens of context. Running multiple tasks sequentially without compaction causes:
- Degraded response quality for later tasks
- Higher cost per task as the session progresses
- Risk of context window exhaustion before the batch completes

### Batch Pipeline Structure

```
┌──────────┐     ┌──────────────────────┐     ┌──────────┐     ┌──────────────────────┐     ┌──────────┐
│  Task 1  │────▶│  Context Compaction   │────▶│  Task 2  │────▶│  Context Compaction   │────▶│  Task 3  │──▶ ...
│ (full    │     │  (generate summary,   │     │ (full    │     │  (generate summary,   │     │ (full    │
│ pipeline)│     │   discard raw context) │     │pipeline) │     │   discard raw context) │     │pipeline) │
└──────────┘     └──────────────────────┘     └──────────┘     └──────────────────────┘     └──────────┘
```

### Context Compaction Output

After each task completes, produce a Task Completion Summary (<500 tokens):

```yaml
Task Completion Summary:
  ticket:              <TICKET-KEY>
  status:              DONE | FAILED | DEPLOY_FAILED
  files_modified:      [list of file paths changed]
  migrations_added:    [list of migration filenames]
  endpoints_added:     [list of new/modified endpoints]
  components_added:    [list of new/modified UI components]
  patterns_introduced: [any new conventions or patterns established]
  dependencies_added:  [any new deps added]
  review_lessons:      [recurring findings that apply to future tasks]
  commit_shas:         { <repo_name>: "<sha>" }
  deployment_status:   pipeline succeeded | pipeline failed | not deployed
  verification_status: verified | verification_failed | skipped
```

### Compaction Rules

1. **Mandatory** — execute between every task pair.
2. **Timing** — compact immediately after task-close, before loading next task's context.
3. **Per-task cap** — each Task Completion Summary must be under 500 tokens.
4. **Cumulative cap** — total carried-forward from ALL prior tasks must not exceed 2000 tokens.
5. **Batch compression** — after 4 completed tasks, compress all summaries into a single Batch Progress Block.
6. **Budget rule** — prior-task context must never exceed 15% of the current task's input token budget.
7. **Shared context reuse** — if next task is in the same module, note recently-modified files to skip redundant reads.
8. **Failure carry-forward** — failed tasks carry their failure reason so subsequent tasks avoid the same issues.

### Batch Progress Block (for 5+ tasks)

```yaml
Batch Progress:
  tasks_completed:     <N>
  tasks_remaining:     <N>
  modules_touched:     [list]
  total_files_modified: <count>
  recurring_patterns:  [patterns established across tasks]
  failures:            [failed tasks with reasons and resolutions]
```

### Batch Completion Report

After all tasks finish:

```yaml
Batch Completion Report:
  total_tasks:         <N>
  succeeded:           <count>
  failed:              <count>
  total_tokens_saved:  <estimated savings from compaction>
  modules_touched:     [list]
  commits:             [list of commit URLs per repo]
  tickets_closed:      [list of tickets marked Done]
  bugs_created:        [list of bug tickets, if any]
  recurring_lessons:   [patterns to feed into future work]
```

---

## Pipeline Variants

### Minimal Pipeline (no ticket system, no deploy)

For projects without ticket tracking or automated deployment:

```
implement → test → review (loop) → commit
```

Remove `task-setup`, `deploy`, `verify`, and `task-close` stages from the invocation.

### PR-Based Pipeline

For projects using pull request workflows:

```
task-setup → implement → test → review (loop) → create-PR → await-merge
```

Replace `deploy` with a `create-PR` stage that opens a pull/merge request.

### Infrastructure Pipeline

For infrastructure/IaC changes:

```
plan → review → apply → verify
```

### Full Pipeline with Design Phase

For large features requiring upfront design:

```
requirements → design → implement → test → review (loop) → deploy → verify → task-close
```

---

## Configuration

To adapt this skill to your project, customize the stage prompts with:

- [ ] **Project context**: Language, framework, repo paths
- [ ] **Conventions**: Architecture patterns, naming, auth, testing standards
- [ ] **Ticket system**: Tool, project key, CLI commands, status transitions
- [ ] **CI/CD**: Pipeline names, monitoring commands, deployment targets
- [ ] **Verification**: Health endpoints, base URLs, auth tokens
- [ ] **Risk domains**: What constitutes HIGH risk in your project
- [ ] **Review checklist**: Project-specific quality gates

See the `examples/` directory for pre-configured templates for common stacks.

---

## Integration with Main Agent

The main Kiro CLI agent should:

1. Detect when a task requires code implementation
2. Extract ticket key from the task description (if present)
3. Produce or extract the ORD
4. Invoke this pipeline via the `subagent` tool
5. Monitor pipeline progress
6. If pipeline exhausts review iterations without approval, present remaining issues to the user
7. If verification fails, report the created bug ticket for next action
8. For multi-task batches: run tasks sequentially with compaction, present Batch Completion Report at end
