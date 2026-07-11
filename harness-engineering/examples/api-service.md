# Harness Engineering — Backend API Service

Configuration example for a standalone backend API service with database, CI/CD, and standard deployment pipeline.

## Context Packs

```yaml
packs:
  - name: api-pack
    purpose: REST endpoints, request/response contracts, middleware
    start_with:
      - docs/api-spec.md
      - src/routes/
      - src/middleware/
    add_when_needed:
      - src/controllers/
      - src/validators/
      - tests/api/

  - name: database-pack
    purpose: Schema, migrations, queries, data access
    start_with:
      - docs/schema.md
      - migrations/
      - src/models/
    add_when_needed:
      - src/repositories/
      - seeds/
      - tests/db/

  - name: service-pack
    purpose: Business logic, domain rules, orchestration
    start_with:
      - docs/domain-model.md
      - src/services/
    add_when_needed:
      - src/events/
      - src/jobs/
      - tests/services/

  - name: infra-pack
    purpose: Deployment, CI/CD, infrastructure config
    start_with:
      - Dockerfile
      - .github/workflows/
      - infra/
    add_when_needed:
      - docker-compose.yml
      - k8s/
      - terraform/

  - name: config-pack
    purpose: Environment configuration, feature flags
    start_with:
      - config/default.yaml
      - .env.example
    add_when_needed:
      - config/{environment}.yaml
      - src/config/
```

## Risk Domains

```yaml
high_risk_domains:
  - authentication (JWT handling, session management, token refresh)
  - authorization (role checks, permission guards)
  - data-validation (input sanitization, output encoding)
  - external-integrations (third-party API calls, webhook handlers)
  - rate-limiting (DoS protection, abuse prevention)

critical_risk_domains:
  - production-database (migrations, data fixes, bulk operations)
  - secrets-management (API keys, credentials, certificates)
  - infrastructure (IAM, networking, scaling policies)
  - data-deletion (hard deletes, retention policy changes)
```

## Validation Gates by Task Type

```yaml
gate_mapping:
  new-endpoint:
    - build-compiles
    - lint-clean
    - tests-pass
    - auth-enforced
    - input-validated
    - error-handling-complete
    - docs-updated

  schema-change:
    - migration-present
    - migration-reversible
    - build-compiles
    - tests-pass
    - backward-compatible

  bug-fix:
    - build-compiles
    - tests-pass
    - regression-test-added
    - lint-clean

  dependency-update:
    - build-compiles
    - tests-pass
    - no-breaking-changes
    - license-compatible

  refactor:
    - build-compiles
    - tests-pass
    - lint-clean
    - no-behavior-change
```

## Agent Ownership (Early Exit)

```yaml
agent_ownership:
  code-generation:
    skip_unless: ["src/**/*.{ts,js,py,java,go}", "!**/*.test.*", "!docs/**"]
  database:
    skip_unless: ["migrations/**", "src/models/**", "src/repositories/**", "seeds/**"]
  security:
    skip_unless: ["src/middleware/auth*", "src/config/security*", "package.json", "requirements.txt", "pom.xml"]
  devops:
    skip_unless: ["Dockerfile", ".github/**", "infra/**", "k8s/**", "terraform/**"]
  docs:
    skip_unless: ["docs/**", "README.md", "CHANGELOG.md", "src/routes/**"]
```

## HDR Examples

### Add pagination to existing endpoint

```yaml
Task type:         code
Primary agent:     kiro_default
Context pack:      api-pack
Context tier:      T3
Token band:        Small (4K/2K)
Risk level:        LOW
Approval required: No
Validation gates:  [build-compiles, tests-pass, backward-compatible]
Expected output:   Paginated endpoint maintaining backward compatibility
Stop condition:    Tests pass, existing clients unaffected
```

### Add new database table + endpoints

```yaml
Task type:         code
Primary agent:     kiro_default
Context pack:      database-pack + api-pack
Context tier:      T3
Token band:        Medium (12K/4K)
Risk level:        MEDIUM
Approval required: Yes (before merge)
Validation gates:  [migration-present, build-compiles, tests-pass, auth-enforced, input-validated]
Expected output:   Migration, model, repository, controller, tests
Stop condition:    All gates pass, review approved
```

### Fix authentication bypass vulnerability

```yaml
Task type:         code
Primary agent:     kiro_default
Supporting agents: security-review
Context pack:      api-pack
Context tier:      T3
Token band:        Medium (12K/4K)
Risk level:        HIGH
Approval required: Yes
Validation gates:  [build-compiles, tests-pass, regression-test-added, auth-enforced, no-privilege-escalation]
Expected output:   Fixed auth middleware + regression test
Stop condition:    Vulnerability confirmed fixed, security review passes
```
