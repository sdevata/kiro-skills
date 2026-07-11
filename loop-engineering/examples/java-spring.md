# Loop Engineering Pipeline — Java + Spring Boot Configuration

This example shows how to configure the pipeline for a Java/Spring Boot project with Maven, Jira, and AWS CodePipeline.

## Project Context

Add this to the **implement** stage prompt:

```
## Project Context

- Language/Framework: Java 21, Spring Boot 3.x
- Database: PostgreSQL with jOOQ (or JPA/Hibernate)
- Build tool: Maven (multi-module)
- Repo path: /path/to/your/backend

## Conventions

### Backend
- Architecture: Layered (Controller → Service → Repository)
- Package structure: com.company.{module}.{layer} (controller, service, repository, model, dto)
- Auth: @PreAuthorize or custom @RequiresPermission annotations
- Multi-tenancy: organization_id column on all tenant-owned tables
- DTOs: Java records with static from(Entity) factory methods
- Validation: Jakarta Bean Validation (@NotBlank, @Size, @NotNull) on request DTOs
- Pagination: PagedResponse<T> wrapper for list endpoints
- Error handling: @ControllerAdvice with standard error envelope
```

## Test Stage Commands

```
## Checks to Run

1. Compile:
   Command: mvn clean compile -q
   Working directory: /path/to/your/backend
   Gate: Must exit with code 0

2. Unit tests:
   Command: mvn verify -Dtest='!*IntegrationTest' -Dsurefire.failIfNoSpecifiedTests=false -q
   Gate: All tests must pass
   Note: Integration tests excluded (require Docker/Testcontainers)

3. Coverage:
   Command: mvn jacoco:report
   Gate: Informational (or enforce minimum, e.g., 80% on domain module)

4. Checkstyle (if configured):
   Command: mvn checkstyle:check -q
   Gate: Must exit with code 0
```

## Deploy Stage Configuration

```
## Configuration
- Repo path: /path/to/your/backend
- Remote: origin
- Branch strategy: trunk-based (push to main)
- CI/CD system: AWS CodePipeline
- Pipeline name: your-backend-pipeline
- Repo URL: https://github.com/your-org/your-backend
- Monitor command: aws codepipeline list-pipeline-executions --pipeline-name your-backend-pipeline --region us-east-1 --max-items 1
```

## Verify Stage Configuration

```
## Configuration
- API base URL: https://api.dev.example.com
- Health endpoint: https://api.dev.example.com/actuator/health
- Flyway check: https://api.dev.example.com/actuator/flyway
- Auth: Bearer token from /auth/login endpoint or pre-configured test token
- Region: us-east-1
```

## Task Setup/Close — Jira Configuration

```
## Configuration
- Ticket system: Jira
- CLI tool: /opt/homebrew/bin/acli (or jira-cli, or curl to Jira REST API)
- Project key: YOUR_PROJECT
- Board ID: auto-detect via: acli jira board search --json | jq '.[] | select(.name | contains("YOUR_PROJECT"))'
- Done status: "Done"
- In Progress status: "In Progress"
```

## Review Stage — Java-Specific Checks

Add these to the review stage prompt:

```
## Java/Spring-Specific Checks

- [ ] @RequiresPermission (or @PreAuthorize) on all controller methods
- [ ] Input validation annotations on request DTOs
- [ ] Tenant isolation: all repository queries filter by organization_id
- [ ] No raw SQL strings — use jOOQ DSL or named parameters
- [ ] Proper HTTP status codes (201 for POST create, 204 for DELETE)
- [ ] Flyway migration filename follows convention (V{version}__{description}.sql)
- [ ] No business logic in controllers — delegate to service layer
- [ ] Exceptions mapped to proper HTTP responses via @ControllerAdvice
- [ ] Paginated endpoints use standard page/size/sort parameters
```
