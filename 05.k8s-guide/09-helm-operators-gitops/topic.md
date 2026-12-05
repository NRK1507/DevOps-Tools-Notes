# Helm, Operators, and GitOps

Kubernetes applications often include several related resources. Helm packages these as charts and tracks installed releases. Operators extend Kubernetes with custom resource definitions (CRDs) and controllers that reconcile application-specific desired state. GitOps controllers continuously compare Git with cluster state and apply approved changes.

## Helm workflow

A chart contains templates and defaults. Values customize a release. A release is one installed instance of a chart in a namespace.

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo bitnami/postgresql
helm show values bitnami/postgresql
helm template demo bitnami/postgresql --values values.yaml
helm lint ./chart
helm upgrade --install demo ./chart -n demo --create-namespace -f values.yaml
helm list -A
helm history demo -n demo
helm rollback demo 2 -n demo
```

Review chart source, rendered manifests, image versions, permissions, storage behavior, and upgrade notes before installation. Pin a chart version and keep values in version control without secrets. `--wait` can wait for supported resources to become ready, but does not prove application correctness.

**Important:** `helm rollback` restores a previous release revision's Kubernetes resources; it may not roll back database schema or other external state. Understand hooks and persistent resources before upgrades or uninstall.

## CRDs and Operators

A CRD adds a new API kind. An Operator watches custom resources and runs reconciliation logic for that application. Installing a CRD only registers a schema; it does not provide the controller behavior by itself.

```bash
kubectl get crd
kubectl api-resources | grep -i deployment
kubectl get <custom-resource> -A
kubectl describe <custom-resource> <name> -n <namespace>
kubectl logs deployment/<operator> -n <operator-namespace>
```

Use `grep` as a local text filter on Linux/macOS; the Kubernetes command itself is portable. Review CRD scope, RBAC, upgrade/compatibility requirements, and whether deletion of a CRD also removes custom objects or their managed resources.

## GitOps practices

In a GitOps model, Git declares desired state and an in-cluster controller reconciles it. Changes go through code review and normal release gates. Manual `kubectl` changes can create drift and may be reverted. For urgent mitigation, follow incident procedures, record what changed, and reconcile Git promptly.

```bash
kubectl get applications -A        # Example resource; only if the GitOps CRD is installed
kubectl get kustomizations -A      # Example resource; only if Flux CRDs are installed
kubectl diff -k ./overlays/staging
kubectl apply -k ./overlays/staging
```

The example custom resources exist only when the relevant product is installed. Argo CD and Flux expose different CRDs and CLIs; follow the organization's chosen tool. Store credentials in approved secret systems, not Git manifests. Use separate paths or overlays for environment-specific configuration and promote reviewed artifacts consistently.

## Release support

When a release is unhealthy, inspect the reconciler or Helm release, its rendered resources, Events, Pods, and logs. Avoid fighting the reconciler with repeated live edits. Make the fix in the authoritative chart values or Git repository, then confirm reconciliation and application health.
