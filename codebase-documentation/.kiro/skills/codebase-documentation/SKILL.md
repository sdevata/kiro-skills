---
name: codebase-documentation
description: Reverse-engineer a repository and generate professional, structured technical documentation based only on observable evidence in the codebase. Produces architecture overviews, C4 diagrams, database schemas, API docs, deployment topology, security analysis, and technical debt assessment.
---

# Codebase Documentation Generator

## Purpose

Reverse-engineer a repository and generate professional, structured, technically accurate documentation based ONLY on observable evidence in the codebase. Produces a complete documentation suite including architecture overviews, C4 diagrams (Mermaid), database schemas, API documentation, deployment topology, security analysis, technical debt assessment, and functional requirements extraction.

---

## When to Use

Invoke this skill when:
- Onboarding to an unfamiliar codebase that lacks documentation
- Auditing a legacy system for modernization planning
- Generating architecture documentation for compliance or handoff
- Preparing technical due diligence materials
- Creating reference documentation for a team

## When NOT to Use

- Generating user-facing product documentation (use a product docs skill)
- Writing API documentation from an OpenAPI spec (use spec-first tooling)
- Creating documentation for code you are actively writing (document as you go)

---

## Non-Negotiable Rules

1. **Evidence-only**: Base conclusions only on files, code, and configuration present in the workspace.
2. **No fabrication**: Do not invent services, APIs, databases, components, endpoints, or deployment topology.
3. **Facts vs Inferences**: Clearly separate:
   - Confirmed by code (include file paths)
   - Inferred from structure (label as inference and explain rationale)
4. **Missing data**: If a required detail cannot be proven from the codebase, write exactly: "Not enough evidence in the current codebase."
5. **Tone**: Professional technical tone. No emojis. No conversational language.
6. **Scope control**: Never generate hundreds of pages. If the repo is large, produce only high-level architecture first, then stop and list next modules to document.
7. **Secret safety**: Never reproduce secret values (API keys, tokens, passwords, connection strings) in documentation output. Reference secrets by key name only (e.g., "DATABASE_URL environment variable" not the actual value).
8. **Token-budget awareness**: Skip or sample large generated files during analysis. Do NOT read in full: lock files (`package-lock.json`, `yarn.lock`, `Cargo.lock`), compiled output, `node_modules`, vendor directories, or migration files over 500 lines. For large migrations, read the first and last 50 lines to extract schema intent.

---

## Mermaid Diagram Standards

All Mermaid diagrams MUST follow these constraints for reliable GitHub rendering:

### General Rules

- `.mmd` files contain ONLY the Mermaid diagram code — no markdown headers, no code fences, no surrounding text. The file starts with the diagram type keyword (e.g., `flowchart`, `erDiagram`, `sequenceDiagram`) and contains nothing else.
- Use ASCII characters only in labels
- Prefer simple layouts: LR or TB
- Split complex visuals into multiple diagrams instead of deep nesting
- Do NOT use directives (`%%{init: ...}%%`), themes, themeVariables, callbacks, tooltips, hyperlinks, icons, or HTML
- Diagrams must be syntactically valid and render in both GitHub light and dark modes

### Flowchart Styling (Required)

Every flowchart MUST include these class definitions:

```
classDef external fill:#1F2937,stroke:#E5E7EB,color:#F9FAFB,stroke-width:2px;
classDef core     fill:#1D4ED8,stroke:#E5E7EB,color:#F9FAFB,stroke-width:2px;
classDef support  fill:#111827,stroke:#E5E7EB,color:#F9FAFB,stroke-width:2px;
```

- Assign classes using `:::external`, `:::core`, `:::support`
- Use at most 3 node classes per diagram
- Nodes MUST use dark solid fill with white/near-white text
- Borders MUST be light-colored and visible

### Boundaries (Subgraphs)

- Use `subgraph` for grouping
- Boundaries must have no fill:
  ```
  style <BOUNDARY_ID> fill:none,stroke:#E5E7EB,stroke-width:2px
  ```
