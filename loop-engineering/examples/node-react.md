# Loop Engineering Pipeline — Node.js + React + TypeScript Configuration

This example shows how to configure the pipeline for a full-stack TypeScript project with React frontend, Node.js backend, and GitHub Actions CI.

## Project Context

Add this to the **implement** stage prompt:

```
## Project Context

- Backend: Node.js 20, Express/Fastify, TypeScript
- Frontend: React 18+, TypeScript, Vite
- Database: PostgreSQL with Prisma (or Drizzle/Knex)
- Build tool: npm (or pnpm)
- Backend repo: /path/to/your/backend
- Frontend repo: /path/to/your/frontend (or monorepo path)

## Conventions

### Backend (Node.js/TypeScript)
- Architecture: Layered (routes → controllers → services → repositories)
- File structure: src/{module}/{layer}.ts
- Auth: Middleware guards (requireAuth, requireRole)
- Multi-tenancy: tenantId from JWT, filtered in repository layer
- Validation: Zod schemas for request/response types
- Error handling: Custom AppError class with HTTP status codes
- Pagination: { data: T[], meta: { page, pageSize, total, totalPages } }

### Frontend (React/TypeScript)
- State management: TanStack Query (React Query) for server state
- Routing: React Router v6 (or TanStack Router)
- Styling: Tailwind CSS
- Form handling: React Hook Form + Zod validation
- Testing: Vitest + React Testing Library
- Component structure: feature-based folders (src/features/{feature}/)
- API layer: src/api/{resource}.ts with typed hooks
```

## Test Stage Commands

```
## Checks to Run

### Frontend:
1. Lint:
   Command: npx eslint src/ --max-warnings 0
   Working directory: /path/to/your/frontend
   Gate: Must exit with code 0 (errors AND warnings fail)

2. Type check:
   Command: npx tsc --noEmit (or npx tsc -b for project references)
   Gate: Must exit with code 0

3. Unit tests:
   Command: npm run test -- --run
   Gate: All tests must pass
   Verify: New test files exist for new components/hooks

4. Coverage:
   Command: npm run test -- --run --coverage
   Gate: Informational

### Backend:
1. Lint:
   Command: npx eslint src/ --max-warnings 0
   Working directory: /path/to/your/backend
   Gate: Must exit with code 0

2. Type check:
   Command: npx tsc --noEmit
   Gate: Must exit with code 0

3. Unit tests:
   Command: npm run test -- --run
   Gate: All tests must pass

4. Integration tests (optional, if Docker available):
   Command: npm run test:integration
   Gate: All tests must pass
```

## Deploy Stage Configuration

```
## Configuration
- Repo path: /path/to/your/project (or separate frontend/backend paths)
- Remote: origin
- Branch strategy: feature-branch + PR (use `gh pr create`)
- CI/CD system: GitHub Actions
- Monitor command: gh run list --limit 1 --json status,conclusion,name
- Repo URL: https://github.com/your-org/your-project
- PR creation: gh pr create --title "<commit message>" --body "<description>"
```

## Verify Stage Configuration

```
## Configuration
- API base URL: https://api.staging.example.com
- Frontend URL: https://app.staging.example.com
- Health endpoint: https://api.staging.example.com/health
- Auth: Bearer token from POST /auth/login with test credentials
- Region: us-east-1 (or your cloud region)
```

## Task Setup/Close — GitHub Issues Configuration

```
## Configuration
- Ticket system: GitHub Issues
- CLI tool: gh (GitHub CLI)
- Assign: gh issue edit <NUMBER> --add-assignee @me
- Transition to In Progress: gh issue edit <NUMBER> --add-label "in-progress" --remove-label "todo"
- Close: gh issue close <NUMBER> --comment "Implemented and verified"
- Create bug: gh issue create --title "Bug: <description>" --label "bug" --body "<details>"
- Link: Reference in comments (no native linking, use "Related to #<NUMBER>")
```

## Review Stage — React/TypeScript-Specific Checks

Add these to the review stage prompt:

```
## React/TypeScript-Specific Checks

- [ ] No `any` types — all types must be explicit
- [ ] API request/response types match backend exactly
- [ ] No setState directly inside useEffect bodies (use the effect to trigger state changes properly)
- [ ] No accessing ref.current during render — only in effects/handlers
- [ ] Custom hooks extract reusable logic (no 200+ line components)
- [ ] Loading, error, and empty states handled for all data fetching
- [ ] Form validation happens client-side before submit
- [ ] Error messages displayed to user (not just console.log)
- [ ] All user inputs sanitized/validated
- [ ] Accessibility: labels on inputs, aria attributes, keyboard navigation
- [ ] No hardcoded API URLs — use environment variables
- [ ] Memoization (useMemo/useCallback) only where needed (not premature)
- [ ] TanStack Query keys are consistent and invalidated after mutations
```
