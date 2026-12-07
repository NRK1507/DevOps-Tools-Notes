# Advanced Helm: Production Releases and Troubleshooting

Production Helm work is mostly about controlling change: know exactly which artifact and values are deployed, inspect the resulting objects, and have a recovery plan for application and data state.

## 1. Promote a pinned artifact

Build and validate once, then promote the same chart package and image digests through environments. Avoid rebuilding a chart separately for every environment; inject environment-specific values at deployment time.

```bash
helm lint ./web --values values-prod.yaml
helm template web ./web --namespace web -f values-prod.yaml > rendered-prod.yaml
helm package ./web --destination ./dist
```

In a deployment pipeline, record the chart version or package digest, values revision, image tag or digest, cluster context, and release revision. Use a rendered diff or policy checks before applying the change when supported by your pipeline.

## 2. Upgrade with clear failure behavior

**Important:** Inspect `helm upgrade --help` because Helm 3 and Helm 4 use different failure-recovery flags. Helm 3 commonly uses `--atomic`, which also enables waiting; Helm 4 provides `--rollback-on-failure`. Set a realistic timeout for application startup and cluster capacity.

```bash
# Common Helm 3 pattern
helm upgrade --install web ./web -n web -f values-prod.yaml --atomic --timeout 10m

# Helm 4 pattern; check the installed CLI help
helm upgrade --install web ./web -n web -f values-prod.yaml --rollback-on-failure --timeout 10m
```

Wait and rollback flags only help with the Kubernetes readiness conditions Helm checks. They do not confirm user requests succeed or undo database migrations, external API calls, or changes to persistent data. Treat automatic rollback as one part of a release strategy, not as a backup or application-level recovery plan.

## 3. Diagnose a failed release

Start with Helm's release state, then inspect Kubernetes objects, events, and container logs in the same namespace.

```bash
helm status web -n web
helm history web -n web
helm get values web -n web --all
helm get manifest web -n web
kubectl get deployments,replicasets,pods,services,endpoints -n web
kubectl get events -n web --sort-by=.metadata.creationTimestamp
kubectl describe pod <pod-name> -n web
kubectl logs deployment/web -n web --all-containers --tail=100
```

For a previous container crash, use `kubectl logs <pod-name> -n web --previous`. Check Events for image pull, scheduling, quota, volume, and admission errors. Compare the live objects with `helm get manifest` and the rendered manifests for the intended chart and values. The Helm manifest is release data; `kubectl get` shows current cluster state.

## 4. Roll back carefully

Use history to identify a known-good revision before rolling back:

```bash
helm history web -n web
helm rollback web 4 -n web --wait --timeout 10m
helm status web -n web
```

The revision number is an example; confirm the target revision first. A rollback creates a new revision based on old chart configuration. It does not guarantee that a database schema, external service, persistent volume, or hook side effect returns to its previous state. Confirm application and data compatibility before the rollback.

Uninstall removes the release's managed resources unless resource policies or lifecycle behavior alter what is removed. Persistent data and hooks need special attention:

```bash
helm uninstall web -n web
```

Do not use uninstall as a routine troubleshooting step for a stateful production system.

## 5. Understand hooks and CRDs

Hooks are Kubernetes resources that run at points such as pre-install, post-install, pre-upgrade, or post-upgrade. They can support migrations or jobs, but their ordering, deletion policy, retry behavior, and failure handling need deliberate design. A hook may create side effects that a Helm rollback cannot reverse.

CRDs also have a lifecycle separate from ordinary templated resources. Review how they are installed, upgraded, and removed before deploying a chart that introduces or changes custom resource types. A CRD is shared API surface in a cluster; it can affect workloads beyond one release.

Useful inspection commands:

```bash
helm get hooks web -n web
helm show crds ./web
kubectl get crd
```

## 6. Store charts in an OCI registry

OCI registries can store versioned chart packages alongside container images. Authenticate to the registry host, package the chart, then push it to the registry namespace. The push target omits the chart name and version; Helm derives them from `Chart.yaml`.

```bash
helm registry login registry.example.com
helm package ./web
helm push web-0.1.0.tgz oci://registry.example.com/helm
helm pull oci://registry.example.com/helm/web --version 0.1.0
helm show values oci://registry.example.com/helm/web --version 0.1.0
```

Use the exact chart version or digest your pipeline validated. Do not type a password into a command-line argument that may be recorded in shell history or process listings; use the registry's supported secure credential flow.

## 7. Security and operational guardrails

- Review rendered RBAC, ServiceAccounts, security contexts, NetworkPolicies, and image sources.
- Use least-privilege registry credentials and short-lived CI credentials where supported.
- Keep secret values in an approved secret manager or encryption workflow; Helm release data and command history may expose values that are passed unsafely.
- Pin chart and dependency versions. Scan container images and chart packages using the organization's security tooling.
- Avoid `--take-ownership`, force replacement, or manual edits to Helm-managed resources unless the migration plan explicitly accounts for ownership and drift.
- In GitOps environments, update the declared source of truth. Manual cluster changes may be reverted by reconciliation.
- Keep a rollback plan that includes application compatibility, storage, database migrations, and external dependencies.

## 8. Command quick reference

| Task | Command | Notes |
| --- | --- | --- |
| List releases in all namespaces | `helm list -A` | Filter by namespace for incident work |
| Inspect stored configuration | `helm get values RELEASE -n NS --all` | Treat output as potentially sensitive |
| Inspect hooks | `helm get hooks RELEASE -n NS` | Review before upgrade or uninstall |
| See release revisions | `helm history RELEASE -n NS` | Identify the rollback target |
| Test chart-defined hooks | `helm test RELEASE -n NS` | Complements runtime checks |
| Verify Helm client | `helm version` | Record alongside deployment evidence |
| See client config paths | `helm env` | Helpful when repo or credentials differ by user |

## Advanced practice

1. Render and review a chart with the production values file, then write down the artifact and image versions you would promote.
2. Deploy to a test namespace, make a controlled failed upgrade, inspect Helm history and Kubernetes Events, then recover using the documented revision.
3. Explain what your recovery procedure does for database migrations and persistent data; do not assume Helm reverses them.
4. Describe how you would debug a release in a GitOps cluster without creating unreconciled drift.
