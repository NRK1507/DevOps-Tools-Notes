# Cluster Operations and Reliability

A cluster needs routine maintenance for nodes, Kubernetes components, add-ons, certificates, storage, and cloud integrations. Production operations should be planned around workload availability, tested recovery, and version-specific provider procedures.

## Node maintenance

Cordon prevents new Pods from being scheduled on a node. Drain evicts eligible workload Pods so they can be recreated elsewhere. `kubectl drain` normally ignores DaemonSet Pods and respects PodDisruptionBudgets; local ephemeral data and unmanaged Pods need special handling.

```bash
kubectl get nodes
kubectl cordon <node>
kubectl drain <node> --ignore-daemonsets
# perform approved node maintenance
kubectl uncordon <node>
```

Before draining, check spare capacity, PDBs, local storage, singleton workloads, node groups, autoscaler behavior, and provider maintenance instructions. Do not use `--disable-eviction` or force flags to bypass safeguards without an approved recovery plan.

## Availability and disruption

Spread replicas across nodes and zones using topology spread or anti-affinity. Use readiness probes so unready Pods leave Service endpoints. A PodDisruptionBudget limits voluntary disruptions; it does not prevent involuntary failures or replace adequate replicas and capacity.

```bash
kubectl get pdb -A
kubectl describe pdb <name> -n <namespace>
kubectl get pods -o wide -n <namespace>
```

A restrictive PDB can block drain and cluster upgrades. An overly permissive PDB cannot protect availability. Confirm the application has enough healthy replicas and that its disruption budget matches its real recovery behavior.

## Upgrade planning

Upgrade steps differ between managed Kubernetes, kubeadm, and other distributions. Review the provider's supported version path, API removals, add-on compatibility, and version skew policy. Test manifests and controllers in a representative pre-production cluster. Back up critical data and control-plane state according to the platform's runbook, then upgrade control plane and nodes in the supported sequence and verify health after each stage.

```bash
kubectl version
kubectl get nodes -o wide
kubectl get pods -A
kubectl get pdb -A
kubectl get apiservices
```

For kubeadm clusters, follow the exact upstream upgrade guide for the target version. Managed control planes and etcd backups may be provider-managed. Do not reuse old package repositories or version-pinned installation snippets from tutorials without checking current supported instructions.

## Backup and restore

Back up application data separately from Kubernetes object definitions. For self-managed control planes, etcd snapshots protect cluster object state; they do not back up persistent application volumes. For managed clusters, understand what the provider backs up and what remains your responsibility. Practice restores, document encryption and access, and retain copies outside the cluster failure domain.

## Capacity and post-maintenance checks

After maintenance, check node readiness, system Pods, workloads, Pending Pods, Services, monitoring, storage attachment, and user-facing health. Confirm alerts are clear and schedulable capacity remains. Record versions and the change result.

**Less frequent reference:** `kubectl taint`, certificate rotation, control-plane component flags, and direct etcd commands are cluster-admin operations. Use version-specific platform runbooks; incorrect changes can affect the entire cluster.
