# Harness Engineering — Multi-Tenant SaaS Web Application

Configuration example for a multi-tenant SaaS app with authentication, billing, and PII handling.

## Context Packs

```yaml
packs:
  - name: auth-pack
    purpose: Authentication, authorization, RBAC, session management
    start_with:
      - docs/auth-architecture.md
      - src/auth/config.ts
      - src/middleware/auth.ts
    add_when_needed:
      - src/auth/roles.ts
      - src/auth/permissions.ts
      - tests/auth/

  - name: billing-pack
    purpose: Payments, subscriptions, invoices, Stripe integration
    start_with:
      - docs/billing-spec.md
      - src/billing/types.ts
      - src/billing/webhook-handler.ts
    add_when_needed:
      - src/billing/stripe-client.ts
      - src/billing/invoice-generator.ts
      - migrations/*billing*

  - name: tenant-pack
    purpose: Multi-tenancy, org management, data isolation
    start_with:
      - docs/multi-tenancy.md
      - src/middleware/tenant-context.ts
      - src/db/tenant-filter.ts
    add_when_needed:
      - src/org/
      - migrations/*tenant*

  - name: user-data-pack
    purpose: User profiles, PII, GDPR/privacy compliance
    start_with:
      - docs/data-classification.md
      - docs/privacy-policy.md
      - src/users/types.ts
    add_when_needed:
      - src/users/
      - src/gdpr/
      - migrations/*users*

  - name: api-pack
    purpose: REST endpoints, contracts, middleware
    start_with:
      - docs/api-spec.md
      - src/routes/index.ts
      - src/middleware/
    add_when_needed:
      - src/routes/{module}.ts
      - src/validators/
      - tests/api/

  - name: frontend-pack
    purpose: UI components, pages, state management
    start_with:
      - src/components/ui/
      - src/pages/
      - src/hooks/
    add_when_needed:
      - src/api/
      - src/stores/
      - tests/components/
```

## Risk Domains

```yaml
high_risk_domains:
  - auth/rbac (any change to roles, permissions, session handling)
  - tenant-isolation (any query without tenant scoping)
  - billing/payments (Stripe integration, subscription logic, refunds)
  - user-pii (names, emails, phones, addresses, DOB)
  - data-export (GDPR data portability, account deletion)

critical_risk_domains:
  - production-database (schema changes, data migrations)
  - infrastructure (IAM, VPC, security groups)
  - payment-refunds (money going out)
  - account-deletion (irreversible PII removal)
  - external-api-keys (Stripe, SendGrid, auth provider secrets)
```

## Validation Gates by Task Type

```yaml
gate_mapping:
  code-backend:
    - build-compiles
    - lint-clean
    - tests-pass
    - tenant-isolation
    - auth-enforced
    - no-secrets-committed

  code-frontend:
    - type-check-pass
    - lint-clean
    - tests-pass
    - accessibility-check

  billing-change:
    - build-compiles
    - tests-pass
    - tenant-isolation
    - webhook-handling-tested
    - idempotency-verified

  schema-change:
    - migration-present
    - migration-reversible
    - tenant-column-present
    - audit-columns-present
    - tests-pass

  auth-change:
    - build-compiles
    - tests-pass
    - rbac-matrix-updated
    - session-handling-tested
    - no-privilege-escalation
```

## Agent Ownership (Early Exit)

```yaml
agent_ownership:
  code-generation:
    skip_unless: ["src/**/*.{ts,tsx}", "!**/*.test.*", "!**/*.md"]
  security:
    skip_unless: ["**/auth/**", "**/middleware/**", "**/billing/**", "**/users/**", "package.json"]
  database:
    skip_unless: ["**/migrations/**", "**/db/**", "**/models/**", "**/repositories/**"]
  frontend:
    skip_unless: ["src/components/**", "src/pages/**", "src/hooks/**", "src/stores/**"]
  docs:
    skip_unless: ["docs/**", "README.md", "src/routes/**"]
```

## Approval Routing

```yaml
approval_rules:
  - risk: HIGH
    approvers: [tech-lead, security-reviewer]
    tool: gh pr review --approve

  - risk: CRITICAL
    approvers: [cto, security-lead]
    tool: gh pr review --approve
    additional: Slack notification to #security-alerts

  - domain: billing
    approvers: [billing-team-lead]
    regardless_of_risk: true

  - domain: data-deletion
    approvers: [dpo, engineering-manager]
    regardless_of_risk: true
```

## HDR Examples

### Small: Fix typo in error message

```yaml
Task type:         code
Primary agent:     kiro_default
Context pack:      api-pack
Context tier:      T2
Token band:        Small (4K/2K)
Risk level:        LOW
Approval required: No
Validation gates:  [build-compiles, lint-clean]
Expected output:   Fixed error message string
Stop condition:    Build passes
```

### Medium: Add new API endpoint

```yaml
Task type:         code
Primary agent:     kiro_default
Context pack:      api-pack
Context tier:      T3
Token band:        Medium (12K/4K)
Risk level:        MEDIUM
Approval required: Yes (before merge)
Validation gates:  [build-compiles, tests-pass, lint-clean, tenant-isolation, auth-enforced]
Expected output:   Working endpoint with tests
Stop condition:    All tests pass, review approved
```

### Large: Add RBAC to billing module

```yaml
Task type:         code
Primary agent:     kiro_default
Supporting agents: security-review
Context pack:      billing-pack + auth-pack
Context tier:      T3
Token band:        Large (32K/8K)
Risk level:        HIGH
Approval required: Yes
Validation gates:  [build-compiles, tests-pass, rbac-matrix-updated, tenant-isolation, no-privilege-escalation]
Expected output:   RBAC-gated billing endpoints with permission checks
Stop condition:    Security review passes, all gates satisfied
```
