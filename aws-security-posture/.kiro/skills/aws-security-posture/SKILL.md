---
name: aws-security-posture
description: Assess the security posture of AWS infrastructure by reviewing CDK (TypeScript/Python) or Terraform (HCL) files. Reports vulnerabilities with severity ratings and provides actionable fix suggestions.
---

# AWS Infrastructure Security Posture Assessment

## Purpose

Analyze AWS infrastructure-as-code (IaC) files — AWS CDK (TypeScript, Python, Java) or Terraform (HCL) — to identify security vulnerabilities, misconfigurations, and compliance gaps. For each finding, report the vulnerability with severity, affected resource, and a concrete fix with corrected code.

---

## When to Use

Invoke this skill when:
- Reviewing CDK stacks or Terraform modules before deployment
- Auditing existing IaC for security issues
- Preparing for a compliance review (SOC2, PCI-DSS, HIPAA, CIS Benchmarks)
- Validating security best practices during code review
- Assessing blast radius of infrastructure changes

## When NOT to Use

- Application-level security code review (use a dedicated AppSec skill)
- Runtime security monitoring or incident response
- Cost optimization without security implications
- IaC syntax validation (use linters/compilers instead)

---

## Assessment Process

### Step 1: Discover IaC Files

Scan the workspace for infrastructure code:

```
CDK:
- **/cdk/**/*.ts, **/cdk/**/*.py, **/cdk/**/*.java
- **/lib/**/*-stack.ts, **/lib/**/*-stack.py
- **/infrastructure/**/*.ts, **/infrastructure/**/*.py
- cdk.json (identifies CDK projects)

Terraform:
- **/*.tf, **/*.tf.json
- **/*.tfvars (check for secrets)
- .terraform.lock.hcl (identify providers)
```

### Step 2: Identify Resources Under Review

Catalog all AWS resources defined in the IaC and classify them by risk tier:

| Risk Tier | Resource Types |
|-----------|---------------|
| Critical  | IAM roles/policies, KMS keys, Secrets Manager, RDS/Aurora, S3 buckets with data, VPC security groups (ingress), Lambda with VPC access, API Gateway authorizers |
| High      | ECS/EKS task definitions, EC2 instances, Load Balancers, CloudFront distributions, SQS/SNS with policies, DynamoDB tables |
| Medium    | CloudWatch alarms, Step Functions, EventBridge rules, CodePipeline, ECR repositories |
| Low       | Tags, outputs, CloudFormation parameters, local variables |

### Step 3: Run Security Checks

Apply the full checklist from the **Security Rules** section below against each resource.

### Step 4: Generate Report

Produce a structured vulnerability report (see **Output Format** below).

---

## Security Rules

### 1. Identity & Access Management (IAM)

| ID | Check | Severity |
|----|-------|----------|
| IAM-001 | No wildcard (`*`) in IAM policy actions | Critical |
| IAM-002 | No wildcard (`*`) in IAM policy resources | Critical |
| IAM-003 | Policies use least-privilege (scoped to specific services/actions) | High |
| IAM-004 | No inline policies on IAM users (use roles + groups) | Medium |
| IAM-005 | Trust policies restrict `sts:AssumeRole` to specific principals | High |
| IAM-006 | No `iam:PassRole` with `Resource: *` | Critical |
| IAM-007 | Service-linked roles preferred over custom roles where available | Low |
| IAM-008 | Condition keys used to restrict access (e.g., `aws:SourceArn`, `aws:SourceAccount`) | High |
| IAM-009 | No `Effect: Allow` with `NotAction` (overly permissive pattern) | High |
| IAM-010 | Cross-account access explicitly justified and scoped | High |

### 2. Encryption & Data Protection

| ID | Check | Severity |
|----|-------|----------|
| ENC-001 | S3 buckets have server-side encryption enabled (SSE-S3 or SSE-KMS) | High |
| ENC-002 | RDS/Aurora instances have `storageEncrypted: true` | Critical |
| ENC-003 | EBS volumes encrypted at rest | High |
| ENC-004 | DynamoDB tables use KMS encryption (not default AWS-owned key for sensitive data) | Medium |
| ENC-005 | SNS/SQS queues encrypted with KMS | Medium |
| ENC-006 | Secrets Manager / SSM Parameter Store used instead of plaintext secrets | Critical |
| ENC-007 | KMS key rotation enabled | Medium |
| ENC-008 | TLS 1.2+ enforced on all endpoints (ALB, API Gateway, CloudFront) | High |
| ENC-009 | S3 bucket policies enforce `aws:SecureTransport` | Medium |
| ENC-010 | RDS connections require SSL (`require_ssl` parameter group setting) | High |

