# Storage

Container writable layers are ephemeral. A Pod replacement may lose data written only there. Kubernetes storage objects separate the application's claim from the storage implementation so a workload can request capacity without knowing all backend details.

## Volume types and persistent claims

| Object or volume | Purpose | Typical lifecycle |
| --- | --- | --- |
| `emptyDir` | Temporary shared scratch space for containers in one Pod | Removed with the Pod |
| ConfigMap or Secret volume | Project config or credentials as files | Updated from the source object, subject to propagation behavior |
| PersistentVolume (PV) | Cluster representation of provisioned storage | Exists independently of a single Pod |
| PersistentVolumeClaim (PVC) | Namespaced request for storage | Bound to a suitable PV or dynamically provisioned |
| StorageClass | Provisioning policy and driver parameters | Chosen explicitly or as the default class |
| CSI driver | Integrates a storage system | Provision, attach, mount, and snapshot features depend on driver |

A PVC requests size, access mode, and optionally a StorageClass. Dynamic provisioning commonly creates a PV. A Pod references the PVC; mount it only where the application needs it.

```bash
kubectl get storageclass
kubectl get pvc,pv -A
kubectl describe pvc <claim> -n <namespace>
kubectl describe pod <pod> -n <namespace>
```

## Data safety and reclaim behavior

A PV reclaim policy such as `Delete` or `Retain` affects what happens to backing storage after a claim is released. StorageClass defaults vary; inspect the actual policy and provider behavior. StatefulSet `volumeClaimTemplates` create a separate claim for each ordinal Pod. StatefulSets do not replace database backups, replication, consistency checks, or tested restore procedures.

**Important:** Before deleting a PVC, StatefulSet, namespace, or Helm release, identify the backing volume, reclaim policy, retention needs, and backup status. A successful Pod rollout is not proof that persistent data is safe.

## Diagnose Pending claims and mount issues

```bash
kubectl get pvc -n <namespace>
kubectl describe pvc <claim> -n <namespace>
kubectl get events -n <namespace> --sort-by=.lastTimestamp
kubectl get pods -o wide -n <namespace>
kubectl describe node <node>
```

`Pending` may mean no compatible PV/StorageClass, insufficient capacity, topology mismatch, access-mode conflict, or a CSI provisioning failure. Mount errors can involve CSI controller/node components, permissions, attach limits, or cloud API access. Read PVC and Pod Events before modifying storage objects.

## Snapshots and backup

VolumeSnapshot support requires a compatible CSI driver and snapshot controller. A snapshot is useful for point-in-time recovery but does not replace application-aware backups or off-cluster copies. For databases, use a consistent backup strategy and periodically perform a restore test into an isolated environment.

**Less frequent reference:** `kubectl cp` copies files through a container exec stream and requires a suitable container/tar implementation. It is not a reliable backup mechanism for databases or large production datasets.
