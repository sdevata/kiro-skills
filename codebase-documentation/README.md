# kiro-skill-codebase-documentation

A Kiro skill that reverse-engineers a repository and generates professional, structured technical documentation based only on observable evidence in the codebase.

## What It Does

- Analyzes the entire accessible workspace for architecture patterns, frameworks, data stores, and integrations
- Produces a complete documentation suite under `/documentation/` in the repo
- Generates valid Mermaid diagrams (C4 context, C4 container, ER schema, deployment, sequence)
- Separates confirmed facts (with file-path evidence) from structural inferences
- Never fabricates services, APIs, or components not evidenced in the code

## Documentation Produced

```
/documentation
  README.md
  technical-debt.md
  /architecture
    overview.md
    c4-context.mmd
    c4-container.mmd
    components.md
  /database
    overview.md
    schema.mmd
  /api
    overview.md
    endpoints.md
  /deployment
    overview.md
    deployment-diagram.mmd
  /security
    overview.md
    risk-summary.md
  /requirements
    functional-requirements.md
    domain-boundaries.md
```

## Installation

Copy or symlink this skill into your project:

```bash
cp -r kiro-skill-codebase-documentation/.kiro/skills/codebase-documentation ~/.kiro/skills/
```

Or for workspace-level use:

```bash
cp -r kiro-skill-codebase-documentation/.kiro/skills/codebase-documentation <your-project>/.kiro/skills/
```

## Usage

Once installed, activate the skill in a Kiro session:

```
Reverse-engineer this codebase and generate documentation
```

```
Document the architecture of this repository
```

```
Generate technical documentation for this project
```

For large codebases, the skill will produce high-level architecture first, then offer a menu of modules for deeper documentation.

## Key Principles

- Evidence-only: all claims backed by file paths
- No fabrication: nothing invented beyond what the code shows
- Facts vs Inferences: clearly labeled throughout
- GitHub-compatible Mermaid: renders in both light and dark modes
- Iterative: large repos documented module-by-module, never hundreds of pages at once