### 3. Network Security

| ID | Check | Severity |
|----|-------|----------|
| NET-001 | No security group rules with `0.0.0.0/0` on sensitive ports (22, 3389, 3306, 5432, 27017) | Critical |
| NET-002 | No security group with all ports open (`-1` or `0-65535`) | Critical |
| NET-003 | RDS/ElastiCache/Elasticsearch not publicly accessible | Critical |
| NET-004 | VPC flow logs enabled | Medium |
| NET-005 | Private subnets used for databases and internal services | High |
| NET-006 | NACLs restrict traffic to known CIDR ranges | Medium |
| NET-007 | NAT Gateway used for outbound internet (no IGW on private subnets) | High |
| NET-008 | VPC endpoints used for AWS service access where available | Medium |
| NET-009 | ALB/NLB configured with WAF where internet-facing | High |
| NET-010 | No EC2 instances with public IPs unless explicitly needed | Medium |

### 4. Storage Security (S3)

| ID | Check | Severity |
|----|-------|----------|
| S3-001 | Public access blocked (`BlockPublicAccess` all four settings enabled) | Critical |
| S3-002 | Bucket versioning enabled for data buckets | Medium |
| S3-003 | Lifecycle rules configured (prevent unbounded growth) | Low |
| S3-004 | Access logging enabled for sensitive buckets | Medium |
| S3-005 | Bucket policies do not grant access to `*` principal | Critical |
| S3-006 | Cross-account access explicitly scoped with conditions | High |
| S3-007 | Object Lock enabled for compliance/audit buckets | Medium |
| S3-008 | No static website hosting on buckets containing sensitive data | High |

### 5. Compute Security

| ID | Check | Severity |
|----|-------|----------|
| CMP-001 | Lambda functions have minimal IAM permissions | High |
| CMP-002 | Lambda environment variables do not contain plaintext secrets | Critical |
| CMP-003 | ECS task definitions do not run as root/privileged | High |
| CMP-004 | ECS tasks use `readonlyRootFilesystem` where possible | Medium |
| CMP-005 | EC2 instances use IMDSv2 (metadata service v2 required) | High |
| CMP-006 | AMIs are from trusted sources (no community AMIs for production) | Medium |
| CMP-007 | Auto-scaling configured for availability (not just security, but impacts blast radius) | Low |
| CMP-008 | Lambda functions set `reservedConcurrency` to limit blast radius | Medium |
| CMP-009 | EKS pods use IRSA (IAM Roles for Service Accounts), not node-level roles | High |
| CMP-010 | Container images pinned to digest, not `latest` tag | Medium |

### 6. Database Security

| ID | Check | Severity |
|----|-------|----------|
| DB-001 | RDS instances not publicly accessible | Critical |
| DB-002 | RDS automated backups enabled with adequate retention | High |
| DB-003 | RDS deletion protection enabled for production | High |
| DB-004 | Database credentials stored in Secrets Manager with rotation | High |
| DB-005 | Multi-AZ enabled for production databases | Medium |
| DB-006 | Enhanced monitoring enabled | Low |
| DB-007 | Audit logging enabled (e.g., `pgaudit` for PostgreSQL) | Medium |
| DB-008 | DynamoDB point-in-time recovery enabled | Medium |

### 7. Logging & Monitoring

| ID | Check | Severity |
|----|-------|----------|
| LOG-001 | CloudTrail enabled and logging to a dedicated bucket | High |
| LOG-002 | CloudTrail log file validation enabled | Medium |
| LOG-003 | CloudWatch alarms configured for security-critical metrics | Medium |
| LOG-004 | GuardDuty findings routed to alerting (SNS/EventBridge) | High |
| LOG-005 | Access logs enabled on ALB, API Gateway, CloudFront | Medium |
| LOG-006 | Log retention policies set (not infinite, not too short) | Low |
| LOG-007 | CloudTrail S3 bucket not publicly accessible | Critical |
| LOG-008 | Config rules enabled for drift detection | Medium |

### 8. API & Application Layer

