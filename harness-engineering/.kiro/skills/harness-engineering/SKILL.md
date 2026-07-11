---
name: harness-engineering
description: AI agent harness that controls context loading, token budgets, task routing, validation gates, and approval rules before and during every agent run. Use this skill to classify tasks, select context packs, enforce budget limits, and produce structured handoff summaries.
---

# Harness Engineering

## Purpose

The harness controls what each AI agent sees, what it must validate, what it must produce, and when it should stop. It is the decision layer that runs BEFORE an agent loads broad context, preventing wasted tokens, uncontrolled behavior, and unnecessary cost.

Every agent run — whether via Kiro CLI, a subagent pipeline stage, or a standalone AI tool — MUST pass through the harness.

**Harness engineering makes each individual run efficient. Loop engineering improves the system across repeated runs. Use both together.**

---

## Operating Model

```
Task Request
  → Harness Decision Record (classify before loading context)
  → Context Pack Selection (smallest useful file set)
  → Agent Execution (within token band)
  → Validation Gates (checks before completion)
  → Human Approval (if risk requires it)
  → Handoff Summary (structured output)
  → Memory Update (durable learnings)
```

---

## 1. Harness Decision Record (HDR)

Created BEFORE an agent loads broad context. Every run starts here.

```yaml
Task type:           <requirement | architecture | code | test | review | docs | release | ops>
Primary agent:       <agent name/role responsible for this run>
Supporting agents:   <additional agents, or "none">
Context pack:        <named pack from your project's context pack registry>
Context tier:        <T0 | T1 | T2 | T3 | T4 | T5>
Token band:          <Small (4K/2K) | Medium (12K/4K) | Large (32K/8K)>
Risk level:          <LOW | MEDIUM | HIGH | CRITICAL>
Approval required:   <Yes | No>
Validation gates:    <list of gates that must pass before completion>
Expected output:     <what the run should produce>
Stop condition:      <when to stop>
```

### Decision Rules

- Use `Supporting agents: none` unless the task clearly crosses another agent's ownership boundary.
- Use the lowest context tier that can answer the task with evidence.
- Increase risk level when the task touches sensitive domains (define per project — see Configuration).
- Require approval for high-impact writes, official outputs, production deployments, and unresolved ambiguity.
- Set a stop condition BEFORE work begins (e.g., "tests pass", "docs updated", "contract approved", "blocker report emitted").

---

## 2. Context Packs

Context packs are named bundles of source-of-truth files. They make agent runs cheaper by starting with the smallest useful file set instead of scanning the full repository.

### Defining Your Context Packs

Create a registry of packs for your project. Each pack specifies:

```yaml
pack_name: <unique identifier>
purpose: <when to use this pack>
start_with: [<files always loaded>]
add_when_needed: [<files loaded on demand>]
max_tokens: <cap, recommend ≤20K>
```

### Example Pack Registry

| Pack | Purpose | Start with | Add when needed |
|------|---------|------------|-----------------|
| `requirements-pack` | Feature shaping, acceptance criteria | Product vision, dev plan, target module spec | NFRs, traceability matrix |
| `architecture-pack` | Module boundaries, structural decisions | Architecture doc, NFRs, module spec | Infra docs, schema |
| `api-pack` | Endpoint design and contract review | API standards, module spec | DTO/controller implementations |
| `database-pack` | Schema, migrations, indexes | Schema doc, module spec | Migration files, repository code |
| `security-pack` | Auth, RBAC, tenant isolation | Security config, architecture doc | IAM policies, scan reports |
| `frontend-pack` | UI components, pages, state | Component library, route config | Design tokens, API types |
| `deploy-pack` | CI/CD, infrastructure | Pipeline config, infra docs | Deployment manifests, env configs |
| `docs-sync-pack` | Documentation drift detection | README, architecture, schema, API docs | Full repo scan |

### Pack Rules

1. A run may start with ONE context pack. Add a second only when the HDR names the boundary crossing.
2. Record unused files from a pack in `wasted_context_notes` (feeds loop improvement).
3. No single pack should exceed 20K tokens when fully expanded. Split by domain if it does.
4. Never load the same content via multiple packs (deduplicate).
5. If a file is repeatedly needed but not in the pack, promote it.
6. If a file is repeatedly loaded but unused, remove it.

---

## 3. Validation Gates

Explicit checks the harness requires before a run can be marked complete.

### Standard Gates (select relevant ones per task)

| Gate | When required |
|------|--------------|
| `build-compiles` | All code changes |
| `lint-clean` | All code changes |
| `tests-pass` | All code changes |
| `tests-added` | New code (or explicit no-test reason recorded) |
| `type-check-pass` | All typed language changes |
| `tenant-isolation` | Any database query or endpoint |
| `auth-enforced` | All API endpoints |
| `input-validated` | All user-facing inputs |
| `migration-present` | Schema changes |
| `docs-updated` | Public behavior changes |
| `no-secrets-committed` | All changes |
| `handoff-complete` | Multi-agent handoffs |
| `spec-compliance` | Implementation tasks with a spec |

