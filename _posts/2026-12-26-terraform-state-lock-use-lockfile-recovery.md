---
date: 2026-12-26 10:27:14 +0900
layout: post
title: "Fixing Terraform State Lock and S3 Native use_lockfile"
category: Cloud & DevOps
tags: [Terraform, AWS S3, DynamoDB, State Lock, use_lockfile, IaC, Troubleshooting]
pair_id: "pair_20261226"
fact_check_sources:
  - "https://developer.hashicorp.com/terraform/language/backend/s3"
  - "https://developer.hashicorp.com/terraform/cli/commands/force-unlock"
verification_date: "2026-12-23"
---

When a CI/CD runner is killed mid-run by a spot-instance preemption or a cancelled GitHub Actions workflow, subsequent `terraform plan` and `terraform apply` runs immediately fail with `Error acquiring the state lock` and `ConditionalCheckFailedException`. Even though no deployment is running anymore, the remote backend refuses every operation until the orphaned lock is safely cleared.

> Reference: HashiCorp Terraform Official Docs S3 Backend (`use_lockfile`) and `force-unlock` (https://developer.hashicorp.com/terraform/language/backend/s3)

```text
Error: Error acquiring the state lock

Error message: operation error DynamoDB: PutItem, https response error StatusCode: 400, api error ConditionalCheckFailedException: The conditional request failed
Lock Info:
  ID:        9db590f1-b6fe-c5f2-2678-8804f089deba
  Path:      prod-infra/terraform.tfstate
  Operation: OperationTypeApply
  Who:       runner@github-actions-4821
  Created:   2026-12-26 01:12:08.412 UTC
```

## 1. Root Cause Analysis: Why State Locks Get Orphaned

Terraform uses pessimistic locking to prevent two engineers or pipelines from mutating `terraform.tfstate` concurrently:

1. **Legacy S3 + DynamoDB Locking (`dynamodb_table`)**: Before running `plan` or `apply`, Terraform writes a lock item keyed by `LockID` using DynamoDB conditional writes (`attribute_not_exists`). If the runner crashes with `SIGKILL` before reaching the `finally` unlock step, that row stays in DynamoDB forever, causing every subsequent `PutItem` to fail with `ConditionalCheckFailedException`.
2. **Modern S3 Native Locking (`use_lockfile = true`, Terraform v1.10+)**: Starting in Terraform v1.10/v1.11, HashiCorp introduced native S3 locking using conditional `PutObject` writes that create a companion `<state>.tflock` object directly in the S3 bucket (deprecating separate DynamoDB tables). If a runner dies mid-apply, the `.tflock` file remains in S3 and blocks new runs until removed.

## 2. Why Naive Fixes Fail (Wrong Fix)

When deployments are blocked by a state lock, two hasty workarounds regularly cause irreversible state corruption:

1. **Running `terraform apply -lock=false`**: Bypassing the lock lets two pipelines write `terraform.tfstate` at the exact same time. The second write silently overwrites resources created by the first, leaving orphaned cloud infrastructure and broken state references.
2. **Deleting the `-md5` digest row in DynamoDB**: In DynamoDB lock tables, Terraform stores both the active lock row and a `<path>-md5` state checksum row. Deleting the `-md5` row or the entire table breaks state integrity verification rather than clearing the lock.

## 3. Safe Recovery and Migrating to S3 Native `use_lockfile`

### Step 1: Verify No Active Pipeline Owns the Lock

Inspect the `Who` and `Created` fields in `Lock Info` and confirm in your CI/CD dashboard that `github-actions-4821` is genuinely dead, not merely waiting on a slow RDS creation.

### Step 2: Release the Orphaned Lock with `force-unlock`

Use Terraform's official `force-unlock` command with the exact UUID from `Lock Info`:

```bash
terraform force-unlock 9db590f1-b6fe-c5f2-2678-8804f089deba
```

If CLI access fails and you must clean up manually:
- For **DynamoDB**: delete **only** the item matching `LockID = prod-infra/terraform.tfstate` (never the `-md5` digest row).
- For **S3 Native (`use_lockfile = true`)**: delete the `prod-infra/terraform.tfstate.tflock` object from S3 (never `terraform.tfstate`).

### Step 3: Migrate to S3 Native Locking (`use_lockfile = true`)

To eliminate DynamoDB lock-table maintenance and `ConditionalCheckFailedException` IAM/table drift in Terraform v1.10+, switch your `s3` backend configuration to `use_lockfile = true` (ensuring your IAM role has `s3:ListBucket` plus `s3:GetObject`, `s3:PutObject`, and `s3:DeleteObject` on both the state file and `.tflock`):

```diff
--- a/infra/backend.tf
+++ b/infra/backend.tf
@@ -1,7 +1,7 @@
 terraform {
   backend "s3" {
     bucket         = "company-tfstate-prod"
     key            = "prod-infra/terraform.tfstate"
-    dynamodb_table = "company-tfstate-locks"
+    use_lockfile   = true
   }
 }
```

Because S3 native locking relies on S3 conditional `PutObject` requests (`If-None-Match: *`) to create the `.tflock` file atomically without a separate database, you also simplify your AWS IAM policy and eliminate DynamoDB provisioning drift. In CI/CD pipelines where multiple pull requests may overlap briefly, combine `use_lockfile = true` with `-lock-timeout=30s` so short-lived `plan` jobs wait cleanly for the previous lock to clear instead of failing immediately.

### Required Minimal S3 IAM Permissions

Ensure your deployment IAM role includes:

```json
{
  "Effect": "Allow",
  "Action": [
    "s3:ListBucket",
    "s3:GetObject",
    "s3:PutObject",
    "s3:DeleteObject"
  ],
  "Resource": [
    "arn:aws:s3:::company-tfstate-prod",
    "arn:aws:s3:::company-tfstate-prod/prod-infra/terraform.tfstate",
    "arn:aws:s3:::company-tfstate-prod/prod-infra/terraform.tfstate.tflock"
  ]
}
```

### Verification Commands

Re-initialize the backend and verify that state locking works cleanly without drift:

```bash
terraform init -migrate-state
terraform plan -lock-timeout=30s
aws s3 ls s3://company-tfstate-prod/prod-infra/
```

## 4. When NOT to Use `force-unlock` or `use_lockfile` (Failure Conditions & Trade-offs)

- **When a slow apply is still active**: Running `terraform force-unlock` while an RDS, EKS, or NAT gateway update is legitimately running in CI/CD lets a second run overwrite `terraform.tfstate` and corrupt managed resource mappings.
- **Terraform versions below `v1.10.0`**: S3 native locking (`use_lockfile = true`) requires Terraform `v1.10.0+` (generally available in `v1.11+`). Running mixed CI/developer CLI versions where older clients ignore `.tflock` silently disables locking.
- **OpenTofu or third-party wrappers**: Confirm runner/wrapper compatibility before deleting the legacy DynamoDB table; run both locks briefly only during a coordinated migration window.

*(Note: Backend syntax and deprecation notes reflect HashiCorp Terraform official S3 backend documentation for v1.10/v1.11+.)*

## 5. Summary

1. Never use `-lock=false` in CI/CD; always verify the `Who` / `Created` metadata first and run `terraform force-unlock <LOCK_ID>`.
2. On Terraform v1.10+, `use_lockfile = true` replaces DynamoDB lock tables with native S3 `.tflock` conditional writes.
3. Ensure your CI/CD IAM policy grants `s3:PutObject` and `s3:DeleteObject` for `.tflock` objects alongside `terraform.tfstate`.

---

## Related Troubleshooting Guides

- [Debugging PostgreSQL Deadlocks: Root Cause, Row-Level Lock Queues & Advisory Locks](https://dev.ideaspot360.com/database%20&%20storage/2026/11/03/postgres-deadlock-troubleshooting.html)
- [JVM Metaspace OutOfMemoryError & ClassLoader Leaks: Why Jacking Up MaxMetaspaceSize Fails and How Native Memory Tracking Fixes It](https://dev.ideaspot360.com/systems%20&%20networking/2026/11/08/jvm-metaspace-oom-classloader-leaks.html)
- [Production Post-Mortem: Mitigating AWS S3 503 SlowDown Throttling via High-Entropy Partition Prefixes](https://dev.ideaspot360.com/cloud/aws/architecture/cloud%20&%20devops/2026/11/22/aws-s3-503-slowdown-request-rate-partition-keys.html)