| ID | Check | Severity |
|----|-------|----------|
| API-001 | API Gateway uses authorization (Cognito, IAM, Lambda authorizer) | Critical |
| API-002 | API Gateway has throttling/rate limiting configured | High |
| API-003 | CORS configuration restricts origins (no wildcard `*` in production) | High |
| API-004 | API Gateway access logging enabled | Medium |
| API-005 | CloudFront uses HTTPS-only origin protocol | High |
| API-006 | WAF rules configured for OWASP Top 10 | High |
| API-007 | Cognito user pool has MFA enabled | High |
| API-008 | API keys rotated and not hardcoded | Medium |

### 9. Secrets & Configuration

| ID | Check | Severity |
|----|-------|----------|
| SEC-001 | No hardcoded credentials, API keys, or tokens in IaC files | Critical |
| SEC-002 | No secrets in `.tfvars` or `cdk.context.json` committed to VCS | Critical |
| SEC-003 | Secrets Manager rotation configured | High |
| SEC-004 | SSM parameters use `SecureString` type for sensitive values | High |
| SEC-005 | Environment-specific secrets not shared across environments | High |
| SEC-006 | KMS key policies restrict decrypt to authorized principals only | High |

### 10. Compliance & Governance

| ID | Check | Severity |
|----|-------|----------|
| GOV-001 | Resources tagged with environment, owner, data-classification | Medium |
| GOV-002 | Backup policies configured for data retention requirements | High |
| GOV-003 | Cross-region replication for disaster recovery (if required) | Medium |
| GOV-004 | Service Control Policies (SCPs) referenced for guardrails | Low |
| GOV-005 | Terraform state stored in encrypted S3 with DynamoDB locking | High |
| GOV-006 | CDK `cdk.context.json` does not contain environment-specific secrets | High |

---

## Output Format

### Vulnerability Report

For each finding, output:

```markdown
### [SEVERITY] ID: Title

**Resource:** `<resource identifier from IaC>`
**File:** `<file_path>:<line_number>`
**Rule:** <rule ID and description>

**Description:**
<Clear explanation of the vulnerability and its potential impact>

**Current Code:**
```<language>
<the vulnerable code snippet>
```

**Suggested Fix:**
```<language>
<corrected code snippet>
```

**Remediation Notes:**
<Any additional context, trade-offs, or implementation guidance>
```

### Summary Report

After all findings, produce a summary:

```markdown
## Security Posture Summary

| Severity | Count |
|----------|-------|
| Critical | X     |
| High     | X     |
| Medium   | X     |
| Low      | X     |

**Overall Risk Rating:** Critical / High / Medium / Low / Pass

**Top 3 Priority Fixes:**
1. <most impactful fix>
2. <second most impactful fix>
3. <third most impactful fix>

**Compliance Notes:**
- CIS AWS Benchmark: X/Y checks passing
- Encryption at rest: X% resources encrypted
- Public exposure: X resources publicly accessible
```

---

## Severity Definitions

| Severity | Definition | Action |
|----------|-----------|--------|
| **Critical** | Immediate exploitation risk. Data breach, unauthorized access, or privilege escalation possible. | Must fix before deployment. Block the pipeline. |
| **High** | Significant security gap. Exploitation requires additional steps but impact is severe. | Fix before production. Acceptable in dev with justification. |
| **Medium** | Defense-in-depth gap. Unlikely to be directly exploited but weakens overall posture. | Fix within current sprint. |
| **Low** | Best-practice deviation. Minimal direct security impact. | Track and address in backlog. |

---

## CDK-Specific Guidance

### Common CDK Patterns to Flag

```typescript
// BAD: Overly permissive IAM
lambdaFunction.addToRolePolicy(new iam.PolicyStatement({
  actions: ['*'],
  resources: ['*'],
}));

// GOOD: Scoped permissions
lambdaFunction.addToRolePolicy(new iam.PolicyStatement({
  actions: ['s3:GetObject', 's3:PutObject'],
  resources: [bucket.arnForObjects('uploads/*')],
}));
```

```typescript
// BAD: Public S3 bucket
new s3.Bucket(this, 'DataBucket', {
  publicReadAccess: true,
});

// GOOD: Private bucket with explicit access
new s3.Bucket(this, 'DataBucket', {
  blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
  encryption: s3.BucketEncryption.S3_MANAGED,
  enforceSSL: true,
});
```

