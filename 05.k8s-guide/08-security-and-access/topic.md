# Security and Access Control

Kubernetes security needs controls at the API, workload, network, image, node, and data layers. Follow least privilege: operators and workloads should only receive the permissions and capabilities they need.

## RBAC and identity

A `Role` grants permissions in one namespace; a `ClusterRole` can describe cluster-scoped or reusable permissions. A `RoleBinding` grants a Role or ClusterRole in a namespace; a `ClusterRoleBinding` grants a ClusterRole cluster-wide. A ServiceAccount is an identity for an in-cluster workload, not a human login.

```bash
kubectl auth can-i get pods -n payments --as=alice
kubectl auth can-i create secrets -n payments --as=system:serviceaccount:payments:api
kubectl get role,rolebinding -n payments
kubectl get clusterrole,clusterrolebinding
```

**Important:** Use `kubectl auth can-i` to verify an access question before broadening permissions. Avoid giving application service accounts `cluster-admin`. Disable automatic token mounting for Pods that do not call the Kubernetes API.

## Workload hardening

Use a dedicated ServiceAccount and set a restrictive security context where compatible: run as non-root, drop Linux capabilities, disallow privilege escalation, and use a read-only root filesystem when the application supports it. Enforce Pod Security Standards through namespace labels or an approved admission policy. Use signed/trusted images, scan them, pin production references to digests, and keep nodes and add-ons patched.

```yaml
spec:
  automountServiceAccountToken: false
  containers:
    - name: app
      securityContext:
        runAsNonRoot: true
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
```

Test security context changes with the actual image. Some workloads need writable paths, a specific UID, or selected capabilities; grant only the documented exception.

## Secrets and network boundaries

Kubernetes Secret values are base64-encoded in manifests and API responses. Protect them with least-privilege RBAC, encryption at rest, audit, and a controlled rotation process. Consider an external secret manager or CSI integration when your organization uses one. Avoid passing secrets as command-line literals or printing them in CI logs.

NetworkPolicy can limit Pod ingress and egress when the CNI enforces it. Start with a clear traffic model, test DNS and required dependencies, then apply policies in a controlled rollout. Namespaces alone do not isolate network traffic.

## Admission and audit

Admission controls validate or mutate API requests. Pod Security Admission enforces built-in Pod Security Standards; policy tools can enforce organization rules. Kubernetes audit logs record API activity and are useful for incident investigation. These features may be managed by the cloud provider or platform team.

**Less frequent reference:** Certificate signing, webhook configuration, and custom admission code are cluster administration topics; follow the platform team's runbooks instead of editing these components casually.
