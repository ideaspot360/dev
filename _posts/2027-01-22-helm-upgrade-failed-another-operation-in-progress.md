---
layout: post
title: "Fixing Helm UPGRADE FAILED: another operation in progress"
date: 2027-01-22 10:21:08 +0900
categories: ["Cloud & DevOps"]
category: "Cloud & DevOps"
tags: ["helm", "kubernetes", "ci-cd", "troubleshooting", "devops"]
pair_id: pair_20270122
verification_date: "2026-12-23"
fact_check_sources:
  - "https://helm.sh/docs/helm/helm_rollback/"
  - "https://helm.sh/docs/helm/helm_upgrade/"
description: "Why interrupted Helm releases stay locked in pending-upgrade state and how to recover cleanly via helm rollback, surgical secret cleanup, and --atomic pipelines."
---

When a CI/CD deployment job times out, loses network connectivity, or gets canceled with `Ctrl+C` during `helm upgrade`, every subsequent deployment to that release fails immediately with `Error: UPGRADE FAILED: another operation (install/upgrade/rollback) is in progress`. Because Helm stores release state directly inside Kubernetes Secrets, an interrupted run leaves behind a stuck `pending-*` revision that blocks automated rollouts until explicitly cleared.

## Raw Error Signature

In GitHub Actions, GitLab CI, or an engineer's terminal, subsequent `helm upgrade` commands abort before touching any cluster workloads:

```text
Error: UPGRADE FAILED: another operation (install/upgrade/rollback) is in progress
helm.go:86: [debug] another operation (install/upgrade/rollback) is in progress
helm.sh/helm/v3/pkg/action.(*Upgrade).performUpgrade
```

![Helm Pending Release Lock Recovery Flow](/assets/images/helm-pending-upgrade-lock-diagram.png)

## Root Cause: Optimistic Release State Machine in Kubernetes Secrets

By default, Helm v3 stores every revision of a release as a Kubernetes `Secret` in the target namespace using the naming convention `sh.helm.release.v1.<release-name>.v<revision>`:

1. **Pre-Flight State Write**: Before applying manifests, Helm writes a new release Secret (for example, `v14`) with status `pending-install`, `pending-upgrade`, or `pending-rollback`.
2. **Mid-Flight Termination**: If the Helm client process is killed (`SIGKILL`, runner OOM, CI job timeout) while waiting on `--wait` or hook jobs, Helm never gets a chance to update that Secret's status to `deployed` or `failed`.
3. **Permanent Guard Lock**: When the next `helm upgrade` starts, Helm inspects the latest revision Secret, sees `pending-upgrade`, and refuses to mutate the cluster to prevent concurrent state corruption.

## Wrong Fix vs. Production Fix

* **Wrong Fix**: Re-running `helm upgrade --force` or deleting all `sh.helm.release.v1.*` Secrets in the namespace. `--force` does not clear a `pending-*` lock, and wiping all release Secrets destroys the entire rollback history and orphans managed Kubernetes resources.
* **Production Fix**: First inspect `helm history` to identify the stuck revision and last known good (`deployed`) revision. Prefer `helm rollback <release> <last-good-rev>` to transition the release cleanly; only if rollback itself refuses, delete the **single** stuck `pending-*` Secret. Finally, add `--atomic` to CI/CD upgrades so timed-out deployments roll back automatically instead of locking the release.

## Step-by-Step Recovery & CI/CD Diff

Inspect the release history and locate the revision stuck in `pending-upgrade` or `pending-install`:

```bash
helm history my-app --namespace prod
kubectl get secrets --namespace prod -l owner=helm,name=my-app
```

Attempt a safe rollback to the last stable `deployed` revision first:

```bash
helm rollback my-app 13 --namespace prod
```

If `helm rollback` also reports `another operation is in progress`, delete **only** the single stuck pending revision Secret (for example, `v14`) and verify `helm list` returns to `deployed`:

```bash
kubectl delete secret sh.helm.release.v1.my-app.v14 --namespace prod
helm list --namespace prod
```

Now harden your CI/CD workflow so future timeouts automatically roll back instead of leaving behind `pending-upgrade` Secrets:

```diff
--- a/.github/workflows/deploy.yml
+++ b/.github/workflows/deploy.yml
@@ -28,5 +28,5 @@
       - name: Deploy Helm chart
         run: |
           helm upgrade --install my-app ./charts/my-app \
             --namespace prod \
-            --wait --timeout 5m
+            --atomic --cleanup-on-fail --timeout 5m
```

Note that `--atomic` (retained as an alias for `--rollback-on-failure` in Helm v4) implies `--wait` and automatically rolls back failed upgrades (or deletes failed initial installs), keeping release state clean during transient image pull errors or CrashLoopBackOff events. Remember to verify there is no other **active** CI pipeline still deploying the same release before clearing a lock manually; concurrent pipelines modifying the same Helm release simultaneously can cause manifest drift. In GitHub Actions, pair `--atomic` with a `concurrency:` group keyed by environment and release name so two commits merged seconds apart queue cleanly rather than racing on the same Helm Secret revision. Also remember that Helm keeps the last 10 revisions by default (`--history-max 10`), and if your cluster uses `sql` storage driver instead of `secrets`, you must inspect and clean stuck rows in the backend PostgreSQL database rather than deleting Kubernetes Secrets.

For observability across Kubernetes clusters running Helm CI/CD pipelines, alert on stuck pending releases via a **custom CI-emitted Prometheus counter** (this metric is not built into `kube-state-metrics`; emit it from your deployment wrapper whenever `helm upgrade` exits non-zero with `another operation` in stderr):

```promql
sum by (namespace, release) (
  rate(ci_helm_upgrade_failures_total{reason="pending_lock"}[15m])
)
```

Alerting on repeated `pending_lock` failures quickly catches overly aggressive CI job timeouts that kill Helm clients before `--timeout` finishes cleanly.

## When NOT to Delete Pending Secrets or Use `--atomic` Blindly (Trade-offs)

- **While another CI pipeline is actively deploying**: Manually deleting a `pending-upgrade` Secret during a live run lets a second Helm process mutate the same cluster resources concurrently, causing manifest drift and broken hooks. Confirm the prior job is dead first.
- **Large stateful charts with slow migration hooks**: Using `--atomic` with an overly short `--timeout` can roll back a release mid-schema-migration, leaving database tables in a newer schema than the restored application binary.
- **Non-Secret storage backends**: When Helm runs with `--driver=sql` or `configmap`, deleting Kubernetes Secrets does nothing—inspect and clear the stuck release state in the configured backend instead.

## References

* [Helm Official Docs — `helm rollback`](https://helm.sh/docs/helm/helm_rollback/)
* [Helm Official Docs — `helm upgrade` (`--atomic`, `--cleanup-on-fail`)](https://helm.sh/docs/helm/helm_upgrade/)