### Custom Gates

Define project-specific gates as needed:

```yaml
gate_name: <unique identifier>
description: <what this gate checks>
required_when: <condition that triggers this gate>
evidence: <what constitutes passing this gate>
```

### Gate Enforcement

- The HDR lists which gates apply to this run.
- The review stage (or equivalent) verifies ALL listed gates are satisfied.
- If ANY gate fails → the run cannot be marked complete.
- Gate failures produce structured feedback for the implement stage to fix.

---

## 4. Token Budget Enforcement

Hard token caps per band to prevent credit overuse:

| Band | Max Input | Max Output | Max Agents | Max Context Files | Use for |
|------|-----------|------------|------------|-------------------|---------|
| **Small** | 4,000 | 2,000 | 1 | 5 | Doc fix, typo, single-file edit, narrow question |
| **Medium** | 12,000 | 4,000 | 2 | 15 | Feature slice, focused review, module implementation |
| **Large** | 32,000 | 8,000 | 4 | 40 | Cross-module feature, security audit, release readiness |

### Enforcement Behavior

1. Band is assigned in the HDR BEFORE loading context.
2. If estimated input exceeds band cap → **BLOCK** execution:
   ```
   BUDGET_EXCEEDED: Estimated {N} tokens exceeds {band} cap of {limit}.
   Action: Upgrade band or reduce context.
   ```
3. Supporting agents may only be invoked if:
   - Primary agent output identifies a concrete boundary crossing, AND
   - Total token budget still permits the additional agent
4. Runs exceeding band by >20% are flagged for loop improvement review.
5. Never silently exceed the band budget.

---

## 5. Context Tiers

Progressive context loading — start narrow, escalate only with evidence:

| Tier | Purpose | Contents | Load when |
|------|---------|----------|-----------|
| **T0** | Task brief | User request, target module, acceptance criteria, risk | Every run |
| **T1** | Harness rules | Standards, constraints, output schema, approval rules | Every run |
| **T2** | Local source of truth | Product, architecture, module, API, schema docs | Requirement, architecture, API, DB, feature work |
| **T3** | Implementation evidence | Source files, tests, migrations, diffs, logs | Coding, review, debugging |
| **T4** | Historical memory | Prior decisions, recurring defects, review outcomes | Similar work done before |
| **T5** | Broad corpus scan | Full repository or cross-repo audit | Drift detection, large refactors, release readiness only |

**Rule:** Always start at the lowest sufficient tier. Escalate only when lower tiers are proven insufficient.

---

## 6. Credit-Aware Routing

Rules to minimize cost without reducing quality:

1. **Early exit is cheapest**: If no-op rules match (SKIP/NO_ACTION), near-zero cost. Optimize for maximum early exits.
2. **No speculative fan-out**: Never invoke supporting agents "just in case." Only on concrete boundary crossings.
3. **Summarize at handoff**: Pass compact summaries (decisions + evidence + open questions), never raw context files.
4. **Idle agent pruning**: Agent producing SKIP/NO_ACTION for 5+ consecutive runs on a task pattern → remove from default routing for that pattern.
5. **Cost audit**: Track tokens consumed per agent type, per context pack, per task type. Flag >25% week-over-week growth without corresponding output.
6. **Flag overruns**: If a run exceeds band cap by >20%, the handoff summary must explain why and propose a tighter pack for next time.

---

## 7. Risk and Approval Rules

| Risk | Examples | Approval |
|------|----------|----------|
| **LOW** | Docs-only edit, read-only summary, small prompt cleanup | Usually not required |
| **MEDIUM** | Module-local feature, non-sensitive workflow change | Required before merge |
| **HIGH** | Auth, RBAC, tenant isolation, payments, PII, scheduling | Required |
| **CRITICAL** | Production infra, destructive data, financial filings, official communications | Always required |

### Configuring Your Risk Domains

Define what constitutes HIGH/CRITICAL risk for your project:

```yaml
high_risk_domains:
  - auth/rbac
  - tenant-isolation
  - payments/billing
  - pii/personal-data
  - <your-domain-specific-risks>

critical_risk_domains:
  - production-infrastructure
  - destructive-data-operations
  - financial-filings
  - official-external-communications
  - <your-domain-specific-critical-risks>
```

---

## 8. Agent Routing Matrix

Map task signals to primary agents. Add supporting agents only on boundary crossings.

| Task Signal | Primary Agent | Add agents when |
|-------------|---------------|-----------------|
| New feature idea | Requirements/Planning | Architecture if boundaries unclear |
| New API or schema | API/Database Design | Security for sensitive data |
| Backend implementation | Code Generation | QA for logic; Security for auth; Docs for public behavior |
| Frontend implementation | UI Development | QA for E2E; API Design for contracts |
| Test failures | QA | Code Gen when fixes are needed |
| PR/code review | Code Review | Security/Architecture on cross-boundary findings |
| Documentation drift | Docs Agent | None unless code changes needed |
| Release readiness | Release Manager | DevOps for deploy; Docs for sync |
| Infrastructure | DevOps | Security for IAM/network |