- Dashed borders allowed:
  ```
  style <BOUNDARY_ID> fill:none,stroke:#E5E7EB,stroke-width:2px,stroke-dasharray:6 4
  ```

### Lines and Arrows

- Use solid arrows (`-->`) by default
- Add edge labels only when they add meaning
- Keep labels short and ASCII-only

### Sequence and ER Diagrams

- Do NOT rely on color styling (inconsistent across renderers)
- Keep participants, entities, and message labels short and readable

---

## Analysis Scope

Inspect the ENTIRE accessible workspace and identify, with evidence:

| Category | What to Find |
|----------|-------------|
| Structure | Directory structure, module boundaries |
| Entry points | Executables, main files, startup bootstrap |
| Frameworks | Language, web framework, CLI framework, schedulers |
| Middleware | Request pipeline, message handlers, background jobs |
| Database | Drivers, ORMs, migrations, schema files, seed data |
| Integrations | HTTP clients, SDKs, queues, caches, auth providers |
| Configuration | env, appsettings, yaml, helm, k8s, docker, terraform, CI/CD |
| Patterns | Monolith, Layered, MVC, Event-driven, Microservices, Client/Server |

---

## Execution Procedure

### Step 1: Architectural Classification Summary

Before generating files, produce a short summary:

```
Architecture style candidates observed: <list>
Most likely classification: <style> (evidence: <file paths>)

Confirmed by code:
- <bullet with file path evidence>

Inferred from structure:
- <bullet with rationale>

If uncertain:
"Not enough evidence in the current codebase."
```

Include:
- Confirmed entry points (file paths)
- Confirmed frameworks/runtimes
- Confirmed data stores and access patterns

### Step 2: Create Documentation Directory Structure

Create this structure in the repo:

```
/documentation
  /architecture
  /database
  /api
  /deployment
  /security
  /requirements
```

### Step 3: Populate Documentation Files

Create the following files:

```
/documentation/README.md
/documentation/architecture/overview.md
/documentation/architecture/c4-context.mmd
/documentation/architecture/c4-container.mmd
/documentation/architecture/components.md
/documentation/architecture/data-flow.mmd
/documentation/database/overview.md
/documentation/database/schema.mmd
/documentation/api/overview.md
/documentation/api/endpoints.md
/documentation/deployment/overview.md
/documentation/deployment/deployment-diagram.mmd
/documentation/security/overview.md
/documentation/security/risk-summary.md
/documentation/requirements/functional-requirements.md
/documentation/requirements/domain-boundaries.md
/documentation/technical-debt.md
```

---

## Section Requirements

### Section: Documentation Index (`/documentation/README.md`)

This file serves as the table of contents and entry point. Include:
- Project name and one-line description
- Architecture style classification (from Step 1)
- Technology stack summary (languages, frameworks, data stores)
- Table of contents linking to every other documentation file with a one-line description of each
- Date of generation and scope (full repo or specific modules)
- If iterative mode was used, list which modules have been documented and which are pending

### Section A: High-Level Architecture (`/documentation/architecture/overview.md`)

Include:
- System context and boundaries (ONLY if evidenced)
- Major components and responsibilities (ONLY if evidenced)
- Technology stack (languages, frameworks, build tools) with file-path evidence
- Runtime topology (processes/services) ONLY if evidenced

### Section B: C4 Context Diagram (`/documentation/architecture/c4-context.mmd`)

- Valid Mermaid flowchart syntax
- Do NOT use the word "Diagram" in the title
- Include ONLY confirmed actors and systems
- Apply required flowchart styling

### Section C: C4 Container Diagram (`/documentation/architecture/c4-container.mmd`)

- Valid Mermaid flowchart syntax
- Do NOT use the word "Diagram" in the title
- Include ONLY confirmed containers
- Apply required flowchart styling

### Section D: Component-Level Analysis (`/documentation/architecture/components.md`)

For each identified module document:

| Field | Description |
|-------|-------------|
| Purpose | What the module does |
| Dependencies | What it depends on |
| Internal structure | Key files and organization |
| Coupling level | Low / Medium / High |
| Risk level | Low / Medium / High |
| Modernization difficulty | Low / Medium / High |

