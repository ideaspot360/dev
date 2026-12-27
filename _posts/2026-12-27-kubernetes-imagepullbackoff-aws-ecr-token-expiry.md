---
date: 2026-12-27 10:19:37 +0900
layout: post
title: "Fixing Kubernetes ImagePullBackOff from ECR Token Expiry"
category: Cloud & DevOps
tags: [Kubernetes, AWS ECR, ImagePullBackOff, ErrImagePull, imagePullSecrets, EKS, Troubleshooting]
pair_id: "pair_20261227"
fact_check_sources:
  - "https://docs.aws.amazon.com/AmazonECR/latest/userguide/registry_auth.html"
  - "https://kubernetes.io/docs/tasks/administer-cluster/kubelet-credential-provider/"
verification_date: "2026-12-23"
---

A Kubernetes deployment succeeds at 09:00 AM, passes every readiness check, and runs smoothly all day—until a horizontal autoscaler scales out new pods at 10:00 PM and every new pod immediately gets stuck in `ErrImagePull` and `ImagePullBackOff`. Nothing changed in the container image tag or IAM policy, yet `kubelet` rejects every pull with `401 Unauthorized` or `authorization token has expired`.

> Reference: AWS ECR Official Docs `Private registry authentication` (https://docs.aws.amazon.com/AmazonECR/latest/userguide/registry_auth.html) and Kubernetes Kubelet Credential Provider Official Docs

```text
Warning  Failed     18s (x3 over 49s)  kubelet  Failed to pull image "123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/orders-api:v2.4.1": rpc error: code = Unknown desc = failed to pull and unpack image: failed to resolve reference: unexpected status from HEAD request: 401 Unauthorized
Warning  Failed     18s (x3 over 49s)  kubelet  Error: ErrImagePull
Normal   BackOff    4s (x3 over 48s)   kubelet  Back-off pulling image "123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/orders-api:v2.4.1"
```

## 1. Root Cause Analysis: Static `imagePullSecrets` vs. 12-Hour ECR Tokens

Unlike Docker Hub or Harbor static robot credentials, **AWS ECR authorization tokens returned by `aws ecr get-login-password` are strictly valid for 12 hours**.

When engineers create a standard Kubernetes `docker-registry` secret manually:

```bash
kubectl create secret docker-registry ecr-secret \
  --docker-server=123456789012.dkr.ecr.ap-northeast-2.amazonaws.com \
  --docker-username=AWS \
  --docker-password=$(aws ecr get-login-password --region ap-northeast-2)
```

Kubernetes stores that static token verbatim inside `etcd`. Existing pods continue running only because their container image layers are already cached on the worker node (`imagePullPolicy: IfNotPresent`). Exactly **12 hours later**, the moment a pod lands on a fresh autoscaled node or uses `imagePullPolicy: Always`, `kubelet` sends the expired token to ECR and triggers `ImagePullBackOff`.

## 2. Why Naive Fixes Fail (Wrong Fix)

When `ImagePullBackOff` hits late at night, two common quick fixes fail to prevent the next outage:

1. **Running `kubectl delete pod` repeatedly**: Deleting a stuck pod does not refresh the secret. If the pod lands on a node that already cached the image, it appears to recover—only to break again on the next node scale-out.
2. **Switching `imagePullPolicy: Always` to `Never`**: Forcing `Never` blocks legitimate security patches and causes `ErrImageNeverPull` on every newly provisioned Karpenter or Cluster Autoscaler node.

## 3. Permanent Fixes: Kubelet Credential Provider vs. Automated CronJob

### Option A (Recommended): Native Kubelet Image Credential Provider

On Amazon EKS and self-managed AWS Kubernetes nodes, the cleanest architecture eliminates static `imagePullSecrets` altogether by using the **Kubelet Image Credential Provider** (`ecr-credential-provider`).

When `kubelet` pulls from `*.dkr.ecr.*.amazonaws.com`, it invokes the node-level credential plugin, which uses the worker node's IAM Instance Profile (attached with `AmazonEC2ContainerRegistryPullOnly` or `ecr:GetAuthorizationToken`, `ecr:BatchCheckLayerAvailability`, `ecr:GetDownloadUrlForLayer`, `ecr:BatchGetImage`) to fetch a fresh 12-hour token on demand.

```diff
--- a/deploy/k8s/orders-deployment.yaml
+++ b/deploy/k8s/orders-deployment.yaml
@@ -1,6 +1,4 @@
     spec:
-      imagePullSecrets:
-        - name: ecr-secret
       containers:
         - name: orders-api
           image: 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/orders-api:v2.4.1
```

### Option B (Cross-Account / Legacy Clusters): CronJob Token Rotation Every 10 Hours

If you must pull images across separate AWS accounts using `imagePullSecrets`, deploy a Kubernetes `CronJob` that refreshes the secret every **10 hours** (`schedule: "0 */10 * * *"`)—leaving a 2-hour safety margin before the 12-hour expiry:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: ecr-credential-refresher
  namespace: prod
spec:
  schedule: "0 */10 * * *"
  jobTemplate:
    spec:
      template:
        spec:
          serviceAccountName: ecr-refresher-sa
          restartPolicy: OnFailure
          containers:
            - name: refresher
              image: amazon/aws-cli:latest
              command:
                - /bin/sh
                - -c
                - |
                  TOKEN=$(aws ecr get-login-password --region ap-northeast-2)
                  kubectl create secret docker-registry ecr-secret \
                    --namespace prod \
                    --docker-server=123456789012.dkr.ecr.ap-northeast-2.amazonaws.com \
                    --docker-username=AWS \
                    --docker-password="${TOKEN}" \
                    --dry-run=client -o yaml | kubectl apply -f -
```

### Verification Commands

Confirm that the Pod pulls cleanly without `imagePullSecrets` (Option A) or that the secret timestamp updates cleanly after running the CronJob manually (Option B):

```bash
kubectl describe pod -l app=orders-api -n prod | grep -E "Successfully pulled|ImagePullBackOff|ErrImagePull"
kubectl get secret ecr-secret -n prod -o jsonpath='{.metadata.managedFields[0].time}'
```

## 4. When NOT to Use CronJob Rotation or Node Credential Provider (Trade-offs)

- **Managed Fargate / restricted hosts**: If you cannot modify kubelet flags or install host binaries (such as `ecr-credential-provider` on managed runtimes), fall back to a dedicated CronJob or External Secrets Operator—or platform-native ECR integration.
- **Pod IRSA confusion**: A common mistake is attaching `ecr:GetAuthorizationToken` only to the application Pod's ServiceAccount. Image pulls happen at the **node `kubelet` layer**, so permissions must sit on the **worker node IAM role** (not the app Pod role).
- **Over-broad CronJob RBAC**: The `ecr-refresher-sa` ServiceAccount only needs `get/create/patch` on Secrets in target namespaces (not cluster-admin). Scope it with a minimal `Role` + `RoleBinding`.

*(Note: Configuration blocks reflect AWS ECR and Kubernetes Kubelet Credential Provider official documentation.)*

## 5. Summary

1. AWS ECR tokens from `get-login-password` expire strictly after **12 hours**, making static `imagePullSecrets` a ticking time bomb on dynamic worker nodes.
2. On EKS or AWS-hosted clusters, remove `imagePullSecrets` and rely on the **Kubelet Credential Provider** backed by the worker node's IAM Instance Profile with `AmazonEC2ContainerRegistryPullOnly` (note that container image pulls happen at the node `kubelet` layer, not via Pod IRSA).
3. For cross-account `imagePullSecrets`, rotate the secret automatically via a `CronJob` every **10 hours** using `--dry-run=client -o yaml | kubectl apply -f -`.

---

## Related Troubleshooting Guides

- [Fixing Kafka Producer BufferExhaustedException & Record Expiring Batch Timeouts Under Heavy Ingestion](https://dev.ideaspot360.com/cloud%20&%20devops/2026/12/02/kafka-producer-bufferexhausted-batch-expiry-timeout.html)
- [Fixing Kubernetes Pod Evictions and CrashLoopBackOff: Ephemeral Storage Limits & EmptyDir Sizing](https://dev.ideaspot360.com/cloud%20&%20devops/2026/11/03/kubernetes-pod-eviction-ephemeral-storage.html)
- [Kubernetes Node NotReady & PLEG (Pod Lifecycle Event Generator) Is Not Healthy](https://dev.ideaspot360.com/cloud%20&%20devops/2026/12/06/kubernetes-node-notready-pleg-unhealthy-containerd.html)