```typescript
// BAD: RDS without encryption
new rds.DatabaseInstance(this, 'Database', {
  engine: rds.DatabaseInstanceEngine.postgres({ version: rds.PostgresEngineVersion.VER_15 }),
  instanceType: ec2.InstanceType.of(ec2.InstanceClass.T3, ec2.InstanceSize.MICRO),
});

// GOOD: RDS with security best practices
new rds.DatabaseInstance(this, 'Database', {
  engine: rds.DatabaseInstanceEngine.postgres({ version: rds.PostgresEngineVersion.VER_15 }),
  instanceType: ec2.InstanceType.of(ec2.InstanceClass.T3, ec2.InstanceSize.MICRO),
  storageEncrypted: true,
  multiAz: true,
  deletionProtection: true,
  publiclyAccessible: false,
  credentials: rds.Credentials.fromSecret(dbSecret),
  iamAuthentication: true,
});
```

### CDK `Grant*` Methods

When reviewing CDK, note that `grant*` methods (e.g., `bucket.grantRead(lambda)`) are generally safe as they apply least-privilege. Flag cases where:
- `grantFullAccess` is used unnecessarily
- Custom policy statements bypass grants with broader permissions
- `grant*` targets a wildcard resource path

---

## Terraform-Specific Guidance

### Common Terraform Patterns to Flag

```hcl
# BAD: Security group open to the world
resource "aws_security_group_rule" "allow_ssh" {
  type              = "ingress"
  from_port         = 22
  to_port           = 22
  protocol          = "tcp"
  cidr_blocks       = ["0.0.0.0/0"]
  security_group_id = aws_security_group.main.id
}

# GOOD: Restricted to known CIDR
resource "aws_security_group_rule" "allow_ssh" {
  type              = "ingress"
  from_port         = 22
  to_port           = 22
  protocol          = "tcp"
  cidr_blocks       = [var.admin_cidr_block]
  security_group_id = aws_security_group.main.id
}
```

```hcl
# BAD: IAM policy with wildcard
resource "aws_iam_role_policy" "lambda_policy" {
  name = "lambda-policy"
  role = aws_iam_role.lambda_role.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = "*"
      Resource = "*"
    }]
  })
}

# GOOD: Scoped IAM policy
resource "aws_iam_role_policy" "lambda_policy" {
  name = "lambda-policy"
  role = aws_iam_role.lambda_role.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = ["s3:GetObject", "s3:PutObject"]
      Resource = "${aws_s3_bucket.data.arn}/uploads/*"
    }]
  })
}
```

```hcl
# BAD: S3 bucket without encryption or public access block
resource "aws_s3_bucket" "data" {
  bucket = "my-data-bucket"
}

# GOOD: S3 bucket with security controls
resource "aws_s3_bucket" "data" {
  bucket = "my-data-bucket"
}

resource "aws_s3_bucket_public_access_block" "data" {
  bucket = aws_s3_bucket.data.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_server_side_encryption_configuration" "data" {
  bucket = aws_s3_bucket.data.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "aws:kms"
    }
  }
}
```

### Terraform State Security

Always check:
- `backend "s3"` block uses encrypted bucket with versioning
- DynamoDB table used for state locking
- State bucket has `BlockPublicAccess` enabled
- No secrets in `terraform.tfvars` committed to version control

---

## Scan Procedure

When invoked, follow this exact procedure:

1. **Discover** — Locate all CDK and Terraform files in the workspace
2. **Classify** — Determine IaC type (CDK TypeScript/Python or Terraform HCL)
3. **Parse** — Read each file and identify AWS resources defined
4. **Assess** — Apply all applicable security rules from the checklist
5. **Report** — Generate the vulnerability report with fixes for each finding
6. **Summarize** — Produce the security posture summary with risk rating and priority fixes

### Important Assessment Rules

- **Be specific**: Reference exact file paths and line numbers
- **Provide working fixes**: Every finding MUST include corrected code that can be directly applied
- **Context-aware**: Consider the overall architecture when assessing (e.g., a public ALB is expected, but a public RDS is not)
- **No false positives**: If a resource is intentionally public (e.g., CloudFront, public ALB), do not flag it unless it lacks expected controls (WAF, TLS)
- **Check dependencies**: A resource might inherit security from a parent (e.g., VPC-level encryption). Verify before flagging.
- **Acknowledge compensating controls**: If a seemingly risky config has compensating controls elsewhere, note it as Info rather than a finding

---

## Integration with CI/CD

This skill can be invoked as part of a deployment pipeline gate:

```
plan/synth → security-assessment → review → deploy
```

If the assessment returns any **Critical** findings, the pipeline MUST be blocked.
If the assessment returns **High** findings, flag for human review before proceeding.
**Medium** and **Low** findings should be tracked but do not block deployment.
