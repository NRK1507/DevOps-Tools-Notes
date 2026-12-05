# Resources, Scheduling, and Scaling

Kubernetes schedules a Pod based mainly on its requests and constraints. Requests describe what the scheduler reserves for placement. Limits are enforced while the container runs. Too-small requests cause contention and poor placement; too-large requests waste capacity and can leave Pods Pending.

## Requests, limits, and QoS

```yaml
resources:
  requests:
    cpu: 250m
    memory: 256Mi
  limits:
    cpu: "1"
    memory: 512Mi
```

CPU is measured in cores (`1000m` is one core); memory is byte-based (`Mi`, `Gi`). Memory above a container limit can lead to an OOM kill. CPU limits can throttle a container; whether to set them depends on service SLOs and platform policy. Requests influence scheduling and capacity planning.

```bash
kubectl top pods -A
kubectl top nodes
kubectl describe pod <pod> -n <namespace>
kubectl describe node <node>
kubectl get resourcequota,limitrange -n <namespace>
```

Metrics commands require a metrics API, usually metrics-server. `kubectl top` is a point-in-time view, not a replacement for historical monitoring.

## Placement controls

| Control | What it does |
| --- | --- |
| `nodeSelector` | Simple exact match against node labels |
| Node affinity | Richer required or preferred label rules |
| Pod affinity / anti-affinity | Place Pods near or apart from other matching Pods |
| Topology spread | Spread replicas across zones or nodes to reduce concentration |
| Taint and toleration | Keep Pods off tainted nodes unless they tolerate the taint |
| PriorityClass | Influence scheduling order and preemption behavior |

A toleration permits a Pod to use a tainted node; it does not attract the Pod there. Use labels and affinity as well when workloads should prefer or require dedicated nodes. Overly strict rules can make Pods unschedulable.

## Autoscaling

| Scaler | Scales | Typical input |
| --- | --- | --- |
| HPA | Replica count of a scalable workload | CPU/memory metrics or configured custom/external metrics |
| VPA | Recommended or adjusted Pod resource requests | Historical and current usage; deployment mode matters |
| Cluster/node autoscaler | Node capacity | Pending Pods or node utilization, based on provider integration |

```bash
kubectl get hpa -A
kubectl describe hpa <name> -n <namespace>
kubectl autoscale deployment/api --min=2 --max=10 --cpu-percent=70 -n payments
kubectl get pods -n payments -o wide
```

HPA needs metrics and sensible resource requests for CPU utilization targets. Check that the workload can safely add replicas and that downstream dependencies, quotas, and node capacity can scale too. VPA and HPA can conflict if both control CPU/memory behavior without a deliberate design.

## Diagnose unschedulable workloads

For `Pending`, inspect Pod Events and its requests, quotas, affinity, taints/tolerations, topology constraints, PVCs, and node allocatable capacity. For evictions or `MemoryPressure`, check node conditions and working set trends. Do not solve capacity shortages by blindly removing limits or scheduling everything onto one node.

**Important:** Resource requests are a scheduling and capacity contract. Set them from measured behavior, load tests, and safety margin, then observe throttling, OOM kills, utilization, and eviction patterns.
