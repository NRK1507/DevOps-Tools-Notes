# Pods and Workload Controllers

A Pod is the scheduling unit: its containers share a network namespace and can share mounted volumes. Pods are replaceable and may receive a different IP when recreated. In production, use a controller to manage Pods rather than relying on manually created Pods.

## Choose the right controller

| Workload | Use it for | Key behavior |
| --- | --- | --- |
| Deployment | Stateless services and web/API workloads | ReplicaSets manage replicas; supports rolling updates and rollback |
| StatefulSet | Applications needing stable ordinal identity and per-replica storage | Ordered identities such as `db-0`, `db-1`; requires a governing Service for stable DNS |
| DaemonSet | One agent per eligible node | Common for log, security, network, and node monitoring agents |
| Job | Finite work that should complete | Retries according to its backoff policy |
| CronJob | Scheduled work | Creates Jobs on a schedule; control missed runs and overlap deliberately |
| ReplicaSet | Keep a number of matching Pods running | Usually managed by a Deployment; rarely author directly |

## Deploy and manage replicas

```bash
kubectl create deployment web --image=nginx:1.27 -n demo
kubectl get deploy,rs,pods -n demo
kubectl scale deployment/web --replicas=3 -n demo
kubectl rollout status deployment/web -n demo
kubectl rollout history deployment/web -n demo
kubectl rollout undo deployment/web -n demo
```

A Deployment rollout creates a new ReplicaSet and gradually replaces Pods according to its strategy. Rollback uses the Deployment's available revision history; it does not restore external database changes or other out-of-band state.

**Important:** Use immutable image versions or digests for predictable releases. A mutable tag can point to different bytes later, making rollback and incident investigation unreliable.

## Inspect the Pod lifecycle

```bash
kubectl get pods -n demo -o wide
kubectl describe pod <pod> -n demo
kubectl logs <pod> -c <container> -n demo --previous
kubectl exec -it <pod> -c <container> -n demo -- sh
```

`--previous` reads logs from the prior crashed container instance. `exec` requires a shell in the image and suitable permissions; minimal images may not include one. Prefer an approved ephemeral debug container or purpose-built diagnostic Pod when the application image has no tools.

Common states provide clues, not root causes: `Pending` may mean scheduling or storage trouble; `ImagePullBackOff` points to image, registry, or credentials; `CrashLoopBackOff` means repeated container exits with backoff; `Running` can still be unready.

## Jobs and schedules

```bash
kubectl get jobs,cronjobs -n batch
kubectl describe job <job> -n batch
kubectl logs job/<job> -n batch
```

For scheduled jobs, set a meaningful schedule, history limits, resource requests, timeout/deadline, and an overlap policy such as `Forbid` when concurrent runs could corrupt work. Make the task idempotent because retries can repeat work.

## Scaling and safe removal

Use `kubectl scale` for a temporary change or edit the declarative replica count in source control. Deleting a Pod managed by a controller usually results in a replacement, not a scale-down. Delete the controller only after checking ownership and impact.

**Less frequent reference:** `kubectl run` is useful for a quick one-off Pod or debug container; it is not a substitute for a managed production Deployment.
