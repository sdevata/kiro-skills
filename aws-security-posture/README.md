# kiro-skill-aws-security-posture

A Kiro skill that assesses the security posture of AWS infrastructure by reviewing CDK or Terraform files. It identifies vulnerabilities, rates them by severity, and provides actionable fix suggestions with corrected code.

## What It Does

- Scans AWS CDK (TypeScript, Python, Java) and Terraform (HCL) files
- Checks 80+ security rules across 10 categories:
  - IAM & Access Management
  - Encryption & Data Protection
  - Network Security
  - Storage Security (S3)
  - Compute Security
  - Database Security
  - Logging & Monitoring
  - API & Application Layer
  - Secrets & Configuration
  - Compliance & Governance
- Reports each vulnerability with severity rating, affected resource, and file location
- Provides a corrected code snippet for every finding
- Generates a summary with overall risk rating and top priority fixes

## Installation

Copy or symlink this skill into your project:

```bash
cp -r kiro-skill-aws-security-posture/.kiro/skills/aws-security-posture ~/.kiro/skills/
```

Or for workspace-level use:

```bash
cp -r kiro-skill-aws-security-posture/.kiro/skills/aws-security-posture <your-project>/.kiro/skills/
```

## Usage

Once installed, activate the skill in a Kiro session and ask it to assess your infrastructure:

```
Assess the security posture of my CDK stacks
```

```
Review the Terraform files in infrastructure/ for security vulnerabilities
```

```
Check my AWS IaC for compliance with CIS benchmarks
```

## Output

The skill produces:

1. **Vulnerability findings** — each with severity, resource, file/line, description, vulnerable code, and suggested fix
2. **Security posture summary** — severity counts, overall risk rating, top 3 priority fixes, and compliance notes

## Severity Levels

| Severity | Meaning | Action |
|----------|---------|--------|
| Critical | Immediate exploitation risk | Must fix before deployment |
| High | Significant security gap | Fix before production |
| Medium | Defense-in-depth gap | Fix within current sprint |
| Low | Best-practice deviation | Track in backlog |