### Section E: Database Documentation (`/documentation/database/overview.md` + `schema.mmd`)

Identify:
- Database type
- Schema structure
- Tables, relationships, primary keys, foreign keys
- Data access patterns

Generate an ER diagram (`schema.mmd`) using valid Mermaid `erDiagram` syntax.

If schema cannot be fully inferred, document partial knowledge explicitly.

### Section F: Runtime and Data Flow (`/documentation/architecture/data-flow.mmd`)

Include in the architecture overview file:
- Request lifecycle
- Authentication flow (if present)
- Transaction boundaries
- Error handling strategy

Generate a sequence diagram saved as `/documentation/architecture/data-flow.mmd` using valid Mermaid `sequenceDiagram` syntax. If multiple distinct flows exist (e.g., auth flow + main request flow), create numbered files: `data-flow-1-auth.mmd`, `data-flow-2-request.mmd`.

### Section G: API Documentation (`/documentation/api/endpoints.md`)

For each endpoint:

| Field | Description |
|-------|-------------|
| Route | URL path |
| Method | HTTP method |
| Input format | Request body/params |
| Output format | Response structure |
| Status codes | Expected responses |
| Authentication | Required auth mechanism |

If APIs are implicit (e.g., RPC procedures, WebSpeed), document invocation mechanisms.

### Section H: Deployment Architecture (`/documentation/deployment/overview.md` + `deployment-diagram.mmd`)

Identify:
- Web servers (Nginx, Apache, etc.)
- Application servers
- Middleware
- Database placement
- Replication (if any)

Document:
- Current deployment model (on-prem, cloud, hybrid)
- Containerization potential
- Cloud readiness assessment

Generate deployment diagram using valid Mermaid flowchart syntax with required styling.

### Section I: Security Analysis (`/documentation/security/overview.md` + `risk-summary.md`)

Identify:
- Authentication mechanisms
- Authorization model
- Session management
- Encryption usage
- Hardcoded credentials (if any)
- Attack surface exposure

Provide a Security Risk Summary table in `risk-summary.md`:

| Risk | Severity | Evidence | Recommendation |
|------|----------|----------|----------------|
| ... | ... | ... | ... |

### Section J: Technical Debt (`/documentation/technical-debt.md`)

Provide:
- Legacy dependencies
- Tight coupling areas
- Obsolete frameworks
- Maintainability score (1-5)
- Modernization complexity (Low / Medium / High)

### Section K: Functional Requirements (`/documentation/requirements/`)

Infer from code:
- Business capabilities
- User roles
- Core workflows
- Domain boundaries

Clearly mark inferred sections as inferences with rationale.

---

## Iterative Mode (Large Codebases)

### Size Thresholds

Enter iterative mode when ANY of these conditions are met:
- More than 50 source files (excluding generated/vendor/lock files)
- More than 10,000 lines of code
- More than 5 top-level modules or service directories
- More than 3 distinct languages or frameworks detected

### Monorepo / Multi-Service Handling

If the workspace contains multiple independent services (e.g., `frontend/`, `backend/`, `infra/`, `services/`):
- Produce ONE top-level `/documentation/README.md` with the overall system context
- Produce ONE C4 context diagram showing all services and their interactions
- Create a subdirectory per service under each documentation section (e.g., `/documentation/architecture/backend/`, `/documentation/api/frontend/`)
- Document inter-service communication (HTTP, queues, shared databases) in the top-level architecture overview

### Iterative Procedure

1. Start with high-level architecture only (Steps 1 and overview.md)
2. List all identified modules/domains with a brief one-line description of each
3. Ask which module to document next
4. Work module-by-module

Never generate hundreds of pages at once. Stop after the high-level pass and present a menu of modules for deeper documentation.

---

## Output Quality Rules

- Use professional technical tone throughout
- No emojis, no conversational language
- Use headings consistently (H1 for file title, H2 for sections, H3 for subsections)
- Validate all Mermaid diagrams syntactically before writing
- Do not fabricate architecture elements
- Clearly separate confirmed vs inferred content using the format:

