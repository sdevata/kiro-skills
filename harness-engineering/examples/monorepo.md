# Harness Engineering — Monorepo Configuration

Configuration example for a monorepo with multiple services, shared libraries, and a single CI/CD pipeline.

## Context Packs

```yaml
packs:
  - name: shared-libs-pack
    purpose: Shared utilities, types, and libraries used across services
    start_with:
      - packages/shared/src/types/
      - packages/shared/src/utils/
      - packages/shared/package.json
    add_when_needed:
      - packages/shared/src/
      - packages/shared/tests/

  - name: service-a-pack
    purpose: Service A (e.g., user service) - API, domain, data
    start_with:
      - services/user-service/src/routes/
      - services/user-service/src/models/
      - services/user-service/README.md
    add_when_needed:
      - services/user-service/src/
      - services/user-service/migrations/
      - services/user-service/tests/

  - name: service-b-pack
    purpose: Service B (e.g., billing service) - API, domain, data
    start_with:
      - services/billing-service/src/routes/
      - services/billing-service/src/models/
      - services/billing-service/README.md
    add_when_needed:
      - services/billing-service/src/
      - services/billing-service/migrations/
      - services/billing-service/tests/

  - name: frontend-pack
    purpose: Web frontend application
    start_with:
      - apps/web/src/pages/
      - apps/web/src/components/ui/
      - apps/web/src/api/
    add_when_needed:
      - apps/web/src/
      - apps/web/tests/

  - name: infra-pack
    purpose: Shared infrastructure, CI/CD, deployment
    start_with:
      - infra/
      - .github/workflows/
      - docker-compose.yml
    add_when_needed:
      - services/*/Dockerfile
      - k8s/

  - name: cross-service-pack
    purpose: Inter-service communication, events, contracts
    start_with:
      - docs/service-contracts.md
      - packages/events/src/
      - packages/api-client/src/
    add_when_needed:
      - services/*/src/events/
      - services/*/src/clients/
```

## Risk Domains

```yaml
high_risk_domains:
  - shared-library-changes (affects all consumers)
  - inter-service-contracts (breaking API changes between services)
  - auth/identity (user service auth changes)
  - billing/payments (billing service changes)
  - database-migrations (any service)

critical_risk_domains:
  - shared-types-breaking-change (breaks all downstream services)
  - production-infrastructure (shared infra changes)
  - event-schema-change (breaks async consumers)
  - cross-service-data-migration (coordinated schema changes)
```

## Validation Gates by Task Type

```yaml
gate_mapping:
  shared-library-change:
    - build-compiles-all-consumers
    - tests-pass-all-affected
    - no-breaking-type-changes
    - version-bumped
    - changelog-updated

  single-service-change:
    - build-compiles
    - tests-pass
    - lint-clean
    - auth-enforced
    - service-contract-unchanged

  cross-service-change:
    - build-compiles-all-affected
    - tests-pass-all-affected
    - contract-compatibility-verified
    - event-schema-backward-compatible
    - migration-coordinated

  frontend-change:
    - type-check-pass
    - lint-clean
    - tests-pass
    - accessibility-check
    - api-types-match-backend

  infra-change:
    - terraform-plan-clean
    - no-downtime-risk
    - rollback-plan-documented
```

## Agent Ownership (Early Exit)

```yaml
agent_ownership:
  code-generation:
    skip_unless: ["services/**/*.{ts,py,java}", "packages/**/*.{ts,py,java}", "apps/**/*.{ts,tsx}"]
  database:
    skip_unless: ["**/migrations/**", "**/models/**", "**/repositories/**"]
  security:
    skip_unless: ["**/auth/**", "**/middleware/**", "**/billing/**", "package.json", "**/Dockerfile"]
  frontend:
    skip_unless: ["apps/web/**", "packages/ui/**"]
  devops:
    skip_unless: [".github/**", "infra/**", "k8s/**", "**/Dockerfile", "docker-compose*"]
  contract-review:
    skip_unless: ["packages/events/**", "packages/api-client/**", "**/routes/**", "docs/service-contracts.md"]
```

## Monorepo-Specific Routing Rules

```yaml
routing_rules:
  # If a shared library changes, ALL consuming services need test verification
  - trigger: packages/shared/**
    primary: code-generation
    required_verification: [services/*, apps/*]  # Run tests in all consumers
    risk_bump: +1  # Bump risk level by one tier

  # If event schemas change, verify all consumers
  - trigger: packages/events/**
    primary: code-generation
    supporting: contract-review
    required_verification: [services/*/src/events/]
    risk_bump: +1

  # Service-local changes stay contained
  - trigger: services/{name}/**
    primary: code-generation
    scope: services/{name}/  # Don't load other services
    risk_bump: 0

  # Frontend changes only need frontend context
  - trigger: apps/web/**
    primary: code-generation
    scope: apps/web/ + packages/ui/ + packages/api-client/
    risk_bump: 0
```

## HDR Examples

### Change within single service (contained)

```yaml
Task type:         code
Primary agent:     kiro_default
Context pack:      service-a-pack
Context tier:      T3
Token band:        Medium (12K/4K)
Risk level:        MEDIUM
Approval required: Yes (before merge)
Validation gates:  [build-compiles, tests-pass, service-contract-unchanged]
Expected output:   Feature within user-service
Stop condition:    Tests pass, no contract changes
```

### Shared library type change (high blast radius)

```yaml
Task type:         code
Primary agent:     kiro_default
Supporting agents: contract-review
Context pack:      shared-libs-pack + cross-service-pack
Context tier:      T3
Token band:        Large (32K/8K)
Risk level:        HIGH
Approval required: Yes
Validation gates:  [build-compiles-all-consumers, tests-pass-all-affected, no-breaking-type-changes, version-bumped]
Expected output:   Updated shared types + consumer updates + version bump
Stop condition:    All consumer tests pass, contract review approved
```

### New event type (cross-service communication)

```yaml
Task type:         architecture + code
Primary agent:     kiro_default
Supporting agents: contract-review
Context pack:      cross-service-pack
Context tier:      T3
Token band:        Large (32K/8K)
Risk level:        HIGH
Approval required: Yes
Validation gates:  [event-schema-backward-compatible, build-compiles-all-affected, tests-pass-all-affected, docs-updated]
Expected output:   Event schema + publisher + subscriber + tests
Stop condition:    All consumers can deserialize the new event, backward compatibility maintained
```