### Domain-Specific No-Op Rules

Define which file patterns each agent owns. If trigger files have zero overlap with an agent's ownership scope → SKIP that agent.

```yaml
agent_ownership:
  code-generation:
    skip_unless: ["src/**/*.{java,ts,py}", "!**/*.md", "!**/docs/**"]
  security:
    skip_unless: ["**/auth/**", "**/security/**", "**/rbac/**", "**/iam/**", "pom.xml", "package.json"]
  database:
    skip_unless: ["**/migrations/**", "**/schema/**", "**/repositories/**"]
  frontend:
    skip_unless: ["**/*.tsx", "**/*.ts", "**/*.css", "**/components/**", "**/pages/**"]
```

---

## 9. Harness Memory

### Durable Memory (persists across sessions)
- Accepted architecture decisions
- Module-specific conventions
- Repeated review findings
- Repeated test failures
- Rejected implementation approaches
- Approved prompt/context-pack changes
- Established patterns (e.g., "all list endpoints use PagedResponse<T>")

### Ephemeral Memory (session-scoped)
- Temporary assumptions
- Failed commands
- Intermediate summaries
- One-off debugging notes

### Memory Rules
- Never store secrets, credentials, payment card data, or sensitive PII.
- Store enough evidence to explain WHY the memory exists.
- Expire or archive memory that has not been reused.
- Promote repeated ephemeral notes to durable memory only after review.
- Memory informs future HDRs — recurring patterns should update context packs and routing defaults.

---

## 10. Early Exit Pattern

Every agent MUST check this BEFORE processing:

```
1. Check trigger file list against agent ownership scope.
2. If zero overlap →
   { "action": "SKIP", "reason": "No files in ownership scope" } → STOP.
3. If overlap exists but change is trivial (formatting, comments, whitespace) →
   { "action": "NO_ACTION", "reason": "Trivial change, no domain impact" } → STOP.
4. Only proceed to full analysis if substantive domain-relevant changes detected.
```

Early exits save the most tokens. Design your ownership scopes to maximize them.

---

## 11. Handoff Summary (Required Output)

Every run MUST end with a structured handoff:

```yaml
Agent:                <who ran>
Task:                 <what was requested>
Context loaded:       <files actually read>
Context pack:         <pack used>
Context tier:         <tier reached>
Decision:             <what was decided/produced>
Files changed:        <files created/modified>
Evidence:             <how the decision is justified>
Validation:           <which gates passed/failed>
Risks:                <known risks or open questions>
Memory update:        <what should be remembered for next time>
Wasted context:       <files loaded but not useful>
Next agent:           <downstream agent needed, or "none">
Cost metadata:
  tokens_used_input:  <actual input tokens>
  tokens_used_output: <actual output tokens>
  band_budget_remaining: <tokens left in band>
  agents_invoked:     <count>
  context_files_loaded: <count>
  early_exit_applied: <yes/no>
```

---

## 12. Rejection Criteria

The harness REJECTS agent output when:

- Agent used broad context without explaining why
- Agent skipped required validation gates
- Output cannot be traced to source files, requirements, or accepted assumptions
- Agent proposes downstream work without a concrete handoff summary
- Same failure appears repeatedly without a loop improvement action
- Agent exceeded band's token budget without requesting tier upgrade
- Agent invoked supporting agents without documenting the boundary crossing
- Cost metadata shows tokens_used_input > 2x the expected band cap (context overload)

Rejected runs must be re-attempted with corrected scope or escalated to the user.

---

## 13. Integration with Development Pipelines

The harness integrates with loop engineering pipelines (e.g., kiro-skill-loop-engineering):

| Pipeline Stage | Harness Role |
|----------------|--------------|
| **task-setup** | Extracts or creates the HDR |
| **implement** | Respects token band and context pack |
| **test** | Runs build/lint/test gates |
| **review** | Verifies ALL validation gates from HDR |
| **deploy** | Checks risk level for approval requirement |
| **task-close** | Proposes memory updates |

The HDR travels through the entire pipeline as the control plane for each stage.

---

## Configuration Checklist

Before using this skill, define for your project:

- [ ] **Context packs**: Named file bundles for your domain areas
- [ ] **Validation gates**: Which checks apply to which task types
- [ ] **Risk domains**: What constitutes HIGH/CRITICAL in your project
- [ ] **Agent ownership scopes**: File patterns per agent for early exit
- [ ] **Approval routing**: Who approves what (and via which tool)
- [ ] **Memory storage**: Where durable memory lives (file, DB, or knowledge base)
- [ ] **Cost tracking**: How to record token usage per run

See the `examples/` directory for pre-configured templates.
