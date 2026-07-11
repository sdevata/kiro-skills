# Loop Engineering Pipeline — Python + FastAPI Configuration

This example shows how to configure the pipeline for a Python/FastAPI project with pytest, Linear, and GitLab CI.

## Project Context

Add this to the **implement** stage prompt:

```
## Project Context

- Language/Framework: Python 3.12, FastAPI, Pydantic v2
- Database: PostgreSQL with SQLAlchemy 2.0 (async) + Alembic migrations
- Build tool: uv (or poetry/pip)
- Testing: pytest + pytest-asyncio + httpx (TestClient)
- Repo path: /path/to/your/project

## Conventions

### Backend
- Architecture: Layered (routers → services → repositories → models)
- File structure:
  - app/routers/{resource}.py (API endpoints)
  - app/services/{resource}.py (business logic)
  - app/repositories/{resource}.py (database access)
  - app/models/{resource}.py (SQLAlchemy models)
  - app/schemas/{resource}.py (Pydantic request/response schemas)
- Auth: Depends(get_current_user) dependency injection
- Multi-tenancy: tenant_id from JWT, enforced in repository layer
- Validation: Pydantic models with Field() validators
- Error handling: Custom HTTPException subclasses with detail codes
- Pagination: PaginatedResponse[T] with page, per_page, total, items
- Async: All database operations use async/await
- Dependency injection: FastAPI Depends() for services, repos, auth
```

## Test Stage Commands

```
## Checks to Run

1. Lint:
   Command: ruff check src/ (or flake8/pylint)
   Working directory: /path/to/your/project
   Gate: Must exit with code 0

2. Format check:
   Command: ruff format --check src/
   Gate: Must exit with code 0

3. Type check:
   Command: mypy src/ --strict (or pyright)
   Gate: Must exit with code 0

4. Unit tests:
   Command: pytest tests/unit/ -v --tb=short
   Gate: All tests must pass
   Verify: New test files exist for new modules

5. Integration tests (if database available):
   Command: pytest tests/integration/ -v --tb=short
   Gate: All tests must pass

6. Coverage:
   Command: pytest tests/ --cov=app --cov-report=term-missing
   Gate: Informational (or enforce minimum, e.g., 80%)
```

## Deploy Stage Configuration

```
## Configuration
- Repo path: /path/to/your/project
- Remote: origin
- Branch strategy: feature-branch + MR (use `glab mr create`)
- CI/CD system: GitLab CI
- Monitor command: glab ci status
- Repo URL: https://gitlab.com/your-org/your-project
- MR creation: glab mr create --title "<commit message>" --description "<details>" --assignee @me
```

## Verify Stage Configuration

```
## Configuration
- API base URL: https://api.staging.example.com
- Health endpoint: https://api.staging.example.com/health
- OpenAPI docs: https://api.staging.example.com/docs
- Auth: Bearer token from POST /auth/token with test credentials
- Region: eu-west-1 (or your cloud region)
- Alembic check: alembic current (verify migration head matches)
```

## Task Setup/Close — Linear Configuration

```
## Configuration
- Ticket system: Linear
- CLI tool: linear (Linear CLI) or curl to Linear GraphQL API
- Assign: linear issue update <ID> --assignee @me
- Transition to In Progress: linear issue update <ID> --state "In Progress"
- Close: linear issue update <ID> --state "Done"
- Create bug: linear issue create --title "Bug: <description>" --label "bug" --state "Backlog"
- Link: linear issue update <BUG_ID> --parent <ORIGINAL_ID> (or use relations)

## Alternative: Linear GraphQL API
- Endpoint: https://api.linear.app/graphql
- Auth: Authorization: Bearer <LINEAR_API_KEY>
- Mutation: issueUpdate(id: "<ID>", input: { stateId: "<STATE_ID>" })
```

## Review Stage — Python/FastAPI-Specific Checks

Add these to the review stage prompt:

```
## Python/FastAPI-Specific Checks

- [ ] All endpoints use proper Depends() for auth (get_current_user, get_current_tenant)
- [ ] Pydantic schemas validate all input fields (no raw dict access)
- [ ] SQLAlchemy queries use parameterized values (no f-string SQL)
- [ ] All database operations are async (no blocking sync calls)
- [ ] Alembic migration is reversible (has downgrade function)
- [ ] No business logic in routers — delegate to service layer
- [ ] Proper HTTP status codes (201 for create, 204 for delete, 422 for validation)
- [ ] All repository methods filter by tenant_id
- [ ] Type hints on all function signatures (no untyped functions)
- [ ] Exception handling: don't catch broad Exception, be specific
- [ ] No mutable default arguments in function signatures
- [ ] Async context managers for database sessions (no leaked connections)
- [ ] Pydantic model_config uses from_attributes=True for ORM mode
- [ ] List endpoints have pagination (skip/limit or page/per_page)
- [ ] Sensitive fields excluded from response schemas (passwords, tokens)
```
