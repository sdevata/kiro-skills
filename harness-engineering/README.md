# 🎛️ Harness Engineering — Kiro Skill

A [Kiro CLI](https://kiro.dev) skill that controls AI agent behavior BEFORE execution — managing context loading, token budgets, task routing, validation gates, and approval rules for every agent run.

```
Task Request
  → Classify (HDR)        ← What type? What risk? What budget?
  → Context Pack          ← Load ONLY the files needed
  → Execute               ← Within token band limits
  → Validate              ← Did it pass all gates?
  → Approve (if needed)   ← Human sign-off for risky changes
  → Handoff               ← Structured output for next step
```

## Why Harness Engineering?

Without a harness, AI agents:
- Load entire repositories into context (wasting tokens and money)
- Fan out to multiple agents speculatively ("just in case")
- Skip validation checks silently
- Produce unstructured output that breaks downstream pipelines
- Make high-risk changes without approval

The harness prevents all of this by making structured decisions **before** the agent starts reasoning.

## Features

- **Harness Decision Record (HDR)**: Classify every task before loading context
- **Context Packs**: Named file bundles — load only what's needed
- **Token Budget Bands**: Hard caps (Small/Medium/Large) prevent credit overuse
- **Context Tiers (T0-T5)**: Progressive context loading — start narrow, escalate with evidence
- **Validation Gates**: Explicit checks before completion (build, test, security, spec compliance)
- **Risk/Approval Rules**: Automatic gating for high-risk changes
- **Agent Routing Matrix**: Route tasks to the right agent, avoid speculative fan-out
- **Early Exit Pattern**: Skip agents with zero ownership overlap (cheapest path)
- **Harness Memory**: Durable learnings that improve future runs
- **Credit-Aware Routing**: Minimize cost without reducing quality
- **Structured Handoff**: Every run produces traceable, auditable output

## Quick Start

### 1. Install the skill

```bash
# Clone this repo
git clone https://github.com/sdevata/kiro-skill-harness-engineering.git

# Copy into your project
cp -r kiro-skill-harness-engineering/.kiro/skills/harness-engineering \
      your-project/.kiro/skills/
```

### 2. Define your context packs

Create a context pack registry for your project's domain areas:

```yaml
# Example packs for a web application
packs:
  - name: api-pack
    start_with: [docs/api-spec.md, src/routes/]
    add_when_needed: [src/middleware/, src/validators/]

  - name: database-pack
    start_with: [docs/schema.md, migrations/]
    add_when_needed: [src/repositories/, src/models/]

  - name: frontend-pack
    start_with: [src/components/, src/pages/]
    add_when_needed: [src/api/, src/hooks/]
```

### 3. Configure risk domains

Define what's sensitive in YOUR project:

```yaml
high_risk_domains:
  - auth/rbac
  - payments
  - user-pii

critical_risk_domains:
  - production-database
  - infrastructure
  - external-communications
```

### 4. Use it

The harness activates automatically. Every agent run starts with classification:

```
Task type:         code
Primary agent:     kiro_default
Context pack:      api-pack
Context tier:      T2
Token band:        Medium (12K/4K)
Risk level:        LOW
Validation gates:  [build-compiles, tests-pass, lint-clean]
Expected output:   Working API endpoint with tests
Stop condition:    All tests pass
```

## How It Works

### Token Savings

| Without Harness | With Harness | Savings |
|----------------|--------------|---------|
| Load full repo (~80K tokens) | Load context pack (~8K tokens) | **90% fewer tokens** |
| Invoke 4 agents speculatively | Invoke 1 primary agent | **75% fewer agent calls** |
| No early exit | SKIP on no file overlap | **Near-zero cost for irrelevant triggers** |

### The Decision Flow

```
1. Task arrives
2. HDR classifies: type, risk, budget, pack, gates
3. Early exit check: does this agent even own relevant files?
   → No? SKIP (cost: ~0 tokens)
   → Yes? Continue
4. Load context pack (within token band)
5. Execute agent logic
6. Check validation gates
7. If risk HIGH/CRITICAL → require human approval
8. Produce structured handoff summary
9. Propose memory updates for future runs
```

## Core Concepts

### Token Budget Bands

| Band | Input Cap | Output Cap | Agents | Files | Use for |
|------|-----------|------------|--------|-------|---------|
| Small | 4K | 2K | 1 | 5 | Single-file edits, narrow questions |
| Medium | 12K | 4K | 2 | 15 | Feature slices, focused reviews |
| Large | 32K | 8K | 4 | 40 | Cross-module work, security audits |

The band is assigned BEFORE context loads. Exceeding it blocks execution.

### Context Tiers

| Tier | What | When |
|------|------|------|
| T0 | Task brief only | Always |
| T1 | Harness rules/standards | Always |
| T2 | Source-of-truth docs | Feature/architecture work |
| T3 | Implementation files | Coding/review/debugging |
| T4 | Historical memory | Repeated patterns |
| T5 | Full corpus scan | Release readiness, audits |

### Validation Gates

Gates are binary pass/fail checks. The HDR declares which gates apply:

```yaml
validation_gates:
  - build-compiles
  - tests-pass
  - tenant-isolation
  - auth-enforced
```

If ANY gate fails → run cannot complete → feedback loops to implement stage.

## Companion Skills

This skill works best alongside:

- **[kiro-skill-loop-engineering](https://github.com/sdevata/kiro-skill-loop-engineering)**: The implement → test → review → fix pipeline. The harness provides the HDR that controls each pipeline stage.

Together they form a complete system:
- **Harness** = control plane (what to do, within what limits)
- **Loop pipeline** = execution plane (how to do it, with feedback loops)

## Examples

- [`examples/saas-webapp.md`](./examples/saas-webapp.md) — Multi-tenant SaaS with auth, billing, and PII
- [`examples/api-service.md`](./examples/api-service.md) — Backend API service with database and CI/CD
- [`examples/monorepo.md`](./examples/monorepo.md) — Monorepo with multiple services and shared libraries

## Configuration Checklist

- [ ] Context packs defined for your domain areas
- [ ] Validation gates mapped to task types
- [ ] Risk domains defined (HIGH and CRITICAL)
- [ ] Agent ownership scopes for early exit
- [ ] Approval routing configured
- [ ] Memory storage location decided
- [ ] Cost tracking mechanism in place

## License

MIT — see [LICENSE](./LICENSE)