```
**Confirmed by code:**
- <finding> (`<file_path>`)

**Inferred from structure:**
- <finding> (rationale: <explanation>)
```

- If readability of a Mermaid diagram cannot be guaranteed, simplify it or replace with structured text

---

## Re-Run and Versioning Strategy

When `/documentation/` already exists from a previous run:

1. **Check for existing docs first**: Before writing, check if the `/documentation/` directory exists.
2. **Overwrite by default**: Replace all generated files with fresh content. Documentation reflects the current state of the code, not a history.
3. **Preserve manual additions**: If a file exists that is NOT in the standard file list (e.g., a team-added `documentation/architecture/adr/` directory), leave it untouched.
4. **Add a generation metadata footer** to `/documentation/README.md`:
   ```
   ---
   Generated by: codebase-documentation skill
   Generated at: <ISO 8601 timestamp>
   Scope: <full repo | module list>
   ```
5. **Diff awareness**: If the agent can detect that only specific modules changed since the last run, it MAY regenerate only affected sections. Otherwise, regenerate all.

---

## Diagram Validation

Before writing any `.mmd` file, validate:

1. **Syntax check**: Ensure the diagram starts with a valid type keyword (`flowchart`, `sequenceDiagram`, `erDiagram`, `graph`)
2. **Node/edge balance**: Every referenced node in an edge must be defined
3. **No orphan nodes**: Every node should participate in at least one relationship (except in ER diagrams where standalone entities are acceptable)
4. **Label safety**: No special characters that break rendering (`"`, `<`, `>`, `{`, `}` in labels must be quoted or avoided)
5. **If available**: Run `npx -y @mermaid-js/mermaid-cli -i <file>.mmd -o /dev/null` to confirm parsability. If the CLI is not available, perform manual syntax validation only.

---

## Integration Notes

This skill works well in combination with:
- A context-gatherer subagent for initial codebase exploration
- The loop-engineering-pipeline for iterative documentation refinement
- Security posture assessment skills for deeper security analysis

The recommended invocation pattern for large repos:

```
context-gather (explore structure) --> classify architecture --> generate high-level docs --> iterate per module
```

---

## Example Invocation

### Direct Usage (in a Kiro session)

Activate the skill and use natural language:

```
Document the architecture of this repository
```

```
Reverse-engineer this codebase and generate full documentation
```

```
Generate documentation for the backend/ module only
```

### Subagent Invocation (from an orchestrating agent)

```javascript
subagent({
  task: "Generate technical documentation for this repository",
  stages: [
    {
      name: "explore",
      role: "context-gatherer",
      prompt_template: `Explore the full repository structure. Identify: entry points, frameworks, languages, database connections, external integrations, CI/CD config, and deployment files. Return a structured summary with file paths for each finding.`
    },
    {
      name: "document",
      role: "general-task-execution",
      depends_on: ["explore"],
      prompt_template: `Using the codebase-documentation skill, generate the full documentation suite for this repository.

Context from exploration: use the findings from the explore stage.

Follow the skill's execution procedure exactly:
1. Produce the Architectural Classification Summary
2. Create the /documentation/ directory structure
3. Populate all documentation files
4. Validate all Mermaid diagrams

If the codebase triggers iterative mode thresholds (>50 files, >10K LOC, >5 modules), produce only the high-level architecture and present the module menu.`
    }
  ]
})
```

### Targeted Module Documentation

```javascript
subagent({
  task: "Document the authentication module in detail",
  stages: [
    {
      name: "document-module",
      role: "general-task-execution",
      prompt_template: `Using the codebase-documentation skill, document ONLY the authentication module.

Focus on:
- Section D (component analysis) for auth-related files
- Section F (data flow) for the authentication sequence
- Section I (security) for auth-specific risks
- Section G (API) for auth endpoints

Write output to /documentation/architecture/modules/auth/ instead of the top-level paths.`
    }
  ]
})
```
