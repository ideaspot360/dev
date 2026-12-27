---
date: 2027-01-04 10:36:22 +0900
layout: post
title: "Fixing AWS Lambda Cold Starts: Provisioned vs SnapStart"
category: Cloud & DevOps
tags: [AWS Lambda, Cold Start, Provisioned Concurrency, SnapStart, Hyperplane ENI, Serverless, Troubleshooting]
pair_id: "pair_20270104"
fact_check_sources:
  - "https://docs.aws.amazon.com/lambda/latest/dg/provisioned-concurrency.html"
  - "https://docs.aws.amazon.com/lambda/latest/dg/snapstart.html"
verification_date: "2026-12-23"
---

An AWS Lambda-backed REST API normally responds in 45 milliseconds—until the first request after a quiet period or a sudden traffic burst hits `Init Duration: 4820.14 ms` in CloudWatch Logs, pushing client p99 latency past 5 seconds and triggering API Gateway `504` timeouts.

> Reference: AWS Lambda Official Docs `Provisioned Concurrency` and `Lambda SnapStart` (https://docs.aws.amazon.com/lambda/latest/dg/provisioned-concurrency.html)

```text
REPORT RequestId: 91c4a2e1-...  Duration: 48.32 ms  Billed Duration: 4869 ms  Memory Size: 1024 MB  Max Memory Used: 312 MB  Init Duration: 4820.14 ms
ERROR: API Gateway Integration timeout after 4900 ms (504 Gateway Timeout)
```

## 1. Root Cause Analysis: What Actually Happens During a Cold Start

When AWS Lambda has no idle execution environment available for an incoming invocation, it runs the **Init** phase before invoking your handler:

1. **MicroVM Provisioning & Code Download**: AWS allocates a Firecracker MicroVM, downloads your deployment package or container image, and starts the language runtime.
2. **Static Initialization (`Init`)**: Heavy frameworks (Spring Boot, NestJS, large Python ML imports, AWS SDK v3 client wiring, and TLS/DB connection setup) execute before the handler runs.
3. **Myth Busting — VPC ENI Lag Is Solved**: Prior to 2019, attaching a Lambda function to a VPC created an Elastic Network Interface (ENI) per cold start, adding 10 to 15 seconds. Since AWS introduced **Hyperplane ENIs** (shared network-tunnel ENIs managed asynchronously at deployment time), VPC-attached Lambdas no longer suffer ENI-creation cold start penalties. Today, `Init Duration` spikes come almost entirely from **runtime initialization and dependency loading**.

## 2. Why Naive Fixes Fail (Wrong Fix)

When teams try to silence Lambda cold starts, two common workarounds waste money or fail under bursts:

1. **Pinging the function with EventBridge every 5 minutes**: A single scheduled ping keeps at most **1** execution environment warm. As soon as 20 concurrent users arrive simultaneously, requests 2 through 20 still hit full cold starts.
2. **Enabling both SnapStart and Provisioned Concurrency on the same version**: Per official AWS Lambda documentation, **SnapStart and Provisioned Concurrency are mutually exclusive** on a function version—and SnapStart only works on published versions or aliases, never `$LATEST`.

## 3. Production Fix: Provisioned Concurrency vs. SnapStart

Choose the official AWS mechanism that matches your traffic and runtime profile:

* **Provisioned Concurrency**: Pre-initializes a fixed number of warm execution environments (`published version` or `alias`) so `Init Duration` drops to `0 ms` on invocations within that concurrency floor, guaranteeing consistent double-digit millisecond latency. Note that if concurrent requests exceed your configured floor, overflow invocations spill over onto standard on-demand cold starts unless scaled via Application Auto Scaling.
* **Lambda SnapStart** (Java, Python, .NET): Takes an encrypted Firecracker MicroVM memory/disk snapshot of the initialized `Init` state at publish time and restores new environments from the snapshot instead of re-running framework boot. When adopting SnapStart, avoid caching unique random seeds, temporary tokens, or connection state that cannot survive snapshot cloning across multiple restored MicroVMs—refresh them inside the handler or via runtime restore hooks (`beforeCheckpoint` / `afterRestore`).

For latency-critical APIs on a published alias (`prod`), configure **Provisioned Concurrency** with Application Auto Scaling:

```diff
--- a/infra/terraform/lambda.tf
+++ b/infra/terraform/lambda.tf
@@ -1,5 +1,11 @@
 resource "aws_lambda_alias" "prod" {
   name             = "prod"
   function_name    = aws_lambda_function.checkout_api.function_name
   function_version = aws_lambda_function.checkout_api.version
 }
+
+resource "aws_lambda_provisioned_concurrency_config" "prod_warm" {
+  function_name                     = aws_lambda_function.checkout_api.function_name
+  qualifier                         = aws_lambda_alias.prod.name
+  provisioned_concurrent_executions = 10
+}
```

*(Note: Also move heavy SDK/DB client construction outside the handler function into module scope so `Init` runs once per environment, and keep `provisioned_concurrent_executions` paired with target-tracking auto scaling if traffic varies by time of day.)*

### Verification Commands

Verify that `ProvisionedConcurrency` reaches `READY` status and confirm `Init Duration` disappears from CloudWatch `REPORT` lines on alias invocations:

```bash
aws lambda get-provisioned-concurrency-config --function-name checkout-api --qualifier prod
aws lambda invoke --function-name checkout-api:prod --payload '{}' /tmp/out.json
aws logs tail /aws/lambda/checkout-api --since 5m --filter-pattern "REPORT"
```

## 4. When NOT to Use Provisioned Concurrency or SnapStart (Trade-offs)

- **Cost vs. sporadic traffic**: Provisioned Concurrency bills continuously for idle warm environments even at 03:00 AM with zero requests. For spiky or low-frequency APIs, combine SnapStart (no idle compute fee) or trim package/SDK imports first.
- **Snapshot-unsafe state under SnapStart**: Static random seeds, cached ephemeral IAM tokens, or pre-opened DB sockets created during `Init` can be cloned across multiple restored MicroVMs—always re-seed or re-establish uniqueness in `afterRestore` hooks.
- **Unsupported runtimes / `$LATEST`**: SnapStart applies only to supported runtimes (Java, Python, .NET) on published versions/aliases, and cannot be combined with Provisioned Concurrency on the same version.

*(Note: Feature constraints reflect AWS Lambda official documentation for Provisioned Concurrency and SnapStart.)*

## 5. Summary

1. Modern VPC-attached Lambdas use **Hyperplane ENIs**, so cold starts are driven by runtime/framework `Init Duration`, not VPC ENI creation.
2. Use **Provisioned Concurrency** on a published alias (`prod`) for guaranteed zero-`Init` p99 latency, or **SnapStart** (published versions only, mutually exclusive with Provisioned Concurrency) to snapshot heavy runtimes like Java/Python/.NET.
3. Replace 5-minute EventBridge warm-up pings with `aws_lambda_provisioned_concurrency_config` and monitor CloudWatch `ProvisionedConcurrencySpilloverInvocations` so concurrent bursts stay warm without surprise cold starts.

---

## Related Troubleshooting Guides

- [Fixing Kubernetes ImagePullBackOff from ECR Token Expiry](https://dev.ideaspot360.com/cloud%20&%20devops/2026/12/27/kubernetes-imagepullbackoff-aws-ecr-token-expiry.html)
- [Fixing MySQL Deadlock in High-Concurrency Transactions: Gap Locks vs Next-Key Locks](https://dev.ideaspot360.com/database%20&%20storage/2026/11/09/mysql-deadlock-gap-locks-next-key-locks.html)
- [Production Post-Mortem: Mitigating AWS S3 503 SlowDown Throttling via High-Entropy Partition Prefixes](https://dev.ideaspot360.com/cloud/aws/architecture/cloud%20&%20devops/2026/11/22/aws-s3-503-slowdown-request-rate-partition-keys.html)
